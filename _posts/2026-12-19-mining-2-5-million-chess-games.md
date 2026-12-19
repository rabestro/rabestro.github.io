---
layout: post
title: "Mining 2.5 Million Chess Games to Build a 60-Second Puzzle Game"
date: 2026-12-19 07:00:00 +0200
categories: [Dice Chess, Development]
tags: [dice-chess, gamedev, typescript, algorithms, probability]
description: "Among 64,994 three-move puzzles for White, just 96 used three different dice faces. Finding out why changed the game we built."
---

“If you can take the king, take the king.”

That was one of the first pieces of advice I got when I started playing Dice Chess. Capture your opponent’s king and you win on the spot.

After several years of playing, I know when I’m most likely to miss a win. I’ve got seconds left on the clock and my king is under heavy attack. Before the dice have even landed, I’m already thinking about defence.

*Can I block that rook? Where can my king go?*

In Dice Chess, you roll three dice. Each die gives you one move with the type of piece it shows. I work out how to use my roll to get my king to safety. Then, just as I finish my turn, I look at the other king.

*I could have taken it.*

I’ve seen even top players miss a win this way. When I’m the one attacking and my opponent is down to a few seconds, I sometimes see the danger to my own king the moment their dice land. They spend the turn saving theirs. I breathe again.

I wanted to practise asking one question before spending a die on defence. *Can I take their king right now?*

