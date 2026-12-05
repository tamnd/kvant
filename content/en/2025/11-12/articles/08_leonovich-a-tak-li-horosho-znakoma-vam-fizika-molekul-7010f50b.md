---
id: 2025-11-12-leonovich-a-tak-li-horosho-znakoma-vam-fizika-molekul-7010f50b
issue: kvant_2025_11-12
year: 2025
number: 11-12
title: How Well Do You Know the Physics of Molecules?
authors:
  - Леонович А. А.
rubric: kaleydoskop-kvanta
rubric_sub: Калейдоскоп
page_first: 34
page_last: 46
page_labels: 34, 35, 37, 38, 40, 44
lang: en
source: kvant_digital
extraction: vision
content_sha256: 1900057424d5892140b4539abc02977dec13cc64d275cb0263b0b48f28997d27
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/11-12/articles/08_leonovich-a-tak-li-horosho-znakoma-vam-fizika-molekul-7010f50b.md
source_content_sha256: a438ae2454da7ff0d26efd2950a7f3aa104957456ebd84a3e7fc75472d21f671
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

HOW WELL DO YOU KNOW THE PHYSICS OF MOLECULES?

It is not easy to separate the two halves joined by a hyphen in the name of atomic-molecular theory -- so closely were they bound together in the history of its creation. Nevertheless, in the previous issue of "Kvant Kaleidoscope" we tried to concentrate on the structure and properties of atoms proper. Today we turn the reader's attention to their union in "companies" (or "groups") -- to molecules.

The conversation is growing more and more extensive, and it seems we shall have to continue it, in order to support the extremely important role of this theory not only in understanding the microscopic structure of matter but also in explaining its macroscopic characteristics.

Questions and problems

1. How do the distances between molecules change if water in a vessel freezes?
2. Which gas at a given temperature has the greater internal energy -- an ideal or a real one (for an equal number of molecules)?
3. Determine whether the product $pV$ will decrease or increase under very strong compression of a gas, if it is not regarded as ideal.

4. How are the kinetic energy of the motion of molecules and the potential energy of their interaction related in solids, liquids and gases?
5. Compare the mean kinetic energies of translational motion and the root-mean-square speeds of oxygen and hydrogen molecules at a temperature $t = 27$ °C.
6. After a room was heated, the temperature in it rose from 15 to 27 °C. How did the number of air molecules in the room change?
7. A tiny piece of coal burns completely in a closed vessel. The vessel is cooled to the initial temperature. Will the gas pressure in the vessel change compared with the initial one?
8. What will happen to the gas pressure in a closed vessel if the mean-square speed of its molecules increases by 20%?
9. Why do the molar heat capacities of different monatomic gases have practically coinciding values?
10. How can one explain that the molecules of the atmosphere, under the action of gravity, do not sink to the surface of the planet?
11. Air consists approximately 4/5 of nitrogen and 1/5 of oxygen. What is its molar mass?

⟦folio 34⟧

---
running_head:
folio:
---

Of course, the exponents of $t$ in this reduction are not subject to modulus 2. One can even divide polynomials with remainder. For example, let us divide $t^4 + t^3 + t + 1$ by $t^3 + t + 1$ (recall that $-1 = +1$ in the field $\mathbb{F}_2$):

$$\begin{align*}
t^4 + t^3 + 0t^2 + t + 1 &\mid \frac{t^3 + t + 1}{t + 1} \\
t^4 + t^2 + t &\mid t^3 + t^2 + 1 \\
t^3 + t^2 + 1 &\mid t^2 + t
\end{align*}$$

It is known that finite fields $\mathbb{F}_q$ exist if and only if the number $q$ is a power of a prime: $q = p^n$. For $n = 1$ these are the fields of residues modulo $p$ that we have just spoken of. For $n > 1$ there is a larger "zoo" of finite fields, about which a person far from algebra and cryptography knows almost nothing. The construction of the field in this case is not so simple and in fact not so convenient, so as to occupy ourselves at once with computations in finite fields.

Example 2. To solve our problem we shall need the field $\mathbb{F}_8$. We now explain how it is built. First we fix (this is the main trick!) a polynomial $U(t) = t^3 + t + 1$ over the field $\mathbb{F}_2$. The elements of the field $\mathbb{F}_8$ are all possible polynomials over the field $\mathbb{F}_2$ of degree at most 2. It is easy to count that there are 8 such polynomials in all:

