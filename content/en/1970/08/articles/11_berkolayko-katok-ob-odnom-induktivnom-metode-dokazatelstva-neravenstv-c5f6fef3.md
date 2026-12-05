---
id: 1970-8-berkolayko-katok-ob-odnom-induktivnom-metode-dokazatelstva-neravenstv-c5f6fef3
issue: kvant_1970_8
year: 1970
number: "8"
title: On One Inductive Method of Proving Inequalities
authors:
  - Берколайко С. Т.
  - Каток С. Б.
rubric: raznoe
page_first: 35
page_last: 38
page_labels: 33-36
tag: 77TL
lang: en
source: kvant_digital
extraction: vision
content_sha256: d1484f86d9c1fe21682d70a39a1995b54ec1af7353117076d5efbeeb0b01188e
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/08/articles/11_berkolayko-katok-ob-odnom-induktivnom-metode-dokazatelstva-neravenstv-c5f6fef3.md
source_content_sha256: 512d5ccbe5abbb84d4e1c50c417c94f8e14a96da353bd4761a584975f5bf03dd
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 33⟧

On One Inductive Method of Proving Inequalities

S. T. Berkolaiko,
S. B. Katok

The theorem on the arithmetic mean and the geometric mean, which asserts that for any positive $x_1, x_2, \dots, x_n$ the inequality

$$\frac{1}{n} (x_1 + x_2 + \dots + x_n) \geq \sqrt{x_1 x_2 \dots x_n},$$

holds, is one of those mathematical facts whose proofs are less well known than their statements. (Other examples of this kind: in arithmetic, the unique factorisation of a number into primes; in geometry, the theorem that the altitudes of a triangle meet at one point.) Yet there are very many different ways of proving this remarkable inequality, including elementary ones (for example, [1] (solution of problem 268) gives 3 elementary proofs, and the beginning of [5] offers 12 different proofs). This note gives one more short proof, by induction, which also works for other similar inequalities.

We must prove that

$$x_1 + \dots + x_n \geq n (x_1 \dots x_n)^{\frac{1}{n}}$$

(1)

for all integers $n \geq 2$ and positive $x_1, \dots, x_n$.

For $n=2$ this inequality looks like this:

$$x_1 + x_2 \geq 2 (x_1 x_2)^{\frac{1}{2}}$$

(2)

and follows at once from the obvious inequality

$$(x_1^{\frac{1}{2}} - x_2^{\frac{1}{2}})^2 \geq 0.$$

Suppose that inequality (1) holds for $n=k$, and let us prove it for $n=k+1$.

For this we consider the following expression:

$$x_1 + x_2 + \dots + x_k + x_{k+1} + (k-1) (x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}.$$

Let us split this sum into two, with $k$ terms each, and estimate each of them by applying inequality (1) for $n=k$:

$$x_1 + x_2 + \dots + x_k \geq k (x_1 \dots x_k)^{\frac{1}{k}},$$

$$x_{k+1} + (k-1) (x_1 \dots x_{k+1})^{\frac{1}{k+1}} \geq k (x_{k+1} x_1^{\frac{k-1}{k+1}} \dots x_{k+1}^{\frac{k-1}{k+1}})^{\frac{1}{k}}.$$

We regard $(k-1) (x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}$ as a sum of $(k-1)$ equal terms $(x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}$.

⟦folio 34⟧

Applying inequality (2) to the right-hand sides of the two inequalities written above, we obtain

$$k \left(x_1 \dots x_k\right)^{\frac{1}{k}} + k \left(x_{k+1} x_1^{\frac{k-1}{k+1}} \dots x_k^{\frac{k-1}{k+1}}\right)^{\frac{1}{k}} \geq 2k \left(x_1 \dots x_{k+1}\right)^{\frac{1}{k+1}},$$

whence

$$x_1 + x_2 + \dots + x_{k+1} \geq (k + 1) \left(x_1 x_2 \dots x_{k+1}\right)^{\frac{1}{k+1}}.$$

To «get a feeling» for this algebraic transformation, let us see how it looks for $n=3$:

$$x_1 + x_2 + x_3 + \left(x_1 x_2 x_2\right)^{\frac{1}{3}} \geq 2 \left(x_1 x_2\right)^{\frac{1}{2}} + 2 \left(x_1^{\frac{1}{3}} x_2^{\frac{1}{3}} x_3^{\frac{4}{3}}\right)^{\frac{1}{2}} \geq$$

$$\geq 2 \cdot 2 \left[ \left(x_1 x_2\right)^{\frac{1}{2}} \left(x_1^{\frac{1}{3}} x_2^{\frac{1}{3}} x_3^{\frac{4}{3}}\right)^{\frac{1}{2}} \right]^{\frac{1}{2}} \geq 4 \left(x_1 x_2 x_3\right)^{\frac{1}{3}},$$

whence $x_1 + x_2 + x_3 \geq 3 \left(x_1 x_2 x_3\right)^{\frac{1}{3}}$. Here inequality (2) was used three times.

In roughly the same way the following inequalities can be proved:

a) $a_1^p + a_2^p + \dots + a_n^p \geq n \left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^p$,

where $n$ and $p$ are natural numbers, $a_i > 0$ ($i = 1, 2, \dots, n$);

b) $\sin \alpha_1 + \sin \alpha_2 + \dots + \sin \alpha_n \leq n \sin \left(\frac{\alpha_1 + \alpha_2 + \dots + \alpha_n}{n}\right)$,

where $0 < \alpha_i < \frac{\pi}{2}$ ($i = 1, 2, \dots, n$);

c) $\sin \alpha_1 \sin \alpha_2 \dots \sin \alpha_n \leq \sin^n \left(\frac{\alpha_1 + \alpha_2 + \dots + \alpha_n}{n}\right)$,

where $0 < \alpha_i < \frac{\pi}{2}$ ($i = 1, 2, \dots, n$);

d) $\frac{1}{a_1^p} + \frac{1}{a_2^p} + \dots + \frac{1}{a_n^p} \geq \frac{n}{\left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^p}$,

where $p$ and $n$ are natural numbers, $a_i > 0$ ($i = 1, 2, \dots, n$);

e) $(a_1 + b_1) (a_2 + b_2) \dots (a_n + b_n) \geq \left(\sqrt[n]{a_1 a_2 \dots a_n} + \sqrt[n]{b_1 b_2 \dots b_n}\right)^n$,

where $a_i > 0, b_i > 0$ ($i = 1, 2, \dots, n$).

⟦folio 35⟧

---
running_head:
folio:
---

The method of proof given above is convenient in that it allows us to prove all of these inequalities (and many similar to them) at once, that is, to prove a theorem from which all these inequalities follow as particular cases. We now turn to the statement of this general theorem.

Let us call a function $f$ defined on a segment $[a, b]$ of the number axis convex upward (Fig. 1) if for any $x_1, x_2$ of this segment

$$\frac{f(x_1) + f(x_2)}{2} \leqslant f\left(\frac{x_1 + x_2}{2}\right).$$

Geometrically this means that if any two points of the graph are joined by a chord, the midpoint of this chord will lie below the graph.

In the same way one defines the property of a function being convex downward (Fig. 2), the difference being that inequality (3) is replaced by the opposite one:

$$\frac{f(x_1) + f(x_2)}{2} \geqslant f\left(\frac{x_1 + x_2}{2}\right).$$

For example, the function $f(x) = x^2$, familiar to you, is convex downward on the whole axis; inequality (4) for it looks like this:

$$\frac{x_1^2 + x_2^2}{2} \geqslant \left(\frac{x_1 + x_2}{2}\right)^2.$$

Check that it holds for all $x_1, x_2$.

Theorem. If a function $f(x)$ defined on a segment $[a, b]$ is convex upward, then

$$\frac{f(x_1) + \dots + f(x_n)}{n} \leqslant f\left(\frac{x_1 + \dots + x_n}{n}\right).$$

for any points $x_1, \dots, x_n$ lying on the segment $[a, b]$.

We shall carry out the proof by induction. Note that for $n=2$ the statement of the theorem simply repeats our definition of a convex function. It remains, then, to prove inequality (5) for $n=k+1$, assuming that it has already been proved for $n=k$. Then

