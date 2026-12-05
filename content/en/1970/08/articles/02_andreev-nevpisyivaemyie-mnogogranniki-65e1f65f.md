---
id: 1970-8-andreev-nevpisyivaemyie-mnogogranniki-65e1f65f
issue: kvant_1970_8
year: 1970
number: "8"
title: Non-Inscribable Polyhedra
authors:
  - Андреев Е. М.
rubric: osnovnye-stati
page_first: 4
page_last: 10
page_labels: 2-8
lang: en
source: kvant_digital
extraction: vision
content_sha256: ac4b73ee9d6ff3d35550f398169f1041c3520e7d9a43d42b8335e3c5e86ed4ed
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/08/articles/02_andreev-nevpisyivaemyie-mnogogranniki-65e1f65f.md
source_content_sha256: b969af60c151941c9701d282036f244f8bcfe4eb69d13995aae3a7c7bc961c92
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 2⟧

---
running_head:
folio:
---

NON-INSCRIBABLE
POLYHEDRA
E. M. Andreev
2

⟦folio 3⟧

Consider a cube one of whose vertices has been cut off by a plane (Fig. 1). Can the resulting polyhedron be inscribed in a sphere? Does the answer to this question depend on which plane cuts off the vertex? We want to acquaint the reader with the solution of this problem and of similar ones.

Suppose we are given a convex polyhedron, that is, a solid in space bounded on all sides by plane polygons, its faces, and lying on one side of the plane of each of its faces. We are required to find out whether the given polyhedron can be inscribed in a sphere.

Denote the whole polyhedron by the letter $M$, number its faces, edges and vertices separately, and denote the $i$-th face by $\Gamma_i$, the $i$-th edge by $P_i$ and the $i$-th vertex by $B_i$. Two faces are said to be adjacent if they have a common edge, and two vertices are neighbouring if they are the endpoints of one and the same edge.

To solve the problem posed, one must first check whether all the polygons $\Gamma_i$ are inscribed. Then, for each edge $P_k$, consider the pair of faces $\Gamma_i$ and $\Gamma_j$ bordering on this edge, and denote by $r_k$ the distance from the point of intersection of the perpendiculars

erected from the centres of the circles circumscribed about $\Gamma_i$ and $\Gamma_j$ to one of the vertices of the polygon $\Gamma_i$ or $\Gamma_j$; the quantity $r_k$ obviously does not depend on the choice of the vertex (Fig. 2).

Problem 1. Prove that a polyhedron $M$ is inscribed if and only if all the polygons $\Gamma_i$ are inscribed, $u r_1=r_2=\dots=r_m$, where m is the number of edges of the polyhedron.

This or a similar way of testing whether $M$ is inscribed had been known for a long time, but suddenly, at the beginning of the twentieth century, it was discovered that in a whole range of cases one can prove that $M$ is not inscribed without performing any computations at all.

The first to notice this was the German mathematician E. Steinitz. In 1927 his paper appeared in which the following theorem was proved.

Steinitz's theorem. Suppose that all the vertices of a polyhedron $M$ can be divided into black and white ones so that

1. No two black vertices are neighbouring.
2. The number of black vertices is greater than the number of white ones.
3. Then the polyhedron $M$ cannot be inscribed in a sphere.

Before passing to the proof of the theorem, let us make some remarks. Let a sphere be fixed

⟦folio 4⟧

Fig. 3.

and let there be a dihedral angle whose edge intersects this sphere. Take the point where the edge meets the sphere and draw the tangent plane through it (Fig. 3). The dihedral angle cuts out a plane angle in this plane. We shall call this angle the plane angle of the dihedral angle with respect to the given sphere, or simply the relative angle of the dihedral angle. Obviously the relative angle does not depend on the choice of one of the two points where the edge meets the sphere. If the edge is tangent to the sphere, it is convenient to take the relative angle to be zero.

Now consider a convex polyhedral angle all of whose edges intersect the given sphere. The relative angles of its dihedral angles we call the relative angles of the given polyhedral angle. Let the polyhedral angle have $n$ faces and let its vertex lie on the sphere. Then the sum of its relative angles is $\pi (n-2)$. Indeed, draw the tangent plane through the vertex of the polyhedral angle, and then draw a plane parallel to it that cuts the sphere and all the edges of the polyhedral angle (this is possible because all the edges intersect the sphere). The polyhedral angle cuts out in this plane a polygon whose angles are $\pi (n-2)$.

equal to the relative angles, which follows from the theorem on angles with pairwise parallel sides (Fig. 4). The analogous equality for the sum of the angles of a polygon is well known.

Let us proceed to the proof of the theorem itself. Suppose that the polyhedron $M$ is inscribed in a sphere. Denote the relative angle of the dihedral angle with edge $P_i$ by $\gamma_i$. Let $n_k$ be the number of edges meeting at the vertex $B_k$.

