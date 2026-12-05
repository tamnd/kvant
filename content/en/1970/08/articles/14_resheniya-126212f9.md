---
id: 1970-8-resheniya-126212f9
issue: kvant_1970_8
year: 1970
number: "8"
title: '[Solutions to Problems M3–M5]'
rubric: zadachnik-kvanta
page_first: 44
page_last: 55
page_labels: 42-53
tag: YY42
lang: en
source: kvant_digital
extraction: vision
content_sha256: d772cc3d2c5c9e08f41bad2eec71e5b8e4126079a553b672126efd31f5d46ea5
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/08/articles/14_resheniya-126212f9.md
source_content_sha256: 1e1c63e577b116e795ad261ce0f5085972efd2d8c0b4f2f1288fd1dbaa64d376
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 42⟧

M3. (a) In Figure 1, a, the plane is covered by squares of five colours. The centres of squares of the same colour are located at the vertices of a square grid. For what numbers of colours is a similar filling of the plane possible?

(b) In Figure 1, b, the plane is covered by hexagons of seven colours so that the centres of hexagons of the same colour form the vertices of a lattice of equal regular triangles. For what numbers of colours is a similar construction possible?

Note. In the first problem the number of colours may equal one (all squares of one colour) or two (as on a chessboard). In the second problem you will easily find solutions with one colour and with three colours. It is desirable to give a complete solution of the problems, that is, to describe all colourings satisfying the stated conditions. However, send incomplete solutions too, if they seem interesting to you. Think, for example, whether the second problem has a solution with thirteen colours.

Solution*)

From now on we shall regard as correct only such a filling of the plane with squares (or hexagons) that the grid corresponding to any one colour has the same size and the same directions of the sides of its squares (or triangles) as the grid corresponding to any other colour. In other words, all the grids must be obtained from one another by a parallel translation. Of course, different grids cannot be painted one colour. The solution for the general cases (squares and hexagons) is analogous, and we shall consider both cases at once.

1. We prove first that if the plane is filled in the stated way, then the number of colours is $k^2 + l^2$ in the case of squares and $k^2 + kl + l^2$ in the case of hexagons, where $k, l$ are non-negative integers (not both equal to zero)**).

*) For the beginning of the solution of this problem see “Kvant” No. 7, p. 54.
**) There are other formulas representing the same sets of numbers, for example $k^2 - kl + l^2$ for hexagons,

⟦folio 43⟧

Take as the unit of length the distance between the centres of two neighbouring squares or hexagons.

Let us draw with thick black lines the grid passing through the centres of the squares or hexagons of one colour, say red (Figs. 2, 3).

In the case of hexagons we draw lines of only two directions, so that the grid consists not of regular triangles but of rhombi.

Let $ABCD$ be one square or one rhombus of the grid. Let us derive a formula for its area.

In the case of a square we draw through the points $A$ and $B$ lines parallel to the sides of the surrounding small squares, and denote their point of intersection by $M$. The lengths $AM=k$ and $BM=l$ are integers (one of them may be equal to zero). In Figure 1, $k=3$, $l=2$. Then $AB=\sqrt{k^2+l^2}$, and the area of $ABCD$ is $k^2+l^2$.

In the case of a rhombus we draw through the points $A$ and $B$ lines parallel to the apothems of the hexagons, and denote their point of intersection by $M$. The angle $AMB$ may turn out to be $120^\circ$ or $60^\circ$. We draw the lines so that it is equal to $120^\circ$. The lengths $AM=k$ and $BM=l$ are integers (one of them may be equal to zero). In Figure 2, $k=1$, $l=2$. Then $AB=\sqrt{k^2+kl+l^2}$, and the area of the rhombus is $\frac{\sqrt{3}}{2}(k^2+kl+l^2)$.

We shall prove that the number of colours used in the colouring is equal to the ratio of the area of $ABCD$ to the area of one small square (case (a)) or hexagon (case (b)) and is therefore equal to:

in the case of squares $k^2+l^2$,