$$\mathbb{F}_8 = \{0, 1, t, t + 1, t^2, t^2 + 1, t^2 + t + 1\}.$$

Addition of elements is ordinary addition of polynomials (recall that the coefficients are from $\mathbb{F}_2$). Multiplication is trickier: to multiply elements $f_1$ and $f_2$ we first multiply them as polynomials over the field $\mathbb{F}_2$, and after that we find the remainder of this product on division by the polynomial $U(t)$. This remainder will be the product $f_1f_2$ in the field $\mathbb{F}_8$. For example:

$$\begin{align*}
(t^2 + 1) \cdot (t^2 + t + 1) &= t^4 + t^3 + 2t^2 + t + 1 \\
&= t^4 + t^3 + t + 1 \mid \mod 2 \\
&= t^4 + t^3 + t + 1 \mid \mod U
\end{align*}$$

The last equality is justified by means of division.

We shall not check that what we obtained is a field, the more so as we have not had a definition of a field. Let us note only that it is not so hard to construct the multiplication table, and then it will be seen from it, for example, that every nonzero element has an inverse under multiplication.

A continuum of hats

Let us try to solve the "continuous version" of our problem. There are 4 sages, and the imp has infinitely many hats: say, for each real number $a \in \mathbb{R}$ he has a hat with number $a$. Will three sages be able to guess the number of the hat in this situation? In fact, they can without any problem -- the first sage can communicate to the others their colours, using manipulations with the decimal notation. For example, this can be done as follows. A colour is a number written as an infinite decimal fraction

$$a = \alpha_m \alpha_{m-1} \dots \alpha_1, a_1 a_2 a_3 \dots$$

Knowing the colours $a, b, c$ of the other sages (and prepending zeros if necessary, so that they have equally many digits in the integer part), the first sage can always "pack" them into a single colour:

$$\alpha_m \beta_m \gamma_m \dots$$

$$\dots \alpha_2 \beta_2 \gamma_2 \alpha_1 \beta_1 \gamma_1, \dots \alpha_1 b_1 c_1 a_2 b_2 c_2 a_3 b_3 c_3 \dots$$

Here the digit places marked with asterisks are filled with digits so as to convey the signs of the original numbers and so that the resulting fraction does not coincide with the original fractions.

So, in the real case the answer to this problem is yes, three sages can guess the colour.

The proposed guessing strategy can hardly be carried over to the discrete case, so let us try to build a strategy based on another idea. Adding one hat (this extra hat affects nothing), we shall consider the hats to be numbered by the points of the set $\overline{R}$, and apply... linear fractional functions.

⟦folio 35⟧

---
running_head:
folio:
---

Strategy in the case $\overline{R}$. Note that the information each sage has when guessing is three colours (seen or stated) of the hats of his colleagues. Let the sages proceed from the assumption that the hats on them have colours

$$a = g(1), b = g(2), c = g(3), d = g(4),$$

where $g$ is some linear fractional function (and 1, 2, 3, 4 are real numbers). Such an assumption is entirely fulfilled if all four guess correctly. But we have the first sage, and at the price of his own failure to guess he can, for any arrangement of colours, indeed ensure this property -- for the others do not see his hat, but only listen to what he says. To do this he simply looks at the colours $b, c, d$ of his colleagues' hats and selects a linear fractional function $g$ for which $b = g(2), c = g(3), d = g(4)$. By the theorem on linear fractional functions such a function exists and is unique. Next he computes the colour $a = g(1)$ and names it as his answer. Note, by the way, that $a$ coincides with none of the colours $b, c$ and $d$, since the function $g$ is bijective. From this moment the other sages assume that the first sage's hat has colour $a$.

And how will the other sages guess now? The second sage sees the colours $c$ and $d$ and hears the colour $a$. He will try to find a linear fractional function $h$ for which $a = h(1), c = h(3), d = h(4)$. Since such a function is unique, and the first sage guarantees us that $a = g(1), c = g(3), d = g(4)$, the second sage's search ends with his finding the only possible function $h = g$. Then as his colour he will name $h(2) = g(2) = b$, i.e. he will guess his colour! The situation is the same with the other sages: in searching for a function $h$ for which $a = h(1), b = h(2), d = h(4)$, the third will find the same function $g$ and will also guess his colour. And the fourth will act in the same way.

