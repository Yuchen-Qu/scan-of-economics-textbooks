## 第 8 章　成本函数

**1.** 假如一个企业家拥有两个工厂生产相同的产品，两个工厂的生产函数均为 $q_i=\sqrt{K_iL_i}$，（$i=1,2$）。两个工厂的初始资本存量 $K_1=25$，$K_2=100$。单位 $L$ 和 $K$ 的要素价格 $w$ 和 $v$ 均为 1。

（1）企业家要使短期成本最小化，产出在两个工厂之间该如何分配？

（2）企业家要使长期成本最小化，产出在两个工厂之间该如何分配？（中国人民大学 802 经济学综合 2011 研）

解：（1）短期内，每个工厂的固定投入的数量是确定的，所以它们的生产函数就变为：

$q_1=5\sqrt{L_1}$，$q_2=10\sqrt{L_2}$

于是两个工厂各自的短期成本函数为：

$$STC_1(q_1)=25+\frac{q_1^2}{25},\quad STC_2(q_2)=100+\frac{q_2^2}{100}$$

工厂 1 边际成本为 $SMC_1(q_1)=\frac{2q_1}{25}$

工厂 2 边际成本为 $SMC_2(q_2)=\frac{q_2}{50}$

由等边际法则 $SMC_1(q_1)=SMC_2(q_2)$，即有：

$$\frac{2q_1}{25}=\frac{q_2}{50}$$

解得：$q_1=\frac{1}{4}q_2$，即产量在两个工厂之间分配的比例为 $1:4$。设总产量为 $Q$，则工厂 1 产量为 $\frac{1}{5}Q$，工厂 2 产量为 $\frac{4}{5}Q$。

（2）由于两个工厂的生产函数完全相同，故在长期，给定产出总量不变的条件下，总产出在两个工厂之间如何分配产量都不会影响企业的总成本。

**2.** 假定一个竞争性厂商，其生产函数为：$Q=F(K,\,L)=AK^\alpha L^\beta$，生产要素 $L$ 和 $K$ 的价格分别为 $w$ 和 $r$。

（1）试求在 $K$ 为不变投入时厂商的短期成本函数；

（2）求厂商的长期成本函数，并讨论不同的规模报酬对平均成本曲线形状的影响。（中国人民大学 802 经济学综合 2008 研）

解：（1）在短期，假设 $K$ 保持在 $K_0$ 水平不变，则生产函数为：$Q=F(K_0,L)=AK_0^\alpha L^\beta$，因而可得劳动投入与产出之间的关系为：$L=\left(\frac{Q}{AK_0^\alpha}\right)^{\frac{1}{\beta}}$。

因此，短期成本函数为：

$$C_s(Q)=wL+rK_0=w\left(\frac{Q}{AK_0^\alpha}\right)^{\frac{1}{\beta}}+rK_0$$

（2）在长期内，劳动和资本都可以改变，因而厂商的成本最小化问题为：

$$C_L(Q)=\min\ wL+rK$$

$$s.t.\quad AK^\alpha L^\beta=Q$$

设拉格朗日函数为：

$$\varphi=wL+rK+\lambda\left(Q-AK^\alpha L^\beta\right)$$

成本最小化的一阶条件为：

$$\frac{\partial\varphi}{\partial K}=r-\lambda\alpha AK^{\alpha-1}L^\beta=0$$

$$\frac{\partial\varphi}{\partial L}=w-\lambda\beta AK^\alpha L^{\beta-1}=0$$

$$\frac{\partial\varphi}{\partial\lambda}=Q-AK^\alpha L^\beta=0$$

从而可以解得：$K=\left(\frac{Q}{A}\right)^{\frac{1}{\alpha+\beta}}\left(\frac{\alpha w}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}$，$L=\left(\frac{Q}{A}\right)^{\frac{1}{\alpha+\beta}}\left(\frac{\alpha w}{\beta r}\right)^{\frac{-\alpha}{\alpha+\beta}}$

从而可得长期成本函数为：

$$C_L(Q)=wL+rK=r\left(\frac{Q}{A}\right)^{\frac{1}{\alpha+\beta}}\left(\frac{\alpha w}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}+w\left(\frac{Q}{A}\right)^{\frac{1}{\alpha+\beta}}\left(\frac{\alpha w}{\beta r}\right)^{\frac{-\alpha}{\alpha+\beta}}$$

$$=\left(\frac{Q}{A}\right)^{\frac{1}{\alpha+\beta}}\left[r\left(\frac{\alpha w}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}+w\left(\frac{\alpha w}{\beta r}\right)^{\frac{-\alpha}{\alpha+\beta}}\right]$$

平均成本为：

$$AC_L(Q)=\frac{C_L(Q)}{Q}=\left[r\left(\frac{\alpha w}{\beta r}\right)^{\frac{\beta}{\alpha+\beta}}+w\left(\frac{\alpha w}{\beta r}\right)^{\frac{-\alpha}{\alpha+\beta}}\right]A^{-\frac{1}{\alpha+\beta}}Q^{\frac{1}{\alpha+\beta}-1}$$

