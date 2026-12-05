---
id: 1992-10-solovev-predel-posledovatelnosti-5bc3aef3
issue: kvant_1992_10
year: 1992
number: "10"
title: The Limit of a Sequence
authors:
  - Соловьёв Ю. П.
rubric: shkola-v-kvante
rubric_sub: Школа в «Кванте»
page_first: 45
page_last: 51
page_labels: 43-49
lang: en
source: kvant_digital
extraction: vision
content_sha256: 113c68e022905fe66846db1d1e2abff93830861d4405cf20b55874992edb0c00
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/10/articles/14_solovev-predel-posledovatelnosti-5bc3aef3.md
source_content_sha256: 7174b3676fdd66ddbf24027a4671ddf4479367098a9e12550109c88e2e289d40
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 43⟧

---
running_head:
folio:
---

The Limit
of a Sequence
Doctor of Physical and Mathematical Sciences
Yu. SOLOVYOV

Basic concepts and statements

Suppose that to each natural number $n$ a certain real number $a_n$ is assigned. The collection of numbers $\{a_n\}$, where $n=1,2,...$, is called a numerical sequence, or simply a sequence; each number $a_n$ is called an element or term of this sequence, and $n$ is its index.

A numerical sequence is a particular case of a function: namely, a sequence is a function defined on the set of natural numbers and taking values in the set of real numbers.

How is a numerical sequence specified? The most natural is the analytic way, which states explicitly what operations must be performed on the number $n$ to obtain the general term of the sequence $a_n=f(n)$.

Examples
1. The sequence
$$1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4},...$$

has general term $a_n=\frac{1}{n}$.

2. The sequence
$$1, -1, 1, -1, 1, -1, ...$$

is given by the equality $a_n=(-1)^{n+1}$ or else $a_n=\sin \frac{(2n-1)\pi}{2}$.

Another widely used way of specifying a sequence is the recurrence method. It states what operations must be performed on the terms of the sequence already computed

⟦folio 44⟧

---
running_head:
folio:
---

to obtain the next term, $a_{n+1}$; in addition, the first few terms (depending on the nature of the relation) must be given, the so-called initial data.

Examples
1. An arithmetic progression is defined by the recurrence relation
$$a_{n+1} = a_n + d, n = 1, 2, 3, \dots$$
with initial datum $a_1 = a$.
This sequence has the form
$$a, a + d, a + 2d, \dots, a + (n-1)d, \dots$$
2. The Fibonacci sequence is defined by the condition
$$a_{n+1} = a_n + a_{n+1}, n = 1, 2, \dots$$
and the initial data $a_1 = 1, a_2 = 1$.
The sequence has the form
$$1, 1, 2, 3, 5, 8, 13, 21, 34, \dots$$
This sequence can also be obtained in explicit form:
$$a_n = \frac{1}{\sqrt{5}} \left\{ \left( \frac{1+\sqrt{5}}{2} \right)^n - \left( \frac{1-\sqrt{5}}{2} \right)^n \right\},$$
$$n = 1, 2, \dots$$
A sequence $\{a_n\}$ is called
a) bounded above, if all its terms are less than the same number $M: a_n < M, n = 1, 2, 3, \dots$
b) bounded, if it is bounded both above and below:
$$m < a_n < M, n = 1, 2, 3, \dots$$
Now let us formulate our main definition.
A number a is called the limit of a sequence $\{a_n\}$ if for every $\varepsilon > 0$ one can specify a number $N$ such that for all indices $n \geq N$ the inequality
$$|a_n - a| < \varepsilon.$$
holds. In this case one writes
$$\lim_{n \to \infty} a_n = a$$ or
$$a_n \longrightarrow a.$$
A sequence that has a limit is called convergent.
Let us now introduce sequences whose limit is infinity. Such sequences are called infinitely large and are defined as follows:
A sequence $\{a_n\}$ is called infinitely large if for every number $\varepsilon$ there is an index $N$ such that for all $n \geq N$ the inequality $|a_n| > \varepsilon$ holds.
If a sequence is such that $a_n > \varepsilon$, one writes $\lim_{n \to \infty} a_n = +\infty$; if $a_n > -\varepsilon$, the notation $\lim_{n \to \infty} a_n = -\infty$ is used. In all cases one says that the sequence $\{a_n\}$ has an infinite limit, equal to $+\infty$ or $-\infty$.
The actual computation of limits rests on the following four theorems.
Theorem 1. If the sequences $\{a_n\}$ and $\{b_n\}$ have limits:
$$\lim_{n \to \infty} a_n = a, \lim_{n \to \infty} b_n = b,$$ then the sequence $\{a_n + b_n\}$ also has a limit
$$\lim_{n \to \infty} (a_n + b_n) = a + b.$$
Theorem 2. Under the same assumptions the sequence $\{a_n - b_n\}$ has a limit
$$\lim_{n \to \infty} (a_n - b_n) = a - b.$$
Theorem 3. Under the same assumptions the sequence $\{a_n b_n\}$ has a limit
$$\lim_{n \to \infty} a_n b_n = ab.$$
Theorem 4. Under the same assumptions and the additional condition $b \neq 0$ the sequence $\{a_n / b_n\}$ has a limit
$$\lim_{n \to \infty} \frac{a_n}{b_n} = \frac{a}{b}.$$
Theorem 1 is very often stated briefly: "The limit of a sum is the sum of the limits," and written in the form
$$\lim_{n \to \infty} (a_n + b_n) = \lim_{n \to \infty} a_n + \lim_{n \to \infty} b_n,$$
the conditions of the theorem being understood. Similar remarks apply to theorems 2-4.

