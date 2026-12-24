---
title: "附录 A2　微积分与最优化（A2.1）"
book: "高级微观经济理论（第三版）"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\中文教材\\杰弗里·A·杰里_菲利普·J·瑞尼_高级微观经济理论.pdf"
pdf_pages: "441-491"
printed_pages: "429-479"
transcribed: "2026-12-24"
---

# A2　微积分与最优化

## A2.1　微积分

### A2.1.1　单变量函数

如果函数 $y=f(x)$ 是连续的、“平滑”的，既无断点也无弯折，基本上就可以说它是可微的（differentiable）。图 A2—1（b）中的函数处处可微，而图 A2—1（a）中的函数在 $x^{0}$ 处不可微。因此，可微性是比连续性还要严格一点的条件。它能让我们放开手脚，在分析中大胆运用熟悉的微积分工具，因此备受青睐。

![图 A2—1　不可微与可微的单变量函数](../images/appendixA2/figA2-1-nondifferentiable-differentiable.png)

*图 A2—1　（a）不可微的单变量函数；（b）可微的单变量函数*

导数（derivative）$f'(x)$ 无疑也是一个大家耳熟能详的概念。导数也是函数，指在 $x$ 的每个值上的 $f(x)$ 的斜率或瞬时变化率。因此，导数有时候可以写成

$$\frac{dy}{dx}=f'(x)\tag{A2.1}$$

该式表明，$x$ 每变化一单位 $dx$，$f'(x)$ 给出 $y$ 变化的（瞬时）数量 $dy$。如果（一阶）导数是一个可微函数，我们可以再对其求导，得到初始函数的二阶导数

$$\frac{d^{2}y}{dx^{2}}=f'(x)\tag{A2.2}$$

倘若一个函数有连续的导数 $f'$，$f'$，$\cdots$，$f^{n}$，就称它为 $n$ 阶（次）连续可微的，或 $C^{n}$ 函数。图 A2—2 回顾了微分的某些法则。

$$\begin{aligned}&\text{对于常数 }\alpha:\ \frac{d}{dx}(\alpha)=0\\&\text{对于和：}\ \frac{d}{dx}[f(x)\pm g(x)]=f'(x)\pm g'(x)\\&\text{幂法则：}\ \frac{d}{dx}(\alpha x^{n})=n\alpha x^{n-1}\\&\text{积法则：}\ \frac{d}{dx}[f(x)g(x)]=f(x)g'(x)+f'(x)g(x)\\&\text{商法则：}\ \frac{d}{dx}\!\left[\frac{f(x)}{g(x)}\right]=\frac{g(x)f'(x)-f(x)g'(x)}{[g(x)]^{2}}\\&\text{链式法则：}\ \frac{d}{dx}[f(g(x))]=f'(g(x))g'(x)\end{aligned}$$

*图 A2—2　微分法则*

正如导数 $f'(x)$ 给出了 $x$ 每变化一单位时 $f(x)$ 的（瞬时）变化率，二阶导数 $f'(x)$ 给出了 $x$ 每变化一单位时 $f'(x)$ 的变化率。即 $f'(x)$ 给出了函数斜率的变化比率。因此，二阶导数与函数 $f$ 的曲率（curvature）有关。

比如，在图 A2—3 画出的凹函数中，函数斜率随着 $x$ 的增加而递减的事实反映了该函数“向下倾斜”的事实，也就是说，函数的二阶导数是非正的。（注意，直线 $l_{0}$ 的斜率 $f'(x^{0})$ 大于直线 $l_{1}$ 的斜率 $f'(x^{1})$。）

![图 A2—3　曲率与二阶导数](../images/appendixA2/figA2-3-curvature-second-derivative.png)

*图 A2—3　曲率与二阶导数*

从图 A2—3 可知，当函数的二阶导数总是非正的时候，该函数必定是凹的。我们稍后就把这种效应表述为一个定理，读者也可以自己画出一些凹函数来证实一下。

图 A2—3 要表现的内容可不止这些。我们注意到，两条切线 $l_{0}$ 与 $l_{1}$ 完全位于函数 $f$ 之上（有时候可能不是严格位于函数之上）。我们先关注于 $l_{0}$，它是通过点 $(x^{0},\,f(x^{0}))$ 的斜率为 $f'(x^{0})$ 的一条直线。因此，这条直线的方程是

$$l_{0}(x)=f'(x^{0})(x-x^{0})+f(x^{0})$$

现在称线 $l_{0}$ 高于函数 $f$，也就是说，对所有的 $x$，$l_{0}(x)\geqslant f(x)$。这也就是说，对所有的 $x$，有：

$$f(x)\leqslant f(x^{0})+f'(x^{0})(x-x^{0})$$

因此，这个不等式似乎源自 $f$ 的凹性。

结合之前的观察，定理 A2.1（我们陈述了但未证明）以两种方式刻画了单变量凹函数的特征：一种是函数的二阶导数，另一种是函数的一阶导数及其切线。

**定理 A2.1　凹性及一阶、二阶导数**

令 $D$ 是一个非退化的实数区间，$f$ 在此区间内是二次连续可微的。下面所描述的性质 1～性质 3 是等价的：

1. $f$ 是凹的；
2. $f''(x)\leqslant 0$，$\forall$ 非端点 $x\in D$；
3. 对于所有的 $x^{0}\in D$，$f(x)\leqslant f(x^{0})+f'(x^{0})(x-x^{0})$，$\forall x\in D$；此外，
4. 如果 $f''(x)<0$，$\forall$ 非端点 $x\in D$，则 $f$ 是严格凹的。

如果一个函数的负数是凹的，则该函数是凸的。因此，定理 A2.1 也给出了凸函数的一个特征。只需简单地用“凸”来替换“凹”并扭转所有不等式的含义即可。有人可能会认为，性质 4 的逆命题是真的，也就是说，如果 $f$ 是严格凹的，则其二阶导数必须处处严格为负。练习题 A2.20 会要求读者证明，这种情况并不成立。

### A2.1.2　多变量函数

我们在后文会经常用到多变量的实值函数，所讨论的思想也极容易一般化。

在单变量情形下，把函数的导数想成“随着 $x$ 的变化，$y$ 的斜率或变化率”非常容易。这里 $y$ 值，进而 $y$ 的任意变化或增量，仅取决于单一变量 $x$ 的值。然而，在 $n$ 变量的实值函数中，$y$ 取决于所有 $n$ 个变量 $x_{1},\,\cdots,\,x_{n}$ 的值。因此，很难单独地想象 $y$ 的斜率或变化率。但可以非常自然地把其想象成随 $x_{1}$ 变化的斜率、随 $x_{2}$ 变化的斜率，等等（所有和 $y$ 有关的 $n$ 个变量的变化的斜率）。一个包含 $n$ 个变量的函数可以被想成有 $n$ 个局部斜率（partial slope），每个斜率给出的仅仅是一个只有 $x_{i}$ 单独变化时导致 $y$ 将出现的变化率。每个局部斜率被称为偏导数。正式一点地说，同一般导数的定义类似，每个偏导数都被定义为其中一个变量的变动所引起的函数值的增量与变量本身变化量比率的极限值。

**定义 A2.1　偏导数**

令 $D$ 是 $\mathbb{R}^{n}$ 的一个子集，并假设 $f:D\to R$。如果 $\mathbf{x}$ 是 $D$ 的一个内部点，则 $f$ 在 $\mathbf{x}$ 处关于 $x_{i}$ 的偏导数被定义为：

$$\frac{\partial f(\mathbf{x})}{\partial x_{i}}\equiv\lim_{h\to 0}\frac{f(x_{1},\,\cdots,\,x_{i}+h,\,\cdots,\,x_{n})-f(x_{1},\,\cdots,\,x_{i},\,\cdots,\,x_{n})}{h}$$

有时候也用其他符号来表示偏导数。其中最常用的就是 $\partial y/\partial x_{i}$ 或 $f_{i}(\mathbf{x})$。

偏导数有些重要的问题需要注意一下。首先，像之前指出的那样，每个变量 $x_{i}$ 都会对应一个偏导数，所以共有 $n$ 个偏导数。其次，和单变量导数的情况类似，每个偏导数本身就是一个函数。具体来说，每个偏导数都是一个和各个变量 $x_{1},\,\cdots,\,x_{n}$ 取值有关的函数。最后，需要注意的是，偏导数被定义在定义域中的每个点上，用以度量当一个变量 $x_{i}$ 变化而其他 $n-1$ 个变量不变时，函数值变化多少。于是，为了计算出关于 $x_{i}$ 的偏导数，我们可以简单地对 $x_{i}$ 取一般的导数而使其他所有变量 $x_{j}$（$j\neq i$）保持不变。考虑下面这个双变量函数的例子。

**例题 A2.1**　令 $f(x_{1},\,x_{2})=x_{1}^{2}+3x_{1}x_{2}-x_{2}^{2}$。这是一个双变量的函数，因此将存在两个偏导数。我们将 $x_{2}$ 视作不变，通过对 $x_{1}$ 微分，就可以得到 $x_{1}$ 的偏导数，得：

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}=2x_{1}+3x_{2}$$

我们把原函数的第二项（$3$ 与 $x_{2}$ 的乘积项）当作常数处理。函数的第三项没有 $x_{1}$，故而该项可作为常数处理。因为常数的偏导数为 $0$，所以它对偏导数表达式毫无影响。

用相同的原则可以对原函数求 $x_{2}$ 的微分，这次把所有 $x_{1}$ 出现的项当作常数。因此，对 $x_{2}$ 的偏导数是：

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{2}}=3x_{1}-2x_{2}.$$

请注意，在这个例子中，每个偏导数都是 $x_{1}$ 和 $x_{2}$ 的函数。因此，在 $x_{1}$ 与 $x_{2}$ 的不同值上，每个偏导数的取值都是不同的。在点 $(1,\,2)$ 处，它们的值分别为 $f_{1}(1,\,2)=8$，$f_{2}(1,\,2)=-1$。在点 $(2,\,1)$ 处，它们各自的值为 $f_{1}(2,\,1)=7$，$f_{2}(2,\,1)=4$。$\square$

容易看到，每个偏导数都告诉我们，当我们单独改变一个变量而使其他变量保持不变的时候，函数是上升还是下降。但这也只是提供了当我们沿着 $n$ 个向量中一个变量的方向变动时函数值的变化情况，有时候我们还想知道，从定义域中特定点朝其他方向变动时函数值的变动情况（上升还是下降）。

因此，在 $f$ 的定义域中固定一点 $\mathbf{x}=(x_{1},\,\cdots,\,x_{n})$，假设我们想了解的是，当我们从 $\mathbf{x}$ 沿方向 $\mathbf{z}=(z_{1},\,\cdots,\,z_{n})$ 变动时，$f$ 值如何变动。对于 $t\in\mathbb{R}$，函数定义为：

$$g(t)=f(\mathbf{x}+t\mathbf{z})$$

它将有助于我们分析这个问题。注意，当 $t=0$ 时，$g(t)$ 的取值是 $f(\mathbf{x})$，而且随着 $t$ 从 $0$ 不断增加，$\mathbf{x}+t\mathbf{z}$ 沿着 $\mathbf{z}$ 方向变动。于是我们感兴趣的是：$g'(0)$ 的值到底是正、负还是零？

现在就提供一个计算 $g'(0)$ 的富有启发性的说明。首先，根据定义，$g'(0)$ 是 $t$ 变动 $1$ 单位时 $f$ 的变化率。$t$ 每变动 $1$ 单位，$f$ 定义域中的第 $i$ 个坐标以 $z_{i}$ 的速度增加。而且在定义域中的第 $i$ 个坐标每变动 $1$ 单位，$f$ 的变化率恰好是 $f_{i}(\mathbf{x})$，即在 $\mathbf{x}$ 处 $f$ 的第 $i$ 个偏导数。因此，第 $i$ 个坐标的变动会引起 $t$ 的单位变动，而由此导致的 $f$ 的变动率就是 $f_{i}(\mathbf{x})\,z_{i}$。$f$ 的总的变动率是 $n$ 个坐标中的每一个变化所导致的全部变动之和。即：

$$g'(0)=\sum_{i=1}^{n}f_{i}(\mathbf{x})z_{i}$$

右侧一项就是 $f$ 在 $\mathbf{x}$ 处沿方向 $\mathbf{z}$ 的方向导数（directional derivative）。[48] 用向量符号表示会更紧凑一些。

> **[注 48]**　严格地讲，为了使这种计算正确，$f$ 必须是连续可微的。

在这么做之前，先提一下与向量有关的一些习惯上的约定。除非特别说明，本书的所有向量都应该是列（column）向量。尽管 $\mathbf{x}$ 是列向量，但我们还是把它写成 $\mathbf{x}=(x_{1},\,\cdots,\,x_{n})$，这就避免了频繁使用如 $\mathbf{x}=(x_{1},\,\cdots,\,x_{n})^{T}$ 这样的转置符号所带来的诸多不便。

记住这些表达上的简化后，将前面 $n$ 个偏导数汇聚到一个行（row）向量 $\nabla f(\mathbf{x})\equiv(f_{1}(\mathbf{x}),\,\cdots,\,f_{n}(\mathbf{x}))$ 中。行向量 $\nabla f(\mathbf{x})$ 是 $f$ 在 $\mathbf{x}$ 处的梯度（gradient）。于是，$f$ 在 $\mathbf{x}$ 处沿方向 $\mathbf{z}$ 的导数可被写成：

$$g'(0)=\nabla f(\mathbf{x})\mathbf{z}\tag{A2.3}$$

请注意，$f$ 对于 $x_{i}$ 的偏导数只是 $f$ 在方向 $(0,\,\cdots,\,0,\,1,\,0,\,\cdots,\,0)$ 上的方向导数，其中 $1$ 恰好出现在第 $i$ 位，因此，所有的偏导数都只是一种特殊的方向导数；另一方面，(A2.3) 告诉我们，$f$ 在任何方向上的变化率都是由偏导数向量决定的，即由 $f$ 的梯度决定。因此，把梯度 $\nabla f$ 当成类似于单变量函数的导数很有帮助。和前面一样，梯度本身就是一个函数，它把定义域中的每个 $\mathbf{x}$ 都映射到一个包含 $n$ 个“局部斜率”的向量中。同样地，我们也可以对这些导数再继续求导，得到一些类似二阶导数的结果。

考虑函数的一个偏导数，如对 $x_{1}$ 的偏导数。我们首先看到：

$$\frac{\partial f(x_{1},\,\cdots,\,x_{n})}{\partial x_{1}}$$

是 $n$ 个变量的函数。原则上，任何 $x_{i}$ 的变动都将影响该式的取值，因此，$f_{1}(\mathbf{x})$ 本身存在 $n$ 个偏导数。

计算（一阶）偏导数 $f_{1}(\mathbf{x})$ 的 $n$ 个偏导数并非难事。简单地把其他变量当作常数，并用熟悉的单变量微分法则便可计算给定变量的偏导数。求出的导数（本身也是 $n$ 变量的一个函数）被称为二阶偏导数（second-order partial derivative）。当 $f_{1}(\mathbf{x})$ 对 $x_{i}$ 微分时，结果就是 $f$ 对 $x_{1}$ 与 $x_{i}$ 的二阶偏导数，记做：

$$\frac{\partial}{\partial x_{i}}\left(\frac{\partial f(\mathbf{x})}{\partial x_{1}}\right)\quad\text{或}\quad\frac{\partial^{2}f(\mathbf{x})}{\partial x_{i}\partial x_{1}}\quad\text{或}\quad f_{1i}(\mathbf{x})$$

$f$ 关于 $x_{1}$ 的偏导数对每个 $x_{i}$（$i=1,\,\cdots,\,n$）有 $n$ 个偏导数，可以把它们排列成一个梯度向量，只不过这个向量是对 $x_{1}$ 的偏导数 $f_{1}(\mathbf{x})$ 的梯度。我们可以把这个梯度向量写成：

$$\nabla f_{1}(\mathbf{x})=\left(\frac{\partial^{2}f(\mathbf{x})}{\partial x_{1}\partial x_{1}},\,\cdots,\,\frac{\partial^{2}f(\mathbf{x})}{\partial x_{n}\partial x_{1}}\right)\equiv(f_{11}(\mathbf{x}),\,\cdots,\,f_{1n}(\mathbf{x}))$$

现在，在我们初始的梯度向量 $\nabla f(\mathbf{x})$ 中有 $n$ 个一阶偏导数。对 $f_{i}$ 重复这个过程，得到 $n$ 个梯度 $\nabla f_{i}(\mathbf{x})$，$i=1,\,\cdots,\,n$。从本质上看，我们这么做是在求原函数“梯度的梯度”。请简单地记住，在 $n$ 维梯度向量中的每个偏导数本身又有 $n$ 个偏导数。如果我们把所有的 $\nabla f_{i}(\mathbf{x})$——每个都是二阶偏导数的向量——彼此堆叠起来排列成一个矩阵，会得到：

$$\mathbf{H}(\mathbf{x})=\begin{bmatrix}f_{11}(\mathbf{x})&f_{12}(\mathbf{x})&\cdots&f_{1n}(\mathbf{x})\\f_{21}(\mathbf{x})&f_{22}(\mathbf{x})&\cdots&f_{2n}(\mathbf{x})\\\vdots&\vdots&\ddots&\vdots\\f_{n1}(\mathbf{x})&f_{n2}(\mathbf{x})&\cdots&f_{nn}(\mathbf{x})\end{bmatrix}$$

注意，$\mathbf{H}(\mathbf{x})$ 包含了原函数所有可能的二阶偏导数，它被称为函数 $f(\mathbf{x})$ 的海塞矩阵（Hessian matrix）。现在回忆一下梯度与一阶导数之间的相似性。需要记住的是，海塞矩阵是通过对梯度求梯度而得到的，我们可以把 $\mathbf{H}(\mathbf{x})$ 看做类似于单变量函数的二阶导数。

关于二阶偏导数有一个重要的定理，我们将来会用到它。该定理是说，对偏导数求微分的顺序无关紧要。下面给出这个定理，但不提供证明。

**定理 A2.2　扬格定理（Young's Theorem）**

对于任意二次连续可微函数 $f(\mathbf{x})$，

$$\frac{\partial^{2}f(\mathbf{x})}{\partial x_{i}\partial x_{j}}=\frac{\partial^{2}f(\mathbf{x})}{\partial x_{j}\partial x_{i}},\quad\forall i\text{ 和 }j$$

尽管不提供证明，但通过下面的例题，其中的道理一看便知。

**例题 A2.2**　考虑函数 $f(x_{1},\,x_{2})=x_{1}x_{2}^{2}+x_{1}x_{2}$。它的两个一阶偏导数分别是：

$$\frac{\partial f}{\partial x_{1}}\equiv f_{1}(\mathbf{x})=x_{2}^{2}+x_{2},\quad\frac{\partial f}{\partial x_{2}}\equiv f_{2}(\mathbf{x})=2x_{1}x_{2}+x_{1}$$

如果我们对 $f_{1}$ 求关于 $x_{2}$ 的导数，有：

$$\frac{\partial^{2}f}{\partial x_{2}\partial x_{1}}\equiv f_{12}(\mathbf{x})=2x_{2}+1$$

对 $f_{2}$ 求关于 $x_{1}$ 的导数，有：

$$\frac{\partial^{2}f}{\partial x_{1}\partial x_{2}}\equiv f_{21}(\mathbf{x})=2x_{2}+1$$

显然，对于任意的 $\mathbf{x}$ 来说，$f_{12}=f_{21}$，这也正是扬格定理所讲的内容。$\square$

和二阶导数类似，海塞矩阵也是一个函数。它把定义域中的每个 $\mathbf{x}$ 映射成 $n\times n=n^{2}$ 个二阶偏导数，而且海塞矩阵 $\mathbf{H}(\mathbf{x})$ 中每个元素的取值通常在每个 $\mathbf{x}$ 上都是不同的。扬格定理告诉我们，海塞矩阵是对称的。读者很容易就能发现，和单变量的情况非常相似，$f$ 的二阶偏导数矩阵也应该提供曲率的信息。情况的确如此，下面我就来探讨一下。

在单变量情形下，定理 A2.1 表明，一个凹函数的曲率可用其二阶导数来表示，也可用函数与其切线的关系来表示。同样的结论在多变量情形下仍然成立。理解这一点的一个捷径，是先来看一下下面的结论。

**定理 A2.3　单变量与多变量的凹性**

令 $f$ 是界定在 $\mathbb{R}^{n}$ 的凸子集 $D$ 上的一个实值函数。对于每个 $\mathbf{x}\in D$ 和每个非零的 $\mathbf{z}\in\mathbb{R}^{n}$ 而言，当且仅当函数 $g(t)=f(\mathbf{x}+t\mathbf{z})$ 在 $\{t\in\mathbb{R}\mid\mathbf{x}+t\mathbf{z}\in D\}$ 上为（严格）凹时，$f$ 是（严格）凹的。

**证明：** 我们仅证明一个方向的凹情形，其余的留待练习题 A2.21 中由读者自己证明。假设 $f$ 是一个凹函数。令 $\mathbf{x}\in D$ 且 $\mathbf{z}\in\mathbb{R}^{n}$。我们必须证明 $g(t)=f(\mathbf{x}+t\mathbf{z})$ 在 $C=\{t\in\mathbb{R}\mid\mathbf{x}+t\mathbf{z}\in D\}$ 上是凹的。

因此，选择 $t_{0},\,t_{1}\in C$，$\alpha\in[0,\,1]$。我们须证明

$$g(\alpha t_{0}+(1-\alpha)t_{1})\geqslant\alpha g(t_{0})+(1-\alpha)g(t_{1})\tag{P.1}$$

首先请注意，$C$ 是一个凸集，使得 $\alpha t_{0}+(1-\alpha)t_{1}\in C$，因此 $g$ 被限定于此。为确定不等式成立，我们仅需应用 $g$ 的定义：

$$\begin{aligned}g(\alpha t_{0}+(1-\alpha)t_{1})&=f(\mathbf{x}+(\alpha t_{0}+(1-\alpha)t_{1})\mathbf{z})\\&=f(\alpha(\mathbf{x}+t_{0}\mathbf{z})+(1-\alpha)(\mathbf{x}+t_{1}\mathbf{z}))\\&\geqslant\alpha f(\mathbf{x}+t_{0}\mathbf{z})+(1-\alpha)f(\mathbf{x}+t_{1}\mathbf{z})\\&=\alpha g(t_{0})+(1-\alpha)g(t_{1})\end{aligned}$$

这里不等式源自 $f$ 的凹性。（注意：对于 $i=1,\,2$，因为 $t_{i}\in C$，所以 $\mathbf{x}+t_{i}\mathbf{z}\in D$。）$\blacksquare$

定理 A2.3 实际上表明，要检验一个多变量函数是否是凹的，要就定义域中的每个点 $\mathbf{x}$ 和每个方向 $\mathbf{z}$，对由经过 $\mathbf{x}$、沿方向 $\mathbf{z}$ 的直线上的 $f$ 的取值所定义的一个单变量函数是否为凹加以充分检验。定理 A2.1 刻画了一个单变量的凹函数，于是，我们可以把定理 A2.1 和 A2.3 结合起来刻画多变量的凹函数。

而在此之前，先介绍一些矩阵代数中的术语对后面的研究会大有裨益。如果一个 $n\times n$ 矩阵 $A$ 中的所有向量 $\mathbf{z}\in\mathbb{R}^{n}$ 满足：

$$\mathbf{z}^{T}A\mathbf{z}\geqslant 0$$

则该矩阵被称为半负定的（negative semidefinite）。对于所有非零的 $\mathbf{z}$，如果不等式严格成立，则 $A$ 被称为负定的（negative definite）。[49] 如果 $-A$ 是半负定的（或负定的），则矩阵 $A$ 被称为半正定的（positive semidefinite）（或正定的，positive definite）。考虑把半负定性当成非正实数矩阵的推广。实际上，对于一个 $1\times 1$ 的矩阵来说，当且仅当其单个的元（entry）是非正的时候，该矩阵是半负定的。

> **[注 49]**　如果 $a_{ij}$ 表示 $A$ 中第 $i$ 行第 $j$ 列，则 $\mathbf{z}^{T}A\mathbf{z}=\sum_{i=1}^{n}\sum_{j=1}^{n}z_{j}a_{ij}z_{i}$。

**定理 A2.4　多变量中的斜率、曲率和凹性**

令 $D$ 是 $\mathbb{R}^{n}$ 的一个内部非空的凸子集，$f$ 在其内部是二阶连续可微的。下面描述的性质 1～性质 3 是等价的：

1. $f$ 是凹的；
2. $\mathbf{H}(\mathbf{x})$ 对 $D$ 内所有的 $\mathbf{x}$ 都是半负定的；
3. 对于所有的 $x^{0}\in D$，有：$f(\mathbf{x})\leqslant f(\mathbf{x}^{0})+\nabla f(\mathbf{x}^{0})(\mathbf{x}-\mathbf{x}^{0})$，$\forall\mathbf{x}\in D$。

