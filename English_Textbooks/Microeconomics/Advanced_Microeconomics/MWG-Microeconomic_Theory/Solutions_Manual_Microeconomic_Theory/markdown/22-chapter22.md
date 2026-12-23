---
title: "Chapter 22 Solutions: Welfare Economics and Axiomatic Bargaining"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "621–671"
printed_pages: "22-1—22-51"
transcribed: "2026-12-02"
---

# Chapter 22　Welfare Economics and Axiomatic Bargaining

**22.B.1**　The set of alternatives $X$ in an exchange economy (Example 22.B.1) is given by $X=\{\sum_{i=1}^{I}x_i\le\sum_{i=1}^{I}\omega_i\}$, where $(\omega_i)_{i=1}^{I}$ is the vector of initial endowments. Observe that this set is convex. A sufficient condition for the UPS in this economy to be convex is that $u_i(\cdot)$ be concave for every $i$. Indeed, suppose that $u'=(u_i(x_i'))_{i=1}^{I}\in U$ and $u''=(u_i(x_i''))_{i=1}^{I}\in U$, where $x',x''\in X$. Then by convexity of $X$ for any $\lambda\in[0,1]$ we must have $\lambda x'+(1-\lambda)x''\in X$. Concavity of $u_i(\cdot)$ implies that $\lambda u_i(x_i')+(1-\lambda)u_i(x_i'')\ge u_i(\lambda x_i'+(1-\lambda)x_i'')$ for any $i$. Then by definition of a UPS we have $\lambda u'+(1-\lambda)u''=(\lambda u_i(x_i')+(1-\lambda)u_i(x_i''))_{i=1}^{I}\in U$.

**22.B.2**　The Lagrangian for the constrained maximization problem can be written as

$$L=v(p_1,p_2)+\lambda\left[(p_1-1)x_1(p_1)+(p_2-2)x_2(p_2)\right].$$

The first-order conditions are obtained by differentiating the Lagrangian with respect to $p_1$, $p_2$ and using Roy’s identity for the quasilinear case:

$$\frac{\partial}{\partial p_1}v(p_1,p_2)=-x_1(p_1);\qquad \frac{\partial}{\partial p_2}v(p_1,p_2)=-x_2(p_2).$$

**22.B.3**　The second-best problem can be written as

$$\max_{p_2}\ v(\hat{p}_1,p_2)+(\hat{p}_1-1)x_1(\hat{p}_1,p_2)+(p_2-1)x_2(\hat{p}_1,p_2),$$

where the last two terms represent the tax revenue which can be, for example, distributed among the population lump-sum. The first-order conditions (22.B.2) are then obtained by differentiating the objective function with respect to $p_2$ and using Roy’s identity for quasilinear utility:

$$\frac{\partial}{\partial p_2}v(\hat{p}_1,p_2)=-x_2(\hat{p}_1,p_2).$$

**22.B.4**　The one-dimensional “boundary” of the UPS in Example 22.B.4 is given parametrically:

$$u(p_2)=\left(v_1(p_2)+(p_2-1)\sum_{i=1}^{I}x_1(p_2),\ v_2(p_2),\ \ldots,\ v_I(p_2)\right).$$

We will examine the “curvature” of this boundary around $p_2=1$. For this purpose, consider the following derivatives:

$$u_1'(p_2)=\sum_{i=2}^{I}x_1(p_2)+(p_2-1)\sum_{i=1}^{I}x_1'(p_2);$$

$$u_k'(p_2)=-x_k(p_2)\qquad\text{for }k>1.$$

(We have used Roy's identity for quasilinear utility: $\partial v(p)/\partial p=-x_1(p)$.)

Furthermore,

$$u_1''(p_2)=x_1'(p_2)+2\sum_{i=2}^{I}x_1'(p_2)+(p_2-1)\sum_{i=1}^{I}x_1''(p_2);$$

$$u_k''(p_2)=-x_k'(p_2)\qquad\text{for }k>1.$$

Substituting $p_2=0$ and observing that $x_1'(p_2)<0$ (by the Law of Demand which holds for the quasilinear case), we can see that

$$u_1'(0)>0,\qquad u_1''(0)<0,\qquad u_1''(0)<0,\qquad u_k''(0)>0.\qquad(*)$$

Now, take any $k>1$, and consider the boundary of the UPS's projection on the plane $(u_1,u_k)$. The slope of this boundary at $p_2=0$ is

$$\frac{du_k}{du_1}=\frac{u_k'(0)}{u_1'(0)}<0,$$

which is not surprising. The curvature of this boundary at this point is equal to

$$\frac{d^2u_k}{du_1^2}=\frac{d}{dp_1}\left(\frac{du_k}{du_1}\right)\cdot\frac{1}{u_1'(0)}=\frac{u_k''(0)u_1'(0)-u_k'(0)u_1''(0)}{(u_1'(0))^3}>0,$$

using the signs in $(*)$.

This, the boundary is convex at $p_2=0$, and the UPS is not concave.

**22.C.1**　(i) $U\subset\mathbb{R}^I$ is symmetric, convex; $W:\mathbb{R}^I\to\mathbb{R}^I$ is increasing, symmetric, strictly concave.

Suppose that $W(u^*)=\max_{u\in U}W(u)$, and $u_j^*\ne u_k^*$. Let

$$u_i^{**}=\begin{cases}u_k^*, & i=j\\ u_j^*, & i=k\\ u_i^*, & i\ne j,\ i\ne k\end{cases}$$

By symmetry of $U$, $u^{**}\in U$. By symmetry of $W(\cdot)$, $W(u^{**})=W(u^*)$. By convexity of $U$, $\frac{1}{2}u^*+\frac{1}{2}u^{**}\in U$. By strict concavity of $W(\cdot)$,

$$W\left(\frac{1}{2}u^*+\frac{1}{2}u^{**}\right)>W(u^*),$$

which contradicts the assumption that $u^*$ was the optimal utility profile in $U$.

(ii) $U\subset\mathbb{R}^I$ is symmetric, strictly convex; $W:\mathbb{R}^I\to\mathbb{R}^I$ is increasing, symmetric concave. Suppose that $W(u^*)=\max_{u\in U}W(u)$, and $u_j^*\ne u_k^*$. Let

$$u_i^{**}=\begin{cases}u_k^*, & i=j\\ u_j^*, & i=k\\ u_i^*, & i\ne j,\ i\ne k\end{cases}$$

By symmetry of $U$, $u^{**}\in U$. By symmetry of $W(\cdot)$, $W(u^{**})=W(u^*)$. By strict convexity of $U$, $\frac{1}{2}u^*+\frac{1}{2}u^{**}\in\text{Interior}(U)$. Therefore,

$$\frac{1}{2}u^*+\frac{1}{2}u^{**}+\epsilon e\in U$$

for $\epsilon>0$ sufficiently small, where $e=(1,\ldots,1)$.

Since $W(\cdot)$ is increasing and concave,

$$W\left(\frac{1}{2}u^*+\frac{1}{2}u^{**}+\epsilon e\right)>W\left(\frac{1}{2}u^*+\frac{1}{2}u^{**}\right)\ge W(u^*),$$

which contradicts the assumption that $u^*$ was the optimal utility profile in $U$.

**22.C.2**　(a) According to Proposition 6.E.1 (Extended Expected Utility Theorem), if the planner's preferences over lotteries satisfy the continuity and extended independence axioms, they can be described by the utility function

$$U(x_1,\ldots,x_I)=u_1(x_1)+\cdots+u_I(x_I).$$

Suppose that all components of the outcome except $x_1$ are fixed. If the planner's preferences are non-paternalistic, then the planner's preferences over lotteries over $x_1$ should coincide with individual $i$'s preferences. But then $u_i(\cdot)$ must be individual $i$'s von Neumann-Morgenstern (vNM) utility function. Since vNM utility functions are defined up to a liner rescaling, we can conclude that the planner's preferences can be represented by a (possibly) nonsymmetric utilitarian SWF:

$$W(v_1,\ldots,v_I)=\beta_1v_1+\cdots+\beta_Iv_I,$$

where $v_i$ is the utility level of individual $i$, and $\beta_i>0$ for every $i$.

(b) If in addition the planner's preference relation is symmetric across individuals, then it can be represented by

$$U(x_1,\ldots,x_I)=u(x_1)+\cdots+u(x_I).$$

Therefore, the planner's preferences can be described by a utilitarian social welfare function where all individuals are ascribed identical utility functions.

**22.C.3**　[First printing errata: The definition of a Paretian social utility function should be strengthened. It should say that, in addition, $U(p)\ge U(p')$ whenever $U_i(p)\ge U_i(p')$ for every $i$.]

　(a) Let final outcome 1 give the object to individual 1, and final outcome 2 give the object to individual 2. If $p$ is the probability of implementing outcome 1, then $U(p)=u_1p+u_2(1-p)$. If we are indifferent between outcome 1 for sure and outcome 2 for sure, we must have

$$U(1)=u_1=U(0)=u_2 .$$

But then $U(p)=u_1p+u_1(1-p)=u_1$ regardless of $p$, i.e. all the lotteries are socially indifferent. This means that the society does not care how expected utility is distributed between the two individuals. This conclusion follows from the linearity imposed by the independence axiom. For example, if $U(p)$ were a strictly concave function, we would have $U(1/2)>U(0)=U(1)$. In this case, society would prefer to allocate the object using a fair randomization, rather than giving it to either individual with probability one.

　(b) See Figure 22.C.3(a). The vectors $U_1$ and $U_2$ represent the normals to the two agents' indifference curves. The vector $U$ represents the normal to the social indifference curves. The social utility function is Paretian when $U$ lies “between” $U_1$ and $U_2$, i.e. the slope of social indifference curves is between the slopes of individual indifference curves. If $U$ does not lie between $U_1$ and $U_2$, we can find two points $A$ and $B$ such that both individuals prefer $B$ to $A$, while society prefers $A$ to $B$, i.e. the social utility function is not Paretian (see Figure 22.C.3(b)).

![Figure 22.C.3(a)](../images/chapter22/fig22C3a-paretian-normal-between.png)

![Figure 22.C.3(b)](../images/chapter22/fig22C3b-non-paretian-normal.png)

　(c) In this part we will restrict attention to the case where $N=3$ and $I=2$. When the two individuals have the same preferences over lotteries, then the only Paretian social preference over lotteries is the one which agrees with both individuals. Indeed, if a social preference relation does not agree with the individual preferences, there will exist two points $A$ and $B$ such that each individual prefers $B$ to $A$, while society prefers $A$ to $B$ (see Figure 22.C.3(c)). Therefore, in this case the Paretian condition determines the social preference uniquely.

![Figure 22.C.3(c)](../images/chapter22/fig22C3c-same-preference-normal.png)

　　When the two individuals have different preferences, any social preference relation whose indifference curves have the slope between the slopes of the two individuals' indifference curves, is Paretian (see Figure 22.C.3(a)).

　　When the two individuals have strictly opposing preferences, any social utility function satisfies the Paretian property vacuously.

　(d) The social utility function can be written as $U(p)=U\cdot p$, where $U=(u^1,\ldots,u^N)$. Similarly, every individual $i$'s social utility function can be written as $U_i(p)=U_i\cdot p$, where $U_i=(u_i^1,\ldots,u_i^N)$. In the case where $N=3$ and $I=2$, the geometrical analysis in parts (b)-(c) suggests that the social preference function $U(\cdot)$ is Paretian if and only if the vector $U$ lies in the convex cone of $U_1$ and $U_2$, i.e. $U=\beta_1U_1+\beta_2U_2$, with $\beta_1,\beta_2\ge 0$, and $\beta_i>0$ for some $i$. We will show that this result holds generally:

　*Sufficiency:*　Suppose $U(p)=\sum_{i=1}^{I}\beta_iU_i(p)$, where $\beta_i\ne 0$ for every $i$, and $\beta_i>0$ for some $i$. Suppose that $U_i(p)-U_i(p')\ge 0$ for every $i$. Then we must have

$$U(p)-U(p')=\sum_{i=1}^{I}\beta_i\left[U_i(p)-U_i(p')\right]\ge 0 .$$

