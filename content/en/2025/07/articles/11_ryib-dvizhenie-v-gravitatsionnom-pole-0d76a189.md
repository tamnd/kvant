---
id: 2025-7-ryib-dvizhenie-v-gravitatsionnom-pole-0d76a189
issue: kvant_2025_7
year: 2025
number: "7"
title: Motion in a Gravitational Field
authors:
  - Рыб К. А.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 49
page_last: 66
page_labels: 48, 49, 53, 55, 56, 57, 58, 62, 63, 64
lang: en
source: kvant_digital
extraction: vision
content_sha256: 031930b7ac167598d0643676d21d40058774032a40fbd1f0e93c218a82d556b7
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/07/articles/11_ryib-dvizhenie-v-gravitatsionnom-pole-0d76a189.md
source_content_sha256: 5b1232d1451b870840c670f852d86e3d60d2baf4734f87d88b228fb09a32f9ed
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Motion in a
gravitational
field
K. Ryb

GRAVITATIONAL INTERACTIONS have a definite effect on the motion of a body in space. The law of universal gravitation and the laws of dynamics make it possible to establish the character of the motion of celestial bodies, to explain the dynamics of star systems, to calculate the trajectories of spacecraft, and to estimate the masses of celestial bodies. Their consequence is the empirical laws of planetary motion, the laws of Kepler. Important generalizations called integrals of motion are also obtained on their basis.

Let us dwell on some key generalizations and consequences that form the basis of the description of motion in a central force field. In the gravitational interaction of two bodies, their centre of mass is taken as the centre of gravitation, and the pole, i.e. the origin of the radius vector describing the motion, is attached to it. When the masses of the bodies differ by several orders of magnitude, the centre of gravitation is taken to be the centre of mass of the massive body, and the reference frame attached to it is taken to be inertial. The force of gravitation acting on the second body and the radius vector describing its motion are collinear vectors. Their vector product, which gives the moment of the force, is equal to zero. And, in accordance with the equation of dynamics of rotational motion, the angular momentum of the second body relative to the centre of gravitation turns out to be constant:

$$\vec{M} = \left[ \vec{r} \times \vec{F} \right] = 0, \quad \vec{M} = \frac{d\vec{L}}{dt} = 0,$$

$$\vec{L} = \left[ \vec{r} \times m\vec{v} \right] = \text{const}, \quad \left[ \vec{r} \times \vec{v} \right] = \text{const}.$$

The product $$\vec{r} \times \vec{v} = \vec{s}_0$$ is called the sectorial velocity $$\vec{s}_0 = 2\vec{S}_t$$, where $$S_t$$ is the area swept per second by the radius vector

DOI: https://doi.org/10.4213/kvant20250706

of a body moving in a central field. The constancy of $$S_t$$ is the content of Kepler's second law. The result obtained is called the area integral. In essence it expresses the law of conservation of angular momentum, since $$L = 2mS_t$$.

If we introduce the impact parameter $$b = r\sin \alpha$$, i.e. the length of the perpendicular drawn from the centre of gravitation to the direction of the momentum vector, then our result in scalar form for two points of the trajectory will read:

$$v_0b_0 = v_1b_1 = 2S_t = \text{const.}$$

The conservative character of the gravitational field makes it possible to introduce an energy characteristic of the field and one more integral of motion, the energy integral. Let us multiply term by term the basic equation of dynamics for the gravitational field $$m\frac{dv}{dt} = \frac{GMm}{r^2}$$ by the expression $$v = \frac{dr}{dt}$$ and carry out the transformation. As a result we obtain

$$\frac{d}{dt}\left(\frac{v^2}{2} - \frac{GM}{r}\right) = 0, \quad \frac{v^2}{2} - \frac{GM}{r} = E_0 = \text{const.}$$

The second term expresses the potential energy per unit mass of the body in the gravitational field, i.e. the gravitational potential, and the whole expression is the law of conservation of energy. In general form, for two points of the trajectory we can write

$$\frac{mv_1^2}{2} - \frac{GMm}{r_1} = \frac{mv_2^2}{2} - \frac{GMm}{r_2}.$$

The total energy of a body of unit mass determines the character of the orbit. For an elliptical orbit with semi-major axis $$a$$ it is equal to

$$E_0 = -\frac{GM}{2a}.$$

With this taken into account, the energy integral takes the form

$$v^2 = GM\left(\frac{2}{r} - \frac{1}{a}\right).$$

It relates the speed of the body at a given distance from the centre of gravitation to the semi-major axis of the orbit and is widely used in calculating trajectories.

We give a derivation of the total energy of a body of unit mass on an elliptical orbit, using both integrals of motion. Let us write the area integral for the points of pericentre and apocentre, where the velocities are perpendicular to the radius vector:

⟦folio 48⟧

---
running_head:
folio:
---

$$v_1 r_1 = v_2 r_2 = S, \quad v = \frac{S}{r},$$

$$\frac{v^2}{2} - \frac{GM}{r} = E_0, \quad r^2 + \frac{GM}{E_0} - \frac{S^2}{2E_0} = 0.$$

The two roots of the last equation correspond to the distances to the apocentre and the pericentre, $r_1$ and $r_2$. The sum of these distances is

$$r_1 + r_2 = 2a,$$

