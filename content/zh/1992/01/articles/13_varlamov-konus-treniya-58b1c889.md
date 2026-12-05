---
id: 1992-1-varlamov-konus-treniya-58b1c889
issue: kvant_1992_1
year: 1992
number: "1"
title: 摩擦锥
authors:
  - Варламов А. А.
rubric: shkola-v-kvante
page_first: 35
page_last: 37
page_labels: 33-35
lang: zh
source: kvant_digital
extraction: vision
content_sha256: c7994ea6b410473e8da411fc6419e2d3b7ec4a1807a0d60f122aa6b95da5b85e
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/01/articles/13_varlamov-konus-treniya-58b1c889.md
source_content_sha256: 32b7b1cf9664807aedd60591796d06540b881a63bd7095000ef81f140463bf73
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 33⟧

摩擦锥

如果考察物体在倾角可以改变的斜面上的平衡条件，就不难得到（请自己做一做），物体在角 ф 满足下式时开始从斜面上滑下：

$$tg\varphi = \mu,$$

其中 $\mu$ 是物体与斜面间的摩擦系数。你不觉得奇怪吗：这个角与物体的质量无关？

角 $\varphi$ 的同一个表达式也可以用另一种方法得到，

$$F_{\text{тр } \max} = \mu N,$$

物体静止。达到这个值时物体开始运动，此时表面作用于它的是阻碍运动的滑动摩擦力

$$F_{\text{тр } \text{ск}} = F_{\text{тр } \max} = \mu N.$$

法向反作用力和摩擦力都由表面产生——

33

⟦folio 34⟧

---
running_head:
folio:
---

因此可以谈论表面的总反作用力。当物体在外力（当然也包括重力）作用下沿表面运动时（图1），总反作用力为

$$\vec{R} = \vec{N} + \vec{F}_{\text{трск}}.$$

这个力与法线成角 $\varphi$，这个角很容易确定：

$$\text{tg} \varphi = \frac{F_{\text{трск}}}{N} = \mu \Rightarrow \varphi = \text{arctg} \mu.$$

角 $\varphi$ 称为摩擦角。

现在设想让矢量 $\vec{R}$ 绕表面的法线旋转，保持它们之间的角 $\varphi$ 不变。这时矢量描出一个锥面（顶角为 2$\varphi$），称为摩擦锥。它具有如下值得注意的性质：

无论作用在物体上的外力多大，只要它位于摩擦锥之内，物体就保持静止。如果这个力越出摩擦锥的范围，那么无论它多么小，物体都开始运动。

这个断言的正确性不难证明。事实上，设外力 $\vec{F}$（见图1）作用在物体上，其作用线与表面的法线成角 $\alpha$。于是使物体沿表面滑动的力等于 $F \sin \alpha$，而法向反作用力等于 $F \cos \alpha$。这样，使物体保持不动的最大可能静摩擦力是

$$F_{\text{трск}} = \mu N = \mu F \cos \alpha = F \text{tg} \varphi \cos \alpha.$$

只要力 $F$ 位于摩擦锥之内，就有 $\alpha < \varphi$，因而 $F \sin \alpha < F \text{tg} \varphi \cos \alpha$。这时物体静止。但是一旦角 $\alpha$ 大于摩擦角 $\varphi$，最后这个不等式就不再成立。摩擦力已经不能把物体保持在原处，它开始滑动。

回到文章开头留在斜面上的物体，为它作出摩擦锥（图2）。这里的外力是竖直向下的重力 $\vec{mg}$。只要 $\alpha < \varphi$，按上面所说，物体就静止。但一旦角 $\alpha$ 超过角 $\varphi$，就开始运动。因此我们立即得到物体开始从斜面上滑下的条件：

$$\text{tg} \alpha > \mu, \text{ или } \alpha > \text{arctg} \mu.$$

请注意，工程师在计算各种结构时会用到“摩擦锥”的概念。例如，即使设计一张凳子，也应当记住摩擦锥。

设想一张凳子，腿用铰链与座面相连（图3）。当然，实际上没有人会这样做，但这样的连接方式使我们更容易弄清摩擦锥的作用。把这样的凳子放在地板上，使凳腿与地板法线所成的角 $\alpha$ 小于摩擦角 $\varphi$。

⟦folio 35⟧

---
running_head:
folio:
---

在这种情况下，无论怎样给凳子加载，凳腿都不会分开——每条腿作用于地板的力都位于相应的摩擦锥之内。如果使角 α 大于角 φ，那么每条腿作用于地板的力就会越出摩擦锥，凳腿分开，凳子倒下。

真实的凳子，腿不是用铰链而是用胶粘或榫接与座面相连。但是，如果使角 α 超过摩擦角 φ，在凳腿与座面的连接处可能产生很大的应力，凳子就会坏掉。

А. Варламов
