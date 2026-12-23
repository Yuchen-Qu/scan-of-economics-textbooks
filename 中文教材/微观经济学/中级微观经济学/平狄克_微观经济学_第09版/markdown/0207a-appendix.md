# 第 7 章附录　生产与成本理论：一种数学的处理方法

本附录提供了对生产和成本的基本理论的数学处理。就像第 4 章附录一样，我们在这里也用拉格朗日乘数法来解决厂商的成本最小化问题。

## 成本最小化

厂商理论基于以下假设：厂商选择生产过程中的投入，以使生产成本最小化。假如有两种投入：资本（$K$）和劳动（$L$），生产函数 $F(K,L)$ 表示每一可能的要素组合条件下所能生产的最大产出。我们假定生产过程中的每种要素均有大于 0 且递减的边际产出。将资本的边际产出 $MP_K(K,L)$ 和劳动的边际产出 $MP_L(K,L)$ 分别表示如下：

$$MP_K(K,L)=\frac{\partial F(K,L)}{\partial K}>0,\quad\frac{\partial^2 F(K,L)}{\partial K^2}<0$$

$$MP_L(K,L)=\frac{\partial F(K,L)}{\partial L}>0,\quad\frac{\partial^2 F(K,L)}{\partial L^2}<0$$

一个竞争性厂商接受既定的劳动价格 $\omega$ 和资本价格 $r$。那么，成本最小化问题可以写成

$$\min C=\omega L+rK\tag{A7.1}$$

约束条件为生产 $q_0$ 的产出，

$$F(K,L)=q_0\tag{A7.2}$$

其中，$C$ 表示生产给定产出水平 $q_0$ 的成本。

要确定厂商对资本和劳动投入的需求，我们选择在式（A7.2）的约束下使得式（A7.1）最小化的 $K$ 和 $L$ 的值。我们用第 4 章讨论过的方法来求解这个有约束的最优化问题。

第 1 步：构造拉格朗日函数，为两部分之和：（要最小化的）生产成本，以及拉格朗日乘子与厂商面对的产量约束的乘积：

$$\Phi=\omega L+rK-\lambda[F(K,L)-q_0]\tag{A7.3}$$

第 2 步：分别对 $K$、$L$ 和 $\lambda$ 求偏导，并令其等于 0，我们就可得到最小化的必要条件[104]：

$$\begin{aligned} \partial\Phi/\partial K &= r-\lambda MP_K(K,L)=0 \\ \partial\Phi/\partial L &= \omega-\lambda MP_L(K,L)=0 \\ \partial\Phi/\partial\lambda &= q_0-F(K,L)=0 \end{aligned} \tag{A7.4}$$

> **[注 104]**　这些条件对于两种投入为正数的问题来说是必要条件。

第 3 步：一般来说，由这些方程就可以得到最优的 $K$、$L$ 和 $\lambda$。特别地，联立前两个条件，我们得到：

$$\frac{MP_K(K,L)}{r}=\frac{MP_L(K,L)}{\omega}\tag{A7.5}$$

式（A7.5）告诉我们，如果要使成本最小化，厂商必须选择使每种要素的边际产出与要素价格之比相等时的要素投入数量。这同我们在式（7.4）中所使用的条件刚好相同。

最终，我们可以将式（A7.4）中的前两个条件以另一种方式联立，算出拉格朗日乘子：

$$\begin{aligned} r-\lambda MP_K(K,L) &= 0 \Rightarrow \lambda=\frac{r}{MP_K(K,L)} \\ \omega-\lambda MP_L(K,L) &= 0 \Rightarrow \lambda=\frac{\omega}{MP_L(K,L)} \end{aligned} \tag{A7.6}$$

假设产出增加 1 单位。因为资本的边际产出表示资本投入增加 1 单位所引起的产出增加量，所以 $1/MP_K(K,L)$ 表示生产最后 1 单位产出所需的资本。因此，$r/MP_K(K,L)$ 表示通过增加资本投入的方法每增加 1 单位额外产出所需的资本投入的成本增加额。同理，$\omega/MP_L(K,L)$ 表示通过增加劳动投入的方法每增加 1 单位产出的劳动投入的成本增加额。在上述两种情况下，拉格朗日乘子都等于生产的边际成本，因为它告诉我们，如果产出增加 1 单位会使成本增加多少。

## 边际技术替代率

请大家回忆一下，等产量线表示能给厂商带来相同产出水平（比如 $q_0$）的所有投入组合的集合的曲线。因此，条件 $F(K,L)=q_0$ 表示一条等产量线。当投入组合沿等产量线变动时，$F(K,L)$ 的全导数可以给出产出变化，当然结果为 0（也就是说 $\mathrm{d}q=0$）。因此有