It follows from what has been proved that the sum of the relative angles at the vertex $B_k$ is $\pi (n_k-2)$. Put $\beta_i = \pi - \gamma_i$, the angle $\beta_i$ being the one in which no relative angle is involved, so $\gamma_i = \pi - \beta_i$. If the sum of the interior relative angles is $\pi (n_k-2)$, then the sum of the exterior relative angles is $2\pi$. So if at the vertex $B_k$ the edges $P_i, P_j, \dots, P_l$ meet, then

$$\beta_i + \beta_j + \dots + \beta_l = 2\pi.$$

Write out analogous equalities for each vertex of the polyhedron, then multiply the equalities corresponding to the black vertices by -1 and add them all up. There are more black vertices, so the right-hand side will be a negative number. Consider the sum on the left-hand side. If the $i$-th edge goes from a black vertex to a white one, then the number $\beta_i$ enters

⟦folio 5⟧

the left-hand side once with the sign "+" and once with the sign "-", which sums to 0; if it goes from a white vertex to a white one, then β₁ enters both times with "+". There are no edges with two black ends. So the sum of the numbers on the right-hand side is not less than zero, and we have arrived at a contradiction by supposing that M is inscribed.

Before going on to analyse the result obtained, that is, before finding out what the theorem of Steinitz replaces and what it means, we must show that the theorem has content, that is, that there exist polyhedra satisfying its conditions. Take an octahedron (Fig. 5, a) and on each of its faces, as base, construct a regular triangular pyramid, taking the height of the pyramid so small that the dihedral angles at the base are less than 25°. Consider the polyhedron M glued together from the original octahedron and the eight newly constructed pyramids (Fig. 5, b).

Problem 2. Prove that the polyhedron M is convex.

Declare white those of its vertices that were vertices of the original octahedron, and black all the others. Clearly the conditions of Steinitz's theorem are satisfied. So we have constructed an example of a polyhedron that cannot be inscribed in a sphere, which one can verify without knowing either the dimensions or the angles of the polyhedron, but knowing only its structure.

Let us make precise what "structure" means. Begin with the plane. To describe the structure of a convex polygon, one must say how many vertices it has; then it has just as many sides; each side is adjacent to two others, and at each vertex two sides meet.

In space it is otherwise: the dodecahedron (Fig. 6, a) and the decagonal prism (Fig. 6, b) have the same number of faces, 12, the same number of edges, 30, and the same number of vertices, 20, yet their structure is entirely different. In space, to describe the structure of a polyhedron one must say not only how many edges, faces and vertices it has, but also how the faces are glued together, that is, which faces are adjacent, which vertices are neighbouring, and which faces meet at each vertex. Two polyhedra have the same structure if they have the same number of vertices, edges and faces and these elements are put together in the same way.

Let us call a convex polyhedron M such that neither it nor any other polyhedron with the same structure is inscribed absolutely non-inscribable. From the theo-

⟦folio 6⟧

Fig. 6, a. Net of the dodecahedron.

rem of Steinitz it follows that any polyhedron satisfying its conditions I and II is not merely non-inscribed but absolutely non-inscribable. The polyhedron constructed above (Fig. 5, b) is an example of an absolutely non-inscribable polyhedron. Nothing of the kind existed in the plane: for every $n \geq 3$ one can find an inscribed $n$-gon. That is why, before Steinitz, everyone believed that absolutely non-inscribable polyhedra do not exist. There even existed very plausible proofs of this assertion, only slightly short of complete. Now a new problem arose: to find all absolutely non-inscribable polyhedra, or more exactly, to find necessary and sufficient conditions for a polyhedron to be absolutely non-inscribable.

We have the conditions of Steinitz, a sufficient condition for absolute non-inscribability. Can it be necessary? No. This follows from the following problems.

Problem 3. Suppose all the vertices of a polyhedron $M$ can be divided into black and white ones so that

I. The number of white ones is not greater than the number of black ones.

II. No two black vertices are neighbouring and, for example, there are two neighbouring white vertices.

Fig. 6, b. Net of the decagonal prism.

Prove that the polyhedron $M$ cannot be inscribed in a sphere.

Problem 4. Construct an example of a polyhedron satisfying the condition of Problem 3 and not satisfying the conditions of Steinitz's theorem.

It is important to note another thing: if the same number of faces meet at every vertex of a polyhedron $M$, say $k$ faces, then $M$ satisfies neither the condition of Steinitz's theorem nor the condition of Problem 3. Suppose the contrary, and let $m$ be the number of all edges of the polyhedron, $p$ the number of its black vertices and $q$ of its white ones, $p \geq q$, and in Steinitz's theorem this inequality is strict. Then $2m = k(p + q)$, since each edge has two ends and $k$ edges meet at each vertex. Moreover, on each edge there lies a white vertex, that is, $m \leq kq$, and in the case of Problem 3 this inequality is strict. On the other hand, $p + q \geq 2q$, and under the conditions of Steinitz's theorem this inequality is strict. So we obtain the inequalities

$$kq \leq m \leq kq.$$

