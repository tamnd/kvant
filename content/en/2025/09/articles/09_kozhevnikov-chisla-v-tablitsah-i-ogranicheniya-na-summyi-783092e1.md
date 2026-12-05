---
id: 2025-9-kozhevnikov-chisla-v-tablitsah-i-ogranicheniya-na-summyi-783092e1
issue: kvant_2025_9
year: 2025
number: "9"
title: Numbers in Tables and Bounds on Sums
authors:
  - Кожевников П. А.
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 36
page_last: 41
page_labels: 34, 35, 36, 38, 39
lang: en
source: kvant_digital
extraction: vision
content_sha256: 58a7a2d2ad82f9586fa9c5cab5bedab210c87f547654afd5a941c14507dc45dc
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/09/articles/09_kozhevnikov-chisla-v-tablitsah-i-ogranicheniya-na-summyi-783092e1.md
source_content_sha256: ed3a8c266241ca34e8c204658c1b0845936411a4f31d87c25afed2df46a3ba47
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 34⟧

---
running_head:
folio:
---

in tables
and bounds
on sums

P. KOZHEVNIKOV

The aim of this article is to describe an interesting technique devised by Artur Abzalov, an 11th-grader from Kazan, at the All-Russian Olympiad while solving the hard Problem 4 for grade 11 (this problem was included in the "Kvant Problem Book" as M2849). In fact the technique solves far more general problems of similar form. Artur's solution at the Olympiad was awarded a special prize.

***

Let us begin with the following easy "one-dimensional" problem.

Problem 1a. The cells of a $1 \times 10$ rectangle are to be filled with non-negative numbers not exceeding 5; the sum of the numbers in any $1 \times 3$ rectangle must not exceed 7. Find the maximum possible value of the sum $S$ of all the numbers.

The reader may solve the problem independently or turn to the following exercise.

Exercise 1. Under the conditions of Problem 1a, obtain an upper bound on $S$ by cutting the $1 \times 10$ rectangle into rectangles in a suitable way.

And how do you like the following "solution" of Problem 1a?

"Solution." To make $S$ as large as possible, we must make all the sums in the $1 \times 3$ rectangles as large as possible, that is, equal to 7. Then our arrangement must be 3-periodic, that is, cells at distance 3 from each other (3 steps to the neighbouring cell) must hold equal numbers. It remains to con-

⟦folio 35⟧

---
running_head:
folio:
---

sider the 3-periodic arrangements, that is, arrangements of the form $x, y, z, x, y, z, x, y, z, x,$ where $x + y + z \leq 7$. But these arrangements are now easy to handle:
$$S = 4x + 3y + 3z \leq
\leq x + 3(x + y + z) \leq 5 + 3 \cdot 7 = 26.$$
An example with $S = 26$ is obtained, for instance, for $x = 5, y = 2, z = 0$.

The second part of the "solution" is correct: if all the sums in the $1 \times 3$ rectangles are equal to one another, then the arrangement is 3-periodic. Indeed, suppose some pair of cells at distance 3 from each other holds the numbers $a$ and $d$, and the two cells between them hold $b$ and $c$, so that there is a fragment $a, b, c, d$; then the equality of sums $a + b + c = b + c + d$ gives $a = d$. And after that the 3-periodic arrangements really are easy to deal with.

But something is definitely wrong with the initial argument (the reduction to a 3-periodic arrangement)... To begin with, here is an observation that should already put one on guard: there are many 3-periodic arrangements in which the sums in all $1 \times 3$ rectangles equal 7 but $S < 26$, and such arrangements can even be beaten by a non-periodic arrangement in which the sum of any three consecutive numbers is less than 7. And above all, the phrase "we MUST make all the sums in the $1 \times 3$ rectangles as large as possible" contains a gross error: 3-periodicity is not a necessary condition for the maximum value $S = 26$ to be attained. In the next exercise we suggest that the reader find corresponding examples.

Exercise 2. Under the conditions of Problem 1a, give an example of
a) a 3-periodic arrangement in which the sum of any three consecutive numbers equals 7, while the total sum is $S = 21$;

6) a non-periodic arrangement in which $S = 23$ and the sums in all $1 \times 3$ rectangles do not exceed 6;
b) a non-periodic arrangement in which $S = 26$.

