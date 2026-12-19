---
layout: post
title: "One Developer, Four AI Assistants, and a 60-Second Chess Game"
categories: [Dice Chess, Development]
tags: [dice-chess, gamedev, testing, jetbrains, junie, typescript, code-review]
mermaid: true
description: "A knight can move four ways. Would the tests written by a local AI notice if my chess engine returned the same move four times?"
---

I asked JetBrains Junie to write three tests. Then I tried to fool them.

I took a position with four ways to capture the king, kept the first solution and returned four copies of it. The length of the array was right. Every move was legal. Every line ended with a captured king.

Would the tests pass?

I was building a game with four AI assistants. Junie wrote those tests, Codex worked on the game and reviewed changes, CodeRabbit looked for mistakes, and PR Lens drew diagrams of the changes. I wanted to know which parts of their work I could check for myself.

## A minute at the booth

In [an earlier article](https://jc.id.lv/posts/king-capture-probability-in-8-microseconds/) I was trying to calculate the probability of capturing a king before rolling the dice. For the [Cloud9 × JetBrains hackathon](https://cloud9.devpost.com/), I wanted to see how quickly a human could find the capture *after* the roll.

That became [Dice Chess Blitz](https://blitz.fortemate.com/). Imagine walking up to a screen at a gaming event. You get a position, three dice and a minute on the clock. Each die lets you move a piece of the indicated type once. You choose the order. Capture the black king and the next position appears immediately. The clock keeps running.

My first idea was to count kings. Then I played a position where I could take the king in one move or spend two moves getting there. Why should both be worth the same?

I settled on three points for a shortest capture, minus one for each extra move, with a minimum of one point. If a puzzle needs all three dice, solving it in three moves earns the full three points.

That little scoring rule gave me two questions. How short is the shortest solution? And how do I know I found all the equally good ones?

## A puzzle I could check on paper

Here is the position I used for the tests. White has a rook on a1, a knight on a4 and a king on c1. The black king is on a8. The dice show rook, knight and pawn.

![The knight on a4 blocks the rook on a1. Its destinations b2, b6, c3 and c5 all clear the way to the black king on a8.](/assets/img/blitz-four-knight-moves.svg)

The rook would have a very easy job if my own knight would kindly get out of the way.

From a4 the knight can go to **b2, b6, c3 or c5**. Pick any of them. The rook takes the king on a8. The pawn die goes unused. There isn't a single white pawn on the board.

Now move the black king to e8. Could the rook go via e1? Look at the white king on c1. It blocks that route. We need the rook twice, once to reach a8 and once to travel along the eighth rank. Swap the pawn die for a second rook die and the four solutions come back.

| Black king | Dice | Winning lines | Moves per win |
| :--- | :--- | ---: | ---: |
| a8 | Rook, knight, pawn | 4 | 2 |
| e8 | Rook, knight, pawn | 0 | — |
| e8 | Rook, knight, rook | 4 | 3 |

I like this example because I can work out every expected move without running a single line of the engine.

## What I gave Junie

I ran JetBrains Junie CLI with a local Qwen model on my Mac mini. I gave it the positions and the expected moves. Its job was to write Node tests for `winningLines`, a function that returns an array of move sequences. The order of the solutions could change. The order of the moves *inside* a solution mattered.

In another session, Codex implemented the [TypeScript adapter](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/src/rules.ts) around our existing [Dice Chess engine](https://github.com/fortemate/dicechess-engine). That split let me specify the examples once and work on the implementation while Junie translated them into executable checks.

Here is the heart of [Junie's first test](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/tests/paths.test.ts#L5-L15).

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

The interesting detail is where the sort happens. Each line becomes a single string **before** sorting. Reversing the list of solutions is harmless. Reversing the moves in a solution would have the rook trying to jump over its own knight.

### Trying to fool the tests

I ran the three tests against the real engine, changing only the value returned to the tests. I left the game code alone. Here are the results with Node.js 26.

| What the tests received | Passed | Failed |
| :--- | ---: | ---: |
| All the original lines | 3 | 0 |
| Only the first line, if any | 1 | 2 |
| The first line repeated to preserve the count | 1 | 2 |
| All the lines in reverse list order | 3 | 0 |

The same test survived both deliberate faults. Can you see which one?

It was the position with **zero** solutions. Take the first element of an empty array with `slice(0, 1)` or map over it and you still have an empty array. That test asks an entirely different question. Can the engine invent a capture when it has only one rook die?

To repeat the experiment, [check out the game](https://github.com/fortemate/dicechess-blitz/tree/17a1c8f8d804eb5e86507c8124fc276c1fc2116f), run `npm ci` and replace the import of `winningLines` in `tests/paths.test.ts` with this wrapper.

```typescript
import { winningLines as solve } from '../src/rules.ts'

function winningLines(dfen: string) {
  const paths = solve(dfen)
  return paths.map(() => paths[0])
}
```

Run `node --test tests/paths.test.ts`. Try `return paths.slice(0, 1)` and `return paths.reverse()` in turn. This is a small manual mutation test. The last change is a control. A test that failed on it would be enforcing an ordering I never promised.

### Why keep two searches?

During a game I only need the minimum number of moves. The black king stays put throughout White's turn, so `shortestCapture` searches the legal move tree one level at a time and stops at the first move that lands on the king's square.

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

Both searches depend on the same legal turn tree. If the engine leaves out a branch, they can agree and still be wrong. That is why I want to keep those four knight moves written down by hand.

## How many knights does it take to overflow the stack?

For my next knight puzzle, [CodeRabbit gave me 31 white knights](https://github.com/fortemate/dicechess-blitz/pull/29#discussion_r4984532564).

I was expanding the puzzle collection. My offline analyser reads one position per line and writes one JSON record for each. Junie Local wrote the helper that works out which pieces move, and in what order, in the shortest solutions. All 44 tests passed.

CodeRabbit put the black king on d5 and rolled three knights. No game could possibly have produced that board, but the analyser accepted it. The engine found 167,939 ways to take the king. Then Node.js reported `RangeError: Maximum call stack size exceeded`.

How do you run out of stack searching a tree only three moves deep?

Here is [the line that failed](https://github.com/fortemate/dicechess-blitz/blob/68d6b2638da05e632b6ec5e7af3b5c10a10ff457/scripts/motifs.ts#L15).

```typescript
const minLen = Math.min(...lines.map((l) => l.length))
```

The search had already finished. Those three dots passed 167,939 arguments to a single function call. And I could have saved myself the trouble. The search had returned the minimum along with the count.

I asked Codex to [turn the example into a regression test](https://github.com/fortemate/dicechess-blitz/blob/ef62e1eb482d246694e58bd1de8bb6a3ab66503d/tests/candidate.test.ts#L84-L99). The test feeds the command-line tool a trivial position, the 31 knights, then the same trivial position again. On both Node.js 24 and 26, the original code printed the first record and crashed. Once the helper [used the minimum we already had](https://github.com/fortemate/dicechess-blitz/commit/ef62e1eb482d246694e58bd1de8bb6a3ab66503d), all three records came back.

I can still check the shortest solutions on paper. Put a finger on d5 and count the squares a knight could reach from there. All eight hold white knights. Each can take the king in one move.

The line I care most about in this test is the third one. If I'd tested the knights alone, I'd know whether the analyser could handle that ridiculous board. The third line tells me whether I get the rest of my puzzle collection back.

## How to lose a score in three characters

For Booth Mode I added a daily leaderboard and a second window for spectators. A player enters a nickname, plays for a minute and expects to see the result on the big screen.

[CodeRabbit found a way to lose that score](https://github.com/fortemate/dicechess-blitz/pull/8#discussion_r4968565904) with three characters. Here is a reduced version of the original nickname filter.

```javascript
const clean = s => s.normalize('NFKC').replaceAll(/[^\p{L}\p{M}\p{N} _-]/gu, '')

const once = clean('A<\u030A')
const twice = clean(once)

console.log(once, twice)                // Å Å
console.log(once.length, twice.length)  // 2 1
console.log(once === twice)             // false
```

The third character is a combining ring above. On the first pass, the less-than sign keeps the ring apart from the A during normalization. The filter then removes the sign. On the second pass the A and the ring are neighbours, and normalization combines them into a single character.

The game cleaned the name on entry. The leaderboard checked that the name was already clean before accepting the score. It quite reasonably expected `clean(clean(s)) === clean(s)`. The filter had broken that promise.

[The fix](https://github.com/fortemate/dicechess-blitz/commit/8c4a0eb3985a85822241872cec0d3327eb43824f) was one extra normalization after filtering. The regression test submits a score under the cleaned name, then a lower score under `å`, and checks that the board keeps a single entry with the better score.

CodeRabbit also [spotted a midnight problem](https://github.com/fortemate/dicechess-blitz/pull/8#discussion_r4968565882). A browser test playing two rounds could cross midnight and lose yesterday's first score. In that case the leaderboard was doing exactly what I had asked. I set the test clock to local noon and kept a separate test for the change of day.

## What happens to player 51?

Everyone gets the same puzzles in the Daily Challenge and one attempt per day. When a new player opens the preview, the server creates a temporary profile and deletes up to 50 expired ones. It has to keep any profile that still has a regular game attached.

[CodeRabbit asked what would happen](https://github.com/fortemate/dicechess-blitz/pull/34#discussion_r4986693248) if all 50 profiles my query picked had games attached. It would spare all 50. On the next visit it could pick exactly the same 50 again. Player 51 could wait forever.

CodeRabbit tried 55 expired profiles in SQLite. I asked Codex to turn the review into regression tests. For [the cleanup test](https://github.com/fortemate/dicechess-blitz/blob/cef73dcbae8f09fff8a9025e3d572c5933cbeb0a/worker-tests/daily.test.mjs#L130-L150) we used **105** expired profiles in a local D1 database. The oldest 50 had games attached. That left 55 we could safely delete.

How many of those 55 should still be there after one visit?

Five. The first run left all 55. Codex [moved the check for attached games](https://github.com/fortemate/dicechess-blitz/commit/cef73dcbae8f09fff8a9025e3d572c5933cbeb0a) inside the query that picks the candidates, before `LIMIT 50`. Now the first visit left five and the second cleared them. All 50 games survived.

Then I tried to fool this test too. In a throwaway copy I removed `LIMIT 50` altogether.

| Expired profiles | Safe to delete | Expected left after one visit | Actually left | Test |
| ---: | ---: | ---: | ---: | :--- |
| 55 | 5 | 0 | 0 | Passed |
| 105 | 55 | 5 | 0 | Failed |

Those five survivors tell me whether the server knows when to stop.

[CodeRabbit's second question](https://github.com/fortemate/dicechess-blitz/pull/34#discussion_r4986693253) was about the minute I spend playing. What if a new server version changes how it replays my moves halfway through my round? The new server reported `started` while refusing to resume the game. [The test](https://github.com/fortemate/dicechess-blitz/blob/cef73dcbae8f09fff8a9025e3d572c5933cbeb0a/worker-tests/daily.test.mjs#L111-L128) now expects `unavailable`. Then it lets the original server finish the round and asks the new one again. This time I want my score. Reading a verified result requires no replay.

## Whose three points are these?

All 158 tests had passed on [the revision CodeRabbit reviewed](https://github.com/fortemate/dicechess-blitz/commit/c591af05b4c9e58a40d57f13edd10fe0e5480a99). CodeRabbit came back with three comments, all marked *Minor*.

I could see [one of them](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916910) on a phone. We had put the words “Daily leaderboard” on a button meant for an icon. The text measured about 91 pixels across. The button was 38 pixels wide. The browser test had happily clicked it.

[Another](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916914) took two midnights. Leave Monday’s result open until Wednesday and the server would reject the request for Monday’s leaderboard. “Try again” would ask for Monday again.

For [the third one](https://github.com/fortemate/dicechess-blitz/pull/36#discussion_r4986916917), I needed two tabs and a first-time visitor.

Blitz lets you play without signing up. The server gives your browser a token so you can come back and post your score later. Two tabs share the same browser storage. What if both ask for a profile before either has received one?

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

Codex [wrote a Playwright test](https://github.com/fortemate/dicechess-blitz/blob/beac900941e6119df77622d542c3ef0a650ce96d/e2e/daily.spec.ts#L324-L372) that held back the Play response until the Daily tab displayed a three-point result for A. The mock server deliberately returned the same three points whichever token it received. I wanted the test to get all the way to the Post button.

On the first run, the player appeared on the leaderboard with three points. The test failed.

Both requests, the one to read the private score and the one to publish it, carried B’s token. The real server would have withheld A’s score at the first request. A test that checked only the points on the screen would have passed.

[The fix](https://github.com/fortemate/dicechess-blitz/commit/beac900941e6119df77622d542c3ef0a650ce96d) gives Play one chance to start again with A’s token, within the original 800 milliseconds. If time runs out, the round runs locally. Now both requests carry A’s token.

The most useful thing CodeRabbit supplied here was an order of events. I could make the second request finish first, every time.

## What a diagram can tell me

My fourth assistant, PR Lens, [drew the architecture and data flow for Booth Mode](https://github.com/fortemate/dicechess-blitz/pull/8#issuecomment-7819676806). I had a very specific question for that diagram. With a game running on one screen and a countdown visible on another, how many clocks are ticking?

[The spectator window](https://github.com/fortemate/dicechess-blitz/blob/17a1c8f8d804eb5e86507c8124fc276c1fc2116f/src/spectator.ts) is a second view. The game window owns the clock and writes the scores. Close the spectator window and the player can finish the round.

I'm still evaluating PR Lens. Its review covers the revision that already includes the nickname fix. Comparing its findings with CodeRabbit's earlier review would mean comparing two different versions of the code.

### Two buttons, one score

When I added the [global leaderboard](https://github.com/fortemate/dicechess-blitz/pull/20), PR Lens [drew the data flow again](https://github.com/fortemate/dicechess-blitz/pull/20#issuecomment-7840526943). This time I had a question about two buttons. If I send a friend a link to my best round, will everyone else see me on the leaderboard?

The server already knows the score. It picked the seed, replayed my moves and counted the points. Both buttons refer to that same round. The interesting part of the diagram is the fork after verification.

Here is my shorter version of the flow, following [one test against a fresh local database](https://github.com/fortemate/dicechess-blitz/blob/94f18dd130910bb33c8484d17270e40cc5383b03/worker-tests/leaderboard.test.mjs#L53-L73).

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

My favourite line in that test is `assert.deepEqual((await list()).all, [])`. See the empty parentheses in `list()`? The test reads the board as a stranger, without my credentials. By then I have a perfectly good link to send my friend. The public board is still empty.

The next check is even more specific. The test keeps the player's valid credentials and swaps the run ID for the link ID. The server rejects the request. With the original run ID and a nickname, those same three points take first place. Admittedly, the competition is rather thin.

PR Lens showed me where the two paths diverged. That empty array told me what a stranger could see.

## A green build and a missing label

Codex also reviewed pull requests. In [one of them](https://github.com/fortemate/dicechess-blitz/pull/10#discussion_r4968752620) it caught a mistake in the automation around the game.

I had moved PR labeling to a workflow triggered by the start of CI. I looked up the correct pull request number and passed it to GitHub's labeler. The build passed. The labeler could now find the changed files. What about the branch name?

The [version we used](https://github.com/actions/labeler/blob/bf12e9b00b37c5c0ca2b87b79b2daf7891dbda13/src/branch.ts#L28-L38) read the branch from the pull request event payload. A workflow run has a different payload. Passing the PR number didn't put the missing field back.

After [fixing the workflow](https://github.com/fortemate/dicechess-blitz/commit/6e13b298943f20f54244f9751f3ac9dc3d6402e2), I opened [a PR that changed only the README](https://github.com/fortemate/dicechess-blitz/pull/11) on a branch called `ci/document-pr-labels`. GitHub Actions added `documentation` for the file and `ci-cd` for the branch. If I had edited a workflow file instead, I could have got `ci-cd` for the wrong reason and missed the bug again.

## Who supplied the answer?

When I [wrote about a Forth interpreter](https://jc.id.lv/posts/all-tests-green-still-wrong/), all 46 tests passed. A mentor supplied the tiny program that exposed my mistake.

With Blitz, I keep coming back to the same question. Where did the expected answer come from?

For the knight, I could count the squares on the board. For the nickname, CodeRabbit supplied an input I would never have thought to type. For the labeler, the trick was choosing a file that couldn't earn the branch label on its own.

Junie could write the tests while Codex worked on the adapter because the four squares were already on paper. If I had asked the engine for the expected moves as well, I could have lost three perfectly good solutions and still had a green build.
