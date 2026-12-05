---
id: 2025-9-vlasov-adiabaticheskie-invariantyi-b221d512
issue: kvant_2025_9
year: 2025
number: "9"
title: Adiabatic Invariants
authors:
  - Власов А. И.
rubric: osnovnye-stati
page_first: 4
page_last: 12
page_labels: 3, 5, 7, 9, 9, 10
lang: en
source: kvant_digital
extraction: vision
content_sha256: 94ef11fbf80f2663604fe7f9f50600d1811fafdf1fdea8099fe03a8e0304c234
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/09/articles/03_vlasov-adiabaticheskie-invariantyi-b221d512.md
source_content_sha256: 090262fa8d89ce36d16537db7064403fca2aede39338fdedf1e60bffe9125784
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Adiabatic invariants
A.VLASOV

LET US HOPE THAT THE MEANING of the words "adiabat" and "invariant" is clear to senior school pupils, and skip the history of the concept of the "adiabatic invariant" and the studies of great physicists and mathematicians devoted to this very beautiful problem. Let us begin with simple problems, whose theme and method of solution will be our unusual introduction to the problem of the adiabatic invariant. First we shall see, then we shall try to understand. The mathematics of the problems will not be very difficult, but familiarity with the derivative and the ability to compute the simplest integrals are assumed. The computer will be a good helper for us in checking and graphically illustrating the solutions.
First, a quite simple problem.
Problem 1. Very slowly but surely
The motion of a small puck on a smooth horizontal surface is bounded by two vertical walls (Fig. 1).

Fig. 1

The wall on the left is at rest, and the wall on the right begins moving to the left with a constant speed considerably smaller than the initial speed of the puck (u << v₀). Determine by what factor the kinetic energy of the puck changes if the distance between the walls is reduced by a factor of n. All collisions are considered absolutely elastic.

Let us determine the change in the speed of the puck at a single collision. We pass to the frame of reference of the moving wall. The puck approaches the wall with speed (v + u)

and recedes with the same speed in magnitude (after the absolutely elastic collision). Returning to the stationary frame leads to the result

Δv = 2u.

The next collision occurs after a time (if the changes in speed and in the distance between the walls are regarded as small quantities)

τ = $\frac{2x}{v}$.

In a time interval Δt that is considerably greater than τ, the wall is displaced by a small amount Δx, having undergone a fairly large number of collisions Δn in the process. Regarding τ as approximately constant, we obtain

Δx = uΔt, Δt = $\frac{\Delta x}{u}$, Δn = $\frac{\Delta t}{\tau}$ = $\frac{\Delta x}{u}$ $\frac{v}{2x}$.

The change in speed over this time is

Δv = - $\frac{\Delta xv}{u \cdot 2x}$ · 2u.

Here the "minus" sign shows that when the distance between the walls increases (Δx > 0) the speed decreases, and when the distance decreases the speed grows. From the last relation we find, in the process of "compressing" the system:

Δvx + Δxv = 0, Δ(vx) = 0, vx = inv.

Using this invariant, it is easy to obtain the answer to the question of the problem. We write the equation of the invariant (the conservation law):

v₀x₀ = vx,

whence

v = v₀ $\frac{x_0}{x}$ = nv₀ → $\frac{E_K}{E_{0K}} = n^2$.

⟦folio 3⟧

---
running_head:
folio:
---

Note that the invariant obtained can be expressed through the energy and the period of the motion:
$$vx = inv \rightarrow px = inv \rightarrow E\tau = inv.$$
It is interesting to look at the computer picture (Fig. 2) of the motion in phase
Fig. 2
space (the space of coordinate and momentum, the favourite space of the theory of oscillations). For clarity the wall is made to move fairly fast. Over 10 periods of motion the distance between the walls decreased by half. The phase trajectory of one period of motion is a rectangle, whose area ($S = mv_0x_0 = 2$) remains constant in accordance with the invariant found.
The history of the next problem is connected with the names of great physicists: Rayleigh, Lorentz, Einstein.

Problem 2. The Rayleigh-Lorentz pendulum
Lorentz proposed considering the problem of the motion of a somewhat unusual pendulum: the thread on which a weight is suspended is clamped between two fingers; by slowly moving them along the thread in the vertical direction, one can change the length of the pendulum and, hence, its period. And what will happen to the energy of the oscillations? Einstein's answer, according to Lorentz, followed almost instantaneously: the energy of the system will change in proportion to the frequency of the oscillations. Try to solve this problem and be convinced of the great physicist's genius.

