---
id: 2025-10-protasov-tihomirov-kuda-krivaya-vyivedet-9b183aa2
issue: kvant_2025_10
year: 2025
number: "10"
title: Where Will the Curve Lead?
authors:
  - Протасов В. Ю.
  - Тихомиров В. М.
rubric: osnovnye-stati
page_first: 4
page_last: 25
page_labels: 3, 4, 10, 11, 12, 13, 15, 16, 17, 19, 21, 23
lang: en
source: kvant_digital
extraction: vision
content_sha256: 01650c25907575e16f69253874e83523a4c12248da34f953424737d8f04d6bbc
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/10/articles/03_protasov-tihomirov-kuda-krivaya-vyivedet-9b183aa2.md
source_content_sha256: 2c3497137764207da6bc0cac8cd77ea3929f72d91e14b68c7125e8ff776495b4
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Where Will the Curve Lead?
V. PROTASOV, V. TIKHOMIROV

We begin with a simple optimization problem, and one from physics, not mathematics. The curves it deals with will lead us to Plateau's problem on minimal surfaces, to the optimal shape of an arch in architecture, and to a model of non-Euclidean geometry. The same device appears everywhere, one formulated more than three centuries ago to solve a quite different problem.

Along what curve does sound travel?

Many years ago one of the authors of this article wrote a city physics olympiad. He did not take first place, but the trip was not in vain: one problem stayed in his memory. It was number 2 and concerned a sound signal propagating in water, where the speed of sound depends on depth. The tenth-graders who diligently solved it did not suspect how deep (in every sense) the connections of this problem are. We are not even sure that its own author knew. From it there is one step to the famous optical principle in the theory of extrema, which has a mass of applications in other sciences. We shall derive this principle and unhurriedly trace its various applications, occasionally turning aside to history and to possible generalizations. But first we state the problem itself (we have changed the wording a little).

Problem. It is known that in the world's oceans the speed of sound in water under normal conditions increases with depth by the formula $v(h) = 1450 + 0,0167h$. Determine the maximum depth reached by a directed powerful sound signal emitted at an angle of $15^\circ$ to the surface of the water. The law of refraction of sound waves is analogous to the law of refraction of light.

DOI: https://doi.org/10.4213/kvant20251001

Solution. Let us divide the water into many thin horizontal layers, and within each layer take the speed to be constant. Then the sound signal will have the form of a broken line, its $k$-th segment will pass through the $k$-th layer and cross it at an angle $\alpha_k$ (fig. 1). Writing the law of re-
Fig. 1
fraction at the boundary of the layers, we get $\frac{\cos \alpha_{k+1}}{\cos \alpha_k} = \frac{v_{k+1}}{v_k}$, where $v_k$ is the speed in the $k$-th layer.
In its familiar form the law of refraction, or Snell's law, is written with the sines of the angles to the normal, which of course is the same thing. Let us rewrite it in the form $\frac{\cos \alpha_{k+1}}{v_{k+1}} = \frac{\cos \alpha_k}{v_k}$. Then by induction we conclude that the ratio $\frac{\cos \alpha_k}{v_k}$ is the same for all layers. At the maximum depth $h$ we have $\alpha_N = 0$. We get the equation $\frac{\cos \alpha_N}{v_N} = \frac{\cos \alpha_1}{v_1}$, in which $v_1 = 1450$, $\alpha_1 = 15^\circ$ and $v_N = 1450 + 0,0167h$. Substituting the known quantities, we find the answer: $h = 3063$ m.

The formula given in the statement is a somewhat simplified Wilson formula. It holds at low temperature and nor-

⟦folio 3⟧

---
running_head:
folio:
---

mal salinity of the water. A distance of 3
kilometres should not trouble us. In water,
sounds of moderate intensity can propagate
15-20 kilometres, and
powerful signals more than 100 km.
The signal does not reach the bottom not because it
dies away, but because it goes along a curve.
We shall be interested not in the maximum
depth, but in the shape of the trajectory and (what is
especially important!) the time taken to traverse it.
If we take arbitrary points $A$ and $B$ on the trajectory, then the arc between them
will be the curve of least time in which
one can get from $A$ to $B$ with the speed
$v(h)$ computed by Wilson's formula.
We know this from optics: light (here
sound) always goes along the path of
least time, and this path corresponds to the law of refraction. We shall use this law.

The optical method
So a directed sound signal
goes along a trajectory that gives the least time. And what if the speed of sound
at depth were computed not by
Wilson's formula but by some other formula? The answer
would be different, but the principle of the solution
would remain the same. Representing the medium as
a union of thin layers, we get
that the ratio of the cosine of the angle of inclination of the trajectory and the speed of sound is constant along the whole
path. Thus this ratio is an invariant of the trajectory. Substituting
various formulas for the speed of sound,
we shall obtain solutions of many extremal
problems that no longer have anything to do with optics.
We shall pass from sound rays to the light rays more
familiar to us and consider
the standard coordinate plane.
The plane is made of an arbitrary medium,
whose refractive index depends
only on the distance to the $x$ axis. Thus the speed of light at an arbitrary
point $(x; y)$ equals $v(y)$, this function is
given. We shall regard it as differentiable,
i.e. the refractive index changes
gradually. Suppose a material
point wants to get from a given point $A$
to a point $B$ in the least time, with the
speed at each moment of time equal to