in the case of hexagons $k^2+kl+l^2$

(since the area of one hexagon is equal to $\frac{\sqrt{3}}{2}$).

This follows at once from the following lemma.

Main lemma. The part of $ABCD$ painted in each colour used in the colouring either is a single square (in case (a)) or the corresponding hexagon (in case (b)), or consists of pieces (for red, four; for the other colours, two) from which such a square, or respectively hexagon, can be put together.

The proof of the lemma is not difficult, and we suggest that the reader carry

⟦folio 44⟧

Fig. 4. The plane is filled with identical figures of area 13 squares. Try to find an “elementary” piece of a plane filled in this way and glue a torus from it, as we did with the square.

Hint. One must choose 13 figures and put together from them a polygon which will not be a square but can nevertheless easily be glued into a torus. Do this with a sheet of gummed paper.

it out himself. We note only that the colouring of all the squares (rhombi) of the thick grid is the same, that is, if one cuts the square (rhombus) $ABCD$ out of the plane and lays it, say, on a neighbouring square (rhombus), then the part of $ABCD$ painted any given colour will coincide exactly with the part of the neighbouring square (rhombus) painted the same colour.

There is another way to present this proof, more beautiful but requiring some work of the imagination. Let us restrict ourselves first to the case of the square grid. Cut the square $ABCD$ out of the plane and glue from it a tube, a cylinder, with the coloured side outside, by joining the sides $AB$ and $DC$. This tube is bounded by two circles obtained from the sides $AB$ and $DC$. Glue these circles to each other (bringing the point $A=D$ together with the point $B=C$). To do this the paper tube will have to be flattened, but we shall nevertheless regard its whole coloured surface as a single whole, not divided into parts by the folds. The area of the surface of the resulting figure is $k^2+l^2$, and the part of it painted any one of the colours of the colouring is a small square of size $1 \times 1$. We advise you to carry all this out in practice with a square sheet of paper, painting it in five or more colours.

In the case of hexagons we arrive at an analogous result if we glue in the same way a rectangle having one side in common with the rhombus $ABCD$ and the other equal to the height of the rhombus.

The plane can also be filled with other equal figures in which the areas painted different colours are equal. For example, in a solution of problem (a) sent from Kiev (8 Belinsky Lane, flat 32, the author's surname not given), it is proposed to fill the plane with figures made up of two squares with sides $k$ and $l$. For $k=2$ and $l=3$ (13 colours), say, the figure will be as in Figure 4.

II. Now let us be given a number $m=k^2+l^2$ or $n=k^2+kl+l^2$. We show that the plane can be filled, in accordance with the conditions, with squares of $m$ colours or hexagons of $n$ colours.

Fill the plane with equal squares or regular hexagons and begin to colour them as follows.

Paint one of them red. Count off $k$ small squares (hexagons) from it in one direction, then turn through $90^\circ$ for squares and through $60^\circ$ for hexagons and count off $l$ small squares (hexagons) in the new direction, and paint the small square (hexagon) at which we arrive red also. On the segment joining the centres of two red small squares (hexagons), as on a side, construct a square (a) or a regular triangle (b). Attaching equal squares (regular triangles) to it, we obtain the centres of all the squares (hexagons) that must be painted red; shifting the whole set

⟦folio 45⟧

of red squares (hexagons) in parallel, we obtain each time a new set of unpainted squares (hexagons) and paint it a new colour, until the whole plane is painted. By what was proved above, the number of colours will be $k^2+l^2$ in case (a) and $k^2+kl+l^2$ in case (b).

III. Which natural numbers are representable in the form $k^2+l^2$ or $k^2+kl+l^2$? To write out the first few such numbers it is convenient to make two tables: Table 1 for $k^2+l^2$, Table 2 for $k^2+kl+l^2$.

The numbers below the diagonal repeat those already written, and need not be written. Some numbers occur in a table twice; the corresponding cells are marked. This means that for such a number of colours there are two essentially different ways of filling the plane. Now it is easy to write these numbers out in increasing order.

First table: 1, 2, 4, 5, 8, 9, 10, 13, 16, 17, 18, 20, 25, 26, ...
Second table: 1, 3, 4, 7, 9, 12, 13, 16, 19, 21, 25, 27, 28, ...

Suppose we have already written these numbers up to some point and are looking for the next number in order of size.

The red lines drawn on the first table help to do this. To explain how they are drawn, note that in the first table each number is equal to the square of the distance from the centre of the cell in which it stands to the point 0 in the upper left corner (we take the side of a cell as the unit of length). Therefore, if we draw several circles with centre 0, they will divide our numbers (that is, the centres of the cells in which they stand) into groups in increasing order. If one tries to draw similar lines by hand in the second table, it may seem that they are straight. But of course this is not so. In fact these lines are graphs of the form

$$k^2+kl+l^2=c=\text{const}$$

in the coordinate system with origin 0 and with axes running: the $k$ axis to the right, the $l$ axis downwards. Passing to another pair of variables: $x=k+l$, $y=k-l$, one can see that these are ellipses elongated in the direction of the $y^*$ axis).