The sages' strategy
for nine hats

And what are the sages to do if there are only 9 hats? Will three sages be able to guess in this case? Yes, if they use linear fractional functions over the field $\mathbb{F}_8$.

Let us add to the finite field $\mathbb{F}_8$ one more point, which we shall denote $\infty$, and denote $\mathbb{F}_8 = \mathbb{F}_8 \cup \{\infty\}$. The rules (1), (2), (3) make it possible to define linear fractional functions

$$f(x) = \frac{ax + b}{cx + d},$$ where $a, b, c, d \in \mathbb{F}_8$, as mappings acting from $\mathbb{F}_8$ to $\mathbb{F}_8$. The theorem on linear fractional functions will hold for the case of $\mathbb{F}_8$: any three distinct points of the set $\mathbb{F}_8$ can be carried to any three distinct points, and the function that does this is determined uniquely.

Now the sages can apply the strategy of the previous section, taking the set $\mathbb{F}_8$ in place of $\mathbb{R}$. And in place of the real numbers 1, 2, 3, 4 one should take some four elements of $\mathbb{F}_8$, for example 1, $t$, $t + 1$, $t^2$.

The answer

So, our main question: for which $k > 4$ can three sages (of the four) be certain to guess the colour of the hat? Although the problem is quite fresh, the main idea and, by and large, the solution of this problem is given in the article by L. Teirlinck [3]. The answer: for all $k > 4$ except $k = 7$.

For all $k > 9$ one can construct a unique guessing strategy, and it (in the language of quasigroups) is given in Teirlinck's article. In the next section we shall describe a somewhat less universal construction -- it works for $k > 23$ -- but a noticeably simpler one, suggested by the same article.

For $k = 6, k = 8$ and in general for all four $k$ there is a single nice strategy. It is given in the solution of problem M2857.

The case $k = 9$ turns out to be one of the trickiest, not for nothing did we spend so much effort on it.

⟦folio none⟧

---
running_head:
folio:
---

for $k = 5 = 2^2 + 1$ a strategy can be built, inspired by the problem of Shapovalov and Knop mentioned at the beginning (only one must first solve it), or one can, similarly to the case $k = 9$, apply linear fractional functions over the set $\mathbb{F}_4 \cup \{\infty\}$.

But in the case $k = 7$, with correct actions of the imp, three sages will not be able to guess their hats. This statement is also a problem for readers, but rather one in programming. This result was obtained soon after Teirlinck's work by computer search.

An almost universal strategy

In combinatorics there is a large branch -- design theory, where problems are considered about families of sets satisfying various restrictions on their mutual arrangement. This includes finite geometries, Steiner systems, all sorts of combinatorial designs, and so on. Our problem about the sages is closely connected with constructions of this kind.

Example 3. The strategy of the sages that we built for $k = 9$ is in fact a set $S$ of ordered quadruples of distinct points of the 9-element set $\mathbb{F}_8$, having the following properties:

• for any ordered triple $(b,c,d)$ of distinct elements of $\mathbb{F}_8$ there exists a unique element $a \in \mathbb{F}_8 \setminus \{b,c,d\}$ for which $(a,b,c,d) \in S$ (thanks to this rule the answer of the first sage is uniquely determined);

• for any ordered triple $(a,c,d)$ of distinct elements of $\mathbb{F}_8$ there exists a unique element $b \in \mathbb{F}_8 \setminus \{a,c,d\}$ for which $(a,b,c,d) \in S$ (thanks to this rule the second sage guesses);

• two more analogous properties for the third and fourth sages.

The sages' strategy for $k > 23$. Let $N = \{1,2,...,k\}$ be the set of hat numbers, $k > 23$. To describe the strategy we prepare "props" in advance. We shall need three "blanks" -- special combinatorial constructions, described below.

The first blank. We use the following theorem from design theory.

Theorem 2 (on a family of lines). Let a set $N$ of $k$ elements be given, $k > 23$. Then there exists a family $\mathbb{L}$ of subsets of this set, which we shall call lines, satisfying the properties:

1) for any $l_1,l_2 \in \mathbb{L}$ the intersection $l_1 \cap l_2$ consists of at most one point,

2) for any $a_1,a_2 \in N$ ($a_1 \neq a_2$) there exists a unique line $l \in \mathbb{L}$ for which $\{a_1,a_2\} \subset l$,

3) every line consists of 4, 5 or 6 points.

We took this statement from the article [2]. The theorem is proved rather tediously: one must accumulate concrete examples of families of lines for small sets $N$ and, besides, invent constructor theorems that make it possible to build larger ones from small examples. As a result, for all sufficiently large $k$ it succeeds in partitioning a $k$-element set into lines. For sets of 4, 5 and 6 elements the continuous range begins with $k = 24$, although the statement is true also for some smaller values of $k$.

Using this theorem, we can assume that for the set of hats $N$ a family of lines $\mathbb{L}$ has been built, consisting of 4-, 5- and 6-element subsets of $N$ satisfying the theorem. This is our first blank.

The second blank. The next step is to define on each line $l \in \mathbb{L}$ an operation of multiplication of points, i.e. an operation $\times$ which for any two points $a,b \in l$ determines some point $c \in l$, which we shall call the product of the points $a$ and $b$ and write $c = a \times b$. We specify this operation with the help of... a Latin square! Recall that a Latin square of order $n$ is a square of $n \times n$ cells filled with $n$ different symbols $a_1,a_2,...,a_n$ so that in each row and in each column of the square all symbols are different. In examples we shall use natural numbers in place of symbols. We shall interpret

⟦folio 37⟧

---
running_head:
folio:
---

Since all elements of column $a$ are different, only one of them equals $b$, and the row number of this element gives us the required value $x$.

A set on which an operation with the cancellation property is introduced is called a quasigroup. The basis of each line by the operation $\times$ is our second blank.

Exercise. Consider a problem analogous to ours, for $k$ hats and three sages (the first sees the second and third, and the second only the third). Devise a visual realization of the sages' strategy in this case. One may restrict oneself to small $k$, say $k = 4, 5, 6$.

The third blank. As we already described in Example 3, the strategy of the sages -- let us denote it by $S$ -- is a set of ordered quadruples of distinct elements of the set $N$, having the property: for any ordered quadruple of the form

$(*,b,c,d), (a,*,c,d), (a,b,*,d), (a,b,c,*)$ (7)

the set $S$ contains a unique quadruple in which some element of the set $N$ is written in place of the asterisk.

Take an arbitrary line $l \in \mathcal{L}$. Suppose that for training the sages asked the imp to play the test, using the set $l$ as the hat colours. Since the set $l$ contains 4, 5 or 6 elements, the sages can of course play so that three guess (for four colours there is nothing to discuss here; how to play for 5 colours we discussed at the beginning of this section; and the game for 6 colours is left to the reader as a problem, but for the sages it is not a problem, but an easy riddle). And since so, let us ask the sages to write down for each line $l$ a winning strategy, i.e. that same ordered set of quadruples, and denote it by $S_l$. The collection of sets $S_l$ is our third blank.

Now everything is ready for building the sages' strategy. The line passing through the points $a$ and $b$ we shall denote $l(a,b)$ (by Theorem 2 it is always uniquely determined). Let at first $S = \emptyset$. We shall go through all possible ordered triples $(a,b,c)$ of pairwise distinct elements of the set ⟦folio 38⟧

---
running_head:
folio:
---

and add to the set $S$ new quadruples as follows.

1) If $c \notin l(a,b)$, then we find on the line $l(a,b)$ (Fig. 2) the point $x = a \times b$ (automatically

obviously $x \neq c$), after which on the line $l(x,c)$ we find a point $d$ such that $c \times d = x$ (it is uniquely determined by the cancellation property). Then $d \neq c$ (otherwise it would turn out that $x = c \times d = c \times c = c$), and also $d \neq x$ (otherwise from the equality $c \times x = x$ we would find that $c = x$). Thus, in the ordered quadruple of points $(a,b,c,d)$ the points $a$ and $b$ lie on one line, the points $c$ and $d$ on another, and moreover $a \times b = c \times d = x$, where $x$ is the point of intersection of these lines. We add the quadruple $(a,b,c,d)$ to the set $S$.

