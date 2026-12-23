---
title: "Chapter 13 Asset Pricing Theory (continued)"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "563-587"
printed_pages: "524-548"
transcribed: "2026-12-23"
---

to the underlying asset. Moreover, equation (13.9.16) shows that the expected rate of return on the shares is positively related to payments to bondholders $rB$. In other words, equity owners demand a higher expected return from a more leveraged firm because of the greater risk borne. Thus, despite the fact that Euler equation (13.9.11) holds for both the bond and equity, it is true that the expected return on equity exceeds the expected return on the risk-free bond.

### 13.10. Government debt

#### 13.10.1. The Ricardian proposition

We now use a version of Lucas's tree model to describe the Ricardian proposition that tax financing and bond financing of a given stream of government expenditures are equivalent.[16] This proposition may be viewed as an application of the Modigliani-Miller theorem to government finance and obtains under circumstances in which the government is essentially like a firm in the constraints that it confronts with respect to its financing decisions.

> **[Note 16]**　An article by Robert Barro (1974) promoted strong interest in the Ricardian proposition. Barro described the proposition in a context distinct from the present one but closely related to it. Barro used an overlapping generations model but assumed altruistic agents who cared about their descendants. Restricting preferences to ensure an operative bequest motive, Barro described an overlapping generations structure that is equivalent to a model with an infinitely lived representative agent. See chapter 10 for more on Ricardian equivalence.

We add to Lucas's model a government that spends current output according to a nonnegative stochastic process $\{g_t\}$ that satisfies $g_t<y_t$ for all $t$. The variable $g_t$ denotes per capita government expenditures at $t$. For analytical convenience we assume that $g_t$ is thrown away, giving no utility to private agents. The state $s_t=(y_t,g_t)$ of the economy is now a vector including the dividend $y_t$ and government expenditures $g_t$. We assume that $y_t$ and $g_t$ are jointly described by a Markov process with transition density $f(s_{t+1},s_t)=f(\{y_{t+1},g_{t+1}\},\{y_t,g_t\})$ where

$$\mathrm{prob}\{y_{t+1}\le y',g_{t+1}\le g'|y_t=y,g_t=g\}=\int_0^{y'}\int_0^{g'}f(\{z,w\},\{y,g\})dw\,dz.$$

To emphasize that the dividend $y_t$ and government expenditures $g_t$ are solely functions of the current state $s_t$, we will use the notation $y_t=y(s_t)$ and $g_t=g(s_t)$.

The government finances its expenditures by issuing one-period debt that is permitted to be state contingent, and with a stream of lump-sum per capita taxes $\{\tau_t\}$, a stream that we assume is a stochastic process expressible at time $t$ as a function of $s_t=(y_t,g_t)$ and any debt from last period. A general way of capturing that taxes and new issues of debt depend upon the current state $s_t$ and the government's beginning-of-period debt, is to index both these government instruments by the history of all past states, $s^t=[s_0,s_1,\ldots,s_t]$. Hence, $\tau_t(s^t)$ is the lump-sum per capita tax in period $t$, given history $s^t$, and $b_t(s_{t+1}|s^t)$ is the amount of $(t+1)$ goods that the government promises at $t$ to deliver, provided the economy is in state $s_{t+1}$ at $(t+1)$, where this issue of debt is also indexed by the history $s^t$. In other words, we are adopting the “commodity space” $s^t$ as we also did in chapter 8. For example, we let $c_t(s^t)$ denote the representative agent's consumption at time $t$, after history $s^t$.

We can here apply the three steps outlined earlier to construct equilibrium prices. Since taxation is lump sum without any distortionary effects, the competitive equilibrium consumption allocation still equals that of a planning problem where all agents are assigned the same Pareto weight. Thus, the social planning problem for our purposes is to maximize $E_0\sum_{t=0}^\infty\beta^tu(c_t)$ subject to $c_t\le y_t-g_t$, whose solution is $c_t=y_t-g_t$ which can alternatively be written as $c_t(s^t)=y(s_t)-g(s_t)$. Proceeding as we did in earlier sections, the equilibrium share price, interest rates, and state-contingent claims prices are described by

$$p(s_t)=E_t\sum_{j=1}^\infty\beta^j\frac{u'(y(s_{t+j})-g(s_{t+j}))}{u'(y(s_t)-g(s_t))}y(s_{t+j}), \tag{13.10.1}$$

$$R_j(s_t)^{-1}=\beta^jE_t\frac{u'(y(s_{t+j})-g(s_{t+j}))}{u'(y(s_t)-g(s_t))}, \tag{13.10.2}$$

$$Q_j(s_{t+j}|s_t)=\beta^j\frac{u'(y(s_{t+j})-g(s_{t+j}))}{u'(y(s_t)-g(s_t))}f^j(s_{t+j},s_t), \tag{13.10.3}$$

where $f^j(s_{t+j},s_t)$ is the $j$-step-ahead transition function that, for $j\ge2$, obeys equation (13.9.2). It also useful to compute another set of state-contingent claims prices from chapter 8,

$$\begin{aligned}q^t_{t+j}(s^{t+j})&=Q_1(s_{t+j}|s_{t+j-1})Q_1(s_{t+j-1}|s_{t+j-2})\ldots Q_1(s_{t+1}|s_t)\\ &=\beta^j\frac{u'(y(s_{t+j})-g(s_{t+j}))}{u'(y(s_t)-g(s_t))}f(s_{t+j},s_{t+j-1})\\ &\quad\cdot f(s_{t+j-1},s_{t+j-2})\cdots f(s_{t+1},s_t).\end{aligned} \tag{13.10.4}$$

Here $q^t_{t+j}(s^{t+j})$ is the price of one unit of consumption delivered at time $t+j$, history $s^{t+j}$, in terms of date-$t$, history-$s^t$ consumption good. Expression (13.10.4) can be derived from an arbitrage argument or an Euler equation evaluated at the equilibrium allocation. Notice that equilibrium prices (13.10.1)–(13.10.4) are independent of the government's tax and debt policy. Our next step in showing Ricardian equivalence is to demonstrate that the private agents' budget sets are also invariant to government financing decisions.

Turning first to the government's budget constraint, we have

$$g(s_t)=\tau_t(s^t)+\int Q_1(s_{t+1}|s_t)b_t(s_{t+1}|s^t)ds_{t+1}-b_{t-1}(s_t|s^{t-1}), \tag{13.10.5}$$

where $b_t(s_{t+1}|s^t)$ is the amount of $(t+1)$ goods that the government promises at $t$ to deliver, provided the economy is in state $s_{t+1}$ at $(t+1)$, where this quantity is indexed by the history $s^t$ at the time of issue. If the government decides to issue only one-period risk-free debt, for example, we have $b_t(s_{t+1}|s^t)=b_t(s^t)$ for all $s_{t+1}$, so that

$$\int Q_1(s_{t+1}|s_t)b_t(s^t)ds_{t+1}=b_t(s^t)\int Q_1(s_{t+1}|s_t)ds_{t+1}=b_t(s^t)/R_1(s_t).$$

Equation (13.10.5) then becomes

$$g(s_t)=\tau_t(s^t)+b_t(s^t)/R_1(s_t)-b_{t-1}(s^{t-1}). \tag{13.10.6}$$

Equation (13.10.6) is a standard form of the government's budget constraint under conditions of certainty.