where $a$ is the semi-major axis of the orbit. But by Vieta's theorem $r_1 + r_2 = -\frac{GM}{E_0}$. Then $E_0 = -\frac{GM}{2a}$ is the total mechanical energy per unit mass in the gravitational field on an elliptical orbit.

The basic equation of dynamics and the law of universal gravitation give the grounds for Kepler's third law. For circular orbits this is not difficult. Indeed,

$$m_{\text{cp}} a_{\text{cp}} = \frac{GMm}{r^2}, \quad a_{\text{cp}} = \frac{4\pi^2}{T^2} r, \quad \frac{T^2}{r^3} = \frac{4\pi^2}{GM}.$$

Since $M$ is the mass of the Sun, the left-hand side of the last equality is the same for all planets. Taking into account the motion of the gravitational system about the centre of mass allowed Newton to introduce a correction. The generalized law for elliptical orbits has the form

$$\frac{T^2}{a^3} \left( m_1 + m_2 \right) = \frac{4\pi^2}{G}.$$

The ratio of the square of the sidereal period of revolution of two bodies to the cube of the mean distance between them, multiplied by the sum of the masses of both bodies, is a constant quantity. This refinement makes it possible to determine the sum of the masses of revolving bodies, for example double stars or planets with their satellites.

Depending on the total energy, a body in a central force field moves along an ellipse, a parabola or a hyperbola. Such trajectories, called curves of the second order, are described by the equations of conic sections.

Let us write the equation of an ellipse in polar coordinates with the pole at a focus of the curve:

$$r(\varphi) = \frac{p}{1 + e \cos \varphi}.$$

Here $p$ is the parameter, $e$ is the eccentricity of the ellipse, and $\varphi$ is the true anomaly, i.e. the angle at the focus between the direction to the pericentre and the position of the material point.

Let us make the parameter precise: $r = p$ at $\varphi = \frac{\pi}{2}$. If $\varphi = 0$, then $p = r_\pi (1 + e)$, and if $\varphi = \pi$, then $p = r_a (1 - e)$. Thus,

$$r_\pi + r_a = 2a \text{ and } p = a \left(1 - e^2\right),$$

and the equation of the ellipse takes the form

$$r(\varphi) = a \frac{1 - e^2}{1 + e \cos \varphi}.$$

Since the distance from the centre of the ellipse to the focus (Fig. 1) is $OF = ea$, the semi-minor axis is $b = a \sqrt{1 - e^2}$. The area of the ellipse is $S = \pi ab$, or $S = \pi a^2 \sqrt{1 - e^2}$. From the area and the period the sectorial velocity can be expressed.

Some properties and characteristics of a hyperbolic orbit we shall consider in the analysis of specific problems.

Problem 1. A flow of cosmic dust particles with concentration $n$ and mean mass $m_0$ moves towards the Earth, having relative velocity $v_0$ at a considerable distance from the Earth. What mass of cosmic dust will fall onto the Earth in time $t$?

If the impact parameter $r_0$ is known, at which gravitational capture of particles takes place, then the mass of captured matter is determined by the volume of a cylinder with base radius $r_0$ and the dust density $\rho = m_0 n$:

$$\Delta m = m_0 n \pi r_0^2 v_0 t.$$

The impact parameter $r_0$ is determined by the greatest distance of particles from the axis of the flow at which they are attracted by the gravitational

⟦folio 49⟧

---
running_head:
folio:
---

field of the Earth, and the particle will touch the surface of the Earth at the pericentre, where $r_1 = R_3$ (here $R_3$ is perpendicular to $v_1$). Let us write the area integral and the law of conservation of energy for the two states:

$$r_0 v_0 = R_1 v_1, \frac{m_0 v_0^2}{2} = \frac{m_0 v_1^2}{2} - \frac{GM m}{R_1}.$$

We take into account that $\frac{GM m}{R_3^2} = g_0$. Therefore $v_1^2 = v_0^2 + 2g_0 R_3$ and the impact parameter is

$$r_0 = R_3 \sqrt{1 + \frac{2g_0 R_3}{v_0^2}}.$$

whence the mass of the falling matter is

$$\Delta m = m_0 n \pi R_3^2 \left(1 + \frac{2g_0 R_3}{v_0^2}\right) v_0 t.$$

Problem 2. A satellite moving in a circular orbit of radius $R_c$ was braked and began to move along an elliptical trajectory touching the surface of a planet of radius $R_\pi$ at the pericentre. Determine the time of fall of the satellite onto the planet. The mass of the planet is $M$.

The new orbit of the satellite is an ellipse with semi-major axis $a = \frac{R_c + R_\pi}{2}$, and the time of fall is half the period, i.e. $\tau = \frac{T}{2}$.

The period of motion along an ellipse is described by the equation

$$T^2 = \frac{4\pi^2}{GM} a^3.$$

Hence the time of fall is determined by the semi-major axis of the orbit:

$$\tau = \frac{\pi}{2} \left(R_c + R_\pi\right) \sqrt{\frac{R_c + R_\pi}{2GM}}.$$

Problem 3. A satellite of the Moon revolves in a circular orbit of radius $R = 3,4 \cdot 10^6$ m. A module separates from it and descends to the surface of the Moon along a semi-elliptical orbit. What velocity relative to the satellite must the module have at the moment of separation? The radius of the Moon is $R_\pi = 1,7 \cdot 10^6$ m, and the acceleration of free fall at its surface is 6 times smaller than at the surface of the Earth.

