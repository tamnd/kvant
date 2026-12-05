---
id: 2025-1-resheniya-zadach-m2810-m2817-f2817-f2820-dca9d402
issue: kvant_2025_1
year: 2025
number: "1"
title: Solutions to Problems M2810—M2817; F2817—F2820
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 25
page_last: 34
page_labels: 24, 25, 27, 28, 30, 31, 32
lang: en
source: kvant_digital
extraction: vision
content_sha256: 615fa85945e41033724f746ee187a354cc43fd813360d3ab62f96371daf1952e
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/01/articles/07_resheniya-zadach-m2810-m2817-f2817-f2820-dca9d402.md
source_content_sha256: 57a5772499d92f4cb5a3365fdf933bdccb392d7ca115c64a64b8592dbd2a349e
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

Solutions to Problems M2810 – M2817, F2817–F2820

M2810. Given a natural number $n \geq 2$. In how many ways can the cells of an $n \times n$ square be coloured in four colours so that any two cells having a common side or vertex are coloured in different colours?

Answer: $3 \cdot 2^{n+2} - 24$.

Case 1. Only cells of two colours occur in the first row, say (without loss of generality) 1 and 2. Then colours 3 and 4 must alternate in the second row, colours 1 and 2 again alternate in the third row, and so on. All the colourings described are valid. To specify such a colouring uniquely, we choose one of the 6 possible pairs of colours that will occur in the first row (thereby the pair of colours for every row is determined), and in each row we choose one of the two possible orders of alternation of the colours. In all, $6 \cdot 2^n = 3 \cdot 2^{n+1}$ ways.

Case 2. Suppose that there are at least 3 different colours in the first row, say (without loss of generality) 1, 2, 3. Let colour 3 occur for the first time later than colours 1 and 2 (counting from the left). Consider the first such moment. Then the two cells to the left of it are coloured in different colours. Thus we have found three consecutive cells coloured in different colours: without loss of generality 1, 2, 3 – exactly in this order (Fig. 1). Therefore in the next row under the cell of colour 2 only a cell of colour 4 can stand, so to the right of it stands a cell of colour 1, and to the left a cell of colour 3. Then in the third row in

⟦folio 24⟧

---
running_head:
folio:
---

these same three positions there are cells of colours 1, 2, 3 (exactly in this order). In this way three consecutive columns are filled uniquely. Further, moving from these three columns to the left and to the right, we understand that the first and third rows are restored in the same way from the second. So we have proved that under our assumption the first and third rows are coloured identically. Similarly one shows that all rows with even numbers are coloured identically and all rows with odd numbers are coloured identically. Then it suffices to colour the first two rows correctly (that is, observing the conditions), and so that in the first row (and then in the second too) cells of at least 3 colours occur. Let us first count how many ways there are in all to colour two rows correctly in 4 colours. First colour the first column of two cells – this can be done in 12 ways, and then for each following column the set of two colours of its cells is determined uniquely, and this column can be coloured in 2 ways. In all $12 \cdot 2^{n-1} = 3 \cdot 2^{n+1}$ ways. We subtract the number of "superfluous" ways – those in which in at least one of the rows (in fact in both) exactly 2 different colours occur; there are $6 \cdot 2^2 = 24$ such ways (the count is analogous to case 1). In all, in the second case we get $3 \cdot 2^{n+1} - 24$ ways. Summing the ways from the first and second cases, we get $2 \cdot 3 \cdot 2^{n+1} - 24 = 3 \cdot 2^{n+2} - 24$ ways.

I. Efremov

M2811. A sequence of natural numbers $a_1, a_2, \dots, a_{100}$ is such that $a_1 = 1$ and for each $n = 1, 2, \dots, 100$ the number ($a_1 + a_2 + \dots + a_n$) ($\frac{1}{a_1} + \frac{1}{a_2} + \dots + \frac{1}{a_n}$) is an integer. What is the largest value that $a_{100}$ can take?

Answer: $2^{98}$.