We can write the budget constraint (13.10.5) in the form

$$b_{t-1}(s_t|s^{t-1})=\tau_t(s^t)-g(s_t)+\int Q_1(s_{t+1}|s_t)b_t(s_{t+1}|s^t)ds_{t+1}. \tag{13.10.7}$$

Then we multiply the corresponding budget constraint in period $t+1$ by $Q_1(s_{t+1}|s_t)$ and integrate over $s_{t+1}$,

$$\begin{aligned}\int Q_1(s_{t+1}|s_t)b_t(s_{t+1}|s^t)ds_{t+1}&=\int Q_1(s_{t+1}|s_t)\left[\tau_{t+1}(s^{t+1})-g(s_{t+1})\right]ds_{t+1}\\ &\quad+\int\int Q_1(s_{t+1}|s_t)Q_1(s_{t+2}|s_{t+1})b_{t+1}(s_{t+2}|s^{t+1})ds_{t+2}ds_{t+1},\\ &=\int q^t_{t+1}(s^{t+1})\left[\tau_{t+1}(s^{t+1})-g(s_{t+1})\right]d(s^{t+1}|s^t)\\ &\quad+\int q^t_{t+2}(s^{t+2})b_{t+1}(s_{t+2}|s^{t+1})d(s^{t+2}|s^t),\end{aligned} \tag{13.10.8}$$

where we have introduced the following notation for taking multiple integrals,

$$\int x(s^{t+j})d(s^{t+j}|s^t)\equiv\int\int\ldots\int x(s^{t+j})ds_{t+j}\,ds_{t+j-1}\ldots ds_{t+1}.$$

Expression (13.10.8) can be substituted into budget constraint (13.10.7) by eliminating the bond term $\int Q_1(s_{t+1}|s_t)b_t(s_{t+1}|s^t)ds_{t+1}$. After repeated substitutions of consecutive budget constraints, we eventually arrive at the present value budget constraint[17]

$$\begin{aligned}b_{t-1}(s_t|s^{t-1})&=\tau_t(s^t)-g(s_t)\\ &\quad+\sum_{j=1}^\infty\int q^t_{t+j}(s^{t+j})\left[\tau_{t+j}(s^{t+j})-g(s_{t+j})\right]d(s^{t+j}|s^t)\\ &=\tau_t(s^t)-g(s_t)-\sum_{j=1}^\infty\int Q_j(s_{t+j}|s_t)g(s_{t+j})ds_{t+j}\\ &\quad+\sum_{j=1}^\infty\int q^t_{t+j}(s^{t+j})\tau_{t+j}(s^{t+j})d(s^{t+j}|s^t)\end{aligned} \tag{13.10.9}$$

as long as

$$\lim_{k\to\infty}\int q^t_{t+k+1}(s^{t+k+1})b_{t+k}(s_{t+k+1}|s^{t+k})d(s^{t+k+1}|s^t)=0. \tag{13.10.10}$$

> **[Note 17]**　The second equality follows from the expressions for $j$-step-ahead contingent-claim-pricing functions in (13.10.3) and (13.10.4), and exchanging orders of integration.

A strictly positive limit of equation (13.10.10) can be ruled out by using the transversality conditions for private agents' holdings of government bonds that we here denote $b^d_t(s_{t+1}|s^t)$. (The superscript $d$ stands for demand and distinguishes the variable from government's supply of bonds.) Next, we simply assume away the case of a strictly negative limit of expression (13.10.10), since it would correspond to a rather uninteresting situation where the government accumulates “paper claims” against the private sector by setting taxes higher than needed for financial purposes. Thus, equation (13.10.9) states that the value of government debt maturing at time $t$ equals the present value of the stream of government surpluses.

It is a key implication of the government's present value budget constraint (13.10.9) that all government debt has to be backed by future primary surpluses $[\tau_{t+j}(s^{t+j})-g(s_{t+j})]$, i.e., government debt is the capitalized value of government net-of-interest surpluses. A government that starts out with a positive debt must run a primary surplus for some state realization in some future period. It is an implication of the fact that the economy is dynamically efficient.[18]

> **[Note 18]**　In contrast, compare to our analysis in chapter 9 where we demonstrated that unbacked government debt or fiat money can be valued by private agents when the economy is dynamically inefficient. These different findings are related to the question of whether or not there can exist asset bubbles. See footnote 12.

We now turn to a private agent's budget constraint at time $t$,

$$\begin{aligned}c_t(s^t)+\tau_t(s^t)+p(s_t)N_t(s^t)&+\int Q_1(s_{t+1}|s_t)b^d_t(s_{t+1}|s^t)ds_{t+1}\\ &\le[p(s_t)+y(s_t)]N_{t-1}(s^{t-1})+b^d_{t-1}(s_t|s^{t-1}).\end{aligned} \tag{13.10.11}$$

We multiply the corresponding budget constraint in period $t+1$ by $Q_1(s_{t+1}|s_t)$ and integrate over $s_{t+1}$. The resulting expression is substituted into equation (13.10.11) by eliminating the purchases of government bonds in period $t$. The two consolidated budget constraints become

$$\begin{aligned}&c_t(s^t)+\tau_t(s^t)+\int\left[c_{t+1}(s^{t+1})+\tau_{t+1}(s^{t+1})\right]Q_1(s_{t+1}|s_t)ds_{t+1}\\ &\quad+\left\{p(s_t)-\int[p(s_{t+1})+y(s_{t+1})]Q_1(s_{t+1}|s_t)ds_{t+1}\right\}N_t(s^t)\\ &\quad+\int p(s_{t+1})N_{t+1}(s^{t+1})Q_1(s_{t+1}|s_t)ds_{t+1}\\ &\quad+\int\int Q_1(s_{t+1}|s_t)Q_1(s_{t+2}|s_{t+1})b^d_{t+1}(s_{t+2}|s^{t+1})ds_{t+2}ds_{t+1}\\ &\quad\le[p(s_t)+y(s_t)]N_{t-1}(s^{t-1})+b^d_{t-1}(s_t|s^{t-1}),\end{aligned} \tag{13.10.12}$$

where the expression in braces is zero by an arbitrage argument. After consolidating all future budget constraints, we find that

$$\begin{aligned}c_t(s^t)&+\tau_t(s^t)+\sum_{j=1}^\infty\int\left[c_{t+j}(s^{t+j})+\tau_{t+j}(s^{t+j})\right]q^t_{t+j}(s^{t+j})d(s^{t+j}|s^t)\\ &\le[p(s_t)+y(s_t)]N_{t-1}(s^{t-1})+b^d_{t-1}(s_t|s^{t-1}),\end{aligned} \tag{13.10.13}$$

where we have imposed limits equal to zero for the two terms involving $N_{t+k}(s^{t+k})$ and $b^d_{t+k}(s_{t+k+1}|s^{t+k})$ when $k$ goes to infinity. The two terms vanish because of transversality conditions and the reasoning in the preceding paragraph. Thus, equation (13.10.13) states that the present value of the stream of consumption and taxes cannot exceed the agent's initial wealth at time $t$.

Finally, we substitute the government's present value budget constraint (13.10.9) into that of the representative agent (13.10.13) by eliminating the present value of taxes. Thereafter, we invoke equilibrium conditions $N_{t-1}(s^{t-1})=1$ and $b^d_{t-1}(s_t|s^{t-1})=b_{t-1}(s_t|s^{t-1})$ and we use the equilibrium expressions for prices (13.10.1) and (13.10.3) to express $p(s_t)$ as the sum of all future dividends discounted by the $j$-step-ahead pricing kernel $Q_j(s_{t+j}|s_t)$. The result is

