---
id: 1992-6-egorov-o-diskriminante-e7c2ba1f
issue: kvant_1992_6
year: 1992
number: "6"
title: On the Discriminant
authors:
  - Егоров А. А.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 61
page_last: 64
page_labels: 59-62
lang: en
source: kvant_digital
extraction: vision
content_sha256: dd0c150ad85d5b88684eb954141d3dd274250a5be62228d0d2637f5a85749f14
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/18_egorov-o-diskriminante-e7c2ba1f.md
source_content_sha256: 47752bc56d550f406c09308521db4f4913f3a297d500a57fdc8073a318c9ff9b
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 59⟧

---
running_head:
folio:
---

$(x+y-1)^2+(2x-y)^2=0.$

However, it is not very easy to arrive at such a transformation. So we shall proceed differently: consider our equation as a quadratic in $x$ with coefficients depending on $y$:

$$5x^2-2(y+1)x+2y^2-2y+1=0.$$

Writing down the condition for solvability, we obtain after simplification

$$D/4=(y+1)^2-5(2y^2-2y+1)=-9y^2+12y-4=-(3y-2)^2,$$

whence it follows at once that $y=2/3$ (otherwise the discriminant is negative). Now it is easy to find that $x=1/3$.

Answer: $(1/3; 2/3)$.

Now let us solve a system of equations.

Problem 2 (Moscow State University, Faculty of Soil Science, 1979). Solve the system of equations

$$\begin{cases} x^2-2xy+2y^2+2x-8y+10=0, \\ 2x^2-7xy+3y^2+13x-4y-7=0. \end{cases}$$

Solution. This problem is hard to handle by standard methods. So we do as we did in the first problem: we solve the first equation as a quadratic in $x$. Its discriminant is

$$D/4=-(y-3)^2.$$

It turns out that the equation has a real solution only for the single value of $y$, namely $y=3$. Now we find that $x=2$, and check the solution obtained by direct substitution into the second equation.

Answer: $(2; 3)$.

In the next system the number of equations is smaller than the number of unknowns.

Problem 3. Solve the system of equations

$$\begin{cases} x+y+z=\sqrt{3}, \\ x^2+y^2+z^2=1. \end{cases}$$

Solution. Expressing $x$ in terms of $y$ and $z$ from the first equation, we obtain after substitution into the second equation:

$$y^2+(z-\sqrt{3})y+z^2-\sqrt{3}z+1=0.$$

⟦folio 60⟧

---
running_head:
folio:
---

It is a quadratic in $y$ with coefficients depending on $z$. Its discriminant
$$D = -3z^2 + 2\sqrt{3}z - 1 = -(\sqrt{3}z - 1)^2$$
cannot be negative, and therefore $z = 1/\sqrt{3}$. The rest is clear.
Answer: $(1/\sqrt{3}; 1/\sqrt{3}; 1/\sqrt{3})$.

Problem 4. Solve the equation
$$\cos x + \cos y - \cos(x+y) = 3/2.$$

Solution. Transforming the left-hand side with the well-known formulas, we arrive at the equation
$$4\cos \frac{x+y}{2}\cos \frac{x-y}{2} - 4\cos^2 \frac{x+y}{2} - 1 = 0,$$
which after the substitution $t = \cos \frac{x+y}{2}$ reduces to the form
$$4t^2 - 4\cos \frac{x-y}{2}t + 1 = 0.$$

Writing down the condition for solvability, we obtain the inequality
$$D/4 = 4\left(\cos^2 \frac{x-y}{2} - 1\right) \geq 0,$$
from which it follows at once that $\cos^2 \frac{x-y}{2} = 1$.

It remains to solve two systems of equations
$$\begin{cases} \cos \frac{x-y}{2} = 1, \\ \cos \frac{x+y}{2} = \frac{1}{2} \end{cases}$$ and
$$\begin{cases} \cos \frac{x-y}{2} = -1, \\ \cos \frac{x+y}{2} = -\frac{1}{2}. \end{cases}$$

Answer: $(\pm \frac{\pi}{3} + 2(k+n)\pi; \pm \frac{\pi}{3} + 2(k-n)\pi); \quad (\pm \frac{2\pi}{3} + \pi + 2(k+n)\pi; \pm \frac{2\pi}{3} - \pi + 2(k-n)\pi), k, n \in \mathbb{Z}.$

Problem 5 (MIREA, 1990). For which values of the parameter a does there exist a pair $(x; y)$ satisfying the equation
$$ax^2 + (3a+2)y^2 + 4axy - 2ax + (4-6a)y + 2 = 0?$$

