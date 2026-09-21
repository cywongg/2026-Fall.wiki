
Problem Set
1. [10 pts] Use ordinary induction to prove that for every positive integer n, n2 + n is even. Only proofs by induction are accepted.
2. [10 pts] Use ordinary induction to prove that for every positive integer n, n3 − n is a multiple of 6. Only proofs by induction are accepted.
3. [10 pts] Missing her friends, Belinda creates an application called Virtu- Hug that allows its users to virtually hug. Wanting to support her en- deavor, the other CIT 5920 TAs register for the application and are the application’s only users. There are n ≥ 2 registered users. Any user can virtually hug any number of other users (including zero), but two users can only hug each other once. Similar to a real hug, a virtual hug is a mutual event between exactly two users.
Prove or disprove the claim that there must always be at least two users who hugged the same number of people.
4. [10 pts] How many permutations of integers in the set [1..9] do not have seven consecutive integers in a row? Clarification: In this question, con- sider as consecutive the integers that follow one another in an increasing order only.
Here are some examples of permutations that have seven consecutive in- tegers and are thus not allowed:
Example 1: 1,2,3,4,5,6,7,8,9
Example 2: 2,3,4,5,6,7,8,1,9
Example 3: 8,9,1,2,3,4,5,6,7
5. [10 pts] Use the telescopic method to solve the recurrence relation f(0) = 4 and f(n) = f(n − 1) + 2n − 1 for all n ∈ Z+.
 
Homework 5 MCIT 5920 4 SOLVED PROBLEMS
A. Recall that a derangement is a permutation where no element ends up in its original position. In this problem we consider a different, related concept: deranged anagrams. We say that an anagram is deranged if no letter ends up in its original position and no letter ends up in the orig- inal position of an identical letter. For example, ffeeco is a deranged anagram of coffee, but eefcof is not.
There are (2+1+1+1)! = 60 anagrams of the word happy. How many of 2!1!1!1!
them are deranged? (Provide an explanation for how you derived the total number of deranged anagrams. You do not need to make a list of each deranged anagram.)
Solution:
Since neither of the two p’s can be in its original position, there are only
three possibilities for which two letters are p in a deranged anagram:
out of the five positions we cannot place the p’s in the third and fourth
position. We can place them in two out of the remaining 3 positions,
resulting in (︁3)︁ = 3 configurations. Thus we have the following 3 cases: 2
(i) The first and second letter1 are p (ii) The first and fifth letter are p
(iii) The second and fifth letter are p
In the case (i), we place the remaining three letters as follows:
(a) Place y in the third or fourth position (2 ways)
(b) Place a in any of the remaining two positions (2 ways)
(c) Place h in the remaining position (1 way)
1Notice that casing on the letter that has the most restrictions for its placement results in fewer subcases and an overall quicker solution.
  
Homework 5 MCIT 5920 5
Since the steps are independent, by MR we get 2 · 2 · 1 = 4 anagrams in this case.
In case (ii), we place the remaining three letters as follows: (a) Place a in the third or fourth position (2 ways)
(b) Place y in any of the remaining two positions (2 ways) (c) Place h in the remaining position (1 way)
Since the steps are independent, by MR we get 2 · 2 · 1 = 4 anagrams in this case.
In case (iii), we place the remaining three letters as follows: (a) Place h in the third or fourth position (2 ways)
(b) Place y in any of the remaining two positions (2 ways) (c) Place a in the remaining position (1 way)
Since the steps are independent, by MR we get 2 · 2 · 1 = 4 anagrams in this case.
The cases are disjoint, so we can use the addition rule to conclude that there are 4 + 4 + 4 = 12 deranged anagrams.
B. Using induction, please prove the following: (a) For all n ∈ Z+,
(b) For all n ∈ Z+,
∑︂n (−1)nn(n + 1)
(−1)ii2 = 2 i=1
 ∑︂n 1 = n i=1 i(i+1) n+1
  
Homework 5 MCIT 5920 6
Solution:
(a) We will prove the claim
∑︂n (−1)nn(n + 1)
(−1)ii2 = 2 i=1
 for all integers n ≥ 1 by induction on n.
(Base Case) n = 1. The claim holds because L.H.S. = (−1)1 × 1 = −1 = (−1)1×1×(1+1) = R.H.S.
2
(Induction Step) Let k be an arbitrary positive integer. Assume (IH) that the claim holds when n = k. That is, assume that
 ∑︂k (−1)kk(k + 1)
(−1)ii2 = 2 i=1
 We want to prove that the claim holds when n = k + 1. In other words, we want to prove that
k+1
∑︂(−1)ii2 = (−1)k+1(k + 1)(k + 2)
i=1 2
 
Homework 5 MCIT 5920 7 We do this as follows.
k+1
L.H.S. = ∑︂(−1)ii2
i=1 k
= ∑︂(−1)ii2 + (−1)k+1(k + 1)2 i=1
= (−1)kk(k + 1) + (−1)k+1(k + 1)2 2
(by Induction Hypothesis)
= (−1)k(k + 1)k + (−1)k(k + 1)2(−1)(k + 1) 22
= (−1)k(k + 1)(k + 2(−1)(k + 1)) 2
= (−1)k(k+1)(k−2(k+1)) 2
= (−1)k(k + 1)(−k − 2) 2
= (−1)k+1(k + 1)(k + 2) 2
This proves that the claim holds when n = k+1 and hence completes the induction proof.
       (b) We will prove the claim
