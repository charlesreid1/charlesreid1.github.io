Title: Generating Functions Part 1: Solving the Quicksort Recurrence
Date: 2022-10-23 12:00
Category: Mathematics
Tags: mathematics, generating functions, algorithms, quicksort, recurrence, sedgewick

This post is part 1 of a series on generating functions, based on notes
we have been working through from Sedgewick and Flajolet's *An Introduction
to the Analysis of Algorithms* and Keller and Trotter's *Applied Combinatorics*. The full set of notes
lives on our wiki:
[Generating Functions](https://charlesreid1.com/wiki/Generating_Functions).

A generating function packs a whole sequence into one function. A
recurrence for the sequence becomes an equation for the function, and once
we solve that equation, expanding the solution as a power series gives a
closed form for each term. This post uses the method to solve the
recurrence for the average cost of quicksort.

## The Recurrence

The average number of comparisons quicksort makes on an array of size $n$,
with all orderings of the input equally likely, satisfies $C_0 = 0$ and, for
$n \geq 1$, the recurrence

$$
C_n = n + 1 + \dfrac{2}{n} \sum_{1 \leq k \leq n} C_{k-1}
$$

The $n+1$ term is the cost of the partition step. If the pivot lands in
position $k$, the two subarrays cost $C_{k-1} + C_{n-k}$; averaging over
the $n$ positions and noting that the two subarray sums run over the same
values gives the factor $\tfrac{2}{n}$.

The right side depends on every earlier term $C_0, \dots, C_{n-1}$, so we
cannot iterate one step back.

## Setting Up the Generating Function

The plan is to introduce a generating function

$$
C(z) = \sum_{n \geq 0} C_n z^n
$$

and then translate each piece of the recurrence into an operation on $C(z)$.

Multiplying the recurrence by $n$ to clear the $\tfrac{2}{n}$, and then by
$z^n$, and summing over $n$, we end up with

$$
\sum_{n \geq 1} n C_n z^n = \sum_{n \geq 1} n(n+1) z^n + 2 \sum_{n \geq 1} \sum_{1 \leq k \leq n} C_{k-1} z^n
$$

Each of these three terms turns into something in $C(z)$:

* The left side is $z C'(z)$, since taking a derivative and multiplying by $z$
  pulls out an $n$ from each term of the series
* The first term on the right is $z$ times the second derivative of
  $\tfrac{1}{1-z}$, which is $\tfrac{2z}{(1-z)^3}$
* The double sum is a partial sum of the shifted sequence $C_{k-1}$:
  shifting multiplies by $z$, and taking partial sums multiplies by
  $\tfrac{1}{1-z}$, so the term is $\tfrac{2 z C(z)}{1-z}$

Every term now carries a factor of $z$. Dividing it out, we get

$$
C'(z) = \dfrac{2}{(1-z)^3} + \dfrac{2 C(z)}{1 - z}
$$

The recurrence has become a first-order linear differential equation.

## Solving the ODE

To solve

$$
C'(z) - \dfrac{2 C(z)}{1 - z} = \dfrac{2}{(1-z)^3}
$$

we look for an integrating factor $\rho(z)$ such that
$\rho'(z) = -\dfrac{2 \rho(z)}{1-z}$. That works out to $\rho(z) = (1-z)^2$.

Multiplying through:

$$
\left( (1-z)^2 C(z) \right)' = \dfrac{2}{1-z}
$$

Integrating both sides from $0$ to $z$, and using $C(0) = C_0 = 0$:

$$
(1-z)^2 C(z) = 2 \ln \left( \dfrac{1}{1-z} \right)
$$

And so

$$
C(z) = \dfrac{2}{(1-z)^2} \ln \left( \dfrac{1}{1-z} \right)
$$

That is the generating function for the average number of comparisons in
quicksort.

## Reading Off the Coefficient

Now we extract $C_n = [z^n] C(z)$. The expression $\tfrac{1}{(1-z)^2}$ has
the well-known expansion $\sum (n+1) z^n$, and $\ln \left( \tfrac{1}{1-z} \right)$
has the expansion $\sum_{k \geq 1} \tfrac{z^k}{k}$. Multiplying that by
$\tfrac{1}{1-z}$ takes partial sums, so
$\tfrac{1}{1-z} \ln \left( \tfrac{1}{1-z} \right)$ is the generating
function of the harmonic numbers
$H_k = 1 + \tfrac{1}{2} + \dots + \tfrac{1}{k}$.

Working through the convolution, we land at

$$
C_n = 2(n+1)(H_{n+1} - 1)
$$

That is the closed form. Since $H_n \approx \ln n + \gamma$ for large $n$,
this gives $C_n \sim 2 n \ln n$, the familiar
$O(n \log n)$ average case for quicksort with its constant.

## Summary of the Method

We started with a recurrence in which $C_n$ depends on the entire prefix
$C_0, C_1, \dots, C_{n-1}$ and ended with a closed form. The steps are:

1. Turn the recurrence into a functional equation in $C(z)$ by multiplying
   by $z^n$ and summing.
2. Solve the functional equation. Sometimes it is algebraic, sometimes it
   is a differential equation (as here).
3. Extract the $n$-th coefficient of the solution.

In upcoming posts in this series, we will look at simpler examples that
show how the coefficient extraction step works, including a puzzle
about distributing colored marbles into cans with weird constraints.

## References

* Our full notes:
  [Generating Functions](https://charlesreid1.com/wiki/Generating_Functions)
  on the wiki (Sedgewick/Flajolet and Trotter, side by side)
* Knuth-flavored coverage:
  [AOCP/Generating Functions](https://charlesreid1.com/wiki/AOCP/Generating_Functions)
