---
id: 1992-6-miheev-fizika-i-gitara-e46483a6
issue: kvant_1992_6
year: 1992
number: "6"
title: 物理与吉他
authors:
  - Михеев П. М.
rubric: laboratoriya-kvanta
rubric_sub: Лаборатория «Кванта»
page_first: 50
page_last: 52
page_labels: 48-50
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 1d68ba7e4211bd306d11a3c04273dc05f580d13e4ab577b97b065607cd7ca034
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/06/articles/13_miheev-fizika-i-gitara-e46483a6.md
source_content_sha256: eb5650b284a6a0a451c0566b3cda9007a04344689ac0909f093be9d30fc603d0
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 48⟧

---
running_head:
folio:
---

物理与吉他

П. 米赫耶夫

先说明一点：我这个人没有好的乐感，却喜欢弹弹吉他。每次开始弹奏之前，我都会碰到一个对我来说很难解决的问题——怎样给乐器调音？正是这个问题促使我拿起笔，坐到了书桌前。结果怎么样呢？物理帮了忙！原来只需把数代入某个公式（稍后我们会得到它），把吉他的弦钮转上必要的圈数，吉他就调好了。可以欣赏音乐了。现在言归正传——来推导这个神奇的公式。

首先确定弦振动的圆频率。我们考察只含半个波长的振动（图1），这种振动起主要作用。显然，振动频率取决于弦的张力 $F$、长度 $L$ 和质量 $m$。用量纲方法，得到公式

$$\omega = A \sqrt{\frac{F}{Lm}},$$

其中 $A$ 是某个无量纲系数（请自己验证，只有 $F$、$L$ 和 $m$ 的这种组合才具有正确的量纲）。问题的精确解给出的结果是

$$\omega = \pi \sqrt{\frac{F}{Lm}}.$$

下面求出力的大小。弦被拉紧时发生形变，被拉长。因此产生弹力，它等于

$$F = ES \frac{\Delta x}{L},$$

其中 $\Delta x$ 是弦的伸长量，$E$ 是该材料的杨氏模量，$S$ 是弦的横截面积。考虑到 $m = \rho V = \rho SL$，对频率得到

$$\omega = \pi \sqrt{\frac{E \Delta x}{\rho L^3}}.$$

立即指出一个重要的限制。取 $m = \rho SL$，我们就把讨论限制在实心均匀的弦上，即第1弦和第2弦。其余的弦有额外的缠绕层以增加质量。

现在来考察拉紧弦的过程。弦缠绕在直径为 $d$ 的小轴上。与小轴同轴装有一个齿轮，我们可以借助弦钮和机械传动来转动它（图2）。设 $N$ 为拉紧弦时小轴转过的圈数

图1.

⟦folio 49⟧

---
running_head:
folio:
---

。于是 $\Delta x = N\pi d$。实验验证，小轴转一圈，弦钮需转 $\alpha = 30$ 圈。于是，要使小轴转 $N$ 圈，弦钮应转 $n = N\alpha$ 次。因此 $\Delta x = n\pi d/\alpha$。把这个表达式代入圆频率的公式，得到

$$\omega = \pi \sqrt{\frac{\pi Edn}{\rho L^3 \alpha}}.$$

由于振动的通常频率 $v$ 与圆频率 $\omega$ 的关系为 $v = \omega/(2\pi)$，所以

$$v = \frac{1}{2} \sqrt{\frac{\pi End}{\rho L^3 \alpha}}.$$

最后，把弦钮的圈数表示出来：

$$n = \frac{4\rho L^3 \alpha v^2}{\pi Ed} = Bv^2,$$

其中 $B = 4\rho L^3 \alpha/(\pi Ed)$。

来算一算常数 $B$ 等于多少。代入 $\alpha = 30$，$\rho = 7800$ 千克/$m^3$，$L = 0,7$ 米（对第一弦），$d = 5 \cdot 10^{-3}$ 米，$E = 2 \cdot 10^{11}$ 帕，得 $B = 1 \cdot 10^{-4}$ 赫$^{-2}$。这样，知道了声音的频率，就能确定弦钮需要转多少圈才能把弦调到所需的音高。可以着手调吉他了。

第一弦应调到第一八度的“mi”音，从物理角度看就是频率 $v \approx 300$ 赫。得到 $n_1 = 10$ 圈。第二弦是小字组的“si”音（$\approx 247$ 赫）。于是 $n_2 = 6,2$ 圈。

但这样只能调前两根弦。其余的弦怎么办？这时物理又能帮忙。

在振动和波的理论中，你们可能听说过“拍”这个词。对不记得的人，我稍作解释。如果有两个频率相近的振动，并且它们叠加在一起，就会得到一幅很有意思的图景。设

$$x_1 = A \cos \omega_1 t \quad \text{и} \quad x_2 = A \cos \omega_2 t$$

是两个振幅相等、初相为零的简谐振动。把这两个振动相加，得到新的振动：

$$x = 2A \cos \frac{\omega_1 - \omega_2}{2} t \cos \frac{\omega_1 + \omega_2}{2} t,$$

或

$$x = A_0 \cos \omega_{cp} t,$$

其中 $A_0 = 2A \cos \frac{\omega_1 - \omega_2}{2} t$。

由于 $\omega_1 \approx \omega_2$，$\Delta \omega = \omega_1 - \omega_2$ 很小，所以 $A_0$ 随时间变化很慢。这种振动的图像见图3。

如果这些振动是声振动，我们就会听到声音的增强和减弱。这帮助我们调其余的弦。空弦的第二弦应与按在第四品上的第三弦同音。同时拨动两根弦，当它们的频率非常接近时，我们会听到拍音。调得好时，可以测出相继两次声音减弱之间的时间。设这个时间为 $T$。那么弦调音的误差

$$\varepsilon = \frac{\Delta v}{v_0} = \frac{1}{Tv_0},$$

其中 $v_0$ 是标准音的频率。可见当 $T \rightarrow \infty$ 时，误差变得任意

⟦folio 50⟧

---
running_head:
folio:
---

小。拍的周期越长，调得越准。
用这种方法可以调好所有的弦。还剩一个很小的细节。显然，弦不能拉得太紧——它会断。那么最多能拉到多长？假设弦是用普通钢制成的。这种材料的抗拉强度极限为 $\sigma_{\pi\eta} = 5 \cdot 10^8$ 帕。由于

$$\sigma_{\pi\eta} = E \frac{\Delta x_{\pi\eta}}{L},$$

所以

$$\Delta x_{\pi\eta} = \frac{\sigma_{\pi\eta} L}{E} = 2 \text{ mm},$$

即可以转4圈，得到最大频率 $v \approx 200$ 赫。但是由于弦是用特殊合金制成的，实际弦的强度极限更高。可以通过实验求得，把弦一直拉到它断为止。计算结果很容易用公式检验

$$\sigma_{\pi\eta} = \frac{\pi d E n}{L \alpha}.$$

拉断了几根弦之后，我得到 $\sigma_{\pi\eta} = 5 \cdot 10^9$ 帕，比普通钢弦的情形高出一个数量级。

可见，从普通的吉他中不仅能提取出音乐，还能提取出许多有趣的物理事实。这个题目还没有结束。最有意思的部分还在后面——研究吉他琴身的声学性质。也许在这里物理也能帮上忙？说不定还能指出音乐性能更好的吉他形状。
