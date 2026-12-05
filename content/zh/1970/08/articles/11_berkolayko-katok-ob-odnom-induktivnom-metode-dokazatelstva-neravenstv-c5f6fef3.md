---
id: 1970-8-berkolayko-katok-ob-odnom-induktivnom-metode-dokazatelstva-neravenstv-c5f6fef3
issue: kvant_1970_8
year: 1970
number: "8"
title: 论一种证明不等式的归纳方法
authors:
  - Берколайко С. Т.
  - Каток С. Б.
rubric: raznoe
page_first: 35
page_last: 38
page_labels: 33-36
tag: 77TL
lang: zh
source: kvant_digital
extraction: vision
content_sha256: c0d267fdd576a3f1108daa5d88b6409f79cde635e572c0cb70e1f9e46a1a9b23
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1970/08/articles/11_berkolayko-katok-ob-odnom-induktivnom-metode-dokazatelstva-neravenstv-c5f6fef3.md
source_content_sha256: 512d5ccbe5abbb84d4e1c50c417c94f8e14a96da353bd4761a584975f5bf03dd
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 33⟧

论一种证明不等式的归纳方法

С. Т. 别尔科拉伊科，
С. Б. 卡托克

算术平均与几何平均定理断言：对任意正数 $x_1, x_2, \dots, x_n$ 不等式

$$\frac{1}{n} (x_1 + x_2 + \dots + x_n) \geq \sqrt{x_1 x_2 \dots x_n},$$

成立。它属于这样一类数学事实：其证明不如其表述为人所知。（此类的其他例子：算术中整数分解为素因数的唯一性，几何中三角形的高交于一点的定理。）然而，证明这个出色不等式的方法有很多种，其中也包括初等的方法（例如在 [1]（习题268的解）中给出了3种初等证明，而在 [5] 的开头提出了12种不同的证明）。本文给出又一种简短的归纳证明，它也适用于其他类似的不等式。

我们必须证明

$$x_1 + \dots + x_n \geq n (x_1 \dots x_n)^{\frac{1}{n}}$$

(1)

对所有整数 $n \geq 2$ 和正数 $x_1, \dots, x_n$ 成立。

对于 $n=2$，这个不等式为

$$x_1 + x_2 \geq 2 (x_1 x_2)^{\frac{1}{2}}$$

(2)

它立即由显然的不等式

$$(x_1^{\frac{1}{2}} - x_2^{\frac{1}{2}})^2 \geq 0.$$

推出。

设对 $n=k$ 不等式 (1) 成立，我们来证明它对 $n=k+1$ 成立。

为此考察这样一个表达式：

$$x_1 + x_2 + \dots + x_k + x_{k+1} + (k-1) (x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}.$$

把这个和分成两部分，每部分 $k$ 项，并对每一部分应用 $n=k$ 时的不等式 (1) 进行估计：

$$x_1 + x_2 + \dots + x_k \geq k (x_1 \dots x_k)^{\frac{1}{k}},$$

$$x_{k+1} + (k-1) (x_1 \dots x_{k+1})^{\frac{1}{k+1}} \geq k (x_{k+1} x_1^{\frac{k-1}{k+1}} \dots x_{k+1}^{\frac{k-1}{k+1}})^{\frac{1}{k}}.$$

我们把 $(k-1) (x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}$ 看作 $(k-1)$ 个相同的加项 $(x_1 x_2 \dots x_{k+1})^{\frac{1}{k+1}}$ 之和。

⟦folio 34⟧

对上面所得两个不等式的右端应用不等式 (2)，得到

$$k \left(x_1 \dots x_k\right)^{\frac{1}{k}} + k \left(x_{k+1} x_1^{\frac{k-1}{k+1}} \dots x_k^{\frac{k-1}{k+1}}\right)^{\frac{1}{k}} \geq 2k \left(x_1 \dots x_{k+1}\right)^{\frac{1}{k+1}},$$

由此

$$x_1 + x_2 + \dots + x_{k+1} \geq (k + 1) \left(x_1 x_2 \dots x_{k+1}\right)^{\frac{1}{k+1}}.$$

为了“体会”这一代数变换，我们看看它在 $n=3$ 时是什么样子：

