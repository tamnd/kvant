---
id: 1992-6-korzhuev-izbrannyie-zadachi-po-termodinamike-4bdf7f62
issue: kvant_1992_6
year: 1992
number: "6"
title: Selected Problems in Thermodynamics
authors:
  - Коржуев А. В.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 56
page_last: 57
page_labels: 54-55
lang: en
source: kvant_digital
extraction: vision
content_sha256: 55718fb4a60434169a70e7e62b73fee0531f52b16ad047c41609b165f7ff9d5a
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/06/articles/16_korzhuev-izbrannyie-zadachi-po-termodinamike-4bdf7f62.md
source_content_sha256: d385f45095d958215096dc25d53a2c5bf8063fa56a711c3daff22a8738a10a39
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 54⟧

---
running_head:
folio:
---

Selected Problems in Thermodynamics
A. KORZHUEV

In solving most physics problems it is usually enough to use a well-known algorithm: formulate a physical model of the phenomenon or process under consideration, translate it into the language of physical laws and relations, set up a system of equations, solve it in general form, and at the last stage carry out the numerical calculation.

However, as the practice of entrance examinations shows, one sometimes meets problems in which it is useful first to make a number of preliminary quantitative estimates: on their result depend both the final choice of the physical model and the corresponding mathematical solution. Otherwise it may turn out that either the problem cannot be solved, or completely implausible or contradictory results are obtained.

As an example let us consider problems on heat exchange in closed systems. Such problems present no difficulty when the conditions indicate the state of aggregation of the system after thermodynamic equilibrium is established, or when this information can be obtained by simple qualitative reasoning.

It is much harder to solve a problem if substances in different states of aggregation come into thermal contact and it is not stated directly in which state of aggregation the system will be after equilibrium is established. Here a number of preliminary quantitative estimates will be needed.

Problem 1. A calorimeter contains $m_1=2$ kg of water at temperature $t_1=5^\circ C$. A piece of ice of mass $m_2=5$ kg at temperature $t_2=-40^\circ C$ is dropped into it. What temperature is established in the state of thermodynamic equilibrium? How much ice will there be in the calorimeter? The heat capacity of the calorimeter is neglected.

Preliminary discussion. In general form the problem cannot be solved by the algorithm given, since the final state of aggregation of the system is not known. There may be as many as five possibilities. Let us discuss each of them, using for clarity graphs of the temperature of the bodies $t$ against the quantity of heat $Q$ given up or received by them.

1) The ice warms to $0^\circ C$, melts, and the water obtained from it warms to the established temperature $t_y>0$; the «warm» water (at $t_1=5^\circ C$) cools to the same established temperature (Fig. 1).

2) The ice warms to $t_y=0^\circ C$ and melts completely; the water originally present cools to $0^\circ C$ (Fig. 2).

3) The water cools to $t_y=0^\circ C$, the ice warms to

⟦folio 55⟧

---
running_head:
folio:
---

0 °C, and the heat exchange stops there (Fig. 3).
4) The ice warms to $t_y = 0 °C$, the water
cools to 0 °C and freezes (Fig. 4).
5) The water cools to 0 °C, crystallises, and the resulting ice cools
to a temperature $t_y < 0$; the ice originally
in the vessel warms
to a temperature $t_y < 0$ (Fig. 5).

Preliminary estimate. Now
let us make quantitative estimates and
find out which of the five possibilities
is realised.

The quantity of heat that the water could
release on cooling to
0 °C is
$$Q_1 = c_1 m_1 (t_1 - 0) =
= 4200 \text{ J/(kg} \cdot \text{K)} \cdot 2 \text{ kg} \cdot 5 \text{ K} =
= 42000 \text{ J}.$$

The quantity of heat required for
warming the ice from -40 °C to 0 °C
is
$$Q_2 = c_2 m_2 (0 - t_2) =
= 2100 \text{ J/(kg} \cdot \text{K)} \cdot 5 \text{ kg} \cdot 40 \text{ K} =
= 420000 \text{ J}.$$

which is 10 times greater than $Q_1$.

Supposition. But perhaps the water can after all warm the ice if,
by releasing some further quantity of
heat, it crystallises at 0 °C?

Let us find this heat:
$$Q_3 = \lambda m_1 = 3,34 \cdot 10^5 \text{ J/kg} \times
\times 2 \text{ kg} = 668000 \text{ J}.$$

Final conclusion. As we see,
$$Q_1 + Q_3 = 710000 \text{ J} > Q_2 =
= 420000 \text{ J}.$$

Hence the water cools to 0 °C and
partly crystallises, and as a result
the ice thrown into the vessel warms to 0 °C. Heat exchange ends there. In other words, the
fourth possibility is realised.

So the established temperature
of the system is $t_y = 0 °C$. And now we
can answer the question of the problem:
how much ice will there be in the calorimeter?

Solution proper. Let us calculate the quantity of heat required
to warm the ice to 0 °C:
$$Q' = c_2 m_2 (0 - t_2).$$

Let us find the quantity of heat released
by the water as it cools and then partly
crystallises:
$$Q'' = c_1 m_1 (t_1 - 0) + \lambda m_3,$$
where $m_3$ is the mass of the water
that has crystallised.

By the law of conservation of energy