对于柯布-道格拉斯生产函数而言，$\alpha+\beta>1$ 时，规模报酬递增；当 $\alpha+\beta=1$ 时，规模报酬不变；当 $\alpha+\beta<1$ 时，规模报酬递减。

因此，当 $\alpha+\beta>1$，即规模报酬递增时，$\frac{1}{\alpha+\beta}-1<0$，从而随着产量的递增，平均成本减少，平均成本曲线因而向下倾斜；当 $\alpha+\beta<1$，即规模报酬递减时，$\frac{1}{\alpha+\beta}-1>0$，从而随着产量的递增，平均成本递增，平均成本曲线因而向上倾斜；当 $\alpha+\beta=1$，即规模报酬不变时，$\frac{1}{\alpha+\beta}-1=0$，从而平均成本不受产量的影响，平均成本曲线因而是一条水平的直线。

**3.** 假设一个企业具有 Cobb-Douglas 生产函数，即 $y=x_1^ax_2^b$；其中，$x_1$ 和 $x_2$ 分别是两个投入要素，它们的价格外生给定，分别是 $w_1$ 和 $w_2$；请回答以下问题：

（1）请描述该企业的成本最小化问题；

（2）假设企业需要生产的产量为 $y$，请找出两个要素的最优投入量；

（3）假设该企业是规模报酬不变，并且第二种要素 $x_2$ 的投入量短期内固定在 $k$ 的水平上，那么该企业的短期平均成本、短期平均可变成本与平均固定成本分别为多少。（中山大学 801 微观经济学与宏观经济学 2012 研）

解：（1）企业的成本可以描述为：$C=w_1x_1+w_2x_2$，式中，$C$ 为企业的总成本。

企业的成本最小化问题：

$$\min_{x_1,x_2}\ w_1x_1+w_2x_2$$

$$s.t.\ y=x_1^ax_2^b$$

企业成本最小化是说当企业产量 $y$ 确定的情况下，所投入生产要素的总价值最小，即成本最小。

（2）企业的成本最小化问题：

$$\min\ w_1x_1+w_2x_2$$

$$s.t.\ y=x_1^ax_2^b$$

构建拉格朗日辅助函数：$L=w_1x_1+w_2x_2-\lambda\left(x_1^ax_2^b-y\right)$，分别对 $x_1$、$x_2$ 和 $\lambda$ 求一阶导数可得：

$$\frac{\partial L}{\partial x_1}=w_1-\lambda ax_1^{a-1}x_2^b=0$$

$$\frac{\partial L}{\partial x_2}=w_2-\lambda bx_1^ax_2^{b-1}=0$$

$$\frac{\partial L}{\partial\lambda}=x_1^ax_2^b-y=0$$

联立三式可解得：$x_1=\left(\frac{w_2a}{w_1b}\right)^{\frac{b}{a+b}}\frac{1}{y^{a+b}}$，$x_2=\left(\frac{w_1b}{w_2a}\right)^{\frac{a}{a+b}}\frac{1}{y^{a+b}}$，这就是能使企业生产产量 $y$ 时两个要素的最优投入量。

（3）当要素 $x_2$ 的投入量固定在 $k$ 的水平上时，由生产函数 $y=x_1^ak^b$ 可得 $x_1=\left(\frac{y}{k^b}\right)^{\frac{1}{a}}$，因此成本函数为：

$$TC=w_1\left(\frac{y}{k^b}\right)^{\frac{1}{a}}+w_2k$$

因此，短期平均成本为 $AC=\frac{TC}{y}=\frac{w_1\left(\frac{y}{k^b}\right)^{\frac{1}{a}}+w_2k}{y}=w_1k^{-\frac{b}{a}}y^{\frac{1}{a}-1}+\frac{w_2k}{y}$，短期平均可变成本为 $AVC=\frac{TVC}{y}=\frac{w_1\left(\frac{y}{k^b}\right)^{\frac{1}{a}}}{y}=w_1k^{-\frac{b}{a}}y^{\frac{1}{a}-1}$，平均固定成本为 $AFC=\frac{TFC}{y}=\frac{w_2k}{y}$。

**4.** 某厂商有两个工厂生产同一种产品，第一个工厂生产函数为 $y_1=\min\left(\sqrt{x_1},x_2\right)$，第二个工厂的生产函数为 $y_2=\left\{\min\left(2x_3+x_4,x_5\right)\right\}^{1/4}\cdot\left\{\min\left(x_6,2x_7\right)\right\}^{1/4}$，其中，$x_1\sim x_7$ 是生产所需的 7 种可变生产要素。除以上 7 种可变要素外，工厂 1 和工厂 2 还各自需要 5 单位和 10 单位某种固定要素 $x_8$，8 种生产要素的价格分别为：$w_1=1$，$w_2=4$，$w_3=2$，$w_4=2$，$w_5=1$，$w_6=1$，$w_7=2$，$w_8=2$。求：

