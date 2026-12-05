---
id: 1970-7-resheniya-a6228991
issue: kvant_1970_7
year: 1970
number: "7"
title: '[Solutions to Problems M1—M3; Ph1-Ph6]'
rubric: zadachnik-kvanta
page_first: 50
page_last: 60
page_labels: 48-58
tag: H4HQ
lang: en
source: kvant_digital
extraction: vision
content_sha256: 6d8b7bcf74fbe60909f97446e038aabbbf7048031165a30516eb127d371b7254
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/07/articles/12_resheniya-a6228991.md
source_content_sha256: 7a94e4fab47f53a90879da19412f89d3934e4fd47bf96596ef5d9258e35438cf
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 48⟧

From this issue we begin printing solutions to the «Kvant Problem Book».
Most of the problems printed in this section of the magazine are rather hard, and some of them deserve more space than we can give. Many of them give occasion to talk about a whole class of problems, about methods of approaching various phenomena, about the use of various phenomena in practice. Sometimes we shall carry on this discussion in the pages of our magazine. But often the reader himself should think about how to generalize the solution given, or how to simplify it, about where the phenomenon mentioned in the problem is applied, and so on.

The seventh issue was prepared for print at the end of March, so letters with solutions that we received later are naturally not taken into account here. In future we intend to publish solutions about six months after the problems. We shall also take into account solutions sent «on time», that is, no later than a month and a half after the corresponding issue appears. Of course, we shall not be able to answer all the readers who sent us letters. The best solutions will be published in the pages of the magazine. Those whose solution differs greatly from the published one will have to work out for themselves whether it is correct, and if not, where the error lies.

And one last thing. Inventing a problem is harder than solving it. It is harder, but it is also more interesting. Try to invent problems and send them to us. We shall publish the best problems in the «Kvant Problem Book».

⟦folio 49⟧

M1. In the country of Anchuria, ruled by President Mirafloros, new presidential elections are approaching. The country has exactly 20 million voters, of whom only one per cent (the regular army of Anchuria) supports Mirafloros. Mirafloros naturally wants to be elected, but on the other hand he wants the elections to look democratic. By «democratic voting» Mirafloros means this: all the voters are divided into several equal groups, then each of these groups is divided into some number of equal groups, then these latter groups are again divided into equal groups, and so on; in the smallest groups a representative of the group is chosen, an elector; then the elector represents it in voting in a still larger group, and so on; finally the representatives of the largest groups elect a representative of the whole country, as he wishes, and instruct their supporters how to vote. Can he organize «democratic elections» in such a way that he is elected president? (In the case of a tie the opposition wins.)

Answer. Yes, he can.

First of all, let us see how a candidate supported by a minority can win a «multi-stage» election. (Incidentally, many capitalist countries vote by such a system.) The simplest example of such a situation is shown in figure 1: here nine voters — four «black» and five «blue» — are divided into three groups of three voters each, so that the blacks win in two groups, and so as a result of such a «two-stage election» the candidate of the blacks will be elected, although the number of his supporters is only $\frac{4}{5}$ of the total number of voters. (It is easy to verify that in two-stage elections with a large number of voters the percentage of votes sufficient for victory can be still smaller, but it is always more than 25%.) It is clear that with a three-stage system of elections this percentage can be made still lower. For example, if in figure 1 we replace each voter by a group of a hundred people, so that in a blue group all of them vote blue, and in a black group 51 are black and 49 blue, then we get an example of a situation where the blacks make up only $\frac{4}{9} \cdot \frac{51}{100} = \frac{17}{75}$ of the total number of voters and nevertheless win.

After these preliminary remarks we turn to the solution of the problem.

Divide all the voters into 5 groups of 4 million each so that two groups consist entirely of opponents of Mirafloros (we shall call these groups «blue», and the other three «black»). Each of

⟦folio 50⟧

these groups of the «first rank» we again divide into 5 groups of the second rank, so that of the five groups making up a black group of the first rank, three are black, and so on, as indicated in the table.

It is clear that with such a division, for Mirafloros to win it is enough that

