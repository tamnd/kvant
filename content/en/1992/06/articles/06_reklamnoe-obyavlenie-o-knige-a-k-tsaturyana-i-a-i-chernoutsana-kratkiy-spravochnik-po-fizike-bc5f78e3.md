---
id: 1992-6-reklamnoe-obyavlenie-o-knige-a-k-tsaturyana-i-a-i-chernoutsana-kratkiy-spravochnik-po-fizike-bc5f78e3
issue: kvant_1992_6
year: 1992
number: "6"
title: '[Advertisement for the book "Brief Handbook of Physics" by A. K. Tsaturyan and A. I. Chernoutsan]'
rubric: smes
page_first: 15
page_last: 25
page_labels: 13, 15, 16, 17, 18, 19, 20, 21, 22, 23
lang: en
source: kvant_digital
extraction: vision
content_sha256: a9fd6902916ae220d6a2221ee7678c98639cadb3e7cb7a6644acf8f872a5c3d8
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/06_reklamnoe-obyavlenie-o-knige-a-k-tsaturyana-i-a-i-chernoutsana-kratkiy-spravochnik-po-fizike-bc5f78e3.md
source_content_sha256: 42ef16ec2fdf1807951d11b74cc0b79c421bbd4f9da45fd2e9ccc1a5a802cc64
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 13⟧

---
running_head:
folio:
---

Then everything is concentrated in the second and third groups. Can we estimate their actual contribution? The product of all the numbers of the second group, by Theorem 3, does not exceed $4^{2n/3}$. The third group contains fewer than $\sqrt{2n}-1$ primes, so their total contribution, by Lemma 3, does not exceed $(2n)^{\sqrt{2n}-1}$. The result: if there are no primes between $n$ and $2n$, then the inequality holds
$$C_{2n}^{n} < 4^{2n/3} \cdot (2n)^{\sqrt{2n}-1}.$$ (*)
What a thought! For if we prove that this inequality is false, we prove at the same time the famous Bertrand postulate: between $n$ and $2n$ there is always at least one prime. Let us try to estimate $C_{2n}^{n}$. Since it is the largest of the binomial coefficients in the binomial $(1+1)^{2n}$, and there are only $2n+1 < 4n$ of them, we have $C_{2n}^{n} > \frac{4^n}{4n}$. From the inequalities obtained it follows that
$$\frac{4^n}{4n} < 4^{2n/3} \cdot (2n)^{\sqrt{2n}-1},$$
$$4^{n/3} < 2 \cdot (2n)^{\sqrt{2n}},$$
$$n/3 < \sqrt{2n} \log_4 2n + \frac{1}{2},$$
$$\sqrt{n} < \sqrt{18} \log_4 2n + \frac{1}{2}.$$
But it is well known that the logarithm is a slow function and $\sqrt{n}$ will overtake it. It remains to understand when. Let us see what happens at $n=1000$. Clearly, $\sqrt{1000} > 30$, $\log_4 2000 < \log_4 4096 = \log_4 4^6 = 6$, i.e. $30 < \sqrt{18} \times 6 + \frac{1}{2}$, which is false. Hence, for $n = 1000$ and (as you will, we hope, easily prove using the derivative) for $n > 1000$ the inequality (*) is false. Hence for these values of $n$ the following holds.

Chebyshev's theorem (Bertrand's postulate). Between $n$ and $2n$ there is always at least one prime.

Well, and what about small $n$? There the inequality seems to be true. Never mind: Bertrand's postulate is true there too, and this is easy to check simply by looking through a table of primes or by writing a small program. If you like, you can do it differently: by being more careful with the estimates, you can obtain a sharper inequality (see, for example, the book by W. Sierpinski, "250 Problems in Elementary Number Theory"). That is a matter of taste.

But our walk seems to have come to an end. It is time to rest, and if you want to take another walk, here are a few problems to start with.

1. Prove that for a prime $p$ and any integers $x$, $y$ the number $(x+y)^p - x^p - y^p$ is divisible by $p$.
2. Generalize the previous problem to the case of several summands and deduce from it Fermat's little theorem: $x^p - x$ is divisible by $p$.
3. Prove that if $N=p^m$ — a power of a prime $p$ — divides the binomial coefficient $C_{n}^i$, then $N \leq n$.
4. Prove that there are two primes between $n$ and $2n$ for $n>5$.
5. Prove that if $p_k - k$-th prime in order, then $p_{k+2} < 2p_k$.
6. Prove that $n!$ is not a power of an integer for any $n>1$.

