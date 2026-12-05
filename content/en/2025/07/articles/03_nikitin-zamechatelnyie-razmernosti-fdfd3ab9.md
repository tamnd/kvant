---
id: 2025-7-nikitin-zamechatelnyie-razmernosti-fdfd3ab9
issue: kvant_2025_7
year: 2025
number: "7"
title: Remarkable Dimensions
authors:
  - Никитин М. А.
rubric: osnovnye-stati
page_first: 4
page_last: 10
page_labels: 3, 5, 7, 8, 8
lang: en
source: kvant_digital
extraction: vision
content_sha256: 94c7bf59c2bec0becddbc5318090503d8a1137979101ccf78c48d1ac6fd64858
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/07/articles/03_nikitin-zamechatelnyie-razmernosti-fdfd3ab9.md
source_content_sha256: cbdb7cc36619e347f7aec253aeb24499cbc131dd695d4a528c5911af31b133f0
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Remarkable Dimensions
M. NIKITIN

PHYSICS DEALS WITH MEASURABLE, or dimensional, quantities. The dimension characterizes the real essence of a physical quantity. Thus the kilogram characterizes the inertial properties of matter, the second the duration of a process, the metre the length or distance between two points in space, the coulomb the amount of electric charge on a body, and so on. Dimensional physical quantities appear in the laws that connect these quantities with one another. Laws usually take the form of algebraic or differential equations that determine functional relations between the related quantities.

A remarkable feature of the equations of physics, and of their solutions, is the equality of the dimensions of the left and right sides of an equation. This feature is widely used in physics for various problems. In particular, dimensional analysis makes it possible to establish the mathematical relations that really exist between the physical quantities describing a physical process. This is especially important when it is difficult to set up the needed physical experiment or to carry out exact mathematical calculations on the basis of the physical equations. In such cases dimensional analysis can give important quantitative relations that allow useful estimates for a better understanding of the specific features of processes or phenomena. Let us note one more useful property of dimensional analysis: it allows one to quickly recover a forgotten physical formula. Let us demonstrate this capability of the method of dimensions.

Suppose you have forgotten the formula that determines the first cosmic

DOI: https://doi.org/10.4213/kvant20250701

velocity $v$, the speed a body needs in order to become an artificial satellite of the Earth in near-Earth orbit. But you remember that this speed is somehow connected with the radius of the Earth $R$. You also know that the motion of bodies in the Earth's gravitational field depends on the acceleration of free fall $g$. Thus you have two parameters at your disposal that may influence the first cosmic velocity. To them one can add the mass of the Earth, since it determines the force of gravitational attraction of bodies and, consequently, the acceleration of free fall. Now you have three parameters on which the first cosmic velocity may depend, and these parameters are interdependent. The mass of the Earth $M$ is proportional to the radius $R$ cubed, and the acceleration of free fall $g$ depends on the mass and radius of the Earth. To find out which parameter is superfluous, let us write the dimensions of all the quantities entering our problem:

$$[v] = \frac{m}{c}, [g] = \frac{m}{c^2}, [R] = m, [M] = \kappa$$.

⟦folio 3⟧

---
running_head:
folio:
---

