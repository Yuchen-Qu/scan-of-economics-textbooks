---
title: "Chapter 26 Two Topics in International Trade"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1133–1142"
printed_pages: "1094–1103"
transcribed: "2026-12-24"
---

### 26.3. Gradualism in trade policy

We now describe a version of Bond and Park's (2002) analysis of gradualism in bilateral agreements to liberalize international trade. Bond and Park cite examples in which a large country extracts a possibly rising sequence of transfers from a small country in exchange for a gradual lowering of tariffs in the large country. Bond and Park interpret gradualism in terms of the history-dependent policies that vary the continuation value of the large country in a way that induces it gradually to reduce its distortions from tariffs while still gaining from a move toward free trade. They interpret the transfers as trade concessions.[6]

We begin by laying out a simple general equilibrium model of trade between two countries.[7] The outcome of this theorizing will be a pair of indirect utility functions $r_L$ and $r_S$ that give the welfare of a large and small country, respectively, both as functions of a tariff $t_L$ that the large country imposes on the small country, and a transfer $e_S$ that the small country voluntarily offers to the large country.

#### 26.3.1. Closed-economy model

First, we describe a one-country model. The country consists of a fixed number of identical households. A typical household has preferences

$$u(c,\ell)=c+\ell-0.5\,\ell^2, \tag{26.3.1}$$

where $c$ and $\ell$ are consumption of a single consumption good and leisure, respectively. The household is endowed with a quantity $\bar y$ of the consumption good and one unit of time that can be used for either leisure or work,

$$1=\ell+n_1+n_2, \tag{26.3.2}$$

where $n_j$ is the labor input in the production of intermediate good $x_j$, for $j=1,2$. The two intermediate goods can be combined to produce additional units of the final consumption good. The technology is as follows:

$$x_1=n_1, \tag{26.3.3a}$$

$$x_2=\gamma n_2,\qquad \gamma\in[0,1], \tag{26.3.3b}$$

$$y=2\min\{x_1,x_2\}, \tag{26.3.3c}$$

$$c=y+\bar y, \tag{26.3.3d}$$

where consumption $c$ is the sum of production $y$ and the endowment $\bar y$.

Because of the Leontief production function for the final consumption good, a closed economy will produce the same quantity of each intermediate good. For a given production parameter $\gamma$, let $\tilde x(\gamma)$ be the identical amount of each intermediate good that would be produced per unit of labor input. That is, a fraction $\tilde x(\gamma)$ of one unit of labor input would be spent on producing $\tilde x(\gamma)$ units of intermediate good 1 and another fraction $\tilde x(\gamma)/\gamma$ of the labor input would be devoted to producing the same amount of intermediate good 2:

$$\tilde x(\gamma)+\frac{\tilde x(\gamma)}{\gamma}=1\quad\Longrightarrow\quad \tilde x(\gamma)=\frac{\gamma}{1+\gamma}. \tag{26.3.4}$$

The linear technology implies a competitively determined wage at which all output is paid out as labor compensation. The optimal choice of leisure makes the marginal utility of consumption from an extra unit of labor input equal to the marginal utility of an extra unit of leisure: $2\min\{\tilde x(\gamma),\tilde x(\gamma)\}=\frac{d}{d\ell}[\ell-0.5\ell^2]$.

Substituting for $\tilde x(\gamma)$ from (26.3.4) gives $\frac{2\gamma}{1+\gamma}=1-\ell$, which can be rearranged to become

$$\ell=\mathcal L(\gamma)=\frac{1-\gamma}{1+\gamma}. \tag{26.3.5}$$

It follows that per capita, the equilibrium quantity of each intermediate good is given by

$$x_1=x_2=\chi(\gamma)\equiv\tilde x(\gamma)[1-\mathcal L(\gamma)]=\frac{2\gamma^2}{(1+\gamma)^2}. \tag{26.3.6}$$

**Two countries under autarky**

Suppose that there are two countries named $L$ and $S$ (denoting large and small). Country $L$ consists of $N\ge 1$ identical consumers, while country $S$ consists of one household. All households have the same preferences (26.3.1), but technologies differ across countries. Specifically, country $L$ has production parameter $\gamma=1$ while country $S$ has $\gamma=\gamma_S<1$.

Under no trade or autarky, each country is a closed economy whose allocations are given by (26.3.5), (26.3.6), and (26.3.3). Evaluating these expressions, we obtain

$$\{\ell_L,n_{1L},n_{2L},c_L\}=\{0,0.5,0.5,\bar y+1\},$$