Example: $a_1 = 1, a_2 = 1, a_3 = 2, a_4 = 2^2, a_5 = 2^3, \dots, a_{100} = 2^{98}$.

Estimate. We shall prove that $a_i$ is a divisor of $s_{i-1} = a_1 + \dots + a_{i-1}$ for all $i$. This will be sufficient. Indeed, then by induction on $i$ we prove the pair of estimates $s_{i-1} \leq 2^{i-2}, a_i \leq 2^{i-2}$ for $i \geq 2$. The step $i \rightarrow i+1$ is obtained as follows:

$s_i \leq s_{i-1} + a_i \leq s_{i-1} + s_{i-1} \leq 2^{i-2} + 2^{i-2} = 2^{i-1}; a_{i+1} \leq s_i \leq 2^{i-1}$.

So let us prove it.

By the condition, the numbers

$$l = \left(a_1 + \dots + a_i\right)\left(\frac{1}{a_1} + \dots + \frac{1}{a_i}\right)$$

and

$$k = \left(a_1 + \dots + a_{i-1}\right)\left(\frac{1}{a_1} + \dots + \frac{1}{a_{i-1}}\right)$$

are integers. Then the number

$$l - k - 1 = a_i\left(\frac{1}{a_1} + \dots + \frac{1}{a_{i-1}}\right) + \left(a_1 + \dots + a_{i-1}\right)\frac{1}{a_i}$$

is an integer too. Consider the two summands on the right-hand side of this equality:

$$\alpha = a_i\left(\frac{1}{a_1} + \dots + \frac{1}{a_{i-1}}\right) \text{ and } \beta = \left(a_1 + \dots + a_{i-1}\right)\frac{1}{a_i}.$$

The numbers $\alpha$ and $\beta$ are rational, and the sum $\alpha + \beta$ is an integer. Hence the fractions $\alpha$ and $\beta$ have equal (natural) denominators in lowest terms. Moreover, if these denominators were greater than 1, the product $\alpha \beta$ would not be an integer, but we have $\alpha \beta = k$, an integer. Hence the denominators in lowest terms of the fractions $\alpha$ and $\beta$ are equal to 1, that is, $\alpha$ and $\beta$ are integers. But this completes the solution, since we needed to show that $\beta = \left(a_1 + \dots + a_{i-1}\right)\frac{1}{a_i} - \text{ is an integer}.$

M. Turevsky

M2812. On the coordinate plane, in some points with integer coordinates there lies a pebble each (the number of pebbles is finite). The following move is allowed: choose a pair of pebbles, take some vector $\vec{a}$ with integer coordinates, and shift one of the chosen pebbles by the vector $\vec{a}$ and the other by the opposite vector $\vec{-a}$; it is forbidden that more than one pebble end up in one point. Is it always

⟦folio 25⟧

---
running_head:
folio:
---

possible to achieve in several moves a situation in which all the pebbles lie on one line?

Answer: always.
Let $(x_1, y_1), (x_2, y_2), \ldots, (x_n, y_n)$ be the initial coordinates of the pebbles and let $(x_0, y_0) =
\frac{x_1 + x_2 + \ldots + x_n}{n}, \frac{y_1 + y_2 + \ldots + y_n}{n}$ be
the coordinates of their centre of mass.
Consider a line $l$ passing through
the point $(x_0, y_0)$ on which there lie infinitely
many lattice points (that is, points with integer
coordinates). Such a line $l$ exists.
Indeed, if $(x_0, y_0) \neq (0, 0)$, then
the line $y_0 x = x_0 y$ will do – on it lie
lattice points of the form $(mnx_0, mny_0)$, where $m \in \mathbb{Z}$; if
$(x_0, y_0) = (0, 0)$, then the line $y = 0$ will do.
Make a move with the 1st and $n$-th pebbles
so that the 1st pebble lands in some
unoccupied lattice point of the line $l$. (Note that
such a move can be made: if the 1st pebble
lands in the point $A$, then the $n$-th pebble
lands in the point $A'$, symmetric to $A$ with respect to the midpoint of the segment between the positions of the 1st and $n$-th pebbles before the move; since there are infinitely many possibilities for choosing the point $A$, for some of them the corresponding point $A'$ will be unoccupied.) Make similar moves with the 2nd and $n$-th pebbles, with the 3rd and $n$-th pebbles, ..., with the $(n-1)$-th and $n$-th pebbles.
Now all the pebbles, except possibly the $n$-th, lie on the line $l$. But note that in the course of the moves the centre of mass of the pebbles $(x_0, y_0)$ remains unchanged and it lies on the line $l$ (by our choice of $l$). From this it follows that the remaining $n$-th pebble also lies on $l$.
K. Ivanov, P. Kozhevnikov