In a certain sense we have obtained an answer, but perhaps it can be simplified. For example, if in some other problem we obtained the answer: all numbers of the form $k^2+l^2+m^2+n^2$, where $k$, $l$, $m$, $n$ are integers, then it could be rewritten thus: any non-negative integer, since all natural numbers are representable in this form. Perhaps our sequence

*) Those who have read the book by N. B. Vasilyev and V. L. Gutenmacher “Lines and Curves” have of course noticed that the red lines are level lines of the functions $k^2+l^2$ and $k^2+kl+l^2$ on the plane $(k, l)$.

⟦folio 46⟧

also contains all natural numbers from some point on? To prove that this is not so, one can use a system of dotted lines.

Draw in the first table a red circle with centre 0 and radius $n$. The centres of all cells in which stand numbers less than or equal to $n^2$ lie inside or on the boundary of a sector of this circle with central angle $45^\circ$. Therefore all such cells lie inside the figure obtained from this sector by adding a border strip of width 1 around it. The area of this figure is less than $\frac{\pi n^2}{8} + 3n + 4$.

Hence among the first $n^2$ natural numbers there are fewer than $\frac{\pi n^2}{8} + 3n + 4$ representable in the form $k^2 + l^2$. For large $n$ the second number makes up approximately $\frac{\pi}{8}$ of the first. In fact, since some numbers in the table are equal, there are still fewer numbers of the form $k^2 + l^2$. It is easy to check that the proportion of numbers representable in the form $k^2 + kl + l^2$ is smaller still.

**M4.** Given a segment $AB$. Find the set of points $C$ in the plane such that in the triangle $ABC$ the median drawn from the vertex $A$ is equal to the altitude drawn from the vertex $B$.

Solution

The editors received many letters with solutions of this problem, but almost all of them are incomplete. Many readers forgot that in finding a locus of points one must definitely check two things: 1) all points of the set found satisfy the conditions; 2) all points satisfying the conditions belong to the set found. Requirement 1) was just the one many did not take into account. We give two solutions of the problem: one purely geometric, the other by the method of coordinates.

First solution. Let us begin with 2). Let a segment $AB$ be given, let $C$ be a point satisfying the conditions, and $AD$ the median of the triangle $ABC$. Complete the triangle to a parallelogram by extending the median $AD$ to a point $E$ such that $AD=DE$. Two cases are possible here: the angle $AEB$ is acute or obtuse.

(a) Let the angle $AEB$ be acute (Fig. 5, a). Draw $BF \perp AC$, $AK \parallel BF$; then in the right triangle $AEK$ the leg $AK$ is equal to half the hypotenuse $AE$, therefore $\angle AEB=30^\circ$.

⟦folio 47⟧