Attention, applicants!

Now published:
"BRIEF HANDBOOK OF PHYSICS", pocket format,
by A. K. Tsaturyan and A. I. Chernoutsan.

The handbook, which has no analogue in the textbook literature, is composed in the form of outlines of answers to examination questions.

It is intended for quick revision of the basic material immediately before school or entrance examinations.

For questions about distribution, sample copies by telephone
(095) 447-32-64.

⟦folio 15⟧

---
running_head:
folio:
---

Candidate of Pedagogical Sciences
Ya. AMSTISLAVSKY

The study of the laws governing the glow of heated bodies — thermal, or temperature, radiation — played a special role in the development of physical science. It is enough to mention that it was the study of thermal radiation that began the whole of quantum theory. One of the fundamental laws of thermal radiation was formulated by the German physicist Kirchhoff in 1859. Our story is about it.

Can black be bright?

First, about "black". The concept "black" in physics is connected with the property of bodies to absorb the radiation falling on them (in the visible or some other part of the spectrum). The blacker the body, the greater the share of radiation it absorbs. An absolutely black body — below we shall call it a. b. b. for short — absorbs all the radiation falling on it completely, and in all regions of the spectrum. The concept opposite to "black" is "white". The more a body reflects, the less it absorbs and the less black it turns out to be.

Now about "bright". A bright body is one that radiates a lot (in the visible or another part of the spectrum). Moreover, the more a body radiates, the brighter it is. The concept opposite to "bright" is "dark". A bright body radiates much, a dark one little.

Thus "black" and "bright" (just as "black" and "dark") are concepts of different orders. They concern different properties of a body. The important question is whether these properties are connected with each other. If such a connection exists and is universal, then, knowing the absorbing properties of a body, one can predict how the body will radiate under given conditions.

From everyday experience we know well that the same body radiates differently at different temperatures. It is enough to recall how strongly the radiation of an electric lamp filament, visible to the eye, changes as the current increases: from a barely noticeable cherry-red glow at $T=800$ K to a dazzling white heat at $T=2800$ K. No less striking transformations, due to the change in the temperature of the body, every reader has surely observed many times while looking (perhaps without due interest) at a smoky flame. "Black" particles of coal (soot), heated to a high temperature (of the order of 1800 K), glow brightly and together form the yellow tongues of the flame (here black turns out to be bright), but the same black particles of soot, which have not burned up and have had time to cool, together form tongues of smoke as dark as pitch (and here black has become dark). It is evident, therefore, that the absorbing and emitting properties of different bodies must be compared at the same temperature of the body.

In ordinary life we more often observe bodies at room temperature. And black bodies (for the visible or a wider spectral region) often come into our field of view too. This may be black cloth, a piece of coal, a sooty object, the plumage of birds, the opening of a burrow or cave, a nest in a rock, and so on. Comparing a black body with the black bodies near it, we see that the former turns out to be dark, whereas

⟦folio 16⟧

---
running_head:
folio:
---

non-black bodies are much brighter. Hence the unconscious conclusion is often drawn that black is always dark, and the blacker, the darker. This conclusion is profoundly mistaken.

Everything is easily explained if we take two circumstances into account. First, we always compare bodies in daylight or electric light (no one does it on a dark night or in a darkened room), and what we perceive is not the bodies' own temperature radiation at all, but the scattered light of a "foreign" high-temperature emitter — the Sun or an incandescent lamp. Non-black bodies, unlike black ones, scatter this "foreign" radiation strongly, and so each appears bright. Second, we usually observe with the naked eye. This remarkable instrument is sensitive, however, only to the visible region — a negligible part of the spectrum of electromagnetic radiation. And at room temperature no body radiates practically anything in this region!

The analysis of the question of the connection between the absorbing and emitting properties of a body led Kirchhoff to an important conclusion, which came to be called Kirchhoff's law. It can be formulated thus: the more a body absorbs at a given temperature, the more it also emits (the blacker the body, the brighter it is).