⟦folio 45⟧

---
running_head:
folio:
---

The proofs of all four theorems are more or less alike, so we shall prove only theorem 1.

Proof. We are given that for sufficiently large $n$ the deviations $|a_n - a|$ and $|b_n - b|$ become arbitrarily small. We must prove the same for the deviation

$$|(a_n + b_n) - (a + b)|.$$

By the property of the absolute value we have:

$$|(a_n + b_n) - (a + b)| = |(a_n - a) + (b_n - b)| \leqslant |a_n - a| + |b_n - b|$$

Let some number $\varepsilon > 0$ be given. Then one can choose $N_1$ such that for $n > N_1$

$$|a_n - a| < \frac{\varepsilon}{2},$$

and $N_2$ such that for $n > N_2$

$$|b_n - b| < \frac{\varepsilon}{2}.$$

Then, denoting by $N$ the larger of the numbers $N_1$ and $N_2$, we shall have for $n > N$

$$|(a_n + b_n) - (a + b)| \leqslant |a_n - a| + |b_n - b| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon,$$

which was to be proved.

Let us now introduce the following definition. A sequence $\{a_n\}$ is called nondecreasing (nonincreasing) if for every $n = 1, 2, \dots$ the inequality $a_n \leqslant a_{n+1}$ (respectively, the inequality $a_n \geqslant a_{n+1}$) holds. Nonincreasing and nondecreasing sequences are called monotone. If all the inequalities mentioned are strict, the sequence is called increasing (decreasing). For example, the sequence $\left\{\frac{1}{n^2}\right\}$ is decreasing, the sequence $\{n\}$ is increasing, and the sequence $\left\{\sin \frac{\pi n}{2}\right\}$ is not monotone.

In the theory of limits the following property of the real numbers is very important; it is usually taken as an axiom.

The Bolzano-Weierstrass axiom. Every nondecreasing (nonincreasing) sequence has a limit: a finite one if it is bounded above (below), and an infinite one, equal to $+\infty$ ($-\infty$), if it is not bounded above (respectively, below).

In a course of mathematical analysis it is proved that the Bolzano-Weierstrass axiom is equivalent to each of the following statements:

if an infinite sequence of segments is constructed on the number line so that each following one lies within the preceding one, then all the segments have at least one common point;

every real number can be written as an infinite (periodic or nonperiodic) decimal fraction, and to every such fraction there corresponds some real number.

If one of these statements is taken as an axiom, the second statement and the Bolzano-Weierstrass axiom become theorems that can be proved.

Theorem 5. From every sequence containing an infinite set of numbers one can select another sequence tending to some finite or infinite limit.

