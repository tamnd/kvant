---
id: 2025-2-kirichenko-timorin-samopodobie-b501b8f2
issue: kvant_2025_2
year: 2025
number: "2"
title: Self-Similarity
authors:
  - Кириченко В. А.
  - Тиморин В. А.
rubric: osnovnye-stati
page_first: 22
page_last: 29
page_labels: 21, 24, 25, 26, 27
lang: en
source: kvant_digital
extraction: vision
content_sha256: f3d0f0f53fc6c1fb4c31091e56f6c2ab661aaf90cc717dacd80565e604caa4c0
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/02/articles/04_kirichenko-timorin-samopodobie-b501b8f2.md
source_content_sha256: 655297c052bd25487db3468f947687d1e881184b434b90865bceb5f594fd66a1
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

V. KIRICHENKO, V. TIMORIN

A SELF-SIMILAR SYSTEM IS ONE THAT IS
similar to a part of itself. In this description the word “similarity” must be understood in a generalised sense; more precisely, one must allow different interpretations of the notion. For example, similarity in music is expressed by the repetition of one and the same theme in different keys, as in the fugues of Bach.1 Self-similarity in the visual arts arises when a reduced copy of the picture itself is placed within a picture. This device is called the Droste effect and is often used on advertising posters (Fig. 1). Escher's lithograph “Print Gallery” is, from a mathematical point of view, an interesting example of self-similarity in art.2 As soon as a new formalisation of similarity appears, the concept of self-similarity acquires meaning along with it.

We shall briefly survey the whole variety of mathematical notions and phenomena connected with self-similarity (see also the articles [3]–[7]), and then dwell in sufficient detail on one concrete example.

Logic

Linguistic self-similarity is known in logic and linguistics as self-reference: a statement is self-referential if it refers, explicitly

1 See the remarkable book [1], which discusses self-similar phenomena in music, art and mathematical logic in more detail.
2 The mathematical meaning of “Print Gallery” is the subject of the article [2]. On the authors' site https://www.math.leidenuniv.nl/smitbde/escherdroste/ there are animations that reveal the self-similarity of the lithograph.

DOI: https://doi.org/10.4213/kvant20250202

Fig. 1. Advertisement for Droste cocoa, artist Jan Misset, 1904

or implicitly, to itself. Take, say, the truth of this statement3:

This sentence has twenty-eight letters. It is easy to check by counting the letters in it.

A classic example is the liar paradox. A person asserts the following: the phrase he is uttering at this moment is false (in short: “I am lying”). Here the self-reference lies on the surface. This example contains a contradiction: assuming in turn that the statement in question

3 We took this example from the article [8], where many other linguistic examples of self-similarity can be found.

⟦folio 21⟧

---
running_head:
folio:
---

is true or false, each time we derive from our assumption its opposite. A variation of the liar paradox is the story of the barber (that is, a hairdresser), who shaves all those and only those inhabitants of his village who do not shave themselves.

It is impossible to understand whether he should shave himself under this arrangement. The self-reference consists in the fact that the barber's job description relies on the notion of a group of people (all those inhabitants of the village who do not shave themselves) which may contain the barber himself, and the description of this group is correlated with the job description.

We see from this example that self-reference can lead to paradoxes. But this is not always so. If Vasya says “I never tell the truth”, then there is self-reference in this statement but no contradiction. You can easily understand whether this particular statement is true or false. Suppose that Vasya is telling the truth now; we obtain a contradiction. In the claim that Vasya is lying now there is no contradiction whatever, so we ought to take it that way: Vasya is lying. True, it follows from this assumption that Vasya has told or will tell the truth at least once in his life. But we have no data to tell which of Vasya's statements is the true one. It may even be that Vasya has never yet told the truth but, so that the world and logic may survive, must perform this deed in the future... It sounds suspicious (does it not?) when the correctness of a logical system depends on the honesty of Vasya.

