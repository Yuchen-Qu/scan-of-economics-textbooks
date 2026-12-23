---
title: "第 2 章　消费者理论的若干专题（2.1 对偶：一个详细的说明）"
book: "高级微观经济理论（第三版）"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\中文教材\\杰弗里·A·杰里_菲利普·J·瑞尼_高级微观经济理论.pdf"
pdf_pages: "68-77"
printed_pages: "56-65"
transcribed: "2026-12-23"
---

# 第 2 章　消费者理论的若干专题

本章将探讨消费者理论的其他主题。我们先从对偶理论开始，彻底考察效用、间接效用以及支出函数之间的联系。接下来会研究经典的“可积性”问题，我们想知道，一个关于收入和价格的函数必须要满足哪些条件，才能成为一个合格的效用最大化消费者的需求函数。我们的理论为可观察的需求行为施加了各种约束，而该问题的答案就会给这些约束提供一个完整的说明。“显示偏好”是构建需求理论的另一种方法，本章也会关注这个理论。最后，通过探讨不确定条件下的选择问题，我们将对个体消费者的介绍做个总结。

## 2.1　对偶：一个详细的说明

前面说过，效用最大化问题和支出最小化问题的解在某种意义上是相同的，定理 1.9 郑重其事地表达了这个思想。本节将进一步探讨直接效用函数、间接效用函数以及支出函数之间的关系。我们将表明，从若干有关偏好的公理出发来推导出消费者理论，尽管看起来顺理成章、一气呵成，但基于支出行为的公理也能发展出一个同样（或等价）的理论。实际上，对每一个关于价格和收入的函数来说，一旦具有了支出函数的全部性质之后，也就成为支出函数了，一个性状良好（well-behaved）的效用函数就能生成出这样的支出函数。结论的本身很有趣，当用它来完整地刻画消费者需求行为理论的可观察特征时，其真正的意义就一目了然。这个令人惊讶的特征源于所谓的“可积性定理”，下一节会详细介绍。考虑到该结论的重要性，本节可视为后面内容的铺垫。

### 2.1.1　支出和消费者的偏好

考虑任意一个价格和效用的函数 $E(\mathbf{p},u)$，它可不一定就是支出函数。现在，假设 $E$ 满足定理 1.7 提到的支出函数的所有性质（性质 1～7），即关于 $u$ 是连续的、严格递增的和无上界的，而关于 $\mathbf{p}$ 是递增的、一阶齐次的、凹的和可微的。所以，它“看起来像”一个支出函数，我们将证明，它一定是支出函数。特别地，我们会介绍，在 $\mathbb{R}^n_+$ 中必存在一个效用函数，它的支出函数恰好是 $E$，而本章确实也会明确给出一个构建此类效用函数的方法。

为了了解函数的构建方式，如图 2—1（a）所示，选择 $(\mathbf{p}^0,u^0)\in\mathbb{R}^n_{++}\times\mathbb{R}_+$，并取 $E$ 值，得到 $E(\mathbf{p}^0,u^0)$ 的数值，再用这个数构建消费集上的“半空间”：

$$ A(\mathbf{p}^0,u^0)\equiv\{\mathbf{x}\in\mathbb{R}^n_+\mid \mathbf{p}^0\cdot\mathbf{x}\ge E(\mathbf{p}^0,u^0)\} $$

注意，$A(\mathbf{p}^0,u^0)$ 是一个包含了超平面 $\mathbf{p}^0\cdot\mathbf{x}=E(\mathbf{p}^0,u^0)$ 及其上方所有点的一个闭的凸集。现在保持 $u^0$ 不变而选择一个新的 $\mathbf{p}^1$ 再建一个闭的凸集：

$$ A(\mathbf{p}^1,u^0)\equiv\{\mathbf{x}\in\mathbb{R}^n_+\mid \mathbf{p}^1\cdot\mathbf{x}\ge E(\mathbf{p}^1,u^0)\} $$

对所有的 $\mathbf{p}\gg0$ 不断地重复这个过程，最后会形成一个无限的交集：

$$ A(u^0)\equiv\bigcap_{\mathbf{p}\gg0}A(\mathbf{p},u^0)=\{\mathbf{x}\in\mathbb{R}^n_+\mid \mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u^0),\ \text{对所有的}\ \mathbf{p}\gg0\} \tag{2.1} $$

图 2—1（b）的阴影部分画出了 $A(\mathbf{p},u^0)$ 的一个有限的交集，从中大致可以看出 $A(u^0)$ 的样子。可以想象一下，随着考察的价格逐渐增加，会有更多的集合并入到这个交集中，阴影部分的面积会越来越接近一个拟凹实值函数的上优集。这样你会察觉到，用这些集合可以构建一个间接效用函数，它代表着凸且单调的偏好。的确如此！下面的定理就说明了这一点。

![图 2—1　（a）A(p⁰,u⁰) 的闭的半空间　（b）有限个 A(p,u⁰) 的交集](../images/chapter02/fig2-1-halfspace-sets.png)

*图 2—1　（a）$A(\mathbf{p}^0,u^0)$ 的闭的半空间　（b）有限个 $A(\mathbf{p},u^0)$ 的交集*

**定理 2.1　由支出函数来构建效用函数**

令 $E:\mathbb{R}^n_{++}\times\mathbb{R}_+\to\mathbb{R}_+$ 满足定理 1.7 给出的关于支出函数的全部 7 条性质，$A(u)$ 同（2.1）中的一样，函数 $u:\mathbb{R}^n_+\to\mathbb{R}_+$ 由下式给出：

$$ u(\mathbf{x})\equiv\max\{u\ge0\mid\mathbf{x}\in A(u)\} $$

那么，该函数必为递增的、无上界的且拟凹的。

你可能会奇怪，为什么要用这种方式来定义 $u(\mathbf{x})$ 呢，毕竟用 $E(\mathbf{p},u)$ 来给 $\mathbf{x}\in\mathbb{R}^n_+$ 赋值的方式是多种多样的。为了了解个中原因，让我们暂且忘了 $u(\mathbf{x})$ 的含义，假设 $E(\mathbf{p},u)$ 其实就是由某个效用函数 $u(\mathbf{x})$ 生成的支出函数。现在，怎么利用 $E(\mathbf{p},u)$ 的信息再推导回 $u(\mathbf{x})$ 呢？注意，根据支出函数的定义，对所有的 $\mathbf{p}\gg0$，有 $\mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u(\mathbf{x}))$；而且对某些价格来说，该式常以等式成立。这样的话，鉴于 $E$ 关于 $u$ 是严格递增的，所以 $u(\mathbf{x})$ 就是 $u$ 的最大值，使得 $\mathbf{x}\in A(u)$。于是，当 $E(\mathbf{p},u)$ 真是一个支出函数的时候，刚才所作的构建工作恰好就是倒推出生成该支出函数的效用函数。前面的过程告诉我们，证明所采用的策略是：先说明 $u(\mathbf{x})$ 是一个由定理 2.1 所定义的且满足了相关公理的效用函数；然后再表明，$E$ 实际上就是由 $u(\mathbf{x})$ 所生成的一个支出函数（这正是定理 2.2 的内容）。下面给出定理 2.1 的证明。

**证明**：注意，根据 $A(u)$ 的定义，我们可以将 $u(\mathbf{x})$ 写成：

$$ u(\mathbf{x})\equiv\max\{u\ge0\mid\mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u)\ \ \forall\,\mathbf{p}\gg0\} $$

首先必须要做的工作是明确定义 $u(\mathbf{x})$ 这个函数，也就是必须证明集合 $\{u\ge0\mid\mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u)\ \forall\,\mathbf{p}\gg0\}$ 包含了最大的元素。原因大致如下：首先，我们将该集合称为 $B(\mathbf{x})$，因为 $E(\mathbf{p},u)$ 关于 $u$ 是无上界且递增的，所以 $B(\mathbf{x})$ 必有上界以及一个最小的上界值 $\bar{a}$。因为 $B(\mathbf{x})$ 是一个闭集，必可证明 $\bar{a}\in B(\mathbf{x})$，具体原因略去不表。

明确定义了 $u(\mathbf{x})$ 之后，再来考虑一下 $u(\mathbf{x})$ 递增的问题。

如果 $\mathbf{x}^1\ge\mathbf{x}^2$，那么

$$ \mathbf{p}\cdot\mathbf{x}^1\ge\mathbf{p}\cdot\mathbf{x}^2\quad\forall\,\mathbf{p}\gg0 \tag{P.1} $$

由于 $\mathbf{x}^1$ 所有的成分都不会小于 $\mathbf{x}^2$，根据 $u(\mathbf{x}^2)$ 的定义，有：

$$ \mathbf{p}\cdot\mathbf{x}^2\ge E(\mathbf{p},u(\mathbf{x}^2))\quad\forall\,\mathbf{p}\gg0 \tag{P.2} $$

将（P.1）和（P.2）结合在一起，意味着

$$ \mathbf{p}\cdot\mathbf{x}^1\ge E(\mathbf{p},u(\mathbf{x}^2))\quad\forall\,\mathbf{p}\gg0 \tag{P.3} $$

因此，$u(\mathbf{x}^2)$ 满足条件 $\mathbf{x}^1\in A(u(\mathbf{x}^2))$，但 $u(\mathbf{x}^1)$ 是满足 $\mathbf{x}^1\in A(u)$ 的最大的 $u$，于是有 $u(\mathbf{x}^1)\ge u(\mathbf{x}^2)$，这表明 $u(\mathbf{x})$ 是递增的。

$u(\cdot)$ 在 $\mathbb{R}^n_+$ 上无界源于 $E(\cdot)$ 关于 $\mathbf{p}$ 是递增的、凹的、齐次的和可微的等性质，以及 $u$ 的定义域是全部的 $\mathbb{R}^n_+$ 这个事实。这里就不再赘述了（可参考定理 2.2 的证明）。

为了证明 $u(\cdot)$ 是拟凹的，我们必须说明，对所有的 $\mathbf{x}^1$，$\mathbf{x}^2$ 以及二者的凸组合 $\mathbf{x}^t$ 来说，有 $u(\mathbf{x}^t)\ge\min\left[u(\mathbf{x}^1),u(\mathbf{x}^2)\right]$。为了了解这一点，假设 $u(\mathbf{x}^1)=\min\left[u(\mathbf{x}^1),u(\mathbf{x}^2)\right]$，由于 $E$ 关于 $u$ 是严格递增的，进而 $E(\mathbf{p},u(\mathbf{x}^1))\le E(\mathbf{p},u(\mathbf{x}^2))$ 以及

$$ tE(\mathbf{p},u(\mathbf{x}^1))+(1-t)E(\mathbf{p},u(\mathbf{x}^2))\ge E(\mathbf{p},u(\mathbf{x}^1))\quad\forall\,t\in[0,1] \tag{P.4} $$

根据 $u(\mathbf{x}^1)$，$u(\mathbf{x}^2)$ 的定义，有：

$$ \mathbf{p}\cdot\mathbf{x}^1\ge E(\mathbf{p},u(\mathbf{x}^1)),\quad\forall\,\mathbf{p}\gg0 $$

$$ \mathbf{p}\cdot\mathbf{x}^2\ge E(\mathbf{p},u(\mathbf{x}^2)),\quad\forall\,\mathbf{p}\gg0 $$

将两个式子各自乘以 $t\ge0$ 和 $(1-t)\ge0$，然后相加，利用（P.4），有：

$$ \mathbf{p}\cdot\mathbf{x}^t\ge E(\mathbf{p},u(\mathbf{x}^1)),\quad\forall\,\mathbf{p}\gg0\ \text{以及}\ t\in[0,1] $$

因此，根据 $u(\mathbf{x}^t)$ 的定义，有 $u(\mathbf{x}^t)\ge u(\mathbf{x}^1)=\min\left[u(\mathbf{x}^1),u(\mathbf{x}^2)\right]$，得证。

**■**

定理 2.1 说明，我们可以从支出函数出发来构建一个效用函数，它表示了凸且单调的偏好，当然，偏好的性质远不止于此。如果我们由这个偏好和效应函数出发，会推导出一个相关的支出函数，终点又回到了起点！

**定理 2.2　引致效用 u 的支出函数是 E**

令 $E(\mathbf{p},u)\in\mathbb{R}^n_{++}\times\mathbb{R}_+$ 满足定理 1.7 规定的支出函数的全部 7 条性质，$u(\mathbf{x})$ 是像定理 2.1 那样由 $E$ 推导出来的，那么对于所有的非负的价格和收入，有：

$$ E(\mathbf{p},u)=\min_{\mathbf{x}}\mathbf{p}\cdot\mathbf{x}\quad\text{s.t.}\quad u(\mathbf{x})\ge u $$

即 $E(\mathbf{p},u)$ 是由引致效用（或派生效用，derived utility）$u(\mathbf{x})$ 生成的支出函数。

**证明**：将 $\mathbf{p}^0\gg0$ 和 $u^0\ge0$ 保持不变，假设 $\mathbf{x}\in\mathbb{R}^n_+$ 满足 $u(\mathbf{x})\ge u^0$。注意，由于 $u(\cdot)$ 像定理 2.1 那样可由 $E$ 推出，于是，必有：

$$ \mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u(\mathbf{x})),\quad\forall\,\mathbf{p}\gg0 $$

此外，由于 $E$ 是一个递增的效用函数，并且 $u(\mathbf{x})\ge u^0$，必有：

$$ \mathbf{p}\cdot\mathbf{x}\ge E(\mathbf{p},u^0)\quad\forall\,\mathbf{p}\gg0 \tag{P.1} $$

于是，对任意价格 $\mathbf{p}^0$，有：

$$ E(\mathbf{p}^0,u^0)\le\mathbf{p}^0\cdot\mathbf{x}\quad\forall\,\mathbf{x}\in\mathbb{R}^n_+\quad\text{s.t.}\quad u(\mathbf{x})\ge u^0 \tag{P.2} $$

可（P.2）意味着：

$$ E(\mathbf{p}^0,u^0)\le\min_{\mathbf{x}\in\mathbb{R}^n_+}\mathbf{p}^0\cdot\mathbf{x}\quad\text{s.t.}\quad u(\mathbf{x})\ge u^0 \tag{P.3} $$

我们想表明（P.3）的第一个不等式是束紧的（取等式）。为了证明这一点，需要找到（单独的）一个 $\mathbf{x}^0\in\mathbb{R}^n_+$，使得：

$$ \mathbf{p}^0\cdot\mathbf{x}^0\le E(\mathbf{p}^0,u^0)\quad\text{以及}\quad u(\mathbf{x}^0)\ge u^0 \tag{P.4} $$

这显然意味着（P.3）等式右侧的最小值不会大于 $E(\mathbf{p}^0,u^0)$。

为了构建（P.4），根据欧拉定理（定理 A2.7），由于 $E$ 关于 $\mathbf{p}$ 是可微的、一阶齐次的：

$$ E(\mathbf{p},u)=\frac{\partial E(\mathbf{p},u)}{\partial\mathbf{p}}\cdot\mathbf{p}\quad\forall\,\mathbf{p}\gg0 \tag{P.5} $$

其中，我们用 $\partial E(\mathbf{p},u)/\partial\mathbf{p}\equiv\left(\partial E(\mathbf{p},u)/\partial p_1,\cdots,\partial E(\mathbf{p},u)/\partial p_n\right)$ 来表示 $E$ 对价格的偏导数向量。此外，由于 $E(\mathbf{p},u)$ 关于 $\mathbf{p}$ 是凹的，定理 A2.4 告诉我们，对于所有的 $\mathbf{p}\gg0$，有：

$$ E(\mathbf{p},u^0)\le E(\mathbf{p}^0,u^0)+\frac{\partial E(\mathbf{p}^0,u^0)}{\partial\mathbf{p}}\cdot(\mathbf{p}-\mathbf{p}^0) \tag{P.6} $$

估计 $(\mathbf{p}^0,u^0)$ 处（P.5）的值，然后将它和（P.6）结合在一起，有：

$$ E(\mathbf{p},u^0)\le\left(\partial E(\mathbf{p}^0,u^0)/\partial\mathbf{p}\right)\cdot\mathbf{p}\quad\forall\,\mathbf{p}\gg0 \tag{P.7} $$

令 $\mathbf{x}^0=\partial E(\mathbf{p}^0,u^0)/\partial\mathbf{p}$，注意，由于 $E$ 关于 $\mathbf{p}$ 是递增的，所以 $\mathbf{x}^0\in\mathbb{R}^n_+$，我们可将（P.7）整理为：

$$ \mathbf{p}\cdot\mathbf{x}^0\ge E(\mathbf{p},u^0)\quad\forall\,\mathbf{p}\gg0 \tag{P.8} $$

这样的话，根据 $u(\cdot)$ 的定义，必有 $u(\mathbf{x}^0)\ge u^0$；此外，计算（P.5）在 $(\mathbf{p}^0,u^0)$ 处的值，得到 $E(\mathbf{p}^0,u^0)=\mathbf{p}^0\cdot\mathbf{x}^0$。因此，对于选择 $\mathbf{x}^0$，我们构建了（P.4），并且证明：

$$ E(\mathbf{p}^0,u^0)=\min_{\mathbf{x}\in\mathbb{R}^n_+}\mathbf{p}^0\cdot\mathbf{x}^0\quad\text{s.t.}\quad u(\mathbf{x})\ge u^0 $$

由于 $\mathbf{p}^0\gg0$ 且 $u^0\ge0$ 不受限制，我们就证明了 $E(\mathbf{p},u)$ 正好是 $\mathbb{R}^n_{++}\times\mathbb{R}_+$ 上 $u(\mathbf{x})$ 的支出函数。

**■**

前两个定理告诉我们，在任何时候，只要我们写出的价格和收入的函数满足了定理 1.7 的 7 条性质，它就是一个合格的支出函数，并求属于某些满足一般公理的偏好。我们可以令函数对商品价格求微分从而得到相关的希克斯需求系统。如果背后的偏好是连续且严格递增的，对 $u$ 求反（逆）函数，就会得到间接效用函数，然后再用罗伊等式推导出马歇尔需求系统。我们一直认为这个需求系统具备了效用最大化所要求的全部性质，因此，出于理论的目的，你可以在下列方案中选择：从直接效用函数出发，通过求解一个特定的优化问题，推导出希克斯需求和马歇尔需求；或者从支出函数出发，经过一个更简单的相反路线和微分，得到消费者的需求系统。

### 2.1.2　凸性和单调性

回忆一下，在介绍过偏好的凸性公理之后，我们断言，“不管有没有这个公理，理论的预测内容是一样的”，现在到了检验这个论断并考察凸性假设意义的时候了。

为了眼下的讨论，我们只假设 $u(\mathbf{x})$ 是连续的，从而它不必是递增的，也不必是拟凹的。

令 $e(\mathbf{p},u)$ 是由 $u(\mathbf{x})$ 推导出的支出函数，如你所知，$u(\mathbf{x})$ 函数的连续性确保了 $e(\mathbf{p},u)$ 被明确界定，此外，它也是连续的。

接下来，找出一个效用函数 $w(\mathbf{x})$，它是我们按惯用的方式从 $e(\cdot)$ 中得到的，即：

$$ w(\mathbf{x})\equiv\max\{u\ge0\mid\mathbf{p}\cdot\mathbf{x}\ge e(\mathbf{p},u)\ \ \forall\,\mathbf{p}\gg0\} $$

回忆一下定理 2.1 的证明，我们知道 $w(\mathbf{x})$ 是递增和拟凹的，因此，无论 $u(\mathbf{x})$ 是否拟凹或递增，$w(\mathbf{x})$ 都具备这两个性质。$u(\mathbf{x})$ 和 $w(\mathbf{x})$ 显然不必相同，他们之间到底有什么关系呢？