The module starts from the apocentre of an elliptical orbit with semi-major axis

$$a = \frac{1}{2} \left(R + R_a\right) = \frac{3}{2} R_\pi.$$

The speed of the module at the apocentre we find from the energy integral:

$$v_1 = \sqrt{\frac{GM}{R}} \cdot \sqrt{2 - \frac{R}{a}},$$

and the circular speed of the satellite is

$$v_c = \sqrt{\frac{GM}{R}}.$$

The velocity of the module is determined by the difference of the speeds:

$$v_{\text{rel}} = v_c \left(1 - \sqrt{2 - \frac{R}{a}}\right).$$

Since the acceleration of free fall at the surface of the Moon is $g_0 = \frac{GM}{R_\pi}$, then

$$v_c = \sqrt{\frac{g_0}{R}} R_\pi.$$

Therefore, taking into account the conditions of the problem, the relative velocity is

$$v_{\text{rel}} = \sqrt{\frac{g_0}{R}} \cdot R_\pi \left(1 - \sqrt{2 - \frac{4}{3}}\right) = 212 \text{ m/s}$$

and is directed opposite to the orbital velocity.

Problem 4. A space probe of mass $m$ moves around a planet of mass $M$ in an orbit with greatest distance from the centre of the planet $r_a$ and least $r_\pi$. What minimum energy must be imparted to the probe for it to leave the planet?

The gravitational field is conservative. The total mechanical energy of a body in motion remains constant, and negative for an elliptical orbit. To overcome the gravitational field of the planet, the total mechanical energy of the body must become non-negative. The energy integral for the original orbit has the form

$$v_r^2 = GM \left(\frac{2}{r} - \frac{1}{a}\right),$$

where $a = \frac{r_a + r_\pi}{2}$ is the semi-major axis of the orbit.

It follows that

$$\frac{mv_r^2}{2} - \frac{GM m}{r} = -\frac{GM m}{2a}.$$

This expression is the total energy of the satellite. The necessary minimum increment

⟦folio 53⟧

---
running_head:
folio:
---

Task 9. A spacecraft, performing a gravitational manoeuvre in the neighbourhood of Mars, goes onto a new heliocentric orbit, moving along which it reaches the asteroid belt at the point of aphelion. The point of entry onto the new orbit corresponds to the focal parameter of the orbit, the spacecraft moves towards the semi-minor axis of the orbit, and the period of motion along it is 10 years. At the point of entry it deploys solar panels of area 30 $m^2$ with efficiency 25%. Estimate the amount of solar energy the spacecraft receives during the flight. What is the eccentricity of the new orbit of the spacecraft?

We use the equation of an ellipse in polar coordinates:

$$r(\varphi) = \frac{p}{1 + e \cos \varphi},$$

where $p$ is the focal parameter, $e$ is the eccentricity, and $\varphi$ is the angle between the radius vector $r$ and the direction from the focus to the perihelion (the true anomaly). It follows from the equation that for $r_0 = p \cos \varphi_0 = 0$ and $\varphi_0 = \frac{\pi}{2}$, and for the point of aphelion $\varphi_k = \pi$. The period determines the semi-major axis of the orbit of the spacecraft $a_{\text{ka}}$ by Kepler's third law. And if $a_{\text{ka}}$ is expressed in astronomical units and $T$ in years, then $a_{\text{ka}} = T^{2/3} = 4,64$ a.u. The parameter $p$ is expressed through the semi-major axis: $p = a\left(1 - e^2\right)$, and it is equal to the heliocentric distance of Mars, i.e. $p = 1,52$ a.u. Then

$$e = \sqrt{1 - \frac{p}{a}} = 0,82.$$

For the semi-minor axis, $b = a\sqrt{1 - e^2} = 2,66$ a.u.

A solar panel turned towards the Sun, whose luminosity is $L = 3,86 \cdot 10^{26}$ W, receives from distance $r$ in a small interval of time the energy

$$dW = \eta S \frac{L}{4\pi r^2} \cdot dt,$$

(1)

