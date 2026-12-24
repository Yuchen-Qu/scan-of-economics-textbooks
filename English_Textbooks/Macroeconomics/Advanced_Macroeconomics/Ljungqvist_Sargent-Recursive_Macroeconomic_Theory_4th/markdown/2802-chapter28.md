---
title: "Chapter 28 Credit and Currency"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1218–1228"
printed_pages: "1179–1189"
transcribed: "2026-12-24"
---

### 28.5. Townsend's "turnpike" interpretation

The preceding analysis of currency is artificial in the sense that it depends entirely on our having arbitrarily ruled out the existence of markets for private loans. The physical setup of the model itself provided no reason for those loan markets not to exist, and indeed good reasons for it to exist. In addition, for many questions that we want to analyze, we want a model in which private loans and currency coexist, with currency being valued.[2]

Robert Townsend has proposed a model whose mathematical structure is identical with the preceding model, but in which a global market in private loans cannot emerge because agents are spatially separated. Townsend's setup can accommodate local markets for private loans, so that it meets the objections to the model that we have expressed. But first we will focus on a version of Townsend's model where local credit markets cannot emerge, which will be mathematically equivalent to our model above.

> **[Note 2]**　In the United States today, for example, $M_1$ consists of the sum of demand deposits (a part of which is backed by commercial loans and another, smaller part of which is backed by reserves or currency) and currency held by the public. Thus, $M_1$ is not interpretable as the $m$ in our model.

![Figure 28.5.1](../images/chapter28/fig28-5-1-endowment-pattern-turnpike.png)

**Figure 28.5.1:** Endowment pattern along a Townsend turnpike. The turnpike is of infinite extent in each direction, and has equidistant trading posts. Each trading post has equal numbers of east-heading and west-heading agents. At each trading post (the black dots) each period, for each east-heading agent there is a west-heading agent with whom he would like to borrow or lend. But itineraries rule out the possibility of repayment.

The economy starts at time $t=0$, with $N$ east-heading migrants and $N$ west-heading migrants physically located at each of the integers along a "turnpike" of infinite length extending in both directions. Each of the integers $n=0,\pm1,\pm2,\ldots$ is a trading post number. Agents can trade the one good only with agents at the trading post at which they find themselves at a given date. An east-heading agent at an even-numbered trading post is endowed with one unit of the consumption good, and an odd-numbered trading post has an endowment of zero units (see Figure 28.5.1). A west-heading agent is endowed with zero units at an even-numbered trading post and with one unit of the consumption good at an odd-numbered trading post. Finally, at the end of each period, each east-heading agent moves one trading post to the east, whereas each west-heading agent moves one trading post to the west. The turnpike along which the trading posts are located is of infinite length in each direction, implying that the east-heading and west-heading agents who are paired at time $t$ will never meet again. This feature means that there can be no private debt between agents moving in opposite directions. An IOU between agents moving in opposite directions can never be collected because a potential lender never meets the potential borrower again, nor does the lender meet anyone who ever meets the potential borrower, and so on, ad infinitum.

Let an agent who is endowed with one unit of the good $t=0$ be called an agent of type $o$ and an agent who is endowed with zero units of the good at $t=0$ be called an agent of type $e$. Agents of type $h$ have preferences summarized by $\sum_{t=0}^{\infty}\beta^t u(c_t^h)$. Finally, start the economy at time 0 by having each agent of type $e$ endowed with $m_{-1}^e=m$ units of unbacked currency and each agent of type $o$ endowed with $m_{-1}^o=0$ units of unbacked currency.

With the symbols thus reinterpreted, this model involves precisely the same mathematics as that which was analyzed earlier. Agents' spatial separation and their movements along the turnpike have been set up to produce a physical reason that a global market in private loans cannot exist. The various propositions about the equilibria of the model and their optimality that were already proved apply equally to the turnpike version.[3],[4] Thus, in Townsend's version of the model, spatial separation is the "friction" that provides a potential social role for a valued unbacked currency. The spatial separation of agents and their endowment patterns give a setting in which private loan markets are limited by the need for people who trade IOUs to be linked together, if only indirectly, recurrently over time and space.

> **[Note 3]**　A version of the model could be constructed in which local private markets for loans coexist with valued unbacked currency. To build such a model, one would assume some heterogeneity in the time patterns of the endowment of agents who are located at the same trading post and are headed in the same direction. If half of the east-headed agents located at trading post $i$ at time $t$ have present and future endowment pattern $y_t^h=(\alpha,\gamma,\alpha,\gamma,\ldots)$, for example, whereas the other half of the east-headed agents have $(\gamma,\alpha,\gamma,\alpha,\ldots)$ with $\gamma\neq\alpha$, then there is room for local private loans among this cohort of east-headed agents. Whether or not there exists an equilibrium with valued currency depends on how nearly Pareto optimal the equilibrium with local loan markets is.

