---
id: 1970-7-varpahovskiy-kolmogorov-o-reshenii-desyatoy-problemyi-gilberta-dec16bb0
issue: kvant_1970_7
year: 1970
number: "7"
title: On the Solution of Hilbert's Tenth Problem
authors:
  - Варпаховский Ф. Л.
  - Колмогоров А. Н.
rubric: osnovnye-stati
page_first: 41
page_last: 46
page_labels: 39, 40, 41, 42, 44
tag: L6M4
lang: en
source: kvant_digital
extraction: vision
content_sha256: 4d3a32a4e58cd477f47e97ff9ebae16a596e425effd099ed4fe0e1f687894d09
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/07/articles/08_varpahovskiy-kolmogorov-o-reshenii-desyatoy-problemyi-gilberta-dec16bb0.md
source_content_sha256: c20a81f9f1d013b3f5638da69a142cf6b8c1a163980e2129cefbb63cb558de9c
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 39⟧

Issue No. 3 of "Kvant" reported the outstanding success of the young Leningrad mathematician Yu. V. Matiyasevich, who recently managed to take the final step in the solution of one of the "Hilbert problems" posed back in 1900. Matiyasevich's work has been published in the Doklady of the Academy of Sciences of the USSR*). And, as rarely happens, a thoughtful schoolboy can work out the main content of this work on his own, although it is of great importance for modern mathematical science. The point is that the original part of Matiyasevich's work is devoted to the proof of a theorem whose statement is entirely elementary and is given in the article we are publishing. The methods of the proof are elementary too. It is harder to explain, in language a schoolboy can follow, why this theorem about Fibonacci numbers is of such great interest for serious mathematical science. In its statement and its methods of proof it resembles rather an ingenious puzzle problem.

1. A theorem on Fibonacci numbers

Throughout what follows we shall deal only with integers. Consider the following property of a pair of numbers (a, b):

"b is divisible by a".

This property of a pair of numbers can also be expressed as follows:

"there exists a number x such that ax—b=0".

We have expressed our property of the pair (a, b) through the existence of a solution of the equation

ax—b=0

(let us recall once more that we deal only with integers and, therefore, only with integer solutions). This equation has the form

P(a, b, x) = 0,

where P is a polynomial in three variables a, b, x.

We now introduce a general definition: a property of a finite sequence of numbers (a₁, a₂, ..., aₘ) is called Diophantine if there exists a polynomial in m + n variables

P(a₁, a₂, ..., aₘ), such that the sequence (a₁, a₂, ..., aₘ) has our property if and

*) Here is the title and exact "address" of the paper: Yu. V. Matiyasevich. Diophantineness of enumerable sets, DAN SSSR, 1970, vol. 191, No. 2.

⟦folio 40⟧

only if there exist numbers $x_1, x_2, \dots, x_n$ for which $P(a_1, a_2, \dots, a_m, x_1, x_2, \dots, x_n) = 0$.

Matiyasevich's main achievement consists precisely in proving that a certain special property of pairs of numbers $(a, b)$ is Diophantine.

Many of you are familiar with the Fibonacci numbers

$$\psi_0 = 0, \quad \psi_1 = 1,$$
$$\psi_2 = \psi_0 + \psi_1 = 1,$$
$$\psi_3 = \psi_1 + \psi_2 = 2,$$
$$\psi_4 = \psi_2 + \psi_3 = 3,$$
$$\psi_5 = \psi_3 + \psi_4 = 5,$$

the infinite sequence of which is defined by the recurrence formula

$$\psi_{n+1} = \psi_{n-1} + \psi_n.$$

The property of a pair of numbers $(a, b)$ with which Matiyasevich is concerned is this:

"$b$ is the Fibonacci number

with index $2a$", that is, $b = \psi_{2a}$.

It is clear that this property is possessed by the pairs

$(0,0), (1,1), (2,3), (3,8)$

and so on. The assertion that Matiyasevich's property is Diophantine means that there exists a polynomial

$$Q(a, b, x_1, x_2, \dots, x_n)$$

such that $b$ is the Fibonacci number with index $2a$ if and only if there exist numbers $x_1, x_2, \dots, x_n$ such that

$$Q(a, b, x_1, x_2, \dots, x_n) = 0.$$

The polynomial $Q$ with integer coefficients could in principle be written out explicitly. Matiyasevich does not do this and does not even indicate the number $n$ of additional variables.

As for the proof of the stated theorem, as has already been said, it is entirely elementary. Matiyasevich refers to one lemma proved in N. N. Vorobyov's book "Fibonacci Numbers", intended for schoolchildren, and to one result proved in the more learned book by A. I. Maltsev, but also elementary. In Matiyasevich's work itself nineteen lemmas are given without proof, but the proof of each of them separately is no harder than ordinary problems for schoolchildren. The difficulty lay only in finding precisely that combination of elementary propositions which leads to the final goal.

2. Why is all this so important?

