---
id: 1992-9-savin-faktorial-fc034c21
issue: kvant_1992_9
year: 1992
number: "9"
title: Factorial
authors:
  - Савин А. П.
rubric: kaleydoskop-kvanta
rubric_sub: Калейдоскоп
page_first: 42
page_last: 43
page_labels: 40-41
lang: en
source: kvant_digital
extraction: vision
content_sha256: 9f3afda4fdc2f67bd9c34ad829b353da27d845eee3f779cfd6760ad3daa63d5d
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1992/09/articles/07_savin-faktorial-fc034c21.md
source_content_sha256: e76ec4eb5203484675f06e654fcd9629243c61d9114d08852ceb2799afe82994
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 40⟧

---
running_head:
folio:
---

Factorial

In the 1930s in many apartments, in a prominent place, stood rows of seven elephant figurines. They were considered to bring happiness, like a horseshoe nailed above the door. The elephants were lined up by height. And how many other ways are there to arrange them on a shelf? Seven? Sixty? Five hundred? It turns out, more than five thousand! Let us understand where such a large number comes from. One object can be placed in only one way. Two, already in two ways. If you and a friend enter a room, then either he enters first and then you, or, conversely, first you and then he. Three objects can already be arranged in six different ways. Indeed, the first place can be occupied by any of them (3 variants), after this the second place can be occupied by any of the remaining two, that is, each of the initial variants is doubled; the remaining object takes the last place, without increasing the number of variants, which equals 3·2·1=6.

In those recent times when Yugoslavia was a federation of six republics, its flag, which consisted of three horizontal stripes, coincided with the state flag of Serbia (Serbia) of the whole country. If we ask in how many ways a deck of 36 cards can be laid out? Of course, in 36! ways, which is approximately... If we have four objects, then any of them can be put in the first place, and the three remaining objects can occupy the following three places in 3·2·1=6 ways. Thus the total number of ways is 4·3·2·1=24. Now you can easily show for yourselves that the number of ways to arrange n objects is n(n-1)...2·1. This expression is rather cumbersome, but it occurs in many problems, so a special notation n! was devised for it, which is called "en factorial", from the English word factor — a multiplier.

Let us return to our elephants. There are seven of them, so the number of their arrangements is equal to 37·10⁴, a truly huge number!

The factorial appears not only in situations connected with permutations of elements. It is easy to show that the n-th derivative of the function xⁿ is equal to n!. The factorial can be regarded as a function defined for natural values of the variable, but it is hard to work with — it cannot be differentiated or integrated. Therefore it is important to learn to estimate it by simpler functions; for example, the following inequalities hold:

nⁿ > n! > nⁿ/2.

The first of them follows from the fact that in the product n! each factor is not

greater than n, and the second from the fact that the product of factors equally distant, one from one end and the other from the other end, is not less than n.

A continuous function taking the value n! when the argument is equal to n has also been found. Such a function was proposed by Leonhard Euler, who called it the gamma function:

⟦folio 41⟧

---
running_head:
folio:
---

$$\Gamma(x) = \int_0^\infty e^{-i t} t^{x-1} dt.$$
For this function the equality $\Gamma(n+1) = n!$ holds. It is easy to compute that $\Gamma(1) = 1$, which is why (and not only why) it is customary to take $0! = 1$. Another function introduced by L. Euler, also related to the factorial, is the beta function:
$$B(x; y) = \int_0^1 (1-t)^{x-1} t^{y-1} dt = \frac{\Gamma(x+y)}{\Gamma(x) \Gamma(y)}.$$
Let us consider one more problem. A volleyball team has 10 players. Six go out onto the court, and four are meanwhile "in reserve". In how many ways can the playing six be chosen? Let us begin reasoning as before: the first player can be chosen in ten ways, the second in nine, ..., the sixth in five. That makes $10 \cdot 9 \cdot 8 \cdot 7 \cdot 6 \cdot 5$ ways. But in doing so we shall choose the same six players many times, since they can enter the six in a different order, and this can be done in 6! ways. So the number of ways is equal to $10 \cdot 9 \cdot 8 \cdot 7 \cdot 6 \cdot 5 \times 6 \cdot 5/6! = 210$. If this expression is multiplied and divided by 4!, we get $10!/(6!4!)$; in general, the number of ways to choose $k$ elements out of $n$ is equal to
$$\frac{n!}{k!(n-k)!}.$$
This expression also has a special notation, even two: $C_k^n$ and $\binom{n}{k}$.
It has already been mentioned that using the function $n!$ is very inconvenient, so approximate formulas are used for it, for example the formula proposed in 1730 by the English mathematician J. Stirling:
$$n! = \sqrt{2\pi n} n^n e^{-n}.$$
The notation $n!$ turned out to be very convenient and was extended to other products. Thus the product $2 \cdot 4 \cdot \dots \cdot 2n$ came to be denoted by $(2n)!!$, and $1 \cdot 3 \times \dots \cdot (2n+1)!!$ by $(2n+1)!!$. Of course, $(2n)!!$ is not the same as $((2n)!!)$ — the second number is much larger than the first. There is also a more general notation $(kn+p)!! = p(k+p)(2k+p) \dots (nk+p)$.
And the physics students of Moscow State University placed a factorial under the radical sign on the emblem of their faculty.