Proof. If the given sequence $\{a_n\}$ contains only a finite set of numbers not exceeding $a_1$, then it necessarily contains an infinite set of numbers greater than $a_1$. To deal with a definite case, we assume that our sequence contains an infinite set of numbers greater than $a_1$. Let one of them be $a_{r_1}$. It may happen that among the numbers following it there is a number $a_{r_2} > a_{r_1}$, among the numbers following $a_{r_2}$ there is a number $a_{r_3} > a_{r_2}$, and so on. If this selection is continued without end, then an increasing sequence is singled out of the given one, and by the Bolzano-Weierstrass axiom it has a finite or infinite limit.

⟦folio 46⟧

---
running_head:
folio:
---

Otherwise we meet some number $a_{r_i}$ that does not exceed any of the numbers following it; thus a finite chain of numbers is singled out

$$a_1 < a_{r_1} < a_{r_2} < \dots < a_{r_i}.$$

Among the numbers following $a_{r_i}$ there is again, by assumption, an infinite set of numbers greater than $a_1$ but not exceeding $a_{r_i}$. Starting with one of them, say $a_{s_1}$, we form, as before, an increasing sequence which, like the first, either continues without end (and then the theorem is proved) or breaks off at some number $a_{s_j}$ that does not exceed any of the following numbers, but is itself not greater than $a_{r_i}$. Thus a new finite chain of numbers is obtained

$$a_1 < a_{s_1} < a_{s_2} < \dots < a_{s_j}, a_{r_i} \geq a_{s_j}.$$

Continuing in the same manner, we obtain a series of chains

$$a_1 < a_{r_1} < a_{r_2} < \dots < a_{r_i}, a_1 < a_{s_1} < a_{s_2} < \dots < a_{s_j}, a_1 < a_{t_1} < a_{t_2} < \dots < a_{t_k},$$

......

Here we either arrive at a sequence with an infinite number of increasing terms (and the theorem is proved), or we obtain a sequence consisting of an infinite set of nonincreasing terms

$$a_{r_i} \geq a_{s_j} \geq a_{t_k} \geq \dots,$$

which has a finite limit by the Bolzano-Weierstrass axiom, since all of them are greater than $a_1$.

Theorem 6. Let $\{a_n\}$ and $\{b_n\}$ be two sequences with the following properties:

1) if from $\{a_n\}$ a subsequence $\{a_{r_i}\}$ tending to a limit $a$ is selected, then the subsequence $\{b_{r_i}\}$ tends to some limit $b$;

2) different values of the limits a correspond to different values of the limits $b$.

Then, if $\{b_n\}$ has a definite limit, then $u \{a_n\}$ also has a definite limit.

Proof. We argue by contradiction. Indeed, if the sequence $\{a_n\}$ had no definite limit, we could select from it subsequences having different limits $a$, which correspond to the existence of a definite value of the limit for $\{b_n\}$.

Theorem 7. If $\{a_n\}$ is some sequence and $u \{b_n\}$ is an infinitely increasing unbounded sequence, then

$$\lim_{n \to \infty} \frac{a_n}{b_n} = \lim_{n \to \infty} \frac{a_n - a_{n-1}}{b_n - b_{n-1}},$$

(1)

provided that the second limit exists.

Proof. Denote by $l$ the limit on the right-hand side of equality (1). Then one can find a number $N$ such that for $n > N$ we always have

$$\left| \frac{a_n - a_{n-1}}{b_n - b_{n-1}} - l \right| < \frac{\varepsilon}{2}.$$

In other words, all the fractions

$$\frac{a_{N+1} - a_N}{b_{N+1} - b_N}, \frac{a_{N+2} - a_{N+1}}{b_{N+2} - b_{N+1}}, \dots, \frac{a_n - a_{n-1}}{b_n - b_{n-1}}$$

lie between $l - \frac{\varepsilon}{2}$ and $l + \frac{\varepsilon}{2}$. At the same time, since all the values are positive, we shall have

$$\left| \frac{a_n - a_N}{b_n - b_N} - l \right| < \frac{\varepsilon}{2}.$$