If Matiyasevich's polynomial $Q$ were really needed by mathematicians for carrying out some calculations, then Matiyasevich would probably not have been too lazy to write it out explicitly. But in fact the very appeal to Fibonacci numbers is a heuristic one, for the successive writing out of all pairs having this property

$(0,0), (1,1), (2,3), (3,8), (4,21), (5,55), \dots$

Since the set of these pairs is infinite, the process of writing them out will never end. But we have at our disposal a rule by which our pairs can be written out one after another with the assurance that

1) only pairs having Matiyasevich's property will be written out,
2) any pair having Matiyasevich's property will sooner or later be written out.

A property (in more learned language a "predicate") of a finite sequence of numbers $(a_1, a_2, \dots, a_m)$ is called enumerable if there exists a rule that, by mechanical application of the rule, allows one to obtain one after another the sequences that certainly have the given property, and in such a way that any sequence

⟦folio 41⟧

having this property will sooner or later be obtained.

From the modern point of view the most significant consequence of Matiyasevich's theorem on Fibonacci numbers is

Theorem 1. Any enumerable property of a finite sequence of numbers is Diophantine.

Before 1961 this theorem would have seemed extremely unexpected. But a somewhat weaker result of Davis, Putnam and Robinson, proved in 1961, made such a conjecture no longer so improbable. Mathematicians expended considerable effort on proving it. Matiyasevich made use of some so-called "reductions" of the problem to more special problems. But the idea of reducing everything to a property of Fibonacci numbers was unexpected even in the situation that had developed by 1970.

Thus Matiyasevich's great success required a combination of an understanding of the major problems of modern mathematics and erudition in his field with the art of finding unexpected, entirely elementary paths to the solution of special problems.

3. In what sense Matiyasevich solved Hilbert's tenth problem

Hilbert's tenth problem*) concerns equations of the form

$$P(x_1, x_2, \ldots, x_n) = 0,$$

where $P$ is a polynomial with integer coefficients. The degree of such an equation is the degree of the polynomial $P$. When the question is posed of finding their solutions in integers, these equations are called "Diophantine". For example, the equation

$$x^2 + y^2 = 1$$

has four solutions in integers

$$x = \pm 1, \quad y = \pm 1,$$

*) More detail on Hilbert's problems can be found in the book D. Hilbert, "Mathematical Problems", "Nauka", 1969.

while the equation

$$x^2 + y^2 = 3$$

has no solutions in integers.

Now let us give the floor to Hilbert himself:

"Let an arbitrary Diophantine equation with an arbitrary number of unknowns be given ...; it is required to indicate a general method by which it could be determined in a finite number of steps whether the given equation has a solution in integers ... or not."

Hilbert was evidently convinced that the sought general method exists, and the matter consisted only in finding it. Not a little effort was expended to find this method, but no results giving any real encouragement were obtained.

The problem of integer solutions of an arbitrary equation is easily reduced to the problem of natural (non-negative integer) solutions. Further, it is quite easy to show that it suffices to confine oneself to Diophantine equations of degree not higher than four. For Diophantine equations of degree not higher than two the sought general method was found, but already equations of the third degree did not yield to any efforts.

In connection with the failures in this direction the suspicion arose that the general method whose discovery is spoken of in Hilbert's formulation simply does not exist! A similar situation arose in a number of other problems of an analogous character. However, to find the required general method is one thing — here it was enough merely to exhibit this method and to verify directly that it satisfies the conditions put forward by Hilbert.

But to prove the non-existence of a method for solving a series of problems, one had to give a precise definition of what this general method is, and how and by what means it can be carried out.

In the early thirties the corresponding definitions were worked

⟦folio 42⟧

out in the works of the American scientist Church and the English scientist Turing. These definitions laid the foundation of the theory of algorithms. Looking back over the road travelled, mathematicians should be grateful to Hilbert's tenth problem if only for having served as one of the stimuli for the creation of this theory.

Within the theory of algorithms a precise definition was also obtained of the concept "enumerable property", which we used in the preceding section.

It turned out that from the Diophantine nature of any enumerable property of a finite numerical sequence there follows

Theorem 2. There is no general method (algorithm) that allows one, for any given Diophantine equation, to determine whether it has solutions in integers or not.

From his theorem on the Diophantine nature of the special property of the pair of numbers (a, b)

$$b = \psi_{2a}$$

Matiyasevich derived a proof of Theorem 1, from which, as was already known, Theorem 2 follows, that is, the negative solution of Hilbert's tenth problem.

For a final understanding of all that has been said you lack only a clear knowledge of what an "algorithm" is (a general method of solving an infinite series of problems) and what an "enumerable property" is (an enumerable predicate). But this is already a considerably harder topic.

4. Definitions and facts of the theory of algorithms

1. Among the functions defined on the set N of natural numbers and taking natural values, the class of primitive recursive functions is singled out in the following way.

Consider the functions S(n) = n+1 and q(n)=n-p, where p²≤n<(p+1)². From functions f(n) and q(n) one is allowed to form the function h₁(n)=f(n)+q(n) (the operation of addition), $h_2(n)=f(q(n))$ (the operation of substitution), and from one function f(n) the function defined by the equalities h₃(0)=0, h₃(n+1)=f(h₃(n)) (the operation of iteration). The class of primitive recursive functions consists of the functions S, q and all those functions that can be obtained from them by a finite number of additions, substitutions and iterations.