Obviously, the mass of the Earth is superfluous in this foursome: its dimension does not enter the dimension of velocity. From the three remaining quantities one can form only one combination
$$v = \sqrt{gR},$$
having the dimension of velocity. Substituting into this formula the values $g = 9,81 \text{ m/s}^2$, $R = 6378 \text{ km}$, we find that $v = 7,91 \text{ m/s}$. The value obtained coincides with the first cosmic velocity, which confirms that the formula $v = \sqrt{gR}$ is correct.
The example given demonstrates well the basic rule of dimensions. The rule is as follows. When the method of dimensions is used, the physical quantity to be determined is taken in the form of a product of powers of other physical quantities functionally related to it. In the example under consideration
$$v = g^\alpha R^\beta.$$
Taking the dimensions into account, this relation can be written as
$$m/c = \left( m/c^2 \right)^\alpha \left( m \right)^\beta,$$
from which it follows that
$$\alpha = \beta = \frac{1}{2}.$$
Before going on to other examples of successful use of the method of dimensions, let us note the limitations of this method. The functional relations obtained with its help are valid, as a rule, only up to constant factors, which are determined on the basis of an exact theory or experiment. In the example we have considered the formula $v = \sqrt{gR}$ is exact, but if we had decided to find the second cosmic velocity, we would again have obtained this formula, which gives a value smaller by a factor of $\sqrt{2}$ than the true value of the second cosmic velocity.
Let us consider a few more examples in which the method of dimensions quickly yields useful functional relations between various physical quantities in different situations.

The pressure at the centre of the Earth
Before writing the dimensional formula for the pressure at the centre of the Earth, we determine which parameters the pressure may depend on in the first place. As the main parameter it is natural to choose the mass of the Earth $M$. It determines the force of gravity acting on material bodies. As the next determining parameter it is appropriate to choose the radius of the Earth $R$. It limits the spatial distribution of mass inside the Earth and thus affects the formation of the force field of gravity outside and inside the Earth. As the third parameter it is reasonable to choose the gravitational constant $G$, since it is the link between force and mass in the law of universal gravitation.
In view of the above, we shall look for the pressure at the centre of a celestial body by means of the following equation:
$$p = G^\alpha M^\beta R^\gamma.$$
On its basis we write the equation for the dimensions:
$$\kappa \Gamma / \left( m \cdot c^2 \right) = \left( m^3 / \left( \kappa \Gamma \cdot c^2 \right) \right)^\alpha \left( \kappa \Gamma \right)^\beta \left( m \right)^\gamma.$$
Equating the expressions for the dimensions on the left and on the right, we obtain
$$\alpha = 1, \beta = 2, \gamma = -4.$$
From this we conclude that the pressure at the centre of a celestial body can be estimated by the formula
$$p = \frac{GM^2}{R^4}.$$

⟦folio none⟧

---
running_head:
folio:
---

Let us use the formula obtained to find the pressure at the centre of the Earth. Substituting into the formula the numerical values of the parameters entering it, we find that the pressure at the centre of the Earth is $p = 1,4 \cdot 10^7$ atm. According to reference data, it is approximately $3,7 \cdot 10^6$ atm. As we see, there is a noticeable difference between the pressure at the centre of the Earth obtained by the method of dimensions and its reference value. This difference is precisely due to the fact that the method of dimensions yields only estimates. To obtain more accurate data one must use an exact physical theory.

Gravitational energy of a uniform sphere

Consider a uniform sphere of mass $M$ and radius $R$. These parameters together with the gravitational constant $G$ uniquely determine the force of gravitational attraction and, consequently, the potential energy of the gravitational field. Accordingly, we shall look for the required functional relation for the energy by means of the formula

$$W = G^\alpha M^\beta R^\gamma.$$

On the basis of this relation we have the following equations for the dimensions:

$$\kappa \cdot m^2/c^2 = \left( m^3/\left( \kappa \cdot c^2 \right) \right)^\alpha \left( \kappa \right)^\beta (m)^\gamma.$$

Solving this equation for $\alpha$, $\beta$ and $\gamma$, we obtain

$$\alpha = 1, \beta = 2, \gamma = -1.$$

Taking this into account, the equation for the energy takes the form

$$W = \frac{GM^2}{R}.$$

This equation coincides, up to the factor 3/5, with the exact formula for the potential energy of a uniform sphere obtained from rigorous theoretical calculations. The difference is small, but it once more speaks of the limitations of the method of dimensions.

A more significant defect of the formula obtained is that it

incorrectly gives the sign of the potential energy $W$. As is known, the potential energy of a gravitational field is negative. This holds for attractive forces of any nature. If one remembers the sign of the potential energy, the expressions for the potential energy obtained by the method of dimensions can be useful for approximate calculations.

