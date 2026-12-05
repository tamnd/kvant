---
id: 2025-2-baharev-chelnokov-why-tochki-poluopisannyie-okruzhnosti-i-pryamaya-eylera-5746c5fa
issue: kvant_2025_2
year: 2025
number: "2"
title: Why-points, semi-inscribed circles and the Euler line
authors:
  - Бахарев Ф. Л.
  - Челноков Г. М.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 47
page_last: 52
page_labels: 46-50
tag: UGUG
lang: en
source: kvant_digital
content_sha256: 5d0bf45ad67a67ad5e4b52b9ff912670cc4c21d2d6c0c94dae6711272e31a519
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/02/articles/12_baharev-chelnokov-why-tochki-poluopisannyie-okruzhnosti-i-pryamaya-eylera-5746c5fa.md
source_content_sha256: a185f7e52315f71e9a0c3139f42bd76dc74578887dbe972253e2c252daa83838
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

MATHEMATICAL CIRCLE

Why-points, semi-inscribed circles and the Euler line

F. BAKHAREV, G. CHELNOKOV

The appearance of the Why-point

Over the last few decades olympiad geometry has acquired a terminology, a considerable part of which cannot yet be called generally accepted. Some names are current only in Russian-language writing (lemmas about sparrows [1], problem 255 [2], the lemma about cyclists [3]), others mainly in English-language literature (Queue point, Iran lemma, Shooting Death Star lemma [4, 5]). In this article we shall discuss a point whose name has not yet taken root. It is sometimes mentioned as the ISL $2011 G4 point^{1}$, and recently a name has appeared that is less clumsy but still not very good: the Why-point (see, for example, [6]). Without claiming to settle the question of the name, we shall describe the constructions connected with these points, some of which are the authors' own observations. Before turning to definitions, we examine two problems that were set at the final stages of the All-Russian Olympiad for schoolchildren. The names of the points have been changed from the original statements.

1 ISL – IMO Short List – the selected problems from which the paper of the International Mathematical Olympiad (IMO) is ultimately put together. The number G4 means that the problem was placed fourth in the list of geometry problems. The 2011 shortlist proposed 8 geometry problems. Problem G4 was proposed by Russia; its author is Mikhail Isaev.

DOI: https://doi.org/10.4213/kvant20250204

⟦column⟧

Fact 1 (All-Russian Olympiad, 2015). An acute triangle ABC (AB < AC) is inscribed in a circle: (fig. 1). Let G be the point of intersection of its medians, and AD the altitude. The ray GD meets : at the point Y. Then the circumcircle of triangle YDB is tangent to the line AB. Proof. The homothety with centre Fig. 1 at the point G and ratio 2 takes the nine-point circle of triangle ABC to its circumcircle :, so the image of the point D, the point K, lies on :, and AK P BC (fig. 2). Fig. 2 Thus BAKC is an isosceles trapezoid and  ABC  KCB. Using the equality  KCB  KYB, we conclude that  ABD  DYB and, consequently, the circle (BYD) circumscribed about triangle BYD is tangent to the line AB. Remark 1. In the proof we used the notation (BYD) for the circumcircle of triangle BYD. We shall continue to use this notation without further explanation. Remark 2. In what follows we shall assume by default that triangle ABC is acute, AB < AC, and carry out all proofs in this case. Note that all the statements proved remain true for a non-acute triangle as well.

Exercise 1. A line is drawn through the vertex A of the triangle; it meets the side BC at the point X and the circumcircle : a second time at the point Z. Using the notation introduced above, prove that the circle (XYZ) passes through the point D.

The next statement looks somewhat harder, but the considerable similarity of both the condition and the proof is striking. It is all the more surprising that both problems were set in the final of the All-Russian Olympiad only three years apart.

⟦folio 46⟧

---
running_head:
folio:
---

Fact 2 (All-Russian Olympiad, 2018).
In triangle ABC the points N and L are the midpoints of the sides AB and AC respectively, and the point
D is the foot of the altitude drawn from the vertex A (fig. 3).
On the segment NL a point J is chosen such that BJ = CJ. The ray JD meets the circle Ω at the point Y.
Then the points C, L, J and Y lie on one circle.

Proof. We use the notation introduced earlier for the points M, G, K. Triangle BJC is isosceles, so the segments JM and BC are perpendicular, and then MJ is an altitude of triangle MNL (fig. 4).