Example. Let us show that the functions φ(n)=2n and φ(n)=2n+1 are primitive recursive. First apply the operation of iteration to the function S(n)=n+1. Then h(0)=0, h(n+1)=S(h(n))=h(n)+1. Consequently h(n)=n, and φ(n) is obtained by applying the operation of addition to two functions each of which equals h(n): φ(n)=h(n)+h(n)=n+n=2n. Finally, the function φ(n) is obtained by the operation of substitution applied to the functions S(n)=n+1 and φ(n)=2n: φ(n)=S(φ(n))=S(2n)=2n+1.

2. A set M of natural numbers is called enumerable if it coincides with the set of values of some primitive recursive function.

Thus, for example, the set of even numbers is enumerable, since it is the set of values of the primitive recursive function φ(n)=2n. The set of odd numbers, which coincides with the set of values of the primitive recursive function φ(n)=2n+1, is also enumerable.

3. A set M is called decidable if it is enumerable together with its complement N—M (where N is the set of all natural numbers).

In particular, the set of even numbers is decidable, since it is enumerable together with its complement (the set of odd numbers).

4. There exist enumerable but undecidable sets.

A concrete example of such a set can be given, but the corresponding construction is technically too complicated to be carried out within the framework of the present note.

Now let some set M of natural numbers be given. One can ask whether there exists a general method which, for each natural n, determines in a finite number of steps whether this n belongs to the set M or not. The basic principle of the theory of algorithms (Church's thesis) asserts that such a method (algorithm) exists if and only if the set M is decidable.

⟦folio 44⟧

sequence, so that the inequality $v > u^n$ will hold. This circumstance is illustrated by the table given on p. 43. (In it are marked those cells in which the numbers $u^k$ turn out to be smaller than the corresponding numbers $v$).

After the stated property had been verified, Matiyasevich "adjusted" the Fibonacci sequence, discarding its odd terms. Namely, he considered the sequence given by the relations: $\varphi_0 = 0, \varphi_1 = 1, \varphi_{n+1} = 3\varphi_n - \varphi_{n-1}$. What results is exactly the sequence of every second term of the first sequence: $\varphi_0 = 0, \varphi_1 = 1, \varphi_2 = 3, \varphi_3 = 8, \varphi_4 = 21, \varphi_5 = 55, \varphi_6 = 144, \varphi_7 = 377$ and so on. Taking for $u$ the index of a term of the sequence, and for $v$ the term of the sequence with index $u$, that is, $\varphi_u$, we get that the required property again holds for $u$ and $v$. It now remained to construct an equation $P(u, v, x_1, \dots, x_k) = 0$ which would have a natural solution if and only if $v = \varphi_u$ — what followed was based on the result of Julia Robinson! For this it was enough to construct a system of Diophantine equations $P_1 = 0, \dots, P_n = 0$ in the variables $u, v, x_1, \dots, x_k$, having a solution if and only if $v = \varphi_u$ — such a system has exactly the same solutions as the single equation $P_1^2 + \dots + P_n^2 = 0$.

Here is the form in which Matiyasevich obtained the required system of equations:

1) $u + (a - 1) = v$,
2) $v + b = l$,
3) $l^2 - lk - k^2 = 1$,
4) $g^2 - gh - h^2 = 1$,
5) $l^2c = g$,
6) $ld = r - 2$,
7) $(2h + g)e = r - 3$,
8) $x^2 - rxy + y^2 = 1$,
9) $lp = x - u$,
10) $(2h + g)q = x - v$.

To prove that the existence of a natural solution of this system is equivalent to $v = \varphi_u$, Matiyasevich used the following characterization of the sequence $\{\varphi_k\}$:

the pair of conditions $x < y$ and $x^2 - 3xy + y^2 = 1$ is equivalent to the existence of a $k$ such that $x = \varphi_k$ and $y = \varphi_{k+1}$.

We recommend that the interested reader try his strength at proving this equivalence.

In conclusion we note that the solution found of the tenth problem has a number of interesting consequences, of which the most striking is perhaps this: one can exhibit a concrete polynomial of direct degree whose set of positive values coincides with the set of all prime numbers!

Mathematical science has entered a serious and respectable achievement to its credit.

Exercise 1

1. Show that for any $k$ the numbers $\varphi_k$ and $\varphi_{k+1}$ are coprime.
2. Prove the correspondence: $\varphi_{k+1} = \varphi_k + 1$.
3. Show that the Diophantine equation $P(y, x_1, \dots, x_k) = 0$ has a solution in positive integers if and only if the equation

$$Z = (1 - (P(z, x_1, \dots, x_k))^2) - y.$$

Through the fault of the printers, in "Kvant" No. 5 (p. 64, problem 1226) the formula for dividing numbers was set incorrectly. It should look like this:

$$\frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2}$$