$$\frac{3^{11}}{2^8 \cdot 5^7} = \frac{177 \cdot 147}{20 \cdot 000 \cdot 000} < \frac{1}{100}$$

of all the voters vote for him. Thus, since the army makes up $\frac{1}{100}$ of the voters and supports Mirafloros, he can win.

Some readers tried to solve the following, more general question: what is the smallest number of supporters Mirafloros must have in order to win «democratic elections» if the total number of voters is $N$? Of course, the answer to this question depends not so much on the size of the number $N$ as on how it factors. If, say, $N$ is a prime, then the voters cannot be divided into equal groups at all (except in the trivial way: $N$ groups of one person each), and to win one needs a simple majority. Let us show how to answer this question for any $N$.

Consider a division of $N$ people into groups (of the 1st, 2nd, etc. rank) under which Mirafloros wins and the number of his supporters is the smallest possible. Obviously we may assume that in the groups voting against him there is not a single supporter of his, and that all the black groups of one rank are divided in exactly the same way. It is convenient to use the notation $[1]$ — «integer part» ($[x]$ is the largest integer not exceeding $x$; for example, $[2] = 2$, $[3\frac{1}{2}] = 3$). It is clear that if some black group consists of $k$ groups of the next rank, then among them there must be at least $[\frac{k}{2}] + 1$ black ones. Let each group of rank $r$ ($r = 1, 2, \dots, m-1$) be divided into $k_r$ groups of the next rank, and let the groups of the last, $m$-th rank consist of 1 person. Then to win one needs at least

$$B = \left( \left[ \frac{k_1}{2} \right] + 1 \right) \left( \left[ \frac{k_2}{2} \right] + 1 \right) \dots \left( \left[ \frac{k_m}{2} \right] + 1 \right)$$

black votes. Our problem is reduced to this: factor the given $N$ into a product of integers $k_1, k_2, \dots, k_m$ so that the product $B$ is as small as possible.

Let

$$N = k_1 k_2 \dots k_m$$

be such a factorization. As the following lemma shows, we may assume that in this factorization there are no factors $k$ of the form $k = pq$, where $p$ and $q$ are greater than 2 (if there are any, one can carry the factorization further without increasing $B$).

Lemma.

$$\left( \left[ \frac{p}{2} \right] + 1 \right) \left( \left[ \frac{q}{2} \right] + 1 \right) \leq \left[ \frac{pq}{2} \right] + 1$$

for all integers $p$ and $q$ greater than 2.

Proof. If $p$ and $q$ are both even, the inequality can be rewritten as

$$\left( \frac{p}{2} + 1 \right) \left( \frac{q}{2} + 1 \right) \leq \frac{pq}{2} + 1,$$

$(p + 2) (q + 2) \leq 2pq + 4,$

$pq - 2q - 2p + 4 \geq 4, \quad (p - 2)(q - 2) \geq 4,$

which is obviously true for $p > 2$ and $q > 2$.

In the case when one of the numbers $p, q$, say $p$, is even and the other odd, we have:

$$\left( \frac{p}{2} + 1 \right) \left( \frac{q}{2} + 1 \right) \leq \frac{pq}{2} + 1,$$

$(p + 2) (q + 1) \leq 2pq + 4,$

$pq - 2q - p + 2 \geq 0, \quad (p - 2)(q - 2) \geq 0.$

The case when $p$ and $q$ are odd is analyzed similarly. The lemma is proved. It follows at once that odd $N$ must be factored into primes «to the end». It remains to deal with the twos.

We may assume that the factorization contains no factors of the form $2q$, where $q$ is odd, since the $2$ of rank

$$2 \left( \left[ \frac{q}{2} \right] + 1 \right) = \left[ \frac{2q}{2} \right] + 1.$$

⟦folio 51⟧

---
running_head:
folio:
---

From the lemma it follows that among the factors one may restrict oneself to twos, fours and eights. It is further clear that 2·2 is worse than 4, since

$$\left( \frac{2}{2} + 1 \right)^2 = 4 > \left( \frac{4}{2} \right) + 1 = 3.$$

ADVANTAGEOUS