$$f(x_1) + \dots + f(x_k) + f(x_{k+1}) + (k-1)f\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right) = [f(x_1) + \dots + f(x_k)] + \left[ f(x_{k+1}) + (k-1)f\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right) \right] \leqslant kf\left(\frac{x_1 + \dots + x_k}{k}\right) + kf\left(\frac{x_{k+1}}{k} + \frac{(x_1 + \dots + x_{k+1})(k-1)}{(k+1)k}\right) \leqslant 2kf\left(\frac{1}{2}\left(\frac{x_1 + \dots + x_{k+1}}{k}\right) + \frac{(x_1 + \dots + x_{k+1})(k-1)}{(k+1)k}\right) = 2kf\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right),$$

whence we obtain the required inequality for $n=k+1$. Here we applied inequality (5) twice for $n=k$ and once inequality (5) for $n=2$, that is, we used the definition of convexity.

You have, of course, noticed that this proof is very similar to the proof of the theorem on the arithmetic and geometric means given above.

To prove inequalities a)–e) with the help of this theorem, one must devise for each of them a function such that inequality (5) applied to this function coincides with the inequality to be proved or is obtained from it by a simple transformation. After that it only remains to check that the conditions of the theorem hold, that is, to prove the convexity of the function found on the corresponding segment (finite or infinite), in other

⟦folio 36⟧

words, to prove the required inequality only for $n=2$.

And if one proves the upward convexity of the function $\lg x$ (which comes down to proving inequality (2)), then from our theorem, as one of its particular cases, we get the theorem on the arithmetic and geometric means:

$$\lg \left( \frac{x_1 + \ldots + x_n}{n} \right) \leq \frac{\lg x_1 + \ldots + \lg x_n}{n},$$

that is,

$$\lg \left( \frac{x_1 + \ldots + x_n}{n} \right) \leq \lg \left( x_1 \ldots x_n \right)^{\frac{1}{n}}, \quad \frac{1}{n} \left( x_1 + \ldots + x_n \right) \leq \left( x_1 \ldots x_n \right)^{\frac{1}{n}}.$$

In conclusion we give a list of books in which other proofs of the theorem on the arithmetic and geometric means can be found.

[1] D. O. Shklyarsky, N. N. Chentsov, I. M. Yaglom, Selected Problems and Theorems of Elementary Mathematics, part I, Moscow, «Nauka», 1965.

Note the first of the three proofs given in this book («By reverse induction»).

[2] Kretschmar, Problem Book in Algebra. Moscow, «Nauka», 1968.

[3] E. Beckenbach and R. Bellman, Introduction to Inequalities, Moscow, «Mir», 1965.

[4] G. H. Hardy, J. E. Littlewood, G. Pólya, Inequalities, IL, 1948.

[5] E. Beckenbach and R. Bellman, Inequalities, Moscow, «Mir», 1965.

Exercises

1. What inequality results if the theorem is applied to the function $y=x^2$? Try to prove this inequality directly.

2. Derive inequalities a)–e) from the general theorem. The convexity of which functions must be proved for this?

3. Devise several more examples of convex functions and write down the inequality that results from the theorem when applied to these functions.

4. The function $f$ is defined on the segment $[a, b]$ and has an inverse**) function $g$. Prove that if $f$ is convex upward, then $g$ is convex downward, and conversely.

5. The function $f(x)$, defined on the segment $[a, b]$, is convex upward. Prove that for any points $x_1, \ldots, x_n$ lying on the segment $[a, b]$ and any positive $a_1, \ldots, a_n$ the inequality

$$\frac{a_1 f(x_1) + \ldots + a_n f(x_n)}{a_1 + \ldots + a_n} \leq f\left(\frac{(a_1 x_1 + \ldots + a_n x_n)}{a_1 + \ldots + a_n}\right).$$

holds. (Note that this problem is a generalisation of the theorem proved earlier, which is obtained when $a_1=a_2=\ldots=a_n=1$.)

Hint. To solve this problem one can use the same device that we use in the proof of the theorem.

*) One may take the logarithm to any base greater than one.
**) See «Kvant», No. 1, p. 22.
