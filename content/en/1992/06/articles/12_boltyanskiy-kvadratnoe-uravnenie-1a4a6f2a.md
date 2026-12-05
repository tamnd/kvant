---
id: 1992-6-boltyanskiy-kvadratnoe-uravnenie-1a4a6f2a
issue: kvant_1992_6
year: 1992
number: "6"
title: The Quadratic Equation
authors:
  - Болтянский В. Г.
rubric: shkola-v-kvante
rubric_sub: Школа в «Кванте»
page_first: 46
page_last: 49
page_labels: 44-47
lang: en
source: kvant_digital
extraction: vision
content_sha256: 3627cef76304a4d67cd85436d2a7ea8cdc748e3331e6fbe99d0779e0270849c4
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/12_boltyanskiy-kvadratnoe-uravnenie-1a4a6f2a.md
source_content_sha256: 63ad0487842f61dcc3e7aef133574c99b22981e2f615edf1bf3171f50fc45a6d
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 44⟧

---
running_head:
folio:
---

The Quadratic
Equation
Doctor of Physical and Mathematical Sciences
V. BOLTYANSKY

First recall how the quadratic equation
$$x^2 + px + q = 0$$
(1)

with real coefficients $p, q$ is solved. It can be rewritten in the form
$$\left(x + \frac{p}{2}\right)^2 = \frac{1}{4}\left(p^2 - 4q\right)$$
(2)

(this is easily checked by expanding the brackets). The number $p^2 - 4q$ is called the discriminant of equation (1) and is denoted by $D$. Equation (1) thus takes the form
$$\left(x + \frac{p}{2}\right)^2 = \frac{1}{4}D.$$
(3)

Now it is clear that if the number $D$ is non-negative, then equation (1) has two real roots
$$x_1 = \frac{1}{2}(-p + \sqrt{D}), \quad x_2 = \frac{1}{2}(-p - \sqrt{D}),$$
(4)

and these roots are distinct for $D > 0$ and coincide when $D = 0$.

If $D$ is negative, then equation (3), and hence (1), has no real roots, since for no real $x$ can the left-hand side of (3) be a negative number. In this case equation (3) can be rewritten in the form
$$\left(x + \frac{p}{2}\right)^2 - \frac{1}{4}(\sqrt{-Di})^2 = 0,$$
(5)

where $i$ is the imaginary unit, i.e. $i^2 = -1^*$. Now, factoring the left-hand side, we get
$$\left(x + \frac{p}{2} - \frac{1}{2}\sqrt{-Di}\right) \times \left(x + \frac{p}{2} + \frac{1}{2}\sqrt{-Di}\right) = 0,$$

*) On complex numbers see the article by Yu. Solovyov in Kvant No. 7 for 1991.

⟦folio 45⟧

---
running_head:
folio:
---

$$x_1 = \frac{1}{2} (-p + \sqrt{-Di}),$$
$$x_2 = \frac{1}{2} (-p - \sqrt{-Di}).$$

Thus the following holds.

Theorem 1. The quadratic equation (1) with real coefficients $p, q$ has two roots, whose form depends on the value of the discriminant $D = p^2 - 4q$. For $D > 0$ the roots are real and distinct (see (4)), for $D = 0$ they are real and coincide, and for $D < 0$ they are complex (see (6)).

The next theorem was established by the French mathematician François Viète (1540—1603), one of the founders of literal notation and of modern algebraic symbolism.

Theorem 2 (Viète). The roots $x_1$ and $x_2$ of the quadratic equation (1) satisfy the relations
$$x_1 + x_2 = -p, \quad x_1 x_2 = q.$$

Indeed, in the case of real roots (i.e. for non-negative $D$) we find from formulas (4):

$$x_1 + x_2 = \frac{1}{2} (-p + \sqrt{D}) + \frac{1}{2} (-p - \sqrt{D}) = -p,$$
$$x_1 x_2 = \frac{1}{4} (-p + \sqrt{D}) (-p - \sqrt{D}) = \frac{1}{4} (p^2 - D) = q.$$

In the case of complex roots (i.e. for $D < 0$) Viète's formulas (7) are obtained from (6) in the same way.

Theorem 3. Any quadratic trinomial factors into linear factors:
$$x^2 + px + q = (x - x_1)(x - x_2),$$
where $x_1$ and $x_2$ are the roots of the quadratic equation (1).