（1）两个工厂对 7 种可变要素的条件要素需求函数及各自的成本函数。

（2）该厂商的总成本函数。（上海交通大学 841 经济学 I 2011 研）

解：（1）由工厂 1 的生产函数 $y_1=\min\left(\sqrt{x_1},x_2\right)$ 可知，要素 $x_1$ 和 $x_2$ 互补，且满足 $\sqrt{x_1}=x_2$。因此生产函数变为：

$$y_1=\sqrt{x_1}=x_2$$

对应有 $x_1=y_1^2$，$x_2=y_1$，此即工厂 1 对要素 $x_1$ 和 $x_2$ 的条件要素需求函数。

因此，工厂 1 的成本函数为：$c_1=w_1x_1+w_2x_2+w_8x_8=y_1^2+4y_1+10$。

由工厂 2 的生产函数 $y_2=\left\{\min\left(2x_3+x_4,x_5\right)\right\}^{1/4}\cdot\left\{\min\left(x_6,2x_7\right)\right\}^{1/4}$ 可知，要素 $x_3$ 和 $x_4$ 是完全替代的，替代比率为 $2:1$，而 1 单位的 $x_3$ 的成本为 2，而 2 单位的 $x_4$ 的成本为 4，所以工厂 2 对要素 $x_4$ 的条件需求为 0，因此工厂 2 的生产函数实际上可以写成如下形式：

$$y_2=\left\{\min\left(2x_3,x_5\right)\right\}^{1/4}\cdot\left\{\min\left(x_6,2x_7\right)\right\}^{1/4}$$

其中要素 $x_3$ 和 $x_5$ 是互补的关系，且满足 $2x_3=x_5$，要素 $x_6$ 和 $x_7$ 也是互补的关系，且满足 $x_6=2x_7$，因此工厂 2 的生产函数可写成 $y_2=x_5^{1/4}x_6^{1/4}$，该生产函数下成本最小化的条件是：

$$\frac{\frac{1}{4}x_5^{-3/4}x_6^{1/4}}{w_5}=\frac{\frac{1}{4}x_5^{1/4}x_6^{-3/4}}{w_6}$$

因此，$x_6=\frac{w_5x_5}{w_6}=x_5$。

代入生产函数可得对要素 $x_5$ 和 $x_6$ 的条件要素需求函数为：$x_5=y_2^2$，$x_6=y_2^2$；

易得要素 $x_3$ 和 $x_7$ 的条件要素需求函数为：$x_3=\frac{1}{2}y_2^2$，$x_7=\frac{1}{2}y_2^2$。

因此，工厂 2 的成本函数为 $c=w_3x_3+w_5x_5+w_6x_6+w_7x_7+w_8x_8=4y_2^2+20$。

（2）因为产品相同，所以两个工厂的边际成本应该相同，为此有 $MC_1=2y_1+4=MC_2=8y_2$。设总产量为 $y$，因此有 $y=y_1+y_2$，于是有：

$$y_1=0.8y-0.4$$

$$y_2=0.2y+0.4$$

于是该厂商的总成本函数为：

$$c=c_1+c_2=(0.8y-0.4)^2+4(0.8y-0.4)+10+4(0.2y+0.4)^2+20=0.8y^2+3.2y+29.2$$

**5.** 下列说法对吗？为什么？

因为利润最大化是成本最小化的充分条件，所以要素需求函数具有条件要素需求函数的所有性质。

答：这个说法不对，理由如下：

条件要素需求函数是根据成本最小化的条件得出来的，它是产量和要素价格的函数，具有以下性质：

（1）条件要素需求函数是要素价格的零次齐次函数。

（2）条件要素需求函数是自身要素价格的减函数，即 $\frac{\partial x_i(r,\,q)}{\partial r_i}<0$。

（3）要素的交叉价格效应相等，即 $\frac{\partial x_i}{\partial r_j}=\frac{\partial x_j}{\partial r_i}$。

要素需求函数是根据利润最大化的条件得出来的，它是产品价格和要素价格的函数，具有以下性质：

（1）要素需求函数是商品价格的增函数，自身要素价格的减函数。

（2）要素的交叉价格效应相等，即 $\frac{\partial x_i}{\partial r_j}=\frac{\partial x_j}{\partial r_i}$。

对比以上各条性质，就可以发现，要素需求函数和条件要素需求函数各有各的性质，并不能说前者具有后者的所有性质。

**6.** 函数 $C(w,r,Y)=w^{\frac{2}{3}}r^{\frac{1}{4}}y^{\frac{1}{2}}$ 可以成为一个成本函数吗？（这里 $w$ 为工资率，$r$ 是利率，$y$ 为产量。）并请陈述你的理由。

答：此函数不是一个成本函数，理由如下：

成本函数的性质包括：

（1）随着要素价格的提高而增加。

（2）是所有要素价格的一次齐次函数。

（3）是要素价格的凹函数。