$$\{\ell_S,n_{1S},n_{2S},c_S\}=\{\mathcal L(\gamma_S),\chi(\gamma_S),\chi(\gamma_S)/\gamma_S,\bar y+2\chi(\gamma_S)\}.$$

The relative price between the two intermediate goods is 1 in country $L$ while for country $S$, intermediate good 2 trades at a price $\gamma_S^{-1}$ in terms of intermediate good 1. The difference in relative prices across countries implies gains from trade.

#### 26.3.2. A Ricardian model of two countries under free trade

Under free trade, country $L$ is large enough to meet both countries' demands for intermediate good 2 at a relative price of 1 and hence country $S$ will specialize in the production of intermediate good 1 with $n_{1S}=1$. To find the time $n_{1L}$ that a worker in country $L$ devotes to the production of intermediate good 1, note that the world demand at a relative price of 1 is equal to $0.5(N+1)$ and, after imposing market clearing, that

$$N n_{1L}+1=0.5(N+1)$$

$$n_{1L}=\frac{N-1}{2N}.$$

The free-trade allocation becomes

$$\{\ell_L,n_{1L},n_{2L},c_L\}=\{0,(N-1)/(2N),(N+1)/(2N),\bar y+1\},$$

$$\{\ell_S,n_{1S},n_{2S},c_S\}=\{0,1,0,\bar y+1\}.$$

Notice that the welfare of a household in country $L$ is the same as under autarky because we have $\ell_L=0$, $c_L=\bar y+1$. The invariance of country $L$'s allocation to opening trade is an immediate implication of the fact that the equilibrium prices under free trade are the same as those in country $L$ under autarky. Only country $S$ stands to gain from free trade.

#### 26.3.3. Trade with a tariff

Although country $L$ has nothing to gain from free trade, it can gain from trade if it is accompanied by a distortion to the terms of trade that is implemented through a tariff on country $L$'s imports. Thus, assume that country $L$ imposes a tariff of $t_L\ge 0$ on all imports into $L$. For any quantity of intermediate or final goods imported into country $L$, country $L$ collects a fraction $t_L$ of those goods by levying the tariff. A necessary condition for the existence of an equilibrium with trade is that the tariff does not exceed $(1-\gamma_S)$, because otherwise country $S$ would choose to produce intermediate good 2 rather than import it from country $L$.

Given that $t_L\le 1-\gamma_S$, we can find the equilibrium with trade as follows. From the perspective of country $S$, $(1-t_L)$ acts like the production parameter $\gamma$, i.e., it determines the cost of obtaining one unit of intermediate good 2 in terms of foregone production of intermediate good 1. Under autarky that price was $\gamma^{-1}$; with trade and a tariff $t_L$, that price becomes $(1-t_L)^{-1}$. For country $S$, we can therefore draw upon the analysis of a closed economy and just replace $\gamma$ by $1-t_L$. The allocation with trade for country $S$ becomes

$$\{\ell_S,n_{1S},n_{2S},c_S\}=\{\mathcal L(1-t_L),1-\mathcal L(1-t_L),0,\bar y+2\chi(1-t_L)\}. \tag{26.3.7}$$

In contrast to the equilibrium under autarky, country $S$ now allocates all labor input $1-\mathcal L(1-t_L)$ to the production of intermediate good 1 but retains only a quantity $\chi(1-t_L)$ of total production for its own use, and exports the rest $\chi(1-t_L)/(1-t_L)$ to country $L$. After paying tariffs, country $S$ purchases an amount $\chi(1-t_L)$ of intermediate good 2 from country $L$. Since this quantity of intermediate good 2 exactly equals the amount of intermediate good 1 retained in country $S$, production of the final consumption good given by (26.3.3c) equals $2\chi(1-t_L)$.

Country $L$ receives a quantity $\chi(1-t_L)/(1-t_L)$ of intermediate good 1 from country $S$, partly as tariff revenue $t_L\chi(1-t_L)/(1-t_L)$ and partly as payments for its exports of intermediate good 2, $\chi(1-t_L)$. In response to the inflow of intermediate good 1, an aggregate quantity of labor equal to $\chi(1-t_L)+0.5t_L\chi(1-t_L)/(1-t_L)$ is reallocated in country $L$ from the production of intermediate good 1 to the production of intermediate good 2. This allows country $L$ to meet the demand for intermediate good 2 from country $S$ and at the same time increase its own use of each intermediate good by $0.5t_L\chi(1-t_L)/(1-t_L)$. The per capita trade allocation for country $L$ becomes