M2813*. Let a quadrilateral ABCD be circumscribed about a circle with centre $I$ (Fig. 1). The perpendicular bisectors of the segments $AC$ and $BD$ meet at a point $P$. The circumcircles of the triangles $APC$ and $BPD$ meet at points $P$ and $Q$. Prove that $I$ lies on the line $PQ$.

First we present the solution devised by I. Bogdanov. Solution of the geometric

⟦folio 27⟧

---
running_head:
folio:
---

In conclusion we note that our statement can be proved by other methods. There is a short proof using the dual Desargues involution theorem. Another approach is to consider for our quadrilateral the set of points $X$ having property (*). It turns out that this set is a cubic curve, the so-called focal cubic. This cubic has many interesting and beautiful properties; our statement can also be derived from them.

Tran Quang Hung, P. Kozhevnikov

M2814. Positive numbers $a, b, c$ are such that $b + c = a^2$. Find the value of the expression

$$\frac{\sqrt{a + \sqrt{b}} + \sqrt{a + \sqrt{c}}}{\sqrt{a - \sqrt{b}} + \sqrt{a - \sqrt{c}}}.$$

Answer: $\sqrt{2} + 1$.

Let us use the well-known formula for transforming a double radical (it is easily proved by squaring). In our notation, that is, taking into account the equality $c = a^2 - b$, this formula has the form

$$\sqrt{a + \sqrt{b}} = \frac{1}{\sqrt{2}} \left( \sqrt{a + \sqrt{c}} + \sqrt{a - \sqrt{c}} \right),$$

or

$$\sqrt{a + \sqrt{c}} + \sqrt{a - \sqrt{c}} = \sqrt{2} \cdot \sqrt{a + \sqrt{b}}.$$ (1)

Similarly (note that $b$ and $c$ play equal roles in our reasoning):

$$\sqrt{a + \sqrt{b}} + \sqrt{a - \sqrt{b}} = \sqrt{2} \cdot \sqrt{a + \sqrt{c}}.$$ (2)

Denote $X = \sqrt{a + \sqrt{b}} + \sqrt{a + \sqrt{c}}$ and $Y = \sqrt{a - \sqrt{b}} + \sqrt{a - \sqrt{c}}$, so that $\frac{X}{Y}$ is the expression we need. Adding (1) and (2), we have $X + Y = \sqrt{2}X$, whence $\frac{X}{Y} + 1 = \sqrt{2} \frac{X}{Y}$ and $\frac{X}{Y} = \frac{1}{\sqrt{2} - 1} = \sqrt{2} + 1$.

P. Kozhevnikov

M2815. There is a set of 2n counters of $n$ different colours, two counters of each colour. The counters are laid out at random in a row. Prove that the probability that the row contains two adjacent counters of the same colour is greater than 1/2.

Consider all possible rows of $2n$ counters of $n$ different colours, two counters of each colour. Call a row unlucky if it has no two adjacent counters of the same colour. Consider the remaining rows lucky. We need to prove that the number of unlucky rows is smaller than the number of lucky ones.

