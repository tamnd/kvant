---
id: 2025-5-6-resheniya-zadach-m2830-m2833-f2837-f2840-fa8076be
issue: kvant_2025_5-6
year: 2025
number: 5-6
title: Solutions to Problems M2830–M2833; F2837–F2840
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 24
page_last: 31
page_labels: 22, 23, 26, 26, 27, 28, 29
lang: en
source: kvant_digital
extraction: vision
content_sha256: 5c4f230065c0715eb2a39e62714d4750422be1a3bb38cc48917c212e339e00b9
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/05-06/articles/06_resheniya-zadach-m2830-m2833-f2837-f2840-fa8076be.md
source_content_sha256: d77009802c036315d52aa36b1b212ba0d4c324f2e072e7ae9a727f4b5f6ebe6b
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 22⟧

Solutions to Problems M2830-M2833, F2837-F2840

M2830. Coins of denominations a and b dublons are given, where a and b are given coprime natural numbers, with $a < b < 100$. A non-negative integer n is called achievable if the sum of n dublons can be made up using at most 1000 coins. Find the number of achievable numbers.

Answer: $1001b - \frac{b(b-1)}{2}$.

If a set used at least b coins of a dublons, we can replace them by a coins of b dublons. The sum of the denominations does not change, while the total number of coins decreases. Thus from any set we can pass to a set with the same sum that contains at most $(b-1)$ coins of a dublons. So from now on we consider only sets containing from 0 to $b-1$ coins of a dublons.

Note that variants with different numbers of coins of a dublons obviously give different sums, since they leave different remainders on division by b. (Indeed, if $0 \leq i < j \leq b-1$ are the numbers of coins of a dublons, then the corresponding sums give on division by b the same remainders as $ia$ and $ja$. But $ja-ia = (j-i)a$ is not divisible by b, since a and b are coprime, and $0 < j-i < b$.

Fix the number k of coins of a dublons. Then we can add to them 0,1,...,1000-k coins of b dublons, and obviously all the sums obtained are distinct. We see that for a given k there are $(1001-k)$ variants.

Summing over $k = 0,1,...,b-1$, we get the total number of variants:

$$1001 + (1001-1) + (1001-2) + \dots + (1001-(b-1)) = 1001b - (1+2+\dots+(b-1)) = 1001b - \frac{b(b-1)}{2}.$$

P. Kozhevnikov

M2831. Inscribe a parabolic triangle DEF in a parabola (Fig. 1). Draw the tangents at the points D, E, F, and let them bound a triangle ABC. Prove that $S_{DEF} = 2S_{ABC}$.

This beautiful statement can be proved in many ways, including by a "head-on" computation in coordinates. However, one of the possible proofs relies on the following lemma.

Let tangents AE and AF be drawn to a parabola from a point A (so that E and F are the points of tangency). Then:

(1) the median AK of triangle AEF is parallel to the axis of the parabola (in other words, A lies on the vertical line through the midpoint of EF;

⟦folio 23⟧

---
running_head:
folio:
---

(2) moreover, the midpoint of the median AK lies on the parabola.
The lemma can be proved by a direct calculation: if $y = x^2$ is the equation
of the parabola, then the tangents drawn to
it at the points $(d; d^2)$, $(e; e^2)$ meet at
the point $\left(\frac{d + e}{2}; de\right)$.
We also use the following fact: if
parallel lines are drawn, then the midpoints
of the segments cut off on them by the parabola
lie on one line parallel to the axis of
the parabola. (This fact is easy to prove
using Vieta's theorem.)
Let us pass to the solution of the problem.
Without loss of generality we assume that the projection
of $B$ onto the axis $Ox$ lies between the projections of $A$
and $C$. Let $K, L, M$ be the midpoints of the sides $EF$,

Fig. 2
FD, DE respectively (Fig. 2). By the
lemma, $AK \parallel BL \parallel CM$ (these three lines are
parallel to the axis of the parabola). We see that the projections
of the segments $KM$ and $AC$ onto the axis $Ox$ are equal,
and we denote the length of this projection by $l$.
Next, through the point $E$ draw a line
parallel to $DF$, and let it meet
the parabola a second time at the point $T$. Then by the
fact stated above the midpoint $R$ of the segment
$ET$ lies on the (vertical) line $BL$. Let the tangent to the parabola drawn at the point $T$ meet $AC$ at the point $S$. Again, by the lemma, $SR$ is parallel to the axis
of the parabola, so $S$ also lies on $BL$. By
statement (2) of the lemma, the point of intersection

of $BL$ with the parabola bisects each of the segments $BL$ and $SR$. Hence $BS = RL$. We pass to computing the areas:
$2S(ABC) = AC \cdot BS \cdot \sin \angle ASB =$
$= BS \cdot (AC \sin \angle ASB) = BS \cdot l$.

In the triangle $DEF$ (or in the trapezoid $DETF$)
the altitude drawn from the point $E$ equals
$RL \sin \angle RLF$. Therefore
$S(DEF) = DF \cdot RL \cdot \frac{\sin \angle RLF}{2} =$
$= RL \cdot \frac{DF}{2} \cdot \sin \angle RLF =$
$= RL \cdot (KM \sin \angle RLF) = BS \cdot l$,
which equals $2S(ABC)$.
We give an outline of another solution. It
relies on the following fact.
Let the line parallel to the axis of the parabola and passing through $B$ meet $AC$ at the point $B'$. Then $B'$ and $E$ are symmetric
about the midpoint of $AC$.
(This is easy to show, for example, by expressing the abscissas of all the points
through the abscissas
of the points of tangency.)
Define the points $A'$ and $C'$ similarly; for
them the analogous property holds. Thus,
in the triangles $A'B'C'$ and $DEF$ the corresponding vertices are symmetric about the midpoints of the sides of the triangle $ABC$. Such triangles are called isotomic with respect to the triangle $ABC$.
It is known (and not hard to prove) that
isotomic triangles have equal areas.
It remains to verify that if in the triangle
$ABC$ parallel
cevians $AA'$, $BB'$ and $CC'$ are drawn (i.e. $A'$, $B'$, $C'$ are
points on the lines $BC$, $CA$, $AB$ such that
$AA' \parallel BB' \parallel CC'$), then $S(A'B'C') = 2S(ABC)$.
Remark. As M. Didin observed, this
problem can be reformulated without
the parabola as follows.
Let a point be chosen on the circumcircle of the triangle $ABC$, namely $P$ (in fact
$P$ is the focus of the parabola tangent to the lines
$AB$, $BC$, $CA$). Through the point $P$ draw
a circle tangent to the side $AB$ at
the point $B$, and also a circle tangent to
the side $AC$ at the point $C$. They meet a second time
at the point $A'$ (in fact $A'$ lies

⟦folio 26⟧

---
running_head:
folio:
---

M2833*. Around a circle lie a) 26; b) 30 coins
identical in appearance. It is known that
exactly two of them are counterfeit.
The genuine coins weigh the same, the counterfeit ones
too, but they are lighter than the genuine ones. How can one determine, in
three weighings on a balance scale without
weights, whether the counterfeit coins
lie next to each other or not?