$$\{\ell_L,n_{1L},n_{2L},c_L\}=\left\{0,\ 0.5-\frac{(1-0.5t_L)\chi(1-t_L)}{(1-t_L)N},\ 0.5+\frac{(1-0.5t_L)\chi(1-t_L)}{(1-t_L)N},\ \bar y+1+t_L\frac{\chi(1-t_L)}{(1-t_L)N}\right\}. \tag{26.3.8}$$

#### 26.3.4. Welfare and Nash tariff

For a given tariff $t_L\le 1-\gamma_S$, we can compute the welfare levels in a trade equilibrium. Let $u_S(t_L)$ and $u_L(t_L)$ be the indirect utility of country $S$ and country $L$, respectively, when the tariff is $t_L$. After substituting the equilibrium allocation (26.3.7) and (26.3.8) into the utility function of (26.3.1), we obtain

$$u_S(t_L)=u(c_S,\ell_S)=\bar y+2\chi(1-t_L)+\mathcal L(1-t_L)-0.5\,\mathcal L(1-t_L)^2, \tag{26.3.9}$$

$$u_L(t_L)=N u(c_L,\ell_L)=N(\bar y+1)+t_L\frac{\chi(1-t_L)}{1-t_L},$$

where we multiply the utility function of the representative agent in country $L$ by $N$ because we are aggregating over all agents in a country. We now invoke equilibrium expressions (26.3.5) and (26.3.6), and take derivatives with respect to $t_L$. As expected, the welfare of country $S$ decreases with the tariff while the welfare of country $L$ is a strictly concave function that initially increases with the tariff:

$$\frac{du_S(t_L)}{dt_L}=-\frac{4(1-t_L)}{(2-t_L)^3}<0, \tag{26.3.10a}$$

$$\frac{du_L(t_L)}{dt_L}=\frac{2(2-3t_L)}{(2-t_L)^3}\begin{cases}>0 & \text{for }t_L<2/3\\ \le 0 & \text{for }t_L\ge 2/3\end{cases} \tag{26.3.10b}$$

and

$$\frac{d^2u_L(t_L)}{dt_L^2}=-\frac{12t_L}{(2-t_L)^4}\le 0, \tag{26.3.10c}$$

where it is understood that the expressions are evaluated for $t_L\le 1-\gamma_S$.

The tariff enables country $L$ to reap some of the benefits from trade. In our model, country $L$ prefers a tariff $t_L$ that maximizes its tariff revenues.

DEFINITION: In a one-period Nash equilibrium, the government of country $L$ imposes a tariff rate that satisfies

$$t_L^N=\min\left\{\arg\max_{t_L}u_L(t_L),\,1-\gamma_S\right\}. \tag{26.3.11}$$

From expression (26.3.10b), we have $t_L^N=\min\{2/3,\,1-\gamma_S\}$.

REMARK: At the Nash tariff, country $S$ gains from trade if $2/3<1-\gamma_S$. Country $S$ gets no gains from trade if $1-\gamma_S\le 2/3$.

Measure world welfare by $u_W(t_L)\equiv u_S(t_L)+u_L(t_L)$. This measure of world welfare satisfies

$$\frac{du_W(t_L)}{dt_L}=-\frac{2t_L}{(2-t_L)^3}\le 0, \tag{26.3.12a}$$

and

$$\frac{d^2u_W(t_L)}{dt_L^2}=-\frac{4(1+t_L)}{(2-t_L)^4}<0. \tag{26.3.12b}$$

We summarize our findings:

PROPOSITION 1: World welfare $u_W(t_L)$ is strictly concave, is decreasing in $t_L\ge 0$, and is maximized by setting $t_L=0$. But $u_L(t_L)$ is strictly concave in $t_L$ and is maximized at $t_L^N>0$. Therefore, $u_L(t_L^N)>u_L(0)$.

A consequence of this proposition is that country $L$ prefers the Nash equilibrium to free trade, but country $S$ prefers free trade. To induce country $L$ to accept free trade, country $S$ will have to transfer resources to it. We now study how country $S$ can do that efficiently in an intertemporal version of the model.

#### 26.3.5. Trade concessions

To get a model in the spirit of Bond and Park (2002), we now assume that the two countries can make trade concessions that take the form of a direct transfer of the consumption good between them. We augment utility functions $u_L,u_S$ of the form (26.3.1) with these transfers to obtain the payoff functions