$$x_1 + x_2 + x_3 + \left(x_1 x_2 x_2\right)^{\frac{1}{3}} \geq 2 \left(x_1 x_2\right)^{\frac{1}{2}} + 2 \left(x_1^{\frac{1}{3}} x_2^{\frac{1}{3}} x_3^{\frac{4}{3}}\right)^{\frac{1}{2}} \geq$$

$$\geq 2 \cdot 2 \left[ \left(x_1 x_2\right)^{\frac{1}{2}} \left(x_1^{\frac{1}{3}} x_2^{\frac{1}{3}} x_3^{\frac{4}{3}}\right)^{\frac{1}{2}} \right]^{\frac{1}{2}} \geq 4 \left(x_1 x_2 x_3\right)^{\frac{1}{3}},$$

由此 $x_1 + x_2 + x_3 \geq 3 \left(x_1 x_2 x_3\right)^{\frac{1}{3}}$。这里三次用到了不等式 (2)。

用大致相同的方法可以证明下列不等式：

a) $a_1^p + a_2^p + \dots + a_n^p \geq n \left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^p$,

其中 $n$ 和 $p$ 为自然数，$a_i > 0$ ($i = 1, 2, \dots, n$)；

b) $\sin \alpha_1 + \sin \alpha_2 + \dots + \sin \alpha_n \leq n \sin \left(\frac{\alpha_1 + \alpha_2 + \dots + \alpha_n}{n}\right)$,

其中 $0 < \alpha_i < \frac{\pi}{2}$ ($i = 1, 2, \dots, n$)；

b) $\sin \alpha_1 \sin \alpha_2 \dots \sin \alpha_n \leq \sin^n \left(\frac{\alpha_1 + \alpha_2 + \dots + \alpha_n}{n}\right)$,

其中 $0 < \alpha_i < \frac{\pi}{2}$ ($i = 1, 2, \dots, n$)；

г) $\frac{1}{a_1^p} + \frac{1}{a_2^p} + \dots + \frac{1}{a_n^p} \geq \frac{n}{\left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^p}$,

其中 $p$ 和 $n$ 为自然数，$a_i > 0$ ($i = 1, 2, \dots, n$)；

д) $(a_1 + b_1) (a_2 + b_2) \dots (a_n + b_n) \geq \left(\sqrt[n]{a_1 a_2 \dots a_n} + \sqrt[n]{b_1 b_2 \dots b_n}\right)^n$,

其中 $a_i > 0, b_i > 0$ ($i = 1, 2, \dots, n$)。

⟦folio 35⟧

---
running_head:
folio:
---

上述证明方法的方便之处在于，它能一下子证明所有这些（以及许多类似的）不等式，也就是说，证明一个定理，所有这些不等式都是它的特例。下面我们就来叙述这个一般定理。

称函数 $f$（定义在数轴上的线段 $[a, b]$ 上）为上凸的（图1），如果对这条线段上任意的 $x_1, x_2$ 有

$$\frac{f(x_1) + f(x_2)}{2} \leqslant f\left(\frac{x_1 + x_2}{2}\right).$$

几何上这意味着：如果用弦连接图像上任意两点，则这条弦的中点位于图像的下方。

函数下凸的性质（图2）也同样定义，区别只在于把不等式 (3) 换成相反的不等式：

$$\frac{f(x_1) + f(x_2)}{2} \geqslant f\left(\frac{x_1 + x_2}{2}\right).$$

例如，你们熟悉的函数 $f(x) = x^2$ 在整个数轴上是下凸的；对它来说不等式 (4) 为

$$\frac{x_1^2 + x_2^2}{2} \geqslant \left(\frac{x_1 + x_2}{2}\right)^2.$$

请验证，它对任意的 $x_1, x_2$ 都成立。

定理。 若函数 $f(x)$（定义在线段 $[a, b]$ 上）是上凸的，则

$$\frac{f(x_1) + \dots + f(x_n)}{n} \leqslant f\left(\frac{x_1 + \dots + x_n}{n}\right).$$

对任意点 $x_1, \dots, x_n$ 成立，这些点位于线段 $[a, b]$ 上。

证明用归纳法进行。注意，$n=2$ 时定理的论断只是重复了我们对凸函数的定义。因此，剩下要对 $n=k+1$ 证明不等式 (5)，假设它对 $n=k$ 已经证明。于是

