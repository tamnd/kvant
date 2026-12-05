---
id: 2025-7-dubrovskiy-formula-simpsona-dlya-obemov-19f7d7fe
issue: kvant_2025_7
year: 2025
number: "7"
title: Simpson's Formula for Volumes
authors:
  - Дубровский В. Н.
rubric: osnovnye-stati
page_first: 12
page_last: 19
page_labels: 11, 12, 13, 14, 16, 17
lang: en
source: kvant_digital
extraction: vision
content_sha256: 44ac24663eea3a457141112bfe31c48712c084186a4bd60bf64972dd6780ea05
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/07/articles/04_dubrovskiy-formula-simpsona-dlya-obemov-19f7d7fe.md
source_content_sha256: dd7896e620dfff86d15dfb209361f3708035a70265c927b09bf429481e4a0525
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Simpson's Formula
for Volumes
V. DUBROVSKY

FIGURE 1 SHOWS SEVERAL DIFFERENT polyhedra that have one thing in common: all their vertices lie in two parallel planes. It turns out that the volumes of all these bodies, and of many others quite unlike them, can be found with one and the same formula, with a minimum of calculation and without integration. We shall tell about this formula and its applications.

One formula for different bodies

The formulas for the volumes of the prism and the pyramid are well known; they are studied at school. They are similar, only the coefficients differ:

$$V_{\text{призмы}} = SH, V_{\text{пирамиды}} = \frac{1}{3} SH,$$

where $S$ is the area of the base and $H$ is the height. Interestingly, there is an analogous formula for the "horizontal prism", a triangular prism whose "base" is taken to be a lateral face (see fig. 1, $\theta$).

Exercise 1. Prove that the volume of a triangular prism can be found by the formula $\frac{1}{2} SH$, where $S$ is the area of one of its lateral faces and $H$ is the distance between this face and the opposite lateral edge.

Fig. 1. a) Prism, b) pyramid, c) "horizontal prism", d) truncated pyramid

The two planes in which all the vertices of a polyhedron lie we call supporting planes¹. For convenience we shall consider them horizontal, one lower and one upper. The parts of the boundary of the polyhedron lying in either of these planes we shall call its bases, the lower and the upper (a base may be a face, a vertex or an edge). The faces other than the bases we shall call lateral, and the distance between the planes the height.

It is clear that a universal volume formula must contain the areas of both bases, and symmetrically. But this is not enough: compare the formulas for the pyramid and the "horizontal prism". To these arguments of the formula, the height $H$ and the areas $S_{\text{H}}$ and $S_{\text{B}}$ of the lower and upper bases, let us add one more parameter: the area $S_{\text{cp}}$ of the middle section, that is, the section of the body by a plane parallel to the bases and equidistant from them.

Exercises
2. Let us look for a general formula of the form
$$V = \left(kS_{\text{H}} + lS_{\text{cp}} + kS_{\text{B}}\right)H$$
for some $k$ and $l$. Choose the coefficients $k$ and $l$ so that the formula gives the volumes of the prism

⟦folio 11⟧

---
running_head:
folio:
---

and the pyramid. Check that with these coefficients it gives the correct expression for the volume of the "horizontal prism", and that in the case of the truncated pyramid it is transformed into the known formula $V = \frac{H}{3} \left( S_H + \sqrt{S_H S_B} + S_B \right)$.

3. Prove that the formula you have found gives the correct values for the volumes of the bodies shown in figure 2.

Fig. 2. a) "Tetrahedron on an edge", b) triangular antiprism, also known as the octahedron, c) "obelisk"

It is time for us to reveal the secret. The volumes of all the bodies shown in figures 1 and 2 can be found by the formula

$$V = \frac{H}{6} \left( S_H + 4 S_{cp} + S_B \right).$$

It is called Simpson's formula (for volumes)$^2$.

Simpson's formula
for convex prismatoids

A polyhedron all of whose vertices lie in two parallel planes is called a prismatoid. We shall prove the following theorem.

Theorem 1. The volume of an arbitrary convex prismatoid can be found by Simpson's formula.

For the proof it is enough for us to know the formulas for the prism and the pyramid. The key role here is played by the following property.