So the "solution" given contains mathematical errors, and these seem harder to repair than to solve Problem 1a from scratch. Incidentally, when asked for a solution of Problem 1a, artificial intelligence nowadays, if it is not powerful and well trained enough, produces faulty arguments somewhat similar to those in the "solution".

Nevertheless, the fact that under the conditions of Problem 1a, among the arrangements with maximal sum $S$ there is always a 3-periodic one, is true. We shall now prove this fact in a more general setting (see Problem 1 below), but the main thing is that we shall not merely prove it: we shall learn to obtain from an arbitrary arrangement, by a definite procedure, a periodic arrangement without violating the conditions of the problem and without decreasing the total sum $S$. This is the step proposed by A. Abzalov. Of course, Problem 1 is easy to solve without it (similarly to Exercise 1), but soon, when solving the harder Problems 2 and 3, we shall be able to appreciate properly how useful this step is.

Problem 1. Let $a \leq A$ be given natural numbers, and let $m$ and $s$ be given positive numbers. In the cells of a $1 \times A$ rectangle non-negative numbers not exceeding $m$ are to be placed. An arrangement is called admissible if the sum of the numbers in any $1 \times a$ rectangle does not exceed $s$. Find the maximum value of the sum $S$ of all the numbers in an admissible arrangement.

Lemma 1. In a given admissible arrangement, select a consecutive numbers with the largest sum. Now replace the original arrangement as follows: leave these

$$A = 26, a = 5, m = 5, s = 11$$

Fig. 1

⟦folio 36⟧

---
running_head:
folio:
---

a consecutive numbers in place,
rewrite the remaining numbers and continue
the arrangement to the left and right with period
of length a (an example is in Figure 1). Then:
1) the new arrangement obtained is admissible;
2) its total sum is not
less than in the original arrangement.

Proof of Lemma 1. Let the numbers in the
original arrangement form the sequence
x1, x2, ..., xA. Let the selected a numbers be xk+1, xk+2, ..., xk+a and let their sum be x. Since the original arrangement is admissible, x ≤ s.

1) In the new a-periodic arrangement the sum of the numbers in any 1×a rectangle will equal x, so the new arrangement is admissible.

2) Now we estimate the total sum in the new arrangement. We do this separately for the 1×k rectangle to the left of xk+1, ..., xk+a (for the rectangle to the right the proof is similar). In the original arrangement the first k+a places held the numbers x1, x2, ..., xk+a. Denote by y1, y2, ..., yk+a the numbers standing in these places in the new a-periodic arrangement (Fig. 2).

Divide k by a with remainder: k = ta + r (0 ≤ r < a). By the maximality of the sum x we have

$$x_1 + \dots + x_a \leq x = y_1 + \dots + y_a$$
$$x_{a+1} + \dots + x_{2a} \leq x = y_{a+1} + \dots + y_{2a}$$
...,
$$x_{(t-1)a+1} + \dots + x_{ta} \leq x = y_{(t-1)a+1} + \dots + y_{ta}$$
$$x_{ta+1} + \dots + x_{ta+a} \leq x = y_{ta+1} + \dots + y_{ta+a}$$.

In the last equality remove the equal
terms xk+1 = yk+1, ..., xta+a = yta+a and then add all the equalities. We obtain what is required:

$$x_1 + \dots + x_k \leq y_1 + \dots + y_k$$.

Lemma 1 is proved.

The most important part is done. Now we know that to solve Problem 1 it suffices to consider the a-periodic arrangements. In the following exercises we suggest that the reader check that this is quite easy, and carry Problem 1 through to an answer for specific values of the parameters.

Exercise 3. In Problem 1 find the maximum value of S for A = 101, a = 7, m = 3, s = 10.

Before moving on to the "two-dimensional" discussion, we offer two more exercises, which will not be needed later.

Exercises

4. Show that the proof of Lemma 1 works if the sum xk+1 + ... + xk+a is taken to be the largest not among all sums of a consecutive numbers, but only among the sums of the form xk+1 + ... + xk+a with k ≡ 0 (mod a) or k ≡ A (mod a).

5. How will the answer to Problem 1 change if the parameters m and s are multiplied simultaneously by λ > 0?

***

Let us formulate the two-dimensional version of the problem, for tables A×B (A rows, B columns; here and from now on, when sizes are given, the order will matter: for instance, the rectangles 2×3 and 3×2 are considered different).

