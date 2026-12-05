---
id: 1992-12-kushnir-o-dvuh-formulah-eylera-66bda36c
issue: kvant_1992_12
year: 1992
number: "12"
title: On Two Euler Formulas
authors:
  - Кушнир И. А.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 45
page_last: 48
page_labels: 43-46
lang: en
source: kvant_digital
extraction: vision
content_sha256: 3bb733ca03a310ad4d61c166886afc930b5f75c73c3df9f9d858521478403378
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/12/articles/10_kushnir-o-dvuh-formulah-eylera-66bda36c.md
source_content_sha256: e96b6584b2aa0020bd4d10f47e6bb85b958b01748d13a2018a56f4d257e564df
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 43⟧

---
running_head:
folio:
---

On Two Euler Formulas
I. KUSHNIR

Polygons do not have fewer vertices than a triangle, so in a certain sense it is the simplest of the polygons. Nevertheless the triangle seems inexhaustible: from whatever side one looks, some useful properties are sure to turn up. The Euler formulas discussed here describe two more facts from the rich set of properties associated with this geometric figure.

Let $X$ be an arbitrary point of the plane, and $X_a, X_b, X_c$ its projections onto the sides $BC, AC, AB$ of triangle $ABC$. The triangle $X_aX_bX_c$ is called the pedal triangle.

The first Euler formula establishes a relation between the area $S$ of triangle $ABC$ and the area $S_X$ of the pedal triangle:

$$S_X = \frac{1}{4} S \left| 1 - \frac{OX^2}{R^2} \right|$$

(here $O$ and $R$ are the centre and radius of the circle circumscribed about triangle $ABC$).

To prove this formula we shall need two lemmas.

Lemma 1. If the segments $AX, BX$ and $CX$ are extended to meet the circle circumscribed about triangle $ABC$, the triangle $A'B'C'$ obtained will be similar to the pedal triangle.

Exercise 1. Let the point $X$ move parallel to one of the sides of triangle $ABC$. How does the mutual position of the pedal triangle and the triangles $ABC$ and $A'B'C'$ change?

Proof. Let $X$ first lie inside this triangle (Fig. 1). The points $X, X_b, A$ and $X_c$ lie on one circle, since

⟦folio 44⟧

---
running_head:
folio:
---

they form two right triangles with a common hypotenuse. Therefore the angles $XX_bX_c$ and $XAX_c$ are equal, as inscribed angles subtending the same arc. Similarly, the points $X, X_b, C$ and $X_a$ lie on one circle, and the angles $X_aX_bX_c$ and $X_aCX$ are equal. But the angle $A'B'B$ equals the angle $A'AB$, since it subtends the same arc of the circle circumscribed about $\Delta ABC$, and the angle $BB'C'$ for the same reason equals the angle $BCC'$. Therefore $\angle A'B'C' = \angle X_aX_bX_c$. It is proved similarly that the angles $X_bX_aX_c$ and $B'A'C'$ are equal. Then the triangles $X_aX_bX_c$ and $A'B'C'$ are similar by two angles.

The same considerations as in the case just treated make it possible to verify that Lemma 1 holds when the point $X$ lies on a side of triangle $ABC$ (Fig. 2) and when the point $X$ is outside triangle $ABC$ but inside its circumscribed circle (Fig. 3).

Exercise 2. Carry out the proof for these cases yourself.

Let now the point $X$ lie outside the circumscribed circle of triangle $ABC$ (Fig. 4). The points $X, X_a, C, X_b$ lie on one circle; therefore $\angle XX_bX_a = \angle XCX_a$. On the other hand, the points $X, X_c, X_b$, A also lie on one circle, therefore $\angle XAB = \angle XX_bX_c$. But $\angle XAB = \angle A'CB$, whence $\angle A'B'C' = \angle A'CC' = \angle A'CB - \angle C'CB = \angle XX_bX_c - \angle XX_bX_a = \angle X_aX_bX_c$.

