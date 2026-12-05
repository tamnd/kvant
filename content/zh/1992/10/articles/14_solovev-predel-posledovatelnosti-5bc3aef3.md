---
id: 1992-10-solovev-predel-posledovatelnosti-5bc3aef3
issue: kvant_1992_10
year: 1992
number: "10"
title: 数列的极限
authors:
  - Соловьёв Ю. П.
rubric: shkola-v-kvante
rubric_sub: Школа в «Кванте»
page_first: 45
page_last: 51
page_labels: 43-49
lang: zh
source: kvant_digital
extraction: vision
content_sha256: efeb32cbba01dfafe0ceb52f9f7486c2bb67588883674a843cbea98a2cafdeee
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1992/10/articles/14_solovev-predel-posledovatelnosti-5bc3aef3.md
source_content_sha256: 7174b3676fdd66ddbf24027a4671ddf4479367098a9e12550109c88e2e289d40
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 43⟧

---
running_head:
folio:
---

数列的极限
物理数学科学博士
Ю. 索洛维约夫

基本概念和命题

设每个自然数 $n$ 对应某个实数 $a_n$。数 $\{a_n\}$ 的全体，其中 $n=1,2,...$，称为数列，或简称为序列；每个数 $a_n$ 称为这个数列的元素或项，而 $n$ 是它的序号。

数列是函数的特殊情形，即数列是定义在自然数集上、取值于实数集的函数。

如何给出一个数列？最自然的是解析法，它明确指出要对数 $n$ 进行哪些运算，才能得到数列的通项 $a_n=f(n)$。

例
1. 数列
$$1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4},...$$

的通项为 $a_n=\frac{1}{n}$。

2. 数列
$$1, -1, 1, -1, 1, -1, ...$$

由等式 $a_n=(-1)^{n+1}$ 或 $a_n=\sin \frac{(2n-1)\pi}{2}$ 给出。

另一种常用的给出数列的方法是递推法。它指出要对已经算出的数列各项进行哪些运算

⟦folio 44⟧

---
running_head:
folio:
---

才能得到下一项 $a_{n+1}$；此外还必须给出（视相依关系的性质而定）最初的几项，即所谓初始数据。

例
1. 等差数列由递推关系
$$a_{n+1} = a_n + d, n = 1, 2, 3, \dots$$
及初始数据 $a_1 = a$ 确定。
这个数列的形式是
$$a, a + d, a + 2d, \dots, a + (n-1)d, \dots$$
2. 斐波那契数列由条件
$$a_{n+1} = a_n + a_{n+1}, n = 1, 2, \dots$$
及初始数据 $a_1 = 1, a_2 = 1$ 确定。
这个数列的形式是
$$1, 1, 2, 3, 5, 8, 13, 21, 34, \dots$$
这个数列也可以用解析形式得到：
$$a_n = \frac{1}{\sqrt{5}} \left\{ \left( \frac{1+\sqrt{5}}{2} \right)^n - \left( \frac{1-\sqrt{5}}{2} \right)^n \right\},$$
$$n = 1, 2, \dots$$
数列 $\{a_n\}$ 称为
a) 有上界的，如果它的所有项都小于同一个数 $M: a_n < M, n = 1, 2, 3, \dots$
b) 有界的，如果它既有上界又有下界：
$$m < a_n < M, n = 1, 2, 3, \dots$$
现在来叙述我们的基本定义。
数 a 称为数列 $\{a_n\}$ 的极限，如果对任意 $\varepsilon > 0$ 都可以指出这样的数 $N$，使得对所有的序号 $n \geq N$ 不等式
$$|a_n - a| < \varepsilon.$$
成立。
这时记作
$$\lim_{n \to \infty} a_n = a$$ 或
$$a_n \longrightarrow a.$$
有极限的数列称为收敛的。
现在引入以无穷大为极限的数列。这样的数列称为无穷大量，定义如下：
数列 $\{a_n\}$ 称为无穷大量，如果对任意的数 $\varepsilon$ 都能找到这样的序号 $N$，使得对所有 $n \geq N$ 不等式 $|a_n| > \varepsilon$ 成立。
如果数列满足 $a_n > \varepsilon$，就记 $\lim_{n \to \infty} a_n = +\infty$；如果满足 $a_n > -\varepsilon$，就采用记号 $\lim_{n \to \infty} a_n = -\infty$。在所有情形下都说数列 $\{a_n\}$ 有无穷极限，等于 $+\infty$ 或 $-\infty$。
实际计算极限所依据的是下面四个定理。
定理 1. 如果数列 $\{a_n\}$ 和 $\{b_n\}$ 有极限：
$$\lim_{n \to \infty} a_n = a, \lim_{n \to \infty} b_n = b,$$ 那么数列 $\{a_n + b_n\}$ 也有极限
$$\lim_{n \to \infty} (a_n + b_n) = a + b.$$
定理 2. 在同样的假设下，数列 $\{a_n - b_n\}$ 有极限
$$\lim_{n \to \infty} (a_n - b_n) = a - b.$$
定理 3. 在同样的假设下，数列 $\{a_n b_n\}$ 有极限
$$\lim_{n \to \infty} a_n b_n = ab.$$
定理 4. 在同样的假设并附加条件 $b \neq 0$ 下，数列 $\{a_n / b_n\}$ 有极限
$$\lim_{n \to \infty} \frac{a_n}{b_n} = \frac{a}{b}.$$
定理 1 常常简述为：“和的极限等于极限的和”，并写成
$$\lim_{n \to \infty} (a_n + b_n) = \lim_{n \to \infty} a_n + \lim_{n \to \infty} b_n,$$
其中定理的条件是默认的。对定理 2—4 也可作类似的说明。