Problem 2. Let a ≤ A, b ≤ B be given natural numbers, and let m and s be given positive numbers. Numbers from the segment [0; m] are placed in the cells of an A×B table. An arrangement is called admissible if the sum of the numbers in any rectangle of a×b cells does not exceed s. Find the largest possible value of the sum S of all the numbers in an admissible arrangement.

Problem 2 presents no difficulty if A∶a and B∶b, but in the general case the weights

$$A = 26, a = 5, m = 5, s = 11$$

$$3 \quad 5 \quad 0 \quad 0 \quad 2 \quad 3 \quad 3 \quad 1 \quad 1 \quad 1 \quad 3 \quad 3 \quad 1 \quad 2 \quad 0 \quad 5 \quad 2 \quad 0 \quad 3 \quad 0 \quad 4 \quad 4 \quad 0 \quad 1 \quad 1 \quad 4$$
$$x_1 \quad x_2 \quad \dots \quad x_a \quad x_{a+1} \quad x_{a+2} \quad \dots \quad x_{2a} \quad \dots \quad x_{ta+1} \quad \dots \quad x_{k+1} \quad \dots \quad x_{ta+a} \quad \dots \quad x_k+a$$

Fig. 2

⟦folio 38⟧

---
running_head:
folio:
---

tion coincides exactly with the transformation of a sequence that we considered in the "one-dimensional" Lemma 1! So we already know (from the proof of Lemma 1) that under this transformation the total sum $x_1 + x_2 + \ldots + x_B = S$ does not decrease. Lemma 2 is proved.

Thus, with the help of Lemma 2 we have passed to a new admissible arrangement that is $b$-periodic horizontally. To the arrangement obtained we apply the analogous "vertical" step from Lemma 2 and obtain an arrangement that is $a$-periodic vertically. But, as is easily seen, in performing the second step the $b$-periodicity horizontally is preserved. So the main part of the solution of Problem 2, the reduction to an $(a,b)$-periodic arrangement, has been accomplished.

It remains to find the maximum value of the total sum $S$ for $(a,b)$-periodic admissible arrangements only. Let us check on an example with specific values of the parameters (as in Figure 4) that this is quite easy.

Example. Let $A = 9, B = 11, a = 2, b = 3, m = 3, s = 10$.

Let the numbers $x_{11}, x_{12}, x_{13}, x_{21}, x_{22}, x_{23}$ stand at the intersection of the first two rows and the first three columns; then the numbers in all cells are determined by $(2,3)$-periodicity. We see that $x_{11}$ and $x_{12}$ occur in the table $5 \cdot 4 = 20$ times each, $x_{13}$ occurs $5 \cdot 3 = 15$ times, $x_{21}$ and $x_{22}$ occur $4 \cdot 4 = 16$ times each, and $x_{23}$ occurs $4 \cdot 3 = 12$ times. Then

$$S = 20x_{11} + 20x_{12} + 16x_{21} +$$

$$+ 16x_{22} + 15x_{13} + 12x_{23}.$$

(*)

$$A = 9, B = 11, a = 2, b = 3, m = 3, s = 10$$

This expression is to be maximized subject to the constraints $0 \leq x_{ij} \leq 3$ and $x_{11} + x_{12} + x_{13} + x_{21} + x_{22} + x_{23} \leq s = 10$. The way to do it is already clear: the sum $s = 10$ is to be "distributed" by giving the largest possible value to the variables in order of decreasing coefficients in the sum (*). Concretely, in our case the maximum $S$ is attained at $x_{11} = x_{12} = 3, x_{13} = x_{23} = 0$ and $x_{21} + x_{22} = 4$ (it does not matter how this 4 is distributed between $x_{21}$ and $x_{22}$, since their coefficients in the sum (*) are equal; for example $x_{21} = x_{22} = 2$ or $x_{21} = 3, x_{22} = 1$ will do). So the maximum value of $S$ equals 184.

Exercise 8. In Problem 2, instead of the transformation of the table from Lemma 2 one can try the following:

choose the $a \times b$ rectangle with the largest sum and continue the arrangement of numbers $(a,b)$-periodically, starting from this rectangle. Give an example showing that under such a transformation the total sum $S$ may decrease (that is, such a transformation does not work for the solution).

***

Let us formulate the three-dimensional problem, analogous to the preceding ones.

