---
id: 2009-2-koshelev-raygorodskiy-zadacha-erdyosha-sekeresha-o-vyipuklyih-mnogougolnikah-f6ec1d5c
issue: kvant_2009_2
year: 2009
number: "2"
title: The Erdős–Szekeres Problem on Convex Polygons
authors:
  - Кошелев В. А.
  - Райгородский А. М.
rubric: osnovnye-stati
page_first: 8
page_last: 11
page_labels: 6, 9
tag: CWGR
lang: en
source: kvant_digital
extraction: native
content_sha256: fa6252b4b7b0df2a2053046eec44a615e55c10d631a2fcf598f5239ad5eedef5
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2009/02/articles/01_koshelev-raygorodskiy-zadacha-erdyosha-sekeresha-o-vyipuklyih-mnogougolnikah-f6ec1d5c.md
source_content_sha256: 0e8a8593eef64d983bf12a5f205f1266802a636fe7ce50111f621b6e17559c5f
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 6⟧

KVANT 2009/No. 2

The Erdős–Szekeres Problem on Convex Polygons

V. KOSHELEV, A. RAIGORODSKII

A Word of Advice

The problem we want to talk about in this article is rightly considered one of the pearls of combinatorial geometry. The exceptional simplicity of its statement makes an account of it accessible to a schoolchild, while the non-triviality of its solution and its numerous connections with other areas of mathematics at once bring an interested listener to the forefront of modern combinatorics. The problem arose in 1934, and although the ability to count quickly is not, contrary to popular opinion, a distinguishing feature of a mathematician, each of us will instantly work out that this year marks exactly 75 years since its birth. Is that not a round date? Well, let us celebrate it.

First Steps

Statement of the problem

Consider some finite set of points X in the plane and ask, for example, the following question: is it true that the set X always contains three points that are the vertices of a triangle? At first glance the question seems simply absurd. It is clear that if X has one or two points, there is nothing to discuss; and if X ³ 3 (the cardinality of X is at least three), then it seems that any three elements of the set serve as vertices of a triangle. So it is, but not quite: what if some three points of the set X lie on one line? Then it is hardly appropriate to speak of a triangle with vertices at them. And a situation in which all the points of our set turn out to be «strung» on one line is quite unacceptable. In short, the answer to the question is unexpectedly negative. However, if we assume from the very beginning that in the set X no three points lie on one line, then natural logic works, and under the condition X ³ 3 we can guarantee the presence of triangles in X. Good, we have dealt with triangles. And how do matters stand with $выпуклыми^{1}$ quadrilaterals, con-

1 A set is called convex if together with any two of its points it contains the whole segment joining them.

⟦column⟧

vex pentagons and so on? One would like, in principle, to get an answer in the same form as in the case of triangles, namely: for each n О ¥, n ³ 3, one would like to find a «boundary» value $g ( n ) О^{¥}$ such that every set X that contains no triples of points on one line and has at least g ( n ) elements contains n vertices of a convex n- gon, and such that for g ( n ) - 1 the described property does not hold. Here g ( 3 ) = 3, but what are g ( 4 ), g ( 5 ) and so on? In general, do these values exist (or rather, are they finite)? After all, it may well turn out that, say, for every m there is a set X of size m that has no vertices of convex decagons. Who knows? The Erdős–Szekeres problem, to the study of which we now turn, consists precisely in finding the values g ( n ). Below we shall tell many interesting things about it, and for now we make one small remark. For the statement of the problem it proved very important to assume that the sets X contain no triples of points on one line. In fact, such a property is very often at work in geometry, and so a special term has been invented for it: one says that a set X with this property is in general position. The origin of the term is connected with the fact that in some natural sense «almost all» sets in the plane are in general position; hence the generality. However, we shall not give more detailed comments here, or we should go too far away from our main route. The main thing is that from now on, when considering sets of points in the plane, we shall take it for granted that they are in general position: other sets simply do not concern us.

Let Us Deal with Quadrilaterals

Obviously g ( 4 ) > 3 (a quadrilateral has nowhere to come from on three points). Perhaps g ( 4 ) = 4? Of course not. It is enough to look at Figure 1 to understand this: the points shown in the picture are in general position and nevertheless contain no vertices of convex quadrilaterals. So g ( 4 ) ³ 5. Let us show that g ( 4 ) = 5, that is, let us make sure that in any

⟦folio 9⟧

PROBLEM

ERDŐS

–

SZEKERES

