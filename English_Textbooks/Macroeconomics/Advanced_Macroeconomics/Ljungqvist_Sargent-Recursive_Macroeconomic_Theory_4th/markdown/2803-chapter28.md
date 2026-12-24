---
title: "Chapter 28 Credit and Currency"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1228–1238"
printed_pages: "1189–1199"
transcribed: "2026-12-24"
---

### 28.8. Legal restrictions

This section adapts ideas of Bryant and Wallace (1984) and Villamil (1988) to the turnpike environment. Those authors analyzed situations in which the government could make all savers better off by introducing a price discrimination scheme for marketing its debt. The analysis formalizes some ideas mentioned by John Maynard Keynes (1940).

Figure 28.8.1 depicts the terms on which an odd agent at $t=0$ can transfer consumption between 0 and 1 in an equilibrium with inflationary finance. The agent is endowed at the point $(1,0)$. The monetary mechanism allows him to transfer consumption between periods on the terms $c_1=R(1-c_0)$, depicted by the budget line connecting 1 on the $c_t$-axis with the point $B$ on the $c_{t+1}$-axis. The government insists on raising revenues in the amount $g$ for each pair of an odd and an even agent, which means that $R$ must be set so that the tangency between the agent's indifference curve and the budget line $c_1=R(1-c_0)$ occurs at the intersection of the budget line and the straight line connecting $1-g$ on the $c_t$-axis with the point $1-g$ on the $c_{t+1}$-axis. At this point, the marginal rate of substitution for odd agents is

$$\frac{u'(c_0)}{\beta u'(1-c_0-g)}=R,$$

![Figure 28.8.1](../images/chapter28/fig28-8-1-odd-agent-time0-opportunities.png)

**Figure 28.8.1:** The budget line starting at $(1,0)$ and ending at the point $B$ describes an odd agent's time 0 opportunities in an equilibrium with inflationary finance. Because this equilibrium has the “private consumption feasibility menu” intersecting the odd agent's indifference curve, a “forced saving” legal restriction can be used to put the odd agent onto a higher indifference curve than $I$, while leaving even agents better off and the government with revenue $g$. If the individual is confronted with a minimum denomination $F$ at the rate of return associated with the budget line ending at $H$, he would choose to consume $1-F$.

![Figure 28.8.2](../images/chapter28/fig28-8-2-minimum-denomination-return.png)

**Figure 28.8.2:** The minimum denomination $F$ and the return on money can be lowered vis-à-vis their setting associated with line $DH$ in Figure 28.8.1 to make the odd household better off, raise the same revenues for the government, and leave even households better off (as compared to no government intervention). The lower value of $F$ puts the odd household at $E$, which leaves him at the higher indifference curve $I'$. The minimum denomination $F$ and the return on money can be lowered vis-à-vis their setting associated with line $DH$ in Figure 28.8.1 to make the odd household better off, raise the same revenues for the government, and leave even households better off (as compared to no government intervention). The lower value of $F$ puts the odd household at $E$, which leaves him at the higher indifference curve $I'$.

(because currency holdings are positive). For even agents, the marginal rate of substitution is

$$\frac{u'(1-c_0-g)}{\beta u'(c_0)}=\frac{1}{\beta^2 R}>1,$$

where the inequality follows from the fact that $R<1$ under inflationary finance.

The fact that the odd agent's indifference curve intersects the solid line connecting $(1-g)$ on the two axes indicates that the government could improve the welfare of the odd agent by offering him a higher rate of return subject to a minimal real balance constraint. The higher rate of return is used to send the line $c_1=(1-R)c_0$ into the lens-shaped area in Figure 28.8.1 onto a higher indifference curve. The minimal real balance constraint is designed to force the agent onto the “postgovernment share” feasibility line connecting the points $1-g$ on the two axes.