2) If $c \in l(a,b)$, then, recalling that the sages have prepared a strategy for the line $l(a,b)$, we find the unique element $d \in l(a,b)$ for which $(a,b,c,d) \in S_{l(a,b)}$. In this quadruple all the points lie on one line. We add the quadruple $(a,b,c,d)$ to the set $S$.

Having gone through all ordered triples $(a,b,c)$, we shall have built the required strategy $S$.

It remains to check that this is really a strategy. For this one must make sure that in each of the templates (7) one can substitute, in place of the asterisk, a unique element so that the resulting ordered quadruple lies in the set $S$.

For the template $(a,b,c,*)$ this is obvious from the construction of the strategy.

Consider the template $(*,b,c,d)$ and carry out for it reasoning analogous to 1) and 2).

1') If $b \notin l(c,d)$, then we find on the line $l(c,d)$ the point $x = c \times d$ (automatically $x \neq b$), after which on the line $l(b,x)$ we find a point $a$ such that $a \times b = x$ (it is uniquely determined by the cancellation property). Then $a \neq b$ (otherwise it would turn out that $x = a \times b = b \times b = b$), and also $a \neq x$ (otherwise from the equality $x \times b = x$ we would find that $b = x$). Thus, the ordered quadruple of points $(a,b,c,d)$ is uniquely determined, where the points $a$ and $b$ lie on one line, the points $c$ and $d$ on another, and moreover $a \times b = c \times d = x$, where $x$ is the point of intersection of these lines. Such a quadruple is in the set $S$, and exactly one -- it was added by us to $S$ from the set $S_{l(a,b)}$.

As we see, the reasoning for the template $(*,b,c,d)$ almost word for word coincides with the reasoning from the definition of the strategy. The two remaining templates are checked similarly.

Great help in writing the article was given by the author's discussions with A. Latyshev.

References

1. K. Kokhas. The 15 game. -- "Kvant", 2022, no. 5.
2. C.J.Colbourn, I.H.Dinitz. Handbook of combinatorial design. -- CRC, 2007.
3. L.Teirlinck. Generalized idempotent orthogonal arrays. -- Coding theory and design theory, part II, p. 368--378. -- IMA Volumes in Mathematics and its Applications, 21. -- Springer, 1990.

⟦folio 40⟧

---
running_head:
folio:
---

for many reasons and above all on the flow regime: laminar or turbulent. Thus, for laminar flow in pipes with rigid walls it can be determined through the Reynolds number Re:
$$f = \frac{64}{\text{Re}}.$$
Accordingly, the outflow speed decreases:
$$v = \sqrt{\frac{2gh}{1 + \frac{fL}{D}}}.$$
In our case the time for the height of the liquid column in the vessel to change turns out to be
$$t_2 = \frac{S}{s} \sqrt{2 \frac{D + fL}{gD}} \left( \sqrt{h_1} - \sqrt{h_2} \right).$$
This method gives a more realistic result for engineering calculations, since it takes into account the resistance in the tube and the influence of its geometry.

Viscosity: the Poiseuille profile
For laminar flow of a liquid inside a narrow tube (Fig. 3) the speed is distributed along the radius by a parabolic law, established empirically by Poiseuille:
$$v(r) = \frac{\Delta p}{4\eta L} \left( R^2 - r^2 \right).$$
Here $\Delta p = \rho gh$ is the pressure drop, $\eta$ is the dynamic viscosity of the liquid, $L$ is the length of the tube, $R$ is its radius.

Integrating the velocity distribution over the cross-section, we obtain the volume flow rate of the liquid:
$$Q = \frac{\pi \Delta p R^4}{8\eta L}.$$
After substituting $\Delta p = \rho gh$ the equation for the change of the height of the liquid with time takes the form
$$S \frac{dh}{dt} = -\frac{\pi \rho g R^4 h}{8\eta L}.$$
Hence
$$dt = -\frac{8\eta LS}{\pi \rho g R^4} \frac{dh}{h}.$$
Integrating over the height from $h_1$ to $h_2$, we find the outflow time:
$$t_3 = \frac{8\eta LS}{\pi \rho g R^4} \ln \frac{h_1}{h_2}.$$
This approach describes most accurately slow laminar outflow, especially in the case of viscous liquids, where the resistance to flow inside the opening dominates over other effects.

