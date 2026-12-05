---
id: 2025-10-zaslavskiy-o-krepkom-chae-i-drugih-zadachah-9db29108
issue: kvant_2025_10
year: 2025
number: "10"
title: On Strong Tea and Other Problems
authors:
  - Заславский А. А.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 37
page_last: 44
page_labels: 35, 36, 37, 39, 40, 41, 42
lang: en
source: kvant_digital
extraction: vision
content_sha256: 558f7983b090c66c9be4e5eb58538eacee4ad59674b887c67505ed26dc6bdc03
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/10/articles/07_zaslavskiy-o-krepkom-chae-i-drugih-zadachah-9db29108.md
source_content_sha256: 19a0330694bcf90b6d091b71403c64ca6d67964f92c3468b252c0689c56a9123
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 35⟧

MATHEMATICAL CIRCLE

On Strong Tea and Other Problems

A. ZASLAVSKY

"She doesn't want more tea," said the March Hare.
"You surely mean to say that she doesn't want less tea," replied the Hatter.

L. Carroll. Alice in Wonderland

Statement of the problem

Consider the following problem.
Problem. There are two identical glasses, each holding half a glass of tea of concentrations $a_1$ and $a_2$ respectively, and a cup containing half a glass of water. The water from the cup

is poured out into the glasses, after which the same amount of liquid is poured from each glass back into the cup. What is the maximum concentration of tea that can be obtained in the cup?

At first glance it seems best to pour all the water into the glass with the stronger tea. However, this is true only when the concentration of tea in one glass is more than four times the concentration in the other. For example, if the initial concentrations are 80% and 25%, then pouring all the water into the first glass gives a concentration of 40%, while if the water is divided between the glasses in the ratio of about 0,924:0,076, the concentration of tea in the cup rises to 40,2%.

The problem becomes still more interesting with a larger number of glasses. For example, if there are three glasses with tea concentrations of 80%, 40% and 25%, then the maximum strength of tea in the cup, equal to 42,3%, is reached if about 0,757 of the cup is poured into the first glass and the rest of the water into the second.

In this article we give the solution of the problem for the general case, when there are $n$ glasses

⟦folio 36⟧

---
running_head:
folio:
---

with tea concentrations $a_1, \ldots, a_n$. We assume that $a_1 \geq a_2 \geq \ldots \geq a_n$.

Solution of the problem

First we find the concentration of tea in the cup. Take the volume of liquid in each glass to be 1 and denote the volume of water poured into the $i$-th glass by $x_i$. Then after the pouring the volume of liquid in this glass becomes $1 + x_i$, and so the concentration of tea falls to $a_i / (1 + x_i)$. Therefore the amount $x_i$ of liquid poured from this glass back into the cup will contain $g_i(x_i) = a_i x_i / (1 + x_i)$ of tea, and the total concentration of tea in the cup will be $g_1(x_1) + \ldots + g_n(x_n)$. Thus we need to find the maximum value of the function $g_1(x_1) + \ldots + g_n(x_n)$ for values $x_1, \ldots, x_n$ satisfying the conditions
$$x_i \geq 0, x_1 + \ldots + x_n = 1.$$
Looking at the graph of the function $g_i(x_i)$ (see the figure), it is easy to verify that this function is increasing, but its derivative $g_i'(x_i) = a_j / (1 + x_i)^2$ decreases. The last property means that the functions $g_i$ are concave, and therefore their sum is also a concave function.

We shall not give a rigorous definition of concave functions. We say only that geometrically concavity means that the segment joining any two points of the graph of the function lies below the graph. This also holds for concave functions of several variables.

Concave functions have the following important property.

**Theorem.** A concave function defined on a convex, closed (that is, containing its boundary), bounded set attains its maximum value at a unique point.

Applied to our problem, this means that there is a unique set of variables $(x_1, \ldots, x_n)$ at which the maximum strength of tea is attained. Let us investigate its properties.