where $\eta$ is the efficiency. The sectorial velocity of the radius vector of the spacecraft remains constant and equal to twice the area swept per second by the radius vector (Kepler's second law):

$$\vec{s} = \left[\vec{r} \times \vec{v}\right] \text{ and } \left[\vec{S}\right] = rv_n = r^2\omega,$$

where $\omega = \frac{d\varphi}{dt}$ is the angular velocity of the radius vector. Expressing the sectorial velocity through the period, we obtain

$$\omega = \frac{2\pi ab}{T} \cdot \frac{1}{r^2} = \frac{d\varphi}{dt},$$

whence

$$dt = \frac{Tr^2}{2\pi ab} \cdot d\varphi.$$

Substituting into (1), we obtain a proportional relation between the differentials:

$$dW = nS \frac{L}{4\pi r^2} \cdot \frac{Tr^2}{2\pi ab} \cdot d\varphi.$$

Passing to finite increments, we find the total energy received by the solar panel on the stretch of flight. Since $\varphi_{\text{tot}} = \pi - \frac{\pi}{2} = \frac{\pi}{2}$, for the stretch of flight

$$W_{\text{tot}} = nS \frac{LT}{16\pi ab}.$$

Taking into account that $1$ a.u. $= 1,5 \cdot 10^{11}$ m and $T = 31,56 \cdot 10^7$ s. To estimate the energy in joules, $a$ must be taken in metres and $T$ in seconds. Then

$$W_{\text{tot}} \approx 2 \cdot 10^9 \text{ J}.$$

Exercises

1. From the period of revolution of the Earth and the radius of the Earth's orbit, estimate the mass of the Sun. What is the mean density of solar matter, if the angular size of the solar disc as seen from the Earth is 32 arc minutes?

2. Two stars of approximately equal mass $m$ revolve about a common centre of mass. The distance between the stars is $R$. What is the period of revolution of the stars?

3. A spacecraft starts from the surface of the Earth. What minimum speed must it have after the start to reach the orbit of Mars of radius $r = 1,52$ a.u., if the influence of the atmosphere is neglected?

4. Halley's comet at the perihelion of its orbit was at a distance of 0.6 a.u. from the Sun. Its period of revolution is 76 years. To what distance from the Sun does the comet recede at aphelion?

⟦folio 55⟧

---
running_head:
folio:
---

6. There are three stationary point charges of equal magnitude, two of which are positive and one negative. At some point $A$, at a distance $l = 12$ cm from the negative charge, one of these charges creates an electric field of strength $\vec{E}_1$, another charge creates at the same point a field $\vec{E}_2 = \vec{E}_1$, and the third a field $\vec{E}_3 = 9\vec{E}_1$. Determine the distance $x$ (it differs from zero) between the positive charges.

7. A set of capacitors consists of two capacitors of capacitance $C_1 = 45$ pF and three capacitors of capacitance $C_2 = 90$ pF. All five capacitors are to be connected into a circuit with two terminals so that the equivalent capacitance between these terminals equals $C_0 = 60$ pF. Draw this circuit and give the calculation of its capacitance.

8. A solenoid and a conducting cylinder are placed coaxially at a large distance from each other. Initially a current flows in the solenoid and its magnetic energy is $W_1$, while in the cylinder there is no current and it approaches the solenoid with kinetic energy $K_1$. The solenoid is fixed and remains motionless. 1) How will the kinetic energy of the cylinder change as it moves? Justify the answer using physical laws. Neglect all forces other than electromagnetic. 2) Neglecting the electrical resistance of the solenoid and the cylinder, determine the kinetic energy of the cylinder when it has completely entered the solenoid. Assume that the solenoid and the cylinder have the same length, which is considerably greater than the radius of the solenoid. The radius of the cylinder is $n = 2$ times smaller than the radius of the solenoid.

Physics and Mathematics Olympiad of MIET
Grade 10

1. Figure 5 shows a graph depicting the trajectory of a body in flight, air resistance neglected. The $y$ axis is vertical, the $x$ axis is horizontal, the acceleration of free fall is $g = 10 \text{ m/s}^2$. Determine: 1) the time during which the $y$-coordinate of the body changes from 15 m to 20 m; 2) the maximum speed of the body.

2. Two blocks are joined by a light undeformed spring and rest on a horizontal table. A horizontal force $F$, which is slowly increased, is applied to the first block (Fig. 6). From the graph

Fig. 6

of the extension $\Delta x$ of the spring against the force $F$ (Fig. 7) find: 1) the mass of the first block; 2) the stiffness coefficient of the spring.

Fig. 7

The coefficient of friction for both blocks is $\mu = 0,4$, the acceleration of free fall is $g = 10 \text{ m/s}^2$.

3. A pendulum in the form of a light rod with two balls of small radius fixed on it can rotate freely about a horizontal axis perpendicular to the rod and passing through its end (Fig. 8).

A ball of mass $2m$ is fixed on the rod at a distance $l = 11$ cm from the axis, and a ball of mass $m = 0,1$ kg at a distance $3l$ from the axis. The rod is brought to the horizontal position and then released without a push. Determine: 1) the maximum kinetic energy of the pendulum; 2) the maximum speed of the ball of mass $m$ during the oscillations of the pendulum. Neglect friction and air resistance. The acceleration of free fall is $g = 10 \text{ m/s}^2$.

4. In a cylindrical vessel under a weightless piston that can slide without friction there is $v = 0,06$ mol of air at temperature $t_0 = 27 \text{ °C}$. The piston is connected to the bottom of the vessel by a thin initially unstretched rubber cord. The vessel is slowly heated. Figure 9 shows the graph of the gas pressure $p$

⟦folio 56⟧

---
running_head:
folio:
---

in the vessel against the distance $l$ between the piston and the bottom of the vessel in this process. Taking the universal gas constant equal to $R = 8,3$ J/(mol·K), determine: 1) the cross-sectional area of the vessel; 2) the elasticity coefficient of the cord.

5. Vasya, keen on physics and geography, decided to make a physics teaching aid out of a globe. He took wire, cut it into pieces and wound them round the globe along the equator, along the parallels $60^\circ$ north and south latitude, and also along two meridians passing through the points $0^\circ$ and $90^\circ$. Vasya measured the resistance $R_0 = 4$ Ohm of a single wire joining the poles of the globe. Then he soldered all the joints and crossings of the wires. Determine: 1) the resistance $R_1$ between the poles of the globe; 2) the resistance $R_2$ between the points lying on the equator with coordinates $90^\circ$ west and east longitude.

Grade 11

