---
id: 2025-7-resheniya-zadach-m2834-m2841-f2841-f2844-7fbf604a
issue: kvant_2025_7
year: 2025
number: "7"
title: Solutions to problems M2834—M2841; F2841—F2844
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 29
page_last: 38
page_labels: 27, 28, 29, 30, 31, 32, 33, 34, 36
lang: en
source: kvant_digital
extraction: vision
content_sha256: d5641fc0f0728f34fc727fe288fcafb0a2c24d94706f438fd47030573d38d6e1
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/07/articles/06_resheniya-zadach-m2834-m2841-f2841-f2844-7fbf604a.md
source_content_sha256: 3b08b22751709b897534b76d1c650a6fad163d5b8ebc08ed77a0792b1a1d19d2
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 27⟧

Solutions to problems M2834-M2841, F2841-F2844

M2834. Call a set of numbers lucky if it cannot be split into two nonempty groups such that the product of the sum of the numbers in one group and the sum of the numbers in the other is positive. The teacher wrote several integers on the board. Prove that the children can write one more integer next to the existing ones so that the resulting set is lucky.

Let the sum of all the numbers written by the teacher be $S$; then it is enough for the children to add the number $-S$. Indeed, after this the sum of all the numbers is zero, and so when they are split into two groups the sums in the groups will be opposite numbers. Hence their product will be nonpositive.

A. Kuznetsov

⟦folio 28⟧

---
running_head:
folio:
---

M2835. In each cell of a $2 \times 200$ board lies a one-ruble coin. Dasha and Sonya play, taking turns; Dasha begins. In one move one may choose any coin and move it: Dasha moves a coin to a cell adjacent diagonally, Sonya to a cell adjacent by a side. If two coins end up in one cell, one of them is removed from the board and goes to Sonya. Sonya may stop the game at any moment and take all the coins she has received. What is the largest win she can obtain, however Dasha plays?

Answer: 300.
First we give a strategy for Sonya. As long as she has not received more than 299 coins, at least 101 coins remain on the board before her move. Split the board into 100 squares $2 \times 2$. It follows that some two coins lie in the same square $2 \times 2$. If these two coins are adjacent by a side, Sonya moves one onto the other and receives one more coin. If the coins stand diagonally, Sonya moves one of them into the column of the other (here and below a column has length 2, a row has length 200). Now, whatever move Dasha makes, these two coins will still be adjacent by a side (or one of them will be removed and go to Sonya), so with her next move Sonya can receive one more coin. Thus Sonya can always increase her win while it is less than 300. Now we show how to play for Dasha so that Sonya does not receive more than 300 coins. Number the columns with the numbers from 1 to 200 in order, choose one coin in each odd column and mentally colour them red. It is enough for Dasha to ensure that the red coins always remain on the board. For this, in turn, it is enough that two red coins never land in one cell, because when a red and a non-red coin land in one cell, we may consider that the non-red one is removed from the board.
Call an arrangement of the coins on the board stable if one red coin lies in each of the columns 1, 3, 5, ..., 197, and one more is located in one of the last two columns 199, 200. It is easy to see that after

any move from a stable position, two red coins do not end up in one cell. Dasha will play so that after each of her moves the position is stable. If after Sonya's move the position remained stable, Dasha moves the coin between the last two columns; she will do the same with her first move. If after Sonya's move the position has ceased to be stable, then Sonya has moved one of the red coins from some column $x$ to a neighbouring column. Then with her move Dasha returns it to column $x$. Thus, playing by the stated strategy, Dasha keeps all 100 red coins on the board.

A. Kuznetsov

M2836. The altitudes BD and CE of the acute triangle ABC meet at the point H (fig. 1), the altitudes of the triangle

Fig. 1

ADE meet at the point F, the point M is the midpoint of the side BC. Prove that BH + CH $\geq 2FM$.

Reflect H in AB; we obtain a point $C'$ lying on the line CH and such that E is the midpoint of $HC'$ and $BC' = BH$ (fig. 2).

⟦folio 29⟧