Problem 3. Let $a \leq A, b \leq B, c \leq C$ be given natural numbers, and let $a$ and $s$ be given positive numbers. In the unit cubes of an $A \times B \times C$ parallelepiped numbers from the segment $[0; m]$ are placed. An arrangement is called admissible if the sum of the numbers in any cellular $a \times b \times c$ parallelepiped does not exceed $s$. Find the largest possible value of the sum $S$ of all the numbers in an admissible arrangement.

The optimizing steps analogous to those above help to reduce an arbitrary arrangement to an $(a,b,c)$-periodic one. Now, to make the arrangement periodic along one of the directions (say, the vertical direction, parallel to the edge $C$), consider the sequence of sums $x_1, x_2, \ldots, x_C$ in the layers $A \times B \times 1$. In this sequence select $c$ consecutive numbers with the largest sum. Now replace the original arrangement of numbers as follows: leave unchanged all the numbers in the selected

⟦folio 39⟧

---
running_head:
folio:
---

layers and then continue this arrangement $c$-periodically in the vertical direction. Having arrived at an arrangement periodic in one direction, we repeat the steps for the other directions. Thus we arrive at an $(a,b,c)$-periodic admissible arrangement whose total sum is not less than the sum in the original arrangement. The reader can carry out the argument in detail and check that this technique works in the same way as in Problem 2.

For $(a,b,c)$-periodic arrangements with specific values of the parameters, solving Problem 3 is no longer hard. The argument will be analogous to the discussion of the example for Problem 2. Similarly to Problem 3, one can state and solve the problem of arranging numbers in a multidimensional array.

Finally, we note that Problem M2849 reduces to Problem 3. Let us recall the original statement.

**M2849. A natural number $N$ is given. A cube with edge $2N + 1$ is built of $(2N + 1)^3$ unit cubes, each of which is either black or white. It turned out that among any 8 cubes with a common vertex forming a $2 \times 2 \times 2$ cube there are at most 4 black cubes. What is the largest number of black cubes that can have been used?

From colouring we pass to an arrangement of numbers: in a white cube we put "0", in a black one "1". We get the following statement:

A natural number $N$ is given. In the unit cubes of the cube $(2N + 1)^3$ the numbers 0 or 1 are placed so that in any $2 \times 2 \times 2$ cube the sum of the numbers does not exceed 4. What is the largest possible sum $S$ of all the numbers?

This is almost a special case of Problem 3, with the difference that in Problem 3 we allowed real numbers from a given segment to be placed, while here only numbers from the finite set $\{0,1\}$ are allowed. But this changes nothing in principle: if the discrete set $\{0,1\}$ is replaced by the segment $\{0;1\}$, the argument for the bound is preserved, and in the optimal example the numbers will still be integers: 0 or 1.

So in this problem, as in Problem 3, we show that it suffices to seek the maximum value of $S$ only among $(2,2,2)$-periodic arrangements. For completeness, let us carry out the argument with $(2,2,2)$-periodic arrangements in full and obtain the answer.

Let a $(2,2,2)$-periodic arrangement have in its corner $2 \times 2 \times 2$ cube the numbers $x_{ijk}$, where $i, j, k$ are the numbers of the layers in the three directions, $i,j,k \in \{1,2\}$ (these 8 numbers completely determine the $(2,2,2)$-periodic arrangement). We see that $x_{111}$ occurs in the large cube $(N + 1)^3$ times, $x_{211}, x_{121}, x_{112}$ occur $N(N + 1)^2$ times each, $x_{221}, x_{122}, x_{212} - \text{each } N^2(N + 1)$ times, and finally $x_{222}$ occurs $N^3$ times. Then we maximize the linear expression

$$S = (N + 1)^3 x_{111} +$$

$$+ N(N + 1)^2 (x_{211} + x_{121} + x_{112}) +$$

$$+ N^2(N + 1)(x_{221} + x_{122} + x_{212}) + N^3x_{222}$$

under the given constraints: all the variables lie in the segment $[0;1]$, and their sum does not exceed 4. The coefficients in this expression are ordered thus:

$$(N + 1)^3 > N(N + 1)^2 > N^2(N + 1) > N^3,$$

so $S$ attains its maximum value

$$S = (N + 1)^3 + 3N(N + 1)^2$$

at

$$x_{111} = x_{211} = x_{112} = x_{121} = 1,$$

$$x_{221} = x_{122} = x_{212} = x_{222} = 0.$$

The problem is solved.