$$MP_K(K,L)\mathrm{d}K+MP_L(K,L)\mathrm{d}L=\mathrm{d}q=0\tag{A7.7}$$

整理一下可以得到

$$-\mathrm{d}K/\mathrm{d}L=MRTS_{LK}=MP_L(K,L)/MP_K(K,L)\tag{A7.8}$$

其中，$MRTS_{LK}$ 是劳动与资本之间的边际技术替代率。

现在将式（A7.5）所给出的条件改写，得到

$$MP_L(K,L)/MP_K(K,L)=\omega/r\tag{A7.9}$$

因为式（A7.8）左侧表示等产量线斜率的相反数，所以在等产量线与等成本线的切点，厂商的边际技术替代率（保持产量不变的投入变换）与投入要素的价格比率（表示等成本线的斜率）相等。

我们可以将式（A7.9）再改写一下，从而得到以下结果：

$$MP_L/\omega=MP_K/r\tag{A7.10}$$

式（A7.10）和式（A7.5）等价，它告诉我们，当边际产出经过其要素的单价调整后，所有投入的边际产出相等。

## 生产与成本理论的对偶性

与消费者理论一样，厂商的投入决策也具有对偶性。对 $K$ 和 $L$ 的最优选择，不仅是给定等产量线，选择最低的、与之相切的等成本线的问题，而且是给定等成本线，选择与之相切的、最高的等产量线的问题。假设我们希望花费 $C_0$ 来进行生产。对偶问题要回答的是以成本 $C_0$ 为约束，哪个 $K$ 和 $L$ 的组合能够生产出最多的产出。我们可以看到，求解下列问题的方法体现了对偶的等价性。

$$\max F(K,L)\quad\text{s.t.}\quad\omega L+rK=C_0\tag{A7.11}$$

我们可以用拉格朗日方法求解这个问题：

第 1 步：建立拉格朗日函数：

$$\Phi=F(K,L)-\mu(\omega L+rK-C_0)\tag{A7.12}$$

其中，$\mu$ 是拉格朗日乘子。

第 2 步：对拉格朗日函数关于 $K$，$L$ 和 $\mu$ 求微分，令结果等式等于 0，可得产出最大化的必要条件为：

$$\begin{aligned} \frac{\partial\Phi}{\partial K} &= MP_K(K,L)-\mu r=0 \\ \frac{\partial\Phi}{\partial L} &= MP_L(K,L)-\mu\omega=0 \\ \frac{\partial\Phi}{\partial\lambda} &= \omega L-rK+C_0=0 \end{aligned} \tag{A7.13}$$

第 3 步：用式（A7.13）来解出 $K$ 和 $L$，再结合前两个方程，得到

$$\begin{aligned} \mu &= \frac{MP_K(K,L)}{r} \\ \mu &= \frac{MP_L(K,L)}{\omega} \\ \Rightarrow \frac{MP_K(K,L)}{r} &= \frac{MP_L(K,L)}{\omega} \end{aligned} \tag{A7.14}$$

这与式（A7.5）的结果相同，也就是说，等同于成本最小化的必要条件。

## 柯布-道格拉斯成本函数与生产函数

> **术语｜柯布-道格拉斯生产函数**　柯布-道格拉斯生产函数的形式为 $q=AK^{\alpha}L^{\beta}$，其中，$q$ 是产出水平，$K$ 是资本投入量，$L$ 是劳动投入量，$A$、$\alpha$ 和 $\beta$ 都是正的常数。

给定具体的生产函数 $F(K,L)$，条件式（A7.13）和式（A7.14）可以用来推导出成本函数 $C(q)$。为了弄清这一原理，我们举一个柯布-道格拉斯生产函数（Cobb-Douglas production function）的例子。该生产函数为

$$F(K,L)=AK^{\alpha}L^{\beta}$$

式中，$A$、$\alpha$、$\beta$ 是正的常数。

我们假设 $\alpha<1$，$\beta<1$，因而厂商的劳动和资本的边际产出递减。[105] 若 $\alpha+\beta=1$，则规模报酬不变，因为双倍的 $K$ 和 $L$ 生产双倍的 $F$。若 $\alpha+\beta>1$，则规模报酬递增。若 $\alpha+\beta<1$，则规模报酬递减。

