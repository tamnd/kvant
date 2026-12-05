---
id: 2025-9-resheniya-zadach-m2846-m2849-f2853-f2856-2ce9f4d9
issue: kvant_2025_9
year: 2025
number: "9"
title: Solutions to Problems M2846–M2849; F2853–F2856
rubric: zadachnik-kvanta
rubric_sub: Задачник «Кванта»
page_first: 25
page_last: 33
page_labels: 23, 27, 28, 29, 30, 31
lang: en
source: kvant_digital
extraction: vision
content_sha256: 9e39183c3bae217eea6115d20b46d7efa32feb8a9e97865274001c7ce8c547ab
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/09/articles/07_resheniya-zadach-m2846-m2849-f2853-f2856-2ce9f4d9.md
source_content_sha256: 8d125984ef8e95fef3fda46ab9ab9175c63b534cf823f75a5e5d8e113b3191f6
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 23⟧

Solutions to Problems M2846–M2849, F2853–F2856

M2846. Petya and Vasya play a game on an initially empty $100 \times 100$ grid table, taking turns. Petya starts. On his turn a player writes into some empty cell any capital letter of the Russian alphabet (exactly one letter may be written into each cell). When all the cells are filled, Petya is declared the winner if there are four consecutive cells in a row in which the word «PETYA» is written from left to right, or four consecutive cells in a column in which the word «PETYA» is written from top to bottom. Can Petya win regardless of Vasya's actions?

⟦folio none⟧

---
running_head:
folio:
---

Answer: he cannot.
We describe a winning strategy for Vasya. Let Vasya always write the letter «Yu» into a cell, according to the conditions below; and if the indicated cell does not exist or is already occupied, and also if Petya writes any letter other than «P», «E», «T», «Ya», let Vasya write «Yu» into any free cell.
If Petya writes the letter «P» in some cell, Vasya writes «Yu» in the cell adjacent to it on the right; if Petya writes the letter «E», Vasya writes «Yu» in the cell adjacent to it on the left; if Petya writes the letter «T», Vasya writes «Yu» in the cell adjacent to it on the right; if Petya writes the letter «Ya», Vasya writes «Yu» in the cell adjacent to it above. From the first two conditions it follows that «PE», read from left to right, could not appear in two cells adjacent horizontally. Indeed, suppose a horizontal «PE» appeared; then after the first of these two letters appeared Vasya, according to the described strategy, would immediately occupy the place of the second of these letters, a contradiction. Similarly, «TYa», read from top to bottom, could not appear in two cells adjacent vertically.

A. Solynin

M2847. A right prism ABCA₁B₁C₁ is given. It is known that the triangles A₁BC, AB₁C, ABC₁ and ABC are acute. Prove that the points of intersection of the altitudes of these triangles, together with the point of intersection of the medians of triangle ABC, lie on one sphere.

Denote by M and H the points of intersection of the medians and of the altitudes of triangle ABC, and mark the point T so that 3MT = AA₁ = BB₁ = CC₁ (see the figure). Let the sphere ω be constructed on the segment HT as diameter. Since the line MT is perpendicular to the plane ABC, the point M lies on ω. We show that the point of intersection of the altitudes H₁ of triangle A₁BC lies on the sphere ω; the argument for the other two triangles is similar.

Denote by N the midpoint of the segment BC. Since NA = 3NM, the point T lies on the segment A₁N, in particular it lies in the plane A₁BC. Let AA' be an altitude of triangle ABC. Since the line AA₁ is perpendicular to the plane ABC, ∠A₁AA' = 90°, and also A'A₁ ⊥ BC by the theorem of three perpendiculars, that is, the point H₁ lies on the segment A₁A''. Since the point symmetric to the point of intersection of the altitudes H of triangle ABC with respect to the line BC lies on its circumscribed circle, A'H · A'A = A'B · A'C. Applying the same argument to triangle A₁BC, we obtain A'H₁ · A'A₁ = A'B · A'C = A'H · A'A. Hence the quadrilateral AHH₁A₁ is cyclic, so ∠HH₁A₁ = 180° - ∠A₁AH = 90°. Since also HA' ⊥ BC and H₁A' ⊥ BC, applying the theorem of three perpendiculars again we obtain that the line HH₁ is perpendicular to the plane A₁BC. Hence ∠HH₁T = 90°, that is, the point H₁ lies on the sphere ω, as required. The problem is solved.

