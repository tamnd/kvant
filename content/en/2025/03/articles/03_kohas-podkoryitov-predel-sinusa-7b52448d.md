---
id: 2025-3-kohas-podkoryitov-predel-sinusa-7b52448d
issue: kvant_2025_3
year: 2025
number: "3"
title: The Limit of the Sine
authors:
  - Кохась К. П.
  - Подкорытов А.
rubric: osnovnye-stati
page_first: 13
page_last: 19
page_labels: 13, 15, 17
lang: en
source: kvant_digital
extraction: vision
content_sha256: 090c2480d8b9488cdc012796e4e655dfb25da90a75be486767d1986b17d482c5
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/03/articles/03_kohas-podkoryitov-predel-sinusa-7b52448d.md
source_content_sha256: 841ab2510a0f9cee0498826b54f0463507765bcdf1ecc265e9350b0969bed0d4
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

K. KOKHAS, A. PODKORYTOV

WE ASSUME THE READER IS ACQUAINTED
with the number $\pi$ and with the
notion of the limit of a sequence.
We are interested in the question: is there some $x > 0$ for which the limit $\lim_{n \to +\infty} \sin(x^n)$ exists?
We are sure the readers will say at once what
this limit equals if $x \in (0;1]$. Here we
discuss the case $x > 1$.

Let us begin with a well-known and
simple topic.

Question 1. Does the sequence
$\{\sin n\}$ have a limit as $n \to +\infty$?

The answer is plain: it does not. But even the proof
of this fact is not quite obvious. Let us work it out.

Theorem 1. The sequence $\{\sin n\}$
has no limit.

Proof. We shall rely only on the definition of the sine and the definition of
the limit. Draw in the coordinate plane a circle of unit radius with
its centre at the origin and mark on
it the point $S$ with coordinates $(1;0)$. Let $\varphi$ be an
arbitrary positive angle (for
us the main cases are $\varphi = 1, 2, 3, \dots$).
Lay off along the circle counter-
$y$
$2$
$\sin 1$
$3$
$\sin 3$
$\cos 1$
$6$
$\sin 4$
$5$

Fig. 1. The definition of sine and cosine
clockwise an arc $ST$ of length $\varphi$ (Fig. 1), so
that the coordinates of the point $T$ are $(\sin \varphi, \cos \varphi)$.

DOI: https://doi.org/10.4213/kvant20250302

The points of the circle are naturally specified by the same coordinate $\varphi$, $\varphi \in [0;2\pi]$. Divide our circle into three parts
(Fig. 2): the Arctic $\frac{\pi}{4} \leq \varphi \leq \frac{3\pi}{4}$, the Antarctic $\frac{5\pi}{4} \leq \varphi \leq \frac{7\pi}{4}$ and the Tropics (this part of the circle
consists of two arcs). Note that
the lengths of the polar arcs, the Arctic and
the Antarctic, are equal to $\frac{\pi}{2}$. For our purposes
all that matters is that they are greater than 1.

We shall construct on the circle arcs of length 1, 2, 3, …, laying them off from the point $S$,
and denote the endpoints of these arcs by the same
natural numbers (see Fig. 1). Increasing $n$, we pass from the point $n$ to
the point $n + 1$, moving along the circle
by 1 counterclockwise. Taking
such steps, we make more and more
turns about the centre of the circle,
and on each turn at least one
integer point falls on the Arctic arc and at least one on the Antarctic arc.
For such points the value of sin $n$ is either greater
than $\sin \frac{\pi}{4} = \frac{\sqrt{2}}{2} \approx 0,7$, or less than $-\frac{\sqrt{2}}{2}$.

Now it is easy to see that a sequence with this property cannot
have a limit. Indeed, suppose

⟦folio 13⟧

---
running_head:
folio:
---

this arc contains, after which we are interested in what part of the last, not yet complete, turn the end of this arc has made. These operations are absolutely analogous to division with remainder, only we divide by a non-integer number (and what a non-integer, $2\pi$). In carrying out these operations we shall use number-theoretic notation, for example, $(6 \mod 2\pi) \approx -0,28$, $(132 \mod 2\pi) \approx 0,0531$, and so on.