> **[Note 4]**　Narayana Kocherlakota (1998) has analyzed the frictions in the Townsend turnpike and overlapping generations model. By permitting agents to use history-dependent decision rules, he has been able to support optimal allocations with the equilibrium of a gift-giving game. Those equilibria leave no room for valued fiat currency. Thus, Kocherlakota's view is that the frictions that give valued currency in the Townsend turnpike must include the restrictions on the strategy space that Townsend implicitly imposed.

### 28.6. The Friedman rule

Friedman's proposal to pay interest on currency by engineering a deflation can be used to solve for a Pareto optimal allocation in this economy. Friedman's proposal is to decrease the currency stock by means of lump-sum taxes at a properly chosen rate. Let the government's budget constraint be

$$M_t=(1+\tau)M_{t-1}.$$

There are $N$ households of each type. At time $t$, the government transfers or taxes nominal balances in amount $\tau M_{t-1}/(2N)$ to each household of each type. The total transfer at time $t$ is thus $\tau M_{t-1}$, because there are $2N$ households receiving transfers.

The household's time $t$ budget constraint becomes

$$p_t c_t + m_t \leq p_t y_t + \frac{\tau}{2}\frac{M_{t-1}}{N} + m_{t-1}.$$

We guess an equilibrium allocation of the same periodic pattern (28.4.3). For the price level, we make the "quantity theory" guess $M_t/p_t=k$, where $k$ is a constant. Substituting this guess into the government's budget constraint gives

$$\frac{M_t}{p_t}=(1+\tau)\frac{M_{t-1}}{p_{t-1}}\frac{p_{t-1}}{p_t},$$

or

$$k=(1+\tau)k\frac{p_{t-1}}{p_t},$$

or

$$p_t=(1+\tau)p_{t-1}, \tag{28.6.1}$$

which is our guess for the price level.

Substituting the price level guess and the allocation guess into the odd agent's first-order condition (28.4.2) at $t=0$ and rearranging shows that $c_0$ is now the root of

$$\frac{1}{1+\tau}-\frac{u'(c_0)}{\beta u'(1-c_0)}=0. \tag{28.6.2}$$

The price level at time $t=0$ can be determined by evaluating the odd agent's time 0 budget constraint at $m_{-1}^o=0$ and $m_0^o=M_0/N=(1+\tau)M_{-1}/N$, with the result that

$$(1-c_0)p_0=\frac{M_{-1}}{N}\left(1+\frac{\tau}{2}\right).$$

Finally, the allocation guess must also satisfy the even agent's first-order condition (28.4.2) at $t=0$ but not necessarily with equality, since the stationary equilibrium has $m_0^e=0$. After substituting $(c_0^e,c_1^e)=(1-c_0,c_0)$ and (28.6.1) into (28.4.2), we have

$$\frac{1}{1+\tau}\leq \frac{u'(1-c_0)}{\beta u'(c_0)}. \tag{28.6.3}$$

The substitution of (28.6.2) into (28.6.3) yields a restriction on the set of periodic allocations of type (28.4.3) that can be supported as one of our stationary monetary equilibria,

$$\left[\frac{u'(c_0)}{u'(1-c_0)}\right]^2\leq 1 \quad \Longrightarrow \quad c_0\geq 0.5.$$

This restriction on $c_0$, together with (28.6.2), implies a corresponding restriction on the set of permissible monetary/fiscal policies, $1+\tau\geq\beta$.

#### 28.6.1. Welfare

For allocations of the class (28.4.3), the utility functionals of odd and even agents, respectively, take values that are functions of the single parameter $c_0$, namely,

$$U^o(c_0)=\frac{u(c_0)+\beta u(1-c_0)}{1-\beta^2},$$

$$U^e(c_0)=\frac{u(1-c_0)+\beta u(c_0)}{1-\beta^2}.$$

Both expressions are strictly concave in $c_0$, with derivatives

$$U^{o\prime}(c_0)=\frac{u'(c_0)-\beta u'(1-c_0)}{1-\beta^2},$$

$$U^{e\prime}(c_0)=\frac{-u'(1-c_0)+\beta u'(c_0)}{1-\beta^2}.$$

The Inada condition (28.2.1) ensures strictly interior maxima with respect to $c_0$. For the odd agents, the preferred $c_0$ satisfies $U^{o\prime}(c_0)=0$, or

$$\frac{u'(c_0)}{\beta u'(1-c_0)}=1, \tag{28.6.4}$$

