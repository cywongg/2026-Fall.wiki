After comparing your solutions with both [hw03_fall2026.pdf](https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/hw03_fall2026.pdf?EntityRepresentationId=047e34b7-aa2e-4ae4-ba4f-41c3c1b5b69e) and [5920_Mod3_Solved_Problems (1).pdf](https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod3_Solved_Problems%20%281%29.pdf?EntityRepresentationId=983a8207-fc6b-405b-b234-0d75f3562b06), I think your mathematics is mostly correct, but your presentation style is not yet fully aligned with the official solutions.

The biggest difference is:

Your solutions often show your thought process.

The official solutions show only the final logical argument.

Problem 1
What the official solutions would like

Remove:

by rule of thumb


Remove:

It is because ...


Remove:

To distribute 357 items ...


Those are explanatory notes rather than a solution.

Recommended version
Since each \(x_i\) is a positive odd integer, we may write

\[
x_i = 2y_i+1
\]

for some integer \(y_i \ge 0\).

Substituting into the equation gives

\[
(2y_1+1)+(2y_2+1)+\cdots+(2y_7+1)=721.
\]

Hence

\[
y_1+y_2+\cdots+y_7=357.
\]

Thus the problem is equivalent to counting the number of nonnegative integer solutions to

\[
y_1+y_2+\cdots+y_7=357.
\]

By the Stars and Bars formula, the number of such solutions is

\[
\binom{357+7-1}{7-1}
=
\binom{363}{6}.
\]


This matches the counting style used throughout the solved problems.

Problem 2

This is where the style matters most.

Remove
For a candidate satisfying...


and

x≥a, x≥0 ...


after the proof.

That's scratch work.

The official solutions never leave scratch work in the final proof.

Recommended version
The negation of the statement is

\[
\forall a\in\mathbb Z
\forall c\in\mathbb Z
\exists x\in\mathbb Z
(x\ge a \land x^2\ge cx).
\]

Let \(a\) and \(c\) be arbitrary integers.

Let

\[
x=\max(a,c,0).
\]

Then \(x\ge a\).

Also \(x\ge c\), hence

\[
x-c\ge0.
\]

Since \(x\ge0\),

\[
x(x-c)\ge0.
\]

Therefore

\[
x^2-cx\ge0,
\]

which implies

\[
x^2\ge cx.
\]

Hence

\[
x\ge a
\quad\text{and}\quad
x^2\ge cx.
\]

Since \(a\) and \(c\) were arbitrary, the negation is true.

Therefore, the original statement is false.


Notice:

Let a,ca,c be arbitrary.
Choose witness xx.
Verify witness.
Conclude.

This is exactly the structure used in the integer proof examples.

Problem 3

Very close already.

Change
inverse and negate


to

negate the hypothesis and conclusion and reverse the implication


because "inverse" is a different logical concept.

Recommended opening
The contrapositive is:

If at least one of \(x\) and \(y\) is odd, then

\[
x+y\neq xy.
\]

We prove this by contradiction.

Recommended integer argument
Assume that at least one of \(x\) and \(y\) is odd, and suppose toward a contradiction that

\[
x+y=xy.
\]

Then

\[
xy-x-y+1=1
\]

and hence

\[
(x-1)(y-1)=1.
\]

Since \(x-1\) and \(y-1\) are integers whose product is \(1\), we must have either

\[
x-1=y-1=1
\]

or

\[
x-1=y-1=-1.
\]

Thus

\[
(x,y)=(2,2)
\]

or

\[
(x,y)=(0,0).
\]

In either case, both \(x\) and \(y\) are even, contradicting the assumption that at least one of them is odd.

Therefore

\[
x+y\neq xy.
\]

Thus the contrapositive is true, and therefore the original implication is true.


This sounds much closer to the official proof style.

Problem 4

Honestly, I would barely change anything.

The format already matches the solved truth-table examples.

Only improve the conclusion.

Part (a)
Since the truth values of

\[
p\Rightarrow(q\Rightarrow r)
\]

and

\[
((\neg p\Rightarrow \neg q)\Rightarrow \neg r)
\]

are not the same in all cases, the equivalence does not hold.

Part (b)
Since the truth values of

\[
\neg((p\Rightarrow q)\land \neg r)
\]

and

\[
(\neg(p\Rightarrow q)\lor r)
\]

are the same in all cases, the equivalence holds.


Exactly the wording used in the provided truth-table solutions.

Problem 5

This is the biggest style mismatch.

The official counting solutions almost always use Step 1, Step 2, Step 3 formatting.

Recommended version
Step 1.
Choose 4 of the 36 TAs for Team 1.

\[
\binom{36}{4}
\]

ways.

Step 2.
Choose 4 of the remaining 32 TAs for Team 2.

\[
\binom{32}{4}
\]

ways.

Continuing in this manner, we obtain

\[
\binom{36}{4}
\binom{32}{4}
\binom{28}{4}
\binom{24}{4}
\binom{20}{4}
\binom{16}{4}
\binom{12}{4}
\binom{8}{4}
\binom{4}{4}.
\]

By the Multiplication Rule, the number of assignments is

\[
\binom{36}{4}
\binom{32}{4}
\binom{28}{4}
\binom{24}{4}
\binom{20}{4}
\binom{16}{4}
\binom{12}{4}
\binom{8}{4}
\binom{4}{4}.
\]


This is almost exactly how the counting examples are written.

Biggest Lessons From The Solutions

Based on the professor's notes, I would adopt these rules:

Counting Questions

Always:

Step 1
...

Step 2
...

Step 3
...

By MR ...

Universal Quantifiers

Always:

Let a and c be arbitrary integers.

Existential Quantifiers

Always:

Let x = ...


or

Choose x = ...

Contradiction Proofs

Always:

Assume toward a contradiction that ...

Final Sentence

Always end with something like:

Therefore, the original statement is false.


or

Thus the contrapositive is true.


or

Therefore, the equivalence does not hold.


If I were grading according to the style of the official solutions, your math is already around 9.5-10/10, but adopting these presentation habits would make your work look much more like a TA-written solution.