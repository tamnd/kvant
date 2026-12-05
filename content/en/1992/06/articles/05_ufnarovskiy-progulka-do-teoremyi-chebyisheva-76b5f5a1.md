---
id: 1992-6-ufnarovskiy-progulka-do-teoremyi-chebyisheva-76b5f5a1
issue: kvant_1992_6
year: 1992
number: "6"
title: A Walk to Chebyshev's Theorem
authors:
  - Уфнаровский В. А.
rubric: osnovnye-stati
page_first: 11
page_last: 14
page_labels: 9, 10, 12
lang: en
source: kvant_digital
extraction: vision
content_sha256: 61f60f5e5fb5b63730be2e105c41777e82c1f7d2de721fe0118bc351ff74ea1d
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/05_ufnarovskiy-progulka-do-teoremyi-chebyisheva-76b5f5a1.md
source_content_sha256: 8b16fc90e4bd870e4a4b6fb2310eda9c59a162bb0a98f603333dedb7d194a04e
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 9⟧

---
running_head:
folio:
---

It is not so hard to solve problems:
A problem gives inspiration.
The art lies in managing to find
The problem when there is a solution.
P. Hein. Grooks*)

There is a special charm in walks "wherever your eyes lead": you go, not knowing where, and suddenly meet something quite unexpected, which could never have come to mind when you began the walk. Let us too take a walk along one tricky mathematical path.

We begin it with the test for divisibility by 9: a number n is divisible by 9 if and only if the sum of its digits is divisible by 9. One can even put it more sharply: if from a number n we subtract its digit sum, which we denote σ(n), the result is always divisible by 9.

And now let us sit down and talk about notation. Strange as it may seem, a great deal depends on its choice, so in notation mathematicians are always quite conservative. For example, the notation n will tell any mathematician that we are speaking of integers, most likely natural numbers (by the way, which are ours?). It is not without reason that we chose the notation σ: after all, it is the small letter "sigma", while the capital Σ has long been used to denote sums. Our sum is small, so we take a small letter.

Let us look at notation from one more side. You know, of course, that the Arabs write not as we do, from left to right, but on the contrary from right to left. But have you thought that we ourselves handle numbers in the Arabic way, from right to left? You will not believe it, since we write numbers from left to right. That is so. But how do you add? With which digit do you begin, the first or the last? And multiply? Try the other way round! This is not surprising: our digits and notation are, as is known, Arabic. In reality it would be more convenient to write digits from right to left too, but what can one do: habit is second nature. To get around habit, we shall write a number in another form, not through digits but through an expansion in powers of ten, say, not 234 but 4+3·10+2·100. Our habit does not rebel against this, so let us write our number n in this form:

$$n = a_0 + a_1 \cdot 10 + a_2 \cdot 10^2 + \dots + a_k \cdot 10^k,$$

where $a_0$ is the last digit, $a_1$ the next to last, ..., $a_k$ the first, so that there are ($k+1$) digits in all, and their sum is

$$\sigma(n) = a_0 + a_1 + a_2 + \dots + a_k.$$

Now it costs nothing to prove our statement:

$$n - \sigma(n) = (a_0 - a_0) + a_1(10-1) + a_2(10^2-1) + \dots + a_k(10^k-1) = 0 + 9a_1 + 99a_2 + \dots + 99\dots 9a_k,$$

which of course is divisible by 9 (by the way, how many nines are there in the last term?).

Having enjoyed the results of our labour, let us go on, equally simply, without any particular aim. One of three things can be changed: the problem, the proof and the notation. We do not want to change the proof. Can we change the problem? Yes, it is not hard to devise and prove a test for divisibility by 11; only the sum must be taken with alternating signs ($a_0 - a_1 + a_2 - a_3 + \dots$). If we dig deeper, we get something like a universal divisibility test (prove it as an exercise).

Problem. Let m be a natural number and p₁, p₂, ..., pₖ the remainders of the numbers 10, 10², ..., 10ⁿ on division by m. Then the number

$$n - (a_0 + a_1 p_1 + a_2 p_2 + \dots + a_k p_k)$$