1. Figure 10 shows a graph depicting the trajectory of a body in flight, air resistance neglected. The $y$ axis is vertical, the $x$ axis is horizontal, the acceleration of free fall is $g = 10$ m/s². Determine: 1) the time during which the $y$-coordinate of the body changes from 20 m to 0; 2) the minimum speed of the body.

2. Two blocks are joined by a light undeformed spring and rest on a horizontal table. A horizontal force $F$, which is slowly increased, is applied to the first block (see Fig. 6). From the graph of the extension $\Delta x$ of the spring against the force $F$ (Fig. 11) find: 1) the mass of the first block; 2) the stiffness coefficient of the spring. The coefficient of friction for both

blocks is $\mu = 0,4$, the acceleration of free fall is $g = 10$ m/s².

3. A pendulum in the form of a light rod with two balls of small radius fixed on it can rotate freely about a horizontal axis perpendicular to the rod and passing through its end (Fig. 12). A ball of mass $3m$ is fixed on the rod at a distance $l = 28$ cm from the axis, and a ball of mass $m = 0,2$ kg at a distance $2l$ from the axis. The rod is brought to the horizontal position and then released without a push. Determine: 1) the maximum kinetic energy of the pendulum; 2) the maximum speed of the ball of mass $3m$ during the oscillations of the pendulum. Neglect friction and air resistance. The acceleration of free fall is $g = 10$ m/s².

4. The graph of the pressure $p$ of an ideal monatomic gas against its volume $V$ in a cyclic process is shown in Figure 13. In isobaric expansion the gas receives 600 J of heat per cycle. Determine the work done by the gas per cycle.

5. A U-shaped frame made of wire can rotate without friction about a side of the frame $b = 10$ cm, each of the other two sides having length $a = 5$ cm (Fig. 14). The induction vector of a uniform magnetic field is directed horizontally, perpendicular to the axis $OO$. Determine the current $I$ in the frame, if at values of the magnetic induction

⟦folio 57⟧

---
running_head:
folio:
---

$B \geq B_{\min} = 0,01$ T the frame settles in a vertical plane, as shown in the figure. The mass per unit length of the wire is $\lambda = 5 \text{ g/m}$, the acceleration of free fall is $g = 10 \text{ m/s}^2$.

National Technical Olympiad for School Pupils

Grades 8-9

1. In 1892 the Russian scientist K.E. Tsiolkovsky proposed a design for an airship of volume $V = 500000 \text{ m}^3$. In 1931 in the Soviet Union a model of this airship of volume $V_{\text{m}} = 1000 \text{ m}^3$ was built. Building a full-size airship was prevented both by the low technical level and by the danger of explosion of the hydrogen with which most airships of that time were filled. At present interest in airship building has grown for both military and civil purposes, and the modern technical level makes it possible to create large airships and fill them with helium. Taking the density of air as $\rho = 1,29 \text{ kg/m}^3$, and the densities of hydrogen and helium as $\rho_{\text{h}} = 0,09 \text{ kg/m}^3$ and $\rho_{\text{he}} = 0,18 \text{ kg/m}^3$ respectively, determine: 1) what mass of load $m_1$ (including the hull of the airship) the built model of the airship could lift when filled with hydrogen; 2) by what factor the mass of the load lifted (including the hull of the airship) would increase if a full-size airship were built and filled with the heavier but safe helium?

2. The period $T$ of revolution of Deimos, a satellite of Mars, is 30 h 18 min, which is 109080 s, and the radius of its orbit is $k = 6,96$ times the radius of Mars. The gravitational constant is $G = 6,67 \cdot 10^{-11} \text{ N} \cdot \text{m}^2 \cdot \text{kg}^{-2}$. From these data determine the mean density of Mars.

3. To demonstrate the operation of a reducer (a device that lowers the rotation frequency), a system was assembled consisting of a set of $N$ identical blocks, each made of two gear wheels fastened together, the number of teeth of the large gear wheel being $n$ times greater than that of the small one. The large gear wheel of each block is meshed with the small gear wheel of the preceding block (Fig. 15). The first (left) block is rotated by a drill with frequency $v_0 = 500 \text{ rev/min}$. Determine: 1) the angle (in degrees) through which the block number $i = 3$ turns when the first block makes one full revolution about its axis, if $n = 2$; 2) for how long $T$ (in hours) the first block can rotate with frequency $v_0$, if in the assembly of a demonstration setup consisting of $N = 13$ gear blocks, with ratio of numbers of teeth $n = 10$, the axis of the last block is rigidly fixed in a wall so that it cannot rotate, and a turn not exceeding one arc second is permissible for it ($\alpha_N \leq 1^{\prime\prime}$).

4. At pumped-storage power stations, during periods of low electricity consumption, water is pumped by electric pumps from lower reservoirs to higher ones, so as then to use the accumulated potential energy of the water. Determine the increase in potential energy of a volume of water $V = 10^7 \text{ m}^3$, if it was pumped from a reservoir with bottom area $S_1 = 1 \text{ km}^2$ into a reservoir with bottom area $S_2 = 0,25 \text{ km}^2$. The reservoirs are cylindrical, and their bases are at the same height. The density of water is $ρ = 1000 \text{ kg/m}^3$. The acceleration of free fall is $g = 10 \text{ m/s}^2$.