Thus, notice that in Figure 28.8.1, the government can raise the same revenue by offering odd agents the *higher* rate of return associated with the line connecting 1 on the $c_t$ axis with the point $H$ on the $c_{t+1}$ axis, provided that the agent is required to save at least $F$, if he saves at all. This minimum saving requirement would make the household's budget set the point $(1,0)$ together with the heavy segment $DH$. With the setting of $F,R$ associated with the line $DH$ in Figure 28.8.1, odd households have the same two-period utility as without this scheme. (Points $D$ and $A$ lie on the same indifference curve.) However, it is apparent that there is room to lower $F$ and lower $R$ a bit, and thereby move the odd household into the lens-shaped area. See Figure 28.8.2.

The marginal rates of substitution that we computed earlier indicate that this scheme makes both odd and even agents better off relative to the original equilibrium. The odd agents are better off because they move into the lens-shaped area in Figure 28.8.1. The even agents are better off because relative to the original equilibrium, they are being permitted to “borrow” at a gross rate of interest of 1. Since their marginal rate of substitution at the original equilibrium is $1/(\beta^2 R)>1$, this ability to borrow makes them better off.

### 28.9. A two-money model

There are two types of currency being issued, in amounts $M_{it}$, $i=1,2$, by each of two countries. The currencies are issued according to the rules

$$M_{it}-M_{it-1}=p_{it}G_{it}, \quad i=1,2, \tag{28.9.1}$$

where $G_{it}$ is total purchases of time $t$ goods by the government issuing currency $i$, and $p_{it}$ is the time $t$ price level denominated in units of currency $i$. We assume that currencies of both types are initially equally distributed among the even agents at time 0. Odd agents start out with no currency.

Household $h$'s optimum problem becomes to maximize $\sum_{t=0}^{\infty}\beta^t u(c_t^h)$ subject to the sequence of budget constraints

$$c_t^h+\frac{m_{1t}^h}{p_{1t}}+\frac{m_{2t}^h}{p_{2t}}\le y_t^h+\frac{m_{1t-1}^h}{p_{1t}}+\frac{m_{2t-1}^h}{p_{2t}},$$

where $m_{jt-1}^h$ are nominal holdings of country $j$'s currency by household $h$. Currency holdings of each type must be nonnegative. The first-order conditions for the household's problem with respect to $m_{jt}^h$ for $j=1,2$ are

$$\frac{\beta u'(c_{t+1}^h)}{p_{1t+1}}\le\frac{u'(c_t^h)}{p_{1t}}, \quad =\text{ if } m_{1t}^h>0,$$

$$\frac{\beta u'(c_{t+1}^h)}{p_{2t+1}}\le\frac{u'(c_t^h)}{p_{2t}}, \quad =\text{ if } m_{2t}^h>0.$$

If agent $h$ chooses to hold both currencies from $t$ to $t+1$, these first-order conditions imply that

$$\frac{p_{2t}}{p_{1t}}=\frac{p_{2t+1}}{p_{1t+1}},$$

or

$$p_{1t}=e p_{2t}, \quad \forall t\geq 0, \tag{28.9.2}$$

for some constant $e>0$.[5] This equation states that if in each period there is some household that chooses to hold positive amounts of both types of currency, the rate of return from $t$ to $t+1$ must be equal for the two types of currencies, meaning that the exchange rate must be constant over time.[6]

> **[Note 5]**　Evaluate both of the first-order conditions at equality, then divide one by the other to obtain this result.

> **[Note 6]**　As long as we restrict ourselves to nonstochastic equilibria.

We use the following definition:

**DEFINITION 5:** A *competitive equilibrium* with two valued fiat currencies is an allocation $\{c_t^o,c_t^e,G_{1t},G_{2t}\}_{t=0}^{\infty}$, nonnegative money holdings $\{m_{1t}^o,m_{1t}^e,m_{2t}^o,m_{2t}^e\}_{t=-1}^{\infty}$, a pair of finite price level sequences $\{p_{1t},p_{2t}\}_{t=0}^{\infty}$ and currency supply sequences $\{M_{1t},M_{2t}\}_{t=-1}^{\infty}$ such that (a) given the price level sequences and $(m_{1,-1}^o,m_{1,-1}^e,m_{2,-1}^o,m_{2,-1}^e)$, the allocation solves the households' problems; (b) the budget constraints of the governments are satisfied for all $t\geq 0$; and (c) $N(c_t^o+c_t^e)+G_{1t}+G_{2t}=N$, for all $t\geq 0$; and $m_{jt}^o+m_{jt}^e=M_{jt}/N$, for $j=1,2$ and all $t\geq -1$.