which by (28.6.2) is the zero-inflation equilibrium, $\tau=0$. For the even agents, the preferred allocation given by $U^{e\prime}(c_0)=0$ implies $c_0<0.5$, and can therefore not be implemented as a monetary equilibrium above. Hence, the even agents' preferred stationary monetary equilibrium is the one with the smallest permissible $c_0$, i.e., $c_0=0.5$. According to (28.6.2), this allocation can be supported by choosing money growth rate $1+\tau=\beta$, which is then also the equilibrium gross rate of deflation. Notice that all agents, both odd and even, are in agreement that they prefer no inflation to positive inflation, that is, they prefer $c_0$ determined by (28.6.4) to any higher value of $c_0$.

To abstract from the described conflict of interest between odd and even agents, suppose that the agents must pick their preferred monetary policy under a "veil of ignorance," before knowing their true identity. Since there are equal numbers of each type of agent, an individual faces a fifty-fifty chance of her identity being an odd or an even agent. Hence, prior to knowing one's identity, the expected lifetime utility of an agent is

$$\bar U(c_0)\equiv \frac{1}{2}U^o(c_0)+\frac{1}{2}U^e(c_0)=\frac{u(c_0)+u(1-c_0)}{2(1-\beta)}.$$

The *ex ante* preferred allocation $c_0$ is determined by the first-order condition $\bar U'(c_0)=0$, which has the solution $c_0=0.5$. Collecting equations (28.6.1), (28.6.2), and (28.6.3), this preferred policy is characterized by

$$\frac{p_t}{p_{t+1}}=\frac{1}{1+\tau}=\frac{u'(c_t^o)}{\beta u'(c_{t+1}^o)}=\frac{u'(c_t^e)}{\beta u'(c_{t+1}^e)}=\frac{1}{\beta}, \qquad \forall t\geq 0,$$

where $c_j^i=0.5$ for all $j\geq 0$ and $i\in\{o,e\}$. Thus, the real return on money, $p_t/p_{t+1}$, equals a common marginal rate of intertemporal substitution, $\beta^{-1}$, and this return would therefore also constitute the real interest rate if there were a credit market. Moreover, since the gross real return on money is the inverse of the gross inflation rate, it follows that the gross real interest rate $\beta^{-1}$ multiplied by the gross rate of inflation is unity, or the net nominal interest rate is zero. In other words, all agents are *ex ante* in favor of Friedman's rule.

Figure 28.6.1 shows the "utility possibility frontier" associated with this economy. Except for the allocation associated with Friedman's rule, the allocations associated with stationary monetary equilibria lie inside the utility possibility frontier.

![Figure 28.6.1](../images/chapter28/fig28-6-1-utility-possibility-frontier.png)

**Figure 28.6.1:** Utility possibility frontier on the Townsend turnpike. The locus of points $ABC$ denotes allocations attainable in stationary monetary equilibria. Point $B$ is the allocation associated with the zero-inflation monetary equilibrium. Point $A$ is associated with Friedman's rule, while points between $B$ and $C$ correspond to stationary monetary equilibria with inflation.

### 28.7. Inflationary finance

The government prints new currency in total amount $M_t-M_{t-1}$ in period $t$ and uses it to purchase a constant amount $G$ of goods in period $t$. The government's time $t$ budget constraint is

$$M_t-M_{t-1}=p_t G, \qquad t\geq 0. \tag{28.7.1}$$

Preferences and endowment patterns of odd and even agents are as specified previously. We now use the following definition:

**DEFINITION 4:** A *competitive equilibrium* is a price level sequence $\{p_t\}_{t=0}^{\infty}$, a money supply process $\{M_t\}_{t=-1}^{\infty}$, an allocation $\{c_t^o,c_t^e,G_t\}_{t=0}^{\infty}$ and nonnegative money holdings $\{m_t^o,m_t^e\}_{t=-1}^{\infty}$ such that (a) given the price sequence and $(m_{-1}^o,m_{-1}^e)$, the allocation solves the optimum problems of households of both types; (b) the government's budget constraint is satisfied for all $t\geq 0$; and (c) $N(c_t^o+c_t^e)+G_t=N$, for all $t\geq 0$; and $m_t^o+m_t^e=M_t/N$, for all $t\geq -1$.

For $t\geq 1$, write the government's budget constraint as

$$\frac{M_t}{Np_t}=\frac{p_{t-1}}{p_t}\frac{M_{t-1}}{Np_{t-1}}+\frac{G}{N},$$

or

$$\tilde m_t=R_{t-1}\tilde m_{t-1}+g, \tag{28.7.2}$$