Additivity property. If Simpson's formula holds for several non-overlapping bodies with a common pair of supporting planes, then it holds for their union as well.

Indeed, the volume, the areas of the bases and the area of any section of the union are equal to the sums of the volumes and the analogous

$^2$ This formula is closely connected with another Simpson formula, for the approximate computation of integrals, but we do not touch on that subject here.

areas of each of the bodies composing the union.

And conversely: if it is known that in such a situation the formula holds for the union and for all the bodies composing it except one, then it holds for this last body too.

Figure 3 explains how, from the additivity of Simpson's formula and its applicability

to the parallelepiped and the quadrangular pyramid, one can deduce that it holds for the "horizontal prism" and, further, for the "tetrahedron on an edge".

Exercise 4. Prove that the volume of the "tetrahedron on an edge" is equal to $\frac{2}{3} S_{cp} H = \frac{1}{6} abH \sin \varphi$, where $H$ is the "height", that is, the distance between the opposite edges that serve as bases, $a$ and $b$ are their lengths, and $\varphi$ is the angle between them.

Proof of Theorem 1. Consider an arbitrary convex prismatoid. We may assume that at least one of its bases, for definiteness the lower base $B$, is non-degenerate, that is, is a polygon (otherwise the prismatoid is a "tetrahedron on an edge", for which the formula has already been proved). Mark inside the polygon $B$ an arbitrary point $P$. Then, by convexity, the prismatoid can be divided into pyramids with the common vertex $P$, whose bases are its faces other than $B$. If the upper base of the prismatoid is also non-degenerate, it will be the base of one of these pyramids, and the bases of the remaining pyramids are the lateral faces of the prismatoid, that is, triangles or trapezoids. We cut each trapezoid by a diagonal into triangles, so that in the end all the pyramids of the partition are either pyramids with a base in one and the vertex in the other supporting plane, or "tetrahedra on an edge" with respect to

⟦folio 12⟧

---
running_head:
folio:
---

the supporting planes. Therefore all of them, and hence their union, satisfy Simpson's formula. Q.E.D.

Cavalieri's principle and conditions on the areas of sections

Simpson's formula applies not only to prismatoids but also to the "round bodies" of school geometry: the cylinder, the cone and, unexpectedly, the sphere (the supporting planes of a sphere are any two parallel tangent planes). For a check one can use the formulas for these bodies known from the textbook. For example, for a sphere of radius $R$ we have

$$H = 2R, S_H = S_B = 0, S_{cp} = \pi R^2,$$

$$V = \frac{2R}{6} \left( 0 + 4\pi R^2 + 0 \right) = \frac{4}{3} \pi R^3.$$

But it is more interesting (and more useful for what follows) to imagine that we have not opened the textbook, do not know the formulas, and want to prove directly that Simpson's formula applies to these bodies. Here Cavalieri's principle helps us; in many cases it replaces integration. Here is what it says (see [1]–[3]).

Cavalieri's principle. If every plane parallel to a given one cuts two bodies in figures of equal area, then the volumes of these bodies are equal.

By this principle it suffices to find prismatoids that, together with the cylinder, the cone or the sphere respectively, satisfy the conditions of Cavalieri's principle.

In the case of the cylinder or the cone everything is simple: as such a prismatoid one can take, respectively, a prism or a pyramid of the same height and with the same base area. The case of the sphere is a little more complicated. First let us find the area $S_{III}(h)$ of its section by a plane $\alpha(h)$ (fig. 4, a) parallel to the supporting planes and located at distance $h$ from the lower plane. Let the radius of the sphere be $R$. Then

$$S_{III}(h) = \pi r^2 = \pi \left( R^2 - (R - h)^2 \right) = \pi h (2R - h).$$

Fig. 4

By doing the following exercises you will see that the sphere can be paired with a "tetrahedron on an edge", and we shall at once prove a more general theorem.

Exercise 5 (see problem M1211 of the "Kvant Problem Book"). Consider a "tetrahedron on an edge" whose supporting planes touch a sphere of radius $R$ (fig. 4, b). Prove that the area $S(h)$ of the section of this tetrahedron by the plane $\alpha(h)$ is equal to $\frac{(2R - h)h}{R^2} S_{cp}$, where $S_{cp}$ is the area of the middle section. For what value of $S_{cp}$ will the sections of the tetrahedron be equal in area to the corresponding sections of the sphere?