⟦folio 27⟧

---
running_head:
folio:
---

$N_{cp}$, W
4
3
2
1
0
Fig. 4

Let us obtain an expression that allows us to find the value of the instantaneous power at an arbitrary moment of time. For this, consider a small time interval $\Delta\tau \rightarrow 0$. In this interval the quantity of heat can be expressed through the instantaneous power $N_{mГН}$:
$$\Delta Q = N_{mГН}\Delta\tau.$$
On the other hand, $\Delta Q$ can be expressed through the change of the area of the rectangle on the graph of $N_{cp}(\tau)$:
$$\Delta Q = \left(N_{cp} + \Delta N_{cp}\right)(\tau + \Delta\tau) - N_{cp}\tau = \Delta N_{cp}\tau + N_{cp}\Delta\tau + \Delta N_{cp}\Delta\tau.$$
Neglecting the small quantity of second order ($\Delta N_{cp}\Delta\tau \approx 0$), we get
$$\Delta Q \approx \Delta N_{cp}\tau + N_{cp}\Delta\tau.$$
Equating the two expressions for $\Delta Q$, we find
$$N_{mГН}\Delta\tau = \Delta N_{cp}\tau + N_{cp}\Delta\tau,$$
$$N_{mГН} = \frac{\Delta N_{cp}}{\Delta\tau}\tau + N_{cp},$$
where the quantity $k = \frac{\Delta N_{cp}}{\Delta\tau}$ is proportional to the slope of the tangent to the graph of $N_{cp}(\tau)$.
Let us draw tangents to the graph at the points $C$ and $D$ (Fig. 4) and calculate their slopes:
$$k_C = 0, k_D = -\frac{2}{3} \text{ W/s.}$$
Then
$$N_{CmГН} = k_C\tau_C + N_{Ccp} \approx 2,2 \text{ W},$$
$$N_{DmГН} = k_D\tau_D + N_{Dcp} \approx 0.$$
M. Zamyatin, A. Vergunov

F2854. Several figures of different shapes and sizes were cut out of a thin non-conducting flat plate. Each of them was charged with an electric charge of constant, positive surface density, the same for all the figures. The first figure is a square with side 2a from which, at one of the corners, a square with side a was cut off (Fig. 1). The magnitude of the electric field strength created at the point O by the charge on the surface of this figure is equal to $E_0$.
1) What is the ratio $E'/E_0$, where $E'$ is the magnitude of the electric field strength created at the point O’ by a second charged figure, having the shape of a square with side 2а from which, at one of the corners, a square with side 8a was cut off, from which at one of the corners a square with side a was cut off (Fig. 2)? Here λ is some positive number.
2) Determine the magnitude and direction of the vector of field strength $\vec{E}_A$ of the electric field created at the point A by a third charged figure, a square with side 8a from which, at one of the corners, a square with side a was cut off (Fig. 3). Express the magnitude of the vector $\vec{E}_A$ in terms of $E_0$.
3) Determine the magnitude and direction of the vector of field strength $\vec{E}_B$ of the electric field created at the point B by a fourth charged figure, having the shape of a quarter of a ring (Fig. 4), with inner radius a and outer radius 2a. Express the magnitude of the vector $\vec{E}_B$ in terms of $E_0$.

⟦folio 28⟧

---
running_head:
folio:
---

4) Determine the magnitude and direction of the vector of field strength $\vec{E}_C$ of the electric field created at the point C by a right charged figure having the shape of a trapezoid (Fig. 5), one base of which is a, the other 2a. Express the magnitude of the vector $\vec{E}_C$ in terms of $E_0$. The angles at the larger base of this trapezoid are indicated in the figure. The points O, $O'$, A, B and C lie in the same plane as the corresponding figure.

Let the surface charge density of all the figures be constant, the same, and equal to $\sigma$ ($\sigma > 0$). Consider an infinitesimal charged patch of area $\Delta S_1$ and charge $\sigma \Delta S_1$ located at a distance $r$ from the point O, and a geometrically similar second patch, charged with the same surface density $\sigma$, but located at a distance $\lambda r$, where $\lambda$ is the similarity coefficient. Since $\Delta S_2 = \lambda^2 \Delta S_1$, the field strengths created by these patches are equal:

$$E_2 = \frac{\sigma \Delta S_2}{4 \pi \varepsilon_0 (\lambda r)^2} = \frac{\sigma \lambda^2 \Delta S_1}{4 \pi \varepsilon_0 (\lambda r)^2} = \frac{\sigma \Delta S_1}{4 \pi \varepsilon_0 r^2} = E_1.$$

Now consider two charged plates of finite size, geometrically similar to each other with similarity coefficient $\lambda$ and placed as shown in Figure 6, where $O$ is the centre of similarity of these plates ($\overrightarrow{OC} = \lambda \cdot \overrightarrow{OA}, \overrightarrow{OD} = \lambda \cdot \overrightarrow{OC}$ and so on). Divide both plates into infinitesimal patches, so that each element of the partition of the second plate is similar to the corresponding element of the first with centre of similarity at the point O. Since the field strengths created at the point O by the infinitesimal patches of each pair coincide, the field strengths created at the point O by the whole first plate and the whole second plate will also coincide (in magnitude and direction). In particular, this means that the field strength at the point $O'$ created by the figure shown in Figure 2 will also be equal to $E_0$:

$$\frac{E'}{E_0} = 1.$$

From the symmetry of the figure it follows that the vector $\vec{E}'$ is directed upward and to the right along this axis of symmetry.

Using the result obtained, we find that the field strength created at the point A by each of the three figures in Figure 7 (green, blue or grey) is equal to $E_0$. It follows that the charged figure shown in Figure 3 creates at the point A a field of strength $3E_0$. The vector $\vec{E}_A$ is directed upward and to the right along the axis of symmetry of the figure.

To answer the third question of the problem, consider the plate shown in Figure 8 (the whole region coloured in some way). Denote by $E_{зел}$ and $E_{син}$ the field strengths created at the point B by the green and blue regions respectively. From the similarity of these regions it follows that $E_{зел} = E_{син}$. The strength of the electric field $E$ created by the whole plate at the point B is, on the one hand, $E = E_0 + E_{син}$, and on the other hand $E = E_B + E_{зел}$, where $E_B$ is the required field strength created by the figure shown in Figure 4. Equating the right-hand sides of the corresponding expressions for $E$, we obtain

$$E_B = E_0.$$

⟦folio 29⟧

---
running_head:
folio:
---

The vector $\vec{E}_B$ is directed upward and to the right along the axis of symmetry of the figure.
Let us use the approach of the previous question and consider the charged plate shown in Figure 9 (again the whole region coloured in some way). The green and blue regions, owing to similarity, create at the point $C$ a field of the same magnitude and direction. Consequently, the field strength created at the point $C$ by the trapezoid indicated in the statement coincides with the field strength created at the same point by the annular sector with angle $30^\circ$. Hence, using the symmetry of the annular sector, we conclude that the vector $\vec{E}_C$ of the field strength created by the trapezoid at the point $C$ is directed along the external bisector of the angle $C$ (Fig. 10). An annular sector whose inner and outer radii differ by a factor of two is (up to similarity) one third of the figure shown in Figure 4. Using the result of the previous question, we get (Fig. 11)

$$E_0 = 2E_C \cos 30^\circ + E_C = E_C \left( \sqrt{3} + 1 \right),$$

$$E_C = \frac{E_0}{\sqrt{3} + 1}.$$

The vector $\vec{E}_C$ is directed along the external bisector of $\angle C$.

A. Zayats

F2855. The figure shows the diagram of an electric circuit with an ideal current source. Such a source delivers to the external circuit an electric current of a given strength, while the voltage at its terminals adjusts to the parameters of the external circuit. When a diode and a lamp connected in series are attached to the contacts $A$ and $B$, the ammeter reading is zero at two nonzero values of the current through the source, $I_{01}$ and $I_{02}$. Assume that the current $I_\pi$ flowing through the lamp and the voltage across it are related by $I_\pi = \alpha U_\pi^{2/3}$. For the diode the current $I_\pi$ is proportional to the square of the voltage across it: $I_\pi = \beta U_\pi^2$. The resistances of the resistors $R_1$, $R_2$ and $R_3$, and also the coefficients $\alpha$ and $\beta$, are unknown.

1) At what nonzero value of the source current $I_{03}$ will the ammeter reading be zero if only the lamp is connected to the points $A$ and $B$?