to replace 2·4 by 8, since 2·3 = 6>5; 4·4 is better than 2·8, since 3·3 = 9; 2·5 = 10 and, finally, 4·4·4 is less advantageous than 8·8, since 3·3·3 = 27; 5·5 = 25, so more than two fours must not be left.

So the final answer is this: let $N = 2^d p_1 \dots p_m$, where $m \geqslant 0$, $d \geqslant 0$ are integers, and $p_1, \dots, p_m$ are odd primes. Denote the product

$$\frac{p_1 + 1}{2} \dots \frac{p_m + 1}{2}$$ by $P$.

Then the smallest number of supporters of Mirafloros sufficient for victory is

$$B = 2P, \text{ if } d = 1 \text{ (i.e. } N = 2p_1 \dots p_m);$$
$$B = 5^nP, \text{ if } d = 3n \text{ (N = 8^n p_1 \dots p_m);}$$
$$B = 3·5^nP, \text{ if } d = 3n + 2 \text{ (N = 4·8^n p_1 \dots p_m);}$$
$$B = 9·5^nP, \text{ if } d = 3n + 4 \text{ (N = 4^2·8^n p_1 \dots p_m);}$$
Here $n$ is an integer, $n \geqslant 0$.

This answer was found by A. Grishkov, a 9th-grade pupil from Tomsk, and (in another form) by several other readers. In particular, for $N = 20 000 000 =$

$$2^8 \cdot 5^7 = 4 \cdot 8^2 \cdot 5^7$$ we get $B = 3 \cdot 5^2 \cdot 3^7 = 164 025$.

M2. A sphere of radius 1 is given. On it lie equal circles $\gamma_0, \gamma_1, \dots, \gamma_n$ of radius $r$ ($n \geqslant 3$). The circle $\gamma_0$ touches all the circles $\gamma_1, \dots, \gamma_n$; in addition, the circles $\gamma_1$ and $\gamma_2$ touch each other; so do $\gamma_2$ and $\gamma_3$; ...; $\gamma_n$ and $\gamma_1$.

For which $n$ is this possible? Compute the corresponding radius $r$.

Answer: $n = 3, 4, 5$.

To each circle on the sphere we can assign its «centre on the sphere», the end of the radius of the sphere passing through the centre of the circle (never lying on the sphere). We shall call this point the «centre» of the circle, in quotation marks, to stress that it is not the «ordinary» centre (fig. 2, a).

Let us note for accuracy that such a definition of «centre» does not exist for circles that are great circles of the sphere, whose centre coincides with the centre of the sphere. But the circles in question in the statement of the problem obviously cannot have radius 1, because the circles of two great circles cannot touch each other: they always intersect in two diametrically opposite points of the sphere.

The point of tangency of two circles lying on the sphere (see fig. 2, b) lies in the plane $P$ passing

⟦folio 52⟧

through the centres of the circles and the centre of the sphere. Indeed, both circles are symmetric with respect to the plane $P$, and if they had a common point on one side of the plane $P$, they would have to have a symmetric common point on the other side of $P$ as well, but they have only one common point. If these circles have the same radius $r$, then the distance between their «centres» is $2r$, because on the great circle obtained in the intersection of the sphere with the plane $P$ (fig. 2, $\theta$), the diameters of our circles (black segments) and the segment joining their «centres» (red) subtend equal arcs.

Let $A_0, A_1, A_2, \dots, A_n$ be the «centres» of the circles $\gamma_0, \gamma_1, \dots, \gamma_n$ in question in the statement of the problem. Then $A_0A_1 = A_0A_2 = \dots = A_0A_n = A_1A_2 = A_2A_3 = \dots = A_nA_12r$, in other words, $A_0A_1A_2 \dots A_n$ is a regular $n$-gonal pyramid inscribed in the given sphere of radius 1, with apex $A_0$, all of whose lateral faces are equilateral triangles with sides equal to $2r$. So it suffices to construct a pyramid for which these conditions hold; then the points $A_0, A_1, \dots, A_n$ will determine circles of radius $r$ with «centres» $A_0, A_1, \dots, A_n$, which obviously satisfy the conditions of the problem.