Take $N$ large enough that not only the last inequality holds but also the inequality $b_N > 0$, which is always possible, because by hypothesis $\{b_n\}$ increases without bound. On the same grounds, for fixed $N$ one can choose $n$ such that the number $\frac{\varepsilon}{2} b_n$ exceeds the absolute value of the number $a_N - lb_N$ and then, as $n$ increases, remains greater than this number. Noting now that

⟦folio 47⟧

---
running_head:
folio:
---

$$\frac{a_n}{b_n} - l = \frac{a_N - lb_N}{b_n} + \left(1 - \frac{b_N}{b_n}\right) \left(\frac{a_n - a_N}{b_n - b_N} - l\right),$$

we find directly that
$$\left| \frac{a_n}{b_n} - l \right| < \varepsilon,$$ that is, $$\lim \frac{a_n}{b_n} = l.$$

Corollary 1. If some sequence tends to a finite limit, then the arithmetic mean and the geometric mean of its first n terms tend to the same limit.

Indeed, on the basis of the last theorem we have
$$\lim_{n \to \infty} \frac{a_1 + a_2 + \dots + a_n}{n} = \lim_{n \to \infty} a_n,$$
(2)
provided that the limit on the right-hand side exists.

Below we shall see (example $3^\circ$ of the next section) that
$$\lim_{n \to \infty} (\log_b a_n) = \log_b \lim_{n \to \infty} a_n).$$

Taking this as proved and replacing $a_n$ by $\log_b a_n$ in the preceding equality, we obtain
$$\lim_{n \to \infty} (\log_b \sqrt[n]{a_1 a_2 \dots a_n}) = \lim_{n \to \infty} (\log_b a_n),$$
whence
$$\lim_{n \to \infty} \sqrt[n]{a_1 a_2 \dots a_n} = \lim_{n \to \infty} a_n,$$
(3)
provided that the limit on the right-hand side of the equality exists.

Corollary 2. If in some sequence $\{a_n\}$ the ratio $\frac{a_n}{a_{n-1}}$ tends to some finite limit, then $\sqrt[n]{a_n}$ tends to the same limit.

Indeed, it is enough to replace $a_n$ by $\frac{a_n}{a_{n-1}}$ in equality (3) to obtain
$$\lim_{n \to \infty} \sqrt[n]{a_1 \cdot \frac{a_2}{a_1} \cdot \frac{a_3}{a_2} \dots \cdot \frac{a_n}{a_{n-1}}} = \lim_{n \to \infty} \frac{a_n}{a_{n-1}},$$
that is,
$$\lim_{n \to \infty} \sqrt[n]{a_n} = \lim_{n \to \infty} \frac{a_n}{a_{n-1}} \left(= \lim_{n \to \infty} \frac{a_{n+1}}{a_n}\right).$$

Examples of computing limits
1°. Let a positive number $a$ be given, and let us find the limit of $a^n$ as $n$ increases to infinity. For $a=1$ we always have $a^n=1$. For $a<1$ we have $a^n=a^{n-1} \cdot a < a^{n-1}$, that is, the sequence $\{a^n\}$ decreases monotonically and therefore, by the Bolzano-Weierstrass axiom, must tend to a finite limit $l \geq 0$. But from the equality $a^n=a^{n-1} \cdot a$, on passing to the limit, it follows that $l=la$, that is, $(a-1)l=0$, whence $l=0$. For $a>1$ we have $a^n=a^{n-1} \cdot a > a^{n-1}$. Hence the sequence $\{a_n\}$, increasing monotonically with $n$, must tend to a finite or infinite limit; but this limit cannot be finite, because it would have to be a positive number $l$, while the preceding equality on passing to the limit gives $l=la$, whence $l=0$. Thus,

$$\lim_{n \to \infty} a^n = \begin{cases} 0 \text{ for } a < 1, \\ 1 \text{ for } a = 1, \\ +\infty \text{ for } a > 1. \end{cases}$$

2°. Suppose that $\lim_{n \to \infty} a_n = a$ exists and let $b$ be some given positive number. Let us find the limit of the sequence $\{b^{a_n}\}$. Suppose first that $b$ is less than one, and denote by $a_n$ the absolute value $a_n-a$: $a_n=|a_n-a|$. If some arbitrarily small positive number $\varepsilon$ is given, then on the basis of the preceding example one can find a number $m$ such that $(1-\varepsilon)^m$ is less than $b$. Keeping $m$ fixed, choose now $n$ such that $a_n$ is less than $1/m$ and remains so as $n$ increases further (this is possible, since $\lim_{n \to \infty} a_n=0$).