5. Two robots serve two identical square lecture halls located on adjacent floors of a building. The length of a wall of the hall and the distance between the floors are the same, and it can be assumed that the robots move along the edges of a cube. The robots start from corners joined by a diagonal. Then they begin simultaneously, with equal speeds, to move along the edges of the halls so that the trajectory is a broken line of three segments (Fig. 16) and ends in the corner adjacent to the starting one, after which they stop. The minimum distance between them in the course of the motion turns out to be equal to

⟦folio 58⟧

---
running_head:
folio:
---

$l = 20$ m. Determine: 1) the maximum distance $l_{1\text{max}}$ between the robots in the course of the motion, 2) the maximum distance $l_{2\text{max}}$ between the robots in the time interval from the simultaneous start to the moment of stopping of the first (faster) one, if their speeds differ by a factor of three.

Grades 10-11

1. A tracked model moves over a horizontal surface. Sensors record the Cartesian coordinates $x$ and $y$ of the model in the horizontal plane as a function of time. From the graphs $x(t)$ and $y(t)$ (Fig. 17)

Fig. 17

determine: 1) the maximum speed of the model; 2) the magnitude of the increment of the velocity vector of the model in the time from $t = 4$ s to $t = 20$ s.

2. A flint plate of mass $m = 330$ g is moved by translation over the horizontal surface of a table with acceleration $a = 1$ m/$c^2$, being pushed by a light glass rod. The rod makes an angle $\alpha = 30^\circ$ with the horizontal, and the force $F$ applied to the rod is directed along its axis (Fig. 18). The coefficient of friction between the plate and the surface is $\mu = 0,4$, the acceleration of free fall is $g = 10$ m/$c^2$. Determine the magnitude of the force $F$ for the cases: 1) the rod is smooth; 2) the coefficient of friction between the rod and the table is $\mu/2$.

3. Two pucks collide on a smooth inclined plane. Immediately before the impact the velocity of the first puck is directed horizontally and equals $v_0 = 3$ m/$c$, and the velocity of the second puck is zero (Fig. 19). Immediately after the impact the velocity of the first puck, having changed to the opposite direction, became equal to $v_1 = 1$ m/$c$, and the velocity of the second puck is $v_2 = 2$ m/$c$. The impact is central. Determine: 1) the ratio $m_2/m_1$ of the mass of the second puck to that of the first; 2) the velocity $u_2$ of the second puck at the moment when the velocity of the first puck after the impact has become $u_1 = 4$ m/$c$.

4. A ring is made from a piece of wire of resistance $R_0 = 4,8$ Ohm. A jumper of resistance $R_1$ is connected to the diametrically opposite points $C$ and $D$ of the ring (Fig. 20).

Determine the resistance $R$ between the points $A$ and $B$ of the ring lying on one diameter, if the diameters $AB$ and $CD$ make an angle $\alpha = \pi/4$. Consider the cases: 1) $R_1 = 0$; 2) $R_1 = R_0/2$.

5. A charged particle moves in the $xy$ plane in a uniform magnetic field. Figure 21 shows the graph of the projection of the velocity of the particle on the $x$ axis against time $t$. Determine: 1) the radius of the trajectory of the particle; 2) the magnitude of the magnetic induction vector. The ratio of the charge of the particle to its mass is $q/m = 9,6 \cdot 10^7$ C/kg.

Publication prepared by G. Gaidukov, I. Gorbatyi, V. Gundyrev

⟦folio 62⟧

---
running_head:
folio:
---