---
running_head:
folio:
---

Similarly, let $B'$ be the point symmetric to $H$ in $AC$, so that $D$ is the midpoint of $HB'$ and $CB' = CH$.
Since $DF \perp AB$, we have $DF \parallel CE$. Similarly, $EF \parallel BD$. Hence $HEFD$ is a parallelogram. In the triangle $HC'B'$ the points $E$ and $D$ are midpoints of sides. Mark also the midpoint $F'$ of the side $B'C'$; then $HEF'D$ is a parallelogram. It follows that $F'$ coincides with $F$, that is, $F$ is the midpoint of $B'C'$. Since $M$ and $F$ are the midpoints of $BC$ and $B'C'$, we have the vector equality $\overrightarrow{MF} = \frac{1}{2}\left(\overrightarrow{BC'} + \overrightarrow{CB'}\right)$.
(This «vector midline theorem» can be proved by adding the equalities
$$\overrightarrow{MF} = \overrightarrow{MB} + \overrightarrow{BC'} + \overrightarrow{C'F},
\overrightarrow{MF} = \overrightarrow{MC} + \overrightarrow{CB'} + \overrightarrow{B'F}$$
and using the fact that
$$\overrightarrow{MB} + \overrightarrow{MC} = \vec{0}, \overrightarrow{C'F} + \overrightarrow{B'F} = \vec{0}.$$
Now the required inequality follows easily from the triangle inequality $(|\vec{a} + \vec{b}| \leq |\vec{a}| + |\vec{b}|)$: we have
$$MF \leq \frac{1}{2}\left(BC' + CB'\right) = \frac{1}{2}\left(BH + CH\right).
$$
End of the solution.
In conclusion we note that there are other solutions, found by several schoolchildren at the regional stage of the All-Russian Olympiad. It is based on applying Ptolemy's inequality to the points $M, D, E, F$.
A. Kuznetsov
M2837. On the graph of the function $y = x^2$ 1000 distinct points were marked, whose abscissas are integers from the segment [0; 100000]. Prove that one can choose six distinct marked points $A, B, C, A', B', C'$ such that the areas of the triangles $ABC$ and $A'B'C'$ are equal.
We prove a lemma.
Lemma. Let six points $A, B, C, A', B', C'$ lie on a parabola and let their abscissas be $a, b, c, a', b', c'$ respectively. Let $a' - a = b' - b = c' - c$. Then $S_{ABC} = S_{A'B'C'}$.
Proof. Without loss of generality we assume that $a < b < c$. Let $A_1, B_1, C_1$ be the projections of the points $A, B, C$ onto the axis $Ox$
(see the figure). Then $S_{ABC}$ is expressed through the areas of right trapezoids:
$$S_{ABC} = S_{ACC_1A_1} - S_{ABB_1A_1} - S_{BCC_1B_1}.$$
By the formula for the area of a trapezoid,
$$S_{ACC_1A_1} = \frac{(AA_1 + CC_1) \cdot A_1C_1}{2} = \frac{(a^2 + c^2)(c - a)}{2}.$$
We express the areas of the other trapezoids similarly, and after transformation we obtain
$$S_{ABC} = \frac{a^2c - ac^2 + c^2b - b^2c + b^2a - ba^2}{2} = \frac{(c - a)(c - b)(b - a)}{2}.$$
We obtain the same expression for $S_{A'B'C'}$, since $c' - a' = c - a, c' - b' = c - b, b' - a' = b - a$. The lemma is proved.
Note that the lemma can also be proved differently, using the parallelism of opposite links in the closed broken line $AB'CA'BC'$, or by using the so-called parabolic rotation (see, for example, the article «What kinds of rotations there are» in «Kvant» No. 2 for 2017).
Let us return to the problem.
Put $k = 1000, l = 100000$. Order the abscissas of the marked points increasingly: $0 \leq x_1 < x_2 < \dots < x_k \leq l$. Consider the $k - 1$ segments $[x_1; x_2], [x_2; x_3], \dots, [x_{k-1}; x_k]$. If among them there are 5 segments of equal length, then we can find 6 distinct marked points satisfying the conditions of the lemma, and so the claim of the problem will be proved. Indeed, number these 5 equal segments in increasing order of the abscissas of their left ends. Then as the projections of the points $A, B, C$ take the left ends of the 1st, 3rd and 5th segments, and as

⟦folio 30⟧

---
running_head:
folio:
---

the projections of $A', B', C'$ take the right ends of the same segments. It is easy to see that the points $A, B, C, A', B', C'$ chosen in this way are distinct.
Suppose now that among the $k - 1 = 999$ segments $[x_1; x_2], [x_2; x_3], \dots, [x_{k-1}; x_k]$ there are no five segments of equal length. Then for each $i$ among these segments there are at most four segments of length $i$. Consequently, the total length of these segments is not less than
$$4 \cdot 1 + 4 \cdot 2 + \dots + 4 \cdot 249 + 3 \cdot 250 =$$
$$= 125250 > l = 100000.$$
We have obtained a contradiction, which completes the solution.
Note that if the requirement that the points be distinct is removed from the statement, the solution can be simplified: it is enough to learn to choose 4 marked points
$A, B, A', B',$ whose abscissas $a, b, a', b'$ satisfy the equality $b - a = b' - a'$; in that case $AB' \parallel A'B$ or, equivalently,
$S_{ABA'} = S_{B'BA'}$.
P. Kozhevnikov, A. Tereshin
M2838. Jugs of juice, not necessarily of the same size, stand in a circle.
From any jug one is allowed to pour any part of the juice (possibly
none or all of it) into the neighbouring jug
to the right, so that it does not overflow
and the sweetness of the mixture in it becomes equal to 10%.
It is known that at the initial moment such a pouring could be done from
any jug. Prove that one can
make, in some order, several
such pourings (no more than one from
each jug) so that the sweetness
of the mixture in all nonempty jugs becomes
equal to 10%.
Note that when two juices are mixed
one gets some intermediate sweetness
between the sweetnesses of these juices. The following terminology will be convenient.
Call a jug normal if it is
empty or the sweetness in it is equal to 10%,
sour if the sweetness in it is less than 10%,
and sweet if it is greater. We mentally pour
all the juice into a vat and similarly will consider
that our vat is of one of three types: normal,
sour or sweet. We give
two possible solutions.
First solution. If some jug is
normal, then pouring from it will not
change the type of the jug to the right. So the jug to the right
is also normal, and so on.
Then all the jugs are normal and no pourings
are required.
Otherwise we have alternation of sour and sweet
jugs (in particular, the total number of jugs is
even). Split the jugs
into pairs of neighbours so that in each pair
the left jug is sour and the right one is
sweet. By pouring in each pair
make the sweet jug normal (such pourings are possible by hypothesis).
It turns out that the right jug in each
pair has become normal, and the left one has remained
sour or has become normal (empty).
We see that the whole vat is sour
or normal, and it is normal if and only if after
these pourings all the left jugs in
the pairs have become empty, and in that case we have
carried out the needed pourings. But if we
had split into pairs differently (so that in
each pair the left jug was sweet
and the right one sour), then similarly we would
have concluded that the vat is sweet or normal. Consequently, the vat
is in fact normal, and the pourings in the pairs indicated earlier
(from the sour jug into the sweet one) suit us.
Second solution. Number the jugs
around the circle so that initially the 1st can be
made normal with the help of the 2nd,
the 2nd with the help of the 3rd, …, the $n$th with the help of the 1st.
Then make the 1st jug normal with
the help of the 2nd. In the 2nd jug the sweetness
remained the same, only the juice may have become
less, so it can still be made
normal with the help of the 3rd jug.
Do it. Similarly make
all the jugs normal except the $n$th. We prove that
the $n$th jug has become normal, that is, we have
achieved what is required.
If the vat is sweet, then the $n$th jug has also become
sweet, but then it was sweet before (since
some juice was merely poured out of
it).

⟦folio 31⟧

---
running_head:
folio:
---

Repeating the reasoning, starting the process from another jug, we find that all the jugs were sweet. But then not a single pouring could have been carried out. We obtain the analogous situation if the vat is sour. Consequently, the vat is normal. But then after our pourings the $n$th jug has become normal, which is what we wanted to prove.

A. Shapovalov

M2839. A natural number $k$ is given. In a country whose currency is the mugrik, there circulate only banknotes of two integer denominations. Both the buyer and the seller have plenty of both kinds of banknotes, but in each payment they may use together no more than $k$ banknotes (including change). It is known that one can make a payment of any integer sum from 1 to $n$ mugriks. What is the largest possible value of $n$?

Answer: $n = k(k+1)$.
Let banknotes of denominations $P$ and $Q$ be used. Call an integer admissible if it can be represented in the form $aP + bQ$, where $a$ and $b$ are integers satisfying the condition $|a| + |b| \leq k$. Note that 0 is an admissible number, and also that the numbers $t$ and $-t$ are admissible or inadmissible simultaneously (from a representation of a number one can obtain a representation of the opposite number by replacing the numbers $a$ and $b$ by their opposites). It is clear that the payments we can make (in accordance with the conditions of the problem) are exactly the positive admissible numbers.

Estimate. The number of admissible numbers is obviously not greater than the number of pairs of integers $(a,b)$ with the condition $|a| + |b| \leq k$. The number of such pairs is easy to count: for $a = 0$ there are $2k+1$ suitable values of $b$, for $a = \pm 1$ there are $2k-1$ suitable values of $b$, ..., for $a = \pm k$ there is one suitable value of $b$; in total

$$
(2k+1) + 2((2k-1) + (2k-3) + \dots + 1) = 2k(k+1) + 1.
$$

Hence the number of positive admissible numbers does not exceed

$$
\frac{(2k(k+1)+1)-1}{2} = k(k+1)
$$

(here we took into account that all admissible numbers except zero split into pairs of opposites).

Example. We use banknotes of $P = k$ and $Q = k+1$ mugriks. We prove that in this case the following claim holds: there are $2k(k+1)+1$ admissible numbers; these are exactly all the integers from the segment $[-k(k+1); k(k+1)]$.

First we prove that there are exactly $2k(k+1)+1$ admissible numbers. In view of the reasoning above, this is equivalent to the fact that all representations of the form $ak+b(k+1)$, where $|a|+|b| \leq k$, give different sums. Suppose a coincidence were found:

$$
ak+b(k+1) = ck+d(k+1),
$$

where the integers $a, b, c, d$ are such that $|a|+|b| \leq k$ and $|c|+|d| \leq k$. Then

$$
(a-c)k = (d-b)(k+1).
$$

Then, since the numbers $k$ and $k+1$ are coprime, $(a-c)$ is divisible by $k+1$, and $(d-b)$ by $k$. If the pairs $(a,b)$ and $(c,d)$ are different, then at least one of the differences $(a-c), (d-b)$ is not equal to 0, but then the other difference is not equal to 0 either. Consequently,

$$
k+1 \leq |a-c| \leq |a|+|c|, k \leq |d-b| \leq |d|+|b|,
$$

whence after addition we obtain

$$
2k+1 \leq |a|+|c|+|b|+|d| = \left(|a|+|b|\right) + \left(|c|+|d|\right) \leq 2k.
$$

A contradiction.

So we have exactly $2k(k+1)+1$ admissible numbers (and all of them are obviously integers). But note that the largest admissible number is $k(k+1)$ (obtained for $a=0, b=k$). Similarly, the smallest admissible number is $-k(k+1)$. Thus the claim we need is proved.

A. Shapovalov

M2840. The altitudes $AA_1, BB_1, CC_1$ of the acute triangle ABC meet at the point $H$ (fig. 1). The bisectors of the angles B and C of the triangle BHC meet the

⟦folio 32⟧

---
running_head:
folio:
---

segments CH and BH at the points X and Y respectively. Denote the measure of the angle XA₁Y by α. Define β and γ similarly. Find the value of the sum α + β + γ.

Answer: 270°.
Denote the points of intersection of the bisectors of the angles ABH and ACH with the segment AH by P and Q respectively. We prove that
$$\angle PC_1H = \angle AB_1Q = 90^\circ - \angle QB_1H.$$ (1)
The solution of the problem will follow from this: the sum in the statement splits into three pairs of angles with sum 90° (fig. 2), so the required sum will be equal to 270°.

So let us prove (1). Since $\angle ABH = \angle ACH$, also $\angle ABP = \angle HCQ$ (fig. 3), therefore
$$\angle BPA_1 = \angle ABP + \angle BAP = \angle HCQ + \angle BCH = \angle BCQ.$$
Consequently, the right triangles BPA₁ and QCA₁ are similar by two angles, therefore
$$\frac{BA_1}{PA_1} = \frac{QA_1}{A_1C} \Leftrightarrow BA_1 \cdot A_1C = PA_1 \cdot QA_1.$$ (2)
As is known, the triangles A₁BC₁ and A₁B₁C are similar to the triangle ABC, and consequently similar to each other.
Hence
$$\frac{BA_1}{A_1C} = \frac{B_1A_1}{A_1C} \Leftrightarrow BA_1 \cdot A_1C = B_1A_1 \cdot A_1C.$$ (3)
From the equalities (2) and (3) it follows that
$$PA_1 \cdot QA_1 = B_1A_1 \cdot A_1C \Leftrightarrow \frac{PA_1}{A_1C} = \frac{B_1A_1}{QA_1}.$$
Let us use one more known fact: the altitude AA₁ is the bisector of the angle B₁A₁C₁. Then $\angle C_1A_1P = \angle B_1A_1Q$, so the triangles PC₁A₁ and B₁QA₁ are similar by an angle and the ratio of the adjacent sides, whence $\angle A_1C_1P = \angle A_1QB_1$.
Further,
$$\angle PC_1H = \angle A_1C_1P - \angle A_1C_1C = \angle A_1QB_1 - \angle A_1AC = \angle AB_1Q,$$
which completes the solution.
Note that there are many ways to prove the key equality (1). We give an outline of one more way, in which auxiliary circles are used.
Let BP and CQ meet at the point T (fig. 4). It is easy to see that $\angle BTC = 90^\circ$, so T lies on the circle BCB₁C₁ (constructed on BC as on a diameter).

⟦folio 33⟧

---
running_head:
folio:
---

Since $\angle BTC_1 = \angle BCC_1 = \angle BAA_1$, the points $A, T, P, C_1$ lie on one circle. Similarly, the points $A, T, Q, B_1$ lie on one circle. Then (1) follows from a simple angle count.
A. Dolednok
M2841*. Petya colours each cell of a $2m \times 2n$ board black or white so that the cells of each colour form a polygon. Then Vasya cuts the board into dominoes (rectangles of two cells). Petya strives to get as many two-coloured dominoes as possible, and Vasya to get as few as possible. What is the largest number of two-coloured dominoes Petya can guarantee, however Vasya acts?

Answer: $(m - 1)(n - 1) + 1$.
1) We show that however Petya colours the board, Vasya can cut it so as to get at most $(m - 1)(n - 1) + 1$ two-coloured dominoes.
Let Vasya first cut the board into a border of width 1 and $(m - 1)(n - 1)$ squares $2 \times 2$. None of these squares $2 \times 2$ can be coloured in a chessboard pattern, since otherwise, say, the black cells would not form a polygon. So Vasya can cut each of these squares $2 \times 2$ into two dominoes, at least one of which is one-coloured.
Next, we show that the border can be split into dominoes among which there is at most one two-coloured. We prove that the black and the white cells of the border form connected sets. Suppose this is not so, and on the border there are, say, two black cells $A$ and $B$ such that one cannot get from $A$ to $B$ along the border (passing into cells adjacent by a side), moving only along black cells. But on the original board there is a path of black cells between $A$ and $B$. This path divides the board into two parts, each of which contains at least one white cell (they can be found even on the border). But then there cannot be a path of white cells between these white cells, and consequently the white cells do not form a polygon, a contradiction.
From the proved claim it follows that Vasya can cut the border into dominoes among which there is at most one two-coloured. (Indeed, let Vasya make the first cut between cells of different colours, and then the cutting of the border is restored uniquely.)
Thus in all Vasya will get at most $(m - 1)(n - 1) + 1$ two-coloured dominoes.
2) Now we show how Petya can colour the board so as to guarantee $(m - 1)(n - 1) + 1$ two-coloured dominoes.
On the border let Petya colour black all the bottom cells except the leftmost one. Mentally remove the border. On the remaining board $2(m - 1) \times 2(n - 1)$ let Petya colour black entirely all the columns with numbers of the form $4k + 2$, and in all the columns with odd numbers colour the cells 1, 3, ..., $2m - 3$ (counting from the top). The remaining cells Petya colours white. The figure shows the resulting colouring for boards $8 \times 10$ and $8 \times 12$. Obviously the black and white cells form polygons. Next put into the cells «weights» $\pm 1$ in chessboard order, so that the weight 1 stands in the upper left corner cell. Then the sum of the weights in

⟦folio 34⟧

---
running_head:
folio:
---

all black cells is equal to $(m-1)(n-1)+1$ (indeed, the sum on the black cells of the border is 1, while in the remaining board $2(m-1)\times 2(n-1)$ in the columns with numbers of the form $4k+2$ the sum will be 0, and in each column with an odd number the sum will be $m-1$). Since the sum of the weights in each domino is zero, under any cutting at least $(m-1)(n-1)+1$ black cells end up in a domino with a white cell, which is what we wanted to establish.
A. Gribalko

F2841. A wedge stands on a rough horizontal plane (fig. 1). A puck is placed on the rough inclined plane of the wedge and given an initial velocity. The puck moves along the stationary wedge. Part of the dependence of the puck's speed on time is shown in figure 2. Assume that the motion of the puck before and after stopping takes place along one and the same straight line. The mass of the puck is $m=0,2$ kg, the mass of the wedge is $M=2m$. The acceleration of free fall is $g=10\text{ m/s}^2$.

Fig. 1

Fig. 2

1) Find sin $\alpha$, where $\alpha$ is the angle that the inclined plane of the wedge makes with the horizontal.
2) Find the modulus $F_{\text{fr}}$ of the greatest friction force with which the horizontal plane acts on the wedge during the motion of the puck along the wedge for $0<t<0,3$ s.
3) For what values of the coefficient $\mu$ of sliding friction of the wedge on the horizontal plane will the wedge be at rest for $0<t<0,3$ s?