下面证明函数 $C(w,r,y)=w^{\frac{2}{3}}r^{\frac{1}{4}}y^{\frac{1}{2}}$ 不满足成本函数的一次齐次性。

对任意的 $t$，$C(tw,tr,ty)=t^{\frac{2}{3}}w^{\frac{2}{3}}t^{\frac{1}{4}}r^{\frac{1}{4}}t^{\frac{1}{2}}y^{\frac{1}{2}}=t^{\frac{17}{12}}w^{\frac{2}{3}}r^{\frac{1}{4}}y^{\frac{1}{2}}\ne tC(w,r,y)$，这说明此函数不满足一次齐次性，所以它不是一个成本函数。

**7.** 假设某厂商的生产函数是 $\min\left\{x_1,x_2^2\right\}$ 其中 $x_1$ 是要素 1 的使用量，$x_2$ 是要素 2 的使用量，求出该厂商的成本函数。

解：该商品的成本最小化问题为：

$$\min\ w_1x_1+w_2x_2$$

$$s.t.\ \min\left\{x_1,x_2^2\right\}=q$$

对于最优的要素使用量，必有 $x_1=x_2^2=q$。否则，如果 $x_1>x_2^2$ 那么适当减少要素 $x_1$ 的使用量，同时保持要素 $x_2$ 的使用量不变，不会减少产量，同时又能降低成本，这就和成本最小化相矛盾。类似的原因，最优解也不会满足 $x_1<x_2^2$ 从而可知最优的要素使用量为 $x_1=q$，$x_2=\sqrt{q}$，从而成本函数为：

$$C=w_1q+w_2\sqrt{q}$$

**8.** 假设竞争性行业中的厂商，其生产函数为：$q=AL^\alpha K^\beta$。其中，$0<\alpha$，$\beta<1$，同时假定劳动的价格 $w_1$ 和资本的价格 $w_2$ 保持不变。

（1）短期内资本的投入量保持不变，求厂商的短期成本函数；

（2）长期中劳动的投入量均可以调整，求厂商的长期成本函数；

（3）运用 $\alpha$ 和 $\beta$ 的取值讨论厂商规模报酬状况对长期平均成本曲线的影响。

解：（1）短期内资本的投入量保持不变，$K=\overline{K}$ 那么 $q=AL^\alpha\overline{K}^\beta$，则 $L=\left(\frac{q}{A\overline{K}^\beta}\right)^{1/\alpha}$，因此厂商的短期成本函数为：

$$c=w_1\left(\frac{q}{A\overline{K}^\beta}\right)^{1/\alpha}+w_2\overline{K}$$

（2）由生产函数可得投入要素的边际产量，即：

$$MP_L=\frac{\partial q}{\partial L}=A\alpha L^{\alpha-1}K^\beta,\quad MP_K=\frac{\partial q}{\partial K}=A\beta L^\alpha K^{\beta-1}$$

利用厂商投入要素最优组合条件 $\frac{MP_L}{MP_K}=\frac{w_1}{w_2}$ 可得：$L=\frac{\alpha w_2}{\beta w_1}K$。

将上式代入生产函数可得：$K=\left[\frac{q}{A}\left(\frac{w_1\beta}{w_2\alpha}\right)^\alpha\right]^{1/(\alpha+\beta)}$，$L=\left[\frac{q}{A}\left(\frac{w_2\alpha}{w_1\beta}\right)^\beta\right]^{1/(\alpha+\beta)}$。

因此，长期成本函数为：$C=w_1L+w_2K=w_1\left[\frac{q}{A}\left(\frac{w_2\alpha}{w_1\beta}\right)^\beta\right]^{1/(\alpha+\beta)}+w_2\left[\frac{q}{A}\left(\frac{w_1\beta}{w_2\alpha}\right)^\alpha\right]^{1/(\alpha+\beta)}$。

（3）长期平均成本函数为：

$$AC=w_1q^{\left(\frac{1}{\alpha+\beta}-1\right)}\left[\frac{1}{A}\left(\frac{w_2\alpha}{w_1\beta}\right)^\beta\right]^{1/(\alpha+\beta)}+w_2q^{\left(\frac{1}{\alpha+\beta}-1\right)}\left[\frac{1}{A}\left(\frac{w_1\beta}{w_2\alpha}\right)^\alpha\right]^{1/(\alpha+\beta)}$$

①当 $\alpha+\beta=1$，即规模报酬不变时，成本与产量无关。

②当 $\alpha+\beta>1$，即规模报酬递增时，成本是产量的减函数。

③当 $\alpha+\beta<1$，即规模报酬递减时，成本是产量的增函数。

**9.** 证明：边际成本在任何地方递减都意味着平均成本在任何地方都递减。

证明：令 $TC=F+VC=F+\int_0^q c'(x)\mathrm{d}q$（$F$ 为固定成本，$VC$ 为可变成本），设 $MC$ 在 $\left(0,\,+\infty\right)$ 递减，那么：

