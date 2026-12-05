---
id: 1992-12-kushnir-o-dvuh-formulah-eylera-66bda36c
issue: kvant_1992_12
year: 1992
number: "12"
title: 关于欧拉的两个公式
authors:
  - Кушнир И. А.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 45
page_last: 48
page_labels: 43-46
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 1623b4051dcf73437a278b6f4d781eb14c9ab2d520dd7f6861dd65f8837ffa15
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/12/articles/10_kushnir-o-dvuh-formulah-eylera-66bda36c.md
source_content_sha256: e96b6584b2aa0020bd4d10f47e6bb85b958b01748d13a2018a56f4d257e564df
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 43⟧

---
running_head:
folio:
---

关于欧拉的两个公式
И. 库什尼尔

多边形的顶点不会比三角形更少，所以在某种意义上，三角形是最简单的多边形。然而三角形似乎是取之不尽的：无论从哪一面去看，总能发现一些有用的性质。这里要谈的欧拉公式，描述了与这个几何图形有关的丰富性质中的另外两条。

设 $X$ 为平面上任意一点，$X_a, X_b, X_c$ 为它在边 $BC, AC, AB$ 上的射影，这些边属于三角形 $ABC$。三角形 $X_aX_bX_c$ 称为垂足三角形。

欧拉第一公式给出面积 $S$（三角形 $ABC$ 的面积）与垂足三角形的面积 $S_X$ 之间的联系：

$$S_X = \frac{1}{4} S \left| 1 - \frac{OX^2}{R^2} \right|$$

（这里 $O$ 和 $R$ 是三角形 $ABC$ 外接圆的圆心和半径）。

为了证明这个公式，我们需要两个引理。

引理 1. 如果把线段 $AX, BX$ 和 $CX$ 延长，与三角形 $ABC$ 的外接圆相交，所得的三角形 $A'B'C'$ 与垂足三角形相似。

练习 1. 设点 $X$ 平行于三角形 $ABC$ 的一条边移动。垂足三角形与三角形 $ABC$ 和 $A'B'C'$ 的相互位置怎样变化？

证明. 先设 $X$ 在这个三角形内部（图 1）。点 $X, X_b, A$ 和 $X_c$ 在同一个圆上，因

⟦folio 44⟧

---
running_head:
folio:
---

为它们构成两个公共斜边的直角三角形。所以角 $XX_bX_c$ 和 $XAX_c$ 相等，因为它们是对着同一段弧的圆周角。同样，点 $X, X_b, C$ 和 $X_a$ 在同一个圆上，角 $X_aX_bX_c$ 和 $X_aCX$ 相等。而角 $A'B'B$ 等于角 $A'AB$，因为它对着 $\Delta ABC$ 外接圆的同一段弧，角 $BB'C'$ 由于同样的原因等于角 $BCC'$。所以 $\angle A'B'C' = \angle X_aX_bX_c$。同样可证角 $X_bX_aX_c$ 和 $B'A'C'$ 相等。于是三角形 $X_aX_bX_c$ 和 $A'B'C'$ 由两角相等而相似。

同样的推理可以使我们确信，当点 $X$ 在三角形 $ABC$ 的边上（图 2）以及当点 $X$ 在三角形 $ABC$ 外但在其外接圆内（图 3）时，引理 1 也成立。

练习 2. 请自行完成这些情形的证明。

现在设点 $X$ 在三角形 $ABC$ 的外接圆外（图 4）。点 $X, X_a, C, X_b$ 在同一个圆上；所以 $\angle XX_bX_a = \angle XCX_a$。另一方面，点 $X, X_c, X_b$, А 也在同一个圆上，所以 $\angle XAB = \angle XX_bX_c$。但 $\angle XAB = \angle A'CB$，由此 $\angle A'B'C' = \angle A'CC' = \angle A'CB - \angle C'CB = \angle XX_bX_c - \angle XX_bX_a = \angle X_aX_bX_c$。