the value of the function $v(y)$. As we know,
it must move along the trajectory of a ray
of light, and this trajectory can be described
with the help of the invariant $\frac{\cos \alpha}{v(y)} = \text{const}$, where $\alpha$ is the
angle at which the trajectory crosses
the horizontal line at the point $(x; y)$
(fig. 2). This angle of course depends on the
point, and it would be more correct to write $\alpha(x)$.
We shall assume that the trajectory
is the graph of some function
$y = f(x)$. Then $\alpha = \alpha(x) - \text{angle}$ that
the tangent to the graph makes with the $x$ axis at the
point $(x; f(x))$.

Among all functions $f(x)$ whose graph joins two given points of the plane, we must find the one for which motion along the graph takes the least time.

Theorem 1. The function $y = f(x)$ corresponding to the minimum time of motion along the graph with speed $v(y)$
has the property $\frac{\cos \alpha}{v(y)} = \text{const}$.

Proof. If the function $f$ is monotonic, then at each point of its graph the law of refraction of light must hold, which, as we already know, leads to the stated formula. In the general case we split the graph into intervals of monotonicity.

The ratio $\frac{\cos \alpha}{v(y)}$ changes continuously and is constant on each interval, hence it is constant along the whole path. The theorem is proved.

Before passing to extremal problems, let us make the rules precise. This is important!
Constancy of the ratio of the cosine to the speed is only a necessary condition of optimality, not a sufficient one. We shall not compute all the curves for which this condition holds, and we shall not prove optimality. That would take us

⟦folio none⟧

---
running_head:
folio:
---

too far into the calculus of variations. There may be several such curves, and we shall (without proof) choose the one on which the least time is attained. Finally, let us exclude from consideration the trivial case $f(x) = \text{const}$, when the graph is a horizontal line. In this case $\cos \alpha = 1$ and the speed $v(y)$ is constant, since the ordinate $y$ is constant. Therefore the invariance property holds. However, in most problems this exceptional case does not give the minimum value and is not considered. Thus we shall always assume that $f$ is not identically constant on any interval, i.e. the curve contains no horizontal segments.

As is usual in analysis, we shall say that a nonzero number $a$ is "almost equal" to a number $b$ if their difference is much smaller than $a$. Likewise for variable quantities $a, b$: if both tend to zero, then "$a$ is almost equal to $b$" means that the ratio $(a-b)/a$ tends to zero.

Rules of the setup. Let us begin!

The brachistochrone once more

The story of the curve of fastest descent is described in detail in articles and books. Many regard it as one of the turning points in the history of all mathematics. It is from the brachistochrone problem that modern calculus of variations derives. It demonstrated the power of mathematical analysis, which was then only winning its rights. Kvant too has turned to this subject [1]. We cannot bypass it now either, since it was then that Johann Bernoulli (1667–1748), the same who discovered the law in the theory of incompressible fluid, first applied the optical method. He applied it, one might say, to the point: in his case the quantity $v(y)$ was indeed a speed, although not of light but of a material point. Later we shall see that a still higher level of abstraction is possible, in problems that no longer have anything to do with motion.

In June 1696 Johann Bernoulli published in the journal «Acta Eruditorum» a note with the intriguing title: «A new problem, to whose solution mathematicians are invited».

Bernoulli's problem. In a vertical plane points $A$ and $B$ are given. Along what curve must a point move under the action of its own weight alone, so that, starting from $A$, it reaches B in the least time?

Galileo already understood that the straight path, although it is the shortest, does not give the solution. Experimentally he established that the path along an arc of a circle will be quicker. It is not clear whether he supposed that it is precisely an arc of a circle that gives the fastest descent. Johann Bernoulli found the curve of fastest descent and encoded the answer under the word «brachistochrone», in Greek «shortest time». The problem received five solutions, all correct. They were the author's own; the others came from Leibniz, L'Hôpital, from his own brother Jakob Bernoulli, and the last to arrive was an anonymous letter. In it, however, the author was recognised at once by the flawless style: Isaac Newton, «as one knows the lion by his claws».

Everyone liked Bernoulli's own solution as the most elegant and unexpected. He proposed to replace the motion of the point by the propagation of a ray of light in an inhomogeneous medium. The refractive index of the medium is chosen so as to correspond to the speed of the point at the given height. The latter is easily computed from the law of conservation of energy. Bernoulli did not write out the invariant $\frac{\cos \alpha}{v}$ explicitly, but found the solution from geometric considerations. The answer, hidden under the pseudonym «brachistochrone», turned out to be an arc of a cycloid, the curve described by a point of a circle rolling without slipping along a straight line. Here the given horizontal line passes through the point $A$. Any point $B$ located below $A$ can be joined to $A$ by an arch of such a cycloid, and in only one way. In figure 3 the points $A$ and $B$ lie almost at the same height. To travel from $A$ to $B$ along the cycloid, one must first dive into

⟦folio 4⟧

---
running_head:
folio:
---

a deep pit and then rise to the point $B$. It turns out that this paradoxical path gives the shortest time!

The optical method here looks quite natural. The speed at height $y$ is computed from the law of conservation of energy $\frac{mv^2}{2} + mgy = const$. We placed the origin of coordinates at the point $A$, so the height $y$ will be negative. The constant equals zero, since we start from $A$ with zero speed. Consequently $v(y) = \sqrt{-2gy}$. Now let us test Theorem 1. Since we know the answer, we shall simply prove that the cycloid satisfies the invariance condition $\frac{\cos \alpha}{v(y)} = const$.