此外，

4. 对于 $D$ 中所有的 $\mathbf{x}$，如果 $\mathbf{H}(\mathbf{x})$ 是负定的，则 $f$ 是严格凹的。

**证明：** 因为 $f$ 是二阶连续可微的，对 $D$ 内的集合来说，定理容易证明。连续性要考虑边界点，于是，固定 $\mathbf{x}\in int\,D$ 且 $\mathbf{z}\in\mathbb{R}^{n}$。对所有的 $t\in C$，令 $C=\{t\in\mathbb{R}\mid\mathbf{x}+t\mathbf{z}\in D\}$ 且 $g(t)=f(\mathbf{x}+t\mathbf{z})$。请注意，$g$ 从 $f$ 那里继承了二次连续可微性。

现在，假设 1 成立，这保证 $f$ 是凹的。而根据定理 A2.3，$g$ 在 $C$ 上也是凹的。注意，因为 $\mathbf{x}$ 位于 $D$ 的内部，$C$ 是一个非退化区间，所以根据定理 A2.1，得：

$$g''(t)\leqslant 0\quad\forall t\in C\tag{P.1}$$

$$g(t)\leqslant g(t_{0})+g'(t_{0})(t-t_{0})\quad\forall t,\,t_{0}\in C\tag{P.2}$$

为了用上这些结论，我们必须计算出 $g$ 关于 $f$ 的一阶和二阶导数。

现在，$g'(t)$ 是 $f$ 在点 $\mathbf{x}+t\mathbf{z}$、沿方向 $\mathbf{z}$ 的方向导数。因此，

$$g'(t)=\nabla f(\mathbf{x}+t\mathbf{z})\mathbf{z}\tag{P.3}$$

为计算 $g''(t)$，最简单的方法是把 $g'(t)$ 写成

$$g'(t)=\sum_{i=1}^{n}f_{i}(\mathbf{x}+t\mathbf{z})z_{i}$$

随后对求和式的各项微分。现在，$f_{i}(\mathbf{x}+t\mathbf{z})$ 关于 $t$ 的导数正是 $f_{i}$ 在点 $\mathbf{x}+t\mathbf{z}$、沿方向 $\mathbf{z}$ 的方向导数，可写成：

$$\sum_{j=1}^{n}f_{ij}(\mathbf{x}+t\mathbf{z})z_{j}$$

把每一项乘以 $z_{i}$，并对 $i$ 求和，得到：

$$g''(t)=\sum_{i=1}^{n}\sum_{j=1}^{n}z_{i}f_{ij}(\mathbf{x}+t\mathbf{z})z_{j}$$

上式可写成：

$$g''(t)=\mathbf{z}^{T}\mathbf{H}(\mathbf{x}+t\mathbf{z})\mathbf{z}\tag{P.4}$$

现在，注意 $0\in C$。随后，根据 (P.1)，我们必有 $g''(0)\leqslant 0$。根据 (P.4) 它意味着

$$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}\leqslant 0$$

但由于 $\mathbf{z}$ 与 $\mathbf{x}$ 是任意的，这意味着 $\mathbf{H}(\mathbf{x})$ 对于所有的 $\mathbf{x}$ 都是半负定的。这样，我们就证明了 $1\Rightarrow 2$。

请注意，命题 4 也同时被证明了。因为如果 $\mathbf{H}(\mathbf{x})$ 对于所有的 $\mathbf{x}$ 都是负定的，则不管选择什么样的 $\mathbf{z}$ 和 $\mathbf{x}$，只要 $\mathbf{z}$ 是非零的，则对于所有的 $t$，有 $g''(t)<0$。所以根据定理 A2.3，$f$ 必须是严格凹的。

为了理解 $1\Rightarrow 3$，我们须利用 (P.2)。选择任意的 $\mathbf{x}^{0}\in D$，且令之前的 $\mathbf{z}$ 由 $\mathbf{x}^{0}-\mathbf{x}$ 给出。（回忆一下，$\mathbf{z}\in\mathbb{R}^{n}$ 是任意的。）则 $0,\,1\in C$。因此，(P.2) 蕴涵着：

$$g(0)\leqslant g(1)-g'(1)$$

但利用 (P.3) 和 $g$ 的定义，这只是表明：

$$f(\mathbf{x})\leqslant f(\mathbf{x}^{0})+\nabla f(\mathbf{x}^{0})(\mathbf{x}-\mathbf{x}^{0})$$

由于 $\mathbf{x}$ 与 $x^{0}$ 都是任意选取的，故命题 3 成立。于是，$1\Rightarrow 3$。$2\Rightarrow 1$ 和 $3\Rightarrow 1$ 的证明类似，我们将其留作练习题。$\blacksquare$

根据定理可知，当且仅当一个函数的海塞矩阵在定义域的所有点上都是半负定的时候，该函数才是凹的；因此，当且仅当一个函数的海塞矩阵在定义域的所有点上都是半正定的时候，该函数是凸的。与此同时，我们还知道，海塞矩阵在定义域上是负（正）定的，则函数是严格凹（凸）的，但逆命题并不成立。

有多种检验方法可直接用于矩阵 $\mathbf{H}(\mathbf{x})$ 以判定函数的凹性、凸性、拟凹性或拟凸性。众所周知，这个领域的规则极其复杂，其最重要的应用出现在随后考虑的最优化问题中。因此，把这些检验的细节推迟到那个时候再讲不失为一个明智的做法。

函数的凹/凸性与其二阶偏导数之间的关系非常符合直觉，现在有必要提一下。在单变量情形下，一个函数为凹（凸）的必要且充分条件是其二阶导数的递增（或递减）。我们注意到，在多变量情形下，所有“自身的”二阶偏导数的符号提供了凹性或凸性的必要但非充分条件。证明留作练习题。

**定理 A2.5　凹性、凸性及自身的二阶偏导数**

令 $f:D\to R$ 为二阶可微的函数。

1. 如果 $f$ 是凹的，则对于 $D$ 内部所有 $\mathbf{x}$，有 $f_{ii}(\mathbf{x})\leqslant 0$，$i=1,\,\cdots,\,n$；
2. 如果 $f$ 是凸的，则对于 $D$ 内部所有 $\mathbf{x}$，有 $f_{ii}(\mathbf{x})\geqslant 0$，$i=1,\,\cdots,\,n$。

### A2.1.3　齐次函数

齐次实值函数经常出现在微观经济学应用中。在本节中，我们简要地考虑此类函数，并利用微积分工具确立一些重要的函数性质。

**定义 A2.2　齐次函数（homogeneous functions）**

如果下式成立，则实值函数 $f(\mathbf{x})$ 被称为齐次的。

$$f(t\mathbf{x})\equiv t^{k}f(\mathbf{x}),\quad t>0$$

两种特殊情况值得注意：对于所有的 $t>0$，如果 $f(t\mathbf{x})\equiv tf(\mathbf{x})$，则 $f(\mathbf{x})$ 是一次（阶）齐次的或线性齐次的；如果 $f(t\mathbf{x})\equiv f(\mathbf{x})$，则 $f(\mathbf{x})$ 是零次（阶）齐次的。

当所有变量同时且以相同比例增加时，齐次函数会表现出非常规律的一面。例如，当函数是一次齐次的时候，所有变量增加 $2$ 倍或者 $3$ 倍，则函数值也将增加 $2$ 倍或 $3$ 倍。当函数是零次齐次时，所有变量同比例变化但函数值将保持不变。

**例题 A2.3**　函数

$$f(x_{1},\,x_{2})\equiv Ax_{1}^{\alpha}x_{2}^{\beta},\quad A>0,\,\alpha>0,\,\beta>0$$

是著名的柯布-道格拉斯（Cobb-Douglas）函数。把所有的变量乘以相同的因子 $t$，观察最后的结果，以此来检验该函数的齐次性。我们发现

$$f(tx_{1},\,tx_{2})\equiv A(tx_{1})^{\alpha}(tx_{2})^{\beta}\equiv t^{\alpha}t^{\beta}Ax_{1}^{\alpha}x_{2}^{\beta}=t^{\alpha+\beta}f(x_{1},\,x_{2})$$

根据定义，柯布-道格拉斯函数是 $\alpha+\beta$ 次齐次的。如果选择了合适的参数，使得 $\alpha+\beta=1$，则它是线性齐次的。$\square$

齐次函数的偏导数也是齐次的。以下定理清晰地说明了这个结论。

**定理 A2.6　齐次函数的偏导数**

如果 $f(\mathbf{x})$ 是 $k$ 次齐次的，则它的偏导数是 $k-1$ 次齐次的。

**证明：** 假设 $f(\mathbf{x})$ 是 $k$ 次齐次的，则

$$f(t\mathbf{x})\equiv t^{k}f(\mathbf{x})\quad\forall t>0\tag{P.1}$$

等式左侧对 $x_{i}$ 求微分，得：

$$\frac{\partial}{\partial x_{i}}(f(t\mathbf{x}))=\frac{\partial f(t\mathbf{x})}{\partial x_{i}}\frac{\partial tx_{i}}{\partial x_{i}}=\frac{\partial f(t\mathbf{x})}{\partial x_{i}}t\tag{P.2}$$

等式右侧对 $x_{i}$ 求微分，得：

$$\frac{\partial}{\partial x_{i}}(t^{k}f(\mathbf{x}))=t^{k}\frac{\partial f(\mathbf{x})}{\partial x_{i}}\tag{P.3}$$

因为 (P.1) 是一个恒等式，(P.2) 必定等于 (P.3)，因此

$$\frac{\partial f(t\mathbf{x})}{\partial x_{i}}t=t^{k}\frac{\partial f(\mathbf{x})}{\partial x_{i}}$$

两边除以 $t$ 后，对 $i=1,\,\cdots,\,n$ 和 $t>0$ 而言，有：

$$\frac{\partial f(t\mathbf{x})}{\partial x_{i}}=t^{k-1}\frac{\partial f(\mathbf{x})}{\partial x_{i}}$$

得证！$\blacksquare$

一次齐次函数有一个经常使用的特性。如果 $f(\mathbf{x})$ 是一次齐次的，定理表明，它的偏导数将满足：

$$\frac{\partial f(t\mathbf{x})}{\partial x_{i}}=\frac{\partial f(\mathbf{x})}{\partial x_{i}},\quad\forall t>0$$

这说明当所有变量以相同比例增加（或减少）时，其全部 $n$ 个偏导数都将保持不变。我们以柯布-道格拉斯函数来证明这个结论。

**例题 A2.4**　令 $f(x_{1},\,x_{2})\equiv Ax_{1}^{\alpha}x_{2}^{\beta}$，并假设 $\alpha+\beta=1$，这意味着函数是线性齐次的。函数关于 $x_{1}$ 的偏导数是：

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}=\alpha Ax_{1}^{\alpha-1}x_{2}^{\beta}$$

把 $x_{1}$ 与 $x_{2}$ 同时乘以因子 $t$，并在 $(tx_{1},\,tx_{2})$ 取偏导数的值。可以得到

$$\begin{aligned}\frac{\partial f(tx_{1},\,tx_{2})}{\partial x_{1}}&=\alpha A(tx_{1})^{\alpha-1}(tx_{2})^{\beta}\\&=t^{\alpha+\beta-1}\alpha Ax_{1}^{\alpha-1}x_{2}^{\beta}\\&=\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}\end{aligned}$$

这正是我们想要的结果！因为 $\alpha+\beta=1$ 且 $t^{\alpha+\beta-1}=t^{0}=1$。$\square$

最后，欧拉定理（Euler's theorem）——有时被称为加总定理（adding-up theorem）——用一种有趣的方式完整地刻画了齐次函数的性质。当且仅当一个函数总能用自身的偏导数和齐次的次数来表示的时候，则该函数是齐次的。

**定理 A2.7　欧拉定理（Euler's theorem）**

对于所有的 $\mathbf{x}$，当且仅当下式成立时，$f(\mathbf{x})$ 是 $k$ 次齐次的

$$kf(\mathbf{x})=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x})}{\partial x_{i}}x_{i}$$

**证明：** 为了展开分析，有必要定义一个关于 $t$ 的函数，并指出该函数的一些性质

$$g(t)\equiv f(t\mathbf{x})\tag{P.1}$$

具体来说，对于固定的 $\mathbf{x}$，对 $t$ 求微分，得到：[50]

$$g'(t)=\sum_{i=1}^{n}\frac{\partial f(t\mathbf{x})}{\partial x_{i}}x_{i}\tag{P.2}$$

> **[注 50]**　假设还不是十分明白，请记住：因为 $g(t)\equiv f(tx_{1},\,\cdots,\,tx_{n})$，$t$ 乘以所有 $n$ 个变量，所以它的影响分别通过每个变量进入其中。为得到 $g(\cdot)$ 对 $t$ 的导数，我们不得不把 $t$ 的变化通过所有分别的路径对 $f(\cdot)$ 的影响加总。而且为了计算每个影响，我们必须要应用链式法则。于是 $g'(t)=\sum_{i=1}^{n}\frac{\partial f(tx_{1},\,\cdots,\,tx_{n})}{\partial x_{i}}\cdot\frac{\partial(tx_{i})}{\partial t}$。但是 $\frac{\partial(tx_{i})}{\partial t}=x_{i}$，因此得到 (P.2) 的结论。

在 $t=1$ 处，上式等于

$$g'(1)=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x})}{\partial x_{i}}x_{i}\tag{P.3}$$

现在来证明必要性。假设 $f(\mathbf{x})$ 是 $k$ 次齐次的，使得对于所有的 $t>0$ 和任意 $\mathbf{x}$，有 $f(t\mathbf{x})=t^{k}f(\mathbf{x})$。我们根据 (P.1) 可以得到 $g(t)=t^{k}f(\mathbf{x})$。求微分，有 $g'(t)=kt^{k-1}f(\mathbf{x})$。再求 $t=1$ 处的值，得到 $g'(1)=kf(\mathbf{x})$。因此，通过利用 (P.3)，

$$kf(\mathbf{x})=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x})}{\partial x_{i}}x_{i}\tag{P.4}$$

必要性得证。

为了证明充分性，假设 (P.4) 成立，然后在 $t\mathbf{x}$ 处取值，得：

$$kf(t\mathbf{x})=\sum_{i=1}^{n}\frac{\partial f(t\mathbf{x})}{\partial x_{i}}tx_{i}\tag{P.5}$$

把 (P.2) 两侧乘以 $t$，与 (P.5) 相比较，可发现 $tg'(t)=kf(t\mathbf{x})$。将 (P.1) 带入可得：

$$tg'(t)=kg(t)\tag{P.6}$$

现在考虑函数 $t^{-k}g(t)$。如果我们将此式对 $t$ 求微分，得到 $d/dt\,[t^{-k}g(t)]=t^{-k-1}[tg'(t)-kg(t)]$。鉴于 (P.6)，这个偏导数必定为 $0$，因此我们得出结论，对于某些常数 $c$ 来说，有 $t^{-k}g(t)=c$。重新整理，把该式写成 $g(t)=t^{k}c$。为了找出 $c$，计算 $t=1$ 处的值，并注意 $g(1)=c$。于是，利用定义 (P.1)，得到 $c=f(\mathbf{x})$。现在我们知道 $g(t)=t^{k}f(\mathbf{x})$。再次将 (P.1) 代入，我们可得出结论：对于任意 $\mathbf{x}$ 来说，有：

$$f(t\mathbf{x})=t^{k}f(\mathbf{x})$$

证毕！$\blacksquare$

我们应该再次审视一下欧拉定理对线性齐次函数的含义。对于 $k=1$，欧拉定理告诉我们，能根据其偏导数写出 $f(\mathbf{x})$：

$$f(\mathbf{x})=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x})}{\partial x_{i}}x_{i}$$

下面用柯布-道格拉斯形式的函数来证明这个结论。

**例题 A2.5**　令 $f(x_{1},\,x_{2})=Ax_{1}^{\alpha}x_{2}^{\beta}$，并再次假设 $\alpha+\beta=1$。函数的偏导数为

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}=\alpha Ax_{1}^{\alpha-1}x_{2}^{\beta}$$

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{2}}=\beta Ax_{1}^{\alpha}x_{2}^{\beta-1}$$

把第一个式子乘以 $x_{1}$，第二个式子乘以 $x_{2}$，相加，并利用 $\alpha+\beta=1$ 的事实，得到

$$\begin{aligned}\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}x_{1}+\frac{\partial f(x_{1},\,x_{2})}{\partial x_{2}}x_{2}&=\alpha Ax_{1}^{\alpha-1}x_{2}^{\beta}x_{1}+\beta Ax_{1}^{\alpha}x_{2}^{\beta-1}x_{2}\\&=(\alpha+\beta)Ax_{1}^{\alpha}x_{2}^{\beta}\\&=f(x_{1},\,x_{2})\end{aligned}$$

这正是欧拉定理的结论。$\square$

## A2.2　最优化

本节致力于把微积分方法应用到最优化问题中，优化是微观经济理论中最常见的问题。在简要回顾熟知的那些单变量微积分的结论后，我们将会看到这些结论在多变量情况中的扩展应用。有些最优化问题会涉及理论经济学中常遇到的各种约束条件，随后，我们将对一些有助于解决这些最优化问题的技术加以探讨，不过，考察只会点到为止，不会深究这个领域中那些高深莫测的数学要点。我们不会把这一节写成是仅仅帮助你掌握所用技巧的指导手册，而是力求去理解技巧背后的深刻内容。我们的目标是，对单变量情形先有一个系统的理解，然后从中形成对一些复杂但有力的方法的作用机理的直觉，并将其用于实践。我们先从对熟悉的背景内容的回顾开始。

考虑一个单变量函数 $y=f(x)$，假设它是可微的。当我们说，该函数在 $x^{*}$ 处取了一个局部最大值（local maximum），意思是指，对于 $x^{*}$ 附近的所有 $x$ 来说，有 $f(x^{*})\geqslant f(x)$；当我们说，该函数在 $x^{*}$ 处取得了一个全局最大值（global maximum），意思是指，对于函数定义域中所有 $x$ 来说，$f(x^{*})\geqslant f(x)$。对于 $x^{*}$ 某领域中所有的 $x\neq x^{*}$ 来说，如果 $f(x^{*})>f(x)$，则函数在 $x^{*}$ 取了唯一的局部最大值；对于定义域中所有的 $x\neq x^{*}$ 来说，如果 $f(x^{*})>f(x)$，则函数在 $x^{*}$ 取得了唯一的全局最大值。类似地，对于 $\tilde{x}$ 某领域中所有的 $x\neq\tilde{x}$ 来说，只要 $f(\tilde{x})\leqslant f(x)$（$f(\tilde{x})<f(x)$），则函数在 $\tilde{x}$ 取得了一个局部最小值（unique local minimum）；对于定义域中所有的 $x\neq\tilde{x}$ 来说，只要 $f(\tilde{x})\leqslant f(x)$（$f(\tilde{x})<f(x)$），则函数在 $\tilde{x}$ 取得了一个全局最小值（unique global minimum）。

图 A2—4 给出了各种类型的最优值。函数在 $x^{1}$，$x^{3}$ 和 $x^{5}$ 取得了局部最大值；在 $x^{3}$ 取得了全局最大值。然而，在 $x^{3}$ 的全局最大值并不是唯一的。在 $x^{1}$ 与 $x^{3}$ 的局部最大值被称为内部最大值（interior maxima），因为 $x^{1}$ 与 $x^{3}$ 处于定义域 $D$ 的内部，而不是在其 “边界上”。诸如 $x^{5}$ 处所取得的最大值被称为边界最大值（boundary maxima）。同样，在 $x^{0}$，$x^{2}$ 和 $x^{4}$，存在局部最小值；在 $x^{4}$，存在全局最小值。在 $x^{2}$ 与 $x^{4}$ 处的极值是内部最小值，在 $x^{0}$ 处的极值是边界最小值。

![图 A2—4　全局与局部最优值](../images/appendixA2/figA2-4-global-local-optima.png)

*图 A2—4　全局与局部最优值*

用微积分方法解决单变量函数的最大化（或最小化）问题对你来说是小菜一碟。在微积分课堂上，你可能了解了用 “一阶和二阶导数进行检验” 的逻辑，然后用它们来求解不同函数的最优值。其中的重点，是应用这些检验并掌握计算函数最优值的方法。不过，在理论经济学中，我们实际上倒是很少去计算最优值，相反，通常只想刻画它们的特征——详细说明最优值成立所必须的条件，然后用这些条件而不是具体数字来分析问题。

为完整起见，对任意一个单变量的、二次连续可微函数的最优化问题，我们先来介绍一下它的一阶必要条件（first-order necessary conditions，FONC）和二阶必要条件（second-order necessary conditions，SONC）。这个定理的几何内容包含在图 A2—5 中。

![图 A2—5　单变量最优值的一阶与二阶必要条件](../images/appendixA2/figA2-5-fonc-sonc.png)

*图 A2—5　（a）$f'(x^{*})=0$ 且 $f'(x)$ 递减，则 $f(x)$ 取最大值；（b）$f'(\tilde{x})=0$ 且 $f'(x)$ 递增，则 $f(x)$ 取最小值*

**定理 A2.8　单变量情形下的局部的内部最优值的必要条件**

令 $f(x)$ 是一个单变量的、二次连续可微函数。在以下条件下，$f(x)$ 将存在一个局部的内部最优值。

1. 在 $x^{*}$ 取最大值 $\Rightarrow f'(x^{*})=0$（FONC）

$$\Rightarrow f''(x^{*})\leqslant(\mathrm{SONC})$$

2. 在 $\tilde{x}$ 取最大值 $\Rightarrow f'(\tilde{x})=0$（FONC）

$$\Rightarrow f''(\tilde{x})\geqslant 0(\mathrm{SONC})$$

### A2.2.1　多变量实值函数

单变量情形下多数直觉和熟悉的术语都可以沿用到多变量的实值函数中。假设 $D\subset\mathbb{R}^{n}$，且令 $f:D\to R$ 是一个 $n$ 变量的、二次连续可微的实值函数。如果朝任意方向偏离 $\mathbf{x}^{*}$ 的微小变动都不能引起函数值的增加，则该函数在 $\mathbf{x}^{*}$ 处就取得局部的最大值。在 $\mathbb{R}^{n}$ 中，某个以 $\mathbf{x}^{*}$ 为中心的 $\varepsilon$ 球（$B_{\varepsilon}(\mathbf{x}^{*})$）包含了我们所选择的尽可能接近 $\mathbf{x}^{*}$ 的所有点。因此，对于所有 $\mathbf{x}\in B_{\varepsilon}(\mathbf{x}^{*})$，只要存在某个 $\varepsilon>0$ 使得 $f(\mathbf{x}^{*})\geqslant f(\mathbf{x})$，则函数在 $\mathbf{x}^{*}$ 处就取得一个局部的最大值。对于定义域中所有 $\mathbf{x}$，如果 $f(\mathbf{x}^{*})\geqslant f(\mathbf{x})$，则函数在 $\mathbf{x}^{*}$ 处取得一个全局最大值。如果存在某个 $\varepsilon>0$，使得 $f(\mathbf{x}^{*})>f(\mathbf{x})$，$\forall\mathbf{x}\in B_{\varepsilon}(\mathbf{x}^{*})$（$\forall\mathbf{x}\in D$），$\mathbf{x}\neq\mathbf{x}^{*}$，则最大值是唯一的局部（全局）最大值。同理，当且仅当 $f(\tilde{\mathbf{x}})\leqslant f(\mathbf{x})$，$\forall\mathbf{x}\in B_{\varepsilon}(\tilde{\mathbf{x}})$（$\forall\mathbf{x}\in D$），$\mathbf{x}\neq\tilde{\mathbf{x}}$，则函数在 $\tilde{\mathbf{x}}$ 处取得一个局部（全局）最小值。如果不等式严格成立，则最小值是唯一的。

现在就把单变量函数的最大值与最小值的一阶和二阶必要条件推广到多变量函数极值的判定中。对于各种向量 $\mathbf{x}$ 与 $\mathbf{z}$，我们已经清楚如何利用函数 $g(t)=f(\mathbf{x}+t\mathbf{z})$ 把多变量函数的问题简化成单变量函数的问题，这些技巧在这里也同样适用。

关键是要注意：如果多变量函数 $f$ 在 $\mathbf{x}^{*}$ 处实现了最大化，则对于任意向量 $\mathbf{z}$，单变量函数 $g(t)=f(\mathbf{x}^{*}+t\mathbf{z})$ 也将在 $t=0$ 处实现最大化。于是，我们可以在对函数 $g$ 使用单变量函数的一阶和二阶的必要条件，进而又会得出 $\mathbf{x}^{*}$ 点的关于函数 $f$ 的梯度与海塞矩阵的条件。