Take an unlucky row. Let the first counter have colour $A$. Find the second counter $A$, let it stand in the $k$-th place ($k \geq 3$, since our row is unlucky). Permute cyclically the first $k-1$ counters so that the two counters of colour $A$ end up side by side. (For example, $ABCBDADC \rightarrow BCBDAADC$, $ABACDBDC \rightarrow BAACDBDC$, and so on.) After this we obtain an interesting row, in which there is exactly one pair of adjacent counters of colour $A$. Thus we have assigned an interesting row to each unlucky row. Moreover, from an interesting row one can uniquely recover the unlucky row to which it was assigned: namely, one can find the (unique) pair of adjacent counters of the same colour and move the left one of them to the first place (shifting the other counters cyclically).

So there are as many unlucky rows as interesting ones. But obviously there are lucky rows that are not interesting, for example, rows of the form $AA$... Thus the number of unlucky rows is strictly smaller than the number of lucky ones.

A. Antropov, P. Kozhevnikov

M2816. Find for which natural numbers $m$ one can choose a natural $l$ such that the sum $n + n^2 + n^3 + \ldots + n^l$ is divisible by $m$ for every natural $n$.

Answer: for $m$ that are square-free, that is, not divisible by squares of primes. Clearly $m = 1$ will do.

If $m$ is divisible by $p^2$ for some prime $p$, then such an $m$ does not work. Indeed, for $n = p$ the indicated sum equals $p + p^2 (1 + p + \ldots)$; we see that it is not divisible

⟦folio 28⟧

---
running_head:
folio:
---

by $p^2$, and consequently is not divisible by $m$ either.
Now let $m$ be square-free and $p$ one of its prime divisors. For $n \div p$ the sum indicated in the condition is divisible by $p$.
If $n \equiv 1 (\bmod p)$, then $n + n^2 + n^3 + \ldots + n^l \equiv l (\bmod p)$, and so divisibility by $p$ will hold for $l$ that are multiples of $p$. Next, let $n$ have a remainder other than 0 and 1 on division by $p$. We have $n + n^2 + n^3 + \ldots + n^l = n \cdot \frac{n^l - 1}{n - 1}$; we see (since $n$ and the denominator $n - 1$ are not divisible by $p$) that the sum is divisible by $p$ if $n^l$ gives remainder 1 on division by $p$. By Fermat's little theorem (which states that if $n$ is not divisible by $p$, then $n^{p-1} \equiv 1 (\bmod p)$), any $l$ that is a multiple of $p - 1$ will do.
Arguing so for each prime divisor of the number $m$, we see that for $m = p_1 p_2 \ldots p_k$, where $p_1, \ldots, p_k$ are distinct primes, any $l$ that is a multiple of all the numbers $p_i$ and $p_i - 1$ will do, in other words $l \div \text{НОK}(m, p_1 - 1, p_2 - 1, \ldots, p_k - 1)$. This solves the problem.
For $n = p_1 p_2 \ldots p_k$ one can show that the condition found for $l$ ($l \div \text{НОK}(m, p_1 - 1, p_2 - 1, \ldots, p_k - 1)$) is not only sufficient but also necessary for $l$ to satisfy the condition of the problem. For the proof one can apply additional considerations, say, use the existence of a primitive root modulo a prime (such an $n$ that $x = p - 1$ is the smallest natural number for which $n^x \equiv 1 (\bmod p)$).
A. Skabelin

M2817*. Fixed circles $\Omega$ and $\gamma$ are given such that there exists a hexagon ABCDEF inscribed in $\Omega$ and circumscribed about $\omega$. (Note that, by Poncelet's theorem, there is an infinite family of such hexagons.) Prove that the quantity $\frac{S_{\text{ABCDEF}}}{AD + BE + CF}$ does not depend on the choice of the hexagon ABCDEF.

By Brianchon's theorem for a circumscribed hexagon, $AD$, $BE$ and $CF$ meet at one point $J$, and it is known that the point $J$ is constant. (In fact, in any $(2n)$-gon inscribed in a fixed circle and circumscribed about a fixed circle, the "main" diagonals pass through a fixed point – see, for example, V. Protasov's article "Two Centuries of Poncelet's Theorem" in Kvant No. 5-6 for 2014, corollary 3 of theorem 3.) Moreover, it is known that the point $J$, regarded as a circle of zero radius, is coaxal with $\Omega$ and $\gamma$, that is, these three circles have a common radical axis.
Denote by $X, Y, Z, W, S, T$ the points of tangency of $\gamma$ with $AB, BC, CD, DE, EF, FA$ respectively (see the figure). Put