Solution of Bernoulli's problem. A circle of radius $R$ rolls along the $x$ axis, touching it from below (fig. 4). An arbitrary point $M$ of the circle describes an arc of the cycloid from the point $A$ to $B$. Its velocity $v$ at each moment of time is directed along the tangent to the cycloid. Denote by $C$ the centre of the circle, and by $u$ the speed with which it moves (the letter $v$ is already taken). Note that the speeds $u$ and $v$ are not constant; at each point of the cycloid they are different. We know only that $v(y) = \sqrt{-2gy}$. Now we shall relate these quantities by an equation.

The motion is without slipping, so the point $M$ moves with the same speed $u$ relative to the centre $C$, and this velocity is directed along the tangent to the circle. By the principle of addition of velocities, the resulting velocity of the point $M$ is the sum of these two velocities. We find the sum by the parallelogram rule, the parallelogram being in this case a rhombus. The velocity is directed along the diagonal $MF$ of the rhombus, so $\alpha = \angle DMF$ is the angle between the velocity and the $x$ axis. The diagonal of a rhombus is its bisector, hence $\angle DME = 2\alpha$. Finally, $ME$ is tangent to the circle, so $\angle EMC = 90^\circ$. The ordinate of the point $M$ equals

$$y = -R\left(1 + \sin\left(90^\circ - 2\alpha\right)\right) = -2R\cos^2\alpha,$$

whence

$$v(y) = \sqrt{-2gy} = 2\sqrt{gR}\cos\alpha.$$

Thus

$$\frac{\cos\alpha}{v(y)} = \frac{1}{2\sqrt{gR}} = const,$$

consequently the cycloid satisfies the condition of Theorem 1 and the problem is solved.

In the brachistochrone problem the least time is sought. Now we take one more step and shall minimize other quantities: area, potential energy, distances. Remarkably, the optical method arises there too.

Plateau's problem

We shall apply the optical method to the minimization of areas. This will be done by a special choice of the speed function $v(y)$.

Consider the following problem. A bounded set $V$ is given in space; it is required to wrap its surface with the least area. In other words, among all closed surfaces containing $V$ one must find the one whose area is minimal. We shall denote this surface by $S$, and by the same symbol its area. The condition allows the surface to be disconnected, i.e. to consist of several pieces.

If the set $V$ consists of a finite number of points, then it can be covered by a surface

⟦folio none⟧

---
running_head:
folio:
---

of a circular sector with centre $E$ and some angle, the distance from $E$ to the midpoint of $CD$. Subtracting the areas of the outer and inner circular sectors, we get
$$\frac{\gamma}{2}\left(d + \frac{r}{2}\right)^2 - \frac{\gamma}{2}\left(d - \frac{r}{2}\right)^2 = \gamma dr.$$
Note that $\gamma d$ is the length of an arc of a circle with centre $E$ and radius $d$. This arc is obtained (as a result of unrolling the ring) from the circle of rotation of the midpoint of the segment $CD$ about the $x$ axis. The length of this circle is $2\pi m$, therefore $\gamma d = 2\pi m$. So in this case too the area of the ring is $2\pi mr$.

We see that the area of one ring in both cases is $2\pi mr$. Now we make the main step: we find the speed $v$ at which the time of traversing the segment $CD$ is numerically equal to the area of the ring. This is simple: the area equals $2\pi mr$, and the time equals $\frac{r}{v}$. Thus $\frac{r}{v} = 2\pi mr$, whence $v = \frac{1}{2\pi m}$. So a point moving with speed $v = \frac{1}{2\pi m}$ traverses the link $CD$ of the broken line in a time numerically equal to the area of the ring. Therefore the time needed to traverse the whole broken line equals the sum of the areas of the rings, which is approximately $S'$. The speed on each link of the broken line is
$$\frac{1}{2\pi m} \approx \frac{1}{2\pi f(x)} = \frac{1}{2\pi y(x)}.$$
So we have obtained the main thing, the speed function $v(y)$. The area of the surface of revolution of the graph of the function $f(x)$ is numerically equal to the time needed to traverse this graph with variable speed $v(y) = \frac{1}{2\pi y}$. Applying Theorem 1 and taking into account that in this case $\frac{\cos \alpha}{v(y)} = 2\pi y \cos \alpha$, we obtain a description of the surface of least area.

**Theorem 2. The function $y = f(x)$ generating the minimal surface of revolution containing the "frame" has the property $y \cos \alpha = \text{const.}$**

In other words, the cosine of the angle $\alpha(x)$ of inclination of the tangent to the graph at the point $(x; y)$ to the $x$ axis is inversely proportional to $y$. A curve with this property, the catenary, is given by the formula $y = chx$, where $chx = \frac{1}{2}\left(e^x + e^{-x}\right) - \text{hyperbolic cosine. The graph of this function (fig. 8)}$

resembles a parabola, since for small $x$ the function $chx$ is close to $1 + \frac{x^2}{2}$, but then it begins to grow much faster. If the reader is familiar with derivatives and with the properties of the exponential $e^x$, he will easily prove that the catenary has the property $y \cos \alpha = \text{const.}$ If not, we ask him to take our word for it.

**Construction of the minimal surface**

It is not enough to find a formula for the optimal curve; one must also make this curve pass through the given points $(-a; R)$ and $(a; R)$. The catenary can be translated by the vector $(c; b)$ and stretched by the factor $k$:

$$f(x) = b + k \text{ ch}\left(\frac{x - c}{k}\right).$$

