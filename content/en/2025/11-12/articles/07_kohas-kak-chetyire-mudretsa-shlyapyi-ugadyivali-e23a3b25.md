---
id: 2025-11-12-kohas-kak-chetyire-mudretsa-shlyapyi-ugadyivali-e23a3b25
issue: kvant_2025_11-12
year: 2025
number: 11-12
title: How Four Sages Guessed Hats
authors:
  - Кохась К. П.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 32
page_last: 34
page_labels: "31"
lang: en
source: kvant_digital
extraction: vision
content_sha256: 5bc6fe2831a329c7c3b601240b1fbe288318ef35816ce2d751b9afad8040db6e
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/2025/11-12/articles/07_kohas-kak-chetyire-mudretsa-shlyapyi-ugadyivali-e23a3b25.md
source_content_sha256: 5430e33e74a68b2c6f163999ef841313ce6b69473d3f931ee4931bac2d1c9b91
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio none⟧

---
running_head:
folio:
---

How four
sages guessed
hats
K. KOKHAS

IN THIS ARTICLE WE SHALL SOLVE
the following problem.
Problem. Four sages stand in a row,
each seeing only those standing behind him
in the row, i.e. the first sees the other
three, the second sees the third and fourth,
and the third sees only the fourth.
The imp has k hats (where k > 4), numbered
with the numbers from 1 to k; he puts
one hat on each sage, and
hides the remaining hats. After this
each sage (in turn: first the first,
then the second, and so on) says aloud
a number, trying to guess the number of his
hat. The numbers named must not
repeat. When all the sages have spoken,
they take off their hats and check
who of them guessed. For which k
can the sages act so that
at least three of them are certain to guess?
It is understood that the guessing procedure
-- we shall call it the test -- was
known to the sages in advance and that they
had time to discuss possible
actions. In guessing, the sages do not
use probabilistic algorithms: the number that a sage
names must be uniquely determined by the hat numbers he saw on the sages
behind him or heard from
the previous ones. In particular, during the test
the sages do not resort to any
ways of passing information by means of
intonation, pauses, gestures, and the like.
In questions of this kind one can vary the
number of hats and the number of sages. The difficulty
of the problem depends strongly on the rules
of the test. Apparently, the original
problem with the rules described was
the problem of A. Shapovalov and K. Knop,
with 100 sages and 101 hats
(Tournament of Towns, 2013).

The organizer of the hat-guessing test
is the imp. He is very perceptive,
very sly, cannot be deceived at all,
but is himself very prone to deceive.
With such an organizer the first sage has
no chance of guessing. Indeed, the imp
has many unused hats, and as soon as during the test the first
sage names the supposed colour of his hat, the imp at that very moment
swaps (or repaints) the first sage's hat --
no one will notice, since he does not see it!
Well, and since the first sage has no way to
guess the number of his hat, all that he
can do is help his friends, i.e. try
to hint something to them by his answer. And we must find out
whether the first sage can give such a hint
to the others that they guess.

To begin with, let us examine one "very particular" case, k = 9. Although in this case
the statement mentions only quite small numbers (4 and 9), we know of no simple solution. Most likely, if it exists at all, it
is hardly going to be very interesting. We
shall present a solution that draws on unexpected ideas, and therefore in the next
two sections the article turns to
what seem to be completely unrelated things.

Linear fractional functions

We give several definitions and facts about linear fractional functions. They are treated in somewhat
more detail in the article [1].

A linear fractional function is a function of the form f(x) = \frac{ax+b}{cx+d}, where a, b, c, d are
fixed real numbers. Only one
restriction must hold: the function must not be
constant. In other words, the polynomials
written in the numerator and denominator
must not be proportional, which is equivalent to the requirement

ad - bc ≠ 0.

⟦folio 31⟧

---
running_head:
folio:
---

There are no other restrictions; in particular, one can take $c = 0$, $d = 1$, and then it turns out that a function of the form $f(x) = ax + b$ is also linear fractional.

It is convenient to regard linear fractional functions as defined on the set $\mathbb{R} = \mathbb{R} \cup \{ \infty \}$; the symbol $\infty$ denotes an additional point not lying in $\mathbb{R}$, which is intuitively regarded as infinitely distant. For this the following convention is adopted.

For the function $f(x) = \frac{ax + b}{cx + d}$ (with $c \neq 0$) we put

$$f\left(-\frac{d}{c}\right) = \infty,$$

