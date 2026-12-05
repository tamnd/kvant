---
id: 2025-11-12-kostin-zadacha-shutka-6c53473e
issue: kvant_2025_11-12
year: 2025
number: 11-12
title: A Joke Problem
authors:
  - Костин С. В.
rubric: raznoe
page_first: 16
page_last: 26
page_labels: 14, 20, 22, 23, 24
lang: en
source: kvant_digital
extraction: vision
content_sha256: ab7a6ac22ae4fcac5040fcc1d272d2352720695004b9f07143f2c4e8188dcec3
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/11-12/articles/05_kostin-zadacha-shutka-6c53473e.md
source_content_sha256: c8704c1771db94e10c68402ad4f70b283d8f4b3eb0c918871363b57e1110f694
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 14⟧

Joke problem
Using two pluses, three minuses and four ones,
obtain the number 2026, the number of the coming year.
S. Kostin

⟦folio none⟧

---
running_head:
folio:
---

With the first move we ask about the polynomial $x^{2027}$.
The equation $P(x) = x^{2027}$ necessarily has at least one real root, since the roots of this equation are the roots of the polynomial $x^{2027} - P(x)$ of odd degree. From the last move we can indicate such an $a$ that for $x > a$ we have $P(x) < x^{2027}$ (indeed, for $a$ one can take the largest root of our equation).
Similarly, with the second move we ask about the polynomial $-x^{2027}$. From the last two moves we will know such an $M$ that for all $x > M$ we have $-x^{2027} < P(x) < x^{2027}$.
Using this information, for the third move we choose a polynomial $Q$ such that the equation $P(x) = Q(x)$ will have at least 2026 roots. Then, after we are told these roots $x_1 < x_2 < ... < x_{2026} < ...$, we recover $P$ as the unique polynomial of degree $\leq 2025$ taking at the point $x_i$ the value $Q(x_i)$.
(Such a polynomial $P$ is indeed unique: if there were another polynomial $P_1$ with this property, then the nonzero polynomial $P - P_1$ of degree $\leq 2025$ would have at least 2026 roots, a contradiction.)
In choosing $Q$ we use the following well-known fact: for any numbers $x_1 < x_2 < ... < x_n$ and $y_1 < y_2 < ... < y_n$ there exists a polynomial $R$ such that $R(x_i) = y_i$ for all $i = 1, 2, ..., n$. (Such a polynomial $R$ can be constructed as the interpolating Lagrange polynomial; in fact there is a unique such polynomial of degree $\leq n - 1$.)
So, let us describe how we choose $Q$ (knowing that for $x > M$ we have $-x^{2027} < P(x) < x^{2027}$). Let $x_1 < x_2 < ... < x_{2027} -$ be any numbers greater than $M$; also put
$$y_i = (-1)^i x_i^{2027}$$ for $i = 1, 2, ..., 2027$.
Let $Q$ be such that $Q(x_i) = y_i$ for all the chosen $x_i$ and $y_i$, $i = 1, 2, ..., 2027$. The $y_i$ are chosen so that for even $i$ we have $Q(x_i) > P(x_i)$, and for odd $i$ we have $Q(x_i) < P(x_i)$. Then at the ends of each interval $(x_i; x_{i+1})$ (where $i = 1, 2, ..., 2026$ the polynomial $P - Q$ takes values of different signs, and therefore (by the intermediate value theorem for continuous functions) has a root in the interval $(x_i; x_{i+1})$. Thus we have proved what was required: the equation $P(x) - Q(x) = 0$ (or, equivalently, $P(x) = Q(x)$) has at least 2026 roots. This solves the problem.
It can be proved that two moves will not be enough to recover the polynomial with certainty.
K. Sukhov, L. Shatunov

M2857*. Four sages stand in a row, each seeing only those behind him in the row, i.e. the first sees the other three, the second sees the third and the fourth, and the third sees only the fourth. A devil has 100 hats, numbered from 1 to 100; he puts one hat on each sage and hides the remaining 96 hats. After this each sage (in turn: first the first, then the second, and so on) says a number aloud, trying to guess the number of his own hat. The numbers named must not repeat. When all the sages have spoken, they take off their hats and check who guessed. Can the sages act so that at least three of them guess?

Answer: they can.
Consider the complete graph on 100 vertices, in which we associate one vertex with each possible hat number. The edges of this complete graph can be coloured in 99 colours so that the edges of each colour form a perfect matching (i.e. 50 edges with no common vertices). Let the sages fix this colouring of the edges in advance.
Denote by $a_1, a_2, a_3, a_4$ the hat numbers of the sages. The first and second sages see the numbers $a_3$ and $a_4$, and so know the colour of the edge $a_3a_4$. Suppose, say, that this edge is red. The first sage names the number of the vertex $a'_1$ that is joined by a red edge to the vertex $a_2$ (and most likely he will not guess his own number $a_1$). The second hears the number $a'_1$ and names (the unique) number of the vertex joined to $a'_1$ by a red edge, and so he guesses the needed number $a_2$.

⟦folio 20⟧

---
running_head:
folio:
---

The remaining two, by the conditions, the named numbers $a_1'$ and $a_2$, understand that the edge $a_3a_4$, like the edge $a_1'a_2$, is red. The third sage, seeing the number $a_4$, names the number $a_3$, after which the fourth, hearing $a_3$, names $a_4$. Both also guessed.

K. Kokhas, A. Lamyshev

Ph2861. Exactly at noon a motor boat and a rowing boat set out from pier A to pier B downstream. The speeds of the motor boat and of the rowing boat relative to the water are $v_1 = 40$ km/h and $v_2 = 25$ km/h respectively. The speed of the river current is $u = 5$ km/h. When the motor boat had covered a third of the whole way, a thick fog descended on the river, because of which the captain of the motor boat decided not to take risks and switched off the engine. The boat continued on its way downstream without touching the bank. The drift in the fog lasted 30 min, until the fog cleared. After that the motor boat, without changing its direction of motion, continued on its way with its original speed relative to the water. All this time the oarsman went on rowing the boat at his own risk, without reducing speed. The motor boat and the rowing boat arrived at pier B at the same time.
a) At what time did the motor boat and the rowing boat reach pier B?
b) What was the maximum distance (along the river) between the motor boat and the rowing boat during the motion?