根据 $e(\cdot)$ 的定义，我们有 $e(\mathbf{p},u(\mathbf{x}))\le\mathbf{p}\cdot\mathbf{x}\ \forall\,\mathbf{p}\gg0$，于是，对所有的 $\mathbf{x}\in\mathbb{R}^n_+$ 来说，很明显，$w(\mathbf{x})\ge u(\mathbf{x})$。现在我们根据 $w(\mathbf{x})$ 的定义推导出想要的那个不等式。

对任意的 $u\ge0$ 而言，$u(\mathbf{x})$ 在 $u$ 水平的上优集（比如，$S(u)$）被包含在 $w(\mathbf{x})$ 在 $u$ 水平的上优集（比如，$T(u)$）中，而且由于 $w(\mathbf{x})$ 是拟凹的，故而 $T(u)$ 凸的。

现在来看一下图 2—2。如果 $u(\mathbf{x})$ 恰好是递增和拟凹的，$S(u)$ 的边界就是图 2—2（a）中斜率为负的凸的无差异曲线 $u(\mathbf{x})=u$，需要注意的是，边界上的每一点都是在某一价格向量 $\mathbf{p}\gg0$ 时获得效用 $u$ 的支出最小化组合。因此，如果 $u(\mathbf{x}^0)=u$，那么对某个 $\mathbf{p}^0\gg0$，有 $e(\mathbf{p}^0,u)\le\mathbf{p}^0\cdot\mathbf{x}^0$。不过，鉴于 $e(\cdot)$ 关于 $u$ 是严格递增的，这意味着 $w(\mathbf{x}^0)\le u=u(\mathbf{x}^0)$。有鉴于 $w(\mathbf{x}^0)\ge u(\mathbf{x}^0)$ 始终成立，于是必有 $w(\mathbf{x}^0)=u(\mathbf{x}^0)$。由于 $u$ 是任意选取的，这表明对所有的 $\mathbf{x}$，都有 $w(\mathbf{x})=u(\mathbf{x})$。不过，从定理 2.1 和定理 2.2 来看，再考虑到（假设）$u(\mathbf{x})$ 拟凹和递增的性质，得出这个结论就没什么可奇怪的了。

图 2—2（b）中的图形很有意思，这里的 $u(\mathbf{x})$ 既不递增，也不拟凹，但 $S(u)$ 的边界没变，还是无差异曲线 $u(\mathbf{x})=u$。

需要注意的是，无论价格向量是怎样的，无差异曲线上的某些点从未使获得效用 $u$ 的支出最小化。图 2—2（c）中粗线的部分表明，此处的组合在某个正价格向量下实现了支出的最小化。对那些位于粗线部分的 $\mathbf{x}$ 中的某些组合来说，和以前一样，仍然有 $w(\mathbf{x})=u(\mathbf{x})=u$，但由于 $w(\mathbf{x})$ 拟凹且递增，$w(\mathbf{x})=u$ 这条无差异曲线必定如图 2—2（d）所画的那样。因此，只有要求 $w(\mathbf{x})$ 严格递增和拟凹时，它才会不同于 $u(\mathbf{x})$。

给定无差异曲线之间的关系，如果某一商品组合能够在 $\mathbf{p}\cdot\mathbf{x}\le y$ 的约束下最大化 $u(\mathbf{x})$，它也自然能够在 $\mathbf{p}\cdot\mathbf{x}\le y$ 下最大化 $w(\mathbf{x})$（注意，逆命题并不成立）。因此，由一个非递增、非拟凹的效用函数（比如 $u(\mathbf{x})$）所生成的任何一种可观测的需求行为，也同样可由一个递增且拟凹的效用函数（比如 $w(\mathbf{x})$）所生成。也正是从这个意义上讲，有关偏好的单调性和凸性的假设对我们的消费者需求理论才没有可观测的含义。[1]

> **[注 1]**　在结束本节之前，我们将指出在单调性结论方面需要注意的一个地方。需求行为由前面第二种情况中 $u(\mathbf{x})$ 所生成的事实是由递增函数 $w(\mathbf{x})$ 取决于消费者只面临非负价格的假设来体现的。例如，在两种商品的情形下，如果有一种商品的价格（比如 $p_2$）为负，那么我们将处于图 2—2（e）所描述的状况。这里 $\mathbf{x}^*$ 对效用函数 $u(\mathbf{x})$ 是最优的，但对递增函数 $w(\mathbf{x})$ 并不是最优的，因此，如果价格可以为负，没有可观测的结果，单调性并不成立。

![图 2—2　支出与效用之间的对偶](../images/chapter02/fig2-2-expenditure-utility-duality.png)

*图 2—2　支出与效用之间的对偶*

### 2.1.3　间接效用和消费者偏好

我们已经看到，对偶关系能让我们的分析从支出函数过渡到直接效用函数。鉴于支出函数和间接效用函数关系密切（比如，它们彼此之间互逆），毫不奇怪，我们可以从间接效用函数开始分析，最终回到潜在的直接效用函数那里。这一节将概括出直接效用函数和间接效用函数之间的对偶关系。

假设 $u(\mathbf{x})$ 是由间接效用函数 $v(\mathbf{p},y)$ 生成的，根据定义，对每一个 $\mathbf{x}\in\mathbb{R}^n_+$ 以及 $\mathbf{p}\gg0$，都有 $v(\mathbf{p},\mathbf{p}\cdot\mathbf{x})\ge u(\mathbf{x})$。另外，典型地，存在某个价格向量，使得该不等式取等式形式。于是，显然有：

$$ u(\mathbf{x})=\min_{\mathbf{p}\in\mathbb{R}^n_{++}}v(\mathbf{p},\mathbf{p}\cdot\mathbf{x}) \tag{2.2} $$

因此，（2.2）为我们提供了一种由间接效用函数生成的信息倒推出效用函数 $u(\mathbf{x})$ 的方法，下面的定理说的就是这个结论，尽管假设不是最弱的。

**定理 2.3　直接效用和间接效用之间的对偶**

假设 $u(\mathbf{x})$ 是拟凹的，它在 $\mathbb{R}^n_{++}$ 上是可微且偏导数严格为正，则对所有的 $\mathbf{x}\in\mathbb{R}^n_{++}$ 而言，由 $u(\mathbf{x})$ 所生成的间接效用函数 $v(\mathbf{p},\mathbf{p}\cdot\mathbf{x})$ 在 $\mathbb{R}^n_{++}$ 上得到了一个关于 $\mathbf{p}$ 的最小值，并且：

$$ u(\mathbf{x})=\min_{\mathbf{p}\in\mathbb{R}^n_{++}}v(\mathbf{p},\mathbf{p}\cdot\mathbf{x}) \tag{T.1} $$

**证明**：根据之前有关定理 2.3 的讨论，（T.1）的左侧永远不会大于右侧，因此，对每个 $\mathbf{x}\gg0$ 来说，足以证明存在某个 $\mathbf{p}\gg0$，使得

$$ u(\mathbf{x})=v(\mathbf{p},\mathbf{p}\cdot\mathbf{x}) \tag{P.1} $$

考虑 $\mathbf{x}^0\gg0$，并令 $\mathbf{p}^0=\nabla u(\mathbf{x}^0)$，那么根据假设，有 $\mathbf{p}^0\gg0$；此外，令 $\lambda^0=1$，$y^0=\mathbf{p}^0\cdot\mathbf{x}^0$，有：

$$ \frac{\partial u(\mathbf{x}^0)}{\partial x_i}-\lambda^0p^0_i=0\quad i=1,\cdots,n \tag{P.2} $$

以及

$$ \mathbf{p}^0\cdot\mathbf{x}^0=y^0 \tag{P.3} $$

于是，$(\mathbf{x}^0,\lambda^0)$ 满足消费者最大化问题（$\max u(\mathbf{x})$ s.t. $\mathbf{p}^0\cdot\mathbf{x}=y^0$）的一阶条件，而且根据定理 1.4，由于 $u(\mathbf{x})$ 是拟凹的，这些条件足以保证 $\mathbf{x}^0$ 是在 $\mathbf{p}=\mathbf{p}^0$ 以及 $y=y^0$ 时消费者问题的解。因而 $u(\mathbf{x}^0)=v(\mathbf{p}^0,y^0)=v(\mathbf{p}^0,\mathbf{p}^0\cdot\mathbf{x}^0)$，所以，对于 $(\mathbf{p}^0,\mathbf{x}^0)$，（P.1）成立。不过，由于 $\mathbf{x}^0$ 任意取值，因此，就每一个 $\mathbf{x}\gg0$ 而言，（P.1）仅对某些 $\mathbf{p}\gg0$ 才成立。

**■**

和支出函数的情况相同，我们可以用（T.1）来证明，如果函数 $v(\mathbf{p},y)$ 具备了定理 1.6 所描述的间接效用函数的全部性质，那么它实际上就是一个间接效用函数。这里不给出证明的过程，有兴趣的读者可以参考 Diewert（1974）的文章。

最后，我们发现可以把（T.1）写成另一种形式，这样用起来有时会更加方便。因为 $v(\mathbf{p},y)$ 关于 $(\mathbf{p},y)$ 是零阶齐次的，只要 $\mathbf{p}\cdot\mathbf{x}>0$，就有 $v(\mathbf{p},\mathbf{p}\cdot\mathbf{x})=v(\mathbf{p}/(\mathbf{p}\cdot\mathbf{x}),1)$。因此，如果对于 $\mathbf{p}\in\mathbb{R}^n_{++}$，$\mathbf{x}\gg0$ 和 $\mathbf{p}^*\gg0$ 使 $v(\mathbf{p},\mathbf{p}\cdot\mathbf{x})$ 取最小值，那么对于 $\tilde{\mathbf{p}}\in\mathbb{R}^n_{++}$ 而言，$\hat{\mathbf{p}}\equiv\mathbf{p}^*/(\mathbf{p}^*\cdot\mathbf{x})\gg0$ 就会使 $v(\hat{\mathbf{p}},1)$ 取最小值，使得 $\hat{\mathbf{p}}\cdot\mathbf{x}=1$；加之 $v(\mathbf{p}^*,\mathbf{p}^*\cdot\mathbf{x})=v(\hat{\mathbf{p}},1)$，因此，（T.1）可以写成：

