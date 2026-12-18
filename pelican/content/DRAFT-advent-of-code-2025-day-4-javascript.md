Title: Advent of Code 2025: Day 4: Paper Rolls in Obfuscated JavaScript
Date: 2025-12-16 19:01
Category: Computer Science
Tags: javascript, obfuscation, code golf, advent of code, prompts
Status: draft

The JavaScript solution to
[Day 4](https://adventofcode.com/2025/day/4) of Advent of Code 2025,
[`solution.js`](https://github.com/charlesreid1/aoc25/blob/main/Day-04/JavaScript/solution.js),
runs under Node.js and fits both parts into nine dense rows of code:

```js
// Day 4: Printing Department
// Counts accessible paper rolls (@ with <4 adjacent @)
// Then iteratively removes accessible rolls
// Output: part1\npart2
// Dimensions: ~66x9 characters
// Node.js required
i=require('fs').readFileSync(0,'utf8');l=i.split('\n');R=l.length;C=
Math.max(...l.map(r=>r.length));g=l.map(r=>[...r.padEnd(C,'.')]);d=
[[-1,-1],[-1,0],[-1,1],[0,-1],[0,1],[1,-1],[1,0],[1,1]];p=t=0;g2=g.
map(r=>[...r]);for(r=0;r<R;r++)for(c=0;c<C;c++)if(g[r][c]=='@'){a=
0;for([x,y]of d)if((n=r+x)>=0&&n<R&&(m=c+y)>=0&&m<C&&g[n][m]=='@')
a++;if(a<4)p++}while(1){q=[];for(r=0;r<R;r++)for(c=0;c<C;c++)if(g2
[r][c]=='@'){a=0;for([x,y]of d)if((n=r+x)>=0&&n<R&&(m=c+y)>=0&&m<C
&&g2[n][m]=='@')a++;if(a<4)q.push([r,c])}if(!q.length)break;t+=q.
length;for([r,c]of q)g2[r][c]='.'}console.log(p+'\n'+t)
```

The puzzle input is a grid of paper rolls (`@`) and empty floor (`.`). A
forklift can reach a roll when fewer than four of the eight cells around
the roll hold rolls. Part 1 counts the rolls a forklift can reach. In part
2, the forklifts remove reachable rolls until no roll is reachable, and the
answer counts every roll removed. On the example's 10 by 10 grid,
`node solution.js < example` prints 13 and 43.

## The Prompt

The program came out of
[`js_prompt.txt`](https://github.com/charlesreid1/aoc25/blob/main/js_prompt.txt),
which has an AI model write a clean Node.js solution and golf the clean
solution down to the fewest characters, then pack the code into a dense
block. The prompt warns about automatic semicolon insertion, the
JavaScript rule that ends a statement at certain line breaks, and says to
break lines after an operator or an open bracket.

## The Program

The golfed code leans on these tricks:

* **No declarations.** None of the 17 variables gets `let`, `const`, or
  `var`, so in sloppy mode (JavaScript without `"use strict"`) all 17 are
  globals.
* **Standard input by number.** `require('fs').readFileSync(0,'utf8')`
  reads file descriptor 0, standard input.
* **Even rows.** `[...r.padEnd(C,'.')]` pads every row with `.` to the
  width of the longest row and spreads the row into an array of
  characters.
* **Assignments inside the bounds test.**
  `(n=r+x)>=0&&n<R&&(m=c+y)>=0&&m<C&&g[n][m]=='@'` computes the neighbor's
  row and column inside the test, and the `&&` chain stops before `g[n]`
  can name a row outside the grid, where `g[n][m]` would throw a
  `TypeError`.
* **Line breaks mid-expression.** Rows end on `C=`, `d=`, `g.`, `a=`, and
  `q.`, where the parser has to keep reading. One row ends on the bare name
  `g2`, and the next row opens with `[r][c]`, so JavaScript reads
  `g2[r][c]` as one expression.

The neighbor count appears twice in the source, once over the grid `g` for
part 1 and once over the copy `g2` for part 2, and the first round of part
2 finds the same 13 rolls that part 1 counted. The nine rows of code run
from 55 to 68 characters wide, and the comment block on top gives the size
as "~66x9 characters". The program prints 13 and 43 under Node 26.