is divisible by m.

For m=9 we get the result already proved. And what about 11? For m=7 we get the sequence $\{p_i\}: 3, 2, 6; 4, 5, 1, 3, 2$ and so on. Therefore the remainder of 1992 on

⟦folio 10⟧

---
running_head:
folio:
---

division by 7 equals the remainder of 2+9·3+9·2+1·6=53, which in turn equals the remainder of 3+5·3=18, which in turn... Please, one can stop and say that it is 4. Not very interesting...

Let us go in another direction and try to change the notation. How else can we write our number $n$? Anyone who has even a little acquaintance with programming will say at once: use another system of numeration, for example the binary:

$$n = b_0 + b_1 \cdot 2 + b_2 \cdot 2^2 + \dots + b_m \cdot 2^m,$$

where $b_i$ are zeros and ones. (For example, $25=1+0 \cdot 2+0 \cdot 4+1 \cdot 8+1 \cdot 6$.) Here too there is a digit sum of its own: $\sigma_2(n) = b_0 + b_1 + b_2 + \dots$ (The subscript 2, of course, hints at the base of the system of numeration, so our $\sigma$ is $\sigma_{10}$.)

The corresponding theorem runs: $n - \sigma_2(n)$ is divisible by... Well, in fact by what? In the decimal system it was divisible by $9=10-1$, so here it should be divisible by $2-1=1$. The fact is true but meagre. Perhaps we should try the general case, a $p$-ary system of numeration, where $p$ is an arbitrary base? Let us write

$$n = a_0 + a_1 p + a_2 p^2 + \dots + a_k p^k$$

(where $a_i < p$)

and denote

$$\sigma_p(n) = a_0 + a_1 + a_2 + \dots + a_k,$$

and we get a beautiful

Theorem 1. $n - \sigma_p(n)$ is divisible by $(p-1)$.

Let us prove it. It is very simple, the reasoning does not change: the difference

$$n - \sigma_p(n) =$$

$$= (a_0 - a_0) + a_1 (p-1) + a_2 (p^2-1) + \dots + a_k (p^k-1),$$

is of course divisible by $(p-1)$.

For example, in the octal system the number written as 124 is divisible by 7. Let us check:

$$4 + 2 \cdot 8 + 1 \cdot 64 = 84$$ — indeed, it is divisible by 7. Here is a new test for divisibility by 7. It is only a pity that we are not very used to the octal system.

Where should we go next? What else can we extract from divisibility? And what if we actually divide? Indeed, it is a perfectly worthy question: what is the quotient

$$\delta_p(n) = \frac{n - \sigma_p(n)}{p-1}?$$

Interesting... Let us begin at least with $p=2$, where no division is needed. To start with, let us make a table:

$$\begin{array}{c c c c}
n_{10} & n_2 & \sigma_2(n) & \delta(n)=n-\sigma_2(n) \\
0 & 0 & 0 & 0 \\
1 & 1 & 1 & 0 \\
2 & 10 & 1 & 1 \\
3 & 11 & 2 & 1 \\
4 & 100 & 1 & 3 \\
5 & 101 & 2 & 3 \\
6 & 110 & 2 & 4 \\
7 & 111 & 3 & 4 \\
8 & 1000 & 1 & 7 \\
9 & 1001 & 2 & 7 \\
10 & 1010 & 2 & 8 \\
11 & 1011 & 3 & 8 \\
12 & 1100 & 2 & 10 \\
\end{array}$$

What do we see? For every odd $n$ the number $\delta(n)$ does not change, for an even one it changes. And by how much? Aha, by exactly as much as the number of zeros at the end of the binary notation of the number $n$. And this number, as is known, is the greatest power of two that divides $n$. For example, $n=12$ is divisible by $4=2^2$, and we stepped by 2, from 8 to 10. So we can say that $\delta(n)$ as it were counts how many powers of two there are in the numbers 1, 2, ..., $n$ or, better to say, in the product $1 \cdot 2 \cdot 3 \cdot \dots \cdot n$, which is usually denoted $n!$ and called the factorial of the number $n$. So,

⟦folio 12⟧