⟦folio 45⟧

---
running_head:
folio:
---

四个定理的证明大体相似，所以我们只证明定理 1。

证明. 已知当 $n$ 充分大时，偏差 $|a_n - a|$ 和 $|b_n - b|$ 可以任意小。要证明偏差

$$|(a_n + b_n) - (a + b)|.$$

也有同样的性质。

由绝对值的性质有：

$$|(a_n + b_n) - (a + b)| = |(a_n - a) + (b_n - b)| \leqslant |a_n - a| + |b_n - b|$$

设给定某个数 $\varepsilon > 0$。那么可以选出这样的 $N_1$，使得当 $n > N_1$ 时

$$|a_n - a| < \frac{\varepsilon}{2},$$

并选出这样的 $N_2$，使得当 $n > N_2$ 时

$$|b_n - b| < \frac{\varepsilon}{2}.$$

这时，以 $N$ 记数 $N_1$ 和 $N_2$ 中较大的一个，当 $n > N$ 时就有

$$|(a_n + b_n) - (a + b)| \leqslant |a_n - a| + |b_n - b| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon,$$

这就是所要证明的。

现在引入下面的定义。数列 $\{a_n\}$ 称为不减的（不增的），如果对每个 $n = 1, 2, \dots$ 不等式 $a_n \leqslant a_{n+1}$（相应地，不等式 $a_n \geqslant a_{n+1}$）成立。不增数列和不减数列称为单调的。如果所说的不等式都是严格的，则数列称为递增的（递减的）。例如，数列 $\left\{\frac{1}{n^2}\right\}$ 递减，数列 $\{n\}$ 递增，而数列 $\left\{\sin \frac{\pi n}{2}\right\}$ 不是单调的。

在极限理论中，实数的下面这条性质非常重要，通常把它当作公理。

波尔查诺—魏尔斯特拉斯公理. 每个不减（不增）数列都有极限——如果它有上界（下界），则极限是有限的；如果它无上界（相应地无下界），则极限是无穷的，等于 $+\infty$ ($-\infty$)。

在数学分析教程中证明，波尔查诺—魏尔斯特拉斯公理与下列每一个命题等价：

如果在数轴上作出无穷的线段序列，使每一条线段都包含在前一条之内，那么所有线段至少有一个公共点；

每个实数都可以写成无限（循环或不循环）小数，并且每个这样的小数都对应某个实数。

如果把其中一个命题取作公理，那么另一个命题和波尔查诺—魏尔斯特拉斯公理就成为可以证明的定理。

定理 5. 从任何含有无穷多个数的数列中，都可以选出另一个数列，它趋于某个有限或无穷的极限。

