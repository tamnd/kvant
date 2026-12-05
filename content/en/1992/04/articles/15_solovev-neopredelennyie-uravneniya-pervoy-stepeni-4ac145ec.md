---
id: 1992-4-solovev-neopredelennyie-uravneniya-pervoy-stepeni-4ac145ec
issue: kvant_1992_4
year: 1992
number: "4"
title: Indeterminate Equations of the First Degree
authors:
  - Соловьёв Ю. П.
rubric: shkola-v-kvante
rubric_sub: Школа в «Кванте»
page_first: 44
page_last: 48
page_labels: 42-46
lang: en
source: kvant_digital
extraction: vision
content_sha256: eb6c8074a2963890e4b9eb0002a4157d5b7d620cde045f1543bebe555f36bd65
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/04/articles/15_solovev-neopredelennyie-uravneniya-pervoy-stepeni-4ac145ec.md
source_content_sha256: c60f09db37ce4bec96d5ba954b300a95dc53038bde0268d4e088a9f770208977
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 42⟧

---
running_head:
folio:
---

Indeterminate Equations of the First Degree
Doctor of Physical and Mathematical Sciences
Yu. SOLOVEV

Existence of a solution
Indeterminate equations of the first degree in two unknowns are equations of the form
$$ax + by = c,$$
(*)

where $a, b$ and $c$ are numbers from some given set (real, rational, integer, etc.), with $a$ and $b$ not equal to zero. Solutions of the indeterminate equation (1) are any pairs of numbers ($\alpha; \beta$) belonging to the given set which satisfy the equation.

Let us first find out what the solutions of this equation look like when $a, b$ and $c$ are real numbers. Solve it for either unknown. For example, for $y$ we obtain:

$$y = \frac{c - ax}{b}.$$

This expression shows that $y$ depends uniquely on $x$, while $x$ itself can be completely arbitrary. Consequently, if $a, b$ and $c$ are real numbers, then equation (*) has an infinite set of solutions

$$(r; \frac{c - ar}{b}),$$

where $r$ is an arbitrary real number.

If $a, b$ and $c$ are rational numbers, it is natural to consider rational solutions of equation (*). Obviously they are given by the same formula $(r; \frac{c - ar}{b})$, where this time $r$ is an arbitrary rational number.

The case where the coefficients $a, b$ and $c$ are integers and one must find the integer solutions of equation (*) is much more substantial and interesting. The problem of finding integer solutions can be reformulated as follows: from the infinite set of real solutions of equation (*), pick out only the integer ones. It is clear that such a restriction considerably reduces the number of solutions.

First of all, let us find out whether it is always possible to solve the indeterminate equation (*) in integers. The following two theorems answer this question.

Theorem 1. If the constant term c of the indeterminate equation

$$ax + by = c$$

is not divisible by the greatest common divisor of the coefficients $a$ and $b$, GCD

⟦folio 43⟧

---
running_head:
folio:
---

Proof. Let $d = \text{НОД} (a; b)$, so that $a = md, b = nd$, where $m$ and $n$ are integers. Then our equation takes the form
$$mdx + ndy = c,$$
or
$$d(mx + ny) = c.$$

Assuming that there exist integers $x$ and $y$ satisfying equation (*), we obtain that the coefficient $c$ is divisible by $d$. The contradiction obtained proves the theorem.

If all three coefficients $a, b$ and $c$ have a common factor, then after cancelling it either the coefficients $a$ and $b$ may have a common factor, or $a$ and $b$ may be coprime. In the first case, by the preceding theorem, the equation has no integer solutions. In the second case we come to the following theorem.

Theorem 2. If the coefficients $a$ and $b$ of the indeterminate equation
$$ax + by = c$$
are coprime numbers, then the equation has at least one integer solution.

Proof. Without loss of generality we may assume that $a > 0$. Solving the equation for $x$, we obtain
$$x = \frac{c - by}{a}.$$