In our case $c, b$ are easily found from symmetry: $b = c = 0$, but the coefficient $k$ must be computed. For this we find the point $D$ of intersection of the graph of the function $y = chx$ with the line $y = \frac{R}{a}x$. Let the stretching with factor $k$ take the point $D$ to the point $(a; R)$. Then the required catenary is given by the equation $y = k \text{ ch}\left(\frac{x}{k}\right)$. So we have found the solution of Plateau's problem for the "frame".

⟦folio 10⟧

---
running_head:
folio:
---

of the curve $y = -\text{ch} x$ let us draw the tangent and the perpendicular to it (the outer normal). The angle between the normal and the perpendicular $KM$ to the $x$ axis equals the angle between the tangent and the $x$ axis, i.e. equals $\alpha$. Whence

$$KM \cdot \cos \alpha = |y| \cos \alpha = \text{const.}$$

This means that the length of the projection of the vertical segment $KM$ onto the outer normal at the point $M$ is the same for all points of the graph.

Imagine that all the space above the graph, up to the $x$ axis, is filled with concrete. The vertical layer of concrete lying along the segment $KM$ presses on the point $M$ with a force proportional to the length $KM = |y|$. The projection of this force onto the outer normal is the normal component of the pressure force. So the normal component of the pressure force is the same at all points of the graph of the function $y = -\text{ch} x$.

Thus an arch in the shape of a catenary (catenary arch) distributes the pressure uniformly along its whole length. Therefore such an arch is the most reliable. And to construct the shape of the most reliable arch is simple: hang a chain by its two ends and reflect the picture. Architects have used this in all ages. Thus figure 13 shows the famous Arch of Khosrow, the central element of the White Palace at Ctesiphon (6th c., the royal palace of the Sasanians, Iraq), and figure 14 shows Casa Milà, an apartment house in Barcelona built in 1906-1910 by the famous Spanish architect Antoni Gaudí.

Fig. 14

The Poincaré model of the Lobachevsky plane

Now we shall have to solve the inverse problem: to find the speed function $v(y)$ if the optimal trajectories are known in advance. In this way we shall come to understand the notion of $\delta$length in one of the models of non-Euclidean geometry.

Non-Euclidean geometry was born from attempts to prove its impossibility. Of the five axioms of Euclid the last, the fifth, is not quite obvious. It asserts that through any point not belonging to a given line one can draw one line parallel to it. Can this axiom be deduced from the other four, or at least from additional, more obvious properties of the plane and the line? Supposing the opposite, that there is a point through which one can draw at least two lines not meeting a third line, we very soon arrive at deep statements. For example, that the sum of the angles of any triangle is less than $180^\circ$.

Non-Euclidean geometry was developed independently by C. F. Gauss (1777-1855), J. Bolyai (1802-1860) and N. I. Lobachevsky (1792-1856). The last advanced furthest in its construction and never arrived at a logical contradiction, although many facts discovered by him contradicted elementary intuition. For example, in Lobachevsky's geometry there is no such figure as a square. Otherwise it would be divided by a diagonal into two equal triangles with angle sum $180^\circ$. There is not a single pair of similar and unequal figures. If, for example, there were two simi-

⟦folio 11⟧

---
running_head:
folio:
---

lar triangles, then, superposing one of their angles, we would get a quadrilateral (the larger triangle minus the smaller) with angle sum 360°. Dividing it by a diagonal, we would get two triangles, at least one of which has angle sum not less than 180°. Finally, what seems quite strange, on the Lobachevsky plane there are no triangles with arbitrarily large areas. The areas of all triangles are bounded by a certain constant.

At the end of the 19th century several mathematical models of the Lobachevsky plane were constructed, which prove its consistency provided that Euclidean geometry is consistent. One of them, bearing the name of the outstanding French mathematician Henri Poincaré (1854–1912), was proposed by another scientist, Eugenio Beltrami (1835–1900). This model not only establishes the consistency of Lobachevsky's geometry but also makes it possible to prove many of its statements while remaining within the framework of Euclidean geometry.

The Lobachevsky plane in the Poincaré model is the upper half-plane of the Euclidean plane. Its boundary, the $x$ axis, is called the absolute or simply the axis, and does not belong to the upper half-plane (fig. 15). The lines in the Lobachevsky plane are the upper halves of circles with centres on the absolute. The semicircles are open, i.e. do not include the endpoints, which lie on the absolute. Also among the lines are the open vertical rays starting on the $x$ axis. The reader will easily prove that through any two points one can draw a unique line. Moreover, through each point not lying on a given line one can draw many lines not meeting it. However, for all the axioms to hold, one must still introduce the notions of length and angle. Introducing length is not so simple! After all, in this length the shortest lines must be semicircles with endpoints on the axis! Therefore length on the Poincaré half-plane must be different. Which?

Of course Beltrami himself knew the answer beforehand, from the theory of functions of a complex variable. We shall show how to construct this length by elementary means.

We again apply the optical analogy. We shall measure distances not in metres but in seconds. The distance between points $A$ and $B$ equals the time of motion of a ray of light from $A$ to $B$. For such a distance both the triangle inequality and the law of addition of distances for three points on one line will hold.

If the medium is homogeneous, then light moves everywhere with one speed, and, consequently, the shortest path will be a (Euclidean) straight line. We need to find a speed function $v(y)$ on the half-plane for which the shortest path is always an arc of a circle with centre on the $x$ axis. Thus we have come to an inverse problem: to find the speed function $v(y)$ if the trajectory is given.