(1)

$$f(\infty) = \frac{a}{c},$$

(2)

For the function $f(x) = ax + b$ we put

$$f(\infty) = \infty.$$

(3)

Thanks to these modifications every linear fractional function is a one-to-one mapping from $\mathbb{R}$ to $\mathbb{R}$.

We shall need one more property of linear fractional functions.

**Theorem 1** (on linear fractional functions). For any three distinct points $\alpha, \beta, \gamma \in \mathbb{R}$ and any three distinct points $A, B, \Gamma \in \mathbb{R}$ there exists a unique $\delta$ linear fractional function $f$ for which

$$f(\alpha) = A, \quad f(\beta) = B, \quad f(\gamma) = \Gamma.$$

(4)

This fact is widely known, but not quite obvious; we shall not prove it here, but instead give a formula by which anyone who wishes can find such a function:

$$\frac{x - \alpha}{x - \beta} : \frac{\gamma - \alpha}{\gamma - \beta} = \frac{f - A}{f - B} : \frac{\Gamma - A}{\Gamma - B}.$$

(5)

Expressing $f$ through $x$ from this formula, we obtain the required function. This formula makes it possible to find the function $f$ also in the cases where infinities occur among the symbols $\alpha, \beta, \gamma, A, B, \Gamma$. For example, for $\gamma = \infty$, $A = \infty$

1 Note a subtlety: one and the same function can be given by different fractions, for example $\frac{x + 1}{x - 1} = \frac{2x + 2}{2x - 2}$.

we interpret the fractions $\frac{\gamma - \alpha}{\gamma - \beta}$ and $\frac{f - A}{\Gamma - A}$ in accordance with (2) as ones, and obtain a quite short formula from which the function $f$ can be found:

$$\frac{x - \alpha}{x - \beta} = \frac{\Gamma - B}{f - B}.$$

**Finite fields**

Let $p$ be a prime number and $\mathbb{F}_p = \{0, 1, \dots, p - 1\}$ the set of residues modulo $p$. Define on this set the operations of addition and multiplication of residues modulo $p$. Without going into definitions (if necessary, everything is easy to find in almost any book on algebra), let us say that we have obtained a finite field. In a finite field one can find not only sums, differences and products of elements, but also quotients(!): every element $b \neq 0$ has an inverse element $b^{-1}$ (this is an element for which $b \cdot b^{-1} = b^1 \cdot b = 1$) and by definition the quotient $a/b - \alpha$ is the product $a \cdot b^{-1}$.

**Example 1.** The simplest of the finite fields is the field $\mathbb{F}_2$. It consists of the elements 0 and 1, and the arithmetic operations are the same as with remainders on division by 2: $0 + 1 = 1$, $1 + 1 = 0$, $1 \cdot 1 = 1$, $-1 = 1$, $1^{-1} = 1$, and so on.

We shall consider polynomials over the field $\mathbb{F}_2$, i.e. expressions of the form 1, $t, t + 1$, $t^2, t^2 + t, t^3 + t^2 + t + 1$ and the like. Here $t$ is a formal variable, i.e. a letter with the help of which we build expressions of polynomial form, but for which we do not intend to substitute any values. The coefficients of our polynomials are elements of the field $\mathbb{F}_2$. Such expressions can be added and multiplied by the usual rules: add or multiply the polynomials as if their coefficients were integers (and not elements of $\mathbb{F}_2$), and then replace all coefficients in the resulting expressions by their remainders modulo 2. For example:

$$\left(t + 1\right)^4 = t^4 + 4t^3 + 6t^2 + 4t + 1 = t^4 + 1.$$

(Continued on p. 34)

⟦folio none⟧

---
running_head:
folio:
---

KALEIDOSCOPE OF KVANT

...there is a means of very easily determining the relative masses of the molecules of bodies... and the relative number of molecules in compounds.
Amedeo Avogadro

...these particles are centres of force, whose action is possible only at some small distance, where it appears suddenly in the form of a very intense repulsive force.
James Maxwell

...heat is molecular motion...
Ludwig Boltzmann

...the kinetic theory of gases provides sufficiently detailed information about their internal structure.
Cyril Hinshelwood

...the concept of the molecule of a substance is not quite exact and makes sense only for certain kinds of substances.
Richard Feynman

...finally, the possibility opens up of acting on individual atoms and changing individual molecules...
Gerd Binnig, Heinrich Rohrer