Since the sum of the plane angles of a convex $n$-hedral angle with vertex $A_0$ is less than $360^\circ$:
$$n \cdot 60^\circ = A_1A_0A_2 + A_2A_0A_3 + \dots + A_nA_0A_1 < 360^\circ,$$
we have $n < 6$. For $n = 3, 4$ and 5 it is not hard to construct the required pyramids.

Let $O$ be the centre of the sphere. The height $h$ of the pyramid and the length $2r$ of its edges are found from the following considerations: the radius $KA_1$ of the base of the pyramid is a leg of $\Delta A_0KA_1$ and a lateral side of $\Delta A_1KA_2$, where $\Delta A_1KA_2 = 2\pi/n$ (fig. 3, $a, \delta$),

$$\sqrt{4r^2 - h^2} \sin \frac{\pi}{n} = r.$$

From $\Delta A_0OA_1$ we have $r = \frac{h}{2r}$.

Hence $h = 2r^2$, $r = \sqrt{1 - \frac{1}{4 \sin^2 \frac{\pi}{n}}}$.

Thus,

for $n = 3$: $r = \sqrt{\frac{2}{3}} \left( \sin \frac{\pi}{3} = \frac{\sqrt{3}}{2} \right)$;

for $n = 4$: $r = \sqrt{\frac{1}{2}} \left( \sin \frac{\pi}{4} = \frac{\sqrt{2}}{2} \right)$;

for $n = 5$: $r = \sqrt{\frac{5 - \sqrt{5}}{10}}$

(the formula $\sin \frac{\pi}{5} = \frac{\sqrt{10 - 2\sqrt{5}}}{4}$ can be derived from figure 4, with the help of which regular decagons and regular pentagons are constructed).

⟦folio 53⟧

Knowing $r$ and $h$, we can construct regular pyramids which by virtue of the relations given will satisfy all the required conditions: all faces are equilateral triangles with sides $2r$, the radius of the circumscribed sphere is 1.

The pyramids constructed are closely connected with the regular polyhedra whose faces are triangles. There are only three such polyhedra: the tetrahedron, the octahedron and the icosahedron (fig. 5), and if from each of these polyhedra we cut off the «top», all the faces adjacent to one vertex, we get precisely the same three pyramids that we have been dealing with. More about regular polyhedra and about the construction of the pentagon can be found in the excellent book by H. S. M. Coxeter, «Introduction to Geometry» («Nauka», 1966, ch. 10 «The Five Platonic Solids» and ch. 11 «The Golden Section and Phyllotaxis»).

The problem was solved somewhat differently (without using «centres on the sphere») by Sergey Makeev, a 10th-grade pupil from Volokolamsk.

Let us note also that the restriction $n \geq 3$ in the statement of the problem could quite well be replaced by $n \geq 2$. The corresponding arrangement of three circles $\gamma_0, \gamma_1, \gamma_2$ exists (fig. 6; the «centres» of the circles lie at the vertices of a regular triangle

⟦folio 54⟧

Fig. 6.

inscribed in a great circle), and for computing $r$, strange as it is, the same formula serves that we proved for $3 \leq n \leq 5$

$$r = \sqrt{1 - \frac{1}{4 \sin^2 \frac{\pi}{2}}} = \frac{\sqrt{3}}{2}.$$

M3. a) In figure 7, $a$ the plane is covered by squares of five colours. The centres of squares of the same colour lie at the vertices of a square grid. For what numbers of colours is a similar covering of the plane possible?

6) In figure 7, $b$ the plane is covered by hexagons of three colours so that the centres of hexagons of the same colour form the vertices of a lattice of equal regular triangles. For what numbers of colours is a similar covering possible?

Remark. In the first problem the number of colours may equal one (all squares of one colour) and two (as on a chessboard). In the second problem you will easily find solutions with one colour and with three colours. It is desirable to give a complete solution of the problems, that is, to describe all colourings satisfying the stated conditions. But do send incomplete solutions too, if they seem interesting to you. Consider, for example, whether in the second problem there is a solution with thirteen colours.

We have not yet received complete solutions of this problem.

