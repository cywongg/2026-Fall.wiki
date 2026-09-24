V
Here is the text from the uploaded PDF files.

# Module 4.7 – Solved Problems

## Problem 1: Surjections Partition Their Domain

Let \(A\) be a set with \(|A| \ge 3\), let

\[
f:A \to \{0,1,2\}
\]

be a surjective function, and define

\[
A_i=\{a\in A\mid f(a)=i\}
\]

for \(i=0,1,2\).

Prove:

1. \(A_0,A_1,A_2\) are non-empty.
2. \(A_0,A_1,A_2\) are pairwise disjoint.
3. \(A_0\cup A_1\cup A_2=A\).

### Answer

#### 1. Non-empty

Because \(f\) is surjective, there exists \(a\in A\) such that \(f(a)=0\).

Thus \(a\in A_0\), so \(A_0\neq \emptyset\).

Similarly,

\[
A_1\neq\emptyset,\qquad A_2\neq\emptyset.
\]

#### 2. Pairwise disjoint

Suppose toward contradiction that

\[
a\in A_0\cap A_1.
\]

Then

\[
f(a)=0 \quad\text{and}\quad f(a)=1.
\]

Hence \(0=1\), impossible.

Therefore

\[
A_0\cap A_1=\emptyset.
\]

Similarly,

\[
A_1\cap A_2=\emptyset,\qquad
A_2\cap A_0=\emptyset.
\]

#### 3. Union equals A

Since every \(A_i\subseteq A\),

\[
A_0\cup A_1\cup A_2\subseteq A.
\]

Now let \(a\in A\).

Because \(f(a)\in\{0,1,2\}\),

\[
f(a)=0\ \text{or}\ 1\ \text{or}\ 2.
\]

Thus \(a\in A_0\) or \(A_1\) or \(A_2\).

Hence

\[
a\in A_0\cup A_1\cup A_2.
\]

Therefore

\[
A=A_0\cup A_1\cup A_2.
\]

---

## Problem 2: Half-Inverses I

Let

\[
f:[1..n]\to[1..2n]
\]

be defined by

\[
f(k)=k.
\]

Define a function

\[
g:[1..2n]\to[1..n]
\]

such that

\[
g(f(k))=k.
\]

### Answer

Define

\[
g(\ell)=
\begin{cases}
\ell & \ell\in[1..n]\\
\ell-n & \ell\in[n+1..2n]
\end{cases}
\]

Since \(f(k)\in[1..n]\),

\[
g(f(k))=f(k)=k.
\]

---

## Problem 3: Half-Inverses II

Let

\[
f:A\to B,\qquad g:B\to A
\]

satisfy

\[
g(f(a))=a
\]

for all \(a\in A\).

Prove:

1. \(f\) is injective.
2. \(g\) is surjective.

### Answer

#### f is injective

Assume

\[
f(a_1)=f(a_2).
\]

Then

\[
a_1=g(f(a_1))
=g(f(a_2))
=a_2.
\]

Therefore \(f\) is injective.

#### g is surjective

Let \(a\in A\).

Take

\[
b=f(a)\in B.
\]

Then

\[
g(b)=g(f(a))=a.
\]

Thus every element of \(A\) has a preimage under \(g\).

Therefore \(g\) is surjective.

---

## Problem 4: Application of the Injection Rule

Let \(A,B\) be finite sets.

Prove

\[
|2^{A\cap B}|
\le
|2^A\times2^B|.
\]

### Answer

Define

\[
f:2^{A\cap B}\to 2^A\times2^B
\]

by

\[
f(S)=(S,S).
\]

This is well-defined because

\[
A\cap B\subseteq A
\quad\text{and}\quad
A\cap B\subseteq B.
\]

To show injectivity:

Assume

\[
f(S_1)=f(S_2).
\]

Then

\[
(S_1,S_1)=(S_2,S_2).
\]

Hence

\[
S_1=S_2.
\]

Therefore \(f\) is injective.

By the Injection Rule,

\[
|2^{A\cap B}|
\le
|2^A\times2^B|.
\]

---

## Problem 5: Application of the Surjection Rule

Let \(A,B\) be disjoint finite sets.

Prove

\[
|2^{A\cup B}|
\ge
|2^A\times2^B|.
\]

### Answer

Define

\[
g:2^{A\cup B}\to 2^A\times2^B
\]

by

\[
g(S)=(S\cap A,S\cap B).
\]

To show surjectivity, let

\[
R\subseteq A,\qquad T\subseteq B.
\]

Take

\[
S=R\cup T.
\]

Then

\[
g(S)
=
((R\cup T)\cap A,(R\cup T)\cap B)
=
(R,T).
\]

Thus \(g\) is surjective.

Therefore, by the Surjection Rule,

\[
|2^{A\cup B}|
\ge
|2^A\times2^B|.
\]

---

# Module 5.8 – Solved Problems

## Problem 1: Union Inequality

Prove by induction that

\[
|A_1\cup\cdots\cup A_n|
\le
|A_1|+\cdots+|A_n|.
\]

### Base Case

For \(n=1\),

\[
|A_1|\le |A_1|.
\]

True.

### Inductive Step

Assume

\[
|A_1\cup\cdots\cup A_k|
\le
|A_1|+\cdots+|A_k|.
\]

Let

\[
B=A_1\cup\cdots\cup A_k.
\]

Then

\[
|B\cup A_{k+1}|
=
|B|+|A_{k+1}|-|B\cap A_{k+1}|
\le
|B|+|A_{k+1}|.
\]

Applying the inductive hypothesis,