---
running_head:
folio:
---

Here is the theorem we have wandered to! What can be extracted from such a non-obvious fact? The eyes run wild. Well, let us begin for simplicity with the study of $C_{2n}^n$, the largest binomial coefficient among all those entering the expansion of the binomial $(x+y)^{2n}$. (By the way, can you prove that it really is the largest?) The greatest power of $p$ that divides it equals the number of carries occurring when $n$ is added to itself in the $p$-ary system of numeration. Suppose that $n < p < 2n$.

Then $n$ in the $p$-ary system is written with one $p$-ary "digit" (namely $n$), and $2n$ with two, say $2n=r+1 \cdot p$. This means that exactly one carry occurs and, consequently, $p$ enters $C_{2n}^n$ exactly once. Thus the product of all primes lying between $n$ and $2n$ does not exceed $C_{2n}^n$. Can we not get something more attractive? Let us estimate $C_{2n}^n$ roughly.

If we put $x=y=1$ in Newton's binomial, we get

$$1 + C_{2n}^1 + C_{2n}^2 + \dots + C_{2n}^n + \dots + C_{2n}^{2n-1} + 1 = 2^{2n},$$

whence

$$C_{2n}^n < 4^n.$$

In exactly the same way the product of all primes between $n/2$ and $n$ is less than $4^{n/2}$, between $n/4$ and $n/2$ less than $4^{n/4}$, and so on. Then the product of all primes between 1 and $n$ is less than

$$4^{n/2} \cdot 4^{n/4} \cdot 4^{n/8} \dots = 4^{n/2+n/4+n/8+\dots} < 4^n.$$

As a result we have got, for free, a quite non-obvious fact:

Theorem 3. The product of all primes less than $n$ does not exceed $4^n$.

Exercise 3. Prove this rigorously: we were too careless in halving, "forgetting" that there are odd numbers too. (Possibly the best way to a rigorous approach is induction.)

Now let $p \leq n$. Then in the expansion of $n$ there are at least two $p$-ary digits. If in the expansion of $2n$ there are exactly two, then $2n < p^2$ and at most one carry can occur. Consequently the following holds.

Lemma 1. If $p > \sqrt{2n}$, then the greatest power of $p$ dividing $C_{2n}^n$ does not exceed 1.

It is interesting, when is there no divisibility at all? Since $2n < p^2$, we have $n = a_0 + a_1 p$, where $a_0 < p$, $a_1 < p/2$. For there to be no carries we must have $a_0 < p/2$. In particular, for $a_1 = 1$ we get that if $a_0 = n - p < p/2$, then $p$ is not a divisor of $C_{2n}^n$. From this follows

Lemma 2. If $n \geq p > 2n/3$, then $p$ is not a divisor of $C_{2n}^n (n > 2)$.

Proof. $n < p + p/2 = 3p/2$, whence $p > 2n/3$.

Let us now estimate what happens for small values $p \leq \sqrt{2n}$. There there may already be several carries, but in any case not more than $k$, if $2n = a_0 + a_1 p + a_2 p^2 + \dots + a_k p^k$. Since $2n \geq p^k$, we have $\log_2 2n \geq k$, and we can say that the greatest power of $p$ dividing $C_{2n}^n$ does not exceed $\log_2 2n$. So for arbitrary $p$ the following holds.

Lemma 3. Let $N = p^m$ be a divisor of $C_{2n}^n$. Then $N \leq 2n$.

Proof. $p^m \leq p^{\log_2 p^2} = 2n$.

Well, now we have a more or less clear idea of the structure of the number $C_{2n}^n$. Its decomposition into powers of primes consists of three types of factors:

1) Primes greater than $n$ (and, naturally, less than $2n$), each once.
2) Primes less than $2n/3$ but greater than $\sqrt{2n}$, each at most once.
3) Primes less than $\sqrt{2n}$. Here divisibility by $p^k$ with $k > 1$ is possible, but all the same the full contribution $p^k$ of each such prime does not exceed $2n$.

It is interesting whether it can happen that the first group is absent, that is, that there are no primes between $n$ and $2n$?