2) At what nonzero value of the source current $I_{04}$ will the ammeter reading be zero if only the diode is connected to the points $A$ and $B$?

Let the current of the source be $I_0$. The ammeter reading is zero when the bridge is balanced; the current through the resistor $R_2$ and through the element connected to the points $A$ and $B$ is equal to

$$I_{AB} = I_0 \frac{R_3}{R_2 + R_3}.$$

The current through the resistors $R_1$ and $R_3$ is equal to

$$I_1 = I_3 = I_0 \frac{R_2}{R_2 + R_3}.$$

Then the voltage between the points $A$ and $B$ is equal to

$$U_{AB} = I_0 \frac{R_2 R_1}{R_2 + R_3}.$$

⟦folio 30⟧

---
running_head:
folio:
---

Let us introduce the static resistance of the nonlinear element connected to the points $A$ and $B$:

$$R_{AB} = \frac{U_{AB}}{I_{AB}},$$

where $I_{AB}$ is the current flowing through the elements connected to the points $A$ and $B$.

In that case the ammeter reading is zero if $R_{AB}R_3 = R_1R_2$. The current-voltage characteristics of the lamp and the diode are given by the relations

$$I_\pi = \alpha U_\pi^{2/3}, \quad I_\pi = \beta U_\pi^2,$$

or, expressing the voltage through the current,

$$U_\pi = \frac{I_\pi^{3/2}}{\alpha^{3/2}}, \quad U_\pi = \frac{\sqrt{I_\pi}}{\sqrt{\beta}}.$$

The static resistances of the lamp and the diode are respectively

$$R_\pi = \frac{U_\pi}{I_\pi} = \frac{I_\pi^{1/2}}{\alpha^{3/2}}, \quad R_\pi = \frac{U_\pi}{I_\pi} = \frac{1}{\sqrt{I_\pi\beta}}.$$

Then for their series connection the resistance $R_{AB}$ is expressed as follows:

$$R_{AB} = R_\pi + R_\pi = \frac{\sqrt{I_{AB}}}{\alpha^{3/2}} + \frac{1}{\sqrt{\beta I_{AB}}}.$$

This equation reduces to a quadratic one, for the solution of which we use Vieta's theorem:

$$I_{AB} - R_{AB}\alpha^{3/2}\sqrt{I_{AB}} + \frac{\alpha^{3/2}}{\sqrt{\beta}} = 0,$$

$$\sqrt{I_{AB1}I_{AB2}} = \frac{\alpha^{3/2}}{\sqrt{\beta}}, \quad \sqrt{I_{AB1}} + \sqrt{I_{AB2}} = \alpha^{3/2}R_{AB}.$$

Since

$$I_{AB1} = I_{01}\frac{R_3}{R_2 + R_3}, \quad I_{AB2} = I_{02}\frac{R_3}{R_2 + R_3},$$

we have

$$\alpha^{3/2} = \frac{\sqrt{I_{01}} + \sqrt{I_{02}}}{R_{AB}}\sqrt{\frac{R_3}{R_2 + R_3}},$$

$$\sqrt{\beta} = \frac{\sqrt{I_{01}} + \sqrt{I_{02}}}{\sqrt{I_{01}I_{02}}R_{AB}}\sqrt{\frac{R_2 + R_3}{R_3}}.$$

The static resistance of the lamp is equal to $R_{AB} = R_1R_2/R_3$ at a current through it

$$I_\pi = \frac{R_3}{R_2 + R_3}\left(\sqrt{I_{01}} + \sqrt{I_{02}}\right)^2.$$

Then the current through the source is

$$I_{03} = \left(\sqrt{I_{01}} + \sqrt{I_{02}}\right)^2.$$

The static resistance of the diode is equal to $R_{AB} = R_1R_2/R_3$ at a current through it

$$I_\pi = \frac{R_3}{R_2 + R_3}\frac{I_{01}I_{02}}{\left(\sqrt{I_{01}} + \sqrt{I_{02}}\right)^2}.$$

Then the current through the source is

