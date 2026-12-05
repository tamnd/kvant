---
id: 2025-9-kirichenko-timorin-metod-nyutona-46af7234
issue: kvant_2025_9
year: 2025
number: "9"
title: Newton's Method
authors:
  - Кириченко В. А.
  - Тиморин В. А.
rubric: osnovnye-stati
page_first: 13
page_last: 22
page_labels: 12, 13, 14, 15, 16, 17, 18, 20
lang: en
source: kvant_digital
extraction: vision
content_sha256: 52eaba4a6c6c409f042413bd7d2bcb958c9c7f59e7936f5349e43981b6cd792a
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/09/articles/04_kirichenko-timorin-metod-nyutona-46af7234.md
source_content_sha256: f8ff2d20259e90d9c3d3118788eb5f76eed259d6dced968f00c87ae59b024001
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

V. KIRICHENKO, V. TIMORIN

Now he was studying the extraction of the square root of two. He had never seen anything like it, and it delighted and troubled him at the same time. "This... this is amazing," he muttered. The procedure was striking both for its effectiveness and its simplicity. Aristomachus started from a plausible fraction that approximated the root of two: 7/5. Then he turned the fraction over, making it its reciprocal (5/7), and multiplied by two (10/7). The resulting fraction was another approximation to the root; Aristomachus supposed that the best result would be the midpoint between the two approximations, and he found it. Having obtained the result, he repeated the process. The method is simple: double the reciprocal fraction and take the midpoint. The result is astonishing.

Marc Chicot. Kill Pythagoras

How to compute the number $\sqrt{2}$ to ten decimal places without a calculator

Aristomachus is a legendary pupil of Pythagoras; he is credited with the discovery that the square root of two is an irrational number. In the terms of ancient Greek mathematics, his result was closer to geometry than to algebra. He discovered that the diagonal of a square and its side are incommensurable. This unfortunate discovery put an end to Pythagoras's original idea that the world is ruled by natural numbers. For such an overthrow of the foundations, according to legend, his fellow Pythagoreans subjected Aristomachus to lynching. The plot received an unexpected interpretation in Marc Chicot's recent historical detective novel "Kill Pythagoras". Be sure to read it after you turn 18. Here, however, we are talking not about irrationality, but about how to compute the number $\sqrt{2}$ quickly and with very high accuracy. The epigraph is precisely about this.

Let us begin with the most obvious estimates from above and below: $1 < \sqrt{2} < 2$. Aristomachus in Marc Chicot's novel started with 7/5, but this is not the most obvious approximation: to obtain it one already has to compute something. The main idea is as follows: if two approximations have already been obtained, one from above and one from below, then we can take their midpoint and hope that this gives a better approximation. In other words, if $a < \sqrt{2} < b$, then the next approximation will be $\frac{a+b}{2}$. This next approximation, let us denote it by $c$, approximates the root from one side (either from above or from below), but then $2/c$ is an approximation from the opposite side. Thus, if we started with a pair of numbers $\{a, b\}$ approximating $\sqrt{2}$ from both sides, then the next pair can be taken to be $\left\{\frac{a+b}{2}, \frac{4}{a+b}\right\}$, and this new approximation is, generally speaking, better than the old one. For example, if initially $ab = 2$, then we replace the numbers $a$ and $b$ by their arithmetic mean and harmonic mean: both means lie on the segment $[a;b]$, and so we get a smaller segment $[a';b']$ that still contains the desired root. Moreover, the relation $ab = 2$ is preserved, so the process can be iterated, that is, the same process can be repeated until the quality of the approximation becomes satisfactory.

⟦folio 12⟧

---
running_head:
folio:
---

$$a_1 = 1, b_1 = 2,$$
$$a_{n+1} = \frac{a_n + b_n}{2}, b_{n+1} = \frac{4}{a_n + b_n}.$$

It is not hard to compute the values of $a_n, b_n$ for the first few $n$. This can even be done by hand, without a calculator. Let us write the results of the computation as a table:

| $n$ | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $a_n$ | 1 | 3/2 | 17/12 | 577/408 | 665857/470832 |
| $b_n$ | 2 | 4/3 | 24/17 | 816/577 | 941664/665857 |

The estimate of the accuracy of the approximations obtained rests on the fact that the root always lies between $a_n$ and $b_n$, so the error is bounded above by the distance between $a_n$ and $b_n$. From these considerations we find that the fourth approximation already gives five correct decimal places, and in the fifth approximation all of them agree. In general, one can show that the convergence is extremely fast. The number of correct decimal places, roughly speaking, doubles at each step.

Note that by definition $b_n = 2/a_n$, and therefore it suffices to consider one sequence $a_n$. This sequence can be given by the recurrence relation

$$a_1 = 1, a_{n+1} = \frac{a_n}{2} + \frac{1}{a_n}.$$

Let us now discuss a more general method of finding successive approximations to solutions of various equations, of which the one just written down is a special case. The method belongs to Isaac Newton and bears his name: Newton's method.

Suppose we want to find a solution $x_0$ of the equation $f(x) = 0$, and suppose we have an initial approximation $x_1$ to the desired root $x_0$. Generally speaking, the method works only if we have guessed the initial approximation well enough. If the function $f$ is differentiable, then near the point $x_1$ the value $f(x)$ can be written as

$$f(x) = f(x_1) + f'(x_1)(x - x_1) + \ldots,$$

where $f'(x_1)$ is the derivative at the point $x_1$, and the dots denote terms that are small compared with $x - x_1$.

Consider the linear function of $x$

$$g(x) = f(x_1) + f'(x_1)(x - x_1).$$

In a course of calculus it is proved that this function approximates the function $f$ in a neighbourhood of the point $x_1$ better than all other linear functions. The coefficients $f(x_1), f'(x_1)$ of this function are numbers that depend on $x_1$ but do not depend on $x$. The derivative $f'(x_1)$ is thus the slope of the best linear approximation.

The idea of Newton's method is simple, like everything ingenious. The function $f$ may be very complicated, so complicated that it is not even clear how to approach an explicit solution of the equation. On the other hand, any linear equation is easy to solve explicitly, and the function $f$ can be replaced, with some accuracy, by its linear approximation. For example, if the next approximation $x_n$ has already been obtained at the $n$-th step, then at the following step one should replace the nonlinear equation $f(x) = 0$ by the linear equation

$$f(x_n) + f'(x_n)(x - x_n) = 0.$$

The latter turns out to be close enough to the former if $x_n$ is close to $x_0$. We denote the solution of the linear equation by $x_{n+1}$ and continue the process on the same scheme. We obtain a sequence $x_n$ satisfying the recurrence relation

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}.$$

Denote by $N_f$ the function defined by the formula

