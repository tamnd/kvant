---
id: 2025-7-kozhevnikov-vokrug-polyaryi-15c123db
issue: kvant_2025_7
year: 2025
number: "7"
title: Around the Polar
authors:
  - Кожевников П. А.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 43
page_last: 48
page_labels: 42-46
lang: en
source: kvant_digital
extraction: vision
content_sha256: 100b0a098da809c3bb14c94af973a893a3ba2f8ab6cc827cdf52fa2862c4328e
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/07/articles/09_kozhevnikov-vokrug-polyaryi-15c123db.md
source_content_sha256: 9d08ce3e10ad003a69574d0785af8d88b9d7ef2aa8d7c82da636f39d94a8411d
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Around the Polar
P. KOZHEVNIKOV

LET US RECALL THE FOLLOWING WELL-KNOWN and beautiful geometric fact.
Main fact. Let A, B, C, D be points on a circle Ω; the tangents to Ω drawn at the points A and C meet at a point P, and the tangents to Ω drawn at the points B and D meet at Q (fig. 1).

Fig. 1

Then the point E of intersection of the lines AB and CD lies on the line PQ.

Other mutual positions of the points are also possible, for example as in figure 2.

Fig. 2

Below we give various proofs of the main fact and show how it is connected with other geometric topics. Almost all the topics discussed occur in one form or another in books or geometry materials. But the idea of collecting them together and linking them with our fact seemed interesting, and prompted the writing of this article.

We begin with sections 1–4 on elements of projective geometry, since the main fact is a projective theorem (in particular, it remains true when the circle is replaced by an arbitrary conic: an ellipse, hyperbola or parabola). Section 2 uses the polar correspondence, and section 4 is addressed to a reader at least slightly familiar with projective transformations (see [1]). Section 6 will require isogonal conjugation. Sections 5 and 7 are more elementary and do not rely on the preceding ones; if desired, the reader may go to them directly. Section 7 gives a short proof of the fact, devised by the author, which uses only homothety.

1. The circumscribed quadrilateral

The tangents drawn at the points A, B, C, D form a quadrilateral circumscribed about Ω. Then the main fact follows from the following property of a circumscribed quadrilateral: its diagonals and the diagonals of the quadrilateral whose vertices are the points of tangency of the sides with Ω meet at one point (fig. 3).

Fig. 3

In turn, this property of a circumscribed quadrilateral can be reduced to Brianchon's theorem, which states that in a circumscribed hexagon 123456 the diagonals 14, 25 and 36 meet at one point. Indeed, in figure 3 one can regard PARQBS as a degenerate hexagon circumscribed about Ω; then its "diagonals" PQ, AB and RS meet at one point. Similarly, the lines PQ, CD and RS meet at one point, so all four lines AB, PQ, CD and RS pass through one point.

Exercise 1. Points B' and C' move on the sides AB and AC of triangle ABC respectively so that the segment B'C' touches the incircle. Prove that the point of intersection of BB' and CC' moves along a line.

Remark. The "quadrilateral" PRQS in our argument may be not only a convex quadrilateral but also

⟦folio 42⟧

---
running_head:
folio:
---

non-convex (fig. 4), or even a self-intersecting closed broken line for which the lines containing its links touch Ω (fig. 5).
Parallelism of "adjacent sides" is also allowed (say, if the tangents drawn at A and D are parallel, the point R can be regarded as infinitely distant).

2. The polar
Now we want to discuss the main fact from the point of view of the polar correspondence with respect to the circle Ω.
Recall that under the polar correspondence each point A other than the centre O of the circle Ω is assigned, by definition, a line (not passing through O), called the polar of the point A. The rule can be described thus: on the ray OA a point A' is chosen such that OA · OA' = R², where R is the radius of Ω; then the polar of the point A is the line a perpendicular to OA and passing through A'. If the line a is the polar of the point A, the point A is called the pole of the line a. For a point A lying on the circle Ω, its polar is the tangent to Ω drawn through A. The polar of a point B lying outside Ω is the line passing through the points of tangency of the tangents drawn to Ω from B.
One of the most important theorems here is the duality of the polar correspondence: a point X lies on the polar y of a point Y if and only if Y lies on the polar x of the point X.
Let us make additional constructions in figure 1 (fig. 6). Let Z = AC ∩ BD (in the case AC || BD our fact is almost obvious from mirror symmetry, so from now on we assume that the point Z exists). Let also F = AD ∩ BC, if AD and BC are not parallel. Then the polar p of the point P is the line AC, and the polar q of the point Q is the line BD. The point Z lies on p and q, so by duality P and Q lie on the polar of the point Z. Thus the line PQ is the polar of the point Z.
It remains to understand that the points E and F, like the points P and Q, lie on the polar of the point Z. But this follows from the following well-known lemma.
Polar lemma. Let arbitrary secants through a point Z intersect Ω: one at the points A and C, the other at the points B and D. Then the point of intersection of AB and CD and the point of intersection of AD and BC lie on the polar of the point Z (fig. 7).
Remark. I do not know a more recognisable generally accepted name, but I recently heard from colleagues, and in my view a very successful one, the name "lemma on constructing the polar with a ruler". We suggest that the reader also appreciate this name by solving the following construction problems.