$$ u(\mathbf{x})=\min_{\mathbf{p}\in\mathbb{R}^n_{++}}v(\mathbf{p},1)\quad\text{s.t.}\quad \mathbf{p}\cdot\mathbf{x}=1 \tag{T.1'} $$

在用 $v(\mathbf{p},y)$ 推导 $u(\mathbf{x})$ 的时候，使用（T.1）还是（T.1′）无关紧要，哪个方便就用哪个。（T.1）的缺点在于解的多重性：由于 $v$ 是齐次函数，如果 $\mathbf{p}^*$ 是（T.1）的解，那么对于所有的 $t>0$，$t\mathbf{p}^*$ 也是它的解；这样的话，比如，我们就不能像下面那样使用定理 A2.22（包络定理），正是由于这个原因，（T.1′）要更胜一筹。

**■**

**例题 2.1**　现在我们用一个具体的例子来推导出间接效用函数。假设 $v(\mathbf{p},y)=y(p_1^r+p_2^r)^{-1/r}$，根据例题 1.2 的最后一部分，我们知道该函数具备了一个间接效用函数所必需的全部性质，我们将利用（T.1′）推导出 $u(\mathbf{x})$。令 $y=1$，有 $v(\mathbf{p},1)=(p_1^r+p_2^r)^{-1/r}$，因此，间接效用函数将是一个最小值函数：

$$ v(x_1,x_2)=\min_{p_1,p_2}(p_1^r+p_2^r)^{-1/r}\quad\text{s.t.}\quad p_1x_1+p_2x_2=1 $$

首先，求解该最小化问题，然后给出目标函数在解点的值以便形成最小值函数。拉格朗日函数的一阶条件要求 $p_1^*$，$p_2^*$ 满足：

$$ -\big((p_1^*)^r+(p_2^*)^r\big)^{(-1/r)-1}(p_1^*)^{r-1}-\lambda^*x_1=0 \tag{E.1} $$

$$ -\big((p_1^*)^r+(p_2^*)^r\big)^{(-1/r)-1}(p_2^*)^{r-1}-\lambda^*x_2=0 \tag{E.2} $$

$$ 1-p_1^*x_1-p_2^*x_2=0 \tag{E.3} $$

由（E.1）和（E.2）消除 $\lambda^*$ 得

$$ p_1^*=p_2^*\left(\frac{x_1}{x_2}\right)^{1/(r-1)} \tag{E.4} $$

将（E.4）代入（E.3）之后再使用（E.4），经过简单的运算，得到的解为：

$$ p_1^*=\frac{x_1^{1/(r-1)}}{x_1^{r/(r-1)}+x_2^{r/(r-1)}} \tag{E.5} $$

$$ p_2^*=\frac{x_2^{1/(r-1)}}{x_1^{r/(r-1)}+x_2^{r/(r-1)}} \tag{E.6} $$

将其代入目标函数中，得到 $u(x_1,x_2)$，有：

$$ \begin{aligned} u(x_1,x_2)&=\left[\frac{x_1^{r/(r-1)}+x_2^{r/(r-1)}}{\left(x_1^{r/(r-1)}+x_2^{r/(r-1)}\right)^{r}}\right]^{-1/r}\\ &=\left[\left(x_1^{r/(r-1)}+x_2^{r/(r-1)}\right)^{1-r}\right]^{-1/r}\\ &=\left(x_1^{r/(r-1)}+x_2^{r/(r-1)}\right)^{(r-1)/r} \end{aligned} $$

定义 $\rho\equiv r/(r-1)$，得：

$$ u(x_1,x_2)=(x_1^\rho+x_2^\rho)^{1/\rho} \tag{E.7} $$

这是（也应该是）我们在例题 1.2 中一开始使用的 CES 直接效用函数。  □

上面得到的对偶性结论是消费者的反需求函数。在这一章用到的普通形式的马歇尔需求函数中，我们始终将需求量表示为价格和收入的函数，可有些时候，需求函数的逆形式用起来更得心应手。现在，我们就把商品 $i$ 的需求量表示为该商品和其他全部商品数量的函数，写成 $p_i=p_i(\mathbf{x})$。如下面的定理所说的那样（假设函数是可微的），对偶理论为我们推导反需求函数系统（或方程组）提供了一个捷径。

**定理 2.4　（Hotelling，Wold）对偶和反需求函数方程组**

令 $u(\mathbf{x})$ 是消费者的直接效用函数，则商品 $i$ 在收入 $y=1$ 时的反需求函数为：

$$ p_i(\mathbf{x})=\frac{\partial u(\mathbf{x})/\partial x_i}{\sum_{j=1}^{n}x_j\left(\partial u(\mathbf{x})/\partial x_j\right)} $$

**证明**：根据 $\mathbf{p}(\mathbf{x})$ 的定义，对所有的 $\mathbf{x}$，有 $u(\mathbf{x})=v(\mathbf{p}(\mathbf{x}),1)$ 以及 $[\mathbf{p}(\mathbf{x})]\cdot\mathbf{x}=1$，因此，基于上面的定理 2.3 以及规范化的需要，有：

$$ u(\mathbf{x})=v(\mathbf{p}(\mathbf{x}),1)=\min_{\mathbf{p}\in\mathbb{R}^n_{++}}v(\mathbf{p},1)\quad\text{s.t.}\quad \mathbf{p}\cdot\mathbf{x}=1 \tag{P.1} $$

现在考虑（P.1）中最小化问题的拉格朗日函数，

$$ \mathcal{L}(\mathbf{p},\lambda)=v(\mathbf{p},1)-\lambda(1-\mathbf{p}\cdot\mathbf{x}) $$

利用包络定理，有：

$$ \frac{\partial u(\mathbf{x})}{\partial x_i}=\frac{\partial\mathcal{L}(\mathbf{p}^*,\lambda^*)}{\partial x_i}=\lambda^*p_i^*,\quad i=1,\cdots,n \tag{P.2} $$

其中，$\mathbf{p}^*=\mathbf{p}(\mathbf{x})$，$\lambda^*$ 是拉格朗日乘子的最优值。设 $\partial u(\mathbf{x})/\partial x_i>0$，有 $\lambda^*>0$。

将（P.2）乘以 $x_i$ 并加总，得：

$$ \begin{aligned} \sum_{i=1}^{n}x_i\frac{\partial u(\mathbf{x})}{\partial x_i}&=\lambda^*\sum_{i=1}^{n}p_i^*x_i\\ &=\lambda^*\sum_{i=1}^{n}p_i(\mathbf{x})x_i\\ &=\lambda^* \end{aligned} \tag{P.3} $$

因为 $[\mathbf{p}(\mathbf{x})]\cdot\mathbf{x}=1$，结合（P.2）、（P.3）以及之前的 $p_i^*=p_i(\mathbf{x})$，就能得到要证明的结果。

**■**

**例题 2.2**　再考虑一下 CES 效用函数的情况。如果 $u(x_1,x_2)=(x_1^\rho+x_2^\rho)^{1/\rho}$，那么，

$$ \frac{\partial u(\mathbf{x})}{\partial x_j}=(x_1^\rho+x_2^\rho)^{(1/\rho)-1}x_j^{\rho-1} $$

两端乘以 $x_j$ 后加总（$j=1,2$）会形成要求的比率，利用定理 2.4 得到收入 $y=1$ 时的反需求函数方程组：

$$ p_1=x_1^{\rho-1}(x_1^\rho+x_2^\rho)^{-1} $$

$$ p_2=x_2^{\rho-1}(x_1^\rho+x_2^\rho)^{-1} $$

需要注意的是，当我们用 $r\equiv\rho/(\rho-1)$ 进行替换之后，它们恰好是例题 2.1 中的一阶条件（E.5）和（E.6）的解。这不是巧合，一般来说，消费者效用最大化问题的解是关于价格的马歇尔需求函数，其对偶问题（标准的间接效用最大化问题）的解是关于数量的反需求函数。  □

## 2.2　可积性

第 1 章已经证明了，效用最大化的消费者的需求函数必须满足：零阶齐次、预算平衡性、对称性、半负定、古诺加总和恩格尔加总。可实际上在这些条件中，有的略显多余。特别是，我们知道，根据定理 1.17 的预算平衡性就能得出两个加总的结论，其中有一个就多余了。在剩下的四个条件中，预算平衡性、对称性和半负定的确各自独立，零阶齐次也可以由其他条件得出。正如下面这个定理所说的那样，预算平衡性和对称性实际上就意味着齐次性。

**定理 2.5　预算平衡性和对称性意味着齐次性**

如果 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性，并且它的斯勒茨基矩阵是对称的，则该函数关于 $\mathbf{p}$，$y$ 是零阶齐次的。

**证明**：先回忆一下定理 1.17 的证明，当预算的平衡性得到满足时，我们可以将预算等式对价格和收入求微分，于是对每个 $i=1,\cdots,n$，有：

$$ \sum_{j=1}^{n}p_j\frac{\partial x_i(\mathbf{p},y)}{\partial p_j}=-x_i(\mathbf{p},y) \tag{P.1} $$

以及

$$ \sum_{j=1}^{n}p_j\frac{\partial x_i(\mathbf{p},y)}{\partial y}=1 \tag{P.2} $$

固定 $\mathbf{p}$，$y$，然后对所有的 $t>0$，令 $f_i(t)=x_i(t\mathbf{p},ty)$。我们必须证明 $f_i(t)$ 关于 $t$ 不变，或者对所有的 $t>0$ 有 $f'_i(t)=0$。

将 $f_i$ 对 $t$ 求微分，得：

$$ f'_i(t)=\sum_{j=1}^{n}\frac{\partial x_i(t\mathbf{p},ty)}{\partial p_j}+\frac{\partial x_i(t\mathbf{p},ty)}{\partial y}y \tag{P.3} $$

现在，根据预算平衡性，$t\mathbf{p}\cdot\mathbf{x}(t\mathbf{p},ty)=ty$，所以两边同时除以 $t>0$，有：

$$ y=\sum_{j=1}^{n}p_jx_j(t\mathbf{p},ty) \tag{P.4} $$

将（P.4）中的 $y$ 代入（P.3）然后整理，得：

$$ f'_i(t)=\sum_{j=1}^{n}p_j\left[\frac{\partial x_i(t\mathbf{p},ty)}{\partial p_j}+\frac{\partial x_i(t\mathbf{p},ty)}{\partial y}x_j(t\mathbf{p},ty)\right] $$

中括号里的部分是斯勒茨基矩阵的第 $ij$ 项，根据假设，它是对称的。这样的话，即便将括号中的 $i$、$j$ 交换，等式仍然成立。因此，

$$ \begin{aligned} f'_i(t)&=\sum_{j=1}^{n}p_j\left[\frac{\partial x_i(t\mathbf{p},ty)}{\partial p_i}+\frac{\partial x_i(t\mathbf{p},ty)}{\partial y}x_i(t\mathbf{p},ty)\right]\\ &=\left[\sum_{j=1}^{n}p_j\frac{\partial x_i(t\mathbf{p},ty)}{\partial p_i}\right]+x_i(t\mathbf{p},ty)\left[\sum_{j=1}^{n}p_j\frac{\partial x_i(t\mathbf{p},ty)}{\partial y}\right]\\ &=\frac{1}{t}\left[\sum_{j=1}^{n}tp_j\frac{\partial x_i(t\mathbf{p},ty)}{\partial p_i}\right]+x_i(t\mathbf{p},ty)\frac{1}{t}\left[\sum_{j=1}^{n}tp_j\frac{\partial x_i(t\mathbf{p},ty)}{\partial y}\right]\\ &=\frac{1}{t}\left[-x_i(t\mathbf{p},ty)\right]+x_i(t\mathbf{p},ty)\frac{1}{t}\left[1\right]\\ &=0 \end{aligned} $$

这里倒数第二个等式源于（P.1）和（P.2）并在 $(t\mathbf{p},ty)$ 处取值。

因此，如果 $\mathbf{x}(\mathbf{p},y)$ 是一个效用最大化的需求方程组，我们就可以将目前发现的可观察行为的含义概括为：

- 预算平衡性：$\mathbf{p}\cdot\mathbf{x}(\mathbf{p},y)=y$；
- 半负定：伴随的斯勒茨基矩阵 $\mathbf{s}(\mathbf{p},y)$ 必为半负定；
- 对称性：$\mathbf{s}(\mathbf{p},y)$ 必对称。

我们想知道这个总结是否全面，有没有漏掉什么；也就是说，从消费者行为的效用最大化模型中得到的可观察行为的含义就只有这些吗？是否还有我们没发现的其他含义？没有了！我们可以证明这个总结确实是完备的——根据效用最大化的消费者理论，为需求行为施加的约束就只有这些。

可是，怎么证明这个结论呢？求解的方法精妙无比，可以追溯到 Antonelli（1886），其思想是：假设我们已经有了一个关于价格和收入的向量值函数，而且我们也知道如何去构建一个效用函数——该函数恰好生成了一个同其需求函数一样的函数。于是，初始的函数显然一定会与我们的效用最大化的消费者理论一致，因为它实际上就是一个需求函数，隶属于拥有我们构建的效用函数的那个消费者。Antonelli 意识到，如果我们在分析之初所用的关于价格和收入的向量值函数正好满足上述三个条件，实际上就一定会存在一个效用函数，它生成了这个值函数并将它作为自己的需求函数。由需求函数倒推出消费者效用函数的问题被称为可积性问题（integrability problem）。

其含义再明显不过了，根据 Antonelli 的洞见，如果一个关于价格和收入的函数满足上述三个条件，那么它必定是某个效用最大化的消费者的需求函数。我们已经知道，仅当一个价格和收入的函数满足同样条件的时候，它才是某个效用最大化的消费者的需求函数。结合两者，一定会得出如下结论：（仅仅）这三个条件，就能为我们的消费者行为理论提供一个完备且确定的检验。也就是说，当且仅当需求行为满足预算平衡性、半负定以及对称性的时候，需求行为和效用最大化理论是一致的。结论如此之强，确保了如下命题的成立。

**定理 2.6　可积性定理**

当且仅当一个连续可微函数 $\mathbf{x}:\mathbb{R}^n_{++}\to\mathbb{R}^n_+$ 满足预算平衡性、对称性以及半负定时，则它是由某个递增、拟凹的效用函数（效用函数是连续、严格递增和严格拟凹的）所生成的需求函数。

我们现在大致介绍一下 Antonelli 研究的证明，但使用的是由 Hurwicz and Uzawa（1971）发展的现代方法，他们的证明套路是对对偶理论功能的完美诠释。

**证明**：（简要说明）我们已经证明了“仅当”的部分，这对证明命题的“当”的部分来说足够了。假设某个函数 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性、对称性和半负定，我们必须证明存在这样一个效用函数，它可以生成 $\mathbf{x}(\cdot)$ 并将其作为自身的需求函数。

考虑任意一个支出函数 $e(\mathbf{p},u)$，它由某个递增的效用函数 $u(\mathbf{x})$ 生成，再假设这个 $u(\mathbf{x})$ 生成了马歇尔需求函数 $\mathbf{x}^m(\mathbf{p},y)$。到目前为，$\mathbf{x}(\cdot)$ 和 $e(\cdot)$，$\mathbf{x}(\cdot)$ 和 $u(\cdot)$ 以及 $\mathbf{x}(\cdot)$ 和 $\mathbf{x}^m(\cdot)$ 之间不必存在任何关系。

但是仅仅出于论证的需要，假设 $x(\cdot)$ 和 $e(\cdot)$ 之间有如下关系：

$$ \frac{\partial e(\mathbf{p},u)}{\partial p_i}=x_i(\mathbf{p},e(\mathbf{p},u)),\quad\forall\,(\mathbf{p},u),\ i=1,\cdots,n \tag{P.1} $$

这样，我们可以就 $\mathbf{x}(\mathbf{p},y)$ 同 $e(\mathbf{p},u)$ 推导出的效用函数 $u(\mathbf{x})$ 之间的关系说点什么吗？实际情况是，可以！如果（P.1）成立，则 $\mathbf{x}(\mathbf{p},y)$ 就是由效用函数 $u(\mathbf{x})$ 生成的需求函数，即 $\mathbf{x}(\mathbf{p},y)=\mathbf{x}^m(\mathbf{p},y)$。

我们现在简单介绍一下其中的原因。注意，如果谢泼德引理适用的话，（P.1）的左侧将等于 $\mathbf{x}^h(\mathbf{p},y)$，所以（P.1）意味着

$$ \mathbf{x}^h(\mathbf{p},u)=\mathbf{x}(\mathbf{p},e(\mathbf{p},u))\quad\forall\,(\mathbf{p},u) \tag{P.2} $$

此外，如果定理 1.9 也适用，希克斯需求函数和马歇尔需求函数将有如下关系：

$$ \mathbf{x}^h(\mathbf{p},u)=\mathbf{x}^m(\mathbf{p},e(\mathbf{p},u))\quad\forall\,(\mathbf{p},u) \tag{P.3} $$

将（P.2）和（P.3）结合在一起，有：

$$ \mathbf{x}(\mathbf{p},e(\mathbf{p},u))=\mathbf{x}^m(\mathbf{p},e(\mathbf{p},u))\quad\forall\,(\mathbf{p},u) \tag{P.4} $$

我们回想一下，$e(\mathbf{p},u)$ 作为一个支出函数，它假设对每一个固定的 $\mathbf{p}$ 来说，随着 $u$ 在定义域内不断变化，它都会取一个非负的数值随之而变。因此，（P.4）等价于：

$$ \mathbf{x}(\mathbf{p},y)=\mathbf{x}^m(\mathbf{p},y)\quad\forall\,(\mathbf{p},y) $$

这正是我们想要的结果（尽管实际上我们既没用谢泼德引理，也没用定理 1.9，但仍然可以得到前面的结论）。

因此，如果函数 $\mathbf{x}(\mathbf{p},y)$ 与某一个支出函数的关系如（P.1）所示，则 $\mathbf{x}(\mathbf{p},y)$ 就是由某个递增、拟凹的效用函数所生成的需求函数（例如，根据定理 2.1，效用函数生成了支出函数）。于是，我们的任务就简化为对支出函数存在 $e(\mathbf{p},u)$ 的证明，它同 $\mathbf{x}(\mathbf{p},y)$ 的关系如同（P.1）。

眼下，想找到一个使（P.1）成立的支出函数绝非易事。实际上，在一些数学类的文献中，（P.1）被称为一个偏微分方程组（partial differential equations）。尽管这个方程组时常难以求解，但有一个重要的结论能准确地告诉我们方程组何时有解，并且就我们的目的而言，有这个存在性就足够了。

不过，在介绍这个结论之前，还要注意的是，如果（P.1）有一个解 $e(\mathbf{p},u)$，那么将两侧对 $p_j$ 求微分，得：

$$ \frac{\partial^2 e(\mathbf{p},u)}{\partial p_j\partial p_i}=\frac{\partial x_i(\mathbf{p},e(\mathbf{p},u))}{\partial p_j}+\frac{\partial e(\mathbf{p},u)}{\partial p_j}\frac{\partial x_i(\mathbf{p},e(\mathbf{p},u))}{\partial y} $$

根据谢泼德引理，利用（P.2）并令 $y=e(\mathbf{p},u)$，上式可以写成：

$$ \frac{\partial^2 e(\mathbf{p},u)}{\partial p_j\partial p_i}=\frac{\partial x_i(\mathbf{p},y)}{\partial p_j}+x_j(\mathbf{p},y)\frac{\partial x_i(\mathbf{p},y)}{\partial y} \tag{P.5} $$

根据杨格定理，（P.5）左侧的部分关于 $i$，$j$ 是对称的，这意味着右侧关于 $i$，$j$ 也必然是对称的，而后一种对称是（P.1）有解的必要条件。

显然，我们还可以证明该条件也是解存在的充分条件。根据 **Frobenius 定理**（Frobenius's theorem），当且仅当（P.5）的右侧关于 $i$，$j$ 对称的时候，（P.1）的解才存在。仔细观察一下（P.5）的右侧，它是 $\mathbf{x}(\mathbf{p},y)$ 的斯勒茨基伴随矩阵的第 $ij$ 项，由于该矩阵是对称的，所以满足（P.1）的函数 $e(\mathbf{p},u)$ 一定存在。

该函数是一个真正的支出函数吗？Frobenius 定理没法回答这个问题，不过根据定理 2.2，如果它具备了定理 1.7 列出的支出函数的全部性质，那么它就是一个支出函数。我们现在就来验证每条性质。

首先，我们注意到，由于 $e(\mathbf{p},u)$ 满足（P.1）而 $\mathbf{x}(\mathbf{p},y)$ 非负，所以 $e(\mathbf{p},u)$ 关于 $\mathbf{p}$ 递增且满足谢泼德引理；此外，$e(\mathbf{p},u)$ 关于 $(\mathbf{p},u)$ 是连续的，关于 $u\in\mathbb{R}_+$ 严格递增以及无界的，而且当 $u=0$ 时，$e(\cdot,u)=0$。练习题 2.4 要求读者证明：由于满足了（P.1）和预算平衡性，$e(\cdot)$ 关于 $\mathbf{p}$ 一定是一阶齐次的。因此，支出函数剩下唯一必须要具备的性质就是关于 $\mathbf{p}$ 是凹的。

根据定理 A2.4，当且仅当 $e(\cdot)$ 的海塞矩阵关于 $\mathbf{p}$ 是半负定的时候，它关于 $\mathbf{p}$ 才是凹的。不过，根据（P.5），当且仅当 $\mathbf{x}(\mathbf{p},y)$ 的斯勒茨基伴随矩阵是半负定的时候（根据假设，的确如此），上述命题才能成立。

我们已得到的全部结论是：当且仅当 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性、对称性以及半负定时，（P.1）的解 $e(\cdot)$ 存在。这恰好是我们要证明的！

**■**

尽管我们已经强调了该结论对理论本身的重要性，但其应用价值也不容忽视。例如，假设一个人想基于有限的数据估计消费者的需求函数，而且它还希望施加一个约束条件——需求函数是通过效用函数（最大化）生成的，那么只要一个函数满足了预算平衡性、对称性和半负定这几条性质即可成为一个需求函数，至于具体形式反倒无关紧要。正如现在我们知道的那样，任何这类需求函数都一定是由效用生成的。

为了让读者了解从支出函数倒推出需求函数的实际过程，下面考虑一个涉及三种商品的例子。

**例题 2.3**　假设有三种商品，消费者的需求行为可由如下函数表示

$$ x_i(p_1,p_2,p_3,y)=\frac{\alpha_i y}{p_i},\quad i=1,2,3 $$

其中，$\alpha_i>0$，而且 $\alpha_1+\alpha_2+\alpha_3=1$。

显然，该需求矩阵 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性、对称性和半负定，于是，根据定理 2.6，$\mathbf{x}(\mathbf{p},y)$ 一定是由效用函数生成的。

我们想推导出一个满足（在之前的证明中）（P.1）的支出函数。练习题 2.5 要求你更进一步利用定理 2.1 的构造去推导出一个效用函数，我们这里用到的支出函数即由该效用函数生成。得到的这个效用函数会生成一些需求行为，这就是我们分析的起点。

这样的话，我们的一个任务就是找到下面的偏微分方程组的解 $e(p_1,p_2,p_3,u)$：

$$ \frac{\partial e(p_1,p_2,p_3,u)}{\partial p_i}=\frac{\alpha_i e(p_1,p_2,p_3,u)}{p_i},\quad i=1,2,3 $$

首先，我们注意到该式可以写成如下形式：

$$ \frac{\partial\ln\big(e(p_1,p_2,p_3,u)\big)}{\partial p_i}=\frac{\alpha_i}{p_i},\quad i=1,2,3 \tag{E.1} $$

现在告诉你 $f'(x)=a/x$，让你求出 $f(x)$，答案定会脱口而出：$f(x)=a\ln(x)+$ 常数。（E.1）说的正是 $f=\ln(e)$。还需要记住的是，函数对 $p_1$ 求偏导数时，其他变量（$p_2,p_3,u$）都被当成是常数。记住这一点之后，你就很容易发现（E.1）等于

$$ \begin{aligned} \ln\big(e(\mathbf{p},u)\big)&=\alpha_1\ln(p_1)+c_1(p_2,p_3,u)\\ \ln\big(e(\mathbf{p},u)\big)&=\alpha_2\ln(p_2)+c_2(p_1,p_3,u)\\ \ln\big(e(\mathbf{p},u)\big)&=\alpha_3\ln(p_3)+c_3(p_1,p_2,u) \end{aligned} \tag{E.2} $$

其中，$c_i(\cdot)$ 函数可能是放在 $f(x)$ 前面的常数，但我们必须确定它的形式以便使三个方程同时成立。稍加思考，你就会发现（E.2）意味着：

$$ \ln\big(e(\mathbf{p},u)\big)=\alpha_1\ln(p_1)+\alpha_2\ln(p_2)+\alpha_3\ln(p_3)+c(u) $$

其中，$c(u)$ 是 $u$ 的某个函数，上式又意味着：

$$ e(\mathbf{p},u)=c(u)p_1^{\alpha_1}p_2^{\alpha_2}p_3^{\alpha_3} $$

由于必须要确保 $e(\cdot)$ 关于 $u$ 是严格递增的，所以我们可以选择任何一个严格递增的函数作为 $c(u)$，这个问题无关紧要，因为函数蕴涵的需求行为和这种严格递增的形式没什么关系。比如，我们可以选择 $c(u)=u$，这样最终的解为：

$$ e(\mathbf{p},u)=up_1^{\alpha_1}p_2^{\alpha_2}p_3^{\alpha_3} $$

该函数是不是满足初始的偏微分方程组以及它是否具备了支出函数的所有性质，这项工作就留给读者自己完成。  □

## 2.3　显示偏好

迄今为止，我们处理需求理论的方法都是假设消费者的偏好满足某些特定的性质（完备性、传递性、严格单调性），然后在此基础上尝试着推导出市场需求的全部可观察的特性（预算平衡性、对称性、斯勒茨基矩阵半负定性）。因此，我们的分析实际上是始于一些看不见的东西（偏好），然后推导出一些可见的预测（消费者的行为）。

在经典的《经济分析的基础》（Foundations of Economic Analysis）一书中，保罗·萨缪尔森（Paul Samuelson, 1947）提出了另一种方法。为什么我们的分析不能始终从可观察的行为出发呢？萨缪尔森证明，对消费者的可观察选择做一些简单、合理的假设后，一般消费者理论对消费者可观察的市场行为的每种预测实际上也可以由这些假设得到，而不必由那些不可见的偏好推导。

背后的基本思想一目了然：在同样买得起的情况下，如果消费者选择购买某一商品组合而不是其他组合，那他一定是认为该组合显示性地偏好于（revealed preferred）其他组合。从实际的选择来看，消费者传递了关于自身偏好的重要信息。这和之前依靠消费者偏好的若干公理的做法完全不同，我们只要求作出的选择具有一致性，正式一点的表述如下。

**定义 2.1　显示偏好弱公理**

如果对于每一组不同的消费组合 $\mathbf{x}^0$，$\mathbf{x}^1$ 来说，消费者在价格为 $\mathbf{p}^0$ 的时候选择了 $\mathbf{x}^0$，在价格为 $\mathbf{p}^1$ 的时候选择了 $\mathbf{x}^1$，

$$ \mathbf{p}^0\cdot\mathbf{x}^1\le\mathbf{p}^0\cdot\mathbf{x}^0\Rightarrow\mathbf{p}^1\cdot\mathbf{x}^0>\mathbf{p}^1\cdot\mathbf{x}^1 $$

则称消费者的选择行为满足显示偏好弱公理（weak axiom of revealed preference，WARP）。换句话说，如果 $\mathbf{x}^0$ 显示性地偏好于 $\mathbf{x}^1$，而 $\mathbf{x}^1$ 从不显示性地偏好于 $\mathbf{x}^0$ 时，WARP 成立。

为了能更好地理解其中的含义，看一下图 2—3。在这两个图中，消费者都是在价格为 $\mathbf{p}^0$ 的时候选择了 $\mathbf{x}^0$，在价格是 $\mathbf{p}^1$ 的时候选择了 $\mathbf{x}^1$。在图 2—3（a）中，消费者的选择满足 WARP，在买得起 $\mathbf{x}^1$ 的时候选择了 $\mathbf{x}^0$，在选择 $\mathbf{x}^1$ 的时候买不起 $\mathbf{x}^0$；相反，在图 2—3（b）中，消费者在买得起 $\mathbf{x}^1$ 的时候选择了 $\mathbf{x}^0$，但在选择 $\mathbf{x}^1$ 的时候他也买得起 $\mathbf{x}^0$（但没买），所以后者违反了 WARP。

![图 2—3　显示偏好弱公理（WARP）](../images/chapter02/fig2-3-warp.png)

*图 2—3　显示偏好弱公理（WARP）*

现在假设消费者的选择行为满足 WARP，令 $\mathbf{x}(\mathbf{p},y)$ 表示消费者在价格和收入分别为 $\mathbf{p}$，$y$ 时的选择。需要特别留意的是，由于我们没有提到效用或者效用最大化，所以 $\mathbf{x}(\mathbf{p},y)$ 并不是一个需求函数，它仅仅代表了消费者在面临 $\mathbf{p}$，$y$ 时选择的数量。为了让你能清楚地记住这一点，我们把 $\mathbf{x}(\mathbf{p},y)$ 当成一个选择函数。除了 WARP 之外，需要对消费者的选择行为施加的一个新的约束条件是，对于 $\mathbf{p}\gg0$，选择 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性，即 $\mathbf{p}\cdot\mathbf{x}(\mathbf{p},y)=y$。这两个约束条件明显要宽松许多，但背后的意义不可轻视。

WARP 和预算平衡性的第一个结论是，选择函数 $\mathbf{x}(\mathbf{p},y)$ 关于 $(\mathbf{p},y)$ 是零阶齐次的。想了解其中的原因，假设 $\mathbf{x}^0$ 是价格为 $\mathbf{p}^0$ 和收入为 $y^0$ 时的选择，$\mathbf{x}^1$ 是价格为 $\mathbf{p}^1=t\mathbf{p}^0$ 和收入为 $y^1=ty^0$ 且 $t>0$ 时的选择。由于 $y^1=ty^0$，所以当所有的收入用尽时，必有 $\mathbf{p}^1\cdot\mathbf{x}^1=t\mathbf{p}^0\cdot\mathbf{x}^0$。首先，在上式中用 $t\mathbf{p}^0$ 替代 $\mathbf{p}^1$ 再除以 $t$，得：

$$ \mathbf{p}^0\cdot\mathbf{x}^1=\mathbf{p}^0\cdot\mathbf{x}^0 \tag{2.3} $$

然后在同样的式子中用 $\mathbf{p}^1$ 代替 $t\mathbf{p}^0$，得：

$$ \mathbf{p}^1\cdot\mathbf{x}^1=\mathbf{p}^1\cdot\mathbf{x}^0 \tag{2.4} $$

如果（2.3）成立时 $\mathbf{x}^0$ 和 $\mathbf{x}^1$ 为两组不同的消费束，那么 WARP 就意味（2.4）的左侧一定是严格小于右侧的——这就出现了一个矛盾。因此，这些商品不可能不同，而且消费者的选择函数关于价格和收入一定是零次齐次的。

于是，选择函数 $\mathbf{x}(\mathbf{p},y)$ 必定会呈现出需求函数的另一个性质，实际上我们将要证明，$\mathbf{x}(\mathbf{p},y)$ 也必定具有需求函数的其他性质。

练习题 1.45 介绍了斯勒茨基补偿需求的概念，现在让我们来考察一下这种补偿需求对消费者选择行为的影响。抛开练习题不讲，斯勒茨基补偿是相对于某个预先指定好的组合（比如 $\mathbf{x}^0$）而言的，其思想是，在价格任意变动时对消费者进行收入补偿，使其正好可以买得起原来的消费 $\mathbf{x}^0$，然后观察消费者选择的变化（见图 2—4）。于是，在价格为 $\mathbf{p}$ 时，他的收入将是 $\mathbf{p}\cdot\mathbf{x}^0$，进而在其他情况下，他的选择行为由 $\mathbf{x}(\mathbf{p},\mathbf{p}\cdot\mathbf{x}^0)$ 给出。

![图 2—4　收入的斯勒茨基补偿](../images/chapter02/fig2-4-slutsky-compensation.png)

*图 2—4　收入的斯勒茨基补偿*

现在，固定 $\mathbf{p}^0\gg0$，$y^0>0$ 并令 $\mathbf{x}^0=\mathbf{x}(\mathbf{p}^0,y^0)$，如果 $\mathbf{p}^1$ 为其他任意的价格向量且 $\mathbf{x}^1=\mathbf{x}(\mathbf{p}^1,\mathbf{p}^1\cdot\mathbf{x}^0)$，则 WARP 意味着：

$$ \mathbf{p}^0\cdot\mathbf{x}^1\le\mathbf{p}^0\cdot\mathbf{x}^0 \tag{2.5} $$

实际上，如果 $\mathbf{x}^1=\mathbf{x}^0$，（2.5）就会取等式；如果 $\mathbf{x}^1\neq\mathbf{x}^0$，由于 $\mathbf{x}^1$ 是在买得起 $\mathbf{x}^0$ 的情况下的选择（比如在价格为 $\mathbf{p}^1$ 和收入为 $\mathbf{p}^1\cdot\mathbf{x}^0$ 的时候），因此，WARP 意味着只要选择了 $\mathbf{x}^0$，消费者的收入就不足以支付得起 $\mathbf{x}^1$。所以，（2.5）会是一个严格的不等式。

现在，根据预算平衡性，有：

$$ \mathbf{p}^1\cdot\mathbf{x}^0=\mathbf{p}^1\cdot\mathbf{x}(\mathbf{p}^1,\mathbf{p}^1\cdot\mathbf{x}^0) \tag{2.6} $$

用（2.6）减去（2.5）之后的结果意味着对所有的价格 $\mathbf{p}^1$，有：

$$ (\mathbf{p}^1-\mathbf{p}^0)\cdot\mathbf{x}^0\ge(\mathbf{p}^1-\mathbf{p}^0)\cdot\mathbf{x}(\mathbf{p}^1,\mathbf{p}^1\cdot\mathbf{x}^0) \tag{2.7} $$

由于（2.7）对所有的 $\mathbf{p}^1$ 都成立，令 $\mathbf{p}^1=\mathbf{p}^0+t\mathbf{z}$，其中 $t>0$ 和 $\mathbf{z}\in\mathbb{R}^n$ 为任意值，则该式变为：

$$ t\big[\mathbf{z}\cdot\mathbf{x}^0\big]\ge t\big[\mathbf{z}\cdot\mathbf{x}(\mathbf{p}^1,\mathbf{p}^1\cdot\mathbf{x}^0)\big] \tag{2.8} $$

两边同时除以 $t>0$ 得：

$$ \mathbf{z}\cdot\mathbf{x}^0\ge\mathbf{z}\cdot\mathbf{x}(\mathbf{p}^0+t\mathbf{z},(\mathbf{p}^0+t\mathbf{z})\cdot\mathbf{x}^0) \tag{2.9} $$

上式中用到了 $\mathbf{p}^1=\mathbf{p}^0+t\mathbf{z}$ 这一事实。

现在将 $\mathbf{z}$ 固定，我们可以找到一个足够小的 $\bar{t}>0$ 使得对所有的 $t\in[0,\bar{t}]$ 有 $\mathbf{p}^0+t\mathbf{z}\gg0$。注意，当 $t=0$ 时（2.9）将取等式。（2.9）表明了函数 $f:[0,\bar{t}]\to\mathbb{R}$ 是由其右侧部分定义的，例如：

$$ f(t)\equiv\mathbf{z}\cdot\mathbf{x}(\mathbf{p}^0+t\mathbf{z},(\mathbf{p}^0+t\mathbf{z})\cdot\mathbf{x}^0) $$

在 $[0,\bar{t}]$ 上 $t=0$ 的位置取最大值，因此，必有 $f'(0)\le0$。但通过对 $f(t)$ 求导然后在 $t=0$ 取值（假设 $\mathbf{x}(\cdot)$ 可微），有：

$$ f'(0)=\sum_i\sum_j z_i\left[\frac{\partial x_i(\mathbf{p}^0,y^0)}{\partial p_j}+x_j(\mathbf{p}^0,y^0)\frac{\partial x_i(\mathbf{p}^0,y^0)}{\partial y}\right]z_j\le0 \tag{2.10} $$

现在，由于 $\mathbf{z}\in\mathbb{R}^n$ 是任意取的，（2.10）表明矩阵的第 $ij$ 项一定是半负定的：

$$ \frac{\partial x_i(\mathbf{p}^0,y^0)}{\partial p_j}+x_j(\mathbf{p}^0,y^0)\frac{\partial x_i(\mathbf{p}^0,y^0)}{\partial y} \tag{2.11} $$

而这个矩阵恰好是选择函数 $\mathbf{x}(\mathbf{p},y)$ 的斯勒茨基伴随矩阵！

因此，我们已经证明了，如果一个选择函数满足 WARP 和预算平衡性，那么它也必须要满足效用最大化的另外两个性质，即零次齐次和斯勒茨基矩阵的半负定性。

另外，如果我们可以证明选择函数的斯勒茨基矩阵是对称的，则根据可积性的结论，该函数实际上会是一个需求函数，因为我们可以构建一个能生成该需求函数的效用函数。

在对最后一点进行深入探讨之前，有必要指出的是，如果 $\mathbf{x}(\mathbf{p},y)$ 是一个效用生成的需求函数，它就必须满足 WARP。为了了解这一点，假设一个效用最大化的消费者有着严格单调且严格凸的偏好，于是我们知道，在每一个价格集下都有唯一的需求组合，而且这个组合总是能用尽消费者的全部收入（参见练习题 1.16）。于是，我们令 $\mathbf{x}^0$ 是价格为 $\mathbf{p}^0$ 时的效用最大化组合，我们令 $\mathbf{x}^1$ 是价格为 $\mathbf{p}^1$ 时的效用最大化组合，假设 $\mathbf{p}^0\cdot\mathbf{x}^1\le\mathbf{p}^0\cdot\mathbf{x}^0$。由于 $\mathbf{x}^1$ 是一个虽然买得起但没有被选择的组合，所以 $u(\mathbf{x}^0)>u(\mathbf{x}^1)$。因此，当价格为 $\mathbf{p}^1$ 时消费者选择了 $\mathbf{x}^1$，则 $\mathbf{x}^0$ 必定为一个不可行（支付不起）的组合，或者有 $\mathbf{p}^1\cdot\mathbf{x}^0>\mathbf{p}^1\cdot\mathbf{x}^1$。于是 $\mathbf{p}^0\cdot\mathbf{x}^1\le\mathbf{p}^0\cdot\mathbf{x}^0$ 意味着 $\mathbf{p}^1\cdot\mathbf{x}^0>\mathbf{p}^1\cdot\mathbf{x}^1$，所以函数满足 WARP。

可反过来说意味着什么呢？消费者的选择函数总是满足 WARP 吗？行为一定要由效用最大化生成吗？换句话说，一定存在这样一个效用函数，它会导致一些作为效用最大化过程结果的可观察的选择吗？如果答案是肯定的，我们就说效用函数理性化（rationalise）了可观测行为。

论证的结果表明，答案是肯定的，也可能是否定的。如果只有两种商品，WARP 意味着存在某个效用函数让选择理性化；可如果选择是在两种以上的商品间进行，即便 WARP 成立，也不一定会存在这样一个函数。

两种商品的情况之所以例外，和斯勒茨基矩阵的对称性及传递性有关。

可以证明，在两种商品的情形中，预算平衡性和齐次性共同意味着斯勒茨基矩阵一定是对称的（参见练习题 2.9）。若是这样，鉴于 WARP 和预算平衡性意味着齐次性和半负定性，于是在两种商品的情况下，它们也意味着斯勒茨基矩阵的对称性，从而可积性定理告诉我们，选择函数一定是由效用生成的。

一个明显不同但实质等价的（对两种商品情形特殊性的）解释是，通过显示偏好对组合成对地排列不会出现非传递性的循环（练习题 2.9 会让你证明这个结论），一旦如此，就会存在一个生成选择函数的效用表达式，于是像我们之前提到过的那样，在斯勒茨基矩阵的对称性和消费者偏好的传递性之间有一种更密切的联系。

就多种商品的情形而言，WARP 和预算平衡性既不意味着斯勒茨基矩阵的对称性，也不意味着显示偏好关系中不存在非传递性的循环。所以 WARP 和预算平衡性在这种情况下同效用最大化的假说并不等价。

问题自然就来了，“WARP 要多强才能得到一个和效用最大化理论等价的显示偏好理论呢？”答案就是“显示偏好强公理”。

如果对每一个不同的组合序列 $\mathbf{x}^0$，$\mathbf{x}^1$，…，$\mathbf{x}^k$ 来说，$\mathbf{x}^0$ 显示偏好于 $\mathbf{x}^1$，$\mathbf{x}^1$ 显示偏好于 $\mathbf{x}^2$，…，$\mathbf{x}^{k-1}$ 显示偏好于 $\mathbf{x}^k$，但 $\mathbf{x}^k$ 不显示偏好于 $\mathbf{x}^0$，那么显示偏好强公理（strong axiom of revealed preference，SARP）得到满足。SARP 排除了不可传递的显示偏好，进而可用来推导一个完备的、可传递的偏好关系 $\succsim$，对这种关系，会有一个理性化可观察行为的效用函数。本节略去证明，读者可以参考 Houthakker（1950）的最初研究和 Richter（1966）的精彩证明。

如果消费者选择一个组合来最大化严格拟凹且严格递增的效用函数，不难证明，他的需求行为一定满足 SARP（参见练习题 2.11）。因此，仅以 SARP（对可观测选择的一种限制）为基础的需求理论在本质上与建立在效用最大化基础上的需求理论是等价的。消费者需求无论以哪种理论为基础，都将是齐次的，斯勒茨基矩阵也将是半负定和对称的。

但目前为止，我们的分析始终集中在显示偏好公理和消费者的选择函数上，仿佛在研究中有关于价格和数量的大量数据可用。对多数人来说，显示偏好理论的根本魅力在于保证研究工作可以从实际数据出发，并用一个隐含的效用函数预测消费者的行为。由于真实世界的数据所包含的无外乎是数量有限的样本，所以显示偏好领域最新的工作就是尝试直接解决由此引发的各种问题。

最后，Afriat（1967）引入了显示偏好的一般化公理（generalised axiom of revealed preference，GARP），这是一个比 SARP 更弱的条件，他还证明了一个与可积性定理（定理 2.6）类似的定理。根据 Afriat 定理（Afriat's theorem），当且仅当存在一个使数据理性化的连续、递增以及凹的效用函数时，一个可观察价格和数量的数据的有限集合将满足 GARP（练习题 2.12 将会介绍一个该定理的弱版本）。不过，由于数据有限，消费者的偏好并不会完全局限在非样本的组合上，因此，能使（有限）数据理性化的效用函数可能不止一个。

可是在很多时候，显示偏好不允许我们作某种“非样本”的比较。例如，在图 2—5 中，假设消费者在价格为 $\mathbf{p}^0$ 时选择了 $\mathbf{x}^0$，在价格为 $\mathbf{p}^1$ 时选择了 $\mathbf{x}^1$。很明显，$\mathbf{x}^0$ 显示偏好于 $\mathbf{x}^1$。因此，对任何一个可理性化数据的效用函数来说，根据定义，必有 $u(\mathbf{x}^0)>u(\mathbf{x}^1)$。现在假设我们相比较 $\mathbf{x}$，$\mathbf{y}$ 这样的组合，它们显然不在样本之中。由于在选择 $\mathbf{x}^1$ 时 $\mathbf{y}$ 花的钱要少于 $\mathbf{x}^1$，我们可以得出 $u(\mathbf{x}^0)>u(\mathbf{x}^1)>u(\mathbf{y})$。此外，如果“多比少好”，那么效用函数一定是递增的，进而有 $u(\mathbf{x})\ge u(\mathbf{x}^0)$。因此，对于任何一个可理性化观测数据的效用函数来说，有 $u(\mathbf{x})\ge u(\mathbf{x}^0)>u(\mathbf{x}^1)>u(\mathbf{y})$，这样我们就可以直接对非样本的组合进行比较了。结论是，对于任何一个可生成已观察数据的递增效用函数来说，$u(\mathbf{x})>u(\mathbf{y})$。

![图 2—5　推导满足 GARP 的偏好](../images/chapter02/fig2-5-garp-preference.png)

*图 2—5　推导满足 GARP 的偏好*

凡事并非总是一帆风顺。比如，我们看到消费者在价格 $\mathbf{p}^1=(2,1)$ 的时候选择了 $\mathbf{x}^1=(1,1)$，由于经过 $\mathbf{x}^1$ 的无差异曲线与预算线 $2x_1+x_2=3$ 相切，很容易证明，效用函数 $u(\mathbf{x})=x_1^2x_2$ 使选择理性化。与此同时，效用函数 $v(\mathbf{x})=x_1(x_2+1)$ 同样会使这个选择（在价格 $\mathbf{p}^1$ 时选择 $\mathbf{x}^1$）理性化，因为该函数经过 $\mathbf{x}^1$ 的无差异曲线与同样的预算线相切于 $\mathbf{x}^1$。如果 $u(\mathbf{x})$ 和 $v(\mathbf{x})$ 之间仅仅是单调变换的关系，这倒没什么可大惊小怪的，但它们不是。当我们比较样本外的组合 $\mathbf{x}=(3,1)$ 和 $\mathbf{y}=(1,7)$ 时，一种情况下有 $u(3,1)>u(1,7)$，也就是 $\mathbf{x}$ 偏好于 $\mathbf{y}$；可在另一种情况下，$v(3,1)<v(1,7)$，这又告诉我们 $\mathbf{y}$ 偏好于 $\mathbf{x}$。

那么对于一个既定的组合 $\mathbf{y}$，我们能找到全部的组合 $\mathbf{x}$，使得对于每一个可理性化数据集的效用函数均有 $u(\mathbf{x})>u(\mathbf{y})$ 吗？瓦里安（Varian, 1982）给出了一个局部解，在一个商品组合集中，其中的每个 $\mathbf{x}$ 对每个理性化数据的效用函数 $u(\cdot)$ 都满足 $u(\mathbf{x})>u(\mathbf{y})$。Knoblauch（1992）后来证明了瓦里安集是一组完备的解，也就是说，这个集合囊括了所有此类组合。

不幸的是，消费数据经常会违反 GARP，因此，现在我们一方面要找到一个标准来确定这种违背在什么情况下是无关紧要、可以忽略的；另一方面要找到在实践中用来构建一个适宜效用函数所用的运算法则，使得该效用函数建立在对 GARP 只是稍有违背的数据集的基础上。

## 2.4　不确定性

到目前为止，我们都一直假设决策者处在一个确定性的世界中，消费者完全知道所有商品的价格，了解全部可行的消费组合。现实世界中的经济行为人显然并不总是在这么理想的环境中，很多经济决策都涉及不确定性。例如，消费者在买车的时候，会考虑将来的油价、维修费用以及几年后的转售价格，这些没有一个在决策那一刻是确定的。类似决策都涉及对决策结果的不确定性，虽然决策者可能知道不同结果出现的概率，但最终结果只有到了最后才能见分晓。

乍一看，不确定性似乎过于棘手、难以处理，但经济学理论在这方面已经有诸多建树，首选的分析方法源自冯·诺依曼和摩根斯坦（von Neumann and Morgenstern, 1944）的开创性工作。

### 2.4.1　偏好

在本书前面的部分中，我们假设消费者的偏好关系涵盖了消费集 $X$ 中的所有消费组合 $\mathbf{x}$，现在只需对视角稍加变化，就可以将不确定性容纳进来。偏好关系仍被保留，但假设个体的偏好关系是发生在赌局（gambles）而不是商品组合之间。

正式的表述是，令 $A=\{a_1,\cdots,a_n\}$ 表示一个有限的结果（outcome）集，$a_i$ 可能是消费组合、货币数量（或正或负），或者其他任何什么东西，重要的是 $a_i$ 本身不涉及不确定性；换句话说，我们要把集合 $A$ 当作赌局形成的基础。

例如，令 $A=\{1,-1\}$，其中“1”代表结果为“赢了 1 美元”而“−1”代表结果为“输了 1 美元”。假设你和一位朋友参加这样一个赌局：正面（头像）朝上，她给你 1 块钱，反面朝上，你给她 1 块钱。从你的角度来看，赌局的结果是（$A$ 中的两种）二选一：1（赢 1 美元）或 −1（输 1 美元）。由于这是一场公平的赌局，每种结果出现的可能性都是二分之一。

更一般地讲，一场简单赌局（或单赌，simple gamble）会为 $A$ 中每一种结果 $a_i$ 指派一个概率 $p_i$。当然，由于 $p_i$ 是概率，它一定是非负的，又因为赌博一定会出现 $A$ 中的某个结果，所以 $p_i$ 之和必定为 1。我们用 $(p_1\circ a_1,\cdots,p_n\circ a_n)$ 来表示这场单赌，而单赌的集合 $\mathcal{G}_S$ 定义如下：

**定义 2.2　单赌**

令 $A=\{a_1,\cdots,a_n\}$ 为结果集，则单赌（$A$）的集合 $\mathcal{G}_S$ 由下式给出：

$$ \mathcal{G}_S\equiv\left\{(p_1\circ a_1,\cdots,p_n\circ a_n)\mid p_i\ge0,\ \sum_{i=1}^{n}p_i=1\right\} $$

当一种或多种结果的 $p_i$ 为零时，出于简化的目的，我们会把它们从表达式中拿掉。

比如，单赌 $(\alpha\circ a_1,0\circ a_2,\cdots,0\circ a_{n-1},(1-\alpha)\circ a_n)$ 可以写成 $(\alpha\circ a_1,(1-\alpha)\circ a_n)$。需要注意的是，$\mathcal{G}_S$ 包含 $A$，因为对每个 $i$ 来说，$(1\circ a_i)$（$a_i$ 出现的概率是 1）处于 $\mathcal{G}_S$ 中。为了使表示方法更简单一些，我们用 $a_i$ 来代替 $(1\circ a_i)$，这表示赌局的结果一定是 $a_i$。

回到扔硬币的例子中，$A=\{1,-1\}$，进而每个人面临的单赌为 $\left(\frac{1}{2}\circ1,\frac{1}{2}\circ-1\right)$。

当然，并不是所有的赌博都是单赌。例如，很多国家彩票常把下一期的彩票当成奖券。赌博的奖金本身也是赌博，这被称为复合赌局（或复赌，compound gambles）。

注意，一个复赌到底包含了多少层组合是没有限定的。实际上，国家彩票在这方面就是一个特例。因为每场国家彩票都可能会以另一个彩票作奖金，所以一场彩票可以包含的组合层次是无限的。即通过不断地拿彩票当奖金，在你开始买的彩票兑现之前，国家彩票想玩多少回就能玩多少回。

仅仅是出于简化的目的，我们把像国家彩票这样的无穷次数的复赌排除掉，只考虑那些经过任意有限次数的赌局后会出现 $A$ 中的结果的那些复赌。

这样的话，我们令 $\mathcal{G}$ 表示所有赌博的集合，其中包括单赌和复赌。尽管复赌的集合（进而 $\mathcal{G}$）有更正式的表达方法，但仅就我们的研究目的来说，这样就足够了。简单一点，可以把一场赌博看成是一张彩票，其本身就能导致诸多彩票中（可能完全不同）的某一种，然后以此类推。最终在经历了有限次数的博彩之后，一定会出现 $A$ 中的某个结果。所以，如果 $g$ 是 $\mathcal{G}$ 中的任意一场赌局，则对某些 $k\ge1$ 和某些赌博 $g^i\in\mathcal{G}$，有 $g=(p_1\circ g^1,\cdots,p_k\circ g^k)$，其中 $g^i$ 可以是复赌、单赌或其他。当然，它必须非负，而且和要等于 1。[2]

不确定条件下决策的选择对象是赌局。和消费者理论类似，我们假设决策者对赌局的集合 $\mathcal{G}$ 的偏好是 $\succsim$。在分析过程中需要设定若干公理，这被称为关于决策者偏好关系 $\succsim$ 的不确定性下选择公理（axioms of choice under uncertainty）。和以前一样，$\sim$ 和 $\succ$ 表示由 $\succsim$ 派生出来的“无差异”和“严格偏好于”关系。前两个公理看起来非常眼熟，所以无须赘言。

> **[注 2]**　$\mathcal{G}$ 的一个正式的定义如下：令 $\mathcal{G}_0=A$，并且对每一个 $j=1,2,\cdots$，令 $\mathcal{G}_j=\{(p_1\circ g^1,\cdots,p_k\circ g^k)\mid k\ge1;\ p_i\ge0\text{ 并且 }g^i\in\mathcal{G}_{j-1}\ \forall i=1,\cdots,k;\ \text{且}\ \sum_{i=1}^{k}p_i=1\}$，于是 $\mathcal{G}=\bigcup_{j=0}^{\infty}\mathcal{G}_j$。

**公理 1：完备性。**　对 $\mathcal{G}$ 中任意两个赌局 $g$ 和 $g'$ 而言，要么 $g\succsim g'$，要么 $g'\succsim g$。

**公理 2：传递性。**　对 $\mathcal{G}$ 中任意三个赌局 $g$、$g'$ 和 $g''$ 而言，如果 $g\succsim g'$ 且 $g'\succsim g''$，则 $g\succsim g''$。

由于 $A$ 中的每个 $a_i$ 在 $\mathcal{G}$ 中都退化为一个赌局，具体来说，公理 G1，G2 意味着 $A$ 中有限数量的元素可通过 $\succsim$ 来加以排序（参加练习题 2.16）。所以，在不失一般性的情况下，假设 $A$ 中的元素可以被指标化，使得 $a_1\succsim a_2\succsim,\cdots,\succsim a_n$。

这样的话，看起来没有赌局会好过 $a_1$ 肯定发生的情况，也没有赌局会糟过 $a_n$ 肯定出现的情形（尽管我们并没有直接做这样的假设）。也就是说，对任何一个 $g$ 而言，当 $\alpha=1$ 时，有 $(\alpha\circ a_1,(1-\alpha)\circ a_n)\succsim g$；当 $\alpha=0$ 时，有 $g\succsim(\alpha\circ a_1,(1-\alpha)\circ a_n)$。下面的定理表明，如果无差异关系在两种极端情况下均不成立，那它一定在 $\alpha$ 取某些中间值时成立。

**公理 3：连续性。**　对 $\mathcal{G}$ 中任意一个赌局 $g$，总存在某个概率 $\alpha\in[0,1]$，使得 $g\sim(\alpha\circ a_1,(1-\alpha)\circ a_n)$。

公理 3 乍一看有点匪夷所思，例如，假设 $A=\{1000\text{ 美元},10\text{ 美元},\text{“死亡”}\}$，对多数人来说，这些结果的严格排序如下：1 000 美元 $\succ$ 10 美元 $\succ$“死亡”。现在考虑一个“肯定能得到 10 美元”的单赌，根据公理 3，一定存在某个概率 $\alpha$ 使得赌局 $(\alpha\circ1\,000\text{ 美元},(1-\alpha)\circ\text{“死亡”})$ 的吸引力和“10 美元”相同。因此，如果没能找到这样的概率 $\alpha$，就说明你对赌博的偏好不符合公理 3。

那么，难道说公理 3 为偏好施加了一个过分严格的约束吗？先别急着要答案。如果你开车经过一个小镇能得到 1 000 美元，也有可能（虽然微乎其微）在车祸中丧生；而待在家里肯定能得到 10 美元。你可能会说你偏好这场赌局，不喜欢那一笔可忽略不计的确定性收入。假设我们能不断地提高出现致命车祸的概率直到你认为这两个选择没有差别，一旦出现这种情况，我们会发现那个使选择无差异的概率也就是公理 3 中假设的概率。

下一个公理表达了这样一种思想，如果两个单赌分别只能得到最好和最坏的结果，那么人们会更偏好那个最好结果出现概率更大的赌局。

**公理 4：单调性。**　对所有的概率 $\alpha,\beta\in[0,1]$，

$$ (\alpha\circ a_1,(1-\alpha)\circ a_n)\succsim(\beta\circ a_1,(1-\beta)\circ a_n) $$

当且仅当 $\alpha\ge\beta$。

注意，单调性意味着 $a_1\succ a_n$，这就排除了决策者认为 $A$ 中所有结果是无差异的情形。

虽说（如单调性所说的那样）多数人总是喜欢好结果出现概率大一点的那个赌局，但不是必然如此。例如，对狩猎的人来说，一次外出的最坏结果就是丢掉性命，不过死亡的可能性反而增加了冒险的刺激。有点危险比没有强，这很明显违背了单调性。

下一个公理说的是，如果决策者认为两个赌局的结果相同，而且这些结果出现的概率也相同，那么他就认为这两个赌局是一样的（无差异）。

**公理 5：替代性。**　如果 $g=(p_1\circ g^1,\cdots,p_k\circ g^k)$ 以及 $h=(p_1\circ h^1,\cdots,p_k\circ h^k)$ 都属于 $\mathcal{G}$，而且如果对每个 $i$ 来说，$h^i\sim g^i$，则 $h\sim g$。

公理 5 和公理 1 共同意味着，如果行为人认为两个赌局一样，他也一定认为这两个赌局的所有凸组合也是相同的。即如果 $h\sim g$，那么由于（根据公理 1）$g\sim g$，所以公理 5 意味着 $(\alpha\circ g,(1-\alpha)\circ h)\sim(\alpha\circ g,(1-\alpha)\circ g)=g$。

下一个（也是最后一个）公理说的是，在考虑某一个特定赌局的时候，决策者关心的只是赌局分派给 $A$ 中每个结果的有效概率。这一点需要详细说明一下。

例如，假设 $A=\{a_1,a_2\}$，考虑如下一场复赌：出现结果 $a_1$ 的概率是 $\alpha$；得到另一份彩票的概率是 $1-\alpha$。彩票本身也是一场单赌：出现结果 $a_1$ 的概率是 $\beta$；出现 $a_2$ 的概率是 $1-\beta$。

现在把它们放在一起考虑。结果 $a_1$ 实际出现的有效概率是多少呢？$a_1$ 以两种不同（或互斥）的方式出现，一种是作为复赌的中间过程的结果，另一种是作为彩票的一个结果。第一种情况出现的概率显然为 $\alpha$；第二种情况出现的概率为 $(1-\alpha)\beta$，因为要想通过彩票获得 $a_1$，则 $a_1$ 一定不是复赌的中间结果但必定是彩票的结果。这样的话，由于出现 $a_1$ 的这两种方式是互斥的，全部概率放在一起等于 $\alpha+(1-\alpha)\beta$。同样，结果为 $a_2$ 的有效概率为 $(1-\alpha)(1-\beta)$。

在面对上述复赌时，我们说决策者只在乎 $a_i$ 的有效概率就等于说他认为这个复赌同由其产生的单赌 $(\alpha+(1-\alpha)\beta\circ a_1,(1-\alpha)(1-\beta)\circ a_2)$ 是一样的（无差异的）。

很明显，我们可以用类似的方法推导出 $a_i$ 在任意复赌中出现的有效概率。鉴于整个过程（至少在概念上）简单易懂，我们就不作赘述了。

对任意赌局 $g\in\mathcal{G}$ 来说，如果 $p_i$ 表示 $g$ 指派给 $a_i$ 的有效概率，那么我们说 $g$ 引致了单赌 $(p_1\circ a_1,\cdots,p_n\circ a_n)\in\mathcal{G}_S$。我们强调的是，每一个 $g\in\mathcal{G}$ 引致了唯一的单赌。最后一个公理表述如下。[3]

> **[注 3]**　在某些处理中，公理 5 和公理 6 合二为一，变成“独立性”公理。（参见练习题 2.20。）

**公理 6：简化公理。**　对任意的赌博 $g\in\mathcal{G}$，如果 $(p_1\circ a_1,\cdots,p_n\circ a_n)$ 是由 $g$ 所引致的一个单赌，那么 $(p_1\circ a_1,\cdots,p_n\circ a_n)\sim g$。

注意，根据公理 6（以及公理 2），个体对所有赌局（复赌或其他）的偏好完全由他对单赌的偏好决定。

就像公理 6 看起来那样，它确实限定了我们的分析，特别是如果一个人想为在拉斯维加斯度假的人的行为建模的话，使用这个假设就不太合适了。根据有效概率对输赢的定义，他们可能认为在那里玩几次老虎机和所有赌博都玩一次没什么区别。可另一方面，很多不确定性下的决策都发生在拉斯维加斯以外，对这些人来说，公理 6 完全适用。

### 2.4.2　冯·诺依曼和摩根斯坦效用

既然我们已经介绍了有关赌局所需要遵守的偏好公理，那就再问一次，是否能用一个连续的实值函数来表示这种偏好呢？毫不奇怪，回答是肯定的。基于对确定条件下的偏好的研究，我们知道，公理 1、公理 2 和某种连续性假设应该能确保代表 $\succsim$ 的连续函数存在；另一方面，除了公理 1、公理 2 和连续性之外，我们还做了其他假设，所以预期推导出的效用表达式不只具有连续性。实际上，本节将证明，我们不但能得到一个代表 $\mathcal{G}$ 的偏好的连续效用函数，还会发现该函数同结果的有效概率之间是线性的关系。

为了表达得准确一点，假设 $u:\mathcal{G}\to\mathbb{R}$ 是一个表示关于 $\mathcal{G}$ 的偏好关系的效用函数[4]，所以，对每个 $g\in\mathcal{G}$ 来说，$u(g)$ 代表着赋予赌博 $g$ 的效用值，具体来说，对每个 $i$ 而言，$u$ 为退化赌局 $(1\circ a_i)$ 指派了一个数 $u(a_i)$，其中 $a_i$ 这个结果肯定会出现。我们常用 $u(a_i)$ 指代结果 $a_i$ 的效用。下面将要说明的是前面提到过的线性性质。

**定义 2.3　期望效用的性质**

效用函数 $u:\mathcal{G}\to\mathbb{R}$ 具有期望效用的性质，如果对于每一个 $g\in\mathcal{G}$ 来说，

$$ u(g)=\sum_{i=1}^{n}p_iu(a_i) $$

其中，$(p_1\circ a_1,\cdots,p_n\circ a_n)$ 是由 $g$ 引致的一个单赌。

因此，说 $u$ 具有期望效用的性质，就是说它为每个赌局指派了可能发生的效用的期望值，其中，每个可能出现的效用都被指派了有效概率。[4] 当然，$g$ 获得效用 $u(a_i)$ 的有效概率只不过是出现结果 $a_i$ 的有效概率，即 $p_i$。

> **[注 4]**　将 $x$ 分别以 $p_1,\cdots,p_n$ 取 $x_1,\cdots,x_n$ 的函数的期望值定义为等于 $\sum_{i=1}^{n}p_ix_i$。这里 $u(a_i)$ 扮演了 $x_i$ 的角色，进而我们考虑的是效用的期望值。

注意，如果 $u$ 具有期望效用的性质，并且如果 $g_s=(p_1\circ a_1,\cdots,p_n\circ a_n)$ 是一场单赌，那么因为由 $g_s$ 所引致的单赌就是 $g_s$ 本身，所以我们一定有：

$$ u(p_1\circ a_1,\cdots,p_n\circ a_n)=\sum_{i=1}^{n}p_iu(a_i)\quad\forall\ \text{概率矩阵}(p_1,\cdots,p_n) $$

因此，函数 $u$ 在 $\mathcal{G}$ 上完全是由有限结果集 $A$ 指定的数值决定的。

如果用一个具有期望效用性质的效用函数表示个人的偏好，并且如果个人总是选择他最偏好的可行方案，那么只有当一个赌局的期望效用更大的时候，它才会被选择。因此，这类个体是一个期望效用最大化者（expected utility maximiser）。

这样的函数明显在分析上具有一定的优势，因为任何赌局的效用都可以用一种线性的形式表示，其中只涉及不同结果的效用及其出现概率这两个因素。不过，想用函数表示 $\succsim$ 显然还需要满足很多条件，而且这些条件不同于我们之前在确定性条件下分析使用的一般效用函数的情况。为了帮助你牢记二者的区别，我们把具有期望效用性质的效用函数称为冯·诺依曼-摩根斯坦效用函数（von Neumann-Morgenstern VHM utility functions）。

现在我们介绍一个有关不确定条件下选择理论的基本定理。

**定理 2.7　关于 $\mathcal{G}$ 的一个 VNM 效用函数的存在性**

令属于 $\mathcal{G}$ 的赌局的偏好 $\succsim$ 满足公理 1 至公理 6，则存在一个效用函数 $u:\mathcal{G}\to\mathbb{R}$ 表示关于 $\mathcal{G}$ 的 $\succsim$，使得 $u$ 具有期望效用的性质。

**证明**：像第 1 章中证明表示消费者偏好的效用函数的存在性那样，这里的证明也是建设性的。

考虑 $\mathcal{G}$ 中任意一个赌局 $g$，定义 $u(g)$ 是一个满足下列条件的数：

$$ g\sim(u(g)\circ a_1,(1-u(g))\circ a_n) $$

根据公理 3，这个数一定存在，练习题 2.19 会让你证明这一点，而且根据公理 4，这个数是唯一的。于是，这就定义了一个关于 $\mathcal{G}$ 的实值函数 $u$。（顺便说一下，根据定义，对所有的 $g$，有 $u(g)\in[0,1]$。）

接下来要证明 $u$ 表示 $\succsim$ 并且具有期望效用的性质，我们先从第一个开始。

令 $g$，$g'\in\mathcal{G}$ 为任意赌局，我们断定如下等价关系成立：

$$ g\succsim g' \tag{P.1} $$

当且仅当

$$ (u(g)\circ a_1,(1-u(g))\circ a_n)\succsim(u(g')\circ a_1,(1-u(g'))\circ a_n) \tag{P.2} $$