$$\begin{aligned}c_t(s^t)+\sum_{j=1}^\infty&\int c_{t+j}(s^{t+j})q^t_{t+j}(s^{t+j})d(s^{t+j}|s^t)\\ &\le y(s_t)-g(s_t)+\sum_{j=1}^\infty\int[y(s_{t+j})-g(s_{t+j})]Q_j(s_{t+j}|s_t)ds_{t+j}.\end{aligned} \tag{13.10.14}$$

Given that equilibrium prices have been shown to be independent of the government's tax and debt policy, the implication of formula (13.10.14) is that the representative agent's budget set is also invariant to government financing decisions. Having no effects on prices and private agents' budget constraints, taxes and government debt do not affect private consumption decisions.[19]

> **[Note 19]**　We have indexed choice variables by the history $s^t$ which is the commodity space for this economy. But it is instructive to verify that private agents will not choose history-dependent consumption when facing equilibrium prices (13.10.4). At time $t$ after history $s^t$, an agent's first-order with respect to $c_{t+j}(s^{t+j})$ is given by
>
> $$u'(c_t(s^t))\,q^t_{t+j}(s^{t+j})=\beta^ju'(c_{t+j}(s^{t+j}))f(s_{t+j},s_{t+j-1})\cdot f(s_{t+j-1},s_{t+j-2})\ldots f(s_{t+1},s_t).$$
>
> After dividing this expression by the corresponding first-order condition with respect to $c_{t+j}(\tilde s^{t+j})$ where $\tilde s^t=s^t$ and $\tilde s_{t+j}=s_{t+j}$, and invoking (13.10.4), we obtain
>
> $$1=\frac{u'(c_{t+j}(s^{t+j}))}{u'(c_{t+j}(\tilde s^{t+j}))}\ \Longrightarrow\ c_{t+j}(s^{t+j})=c_{t+j}(\tilde s^{t+j}).$$
>
> Hence, the agent finds it optimal to choose $c_{t+j}(s^{t+j})=c_{t+j}(\tilde s^{t+j})$ whenever $s_{t+j}=\tilde s_{t+j}$, regardless of the history leading up to that state in period $t+j$.

We can summarize this discussion with the following proposition:

**Ricardian Proposition:**　Equilibrium consumption and prices depend only on the stochastic process for output $y_t$ and government expenditure $g_t$. In particular, consumption and state-contingent prices are both independent of the stochastic process $\tau_t$ for taxes.

In this model, the choices of the time pattern of taxes and government bond issues have no effect on any “relevant” equilibrium price or quantity. The reason is that, as indicated by equations (13.10.5) and (13.10.9), larger deficits $(g_t-\tau_t)$, accompanied by larger values of government debt $b_t(s_{t+1})$, now signal future government surpluses. The agents in this model accumulate these government bond holdings and expect to use their proceeds to pay off the very future taxes whose prospects support the value of the bonds. Notice also that, given the stochastic process for $(y_t,g_t)$, the way in which the government finances its deficits (or invests its surpluses) is irrelevant. Thus, it does not matter whether it borrows using short-term, long-term, safe, or risky instruments. This irrelevance of financing is an application of the Modigliani-Miller theorem. Equation (13.10.9) may be interpreted as stating that the present value of the government is independent of such financing decisions.

The next section elaborates on the significance that future government surpluses in equation (13.10.9) are discounted with contingent claims prices and not the risk-free interest rate, even though the government may choose to issue only safe debt. This distinction is made clear by using equations (13.10.4) and (13.10.2) to rewrite equation (13.10.9) as follows,

$$\begin{aligned}b_{t-1}(s_t)&=\tau_t-g_t+\sum_{j=1}^\infty E_t\left[\beta^j\frac{u'(y_{t+j}-g_{t+j})}{u'(y_t-g_t)}(\tau_{t+j}-g_{t+j})\right]\\ &=\tau_t-g_t+\sum_{j=1}^\infty\left\{R_{jt}^{-1}E_t[\tau_{t+j}-g_{t+j}]\right.\\ &\qquad\left.+\mathrm{cov}_t\left[\beta^j\frac{u'(y_{t+j}-g_{t+j})}{u'(y_t-g_t)},\tau_{t+j}-g_{t+j}\right]\right\}.\end{aligned} \tag{13.10.15}$$

#### 13.10.2. No Ponzi schemes

Bohn (1995) considers a nonstationary discrete-state-space version of Lucas's tree economy to demonstrate the importance of using a proper criterion when assessing long-run sustainability of fiscal policy, that is, determining whether the government's present-value budget constraint and the associated transversality condition are satisfied as in equations (13.10.9) and (13.10.10) of the earlier model. The present-value budget constraint says that any debt at time $t$ must be repaid with future surpluses because the transversality condition rules out Ponzi schemes—financial trading strategies that involve rolling over an initial debt with interest forever.

At each date $t$, there is now a finite set of possible states of nature, and $s^t$ is the history of all past realizations, including the current one. Let $\pi_{t+j}(s^{t+j}|s^t)$ be the probability of a history $s^{t+j}$, conditional on history $s^t$ having been realized up until time $t$. The dividend of a tree in period $t$ is denoted $y_t(s^t)>0$, and can depend on the whole history of states of nature. The stochastic process is such that a private agent's expected utility remains bounded for any fixed fraction $c\in(0,1]$ of the stream $y_t(s^t)$, implying

$$\lim_{j\to\infty}E_t\beta^ju'(c_{t+j})c_{t+j}=0 \tag{13.10.16}$$

for $c_t=c\cdot y_t(s^t)$.[20]