If points $A$ and $B$ are joined by an arc of a circle with centre at a point $P$ on the $x$ axis, then by Theorem 1 for all points $M$ of this arc there must hold $\frac{\cos \alpha}{v(y)} = c$. Here $y - расстояние от $M$ до оси $x$, и $\alpha is the angle between the tangent $KM$ to the circle and the axis (fig. 16). Since this angle in the right triangle $KMP$ equals the angle between the leg $MP$ and the altitude $y$, we get $\cos \alpha = \frac{y}{MP}$, whence $v(y) = \frac{1}{c \cdot MP} y$.

But $MP$ is the radius of the circle, i.e. a constant quantity. Thus $\frac{\cos \alpha}{y} = const$,

⟦folio 12⟧

---
running_head:
folio:
---

so the speed $v(y)$ is proportional to $y$.
For simplicity we choose the coefficient of proportionality 1 and get $v(y) = y$. With such a speed light between $A$ and $B$ moves along an arc of a circle with centre on the $x$ axis.

Let us stress once more: we have proved only that an arc of a circle with centre on the axis is a solution of the equation $\frac{\cos \alpha}{y} = \text{const}$.
We have not proved either that this solution is unique or that it really gives the least time. The methods of the calculus of variations (which lie beyond the scope of this article) make it possible to prove that both are true.

**Theorem 4.** If the speed at each point $(x; y)$ of the upper half-plane equals $y$, then the shortest path between any two points (i.e. the path along which one can get from one point to the other in the minimum time) will be an arc of a circle with centre on the axis.

If the points $A$ and $B$ lie on one vertical, then the circle turns into a vertical ray.

Having dealt with length, we can now make a number of important statements.

**Statement 1.** Every line so obtained with endpoints on the absolute has infinite length. The line x is unreachable from any point of the upper half-plane.

A rigorous proof we give a little later, and for now we limit ourselves to an explanation. Let us show that an arbitrary point will move toward the $x$ axis along a perpendicular for an infinite time. Suppose it has covered half of the way in time $T$. At half of the remaining path the ordinates $y$ of the corresponding points will be half as large, i.e. it will move with half the speed and cover half-size stretches. Consequently, it will cover half of the remaining path in the same time $T$. Half of the remaining path again takes time $T$, and so on.

**Statement 2.** Inversions with respect to circles with centre on the absolute are the axial symmetries of the Lobachevsky plane in the Poincaré model.

Axial symmetries can be characterized as motions of the plane that leave the points of some line fixed and change the positions of all other points. An inversion with respect to a circle with centre on the axis leaves fixed all points of this circle. It remains to prove that this is a motion, i.e. that the inversion does not change distances.

As always, it suffices to show that it "almost" does not change distances between close points, and then any segment is split into small segments, and so on. Take an arbitrary line in the Poincaré model. If it is represented by a ray orthogonal to the axis, the inversion turns into an axial symmetry and there is nothing to prove. Let it be represented by a circle of radius $R$ with centre $O$. Take two close points $A$, $B$ (fig. 17); the inversion takes them to the points $A'$, $B'$. Since $OA \cdot OA' = OB \cdot OB' = R^2$, we have $\frac{OA}{OB'} = \frac{OB}{OA'}$ and, consequently, the triangles $OAB$ and $OB'A'$ are similar with some coefficient $k$. This coefficient equals the ratio of the lengths of the segments $AB$ and $A'B'$, and also the ratio $\frac{OA}{OB'}$, which is approximately equal to the ratio $\frac{OA}{OA'}$, since the points $B'$ and $A'$ are close. On the other hand, $\frac{OA}{OA'} = \frac{y_A}{y_A'}$ = $\frac{v(y_A)}{v(y_A')}$, where $y_A$ and $y_A'$ are the ordinates of the points $A$ and $A'$. Thus $\frac{AB}{A'B'} = k \approx \frac{v(y_A)}{v(y_A')}$. Since the segments are small, we may consider that the whole segment $AB$ is traversed with speed

⟦folio 13⟧

---
running_head:
folio:
---

