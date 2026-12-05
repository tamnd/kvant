---
id: 1970-7-nikolaev-sluchay-s-metodom-matematicheskoy-induktsii-1d822952
issue: kvant_1970_7
year: 1970
number: "7"
title: 数学归纳法的一个案例
authors:
  - Николаев Е. Г.
rubric: osnovnye-stati
page_first: 39
page_last: 39
page_labels: "37"
tag: LCG3
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 626d8f9b2d857a1970b5f89bf177a615f05c772e194a91ff4fede23ccf64f568
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1970/07/articles/06_nikolaev-sluchay-s-metodom-matematicheskoy-induktsii-1d822952.md
source_content_sha256: 9e725fd59a4e5a787dc1a883eae219ea517aa4825279ca3be6ef00353b7b9790
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 37⟧

数学归纳法的一个案例

一次，老师给十年级的学生布置了下面这道家庭作业题：

试用数学归纳法证明，对任何自然数 $n$，不等式

$$P_n = \frac{1 \cdot 3 \cdot 5 \dots (2n-1)}{2 \cdot 4 \cdot 6 \dots 2n} < \frac{1}{\sqrt{n+1}}.$$

成立。

科利亚·В. 在家里找到了下面的解法；

a) 当 $n = 1$ 时不等式成立，因为

$$P_1 = \frac{1}{2} < \frac{1}{\sqrt{2}}.$$

6) 我们来证明，由条件 $P_n < \frac{1}{\sqrt{n+1}}$ 可以推出不等式 $P_{n+1} < \frac{1}{\sqrt{n+2}}$ 成立。为此只需证明

$$\frac{P_{n+1}}{P_n} < \frac{\sqrt{n+1}}{\sqrt{n+2}},$$

或

$$\frac{2n+1}{2n+2} < \sqrt{\frac{n+1}{n+2}},$$

或

$$(2n+1)^2(n+2) < 4(n+1)^3.$$

或

$$4n^3 + 12n^2 + 9n + 2 < 4n^3 + 12n^2 + 12n + 4,$$

或

$$0 < 3n + 2,$$

这显然成立。于是，由数学归纳法原理即得待证不等式成立。

但是，科利亚在学校里讲这个解法时，忘了在分母里加上一，而开始证明一个更“粗糙”的不等式：

$$P_n < \frac{1}{\sqrt{n}}.$$

他得到了这样的结果：

a) 当 $n = 1$ 时不等式成立，因为

$$P_1 = \frac{1}{2} < \frac{1}{1}.$$

6) 我们来证明，由条件 $P_n < \frac{1}{\sqrt{n}}$ 可以推出 $P_{n+1} < \frac{1}{\sqrt{n+1}}$。为此只需证明

$$\frac{P_{n+1}}{P_n} < \frac{\sqrt{n}}{\sqrt{n+1}},$$

或

$$\frac{2n+1}{2n+2} < \sqrt{\frac{n}{n+1}},$$

或

$$(2n+1)^2(n+2) < 4(n+1)^3n,$$

或

$$4n^3 + 12n^2 + 9n + 2 < 4n^3 + 12n^2 + 12n + 4,$$

或

$$0 < 3n + 2,$$

这显然成立。于是，由数学归纳法原理即得待证不等式成立。

对这个问题已经弄清楚的读者，我们建议证明两个不等式：

1. $P_n < \frac{1}{\sqrt{3,1n}}$。

有趣的是，在这个不等式中，系数3,1不能换成3,2。使不等式仍然成立的最大系数等于π（圆周长与直径之比）。

2. $\frac{1}{2^3} + \frac{1}{3^3} + \dots + \frac{1}{n^3} < \frac{1}{4}$。