Suppose furthermore that $U_i(p)-U_i(p')>0$ for every $i$. Then we must have

$$U(p)-U(p')=\sum_{i=1}^{I}\beta_i\left[U_i(p)-U_i(p')\right]\ge \beta_k\left[U_k(p)-U_k(p')\right]>0 .$$

Therefore, $U(\cdot)$ is a Paretian social function.

　*Necessity:*　Let $C$ be the convex cone of $(U_1,\ldots,U_I)$, i.e.

$$C=\left\{\sum_{i=1}^{I}\beta_iU_i\ \Big|\ \beta_i\ge 0\ \text{for all }i\right\}.$$

If $U(\cdot)$ cannot be written as $\sum_{i=1}^{I}\beta_iU_i(p)$, where $\beta_i\ne 0$ for every $i$, and $\beta_i>0$ for some $i$, then either (i) $U$ lies outside $C$, or (ii) $U=0$, i.e. the social functional exhibits complete indifference.

　　In case (i), the Separating Hyperplane Theorem (Theorem M.G.2 in the Mathematical Appendix) says that there exist vectors $c,d\in\mathbb{R}^N$ such that

$$U\cdot d<c \qquad\qquad (1.1)$$

$$c<u\cdot d\quad\text{for every }u\in C . \qquad\qquad (1.2)$$

Substituting $0\in C$ in (1.2), we get $c<0$, which together with (1.1) implies

$$U\cdot d<0 . \qquad\qquad (2.1)$$

Also, inequality (1.2) implies that

$$u\cdot d\ge 0\quad\text{for every }u\in C . \qquad\qquad (2.2)$$

Indeed, if we had $u\cdot d<0$ for some $u\in C$, then by definition of $C$ we would have $\beta u\in C$ for any $\beta\ge 0$, and $(\beta u)\cdot d=\beta(u\cdot d)<c$ for $\beta$ large enough, which contradicts (1.2).

　　Now, take any interior probability distribution $p^*\in\text{Int}(\Delta)$, and $\epsilon>0$ small enough so that $p^*+\epsilon d\in\Delta$. On the one hand, inequality (2.1) implies that $U(p^*+\epsilon d)-U(p^*)=U\cdot(\epsilon d)<0$. On the other hand, inequality (2.2) implies that for every individual $i$, $U_i(p^*+\epsilon d)-U_i(p^*)=U_i\cdot(\epsilon d)\ge 0$, since $U_i\in C$ by construction of $C$. These inequalities show that the social utility function $U(\cdot)$ is not Paretian.

　　In case (ii), observe that by assumption

$$\sum_{i=1}^{I}\beta_iU_i\ne U=0$$

as long as $\beta_i\ge 0$ for all $i$ and $\beta_i>0$ for some $i$.

　　We can formulate the following useful lemma, which is a strengthening of the Supporting Hyperplane Theorem (Theorem M.G.3 in the Mathematical Appendix) in application to convex cones:

　　*Lemma:*　Let $C=\left\{\sum_{i=1}^{I}\beta_iU_i\ \Big|\ \beta_i\ge 0\ \text{for }i=1,\ldots,I\right\}\subseteq\mathbb{R}^N$, where $\sum_{i=1}^{I}\beta_iU_i\ne 0$ as long as $\beta_i\ge 0$ for all $i$, and $\beta_i>0$ for some $i$. $(*)$ Then there exists a vector $d^*\in\mathbb{R}^N$ such that $U_i\cdot d^*<0$ for all $i$.

　　*Proof:*　We will use induction on $N$, the dimensionality of the space. The statement is obvious for $N=1$. Suppose it is true for $N-1$ – dimensional spaces, and look at an $N$ – dimensional space. Observe that $(*)$ implies that $0\notin\text{Int}(C)$. This allows us to use the Supporting Hyperplane Theorem, which implies that there exists a vector $d\in\mathbb{R}^N$ such that $u\cdot d\le 0$ for all $u\in C$. Now, restrict attention to the hyperplane $H_d=\{u\in\mathbb{R}^N\mid u\cdot d=0\}$, which is an $N-1$ – dimensional space. The induction statement implies that there exists a vector $d'\in H_d$ such that $U_i\cdot d<0$ for any $U_i\in H_d$. Now, consider a vector $d^*=d+\epsilon d'$, where $\epsilon>0$ is small enough. First, for any $U_i\notin H_d$ we have $U_i\cdot d>0$, and therefore $U_i\cdot d^*=U_i\cdot d+\epsilon U_i\cdot d'>0$ for $\epsilon$ small enough. Second, for any $U_i\in H_d$ we have $U_i\cdot d^*=U_i\cdot d+\epsilon U_i\cdot d'=\epsilon U_i\cdot d'>0$. Therefore, the statement is true for $N$-dimensional spaces. By induction, it must be true for any $N$. ■

　　Applying the Lemma, we see that $U_i\cdot d<0$ for all $i$. Take any interior probability distribution $p^*\in\text{Int}(\Delta)$, and $\epsilon>0$ small enough so that $p^*+\epsilon d\in\Delta$. On the one hand, we have $U_i(p^*+\epsilon d)-U_i(p^*)=U_i\cdot(\epsilon d)<0$ for all $i$. On the other hand, we know that $U(p^*+\epsilon d)=U\cdot(p^*+\epsilon d)=0=U(p^*)$. Therefore, the social utility function $U(\cdot)$ is not Paretian. This completes the proof.

　　The result says that any social utility function which is Paretian and satisfies the independence axiom corresponds to a weighted utilitarian SWF. The coefficients $\beta_i$ are the weights which the SWF places on the utility of individual $i$. Different individuals can have different weights.

**22.C.4**　(a) Let $\succ_R$ represent the Rawlsian social preference, while $\succ_{LM}$ represent the leximin social preference. Observe that

$$u'\succ_R u\ \Rightarrow\ \min_i u_i'>\min_i u_i\ \Rightarrow\ u_1^{r'}>u_1^{r}\ \Rightarrow\ u'\succ_{LM}u .$$

On the other hand, we can have $u'\sim_R u$ but $u'\succ_{LM}u$, for example when when $u_1^{r'}=u_1^{r}$ and $u_2^{r'}=u_2^{r}$. Thus, leximin is a refinement of the Rawlsian preference.

　(b) Observe that the leximin ordering coincides with the lexicographic ordering above the $45^\circ$ line. As shown in Example 3.C.1, lexicographic preferences cannot be represented by a utility function.

　(c) Suppose $u$ is a LM optimum, but not a Pareto optimum. Then there exists $u'$ such that $u'\ge u$, $u'\ne u$. Let $k=\min\{i\mid u_i^{r'}>u_i^{r}\}$. (Observe that the set is non-empty.) We must have

$$u_i^{r'}=u_i^{r}\quad\text{for any }i<k ,$$

$$u_k^{r'}>u_k^{r} .$$

Thus, $u'\succ_{LM}u$ – contradiction to $u$ being a LM optimum.

**22.C.5**　Let $\underline{u}=\min_i u_i$. Then we can write

$$W_\rho(u)=\left[\sum_i u_i^{1-\rho}\right]^{1/(1-\rho)}=\underline{u}\left[\sum_i\left(\frac{u_i}{\underline{u}}\right)^{1-\rho}\right]^{1/(1-\rho)} .$$

Observe that when $\rho>1$, at least one term in the sum is exactly one, and others may be between zero and one. Thus, the sum in the square brackets is between $1$ and $I$ for $\rho>1$. When $\rho\to\infty$, $1/(1-\rho)\to 0$, and both $1^{1/(1-\rho)}$ and $I^{1/(1-\rho)}$ go to one. Therefore, $W_\rho(u)\to\underline{u}$ as $\rho\to\infty$.
**22.C.6**　(a) See Figure 22.C.6(a).

![Figure 22.C.6(a)](../images/chapter22/fig22C6a-utility-possibility-sets.png)

(b) The utility possibility sets for quasilinear economies are of the form

$$U=\left\{u\in\mathbb{R}^I\left|\sum_{i=1}^I u_i\leq\sum_{i=1}^I \bar u_i\right.\right\},\quad U'=\left\{u\in\mathbb{R}^I\left|\sum_{i=1}^I u_i\leq\sum_{i=1}^I \bar u_i'\right.\right\} .$$

If $U'$ passes the weak compensation test over $(U,u)$, then by definition there exists a $u'\in U'$ such that $u_i'\geq\bar u_i$ for every $i$. Adding up, we obtain $\sum_{i=1}^I u_i'\geq\sum_{i=1}^I \bar u_i$. On the other hand, $u'\in U'$ implies $\sum_{i=1}^I u_i'\leq\sum_{i=1}^I \bar u_i'$. Combining, we see that $\sum_{i=1}^I \bar u_i\leq\sum_{i=1}^I \bar u_i'$, i.e. $\bar u'$ is a utilitarian improvement over $\bar u$. Also, the last inequality implies that $U\subset U'$, i.e. $U'$ passes a strong compensation test over $U$.

This argument is graphically illustrated in Figure 22.C.6(b). If we use a nonutilitarian SWF, $\bar u'$ may not be an improvement over $\bar u$.

![Figure 22.C.6(b)](../images/chapter22/fig22C6b-utilitarian-improvement.png)

**22.C.7**　[First printing errata: “differing only in distribution of the initial endowments” should be interpreted to allow for different initial endowments.] Take two consumers with utility functions

$$u_1(x_{11},x_{21})=x_{11}^{1/3}x_{21}^{2/3},\qquad u_2(x_{12},x_{22})=x_{12}^{2/3}x_{22}^{1/3} .$$

Take the total endowments for $U$ to be $(2,1)$, and the total endowments for $U'$ to be $(1,2)$. Choose then individual initial endowments to be

$$\omega_1=(2-\varepsilon,1-\varepsilon),\quad \omega_2=(\varepsilon,\varepsilon)\qquad\text{for } U,$$

$$\omega_1=(\varepsilon,\varepsilon),\quad \omega_2=(1-\varepsilon,2-\varepsilon)\qquad\text{for } U' .$$

For $\varepsilon>0$ small enough, the competitive equilibria in the two economies will yield utility vectors $u$ and $u'$ located as in Figure 22.C.7 in the textbook.

**22.C.8**　(a) See Figure 22.C.8(a) for a situation where Kaldor comparability is possible. Kaldor comparability is not possible in Figure 22.C.7, in the textbook.

![Figure 22.C.8(a)](../images/chapter22/fig22C8a-kaldor-comparable.png)

(b) A relation $\succ$ is asymmetric if $a\succ b$ and $b\succ a$ cannot hold at once. If $(U',u')$ passes the Kaldor compensation test over $(U,u)$, then by definition $U'$ passes the weak compensation test over $(U,u)$, therefore, again by definition, $(U,u)$ does not pass the Kaldor compensation test over $(U',u')$. Therefore, Kaldor comparability is asymmetric.

(c) See Figure 22.C.8(b). $(U',u')$ passes the Kaldor compensation test over $(U,u)$, and $(U'',u'')$ passes the Kaldor compensation test over $(U',u')$. But $U''$ does not pass the weak compensation test over $(U,u)$, and, therefore, $(U'',u'')$ does not pass the Kaldor compensation test over $(U,u)$.

![Figure 22.C.8(b)](../images/chapter22/fig22C8b-intransitive-kaldor.png)
**22.D.1**　(a) $F(\tilde u_1,\tilde u_2,\tilde u_3)$ is always complete, since we always have either $x\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,y$ or $y\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,x$ (or both).

$F$ is Paretian:

$$\begin{aligned}
&\tilde u_i(x)\geq\tilde u_i(y)\ \text{for every } i &&\Rightarrow\ x\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,y,\\
&\tilde u_i(x)>\tilde u_i(y)\ \text{for every } i &&\Rightarrow\ x\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,y \text{ and not } y\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,x\\
& &&\Rightarrow\ x\,F_P(\tilde u_1,\tilde u_2,\tilde u_3)\,y,\\
&\tilde u_i(y)\geq\tilde u_i(x)\ \text{for every } i &&\Rightarrow\ y\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,x,\\
&\tilde u_i(y)>\tilde u_i(x)\ \text{for every } i &&\Rightarrow\ y\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,x \text{ and not } x\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,y\\
& &&\Rightarrow\ y\,F_P(\tilde u_1,\tilde u_2,\tilde u_3)\,x.
\end{aligned}$$

$F$ satisfies PI, since whenever $\tilde u_i(x)=\tilde u_i'(x)$ and $\tilde u_i(y)=\tilde u_i'(y)$, we have $\tilde u_i(\cdot)\equiv\tilde u_i'(\cdot)$ (there are no other alternatives).

Suppose in negation that $F$ can be represented by a social welfare function $W(\cdot)$. Choose a utility profile $(\tilde u_1,\tilde u_2,\tilde u_3)$ so that

$$\tilde u_1(x)=\tilde u_2(x)=\tilde u_3(x)=1,\quad \tilde u_1(y)=\tilde u_2(y)=1,\quad \tilde u_3(y)=2 .$$

Then by definition of $F$ we have $y\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,x$, but not $x\,F(\tilde u_1,\tilde u_2,\tilde u_3)\,y$, i.e. $y\,F_P(\tilde u_1,\tilde u_2,\tilde u_3)\,x$. This implies that $W(1,1,2)>W(1,1,1)$. Now choose another utility profile, $(\tilde u_1',\tilde u_2',\tilde u_3')$, so that

$$\tilde u_1'(y)=\tilde u_2'(y)=\tilde u_3'(y)=1,\quad \tilde u_1'(x)=\tilde u_2'(x)=1,\quad \tilde u_3'(x)=2 .$$

Then by definition of $F$ we have $x\,F(\tilde u_1',\tilde u_2',\tilde u_3')\,y$. This implies that $W(1,1,1)\leq W(1,1,2)$ – contradiction to the previous paragraph.

(b) The Paretian condition fails to be satisfied, since we can take $\tilde u\in\mathcal{U}^I$ such that $\tilde u_i(x)<\tilde u_i(y)$ for all $i$, and we still have $x\,F_P(\tilde u_1,\ldots,\tilde u_I)\,y$. All the other conditions of Proposition 22.D.1 are satisfied. However, $F$ cannot be represented by means of a social welfare function. Indeed, suppose that $\succsim$ is a social preference relation on utility vectors which represents $F$. Choose a utility profile $\tilde u$ so that $\tilde u_1(x)=\tilde u_2(x)=\tilde u_3(x)=0$, and $\tilde u_1(y)=\tilde u_2(y)=\tilde u_3(y)=1$. Since $x\,F_P(\tilde u_1,\ldots,\tilde u_I)\,y$, we must have $(0,0,0)\succ(1,1,1)$. On the other hand, consider a utility profile $\tilde u'$ such that $\tilde u_1'(x)=\tilde u_2'(x)=\tilde u_3'(x)=1$, and $\tilde u_1'(y)=\tilde u_2'(y)=\tilde u_3'(y)=0$. Now we must again have $x\,F_P(\tilde u_1',\ldots,\tilde u_I')\,y$, which implies $(1,1,1)\succ(0,0,0)$. Contradiction.

(c) Consider the Borda count.

**22.D.2**　Take a profile of utility functions $\tilde u\in\mathcal{U}^I$ with $\tilde u_i(x)=u_i$, $\tilde u_i(y)=u_i'$, and $\tilde u_i(z)=u_i$ for every $i$. Since $u\succsim u'$ using the pair $x,y$, we must have $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$. By the Pareto property, we also have $z\,F(\tilde u_1,\ldots,\tilde u_I)\,x$. Hence, by the transitivity of $F(\tilde u_1,\ldots,\tilde u_I)$, we obtain $z\,F(\tilde u_1,\ldots,\tilde u_I)\,y$.

**22.D.3**　(i) Let $u'\geq u$, where $u,u'\in\mathbb{R}^I$. Choose two alternatives $x,y\in X$ and a utility profile $\tilde u\in\mathcal{U}^I$ such that $\tilde u_i(x)=u_i'$, $\tilde u_i(y)=u_i$ for all $i$. Since the functional $F$ is Paretian, $\tilde u_i(x)=u_i'\geq\tilde u_i(y)=u_i$ for all $i$ implies that $x\,F_P(\tilde u)\,y$. Since the functional is represented by the social preference relation $\succsim$, we must have $\tilde u(x)=u'\succsim\tilde u(y)=u$.

(ii) Let $u'\gg u$, where $u,u'\in\mathbb{R}^I$. Choose two alternatives $x,y\in X$ and a utility profile $\tilde u\in\mathcal{U}^I$ such that $\tilde u_i(x)=u_i'$, $\tilde u_i(y)=u_i$ for all $i$. Since the functional $F$ is Paretian, $\tilde u_i(x)=u_i'>\tilde u_i(y)=u_i$ for all $i$ implies that $x\,F_P(\tilde u)\,y$. Since the functional is represented by the social preference relation $\succsim$, we must have $\tilde u(x)=u'\succ\tilde u(y)=u$.
**22.D.4**　The social welfare functional is defined by

$$x\,F(\tilde u_1,\ldots,\tilde u_I)\,y \iff \tilde u_{h_j}(x)\geq\tilde u_{h_j}(y)\ \text{for } j=1,\ldots,k \text{ and } (\tilde u_{h_k}(x)>\tilde u_{h_k}(y) \text{ or } k=n)\ \text{for some } k\leq n .$$

(a) Pareto: Suppose $\tilde u_i(x)\geq\tilde u_i(y)$ for every $i$. Then $\tilde u_{h_j}(x)\geq\tilde u_{h_j}(y)$ for every $k=1,\ldots,n$, which implies $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$. If, moreover, $\tilde u_i(x)>\tilde u_i(y)$, then we know that $\tilde u_{h_1}(x)>\tilde u_{h_1}(y)$, which implies $x\,F_P(\tilde u_1,\ldots,\tilde u_I)\,y$.

Pairwise Independence: Let $x,y\in X$ and $(\tilde u_1,\ldots,\tilde u_I)\in\mathcal{U}^I$, $(\tilde u_1',\ldots,\tilde u_I')\in\mathcal{U}^I$, with $\tilde u_i(x)=\tilde u_i'(x)$ and $\tilde u_i(y)=\tilde u_i'(y)$ for all $i$. Then

$$x\,F(\tilde u_1,\ldots,\tilde u_I)\,y \iff \tilde u_{h_j}(x)\geq\tilde u_{h_j}(y)\ \text{for } j=1,\ldots,k \text{ and } (\tilde u_{h_k}(x)>\tilde u_{h_k}(y) \text{ or } k=n)$$

$$\iff \tilde u_{h_j}'(x)\geq\tilde u_{h_j}'(y)\ \text{for } j=1,\ldots,k \text{ and } (\tilde u_{h_k}'(x)>\tilde u_{h_k}'(y) \text{ or } k=n) \iff x\,F(\tilde u_1',\ldots,\tilde u_I')\,y .$$

Does not allow interpersonal comparisons: Let $\tilde u_i'(x)=\beta_i\tilde u_i(x)+\alpha_i$ for all $i$ and $x$, with $\beta_i>0$ for all $i$. Then for all $x,y\in X$

$$x\,F(\tilde u_1,\ldots,\tilde u_I)\,y \iff \tilde u_{h_j}(x)\geq\tilde u_{h_j}(y)\ \text{for } j=1,\ldots,k \text{ and } (\tilde u_{h_k}(x)>\tilde u_{h_k}(y) \text{ or } k=n)$$

$$\iff \tilde u_{h_j}'(x)\geq\tilde u_{h_j}'(y)\ \text{for } j=1,\ldots,k \text{ and } (\tilde u_{h_k}'(x)>\tilde u_{h_k}'(y) \text{ or } k=n) \iff x\,F(\tilde u_1',\ldots,\tilde u_I')\,y .$$

Thus, $F(\tilde u_1,\ldots,\tilde u_I)=F(\tilde u_1',\ldots,\tilde u_I')$.

(b) When $n=1$, $F$ can be generated from a social welfare function

$$W(u_1,\ldots,u_I)=u_{h_1} .$$

When $n>1$, $F$ cannot be generated from a social welfare function, since it induces lexicographic social preferences on utility profiles $(u_{h_1},u_{h_2})$ (for simplicity we keep utilities of all other agent constants), and as we know from Example 3.C.1, such preferences cannot be represented by a utility function.

(c) Let $k$ be the dictator. Suppose in negation that $b_j\neq 0$ for some $j$. Then take any $x,y\in X$ and $(\tilde u_1,\ldots,\tilde u_I)\in\mathcal{U}^I$ such that $\tilde u_i(x)=\tilde u_i(y)$ for $i\neq j,k$, $\tilde u_k(x)=\tilde u_k(y)+b_j/2$, and $\tilde u_j(x)=\tilde u_j(y)-b_k$. Then agent $k$ prefers $x$ to $y$, while $W(\tilde u_1(x),\ldots,\tilde u_I(x))-W(\tilde u_1(y),\ldots,\tilde u_I(y))=b_jb_k/2-b_jb_k<0$, i.e. socially $y$ is preferred to $x$. This contradicts agent $k$ being a dictator.

**22.D.5**　We will prove Arrow's impossibility theorem (Proposition 21.C.1) only for the case where preference domain allows no indifference: $\mathcal{A}=\mathcal{P}^I$. (Remark: To extend the proof to the domain $\mathcal{A}=\mathcal{R}^I$, one needs to bring the definition of a Paretian social welfare functional defined on preferences, Definition 21.C.2, in correspondence with the corresponding definition for a functional defined on utility profiles, Definition 22.D.2.)

For every social welfare functional $F(\cdot)$ defined on preference profiles from $\mathcal{P}^I$ we can construct a social welfare functional $F'(\cdot)$ on utility functions by letting $F'(\tilde u_1,\ldots,\tilde u_I)=F(\succsim_1,\ldots,\succsim_I)$, where $\succsim_i$ is the preference relation induced by the utility function $\tilde u_i(\cdot)$.

F′() inherits the Pareto property from F():

(i) If $\tilde u_i(x)\geq\tilde u_i(y)$ for all $i$, then either $x\succ_i y\ \forall i$ or $x=y$. In the first case, we must have $x\,F_P(\succsim_1,\ldots,\succsim_I)\,y$ since $F(\cdot)$ is Paretian (Definition 21.C.2). In both cases, therefore, we have $x\,F(\succsim_1,\ldots,\succsim_I)\,y$, and correspondingly $x\,F'(\tilde u_1,\ldots,\tilde u_I)\,y$.

(ii) If $\tilde u_i(x)\geq\tilde u_i(y)$ for all $i$, then $x\succ_i y\ \forall i$. Since $F(\cdot)$ is Paretian (Definition 21.C.2), we must have $x\,F_P(\succsim_1,\ldots,\succsim_I)\,y$, and correspondingly $x\,F_P'(\tilde u_1,\ldots,\tilde u_I)\,y$.

Thus, both parts of definition 22.D.2 are satisfied.

F′() inherits the Pairwise Independence property from F():

Suppose that $\tilde u_i(x)=\tilde u_i'(x)$ and $\tilde u_i(y)=\tilde u_i'(y)$ for all $i$. This implies that $x\succsim_i y\iff\tilde u_i(x)\geq\tilde u_i(y)\iff\tilde u_i'(x)\geq\tilde u_i'(y)\iff x\succsim_i' y$, and that $y\succsim_i x\iff\tilde u_i(y)\geq\tilde u_i(x)\iff\tilde u_i'(y)\geq\tilde u_i'(x)\iff y\succsim_i' x$.

Since $F(\cdot)$ satisfies PI (Definition 21.C.3), we therefore have

$$x\,F(\tilde u_1,\ldots,\tilde u_I)\,y \iff x\,F(\succsim_1,\ldots,\succsim_I)\,y \iff x\,F(\succsim_1',\ldots,\succsim_I')\,y \iff x\,F'(\tilde u_1',\ldots,\tilde u_I')\,y .$$

Therefore, $F'(\cdot)$ satisfies PI (Definition 22.D.3).

F′() does not allow interpersonal comparisons of utility:

Suppose that for all $i$ and $x$ we have $\tilde u_i'(x)=\beta_i\tilde u_i(x)+\alpha_i$, with $\beta_i>0$. Then for all $x,y$ we have

$$x\succsim_i y \iff \tilde u_i(x)\geq\tilde u_i(y) \iff \beta_i\tilde u_i'(x)+\alpha_i\geq\beta_i\tilde u_i'(y)+\alpha_i \iff \tilde u_i'(x)\geq\tilde u_i'(y) \iff x\succsim_i' y .$$

Therefore, $\succsim_i$ and $\succsim_i'$ represent the same preferences, and

$$x\,F'(\tilde u_1,\ldots,\tilde u_I)\,y \iff x\,F(\succsim_1',\ldots,\succsim_I')\,y \iff x\,F(\succsim_1,\ldots,\succsim_I)\,y \iff x\,F'(\tilde u_1,\ldots,\tilde u_I)\,y .$$

Therefore, $F'(\cdot)$ does not allow interpersonal comparisons of utility (Definition 2.D.5).

A dictator for F′() is a dictator for F():

Suppose that $h$ is a dictator for $F'(\cdot)$, i.e., that for every pair $x,y\in X$ $\tilde u_h(x)>\tilde u_h(y)$ implies that $x\,F_P'(\tilde u_1,\ldots,\tilde u_I)\,y$. Then for every $x,y\in X$ we have

$$x\succ_h y \Rightarrow \tilde u_h(x)>\tilde u_h(y) \Rightarrow x\,F_P'(\tilde u_1,\ldots,\tilde u_I)\,y \Rightarrow x\,F_P(\succsim_1,\ldots,\succsim_I)\,y .$$

Therefore, $h$ is a dictator for $F(\cdot)$.

Therefore, for every Paretian, PI social welfare functional $F(\cdot)$ defined on preference profiles we can construct a Paretian, PI social welfare functional $F'(\cdot)$ on utility functions which does not allow interpersonal comparisons of utility, so that a dictator for $F'(\cdot)$ is a dictator for $F(\cdot)$. Proposition 22.D.3 establishes that $F'(\cdot)$ admits a dictator, and therefore, so does $F(\cdot)$. This establishes Arrow's impossibility theorem.

**22.D.6**　(a) Since SWF is defined up to a monotonic transformation, we can always normalize the nonsymmetric utilitarian SWF $W(u)=\sum_i b_i u_i$ so that $\sum_i b_i=1$. Then we can write

$$W(u)=\sum_i b_i u_i=\bar u+\sum_i b_i(u_i-\bar u) .$$

(b) [First printing errata: we need to assume concavity of $W(\cdot)$.] Suppose in negation that $g(u_1-\bar u,\ldots,u_I-\bar u)<0$, where $\bar u=\frac{1}{I}\sum_j u_j$. Observe that for every $i$ we have $\frac{1}{I!}\sum_\pi u_{\pi(i)}=\bar u$, where the sum is taken over all permutations of agents. Since $g(\cdot)$ is symmetric, we must have

$$g(u_{\pi(1)}-\bar u,\ldots,u_{\pi(I)}-\bar u)=g(u_1-\bar u,\ldots,u_I-\bar u)<0$$

for every permutation $\pi$ of agents. Let $u_\pi=(u_{\pi(1)},\ldots,u_{\pi(I)})$ for every permutation $\pi$. On one hand, we have $W\left(\frac{1}{I!}\sum_\pi u_\pi\right)=W(\bar u,\ldots,\bar u)=\bar u-g(0)=\bar u$.

On the other hand, we have

$$\frac{1}{I!}\sum_\pi W(u_\pi)=\frac{1}{I!}\sum_\pi \left(\bar u-g(u_{\pi(1)}-\bar u,\ldots,u_{\pi(I)}-\bar u)\right)$$

$$=\frac{1}{I!}\sum_\pi \left(\bar u-g(u_1-\bar u,\ldots,u_I-\bar u)\right)=\bar u-g(u_1-\bar u,\ldots,u_I-\bar u)>\bar u=W\left(\frac{1}{I!}\sum_\pi u_\pi\right),$$

which contradicts the concavity of $W(\cdot)$. Intuitively, concavity of $W(\cdot)$ means that the SWF favors equality. In order for inequality to be penalized, we need to have $g(u_1-\bar u,\ldots,u_I-\bar u)\geq g(0)=0$.

(c) The symmetric Rawlsian welfare function can be written as

$$W(u)=\min(u_1,\ldots,u_I)=\bar u+\min(u_1-\bar u,\ldots,u_I-\bar u) .$$

As for the asymmetric Rawlsian social welfare function, it is invariant to identical changes of origins and therefore cannot be expressed in the form (22.D.1). For example, take $W(u_1,u_2)=\min(b_1u_1,b_2u_2)$ with $b_2>b_1>0$. Take two utility vectors $u'=(1,0)$, $u''=(0,1)$. Then $W(u')=W(u'')=0$, and at the same time

$$W(u_1'-1,u_2'-1)=-a_2<-a_1=W(u_1''-1,u_2''-1) .$$

(d) Take, for example, $W(u)=\bar u-\sum_i k(u_i-\bar u)^2$ with $k\geq 0$. This SWF punishes for a variance of utilities; it is more sensitive to inequality than the utilitarian SWF, but less sensitive than the Rawlsian SWF.

(e) If $g(\cdot)$ is homogeneous of degree one, $g(\alpha z)=\alpha g(z)$ for all $\alpha\geq 0$. Differentiation with respect to $\alpha$ yields $z\cdot\nabla g(\alpha z)=g(z)$. Substituting $\alpha=0$, we obtain $g(z)=z\cdot\nabla g(0)$, i.e. $g(\cdot)$ is linear.
**22.D.7**　(a) $W_\rho(\lambda u)=\left[\sum_i (\lambda u_i)^{1-\rho}\right]^{1/(1-\rho)}=\lambda\left[\sum_i u_i^{1-\rho}\right]^{1/(1-\rho)}=\lambda\,W_\rho(u)$, therefore, the social preferences are invariant to common changes in units.

(b) Let $W_\rho'(u)=W_\rho(u+a)$. When does $W_\rho'(u)$ induce the same social preferences as $W_\rho(u+a)$? To answer the question, we can look at marginal rates of substitution:

$$MRS_{i,j}=\frac{\partial W_\rho(u)/\partial u_j}{\partial W_\rho(u)/\partial u_i}=\left(\frac{u_j}{u_i}\right)^{-\rho} ;\quad MRS'_{i,j}=\frac{\partial W_\rho'(u)/\partial u_j}{\partial W_\rho'(u)/\partial u_i}=\left(\frac{u_j+a}{u_i+a}\right)^{-\rho} .$$

For social preferences to be invariant to $a$, we need to have $MRS_{i,j}=MRS'_{i,j}$, which implies $\left(\frac{u_j}{u_i}\right)^{-\rho}=\left(\frac{u_j+a}{u_i+a}\right)^{-\rho}$. This holds for $\rho=0$ (both sides are equal to one) and $\rho=\infty$ (both sides are equal $\infty$ when $u_j<u_i$, $0$ when $u_j>u_i$, one when $u_j=u_i$). For $0<\rho<\infty$, marginal rates of substitution can only be equalized if $\frac{u_j}{u_i}=\frac{u_j+a}{u_i+a}$, which cannot hold unless $u_i=u_j$ or $a=0$.

**22.D.8**　(a) If $f(\cdot)$ is an increasing function, we have

$$W(f(u_1),\ldots,f(u_I))=\min(f(u_1),\ldots,f(u_I))=f(\min(u_1,\ldots,u_I))=f(W(u_1,\ldots,u_I)) .$$

Therefore, $W(f(u_1),\ldots,f(u_I))$ induces the same social ordering as $W(u_1,\ldots,u_I)$.

(b) If $f(\cdot)$ is an increasing function, we have

$$W(f(u_1),\ldots,f(u_I))=\max(f(u_1),\ldots,f(u_I))=f(\max(u_1,\ldots,u_I))=f(W(u_1,\ldots,u_I)) .$$

Therefore, $W(f(u_1),\ldots,f(u_I))$ induces the same social ordering as $W(u_1,\ldots,u_I)$.

(c) If $k$ the dictator, we can use $W(u)=u_k$. If $f(\cdot)$ is an increasing function, we have

$$W(f(u_1),\ldots,f(u_I))=f(u_k)=f(W(u_1,\ldots,u_I)) .$$

Therefore, $W(f(u_1),\ldots,f(u_I))$ induces the same social ordering as $W(u_1,\ldots,u_I)$.

(d) We can find a monotone increasing transformation of the utility axis which increases $u_1'$, $u_2'$, while keeping $u_1$, $u_2$ unchanged. For example, pick $a\in(0,1)$ and $b>1$ and consider the following ordinal transformation:

$$f(u)=\begin{cases} u, & u\leq u_1,\\ u_1+a(u-u_1), & u<u_1,\\ u_2+b(u-u_2), & u>u_2 .\end{cases}$$

Suppose that $W(u_1',u_2')=W(u_1,u_2)$. Since $W$ is invariant to $f$, we must also have $W(f(u_1'),f(u_2'))=W(f(u_1),f(u_2))$. And from the way $f$ was constructed, $W(u_1,u_2)=W(f(u_1),f(u_2))$. All this together implies $W(u_1',u_2')=W(f(u_1'),f(u_2'))$. But this contradicts $W$ being increasing, since $u_1'>f(u_1')$, $u_2'>f(u_2')$. Therefore, we cannot have $W(u_1',u_2')=W(u_1,u_2)$.

Geometrically this implies that social indifference curves above the $45^{\circ}$ line cannot have a slope between zero and infinity. The same argument, of course, works below the $45^{\circ}$ line (by switching $u_1$ and $u_2$). Thus, we are left with four possibilities regarding slopes of indifference curves above and below the $45^{\circ}$ line:

- $0$ above the line, $0$ below the line: 2 is a dictator;
- $0$ above the line, $\infty$ below the line: anti-Rawlsian SWF;
- $\infty$ above the line, $0$ below the line: Rawlsian SWF;
- $\infty$ above the line, $\infty$ below the line: 1 is a dictator.

**22.E.1**　(a) Egalitarian solution $f_e(U)$ (Example 22.E.1) solves $\max_U\min_i u_i$.

- IUO is satisfied by construction (see footnote 26 in text).
- Paretian: Suppose $u^*=f_e(U)$. Suppose in negation that $u'\in U$ and $u'\gg u$. We then have $\max_U\min_i u_i'>\max_U\min_i u_i$, which contradicts $u^*$ being the egalitarian solution.
- Symmetry: follows from Exercise 22.C.1.
- Individual rationality: Suppose $u^*=f_e(U)$. Since $u^*$ solves $\max_U\min_i u_i$ and $0\in U$, we must have $\min_i u_i^*\geq 0$.

(b) Utilitarian solution $f_u(U)$ (Example 22.E.2) solves $\max_{U\cap\mathbb{R}^I_+}\sum_i u_i$.

- IUO is satisfied by construction (see footnote 26 in text).
- Paretian: Suppose $u^*=f_u(U)$. Suppose in negation that $u'\in U$ and $u'\gg u$. We then have $\sum_i u_i'>\sum_i u_i$, which contradicts $u^*$ being the utilitarian solution.
- Symmetry: follows from Exercise 22.C.1.
- Individual rationality: $f_u(U)\geq 0$ by definition, since the maximization domain is restricted to the positive orthant.

(c) Nash solution (Example 2.E.3) solves $\max_{U\cap\mathbb{R}^I_+}\sum_i\ln u_i$.

- IUO is satisfied by construction (see footnote 26 in text).
- Paretian: Suppose $u^*=f_n(U)$. Suppose in negation that $u'\in U$ and $u'\gg u$. We then have $\sum_i\ln u_i'>\sum_i\ln u_i$, which contradicts $u^*$ being the Nash solution.
- Symmetry: follows from Exercise 22.C.1.
- Individual rationality: $f_n(U)\geq 0$ by definition, since the maximization domain is restricted to the positive orthant.

(d) Kalai-Smorodinsky solution (Example 2.E.4) is $f_k(U)=t^*(u_1(U),u_2(U))$, where $t^*=\max\{t\,|\,t(u_1(U),u_2(U))\in U\}$.

- IUO is satisfied by construction (see footnote 26 in text).
- Paretian: Suppose $u^*=f_k(U)$. Suppose in negation that $u'\in U$ and $u'\gg u$. Let $t=\min_i(u_i'/u_i(U))>t^*$. We then have $t(u_1(U),u_2(U))\leq u'$ and therefore $t(u_1(U),u_2(U))\in U$, which contradicts $u^*$ being the Kalai-Smorodinsky solution.
- Symmetry: If $U$ is symmetric, then $u_1(U)=u_2(U)$, and therefore

$$f_{k1}(U)=tu_1(U)=tu_2(U)=f_{k2}(U) .$$

- Individual rationality: since $t=0$ is feasible, we must have $t^*\geq 0$. Therefore, $f_k(U)\geq 0$.
**22.E.2**　Take a vector of weights $(\lambda_1,\ldots,\lambda_I)\gg 0$. Then define

(a) Non-symmetric egalitarian solution: solves $\max_U\min_i\lambda_i u_i$.

(b) Non-symmetric utilitarian solution: solves $\max_U\sum_i\lambda_i u_i$.

(c) Non-symmetric Nash solution: solves $\max_U\sum_i\lambda_i\ln u_i$.

(d) Non-symmetric Kalai-Smorodinsky solution: $f_k(U)=t^*(\lambda_1u_1(U),\lambda_2u_2(U))$, where $t^*=\max\{t\,|\,t(\lambda_1u_1(U),\lambda_2u_2(U))\in U\}$.

These solutions satisfy all the axioms which the “standard” solutions satisfy, except symmetry. Weights $(\lambda_i)$ can be interpreted as the relative importance of individuals in bargaining.

**22.E.3**　(a) The Nash solution $f=(f_1,f_2)\in U$ is given by $f=\operatorname{argmax}_U W(u)=\sum_i\ln u_i$. Take the line which separates $U$ and $V=\{u\,|\,W(u)>W(f)\}$. (The existence of such a line follows from the separating hyperplane theorem, Theorem M.G.2 in the Mathematical Appendix.) If the boundary of $U$ is smooth, then this line is tangent to it. We know that the boundary of $V$ is smooth, therefore this line is tangent to its boundary. From the equation of the boundary of $V$, a normal to the line can be written as $(\partial W/\partial u_1,\partial W/\partial u_2)=(1/f_1,1/f_2)$. Since this line passes through $N=(f_1,f_2)$, its equation can be written as

$$\frac{u_1}{f_1}+\frac{u_2}{f_2}=\frac{f_1}{f_1}+\frac{f_2}{f_2}=2 .$$

From this we can see that this line crosses the vertical axis at $A=(0,2f_2)$, and the horizontal axis at $B=(2f_1,0)$. Using similarity of triangles (see Figure 22.E.3(a)), one can deduce that $N$ is the midpoint of $AB$.

![Figure 22.E.3(a)](../images/chapter22/fig22E3a-nash-midpoint.png)

(b) The idea here is that the rescaling should transform the tangent line $AB$ into a line with slope $-1$. Take the rescaling $u_1'=\beta_1u_1$. Then $A$ is mapped into $A'=(0,2\beta_2f_2)$, and $B$ is mapped into $B'=(2\beta_1f_1,0)$. For $A'B'$ to have slope $-1$, we can take, for example, $\beta_1=1/f_1$, for this gives us $A'=(0,1)$ and $B'=(1,0)$. The Nash point in the new utilities will then be $N'=(\beta_1f_1,\beta_2f_2)=(1,1)$. (See Figure 22.E.3(b).)

![Figure 22.E.3(b)](../images/chapter22/fig22E3b-rescaled-nash.png)

Now it is clear that in the new utilities the Nash point $N'$ is both the utilitarian solution (since $U$ is supported at $N'$ by a line $AB$ with slope $-1$) and the egalitarian solution (since $N'$ is at the intersection of the $45^{\circ}$ line and on the boundary of the convex set $U$).

**22.E.4**　(a) The Kalai-Smorodinsky solution (Example 2.E.4) can be written as $f_k(U)=t^*(u_1(U),u_2(U))$, where $t^*=\max\{t\,|\,t(u_1(U),u_2(U))\in U\}$. Take a linear rescaling $u_1'=\beta_1u_1$, and let this rescaling transform $U$ into $U'$. We need to figure out how $f_k(U')=t^{*'}(u_1(U'),u_2(U'))$ relates to $f_k(U)$. First, it is clear that $u_1(U')=\beta_1u_1(U)$. Then

$$t^{*'}=\max\{t'\,|\,t'(u_1(U'),u_2(U'))\in U'\}=\max\{t'\,|\,t'(\beta_1u_1(U),\beta_2u_2(U))\in U'\}=\max\{t'\,|\,t'(u_1(U),u_2(U))\in U\}=t^* .$$

Thus, $f_k(U')=t^*(u_1(U'),u_2(U'))=t^*(\beta_1u_1(U),\beta_2u_2(U))$. This means that $f_{k1}(U')=\beta_1f_{k1}(U)$, i.e. $f_k$ is independent of utility units.

(b) Take $U=\{u\,|\,u_1+u_2\leq 2\}$, $U'=\{u\,|\,u_1+u_2\leq 2,\ u_2\leq 1\}$. We have $U'\subset U$, and by symmetry $f_k(U)=(1,1)$. At the same time, $u_1(U')=2$ and $u_2(U')=1$, which implies that $f_{k2}(U')/f_{k1}(U')=1/2$. Therefore, $f_k(U')\neq(1,1)=f_k(U)$. Thus, the Kalai-Smorodinsky solution does not satisfy IIA.

**22.E.5**　(a) The egalitarian solution can be written as $f_e(U)=t^*e$, where $e=(1,\dots,1)$, and $t^*=\max\{t\,|\,te\in U\}$.

(i) First we show that the egalitarian solution satisfies the four properties. The properties of IUO, Pareto, and symmetry are shown in Exercise 22.E.1.

Monotonicity: let $U\subset U'$. Then $t^{*'}=\max\{t\,|\,te\in U'\}\geq t^*=\max\{t\,|\,te\in U\}$, and therefore $f_e(U')=t^{*'}e\geq f_e(U)=t^*e$.

(ii) Now we show that a solution that satisfies the four properties is egalitarian. We will show this only for utility possibility sets for which the weak and strong Pareto properties coincide. (The general proof is more difficult.)

Independence of utility origins allows us to normalize the threat point to be the origin, and to write our solution as $f(U)$. Now, consider an arbitrary UPS $U$ and let its egalitarian solution be $f_e(U)=(a,\dots,a)$. Define $U'=\{u\in\mathbb{R}^I_+\,|\,\sum_i u_i\leq Ia\}$. The properties of Pareto and symmetry of $f(\cdot)$ imply that $f(U')=(a,\dots,a)$. Since $U\cup U'\subset U$, by monotonicity of $f(\cdot)$ we must have $f(U\cup U')\leq f(U')=(a,\dots,a)$. But we know that $(a,\dots,a)\in U\cup U'$. By (strict) Pareto optimality of $f(U')$, we must therefore have $f(U\cup U')=(a,\dots,a)$. Now, since $U\cup U'\subset U$, by monotonicity of $f(\cdot)$ we must have $f(U)\geq f(U\cup U')=(a,\dots,a)=f_e(U)$. But we know from (i) that $f_e(U)$ is a (weak) Pareto optimum in $U$. Therefore, it is also a strict Pareto optimum, and we must have $f(U)=f_e(U)$.

(b) Independence of utility origins allows us to normalize the threat point to be the origin, and to write our solution as $f(U)$. Let us start with looking at the family of symmetric UPS with linear boundaries:

$$U(a)=\{u\in\mathbb{R}^I_+\,|\,\sum_i u_i\leq a\},$$

and let us define $v(a)=f(U(a))$. First we establish that $v(a)$ is continuous in $a\in[0,+\infty)$. By Pareto optimality $\sum_i v_i(a)=a$ for all $a$. Using monotonicity,

$$v(a+\varepsilon)\in\{u\in\mathbb{R}^I_+\,|\,\sum_i u_i=\sum_i v_i(a)+\varepsilon,\ u\geq v(a)\}.$$

This implies that $|v(a+\varepsilon)-v(a)|\leq\varepsilon$. Therefore, $v(\cdot)$ describes a continuous curve. By definition, $v(0)=0$. Also, since $\sum_i v_i(a)=a$, we must have

$$|v(a)|\geq[(a/I)^2]^{1/2}=aI^{-1/2},$$

therefore the curve $v(\cdot)$ is unbounded.

Now, take an arbitrary UPS $U$. On one hand, we have $v(0)=0\in U$. On the other hand, since $v(\cdot)$ is unbounded and $U\cap\mathbb{R}^I_+$ is bounded, we must have $v(a^{\circ})\notin U$ for some $a^{\circ}\in(0,+\infty)$. Since $v(\cdot)$ is continuous and $U$ is closed, there exists an $a'\in(0,a^{\circ})$ such that $v(a')$ lies on the boundary of $U$. Denote $U'=U(a')$, and apply the argument of part (a)(ii) of this exercise to show that $f(U)=f(U')=v(a')$. Thus, for every UPS $U$, $f(U)$ is the intersection of the boundary of $U$ with the curve $v(\cdot)$.

**22.E.6**　The Kalai-Smorodinsky (K-S) solution (Example 2.E.4) can be written as $f_k(U)=t^*(u_1(U),u_2(U))$, where $t^*=\max\{t\,|\,t(u_1(U),u_2(U))\in U\}$.

(i) First we show that the K-S solution satisfies the five properties. The properties of IUO, Pareto, and symmetry are shown in Exercise 22.E.1. The property of IUU is shown in Exercise 22.E.4. Partial monotonicity: let $U'$ expand $U$ in the direction of agent $j\neq i$, i.e. $U\subset U'$ and $u_i(U)=u_i(U')$. Observe that $U\subset U'$ implies $u_j(U)\leq u_j(U')$. Let

$$\hat t=f_j(U)/u_j(U')\leq f_j(U)/u_j(U)=t^*.$$

Then

$$\hat t(u_i(U'),u_j(U'))\leq(u_i(U),f_j(U))=f(U)\qquad(\text{see Figure 22.E.6(a)}).$$

![Figure 22.E.6(a)](../images/chapter22/fig22E6a-partial-monotonicity.png)

Therefore, $\hat t(u_i(U'),u_j(U'))\in U\subset U'$. This implies that

$$t^{*'}=\max\{t'\,|\,t'(u_i(U'),u_j(U'))\in U'\}\geq\hat t.$$

Therefore, $f_j(U')=t^{*'}u_j(U')\geq\hat t u_j(U')\geq\hat t u_j(U)=f_j(U)$.

(ii) Now we show that a solution that satisfies the five properties has to coincide with the K-S solution. Independence of utility origins allows us to normalize the threat point to be the origin, and to write our solution as $f(U)$. Independence of utility units allows us to rescale utilities to normalize $u_1(U)=u_2(U)=1$. Let $f_k(U)$ be the K-S solution for $U$. Once we show that $f(U)=f_k(U)$, independence of utility units and origins of both $f(U)$ and $f_k(U)$ will allow us to extend this equality to all bargaining problems. To show that $f(U)=f_k(U)$, define

$$U'=\{u\,|\,(1-f_{k2}(U))u_1+f_{k1}(U)u_2\leq f_{k1}(U),\ f_{k2}(U)u_1+(1-f_{k1}(U))u_2\leq f_{k2}(U)\}.$$

![Figure 22.E.6(b)](../images/chapter22/fig22E6b-ks-characterization.png)

Geometrically, $U'$ is bounded by two lines: one connecting $f_k(U)$ and $(0,1)$, and the other connecting $f_k(U)$ to $(1,0)$. (See Figure 22.E.6(b).) The properties of symmetry and Pareto imply that $f(U')=f_k(U)$. By convexity of $U$ we have $U'\subset U$. We also have $u_1(U')=u_1(U)=1$, $u_2(U')=u_2(U)=1$. Now we can use partial monotonicity in both directions: $U$ expands $U'$ in the direction of agent 1 $\Rightarrow$ $f_1(U)\geq f_1(U')=f_{k1}(U)$. Also, $U$ expands $U'$ in the direction of agent 2 $\Rightarrow$ $f_2(U)\geq f_2(U')=f_{k2}(U)$. To summarize, $f(U)\geq f_k(U)$. As the Kalai-Smorodinsky solution for $I=2$ is always strictly Pareto optimal (check), this implies $f(U)=f_k(U)$.

**22.E.7**　Let $S\subset I$. For any $u_{-S}\in\mathbb{R}^{I\setminus S}$, define

$$U^S(u_{-S})=\{u_S\in\mathbb{R}^S_+\,|\,(u_S,u_{-S})\in U\}.$$

In words, $U^S(u_{-S})$ is the bargaining set left for coalition $S$ when utilities of the other players have been fixed at $u_{-S}$. Consistency then means that for any $S\subset I$,

$$f_S^I(U)=f^S(U^S(f^I_{-S}(U))).$$

Our solution for any $I$ is given by $f^I(U)=\operatorname{argmax}_U\sum_i g(u_i)$, and uniqueness of argmax is guaranteed by strict convexity of $g(\cdot)$ and convexity of $U$.

Suppose in negation that $f^I(U)$ is not consistent, i.e. that for some $U$ and some $S$ we have $u_S'=f^S(U^S(f^I_{-S}(U)))\neq f_S^I(U)$. This means that $u'=(u_S',f^I_{-S}(U))\in U$ and that

$$\sum_{i\in S}g(u_{Si}')=\max_{U^S(f^I_{-S}(U))}\sum_{i\in S}g(u_i)>\sum_{i\in S}g(f_i^I(U)).$$

But then we have

$$\sum_{i\in I}g(u_i')=\sum_{i\in S}g(u_{Si}')+\sum_{i\in I\setminus S}g(f_i^I(U))>\sum_{i\in S}g(f_i^I(U))+\sum_{i\in I\setminus S}g(f_i^I(U))=\sum_{i\in I}g(f_i^I(U)),$$

which contradicts the definition of $f^I(U)$.

**22.E.8**　Take $I=3$, and let $U=\{u\in\mathbb{R}^3_+\,|\,u_1\leq 1,\ u_1/2+u_2+u_3\leq 1\}$. It is easy to see that $u^1(U)=u^2(U)=u^3(U)=1$. To find the Kalai-Smorodinsky solution, therefore, we solve $\operatorname{Max}\,\{t\,|\,(t,t,t)\in U\}$. This gives $t=0.4$, and therefore $f_k(U)=(0.4,\,0.4,\,0.4)$.

Now, define

$$U'=\{(u_1,u_2)\,|\,(u_1,u_2,0.4)\in U\}=\{(u_1,u_2)\,|\,u_1\leq 1,\ u_1/2+u_2\leq 0.6\}.$$

It is easy to see that $u^1(U')=1$, $u^2(U')=0.6$. To find the Kalai-Smorodinsky solution for this two-dimensional UPS, we solve $\operatorname{Max}\,\{t\,|\,(t,0.6t)\in U'\}$. This gives $t=6/11$. Therefore,

$$f_k^{\{1,2\}}(U')=(t,\,0.6t)=(6/11,\,3.6/11)\neq(0.4,\,0.4).$$

Therefore, the Kalai-Smorodinsky solution is not consistent.

**22.E.9**　(i) The utilitarian solution satisfies IUO, Pareto, and symmetry (Exercise 22.E.1). Since it is given by a maximization problem it satisfies IIA. The utilitarian solution requires comparing utilities across agents, so it clearly does not satisfy IUU.

(ii) The solution given by $f(U)=0\ \forall U$ clearly satisfies all the properties except Pareto.

(iii) The solution $f(U)=(u_1(U),\,0)$ satisfies all properties except symmetry.

(iv) The Kalai-Smorodinsky solution satisfies IUO, Pareto, symmetry (Exercise 22.E.1), and IUU (Exercise 22.E.4), but does not satisfy IIA (Exercise 22.E.4).

(v) Take $f(U,u^{\circ})=f_n(U)$ – the Nash solution where the threat point is taken to be the origin regardless of $u^{\circ}$. Just as the Nash solution, this solution satisfies Pareto, symmetry, IUU and IIA, but it does not satisfy IUO, since now utility origins matter.

**22.E.10**　Take $U=\{u\in\mathbb{R}^2_+\,|\,u_1+u_2\leq 2\}$, $U'=\{u\in\mathbb{R}^2_+\,|\,u_1\leq 1,\ u_2\leq 1\}$. Observe that $U'\subset U$, but and that we can take, for example, $f(U)=(0,2)$, while we must have $f(U')=(1,1)$.

**22.E.11**　(a) Take a SPE in stationary strategies, and let $v_i$ be player $i$'s continuation payoff in this equilibrium at a stage when he makes an offer. Denote the players' inverse utility functions by $\phi_i(\cdot)=u_i^{-1}(\cdot)$, $i=1,2$. (Observe that $\phi_i(\cdot)$ is increasing and convex as the inverse of the increasing concave function $u_i(\cdot)$.) In a stationary SPE, player $i$ will demand $\phi_i(v_i)$ every time, and his offer will be accepted. Indeed, if he demanded something other than $\phi_i(v_i)$ and his offer were accepted, then his continuation utility would be different from $v_i$. On the other hand, if his offer were rejected, then in equilibrium it would always be rejected, and we would have $v_i=0$, which can be easily ruled out as a SPE outcome (show this). This argument implies, in particular, that player $j$'s strategy ($j\neq i$) should involve rejecting any offer giving him less than $m-\phi_i(v_i)$.

Now, in order for player $j$ to accept player $i$'s offer in equilibrium, he must be at least as well off doing this as he would be by rejecting $i$'s offer and demanding $\phi_j(v_j)$ at the next stage, which would be accepted. On the other hand, if he was strictly better off accepting player $i$'s offer, player $i$ could raise his demand a little bit and player $j$ would still accept it. Therefore, player $j$ should be as well off accepting player $i$'s offer as he would be rejecting it and making an offer at the next stage. This can be written as $u_j(m-\phi_1(v_1))=\delta v_j$, or equivalently $m-\phi_1(v_1)=\phi_j(\delta v_j)$. Substituting in turn $i=1$ and $i=2$, we obtain a system of equations:

$$\begin{cases}\phi_1(v_1)+\phi_2(\delta v_2)=m\\ \phi_1(\delta v_1)+\phi_2(v_2)=m\end{cases}\qquad(*)$$

To show uniqueness of the solution to $(*)$, we need the following lemma:

**Lemma:**　$\phi_1(x)-\phi_1(\delta x)$ is increasing in $x$ for $x>0$.

*Proof:* Take $x'>x>0$. We can have the following two cases:

Case (i): $\delta x'\geq x$. Then by the Mean Value Theorem,

$$\phi_1(x')-\phi_1(\delta x')=(1-\delta)x'\phi_1'(y'),$$

$$\phi_1(x)-\phi_1(\delta x)=(1-\delta)x\phi_1'(y),$$

where $\delta x\leq y\leq x\leq\delta x'\leq y'\leq x'$. From convexity of $\phi_1(\cdot)$ we have $\phi_1'(y')\geq\phi_1'(y)$. Therefore,

$$\phi_1(x')-\phi_1(\delta x')=(1-\delta)x'\phi_1'(y')>(1-\delta)x\phi_1'(y')\geq(1-\delta)x\phi_1'(y)=\phi_1(x)-\phi_1(\delta x).$$

Case (ii): $\delta x'<x$. Then by the Mean Value Theorem,

$$\phi_1(x')-\phi_1(x)=(x'-x)\phi_1'(y'),$$

$$\phi_1(\delta x')-\phi_1(\delta x)=\delta(x'-x)\phi_1'(y),$$

where $\delta x\leq y\leq\delta x'<x\leq y'\leq x'$. From convexity of $\phi_1(\cdot)$ we have $\phi_1'(y')\geq\phi_1'(y)$. Therefore,

$$\phi_1(x')-\phi_1(x)=(x'-x)\phi_1'(y')>\delta(x'-x)\phi_1'(y')\geq\delta(x'-x)\phi_1'(y)=\phi_1(\delta x')-\phi_1(\delta x).$$

This can be rewritten as $\phi_1(x')-\phi_1(\delta x')>\phi_1(x)-\phi_1(\delta x)$. $\square$

Now, suppose in negation that $(v_1',v_2')$ and $(v_1'',v_2'')$ are two different solutions to $(*)$, and without loss of generality suppose that $v_1''>v_1'$. Then each of the two equations implies that $v_2''<v_2'$. Subtracting the second equation in $(*)$ from the first, we obtain $\phi_1(v_1)-\phi_1(\delta v_1)=\phi_2(v_2)-\phi_2(\delta v_2)$, which should hold for every solution, in particular $(v_1',v_2')$. But then the Lemma implies

$$\phi_1(v_1'')-\phi_1(\delta v_1'')>\phi_1(v_1')-\phi_1(\delta v_1')=\phi_2(v_2')-\phi_2(\delta v_2')>\phi_2(v_2'')-\phi_2(\delta v_2''),$$

which means that $(v_1'',v_2'')$ cannot be a solution to $(*)$ — contradiction.

(b) The utility possibility set can be written as

$$U=\{(v_1,v_2)\in\mathbb{R}^2\,|\,\phi_1(v_1)+\phi_2(v_2)\leq m\}.$$

The Nash bargaining solution solves $\max_U[\ln u_1+\ln u_2]$. The first-order condition for this maximization problem can be written as $u_1\phi_1'(v_1)=u_2\phi_2'(v_2)$. Since the Nash bargaining solution has to lie on the boundary of $U$, it can be described by the following system of equations:

$$\begin{cases}u_1\phi_1'(v_1)=u_2\phi_2'(v_2)\\ \phi_1(v_1)+\phi_2(v_2)=m\end{cases}\qquad(**)$$

Now, we will show that the solution to $(*)$ goes to the solution to $(**)$ as $\delta\to1$. First, both equations in $(*)$ converge to the second equation in $(**)$. Second, let subtracting the second equation in $(*)$ from the first results in $\phi_1(v_1)-\phi_1(\delta v_1)=\phi_2(v_2)-\phi_2(\delta v_2)$. Taking the first-order Taylor expansion of both sides around $\delta=1$ yields: $(1-\delta)v_1\phi_1'(v_1)\approx(1-\delta)v_2\phi_2'(v_2)$, which means that asymptotically as $\delta\to1$ the first equation in $(*)$ becomes satisfied. Therefore, as $\delta\to1$ the solution to $(*)$ converges to the solution to $(**)$.

(c) Let $\bar v_i$ and $\underline{v}_i$ be respectively the maximum and the minimum continuation payoffs achieved by player $i$ when he makes an offer in a SPE, $i=1,2$. Observe that

(i) Player $j\neq i$ will always reject an offer leaving him less than $\delta\underline{v}_j$, since in any SPE starting next period he will get at least $\underline{v}_j$. Thus, player $i$ will not demand more than $m-\phi_j(\delta\underline{v}_j)$, and his continuation payoff in any SPE cannot exceed $u_i(m-\phi_j(\delta\underline{v}_j))$. This implies that $\bar v_i\leq u_i(m-\phi_j(\delta\underline{v}_j))$, or equivalently $\phi_i(\bar v_i)+\phi_j(\delta\underline{v}_j)\leq m$.

(ii) Player $j\neq i$ will always accept an offer giving him more than $\delta\bar v_j$, since in any SPE starting next period he will get at most $\bar v_j$. Thus, player $i$ can always demand almost as much as $m-\phi_j(\delta\bar v_j)$, and his continuation payoff in any SPE cannot fall short of $u_i(m-\phi_j(\delta\bar v_j))$. This implies that $\underline{v}_i\geq u_i(m-\phi_j(\delta\bar v_j))$, or equivalently $\phi_i(\underline{v}_i)+\phi_j(\delta\bar v_j)\geq m$.

Substituting in turn $i=1$ and $i=2$, we obtain a system of four inequalities:

$$\begin{cases}\phi_1(\bar v_1)+\phi_2(\delta\underline{v}_2)\leq m,\\ \phi_1(\underline{v}_1)+\phi_2(\delta\bar v_2)\geq m,\\ \phi_2(\bar v_2)+\phi_1(\delta\underline{v}_1)\leq m,\\ \phi_2(\underline{v}_2)+\phi_1(\delta\bar v_1)\geq m.\end{cases}\qquad(***)$$

We will show that these inequalities imply $\bar v_1=\underline{v}_1$, $\bar v_2=\underline{v}_2$. Suppose in negation that it is not true, and without loss of generality $\bar v_1>\underline{v}_1$. Then subtracting the first inequality from the second, we obtain $\phi_2(\delta\bar v_2)-\phi_2(\delta\underline{v}_2)\geq\phi_1(\bar v_1)-\phi_1(\underline{v}_1)>0$, which implies $\bar v_2>\underline{v}_2$. Then adding up the first and the third inequalities and subtracting the second and the fourth inequalities results in

$$[(\phi_1(\bar v_1)-\phi_1(\delta\bar v_1))-(\phi_1(\underline{v}_1)-\phi_1(\delta\underline{v}_1))]+[(\phi_2(\bar v_2)-\phi_2(\delta\bar v_2))-(\phi_2(\underline{v}_2)-\phi_1(\delta\underline{v}_2))]\leq 0.$$

But the Lemma proven in (a) implies that whenever $\bar v_1>\underline{v}_1$ and $\bar v_2>\underline{v}_2$ the expressions in both square brackets are positive. Thus, we obtain a contradiction.

Now, when we substitute $\bar v_1=\underline{v}_1=v_1$, $\bar v_2=\underline{v}_2=v_2$ in the system $(***)$, the system is reduced to $(*)$. Therefore, the payoffs achieved in a SPE are unique.

**22.F.1**　IUO allows us to normalize the threat point to be the origin. The UPS in the TU case can be described as $U=\{u\in\mathbb{R}^I\,|\,\sum_i u_i\leq\hat U\}$. Pareto property implies that $\sum_i f_i(U)=\hat U$. Symmetry implies that $f_1(U)=\dots=f_I(U)$. Therefore, we must have $f_1(U)=\dots=f_I(U)=\hat U/I$.

**22.F.2**　$$f_{Si}(v)=\frac{1}{I!}\sum_\pi\big[v(h\,|\,\pi(h)\leq\pi(i))-v(h\,|\,\pi(h)<\pi(i))\big]\qquad(*)$$

Invariance to changes in utility origins:

Take $u_i'=u_i+\alpha_i$ for every $i$. Then in new utilities $v'(S)=v(S)+\sum_{j\in S}\alpha_j$ for every $S\subset I$. Substituting in $(*)$, we obtain

$$f_{Si}(v')=\frac{1}{I!}\sum_\pi\Big[v(h\,|\,\pi(h)\leq\pi(i))+\sum_{j\in\{h|\pi(h)\leq\pi(i)\}}\alpha_j-v(h\,|\,\pi(h)<\pi(i))-\sum_{j\in\{h|\pi(h)<\pi(i)\}}\alpha_j\Big]=$$

$$=\frac{1}{I!}\sum_\pi\big[v(h\,|\,\pi(h)\leq\pi(i))-v(h\,|\,\pi(h)<\pi(i))+\alpha_i\big]=$$

$$=f_{Si}(v)+\frac{1}{I!}\sum_\pi\alpha_i=f_{Si}(v)+\alpha_i.$$

Invariance to common changes in utility units:

Take $u_i'=\beta u_i$ for every $i$. Then in new utilities $v'(S)=\beta v(S)$ for every $S\subset I$. Substituting in $(*)$, we obtain

$$f_{Si}(v')=\frac{1}{I!}\sum_\pi\big[\beta v(h\,|\,\pi(h)\leq\pi(i))-\beta v(h\,|\,\pi(h)<\pi(i))\big]=\beta f_{Si}(v).$$

Pareto:

$$\sum_i f_{Si}(v)=\frac{1}{I!}\sum_\pi\sum_i\big[v(h\,|\,\pi(h)\leq\pi(i))-v(h\,|\,\pi(h)<\pi(i))\big]=\frac{1}{I!}\sum_\pi\big[v(S)-v(\varnothing)\big]=v(S).$$

Symmetry:

Suppose $v(S)=v'(\mu(S))$ for all $S\subset I$, where $\mu:I\to I$ is a permutation of agents. Then from $(*)$ we can write

$$f_{S\mu(i)}(v')=\frac{1}{I!}\sum_\pi\big[v'(h\,|\,\pi(h)\leq\pi\mu(i))-v'(\mu(h)\,|\,\pi(h)<\pi\mu(i))\big]=$$

(replace $h$ with $\mu(h)$)

$$=\frac{1}{I!}\sum_\pi\big[v'(\mu(h)\,|\,\pi\mu(h)\leq\pi\mu(i))-v'(\mu(h)\,|\,\pi\mu(h)<\pi\mu(i))\big]=$$

(let $\pi'=\pi\mu$ and use $v'(\mu(S))=v(S)$)

$$=\frac{1}{I!}\sum_{\pi'}\big[v(h\,|\,\pi'(h)\leq\pi'(i))-v(h\,|\,\pi'(h)<\pi'(i))\big]=f_{Si}(v).$$

The dummy axiom:

If $v(S\cup\{i\})=v(S)$ for all $S\subset I$, then from $(*)$ we obtain

$$f_{Si}(v)=\frac{1}{I!}\sum_\pi 0=0.$$

**22.F.3**　(a)

$$f_{Si}(v+v')=\frac{1}{I!}\sum_\pi\big[v(h\,|\,\pi(h)\leq\pi(i))+v'(h\,|\,\pi(h)\leq\pi(i))-v(h\,|\,\pi(h)<\pi(i))-v'(h\,|\,\pi(h)<\pi(i))\big]=$$

$$=\frac{1}{I!}\sum_\pi\big[v(h\,|\,\pi(h)\leq\pi(i))-v(h\,|\,\pi(h)<\pi(i))\big]+\frac{1}{I!}\sum_\pi\big[v'(h\,|\,\pi(h)\leq\pi(i))-v'(h\,|\,\pi(h)<\pi(i))\big]=$$

$$=f_{Si}(v)+f_{Si}(v').$$

(b) Suppose that the agents do not know which of the two bargaining situations $v$ and $v'$ will occur, and they expect each situation to occur with probability $1/2$. Linearity of a bargaining solution then implies that the agents are indifferent as to whether the solution is applied before or after uncertainty is resolved:

$$E_{\tilde v}f_i(\tilde v)=1/2\,f_i(v)+1/2\,f_i(v')=$$

(by IUU)

$$=f_i(1/2\,v)+f_i(1/2\,v')=f_i(1/2\,v+1/2\,v')=f_i(E\tilde v).$$

**22.F.4**　(a) Let $v$ be a $T$-unanimity game, where $T\subset I$. Then for each $i\in I\setminus T$ and each $S\subset I$ we have

$$v(S\cup\{i\})=\begin{cases}v(I),&T\subset S\\ 0&\text{otherwise}\end{cases}=v(S).$$

Therefore, by the dummy axiom, $f_i(v)=0$ for each $i\in I\setminus T$. By the Pareto property,

$$\sum_{i\in T}f_i(v)=\sum_{i\in I}f_i(v)=v(I).$$

Since by symmetry we must have $f_i(v)=f_j(v)$ for each $i,j\in T$, we must have $f_i(v)=1/|T|\,v(I)$ for each $i\in T$.

(b) Let $v$, $v'$ be any two TU characteristic form games on the set $I$ of agents, and $\alpha$ be a real number. Then we can define two new TU characteristic function games on $I$, $v+v'$ and $\alpha v$, so that for any $S\subset I$,

$$(v+v')(S)=v(S)+v'(S),$$

$$(\alpha v)(S)=\alpha v(S).$$

It is easy to check that with addition and multiplication by a real number defined as above, the set of TU characteristic function games is a linear space, which we will denote as $\mathcal{V}$. Since a TU characteristic function game $v$ is described by a vector $(v(S))_{S\subset I}$ of $2^{|I|}$ numbers, the dimensionality of $\mathcal{V}$ is $2^{|I|}$.

For any $T\subset I$, define the normal $T$-unanimity game $v_T$ by

$$v_T(S)=\begin{cases}1,&T\subset S\\ 0&\text{otherwise}\end{cases}$$

We are going to show that normal unanimity games constitute a basis in $\mathcal{V}$. First, there are $2^{|I|}$ different normal unanimity games. Second, we will show that normal unanimity games are linearly independent, i.e. that for any $\alpha\in\mathbb{R}^{2^I}$ such that

$$\sum_{T\subset I}\alpha_Tv_T(S)=\sum_{T\subset S}\alpha_T=0\quad\forall S,$$

we must have $\alpha_T=0$ $\forall T\subset I$.

We will show this by induction on the number of elements in $T$. Setting $S=\varnothing$, we find $\sum_{T\subset\varnothing}\alpha_T=\alpha_{\varnothing}=0$. Further, suppose that $\alpha_T=0$ for all $T\subset I$ such that $|T|\leq k<|I|$. Then, for any $S\subset I$ such that $|S|=k+1$, we must have

$$\sum_{T\subset S}\alpha_T=\alpha_S+\sum_{T\subset S,\,|T|\leq k+1}\alpha_T=\alpha_S+0=\alpha_S=0,$$

i.e. the statement is true for all subsets of $I$ containing $k+1$ elements. By induction, $\alpha_T=0$ $\forall T\subset I$, which proves linear independence of normal unanimity games.

Now it is easy to prove that weak linearity of a cooperative solution $f(\cdot)$ implies its linearity. Weak linearity of $f(\cdot)$ means that for any unanimity game $v$ and any $v'\in\mathcal{V}$, $f(v)+f(v')=f(v+v')$. Now, take instead any two characteristic function games $v$, $v'\in\mathcal{V}$. Let $\alpha\in\mathbb{R}^{2^I}$ be the coordinates of $v$ in the basis of normal unanimity games, i.e. let

$$v=\sum_{T\subset I}\alpha_Tv_T.$$

Since $\alpha_Tv_T$ is a unanimity game for all $T\subset I$, we can use weak linearity iteratively to obtain

$$f(v+v')=f\Big(\sum_{T\subset I}\alpha_Tv_T+v'\Big)=\sum_{T\subset I}f(\alpha_Tv_T)+f(v')=$$

$$=f\Big(\sum_{T\subset I}\alpha_Tv_T\Big)+f(v')=f(v)+f(v'),$$

i.e. $f(\cdot)$ is linear.

(c) It is straightforward to check that the Shapley value satisfies all the mentioned properties. Here we will show that any cooperative solution $f(\cdot)$ which satisfies all the mentioned properties coincides with the Shapley value. Take any characteristic function game $v$, and let $\alpha\in\mathbb{R}^{2^I}$ be the coordinates of $v$ in the basis of normal unanimity games, i.e.

$$v=\sum_{T\subset I}\alpha_Tv_T.$$

Using linearity, invariance to common changes of utility units, and the result of part (a), we can write

$$f_i(v)=\sum_{T\subset I}f_i(\alpha_Tv_T)=\sum_{T\subset I}\alpha_Tf_i(v_T)=\sum_{T\subset I\,|\,i\in T}\alpha_Tf_i(v_T)=\sum_{T\subset I\,|\,i\in T}\alpha_T/|T|.$$

Now we can show that $f(\cdot)$ satisfies Definition 18.AA.7 of the Shapley value in Appendix A to Chapter 18 of the textbook (p.681). For this purpose, we define

$$f_i(S,v)=\sum_{T\subset S\,|\,i\in T}\alpha_T/|T|.$$

Clearly, $f_i(v)=f_i(I,v)$, and it thus remains to show that $f_i(S,v)$ satisfies both conditions of (18.AA.2). To see that the first condition (preservation of utility differences) is satisfied, take any $S\subset I$ and any $i,h\in S$, and observe that

$$f_i(S,v)-f_i(S\setminus\{h\},v)=\sum_{T\subset S\,|\,i\in T}\alpha_T/|T|-\sum_{T\subset S\setminus\{h\}\,|\,i\in T}\alpha_T/|T|=\sum_{T\subset S\,|\,\{i,h\}\subset T}\alpha_T/|T|.$$

Since the last expression is symmetric in $i$ and $h$, it is clear that $f_i(S,v)-f_i(S\setminus\{h\},v)=f_h(S,v)-f_h(S\setminus\{i\},v)$, i.e. utility differences are preserved. To see that the second (adding up) condition is satisfied, take any $S\subset I$ and observe that

$$\sum_{i\in S}f_i(S,v)=\sum_{i\in S}\sum_{T\subset S\,|\,i\in T}\alpha_T/|T|=\sum_{T\subset S}|T|\alpha_T/|T|=\sum_{T\subset S}\alpha_T=\sum_{T\subset I}\alpha_Tv_T(S)=v(S).$$

(We have reduced the double summation to a single sum, noting that each set $T\subset S$ is encountered $|T|$ times in the double summation. The last equality follows from the definition of $\alpha$ as the vector of coordinates of $v$ in the basis of normal unanimity games.) Therefore, $f_i(S,v)$ satisfies both parts of (18.AA.2), and $f(\cdot)$ coincides with the Shapley value as defined in Definition 18.AA.7. For the relation between this and other definitions of Shapley value, see e.g. A. Mas-Colell and S. Hart, “Potential, Value, and Consistency”, *Econometrica* 1989, 57(3), p.589(26).

**22.F.5**　(a) Suppose in negation that the two lowest excesses are not equal. Without loss of generality, suppose that

$$e(u,\{1,2\})<e(u,\{1,3\})=m_2(u)\leq e(u,\{2,3\})=m_1(u).\qquad(1)$$

(The individuals could always be renumbered to obtain this.) First, we show that $u_1+u_2>0$. Indeed, suppose in negation that $u_1+u_2=0$, then by exact feasibility of the utility profile we must have $u_3=v(I)$. Then using the definition of excesses, by (1) we must have

$$e(u,\{1,2\})=v(\{1,2\})<e(u,\{1,3\})=v(\{1,3\})-v(I).$$

This implies that $v(I)<v(\{1,3\})-v(\{1,2\})\leq v(\{1,3\})$, which contradicts the assumption that $v(S)\leq v(I)$ for any coalition $S$. Therefore, we must have either $u_1>0$, or $u_2>0$, or both.

When $u_1>0$, take a new exactly feasible utility point

$$u'=(u_1-\varepsilon,\ u_2,\ u_3+\varepsilon),\ \text{where}\ \varepsilon>0\ \text{is small enough}.$$

Then we know that $e(u',\{2,3\})=m_1(u)-\varepsilon$, $e(u',\{1,3\})=m_2(u)\leq m_1(u)$, and that $e(u',\{1,2\})=e(u,\{1,2\})+\varepsilon<\min(e(u',\{2,3\}),e(u',\{1,3\}))$. If $m_1(u)-\varepsilon\geq m_2(u)$, the above implies that

$$m_1(u')=e(u',\{2,3\})=m_1(u)-\varepsilon<m_1(u),$$

which contradicts the assumption that $u'$ is in the nucleolus. If, instead, $m_1(u)-\varepsilon<m_2(u)$, the above implies that

$$m_1(u')=e(u',\{1,3\})=m_2(u)\leq m_1(u),$$

$$m_2(u')=e(u',\{2,3\})=m_1(u)-\varepsilon<m_2(u),$$

which again contradicts the assumption that $u'$ is in the nucleolus.

When $u_2>0$, take a new exactly feasible utility point

$$u'=(u_1,\ u_2-\varepsilon,\ u_3+\varepsilon),\ \text{where}\ \varepsilon>0\ \text{is small enough}.$$

Then we know that $e(u',\{2,3\})=m_1(u)$, $e(u',\{1,3\})=m_2(u)-\varepsilon<m_1(u)$, and that $e(u',\{1,2\})=e(u,\{1,2\})+\varepsilon<\min(e(u',\{2,3\}),e(u',\{1,3\}))$. This implies that $m_1(u')=e(u',\{2,3\})=m_1(u)$, and

$$m_2(u')=e(u',\{1,3\})=m_2(u)-\varepsilon<m_2(u).$$

This contradicts the assumption that $u'$ is in the nucleolus.

Therefore, we have shown that in all cases (1) contradicts the assumption that $u'$ is in the nucleolus.

(b) Suppose that the nucleolus contains two utility profiles, $u$ and $u'$. If $u$ is in the nucleolus, by definition of the nucleolus we must have $m_1(u)\leq m_1(u')$. Symmetrically, if $u'$ is in the nucleolus, we must have $m_1(u')\leq m_1(u)$. Therefore, if both utility profiles are in the nucleolus, we must have

$$m_1(u)=m_1(u').\qquad(2.1)$$

Using (2.1) fact and the fact that $u$ is in the nucleolus, we must have $m_2(u)\leq m_2(u')$. Symmetrically, using (2.1) and the fact that $u'$ is in the nucleolus, we must have $m_2(u')\leq m_2(u)$. Therefore, if both utility profiles are in the nucleolus, we must also have

$$m_2(u)=m_2(u').\qquad(2.2)$$

Now we are going to show that there exists a two-agent coalition $S$ such that $m_1(u)=e(u,S)=m_1(u')=e(u',S)$. Suppose in negation that this is not true. For definiteness, suppose that

$$m_1(u)=e(u,\{1,2\})=m_1(u')>e(u',\{1,2\})=e(u',\{2,3\}),$$

$$m_1(u')=e(u',\{1,3\})=m_1(u)>e(u,\{1,3\})=e(u,\{2,3\}),$$

where the last equality in each line follows from the result of part (a).

Now, take $u''=1/2\,u+1/2\,u'$. Using linearity of the excesses in utility profiles, and the above relations, we can write

$$e(u'',\{1,2\})=1/2\,e(u,\{1,2\})+1/2\,e(u',\{1,2\})<$$

$$<1/2\,m_1(u)+1/2\,m_1(u')=m_1(u),$$

$$e(u'',\{1,3\})=1/2\,e(u,\{1,3\})+1/2\,e(u',\{1,3\})<$$

$$<1/2\,m_1(u)+1/2\,m_1(u')=m_1(u),$$

$$e(u'',\{2,3\})=1/2\,e(u,\{2,3\})+1/2\,e(u',\{2,3\})<$$

$$<1/2\,m_1(u)+1/2\,m_1(u')=m_1(u).$$

This implies that

$$m_1(u'')=\max\big(e(u'',\{1,2\}),\ e(u'',\{1,3\}),\ e(u'',\{2,3\})\big)<m_1(u),$$

which contradicts the assumption that $u$ is in the nucleolus. Therefore, there must exist a two-agent coalition $S$ such that

$$m_1(u)=e(u,S)=m_1(u')=e(u',S).$$

For definiteness, suppose that $S=\{1,2\}$, i.e.

$$m_1(u)=m_1(u')=e(u,\{1,2\})=e(u',\{1,2\}).$$

Using the definition of excesses, this can be rewritten as

$$u_1+u_2=u_1'+u_2'.\qquad(3.1)$$

Equation (2.2), together with the result of part (a), implies that

$$m_2(u)=m_2(u')=e(u,\{1,3\})=e(u,\{2,3\})=e(u',\{1,3\})=e(u',\{2,3\}).$$

Using the definition of excesses, these equalities imply that

$$u_1+u_3=u_1'+u_3'.\qquad(3.2)$$

$$u_2+u_3=u_2'+u_3'.\qquad(3.3)$$

Equations (3.1), (3.2), and (3.3) together imply that $u=u'$. Therefore, the nucleolus cannot contain two different utility profiles.

(c) Suppose for definiteness that $v(\{1,2\})=v(\{1,3\})$. We are going to show that in that case $u_2=u_3$ at the nucleolus solution. Suppose in negation that $u_2\neq u_3$. Define $u'=(u_1,u_3,u_2)\neq u$. We then have

$$e(u,\{1,2\})=v(\{1,2\})-u_1-u_2=v(\{1,3\})-u_1'-u_3'=e(u',\{1,3\}),$$

$$e(u,\{1,3\})=v(\{1,3\})-u_1-u_3=v(\{1,2\})-u_1'-u_2'=e(u',\{1,2\}),$$

$$e(u,\{2,3\})=v(\{2,3\})-u_2-u_3=v(\{2,3\})-u_2'-u_3'=e(u',\{2,3\}).$$

Therefore, we must have $m_1(u')=m_1(u)$ and $m_2(u')=m_2(u)$. This implies, by definition, that $u'$ is also in the nucleolus, which contradicts uniqueness of the nucleolus solution proven in part (b).

(d) Agent 1 being a dummy means that $v(I)-v(\{2,3\})=v(\{1,2\})=v(\{1,3\})=0$. We have two cases to consider: (i) $m_1(u)=e(u,\{2,3\})$ at the nucleolus solution, and (ii) $m_1(u)\neq e(u,\{2,3\})$ at the nucleolus solution.

Case (i): $m_1(u)=e(u,\{2,3\})$ at the nucleolus solution. Using the result of part (a), we must then have

$$e(u,\{1,2\})=-u_1-u_2=e(u,\{1,3\})=-u_1-u_3,$$

which implies that $u_2=u_3$.

Using the fact that $u_1+u_2+u_3=v(I)$, we can express $u_2$ and $u_3$ through $u_1$:

$$u_2=u_3=[v(I)-u_1]/2\geq 0\ \text{as long as}\ u_1\leq v(I).$$

Substituting these expressions into the formula for excesses, we obtain

$$m_1(u)=e(u,\{2,3\})=v(I)-u_2-u_3=u_1\geq 0,$$

$$e(u,\{1,2\})=e(u,\{1,3\})=-u_1-u_2=-[v(I)+u_1]/2<0\leq m_1(u),$$

where the inequalities hold as long as $u_1\geq 0$. Now, if we had $u_1>0$, we could define $u'=(0,\ v(I)/2,\ v(I)/2)$. At this new point, we have

$$m_1(u')=e(u',\{2,3\})=0<u_1=m_1(u),$$

which contradicts $u$ being the nucleolus solution.

Case (ii): $m_1(u)\neq e(u,\{2,3\})$ at the nucleolus solution. For definiteness, suppose that $m_1(u)=e(u,\{1,3\})$. Using the result of part (a), we must then have $e(u,\{2,3\})=v(I)-u_2-u_3=e(u,\{1,2\})=-u_1-u_2$. At the same time, we know that $u_1+u_2+u_3=v(I)$. Using these two equations, we can express $u_2$ and $u_3$ through $u_1$:

$$u_2=v(I)+u_1;\quad u_3=-2u_1.$$

We see that we can have $u=(u_1,u_2,u_3)\geq 0$ only if $u_1=0$.

(e) First, let us make sure that there exists an exactly feasible utility point which equalizes the three excesses. This point should satisfy the following conditions:

$$v(\{1,2\})-u_1-u_2=v(\{1,3\})-u_1-u_3=v(\{2,3\})-u_2-u_3,$$

$$u_1+u_2+u_3=v(I),$$

$$u_1,\ u_2,\ u_3\geq 0.$$

Let $u^{\circ}$ denote the solution to the linear equations above. Solving for $u^{\circ}$, we obtain:

$$u_1^{\circ}=1/3\,[v(I)-2v(\{2,3\})+v(\{1,2\})+v(\{1,3\})],$$

$$u_2^{\circ}=1/3\,[v(I)-2v(\{1,3\})+v(\{1,2\})+v(\{2,3\})],$$

$$u_3^{\circ}=1/3\,[v(I)-2v(\{1,2\})+v(\{1,3\})+v(\{2,3\})].$$

Using the assumption that $v(S)\geq v(I)/2$ for any coalition $S$ of two agents, it is easy to see that all components of $u^{\circ}$ are nonnegative. For example,

$$u_1^{\circ}=1/3\,[v(I)-2v(\{2,3\})+v(\{1,2\})+v(\{1,3\})]\geq$$

$$\geq 1/3\,[v(I)-2v(\{2,3\})+v(I)/2+v(I)/2]=$$

$$=2/3\,[v(I)-v(\{2,3\})]\geq 0.$$

Substituting $u^{\circ}$ into the formula for excesses, we obtain that each excess at $u^{\circ}$ is equal to $1/3\,[\sum_{|S|=2}v(S)-2v(I)]$. Therefore,

$$m_1(u^{\circ})=1/3\,\Big[\sum_{|S|=2}v(S)-2v(I)\Big].$$

In further analysis, we will use the following formula, which is easily derived from the definition of the three excesses:

$$m_1(u)+m_2(u)+m_3(u)=\sum_{|S|=2}v(S)-2v(I),\qquad(4)$$

where $m_3(u)$ stands for the smallest excess at the utility point $u$.

Now, suppose in negation that the nucleolus solution $u$ is different from $u^{\circ}$, i.e. it does not equalize the three excesses. Using the result of part (a), we must then have $m_1(u)>m_2(u)=m_3(u)$. Using (4), this implies that

$$m_1(u)>m_2(u)=m_3(u)=\Big[\sum_{|S|=2}v(S)-2v(I)\Big]/2-m_1(u)/2.$$

Using this inequality and the expression for $m_1(u^{\circ})$ obtained above, we see that

$$m_1(u)>1/3\,\Big[\sum_{|S|=2}v(S)-2v(I)\Big]=m_1(u^{\circ}),$$

which contradicts the assumption that $u$ is the nucleolus solution.

(f) The characteristic function described satisfies $v(S)\geq v(I)/2=3$ for all two-agent coalitions $S$. By the result of part (e), this implies that the nucleolus solution of this game equalizes the three excesses, and it is given by the point $u^{\circ}$ computed above. Substituting the numbers, we obtain

$$u_1^{\circ}=4/3,\quad u_2^{\circ}=u_3^{\circ}=7/3.$$

To compute the Shapley value, observe that the three agents can enter a room in six different orderings. For example, let us focus on agent 1. There are two orderings in which he comes first, and in those orderings he contributes $v(\{1\})-0=0$. There are two orderings in which he comes last, in which case he contributes $v(I)-v(\{2,3\})=1$. There are two orderings in which he comes second. When he comes after agent 2, he contributes $v(\{1,2\})-v(\{2\})=4$. When he comes after agent 3, he contributes $v(\{1,3\})-v(\{3\})=4$. Weighting each ordering with the probability one-sixth, we obtain the Shapley value of agent 1 as his average contribution over orderings:

$$u_1^S=(2/6)\cdot 0+(2/6)\cdot 1+(1/6)\cdot 4+(1/6)\cdot 4=5/3.$$

In the same manner, we can compute the Shapley values of the two other agents, which are $u_2^S=u_3^S=13/6$.

Comparing to the nucleolus solution, we see that the Shapley value is more equitable: $u_1^S=5/3>u_1^{\circ}=4/3$, which means that agent 1, whose contributions are smaller than those of agents 2 and 3, is punished less in the Shapley value than he is in the nucleolus.

(g) By definition of the core, an exactly feasible utility profile $u$ is in the core if and only if

$$u_1+u_2\geq v(\{1,2\}),$$

$$u_1+u_3\geq v(\{1,3\}),\qquad(5)$$

$$u_2+u_3\geq v(\{2,3\}).$$

If the core is non-empty, we can add up those inequalities to obtain

$$2v(I)\geq\sum_{|S|=2}v(S).\qquad(6)$$

Suppose in negation that $u$, the nucleolus solution, is not in the core, i.e. at least one of the inequalities (5) is not satisfied. For definiteness, suppose that $u_1+u_2<v(\{1,2\})$. This implies that

$$m_1(u)\geq e(u,\{1,2\})=v(\{1,2\})-u_1-u_2>0.$$

We are now going to construct an exactly feasible utility profile $u'$ such that $m_1(u')\leq 0<m_1(u)$, which will contradict the assumption that $u$ is the nucleolus solution. First, let us see if the point $u^{\circ}$ which equalizes the three excesses is fit for this role. This point has been computed in part (e). We only need to check under what conditions the point gives non-negative utility levels to all agents. Using the expressions for $u^{\circ}$ from part (e) and the inequality (6), we see that

$$u_1^{\circ}=1/3\,\Big[v(I)+\sum_{|S|=2}v(S)-3v(\{2,3\})\Big]\geq 1/3\,\Big[3/2\sum_{|S|=2}v(S)-3v(\{2,3\})\Big]=$$

$$=1/2\sum_{|S|=2}v(S)-v(\{2,3\}).$$

Similarly, we obtain that

$$u_2^{\circ}\geq 1/2\sum_{|S|=2}v(S)-v(\{1,3\}),$$

$$u_3^{\circ}\geq 1/2\sum_{|S|=2}v(S)-v(\{1,2\}).$$

Now, as long as $v(T)\leq 1/2\sum_{|S|=2}v(S)$ for every two-agent coalition $T$, the utility profile $u^{\circ}$, which equalizes the three excesses, is non-negative. To obtain $m_1(u^{\circ})$, we can use (4):

$$m_1(u^{\circ})=1/3\,[m_1(u^{\circ})+m_2(u^{\circ})+m_3(u^{\circ})]=1/3\,\Big[\sum_{|S|=2}v(S)-2v(I)\Big]\leq 0$$

by the inequality (6). Therefore, $m_1(u^{\circ})\leq 0<m_1(u)$, which contradicts the assumption that $u$ is the nucleolus solution.

We are left to consider the case where $v(T)>1/2\sum_{|S|=2}v(S)$ for some two-agent coalition $T$. Suppose for definiteness that $v(\{1,2\})>1/2\sum_{|S|=2}v(S)$. Let us now find the exactly feasible utility profile $u'$ such that $u_3'=0$ and $e(u',\{1,3\})=e(u',\{2,3\})$. Solving a system of two linear equations with two unknowns $(u_1',u_2')$, we obtain

$$u_1'=1/2\,[v(I)+v(\{1,3\})-v(\{2,3\})],$$

$$u_2'=1/2\,[v(I)+v(\{2,3\})-v(\{1,3\})].$$

Now we can compute the three excesses at $u'$. We obtain:

$$e(u',\{1,3\})=e(u',\{2,3\})=1/2\,\Big[\sum_{|S|=2}v(S)-v(\{1,2\})-v(I)\Big]<$$

$$<1/2\,\Big[1/2\sum_{|S|=2}v(S)-v(I)\Big]\leq 0$$

(we have used the assumption that $v(\{1,2\})>1/2\sum_{|S|=2}v(S)$, and the inequality (6)). Also, $e(u',\{1,2\})=v(\{1,2\})-v(I)\leq 0$. Putting the above inequalities together, we see that

$$m_1(u')=\operatorname{Max}_{|S|=2}e(u',S)\leq 0<m_1(u),$$

which contradicts the assumption that $u$ is the nucleolus solution.

**22.F.6**　(a) The first-best price equals to marginal cost: $p^{\circ}=c'(q^{\circ})$. But since $c(\cdot)$ is concave, average cost exceeds marginal cost: $c(q^{\circ})/q^{\circ}>c'(q^{\circ})$. Therefore, the firm's profits at the first-best price are negative:

$$p^{\circ}q^{\circ}-c(q^{\circ})=[c'(q^{\circ})-c(q^{\circ})/q^{\circ}]\,q^{\circ}<0.$$

(See Figure 22.F.6(a) for an illustration. The average cost (AC) at a point on the cost curve is the slope of the line connecting the point with the origin. The marginal cost (MC) at this point is the slope of the tangent to the curve at this point. The average cost always exceeds the marginal cost for a convex cost curve.)

![Figure 22.F.6(a)](../images/chapter22/fig22F6a-ac-mc-tangency.png)

On the other hand, if costs are covered and $p^{\circ}=c(q^{\circ})/q^{\circ}$, then we must have $S'(q^{\circ})=p^{\circ}>c'(q^{\circ})$, which implies that production is socially suboptimal. (See Figure 22.F.6(b).)

![Figure 22.F.6(b)](../images/chapter22/fig22F6b-average-cost-pricing.png)

(b) The second-best welfare problem can be written as

$$\max\ S(q)-c(q)$$

$$\text{s.t.}\quad S'(q)q\geq c(q).$$

If the constraint were not binding, we would obtain the first-best solution, but from part (a) we know that then the costs would not be covered – contradiction. Therefore, the constraint is binding, and the second-best quantity is given by $S'(q)q=c(q)$, i.e. price equals average cost.

(c) We can interpret every unit of output as a “project”, with $c(q)$ describing how much it costs to run $q$ projects at once. The Pareto property of the Shapley value in this context means that the costs have to be fully covered, while the symmetry property implies that the price for every “project” should be the same. Thus, the Shapley value suggests that every unit of output should be priced at the average cost.

**22.F.7**　(a) The second-best problem can be written as

$$\max_{q_1,q_2}\ S_1(q_1)+S_2(q_2)-c(q_1)-c(q_2)$$

$$\text{s.t.}\quad S_1'(q_1)q_1+S_2'(q_2)q_2-c(q_1)-c(q_2)\geq 0.$$

If we denote the Lagrange multiplier with the constraint by $\lambda$, the first-order conditions obtained by differentiation can be written as

$$(1+\lambda)S_i'(q_i)-(1+\lambda)c'(q_i)+\lambda S_i''(q_i)q_i=0,\quad i=1,2.$$

If we denote the elasticities of demand by $\varepsilon_i(q_i)=-\dfrac{S_i''(q_i)q_i}{S_i'(q_i)}$, the first-order conditions can be rewritten in the form

$$\big(S_i'(q_i)-c'(q_i)\big)/S_i'(q_i)=\alpha/\varepsilon_i(q_i)\ \text{for some}\ \alpha>0.$$

This coincides with the Ramsey taxation formula (22.B.1).

(b) By symmetry of the problem, the Shapley value cost allocation should allocate the same value $(c_1)$ to all projects of type 1, and the same value $(c_2)$ to all projects of type 2. Take a unit project of type 1, and take a random ordering of the large number of small unit projects. Suppose that the proportion $t$ of all the projects precede the given project. Since by the Law of Large Numbers with a very high probability our project will be preceded by an almost perfect sample of all projects, therefore the output of all preceding projects will be $(tq_1,tq_2)$. The contribution of our project to the costs will therefore be $c'(tq_1)$. Since every $t$ is equally likely, the Shapley value for type 1 projects is obtained by averaging:

$$c_1=\int_0^1c'(tq_1)\,dt=(1/q_1)\int_0^1c'(tq_1)\,d(tq_1)=c(q_1)/q_1.$$

Similarly, the Shapley value for type 2 projects is

$$c_2=c(q_1)/q_1.$$

(For a rigorous derivation of Shapley value with a continuum of agents, see R. Aumann, “Value of Markets with a Continuum of Traders”, *Econometrica* 1975, 43, pp. 611-646.)

(c) If outputs are priced according to their Shapley values obtained in part (b), this results in average cost pricing for each output. The resulting production levels $(\bar q_1,\bar q_2)$ will be determined by the intersection of demand curves and average cost curves:

$$S'(\bar q_1)=c(\bar q_1)/\bar q_1;\quad S'(\bar q_2)=c(\bar q_2)/\bar q_2.$$

Clearly, production is lower than the first-best levels, as long as costs are strictly concave and average costs exceed marginal costs. In general, this is also different from the second-best allocation obtained in part (a). Indeed, under average cost pricing, production level for each output is entirely determined by demand and cost functions for this output, and there is no cross-subsidization. In contrast, under Ramsey pricing obtained in (a), production level for each output is in general determined by demand elasticities for both outputs (which enter from the break-even condition defining $\alpha$), and in general we should expect cross-subsidization. For example, if demand for good 1 is perfectly inelastic, under the Ramsey pricing good 2 is priced at marginal cost and subsidized from the non-distortionary mark-up on good 1.