for his problems he assigned certain sums of money, thereby ranking the problems by «difficulty». It seems that the largest sum he ever proposed was 3000 dollars. And of Conjecture 1 he wrote shortly before his death in 1996 that he would undoubtedly have paid 500 dollars for its proof. It is amusing too that he offered no money for a refutation of the conjecture: apparently he firmly believed in its truth and did not want to stimulate the movement of mathematical thought in what was, from his point of view, the wrong direction. With Conjecture 1, attempts to prove it and the many-sided questions that arise around it, truly serious work on the problem begins. We shall speak of this later. First of all: have we shown anywhere at all that g ( n ) < ¥ for every n?

So Why Does g ( n ) Always Exist?

A few words about Ramsey's theorem

In mathematics everything is interconnected, and sometimes to solve a problem from one area one has to apply considerations from areas that at first glance may seem very remote from it. So it is here: we shall soon see that the Erdős–Szekeres problem has a direct link with the classical Ramsey theorem in combinatorics. Let us recall what it is, passing gradually from simple special cases to somewhat more complicated general situations. So, many readers have probably heard the following classical school statement: among any six people there are either three who are pairwise acquainted or three who are pairwise strangers. This statement is very easy to prove, and everyone will carry out the corresponding argument without difficulty. Note, by the way, that the analogous statement for five people is, generally speaking, not true. The situation described is convenient (and customary) to formulate in terms of graphs. Indeed, what is in fact being asked is to consider the complete graph on six vertices, the «people», colour all its $C_{6}^{2} = 15$ edges red and blue (an edge is red if the people are acquainted, blue if they do not know each other) and make sure that either the graph has a triangle all of whose edges are red, or the graph has a triangle all of whose edges are blue. Here, again, for the complete graph on five vertices such a trick does not work. And here is a slightly more general statement in the language of graphs. For any natural numbers s, t there exists a smallest natural number $m_{0}$ with the following property. For any m ³ $m_{0}$ and any colouring of the edges of the complete graph on m vertices in red and blue, either the graph has a complete subgraph on s vertices all of whose edges are red, or the graph has a complete subgraph on t vertices all of whose edges are blue. For example, for s = t = 3 we have $m_{0} = 6$. Now note that the edges of a graph are, of course, two-element subsets of the set of its vertices.

ON

CONVEX

POLYGONS

⟦column⟧

And what if from now on we colour not edges but three-, four-, ..., k-element subsets of a given set? How is that worse? In no way! And here, finally, is Ramsey's theorem in all its fullness. Ramsey's theorem. For any natural numbers $k, l_{1},^{K}, l_{r}$ there exists a smallest natural number $m_{0}$ with the following property. For any m ³ $m_{0}$, if every k-element subset of the set {1, …, m} is coloured in one of r colours with the «names» 1, …, r, then there are i О { 1, K r } and an $l_{i}$ -element subset T М { 1, K, m } such that all its k -element subsets have the colour with name i. The result about graphs follows from this theorem for $k = 2, r = 2, l_{1} = s, l_{2} = t.$ There is also a small logical subtlety here, which an inquisitive reader should, in principle, notice at once: what if $k > l_{i}$ for some i? Say, let k = 2, r = 2 as before, but $l_{1} = 1, l_{2} = 100.$ In this case the principle «all crocodiles in the river Tumcha are red» works. The point is that about nonexistent elements one can say anything whatever, and so here $m_{0} = 1.$ Analogous arguments apply in other similar cases. The proof of Ramsey's theorem is obtained by repeated induction and, though elementary, requires too much space for its exposition in our note. Fortunately, this is such a classical fact that finding a complete proof of it is not hard. The reader may turn both to the original works [5] and [2] and to various popular sources such as [6], [7] and [8]. Note that for the quantity $m_{0}$ appearing in the theorem a more or less standard notation is used, $R_{k} ( l_{1},^{K}, l_{r} )$. In particular, we have already said that $R_{2} ( 3, 3 ) = 6$ and $R_{2} ( 1, 100 ) = 1$. By the way, very few such exact equalities are known. A list of them is easiest to find in Wikipedia (see [9]), from which there is a link to the survey [10]. In the next section we apply Ramsey's theorem to prove that g ( n ) < ¥.

Two Tricks

Now we shall prove that g ( n ) £ $R_{4} ( n, 5 )$. Indeed, let X be a set of points consisting of at least $R_{4} ( n, 5 )$ elements. Colour all quadruples of points in it red and blue: if the given four points are the vertices of a convex quadrilateral, we declare the quadruple red; otherwise we say it is blue. By Ramsey's theorem there are two possibilities. In one of them X contains five points among which all quadruples are blue, that is, there is not a single quadruple that would produce a convex quadrilateral. But this is nonsense, since it contradicts Klein's statement that g ( 4 ) = 5. So only the alternative remains, in which X contains n points with no blue quadruples. In other words, all quadrilaterals produced by these points are convex. This is possible only if these n points themselves are