$$\frac{\mathrm{d}AC}{\mathrm{d}q}=-\frac{F}{q^2}+\frac{\mathrm{d}\left[\left(\int_0^q c'(x)\mathrm{d}q\right)/q\right]}{\mathrm{d}q}\tag{①}$$

又因为：

$$\frac{\mathrm{d}\left[\left(\int_0^q c'(x)\mathrm{d}q\right)/q\right]}{\mathrm{d}q}=\frac{c'(q)q-\int_0^q c'(x)\mathrm{d}x}{q^2}=\frac{c'(q)q-c'(\xi)q}{q^2}=\frac{1}{q}\left[c'(q)-c'(\xi)\right]<0\tag{②}$$

②式中第二个等号成立是利用了定积分中值定理，其中 $\xi$ 是介于 $\left[0,\,q\right]$ 之间的某个数。最后一个不等号成立是因为边际成本递减。把②式代入①式中可知 $\frac{\mathrm{d}AC}{\mathrm{d}q}<0$。

综上可知：边际成本递减必然意味着平均成本递减。

**10.** 已知某厂商的长期生产函数为 $Q=aA^{0.5}B^{0.5}C^{0.25}$，$Q$ 为每月产量，$A$、$B$ 与 $C$ 为每月投入的三种生产要素；三种生产要素的价格分别为 $P_A=1$ 元，$P_B=9$ 元，$P_C=8$ 元。

（1）推导出厂商长期总成本函数、长期平均成本函数和长期边际成本函数。

（2）在短期内，$C$ 为固定生产要素，$A$ 与 $B$ 是可变要素，推导出厂商的短期总成本函数、短期平均成本函数、短期平均可变成本函数和短期边际成本函数。

解：（1）因为 $P_A=1$，$P_B=9$，$P_C=8$，则 $LTC=A+9B+8C$，从而厂商的长期成本最小化问题为：

$$\min_{A,B,C}\ LTC=A+9B+8C$$

$$s.t.\ Q=aA^{0.5}B^{0.5}C^{0.25}$$

相应的拉格朗日函数为：

$$X=A+9B+8C+\lambda\left(Q-aA^{0.5}B^{0.5}C^{0.25}\right)$$

上式分别对 $A$、$B$、$C$ 及 $\lambda$ 求偏导，得：

$$\frac{\partial X}{\partial A}=1-0.5a\lambda B^{0.5}C^{0.25}A^{-0.5}=0\Rightarrow\lambda=\frac{2}{aB^{0.5}C^{0.25}A^{-0.5}}$$

$$\frac{\partial X}{\partial B}=9-0.5a\lambda A^{0.5}C^{0.25}B^{-0.5}=0\Rightarrow\lambda=\frac{18}{aA^{0.5}C^{0.25}B^{-0.5}}$$

$$\frac{\partial X}{\partial C}=8-0.25a\lambda A^{0.5}B^{0.5}C^{-0.75}=0\Rightarrow\lambda=\frac{32}{aA^{0.5}B^{0.5}C^{-0.75}}$$

$$\frac{\partial X}{\partial\lambda}=Q-aA^{0.5}B^{0.5}C^{0.25}=0$$

由一阶条件得：

$$\lambda=\frac{2}{aB^{0.5}C^{0.25}A^{-0.5}}=\frac{18}{aA^{0.5}C^{0.25}B^{-0.5}}=\frac{32}{aA^{0.5}B^{0.5}C^{-0.75}}$$

解得：

$$B=A/9\qquad C=A/16$$

把 $B$ 和 $C$ 的表达式代入④式，得：

$$Q=aA^{0.5}B^{0.5}C^{0.25}=aA^{0.5}\left(\frac{A}{9}\right)^{0.5}\left(\frac{A}{16}\right)^{0.25}=\frac{a}{6}A^{\frac{5}{4}}$$

$$A=\left(\frac{6Q}{a}\right)^{\frac{4}{5}}$$

将其代入成本方程，得：

$$LTC=A+9B+8C=A+A+\frac{A}{2}=\frac{5}{2}\left(\frac{6Q}{a}\right)^{\frac{4}{5}}$$

长期总成本函数为：

$$LTC=\frac{5}{2}\left(\frac{6Q}{a}\right)^{\frac{4}{5}}$$

长期平均成本函数为：

$$LAC=\frac{LTC}{Q}=\frac{5}{2}\left(\frac{6}{a}\right)^{\frac{4}{5}}Q^{-\frac{1}{5}}$$

长期边际成本函数为：

$$LMC=\frac{\mathrm{d}LTC}{\mathrm{d}Q}=\frac{\mathrm{d}}{\mathrm{d}Q}\left[\frac{5}{2}\left(\frac{6Q}{a}\right)^{\frac{4}{5}}\right]=\frac{5}{2}\left(\frac{6}{a}\right)^{\frac{4}{5}}\cdot\frac{4}{5}Q^{-\frac{1}{5}}=2\left(\frac{6}{a}\right)^{\frac{4}{5}}Q^{-\frac{1}{5}}$$

（2）在短期中，$C$ 为固定要素，$A$、$B$ 为可变要素，则 $FC=P_C\cdot\overline{C}=8\overline{C}$，$VC=P_A\cdot A+P_B\cdot B=A+9B$。

由成本最小化的必要条件 $\frac{MP_A}{P_A}=\frac{MP_B}{P_B}$ 得：

$$\frac{0.5aA^{-0.5}B^{0.5}\overline{C}^{0.25}}{1}=\frac{0.5aA^{0.5}B^{-0.5}\overline{C}^{0.25}}{9}$$

从而求得 $B=A/9$，代入生产函数得：

$$Q=aA^{0.5}B^{0.5}C^{0.25}=aA^{0.5}\left(\frac{A}{9}\right)^{0.5}\overline{C}^{0.25}=\frac{a}{3}\overline{C}^{0.25}A$$

即：

$$A=\frac{3Q}{a}\overline{C}^{-0.25}$$

将其代入成本方程，得

$$C=FC+VC=8\overline{C}+A+9B=8\overline{C}+2A$$

$$=8\overline{C}+2\times\frac{3Q}{a}\overline{C}^{-0.25}=8\overline{C}+\frac{6Q}{a}\overline{C}^{-0.25}$$

即短期总成本函数为：

$$STC=8\overline{C}+\frac{6Q}{a}\overline{C}^{-0.25}$$

短期平均成本函数为：

$$SAC=\frac{STC}{Q}=\frac{8\overline{C}}{Q}+\frac{6}{a}\overline{C}^{-0.25}$$

短期平均可变成本函数为：

$$AVC=\frac{VC}{Q}=\frac{6}{a}\overline{C}^{-0.25}$$

短期边际成本函数为：

$$SMC=\frac{\mathrm{d}STC}{\mathrm{d}Q}=\frac{6}{a}\overline{C}^{-0.25}$$

**11.** 某厂商使用两种要素 $A$ 与 $B$，生产一种产品 $Q$，可以选用的生产函数有两种：（1）：$Q=\alpha A^{0.25}B^{0.75}$；（2）：$Q=\beta A^{0.75}B^{0.25}$。已知生产要素 $A$ 的价格为 1 元，令生产要素 $B$ 的价格为 $P_B$。求解：

（1）$B$ 的价格为多少时两种生产方法对厂商并无区别。

（2）假如 $B$ 的价格超过了上面计算的价格，厂商将选用哪种生产方法？

解：（1）两种生产方法对厂商无区别意味着：在每一相同产量水平上，生产方法（1）与（2）的成本相等，即 $C_1=C_2$，$Q_1=Q_2$。为此，得先求出两种方法下不同成本函数 $C_1(Q_1,P_B)$ 和 $C_2(Q_2,P_B)$，在 $Q_1=Q_2$ 的条件下，通过令 $C_1=C_2$ 即可求得 $P_B$ 之值。

先求出生产方法 I 的成本函数 $C_1$，由成本最小化的必要条件 $MP_A/P_A=MP_B/P_B$ 得：

$$\frac{0.25\alpha A^{-0.75}B^{0.75}}{1}=\frac{0.75\alpha A^{0.25}B^{-0.25}}{P_B}$$

从而求得：

$$B=\frac{3A}{P_B}\tag{①}$$

将①式代入生产函数（1）中，得：

$$Q_1=\alpha A^{0.25}B^{0.75}=\alpha A^{0.25}\left(\frac{3A}{P_B}\right)^{0.75}=3^{0.75}\cdot\alpha A\cdot P_B^{-0.75}$$

$$\Rightarrow A=3^{-0.75}\cdot\frac{1}{\alpha}\cdot P_B^{0.75}Q_1\tag{②}$$

将②式代入成本方程 $C_1=AP_A+BP_B$ 中，得：

$$C_1=A+3A=4A=4\times3^{-0.75}\times\frac{1}{\alpha}\times P_B^{0.75}\times Q_1$$

再求生产方法(2)的成本函数 $C_2$，采用类似于求 $C_1$ 的方法解得：

$$C_2=A+\frac{1}{3}A=\frac{4}{3}A=\frac{4}{3}\cdot3^{0.25}\cdot\frac{1}{\beta}\cdot P_B^{0.25}\cdot Q_2=4\cdot3^{-0.75}\cdot\frac{1}{\beta}\cdot P_B^{0.25}\cdot Q_2$$

若方法（1）和方法（2）对厂商无区别，则在 $Q_1=Q_2=Q$ 的情况下，$C_1=C_2$，即：

$$4\times3^{-0.75}\times\frac{1}{\alpha}\times P_B^{0.75}=4\times3^{-0.75}\times\frac{1}{\beta}\times P_B^{0.25}$$

解得 $P_B=\left(\frac{\alpha}{\beta}\right)^2$ 即当 $B$ 的价格为 $\left(\frac{\alpha}{\beta}\right)^2$ 时，两种生产方法对厂商无区别。

（2）由上可知，对于第一种生产函数，产品单位成本为：

$$\frac{C_1}{Q_1}=\frac{4\cdot3^{-0.75}\cdot\frac{1}{\alpha}\cdot P_B^{0.75}\cdot Q_1}{Q_1}=\frac{4P_B^{0.75}}{3^{0.75}\alpha}$$

对于第二种生产函数，产品单位成本为：

$$\frac{C_2}{Q_2}=\frac{4\cdot3^{-0.75}\cdot\frac{1}{\beta}\cdot P_B^{0.75}\cdot Q_2}{Q_2}=\frac{4P_B^{0.75}}{3^{0.75}\beta}$$

所以两种生产函数产品单位成本之比为：

$$\frac{C_1/Q_1}{C_2/Q_2}=\frac{4P_B^{0.75}/3^{0.75}\alpha}{4P_B^{0.25}/3^{0.75}\beta}=P_B^{0.5}\cdot\frac{\beta}{\alpha}$$

这样，当 $P_B=\left(\frac{\alpha}{\beta}\right)^2$ 时，因 $\frac{C_1/Q_1}{C_2/Q_2}=1$，两种生产函数对厂商无区别。

当 $P_B<\left(\frac{\alpha}{\beta}\right)^2$ 时，因 $\frac{C_1/Q_1}{C_2/Q_2}<1$，厂商将选用第一种生产方法。

当 $P_B>\left(\frac{\alpha}{\beta}\right)^2$ 时，因 $\frac{C_1/Q_1}{C_2/Q_2}<1$，厂商将选用第二种生产方法。

**12.** 证明：边际成本在任何地方递减都意味着平均成本在任何地方都递减。

证明：令 $TC=F+VC=F+\int_0^q c'(x)\mathrm{d}q$（$F$ 为固定成本，$VC$ 为可变成本），设 $MC$ 在 $\left(0,\,+\infty\right)$ 递减，那么：

$$\frac{\mathrm{d}AC}{\mathrm{d}q}=-\frac{F}{q^2}+\frac{\mathrm{d}\left[\left(\int_0^q c'(x)\mathrm{d}q\right)/q\right]}{\mathrm{d}q}$$

又因为：

$$\frac{\mathrm{d}\left[\left(\int_0^q c'(x)\mathrm{d}q\right)/q\right]}{\mathrm{d}q}=\frac{c'(q)q-\int_0^q c'(x)\mathrm{d}x}{q^2}=\frac{c'(q)q-c'(\xi)q}{q^2}=\frac{1}{q}\left[c'(q)-c'(\xi)\right]<0$$

其中 $\xi$ 是介于 $\left[0,\,q\right]$ 之间的某个数。因为边际成本递减，所以最后一个不等号成立。根据两式可知 $\frac{\mathrm{d}AC}{\mathrm{d}q}<0$。

综上可知：边际成本递减必然意味着平均成本递减。

**13.** 利用成本最小化的一阶条件证明：当替代弹性大于（等于，小于）1 时，如果要素 $X_1$ 的价格 $W_1$ 相对于要素 $X_2$ 的价格 $W_2$ 而上升，企业成本中用于要素 $X_2$ 的支出相对于要素 $X_1$ 的支出比例 $\frac{W_2\cdot X_2}{W_1\cdot X_1}$ 会上升（不变，下降）。

证明：替代弹性为：

$$\sigma_{X_1X_2}=\frac{\mathrm{d}\ln\left(X_1/X_2\right)}{\mathrm{d}\ln\left|TRS\right|}=\frac{\mathrm{d}\ln\left(X_2/X_1\right)}{\mathrm{d}\ln\left|-\frac{\partial f/\partial X_1}{\partial f/\partial X_2}\right|}=\frac{\mathrm{d}\ln\left(X_2/X_1\right)}{\mathrm{d}\ln\frac{\partial f/\partial X_1}{\partial f/\partial X_2}}$$

成本最小化的一阶条件为：

$$\frac{W_1}{W_2}=\frac{\partial f/X_1}{\partial f/X_2}$$

所以有：

$$\sigma_{X_1X_2}=\frac{\mathrm{d}\ln\left(X_2/X_1\right)}{\mathrm{d}\ln\left(W_1/W_2\right)}=\frac{\mathrm{d}\ln\left(X_2/X_1\right)}{\mathrm{d}\ln\left(W_2/W_1\right)}=\frac{\left(W_2/W_1\right)\cdot\mathrm{d}\left(X_2/X_1\right)}{\left(X_2/X_1\right)\cdot\mathrm{d}\left(W_2/W\right)_1}$$

$$=-\frac{\left(W_2/W_1\right)\cdot\mathrm{d}\left(X_2/X_1\right)+\left(X_2/X_1\right)\mathrm{d}\left(W_2/W_1\right)}{\left(X_2/X_1\right)\mathrm{d}\left(W_2/W_1\right)}+1$$

$$=1-\frac{\mathrm{d}\frac{X_2W_2}{X_1W_1}}{\left(X_2/X_1\right)\mathrm{d}\left(W_2/W_1\right)}$$

又因为 $\frac{\mathrm{d}\frac{X_2W_2}{X_1W_1}}{\mathrm{d}\left(W_2/W_1\right)}=\frac{X_2}{X_1}\left(1-\sigma_{X_1X_2}\right)$，所以：

$$\frac{\mathrm{d}\frac{X_2W_2}{X_1W_1}}{\mathrm{d}\left(W_1/W_2\right)}=\frac{\mathrm{d}\left(\frac{W_2X_2}{W_1X_1}\right)}{\mathrm{d}\left(\frac{W_2}{W_1}\right)}\times\frac{\mathrm{d}\left(\frac{W_2}{W_1}\right)}{\mathrm{d}\left(\frac{W_1}{W_2}\right)}=-\left(\frac{W_2}{W_1}\right)^2\cdot\frac{\mathrm{d}\left(\frac{W_2X_2}{W_1X_1}\right)}{\mathrm{d}\left(W_2/W_1\right)}$$

$$=\frac{X_2}{X_1}\left(\sigma_{X_1X_2}-1\right)\left(\frac{W_2}{W_1}\right)^2\begin{cases}>0 & \sigma_{x_1x_2}>1\\ =0 & \sigma_{x_1x_2}=1\\ <0 & \sigma_{x_1x_2}<1\end{cases}$$

**14.** 假定厂商生产函数为柯布—道格拉斯生产函数，有

$$q=K^\alpha L^\beta$$

（其中 $\alpha,\beta>0$。）厂商可以在竞争性投入市场购买租金价格分别为 $v$ 与 $w$ 的任意数量的 $K$ 与 $L$。

（1）证明成本最小化要求

$$vK/\alpha=wL/\beta$$

该厂商的扩张线的形状是什么？

（2）假定成本最小化，证明总成本可以表示为下述的关于 $q$，$v$ 与 $w$ 的函数

$$TC=Bq^{1/\alpha+\beta}w^{\beta/\alpha+\beta}v^{\alpha/\alpha+\beta}$$

这里，$B$ 是依赖于 $\alpha$ 与 $\beta$ 的常量。提示：这部分可通过运用（1）中的结果去计算 $TC$ 作为 $L$ 的函数，以及 $TC$ 作为 $K$ 的函数并代入到生产函数中去。

（3）证明如果 $\alpha+\beta=1$，则 $TC$ 与 $q$ 成比例。

证明：（1）厂商的成本最小化问题为：

$$\max_{K,L}\ vK+wL$$

$$s.t.\ q=K^\alpha L^\beta$$

建立拉格朗日函数：

$$\psi(L,K,\lambda)=vK+wL+\lambda\left(q-K^\alpha L^\beta\right)$$

拉格朗日函数分别对 $K$、$L$ 和 $\lambda$ 求导，就得到：

$$\frac{\partial\psi}{\partial K}=v-\lambda\frac{\alpha q}{K}=0\tag{①}$$

$$\frac{\partial\psi}{\partial L}=w-\lambda\frac{\beta q}{L}=0\tag{②}$$

$$\frac{\partial\psi}{\partial\lambda}=q-K^\alpha L^\beta=0\tag{③}$$

从①式和②式中消去 $\lambda$ 就得到：

$$\frac{v}{\alpha}K=\frac{w}{\beta}L\tag{④}$$

生产扩张线是指在技术水平和投入要素价格不变的条件下，由投入总成本的变化而引起的最优要素比例的变动的轨迹。在本题中，由于最优的要素组合满足④式，从而得到 $K=\frac{\alpha w}{v\beta}L$，这说明生产扩张线是一条经过原点的射线。

（2）从④式中解出 $K$ 关于 $L$ 的表达式后，代入③式中，就可以解出 $K$ 的表达式：

$$K=q^{\frac{1}{\alpha+\beta}}\left(\frac{\alpha w}{\beta v}\right)^{\frac{\beta}{\alpha+\beta}}\tag{⑤}$$

把⑤式代入④式中，就有：

$$L=q^{\frac{1}{\alpha+\beta}}\left(\frac{\beta v}{\alpha w}\right)^{\frac{\alpha}{\alpha+\beta}}\tag{⑥}$$

把⑤、⑥两式代入目标函数式中，就得到了总成本函数：

$$TC=Bq^{\frac{1}{\alpha+\beta}}w^{\frac{\beta}{\alpha+\beta}}v^{\frac{\alpha}{\alpha+\beta}}$$

其中 $B=\left(\frac{\alpha}{\beta}\right)^{\frac{\beta}{\alpha+\beta}}+\left(\frac{\beta}{\alpha}\right)^{\frac{\alpha}{\alpha+\beta}}$。

（3）如果 $\alpha+\beta=1$，那么总成本的表达式就变为 $TC=Bv^\alpha w^\beta q$，即 $TC$ 和 $q$ 成比例。