The homothety with centre at the point G and ratio (-2) takes triangle MLN to triangle ABC, and the circle (MLN) to the circle Ω. Under it the point J goes to the point D as the corresponding foot of an altitude, and D,
in its turn, goes to the point K, and, as before, AK || BC. Consequently the chain of equalities holds

$$\angle KYC = \angle KAC = \angle ACB = \angle ALN,$$

i.e. the quadrilateral CLJY is cyclic.

These constructions, not the most remarkable in appearance, carry a great many properties. Before getting acquainted with them, we introduce terminology:

• the point Y is the Why-point (or, more precisely, the A-Why-point) of triangle ABC;
• the line AY is the Why-cevian (or, more precisely, the A-Why-cevian);
• the circle (NLY) is the Why-circle.

Remark 3. We shall use the notation already introduced for the points without additional comment. The exceptions are only a few problems given as exercises, and auxiliary elements, where it is appropriate to use independent notation.

Further properties of the Why-point

The Why-point can be defined in a triangle by means of the following statement.

Fact 3. Let the tangent at the point A to the circumcircle Ω of triangle ABC meet the line BC at the point T. Then the Why-point Y lies on the circle Ω_a = (TDA) (fig. 5).

Proof. The angle DTA is equal to the half-difference of the arcs AC and AB of the circle Ω. Since the ray YD meets the circle Ω at the point K, the fourth vertex of the trapezoid AKCB, the angle AYK is equal to the half-difference of the arcs AC and SK and equals the angle DTA. Consequently the points A, D, Y, T lie on one circle.

Remark 4. Note that the point T is well known to lovers of geometry: it is the centre of the so-called Apollonian circle of the triangle (see, for example, [7, chapter VIII] and [8, 9]).

Exercise 2. Prove that the circle (ADY) meets the midline NL at a point lying on the bisector of the angle A.

The following statement is a reformulation of the problem from the shortlist of the 2011 International Olympiad already mentioned.

Fact 4 (ISL, 2011, G4). The Why-circle is tangent to the circumcircle of the triangle.

Proof. To prove the tangency of the circles we check that Ω and (NLY) have a common tangent at the point Y. By Fact 3 the segment AT is a diameter of the circle (ATY). Consequently the centre O_a of this circle lies on the line NL (fig. 6). The line O_a A is tangent to the circle Ω, and so is tangent also to the circle (ANL), the image of Ω under the homothety with centre at the point A and ratio 1/2. Therefore O_a A^2 = O_a N · O_a L by the theorem on the product of the segments of a secant. Fur-

⟦folio 47⟧

---
running_head:
folio:
---

thermore, $O_aY$ is also tangent to $\Omega$, for example by the same theorem on the product of the segments of a secant and the equality $O_aA = O_aY$. Now the equalities
$$O_aY^2 = O_aA^2 = O_aN \cdot O_aL$$
show that the line $O_aY$ is tangent also to the circle (NLY).

Remark 5. In fact we have established that the circle $\Omega_a = (ATY)$ is perpendicular to the circle $\Omega$. This can also be derived from the corresponding property of Apollonian circles (see [7, chapter VIII, statement 69]). Indeed, the $A$-Apollonian circle of triangle $ABC$ is obtained from $\Omega_a$ by a homothety with centre at the point $A$ and ratio 2.
We prove one more property of the Why-point, but first we formulate an important lemma.

Lemma 1. Let four points $A, B, C, D$ be given on a line, with $\frac{CA}{CB} = \frac{DA}{DB}$, and let the point $M - the midpoint of the segment $AB$. Then $CA \cdot CB = CM \cdot CD$.

Proof. Consider the line $AB$ as a coordinate line with origin $C$. We denote the coordinates of the points $A, B, M, D$ by $a, b, m, d$ respectively, where $m = \frac{a+b}{2}$. The proportion in the condition is rewritten as $\frac{|a|}{|b|} = \frac{|a-d|}{|b-d|}$, i.e. $|ab-ad| = |ab-bd|$, but, since the points $A$ and $B$ do not coincide, the modulus can be opened in only one way, namely $ab-ad = bd-ab$, whence $ab = \frac{a+b}{2} \cdot d$, as was required.

Remark 6. The last equality in the proof of the Lemma can be rewritten as $d = \frac{2}{1+a}$, therefore the quadruple of points $A, B, C, D$ (in this order) is called a harmonic quadruple. A more careful definition and examples of use can be found, for example, in [10].

