---
id: 2025-2-kirichenko-timorin-samopodobie-v-kartinkah-4a8693b2
issue: kvant_2025_2
year: 2025
number: "2"
title: Self-similarity in pictures
authors:
  - Кириченко В. А.
  - Тиморин В. А.
rubric: kaleydoskop-kvanta
rubric_sub: Калейдоскоп
page_first: 34
page_last: 41
page_labels: 34, 35, 36, 37, 39
tag: TM4J
lang: en
source: kvant_digital
content_sha256: 1d6528a5fa150a6ab94cbfb148c63a77c74eeedd44c578daf3323f23fa9860d1
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/02/articles/09_kirichenko-timorin-samopodobie-v-kartinkah-4a8693b2.md
source_content_sha256: 5d22c17afa0582b575459ce666d035cf5d47e488189a1e223afa3134cdeafa02
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

Self-similarity in pictures

Let us supplement the article «Self-similarity» with several striking examples.

1. The multicoloured polygonal regions of the self-similar «carpet» in figure 1 map to one another under reflection

⟦column⟧

Fig 2

Fig 1

(or, which is the same, under rotation by 180q ) about a suitable vertex of the central regular pentagon. Each region is reflected about the rightmost vertex of the pentagon as seen from the given region. This fractal is obtained from a dynamical system with rearrangement of pieces, somewhat similar to the one given in the $статье.^{2.}$ A similar fractal «carpet», but with a regular heptagon as the central polygon, is shown in figure 2. Here too there is self-similarity, but it cannot be seen with the naked eye – a microscope with a thousandfold magnification is needed.$^{3.}$ Figure 3 shows the construction of a fractal Fig 3 which can be regarded as a geometric interpretation of Fibonacci words. The first broken line corresponds to the $слову_{3}^{w}$, the second $–_{4}^{w}, затем_{5}^{w},_{6}^{w},_{7}^{w},_{8}^{w},_{9}^{w}$, then the rightmost in the bottom row $–_{12}^{w}$, to the left of it $–_{15}^{w}$ and, $наконец,_{22}^{w}$. The fractal is built by the following rule: if a 1 occurs in the sequence, we draw a unit segment; if a 0 occurs in the sequence, we draw a unit segment and turn left by 90q if the 0 is in an even place, and by 90q to the right if the 0 is in an odd place. Like the words, the fractal satisfies the concatenation property: each next

⟦folio none⟧

part of the fractal is the union of the two $предыдущих.^{4.}$ Figure 4 shows the plane with coordinates x; y (the axes of the coordinate system are not drawn). On this «dynamical» plane acts the map-

Fig 5

Fig 4 ping f, taking the point x; y to the point $x^{2} y^{2} 1 ; 2 xy$. The orbits of the red points escape to infinity. The orbits of the blue and green points converge to a cycle consisting of two points: the central point of the picture, with coordinates 0;0, and the white point in the left green region, with coordinates 1;0. Here blue points map to green ones and vice versa. The blue and green points are the darker, the more slowly their orbits approach the periodic 2-cycle, and the red points, conversely, are the darker, the faster they escape to infinity. This picture is called the basilica. The basilica contains copies of itself at all scales: these copies preserve angles, although they distort $пропорции.^{5.}$ The dynamical plane of a map given quite explicitly, but slightly more complicated than the basilica example, is shown in figure 5. Here too there is an attracting cycle of period 2, and the set of points whose orbits never approach this cycle is a self-similar figure, related to the Sierpinski triangle. The cycle consists of the points 0 and infinity (what one gets on dividing by 0), all yellow and green points are attracted to this cycle, with yellow points going to green ones and vice versa. The yellow points are the lighter, the faster they are attracted to the cycle, and the green ones, conversely, the $темнее.^{6.}$ The Mandelbrot set (fig. 6) consists of those points $u_{1} ; v_{1}$ for which the sequences $u_{n}, v_{n}$ given by the recurrence relations $u_{n} 1 u_{n}^{2} v_{n}^{2} u_{n}, v_{n} 1 2 u_{n} v_{n} v_{n}$ remain bounded. To each point of the Mandelbrot set corresponds its own dynamical system like the basilica.

Fig 6

The corresponding systems undergo substantial changes (bifurcations) when the boundary of the Mandelbrot set is crossed. In addition, the Mandelbrot set contains its numerous reduced copies – in the same sense as the basilica. Prepared by V. Kirichenko, V. Timorin

