---
id: 1992-3-zatakavay-reshaem-sistemyi-uravneniy-7b96c5ce
issue: kvant_1992_3
year: 1992
number: "3"
title: Solving Systems of Equations
authors:
  - Затакавай В. В.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 50
page_last: 55
page_labels: 48, 49, 51, 52, 53
lang: en
source: kvant_digital
extraction: vision
content_sha256: c83c811854a9612de370e12e28372715fea20a13fa3303997e41af43cb5109de
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/03/articles/15_zatakavay-reshaem-sistemyi-uravneniy-7b96c5ce.md
source_content_sha256: 3033981afbe2826abd60c4a0705420fd39b716975a4256f70779050943b836c7
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 48⟧

---
running_head:
folio:
---

This is a diagram that passes through a point (from inside)
This is a diagram that passes through a point (from outside)

Rules for studying systems of equations
Candidate of Pedagogical Sciences
V. ZATAKAVAY

In this article we try to help schoolchildren find their way among the variety of systems of equations met in entrance examinations, and to give advice on solving them.

In solving a system the main thing is to reduce it to one that can certainly be solved. Some standard devices that make the solution easier often help here. The most common of them is a change of variables*).

Example 1.
$$\begin{cases} \frac{2}{2x-y} + \frac{3}{x-2y} = \frac{1}{2}, \\ \frac{2}{2x-y} - \frac{1}{x-2y} = \frac{1}{18}. \end{cases}$$

With the substitution $\frac{1}{2x-y} = u$, $\frac{1}{x-2y} = v$ the given system reduces to a linear one:
$$\begin{cases} 2u + 3v = \frac{1}{2}, \\ 2u - v = \frac{1}{18}. \end{cases}$$

Solving it, we obtain
$$u = \frac{1}{12}, v = \frac{1}{9}.$$

Returning to the old variables and carrying out the obvious transformations, we arrive at a system of linear equations
$$\begin{cases} 2x - y = 12, \\ x - 2y = 9. \end{cases}$$

Its solution should cause no difficulty.

Answer: (5; -2).

Example 2.
$$\begin{cases} (x+y)^2 - 4(x+y) = 45, \\ (x-y)^2 - 2(x-y) = 3. \end{cases}$$

*)Here we shall omit discussion of the equivalence of transformations and transitions, taking it that they hold.

⟦folio 49⟧

---
running_head:
folio:
---

Obviously each of the equations of the system is quadratic: the first in $(x+y)$, the second in $(x-y)$. In this case the change of variables is based on exactly that: $x+y=u$, $x-y=v$. Solving the quadratic equations in $u$ and $v$, we get $u_1=-5$, $u_2=9$ and $v_1=-1$, $v_2=3$.

Now the original system splits into four linear ones:

$$\begin{cases}
x+y=-5, & x+y=-5, \\
x-y=-1, & x-y=3, \\
x+y=9, & x+y=9, \\
x-y=-1, & x-y=3.
\end{cases}$$

The rest of the solution can be done orally.

Answer: $(-3; -2); (-1; -4); (4; 5); (6; 3)$.

The art of changing variables consists in seeing which change will be the more rational and lead to success faster. We recommend keeping to the following rules: make the change as soon as the possibility appears; return to the old variables only after all transformations with the new ones have been carried out (that is, after the final result in the new variables has been obtained).

In examples 1 and 2 the change was obvious, it suggested itself, as it were. The change is just as obvious in a system where one of the equations (or several) is an algebraic sum of mutually inverse expressions.

Example 3

$$\begin{cases}
\frac{x+y}{x-y} + \frac{x-y}{x+y} = \frac{10}{3}, \\
x^2-y^2=12.
\end{cases}$$

Here it is convenient to consider the first equation of the system and make the change $\frac{x+y}{x-y}=z$. The equation takes the form

$$z+\frac{1}{z}=\frac{10}{3},$$

whence $z_1=3$, $z_2=\frac{1}{3}$.

Now the system splits into the following two:

$$\begin{cases}
\frac{x+y}{x-y}=3, & \text{and} \\
x^2-y^2=12,
\end{cases}$$

which are already easy to solve.

Answer: $(-4; -2); (-4; 2); (4; -2); (4; 2)$.

However, in many cases a convenient change is far from obvious. A large group of such systems (often met in entrance examinations) is made up of the so-called symmetric systems.

Recall that a system is called symmetric if replacing $x$ by $y$ and $y$ by $x$ does not change each of its equations.

For solving symmetric systems there is a standard change:

$$x+y=u, xy=v.$$

Example 4.