The solution of this problem is given in the article
by A. Gribalko and K. Knop in this issue of the magazine.

F2837. Two small soft balls
of mass m each are fixed by three
weightless inextensible threads
between two vertical walls in a gravitational
field (Fig. 1). The distance between the
walls is 3d, the lengths of the threads attached
to the walls are d, and the length of the thread
between the balls is 2d. From a height h, measured
from the middle of the horizontal thread,
another similar ball falls, to which
a hook is attached. Passing next to the horizontal thread, the ball catches
on the thread with the hook. Determine the tensions
in the threads at this moment. The acceleration
of free fall is g.

The speed of the falling ball at the moment
when it catches on the horizontal
thread is v = $\sqrt{2gh}$. Consider the motion
of one of the balls hanging on
the threads (in Figure 2, the left one). It moves in a circle with its centre at the point where the thread is attached to the left wall. The projections

of the velocities of the left and central balls
onto the horizontal thread must be equal. The velocity of the central ball v is directed vertically downward. Consequently, the velocity of the left ball at the initial moment is zero. The normal component of the acceleration of the left ball is also zero, so there is only a tangential component $\vec{a}_\tau = \vec{a}$. We determine this quantity in two ways.

Method 1. Let us go to a frame of reference
moving downward with constant velocity $\vec{v}$ (Fig. 3). In it the left ball moves in a circle whose centre is the central ball. The normal component of the acceleration in this frame is directed along the thread and equals $a_n = v^2/d$. But the transition to an inertial frame of reference changes neither the magnitude nor the direction of the acceleration. Therefore $a_n$ is the projection of the acceleration $\vec{a}$ onto the horizontal thread:

$a_n = a \cos \alpha, \frac{v^2}{d} = a \cos 30^\circ, a = \frac{2v^2}{\sqrt{3}d}$.