Then we shall have
$$1-b^{a_n} < 1-(1-\varepsilon)^{m a_n} < 1-(1-\varepsilon)=\varepsilon.$$
From this we obtain that
$$\lim_{n \to \infty} b^{a_n} = 1,$$
and hence $\lim_{n \to \infty} b^{a_n} = b^a$, that is, $\lim_{n \to \infty} b^{a_n} = b^{\lim_{n \to \infty} a_n}.$

⟦folio 48⟧

---
running_head:
folio:
---

For $b > 1$ one can write
$$\lim_{n \to \infty} b^a_n = \frac{1}{\lim_{n \to \infty} b^{-a_n}} = \frac{1}{b^{-a}} = b^a.$$

3°. Assuming that the sequence $\{a_n\}$ tends to a limit $a$, let us find the limit of the sequence $\{\log_b a_n\}$. Put $\log_b a_n = c_n$. Then $a_n = b^{c_n}$. If $\{c_n\}$ tends to a limit $c$, then, according to example 2°, the sequence $\{a_n\}$ tends to the limit $b^a$. Therefore (by theorem 6) the converse also holds: if the limit of $\{a_n\}$ exists, then the limit of $\{c_n\}$ exists, and
$$a = b^c, \quad c = \log_b a.$$
Consequently,
$$\lim_{n \to \infty} (\log_b a_n) = \log_b \left( \lim_{n \to \infty} a_n \right).$$

4°. Let the sequences $\{a_n\}$, $a_n > 0$ and $\{b_n\}$ tend to the limits $a$ and $b$ respectively. Let us find the limit of the sequence $\{a_n^b_n\}$. Putting $c_n = a_n^{b_n}$, we have
$$\log_2 c_n = b_n \log_2 a_n,$$
whence
$$\lim_{n \to \infty} \log_2 c_n = \log_2 \lim_{n \to \infty} c_n = b \log_2 a = \log_2 a^b.$$
Consequently,
$$\lim_{n \to \infty} a_n^{b_n} = \left( \lim_{n \to \infty} a_n \right)^{\lim_{n \to \infty} b_n}.$$

5°. Let us now investigate the sequence $\left\{ \left(1 + \frac{1}{n}\right)^n \right\}$.

First of all, we prove some inequalities. Let $x_1, x_2, x_3, \dots$ be some positive numbers less than 1. Denote by $s_{n, r}$ the sum of the products of the first $n$ numbers of the given sequence taken $r$ factors at a time:
$$s_{n, 1} = x_1 + x_2 + \dots + x_n,$$
$$s_{n, 2} = x_1 x_2 + x_1 x_3 + \dots + x_1 x_n + \dots + x_{n-1} x_n,$$
$$s_{n, n} = x_1 x_2 x_3 \dots x_n.$$
From the rule for multiplying polynomials it follows that
$$\left(1 - x_1\right)\left(1 - x_2\right) \dots \left(1 - x_n\right) = 1 - s_{n, 1} + s_{n, 2} - \dots + (-1)^r \Theta s_{n, r} - x_{n+1} + x_{n+1} s_{n, 1} - \dots + (-1)^r x_{n+1} \times s_{n, r-1} + (-1)^r \Theta x_{n+1} s_{n, r}.$$
Noting that
$$s_{n+1, r} = s_{n, r} + x_{n+1} s_{n, r-1},$$
we find
$$\left(1 - x_1\right)\left(1 - x_2\right) \dots \left(1 - x_{n+1}\right) = 1 - s_{n+1, 1} + s_{n+1, 2} - \dots + (-1)^r \Theta s_{n, r} - x_{n+1} + x_{n+1} s_{n, 1} - \dots + (-1)^r x_{n+1} \times s_{n, r-1} + (-1)^r \Theta x_{n+1} s_{n, r}.$$
The quantity in parentheses is evidently positive and does not exceed, which was to be proved.
In particular, from formula (6) with $x_1 = x_2 = \dots = x_n = x$ and $r = 1$ it follows that $(1 - x)^n > 1 - nx,$
since in this case $s_{n, 1} = nx$. Let us now use formulas