$$\begin{cases}
x^2+y^2-x-y=102, \\
xy+x+y=69.
\end{cases}$$

Let $x+y=u, xy=v$. To express $x^2+y^2$ in the new variables, we must square $x+y=u$.

We have $x^2+2xy+y^2=u^2$, whence $x^2+y^2=u^2-2v$.

We get the system

$$\begin{cases}
u^2-2v^2-u=102, \\
u+v=69.
\end{cases}$$

Its solution is easy. We get

$$\begin{cases}
u=15, \\
v=54 \end{cases}$$

The last pair of numbers does not lead to a real solution on returning to the old variables.

Answer: $(6; 9); (9; 6)$.

There is one more common group of systems of equations whose solution requires a standard device. These are systems of the form

$$\begin{cases}
a_1x^2+b_1xy+c_1y^2=d_1, \\
a_2x^2+b_2xy+c_2y^2=d_2.
\end{cases}$$

⟦folio 51⟧

---
running_head:
folio:
---

$$xy^2 - 11xy - 18 = 0.$$

Its roots are the numbers 9 and 2.

As a result the system splits into two:

$$\begin{cases} xy = 9, \\ 3x^2y^2 + x^2 - 3xy - 7 = 0 \end{cases}$$

and

$$\begin{cases} xy = 2, \\ 3x^2y^2 + x^2 - 3xy - 7 = 0. \end{cases}$$

The first of them turns out to be inconsistent, the second leads to the equation $x^2 = 1$.

Answer: $(-1; -2); (1; 2)$.

In solving this system we merely demonstrated an example of eliminating unknowns. In fairness it must be said that an attentive reader will see an obvious change of variables in this system too: $xy = u$, $x^2 = v$; as to which way to solve it, that is a matter of taste.

Example 8.

$$\begin{cases} xy + 24 = \frac{x^3}{y}, \\ xy - 6 = \frac{y^2}{x}. \end{cases}$$

The natural wish to eliminate the group $xy$ from the system only complicates the solution. Here it is better to multiply the equations. Then we get $xy = 8$, and the system takes the form

$$\begin{cases} xy = 8, \\ \frac{y^3}{x} = 2. \end{cases}$$

Answer: $(-4; -2); (4; 2)$.

It is often expedient to apply the method of successive elimination of unknowns in another, so to speak, «school» form: express some unknown from one equation in terms of the remaining unknowns and substitute into the other equations of the system.*

*)The term «school» is used here in the sense that in school mathematics this variety of the method of successive elimination of variables is treated as an independent method of solving a system, the method of substitution.

Example 9.

$$\begin{cases} 4x^2 + 4x - y^2 = -1, \\ 4x^2 - 3xy + y^2 = 1. \end{cases}$$

From the first equation of the system we have

$$y^2 = 4x^2 + 4x + 1,$$

that is, $y^2 = (2x + 1)^2$, hence

$$y = 2x + 1$$ or $y = -2x - 1$.

The rest of the solution is obvious.

Answer: $(-0,5; 0); (0; -1); (0; 1)$.

Example 10.

$$\begin{cases} y^4 + 19 = x + y, \\ \sqrt{x} + \sqrt{x + 2y} = \sqrt{2}. \end{cases}$$

It seems that the device under discussion cannot possibly be used here, yet squaring the second equation twice, we obtain

$$x = \frac{(1 - y)^2}{2}$$ . Now we return to the first equation. We have

$$y^4 - 10y^2 + 9 = 0.$$

The numbers $\pm 1, \pm 3$ are roots of the biquadratic equation obtained, but the roots $\pm 3$ do not satisfy the initial condition.

Answer: $(0; 1); (2; -1)$.

In solving systems of equations one must not forget the unassuming algebraic devices which allow, by one transformation or another (grouping, taking a common factor out of brackets, using the formulas for short multiplication, and so on), to simplify both the given system itself and directly the process of solution.

Thus in examples 9 and 10 the formulas for short multiplication came to our aid. As for example 9, another device can be used in its solution: adding both equations, we get

$$8x^2 + 4x - 3xy = 0.$$

Now we take the common factor out of brackets:

$$x(8x + 4 - 3y) = 0.$$

⟦folio 52⟧

---
running_head:
folio:
---

As a result the system splits into two:
$$\begin{cases} x = 0, \\ 4x^2 + 4x - y^2 = -1 \end{cases}$$
and
$$\begin{cases} y = \frac{8x + 4}{3}, \\ 4x^2 + 4x - y^2 = -1. \end{cases}$$
They are not hard to solve, and the choice of method for system 9 is up to the reader.
Let us consider a few more examples.