It remains to prove the equality of some other two angles of triangle $A'B'C'$ and of the pedal triangle. Let us prove that $\angle X_bX_aX_c = \angle C'A'B'$.

The right angle $XX_aC$ equals the sum of three angles $-XX_aX_b, X_bX_aX_c$ and $X_cX_aC$:
$$\pi/2 = \angle XX_aX_b + \angle X_bX_aX_c + \angle X_cX_aC. \quad (*)$$

From the circle passing through the points $X, X_a, C$ and $X_b$ one sees that $\angle XX_aX_b = \angle XCX_b$. On the other hand, from the circle passing through the points $X, X_a, B$ and $X_c$ we have $\angle X_cX_aB = \angle X_cX_B$, and from the right triangle $XX_cB$ we have $\angle X_cX_B = \pi/2 - \angle B'BX_c$. But $\angle B'BX_c = \angle B'BA = \angle B'CA = \angle B'CC' + \angle C'CA = \angle B'CC' + \angle XCX_b$. Substituting into formula (*), we obtain
$$\pi/2 = \angle XCX_b + \angle X_bX_aX_c + \pi/2 - \angle B'CC' - \angle XCX_b,$$
whence
$$\angle X_bX_aX_c = \angle B'CC',$$
but
$$\angle B'CC' = \angle C'A'B'.$$

So in this case too Lemma 1 holds.

Lemma 2. The triangles $BXC$ and $B'XC'$ are similar.

Proof. Let $X$ lie inside triangle $ABC$ (Fig. 1). Then the angles $C'CB$ and $C'B'B$ are equal, as inscribed angles subtending the same arc; similarly the angles $B'C'C$ and $B'BC$ are equal.

If $X$ is outside triangle $ABC$, these triangles are formed by two secants and are therefore similar (why?).

Now we can at last prove the first Euler formula.

⟦folio 45⟧

---
running_head:
folio:
---

$R_X$ is the radius of the circle circumscribed about triangle $X_aX_bX_c$. Expressing the areas of triangle $ABC$ and of the pedal triangle through their sides and the radii of their circumscribed circles, we obtain:

$$\frac{S_X}{S} = \frac{R}{R_X} \cdot \frac{X_bX_c \cdot X_aX_c \cdot X_aX_b}{BC \cdot AC \cdot AB}.$$

By Lemma 1 the triangles $A'B'C'$ and $X_aX_bX_c$ are similar, therefore

$$R:R_X = B'C' : X_bX_c$$

and

$$\frac{S_X}{S} = \frac{B'C' \cdot X_aX_b \cdot X_aX_c}{BC \cdot AC \cdot AB}.$$

From the circle passing through the points $X_a$, $X$, $X_b$, $C$ we have

$$X_aX_b = CX \sin \angle X_bCX_a = CX \frac{AB}{2R}.$$

Similarly

$$X_aX_c = BX \sin \angle X_aBX_c = BX \frac{AC}{2R}$$

Substituting into the formula for the ratio of areas, we obtain

$$\frac{S_X}{S} = \frac{1}{4R^2} \cdot \frac{B'C'}{BC} \cdot BX \cdot CX.$$

By Lemma 2 $B'C' : BC = B'X : CX$, therefore

$$\frac{S_X}{S} = \frac{1}{4R^2} B'X \cdot BX.$$

But

$$B'X \cdot BX = |R - OX| \cdot (R + OX) = |R^2 - OX^2|$$

(prove this!). Consequently,

$$S_X = \frac{S}{4} \left| 1 - \frac{OX^2}{R^2} \right|.$$

So we have proved the first Euler formula.

Exercise 3. Prove that if the point $X$ lies inside the circumscribed circle of triangle $ABC$, then the following inequalities hold:

a) $S_X \leq S/4$,

b) $\frac{d_bd_c}{bc} + \frac{d_a d_c}{ac} + \frac{d_a d_b}{ab} \leq \frac{1}{4}$,

where $a, b, c$ are the lengths of the sides $BC, AC, AB$ of triangle $ABC$, and $d_a, d_b, d_c$ are the distances from $X$ to these sides respectively.