$v(y_A)$ and the whole segment $A'B'$ is traversed with speed $v(y_A')$. Thus the ratio of the lengths of the segments equals the ratio of the speeds, so the segments are traversed in the same time.

Now we can rigorously prove Statement 1. If a point moves toward the $x$ axis along an arbitrary circle with centre on the axis (i.e. along an arbitrary line in the Lobachevsky plane), then, transforming this circle into a (Euclidean) line by a suitable inversion, we get a point moving along a perpendicular to the axis. As shown earlier, it will move for an infinite time.

Note that in the Lobachevsky plane Chasles' theorem also holds (and is proved in the same way): every motion is a composition of at most three axial symmetries. Therefore every motion in the Poincaré model is a composition of at most three inversions. As we know, an inversion preserves angles between circles. Therefore every motion in the Poincaré model preserves (Euclidean) angles. From this follows (we omit the details) the following statement.

Statement 3. Angles between lines in the Lobachevsky plane are equal to the (Euclidean) angles between the corresponding circles in the Poincaré model.

A reader familiar with the notion of the integral can derive a formula for the distance between arbitrary points $A$ and $B$. This is the so-called logarithm of the cross-ratio: $\ln \left( \frac{AN}{BN} : \frac{AM}{BM} \right)$, where $M, N$ are the points of intersection of the "line" $AB$ (i.e. the circle with centre on the axis passing through $A$ and $B$) with the absolute. For more about the Poincaré model and Lobachevsky's geometry one can read the articles [3-5].

What next?

The optical method solves far from all extremal problems. Over the last two centuries people have invented more universal methods. They will, however, require more preparation from us. To begin with, an acquaintance with integral calculus and differential equations. For the optical method none of this is needed. It is in fact very simple. But its main merit is another: it shows that a simple idea can serve as an Archimedean lever in skilful hands. In modern mathematics too this happens again and again. The newest breakthrough ideas can be simple and clear. One only has to look around and trace the connections of things.

And besides, the optical method is beautiful! Although, from our point of view, modern methods are no less beautiful.

Answer to the question
about the soap film

The surface of least area will be the union of two discs. The sum of the areas of two flat surfaces stretched over the discs will be the solution of Plateau's problem. The soap film will break into two parts.

References

1. S. Verov. The brachistochrone, or one more secret of the cycloid. – «Kvant», 1975, no. 12.
2. A. Plakhov, V. Protasov. Newton's aerodynamic problem and the invisible man. – «Kvant», 2022, no. 1.
3. V. Boltyansky. The riddle of the "parallel axiom". – «Kvant», 1976, no. 3.
4. V. Vavilov. Geometry of the circle. – «Kvant», 1977, no. 6.
5. K. Samarov, V. Uroev. The Poincaré model. – «Kvant», 1984, no. 6.

⟦folio 15⟧

---
running_head:
folio:
---

The result can be written in differential form:
$$dE = -\frac{3kQq}{l^4} x_0^2 dl.$$
After dividing by the amplitude of the potential energy:
$$\frac{dE}{E} = -\frac{3kQq x_0^2}{l^4 \cdot 4 \frac{kQq}{l^3} \frac{x_0^2}{2}} dl = -\frac{3}{2} \frac{dl}{l}.$$
Integration leads to the invariant in the harmonic approximation, i.e. to the Einstein invariant:
$$\ln \left(El^{3/2}\right) = inv \rightarrow El^{3/2} = inv.$$
We find the change of the amplitude of oscillations on compression by a factor of two:
$$x_0^2 l_0^{3/2} = x^2 \left(\frac{l_0}{2}\right)^{3/2},$$
$$x = x_0 \cdot 2^{3/4} \approx x_0 \cdot 1,68.$$
At large amplitudes the oscillations become nonlinear and the existence of a general (phase) invariant can be checked

only with the help of a computer. The graphs (fig. 16) illustrate this check. The first two graphs (the phase trajectory and the Einstein invariant) refer to oscillations with small amplitudes (the regime of harmonic oscillations). The second pair of similar graphs refers to oscillations with large amplitudes. Here the phase trajectory only resembles an ellipse and the Einstein invariant, as expected, is not conserved. But the phase invariant (the area swept by the phase radius vector as it turns through the angle 2π) is conserved with great accuracy.

The following problem should be named after Hannes Alfvén, the Swedish physicist, Nobel laureate in physics of 1970 for work in magnetohydrodynamics.

Problem 7. The magnetic moment of a charge
A particle of mass m and charge q moves with speed v along a circle in a constant magnetic field with induction B (fig. 17). At some moment

⟦folio 16⟧

---
running_head:
folio:
---

Eliminate two of the three parameters $B, v, R$ at a time:
$$\frac{\sqrt{B}}{v} \rightarrow \frac{B}{v^2} \rightarrow \pi R^2 B \rightarrow vR = inv.$$
Here it is interesting to note the invariant $\pi R^2 B = \Phi$, the conservation of the orbital magnetic flux through the orbit of the particle. The invariant $vR$ complements the formula for the magnetic moment of a charge: the magnetic moment of a current loop (a vector quantity) is determined by the formula
$$\vec{p}_m = i\vec{s},$$
where $\vec{s}$ is the vector of the area of the surface "stretched" over the current contour (the direction of the vector is determined by the right-hand screw rule). The magnetic moment determines the energy of interaction of the current with the magnetic field through the scalar product of vectors: $W = -\vec{p}_m \cdot \vec{B}$. Similarly one can define the magnetic moment for a charge moving along a circle (in scalar form):
$$p_m = \frac{q}{2\pi R/v} \pi R^2 = \frac{q}{2} vR.$$
From this formula it is seen that the invariant $vR$ is the invariant of the magnetic moment of a charge in a magnetic field.
The question of the phase trajectory in this problem we shall have to skip (it is too complicated). But the physics of the next problem is simple, while the mathematics is rather complicated.

Problem 8. The vertical version of the problem
A small ball moves vertically, bouncing elastically off the lower horizontal plane (fig. 18). At the top point of its trajectory the ball barely touches the horizontal surface of a massive plate. At the moment of the next bounce of the ball off the lower plane the upper plate begins to move down with a very small constant speed. By what factor does the speed of the ball (at the moment of bouncing off the lower plane) change when the distance between the planes is reduced by half?

⟦folio 17⟧

---
running_head:
folio:
---

We considered the horizontal version of this problem (problem 1), when a puck (ball) moves along a horizontal smooth surface between vertical walls, one of which very slowly compresses the system. On compression of the system the product
$$xv = inv.$$
is conserved. This result corresponds to the Einstein adiabatic invariant (although the oscillations are not harmonic):

$$E(x)T(x) = inv \rightarrow m \frac{v^2}{2} \frac{2x}{v} \rightarrow xv = inv.$$

In this problem (because of the complexity of the mathematics) we shall not derive the formula of the adiabatic invariant by the traditional energy method. We shall assume that there exists a general phase invariant

$$I = \frac{1}{2\pi} \oint p dq = \frac{1}{2\pi} \oint p(x) dx.$$

To compute it we find the dependence of the threshold momentum, i.e. the momentum at the moment of reflection from the lower plane, on the vertical coordinate (this dependence can be obtained from the law of conservation of energy):

$$mv = p = m \sqrt{v_0^2 - 2gx} = p_0 \sqrt{1 - 2gx/v_0^2}.$$

We substitute this function into the integral of the invariant (we regard the trajectory as closed):

$$I = \frac{1}{2\pi} \cdot 2p_0 \int_0^h \sqrt{1 - 2qx/v_0^2} dx =$$
$$= -\frac{1}{3\pi} m \frac{v_0^3}{g} \left(1 - \frac{2gx}{v_0^2}\right)^{3/2} \Bigg|_0^h =$$
$$= \frac{1}{3\pi} m \frac{v_0^3}{g} \left(1 - \frac{2gh}{v_0^2}\right)^{3/2}.$$

Now we can answer the question of the problem. We write the equality of the invariants:

$$v^3 \left(1 - \left(1 - \frac{2gh}{v^2}\right)^{3/2}\right) = v_0^3 \left(1 - \left(1 - \frac{2gh}{v_0^2}\right)^{3/2}\right).$$

Using the initial and final conditions: $2h = h_0, 2gh_0 = v_0^2$ and introducing the relative variable $v/v_0 = u$, we get for it the equation

$$u^3 \left(1 - \left(1 - \frac{1}{2u^2}\right)^{3/2}\right) = 1.$$

The equation is complicated, but it is solved quite simply numerically (the method of iterations). To solve the equation we transform it to the form

$$u = \frac{1}{1 - \left(1 - \frac{1}{2u^2}\right)^{3/2}}.$$

When the height of the reflecting plane is reduced by half, the energy of the system cannot increase very strongly. If we suppose that the energy increased by a factor of 2, then the speed increased by a factor of $\sqrt{2}$. We take this as the initial value of the desired quantity and substitute it into the right-hand side of the equation for $u$. The computation gives the next, first approximation of the desired quantity. The iteration (a computational procedure) is repeated. We give a table of the values of successive approximations (fig. 19, left). It is seen that to an accuracy of three decimal places the solution is obtained at the seventh iteration step. Traditional phase diagram provides a picture of the solution.

Now let us return to electromagnetism.

⟦folio 19⟧

---
running_head:
folio:
---

The next two problems are connected with the name of Paul Ehrenfest. In one of his papers devoted to quantum theory he considers two examples of systems in which violation of adiabatic invariance is possible.

Problem 10. Ehrenfest's dipole

An electric dipole performs oscillations in a uniform electrostatic field (fig. 22). At some moment the field strength E begins to decrease with a very small constant speed. Determine the change of the parameters of the oscillations during the time of "reversal" of the field strength (the strength vector changes its direction to the opposite). The following quantities are considered known:

$m - масса части диполя, 2l - длина диполя, $q is the magnitude of the charge, $\varphi_0 - начальная амплитуда колебаний, $\alpha = \frac{dE}{dt} is the rate of change of the field strength.

Let us write the law of conservation of energy for oscillations of the dipole in a constant field:

$$W = \frac{p_\varphi^2}{2ml^2} - 2qlE \cos \varphi,$$

whence we find the dependence of the angular momentum on the angle of rotation:

$$p_\varphi = \sqrt{2ml^2W \left(1 + \frac{2qlE}{W} \cos \varphi\right)}.$$

The phase adiabatic invariant:

$$I = \frac{1}{2\pi} \cdot 2 \int_0^\varphi p_\varphi(\varphi) d\varphi = \frac{\sqrt{2ml^2W}}{\pi} \int_0^\varphi \sqrt{1 + \frac{2qlE}{W} \cos \varphi} d\varphi.$$

The integral cannot be computed in closed form, since it reduces to an incomplete elliptic integral of the second kind:

$$I = \frac{\sqrt{2ml^2W}}{\pi} \sqrt{1 + \varepsilon} \cdot \int_0^{2\alpha} \sqrt{1 - k^2 \sin^2 \alpha} d\alpha,$$

where $k^2 = \frac{2\varepsilon}{1 + \varepsilon}, \varepsilon = \frac{2qlE}{W}$. The dependence of the invariant $I$ on the field strength is "hidden" in $\varepsilon$.

In analysing the changes in the system we shall be content with the computer picture of the phase trajectory (fig. 23). The picture is interesting. The regions of small amplitudes are oscillations under adiabatic switching off of the field. At some moment the angle of deflection becomes greater than $90^\circ$ and the dipole passes into the phase of rotation. The adiabatic invariant is violated. The field strength, having passed through zero, begins to increase (the field vector changes direction) and the dipole returns to the regime of oscillations. The equilibrium point of the new oscillations is then shifted by the angle $\pi$.

In this simulation example, in the second regime of motion the amplitudes of the oscillations increased compared with the first regime. But the ratio of the amplitudes could have been otherwise (including the amplitudes possibly not changing), since the process of change of phase regions of motion depends on the synchronization of the moment of reversal of the field and the phase of the oscillations of the dipole. It is clear that the next reversal of the field direction will return the oscillations to the first phase region.

Problem 11. Ehrenfest's "secret" tube (in the statement of the problem the author's text is preserved)

