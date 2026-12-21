Title: The Josephus Problem: Part 4: Solving the Double Step Case with Algorithm S
Date: 2019-03-23 14:00
Category: Computer Science
Tags: graphs, puzzles, algorithms, josephus, latex, combinatorics

This is Part 4 of an N-part series.

* [The Josephus Problem: Part 1: The Problem](https://charlesreid1.github.io/the-josephus-problem-part-1-the-problem.html)
* [The Josephus Problem: Part 2: Two Examples](https://charlesreid1.github.io/the-josephus-problem-part-2-two-examples.html)
* [The Josephus Problem: Part 3: Solving the Double Step Case](https://charlesreid1.github.io/the-josephus-problem-part-3-solving-the-double-step-case.html)
* [The Josephus Problem: Part 4: Solving the Double Step Case with Algorithm S](https://charlesreid1.github.io/the-josephus-problem-part-4-solving-the-double-step-case-with-algorithm-s.html)
* [The Josephus Problem: Part 5: Solving the General Case](https://charlesreid1.github.io/the-josephus-problem-part-5-solving-the-general-case.html)

[TOC]

## Solving the Double Step Case, Again

In [Part 3](https://charlesreid1.github.io/the-josephus-problem-part-3-solving-the-double-step-case.html)
we mentioned that the Josephus Problem for a step size of $m = 2$
can be solved two ways:

- Algorithm D: Doubling Permutation Algorithm
- Algorithm S: Label Skipped Nodes Algorithm

Part 3 covered Algorithm D, which writes the doubling
permutation of $\{1, 2, \dots, 2n\}$, factors it into cycles,
reverses the cycles, and erases every number larger than $n$.
We saw that the recipe works, and we saw where the powers of 2
come from, but we never pinned down why reversing and erasing
produces the Josephus permutation.

In this blog post we cover Algorithm S, which hands out new
labels to the items that get skipped as we walk around the circle.
Algorithm S is easy to carry out by hand and easy to reason about,
and once we understand why Algorithm S works, we get the explanation
for Algorithm D for free: the doubling permutation is Algorithm S
run backwards.


## Algorithm S: Label Skipped Nodes

### The Algorithm

Start with the $n$ items in the circle labeled $1 \dots n$
by their position in the circle, the same as in the previous posts.
Then walk around the circle starting at item 1, and at each item:

1. If the item has an odd label, skip the item and give it
   the next unused label. The first item skipped gets label $n+1$,
   the second item skipped gets label $n+2$, and so on.

2. If the item has an even label $2k$, remove the item from
   the circle. It is the $k^{th}$ item removed.

3. Move to the next item still in the circle, and repeat
   until the circle is empty.

### Labeling the Circle for n = 11

We will use the example from
[Part 2](https://charlesreid1.github.io/the-josephus-problem-part-2-two-examples.html)
and Part 3, $n = 11, m = 2$.

The first pass around the circle visits labels 1 through 11.
Item 1 is skipped and gets label 12, item 2 is removed first,
item 3 is skipped and gets label 13, and so on around the circle:

```
 label | item | action
-------|------|------------------------
   1   |   1  | skip, relabel as 12
   2   |   2  | remove (1st)
   3   |   3  | skip, relabel as 13
   4   |   4  | remove (2nd)
   5   |   5  | skip, relabel as 14
   6   |   6  | remove (3rd)
   7   |   7  | skip, relabel as 15
   8   |   8  | remove (4th)
   9   |   9  | skip, relabel as 16
  10   |  10  | remove (5th)
  11   |  11  | skip, relabel as 17
```

After the first pass, items 1, 3, 5, 7, 9, and 11 are left
in the circle, holding labels 12 through 17. The new labels
were handed out in circle order, so the second pass visits
labels 12, 13, 14, and up in order, and the same odd and even
rule keeps working:

```
 label | item | action
-------|------|------------------------
  12   |   1  | remove (6th)
  13   |   3  | skip, relabel as 18
  14   |   5  | remove (7th)
  15   |   7  | skip, relabel as 19
  16   |   9  | remove (8th)
  17   |  11  | skip, relabel as 20
  18   |   3  | remove (9th)
  19   |   7  | skip, relabel as 21
  20   |  11  | remove (10th)
  21   |   7  | skip, relabel as 22
  22   |   7  | remove (11th)
```

Near the end, item 7 is alone in the circle. We count past
item 7 once (label 21 becomes label 22), land on item 7 again,
and remove it holding label $2n = 22$.

### Reading Off the Josephus Permutation

Now collect the labels for each item. The removal index
of each item is half of its last label:

```
 item | labels             | removed
------|--------------------|---------
   1  |  1, 12             |   6th
   2  |  2                 |   1st
   3  |  3, 13, 18         |   9th
   4  |  4                 |   2nd
   5  |  5, 14             |   7th
   6  |  6                 |   3rd
   7  |  7, 15, 19, 21, 22 |  11th
   8  |  8                 |   4th
   9  |  9, 16             |   8th
  10  | 10                 |   5th
  11  | 11, 17, 20         |  10th
```

Writing the circle position on the top row and the
removal index on the bottom row gives the two-row form
of the Josephus permutation:

$$
\bigl(\begin{smallmatrix}
     1 &  2 &  3 &  4 &  5 &  6 &  7 &  8 &  9 & 10 & 11 \\
     6 &  1 &  9 &  2 &  7 &  3 & 11 &  4 &  8 &  5 & 10
\end{smallmatrix}\bigr)
$$

and factoring it into cycles gives:

$$
\left( 1 \, 6 \, 3 \, 9 \, 8 \, 4 \, 2 \right)
\left( 5 \, 7 \, 11 \, 10 \right)
$$

The cycles match the solution from Part 2 and the
solution from Algorithm D in Part 3:

<table>
<tr>
<td>
<b>Circle index:</b><br />
<img alt="josephus circle n = 11 m = 2 indexed by circle location"
src="images/josephus_11_2_circleix.png" width="350px" />
</td>
<td>
<b>Removal index:</b><br />
<img alt="josephus circle n = 11 m = 2 indexed by removal order"
src="images/josephus_11_2_removalix.png" width="350px" />
</td>
</tr>
</table>

Congratulations, you solved the problem again! This time there
was no permutation to factor and nothing to reverse.


<br />
<br />
----------
<br />
<br />


## The Logic Behind Algorithm S

Part 3 stated Facts 1 through 3. Facts 4 through 7 are about
the labels.

<br />

**Fact 4: The labels are visited in increasing order.**

(Explanation: The first pass visits labels 1 through $n$ in order.
Each new label goes to the item we are standing on, and the new
labels count up from $n+1$, so the items left in the circle hold
increasing labels in circle order. Each later pass visits the
remaining labels in increasing order.)

<br />

**Fact 5: Every odd label is skipped, every even label is removed,
and label $2k$ is the $k^{th}$ item removed.**

(Explanation: With a step size of 2, the walk alternates between
skipping an item and removing an item, starting with a skip.
By Fact 4, the $L^{th}$ item we visit holds label $L$, so the odd
labels land on skips and the even labels land on removals.
Label 2 is the first removal, label 4 is the second removal,
and label $2k$ is the $k^{th}$ removal.)

<br />

**Fact 6: The labels run from 1 to $2n$.**

(Explanation: Each of the $n$ items is removed once, which takes
$n$ removals, and each removal comes after one skip, which
takes $n$ skips. The $n$ skips hand out the $n$ new labels
$n+1, n+2, \dots, 2n$, and the last item removed holds label $2n$.)

<br />

**Fact 7: The item holding label $n + k$ held label $2k - 1$ one step earlier.**

(Explanation: The $k^{th}$ skip hands out label $n+k$, and by Fact 5
the $k^{th}$ skip happens at the $k^{th}$ odd label, $2k - 1$.)

<br />

Writing $L = n + k$, any label $L > n$
came from the label

$$
2(L - n) - 1 = 2L - (2n + 1)
$$

held by the same item one step earlier.
For example, with $n = 11$, the item holding label 18 held label
$36 - 23 = 13$ before that, and label $26 - 23 = 3$ before label 13.
Label $3 \leq n$ is the item's original label, so label 18 belongs to item 3,
which agrees with the table above.


## Connecting Algorithm S to Algorithm D

Take another look at the backward step from Fact 7:

$$
L \rightarrow 2L - (2n + 1)
$$

When $n < L \leq 2n$, the doubled value $2L$ falls between
$2n + 2$ and $4n$, so subtracting $2n + 1$ once is the same
as reducing $2L$ modulo $2n + 1$. The backward step is the
doubling permutation from Part 3!

For values $j \leq n$, doubling gives $2j \leq 2n$ with no reduction,
and by Fact 5, label $2j$ is the label held by the $j^{th}$ item removed
at the moment of its removal.

Putting the two cases together, follow a doubling cycle
starting at any value $j \leq n$:

1. The first doubling jumps to label $2j$, the label of the
   $j^{th}$ item removed.

2. Each doubling after the first doubling steps backwards through
   the labels of that same item.

3. The chain stops when it lands on a value $p \leq n$, which is
   the item's original label and its position in the circle.

The stretch of the cycle running from $j$ to $p$ says that
item $p$ is removed $j^{th}$.

The first doubling cycle for $n = 11$ in Part 3 was:

$$
\left( 1 \, 2 \, 4 \, 8 \, 16 \, 9 \, 18 \, 13 \, 3 \, 6 \, 12 \right)
$$

Read the stretch $9 \rightarrow 18 \rightarrow 13 \rightarrow 3$.
Label 18 is the $9^{th}$ removal, label 13 is the label the same
item held before label 18, and $3 \leq 11$ is the item's position
in the circle. Item 3 is removed $9^{th}$, which matches the table
(item 3 holds labels 3, 13, and 18).

The stretch $6 \rightarrow 12 \rightarrow 1$ says item 1 is removed $6^{th}$,
and the short stretch $1 \rightarrow 2$ says item 2 is removed first.

Reading the doubling cycles this way accounts for the two strange
steps in Algorithm D:

- **Erasing the numbers larger than $n$:** the numbers above $n$
  in a doubling cycle are the extra labels that Algorithm S hands
  out along the way. Erasing those labels collapses each stretch
  $j \dots p$ down to the pair $j \, p$.

- **Reversing the cycles:** each stretch of a doubling cycle lists
  the removal index $j$ first and the circle position $p$ second.
  The Josephus permutation maps circle position to removal index,
  $p \rightarrow j$, so the cycles have to be read in the opposite
  direction.

Fact 6 also explains why Algorithm D works with the $2n$ numbers
$1 \dots 2n$ and an odd modulus of $2n + 1$: Algorithm S hands out
exactly $2n$ labels, and the backward step subtracts $2n + 1$.


## Shortcut for Any Removal Index

Fact 7 gives us a way to skip the walk around the circle.
To find the item removed $k^{th}$, start from its last label,
$2k$, and apply the backward step

$$
L \rightarrow 2L - (2n + 1)
$$

until $L \leq n$. The final value of $L$ is the circle position
of the item removed $k^{th}$.

### The Last Item Removed

For the last item removed, $k = n$, so we start at label $2n$.

For $n = 11$, starting at label 22:

$$
22 \rightarrow 21 \rightarrow 19 \rightarrow 15 \rightarrow 7
$$

Item 7 is removed last. The chain is item 7's labels in reverse
order, and Part 3's power of two shortcut also gives
item 7.

For $n = 8$, starting at label 16:

$$
16 \rightarrow 15 \rightarrow 13 \rightarrow 9 \rightarrow 1
$$

Item 1 is removed last, as **Fact 2** from Part 3 says it must be
when the circle size is a power of 2.

Look at the gap between each label in the $n = 11$ chain and the
modulus $2n + 1 = 23$. Labels 22, 21, 19, 15, and 7 sit 1, 2, 4, 8,
and 16 below 23. Each backward step doubles the gap:

$$
(2n + 1) - \left( 2L - (2n + 1) \right) = 2 \left( (2n + 1) - L \right)
$$

Starting from a gap of 1, the chain stops at the first power of 2
that reaches $n + 1$, which is $2^{ \left\lfloor{ \lg{n} }\right\rfloor + 1 }$.
That makes the last item removed

$$
2n + 1 - 2^{ \left\lfloor{ \lg{n} }\right\rfloor + 1 }
= 2 \left( n - 2^{ \left\lfloor{ \lg{n} }\right\rfloor } \right) + 1
= 2r + 1
$$

where $r = n - 2^{ \left\lfloor{ \lg{n} }\right\rfloor }$ is the
number of removal operations from Part 3's shortcut.
After $r$ removals, items $2, 4, \dots, 2r$ are gone and the cursor
sits on item $2r + 1$, so the two shortcuts agree.

### The Sushi Boat Question

Back in [Part 1](https://charlesreid1.github.io/the-josephus-problem-part-1-the-problem.html)
we said the simulation technique falls apart if there are
5 million plates of sushi and we want to know, instantly,
which plate is eaten 2,999,998th. With a step size of 2,
the shortcut answers the question in one step. Start at
label $2k = 5{,}999{,}996$, which is larger than $n$, and
apply the backward step:

$$
2 \times 5{,}999{,}996 - 10{,}000{,}001 = 1{,}999{,}991
$$

Since $1{,}999{,}991 \leq n$, plate 1,999,991 is eaten 2,999,998th.

Each backward step doubles the gap below $2n + 1$, so for any $k$
the chain takes at most $\lceil \lg (n+1) \rceil$ steps, which comes
to 23 steps for 5 million plates.


## Algorithm S Summary

Algorithm S solves the double step case by labeling
skipped items:

1. Label the items $1 \dots n$ by circle position.

2. Walk around the circle. Skip odd labels, handing out new
   labels $n+1, n+2, \dots$ to the skipped items, and remove
   even labels. Label $2k$ is the $k^{th}$ item removed.

3. To find the item removed $k^{th}$ without the walk, start at
   $2k$ and apply $L \rightarrow 2L - (2n + 1)$ until $L \leq n$.

So if you find yourself at a sushi boat restaurant with
5 million plates and a step size of 2, wondering which plate
you will eat 2,999,998th, one line of arithmetic gives you
the answer, plate 1,999,991, before the first boat floats by.


## Next Steps: The General Case

Algorithm S extends to any step size $m$. Fact 4 never used the
step size, so the labels are still visited in increasing order.
With a step size of $m$, label $mk$ is the $k^{th}$ item removed,
every label that is not a multiple of $m$ is a skip that hands out
a new label, and the labels run from 1 to $mn$.

The backward step changes. The $s^{th}$ skip happens at the
$s^{th}$ label that is not a multiple of $m$, so for a label
$L > n$, with $s = L - n$, the same item's previous label is

$$
s + \left\lfloor{ \frac{s - 1}{m - 1} }\right\rfloor
$$

When $m = 2$ this reduces to $2s - 1$, the backward step from Fact 7.
For larger $m$ the backward step is no longer a doubling, so there is
no doubling permutation to factor.

In **[Part 5](https://charlesreid1.github.io/the-josephus-problem-part-5-solving-the-general-case.html)** we will work through the general case and walk
through some examples where we apply the solution procedure.
