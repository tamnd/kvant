---
id: 1976-1-haplanov-transtsendentnyie-chisla-7f19f713
issue: kvant_1976_1
year: 1976
number: "1"
title: 超越数
authors:
  - Хапланов М. Г.
rubric: osnovnye-stati
page_first: 26
page_last: 29
page_labels: 24-27
tag: OA6W
lang: zh
source: kvant_digital
extraction: publisher
content_sha256: 4508b30551f760d0cd8e712e7fb7189a96b32ca47e54bcf224b93883689ab058
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1976/01/articles/06_haplanov-transtsendentnyie-chisla-7f19f713.md
source_content_sha256: 7043e2607631f2d2c5b0d672b3fac3899b057728e3d5daa8387695d921d8b2d4
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

## 超越数

“数”的概念经历了数千年才形成。直到两百年前——首先是在 Л. 欧拉（1707—1783）的著作中——复数才进入数学，数的概念的发展才告完成。

让我们回顾一下这一发展的各个阶段（不按年代顺序）：

1. *自然数* 1, 2, 3, $\ldots$；
2. *整数* $\ldots$, $-3$, $-2$, $-1$, 0, 1, 2, 3, $\ldots$；
3. *有理数*，即形如 $\dfrac pq$ 的数，其中 $p$ 为整数，$q$ 为自然数；
4. *实数*，即可用无限十进小数表示的数；
5. *复数*，即形如 $a+bi$ 的数，其中 $a$ 和 $b$ 为实数，符号 $i$ 由条件 $i^2=-1$ 定义。

在这一序列中，每一个后继的类都包含前一个类的全部数，此外还有“新”数。每扩充一次数的类，我们就获得在所有情形下施行某些运算的可能，而这些运算在“旧”数中并不总能进行。例如，在整数类中减法总是可行的，在有理数类中除此之外除法也总是可行的，在实数类中不仅四则运算总是可行的，而且对于正数，开方以及一般地乘任意实数次幂、求对数也总是可行的。最后，正如高斯（1777—1855）在 1799 年证明的，在复数中任意次*代数方程*总是可解的：方程
$$
a_0z^n+a_1z^{n-1}+\ldots+a_n=0,\tag1
$$
其中 $n$ 为自然数，系数为复数，有 $n$ 个复根。更早些（1748 年），欧拉建立了复变量的指数函数、对数函数、三角函数及其反函数的理论。

在本文中我们要考察数的另一种分类，即把数分为*代数数*和非代数数（又称*超越数*）。

定义。*如果存在一个整系数代数方程，使某数是它的根，则称该数为代数数。*

要强调的是，为使一个数成为代数数，它所满足的方程 (1) 必须以整数为系数（或者可化为这样的方程）。

显然，有理数是代数数：$\dfrac pq$ 是方程 $qz-p=0$ 的根，其整系数为 $q$ 和 $-p$。整系数二次方程的根是代数数，例如：数 $i$（方程 $z^2+1=0$ 的根），数 $-\sqrt5-1$（方程 $z^2+2z-4=0$ 的根），数 $1-i\sqrt5$（方程 $z^2-2z+6=0$ 的根）。

### 超越数存在吗？

自然会产生一个问题：究竟有没有超越数？

1844 年，法国数学家刘维尔（1809—1882）对此给出了肯定的回答。1873 年，埃尔米特证明了数 $e$ 的超越性，1882 年，林德曼证明了数 $\pi$ 的超越性。1900 年，在巴黎举行的第二届国际数学家大会上，Д. 希尔伯特（1860—1940）在他提出的、后来成为著名的 23 个问题中，陈述了第七问题：*形如 $\alpha^\beta$ 的数是否是超越数，其中 $\alpha$ 为异于零和一的代数数，$\beta$ 为无理代数数*？

1934 年，杰出的苏联数学家 А. О. 盖尔方德（1906—1968）对这一问题给出了肯定的回答。

### 刘维尔的结果

以下我们假定代数数和超越数都是实数，虽然一切对复数也仍然成立（见文末的习题）。

定理 1。*设 $\alpha$ 为无理数，是方程*
$$
f(z)\equiv a_0z^n+a_1z^{n-1}+\ldots+a_n=0.\tag2
$$
*的根。由方程的系数和任意的 $A\ge|\alpha|$ 可以找到这样一个数 $M$，使得对于任何不是方程 (2) 的根的分数 $\dfrac pq$，$\left|\dfrac pq\right|\le A$，不等式*
$$
\left|\alpha-\dfrac pq\right|\ge\dfrac1{Mq^n}.\tag3
$$
*成立。*