So, taking into account the clarification about the sign of the potential energy of attractive forces, the formula for $W$ must look like this:

$$W = -\frac{GM^2}{R}.$$

Using this formula, let us estimate the luminous power of a supernova, assuming that before the explosion the star had the mass of the Sun $M = 2 \cdot 10^{30}$ kg. We further assume that the star turned into a white dwarf as a result of collapse. The radius of the white dwarf is $r = 10000$ km, the collapse lasted three weeks, and as a result the star lost 70% of its mass. Let us first estimate the potential energy that will go into radiation energy and kinetic thermal energy in the collapse of the star (we leave aside the phase of the star's turning into a red supergiant). This energy will be equal to

$$E = -\frac{G \cdot 0,1M^2}{R} + \frac{G \cdot 0,1M^2}{r} = \frac{G \cdot 0,1M^2(R-r)}{Rr} \approx \frac{G \cdot 0,1M^2}{r}.$$

⟦folio 5⟧

---
running_head:
folio:
---

Assuming constant radiation, the luminous power of the supernova is
$$W \approx \frac{G \cdot 0,1M^2}{rt} \approx \frac{6,67 \cdot 10^{-11} \cdot 0,1 \cdot 4 \cdot 10^{60}}{10^7 \cdot 2 \cdot 10^6} \text{ W} \approx 1,3 \cdot 10^{36} \text{ W}.$$
The estimate obtained is ten orders of magnitude greater than the energy radiated by the Sun at present, and in order of magnitude it corresponds to observational data on explosions of type I supernovae.
As an exercise, estimate the heating of a protostar formed by the contraction of a primary gaseous interstellar cloud of mass $M$ and radius $R_0$. Assume that in the course of contraction the star does not lose mass, has radius $R$, and that all the work of the gravitational forces goes into increasing the kinetic energy of thermal motion of the matter of the star. In the estimates one may assume that the matter of the protostar consists of hydrogen and is in an ionized state.

Natural oscillations of celestial bodies
As observations and theory show, celestial bodies can oscillate. These oscillations are accompanied by periodic elastic deformations of the medium of the celestial bodies, which can be recorded with special instruments, seismographs. The theory of natural oscillations of celestial bodies is quite difficult because of the mathematical complexity of describing the physical processes occurring in elastic media. The method of dimensions makes it possible to get around this difficulty and to obtain useful relations for analysing such oscillations.
Let us take as determining parameters the mass of the celestial body $M$, its radius $R$ and the modulus of elasticity $E$. The mass and size of celestial bodies determine the density of their matter, that is, its inertial properties, while the modulus of elasticity characterizes the magnitude of the elastic forces of deformation accompanying the oscillations of the celestial body.

So we have three parameters $M, R$ and $E$, by which the frequency of oscillations may be related through a functional relation
$$v = M^\alpha E^\beta R^\gamma.$$
From this follows the relation for the dimensions:
$$1/c = \left( \kappa \Gamma \right)^\alpha \left( \kappa \Gamma / \left( m \cdot c^2 \right) \right)^\beta \left( m \right)^\gamma.$$
Solving it for $\alpha$, $\beta$ and $\gamma$, we obtain
$$\alpha = -\frac{1}{2}, \beta = \frac{1}{2}, \gamma = \frac{1}{2}.$$
As a result the relation for the frequency takes the form
$$v = \sqrt{\frac{ER}{M}}.$$
Let us estimate the frequency of oscillations of the Earth on the basis of this formula, assuming that the modulus of elasticity of the Earth's matter is on average 100 GPa. Substituting $M = 6,0 \cdot 10^{24}$ kg, $E = 100 \cdot 10^9$ kg/($m \cdot c^2$), $R = 6,37 \cdot 10^6$ m, we get $v \approx 3,2 \cdot 10^{-4}$ s$^{-1}$. Correspondingly, the period of these oscillations is $T \approx 3,1 \cdot 10^3$ s.
Seismic oscillations of the Earth with a period of this kind can be recorded in geophysical observations. They are usually observed during very strong earthquakes, when the exciting impulse is strong enough to set up oscillations. One can say that the dimensional approach as a whole worked in this fairly complicated case too.

Molar plasticity energy and the height of mountains
The molar plasticity energy $\varepsilon$ is the energy that must be imparted to one mole of a substance so that a structural rearrangement of atoms occurs and the substance becomes plastic and flowing. In essence,

⟦folio 7⟧

---
running_head:
folio:
---

it is the energy needed to rearrange the atomic bonds in a substance, accompanied by a change in its properties. It is the molar plasticity energy that determines the height of mountains on the Earth when the limiting pressure under their base is reached. When the pressure of the column of mountain material becomes equal to the limiting pressure, the yield strength σ, plastic deformation of the rock begins.

The limiting height of mountains is connected with the yield strength by a simple relation:

$$H = \frac{\sigma}{\rho g}.$$

Data on the yield strength σ and the density ρ of rocks are easy to find in reference books. They allow one to estimate the maximum height of mountains for different rocks. We need to do the inverse problem: on the basis of data on the maximum height of mountains on the Earth, to estimate the molar plasticity energy.

To obtain the required functional relation, as determining parameters we choose the height of the mountain H, the molar mass of its material M, and the acceleration of free fall g, and for the molar plasticity energy we write

$$\varepsilon = H^{\alpha}M^{\beta}g^{\gamma}.$$

For the dimensions we have

$$\kappa \cdot m^2 / \left( m \cdot c^2 \right) = \left( m \right)^{\alpha} \left( \kappa \cdot m \right)^{\beta} \left( m / c^2 \right)^{\gamma}.$$

Equating the expressions for the dimensions on the left and on the right, we obtain

$$\alpha = 1, \beta = 1, \gamma = 1.$$

As a result the molar plasticity energy can be represented in the form

$$\varepsilon = H M g.$$

For the estimates let us assume that the mountain consists of silica, its height is H = 9 km, its molar mass is M = 62·10⁻³ kg/mol, and we obtain the estimated value of the molar plasticity energy: $\varepsilon = 5,6·10^3$ J/mol.

Using this value of $\varepsilon$, we find the energy of plastic deformation for one silica molecule:

$$\varepsilon_M = \frac{\varepsilon}{N_A} = 0,9·10^{-20}$$ J = 0,056 eV,

where $N_A = 6·10^{23}$ 1/mol is the Avogadro number.

The value of $\varepsilon$ found is more than two times smaller than the value obtained from precise measurements and theoretical calculations. Note that when an additional energy of 0,15 eV is imparted to silica molecules, the molecular bonds cease to be rigid and solid silica begins to flow.

The radius of raindrops

Raindrops come in different sizes: very small and fairly large. Let us try to understand why this is so and what physics lies behind it.

The main physical factor determining the existence of water drops is the force of surface tension. This force is of molecular origin. Owing to the curvature of the surface of the drop it creates a counter-pressure directed into the volume of the drop perpendicular to the surface, which does not let water molecules leave the liquid volume. The magnitude of this molecular force must be such that it can resist the thermal motion of the molecules and hold them together at a centre of condensation of water vapour.

In accordance with the physical model of condensation considered, as the governing parameters of this problem we choose the surface tension coefficient of water $\sigma$, which characterizes the force of surface tension, the temperature T, which characterizes the thermal energy of the molecules, and the Boltzmann constant k. The latter quantity, as a rule, appears in calculations connected with temperature. Taking these quantities into account, the equation for the radius of the drop r can be written in the form

$$r = \sigma^{\alpha} T^{\beta} k^{\gamma}.$$

Correspondingly, for the dimensions we have the following:

$$m = \left( \kappa \cdot c^2 \right)^{\alpha} \left( K \right)^{\beta} \left( \kappa \cdot m^2 / \left( c^2 \cdot K \right) \right)^{\gamma}.$$

Solving this equation for $\alpha$, $\beta$ and $\gamma$, we obtain

$$\alpha = -\frac{1}{2}, \beta = \frac{1}{2}, \gamma = \frac{1}{2}.$$

⟦folio 8⟧

---
running_head:
folio:
---

As a result the equation for the radius of the drop takes the form

$$r = \sqrt{\frac{kT}{\sigma}}.$$

Let us make numerical estimates, taking $k = 1,38 \cdot 10^{-23} \text{ kg} \cdot \text{m}^2 / (\text{s}^2 \cdot \text{K})$, $T = 300 \text{ K}$, $\sigma = 0,073 \text{ kg} / \text{s}^2$. As a result we get $r = 2,4 \text{ nm}$. This size is millions of times smaller than the observed sizes of drops. It is connected with the minimum size of the nuclei of drops, the condensation nuclei of water vapour, which are actually observed in experiments.

Let us now try to set another combination of parameters: the surface tension coefficient $\sigma$, the density of saturated water vapour $\rho$, the molar mass M, the gas constant $R$ and the temperature $T$. Here the process of condensation of water vapour is taken into account. For the quantities chosen the functional equation for $r$ can be written in the form

$$r = \sigma^\alpha \rho^\beta M^\gamma R^\psi T^\varphi,$$

and for the dimensions –

$$m = \left( \frac{\text{kg}}{\text{s}^2} \right)^\alpha \left( \frac{\text{kg}}{\text{m}^3} \right)^\beta \times \left( \frac{\text{kg}}{\text{mol}} \right)^\gamma \left( \frac{\text{kg} \cdot \text{m}^2}{(\text{s}^2 \cdot \text{mol} \cdot \text{K})} \right)^\psi K^\psi.$$

Solving this equation for $\alpha$, $\beta$, $\gamma$, $\psi$, $\varphi$, we obtain

$$\alpha = 1, \beta = -1, \gamma = 1, \psi = -1, \varphi = -1.$$

As a result the equation for $r$ takes the form

$$r = \frac{M \sigma}{\rho RT}.$$

Before making estimates by this formula, let us note that in the preceding formula for $r$ inverse dependences on $\sigma$ and $T$ appear. This is apparently because the preceding formula is better suited to describing the physical processes occurring inside the drop, and the last one to processes outside the drop. Let us make numerical estimates on the basis of the last formula, taking $R = 8,31 \text{ kg} \cdot \text{m}^2 / (\text{mol} \cdot \text{s}^2 \cdot \text{K})$, $T = 300 \text{ K}$, $\sigma = 0,073 \text{ kg} / \text{s}^2$, $\rho = 1,5 \cdot 10^{-2} \text{ kg} / \text{m}^3$, $M = 18 \cdot 10^{-3} \text{ kg} / \text{mol}$. As a result we get

$$r = 3,0 \cdot 10^{-5} \text{ m}.$$

This value is thousands of times greater than the previous estimate.

Some support for the last estimate is provided by measurement data obtained in cloud chambers. These chambers were widely used in the past for recording the tracks of charged particles. According to the observations, the size of drops in cloud chambers ranges from one to 50 microns, which agrees reasonably well with the estimate $r = 3 \cdot 10^{-5} \text{ m}$.

The estimates of drop size presented above and the experimental data show that water drops can be of very different sizes: from nanometres to microns. It is noteworthy that these sizes are much smaller than the sizes of raindrops, which can reach several millimetres. Why is this so? The answer is as follows. Drops of very small size should be regarded as primary drops, from which larger drops are then formed by coalescence. Coalescence turns out to be the energetically more favourable physical process in accordance with the principle of minimum potential energy. Because water is incompressible, the surface area of the water of the drop formed is smaller than the total surface area of the coalescing drops (the radius of the newly formed drop is $r = r_0 N^{2/3}$, where $r_0$ is the radius of the original drops, $N$ is the number of coalescing drops). This leads to a decrease in the potential energy of surface tension, which is proportional to the surface area of the drop. Thus, when drops coalesce the system

⟦folio 8⟧

---
running_head:
folio:
---

passes into an energetically more stable state with smaller potential energy. The potential energy lost in this way goes into the work of moving water from the original drops into the merged drop. A process of coalescence of drops of this kind goes on continuously. It results in drops of different sizes existing in rain, from the very smallest to the observed drops with a diameter from 0,1 mm to 6–7 mm. The upper limit is due to the fact that, for various physical reasons, drops that are large in size become unstable and break up into smaller ones.

Reference books often give a formula for calculating the size of liquid drops in which the acceleration of free fall appears: $r \approx \sqrt{\frac{\sigma}{\rho g}}$. It is obtained by taking into account the action of the capillary effect and the force of gravity. The size of drops calculated by this formula is $r \approx 3,0$ mm. It is close to the size of observed raindrops, but the formation of these drops occurs through the flow of liquid from a capillary tube into the volume of the drop under the action of gravity. In essence, an accelerated process of coalescence of drops takes place.

Surface tension of atomic nuclei

The nuclei of atoms consist of nucleons: protons and neutrons. They are held together by nuclear forces, which at nuclear distances of the order of $10^{-14}$ m are considerably stronger than the forces of electrical repulsion of the protons. There is one important difference between nuclear and electrical forces: nuclear forces are short-range, and electrical forces are long-range. For this reason, as the number of protons and the size of the nucleus increase, a moment comes when nuclear forces can no longer counteract the electrical ones. As a result, nuclei with a very large number of protons do not exist.

One of the remarkable properties of atomic nuclei is their similarity to a liquid drop. Just as in a liquid drop, surface tension forces play an important role in the nucleus. They arise from the nuclear interaction of nucleons and counteract the departure of nucleons beyond the nucleus. The competition between the forces of surface tension and the electrical forces of repulsion of the protons is what ensures the stability of the nucleus.

Using data on the structure of the nucleus and its size, let us try to obtain a functional relation between the surface tension coefficient of nuclear matter $\sigma$, its charge $q$ and its radius $r$. For $\sigma$ we write the following functional equation:

$$\sigma = q^\alpha r^\beta \varepsilon_0^\gamma,$$

where $\varepsilon_0$ is the electric constant, introduced so that the right side of the equation contains one more physical quantity with the dimension of the coulomb. Otherwise it would be impossible to obtain a balance of the dimensions of the right and left sides. Accordingly, for the dimensions we have the following relations:

$$\frac{\kappa r}{c^2} = \left( K \lambda \right)^\alpha \left( m \right)^\beta \left( K \lambda^2 \cdot c^2 / \left( \kappa r \cdot m^3 \right) \right)^\gamma.$$

Solving this equation for $\alpha$, $\beta$ and $\gamma$, we obtain

$$\alpha = 2, \beta = -3, \gamma = -1.$$

As a result the equation for the surface tension coefficient takes the form

$$\sigma = \frac{q^2}{\varepsilon_0 r^3}.$$

Let us use the formula obtained to estimate the surface tension coefficient of nuclear matter. But before that we artificially introduce into it the factor $\frac{1}{4\pi}$. This factor always appears alongside the electric constant, and its value is noticeable enough for estimates. We set the charge of the nucleus in the form $q = Ze$, where $Z$ is the atomic number of the element in the periodic table, $e$ is the proton charge, equal in magnitude to the electron charge. Taking these additions into account, we write the formula for $\sigma$ as follows:

$$\sigma = \frac{(Ze)^2}{4\pi \varepsilon_0 r^3}.$$