A point not subject to forces moves back and forth in a tube closed at both ends. Let in the middle of the tube

⟦folio 21⟧

---
running_head:
folio:
---

Fig. 26
The differential relation obtained can be written in relative differential form (we divide by the energy of the system $E = \left(k - m\omega^2\right)\frac{x_0^2}{2}$ at the moment of maximum deflection, the changes $\Delta E$, $\Delta\omega$ are considered differentials):

$$\frac{dE}{E} = -\frac{1}{2}\frac{m x_0^2 \cdot 2}{\left(k - m\omega^2\right) x_0^2}\omega d\omega = \frac{1}{2}\frac{-2m\omega d\omega}{\left(k - m\omega^2\right)}.$$

After integration we obtain the invariant:

$$\ln E = \ln \sqrt{k - m\omega^2} + \ln C \rightarrow \frac{E}{\sqrt{k - m\omega^2}} = \text{const.}$$

To determine the changes of the parameters of the oscillations we equate the invariants of the initial and final states:

$$k \frac{x_0^2}{2\sqrt{k}} = \left(k - \omega m^2\right)\frac{x^2}{2\sqrt{k - m\omega^2}}$$

whence we obtain the dependence of the amplitude of oscillations on the speed of rotation:

$$\left(\frac{x}{x_0}\right)^4 = \frac{1}{1 - \left(\frac{\omega}{\Omega}\right)^2}, \quad x = x_0 \frac{1}{1 - \left(\frac{\omega}{\Omega}\right)^2}^{1/4},$$

