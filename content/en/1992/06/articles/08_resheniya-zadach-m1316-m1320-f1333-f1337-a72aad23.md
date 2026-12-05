---
id: 1992-6-resheniya-zadach-m1316-m1320-f1333-f1337-a72aad23
issue: kvant_1992_6
year: 1992
number: "6"
title: Solutions to Problems M1316—M1320; F1333—F1337
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 26
page_last: 36
page_labels: 24, 26, 27, 28, 29, 31, 33, 34
lang: en
source: kvant_digital
extraction: vision
content_sha256: a2b10269d2f68d0e4edfee152fb23e19f3ce6213097a9a44623f6b3e36a5e8ea
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/08_resheniya-zadach-m1316-m1320-f1333-f1337-a72aad23.md
source_content_sha256: bf36d002e5027ebea02ce7192c588757f56e77ebfc94744ca652f40e7a6b6b6a
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 24⟧

Solutions
M1316—M1220, F1333—F1337

M1316. Prove that an arithmetic progression of distinct natural numbers, none of which contains the digit c in its decimal notation, consists of a) at most 72 numbers when $c \neq 0$, b) at most 80 numbers when $c = 0$. Can these estimates be attained?

Let $a_1, a_2, \dots$ be an infinite arithmetic progression whose first term $a_1$ and common difference $d$ are natural numbers.

There is a simple known problem of proof: for any given digit c there is a term of the progression whose notation contains $c$. We must prove a finer statement: such a term is found already among $a_1, \dots, a_{73}$ (when $c \neq 0$) or among $a_1, \dots, a_{81}$ (when $c = 0$).

If in the $k$-th place from the right of a natural number $N$ stands the digit $c$, then the remainder of $N$ on division by $10^k$ lies in the interval $[c \cdot 10^{k-1}; (c+1) \cdot 10^{k-1})$.

⟦folio 26⟧

---
running_head:
folio:
---

On the other hand, the sequence of numbers $l'_1, l'_2, l'_3, \dots$ is unbounded (since $l'_k = \frac{10^k}{(d, 10^k)} \geq \frac{10^k}{d}$, and the number $d$ is constant). In particular, there is a $k$ such that $l'_k \geq 10$.

Let $k_0$ be the least of the indices of the terms of the sequence satisfying (2). Then $l'_k_0 \leq 80$.

Indeed, if $k_0 = 1$, then $l'_k_0 = l'_1 = \frac{10}{(d, 10)}$ $\leq 10 < 80$. If $k_0 \geq 2$, then $l'_k_0 = \frac{10^{k_0}}{(d, 10^{k_0})}$ $\leq \frac{10^{k_0}}{(d, 10^{k_0}-1)}$ $= 10 \cdot \frac{10^{k_0}-1}{(d, 10^{k_0}-1)} = 10l'_k_0 - 1 \leq 10 \cdot 8 = 80$ (since $l'_k_0 - 1 < 10$ implies $l'_k_0 - 1 \leq 8$).

We now consider parts a) and b) of the problem separately.