The area $S_{III}(h)$ of the section of the sphere is expressed by a quadratic function of $h$. It turns out that this condition, independently of the particular form of the function, is sufficient for Simpson's formula to apply.

Theorem 2. Let a body be enclosed between supporting planes $\alpha$ and $\beta$, and let the area $S(h)$ of its horizontal section located at height $h$ above the lower supporting plane $\alpha$ be expressed by a polynomial of degree at most 2 in $h$. Then this body satisfies Simpson's formula.

Readers familiar with integration can simply compute the integral of the function $s(x) = Ax^2 + Bx + C$ and verify directly that

$$\int_a^b s(x) dx = \frac{b - a}{6} \left( s(a) + 4s\left(\frac{a + b}{2}\right) + s(b) \right)$$

(in fact, this equality holds for polynomials of degree at most 3).

We shall give a geometric proof.

⟦folio 13⟧

---
running_head:
folio:
---

Fig. 5

Proof of Theorem 2. Consider three simplest prismatoids with the supporting planes $\alpha$ and $\beta$ (fig. 5): a (inverted) pyramid and a "horizontal prism", whose bases lie in the plane $\beta$, and a prism. Denote by $S_1, S_2$ and $S_3$ the areas of their bases. The areas of the sections of these bodies by the plane $\alpha(h)$ are respectively $Ah^2, Bh$ and $C$, where $A = \frac{S_1}{H^2}, B = \frac{S_2}{H}, C = S_3$ ($H$ is the distance between the planes $\alpha$ and $\beta$). Therefore the areas of the bases can be chosen so as to represent the given function of the form $S(h) = Ah^2 + Bh + C$ with non-negative coefficients as the area of the section by the plane $\alpha(h)$ of the union of all these three bodies or of some of them. By Cavalieri's principle the volume of any body $T$ with section area $S(h)$ for $0 \leq h \leq H$ is equal to the volume of this union, and by the additivity of Simpson's formula it holds for $T$ as well. If some coefficient is negative, then the corresponding volume and section areas must be taken with a minus sign in the addition. The theorem is proved.

Using the theorem just proved, we can extend the class of bodies for which Simpson's formula holds.

Generalized prismatoids

Let several segments $A_iB_i$, $i = 1, 2, ..., n$ be given, joining points $A_i$ of the plane $\alpha$ with points $B_i$ of a plane $\beta$ parallel to it, where the segments pairwise do not intersect, but their endpoints may coincide. Denote by $C_i$ the point of intersection of the segment $A_iB_i$ with an arbitrary plane $\gamma$ parallel to $\alpha$ and $\beta$ (and lying between $\alpha$ and $\beta$). If for all such planes $\gamma$ the closed polygonal lines $C_1...C_n$ have no self-intersections, then the union of the polygons bounded by them will be called a generalized prismatoid with lateral edges $A_iB_i$. We shall prove the following theorem.

Theorem 3. Simpson's formula applies to any generalized prismatoid.

Proof. It suffices to prove that the area of the section $C_1...C_n$ depends quadratically on its height above $\alpha$. Imagine that the plane $\gamma$ moves uniformly from $\alpha$ to $\beta$. Then each of the points $C_i$ also moves uniformly from $A_i$ to $B_i$. Projecting the section onto $\alpha$, we obtain a polygon equal to it, each vertex of which moves uniformly along some straight line from $A_i$ to the projection of $B_i$. It turns out that in this case the oriented area $[C_1...C_n]$ of the polygon changes quadratically (or, possibly, linearly). So as not to be distracted, we shall prove this key fact at the end, and for now we only recall that $[C_1...C_n]$ is the area of the polygon taken with the plus sign if the boundary is traversed in the order $C_1, C_2, ..., C_n, C_1$ counterclockwise, and with the minus sign if clockwise. Since during the motion from $\alpha$ to $\beta$ the section $C_1...C_n$ remains a polygon, its (ordinary) area is always positive, and hence the oriented area $[C_1...C_n]$ does not vanish during the motion and consequently keeps its sign. Therefore its absolute value, equal to the ordinary area, also changes quadratically, whence by Theorem 2 it follows that Simpson's formula applies to the generalized prismatoid. Theorem 3 is proved.