So the sequence of points $\{n\}$ is dense everywhere on the unit circle, the sequence $\{n \mod 2\pi\}$ is dense everywhere on the segment $[0;2\pi]$, and the sequence $\{\sin n\}$ is dense everywhere on the segment $[-1;1]$.

We suggest that the reader check himself and explain why the sequences $\{\sin \sqrt{n}\}, \{\sin \left(n + \frac{1}{n}\right)\}, \{\sin \ln n\}$ have no limits.

Now let us take up a trickier problem and thin out the sequence of all indices considerably.

Question 2. Does the sequence $\{\sin \left(n^2\right)\}$ have a limit?

Again the answer is negative. First we shall convince ourselves of this "by hand", following the same idea as in the proof of Theorem 1. Later (see Theorem 4 and its corollary) obtaining results of this kind will be automated.

Theorem 2. The sequence $\{\sin \left(n^2\right)\}$ has no limit.

Proof. We shall follow the position of the points $n^2$ on the circle or, if you like, the points $x_n = n^2 \mod 2\pi$. Since

$$\left(n + 1\right)^2 = n^2 + 2n + 1,$$
$$\left(n + 2\right)^2 = \left(n + 1\right)^2 + 2n + 3,$$

the point $x_{n+1}$ is obtained by rotating the point $x_n$ through the angle $\varphi = (2n + 1) \mod 2\pi$, and the point $x_{n+2}$ by rotating the point $x_{n+1}$ through the angle $\varphi + 2 = (2n + 3) \mod 2\pi$. Using the Observation, we can always choose an arbitrarily large index $n$ for which the number $2n + 1$ lies on the arc $2\left[\frac{\pi}{6}; \frac{\pi}{3}\right]$

Fig. 4. Choosing $n$. The red chord subtends an arc of size $\varphi = (2n + 1) \mod 2\pi$, the blue one an arc of size $\varphi + 2 = (2n + 3) \mod 2\pi$ of our circle (Fig. 4). Then the point $x_{n+1}$ is obtained by rotating the point $x_n$ through the angle $\varphi \in \left[\frac{\pi}{6}; \frac{\pi}{3}\right]$, and $x_{n+2}$ is obtained by rotating $x_{n+1}$ through the angle $\varphi + 2 \in \left[\frac{\pi}{6} + 2; \frac{\pi}{3} + 2\right] \approx \left[\frac{5}{2}; 3\right]$. If we now go along the circle counterclockwise from the point $x_{n+2}$ towards the point $x_n$, we shall have to traverse an arc of length at least $2\pi - \varphi - (\varphi + 2) > 2\pi - \frac{\pi}{3} - \left(\frac{\pi}{3} + 2\right) > 2$ (in Figure 5 this arc is marked in green).

Fig. 5. The triangle $x_n x_{n+1} x_{n+2}$ is always sufficiently wide, since its sides subtend arcs of length at least $\pi/6$.

Arguing by contradiction, suppose that the limit $\lim_{n \to +\infty} \sin \left(n^2\right)$ exists and equals $l$. Let us use the definition of the limit: for $\varepsilon = \frac{1}{10}$ there is an index $N$,

$^2$ A little puzzle for the reader. We have learned to find on the given arc a point corresponding to a number divisible by 6. But how are we to find a point corresponding to an odd number?

⟦folio none⟧

---
running_head:
folio:
---

Fig. 6. The sine falls in a neighbourhood of the point $a$. The horizontal dashed lines are drawn at height $a \pm 1/10$

beyond which, i.e. for $n > N$, the inequality $\left| \sin \left( n^2 \right) - l \right| < \frac{1}{10}$ holds. Put simply, for all large $n$ the numbers $x_n = n^2$, $x_{n+1} = (n+1)^2$ and $x_{n+2} = (n+2)^2$ must lie somewhere on the marked arcs (Fig. 6). But for the values of $n$ that we discussed in connection with Figure 5 this is impossible, since the triangle $x_n x_{n+1} x_{n+2}$ cannot be arbitrarily narrow. Contradiction. The theorem is proved.