Let us introduce notation: $t_1$ is the time of motion before the fog, $t$ is the time of motion in the fog, $t_2$ is the time of motion after the fog. According to the conditions of the problem, we obtain the following system of equations:

$$\begin{align*}
(v_1 + u)t_1 &= \frac{1}{3}(v_2 + u)(t_1 + t + t_2), \\
(v_1 + u)(t_1 + t_2) + ut &= (v_2 + u)(t_1 + t + t_2).
\end{align*}$$

To simplify the calculations we substitute the numerical values of the speeds. After simple transformations the system of equations takes the form

$$\begin{align*}
7t_1 - 2t_2 &= 2t, \\
3t_1 - 3t_2 &= 5t.
\end{align*}$$

Solving the system, we find

$$t_1 = \frac{16}{27}t, t_2 = \frac{29}{27}t.$$

Taking this into account, we find the whole time of motion from pier A to pier B:

$$T = t_1 + t + t_2 = \frac{8}{3}t = 80 \text{ min} = 1 \text{ h} 20 \text{ min}.$$

Consequently, the motor boat and the rowing boat will reach pier B at 13:20.

At the moment when the fog descended on the river, the distance between the motor boat and the rowing boat was

$$s_1 = (v_1 - v_2)t_1 \approx 4,4 \text{ km},$$

and when the fog cleared it was

$$s_2 = v_2(t_1 + t) - v_1t_1 \approx 8,1 \text{ km}.$$

Thus the maximum distance between the motor boat and the rowing boat during the motion was approximately 8.1 km.

D. Podlesny, A. Bychikov

Ph2862. A cone of mass m with apex angle 2α was rolled from a sheet of paper in the shape of a circular sector. The cone is placed on the horizontal surface of a table, and the paper does not slip. There is no friction between the paper and the table. So that the cone does not fall apart under the action of gravity, a pair of forces of magnitude F, directed tangentially to the circle of the base of the cone (see figure), is applied to the edges of the paper lying along the line of the cut. The mass distribution over the sheet is considered uniform. Neglecting all effects connected with bending, find the force F.