证明. 如果在已给的数列 $\{a_n\}$ 中只有有限个数不超过 $a_1$，那么其中必有无穷多个数大于 $a_1$。为了处理确定的情形，我们假定在我们的数列中含有无穷多个大于 $a_1$ 的数。设其中之一为 $a_{r_1}$。可以断言，在它后面的数中有数 $a_{r_2} > a_{r_1}$，在 $a_{r_2}$ 后面的数中有数 $a_{r_3} > a_{r_2}$，等等。如果这样无限地选下去，那么从已给数列中就分出一个数列，由波尔查诺—魏尔斯特拉斯公理，它有有限或无穷的极限。

⟦folio 46⟧

---
running_head:
folio:
---

否则会遇到某个数 $a_{r_i}$，它不超过后面任何一个数；这样就分出一条有限的数链

$$a_1 < a_{r_1} < a_{r_2} < \dots < a_{r_i}.$$

在 $a_{r_i}$ 后面的数中，按假设又有无穷多个大于 $a_1$ 的数，但它们不超过 $a_{r_i}$。从其中某一个，比如 $a_{s_1}$ 开始，仿照前面作出递增数列，它和第一个一样，或者无限地继续下去（这时定理得证），或者终止于某个数 $a_{s_j}$，它不超过后面任何一个数，但它本身不大于 $a_{r_i}$。这样就得到新的有限数链

$$a_1 < a_{s_1} < a_{s_2} < \dots < a_{s_j}, a_{r_i} \geq a_{s_j}.$$

照同样的方式继续下去，我们得到一系列数链

$$a_1 < a_{r_1} < a_{r_2} < \dots < a_{r_i}, a_1 < a_{s_1} < a_{s_2} < \dots < a_{s_j}, a_1 < a_{t_1} < a_{t_2} < \dots < a_{t_k},$$

......

这时我们或者得到有无穷多个递增项的数列（定理得证），或者得到由无穷多个不增项组成的数列

$$a_{r_i} \geq a_{s_j} \geq a_{t_k} \geq \dots,$$

由波尔查诺—魏尔斯特拉斯公理，它有有限的极限，因为它的所有项都大于 $a_1$。

定理 6. 设 $\{a_n\}$ 和 $\{b_n\}$ 是两个数列，具有下列性质：

1) 如果从 $\{a_n\}$ 中选出子数列 $\{a_{r_i}\}$，它趋于极限 $a$，那么子数列 $\{b_{r_i}\}$ 趋于某个极限 $b$；

2) 极限 а 的不同值对应极限 $b$ 的不同值。

那么，如果 $\{b_n\}$ 有确定的极限，则 $u \{a_n\}$ 也有确定的极限。

证明. 用反证法。事实上，如果数列 $\{a_n\}$ 没有确定的极限，那么我们可以从中分出有不同极限 $a$ 的子数列，而这些极限对应于 $\{b_n\}$ 的极限有确定值这一事实。

定理 7. 如果 $\{a_n\}$ 是某个数列，$u \{b_n\}$ 是无穷递增的无界数列，则

$$\lim_{n \to \infty} \frac{a_n}{b_n} = \lim_{n \to \infty} \frac{a_n - a_{n-1}}{b_n - b_{n-1}},$$

(1)

假定第二个极限存在。

证明. 以 $l$ 记等式 (1) 右边的极限。于是可以找到这样的数 $N$，使得当 $n > N$ 时总有

$$\left| \frac{a_n - a_{n-1}}{b_n - b_{n-1}} - l \right| < \frac{\varepsilon}{2}.$$

换句话说，所有分数

$$\frac{a_{N+1} - a_N}{b_{N+1} - b_N}, \frac{a_{N+2} - a_{N+1}}{b_{N+2} - b_{N+1}}, \dots, \frac{a_n - a_{n-1}}{b_n - b_{n-1}}$$

都介于 $l - \frac{\varepsilon}{2}$ 和 $l + \frac{\varepsilon}{2}$ 之间。同时，由于所有的值都是正的，我们有

$$\left| \frac{a_n - a_N}{b_n - b_N} - l \right| < \frac{\varepsilon}{2}.$$

