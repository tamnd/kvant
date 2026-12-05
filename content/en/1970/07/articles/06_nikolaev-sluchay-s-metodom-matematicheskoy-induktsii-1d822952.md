---
id: 1970-7-nikolaev-sluchay-s-metodom-matematicheskoy-induktsii-1d822952
issue: kvant_1970_7
year: 1970
number: "7"
title: A Case of the Method of Mathematical Induction
authors:
  - Николаев Е. Г.
rubric: osnovnye-stati
page_first: 39
page_last: 39
page_labels: "37"
tag: LCG3
lang: en
source: kvant_digital
extraction: vision
content_sha256: 660f20e2ec488b7900bccb6d67885888161fd2f374fd59c29edd485616e3bf3c
prompt_sha256: 8a54907735e3bd9d33cb72481c673ba6e2bc97701fa445fbbcf7927a34b5162c
translated_from: content/ru/1970/07/articles/06_nikolaev-sluchay-s-metodom-matematicheskoy-induktsii-1d822952.md
source_content_sha256: 9e725fd59a4e5a787dc1a883eae219ea517aa4825279ca3be6ef00353b7b9790
translation_model: claude-sonnet-5-5
translation_run: en-claude-2026-12-05
---

⟦folio 37⟧

A Case of the Method of Mathematical Induction

One day a teacher gave his 10th-grade pupils the following problem as homework:

Prove, using the method of mathematical induction, that for every natural $n$ the inequality holds

$$P_n = \frac{1 \cdot 3 \cdot 5 \dots (2n-1)}{2 \cdot 4 \cdot 6 \dots 2n} < \frac{1}{\sqrt{n+1}}.$$

Kolya V. found the following solution at home:

a) For $n = 1$ the inequality holds, since

$$P_1 = \frac{1}{2} < \frac{1}{\sqrt{2}}.$$

6) Let us show that from the condition $P_n < \frac{1}{\sqrt{n+1}}$ the inequality $P_{n+1} < \frac{1}{\sqrt{n+2}}$ follows. For this it suffices to show that

$$\frac{P_{n+1}}{P_n} < \frac{\sqrt{n+1}}{\sqrt{n+2}},$$

or

$$\frac{2n+1}{2n+2} < \sqrt{\frac{n+1}{n+2}},$$

or

$$(2n+1)^2(n+2) < 4(n+1)^3.$$

or

$$4n^3 + 12n^2 + 9n + 2 < 4n^3 + 12n^2 + 12n + 4,$$

or

$$0 < 3n + 2,$$

which is obviously true. Thus the validity of the inequality to be proved follows from the principle of mathematical induction.

However, when retelling this solution at school, Kolya forgot to put the one in the denominator and began to prove the "coarser" inequality:

$$P_n < \frac{1}{\sqrt{n}}.$$

This is what he got:

a) For $n = 1$ the inequality holds, since

$$P_1 = \frac{1}{2} < \frac{1}{1}.$$

6) Let us show that from the condition $P_n < \frac{1}{\sqrt{n}}$ it follows that $P_{n+1} < \frac{1}{\sqrt{n+1}}$. For this it suffices to show that

$$\frac{P_{n+1}}{P_n} < \frac{\sqrt{n}}{\sqrt{n+1}},$$

or

$$\frac{2n+1}{2n+2} < \sqrt{\frac{n}{n+1}},$$

or

$$(2n+1)^2(n+2) < 4(n+1)^3n,$$

or

$$4n^3 + 12n^2 + 9n + 2 < 4n^3 + 12n^2 + 12n + 4,$$

or

$$0 < 3n + 2,$$

which is obviously true. Thus the validity of the inequality to be proved follows from the principle of mathematical induction.

To those who have understood this matter we suggest proving two inequalities:

1. $P_n < \frac{1}{\sqrt{3,1n}}$.

Interestingly, in this inequality the coefficient 3.1 cannot be replaced by 3.2. The largest coefficient for which it remains true is π (the ratio of the circumference to the diameter).

2. $\frac{1}{2^3} + \frac{1}{3^3} + \dots + \frac{1}{n^3} < \frac{1}{4}$.