$$f(x_1) + \dots + f(x_k) + f(x_{k+1}) + (k-1)f\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right) = [f(x_1) + \dots + f(x_k)] + \left[ f(x_{k+1}) + (k-1)f\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right) \right] \leqslant kf\left(\frac{x_1 + \dots + x_k}{k}\right) + kf\left(\frac{x_{k+1}}{k} + \frac{(x_1 + \dots + x_{k+1})(k-1)}{(k+1)k}\right) \leqslant 2kf\left(\frac{1}{2}\left(\frac{x_1 + \dots + x_{k+1}}{k}\right) + \frac{(x_1 + \dots + x_{k+1})(k-1)}{(k+1)k}\right) = 2kf\left(\frac{x_1 + \dots + x_{k+1}}{k+1}\right),$$

由此得到 $n=k+1$ 时所需的不等式。这里我们对 $n=k$ 两次用了不等式 (5)，对 $n=2$ 一次用了不等式 (5)，即用了凸性的定义。

你们当然已经注意到，这个证明与上面算术平均与几何平均定理的证明非常相似。

为了借助这个定理证明不等式 a) — д)，对其中每一个都需要想出这样一个函数，使不等式 (5) 用于该函数时与待证的不等式一致，或经简单变换后得到它。此后只需验证定理的条件是否满足，即证明所找到的函数在相应线段（有限的或无限的）上是凸的，换句话说，

⟦folio 36⟧

只需对 $n=2$ 证明所需的不等式。

而如果证明了函数 $\lg x$ 上凸（这归结为证明不等式 (2)），那么从我们的定理就可作为一个特例得到算术平均与几何平均定理：

$$\lg \left( \frac{x_1 + \ldots + x_n}{n} \right) \leq \frac{\lg x_1 + \ldots + \lg x_n}{n},$$

即

$$\lg \left( \frac{x_1 + \ldots + x_n}{n} \right) \leq \lg \left( x_1 \ldots x_n \right)^{\frac{1}{n}}, \quad \frac{1}{n} \left( x_1 + \ldots + x_n \right) \leq \left( x_1 \ldots x_n \right)^{\frac{1}{n}}.$$

最后，我们列出一份书目，从中可以读到算术平均与几何平均定理的其他证明。

[1] Д. О. 什克利亚尔斯基，Н. Н. 钦佐夫，И. М. 亚格洛姆，《初等数学的精选习题与定理》，第一部分，莫斯科，“科学”出版社，1965。

请注意这本书中给出的三种证明中的第一种（“逆向归纳法”）。

[2] 克列奇马尔，《代数习题集》。莫斯科，“科学”出版社，1968。

[3] Э. 贝肯巴赫和 Р. 贝尔曼，《不等式引论》，莫斯科，“世界”出版社，1965。

[4] Г. Г. 哈代，Д. Е. 李特尔伍德，Г. 波利亚，《不等式》，外国文学出版社，1948。

[5] Э. 贝肯巴赫和 Р. 贝尔曼，《不等式》，莫斯科，“世界”出版社，1965。

习题

1. 把定理用于函数 $y=x^2$，得到什么不等式？试直接证明这个不等式。

2. 由一般定理推出不等式 a)—д)。为此需要证明哪些函数的凸性？

3. 再想出几个凸函数的例子，并写出把定理 1 用于这些函数时得到的不等式。

4. 函数 $f$ 定义在线段 $[a, b]$ 上，并有反函数**) $g$。证明：若 $f$ 上凸，则 $g$ 下凸，反之亦然。

5. 函数 $f(x)$（定义在线段 $[a, b]$ 上）是上凸的。证明：对任意点 $x_1, \ldots, x_n$（位于线段 $[a, b]$ 上）和任意正数 $a_1, \ldots, a_n$，不等式

$$\frac{a_1 f(x_1) + \ldots + a_n f(x_n)}{a_1 + \ldots + a_n} \leq f\left(\frac{(a_1 x_1 + \ldots + a_n x_n)}{a_1 + \ldots + a_n}\right).$$

成立。

（注意，这道题是前面所证定理的推广，当 $a_1=a_2=\ldots=a_n=1$ 时便得到该定理。）

提示。 解这道题可以使用我们在证明定理时所用的同一方法。

*) 可以取以任何大于一的数为底的对数。
**) 见《量子》，第1期，第22页。
