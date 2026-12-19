---
layout: post
title: "One Developer, Four AI Assistants, and a 60-Second Chess Game"
date: 2026-12-19 22:43:00 +0200
categories: [Dice Chess, Development]
tags: [dice-chess, gamedev, testing, jetbrains, junie, typescript, code-review]
mermaid: true
published: true
description: "A test that checked 365 days of puzzles missed a bug. Another caught it in four moves. I put the bug there myself."
---

I asked JetBrains Junie to write three tests. Then I tried to fool them.

I took a position with four ways to capture the king, kept the first solution and returned four copies of it. The array had the right length. Every move was legal. Every line ended with a captured king.

Would the tests pass?

I write Java and Scala for a living. When I started [Dice Chess Blitz](https://blitz.fortemate.com/), I had very little experience with front-end development. By the time we submitted our entry to the Cloud9 × JetBrains hackathon, I could play the game offline on my phone. Online, a server could replay my moves, verify my score and, if I chose, post it to a global leaderboard.

I built the game in TypeScript with help from four AI assistants. Here’s how we split the work.

| Who | Responsibility |
| :--- | :--- |
| Junie Local | Analysis and tests |
| Codex | Implementation |
| CodeRabbit | Code review |
| PR Lens | Data flow diagrams |
| **Me** | **Design and checks** |

I had to decide how the game should behave and how to check that it did. When one assistant writes the code and another writes the tests, how do I know they haven’t made the same mistake?

## A minute at the booth

In [an earlier article](https://jc.id.lv/posts/king-capture-probability-in-8-microseconds/) I calculated the probability of capturing a king *before* rolling the dice. For the [hackathon](https://cloud9.devpost.com/) I wanted to see how quickly a human could spot the capture *after* the roll.

I’ve played Dice Chess for years. With a few seconds left on the clock, I sometimes get so busy trying to save my own king that I miss a chance to take my opponent’s and win on the spot.

Imagine walking up to a screen at a gaming event. You get a position, three dice and a minute on the clock. Each die lets you move one white piece of the type shown. You choose the order. How many black kings can you capture in a minute?

My first idea was to count kings. Then I played a position where I could take the king in one move or spend two moves getting there. Why should both be worth the same?

You earn three points for taking the shortest route, even if it takes all three dice. Each extra move costs a point, so a capture is always worth at least one. Run out of legal moves without taking the king and you score zero. Either way, the next position appears immediately. The clock keeps running.

That scoring rule gave me two questions. How short is the shortest solution? And how do I know I’ve found all the equally good ones?

## A puzzle I could check on paper

Here’s the position I started with. White has a rook on a1, a knight on a4 and a king on c1. The black king is on a8. The dice show a rook (R), a knight (N) and a pawn (P).

![The knight on a4 blocks the rook on a1. Its destinations b2, b6, c3 and c5 all clear the way to the black king on a8.](/assets/img/blitz-four-knight-moves.svg)

All I need is for my own knight to kindly get out of the way.

From a4 the knight can go to **b2, b6, c3 or c5**. Pick any of them. The rook takes the king on a8. The pawn die goes unused. There isn’t a single white pawn on the board.

Now move the black king to e8. Could the rook go via e1? The white king on c1 blocks that route. Once the knight moves, we need the rook twice, first to reach a8 and then to travel along the eighth rank. Swap the pawn die for a second rook die and the four solutions come back.

Here’s what I wrote down, counting each distinct sequence of winning moves as one line.

| King | Dice | Lines | Moves |
| :--- | :--- | ---: | ---: |
| a8 | RNP | 4 | 2 |
| e8 | RNP | 0 | — |
| e8 | RNR | 4 | 3 |

I can work out every expected move on paper before I run a single line of code. You can also [watch the knight example in the demo](https://youtu.be/ZHzTZkpfYfw?t=95).

## What I gave Junie

I ran JetBrains Junie CLI with a local Qwen model on my Mac mini. I gave it the three positions and the moves I’d written down. Its job was to write Node.js tests for `winningLines`, a function that returns an array of move sequences. The solutions could come back in any order. The order of the moves *inside* a solution mattered.

While Junie worked on the tests, OpenAI Codex implemented the [TypeScript adapter](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/src/rules.ts) around our existing [Dice Chess engine](https://github.com/fortemate/dicechess-engine) in a separate session.

Here’s the heart of [Junie’s first test](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/tests/paths.test.ts#L5-L15).

```typescript
const expected = [
  ['a4b2', 'a1a8'],
  ['a4b6', 'a1a8'],
  ['a4c3', 'a1a8'],
  ['a4c5', 'a1a8'],
]
const normalize = (lines: string[][]) => lines.map((p) => p.join(',')).sort()
assert.deepEqual(normalize(result), normalize(expected))
```

The interesting detail is where the sort happens. Each line becomes a single string **before** sorting. Reversing the list of solutions is harmless. Reverse the moves inside a solution and the rook tries to jump over its own knight.

### Trying to fool the tests

So, did the four copies fool Junie’s tests? **No.** Both tests that expected four solutions failed. I ran a few more experiments on Node.js 26, changing only the results the tests received from the real engine.

| Test input | Pass | Fail |
| :--- | ---: | ---: |
| Original solutions | 3 | 0 |
| First solution only | 1 | 2 |
| First solution × 4 | 1 | 2 |
| List reversed | 3 | 0 |
| Moves reversed | 1 | 2 |
| Invented win | 2 | 1 |

One test survived every change except the last. Can you see which one?

It was the position with **zero** solutions. Slice, copy or reverse an empty array and you still have an empty array. To see that test fail, I had to invent a capture. I sent the rook via e1, straight through its own king, and gave it a second move it didn’t have.

To repeat the experiment, [check out this revision](https://github.com/fortemate/dicechess-blitz/tree/17a1c8f8d804eb5e86507c8124fc276c1fc2116f), run `npm ci` and replace the import of `winningLines` in `tests/paths.test.ts` with this wrapper.

```typescript
import { winningLines as solve } from '../src/rules.ts'

function winningLines(dfen: string) {
  const paths = solve(dfen)
  return paths.map(() => paths[0])
}
```

Run `node --test tests/paths.test.ts`. Then try each of these return statements in turn.

```typescript
return paths.slice(0, 1)
return paths.reverse()
return paths.map(line => line.reverse())
return paths.length ? paths : [['a1e1', 'e1e8']]
```

This is a small exercise in manual mutation testing. The second line is a control. A test that failed on `paths.reverse()` would be enforcing an order I never promised.

### Why keep two searches?

To score a capture, I compare the number of moves the player used with the minimum possible. The black king stays put throughout White’s turn, so `shortestCapture` searches the legal move tree one level at a time and stops at the first move that lands on the king’s square.

In the test suite I can afford to enumerate every winning line and take the minimum length. [One test does this for every puzzle](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/tests/game.test.ts#L7-L19).

```mermaid
flowchart TD
    T["Legal turn tree"] --> B["Breadth-first search"]
    T --> D["Enumerate winning lines"]
    B --> F["First capture depth"]
    D --> M["Minimum line length"]
    F --> E{"Equal?"}
    M --> E
    E -->|Yes| P["Puzzle passes this check"]
    E -->|No| X["Report the position"]
```

Both searches depend on the same tree. If the engine leaves out a branch, they can agree and still be wrong. That’s why I keep those four knight moves in the test.

## How many knights does it take to overflow the stack?

The first version had 30 hand-crafted puzzles. To get to [2,000 puzzles](https://github.com/fortemate/dicechess-blitz#difficulty-waves), we added 1,970 positions from games between human players. I needed a way to sift through candidates. Junie wrote a helper for my offline analyser that identifies which pieces move, and in what order, in the shortest solutions. All 44 tests passed.

Then [CodeRabbit gave me 31 white knights](https://github.com/fortemate/dicechess-blitz/pull/29#discussion_r4984532564).

It put the black king on d5 and rolled three knights. No game could have produced that board, but the analyser accepted it. The engine found 167,939 ways to take the king. Then Node.js reported `RangeError: Maximum call stack size exceeded`.

How do you run out of stack searching a tree only three moves deep?

Here’s [the line that failed](https://github.com/fortemate/dicechess-blitz/blob/68d6b2638da05e632b6ec5e7af3b5c10a10ff457/scripts/motifs.ts#L15).

```typescript
const minLen = Math.min(...lines.map((l) => l.length))
```

The search had already finished. Those three dots passed 167,939 arguments to a single function call. The search had even returned the minimum I was trying to calculate.

My analyser reads one position per line and writes one JSON record for each. I asked Codex to [write a regression test](https://github.com/fortemate/dicechess-blitz/blob/ef62e1eb482d246694e58bd1de8bb6a3ab66503d/tests/candidate.test.ts#L84-L99) that sends it an easy position, the 31 knights, then the easy position again. On both Node.js 24 and 26, the original code printed the first record and crashed. Once the helper [used the minimum we already had](https://github.com/fortemate/dicechess-blitz/commit/ef62e1eb482d246694e58bd1de8bb6a3ab66503d), all three records came back.

Even here I can check the shortest solutions on paper. Put a finger on d5 and count the squares a knight could reach from there. All eight hold white knights. Each can take the king in one move.

My favourite line in this test is the third one. The second tells me the analyser can handle that ridiculous board. The third tells me I’ll get the rest of my puzzle collection back.

## 365 days and four moves

In [Daily Challenge](https://blitz.fortemate.com/#daily), everyone gets the same sequence of puzzles. Each browser profile gets one scored attempt per UTC day. Suppose you take the first king and I miss. You’re ahead on points. Should we still get the same second puzzle?

Of course. I asked Junie to build the generator and test it. [One proposed test](https://github.com/fortemate/dicechess-blitz/blob/main/AI_SHOWCASE.md#two-players-one-sequence) described two players. One captured five kings. The other missed a few.

I looked at the moves. There weren’t any.

Both players called `next()` five times. That tells me whether two copies of the generator agree. It tells me nothing about how many times the game calls `next()` after a miss.

In the [revised test](https://github.com/fortemate/dicechess-blitz/blob/e47827f9ea4f53a0091f83c85f380aa93d98c09e/tests/daily.test.ts#L91-L111), two instances of `Game` start with the same board and dice. You play the white rook from f3 to f7 and take the king. I play three moves and miss.

| Who | Moves | Pts |
| :--- | :--- | ---: |
| You | f3–f7 | 3 |
| Me | f3–f4, b3–b4, c2–a1 | 0 |

At that point the test compares the next board and dice. I don’t need to know which puzzle comes second. I only need to know that we both see it.

To see whether the test would catch a mistake, I made one in a throwaway copy of [the game](https://github.com/fortemate/dicechess-blitz/blob/e47827f9ea4f53a0091f83c85f380aa93d98c09e/src/game.ts#L68-L72). I added a second call to `this.advance()` after a miss. You went on to puzzle two. I skipped straight to puzzle three.

I ran `node --test tests/daily.test.ts`. Seven of the eight tests still passed, including [the one that checked 100 draws a day for 365 days](https://github.com/fortemate/dicechess-blitz/blob/e47827f9ea4f53a0091f83c85f380aa93d98c09e/tests/daily.test.ts#L52-L70). It exercised the generator without playing a move.

The test that caught me needed just four moves.

## How to lose a score in three characters

In Booth Mode, spectators can watch a second screen showing the game and the day’s top five scores at that booth. A player enters a nickname, plays for a minute and expects to see a good score on the big screen.

[CodeRabbit found a way to lose that score](https://github.com/fortemate/dicechess-blitz/pull/8#discussion_r4968565904) with three characters. Here’s a simplified version of the nickname filter.

```javascript
const clean = s => s.normalize('NFKC').replaceAll(/[^\p{L}\p{M}\p{N} _-]/gu, '')

const once = clean('A<\u030A')
const twice = clean(once)

console.log(once, twice)                // Å Å
console.log(once.length, twice.length)  // 2 1
console.log(once === twice)             // false
```

The third character is a combining ring above. The first time through, the less-than sign keeps the A and the ring apart during normalisation. The filter then removes the sign. On the second pass the A and the ring are neighbours, so normalisation combines them into a single character.

The game cleaned the name on entry. The leaderboard checked that the name was already clean before accepting the score. It expected `clean(clean(s)) === clean(s)`. The two names looked identical, but the leaderboard rejected the score.

[One more normalisation after filtering](https://github.com/fortemate/dicechess-blitz/commit/8c4a0eb3985a85822241872cec0d3327eb43824f) fixed it. The regression test submits a score under the cleaned name, then a lower score under `å`. The board must keep one entry with the higher score.

CodeRabbit also [spotted a test that could fail at midnight](https://github.com/fortemate/dicechess-blitz/pull/8#discussion_r4968565882). A browser test played two rounds and expected both scores on the same day’s board. I set its clock to local noon and kept a separate test for the change of day.

## What happens to player 51?

When a new player opens the Daily Challenge preview, the server can delete up to 50 expired profiles. It must keep any profile that still has a regular game attached.

[CodeRabbit asked](https://github.com/fortemate/dicechess-blitz/pull/34#discussion_r4986693248) what would happen if the oldest 50 profiles all had games attached. My query picked 50, then checked which ones it could delete. It could pick the same 50 forever.

For [the regression test](https://github.com/fortemate/dicechess-blitz/blob/cef73dcbae8f09fff8a9025e3d572c5933cbeb0a/worker-tests/daily.test.mjs#L130-L150) Codex and I used 105 expired profiles in a local Cloudflare D1 database. The oldest 50 had games attached. Of the 55 we could safely delete, how many should remain after one visit?

- **55** with the original query. All 50 candidates were protected.
- **5** after Codex [moved the eligibility check before `LIMIT 50`](https://github.com/fortemate/dicechess-blitz/commit/cef73dcbae8f09fff8a9025e3d572c5933cbeb0a).
- **0** when I deliberately removed the limit.

Those five survivors tell me whether the server knows when to stop. A test with just one eligible profile would have missed the last mistake.

## Whose three points are these?

All 158 tests had passed on [this revision](https://github.com/fortemate/dicechess-blitz/commit/c591af05b4c9e58a40d57f13edd10fe0e5480a99). CodeRabbit came back with three comments, all marked *Minor*.

I could see [one problem](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916910) on a phone. The words “Daily leaderboard” took up about 91 pixels on a button 38 pixels wide. The browser test had happily clicked it.

[Another](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916914) took two midnights. If I left Monday’s result open until Wednesday, the server would reject a request for Monday’s leaderboard. “Try again” would ask for Monday again.

For [the third](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916917), I needed two tabs in a fresh browser profile.

Blitz lets you play without signing up. The server gives your browser a token so you can come back and post your score later. Two tabs share the same storage. What if both ask for a profile before either has received one?

```mermaid
sequenceDiagram
    participant P as Play tab
    participant S as Server
    participant D as Daily tab
    participant B as Browser storage
    P->>S: Start a round without a token
    D->>S: Check Daily without a token
    S-->>D: Profile A
    D->>B: Save A
    S-->>P: Profile B
    P->>B: Replace A with B
    D->>B: Which profile owns my score?
    B-->>D: B
    D->>S: Look up my score as B
```

Codex [wrote a Playwright test](https://github.com/fortemate/dicechess-blitz/blob/beac900941e6119df77622d542c3ef0a650ce96d/e2e/daily.spec.ts#L324-L372) that delayed the response to the Play tab until the Daily tab displayed a three-point result for A. Then Play received B’s token and overwrote A’s in storage.

I wanted the test to reach the Post button, so the mock server returned the same three points whichever token it received.

On the first run, the player appeared on the leaderboard with three points. **The test failed.**

Both requests carried B’s token, first to read the private score and then to publish it. The real server would have withheld A’s score on the first request. A test that checked only the points on the screen would have passed.

[The fix](https://github.com/fortemate/dicechess-blitz/commit/beac900941e6119df77622d542c3ef0a650ce96d) gives Play one chance to retry with A’s token within the original 800 milliseconds. If time runs out, the round runs locally.

What I got from CodeRabbit here was an order of events. With Playwright I could make the second request finish first, every time.

## What a diagram can tell me

PR Lens [drew the data flow for Booth Mode](https://github.com/fortemate/dicechess-blitz/pull/8#issuecomment-7819676806). I had one question for that diagram. With the game running on one screen and a countdown visible on another, how many clocks are ticking?

One. The game window owns the clock and writes the scores. You can close [the spectator window](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/src/spectator.ts) and the player can finish the round.

It’s tempting to compare what the two reviewers caught. By the time PR Lens reviewed Booth Mode, we’d already fixed the nickname bug CodeRabbit found. They saw different versions of the code.

### Two buttons, one score

PR Lens [drew another diagram](https://github.com/fortemate/dicechess-blitz/pull/20#issuecomment-7840526943) when we added the global leaderboard. This time my question was about two buttons, **Share result** and **Post to leaderboard**. If I send a friend a link to my best round, will everyone else see me on the leaderboard?

For a verified round, the server has already picked the seed, replayed my moves and counted the points. Both buttons refer to that same round. Here’s my shorter version of what happens next, following [a test against a fresh local database](https://github.com/fortemate/dicechess-blitz/blob/94f18dd130910bb33c8484d17270e40cc5383b03/worker-tests/leaderboard.test.mjs#L53-L73).

```mermaid
sequenceDiagram
    participant T as Test
    participant W as Game server
    T->>W: Finish a one-move capture
    W-->>T: 3 points
    T->>W: Create a share link
    W-->>T: Link ID
    T->>W: Read the all-time board
    W-->>T: Empty
    T->>W: Post with the link ID
    W-->>T: Rejected
    T->>W: Post with the run ID
    W-->>T: First place, 3 points
```

Look at the empty parentheses in `assert.deepEqual((await list()).all, [])`. The test calls `list()` as a stranger, without my credentials. By then I have a perfectly good link to send my friend. The public board is still empty.

The test then keeps the player’s valid credentials and swaps the run ID for the link ID. The server rejects the request. With the original run ID and a nickname, those same three points take first place. Admittedly, the competition is rather thin.

PR Lens showed me where the two paths diverged. That empty array told me what a stranger could see.

## A green build and a missing label

[Codex spotted a similar trap](https://github.com/fortemate/dicechess-blitz/pull/10#discussion_r4968752620) in our GitHub Actions workflow. We label pull requests by file path and by branch name. After I changed the workflow trigger, [GitHub’s labeler](https://github.com/actions/labeler/blob/bf12e9b00b37c5c0ca2b87b79b2daf7891dbda13/src/branch.ts#L28-L38) could still look up the files by PR number, but the new event no longer supplied the branch name where the labeler expected it.

To check [the fix](https://github.com/fortemate/dicechess-blitz/commit/6e13b298943f20f54244f9751f3ac9dc3d6402e2), I opened [a PR that changed only the README](https://github.com/fortemate/dicechess-blitz/pull/11) on a branch called `ci/document-pr-labels`. It earned `documentation` for the file and `ci-cd` for the branch. A workflow file could have earned `ci-cd` all by itself. The README couldn’t.

## Who supplied the answer?

When I [wrote about a Forth interpreter](https://jc.id.lv/posts/all-tests-green-still-wrong/), all 46 tests passed. A mentor supplied the tiny program that exposed my mistake.

With Blitz, I keep coming back to the same question. **Where did the expected answer come from?**

For the knight, I could count the squares on the board. For Daily Challenge, I didn’t need to know the next position. I knew two players had to see the same one. For the leaderboard, I had to decide what a stranger should be able to see.

There’s a second question I now ask when I read a test. *What would I have to break to make this fail?* Sometimes it takes just one extra call to `advance()`.

Junie could write the tests while Codex worked on the adapter because the four squares were already on paper. If I’d asked the engine for the expected moves as well, I could have lost three perfectly good solutions and still had a green build.

---

[Play Dice Chess Blitz](https://blitz.fortemate.com/) · [Watch the demo](https://youtu.be/ZHzTZkpfYfw) · [Browse the source](https://github.com/fortemate/dicechess-blitz) · [View the Devpost entry](https://devpost.com/software/dice-chess-blitz)