Indeed, by Viète's formulas,
$$x^2 + px + q = x^2 - (x_1 + x_2)x + x_1 x_2 = (x - x_1)(x - x_2).$$

Sometimes, when factoring, it is convenient to complete the square (see (2)) instead of finding the roots of the equation by formulas (4) or (6). For example,
$$x^2 + 8x - 33 = (x + 4)^2 - 49,$$
whence we find the required factorisation
$$x^2 + 8x - 33 = (x - 3)(x + 11).$$

Note also that $\frac{1}{4} D = \left(\frac{p}{2}\right)^2 - q$ and $\frac{1}{2} \sqrt{D} = \sqrt{\left(\frac{p}{2}\right)^2 - q}$. These formulas are more convenient to use if $p$ is even.

Exercises
1. Prove that the discriminant $D$ of the quadratic equation $x^2 + px + q = 0$ equals $(x_1 - x_2)^2$, where $x_1, x_2$ are the roots of this equation.
2. Verify by substitution that the numbers given in (4) are roots of equation (1) for $D \geq 0$. Verify also that for $D < 0$ the numbers (6) are roots of this equation.
3. Solve the following quadratic equations
a) $x^2 - 5 = 0$; 6) $x^2 + 7 = 0$;
b) $x^2 + 3x = 0$; 7) $x^2 - 7x + 12 = 0$;
d) $x^2 - x - 30 = 0$; e) $x^2 + 4x + 5 = 0$;
jk) $x^2 + 10x + 25 = 0$;
з) $x^2 + 2(a - 1)x - (6a + 3) = 0$;
и) $x^2 + 2(a + 3)x + (a^2 + 2a + 9) = 0$;
k) $x^2 - 2(a^2 - 1)x + (a^4 - a^2 + 1) = 0$;
л) $2x^2 - 5x + 2 = 0$;

⟦folio 46⟧

---
running_head:
folio:
---

(1+a)x²+2x√a²+1-(1-a)=0.

4. Prove that for $D>0$ the graph of the quadratic trinomial $y=x^2+px+q$ crosses the x-axis at two points $(x_1; 0), (x_2; 0)$, where $x_1, x_2$ are the roots of the equation $x^2+px+q=0$ (Fig. 1). For $D=0$ the graph touches the x-axis (Fig. 2). Finally, for $D<0$ the graph has no points in common with the x-axis and lies above it (Fig. 3).

5. Form a quadratic equation having the following roots:

a) $x_1=1, x_2=-2$;
b) $x_1=2-3i, x_2=2+3i$;
g) $x_1=a+bi, x_2=a-bi$;
d) $x_1=3-4i, x_2=2-5i$.

6. Prove that for any $p, q$ the system of equations
$$\begin{cases} y+z=-p, \\ yz=q \end{cases}$$

has two solutions:
$y=x_1, z=x_2; y=x_2, z=x_1$

(real or complex, distinct or coinciding), where $x_1, x_2$ are the roots of the quadratic equation $x^2+px+q=0$.

7. Prove that the graph of the quadratic trinomial $y=x^2+px+q$ is symmetric about the line $x=-\frac{p}{2}$ (Fig. 4).

8. Prove that the roots of the quadratic equation $x^2+px+q=0$ (with real coefficients $p, q$) are real and positive if and only if the conditions

$D \geqslant 0, p<0, q>0$

hold.

9. Find necessary and sufficient conditions for the roots of the quadratic equation $x^2+px+q=0$ (with real coefficients $p, q$) to be real, nonzero, and a) of the same sign, b) of different signs.

10. Prove that if one root of the equation $x^2+px+q=0$ (with real coefficients $p, q$) is real, then the second root is real as well.

11. Prove that if one root of the equation $x^2+px+q=0$ (with real $p, q$) is not a real number, i.e. has the form $a+bi$, where $b \neq 0$, then the second root of this equation equals $a-bi$, i.e. is also not a real number.

12. The numbers $p$ and $q$ are real. Find (depending on the value of $D$) the set of all real numbers $x$ satisfying $x^2+px+q<0$.

Fig. 6.

Fig. 7.

⟦folio 47⟧

---
running_head:
folio:
---

13. Solve the following strict quadratic inequalities (and make diagrams):
a) $x^2 - 5x + 6 < 0$; 6) $x^2 - 10x + 25 > 0$;
b) $x^2 - x - 12 > 0$; 7) $x^2 - 12x + 38 > 0$.