Solution. For $a = 0$ we get the equation
$$2y^2 + 4y + 2 = 0,$$

whose only root is $y = 1$.
It is easy to see that in this case the solutions of the original equation are all pairs $(x; -1)$, so $a = 0$ does not satisfy the condition.

For $a \neq 0$, as before, consider the original equation as a quadratic in $x$:
$$ax^2 + 2a(2y-1)x + (3a+2)y^2 + (4-6a)y + 2 = 0.$$
For it
$$D/4 = a(a-2)(y+1)^2.$$
If $a(a-2) < 0$, then $y = -1$, $x = 3$ is the only solution. If $a(a-2) \geq 0$, the original equation has a solution in $x$ for every $y$.
Answer: $0 < a < 2$.

Inequalities
Recall that the inequality
$$ax^2 + bx + c \geq 0 (a > 0)$$
holds for all $x$ if and only if
$$b^2 - 4ac \leq 0.$$
The inequality
$$ax^2 + bx + c < 0$$
has a solution for $a > 0$ if and only if the corresponding equation $ax^2 + bx + c = 0$ has 2 distinct roots, that is, for $D > 0$.

The solution of the following well-known problem illustrates quite well the method of solution based on the listed properties of quadratic inequalities.

Problem 6. Prove the inequality
$$a^2 + b^2 + c^2 \geq ab + bc + ac,$$
where $a, b, c$ are any real numbers.

Hint. The inequality
$$a^2 - a(b+c) + b^2 + c^2 - bc \geq 0$$
is quadratic in $a$ with coefficients depending on $b$ and $c$. Its discriminant, equal to $-3(b-c)^2$, is non-positive and equals zero for $b = c$, and the equality sign in

⟦folio 61⟧

---
running_head:
folio:
---

the original inequality is possible only for $a = b = c$.
Here is a somewhat harder problem.

Problem 7. Prove the inequality
$6a + 4b + 5c \geqslant 5\sqrt{ab} + 7\sqrt{ac} + 3\sqrt{bc}$, where $a \geqslant 0, b \geqslant 0, c \geqslant 0$.

Solution. Putting $t = \sqrt{a}$, we write the inequality as a quadratic in $t$:
$$6t^2 - (5\sqrt{b} + 7\sqrt{c})t + 4b + 5c - 3\sqrt{bc} \geqslant 0.$$

The discriminant of the quadratic trinomial on the left-hand side of this inequality is
$$(5\sqrt{b} + 7\sqrt{c})^2 - 24(4b + 5c - 3\sqrt{bc}) = -71(\sqrt{b} - \sqrt{c})^2,$$
that is, negative for $b \neq c$ and zero for $b = c$.

Thus the left-hand side of this inequality is always non-negative and can be zero only for $b = c = a$.

Problem 8. For which values of $a$ does the inequality
$$-1 < \frac{ax^2 + x + 2}{x^2 + 1} < 3$$
hold for all $x$?

Solution. The condition at once gives a reformulation of the problem: for which $a$ does each of the inequalities
$$ax^2 + x + 2 < 3x^2 + 3u$$
$$ax^2 + x + 2 > -x^2 - 1$$
hold for all $x$?

For the first of them, $(a - 3)x^2 + x - 1 < 0$, we obtain the condition
$$\begin{cases} a < 3, \\ a < 11/4, \end{cases}$$
that is, $a < 11/4$. Similarly, for the second inequality we have $a > -1/3$.
Answer: $-1/3 < a < 11/4$.

Problem 9 (MEPhI, 1990). For which real values of $a$ does the inequality
$$1 - \log_{1/7}(x^2 + 1) \geqslant \log_7(ax^2 + 4x + a)$$
hold for all $x$?

Solution. The original inequality is equivalent to the system
$$7(x^2 + 1) \geqslant ax^2 + 4x + a > 0,$$
or
$$\begin{cases} (7 - a)x^2 - 4x + 7 - a \geqslant 0, \\ ax^2 + 4x + a > 0. \end{cases}$$

The last system holds for all $x$ if and only if each of the quadratic inequalities holds for all $x$, that is, under the conditions
$$\begin{cases} 0 < a < 7, \\ 4 - (7 - a)^2 \leqslant 0, \\ 4 - a^2 < 0. \end{cases}$$

Solving the resulting system, we arrive at the answer.
Answer: $2 < a \leqslant 5$.