1) From the graph in figure 2 the modulus of the acceleration on the way down
$a_1=g(\sin \alpha+\mu\cos \alpha)=8\text{ m/s}^2,$
the modulus of the acceleration on the way up
$a_2=g(\sin \alpha-\mu\cos \alpha)=4\text{ m/s}^2.$
Then
$\sin \alpha=\frac{a_1+a_2}{2g}=0,6,$ $\cos \alpha=0,8.$
2) For a system of bodies interacting according to Newton's third law, the sum of the products of masses and accelerations is equal to the sum of the external forces acting on the system. During the motion of the puck along the wedge
$m\vec{a}=m\vec{g}+2m\vec{g}+\vec{N}+\vec{F}_{\text{fr}}.$ (*)
Passing to projections of forces and acceleration on the horizontal direction:
$F_{\text{fr}}=ma\cos \alpha.$
The greatest friction force of the horizontal plane on the wedge in the indicated period of motion is
$F_{\text{fr1}}=ma_1\cos \alpha=1,28\text{ N}.$
3) To answer the third question we find the force $\vec{N}$ of the normal reaction. In projections of forces and acceleration on the vertical direction from equation (*) we obtain
$-ma\sin \alpha=-mg-2mg+N,$
whence
$N=3mg-ma\sin \alpha.$
Then the sought coefficient of friction
$\mu \geq \frac{F_{\text{fr1}}}{N_1}=\frac{ma_1\cos \alpha}{3mg-ma_1\sin \alpha}=\frac{a_1\cos \alpha}{3g-a_1\sin \alpha}\approx 0,25.$
V. Plis