Exercises

3. Check that in a coordinate system with origin at the point $A$ the coordinate of the point $B$ is the harmonic mean of the coordinates of the points $C$ and $D$.

4. In triangle $ABC$ the cevians $AD$, $BE$ and $CF$ are drawn, meeting at one point. The line $EF$ meets the line $AB$ at the point $D'$. Prove that the quadruple of points $B, C, D, D'$ is harmonic.

5. In triangle $ABC$ the cevians $AD$, $BE$ and $CF$ are drawn, meeting at one point. The line $EF$ meets the circle $\Omega$ at the points $E'$ and $F'$. Prove that the circle ($DE'F'$) passes through the midpoint of the segment $BC$.

Fact 5. Let the altitudes $BE$ and $CF$ of triangle $ABC$ meet at the point $H$. The line $EF$ meets the line $BC$ at the point $P$. Then the circle (PHD) passes through the point $Y$.

Proof. Applying the result of Exercise 4 to the altitudes of triangle $ABC$ and Lemma 1 to the harmonic quadruple $B, C, P, D$, we conclude that $DM \cdot DP = DB \cdot DC$. Since $DB \cdot DC = DY \cdot DK$ as the power of the point $D$ with respect to the circumcircle, the points $P, Y, M, K$ lie on one circle (fig. 7).

Рис 7

To prove that $P, Y, D, H$ lie on one circle, it suffices to check the equality of the angles $DPY$ and $DHY$ or, equivalently, $YKM$ and $DHY$. For this we first note that the right triangles $DYZ$ and $SMD$ are similar by two angles, where $S - the midpoint of $DK$, and then that the triangles $HYZ$ and $KMD$ are similar (each of them is obtained by doubling the corresponding side of the triangles of the previous pair).

Exercise 6. Prove that the line $ZY$ bisects the segment $PD$.

⟦folio 48⟧

KVANT 2025/No. 2

Three Why-points

Fact 6. The Why-cevians of a triangle meet at one point lying on the Euler line. Proof. Consider the circle $:_{a}$ that appeared in Fact 3, and the analogous circles $:_{b}$ and $:_{c}$. For the orthocentre of the triangle the equalities HD  HA HE  HB HF  HC hold, since the altitudes are radical axes of the circles constructed on the sides of the triangle as diameters. Consequently the point H has equal powers with respect to all three circles $:_{a}, :_{b}$ and $:_{c}$. Moreover, taking into account that OA, OB and OC (O, as usual, is the centre of the circle :) are tangent to $:_{a}, :_{b}$ and $:_{c}$ respectively, we conclude that the power of the point O with respect to all three circles is also the same. This means that the Euler line of triangle ABC is the common radical axis of these circles. Thus there exists a point having equal powers with respect to all three circles $:_{a}, :_{b}, :_{c}$ and with respect to the circle :. This point lies on all the Why-cevians and on the Euler line.

Exercises

7. Establish independently that the point G also has equal powers with respect to the circles $:_{a}, :_{b}, :_{c}. 8.$ Prove that the point of intersection of the Why-cevians lies on the line joining the point D to the point of intersection of the tangents to : at the points B and C.

Remark 7. The previous exercise shows that the point of intersection of the Why-cevians coincides with the centre of homothety of the orthic triangle DEF and the triangle formed by the tangents to the circle : at the points A, B and C. This point is known to geometers as the point X(25) of the Encyclopedia of Triangle Centers (see, for example, [11]).

Connection with semi-inscribed circles

Circles passing through two vertices of a triangle and touching the incircle internally are called semi-inscribed circles. It turns out that Why-points are closely connected with these points of tangency of the semi-inscribed circles.

⟦column⟧

Fig. 8

To see this connection, let us draw in the original configuration the tangents to the circle : at the vertices of the triangle. Let them bound a triangle A c B c C c, whose vertices are named accordingly. It is easy to see that the points A c, B c and C c are the inverse images of the midpoints of the sides M, L and N respectively with respect to the circle : (fig. 8). Since the Why-circle (NLY) is tangent to : at the point Y, its inverse image ( B c C c Y ) is also tangent to the circle : at the point Y. Since the circle : is the incircle of triangle A c B c C c, we conclude that the point Y is the point of tangency of the semi-inscribed circle in triangle A c B c C c. Let us formulate the corresponding statement. Fact 7. The point Y is the point of tangency of the incircle and a semi-inscribed circle of the triangle formed by the tangents at the points A, B, C to the circle :. Remark 8. Note that in the case of an obtuse triangle the argument above produces not an incircle but an excircle, and in the case of a right triangle a degeneration occurs altogether: the tangents at two vertices do not meet. The point of tangency of a semi-inscribed circle has in itself many remarkable properties. We prove one of the most important. Fact 8. The line AY passes through the centre $I_{a}$ of the excircle of triangle A c B c C c on the side B c C c (fig. 9). Proof. Let W be the midpoint of the arc B c C c of the circle ( YB c C c ). By the lemma