$$r_L(t_L,e_S)=u_L(t_L)+e_S, \tag{26.3.13a}$$

$$r_S(t_L,e_S)=u_S(t_L)-e_S, \tag{26.3.13b}$$

where $t_L\ge 0$ is a tariff on the imports of country $L$, $e_S\ge 0$ is a transfer from country $S$ to country $L$. These definitions make sense because the indirect utility functions (26.3.9) are linear in consumption of the final consumption good, so that by transferring the final consumption good, the small country transfers utility. The transfers $e_S$ are to be voluntary and must be nonnegative (i.e., the country cannot extract transfers from the large country). We have already seen that $u_L(t_L)$ is strictly concave and twice continuously differentiable with $u_L'(0)>0$ and that $u_W(t_L)\equiv u_S(t_L)+u_L(t_L)$ is strictly concave and twice continuously differentiable with $u_W'(0)=0$. We call free trade a situation in which $t_L=0$. We let $(t_L^N,e_S^N)$ be the Nash equilibrium tariff rate and transfer for a one-period, simultaneous-move game in which the two countries have payoffs (26.3.13a) and (26.3.13b). Under Proposition 1, $t_L^N>0$, $e_S^N=0$. Also, $u_L(t_L^N)>u_L(0)$ and $u_S(0)>u_S(t_L^N)$, so that country $S$ gains and country $L$ loses in moving from the Nash equilibrium to free trade with $e_S=0$.

#### 26.3.6. A repeated tariff game

We now suppose that the economy repeats itself infinitely. For $t\ge 0$, denote the pair of time $t$ actions of the two countries by $\rho_t=(t_{Lt},e_{St})$. For $t\ge 1$, denote the history of actions up to time $t-1$ as $\rho^{t-1}=[\rho_{t-1},\ldots,\rho_0]$. A policy $\sigma_S$ for country $S$ is an initial $e_{S0}$ and for $t\ge 1$ a sequence of functions expressing $e_{St}=\sigma_S(\rho^{t-1})$. A policy $\sigma_L$ for country $L$ is an initial $t_{L0}$ and for $t\ge 1$ a sequence of functions expressing $t_{Lt}=\sigma_L(\rho^{t-1})$. Let $\sigma$ denote the pair of policies $(\sigma_L,\sigma_S)$. The policy or strategy profile $\sigma$ induces time $t$ payoff $r_i(\sigma_t)$ for country $i$ at time $t$, where $\sigma_t$ is the time $t$ component of $\sigma$. We measure country $i$'s present discounted value by

$$v_i(\sigma)=\sum_{t=0}^\infty \beta^t r_i(\sigma_t) \tag{26.3.14}$$

where $\sigma$ affects $r_i$ through its effect on $c_i$. Define $\sigma|_{\rho^{t-1}}$ as the continuation of $\sigma$ starting at $t$ after history $\rho^{t-1}$. Define the continuation value of $i$ at time $t$

$$v_{it}=v_i(\sigma|_{\rho^{t-1}})=\sum_{j=0}^\infty \beta^j r_i(\sigma_j|_{\rho^{t-1}}).$$

We use the following standard definition:

DEFINITION: A subgame perfect equilibrium is a strategy profile $\sigma$ such that for all $t\ge 0$ and all histories $\rho^t$, country $L$ maximizes its continuation value starting from $t$, given $\sigma_S$, and country $S$ maximizes its continuation value starting from $t$, given $\sigma_L$.

It is easy to verify that a strategy that forever repeats the static Nash equilibrium outcome $(t_L,e_S)=(t_L^N,0)$ is a subgame perfect equilibrium.

#### 26.3.7. Time-invariant transfers

We first study circumstances under which there exists a time-invariant transfer $e_S>0$ that will induce country $L$ to move to free trade.

Let $v_i^N=\frac{u_i(t_L^N)}{1-\beta}$ be the present discounted value of country $i$ when the static Nash equilibrium is repeated forever. If both countries are to prefer free trade with a time-invariant transfer level $e_S>0$, the following two participation constraints must hold:

$$v_L\equiv\frac{u_L(0)+e_S}{1-\beta}\ge u_L(t_L^N)+e_S+\beta v_L^N \tag{26.3.15}$$

$$v_S\equiv\frac{u_S(0)-e_S}{1-\beta}\ge u_S(0)+\beta v_S^N. \tag{26.3.16}$$