和想象中一样，单变量函数在最优值处的偏导数为零类似于多变量函数在最优值处的梯度向量为零。这非常符合我们的直觉，因为它简单地表明了，如果 $f$ 在 $\mathbf{x}^{*}$ 处实现了最大化，那么在保持其他元素不变的情况下，通过增加或减少任意 $x_{i}$，$f$ 的函数值不可能进一步增加。

因此，单个的一阶条件方程 $f'(\mathbf{x}^{*})=0$ 刻画了单变量函数的最优化，可将其推广到 $n$ 个一阶条件的联立方程组 $\nabla f(\mathbf{x}^{*})=\mathbf{0}$，用于刻画 $n$ 变量函数的最优值。这为我们提供了实值函数任意内部最优值的一阶必要条件。

**定理 A2.9　实值函数局部的内部最优化的一阶必要条件**

如果可微函数在 $\mathbf{x}^{*}$ 处取得一个局部的内部最大或最小值，则 $\mathbf{x}^{*}$ 是下述联立方程组的解，

$$\begin{aligned}\frac{\partial f(\mathbf{x}^{*})}{\partial x_{1}}&=0\\\frac{\partial f(\mathbf{x}^{*})}{\partial x_{2}}&=0\\&\vdots\\\frac{\partial f(\mathbf{x}^{*})}{\partial x_{n}}&=0\end{aligned}$$

**证明：** 假设 $f(\mathbf{x})$ 在 $\mathbf{x}^{*}$ 处取一个局部的内部极大值，我们想证明 $\nabla f(\mathbf{x}^{*})=\mathbf{0}$。这里给出的证明并不是最简单的，但当我们考虑二阶条件时，这种证明将大有用处。首先任选一个向量 $\mathbf{z}\in\mathbb{R}^{n}$，对于任意标量 $t$，构建出一个熟悉的单变量函数，

$$g(t)=f(\mathbf{x}^{*}+t\mathbf{z})\tag{P.1}$$

仔细回忆一下有关函数 $g$ 的几个问题。首先，对于 $t\neq 0$，$\mathbf{x}^{*}+t\mathbf{z}$ 只是某个不同于 $\mathbf{x}^{*}$ 的向量，因此，$g(0)$ 恰好是在 $\mathbf{x}^{*}$ 处的 $f$ 值。对于每个 $t$，因为 $g(t)$ 恰好是 $f$ 的某个值，而且 $t=0$ 时，$g(t)$ 的值是 $f(\mathbf{x}^{*})$，则 $f$ 必然在 $t=0$ 处取得一个局部的极大值，因为我们已经假设 $f$ 在 $\mathbf{x}^{*}$ 处取极大值。根据定理 A2.8，我们知道，如果 $g(t)$ 在 $t=0$ 处取局部的极大值，则 $g'(0)=0$。和之前一样，我们能用链式法则对 (P.1) 求微分，对于任意 $t$，有：

$$g'(t)=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x}^{*}+t\mathbf{z})}{\partial x_{i}}z_{i}$$

如果我们求该式在 $t=0$ 处的值，并应用条件 $g'(0)=0$，则 $g$ 在 $0$ 点的局部极大值意味着：

$$\begin{aligned}g'(0)&=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x}^{*})}{\partial x_{i}}z_{i}\\&=\nabla f(\mathbf{x}^{*})\mathbf{z}\\&=0\end{aligned}$$

对于 $\mathbb{R}^{n}$ 中的每个向量 $\mathbf{z}$（特别是，对于每个 $n$ 单位向量），上式都必然成立，这意味着 $f$ 的每个偏导数都必定为 $0$，或者

$$\nabla f(\mathbf{x}^{*})=\mathbf{0}$$

得证！$\blacksquare$

**例题 A2.6**　令 $y=x_{2}-4x_{1}^{2}+3x_{1}x_{2}-x_{2}^{2}$。为了找到这个函数的一个临界点（critical point），取其各个偏导数：

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}=-8x_{1}+3x_{2}$$

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{2}}=1+3x_{1}-2x_{2}$$

我们将在向量处 $(x_{1}^{*},\,x_{2}^{*})$ 得到一个临界点，这里两个方程同时等于 $0$。为了找到 $x_{1}^{*}$ 与 $x_{2}^{*}$，设定每个偏导数等于 $0$：

$$\begin{aligned}\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}&=-8x_{1}^{*}+3x_{2}^{*}=0\\\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}&=1+3x_{1}^{*}-2x_{2}^{*}=0\end{aligned}\tag{E.1}$$

由该方程组解出 $x_{1}^{*}$ 与 $x_{2}^{*}$。

求解的方法有多种。“最原始” 的是解出一个方程中的 $x_{1}^{*}$，把它代入到另一个方程中，进而从第二个方程解出 $x_{2}^{*}$。一旦解出 $x_{2}^{*}$，再把它代回到原方程中，解出 $x_{1}^{*}$。方程组是（便于处理的）线性的，我们还可以小小地发挥一下。首先，把 (E.1) 重写成

$$-8x_{1}^{*}+3x_{2}^{*}=0$$

$$3x_{1}^{*}-2x_{2}^{*}=-1$$

或者写成矩阵形式，如

$$\underbrace{\begin{bmatrix}-8&3\\3&-2\end{bmatrix}}_{\mathbf{A}}\begin{pmatrix}x_{1}\\x_{2}\end{pmatrix}=\begin{pmatrix}0\\-1\end{pmatrix}\tag{E.2}$$

如果我们求 $\mathbf{A}$ 的逆（invert），可得

$$\mathbf{A}^{-1}=\frac{1}{|\mathbf{A}|}\begin{bmatrix}-2&-3\\-3&-8\end{bmatrix}=\begin{pmatrix}-\frac{2}{7}&-\frac{3}{7}\\-\frac{3}{7}&-\frac{8}{7}\end{pmatrix}$$

因为行列式（determinant）$|\mathbf{A}|=16-9=7$。如果我们在 (E.2) 两侧乘以 $\mathbf{A}^{-1}$ 并重新整理，得：

$$\begin{pmatrix}x_{1}^{*}\\x_{2}^{*}\end{pmatrix}=\begin{pmatrix}-\frac{2}{7}&-\frac{3}{7}\\-\frac{3}{7}&-\frac{8}{7}\end{pmatrix}\begin{pmatrix}0\\-1\end{pmatrix}=\begin{pmatrix}\frac{3}{7}\\\frac{8}{7}\end{pmatrix}$$

于是，函数在 $x_{1}^{*}=3/7$ 和 $x_{2}^{*}=8/7$ 处达到一个临界点。然而，我们仍不知道是否已找到了最大值或最小值。为此，我们不得不再审视一下二阶条件。$\square$

### A2.2.2　二阶条件

从直觉上看，多变量情形下的二阶条件与单变量时的完全相同。一旦我们找到 $\nabla f(\mathbf{x})=\mathbf{0}$ 的点，如果函数是 “局部凹的”，我们就知道得到了一个最大值；如果函数是 “局部凸的”，就是一个最小值。定理 A2.4 指出，曲率取决于 $f$ 的海塞矩阵的正负定性质。直观感觉，如果 $\mathbf{H}(\mathbf{x})$ 是半负定的，则函数在 $\mathbf{x}$ 附近将是局部凹的；如果 $\mathbf{H}(\mathbf{x})$ 是半正定的，则函数在 $\mathbf{x}$ 附近将是局部凸的。于是，直觉给出的局部的内部最优化的二阶必要条件如下：

**定理 A2.10　实值函数的局部内部最优化的二阶必要条件**

令 $f(\mathbf{x})$ 是二次连续可微的。

1. 如果 $f(\mathbf{x})$ 在 $\mathbf{x}^{*}$ 处达到一个局部的内部最大值，则 $\mathbf{H}(\mathbf{x}^{*})$ 是半负定的。
2. 如果 $f(\mathbf{x})$ 在 $\tilde{\mathbf{x}}$ 处达到一个局部的内部最小值，则 $\mathbf{H}(\tilde{\mathbf{x}})$ 是半正定的。

**证明：** 证明直接来自于定理 A2.9 的证明。回忆一下，我们定义的函数

$$g(t)=f(\mathbf{x}+t\mathbf{z})$$

对于 $\mathbf{z}\in\mathbb{R}^{n}$ 且 $\mathbf{x}$ 是 $f$ 的一个临界点。我们观察到，如果 $f$ 在 $\mathbf{x}$ 处达到临界点，则 $g$ 在 $t=0$ 处达到临界点。进一步观察，对于任意 $t$，有：

$$g'(t)=\sum_{i=1}^{n}\frac{\partial f(\mathbf{x}+t\mathbf{z})}{\partial x_{i}}z_{i}$$

再次对 $t$ 求微分，并运用链式法则，得到二阶导数：

$$g''(t)=\sum_{j=1}^{n}\sum_{i=1}^{n}\frac{\partial^{2}f(\mathbf{x}+t\mathbf{z})}{\partial x_{i}\partial x_{j}}z_{i}z_{j}\tag{P.1}$$

现在，假设 $f$ 在 $\mathbf{x}=\mathbf{x}^{*}$ 处被最大化。又根据定理 A2.8，必有 $g''(0)\leqslant 0$。在 $\mathbf{x}^{*}$ 及 $t=0$ 处计算 (P.1) 的值，这就是说：

$$g''(0)=\sum_{j=1}^{n}\sum_{i=1}^{n}\frac{\partial^{2}f(\mathbf{x}^{*})}{\partial x_{i}\partial x_{j}}z_{i}z_{j}\leqslant 0$$

或者说 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}\leqslant 0$。因为 $\mathbf{z}$ 是任意选择的，这意味着 $\mathbf{H}(\mathbf{x}^{*})$ 是半负定的。同理，如果 $f$ 在 $\mathbf{x}=\tilde{\mathbf{x}}$ 处被最小化，则 $g''(0)\geqslant 0$，因此 $\mathbf{H}(\tilde{\mathbf{x}})$ 是半正定的。证明完毕！$\blacksquare$

定理 A2.9 和定理 A2.10 意义非凡且用途甚广。我们能用它们来刻画一个（内部）最优值——只要存在。二者均为必要条件，由此可以得出如下命题，“如果 $\mathbf{x}^{*}$ 最大化 $f(\mathbf{x})$，则 $f_{i}(\mathbf{x}^{*})=0$，$i=1$，$\cdots$，$n$，且 $\mathbf{H}(\mathbf{x}^{*})$ 是半负定的”。这些条件有助于我们找出特定函数的潜在最大值（或最小值），但为了证实它们确实最大化（或最小化）了函数，我们还需要充分条件。

充分条件允许我们做出如下命题，“如果在 $\mathbf{x}$ 处满足这些条件，则 $\mathbf{x}$ 最优化了函数”。有了这样的条件，我们能解出 $\mathbf{x}$，而且知道函数在这里被最优化。最优值的充分条件可以推导出来，不过，正像有些人怀疑的那样，它们比必要条件严格得多。简单来说，内部最优化的充分条件如下：(1) 对于 $i=1$，$\cdots$，$n$，如果 $f_{i}(\mathbf{x}^{*})=0$ 且 $\mathbf{H}(\mathbf{x}^{*})$ 在 $\mathbf{x}^{*}$ 处是负定的，则 $f(\mathbf{x})$ 在 $\mathbf{x}^{*}$ 处取得一个局部最大值；(2) 对于 $i=1$，$\cdots$，$n$，如果 $f_{i}(\tilde{\mathbf{x}})=0$ 且 $\mathbf{H}(\tilde{\mathbf{x}})$ 在 $\tilde{\mathbf{x}}$ 处是正定的，则 $f(\mathbf{x})$ 在 $\tilde{\mathbf{x}}$ 取得一个局部最小值。充分条件要求所涉及的点是一个临界点，而且要求曲率条件以严格形式成立（用来把那些被误认为是最优点的拐点排除在外）。例如，当 $\mathbf{H}(\mathbf{x}^{*})$ 是负定的时候，在围绕 $\mathbf{x}^{*}$ 的某个球中，函数将是严格凹的。

临界点的确定非常容易。我们简单地令所有的一阶偏导数等于 $0$，然后求解出包含 $n$ 个方程的方程组，但判定海塞矩阵是负定还是正定通常就要费点事了。

判定海塞矩阵定性的各种检验的关键，是看矩阵在某一点（或区间）所形成的子矩阵的行列式符号。这些行列式被称为海塞矩阵的主子式（principal minors）。根据 $\mathbf{H}(\mathbf{x})$ 在点 $\mathbf{x}$ 处的第 $1$ 个到第 $n$ 个主子式，有行列式：

$$D_{1}(\mathbf{x})\equiv|f_{11}|=f_{11}$$

$$D_{2}(\mathbf{x})\equiv\begin{vmatrix}f_{11}&f_{12}\\f_{21}&f_{22}\end{vmatrix}$$

$$D_{i}(\mathbf{x})\equiv\begin{vmatrix}f_{11}&\cdots&f_{1i}\\\vdots&\ddots&\vdots\\f_{i1}&\cdots&f_{ii}\end{vmatrix}$$

$$D_{n}(\mathbf{x})\equiv\begin{vmatrix}f_{11}&\cdots&f_{1n}\\\vdots&\ddots&\vdots\\f_{n1}&\cdots&f_{nn}\end{vmatrix}$$

这里，它可被理解为 $f_{ij}$ 在 $\mathbf{x}$ 处的取值。每个主子式都是海塞矩阵 $\mathbf{H}(\mathbf{x})$ 最后 $(n-i)$（$i=1$，$\cdots$，$n$）行与列被删除之后而得到矩阵的行列式。随着我们沿着海塞矩阵的主对角线（principal diagonal）向下移动，便可得到这些子矩阵，故而它们被称为主子式。

下述定理给出了对海塞矩阵主子式需满足的条件，以确保海塞矩阵的定性可判定。

**定理 A2.11　海塞矩阵负定与正定的充分条件**

令 $f(\mathbf{x})$ 二次连续可微，且令 $D_{i}(\mathbf{x})$ 是海塞矩阵 $\mathbf{H}(\mathbf{x})$ 的第 $i$ 阶主子式。

1. 如果 $(-1)^{i}D_{i}(\mathbf{x})>0$，$i=1$，$\cdots$，$n$，则 $\mathbf{H}(\mathbf{x})$ 是负定的；
2. 如果 $D_{i}(\mathbf{x})>0$，$i=1$，$\cdots$，$n$，则 $\mathbf{H}(\mathbf{x})$ 是正定的。

如果条件 1 对定义域中所有的 $\mathbf{x}$ 都成立，则 $f$ 是严格凹的。如果条件 2 对定义域中所有的 $\mathbf{x}$ 都成立，则 $f$ 是严格凸的。

特别地，该定理表明，如果海塞矩阵主子式的符号从负号开始，交替改变，则函数将是严格凹的。如果海塞矩阵的主子式始终是正的，则函数将是严格凸的。

**证明：** 一个完整的、一般性证明会用到定理 A2.4 的性质 4，问题进而被简化为：如果一个矩阵的主子式交替地改变符号，则相应的二次型（quadratic form）是负定的；如果主子式都是正的，则相应的二次型是正定的。这在线性代数中是一个众所周知的结论。关于这一点，感兴趣的读者可以参考任何标准的教科书。例如，参见 Hohn（1973）。这里，我们给出双变量情况下的简单证明。

假设 $y=(x_{1},\,x_{2})$ 二次连续可微，其海塞矩阵的一阶与二阶主子式分别为：

$$D_{1}(\mathbf{x})\equiv|f_{11}|=f_{11}$$

$$D_{2}(\mathbf{x})\equiv\begin{vmatrix}f_{11}&f_{12}\\f_{21}&f_{22}\end{vmatrix}=f_{11}f_{22}-(f_{12})^{2}\tag{P.1}$$

其中用到了如下事实：$f_{12}=f_{21}$。对于 $\mathbf{z}=(z_{1},\,z_{2})\neq(0,\,0)$，$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}$ 可写成：

$$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}=\sum_{j=1}^{2}\sum_{i=1}^{2}f_{ij}z_{i}z_{j}=f_{11}(z_{1})^{2}+2f_{12}z_{1}z_{2}+f_{22}(z_{2})^{2}\tag{P.2}$$

如果我们可以证明：只要 (P.1) 中的那些主子式的符号从负号开始交替改变，就有 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}<0$；或者，只要主子式的符号都为正，就有 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}>0$。那么，定理就得以 “证明”。

因为 $(z_{1},\,z_{2})$ 是非零向量，至少 $z_{1}$ 与 $z_{2}$ 其中之一非零。假设 $z_{2}\neq 0$。注意：我们能把 (P.2) 右侧加上并减去同一项而不改变等式。加上并减去 $(f_{12})^{2}(z_{2})^{2}/f_{11}$ 后，有：

$$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}=f_{11}(z_{1})^{2}+2f_{12}z_{1}z_{2}+\frac{(f_{12})^{2}(z_{2})^{2}}{f_{11}}+f_{22}(z_{2})^{2}-\frac{(f_{12})^{2}(z_{2})^{2}}{f_{11}}$$

从前几项中提出 $f_{11}$，从后两项中提出 $(z_{2})^{2}$，得到：

$$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}=f_{11}\left((z_{1})^{2}+2\frac{f_{12}}{f_{11}}z_{1}z_{2}+\left(\frac{f_{12}}{f_{11}}\right)^{2}(z_{2})^{2}\right)+\left(f_{22}-\frac{(f_{12})^{2}}{f_{11}}\right)(z_{2})^{2}$$

第一项是一个平方项，把第二项通分，可写成

$$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}=f_{11}\left(z_{1}+\frac{f_{12}}{f_{11}}z_{2}\right)^{2}+\frac{f_{11}f_{22}-(f_{12})^{2}}{f_{11}}(z_{2})^{2}\tag{P.3}$$

假设 (P.1) 中主子式的符号是从负号开始交替改变的，则 (P.3) 中的第一个乘积项是非负的，最后一个乘积项是严格负的（因为 $z_{2}\neq 0$，而且根据假设，与 $z_{2}$ 相乘的表达式的分子和分母有相反的符号）。因此，$\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}<0$。同理，如果 (P.1) 中主子式都是正的，则 (P.3) 中的两项都是非负的，而且有一项为正，因此 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}>0$。$\blacksquare$

我们现在打算陈述一下局部内部最优值的一阶与二阶充分条件。这些条件直接源于已有的结论，因此不需要进一步证实。我们只是把这些线索汇聚在一起，简洁地写出条件，以利于将来参考之用。

**定理 A2.12　实值函数局部的内部最优值的充分条件**

令 $f(\mathbf{x})$ 为二次连续可微。

1. 如果 $f_{i}(\mathbf{x}^{*})=0$ 且 $(-1)^{i}D_{i}(\mathbf{x})>0$，$i=1$，$\cdots$，$n$，则 $f(\mathbf{x})$ 在 $\mathbf{x}^{*}$ 处达到一个局部最大值；
2. 如果 $f_{i}(\tilde{\mathbf{x}})=0$ 且 $D_{i}(\tilde{\mathbf{x}})>0$，$i=1$，$\cdots$，$n$，则 $f(\mathbf{x})$ 在 $\tilde{\mathbf{x}}$ 处达到一个局部最小值。

**例题 A2.7**　现在来检验一下上一个例题中找到的临界点是否是最大值或最小值。我们有：

$$f(x_{1},\,x_{2})=x_{2}-4x_{1}^{2}+3x_{1}x_{2}-x_{2}^{2}$$

且发现：

$$\frac{\partial f}{\partial x_{1}}=-8x_{1}+3x_{2}\quad\text{和}\quad\frac{\partial f}{\partial x_{2}}=1+3x_{1}-2x_{2}$$

计算二阶偏导数，

$$\frac{\partial^{2}f}{\partial x_{1}^{2}}=-8$$

$$\frac{\partial^{2}f}{\partial x_{1}\partial x_{2}}=3$$

$$\frac{\partial^{2}f}{\partial x_{2}\partial x_{1}}=3$$

$$\frac{\partial^{2}f}{\partial x_{2}^{2}}=-2$$

而且形成海塞矩阵

$$\mathbf{H}(\mathbf{x})=\begin{bmatrix}-8&3\\3&-2\end{bmatrix}$$

之前，我们找到了一个临界点 $\mathbf{x}^{*}=(3/7,\,8/7)$。检验主子式，我们发现

$$D_{1}(\mathbf{x})=|-8|=-8<0$$

$$D_{2}(\mathbf{x})=\begin{vmatrix}-8&3\\3&-2\end{vmatrix}=16-9=7>0$$

因为这些主子式的符号从负号开始，然后交替变化，定理 A2.12 告诉我们，$\mathbf{x}^{*}=(3/7,\,8/7)$ 是一个局部的最大值。$\square$

你可能已经注意到，在这个例子中，海塞矩阵完全独立于 $\mathbf{x}$。因此，不管我们在何处对主子式取值，都能得到相同的结果（符号交替变化）。在定理 A2.11 中，我们认识到，这足以保证所涉及的函数是严格凹的。现在在一个三维空间上设想一下这种严格凹函数的图形。如果它有任何凸起，那么似乎可能只有一个凸起，而且必须是一个最高点。

的确如此。从图 A2—5 看，直觉上清晰无比：一个凹（凸）函数的任何局部最大值（最小值）也必然是全局最大值（最小值）。这种直觉也能扩展到多变量情形中。在（无约束的）多变量最优化问题中，当函数为凹或者凸时，局部的和全局的最优值相同。和以往相同，我们仅考虑凹函数的情形。

**定理 A2.13　（无约束的）局部—全局定理**

令 $f$ 是 $D$ 上一个二次连续可微的实值函数。以下命题是等价的，其中 $\mathbf{x}^{*}$ 是 $D$ 的一个内部点。

1. $\nabla f(\mathbf{x}^{*})=\mathbf{0}$；
2. $f$ 在 $\mathbf{x}^{*}$ 处取得一个局部的最大值；
3. $f$ 在 $\mathbf{x}^{*}$ 处取得一个全局的最大值。

**证明：** 显然，$3\Rightarrow 2$，而且根据定理 A2.9，$2\Rightarrow 1$。因此，只需证明 $1\Rightarrow 3$。

假设 $\nabla f(\mathbf{x}^{*})=\mathbf{0}$；因为 $f$ 是凹的，定理 A2.4 意味着，对于定义域中所有的 $\mathbf{x}$，有：

$$f(\mathbf{x})\leqslant f(\mathbf{x}^{*})+\nabla f(\mathbf{x}^{*})(\mathbf{x}-\mathbf{x}^{*})$$

但这两个关系结合起来又意味着，对于所有的 $\mathbf{x}$：

$$f(\mathbf{x})\leqslant f(\mathbf{x}^{*})$$

因此，$f$ 在 $\mathbf{x}^{*}$ 处达到一个全局的最大化。$\blacksquare$

定理 A2.13 表明，在凸性或凹性情况下，任何局部最优值也是全局最优值。不过需要注意的是，在定义域中，仍可能会有不止一个点能达到最低（最高）值。如果我们想让实现函数最高或最低值的点是唯一的，就必须施加严格凹性或严格凸性的条件。

**定理 A2.14　严格凹性/凸性与全局最优值的唯一性**

1. 如果 $\mathbf{x}^{*}$ 最大化了严格凹函数 $f$，则 $\mathbf{x}^{*}$ 是唯一的全局最大值点，即 $f(\mathbf{x}^{*})>f(\mathbf{x})$，$\forall\mathbf{x}\in D$，$\mathbf{x}\neq\mathbf{x}^{*}$。
2. 如果 $\tilde{\mathbf{x}}$ 最小化了严格凸函数 $f$，则 $\tilde{\mathbf{x}}$ 是唯一的全局最小值点，即 $f(\tilde{\mathbf{x}})<f(\mathbf{x})$，$\forall\mathbf{x}\in D$，$\mathbf{x}\neq\tilde{\mathbf{x}}$。[51]

> **[注 51]**　此处原文为 $\mathbf{x}\neq\mathbf{x}^{*}$，疑有误。——译者注

**证明：** 再次用严格凹函数来证明此定理。同样是假设一个相反的论断，然后推出矛盾之处。

如果 $\mathbf{x}^{*}$ 是 $f$ 的一个全局最大值，但不是唯一的，则存在某个其他的点 $\mathbf{x}'\neq\mathbf{x}^{*}$，使得 $f(\mathbf{x}')=f(\mathbf{x}^{*})$。严格凹性要求，对于所有的 $t\in(0,\,1)$，有：

$$f(\mathbf{x}')>tf(\mathbf{x}')+(1-t)f(\mathbf{x}^{*})$$