作为应用，考虑例 6.4 所描述的地毯业的例子。小企业和大企业的产量都能用柯布-道格拉斯生产函数来描述。对于小企业，$\alpha=0.77$ 和 $\beta=0.23$。因为 $\alpha+\beta=1$，存在规模报酬不变。然而，对于大企业，$\alpha=0.83$ 和 $\beta=0.22$，从而 $\alpha+\beta=1.05$，存在规模报酬递增。在经济学中我们常常会遇到柯布-道格拉斯生产函数，该函数能用于模型化多种生产形式。我们已经看到它如何涵盖了不同形式的规模报酬。通过 $A$ 的数值变化，它也可以解释技术或生产率的变迁：$A$ 的值越大，在给定水平的 $K$ 和 $L$ 下能生产的产品就越多。

要想找出厂商应该用使生产 $q_0$ 产出的成本最小化的资本和劳动数量，我们首先写出拉格朗日函数：

$$\Phi=\omega L+rK-\lambda(AK^{\alpha}L^{\beta}-q_0)\tag{A7.15}$$

对 $L$、$K$ 和 $\lambda$ 分别求偏导，并令这些导数为 0，我们得到

$$\partial\Phi/\partial L=\omega-\lambda(\beta AK^{\alpha}L^{\beta-1})=0\tag{A7.16}$$

$$\partial\Phi/\partial K=r-\lambda(\alpha AK^{\alpha-1}L^{\beta})=0\tag{A7.17}$$

$$\partial\Phi/\partial\lambda=AK^{\alpha}L^{\beta}-q_0=0\tag{A7.18}$$

由式（A7.16）我们得到

$$\lambda=\omega/A\beta K^{\alpha}L^{\beta-1}\tag{A7.19}$$

将此式代入式（A7.17），我们得到

$$\beta rAK^{\alpha}L^{\beta-1}=\omega\alpha AK^{\alpha-1}L^{\beta}\tag{A7.20}$$

或者

$$L=\frac{\beta r}{\alpha\omega}K\tag{A7.21}$$

式（7.21）为扩张路径。现在用式（A7.21）消去式（A7.18）中的 $L$，得

$$AK^{\alpha}\left(\frac{\beta r}{\alpha\omega}K\right)^{\beta}-q_0=0\tag{A7.22}$$

将此式改写为

$$K^{\alpha+\beta}=\left(\frac{\alpha\omega}{\beta r}\right)^{\beta}\frac{q_0}{A}\tag{A7.23}$$

或者

$$K=\left(\frac{\alpha\omega}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}\left(\frac{q_0}{A}\right)^{\frac{1}{\alpha+\beta}}\tag{A7.24}$$

式（A7.24）是资本的要素需求。我们现在已经确定了成本最小化的资本的数量。因此，如果我们想以最小成本生产 $q_0$ 单位产出，式（A7.24）告诉我们应该在生产计划中包括多少资本。要确定成本最小化的劳动的数量，只要将式（A7.24）代入式（A7.21）即可，因此有

$$\begin{aligned} L &= \frac{\beta r}{\alpha\omega}K=\frac{\beta r}{\alpha\omega}\left[\left(\frac{\alpha\omega}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}\left(\frac{q_0}{A}\right)^{\frac{1}{\alpha+\beta}}\right] \\ L &= \left(\frac{\beta r}{\alpha\omega}\right)^{\frac{\alpha}{\alpha+\beta}}\left(\frac{q_0}{A}\right)^{\frac{1}{\alpha+\beta}} \end{aligned} \tag{A7.25}$$

式（A7.25）给出了有约束下的劳动需求。请注意，如果工资率 $\omega$ 相对于资本价格 $r$ 上升了，那么厂商会使用较多的资本，而使用较少的劳动。假如 $A$ 增加了（厂商能以相同的投入生产更多的产出），比如由于技术进步，那么，$K$ 和 $L$ 均会下降。

我们已揭示了给定产出约束条件下的成本最小化可以用来确定厂商的资本与劳动的最优组合。现在我们来确定厂商的成本函数。生产任意产出 $q$ 的总成本可以通过用式（A7.24）代替 $K$，用式（A7.25）代替 $L$，并代入等式 $C=\omega L+rK$ 求得。经过代数运算，我们得到：

$$C=\omega^{\frac{\beta}{\alpha+\beta}}r^{\frac{\alpha}{\alpha+\beta}}\left[\left(\frac{\alpha}{\beta}\right)^{\frac{\beta}{\alpha+\beta}}+\left(\frac{\alpha}{\beta}\right)^{-\frac{\alpha}{\alpha+\beta}}\right]\left(\frac{q}{A}\right)^{\frac{1}{\alpha+\beta}}\tag{A7.26}$$

该成本函数告诉我们：（1）总生产成本如何随产出水平上升而上升；（2）成本如何随投入的价格变化而变化。当 $\alpha+\beta=1$ 时，式（A7.26）简化为：