⟦folio 49⟧

---
running_head:
folio:
---

of Archimedes the points $Y$, $A$ and $W$ lie on one line (fig. 10). Moreover, $WB'^2 = WC'^2 = WA \cdot WY$, i.e. the point $W$ is the radical centre of the circle $\Omega$ and the points $B'$ and $C'$. The radical axis of the point $B'$ and $\Omega$ is the midline of triangle $B'AC$, since the powers of the midpoints of the segments $B'A$ and $B'C$ with respect to $B'$ and $\Omega$ are equal. Since $AC \parallel B'I_a$, the line containing this midline passes through the midpoint of the segment $AI_a$. Similarly, the radical axis of the point $C'$ and $\Omega$ is a midline of triangle $C'AB$, which also passes through the midpoint of the segment $AI_a$. It follows that the midpoint of $AI_a$ is the point $W$. Hence the points $I_a$, $A$, $W$ and $Y$ lie on one line.

Exercises

9. Prove that the line $AY$ passes through the midpoint of the altitude of triangle $A'B'C'$ dropped from the vertex $A'$ to the side $B'C'$.

10 (All-Russian Olympiad, 2003). The circle inscribed in triangle $A'B'C'$ touches its sides $B'C'$, $C'A'$ and $A'B'$ at the points $A$, $B$ and $C$ respectively. Consider the line equidistant from the point $A'$ and the line $BC$, and the two other lines constructed similarly. Prove that the triangle formed by these three lines has the same circumcentre as triangle $A'B'C'$.

Radical centres

We end the article by proving two beautiful facts about the radical centres of the three semi-inscribed circles and of the three Why-circles.

Fact 9. The radical centre of the three semi-inscribed circles of a triangle lies on the Euler line of the triangle formed by the points of tangency of its incircle with the sides.

Proof. Let, as before, $A$, $B$, $C$ be the points of tangency of the circle $\Omega$ inscribed in triangle $A'B'C'$ with its sides $B'C'$, $C'A'$ and $A'B'$ respectively, let $I_a$, $I_b$ and $I_c$ be the corresponding excentres of triangle $A'B'C'$ (fig. 11), and let the points $Y_a$, $Y_b$, $Y_c$ be the points of tangency of the corresponding semi-inscribed circles $\omega_a$, $\omega_b$, $\omega_c$ with $\Omega$ (the Why-points of triangle $ABC$). Let the tangents to $\Omega$ at the points $Y_a$, $Y_b$ meet at the point $C'$. Then $CC''$ is the radical axis of the circles $\omega_a$ and $\omega_b$. On the line $C'C'$

Fig. 11

by Brianchon's theorem lies the point of intersection of the lines $AY_a$ and $BY_b$; call it $O'$. Triangles $ABC$ and $I_aI_bI_c$ have pairwise parallel sides, hence they are homothetic and by Fact 8 the centre of homothety is $O'$. We have established that one of the three radical axes passes through the point $O'$; it is established similarly that the other two pass through it as well, and so $O'$ is the radical centre of the circles $\omega_a$, $\omega_b$, $\omega_c$. The centre of homothety lies on the line joining the orthocentres of the triangles, but the orthocentre of triangle $I_aI_bI_c$ is the centre of the circle $\Omega$, and so the line joining the orthocentres is the Euler line of triangle $ABC$.

For the final chord we shall need the following statement, which we leave to the reader as an exercise.

Lemma 2. Let circles $\omega_1$, $\omega_2$, $\omega_3$ be given with radical centre $A$. Under inversion with respect to a circle $\Omega$ with centre $O$ they go to circles $\omega_1^*, \omega_2^*, \omega_3^*$ with

⟦folio 50⟧

KVANT 2025/No. 2