$$I_{04} = \frac{I_{01}I_{02}}{\left(\sqrt{I_{01}} + \sqrt{I_{02}}\right)^2}.$$

D. Rubtsov

F2856. On the principal optical axis of a thin converging lens of focal length $F$ there is a bright monochromatic light source $S$ of wavelength $\lambda$. It is known that the diameter of the lens is $D$, with $\sqrt{\lambda F} \ll D \ll F$. The lens is cut into two identical halves (half-lenses), which are shifted from the initial position (Fig. 1) along the axis. The one half (the upper) turns out to be at a distance $d_1 = 4F/3$ from the source, and the other (the lower) at a distance $d_2 = 2F$.

1) Find at what distances $l_1$ and $l_2$ from the source its images in the upper and lower half-lenses are located.

A screen is placed perpendicular to the axis at some distance $L$ from the source.

2) Describe the picture observed on the screen (depict it schematically in a figure and determine the values of the essential characteristics) for $L_1 = 3F$ and $L_2 = 6F$.

3) At what distance $L_3 > 2F$ is an image in the form of a circle observed on the screen?

The screen is fixed at a distance $L_4 = 40F/9$ from the source.

4) Describe qualitatively and explain the picture observed on the screen, indicating all characteristic details.

5) Let us go from the point where the axis crosses the screen upward to the edge of the observed picture. Determine how many intervals on which the illumination of the screen increases will occur on this path. For the calculation use also the values:
$F = 4$ m, $\lambda = 650$ nm, $D = 5$ cm.

⟦folio 31⟧

---
running_head:
folio:
---

Assume that the original lens was ideal: it possessed the property of tautochronism (rays from one source, passing through different points of it, reach the image point in the same time) and on passing through the focus the phase of the light wave changed abruptly by $\pi$. Let all the rays not falling directly from the source onto the half-lenses form diaphragms.

Each of the half-lenses will give an image (Fig. 2), the distance to which can be found from the thin lens formula. Let $l -$ be the required distance; then from the equalities
$$\frac{1}{F} = \frac{1}{d} + \frac{1}{f} \text{ and } l = d + f$$
we get
$$l = \frac{d^2}{d - F}.$$
The distances $l_1$ and $l_2$ from the source to its images in the upper and lower half-lenses are
$$l_1 = \frac{16F}{3} \text{ and } l_2 = 4F.$$
For $L_1 = 3F$ and $L_2 = 6F$ the beams go on opposite sides of the principal optical axis, so on the screen there appears a uniformly illuminated image in the form of two half-discs of different radii (Fig. 3),

Fig. 3

whose size can be obtained by considering similar triangles. In both cases the radius of the lower half-disc is smaller than that of the upper. For $L_1 = 3F$ the ratio of the radii is
$$\frac{r_B}{r_H} = \frac{l_1 - L_1}{l_1 - d_1} \frac{l_2 - d_2}{l_2 - L_1} = \frac{7}{6},$$
and for $L_2 = 6F -$
$$\frac{r_B}{r_H} = \frac{L_2 - l_2}{l_2 - d_2} \frac{l_1 - d_1}{L_2 - l_1} = 6.$$
Moving the screen from the distance $2F$ to the right, it is not hard to notice that in some position the radii of the half-discs coincide, in the interval from $2F$ to $l_2$.
The required distance $L_3$ is found from the proportion expressing the equality of two similarity coefficients of triangles:
$$\frac{l_1 - d_1}{L_3 - d_1} = \frac{l_2 - d_2}{L_3 - d_2},$$
$$L_3 = \frac{d_2 l_1 - d_1 l_2}{l_1 - l_2 - d_1 + d_2} = \frac{8F}{3}.$$
If the screen is fixed at a distance $L_4 = 40F/9$ from the source, the beams of light from the half-lenses overlap exactly in the upper half-plane of the screen.
The images of the source $S$ at the positions $l_1$ and $l_2$ can be regarded as two secondary point sources $S_1$ and $S_2$, whose phases at a point of the segment between them on the principal optical axis differ by $\pi$ because of the passage of the light wave through the focus in $S_1$. Consequently, a dark spot is observed at the centre of the half-disc (Fig. 4).
As we move from the centre of the picture to the edge, the phase difference of the sources will change,

Fig. 4
(Continued on p. 34)