In the case of constant government expenditures $(G_{1t},G_{2t})=(Ng_1,Ng_2)$ for all $t\geq 0$, we guess an equilibrium allocation of the form (28.7.3), where we reinterpret $g$ to be $g=g_1+g_2$. We also guess an equilibrium with a constant real value of the “world money supply,” that is,

$$\tilde m=\frac{M_{1t}}{Np_{1t}}+\frac{M_{2t}}{Np_{2t}},$$

and a constant exchange rate, so that we impose condition (28.9.2). We let $R=p_{1t}/p_{1t+1}=p_{2t}/p_{2t+1}$ be the constant common value of the rate of return on the two currencies.

With these guesses, the sum of the two countries' budget constraints for $t\geq 1$ and the conjectured form of the equilibrium allocation imply an equation of the form (28.7.8), where now

$$\tilde m(R)=\frac{M_{1t}}{p_{1t}N}+\frac{M_{2t}}{p_{2t}N}.$$

Equation (28.7.8) can be solved for $R$ in the fashion described earlier. Once $R$ has been determined, so has the constant real value of the world currency supply, $\tilde m$. To determine the time $t$ price levels, we add the time 0 budget constraints of the two governments to get

$$\frac{M_{10}}{Np_{10}}+\frac{M_{20}}{Np_{20}}=\frac{M_{1,-1}+eM_{2,-1}}{Np_{10}}+(g_1+g_2),$$

or

$$\tilde m-g=\frac{M_{1,-1}+eM_{2,-1}}{Np_{10}}.$$

In the conjectured allocation, $\tilde m=(1-c_0)$, so this equation becomes

$$\frac{M_{1,-1}+eM_{2,-1}}{Np_{10}}=1-c_0-g, \tag{28.9.3}$$

which, given any $e>0$, has a positive solution for the initial country 1 price level. Given the solution $p_{10}$ and any $e\in(0,\infty)$, the price level sequences for the two countries are determined by the constant rate of return on currency $R$. To determine the values of the nominal currency stocks of the two countries, we use the government budget constraints (28.9.1).

Our findings are a special case of the following remarkable proposition:

**PROPOSITION (Exchange Rate Indeterminacy):** Given the initial stocks of currencies $(M_{1,-1},M_{2,-1})$ that are equally distributed among the even agents at time 0, if there is an equilibrium for one constant exchange rate $e\in(0,\infty)$, then there exists an equilibrium for any $\hat e\in(0,\infty)$ with the same consumption allocation but different currency supply sequences.

**PROOF:** Let $p_{10}$ be the country 1 price level at time zero in the equilibrium that is assumed to exist with exchange rate $e$. For the conjectured equilibrium with exchange rate $\hat e$, we guess that the corresponding price level is

$$\hat p_{10}=p_{10}\frac{M_{1,-1}+\hat e M_{2,-1}}{M_{1,-1}+eM_{2,-1}}.$$

After substituting this expression into (28.9.3), we can verify that the real value at time 0 of the initial “world money supply” is the same across equilibria. Next, we guess that the conjectured equilibrium shares the same rate of return on currency, $R$, and constant end-of-period real value of the “world money supply”, $\tilde m$, as the original equilibrium. By construction from the original equilibrium, we know that this setting of the world money supply process guarantees that the consolidated budget constraint of the two governments is satisfied in each period. To determine the values of each country's prices and nominal money supplies, we proceed as above. That is, given $\hat p_{10}$ and $\hat e$, the price level sequences for the two countries are determined by the constant rate of return on currency $R$. The evolution of the nominal money stocks of the two countries is governed by government budget constraints (28.9.1). $\blacksquare$