F2842. A plate cut from a uniform sheet of metal in the form of an equilateral triangle ABC (fig. 1) was placed on a smooth horizontal plane and pushed. The plate began to move. At the moment $t=0$ it turned out that the velocity of the point A is directed along the side

⟦folio 36⟧

---
running_head:
folio:
---

from the Sun as the Earth, and the minimal temperature is $T_{\text{min}} = T_0$. When
this group moves away from the Sun to the maximal distance, then the maximal
temperature $T_{\text{max}}$ of some of the cubes
becomes equal to $T_0$. What are the temperatures $T_0$ and $T_{\text{max}}$? With what period does this group of cubes revolve about the Sun? One small copper ball with the same black surface has «got mixed into» the group of cubes. What is its temperature? (Find the numerical values of the physical quantities needed for the solution yourself.)

Absolute blackness of a surface means that light is completely absorbed by the surface on which it falls. It is known that bodies heated to temperature $T$ radiate into the surrounding space a power proportional to their total surface area and to their temperature to the 4th power: $W = \sigma T^4$. The coefficient of proportionality is the Stefan-Boltzmann constant $\sigma = 5,67 \cdot 10^{-8} \text{ W}/(\text{m}^2 \cdot \text{K}^4)$. The Sun shines in all directions, and at a distance from the Sun of 150 million km (the distance from the Earth to the Sun) each square metre of surface perpendicular to the rays receives a power (the solar constant) $E = 1370 \text{ W}/\text{m}^2$.