radical centre A c. Prove that the points $A,^{A} c, O$ lie on one line. Fact 10. The radical centre of the Why-circles lies on the Euler line. Proof. Let the tangents to the circumcircle of triangle ABC drawn at the vertices meet at the points A c, B c, C c. Then by Fact 9 the radical centre U of the semi-inscribed circles of triangle$^{A}$ $c^{B} c^{C} c$ lies on the Euler line of triangle ABC. Under inversion with respect to the circumcircle the semi-inscribed circles of $triangle^{A} c^{B} c^{C} c$ go to the Why-circles of triangle ABC. By Lemma 2 the radical centre U, the centre of inversion and the radical centre of the Why-circles lie on one line. But the first two of these points lie on the Euler line, so the third lies on it too.

Exercises

11. In triangle ABC the altitude AD is drawn, and the point H is the orthocentre of triangle ABC. The point Z is symmetric to the point H with respect to D, and Y is the Why-point corresponding to the vertex A. Prove that the circle (DYZ) is tangent to the line BC. 12. In triangle ABC the altitude AD is drawn, and the point Dc on the side BC is such that BD c CD. Prove that  BAY  CADc, where Y is the A-Why-point. 13. The altitudes BE and CF of triangle ABC meet at the point H. Prove that the projection of H onto EF lies on the line AY, where Y is the A-Why-point. 14. The points $Y_{a}, Y_{b}$ and $Y_{c}$ are the Why-points of triangle ABC corresponding to the vertices A, B and C. The extension of the median from the vertex A meets the circumcircle of triangle ABC a second time at the point D. Prove that the lines $Y_{b} Y_{c}, Y_{a} D$ and BC meet at one point. 15. The points $Y_{b}$ and $Y_{c}$ are the Why-points of triangle ABC corresponding to the vertices B and C. The points E and F are the feet of the altitudes from the vertices B and C. Prove that $Y_{b}, Y_{c}, E$ and F lie on one circle. 16. The points $Y_{b}$ and $Y_{c}$ are the Why-points of triangle ABC corresponding to the vertices B and C. The point D is the foot of the altitude from the vertex A. Prove that the circle $( DY_{b} Y_{c} )$ passes through the midpoint of the side BC. 17. The altitudes AD, BE and CF of triangle ABC meet at the point H. The points $Y_{a}, Y_{b}$ and $Y_{c}$ are the Why-points of triangle ABC corresponding to the vertices A, B and C. Prove that the circles $(_{a}^{HDY} ), ( HEY_{b} ), ( HFY_{c} )$ have a common radical axis, the Euler line of the triangle.

References

⟦column⟧

1. A. Polyansky. Sparrows against cannons! – «Kvant», 2012, No. 2. 2. I. Sharygin. Geometry 9-11: From a Textbook Problem to a Creative One. – Moscow: Drofa, 1997. 3. V. Protasov. On Two Cyclists and a Cherry Stone. – «Kvant», 2008, No. 3. 4. E.Chen. Euclidean Geometry in Mathema- tical Olympiads. – The Mathematical Associa- tion of America Press, Problem books, 2016, vol. 27. 5. E.Chen. Lemmas in AoPS Geometry. 2023. 6. AoPS-user i3435. «Muricaaaaaaa «American» Olympiad Triangle Geometry Configurations», 2021. 7. D. Efremov. The New Geometry of the Triangle. – Odessa: Printing house of the blank-publishing firm of M. Shpentser, 1902. 8. T.A.Moon. The Apollonian circles and isody- namic points. – Mathematical Reflections, 2010, vol. 6. 9. A. Ruinsky. Notes on the Apollonian circle. – Matematicheskoe obrazovanie, 1999, No. 2. 10. V. Tadeev. Simple, Double, Harmonic. – «Kvant», 1982, No. 7. 11. C.Kimberling. Triangle Centers and Central Triangles. – Congressus numerantium, 1998, vol. 129.

To our readers

You can subscribe to the journal «Kvant» starting from any issue at any post office. Our subscription index in the catalogue «Press of $Russia»^{–} 90964.$ The journal «Kvant» can be bought in the shop «Mathematical Book» of the MCCME publishing house (address of the online shop: biblio.mccme.ru), and also in the Moscow bookshops «Biblio-Globus», «Molodaya Gvardiya», «Moscow House of Books» and at the editorial office of the journal. The archive of past issues of the journal «Kvant» is available at http://kvant.ras.ru