证明。由定理的条件有：
$$
\begin{gather*}
f(\alpha)=a_0\alpha^n+a_1\alpha^{n-1}+\ldots+a_{n-1}\alpha+a_n=0,\\
f{\left(\dfrac pq\right)}=a_0{\left(\dfrac pq\right)^n}+a_1{\left(\dfrac pq\right)^{n-1}}+
a_{n-1}\dfrac pq+a_n\ne0.
\end{gather*}
$$
由此
$$
\begin{gather*}
f{\left(\dfrac pq\right)}=f{\left(\dfrac pq\right)}-f(\alpha)=a_0{\left[{\left(\dfrac pq\right)^n}-\alpha^n\right]}+a_1{\left[{\left(\dfrac pq\right)^{n-1}}-\alpha^{n-1}\right]}+
\ldots+a_{n-1}{\left(\dfrac pq-\alpha\right)}=\\
={\left(\dfrac pq-\alpha\right)}{\left\{a_0{\left[{\left(\dfrac pq\right)^{n-1}}+
{\left(\dfrac pq\right)^{n-2}}\alpha+\ldots+\dfrac pq\alpha^{n-2}+\alpha^{n-1}\right]}+{}\right.}\\
{\left.{}+a_1{\left[{\left(\dfrac pq\right)^{n-2}}+{\left(\dfrac pq\right)^{n-3}}\alpha+\ldots+\alpha^{n-2}\right]}+\ldots+a_{n-1}\right\}}.
\end{gather*}
$$
因为 $|\alpha|\lt A$，$\left|\dfrac pq\right|\le A$，所以 $$
\left|f{\left(\dfrac pq\right)}\right|\le{\left|\dfrac pq-\alpha\right|}M,\tag4
$$
其中 $$
M=|a_0|nA^{n-1}+|a_1|(n-1)A^{n-2}+\ldots+|a_{n-1}|.\tag5
$$
但是 $$
\left|f{\left(\dfrac pq\right)}\right|=\dfrac{|a_0p^n+a_1p^{n-1}q+\ldots+a_nq^n|}{q^n}.\tag6
$$

在分数 (6) 的分子中，$a_0$, $a_1$, $\ldots$, $a_n$, $p$, $q$ 都是整数，所以 (6) 的分子是整数，又因为 $f{\left(\dfrac pq\right)}\ne0$，所以它不小于 1。因此，
$$
\left|f{\left(\dfrac pq\right)}\right|\ge\dfrac1{q^n}.\tag7
$$
由 (4) 和 (7) 得出 (3)。定理得证。

定理 2。*数*
$$
\alpha=c_0+\dfrac{c_1}{10}+\dfrac{c_2}{10^{2!}}+\dfrac{c_3}{10^{3!}}+\ldots+\dfrac{c_k}{10^{k!}}+{\ldots},
$$
*其中 $c_0$ 为任意整数，$c_1$, $c_2$, $\ldots$ 取值* 0, 1, 2, $\ldots$, 9 *之一，且从某一项起并不全为零，则它是超越数。*

证明。令
$$
c_0+\dfrac{c_1}{10}+\dfrac{c_2}{10^{2!}}+\ldots+\dfrac{c_k}{10^{k!}}=\dfrac pq.\tag8
$$
于是
$$
\alpha-\dfrac pq=\dfrac{c_{k+1}}{10^{(k+1)!}}+\dfrac{c_{k+2}}{10^{(k+2)!}}+\ldots\gt0,
$$
并且因为 $q=10^{k!}$，所以 $$
\alpha-\dfrac pq=\dfrac{c_{k+1}}{q^{k+1}}+\dfrac{c_{k+2}}{q^{(k+1)(k+2)}}+{\ldots}.
$$
由此
$$
\alpha-\dfrac pq\le9{\left(\dfrac1{q^{k+1}}+\dfrac1{q^{(k+1)(k+2)}}+\ldots\right)}\lt\dfrac9{(q-1)q^k}.\tag9
$$

为证明数 $\alpha$ 的超越性，假设相反——它是代数数；那么 $\alpha$ 满足方程 (1)，其系数为整数。设 $d$ 为根$\alpha$ 到该方程其他实根的最短距离。

取 $A=|\alpha|+d$，按公式 (5) 计算数 $M$，并选取如此大的自然数 $k$，使得下面三个不等式同时成立：
$$
k\gt n,\quad\dfrac9{(q-1)q^k}\lt d,\quad\dfrac9{(q-1)q^{k-n}}\lt\dfrac1M.\tag{10}
$$

由不等式 (9) 和条件 (10) 中的中间一个，$\dfrac pq$ 与 $\alpha$ 的距离小于 $d$，因此它不是方程 (1) 的根。因为 $$
\left|\dfrac pq\right|=\left|\alpha-\left(\alpha-\dfrac pq\right)\right|\le|\alpha|+\left|\alpha-\dfrac pq\right|\lt|\alpha|+d=A,
$$
所以定理 1 的条件满足，从而
$$
\left|\alpha-\dfrac pq\right|\ge\dfrac1{Mq^n}.\tag{11}
$$

另一方面，由不等式 (9) 和条件 (10) 中的最后一个
$$
\left|\alpha-\dfrac pq\right|\lt\dfrac1{Mq^n}.\tag{12}
$$

这样，假设 $\alpha$ 是代数数，导致了互相矛盾的不等式 (11) 和 (12)。因此，$\alpha$ 是超越数。