**Lemma 1.** If in the optimal set the variables $x_i, x_j$ are positive, then
$$g_i'(x_i) = g_j'(x_j).$$

**Proof.** Denote the sum $x_i + x_j$ by $c$ and consider the function $h(x) = g_i(x) + g_j(c - x)$. Its derivative is $h'(x) = g_i'(x) - g_j'(c - x)$. If $g_i'(x_i) \neq \neq g_j'(x_j)$, then $h'(x_i) \neq 0$ and the function $h$ cannot attain a maximum at the point $x_i$. Then the function $g_1(x_1) + \ldots + g_n(x_n)$ also cannot attain a maximum at the set $(x_1, \ldots, x_n)$.

From Lemma 1 it follows that the values of the derivatives $g_i'(x_i)$ are equal for all positive variables $x_i$. Denote their common value by $k$.

**Lemma 2.** If $x_j = 0$, then $g_j'(x_j) \leq k$.

The proof of Lemma 2 is similar to the proof of Lemma 1: if $x_i > 0$, $x_j = 0$ and $g_j'(x_j) > g_i'(x_i)$, then by increasing the value of $x_j$ and decreasing the value of $x_i$ by the same amount, we can increase the value of $g_1(x_1) + \ldots + g_n(x_n)$.

From Lemmas 1 and 2, taking into account that $g_i'(x_i) < g_i'(0) = a_i$ and $a_1 \geq a_2 \geq \ldots \geq a_n$, it follows that the optimal set $(x_1, \ldots, x_n)$ has the following form. For some $m \leq n$
$$x_1, \ldots, x_m > 0,$$
$$x_{m+1} = \ldots = x_n = 0,$$
$$x_1 + \ldots + x_m = 1,$$
$$g_i'(x_1) = \ldots = g_m'(x_m) \geq a_{m+1}.$$

It remains to determine the value of $m$ and the variables $x_1, \ldots, x_m$. Denoting, as before, $g_i'(x_1) = k$, we obtain
$$\frac{a_i}{(1 + x_i)^2} = k, \quad i = 1, \ldots, m,$$
$$x_i = \sqrt{\frac{a_i}{k}} - 1,$$
$$x_1 + \ldots + x_m = \frac{\sqrt{a_1} + \ldots + \sqrt{a_m}}{\sqrt{k}} - m = 1,$$
$$\sqrt{k} = \frac{\sqrt{a_1} + \ldots + \sqrt{a_m}}{m + 1},$$
$$x_i = \frac{(m + 1)\sqrt{a_i}}{\sqrt{a_1} + \ldots + \sqrt{a_m}} - 1.$$

From the condition $x_m > 0$ we obtain that $\sqrt{a_m} > \left(\sqrt{a_1} + \ldots + \sqrt{a_m-1}\right)/m$, and from the condition

⟦folio 37⟧

---
running_head:
folio:
---

$g'_m(x_m) \geq a_{m+1}$ that $\sqrt{a_{m+1}} \leq \left( \sqrt{a_1} + \ldots + \sqrt{a_m} \right)/m$.
This determines $m$ uniquely and allows us to formulate the following algorithm for solving the problem.

1. Compute the quantities $b_i = \sqrt{a_i}$ and $s_i = (b_1 + \ldots + b_{i-1})/i$.

2. Find the smallest $m$ for which $b_{m+1} \leq s_{m+1}$.

3. Put $x_{m+1} = \ldots = x_n = 0$ and compute the values $x_1, \ldots, x_m$ by the formulas given above.

In particular, applying this algorithm to the examples given at the beginning of the article, we obtain the stated answers.

Discussion

The problem of maximizing the strength of tea does not look very natural. However, many applied problems are described by similar mathematical models. For example, suppose a limited resource has to be distributed among $n$ enterprises producing some good, and if the $i$-th enterprise is allocated the resource $x_i$, then the profit obtained from this enterprise is $g_i(x_i)$, where $g_i$ is an increasing and (as a rule) concave function. Then the problem of maximizing the total profit has the same form as the one we considered, and its solution also satisfies Lemmas 1 and 2, since in proving these lemmas we used only the concavity of the functions $g_i$. Moreover, if the enterprises are ordered by decreasing values of $g'_0(0)$, then the optimal solution is to distribute the resource among the first $m$ enterprises for some $m \leq n$.