> **[Note 20]**　Expected lifetime utility is bounded if the sequence of “remainders” converges to zero,
>
> $$0=\lim_{k\to\infty}E_t\sum_{j=k}^\infty\beta^ju(c_{t+j})\ge\lim_{k\to\infty}E_t\sum_{j=k}^\infty\beta^j\left\{u'(c_{t+j})c_{t+j}\right\}\ge0,$$
>
> where the first inequality is implied by concavity of $u(\cdot)$. We obtain equation (13.10.16) because $u'(c_{t+j})c_{t+j}$ is positive at all dates.

Bohn (1995) examines the following government policy. Government spending is a fixed fraction $(1-c)=g_t/y_t$ of income. The government issues safe one-period debt so that the ratio of end-of-period debt to income is constant at some level $b=R_{1t}^{-1}b_t/y_t$, i.e., $b_t(s^t)=R_{1t}\,b\,y_t(s^t)$. Given any initial debt, taxes can then be computed from budget constraint (13.10.6). It is intuitively clear that this policy can be sustained forever, but let us formally show that the government's transversality condition holds in any period $t$, given history $s^t$,

$$\lim_{j\to\infty}\sum_{s^{t+j+1}|s^t}\tilde q^t_{t+j+1}(s^{t+j+1})b_{t+j}(s^{t+j})=0, \tag{13.10.17}$$

where the summation over $s^{t+j}|s^t$ means that we sum over all possible histories $\tilde s^{t+j}$ such that $\tilde s^t=s^t$, and $\tilde q^t_{t+j}(s^{t+j})$ is the price at $t$, given history $s^t$, of a unit of consumption good to be delivered in period $t+j$, contingent on the realization of history $s^{t+j}$. In an equilibrium, we have

$$\tilde q^t_{t+j}(s^{t+j})=\beta^j\frac{u'[c\cdot y_{t+j}(s^{t+j})]}{u'[c\cdot y_t(s^t)]}\pi_{t+j}(s^{t+j}|s^t). \tag{13.10.18}$$

After substituting equation (13.10.18), the debt policy, and $c_t=c\cdot y_t$ into the left-hand side of equation (13.10.17),

$$\begin{aligned}&\lim_{j\to\infty}E_t\left[\beta^{j+1}\frac{u'(c_{t+j+1})}{u'(c_t)}R_{1,t+j}\,b\frac{c_{t+j}}{c}\right]\\ &\quad=\lim_{j\to\infty}E_tE_{t+j}\left[\beta^j\frac{u'(c_{t+j})}{u'(c_t)}\beta\frac{u'(c_{t+j+1})}{u'(c_{t+j})}R_{1,t+j}\,b\frac{c_{t+j}}{c}\right]\\ &\quad=\frac{b}{c\,u'(c_t)}\lim_{j\to\infty}E_t\left[\beta^ju'(c_{t+j})c_{t+j}\right]=0.\end{aligned}$$

The first of these equalities invokes the law of iterated expectations; the second equality uses the equilibrium expression for the one-period interest rate, which is still given by expression (13.10.2); and the final equality follows from (13.10.16). Thus, we have shown that the government's transversality condition and therefore its present-value budget constraint are satisfied.

Bohn (1995) cautions us that this conclusion of fiscal sustainability might erroneously be rejected if we instead use the risk-free interest rate to compute present values. To derive expressions for the safe interest rate, we assume that preferences are given by the constant relative risk-aversion utility function $u(c_t)=(c_t^{1-\gamma}-1)/(1-\gamma)$, and the dividend $y_t$ grows at the rate $\tilde y_t=y_t/y_{t-1}$ which is i.i.d. with mean $E(\tilde y)$. Thus, risk-free interest rates given by equation (13.10.2) become

$$R_{jt}^{-1}=E_t\left[\beta^j\left(\prod_{i=1}^j\tilde y_{t+i}\right)^{-\gamma}\right]=\prod_{i=1}^jE(\beta\tilde y^{-\gamma})=R_1^{-j},$$

where $R_1$ is the time-invariant one-period risk-free interest rate. That is, the term structure of interest rates obeys the pure expectations theory, since interest rates are nonstochastic. The analogue to expression (13.8.9) for such an economy would therefore be one in which the covariance term is zero.

We now compute the expected value of future government debt discounted at the safe interest rate and take the limit

$$\begin{aligned}\lim_{j\to\infty}E_t\left(\frac{b_{t+j}}{R_{j+1,t}}\right)&=\lim_{j\to\infty}E_t\left(\frac{R_{1,t+j}\,b\,y_{t+j}}{R_{j+1,t}}\right)\\ &=\lim_{j\to\infty}E_t\left(\frac{R_1\,b\,y_t\prod_{i=1}^j\tilde y_{t+i}}{R_1^{j+1}}\right)\\ &=b\,y_t\lim_{j\to\infty}\left[\frac{E(\tilde y)}{R_1}\right]^j=\begin{cases}0, & \text{if } R_1>E(\tilde y);\\ b\,y_t, & \text{if } R_1=E(\tilde y);\\ \infty, & \text{if } R_1<E(\tilde y).\end{cases}\end{aligned} \tag{13.10.19}$$

The limit is infinity if the expected growth rate of dividends $E(\tilde y)$ exceeds the risk-free rate $R_1$. The level of the safe interest rate depends on risk aversion and on the variance of dividend growth. This dependence is best illustrated with an example. Suppose there are two possible states of dividend growth that are equally likely to occur with a mean of 1 percent, $E(\tilde y)-1=.01$, and let the subjective discount factor be $\beta=.98$. Figure 13.10.1 depicts the equilibrium interest rate $R_1$ as a function of the standard deviation of dividend growth and the coefficient of relative risk aversion $\gamma$. For $\gamma=0$, agents are risk neutral, so the interest rate is given by $\beta^{-1}\approx1.02$ regardless of the amount of uncertainty. When making agents risk averse by increasing $\gamma$, there are two opposing effects on the equilibrium interest rate. On the one hand, higher risk aversion implies also that agents are less willing to substitute consumption over time. Therefore, there is an upward pressure on the interest rate to make agents accept an upward-sloping consumption profile. This fact completely explains the positive relationship between $R_1$ and $\gamma$ when the standard deviation of growth is zero, that is, when deterministic growth is 1 percent. On the other hand, higher risk aversion in an uncertain environment means that agents attach a higher value to sure claims to future consumption, which tends to increase the bond price $R_1^{-1}$. As a result, Figure 13.10.1 shows how the risk-free interest rate $R_1$ falls below the expected gross growth rate of the economy when agents are sufficiently risk averse and the standard deviation of dividend growth is sufficiently large.[21]

![Figure 13.10.1](../images/chapter13/fig13-10-1-interest-rate.png)

*Figure 13.10.1: The risk-free interest rate $R_1$ as a function of the coefficient of relative risk aversion $\gamma$ and the standard deviation of dividend growth. There are two states of dividend growth that are equally likely to occur with a mean of 1 percent, $E(\tilde y)-1=.01$, and the subjective discount factor is $\beta=.98$.*

> **[Note 21]**　A risk-free interest rate less than the growth rate would indicate dynamic inefficiency in a deterministic steady state but not necessarily in a stochastic economy. Our model here of an infinitely lived representative agent is dynamically efficient. For discussions of dynamic inefficiency, see Diamond (1965) and Romer (1996, chap. 2).

If $R_1\le E(\tilde y)$ so that the expected value of future debt discounted at the safe interest rate does not converge to zero in equation (13.10.19), it follows that the expected sum of all future government surpluses discounted at the safe interest rate in equation (13.10.15) falls short of the initial debt. In fact, our example is then associated with negative expected surpluses at all future horizons,

$$\begin{aligned}E_t(\tau_{t+j}-g_{t+j})&=E_t(b_{t+j-1}-b_{t+j}/R_{1,t+j})=E_t\left[(R_1-\tilde y_{t+j})by_{t+j-1}\right]\\ &=[R_1-E(\tilde y)]\,b\,[E(\tilde y)]^{j-1}y_t\begin{cases}>0, & \text{if } R_1>E(\tilde y);\\ =0, & \text{if } R_1=E(\tilde y);\\ <0, & \text{if } R_1<E(\tilde y);\end{cases}\end{aligned} \tag{13.10.20}$$

where the first equality invokes budget constraint (13.10.6). Thus, for $R_1\le E(\tilde y)$, the sum of covariance terms in equation (13.10.15) must be positive. The described debt policy also clearly has this implication where, for example, a low realization of $\tilde y_{t+j}$ implies a relatively high marginal utility of consumption and at the same time forces taxes up in order to maintain the targeted debt-income ratio in the face of a relatively low $y_{t+j}$.

As pointed out by Bohn (1995), this example illustrates the problem with empirical studies such as Hamilton and Flavin (1986), Wilcox (1989), Hansen, Roberds and Sargent (1991), Gali (1991), and Roberds (1996) that use safe interest rates as discount factors when assessing the sustainability of fiscal policy. Such an approach would only be justified if future government surpluses were uncorrelated with future marginal utilities so that the covariance terms in equation (13.10.15) would vanish. This condition is trivially true in a nonstochastic economy or if agents are risk neutral; otherwise, it is difficult, in practice, to imagine a tax and spending policy that is uncorrelated with the difference between aggregate income and government spending that determines the marginal utility of consumption.

### A. Harrison-Kreps (1978) heterogeneous beliefs

This appendix sketches a model of Harrison and Kreps (1978) that features heterogeneous beliefs, incomplete markets, short sales constraints, and possibly (leverage) limits on an investor's ability to borrow in order to finance purchases of a risky asset. The model simplifies by ignoring alterations in the distribution of wealth among investors having different beliefs about fundamentals driving asset payouts.[22] There is a fixed number $A$ of shares of an asset. Each share entitles its owner to a stream of dividends $\{d_t\}$ governed by a Markov chain defined on a state space $S\in\{1,2\}$. The dividend obeys

$$d_t=\begin{cases}0 & \text{if } s_t=1;\\ 1 & \text{if } s_t=2.\end{cases}$$

Two types $h=a,b$ of investors are distinguished only by their beliefs about a Markov transition matrix $P$ with typical element $P(i,j)=\mathrm{Prob}(s_{t+1}=j|s_t=i)$. Agents of type $a$ believe the transition matrix

$$P_a=\begin{bmatrix}\frac{1}{2} & \frac{1}{2}\\ \frac{2}{3} & \frac{1}{3}\end{bmatrix}$$

> **[Note 22]**　Such wealth distribution effects are center stage in the models of heterogeneous beliefs described in appendices to chapter 8.

while agents of type $b$ think the transition matrix is

$$P_b=\begin{bmatrix}\frac{2}{3} & \frac{1}{3}\\ \frac{1}{4} & \frac{3}{4}\end{bmatrix}.$$

Associated with transition matrix $P_a$ is the invariant distribution $\pi_a=[\,.57\ \ .43\,]$ and associated with transition matrix $P_b$ is the invariant distribution $\pi_b=[\,.43\ \ .57\,]$.

An owner of the asset at the end of time $t$ is entitled to the dividend at time $t+1$ and the right to sell the asset at time $t+1$. Both types of investors are risk-neutral and both have the same fixed discount factor $\beta\in(0,1)$. In our numerical example, we'll set $\beta=.75$, just as Harrison and Kreps did.

We'll eventually study the consequences of two different assumptions about the number of shares $A$ relative to the resources that our two types of investors can invest in the stock. One possibility is to follow Harrison and Kreps and to assume that both types of investor have access to enough resources (either wealth or the capacity to borrow) to purchase the entire stock of the asset. The alternative assumption is that no single type of investor has sufficient resources to purchase the entire stock of the asset, so both types of investor always hold some of the asset. Short sales of the asset are prohibited.[23]

> **[Note 23]**　With the specified preferences, if there were no constraint on short sales, there would exist no equilibrium. Pessimistic agents would be willing to sell unbounded amounts of the asset at the equilibrium prices computed in (13.A.2).

#### 13.A.1. Optimism and Pessimism

The above specification of the perceived transition matrices $P_a$ and $P_b$, taken directly from Harrison and Kreps, builds in stochastically alternating temporary optimism and pessimism. Remember that state 2 is the high dividend state. In state 1, a type $a$ agent is more optimistic about next period's dividend than is a type $b$ agent, while in state 2, a type $b$ agent is more optimistic about next period's dividend. However, the invariant distributions $\pi_A=[\,.57\ \ .43\,]$ and $\pi_B=[\,.43\ \ .57\,]$ tell us that a type $B$ person is more optimistic about the dividend process in the long run than is a type $A$ person.

#### 13.A.2. Equilibrium price function

Agents know a function mapping the state $s_t$ into the equilibrium price $p(s_t)$. When they choose whether to purchase or sell the asset at $t$, agents know $s_t$.

#### 13.A.3. Comparisons of equilibrium price functions

We compute equilibrium price functions under the following sets of alternative assumptions about beliefs:

1. There is only one type of agent, either $a$ or $b$.
2. There are two types of agent differentiated only by their beliefs. Each type of agent has sufficient resources to purchase all of the asset. This is Harrison and Kreps's setting.
3. There are two types of agent with different beliefs, but because of limited wealth and/or limited leverage, both types of agent hold the asset each period.

#### 13.A.4. Single belief prices

We'll start by pricing the asset under homogeneous beliefs. Suppose that there is only one type of investor, either of type $a$ or $b$, and that this investor always “prices the asset”. Let $p_h=\begin{bmatrix}p_h(1)\\ p_h(2)\end{bmatrix}$ be the equilibrium price vector when all investors are of type $h$. The price today equals the expected discounted value of tomorrow's dividend plus tomorrow's price of the asset:

$$p_h(s)=\beta\left(P_h(s,1)p_h(1)+P_h(s,2)(1+p_h(2))\right),\quad s=1,2.$$

These equations imply that the equilibrium price vector is

$$\begin{bmatrix}p_h(1)\\ p_h(2)\end{bmatrix}=\beta[I-\beta P_h]^{-1}P_h\begin{bmatrix}0\\ 1\end{bmatrix}. \tag{13.A.1}$$

The first two rows of Table 13.A.1 report $p_a(s)$ and $p_b(s)$.

#### 13.A.5. Pricing under heterogeneous beliefs

There are several possibilities. The first is when both types of agent have sufficient wealth to purchase all of the asset themselves. In this case the marginal investor who prices the asset is the more optimistic type, so that the equilibrium price satisfies Harrison and Kreps's key equation:

$$\begin{aligned}\bar p(s)=\beta\max\Big\{&P_a(s,1)\bar p(1)+P_a(s,2)(1+\bar p(2)),\\ &P_b(s,1)\bar p(1)+P_b(s,2)(1+\bar p(2))\Big\}\end{aligned} \tag{13.A.2}$$

for $s=1,2$. The marginal investor who prices the asset in state $s$ is of type $a$ if $P_a(s,1)\bar p(1)+P_a(s,2)(1+\bar p(2))>P_b(s,1)\bar p(1)+P_b(s,2)(1+\bar p(2))$ and of type $b$ if $P_a(s,1)\bar p(1)+P_a(s,2)(1+\bar p(2))<P_b(s,1)\bar p(1)+P_b(s,2)(1+\bar p(2))$. Thus, the marginal investor is always the (temporarily) more optimistic type.

Equations (13.A.2) form a functional equation that, like a Bellman equation, can be solved by starting with a guess for the price vector $\bar p$ and iterating to convergence on the operator that maps a guess $\bar p^j$ into a guess $\bar p^{j+1}$ defined by the right side of (13.A.2), namely

$$\begin{aligned}\bar p^{j+1}(s)=\beta\max\Big\{&P_a(s,1)\bar p^j(1)+P_a(s,2)(1+\bar p^j(2)),\\ &P_b(s,1)\bar p^j(1)+P_b(s,2)(1+\bar p^j(2))\Big\}\end{aligned} \tag{13.A.3}$$

for $s=1,2$.

The third row of Table 13.A.1 reports equilibrium prices that solve the functional equation (13.A.3) when $\beta=.75$. Here the type that is more optimistic about $s_{t+1}$ prices the asset in state $s_t$. It is instructive to compare these prices with the equilibrium prices for the homogeneous belief economies that solve (13.A.1) under beliefs $P_a$ and $P_b$. Equilibrium prices $\bar p$ in the heterogeneous beliefs economy exceed what every prospective investor regards as the fundamental value of the asset in each possible state. The reason is that each purchaser of the asset pays more than he believes its future dividends are worth because he expects to have the option to sell the asset later to another investor who will value the asset more highly.

Agents of type $a$ are willing to pay

$$\hat p_a(s)=\begin{cases}\bar p(1), & \text{if } s_t=1;\\ \beta\left(P_a(2,1)\bar p(1)+P_a(2,2)(1+\bar p(2))\right), & \text{if } s_t=2.\end{cases}$$

while agents of type $b$ are willing to pay

$$\hat p_b(s)=\begin{cases}\beta\left(P_b(1,1)\bar p(1)+P_b(1,2)(1+\bar p(2))\right), & \text{if } s_t=1;\\ \bar p(2), & \text{if } s_t=2.\end{cases}$$

Evidently, $\hat p_a(2)<\bar p(2)$ and $\hat p_b(1)<\bar p(1)$. Agents of type $a$ want to sell the asset in state 2 while agents of type $b$ want to sell it in state 1. The asset changes hands whenever the state changes from 1 to 2 or from 2 to 1. The valuations $\hat p_a(s)$ and $\hat p_b(s)$ are displayed in the fourth and fifth rows of Table 13.A.1. Even the temporarily more pessimistic investors who don't buy the asset think that it is worth more than they think future dividends are worth.

| $s_t$ | 1 | 2 |
|---|---|---|
| $p_a$ | 1.33 | 1.22 |
| $p_b$ | 1.45 | 1.91 |
| $\bar p$ | 1.85 | 2.08 |
| $\hat p_a$ | 1.85 | 1.69 |
| $\hat p_b$ | 1.69 | 2.08 |
| $\check p$ | 1 | 1 |

*Table 13.A.1: Row 1: equilibrium price function $p_a$ under homogeneous beliefs $P_a$. Row 2: equilibrium price function $p_b$ under homogeneous beliefs $P_b$. Row 3: equilibrium price function under heterogeneous beliefs with optimistic marginal investors. Row 4: type $a$ agents are willing to pay $\hat p_a$ for asset. Row 5: type $b$ agents are willing to pay $\hat p_b$ for the asset. Row 6: equilibrium price function under heterogeneous beliefs with pessimistic marginal investors. $\beta=.75$.*

#### 13.A.6. Insufficient funds

Outcomes differ when the more optimistic type of investor has insufficient wealth – or insufficient ability to borrow enough – to hold the entire stock of the asset. In this case, the asset price must adjust to attract pessimistic investors. Instead of equation (13.A.2), the equilibrium price satisfies

$$\begin{aligned}\check p(s)=\beta\min\Big\{&P_a(s,1)\check p(1)+P_a(s,2)(1+\check p(2)),\\ &P_b(s,1)\check p(1)+P_b(s,2)(1+\check p(2))\Big\},\end{aligned} \tag{13.A.4}$$

and the marginal investor who prices the asset is always the type that values it *less* highly than does the other type. Now the marginal investor is always the (temporarily) pessimistic type. Notice from the sixth row of Table 13.A.1 that the pessimistic price $\check p$ is lower than the homogeneous belief prices $p_a$ and $p_b$ in both states.

When pessimistic investors price the asset according to (13.A.4), optimistic agents think that the asset is underpriced. If they could, optimistic agents would willingly borrow at the one-period gross interest rate $\beta^{-1}$ to purchase more of the asset. Constraints on leverage prohibit them from doing so.

When optimistic investors price the asset as in (13.A.3), pessimistic agents think that the asset is overpriced and would like to sell the asset short. Constraints on short sales prevent that.

Scheinkman (2014) interprets the Harrison-Kreps model as a model of a bubble – a situation in which an asset price exceeds what every investor thinks is merited by the asset's underlying dividend stream. Scheinkman stresses these features of the Harrison-Kreps model:

1. Compared to the homogeneous beliefs setting that leads to the pricing formula (13.A.1), high volume occurs when the Harrison-Kreps pricing formula (13.A.3) prevails. Type $a$ agents sell the entire stock of the asset to type $b$ agents every time the state switches from $s_t=1$ to $s_t=2$. Type $b$ agents sell the asset to type $a$ agents every time the state switches from $s_t=2$ to $s_t=1$. Scheinkman takes this as a strength of the model because he observed high volume during “famous bubbles”.
2. If the *supply* of the asset can be increased sufficiently either physically (more “houses” are built) or artificially (ways are invented to short sell claims on houses), bubbles end when the supply of the asset has grown enough to outstrip optimistic investors' resources for purchasing the asset.
3. If optimistic investors finance purchases by borrowing, tightening leverage constraints can extinguish a bubble.

Scheinkman extracts insights about effects of financial regulations on bubbles. He emphasizes how limiting short sales and limiting leverage have opposite effects.

Please notice key differences in the assumptions of the Harrison-Kreps model presented in this appendix and the Blume and Easley model of appendix B of chapter 8. The chapter 8 model assumes complete markets and risk averse consumers; it focuses on the dynamics of continuation wealth in a competitive equilibrium. There is zero volume in the sense that no trades occur after date 0. By way of contrast, the Harrison-Kreps model of this appendix assumes incomplete markets, risk-neutral consumers, and restrictions on short sales. By assuming that both types of agent always have “deep enough pockets” to purchase all of the asset, the model takes wealth dynamics off the table. The Harrison-Kreps model generates high trading volume when the state changes either from 1 to 2 or from 2 to 1.

### B. Gaussian asset-pricing model

The theory of chapter 8 can readily be adapted to a setting in which the state of the economy evolves according to a continuous-state Markov process. We use such a version in chapter 14. Here we give a taste of how such an adaptation can be made by describing an economy in which the state follows a linear stochastic difference equation driven by a Gaussian disturbance. If we supplement this with the specification that preferences are quadratic, we get a setting in which asset prices can be calculated swiftly.

Suppose that the state evolves according to the stochastic difference equation

$$s_{t+1}=As_t+Cw_{t+1} \tag{13.B.1}$$

where $A$ is a matrix whose eigenvalues are bounded from above in modulus by $1/\sqrt{\beta}$ and $w_{t+1}$ is a Gaussian martingale difference sequence adapted to the history of $s_t$. Assume that $Ew_{t+1}w_{t+1}=I$. The conditional density of $s_{t+1}$ is Gaussian:

$$\pi(s_t|s_{t-1})\sim N(As_{t-1},CC'). \tag{13.B.2}$$

More precisely,

$$\pi(s_t|s_{t-1})=K\exp\left\{-.5(s_t-As_{t-1})(CC')^{-1}(s_t-As_{t-1})\right\}, \tag{13.B.3}$$

where $K=(2\pi)^{-\frac{k}{2}}\det(CC')^{-\frac{1}{2}}$ and $s_t$ is $k\times1$. We also assume that $\pi_0(s_0)$ is Gaussian.[24]

> **[Note 24]**　If $s_t$ is stationary, $\pi_0(s_0)$ can be specified to be the stationary distribution of the process.

If $\{c^i_t(s_t)\}_{t=0}^\infty$ is the equilibrium allocation to agent $i$, and the agent has preferences represented by (8.2.1), the equilibrium pricing function satisfies

$$q^0_t(s^t)=\frac{\beta^tu'[c^i_t(s_t)]\pi(s^t)}{u'[c^i_0(s_0)]}. \tag{13.B.4}$$

Once again, let $\{d_t(s_t)\}_{t=0}^\infty$ be a stream of claims to consumption. The time 0 price of the asset with this dividend stream is

$$p_0=\sum_{t=0}^\infty\int_{s^t}q^0_t(s^t)d_t(s_t)\,ds^t.$$

Substituting equation (13.B.4) into the preceding equation gives

$$p_0=\sum_t\int_{s^t}\beta^t\frac{u'[c^i_t(s_t)]}{u'[c^i_0(s_0)]}d_t(s_t)\pi(s^t)ds^t$$

or

$$p_0=E\sum_{t=0}^\infty\beta^t\frac{u'[c_t(s_t)]}{u'[c_0(s_0)]}d_t(s_t). \tag{13.B.5}$$

This formula expresses the time 0 asset price as an inner product of a discounted marginal utility process and a dividend process.[25]

> **[Note 25]**　For two scalar stochastic processes $x,y$, the inner product is defined as $<x,y>=E\sum_{t=0}^\infty\beta^tx_ty_t$.

This formula becomes especially useful in the case that the one-period utility function $u(c)$ is quadratic, so that marginal utilities become linear, and the dividend process $d_t$ is linear in $s_t$. In particular, assume that

$$u(c_t)=-.5(c_t-b)^2 \tag{13.B.6}$$

$$d_t=S_ds_t, \tag{13.B.7}$$

where $b>0$ is a bliss level of consumption. Furthermore, assume that the equilibrium allocation to agent $i$ is

$$c^i_t=S_{ci}s_t, \tag{13.B.8}$$

where $S_{ci}$ is a vector conformable to $s_t$.

The utility function (13.B.6) implies that $u'(c^i_t)=b-c^i_t=b-S_{ci}s_t$. Suppose that unity is one element of the state space for $s_t$, so that we can express $b=S_bs_t$. Then $b-c_t=S_fs_t$, where $S_f=S_b-S_{ci}$, and the asset-pricing formula becomes

$$p_0=\frac{E_0\sum_{t=0}^\infty\beta^ts'_tS'_fS_ds_t}{S_fs_0}. \tag{13.B.9}$$

Thus, to price the asset, we have to evaluate the expectation of the sum of a discounted quadratic form in the state variable. This is easy to do by using results from chapter 2.

In chapter 2, we evaluated the conditional expectation of the geometric sum of the quadratic form

$$\alpha_0=E_0\sum_{t=0}^\infty\beta^ts'_tS'_fS_ds_t.$$

We found that it could be written in the form

$$\alpha_0=s'_0\mu s_0+\sigma, \tag{13.B.10}$$

where $\mu$ is an $(n\times n)$ matrix and $\sigma$ is a scalar that satisfy

$$\begin{aligned}\mu&=S'_fS_d+\beta A'\mu A\\ \sigma&=\beta\sigma+\beta\ \mathrm{trace}\left(\mu CC'\right)\end{aligned} \tag{13.B.11}$$

The first equation of (13.B.11) is a *discrete Lyapunov equation* in the square matrix $\mu$, and can be solved by using one of several algorithms.[26] After $\mu$ has been computed, the second equation can be solved for the scalar $\sigma$.

> **[Note 26]**　The Matlab control toolkit has a program called `dlyap.m`; also see a program called `doublej.m`.

### Exercises

#### Exercise 13.1 A Markov economy

Consider a pure-exchange, representative agent economy. A representative consumer ranks stochastic processes for consumption of a single non-durable good $\{C_t\}_{t=0}^\infty$ according to

$$E_0\sum_{t=0}^\infty\beta^tU(C_t),$$

where $\beta\in(0,1)$ and $U(C)=\frac{C^{1-\gamma}}{1-\gamma}$. The representative consumer's endowment obeys

$$C_{t+1}=\lambda_{t+1}C_t$$

where $\lambda_{t+1}$ is described by a finite state Markov chain with transition matrix

$$P_{ij}=\mathrm{Prob}\left(\lambda_{t+1}=\bar\lambda_j|\lambda_t=\bar\lambda_i\right)$$

and $\forall t\ge0$, $\lambda_t\in\{\bar\lambda_1,\bar\lambda_2,\ldots,\bar\lambda_n\}$.

**a.**　Assume that there are complete markets in one-step-ahead Arrow securities. Compute equilibrium prices of one-step-ahead Arrow securities.

**b.**　Compute what prices would be for two-step-ahead Arrow securities if these markets were open too.

**c.**　Describe how to compute an equilibrium *pricing function* of a “Lucas tree,” that is, an *ex dividend* claim to the endowment. In particular, using a “resolvent operator,” give a formula for the pricing function cast entirely in terms of matrices.

**d.**　An infinite horizon call option on the Lucas tree entitles the owner of the option to purchase the tree (ex this period's dividend) at any time from now on at a *strike price* $\check p$. Please write a Bellman equation for the function that prices an infinite horizon call option on the Lucas tree. Describe an iterative algorithm that you could use to compute this function, using matrix algebra only.

**e.**　Please tell how the algorithm that you described in your answer to part **d** uses a contraction mapping. Verify that the mapping in question is a contraction.

#### Exercise 13.2 A Harrison-Kreps asset market

**a.**　Consider the Harrison-Kreps model of a market for an asset set out in appendix A. Suppose that agents of types $a$ believe the transition matrix

$$P_a=\begin{bmatrix}\frac{1}{2} & \frac{1}{2}\\ \frac{3}{4} & \frac{1}{4}\end{bmatrix}$$

while agents of type $b$ think the transition matrix is

$$P_b=\begin{bmatrix}\frac{3}{4} & \frac{1}{4}\\ \frac{1}{2} & \frac{1}{2}\end{bmatrix}.$$

Please assume that $\beta=.75$. For these parameter values, please compute a counterpart to table Table 13.A.1, filling in all rows.

**b.**　Consider the model of the asset market in appendix A. Suppose that agents of types $a$ believe the transition matrix

$$P_a=\begin{bmatrix}\frac{1}{2} & \frac{1}{2}\\ \frac{1}{2} & \frac{1}{2}\end{bmatrix}$$

while agents of type $b$ think the transition matrix is

$$P_b=\begin{bmatrix}\frac{3}{4} & \frac{1}{4}\\ \frac{2}{3} & \frac{1}{3}\end{bmatrix}.$$

Please assume that $\beta=.75$. For these parameter values, please compute a counterpart to table Table 13.A.1, filling in all rows.

**c.**　Let $\bar p\in\mathbb{R}^2$ be a price vector whose $i$th component is a price in state $s_i$. Define an operator $T:\mathbb{R}^2\to\mathbb{R}^2$ for which equation (13.A.2) can be written $\bar p=T(\bar p)$. Prove that $T$ satisfies Blackwell's sufficient conditions for being a contraction (please see the appendix on functional analysis at the end of this book for a statement of these conditions).

#### Exercise 13.3 Lucas asset pricing model again

Assume that the growth rate of the consumption process $\{c_t\}_{t=0}^\infty$ of a representative consumer is governed by a finite state Markov chain, so that

$$c_{t+1}=\lambda_{t+1}c_t,$$

where $\lambda_{t+1}$ takes one of the values in $\Lambda=[\bar\lambda_1,\ldots,\bar\lambda_n]$ and $P$ is a stochastic matrix whose elements are transition probabilities for $\lambda_t$. The representative consumer orders consumption streams according to

$$E_0\sum_{t=0}^\infty\beta^tu(c_t),\quad\beta\in(0,1)$$

where $E_0$ denotes a mathematical expectation conditional on time 0 information, assumed to include $c_0$ and $\lambda_0$, and

$$u(c)=\frac{c^{1-\gamma}}{1-\gamma}\ \text{ with }\ \gamma>0.$$

**a.**　Please price a risk-free consol that promises to pay a constant stream of $\zeta>0$ units of time $t$ consumption goods. Let $p_t$ be the price of an ex-coupon claim to the consol, one that entitles an owner at the end of period $t$ to $\zeta$ in period $t+1$ and the right to sell the claim for $p_{t+1}$ in period $t+1$. Give an argument to show that the price satisfies

$$u'(c_t)p_t=\beta E_t\left[u'(c_{t+1})(\zeta+p_{t+1})\right],$$

being careful to state what you are assuming about what the representative investor-consumer takes as given, and what she assumes about what she takes as given.

**b.**　Please guess that $p_t$ can be written as a function $p(\lambda_t)$ of the Markov state. Please write a Bellman equation for $p(\lambda)$. Tell how to solve it and also describe conditions on $\Lambda,P,\beta,\gamma$ that guarantee that a solution exists.

**c.**　**Infinite horizon call option**　Now we want to price an infinite horizon option to purchase the consol described in part **b** at a “strike price” $p_S$. The option entitles the owner at the beginning of a period either to purchase the bond at price $p_S$ or not to exercise the option now and instead to retain the right to exercise it later. The option does not expire until its current owner chooses to exercise it. An important detail is that the current owner of the option is entitled to purchase the consol at the price $p_S$ at the beginning of any period, after the coupon has been paid to the previous owner of the bond. The fundamentals of the economy remain the same. Thus, the stochastic discount factor continues to be $m_{t+1}=\beta\frac{u'(c_{t+1})}{u'(c_t)}$ and the consumption growth rate continues to be $\lambda_{t+1}$, which is governed by a finite state Markov chain. Let $w(\lambda_t)$ be the value of the option when the time $t$ growth state is known to be $\lambda_t$ but before the owner has decided whether or not to exercise the option at time $t$. Please form a Bellman equation for $w(\lambda)$ and describe how to solve it.

**d.**　**Infinite horizon put option**　Please describe how to price an option to sell the consol described in part **b** at a “strike price” $p_S$. The option entitles the owner at the beginning of a period either to sell the bond at price $p_S$ or not to exercise the option now and instead to retain the right to exercise it later. The option does not expire until its current owner chooses to exercise it. An important detail is that the current owner of the option is entitled to sell the consol at the price $p_S$ at the beginning of any period, after the coupon has been paid to the previous owner of the bond. The fundamentals of the economy remain the same. Let $J(\lambda_t)$ be the value of the option when the time $t$ growth state is known to be $\lambda_t$ but before the owner has decided whether or not to exercise the option at time $t$. Please form a Bellman equation for $J(\lambda)$ and describe how to solve it.

#### Exercise 13.4 A baby Lucas model

There is no risk. A consumer has preferences over consumption streams $\{c_t\}_{t=0}^\infty$ ordered by

$$\sum_{t=0}^\infty\beta^t\left(\frac{c_t^{1-\gamma}}{1-\gamma}\right)$$

where $\beta\in(0,1)$ and $\gamma\ge1$. The consumer owns one unit of the time 0 consumption good and nothing more. Each period $t\ge0$, the consumer can purchase or sell time $t+1$ consumption goods at a price of $Q(t,t+1)$ time $t$ consumption goods per unit of time $t$ consumption goods. It happens that

$$Q(t,t+1)=\delta\left(\frac{X_{t+1}}{X_t}\right)^{-\theta},$$

where $\{X_t\}_{t=0}^\infty$ is a known sequence with $X_t\ge0$ for all $t\ge0$, $\delta\in(0,1)$, $\theta\ge0$.

**a.**　Please compute $\left\{\frac{c_{t+1}}{c_t}\right\}_{t=0}^\infty$ in an optimal consumption plan.

**b.**　Now assume that $X_t=\phi^tX_0$ where $X_0>0$. Please compute $\left\{\frac{c_{t+1}}{c_t}\right\}_{t=0}^\infty$ in an optimal consumption plan.

**c.**　Please compute an optimal consumption plan $\{c_t\}_{t=0}^\infty$, giving sufficient conditions on $\gamma,\theta,\phi,\delta,\beta$ for key objects to be well defined. Please describe the consumer's holdings of risk-free one period bonds at each date $t\ge0$.

*Hint:* It can useful to work backwards by first finding $\left\{\frac{c_{t+1}}{c_t}\right\}_{t=0}^\infty$ in an optimal consumption plan, then as a last step to use a time 0 budget constraint to determine an optimal $c_0$.

**d.**　Now assume that $\delta=\beta$ and $\gamma=\theta$. Please describe senses in which the consumer now can and cannot be said to be a “representative consumer”.

#### Exercise 13.5 Another baby Lucas model

There is risk. A consumer has preferences over consumption streams $\{c_t\}_{t=0}^\infty$ ordered by

$$\sum_{t=0}^\infty\sum_{s^t}\beta^t\left(\frac{c_t(s^t)^{1-\gamma}}{1-\gamma}\right)\pi_t(s^t)$$

where $\beta\in(0,1)$, $\gamma\ge1$, $s^t=[s_0,\ldots,s_t]$, and $s_t\in[\bar s_1,\ldots,\bar s_n]$, the state space for an $n$-state Markov chain with transition matrix $P$ whose $i,j$ element is $P_{ij}=\mathrm{Prob}(s_{t+1}=\bar s_j|s_t=\bar s_i)$; the initial state $s_0$ is known at time $t$; $\pi_t(s^t)$ is the implied joint probability density of $s^t$. A random variable $X_t=\bar x_i$ when $s_t=\bar s_i$. There is a complete set of Arrow securities at each date. In particular, when $X_t=\bar x_i$ at date $t$, one unit of consumption at date $t+1$ when $X_{t+1}=\bar x_j$ costs

$$Q_{ij}=\beta\left(\frac{\bar x_j}{\bar x_i}\right)^{-\gamma}P_{ij}$$

units of time $t$ consumption. The consumer owns one unit of time 0 consumption in known state $s_0$ and nothing else.

**a.**　Compute the consumer's optimal consumption plan $\{c_t\}_{t=0}^\infty$. At each state $\bar x_i$, please describe the consumer's holdings of all one-period Arrow securities paying off next period at each state $\bar x_j$.

**b.**　Please describe a sense in which the consumer in part **a** can be said to be a “representative consumer”.

*Hint:* It can useful to work backwards by first finding $\left\{\frac{c_{t+1}}{c_t}\right\}_{t=0}^\infty$ in an optimal consumption plan, then as a last step to use a time 0 budget constraint to determine an optimal $c_0$.