取 $N$ 足够大，使得不仅最后一个不等式成立，而且不等式 $b_N > 0$ 也成立，这总是可能的，因为按条件 $\{b_n\}$ 无穷递增。同样地，对固定的 $N$ 可以选取 $n$，使得数 $\frac{\varepsilon}{2} b_n$ 超过数 $a_N - lb_N$ 的绝对值，并且随着 $n$ 增大始终大于后一个数。现在注意到

⟦folio 47⟧

---
running_head:
folio:
---

$$\frac{a_n}{b_n} - l = \frac{a_N - lb_N}{b_n} + \left(1 - \frac{b_N}{b_n}\right) \left(\frac{a_n - a_N}{b_n - b_N} - l\right),$$

直接得出

$$\left| \frac{a_n}{b_n} - l \right| < \varepsilon,$$ 即 $$\lim \frac{a_n}{b_n} = l.$$

推论 1. 如果某个数列趋于有限的极限，那么它的前 n 项的算术平均和几何平均也趋于同一个极限。

事实上，根据最后一个定理我们有
$$\lim_{n \to \infty} \frac{a_1 + a_2 + \dots + a_n}{n} = \lim_{n \to \infty} a_n,$$
(2)
假定右边的极限存在。

下面我们将看到（下一节的例 $3^\circ$），
$$\lim_{n \to \infty} (\log_b a_n) = \log_b \lim_{n \to \infty} a_n).$$

认为这已得到证明，并在前一等式中把 $a_n$ 换成 $\log_b a_n$，得到
$$\lim_{n \to \infty} (\log_b \sqrt[n]{a_1 a_2 \dots a_n}) = \lim_{n \to \infty} (\log_b a_n),$$
由此
$$\lim_{n \to \infty} \sqrt[n]{a_1 a_2 \dots a_n} = \lim_{n \to \infty} a_n,$$
(3)
假定等式右边的极限存在。

推论 2. 如果在某个数列 $\{a_n\}$ 中，比值 $\frac{a_n}{a_{n-1}}$ 趋于某个有限的极限，那么 $\sqrt[n]{a_n}$ 也趋于这同一个极限。

确实，只需在等式 (3) 中把 $a_n$ 换成 $\frac{a_n}{a_{n-1}}$，就得到
$$\lim_{n \to \infty} \sqrt[n]{a_1 \cdot \frac{a_2}{a_1} \cdot \frac{a_3}{a_2} \dots \cdot \frac{a_n}{a_{n-1}}} = \lim_{n \to \infty} \frac{a_n}{a_{n-1}},$$
即
$$\lim_{n \to \infty} \sqrt[n]{a_n} = \lim_{n \to \infty} \frac{a_n}{a_{n-1}} \left(= \lim_{n \to \infty} \frac{a_{n+1}}{a_n}\right).$$

计算极限的例子
1°. 设给定正数 $a$，要求 $a^n$ 的极限，当 $n$ 趋于无穷时。当 $a=1$ 时总有 $a^n=1$。当 $a<1$ 时有 $a^n=a^{n-1} \cdot a < a^{n-1}$，即数列 $\{a^n\}$ 单调递减，因此由波尔查诺—魏尔斯特拉斯公理，它必趋于有限的极限 $l \geq 0$。但由等式 $a^n=a^{n-1} \cdot a$ 取极限得 $l=la$，即 $(a-1)l=0$，由此 $l=0$。当 $a>1$ 时有 $a^n=a^{n-1} \cdot a > a^{n-1}$。这表明数列 $\{a_n\}$ 随 $n$ 单调增大，必趋于有限或无穷的极限；但这个极限不可能是有限的，因为它应当是正数 $l$，而前面的等式取极限给出 $l=la$，由此 $l=0$。所以，

$$\lim_{n \to \infty} a^n = \begin{cases} 0 \text{ 当 } a < 1, \\ 1 \text{ 当 } a = 1, \\ +\infty \text{ 当 } a > 1. \end{cases}$$