One can consider a more general problem: there is a certain sum $S$ of money that can be spent on buying $n$ products, with the prices of the products $p_1, \ldots, p_n$ fixed. Each set $(x_1, \ldots, x_n)$ of products is characterized by a certain utility, and if all variables except $x_i$ are fixed, the utility is an increasing but concave function of $x_i$. The derivative of this function is called the *marginal utility* of the $i$-th product. The formal statement reduces to finding the set of products that maximizes utility and satisfies the conditions

$x_j \geq 0$,
$p_1x_1 + \ldots + p_nx_n \leq S$.

In the particular case when $p_1 = \ldots = p_n = 1$ and the utility of the set $(x_1, \ldots, x_n)$ is $g_1(x_1) + \ldots + g_n(x_n)$, we obtain the problem we have considered. Arguing as in the proof of Lemma 1, we obtain the following statements.

**Lemma 1'.** For a set that maximizes utility, the marginal utilities of the products bought are proportional to their prices.

This statement is called the *principle of marginal utility*. Speaking informally, the last kopeck spent on each of the products brings the same utility. In the general case the problem of finding the maximum value of a concave function defined on a convex, closed, bounded set is called a *convex programming problem*. There are many methods that solve such problems efficiently. A significant part of these methods is based on the *Kuhn-Tucker theorem*, which describes the properties of the optimal solution. Our Lemmas 1 and 2 are the result of applying this theorem to the problem under consideration.

The author thanks I. Sonin and Ya. Malinovsky, who drew his attention to the problem considered and kindly allowed him to use their materials.

⟦folio 39⟧

---
running_head:
folio:
---

Note that the expression obtained coincides exactly with the field strength created at the point $P$ by a small piece of a circular arc of radius $h$ with linear charge density $\lambda$ (Fig. 3). Since each small piece of the segment can be matched with its own piece of the circular arc with the same field, then by the superposition principle the field strength at the point $P$ always coincides with the field strength of the whole segment (in both magnitude and direction).

Fact 2. The field strength of the segment $AB$ is directed along the bisector of the angle $APB$.

Proof. We use Fact 1: the field strength of the segment coincides with the field strength of the corresponding arc. From symmetry considerations it is clear that the field strength of a circular arc at its center of curvature is directed along the bisector of the angle, since the bisector is the axis of symmetry of the arc (Fig. 4). One can prove it in more detail: consider small pieces of the arc symmetric about the bisector and note that the components of the field strength perpendicular to the bisector cancel.

Fact 3. The field strength of a circular arc of radius $R$ with linear charge density $\lambda$ and angular size $\alpha$ at the center of curvature of the arc is equal to

$$E = \frac{2k\lambda}{R}\sin \frac{\alpha}{2}.$$

Proof. We use the superposition principle and the method of superposition of distributions. Let an arc with linear charge density $+\lambda$ create at its center of curvature a field $E_+$ directed along the bisector of the angle $\alpha$. Rotate the arc by a small angle $\Delta\alpha$ and charge it with the same linear density in magnitude but with the opposite sign, that is, with density $-\lambda$. Clearly the field strength of the new arc will be the same in magnitude: $E_- = E_+$, but its direction changes by $180^\circ$ owing to the change of the sign of the charge and by $\Delta\alpha$ owing to the ordinary rotation of the arc. Now superpose these two charge distributions on each other, as shown in Figure 5.

Fig. 5

The total field $E_c$ for this distribution can be found from the field strengths $E_-$ and $E_+$. Note that the triangle made up of the vectors $\vec{E}_+$, $\vec{E}_-$ and $\vec{E}_c$ is isosceles ($E_+ = E_- = E$) and its base is equal to