Sergey Eliseev (Moscow), a 6th-grade pupil, sent us a colouring of the hexagonal grid with thirteen colours, which we reproduce, as far as printing possibilities allow, in figure 8;

Fig. 7 a, b.

he asserts (without explanation) that the answer in the general case is as follows:

In problem a) the required colouring is possible if the number of colours is equal to the sum of two squares of integers:

$$1 = 0^2 + 1^2; \quad 2 = 1^2 + 1^2; \quad 4 = 0^2 + 2^2; \quad 5 = 1^2 + 2^2; \quad 8 = 2^2 + 2^2; \quad 9 = 0^2 + 3^2; \quad 10 = 1^2 + 3^2; \quad 13 = 2^2 + 3^2; \quad 16 = 0^2 + 4^2$$ and so on.

In problem b) a solution is possible when the number of colours equals the sum of two numbers of the sequence 0, 1, 3, 6, 10, 15, . . . , $\frac{n(n+1)}{2}$, . . .

$$1 = 0 + 1; \quad 3 = 0 + 3; \quad 4 = 1 + 3; \quad 6 = 0 + 6; \quad 7 = 1 + 6; \quad 9 = 3 + 6$$ and so on.

Try to find out whether these answers are correct. We shall return to this question later, but for now let us draw attention to one point in the formulation of the problem (the first to notice it was the reader V. Gutenakher from Moscow).

Let us begin with problem a). It requires finding colourings in which «the centres of squares of the same colour lie at the vertices of a square grid». But the statement does not say that for different colours this «large» square grid must be the same. Look at figure 9. Here too the squares of each of the three colours form a grid, but for the red colour the «step» (the side of the square) of the grid is $\sqrt{2}$, and for white and green it is 2, and the grids are also rotated

⟦folio 55⟧

Fig. 8.

relative to one another. But if the statement of the problem is understood literally — and in a written examination or at an olympiad this is just how one should proceed — then the colouring of figure 9 satisfies the condition of the problem. With this understanding the answer in problem a) will be: for any number of colours. Indeed, from any colouring with $n$ colours, one of which is white, it is easy to make a colouring with $(n+1)$ colours: one must colour the white squares in a «chessboard pattern» with white and a new, $(n+1)$-th, red (this is just how the colouring of figure 9 was obtained from the red and white chessboard colouring).

With this understanding problem 6) also becomes quite simple.

Answer. For any number of colours greater than 2. Indeed, a colouring with two colours is impossible, since if of three hexagons, any two of which have a common side, two are coloured in one colour, then all the hexagons must be coloured with this colour. Colourings with 3 and 4 colours are found easily, and further it is not hard, by colouring the white hexagons in three colours, to increase the number of colours by 2, then by 2 more, and so on.

Of course, many different colourings can be obtained in this way. Having any colouring with $A(k)$ colours, singling out in

⟦folio 56⟧

Ph1. Three communicating vessels of water, whose centres are at the same distance $a$ from one another, are covered by pistons of equal thickness made of the same material. Equal vertical rods are attached to the pistons and are hinged to a bar $AB$. At what point of the bar can a load be attached so that in the equilibrium position the bar remains horizontal, if the masses of the bar and rods are negligibly small compared with the masses of the pistons and the load? The diameters of the vessels are $d_1$, $d_2$ and $d_3$ respectively.

The bar $AB$ and the pistons are in equilibrium under the action of seven forces: the force $Q$ exerted by the load, the forces of gravity acting on the pistons, which are proportional to the areas of the pistons: $P_1 = k_1 d_1^2$; $P_2 = -k_1 d_2^2$; $P_3 = k_1 d_3^2$ and three forces of liquid pressure on the pistons: $N_1$, $N_2$, $N_3$ (fig. 10). Since the liquid levels in the vessels are equal, the pressures on all the pistons are equal, and the pressure forces are related as the areas of the pistons: $N_1 : N_2 : N_3 = d_1^2 : d_2^2 : d_3^2$. Therefore $N_1 = k_2 d_1^2$, $N_2 = k_2 d_2^2$, $N_3 = k_2 d_3^2$.

