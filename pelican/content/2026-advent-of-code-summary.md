Title: Advent of Code 2026: Summary
Date: 2026-12-25 23:45
Category: Computer Science
Tags: advent of code, esoteric languages, stones, python, programming

Advent of Code 2026 had 12 puzzles, and I solved each puzzle twice: first
in Python, then in [Stones](https://github.com/zphixon/stones), the
esoteric language from the
[Day 1 post]({filename}2026-advent-of-code-stones.md), in which every
command slides one of six colored stones across a 12 by 6 board. Day 12 has
a single part and the other 11 days have two parts each, so there are 23
Stones programs. Together the 23 programs hold 131,748 commands, from 71
commands for Day 2 part 1 to 40,412 commands for Day 12.

Each day also has a viewer, a web page that plays the day's Stones programs
back one command at a time. The
[Advent of Code 2026 gallery](https://charlesreid1.github.io/aoc26/) has a
card for every day's viewer, and the code for every day is in the
[aoc26 repo](https://github.com/charlesreid1/aoc26) on GitHub.

[![The Advent of Code 2026 gallery page, with one card for each of the 12 Stones viewers](images/aoc26-gallery.png)](https://charlesreid1.github.io/aoc26/)

## Solution Steps

Each day went through the same steps, and each step left files in the
day's folder of the repo:

1. **Python solution:** `solution.py` and `solution2.py` solve the puzzle
   with all of Python: regular expressions, `defaultdict`, `deque`,
   `Fraction`, `heapq`, and on Day 12, NumPy.
2. **Bare model:** `solution_bare.py` and `solution2_bare.py` solve the
   puzzle again with no imports and only the tools Stones has: one stack,
   integer arithmetic, arrays that never change once finished, `while`
   loops, and `if` blocks. The Day 1 and Day 11 Python solutions already
   read a stream of integers, so those two days have no separate bare
   model.
3. **Input shaping:** Stones reads one integer per line, so `shape.py` or
   `shape.awk` turns the puzzle input into a column of numbers, usually
   with the counts first, so the Stones program knows when to stop reading.
4. **Generator:** `gen.py` writes each Stones program from the helpers in
   [`stones_lib.py`](https://github.com/charlesreid1/aoc26/blob/main/stones/stones_lib.py),
   once as bare commands and once with a comment on each line. The
   generator stops with an error if a comment contains a Stones keyword, or
   if a stone other than purple could leave its column inside an `if` block
   or a loop.
5. **Checks:** `stones -v` compiles each program, and a run with
   `stones -o` lists every collision between stones, which should never
   happen. Most of the day readmes also record the random inputs on which
   the Stones programs printed the same answers as the Python solutions.
6. **Viewer:** each viewer runs a JavaScript port of the Stones interpreter
   in the browser, so the page needs no server. A tape deck plays, reverses,
   and steps through the run, and panels show the board, the stack, the
   command under the playhead, a summary of the puzzle, and a picture drawn
   for that day's puzzle, such as the robot's waypoints on Day 2 or the
   tree of frames on Day 7.

## Puzzles and Programs

The command counts below list part 1 first. Each heading links to the puzzle, and each section ends with links to
the day's Stones folder and viewer.

### [Day 1](https://adventofcode.com/2026/day/1): Most Common IDs

The input is a list of ID numbers. Part 1 multiplies the three most common
IDs, and part 2 multiplies the three least common IDs among the IDs that
appear in the list. The Stones programs keep 1,000 counters on the stack,
packed five 12-bit counters to a stack value, in a circle of 200 values
that a roll spins until the right counter reaches the top. Part 2 turns
each nonzero count c into 4096 - c, so the ranking code from part 1 puts
the least common IDs first. The programs have 1,039 and 1,124 commands, and
each program takes under half a second on the puzzle input. The
[Day 1 post]({filename}2026-advent-of-code-stones.md) covers the language
and the counters.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-01/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day1/index.html))

### [Day 2](https://adventofcode.com/2026/day/2): Waypoint Robot

A robot walks along a line of waypoints colored red, orange, yellow,
green, blue, and violet, over and over, and each letter of a program of
color letters sends the robot to the next waypoint of that color. Part 1
adds up the steps, and part 2 runs the same letters in a greedy order that
always picks the farthest waypoint. Both parts come down to a formula.
Part 1 keeps the robot's waypoint number p and moves the robot to
p = c + 6 * ((p + 6 - c) / 6) for each color c. In part 2, the greedy
order adds up to 6n - 6 + k steps for n letters, where k is the lowest
color number above 0 in the program, or 6 when every letter is red. The
part 1 program has 71 commands, the shortest program of the month, and the
part 2 program has 105 commands. The
[Day 2 post]({filename}2026-advent-of-code-stones-day-2.md) derives both
formulas.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-02/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day2/index.html))

### [Day 3](https://adventofcode.com/2026/day/3): Tree Squares

Each map is a grid of trees and open ground. Part 1 counts the
grid-aligned squares with a tree on every corner, and part 2 counts the
squares at any tilt. The part 1 program copies every map into one array and
reads four corners for each cell and side length. The part 2 program builds
an array with five values per cell and counts each square once, from the
square's last corner in reading order. The programs have 932 and 1,653
commands, and part 2 runs about 32.6 million commands in 7 seconds on the
puzzle input. The
[Day 3 post]({filename}2026-advent-of-code-stones-day-3.md) walks through
both programs.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-03/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day3/index.html))