a) Let $c \neq 0$. Consider the remainders of the first $l'_k_0$ terms of the progression on division by $10^{k_0}$. At least $\left[ \frac{l'_k_0}{10} \right]$ of them fall in the interval $\left[ c \cdot 10^{k_0}-1 \right]$; $(c+1) \cdot 10^{k_0}-1)$, that is, at least $\left[ \frac{l'_k_0}{10} \right]$ of the first $l'_k_0$ terms of the progression have in the $k_0$-th place from the right the digit $c$. The other terms (among the first $l'_k_0$) of the progression number at most $l'_k_0 - \left[ \frac{l'_k_0}{10} \right] \leq 72$.

b) Let $c = 0$. If $a_1 \geq 10^{k_0}-1$, this case does not differ from the case $c \neq 0$. In general, however, since the notation of a natural number is not begun with a zero, we must take into account that some terms of the progression may contain fewer than $k_0$ digits. If $a_1 < 10^{k_0}-1$, then the difference $a_{l_k+1} - a_1 = l'_k_0 d = \frac{10^{k_0} \cdot d}{(d, 10^{k_0})}$ is a multiple of $10^{k_0}$, and a zero stands in the $k$-th place from the right of the number $a_{l_k+1}$. Therefore at most $l'_k_0 \leq 80$ terms of the progression can be written without a zero.

There exist progressions of 72 (for $c = 1, 2, \dots, 9$) and of 80 (for $c = 0$) distinct natural numbers that do not contain the digit $c$ in their notation. For example, the progressions with difference 125 and first terms equal, for $c = 1, 2, \dots, 9$, 0 respectively, to 22075, 3055, 4025, 5000, 6111, 7075, 8055, 9025, 10000, 111.

It is interesting that the same problem, but for the particular case $c = 9$, was devised by V. Bugaenko and proposed at the autumn (1991) Tournament of Towns.

For $c = 9$ there is a simpler solution, the essence of which is as follows.

⟦folio 27⟧

---
running_head:
folio:
---

Let the terms of the progression $a_1, a_2, \dots, a_l$ contain no nines in their decimal notation, and let the difference $d$ of the progression be such that $10^{n-1} \leq d < 10^n$ for some natural $n$. Then, as is easy to verify, in the $(n+2)$-th place from the right all the terms of the progression have the same digit, or no digit at all. The latter occurs when $a_l < 10^{n+2}$, and it is this case that we shall restrict ourselves to, without loss of generality.

All the terms of the progression lie in the union of 9 intervals $[0; 88...8] \cup [10...0; 188...8] \cup \dots \cup [80...0; 88...8]$ (the right end of the first interval contains $n$ digits, the ends of all the others $(n+1)$ digits each). Suppose that $l \geq 73$. Then, by the pigeonhole principle, some one of the intervals contains at least 9 terms of the progression. But the latter is possible only if

$$d \leq \frac{10^n - 1}{9},$$ which is less than the distance between the nearest ends of neighbouring intervals. This contradicts the fact that $a_1, a_2, \dots, a_l$ is an arithmetic progression.

S. Tokarev

M1317. Prove for any triangle ABC the inequality

$$\frac{1}{4} < \frac{IA \cdot IB \cdot IC}{l_A \cdot l_B \cdot l_C} \leq \frac{8}{27},$$

where $I$ is the incentre, and $l_A, l_B, l_C$ are the lengths of the bisectors of triangle ABC.

Let $AD = h_A$, and let the point $F$ on $AD$ be such that $IF \perp AD$ (see the figure). From the similarity of triangles $AKD$ and $AIF$ we have:

$$\frac{IA}{l_A} = \frac{h_A - r}{h_A}.$$ Using this equality, it is easy to prove that $$\frac{IA}{l_A} = \frac{b + c}{a + b + c}, \quad \frac{IB}{l_B} = \frac{a + c}{a + b + c}, \quad \frac{IC}{l_C} = \frac{a + b}{a + b + c}.$$

From the Cauchy inequality it follows that

$$\frac{1}{3} \left( \frac{b + c}{a + b + c} + \frac{a + c}{a + b + c} + \frac{a + b}{a + b + c} \right) \geq$$

$$\geq \sqrt[3]{\frac{(a + b)(b + c)(c + a)}{(a + b + c)^3}}.$$

Consequently,

$$\left( \frac{2}{3} \right)^3 \geq \frac{IA \cdot IB \cdot IC}{l_A \cdot l_B \cdot l_C}.$$

Let us prove the inequality

$$\frac{(b + c)(a + c)(a + b)}{(a + b + c)^3} > \frac{1}{4}.$$

For a triangle to be formed from segments of lengths $a, b, c$, it is necessary (and it is easy to prove that it is also sufficient) that the inequality

$$(a + b - c)(a + c - b)(b + c - a) > 0.$$

hold.

⟦folio 28⟧

---
running_head:
folio:
---

Consider the polynomial $P(x)$ whose roots are the numbers $a, b, c$: $P(x) = (x-a)(x-b)(x-c) = x^3 - px^2 + qx - r$, where $p = a + b + c, q = ab + bc + ac, r = abc$.
Inequality (1) gives:

$$-p^3 + 4pq - 8r > 0,$$

(*)

and the inequality of the problem reduces to the form: $-p^3 + 4pq - 4r > 0$ and follows immediately from (*).

Note that the lower bound $\frac{1}{4}$ is sharp: it suffices to consider triangles with sides 1, 1, $x$ as $x \rightarrow 0$.

Note also that introducing the polynomial in this solution is not necessary: it merely simplifies the writing of simple and natural calculations in which only the numbers $a, b, c$ appear.

One more remark. Let inequality (1) hold, and suppose not all the brackets are positive. Then negative numbers stand in two of them, for example $a+b-c<0, a+c-b<0$. Adding these inequalities, we get: $2a<0$. A contradiction.

V. Senderov

M1318. A connected graph with n edges is given. Prove that the numbers from 1 to $n$ can be placed on its edges so that for every vertex from which at least two edges issue, the numbers standing on these edges have no common divisor greater than 1. (A graph is a system of points some pairs of which are joined by edges. A graph is called connected if one can go along its edges from any vertex to any other.)

Starting from some vertex $v_0$, we walk along distinct edges of the graph, numbering them in succession 1, 2, ... $s$, as long as this is possible.

If unnumbered edges remain as a result, then by the connectedness of the graph at least one of them issues from a vertex that we have already visited. Starting from this vertex, we walk along the unnumbered edges, numbering them in succession $s+1, s+2, ...$ again as long as this is possible.

Continuing this process, we finally obtain some numbering of the edges of the graph. Let us prove that it is the required one. Indeed, let at least two edges issue from some vertex $v$. If $v=v_0$, then one of the edges has the number 1, and therefore the greatest common divisor of the numbers of the edges issuing from $v$ is equal to 1.

If $v \neq v_0$, let the least of the numbers of the edges issuing from the vertex $v$ be $r$. This means that we first reached the vertex $v$ precisely along this edge, at the $r$-th step of our process. Since at that moment unnumbered edges still issued from the vertex $v$, one of them must have received the number $r+1$. The greatest common divisor of a set of numbers containing $r$ and $r+1$ is equal to 1.

V. Vasilov, A. Fomin

⟦folio 29⟧

---
running_head:
folio:
---

M1319. A triangle ABC and a point M inside it are given. Prove that at least one of the angles MAB, MBС, MCA is less than or equal to 30°.

Let the point M inside triangle ABC be such that all the angles in the statement of the problem are greater than π/6. Then it lies in triangle AED (see fig. 1).

Consequently, it suffices to prove that ∠ECA ≤ π/6.

Consider the configuration of figure 2, where r₁=1, ∠BO₂M=π/3. The point A lies on the line l in the disc with centre O₂, the point M in triangle ABC. We show that under these conditions the segments BM and O₁O₂ have a common point.

Suppose this is not so (see fig. 3).

In figure 3 the line MD is tangent to the circle with centre O₁.

We have: O₁C ⊥ l, triangle O₁CM is equilateral, the segments BM and O₁C intersect. Since the angle BMm equals π/6, the line m, which is tangent to the circle with centre O₂, meets l at a point of the ray DC (or m||l). Consequently the point A too can lie only on this ray; hence the point M lies outside triangle ABC.

We have obtained: O₁O₂ ∩ BM ≠ ∅.

To solve the problem it suffices to prove that r₂ ≤ d(O₂, l). (Here d(O₂, l) is the distance from the point O₂ to the line l.) Let d(O₂, l) ≥ d(O₁, l). We have: r₂ = 2sin α,

d(O₂, l) = 1 + (cos α + √3/2)·2sin α)·cos (2π/3 - α) =

= 1/2 + 2sin² α ≥ 2sin α = r₂.

The case d(O₂, l) < d(O₁, l) is considered similarly.

Remark. A simple proof is also admitted by the following statement. Let the point M lie inside a quadrilateral ABCD. Then at least one of the angles MAB, MBС, MCD, MDA is less than or equal to π/4. Prove this statement on your own.

V. Senderov

⟦folio 31⟧

---
running_head:
folio:
---

motion did not reach the ground. In what position of the winch handle can the system be in equilibrium in this case? Consider the rope light. Friction may be neglected.

Fig. 1.

Fig. 2.

F1334. A thin square plate ABCD is made of copper. The sides of the face AB are heated, maintaining its temperature equal to 100 °C, and the sides of the three other faces are cooled, maintaining their temperature equal to 0 °C. Find the temperature at the centre of the plate.

It must be said at once that to solve this problem completely, that is, to find the distribution of temperature over the plate, is very hard (and within the school curriculum simply impossible). However, we need to find the temperature at only one point, and this point is located very conveniently, at the centre of the plate, so the matter is not hopeless.

Let us formulate an auxiliary statement (which is quite obvious): if for given temperatures of the faces an equilibrium temperature distribution is established in the plate, and we raise the temperatures of all the faces by $\Delta t$, then all the equilibrium temperatures will also rise by $\Delta t$.

Another statement (far less obvious, and one that requires some thought): if we raise the temperatures of the faces by different amounts $\Delta t_1$, $\Delta t_2$, $\Delta t_3$, $\Delta t_4$, then the rise of temperature at a given point, owing to the additionally arising heat flows, will be what the equilibrium temperature at this point would be if the temperatures of the faces were $\Delta t_1$, $\Delta t_2$, $\Delta t_3$, $\Delta t_4$.

This needs discussion. First, it is not quite clear what we have achieved, since the auxiliary problem is no simpler than the original (the temperatures of the faces are given and the temperature at the centre must be found). In fact this problem is still simpler: we ourselves shall choose $\Delta t_1$, ..., $\Delta t_4$ so that the answer is easy to guess. Second, it is not strange

⟦folio 33⟧

---
running_head:
folio:
---

Substituting here $\Delta\rho = \Delta p / v^2$ and taking into account that $\Delta T / T \ll 1$, we find
$$\frac{\Delta T}{T} = \frac{\Delta p}{p} \left( 1 - \frac{R T}{M v^2} \right) \approx 0.16 \frac{\Delta p}{p} = 1.6 \cdot 10^{-3}.$$
Thus $\Delta T \approx 0.5$ K.

R. Aleksandrov

F1336. A plane capacitor consisting of two circular plates of area $S$, at a small distance $d$ from each other, is charged to a potential difference $U$. At an equal distance $L$ from both plates a small ball of mass $m$ and charge $q$ is placed. The ball is released. Find its acceleration at the first moment after release and the limiting velocity that it will acquire over a long time. Consider the distance $L$ many times greater than the dimensions of the capacitor. Do not take gravity into account either.

Let the plates of the capacitor carry charges $+Q$ and $-Q$ (see the figure). Then
$$Q = CU = \varepsilon_0 SU / d$$
the charged ball is far away, and we have neglected its influence on the distribution of charges over the plates. Taking into account that $L \gg \sqrt{S}$ and $L \gg d$, we find the force acting on the ball from the capacitor:
$$F_{\text{total}} = 2F \sin \frac{\alpha}{2} \approx F \alpha \approx \frac{1}{4 \pi \varepsilon_0} \frac{Q q}{L^2} \frac{d}{L} = \frac{1}{4 \pi \varepsilon_0} \frac{q d}{L^3} \frac{\varepsilon_0 SU}{d} = \frac{1}{4 \pi} \frac{q SU}{L^3}.$$
Then the initial acceleration of the ball is
$$a = \frac{F_{\text{total}}}{m} = \frac{qSU}{4\pi mL^3}.$$
At the point where the ball is initially located, at equal distances from plates charged with equal and opposite charges, the potential of the field created by these charges is zero. At a large distance from the capacitor (the ball flies far away after a long time) the potential of the field is also zero. Hence the final velocity of the ball will also be zero: at first it will speed up, and then slow down.

Z. Rafailov

F1337. In investigating a "black box" with alternating current, the circuit shown in figure 1 was used. The output voltage of the sound generator at all frequencies was equal to 1 V, and the readings of the milliammeter at different frequencies are given in the table.

The graph of current against frequency has a clear minimum at a frequency of $\approx 450$ Hz. A characteristic feature of this kind is possessed, for example, by a parallel oscillating circuit (fig. 2). In principle there are many circuits with similar properties; we have chosen the simplest. We shall find the parameters of the elements $r$, $C$, $L$ of the circuit, and if reasonable numbers result, we shall consider the problem solved.

At the highest frequencies ($f \approx 2000$ Hz) the total impedance of the circuit $Z_{\text{total}}$ is practically determined by the

⟦folio 34⟧

---
running_head:
folio:
---

What can be inside the "black box"? Calculate the parameters of the elements of the circuit proposed to you (try to do without exotic instruments; no one will entrust them to you anyway, you would only spoil them!).

$$U_0 = IZ_{0\mathrm{ii}} \approx I \sqrt{X_c^2 + R^2} = \frac{U}{R} \sqrt{X_c^2 + R^2}.$$

From this we obtain

$$X_c = R \sqrt{U_0^2 / U^2} - 1 \approx 700 \mathrm{Om},$$

which corresponds to a capacitor capacitance

$$C = \frac{1}{2\pi f X_c} \approx 1,1 \cdot 10^{-7} \Phi = 0,11 \mathrm{mkF}.$$

Let us refine this estimate a little. In fact the capacitive reactance is somewhat less than 700 Ω (that is, the capacitance is somewhat greater), and the increase of the total impedance of the "box" to 700 Ω is provided by the branch with the coil (the influence of the resistance $r$ in our case is insignificant: from the value of the current at 400 Hz one can conclude that $r > 10$ kΩ). After introducing the correction (20—25 %) we estimate the capacitance as:

$$C \approx 0,13 - 0,14 \mathrm{mkF}.$$

The inductance of the coil in our case can be estimated only from the value of the resonance frequency and the estimate found for the capacitance:

$$L \approx \frac{1}{4\pi f_p^2 C} \approx 0,9 \mathrm{Гн}.$$

The numbers for $C$ and $L$ came out quite reasonable, and now a more plausible circuit can be given; it is shown in figure 3. The point is that inductance coils, even with a ferromagnetic core, have a fairly large resistance $r_L$ to direct current, and there is no need to invent a special resistor of resistance $r$. One can estimate (very roughly!) the value of $r_L$ from the value of the current at the lowest of the frequencies used (200 Hz), which gives about 200—400 Ω.

The figures given in the statement of the problem are evidently rounded, so attempting to obtain more precise estimates makes no sense. In practice, one should not have taken measurements at several fixed frequencies but investigated the resonance point in much greater detail.

A. Yashchikov