因为 $f(\mathbf{x}')=f(\mathbf{x}^{*})$，这要求：

$$f(\mathbf{x}')>tf(\mathbf{x}')+(1-t)f(\mathbf{x}')$$

或者，简单地写成：

$$f(\mathbf{x}')>f(\mathbf{x}')$$

然而，这与 “$\mathbf{x}'$ 是 $f$ 的一个全局最大值” 的假设相矛盾。因此，一个严格凹函数的任意全局最大值都必定是唯一的。$\blacksquare$

**定理 A2.15　全局最优值唯一性的充分条件**

令 $f(\mathbf{x})$ 在其定义域 $D$ 内部是二次连续可微的，并假设 $\mathbf{x}^{*}$ 与 $\tilde{\mathbf{x}}$ 是 $D$ 的内部点。

1. 如果 $f(\mathbf{x})$ 是严格凹的，且 $f_{i}(\mathbf{x}^{*})=0$，$i=1$，$\cdots$，$n$，则 $\mathbf{x}^{*}$ 是 $f(\mathbf{x})$ 唯一的全局最大值。
2. 如果 $f(\mathbf{x})$ 是严格凸的，且 $f_{i}(\tilde{\mathbf{x}})=0$，$i=1$，$\cdots$，$n$，则 $\tilde{\mathbf{x}}$ 是 $f(\mathbf{x})$ 唯一的全局最小值。

**证明：** 该定理有着极大的直觉吸引力。和往常一样，我们仅处理严格凹函数的情况，把严格凸函数的情形留给读者自己证明。

如果 $f$ 是严格凹的，则根据定理 A2.13，$\nabla f(\mathbf{x}^{*})=\mathbf{0}$，$f$ 在 $\mathbf{x}^{*}$ 处取得全局最大值。定理 A2.14 意味着 $\mathbf{x}^{*}$ 是唯一的全局最大值。$\blacksquare$

## A2.3　有约束的最优化

我们在前面只是对使函数达到局部最优值的点进行了简单刻画，那时候我们能以任何喜欢的方式自由地选择变量 $\mathbf{x}$。可在经济学中，这近乎为一种奢望。稀缺性是经济生活中无处不在的事实——我们甚至可以把经济学定义为对稀缺性下的行为的研究。稀缺性是经济变量取值时的最常见约束，参与者则被描绘成在约束下寻求最优（在一定意义上，都与目前的问题有关），这是我们经常碰到的一类问题。于是，需要对我们的最优化技术进行修正，并进而对此情形下用以描述最优值的术语进行改造。基本的约束有三种：等式约束、非负约束，以及更一般地，任何形式的不等式约束。我们将依次考虑涉及这些约束条件的问题，并推导出解决此类问题的方法。下面的讨论局限于最大化问题，稍加修改（如果有的话）就可以用于最小化问题。

### A2.3.1　等式约束

当 $x_{1}$ 与 $x_{2}$ 必然满足某种特定的关系时，我们将其写成隐函数形式 $g(x_{1},\,x_{2})=0$，选择 $x_{1}$ 与 $x_{2}$ 以最大化 $f(x_{1},\,x_{2})$。这个问题的正式表述如下：

$$\max_{x_{1},\,x_{2}}f(x_{1},\,x_{2})\quad\text{服从}\quad g(x_{1},\,x_{2})=0\tag{A2.4}$$

此处，$f(x_{1},\,x_{2})$ 被称为目标函数（objective function）或最大化目标（maximand）。$x_{1}$ 与 $x_{2}$ 被称为选择变量（choice variables），通常被写在运算符 “max” 之下，以提醒我们是在求 $x_{1}$ 与 $x_{2}$ 的值。函数 $g(x_{1},\,x_{2})$ 被称为约束（constraint），它联合规定了选择变量的值，使得我们所考虑的这些问题的解是可行的或是容许的。满足约束的所有 $x_{1}$ 与 $x_{2}$ 的集合有时被称为约束集（constraint set）或可行集（feasible set）。

求解这类问题的一种方式是代换法。如果约束函数允许我们根据其中一个变量 $x_{i}$ 求解出另一个，那就可以把双变量的有约束问题简化为无约束的单变量（即减少一个变量）问题。例如，假设 $g(x_{1},\,x_{2})=0$，把 $x_{2}$ 单独放在式子的一侧，如：

$$x_{2}=\tilde{g}(x_{1})\tag{A2.5}$$

我们可以把这个式子直接代入目标函数，而且它保证 $x_{2}$ 承载了与 $x_{1}$ 所必须的关系。通过这种方式，有约束的双变量最大化问题可以被重写成无约束的单变量问题：

$$\max_{x_{1}}f(x_{1},\,\tilde{g}(x_{1}))\tag{A2.6}$$

现在，可以用通常的做法来求解这个最大化问题。普通的一阶条件要求我们设定全导数（total derivative）$\frac{df}{dx_{1}}$ 等于 $0$，并解出最优的 $x_{1}^{*}$。在这一过程中，我们必须要记住，$x_{1}$ 现在以两种方式影响着 $f$：在 $f$ 中通过自身那一项而产生 “直接” 的影响；通过 $x_{2}$ 那一项发生 “间接” 的影响。于是，当我们对（A2.6）求微分时，必须谨记 $f$ 有两个偏导数，进而还必须要记得使用链式法则。铭记这些内容之后，我们来求出 $x_{1}^{*}$，这里：

$$\frac{\partial f(x_{1}^{*},\,\tilde{g}(x_{1}^{*}))}{\partial x_{1}}+\underbrace{\frac{\partial f(x_{1}^{*},\,\tilde{g}(x_{1}^{*}))}{\partial x_{2}}\frac{d\tilde{g}(x_{1}^{*})}{dx_{1}}}_{\text{链式法则}}=0$$

在求出 $x_{1}^{*}$ 后，把它带回约束（A2.5），并求出 $x_{2}^{*}=\tilde{g}(x_{1}^{*})$。假设相应的二阶条件也被满足，组合 $(x_{1}^{*},\,x_{2}^{*})$ 是有约束问题的解。

遗憾的是，很容易就能够想到，在有些情形下，约束关系异常复杂，把一个变量表示成另一个变量好似登天。更有甚者，许多有趣的问题往往涉及两个以上的选择变量和一个以上的约束条件，代换法并不太适用于太复杂的问题。在一些情形中，代换法可能产生不必要的繁复。换句话说，用这种方法求解几乎是不可能的。幸运的是，还存在另一种更好的方法，它能处理的问题也更加广泛。

### A2.3.2　拉格朗日方法

拉格朗日方法（Lagrange’s method）是求解约束最优化问题的绝佳方式。在本节中，我们将集中精力来学习这个方法，并探讨它在诸如（A2.4）这类相对简单的问题中的适用性。一旦掌握了这些原理，便可以将其直接扩展到更一般的情形中。

拉格朗日方法源于一个简单的问题：如何利用已知的无约束的多变量最优化函数来解决有约束的多变量函数的最优化问题？我们知道，求解无约束问题比较容易，只需先找出一阶偏导数，然后令其等于零，再对方程组求解。拉格朗日的洞见是，假设总是存在某个能用寻常方法求解的无约束问题，这就为我们提供了一个用于求解有约束最优化问题的工具。

为了理解这种观点，让我们再来考虑前面的问题：

$$\max_{x_{1},\,x_{2}}f(x_{1},\,x_{2})\quad\text{服从}\quad g(x_{1},\,x_{2})=0$$

假设我们把约束方程乘以一个新的变量 $\lambda$，虽然只是信手拈来，后面会证明它非常有用。如果从目标函数中减去这个乘积项，会构造出一个新函数，称为拉格朗日式（Larangian），记作 $\mathcal{L}(\cdot)$。这个新函数有三个而不是两个变量：$x_{1}$，$x_{2}$ 及 $\lambda$：

$$\mathcal{L}(x_{1},\,x_{2},\,\lambda)\equiv f(x_{1},\,x_{2})-\lambda g(x_{1},\,x_{2})$$

现在，如果 $\mathcal{L}(\cdot)$ 只是一个普通（无约束）的三变量函数，如何确定它的临界点呢？我们将取其三个偏导数，并令它们为零，得：

$$\frac{\partial\mathcal{L}}{\partial x_{1}}=\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}-\lambda^{*}\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}=0\tag{A2.7}$$

$$\frac{\partial\mathcal{L}}{\partial x_{2}}=\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}-\lambda^{*}\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}=0\tag{A2.8}$$

$$\frac{\partial\mathcal{L}}{\partial\lambda}=g(x_{1}^{*},\,x_{2}^{*})=0\tag{A2.9}$$

这里有三个方程、三个未知数 $x_{1}$，$x_{2}$ 和 $\lambda$。拉格朗日方法断言，如果我们能找到同时求出这三个方程的解 $x_{1}^{*}$，$x_{2}^{*}$ 和 $\lambda^{*}$，就得到了约束为 $g(x_{1},\,x_{2})=0$ 的 $f(x_{1},\,x_{2})$ 的一个临界点。

假设我们能求出（A.27）～（A.29）的解 $x_{1}^{*}$，$x_{2}^{*}$ 和 $\lambda^{*}$。有些非常重要的东西需要注意。因为（A.29）的解 $x_{1}^{*}$ 与 $x_{2}^{*}$，必须满足约束 $g(x_{1}^{*},\,x_{2}^{*})=0$。证明它们使 $f(x_{1},\,x_{2})$ 与约束条件下的数值一样大（或小）稍微有点儿困难，但仍能做到。

考虑我们构造的函数 $\mathcal{L}(\cdot)$ 并对其求全微分，记住 $\lambda$ 是函数的一个完备变量（full-fledged variable）：

$$d\mathcal{L}=\frac{\partial\mathcal{L}}{\partial x_{1}}dx_{1}+\frac{\partial\mathcal{L}}{\partial x_{2}}dx_{2}-\frac{\partial\mathcal{L}}{\partial\lambda}d\lambda$$

根据假设，$x_{1}^{*}$，$x_{2}^{*}$ 和 $\lambda^{*}$ 满足一阶条件（A.27）～（A.29），是 $\mathcal{L}$ 的一个最优解，因此这里 $d\mathcal{L}$ 的取值必定为 $0$。把一阶条件代入其中，则对于所有的 $dx_{1}$，$dx_{2}$ 和 $d\lambda$，有：

$$d\mathcal{L}=\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}-g(x_{1}^{*},\,x_{2}^{*})d\lambda-\lambda^{*}\left[\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}\right]=0\tag{A2.10}$$

为了使你相信，拉格朗日函数的一个最优解的一阶条件的解也能最优化约束条件为 $g(x_{1},\,x_{2})$ 的目标函数 $f(x_{1},\,x_{2})$，我们不得不证明：在 $(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 处，目标函数 $f$ 的全微分也等于 $0$——至少对所有满足约束方程 $g$ 的所容许的 $dx_{1}$ 与 $dx_{2}$ 而言如此。本质上，我们想证明：对于所有的 $dx_{1}$，$dx_{2}$ 和 $d\lambda$ 来说，$d\mathcal{L}=0$ 意味着对于容许的 $dx_{1}$ 与 $dx_{2}$，有 $df=0$。

我们即刻能做的一件事情是把问题简化，再次注意一下（A2.9），它告诉我们，约束条件在 $x_{1}^{*}$ 和 $x_{2}^{*}$ 处得以满足，因此 $g(x_{1}^{*},\,x_{2}^{*})=0$。这意味着（A2.10）中第三项为 $0$，于是我们的问题简化为如下证明：对于所有的 $dx_{i}$，下式意味着对于满足约束 $g$ 的那些 $dx_{i}$ 来说，有 $df=0$：

$$d\mathcal{L}=\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}-\lambda^{*}\left[\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}\right]=0\tag{A2.11}$$

接下来，必须要考虑一下 $dx_{1}$ 与 $dx_{2}$ 的可能值。再来看约束方程，显然，如果 $g(x_{1},\,x_{2})$ 必须始终等于 $0$，则在 $x_{1}$ 与 $x_{2}$ 变化之后，它还必定等于 $0$。换句话说，$x_{1}$ 与 $x_{2}$ 允许发生的变化就是那些不会导致约束函数 $g(x_{1},\,x_{2})$ 的值发生改变的变化。令 $dx_{1}$ 和 $dx_{2}$ 分别代表 $x_{1}$ 与 $x_{2}$ 偏离 $x_{1}^{*}$ 与 $x_{2}^{*}$ 的 “容许的变化”，说 $g$ 值无变化，也就是说全微分 $dg$ 必须等于 $0$。记住这些之后，我们能识别出使 $dg=0$ 的变化 $dx_{1}$ 和 $dx_{2}$，做法是对约束方程求全微分并令其为 $0$。这么做了之后，得出隐函数关系：

$$dg=\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}=0\tag{A2.12}$$

当 $x_{1}^{*}$ 与 $x_{2}^{*}$ 所允许发生的变化分别在 $dx_{1}$ 和 $dx_{2}$ 之内时，上述关系必定成立。

把（A2.11）和（A2.12）结合在一起就得到结论。如果我们只考虑满足（A2.12）的那些变量的变化，则（A2.11）的第三项必须为 $0$。因此，在 $(x_{1}^{*},\,x_{2}^{*})$ 处，对于所有满足约束的 $dx_{1}$ 和 $dx_{2}$，（A2.11）变为，

$$d\mathcal{L}=\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}dx_{1}+\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}dx_{2}=0$$

