Title: Advent of Code 2026: Day 4: Stones
Date: 2026-12-17 23:45
Category: Computer Science
Tags: advent of code, esoteric languages, stones, python, programming, arrays
Status: draft

In [Stones](https://github.com/zphixon/stones), each command is a slide of
one of six colored stones on a 12 by 6 board, and each kind of slide is a
different operation; the
[Day 1 post]({filename}2026-advent-of-code-stones.md) covers the language.
[My Day 4 solutions](https://github.com/charlesreid1/aoc26/tree/main/Day-04/Stones)
for Advent of Code 2026 have 529 commands for part 1 and 543 commands for
part 2.

The
[Day 4 viewer](https://charlesreid1.github.io/aoc26/day4/index.html#view=larger&tape=part2&f=20000&speed=200)
wraps the barcode into one column per printer instruction. The viewer plays
either program on the puzzle's examples or on a larger input of 32 lines
cut from one barcode that 17 instructions print.

[![Screenshot of the Day 4 Stones viewer at frame 20,000 of 31,338 of the part 2 program on the larger input, showing the tape deck with its part 1 and part 2 cassettes, the field, the barcode wrapped at 17 cells per row, the command panel, and the stack](images/aoc26-day4-viewer-larger.png)](https://charlesreid1.github.io/aoc26/day4/index.html#view=larger&tape=part2&f=20000&speed=200)

## The Problem

The input for [Day 4](https://adventofcode.com/2026/day/4) is a list of
damaged barcodes. Each cell of a barcode is a color, `r`, `o`, `y`, `g`, `b`, or
`v`, or a `?` for a cell nobody can read. A printer takes a list of color
instructions and repeats the list until the barcode reaches its length, and
the puzzle asks for the fewest instructions that print each barcode, with
any color allowed in a `?` cell. `rgb` prints `rgbrgbrgbr` in 3
instructions, `vr` prints `?rv` as `vrv` in 2 instructions, and the six
example barcodes take 16 instructions in all.

With n instructions, instruction s prints cells s, s + n, s + 2n, and so
on, the cells of class s. The n instructions print the barcode when no
class holds two different known colors. In Python:

```python
UNKNOWN = '?'

def fits(barcode, n):
    return all(len(set(barcode[start::n]) - {UNKNOWN}) <= 1 for start in range(n))

def fewest_instructions(barcode):
    return next(n for n in range(1, len(barcode) + 1) if fits(barcode, n))
```

For part 2, you join every line of the input into one long barcode. The 14
lines of the second example join into 70 cells, and 16 instructions print the 70
cells. The problem tab of the Day 4 viewer draws both examples:

![The problem tab of the Day 4 viewer, with the six example barcodes and their fewest instructions for part 1, and the 70 cells of the part 2 example wrapped at 16 cells per row under the 16 instructions](images/aoc26-day4-viewer-problem.png)

## Classes as Columns

The barcode panel of the viewer wraps the barcode at n cells per row, so
each class is a column. On the third example barcode, `o??v???y`, four
instructions fail, because class 3 holds cell 3, a `v`, and cell 7, a `y`:

![The barcode panel at frame 4,482 of the part 1 example run: the barcode o??v???y wrapped at 4 cells per row, class 3 under test with v above y, cell 7 boxed, and the widths tried panel listing the clashes at n = 1, 2, and 3](images/aoc26-day4-viewer-clash.png)

At frame 4,482 of the part 1 example run, the program reads cell 7 against
class 3, which has seen `v`, and finds a clash. The "Widths tried" panel
lists the clash that ended each smaller width: at n = 1, cell 3 (`v`)
clashed with the `o` of class 0; at n = 2, cell 7 (`y`) clashed with the
`v` of class 1; and at n = 3, cell 3 clashed with the `o` of class 0. The
scan goes on to n = 5, where every class passes, and `o?yv?` prints the
barcode.

## The Scan

[`solution_bare.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Python/solution_bare.py)
is a Python version of part 1 that uses only integers and lists of fixed
size. Its input numbers `?` as 0 and `r`
to `v` as 1 to 6, and one loop steps through every class of every n:

```python
n = 1
start = 0
i = 0
seen = 0  # the known color in the class so far, or 0 before the class shows one
while start < n:
    c = code[i]
    # c * seen * (seen - c) is 0 exactly when c or seen is unknown or the two colors match.
    if c * seen * seen == seen * c * c:
        if c > seen:
            seen = c
        i += n
        if i >= length:
            start += 1
            i = start
            seen = 0
    else:
        n += 1
        start = 0
        i = 0
        seen = 0
```

The Stones program follows this loop pass for pass. Part 1 builds an array
A for each barcode, and part 2 builds one A for the whole document. With L
cells in A:

* **A[0]:** 1.
* **Color table, A[1] to A[49]:** the number S = 7 x seen + 1 stands for
  seen, and A[S + c] is the S after cell c: 7 x max(seen, c) + 1 when c
  passes the color test, and 0 when c clashes with seen.
* **Cells, A[50] to A[49 + L]:** the barcode.
* **Padding, A[50 + L] to A[49 + 2L]:** L cells of 8.

The stack holds n, start, I (the index in A of the cell under test), S, A,
and c = A[I]. Each pass reads v = A[S + c]. When v is above 0, cell c fits
its class: the pass sets S = v, adds n to I, and reads the next cell, and
an 8 in that cell means the class has ended. When v is 0, the pass has
found a clash, and the scan starts over at n + 1. A pass that stays in its
class runs 56 commands, a pass that ends a class runs 139 commands, and a
pass with a clash runs 77 commands.

The color table panel draws A[1] to A[49] as a 7 by 7 grid, with seen down
the side and c across the top. At frame 4,482, the pass reads row `v`,
column `y`, the entry A[43 + 3] = 0:

![The color table panel at frame 4,482 of the part 1 example run: a 7 by 7 grid with seen down the side and cell c across the top, the entries for matching colors and ? cells filled in, every other entry an x for a clash, and the entry in row v, column y lit](images/aoc26-day4-viewer-table.png)

On the example, part 1 prints 16 after 9,641 commands, and on the larger
input part 1 prints 208 after 107,011 commands. My puzzle input of 4,006
barcodes of 2 to 8 cells takes 4.4 million commands and 0.8 seconds in the
release build of the interpreter.

In the viewer, the part 2 program on the larger input runs the scan on the
311 cells of the joined barcode. At frame 20,000, n = 17 and the scan works on class 6. The
top row holds the instruction each finished class needs, and the "Widths
tried" panel lists the clashes that ended n = 12 to 16:

[![The barcode panel at frame 20,000 of the part 2 program on the larger input: 311 cells wrapped at 17 per row, class 6 under test, the instructions y, g, y, r, y, g, and v on the top row, and the widths tried panel listing the clashes for n = 12 to 16](images/aoc26-day4-viewer-classes.png)](https://charlesreid1.github.io/aoc26/day4/index.html#view=larger&tape=part2&f=20000&speed=200)

## Annotated Moves

I graded the moves of the Day 4 program in chess notation, where ! marks a
good move, !! a brilliant move, and !? an interesting move with a cost.

### Wildcard as Zero !

Day 2's `shape.awk` numbered the colors 0 to 5, red first. Day 4's
`shape()` moves the colors up to 1 to 6 and gives `?` the 0, and the 0
then works in two places:

* **Color test:** any product with a `?` cell in it is 0, so the test
  `c * seen * seen == seen * c * c` holds for a `?` cell with no `or`.
* **Value of seen:** seen = 0 means "no color yet", the same number as a
  `?` cell, and because 0 is below every color, seen = max(seen, c) leaves
  seen alone on a `?` cell.

Stones has no `and` or `or` command. A direct port of "c is unknown, or
seen is unknown, or the two colors match" would take three tests and
nested `if` blocks to combine the three tests.

### Color Table !!

`gen.py` runs the color test 49 times while it writes the program, once for
each pair of seen and c from 0 to 6, and the program appends the 49
results to A as constants. One read, `v = A[S + c]`, then does the test,
the max, and the update of seen, and the pass branches once, on `0 < v`.
The Python loop branches twice for the same work, on the color test and on
`c > seen`.

The index S + c lays a 7 by 7 table out flat with a row stride of 7, the
same flattening that put Day 3's bottom-left corner at A[a + d x w].

### Table per Barcode !?

Part 1 pays for the table again on every barcode. No command changes a
finished array, and each barcode gets a new A, so the program appends A[0]
and the 49 table entries for every barcode, 160 commands each time. On my
puzzle input of 4,006 barcodes, the tables take about 641,000 of the 4.4
million commands. A table kept in its own array would move the cost into
every pass, because a read needs its array directly under the index, and
each pass reads both the table and the cells.

### Zero Reserved for a Clash !

S = 7 x seen + 1 carries a + 1 so that S is at least 1 for every seen,
seen = 0 included. Every table entry for a cell that fits is then at least
1, the table can use 0 for a clash, and `0 < v` tells a fit from a clash
against a 1-command constant. Without the + 1, seen = 0 and c = 0 would
give an entry of 0, the same number as a clash. The + 1 also leaves A[0]
outside the table, free to hold the 1 that the program reads at the end of
each class.

### Constant Read from A[0] !!

When a class ends, the program has to turn c (an 8 by then) into S = 1 for
the next class, and orange needs one more array read to come back to its
column. A read of the 1 stored at A[0] gives the program S = 1 and gives
orange its read, in three commands:

```
S1 = A[0] = 1, a read that keeps stone O in step
red up one yellow up orange right one
```

`red up one` pushes a 0, `yellow up` multiplies c by 0, and
`orange right one` reads A[0], which holds the 1. A push of 1 costs one
command, but the push would leave c on the stack to drop, and orange one
column west of where the pass started.

### Padding Past the End !

A read at an index past the end of an array stops the interpreter, and
Stones has no `and` to guard a read with a bounds test. The program
appends L cells of 8 after the L cells of the barcode. A step from the
last cell of a class lands at most n cells past the end, and n never
passes L, so every read lands inside A. The pass tests the cell it read,
`c == 8`, and needs no copy of L on the stack.

The 8 is the smallest one-command constant above the six colors. Red's
vertical moves push 0, 1, 4, 5, 8, and 9, so `red up three` pushes the 8
without leaving red's lane, and a 7 takes a sideways move of red or a sum
of smaller constants.

Day 3 part 2 padded its array for the same reason: w rows of ground above
the map catch the corner reads that land above the map's top row. The
padding costs 13 commands per cell, the same as copying a cell into A.

### Recycled Values in the Clash Branch !

A clash resets n, start, I, and S, and the clash branch drops nothing:

* **New I:** v is 0 on a clash, so I = v + 50 builds the index of the
  first cell from v.
* **New S and new start:** the old I becomes S = I x 0 + 1, and start
  becomes start x 0.

Then n goes up by 1. The branch for a cell that fits also recycles a
value: v becomes the new S, because the read of A[S + c] used up the old
S. The setup of the scan recycles a value as well: the padding loop's
counter k ends at 0, and n = k + 1 = 1 turns the spent counter into the
first width. The Day 2
program dropped values with the same arithmetic, multiplying a value by 0
and adding the 0 into the number below the value.

### Tests Written as `<` !

`>` is `orange down two`, a vertical move, and `<` is `orange left two`,
which moves orange two columns west. Days 1 and 2 kept orange in one
column and wrote their comparisons with `>` and `==`, both vertical moves.
Days 3 and 4 read arrays inside loops, and each read moves orange one
column east, so the Day 3 and Day 4 programs write a test as `<` wherever
orange needs to come back west. In
Day 4, `0 < v` asks whether the table entry is above 0, and `start < n`
asks whether the scan has another class.

Each path through a pass reads two values for each `<`. A pass that stays
in its class reads v and the next cell and runs `0 < v`. A pass that ends a
class adds the read of A[0], the read of the next class's first cell, and
`start < n`. A pass with a clash reads v and A[50] and runs `0 < v`.

### One Loop for Three Counters !

[`solution.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Python/solution.py)
nests the classes inside the widths, and `solution_bare.py` runs n, start,
and i in one loop. In Stones, the flat loop saves columns for purple. Each
loop moves purple sideways, and every loop nested inside another loop
needs one more column for purple's drift. By the column count in the
[Stones patterns file](https://github.com/charlesreid1/aoc26/blob/main/stones/stones_patterns.md),
the barcode loop with loops for widths, classes, and cells nested inside
it would need six columns for purple, two more than the four columns, 7
to 10, that the layout gives purple.

Each pass also reads the next cell before the pass ends, so the end of a
class shows up in the same pass as the `i >= length` test of
`solution_bare.py`, and the Stones scan runs one pass for each pass of the
Python loop.

### Array Drop !

At the end of each barcode, part 1 drops c and A. `green left` drops a
value, but `green left` moves green sideways, out of its lane in column 11,
and the Day 2 drop, `0 * +`, is a type error on an array. The program
compares each value with 9 and drops the resulting bool with an `if` whose
branches are empty:

```
drop c and A
red down three orange up two purple up purple down purple right red down three orange up two purple up purple down purple right
```

An array compared with a number gives `false`, and the empty `if` pops the
bool. The drop takes five vertical commands per value, and works on a
number or an array.

## Part 2

Part 2 builds one A for the whole document: A[0] and the table once, then a
loop over the lines that appends every line's cells to A and adds each
line's length to L, then the L cells of 8, and one scan. On the second
example, part 2 prints 16 after 11,631 commands. On the larger input, the
32 lines join into 311 cells, and part 2 prints 17 after 31,338 commands.

My puzzle input joins into one barcode of 20,000 cells. The scan takes
27,837 passes, 2.4 million commands, and 0.43 seconds in the release build.
The width that works takes 20,000 of those passes, one read of each cell,
and the smaller widths take the other 7,837 passes.

## Programs

A Python script,
[`gen.py`](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Stones/gen.py),
writes the part 1 and part 2 programs from the same library of macros as
Days 1 to 3, with one function, `pad_and_scan`, for the padding and the
scan of both programs. `gen.py` stops with an error if a stone could leave
its lane inside an `if` or a loop. On the examples, the larger input, and
my puzzle input, no stone runs into another stone, and part 1 printed the
sum of `solution.py` on 500 random inputs. The
[Day 4 readme](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Stones/Readme.md)
covers running the programs, there are commented versions of the
[part 1](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Stones/solution_comments.stn)
and
[part 2](https://github.com/charlesreid1/aoc26/blob/main/Day-04/Stones/solution2_comments.stn)
solutions, and the
[Stones patterns file](https://github.com/charlesreid1/aoc26/blob/main/stones/stones_patterns.md)
collects the patterns from every Stones program so far.