In mathematics, however, self-reference is actively used in a positive way and does not lead to paradoxes. Moreover, self-reference free of paradoxes is very often applied to prove theorems and to define concepts. The most important example is proof by induction. This is a method of proof in which we assume some statement $P(n)$, depending on a natural parameter $n$, to hold for a given $n_0$, and derive the same statement for $n = n_0 + 1$. One may consider that there is no self-reference here: we derive $P(n_0 + 1)$ from $P(n_0)$, for example $P(2)$ from $P(1)$, and these are different statements. Nevertheless, the point of proof by induction is not to derive $P(2)$ from $P(1)$, then $P(3)$ from $P(2)$, and so on, but to derive $P(n + 1)$ from $P(n)$ for all $n$ at once.

And this is already self-reference, because as soon as $n$ becomes a variable, the difference between $P(n + 1)$ and $P(n)$ becomes very subtle. The difference, of course, exists: the statements $P(n + 1)$ and $P(n)$ do not coincide; they are merely similar. But if you try to explain the point of proof by induction to your younger brother or sister, you may well meet this question. Why can we not derive the statement $P(n + 1)$ from $P(n)$ purely logically, simply by replacing $n$ with $n + 1$ in the induction hypothesis? After all, $n$ is any number! The first author remembers well how in childhood she tormented her mother with this question, when her mother was telling her daughter about the method of mathematical induction.

Self-reference free of paradoxes is also often used in algorithms and computer programs under the name of recursion. For example, one of the algorithms for the well-known game “Tower of Hanoi” consists in repeating procedures similar to one another ([9]). The procedures at different steps do not coincide literally: a different number of discs is involved in each. With each step the number of discs involved in the procedure decreases by one, so the whole process sooner or later ends. A purely mathematical example of recursion is the classical definition of the Fibonacci sequence $f_n$ by means of the recurrence relation $f_n = f_{n-1} + f_{n-2}$ and the initial conditions $f_0 = f_1 = 1$.

Algebra and number theory

An equation in an unknown quantity $x$ is in essence a description of that quantity. As a rule, $x$ occurs in the equation more

⟦folio 24⟧

---
running_head:
folio:
---

for each of the three remaining closed triangles: nine closed triangles will remain. And so on. We now have a description of an infinite process, and in particular of an infinite set of triangle interiors that must be thrown out. Throwing out all these interiors at once, we obtain a very large set of points of the plane, which is called the Sierpinski triangle.

The Sierpinski triangle possesses self-similarity. Namely, it contains three reduced copies of this very triangle, each of the copies being half the size of the original figure. If we suppose that the Sierpinski triangle has area $S$, then the area of each of the three reduced copies should be $\frac{1}{4} S$ (when the scale is reduced by a factor of two, areas decrease fourfold), and we obtain the equation $S = \frac{3}{4} S$, from which it follows that $S = 0$. Thus the area must be zero simply because it scales incorrectly. In other words, area is not a suitable measure for the Sierpinski triangle. One can, however, imagine a suitable measure which, when the figure is reduced by a factor of two (that is, under a contraction in which all distances are divided by two), is multiplied not by $\left(\frac{1}{2}\right)^2$ but by $\left(\frac{1}{2}\right)^d$ for some positive $d > 0$, which has yet to be found. Since the Sierpinski triangle is composed of three copies, each half the size of the original, a suitable measure $S$ of the Sierpinski triangle

is equal to $3\left(\frac{1}{2}\right)^d S$. In this case the equality $S = 3\left(\frac{1}{2}\right)^d S$ becomes possible for a finite positive value of $S$. This means that $d = \log_2 3$. The number $d$, which is responsible for the scaling of a suitable measure, is called the dimension of the figure. The dimension of the Sierpinski triangle is thus an irrational number between 1 and 2.

Dynamical systems

So far we have discussed very general things using well-known examples. The example in this section is of a more specialised character, but for that reason the probability that you have already seen it somewhere is lower. Many classical puzzles, such as the tangram, the stomachion or the pentomino, are based on the following principle. There is a shape in the form of a polygon and a tiling of it by several polygonal pieces. To begin with, the pieces must be taken out and shuffled, and then one tries to assemble the original shape from them. Sometimes this can be done in several ways.

If there are two different ways to assemble one and the same figure $\Delta$ from the same pieces, then we can define a map $f$ of the figure into itself. Take a point $p$ of $\Delta$ and note which point of which piece of the first tiling coincided with $p$. Then this piece of the first tiling must be moved to the position it occupies in the second tiling; the point moves together with the piece. Denote the final position of the point by $f(p)$.

