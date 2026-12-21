---
layout: post
title: "From 524 ms to 1 ms: Optimizing a Cloudflare Worker with 1.7 Million Chess Moves"
categories: [Dice Chess, Development]
tags: [dice-chess, cloudflare-workers, performance, typescript, algorithms, testing]
mermaid: true
description: "On a cold start, my chess game unpacked 4,000 puzzles just to show the leaderboard. A pawn on a4 helped me see how much of that work I could do at build time."
---

How many chess moves do you need to show a leaderboard?

I would have said zero. On a cold start, my Cloudflare Worker unpacked **1,700,967** of them.

I noticed this when I doubled the puzzle collection in [Dice Chess Blitz](https://blitz.fortemate.com/) from 2,000 to 4,000 positions. The previous deployment log said [122 ms](https://github.com/fortemate/dicechess-blitz/actions/runs/50771481203/job/156677162671). Now it said [524 ms](https://github.com/fortemate/dicechess-blitz/actions/runs/50782783175/job/156715129008).

```text
Total Upload: 18410.40 KiB / gzip: 1270.07 KiB
Worker Startup Time: 524 ms
```

[Cloudflare gives a Worker one second](https://developers.cloudflare.com/workers/platform/limits/#worker-startup-time) to parse and execute its top-level code. I’d spent half of that allowance before the Worker knew what you wanted.

I wanted the next deployment to come in under 100 ms. First I had to work out why a request for scores was doing any chess work at all.

## What happens during the minute?

In [my previous article](https://jc.id.lv/posts/one-developer-four-ai-assistants-and-a-60-second-chess-game/) I wrote about finding all the ways to capture a king. Here’s what happens when you try it yourself.

You have 60 seconds. Each puzzle gives you a chess position and three dice. Each die lets you move a white piece of the type shown, if you have one that can move. You choose the order. Take the black king and the next puzzle appears. The shortest solution earns three points. Each extra move costs a point.

For an online round, the server picks a seed. Given that seed, the browser and the server can draw the same puzzles in the same order.

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Worker
    B->>W: Start a round
    W-->>B: Session ID and seed
    Note over B: 60 seconds of local play
    B->>W: Session ID and timed moves
    Note over W: Replay the moves
    W-->>B: Verified score
```

The chess engine runs in the browser. At the buzzer, the browser sends a journal of moves and their timestamps. The Worker checks those moves against trees I compile when I build the game. It can calculate the score without running the engine itself.

A legal move that leads nowhere matters just as much as a winning move. Suppose you use your last die without taking the king. You score zero and advance to the next puzzle. The server needs to recognise the miss to know which board your next move belongs to.

So I kept every legal continuation. The 1.7 million figure counts **edges across all 4,000 trees**. The same move can occur many times. Of the 1,448,304 paths that end a turn, just 16,660 end with the capture of the king. Counting those paths tells me how much data I have to store. To find out how often people actually miss a win, I’d have to count what they played.

I found the reason for the slow startup [in the session module](https://github.com/fortemate/dicechess-blitz/blob/4555766af6130669463a291b0e87b86c257f397e/worker/sessions.ts#L9-L11).

```typescript
const trees: Pools<PuzzleTree> = JSON.parse(REPLAY_JSON)
```

That line ran once each time Cloudflare started a fresh JavaScript environment for the Worker, called an *isolate*. The [build script](https://github.com/fortemate/dicechess-blitz/blob/4555766af6130669463a291b0e87b86c257f397e/scripts/cloudflare.ts#L27-L31) had embedded 15,408,748 bytes of JSON as an escaped JavaScript string. Importing the module built the entire collection of objects. Even a request for the top twenty scores paid that cost if it happened to start the isolate.

## How far can I get with JSON?

I could have moved that line into the function that verifies a score. Imagine being the first player to finish a round on a fresh isolate. Congratulations! You get to parse all 4,000 puzzles.

Instead, I stored the puzzles as consecutive JSON records in a separate data file with a table of byte offsets. To read puzzle 363, I needed two offsets, a slice of bytes and one call to `JSON.parse`.

I used Codex to build and time three versions with `workerd bench` on my Mac mini (Apple silicon). The third stored the moves in a binary graph and looked up each move directly.

| Prototype | Startup | Replay |
| :--- | ---: | ---: |
| All JSON at startup | 196 ms | 0.497 ms |
| JSON per puzzle | 4.39 ms | 0.991 ms |
| Binary graph | 2.71 ms | 0.495 ms |

These are local medians from the December 16, 2026 build of `workerd`. The first column of timings measures `startup:total`. The second measures the time to check one journal of moves on an already running Worker. I rotated through 100 synthetic journals with different seeds, each with 29 optimal captures and two misses. The replay timings exclude the network and database.

I could have stopped at the second row. Moving the JSON out of the script and parsing one puzzle at a time got startup down to 4.39 ms locally. I could live with an extra half a millisecond to check a minute of play.

But I still had nearly 15 MiB of data to ship with the Worker. How much of it was I storing twice?

## What do I do with two queen dice?

Here are two puzzles from the actual collection. In both, White has a pawn on a4 and Black has a king on b5.

- [In the first position](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/src/positions.json#L365) White has two rooks and a bishop. The dice show a pawn and two queens. White has no queen.
- [In the second](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/src/positions.json#L1008) White has only a king and that pawn. The dice show a bishop, a pawn and a rook.

What can you play?

In both cases you can push the pawn to a5 or take the king on b5. That’s the entire tree.

```mermaid
flowchart TD
    A["Board 363 · PQQ"] --> N["Node 1228"]
    B["Board 1006 · BPR"] --> N
    N -->|a4a5| M["0 · Miss"]
    N -->|a4b5| W["1 · Capture"]
```

I’ve numbered the boards starting at one. Node 1228 is the ID I found in the binary file we shipped.

Here’s the catch. If I use that ID to remember which boards you’ve seen, playing the first puzzle also removes the second from the draw. Now the server has one fewer puzzle to choose from than the browser. Even with the same random number, they can pick different boards.

The 4,000 positions have **3,828 distinct roots**. I kept all 4,000 entries in their original order. Each [slot](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker/replay-graph.ts#L46-L70) has its own identity and a reference to a root. The [draw](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/src/draw.ts) remembers the slot.

That saves 172 roots. Most of the repetition was further down.

## Where the branches meet

In [another puzzle](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/src/positions.json#L1236) my own king on e2 is blocking the diagonal from my bishop on f1 to the black king on c4. I’ve rolled a bishop, a king and a rook.

I can move my king to d1 or e3. Either way, the bishop takes the king on c4. I can also squeeze in a completely unnecessary rook move from b1 to a1 and lose a point.

Here are four of the winning lines. I’ve left out the other moves to make the shared continuations visible.

```mermaid
flowchart TD
    S["King on e2"] -->|e2d1| A["Node 3736"]
    S -->|e2e3| A
    A -->|f1c4| C["Capture"]
    A -->|b1a1| R["Node 3504"]
    R -->|f1c4| C
```

The white king is on a different square after each of those first moves. Yet the two positions have **exactly the same continuations**, right down to the last legal way to miss.

Look at the two arrows labelled `f1c4`. Playing that move straight away earns three points. Playing it after the rook move earns two. The terminal value 1 tells me that the king has been taken. The [replay code](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker/replay.ts) knows how many moves I used to get there.

The [packer](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/scripts/pack-replay.ts#L19-L38) works from the leaves upwards. It assigns 0 to a miss and 1 to a capture. Once the children have IDs, a node is just a list of moves paired with those IDs.

I sort the encoded pairs so that the order in which the engine found the moves makes no difference. I join the sorted integers with commas and use the resulting string as a key in a `Map`. If I’ve seen that exact list before, I return its ID. Otherwise I store the list and give it the next ID.

This turns a collection of trees into a directed acyclic graph. Every edge points to a child I’ve already processed.

| Count | Trees | Graph |
| :--- | ---: | ---: |
| Draw slots | 4,000 | 4,000 |
| Move lists | 256,663 | 56,920 |
| Edges | 1,700,967 | 522,008 |

## What does a capture look like in hex?

Each square needs six bits. A move needs two squares. In a 32-bit word that leaves 20 bits for the child ID. I put the destination in the lowest six bits, the starting square in the next six and the child ID in the rest. I write each word in little-endian order.

For the pawn on a4 I can work it out on paper. I number the squares a1, a2, …, a8, b1, …, h8, starting at zero. That makes a4 square 3 and b5 square 12.

```typescript
const edge = (1 << 12) | (3 << 6) | 12
// 0x000010cc
```

That’s the winning move. The other word at node 1228 is `0x000000c4`. Its child ID is zero. The low six bits give me square 4 and the next six give me square 3. There’s the other move, a4 to a5.

The [reader](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker/replay-graph.ts#L27-L44) uses the offsets of two consecutive nodes to find the start and end of a row. The same trick I’d used to find a puzzle in the JSON file came in handy again.

The entire file fits into one calculation.

```text
      6  header words
  4,000  puzzle slots
 56,921  offsets including the end marker
522,008  edges
-------
582,935  words × 4 = 2,331,740 bytes
```

This format assumes four-character moves. A promotion such as `a7a8q` would lose a very important letter. The [packer rejects it](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/scripts/pack-replay.ts#L7-L12) so I’ll find out at build time if the catalogue ever changes in that direction.

## The version I shipped

The fastest prototype looked up each move directly in the packed graph. That required changing the verifier. In Blitz the [version shared by the browser and the server](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/scripts/version.ts) includes the verifier’s source code. Changing it during a Daily Challenge can leave players unable to finish the day’s puzzle sequence.

I wanted to be able to open the game before deployment and play it afterwards without reloading the page.

In [PR #45](https://github.com/fortemate/dicechess-blitz/pull/45) I kept the verifier intact. The Worker [imports `replay.bin`](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker/sessions.ts#L4-L10) as a data module. At startup it reads the header and the 4,000 slots. When the verifier asks for a node, the adapter builds a small JavaScript object containing the legal moves at that point. Each continuation is a getter. Following one move leaves the others packed.

I ran the benchmarks again against the original build and the one we shipped. I also checked Daily Challenge, where everyone gets the same puzzles for the day.

| Local median | Before | Shipped |
| :--- | ---: | ---: |
| Worker startup | 200 ms | 2.86 ms |
| Play | 0.507 ms | 0.589 ms |
| Daily Challenge | 0.508 ms | 0.591 ms |

Each replay of 31 puzzles took about 0.08 ms longer with the adapter. The startup medians above come from five samples for the original build and fifty for the new one. I repeated the experiment and got 198 ms and 2.82 ms.

Here’s what Cloudflare reported for those two deployments. The last row is the `Worker Startup Time` from each log.

| Deployment | [Before](https://github.com/fortemate/dicechess-blitz/actions/runs/50782783175/job/156715129008) | [Shipped](https://github.com/fortemate/dicechess-blitz/actions/runs/50795160229/job/156757078516) |
| :--- | ---: | ---: |
| Upload | 18,410 KiB | 2,303 KiB |
| After gzip | 1,270 KiB | 1,110 KiB |
| Startup | **524 ms** | **1 ms** |

The upload shrank by 87.5% before compression and just 12.6% after gzip. Gzip had already done a very good job with the repeated branches. What it couldn’t do was save the Worker the trouble of turning them all back into JavaScript objects.

The title comes from those two deployment logs. **How long did a player actually wait?** In two browser tests the requests to start a round took 91 and 145 ms, measured up to the response headers. Two requests are a useful sanity check. I’d need many more to say how the change affected players.

## Did I still get the right score?

I kept the JSON. It has a new job.

The [first test](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker-tests/replay.test.mjs) plays every legal move with the chess engine and checks the JSON against the resulting board. The [second test](https://github.com/fortemate/dicechess-blitz/blob/6bc49ad8f9378c5e31aa58c113b834f392a6da0a/worker-tests/replay-graph.test.mjs) reads the binary file from the packaged Worker. It compares every slot, shortest solution and branch with the JSON.

I was still worried about those two pawns. A test could compare every move and still miss a change in the order of the draw. So I drew 10,000 puzzles with each of three seeds, going far enough to empty and refill the pools. The old and new implementations picked the same slot on all **30,000 draws**. I also fed them three synthetic journals of 2,048 moves each, deliberately taking the longest route to the king. Every field of the result matched in Play and Daily Challenge.

You can repeat the two catalogue checks with Node.js 26 in a checkout of [the deployed revision](https://github.com/fortemate/dicechess-blitz/tree/6bc49ad8f9378c5e31aa58c113b834f392a6da0a).

```sh
npm ci --ignore-scripts
npm run build
npm run build:cloudflare
node --test worker-tests/replay*.test.mjs
```

The `build:cloudflare` script ends with a local dry run. To find those two pawns in the resulting file, open the Node.js REPL in the project directory and paste these lines.

```javascript
const fs = require('node:fs')
const dir = '.cloudflare/output/v1/workers/default/bundle/'
const data = fs.readFileSync(dir + 'replay.bin')
const word = i => data.readUInt32LE(4 * i)

// Skip six header words. The low two bits of
// each slot hold the shortest solution length.
const root = board => word(6 + board - 1) >>> 2
console.log(root(363), root(1006))
// 1228 1228
```

The IDs depend on the order in which the packer encounters the branches. That’s why I linked to a particular revision.

Before deployment, we left a browser tab open on [Daily Challenge](https://blitz.fortemate.com/#daily). Once the new Worker was live, we pressed **Start challenge** in that same tab and played the full minute. The old client sent its moves to the new Worker. The server verified all 87 points.

We also ran two automated rounds of [Blitz](https://blitz.fortemate.com/), each lasting a real minute. We played on the main site in Chromium and on [GitHub Pages](https://fortemate.github.io/dicechess-blitz/) in mobile WebKit. In each browser we finished 31 puzzles, captured 29 kings and missed twice. In one round we deliberately spent an extra move on a capture.

| Browser | Kings | Optimal | Points |
| :--- | ---: | ---: | ---: |
| Chromium | 29 | 29 | 87 |
| WebKit | 29 | 28 | 86 |

I’d started out looking for a number under 100 in a deployment log. By the time we finished, the number I most wanted to see was **86**.