当且仅当

$$ u(g)\ge u(g') \tag{P.3} $$

想了解这一点，需要注意，因为 $\succsim$ 具有传递性，而且根据 $u$ 的定义，有 $g\sim(u(g)\circ a_1,(1-u(g))\circ a_n)$ 以及 $g'\sim(u(g')\circ a_1,(1-u(g'))\circ a_n)$，所以当且仅当（P.2）成立时，（P.1）才成立；根据单调性（公理 4）又能直接得出，当且仅当（P.3）成立时，（P.2）才成立。

因此，当且仅当 $u(g)\ge u(g')$ 时，有 $g\succsim g'$，所以 $u$ 表示关于 $\mathcal{G}$ 的 $\succsim$。

为了完成证明，我们还需说明 $u$ 具有期望效用的性质。令 $g\in\mathcal{G}$ 为任意赌局，$g_s\equiv(p_1\circ a_1,\cdots,p_n\circ a_n)\in\mathcal{G}_S$ 是它所引致的单赌，我们必须证明：

$$ u(g)=\sum_{i=1}^{n}p_iu(a_i) $$

由于根据公理 6，$g\sim g_s$；而且由于 $u$ 表示 $\succsim$，必有 $u(g)=u(g_s)$。这足以表明：

$$ u(g_s)=\sum_{i=1}^{n}p_iu(a_i) \tag{P.4} $$

现在，根据定义，对每个 $i=1,\cdots,n$ 来说，$u(a_i)$ 满足：

$$ a_i\sim(u(a_i)\circ a_1,(1-u(a_i))\circ a_n) \tag{P.5} $$

令 $q^i$ 表示（P.5）右侧的单赌，即对每个 $i=1,\cdots,n$ 而言，$q^i\equiv(u(a_i)\circ a_1,(1-u(a_i))\circ a_n)$。因此，对每个 $i$ 来说，$q^i\sim a_i$，所以根据替代公理 5：

$$ g'\equiv(p_1\circ q^1,\cdots,p_n\circ q^n)\sim(p_1\circ a_1,\cdots,p_n\circ a_n)=g_s \tag{P.6} $$

我们现在想推导出由复赌 $g'$ 引致的单赌。注意，由于每个 $q^i$ 均只能导致两种结果 $a_1$，$a_n$ 中的一个，所以 $g'$ 的结果也必然如此。$g'$ 赋予 $a_1$ 的有效概率是多少呢？对任意的 $i$ 来说，$q^i$ 发生了（概率是 $p_i$）而且 $a_1$ 是赌局 $q^i$ 的结果（概率是 $u(a_i)$），$a_1$ 就会发生。因此，对每个 $i$ 来说，$a_1$ 出现的概率是 $p_iu(a_i)$。由于 $q^i$ 之间是互斥的，$a_1$ 出现的有效概率是 $\sum_{i=1}^{n}p_iu(a_i)$；同样，$a_n$ 出现的有效概率是 $\sum_{i=1}^{n}p_i(1-u(a_i))$，又因为 $p_i$ 的和是 1，所以该有效概率又变成 $1-\sum_{i=1}^{n}p_iu(a_i)$。总之，$g'$ 引致的单赌是：

$$ g'_s\equiv\left(\left(\sum_{i=1}^{n}p_iu(a_i)\right)\circ a_1,\left(1-\sum_{i=1}^{n}p_iu(a_i)\right)\circ a_n\right) $$

根据简化公理 6，必然有 $g'\sim g'_s$，进而 $\sim$ 的传递性及（P.6）意味着：

$$ g_s\sim\left(\left(\sum_{i=1}^{n}p_iu(a_i)\right)\circ a_1,\left(1-\sum_{i=1}^{n}p_iu(a_i)\right)\circ a_n\right) \tag{P.7} $$

不过，根据定义（以及练习题 2.19），$u(g_s)$ 是满足如下关系的唯一数值：

$$ g_s\sim(u(g_s)\circ a_1,(1-u(g_s))\circ a_n) \tag{P.8} $$

通过比较（P.7）和（P.8），我们得到：

$$ u(g_s)=\sum_{i=1}^{n}p_iu(a_i) $$

证毕！

**■**

细心的读者可能已经注意到，在证明定理 2.7 的时候并没有用到公理 1。的确如此！一旦给定其他公理，公理 1 就多余了。练习题 2.22 会让你证明公理 2、公理 3 和公理 4 共同意味着公理 1。因此，我们完全不用明显提及“完备性”就能完成整个证明。不过假设传递性而不假设完备性的话，确实会让读者产生不必要的疑问。正是为了让你免受困扰，我们才使用上面的方式。

定理 2.7 的结论是：如果个人对赌局的偏好满足公理 1 到公理 6 全部 6 个公理，就能为 $A$ 中的结果赋予一个效用值，使得当且仅当一个赌局的期望效用高于另一个时，个人会更偏好这个赌局。

定理 2.7 的证明不仅说明了一个具有期望效用性质的效用函数的存在性，也为我们在实践中构造这个函数提供了指南。我们在确定任意一种 $a_i$ 的效用时，只需知道某个最好结果的概率，该概率将使个人认为 $(\alpha\circ a_1,(1-\alpha)\circ a_n)$ 形式的最好—最坏赌局同 $a_i$ 一定发生二者之间无差异。对每个 $a_i\in A$ 不断重复这一过程，我们就能将任意赌局 $g\in\mathcal{G}$ 的效用算成是由该赌局产生的期望效用。如果个人的偏好满足公理 1 至公理 6，定理 2.7 就能保证以这种方式得到的效用函数表示了他的偏好。

**例题 2.4**　假设 $A=\{\$10,\$4,-2\}$，其中每种结果的单位都是“千美元”，最好的结果理所应当是“10”，而最坏的结果是“−2”。

为了构建定理 2.7 的证明中使用的 VNM 效用函数，我们先找到同每种结果相关的无差异的概率，这需要构造一个最好—最差赌局，10 和 −2 出现的概率未知但总和等于 1。最后我们就每种结果问这样的问题：“在最好—最差赌局中，最好的结果出现的概率是多少才能让你觉得这个赌局和 $a_i$ 确定出现没有差异？”问题的答案将是我们指派给每种结果的效用数值，假设我们发现：

$$ \$10\sim(1\circ\$10,0\circ-\$2),\quad\text{因此}\quad u(\$10)\equiv1 \tag{E.1} $$

$$ \$4\sim(0.6\circ\$10,0.4\circ-\$2),\quad\text{因此}\quad u(\$4)\equiv0.6 \tag{E.2} $$

$$ -\$2\sim(0\circ\$10,1\circ-\$2),\quad\text{因此}\quad u(-\$2)\equiv0 \tag{E.3} $$

需要特别留意的是，在这种映射中，最好结果的效用一定始终是 1，并且最差结果的效用始终是 0。不过，在这个例子中，指派给中间结果（\$4）的效用和这个人对风险的态度有关。

得到了每种可能结果的效用值以后，我们现在就有了足够的信息来对与这三种结果有关的所有赌局进行排列，例如：

$$ g_1\equiv(0.2\circ\$4,0.8\circ\$10) \tag{E.4} $$

$$ g_2\equiv(0.07\circ-\$2,0.03\circ\$4,0.90\circ\$10) \tag{E.5} $$

假设个人关于赌博的偏好满足公理 1 至公理 6 的全部公理，他会更偏好哪个呢？根据定理 2.7，利用（E.1）至（E.3）生成的效用值，我们只需要计算每个赌局的期望效用就能知道结果。通过计算我们发现：

$$ u(g_1)=0.2u(\$4)+0.08u(\$10)=0.92 $$

$$ u(g_2)=0.07u(-\$2)+0.03u(\$4)+0.09u(\$10)=0.918 $$

$g_1$ 的期望效用更大，进而会更受偏爱！我们用同样的方法，只需使用（E.1）至（E.3）生成的效用值就能对任何无限的赌局进行排序，而这些赌局是我们可以用 $A$ 中的三个结果来构建的。

仔细想一下我们在这个例子中发现的信息。再看一下要求比较（E.2）中“4”一定发生和最好—最差赌局的时候给出的答案。这个最好—最差赌局 $g$ 的期望值是 $E(g)=0.6\times\$10+0.4\times(-\$2)=\$5.2$，大于“4”一定出现单赌中得到的期望值，但个人有可能认为这两者没有差异。由于假设他的偏好是单调的，我们立刻就能得出如下结论：在每一个最好—最差赌局中，只要最好结果出现的概率小于 0.6，他就会严格偏好“4”肯定出现的结果，其中当然也包括“10”和“−2”都以 0.5 的概率出现的赌局（虽然期望值也是“4”）。因此，从某种意义上讲，这个人不喜欢（或规避）风险。这种倾向反映在他对（E.4）和（E.5）中 $g_1$，$g_2$ 的排序上，在那里，他偏好 $g_1$ 胜于 $g_2$，即便前者的期望值只有 $E(g_1)=8.80$，而后者的期望值是 $E(g_2)=8.98$。这里，$g_2$ 被规避了，因为（不像 $g_1$）它还包括了最坏结果出现的风险。后面会详细介绍风险规避及其测量的问题，但这个例子应该有助于我们理解：VNM 效用函数概括了个体风险承担意愿的重要信息。　□

现在回过头来再看一下 VNM 效用函数到底意味着什么？它和确定性条件下的一般效用函数之间有怎样的关系？在一般情况下，如果消费者认为两个商品组合之间没有差异，这就是说它们的效用值相同；如果严格偏好其中某一个，则该组合的效用值必定更大一些。VNM 效用函数 $u(g)$ 也是这样，只不过我们需要将“商品组合”换成“赌局”。

然而，在消费者理论中，效用值本身只有序数的意义。一个效用表达式的任何单调变换都不改变自身的性质。不过，对关于赌博偏好的 VNM 效用表达式的效用值来说，其含义就不止于此了。

为了明白这点，假设 $A=\{a,b,c\}$，其中，$a\succ b\succ c$，并且该偏好关系满足公理 1 至公理 6 的全部内容。根据公理 3 和公理 4，存在一个 $\alpha\in(0,1)$，满足：

$$ b\sim(\alpha\circ a,(1-\alpha)\circ c) $$

需要格外注意的是，概率值 $\alpha$ 由决策者的偏好决定并反映了偏好。毫无疑问，这个数值有其自身含义，你不能把它翻倍，不能加上一个常数，也不能以任何一种不改变其代表的偏好的方式来对它进行变换。

现在，令 $u$ 为偏好关系 $\succsim$ 的某个 VNM 效用表达式，这样前面的无差异关系意味着：

$$ \begin{aligned} u(b)&=u(\alpha\circ a,(1-\alpha)\circ c)\\ &=\alpha u(a)+(1-\alpha)u(c) \end{aligned} $$

第二个等式根据 $u$ 的期望效用性质而来，该式又可以写成：

$$ \frac{u(a)-u(b)}{u(b)-u(c)}=\frac{1-\alpha}{\alpha} $$

因此，效用值之差的比率由 $\alpha$ 唯一决定，又因为 $\alpha$ 本身是由决策者的偏好决定，所以，这个比率也是由偏好决定的。

我们的结论是，效用差的比率具有关于个体偏好的内在含义，并且对每个 $\succsim$ 的 VNM 效用表达式取同样的数值，因此，VNM 效用表达式在决策者的偏好方面提供了更多的信息；另外，通过适当的单调变换，就可以假定该比率取了不同的值。

显然，一个 VNM 效用表达式严格递增的变换不会得到另一个不同的表达式（结果当然还是一个效用表达式，只不过它不一定具有期望效用的性质了），这就引出了如下问题：代表既定偏好排序的 VNM 效用表达式的等级是什么？按照之前的想法，效用差的比率是不能被改变的。下面的结论将说明，该性质提供了一个完备性的特征。

**定理 2.8　VNM 效用函数正仿射变换的唯一性**

假设 VNM 效用函数 $u(\cdot)$ 代表着 $\succsim$，当且仅当对所有的赌局 $g$，存在某个标量 $\alpha$ 和 $\beta>0$，有：

$$ v(g)=\alpha+\beta u(g) $$

则 VNM 效用函数 $v(\cdot)$ 也代表着同样的偏好关系。

**证明**：充分性一目了然（但你确实要弄明白），所以这里我们只证明必要性。另外，还要假设 $g$ 是一个单赌。现在需要说明的是，如果 $u$ 和 $v$ 对所有的单赌都是线性相关的，那么它们对所有的赌局也都是线性相关的。和以前一样，令

$$ A=\{a_1,\cdots,a_n\}\quad\text{以及}\quad g\equiv(p_1\circ a_1,p_2\circ a_2,\cdots,p_n\circ a_n) $$

其中，$a_1\succsim\cdots\succsim a_n$ 且 $a_1\succ a_n$。

由于 $u(\cdot)$ 代表着 $\succsim$，所以有 $u(a_1)\ge\cdots\ge u(a_i)\ge\cdots\ge u(a_n)$ 以及 $u(a_1)>u(a_n)$，所以，对每个 $i=1,\cdots,n$ 来说，存在一个唯一的 $\alpha_i\in[0,1]$，使得：

$$ u(a_i)=\alpha_iu(a_1)+(1-\alpha_i)u(a_n) \tag{P.1} $$

需要注意的是，当且仅当 $a_i\succ a_n$ 的时候，才有 $\alpha_i>0$。

现在，由于 $u(\cdot)$ 具有期望效用的性质，所以（P.1）意味着：

$$ u(a_i)=u(\alpha_i\circ a_1,(1-\alpha_i)\circ a_n) $$

其中，因为 $u(\cdot)$ 代表着 $\succsim$，这意味着：

$$ a_i\sim(\alpha_i\circ a_1,(1-\alpha_i)\circ a_n) \tag{P.2} $$

所以，由于 $v(\cdot)$ 也代表着 $\succsim$，必有：

$$ v(a_i)=v(\alpha_i\circ a_1,(1-\alpha_i)\circ a_n) $$

加之 $v(\cdot)$ 也具有期望效用的特性，这意味着：

$$ v(a_i)=\alpha_iv(a_1)+(1-\alpha_i)v(a_n) \tag{P.3} $$

结合（P.1）和（P.3），对每个 $i=1,\cdots,n$，有：

$$ \frac{u(a_1)-u(a_i)}{u(a_i)-u(a_n)}=\frac{1-\alpha_i}{\alpha_i}=\frac{v(a_1)-v(a_i)}{v(a_i)-v(a_n)} \tag{P.4} $$

使得 $a_i\succ a_n$（例如，使得 $a_i>0$）。

根据（P.4）我们可以得出结论，只要 $a_i\succ a_n$，就有：

$$ (u(a_1)-u(a_i))(v(a_i)-v(a_n))=(v(a_1)-v(a_i))(u(a_i)-u(a_n)) \tag{P.5} $$

不过，即便在 $a_i\sim a_n$ 的时候，（P.5）也成立，因为这种情况下 $u(a_i)=u(a_n)$，并且 $v(a_i)=v(a_n)$。因此，（P.5）对所有的 $i=1,\cdots,n$ 都成立。

重新整理，（P.5）可以表示为如下形式：

$$ v(a_i)=\alpha+\beta u(a_i),\quad i=1,\cdots,n \tag{P.6} $$

其中，

$$ \alpha\equiv\frac{u(a_1)v(a_n)-v(a_1)u(a_n)}{u(a_1)-u(a_n)}\quad\text{以及}\quad\beta\equiv\frac{v(a_1)-v(a_n)}{u(a_1)-u(a_n)} $$

注意，$\alpha$，$\beta$ 都是常数（与 $i$ 无关）且 $\beta$ 严格为正。

所以，对任意赌局 $g$ 来说，如果 $(p_1\circ a_1,p_2\circ a_2,\cdots,p_n\circ a_n)$ 是由 $g$ 引致的一个单赌，那么：

$$ \begin{aligned} v(g)&=\sum_{i=1}^{n}p_iv(a_i)\\ &=\sum_{i=1}^{n}p_i(\alpha+\beta u(a_i))\\ &=\alpha+\beta\sum_{i=1}^{n}p_iu(a_i)\\ &=\alpha+\beta u(g) \end{aligned} $$

其中，第一个式子和最后一个式子是根据 $u(\cdot)$ 和 $v(\cdot)$ 期望效用的性质，第二个等式则源于（P.6）。

**■**

在介绍定理 2.8 之前，我们说过，效用差的比率的不变性刻画了单一偏好关系的 VNM 效用表达式的级别，实际上，这个论断源于定理 2.8，课后练习题会让你证明。

定理 2.8 告诉我们，VNM 效用函数不是完全唯一的，也不是完全序数性的。我们能找到无数个这样的函数，它们也具有期望效用的性质，并会按照完全相同的次序对赌局加以排列。不过，和普通的效用函数不一样，后者我们只需要一个保持排序的数值标量，而对于前者，如果我们也想保留函数的期望效用性质的话，就必须在转换方面加以限制——乘以一个正数或者加上一个常数项。VNM 效用函数不完全序数性不会诱使我们过分关注一个赌局效用的绝对水平或者不同赌局之间的效用差异。在行为人基于偏好关系对赌局进行二元比较的条件不足时，我们还是没法将 VNM 效用函数用于人际间生活状况（或福利）的比较或衡量一个赌局胜过另一个赌局的“程度”。

### 2.4.3　风险厌恶

在例题 2.4 中，我们认为此处构造的 VNM 效用函数反映了某种规避风险的意愿，现在就来正式地定义和描述一下风险厌恶的问题。为了这个目标，接下来我们就关注一些结果包含不同财富数量的赌局，此外，将结果集 $A$ 视为非负的财富水平也有助于分析，因此 $A=\mathbb{R}_+$。即便结果集包含的元素无穷无尽，但我们仍只考虑那些结果有限且每个结果的有效概率严格为正的情况。具体来说，是一个形式为 $(p_1\circ w_1,\cdots,p_n\circ w_n)$ 的单赌，$n$ 是正整数，$w_i$ 为非负的财富水平，其概率 $(p_1,\cdots,p_n)$ 非负且和为 $1$。[5] 最后，我们假设个人的 VNM 效用函数 $u(\cdot)$ 对所有的财富水平 $w$ 都是可微的，且 $u'(w)>0$。

> **[注 5]**　在这个框架下，考虑到 $A$ 不再是一个有限集合的事实，通过对若干公理做恰当的修改，然后沿着定理 2.7 的思路就能证明出一个期望效用定理。

现在我们来考察一下 VNM 效用函数和行为人对风险的态度二者之间的关系。单赌 $g$ 以概率 $p_i$ 提供财富 $w_i$，它的期望值是 $E(g)=\sum_{i=1}^{n}p_iw_i$。现在假设行为人有两个选择：要么接受这个赌局 $g$，要么得到一笔期望值等于 $g$ 的确定的财富。如果 $u(\cdot)$ 是代理人的 VNM 效用函数，那么我们对两个选择的评价如下：

$$ u(g)=\sum_{i=1}^{n}p_iu(w_i) $$

$$ u(E(g))=u\left(\sum_{i=1}^{n}p_iw_i\right) $$

第一个式子是赌局的 VNM 效用，第二个式子是赌局期望值的 VNM 效用。如果偏好满足公理 1 至公理 6，我们就知道个人会偏好期望效用大的那个选择。赌博有风险，参赌需谨慎！当一个人偏好一笔和赌局期望值相同的确定财富而不是赌局本身时，我们称其为风险厌恶的。当然，有人可能会完全无视风险甚至乐于冒险，这也不违背公理 1 至公理 6。下面就对这些行为加以分类并给出精确的定义。

就像我们在定义 2.3 之后介绍的那样，一个 $\mathcal{G}$ 的 VNM 效用函数完全由结果集 $A$ 的赋值决定，因此，仅仅是个人有关于单赌集合的 VNM 效用函数的特征就能清楚地说明他对所有赌局的偏好。有鉴于此，透过 $\mathcal{G}_S$ 上的 $u$ 的行为便足以掌握一个人对风险的态度。综合所有讨论给出如下定义。

**定义 2.4　风险厌恶、风险中性和风险偏好**

令 $u(\cdot)$ 为个人关于非负水平财富的赌博的 VNM 效用函数，那么对单赌 $g=(p_1\circ w_1,\cdots,p_n\circ w_n)$ 来说，个人是：

1. 关于 $g$ 是风险厌恶的，如果 $u(E(g))>u(g)$；
2. 关于 $g$ 是风险中性的，如果 $u(E(g))=u(g)$；
3. 关于 $g$ 是风险偏好的，如果 $u(E(g))<u(g)$。

如果对每个非退化的单赌 $g$ 来说[6]，个人关于 $g$ 是风险厌恶的，那么这个人被简单地认为是风险厌恶的（或者出于强调的目的，关于 $\mathcal{G}$ 是风险厌恶的）。类似地，也可以定义风险中性和风险偏好（关于 $\mathcal{G}$）。

> **[注 6]**　对一个单赌来说，如果至少有两种不同的财富水平出现的概率严格为正，则称其为非退化。

每一种对风险的态度都和特定的 VNM 效用函数的性质相对应。在练习题中，我们会要求读者证明，当且仅当 VNM 效用函数在相应的财富区间上是严格凹、线性或者严格凸的时候，行为人对赌博的某个子集就是风险厌恶、风险中性或风险偏好的。

为了帮助你理解，我们来考虑一个只包含有两种结果的单赌：

$$ g\equiv(p\circ w_1,(1-p)\circ w_2) $$

现在假设个人要在两种方案之间选择：一笔等于 $E(g)=pw_1+(1-p)w_2$ 的确定收入，或者赌局本身。两种选择的评价如下：

$$ u(g)=pu(w_1)+(1-p)u(w_2) $$

$$ u(E(g))=u(pw_1+(1-p)w_2) $$

现在看一下图 2—6。在 $R=(w_1,u(w_1))$ 和 $S=(w_2,u(w_2))$ 两点之间有一条弦，上面是这两点的凸组合，$T=pR+(1-p)S$。（你要相信）$T$ 的横、纵坐标必为 $E(g)$ 和 $u(g)$，于是我们可以利用函数 $u(w)$ 在纵轴上确定 $u(E(g))$ 的位置。图 2—6 中的 VNM 效用函数在特定的财富水平区间是严格凹向“财富轴”的。如你所见，$u(E(g))>u(g)$，表明个体是一个风险厌恶者。

在图 2—6 中，个体偏好一笔确定性的收入 $E(g)$ 而不是赌局 $g$ 本身，但是我们可以向他提供一笔确定性的财富，使消费者认为它和赌局 $g$ 无差异。我们把这笔财富叫做赌局 $g$ 的确定性等价（certainty equivalent）。当一个人是风险厌恶者且严格偏好更多而非更少的钱的时候，很容易证明确定性等价要少于赌局的期望值，课后练习题会让你证明这一点。实际上，风险厌恶者愿意“付出”一笔正的财富来避免赌局所包含的内在风险，风险溢价（或风险升水）衡量了这种避险的支付意愿的大小。图 2—6 给出了确定性等价和风险溢价，二者的定义如下。

![图 2—6　风险厌恶和 VNM 效用函数的严格凹性](../images/chapter02/fig2-6-risk-aversion.png)

*图 2—6　风险厌恶和 VNM 效用函数的严格凹性*

**定义 2.5　确定性等价和风险溢价**

关于财富水平的任意单赌的确定性等价 $CE$ 是一笔确定性的财富，它使得 $u(g)\equiv u(CE)$；风险溢价 $P$ 是这样一笔财富，使得 $u(g)\equiv u(E(g)-P)$，进而明显有 $P\equiv E(g)-CE$。

**例题 2.5**　假设 $u(w)\equiv\ln(w)$，这是一个关于财富的严格凹函数，个体是风险厌恶的，令 $g$ 为输、赢一笔财富 $h$ 各有 50% 的赌局，个体的初始财富水平为 $w_0$：

$$ g\equiv((1/2)\circ(w_0+h),(1/2)\circ(w_0-h)) $$

我们注意到 $E(g)=w_0$，$g$ 的确定性等价必须满足：

$$ \ln(CE)=(1/2)\ln(w_0+h)+(1/2)\ln(w_0-h)=\ln((w_0^2-h^2)^{1/2}) $$

因此，$CE=(w_0^2-h^2)^{1/2}<E(g)$，并且 $P=w_0-(w_0^2-h^2)^{1/2}>0$。□

很多时候，我们不但想知道某人的风险态度，还想知道他对风险厌恶到了什么程度。理想的情况是，能有一个概括性的指标让我们比较不同个体的风险厌恶程度并估计出个人的风险厌恶程度和财富水平的关系。由于风险厌恶等价于 VNM 效用函数关于财富水平的凹性，二阶导数 $u''(w)$ 主要衡量了函数的“曲率”，它看起来就是这个指标的不二选择。我们会认为，导数的绝对值越大，风险厌恶程度就越高。

但天不遂人愿，虽然二阶导数的符号给出了个体对风险的态度（风险厌恶、风险偏好或风险中性），可它的大小毫无意义。定理 2.8 说明 VNM 效用函数对仿射变换是唯一的，这意味着对任意给定的偏好而言，将 $u(\cdot)$ 乘以一个恰当的正常数，就能得到任意大小的二阶导数。基于诸如此类的想法，阿罗（Arrow，1970）和普拉特（Pratt，1964）给出了如下风险测度的指标。

**定义 2.6　绝对风险厌恶的阿罗-普拉特测度**

绝对风险厌恶的阿罗-普拉特测度由下式给出：

$$ R_a(w)\equiv-\frac{u''(w)}{u'(w)} $$

需要注意的是，这个指标的符号简单直接地给出了个体对风险的基本态度：$R_a(w)$ 为正、负或零，分别意味着行为人是风险厌恶、风险偏好或者是风险中性的个体。效用函数任何正仿射变换都不会改变指标的意义：加上一个常数既不影响分子也不影响分母；乘以一个正常数会同时改变分子和分母，但它们的比率不变。

为了说明阿罗-普拉特风险测度的效力，我们现在将说明，指标值越大的人，在实际行为的某个方面会呈现出越厌恶风险的特征：他们的确定性等价更低，并且愿意接受较小的赌局。

要明白这一点，假设有两个消费者 1 和 2，他们的 VNM 效用函数分别是 $u(w)$ 和 $v(w)$，其中的财富水平 $w$ 可以取任意非负的数值。现在假设，在每个财富水平 $w$，消费者 1 的（风险厌恶的）阿罗-普拉特测度值都大于消费者 2，即

$$ R_a^1(w)=-\frac{u''(w)}{u'(w)}>-\frac{v''(w)}{v'(w)}=R_a^2(w)\quad w\ge 0 \tag{2.12} $$

其中，我们假设 $u'$，$v'$ 都始终严格为正。

为了使分析简化，假设 $v(w)$ 可以取 $[0,+\infty)$ 上的所有值。这样我们可以按照如下方式定义 $h:[0,+\infty)\to\mathbb{R}$：

$$ h(x)=u(v^{-1}(x))\quad x\ge 0 \tag{2.13} $$

因此，$h$ 沿袭了 $u$，$v$ 的二阶可微的性质，对所有的 $x>0$，有：

$$ h'(x)=\frac{u'(v^{-1}(x))}{v'(v^{-1}(x))}>0\text{，以及} $$

$$ h''(x)=\frac{u'(v^{-1}(x))[u''(v^{-1}(x))/u'(v^{-1}(x))-v''(v^{-1}(x))/v'(v^{-1}(x))]}{[v'(v^{-1}(x))]^2}<0 $$

其中第一个不等式成立是因为 $u'$，$v'>0$，第二个不等式源于（2.12），因此，$h$ 是一个严格递增且严格凹的函数。

现在考虑一个有关财富水平的赌局 $(p_1\circ w_1,\cdots,p_n\circ w_n)$，利用（2.13）以及 $h$ 严格凹这一事实，我们可以证明，消费者 1 关于这场赌局的确定性等价要小于消费者 2。

要明白这一点，令 $\tilde{w}_i$ 表示消费者 $i$ 关于这场赌局的确定性等价，即

$$ \sum_{i=1}^{n}p_iu(w_i)=u(\tilde{w}_1) \tag{2.14} $$

$$ \sum_{i=1}^{n}p_iv(w_i)=v(\tilde{w}_2) \tag{2.15} $$

我们想证明 $\tilde{w}_1<\tilde{w}_2$。

令（2.13）中的 $x=v(w)$，并利用（2.14）：

$$ \begin{aligned} u(\tilde{w}_1)&=\sum_{i=1}^{n}p_ih(v(w_i))\\ &<h\left(\sum_{i=1}^{n}p_iv(w_i)\right)\\ &=h(v(\tilde{w}_2))\\ &=u(\tilde{w}_2) \end{aligned} $$

其中的不等式被称作是詹森不等式（Jensen's inequality），它源于 $h$ 严格凹这一事实；后两个等式分别源自（2.15）和（2.13）。这样的话，$u(\tilde{w}_1)<u(\tilde{w}_2)$，使得由于 $u$ 严格递增，所以有 $\tilde{w}_1<\tilde{w}_2$，这正是我们想要的结果。

我们可以得到如下结论：对任意给定的赌局来说，消费者 1 的确定性等价都要小于消费者 2。有鉴于此，如果消费者 1、2 的初始财富水平相同，那么消费者 2（整体阿罗-普拉特测度极低的人）能接受所有消费者 1 所参与的赌局（你自己证明），也就是说，消费者 1 所能参与的赌局要少于消费者 2。

最后需要注意的是，在刚刚的论证过程中，我们也说明了从下面这个角度来说，（2.12）意味着消费者 1 的 VNM 效用函数比消费者 2 的凹一些（再次令（2.13）中的 $x=v(w)$）：

$$ u(w)=h(v(w))\quad w\ge 0 \tag{2.16} $$

和你想的一样，这里的 $h$ 是一个严格凹的函数，于是，根据（2.16），$u$ 是一个关于 $v$ 的“凹转换”，这个观点的另一种表示方法是消费者 1 比消费者 2 更厌恶风险。

$R_a(w)$ 只是一个局部的风险厌恶测度，所以它可能会随着财富水平的不同而有所变化。的确，人们通常认为一个人对风险的态度及其阿罗-普拉特测度会随着财富水平（以一种“能感觉到”的方式）而变化。阿罗根据 $R_a(w)$ 和财富之间的关系提出了一个简单的 VNM 效用函数（或者效用函数的部分）分类方法，直观上来看，如果 $R_a(w)$ 在某个财富区间上随着财富的增加是不变、递减或递增，那么 VNM 效用函数在该财富区间上就分别是绝对风险厌恶不变、递减或递增的。

递减的绝对风险厌恶（DARA）往往施加一种合理的限制，在绝对风险厌恶不变的情况下，人们不会在财富水平较高的时候接受一个小的赌局，而在绝对风险厌恶递增的时候，我们的行为会有些奇怪：财富越多，越不愿意接受小赌局。DARA 所施加的约束看似有理，它要求个人在财富水平高的阶段愿意接受的风险也增加。

**例题 2.6**　考虑这样一个投资者，他必须要决定将自己初始财富 $w$ 中的一部分投资于风险资产，风险资产的收益率或正或负，概率为 $p_i$，$i=1,\cdots,n$。如果 $\beta$ 代表投资与这种资产的财富数量，那么第 $i$ 种结果下的最终财富水平为 $(w-\beta)+(1+r_i)\beta=w+\beta r_i$。投资者的问题是选择一个使财富的期望效应达到最大的 $\beta$，这个单变量的最优化问题可以写成如下形式：

$$ \max_{\beta}\sum_{i=1}^{n}p_iu(w+\beta r_i)\quad\text{s.t.}\quad 0\le\beta\le w \tag{E.1} $$

我们先来确定一个风险厌恶者不投资于风险资产的条件。此时，（E.1）中的目标函数在 $\beta^*=0$ 的位置达到最大，因此会有一个角解，一阶导数在此处一定是非递增的。将（E.1）的期望效用对 $\beta$ 求微分，然后求出它在 $\beta^*=0$ 时的值，必有：

$$ \sum_{i=1}^{n}p_iu'(w+\beta^*r_i)r_i=u'(w)\sum_{i=1}^{n}p_ir_i\le 0 $$

等式右侧的求和部分恰好是风险资产的期望收益。由于 $u'(w)$ 一定为正，所以期望收益一定是非负的。很容易证明 $u$ 关于财富是凹的，这足以确保（E.1）关于 $\beta$ 也是凹的，这样我们就可以得出：当且仅当风险资产的期望收益非正的时候，一位风险厌恶者是绝对不会投资于这种资产的。换句话说，如果风险资产的期望收益严格为正，风险厌恶者总是愿意将某些财富投资于风险资产。

现在假设风险资产的期望收益为正，如前所见，这意味着我们可以将 $\beta^*=0$ 的情况排除掉。令 $\beta^*<w$，（E.1）存在内解的一阶条件和二阶条件告诉我们：

$$ \sum_{i=1}^{n}p_iu'(w+\beta^*r_i)r_i=0 \tag{E.2} $$

以及

$$ \sum_{i=1}^{n}p_iu''(w+\beta^*r_i)r_i^2<0 \tag{E.3} $$

由于投资者是风险厌恶的，所以（E.3）会取严格的不等式。

接下来的问题是，随着财富的增加，投资于风险资产的财富数量有何变化？因果式的经验主义（casual empiricism）提供的答案是，“财富数量也会增加”。比如，风险资产是“正常品”而非“低档品”，我们将会在 DARA 的情形下说明原因。令 $\beta^*$ 为 $w$ 的函数，将（E.2）对 $w$ 微分，有：

$$ \frac{\mathrm{d}\beta^*}{\mathrm{d}w}=\frac{-\sum_{i=1}^{n}p_iu''(w+\beta^*r_i)r_i}{\sum_{i=1}^{n}p_iu''(w+\beta^*r_i)r_i^2} \tag{E.4} $$

风险厌恶意味着（E.4）中的分母是负的，所以只有在分子也取负值的时候风险资产才是“正常品”，DARA 足以保证这一点。

想了解个中原因，需要留意一下 $R_a(w+\beta^*r_i)$ 的定义，它意味着：

$$ -u''(w+\beta^*r_i)r_i\equiv R_a(w+\beta^*r_i)r_iu'(w+\beta^*r_i),\quad i=1,\cdots,n \tag{E.5} $$

在 DARA 条件下，只要 $r_i>0$，就有 $R_a(w)>R_a(w+\beta^*r_i)$；反之，只要 $r_i<0$，则 $R_a(w)<R_a(w+\beta^*r_i)$。不等式两边同时乘以 $r_i$，在这两种情况下有：

$$ R_a(w)r_i>R_a(w+\beta^*r_i)r_i,\quad i=1,\cdots,n \tag{E.6} $$

用 $R_a(w)$ 替换（E.5）中的 $R_a(w+\beta^*r_i)$ 并结合（E.6），得：

$$ -u''(w+\beta^*r_i)r_i<R_a(w)r_iu'(w+\beta^*r_i),\quad i=1,\cdots,n $$

最后，两侧取期望值，得：

$$ -\sum_{i=1}^{n}p_iu''(w+\beta^*r_i)r_i<R_a(w)\sum_{i=1}^{n}p_ir_iu'(w+\beta^*r_i)=0 \tag{E.7} $$

式中的后一个等式源于（E.2）。

因此，当一个人的行为呈现出 DARA 的特性时，（E.4）为正，并且随着财富的增加，他会把更多的财富投资于风险资产。□

**例题 2.7**　一名风险厌恶者的初始财富水平为 $w_0$，VNM 效用函数为 $u(\cdot)$，他必须决定是否要购买车辆险以及购买多少车辆险。出现事故并损失 $L$ 美元的概率是 $\alpha\in(0,1)$。他会买多少钱的车辆险？

答案无疑和保险的价格有关。假设保险的价格是公平的，也就是保险公司的期望利润为零。现在，如果 $\rho$ 代表 1 美元保险的价格，保险公司卖 1 美元保险的期望利润（假设成本是 0）是 $\alpha(\rho-1)+(1-\alpha)\rho$，令这个式子等于 0，这意味着 $\rho=\alpha$。

那么在保险的价格为 $\alpha$ 的时候，一个厌恶风险的人应该购买多少保险呢？鉴于他是个效用最大化者，所以他所选择的保险数量 $x$ 将使期望效用达到最大：

$$ \alpha u(w_0-\alpha x-L+x)+(1-\alpha)u(w_0-\alpha x) \tag{E.1} $$

将（E.1）对 $x$ 微分并令结果等于 0，有：

$$ (1-\alpha)\alpha u'(w_0-\alpha x-L+x)-\alpha(1-\alpha)u'(w_0-\alpha x)=0 $$

将上式两侧除以 $(1-\alpha)\alpha$ 得：

$$ u'(w_0-\alpha x-L+x)=u'(w_0-\alpha x) $$

由于个人是一个风险厌恶者，$u''<0$，财富的边际效用严格递减。因此，前面的有关财富边际效用的等式也就蕴含着财富水平自身的等式，即

$$ w_0-\alpha x-L+x=w_0-\alpha x $$

这又意味着：

$$ x=L $$

所以，如果现实的保险是公平的，风险厌恶者会采取完全保险的方式来规避风险。需要注意的是，在最优位置，无论事故发生与否，个人的财富水平始终不变，并且等于 $w_0-\alpha L$。□

## 2.5　练习题

**2.1**　证明：$\mathbf{x}(\mathbf{p},y)$ 的预算平衡性和齐次性从两者互不包含的意义上看是两个互不相关的条件。

**2.2**　假设 $\mathbf{x}(\mathbf{p},y)\in\mathbb{R}^n_+$ 在 $\mathbb{R}^n_{++}$ 上满足预算平衡性和齐次性，证明：对所有的 $(\mathbf{p},y)\in\mathbb{R}^n_{++}$ 而言，有 $\mathbf{s}(\mathbf{p},y)\cdot\mathbf{p}=0$，其中 $\mathbf{s}(\mathbf{p},y)$ 表示 $\mathbf{x}(\mathbf{p},y)$ 的斯勒茨基伴随矩阵。

**2.3**　如果消费者的间接效用函数具有如下形式：$v(\mathbf{p},y)=yp_1^\alpha p_2^\beta$，其中 $\alpha$，$\beta$ 都是负数，请推导出该消费者的直接效用函数。

**2.4**　假设函数 $e(\mathbf{p},u)\in\mathbb{R}_+$ 不一定为支出函数，$\mathbf{x}(\mathbf{p},y)\in\mathbb{R}^n_+$ 也不一定是一个需求函数，它们都满足 2.2 节给出的偏微分方程组，证明：

（a）如果 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性，那么 $e(\mathbf{p},u)$ 关于 $\mathbf{p}$ 必定是一阶齐次的；

（b）如果 $e(\mathbf{p},u)$ 关于 $\mathbf{p}$ 是一阶齐次的，并且随着 $u$ 的变化它总是取非负的值，那么，$\mathbf{x}(\mathbf{p},y)$ 关于 $(\mathbf{p},y)$ 必定是零阶齐次的。

**2.5**　考虑例题 2.3 末的解 $e(\mathbf{p},u)=u p_1^{\beta_1}p_2^{\beta_2}p_3^{\beta_3}$。

（a）根据关系式 $e(\mathbf{p},v(\mathbf{p},y))=y$ 推导出间接效用函数并验证罗伊等式；

（b）利用定理 2.1 证明中的构建方式推导出生成 $e(\mathbf{p},u)$ 的效用函数，证明该效用函数生成了例题 2.3 中的需求函数。

**2.6**　某消费者的支出函数是 $e(p_1,p_2,u)=up_1p_2/(p_1+p_2)$，求出理性化其需求行为的直接效用函数 $u(x_1,x_2)$。

**2.7**　当效用函数是柯布-道格拉斯形式 $u(x_1,x_2)=Ax_1^\alpha x_2^{1-\alpha}$，$0<\alpha<1$）的时候，推导出消费者的反需求函数 $p_1(x_1,x_2)$ 和 $p_2(x_1,x_2)$。

**2.8**　消费者以价格 $\mathbf{p}^i$，$i=0,1$ 购买商品组合 $\mathbf{x}^i$。在下列情形中，哪种选择满足 WARP：

（a）$\mathbf{p}^0=(1,3)$，$\mathbf{x}^0=(4,2)$；$\mathbf{p}^1=(3,5)$，$\mathbf{x}^1=(3,1)$；

（b）$\mathbf{p}^0=(1,6)$，$\mathbf{x}^0=(10,5)$；$\mathbf{p}^1=(3,5)$，$\mathbf{x}^1=(8,4)$；

（c）$\mathbf{p}^0=(1,2)$，$\mathbf{x}^0=(3,1)$；$\mathbf{p}^1=(2,2)$，$\mathbf{x}^1=(1,2)$；

（d）$\mathbf{p}^0=(2,6)$，$\mathbf{x}^0=(20,10)$；$\mathbf{p}^1=(3,5)$，$\mathbf{x}^1=(18,4)$。

**2.9**　假设只有两种商品，消费者的选择函数 $\mathbf{x}(\mathbf{p},y)$ 满足预算平衡性，$\mathbf{p}\cdot\mathbf{x}(\mathbf{p},y)=y\quad\forall(\mathbf{p},y)$。证明下列结果论：

（a）如果 $\mathbf{x}(\mathbf{p},y)$ 关于 $(\mathbf{p},y)$ 是零阶齐次的，则该函数的斯勒茨基伴随矩阵是对称的；

（b）如果 $\mathbf{x}(\mathbf{p},y)$ 满足 WARP，则“显示偏好”关系 $R$ 不存在非传递性的循环（根据定义，当且仅当 $\mathbf{x}^1$ 显示偏好 $\mathbf{x}^2$ 的时候，有 $\mathbf{x}^1R\mathbf{x}^2$）。

**2.10**　希克斯（Hicks，1956）用下面的例子来说明在两种以上商品情形下，WARP 不可能得出传递性的显示偏好，消费者在价格 $\mathbf{p}^i$，$i=0,1,2$ 下购买商品组合 $\mathbf{x}^i$，其中：

$$ \mathbf{p}^0=\begin{pmatrix}1\\1\\2\end{pmatrix}\qquad\mathbf{x}^0=\begin{pmatrix}5\\19\\9\end{pmatrix} $$

$$ \mathbf{p}^1=\begin{pmatrix}1\\1\\1\end{pmatrix}\qquad\mathbf{x}^1=\begin{pmatrix}12\\12\\12\end{pmatrix} $$

$$ \mathbf{p}^2=\begin{pmatrix}1\\2\\1\end{pmatrix}\qquad\mathbf{x}^2=\begin{pmatrix}27\\11\\1\end{pmatrix} $$

（a）说明这些数据满足 WARP。比较所有可能的商品配对，说明每种情况下配对中的某个组合显示偏好于其他组合；

（b）找出显示偏好中的非传递性。

**2.11**　证明：如果消费者选择某个组合来最大化严格拟凹且严格递增的效用函数，那么其需求行为满足 SARP。

**2.12**　本题将引导你完成对 Afriat 定理的一个简单证明。假设我们观察到一位消费者的行为是，在价格向量 $\mathbf{p}^1$ 时的消费组合为 $\mathbf{x}^1$，在价格向量 $\mathbf{p}^2$ 时的消费组合为 $\mathbf{x}^2$，$\cdots$，在价格向量 $\mathbf{p}^K$ 时的消费组合为 $\mathbf{x}^K$，这就产生了一个有限的数据集合 $D=\{(\mathbf{x}^1,\mathbf{p}^1),(\mathbf{x}^2,\mathbf{p}^2),\cdots,(\mathbf{x}^K,\mathbf{p}^K)\}$。如果对 $D$ 中各点的一个有限序列 $((\mathbf{x}^{k_1},\mathbf{p}^{k_1}),(\mathbf{x}^{k_2},\mathbf{p}^{k_2}),\cdots,(\mathbf{x}^{k_m},\mathbf{p}^{k_m}))$ 而言，倘若 $\mathbf{p}^{k_1}\cdot\mathbf{x}^{k_1}\ge\mathbf{p}^{k_1}\cdot\mathbf{x}^{k_2}$，$\mathbf{p}^{k_2}\cdot\mathbf{x}^{k_2}\ge\mathbf{p}^{k_2}\cdot\mathbf{x}^{k_3}$，$\cdots$，$\mathbf{p}^{k_{m-1}}\cdot\mathbf{x}^{k_{m-1}}\ge\mathbf{p}^{k_{m-1}}\cdot\mathbf{x}^{k_m}$，我们说这个消费者的行为在集合 $D$ 上满足 GARP，且 $\mathbf{p}^{k_m}\cdot\mathbf{x}^{k_m}\le\mathbf{p}^{k_m}\cdot\mathbf{x}^{k_1}$。

换句话说，只要 $\mathbf{x}^{k_1}$ 显示偏好于 $\mathbf{x}^{k_2}$，而 $\mathbf{x}^{k_2}$ 显示偏好于 $\mathbf{x}^{k_3}$，$\cdots$，$\mathbf{x}^{k_{m-1}}$ 显示偏好于 $\mathbf{x}^{k_m}$，但消费者选择了 $\mathbf{x}^{k_m}$，这就说明 $\mathbf{x}^{k_1}$ 至少和 $\mathbf{x}^{k_m}$ 一样贵，这个时候 GARP 成立（注意，SARP 是很强的公理，它要求 $\mathbf{x}^{k_1}$ 比 $\mathbf{x}^{k_m}$ 更贵）。

我们始终假设消费者的选择行为在数据集合 $D=\{(\mathbf{x}^1,\mathbf{p}^1),(\mathbf{x}^2,\mathbf{p}^2),\cdots,(\mathbf{x}^K,\mathbf{p}^K)\}$ 上满足 GARP，而且对每一个 $k=1,\cdots,K$ 而言，$\mathbf{p}^k\in\mathbb{R}^n_{++}$。

就每一个 $k=1,\cdots,n$，定义：

$$ \varphi(\mathbf{x}^k)=\min_{k_1,\cdots,k_m}\mathbf{p}^{k_1}\cdot(\mathbf{x}^{k_2}-\mathbf{x}^{k_1})+\mathbf{p}^{k_2}\cdot(\mathbf{x}^{k_3}-\mathbf{x}^{k_2})+\cdots+\mathbf{p}^{k_m}\cdot(\mathbf{x}^k-\mathbf{x}^{k_m}) $$

式中对所有不同的要素 $\{1,2,\cdots,K\}$ 的序列 $k_1,\cdots,k_m$ 求最小值，使得对每个 $j=1,2,\cdots,m-1$ 来说有 $\mathbf{p}^{k_j}\cdot(\mathbf{x}^{k_{j+1}}-\mathbf{x}^{k_j})\le 0$，并且使得 $\mathbf{p}^{k_m}\cdot(\mathbf{x}^k-\mathbf{x}^{k_m})\le 0$。需要注意的是，至少存在一个这样的序列，即该“序列”只包括一个数 $k_1=k$。还要注意的是，由于集合中的元素各不相同，因此它们构成的此类序列是数量有限的，因此，最小值始终存在。

（a）证明：对所有的 $k,j\in\{1,\cdots,K\}$ 来说，只要 $\mathbf{p}^j\cdot\mathbf{x}^k\le\mathbf{p}^j\cdot\mathbf{x}^j$，就有 $\varphi(\mathbf{x}^k)\le\varphi(\mathbf{x}^j)+\mathbf{p}^j\cdot(\mathbf{x}^k-\mathbf{x}^j)$。我们接下来用非正函数 $\varphi(\cdot)$ 来定义一个效用函数 $u:\mathbb{R}^n_+\to\mathbb{R}$。

对每个 $\mathbf{x}\in\mathbb{R}^n_+$ 和 $k\in\{1,\cdots,K\}$，使得 $\mathbf{p}^k\cdot(\mathbf{x}-\mathbf{x}^k)\le 0$，按如下方式来定义 $u(\mathbf{x})\le 0$：

$$ u(\mathbf{x})=\min_k\left(\varphi(\mathbf{x}^k)+\mathbf{p}^k\cdot(\mathbf{x}-\mathbf{x}^k)\right) $$

对每个 $\mathbf{x}\in\mathbb{R}^n_+$ 和 $k\in\{1,\cdots,K\}$，使得 $\mathbf{p}^k\cdot(\mathbf{x}-\mathbf{x}^k)>0$，按如下方式来定义 $u(\mathbf{x})>0$：

$$ u(\mathbf{x})=x_1+\cdots+x_n $$

（b）证明：对每个 $k\in\{1,\cdots,K\}$ 来说，$u(\mathbf{x}^k)=\varphi(\mathbf{x}^k)$。

（c）证明：$u(\cdot)$ 是严格递增的，也就是说，当 $\mathbf{x}'$ 的坐标不小于 $\mathbf{x}$ 的时候，并且前者中至少有一个坐标严格大于后者，则 $u(\mathbf{x}')>u(\mathbf{x})$。

（d）证明：对每个 $k\in\{1,\cdots,K\}$ 和每个 $\mathbf{x}\in\mathbb{R}^n_+$ 而言，如果 $\mathbf{p}^k\cdot\mathbf{x}\le\mathbf{p}^k\cdot\mathbf{x}^k$，则 $u(\mathbf{x})\le u(\mathbf{x}^k)$，进而根据（c）有，“如果第一个不等式是严格的，那么第二个不等式也是严格的”。

（e）证明 $u(\cdot)$ 是拟凹的。

将（a）至（e）放在一起，它们证明了：如果一个有限的数据集满足 GARP，当前价格下，消费者所选的组合是所有支出小于和等于它的组合中能使消费者效用最大化的那个，从这个意义上来说，就存在一个严格递增且拟凹的效用函数将数据理性化（Afriat 定理证明了效用函数可以被设定成是连续的和凹的）。

（f）证明其逆命题。也就是，假设一个严格递增的效用函数理性化了数据集，证明这个消费者的行为在该数据集上满足 GARP。

**2.13**　回答如下问题：

（a）假设一个选择函数 $\mathbf{x}(\mathbf{p},y)\in\mathbb{R}^n_+$ 关于 $(\mathbf{p},y)$ 是零阶齐次的，证明：存在一个 $(\mathbf{p},y)$，当且仅当它在 $\{(\mathbf{p},1)\mid\mathbf{p}\in\mathbb{R}^n_{++}\}$ 上被满足时，WARP 也将被满足。

（b）假设一个选择函数 $\mathbf{x}(\mathbf{p},y)\in\mathbb{R}^n_+$ 满足齐次性和预算平衡性，再假设只要 $\mathbf{p}^1$ 和 $\mathbf{p}^0$ 不成比例，就有 $(\mathbf{p}^1)^T\mathbf{s}(\mathbf{p}^0,y)\mathbf{p}^1<0$。证明 $\mathbf{x}(\mathbf{p},y)$ 满足 WARP。

**2.14**　考虑一个资产防盗的问题。资产的价值是 $D$ 美元，保险费是每年 $I$ 美元，被盗的概率是 $p$，与风险状态相关的集合 $A$ 中有四种结果。参加保险还是不参加保险类似在两个赌局间进行选择，每个都包含 $A$ 中的全部四种结果，其差别只体现在每种结果出现的概率上。

**2.15**　我们假设结果集 $A$ 由 $n$ 个有限的要素组成。证明只要 $n\ge 2$，空间 $\mathcal{G}$ 就总是包含无限个要素。

**2.16**　利用公理 1 和公理 2，证明：在任何有限的结果集 $A$ 中，$A=\{a_1,\cdots,a_n\}$，只要 $n\ge 1$，则该集合中至少存在一个最好的结果和一个最差的结果。

**2.17**　令 $A=\{a_1,a_2,a_3\}$，其中 $a_1\succ a_2\succ a_3$，赌局 $g$ 确定性地提供 $a_2$。证明：如果 $g\sim(\alpha\circ a_1,(1-\alpha)\circ a_3)$，则 $\alpha$ 一定严格地介于 0 到 1 之间。

**2.18**　本章前言，对外出狩猎的猎人来说，死亡是外出最差的结果，但和万无一失的情况相比，冒点死亡的风险更受猎人们的偏好。给出猎人外出狩猎的结果集，并证明该行为违背了公理 3 和公理 4。

**2.19**　公理 3 断言，对于 $\mathcal{G}$ 中的任意一个赌局，总存在一个无差异的概率。证明：对于任意的 $g\in\mathcal{G}$ 而言，利用公理 4 证明这个无差异的概率是唯一的。

**2.20**　考虑如下有关消费者对赌博偏好的“独立性公理”：如果

$$ (p_1\circ a_1,\cdots,p_n\circ a_n)\sim(q_1\circ a_1,\cdots,q_n\circ a_n) $$

那么对于每一个 $\alpha\in[0,1]$ 和每个单赌 $(r_1\circ a_1,\cdots,r_n\circ a_n)$ 来说，

$$ ((\alpha p_1+(1-\alpha)r_1)\circ a_1,\cdots,(\alpha p_n+(1-\alpha)r_n)\circ a_n)\sim((\alpha q_1+(1-\alpha)r_1)\circ a_1,\cdots,(\alpha q_n+(1-\alpha)r_n)\circ a_n) $$

（注意，这个公理说的是，当我们用同样的方法将两个赌局中的一个拿出来与第三个赌局组合成一个新的赌局的时候，个人对这两个新赌局的排序与第三个赌局无关。）说明这个公理源于公理 5 和公理 6。

**2.21**　利用书中有关风险厌恶的定义，证明：当且仅当个人的 VNM 效用函数在 $\mathbb{R}_+$ 上严格凹的时候，他对涉及非负财富水平的赌局才是风险厌恶的。

**2.22**　假设有关 $\mathcal{G}$ 中赌局的偏好关系 $\succsim$ 是一种二元关系，满足公理 2、3 和 4，证明这种关系也满足公理 1。

**2.23**　令 $u$，$v$ 代表关于赌博 $\mathcal{G}$ 的偏好关系的效用函数（不一定是 VNM）。证明：当且仅当对所有两两不同的赌局 $g_1$，$g_2$，$g_3\in\mathcal{G}$，存在如下关系式的时候：

$$ \frac{u(g^1)-u(g^2)}{u(g^2)-u(g^3)}=\frac{v(g^1)-v(g^2)}{v(g^2)-v(g^3)} $$

我们说 $v$ 是 $u$ 的正反射变换。

**2.24**　重新考虑例题 2.7，说明当保险的单价 $\rho$ 超过事故发生的概率 $\alpha$ 时，个人不会购买完全的保险。

**2.25**　考虑一个二次的 VNM 效用函数 $U(w)=a+bw+cw^2$。

（a）如果该函数反映了风险厌恶的情况，需要对参数 $a$，$b$，$c$ 施加哪些限制？

（b）一个二次 VNM 效用函数在财富上的定义域是什么？

（c）给定一个赌局

$$ g=((1/2)\circ(w+h),(1/2)\circ(w-h)) $$

说明 $CE<E(g)$ 并且 $P>0$。

（d）在函数满足（a）中的条件下，说明该函数不可能表示递减的绝对风险厌恶的偏好。

**2.26**　令 $u(w)=-(b-w)^c$，要保证 $u(w)$ 严格递增和严格凹的话，需要对 $w$，$b$，$c$ 施加哪些限制？证明在符合这些条件的时候，$u(w)$ 表现出递增的绝对风险厌恶。

**2.27**　说明，对 $\beta>0$ 而言，VNM 效用函数 $u(w)=\alpha+\beta\ln(w)$ 表现出递减的绝对风险厌恶。

**2.28**　令 $u(x_1,x_2)=\ln(x_1)2\ln(x_2)$，如果 $p_1=p_2=1$，当向这个人提供一个关于不同收入结果的赌局时，他是风险偏好、风险中性还是风险厌恶的？

**2.29**　利用风险厌恶、确定性等价以及风险溢价的概念，证明对所有的 $g\in\mathcal{G}$ 来说，$CE<E(g)$（或 $P>0$）是风险厌恶的必要和充分条件。

**2.30**　证明：一个认是风险中性的，当且仅当：

（a）VNM 效用函数关于财富水平是线性的；

（b）对所有的 $g\in\mathcal{G}$，$CE=E(g)$[7]；

（c）对所有的 $g\in\mathcal{G}$，$P=0$。

对风险偏好者来说，三个等价的充要条件是什么？

> **[注 7]**　原书为 $C=e(g)$，疑有误。——译者注

**2.31**　证明：对于任意的 VNM 效用函数来说，$u'''(w)>0$ 是 DARA 的必要但非充分条件。

**2.32**　如果一个 VNM 效用函数呈现出不变的绝对风险厌恶，故而对所有的 $w$，有 $R_a(w)=\alpha$，它应该有怎样的形式呢？

**2.33**　假设消费者对有关财富的赌局的偏好可以由一个二阶可微的 VNM 效用函数来表示。证明：当且仅当他的效用函数表现出固定的绝对风险厌恶的情况下，消费者对赌局的偏好才同他的初始财富水平无关。

**2.34**　阿罗和普拉特提供了另一个有关风险厌恶的测度叫做相对风险厌恶指数（relative risk aversion measure），$R_r(w)\equiv R_a(w)w$。从什么意义上看，$R_r(w)$ 是一个“弹性”？如果 $u(w)$ 表现出固定的相对风险厌恶，函数一定会表现为何种形式？

**2.35**　一位投资者必须要决定将初始财富的一部分分配于风险资产，收益率 $r$ 未知，每种结果 $r_i$ 出现的概率为 $p_i$，$i=1,\cdots,n$。利用例题 2.6 的思路，证明：如果投资者的偏好表现出递增的绝对风险厌恶，那么风险资产就一定是“低档品”。

**2.36**　令 $S^i$ 为获胜的全部概率的集合，使得个体 $i$ 会接受一场输赢一笔小钱 $h$ 的赌局。说明对任意两个人 $i$，$j$ 来说，$R_a^i(w)>R_a^j(w)$，一定有 $S^i\subset S^j$。结论是，一个人越是厌恶风险，他所能接受的赌博的集合就越小。

**2.37**　一个可以活无限期的行为人必须就终生的消费设定一个计划。令 $x_t$ 表示 $t$ 期的消费支出，$y_t$ 表示 $t$ 期的期望收入，市场利率 $r>0$，行为人可以按照这个利率随意进行借贷。行为人的跨期效用函数采取的是加法可分的形式：

$$ u^*(x_0,x_1,x_2,\cdots)=\sum_{t=0}^{\infty}\beta^t u(x_t) $$

式中的 $u(x)$ 是递增和严格凹的，$0<\beta<1$。跨期的预算约束要求支出的现值不能超过收入的现值：

$$ \sum_{t=0}^{\infty}\left(\frac{1}{1+r}\right)^t x_t\le\sum_{t=0}^{\infty}\left(\frac{1}{1+r}\right)^t y_t $$

（a）你如何解释参数 $\beta$？

（b）写出 $t$ 期最优消费选择的一阶条件。

（c）假设其他时期的消费固定不变，画出关于 $x_t$ 和 $x_{t+1}$ 期进行跨期选择的无差异曲线，需要特别留意一下你画的曲线的斜率和曲率。

（d）随着市场利率 $r$ 的变化，$t$ 期的消费有何变化？

（e）证明：任何一期的收入增加都会导致终生效用水平的提高。

（f）如果 $\beta=1/(1+r)$，求出行为人的消费计划。

（g）求出 $\beta>1/(1+r)$ 和 $\beta<1/(1+r)$ 时行为人的消费计划。

**2.38**　考虑上面练习题的一个两时期的版本，其中

$$ u(x_t)=-(1/2)(x_t-2)^2,\quad t=0,1 $$

（a）如果 $y_0=1$，$y_1=1$ 且 $\beta=1/(1+r)$，求出每一期的最优消费，计算出行为人终生所能获得的效用水平。

现在假设行为人知道其一期的收入水平为 $y_0=1$，但不知道下一期的收入是多少，可能很高（$y^H=3/2$），也可能很低（$y^L=1/2$），高收入的概率为 $1/2$。现在他的问题是选择一个初始的消费水平 $x_0$ 来最大化（跨期的）期望效用，如果收入高的话，下一期的消费是 $x^H$，如果收入低的话，下一期的消费就是 $x^L$。

（b）再次假设 $\beta=1/(1+r)$，写出行为人的最优化问题，并求出他的最优消费计划和终生效用水平。

（c）你如何解释（a）和（b）答案之间的异同点。
