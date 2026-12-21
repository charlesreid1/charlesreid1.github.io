Title: Advent of Code 2026: Day 2: Stones
Date: 2026-12-12 23:45
Category: Computer Science
Tags: advent of code, esoteric languages, stones, python, programming

My [Day 2 solutions](https://github.com/charlesreid1/aoc26/tree/main/Day-02/Stones)
for Advent of Code 2026 are written in
[Stones](https://github.com/zphixon/stones), the esoteric language from the
[Day 1 post]({filename}2026-advent-of-code-stones.md), in which every
command slides one of six colored stones across a 12 by 6 board. The part 1
program has 71 commands, and the part 2 program has 105 commands.

The
[Day 2 viewer](https://charlesreid1.github.io/aoc26/day2/index.html#view=larger&tape=part1&f=2260&speed=200)
plays the part 1 and part 2 programs back one command at a time, on the
puzzle's five-letter example or on a larger program of 120 letters, and
draws the robot's path on a chart of waypoints as each program runs.

[![Screenshot of the Day 2 Stones viewer at frame 2,260 of 4,467 of the part 1 program on the larger input, showing the tape deck with its part 1 and part 2 cassettes, the field, the waypoint chart, the command panel, and the stack](images/aoc26-day2-viewer-larger.png)](https://charlesreid1.github.io/aoc26/day2/index.html#view=larger&tape=part1&f=2260&speed=200)

## The Problem

[Day 2](https://adventofcode.com/2026/day/2) puts a robot on the first of
a long line of waypoints. The waypoint colors repeat red, orange, yellow,
green, blue, violet, and the robot starts on a red waypoint. The input is a
program of color letters: `r`, `o`, `y`, `g`, `b`, and `v`. For each
letter, the robot moves forward to the next waypoint of that color, 1 to 6
steps away. A letter that matches the color of the robot's current
waypoint sends the robot 6 steps, to the next waypoint of the same color.
Part 1 asks for the total number of steps.

The example program `obbvb` takes the robot 1 + 3 + 6 + 1 + 5 = 16 steps.
The problem tab of the Day 2 viewer lists each move:

![The part 1 summary on the problem tab of the Day 2 viewer, listing the five moves of the example program obbvb](images/aoc26-day2-viewer-problem.png)

In Python, each letter's step count is a difference of two places in the
string `roygbv`, taken mod 6:

```python
COLORS = 'roygbv'

def distance(program):
    total, here = 0, 0
    for c in program:
        there = COLORS.index(c)
        total += (there - here - 1) % 6 + 1
        here = there
    return total
```

The `- 1` and `+ 1` turn a difference of 0 into 6 steps, for a letter that
matches the current waypoint.

Stones reads one integer per line, so an awk script,
[`shape.awk`](https://github.com/charlesreid1/aoc26/blob/main/Day-02/Stones/shape.awk),
turns each letter into its place in `roygbv`, from 0 for red to 5 for
violet, and ends the list with -1.

## Waypoint Numbers

Number the waypoints from 0, so that waypoint p has the color in place
p mod 6 of `roygbv`. The robot starts on waypoint 0 and only moves forward,
so the robot's waypoint number p is also the distance the robot has
traveled, and the part 1 program keeps p as its only working value. For
each color c, the next waypoint of color c is

```
p = c + 6 * ((p + 6 - c) / 6)
```

The value x = p + 6 - c lies in the row of six waypoints that holds the
next stop, and x / 6 is the number of that row. Stones division truncates
toward zero, and x is never negative, so the division rounds down.

Each pass of the loop computes the next waypoint in two lines of Stones,
shown here with the comments moved above the code:

```
c, x = p + 6 - c
green down red down one green down yellow down green up red down one green up red down one red down two yellow down yellow down yellow left

p = c + 6 * (x / 6), the next waypoint of color c
red down one red down two yellow down red down one green up yellow right red down one red down two yellow down yellow up yellow down
```

`red down one red down two yellow down` pushes a 6 as 1 + 5.
`red down one green up` swaps the top two values: the program pushes a 1,
and `green up` buries the top value 1 deep. The second line pushes a 6,
swaps the 6 under x, divides, pushes another 6, multiplies, and adds c.

The waypoint panel of the viewer shows one pass on the larger input:

![The waypoint panel at frame 2,260 on the larger input: the robot at waypoint 233, the orange column shaded, a square on waypoint 238, a diamond on waypoint 235, and the color in progress table showing c = 1, x = 238, x / 6 = 39, and new p = 235](images/aoc26-day2-viewer-waypoints.png)

At frame 2,260, the robot stands on waypoint 233, which is violet, and the
61st letter of the larger input is `o`, so c = 1. The chart shades the
orange column, puts a square on x = 238, and puts a diamond on the next
stop, 1 + 6 x 39 = 235, in the row that starts at waypoint 234. The move
takes 2 steps. The arcs trace the robot's last 10 hops, and the table at
the bottom counts the hops of the first 60 letters by length, 233 steps in
all.

On the example, the program prints 16 after 212 commands. The input panel
shows the number of steps each letter took under that letter, and the
output panel checks the printed distance against the Python solution:

![The Day 2 viewer at the end of the example run: the letters o, b, b, v, b with 1, 3, 6, 1, and 5 steps, the output 16 marked checked, and the waypoint chart with the robot at waypoint 16](images/aoc26-day2-viewer-example.png)

## Part 2

Part 2 lets the robot run the same letters in a new order, chosen greedily:
before each move, the robot takes a remaining letter whose waypoint lies
farthest ahead. The puzzle's example `rybryb` becomes `rrbbyy`, for
6 + 6 + 4 + 6 + 4 + 6 = 32 steps. The problem tab of the Day 2 viewer
lists the moves of the example `obbvb`, rearranged into `vbbbo`, for
5 + 5 + 6 + 6 + 3 = 25 steps:

![The part 2 summary on the problem tab of the Day 2 viewer, listing the five moves of the rearranged example program vbbbo](images/aoc26-day2-viewer-problem-part2.png)

From a waypoint of color h, a letter `h` is 6 steps away, and the color
just before h in `roygbv`, wrapping from red around to violet, is 5 steps
away. The greedy robot uses up every letter of its current color, then
moves back to the nearest earlier color that still has letters. Starting
from red, the order is r, v, b, g, y, o, and in Python the rearrangement is
one sort:

```python
def rearrange(program):
    return ''.join(sorted(program, key=lambda c: -COLORS.index(c) % 6))
```

## Part 2 Distance Formula

In the rearranged program, every move is 6 steps except the first move onto
each new color. That move falls short of 6 by the number of steps back
through `roygbv` from the previous color, and the shortfalls add up to the
number of steps back from red to the last color used. For a program of n
letters, the distance is

```
6 * n - 6 + k
```

where k is the lowest color number above 0 in the program, or 6 when every
letter is red.

In `rybryb`, n = 6, and the colors are red, yellow (2), and blue (4), so
k = 2 and the distance is 36 - 6 + 2 = 32. The moves onto blue and yellow
each fall 2 steps short. The 4 missing steps are the 4 steps back from red
to yellow: red to violet, violet to blue, blue to green, and green to
yellow.

## Part 2 in Stones

The part 2 program reads the letters in their input order and keeps two
working values, the letter count n and the lowest color k, starting at 0
and 6. For each color c, the program tests c > 0 and then c > k, and
replaces k with c when c is not above k. Purple runs the branches:
`purple up` opens an `if`, `purple down` starts the `else`, and
`purple right` closes the block.

```
is c above 0?
green down red up one red down one green up orange down two
then
purple up
    is c above k?
    red down one green up green down red down one green down yellow down green up red down one green up green down red down one green down yellow down green up orange down two
    then
    purple up
        drop c
        red up one yellow up yellow down
    else
    purple down
        k = c
        red down one green up red up one yellow up yellow down
    end if
    purple right
else
purple down
    drop c
    red up one yellow up yellow down
end if
purple right
```

`green left` is the Stones command that drops the top value, but a sideways
move would carry green out of its lane. The program drops c with
`red up one yellow up yellow down` instead: push a 0, multiply c by 0, and
add the resulting 0 to k. To set k = c, the program swaps c under k and
drops k with the same three commands.

After the loop, two lines compute 6 * n + k and subtract 6. On the example
`obbvb`, n = 5 and k = 1, and the program prints 25 after 279 commands. On
the viewer's larger input, the program prints 715 = 6 x 120 - 6 + 1 after
5,341 commands.

## Part 2 Waypoint Chart

The tape deck of the Day 2 viewer holds a cassette for each part, and the
`T` key switches between the part 1 and part 2 programs. The part 2 program
keeps no waypoint, so on the
[part 2 tape](https://charlesreid1.github.io/aoc26/day2/index.html#view=larger&tape=part2&f=2706&speed=200),
the waypoint chart draws the rearranged program of the first n letters as
one line: red first, then violet, blue, green, yellow, and orange, with
each hop in the color of the waypoint where the hop lands. The robot stands
at the end of the line, waypoint 6 * n - 6 + k, and a box marks the label
of column k at the top of the chart.

[![The waypoint panel of the part 2 tape at frame 2,706 on the larger input: the rearranged program of the first 59 letters drawn as a staircase from red to orange, the robot at waypoint 349, a box on the orange column label, a diamond on waypoint 355, and the color in progress table showing n = 59, k = 1, c = 5, new k = 1, and new end 355](images/aoc26-day2-viewer-part2.png)](https://charlesreid1.github.io/aoc26/day2/index.html#view=larger&tape=part2&f=2706&speed=200)

At frame 2,706, the pass works on the 60th letter of the larger input,
`v` (c = 5). Violet is above k = 1, so the pass drops c and keeps k. The
robot stands at waypoint 6 x 59 - 6 + 1 = 349, the end of the rearranged
program of the first 59 letters, and a diamond marks the new end, 6 x 59 + 1 = 355, one
row down in the orange column.

At the end of the larger run, the line stops at waypoint 715, in row 119.
The hops table counts 115 hops of 6 steps and 5 hops of 5 steps, and the
5-step hops are the first moves onto violet, blue, green, yellow, and
orange. The output panel checks the printed distance against the Python
solution:

![The Day 2 viewer at the end of the part 2 run on the larger input: the 120 letters, the output 715 marked checked, the waypoint chart with the whole rearranged program drawn as a staircase from waypoint 0 to waypoint 715, and the hops table with 5 hops of 5 steps and 115 hops of 6 steps](images/aoc26-day2-viewer-part2-end.png)

## Lanes

The part 1 and part 2 programs keep the lanes from the
[Day 1 post]({filename}2026-advent-of-code-stones.md). Inside the loop,
red, orange, green, and blue move only up and down, and each pass ends with
the empty loop from Day 1 that nudges purple one column west. Yellow moves
sideways only in part 1, where each pass runs one subtraction and one
division, so yellow steps one column over and one column back.

A Python script,
[`gen.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-02/Stones/gen.py),
writes the part 1 and part 2 programs from the same library of macros as
Day 1, and stops with an error if a stone other than purple could leave
its column inside an `if` or a loop. On the example, the larger input, and
the four part 2 examples from the puzzle, no stone runs into another
stone. The
[Day 2 readme](https://github.com/charlesreid1/aoc26/blob/main/Day-02/Stones/Readme.md)
covers running the programs, and there are commented versions of the
[part 1](https://github.com/charlesreid1/aoc26/blob/main/Day-02/Stones/solution_comments.stn)
and
[part 2](https://github.com/charlesreid1/aoc26/blob/main/Day-02/Stones/solution2_comments.stn)
solutions.
