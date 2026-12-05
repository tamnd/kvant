---
id: 1992-11-stasenko-kinematika-da-i-tolko-cffe90e1
issue: kvant_1992_11
year: 1992
number: "11"
title: Kinematics, and Nothing but
authors:
  - Стасенко А. Л.
rubric: shkola-v-kvante
page_first: 34
page_last: 36
page_labels: 32-34
lang: en
source: kvant_digital
extraction: vision
content_sha256: 5d46626f393ed8a807fcc9d3815731d209a8affcc4195dee8780d2bcea8242a7
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/11/articles/09_stasenko-kinematika-da-i-tolko-cffe90e1.md
source_content_sha256: ceed9b67373825521edbe3998d8b1739c10226d0766e3938877bef0ef685ceee
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 32⟧

Kinematics, and Nothing but

As is known, the vectors of displacement, velocity and acceleration are the most important concepts of kinematics. Let us try to widen their circle.

Let, for example, the motion occur along some coordinate $l$. Let us agree to measure displacement in $m_||$, and velocity $v_|| = \Delta l_|| / \Delta t$ in $m_|| / c$. Now multiply the velocity by the cross-sectional area $S_⊥$. The dimension of the quantity $v_|| S_⊥$ will be $m_|| m_⊥^2 / c$, or simply $m_||^3 / c$ (true, in this last notation the information about what is parallel or perpendicular to what is already lost). In this way we obtain a very useful quantity, the unit of measurement of volume flow rate. This may be, say, the flow of water in a river or in a bath. In physics such quantities are also called fluxes. In principle one can construct the flux of any vector (mechanical, electric, magnetic), but in the particular case under consideration we have obtained a purely kinematic concept, since it contains only space-time characteristics of the motion, the velocity and the cross-sectional area.

And what if we multiply the velocity by the displacement along the same coordinate along which the motion occurs: $v_|| l_?$ We get something measured in $m_||^2 / c$. Nothing special, it would seem. However this new concept becomes

⟦folio 33⟧

---
running_head:
folio:
---

especially useful when the motion occurs along a closed trajectory, for example along a circle of radius $r$. Then the quantity (also kinematic) $v_{\parallel} l_{\parallel}$, where $l_{\parallel} = 2\pi r$, acquires a name of its own: circulation of velocity.

Such motions, conventionally called vortex motions, are often met with in nature, for example waterspouts, tornadoes, typhoons; they can be observed when water runs out of a sink, sometimes one can see how the smoke of an exhaust jet behind a car curls up, or admire the colored streams of smoke bombs behind the wings of airplanes at air parades.

We shall consider here the simplest of vortices, in which the velocity, directed at each point along the tangent to the circle, is inversely proportional to its radius: $v = \Gamma/(2\pi r)$, where the letter $\Gamma$ denotes this very circulation. Let us see how in the velocity field of such a vortex some figure is deformed, for example one that originally (at the moment of time $t = 0$) had the form of a disk with center at a point $O$ and radius $r_0$ (fig. 1).

All the points of a very thin strip belonging to the disk and enclosed between two very closely spaced arcs of radii $r$ and $r + \Delta r$ with a common center on the axis of the vortex $C$ (this strip is shaded) have the same velocity, so that neither the length nor the shape of this strip will change with time. At the moments of time $t_1, 2t_1$, ..., when the radius $CO$ has turned through the angle $\varphi_1, 2\varphi_1$, ..., this strip will occupy the positions shown in the figure also as shaded regions.

The points of all the other arc strips will also move along circles with unchanging, but different, velocities. For example, the point $B$ will move faster, and the point $A$ slower, than the shaded strip, $|v_A| < |v_B|$. From the curve at the top of the figure one can find the velocity of each point of such a strip and, since the angle of its rotation about $C$ is proportional to the velocity, construct the positions of the centers of all the strips at the moments of time $t_1, 2t_1$, ...

The diameter $AOB$ of our disk will now take the form of the curves $A_1O_1B_1, A_2O_2B_2$, ..., and the circle (to which the ends of the strips belong) the form of certain closed curves whose length will grow with time.

One can also say it this way: since in the field of the vortex the velocity of each point is inversely proportional to its distance $r$ from the center of the vortex $C$, in a given time each point will describe an arc whose length is also inversely proportional to this distance (the modulus of its radius vector $r$). But, as is known, a central angle is directly proportional to the length of its arc and inversely proportional to its radius. As a result, in the same time the radius vector of each point will turn through an angle inversely proportional to the square of its distance from the center: $\varphi \sim t / r^2$.

Obviously, the area bounded by these closed curves will remain unchanged and equal to $\pi r_0^2$.

(For your own satisfaction you can, before going to sleep, consider how

⟦folio 34⟧

---
running_head:
folio:
---

the field of the vortex deforms any other closed figure: a square, a triangle, your photograph.)

What have we described in this way?
Well, for example, this disk can be regarded as the initial cross-section of the jet of an airplane engine caught in the field of a vortex formed at the wing tip (see the article "An Airplane in the Ozone", Kvant, 1992, Nos. 5 and 6). Then the line АОВС in figure 1 runs along the right wing of the airplane, seen from behind.

Of course, we have not yet considered one more process, the diffusion of the jet, which will lead to an additional "spreading" of the originally circular cross-section. Nor have we considered the second vortex, with axis $C'$, located on the left. Let us try to do this, taking into account that it

also creates a field of velocities inversely proportional in magnitude to the distance from this vortex, and using the principle of superposition.

Let us apply this principle to the points lying in the plane of symmetry between the two vortices (fig. 2). First of all, if the distance between the vortices is $l$, then each vortex will create, at the place where the other vortex is located, a velocity $v_k = -\Gamma/(2\pi l)$ (after all, a vortex does not act on itself). Hence both vortices will "sink" each other in the air with this constant velocity, and their ordinates will change linearly with time:

$$y_k = -|v_k| t.$$

At the points of the plane of symmetry the vortices create a total velocity directed vertically downward (the horizontal components cancel) and equal to

$$v_y = \frac{\Delta y}{\Delta t} = -2 \frac{\Gamma}{2\pi r_c} \cos \alpha,$$

where $r_c = \sqrt{\left(\frac{l}{2}\right)^2 + \eta^2},$

$$\eta = y - y_k, \quad \cos \alpha = \frac{l/2}{r_c},$$

or

$$\frac{\Delta y}{\Delta t} = -2 \frac{\Gamma l/2}{2\pi \left((l/2)^2 + (y + |v_k| t)^2\right)}.$$