In particular, Theorem 3 extends Simpson's formula to non-convex prismatoids. But not only to them. The result obtained allows us to find, almost without calculation, the volumes of rather exotic bodies that are not polyhedra.

The rotating tetrahedron

Consider the body obtained by rotating a regular tetrahedron $ABCD$ with edge $a$ about its axis of symmetry, the straight line joining the midpoints of the opposite

⟦folio 14⟧

---
running_head:
folio:
---

edges $AB$ and $CD$ (fig. 6). These edges themselves sweep out two disks in the rotation (the bases of the body), and each of the remaining edges sweeps out a certain surface, the same one for all the edges (the lateral surface). To see this, consider the section of the tetrahedron by a plane parallel to $AB$ and $CD$. It is a rectangle with its center on the axis of symmetry, so all its vertices in the rotation describe one and the same circle, the section of the lateral surface of the body under consideration. One can prove that this surface is a hyperboloid of revolution (more precisely, a part of it). But neither this fact, nor the computation of the section area followed by integration to find the required volume, will be needed! Consider the positions that the edge $AC$ takes under successive rotations through the angle $\frac{2\pi}{n}$: $A_1C_1 = AC, A_2C_2, \ldots, A_nC_n$, and consider the prismatoid $\Pi_n$ with lateral edges $A_iC_i$ (fig. 7 for $n = 6$). Any horizontal section of $\Pi_n$ is a regular $n$-gon inscribed in the circle in which the plane of the section cuts our body of revolution. Therefore as $n \rightarrow \infty$ the volume of the body and the area of any of its horizontal sections tend to the volume and the section area of the body of revolution by the same plane. Simpson's formula holds

for $\Pi_n$ and is preserved in passing to the limit. Consequently, it applies to the body under consideration as well. Now we can compute its volume. It is easy to find that its height (the distance between opposite edges of the tetrahedron) is $H = \frac{a}{\sqrt{2}}$, the areas of the bases are $S_H = S_B = \frac{\pi a^2}{4}$, and the area of the middle section is $S_{cp} = \frac{\pi a^2}{8}$, whence

$$V = \frac{a}{6\sqrt{2}} \left( \frac{2\pi a^2}{4} + \frac{4\pi a^2}{8} \right) = \frac{\pi a^3}{6\sqrt{2}}.$$

Exercise 6. Find the volume of the body formed by rotating a cube with edge $a$ about its diagonal.

The "three-dimensional astroid"

The method of finding the volume used in the preceding section can be applied to a body $T$ bounded by a surface formed by segments of constant length $L$ with endpoints on two perpendicular skew lines $a$ and $b$ at distance $H$ from each other (fig. 8).

Again the body $T$ can be approximated to any given accuracy by a prismatoid whose lateral edges are segments $A_iB_i$ of length $L$ with endpoints on $a$ and $b$, drawn "densely enough". Therefore Simpson's formula applies to the body $T$. We know its height $H$ and the areas of the "bases" $S_H = S_B = 0$; it remains to find the area of the middle section. The plane $\gamma$ of this section meets each of the segments $AB$ at its midpoint, so the section is the locus of the midpoints $M$ of the segments $AB$ of length $L$ forming the boundary of $T$. Let $PQ = H$,

⟦folio 16⟧

---
running_head:
folio:
---

sides of $AB$ (fig. 10 right), $\angle B'AC > 90^\circ$, $\cos \angle B'AC < 0$ and $[ABC] < 0$.

The use of the skew product rests on two most important properties of this operation.

1) Skew-symmetry: $\vec{a} \vee \vec{b} = -(\vec{b} \vee \vec{a})$ (the name of the operation comes from this property).

Let us derive this property directly from the definition. Note that $R(\vec{u}) \cdot R(\vec{v}) = \vec{u} \cdot \vec{v}$ for any vectors $\vec{u}, \vec{v}$. Consequently, $\vec{a} \vee \vec{b} = R(\vec{a}) \cdot \vec{b} = R(R(\vec{a})) \cdot R(\vec{b}) = -\vec{a} \cdot R(\vec{b}) = -(\vec{b} \vee \vec{a})$, where we used the fact that the composition of two rotations through $90^\circ$ is a rotation through $180^\circ$.

