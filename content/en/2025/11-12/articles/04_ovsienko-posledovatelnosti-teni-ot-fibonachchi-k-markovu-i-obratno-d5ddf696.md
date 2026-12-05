---
id: 2025-11-12-ovsienko-posledovatelnosti-teni-ot-fibonachchi-k-markovu-i-obratno-d5ddf696
issue: kvant_2025_11-12
year: 2025
number: 11-12
title: 'Shadow Sequences: From Fibonacci to Markov and Back'
authors:
  - Овсиенко В. Ю.
rubric: osnovnye-stati
page_first: 11
page_last: 16
page_labels: 13-14
lang: en
source: kvant_digital
extraction: vision
content_sha256: cbc8405f87534ee9d2b1cd1799b0e072f657ad08b8b2e5e86f4f5e0779d8b1cd
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/11-12/articles/04_ovsienko-posledovatelnosti-teni-ot-fibonachchi-k-markovu-i-obratno-d5ddf696.md
source_content_sha256: f225225f81e9f57c981016301f7777c523463b0d7edbc93e71cc49d7f784e1e2
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

Shadow Sequences:
From Fibonacci to Markov
and Back

V. OVSIENKO

IN THIS ARTICLE WE CONSIDER
recurrent integer sequences and ask
a strange question. What if such a sequence
has another integer sequence that follows
it like a shadow? We show that in this
formulation the question does make
sense. We do not claim, however, that such a shadow exists for absolutely any sequence,
although so far we know of no counterexample.

So, to each sequence we
try to assign at least one more.
Does this mean that the number of known
and registered sequences in the Online Encyclopedia
of Integer Sequences OEIS (for more on the encyclopedia see the article [1]),
which now exceeds 350000, will double?
The answer is negative for two reasons:
on the one hand, the shadow of a known
sequence may itself be a known sequence, and on the other
hand, one sequence may have
several shadows.

To pass to shadow sequences
we need the notion of a dual
number. These numbers are described in sufficient detail in the book [2].

The article is a revised translation
of the article "Shadow Sequences of Integers: From
Fibonacci to Markov and Back", published
in the journal Mathematical Intelligencer in
2023.

DOI: https://doi.org/10.4213/kvant20251102

Dual numbers

Consider a pair of numbers $A = (a, \alpha)$,
$a, \alpha \in \mathbb{R}$, as an expression of the form

$$A = a + \alpha \varepsilon,$$

where $\varepsilon$ is some symbol. If $\varepsilon$ is the imaginary
unit, i.e. $\varepsilon^2 = -1$, then $A$ is a complex
number. If $\varepsilon$ satisfies the condition
$\varepsilon^2 = 0$, then $A$ is called a $\delta$-ual number.
The symbol $\varepsilon$ itself is not zero.
Arithmetic operations can be introduced on the set of dual numbers:

$$(a + b\varepsilon) + (c + d\varepsilon) = (a + c) + (b + d)\varepsilon,$$

$$(a + b\varepsilon) - (c + d\varepsilon) = (a - c) + (b - d)\varepsilon,$$

$$\cdot (a + b\varepsilon) \cdot (c + d\varepsilon) = ac + (ad + bc)\varepsilon,$$

$$\frac{a + b\varepsilon}{c + d\varepsilon} = \frac{a}{c} + \frac{bc - ad}{c^2}\varepsilon (c \neq 0).$$

As we see, operations with dual numbers
are in many respects analogous to operations with
complex numbers. The analogy can be pursued further.
The number $a - b\varepsilon$ can be regarded as the conjugate of the dual number
$a + b\varepsilon$. The product of conjugate numbers
is a real number:

$$(a - b\varepsilon)(a + b\varepsilon) = a^2.$$

Continuing the analogy
with complex numbers, we find that $a$
is naturally regarded as the modulus of the dual
number $a + b\varepsilon$, and the number itself can be written in trigonometric form $a + b\varepsilon = a(1 + \varepsilon\varphi)$,
where $\varphi$ is the argument of the dual number.
Then, when dual numbers
written in trigonometric form are multiplied,
as with complex numbers, the moduli

⟦folio 13⟧

---
running_head:
folio:
---

The Markov numbers can be arranged by means of an infinite binary tree. A tree drawn in the plane cuts it into infinitely many regions, each of which corresponds to a Markov number. Locally (that is, in a neighbourhood of each vertex) the picture looks as in Figure 1. The transformations (6) correspond to the branchings shown in Figure 2. The resulting Markov tree is shown in Figure 3.