$$E_c = 2E \sin \frac{\Delta\alpha}{2} \approx E\Delta\alpha.$$

(Here we used the smallness of the angle $\Delta\alpha$ and the approximate formula $\sin \Delta\alpha \approx \Delta\alpha$).

On the other hand, the new charge distribution can be represented as a superposition of two point charges $+\Delta q$ and $-\Delta q$, where $\Delta q = \lambda R\Delta\alpha$. The total field $E_c$ can be expressed through the field strengths of the point charges $E_{T+}$ and $E_{T-}$, where

$$E_{T} = E_{T+} = E_{T-} = \frac{k\Delta q}{R^2} = \frac{k\lambda\Delta\alpha}{R}.$$

The triangle of the new field strength vectors is also isosceles, therefore

$$E_c = 2E_{T} \sin \frac{\alpha}{2} = 2\frac{k\lambda\Delta\alpha}{R} \sin \frac{\alpha}{2}.$$

We have expressed the same field strength $E_c$ in two different ways. Therefore we have the equality

$$E\Delta\alpha = \frac{2k\lambda\Delta\alpha}{R} \sin \frac{\alpha}{2}$$

⟦folio 40⟧

---
running_head:
folio:
---

and finally the required field strength $E$ is found:

$$E = \frac{2k\lambda}{R} \sin \frac{\alpha}{2}.$$

Fact 4 (without proof). The equipotential surfaces of an electrostatic field are perpendicular at every point to the field lines of the field strength vector.

Fact 5. The equipotential surface of a uniformly charged segment is an ellipsoid of revolution with foci at the ends of the segment.

Proof. Let us find the equipotential surface of the segment $AB$ passing through an arbitrary point $P$ of space. As we have already proved, the field strength of the electrostatic field at the point $P$ is directed along the bisector of the angle $APB$ (Fig. 6). The equipotential surface at this point is perpendicular to the bisector. It remains to find a surface whose tangent plane at every point is perpendicular to the bisector of the angle subtended by the segment.

Fact 6. The optical property of the ellipse (without proof). If a ray is emitted from one focus of an ellipse, then after reflecting from the surface of the ellipse it passes through the other focus (Fig. 7). In other words, the bisector of the angle $F_1PF_2$ (where $F_1, F_2$ are the foci of the ellipse and $P$ is a point on the ellipse) coincides with the normal to the surface at the point $P$.

Using the optical property of the ellipse, we easily conclude that the equipotential surface of a uniformly charged segment is an ellipsoid of revolution with foci at the ends of the segment.

The field of an ellipsoid of revolution