这正是我们想要的结果。拉格朗日函数的无约束最优化的一阶条件的解 $(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 确保了满足约束的 $x_{1}^{*}$ 与 $x_{2}^{*}$ 微小变化不会引起目标函数 $f$ 的值增加或减少。因此，我们一定是依约束条件而达到了目标函数的最大值或最小值。

概括一下要点：我们已经证明了，如果对于所有的 $(dx_{2},\,dx_{2},\,d\lambda)$，$(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 是 $d\mathcal{L}(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 的解，则对于所有满足约束的 $dx_{1}$ 和 $dx_{2}$ 而言，$df(x_{1}^{*},\,x_{2}^{*})=0$。换句话说，给定变量必须满足约束，且任何偏离 $(x_{1}^{*},\,x_{2}^{*})$ 的变动都必须是沿着约束进行，则 $(x_{1}^{*},\,x_{2}^{*})$ 是 $f$ 的一个临界点。于是，一阶条件（A2.7）～（A2.9）刻画了符合约束的目标函数临界点的特征。无论临界点是有约束的最大化还是最小化，都不能只由一阶条件单独决定。为了区别两者，要求我们了解目标函数的 “曲率” 和约束关系在临界点的情况，后面会考察这些问题。

**例题 A2.8**　考虑一下之前曾经讨论过的那类问题，并用拉格朗日方法求解。假设我们的问题是：

$$\max_{x_{1},\,x_{2}}-ax_{1}^{2}-bx_{2}^{2}\quad\text{服从}\quad x_{1}+x_{2}-1=0\tag{E.1}$$

这里 $a>0$，$b>0$。

首先，构造拉格朗日方程：

$$\mathcal{L}(x_{1},\,x_{2},\,\lambda)\equiv-ax_{1}^{2}-bx_{2}^{2}-\lambda(x_{1}+x_{2}-1)$$

然后令所有的一阶偏导数等于 $0$：

$$\frac{\partial\mathcal{L}}{\partial x_{1}}=-2ax_{1}-\lambda=0\tag{E.2}$$

$$\frac{\partial\mathcal{L}}{\partial x_{2}}=-2bx_{2}-\lambda=0\tag{E.3}$$

$$\frac{\partial\mathcal{L}}{\partial\lambda}=x_{1}+x_{2}-1=0\tag{E.4}$$

为了解出 $x_{1}$，$x_{2}$ 及 $\lambda$，我们注意到，（E.2）和（E.3）意味着：

$$2ax_{1}=2bx_{2}$$

或

$$x_{1}=\frac{b}{a}x_{2}\tag{E.5}$$

通过把（E.5）代入（E.4），

$$x_{2}+\frac{b}{a}x_{2}=1$$

或

$$x_{2}=\frac{a}{a+b}\tag{E.6}$$

要解出 $x_{1}$，把（E.6）代入（E.5），得：

$$x_{1}=\frac{b}{a+b}\tag{E.7}$$

为了解出 $\lambda$，我们可以把（E.6）或（E.7）分别代入（E.3）或（E.2）。不管哪种方式，都能得到：

$$-2b\left(\frac{a}{a+b}\right)-\lambda=0$$

或

$$\lambda=\frac{-2ab}{a+b}\tag{E.8}$$

因此，（E.2）到（E.5）的解是以下三个值：

$$x_{1}=\frac{b}{a+b},\quad x_{2}=\frac{a}{a+b},\quad \lambda=\frac{-2ab}{a+b}\tag{E.9}$$

在（E.9）中，只有 $x_{1}$ 与 $x_{2}$ 是问题（E.1）的备选解。我们已经获得的额外信息——拉格朗日乘子的值——只是 “附带的”。我们把 $x_{1}$ 与 $x_{2}$ 的值代入到（E.1）的目标函数中，可得到符合约束的目标函数的值：

$$y^{*}=-a\left(\frac{b}{a+b}\right)^{2}-b\left(\frac{a}{a+b}\right)^{2}=\frac{-(ab^{2}+ba^{2})}{(a+b)^{2}}\tag{E.10}$$

记住，单从一阶条件来看，我们不能说出这是否就是约束条件下目标函数的一个最大值或最小值。$\square$

拉格朗日法适用的范围远比我们介绍的广泛。对函数来说，无论有多少个变量和约束条件，只要后者的数量少于前者，该方法就能派上用场。

假设有一个包含 $n$ 个变量的函数，面临 $m$ 个约束，这里 $m<n$。我们的问题是：

$$\begin{aligned}\max_{x_{1},\,\cdots,\,x_{n}}f(x_{1},\,\cdots,\,x_{n})\quad\text{服从}\quad&g^{1}(x_{1},\,\cdots,\,x_{n})=0\\&g^{2}(x_{1},\,\cdots,\,x_{n})=0\\&\vdots\\&g^{m}(x_{1},\,\cdots,\,x_{n})=0\end{aligned}\tag{A2.13}$$

为了解出这个问题，把每个约束方程 $g^{j}$ 乘以一个不同的拉格朗日乘子 $\lambda_{j}$，并从目标函数 $f$ 中将其减去，这就构造了一个拉格朗日方程。对于 $\mathbf{x}=(x_{1},\,\cdots,\,x_{n})$ 和 $\boldsymbol{\lambda}=(\lambda_{1},\,\cdots,\,\lambda_{m})$，我们得到了一个 $n+m$ 个变量的函数：

$$\mathcal{L}(\mathbf{x},\,\boldsymbol{\lambda})=f(\mathbf{x})-\sum_{j=1}^{m}\lambda_{j}g^{j}(\mathbf{x})\tag{A2.14}$$

一阶条件再次要求在最优点处 $\mathcal{L}$ 所有的一阶偏导数都等于 $0$。因为 $\mathcal{L}$ 有 $n+m$ 个变量，将有 $n+m$ 个方程组成的方程组来决定 $n+m$ 个变量 $\mathbf{x}^{*}$ 和 $\boldsymbol{\lambda}^{*}$：

$$\begin{aligned}\frac{\partial\mathcal{L}}{\partial x_{i}}&=\frac{\partial f(\mathbf{x}^{*})}{\partial x_{i}}-\sum_{j=1}^{m}\lambda_{j}^{*}\frac{\partial g^{j}(\mathbf{x}^{*})}{\partial x_{i}}=0\quad i=1,\,\cdots,\,n\\\frac{\partial\mathcal{L}}{\partial\lambda_{j}}&=g^{j}(\mathbf{x}^{*})=0\quad j=1,\,\cdots,\,m\end{aligned}\tag{A2.15}$$

从原则上讲，这些方程可解出 $n+m$ 个变量 $\mathbf{x}^{*}$ 和 $\boldsymbol{\lambda}^{*}$。所有的解变量 $\mathbf{x}^{*}$ 都是（A2.13）中有约束最优化问题的备选解。

拉格朗日方法精巧灵活也大有用处。实际上，它为我们提供了一种算法，用以在各种各样的实际问题中识别有约束的最优解。不过，这看似随意的阐释有很多先决条件。第一个问题是，（A2.4）或（A2.13）中的约束最优化问题的解是否存在。在很多时候，这个问题都会有一个显而易见的答案。如果目标函数是实值函数而且是连续的（它必定是可微的），如果由约束方程所定义的约束集是紧集，那么维尔斯特拉斯定理（定理 A1.10）将保证目标函数在约束集上的最优值必定存在。

不过，即便这个问题得到解答，在拉格朗日方法中还有一个更微妙的问题有待探讨。例如，我们如何知道只是 “信手拈来” 的拉格朗日乘子存在呢？更确切地说，我们如何知道存在一个 $\boldsymbol{\lambda}^{*}$，使得 $\mathcal{L}(\cdot,\,\boldsymbol{\lambda}^{*})$ 的临界点与约束集上 $f$ 的约束最优值相同呢？当然，想回答这个问题，还必须要满足其他一些条件。

事实上，的确有这样一些条件，它们主要与约束集的要求有关。在简单的双变量、单约束问题中，这些条件可归结为，要求约束方程的至少一个偏导数严格地不等于零。当我们在下一节中考察这个简单问题的几何图形时，这种限制的合理性就一目了然了。一般情况下，它可被扩展为要求 $m$ 个约束方程的梯度向量 $\nabla g^{j}$（$j=1,\,\cdots,\,m$）是线性独立的。

出于完备性和便于参考的原因——如果不是为了启蒙的缘故——我们将用拉格朗日定理来阐明这些问题。证明过程涉及的方法超出本书的难度，故而被省略。感兴趣的读者可以在任意一本介绍多变量微积分的教材中找到证明过程。

**定理 A2.16　拉格朗日定理**

令 $f(\mathbf{x})$ 和 $g^{j}(\mathbf{x})$（$j=1,\,\cdots,\,m$）是在某定义域 $D\in\mathbb{R}^{n}$ 上连续可微的实值函数。令 $\mathbf{x}^{*}$ 是 $D$ 的内部点，并假设 $\mathbf{x}^{*}$ 是 $f$ 的一个最优值（最大值或最小值），其约束为 $g^{j}(\mathbf{x}^{*})=0$（$j=1,\,\cdots,\,m$）。如果梯度向量 $\nabla g^{j}(\mathbf{x}^{*})$（$j=1,\,\cdots,\,m$）是线性独立的，则存在 $m$ 个单独的数 $\lambda_{j}^{*}$（$j=1,\,\cdots,\,m$），使得：

$$\frac{\partial\mathcal{L}(\mathbf{x}^{*},\,\boldsymbol{\lambda}^{*})}{\partial x_{i}}=\frac{\partial f(\mathbf{x}^{*})}{\partial x_{i}}-\sum_{j=1}^{m}\lambda_{j}^{*}\frac{\partial g^{j}(\mathbf{x}^{*})}{\partial x_{i}}=0\quad i=1,\,\cdots,\,n$$

### A2.3.3　几何解释

刻画约束最优化问题的拉格朗日解的特征的条件还有一种几何的解释，这种方法应该在中级经济学课程上就已经熟悉了，不过还是值得花些时间来学习一下。[52]

再次考虑问题（A2.4）。从几何学上，我们能用水平集表示目标函数，即对于域中的某个 $y^{0}$，有 $L(y^{0})\equiv\{(x_{1},\,x_{2})\mid f(x_{1},\,x_{2})=y^{0}\}$。（请记住：对于函数可取的每个 $y$ 值来说，都存在一个这样的集合。）根据定义，集合中所有的点都必须满足方程：

$$f(x_{1},\,x_{2})=y^{0}$$

如果我们改变 $x_{1}$ 和 $x_{2}$，而且仍保持在该水平集上，$dx_{1}$ 与 $dx_{2}$ 必定会使得 $f$ 值在 $y^{0}$ 下不发生改变。因此它们必须满足：

$$\frac{\partial f(x_{1},\,x_{2})}{\partial x_{1}}dx_{1}+\frac{\partial f(x_{1},\,x_{2})}{\partial x_{2}}dx_{2}=0\tag{A2.16}$$

这是通过对水平集方程的两侧求全微分而得到的。此外还要记住，常数 $y^{0}$ 的全微分等于零。沿着函数任何水平集上的任意点，该式都必定成立。

我们能推导出这些水平曲线中任何一条在任意一点的斜率表达式。在平面上，对于满足（A2.16）的 $dx_{1}$ 与 $dx_{2}$，当 $dx_{2}$ 的变动超过 $dx_{1}$ 的变动时，水平曲线的斜率将 “上升”。通过解出（A2.16）中的 $dx_{2}/dx_{1}$，穿过点 $(x_{1},\,x_{2})$ 的水平集的斜率将为：

$$\left.\frac{dx_{2}}{dx_{1}}\right|_{\text{along }L(y^{0})}=(-1)\frac{f_{1}(x_{1},\,x_{2})}{f_{2}(x_{1},\,x_{2})}\tag{A2.17}$$

符号 $\left.\right|_{\text{along}\cdots}$ 是用来提醒你，我们所考虑的是 $dx_{1}$ 与 $dx_{2}$ 非常特殊的那类变化。

![图 A2—6　一个水平集的斜率](../images/appendixA2/figA2-6-level-set-slope.png)

*图 A2—6　一个水平集的斜率*

根据相同的标记，当把 $g$ 画在同一个平面上时，假设约束 $g$ 如图 A2—7 所示。我们可以把约束函数也想成是一种水平集，它是所有 $(x_{1},\,x_{2})$ 的集合，使得：

$$g(x_{1},\,x_{2})=0$$

与前面完全一样，对这个方程两侧求全微分，推导出沿着约束线上任意点的约束集的斜率。再一次，零（常数）的微分是零。对于满足约束的任意 $(x_{1},\,x_{2})$，且对于沿着约束的任何 $dx_{1}$ 与 $dx_{2}$ 来说，下列关系必定成立：

$$\frac{\partial g(x_{1},\,x_{2})}{\partial x_{1}}dx_{1}+\frac{\partial g(x_{1},\,x_{2})}{\partial x_{2}}dx_{2}=0$$

重新排列各项，在点 $(x_{1},\,x_{2})$ 处约束的斜率为：

$$\left.\frac{dx_{2}}{dx_{1}}\right|_{\text{along }g(\cdot)=0}=(-1)\frac{g_{1}(x_{1},\,x_{2})}{g_{2}(x_{1},\,x_{2})}\tag{A2.18}$$

![图 A2—7　一个约束的斜率](../images/appendixA2/figA2-7-constraint-slope.png)

*图 A2—7　一个约束的斜率*

现在，我们对约束最优化问题的一阶条件再次进行审视。拉格朗日乘子本身没什么兴趣，同时，可以将 $\lambda^{*}$ 剔除，然后重写（A2.7）～（A2.9），并得到只有 $x_{1}^{*}$ 与 $x_{2}^{*}$ 的表达式。把（A2.7）～（A2.9）简单地重新排列，可得到：

$$\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}=\lambda^{*}\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{1}}$$

$$\frac{\partial f(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}=\lambda^{*}\frac{\partial g(x_{1}^{*},\,x_{2}^{*})}{\partial x_{2}}$$

$$g(x_{1}^{*},\,x_{2}^{*})=0$$

为了便于讨论，假设 $\lambda^{*}\neq 0$。用方程第一项除以第二项，消掉变量 $\lambda^{*}$，只留下两个条件来决定两个变量 $x_{1}^{*}$ 和 $x_{2}^{*}$：

$$\frac{f_{1}(x_{1}^{*},\,x_{2}^{*})}{f_{2}(x_{1}^{*},\,x_{2}^{*})}=\frac{g_{1}(x_{1}^{*},\,x_{2}^{*})}{g_{2}(x_{1}^{*},\,x_{2}^{*})}\tag{A2.19}$$

$$g(x_{1}^{*},\,x_{2}^{*})=0\tag{A2.20}$$

这两个条件说明了什么呢？再来审视一下（A2.17）和（A2.18），并考虑第一个条件（A2.19）。（A2.19）的左侧是经过 $(x_{1}^{*},\,x_{2}^{*})$ 的目标函数的水平集的斜率乘以 $-1$；右侧则是约束函数的水平集的斜率乘以 $-1$。上述条件表明，$x_{1}$ 与 $x_{2}$ 的解将是一个点——在该点，目标函数水平集的斜率和约束水平集的斜率相等（尽管这并非全部）。第二个条件（A2.20）告诉我们，我们也必须位于约束方程的水平集上。约束上的目标函数水平集斜率和约束水平集的斜率相等的点，根据定义，也是约束与水平集之间的切点。

受约束的目标函数最大值的情况如图 A2—8（a）所示。显然，根据拉格朗日无约束最优化的一阶条件（A2.7）～（A2.9），$f$ 沿着约束的最高值是由（A2.19）与（A2.20）所刻画的切点给出的。受约束的目标函数最小值的情况如图 A2—8（b）所示。

![图 A2—8　拉格朗日切点：(a) 最大化；(b) 最小化](../images/appendixA2/figA2-8-lagrange-tangency.png)

*图 A2—8　拉格朗日切点：(a) 最大化；(b) 最小化*

> **[注 52]**　更多几何直觉参见图 A2—12 和对它的讨论。

### A2.3.4　二阶条件

我们已经看到，一阶条件（A2.7）～（A2.9）刻画了受等式约束的目标函数临界点的特征。为了判断临界点究竟是最大值还是最小值，我们不得不再次审视二阶条件。

通过把约束方程视为隐函数 $g(x_{1},\,x_{2}(x_{1}))\equiv 0$，可以沿约束跟踪目标函数的曲率。对该式关于 $x_{1}$ 求微分，并记住 $x_{2}$ 本身就是 $x_{1}$ 的函数，得到：

$$\frac{dx_{2}}{dx_{1}}=-\frac{g_{1}}{g_{2}}\tag{A2.21}$$

令 $y=f(x_{1},\,x_{2}(x_{1}))$ 表示受约束的目标函数，我们得到了一个由单变量 $x_{1}$ 表示的 $y$ 的函数。函数对 $x_{1}$ 求微分，得：

$$\frac{dy}{dx_{1}}=f_{1}+f_{2}\frac{dx_{2}}{dx_{1}}$$

将（A2.21）代入，得：

$$\frac{dy}{dx_{1}}=f_{1}-f_{2}\frac{g_{1}}{g_{2}}\tag{A2.22}$$

再次微分（一定要牢记 $x_{2}$ 是 $x_{1}$ 的函数，而且 $f_{i}$ 与 $g_{i}$ 都取决于 $x_{1}$——要么直接由 $x_{1}$ 决定，要么通过 $x_{2}$ 间接产生影响），于是，我们得到一个二阶导数：

$$\begin{aligned}\frac{d^{2}y}{dx_{1}^{2}}&=f_{11}+f_{12}\frac{dx_{2}}{dx_{1}}-\left[f_{21}+f_{22}\frac{dx_{2}}{dx_{1}}\right]\frac{g_{1}}{g_{2}}\\&\quad -f_{2}\left\{\frac{g_{2}\left[g_{11}+g_{12}(dx_{2}/dx_{1})\right]-g_{1}\left[g_{21}+g_{22}(dx_{2}/dx_{1})\right]}{g_{2}^{2}}\right\}\end{aligned}\tag{A2.23}$$

单变量最大值的二阶必要条件要求：在满足一阶条件的点的位置，二阶导数小于或等于零。充分条件要求：在该点，不等式严格成立。一阶条件（A2.7）～（A2.9）要求 $f_{1}=\lambda g_{1}$ 且 $f_{2}=\lambda g_{2}$。扬格定理告诉我们，$f_{12}=f_{21}$ 且 $g_{12}=g_{21}$。把这些代入（A2.21），并把由此得到的式子代入（A2.23），经过整理，可以把受约束的目标函数的二阶导数重写为：

$$\frac{d^{2}y}{dx_{1}^{2}}=\frac{1}{g_{2}^{2}}\left[(f_{11}-\lambda g_{11})g_{2}^{2}-2(f_{12}-\lambda g_{12})g_{1}g_{2}+(f_{22}-\lambda g_{22})g_{1}^{2}\right]\tag{A2.24}$$

这里记 $L_{i}=f_{i}-\lambda g_{i}$，拉格朗日式的二阶偏导数为：

$$\mathcal{L}_{11}=f_{11}-\lambda g_{11}$$

$$\mathcal{L}_{12}=f_{12}-\lambda g_{12}$$

$$\mathcal{L}_{22}=f_{22}-\lambda g_{22}\tag{A2.25}$$

显然，括号中涉及的各项恰好是拉格朗日式对 $x_{i}$ 的二阶偏导数。现在，整个括号内的各项都可以被视为这些二阶偏导数加上约束的一阶偏导数。对训练有素的读者而言，括号中的二次表达式可以被重新整理成一个对称矩阵的行列式。假设我们形成对称矩阵：

$$\overline{\mathbf{H}}\equiv\begin{bmatrix}0&g_{1}&g_{2}\\g_{1}&\mathcal{L}_{11}&\mathcal{L}_{12}\\g_{2}&\mathcal{L}_{21}&\mathcal{L}_{22}\end{bmatrix}$$

这个矩阵被称为拉格朗日方程的加边海塞矩阵（bordered Hessian），因为它包括二阶偏导数，以及一个由约束方程的一阶偏导数和一个 $0$ 所增加的边。如果求它的行列式（按最后一列展开），我们发现：

$$\overline{\mathbf{D}}\equiv\begin{vmatrix}0&g_{1}&g_{2}\\g_{1}&\mathcal{L}_{11}&\mathcal{L}_{12}\\g_{2}&\mathcal{L}_{21}&\mathcal{L}_{22}\end{vmatrix}=-\left[\mathcal{L}_{11}(g_{2})^{2}-2\mathcal{L}_{12}g_{1}g_{2}+\mathcal{L}_{22}(g_{1})^{2}\right]\tag{A2.26}$$

把（A2.24）、（A2.25）和（A2.26）结合起来，受约束的目标函数的二阶偏导数可依拉格朗日方程加边海塞矩阵的行列式而写成：

$$\frac{d^{2}y}{dx_{1}^{2}}=\frac{(-1)}{(g_{2})^{2}}\overline{D}\tag{A2.27}$$

因此，沿约束条件的目标函数的曲率——由二阶偏导数的符号 $d^{2}y/dx_{1}^{2}$ 表示——可直接由拉格朗日方程的加边海塞矩阵的行列式的符号来推断（假设 $g_{2}\neq 0$）。因为（A2.27）中的行列式乘以了 $-1$，则行列式的一个符号总是与另一个符号相反，因此必须小心处理它们的顺序。现在是陈述双变量、单约束问题的充分条件的时候了。

**定理 A2.17　双变量、单约束最优化问题的一个局部最优值的充分条件**

如果 $(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 是一阶条件（A2.7）～（A2.9）的解，而且，在 $(x_{1}^{*},\,x_{2}^{*},\,\lambda^{*})$ 处取值时，如果（A2.26）中 $\overline{D}>0$（$<0$），则 $(x_{1}^{*},\,x_{2}^{*})$ 是受 $g(x_{1},\,x_{2})=0$ 约束的 $f(x_{1},\,x_{2})$ 的一个局部最大值（最小值）。

**例题 A2.9**　我们来看一下，在例题 A2.8 中得到的临界点是一个最小值还是一个最大值。在那里，我们得到：

$$\mathcal{L}_{11}=-2a,\quad \mathcal{L}_{12}=0,\quad \mathcal{L}_{21}=0,\quad \mathcal{L}_{22}=-2b$$

约束函数的一阶偏导数为 $g_{1}=1$，$g_{2}=1$。加边海塞行列式为：

$$\overline{D}=\begin{vmatrix}0&1&1\\1&-2a&0\\1&0&-2b\end{vmatrix}=2(a+b)>0\tag{A2.28}$$

因为 $a>0$，$b>0$，由定理 A2.17，我们知道该临界点是受约束的目标函数的一个局部最大值。$\blacksquare$

在具有 $n$ 个变量和 $m<n$ 个约束条件的情形下，二阶充分条件再次告诉我们，如果函数在满足一阶条件的点的二阶微分小于 $0$（大于 $0$），我们将得到一个最大值（最小值）。二阶微分的符号可再次被简化为拉格朗日式的加边海塞矩阵的定性。在多变量、多约束情况下，加边海塞矩阵是对 $\mathcal{L}$ 的二阶偏导数矩阵加了个边而形成的一个对称矩阵，这个边是约束条件的所有一阶偏导数和一定数量的 $0$。于是，对定性的检验就涉及检验（看似庞大的）加边矩阵的恰当主子式的符号：

$$\overline{\mathbf{H}}=\begin{bmatrix}0&\cdots&0&g_{1}^{1}&\cdots&g_{n}^{1}\\\vdots&\ddots&\vdots&\vdots&\ddots&\vdots\\0&\cdots&0&g_{1}^{m}&\cdots&g_{n}^{m}\\g_{1}^{1}&\cdots&g_{1}^{m}&\mathcal{L}_{11}&\cdots&\mathcal{L}_{1n}\\\vdots&\ddots&\vdots&\vdots&\ddots&\vdots\\g_{n}^{1}&\cdots&g_{n}^{m}&\mathcal{L}_{n1}&\cdots&\mathcal{L}_{nn}\end{bmatrix}$$

沿对角线向下移动而得到的子矩阵的行列式便是它的主子式，这里我们所感兴趣的是从第 $2m+1$ 个开始到第 $n+m$ 个为止的 $n-m$ 个主子式，比如，$\overline{\mathbf{H}}$ 的行列式，即主对角线下方的各主子式：

$$\overline{\mathbf{D}}_{k}=\begin{bmatrix}0&\cdots&0&g_{1}^{1}&\cdots&g_{k}^{1}\\\vdots&\ddots&\vdots&\vdots&\ddots&\vdots\\0&\cdots&0&g_{1}^{m}&\cdots&g_{k}^{m}\\g_{1}^{1}&\cdots&g_{1}^{m}&\mathcal{L}_{11}&\cdots&\mathcal{L}_{1k}\\\vdots&\ddots&\vdots&\vdots&\ddots&\vdots\\g_{k}^{1}&\cdots&g_{k}^{m}&\mathcal{L}_{k1}&\cdots&\mathcal{L}_{kk}\end{bmatrix},\quad k=m+1,\,\cdots,\,n\tag{A2.29}$$

把一般情形中最优值的充分条件概括如下。

**定理 A2.18　受等式约束的局部最优化的充分条件**

令目标函数为 $f(\mathbf{x})$，且 $m<n$ 个约束为 $g^{j}(\mathbf{x})=0$，$j=1,\,\cdots,\,m$。令拉格朗日函数由（A2.14）给出，$(\mathbf{x}^{*},\,\boldsymbol{\lambda}^{*})$ 是（A2.15）中的一阶条件的解。则：

1. 当在 $(\mathbf{x}^{*},\,\boldsymbol{\lambda}^{*})$ 处取值时，如果（A2.29）中 $n-m$ 个主子式的符号交替变化，即从正的 $\overline{D}_{m+1}>0$ 开始，随后 $\overline{D}_{m+2}<0$，……，则 $\mathbf{x}^{*}$ 是受约束的 $f(\mathbf{x})$ 的一个局部最大值。
2. 当在 $(\mathbf{x}^{*},\,\boldsymbol{\lambda}^{*})$ 处取值时，如果（A2.29）中 $n-m$ 个主子式的符号均为负——$\overline{D}_{m+1}<0$，$\overline{D}_{m+2}<0$，……，则 $\mathbf{x}^{*}$ 是受约束的 $f(\mathbf{x})$ 的一个局部最小值。

### A2.3.5　不等式约束

在一些经济应用中，我们面临的往往是不等式约束的最大化或最小化问题，而非（或附加）简单的等式约束。例如，大多数经济问题中，一个常识性约束是要求经济变量非负（此时才有意义），于是，需要对拉格朗日分析进行修正，以适应此类问题以及对选择变量更复杂的不等式约束的问题。

为了给随后复杂的问题提供一个直觉，我们从最简单的（可能的）问题开始：最大化一个选择变量受非负约束的单变量函数。可以把这个问题正式地写成：

$$\max_{x}f(x)\quad\text{服从}\quad x\ge0\tag{A2.30}$$

和前面一样，我们感兴趣的是推导出关于解 $x^*$ 的特征的条件。记住，解的相关区域是非负的实线，稍加留意会发现，三种情况中的任何一种看起来都可能发生。这三种可能性如图 A2—9 所示。

![图 A2—9　非负约束的最大化的三种可能性](../images/appendixA2/figA2-9-nonneg-three-cases.png)

*图 A2—9　非负约束的最大化的三种可能性：（a）情形 1，约束是紧的；（b）情形 2，约束是紧的但不相关的；（c）情形 3，约束不是紧的。*

我们来分别考虑这三种情况，并尝试着给出每种情形下的解的特征。在情形 1 中，（全局）最大化点在 $x^{1}$。但 $x^{1}<0$ 并不可行，因为它违反了非负约束。显然，受 $x\ge0$ 约束的 $f$ 的最大值在可行集的边界 $x^*=0$ 处取得。这里，我们说约束是紧的。在 $x^*$ 点，$x^*$ 有两个事实：$x^*$ 等于 0 且 $f$ 的斜率为负。于是，$x^*=0$ 和 $f'(x^*)<0$ 这两个条件就刻画了此情形下的解的特征。在情形 2 中，全局最大值只是勉强取得而已。函数恰好在可行集边界上的点 $x^*=0$ 上被最大化。对 $x$ 的约束也是紧的，但它实际上没起作用。又有两个条件刻画了这种情形中的解：$x^*=0$ 和 $f'(x^*)=0$；只有情形 3 对应着我们之前遇到的问题。最大化点发生在可行集内部 $x^*>0$ 点处。约束是非紧的，因为解严格位于可行集的内部，我们说，该问题有一个内部解。此情形下的解同样可由两个条件刻画：$x^*>0$ 和 $f'(x^*)=0$。

此时此刻，我们的问题是：是否存在一个能概括所有三种可能的条件集呢？再说一遍，三种可能性为：

$$\begin{aligned}&\text{情形 1. }x^*=0\text{ 且 }f'(x^*)<0\\&\text{情形 2. }x^*=0\text{ 且 }f'(x^*)=0\\&\text{情形 3. }x^*>0\text{ 且 }f'(x^*)=0\end{aligned}$$

它们之间存在共同点吗？仔细观察。在每种情形中，把两个条件相乘，乘积总是为 $0$！

于是，在所有三种情形中，有：$x^*[f'(x^*)]=0$。

不过，仅有这点还远远不够。再看看情形 3。显然 $\tilde{x}=0$ 在可行区域内没有给出函数的最大值。这里，$f'(\tilde{x})>0$，所以，随着我们从边界开始不断增加 $x$（一直到了可行区域内），函数值也会不断增加。然而，尽管是一个最小值而不是最大值，但在 $x\ge0$ 的约束下，乘积 $\tilde{x}[f'(\tilde{x})]=0$。我们要求函数随着 $x$ 增加非递增的，这样就排除这种多余的可能性。

总之，我们识别出了三个条件，用来刻画简单的非负约束的最大化问题的解的特征。如果 $x^*$ 是（A2.30）的解，则以下三个条件必定成立：

$$\begin{aligned}&\text{条件 1. }f'(x^*)\le0\\&\text{条件 2. }x^*[f'(x^*)]=0\\&\text{条件 3. }x^*\ge0\end{aligned}\tag{A2.31}$$

请注意，这三个条件在一起排除了刚刚描述的“最小化”问题。在 $\tilde{x}=0$ 处，尽管 $\tilde{x}f'(x)=0$，可由于 $f'(\tilde{x})>0$，条件 1 还是无法满足。

**例题 A2.10**　考虑以下问题

$$\max_{x}6-x^{2}-4x\quad\text{服从}\quad x\ge0$$

求微分，得到 $f'(x)=-2x-4$。从（A2.31）可知，$x^*$ 必须满足：

$$\begin{aligned}&\text{1. }-2x^*-4\le0\\&\text{2. }x^*[-2x^*-4]=0\\&\text{3. }x^*\ge0\end{aligned}$$

有时候，想求出这些条件的解会困难重重。通常起作用的一种“拇指规则”是把焦点集中于乘积式（2）。先对其求解，随后确信其他条件也得到满足。这里，我们把（2）式乘以 $-1$，并提出 2，得到：

$$2x^*[x^*+2]=0$$

满足该式的唯一值是 $x=0$ 和 $x=-2$。然而，条件 3 排除了 $x=-2$，只留下 $x=0$ 作为备选值。确信 $x=0$ 也满足条件 1，我们得到 $0-4=-4\le0$，因此解必定为 $x^*=0$。$\square$

$x\ge0$ 约束下的 $f(x)$ 的最小值条件也容易推导。推理如前，不同的是，如果函数在可行集的边界上是递减的，则会有点小麻烦。我们可以要求在这一点的导数是非负的，这样就能将麻烦排除掉。如果 $x^*$ 是受非负约束的最小化问题的解，则：

$$\begin{aligned}&\text{条件 1. }f'(x^*)\ge0\\&\text{条件 2. }x^*[f'x^*]=0\\&\text{条件 3. }x^*\ge0\end{aligned}\tag{A2.32}$$

（A2.31）与（A2.32）可以按非常合理的方式推广到任何非负约束的任意变量实值函数的最优化情形中。在多变量情形下，对每个变量来说，这三个条件必然都分别成立——多变量函数的偏导数被单变量导数所替代。下述定理看起来非常直观，证明留作练习题。

**定理 A2.19　受非负约束的实值函数最优化的必要条件**

令 $f(\mathbf{x})$ 是连续可微的。

1. 如果在 $\mathbf{x}\ge\mathbf{0}$ 的约束下，$\mathbf{x}^*$ 最大化 $f(\mathbf{x})$，则 $\mathbf{x}^*$ 满足：

$$\begin{aligned}&(\text{ⅰ})\ \frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}\le0,&&i=1,\,\cdots,\,n\\&(\text{ⅱ})\ x_{i}^{*}\left[\frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}\right]=0,&&i=1,\,\cdots,\,n\\&(\text{ⅲ})\ x_{i}^{*}\ge0,&&i=1,\,\cdots,\,n\end{aligned}$$

2. 如果在 $\mathbf{x}\ge\mathbf{0}$ 的约束下，$\mathbf{x}^*$ 最小化 $f(\mathbf{x})$，则 $\mathbf{x}^*$ 满足

$$\begin{aligned}&(\text{ⅰ})\ \frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}\ge0,&&i=1,\,\cdots,\,n\\&(\text{ⅱ})\ x_{i}^{*}\left[\frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}\right]=0,&&i=1,\,\cdots,\,n\\&(\text{ⅲ})\ x_{i}^{*}\ge0,&&i=1,\,\cdots,\,n\end{aligned}$$

### A2.3.6　库恩-塔克条件

现在来考察一下具有一般不等式约束的最优化问题。例如，

$$\max_{(x_1,\,x_2)\in\mathbb{R}^2}f(x_1,\,x_2)\quad\text{及}\quad g^{1}(x_1,\,x_2)\le0,\ g^{2}(x_1,\,x_2)\le0\tag{A2.33}$$

这样的问题常被称为非线性规划（non-linear programming）问题。在线性规划问题中，一个受线性不等式约束的线性函数被最优化。而在（A2.33）中，对目标函数的形式和约束关系并无此类限制。因此，你应该明白，线性规划是非线性规划问题的一种特殊情况，而用以处理一般的非线性规划问题的方法大都要从早前对线性问题的研究中汲取灵感。

我们想推导出 $(x_{1}^{*},\,x_{2}^{*})$ 是（A2.33）的解的必要的一阶条件。具体来看，假设 $f$，$g^{1}$ 和 $g^{2}$ 在每个坐标 $x_{1}$ 与 $x_{2}$ 上都是严格递增的。因为例题仅涉及两个变量，可以在平面中画出约束集。图 A2—10 的阴影区域是满足这两个约束条件的点集。因为 $f$ 是递增的，随着我们从原点向外移动，它的水平集的值不断增加。图 A2—11 描绘了这样一种情形——$f$ 在 $\mathbf{x}^*=(x_{1}^{*},\,x_{2}^{*})$ 点上被最大化，此刻两个约束条件都是紧的，且都等于 $0$。

![图 A2—10　可行集](../images/appendixA2/figA2-10-feasible-set.png)

*图 A2—10　可行集*

![图 A2—11　一个最优解](../images/appendixA2/figA2-11-optimal-solution.png)

*图 A2—11　一个最优解*

需要注意的是，在 $\mathbf{x}^*$ 处，$f$ 的水平集并不会同满足等式约束的任何一条约束线相切。我们对 $\mathbf{x}^*$ 处 $f$ 的水平集的斜率通常能了解多少？首先，它一定比在点 $\mathbf{x}^*$ 的 $g^{1}$ 水平集的斜率略陡峭。否则，在 $\mathbf{x}^*$ 的西北方将会存在其他可行点，使得 $f$ 取更大的值。（在继续分析之前，你一定要理解这一点！）同理，在点 $\mathbf{x}^*$，$f$ 水平集的斜率一定比该点 $g^{2}$ 水平集的斜率略平缓。既然 $f$，$g^{1}$ 和 $g^{2}$ 的水平集在点 $\mathbf{x}^*$ 处的斜率分别是：

$$-\frac{\partial f(\mathbf{x}^*)/\partial x_{1}}{\partial f(\mathbf{x}^*)/\partial x_{2}},\ -\frac{\partial g^{1}(\mathbf{x}^*)/\partial x_{1}}{\partial g^{1}(\mathbf{x}^*)/\partial x_{2}},\ \text{及}\ -\frac{\partial g^{2}(\mathbf{x}^*)/\partial x_{1}}{\partial g^{2}(\mathbf{x}^*)/\partial x_{2}}$$

刚才我们已经证明：

