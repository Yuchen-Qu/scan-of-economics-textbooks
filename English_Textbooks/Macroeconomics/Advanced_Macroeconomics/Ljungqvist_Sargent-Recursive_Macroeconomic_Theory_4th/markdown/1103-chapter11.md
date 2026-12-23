---
title: "Chapter 11 Fiscal Policies in a Growth Model"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "475-485"
printed_pages: "436-446"
transcribed: "2026-12-23"
---

These equations teach us that the foreseen increase in $\tau_n$ sparks a substantial rearrangement in how the household distributes its work over time. The effect of the permanent increase in $\tau_n$ at $t = 10$ is to reduce the after-tax wage from $t = 10$ onward, though initially the real wage falls by less than the decrease in $(1-\tau_n)$ because of the increase in the capital labor ratio induced by the drastic fall in $n$ at $t = 10$. Eventually, as the pre-tax real wage $w$ returns to its initial value, the real wage falls by the entire amount of the decrease in $(1-\tau_n)$. The decrease in the after-tax wage after $t = 10$ makes it relatively more attractive to work before $t = 10$. As a consequence, $n_t$ rises above its initial steady state value before $t = 10$. The household uses the extra income to purchase enough capital to keep the capital-labor ratio and consumption equal to their respective initial steady state values for the first nine periods. This force increases $n_t$ in the periods before $t = 10$. The effect of the build up of capital in the periods before $t = 0$ is to attenuate the decrease in the after tax wage that occurs at $t = 10$ because the equilibrium marginal product of labor has been raised higher than it would have been if capital had remained at its initial steady state value. From $t = 10$ onward, the capital stock is drawn down and the marginal product of labor falls, making the pre-tax real wage eventually return to its value in the initial steady state. Mertens and Ravn (2011) use these effects to offer an interpretation of contractionary contributions that the Reagan tax cuts made to the U.S. recession of the early 1980s.

### 11.13. A two-country model

This section describes a two country version of the basic model of this chapter. The model has a structure similar to ones used in the international real business cycle literature (e.g., Backus, Kehoe, and Kydland (1992)) and is in the spirit of an analysis of distorting taxes by Mendoza and Tesar (1998), though our presentation differs from theirs. We paste two countries together and allow them freely to trade goods, claims on future goods, but not labor. We shall have to be careful in how we specify taxation of earnings by non residents. There are now two countries like the one in previous sections. Objects for the first country are denoted without asterisks, while those for the second country bear asterisks. There is international trade in goods, capital, and debt, but not in labor.

We assume that leisure generates utility in neither country. Preferences over consumption streams in the two countries are ordered by $\sum_{t=0}^{\infty}\beta^t u(c_t)$ and $\sum_{t=0}^{\infty}\beta^t u(c_t^*)$, respectively, where $u(c) = \frac{c^{1-\gamma}}{1-\gamma}$ with $\gamma > 0$. Feasibility for the world economy is

$$(c_t+c_t^*) + (g_t+g_t^*) + \left(k_{t+1}-(1-\delta)k_t\right) + \left(k_{t+1}^*-(1-\delta)k_t^*\right) = f(k_t) + f(k_t^*) \tag{11.13.1}$$

where $f(k) = Ak^{\alpha}$ with $\alpha \in (0,1)$.

A consumer in country one can hold capital in either country, but pays taxes on rentals from foreign holdings of capital at the rate set by the foreign country. At time 0, residents in both countries can purchase consumption at date $t$ at a common Arrow-Debreu price $q_t$. Let $\tilde{k}_t$ be capital in country 2 held by a representative consumer of country 1. Temporarily, in this paragraph only, let $k_t$ denote the amount of domestic capital owned by the domestic consumer. (In all other paragraphs of our exposition of the two-country model, $k_t$ denotes the amount of capital in country 1.) Let $B_t^f$ be the amount of time $t$ goods that the representative domestic consumer raises by issuing a one-period IOU to the representative foreign consumer; so $B_t^f > 0$ indicates that the domestic consumer is borrowing from abroad at $t$ and $B_t^f < 0$ indicates that the domestic consumer is lending abroad at $t$. For $t \geq 1$ let $R_{t-1,t}$ be the gross return on a one-period loan from period $t-1$ to period $t$. Define $R_{-1,0} \equiv 1$ and let the domestic consumer's initial debt to the foreign consumer be $R_{-1,0}B_{-1}^f$. We assume that returns on loans are not taxed by either country. The budget constraint of a country 1 consumer is