还需证明三角形 $A'B'C'$ 与垂足三角形的另外任意两个角相等。我们来证明 $\angle X_bX_aX_c = \angle C'A'B'$。

直角 $XX_aC$ 等于三个角 $-XX_aX_b, X_bX_aX_c$ 和 $X_cX_aC$ 之和：
$$\pi/2 = \angle XX_aX_b + \angle X_bX_aX_c + \angle X_cX_aC. \quad (*)$$

由过点 $X, X_a, C$ 和 $X_b$ 的圆可知，$\angle XX_aX_b = \angle XCX_b$。另一方面，由过点 $X, X_a, B$ 和 $X_c$ 的圆有 $\angle X_cX_aB = \angle X_cX_B$，而由直角三角形 $XX_cB$ 有 $\angle X_cX_B = \pi/2 - \angle B'BX_c$。但 $\angle B'BX_c = \angle B'BA = \angle B'CA = \angle B'CC' + \angle C'CA = \angle B'CC' + \angle XCX_b$。代入公式 (*)，得到
$$\pi/2 = \angle XCX_b + \angle X_bX_aX_c + \pi/2 - \angle B'CC' - \angle XCX_b,$$
由此
$$\angle X_bX_aX_c = \angle B'CC',$$
而
$$\angle B'CC' = \angle C'A'B'.$$

这样，在这种情形下引理 1 也成立。

引理 2. 三角形 $BXC$ 和 $B'XC'$ 相似。

证明. 设 $X$ 在三角形 $ABC$ 内部（图 1）。这时角 $C'CB$ 和 $C'B'B$ 相等，因为它们是对着同一段弧的圆周角；同样，角 $B'C'C$ 和 $B'BC$ 相等。

如果 $X$ 在三角形 $ABC$ 外，这两个三角形由两条割线构成，因此相似（为什么？）。

现在终于可以证明欧拉第一公式了。

⟦folio 45⟧

---
running_head:
folio:
---

$R_X$ 为三角形 $X_aX_bX_c$ 外接圆的半径。用边长和外接圆半径表示三角形 $ABC$ 和垂足三角形的面积，得到：

$$\frac{S_X}{S} = \frac{R}{R_X} \cdot \frac{X_bX_c \cdot X_aX_c \cdot X_aX_b}{BC \cdot AC \cdot AB}.$$

由引理 1，三角形 $A'B'C'$ 和 $X_aX_bX_c$ 相似，所以

$$R:R_X = B'C' : X_bX_c$$

并且

$$\frac{S_X}{S} = \frac{B'C' \cdot X_aX_b \cdot X_aX_c}{BC \cdot AC \cdot AB}.$$

由过点 $X_a$, $X$, $X_b$, $C$ 的圆，有

$$X_aX_b = CX \sin \angle X_bCX_a = CX \frac{AB}{2R}.$$

同样

$$X_aX_c = BX \sin \angle X_aBX_c = BX \frac{AC}{2R}$$

代入面积之比的公式，得

$$\frac{S_X}{S} = \frac{1}{4R^2} \cdot \frac{B'C'}{BC} \cdot BX \cdot CX.$$

由引理 2，$B'C' : BC = B'X : CX$，所以

$$\frac{S_X}{S} = \frac{1}{4R^2} B'X \cdot BX.$$

但

$$B'X \cdot BX = |R - OX| \cdot (R + OX) = |R^2 - OX^2|$$

（请证明这一点！）。因此，

$$S_X = \frac{S}{4} \left| 1 - \frac{OX^2}{R^2} \right|.$$

这样，我们就证明了欧拉第一公式。

练习 3. 证明：如果点 $X$ 在三角形 $ABC$ 的外接圆内，则成立不等式：

a) $S_X \leq S/4$,

b) $\frac{d_bd_c}{bc} + \frac{d_a d_c}{ac} + \frac{d_a d_b}{ab} \leq \frac{1}{4}$,

其中 $a, b, c$ 是边 $BC, AC, AB$ 的长度（这些边属于三角形 $ABC$），$d_a, d_b, d_c$ 是 $X$ 到这些边的相应距离。

