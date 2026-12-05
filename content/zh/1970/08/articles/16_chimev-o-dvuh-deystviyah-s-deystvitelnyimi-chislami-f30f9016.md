---
id: 1970-8-chimev-o-dvuh-deystviyah-s-deystvitelnyimi-chislami-f30f9016
issue: kvant_1970_8
year: 1970
number: "8"
title: 关于实数的两种运算
authors:
  - Чимев К.
rubric: raznoe
page_first: 58
page_last: 59
page_labels: 56-57
tag: S6ZL
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 812d06a7125796fa16455e887b6f1b8ad93040c5c96a6ad09177cb75376372dd
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1970/08/articles/16_chimev-o-dvuh-deystviyah-s-deystvitelnyimi-chislami-f30f9016.md
source_content_sha256: f91ff851b3353e3631ea4af12e4b5f94382f92ba3f8c9bffa16f50a8f28dd9d3
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 56⟧

量 $a \oplus b$，$(a \oplus b) \oplus c$，$b \oplus c$，$a \oplus (b \oplus c)$。由此表可见，等式 (1) 对任意实数 $a, b, c$ 都成立。

这样，我们就可以谈三个实数的“和” $a \oplus b \oplus c$，把它定义为 $a \oplus (b \oplus c)$，或者同样地，定义为 $(a \oplus b) \oplus c$。仔细考察表 1，可得出结论 $a \oplus b \oplus c = \max(a, b, c)$。

“乘法”的结合律，即对任意实数 $a, b, c$ 等式

$$(a \otimes b) \otimes c = a \otimes (b \otimes c)$$

或者同样地，等式 min $(\min(a, b), c) = \min(a, \min(b, c))$ 成立，读者可以用我们验证“加法”结合律的同样方法自行验证。

现在来确立“乘法”对“加法”的分配律：

$$(a \oplus b) \otimes c = (a \otimes c) \oplus (b \otimes c),$$

(2) 它可以写成

$$\min(\max(a, b), c) = \max(\min(a, c), \min(b, c))$$.

为此只需列出表 2，由表可见，等式 (2) 对任意三个实数 $a, b, c$ 确实都成立。

众所周知，对通常的算术运算，加法对乘法的分配律不成立：并非对所有实数都有等式 $(ab) + c = (a + c) \times (b + c)$。但对于我们引入的“加法”和“乘法”运算，这种分配律也成立：

$$(a \otimes b) \oplus c = (a \oplus c) \otimes (b \oplus c).$$

读者只要验证 max $(\min(a, b), c) = \min(\max(a, c), \max(b, c))$ 对任意实数 $a, b, c$ 成立，就会自己确信这一点。

有趣的是，“加法”和“乘法”还具有通常实数算术中所没有的其他性质：

$$a \oplus a = a, a \otimes a = a;$$

$$a \otimes (a \oplus b) = a, a \oplus (a \otimes b) = a.$$

这些关系直接由运算 $\oplus$ 和 $\otimes$ 的定义得出。

⟦folio 57⟧

大家都知道，每个实数 $a$ 都对应着一个相反数，即数 $-a$。我们约定用符号 $a$ 表示 $a$ 的相反数。例如：$\overline{2,5} = -2,5; \overline{-V^2} = \sqrt{2}; \overline{0} = 0$。

有趣的是，“加法”和“乘法”运算与取相反数的运算相联系：

$$\overline{a \oplus b} = \overline{a} \otimes \overline{b}; \overline{a \otimes b} = \overline{a} \oplus \overline{b}$$

(6) （在通常的算术中这样的公式是不对的！）

请读者自己证明这些公式。

最后，请试着自己解下列各题：

1. 验证对 $n \geq 2$ 个任意实数 $a_1, \ldots, a_n$，
   $a_1 \oplus \ldots \oplus a_n = \max(a_1, \ldots, a_n), a_1 \otimes \ldots \otimes a_n = \min(a_1, \ldots, a_n)$。

2. 下列关系是否成立
   $c \otimes (a \oplus b) = (c \otimes a) \oplus (c \otimes b), c \oplus (a \otimes b) = (c \oplus a) \otimes (c \oplus b)?$

3. 证明对任意实数 $a, b, c$ 等式
   $\min [\min(a, c), \min(\max(a, b), c)] = \min(a, c)$ 成立，并用运算 $\oplus$ 和 $\otimes$ 把它写出来。此后怎样能立刻看出它成立？

4. 设 $a, b, c$ 为任意实数。求量
   $\min[a, -\max(\min(a, b), \max(a, c))]$ 的简单表达式。

5. 对任意实数 $a, b, c$，等式
   $(a \oplus b) \otimes (a \oplus b \oplus c) = a \otimes [c \otimes (c \oplus b)]?$ 是否都成立？

6. 能否找到这样的实数 $x$，使
   $\max [\min(a, \max(a, b), x)] = b$？

下面是取自保加利亚杂志《Matematika》竞赛栏目的几道题。

1. 在某个王国里有若干城市，城市之间的距离两两不同。一个晴朗的早晨，从每个城市各飞出一架飞机，飞往离它最近的邻近城市。

一个城市里能否降落多于五架飞机？

2. 证明：若 $a, b, c$ 为三角形的边长，$l_a, l_b, l_c$ 为向它们所作的内角平分线的长，则
   $$\frac{l_a}{a} + \frac{l_b}{b} + \frac{l_c}{c} \leq \frac{p^2}{2S}$$

其中 $p$ 为半周长，$S$ 为三角形的面积；仅当三角形为正三角形时等号成立。

阿·马梅耶夫

3. 证明：若实数 $a$ 是方程
   $2(x^2 + x)\sin 2x + (2x + 2 - x^3)\cos 2x = x^3 + 2x + 2$
的根，则这个数满足不等式 $|a| < 1$。

韦·佩特科夫

4. 设在凸多边形所在的平面上存在一点，具有这样的性质：过这点所作的任何直线都把多边形分成面积相等的两部分。证明这时该多边形是中心对称的。

罗·格罗兹达诺夫

5. 一只苍蝇不停地沿圆柱形罐头盒上底的圆周以恒定速度朝一个方向爬行，罐头盒的高是底面直径 $2r$ 的 4 倍。某一时刻，一只蜘蛛从罐头盒表面上离苍蝇最远的点开始追赶苍蝇，它沿罐头盒表面以恒定速度爬行，速度等于苍蝇的速度（同样不停顿）。求蜘蛛能追上苍蝇的最短路径的长度。

伊·迪莫夫斯基