To write down Kirchhoff's law, let us formulate the concepts of absorptivity and emissivity. By the absorptivity $A_{\lambda,T}$ of a body we shall understand the fraction of the incident radiation of wavelength $\lambda$ that is absorbed by the given body at absolute temperature $T$. Absorptivity is a dimensionless quantity, taking, depending on the properties of the body, a value in the interval from 0 to 1. Here $A=0$ in the case of an absolutely white body$^*$) and $A=1$ in the case of an a. b. b.

$^*)$Or in the case of an absolutely specular body (an ideal mirror). An absolutely white surface scatters all incident rays uniformly in all directions, while an absolutely specular one reflects all rays.

By the emissivity $E_{\lambda,T}$ we mean the energy quantity equal to the power radiated by the given body within a unit spectral interval of wavelengths $\lambda^*$) per unit surface of the heated body at temperature $T$.

Suppose we have several bodies with different $A_{\lambda,T}$, among them an a. b. b. and an absolutely white body. Let all the bodies be heated to the same sufficiently high temperature $T$. From Kirchhoff's law it follows that our bodies will radiate differently: the a. b. b. will glow brightest of all, while the white body will be completely dark. Let us single out the a. b. b., denoting $E_{\lambda,T}^a=\varepsilon_{\lambda,T}, A_{\lambda,T}^a=a=1$. It is very important that the radiation of an a. b. b. is not only the most intense at a given temperature, but also has a strictly defined spectral composition. In other words, the function $\varepsilon_{\lambda,T}$ is a universal function of $\lambda$ and $T$. Taking into account the above

$^*)$To avoid misunderstanding we note that "within a unit spectral interval" does not mean that $\Delta \lambda$ equals, say, 1 metre. What is meant is that the radiated power is proportional to $\Delta \lambda:\Delta W/(\Delta S \Delta t)=E_{\lambda,T} \Delta \lambda$, where $\Delta W$ is the energy radiated in the wavelength interval $\Delta \lambda$ during the time $\Delta t$ from the area $\Delta S$.

⟦folio 17⟧

---
running_head:
folio:
---

formulation and the given definitions, we write Kirchhoff's law in the form

$$E_{\lambda,T} = A_{\lambda,T} \varepsilon_{\lambda,T}.$$  (1)

The form of the function $\varepsilon_{\lambda,T}$ was found theoretically by the German physicist M. Planck in 1900. According to Planck,

$$\varepsilon_{\lambda,T} = 2\pi c^2 h \lambda^{-5} \left( \exp \left( \frac{hc}{\lambda kT} \right) - 1 \right)^{-1},$$  (2)

where $c = 3 \cdot 10^8$ m/s is the speed of light in vacuum, $h = 6,62 \cdot 10^{-34}$ J·s is Planck's constant, $k = 1,38 \times 10^{-23}$ J/K is Boltzmann's constant.

At a fixed temperature $T$ of the body the functions $A, E, \varepsilon$ depend only on $\lambda$. In this case they are denoted $A_\lambda, E_\lambda, \varepsilon_\lambda$ respectively. The graph of Planck's function for two temperatures $T_1 = 2000$ K and $T_2 = 3000$ K is shown in Figure 1.

Can red turn blue?

The most convenient model of an a. b. b. is a small opening in a closed shell of refractory or fireproof material. The temperature of the body is changed by means of an electric or some other heater. The shape of the shell plays no essential role.

Let us turn to the model of an a. b. b. in the form of a hollow sphere of refractory metal with a blackened inner surface (Fig. 2). A ray of light falling from outside on the opening $S$ passes into the inner cavity and, undergoing multiple reflections, is quickly attenuated and practically does not come out of the cavity, and this holds for any part of the spectrum and at any temperature. Consequently, the opening $S$ of our model has the properties of an a. b. b. It may seem that, since it absorbs everything, the opening radiates nothing. This is a profound error. The opening really radiates nothing "foreign". But, absorbing all the incident radiation and fully "processing" it, the a. b. b. forms its own radiation, corresponding to the given temperature $T$. From Kirchhoff's law it follows that, compared with the radiation of any other body heated to the same temperature $T$, the radiation of the opening $S$ will be the strongest. The first to propose using an opening in a closed shell as an absolutely black radiator was Kirchhoff himself (1859). However, only many years later did experimental studies of temperature radiation on the a. b. b. model become customary.