If $M$ satisfies the condition of Steinitz's theorem or the condition of Problem 3, then one of these inequalities will be strict, which is impossible.

Let us now dwell on polyhedra at each vertex of which three faces meet: these polyhedra are in a certain sense the most

⟦folio 7⟧

typical, but we know nothing about them from the point of view of their inscribability.

Consider three pairwise intersecting planes; they either form a trihedral angle, or the lines of intersection are parallel; in this case we say that they form an infinite trihedral angle. Fix some sphere. Let all the edges of the trihedral angle intersect it, while the vertex does not belong to this sphere, or perhaps there is no vertex at all. It turns out that if the vertex of the angle lies inside the ball but not on the sphere, then the sum of the relative angles is greater than π, and if it lies outside the ball or the angle is infinite, then it is less than π. Indeed, consider the circles cut out on the sphere by the faces of the trihedral angle; the angles between these circles are the relative angles of the trihedral angle.

Take a point on the sphere that belongs to none of these circles, and project the circles stereographically from this point onto a plane. Three cases are possible (Fig. 7, a, b, c): in the first the vertex lies outside the sphere, in the second on the sphere, in the third inside the sphere. Angles are preserved under stereographic projection, so the angles α, β, γ are equal to the original relative angles. In the first case α + β + γ is less than the sum of the angles of ΔABC, and in the third it is greater. The assertion is proved.

Suppose all the vertices of a polyhedron M can be divided into black and white ones so that two vertices of the same colour are not neighbouring.

Problem 5. Suppose that the same number of faces meet at all the vertices of a polyhedron M and that all the vertices are divided into black and white ones so that no two vertices of the same colour are neighbouring. Prove that the number of black vertices equals the number of white ones.

Fig. 7, c. The vertex of the angle lies inside the sphere, α + β + γ > π

⟦folio 8⟧

Problem 6. Prove that the vertices of a polyhedron can be divided into black and white ones so that no two vertices of the same colour are neighbouring if and only if every face of the polyhedron has an even number of sides.

Hint. For the proof it suffices to take any vertex and declare it white, the neighbouring ones black, and so on. One must prove that no contradictions arise in doing so, that is, that every closed broken line made up of edges of the polyhedron has an even number of links.

Let us return to the polyhedron $M$ with coloured vertices. Since three faces meet at each vertex of $M$, the number of white vertices equals the number of black ones. Select some of the black vertices (one, two or all) and cut them off by planes. Cut off each vertex by one plane that intersects only the edges issuing from this vertex and contains no vertices of $M$. Denote the resulting polyhedron by $M'$. It differs from $M$ in having triangular faces in place of some of the black vertices. We shall prove that the polyhedron $M'$ is absolutely non-inscribable.

Suppose that the polyhedron $M'$ or another polyhedron with the same structure is inscribed in a sphere. Single out the three faces that correspond to those faces of the polyhedron $M$ that meet at one cut-off vertex. These three faces are pairwise adjacent, the vertex of the cut-off trihedral angle certainly lies outside the sphere, since the polyhedron is inscribed, and therefore the sum of the relative angles at them is less than π. Assign to each edge of the polyhedron $M$ the relative angle at the corresponding edge of the polyhedron $M'$. Then the sum of these assigned angles at all the white vertices and at all the unselected black vertices equals π, and at the selected black vertices it is strictly less than π. As in the proof of Steinitz's theorem, write out these equalities and inequalities, multiply the sums corresponding to the white vertices by -1 and add them. The result must be a strict inequality. However, on the left-hand side we obtain zero, since each of the assigned angles enters the sum once at a white vertex and once at a black one. On the right-hand side we also obtain zero, since the number of white vertices equals the number of black ones. The contradiction obtained ($0<0$) proves our assertion.

Exactly the same argument can be carried out if the marked vertices are cut off not by one plane but by several, provided only that the faces meeting at them remain pairwise adjacent and do not meet at one vertex.

In this way one can obtain other sufficient conditions as well. Some necessary conditions for a polyhedron to be absolutely non-inscribable are now also known, but the problem as a whole remains unsolved to this day.

The method of relative angles makes it possible to solve other interesting problems.

Problem 7. Suppose that three faces meet at each vertex of a polyhedron $M$, and that each of its faces has an even number of sides. Prove that if all the vertices of the polyhedron $M$ but one lie on a sphere, then the polyhedron $M$ is inscribed.

Hint. Use Problem 6. Do not overlook the following unpleasant possibility: the edges issuing from the vertex that does not lie on the sphere are tangent to the sphere.

An analogous, but more difficult, problem.

Problem 8. Suppose all the vertices of a polyhedron $M$ are divided into black and white ones as described in Problem 5, and the number of black vertices equals the number of white ones. Prove that if all the vertices of the polyhedron $M$ but one lie on a sphere, then the polyhedron $M$ is inscribed.

Thus, if the vertices can be divided into black and white ones as described in Problem 5, then either the polyhedron is absolutely non-inscribable, or it satisfies Problem 8, that is,
