Title: Advent of Code 2026: Day 1: Stones
Date: 2026-12-09 23:45
Category: Computer Science
Tags: advent of code, esoteric languages, stones, python, programming

[Stones](https://github.com/zphixon/stones) is an esoteric programming
language in which every command slides a colored stone across a 12 by 6
board. The color, direction, and distance of the slide decide what the
command does. Here is the number 200:

```
red down two red down two yellow up red up three yellow up
```

`red down two` pushes a 5, `red up three` pushes an 8, and `yellow up`
multiplies, so the line computes 5 x 5 x 8.

My [Day 1 solution](https://github.com/charlesreid1/aoc26/blob/main/Day-01/Stones/solution.stn)
for Advent of Code 2026 is written in Stones. The
[Day 1 viewer](https://charlesreid1.github.io/aoc26/day1/index.html#tape=part1&f=0&speed=200)
plays the program back one command at a time, on the problem's example or
on a larger list of 260 IDs, and shows the board, the circle of counters,
the stack, and the input as the program runs.

[![Screenshot of the Day 1 Stones viewer counting the larger input, showing the tape deck, the board, the circle of counters, the command panel, the stack, and the input](images/aoc26-day1-stones-viewer.png)](https://charlesreid1.github.io/aoc26/day1/index.html#tape=part1&f=0&speed=200)

## The Problem

[Day 1](https://adventofcode.com/2026/day/1) hands you a long list of ID
numbers and asks for the product of the three most common IDs. In the
example list of 21 IDs, 57 appears six times, 43 appears five times, and
76 appears four times, so the answer is 57 x 43 x 76 = 186276.

In Python, a `Counter` from the `collections` module does the counting:

```python
from collections import Counter
ids = [int(line) for line in open("input")]
print(Counter(ids).most_common(3))
```

On the example, the script prints `[(57, 6), (43, 5), (76, 4)]`, each ID
paired with its count. Stones has no dictionaries, no named variables, and
no constant bigger than 9.

## The Six Stones

A Stones program starts with the six stones in fixed cells, shown here in
the field panel of the Day 1 viewer before the first command runs:

![The Day 1 viewer before the first command, with blue, orange, red, green, yellow, and purple in their starting cells on the 12 by 6 field](images/aoc26-day1-viewer-start.png)

Each color has a job:

* **Red** pushes a constant: a digit from 0 to 9, true, or false.
* **Orange** handles arrays and comparisons.
* **Yellow** does arithmetic. Up multiplies, down adds, left subtracts,
  and right divides.
* **Green** works on the stack. Up rolls (buries the top value at a given
  depth), down duplicates, left drops, and right is a logical not.
* **Blue** reads input and prints output.
* **Purple** runs the control flow: `if`, `else`, `while`, and the end of a
  block.

The grid is periodic, meaning a stone that slides off one edge of the board
comes back on the opposite side.

## Collisions

Two stones cannot share a cell. Each color has a weight, and from lightest
to heaviest the order is red, orange, yellow, green, blue, purple. When a
stone moves into a lighter stone, the lighter stone gets shoved along and
runs its own command first. When a stone moves into a heavier stone, the
move stops short, and the command is shortened or lost.

Take three commands, starting from the opening position:

```
red right two
red down one
yellow up
```

On paper, the program pushes 7, pushes 1, and multiplies to get 7. But the
first two commands park red directly above yellow. `yellow up` shoves red
up one cell, which pushes a 0, and then yellow multiplies 1 by 0. The
stack ends up holding 7 and 0.

The effect of a command depends on where the other stones are sitting, and
their positions depend on every command that has already run, including
which branches the program took and how many times each loop went around.

## Lanes

The Day 1 program avoids collisions by giving each stone its own lane.
Inside a loop, red, orange, green, and blue only move up and down, so each
of the four stays in its own column and never meets another stone,
whichever branches run.

Lanes have a price. Red's vertical moves push only 0, 1, 4, 5, 8, and 9,
so the program builds a 2 as 1 + 1. Subtraction and division move yellow
sideways, so the program pairs each subtraction with a division, and
yellow steps one column over and one column back.

Purple is the hardest stone to keep in place, because `while` and the end
of a loop are sideways moves. Each trip back to the top of a loop carries
purple one column east, and a loop with 200 passes would drag purple
through every other stone's lane. The program cancels the drift with a
second loop, placed inside the first loop, that never runs:

```
red up one red down one orange up two purple left purple right orange up one
```

In C, that line would be `while (0 == 1) {}`. The `while` moves purple one
column west, the condition is false, and the program skips the empty body.
A false `while` in Stones also skips the first command after the loop, so
the `orange up one` at the end is there to be skipped.

The viewer's field panel marks every cell each stone has visited. Partway
through the loop that builds the circle of counters, purple's trail fills
columns 8 and 9:

![The field panel partway through the loop that builds the circle of counters, with purple's trail in columns 8 and 9, red's in column 2, orange's in column 1, and green's in column 11](images/aoc26-day1-viewer-trails.png)

Purple started in column 10, and the loop's `while` moved purple west to
column 9. On every pass, the nudge steps purple west to column 8, and the
end of the loop steps purple back east to column 9. The `if` and `else`
commands move purple up and down, so purple's trail covers every row of
both columns. The other trails stay in their lanes: red in column 2, orange
in column 1, and green in column 11.

When the loop finishes, purple sits in column 9, one column west of where
the loop started. The program follows the loop with an empty loop that goes
around twice with no nudge, which moves purple one column east, back to
column 10. Every loop in the program has to leave purple in a column the
program can predict, so that purple never drifts into another stone's lane.

## Program Phases

The Day 1 program has 1,039 commands. On the viewer's larger input of 260
IDs, the run executes 896,945 commands in five phases: setup, building the
circle of counters, counting the IDs, ranking the counts, and printing the
answer. The viewer's tape deck draws the whole run as one strip and the
commands near the playhead as a second strip, with one block per command in
the color of the stone that moved. For the command under the playhead, the
command panel shows the stone instruction, the job of that stone, the
phase, what the command computed, the comment on its source line, and the
command that runs next:

![The Day 1 viewer at step 787,532 of 896,945 on the larger input, in the rank phase, where green up buries the top value 2 deep and the next command is red down one](images/aoc26-day1-viewer-rank.png)

At step 787,532 of the run, the playhead sits on `green up`, command 900 of
the program's 1,039, in the phase that ranks the counts. `green up` is a
roll, and here the roll buries the top value of the stack 2 deep. The
comment on source line 188 is "is the top bigger?", and the next command,
`red down one`, pushes a 1. In the stack panel, A, B, and C are the three
most common IDs found so far, each stored together with its count.

## Counters in a Circle

The program keeps a counter for every ID from 0 to 999, and the counters
sit on the stack in a circle. To count an ID, the program spins the circle
until that ID's counter reaches the top, then adds 1. Each spin takes the
top counter and buries it at the bottom of the circle with `green up`.

A roll copies every value it passes, so a smaller circle spins faster. The
program packs five 12-bit counters into each 64-bit integer, which shrinks
the circle from 1000 values to 200. Packing cut the run on my input from
6.6 seconds to 0.44 seconds.

Here is one spin, with the comments moved above the code:

```
word to top
red down one green down yellow down green up red down one green down yellow down green up

bury it under the ring
red down two red down three yellow down green down yellow up red down two yellow down green up

t += 1
red down one yellow down
```

The burial depth is 201: the other 199 values in the circle, plus two
bookkeeping values that ride on top. The program computes 201 as
(5 + 9)<sup>2</sup> + 5.

Comments need no special syntax, because the interpreter ignores any word
that is not a Stones keyword. A comment that contains "one" or "up" runs as
code.

Once every ID is counted, a final pass unpacks each counter and combines it
with its ID as count x 1024 + ID, so a single comparison ranks two IDs by
count. The program keeps the three largest values, recovers each ID as the
remainder mod 1024, and prints the product.

A Python script,
[`gen.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-01/Stones/gen.py),
writes the Stones code from a library of macros, and refuses to write a
program in which a stone strays from its lane. The rest of the tricks are in
[`stones_patterns.md`](https://github.com/charlesreid1/aoc26/blob/main/stones/stones_patterns.md),
and there is a
[commented version](https://github.com/charlesreid1/aoc26/blob/main/Day-01/Stones/solution_comments.stn)
of the solution.