Figure 3 shows an example of such a map. Let $\Delta$ be the right isosceles triangle $ABC$;

Fig. 3. The parts $\Delta_0, \Delta_1$ of the triangle $\Delta$ on which the map $f$ acts as motions of the plane

it is symmetric with respect to the altitude dropped to the hypotenuse from the vertex $C$. The segment $DE$, which divides the triangle into two parts and is perpendicular (at the point $E$) to the hypotenuse $AB$, is chosen so that both parts have an axis of symmetry. Note that the triangle $\Delta_1 = DEB$ is in any case similar to the whole triangle $\Delta$ and for this

⟦folio 25⟧

---
running_head:
folio:
---

reason has an axis of symmetry automatically. But the quadrilateral $\Delta_0 = ACDE$ will be symmetric with respect to the diagonal $AD$ only for a special choice of the point $D$ – how exactly it must be chosen you will easily work out.

Remark. The division of the triangle $\Delta$ into a symmetric quadrilateral $\Delta_0$ and a triangle $\Delta_1$ similar to the triangle $\Delta$ gives a particularly simple proof, by way of self-similarity, of the irrationality of the number $\sqrt{2}$. Denote by $a$ and $b$, respectively, the hypotenuse and a leg of the triangle $\Delta$. Then it is not hard to check that the hypotenuse and the leg of the triangle $\Delta_1$ are equal to $2b - a$ and $a - b$ respectively. Therefore, if the sides of the triangle $\Delta$ have a common measure, or common unit of measurement $c > 0$, that is, $c$ fits a whole number of times both into $a$ and into $b$, then the sides of the smaller triangle $\Delta_1$ have the same common measure as well. Now we continue with the same constructions and arguments for the triangle $\Delta_1$ in place of $\Delta$. Continuing the process, we obtain an infinite sequence of similar triangles whose side lengths tend to zero, and therefore cannot have any common measure.$^4$

Let us return to dynamics. Denote by $v_0, v_1$, respectively, the transformations of the pieces $\Delta_0, \Delta_1$ that carry out their axial symmetry. By $u$ we denote the transformation of axial symmetry of the whole triangle $\Delta$. Now note that the transformation $u \circ v_1$ (consisting in applying first $v_1$ and then $u$) is a rotation of the triangle $\Delta_1$ about some point (find this point!). In the same way $u \circ v_0$ coincides with some rotation of the quadrilateral $\Delta_0$.

Consider the transformation $f$ which acts on $\Delta_0$ as $u \circ v_0$ and on $\Delta_1$ as $u \circ v_1$. This transformation rearranges the two pieces $\Delta_0, \Delta_1$ of the triangle $\Delta$, as in the figure. Note that $f$ is defined everywhere on $\Delta$ except the segment $DE$, which is the common side of $\Delta_0$ and $\Delta_1$. Now – and this is a conceptually important step – we shall regard $f$ as a dynamical system, that is, we shall apply this map many times. Begin with some point $p$ lying in $\Delta$ but not on the segment $DE$. Apply the map $f$ to this point to get the point $f(p)$. If $f(p)$ again does not fall on the segment $DE$, then we can apply our map once more and obtain the point $f^2(p) = f(f(p))$ and so on – the process can be continued until the next point turns out to lie on the segment $DE$, and if this never happens, it can be continued indefinitely. In particular, $f^m(p)$ denotes the result of $m$-fold application of the map $f$ to the point $p$. The sequence $p, f(p), f^2(p), \dots, f^m(p), \dots$ is called the orbit of the point $p$. Orbits may be finite or infinite, depending on whether all the iterations are defined. In addition, one often continues this sequence to the left, adding the points ..., $f^{-2}(p), f^{-1}(p)$, obtained as iterations of the inverse map $f^{-1}$ applied to $p$, and regards the extended sequence – possibly infinite in both directions – as the orbit.

A point $p$ is called periodic of period $m$ if all the iterations $p, f(p), f^2(p), \dots, f^m(p)$ are defined and $f^m(p) = p$. The interesting property is examined step by step with the help of a set consisting of octagons (Fig. 4). All these octagons are similar to one another (in the usual geometric sense) but can be arbitrarily small. Points for which all iterations of the map $f$ are defined, but which at the same time are not