Solution 1. Let us apply the method of virtual displacements: imagine that the cone is slightly compressed. Since energy is conserved, we have

$$\Delta A_F + \Delta A_N = \Delta W,$$

where $\Delta A_F$ is the work of the external forces, $\Delta A_N$ is the work of the support reaction forces, and $\Delta W$ is the change of potential energy. The normal reaction forces of the support do no work

⟦folio 22⟧

---
running_head:
folio:
---

of the sector equals $\Delta\theta = 2\pi/n$, then for small $\Delta\theta$ the projection of the forces equals $F\Delta\theta$.
Since the cone and each of its sectors are at rest, we write the condition of equilibrium of moments for an arbitrary sector about the axis passing through the apex of the cone and perpendicular to the bisector of its central angle:
$$\Delta m g \cdot \frac{2 R}{3} + F \Delta\theta \cdot H = \Delta N \cdot R.$$
Finally we obtain
$$F = \frac{m g}{6 \pi} \mathrm{tg} \alpha.$$
E. Kuznetsov

Ph2863. An L-shaped tube was completely filled with mercury, as shown in Figure 1. The length of each arm of the tube is

Fig. 1

$L = p_0 / (3 \rho g)$, where $p_0$ is atmospheric pressure, $\rho$ is the density of mercury, $g$ is the acceleration of free fall. The tube begins to be moved horizontally with a slowly increasing acceleration $a$. The cross-section area of the tube $S$ is small ($\sqrt{S} \ll L$). The pressure of mercury vapour can be neglected.
a) Determine the volume of mercury that has flowed out of the tube when the acceleration becomes equal to $g$. What is the pressure of the mercury at the left end of the horizontal part of the tube at that moment?
b) Calculate the total volume of air in the tube at an acceleration equal to 3g.
Give a schematic drawing of the distribution of mercury in the tube.
c) Answer the questions of part b) for the case $a = 4g$.

One way to find the amount of mercury that has flowed out is to go over to the non-inertial frame of reference of the tube and introduce an effective acceleration of free fall. Then the levels of equal pressure in the vessel are perpendicular to $\vec{g}_{\exists\phi}$. The mercury will flow out through the right arm, and its upper point will correspond to atmospheric pressure. Because of the outflow of mercury, the level of mercury in the left arm will fall. Draw from the upper point of the right arm a line perpendicular to $\vec{g}_{\exists\phi}$ (Fig. 2). The intersection of this line with the left arm will correspond to the level of atmospheric pressure in the left arm, i.e. to the boundary between the mercury and the atmosphere. It is easy to see from geometric considerations that the drawn line passes through the intersection of the left vertical arm and the horizontal part of the tube. Hence the volume of mercury that has flowed out of the tube in this case equals

$V_1 = SL$.

Let us calculate the pressure in the lower left corner of the tube through the pressure drop in the left horizontal part of the tube:

$p = p_0 - \rho a L = 3 \rho g L - \rho g L = 2 \rho L > 0$.

Note that separation of the mercury from the corner of the tube at this place can occur only when the pressure falls to 0. This is possible when the acceleration of the tube reaches

$a_{\kappa p} = \frac{p_0}{\rho L} = 3 g = a_2$.

Then for accelerations of the tube from $a_1 = g$ to $a_2 = 3 g$ no separation occurs.

When the acceleration $a_1$ is exceeded, the column of mercury in the horizontal arm breaks into two parts at the place of connection with the left vertical arm of the tube. The cavity formed fills with air. Figure 3 shows the arrangement of the mercury in the tube at the acceleration $a_2$. It is not difficult to calculate geometrically that the length of the part of the horizontal section filled with air will be

$l_2 = \frac{2}{3} L$.

⟦folio 23⟧

---
running_head:
folio:
---