$$-\frac{\partial g^{1}(\mathbf{x}^*)/\partial x_{1}}{\partial g^{1}(\mathbf{x}^*)/\partial x_{2}}\le-\frac{\partial f(\mathbf{x}^*)/\partial x_{1}}{\partial f(\mathbf{x}^*)/\partial x_{2}}\le-\frac{\partial g^{2}(\mathbf{x}^*)/\partial x_{1}}{\partial g^{2}(\mathbf{x}^*)/\partial x_{2}}$$

将其乘以 $-1$ 并取倒数，上式可等价地写成：

$$\frac{\partial g^{1}(\mathbf{x}^*)/\partial x_{2}}{\partial g^{1}(\mathbf{x}^*)/\partial x_{1}}\le-\frac{\partial f(\mathbf{x}^*)/\partial x_{2}}{\partial f(\mathbf{x}^*)/\partial x_{1}}\le-\frac{\partial g^{2}(\mathbf{x}^*)/\partial x_{2}}{\partial g^{2}(\mathbf{x}^*)/\partial x_{1}}\tag{A2.34}$$

现在，我们再回忆一点向量的几何学。向量 $(z_{1},\,z_{2})$ 是从原点到点 $(z_{1},\,z_{2})$ 的直线部分，其斜率为 $z_{2}/z_{1}$。因此，（A2.34）的第一项是向量 $\nabla g^{1}(\mathbf{x}^*)=(\partial g^{1}(\mathbf{x}^*)/\partial x_{1},\ \partial g^{1}(\mathbf{x}^*)/\partial x_{2})$ 的斜率，它是 $g^{1}$ 在 $\mathbf{x}^*$ 点的梯度；第二项是梯度向量 $\nabla f(\mathbf{x}^*)=(\partial f(\mathbf{x}^*)/\partial x_{1},\ \partial f(\mathbf{x}^*)/\partial x_{2})$ 的斜率；第三项是梯度向量 $\nabla g^{2}(\mathbf{x}^*)=(\partial g^{2}(\mathbf{x}^*)/\partial x_{1},\ \partial g^{2}(\mathbf{x}^*)/\partial x_{2})$ 的斜率。

因此，（A2.34）表明，梯度向量 $\nabla f(\mathbf{x}^*)$ 的斜率介于梯度向量 $\nabla g^{1}(\mathbf{x}^*)$ 与 $\nabla g^{2}(\mathbf{x}^*)$ 的斜率之间。因为梯度向量与其水平集垂直$^{[53]}$，因此这种情形如图 A2—12 所示，这里我们画出的梯度向量看起来像是以 $\mathbf{x}^*$ 为原点。

![图 A2—12　梯度向量](../images/appendixA2/figA2-12-gradient-vectors.png)

*图 A2—12　梯度向量*

在图 A2—12 中，东北角阴影的圆锥体是所有向量的集合（再次把 $\mathbf{x}^*$ 想象成原点），可将其表达成 $\nabla g^{1}(\mathbf{x}^*)$ 和 $\nabla g^{2}(\mathbf{x}^*)$ 的一个非负的线性组合。$\nabla f(\mathbf{x}^*)$ 显然位于这个集合之内，因此，我们可得出结论：如果 $\mathbf{x}^*$ 是（A2.33）的解，则存在实数 $\lambda_{1}^{*}$、$\lambda_{2}^{*}$，使得，

$$\frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}-\sum_{j=1}^{2}\lambda_j^*\frac{\partial g^{j}(\mathbf{x}^*)}{\partial x_{i}}=0,\ i=1,\,2$$

$$\lambda_{1}^{*}\ge0,\ \lambda_{2}^{*}\ge0$$

当然，例子中的约束条件会取等式，即：

$$g^{1}(\mathbf{x}^*)=0\quad\text{和}\quad g^{2}(\mathbf{x}^*)=0$$

总之，在最优解处，并非所有的约束条件都必须以等式（束紧）成立。下面的库恩-塔克定理给出了我们刚刚推导出的必要条件，也处理了有些约束条件在最优点处不是束紧的情形。定理表明，在最优点的位置，$f$ 的梯度可被表示为与等式约束 $j$ 相联系的 $g^{j}$ 的梯度的非负线性组合。我们只介绍最大化问题的定理，因为任何最小化问题都能通过对相同约束下负的目标函数求最大化而得以解决。

**定理 A2.20　不等式约束的实值函数最大值的（库恩-塔克）必要条件**

令 $f(\mathbf{x})$ 和 $g^{j}(\mathbf{x})$（$j=1,\,\cdots,\,m$）是定义在某个定义域 $D\subset\mathbb{R}^{n}$ 上的连续实值函数。令 $\mathbf{x}^*$ 是 $D$ 的一个内部点，并假设 $\mathbf{x}^*$ 在 $D$ 上最大化了 $f(\mathbf{x})$，其受到的约束为 $g^{j}(\mathbf{x})\le0$（$j=1,\,\cdots,\,m$），而且 $f$ 和每个 $g^{j}$ 在一个包含 $\mathbf{x}^*$ 的开集上都是连续可微的。如果与在 $\mathbf{x}^*$ 处为紧的约束 $j$ 相联系的梯度向量 $\nabla g^{j}(\mathbf{x}^*)$ 是线性独立的，则存在唯一的向量 $\lambda^*\in\mathbb{R}^{n}$，使得 $(\mathbf{x}^*,\,\lambda^*)$ 满足库恩-塔克条件：

$$\frac{\partial\mathcal{L}(\mathbf{x}^*,\,\lambda^*)}{\partial x_{i}}=\frac{\partial f(\mathbf{x}^*)}{\partial x_{i}}-\sum_{j=1}^{m}\lambda_j^*\frac{\partial g^{j}(\mathbf{x}^*)}{\partial x_{i}}=0,\ i=1,\,\cdots,\,n$$

$$\lambda_j^*\ge0,\ g^{j}(\mathbf{x}^*)\le0,\ \lambda_j^*g^{j}(\mathbf{x}^*)=0,\ j=1,\,\cdots,\,m$$

**证明：**　为了不失一般性，我们假设第一个 $K\ge0$ 的约束是紧的，且其余约束是非紧的。对于 $j=K+1,\,\cdots,\,m$，定义 $\lambda_j^*=0$。因此，不管 $\lambda_{1}^{*},\,\cdots,\,\lambda_K^*$ 的值如何，都将有 $\lambda_j^*g^{j}(\mathbf{x}^*)=0,\ j=1,\,\cdots,\,m$。定义 $B=\{\mathbf{b}\in\mathbb{R}^{n}\mid \mathbf{b}=\sum_{j=1}^{K}\lambda_j^*\nabla g^{j}(\mathbf{x}^*)\}$（对于某些 $\lambda_{1}\ge0,\,\cdots,\,\lambda_{K}\ge0$），请注意，$B$ 是凸的。也可证明 $B$ 是紧的，参见练习题 A2.29。

如果 $\nabla f(\mathbf{x}^*)\in B$，则对于某些 $\lambda_{1}^{*}\ge0,\,\cdots,\,\lambda_K^*\ge0$ 来说，$\nabla f(\mathbf{x}^*)-\sum_{j=1}^{K}\lambda_j^*\nabla g^{j}(\mathbf{x}^*)=0$。而且，这样的 $\lambda_j^*$ 是唯一的，因为如果 $\nabla f(\mathbf{x}^*)-\sum_{j=1}^{K}\hat{\lambda}_{j}\nabla g^{j}(\mathbf{x}^*)=0$ 成立，则两个等式相减，得到 $\sum_{j=1}^{K}(\lambda_j^*-\hat{\lambda}_{j})\nabla g^{j}(\mathbf{x}^*)=0$。$\nabla g^{1}(\mathbf{x}^*),\,\cdots,\,\nabla g^{K}(\mathbf{x}^*)$ 的线性独立意味着 $\lambda_j^*=\hat{\lambda}_{j}$（$j=1,\,\cdots,\,K$）。因此，足以证明 $\nabla f(\mathbf{x}^*)$ 包含在 $B$ 之内。

令 $\mathbf{a}^*=\nabla f(\mathbf{x}^*)$。根据反证法，假设 $\mathbf{a}^*\notin B$，则两个闭的凸集 $A=\{\mathbf{a}^*\}$ 与 $B$ 并不相交。根据定理 A2.24，存在 $\mathbf{p}\in\mathbb{R}^{n}$，对于每个 $\mathbf{b}\in B$，使得：

$$\mathbf{p}\cdot\mathbf{a}^*>\mathbf{p}\cdot\mathbf{b}\tag{P.1}$$

特别是，因为 $\mathbf{0}\in B$。而且 $\mathbf{p}\cdot\mathbf{a}^*>0$ 对于每个 $j=1,\,2,\,\cdots,\,K$ 来说，$\mathbf{p}\cdot\nabla g^{j}(x^*)\le0$，因为如果这个式子对于某些 $j$ 不成立，则对于足够大的 $\lambda>0$，通过设定 $\mathbf{b}=\lambda\nabla g^{j}(\mathbf{x}^*)$，使得（P.1）将被违背。于是，我们得到：

$$\nabla f(\mathbf{x}^*)\cdot\mathbf{p}>0\quad\text{和}\quad \nabla g^{j}(\mathbf{x}^*)\cdot\mathbf{p}\le0,\ j=1,\,\cdots,\,K\tag{P.2}$$

因为 $\nabla g^{1}(\mathbf{x}^*),\,\cdots,\,\nabla g^{K}(\mathbf{x}^*)$ 在 $\mathbb{R}^{n}$ 中是线性独立的向量，第 $j$ 行是 $\nabla g^{j}(\mathbf{x}^*)$ 的 $K\times n$ 矩阵 $G$ 的值域等于所有的 $\mathbb{R}^{K}$。$^{[54]}$ 具体来说，如果 $\mathbf{w}\in\mathbb{R}^{K}$ 是列向量（$-1,\,-1,\,\cdots,\,-1$），则存在 $\mathbf{z}\in\mathbb{R}^{n}$ 使得 $G\mathbf{z}=\mathbf{w}$。因此，特别地，

$$\nabla g^{j}(\mathbf{x}^*)\cdot\mathbf{z}<0\quad j=1,\,\cdots,\,K\tag{P.3}$$

根据（P.2），我们可以选择足够小的 $\delta>0$，使得

$$\nabla f(\mathbf{x}^*)\cdot(\mathbf{p}+\delta\mathbf{z})>0\tag{P.4}$$

因为 $\mathbf{x}^*$ 位于 $D$ 内部，只要 $|\varepsilon|$ 足够小，$f(\mathbf{x}^*+\varepsilon(\mathbf{p}+\delta\mathbf{z}))$ 作为 $\varepsilon$ 的函数就是定义明确的。而且，根据连续性，对于足够小的 $\varepsilon>0$，所有非紧的约束 $j=K+1,\,\cdots,\,m$ 都能被满足；对于足够小的 $\varepsilon>0$，所有紧的约束 $j=1,\,\cdots,\,K$ 也都被满足，因为对于每个这样的 $j$，（P.2）与（P.3）意味着：

$$\frac{d\,g^{j}(\mathbf{x}^*+\varepsilon(\mathbf{p}+\delta\mathbf{z}))}{d\varepsilon}=\nabla g^{j}(\mathbf{x}^*)\cdot(\mathbf{p}+\delta\mathbf{z})<0$$

因此，对于足够小的 $\varepsilon>0$，$\mathbf{x}^*+\varepsilon(\mathbf{p}+\delta\mathbf{z})$ 是可行的，而且必定得到一个不大于最大值（$\mathbf{x}^*$）的 $f$ 值。这样的话，必定有：

$$\left.\frac{d\,f(\mathbf{x}^*+\varepsilon(\mathbf{p}+\delta\mathbf{z}))}{d\varepsilon}\right|_{\varepsilon=0}\le0$$

但是根据（P.4），

$$\left.\frac{d\,f(\mathbf{x}^*+\varepsilon(\mathbf{p}+\delta\mathbf{z}))}{d\varepsilon}\right|_{\varepsilon=0}=\nabla f(\mathbf{x}^*)\cdot(\mathbf{p}+\delta\mathbf{z})>0$$

这与我们想要的结论相矛盾。$\blacksquare$

定理 A2.20 的库恩-塔克条件只是局部最优化的必要的一阶条件。当目标函数是凹或拟凹函数时，充分条件才有效。感兴趣的读者可以参考 Luenberger（1973）或 Arrow and Enthoven（1961）关于这个问题的讨论。就我们的目的而言，定理 A2.20 的必要条件足矣。

库恩-塔克定理常会增加一些非负的约束，由下式给出：

$$x_{1}\ge0,\,\cdots,\,x_{n}\ge0$$

每个非负约束都能写成一个约束函数 $g^{j}$，故定理 A2.20 仍然适用于这种情形。的确如此，如果上述非负约束是唯一的约束，则定理 A2.20 可简化成定理 A2.19，参见练习题 A2.30。

对于 $j=1,\,\cdots,\,m$，$\lambda_j^*\nabla g^{j}(\mathbf{x}^*)$ 这个结论被称为互补松弛性（complementary slackness）。意思是，如果一个约束是松弛的，则与它相关的拉格朗日乘子必须为 $0$；如果一个拉格朗日乘子为正，则与其相关的约束必须是紧的。练习题 A2.33 将要求读者证明，当第 $j$ 个约束被放松时，拉格朗日乘子 $\lambda_j^*$ 可被解释为目标函数的边际增量。

在定理 A2.20 中的线性独立性条件是各种可行的约束品性（或约束规范，constraint qualification）之一。想理解某些此类品性是必要的，考虑以下最大化问题：$f(x)=x$，约束为 $g(x)=x^{3}\le0$，其中 $D=(-\infty,\,\infty)$。在这个例子中，$x^*=0$，$\nabla g(\mathbf{x}^*)=0$，$\nabla f(x^*)=1$。因此，定理 A2.20 的结论不适用。当然，这并不是与定理本身矛盾，因为对应于单个紧约束的向量的 $\{\nabla g(x^*)\}$ 单元集并非线性独立。因此，我们不能简单地将约束品性拿掉。练习题 A2.31 提供了几种约束品性，每个都能在不改变结论的前提下取代定理 A2.20 中给出的线性独立条件，除非涉及拉格朗日乘子唯一性的问题。

> **[注 53]**　我们刚刚证明了梯度向量的斜率是它们水平集斜率的负倒数。因此，它们与其水平集垂直。

> **[注 54]**　这是线性代数中的一个基本事实。不过用定理 A2.24 可以直接证明，读者可以试试看。

## A2.4　最优性定理

考虑如下最大化问题

$$\max_{\mathbf{x}\in\mathbb{R}^{n}} f(\mathbf{x},\mathbf{a})\quad\text{s.t.}\quad g^{j}(\mathbf{x},\mathbf{a})\le0,\ j=1,\cdots,m\tag{A2.35}$$

这里 $\mathbf{x}$ 是一个选择变量的向量，$\mathbf{a}=(a_{1},\cdots,a_{l})$ 是一个参数向量——它可能进入目标函数、约束条件，或二者都有。

本节将坚持以下假设和符号不变。参数集合是 $\mathbb{R}^{l}$ 中 $A$ 的一个子集，每个 $g^{j}:\mathbb{R}^{n}\times A\to\mathbb{R}$。令 $S$ 表示满足所有约束的 $(\mathbf{x},\mathbf{a})\in\mathbb{R}^{n}\times A$ 集合，即 $g^{j}(\mathbf{x},\mathbf{a})\le0$，$j=1,\cdots,m$。对于每个 $\mathbf{a}\in A$，我们假设，至少存在一个 $\mathbf{x}\in\mathbb{R}^{n}$，使得 $g^{j}(\mathbf{x},\mathbf{a})\le0$，$j=1,\cdots,m$。目标函数 $f$ 被定义在包含 $S$ 的 $\mathbb{R}^{n}\times A$ 的一个子集 $D$ 上，即 $f:D\to\mathbb{R}$。

暂且假设，对于每个 $\mathbf{a}\in A$，至少存在一个 (A2.35) 的解 $\mathbf{x}(\mathbf{a})$。那么，对于参数向量 $\mathbf{a}$，目标函数的最大值为 $f(\mathbf{x}(\mathbf{a}),\mathbf{a})$。这定义了一个新函数的 $V(\mathbf{a})$，被称为值函数（value function）。每当最大值存在时，值函数可正式表述为：

$$V(\mathbf{a})=\max_{\mathbf{x}\in\mathbb{R}^{n}} f(\mathbf{x},\mathbf{a})\quad\text{s.t.}\quad g^{j}(\mathbf{x},\mathbf{a})\le0,\ j=1,\cdots,m$$

单一（紧）约束 $g$ 下的目标函数 $f$ 的最大值可如图 A2—13 所示。

![图 A2—13　紧约束 $g(\mathbf{x},\mathbf{a})=0$ 下的函数 $f(\mathbf{x},\mathbf{a})$ 的最大值](../images/appendixA2/figA2-13-value-function-optimum.png)

*图 A2—13　紧约束 $g(\mathbf{x},\mathbf{a})=0$ 下的函数 $f(\mathbf{x},\mathbf{a})$ 的最大值*

显然，(A2.35) 的解将以某种方式和参数向量 $\mathbf{a}\in A$ 相关。解会随着 $\mathbf{a}$ 的变化而连续变化吗？最大值 $V(\mathbf{a})$ 会随着 $\mathbf{a}\in A$ 而连续变化吗？下面就将回答这两个问题。

为了确保值函数或参数向量 $\mathbf{a}$ 解的连续性，我们不仅需要目标函数 $f$ 是连续的，还要求 $\mathbf{a}$ 的微小变化对 $\mathbf{x}$ 的可行值的集合只会有微小的影响。基本上，有两种方式使得上述结论不成立。$\mathbf{x}$ 的可行值的集合可能剧烈收缩或扩张。$g^{j}$ 函数的连续性确保当 $\mathbf{a}$ 只是微小变动时，剧烈的扩张不会发生。为了达到这一目的，需要附加一个条件。两个条件都包含在如下的定义中。

**定义 A2.3　约束连续性**

如果每个 $g^{j}:\mathbb{R}^{n}\times A\to\mathbb{R}$ 都是连续的，而且对满足约束 $g^{1}(\mathbf{x},\mathbf{a})\le0,\cdots,g^{m}(\mathbf{x},\mathbf{a})\le0$ 的每个 $(\mathbf{x}^{0},\mathbf{a}^{0})\in\mathbb{R}^{n}\times A$ 以及 $A$ 中每个收敛于 $\mathbf{a}^{0}$ 的序列 $\mathbf{a}^{k}$ 而言，在 $A$ 中都存在一个收敛于 $\mathbf{x}^{0}$ 的序列 $\mathbf{x}^{k}$ 使得对于每个 $k$，$(\mathbf{x}^{k},\mathbf{a}^{k})$ 都满足约束，则称其满足约束连续性。[55]

> **[注 55]**　这个定义等价于对应（correspondence）理论中上半连续性与下半连续性的概念。

**定理 A2.21　最大值定理**

假设 $S$ 是紧的，$f:D\to\mathbb{R}$ 是连续的，且满足约束连续性。则：

(1) 对于每个 $\mathbf{a}\in A$，(A2.35) 都存在一个解，因此值函数 $V(\mathbf{a})$ 被定义在所有的 $A$ 上。

(2) 值函数 $V:A\to\mathbb{R}$ 是连续的。

(3) 假设 $(\mathbf{x}^{k},\mathbf{a}^{k})$ 是在 $\mathbb{R}^{n}\times A$ 上的一个序列，它收敛于 $(\mathbf{x}^{*},\mathbf{a}^{*})\in\mathbb{R}^{n}\times A$。如果对于每个 $k$，当 $\mathbf{a}=\mathbf{a}^{k}$ 时，$\mathbf{x}^{k}$ 是 (A2.35) 的一个解，则当 $\mathbf{a}=\mathbf{a}^{*}$ 时，$\mathbf{x}^{*}$ 是 (A2.35) 的一个解；

(4) 如果对每个 $\mathbf{a}\in A$，(A2.35) 的解都是唯一的，且由函数 $\mathbf{x}(\mathbf{a})$ 给出，则 $\mathbf{x}:A\to\mathbb{R}^{n}$ 是连续的。

**证明：**　根据定理 A1.10，(1) 即刻可证，因为 $S$ 的紧性和每个 $g^{j}$ 的连续性意味着，对于每个 $\mathbf{a}\in A$，满足 $m$ 个约束 $g^{1}(\mathbf{x},\mathbf{a})\le0,\cdots,g^{m}(\mathbf{x},\mathbf{a})\le0$ 的 $\mathbf{x}\in\mathbb{R}^{n}$ 集合是紧的，也因为我们自始至终假设它是非空的。

接着我们来证明 (3)。利用反证法，假设 (3) 不成立。则当 $\mathbf{a}=\mathbf{a}^{*}$ 时，$\mathbf{x}^{*}$ 并不是 (A2.35) 的一个解。这意味着存在某个 $\hat{\mathbf{x}}\in\mathbb{R}^{n}$，使得 $(\hat{\mathbf{x}},\mathbf{a}^{*})\in S$ 且 $f(\hat{\mathbf{x}},\mathbf{a}^{*})>f(\mathbf{x}^{*},\mathbf{a}^{*})$。因为 $\mathbf{a}^{k}$ 收敛于 $\mathbf{a}^{*}$，适用于 $(\hat{\mathbf{x}},\mathbf{a}^{*})$ 的约束连续性意味着，在 $\mathbb{R}^{n}$ 中存在一个序列 $\hat{\mathbf{x}}^{k}$ 收敛于 $\hat{\mathbf{x}}$，对于每个 $k$，使得 $(\hat{\mathbf{x}}^{k},\mathbf{a}^{k})$ 满足约束条件。$f$ 的连续性意味着（参见定理 A1.9）$f(\hat{\mathbf{x}}^{k},\mathbf{a}^{k})$ 收敛于 $f(\hat{\mathbf{x}},\mathbf{a}^{*})$ 且 $f(\mathbf{x}^{k},\mathbf{a}^{k})$ 收敛于 $f(\mathbf{x}^{*},\mathbf{a}^{*})$。因为 $f(\hat{\mathbf{x}},\mathbf{a}^{*})>f(\mathbf{x}^{*},\mathbf{a}^{*})$，进而有：

$$f(\hat{\mathbf{x}}^{k},\mathbf{a}^{k})>f(\mathbf{x}^{k},\mathbf{a}^{k}),\ \text{对于所有足够大的 }k$$

但是这与以下事实矛盾，即当 $\mathbf{a}=\mathbf{a}^{k}$ 时，$\mathbf{x}^{k}$ 是 (A2.35) 的解。这就完成了 (3) 的证明。

为了证明 (2)，假设 $\{\mathbf{a}^{k}\}_{k\in I}$ 是 $A$ 中的一个序列，收敛于 $\mathbf{a}^{*}\in A$。根据定理 A1.9，这足以证明 $V(\mathbf{a}^{k})$ 收敛于 $V(\mathbf{a}^{*})$。于是，对某个 $\varepsilon>0$，存在 $I$ 的一个无限子集 $I'$，使得对每个 $k\in I'$，存在一个 (A2.35) 的解 $\mathbf{x}^{k}$，当 $\mathbf{a}=\mathbf{a}^{k}$ 时，有 $V(\mathbf{a}^{k})=f(\mathbf{x}^{k},\mathbf{a}^{k})$。因为每个 $(\mathbf{x}^{k},\mathbf{a}^{k})$ 都在紧集 $S$ 中，定理 A1.8 意味着序列 $\{\mathbf{x}^{k},\mathbf{a}^{k}\}_{k\in I}$ 有一个收敛于 $(\hat{\mathbf{x}},\hat{\mathbf{a}})$ 的子序列 $\{\mathbf{x}^{k},\mathbf{a}^{k}\}_{k\in I''}$，这里 $I''$ 是 $I'$ 的一个无限的子集。因为 $\{\mathbf{a}^{k}\}_{k\in I}$ 收敛于 $\mathbf{a}^{*}$，子集 $\{\mathbf{a}^{k}\}_{k\in I''}$ 也收敛于 $\mathbf{a}^{*}$。因此，根据 $f$ 的连续性，$\{V(\mathbf{a}^{k})=f(\mathbf{x}^{k},\mathbf{a}^{k})\}_{k\in I''}$ 收敛于 $f(\hat{\mathbf{x}},\mathbf{a}^{*})$。但是，因为对于 $k\in I''$，当 $\mathbf{a}=\mathbf{a}^{k}$ 时，每个 $\mathbf{x}^{k}$ 是 (A2.35) 的解，(3) 意味着，当 $\mathbf{a}=\mathbf{a}^{*}$ 时，$\hat{\mathbf{x}}$ 是 (A2.35) 的解。因此，$V(\mathbf{a}^{*})=f(\hat{\mathbf{x}},\mathbf{a}^{*})$，这样我们可得出结论：$\{V(\mathbf{a}^{k})\}_{k\in I''}$ 收敛于 $V(\mathbf{a}^{*})$。但这与以下事实相矛盾，即对于每个 $k\in I'\supseteq I''$，存在一个 $\varepsilon>0$，使得 $V(\mathbf{a}^{k})$ 不在 $V(\mathbf{a}^{*})$ 之内。