At a steady value of the temperature of a cube with edge $a$, the power absorbed by it is equal to the power which this cube loses by radiation. Depending on the orientation of the cube relative to the Sun's rays, the area of the surface on which the solar rays fall can be minimal, $S_{\text{min}} = a^2$, or maximal, $S_{\text{max}} = 1,5a^2$. In the second case the longest diagonal of the cube is parallel to the Sun's rays (see the figure). The illuminated figure in projection onto a plane surface perpendicular

to the Sun's rays is a regular hexagon in which the distance between sides parallel to each other is $a\sqrt{2}$. From this the area of such a hexagon is easily computed. Thus the cubes absorb different powers, while the areas of their surfaces from which energy is lost are the same and equal to $6a^2$. According to the condition the cubes are copper, that is, they conduct heat well, and are small, and this allows us to consider that the temperature over the whole surface of each cube is the same. Since at the maximal distance from the Sun the maximal temperature of the cubes is greater than the minimal by a factor $(1,5)^{1/4}$, the distance from the cubes to the Sun is (1,5)^{1/2} times greater than the minimal distance, that is, the major axis of the ellipse of the trajectory of the group around the Sun is greater than twice the distance from the Earth to the Sun by a factor $1 + (1,5)^{1/2}$. According to Kepler's third law, the ratio of the squares of the periods of revolution of planets around the Sun is equal to the ratio of the cubes of the major axes of their ellipses. In our case the period of revolution of the cubes around the Sun is greater than one year by a factor of about 1,193 and amounts to approximately 435,8 Earth days.

Since for the ball the ratio of the area from which thermal radiation takes place is 4 times greater than the area on which absorption of sunlight takes place, its temperature is equal to the maximal temperature of the cubes for the corresponding distance.

So,

$$T_0 = T_{\text{min}} \approx 251,9 \text{ K},$$
$$T_{\text{max}} = T_0 \cdot (1,5)^{1/4} \approx 278,8 \text{ K};$$

the period of revolution of the cubes around the Sun is 435,8 Earth days; the temperature of the copper ball is equal to the maximal temperature of the cube.

S. Varlamov