Let us prove first that if in this formula we substitute for $y$ the natural numbers less than $a$, i.e. the numbers 0, 1, 2, ..., $a - 1$, and each time perform the division, then all $a$ remainders will be distinct. Indeed, let us substitute for $y$ any two numbers $m_1$ and $m_2$ less than $a$ (from the set 0, 1, 2, ..., $a - 1$). As a result we obtain two fractions
$$\frac{c - bm_1}{a} \text{ и } \frac{c - bm_2}{a}.$$

Performing the division and denoting the incomplete quotients by $q_1$ and $q_2$, and the remainders by $r_1, r_2$, we find
$$\frac{c - bm_1}{a} = q_1 + \frac{r_1}{a}, \frac{c - bm_2}{a} = q_2 + \frac{r_2}{a}.$$

Suppose that the remainders $r_1$ and $r_2$ are equal. Then, subtracting the second equality from the first, we obtain
$$\frac{c - bm_1}{a} - \frac{c - bm_2}{a} = q_1 - q_2,$$

or
$$\frac{b(m_2 - m_1)}{a} = q_1 - q_2.$$

Since $q_1 - q_2$ is an integer, the left-hand side must also be an integer. Hence $b(m_2 - m_1)$ must be divisible by $a$. But the numbers $b$ and $a$ are coprime, therefore $m_2 - m_1$ must be divisible by $a$, i.e. the difference of two natural numbers, each of which is less than $a$, must be divisible by $a$, which is impossible. Hence $r_1$ cannot equal $r_2$, i.e. all the remainders are distinct.

So we have obtained $a$ distinct non-negative remainders less than $a$. But $a$ distinct non-negative integers not exceeding $a$ are nothing other than the numbers 0, 1, 2, ..., $a - 1$. Consequently, among the remainders there is necessarily one, and only one, equal to zero. Hence the value of $y$ whose substitution in the expression $(c - by)/a$ gives remainder 0 turns $x = (c - by)/a$ into an integer. So if $a$ and $b$ are coprime, equation (*) does indeed admit integer solutions, as was to be proved.

Theorem 1 proved above asserts that the condition GCD $(a; b) = 1$ is a necessary condition for the solvability of the indeterminate equation (*) in integers. Theorem 2 asserts that this condition is sufficient.

The first method of solution

Theorem 2 gives a practical way of finding one pair of solutions of an indeterminate equation in integers. Let, for example, the equation be given
$$7x + 5y = 232.$$

⟦folio 44⟧

---
running_head:
folio:
---

We solve this equation for the unknown with the smallest (in absolute value) coefficient, i.e. in this case for $y$:

$$y = \frac{232 - 7x}{5}.$$

We substitute into this expression for $x$ the natural numbers less than 5, i.e. 0, 1, 2, 3, 4. As a result we find:

$$x = 0, \quad y = \frac{232}{5} = 46 \frac{2}{5},$$

$$x = 1, \quad y = \frac{232 - 7}{5} = 45.$$

So one solution of the given equation has been obtained: $x = 1, y = 45$.

This method of solving an indeterminate equation is expedient to use in cases when the coefficient of one of the unknowns is small in absolute value.

As soon as one pair of integer solutions has been found, it is easy to find all the other solutions as well.

Theorem 3. The indeterminate equation

$$ax + by = c,$$

in which $a$ and $b$ are coprime numbers, admits an infinite set of integer solutions. All these solutions are given by the formulas

$$x = \alpha + bt, \quad y = \beta - at,$$

where $(\alpha; \beta)$ is some solution of equation (1), $a$ $t$ is an arbitrary integer.

Proof. Since by hypothesis the pair $(\alpha; \beta)$ is a solution of our equation, substituting $x = \alpha, y = \beta$ into the equation gives the identity

$$a \mu + b \beta = c.$$

Subtracting this identity from our equation, we have

$$a(x - \alpha) + b(y - \beta) = 0,$$