⟦folio 34⟧

KVANT 2025/№2

(Beginning on p. 29) b) Here is an example: let the bags contain 1, 2,..., 9 candies. Then, as is easy to check, the first will take 0 candies, the second 1, the third 2,..., the tenth 9 candies. A. Glebov

M2820. Let us call the knight's moves in which it shifts by two squares horizontally and by one vertically horizontal, and the others vertical. One must place a knight on one of the squares of a 46 u 46 board and then alternate its horizontal and vertical moves. Prove that if it is forbidden to visit squares more than once, then at most 2024 moves will be made.

Divide the board into 23 vertical strips 46 u 2 and colour the strips red and blue: colour the first strip red and then alternate the colours (see the figure).

Let the knight have made h horizontal moves. Each horizontal move determines a pair of squares (these are the squares the knight is on before and after the move); so we have h pairs of squares. It is easy to see that in such a pair one square is red and the other blue. Moreover, by the condition of the problem the knight cannot make two horizontal moves in a row, so no square can belong to two pairs for two different horizontal moves. Therefore h does not exceed the number of blue squares: h d 11  2  46 1012. Similarly we show that the number of vertical moves does not exceed 1012. In all, at most 1012 + 1012 = = 2024 moves were made. A. Gribalko

M2821. Let us call a road in the plane a line along which one can move in one direction only.

⟦column⟧

a) Petya and Vasya draw roads in turn, Petya begins. Only a horizontal or vertical road may be drawn; the direction on the road is chosen by whoever draws it (when creating this road). Can Vasya always act so that after any move of his one can travel by the rules from any intersection of roads to any other, however Petya acts? b) Suppose several (a finite set of) roads are drawn in the plane, any two of which intersect. For what smallest m can one always add m roads so that one can travel from any intersection to any other?

Answer: a) always; b) 2. a) While all the drawn roads are parallel, let Vasya keep drawing lines parallel to the drawn ones, so that after his move the extreme roads have different directions. When Petya draws a road crossing them, Vasya can draw a road of the opposite direction on one side of it so that the following condition (*) holds: the leftmost road l, the rightmost road r, the topmost road t and the bottommost road b form a rectangle 3 with circular motion (fig. 1). We show that 1) Vasya can play so that after each of his moves condition (*) holds; 2) if condition (*) holds, then from any intersection one can reach any other. The solution follows at once. 1) Suppose, for definiteness, that on the current move Petya draws a horizontal road x. If x is drawn between t and b, then Vasya also draws a horizontal line between t and b, so that the rectangle 3 does not change. Suppose now that Petya's line x lies above the line t. Then let Vasya draw a horizontal Fig. 1

⟦folio 35⟧

---
running_head:
folio:
---

line $t'$ lying above $x$ (so that $t'$ becomes the topmost line), and choose on it the same direction as on the line $t$. Then condition (*) remains satisfied. The case when Petya draws a line below $b$ is analysed similarly. 2) When condition (*) holds, all intersections lie inside or on the boundary of the rectangle $\Pi$. Let $A$ and $B$ be two arbitrary intersections. From $A$ one can leave to a point $A'$ lying on the boundary of the rectangle $\Pi$. From $B$ one can, against the rules of movement («in reverse»), leave to a point $B'$ lying on the boundary of $\Pi$. Now the route from $A$ to $B$ by the rules is ready: from $A$ to $A'$, from $A'$ to $B'$ along the boundary of $\Pi$, and then from $B'$ to $B$.
b) We show that adding two roads is always sufficient. Draw a sufficiently large circle $\Omega$ containing all the intersections inside it. Then each road meets $\Omega$ in two points; at one of them the road enters (in the direction of motion) the inside of $\Omega$ – we mark this intersection point red, and at the other point the road leaves $\Omega$ – we mark this point blue. The red and blue points divide $\Omega$ into arcs. Find among these arcs an arc $AB$ with ends of different colours: $A$ red, $B$ blue. Let the road through $A$ meet $\Omega$ a second time at a blue point $C$, and the road through $B$ meet $\Omega$ a second time at a red point $D$ (fig. 2). Choose «far» out on the extensions of the segments $AC$ and $BD$ beyond the points $A$, $C$, $B$, $D$ respectively points $A'$, $C'$, $B'$, $D'$ so that the segments $A'D'$ and $B'C'$ do not meet the circle $\Omega$, and the lines $A'D'$ and $B'C'$ meet at some point $E$ lying on the rays $A'D'$ and $B'C'$.