Versions of this proposition were stated by Kareken and Wallace (1980). See chapter 27 for a discussion of a possible way to alter assumptions to make the exchange rate determinate.

### 28.10. A model of commodity money

Consider the following “small-country” model.[7] There are now two goods, the consumption good and a durable good, silver. Silver has a gross physical rate of return of 1: storing one unit of silver this period yields one unit of silver next period. Silver is not valued domestically, but it can be exchanged abroad at a fixed price of $v$ units of the consumption good per unit of silver; $v$ is constant over time and is independent of the amount of silver imported or exported from this country. There are equal numbers $N$ of odd and even households, endowed with consumption good sequences

$$\{y_t^o\}_{t=0}^{\infty}=\{1,0,1,0,\ldots\},$$

$$\{y_t^e\}_{t=0}^{\infty}=\{0,1,0,1,\ldots\}.$$

Preferences continue to be ordered by $\sum_{t=0}^{\infty}\beta^t u(c_t^i)$ for each type of person, where $c_t$ is consumption of the consumption good.

Each even person is initially endowed with $S$ units of silver at time 0. Odd agents own no silver at $t=0$.

Households are prohibited from borrowing or lending with each other, or with foreigners. However, they can exchange silver with each other and with foreigners. At time $t$, a household of type $i$ faces the budget constraint

$$c_t^i+m_t^i v\le y_t^i+m_{t-1}^i v,$$

subject to $m_t^i\geq 0$, where $m_t^i$ is the amount of silver stored from time $t$ to time $t+1$ by agent $i$.

> **[Note 7]**　See Sargent and Wallace (1983), Sargent and Smith (1997), and Sargent and Velde (1999) for alternative models of commodity money.

![Figure 28.10.1](../images/chapter28/fig28-10-1-commodity-money-equilibrium.png)

**Figure 28.10.1:** Determination of equilibrium when $u'(vS)<\beta u'(c_0)$. For as long as it is feasible, the even agent sets $u'(c_{t+1}^e)/u'(c_t^e)=\beta$ by running down his silver holdings. This implies that $c_{t+1}^e<c_t^e$ during the run-down period. Eventually, the even agent runs out of silver, so that the tail of his allocation is $\{c_0,1-c_0,c_0,1-c_0,\ldots\}$, determined as before. The figure depicts how the spending of silver pushes the agent onto lower two-period budget sets.

#### 28.10.1. Equilibrium

**DEFINITION 6:** A *competitive equilibrium* is an allocation $\{c_t^o,c_t^e\}_{t=0}^{\infty}$ and nonnegative asset holdings $\{m_t^o,m_t^e\}_{t=-1}^{\infty}$ such that, given $(m_{-1}^o,m_{-1}^e)$, the allocation solves each agent's optimum problem.

Adding the budget constraints of the two types of agents with equality at time $t$ gives

$$c_t^o+c_t^e=1+v(S_{t-1}-S_t), \tag{28.10.1}$$

where $S_t=m_t^o+m_t^e$ is the total (per odd person) stock of silver in the country at time $t$. Equation (28.10.1) asserts that total domestic consumption at time $t$ is the sum of the country's endowment plus its imports of goods, where the latter equals its exports of silver, $v(S_{t-1}-S_t)$.

Given the opportunity to choose nonnegative asset holdings with a gross rate of return equal to 1, the equilibrium allocation to the odd agent is $\{c_t^o\}_{t=0}^{\infty}=\{c_0,1-c_0,c_0,1-c_0,\ldots\}$, where $c_0$ is the solution to equation (28.4.4). Thus, the odd agent holds $(1-c_0)$ units of silver from time 0 to time 1. He gets this silver either from even agents or from abroad.