### [Day 4](https://adventofcode.com/2026/day/4): Barcode Printer

Each barcode is a row of colored cells, with `?` for a cell of any color.
With n instructions, instruction s prints cells s, s + n, s + 2n, and so
on, and n instructions work when none of those classes of cells holds two
different known colors. Part 1 adds up the fewest instructions for each
barcode, and part 2 joins every line into one long barcode. The Stones
programs put a 49-entry color table at the front of the cell array, so one
array read both tests a cell against the color of the cell's class and
updates that color. The array ends with as many padding cells as the
barcode has cells, so a step past the last cell still reads inside the
array. The programs have 529 and 543 commands. Part 1 takes 0.8 seconds on
the puzzle input's 4,006 barcodes, and part 2 takes 0.43 seconds on the
joined barcode of 20,000 cells.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-04/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day4/index.html))

### [Day 5](https://adventofcode.com/2026/day/5): Microwave Buttons

A microwave screen starts at 0, and each button changes the number on the
screen: append digits, multiply, divide and round down, replace a string of
digits with another string, rewrite the number in octal, or delete the last
digit. Part 1 adds up every number that at most three presses reach. Part 2
limits the screen to four digits and adds up every number that any number
of presses reach. The part 2 program is a breadth-first search, which finds
every value one press away, then every value two presses away, and so on,
over the 10,000 values the screen can show. Each level presses every button
on the values the last level found, merge sorts the results, and marks the
new values in a table of values seen so far. The programs have 3,750 and
4,700 commands, and part 2 takes 13 levels and 4.8 seconds on the puzzle
input.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-05/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day5/index.html))

### [Day 6](https://adventofcode.com/2026/day/6): Airfield Lights

The lights of an airfield sit on a square grid, and the input lists the
wires between neighboring lights in no useful order. Part 1 asks for the
light in the middle of the grid, and part 2 pins three lights to given
coordinates and asks for the coordinates of light 2026. The Stones programs
merge sort the wires into a table of each light's neighbors, then lay out
the grid one row at a time from a corner. The light below a light x is the
sum of x's neighbors minus the lights above, west, and east of x, so the
layout needs no search. Part 2 finishes with Cramer's rule, the formula
that solves a 2 by 2 linear system with cross products. The programs have
2,849 and 5,716 commands, and each program takes 1.3 seconds on the
puzzle input's 1,681 lights.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-06/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day6/index.html))

### [Day 7](https://adventofcode.com/2026/day/7): Shovel Coordinates

Each line of the input places a named location at fixed coordinates, at an
offset from another location, or halfway between two other locations.
Part 1 finds SHOVEL. In part 2, names repeat, so every line is a linear
equation, and finding X, a name with no line of its own, means solving the
equations together. The part 1 program is a depth-first walk, which follows
each rule down to fixed coordinates before taking up the next rule. The
walk hands each frame a weight, starting at 2^32 and halved at each
"between" rule, and adds the weight times each coordinate to two running
sums, so no frame waits for a result from a child frame. The part 2 program
builds one row of remainders mod the prime 10^9 + 7 for each equation and
runs Gauss-Jordan elimination, the row reduction from linear algebra. The
programs have 1,052 and 9,379 commands, and part 2 takes 5.1 seconds on the
puzzle input.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-07/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day7/index.html))

### [Day 8](https://adventofcode.com/2026/day/8): Growing Password String

A string grows from a seed of letters: step n takes the n letters that
start at letter n, reverses them, and adds them to the end. Part 1 reads a
password at a given start, and part 2 moves the start 10^14 letters later.
Neither Stones program builds the string. Each password letter's index
hops back to the index the letter was copied from, until the index lands
inside the seed. Part 2 finds the step that wrote an index with a binary
search over 31 bits, written out as 31 tests in a row. The programs have
438 and 2,278 commands, and each program finishes in 0.01 seconds or less
on the puzzle input.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-08/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day8/index.html))

### [Day 9](https://adventofcode.com/2026/day/9): Circuit Board Traces

A board holds obstructions, traces of six shapes, and damaged tiles of
unknown shape. Part 1 deduces the shapes that the neighbors force and adds
up a print time for each known trace. Part 2 requires the traces to form a
single closed loop, and asks for the print times of the whole board once
every damaged tile is worked out. Both Stones programs copy the board into a new
table on every pass, reading the old table, until a pass changes nothing.
Part 1 stores each cell's candidate shapes as the bits of a 7-bit mask.
Stones has no bitwise AND, so part 1 first builds a 16,384-entry AND table
for every pair of masks, about 14 million commands that run the same on
every board. Part 2 packs a cell's four edges, each off, open, or on, into
one state number from 0 to 80. The programs have 3,955 and 9,294 commands,
and take 6.9 and 8.1 seconds on the 140 by 140 puzzle input.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-09/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day9/index.html))