Let us discuss three examples illustrating Kirchhoff's law.

1. Suppose that the outer surface of the sphere (see Fig. 2) is polished to a shine and has specular properties in a wide spectral region. What will an observer see, looking at this sphere from the side of the opening $S$, in two states of the body: a) at room temperature ($T=300$ K) and b) at white heat ($T=3000$ K)?

a) To exclude the masking influence of "foreign" radiation we shall

⟦folio 18⟧

---
running_head:
folio:
---

carry out the observations in a well darkened room. But looking at our body under such conditions with the naked eye, we shall see nothing, because at $T=300$ K within the visible part of the spectrum $(0,4 \cdot 10^{-6} \text{ m} \leq \lambda \leq 0,76 \cdot 10^{-6} \text{ m})$ the Planck function $\varepsilon_{\lambda}$, in accordance with formula (2), has a vanishingly small value. Nevertheless, a body heated to $T=300$ K does radiate, most of all in that part of the spectrum where the function $\varepsilon_{\lambda}$ reaches its maximum, namely at the wavelength $\lambda^m=10 \cdot 10^{-6} \text{ m}$ (10 μm), which corresponds to the middle part of the infrared region of the spectrum. Proceeding from Kirchhoff's law, we can conclude that in infrared rays the opening $S$ should "shine" brightly against the dark background of the rest of the sphere. But such a picture could be "seen" only by an eye having high sensitivity in the 10 μm region, or by an eye armed with a suitable converter of the infrared image into a visible one.

b) When the body is heated to white heat, the function $\varepsilon_{\lambda}$ in the visible part of the spectrum increases sharply. As follows from formula (2), when $T$ changes from $T_1$ to $T_2$ the emissivity of an a. b. b. in the given spectral region $\lambda$ increases by a factor of

$$\frac{\varepsilon_{\lambda}, T_2}{\varepsilon_{\lambda}, T_1} = \exp \frac{hc}{\lambda k} \left( \frac{1}{T_1} - \frac{1}{T_2} \right) \text{ times.}$$

(This result is easily obtained from (2) if we take into account that $\exp \left( \frac{hc}{\lambda k T} \right) \gg 1$)

For the middle of the visible region of the spectrum $(\lambda=0,55 \cdot 10^{-6} \text{ m})$ with $T_2=3000$ K and $T_1=300$ K $(T_2/T_1=10)$ we have

$$\frac{\varepsilon_{\lambda}, T_2}{\varepsilon_{\lambda}, T_1} = e^{78} = 10^{34}!$$

Therefore no conversion of the radiation is now required, and the brightly glowing opening $S$ we shall see against the dark background of the rest of the body directly with the naked eye ("the blacker, the brighter").

2. Suppose we have a coloured stone — a refractory mineral which, when viewed by transmitted light, looks red (Fig. 3, a), since it strongly absorbs blue, indigo and violet rays, for which $A_{\lambda}=1$, and transmits the red-orange part of the spectrum, where $A_{\lambda}=0$. For definiteness we also assume that as the temperature rises the regions of intense absorption practically do not shift along the spectrum. Will this stone glow when heated, for example, to $T=3000$ K? If so, will the glow be coloured, and how?

At $T=3000$ K the Planck function $\varepsilon_{\lambda}$ in the visible region of the spectrum is sufficiently large, and by Kirchhoff's law in the regions of strong absorption, where $A_{\lambda}=1$, the heated mineral must show intense emission: $E_{\lambda}=A_{\lambda} \varepsilon_{\lambda}$. Since the strong absorption covers only the short-wavelength part of the visible region, this glow must be coloured and have a blue-cyan colour (Fig. 3, b).

Fig. 3.

⟦folio 19⟧

---
running_head:
folio:
---