hence the total resistance in the lower right branch of the circuit is $R_n = \sqrt{3}R$, and this is precisely the total resistance of all the unnumbered resistors of the circuit. The total voltage produced by the source across the whole of this circuit (Fig. 9) is
$$U = I_1R + I_2R = I_3R + I_nR_n,$$
whence
$$I_1 + I_2 = I_3 + \sqrt{3}I_n.$$
The condition of continuity of current gives
$$I_1 + I_3 = I_2 + I_n.$$
Adding the two equations for the currents term by term, we get
$$2I_1 = (\sqrt{3} + 1)I_n.$$
Then
$$\frac{P_n}{P_1} = \left(\frac{I_n}{I_1}\right)^2 \frac{R_n}{R} = \left(\frac{2}{\sqrt{3} + 1}\right)^2 \sqrt{3} = \frac{2\sqrt{3}}{\sqrt{3} + 2} \approx 0,9282.$$
3. In absolutely inelastic collisions the transfer of momentum from krypton to the wall is 2 times smaller than in an elastic one. The mean transfer of momentum after the action is
$$\langle \Delta p \rangle = 0,98\Delta p + 0,02\frac{\Delta p}{2} = 0,99\Delta p$$
(here $\Delta p$ is the transfer of momentum in elastic collisions). Consequently, at the same concentration and speed of the molecules, the pressure of the gas on our unusual walls will be 1% less than for ordinary walls. So immediately after the action the pressure instantly drops by 1%. Clearly, for the pressure to fall by 2% it must fall by about a further 1% of the initial value (in the estimate we neglect the difference of $\frac{1}{0,99}$ from 1).
The second effect that will influence the pressure is that in absolutely inelastic collisions molecules stick to the walls, and the mass of gas in the vessel (and with it the concentration of gas molecules) decreases. The mean kinetic energy of translational motion of the remaining molecules remains practically unchanged. Thus, after the action the pressure in the vessel will decrease approximately in proportion to the mass of the gas. The number of molecules that stuck to the walls of total area $S = 6a^2$ in a short time $\Delta t$ can be estimated as
$$\Delta N \approx 0,02 \cdot \frac{1}{6} n \cdot 6a^2v\Delta t$$, where $v$ is the mean speed of molecules of mass $m_0$, which can be taken equal to $v \approx \sqrt{\frac{2(3kT/2)}{m_0}} = \sqrt{\frac{3RT}{M}}$. Therefore the rate of loss of mass is
$$\frac{\Delta m}{\Delta t} = -m_0 \frac{\Delta N}{\Delta t} \approx -0,02m_0na^2 \sqrt{\frac{3RT}{M}} = -\frac{m}{50a} \sqrt{\frac{3RT}{M}}.$$
Hence
$$\frac{\Delta m}{m} \approx -\frac{1}{50a} \sqrt{\frac{3RT}{M}}\Delta t.$$
Thus the time for the mass (and, as we understood, the pressure) to decrease by a further 1% is
$$t_1 \approx 0,5a \sqrt{\frac{M}{3RT}} \approx 2,2\text{ ms.}$$
This is the required estimate. About 1% of the initial mass of krypton settles on the walls:
$$\Delta m_1 \approx 0,01Mv \approx 21\text{ g.}$$
For larger changes of pressure we need to take into account the dependence of the rate of change of mass on the mass, i.e. to solve the equation
$$\frac{dm}{dt} = -\frac{m}{50a} \sqrt{\frac{3RT}{M}},$$
$$\frac{dm}{m} = d(\ln m) = -\frac{m}{50a} \sqrt{\frac{3RT}{M}}dt = -d\left(\frac{t}{\tau}\right).$$
Summation of the increments leads to the dependence $m(t) = m(0) \cdot e^{-t/\tau}$, where
$$\tau \approx 50a \sqrt{\frac{M}{3RT}} \approx 0,22\text{ s.}$$
The dependence of pressure on time has the form $p(t) = 0,99p_0e^{-t/\tau}$, so the pressure falls by half by the moment of time
$$t_2 = 50a \sqrt{\frac{M}{3RT}} \ln 1,98 \approx 0,15\text{ s.}$$
The mass of krypton captured by the walls is
$$\Delta m_2 = \left(1 - \frac{0,5}{0,99}\right)Mv \approx 0,495Mv \approx 1039\text{ g,}$$
i.e. slightly less than half of the total mass.

Final stage
Grade 11

1. The rotation of the wheel is braked by the force of friction from the rod. The rod itself is in equilibrium under the action of the force of gravity, the reaction force of the hinge, the normal reaction force of the wheel and the opposing force of friction. The latter, right up to the stop, is a force of sliding friction and its magnitude is equal to $\mu N$. Let us denote the length of the rod by $L$ and for the first experiment write for

⟦folio 63⟧

---
running_head:
folio:
---

it the condition of equilibrium of moments of forces about the axis of the hinge:
$$mg \frac{L}{2} \sin \alpha - NL \sin \alpha - \mu NL \cos \alpha = 0,$$
$$F_{\text{fr}} = \frac{\mu mg}{2} \frac{\text{tg} \alpha}{\text{tg} \alpha + \mu}.$$
The wheel will stop when the work of this force takes away all of the kinetic energy of the wheel:
$$F_{\text{fr}} \cdot 2\pi Rn_1 = \frac{I}{2} \omega_0^2, n_1 = \frac{I \omega_0^2}{2\pi \mu mg R} \frac{\text{tg} \alpha + \mu}{\text{tg} \alpha},$$
where $I$ is the moment of inertia of the wheel about the axis of symmetry. In the second experiment (when the direction of the initial rotation is changed) the directions of the friction forces between the wheel and the rod are reversed and in the equations above only the sign of the term with $\mu$ changes. Therefore in this case the number of revolutions of the wheel before stopping is
$$n_2 = \frac{I \omega_0^2}{2\pi \mu mg R} \frac{\text{tg} \alpha - \mu}{\text{tg} \alpha} = \frac{\text{tg} \alpha - \mu}{\text{tg} \alpha + \mu} n_1 = 35.$$
2. Let $y(x)$ be the profile of the middle line of the surface of the liquid in the wedge-shaped gap between the plates. Since the angle at the apex of the wedge is small, the radius of curvature of this line at distance $x$ from the edge of the dihedral angle is considerably greater than the radius of curvature in the transverse section, which is approximately equal to half the distance between the plates (we take the contact angle to be zero, and in this section the profile of the surface of the liquid is a half circle):
$$r_{\perp} = x \text{tg}(\alpha/2) \approx \alpha x/2.$$ Consequently the Laplace pressure is
$$p_{\text{L}}(x) = -\rho g y(x) = -\sigma \left( \frac{1}{r_{\perp}} + \frac{1}{r_{\parallel}} \right) \approx -\frac{\sigma}{r_{\perp}} \approx -\frac{2\sigma}{\alpha} \frac{1}{x},$$
and the height of rise of the liquid between the plates is
$$y(x) \approx \frac{2\sigma}{\alpha \rho g} \frac{1}{x}.$$
Thus the middle line of the surface of the liquid in the narrow wedge-shaped gap is close to a hyperbola.
3. With the key closed and the shutter moving, the area of the circuit containing the capacitor and the shutter will change, which leads to a change of magnetic flux and the appearance in the circuit of an induced emf
$$\varepsilon_i = -\frac{d\Phi}{dt} = -Bl \frac{dx}{dt} = -Blv.$$
Here the $x$ axis is directed downward, and $v$ is the speed of fall of the shutter. We shall take as positive the charge $q$ of the capacitor created by the induced current. Then the charging current of the capacitor is
$$I = \frac{dq}{dt} = \frac{\varepsilon_i - U_C}{R} = \frac{Blv}{R} - \frac{q}{CR}$$