Consider the extreme branches in the figure, those bounded by the regions with the numbers 1 and 2. Note that the corresponding triples of Markov numbers contain the odd-indexed Fibonacci numbers $(1, F_{2k-1}, F_{2k+1})$ and the odd-indexed Pell numbers $(2, P_{2k-1}, P_{2k+1})$, the sequences A001519 and A001653. In fact, various subsequences and ways of arranging the Markov numbers make up ten sequences in OEIS (see A002559 and the sequences related to it).

The shadow of the Markov sequence

Our aim is to do anything but cast a shadow on the Markov numbers, but it is already very tempting to apply to them the general construction of the shadow map. This is done very simply. Choose an initial triple of dual numbers $(A_1, B_1, C_1)$:

$$A_1 = 1 + \alpha_1 \varepsilon,$$
$$B_1 = 1 + \beta_1 \varepsilon,$$
$$C_1 = 1 + \gamma_1 \varepsilon,$$

where $\alpha_1, \beta_1, \gamma_1$ are arbitrary integers. Then apply to $A = a + \alpha \varepsilon, B = b + \beta \varepsilon, C = c + \gamma \varepsilon$ all possible transformations

$(A, B, C) \mapsto (A', B, C)$, where $A' = \frac{B^2 + C^2}{A}$, and permutations of $A, B$ and $C$. Collecting the terms with and without $\varepsilon$, we obtain

$$a' = \frac{b^2 + c^2}{a}, \quad \alpha' = \frac{2b\beta + 2c\gamma - a'\alpha}{a}. \tag{8}$$

This time it is not at all obvious why $\alpha'$ is an integer.

Proposition 3. For an arbitrary choice of initial conditions (7), the transformations (8) together with permutations generate integer sequences $\{\alpha_n\}, \{\beta_n\} u \{\gamma_n\}$.

This integrality is preserved thanks to a remarkable fact called the Laurent phenomenon (see [8]), which also guarantees the integrality of the Somos and Gale-Robinson sequences. A proof of the integrality of the Somos sequences can also be read in the article [5].

There is one choice of initial values $(\alpha_1, \beta_1, \gamma_1)$ that seems both natural and interesting:

$(\alpha_1, \beta_1, \gamma_1) = (0, 1, 1). \tag{9}$

Let us examine it in more detail. First, it is natural to take initial values symmetric in the second and third entries, i.e. to assume $\beta_1 = \gamma_1$. The choice $(\alpha_1, \beta_1, \gamma_1) = (1, 1, 1)$ again gives the Markov numbers:

$$\alpha_n = a_n, \quad \beta_n = b_n, \quad \gamma_n = c_n,$$

which is not very interesting. The choice $(\alpha_1, \beta_1, \gamma_1) = (1, 0, 0)$ gives the general term of the numbers. The choice (9) is the only one remaining. Figure 4 shows the tree of Markov numbers together with their shadow.

⟦folio 14⟧

---
running_head:
folio:
---

In conclusion we make a few observations. The sequence
1,4,13,40,120,354,1031,2972,8495, ...
which appears as the companion of the branch of odd Fibonacci numbers, turns out to be a known sequence. This remarkable sequence A238846 is an interleaving of two subsequences of the Fibonacci sequence $\{F_{2n+1}\}$ and $\{F_{2n}\}$. The other subsequences, obtained from the tree by following its branches, appear to be new.
What is the role of the shadow of the Markov sequence? What meaning does it have? And does it have any meaning at all? We would like to solve this problem, but at this stage we can only say, together with Winnie-the-Pooh:
"My question is simple and short," –
Said the Rhinoceros, –
"Which is better: forty fives
Or five forties?"
Alas, to this he could give
No answer!

References
1. A. Zaslavsky. Flat arrows. – "Kvant", 2022, no. 7.
2. I. M. Yaglom. Complex numbers and their application in geometry. – Moscow, GIFML, 1963.
3. V. Ovsienko. A step towards cluster superalgebras. – arXiv:1503.01894, 2015.
4. V. Ovsienko and S. Tabachnikov. Dual numbers, weighted quivers, and extended Somos and Gale-Robinson sequences. – Algebras and Representation Theory, 2018, vol. 21, p. 1119–1132.
5. A. Ustinov. Somos sequences. – "Kvant", 2023, no. 8.
6. A. Markoff. Sur les formes quadratiques binaires indefinies. – Mathematische Annalen, 1879, vol. 15, p. 381–406.
7. M. Krein. The Diophantine equation of A. A. Markov. – "Kvant", 1985, no. 4.
8. S. Fomin and A. Zelevinsky. The Laurent phenomenon. – Advances in Applied Mathematics, 2002, vol. 28, p. 119–144.