It is common for a sequence to have no limit and yet behave quite simply. This is so, in particular, if it is "glued" together from several sequences with different limits. For example, $x_n = (-1)^n$. For this sequence $\lim_{k \to +\infty} x_{2k} = 1$ if we consider only even $n$, and $\lim_{k \to +\infty} x_{2k+1} = -1$ if we consider only odd $n$. In the general case we adopt the following definition.

Definition. Let a sequence $\{x_n\}$ be given. Choose an arbitrary increasing sequence of natural numbers $n_1 < n_2 < n_3 < \ldots$ and consider the terms of the sequence with the chosen indices:

$$x_{n_1}, x_{n_2}, x_{n_3}, \ldots$$

We obtain a subsequence of the sequence $x_n$. It can be regarded as a sequence in its own right, whose first term is $x_{n_1}$, whose second is $x_{n_2}$, and so on. This new sequence is denoted thus: $\{x_n\}$. If it has a limit, $\lim_{k \to +\infty} x_n = l$, then the number $l$ is called a partial limit of the sequence $x_n$.

It is easy to see that if a sequence $\{x_n\}$ has a finite set of partial limits $L = \{l_1, l_2, \ldots, l_m\}$, then it has a property similar to the definition of a limit. Namely, for any $\varepsilon > 0$ there is an index $N$ such that for every $n > N$ at least one of the inequalities holds:

$$|x_n - l_1| < \varepsilon, \ldots, |x_n - l_m| < \varepsilon$$

(for small $\varepsilon$ only one of them holds).

Such a sequence can also be split into $m$ subsequences, each of which tends to its own limit. In other words, the terms of such a sequence can be written in the form

$$x_n = \varphi_n + \varepsilon_n, \text{ where } \varphi_n \in L, \varepsilon_n \rightarrow 0.$$

The existence of a limit of a sequence is a very strong property. An arbitrary real sequence, even a bounded one, by no means necessarily has a limit. It is all the more noteworthy that, by the Bolzano–Weierstrass theorem, proved in a standard course of mathematical analysis, every bounded real sequence has at least one partial limit. On the other hand, the set of partial limits may well turn out to be infinite. For example, the reader can prove the following theorem.

**Theorem 3.** If $A$ and $B$ are real numbers $u$ and the ratio $\frac{A}{\pi}$ is irrational, then the sequence $\{\sin (An + B)\}$ is dense everywhere on the segment $[-1;1]$.

In particular, any number of the segment $[-1;1]$ is a partial limit of the sequence $\{\sin n\}$.

Note, by the way, that in studying partial limits of a sequence of the form $\{\sin x_n\}$ the presence of the sine in the formula is not very essential; everything depends on the properties of the sequence $\{x_n \mod 2\pi\}$.

⟦folio 15⟧

---
running_head:
folio:
---

Each partial limit $l$ of the sequence $\{\sin x_n\}$ corresponds to one or two partial limits of the sequence $\{x_n \mod 2\pi\}$: these are arcsin $l$ and $\pi - \arcsin l$ (both of these numbers may turn out to be partial limits, or only one). So if we understand the behaviour of the sequence $\{x_n \mod 2\pi\}$, we shall somehow manage to pass to the sine.

Let us give one more example of the use of partial limits.

**Theorem 4. Let $p(x) = \alpha x^k + \beta x^{k-1} + \dots$ be a polynomial whose leading coefficient $\alpha$ is incommensurable with the number $\pi$ (the ratio $\frac{\alpha}{\pi}$ is irrational). Then the sequence $\{p(n) \mod 2\pi\}$ has infinitely many partial limits.

**Proof.** Suppose the contrary: the sequence $\{p(n) \mod 2\pi\}$ has only a finite number of partial limits; denote it $m$, $m \in \mathbb{N}$. Then the sequence $\{\tilde{p}(n) \mod 2\pi\}$, where $\tilde{p}(x) = p(x) - p(x-1)$, has at most $m^2$ partial limits (all that matters to us is that their number is finite). Moreover, the polynomial $\tilde{p}(x)$ has degree 1 less than $p(x)$, and its leading coefficient is still incommensurable with $\pi$. Repeating this argument several times, we arrive at the sequence $\{An + B \mod 2\pi\}$, which has only a finite number of partial limits, although the fraction $\frac{A}{\pi}$ is irrational. But, as we know from Theorem 3, this is impossible. The theorem is proved.