2°. 设 $\lim_{n \to \infty} a_n = a$ 存在，又设 $b$ 是某个给定的正数。求数列 $\{b^{a_n}\}$ 的极限。先假定 $b$ 小于 1，并以 $a_n$ 记绝对值 $a_n-a$：$a_n=|a_n-a|$。如果给定某个任意小的正数 $\varepsilon$，那么根据前面的例子可以找到这样的数 $m$，使 $(1-\varepsilon)^m$ 小于 $b$。保持 $m$ 不变，现在选取 $n$，使 $a_n$ 小于 $1/m$，并且当 $n$ 进一步增大时仍保持如此（这是可能的，因为 $\lim_{n \to \infty} a_n=0$）。

于是我们将有
$$1-b^{a_n} < 1-(1-\varepsilon)^{m a_n} < 1-(1-\varepsilon)=\varepsilon.$$
由此得到
$$\lim_{n \to \infty} b^{a_n} = 1,$$
因而 $\lim_{n \to \infty} b^{a_n} = b^a$，即 $\lim_{n \to \infty} b^{a_n} = b^{\lim_{n \to \infty} a_n}.$

⟦folio 48⟧

---
running_head:
folio:
---

当 $b > 1$ 时可以写

$$\lim_{n \to \infty} b^a_n = \frac{1}{\lim_{n \to \infty} b^{-a_n}} = \frac{1}{b^{-a}} = b^a.$$

3°. 设数列 $\{a_n\}$ 趋于极限 $a$，求数列 $\{\log_b a_n\}$ 的极限。令 $\log_b a_n = c_n$。于是 $a_n = b^{c_n}$。如果 $\{c_n\}$ 趋于极限 $c$，那么根据例 2°，数列 $\{a_n\}$ 趋于极限 $b^a$。因此（由定理 6）反过来也成立——如果 $\{a_n\}$ 的极限存在，则 $\{c_n\}$ 的极限也存在，并且

$$a = b^c, \quad c = \log_b a.$$
所以，
$$\lim_{n \to \infty} (\log_b a_n) = \log_b \left( \lim_{n \to \infty} a_n \right).$$

4°. 设数列 $\{a_n\}$，$a_n > 0$ 和 $\{b_n\}$ 分别趋于极限 $a$ 和 $b$。求数列 $\{a_n^b_n\}$ 的极限。令 $c_n = a_n^{b_n}$，有
$$\log_2 c_n = b_n \log_2 a_n,$$
由此
$$\lim_{n \to \infty} \log_2 c_n = \log_2 \lim_{n \to \infty} c_n = b \log_2 a = \log_2 a^b.$$
所以，
$$\lim_{n \to \infty} a_n^{b_n} = \left( \lim_{n \to \infty} a_n \right)^{\lim_{n \to \infty} b_n}.$$

5°. 现在研究数列 $\left\{ \left(1 + \frac{1}{n}\right)^n \right\}$。

首先证明一些不等式。设 $x_1, x_2, x_3, \dots$ 是某些小于 1 的正数。以 $s_{n, r}$ 记已给数列前 $n$ 个数中每次取 $r$ 个因子的乘积之和：
$$s_{n, 1} = x_1 + x_2 + \dots + x_n,$$
$$s_{n, 2} = x_1 x_2 + x_1 x_3 + \dots + x_1 x_n + \dots + x_{n-1} x_n,$$
$$s_{n, n} = x_1 x_2 x_3 \dots x_n.$$
由多项式的乘法法则得出
$$\left(1 - x_1\right)\left(1 - x_2\right) \dots \left(1 - x_n\right) = 1 - s_{n, 1} + s_{n, 2} - \dots + (-1)^r \Theta s_{n, r} - x_{n+1} + x_{n+1} s_{n, 1} - \dots + (-1)^r x_{n+1} \times s_{n, r-1} + (-1)^r \Theta x_{n+1} s_{n, r}.$$
注意到
$$s_{n+1, r} = s_{n, r} + x_{n+1} s_{n, r-1},$$
求得
$$\left(1 - x_1\right)\left(1 - x_2\right) \dots \left(1 - x_{n+1}\right) = 1 - s_{n+1, 1} + s_{n+1, 2} - \dots + (-1)^r \Theta s_{n, r} - x_{n+1} + x_{n+1} s_{n, 1} - \dots + (-1)^r x_{n+1} \times s_{n, r-1} + (-1)^r \Theta x_{n+1} s_{n, r}.$$
括号中的量显然是正的，并且不超过……，这就是所要证明的。
特别地，由公式 (6)，当 $x_1 = x_2 = \dots = x_n = x$ 且 $r = 1$ 时得出 $(1 - x)^n > 1 - nx,$
因为在这种情形下 $s_{n, 1} = nx$。现在利用公式