The timing here articulates what it means for $L$ and $S$ to choose simultaneously: when $L$ defects from $(0,e_S)$, $L$ retains the transfer $e_S$ for that period. Symmetrically, if $S$ defects, it enjoys the zero tariff for that one period. These temporary gains provide the temptations to defect. Inequalities (26.3.15) and (26.3.16) say that countries $L$ and $S$ both get higher continuation values from remaining in free trade with the transfer $e_S$ than they get in the repeated static Nash equilibrium. Inequalities (26.3.15) and (26.3.16) invite us to study strategies that have each country respond to any departure from what it had expected the other country to do this period by forever after choosing the Nash equilibrium actions $t_L=t_L^N$ for country $L$ and $e_S=0$ for country $S$. Thus, the response to any deviation from anticipated behavior is to revert to the repeated static Nash equilibrium, itself a subgame perfect equilibrium.[8]

Inequality (26.3.15) (the participation constraint for $L$) and the definition of $v_L^N$ can be rearranged to get

$$e_S\ge\frac{u_L(t_L^N)-u_L(0)}{\beta}. \tag{26.3.17}$$

Time-invariant transfers $e_S$ that satisfy inequality (26.3.17) are sufficient to induce $L$ to abandon the Nash equilibrium and set its tariff to zero. The minimum time-invariant transfer that will induce $L$ to accept free trade is then

$$e_{S\min}=\frac{u_L(t_L^N)-u_L(0)}{\beta}. \tag{26.3.18}$$

Inequality (26.3.16) (the participation constraint for $S$) and the definition of $v_S^N$ yield

$$e_S\le\beta\bigl(u_S(0)-u_S(t_L^N)\bigr), \tag{26.3.19}$$

which restricts the time-invariant transfer that $S$ is willing to make to move to free trade by setting $t_L=0$. Evidently, the largest time-invariant transfer that $S$ is willing to pay is

$$e_{S\max}=\beta\bigl(u_S(0)-u_S(t_L^N)\bigr). \tag{26.3.20}$$

If we substitute $e_S=e_{S\min}$ into the definition of $v_L$ in (26.3.15), we find that the lowest continuation value $v_L$ for country $L$ that can be supported by a stationary transfer is

$$v_L^*=\beta^{-1}(v_L^N-u_L(0)). \tag{26.3.21}$$

If we substitute $e_S=e_{S\max}$ into the definition of $v_L$ we can conclude that the highest $v_L$ that can be sustained by a stationary transfer is

$$v_L^{**}=\frac{u_L(0)+\beta\bigl(u_S(0)-u_S(t_L^N)\bigr)}{1-\beta}. \tag{26.3.22}$$

For there to exist a time-invariant transfer $e_S$ that induces both countries to accept free trade, we require that $v_L^*<v_L^{**}$ so that $[v_L^*,v_L^{**}]$ is nonempty. For a class of world economies differing only in their discount factors, we can compute a discount factor $\beta$ that makes $v_L^*=v_L^{**}$. This is the critical value for the discount factor below which the interval $[v_L^*,v_L^{**}]$ is empty. Thus, equating the right sides of (26.3.21) and (26.3.22) and solving for $\beta$ gives the critical value

$$\beta_c\equiv\sqrt{\frac{u_L(t_L^N)-u_L(0)}{u_S(0)-u_S(t_L^N)}}. \tag{26.3.23}$$

We know that the numerator under the square root is positive and that it is less than the denominator (because $S$ gains by moving to free trade more than $L$ loses, i.e., $u_W(t_L)$ is maximized at $t_L=0$). Thus, (26.3.23) has a solution $\beta_c\in(0,1)$. For $\beta>\beta_c$, there is a nontrivial interval $[v_L^*,v_L^{**}]$. For $\beta<\beta_c$, the interval is empty.

Now consider the utility possibility frontier without the participation constraints (26.3.15), (26.3.16), namely,

$$v_S=\frac{u_W(0)}{1-\beta}-v_L. \tag{26.3.24}$$

> **[Note 6]**　Bond and Park say that in practice, the trade concessions take the form of reforms of policies in the small country about protecting intellectual property, protecting rights of foreign investors, and managing the domestic economy. They do not claim explicitly to model these features.

> **[Note 7]**　Bond and Park (2002) work in terms of a partial equilibrium model that differs in details but shares the spirit of our model.

> **[Note 8]**　In chapter 24, we study the consequences of reverting to a subgame perfect equilibrium that gives worse payoffs to both $S$ and $L$ and how the worst subgame perfect equilibrium payoffs and strategies can be constructed.