2) Linearity in each argument:
$$\vec{a} \vee (\vec{b}_1 + \vec{b}_2) = \vec{a} \vee \vec{b}_1 + \vec{a} \vee \vec{b}_2$$
$$\vec{a} \vee (k\vec{b}) = k(\vec{a} \vee \vec{b}), k \in \mathbb{R},$$
and the analogous equalities for the first "factor".

By skew-symmetry it suffices to prove these equalities only for the second argument. And for it they follow directly from the analogous properties of the scalar product. For example,
$$\vec{a} \vee (\vec{b}_1 + \vec{b}_2) = R(\vec{a}) \cdot (\vec{b}_1 + \vec{b}_2) = R(\vec{a}) \cdot \vec{b}_1 + R(\vec{a}) \cdot \vec{b}_2 = \vec{a} \vee \vec{b}_1 + \vec{a} \vee \vec{b}_2.$$
Let us return to Lemma 1.

Proof of Lemma 1. We use linearity to prove that the oriented area of the triangle $OAB$, whose vertices $A$ and $B$ move with constant velocities $\vec{v}$ and $\vec{u}$, depends quadratically on time. Denote the positions of the vertices $A$ and $B$ at time $t$ by $A_t$ and $B_t$; then
$$\overrightarrow{OA_t} = \overrightarrow{OA_0} + \vec{v}t, \overrightarrow{OB_t} = \overrightarrow{OB_0} + \vec{u}t$$
$$[OA_tB_t] = \frac{1}{2}(\overrightarrow{OA_0} + \vec{v}t) \vee (\overrightarrow{OB_0} + \vec{u}t).$$

Expanding the brackets in the last expression, we obtain a quadratic trinomial. (Note that its coefficient of $t^2$ is equal to 0 only when $\vec{v} \vee \vec{u} = 0$, that is, when the velocities are collinear, in other words, when the points move along parallel or coincident lines.)

The oriented area of an arbitrary polygon $A_1A_2 \dots A_n$ is defined by the equality⁵
$$[A_1A_2 \dots A_n] = \frac{1}{2}(\overrightarrow{OA_1} \vee \overrightarrow{OA_2} + \overrightarrow{OA_2} \vee \overrightarrow{OA_3} + \dots + \overrightarrow{OA_{n-1}} \vee \overrightarrow{OA_n} + \overrightarrow{OA_n} \vee \overrightarrow{OA_1}),$$
where $O$ is any point of the plane. In other words,
$$[A_1A_2 \dots A_n] = [OA_1A_2] + [OA_2A_3] + \dots + [OA_{n-1}A_n] + [OA_nA_1].$$

Note that the sum on the right-hand side obviously does not depend on which of the vertices it is started from (with the order of succession preserved), and when the direction of traversal of the vertices is changed the sum changes only its sign. It is not obvious that it does not depend on the choice of the point $O$. Let us check that this is indeed so, that is, establish the correctness of this definition.

Let us write the first summand for another point $O'$ and transform it using the properties of the skew product:
$$\overrightarrow{O'A_1} \vee \overrightarrow{O'A_2} = \left(\overrightarrow{O'O} + \overrightarrow{OA_1}\right) \vee \left(\overrightarrow{O'O} + \overrightarrow{OA_2}\right) = \overrightarrow{O'O} \vee \overrightarrow{O'O} + \overrightarrow{O'O} \vee \left(\overrightarrow{O'A_2} - \overrightarrow{O'A_1}\right) + \overrightarrow{OA_1} \vee \overrightarrow{OA_2} = \overrightarrow{O'O} \vee \overrightarrow{A_1A_2} + \overrightarrow{OA_1} \vee \overrightarrow{OA_2}.$$

5 See also article [5]. A somewhat different, coordinate approach to the definition and derivation of the properties of oriented area is used in article [6]. The geometric and physical meaning of oriented area in the case of a self-intersecting polygonal line is discussed in article [7].

⟦folio 17⟧

---
running_head:
folio:
---