$^4$ We borrowed this proof from the article [11].

Fig. 4. Periodic regions of the map $f$, but which at the same time are not

⟦folio 26⟧

---
running_head:
folio:
---

periodic points are called *aperiodic*. Finally, those points for which not all iterations are defined, that is, which after several iterations land exactly on the boundary between the pieces $\Delta_0$ and $\Delta_1$, namely on the segment $DE$, are called *boundary* points. All points of the triangle $\Delta$ are thereby classified as periodic, aperiodic and boundary.

Let us indicate one periodic, and even fixed, point $p_0$. This is the point at which the axis of symmetry of the quadrilateral $\Delta_0$ meets the axis of symmetry of the triangle $\Delta$. By its definition, such a point must be fixed both under $v_0$ and under $u$, and consequently $f(p_0) = u(v_0(p_0)) = p_0$. Moreover, on all points close to $p_0$ the map $f$ acts as a rotation about $p_0$; the angle of rotation is equal to twice the angle between the axes of the reflections $v_0$ and $u$. So around the point $p_0$ there is a certain region $U_0$ which rotates about $p_0$ under $f$ and thus passes into itself. One can show that $U_0$ is an octagon inscribed in $\Delta$.

To describe precisely the self-similarity of the dynamics of the map $f$, we shall need the definition of the first return map. In general one can define the first return map into an arbitrary figure $Q$, but we confine ourselves to the case where $Q$ is a polygon that is a part of the triangle $\Delta$.

**Definition 1.** Let the orbit of a point $q$ of $Q$ return to $Q$ after time $t$, that is, let it turn out that the point $f^t(q)$ again lies in $Q$. Here the time $t$ is a positive integer. The minimal such $t$ is called the first return time of the point $q$ to the region $Q$; denote this time by $t_q$.

And if no $t$ with the given property exists, we put $t_q := \infty$.

**Definition 2.** The first return map into $Q$ is the map $R_Qf$ taking the point $q$ to the point $f^{t_q}(q)$.

In general, this map is defined not everywhere in $Q$ but only at those points $q$ for which $t_q < \infty$. It may happen that the orbit of the point $q$ drops out of the domain of definition of the map $f$, that is, lands on the segment $DE$ before returning to $Q$ – such points $q$ must be boundary points. Also, in theory, it may happen that the whole orbit of the point $q$ is defined but never returns to $Q$.

Try to find the first return map into $\Delta_1$. For this you need to take a sheet of paper and draw several pictures. No formulas need be written. Since $f$ acts as $u \circ v_1$ on the triangle $\Delta_1$, at the first application of the map $f$ it goes into the triangle $u(\Delta_1)$ symmetric to it. The second application acts in two steps, first sending $u(\Delta_1)$ to $v_0 \circ u(\Delta_1)$, and then to $u \circ v_0 \circ u(\Delta_1)$. And so at the second iteration a substantial piece of the triangle $\Delta_1$ returns to this triangle. This substantial piece is a quadrilateral similar to the piece $\Delta_0$. Of $\Delta_1$ there remains only a small triangle, which returns to $\Delta_1$ not at the second iteration but at the fifth (Fig. 5, but before looking at it the reader is advised to try to draw the pictures independently and to understand how the parts of the triangle $\Delta_1$ return to $\Delta_1$).

If you have already drawn the pictures and so have imagined what the first return map $f^* := R_{\Delta_1}f$ looks like, then the further description will tell you nothing new. Still, we give this description in order to fix the notation. The triangle $\Delta_1$ is divided into two parts, which we denote by $\Delta_0^*$ and $\Delta_1^*$. The piece $\Delta_0^*$ is a symmetric quadrilateral; it returns to $\Delta_1$ at the second iteration. And the piece $\Delta_1^*$ is a right

⟦folio 27⟧

---
running_head:
folio:
---

isosceles triangle,
and it returns at the fifth iteration.
Thus $f^*$ coincides with $f^2$ on $\Delta_0^*$ and with $f^5$ on $\Delta_1^*$. The segment separating $\Delta_0^*$ from $\Delta_1^*$ consists of boundary points, and on this segment $f^*$ is not defined. This is the complete description of the first return map.

