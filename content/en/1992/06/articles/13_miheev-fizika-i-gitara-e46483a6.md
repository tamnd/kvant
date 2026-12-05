---
id: 1992-6-miheev-fizika-i-gitara-e46483a6
issue: kvant_1992_6
year: 1992
number: "6"
title: Physics and the Guitar
authors:
  - Михеев П. М.
rubric: laboratoriya-kvanta
rubric_sub: Лаборатория «Кванта»
page_first: 50
page_last: 52
page_labels: 48-50
lang: en
source: kvant_digital
extraction: vision
content_sha256: 6ff0d69a52f9bb5d5e55f2a02794864d4705ca9528810a4494e25cebc426c29d
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/13_miheev-fizika-i-gitara-e46483a6.md
source_content_sha256: eb5650b284a6a0a451c0566b3cda9007a04344689ac0909f093be9d30fc603d0
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 48⟧

---
running_head:
folio:
---

Physics and the Guitar

P. MIKHEEV

I will begin by saying that I am not blessed with a good musical ear, but I like to strum on the guitar. And every time before I start playing I run into a problem I find hard to solve: how to tune the instrument? This very question made me pick up a pen and sit down at the desk. And what do you think? Physics helped! It turns out that it is enough to substitute numbers into a certain formula (we shall obtain it shortly), turn the guitar's tuning pegs the required number of times, and the guitar is tuned. One can enjoy the music. Now let us get down to business and derive the magic formula.

First we determine the angular frequency of the string's oscillations. We shall consider the oscillation containing only half a wavelength (Fig. 1), since such oscillations play the main part. Clearly the frequency of oscillation depends on the tension $F$ of the string, its length $L$ and its mass $m$. Using the method of dimensions, we obtain the formula

$$\omega = A \sqrt{\frac{F}{Lm}},$$

where $A$ is some dimensionless coefficient (check for yourself that only this combination of $F$, $L$ and $m$ has the correct dimension). The exact solution of the problem gives the answer

$$\omega = \pi \sqrt{\frac{F}{Lm}}.$$

Let us find the tension. When a string is tightened it is deformed and stretched. Consequently an elastic force arises, equal to

$$F = ES \frac{\Delta x}{L},$$

where $\Delta x$ is the elongation of the string, $E$ is the Young's modulus of the given material, and $S$ is the cross-section of the string. Taking into account that $m = \rho V = \rho SL$, we obtain for the frequency

$$\omega = \pi \sqrt{\frac{E \Delta x}{\rho L^3}}.$$

Let us note at once one important point. By taking $m = \rho SL$ we limited our consideration to solid homogeneous strings, i.e. the 1st and 2nd strings. The other strings have an additional winding to increase their mass.

Now consider the process of tightening the string. It is wound onto a drum of diameter $d$. On the same axis as the drum a gear is mounted, which we can turn by means of the peg and a mechanical transmission (Fig. 2). Let $N$ be the number of turns of the drum while the string is tightened.

Fig. 1.

⟦folio 49⟧

---
running_head:
folio:
---

Then $\Delta x = N\pi d$. It has been checked experimentally that one turn of the drum corresponds to $\alpha = 30$ turns of the peg. Then, to turn the drum through $N$ turns, the peg must be turned $n = N\alpha$ times. Hence $\Delta x = n\pi d/\alpha$. Substituting this expression into the formula for the angular frequency, we get

$$\omega = \pi \sqrt{\frac{\pi Edn}{\rho L^3 \alpha}}.$$

Since the frequency of oscillation $v$ is related to the angular frequency $\omega$ by $v = \omega/(2\pi)$, we have

$$v = \frac{1}{2} \sqrt{\frac{\pi End}{\rho L^3 \alpha}}.$$

Finally, let us express the number of turns of the peg:

$$n = \frac{4\rho L^3 \alpha v^2}{\pi Ed} = Bv^2,$$

where $B = 4\rho L^3 \alpha/(\pi Ed)$.

Let us calculate the constant $B$. Substituting $\alpha = 30$, $\rho = 7800$ kg/$m^3$, $L = 0,7$ m (for the first string), $d = 5 \cdot 10^{-3}$ m, $E = 2 \cdot 10^{11}$ Pa, we get $B = 1 \cdot 10^{-4}$ Hz$^{-2}$. So, knowing the frequency of the sound, we can determine how many times the peg must be turned to tune the string to the desired pitch. We can proceed to tune the guitar.

The first string must be tuned to the note E of the first octave, and from the physical point of view to a frequency $v \approx 300$ Hz. We get $n_1 = 10$ turns. The second string is the note B of the small octave ($\approx 247$ Hz). Consequently $n_2 = 6,2$ turns.

But in this way only the first two strings can be tuned. What is to be done with the others? Here too physics can help.

From the theory of oscillations and waves you may know the word "beats". For those who do not remember, I shall try to explain a little. If there are two oscillations with close frequencies and they are superposed, a very interesting picture results. Let

$$x_1 = A \cos \omega_1 t \quad \text{and} \quad x_2 = A \cos \omega_2 t$$

be two harmonic oscillations with equal amplitudes and zero initial phases. Adding these oscillations, we obtain a new one:

$$x = 2A \cos \frac{\omega_1 - \omega_2}{2} t \cos \frac{\omega_1 + \omega_2}{2} t,$$

or

$$x = A_0 \cos \omega_{cp} t,$$

where $A_0 = 2A \cos \frac{\omega_1 - \omega_2}{2} t$.

Since $\omega_1 \approx \omega_2$, $\Delta \omega = \omega_1 - \omega_2$ is very small, so $A_0$ depends only weakly on time. The graph of such an oscillation is shown in Figure 3.

If these oscillations are sound, we hear alternating swells and fadings of the sound. This will help us tune the remaining strings. The open second string must sound in unison with the third string pressed at the IV fret. Plucking both strings at once, when their frequencies are very close, we hear beats. With good tuning one can measure the time between successive fadings of the sound. Let this time be $T$. Then the error with which the string is tuned is

$$\varepsilon = \frac{\Delta v}{v_0} = \frac{1}{Tv_0},$$

where $v_0$ is the frequency of the reference. It is seen that as $T \rightarrow \infty$ the error becomes arbitrarily

⟦folio 50⟧

---
running_head:
folio:
---

small. The longer the period of the beats, the better the tuning.
In this way we can tune all the strings. One quite small detail remains. Clearly a string cannot be tightened too much, since it may snap. What is the limiting amount by which it can be stretched? Suppose the string is made of ordinary steel. The tensile strength of this material is $\sigma_{\pi\eta} = 5 \cdot 10^8$ Pa. Since

$$\sigma_{\pi\eta} = E \frac{\Delta x_{\pi\eta}}{L},$$

then

$$\Delta x_{\pi\eta} = \frac{\sigma_{\pi\eta} L}{E} = 2 \text{ mm},$$

i.e. it would be possible to make 4 turns and obtain a maximum frequency $v \approx 200$ Hz. But since strings are made of a special alloy, the tensile strength of real strings is higher. It can be found experimentally by tightening the string until it snaps. The calculation is easily checked by the formula

$$\sigma_{\pi\eta} = \frac{\pi d E n}{L \alpha}.$$

After breaking a couple of strings I obtained the value $\sigma_{\pi\eta} = 5 \cdot 10^9$ Pa, which is an order of magnitude higher than for strings of ordinary steel.

As you see, from an ordinary guitar one can extract not only music but also a great many interesting physical facts. This topic is not yet closed. The most interesting part remains: the study of the acoustic properties of the guitar body. Perhaps here too physics will help? And perhaps it will even indicate the shape of a guitar with the best musical properties.