⟦folio 43⟧

---
running_head:
folio:
---

Exercise 2. A circle Ω is drawn in the plane and a point Z outside it is marked.
a) Construct the polar of the point Z with a ruler alone.
b) Construct the tangents from Z to Ω.
c) Solve part a) drawing no more than 7 lines.
d) Solve part a) for a point Z lying inside Ω.

The fact that in figure 6 the point P lies on the polar of the point Z can also be regarded as a particular case of the statement of the lemma on constructing the polar with a ruler (the case where two secants ZAC coincide). Let us note also that this lemma is discussed and elegantly proved using radical axes in the article [2].

3. Pascal's theorem

Let us recall one more of the main theorems of projective geometry.

Pascal's theorem. If the points 1, 2, 3, 4, 5, 6 lie on one circle, then the points of intersection of the lines 12 and 45, 23 and 56, 34 and 61 lie on one line.

Let us apply the "limiting version" of Pascal's theorem to the six points ABBCDD (see fig. 6). In this case the "lines" BB and DD are the tangents to Ω, and we obtain that the points E, Q, F lie on one line. Similarly, the points E, P, F lie on one line.

Exercise 3. Let the sides AB, BC, CD, DE, EF, FA of a circumscribed hexagon touch the circle at the points 1, 2, 3, 4, 5, 6 respectively.

a) Which line is the polar of the point of intersection of the lines 12 and 45?
b) Using part a), derive Brianchon's theorem from Pascal's theorem, and conversely.

Remark. The condition of collinearity of the points in Pascal's theorem is necessary and sufficient for six given points to belong to one conic.

4. "Sending a line to infinity"

The technique of projective transformations makes it possible to reduce some statements to their simpler, and sometimes simply obvious, particular cases. For example, one can perform a projective transformation taking a given line to the line at infinity

(speaking in "mathematical jargon", "sending a line to infinity"). Projective transformations can be useful in constructions with a circle as well, although only very special projective transformations take a given circle to a circle (in general, a projective transformation can take a circle to any conic). The following statements turn out to be important and useful here.

Statement 1. Let a circle Ω and a point P lying inside Ω be given in the plane. Then there exists a projective transformation taking Ω to itself and the polar of P to the line at infinity.

Statement 2. Let a circle Ω and a line p not intersecting Ω be given in the plane. Then there exists a projective transformation taking Ω to itself and the line p to the line at infinity.

Remark. Statement 1 is easily reduced to statement 2 and conversely: it suffices to take P and p to be the pole and the polar of each other with respect to the circle Ω.

Let us demonstrate how our main fact can now be proved.

In the configuration of figure 1 we use statement 1 for the point E, i.e. by a (suitable) projective transformation taking Ω to itself we take the point E to the centre O of the circle Ω. We see that the question is reduced to the particular case E = O, which is clear by virtue of the symmetry of the picture about the point O.

Exercises

4. Devise a "simplifying" projective transformation for the configuration of figure 2.

Hint: one can reduce to a mirror-symmetric picture by "sending to infinity" any line through E.

5*. Think about how to prove the projective theorems (Pascal's, Brianchon's and others) with the help of statements 1 and 2.

Remark. The application of projective transformations can, as a rule, be replaced by central projection in space from one plane onto another (its "copy"). This approach gives a more visual picture of a geometric projective transformation.

⟦folio 44⟧

---
running_head:
folio:
---

5. Sines, Menelaus, Ceva