⟦folio 49⟧

---
running_head:
folio:
---

(6) and (7) to analyze the sequence $a_n = \left(1 + \frac{1}{n}\right)^n$. From formula (7) with $x = \frac{1}{n^2}$ it follows that
$$\left(1 - \frac{1}{n^2}\right)^n > 1 - \frac{1}{n}, \text{ i.e.}$$
$$\left(1 + \frac{1}{n}\right)^n > \left(1 - \frac{1}{n}\right)^{1-n}.$$
Noting further that
$$\left(1 - \frac{1}{n}\right)^{1-n} = \left(\frac{n}{n-1}\right)^{n-1} =$
$$= \left(1 + \frac{1}{n-1}\right)^{n-1},$$
(8)
получаем
$$a_n = \left(1 + \frac{1}{n}\right)^n > \left(1 + \frac{1}{n-1}\right)^{n-1} = a_{n-1}.$$
Стою быть, последовательность $\{a_n\}$ монотно возвращает. Но по той же формуле (6)
$$\left(1 - x\right)^n > 1 - \frac{n}{1}x +$
$$+ \frac{n(n-1)}{1 \cdot 2}x^2 - \frac{n(n-1)(n-2)}{1 \cdot 2 \cdot 3}x^3$$
и, в частности, при $x = \frac{1}{n}$
$$\left(1 - \frac{1}{n}\right)^n > \frac{n^2-1}{3n^2} =$
$$= \frac{1}{3}\left(1 - \frac{1}{n}\right)\left(1 + \frac{1}{n}\right) > \frac{1}{3}\left(1 - \frac{1}{n}\right).$$
From this, with the help of equality (8), it follows that
$$\left(1 - \frac{1}{n}\right)^{n-1} > \frac{1}{3}, \left(1 + \frac{1}{n-1}\right)^{n-1} < 3.$$
Thus we see that the terms $a_n = \left(1 + \frac{1}{n}\right)^n$, increasing monotonically with $n$, cannot exceed the number 3. Therefore the sequence $a_n = \left(1 + \frac{1}{n}\right)^n$ tends to a finite limit. This limit is denoted by $e$. In courses of mathematical analysis it is proved that the number $e$ is irrational and, moreover, transcendental, that is, it is not a root of any algebraic equation with

integer coefficients. The approximate equality holds
$e \approx 2,718281828459045.$

Problems for independent solution

Compute the following limits:
1. $\lim_{n \to \infty} \frac{n^2 + n + 1}{(n+1)^2}$;
2. $\lim_{n \to \infty} \frac{\sqrt{n^2 + 2}}{n+2}$;
3. $\lim_{n \to \infty} \frac{\sqrt{n^2 + 1} + \sqrt{n}}{4\sqrt{n^3 + n} - n}$;
4. $\lim_{n \to \infty} \left(\frac{1 + 2 + 3 + \dots + n}{n+2} - \frac{n}{2}\right)$;
5. $\lim_{n \to \infty} \frac{1 - 2 + 3 - \dots - 2n}{\sqrt{n^2 + 1}}$;
6. $\lim_{n \to \infty} \frac{1}{n}\left(\left(a + \frac{1}{n}\right)^2 + \left(a + \frac{2}{n}\right)^2 + \dots + \left(a + \frac{n-1}{n}\right)^2\right)$;
7. $\lim_{n \to \infty} \frac{1 \cdot 2 + 2 \cdot 3 + \dots + n(n+1)}{n^3}$;
8. $\lim_{n \to \infty} \left(\sqrt{n^2 + 1} - \sqrt{n^2 - 1}\right)$;
9. $\lim_{n \to \infty} \left(\sqrt{n^2 + n + 1} - \sqrt{n^2 - n + 1}\right)$;
10. $\lim_{n \to \infty} n\left(\sqrt{n^2 + 1} - n\right)$;
11. $\lim_{n \to \infty} \left(n^{\frac{4}{3}} - \left(n^2 - 1\right)^{\frac{2}{3}}\right).$