**Corollary.** For any non-constant polynomial $p(n)$ with integer coefficients the sequences $\{p(n) \mod 2\pi\}$ and $\{\sin p(n)\}$ have infinitely many partial limits.

**Question 3.** For which $x > 1$ does the sequence $\{\sin(x^n)\}$ have a limit?

Alas, we shall not be able to answer this question; we shall only share some remarks. As a first step we again get rid of the sine and consider the sequence $\{x^n \mod 2\pi\}$.

In 1935 Y. Koksma proved (see [2]) that for almost all $x > 1$ the sequence $\{x^n \mod 2\pi\}$ is always dense in $[0; 2\pi]$.

Therefore $x^n$ is close to the points of this interval infinitely many times. The words "almost all" are a term; without going into its meaning, let us say that Koksma's result does not exclude the existence of such $x$ for which the sequence $\{x^n \mod 2\pi\}$ nevertheless has a limit (but such $x$ are very rare).

We shall prove, however, that for rational $x > 1$ the sequence $\{x^n \mod 2\pi\}$, and with it $\{\sin(x^n)\}$, has no limit. This is justified by the following theorem [1, problem I.3.8 g].

**Theorem 5. For every rational $Q > 1$ the set of partial limits of the sequence $\{Q^n \mod 2\pi\}$ is infinite.

**Proof.** Arguing by contradiction, suppose that the set of partial limits of the sequence $\{Q^n \mod 2\pi\}$ is finite. Then

$$Q^n = 2\pi k_n + \varphi_n + \varepsilon_n,$$

(1)

where $k_n \in \mathbb{N}$, $\varepsilon_n \rightarrow 0$, and $\varphi_n$ is one of the partial limits of the sequence $\{Q^n \mod 2\pi\}$. Since

$$Q^{n+1} = 2\pi k_{n+1} + \varphi_{n+1} + \varepsilon_{n+1},$$

it is clear that

$$0 = 2\pi(Qk_n - k_{n+1}) + (Q\varphi_n - \varphi_{n+1}) + (Q\varepsilon_n - \varepsilon_{n+1}).$$

Writing the number $Q$ as a fraction $Q = \frac{p}{q}$, where $p, q \in \mathbb{N}$, $p > q$, we obtain for all $n$ the equalities

$$0 = 2\pi(pk_n - qk_{n+1}) + (p\varphi_n - q\varphi_{n+1}) + (p\varepsilon_n - q\varepsilon_{n+1}).$$

Let us denote the expressions in parentheses for brevity: put $K_n = pk_n - qk_{n+1}$, some integer, $\psi_n = p\varphi_n - q\varphi_{n+1}$, a quantity taking only a finite number of values, and finally let $\delta_n = p\varepsilon_n - q\varepsilon_{n+1}$. Obviously, $\delta_n \rightarrow 0$ as $n \rightarrow +\infty$. In this notation the last equalities are written in the form

$$0 = 2\pi K_n + \psi_n + \delta_n \quad (n \in \mathbb{N}).$$

⟦folio 17⟧

---
running_head:
folio:
---