∑︂n 1 = n (1)
  i=1 i(i+1) n+1 for all integers n ≥ 1 by induction on n.
(BaseCase)n=1. Theclaimholds: L.H.S.= 1 = 1 = 1 = 1(1+1) 2 1+1
R.H.S.
(Induction Step) Let k be an arbitrary positive integer. Assume
 
Homework 5 MCIT 5920 8 (IH) that the claim holds when n = k. In other words, assume that
∑︂k 1 = k i=1 i(i+1) k+1
We want to prove the claim for n = k + 1. In other words, we want to prove that
k+1 1 k+1 ∑︂i=1 i(i + 1) = k + 2
k+1 1 L.H.S. = ∑︂i=1 i(i + 1)
=∑︂k 1 + 1
i=1 i(i+1) (k+1)(k+2)
       = k + k + 1
1 (by Induction Hypothesis) (k + 1)(k + 2)
  = k(k+2)+1 (k + 1)(k + 2)
= (k + 1)2
(k + 1)(k + 2)
=k+1 k+2
This proves that the claim holds when n = k+1 and hence completes the induction proof.
C. Let A = {24,28,32,...,228,232,236}. That is, set A consists of the multiples of 4 from 24 to 236 inclusive. Let S be any subset S ⊂ A of cardinality |S| = 28. Prove that there exist a, b ∈ S such that a ̸= b and a+b = 260.
Solution:
Using PHP:
    
Homework 5 MCIT 5920 9 We apply PHP as follows.
The pigeons are the 28 numbers in S.
The pigeonholes are the following 27 pairs (a, b) ∈ S such that a ̸= b
and a + b = 260:
(24,236), (28,232), ..., (128,132)
Since 28 > 27, the Pigeonhole Principle (PHP) tells us that at least two of the 28 numbers in S (pigeons) must belong to the same pair (pigeonhole). Thus there exist a, b ∈ S such that a ̸= b and a + b = 260.
Alternative Solution Using GPHP:
First, pair up all the numbers such that each pair adds up to 260. That is: (24+236), (28+232), ... , (128+132). Notice that there are 27 such pairs. Let these pairs be the holes and the 28 numbers you are given be the pigeons. According to the General Pigeon Hole Principle (GPHP), it must be the case that ⌈28/27⌉ = 2 numbers you are given come from the same pair.
Thus, you can conclude that no matter which 28 numbers you are given, you can always find 2 (the 2 that belong to the same pair as argued above) that add up to 260.
D. Use the telescopic method to solve the recurrence relation f(0) = 4 and, foralln∈Z+ f(n)=f(n−1)−n.
Solution: Telescopic Method:
 
Homework 5
MCIT 5920 10
f(n) = f(n − 1) − n
f(n − 1) = f(n − 2) − (n − 1)
.
f(2) = f(1) − (2) f(1) = f(0) − (1) f(0) = 4.
Looking at the terms that appear on only one side of these equations, we can see that
f (n) = −n − (n − 1) − (n − 2) − · · · − (2) − (1) + 4 = −(n + (n − 1) + (n − 2) + · · · + 2 + 1) + 4
= − n(n + 1) + 4 (using sum of first n positive integers formula) 2
Therefore our closed formula for f is .
E. There are some real numbers x such that x + x1 is an integer. For
  example,2+√3+ 1 =4,1+1 =2,and2√6−5+ 1 =−10. 2+ 3 1 2 6−5
Provethatforallx∈R,ifx+1 isaninteger,thenxn+ 1 alsoisan x xn
integer for all n ∈ N.
Hint: Use strong induction.
x0
tion.
(IS)Letk≥1,arbitrary. AssumethatP(k)andP(k−1)hold;thisis our IH.
√√
  Solution: We prove this by strong induction. Assume that x + x1 is an integer, and let P(n) be “xn + 1 is an integer.”
xn
(BC) P(0) = x0 + 1 = 2 is an integer, and P(1) holds by our assump-
f(n) = −n(n + 1) + 4 2

Homework 5 MCIT 5920 Now,
(︃k 1)︃(︃ 1)︃ k+1 k−1 1 1
x + xk x + x = x + x + xk−1 + xk+1 .
Rearranging, we have
k+1 1 (︃k 1)︃(︃ 1)︃(︃k−1 1)︃
11
  x +xk+1 = x +xk x+x − x +xk−1 xk xk−1
.
Our IH tells us that xk + 1 and xk−1 + 1 are integers, and our BC
   tells us that x+ x1 is an integer. The product of two integers is an integer and the difference of two integers is an integer. Hence, the entire RHS of the equation is an integer, and therefore the LHS is as well. We have shown that P(k − 1) and P(k) together imply P(k + 1).
By strong induction, we conclude that P(n) holds for all n ∈ N, i.e.,
thatxn+ 1 isanintegerforalln∈N. □ xn