于是，定理 2 使我们能够构造超越数。这就是说，从每一个并非从某位起全是零的无限小数出发，都可以按下面的方法得到一个超越数：把小数点后第 $k$ 位数字放到序号为 $k!$ 的位置上，其余位置用零填满。例如，由数 $0{,}314159\ldots$ 得到这样的超越数：
$$
\def\A#1{\mathclap{\footnotesize\begin{array}{c}\text{#1-е}\\\text{место}\end{array}}}
\def\colsep#1#2{#2}
\colsep{0pt}{\begin{array}{ccccccc}
0{,}31000&4&0\ldots0&1&0\ldots0&5&0\ldots\\
&\mathclap\downarrow&&\mathclap\downarrow&&\mathclap\downarrow&\\
&\A{6}&&\A{24}&&\A{120}&
\end{array}}
$$

### 结语

一方面，实超越数只是全体实数的一部分。但上一小节末尾所举的例子表明，在某种意义上超越数与实数“一样多”，也就是说，从每一个实数（有限小数除外）都可以构造出一个超越数。

然而在另一种意义上，*几乎所有的实数都是超越数，而代数数只占实数中微不足道的一小部分*！

1878 年，德国数学家 Г. 康托尔（1845—1918）证明，代数数可以编号，使每个代数数得到自己的号码，而每个号码下都有一个代数数（见附录）。取一条长度任意小的线段，例如长度为 $\eps=10^{-15}$ 厘米（提请回忆，电子的半径约为 $10^{-12}$ 厘米）。把实数表示为数轴上的点，用长度为 $\dfrac12\eps$ 的线段盖住 1 号代数点，用长度为 $\dfrac1{2^2}\eps$ 的线段盖住 2 号代数点，盖住 $n$ 号代数点的线段长为 $\dfrac1{2^n}\eps$，如此等等。覆盖线段的长度之和等于 $\eps$，尽管它们部分地相互重叠，并且不仅盖住了全部代数数，还盖住了一部分超越数。整条数轴是无限的，而覆盖代数点的线段长度之和只有电子半径的千分之一！这直观地表明，几乎所有的数都是超越数，而代数数只是罕见的例外。

### 附录

把数 $r$：
$$
r=n+|a_0|+|a_1|+\ldots+|a_n|;\tag{13}
$$
称为方程 (1) 的*秩*；这里 $n\ge1$，$|a_0|\ge1$，因此 $r\ge2$。

对于每个自然数 $r\ge2$，不定方程 (13) 在非负整数中只有有限多个解。因此，每个秩的方程只有有限多个。例如，秩为 2 的有两个方程：$\pm x=0$；秩为 3 的有六个方程：
$$
\pm x^2=0,\quad \pm x\pm1=0;
$$
秩为 4 的方程是
$$
\pm x^3=0,\quad\pm x^2\pm x=0,\quad\pm x^2\pm1=0,\quad\pm x\pm2=0,\quad\pm2x\pm1=0.
$$
求出这些方程的根并依次写出：先写秩为 2 的方程的根，然后是秩为 3 的方程的根，如此等等；同一秩的方程的根按任意顺序写出，并且如果某个数是几个方程的根，则只写一次。得到数列：
$$
0,~1,~{-1},~i,~{-i},~2,~{-2},~\dfrac12,~{-\dfrac12},
$$
接着是秩为 5 的方程的根，如此等等。

这样，每个代数数都会被写出，并在数列中得到自己的序号。如果只对实代数数感兴趣，则略去复数。

### 习题

1. 证明：数
$$
\alpha=c_0+\dfrac{c_1}2+\dfrac{c_2}{2^{2!}}+\ldots+\dfrac{c_k}{2^{k!}}+{\ldots},
$$
其中 $c_0$ 为整数，$c_1$, $c_2$, $\ldots$ 取值 0 或 1，是超越数。
2. 证明：如果数 $\{c_k\}$ 取任意整数值而总体有界，即如果存在这样的常数 $B$，使得 $|c_k|\lt B$ 对下标 $k$ 的一切值成立，则定理 2 也成立。
3. 证明：在定理 2 中可以取
$$
\alpha=c_0+\dfrac{c_1}{10^{n_1}}+\dfrac{c_2}{10^{n_2}}+{\ldots},
$$
其中 $\{n_k\}$ 是满足条件
$$
n_{k+1}\ge\lambda_kn_k,\quad k=1{,}~2{,}~{\ldots},
$$
的任意自然数数列，而 $\{\lambda_k\}$ 是任意无限增大的实数数列，例如 $\lambda_k=\lg k$。

在下面的习题中，*复整数*指形如 $a+bi$ 的数，*复有理数*指数 $\dfrac{a+bi}q$，其中 $a$, $b$ 为整数，$q$ 为自然数，而 $i$ 满足 $i^2=-1$。

1. 证明：如果数 $\alpha$ 满足复整系数方程 (1)，则它是代数数。
2. 证明：如果在定理 1 的条件中 $\alpha$ 是复无理数，而 $\dfrac pq$ 是复有理数，则定理 1 成立。
3. 证明：当系数 $\{c_k\}$ 取复整数值时，定理 2 以及习题 1、2、3 的结论也成立。