Now add two roads – $B'C'$ with direction of motion from $B'$ to $C'$ and $D'A'$ with direction of motion from $D'$ to $A'$. We note that the condition is now satisfied. Indeed, any «old» road other than $AC$ and $BD$ meets the segments $AD$ and $BC$ (since it meets the roads $AC$ and $BD$ inside $\Omega$), and hence also meets the segments $A'D'$ and $B'C'$. Therefore along any road one can get onto one of the segments $A'D'$, $B'C'$ both in the direction of motion and against it. And since we have two cyclic paths $A'C'E$ and $D'B'E$ (on which lie all the intersections with the new roads $A'D'$ and $B'C'$), we can get from any intersection to any other. We give an example showing that adding one road may be insufficient. Consider a triangle $ABD$ and a point $C$ inside it. Draw the roads $AC$, $AD$, $BC$, $BD$ with motion from $A$ to $C$, from $A$ to $D$, from $B$ to $C$, from $B$ to $D$ respectively (fig. 3).

Suppose that adding one road $l$ is enough. Then $l$ must meet one of the sides of the angle vertical to the angle $ADB$ (otherwise, having left $D$, one cannot reach any other intersection). Similarly, $l$ must meet one of the sides of the angle vertical to $CBD$, and one of the sides of the angle vertical to $CAD$. But no line meets all three of these angles. Contradiction.

A. Perepechko

$\Phi 2821.$ 1 A uniform two-link magnet held in the motionless position shown in figure 1. At some moment the system is released and the magnet is set in motion. Determine the maximum tension of the rods (after the transient process). Known: $l - \delta$length of one rod, $m -$ mass of the ball, $g -$acceleration of free fall. Consider the rods weightless, the radius of the ball small compared with the length of a rod. Friction in the weightless hinge connecting the rods is absent.

1 Author of the solutions of problems F2821, F2823, F2824 – A. Vlasov. The solution of problem F2822 will be published later.

⟦folio 36⟧

---
running_head:
folio:
---

The answers to the questions asked do not depend on which of the two rods occupies the horizontal position at the initial moment and which the vertical. Let us draw the system at the last moment of the ball's free fall (fig. 2). At this moment a «jerk» occurs along the composite rod. The projection of the momentum along the rod is extinguished, and only its transverse part remains. Let us determine the magnitude of the remaining velocity, using the energy conservation law:

$$\frac{mv^2}{2} = mgh = mg(2l\cos 30^\circ - l) = mg\left(2l\frac{\sqrt{3}}{2} - l\right) = mg\left(\sqrt{3} - 1\right),$$
$$v^2 = 2gl\left(\sqrt{3} - 1\right),$$
the remaining velocity
$$u = v\sin 30^\circ = \frac{1}{2}\sqrt{2gl\left(\sqrt{3} - 1\right)}.$$

We find the velocity $u^*$ at the equilibrium point again with the help of the energy conservation law:

$$mgl\frac{\sqrt{3}-1}{4} + mg\left(2l-2l\frac{\sqrt{3}}{2}\right) = m\frac{u^*2}{2},$$
$$gl\frac{3-\sqrt{3}}{4} = \frac{u^*2}{2},$$
$$u^*2 = gl\frac{3-\sqrt{3}}{2}.$$

We determine the tension of the rods at the equilibrium point using the dynamical equation:

$$T - mg = m\frac{u^*2}{2l} = mgl\frac{3-\sqrt{3}}{2\cdot 2l},$$
$$T = mg\left(1 + \frac{3-\sqrt{3}}{4}\right) = mg\frac{7-\sqrt{3}}{4} \approx 1,3mg.$$

F2823. On a horizontal surface a liquid has spilled that does not wet this surface and forms a large round puddle with initial radius $R_0$, which is many times greater than the depth of the puddle. A weak wind blows and the liquid slowly evaporates. The specific rate of evaporation $\mu = \frac{\Delta m}{\Delta t}\frac{1}{\Delta S}$ (this is the mass evaporating from unit area per unit time) does not depend on the radius of the puddle. Determine the time in which the volume of liquid of the puddle decreases by a factor of 2. Known: $\rho$ — the density of the liquid, $\sigma$ — the surface tension coefficient of the liquid, $g$ — the acceleration of free fall.

Let us determine the thickness of the liquid layer in the puddle. Single out a small element of the edge of the puddle (see figure). Write the equilibrium condition of this element in the horizontal direction:

$$2\sigma l = \frac{\rho gh}{2}lh,$$
$$h = 2\sqrt{\frac{\sigma}{\rho g}}.$$

Let us compute the mass of the puddle:

$$m = \rho\pi R^2 \cdot 2\sqrt{\frac{\sigma}{\rho g}} = 2\pi R^2\sqrt{\frac{\rho\sigma}{g}}.$$

Now we can write the evaporation equation:

$$\frac{dm}{dt} = -\mu S, \frac{d}{dt}\left(2\pi R^2\sqrt{\frac{\rho\sigma}{g}}\right) = -\mu\pi R^2,$$
$$2R\frac{dR}{dt} \cdot 2\pi\sqrt{\frac{\rho\sigma}{g}} = -\mu\pi R^2,$$
$$\frac{1}{R}\frac{dR}{dt} = -\frac{\mu}{4}\sqrt{\frac{g}{\rho\sigma}}.$$

We integrate:

$$\int_{R_0}^{R}\frac{dR}{R} = -\frac{\mu}{4}\sqrt{\frac{g}{\rho\sigma}}t,$$
$$-\left(\frac{1}{R}-\frac{1}{R_0}\right) = -\frac{\mu}{4}\sqrt{\frac{g}{\rho\sigma}}t,$$

⟦folio 37⟧

---
running_head:
folio:
---

If $R = R_0/2$, then
$$\frac{1}{R_0} = \frac{\mu}{4} \sqrt{\frac{g}{\rho \sigma}} t, \quad t = \frac{4}{\mu R_0} \sqrt{\frac{\rho \sigma}{g}}.$$

F2824. A thin-walled glass vessel with a hemispherical bottom of radius $R$ is partly filled with water (see figure). On the vertical axis of symmetry of the vessel above the surface of the water, at a quite small height, a small firefly «hovers». The water level descends very slowly because of leakage through a small hole in the wall of the vessel. The water flow rate is constant (the hole is arranged so) and equals $\frac{dm}{dt} = -\mu$. The vessel is viewed from below along its axis of symmetry. Determine the coordinate of the image of the firefly and its velocity at the moment when the water level coincides with the plane of the hemisphere (is at a distance $R$ from the bottom of the vessel). The density of water is $\rho$, the refractive index $n = 4/3$.

We «cut off» a thin lens from the bottom of the vessel (we take the wall thickness to be zero). The focal length of the lens equals
$$F = \frac{R}{n-1}.$$
A layer of water of thickness $x$ shifts the image by the amount $\Delta f = x \frac{n-1}{n}$ (along the rays). To compute the coordinate of the image we use the thin lens formula in the form
$$\frac{1}{f} = \frac{1}{d} + \frac{1}{F}.$$
This formula is valid for any lens (converging, diverging). The quantities are substituted into this formula with the sign they have in the coordinate system whose origin coincides with the optical centre of the lens.
The distance $d$ after the «shift» by the water plate equals
$$d = x - x \frac{n-1}{n} = \frac{x}{n}.$$

We compute the coordinate of the image (in the coordinate system the «working» focus of the lens equals $-\frac{R}{n-1}$):

$$f = \frac{dF}{d+F} = \frac{\frac{x}{n} \left( -\frac{R}{n-1} \right)}{\frac{x}{n} - \frac{R}{n-1}} = -R \frac{x}{x(n-1)-nR}.$$

We determine the velocity of the image by differentiating with respect to time:

$$v = \frac{df}{dt} = -R \frac{x(n-1)-nR-(n-1)x}{\left(x(n-1)-nR\right)^2} \frac{dx}{dt} = R^2 \frac{n}{\left(x(n-1)-nR\right)^2} \frac{dx}{dt}.$$

Let us write the velocity of the level:

$$\mu = -\frac{dm}{dt} = -\rho \frac{dV}{dt} = -\rho \pi R^2 \frac{dx}{dt},$$

$$\frac{dx}{dt} = -\frac{\mu}{\rho \pi R^2}.$$

As a result we get

$$v = R^2 \frac{n}{\left(x(n-1)-nR\right)^2} \left( -\frac{\mu}{\rho \pi R^2} \right).$$

Now we determine the coordinate of the image and its velocity at $x = R$:

$$f = R, \quad v = -n \frac{\mu}{\rho \pi R^2}.$$