Fact 7. The uniqueness theorem (or the method of images; without proof). Suppose there is a system of charges $\{q\} + \{q'\}$, where $\{q\} = \{q_1, q_2, \ldots, q_n\}, \{q'\} = \{q'_1, q'_2, \ldots, q'_m\}$.

Let us draw mentally an equipotential surface $S$ (on which the potential takes the same value $\varphi = \varphi_0$) dividing space into two regions: I and II. In these regions lie the groups of charges $\{q\}$ and $\{q'\}$ respectively (Fig. 8).

The field in region I is uniquely determined by the charges $\{q\}$ and the value of the potential $\varphi = \varphi_0$ on the boundary between the regions. In other words, the field in this region (and only here!) does not change if the system of charges $\{q'\}$ is replaced by another system $\{q''\}$, provided that this new system creates (together with the charges $\{q\}$) on the surface $S$ the same potential $\varphi = \varphi_0$. This means that to calculate the field in region I one can, for example, replace the group of charges $\{q'\}$ by a conducting surface having the potential $\varphi = \varphi_0$.

And conversely, if there is a group of charges $\{q\}$ and a conducting surface $S$ with potential $\varphi = \varphi_0$, then to calculate the field one can replace this surface by such a group of charges $\{q'\}$ which together with the charges $\{q\}$ creates at the points of the surface $S$ the required potential $\varphi = \varphi_0$. The fictitious charges $\{q'\}$ are in this case called the images of the charges $\{q\}$, and the proposed replacement of the surface by a group of charges is the method of images.

With the help of the uniqueness theorem one can calculate, for example, the force of attraction between a conducting sphere and a point charge, or between a conducting infinite plane and a point charge. These problems are fairly well known

⟦folio 41⟧

---
running_head:
folio:
---

and are described in the literature (see, for example, the article by A. Chernoutsan "The method of electric images" in Kvant No. 1 for 1996).

The proof of the uniqueness theorem in the general case is impossible without knowledge of differential equations. In the appendix to this article we give a proof in one particular case, which repeats in idea the proof of the general case and is accessible to schoolchildren.

Fact 8. Gauss's theorem (without proof). The flux of the field strength vector through an arbitrary closed surface $S$ is equal to the algebraic sum of the charges enclosed inside this surface, divided by $\varepsilon_0$:

$$\Phi_E = \sum_S E_i \Delta S_i \cos \alpha_i = \frac{Q}{\varepsilon_0}.$$

Fact 9. Yet another problem on the method of images. The field strength of a conducting ellipsoid of revolution with charge $Q$ and distance between the foci $F_1F_2 = 2L$ in the external space coincides with the field strength of a uniformly charged segment $F_1F_2$ with linear charge density $\lambda = Q/(2L)$.

Proof. We use Fact 7. The surface of the ellipsoid is equipotential, since it is conducting. If we find such a charge distribution inside the surface $S$ that the potential on the surface $S$ remains unchanged, then the field strength outside this surface will not change. By Fact 5 the equipotential surface of a uniformly charged segment is an ellipsoid of revolution with foci at the ends of the segment. To satisfy the conditions of the uniqueness theorem it remains to fit the linear charge density of the segment $\lambda$ so that the potential from the segment and the potential from the charges on the conducting ellipsoid turn out to be the same. But instead of calculating the potential of the conducting ellipsoid (and this is really hard), let us use another method.

We know that for a suitable choice of the linear charge density of the segment $\lambda$ the field strength at any point outside the ellipsoid will be the same for the charge of the segment and for the charges of the ellipsoid itself. Let us write Gauss's theorem for a closed surface lying outside the ellipsoid (Fig. 9) in two cases:

$$\Phi_E^{\text{ellipsoid}} = \frac{q_{\text{ellipsoid}}}{\varepsilon_0}, \Phi_E^{\text{segment}} = \frac{q_{\text{segment}}}{\varepsilon_0}.$$

Since the field strengths of the ellipsoid and of the segment coincide, the fluxes of the field strength vector are also equal, therefore

$$q_{\text{ellipsoid}} = q_{\text{segment}}, \lambda = \frac{Q}{2L}.$$

So we have learned to calculate the field strength of a conducting ellipsoid at any point of space. In general this is a very hard problem, for we do not know how the charges are distributed over the surface of the conducting ellipsoid. How they are distributed we do not know, but what field they create we do know! Not an uncommon situation in electrostatics.

Fact 10. Geometry of the ellipse (without proof). Consider an ellipsoid of revolution with semi-axes $a, b = c$. Since it is known that the length of the segment is equal to the distance between the foci of the ellipse, then for a segment of length $F_1F_2 = 2L$ the relation

$$L = ae,$$

holds, where $e$ is the eccentricity of the ellipse.

Fact 11. The potential of a conducting ellipsoid with charge $Q$, distance between the foci $F_1F_2 = 2L$ and eccentricity $e$ is given by the expression

$$\varphi = \frac{kQ}{2L} \ln \frac{1+e}{1-e}.$$

Proof. Using Fact 9, we obtain that it suffices to compute the potential

⟦folio 42⟧

---
running_head:
folio:
---

of the corresponding uniformly charged segment with linear charge density $\lambda = Q/(2L)$ at an arbitrary point of the ellipsoid. Since we can choose for ourselves the point on the surface of the ellipsoid at which we compute the potential, it is natural to choose the most convenient one. Consider the point $X$ lying on the major axis of the ellipsoid. By the superposition principle,

$$\varphi_X = \sum_{\text{along the segment}} \Delta \varphi_i = \sum_{\text{along the segment}} \frac{k \lambda \Delta r_i}{r},$$

where $\Delta \varphi_i$ is the potential created by a small piece of the segment of length $\Delta r_i$. Unfortunately, this sum cannot be computed without integration. Using elements of higher mathematics, we obtain

$$\varphi_X = \sum_{\text{along the segment}} \frac{k \lambda \Delta r_i}{r} = \int_{a-L}^{a+L} k \lambda \frac{dr}{r} = k \lambda \ln \frac{a+L}{a-L} = \frac{kQ}{2L} \ln \frac{1+e}{1-e}.$$

Finale. The energy of a conducting ellipsoid

At last we are ready to answer the main question of this article: what is the energy of a conducting ellipsoid of revolution equal to? Obviously the energy of the ellipsoid is

$$W_{\text{ellipsoid}} = \frac{\varphi Q}{2} = \frac{kQ^2}{2L} \ln \frac{1+e}{1-e}.$$

And it differs from the energy of the sphere by a factor of

$$\frac{W_{\text{ellipsoid}}}{W_{\text{sphere}}} = \frac{R}{2L} \ln \frac{1+e}{1-e}$$

Appendix. Proof of the uniqueness theorem in a simple case

**Theorem.** Suppose there is a system of charges $\{q\} + \{q'\}$, where

$$\{q\} = \{q_1, q_2, \ldots, q_n\}, \{q'\} = \{q'_1, q'_2, \ldots, q'_m\}.$$

Let us draw mentally a closed equipotential surface $S$ (on which the potential takes the same value $\varphi = \varphi_0$) dividing space into two regions: I and II. In these regions lie the groups of charges $\{q\}$ and $\{q'\}$ respectively (see Fig. 8). The field in region I is determined only by the potential of the boundary $S$ and the charges $\{q'\}$ in this region. And conversely, if there is a group of charges $\{q\}$ and a conducting surface $S$ with potential $\varphi = \varphi_0$, then to calculate the field one can replace this surface by such a group of charges $\{q'\}$ which together with the charges $\{q\}$ creates at the points of the surface $S$ the required potential $\varphi = \varphi_0$. The fictitious charges $\{q'\}$ are in this case called the images of the charges $\{q\}$.

**Lemma.** If there are no charges inside a closed equipotential surface, then the field inside this surface is zero.

**Proof of the lemma.** Suppose the contrary. Let there be a point inside the surface at which the field strength is nonzero. Then there is also a field line passing through this point. But this field line cannot begin and end inside this surface, since there are no charges there. So it can only cross this surface. But if it crosses the surface, consider the work of moving a point charge around a closed contour: we go along the field line (the electric field does some work there), and then close the contour by going along the equipotential surface (the work of the electric field on this part is zero). We have found a closed contour along which the work of the electric field is not zero, a contradiction with the potential nature of the field.

**Proof of the theorem.** Let us show that if we take another distribution of external charges $\{Q'\}$ that keeps the potential of the surface $S$ the same, then the field in region I does not change.

Let there be two charge distributions, $\{q\} + \{q'\}$ and $\{q\} + \{Q'\}$, creating the same equipotential surface $S$ with potential $\varphi = \varphi_0$. Subtract the second charge distribution from the first, that is, consider the distribution

$$\left(\{q\} + \{q'\}\right) - \left(\{q\} + \{Q'\}\right).$$

It is clear that when all charges are multiplied by $(-1)$ the field strength at every point of space remains the same in magnitude, and its direction changes to the opposite. Note that the surface $S$ remains equipotential (moreover, the potential on it is zero). There are no charges inside this surface, therefore the field strength inside it is zero. Consequently the field strength at every point inside from the first charge distribution $\left(\{q\} + \{q'\}\right)$ coincides with the field strength from the second charge distribution $\{q\} + \{Q'\}$, which was to be proved.