In the next problem, before putting our method to work, one has to "process" the conditions first.

Problem 10 (Moscow State University, Faculty of Economics, 1988). Find all values of the parameter $a$ for which the inequality
$$|3\sin^2x + 2a\sin x\cos x + \cos^2x + a| \leqslant 3$$
holds for all values of $x$.

Solution. If $x = 0$, the inequality takes the form
$$|a + 3| \leqslant 3.$$

Its solution gives us the restrictions on $a: -6 \leqslant a \leqslant 0$.

For $cos x \neq 0$ we divide both sides of the inequality by $\cos^2x$ and make the substitution $t = tgx$. As a result we obtain (using the formula $\frac{1}{\cos^2x} = 1 + tg^2x$) the inequality
$$|(a + 3)t^2 + 2at + a + 1| \leqslant 3(1 + t^2),$$
which must hold for all $t$.

This inequality is equivalent to the system
$$-3 - 3t^2 \leqslant (a + 3)t^2 + 2at + a + 1 \leqslant 3(1 + t^2).$$

⟦folio 62⟧

---
running_head:
folio:
---

For $a=0$ all the inequalities are true. For $a \neq 0$, writing down, as before, the conditions under which these inequalities hold for all $t$, we arrive at a system of inequalities in $a$ and, solving it, obtain the answer.
Answer: $-12/5 \leq a \leq 0$.

Ranges of functions.
Maximum and minimum

In finding the range of a function the following remark is often useful.

Remark. Let some function $y=f(x)$ be given. Consider the equation $f(x)=a$. This equation has a solution if and only if the number $a$ belongs to the range of the function $f$.

In the following problems the use of the solvability conditions for quadratic equations and inequalities simplifies the matter and turns out to be more convenient than studying the function $f$ by means of calculus.

Problem 11. Find the range of the function $y=x/(x-1)^2$.

Solution. The problem immediately reduces to this: for which a does the equation $x/(x-1)^2=a$, or $ax^2-(2a+1)x+a=0$, have roots?

First of all, for $a=0$ there is the root $x=0$. If $a \neq 0$, everything reduces to solving the inequality $D=4a+1 \geq 0$.

Answer: $[-1/4; +\infty)$.

Now a few harder problems.

Problem 12. Find the smallest value of the function

$$y=x(x+1)(x+2)(x+3).$$

Hint. Since $y=(x^2+3x)(x^2+3x+2)$, make the substitution $t=x^2+3x$.

The equation $t(t+2)=a$ has roots for $a \geq -1$, and the left-hand side equals $-1$ at $t=-1$. It remains to make sure that the equation $x^2+3x=-1$ has roots.

Answer: $-1$.

Problem 13 (Moscow State University, Faculty of Mechanics and Mathematics, 1989). Find the largest of the values of $z$ for which there exist numbers $x, y$ satisfying the equation

$$2x^2+2y^2+z^2+xy+xz+yz=4.$$

Solution. The discriminant of the quadratic equation in $x$ with coefficients depending on $y$ and $z$ must be non-negative, that is, the inequality $D=(y+z)^2-16y^2-8yz-8z^2+32 \geq 0$ must hold, or

$$15y^2+6yz+7z^2-32 \leq 0.$$

The quadratic inequality in $y$ has a solution only when

$$9z^2-105z^2+15 \cdot 32 \geq 0,$$

that is, for $z^2 \leq 5$.

So $-\sqrt{5} \leq z \leq \sqrt{5}$, and $z$ cannot be greater than $\sqrt{5}$. If $z=\sqrt{5}$, the inequality has a unique solution in $y$. But then there also exists $x$ (also unique) such that the point $(x, y, z)$ satisfies the equation

$$2x^2+2y^2+z^2+xy+xz+yz=4.$$

Answer: $\sqrt{5}$.

The following problem, although it looks different from the previous one, reduces to it without difficulty.

Problem 14 (Moscow State University, Faculty of Biology, 1989). The numbers $x, y, z$ are such that $x^2+2y^2+z^2=2$. What is the largest value the expression $2x+y-z$ can take?

Hint. Let $t=2x+y-z$. Then after substituting $z=2x+y-t$ into the equation we arrive at a problem differing from the previous one only in the values of the coefficients. We leave it to the readers to carry out all the necessary calculations themselves.

Answer: $t_{\max}=\frac{4}{3}\sqrt{6}$.

The following problem can be solved similarly.

Problem 15 (Moscow State University, Faculty of Psychology, 1986). Find the smallest
