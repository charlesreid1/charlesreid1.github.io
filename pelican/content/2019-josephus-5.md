Title: The Josephus Problem: Part 5: Solving the General Case
Date: 2019-03-24 14:00
Category: Computer Science
Tags: graphs, puzzles, algorithms, josephus, latex, combinatorics

This is Part 5 of an N-part series.

* [The Josephus Problem: Part 1: The Problem](https://charlesreid1.github.io/the-josephus-problem-part-1-the-problem.html)
* [The Josephus Problem: Part 2: Two Examples](https://charlesreid1.github.io/the-josephus-problem-part-2-two-examples.html)
* [The Josephus Problem: Part 3: Solving the Double Step Case](https://charlesreid1.github.io/the-josephus-problem-part-3-solving-the-double-step-case.html)
* [The Josephus Problem: Part 4: Solving the Double Step Case with Algorithm S](https://charlesreid1.github.io/the-josephus-problem-part-4-solving-the-double-step-case-with-algorithm-s.html)
* [The Josephus Problem: Part 5: Solving the General Case](https://charlesreid1.github.io/the-josephus-problem-part-5-solving-the-general-case.html)

[TOC]

## Solving the General Case

In [Part 3](https://charlesreid1.github.io/the-josephus-problem-part-3-solving-the-double-step-case.html)
and [Part 4](https://charlesreid1.github.io/the-josephus-problem-part-4-solving-the-double-step-case-with-algorithm-s.html)
we solved the Josephus problem for a step size of $m = 2$.
Both solutions leaned on the number 2: Algorithm D doubles numbers
modulo $2n + 1$, and the backward step in Algorithm S doubles a label
and subtracts $2n + 1$. For a general step size $m$, there is no
doubling to lean on.

In this blog post we cover three ways to solve the general case:

- Simulation, which walks around the circle and computes the
  full removal order
- A recurrence on the circle size, which finds the last item
  removed with $n$ lines of arithmetic
- Algorithm S for any step size, which finds the $k^{th}$ item
  removed without walking around the circle

Our running example is the case Knuth gives in his problem statement,
$n = 8, m = 4$, whose solution is $54613872$ (see
[Part 2](https://charlesreid1.github.io/the-josephus-problem-part-2-two-examples.html)
for the step-by-step diagrams). At the end we answer the question
Knuth asks in the exercise, the order of execution for $n = 24, m = 11$.

<table>
<tr>
<td>
<b>Circle index:</b><br />
<img alt="josephus circle n = 8 m = 4 indexed by circle location"
src="images/josephus_8_4_circleix.png" width="350px" />
</td>
<td>
<b>Removal index:</b><br />
<img alt="josephus circle n = 8 m = 4 indexed by removal order"
src="images/josephus_8_4_removalix.png" width="350px" />
</td>
</tr>
</table>


## Simulation

The most direct method is the walk we carried out by hand in Part 2:
walk around the circle, count off $m$ items, remove the $m^{th}$ item,
and repeat until the circle is empty.

In [Part 1](https://charlesreid1.github.io/the-josephus-problem-part-1-the-problem.html)
we used a circular linked list to model the circle. The Python version
below uses a plain Python list, and jumps from one removal to the next
with modular arithmetic:

```python
def josephus(n, m):
    circle = list(range(1, n + 1))
    order = []
    i = 0
    while circle:
        i = (i + m - 1) % len(circle)
        order.append(circle.pop(i))
    return order
```

After each `pop`, the item after the removed item slides into index `i`,
so the next count starts from index `i`. Running `josephus(8, 4)` gives

```
[4, 8, 5, 2, 1, 3, 7, 6]
```

which is the list of items in the order they are removed: item 4 goes
first, item 8 goes second, and item 6 goes last. Inverting this list
(item 1 sits at position 5 of the list, item 2 sits at position 4,
and so on) gives Knuth's answer, $54613872$.

The simulation computes the entire removal order. With a linked list,
each removal walks $m - 1$ nodes, so simulating the whole circle takes
about $n(m - 1)$ steps. That cost is fine for a computer and 8 sushi
plates, and a lot less fine for a person and 5 million sushi plates.


## Recurrence on Circle Size

If we only want to know which item goes last, we can skip the circle
and work with the circle size instead.

Write $J(c)$ for the circle position of the last item removed from
a circle of $c$ items with step size $m$. A circle of 1 item is easy:

$$
J(1) = 1
$$

Now take a circle of $c$ items. The first removal takes out the item
at position $m$ (wrapping around the circle if $m > c$), and counting
starts again at the item right after the removed item. Renumber the
$c - 1$ items left in the circle, starting from that item as item 1.
The renumbered circle is a Josephus circle of size $c - 1$ with the
same step size, so its last item removed is renumbered item $J(c - 1)$.

Renumbered item $r$ sits $r$ places past the removed item, which puts
it at old position $((r + m - 1) \mod c) + 1$. Plugging in
$r = J(c - 1)$:

$$
J(c) = \left( \left( J(c - 1) + m - 1 \right) \mod c \right) + 1
$$

Here is the recurrence carried out for $n = 8, m = 4$:

```
 c  | J(c-1) + 3 | mod c | J(c)
----|------------|-------|------
 1  |     -      |   -   |   1
 2  |     4      |   0   |   1
 3  |     4      |   1   |   2
 4  |     5      |   1   |   2
 5  |     5      |   0   |   1
 6  |     4      |   4   |   5
 7  |     8      |   1   |   2
 8  |     5      |   5   |   6
```

Item 6 is removed last, and Knuth's answer $54613872$ agrees: the sixth
digit is 8.

In Python:

```python
def last_item(n, m):
    j = 1
    for c in range(2, n + 1):
        j = (j + m - 1) % c + 1
    return j
```

The recurrence takes $n - 1$ steps of arithmetic and never builds a
circle. The recurrence only answers one question: which item goes
last.


<br />
<br />
----------
<br />
<br />


## Algorithm S for Any Step Size

At the end of Part 4 we noted that Algorithm S extends to any step
size $m$.

### The Algorithm

Start with the $n$ items in the circle labeled $1 \dots n$ by circle
position. Walk around the circle starting at item 1, and at each item:

1. If the item's label is a multiple of $m$, say $mk$, remove the item.
   It is the $k^{th}$ item removed.

2. Otherwise, skip the item and give it the next unused label,
   starting from $n + 1$.

3. Move to the next item still in the circle, and repeat until the
   circle is empty.

Fact 4 from Part 4 (the labels are visited in increasing order) never
used the step size, so it holds for any $m$. The walk visits labels
1, 2, 3, and up, skipping $m - 1$ labels and removing the next label.
Each of the $n$ removals comes after $m - 1$ skips, so the skips hand
out $n(m - 1)$ new labels, and the labels run from 1 to $mn$.

### Labeling the Circle for n = 8, m = 4

The first pass around the circle visits labels 1 through 8:

```
 label | item | action
-------|------|------------------------
   1   |   1  | skip, relabel as 9
   2   |   2  | skip, relabel as 10
   3   |   3  | skip, relabel as 11
   4   |   4  | remove (1st)
   5   |   5  | skip, relabel as 12
   6   |   6  | skip, relabel as 13
   7   |   7  | skip, relabel as 14
   8   |   8  | remove (2nd)
```

The walk continues through label 32 $= mn$. Collecting the labels
for each item:

```
 item | labels                                 | removed
------|----------------------------------------|---------
   1  | 1, 9, 15, 20                           |   5th
   2  | 2, 10, 16                              |   4th
   3  | 3, 11, 17, 21, 24                      |   6th
   4  | 4                                      |   1st
   5  | 5, 12                                  |   3rd
   6  | 6, 13, 18, 22, 25, 27, 29, 30, 31, 32  |   8th
   7  | 7, 14, 19, 23, 26, 28                  |   7th
   8  | 8                                      |   2nd
```

The removal index of each item is its last label divided by 4. Reading
down the last column gives $54613872$, Knuth's answer again.

Item 6 collects ten labels on its way to being removed last. Near the
end, items 6 and 7 are the only items left, and item 6 gets skipped
three times in a row once item 7 is gone.

### The Backward Step

In Part 4, Fact 7 told us which label an item held before its current
label. The same idea works for any $m$, with a little more bookkeeping.

The labels come in blocks of $m$: $m - 1$ skips followed by one
removal. Label $L > n$ was handed out by skip number $s = L - n$.
The $s^{th}$ skip falls in block number
$\left\lfloor (s - 1)/(m - 1) \right\rfloor + 1$, and each earlier
block holds one removal label, so the $s^{th}$ skip happens at label

$$
s + \left\lfloor{ \frac{s - 1}{m - 1} }\right\rfloor
$$

That label is the label the same item held before label $L$.
For $m = 2$ this formula reduces to $2s - 1$, the backward step
from Part 4.

To find the item removed $k^{th}$, start at label $mk$ and apply
the backward step until the label is $n$ or smaller. For $n = 8, m = 4$,
Knuth tells us the first man is fifth to go. Starting from label
$4 \times 5 = 20$:

- $L = 20$: $s = 12$, and $12 + \lfloor 11/3 \rfloor = 15$
- $L = 15$: $s = 7$, and $7 + \lfloor 6/3 \rfloor = 9$
- $L = 9$: $s = 1$, and $1 + \lfloor 0/3 \rfloor = 1$

The chain $20 \rightarrow 15 \rightarrow 9 \rightarrow 1$ lands on
item 1, and the labels match item 1's row of the table in reverse.

In Python:

```python
def removed_kth(n, m, k):
    # circle position of the k-th item removed, for m >= 2
    L = m * k
    while L > n:
        s = L - n
        L = s + (s - 1) // (m - 1)
    return L
```

### Checking Part 1's Diagram

The TikZ code in Part 1 drew the Josephus permutation for $n = 11, m = 4$:

<img alt="josephus circle diagram for n = 11 m = 4 with directed edges"
src="images/poly_directed_circ.png" width="350px" />

$$
\left( 1 \, 3 \, 7 \, 6 \, 4 \right)
\left( 2 \, 8 \right)
\left( 5 \, 9 \, 11 \right)
\left( 10 \right)
$$

The cycle $(5 \, 9 \, 11)$ includes $9 \rightarrow 11$, so item 9
should be removed last. The backward chain from label $4 \times 11 = 44$:

$$
44 \rightarrow 43 \rightarrow 42 \rightarrow 41 \rightarrow 39
\rightarrow 37 \rightarrow 34 \rightarrow 30 \rightarrow 25
\rightarrow 18 \rightarrow 9
$$

lands on item 9.

### Length of the Backward Chain

In Part 4, each backward step doubled the gap between a label and
$2n + 1$. For a general step size, measure the gap from the top label,
$g = mn - L$. Dropping the floor in the backward step gives
$L' \leq (ms - 1)/(m - 1)$, and with $s = L - n$,

$$
g' = mn - L' \geq \frac{m g + 1}{m - 1}
$$

Each backward step multiplies the gap by at least $m/(m - 1)$.
The chain for the last item starts at a gap of 0, reaches a gap of
at least 1 after one step, and stops once the gap reaches $(m - 1)n$,
so the chain takes at most

$$
1 + \log_{m/(m-1)} \left( (m - 1) n \right)
$$

steps. For a fixed step size, the chain length grows with the
logarithm of $n$, while the cost of the simulation grows with $n$ itself.
With 5 million sushi plates, the chain for the last plate takes
39 steps when $m = 3$ and 167 steps when $m = 11$.

For small circles with long steps, the chain can take more steps
than the recurrence. For $n = 24, m = 11$, the chain for the last
item takes 39 steps, and the recurrence takes 23 steps. Algorithm S
pays off when $n$ is large compared with $m$.


<br />
<br />
----------
<br />
<br />


## Knuth's Exercise: n = 24, m = 11

Back in Part 1 we quoted Knuth's exercise:

> Write a program which prints out the order of execution when
> $n = 24, m = 11$.

Running `josephus(24, 11)` gives the items in the order they are
removed:

```
11, 22,  9, 21, 10, 24, 14,  4,
19, 13,  6,  2, 23, 20,  1,  5,
12, 18, 16, 17,  8,  3,  7, 15
```

In the format Knuth uses for $n = 8, m = 4$ (for each man in the
circle, his place in the execution order), the answer is

```
15, 12, 22,  8, 16, 11, 23, 21,
 3,  5,  1, 17, 10,  7, 24, 19,
20, 18,  9, 14,  4,  2, 13,  6
```

The first man is fifteenth to go, the second man is twelfth to go,
and so on. Written in cycle form:

$$
\left( 1 \, 15 \, 24 \, 6 \, 11 \right)
\left( 2 \, 12 \, 17 \, 20 \, 14 \, 7 \, 23 \, 13 \, 10 \, 5 \, 16 \, 19 \, 9 \, 3 \, 22 \right)
\left( 4 \, 8 \, 21 \right)
\left( 18 \right)
$$

The cycle $(18)$ means man 18 is executed eighteenth.
All three methods agree on the last man: the simulation ends with 15,
`last_item(24, 11)` returns 15, and `removed_kth(24, 11, 24)` returns 15.


## General Case Summary

The three methods answer different questions at different costs:

1. **Simulation:** walk the circle and remove every $m^{th}$ item.
   Gives the full removal order in about $n(m - 1)$ steps.

2. **Recurrence on circle size:** start from $J(1) = 1$ and apply
   $J(c) = ((J(c - 1) + m - 1) \mod c) + 1$ up to $c = n$.
   Gives the last item removed in $n - 1$ steps.

3. **Algorithm S:** start at label $mk$ and apply the backward step
   $s + \lfloor (s - 1)/(m - 1) \rfloor$, with $s = L - n$, until the
   label is $n$ or smaller. Gives the $k^{th}$ item removed in a number
   of steps that grows with the logarithm of $n$.

So if you find yourself in Knuth's circle of 24 men with every
eleventh man executed, ask for position 15. You will be the last man
left in the circle, with 23 executions' worth of time to talk your
way out.