(b) Let the angle AEB be obtuse (Fig. 5, b). Drawing BF ⊥ AC, AK || BF, we obtain, similarly to case (a), that ∠AEK=30°, therefore ∠AEB=150° (the difference from case (a) is that now the points K and B lie on opposite sides of E).

So if C is a required point, then the segment AB is seen from the point E at an angle of 30° or 150°. As is known, all such points E lie on two circles O₁ and O₂, which are divided by the chord AB into arcs of 300° and 60° (Fig. 6, a), and, consequently, all the points C lie on the same circles O'₁ and O'₂, obtained from O₁ and O₂ by a parallel translation through the segment l=AB in the direction from B to A (Fig. 6, b).

Now we prove that any point M of the circles O'₁ and O'₂ belongs to the required set of points. Let M be an arbitrary point of one of these circles; then, drawing MK=AB, MK||AB, we obtain the point K on one of the circles O₁ or O₂ (Fig. 7, a, b). In Figure 7, a' BF ⊥ MA, AL||BF, AL=BF, then (from ΔAKL) AL=1/2 AK, that is, the point M satisfies the conditions. Similarly in Figure 7, b BF ⊥ MA, AL=BF, AL||BF, ∠AKB=150°, ∠AKL=180°−∠AKB=30°, that is, AL=1/2 AK, and the point M also satisfies the conditions. So all points of O'₁ and O'₂, except the points N and A, satisfy the conditions.

Note that many readers who solved the problem geometrically obtained parts of the circles O'₁ and O'₂ in the answer. (Figure 8, a was obtained, for example, by V. Mashanov of Grodno, Figure 8, b by S. Ivanenko of Feodosia, and Figure 8, c by A. A. Alyaev of Penza Region.) A correct solution (although somewhat different from the one given here) was sent by L. Stolyarov of Penza.

Second solution. (A slight simplification of the solution sent by A. Grishkov of Tomsk.) Introduce a rectangular coordinate system with origin at the point A, let the point B have coordinates (2; 0), and the required point C coordinates (x; y). Let AF be the median in the triangle ABC, BK ⊥ AC (Fig. 9). It is easy to show that the point F has coordinates (x+2/2; y/2). Then AF²=(x+2/2)²+y²/4. By the conditions BK²=AF², therefore

⟦folio 48⟧

Fig. 8, a. Fig. 8, b. Fig. 8, c.

from the similarity of the triangles АКВ and АCD it follows that $\frac{BK^2}{AK^2} = \frac{CD^2}{AD^2}$ or
$$\frac{\left(\frac{x+2}{2}\right)^2 + \frac{y^2}{4}}{4 - \left[\left(\frac{x+2}{2}\right)^2 + \frac{y^2}{4}\right]} = \frac{y^2}{x^2}.$$

Transforming (1), we obtain
$$y^4 + (2x^2 + 4x - 12)y^2 + (2x + x^2)^2 = 0.$$

This is the equation connecting the coordinates of the required points. Some readers wrote further that it defines a curve of the fourth order, which is rather hard to draw.

In fact it turns out that the left-hand side of equation (2) factors:
$$[(x+1)^2 + (y+\sqrt{3})^2 - 4] [(x+1)^2 + (y-\sqrt{3})^2 - 4] = 0.$$

Fig. 9. Fig. 10.

⟦folio 49⟧

One can guess this, for example, as follows.

Introduce the notation $y^2 = z$. Then (2) is a quadratic equation in $z$. Let us factor its left-hand side. To do this we find the roots of (2).

$$z_{1,2} = \frac{12 - 2x^2 - 4x \pm \sqrt{(12 - 2x^2 - 4x)^2 - 4(2x + x^2)^2}}{2} =$$

$$= \frac{12 - 2x^2 - 4x \pm \sqrt{48(3 - x^2 - 2x)}}{2} = 6 - x^2 - 2x \pm 2\sqrt{3(3 - x^2 - 2x)} =$$

$$= (\sqrt{3 - x^2 - 2x} \pm \sqrt{3})^2.$$

Equation (2) can now be put in the following form:

$$\left| z - (\sqrt{3 - x^2 - 2x} + \sqrt{3}) \right| \left| z - \sqrt{3 - x^2 - 2x} - \sqrt{3} \right|^2 = 0$$

or

$$\left| y^2 - (\sqrt{4 - (x + 1)^2} + \sqrt{3}) \right| \left| y^2 - (\sqrt{4 - (x + 1)^2} - \sqrt{3}) \right|^2 = 0.$$

(see Figure 10, where one of these sets is red and the other green).

Let us transform (4) further:

$$\left| y - \sqrt{4 - (x + 1)^2} + \sqrt{3} \right| \left| y + \sqrt{4 - (x + 1)^2} - \sqrt{3} \right| [\dots] [\dots] = 0;$$

from this we get (3)*.

The ninth-grader P. Kriksunov of Kiev and some other readers who wrote us solutions of this problem noticed that the following more general problem can be solved in the same way: find the set of points $C$ such that in the triangle $ABC$ the ratio of the median $AD$ to the altitude $BF$ is equal to a given number $k$ (either of the two methods of solution described above will do).

M5. In a set $E$ consisting of $n$ elements, $m$ distinct subsets (different from $E$ itself) are singled out so that for every two elements of $E$ there is exactly one of the given subsets that contains both these elements.

Prove that $m \geq n$. In what cases is equality possible?

Solution

Judging by readers' letters, this problem is extremely hard but interesting. Strictly speaking, we are dealing here with two problems: 1) to prove that $m \geq n$, 2) in what cases is equality possible?

As for the first problem, it was solved completely only by $A$. Suslin of Leningrad. His proof rests on one of the basic theorems of linear algebra, which states that if there are more than $n$ vectors of $n$ dimensions, then they are linearly dependent.

For those who are familiar with these concepts it will be interesting to devise such a proof. As for the second problem, it has not been solved, and this is not surprising, since it will be shown below that it reduces to a well-known but unsolved mathematical problem.

For convenience of exposition some readers proposed other formulations of the problem. Here are two of them.

*) The equation $(x - a)^2 + (y - b)^2 = c^2$ defines a circle with centre at the point $(a; b)$ and radius $c$ (see, for example, I. M. Gelfand, E. G. Glagoleva, A. A. Kirillov, The Method of Coordinates, “Nauka”, 1968).

⟦folio 50⟧

Fig. 11.

a) Pupils of one school often gather in groups and go to eat ice cream. After such a visit they quarrel so much that no two of them eat ice cream together afterwards. By the end of the year it turned out that from then on they could go to the ice-cream cafe only singly. Prove that if the number of visits by that time was more than 1, then it is not less than the number of pupils in the school.

b) Let $n$ points be given. Through every two points exactly one line is drawn, and on each line there lie not more than $(n-1)$ points. It is required to prove that the number of lines is not less than $n$.

Are these problems equivalent to the original one?

In any case, in thinking about this problem it is convenient to imagine the elements as “points” and the subsets as “lines” passing through these points, and to make for oneself drawings of the type of our Figures 11 and 12. (One cannot, generally speaking, arrange for all the lines to be straight; as problem M36 shows, Figure 12 cannot be corrected so that the red line is also straight, so that problem b) is not equivalent to the original.)

Below we give the solution following the indications of the author of the problem himself, N. Bourbaki*), and for convenience we also rewrite the conditions of the problem.

Given $n$ distinct elements and a system of $m$ sets made up of these elements, where:

1) no set of our system contains all the elements at once;
2) every two of the given $n$ elements occur together in one of the sets of the system;
3) if two elements occur together in one of the sets, then they do not occur together in any of the other sets of the system.

We prove that $m \geq n$.

Let us give an example of such an arrangement of elements. Let $n=5$ and let the elements be $a, b, c, d, e$. Form the following system of sets from these elements:

$(a, b), (a, c, e,), (b, e), (b, c), (b, d), (a, d), (d, e), (c, d)$.

