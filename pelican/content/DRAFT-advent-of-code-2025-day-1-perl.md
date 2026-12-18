Title: Advent of Code 2025: Day 1: A Safe Dial in Obfuscated Perl
Date: 2025-12-09 17:39
Category: Computer Science
Tags: perl, obfuscation, code golf, advent of code, prompts
Status: draft

[Day 1](https://adventofcode.com/2025/day/1) of Advent of Code 2025 is a
safe dial, and the obfuscated Perl program
[`solution.pl`](https://github.com/charlesreid1/aoc25/blob/main/Day-01/Perl/solution.pl)
solves part 1 of the puzzle in 312 bytes:

```perl
# the dial turns 
# left and right
# counting zeros
# fifty starts, mod a hundred
# R adds L, subtracts, zero increments
# answer from arithmetic dance
# magic obscures simple truth
$_=q[0123456789];$p=ord(substr$_,2,1);
$c=0;while(<>){/^([LR])(\d+)$/ or next;
$p=($p+($1eq"R"?$2:-$2))%100;
$c+=!$p}print"$c\n";
```

The safe's dial runs from 0 to 99 and starts at 50, and the puzzle input is
a list of rotations such as `L68` and `R48`, each a direction and a number
of clicks. Part 1 asks how many rotations leave the dial pointing at 0. The
ten rotations in the example leave the dial at 0 three times, and
`perl solution.pl < example` prints 3. Part 2 also counts the clicks that
pass 0 in the middle of a rotation, and the Perl program stops at part 1.

## The Program

The seven comment lines at the top are a poem, and four lines of code do
the work:

* **A hidden 50.** `$_=q[0123456789]` puts the ten digits in `$_`, and
  `ord(substr$_,2,1)` takes the character at index 2, the digit `2`, whose
  ASCII code is 50. The number 50 never appears in the source, and
  `while(<>)` later reads each line of input into `$_` and overwrites the
  digits.
* **The regex as a parser.** `/^([LR])(\d+)$/ or next` skips any line that
  is not a rotation and leaves the direction in `$1` and the clicks in
  `$2`.
* **Perl's modulo.** `$p=($p+($1eq"R"?$2:-$2))%100` adds the clicks for a
  right turn and subtracts them for a left turn. In Perl, `%` with a
  positive right side never returns a negative number, so the first
  rotation in the example, `L68` from 50, gives `-18 % 100`, which is 82.
  In C, `-18 % 100` is -18.
* **A boolean as a count.** `!$p` is 1 when the dial points at 0 and an
  empty string otherwise, which Perl reads as 0 in arithmetic, so
  `$c+=!$p` counts the zeros.

## The Prompt

The program came out of
[`perl_prompt.txt`](https://github.com/charlesreid1/aoc25/blob/main/perl_prompt.txt),
which has an AI model write a clean Perl solution and golf the clean
solution down to the fewest characters, with implicit `$_` and
single-letter globals. An obfuscation pass then writes numbers as
expressions, which is where the 50 went, and the last pass adds a comment
block with a cryptic hint, the poem at the top of the program. The program
prints 3 on the example under Perl 5.34.