⟦folio 49⟧

---
running_head:
folio:
---

(6) 和 (7) 来分析数列 $a_n = \left(1 + \frac{1}{n}\right)^n$。由公式 (7)，当 $x = \frac{1}{n^2}$ 时得出
$$\left(1 - \frac{1}{n^2}\right)^n > 1 - \frac{1}{n}, \text{ 即}$$
$$\left(1 + \frac{1}{n}\right)^n > \left(1 - \frac{1}{n}\right)^{1-n}.$$
再注意到
$$\left(1 - \frac{1}{n}\right)^{1-n} = \left(\frac{n}{n-1}\right)^{n-1} =$
$$= \left(1 + \frac{1}{n-1}\right)^{n-1},$$
(8)
получаем
$$a_n = \left(1 + \frac{1}{n}\right)^n > \left(1 + \frac{1}{n-1}\right)^{n-1} = a_{n-1}.$$
Стою быть, последовательность $\{a_n\}$ монотно возвращает. Но по той же формуле (6)
$$\left(1 - x\right)^n > 1 - \frac{n}{1}x +$
$$+ \frac{n(n-1)}{1 \cdot 2}x^2 - \frac{n(n-1)(n-2)}{1 \cdot 2 \cdot 3}x^3$$
и, в частности, при $x = \frac{1}{n}$
$$\left(1 - \frac{1}{n}\right)^n > \frac{n^2-1}{3n^2} =$
$$= \frac{1}{3}\left(1 - \frac{1}{n}\right)\left(1 + \frac{1}{n}\right) > \frac{1}{3}\left(1 - \frac{1}{n}\right).$$
由此借助等式 (8) 求得
$$\left(1 - \frac{1}{n}\right)^{n-1} > \frac{1}{3}, \left(1 + \frac{1}{n-1}\right)^{n-1} < 3.$$
这样我们看到，各项 $a_n = \left(1 + \frac{1}{n}\right)^n$ 随 $n$ 单调递增，但不能超过数 3。因此数列 $a_n = \left(1 + \frac{1}{n}\right)^n$ 趋于有限的极限。这个极限记作 $e$。在数学分析教程中证明，数 $e$ 是无理数，而且是超越数，即不是任何整系数代数方程的根。近似等式成立：

$e \approx 2,718281828459045.$

自己解的习题

计算下列极限：
1. $\lim_{n \to \infty} \frac{n^2 + n + 1}{(n+1)^2}$;
2. $\lim_{n \to \infty} \frac{\sqrt{n^2 + 2}}{n+2}$;
3. $\lim_{n \to \infty} \frac{\sqrt{n^2 + 1} + \sqrt{n}}{4\sqrt{n^3 + n} - n}$;
4. $\lim_{n \to \infty} \left(\frac{1 + 2 + 3 + \dots + n}{n+2} - \frac{n}{2}\right)$;
5. $\lim_{n \to \infty} \frac{1 - 2 + 3 - \dots - 2n}{\sqrt{n^2 + 1}}$;
6. $\lim_{n \to \infty} \frac{1}{n}\left(\left(a + \frac{1}{n}\right)^2 + \left(a + \frac{2}{n}\right)^2 + \dots + \left(a + \frac{n-1}{n}\right)^2\right)$;
7. $\lim_{n \to \infty} \frac{1 \cdot 2 + 2 \cdot 3 + \dots + n(n+1)}{n^3}$;
8. $\lim_{n \to \infty} \left(\sqrt{n^2 + 1} - \sqrt{n^2 - 1}\right)$;
9. $\lim_{n \to \infty} \left(\sqrt{n^2 + n + 1} - \sqrt{n^2 - n + 1}\right)$;
10. $\lim_{n \to \infty} n\left(\sqrt{n^2 + 1} - n\right)$;
11. $\lim_{n \to \infty} \left(n^{\frac{4}{3}} - \left(n^2 - 1\right)^{\frac{2}{3}}\right).$
