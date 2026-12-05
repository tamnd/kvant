---
id: 1971-1-skanavi-metod-podstanovki-pri-reshenii-uravneniy-i-sistem-uravneniy-f445b2a7
issue: kvant_1971_1
year: 1971
number: "1"
title: 解方程和方程组的代换法
authors:
  - Сканави М. И.
rubric: praktikum-abiturienta
rubric_sub: Практикум абитуриента
page_first: 44
page_last: 46
page_labels: 42-44
tag: BBD2
lang: zh
source: kvant_digital
extraction: vision
content_sha256: fa33d251e24b55cb9149be32caa8078082fa29d492be8d2edfd854abfe24849f
prompt_sha256: f7b0d0c79326cfb6078fc9e9741fbe93c76c5a8774095a06f87daf413d1a48e8
translated_from: content/ru/1971/01/articles/10_skanavi-metod-podstanovki-pri-reshenii-uravneniy-i-sistem-uravneniy-f445b2a7.md
source_content_sha256: bc378a861fe378ca40c4fb2349a2b5d907c97d275e915a1ca9d7bc3665e373d3
translation_model: claude-sonnet-5-5
translation_run: zh-claude-2026-12-05
---

⟦folio 42⟧

---
running_head:
folio:
---

不难指出，代换
$$x + \frac{1}{x} = u.$$
是有效的。事实上，由此得到
$$x^2 + \frac{1}{x^2} = u^2 - 2$$
于是方程化为
$$4u^2 + 12u - 55 = 0,$$
这是关于新变量 $u$ 的二次方程。解之得 $u_1 = \frac{5}{2}$ 和 $u_2 = -\frac{11}{2}$。为求 $x$，得到两个方程
$$x + \frac{1}{x} = \frac{5}{2},$$
$$x + \frac{1}{x} = -\frac{11}{2}.$$
由它们求得
$$x_1 = 2, x_2 = \frac{1}{2}, x_3 = \frac{-11 + \sqrt{105}}{4},$$
$$x_4 = \frac{-11 - \sqrt{105}}{4}.$$
为扩大我们谈话的范围，告诉读者：如果要解奇次的倒数方程，则无论次数多高，这种方程的一个根都可以直接写出——它等于 (-1)。可以用五次倒数方程来验证这一点
$$ax^5 + bx^4 + cx^3 + cx^2 + bx + a = 0.$$
若 $x = -1$，则
$$-a + b - c + c - b + a = 0.$$
除以 $(x+1)$ 后，这个方程化为四次倒数方程，它可以用例 2 解法中所示的方法一般地求解。
例 3. 解方程 $10x^3 - 3x^2 - 2x + 1 = 0.$
解. 读者应当知道，代数方程的整数根应在常数项的约数中寻找。但这里常数项等于一，而 1 或 —1 显然都不是所给方程的根。所以所给方程没有整数根。我们建议读者，对所有没有整数根的方程，都试一试代换
$$x = \frac{1}{y}.$$
在我们的情形，这一代换得到方程
$$\frac{10}{y^3} - \frac{3}{y^2} - \frac{2}{y} + 1 = 0,$$
$$y^3 - 2y^2 - 3y + 10 = 0.$$
试验这个方程常数项的约数，我们高兴地发现，约数 (-2) 是它的根。于是利用这个根降低方程的次数，求得其余两个根 $y_2 = 2 + i$ 和 $y_3 = 2 - i$。因此，
$$x_1 = -\frac{1}{2}, x_2 = \frac{1}{2 + i} = \frac{2}{5} - \frac{1}{5} i,$$
$$x_3 = \frac{1}{2 - i} = \frac{2}{5} + \frac{1}{5} i.$$
例 4. 解方程 $\sqrt{x^2 + x + 4} + \sqrt{x^2 + x + 1} = \sqrt{2x^2 + 2x + 9}.$
解. 如果试图通过平方来消去根号，那么想到所有根号消失之后方程会是几次，就令人生畏！显然，这种做法不会给我们带来任何好处。但在这里，经过思考也可以断定，代换
$$x^2 + x + 1 = t$$
会使我们得到关于 $t$ 的较简单的方程，即
$$\sqrt{t + 3} + \sqrt{t} = \sqrt{2t + 7}.$$
这个无理方程可以这样解（我们现在使用的方法，对许多其他含二次根式的无理方程也是适用的！）：作出左边根号下表达式之差，得到 $(t+3) - t=3$。

⟦folio 43⟧

现在把这个差分解因式（利用平方差公式），得到 $(\sqrt{t+3} + \sqrt{t})(\sqrt{t+3} - \sqrt{t}) = 3$。

由此除以关于 $t$ 的原方程，得到

$$\sqrt{t+3} - \sqrt{t} = \frac{3}{\sqrt{2t+7}}.$$

用原方程减去刚才得到的式子，发现

$$2\sqrt{t} = \sqrt{2t+7} - \frac{3}{\sqrt{2t+7}},$$

$$2\sqrt{t} = \frac{2t+4}{\sqrt{2t+7}}, \sqrt{t} = \frac{t+2}{\sqrt{2t+7}}.$$