Summing up. The image is virtual ($F = \frac{R}{n-1} = 3R, d = \frac{3}{4}R$). The coordinate of the image coincides with the coordinate of the source. The velocity of the image is directed $n$ times greater than the velocity of descent of the level. A beautiful result, owing to the optical properties of the hemisphere.

F2825. A stone is thrown at an angle $\alpha$ to the horizontal. The starting point is at a height $H$ above a horizontal platform. In flight the height at which the stone is located grows, reaches a maximum, and then decreases to zero. At the moment the stone lands on the platform the velocity vector of the stone makes an angle $\beta$ with the horizontal. Find the horizontal displacement of the stone during the flight. Air resistance may be neglected.

⟦folio 39⟧

---
running_head:
folio:
---

F2827. A uniform flexible rope, stretched out along its whole length $L = 0,8$ m, moves translationally with velocity $v_0 = 1$ m/s directed along the rope, over a smooth horizontal table, and then slides off the table through a guide tube fixed at the edge of the table with smooth inner walls (see figure).
At what moment of time $T$ will the whole rope take a vertical position? The acceleration of free fall $g = 10$ m/s². At the moment $t = 0$ the right end of the rope has just reached the bend in the tube.

The increment of the kinetic energy of the rope equals the decrease of its potential energy:
$$M \frac{(x')^2}{2} = \frac{M}{L} xg \left( \frac{x}{2} \right),$$
from which we find the acceleration of the rope:
$$x'' = \frac{g}{L} x.$$
The general solution of this equation:
$$x(t) = A \sin \left( \sqrt{\frac{g}{L}} t \right) + B \cos \left( \sqrt{\frac{g}{L}} t \right).$$
Here $sh x = \frac{e^x - e^{-x}}{2}$ – the hyperbolic sine, and $ch x = \frac{e^x + e^{-x}}{2}$ – the hyperbolic cosine. Taking the initial conditions into account,
$$x(t) = v_0 \sqrt{\frac{L}{g}} sh \left( \sqrt{\frac{g}{L}} t \right).$$
At $t = T$
$$x(T) = L = v_0 \sqrt{\frac{L}{g}} sh \left( \sqrt{\frac{g}{L}} T \right).$$
Further,
$$\frac{\exp \left( \sqrt{\frac{g}{L}} T \right) - \exp \left( -\sqrt{\frac{g}{L}} T \right)}{2} = \frac{\sqrt{g}}{v_0},$$
whence
$$\exp \left( \sqrt{\frac{g}{L}} T \right) = \frac{\sqrt{g}}{v_0} + \sqrt{\frac{g}{v_0^2}} + 1.$$
We pass to logarithms:
$$\sqrt{\frac{g}{L}} T = \ln \left( \frac{\sqrt{g L}}{v_0} + \sqrt{\frac{g L}{v_0^2}} + 1 \right)$$
and find the required time:
$$T = \sqrt{\frac{L}{g}} \ln \left( \frac{\sqrt{g L}}{v_0} + \sqrt{\frac{g L}{v_0^2}} + 1 \right) \approx 0,5 \text{ s.}$$
V. Plis

F2828. A cyclic process carried out with a monatomic ideal gas is represented in figure 1 in the coordinates $(p, \rho)$. In the process 1-2 the gas pressure changes by the law $p = a + \frac{b}{\rho}$, where $a$ and $b$ are constants, $\rho$ is the gas density.
The maximum internal energy of the gas in the process is $U_{\max} = 4986$ J. Find the work done by the gas per cycle.

In states 1 and 2 the following hold respectively
$$3p_0 = a + \frac{b}{\rho_0}, p_0 = a + \frac{b}{2\rho_0}.$$
Hence
$$a = -p_0, b = 4p_0\rho_0.$$
Then in the process 1-2
$$p = -p_0 + \frac{4p_0\rho_0}{\rho} = p_0 \left( 4 \frac{V}{V_0} - 1 \right).$$
The cycle in the coordinates $p, V$ is represented in figure 2. The work of the gas per cycle equals
$$A = \frac{1}{2} \cdot 2p_0 \cdot \frac{1}{2} V_0 = \frac{1}{2} p_0 V_0.$$
In state 1 the internal energy of the gas in the process under consideration is maximal and equals
$$U_{\max} = \frac{3}{2} \cdot 3p_0 V_0 = \frac{9}{2} p_0 V_0.$$
The required work of the gas per cycle is
$$A = \frac{U_{\max}}{9} = \frac{4986 \text{ J}}{9} = 554 \text{ J}.$$
V. Plis