That’s how we came up with [Dice Chess Blitz](https://blitz.fortemate.com/). You have 60 seconds to capture as many kings as you can. Each new position comes with a fresh roll, but the clock keeps ticking. In Blitz, at least, you know there’s a win to look for.

## How many puzzles fit in a minute?

By the time our catalogue reached 180 positions, I was wondering what a better score on a second attempt actually measured. Was I getting quicker at spotting a winning sequence, or did I remember the board? If I played two rounds and reached ten puzzles in each, how likely was I to see the same board twice?

I looked at the [opening sequence in the 180-puzzle version](https://github.com/fortemate/dicechess-blitz/blob/b3340fc3c1965169f7508d11f5767f3c78d9a4bb/src/draw.ts). Seven were one-move captures, drawn from a pool of 72. Three required two moves, drawn from another 78. None required three. The first three-move capture arrived at puzzle 18. Many players could spend an entire minute playing and never see one.

With two independent online rounds of ten puzzles each and no skips, the chance of at least one repeat was **58%**. Seeing a familiar board was more likely than getting ten fresh puzzles.

I wanted to bring that probability down and give players a chance to see a three-move win earlier. How many different ways could I make a king just hard enough to reach?

## Why the shortest win matters

Here’s a position from a real game in our catalogue. White rolls two knights and a pawn. The two knight dice let White move the same knight twice, from f4 to d3 and then straight to the black king on b4.

![White rolls two knights and a pawn. The knight jumps from f4 to d3 and captures the black king on b4.](/assets/img/blitz-knight-route.svg){: width="486" height="550" }

White can use the dice in any order. If I’m playing Black and White pushes the pawn first, I get a moment of hope. *They’ve missed it.* Two jumps later, it’s over.

Among the players I know, it’s good manners to take the king as soon as you can. We turned that bit of etiquette into a scoring rule. The shortest capture earns three points, even when it takes all three dice. Each unnecessary move costs one point. If you run out of legal moves without a capture, you get zero and the next puzzle appears.

| White’s moves | Points |
| --- | ---: |
| f4–d3, d3×b4 | 3 |
| **d5–d6**, f4–d3, d3×b4 | 2 |

Both lines win the game. If we found the second line in a game record and counted the moves, we’d put a two-move puzzle in the three-move pool. That’s why we had to solve each position ourselves.

In [an earlier post]({% post_url 2026-11-11-king-capture-probability-in-8-microseconds %}), I wanted to know the probability of taking the king before the dice landed. Here the dice had already landed. We fed the recorded board and roll to our [open-source engine](https://github.com/fortemate/dicechess-engine) and walked the tree of legal moves.

The opposing king stays on its square until the capture. The shallowest branch that lands on that square gives us the answer. We also kept track of how many distinct first moves preserve the shortest solution.

## The roll we could barely find

We started with **2,544,634 games between human players** from our Dice Chess archive. For the first pass we took White’s turns. We wanted puzzles that fit our existing tests, which allowed pawns, knights, bishops, rooks and queens on the dice.

We started by filtering the recorded turns for castling rights and en passant, then checked for both kings and three eligible dice. We solved each remaining position, discarding any tree that allowed promotion. Finally, we treated a layout and its left-right reflection as the same board.

| Remaining after each step | Count |
| --- | ---: |
| Initial filter on White’s turns | 9,318,633 |
| King and dice checks | 5,390,980 |
| Win, no promotions | 608,824 |
| Distinct layouts | 606,744 |
| New to Blitz | 606,594 |

When several rolls gave a win on the same board, we kept the one with the longest minimum solution. That choice deliberately favoured harder puzzles. These counts describe the boards we could use. They say little about how often a player gets such a roll in a game.

Of the new layouts, **64,994** needed all three moves. I wanted some variety in those moves. Could I give the player three different pieces to work with?

Only **96** of the 64,994 puzzles qualified.

We repeated the search for that particular group with Black to move. We reversed the ranks and swapped the colours, preserving the direction of pawn movement. We compared every winning sequence on the original board with its transformed counterpart. Another 110 boards survived, bringing the total to 206 under our original filters.

Only 130 of those 206 positions came from the final turn of a game won by king capture. Searching only the winning turns would have discarded 76 puzzles.

## Why the last piece has to slide

Suppose I need all three dice to win, and each shows a different piece type. The piece that takes the king must still be on the square it occupied at the start of the turn. If a knight can jump onto the king’s square at the end, it could have done so at the beginning. A pawn with a direct diagonal capture has the same property. Our rules for this collection exclude promotion.

That leaves a rook, bishop or queen, with a line that needs clearing. We checked all 206 puzzles. A rook made the capture in 75, a bishop in 60 and a queen in 71. In 28 of the 206 positions, the order of the three piece types was forced. The other 178 allowed the first two types to swap places.

Then we noticed a restriction we had imposed on ourselves. We had left the king off the dice.

## A king gets out of the way

When we allowed all six faces, the king turned out to be particularly good at getting in the way. Try this one from the [finished catalogue](https://github.com/fortemate/dicechess-blitz/blob/v0.1.0/src/positions.json). White rolls king, pawn and queen. Can you find the win before reading on?

![White rolls king, pawn and queen. White’s king on d2 and pawn on d4 block the queen on d1 from reaching the black king on d7.](/assets/img/blitz-king-clearance.svg){: width="486" height="550" }

Look up the d-file from the queen on d1. Her own king on d2 and pawn on d4 are in the way. Move the king to e2, take the pawn on e5 with the d-pawn, and the queen can capture the opposing king on d7. The first two moves can trade places. The king also has two other squares that work.

There are three destinations for the king (e1, e2 and e3) and two possible orders. That gives six solutions. On a phone, the first decision feels rather different. You have **21 legal first moves**. Three king moves and one pawn capture are the only winning choices.

That distinction is why our [puzzle analyser](https://github.com/fortemate/dicechess-blitz/blob/v0.1.0/scripts/analyze.ts) counts both complete solutions and winning first moves.

## What goes into the next minute?

Before deciding how many puzzles of each kind to keep, I wanted to know where players actually missed wins. We checked both sides in a separate sample of 158,822 games. We counted a miss when a player could take the king on the roll, played a move, left the king on the board and the game continued.

Players missed about one in five three-move chances. Two-move wins came up so often that they accounted for 5,986 of the 11,204 missed chances, more than the other two groups combined. That gave us a reason to keep plenty of both. I’ll save the question of ratings and time controls for another article.

We kept 30 original compositions and added 1,970 positions from games between human players. Of the 700 three-move puzzles, 200 roll the same piece type three times, 350 show two types and 150 show three. The three-face rolls that were so rare in the archive now make up more than a fifth of the three-move pool.

The first three-move puzzle now appears at position eight. Whether you solve it or miss it, the ninth puzzle offers a direct capture. A player who reaches ten boards gets a chance to spot a three-move win and a breather immediately afterwards.

So I went back to my original question. What are the odds of seeing a familiar board in the first ten puzzles of my next round?

Here’s how many boards the first ten draws take from each pool.

| Pool | Before | Now |
| --- | ---: | ---: |
| One move | 7 of 72 | 5 of 500 |
| Two moves | 3 of 78 | 4 of 600 |
| Two moves, narrow | 0 of 12 | 0 of 200 |
| Three moves | 0 of 18 | 1 of 700 |

We put two-move puzzles in the narrow pool when at most one in twelve legal first moves leads to a two-move win.

Take the five direct captures in the new opening. In round two, 495 of the 500 boards are fresh. If the first draw is fresh, the next one has 494 fresh boards out of 499. Multiply those fractions for all five draws and repeat for each pool.

```python
from math import prod

def overlap(pools):
    fresh = prod(
        (size - count - i) / (size - i)
        for size, count in pools
        for i in range(count)
    )
    return 1 - fresh

old = [(72, 7), (78, 3)]
new = [(500, 5), (600, 4), (700, 1)]
print(f"{overlap(old):.1%}")  # 58.1%
print(f"{overlap(new):.1%}")  # 7.6%
```

The product gives the probability of ten fresh boards. Subtracting it from one gives the probability of at least one repeat.

This model assumes independent rounds and uniform draws without replacement within each pool. It fits the way we draw puzzles for [server-verified rounds](https://github.com/fortemate/dicechess-blitz/blob/v0.1.0/src/draw.ts). Offline play remembers recent boards, so the odds there are different.

With the new catalogue and opening, the chance of a repeat fell from **58.1% to 7.6%**. I can now play a second minute with a good chance of seeing ten fresh boards.

The test I care about comes the next time my king is under attack and I’ve got seconds left on the clock. Will I look at the other king before I move? To find out whether the practice transfers, we’ll need to test players on unfamiliar boards of comparable difficulty, including positions where there’s no win to find.

For now, [try a minute of Dice Chess Blitz](https://blitz.fortemate.com/). If you get to puzzle eight, you know exactly how many dice you’ll need.