whence

$$x = \alpha + \frac{b(\beta - y)}{a}.$$

For $x$ to be an integer it is necessary that $b(\beta - y)/a$ be an integer, i.e. that the product $b(\beta - y)$ be divisible by $a$ without remainder. But $a$ and $b$ are coprime numbers; hence it is necessary for this that $(\beta - y)/a$ equal some integer. Denote this integer by $t$:

$$\frac{\beta - y}{a} = t.$$

Then $y = \beta - at$ and, consequently,

$$x = \alpha + \frac{b(\beta - y)}{a} = \alpha + bt,$$

as was to be proved.

The second method of solution

First we consider a special case. Suppose that the coefficient of one of the unknowns equals one. For example, consider the equation

$$x + by = c.$$

Hence

$$x = c - by.$$

Putting $y = 0$, we obtain for $x$ the integer value $x = c$. Consequently, one pair of solutions of the equation has the form $x = c, y = 0$. All the integer solutions are given by the formulas

$$x = c + bt, \quad y = -t.$$

Similarly, if the coefficient of $y$ equals 1, then all the integer solutions are given by the formulas

$$x = t, \quad y = c - at.$$

The general method of solving an indeterminate equation in integers is based on this remark. Indeed, if we managed to reduce the equation $ax + by = c$ to an equation in which one of the coefficients equals one, the problem would be solved. But when $a$ and $b$ are coprime numbers, such a reduction is always possible. Let, for example, the equation be given

$$17x - 37y = 55.$$

We solve this equation for the unknown with the smaller coefficient in

⟦folio 45⟧

---
running_head:
folio:
---

absolute value, in this case for $x$. We obtain
$$x = \frac{55 + 37y}{17}.$$
(1)

Separating the integer part, we find that
$$x = 3 + 2y + \frac{4 + 3y}{17}.$$

The expression obtained for $x$ consists of two parts: $3 + 2y$, which will be an integer for every integer $y$, and the fractional part $(4 + 3y)/17$. For $x$ to be an integer it is necessary to choose such integer values of $y$ for which $(4 + 3y)/17$ is an integer. Put
$$\frac{4 + 3y}{17} = t,$$
where $t$ is an arbitrary integer. From the last equality we find
$$3y - 17t = -4.$$ (2)

We solve this equation for the unknown with the smaller coefficient in absolute value, i.e. for $y$:
$$y = \frac{17t - 4}{3}.$$

Separating the integer part, we obtain
$$y = 5t - 1 + \frac{2t - 1}{3}.$$

For $y$ to be an integer it is necessary to choose such integer values of $t$ that
$$\frac{2t - 1}{3} = t_1,$$
where $t_1$ is an arbitrary integer. The last equality gives
$$2t - 3t_1 = 1.$$ (3)

Proceeding as before, we find
$$t = \frac{1 + 3t_1}{2} = t_1 + \frac{1 + t_1}{2}.$$

For the number $t$ to be an integer the following condition must hold:
$$\frac{1 + t_1}{2} = t_2,$$

where $t_2$ is an arbitrary integer. From the equality obtained it follows that
$$t_1 - 2t_2 = -1.$$ (4)

In this equation the coefficient of one of the unknowns equals one, and therefore we can solve it.

So we have obtained the following series of equations:
$$17x - 37y = 55,$$
$$3y - 17t = -4,$$
$$2t - 3t_1 = 1,$$
$$t_1 - 2t_2 = -1.$$

From equation (4) we obtain that
$$t_1 = 2t_2 - 1.$$

One of the solutions of this equation has the form
$$t_1 = -1, \quad t_2 = 0.$$

Substituting the value obtained for $t_1$ into equation (3), we find $t = -1$; substituting this value of $t$ into equation (2), we obtain $y = -7$. After substituting this value of $y$ into equation (1), we see that $x = -12$. So
$$x = -12, \quad y = -7$$