Let us return to more elementary methods, including computational ones. We prove the main fact using the law of sines.

Consider figure 1, denote by $X$ the point of intersection of $PQ$ and $AB$, and erase all the "extra" points. We get figure 8, in which almost no objects remain! The tangents $PA$ and $QB$ form equal angles with $AB$. Applying the law of sines to the triangles $XAP$ and $XBQ$, we obtain

$$AP/PX = \sin \angle AXP/\sin \angle PAX = \sin \angle BXQ/\sin \angle QBX = BQ/QX.$$

Hence $AP/PX = BQ/QX$, or $QX/PX = BQ/AP$, i.e. we have found the ratio in which the segment $AB$ divides $QP$. Repeating the same reasoning for the segment $CD$, we obtain that it divides $QP$ in the ratio $DQ/CP$. But $AP = CP$ and $BQ = DQ$ as segments of tangents, so the ratios are equal, and therefore $AB$ and $CD$ meet $PQ$ at the same point. The proof is complete.

 The use of the law of sines can be replaced by Menelaus's theorem. Let us show this for the configuration of points shown in figure 2. Of course, this works for any configuration, but figure 2 is perhaps more convenient for applying Menelaus's theorem. Extend $PA$ and $BQ$ to their point of intersection $T$, and erase the "unnecessary" (fig. 9). Again denote by $X$ the point of intersection of $PQ$ and $AB$. By Menelaus's theorem for the triangle $PQT$ and the transversal $AB$ we have

$$\frac{PA}{AT} \cdot \frac{TB}{BQ} \cdot \frac{QX}{PX} = 1,$$

Consider the configuration in figure 6. From the inscribedness of $ACBD$ it follows that the triangles $EAC$ and $EDB$ are similar (fig. 11). From tangency we get the equality $\angle QDB = \angle DAB = \angle DCB = \angle DBQ$. Let under the similarity transformation taking triangle $EDB$ to $EAC$ the point $Q$ go to a point $U$, so that the quadrilaterals $EAUC$ and $EBQB$ are similar. From the similarity follows the equality of angles $\angle AEU = \angle QED$, i.e. the lines $EU$ and $EQ$ are symmetric about the bisector

⟦folio 45⟧

---
running_head:
folio:
---

of the angle AEC (in other words, EU and EQ are isogonal with respect to the pair of lines AB and CD).
Next, from the equalities of angles $\angle UAC = \angle EAD$ and $\angle ACU = \angle BCE$ we see that the points U and F = AD ∩ CB are isogonally conjugate with respect to the triangle AEC. Then EU and EF are isogonal with respect to the pair of lines AB and CD.
Comparing the two conclusions obtained, we understand that the lines EQ and EF coincide.

7. The centre of homothety
We give a short proof of the main fact.
Draw a circle α with centre P passing through the points of tangency A and C (fig. 12).

Let α meet the lines AB and CD again at the points K and M respectively. The lines CP and DQ are tangents to Ω, so they form equal angles with CD. From the isosceles triangle CPM we have $\angle PMC = \angle MCP = \angle DCP$. Hence PM || QD. Similarly, PK || QB. Finally, KM || BD, since from the inscribedness of the angles $\angle MKA = \angle MCA = \angle DCA = \angle DBA$. We see that the triangles KPM and BQD have corresponding sides parallel. Then the point E = AB ∩ CD = KB ∩ MD is the centre of homothety of these triangles, and the line PQ (joining corresponding vertices of homothetic triangles) also passes through it.

Remark. Instead of proving the parallelism of KM and BD one could notice that the triangles KPM and BQD are isosceles with parallel lateral sides,

and the vectors $\overrightarrow{PK}$ and $\overrightarrow{QB}$, as well as $\overrightarrow{PM}$ and $\overrightarrow{QD}$, are either both codirected or both oppositely directed.

The device used here, reduction to homothetic triangles by replacing AC with the antiparallel KM, turns out to be useful in solving other problems (see, for example, problem M2571 from the "Kvant Problem Book").

8. And more on the homothety of circles
As in the previous section, in figure 1 draw the circle α with centre P and radius PA. Draw also the circle β (analogous to α) with centre Q, passing through the points of tangency B and D. The homothety of triangles from the proof in section 7 carries the circles α and β onto each other. We obtain the following description of the points of intersection E = AB ∩ CD and F = AD ∩ BC:

E and F are the centres of the homotheties taking α to β.

In figure 13 the point E is the centre of a homothety with negative ratio, and F with positive ratio.

Exercise 7. Devise other proofs of the fact that E = AB ∩ CD is the centre of homothety of these triangles, and that the line PQ (joining corresponding vertices of homothetic triangles) also passes through it.

Remark. Note that the circle α can be defined without using the centre, as the circle passing through the points A and B of the circle Ω and orthogonal to the circle Ω. The circle β is defined similarly. From this, geometers can deduce that there exists an inversion with centre F which takes the circle Ω to itself and swaps the circles α and β. This fact agrees with the fact that the centre of an inversion swapping two given circles

⟦folio 46⟧

---
running_head:
folio:
---

is at the same time their centre of homothety. Similarly, one can make an "inversion with negative radius" with centre $E$, which takes the circle $\Omega$ to itself and swaps the circles $\alpha$ and $\beta$.

Exercise 8*. Let the circle $\Omega$ meet the circle $\alpha$ at the points $A$ and $C$, and the circle $\beta$ at the points $B$ and $D$. It is known that the directed angle between $\Omega$ and $\alpha$ at the point $A$ is equal to the directed angle between $\Omega$ and $\beta$ at the point $D$. Prove that $AB$ and $CD$ meet at one of the centres of homothety of the circles $\alpha$ and $\beta$.

***

In conclusion, using the description of the point $E$ as the centre of homothety of circles orthogonal to $\Omega$, let us "juggle" two classical theorems. We show how Pascal's theorem is related to Monge's theorem on three centres of homothety.

So let $ABCDEF$ be a hexagon inscribed in a circle $\Omega$ (fig. 14). Let us prove, for example, Pascal's theorem for $ACEBDF$, i.e. that the points of intersection of the lines $AC$ and $BD$, $CE$ and $DF$, $FA$ and $EB$ lie on one line.

Consider three circles orthogonal to the circle $\Omega$: the circle $\alpha$ passing through $A$ and $B$, the circle $\beta$ passing through $C$ and $D$, the circle $\gamma$ passing through $E$ and $F$. As we now know, the point of intersection of the lines $AC$ and $BD$ is the centre of homothety of $\alpha$ and $\beta$ with negative ratio, the point of intersection of the lines $CE$ and $DF$ is the centre of homothety of $\beta$ and $\gamma$ with negative ratio, and the point of intersection of the lines $FA$ and $EB$ is the centre of homothety of $\gamma$ and $\alpha$ with positive ratio. Then the points of intersection of the lines $AC$ and $BD$, $CE$ and $DF$, $FA$ and $EB$ lie on one line, by Monge's theorem.

Fig. 14

Exercises

9. Derive Monge's theorem from Pascal's theorem.
Hint. For three given circles (whose centres do not lie on one line) consider the circle orthogonal to each of them.

10*. Prove in yet another way that in figure 13 the point $E = AB \cap CD$ is the centre of homothety of the circles $\alpha$ and $\beta$, by applying Monge's theorem to the circles $\alpha$, $\beta$ and the circle passing through $A$ and $B$ and orthogonal to the circle ($ABCD$).

11 (P. Kozhevnikov, A. Zauytkhan, problem 5 of the International Zhautykov Olympiad 2025). In a circle $\Omega$ with centre $O$ is inscribed a convex hexagon $A_1C_2B_1B_2C_1A_2$. The rays $A_1B_1$ and $A_2B_2$ meet at the point $P$, and the segments $A_1C_1$ and $A_2C_2$ at the point $Q$. The circle $\Gamma_1$ touches the lines $OB_1$ and $OC_1$ at the points $B_1$ and $C_1$ respectively, and the circle $\Gamma_2$ touches the lines $OB_2$ and $OC_2$ at the points $B_2$ and $C_2$ respectively. Prove that there exists a homothety with centre on the line $PQ$ taking $\Gamma_1$ to $\Gamma_2$.

References

1. A. Zaslavsky. Some facts of projective geometry. – "Kvant", 1996, no. 1.
2. D. Shvetsov. The polar. – "Kvant", 2017, no. 5.
3. A. V. Akopyan, A. A. Zaslavsky. Geometry of conics. – Moscow: MCCME, 2011.
4. P. Kozhevnikov. Isogonal conjugation of a point. – "Kvant", 2016, no. 1.