Then the total volume of air in the tube at this acceleration is
$$V_{\text{в2}} = \left(L + l_2\right) S = \frac{5}{3} L S.$$
When the acceleration becomes greater than $a_2$, the mercury separates from the left end of the tube.
When the acceleration $a_3 = 4g$ is reached, a column of mercury of length
$$l_{\text{лев}} = \frac{p_0}{\rho a_3} = \frac{3\rho g L}{4\rho g} = \frac{3L}{4}.$$
must remain in the left horizontal part of the tube.
In the remaining quarter of the tube there will be vacuum. Let us calculate what the total length of the mercury column in the horizontal part of the tube will be. For this we find the pressure difference between the upper right end of the tube and the lower left one:
$$p_0 = -\rho g L + \rho a_3 l_{\text{гор}} = -\rho g L + 4\rho g l_{\text{гор}}.$$
Hence the total length of the mercury column in the horizontal part of the tube will be
$$l_{\text{гор}} = \frac{p_0 + \rho g L}{4\rho g} = \frac{3\rho g L + \rho g L}{4\rho g} = L.$$
In accordance with the results obtained, one can suppose the arrangement of the mercury in the tube at this acceleration to be as shown in Figure 4. The initial pressure of the air in the horizontal column is $p_0 = 3\rho g l$, and the final one is $4\rho g l$. In accordance with the Boyle–Mariotte law, the length of the air column should be equal to
$$l_3 = \frac{p_0}{4g L} l_2 = \frac{3}{4} \frac{2}{3} L = \frac{L}{2}.$$
However, in the supposed arrangement of the mercury in the tube the length of the air column in the horizontal part is $3L/4$, and a contradiction is observed. If we admit that at the acceleration $4g$ the distribution of mercury shown in Figure 4 was established, then the column of mercury in the horizontal part of the tube will break into two parts at the place where the left vertical arm of the tube joins its horizontal part. Since the acceleration of the tube changes gradually, the process of breaking the horizontal mercury column into parts will proceed continuously. The distribution of mercury in the tube satisfying all the conditions described is shown in Figure 5.
The total length of the air columns between the drops of mercury in the horizontal part of the tube is $l_{\text{мк}} = L/4$. Then the total volume of air in the tube will be
$$V_{\text{3в}} = \left(l_3 + L + l_{\text{мк}}\right) S = \frac{7}{4} L S.$$
It should be noted that with a further, even small, increase of acceleration the mercury begins to flow out quickly from the right arm. Then a small increase of it in the vertical arm will lead to a decrease of the pressure of the vertical column of liquid, while the pressure in the horizontal part of the tube will not change.
Yu. Chernikov
Ph2864. The Newtonian reflector is the mirror analogue of the Keplerian telescope. A concave spherical mirror $M_1$ (Fig. 1), which is the objective of the reflecting telescope, forms in the focal plane a real image of the celestial light. This image is viewed through an eyepiece $L$, the role of which is played by an ordinary lens. The figure also shows a flat secondary mirror $M_2$. The mirror deflects the converging beam of light reflected from the concave mirror to the side.

⟦folio 24⟧

---
running_head:
folio:
---

a) Let the radius of the spherical mirror be R, and the focal length of the lens be F. What is the angular magnification of the instrument?
Hint. The angular magnification γ of an optical instrument intended for observing distant objects is the ratio γ = α'/α, where α' is the angle at which the object under observation is seen through the eyepiece, and α is the angle of view of the same object with the naked eye.
b) One of the largest telescopes in the world, at the Special Astrophysical Observatory of the RAS (built on the Newtonian scheme), has a focal length F = 300 m. What is the maximum permissible angle of swing of the telescope φ_max, due to vibration of the observatory foundation, at which the resolving power of the film δ = 50 lines/mm is still fully used when photographing astronomical objects? When photographing, the film is placed in the focal plane of the objective, using an exposure of up to several minutes.
c) Suppose that because of construction work being carried out near the observatory the telescope oscillates with an amplitude of 10^-6 rad. What will be the size of the image on the film if the angular size of the source is 10^-7 rad?

a) When observing a distant object, the objective forms its real image in its focal plane. This image is viewed through the eyepiece as through a magnifying glass. If the focal planes of the objective and the eyepiece coincide, then a parallel incident beam goes over into a parallel outgoing beam, but travelling, generally speaking, at a different angle to the main
