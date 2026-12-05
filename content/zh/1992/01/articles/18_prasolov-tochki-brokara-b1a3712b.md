---
id: 1992-1-prasolov-tochki-brokara-b1a3712b
issue: kvant_1992_1
year: 1992
number: "1"
title: 布洛卡点
authors:
  - Прасолов В. В.
rubric: matematicheskiy-kruzhok
rubric_sub: Математический кружок
page_first: 44
page_last: 45
page_labels: 42-43
lang: zh
source: kvant_digital
extraction: vision
content_sha256: 6483cbaa981d103563a37b496ccd28ee9daeda05c86778c003b68622f329005a
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/01/articles/18_prasolov-tochki-brokara-b1a3712b.md
source_content_sha256: 41d5413f40b06353c5723dea41eb3a02331fa3b37ce7f28cca4d1e60057c2e22
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 42⟧

---
running_head:
folio:
---

布洛卡点

В. 普拉索洛夫

每个三角形都联系着许多值得注意的点：中线的交点、高的交点、外接圆和内切圆的圆心。还有另外一些值得注意的点。我们来讲其中的两个——布洛卡点。

位于三角形 ABC 内部的点 P，如果
$$\angle PAC = \angle PCB = \angle PBA$$
（图1，а），就称为第一布洛卡点。对于第二布洛卡点，应当满足等式 $$\angle QAB = \angle QBC = \angle QCA$$（图1，б）。

在讲这些点的性质之前，我们先证明，对任意三角形，恰好存在一个第一布洛卡点，也恰好存在一个第二布洛卡点。先从第一个点开始。如图2所示，在三角形 ABC 的各边上作与它相似的三角形 $A_1BC, AB_1C$ 和 $ABC_1$。因为 $\angle PCB = \angle C - \angle PCA$，所以等式 $\angle PAC = \angle PCB$ 与 $\angle PAC = \angle C - \angle PCA$ 等价。后一等式可以改写成 $\angle C = \angle PAC + \angle PCA = 180^\circ - \angle APC$。对于位于三角形 ABC 内部的点 P，这个等式等价于它位于三角形 $AB_1C$ 的外接圆上。对其余的角作类似的推理表明，P 是布洛卡点，当且仅当它同时属于三个三角形 $A_1BC, AB_1C$ 和 $ABC_1$ 的外接圆。设 $P_1$ 是三角形 $A_1BC$ 和 $AB_1C$ 的外接圆除点 C 外的交点。那么

$$\angle AP_1B = 360^\circ - AP_1C - \angle CP_1B = \gamma + \beta = 180^\circ - \angle AC_1B,$$

所以点 $P_1$ 也在三角形 $ABC_1$ 的外接圆上，即 $P_1 = P$ 是布洛卡点。把它与所考察的各三角形的所有顶点连接起来。

⟦folio 43⟧

---
running_head:
folio:
---

由同弧所对的圆周角相等可知，所得线段之间的角如图2所示。又因为 $\alpha + \beta + \gamma = 180^\circ$，所以线段 $AA_1, BB_1$ 和 $CC_1$ 通过点 $P$。

题1. 在三角形 $ABC$ 的各边上作与它相似的三角形 $A_1BC, AB_1C$ 和 $ABC_1$，使线段 $AA_1, BB_1$ 和 $CC_1$ 相交于第二布洛卡点。

这样，我们证明了，对任意三角形都存在第一布洛卡点，而且恰好一个。现在可以来讨论布洛卡点的性质了。如果过外接圆的圆心 $O$（三角形 $ABC$ 的）作直线 $AO, BO$ 和 $CO$，那么它们与圆交于点 $A_1B_1$ 和 $C_1$，使得三角形 $A_1B_1C_1$ 与 $ABC$ 全等（它们关于点 $O$ 对称）。布洛卡点具有类似的性质。

题2. а) 设 $P$ 是第一布洛卡点。直线 $AP, BP$ 和 $CP$ 与三角形 $ABC$ 的外接圆交于点 $A_1, B_1$ 和 $C_1$。证明 $\triangle ABC = \triangle B_1C_1A_1$。

б) 对第二布洛卡点叙述并证明类似的命题。

如果从外接圆的圆心 $O$（三角形 $ABC$ 的）向它的各边作垂线 $OA', OB'$ 和 $OC'$，那么点 $A', B'$ 和 $C'$ 是三角形 $ABC$ 各边的中点，所以 $\triangle ABC \sim \triangle A'B'C'$。布洛卡点 $P$ 又具有类似的性质。

题3. 从第一布洛卡点 $P$ 作垂线 $PA', PB'$ 和 $PC'$，垂足在三角形 $ABC$ 的各边上。证明 $\triangle ABC \sim \triangle B'C'A'$。

在某种意义上，有了题2之后题3已经是多余的了。原因在于下面的命题成立。

题4. 直线 $AX, BX$ 和 $CX$ 与三角形 $ABC$ 的外接圆交于点 $A_1, B_1$ 和 $C_1$；$A', B'$ 和 $C'$ 是点 $X$ 在三角形 $ABC$ 各边上的射影。证明 $\triangle A_1B_1C_1 \sim \triangle A'B'C'$。

现在来看角 $\varphi = \angle PAC = \angle PCB = \angle PBA$。它可以用三角形 $ABC$ 的角表示。为此把图2中多余的部分都擦去（见图3），并从点 $A_1$ 作垂线 $A_1K$，垂足在直线 $AC$ 上。于是

$$\text{ctg} \varphi = AK/A_1K = AC/A_1K + CK/A_1K = (ctg \alpha + \text{ctg} \gamma) + \text{ctg} \beta.$$

对第二布洛卡点我们会得到完全相同的表达式。介于 $0^\circ$ 与 $180^\circ$ 之间的角相等，当且仅当它们的余切相等。因此对第二布洛卡点我们会得到同一个角 $\varphi$；它称为布洛卡角。
