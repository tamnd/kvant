---
id: 1992-2-tereshin-vpisannyiy-chetyirehugolnik-d180151c
issue: kvant_1992_2
year: 1992
number: "2"
title: The Inscribed Quadrilateral
authors:
  - Терёшин Д. А.
rubric: shkola-v-kvante
page_first: 39
page_last: 41
page_labels: 37-39
lang: en
source: kvant_digital
extraction: vision
content_sha256: f703f99a3bf0907f92300958828bb2f46a9d1a7a6c45ffbf69f5ca9ac600bce2
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/02/articles/12_tereshin-vpisannyiy-chetyirehugolnik-d180151c.md
source_content_sha256: 2985c4bfc54cf44941b70d2335c2c659868123d1a757f8620be5a440f6731a7a
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 37⟧

---
running_head:
folio:
---

Mathematics 9—11
The Inscribed
Quadrilateral

In this note we consider the properties of an inscribed quadrilateral. Recall that a polygon is called inscribed if there is a circle on which all its vertices lie. This circle is called the circumscribed circle of the polygon. It is known that a circle can be circumscribed about any triangle. An example of an inscribed quadrilateral is also easy to give: a square. However, however hard one tries to circumscribe a circle about a rhombus that is not a square, nothing comes of it! So it is useful to single out, among all quadrilaterals, the class of those about which a circle can be circumscribed.

We begin with this. A necessary condition for a circle to be circumscribable about a quadrilateral is already known (A. Pogorelov, "Geometry 7—11"): the sum of the opposite angles of an inscribed quadrilateral is equal to 180°. This is easily proved with the help of the theorem on an angle inscribed in a circle.

Let us prove that this same condition is also sufficient.

Consider a quadrilateral ABCD. Let $\angle DAB + \angle DCB = 180^\circ$. Circumscribe a circle about triangle ABD and show that the point C also lies on this circle. Suppose it does not. Then it lies either outside the circle (fig. 1, a) or inside the circle (fig. 1, b). Let the line BC meet the circle at the points B and E (possibly coinciding, if C lies outside the circle and BC is a tangent). Join the points E and D. Note now that $\angle BED = \angle BCD$, since, on the one hand, the quadrilateral ABED is inscribed, so $\angle DAB + \angle DEB = 180^\circ$, and on the other hand, by hypothesis, $\angle BAD + \angle BCD = 180^\circ$. But then the lines DC and DE are parallel. And since they have the common point D, this means that they coincide, that is, the points C and E coincide as well. Thus the quadrilateral ABCD is inscribed.

So we have proved

Theorem 1. For a circle to be circumscribable about a quadrilateral, it is necessary and sufficient that the sum of its opposite angles be equal to 180°.

Exercise 1. Prove that a circle can be circumscribed about a trapezoid if and only if it is isosceles.

Let us now find out where the centre of the circle circumscribed about a quadrilateral is, if it exists. The following holds.

Statement. If a quadrilateral is inscribed, then the centre of the circle circumscribed about it is the point of intersection of the midpoints

Fig. 1.

⟦folio 38⟧

---
running_head:
folio:
---

Exercise 2. Prove this statement.

The inscribed quadrilateral has a number of interesting properties. One of them was proved by the ancient Greek mathematician and astronomer Claudius Ptolemy (c. 100 AD—c. 178 AD) in his famous work the "Almagest". Here is this theorem, which now bears Ptolemy's name:

Theorem 2. The product of the diagonals of an inscribed quadrilateral is equal to the sum of the products of its opposite sides.

A proof of this theorem was published in our magazine (see, for example, the article "Ptolemy's theorem and some trigonometric relations" in No. 4 for 1991).