\[
|A_1\cup\cdots\cup A_k\cup A_{k+1}|
\le
|A_1|+\cdots+|A_k|+|A_{k+1}|.
\]

Hence the statement holds.

---

## Problem 2: Recurrence Relation

Given

\[
T(0)=1,
\]

\[
T(n)=1-[T(n-1)]^2.
\]

Find a formula for \(T(n)\).

### Values

\[
T(0)=1
\]

\[
T(1)=0
\]

\[
T(2)=1
\]

\[
T(3)=0
\]

### Guess

\[
T(n)=
\begin{cases}
1 & n\text{ even}\\
0 & n\text{ odd}
\end{cases}
\]

The proof follows by ordinary induction.

---

## Problem 3: PHP Problem

Let

\[
S\subseteq [1..99]
\]

with

\[
|S|=10.
\]

Prove that there exist distinct \(a,b\in S\) such that

\[
|a-b|\le 10.
\]

### Answer

Partition \([1..99]\) into 9 intervals:

\[
[1..11],[12..22],[23..33],\ldots,[89..99].
\]

The 10 elements of \(S\) are pigeons.

The 9 intervals are pigeonholes.

By the Pigeonhole Principle, some interval contains at least two elements of \(S\).

Since each interval contains 11 consecutive integers, any two numbers in the same interval differ by at most 10.

Therefore there exist distinct \(a,b\in S\) with

\[
|a-b|\le 10.
\]

---

## Problem 4: PIE Problem

Suppose

\[
|A|+|B|+|C|-|A\cup B\cup C|=1
\]

and

\[
|A\cap B\cap C|=1.
\]

Prove that at least one pair among

\[
(A,B),\ (B,C),\ (C,A)
\]

is disjoint.

### Answer

By PIE,

\[
|A|+|B|+|C|-|A\cup B\cup C|
=
|A\cap B|+|B\cap C|+|C\cap A|-|A\cap B\cap C|.
\]

Substitute the given values:

\[
1
=
|A\cap B|+|B\cap C|+|C\cap A|-1.
\]

Hence

\[
|A\cap B|+|B\cap C|+|C\cap A|=2.
\]

Suppose all three intersections are nonempty.

Then each has size at least 1:

\[
|A\cap B|+|B\cap C|+|C\cap A|
\ge 3.
\]

Contradiction.

Therefore at least one pair must be disjoint.

---

## Problem 5: One-Pile Nim

A player may remove between 1 and \(m\) coins.

Prove:

**The first player has a winning strategy iff \(n\) is not divisible by \(m+1\).**

### Statement

Let

\[
P(n):
\]

“A player moving on \(n\) coins has a winning strategy iff \(m+1\nmid n\).”

### Base Case

For \(n=0\):

The player loses.

Also,

\[
m+1\mid0.
\]

Thus \(P(0)\) holds.

### Inductive Step

Assume \(P(i)\) holds for all

\[
0\le i\le k.
\]

Consider \(k+1\).

#### Case 1

\[
m+1\mid(k+1).
\]

Any legal move removes \(r\) coins where

\[
1\le r\le m.
\]

Then

\[
m+1\nmid(k+1-r).
\]

By the induction hypothesis, the opponent has a winning strategy.

Hence the current player loses.

#### Case 2

\[
m+1\nmid(k+1).
\]

Let \(r\) be the remainder when \(k+1\) is divided by \(m+1\).

Then

\[
1\le r\le m.
\]

Remove exactly \(r\) coins.

The opponent receives

\[
k+1-r
\]

coins, which is divisible by \(m+1\).

By the induction hypothesis, this is a losing position for the opponent.

Hence the current player has a winning strategy.

Therefore,

\[
\boxed{\text{First player wins iff }m+1\nmid n.}
\]

∎
**Question C**

Prove that the cardinality of the powerset of \([0..99]\) is larger than or equal to the cardinality of \([0..100]\).

**Note:** Only proofs using the surjection rule will be accepted.

---

### Solution

To solve this problem, we need to show that

\[
|2^{[0..99]}| \ge |[0..100]|.
\]

We will use the surjection rule to establish this.

#### Step 1: Define a surjection

Let

\[
A = 2^{[0..99]}
\]

and

\[
B = [0..100].
\]

Define a function \(f : A \to B\) as follows.

For each \(X \in A\),

\[
f(X)=
\begin{cases}
a, & \text{where } a \text{ is the smallest number in } X,\ \text{if } X \neq \emptyset,\\[4pt]
100, & \text{if } X=\emptyset.
\end{cases}
\]

#### Step 2: Show that \(f\) is a surjection

Let \(y \in B\) be arbitrary. We want to show that there exists some \(X \in A\) such that \(f(X)=y\).

- If \(y \in [0..99]\), choose \(X=\{y\}\).
- If \(y=100\), choose \(X=\emptyset\).

By the definition of \(f\), in either case we have

\[
f(X)=y.
\]

Hence every element of \(B\) has a preimage in \(A\), so \(f\) is surjective.

#### Step 3: Apply the surjection rule

By the surjection rule, if there is a surjection from a set \(A\) to a set \(B\), then

\[
|A| \ge |B|.
\]

Since we constructed a surjective function

\[
f : A \to B,
\]

where

\[
A = 2^{[0..99]}
\quad\text{and}\quad
B = [0..100],
\]

it follows that

\[
|2^{[0..99]}| \ge |[0..100]|.
\]

Thus, the cardinality of the powerset of \([0..99]\) is greater than or equal to the cardinality of \([0..100]\). ∎