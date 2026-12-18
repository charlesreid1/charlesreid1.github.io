Title: Advent of Code 2025: Day 3: Battery Banks in Obfuscated C
Date: 2025-12-16 18:55
Category: Computer Science
Tags: c, obfuscation, ioccc, code golf, advent of code, prompts
Status: draft

Two functions named `O` and `l` solve both parts of
[Day 3](https://adventofcode.com/2025/day/3) of Advent of Code 2025 in
[`solution.c`](https://github.com/charlesreid1/aoc25/blob/main/Day-03/C/solution.c),
a C program of 679 bytes:

```c
#include<stdio.h>
long long O(char*O0){long long OO=0;for(int I1=0;O0[I1];I1++)for(int II=I1+1;O0[
II];II++){int l1=(O0[I1]-'0')*10+O0[II]-'0';if(l1>OO)OO=l1;}return OO;}
long long l(char*O0,int O1){int I1=0;while(O0[I1])I1++;if(I1<O1)return 0;char ll[
13];int II=0;for(int OO=0;OO<O1;OO++){int l1=I1-O1+OO;char I='0';int O=II;for(int
l=II;l<=l1;l++)if(O0[l]>I){I=O0[l];O=l;}ll[OO]=I;II=O+1;}ll[O1]=0;long long OO0=0
;for(int I=0;I<O1;I++)OO0=OO0*10+ll[I]-'0';return OO0;}
int main(void){char _[999];long long __=0,___=0;while(fgets(_,999,stdin)){int ____
=0;while(_[____]&&_[____]!='\n')____++;_[____]=0;if(!_[0])continue;__+=O(_);___+=l
(_,12);}printf("%lld\n%lld\n",__,___);}
```

Each line of the puzzle input is a bank of batteries, one digit from 1 to 9
per battery. Turning on two batteries in a bank makes a two-digit number
from their digits, in bank order, and part 1 asks for the sum of the largest
such number from each bank. Part 2 turns on twelve batteries per bank. On
the example's four banks, the program prints 357 for part 1 and
3121910778619 for part 2, one answer per line.

## Two Functions

`O()` solves part 1 by brute force. For every pair of positions `I1 < II`
in the bank `O0`, the function forms `(O0[I1]-'0')*10+O0[II]-'0'` and keeps
the largest value in `OO`.

`l()` solves part 2 greedily. A 12-digit pick from a bank of n digits has
to start in the first n - 11 positions, so `l()` takes the largest digit
there. The second digit comes from the positions after the first digit, in
a window that ends one position later, and the window moves on the same way
for each of the 12 digits. A bank shorter than 12 digits scores 0.

`main()` reads each line with `fgets` into a 999-byte buffer named `_`,
cuts off the newline, skips blank lines, and adds the two scores to `__`
and `___`.

## Look-Alike Names

Every name in the program comes from characters that look alike: capital
`O` and the digit 0, lowercase `l`, capital `I`, and the digit 1, and
underscores in runs of one to four. The part 1 function is `O`, the part 2
function is `l`, and both names come back inside `l()`, where `int O` holds
the index of the best digit so far and the loop variable `l` walks the
window. C allows both declarations because each declaration lives in its
own block and hides the function name inside that block. `OO` is the best
pair in `O()` and the loop counter over output digits in `l()`, `O0` is the
bank, `O1` is the number of digits to pick, and `OO0` is the 12-digit
result.

## Building

The program went into the repo on the same evening as the C obfuscation
prompt
[`c_prompt.txt`](https://github.com/charlesreid1/aoc25/blob/main/c_prompt.txt),
along with a Makefile in the same folder. Built with the
Makefile's flags, `-Wall -Wextra -pedantic -std=c11`, by Apple clang (which
macOS installs under the name `gcc`), the program draws two
`-Wmisleading-indentation` warnings. In both places, a statement follows a
`for` loop on the same line, where the statement looks like part of the
loop body.