(the trick used here we shall apply further on in estimating the difference of powers). So the interval $[a^2; b^2]$ contains an interval of the form $[2\pi m_1 + p; 2\pi m_1 + q]$, where $m_1 \in \mathbb{N}$. Let $[a_1; b_1] \subset [a; b]$ be an interval such that
$$a_1^2 = 2\pi m_1 + p \text{ and } b_1^2 = 2\pi m_1 + q.$$
Clearly $(y^2 \bmod 2\pi) \in [p; q]$ for all $y \in [a_1; b_1]$. From inequality (4) it follows that the length of the interval $[a_1^3; b_1^3]$ is at least $2\pi$:
$$b_1^3 - a_1^3 \geq a_1 \left(b_1^2 - a_1^2\right) = a_1 (q - p) \geq 2\pi.$$
Hence, for some $m_2 \in \mathbb{N}$ the interval $[a_1^3; b_1^3]$ contains an interval of the form $[2\pi m_2 + p; 2\pi m_2 + q]$. Let $[a_2; b_2] \subset [a_1; b_1]$ be an interval such that
$$a_2^3 = 2\pi m_2 + p, \quad b_2^3 = 2\pi m_2 + q.$$
Clearly $(y^3 \bmod 2\pi) \in [p; q]$ for all $y \in [a_2; b_2]$. By inequality (2) the length of the interval $[a_2^4; b_2^4]$ is at least $2\pi$:
$$b_2^4 - a_2^4 \geq a_2 \left(b_2^3 - a_2^3\right) \geq \geq a_2 (q - p) \geq a (q - p) \geq 2\pi.$$
Continuing the construction by induction, we obtain a sequence of nested intervals $\{[a_k; b_k]\}$. The required point is taken from their intersection. The theorem is proved.
This theorem is disappointing, how shall we put it, in its non-constructiveness. The required number exists, but is given by a complicated construction. Just try to exhibit it!
Let us try. But we should weaken the problem: let us get rid of the number $\pi$. Division with remainder by $2\pi$ is, after all, an exotic operation. It is much simpler to take the remainder on... 1! Yes, yes, this is the well-known operation $\deltaробная чась числа$. To cover at the same time the case of other segments, one considers a more general question, on the behaviour of the sequence $\{ \xi x^n \bmod 1 \}$ with a fixed coefficient $\xi$. For example, if you learned something about such a sequence for $\xi = \frac{1}{2\pi}$, then you would at once predict this result for the sequence $\{ x^n \bmod 2\pi \}$ as well. But we shall not go in this direction; from now on $\xi = 1$ throughout.

Let us exhibit a number $R$ for which the partial limits of the sequence $\{ R^n \bmod 1 \}$ fill the whole segment [0;1]. This will serve at once as an illustration of Theorem 6 (more precisely, of its analogue for $\xi = 1$ and only for the interval $[p; q] = [0; 1]$), and of Koksma's result. This example itself is contained in the 1941 paper [3] by T. Vijayaraghavan.

**Theorem 7. Let $R$ be the largest positive root of the polynomial**

$$P(x) = x^4 - x^3 - x^2 - x + 1.$$
Then the sequence $\{ R^n \bmod 1 \}$ is dense in [0;1].

**Proof.** The polynomial is reciprocal, i.e. it has the property $P(x) = x^4 P\left(\frac{1}{x}\right)$.

Hence it is easy to factor it:

$$P(x) = \left( x^2 - \frac{\sqrt{13} + 1}{2} x + 1 \right) \left( x^2 + \frac{\sqrt{13} - 1}{2} x + 1 \right).$$

The quadratic trinomial in the first parentheses has real roots $x_1 = R \approx 1,722$ and $x_2 = \frac{1}{R} \approx 0,58$. The quadratic trinomial in the second parentheses has two complex roots $x_3$ and $x_4$. They are a pair of complex conjugate numbers (since the polynomial is real) and moreover $x_3 = 1/x_4$ (since the polynomial is reciprocal). Hence the roots $x_3$ and $x_4$ have modulus 1 and can be written in the form

$$x_3 = \cos \varphi + i \sin \varphi \text{ and } x_4 = \cos \varphi - i \sin \varphi.$$

Let us check that the angle $\varphi$ is incommensurable with $\pi$. Indeed, suppose that $\varphi = \frac{k}{m} \cdot \pi$. Then the numbers $x_3$ and $x_4$ are roots of the polynomial $G(x) = x^{2m} - 1$, while $x_1$ and $x_2$ are not roots of $G(x)$, since $|x_1|, |x_2| \neq 1$. This means that the greatest common divisor of the polynomials $P(x)$ and $G(x)$ is the quadratic trinomial $x^2 + \frac{\sqrt{13} - 1}{2} x + 1$. But this cannot