where $\Omega = \sqrt{\frac{k}{m}}$ is the natural frequency of oscillations of the pendulum in the absence of rotation.

Let us note the inevitability of a "breakdown" of the oscillations as the angular velocity of rotation of the system approaches the natural frequency of oscillations of the pendulum.

It is interesting to look at the phase trajectory of the oscillations (fig. 26). The graph shows a computer realization of the phase trajectory when the speed of rotation changes. For clarity the angular acceleration is chosen not very small. The system is destroyed (the ball runs off to infinity) in about 10 oscillations. On the graph $X$ and $V$ are respectively the coordinate and the velocity of the equilibrium point, which shifts as the speed of rotation changes.

***

In conclusion, a problem for the curious and the attentive:

An ideal oscillatory circuit is in a regime of oscillations. At some moment the plates of a plane capacitor begin very slowly (adiabatically) to be drawn apart until the frequency of oscillations changes by a factor of n. By what factor (and in which direction) will the energy of the circuit change?

Note that Einstein would have answered this question immediately and without a hint from Paul Ehrenfest.

⟦folio 23⟧

---
running_head:
folio:
---

Prove that if all $pq$ possible flips are performed in an arbitrary order, then all the numbers from 1 to $p$ end up in the first $p$ places, and all the numbers from $p+1$ to $n-$ in the last $q$ places.
b) Let $n=2025$. The cells subjected to a flip must be adjacent.
The sequence of flips is such that for any initial arrangement, applying this sequence of flips to it leads to the numbers being ordered from left to right in increasing order. What is the greatest number of flips this sequence can contain?
c) Let $n=2025$. The cells for which a flip is performed may be any two cells of the strip.
Prove that there exists a sequence of 66 flips such that for any initial arrangement, applying this sequence of flips to it leads to the numbers being ordered from left to right in increasing order.
D. Fomin

F2869. Two balls simultaneously receive velocities of equal magnitude making equal angles with the horizontal, and their centres move in one vertical plane. At the top points of their trajectories the balls collide. The impact may be considered absolutely elastic. What is the ratio of the masses of the balls if after the collision one of them fell exactly beneath the place of the collision? The effect of air resistance is to be neglected.

F2870. In a wheel cage, below the axis by a third of the radius $R$ of the wheel, a light horizontal platform is fixed (fig. 2). A clever monkey is placed at the edge of the platform. The mass of the wheel $M$ is distributed uniformly along the perimeter, the mass of the monkey equals $m$, the side walls of the cage are weightless and transparent. How must the monkey move along the platform so that the cage does not rotate?

F2871. From six identical flat thin squares with edge lengths $a$ a cube was assembled in space far from all other bodies. All faces of the cube are uniformly charged on their outer surfaces with electric charges of surface density $\sigma$. At each vertex of the cube three faces "meet", and to connect them short threads are used, which join the three corners of the three faces that form this vertex. In each corner of each face there is a small hole through which a thread is passed. There is no friction between the walls of the holes and the threads. The faces of the cube do not touch one another with their edges, but the gaps are very small. It turns out that each face is connected to the neighbouring faces by four short threads, one at each corner of the face. At each vertex of the cube the taut thread encloses a regular triangle (fig. 3). Assuming that all 8 threads are stretched equally, determine the magnitudes of the tension forces of the threads. If one of the four threads holding one of the faces breaks, how do the tension forces of the remaining intact threads change? Gravity may be neglected.

F2872. Two flat glass plates (refractive index $n=1,5$) are placed in air parallel to each other, and the distance between their nearest mirror surfaces is $d=0,3$ µm. The reflection coefficients of these mirrors are 99%, i.e. 1% of the light falling on a mirror passes through it. Through these two plates Vasya looks at an incandescent lamp. What colour of lamp does he see? How does the colour (the wavelength passing through this device) depend on the angle between the perpendicular to the mirrors and the "lamp-eye" direction?