Obviously it satisfies conditions 1), 2), 3). Here $m=8$, and indeed $8 \geq 5$.

To make the proof more visual, we shall sometimes refer to this example.

Proof. Note that $n>2$ and that it is enough to prove the inequality $m \geq n$ for a system of sets containing not fewer than two elements.

1. The system consists of not fewer than two sets, for otherwise, by condition 2), this set would contain all the elements at once, which contradicts condition 1).

*) See N. Bourbaki, Theory of Sets, “Mir”, Moscow, 1965, p. 220.

⟦folio 51⟧

2. Each element enters not fewer than two sets of the system. If an element entered only one set, then by 2) that set would have to contain all $n$ elements, which contradicts 1).

3. One and the same element cannot enter all the sets of the system at once. Suppose some element, call it $x$, enters all the sets of the system. Then by condition 3) no two sets contain identical elements, except the element $x$. Consequently no two elements other than $x$ occur together in any of the sets, but this contradicts 2).

4. Let us associate with each element the number of sets of the system which it enters, that is, count how many times it is repeated in this system. In the example the number 3 is associated with the element $a$, the number 4 with the element $b$, and so on.

With each set of the system let us associate the number of elements it contains. In the example the number 2 is associated with the first set, 3 with the second, and so on.

The sum of all the numbers corresponding to the elements is equal to the sum of all the numbers corresponding to the sets. In the example $3+4+3+4=2+3+2+2+2+2+2+2=17$.

Indeed, if we count two elements as different when they enter different sets, then both sums are equal to the number of elements of all the sets of the system.

5. Notation. Take one of those elements to which the smallest number corresponds, that is, which enters the smallest number of sets of the system. In the example we can take either $a$, or $c$, or $e$; let us take $a$. Denote this element by $a_n$, and the number of sets which it enters by $k_n$. In the example $a_5=a$, $k_5=3$. By items 2 and 3 we have $2 \leqslant k_n < m$.

Denote the sets which $a_n$ enters, in some order, by $A_1$, $A_2$, ..., $A_{k_n}$, and the rest by $A_{k_n+1}$, ..., $A_m$. In the example $A_1=(a, b)$, $A_2=(a, c, e)$, $A_3=(a, d)$, $A_4=(b, e)$, ..., $A_8=(c, d)$.

Consider the first $k_n$ sets $A_1$, $A_2$, ..., $A_{k_n}$. Arguing as in item 3, we see that no two of them contain identical elements, except $\dot{a}_n$. Consequently we can take one element from each of these sets and denote them respectively by $a_1$, $a_2$, ..., $a_{k_n}$. Denote the remaining elements in some order by $a_{k_n+1}$, $a_{k_n+2}$, ..., $a_n$. In the example $a_1=b$, $a_2=c$, $a_3=d$, $a_4=e$; then $A_1=(a_1, a_5)$, $A_2=(a_2, a_4, a_5)$, $A_3=(a_3, a_5)$, $A_4=(a_1, a_4)$, $A_5=(a_1, a_2)$, $A_6=(a_1, a_3)$, $A_7=(a_3, a_4)$, $A_8=(a_2, a_3)$.

Now denote the numbers corresponding to the elements $a_1$, $a_2$, ..., $a_{k_n}$, ..., $a_{n-1}$, in the same order, by $k_1$, $k_2$, ..., $k_{n-1}$. Recall that the element $a_n$ corresponds to the number $k_n$, and it is the smallest of all the numbers $k_1$, $k_2$, ..., $k_{n-1}$, $k_n$.

Finally, denote the numbers corresponding to the sets $A_1$, $A_2$, ..., $A_m$, in the same order, by $s_1$, $s_2$, ..., $s_{k_n}$, ..., $s_m$.

Let us once more draw attention to how we numbered the elements and the sets.

First, $k_n$ is the smallest of the numbers $k_1, k_2, ..., k_{n-1}$.

Second, $k_n$ is the number of the last of the sets which the element $a_n$ enters, and thus the element $a_n$ does not enter the sets $A_{k_n+1}$, ..., $A_m$.