The resultant forces applied to each of the pistons are: $F_1 = N_1 - P_1 = (k_2 - k_1) d_1^2 = kd_1^2$, $F_2 = kd_2^2$, $F_3 = kd_3^2$.

Denoting by $x$ the distance from the middle of the bar to the point where the load is attached, we write the conditions for the bar: 1) the sum of all forces acting on the bar equals zero: $F_1 + F_2 + F_3 - Q = 0$ and 2) the sum of the moments of all forces acting on the bar about the middle of the bar equals zero: $F_1 a - F_3 a - Qx = 0$. Substituting the expressions for $F_1$, $F_2$ and $F_3$ into these equations and then solving the equations together, we find that

$$x = \frac{d_1^2 - d_3^2}{d_1^2 + d_3^2 + d_3^2} a.$$

None of the readers who sent solutions of this problem took the masses of the pistons into account. But only two, G. Kalshin from Kirovabad and A. Karpenko from the town of Lisichansk in Voroshilovgrad Oblast, explained why this can be done. Since the pistons are made of the same material and have the same thickness, the additional pressure on the water does not depend on the diameters of the pistons. The condition of equilibrium of the pistons is the equality of pressure on the water in all the cylinders (since the water levels in the cylinders are equal). The additional pressures due to the pistons satisfy this condition automatically.

Ph2. Two balls of masses $m_1$ and $m_2$, joined by a spring of stiffness $c$, lie on a horizontal plane. The plane is smooth. The balls are pushed together, compressing the spring, and then released simultaneously. Determine the periods of the resulting oscillations of the balls.

The centre of mass of the system must not move (or may move uniformly and in a straight line), so the balls oscillate in antiphase with the same frequency, and their displacements $x_1$ and $x_2$ from the equilibrium position satisfy ... the corresponding pieces of the spring of lengths $l_1$ and $l_2$ ($l_1$ and $l_2$ are the distances from the balls to the centre of mass of the system;

$$l_1 = l \frac{m_2}{m_1 + m_2}, \quad l_2 = l \frac{m_1}{m_1 + m_2}).$$

The extension of the $1/q$-th part of a spring is always $q$ times smaller than the extension of the whole spring, that is, the $1/q$-th part of the spring has a stiffness $q$ times greater than the

⟦folio 57⟧

stiffness of the whole spring. Therefore $c_1 = \frac{m_1 + m_2}{m_2} c$. Hence the period of oscillation of the balls is

$$T = 2\pi \sqrt{\frac{m_1 m_2}{(m_1 + m_2) c}}.$$

It is interesting to check the answer by taking some limiting case. This was done by E. Tikhonov, a 10th-grade pupil of school No. 20 in Vologda. Suppose the mass $m_2$ is very large: $m_2 \gg m_1$. Then the ball of mass $m_1$ should oscillate as if the second ball were fixed immovably, and $T = 2\pi \sqrt{\frac{m_1}{c}}$. Let us check our formula

$$T = 2\pi \sqrt{\frac{m_1}{c \left(1 + \frac{m_1}{m_2}\right)}} \approx 2\pi \sqrt{\frac{m_1}{c}}.$$

Ph3. Two springs were wound from two identical pieces of steel wire. The diameter of the coils of one of them is $d$, of the other $2d$. The first spring under the action of a load stretched by one tenth of its length. By what fraction of its length will the second spring stretch under the action of the same load?

The extension of the spring is $\Delta l = n \cdot 2d \cdot \sin \frac{\alpha}{2}$, where $n$ is the number of coils of the spring and $\alpha$ is the angle through which adjacent coils of the spring turn (fig. 11). Since the extension of the spring is small, this angle is small and $\sin \frac{\alpha}{2} \approx \frac{\alpha}{2}$. Therefore $\Delta l = nd\alpha$.

The angle $\alpha$ is proportional to the moment

of the forces $F$ that stretch the coil: $\alpha = F \cdot d$. The force $F$ equals the weight of the load hung from the spring and is the same in both cases, so $\Delta l \sim nd^2$.