is one of the solutions of the given equation. The general formula of the solution, on the basis of Theorem 3, will have the form
$$x = -12 - 37t, \quad y = -7 - 17t,$$

where $t$ is an arbitrary number.

Let us prove that the method of solving an indeterminate equation described above always leads to integer solutions. Indeed, we obtained the following chain of equations:
1. The given equation
$$17x - 37y = 55,$$
i.e. an equation with unknowns $x$ and $y$ and coefficients $a$ and $b$ of them.
2. The equation
$$3y - 17t = -4,$$
and in general an equation with unknowns $x$ and $t$ (if $|a| > |b|$) or $y$ and $t$ (if $|a| < |b|$). Its coefficients are

⟦folio 46⟧

---
running_head:
folio:
---

$a$ (respectively $b$) and the remainder $r_1$ of dividing $a$ by $b$ (respectively $b$ by $a$).

3. The equation
$$2t - 3t_1 = 1,$$

i.e. an equation with unknowns $t$ and $t_1$. Its coefficients are: the previous remainder $r_1$ and the remainder of dividing $a$ or $b$ by $r_1$.

4. The equation
$$t_1 - 2t_2 = -1,$$

i.e. an equation with unknowns $t_1, t_2$. Its coefficients are: the previous remainder $r_2$ and the remainder of dividing $r_1$ by $r_2$. And so on.

It is seen from this that the process of solution reduces to the same sequence of operations that takes place in finding the greatest common divisor (GCD $(a; b)$) of the numbers $a$ and $b$ by the Euclidean algorithm. But the coefficients $a$ and $b$ are coprime, and therefore their greatest common divisor equals one. Consequently, continuing the series of operations indicated, we must necessarily arrive at a remainder equal to one, which will be the coefficient in one of the equations obtained. Thereby the problem reduces to the special case already known.

Equations with a larger number of unknowns

We confine ourselves to the case of an equation with three unknowns. Let
$$ax + by + cz = d$$
be such an equation, in which $a, b, c, d$ are integers and none of the numbers $a, b$ and $c$ equals zero. First of all it is necessary that the coefficients $a, b$ and $c$ do not have a common factor that does not enter into $d$, since otherwise the equation cannot be solved in integers. If these coefficients do have a common factor contained in $d$, it is removed by cancelling. As a result two cases may arise:

1) among the three coefficients $a, b$ and $c$ there are at least two that are coprime, as, for example, in the equation
$$12x + 11y + 15z = 141;$$

2) every two coefficients have a common factor, but all three are coprime; such, for example, is the equation $12x + 15y + 20z = 181$, in which GCD $(12; 15) = 3$, GCD $(12; 20) = 4$, GCD $(15; 20) = 5$.

The first case. Let $a$ and $b$ be coprime numbers. Let us transfer $cz$ to the right-hand side and apply to the equation
$$ax + by = d - cz$$

the method of solving an equation with two unknowns, regarding z temporarily as a known quantity. As a result we find
$$x = \alpha + bt, \quad y = \beta - at,$$

where $\alpha$ and $\beta$ are polynomials of the first degree in $z$. Giving $z$ and $t$ arbitrary integer values, we obtain all the integer solutions of equation (**).

The second case. Let now there be no coprime pair among the coefficients $a, b$ and $c$. Let $h = \text{НОД} (a; b)$ and let $a', b'$ be the quotients of dividing $a, b$ by $h$. Then equation (**) takes the form
$$ha'x + hb'y + cz = d,$$
whence
$$a'x + b'y = \frac{d - cz}{h}.$$

For the left-hand side to be an integer it is necessary that $(d - cz)/h$ be equal to some integer $t$. Consequently,
$$a'x + b'y = t,$$
(5)
$$cz + ht = d.$$

But GCD $(a'; b') = 1$, and therefore equation (5) has integer solutions of the form
$$x = \alpha + b't', \quad y = \beta - a't'$$,

(Conclusion on p. 55)