(it is clear that in the absence of induced emf a charged capacitor will discharge). As is seen from the conditions, the resistance of the circuit can be taken equal to the resistance of the shutter: $R \approx \rho \frac{l}{ld} = \frac{\rho}{d}$. Therefore
$$\frac{dq}{dt} = \frac{Bld}{\rho} v - \frac{d}{\rho C} q.$$
From Lenz's rule it is clear that the Ampère force acting on the induced currents flowing through the shutter must brake its motion. Moreover, the smallness of the resistance of the guides allows us to take the current $I$ to be distributed in the shutter uniformly over the height, and $F_{\text{Ax}} = -IBl$. The equation of motion of the shutter
$$m \frac{dv}{dt} = mg - IBl$$
with account of its mass $m = \tau l^2 d$ reduces to the form
$$\frac{dv}{dt} = g - \frac{B}{\tau ld} \frac{dq}{dt}.$$
According to the conditions, from the very beginning of the motion the shutter (which was at rest before that) moves with constant acceleration, whence we find
$$\frac{dv}{dt} = g - \frac{B}{\tau ld} I = \frac{g}{2},$$ i.e. $v(t) = \frac{g}{2} t.$
The corresponding law of motion of the shutter has the form
$$x(t) = \frac{g}{4} t^2.$$
Moreover, from the value of the current we find
$$q(t) = q_0 + It = q_0 + \frac{\tau ldg}{2B} t.$$
On substituting the laws of variation of the speed of the shutter and of the charge of the capacitor into the equation for the current in the circuit, an identity must result, i.e. for any moment of time
$$\frac{\tau ldg}{2B} = \frac{Bldg}{2\rho} t - \frac{d}{\rho C} \left( q_0 + \frac{\tau ldg}{2B} t \right),$$
whence we find
$$q_0 = -\frac{\rho \tau lCg}{2B}, C = \frac{d\tau}{B^2}.$$
4. The illumination of the surface of the water is diffuse (rays fall from all possible directions), and the surface itself is flat and horizontal. The rays reaching the eyepiece from the surface are inclined to the horizontal by some angle $\alpha = 30^\circ$. It is clear that the ray that produced them also fell on the surface at this angle to the horizontal. As is seen, rays reflected from the two sides of an oil film of thickness $d$ take part in the interference (Fig. 10). Let us compute

⟦folio 64⟧

---
running_head:
folio:
---

the optical path difference of a pair of rays from the point of incidence at which they were in phase. The distance between the points of entry and exit of the ray in the film is $D = 2d \text{tg} \beta$, where the angle of refraction $\beta$ is found from Snell's law:

$$\sin \beta = \frac{1}{n} \cos \alpha, \cos \beta = \sqrt{1 - \frac{1}{n^2} \cos^2 \alpha},$$

$$\text{tg} \beta = \frac{\cos \alpha}{\sqrt{n^2 - \cos^2 \alpha}}.$$

Therefore

$$D = \frac{2d \cos \alpha}{\sqrt{n^2 - \cos^2 \alpha}}.$$

Consequently the path of the reflected ray to the common surface of the wave front with the second ray is

$$s_1 = D \cos \alpha = d \frac{2 \cos^2 \alpha}{\sqrt{n^2 - \cos^2 \alpha}}.$$

The optical path length of the ray that passed through the layer of oil is

$$s_2 = n \cdot 2 \frac{d}{\cos \beta} = d \frac{2n^2}{\sqrt{n^2 - \cos^2 \alpha}}.$$

The first ray undergoes reflection from an optically denser medium, so half a wavelength must be added to its path length. For the second ray we do not know this for certain; most likely, since the refractive index of water is less than 1.5, it is reflected from a less dense medium. Let us write the optical path difference of the rays thus:

$$\Delta s = s_2 - s_1 - k \frac{\lambda}{2} = 2d \sqrt{n^2 - \cos^2 \alpha} - k \frac{\lambda}{2},$$

where $k = 0$ if the refractive index of the water in the puddle is greater than 1.5, and $k = 1$ if it is less. In the course of evaporation the thickness of the film decreases, and the maxima of the observed intensity correspond to the moments of time when $\Delta s$ is equal to a whole number of wavelengths. Hence the interval of time between these maxima is determined from the condition

$$\lambda = \Delta d \cdot 2 \sqrt{n^2 - \cos^2 \alpha} = v T \cdot 2 \sqrt{n^2 - \cos^2 \alpha}$$

and the rate of decrease of the thickness of the oil film is

$$v = \frac{\lambda}{2T \sqrt{n^2 - \cos^2 \alpha}} \approx 0,23 \text{ nm/s} \approx 0,82 \text{ μm/h}.$$

Puzzle
(see 2-10 of the cover)

One of the possible ways of writing four examples of multiplying a six-digit number by a one-digit number, using a complete set of dominoes, is shown in Figure 11.

K.T. Shamsutdinov carried out a computer analysis of this domino puzzle and found,