Example 11.
$$\begin{cases} y^4 + xy^2 - 2x^2 = 0, \\ x + y = 6. \end{cases}$$
The obvious substitution (express one variable from the second equation and substitute into the first) does not give a good result, since an equation of the fourth degree results, whose successful solution is highly problematic.
We transform the first equation:
$$(y^2 - x)(y^2 + 2x) = 0.$$
Then the given system splits into two:
$$\begin{cases} y^2 - x = 0, \\ x + y = 6 \end{cases}$$
and
$$\begin{cases} y^2 + 2x = 0, \\ x + y = 6. \end{cases}$$
The second system has no solution.
Adding both equations of the first, we get the quadratic equation
$$y^2 + y - 6 = 0.$$
Answer: (4; 2); (9; -3).

Example 12.
$$\begin{cases} 10x^2 + 5y^2 - 2xy - 38x - 6y + 41 = 0, \\ 3x^2 - 2y^2 + 5xy - 17x - 6y + 20 = 0. \end{cases}$$
The solution of this system requires skill and intuition. Multiply the second equation by -2 and add it to the first. We get
$$4x^2 + 9y^2 - 12xy - 4x + 6y + 1 = 0,$$
or
$$(2x - 3y)^2 - 2(2x - 3y) + 1 = 0.$$
Now here too one easily sees a perfect square of a difference. We have
$$(2x - 3y - 1)^2 = 0.$$
The system obtained is cumbersome but simple in its method of solution:
$$\begin{cases} 10x^2 + 5y^2 - 2xy - 38x - 6y + 41 = 0, \\ 2x - 3y - 1 = 0. \end{cases}$$
We see that "skill and intuition" were indeed needed: one cannot guess how to transform the equations so that a very convenient simplification occurs. However, for solving such systems too there is a standard device: one must regard one of the equations as quadratic in one unknown. In this case let us regard the first equation as quadratic in $x$. We have
$$10x^2 - 2(y + 19)x + 5y^2 - 6y + 41 = 0.$$
Let us compute its discriminant:
$$\frac{D}{4} = -49(y - 1)^2.$$
A quadratic equation has real roots when $D \geqslant 0$, so the inequality $-49(y - 1)^2 \geqslant 0$ must hold, which is possible only for $y = 1$. Substituting this value of $y$ into either of the given equations, we get $x = 2$.
Answer: (2; 1).
Now let us apply this method in another situation.
Example 13.
$$\begin{cases} x^2 - 6y^2 - xy - 2x + 11y = 3, \\ x^2 + y^2 = 5. \end{cases}$$
Let us regard the first equation of the system as quadratic in $x$:
$$x^2 - (y + 2)x - 6y^2 + 11y - 3 = 0.$$
In this case $D = (5y - 4)^2$, so $x_1 = 3y - 1$, $x_2 = 3 - 2y$.
The system splits into two:
$$\begin{cases} x = 3y - 1, \\ x^2 + y^2 = 5 \end{cases}$$
Answer: (-2,2; -0,4); (-1; 2); (2; 1); (2,2; 0,4).

⟦folio 53⟧

---
running_head:
folio:
---

We have tried to give the reader a broad range of devices and methods for solving all kinds of algebraic systems. True, we have not touched on systems of equations such as trigonometric, exponential and logarithmic ones, but the principles of their solution remain the same, with only the specifics of the corresponding functions added.

Although a number of systems are solved by standard methods, most of them require an individual approach. But even in standard situations one must think and look for the optimal way of solving.

Example 14.
$$\begin{cases} x\sqrt{y} + y\sqrt{x} = 6, \\ x^2y + y^2x = 20. \end{cases}$$

The system is symmetric, and of course it can be solved with the standard change. However, the change $x\sqrt{y} = u$, $y\sqrt{x} = v$ leads to the right result considerably faster.

Answer: (1; 4); (4; 1).

Example 15.
$$\begin{cases} x^2 - 5xy + 3y^2 = 17, \\ 2x^2 - 7xy + 4y^2 = 26. \end{cases}$$

The system is standard: it reduces to a homogeneous equation (compare with example 5). However, here it is easy to see that if we subtract the first equation from the second, we get a perfect square of a difference:
$$x^2 - 2xy + y^2 = 9,$$
whence
$$x - y = 3$$ or $x - y = -3$.

Carry this system's solution through to the end yourself.

Answer: (-5; -8); (-2; 1); (2; -1); (5; 8).

In conclusion I should like to give one piece of advice.

In solving systems, as in sport, skill is achieved by practice. So solve! The more, the better.
