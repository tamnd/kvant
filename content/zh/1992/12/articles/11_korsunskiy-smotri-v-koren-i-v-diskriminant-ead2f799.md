---
id: 1992-12-korsunskiy-smotri-v-koren-i-v-diskriminant-ead2f799
issue: kvant_1992_12
year: 1992
number: "12"
title: 看根！也看判别式……
authors:
  - Корсунский Б. М.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 49
page_last: 50
page_labels: 47-48
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 2a1396046d6ad72dfa28ce6d3f16e76d3bc6f7ada7fe52e555fa87ed75650dd3
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/12/articles/11_korsunskiy-smotri-v-koren-i-v-diskriminant-ead2f799.md
source_content_sha256: bd2d43c6772f89c95c4e3e28dc84a00b63150685a0c412844119a5a0cc663429
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 47⟧

---
running_head:
folio:
---

写出两物体的运动方程：
$$x_1 = vt,$$
$$x_2 = -l + \frac{at^2}{2}.$$
相遇时两物体的坐标相等：$x_1 = x_2$，由此对时间 $t$ 得到二次方程
$$\frac{at^2}{2} - vt - l = 0.$$
解之，得
$$t = \frac{v \pm \sqrt{v^2 + 2al}}{a}.$$
显然，按题意解应当只有一个。这里舍去其中一个根很容易：的确，较小的根是负的，而这是不可能的。
于是，答案为：
$$t = \frac{v + \sqrt{v^2 + 2al}}{a}.$$
题 2. 把长为 $l$ 的管子一半浸入水银中，然后从上面封住并取出。管中还留下多长的水银柱？大气压对应的水银柱高度等于 $H$。

由写成如下形式的玻意耳—马略特定律
$$H \frac{l}{2} = (H - h)(l - h),$$
对所求的水银柱长度 $h$ 得到
$$h^2 - (H + l)h + \frac{Hl}{2} = 0,$$
即
$$h = \frac{H + l}{2} \pm \frac{1}{2}\sqrt{H^2 + l^2}.$$
那么这里怎么办？答案显然是唯一的，但是两个中的哪一个？不难看出，两个根都大于零，但其中较大的根大于 $l$，这当然与题设矛盾。
因此最后得到
$$h = \frac{H + l}{2} - \frac{1}{2}\sqrt{H^2 + l^2}.$$
题 3. 会聚透镜的焦距等于 $F$。物体与它的实像之间的距离最小可能是多少？

⟦folio 48⟧

---
running_head:
folio:
---

设物体到透镜的距离为 $d$，物体与其像之间的距离为 $x$，写出透镜公式：

$$\frac{1}{d} + \frac{1}{x-d} = \frac{1}{F},$$

即

$$d^2 - dx + Fx = 0.$$

对 $d$ 解这个方程，得判别式等于

$$D = x(x-4F).$$

由于 $x > 0$，只有当 $x \geqslant 4F$ 时才可能有解。由此求得

$$x_{\min} = 4F.$$

题 4. 在深为 $H$ 的圆柱形坑的底部中心引爆手榴弹。为使速度不超过 $v_0$ 的碎片飞不出坑外，这个坑的直径最小应为多少？

考虑“临界”碎片（图 1），写出它的运动方程在水平和竖直方向上的投影：

$$v_0 \cos \alpha \cdot t = \frac{d}{2},$$

$$v_0 \sin \alpha \cdot t - \frac{gt^2}{2} = H,$$

其中 $d$ 是坑的直径。由此得到方程

$$tg^2 \alpha - \frac{4v_0^2}{gd} tg \alpha + \left(\frac{8Hv_0^2}{gd^2} + 1\right) = 0.$$

如果这个方程无解，即判别式为负，题目的条件就得到满足：

$$\left(\frac{4v_0^2}{gd}\right)^2 - 4\left(\frac{8Hv_0^2}{gd^2} + 1\right) \leqslant 0,$$

即

$$d^2 \geqslant \frac{4v_0^2}{g^2}\left(v_0^2 - 2gH\right).$$

这意味着，如果 $v_0^2 \leqslant 2gH$，则直径 $d$ 可以是任意的（即使是竖直向上飞的碎片，也飞不到地面），而如果 $v_0^2 > 2gH$，则

$$d \geqslant \frac{2v_0}{g} \sqrt{v_0^2 - 2gH},$$

并且

$$d_{\min} = \frac{2v_0}{g} \sqrt{v_0^2 - 2gH}.$$

题 5. 长为 $L$ 的试管充满压强为 $p_0$ 的氢气，用轻的可动活塞封住，并浸入盛水银的容器中，深度为 $H$（图 2）。在新的条件下氢气柱的高度 $(x)$ 是多少？水银的密度为 $\rho$，大气压为 $p_a$。

写出活塞的平衡方程——

$$p_a + \rho g(H-x) = p$$

和玻意耳—马略特定律——

$$p_0 L = px,$$

其中 $p$ 是氢气的新压强，

（完，见第69页）