14. Solve the following non-strict quadratic inequalities:
a) $x - 3x - 18 \leq 0$; 6) $x^2 - 8x + 16 \leq 0$;
b) $x^2 + 6x + 5 \geq 0$; 7) $x^2 - 14x + 50 \leq 0$.

15. Prove that if the roots of both quadratic equations
$$x^2 + p_1x + q_1 = 0$$
$$x^2 + p_2x + q_2 = 0$$
are real and lie on the segment $[a; b]$, then for any $k > 0$ the roots of the equation
$$x^2 + p_1x + q_1 + k(x^2 + p_2x + q_2) = 0$$
(8)
if they are real, lie on the same segment $[a; b]$.

16. Prove that if the roots $x_1, x_2$ of the equation
$$x^2 + p_1x + q_1 = 0$$ and the roots $x_3, x_4$ of the equation
$$x^2 + p_2x + q_2 = 0$$ are real and interlace (Fig. 5), i.e. $x_1 < x_3 < x_2 < x_4$, then for any $k > 0$ the roots of equation (8) are real, one of them lying on the segment $[x_1; x_3]$ and the other on the segment $[x_2; x_4]$.

17. Prove that if the roots $x_1, x_2$ of the equation $x^2 + p_1x + q_1 = 0$ and the roots $x_3, x_4$ of the equation $x^2 + p_2x + q_2 = 0$ are real and interlace (Fig. 5), then for any negative $k$ other than -1 the roots of equation (8) are real, one of them lying on the segment $[x_3; x_2]$ and the other outside the segment $[x_1; x_4]$.

18. For which $a$ does the equation $x^2 + ax + 6 = 0$ have integer roots?

19. For which $a$ does the equation $(x - 10)(x - a) + 1 = 0$ have integer roots?

20. Give the signs of the numbers $p$ and $q$ if the graph of the quadratic trinomial $y = x^2 + px + q$ has the form shown in Figure 6.

21. Let $x_1, x_2$ be the roots of the quadratic equation $x^2 + px + q = 0$. Find $p$ and $q$ if it is known that $x_1 + 1$ and $x_2 + 1$ are the roots of the equation
$$x^2 - p^2x + pq = 0.$$

22. On the abscissa axis a point $A$ is given, and on the ordinate axis a point $B$ (both points differ from the origin). Prove that there exists a unique quadratic trinomial $y = x^2 + px + q$ whose graph passes through both points $A, B$ (Fig. 7).

23. For which real values of $a$ is the quadratic trinomial $y = x^2 + 2ax + 1$ positive for all real $x$?

24. The equations $x^2 + p_1x + q_1 = 0$ and $x^2 + p_2x + q_2 = 0$ have real coefficients, and $p_1p_2 = 2(q_1 + q_2)$. Prove that at least one of these equations has real roots.

25. Consider the polynomial $f(x, y) = ax^2 + bxy + cy^2$ with real coefficients $a > 0, b, c$. Prove that one of the following statements holds:
a $f(x, y) = a(x - m_1y)(x - m_2y)$,
where $m_1 \neq m_2$ are real numbers (a hyperbolic polynomial);
b $f(x, y) > 0$ for all real $x, y$ except $x = y = 0$ (an elliptic polynomial).

26. Prove that the graph of the trinomial $y =$
$$x^2 + p_1x + q_1 = 0$$ and the roots $x_3, x_4$ of the equation $x^2 + p_2x + q_2 = 0$ are real and interlace (Fig. 5), i.e. $x_1 < x_3 < x_2 < x_4$, then for any $k > 0$ the roots of equation (8) are real, one of them lying on the segment $[x_1; x_3]$ and the other outside the segment $[x_1; x_4]$.

Fig. 9.
а) 6)
б) 6)

Fig. 10.
= $x^2 + px + q$ is obtained from the graph $y = x^2$ by a parallel translation (Fig. 8) by the vector $a = (-p/2; -D/4)$.

27. Prove that the system of equations
$$\begin{cases} y = x^2 + px + q, \\ y = ax + b \end{cases}$$

has at most two solutions for any $a, b$ (Fig. 9).

28. Prove that the interior region of the parabola $y = x^2 + px + q$, i.e. the set of all points $(x, y)$ for which $y > x^2 + px + q$, is convex (this means that together with every two of its points it contains the whole segment joining them (Fig. 10).