An interesting experiment with fused quartz was carried out by the American experimental physicist R. Wood at the beginning of the twentieth century. In the visible region of the spectrum fused quartz is transparent, and absorption is practically absent here, i.e. $A_\lambda=0$. Therefore a column of fused quartz heated in a gas burner remains dark despite the high temperature. Wood "coloured" the fused quartz: he added to it a certain amount of neodymium oxide and prepared a homogeneous melt. It is known that solutions of rare earths (neodymium among them) have narrow regions of strong absorption in the visible part of the spectrum. It is natural, therefore, that absorption bands appeared in the coloured quartz melt as well. In neodymium they lie in the red, orange and green parts of the spectrum. If a column of such a melt is now heated in the same gas burner as before, then, unlike the first case, it glows noticeably. Wood studied this glow with a spectroscope and convinced himself that it consists of bright bands precisely in the red, orange and green parts of the spectrum.

3. It is known that some crystalline substances absorb light polarized in different planes differently. For one direction of the light oscillations the coefficient $A_\lambda$ is larger, and for another (at the same $\lambda$ and $T$) it is smaller. A classic example of such a substance is tourmaline — a uniaxial coloured (often green) refractory crystal which absorbs ordinary oscillations more strongly (Fig. 4, a). Therefore, at a thickness of a few millimetres, such a crystal is a polarizer made by nature itself: it transmits light with oscillations lying practically in one plane. The question comes down to this. What polarization properties does the glow of a heated tourmaline crystal have?

For ordinary ($o$) and extraordinary ($e$) oscillations (from the English ordinary and extraordinary) the coefficient $A_\lambda$ is different (for $o$-oscillations it is larger). Therefore the $o$- and $e$-oscillations will also be represented differently in the radiation. From Kirchhoff's law it follows that the glow of heated tourmaline must be partially polarized, with a marked predominance of $o$-oscillations (Fig. 4, b). It was exactly this result that Kirchhoff himself first observed in a qualitative study of the radiation of heated tourmaline (1859). Much later quantitative studies, carried out already at the beginning of the twentieth century, confirmed well the relation $A^e/A^o=E^e/E^o$.

Can three variants be equal to Sta battam?

One of the important applications of heated bodies is their use as sources of light. Recall, for example, incandescent lamps, which

⟦folio 20⟧

---
running_head:
folio:
---

among the various sources of light still play an important role today. Turning to the discussion of lighting applications of Kirchhoff's law, we note that in the radiation of an a. b. b. the visible part of the spectrum (the shaded part of the graph in Fig. 1) accounts for a very small share of the total radiated energy: at $T=2000$ K about 0.3%, at $T=3000$ K this quantity rises to 3%, remaining as before too small. In the case of a tungsten emitter, as will be shown below, the state of affairs is slightly better. However, because of unavoidable additional losses to heat conduction and convection, the efficiency of the best tungsten incandescent lamps practically does not exceed 2—3 %. This means that in the best case 97 % of the power supplied to such a lamp flies, so to speak, "up the chimney".

Now let us fantasize a little. Suppose that a refractory (say, up to $T=3000$ K) electrically conducting material has been created or found, with strong absorption at high temperature in the visible region of the spectrum ($A_\lambda=1$) and practically no absorption in all other parts of the spectrum ($A_\lambda=0$). From Kirchhoff's law it follows that using such a material as the working body of an incandescent lamp would save enormous amounts of power. Indeed, the luminous efficacy of such a lamp of a few watts would correspond to the luminous efficacy of a modern 100-watt lamp.

In connection with the problem under discussion the following task is of interest. What form must the function $A_\lambda$ have to achieve the maximum luminous efficacy under the condition of: the greatest brightness of the source for the given value of $T$, or a combination of high brightness of the source with the spectral composition of the radiation most favourable for the human eye?

Let us call the sources that satisfy the required properties $S_1$ and $S_2$ respectively. The sought functions $A_\lambda$ for them are shown in Figures 5, a and 6, a, and the emissivities $E_\lambda$ in Figures 5, b and 6, b. From Kirchhoff's law it follows that both sources are ideal in their economy — they radiate only visible light, since outside this region $A_\lambda=0$. But the greater brightness at the given temperature belongs to the source $S_1$, which radiates light like an a. b. b. However, this light has a reddish tinge, due to the predominance of warm tones, since $E_\lambda$ rapidly falls with

⟦folio 21⟧

---
running_head:
folio:
---