It also follows from this formula that if the point $X$ lies on the circumscribed circle of triangle $ABC$, then the points $X_a$, $X_b$ and $X_c$ lie on one line (the Simson line). Indeed, in this case $OX = R$, that is, $S_X = 0$.

Let us now prove the second Euler formula, connecting the radii of the inscribed and circumscribed circles of a triangle. Let $J$ be the centre of the inscribed circle of triangle $ABC$, $r$ its radius; $O$ and $R$, as before, are the centre and radius of its circumscribed circle. Then

Fig. 4.

Fig. 5.

⟦folio 46⟧

---
running_head:
folio:
---

$$OJ^2 = R^2 - 2Rr.$$
Lemma. Let the inscribed circle touch the sides BC, AC and AB of triangle ABC at the points $K_a, K_b, K_c$ respectively (Fig. 5). Then the area of triangle $K_aK_bK_c$ is to the area of triangle ABC as $r:2R$.

Indeed, for the area $S_J$ of triangle $K_aK_bK_c$ we have:

$$S_J = \frac{1}{2} r^2 (\sin BAC + \sin ABC) + \sin ACB) = \frac{r^2}{4R} (a + b + c).$$

Taking into account that $S = r(a + b + c)/2$, we obtain the required ratio:

$$\frac{S_J}{S} = \frac{2r^2(a + b + c)}{4R(a + b + c)} = \frac{r}{2R}.$$

Let us now prove the second Euler formula. For this we write the first Euler formula for the point X coinciding with the point J:

$$S_J = \frac{S}{4} \left(1 - \frac{OJ^2}{R^2}\right).$$

From the lemma just proved we have

$$S_J = \frac{Sr}{2R},$$

therefore

$$\frac{r}{R} = \frac{1}{2R^2} (R^2 - OJ^2)$$

(Beginning on p. 37)

all numbers," said the Cat, going back to her washing. "They are called 'natural.' True, among them there are also really simple ones..."

Alice was about to ask what these "really simple numbers" might be, but then "Not-quite-Dinah" declared with unexpected passion:

"I shall simply name the natural numbers! Each of them is beautiful in its own way!"

And slowly, in time with her movements while washing, the Cat began to count:

"One, two, three, four, five, six, seven, eight, ni..."

"Enough!" Alice cried loudly, guessing that infinity was threatening her again. And, since "Not-quite-Dinah" was still sitting upside down, Alice repeated her second question:

"Why are you upside down?"

Alice never forgot which questions she had not yet received answers to!...

$$OJ^2 = R^2 - 2Rr.$$
Exercise 4. Prove that $R \geq 2r$.

It is interesting that for a tetrahedron a formula analogous to the second Euler formula holds:

$$OJ^2 = R^2 - 2R_0r_0,$$

where $O$ is the centre of the circumscribed sphere, $R$ its radius, $J_0$ the centre of the circle inscribed in one of the faces, $r_0$ its radius, and $R_0$ the radius of the circle circumscribed about this face.

Exercise 5. Prove the second Euler formula for a tetrahedron.

6. The circle inscribed in triangle ABC touches its midline. Find the angle BAC if it is known that the centre of the circumscribed circle lies on the inscribed circle.

7. Construct a triangle from $R, r, a$.

8. The sides of a triangle form a geometric progression $b > a > c$. Prove that the distance from the vertex opposite the side of middle length of the triangle is the geometric mean between the diameter of the inscribed circle and the radius of the circumscribed circle.

9. Prove that if $h$ and $l$ are the altitude and bisector drawn from the vertex A of triangle ABC, then $h/l \geq \sqrt{2r/R}$.

10. Prove that $S_X \leq (S_a + S_b + S_c)/3$, where $S_a, S_b, S_c$ are the areas of the triangles $AX_bX_c, BX_aX_c, CX_bX_c$.

11. In a right triangle ABC the point X is the centroid of triangle $X_aX_bX_c$. Prove that $S_X = 2S/9$.