We replace the "Lorentz fingers" by a small smooth ring through which the thread of the mathematical pendulum is passed (Fig. 3). The ring is lowered very slowly, reducing the "working" part of the pendulum's suspension. For completeness of the solution of this interesting problem, let us obtain the dynamical equation of the oscillations, which is needed for computer modelling. The relation between the Cartesian coordinates and the angle of deflection has the form
$$x = l\sin\varphi, y = l(1 - \cos\varphi).$$
Time derivatives (we assume that the length of the thread changes uniformly with speed $u$):
$$x' = l'\sin\varphi + l\cos\varphi \cdot \varphi',$$
$$y' = l'(1 - \cos\varphi) + l\sin\varphi \cdot \varphi',$$
$$x'' = 2l'\cos\varphi \cdot \varphi' - l\sin\varphi \cdot \varphi'' + l\cos\varphi \cdot \varphi'',$$
$$y'' = 2l'\sin\varphi \cdot \varphi' + l\cos\varphi \cdot \varphi'' + l\sin\varphi \cdot \varphi'.$$
The dynamical equation in Cartesian coordinates:
$$m\left(2l'\cos\varphi \cdot \varphi' - l\sin\varphi \cdot \varphi'' + l\cos\varphi \cdot \varphi''\right) = -T\sin\varphi,$$
$$m\left(2l'\sin\varphi \cdot \varphi' + l\cos\varphi \cdot \varphi'' + l\sin\varphi \cdot \varphi''\right) = T\cos\varphi - mg.$$
After solving this system (we multiply the first equation by cosφ, the second by sinφ and add) we obtain the angular dynamical equation:
$$\varphi'' = -\frac{g}{l_0 - ut}\sin\varphi - 2\frac{u\varphi'}{l_0 - ut}.$$
This differential equation is nonlinear (the sine is to blame). For small oscillations it simplifies:
$$\varphi''(t) = -\frac{g}{l_0 - ut}\varphi - 2\frac{u\varphi'}{l_0 - ut}.$$
But for school pupils its solution (integration) is difficult. We shall get around this difficulty

⟦folio none⟧

---
running_head:
folio:
---

When the ring is lowered slowly (or held in place), a force is needed, the magnitude of whose vertical component is determined by the tension of the thread and the angle of its deviation from the vertical (Fig. 5):

$$F = T (1 - \cos \varphi) \approx T \frac{\varphi^2}{2}$$

For small angles of deflection the oscillations are harmonic:

$$\varphi = \varphi_0 \sin \omega t$$

$$F = T \frac{\varphi_0^2}{2} \sin^2 \omega t = T \frac{\varphi_0^2}{4} (1 - \cos 2\omega t).$$

Evidently the mean value of the force over a period of oscillation is equal to (taking into account that for small oscillations $T \approx mg$ and the integral of the cosine is 0)

$$\bar{F} = mg \frac{\varphi_0^2}{4}$$

The work of displacing the ring is equal to the change in the energy of the oscillations. This equality in differential form is

$$mg \frac{\varphi_0^2}{4} (-dl) = dE.$$

We divide this equation by the amplitude of the potential energy of the oscillations $E = mgl \frac{\varphi_0^2}{2}$:

$$-\frac{1}{2} \frac{dl}{l} = \frac{dE}{E}$$.

After integration we obtain the invariant:

$$E \sqrt{l} = inv.$$

Taking into account the formula for the period of oscillation $T = 2\pi \sqrt{\frac{l}{g}}$ and the formula $T = \frac{2\pi}{\omega}$, the invariant can be written in the form predicted by Einstein

$$ET \rightarrow \frac{E}{\omega} = inv.$$

Now the traditional picture of oscillations in phase space. For constant length of the pendulum the energy of the oscillations is conserved. For small amplitudes this conservation law is written by the formula (in angular variables $p_\varphi = ml^2\varphi'$ is

⟦folio 5⟧

---
running_head:
folio:
---

the angular momentum of the pendulum bob about the suspension point)
$$E = m l^2 \frac{\varphi'^2}{2} + m g l \frac{\varphi^2}{2}.$$
This expression can be transformed to the canonical form of the equation of an ellipse:
$$\frac{p^2_\varphi}{2 m l^2 E} + \frac{\varphi^2}{2 E/(m g l)} = 1.$$
The semi-axes of the ellipse:
$$a = \sqrt{\frac{2 E}{m g l}}, b = \sqrt{2 m l^2 E}.$$
The most interesting quantity is the area bounded by the elliptic curve; it is what equals the invariant:
$$S = \pi a b = E \cdot 2 \pi \sqrt{\frac{l}{g}} = E T = inv.$$
Figure 6 shows the phase trajectory of five oscillations. When the length of the pendulum changes
$$\varphi_k$$
the trajectory is no longer closed. Here, for clarity, the rate of change of the pendulum's length is made large. During these oscillations the length of the pendulum decreased by half. But even at such a rate of change of the pendulum's length, the quantity of area (swept by the thread) over a period of motion is invariant.
Now a problem with an adiabatic twist.
Problem 3. What the variability of mass leads to
The load of a horizontal spring pendulum is a cylindrical vessel with liquid (Fig. 7; the volume of the vessel is divided by vertical partitions to prevent oscillations of the liquid level). The spring constant

Fig. 7
is k. A fine vertical rain falls, and the mass of the container with water increases with a very small constant mass rate μ. At the initial instant the velocity amplitude of the oscillations is v₀, and the mass of the vessel with liquid is m₀. Determine the parameters of the pendulum's oscillations (period, amplitudes) after a time t >> T. How will the result change if the mass slowly decreases at the same rate μ (for instance, by evaporation or by leaking through a small hole in the bottom of the vessel)?

To derive the invariant we use the dynamical and energy equations:
$$-k x = \frac{d}{dt} (m v) = \mu v + m \frac{d v}{d t},$$
$$E = m \frac{v^2}{2} + k \frac{x^2}{2}.$$
Let us write the change of energy:
$$\frac{d E}{d t} = \mu \frac{v^2}{2} + m v \frac{d v}{d t} + k x v.$$
Using the dynamical equation, we get rid of kx:
$$\frac{d E}{d t} = \mu \frac{v^2}{2} + m v \frac{d v}{d t} - \left(\mu v + m \frac{d v}{d t}\right) v.$$
After simplification we obtain
$$\frac{d E}{d t} = -\mu \frac{v^2}{2}.$$
The speed of the container with liquid during a single period of oscillation can be regarded as varying according to a harmonic law:
$$v = v_0 \sin \sqrt{\frac{k}{m}} t.$$
Let us substitute this expression into the formula for the change of energy:
$$d E = -\mu dt \frac{v_0^2}{2} \sin^2 \sqrt{\frac{k}{m}} t =$$
$$= -\mu dt \frac{v_0^2}{2} \cdot \frac{1}{2} \left(1 - \cos 2 \sqrt{\frac{k}{m}} t\right).$$

⟦folio 7⟧

---
running_head:
folio:
---

The computer trajectory of the oscillations in phase space (Fig. 9) shows that the area of the ellipse is not conserved (it decreases in proportion to the mass; the phase trajectory "contracts"). The solution of problem 3 is complete.

Now we can return to the topic "The adiabatic invariant". The examples considered prove the validity of the following law. Suppose a physical system is in a periodic process whose period $T$ is determined by a parameter $\lambda$. When this parameter changes slowly ($\frac{d\lambda}{dt} T \ll \lambda$), such a system may have a so-called adiabatic invariant, whose value is determined by the integral over the contour of one period of the phase trajectory:

$$I = \frac{1}{2\pi} \oint pdq.$$

Here $p$ and $q$ are, respectively, the generalized momentum and the generalized coordinate of a one-dimensional system during its motion. When the parameter $\lambda$ changes, the phase trajectory ceases to be closed. The integral, henceforth the phase invariant, is equal, up to the constant factor $1/(2\pi)$, to the area swept by the radius vector on turning through the phase angle $2\pi$ (Fig. 10). For a system in a regime of harmonic oscillations the invariant can be represented by the formula, which we shall call Einstein's formula:

$$\frac{E}{\omega} = ET = inv.$$

But one must be careful with faith in the existence of a standard invariant. This was shown by the problem of the spring pendulum with evaporating mass, where the parameter (the mass) changes without external action.

The name "adiabatic invariant" was introduced by Ehrenfest. The reason for this name is not only the slowness and, correspondingly, the equilibrium character of the process. An adiabatic process is a process without external heat exchange. The mean energy of a quantum thermodynamic system can be written through the probabilities $p_i$ of the possible energy states $E_i$:

$$\bar{E} = \sum_{i=1}^{N} E_i p_i.$$

The differential of the energy splits into two sums in accordance with the first law of thermodynamics:

$$d\bar{E} = \sum_{i=1}^{N} dE_i p_i + \sum_{i=1}^{N} E_i dp_i = \delta A + \delta Q.$$

From this it is seen that the "quantity of heat" (the second term) is responsible for the change in the probabilities of the energy levels, while the presence of "work" (the first term) leads to a change of the energy spectrum.

In an adiabatic process the system does not change its quantum state. The invariant (in addition to the phase one) is the parameter that determines the quantum state. A good illustration of this statement is Rayleigh's problem on the adiabatic invariant of a string.

Problem 4. Rayleigh's string

Let a stretched string perform small oscillations in the regime of the second mode. The length of the string equals the wavelength (two

⟦folio 9⟧

---
running_head:
folio:
---

antinodes; Fig. 11). The left end of the string is passed through a ring (the diameter of the string is slightly smaller than the inner diameter of the ring). The ring moves very slowly to the right along the x axis, changing the working length of the string. Determine the change in the amplitude of the oscillations when the length of the string changes by a factor of two. Regard the following quantities as known: $\rho$ - the linear density of the string, $f$ - the tension of the string, $y_0$ - the initial amplitude of the oscillations.

First we make an important remark. When the length of the string changes adiabatically, its oscillations (with a change of frequency and possibly of amplitude) will remain in the regime of the second mode. The number $n = 2$ will be an invariant.

Now we give the proof (derivation) of Rayleigh's invariant. Let us recall the basic formulas of the physics of string oscillations. The wave speed, the wavelength and the period of oscillation for mode $n$ are respectively
$$v = \sqrt{\frac{f}{\rho}}, \lambda = 2 \frac{l}{n} = v T, T = 2 \frac{l}{n} \sqrt{\frac{\rho}{f}}.$$
The oscillations of the points of the string (in the state of mode $n$) are described by a function of coordinate and time:
$$y(x,t) = y_0 \sin \frac{n\pi}{l} x \cdot \sin \frac{2\pi}{T} t.$$
The force that moves (or holds) the ring depends on the angle of inclination of the string at point 0, which depends on time. For small oscillations
$$F(t) = f\left(1 - \cos \varphi(t)\right) \approx f \frac{\varphi^2}{2}.$$
The mean value of the force over a period of oscillation (the tension of the string for small oscillations is regarded as constant):
$$\bar{F} = f \frac{\varphi^2}{2}.$$
The angle of inclination is determined by the derivative (at $x = 0$):
$$tg\varphi = \frac{dy}{dx} \approx \varphi(t) = y_0 \frac{n\pi}{l} \cos \frac{n\pi}{l} x \cdot \sin \frac{2\pi}{T} t = y_0 \frac{n\pi}{l} \sin \frac{2\pi}{T} t.$$
The mean value of the square of the angle of deflection:
$$\bar{\varphi}^2 = \frac{\varphi_0^2}{2} = \frac{1}{2}\left(y_0 \frac{n\pi}{l}\right)^2.$$
As a result, the mean force:
$$\bar{F} = \frac{f}{4}\left(y_0 \frac{n\pi}{l}\right)^2.$$
The elementary work in moving the ring (the "minus" accounts for the decrease in length):
$$dA = dE = -\frac{f}{4}\left(y_0 \frac{n\pi}{l}\right)^2 dl.$$
Next we shall need the formula for the energy of the oscillations. The kinetic energy of an element of the string:
$$dE = \rho dx \frac{y'^2}{2} = \frac{\rho dx}{2}\left(y_0 \cdot \frac{2\pi}{T} \sin \frac{n\pi}{l} x \cdot \cos \frac{2\pi}{T} t\right)^2.$$
Integration over the coordinate $x$ gives
$$E(t) = \frac{\rho}{2}\left(y_0 \cdot \frac{2\pi}{T}\right)^2 \frac{l}{2} \cos^2 \frac{2\pi}{T} t.$$
The amplitude of the kinetic energy is the factor standing in front of the square of the cosine, that is,
$$E_0 = \frac{\rho}{2}\left(y_0 \cdot \frac{2\pi}{T}\right)^2 \frac{l}{2}.$$
We divide the elementary work by the amplitude of the energy and obtain the differential equation
$$\frac{dE}{E} = -\frac{n^2}{4} \frac{fT^2}{\rho l^3} dl.$$
Substituting here the square of the period from the equation:
$$\frac{dE}{E} = -\frac{dl}{l}.$$

⟦folio 9⟧

---
running_head:
folio:
---

After integration we obtain the Rayleigh (Einstein) invariant:
$$El \rightarrow ET \rightarrow \frac{E}{\omega} = inv.$$
The answer to the question of the problem is found by substituting the period into the amplitude of the energy:
$$E = \left( \frac{\pi}{2} y_0 \right)^2 \frac{f}{l} n^2 \rightarrow El = \left( \frac{\pi}{2} y_0 \right)^2 fn^2 = inv.$$
It is remarkable that under a slow (adiabatic) change of the length of the string the mode of oscillation (the quantum number $n$) and the amplitude of the oscillations are conserved. The phase trajectory gives great cause for surprise. Formally, the total momentum of the string for even modes is zero, so the phase trajectory should be defined for the region bounded by two successive nodes. The momentum of such an oscillation zone is
$$p(t) = \rho \int_0^{l/n} y(x,t) dx = \rho y_0 \cdot \frac{2\pi}{T} \cos \left( \frac{2\pi}{T} t \right) \cdot \int_0^{l/n} \sin \left( \frac{n\pi}{l} x \right) dx.$$
After integration and transformation we obtain the momentum of the oscillation zone:
$$p(t) = 2ny_0 \sqrt{\rho f} \cos \frac{2\pi}{T} t.$$
The amplitude of the momentum is directly proportional to the amplitude of the oscillations, so it too is an invariant. As a result, the phase trajectory of an oscillation zone of the string, when its length is slowly decreased, does not change and remains a simple closed elliptic curve.
Now one more example of an adiabatic invariant, for a system with anharmonic oscillations (the simplest example was considered in the first problem). We shall regard it as Ehrenfest's example (the topic of nonlinearity was discussed in one of his works).

Problem 5. The persistent gravitational grasshopper
A vertical "gravitational grasshopper" was made inclined by means of the construction shown in Figure 12. A smooth inclined plane has a low, partly reflecting step. A small ball performs periodic vertical falls, reflecting elastically from this step. At the initial instant

⟦folio 10⟧

---
running_head:
folio:
---

inclination 60° the following result was obtained: the theoretical value of the cube of the relative amplitude is
$$\left(\frac{H}{h}\right)^3 = \frac{1}{\cos \varphi} = 2.$$
The computer gave two with three zeros after the decimal point: 2,000.
If we do not suspect the presence of an adiabatic invariant (or do not know at all what it is), we shall have to solve the problem by energy methods. Let us write the elementary work of turning the plane of oscillation through a small angle (at some instant at which the ball is at distance $x$ from the point of reflection):
$$dA = -mg \sin \varphi \cdot xd\varphi.$$
Here the "minus" corresponds to the decrease of the angle on turning. Let us average this quantity over the period of motion (we regard the angle of deflection as constant, since the rate of turning of the plane is very small). It is known that the time-averaged height for the gravitational grasshopper is $\bar{x} = (2/3)h$ (this is not hard to prove). Taking this quantity into account,
$$d\bar{A} = -\frac{2}{3}mg \sin \varphi \cdot hd\varphi.$$
This work is equal to the change in the maximum potential energy of the ball:
$$-\frac{2}{3}mg \sin \varphi \cdot hd\varphi = d(mgh \cos \varphi) = mg(dh \cos \varphi - h \sin \varphi \cdot d\varphi),$$

or
$$3 \frac{dh}{h} = \frac{\sin \varphi}{\cos \varphi} d\varphi.$$
This equation is easily integrated:
$$3 \int_H \frac{dh}{h} = \int_0^0 \frac{\sin \varphi}{\cos \varphi} d\varphi,$$
$$3 \ln \frac{h}{H} = \ln \cos \varphi.$$
As a result we obtain formula (*).
Now let us look at the phase trajectory of this adiabatic periodic motion (Fig. 14), which obeys the equation
$$E = mg \cos \varphi \cdot H \left(\frac{\cos \varphi_0}{\cos \varphi}\right)^{1/3} = \frac{p^2}{2m} + mg \sin \varphi \cdot y,$$
or
$$p = \pm m \sqrt{2gH \left((\cos \varphi_0)^{1/3} (\cos \varphi)^{2/3} - \frac{y}{H} \sin \varphi\right)}.$$
For clarity the rate of turning of the plane is made fairly large. The plane became vertical in about 6 oscillations.
Problem solved.
(To be continued)