$$C=\omega^{\beta}r^{\alpha}\left[\left(\frac{\alpha}{\beta}\right)^{\beta}+\left(\frac{\alpha}{\beta}\right)^{-\alpha}\right]\left(\frac{1}{A}\right)q\tag{A7.27}$$

此时，成本按比例随产出增加，这意味着该生产过程的规模报酬不变。同理，如果 $\alpha+\beta>1$，规模报酬递增；如果 $\alpha+\beta<1$，规模报酬递减。

厂商的这一成本函数包含许多我们想要的特征。为了说明这一点，考虑特殊的规模报酬不变成本函数（A7.27）。假设我们想生产的产出为 $q_0$ 但面临工资翻倍的现实。我们预期成本会怎样变化？新的成本由以下式子给出：

$$\begin{aligned} C_1 &= (2\omega)^{\beta}r^{\alpha}\left[\left(\frac{\alpha}{\beta}\right)^{\beta}+\left(\frac{\alpha}{\beta}\right)^{-\alpha}\right]\left(\frac{1}{A}\right)q_0 \\ &= 2^{\beta}\omega^{\beta}r^{\alpha}\left[\left(\frac{\alpha}{\beta}\right)^{\beta}+\left(\frac{\alpha}{\beta}\right)^{-\alpha}\right]\left(\frac{1}{A}\right)q_0=2^{\beta}C_0 \end{aligned}$$

*（式中第二行右端的方括号部分即 $C_0$。）*

回忆在本节的开头，我们假设 $\alpha<1$ 且 $\beta<1$，因此，$C_1<2C_0$。即使工资翻倍，生产 $q_0$ 的成本也不到两倍，这是预料中的结果。如果厂商对劳动的支出突然增多，它将对劳动进行替代，雇用更多相对便宜的资本来控制总成本上升。

现在我们来考察一下以 $C_0$ 美元成本生产的产出最大化的对偶问题。我们将这个柯布-道格拉斯生产函数问题留给大家作为作业，并请证明式（A7.24）和式（A7.25）描绘了成本最小化的投入选择。在开始之前，请记住这个对偶问题的拉格朗日函数是 $\Phi=AK^{\alpha}L^{\beta}-\mu(\omega L+rK-C_0)$。

> **[注 105]**　例如，劳动的边际产出由 $MP_L=\partial[F(K,L)]/\partial L=\beta AK^{\alpha}L^{\beta-1}$ 给出，那么，$MP_L$ 随 $L$ 增加而减少。

## 练习题

**1.**　在下列生产函数中，哪些显示出规模报酬递增、不变或递减？

　a. $F(K,L)=K^{2}L$；

　b. $F(K,L)=10K+5L$；

　c. $F(K,L)=(KL)^{0.5}$。

**2.**　某产品的生产函数由 $q=100KL$ 给出。若资本价格为 120 美元/天，劳动价格为 30 美元/天，生产 1 000 单位产出的最小成本是多少？

**3.**　假定某生产函数由 $F(K,L)=KL^{2}$ 给出，资本的价格为 10 美元，劳动的价格为 15 美元，什么是生产既定产出的成本最小化的资本和劳动的组合？

**4.**　假定波莉制衣公司生产的轻型大衣的生产过程由下列生产函数给出

$$q=10K^{0.8}(L-40)^{0.2}$$

其中，$q$ 是大衣的生产数量，$K$ 是计算机自动化缝纫机器工作的小时数，$L$ 是劳动小时的数量。除了资本和劳动之外，生产每件大衣还需 10 美元的原料。

　a. 将成本最小化，推导出对 $K$ 和 $L$ 的成本最小化需求（作为产出 $q$、工资率 $\omega$ 和租金率 $r$ 的函数）。再运用这些来推导出总成本函数（成本作为 $q$、$r$、$\omega$ 的函数，并且常量为 10 美元的原料成本）。

　b. 这个生产过程需要技术熟练工人，他们每小时的工资为 32 美元。机器的租金为每小时 64 美元。在这些要素价格之下，作为 $q$ 的函数的 总成本为多少？这个技术呈现出规模报酬递减、不变还是递增？

　c. 波莉公司打算每周生产 2 000 件大衣。在以上要素价格下，要雇用多少劳动（以每周 40 小时计算）和多少机器（以每周 40 机器小时计算）？这一产出水平的边际和平均成本各为多少？

**5.**　斯蒂文的农场用资本和劳动生产苹果，生产函数为 $q_{apple}=KL^{2}-L^{3}$。假设农场有 600 单位资本。

　a. 给出斯蒂文劳动的总产出函数。

　b. 给出斯蒂文劳动的平均产出函数。

　c. 给出斯蒂文劳动的边际产出函数。

　d. 劳动投入超出多少后劳动的边际报酬递减？