Similarly we rewrite the remaining summands and add all $n$ equalities term by term:
$$\overrightarrow{O'A_1} \vee \overrightarrow{O'A_2} + \ldots + \overrightarrow{O'A_n} \vee \overrightarrow{O'A_1} =$$
$$= \overrightarrow{O'O} \vee \left( \overrightarrow{A_1A_2} + \ldots + \overrightarrow{A_nA_1} \right) + \overrightarrow{OA_1} \vee \overrightarrow{OA_2} + \ldots$$
$$\ldots + \overrightarrow{OA_n} \vee \overrightarrow{OA_1}.$$
Since $\overrightarrow{A_1A_2} + \ldots + \overrightarrow{A_nA_1} = 0$, the right-hand side is equal to $\overrightarrow{OA_1} \vee \overrightarrow{OA_2} + \ldots + \overrightarrow{OA_n} \vee \overrightarrow{OA_1}$, and so the definition is correct.
In particular, in the case of the triangle $ABC$ this definition for $O = A$ turns into the formula with which we began:
$$[ABC] = \frac{1}{2} \overrightarrow{AB} \vee \overrightarrow{AC}.$$
The fact that under uniform motion of the points $A_1, A_2, \ldots, A_n$ along straight lines the oriented area $[A_1A_2 \ldots A_n]$ is expressed by a polynomial of degree at most 2 in time follows directly from the definition: above we proved it for any triangle with two moving vertices, and $[A_1A_2 \ldots A_n]$ is the sum of the oriented areas of the triangles $OA_1A_2, OA_2A_3, \ldots$. Lemma 1 is proved.

Exercises

7. Prove that the oriented area of the parallelogram $ABCD$ is equal to $\overrightarrow{AB} \vee \overrightarrow{AD}$, and for an arbitrary quadrilateral $[ABCD] = \frac{1}{2} \overrightarrow{AC} \vee \overrightarrow{BD}.$

8. The vertices of a triangle move along straight lines with constant velocities; at time $t$ they are at the points $A_t, B_t, C_t$. Prove that if the triangle $A_1B_1C_1$ is similar to the triangle $A_0B_0C_0$ and these triangles are oppositely oriented, then
$$[A_tB_tC_t] = (1-t)^2 [A_0B_0C_0] + t^2 [A_1B_1C_1].$$
It remains to prove one more property that we used in connection with Simpson's formula.

Lemma 2. The "ordinary" area of a polygon is equal to the absolute value of its oriented area.

Proof. We restrict ourselves to the case of a polygon $A_1A_2 \ldots A_n$ inside which there is a point $O$ from which all the sides are visible (fig. 11), including non-convex polygons. Let us write the definition of $[A_1A_2 \ldots A_n]$ with respect to this point. The segments $OA_i$ divide the polygon into $n$ triangles, so its (ordinary) area $S$ is equal to the sum of their areas. On the other hand, any two adjacent triangles $OA_{i-1}A_i$ and $OA_iA_{i+1}$ lie on opposite sides of $OA_i$ and therefore are oriented alike. Consequently the signs of their oriented areas are the same, whence
$$\|[A_1A_2 \ldots A_n]\| = \|[OA_1A_2]\| + \ldots + \|[OA_nA_1]\| = S.$$
The proof in the general case is carried out by induction with the help of the well-known theorem that every polygon has a diagonal lying entirely inside it. If we write the definition of the areas of the two pieces into which the polygon is divided by such a diagonal, we get two sums of areas of triangles, where the area of the triangle adjoining the diagonal occurs once in each of the sums, but with different signs. On addition these terms cancel, and the remaining triangles form precisely the sum for the original polygon. We leave the details to the readers.

References

1. V. Rabinovich. Computing volumes with the help of Cavalieri's principle. "Kvant", 1972, no. 6.
2. D. Tereshin. The converse of Cavalieri's principle. "Kvant", 1994, no. 2.
3. S. Lurie. The mathematical epic of Cavalieri. "Kvant", 1994, no. 2.
4. K. Kokhas. The magic argument of the chord. "Kvant", 2024, no. 3.
5. A. Lopshin. Areas of oriented figures. "Kvant", 1978, no. 3.
6. N. Vazumen. The area formula. "Kvant", 1981, no. 4.
7. A. Toom. How many areas does a polygon have? "Kvant", 1984, no. 12.