increasing $\lambda$. In the radiation of the source $S_2$ the warm tones are weakened by the decrease of $A_\lambda$ in the long-wavelength part of the spectrum, and the energy distribution is close to the distribution of light energy in the spectrum of the Sun. The light of the source $S_2$ turns out to be "whiter" and more favourable for the human eye. (I do not exclude that some reader will propose a still more successful variant of the source.) It is easy to see that the appearance of a lamp such as $S_1$ or $S_2$ would bring revolutionary changes in lighting engineering. But to achieve such a result it would first be necessary to make a revolution in technology — to learn to produce materials with prescribed properties (absorption coefficient, refractoriness, etc.).

Real thermal sources of light, unfortunately, are little like the ideal super-economical sources $S_1$ or $S_2$ considered above. Although sometimes common elements can be found. In this connection it is not without interest to mention the Auer burner. As an emitter of visible light and of infrared rays of the middle range the Auer burner became well known as early as the beginning of the twentieth century, and today it is rather of historical interest. Nevertheless, the properties of this emitter are quite curious. The main part of the burner is a refractory mesh cap, heated in a gas flame to 1800 K. The mesh is made of thorium oxide with the addition of a small amount (from 0.75 to 2.5%) of cerium oxide. The cerium oxide provides strong absorption, practically as in an a.b.b., over the whole visible region of the spectrum and absorption close to that of an a.b.b. in the middle infrared region, whereas in the near infrared region absorption is practically absent. Therefore in the radiation of the Auer burner the near infrared region, the most energetic in the spectrum of an a.b.b. at $T=1800$ K, drops out, and with a small total radiation this burner is a strong, almost like an a.b.b., source of visible light and of infrared rays of the middle range.

Let us turn to incandescent lamps. The main material used as the working body of the best incandescent lamp is tungsten. The dependences $A_\lambda$ and $E_\lambda$ for tungsten at $T=2450$ are shown in Figure 7. As can be seen from the figure, tungsten radiates considerably less

⟦folio 22⟧

---
running_head:
folio:
---

than an a. b. b. at the same temperature, over the whole broad spectrum. In the visible region — half as much, which for a source of light is, of course, bad. But at the same time, in the infrared region tungsten radiates two to five times less than an a. b. b., which for a source of light is already good, since this substantially reduces the power it consumes. Summing up, we can say that, though not so bright an emitter of light as an a. b. b. at the same temperature, the tungsten lamp turns out to be a somewhat more pleasant for the eye and noticeably more economical source. True, its efficiency remains very low and, as already said, practically does not exceed 3 %. Naturally, an increase in the efficiency of incandescent lamps even by a few per cent, with their merits preserved, would already be a noticeable achievement in lighting engineering.

In conclusion, dear reader, a small test question.

Figure 8 shows the curves $A_\lambda$ and $E_\lambda$ for some heated body. What can be said about this body and its radiation?

⟦folio 23⟧

---
running_head:
folio:
---

This section has been run in every issue since the founding of the magazine. The problems published in it are non-standard, but solving them requires no knowledge beyond the school programme. The most difficult problems are marked with an asterisk. After the statement of a problem we usually indicate who proposed it to us. Of course, not all these problems are published for the first time.

Solutions to the problems of this issue should be sent no later than 15 August 1992 to the address: 103006, Moscow, K-6, ul. 1-ya Tverskaya-Yamskaya, 2/1, "Kvant". Solutions of problems from different issues of the magazine or in different subjects (mathematics and physics) are sent in separate envelopes. On the envelope, in the "To" line, write: "Kvant Problems" No. 6—92 and the numbers of the problems whose solutions you are sending, for example "M1346" or "F1353". In the "...sender's address" line we ask you to write your surname and first name legibly. Enclose in the letter an envelope with your address written on it (in this envelope you will receive the results of the checking of the solutions).

The statements of each original problem offered for publication are sent in a separate envelope in two copies together with your solution of this problem (on the envelope write: "Kvant Problems", new problem in physics or "...new problem in mathematics").

At the beginning of each letter please indicate the number of the school and the class in which you are studying. Problem F1353 was proposed at the XVIII All-Russian Olympiad in Physics, and problems F1355 and F1356 at the Interrepublic Physics Olympiad of 1992.