The set $A_i$ contains the element $a_i$ but does not contain the elements $a_j$ if $1 \leqslant i \leqslant k_n$, $1 \leqslant j \leqslant k_n$ and $i \neq j$. Besides, according to item 4, $k_1 + \dots + k_n = s_1 + \dots + s_m$.

⟦folio 52⟧

6. If an element $a_i$ does not belong to some set $A_j$, then $k_i \geqslant s_j$. Indeed, let the set $A_j$ not contain the element $a_i$ and consist of $s_j$ distinct elements. Then the element $a_i$ must occur together with each of these elements in some one of the remaining sets of the system. On the other hand, no two of these elements can occur together even once in these sets, since they have already occurred together in $A_j$. Consequently the number of sets which the element $a_i$ enters is not less than $s_j$.

7. Consider the first $k_n$ sets $A_1, A_2, \dots, A_{k_n}$ and the first $k_n$ elements $a_1, a_2, \dots, a_{k_n}$. They are chosen in such a way that each set $A_i$ contains the element $a_i$ with the same index but does not contain elements with other indices; then, according to item 6, $s_1 \leqslant k_2, s_2 \leqslant k_1$, if $k_n = 2$ and

$$\begin{align*}
s_1 &\leqslant k_2, \quad s_2 \leqslant k_1, \quad \dots, s_{k_n} \leqslant k_1, \\
s_1 &\leqslant k_{k_n}, \quad s_2 \leqslant k_{k_n}, \quad \dots, s_{k_n} \leqslant k_{k_n-1},
\end{align*}$$

if $k_n > 2$.

In the example $k_n = 3$ and

$$\begin{align*}
2 &= s_1 \leqslant k_2 = 3, \quad 3 &= s_2 \leqslant k_1 = 4, \quad 3 &= s_3 \leqslant k_1 = 4, \\
2 &= s_1 \leqslant k_3 = 4, \quad 3 &= s_2 \leqslant k_3 = 4, \quad 3 &= s_3 \leqslant k_2 = 3.
\end{align*}$$

8. Adding all the inequalities, we obtain

$$(k_n - 1)(s_1 + s_2 + \dots + s_{k_n}) \leqslant (k_n - 1)(k_1 + \dots + k_{k_n})$$

or

$$s_1 + s_2 + \dots + s_{k_n} \leqslant k_1 + \dots + k_{n}.$$

9. Now we can prove the inequality $m \geqslant n$ required in the problem. Suppose that $m < n$. Compare the two sums

$$S = (s_1 + s_2 + \dots + s_{k_n}) + s_{k_n+1} + \dots + s_m$$

and

$$K = (k_1 + k_2 + \dots + k_n) + k_{k_n+1} + \dots + k_n.$$

Note that we have renumbered the sets so that the element $a_n$ does not belong to the sets $A_{k_n+1}, \dots, A_m$; hence $s_{k_n+1} \leqslant k_n, \dots, s_m \leqslant k_n$ and all the more $s_{k_n+1} \leqslant k_{k_n+1}, \dots, s_m \leqslant k_m$, since $k_n$ is the smallest of all the numbers $k_i$. In that case, since $m < n$, we get: $k_{k_n+1} + \dots + k_n > s_{k_n+1} + \dots + s_m$, but then $S < K$, and this contradicts item 4.

The proof that $m \geqslant n$ is complete.

10. Let us try to find out in what cases equality is possible. If $m = n$, then from items 8, 9 and 4 it follows that:

$$k_1 + \dots + k_{k_n} + \dots + k_n = s_1 + \dots + s_{k_n} + \dots + s_n.$$

Obviously, for this it is necessary that the equality

$$k_1 + \dots + k_{k_n} = s_1 + \dots + s_{k_n}$$

hold and all the inequalities of item 8 turn into equalities. Since $k_n$ is the smallest of the numbers $k_i$, we have