由这个公式还可推出，如果点 $X$ 在三角形 $ABC$ 的外接圆上，则点 $X_a$, $X_b$ 和 $X_c$ 在同一条直线上（西姆松线）。确实，这时 $OX = R$，即 $S_X = 0$。

现在来证明欧拉第二公式，它联系着三角形的内切圆半径与外接圆半径。设 $J$ 为三角形 $ABC$ 内切圆的圆心，$r$ 为其半径；$O$ 和 $R$ 同前，是其外接圆的圆心和半径。则

图 4.

图 5.

⟦folio 46⟧

---
running_head:
folio:
---

$$OJ^2 = R^2 - 2Rr.$$
引理. 设内切圆分别与三角形 ABC 的边 BC, AC 和 AB 相切于点 $K_a, K_b, K_c$（图 5）。则三角形 $K_aK_bK_c$ 的面积与三角形 ABC 的面积之比为 $r:2R$。

事实上，对面积 $S_J$（三角形 $K_aK_bK_c$ 的面积）有：

$$S_J = \frac{1}{2} r^2 (\sin BAC + \sin ABC) + \sin ACB) = \frac{r^2}{4R} (a + b + c).$$

考虑到 $S = r(a + b + c)/2$，得到所求的比：

$$\frac{S_J}{S} = \frac{2r^2(a + b + c)}{4R(a + b + c)} = \frac{r}{2R}.$$

现在来证明欧拉第二公式。为此写出点 X 与点 J 重合时的欧拉第一公式：

$$S_J = \frac{S}{4} \left(1 - \frac{OJ^2}{R^2}\right).$$

由刚才证明的引理有

$$S_J = \frac{Sr}{2R},$$

所以

$$\frac{r}{R} = \frac{1}{2R^2} (R^2 - OJ^2)$$

（开头见第37页）

“是所有数里最简单的，”猫说，又开始舔洗身子，“它们就叫‘自然数’。不过，其中也有真正简单的……”

爱丽丝正想问，什么是“真正简单的数”，可这时“不完全是黛娜”出人意料地激动起来，宣布：

“自然数我只是随便说说！每一个都各有各的美妙！”

接着，猫随着舔洗的动作，慢慢地数了起来：

“一，二，三，四，五，六，七，八，九……”

“够了！”爱丽丝大声叫道，她猜到自己又面临无穷的威胁了。因为“不完全是黛娜”仍然头朝下坐着，爱丽丝重复了她的第二个问题：

“你为什么头朝下？”

爱丽丝从来不会忘记，自己还有哪些问题没有得到回答！……

$$OJ^2 = R^2 - 2Rr.$$
练习 4. 证明 $R \geq 2r$。

有趣的是，对四面体成立一个类似于欧拉第二公式的公式：

$$OJ^2 = R^2 - 2R_0r_0,$$

其中 $O$ 是外接球的球心，$R$ 是其半径，$J_0$ 是某一面的内切圆的圆心，$r_0$ 是其半径，$R_0$ 是这一面的外接圆的半径。

练习 5. 证明四面体的欧拉第二公式。

6. 三角形 ABC 的内切圆与它的中位线相切。已知外接圆的圆心在内切圆上，求角 BAC。

7. 已知 $R, r, a$，作三角形。

8. 三角形的各边成等比数列 $b > a > c$。证明：从与大小居中的那条边相对的顶点到……的距离，是内切圆直径与外接圆半径的比例中项。

9. 证明：如果 $h$ 和 $l$ 是从三角形 ABC 的顶点 A 引出的高和角平分线，则 $h/l \geq \sqrt{2r/R}$。

10. 证明 $S_X \leq (S_a + S_b + S_c)/3$，其中 $S_a, S_b, S_c$ 是三角形 $AX_bX_c, BX_aX_c, CX_bX_c$ 的面积。

11. 在直角三角形 ABC 中，点 X 是三角形 $X_aX_bX_c$ 的重心。证明 $S_X = 2S/9$。
