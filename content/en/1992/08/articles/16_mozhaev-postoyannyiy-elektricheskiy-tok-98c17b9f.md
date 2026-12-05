---
id: 1992-8-mozhaev-postoyannyiy-elektricheskiy-tok-98c17b9f
issue: kvant_1992_8
year: 1992
number: "8"
title: Direct Electric Current
authors:
  - Можаев В. В.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 53
page_last: 58
page_labels: 51-56
lang: en
source: kvant_digital
extraction: vision
content_sha256: 37fde12ab1ab308579ed4245b62390806d7df700676048619900f8622962cbde
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/08/articles/16_mozhaev-postoyannyiy-elektricheskiy-tok-98c17b9f.md
source_content_sha256: 4e66d651ce041d0918d8581216355787c20ece5f56ef8ca50c705b40b53782fe
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 51⟧

---
running_head:
folio:
---

Direct
Electric Current
Candidate of Physical and Mathematical Sciences
V. MOZHAEV

An electric current is the ordered motion of charge carriers. There are many ways to set them in motion. This can be done mechanically: for example, by making a charged belt move (the Van de Graaff generator) or by making use of the free fall of charged water drops in the atmosphere (part of the system of the Earth's electric currents). In power stations the free charge carriers in the windings of a generator are set in motion by the Lorentz force. But the main actor, the creator of electric current, is of course the electric field. It is under its action that free charge carriers (as a rule, electrons) in our household electrical appliances perform ordered motion, that is, an electric current flows in their windings. In this article we consider only the special case when the current is direct.

For simple unbranched circuits the currents and voltages can be calculated with the help of Ohm's law. In the case of branched electric circuits the relations for currents and voltages are established with the help of the so-called Kirchhoff rules.

Kirchhoff's first rule follows from the law of conservation of charge and consists in the fact that the algebraic sum of the currents meeting at a point where conductors branch (a node) is equal to zero. It is customary to count currents flowing into the node as positive and those flowing out of it as negative, but the reverse is also possible.

Kirchhoff's second rule is a consequence of Ohm's law for the simplest

⟦folio 52⟧

---
running_head:
folio:
---

closed circuit. It states: in any closed loop singled out in a complicated circuit, the algebraic sum of the emfs acting in this loop is equal to the algebraic sum of the voltage drops across the separate sections of the loop. Here any emf of the loop can be chosen as positive, and all the others will then have a quite definite sign, depending on their polarity relative to the chosen one. If some source is connected in series with the reference source we have chosen, whose emf we count as positive, then its emf will also be positive, and if it is connected in opposition, the emf will be negative. Now as to the algebraic sum of the voltage drops. First one must sort out the directions of the currents in the circuits, since the signs of the voltage drops will be determined by these directions. So, a current will be positive if it flows in the direction that coincides with the direction of the current that would flow through the given section under the action of only the one reference emf we have chosen (in the absence of the other sources of emf). The opposite direction of the current will correspond to its negative value.

Let us explain these rules with a concrete example.

Problem 1. The sources of electric current in the electrical equipment of an automobile are the direct-current generator G and the storage battery A connected in parallel with it (Fig. 1). The emf of the battery is $E_1 = 12$ V, its internal resistance is $r_1 = 0,15$ Ω. The emf of the generator is $E_2 = 14$ V, its internal resistance is $r_2 = 0,05$ Ω. Find the dependence of the current $I_A$ flowing through the battery on the current $I_n$ consumed by the load (a resistor of resistance R). Draw the graph of the dependence $I_A(I_n)$.

The direction of the current $I_H$ in our case is unambiguous: it will always be directed as shown in Figure 2. The directions of the currents $I_\Gamma$ (through the generator) and $I_A$ (through the battery) can be chosen arbitrarily — our choice is shown in Figure 2.

For the node $a$, by Kirchhoff's first rule we can write

$$I_\Gamma + I_A - I_H = 0.$$

This equation contains three unknowns, but we are interested in the relation between $I_A$ and $I_H$, so the problem in fact reduces to finding two unknowns.

We obtain the second equation by using Kirchhoff's second rule. For this we choose the closed loop abcdefa. (In our case the choice is unambiguous, since we cannot use the other two loops — the resistance R is not known to us.) If the generator is chosen as the reference source, then the algebraic sum of the emfs in the loop will be $E_2 - E_1$, the algebraic sum of the voltage drops will be $I_\Gamma r_2 - I_A r_1$, and Kirchhoff's second rule will take the form

⟦folio 53⟧

---
running_head:
folio:
---

$$E_2 - E_1 = I_\Gamma r_2 - I_A r_1.$$

Eliminating $I_\Gamma$ from the two equations obtained, we find the relation between $I_A$ and $I_H$:

$$I_A = I_H \frac{r_2}{r_1 + r_2} - \frac{E_2 - E_1}{r_1 + r_2}.$$

This linear dependence $I_A(I_H)$ for the given numerical parameters is shown in Figure 3. As can be seen, at load currents $I_H < 40$ A the battery will be recharged ($I_A < 0$), and at load currents $I_H > 40$ A the battery will discharge.

Problem 2. With the key $K$ closed, the voltmeter $V_1$ reads 0,8€, where $E - \partial C$ of the battery (Fig. 4). What will the voltmeters $V_1$ and $V_2$ read with the key closed, if their resistances are equal?

The statement of the problem says nothing about the internal resistance of the battery, but the reading of the voltmeter $V_1$ with the key $K$ closed is not equal to the value $\partial C$ of the source; hence, like any real battery, the given battery has some internal resistance. Denote it by $r$.

In the first case, when the key $K$ is closed, the voltmeter $V_2$ can be removed from the circuit: no current flows through it and the potential difference across it is zero. Then the current $I_1$ in the circuit can be found by Ohm's law for the simplest closed circuit:

$$I_1 = E / (R + r),$$

where $R$ is the resistance of the voltmeter. On the other hand, by Ohm's law for a section of the circuit (the voltmeter $V_1$)

$$I_1 = 0,8€ / R.$$

From these expressions we find $r/R = 0,25$.

With the key open the readings of the voltmeters will be the same, since they are connected in series and their resistances are equal. Let the reading of each voltmeter be $U$. We write the equation for the current $I_2$ in the new circuit: on the one hand,

$$I_2 = E / (2R + r),$$

on the other hand,

$$I_2 = U / R.$$

From these expressions, using the ratio $r/R$ obtained earlier, we find $U = E / (2 + r/R) = 4/9€.$

Problem 3. To measure large currents in the circuit $AA'$ a resistor of resistance $r_w$ is used as a shunt; in parallel with it, through resistors of resistance $r_1 = 2$ Ω and $r_2 = 91$ Ω, a galvanometer $G$ with internal resistance $r_e = 8$ Ω is connected (Fig. 5). In position $B$ of the switch $K$ the full scale of the instrument corresponds to a current in the circuit $AA'$ of $I_1 = 10$ A, and in position $B$ to a current of $I_2 = 100$ A. Find the resistance of the shunt.

Consider the case when the switch $K$ is in position $B$ (Fig. 6). Let in the circuit $AA'$ flow a current $I_1 = 10$ A, and let the needle of the galvanometer deflect over the whole scale. Denote the current flowing through the shunt by $I_{ii}$, and through the galvanometer by

⟦folio 54⟧

---
running_head:
folio:
---

$I_r$. According to Kirchhoff's first rule,
$$I_1 = I_m + I_r.$$

Kirchhoff's second rule for the closed circuit has the form
$$I_m r_m - I_r (r_r + r_1) = 0.$$

Eliminating the current $I_m$ from these equations, we obtain
$$I_1 r_m = I_r (r_1 + r_r + r_m).$$

Now consider the second case, when the switch $K$ is in position $B$ and in the circuit $AA'$ a current $I_2 = 100$ A flows. Since in this case too the needle of the galvanometer is at the end of the scale, the current through the galvanometer retains its value. By analogy with the first case we can write at once
$$I_2 r_m = I_r (r_1 + r_c + r_r + r_m).$$

Solving this equation together with the analogous equation for the first case allows us to find $r_m$:
$$r_m = \frac{I_1}{I_2 - I_1} r_2 - r_1 - r_r = \frac{1}{9} \text{ Ω}.$$

Problem 4. Will a current flow through the ideal diode $D$ in the circuit shown in Figure 7? If so, what will it be equal to?

Suppose that no current flows through the diode (the diode is blocked). This can be only if the potential of the point $b$ is greater than the potential of the point $a$ or equal to it:
$$\varphi(b) - \varphi(a) \geq 0.$$

But in the absence of current through the diode the potentials of these points relative to earth will be equal respectively to:
$$\varphi(a) = \frac{U_0 R_3}{R_1 + R_3} = +75 \text{ V},$$
where $U_0 = 100$ V, $R_1 = 1$ kΩ, $R_3 = 3$ kΩ,
and
$$\varphi(b) = \frac{U_0 R_4}{R_2 + R_4} = +66 \frac{2}{3} \text{ V},$$
where $R_2 = 2$ kΩ, $R_4 = 4$ kΩ.

As can be seen, $\varphi(a) > \varphi(b)$. This means that the diode must be open and a current must flow through it. It is for this case that Figure 7 shows by arrows the currents $I_1, I_2, I_3, I_4, I_\pi$ flowing in the circuit. We have five unknowns, and our task is to compose the fifth equation.

Since the resistance of an open diode is zero, the potentials of the points $a$ and $b$ are equal: $\varphi(a) = \varphi(b)$. From this it follows that
$$I_1 R_1 = I_2 R_2, I_3 R_3 = I_4 R_4.$$

From the condition of conservation of charge we obtain
$$I_1 + I_2 = I_3 + I_4, I_1 = I_3 + I_\pi.$$

The potential difference $U_0$ is equal to the sum of the voltage drops across $R_1$ and $R_3$:
$$U_0 = I_1 R_1 + I_3 R_3.$$

⟦folio 55⟧

---
running_head:
folio:
---

Solving the system of five equations together allows us to find the required current:
$$I_\pi = 4 \text{ мА}.$$

Problem 5. A flat plate carrying a charge q is placed in a plane capacitor connected to a source with constant emf and internal resistance r (Fig. 8). What will an ideal voltmeter connected to the terminals of the source show if the plate is moved with constant velocity v? The distance between the plates of the capacitor is d.

We shall consider the steady regime, when the charged plate moves with constant velocity and a constant current flows in the circuit.

Let at some arbitrary moment of time the charged plate be at a distance x from the right plate of the capacitor and d—x from the left, and let at this moment the charge on the plates of the capacitor be Q and the current in the circuit be I (Fig. 9). The potential difference between the plates of the capacitor is, on the one hand, equal to $E_0 d + E_1 (2x - d)$, where $E_0 = Q / (\varepsilon_0 S)$ is the strength of the electric field created by the charges of the capacitor plates (S is the area of the plates), and $E_1 = q / (2\varepsilon_0 S)$ is the strength of the field created by the charge of the moving plate. On the other hand, this potential difference, with the chosen direction of the current, is equal to $E + I r$. Equating the two expressions for the potential difference, we obtain the equation

$$\frac{Q}{\varepsilon_0 S} d + \frac{q}{2\varepsilon_0 S} (2x - d) = E + I r.$$

Differentiating both sides of this equation with respect to time and taking into account that $Q' = -I, x' = v$, and $I' = 0$ (in our case $I = \text{const}$), we obtain the value of the current:

$$I = qv/d.$$

The voltmeter will then show the voltage

$$U = E + \frac{qv}{d} r.$$

All that we have considered so far has concerned, as it were, the technical side of the laws of direct current. But both in Ohm's law for a section of a circuit and in Kirchhoff's rules the physical side of the mechanism of conduction is also hidden. Let us discuss it too.

Problem 6. Find the relation between the current density j and the strength E of the electric field inside a conductor (Fig. 10). Let us single out inside the conductor a small element of cross-sectional area ΔS and length Δl. Its resistance is $\Delta R = \rho \Delta l / \Delta S$. Ohm's law for this element will have the form

$$I \frac{\Delta S}{S} = \frac{\Delta U}{\Delta R} = \frac{E \Delta l}{\rho \Delta l / \Delta S} = \frac{1}{\rho} E \Delta S.$$

In the case of uniform distribution of the current over the cross-section the current density is

$$j = \frac{I}{S} = \frac{1}{\rho} E.$$

We have obtained a relation between the absolute values j and E. But, as it turns out, the same relation exists between the vectors $\vec{j}$ and $\vec{E}$:

$$\vec{j} = \frac{1}{\rho} \vec{E}.$$

This fundamental relation, connecting at any point of a homogeneous substance the current density with the strength of the electric field, is called the differential form of Ohm's law.

Problem 7. A direct current I flows through two conductors connected in series, with the same cross-sectional area S but different resistivities $\varrho_1$ and $\varrho_2$ ($\varrho_2 > \varrho_1$) (Fig. 11). Determine the surface charge density that arises at the interface of the conductors.

From the equality of the cross-sections of the conductors it follows that the current densities in both conductors will be the

⟦folio 56⟧

---
running_head:
folio:
---

$$j_1 = j_2 = I/S.$$
According to the differential form of Ohm's law, the strengths of the electric field inside the conductors will be equal respectively to
$$E_1 = \varrho_1 I/S \text{ and } E_2 = \varrho_2 I/S.$$
We see that on passing through the interface of the conductors the strength of the electric field undergoes a jump
$$\Delta E = E_2 - E_1 = (\varrho_2 - \varrho_1) I/S,$$
and this means that there is an uncompensated charge at the interface.
Let the surface density of the uncompensated charge be $\sigma$. This charge will create on both sides of the interface an additional electric field strength equal to $\sigma/(2\varepsilon_0)$. If we denote by $E_0$ the strength of the electric field created only by the current source, then the total field strength in the first conductor is
$$E_1 = E_0 - \sigma/(2\varepsilon_0),$$
and in the second conductor
$$E_2 = E_0 + \sigma/(2\varepsilon_0).$$
Consequently the jump in the field strength is
$$\Delta E = E_2 - E_1 = \sigma/\varepsilon_0.$$
Equating the two expressions for $\Delta E$, we obtain
$$\sigma = \varepsilon_0(\varrho_2 - \varrho_1) I/S.$$
The sign of the charge at the interface of the conductors is determined by the difference $\varrho_2 - \varrho_1$. In our case this quantity is positive, so the charge will be positive.
Problem 8*. Through a soap bubble of radius $R$ and film thickness $\delta$ a current of strength $I$ is passed, as shown in Figure 12. Determine the magnitude and direction of the vector of the electric field strength inside the film at the point $A$. The resistivity of the film material is $\varrho$.
It is clear that the plane of symmetry for the distribution of current density over the film of the bubble will be the plane $PP'$, located at an angle of $45^\circ$ to the axes of symmetry of the sphere along which the current $I$ flows (Fig. 13). This plane will at the same time be an equipotential surface, so the vectors of the electric field strength and of the current density at the points where the plane $PP'$ intersects the sphere will be perpendicular to this plane.
Let us pass through the film of the bubble, symmetrically with the current $I$, one more current — $I_1$, as shown in Figure 13. The plane $PP'$ will be an equipotential surface for the current $I_1$ too, and the electric field strength and current density at the point $A$ will be the same as for the current $I$. If we denote the current density at the point $A$ for the current $I$ by $\vec{j}_A$, then when the currents $I$ and $I_1$ flow simultaneously it will be equal to $2\vec{j}_A$.
Now let us look at our superposition of currents from another side. We can consider that two currents flow through the film of the bubble in mutually perpendicular directions — along the horizon-