Here is what is interesting: the division of the triangle $\Delta_1$ into the two pieces $\Delta_0^*$, $\Delta_1^*$ is similar (in the sense of ordinary plane geometry) to the division of the triangle $\Delta$ into $\Delta_0$, $\Delta_1$. Denote by $h$ the corresponding similarity transformation, that is, the transformation of the plane that reduces all distances by one and the same factor and that satisfies the equality

$$h(\Delta) = \Delta_1, h(\Delta_0) = \Delta_0^*, h(\Delta_1) = \Delta_1^*.$$

We have in effect already used this transformation above, when we proved the irrationality of $\sqrt{2}$ by means of the nested triangles $\Delta$, $h(\Delta)$, $h^2(\Delta)$, ... The similarity $h$ not only connects the geometry of the two divisions, it also connects the dynamics of the map $f$ with the dynamics of the map $f^*$. Namely, the formula

$$f^* = h \circ f \circ h^{-1},$$

holds, in which $h^{-1}$ denotes the inverse map of $h$. The formula should be read thus: to understand how the map $f^*$ acts on $\Delta_1$, we transfer $\Delta_1$ to $\Delta$ by the map $h^{-1}$ (thereby enlarging the scale), then apply $f$, then return to the scale of the triangle $\Delta_1$ by the map $h$. Everything that happens on the larger scale with the triangle $\Delta$ under the action of the map $f$ also happens on the smaller scale with $\Delta_1$ under the action of $f^*$.

Self-similarity helps to establish a connection between the dynamics of the map $f$ and substitutions. For this we shall need the definition of an itinerary.

**Definition 3.** Consider a point $p \in \Delta$. If the point $p$ lies in $\Delta_0$ (respectively, in $\Delta_1$), we call the symbol 0 (respectively, 1) the address of the point $p$. Points on the segment DE have no address.

**Definition 4.** If the points $p$, $f(p)$, $f^2(p)$, ... (this may be a finite or an infinite sequence) have addresses, then the sequence of these addresses is called the *itinerary of the point $x$*.

One may speak of finite or infinite itineraries. Infinite itineraries are possible only for non-boundary points.

The fixed point $p_0$ has the itinerary $0^\infty$ (an infinite sequence of zeros). It is easy to check that the point $h(p_0)$ has the itinerary $(10)^\infty$ (the sequence 10 repeated infinitely many times). Indeed, the itinerary 10 returns the quadrilateral $\Delta_0^*$ back into $\Delta_1$, and the point $h(p_0)$ at the same time returns to its place, since the map $h$ must in general send fixed points of the map $f$ to fixed points of the map $f^*$. Next, consider a point $p$ with an arbitrary itinerary $\alpha_0\alpha_1$...; here $\alpha_i$ is the symbol 0 or 1. What is the itinerary of the point $h(p)$? From self-similarity it follows that the itinerary of the point $h(p)$ with respect to $f^*$ coincides with $\alpha_0\alpha_1$..., that is, under iterations of the map $f^*$ the point $h(p)$ falls into $\Delta_0^*$ and $\Delta_1^*$ in the same sequence in which the point $p$ falls into $\Delta_0$ and, respectively, into $\Delta_1$ under iterations of the map $f$. However, to convert an itinerary with respect to $f^*$ into an itinerary with respect to $f$, one must substitute for each symbol of the $f^*$-itinerary the itinerary of the corresponding first return to $\Delta_1$. For example, the address 0 in an $f^*$-itinerary means that a point of the orbit falls into $\Delta_0^*$. The itinerary of its return to $\Delta_1$ is 10, so 10 must be substituted for 0. Next, for 1 one must substitute the itinerary of the return of a point from $\Delta_1^*$ to $\Delta_1$, that is, 10000. Thus the itinerary of the point $h(p)$ is obtained from the itinerary of the point $p$ by applying the substitution

$$s: 0 \mapsto 10, 1 \mapsto 10000.$$

In particular, the itinerary of the point $h^2(p_0)$ is equal to $s\left(s\left(0^\infty\right)\right) = (1000010)^\infty$, and hence this point has period 7 (the itinerary of the return of the point $h^2(p_0)$ to the triangle $\Delta^{**} := h^2(\Delta)$ obviously has period 7, and on the other hand, on returning to the triangle $\Delta^{**}$ the point immediately returns