为了证明 (4)，假设 $\{\mathbf{a}^{k}\}_{k\in I}$ 是 $A$ 中的一个收敛于 $\mathbf{a}^{*}\in A$ 的序列。根据定理 A1.9，这足以表明 $\mathbf{x}(\mathbf{a}^{k})$ 收敛于 $\mathbf{x}(\mathbf{a}^{*})$。根据反证法，假设 $\mathbf{x}(\mathbf{a}^{k})$ 不收敛于 $\mathbf{x}(\mathbf{a}^{*})$。则对于某个 $\varepsilon>0$，存在 $I$ 的一个无限子集 $I'$，使得对于每个 $k\in I'$，$\mathbf{x}(\mathbf{a}^{k})$ 不在 $\mathbf{x}(\mathbf{a}^{*})$ 的 $\varepsilon$ 之内。对于每个 $k$，定义 $\mathbf{x}^{k}=\mathbf{x}(\mathbf{a}^{k})$。证明过程和 (2) 类似，且把它留作练习题。$\blacksquare$

如果 (A2.35) 的解始终唯一，且目标函数、约束条件和解在参数 $\mathbf{a}$ 上都是可微的，则存在一个强有力的定理，用以分析参数向量 $\mathbf{a}$ 的变化对值函数 $V(\mathbf{a})$ 的影响，这就是著名的包络定理（Envelope theorem）。为了使符号简单，我们将在一个约束条件下证明该定理（例如，$m=1$）。课后练习题会让你把结论推广到多约束的情形中。

**定理 A2.22　包络定理**

考虑只有一个约束条件的问题 (A2.35)，$(\mathbf{x},\mathbf{a})$ 是 $\mathbb{R}^{n}\times A$ 的一个开集 $W\times U$ 上的点，假设目标函数 $f$ 和约束函数 $g$ 在该点是连续可微的。对每个 $\mathbf{a}\in U$，假设 $\mathbf{x}(\mathbf{a})\in W$ 是 (A2.35) 的唯一解，它在 $U$ 上的 $\mathbf{a}$ 点是连续可微的，而且对于每个 $\mathbf{a}\in U$，约束 $g(\mathbf{x}(\mathbf{a}))\le0$ 是紧的。令 $(\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a}))$ 是定理 A2.20 中库恩-塔克条件的解。最后，令 $V(\mathbf{a})$ 是与问题相关的值函数。那么，包络定理表明，对于每个 $\mathbf{a}\in U$，有：

$$\frac{\partial V(\mathbf{a})}{\partial a_{j}}=\left.\frac{\partial\mathcal{L}}{\partial a_{j}}\right|_{\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a})},\quad j=1,\cdots,m$$

等式右侧表示拉格朗日方程对参数 $a_{j}$ 的偏导数在点 $(\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a}))$ 处的取值。

包络定理说的是，当一个参数变化时（进而假设整个问题必须被再次最优化），通过将问题的拉格朗日式对参数求偏导数，然后在原问题的一阶库恩-塔克条件的解处求导数的值，就可以推导出目标函数最优值的总效应，过程简单无比。尽管我们将定理的陈述限定在单约束的情形，但无论约束条件有多少，该定理均适用——只不过要满足一般的限制条件，即约束数量少于选择变量的数量。有鉴于定理的重要性，以及看起来不是那么的一目了然，下面就给出该定理的一个深入的证明。

**证明：**　首先构造出最大化问题的拉格朗日函数：

$$\mathcal{L}\equiv f(\mathbf{x},\mathbf{a})-\lambda[g(\mathbf{x},\mathbf{a})]$$

根据假设，$\mathbf{x}(\mathbf{a})$ 与 $\lambda(\mathbf{a})$ 满足定理 A2.20 中给出的一阶库恩-塔克条件，又因为约束是紧的，所以，对于每个 $\mathbf{a}\in U$，我们有：

$$\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}-\lambda(\mathbf{a})\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}=0,\quad i=1,\cdots,n$$

$$g(\mathbf{x}(\mathbf{a}),\mathbf{a})=0\tag{P.1}$$

$\mathcal{L}$ 对于参数 $a_{j}$ 的偏导数为：

$$\frac{\partial\mathcal{L}}{\partial a_{j}}=\frac{\partial f(\mathbf{x},\mathbf{a})}{\partial a_{j}}-\lambda\frac{\partial g(\mathbf{x},\mathbf{a})}{\partial a_{j}}$$

如果我们在点 $(\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a}))$ 处取值，可得到：

$$\left.\frac{\partial\mathcal{L}}{\partial a_{j}}\right|_{\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a})}=\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}-\lambda(\mathbf{a})\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}\tag{P.2}$$

如果我们能证明最大值函数关于 $a_{j}$ 的偏导数等于 (P.2) 的右侧，就证明了这个定理。

直接令 $V(\mathbf{a})$ 对 $a_{j}$ 求微分。因为 $a_{j}$ 通过它和每个变量 $x_{i}(\mathbf{a})$ 的关系而直接和间接地影响 $f$。一定要记住使用链式法则。得：

$$\frac{\partial V(\mathbf{a})}{\partial a_{j}}=\sum_{i=1}^{n}\underbrace{\left[\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}\right]\frac{\partial x_{i}(\mathbf{a})}{\partial a_{j}}}_{\text{链式法则}}+\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}$$

现在，返回一阶条件 (P.1)。重新排列第一项，得到

$$\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}\equiv\lambda(\mathbf{a})\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}},\quad i=1,\cdots,n$$

将其代入括号中的求和项，可以把 $V(\mathbf{a})$ 的偏导数重写为：

$$\frac{\partial V(\mathbf{a})}{\partial a_{j}}=\lambda(\mathbf{a})\sum_{i=1}^{n}\left[\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}\frac{\partial x_{i}(\mathbf{a})}{\partial a_{j}}\right]+\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}\tag{P.3}$$

最后的"伎俩"是，再回到一阶条件 (P.1) 并审视方程组中第二个恒等式。因为 $g(\mathbf{x}(\mathbf{a}),\mathbf{a})\equiv0$，我们能将这个恒等式的两侧对 $a_{j}$ 求微分，而且它们必然相等。因为常数 $0$ 的导数为 $0$，可得：

$$\sum_{i=1}^{n}\left[\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}\frac{\partial x_{i}(\mathbf{a})}{\partial a_{j}}\right]+\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}\equiv0$$

重新整理，有：

$$\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}\equiv-\sum_{i=1}^{n}\left[\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial x_{i}}\right]\frac{\partial x_{i}(\mathbf{a})}{\partial a_{j}}$$

把减号移入括号内，我们能用恒等式的左侧替代 (P.3) 中的整个求和项，得到：