我们刚才进行的这一过程，使我们只需把方程两边平方一次就能消去根号。现在来做：

$$t = \frac{t^2+4t+4}{2t+7}, t^2+3t-4=0.$$

由此 $t_1=1, t_2=-4$。再注意，我们只对 $t$ 的正值感兴趣，因为 $t = x^2+x+1 > 0$

对所有 $x$ 的值都成立。因此舍去不合适的根 $t_2$，为求 $x$ 得到一个二次方程

$$x^2+x+1=1, \quad x^2+x=0$$

其根为 $x_1=-1$ 和 $x_2=0$。不难验证，它们都是所给无理方程的根。

例 5. 解方程组

$$\begin{cases} \frac{x^3}{y} + xy = 40, \\ \frac{y^3}{x} + xy = 10. \end{cases}$$

（只限于求实数解）。

学生解方程组时，实际上很少用到代换法。然而在这些情形下，它也往往十分有效。在着手解所给方程组之前，我想就两个方程、两个未知量的方程组的代换法说几点一般性的意见。如果这两个未知量用字母 $x$ 和 $y$ 表示，那么常常便于按下列等式过渡到新的量 $\rho$ 和 $\varphi$：

$$x = \rho \cos \varphi,$$

$$y = \rho \sin \varphi.$$

对平面坐标法相当熟悉的读者几乎会明白，如果 $x$ 和 $y$ 是某点的笛卡儿坐标，那么 $\rho$ 和 $\varphi$ 就是同一点的所谓极坐标。极坐标的几何意义及其与笛卡儿坐标的联系，从下面的图中可以看清，我们建议大家现在仔细看一看：

⟦folio 44⟧

注意，坐标原点 $O$ 的 $\rho=0$，而对它来说角 $\varphi$ 没有确定的值。平面上其余各点都对应唯一的一对极坐标 ($\rho, \varphi$)，只要要求

$$0 \leqslant \rho < +\infty,$$
$$0 \leqslant \varphi < 2\pi.$$

利用等式 (!) 来解所给方程组，为此在方程组的两个方程中，把 $x$ 和 $y$ 换成它们通过 $\rho$ 和 $\varphi$ 表示的表达式；得到

$$\begin{cases} \frac{\rho^3 \cos^3 \varphi}{\rho \sin \varphi} + \rho \cos \varphi \rho \sin \varphi = 40, \\ \frac{\rho^3 \sin^3 \varphi}{\rho \cos \varphi} + \rho \cos \varphi \rho \sin \varphi = 10. \end{cases}$$

或者经过化简得

$$\begin{cases} \rho^2 \text{ctg} \varphi = 40, \\ \rho^2 \text{tg} \varphi = 10. \end{cases}$$

用第一个方程除以第二个方程，求得

$$\text{ctg}^2 \varphi = 4.$$

由此 $\text{ctg} \varphi = 2$ 或 $\text{ctg} \varphi = -2$。第二个（负的）$\text{ctg} \varphi$ 值立即舍去，因为 $\text{ctg} \varphi$ 和 $\rho^2$ 的符号相同，而 $\rho^2$ 不能是负的。现在应由已知的余切求出角 $\varphi$ 的正弦和余弦。我们不加说明地做出：

$$\cos^2 \varphi = 1 + \text{ctg}^2 \varphi = 5,$$
$$\cos \varphi = \sqrt{5},$$
$$\cos \varphi = -\sqrt{5},$$

$$\sin \varphi = \frac{1}{\sqrt{5}}, \quad \sin \varphi = -\frac{1}{\sqrt{5}},$$
$$\cos \varphi = \frac{2}{\sqrt{5}}, \quad \cos \varphi = -\frac{2}{\sqrt{5}}.$$

下面求 $\rho$，由

$$\rho^2 \text{ctg} \varphi = \rho^2 \cdot 2 = 40, \quad \rho^2 = 20.$$

得到 $\rho = 2\sqrt{5}$。利用等式 (!)，由已知的 $\rho$ 和 $\varphi$，求得所给方程组的解为下面两对数：

$$x_1 = 2\sqrt{5} \cdot \frac{2}{\sqrt{5}} = 4,$$
$$y_1 = 2\sqrt{5} \cdot \frac{1}{\sqrt{5}} = 2;$$
$$x_2 = 2\sqrt{5} \left(-\frac{2}{\sqrt{5}}\right) = -4,$$
$$y_2 = 2\sqrt{5} \left(-\frac{1}{\sqrt{5}}\right) = -2.$$

认为所给方程组只能靠过渡到极坐标来解，是不对的（它还可以这样解，例如：把 $xy$ 从方程左边移到右边，然后把结果相乘，得到关于 $xy$ 的二次方程；其余是显然的）。不过，这一方法应当掌握。它在一定意义上使我们的变换有章可循，并使我们能够运用全部三角学工具。在哪些情形下用这一方法有利，哪些情形下不利？回答这一问题要靠你们的经验，而经验可以通过自己的劳动来丰富！

离入学考试还有时间——行动起来吧！