$$s_{k_n+1} = \dots = s_n = k_{k_n+1} + \dots + k_n.$$

Next we consider two cases.

(a) $k_n = 2$. In this case, as is easy to see, the following system of sets is possible (Fig. 9): $(a_n, a_1), (a_n, a_2, a_3, \dots, a_{n-1}), (a_1, a_2), (a_1, a_3), \dots, (a_1, a_{n-1})$. For any $n$ it satisfies the conditions of the problem.

(b) $k_n > 2$. In this case we find that all the inequalities of item 7 must turn

⟦folio 53⟧

into equalities. Comparing all these equalities, we get that $s_1=s_2=\dots=s_{k_n}=k_1=k_2=\dots=k_{k_n}$.

And, as in case (a): $s_{k_n+1}=\dots=s_n=k_{k_n+1}=\dots=k_{n-1}=k_n$.
Obviously one of the numbers $s_1, s_2, \dots, s_{k_n}$ is not greater than one of the numbers $k_{k_n+1},\dots,k_{n-1}$ and, consequently, $s_1=s_2=\dots=s_n=k_1=k_2=\dots=k_n=l>2$.

As a result we find that in this case the following condition holds:

4) each set contains exactly $l$ distinct elements and each element enters exactly $l$ distinct sets.

For this it is necessary that $n=l(l-1)+1$. Indeed, consider some element $x$. It must enter exactly $l$ sets, and consequently all these sets contain all $n$ elements, since $x$ must occur together with all the elements. Besides, they cannot contain identical elements, since they all contain the element $x$. From this we obtain the required equality.

For $l=3$, that is, $n=7$, it is easy to construct the required system of sets (Fig. 10). But the question for which $n$ of the form $l^2-l+1$ there exists on a set of $n$ elements a system of subsets satisfying conditions 1), 2), 3) and 4) turns out to be very difficult.

Such a system has a special name: a finite projective plane of order $l-1$. (Figure 12 shows the projective plane of order 2, consisting of 7 points and 7 lines.) It is easy to prove that every finite projective plane has also the following property, “dual” to property 2):

5) Any two sets of our system have a common element (obviously, only one); in other words, any two lines meet in one point.

Let us show how to construct a finite projective plane of order $p$ (with $n=p^2-p+1$), where $p$ is a prime number. For this one must use the “numbers” of $p$-arithmetic (see the article “Congruences modulo n and the arithmetic of residues”, “Kvant” No. 5, pp. 27—33), the arithmetic of residues modulo $p$. In such an arithmetic, if $p$ is prime, one can divide any “number” by any other that is different from zero. Call a point a triple of “numbers” $(x_1, x_2, x_3)$ considered up to proportionality (that is, the triples $(x_1, x_2, x_3)$ and $(kx_1, kx_2, kx_3)$ determine the same point). Let us agree not to count the triple $(0, 0, 0)$ as a point.

A line is given by a triple of numbers $(a_1, a_2, a_3)$ (other than the triple $(0, 0, 0)$) considered up to proportionality. The point $(x_1, x_2, x_3)$ belongs to the line $(a_1, a_2, a_3)$ if and only if $a_1x_1+a_2x_2+a_3x_3=0$.

Check that for lines and points defined in this way all the conditions 1)—5) are satisfied. Make sure that for $p=2$ one obtains precisely that example of a projective plane of order 2 which is shown in Figure 12.

In the same way one can prove that there exists a projective plane of order $p^k$, where $p$ is prime and $k$ is any natural number. It has been proved that projective planes of order $N$ do not exist for infinitely many $N$ (in particular, for $N=6$, $N=14$). But already for $N=10$ it is not known whether a projective plane of order $N$ exists or not: no computing machine can simply go through all the possible combinations.

On the theory of finite projective planes and the combinatorial problems connected with them one can read in the book by H. J. Ryser, Combinatorial Mathematics (“Mir”, 1966, series “Library of the collection ‘Matematika’”).

A. Toom, Zh. Rabbot, V. Gutenmacher
