# How Many Unit Squares Does the Main Diagonal Pass Through?

## Problem Statement

Consider an n × m rectangle subdivided into unit squares. Draw the main diagonal connecting the bottom-left corner to the top-right corner.

How many unit squares does this diagonal pass through?

---

## The Main Idea

As we follow the diagonal, it is always inside some unit square.

Whenever it crosses the boundary of its current square, it enters a new square.

There are only two ways this can happen:

1. Through a side (horizontal or vertical edge).
2. Through a corner (grid vertex).

This observation is the key to the solution.

---

## The Initial Count

Suppose the diagonal never passes through an interior grid vertex.

Then:

- Every vertical grid line crossing moves us into a new square.
- Every horizontal grid line crossing moves us into a new square.

In an n × m grid:

- There are n − 1 interior vertical grid lines.
- There are m − 1 interior horizontal grid lines.

Since the diagonal starts inside one square, the total number of visited squares would be

n + m − 1.

If the diagonal never passed through a grid vertex, this would be the answer.

---

## Where Does the Overcount Come From?

Sometimes the diagonal passes exactly through a grid vertex.

At that moment it crosses:

- a vertical grid line, and
- a horizontal grid line

simultaneously.

In our count above, we counted these as two separate events, even though they correspond to only one move into a new square.

Therefore:

Every time the diagonal passes through an interior grid vertex, the count n + m − 1 is too large by exactly one.

So we only need to determine how many interior grid vertices lie on the diagonal.

---

## Finding the Grid Vertices on the Diagonal

The diagonal goes from (0,0) to (n,m).

Its equation is

y = (m/n)x.

We want to know which lattice points (points with integer coordinates) lie on this line.

---

## Why Does the GCD Appear?

Let

d = gcd(n,m).

Then

n = d n'
m = d m'

where n' and m' are relatively prime.

The number d measures how many equal subdivisions the width and height have in common.

This common structure determines exactly how many lattice points lie on the diagonal.

---

## A Concrete Example

Take

n = 12, m = 8.

Then

gcd(12,8) = 4.

So

12 = 4 × 3
8 = 4 × 2.

Now look at the points

(0,0),
(3,2),
(6,4),
(9,6),
(12,8).

All of these lie on the diagonal.

Each time we move by (3,2), we reach another lattice point on the same line.

Thus there are

4 + 1 = 5

lattice points on the diagonal, and

4 − 1 = 3

interior lattice points.

---

## Why Does This Always Happen?

Since

n = d n'
m = d m',

the points

(0,0),
(n',m'),
(2n',2m'),
(3n',3m'),
...
(dn',dm') = (n,m)

all lie on the diagonal.

Therefore there are exactly

d + 1

lattice points on the diagonal.

Removing the two endpoints leaves

(d + 1) − 2 = d − 1

interior lattice points.

Hence the number of interior grid vertices on the diagonal is

gcd(n,m) − 1.

---

## Final Calculation

Our initial count was

n + m − 1.

But each interior grid vertex contributes one overcount.

Since there are

gcd(n,m) − 1

such vertices, we subtract them:

(n + m − 1) − (gcd(n,m) − 1)

which simplifies to

n + m − gcd(n,m).

---

## Final Result

The number of unit squares crossed by the main diagonal of an n × m grid is

n + m − gcd(n,m).

---

## Intuitive Summary

- If the diagonal only crosses sides, the answer is n + m − 1.
- Every time the diagonal passes through a grid vertex, one square has been counted twice.
- The number of interior grid vertices on the diagonal is gcd(n,m) − 1.
- Subtracting these overcounts gives the final formula:

n + m − gcd(n,m).

This is why the greatest common divisor naturally appears in the solution: it exactly measures how many interior grid vertices lie on the diagonal.