Method 2. Let us go to the non-inertial frame of the left ball; then an additional inertial force $-m\vec{a}$ will act on the central ball (Fig. 4). Let us write Newton's second law for the central ball in projection onto the horizontal axis:

$m \frac{v^2}{d} = T_2 - ma \cos 30^\circ - T_2'$.

From this we get the same answer.
Now it is not hard to find the tensions $T_1$ in the side thread and $T_2$ in the horizontal thread. From Newton's second law for the left ball it follows that

$m \frac{v^2}{d} = T_2 - T_1 \sin 30^\circ$,

$m \frac{v^2}{\sqrt{3}d} = T_1 \cos 30^\circ - mg$.

⟦folio 26⟧

---
running_head:
folio:
---

From this we get
$$T_1 = \frac{2\sqrt{3}}{3} mg + \frac{2mv^2}{3d}, T_2 = \frac{\sqrt{3}}{3} mg + \frac{4mv^2}{3d}.$$
Substituting $v^2 = 2gh$, we finally get
$$T_1 = \frac{mg}{3}\left(2\sqrt{3} + 4\frac{h}{d}\right), T_2 = \frac{mg}{3}\left(\sqrt{3} + 8\frac{h}{d}\right).$$
A. Apolonsky

F2838. A thin tube of cross-sectional area $S$ is shaped like an inverted letter $\Pi$ (see figure). In the horizontal part of the tube there is a weightless piston, which is connected to the left wall by a spring. In the vertical arms of the tube two liquids are in equilibrium: in the left one a liquid of density $\rho_1$, and in the right one a liquid of density $\rho_2 < \rho_1$. The difference between the levels of the upper surfaces of the liquid in the vertical arms is $\Delta h$, and the spring is in its undeformed state. The stiffness $k$ of the spring is chosen in such a way that when liquid of density $\rho_1$ is added to the left arm the level difference $\Delta h$ remains constant throughout.
1) What is the stiffness $k$? A volume $\Delta V$ of liquid of density $\rho_2$ is added to the left part of the tube, and as a result the upper surfaces of the liquid in the vertical parts end up at the same level.
2) Determine what volume $\Delta V$ was added to the left arm.
The piston slides without friction. The liquid between the piston and the walls of the vessel is not compressed and does not spill out of the vessel. The volume of the spring may be neglected, the liquids do not mix and do not move into the other vertical arm. The acceleration of free fall is $g$.

Since both ends of the tube are open to the atmosphere, atmospheric pressure can be ignored. The equilibrium condition of the piston in the initial position has the form
$$\rho_1gh_1S = \rho_2gh_2S,$$
where $h_1$ and $h_2$ are the heights of the liquid column above the centre of the piston in the left and right parts respectively. When liquid of density $\rho_1$ is added to the left vessel, the piston shifts a distance $x$ to the right, and an elastic force begins to act on it. Let us write the equilibrium equation of the piston after some amount of liquid has been added:
$$\rho_1gH_1S = \rho_2gH_2S + kx.$$
After the piston is displaced by a distance $x$, the liquid level in the right part also rises by $x$, so
$$\rho_1g(h_1 + y)S = \rho_2g(h_2 + x)S + kx,$$
where $y$ is the height by which the liquid level in the left vessel has risen. For the height difference $\Delta h$ to remain constant, $y$ must equal $x$. Therefore
$$k = \left(\rho_1 - \rho_2\right)gS.$$
The equilibrium condition of the piston after a volume $\Delta V$ of liquid of density $\rho_2$ is added to the left part takes the form
$$\rho_1g(h_1 - x)S + \rho_2gzS = \rho_2g(h_2 + x)S + kx.$$
For the upper surfaces of the liquid to coincide, the height $z$ of the liquid of density $\rho_2$ added to the left arm must equal $\Delta h + 2x$. Then, taking into account the spring stiffness found,
$$x = \frac{\rho_2\Delta h}{2\left(\rho_1 - \rho_2\right)}.$$
Let us check that when the piston moves a distance $x$, liquid of density $\rho_1$ remains in the left vertical part of the tube. From the equilibrium condition of the piston in the initial moment
$$\rho_1gh_1S = \rho_2g(h_1 + \Delta h)S$$
we get
$$h_1 = \frac{\rho_2\Delta h}{\rho_1 - \rho_2}, h_1 > x.$$
The volume of the added liquid can be found by the formula
$$\Delta V = S\left(\Delta h + 2x\right),$$

⟦folio 27⟧

---
running_head:
folio:
---

from which we get
$$\Delta V = \frac{\rho_1 \Delta h S}{\rho_1 - \rho_2}.$$
A. Vergunov