$$\begin{aligned}&\sum_{t=0}^{\infty}q_t\left(c_t + \left(k_{t+1}-(1-\delta)k_t\right) + \left(\tilde{k}_{t+1}-(1-\delta)\tilde{k}_t\right) + R_{t-1,t}B_{t-1}^f\right) \\ &\quad \leq \sum_{t=0}^{\infty}q_t\left(\left(\eta_t-\tau_{kt}(\eta_t-\delta)\right)k_t + \left(\eta_t^*-\tau_{kt}^*(\eta_t^*-\delta)\right)\tilde{k}_t + (1-\tau_{nt})w_t n_t - \tau_{ht} + B_t^f\right).\end{aligned} \tag{11.13.2}$$

A no-arbitrage condition for $k_0$ and $\tilde{k}_0$ is

$$(1-\tau_{k0})\eta_0 + \delta\tau_{k0} = (1-\tau_{k0}^*)\eta_0^* + \delta\tau_{k0}^*.$$

No-arbitrage conditions for $k_t$ and $\tilde{k}_t$ for $t \geq 1$ imply

$$\begin{aligned}q_{t-1} &= \left[(1-\tau_{kt})(\eta_t-\delta)+1\right]q_t \\ q_{t-1} &= \left[(1-\tau_{kt}^*)(\eta_t^*-\delta)+1\right]q_t,\end{aligned} \tag{11.13.3}$$

which together imply that after-tax rental rates on capital are equalized across the two countries:

$$(1-\tau_{kt}^*)(\eta_t^*-\delta) = (1-\tau_{kt})(\eta_t-\delta). \tag{11.13.4}$$

No arbitrage conditions for $B_t^f$ for $t \geq 0$ are $q_t = q_{t+1}R_{t,t+1}$, which implies that

$$q_{t-1} = q_t R_{t-1,t} \tag{11.13.5}$$

for $t \geq 1$.

Since domestic capital, foreign capital, and consumption loans bear the same rates of return by virtue of (11.13.4) and (11.13.5), portfolios are indeterminate. We are free to set holdings of foreign capital equal to zero in each country if we allow $B_t^f$ to be nonzero. Adopting this way of resolving portfolio indeterminacy is convenient because it economizes on the number of initial conditions we have to specify. Therefore, we set holdings of foreign capital equal to zero in both countries but allow international lending. Then given an initial level $B_{-1}^f$ of debt from the domestic country to the foreign country $*$, and where $R_{t-1,t} = \frac{q_{t-1}}{q_t}$, international debt dynamics satisfy

$$B_t^f = R_{t-1,t}B_{t-1}^f + c_t + \left(k_{t+1}-(1-\delta)k_t\right) + g_t - f(k_t) \tag{11.13.6}$$

and

$$c_t^* + \left(k_{t+1}^*-(1-\delta)k_t^*\right) + g_t^* - R_{t-1,t}B_{t-1}^f = f(k_t^*) - B_t^f. \tag{11.13.7}$$

Firms' first-order conditions in the two countries are:

$$\begin{aligned}\eta_t &= f'(k_t), \quad w_t = f(k_t) - k_t f'(k_t) \\ \eta_t^* &= f'(k_t^*), \quad w_t^* = f(k_t^*) - k_t^* f'(k_t^*).\end{aligned} \tag{11.13.8}$$

International trade in goods establishes

$$\frac{q_t}{\beta^t} = \frac{u'(c_t)}{1+\tau_{ct}} = \mu^*\frac{u'(c_t^*)}{1+\tau_{ct}^*}, \tag{11.13.9}$$

where $\mu^*$ is a nonnegative number that is a function of the Lagrange multiplier on the budget constraint for a consumer in country $*$ and where we have normalized the Lagrange multiplier on the budget constraint of the domestic country to set the corresponding $\mu$ for the domestic country to unity. Equilibrium requires that the following two national Euler equations be satisfied for $t \geq 0$:

$$u'(c_t) = \beta u'(c_{t+1})\left[(1-\tau_{kt+1})(f'(k_{t+1})-\delta)+1\right]\left[\frac{1+\tau_{ct+1}}{1+\tau_{ct}}\right] \tag{11.13.10}$$

$$u'(c_t^*) = \beta u'(c_{t+1}^*)\left[(1-\tau_{kt+1}^*)(f'(k_{t+1}^*)-\delta)+1\right]\left[\frac{1+\tau_{ct+1}^*}{1+\tau_{ct}^*}\right] \tag{11.13.11}$$

Given that equation (11.13.9) holds for all $t \geq 0$, either equation (11.13.10) or equation (11.13.11) is redundant.

#### 11.13.1. Initial conditions

As initial conditions, we take the pre-international-trade allocation of capital across countries $(\check{k}_0, \check{k}_0^*)$ and an initial level $B_{-1}^f = 0$ of international debt owed by the unstarred (domestic) country to the starred (foreign) country.

#### 11.13.2. Equilibrium steady state values

The following two equations determine steady values for $k$ and $k^*$.

$$f'(\bar{k}) = \delta + \frac{\rho}{1-\tau_k} \tag{11.13.12}$$

$$f'(\bar{k}^*) = \delta + \frac{\rho}{1-\tau_k^*} \tag{11.13.13}$$

Given the steady state capital-labor ratios $\bar{k}$ and $\bar{k}^*$, the following two equations determine steady state values of domestic and foreign consumption $\bar{c}$ and $\bar{c}^*$ as functions of a steady state value $\bar{B}^f$ of debt from the domestic country to country $*$:

$$(\bar{c}+\bar{c}^*) = f(\bar{k}) + f(\bar{k}^*) - \delta(\bar{k}+\bar{k}^*) - (\bar{g}+\bar{g}^*) \tag{11.13.14}$$

$$\bar{c} = f(\bar{k}) - \delta\bar{k} - \bar{g} - \rho\bar{B}^f \tag{11.13.15}$$

Equation (11.13.14) expresses feasibility at a steady state while (11.13.15) expresses trade balance, including interest payments, at a steady state.

#### 11.13.3. Initial equilibrium values

Trade in physical capital and time 0 debt takes place before production and trade in other goods occurs at time 0. We shall always initialize international debt at zero: $B_{-1}^f = 0$, a condition that we use to express that international trade in capital begins at time 0. Given an initial total world-wide capital stock $\check{k}_0 + \check{k}_0^*$, initial values of $k_0$ and $k_0^*$ satisfy

$$k_0 + k_0^* = \check{k}_0 + \check{k}_0^* \tag{11.13.16}$$

$$(1-\tau_{k0})f'(k_0) + \delta\tau_{k0} = (1-\tau_{k0}^*)f'(k_0^*) + \delta\tau_{k0}^*. \tag{11.13.17}$$

The price of a unit of capital in either country at time 0 is

$$p_{k0} = \left[(1-\tau_{k0})f'(k_0) + (1-\delta) + \delta\tau_{k0}\right]. \tag{11.13.18}$$

It follows that

$$B_{k0} = p_{k0}\left[k_0 - \check{k}_0\right], \tag{11.13.19}$$

which says that the domestic country finances imports of physical capital from abroad by borrowing from the foreign country $*$.

#### 11.13.4. Shooting algorithm

To apply a shooting algorithm, we would search for pairs $c_0, \mu^*$ that yield a pair $(k_0, k_0^*)$ and paths $\{c_t, c_t^*, k_t, k_t^*, B_t^f\}_{t=0}^{T}$ that solve equations (11.13.16), (11.13.17), (11.13.18), (11.13.19), (11.13.6), (11.13.9), and (11.13.18). The shooting algorithm ‘aims’ for $(k, k^*)$ that satisfy the steady-state equations (11.13.12), (11.13.13).

#### 11.13.5. Transition exercises

In the one-country exercises earlier in this chapter, announcements of new policies always occurred at time 0. In the two-country exercises to follow, we assume that announcements of new paths of tax rates and/or expenditures or trade regimes all occur at time 1. We do this to show some dramatic jumps in particular variables that occur at time 1 in response to announcements about changes that will occur at time 10 and later. Showing variables at times 0 and 1 helps display some of the outcomes on which we shall focus here. The production function is $f(k) = Ak^{\alpha}$. Parameter values are $\beta = .95, \gamma = 2, \delta = .2, \alpha = .33, A = 1$; $g$ is initially $.2$ in both countries and all distorting taxes are initially 0.

We describe outcomes from three exercises that illustrate two economic forces. The first force is consumers' desire to smooth consumption over time, expressed through households' consumption Euler equations. The second force is that equilibrium outcomes must offer no opportunities for arbitrage, expressed through equations that equate rates of returns on bonds and capital.

In the first two experiments, all taxes are lump sum in both countries. In the third experiment we activate a tax on capital in the domestic but not the foreign country. In all experiments, we allow lump sum taxes in both countries to adjust to satisfy government budget constraints in both countries.

##### 11.13.5.1. Opening International Flows

In our first example, we study the transition dynamics for two countries when in period one newly produced output and stocks of capital, but not labor, suddenly become internationally mobile. The two economies are initially identical in all aspects except for one: we start the domestic economy at its autarkic steady state, while we start the foreign economy at an initial capital stock below its autarkic steady state. Because there are no distorting taxes on returns to physical capital, capital stocks in both economies converge to the same level.

In this experiment the domestic country is at its steady state capital stock while the poorer foreign country has a capital stock that is .5 less. This means that initially, before trade is opened at $t = 1$, the marginal product of capital in the foreign country exceeded the marginal product capital in the domestic country, that the foreign interest rate $R_{0,1}^*$ exceeded the domestic rate $R_{0,1}$, and that consequently the foreign consumption growth rate exceeded the domestic consumption growth rate. The disparity of interest rates before trade is opened is a force for physical capital to flow from the domestic country to the foreign country once when trade is opened at $t = 1$. Figure 11.13.2 presents the transitional dynamics. When countries become open to trade in goods and capital in period one, there occurs an immediate reallocation of capital from the capital-rich domestic country to the capital-poor foreign country. This transfer of capital has to take place because if it didn't, capital in different countries would yield different returns, providing consumers in both countries with arbitrage opportunities. Those cannot occur in equilibrium.

![Figure 11.13.1](../images/chapter11/fig11-13-1-opening-trade.png)

*Figure 11.13.1: Response to unforeseen opening of trade at time 1. From left to right, top to bottom: $k, c, \bar{R}, \eta, x$, and $B^f$. The solid line is the domestic country, the dashed line is the foreign country and the dashed dotted line is the original steady state.*

Before international trade had opened, rental rates on capital and interest rates differed across country because marginal products of capital differed and consumption growth rates differed. When trade opens at time 1 and capital is reallocated across countries to equalize returns, the interest rate in the domestic country jumps at time one. Because $\gamma = 2$, this means that consumption $c$ in the domestic country must fall. The opposite is true for the foreign economy. Notice also that figure 11.13.2 shows an investment spike abroad while there is a large decline in investment in the domestic economy. This occurs because capital is reallocated from the domestic country to the foreign one. This transfer is feasible because investment in capital is reversible. The foreign country finances this import of physical capital by borrowing from the domestic country, so $-B^f$ increases. Foreign debt $-B^f$ continues to increase as both economies converge smoothly towards a steady-state with a positive level of $-\bar{B}^f$. Ultimately, these differences account for differences in steady-state consumption by $2\rho B^f$.

Opening trade in goods and capital at time 1 benefits consumers in both economies. By opening up to capital flows, the foreign country achieves convergence to a steady-state consumption level at an accelerated rate. This steady-state consumption rate is lower than what it would be had the economy remained closed, but this reduction in long-run consumption is more than compensated by the rapid increase in consumption and output in the short-run. In contrast, domestic consumption falls in the short-run as trade allows domestic consumers to accumulate foreign assets that support greater steady-state consumption.

This experiment shows the importance of studying transitional dynamics for welfare analysis. In this example, focusing only on steady-state consumption would lead to the false conclusion that opening markets are detrimental for poorer economies.

##### 11.13.5.2. Foreseen Increase in g

Figure 11.13.2 presents transition dynamics after an increase in $g$ in the domestic economy from $.2$ to $.4$ that is announced ten periods in advance. We start both economies from a steady-state with $B_0^f = 0$. When the new $g$ path is announced at time 1, consumption smoothing motives induce domestic households to increase their savings in response to the adverse shock to domestic private wealth that is caused at time 1 by the foreseen increase in domestic government purchases $g$. Domestic households plan to use those savings to dampen the impact on consumption in periods after $g$ will have increased ten periods ahead. Households save partly by accumulating more domestic capital in the short-run, their only source of assets in the closed economy version of this experiment. In an open economy, they have other ways to save, namely, by lending abroad. The no-arbitrage conditions connect adjustments of both types of saving: the increase in savings by domestic households will reduce the equilibrium return on bonds and capital in the foreign economy to prevent arbitrage opportunities. Confronting the revised interest rate path that now begins with lower interest rates, foreign households increase their rates of consumption and investment in physical capital. These increases in foreign absorbtion are funded by increases in foreign consumers' external debt. After the announcement of the increase in $g$, the paths for consumption (and capital) in both countries follow the same patterns because no-arbitrage conditions equate the ratios of their marginal utilities of consumption. Both countries continue to accumulate capital until the increase in $g$ occurs. After that, domestic households begin consuming some of their capital. Again by no-arbitrage conditions, when $g$ actually increases both countries reduce their investment rates. The domestic economy, in turn, starts running current-account deficits partially to fund the increase in $g$. This means that foreign households begin repaying part of their external debt by reducing their capital stock. Although not plotted in figure 11.13.2, there is a sharp reduction in gross investment $x$ in both countries when the increase in $g$ occurs. After $t = 10$, all variable converge smoothly towards a new steady state where the domestic economy persists with positive asset holdings $-\bar{B}^f$. Ultimately, this explains why the foreign country ends with lower steady state consumption than in the initial steady state. In the new steady state, minus the sum of the decreases of consumption rates across the two countries equals the increase in steady state government expenditures in the domestic country.[28]

> **[Note 28]**　Despite the decrease in its steady state consumption, we have calculated that $\sum_{t=0}^{\infty}\beta^t u(c_t^*)$ is higher in the new equilibrium than in the old.

![Figure 11.13.2](../images/chapter11/fig11-13-2-foreseen-g-open-economy.png)

*Figure 11.13.2: Response to increase in $g$ at time 10 foreseen at time 1. From left to right, top to bottom: $k, c, \bar{R}, x, g, B^f$. The dashed-dotted line is the original steady state in the domestic country. The dashed line denotes the foreign country.*

The experiment teaches valuable economic lessons. First, it shows how the consequences of the foreseen increase in $g$ will be distributed across time and households. Second, it tells how this distribution takes place: through time by accumulating or reducing the capital stock, and across households in different countries by running current-account deficits and surpluses.

![Figure 11.13.3](../images/chapter11/fig11-13-3-foreseen-tau-k.png)

*Figure 11.13.3: Response to once-and-for-all increase in $\tau_k$ at $t=10$ foreseen at time $t=1$. From left to right, top to bottom: $k, c, \bar{R}, \eta, \tau_k$ and $\tau_k^*$, and $B^f$. Domestic country (solid line), foreign country (dotted line) and steady-state values (dot-line).*

##### 11.13.5.3. Foreseen increase in $\tau_k$

We now explore the impact of an increase in capital taxation in the domestic economy 10 periods after its announcement at $t = 1$. Figure 11.13.3 shows equilibrium outcomes. When the increase in $\tau_k$ is announced, domestic households become aware that the domestic capital stock will eventually decline to increase gross returns to equalize after-tax returns across countries despite a higher domestic tax rate on returns from capital. Domestic households will reduce their capital stock by increasing their rate of consumption. The consequent higher equilibrium world interest rates then also induces foreign households to increase consumption. Prior to the increase in $\tau_k$, the domestic country runs a current account deficit. When $\tau_k$ is eventually increased, capital is rapidly reallocated across borders to preclude arbitrage opportunities, leading to a lower interest rate on bonds. The fall in the return on bonds occurs because the capital returns tax $\tau_k$ in the domestic country will reduce the after-tax return on capital, and because the foreign economy has a higher capital stock. Foreign households fund this large purchase of capital with a sharp increase in external debt, to be interpreted as a current account deficit. After $\tau_k$ has increased, the economies smoothly converge to a new steady state that features lower consumption rates in both countries and where the differences in the capital stock equate after-tax returns. It is useful to note that steady-state consumption in the foreign economy is higher than in the domestic country despite its perpetually having positive liabilities. This occurs because foreign output is larger because the capital stock held abroad is also larger.

This example shows how, via the no-arbitrage conditions, both countries share the impact of the shock and how fluctuations in capital stocks smooth over time the adjustments in consumption in both countries.
