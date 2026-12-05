---
id: 1970-11-savin-maksimum-minimum-i-teorema-o-srednih-b9df3da7
issue: kvant_1970_11
year: 1970
number: "11"
title: Maximum, Minimum and the Theorem on Means
authors:
  - Савин А. П.
rubric: osnovnye-stati
page_first: 26
page_last: 26
page_labels: "24"
tag: B5MV
lang: en
source: kvant_digital
extraction: vision
content_sha256: 9de01cd8e18bbd261bc9e605285ecf53baa3bdf88e422818f36a4d0e4f86d6c7
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/11/articles/07_savin-maksimum-minimum-i-teorema-o-srednih-b9df3da7.md
source_content_sha256: a7dd1c1f832a57617c4df11ff17d90f0d60d29e646e4201b6872d2be06ca38b2
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 24⟧

Maximum, Minimum and the Theorem on Means

A. P. Savin

In mathematics it is usual to call theorems those statements that can be used many times in deriving other statements, in particular in solving problems. I should like to tell about the application of the following theorem:

The arithmetic mean of several positive numbers is not less than their geometric mean, and the two means are equal only when all the given numbers are equal:

$$\frac{a_1 + a_2 + \dots + a_n}{n} \geq \sqrt[n]{a_1 a_2 \dots a_n}$$

or

$$\left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^n \geq a_1 a_2 \dots a_n.$$

There are many different proofs of this statement; you can read one of them in the article by S. T. Berkolaiko and S. B. Katok*). Where is this theorem applied?

Of course, knowing it, you can use the arithmetic mean as the mean if you want the mean to be larger, and the geometric mean if you want it to be smaller. For example, in computing the average marks in a class. This, of course, is a joke. But seriously?

It turns out that with the help of this theorem one can find the greatest or least values of algebraic expressions. Let us begin with the simplest.

*) S. T. Berkolaiko, S. B. Katok, On one inductive method of proving inequalities, «Kvant», No. 8, p. 33.

Example 1. What is the greatest value the polynomial $2x - x^2$ can have?

Solution. Transform the polynomial thus: $2x - x^2 = x (2 - x)$ and denote $2 - x$ by $y$.

By the theorem

$$2x - x^2 = xy \leq \left(\frac{x + y}{2}\right)^2 = \left(\frac{x + 2 - x}{2}\right)^2 = 1.$$

It follows that the greatest value of the polynomial is 1, and it is attained if $x = 2 - x$, that is, at $x = 1$ (it is easy to check that $x$ and $2 - x$ cannot both be negative; since we are looking for the greatest value, it suffices to consider them only when they are both positive).

Example 2. What is the least value the expression $x + \frac{1}{x}$ can have for positive values of $x$?

Solution. Denote $\frac{1}{x}$ by $y$. By the theorem

$$x + \frac{1}{x} = 2 \left(\frac{x + y}{2}\right) \geq 2 \sqrt{xy} = 2 \sqrt{\frac{x}{x}} = 2.$$

So the least value is 2, and it is attained at $x = \frac{1}{x} = 1^*$.

*) In school one studies the method of completing the square, which solves both these examples:

1) $2x - x^2 = 1 - (1 - x)^2 \leq 1$;
2) $x + \frac{1}{x} = \left(\sqrt{x} - \frac{1}{\sqrt{x}}\right)^2 + 2 \geq 2$.

But Example 3 can no longer be solved by completing the square.