$AT = AX = a, BX = BY = b, CY = CZ = c, DZ = DW = d, EW = ES = e, FS = FT = f$, so that the squares of the tangent segments $a^2, b^2, c^2, d^2, e^2, f^2$ are the powers of the points $A, B, C, D, E, F$ with respect to $\gamma$. Also $JA^2, \ldots, JF^2$ are the powers of the points $A, B, C, D, E, F$ with respect to (the circle of zero radius) $J$.
Let us use the following fact about coaxal circles: if the circles $\omega_1, \omega_2, \omega_3$ are coaxal, then for any point $X \in \omega_3$ the ratio of the powers of the point $X$ with respect to $\omega_1$ and $\omega_2$ is constant.
We get that

$\frac{a}{JA} = \frac{b}{JB} = \frac{c}{JC} = \frac{d}{JD} = \frac{e}{JE} = \frac{f}{JF} = \lambda$,

where $\lambda$ is some constant depending only on the circles $\Omega$ and $\gamma$. (Note that the indicated equalities can be reformulated

⟦folio 30⟧

---
running_head:
folio:
---

in accordance with Kepler's third law, the squares of the periods of motion are proportional to the cubes of the major axes. From Kepler's second law, on the constancy of areal velocity, it follows that the time of fall is proportional to the period and to the fraction of the area of the ellipse swept out by the radius vector joining the focus of the ellipse and the moving body. The area of the sector swept out by the radius vector joining the centre of the Earth and the fragment is, by the moment of fall, close to half the area of the whole ellipse. Hence the time of fall is close to half the period of motion along this narrow ellipse. Let us make a more precise calculation of the fraction of the time of fall in the whole period of motion along the narrow ellipse. Let us turn this ellipse into a circle of radius 3.3R. The swept area makes up a part of the area of the disc equal to approximately 0.452 (check this yourself). Consequently, the time of fall will be approximately $\Delta t = 24$ h $\cdot$ $(2^3)^{-2} \cdot 0,452 = 3$ h 50 min .

This is the answer to the second question.
Now we find the angle $\varphi$:
$$\varphi = 2\pi \cdot (8)^{-2} \cdot 0,452 \approx 1$$ rad
and obtain the answer to the third question:
$$v_{\text{отн}} = \sqrt{(u \cos \varphi)^2 + (v - u \sin \varphi)^2} = 7903,55$$ m/s.

In other words, the distance between the fragments at this moment increased with the speed found.

S. Vzryvnoy

F2818. Water is drawn into a swimming pool from a large lake, on the shore of which a centrifugal water pump is installed. An asynchronous alternating-current motor has a frequency $f = 1450$ rev/min and a maximum power $W = 1$ kW. This motor is used in the construction of a pump intended to fill with a jet of water a pool of depth $h = 1,5$ m, width $b = 4$ m and lane length $l = 20$ m. The impeller of the pump has radius $R = 10$ cm and width $d = 3$ cm. The outlet opening of the pump has cross-section $S_0 = 20$ cm² and is located close to the edges of the impeller blades.

Water coming out of this opening vertically upward reaches a height equal to half the height $H$ at which the upper edge of the pool lies above the water in the lake. What tube, of what height and with what cross-section, the same along its length, must be installed at the outlet of the pump so that the initially empty pool can be filled with water in the minimum time?

What is this minimum time? Power losses when water flows through the tubes may be neglected.

The speed of motion of the impeller at its farthest ends from the axis of rotation is determined by the rotation frequency of the motor shaft and the radius of the impeller:

$$u_{\text{max}} = \frac{2\pi Rf}{60 \text{ с}} \approx 15,2 \text{ м/с}.$$

If the outlet opening for the water from the volume in which the impeller rotates is located close to the edges of the impeller, then in this case the maximum additional pressure that the water near the edges of the impeller will have in the absence of flow (water discharge) is determined by the quantity

$$\frac{\rho u_{\text{max}}^2}{2} = 2,3 \cdot 10^5 \text{ Pa} = 2,3 \text{ atm}.$$

So in principle such a pump can deliver water to a height of 23 metres (only very slowly). We shall assume that the water enters the volume in which the impeller rotates from an opening near the axis of rotation, and leaves through an opening near the edges of the impeller. Let these openings have equal cross-sections. The maximum volume flow rate $S_0 u$ that such a motor with an impeller and an outlet opening in a pump with the dimensions given in the statement can provide is determined by the condition

$$\frac{S_0 \rho u^3}{2} = W.$$

From this condition it follows that $u = 10$ m/s. The maximum flow rate is therefore approximately 20 l/s. Here the pressure at the outlet of the pump does not differ from atmospheric and the mean speed of the water at the outlet of the pump is equal to $u$. From this one can find the height at which the edges of the pool are located

⟦folio 31⟧

---
running_head:
folio:
---

above the pump (and the water level in the lake):
$$H = 2 \frac{u^2}{2g} = 10 \text{ м}.$$
If water in the tube, moving with speed $u_1$, has risen to a height $h$, and has covered the remaining distance $H - h$ in the air and reached the edge of the pool, then the pool can be filled. Thus the following condition must hold:
$$V\rho gh + \frac{V\rho u_1^2}{2} = V\rho gH.$$
The pressure at the entrance to the tube is equal to $\rho gh$, and the volume flow rate of the liquid is $Su_1$. It turns out that the power delivered to the water must be
$$W = Su_1\rho gH.$$
From this it follows that the product $Su_1$ will be equal to 10 l/s, which is two times smaller than the maximum flow rate 20 l/s. This means, for example, that if the speed of the liquid in the tube is kept, the cross-section of the tube must be two times smaller.
And since at the very top point of the trajectory the water must stop, from the condition of conservation of the speed of motion it follows that the tube must have a height of 5 m and an inner cross-section of 10 cm². The time of filling the initially empty pool is then
$$t = \frac{120 \text{ м}^2}{0,01 \text{ м}^3/\text{с}} = 12 \cdot 10^3 \text{ с} = 3 \text{ ч} 20 \text{ мин}.$$
V. Vodyanoy

F2819. There is a "precompressed" spring. Such a spring begins to change its length only at some threshold value of the stretching force. The spring is hung vertically. Its length under two different hung loads of masses $M_1$ and $M_2$ is equal to $L_1$ and $L_2$ respectively. All the coils of the spring have then already opened. The length of the unloaded spring $L_0$ is less than $L_1$ and $L_2$, and the mass of the spring is $m$. Determine the elasticity coefficient $k$ of the spring and the value of the precompression force $f$.

Let the threshold value of the force be $f$. If a force $f$ is applied to a vertical spring, it will have only its own stretching, which (as is
known) is equal to $l = mg/(2k)$. Therefore for the vertical length of the spring under load one can write the relation
$$L = L_0 + \frac{mg}{2k} + \frac{Mg - f}{k} = a + bM,$$
where
$$a = L_0 + \frac{1}{k} \left( \frac{mg}{2} - f \right), b = \frac{g}{k}.$$
The coefficients $a$ and $b$ of the linear equation for $L$ are determined through the known quantities $M_1, M_2, L_1, L_2$ by the simple relations
$$a = \frac{L_1 M_2 - L_2 M_1}{M_2 - M_1}, b = \frac{L_2 - L_1}{M_2 - M_1}.$$
Using the equations obtained, one can determine the elasticity coefficient of the spring and the precompression force:
$$k = g \frac{M_2 - M_1}{L_2 - L_1},$$
$$f = g \left( \frac{m}{2} - \frac{\Delta L_1 M_2 - \Delta L_2 M_1}{L_2 - L_1} \right).$$
Here $\Delta L_i = L_i - L_0$.
Here is an example of experimental data. A spring from a school kit has a mass of 10.5 g and a length of 5.9 cm. Its length under a load of 12.8 g is 6.8 cm, and its length under a load of 50.7 g is 15.5 cm. The parameters calculated by the formulas obtained are as follows: $k = 4,3 \text{ H/m}, f = 0,14 \text{ H}$.
A. Vlasov

F2820. A non-magnetic frame of length $L$ has a cross-section perpendicular to its axis of symmetry in the form of a square with edge length $A$. On the surface of the solenoid, in one layer turn to turn, a wire of square cross-section with square edge $a$ is wound. The surface of the wire is insulated by a thin layer of lacquer. The chain of inequalities $a \ll A \ll L$ holds. A current $I$ flows through the wire. The frame of the solenoid was carefully cut in one place (near the middle), 1/4 of a turn of the wire (of length $A$) was freed, and the parts of this solenoid were arranged so that the axes of symmetry of the halves coincided and the section of wire freed from contact with the frame took a position parallel to these axes of symmetry (see the figure). The current flowing through

⟦folio 32⟧

---
running_head:
folio:
---

the wire remained the same. What is the magnitude of the magnetic induction vector at the point on the axis of symmetry located at equal distances from the parts of the solenoid obtained after the cut? What angle does this magnetic induction vector make with the axis of symmetry of the halves of the solenoid?

If the solenoid were infinitely long and had not been cut, the magnetic field inside the solenoid would be uniform, parallel to the axis of symmetry and equal in magnitude to $B_0 = \mu_0 I/a$, where $\mu_0$ is the magnetic constant. In that case the frame of the solenoid would be seen from any point chosen inside the solenoid under a solid angle $4\pi$. Now, after the changes made and taking into account the finiteness of the length of the frame, the magnetic field at the indicated point is created by both long parts (halves) of the solenoid and by the section of freed wire. The contributions of the long parts are directed along the axis of symmetry, and the contribution of the section of wire not lying on the frame is perpendicular to the axis of symmetry.

First let us deal with the contribution to the field of the section of wire parallel to the axis of symmetry. If from the point at which the field is to be found we draw segments to the ends of this section of wire, they make equal angles $\alpha$ with the axis of symmetry, for which $\cos \alpha = \sqrt{1/3}$. The contribution of this section to the magnetic field (perpendicular to the axis of symmetry) is equal in magnitude to

$$B_1 = \frac{2\mu_0 I \cos \alpha}{A/\sqrt{2}} = \frac{2^{3/2}\mu_0 I}{\sqrt{3}A} \approx 1,633 \frac{\mu_0 I}{A}.$$

Now let us find the contribution to the field of the two halves of the solenoid. Each of the halves of the frame is seen from the chosen point on the axis of symmetry under a solid angle

$$\Omega = \frac{4\pi}{6} - \frac{A^2}{(L/2 + A/2)^2} \approx \frac{2\pi}{3} - 4\left(\frac{A}{L}\right)^2.$$

Thus the total solid angle is equal to

$$2\Omega = \frac{4\pi}{3} - 8\left(\frac{A}{L}\right)^2.$$

Consequently, the component of the magnetic induction vector directed along the axis of symmetry is equal to

$$B_2 = B_0 \frac{2\Omega}{4\pi} = \frac{\mu_0 I}{a}\left(\frac{1}{3} - \frac{2(A/L)^2}{\pi}\right).$$

Taking into account the strong inequalities $a \ll A \ll L$ one can conclude that the magnitude of the magnetic induction vector is approximately

$$B \approx B_2 = \frac{\mu_0 I}{3a},$$

and this vector makes with the axis of symmetry a small angle

$$\varphi = \frac{B_1}{B_2} = \frac{a}{A}(3 \cdot 1,633) \approx 4,89 \frac{a}{A}.$$

D. Magnitny