$$N_f(z) = z - \frac{f(z)}{f'(z)}.$$

This function depends on $f$, which is reflected in the notation; it is called the `Newton map` for $f$. Finding approximations to a root of the equation $f(x) = 0$ by Newton's method thus reduces to repeated application of one and the same operation

$$z \mapsto N_f(z).$$

If the function $f$ is given by a simple formula, then $N_f$ is not too complicated either. Say,

⟦folio 13⟧

---
running_head:
folio:
---

if $f$ is a polynomial, then $N_f$ is a rational function, that is, a ratio of two polynomials. For the function $f(x) = x^2 - 2$ one can check that iterating the map $N_f$ gives the same sequence of approximations to the root of two that was discussed above.

Marc Chicot rediscovered Newton's method and, struck by its simplicity, put the idea into the mouths of his characters, the Pythagoreans. Yet he is not entirely far from historical truth. A special case of Newton's method, applied to finding square roots, was known to Heron, who lived in the first or second century AD in Alexandria (a city in Egypt that was then part of the Roman Empire). Heron's formula for the area of a triangle in terms of its sides is the best known today, but far from the only achievement of this mathematician, physicist and engineer. He also invented the steam engine and the mechanism used in soda vending machines: in Alexandria in the second century there were similar machines at the entrance to a temple, and anyone could drop in a coin and receive a small portion of holy water.

However, there is evidence that the method described for approximating square roots goes back even deeper: the ancient Babylonian clay tablet YBC 7289 (between 1800 and 1600 BC) contains the value of $\sqrt{2}$ computed with three sexagesimal places after the point. This value could have been obtained by Newton's method. It is not for nothing that this method of extracting roots was called "Babylonian" even in antiquity.

Why and how the method works

Let us discuss Newton's method in more detail as applied to finding a square root with a given accuracy. Namely, we want to understand how close we come to the desired root in $n$ steps. We will consider the equation with left-hand side $f(x) = x^2 - a$ for an arbitrary real non-negative value $a$. The graph of the function $f(x)$ is a parabola. It crosses the $x$ axis at two points or, if $a = 0$, at one multiple point. Newton's method admits the following geometric description. Start with an arbitrary point $x_1$. Draw the tangent to the graph of the function $f(x)$ at the point $(x_1; f(x_1))$ (Fig. 1). Denote by $x_2$ the point of inter-

Fig. 1. Newton's method for a quadratic equation over the real numbers

section of this tangent with the $x$ axis, and then repeat the same operation with $x_2$ in place of $x_1$. As a result of the iterative process described we obtain a sequence of points $x_1, x_2, \dots, x_n$...

If we started to the right of the desired root, that is, from a point $x_1 > \sqrt{a}$, then the sequence of points $x_n$ decreases monotonically as $n$ grows, which is clear from the geometric description of Newton's method. And if the initial point $x_1$ lay in the interval $(0; \sqrt{a})$, then first we get a point $x_2 > \sqrt{a}$, and then a monotonically decreasing sequence $x_2, x_3, \dots$. Thus in all cases when the initial value $x_1$ is chosen positive, the terms of the sequence $x_n$, starting from the second, lie closer and closer to the desired root. We would like to estimate more precisely the distance from $x_n$ to $\sqrt{a}$. For this purpose consider the sequence $u_n = x_n / \sqrt{a}$. Knowing how the sequence $x_n$ is computed, we can find a recurrence relation for $u_n$. Indeed, the Newton map $N_f(z)$ in this case has the form

$$N_f(z) = z - \frac{z^2 - a}{2z} = \frac{z}{2} + \frac{a}{2z},$$

hence

$$x_{n+1} = \frac{x_n}{2} + \frac{a}{2x_n}.$$

⟦folio 14⟧

---
running_head:
folio:
---

From this we get that $u_{n+1} = u_n/2 + 1/(2u_n)$,
that is, the sequence $u_n$ is obtained by Newton's method for the equation $x^2 - 1 = 0$.
This can, however, be seen without any computation. Apply to the graph of the function $f(x) = x^2 - a$ a uniform compression or stretching in all directions with coefficient $a^{-1/2}$. Under this transformation the graph goes into the graph of the function $f_1(x) = x^2 - 1$, while the geometric description of Newton's method does not change: tangent lines go into tangent lines.

So it suffices to consider Newton's method for $f_1$. From the point of view of obtaining an answer, this is uninteresting: we know anyway what $\sqrt{1}$ equals. But, on the other hand, the character of the convergence of Newton's method for an arbitrary value of the number $a$ does not change if we put $a = 1$.

To write $u_n$ explicitly in terms of $u_1$ we need one more change of variable. Consider the transformation

$$h(u) = \frac{u - 1}{u + 1},$$

which "sends" the roots of the equation $f_1 = 0$ to zero and infinity: $h(1) = 0$, $h(-1) = \infty$. Put $v_n = h(u_n)$; then

$$v_{n+1} = \frac{u_n + u_n^{-1} - 2}{u_n + u_n^{-1} + 2} = \frac{(u_n - 1)^2}{(u_n + 1)^2} = v_n^2.$$

Here in the first equality we used the definition $v_{n+1} = h(u_{n+1})$ and also the recurrence relation for $u_n$; the second equality is obtained by simple identity transformations of the formulas.

We see that $v_n$ satisfies a very simple recurrence relation

$$v_{n+1} = v_n^2.$$

Knowing $v_1$, we can now easily find $v_n$ as a function of $n$, namely, $v_n = v_1^{2n-1}$. Returning to $u_n$ and $x_n$, we obtain the following formulas:

$$u_n = h^{-1} \left( h(u_1)^{2n-1} \right),$$

$$x_n = \sqrt{a} h^{-1} \left( h \left( x_1 / \sqrt{a} \right)^{2n-1} \right).$$

Here $h^{-1}$ denotes the inverse transformation of the transformation $h$, that is, a transformation with the following property: if one applies first $h$ and then $h^{-1}$, or first $h^{-1}$ and then $h$, one gets the identity transformation.

Of course, one can write down the formula for $h^{-1}$ explicitly and obtain an even more explicit expression for $x_n$ (we suggest that the reader do this). However, it is easy to notice without any computation that neither the application of the transformation $h$ nor the application of a uniform compression or stretching has a substantial effect on how fast the successive iterations of Newton's method tend to the limit value. First we formulate an estimate of the character and speed of convergence for $v_n$, and then we transfer this result to the sequence $x_n$.

**Theorem.** If $|v_1| < 1$, then the sequence $v_n$ converges to 0 superexponentially fast, that is, faster than any geometric progression. If $|v_1| > 1$, then the sequence $v_n$ runs off to infinity superexponentially fast. Finally, if $|v_1| = 1$, then the sequence $v_n$ converges neither to zero nor to infinity.

Here is what this theorem gives on passing from $v_n$ to $x_n$.

**Corollary.** If $x_1 > 0$, then the sequence $x_n$ converges to $\sqrt{a}$ superexponentially fast, and if $x_1 < 0$, then the sequence $x_n$ converges to $-\sqrt{a}$ superexponentially fast. Only if $x_1 = 0$ is the sequence $x_n$ undefined (or one can put $x_2 = \infty$, and then all subsequent terms will also be equal to $\infty$).

Note that the only initial point $x_1$ for which one fails to compute the root approximately by Newton's method is the point $x_1 = 0$, that is, the point exactly midway between the two roots. Newton's method started from this point finds itself in the state of Buridan's ass, that is, it is unable to choose which of the two roots to converge to. The convergence of Newton's method, when it takes place, is superex-

⟦folio 15⟧

---
running_head:
folio:
---

ponential. A more careful analysis of the formulas shows that at each step of Newton's method the number of correct decimal places approximately doubles. For example, if the number $v_n$ approximates the number 0 with a hundred digits, that is, $v_n$ is written as "zero, point, a hundred zeros and then, possibly, some other digits", then the number $v_{n+1} = v_n^2$ is written as "zero, point, two hundred zeros, and then, possibly, something else".
The analysis of Newton's method for quadratic equations was carried out by Arthur Cayley, an English mathematician of the nineteenth century. After graduating from Cambridge with distinction, Cayley practised actively as a lawyer for twenty years and only at the age of 42 took an academic post, which cut his salary several times over. Cayley made a substantial contribution to a huge number of areas of mathematics; he wrote more than 400 scientific papers, about half of which fell in the period of his life when work in science had to be combined with legal practice.

A number whose square ends in 987654321

Consider the following problem: find a natural number $k$ such that the last 9 digits of the decimal representation of $k^2$ are 987654321. In this problem one can guess the answer and then justify it from general considerations, but we shall proceed more systematically, and the methods we consider will work not only for this particular set of digits. This is a problem from arithmetic, and it would seem to have no relation to the topic of approximate computations in general, or to Newton's method in particular. However, there is a connection, and a most direct one. One only has to interpret the term "approximation" creatively.

"Approximation" is a word with the same root as "closeness". In the ordinary sense two numbers are close if the beginnings of their decimal representations have many identical digits. We shall need a nonstandard understanding of closeness: two natural numbers are decadically close if the ends of their decimal expansions have many identical digits, that is (which is the same thing), if the difference of the two given numbers is divisible by a high power of ten. The problem posed can then be reformulated as follows: find a natural number $k$ whose square is decadically close to the number $b = 987654321$.

When we tried to find approximately, by means of Newton's method, the roots of the equation $x^2 - a = 0$, we were in fact occupied with the following problem: find a number $x$ whose square is close to $a$ in the ordinary sense. And now we want to find a number $k$ whose square is close to $b$ in the decadic sense. Thus an analogy between the two problems is visible, and we can try to find an analogous solution of the arithmetic problem.

One must begin with some approximation, for example, with a number whose square ends in 1. In our case we can take $k_1 = 1$. Next we shall look for the following approximation $k_2$ so that $k_1 - k_2$ is divisible by 10 and the number $k_2^2$ ends in 21. Write $k_2$ as $k_1 + 10m_1$; then

$$k_2^2 = k_1^2 + 20k_1m_1 + \dots,$$

where the dots denote terms of the next order of smallness (in the decadic sense, of course!) compared with what has already been written. Compare this formula with the expansion

$$f(x) = f(x_1) + f'(x_1)(x - x_1).$$

We want $k_2^2$ to be close to 21, and therefore we require that the equality $k_1^2 + 20k_1m_1 = 21$ hold modulo 100, that is, that the difference between the left and right sides be divisible by 100. In our case it turns out that $20m_1 = 20$ modulo 100, or $m_1 = 1$ modulo 5. For us $m_1 = 1$, for example, will do. So the next approximation is $k_2 = 11$, and the square of this number does indeed end in 21. The analogy of the process described with Newton's method must be evident. The process can be continued: we look for $k_3$ in the form $k_2 + 100m_2$ and require that the equality $k_2^2 + 200k_2m_2 = 321$ hold modulo

⟦folio 16⟧

---
running_head:
folio:
---

1000. Again $m_2 = 1$ will do, and this situation will repeat. After 9 steps we find the approximation $k_9 = 111111111$, whose square ends in $b$. This last statement is easy to justify without Newton's method.

The solution $k = 111111111$, of course, could have been guessed. But here is another solution, obtained by Newton's method: $k = 380642361$. It is based on the fact that as $m_1$ not only 1 but also 6 will do. Unfortunately, and unlike the classical Newton's method, the decadic Newton's method cannot always be continued: even if the first few steps have been carried out, it may happen that the next step cannot be made. The potential impossibility of continuing is connected with the fact that one cannot always divide modulo 10; for example, one cannot divide by 2 and by 5, that is, solve the equation $2x = b$ or $5x = b$ modulo 10. This, in turn, is connected with the fact that 10 is not a prime number. The situation is remedied if instead of decimal expansions one considers expansions in the base of a prime number $p$. By analogy with decadic closeness, one defines $p$-adic closeness; this statement is known as Hensel's lemma.

A few more observations

Let us return to Newton's method over the real numbers, and even specifically to the computation of $\sqrt{2}$. There is one more classical way to compute this number, through continued fractions, that is, as the limit of the sequence

$$x_n = 1 + \frac{1}{2 + \frac{1}{2 + \frac{1}{\ddots + \frac{1}{2}}}}$$

$^1$ More about the $p$-adic distance and $p$-adic numbers can be learned from the article [1]. We also recommend the remarkable book [2].

(on the right-hand side $n$ twos are written), which can equivalently be given by the recurrence relation $x_{n+1} = 1 + \frac{1}{1 + x_n}$ with the initial condition $x_0 = 1$. Why does this sequence converge to $\sqrt{2}$, and how fast? This can be understood by means of the same change of variable $v = \frac{x - \sqrt{2}}{x + \sqrt{2}}$ that was described above. The point of the change is that the roots $x = \pm \sqrt{2}$ are sent to $v = 0, \infty$, and the Newton map is written as $v \mapsto v^2$. The sequence $x_n$ becomes the sequence $v_n$, and the recurrence relation for $x_n$ is rewritten as follows in terms of $v_n$:

$$v_{n+1} = \lambda v_n, \quad v_0 = \lambda, \quad \lambda = \frac{1 - \sqrt{2}}{1 + \sqrt{2}},$$

whence it follows at once that $v_n = \lambda^{n+1}$. The number $\lambda$ is negative and less than one in absolute value. Hence the sequence $v_n$ converges to zero exponentially with alternating signs, from which it follows that $x_n$ tends to $\sqrt{2}$ at an exponential rate, and the quantity $x_n - \sqrt{2}$ constantly changes sign as $n$ increases by one. The Newton map in terms of the variable $v$ acts as squaring, and hence sends $v_n$ to $v_{2n+1}$: indeed, if $v_n = \lambda^{n+1}$, then $v_n^2 = \lambda^{2n+2} = v_{2n+1}$. We can conclude, returning to the variable $x$, that $N_f(x_n) = x_{2n+1}$, that is, the index doubles at each iteration of Newton's method. Note that this conclusion would be harder to obtain by direct computation in the original variable $x$.

Let us now discuss what the speed of convergence of Newton's method may depend on. We may assume without loss of generality that the desired root is at the point 0. Suppose that the function $f$ can be written near zero in the form $f(x) = x^k g(x)$, where $k$ is a positive number and $g$ is a function for which $g(0) \neq 0$. If $f$ is a polynomial or at least a sufficiently many times differentiable

⟦folio 17⟧

---
running_head:
folio:
---

function, then this is always possible,
and $k$ will be an integer; we must discuss,
however, the case of fractional exponents $k$ as well. We shall assume that the derivative of
the function $g$ exists in a neighbourhood of zero,
not counting the point 0 itself, and is continuous in
this punctured neighbourhood. Then the Newton
map can be written as

$$N_f(x) = x - \frac{f(x)}{f'(x)} = x \frac{(k-1)g(x) + xg'(x)}{kg(x) + kg'(x)}$$

If $k = 1$, then the right-hand side is divisible by $x^2$, and for this reason one should expect that $N_f(x)$ for small $x$ will be of the same order as $x^2$, that is, the convergence of Newton's method will be about as rapid as in the case of square roots: the number of correct decimal places will approximately double with each iteration. However, for $k \neq 1$ such rapid convergence will no longer occur.

Consider, for example, the function $f(x) = x^2$ (Fig. 2). For this function we ob-

$$f(x) = x^2$$

Fig. 2. Newton's method for $f(x) = x^2$

tain $N_f(x) = x/2$. On repeating this operation many times we get a sequence of points converging to zero, but now only exponentially: to obtain each next decimal place 3-4 iterations are required.

In general, if $g(x) = 1$, then $N_f(x) = \frac{k-1}{k}x$.

As $k > 1$ grows, the coefficient of $x$ increases, remaining in the interval $(0;1)$, and tends to 1 as $k \rightarrow \infty$. The moral is this: the

larger $k$ is, the worse Newton's method converges. Natural values $k > 1$ correspond to a *multiple root*, that is, to the case when several roots have merged into one. Multiple roots should be regarded as exceptional: the probability that a randomly chosen function has multiple roots is equal to 0. Thus the worsening of convergence is of an exceptional character and occurs only in degenerate situations.

If we take $k = 1/3$, then this is an even more "frightening" expression: the function $f(x)$ will not be differentiable at the point 0 at all. Although singularities of this kind do sometimes arise in natural contexts, say, in mathematical models of problems of natural science, for a singularity to fall right on the desired root is a highly improbable event. But it is still important to consider a situation of this kind as a counterexample. For the function $f(x) = \sqrt[3]{x}$ the Newton map $N_f(x) = -2x$ does not bring any nonzero initial value closer to the desired root at all, but, on the contrary, carries it off exponentially fast to infinity (Fig. 3). The sequence

Fig. 3. Newton's method for $f(x) = \sqrt[3]{x}$

of iterations looks like a string of "overshoots" (each new overshoot is much worse than the previous one).

Over the complex numbers

Historically, complex numbers appeared in connection with the need to consider equations that have no solutions in the real numbers. An exam-

⟦folio 18⟧

---
running_head:
folio:
---

ple of such an equation: $x^2 + 1 = 0$. There are no real values of the quantity $x$ for which the equation would hold. It is interesting to see what Newton's method does in this case. Newton's method tries to find roots, but there are no roots. The result is *chaotic dynamics*, that is, the sequences of points arising from the application of Newton's method show no evident regularities, but behave as if randomly.

Denoting $x^2 + 1$ by $f_{-1}(x)$, we formulate some properties of the Newton map $N = N_{f-1}$.

• One can choose an initial value $x_1$ for which the recurrent sequence $x_n$ given by the relation $x_{n+1} = N(x_n)$ comes arbitrarily close to any real number, that is, for every $a \in \mathbb{R}$ and every $\varepsilon > 0$ there is an $n$ with the property $a - \varepsilon < x_n < a + \varepsilon$.

• For every natural $m > 0$ there is an initial value $x_1$ for which the sequence $x_n$ turns out to be periodic with period $m$, that is, $x_{n+m} = x_n$ for all $n \ge 1$.

• If $x_1$ is known only with some accuracy, then nothing can be said about $x_n$ for large $n$: any arbitrarily small neighbourhood of any given point $c \in \mathbb{R}$ is mapped by a sufficiently high iterate of the map $N$ onto the whole line.

We leave the proof of these properties to the reader as a not very simple exercise.

From this point on we pass from the real numbers to the complex numbers. It is useful to solve equations over the complex numbers. Moreover, in the plane of complex numbers much becomes simpler. For example, real polynomials of one and the same degree may have different numbers of roots, and some polynomials of high degree, say degree 100, have no roots at all. Complex polynomials always have roots, and their number (counted with multiplicity) always equals the degree of the polynomial. This means that when the coefficients of a polynomial of a given degree change smoothly, its roots may merge (pass through each other), but cannot appear from nowhere and cannot vanish without trace. The statement that a polynomial of degree $d > 0$ always has at least one root is called the *fundamental theorem of algebra*. We shall not discuss the proof of this deep theorem here, but note that the statement about the number of roots counted with multiplicity is an easy consequence of it.

To understand well how Newton's method works, it too must be run in the plane of complex numbers. Below we describe how Newton's method works for solving quadratic equations $f(z) = 0$, that is, equations whose left-hand side has the form $f(z) = az^2 + bz + c$, $a \neq 0$. This description was obtained by Arthur Cayley. Although no proofs will be given, a thoughtful reader will be able to reconstruct them, using the ideas of the section "Why and how the method works".

A quadratic equation has two distinct roots or one multiple root. First suppose that $f$ has roots $\alpha \neq \beta$ (Fig. 4). Draw the line $l$ perpendicular to the segment with endpoints $\alpha$, $\beta$ and bisecting this segment. This line $l$ divides the plane of complex numbers into two half-planes, one of which, $H_\alpha$, contains the root $\alpha$, and the other, $H_\beta$, contains the root $\beta$. If the initial approximation is chosen in the half-plane $H_\alpha$, then the iterations of the method

Fig. 4. Newton's method for a quadratic equation over the complex numbers

⟦folio 20⟧

---
running_head:
folio:
---

Fig. 6. Basins of attraction of the Newton map for $f(z) = z^3 - 1$

consists of an infinite number of regions. There are points inside the regions, that is, inside the basins of attraction, and there are also points to which different basins accumulate; points of the latter kind are called *Julia points*. Near each Julia point, arbitrarily close to the point under consideration, there are arbitrarily small regions lying in each of the three basins. In the picture one can also see some special Julia points to which 6 components are adjacent, namely 2 components from each basin.

The set of all Julia points is called the *Julia set* for the given Newton map. For the Newton map of a quadratic equation with two distinct roots the Julia set is a straight line. And in the case of a cubic equation the Julia set of the corresponding Newton map is a nontrivial fractal, that is, a self-similar set. What is meant by self-similarity would need to be made precise, since it is not exactly similarity in the Euclidean sense, although it is close to the latter.

Unfortunately, the size of the article does not allow us to go deeper into the discussion of this interesting question. More about self-simi-

Fig. 7. Newton's method for $f(z) = z^3 - 2z + 2$