Concerning the allocation to even agents, two types of equilibria are possible, depending on the value of $vS$ relative to the value $c_0$ that solves equation (28.4.4). If $u'(vS)\geq\beta u'(c_0)$, the equilibrium allocation to the even agent is $\{c_t^e\}_{t=0}^{\infty}=\{c_0^e,c_0,1-c_0,c_0,1-c_0,\ldots\}$, where $c_0^e=vS$. In this equilibrium, the even agent at time 0 sells all of his silver to support time 0 consumption. Net exports of silver for the country at time 0 are $S-(1-c_0)/v$, i.e., summing up the transactions of an even and an odd agent. For $t\geq 1$, the country's allocation and trade pattern is exactly as in the original model (with a stationary fiat money equilibrium).

If the solution $c_0$ to equation (28.4.4) and $vS$ are such that $u'(vS)<\beta u'(c_0)$, the equilibrium allocation to the odd agents remains the same, but the allocation to the even agents is different. The situation is depicted in Figure 28.10.1. Even agents have so much silver at time 0 that they want to carry over positive amounts of silver into time 1 and maybe beyond. As long as they are carrying over positive amounts of silver from $t-1$ to $t$, the allocation to even agents has to satisfy

$$\frac{u'(c_{t-1}^e)}{\beta u'(c_t^e)}=1, \tag{28.10.2}$$

which implies that $c_t^e<c_{t-1}^e$. Also, as long as they are carrying over positive amounts of silver, their first $T$ budget constraints can be used to deduce an intertemporal budget constraint

$$\sum_{t=0}^{T}c_t^e\leq \begin{cases} vS+(T+1)/2, & \text{if } T \text{ odd}; \\ vS+T/2, & \text{if } T \text{ even}. \end{cases} \tag{28.10.3}$$

The even agent finds the largest horizon $T$ over which he satisfies both (28.10.2) and (28.10.3) at equality with nonnegative carryover of silver for each period. This largest horizon $T$ will occur on an even date.[8] The equilibrium allocation to the even agents is determined by “gluing” this initial piece with declining consumption onto a “tail” of the allocation assigned to even agents in the original model, starting on an odd date, $\{c_t\}_{t=T+1}^{\infty}=\{c_0,1-c_0,c_0,1-c_0,\ldots\}$.[9]

> **[Note 8]**　Suppose to the contrary that the largest horizon $T$ is an odd date. That is, up until date $T$, both (28.10.2) and (28.10.3) are satisfied with nonnegative savings for each period. Now, let us examine what happens if we add one additional period and the horizon becomes $T+1$. Since that additional period is an even date, the right side of budget constraint (28.10.3) is unchanged. Therefore, condition (28.10.2) implies that the extra period induces the agent to reduce consumption in all periods $t\leq T$, in order to save for consumption in period $T+1$. Since the initial horizon $T$ satisfied (28.10.2) and (28.10.3) with nonnegative savings, it follows that so must also horizon $T+1$. Therefore, the largest horizon $T$ must occur on an even date.

> **[Note 9]**　Is the equilibrium with $u'(vS)<\beta u'(c_0)$, a stylized model of Spain in the sixteenth century? At the beginning of the sixteenth century, Spain suddenly received a large claim on silver and gold from the New World. During the century, Spain exported gold and silver to the rest of Europe to finance government and private purchases.

#### 28.10.2. Virtue of fiat money

This is a model with an exogenous price level and an endogenous stock of currency. The model can be used to express a version of Friedman's and Keynes's condemnation of commodity money systems: the equilibrium allocation can be Pareto dominated by the allocation in a fiat money equilibrium in which, in addition to the stock of silver at time 0, the even agents are endowed with $M$ units of an unbacked fiat currency. We can then show that there exists a monetary equilibrium with a constant price level $p$ satisfying (28.4.5),

$$p=\frac{M}{N(1-c_0)}.$$

In effect, the time 0 endowment of the even agents is increased by $1-c_0$ units of consumption good. Fiat money creates wealth by removing commodity money from circulation, which instead can be transformed into consumption.
