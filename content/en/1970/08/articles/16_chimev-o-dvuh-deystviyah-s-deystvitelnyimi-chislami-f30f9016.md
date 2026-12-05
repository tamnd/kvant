---
id: 1970-8-chimev-o-dvuh-deystviyah-s-deystvitelnyimi-chislami-f30f9016
issue: kvant_1970_8
year: 1970
number: "8"
title: On Two Operations on Real Numbers
authors:
  - Чимев К.
rubric: raznoe
page_first: 58
page_last: 59
page_labels: 56-57
tag: S6ZL
lang: en
source: kvant_digital
extraction: vision
content_sha256: 0cd16b006865cd5b1b8ac788edd1aa7bea9b6b4f67d611753008250062c9297b
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/08/articles/16_chimev-o-dvuh-deystviyah-s-deystvitelnyimi-chislami-f30f9016.md
source_content_sha256: f91ff851b3353e3631ea4af12e4b5f94382f92ba3f8c9bffa16f50a8f28dd9d3
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 56⟧

the quantities $a \oplus b$, $(a \oplus b) \oplus c$, $b \oplus c$, $a \oplus (b \oplus c)$. This table shows that equality (1) holds for any real numbers $a, b, c$.

Thus we can speak of the "sum" of three real numbers $a \oplus b \oplus c$, defining it as $a \oplus (b \oplus c)$ or, equivalently, as $(a \oplus b) \oplus c$. A closer look at Table 1 leads us to the conclusion that $a \oplus b \oplus c = \max(a, b, c)$.

The associativity of "multiplication", that is, the validity for any real $a, b, c$ of the equality

$$(a \otimes b) \otimes c = a \otimes (b \otimes c)$$

or, equivalently, of the equality min $(\min(a, b), c) = \min(a, \min(b, c))$, the reader will check on his own in the same way as we verified the associativity of "addition".

Let us now establish the distributivity of "multiplication" over "addition":

$$(a \oplus b) \otimes c = (a \otimes c) \oplus (b \otimes c),$$

(2) which can be written in the form

$$\min(\max(a, b), c) = \max(\min(a, c), \min(b, c))$$.

For this it is enough to compose Table 2, from which it is seen that equality (2) does indeed hold for any three real numbers $a, b, c$.

As is known, for the ordinary arithmetic operations addition is not distributive over multiplication: the equality $(ab) + c = (a + c) \times (b + c)$ does not hold for all real numbers. But for the operations of "addition" and "multiplication" we have introduced, this kind of distributivity also holds:

$$(a \otimes b) \oplus c = (a \oplus c) \otimes (b \oplus c).$$

The reader will convince himself of this by checking that max $(\min(a, b), c) = \min(\max(a, c), \max(b, c))$ for any real numbers $a, b, c$.

It is interesting that "addition" and "multiplication" also have other properties that are not observed in the ordinary arithmetic of real numbers:

$$a \oplus a = a, a \otimes a = a;$$

$$a \otimes (a \oplus b) = a, a \oplus (a \otimes b) = a.$$

These relations follow directly from the definitions of the operations $\oplus$ and $\otimes$.

⟦folio 57⟧

Everyone knows that to every real number $a$ one can assign the opposite number, that is, the number $-a$. We agree to denote the number opposite to $a$ by the symbol $a$. For example: $\overline{2,5} = -2,5; \overline{-V^2} = \sqrt{2}; \overline{0} = 0$.

It is curious that the operations of "addition" and "multiplication" turn out to be connected with the operation of taking the opposite number:

$$\overline{a \oplus b} = \overline{a} \otimes \overline{b}; \overline{a \otimes b} = \overline{a} \oplus \overline{b}$$

(6) (in ordinary arithmetic the corresponding formulas are false!).

Prove these formulas yourself.

In conclusion, try to solve the following problems on your own:

1. Verify that for $n \geq 2$ arbitrary real numbers $a_1, \ldots, a_n$
   $a_1 \oplus \ldots \oplus a_n = \max(a_1, \ldots, a_n), a_1 \otimes \ldots \otimes a_n = \min(a_1, \ldots, a_n)$.

2. Are the relations
   $c \otimes (a \oplus b) = (c \otimes a) \oplus (c \otimes b), c \oplus (a \otimes b) = (c \oplus a) \otimes (c \oplus b)?$ true

3. Prove that for any real numbers $a, b, c$ the equality
   $\min [\min(a, c), \min(\max(a, b), c)] = \min(a, c)$ holds, and write it using the operations $\oplus$ and $\otimes$. How can one then see at once that it is true?

4. Let $a, b, c$ be arbitrary real numbers. Find a simple expression for the quantity
   $\min[a, -\max(\min(a, b), \max(a, c))]$.

5. Is it true for all real numbers $a, b, c$ that
   $(a \oplus b) \otimes (a \oplus b \oplus c) = a \otimes [c \otimes (c \oplus b)]?$

6. Can a real number $x$ be found such that
   $\max [\min(a, \max(a, b), x)] = b$?

Below are several problems taken from the competition section of the journal "Matematika".

1. In a certain kingdom, a certain state, there are several cities, and the distances between them are all pairwise different. One fine morning a plane takes off from each city and lands in the nearest neighboring city.

Can more than five planes arrive in one city?

2. Prove that if $a, b, c$ are the lengths of the sides of a triangle, and $l_a, l_b, l_c$ are the lengths of the bisectors of the interior angles drawn to them, then
   $$\frac{l_a}{a} + \frac{l_b}{b} + \frac{l_c}{c} \leq \frac{p^2}{2S}$$

where $p$ is the semiperimeter and $S$ is the area of the triangle; equality is attained only for an equilateral triangle.

A. Mameev

3. Prove that if a real number $a$ is a root of the equation
   $2(x^2 + x)\sin 2x + (2x + 2 - x^3)\cos 2x = x^3 + 2x + 2$,
then this number satisfies the inequality $|a| < 1$.

B. Petkov

4. Suppose that in the plane of a convex polygon there is a point with the property that any line drawn through this point divides the polygon into two parts of equal area. Prove that then this polygon is centrally symmetric.

R. Grozdanov

5. A fly, without stopping, crawls in one direction at constant speed along the circumference of the upper base of a cylindrical tin can, whose height is 4 times the diameter $2r$ of the base. At a certain moment a spider sets out in pursuit of the fly from the point of the can's surface farthest from the fly; it crawls over the surface of the can at constant speed equal to the speed of the fly (and also does not stop). Find the length of the shortest path along which the spider can catch the fly.

I. Dimovski