Conclusion
The study showed that the outflow time of a liquid depends substantially on the chosen model of description. The Torricelli equation, simple and clear, is applicable only to an ideal liquid without viscosity and energy losses. As a result of this condition it gives an underestimated outflow time.

Taking losses into account by Darcy--Weisbach makes it possible to describe the situation more realistically, especially if the opening has noticeable length and resistance. This method is convenient when a quick approximation is needed with the main resistance factors taken into account.

Poiseuille's law gives the fullest picture of laminar flow, showing that the speed in the cross-section is distributed by a parabolic law. This approach is important in problems where viscosity plays the key role -- for example, in slow flow of a liquid in narrow channels.

In the end one can say that each model has its own area of application, and the right choice depends on how detailed a description of the physical process is needed.

⟦folio 44⟧

---
running_head:
folio:
---

of the very change of the current is equal to the scale division of the ammeter.
20. A student needs to detect experimentally the dependence of the pressure of a gas in a vessel on the mass of the gas. He has five different vessels with manometers and thermometers. The vessels are filled with argon of different mass at different temperature:

| Vessel no. | Volume of vessel, l | Temperature of gas in vessel, K | Mass of gas in vessel, g |
| :--- | :--- | :--- | :--- |
| 1 | 6 | 320 | 10 |
| 2 | 4 | 350 | 6 |
| 3 | 6 | 320 | 8 |
| 4 | 4 | 320 | 6 |
| 5 | 5 | 300 | 10 |

Which two vessels must the student take to carry out this investigation?

Part 2

21. Two identical bodies on the surface of the earth receive identical speeds directed at the same acute angle α to the horizontal. One body flies freely, while the other moves upward along a fixed smooth inclined plane making the same angle α with the horizontal. Which of the bodies will rise to the greater height? Justify your answer, indicating which laws and regularities are used for the explanation. Neglect friction of the body against the air and the inclined plane.

22. A closed vessel contains a monatomic ideal gas whose mass is 12 g and whose molar mass is 0.004 kg/mol. At the start of the experiment the pressure in the vessel is 4·10⁵ Pa at a temperature of 400 K. After the gas was cooled the pressure fell to 2·10⁵ Pa. What quantity of heat did the gas give up in the course of the experiment? Consider the walls of the vessel to be rigid and heat-conducting.

23. A thin lens with focal length F = 20 cm gives a real enlarged image of an object placed at a distance of 36 cm from the lens perpendicular to its principal optical axis. The height of the image of the object is 5 cm. Construct the image of the object in the lens. Find the height of the object.

24. A balloon is filled with helium of mass 100 kg. The total mass of the gas-tight envelope of the balloon and its gondola is 400 kg.

The balloon can hold in the air a load of mass 225 kg. Through the crew's oversight 4 kg of helium leaked out of the envelope. What is the minimum mass of load that must be thrown out of the balloon's gondola so that the balloon stops descending? Assume that the envelope of the balloon offers no resistance to a change of volume and that there are no air currents in the vertical direction. The temperature and pressure of the helium inside the balloon and of the air outside the balloon are respectively the same.

25. In vacuum, into a uniform horizontal electric field of strength E = 1000 kV/m a motionless droplet of mass m = 0.4 g and charge q = 3 nC is placed. Determine the speed of the droplet after t = 0.2 s. Make a drawing indicating the forces acting on the droplet.

26. A cylinder of mass m = 1 kg and radius R = 20 cm, on which an inextensible weightless thread is wound, was placed on a fixed inclined plane, and the end of the thread was attached to a vertical wall (Fig. 10).

The thread does not slip on the cylinder, is parallel to the inclined plane and perpendicular to the axis of the cylinder. The coefficient of friction between the cylinder and the plane is μ = 0.5. At what maximum angle of inclination of the plane to the horizontal α is the cylinder in equilibrium? Make a schematic drawing indicating the forces acting on the cylinder. Justify the applicability of the laws used to solve the problem.

The publication was prepared by M. Demidova, A. Chernochan
