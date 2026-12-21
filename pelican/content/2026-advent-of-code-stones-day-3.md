Title: Advent of Code 2026: Day 3: Stones
Date: 2026-12-16 23:45
Category: Computer Science
Tags: advent of code, esoteric languages, stones, python, programming, arrays

For Advent of Code 2026 Day 3, I wrote
[two programs](https://github.com/charlesreid1/aoc26/tree/main/Day-03/Stones)
in [Stones](https://github.com/zphixon/stones), with 932 commands for part 1
and 1,653 commands for part 2. They are the first programs in this series
that read an array inside a loop. Stones is the esoteric language from the
[Day 1 post]({filename}2026-advent-of-code-stones.md), in which every
command slides one of six colored stones across a 12 by 6 board.

You can step through the part 1 program in the
[Day 3 viewer](https://charlesreid1.github.io/aoc26/day3/index.html#view=larger&f=137091&speed=200),
on the puzzle's ten example maps or on a larger input of four maps, and
watch each square the program tests appear on the map.

[![Screenshot of the Day 3 Stones viewer at frame 137,091 of 290,004 on the larger input, showing the tape deck, the field, the map with a square of side 10 under test, the command panel, and the stack](images/aoc26-day3-viewer-larger.png)](https://charlesreid1.github.io/aoc26/day3/index.html#view=larger&f=137091&speed=200)

## The Problem

Each map in the [Day 3 puzzle](https://adventofcode.com/2026/day/3) is a
grid of trees (`#`) and ground (`.`) in a forest, and the puzzle asks how
many grid-aligned squares have a tree on all four corners. A square can have any
side length, and squares can overlap. The ten example maps hold 47 squares,
and the problem tab of the Day 3 viewer draws each map with its count:

![The problem tab of the Day 3 viewer, with the ten example maps and the number of squares under each map, from 1 square to 30 squares](images/aoc26-day3-viewer-problem.png)

The 5 by 5 map with a tree in every cell holds 30 squares: 16 of side 1, 9
of side 2, 4 of side 3, and 1 of side 4.

The Python solution takes each pair of trees in a row as the top edge of a
square and looks for two more trees one side length below the pair:

```python
def count_squares(rows):
    trees = {(r, c) for r, row in enumerate(rows) for c, x in enumerate(row) if x == '#'}
    total = 0
    for r, row in enumerate(rows):
        cols = [c for c, x in enumerate(row) if x == '#']
        for i, c1 in enumerate(cols):
            for c2 in cols[i + 1:]:
                d = c2 - c1
                if (r + d, c1) in trees and (r + d, c2) in trees:
                    total += 1
    return total
```

Stones has no sets. A Stones array takes new values only at its end, and
once the program finishes the array, no command can change it.

## Input Numbers

Stones reads one integer per line, so a Python script,
[`shape.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Stones/shape.py),
turns the maps into numbers: the map count, then for each map its row
count h, its column count w, and its h x w cells row by row, 1 for a tree
and 0 for ground. The counts tell the program how many numbers to read, so
the input needs no end marker.

## Array A

The part 1 program runs in two phases. First the program reads every
number after the map count into one array, A, so A holds each map's h, w,
and cells in input order. Then the program walks the maps in A and counts
squares.
For a map whose h sits at index p, the cell in row r and column c sits at
index a = p + 2 + r x w + c. The square of side d with its top-left corner
at cell a has its corners at four fixed offsets from a:

```
TL = A[a]   TR = A[a + d]   BL = A[a + d * w]   BR = A[a + d * w + d]
```

Every cell is 0 or 1, so the product Q = TL x TR x BL x BR is 1 only when
all four corners hold trees, and the program counts the square when
0 < Q.

## The Side Loop

For each cell a, a loop over the side lengths d = 1, 2, 3 and up tests one
square per pass. The cell loop keeps two counters, R = r - (h - 1) and
C = c - (w - 1), which reach 0 on the map's last row and last column.
Squares up to side h - 1 - r fit below cell a, and squares up to side
w - 1 - c fit to its right, so k = max(R, C) is minus the number of sides
that fit. The side loop runs while k < 0, and each pass sets

```
k = (k + 1) * TL
```

A tree at the top-left corner (TL = 1) moves k one step closer to 0.
Ground at the top-left corner (TL = 0) sets k to 0, and the side loop ends
after its first pass. A second Python version,
[`solution_bare.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Python/solution_bare.py),
uses only integers and lists of fixed size. It skips the side loop for
ground cells and still counts the same squares as the Stones program.

Each pass ends with the test for four trees, shown here with the comments
moved above the code:

```
four trees? (0 < Q)
red up one orange left two
then count the square
purple up
    T += 1
    red up two green up red up two green up red up two green up red up two green up red down one yellow down red up two green up
else
purple down
end if
purple right
```

`red up one` pushes a 0, and `orange left two` compares 0 < Q. `T += 1`
digs T out from under four values with four rolls of depth 4, adds 1, and
buries T 4 deep again. A false `if` with no `else`
in Stones skips the first command after the `if`, so every `if` in the
program gets an `else`, even an empty `else`.

## The Map Panel

The map panel of the viewer draws the map in progress. While the program
counts squares, the panel boxes cell a, draws the square of side d under test as a dashed
outline, marks each corner the pass has read, and outlines every square
counted so far. Under the map, the "Square in progress" row lists cell
a, side d, the four corners, Q, and T, and the "Squares by side" chart
counts the squares at each side length. On the ninth example map, at frame
82,154, the program tests the last of the map's five squares:

![The map panel at frame 82,154 of the example run: the ninth example map, 5 by 5 with nine trees, cell (2, 2) boxed, the square of side 2 under test with four trees at its corners, and the outlines of the four squares counted before it](images/aoc26-day3-viewer-map.png)

Cell a is (2, 2), the center of the map, and the pass tests side 2, the
last side that fits. All four corners hold trees, so Q = 1, and the
command at the playhead is the first command of `T += 1`. The outlines
show the four squares counted earlier: the square of side 4 and three of
the four squares of side 2. T is 16: 12 squares from the first eight
maps and the 4 squares already counted on the ninth map. A status line
under the map's legend compares T with the count that `solution_bare.py`
gives at the same point.

The larger input holds a 13 by 13 map, with room for bigger squares. In
the screenshot at the top of this post, at frame 137,091, the program tests
the square of side 10 with its top-left corner at cell (2, 2) of the third
map, and all four corners hold trees.

At the end of the larger run, the input and output panel lists the four
maps with their counts, and the output panel checks the printed total,
170, against `solution_bare.py`:

![The input and output panel at the end of the larger run: four maps of 9 x 13, 8 x 8, 13 x 13, and 9 x 12 with 37, 10, 103, and 20 squares, and the output 170 marked checked](images/aoc26-day3-viewer-output.png)

The example run takes 96,022 commands and 233 passes of the side loop over
265 cells. The larger run takes 290,004 commands and 1,023 passes over 458
cells.

## Stone Lanes

In the [Day 1 post]({filename}2026-advent-of-code-stones.md), I gave each
stone its own lane, so that inside a loop no stone can run into another
stone. The Day 3 program reads array A inside its loops, and an array read (`orange right one`)
moves orange one column east. Two commands move orange back west: an array
finish moves orange one column, and the `<` comparison moves orange two
columns. The Day 3 layout gives orange three columns, 4 to 6, and every
loop body reads two values for each `<` that the body runs, so each pass of
a loop leaves orange in the column where the pass began. A pass of the side loop reads
four corners and runs two `<` tests: `k < 0` for another side and
`0 < Q` for four trees.

The field panel, at frame 289,900 near the end of the larger run, shows the
lanes in the cells each stone has visited:

![The field panel at frame 289,900 of the larger run, with blue's trail in column 0, red's in column 1, yellow's in columns 2 and 3, orange's in columns 4 to 6, purple's in columns 7 to 10, and green's in column 11](images/aoc26-day3-viewer-field.png)

Blue stays in column 0, red in column 1, yellow in columns 2 and 3, orange
in columns 4 to 6, purple in columns 7 to 10, and green in column 11. The
few marks outside those columns come from the setup, which moves each stone
from its starting cell into its lane before the first loop. Yellow steps
between columns 2 and 3 because every subtraction inside a loop is
followed by a division by 1. Purple stays in columns 7 to 10 with the nudge
from Day 1, an empty loop that moves purple one column west, and with
loops that go around twice on an empty body to move purple one column
back east.

## Part 2

In [part 2](https://adventofcode.com/2026/day/3#part2), a square can sit at
any rotation, as long as all four corners land on trees. On the 5 by 5 map
of trees, tilted squares bring the count from 30 squares to 50 squares, and
the eight maps of the part 2 examples hold 217 squares.

If you walk around a square, each edge is the previous edge rotated a
quarter turn, so exactly one of the four edges points right and not up
(dc > 0 and dr >= 0, with rows counted down the map). The Python version
counts each square once, from that edge, and rotates the edge a quarter
turn to find the other two corners:

```python
for i, (r1, c1) in enumerate(trees):
    for r2, c2 in trees[i + 1:]:
        dr, dc = r2 - r1, c2 - c1
        if dc > 0 and (r1 + dc, c1 - dr) in tree_set and (r2 + dc, c2 - dr) in tree_set:
            total += 1
```

## Array G

The part 2 program builds one array G per map, with five values for each
cell. A cell's slot is the index in G of the cell's first value, five times
the cell's place in G. The five values are:

* **Nearest tree west:** the slot of the nearest tree west of the cell in
  its row, or 0 for none.
* **Offset value f:** for a tree in row r and column c, f = 5 x (c x w - r).
* **Cell:** 1 for a tree and 0 for ground.
* **Previous tree:** the slot of the previous tree in reading order, or 0
  for none.
* **Walk limit:** for a tree, the slot where the walk from the tree stops.

G starts with cell 0, which holds -5w at G[1], the step from a slot to the
slot one row up. Then come w rows of ground cells, then the map.

## The Walk

The program counts each square once, from P, the square's last corner in
reading order, and Q, the corner at the other end of the edge from P that
runs west, or west and north. For each tree P, last tree first, the walk
follows the nearest-tree-west slots through P's row, then steps one row
up, by adding G[1], and follows that row's trees west from the cell in P's
column. The walk stops m rows above P, with m = min(r, w - 1 - c) for P in
row r and column c: Q has to lie inside the map, and the square's other
two corners sit as many columns east of P and Q as Q sits rows above P.

For each tree Q the walk reaches, the other two corners sit at the same
offset from P and from Q:

```
a = f(Q) - f(P) + 2
corner beside P = G[P + a]
corner beside Q = G[Q + a]
```

From P to Q, the edge moves dr rows and dc columns, with dc below 0 and dr
at most 0. The other two corners are P and Q moved -dc rows up and -dr
columns east, a move of 5 x (dc x w - dr) slots, and that move equals
f(Q) - f(P). The + 2 points at the cell value, the third of a cell's five
values. A corner can land up to w - 1 rows above the map, and the w rows
of ground above the map catch those reads, so the walk tests no bounds.

A pass of the walk on a tree Q reads f of Q and the corner beside P. When
the corner beside P holds a tree, the pass reads the corner beside Q, and
if the corner beside Q also holds a tree, the pass adds 1 to T. On the
part 2 examples, the program
prints 217 after 174,324 commands, and on the viewer's larger input the
program prints 549 after 615,301 commands. On my puzzle input, the walk takes
310,342 passes on a tree and 74,663 passes that step a row up, about 32.6
million commands and 7 seconds in the release build of the interpreter.

## Programs

A Python script,
[`gen.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Stones/gen.py),
writes the part 1 and part 2 programs from the same library of macros as
Days 1 and 2, and stops with an error if a stone could leave its lane
inside an `if` or a loop. On the examples and the larger input, no stone
runs into another stone. On 800 random inputs of 1 to 3 maps, the part 2
program printed the same count as
[`solution2.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Python/solution2.py).
The
[Day 3 readme](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Stones/Readme.md)
covers running the programs, and there are commented versions of the
[part 1](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Stones/solution_comments.stn)
and
[part 2](https://github.com/charlesreid1/aoc26/blob/main/Day-03/Stones/solution2_comments.stn)
solutions.