where $g=G/N$, $\tilde m_t=M_t/(Np_t)$ is per-odd-person real balances, and $R_{t-1}=p_{t-1}/p_t$ is the rate of return on currency from $t-1$ to $t$.

To compute an equilibrium, we guess an allocation of the periodic form

$$\{c_t^o\}_{t=0}^{\infty}=\{c_0,1-c_0-g,c_0,1-c_0-g,\ldots\}, \tag{28.7.3}$$

$$\{c_t^e\}_{t=0}^{\infty}=\{1-c_0-g,c_0,1-c_0-g,c_0,\ldots\}.$$

We guess that $R_t=R$ for all $t\geq 0$, and again guess a "quantity theory" outcome

$$\tilde m_t=\tilde m \qquad \forall t\geq 0.$$

Evaluating the odd household's time 0 first-order condition for currency at equality gives

$$\beta R=\frac{u'(c_0)}{u'(1-c_0-g)}. \tag{28.7.4}$$

With our guess, real balances held by each odd agent at the end of period 0, $m_0^o/p_0$, equal $1-c_0$, and time 1 consumption, which also is $R$ times the value of these real balances held from 0 to 1, is $1-c_0-g$. Thus, $(1-c_0)R=(1-c_0-g)$, which implies that

$$R=\frac{1-c_0-g}{1-c_0}. \tag{28.7.5}$$

Equations (28.7.4) and (28.7.5) are two simultaneous equations that we want to solve for $(c_0,R)$.

![Figure 28.7.1](../images/chapter28/fig28-7-1-revenue-inflation-tax.png)

**Figure 28.7.1:** Revenue from inflation tax $m(R)(1-R)$ and deficit for $\beta=.95,\delta=2,g=.2$. The gross rate of return on currency is on the $x$-axis; $g$ and the revenue from inflation are on the $y$-axis.

Use equation (28.7.5) to eliminate $(1-c_0-g)$ from equation (28.7.4) to get

$$\beta R=\frac{u'(c_0)}{u'[R(1-c_0)]}.$$

Recalling that $(1-c_0)=m_0$, this can be written

$$\beta R=\frac{u'(1-m_0)}{u'(Rm_0)}. \tag{28.7.6}$$

For the power utility function $u(c)=\frac{c^{1-\delta}}{1-\delta}$, this equation can be solved for $m_0$ to get the demand function for currency

$$m_0=\tilde m(R)\equiv \frac{(\beta R^{1-\delta})^{1/\delta}}{1+(\beta R^{1-\delta})^{1/\delta}}. \tag{28.7.7}$$

Substituting this into the government budget constraint (28.7.2) gives

$$\tilde m(R)(1-R)=g. \tag{28.7.8}$$

This equation equates the revenue from the inflation tax, namely, $\tilde m(R)(1-R)$, to the government deficit, $g$. The revenue from the inflation tax is the product of real balances and the inflation tax rate $1-R$. The equilibrium value of $R$ solves equation (28.7.8).

![Figure 28.7.2](../images/chapter28/fig28-7-2-laffer-curve.png)

**Figure 28.7.2:** Revenue from inflation tax $m(R)(1-R)$ and deficit for $\beta=.95,\delta=.7,g=.2$. The rate of return on currency is on the $x$-axis; $g$ and the revenue from inflation are on the $y$-axis. Here there is a Laffer curve.

Figures 28.7.1 and 28.7.2 depict the determination of the stationary equilibrium value of $R$ for two sets of parameter values. For the case $\delta=2$, shown in Figure 28.7.1, there is a unique equilibrium $R$; there is a unique equilibrium for every $\delta\geq 1$. For $\delta\geq 1$, the demand function for currency slopes upward as a function of $R$, as for the example in Figure 28.7.3. For $\delta<1$, there can occur multiple stationary equilibria, as for the example in Figure 28.7.2. In such cases, there is a Laffer curve in the revenue from the inflation tax. Notice that the demand for real balances is downward sloping as a function of $R$ when $\delta<1$.

The initial price level is determined by the time 0 budget constraint of the government, evaluated at equilibrium time 0 real balances. In particular, the time 0 government budget constraint can be written

$$\frac{M_0}{Np_0}-\frac{M_{-1}}{Np_0}=g,$$

or

$$\tilde m-g=\frac{M_{-1}}{Np_0}.$$

Equating $\tilde m$ to its equilibrium value $1-c_0$ and solving for $p_0$ gives

$$p_0=\frac{M_{-1}}{N(1-c_0-g)}.$$

![Figure 28.7.3](../images/chapter28/fig28-7-3-demand-real-balances.png)

**Figure 28.7.3:** Demand for real balances on the $y$-axis as a function of the gross rate of return on currency on the $x$-axis when $\beta=.95,\delta=2$.