F2839. An ideally flexible, uniform, inextensible chain of constant linear density, of mass m and length L, is suspended by a short thread from a fixed point A (Fig. 1,a). At some moment the thread is burnt through, and the chain begins to be pulled by its lower end with a constant force F in the direction of the point A (Fig. 1,b).
1) With what acceleration of magnitude $a_0$ does the upper end of the chain begin to move immediately after the thread is burnt through?
2) After what time τ after the thread is burnt through will the whole chain be straightened out again?
3) Determine the speed v of the chain immediately after it straightens.
4) How much heat Q is released during the time τ?
5) Determine the tension T of the chain at the point B located at its middle, after the chain has straightened.
The acceleration of free fall is g. Air resistance may be neglected. The dimensions of the links in the chain are much smaller than its length. Assume that collisions of the links in the chain are inelastic.

After the thread is burnt through, the length of the vertical section of the chain, to whose end the force F is applied, will increase. The other section of the chain, which is shortening in length, will move only under the action of gravity, so the magnitude of the acceleration of the upper end of the chain immediately after the burning through and until the chain is completely unfolded is
$$a_0 = g.$$
By the theorem on the motion of the centre of mass, the acceleration of the centre of mass of the chain in projection onto the y axis (Fig. 2) is
$$a_y = \frac{mg - F}{m} = g - \frac{F}{m}.$$

During the time τ the centre of mass of the chain is displaced along the y axis by $\frac{a_y \tau^2}{2}$. The upper end of the chain during the time τ moves a distance $\frac{g \tau^2}{2}$, so
$$L + \frac{a_y \tau^2}{2} = \frac{g \tau^2}{2}.$$
Taking into account the relations obtained,
$$\tau = \sqrt{\frac{2Lm}{F}}.$$
The answer to the same question can be obtained in another way. Let us go from the laboratory frame to a non-inertial frame falling downward without initial velocity with the acceleration of free fall g. In this frame the initially stationary chain is set in motion by the action of the single force F alone.
And the sum of the gravity and inertial forces acting on any small element is zero. In this case the centre of mass of the chain moves, by the theorem on the motion of the centre of mass, with acceleration $a' = F/m$ and in the time τ covers the distance L. Hence $\tau = \sqrt{\frac{2L}{a'}}$, which gives the same answer.
After the time τ all parts of the chain move with the same velocity, equal to the velocity of its centre of mass. Consequently, $v = |v_y| = |a_y| \tau$, i.e.
$$v = |g - \frac{F}{m}| \sqrt{\frac{2Lm}{F}}.$$

⟦folio 28⟧

---
running_head:
folio:
---

The answer to this part can also be obtained by going over to a non-inertial frame of reference. The velocity in this frame immediately after the chain unfolds is
$$v' = a'\tau = \frac{F}{m} \sqrt{\frac{2Lm}{F}} = \sqrt{\frac{2FL}{m}}$$
and is directed upward. At this moment the chosen frame moves downward with velocity
$$v_c = g\tau = g \sqrt{\frac{2Lm}{F}}.$$
On going back to the laboratory frame, with the velocity addition law we get
$$v_y = v_c - v' = \left( g - \frac{F}{m} \right) \sqrt{\frac{2Lm}{F}}.$$
Hence $v = |v_y|$.
The work $A_F$ of the force $F$ equals the sum of the change of the mechanical energy $\Delta E_{\text{mech}}$ of the chain and the heat $Q$ released:
$$A_F = \Delta E_{\text{мек}} + Q,$$
where
$$A_F = F \left( L - \frac{a_y \tau^2}{2} \right), \Delta E_{\text{мек}} = \frac{mv^2}{2} - mg \frac{a_y \tau^2}{2}.$$
From this we find
$$Q = FL.$$
In the non-inertial frame, by the moment the chain is completely unfolded the point of application of the force $F$ will have moved by $2L$, so its work is $2FL$. The change in the kinetic energy of the chain is
$$\frac{mv'^2}{2} = FL.$$
Taking this into account we find the heat released:
$$Q = 2FL - FL = FL.$$
After the chain has straightened, single out the lower thread (below the point $B$) of mass $m/2$ and write for this section the theorem on the motion of the centre of mass in projection onto the $y$ axis:
$$\frac{m}{2} a_y = \frac{m}{2} g - T.$$
In the end we get
$$T = \frac{F}{2}.$$
Considering the motion in the non-inertial frame, the force acting on the lower half of the chain after it unfolds is
$$T = \frac{m}{2} a' = \frac{F}{2}.$$
A. Kireev
F2840. Consider two processes $A$ and $B$, in each of which a model of a monatomic ideal gas is quasi-statically taken from state 1 with volume $V$ and temperature $T$ to state 2 with volume $2V$ and temperature $2T$ in such a way that throughout the process the temperature of the gas does not decrease and no heat is removed from the gas. Process A is carried out in such a way that the heat supplied to the gas is the maximum possible under the given conditions, while in process B the heat is the minimum.
1) Determine the maximum $V_A^{\max}, V_B^{\max}$ and minimum $V_A^{\min}, V_B^{\min}$ values of the volume of the gas in each of these processes.
2) What are the quantities of heat $Q_A$ and $Q_B$ supplied in each process?
Through any point corresponding to a state of the gas in $pV$ coordinates there passes exactly one isotherm. Isotherms do not intersect one another, and isotherms lying higher correspond to higher temperatures. In passing from state 1 to state 2 the point corresponding to the state of the gas cannot move from "upper" isotherms to "lower" ones, since the temperature of the gas does not decrease, and the trajectory of the process lies between the isotherms passing through these points.
If we now consider in the same way the family of adiabats on the same $pV$ plane, then the point corresponding to the state of the gas cannot move from "upper" adiabats to "lower" ones, since no heat is removed from the gas, and so the trajectory of the process lies between the adiabats passing through points 1 and 2.
Let us show that the maximum heat in such a process is supplied to the gas if it is first transferred adiabatically

