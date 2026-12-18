Title: Advent of Code 2025: Day 2: A Christmas Tree in Obfuscated C
Date: 2025-12-09 18:15
Category: Computer Science
Tags: c, obfuscation, ioccc, code golf, advent of code, prompts
Status: draft

We're working on an obfuscated version of the
[Stones solution]({filename}2026-advent-of-code-stones.md) to Advent of
Code 2026 Day 1. Meanwhile, please enjoy last year's obfuscated abomination
in C,
[`solution.c`](https://github.com/charlesreid1/aoc25/blob/main/Day-02/C/solution.c),
which solves part 1 of [Day 2](https://adventofcode.com/2025/day/2) from
Advent of Code 2025:

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<stdint.h>
#include<ctype.h>
                                 int main
                                (int a,
                                char**
                               b){FILE*
                              f;long s;
                             char*i,*p,*
                             q;uint64_t t
                            =0,x,y;int n=
                            0,c,k;if(a-2)
                           return!fprintf(
                          stderr,"Use: %s "
                          "<file>\n",*b);f=
                          fopen(b[1],"r");if
                         (!f)return!fprintf(
                        stderr,"No file: %s\n"
                        ,b[1]);fseek(f,0,2);s=
                       ftell(f);fseek(f,0,0);i
                       =malloc(s+1);fread(i,1,s
                       ,f);i[s]=0;fclose(f);for
                      (p=q=i;*p;(*p-32&&*p-9&&*
                     p-10&&*p-13)?(*q++=*p):0,++
                     p);*q=0;for(p=i;*p;n++){char
                     *d=strchr(p,'-');p=strchr(d,
                      ',');p=p?p+1:d+strlen(d);}
                    uint64_t*m=malloc(2*n*8);for(p
                   =i;*p;){char*d=strchr(p,'-');*m
                  ++=strtoull(p,0,10);*m++=strtoull
                  (d+1,0,10);p=strchr(d,',');p=p?p+
                  1:d+strlen(d);}m-=2*n;for(k=1;k<7;
                 k++){uint64_t e=1,g=k==1?1:1;int j;
                 for(j=0;j<k-1;j++)g*=10;for(j=0;j<k;
                j++)e*=10;for(x=g;x<e;x++){char v[32]
               ,w[64];snprintf(v,32,"%llu",x);snprintf
               (w,64,"%s%s",v,v);y=strtoull(w,0,10);for
               (c=0;c<n;c++)if(y>=m[2*c]&&y<=m[2*c+1]){
              t+=y;break;}}}printf("%llu\n",t);free(m);
                          free(i);return 0;}
```

The problem gives you ranges of ID numbers and asks for the sum of every ID
in the ranges that is a string of digits repeated twice, like 55, 6464,
or 123123. The tree takes each number from 1 to 999999, prints it twice in
a row to make a candidate ID, and adds up the candidates that land inside a
range. The tree compiles with `gcc -o solution solution.c` and prints
1227775554 on the problem's example.

The tree came out of a prompt that walks an AI model through obfuscating a
working C program in rounds, in the tradition of the
[International Obfuscated C Code Contest](https://www.ioccc.org/) (IOCCC),
a contest for the least readable C program.

## The Approach

The prompt follows a plan that works for any program:

1. Start from a correct, readable reference implementation, and record its
   answer on the example input.
2. Transform the code in passes, one family of techniques per pass. After
   every pass, compile, run, and compare the answer to the reference, so a
   pass that breaks the program gets caught right away.
3. Order the passes from the inside out: program structure first, then
   names, and the visual shape last. The
   shape comes last because fitting code into a picture only works once
   the code is compact and has stopped changing.
4. Finish with strict compiler warnings and a write-up.

## The Reference Implementation

The reference implementation,
[`round1.c`](https://github.com/charlesreid1/aoc25/blob/973e775/Day-02/C/round1.c),
is 138 lines of ordinary C: a `Range` struct, a function to parse the
ranges, a function to test whether an ID falls inside any range, and a
function that generates the candidates:

```c
for (int k = 1; k <= 6; k++) {
    uint64_t start = (k == 1) ? 1 : 1;
    for (int i = 0; i < k - 1; i++) start *= 10;

    uint64_t end = 1;
    for (int i = 0; i < k; i++) end *= 10;

    for (uint64_t x = start; x < end; x++) {
        // Create number by repeating x twice
        char buf1[32], buf2[64];
        snprintf(buf1, sizeof(buf1), "%llu", x);
        snprintf(buf2, sizeof(buf2), "%s%s", buf1, buf1);

        uint64_t invalid_id = strtoull(buf2, NULL, 10);

        if (is_in_range(invalid_id, ranges, num_ranges)) {
            total += invalid_id;
        }
    }
}
```

The line `(k == 1) ? 1 : 1` picks 1 either way. The tree keeps that line
as `g=k==1?1:1`.

## The Prompt

The prompt,
[`obfuscator_prompt.md`](https://github.com/charlesreid1/aoc25/blob/main/Day-02/C/obfuscator_prompt.md),
casts the model as an IOCCC expert and takes two inputs: the reference
implementation and a target shape (here, a Christmas tree). The work runs
in rounds:

1. **Analysis and plan.** Describe the program, count its characters, and
   draw the target shape as a grid of `#` and `.` cells.
2. **Structural obfuscation.** Merge every function into `main()`. Replace
   `if` and loops with the ternary operator (`a ? b : c`), the comma
   operator (which runs two expressions in a row), and short-circuit
   evaluation (`a && f()` calls `f` only when `a` is true).
3. **Identifier obfuscation.** Rename everything to single characters.
4. **Shape fitting.** Lay the code into the `#` cells of the grid.
5. **Polish.** Compile under gcc and clang with `-Wall -Wextra -pedantic`.

Every round shows the full source and confirms that it compiles and prints
the right answer. The program has to stay under the IOCCC limit of 4096
meaningful characters, and the prompt ends with "Creativity is paramount.
Surprise me with techniques I didn't list."

## Techniques in the Tree

Six techniques turn the reference implementation into the tree:

* **One function.** The three helper functions are folded into `main()`,
  and the range test becomes an inner `for` loop that ends in `break`.
* **Single-letter names.** `argc` and `argv` become `a` and `b`, the input
  file is `f`, the range list is `m`, and the running total is `t`.
* **Work in the loop header.** The whitespace stripper is a `for` loop with
  no body. Its increment, `(*p-32&&*p-9&&*p-10&&*p-13)?(*q++=*p):0,++p`,
  copies a character unless the character is a space, tab, newline, or
  carriage return (ASCII 32, 9, 10, and 13), then moves to the next
  character.
* **Merged statements.** `return!fprintf(stderr,...)` prints an error and
  returns in one statement. `fprintf` returns the number of characters it
  printed and `!` turns that number into 0, so the tree exits with status 0
  on an error where the reference implementation exited with 1.
* **Line breaks between tokens.** C treats a newline like a space, so a row
  of the tree can end anywhere a space could go, as in `char**` followed
  by `b){FILE*`.
* **Split strings.** The compiler joins adjacent string literals, so the
  usage message splits across two rows as `"Use: %s "` and `"<file>\n"`.

Every row of the tree is centered on the same column, and the rows widen
from 8 characters at the top to 41 at the bottom, over a trunk of
`free(i);return 0;}`. The tree has no comments or filler, so every
character in it is code. The program went from 138 lines and 3385 bytes to
42 lines and 1853 bytes, with 944 characters that are not whitespace, well
under the 4096 limit. On macOS, `gcc -Wall -Wextra -pedantic -std=c11`
(Apple clang 21) compiles the tree with four `-Wmisleading-indentation`
warnings, each where a statement follows an `if` or a `for` on the same
row of the tree.

Merry Christmas, ya filthy animal.
