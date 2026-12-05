---
id: 2025-9-panyunin-basseynyi-nyutona-2621b4dc
issue: kvant_2025_9
year: 2025
number: "9"
title: Newton Basins
authors:
  - Панюнин Н. М.
rubric: kaleydoskop-kvanta
rubric_sub: Калейдоскоп
page_first: 34
page_last: 35
lang: en
source: kvant_digital
extraction: vision
content_sha256: bff0a66268561d51dedb9c19ff1630181f629ecb2e9a1aee1f7775b23d7d072a
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/09/articles/08_panyunin-basseynyi-nyutona-2621b4dc.md
source_content_sha256: b07551880ab4d42d82d853038da6bbbbffa0a105fa583c14547c8e8179dc6543
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

$z - \{n + 1\} = Z$
$f(z) = Z^5 - Z^4 - Z - 1$
KALEIDOSCOPE OF KVANT

Newton Basins

Let us consider how Newton's method "works" on the complex plane and how the Newton fractal arises. We shall rely on the terminology set out in the article "Newton's Method" in this issue of the magazine, so we advise you to become familiar with it first.

For an example, take the equation
$z^5 - \frac{3}{4} z^4 - \left(\frac{1}{2} - \frac{3}{4} i\right) z^3$
$- (1 + i) z - 1 - i = 0$.

This equation was chosen for the sake of clarity. It has 5 distinct roots:
$w_1 \approx -0,8 + 0,3 i,$
$w_2 \approx -0,7 - 0,4 i,$
$w_3 \approx i,$
$w_4 \approx 0,7 - i,$
$w_5 \approx 1,5$.

Fig. 2

Let us assign each root its own colour and mark the roots on the complex plane (Fig. 1).

Consider the iterative process of Newton's method: $z_{n+1} = N(z_n)$, where $N(z)$ is the Newton map. Let us choose several starting points on the complex plane, marking them with triangles, and follow the trajectories of these points over 19 iterations (see Fig. 1). As we see, starting from points lying close to each other, one can arrive at different roots. The trajectories of the points can also be quite intricate.

Take on the complex plane the region $\{z : |Rez| \leq 2,5, |Imz| \leq 2,5\}$ and for each point $z_0$ of this region make 19 steps of Newton's method. We obtain some

⟦folio none⟧

---
running_head:
folio:
---

point $z_{19}$. Let us colour the initial point $z_0$ in the colour corresponding to the root to which $z_{19}$ turned out to be closest. As a result we arrive at the following fractal picture (Fig. 2).

Once again we are convinced that, contrary to the natural assumption that Newton basins are regions consisting of points closest to one root or another, in reality this is not so. Note that the partition of the plane into regions whose points are the closest to given ones is called a Voronoi diagram (see, for example, N. Dolbilin's article "Delaunay Polyhedra" in Kvant No. 1 and 2 for 2010). Note that if we make not 19 iterations of Newton's method but zero, and colour the plane by the analogous rules, we get precisely the Voronoi diagram, the zeroth step in the approach to the fractal structure.

Figure 3 shows the structures obtained after 0, 1, 2, 5

iterations respectively. One can see that the picture stabilizes quite quickly and the fractal structure can already be guessed after five iterations. It is fractal only in the case of an "infinite" number of steps, that is, in the limit, but the pictures obtained after 19 steps and after 100 steps are indistinguishable to the eye at the sizes of the figures considered.

Carry out these not very complicated experiments on a computer. Follow how the structure of the basins of attraction changes as the roots of the polynomial change. It is determined by the critical points of the Newton map, that is, the points where the derivative of the Newton map is zero: $N'(z) = 0$. Mark the critical points and trace the connection between their number in a given region and the shape of that region. Think of how to determine the points starting from which Newton's method goes into a cycle.

Material prepared by N. Paponin