$$\frac{\partial V(\mathbf{a})}{\partial a_{j}}=-\lambda(\mathbf{a})\frac{\partial g(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}+\frac{\partial f(\mathbf{x}(\mathbf{a}),\mathbf{a})}{\partial a_{j}}\tag{P.4}$$

(P.4) 的右侧与 (P.2) 的右侧相同。因此：

$$\frac{\partial V(\mathbf{a})}{\partial a_{j}}=\left.\frac{\partial\mathcal{L}}{\partial a_{j}}\right|_{\mathbf{x}(\mathbf{a}),\lambda(\mathbf{a})}$$

得证！$\blacksquare$

**例题 A2.11**　让我们来看看是否能证明包络定理。假设有 $f(x_{1},x_{2})\equiv x_{1}x_{2}$ 和一个简单的约束 $g(x_{1},x_{2})\equiv2x_{1}+4x_{2}-a$。面临的问题如下：

$$\max_{x_{1},x_{2}} x_{1}x_{2}\quad\text{s.t.}\quad 2x_{1}+4x_{2}-a=0$$

我们想知道目标函数的最大值如何随着（单个的、标量）参数 $a$ 而变化。下面会用两种方式来证明：首先，我们将推导出显函数 $V(a)$ 并对其求微分以得到答案；随后，我们将利用包络定理来看看，是否能得到相同的结果。

为了构造 $V(a)$，我们必须先解出用参数表示的选择变量的最优值。随后，我们将其代入到目标函数中（如 (A2.36) 那样）以得到 $V(a)$ 的一个表达式。[56] 请注意：这个问题稍稍不同于 (A2.35)，因为我们并没有要求选择变量具有非负性。因此，无需库恩-塔克条件，只是利用简单的拉格朗日方法即可。构造拉格朗日函数：

$$\mathcal{L}=x_{1}x_{2}-\lambda[2x_{1}+4x_{2}-a]$$

其一阶条件为：

$$\mathcal{L}_{1}=x_{2}-2\lambda=0$$

$$\mathcal{L}_{2}=x_{1}-4\lambda=0\tag{E.1}$$

$$\mathcal{L}_{\lambda}=a-2x_{1}-4x_{2}=0$$

对方程组求解，得到 $x_{1}(a)=a/4$，$x_{2}(a)=a/8$，$\lambda(a)=a/16$。通过把 $x_{1}$ 与 $x_{2}$ 的解代入目标函数，可形成最大值函数。于是，

$$V(a)=x_{1}(a)x_{2}(a)=\left(\frac{a}{4}\right)\left(\frac{a}{8}\right)=\frac{a^{2}}{32}$$

对 $V(a)$ 求 $a$ 的微分，这将告诉我们目标函数的最大值如何随着 $a$ 而变化。由此，可得

$$\frac{dV(a)}{da}=\frac{a}{16}$$

现在，让我们用包络定理来证明这个问题。定理告诉我们，为了理解函数的最大值如何随着参数而变动，只需对最大化问题的拉格朗日式求关于参数的导数，并在一阶条件 (E.1) 的解处取值。利用包络定理，我们首先得到：

$$\frac{dV(a)}{da}=\frac{\partial\mathcal{L}}{\partial a}=\lambda$$

随后我们能求该式在 (E.1) 的解处的值，这里 $\lambda(a)=a/16$。从而得出

$$\frac{dV(a)}{da}=\lambda(a)=\frac{a}{16}$$

检验该解。

除了证实包络定理"起作用"之外，这个例题也让我们深刻理解了那些"附带"变量（拉格朗日乘子）的意义，书后练习题会进一步探究。$\square$

> **[注 56]**　原书没有 (A2.36) 式，疑为公式 (A2.35) 之后的那个值函数。——译者注

尽管此时我们的注意力都集中在最大化问题及其相关的值函数上，但是，显然可以用类似的方式构建出最小化问题的值函数，而且包络定理也同样适用。

## A2.5　分离定理

在这一个数学附录结束之前，最后再来审视一下所谓的"分离"定理。这种思想用几何方法来看非常简单。图 A2—14 展示了 $\mathbb{R}^{2}$ 中两个不相交的凸集，$A$ 与 $B$。显然，我们可在它们之间画条线。可以说，这样一条线"分离"了两个集合。如果我们把这条线想象成方程，

$$p_{1}x_{1}+p_{2}x_{2}=I$$

这里 $p_{1}$，$p_{2}$ 与 $I$ 都是正的常数，则每个点 $(a_{1},a_{2})\in A$ 都使得

$$p_{1}a_{1}+p_{2}a_{2}>I$$

而且每个点 $(b_{1},b_{2})\in B$ 都使得

$$p_{1}b_{1}+p_{2}b_{2}<I$$

因此，如果 $\mathbf{p}=(p_{1},p_{2})$，则我们看到"分离"的几何概念可用解析法表达为

$$\mathbf{p}\cdot\mathbf{a}>\mathbf{p}\cdot\mathbf{b},\ \text{对于每个 }\mathbf{a}\in A\text{ 和每个 }\mathbf{b}\in B$$

![图 A2—14　分离的凸集](../images/appendixA2/figA2-14-separated-convex-sets.png)

*图 A2—14　分离的凸集*

现在想象 $\mathbb{R}^{3}$ 中两个不相交的凸集，比如一个球体和一个箱体，而且球体完全在箱体之外。显然，我们能再次分离这两个集合，这次用的是一个平面，而且有相同的解析表达式来描绘这种情形，只不过这里是用 $\mathbb{R}^{3}$ 中所有的向量。

下面的分离定理把这种思想推广到任意数量维度。我们将给出两个定理，第二个定理直接归纳了第一个，并允许集合（如 $A$ 与 $B$）是开的且彼此"相切"。

**定理 A2.23　第一分离定理**

假设 $C$ 是 $\mathbb{R}^{n}$ 的一个闭的凸子集，它不包括原点 $\mathbf{0}$。则存在一个长度为 $1$ 的向量 $\mathbf{p}\in\mathbb{R}^{n}$ 和 $\alpha>0$，使得：

$$\mathbf{p}\cdot\mathbf{c}\ge\alpha,\ \text{对于每个 }\mathbf{c}\in C$$

**证明：**　如果 $C$ 是空的，那就没什么好证明的。因此，假设 $C$ 是非空的。考虑最小化问题。

$$\min_{\mathbf{c}\in C}\|\mathbf{c}\|\tag{P.1}$$

如果闭集是有界的，它就应该是紧的。因为 $\|\mathbf{c}\|$ 是 $\mathbf{c}$ 的一个连续实值函数，我们可应用定理 A1.10 并得出结论：(P.1) 存在一个解。但 $C$ 不必是有界的。选择任意 $\mathbf{c}^{0}\in C$，并考虑以下问题

$$\min_{\mathbf{c}\in C'}\|\mathbf{c}\|\tag{P.2}$$

这里 $C'=\{\mathbf{c}\in C:\|\mathbf{c}\|\le\|\mathbf{c}^{0}\|\}$。因为 $C'$ 是闭的和有界的，(P.2) 有一个解 $\hat{\mathbf{c}}$。但 $\hat{\mathbf{c}}$ 也是 (P.1) 的一个解，因为如果存在某个 $\mathbf{c}'\in C$ 满足 $\|\mathbf{c}'\|\le\|\hat{\mathbf{c}}\|\le\|\mathbf{c}^{0}\|$，这与 $\hat{\mathbf{c}}$ 是 (P.2) 的解相矛盾。

因为 $\hat{\mathbf{c}}$ 是 (P.1) 的解，而且因为 $C$ 是凸的，则对于每个 $\mathbf{c}\in C$，我们有：

$$\|\alpha\mathbf{c}+(1-\alpha)\hat{\mathbf{c}}\|^{2}=\alpha^{2}\mathbf{c}\cdot\mathbf{c}+2\alpha(1-\alpha)\hat{\mathbf{c}}\cdot\mathbf{c}+(1-\alpha)^{2}\hat{\mathbf{c}}\cdot\hat{\mathbf{c}}$$

在 $\alpha\in[0,1]$ 内的 $\alpha=0$ 处，上式被最小化。因此，根据定理 A2.19，这个 $\alpha$ 的二次函数是可微的，当 $\alpha=0$ 处取值时，它对 $\alpha$ 的偏导数是非负的。即对于每个 $\mathbf{c}\in C$，有：

$$2\alpha\mathbf{c}\cdot\mathbf{c}+2(1-2\alpha)\hat{\mathbf{c}}\cdot\mathbf{c}-2(1-\alpha)\hat{\mathbf{c}}\cdot\hat{\mathbf{c}}\ge0,\ \alpha=0$$

也就是说，对于 $\mathbf{c}\in C$，

$$2\hat{\mathbf{c}}\cdot\mathbf{c}-2\hat{\mathbf{c}}\cdot\hat{\mathbf{c}}\ge0,$$

或者对于每个 $\mathbf{c}\in C$，等价于：

$$\hat{\mathbf{c}}\cdot\mathbf{c}\ge\hat{\mathbf{c}}\cdot\hat{\mathbf{c}}=\|\hat{\mathbf{c}}\|^{2}$$

因为 $\hat{\mathbf{c}}\in C$ 和 $\mathbf{0}\notin C$ 意味着 $\hat{\mathbf{c}}\ne\mathbf{0}$，我们可得出结论

$$\hat{\mathbf{c}}\cdot\mathbf{c}\ge\|\hat{\mathbf{c}}\|^{2}>0\quad \mathbf{c}\in C$$

因此，取 $\mathbf{p}=\hat{\mathbf{c}}/\|\hat{\mathbf{c}}\|$ 及 $\alpha=\|\hat{\mathbf{c}}\|>0$，我们有

$$\mathbf{p}\cdot\mathbf{c}\ge\alpha,\ \text{对于每个 }\mathbf{c}\in C$$

得证！$\blacksquare$

**定理 A2.24　第二分离定理**

假设 $A$ 与 $B$ 是 $\mathbb{R}^{n}$ 中不相交的凸子集，则存在一个长度为 $1$ 的向量 $\mathbf{p}\in\mathbb{R}^{n}$，使得：

$$\mathbf{p}\cdot\mathbf{a}\ge\mathbf{p}\cdot\mathbf{b},\ \text{对于每个 }\mathbf{a}\in A\text{ 和每个 }\mathbf{b}\in B$$

此外，如果集合 $A$ 与 $B$ 是闭的，而且至少有一个集合是有界的，则可以选择一个 $\mathbf{p}\in\mathbb{R}^{n}$，使得对于某个 $\alpha>0$，有：

$$\mathbf{p}\cdot(\mathbf{a}-\mathbf{b})>\alpha,\ \text{对于每个 }\mathbf{a}\in A\text{ 和每个 }\mathbf{b}\in B$$

**证明：**　让我们先从定理的第二部分开始。假设 $A$ 与 $B$ 都是闭的，且其中一个是有界的。把 $C$ 定义为集合差 $A-B$，它由所有形式为 $\mathbf{a}-\mathbf{b}$ 的点组成，这里 $\mathbf{a}\in A$ 且 $\mathbf{b}\in B$。不难证明 $C$ 是凸的。（试试看！）再花点儿功夫便可证明 $C$ 也是闭的（参见练习题 A2.37）。而且，因为 $A$ 与 $B$ 是不相交的，$C$ 并不包含原点 $\mathbf{0}$。因此，我们可应用定理 A2.23 并得出结论：存在一个长度为 $1$ 的向量 $\mathbf{p}\in\mathbb{R}^{n}$ 和 $\alpha>0$，对于每个 $\mathbf{c}\in C$，使得 $\mathbf{p}\cdot\mathbf{c}\ge\alpha$。但是，根据 $C$ 的定义，这意味着：

$$\mathbf{p}\cdot(\mathbf{a}-\mathbf{b})\ge\alpha,\ \text{对于每个 }\mathbf{a}\in A\text{ 和每个 }\mathbf{b}\in B$$

证明完毕！

现在，我们转回定理的第一部分，$A$ 与 $B$ 都不必是闭的或有界的。再次令 $C=A-B$，情形仍然是 $\mathbf{0}\notin C$ 且 $C$ 是凸的，但 $C$ 不再需要是闭的。因此，我们不能直接诉诸定理 A2.23。相反，令 $\bar{C}$ 是 $C$ 内点的收敛序列的所有极限之集合。集合 $\bar{C}$ 是闭的且凸的。（说服你自己！）而且 $\bar{C}$ 包含 $C$，因为 $C$ 中的每个点 $\mathbf{c}$ 都是常数序列 $\mathbf{c},\mathbf{c},\cdots$ 的极限。如果 $\mathbf{0}\notin\bar{C}$，就可使用定理 A2.23，就像 $C$ 为闭集时我们所做的那样。因此，假设 $\mathbf{0}\in\bar{C}$，根据练习题 A2.38，足以证明 $\mathbf{0}$ 是 $\partial\bar{C}$ 的一部分，$\bar{C}$ 的边界，因为存在一个长度为 $1$ 的向量 $\mathbf{p}\in\mathbb{R}^{n}$，对于每个 $\mathbf{c}\in C$，使得 $\mathbf{p}\cdot\mathbf{c}\ge0$，而且从 $C$ 的定义也能得到想要的结论。因此，仍需证明的是 $\mathbf{0}\in\partial\bar{C}$。

假设根据反证法，$\mathbf{0}\in\bar{C}$ 但 $\mathbf{0}\notin\partial\bar{C}$。于是，根据边界的定义，$\mathbf{0}\in\bar{C}$ 并非 $\bar{C}$ 之外任何点序列的极限。因此，存在 $\varepsilon>0$，使得以 $\mathbf{0}$ 为中心的 $\varepsilon$ 球 $B_{\varepsilon}(\mathbf{0})$ 被包含在 $\bar{C}$ 之内。（想想为何必须如此。）令 $\mathbf{e}_{i}$ 表示 $\mathbb{R}^{n}$ 中第 $i$ 个单位向量，$\mathbf{1}$ 表示 $n$ 维向量。选择足够小的 $\delta>0$，对于每个 $i=0,1,\cdots,n$，使得 $\delta\mathbf{e}_{i}$ 和 $-\delta\mathbf{1}$ 都在 $B_{\varepsilon}(\mathbf{0})\subset\bar{C}$ 内。根据 $\bar{C}$ 的定义，对每个 $i=0,1,\cdots,n$，存在一个 $C$ 中的点序列 $\{\mathbf{c}_{i}^{k}\}_{k=1}^{\infty}$，使得：

$$\mathbf{c}_{0}^{k}\rightarrow-\delta\mathbf{1}\ \text{且}\ \mathbf{c}_{i}^{k}\rightarrow\delta\mathbf{e}_{i},\ \text{对于 }i=1,\cdots,n\tag{P.1}$$

对每个 $k$，令 $C^{k}$ 是 $\mathbf{c}_{0}^{k},\mathbf{c}_{1}^{k},\cdots,\mathbf{c}_{n}^{k}$ 所有凸组合的集合。也就是说，$C^{k}=\{\mathbf{c}\in\mathbb{R}^{n}\mid \mathbf{c}=\sum_{i=0}^{n}\lambda_{i}\mathbf{c}_{i}^{k}$，对于某些非负的 $\lambda_{0},\lambda_{1},\cdots,\lambda_{n}$，其总和为 $1\}$。集合 $C^{k}$ 是闭且凸的（请检验！），而且 $C^{k}$ 包含在 $C$ 内，因为 $C^{k}$ 中的每个点都是凸集 $C$ 内的点的一个凸组合。因此，$\mathbf{0}\notin C^{k}$。这样我们可诉诸定理 A2.23 以得出结论：存在一个长度为 $1$ 的向量 $\mathbf{p}^{k}\in\mathbb{R}^{n}$，对于每个 $\mathbf{c}\in C^{k}$，使得 $\mathbf{p}^{k}\cdot\mathbf{c}\ge0$。特别地，对于每个 $k=1,2,\cdots$，

$$\mathbf{p}^{k}\cdot\mathbf{c}_{i}^{k}\ge0,\ \text{对于 }i=0,1,\cdots,n\tag{P.2}$$

因为序列 $\{\mathbf{p}^{k}\}$ 是有界的，定理 A1.8 意味着它有一个收敛的子序列 $\{\mathbf{p}^{k}\}_{k\in K}$，这里 $K$ 是指数 $1,2,\cdots$ 的一个无限子集。令 $\hat{\mathbf{p}}$ 表示这个子序列的极限，且 $\|\hat{\mathbf{p}}\|$ 是长度为 $1$ 的向量的极限。随着 $k\in K$ 趋向无穷，取 (P.2) 式的极限，并利用 (P.1)，得到：

$$\hat{\mathbf{p}}\cdot(-\delta\mathbf{1})\ \text{和}\ \hat{\mathbf{p}}\cdot(\delta\mathbf{e}_{i})\ge0,\ \text{对于 }i=1,\cdots,n\tag{P.3}$$

(P.3) 中最后的 $n$ 个不等式意味着 $\hat{p}_{i}\ge0$（$i=1,\cdots,n$）。结合 (P.3) 中第一个不等式，这蕴涵着 $\hat{\mathbf{p}}=\mathbf{0}$，这同 $\hat{\mathbf{p}}$ 长度为 $1$ 的事实相矛盾。证明完毕！$\blacksquare$

这里提供的两个分离定理用途广泛。读者可能想了解其他一些类似的定理，例如，在一个凸集边界上的点能从该集合分离出来吗？练习题 A2.39 将探讨这个问题。

## A2.6　练习题

**A2.1**　求以下函数的微分。判断在点 $x=2$ 处，函数是递增、递减还是常数？把各函数在点 $x=2$ 处按照局部凹、凸或线性进行分类。

(a) $11x^{3}-6x+8$。

(b) $(3x^{2}-x)(6x+1)$。

(c) $x^{2}-(1/x^{3})$。

(d) $(x^{2}+2x)^{3}$。

(e) $[3x/(x^{3}+1)]^{2}$。

(f) $[(1/x^{2}+2)-(1/x-2)]^{4}$。

(g) $\int_{x}^{1} e^{t^{2}}\,dt$。

**A2.2**　求出下列函数的一阶偏导数：

(a) $f(x_{1},x_{2})=2x_{1}-x_{1}^{2}-x_{2}^{2}$。

(b) $f(x_{1},x_{2})=x_{1}^{2}+2x_{2}^{2}-4x_{2}$。

(c) $f(x_{1},x_{2})=x_{1}^{3}-x_{2}^{2}-2x_{2}$。

(d) $f(x_{1},x_{2})=4x_{1}+2x_{2}-x_{1}^{2}+x_{1}x_{2}-x_{2}^{2}$。

(e) $f(x_{1},x_{2})=x_{1}^{3}-6x_{1}x_{2}+x_{2}^{2}$。

(f) $f(x_{1},x_{2})=3x_{1}^{2}-x_{1}x_{2}+x_{2}$。

(g) $f(x_{1},x_{2},x_{3})=\ln(x_{1}^{2}-x_{2}x_{3}-x_{3}^{2})$。

**A2.3**　令 $g(x_{a},x_{b})=f(x_{a}+x_{b},x_{a}-x_{b})$，这里 $f$ 是一个双变量的可微函数，如 $f=f(x_{u},x_{y})$。请证明：

$$\frac{\partial g}{\partial x_{a}}\frac{\partial g}{\partial x_{b}}=\left(\frac{\partial f}{\partial x_{u}}\right)^{2}-\left(\frac{\partial f}{\partial x_{v}}\right)^{2}$$

**A2.4**　证明 $y=x_{1}^{2}x_{2}+x_{2}^{2}x_{3}+x_{3}^{2}x_{1}$ 满足方程

$$\frac{\partial y}{\partial x_{1}}+\frac{\partial y}{\partial x_{2}}+\frac{\partial y}{\partial x_{3}}=(x_{1}+x_{2}+x_{3})^{2}$$

**A2.5**　找出下列函数的海塞矩阵并构建二次型 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}$。

(a) $y=2x_{1}-x_{1}^{2}-x_{2}^{2}$。

(b) $y=x_{1}^{2}+2x_{2}^{2}-4x_{2}$。

(c) $y=x_{1}^{3}-x_{2}^{2}+2x_{2}$。

(d) $y=4x_{1}+2x_{2}-x_{1}^{2}+x_{1}x_{2}-x_{2}^{2}$。

(e) $y=x_{1}^{3}-6x_{1}x_{2}+x_{2}^{2}$。

**A2.6**　证明：一个凸函数的二阶自偏导数一定总是非负的。

**A2.7**　对 $x_{2}$ 求偏导数，完成例题 A2.4。

**A2.8**　假设 $f(x_{1},x_{2})=\sqrt{x_{1}^{2}+x_{2}^{2}}$。

(a) 证明 $f(x_{1},x_{2})$ 是一次齐次的。

(b) 根据欧拉定理，我们应该得到 $f(x_{1},x_{2})=(\partial f/\partial x_{1})\,x_{1}+(\partial f/\partial x_{2})\,x_{2}$，证明该式。

**A2.9**　假设 $f(x_{1},x_{2})=(x_{1},x_{2})^{2}$ 和 $g(x_{1},x_{2})=(x_{1}^{2}x_{2})^{3}$。

(a) $f(x_{1},x_{2})$ 是齐次的，它是几次齐次的？

(b) $g(x_{1},x_{2})$ 是齐次的，它是几次齐次的？

(c) $h(x_{1},x_{2})=f(x_{1},x_{2})\,g(x_{1},x_{2})$ 是齐次的，它是几次齐次的？

(d) $k(x_{1},x_{2})=g(f(x_{1},x_{2}),f(x_{1},x_{2}))$ 是齐次的，它是几次齐次的？

(e) 请证明：只要 $f(x_{1},x_{2})$ 是 $m$ 次齐次的，$g(x_{1},x_{2})$ 是 $n$ 次齐次的，则 $k(x_{1},x_{2})=g(f(x_{1},x_{2}),f(x_{1},x_{2}))$ 是 $mn$ 次齐次的。

**A2.10**　在 $D\subset\mathbb{R}^{n}$ 上的一个实值函数 $h$ 如果能被写成 $g(f(\mathbf{x}))$ 的形式，则它被称为位似的（homothetic）。这里 $g:\mathbb{R}\to\mathbb{R}$ 是严格递增的，且 $f:D\to\mathbb{R}$ 是一次齐次的。请证明：如果可微函数 $h:D\to\mathbb{R}$ 是位似的，则对于每个 $\mathbf{x}\in D$ 和每个 $i$ 与 $j$，

$$\frac{\partial h(t\mathbf{x})/\partial x_{i}}{\partial h(t\mathbf{x})/\partial x_{j}}$$

在 $t>0$ 处是常数。这说明函数 $h$ 的水平集有何特征？

**A2.11**　令 $F(z)$ 是单变量 $z$ 的增函数。构造复合函数 $F(f(\mathbf{x}))$，证明：当且仅当 $\mathbf{x}^{*}$ 是 $F(f(\mathbf{x}))$ 的一个局部最大值（最小值）时，$\mathbf{x}^{*}$ 也是 $f(\mathbf{x})$ 的一个局部最大值（最小值）。

**A2.12**　假设 $f(\mathbf{x})$ 是一个凹函数，且 $M$ 是 $\mathbb{R}^{n}$ 中所有点的集合——给出了 $f$ 的全局最大值。证明 $M$ 是一个凸集。

**A2.13**　令 $f(\mathbf{x})$ 是一个凸函数。证明：当且仅当 $f(\mathbf{x})$ 在 $\bar{\mathbf{x}}$ 处达到一个全局最小值时，$f(\mathbf{x})$ 在 $\bar{\mathbf{x}}$ 也达到一个局部最小值。

**A2.14**　证明：如果 $f(\mathbf{x})$ 是严格凸的，且如果 $\bar{\mathbf{x}}$ 是 $f(\mathbf{x})$ 的一个全局最小值，则 $\bar{\mathbf{x}}$ 也是 $f(\mathbf{x})$ 唯一的全局最小值。

**A2.15**　检验例题 A2.6 中的计算，通过利用代入法来求解一阶偏导数的方程组。求 $x_{1}^{*}=3/7$ 和 $x_{2}^{*}=8/7$ 处的函数值并找出 $y^{*}$。通过求出在其他任何点的函数值并与 $y^{*}$ 做比较，证实我们在例题 A2.7 中发现的结论。

**A2.16**　找出下列情形中的临界点。

(a) $f(x_{1},x_{2})=2x_{1}-x_{1}^{2}-x_{2}^{2}$。

(b) $f(x_{1},x_{2})=x_{1}^{2}+2x_{2}^{2}-4x_{2}$。

(c) $f(x_{1},x_{2})=x_{1}^{3}-x_{2}^{2}+2x_{2}$。

(d) $f(x_{1},x_{2})=4x_{1}+2x_{2}-x_{1}^{2}+x_{1}x_{2}-x_{2}^{2}$。

(e) $f(x_{1},x_{2})=x_{1}^{3}-6x_{1}x_{2}+x_{2}^{2}$。

**A2.17**　证明严格凸函数情形中的定理 A2.15。

**A2.18**　令 $f(\mathbf{x})$ 表示定义在 $\mathbb{R}_{+}^{n}$ 上的实值函数，并考虑矩阵：

$$\mathbf{H}^{*}\equiv\begin{pmatrix}0 & f_{1} & \cdots & f_{n}\\ f_{1} & f_{11} & \cdots & f_{1n}\\ \vdots & \vdots & \ddots & \vdots\\ f_{n} & f_{n1} & \cdots & f_{nn}\end{pmatrix}$$

这是一种不同于我们在书中所看到的加边海塞矩阵。这里，二阶偏导数矩阵是由一阶偏导数和一个 $0$ 加边所形成的方阵，该矩阵的主子式是如下行列式：

$$D_{2}=\begin{vmatrix}0 & f_{1}\\ f_{1} & f_{11}\end{vmatrix}$$

$$D_{3}=\begin{vmatrix}0 & f_{1} & f_{2}\\ f_{1} & f_{11} & f_{12}\\ f_{2} & f_{21} & f_{22}\end{vmatrix},\ \cdots$$

$$D_{n}=|\mathbf{H}^{*}|$$

Arrow and Enthoven（1961）利用这些主子式的符号来构建以下几个有用的结论：

(i) 如果 $f(\mathbf{x})$ 是拟凹的，这些主子式的符号交替变化如下：$D_{2}\le0,\ D_{3}\ge0,\ \cdots$。

(ii) 如果对于所有的 $\mathbf{x}\ge\mathbf{0}$，这些主子式（取决于 $\mathbf{x}$）符号交替变化，从严格负的符号开始 $D_{2}<0,\ D_{3}>0$，则在非负象限上 $f(\mathbf{x})$ 是拟凹的。而且可以证明：如果对于所有的 $\mathbf{x}\gg\mathbf{0}$，那些主子式有着相同的符号交替变化模式，则 $f(\mathbf{x})$ 在（严格）正象限上是严格拟凹的。

(a) 函数 $f(x_{1},x_{2})=x_{1}x_{2}+x_{1}$ 在 $\mathbb{R}_{+}^{2}$ 上是拟凹的，证实它的主子式符号如 (ii) 那样交替变化。

(b) 令 $f(x_{1},x_{2})=a\ln(x_{1}+x_{2})+b$，其中 $a>0$。对于 $\mathbf{x}\gg\mathbf{0}$，这个函数是严格拟凹的吗？它是拟凹的吗？对于 $\mathbf{x}\ge\mathbf{0}$，但函数不等于 $0$，它又如何？请证明。

**A2.19**　令 $f(x_{1},x_{2})=(x_{1}x_{2})^{2}$。$f(\mathbf{x})$ 在 $\mathbb{R}_{+}^{2}$ 上是凹的吗？它在 $\mathbb{R}_{+}^{2}$ 上是拟凹的吗？

**A2.20**　证明：定理 A2.1 和定理 A2.4 的性质 4 的逆命题不为真。通过证明 $f(x)=-x^{4}$ 在 $\mathbb{R}$ 上是严格凹的，但其二阶导数并非到处严格为正。

**A2.21**　完成定理 A2.3 的证明。

**A2.22**　完成定理 A2.4 的证明。

**A2.23**　利用定理 A2.4 的第 2 部分来证明定理 A2.5。具体来说，当 $\mathbf{z}$ 是 $\mathbb{R}^{n}$ 中一个 $n$ 单位向量时，考虑乘积项 $\mathbf{z}^{T}\mathbf{H}(\mathbf{x})\mathbf{z}$。

**A2.24**　找出下列各方程的局部极值，并把它们的驻点按照最大值、最小值或既非最大又非最小值来分类。

(a) $f(x_{1},x_{2})=2x_{1}-x_{1}^{2}-x_{2}^{2}$。

(b) $f(x_{1},x_{2})=x_{1}^{2}+2x_{2}^{2}-4x_{2}$。

(c) $f(x_{1},x_{2})=x_{1}^{3}-x_{2}^{2}+2x_{2}$。

(d) $f(x_{1},x_{2})=4x_{1}+2x_{2}-x_{1}^{2}+x_{1}x_{2}-x_{2}^{2}$。

(e) $f(x_{1},x_{2})=x_{1}^{3}-6x_{1}x_{2}+x_{2}^{2}$。

**A2.25**　求解如下问题，说出在该解点处的函数最优值。

(a) $\min_{x_{1},x_{2}} x_{1}^{2}+x_{2}^{2}\quad\text{s.t.}\quad x_{1}x_{2}=1$。

(b) $\min_{x_{1},x_{2}} x_{1}x_{2}\quad\text{s.t.}\quad x_{1}^{2}+x_{2}^{2}=1$。

(c) $\min_{x_{1},x_{2}} x_{1}x_{2}^{2}\quad\text{s.t.}\quad x_{1}^{2}/a^{2}+x_{2}^{2}/b^{2}=1$。

(d) $\min_{x_{1},x_{2}} x_{1}+x_{2}\quad\text{s.t.}\quad x_{1}^{4}+x_{2}^{4}=1$。

(e) $\min_{x_{1},x_{2}},\ x_{3}x_{1}x_{2}^{2}x_{3}^{3}\quad\text{s.t.}\quad x_{1}+x_{2}+x_{3}=1$。

**A2.26**　画出 $f(x)=6-x^{2}-4x$。找到函数的无约束（全局）最大值的点，并计算在该点处的函数值。比较该值与函数受非负约束 $x\ge0$ 时取得的最大值。

**A2.27**　在最小化 $x\ge0$ 约束下的 $f(x)$ 过程中，可能出现三种情况。约束可能是紧的、紧的但无关的或非紧的。构建三个类似图 A2—9 的图形来阐明这三种情况。证明：(A2.32) 中的三个条件解释了三种情况。构建第四种情况以表明书中暗指的“麻烦的”情况，并解释为何它能被 (A2.32) 中的条件所排除。

**A2.28**　陈述适用于以下最小化问题的库恩-塔克定理。

$$\min_{x_{1},x_{2}} f(x_{1},x_{2})\quad\text{s.t.}\quad g(x_{1},x_{2})\le0$$

和 $x_{1}\ge0,\ x_{2}\ge0$。

**A2.29**　在定理 A2.20 的证明中，我们用到了以下事实，即 $\mathbb{R}^{n}$ 中的有限个向量的非负线性组合的集合是一个闭集。本习题将引导读者来证明这个事实。令 $\mathbf{a}^{1},\cdots,\mathbf{a}^{N}$ 是 $\mathbb{R}^{n}$ 中的向量，且 $B=\{\mathbf{b}\in\mathbb{R}^{n}\mid \mathbf{b}=\sum_{i=1}^{N}\lambda_{i}\mathbf{a}^{i}\}$，对于某些 $\lambda_{1}\ge0,\ \cdots,\ \lambda_{n}\ge0$。假设 $\mathbf{b}^{1},\mathbf{b}^{2},\cdots$ 是 $B$ 中收敛于 $\mathbf{b}^{*}$ 的点序列。我们希望证明 $\mathbf{b}^{*}$ 在 $B$ 中。

(a) 证明：$B$ 中的任意 $\mathbf{b}$ 总能被写成 $\mathbf{a}^{i}$ 的一个最小的非负线性组合，这里的“最小”意味着由 $\lambda_{i}$ 所给出的 $\mathbf{a}^{i}$ 的正权重数不能再减少了。

(b) 证明：对每个 $k=1,2,\cdots$ 和每个 $i$，如果 $\mathbf{b}^{k}=\sum_{i=1}^{N}\lambda_{i}^{k}\mathbf{a}^{i}$，非负序列 $\{\lambda_{i}^{k}\}_{k=1}^{\infty}$ 是有界的，则 $\mathbf{b}^{*}$ 在 $B$ 中。

(c) 对于每个 $k=1,2,\cdots$ 和某个 $i$，假设 $\mathbf{b}^{k}=\sum_{i=1}^{N}\lambda_{i}^{k}\mathbf{a}^{i}$，非负序列 $\{\lambda_{i}^{k}\}_{k=1}^{\infty}$ 是无界的。

(i) 把 $\mathbf{b}^{k}$ 除以求和式 $(\lambda_{1}^{k}+\cdots+\lambda_{N}^{k})$，并得出结论：$\sum_{i=1}^{N}\beta_{i}^{*}\mathbf{a}^{i}=\mathbf{0}$（零向量），对于某些非负的 $\beta_{1}^{*},\cdots,\beta_{N}^{*}$ 其总和为 $1$。

(ii) 证明：存在 $\beta_{i}^{*}>0$ 和 $k$，使得

$$\frac{\lambda_{i}^{k}}{\beta_{i}^{*}}\ge\frac{\lambda_{j}^{k}}{\beta_{j}^{*}}>0,\ \text{对于所有的 }j,\ \text{使得 }\beta_{j}^{*}>0$$

(iii) 从 (i) 和 (ii) 中得出以下结论，对于这里识别出的 $i'$ 与 $k$，存在：

$$\mathbf{b}^{k}=\sum_{i=1}^{N}\lambda_{i}^{k}\mathbf{a}^{i}=\sum_{j\ne i'}(\lambda_{j}^{k}-\beta_{j}^{*}\frac{\lambda_{i'}^{k}}{\beta_{i'}^{*}})\mathbf{a}^{j}$$

使得 $\sum_{i=1}^{N}\lambda_{i}^{k}\mathbf{a}^{i}$ 并没有表示 $\mathbf{b}^{k}$ 是 $\mathbf{a}^{i}$ 最小的非负线性组合。

(d) 从 (a) 至 (c) 中得出以下结论：因为在序列 $\mathbf{b}^{1},\mathbf{b}^{2},\cdots$ 中的每一项都能被写成 $\mathbf{a}^{i}$ 的一个最小的非负线性组合，在那些线性组合中的权重序列必然是有界的，因此 $\mathbf{b}^{*}$ 在 $B$ 中。

**A2.30**　证明：当仅有的约束 $x_{1}\ge0,\ \cdots,\ x_{n}\ge0$ 时，定理 A2.20 可简化成定理 A2.19。

**A2.31**　令 $f(\mathbf{x})$ 和 $g^{j}(\mathbf{x})$（$j=1,\cdots,m$）是在某定义域 $D\subset\mathbb{R}^{n}$ 上的实值函数。令 $\mathbf{x}^{*}$ 是 $D$ 的一个内部点，并假设 $\mathbf{x}^{*}$ 在 $D$ 上最大化 $f(\mathbf{x})$，其面临的约束是 $g^{j}(\mathbf{x})\le0$（$j=1,\cdots,m$）。假设在最优点 $\mathbf{x}^{*}$ 处，$f$ 和每个 $g^{j}$ 都是连续可微的，而且约束 $j=1,\cdots,K$ 是紧的，约束 $j=K+1,\cdots,m$ 是非紧的。如果 $g^{j}(\mathbf{x})=a_{j}+\mathbf{b}^{j}\cdot\mathbf{x}$，某些 $a_{j}\in\mathbb{R}$ 和 $\mathbf{b}^{j}\in\mathbb{R}^{n}$。否则，约束 $j$ 是非线性的。考虑以下约束品性条件的合集。

(i) $\nabla g^{1}(\mathbf{x}^{*}),\cdots,\nabla g^{K}(\mathbf{x}^{*})$ 是线性独立的；

(ii) 没有 $\nabla g^{1}(\mathbf{x}^{*}),\cdots,\nabla g^{K}(\mathbf{x}^{*})$ 的凸组合是零向量；

(iii) 存在 $\mathbf{z}\in\mathbb{R}^{n}$，对于每个 $j=1,\cdots,K$，使得 $\nabla g^{j}(\mathbf{x}^{*})\cdot\mathbf{z}<0$；

(iv) 存在 $\mathbf{z}\in\mathbb{R}^{n}$，对于每个 $j=1,\cdots,K$，使得 $\nabla g^{j}(\mathbf{x}^{*})\cdot\mathbf{z}\le0$，对于非线性约束，不等式严格成立；

(v) 对于每个 $\mathbf{p}\in\mathbb{R}^{n}$，使得 $\nabla g^{1}(\mathbf{x}^{*})\cdot\mathbf{p}\le0,\ \cdots,\ \nabla g^{K}(\mathbf{x}^{*})\cdot\mathbf{p}\le0$，而且对于每个 $\delta>0$，都存在 $\varepsilon>0$ 和一个连续可微函数 $h:(-\varepsilon,\varepsilon)\to\mathbb{R}^{n}$，使得 $h(0)=\mathbf{x}^{*}$，$\nabla h(0)$ 是在 $\mathbf{p}$ 的 $\delta$ 之内，而且对于每个 $s\in(-\varepsilon,\varepsilon)$ 和每个 $j=1,\cdots,K$，都有 $g^{j}(h(s))\le0$。

(a) 证明：(i) $\Rightarrow$ (ii) $\Rightarrow$ (iii) $\Rightarrow$ (iv) $\Rightarrow$ (v)。

(b) 证明：如果所有的约束都是线性的，则 (iv) 总会被满足。根据 (a) 得出结论：如果所有的约束都是线性的，则 (iv) 与 (v) 总会被满足。

(c) 利用定理 A2.20 的证明为指南，证明：如果 (v) 成立，则存在所有非负的拉格朗日乘子 $\lambda_{1}^{*},\cdots,\lambda_{K}^{*}$，使得：

$$\nabla f(\mathbf{x}^{*})-\sum_{j=1}^{K}\lambda_{j}^{*}\nabla g^{j}(\mathbf{x}^{*})=0.$$

无须证明 $\lambda_{j}^{*}$ 是唯一的。请注意：根据 (a) 可以证明，当 (i) 至 (v) 中任何一个约束品性条件成立时，这种 $\lambda_{j}^{*}$ 都存在。（当然，定理 A2.20 包括了以下情况，即当 (i) 成立时，而且在那种特殊情况中，$\lambda_{j}^{*}$ 是唯一的。）因此你可以一般化定理 A2.20。

**A2.32**　Arrow and Enthoven（1961）考虑了拟凹规划问题

$$\max_{\mathbf{x}} f(\mathbf{x})\quad\text{s.t.}\quad g(\mathbf{x})\le0$$

和 $\mathbf{x}\ge\mathbf{0}$，

其中 $f(\mathbf{x})$ 是拟凹的，$g(\mathbf{x})$ 是拟凸的。

(a) 证明：如果 $\mathbf{x}^{*}$ 是一个局部最大值，则它也是一个全局最大值。

(b) 证明：如果 $f(\mathbf{x})$ 是严格拟凹的，则全局最大值是唯一的。

**A2.33**　考虑一个最大化问题，其中目标函数为 $f(x_{1},\cdots,x_{n})$，且存在 $m$ 个形式为 $g^{j}(x_{1},\cdots,x_{n})-a_{j}=0$（$j=1,\cdots,m$）的约束。这里，没有一个 $a_{j}$ 进入目标函数，而且每个 $a_{j}$ 只进入到一个约束中。在诸如此类的问题中，$a_{j}$ 被称为对第 $j$ 个约束的约束常量（constraint constant）。在包络定理的假设下，证明：我们可以把与每个约束相关的拉格朗日乘子解释为相关约束常量的每次变动对目标函数最大值的影响。在 $m$ 个不等式 $g^{j}(x_{1},\cdots,x_{n})\le a_{j}$ 约束下重复此练习题，并再次证明：第 $j$ 个约束的拉格朗日乘子是值函数对 $a_{j}$ 的导数。因此，我们可以把第 $j$ 个拉格朗日乘子解释为放松第 $j$ 个约束的边际值。

**A2.34**　考虑非线性规划问题

$$\max_{x_{1},x_{2}} f(x_{1},x_{2})\quad\text{s.t.}$$

$$g(x_{1},x_{2})-a\le0.$$

显然，增加 $a$ 不能减少 $f$ 的最大值，因为可行集增加。通过诉诸包络定理和库恩-塔克定理，以另一种方式来证明。（当然，第二种证明不如第一种好，因为它既不够简单，又需要一些额外的假设。）

**A2.35**　完成定理 A2.21 的证明。

**A2.36**　把包络定理推广到多约束的情形中。假设（局部地，对所有 $\mathbf{a}\in U$）某些约束总是紧的，其余约束总是非紧的。

**A2.37**　假设 $A$ 与 $B$ 是 $\mathbb{R}^{n}$ 的闭子集，且 $A$ 是有界的。

(a) 证明 $A-B$ 是闭的。

(b) 令 $A$ 为 $\mathbb{R}^{2}$ 的子集，弱低于横轴；令 $B$ 为 $\mathbb{R}^{2}$ 的子集，弱高于由 $y=1/x$ 所定义的正象限内的双曲线。证明 $A$ 与 $B$ 是闭的，但 $A-B$ 不是闭的。

**A2.38**　假设 $A$ 是 $\mathbb{R}^{n}$ 的闭凸集，而且 $\mathbf{a}^{*}$ 是 $A$ 边界上的一个元素。

(a) 利用集合边界的定义来证明，存在一个点的序列 $\mathbf{a}^{1},\mathbf{a}^{2},\cdots$ 不包括在 $A$ 之内，但它收敛于 $\mathbf{a}^{*}$。

(b) 对于每个 $k$，利用定理 A2.23 来确定存在一个长度为 $1$ 的向量 $\mathbf{p}^{k}$，它满足：

$$\mathbf{p}^{k}\cdot\mathbf{a}\ge\mathbf{p}^{k}\cdot\mathbf{a}^{k},\ \text{对于每个}\ \mathbf{a}\in A$$

(c) 通过考察一个收敛序列 $\{\mathbf{p}^{k}\}_{k=1}^{\infty}$ 得出结论：存在一个长度为 $1$ 的向量 $\hat{\mathbf{p}}\in\mathbb{R}^{n}$，使得：

$$\hat{\mathbf{p}}\cdot\mathbf{a}\ge\hat{\mathbf{p}}\cdot\mathbf{a}^{k},\ \text{对于每个}\ \mathbf{a}\in A$$

**A2.39**　重复练习题 A2.38，而无须假设 $A$ 是闭的。在 (b) 部分中，使用定理 A2.24 而不是定理 A2.23。