### [Day 10](https://adventofcode.com/2026/day/10): Robots and Shelters

Each region holds paths, crystals, shelters, and robots, with each robot
walled into its own area. Part 1 moves one robot at a time and asks for the
fewest moves that put every robot in a shelter of its own. Part 2
broadcasts each move to every robot at once. Both parts multiply the
answers of the regions. Each Stones program is one main loop over phases,
with a chain of `if` blocks picking the phase, so no loop nests more than
two deep. Part 1 floods each robot's area to find the robot's distance to
each shelter, then matches robots to shelters. Part 2 runs a breadth-first
search over the joint positions of two robots, with a bit array that marks
the positions already seen. For three or more robots, part 2 builds a table
for every pair of robots and runs iterative-deepening A*, a search that
ranks positions by moves so far plus a lower bound on the moves left, under
a cap that rises each round. The programs have 5,746 and 35,681 commands.
Part 1 takes about 94 seconds on the puzzle input, and part 2 takes about
12 minutes, most of the time in the regions of two and three robots.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-10/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day10/index.html))

### [Day 11](https://adventofcode.com/2026/day/11): One-Register Machine

The input is a program for a machine with one register, `acc`. Each line
adds a constant to `acc` or sets `acc` to a constant minus `acc`, and a
line can carry a less-than or greater-than guard that skips the line when
the guard is false. Part
1 runs the program from `acc` = 2026, and part 2 counts the starting values
that end at 2026. The part 2 program tracks every starting value at once
with a ring of pairs on the stack. Each pair records a value of `acc` where
the number of starting values that reach `acc` jumps, and the size of the
jump. Each instruction turns the ring once. The programs have 73 and 429
commands, and each program takes under a quarter of a second on the puzzle
input.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-11/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day11/index.html))

### [Day 12](https://adventofcode.com/2026/day/12): Recursive Rooms

Each room type has a diagram, a grid whose cells name other rooms, and a
mundane grid of walls and open cells with a doorway in each outer wall.
Starting from room T, every room name expands into the room's diagram eight
times over and then into the room's mundane grid, and the puzzle asks for
the fewest steps across the final map from the leftmost column to the
rightmost column. The Stones program never builds the map. Each room gets
a table of the steps between the middles of the room's four walls, and
each level rebuilds every room's table from the tables of the level below,
with a depth-first walk over the room's diagram. The program has 40,412
commands, the largest program of the month, and runs 22.6 million commands
in 1.5 seconds on the puzzle input. The table method needs 19 by 19 rooms
whose diagram and mundane grid join the same doorways. The puzzle input
meets both conditions and the puzzle's example meets neither condition, so
the viewer plays the program on a schematic of three rooms and on a larger
input of twelve maze rooms.
([Stones folder](https://github.com/charlesreid1/aoc26/tree/main/Day-12/Stones),
[viewer](https://charlesreid1.github.io/aoc26/day12/index.html))

## Stones Patterns

[`stones_patterns.md`](https://github.com/charlesreid1/aoc26/blob/main/stones/stones_patterns.md)
collects the recipes that the 23 programs share. Six of the patterns show
up on several days:

* **Column lanes:** each stone keeps to its own columns of the board, so no
  two stones meet, whichever branches the program takes. `gen.py` refuses
  to write a program in which a stone other than purple could leave its
  columns inside a loop or an `if` block.
* **Purple drift:** every trip around a loop moves purple one column east,
  so the programs cancel the drift with empty loops whose `while` moves
  purple back west.
* **Rings on the stack:** the Day 1 counters and the Day 11 pairs sit in a
  circle on the stack, and a roll buries the top value at the bottom of the
  circle.
* **Tables rebuilt each pass:** a finished array never changes, and the
  array in progress can't be read, so Days 9 and 10 build a new table on
  every pass from the old table and stop when a pass changes nothing.
  Day 12 builds one new table per level.
* **Frames on the stack:** the depth-first walks of Days 7 and 12 keep
  their frames as pairs of values on the stack, under the working values.
* **Lookup tables:** the Day 4 color table and the Day 9 AND table turn a
  branch or a bit operation into a single array read.

## Computational Class

The [Esolang wiki page for Stones](https://esolangs.org/wiki/Stones) files
Stones under unknown computational class, because stones that run into
each other make Turing completeness hard to settle. The note
[`computational-class.md`](https://github.com/charlesreid1/aoc26/blob/main/stones/computational-class.md)
sketches an argument that Stones is Turing complete, with no assumption
about the size of integers.

A Stones array can hold other arrays, so a two-element array
[value, rest] can serve as a cell of a linked list, and the linked list
works as a second unbounded stack. The list only reads indexes 0 and 1, so
the 64-bit limit on array indexes never comes into play. With the main
stack and the linked list, a Stones program has two unbounded stacks, and
a finite program with two unbounded stacks can simulate a Turing machine,
with the tape left of the head on one stack and the rest of the tape on
the other stack. A three-line test program in the note builds an array
inside an array and reads the number 5 back out, with no collisions. No
program in the repo simulates a Turing machine, and a full proof would need
a compiler from two-stack machines into Stones that keeps every stone in
its lanes.