⟦folio 29⟧

---
running_head:
folio:
---

from state 1 to state 3, and then isothermally from state 3 to state 2 (see figure). Consider the cycle 1-3-2-1, assuming the transition from state 2 to state 1 to be arbitrary, lying inside the curvilinear quadrilateral 1-3-2-4-1. The work in this cycle equals the difference between the heat $Q_{132}$ supplied on the section 1-3-2 and the heat $Q_{21}$ removed in the transition 2-1. Since the work is positive,
$$Q_{132} > Q_{21}.$$
Since the process 2-1 was chosen arbitrarily (subject to the restrictions on heat supply and temperature change stated in the conditions), the quantity $Q_{132}$ corresponds to the maximum value of the heat that can be supplied in such a transition. It can be shown similarly that the minimum possible heat corresponds to the process in which the gas first expands isothermally from state 1 to state 4, and then is compressed adiabatically, passing from state 4 to state 2.
Let us give an analysis of the nature of the processes $A$ and $B$ in another way, using the concept of entropy. The processes $A$ and $B$ proceed so that throughout the process the temperature of the gas does not decrease and no heat is removed from the gas, so the entropy in these processes cannot decrease. The heat supplied $\delta Q$ and the change of entropy $dS$ are related by
$$\delta Q = TdS.$$

Process $A$ proceeds with the maximum possible heat supplied, so in this process all the heat supplied must be transferred at the maximum possible temperature, which corresponds to the process in which the gas is first compressed isothermally from state 1 to state 3, and then expands isothermally, passing from state 3 to state 2. Process $B$ proceeds with the minimum possible heat supplied, so in this process all the heat supplied must be transferred at the minimum possible temperature, after which the system must be brought to state 2 without heat supply. This corresponds to the process in which the gas first expands isothermally from state 1 to state 4, and then is compressed adiabatically, passing from state 4 to state 2.
Let us go on to compute the volumes corresponding to the points 3 and 4. The equation relating the variables $T$ and $V$ in an adiabatic process has the form
$$TV^{\gamma-1} = \text{const},$$
where $\gamma$ is the adiabatic exponent. For a monatomic ideal gas $\gamma = 5/3$ and $TV^{2/3} = \text{const}$. For process $A$
$$TV^{2/3} = 2T\left(V_{A}^{\min}\right)^{2/3}, V_{A}^{\min} = \frac{V}{2\sqrt{2}}.$$
Obviously $V_{A}^{\max} = 2V$. For process $B$
$$2T \cdot (2V)^{2/3} = T\left(V_{B}^{\max}\right)^{2/3}, V_{B}^{\max} = 4\sqrt{2}V.$$
Of course, $V_{B}^{\min} = V$.
Heat in these processes is supplied on the isotherms. The heat in an isothermal process equals the work of the gas. For process $A$
$$Q_{A} = 2vRT \ln \frac{V_{2}}{V_{3}} = 5vRT \ln 2,$$
for process $B$
$$Q_{B} = 2vRT \ln \frac{V_{4}}{V_{1}} = \frac{5}{2}vRT \ln 2.$$
A. Apolonsky