Exercise 3 (generalized Ptolemy's theorem). The quadrilateral ABCD is inscribed in a circle. Four circles touch the given one at the points A, B, C and D. Let a, b, c, d, e and f be the lengths of the common external tangents to the circles touching the given one at the points A and B, B and C, C and D, D and A, A and C, B and D respectively. Prove that ef=ac+bd.

Another ancient Greek, Heron of Alexandria (c. 1st century AD), is the author of the well-known formula for the area of a triangle in terms of the lengths of its sides

$$S = \sqrt{p(p-a)(p-b)(p-c)},$$

where a, b, c are the sides of the triangle and p is its semiperimeter.

It turns out that this formula generalizes to the case of an inscribed quadrilateral, namely the following holds

Theorem 3. If an inscribed quadrilateral has sides of lengths a, b, c and d, then its area S can be computed by the formula

$$S = \sqrt{(p-a)(p-b)(p-c)(p-d)},$$

where p = $\frac{a+b+c+d}{2}$ is the semiperimeter of the quadrilateral.

This theorem was established by the Indian mathematician Brahmagupta (c. 598 AD—660 AD). His work "The Improved Doctrine of Brahma" has come down to us; a considerable part of it consists of mathematical results. In it, in particular, are set out methods of solving quadratic equations and the rule for summing an arithmetic progression.

Let us prove Brahmagupta's formula. For this, divide the quadrilateral ABCD with sides a, b, c and d by the diagonal AC into two triangles (fig. 2). By the law of cosines

$$AC^2 = a^2 + b^2 - 2ab \cos B = c^2 + d^2 - 2cd \cos D.$$

Since ABCD is an inscribed quadrilateral, $\angle D = 180^\circ - \angle B$, and therefore cos D = -cos B, sin D = sin B. Consequently,

$$a^2 + b^2 - 2ab \cos B = c^2 + d^2 + 2cd \cos B,$$

or

$$a^2 + b^2 - c^2 - d^2 = 2(ab + cd) \cos B.$$ (1)

The area of the quadrilateral equals the sum of the areas of the triangles into which its diagonal divides it, that is,

$$S = \frac{1}{2} ab \sin B + \frac{1}{2} cd \sin D = \frac{1}{2} (ab + cd) \sin B,$$

or

$$4S = 2(ab + cd) \sin B.$$ (2)

Square the equalities (1) and (2) and add them, taking into account that $\cos^2 B + \sin^2 B = 1$. We get that

$$16S^2 + (a^2 + b^2 - c^2 - d^2)^2 = (2ab + 2cd)^2.$$

⟦folio 39⟧

---
running_head:
folio:
---

Hence
$$16S^2 = (2ab + 2cd)^2 - (a^2 + b^2 - c^2 - d^2)^2 = (2ab + 2cd - (a^2 + b^2 - c^2 - d^2)) = ((c + d)^2 - (a - b)^2)((a + b)^2 - (c - d)^2) = (c + d - a + b)(c + d + a - b) \times (a + b - c + d)(a + b + c - d) = (2p - 2a)(2p - 2b)(2p - 2c)(2p - 2d) = 16(p - a)(p - b)(p - c)(p - d).$$
Finally we get that
$$S = \sqrt{(p - a)(p - b)(p - c)(p - d)}.$$
The theorem is proved.

Exercise 4. Prove that if a quadrilateral with sides $a, b, c$ and $d$ is inscribed in a circle of radius $R$, then its area is equal to
$$S = \frac{1}{4R} \sqrt{(ab + cd)(bc + ad)(ca + bd)}.$$

An inscribed quadrilateral whose diagonals are mutually perpendicular has a number of very interesting properties. We state some of them.

Property 1. The line through the point of intersection of the diagonals and perpendicular to one of the sides bisects the opposite side.

Property 2. The distance from the centre of the circumscribed circle to any of the sides is equal to half the opposite side.

Property 3. The sum of the squares of the sides is equal to eight times the radius of the circumscribed circle.

Property 4. The broken line whose vertices are two opposite vertices of the quadrilateral and the centre of the circumscribed circle divides the area of the quadrilateral in half.

Let us prove property 1. Let $ABCD$ be an inscribed quadrilateral whose diagonals are perpendicular, and let the line $l$ pass through the point $E$ of intersection of the diagonals and be perpendicular to the side $BC$. Denote its points of intersection with the sides $BC$ and $AD$ by $F$ and $G$ (fig. 3). Then $\angle BCA = \angle BDA$, $\angle BCA = \angle BEF$, $\angle BEF = \angle GED$. Therefore $\angle GED = \angle BDA$, that is, EGD is an isosceles triangle. Similarly AEG is also an isosceles triangle, that is, AG=GE=GD.

Exercise 5. Prove properties 2, 3 and 4.

In conclusion we suggest solving a few more problems connected with the inscribed quadrilateral.

Problems
1. $ABCD$ is an inscribed quadrilateral whose sides, extended, meet at the points $E$ and $K$. Prove that the points where the bisectors of the angles $AED$ and $AKB$ meet the sides of the quadrilateral $ABCD$ are the vertices of a rhombus.

2. Let $P, Q$ and $M$ be, respectively, the points of intersection of the diagonals of an inscribed quadrilateral and of the extensions of its opposite sides. Prove that the centre of the circle circumscribed about this quadrilateral coincides with the orthocentre of the triangle $PQM$.

3. The diagonals of an inscribed quadrilateral $ABCD$ are mutually perpendicular. From the vertices $A$ and $B$ perpendiculars are dropped to the side $CD$, meeting the diagonals at the points $K$ and $M$. Prove that AKMB is a rhombus.

4. $ABCD$ is an inscribed quadrilateral. The perpendicular to $AB$ erected at the point $A$ meets the line $CD$ at the point $M$, and the perpendicular to $AD$ erected at the point $A$ meets the line $BC$ at the point $N$. Prove that MN passes through the centre of the circumscribed circle.

5. Prove that if a quadrilateral is inscribed in a circle, then the product of the distances from a point lying on this circle to two opposite sides is equal to the product of the distances from this point to the other two sides, and also to the product of the distances from the same point to the diagonals.

D. Tereshin