The diameter of the coils of the second spring is twice as large, and its number of coils is half as large, so the absolute extension of the second spring is twice that of the first. Thus the second spring will stretch by $\frac{2}{5}$ of its length.

Many who sent solutions of this problem correctly found that the extension of the second spring is twice that of the first, but forgot that the second spring is half as long as the first, so the relative extension of the second spring is $\frac{1}{5}$, as they obtained, and not $\frac{2}{5}$.

Ph4. A cylinder contains a pure gas, but it is not known which. To raise the temperature of 1 kg of the gas by one degree at constant pressure requires 958.4 J, and at constant volume 704.6 J. What gas is this?

When a gas is heated at constant volume the energy expended goes only to changing the internal energy of the gas, and when it is heated at constant pressure, also to performing work. Let us write the law of conservation of energy for both cases:

$$mc_V \Delta t = \Delta W,$$

$$mc_p \Delta t = \Delta W + A.$$

Here $c_p$ is the heat capacity of the gas at constant pressure (that is, the quantity of heat needed to heat 1 kg of the gas at constant pressure), $c_v$ is the heat capacity of the gas at constant volume, $\Delta t$ is the change of temperature, $\Delta W$ is the change of internal energy of the gas, $m$ is the mass of the gas, $A = p \Delta V$ is the work done in the expansion of the gas ($\Delta V$ is the change of volume, $p$ the pressure).

Since when the temperature of a gas rises by the same number of degrees the change of its internal energy is the same, both when heated at constant volume and when

⟦folio 58⟧

heated at constant pressure, we can write: $c_p m \Delta t = c_v m \Delta t + p \Delta V$. With the help of the equation of state of a gas (the Clapeyron—Mendeleev equation) the work done by the gas can be expressed through the molecular mass of the gas $\mu$ and the gas constant $R$: $p \Delta V = \frac{m}{\mu} R \Delta t$. Substituting this relation into equation (1), we get: $c_p = c_v + \frac{R}{\mu}$, whence

$$\mu = \frac{R}{c_p - c_v} \approx 32,7 \text{ kcal/kmol}.$$

The unknown gas is oxygen with a very small admixture of a heavier gas.

Ph5. There is an electric circuit shown in the figure. What will a voltmeter with a very large internal resistance show if it is connected to the points $C$ and $D$? $U_{AB} = 518$.

The voltmeter will show the voltage between the points $E$ and $D$. To find it, it is convenient first to determine the voltage between the points $F$ and $B$. For this the circuit can be redrawn as shown in figure 12.

$$R_0 = 3 \text{ ом}, R'_0 = \frac{3}{4} \text{ ом},$$

$$U_{FB} = U_{AB} \frac{R'_0}{R_0^1 + R_1} = \frac{3}{11} U_{AB}.$$

Now in the same way we find that

$$U_{ED} = \frac{R_3}{R_2 + R_3} U_{FD} = \frac{1}{3} U_{FD} = \frac{1}{11} U_{AB} = 4,6 \text{ е}.$$

This problem was solved correctly by practically all the readers who sent us letters.

Ph6. Find the charge of a grounded metal ball of radius $r$ if at a distance $R$ from its centre there is a point charge $q$.

The potential of the ball must be equal to zero. The potential of the field at the centre of the ball, which is of course equal to the potential of the ball, is made up of the potential of the field of the point charge $q$ and of the field created by the charge $Q$ of the ball. The charge $Q$ is distributed over the ball non-uniformly, but if the ball is divided into small portions with charges $\Delta q$, then the potential at the centre of the field created by the charge of the ball can be expressed as the sum of the potentials of the fields of point charges $\Delta q$. Thus we can write for the centre of the ball:

$$\Delta \varphi = \sum \frac{\Delta q}{r} = \frac{1}{r} \sum \Delta q = \frac{Q}{r} + \frac{q}{R} = 0.$$

Hence $Q = -\frac{r}{R} q$.

Many readers got the correct answer, but we received very few correct solutions. Many readers used the formula for the capacitance of a capacitor $C = \frac{\Delta Q}{\Delta \varphi}$, taking the capacitance of the ball to be $r$. But this is valid only for an isolated ball with uniformly distributed charge.
