---
title: "Chapter 11 Fiscal Policies in a Growth Model"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "486-509"
printed_pages: "447-470"
transcribed: "2026-12-23"
---

### 11.14. Concluding remarks

In chapter 12 we shall describe a stochastic version of the basic growth model and alternative ways of representing its competitive equilibrium.[29] Stochastic and nonstochastic versions of the growth model are widely used throughout aggregative economics to study a range of policy questions. Brock and Mirman (1972), Kydland and Prescott (1982), and many others have used a stochastic version of the model to approximate features of the business cycle. In much of the earlier literature on real business cycle models, the phrase “features of the business cycle” has meant “particular moments of some aggregate time series that have been filtered in a particular way to remove trends.” Lucas (1990) uses a nonstochastic model like the one in this chapter to prepare rough quantitative estimates of the eventual consequences of lowering taxes on capital and raising those on consumption or labor. Prescott (2002) uses a version of the model in this chapter with leisure in the utility function together with some illustrative (high) labor supply elasticities to construct the argument that in the last two decades, Europe's economic activity has been depressed relative to that of the United States because Europe has taxed labor more highly that the United States. Ingram, Kocherlakota, and Savin (1994) and Hall (1997) use actual data to construct the errors in the Euler equations associated with stochastic versions of the basic growth model and interpret them not as computational errors, as in the procedure recommended in section 11.10.7, but as measures of additional shocks that have to be added to the basic model to make it fit the data. In the basic stochastic growth model described in chapter 12, the technology shock is the only shock, but it cannot by itself account for the discrepancies that emerge in fitting all of the model's Euler equations to the data. A message of Ingram, Kocherlakota, and Savin (1994) and Hall (1997) is that more shocks are required to account for the data. Wen (1998) and Otrok (2001) build growth models with more shocks and additional sources of dynamics, fit them to U.S. time series using likelihood function-based methods, and discuss the additional shocks and sources of data that are required to match the data. See Christiano, Eichenbaum, and Evans (2003) and Christiano, Motto, and Rostagno (2003) for papers that add a number of additional shocks and measure their importance.

> **[Note 29]**　It will be of particular interest to learn how to achieve a recursive representation of an equilibrium by finding an appropriate formulation of a state vector in terms of which to cast an equilibrium. Because there are endogenous state variables in the growth model, we shall have to extend the method used in chapter 8.

Greenwood, Hercowitz, and Krusell (1997) introduced what seems to be an important additional shock in the form of a technology shock that impinges directly on the relative price of investment goods. Jonas Fisher (2006) develops econometric evidence attesting to the importance of this shock in accounting for aggregate fluctuations. Davig, Leeper, and Walker (2012) use stochastic versions of the types of models discussed in this chapter to study issues of intertemporal fiscal balance.

Schmitt-Grohe and Uribe (2004b) and Kim and Kim (2003) warn that the linear and log linear approximations described in this chapter can be treacherous when they are used to compare the welfare under alternative policies of economies, like the ones described in this chapter, in which distortions prevent equilibrium allocations from being optimal ones. They describe ways of attaining locally more accurate welfare comparisons by constructing higher order approximations to decision rules and welfare functions.

### A. Log linear approximations

Following Christiano (1990), a widespread practice is to obtain log linear rather than linear approximations. Here is how this would be done for the model of this chapter.

Let $\log k_t = \tilde{k}_t$ so that $k_t = \exp \tilde{k}_t$; similarly, let $\log g_t = \tilde{g}_t$. Represent $z_t$ as $z_t = [\exp(\tilde{g}_t) \ \tau_{kt} \ \tau_{ct}]'$ (note that only $g_t$ has been replaced by it's log here). Then proceed as follows to get a log linear approximation.

**1.**　Compute the steady state as before. Set the government policy $z_t = \bar{z}$, a constant level. Solve $H(\exp(\tilde{k}_\infty), \exp(\tilde{k}_\infty), \exp(\tilde{k}_\infty), \bar{z}, \bar{z}) = 0$ for a steady state $\tilde{k}_\infty$. (Of course, this will give the same steady state for the original unlogged variables as we got earlier.)

**2.**　Take first-order Taylor series approximation around $(\tilde{k}_\infty, \bar{z})$:

$$\begin{aligned}&H_{\tilde{k}_t}(\tilde{k}_t-\tilde{k}_\infty)+H_{\tilde{k}_{t+1}}(\tilde{k}_{t+1}-\tilde{k}_\infty)+H_{\tilde{k}_{t+2}}(\tilde{k}_{t+2}-\tilde{k}_\infty) \\ &\quad + H_{z_t}(z_t-\bar{z})+H_{z_{t+1}}(z_{t+1}-\bar{z}) = 0.\end{aligned} \tag{11.A.1}$$

(But please remember here that the first component of $z_t$ is now $\tilde{g}_t$.)

**3.**　Write the resulting system as

$$\phi_0\tilde{k}_{t+2}+\phi_1\tilde{k}_{t+1}+\phi_2\tilde{k}_t = A_0+A_1z_t+A_2z_{t+1} \tag{11.A.2}$$

or

$$\phi(L)\tilde{k}_{t+2} = A_0+A_1z_t+A_2z_{t+1} \tag{11.A.3}$$

where $L$ is the lag operator (also called the backward shift operator). Solve the linear difference equation (11.A.3) exactly as before, but for the sequence $\{\tilde{k}_{t+1}\}$.

**4.**　Compute $k_t = \exp(\tilde{k}_t)$, and also remember to exponentiate $\tilde{g}_t$, then use equations (11.6.8) to compute the associated prices and quantities. Compute the Euler equation errors as before.

### Exercises

#### Exercise 11.1 Tax reform: I

Consider the following economy populated by a government and a representative household. There is no uncertainty, and the economy and the representative household and government within it live forever. The government consumes a constant amount $g_t = g > 0, t \geq 0$. The government also sets sequences for two types of taxes, $\{\tau_{ct}, \tau_{ht}\}_{t=0}^{\infty}$. Here $\tau_{ct}, \tau_{ht}$ are, respectively, a possibly time-varying flat-rate tax on consumption and a time-varying lump-sum or “head” tax. The preferences of the household are ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t),$$

where $\beta \in (0,1)$ and $u(\cdot)$ is strictly concave, increasing, and twice continuously differentiable. The representative household is endowed wtih one unit of labor each period and does not value leisure. The feasibility condition in the economy is

$$g_t+c_t+k_{t+1} \leq f(k_t)+(1-\delta)k_t$$

where $k_t$ is the stock of capital owned by the household at the beginning of time $t$ and $\delta \in (0,1)$ is a depreciation rate. At time 0, there are complete markets for dated commodities. The household faces the budget constraint:

$$\sum_{t=0}^{\infty}\left\{q_t\left[(1+\tau_{ct})c_t+k_{t+1}-(1-\delta)k_t\right]\right\} \leq \sum_{t=0}^{\infty}q_t\left\{\eta_t k_t+w_t-\tau_{ht}\right\}$$

where we assume that the household inelastically supplies one unit of labor, and $q_t$ is the price of date $t$ consumption goods measured in the numeraire at time 0, $\eta_t$ is the rental rate of date $t$ capital measured in consumption goods at time $t$, and $w_t$ is the wage rate of date $t$ labor measured in consumption goods at time $t$. Capital is neither taxed nor subsidized.

A production firm rents labor and capital. The production function is $f(k)n$, where $f' > 0, f'' < 0$. The value of the firm is

$$\sum_{t=0}^{\infty}q_t\left[f(k_t)n_t-w_t n_t-\eta_t k_t n_t\right],$$

where $k_t$ is the firm's capital-labor ratio and $n_t$ is the amount of labor it hires.

The government sets $g_t$ exogenously and must set $\tau_{ct}, \tau_{ht}$ to satisfy the budget constraint:

$$(1)\quad \sum_{t=0}^{\infty}q_t(\tau_{ct}c_t+\tau_{ht}) = \sum_{t=0}^{\infty}q_t g_t.$$

**a.**　Define a competitive equilibrium.

**b.**　Suppose that historically the government had unlimited access to lump-sum taxes and availed itself of them. Thus, for a long time the economy had $g_t = g > 0, \tau_{ct} = 0$. Suppose that this situation had been expected to go on forever. Tell how to find the steady-state capital-labor ratio for this economy.

**c.**　In the economy depicted in b, prove that the timing of lump-sum taxes is irrelevant.

**d.**　Let $\bar{k}_0$ be the steady value of $k_t$ that you found in part b. Let this be the initial value of capital at time $t = 0$ and consider the following experiment. Suddenly and unexpectedly, a court decision rules that lump-sum taxes are illegal and that starting at time $t = 0$, the government must finance expenditures using the consumption tax $\tau_{ct}$. The value of $g_t$ remains constant at $g$. Policy advisor number 1 proposes the following tax policy: find a constant consumption tax that satisfies the budget constraint (1), and impose it from time 0 onward. Please compute the new steady-state value of $k_t$ under this policy. Also, get as far as you can in analyzing the transition path from the old steady state to the new one.

**e.**　Policy advisor number 2 proposes the following alternative policy. Instead of imposing the increase in $\tau_{ct}$ suddenly, he proposes to ease the pain by postponing the increase for 10 years. Thus, he/she proposes to set $\tau_{ct} = 0$ for $t = 0, \ldots, 9$, then to set $\tau_{ct} = \tau_c$ for $t \geq 10$. Please compute the steady-state level of capital associated with this policy. Can you say anything about the transition path to the new steady-state $k_t$ under this policy?

**f.**　Which policy is better, the one recommended in d or the one in e?

#### Exercise 11.2 Tax reform: II

Consider the following economy populated by a government and a representative household. There is no uncertainty, and the economy and the representative household and government within it last forever. The government consumes a constant amount $g_t = g > 0, t \geq 0$. The government also sets sequences of two types of taxes, $\{\tau_{ct}, \tau_{kt}\}_{t=0}^{\infty}$. Here $\tau_{ct}, \tau_{kt}$ are, respectively, a possibly time-varying flat-rate tax on consumption and a time-varying flat-rate tax on earnings from capital. The preferences of the household are ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t),$$

where $\beta \in (0,1)$ and $u(\cdot)$ is strictly concave, increasing, and twice continuously differentiable. The household is endowed with one unit of labor each period and does not value leisure. The feasibility condition in the economy is

$$g_t+c_t+k_{t+1} \leq f(k_t)+(1-\delta)k_t$$

where $k_t$ is the stock of capital owned by the household at the beginning of time $t$ and $\delta \in (0,1)$ is a depreciation rate. At time 0, there are complete markets for commodities at all dates. The household faces the budget constraint:

$$\sum_{t=0}^{\infty}\left\{q_t\left[(1+\tau_{ct})c_t+k_{t+1}-(1-\delta)k_t\right]\right\} \leq \sum_{t=0}^{\infty}q_t\left\{\eta_t k_t-\tau_{kt}(\eta_t-\delta)k_t+w_t\right\}$$

where we assume that the household inelastically supplies one unit of labor, and $q_t$ is the price of date $t$ consumption goods in units of the numeraire at time 0, $\eta_t$ is the rental rate of date $t$ capital in units of time $t$ goods, and $w_t$ is the wage rate of date $t$ labor in units of time $t$ goods.

A production firm rents labor and capital. The value of the firm is

$$\sum_{t=0}^{\infty}q_t\left[f(k_t)n_t-w_t n_t-\eta_t k_t n_t\right],$$

where here $k_t$ is the firm's capital-labor ratio and $n_t$ is the amount of labor it hires.

The government sets $\{g_t\}$ exogenously and must set the sequences $\{\tau_{ct}, \tau_{kt}\}$ to satisfy the budget constraint:

$$(1)\quad \sum_{t=0}^{\infty}q_t\left[\tau_{ct}c_t+\tau_{kt}(\eta_t-\delta)k_t\right] = \sum_{t=0}^{\infty}q_t g_t.$$

**a.**　Define a competitive equilibrium.

**b.**　Assume an initial situation in which from time $t \geq 0$ onward, the government finances a constant stream of expenditures $g_t = g$ entirely by levying a constant tax rate $\tau_k$ on capital and a zero consumption tax. Tell how to find steady-state levels of capital, consumption, and the rate of return on capital.

**c.**　Let $\bar{k}_0$ be the steady value of $k_t$ that you found in part b. Let this be the initial value of capital at time $t = 0$ and consider the following experiment. Suddenly and unexpectedly, a new party comes into power that repeals the tax on capital, sets $\tau_k = 0$ forever, and finances the same constant level of $g$ with a flat-rate tax on consumption. Tell what happens to the new steady-state values of capital, consumption, and the return on capital.

**d.**　Someone recommends comparing the two alternative policies of (1) relying completely on the taxation of capital as in the initial equilibrium and (2) relying completely on the consumption tax, as in our second equilibrium, by comparing the discounted utilities of consumption in steady state, i.e., by comparing $\frac{1}{1-\beta}u(c)$ in the two equilibria, where $c$ is the steady-state value of consumption. Is this a good way to measure the costs or gains of one policy vis-a-vis the other?

#### Exercise 11.3 Anticipated productivity shift

An infinitely lived representative household has preferences over a stream of consumption of a single good that are ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t), \quad \beta \in (0,1)$$

where $u$ is a strictly concave, twice continuously differentiable, one-period utility function, $\beta$ is a discount factor, and $c_t$ is time $t$ consumption. The technology is:

$$c_t+x_t \leq f(k_t)n_t$$
$$k_{t+1} = (1-\delta)k_t+\psi_t x_t$$

where for $t \geq 1$

$$\psi_t = \begin{cases}1 & \text{for } t < 4 \\ 2 & \text{for } t \geq 4.\end{cases}$$

Here $f(k_t)n_t$ is output, where $f > 0, f' > 0, f'' < 0$, $k_t$ is capital per unit of labor input, and $n_t$ is labor input. The household supplies one unit of labor inelastically. The initial capital stock $k_0$ is given and is owned by the representative household. In particular, assume that $k_0$ is at the optimal steady value for $k$ presuming that $\psi_t$ had been equal to 1 forever. There is no uncertainty. There is no government.

**a.**　Formulate the planning problem for this economy in the space of sequences and form the pertinent Lagrangian. Find a formula for the optimal steady-state level of capital. How does a permanent increase in $\psi$ affect the steady values of $k, c$, and $x$?

**b.**　Formulate the planning problem for this economy recursively (i.e., compose a Bellman equation for the planner). Be careful to give a complete description of the state vector and its law of motion. (“Finding the state is an art.”)

**c.**　Formulate an (Arrow-Debreu) competitive equilibrium with time 0 trades, assuming the following decentralization. Let the household own the stocks of capital and labor and in each period let the household rent them to the firm. Let the household choose the investment rate each period. Define an appropriate price system and compute the first-order necessary conditions for the household and for the firm.

**d.**　What is the connection between a solution of the planning problem and the competitive equilibrium in part c? Please link the prices in part c to corresponding objects in the planning problem.

**e.**　Assume that $k_0$ is given by the steady-state value that corresponds to the assumption that $\psi_t$ had been equal to 1 forever, and had been expected to remain equal to 1 forever. Qualitatively describe the evolution of the economy from time 0 on. Does the jump in $\psi$ at $t = 4$ have any effects that precede it?

#### Exercise 11.4 A capital levy

A nonstochastic economy produces one good that can be allocated among consumption, $c_t$, government purchases, $g_t$, and gross investment, $x_t$. The economywide resource constraints are

$$c_t+g_t+x_t \leq f(k_t)$$
$$k_{t+1} = (1-\delta)k_t+x_t,$$

where $\delta \in (0,1)$ is a depreciation rate, $k_t$ is the capital stock, and $f(k_t)$ gives production as a function of capital, where $f(k) = Ak^{\alpha}$ with $\alpha \in (0,1)$. A single representative consumer owns the capital stock and one unit of labor. The consumer rents capital and labor to a competitive firm each period. The consumer ranks consumption plans according to

$$\sum_{t=0}^{\infty}\beta^t u(c_t)$$

where $u(c) = \frac{c^{1-\gamma}}{1-\gamma}$, with $\gamma \geq 1$. The household supplies one unit of labor inelastically each period.

The government has only one tax at its disposal, a one-time capital levy through which it confiscates part of the capital stock from the private sector. When the government imposes a capital levy, we assume that it sends the consumer a tax bill for a fraction $\phi$ of the beginning of period capital stock. Below, you will be asked to compare consequences of levying this tax either at the beginning of time $T = 0$ or at the beginning of time $T = 10$. The fraction can exceed 1 if that is necessary to finance the government budget. The government is allowed to impose no other taxes. Among other things, this means that it cannot impose a direct lump sum or ‘head’ tax.

**a.**　Define a competitive equilibrium with time 0 trading.

**b.**　Suppose that before time 0 the economy had been in a steady state in which $g$ had always been zero and had been expected always to equal zero. Find a formula for the initial steady state capital stock in a competitive equilibrium with time zero trading. Let this value be $k_0$.

**c.**　At time 0, everyone suddenly wakes up to discover that from time 0 on, government expenditures will be $g > 0$, where $g+\delta k_0 < f(k_0)$, which implies that the new level of government expenditures would be feasible in the old steady state. Suppose that the government finances the new path of expenditures by a capital levy at time $T = 0$. The government imposes a capital levy by sending the household a bill for a fraction of the value of its capital at the time indicated. Find the new steady state value of the capital stock in a competitive equilibrium. Describe an algorithm to compute the fraction of the capital stock that the government must tax away at time 0 to finance its budget. Find the new steady state value of the capital stock in a competitive equilibrium. Describe the time paths of capital, consumption, and the interest rate from $t = 0$ to $t = +\infty$ in the new equilibrium and compare them with their counterparts in the initial $g_t \equiv 0$ equilibrium.

**d.**　Assume the same new path of government expenditures indicated in part c, but now assume that the government imposes the one-time capital levy at time $T = 10$, and that this is foreseen at time 0. Find the new steady state value of the capital stock in a competitive equilibrium that is associated with this tax policy. Describe an algorithm to compute the fraction of the capital stock that the government must tax away at time $T = 10$ to finance its budget. Describe the time paths of capital, consumption, and the interest rate in this new equilibrium and compare them with their counterparts in part b and in the initial $g_t \equiv 0$ equilibrium.

**e.**　Define a competitive equilibrium with sequential trading of one-period Arrow securities. Describe how to compute such an equilibrium. Describe the time path of the consumer's holdings of one-period securities in a competitive equilibrium with one period Arrow securities under the government tax policy assumed in part d. Describe the time path of government debt.

#### Exercise 11.5

A representative consumer has preferences ordered by

$$\sum_{t=0}^{\infty}\beta^t \log(c_t), \quad 0 < \beta < 1$$

where $\beta = \frac{1}{1+\rho}, \rho > 0$, and $c_t$ is the consumption per worker. The technology is

$$y_t = f(k_t) = zk_t^{\alpha}, \quad 0 < \alpha < 1, \ z > 0$$

where $y_t$ is the output per unit labor and $k_t$ is capital per unit labor

$$y_t = c_t+x_t+g_t$$
$$k_{t+1} = (1-\delta)k_t+x_t, \quad 0 < \delta < 1$$

and $x_t$ is gross investment per unit of labor and $g_t$ is government expenditures per unit of labor. Assume a competitive equilibrium with a price system $\{q_t, \eta_t, w_t\}_{t=0}^{\infty}$ and a government policy $\{g_t, \tau_{ht}\}_{t=0}^{\infty}$

Assume that the government finances its expenditures by levying lump sum taxes. There are no distorting taxes. Assume that at time 0, the economy begins with a capital per unit of labor $k_0$ that equals the steady state value appropriate for an economy in which $g_t$ had been zero forever.

**a.**　Find a formula for the steady state capital stock when $g_t = 0 \ \forall t$.

**b.**　Compare the steady state capital labor ratio $k$ in the competitive equilibrium with the capital labor ratio $\tilde{k}$ that maximizes steady state consumption per capita, i.e , $\tilde{k}$ solves

$$\tilde{c} = \max_k \left[f(k)-\delta k\right]$$

Is $\tilde{k}$ greater than or less that $k$? If they differ, please tell why. Is $\tilde{c}$ greater or less than $c = f(k)-\delta k$? Explain why.

**c.**　Now assume that at time 0, $g_t$ suddenly jumps to the value $g = \frac{1}{2}c$ where $c$ is the value of consumption per capita in the initial steady state in which $g$ was zero forever. Starting from $k_0 = k$ for the old $g = 0$ steady state, find the time paths of $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ associated with the new path $g_t = g > 0 \ \forall t$ for government expenditures per capita. Also show the time path for $\bar{R}_{t+1} \equiv (1-\delta)+f'(k_{t+1})$ Explain why the new paths are as they are.

#### Exercise 11.6 Trade and growth

Part I

Consider the problem of a planner in a small economy. When the economy is closed to international trade, the planner chooses $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize

$$\sum_{t=0}^{\infty}\beta^t u(c_t),$$

where $0 < \beta < 1, \beta = \frac{1}{1+\rho}, \rho > 0$ subject to

$$c_t+k_{t+1} = f(k_t)+(1-\delta)k_t, \quad \delta \in (0,1)$$

where $u(c_t) = \frac{c_t^{1-\gamma}}{1-\gamma}, \gamma > 0, f(k_t) = zk_t^{\alpha}$, and $0 < \alpha < 1$.

Let $\bar{k}$ be the steady state value of $k_t$ under the optimal plan.

**a.**　Find a formula for $\bar{k}$.

**b.**　Assume that $k_0 < \bar{k}$. Describe time paths for $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ and $\bar{R}_{t+1} = (1-\delta)+f'(k_{t+1})$.

**c.**　What is the steady state value of $\bar{R}_{t+1}$?

**d.**　Is $\bar{R}_{t+1}$ less or greater than its steady state value when $k_{t+1} < \bar{k}$?

Part II

Now assume that the economy is open to international trade in capital and financial assets. Assume that there is a fixed world gross rate of return $R = \beta^{-1}$ at which the planner can borrow or lend, what is often called a ‘small open economy’ assumption. The planner can use the proceeds of borrowing to purchase goods on the international market. These goods can be used to augment capital or to consume.

Let $\bar{k}_0$ be the level of initial capital $(\bar{k}_0 < \bar{k})$ before the country opens up to trade just before time 0. Let $\bar{k}_0$ be the same initial capital per capita $\bar{k}_0 < \bar{k}$ studied in parts a-d.

At time $t = -1$, after $\bar{k}_0$ was set, trade opens up. At time $t = -1$, the planner can issue IOU's or bonds in amount $B_{-1}$ and use the proceeds to purchase capital, thereby setting

$$k_0 = \bar{k}_0+B_{-1}$$

where $B_{-1}$ is denominated in time -1 consumption goods. The bonds are one period in duration and bear the constant world gross interest rate $R = \beta^{-1}$. For $t \geq 0$, the planner faces the constraints

$$c_t+k_{t+1}+RB_{t-1} = f(k_t)+(1-\delta)k_t+B_t$$

Here $RB_{t-1}$ is the sum of interest and principal on the bonds issued at $t-1$ and $B_t$ is the amount of one-period bonds issued at $t$.

The planning problem in the small open economy is now to choose $\{c_t, k_t, B_t\}_{t=0}^{\infty}$ and $B_{-1}$, subject to $\bar{k}_0$ given. (Notice that $k_0$ is a choice variable and that $\bar{k}_0$ is an initial condition.) Please solve the planning problem in the small open economy and compare outcomes to those in the closed economy. Is welfare $\sum_{t=0}^{\infty}\beta^t u(c_t)$ higher in the “open” or “closed” economy?

The next several problems assume the following environment. A representative consumer has preferences ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t), \quad 0 < \beta < 1, \quad \beta = \frac{1}{1+\rho}, \quad \rho > 0$$

where $c_t$ is the consumption per worker and where

$$u(c) = \begin{cases}\frac{c^{1-\gamma}}{1-\gamma} & \text{for } \gamma > 0 \text{ and } \gamma \neq 1 \\ \log(c) & \text{if } \gamma = 1.\end{cases}$$

The technology is $y_t = f(k_t) = zk_t^{\alpha}, 0 < \alpha < 1, z > 0$, where $y_t$ is the output per unit labor and $k_t$ is capital per unit labor and

$$y_t = c_t+x_t+g_t$$
$$k_{t+1} = (1-\delta)k_t+x_t \quad , 0 < \delta < 1$$

where $x_t$ is gross investment per unit of labor and $g_t$ is government expenditures per unit of labor. The government finances its expenditures by levying some combination of a flat rate tax $\tau_{ct}$ on the value of consumption goods purchased at $t$, a flat rate tax $\tau_{nt}$ on the value of labor earnings at $t$, a flat rate tax $\tau_{kt}$ on earnings from capital at $t$ and a lump sum tax of $\tau_{ht}$ in time $t$ consumption goods per worker at time $t$.

Let $\{q_t, \eta_t, w_t\}_{t=0}^{\infty}$ be a price system.

#### Exercise 11.7

Consider an economy in which $g_t = \bar{g} > 0 \ \forall t \geq 0$ and in which initially the government finances all expenditures by lump sum taxes.

**a.**　Find a formula for the steady state capital labor ratio $k_t$ for this economy. Find formulas for the steady state level of $c_t$ and $\bar{R}_t = [(1-\delta+f'(k_{t+1})]$

**b.**　Now suppose that starting from $k_0 = \bar{k}$, i.e., the steady state that you computed in part a, the government suddenly increases the tax on earnings from capital to a constant level $\tau_k > 0$. The government adjusts lump sum taxes to keep the government budget balances. Describe competitive equilibrium time paths for $c_t, k_{t+1}, \bar{R}_t$ and their relationship to corresponding values in the old steady state that you described in part a.

**c.**　Describe how the *shapes* of the paths that you found in part b depend on the curvature parameter $\gamma$ in the utility function $u(c) = \frac{c^{1-\gamma}}{1-\gamma}$. Higher values of $\gamma$ imply higher curvature and more aversion to consumption path that fluctuate. Higher values of $\gamma$ imply that the consumer values smooth consumption paths even more.

**d.**　Starting from the steady state $\bar{k}$ that you computed in part a, now consider a situation in which the government announces at time 0 that starting in period 10 the tax on earnings from capital $\tau_k$ will rise permanently to $\tau_k > 0$. The government adjusts its lump sum taxes to balance it's budget.

i) Find the new steady state values for $k_t, c_t, \bar{R}_t$.

ii) Describe the shapes of the transition paths from the initial steady states to the new one for $k_t, c_t, \bar{R}_t$.

iii) Describe how the shapes of the transition paths depend on the curvature parameter $\gamma$ in the utility function $u(c)$.

*Hint* : When $\gamma$ is bigger, consumers more strongly prefer smoother consumption paths. Recall the forces behind formula (11.10.16) in section 11.10.6.

#### Exercise 11.8 Trade and growth, version II

Part I

Consider the problem of the planner in a small economy. When the economy is closed to trade, the planner chooses $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize

$$\sum_{t=0}^{\infty}\beta^t u(c_t), \quad 0 < \beta < 1, \quad \beta = \frac{1}{1+\rho}, \ \rho > 0$$

subject to

$$c_t+k_{t+1} = f(k_t)+(1-\delta)k_t, \ \delta \in (0,1)$$

where

Let $\bar{k}$ be the steady state value of $k_t$ under the optimal plan.

**a.**　Find a formula for $\bar{k}$.

**b.**　Assume that $k_0 > \bar{k}$. Describe time paths for $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ and $\bar{R}_{t+1} = (1-\delta)+f'(k_{t+1})$.

**c.**　What is the steady state value of $\bar{R}_{t+1}$?

**d.**　Is $\bar{R}_{t+1}$ less or greater than its steady state value when $k_{t+1} > \bar{k}$?

Part II

**e.**　Now assume that the economy is open to international trade in capital and financial assets. Assume that there is a fixed world gross rate of return $R = \beta^{-1}$ at which the planner can borrow or lend. In particular, the planner is free to use the following plan. The planner can sell all of its capital $\bar{k}_0$ and simply consume the interest payments. Let $\bar{k}_0$ be the level of initial capital $(\bar{k}_0 > \bar{k})$ just before the country opens up to trade just before time 0. Let $\bar{k}_0$ be the initial capital per capita $\bar{k}_0 > \bar{k}$ studied in parts a- d. At time $t = -1$, after $\bar{k}_0$ was set, trade opens up. At time $t = -1$, the planner *sells* $\bar{k}_0$ in exchange for IOU's or bonds from the rest of the world in the amount $A_{-1} = \bar{k}_0$. The bonds $A_{-1}$ are one-period in duration and bear the constant world gross interest rate $R = \beta^{-1}$. After the sale of $\bar{k}_0 = A_{-1}$, the planner has *zero* capital and so shuts down the technology. Instead, the planner uses the asset market to smooth consumption. The planner chooses $\{A_{t+1}, c_t\}$ to maximize

$$\sum_{t=0}^{\infty}\beta^t u(c_t), \quad 0 < \beta < 1, \quad \beta = \frac{1}{1+\rho}, \quad \rho > 0$$

subject to $c_t+\beta A_{t+1} = A_t, A_0 = k_0$. Please find the optimal path for consumption $\{c_t\}$.

**f.**　Compare the path of $(c_t, k_{t+1}, \bar{R}_t)$ that you computed in parts a-d with “no trade” with the part e path “with trade” in which the government “shuts down the home technology” and lives entirely from the returns on foreign assets. Can you say which path the representative consumer will prefer?

**g.**　Now return to the economy in part e with $k_0 > \bar{k}$ from part d. Assume that the planner is free to borrow or *lend* capital at the fixed gross interest of $\beta^{-1} = 1+\rho$, as before. But now assume the planner chooses the optimal amount of $k_0$ to sell off and so does not necessarily sell off the entire $k_0$ and possibly continues to operate the technology.

i) Find the solution of the planning problem.

ii) Explain why it is optimal not to shut down the technology. *Hint*: Starting from having shut the technology down, think of putting a small amount $\epsilon$ of capital into the technology-this earns $z\epsilon^{\alpha}$ and costs $\rho\epsilon$ in terms of foregone interest. Because $0 < \alpha < 1, \rho\epsilon < z\epsilon^{\alpha}$ for small $\epsilon$. Thus, the technology is very productive for small $\epsilon$, so it is efficient to use it.

#### Exercise 11.9

Consider a consumer who wants to choose $\{c_t\}_{t=0}^{T}$ to maximize

$$\sum_{t=0}^{T}\beta^t c_t\ , \quad 0 < \beta < 1$$

subject to the intertemporal budget constraint

$$\sum_{t=0}^{T}R^{-t}[c_t-y_t] = 0 \ , \ R > 1$$

where $c_t \geq 0$ and $y_t > 0$ for $t = 0, \cdots, T$. Here $R > 1$ is the gross interest rate $(1+r), r > 0$. Assume $R$ is constant. Here $\{y_t\}_{t=0}^{T}$ is an exogenous sequence of “labor income”.

**a.**　Assume that $\beta R < 1$. Find the optimal path $\{c_t\}_{t=0}^{T}$.

**b.**　Assume that $\beta R > 1$. Find the optimal path $\{c_t\}_{t=0}^{T}$.

**c.**　Assume that $\beta R = 1$. Find the optimal path $\{c_t\}_{t=0}^{T}$.

#### Exercise 11.10 Term Structure of Interest Rates

This problem assumes the following environment. A representative consumer has preferences ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t), \ 0 < \beta < 1, \ \beta = \frac{1}{1+\rho}, \ \rho > 0$$

where $c_t$ is the consumption per worker and where

$$u(c) = \begin{cases}\frac{c^{1-\gamma}}{1-\gamma} & \text{if } \gamma > 0 \text{ and } \gamma \neq 1 \\ \log(c) & \text{if } \gamma = 1\end{cases}$$

The technology is

$$y_t = f(k_t) = zk_t^{\alpha}, \ 0 < \alpha < 1, \ z > 0$$

where $y_t$ is the output per unit labor and $k_t$ is capital per unit labor

$$y_t = c_t+x_t+g_t$$
$$k_{t+1} = (1-\delta)k_t+x_t \quad , 0 < \delta < 1$$

where $x_t$ is gross investment per unit of labor and $g_t$ is government expenditures per unit of labor. The government finances its expenditures by levying some combination of a flat rate tax $\tau_{ct}$ on the value of consumption goods purchased at $t$, a flat rate tax $\tau_{nt}$ on the value of labor earnings at $t$, a flat rate tax $\tau_{kt}$ on earnings from capital at $t$ and a lump sum tax of $\tau_{ht}$ in time $t$ consumption goods per worker at time $t$. Define $\bar{R}_{t+1} = \frac{(1+\tau_{ct})}{(1+\tau_{ct+1})}\left[1+(1-\tau_{kt+1})(f'(k_{t+1}-\delta)\right]$.

**a.**　Recall that we can represent

$$q_t^0 = q_0^0 m_{0,1}m_{1,2}\cdots m_{t-1,t}$$

where $m_{t-1,t} = \frac{q_t^0}{q_{t-1}^0}$ and $m_{t-1,t} \equiv \exp(-r_{t-1,t}) \approx \frac{1}{1+r_{t-1,t}}$. Further, recall that the $t$ period long yield satisfies $q_t^0 = \exp(-t r_{0,t})$ and $r_{0,t} = \frac{1}{t}[r_{0,1}+r_{1,2}+\cdots+r_{t-1,t}]$. Now suppose that at $t = 0$, $k_0 = \bar{k}$, where $\bar{k}$ is the steady state appropriate for an economy with constant $g_t = \bar{g} > 0$ and all expenditures are financed by lump sum taxes. Find $q_t^0$ for this economy.

**b.**　Plot $r_{t-1,t}$ for this economy for $t = 1, 2, \cdots, 10$.

**c.**　Plot $r_{0,t}$ for this economy for $t = 1, 2, \cdots, 10$ (this is what Bloomberg plots).

**d.**　Now assume that at time 0, starting from $k_0 = \bar{k}$ for the steady state you computed in part a, the government unexpectedly and permanently raises the tax rate on income from capital $\tau_{kt} = \tau_k > 0$ to a positive rate.

i) Plot $r_{t-1t}$ for this economy for $t = 1, 2, \cdots, 10$. Explain how you got this outcome.

ii) Plot $r_{0,t}$ for this economy for $t = 1, 2, \cdots, 10$. Explain how you got this outcome.

#### Exercise 11.11

This problem assumes the same economic environment as the previous exercise i.e, the “growth model” with fiscal policy. Suppose that you observe the path for consumption per capita in figure 11.1. Say what you can about the likely behavior over time of $k_t\ , \bar{R}_t = [1+(1-\tau_{kt})(f'(k_t)-\delta)], g_t$ and $\tau_{kt}$. (You are free to make up any story that is consistent with the model.)

![Figure 11.1](../images/chapter11/fig11-1-consumption-path.png)

*Figure 11.1: Consumption per capita.*

#### Exercise 11.12

Assume the same economic environment as in the previous two problems. Assume that someone has observed the time path for $c_t$ in figure 11.2:

**a.**　Describe a consistent set of assumptions about the fiscal policy that explains this time path for $c_t$. In doing so, please distinguish carefully between changes in taxes and expenditures that are foreseen versus unforeseen.

![Figure 11.2](../images/chapter11/fig11-2-consumption-runup.png)

*Figure 11.2: Consumption per capita.*

**b.**　Describe what is happening to $k_t, \bar{R}_t$ and $g_t$ over time. Make whatever assumptions you must to get a complete but consistent story - here “consistent” means “consistent with the economic environment we have assumed”.

#### Exercise 11.13

Consider the optimal growth model with a representative consumer with preferences

$$\sum_{t=0}^{\infty}\beta^t c_t, \ 0 < \beta < 1$$

with technology

$$c_t+k_{t+1} = f(k_t)+(1-\delta)k_t, \ \delta \in (0,1)$$
$$c_t \geq 0, \quad k_0 > 0 \text{ given}$$
$$f' > 0, \ f'' < 0, \quad \lim_{k \to 0}f'(k) = +\infty, \quad \lim_{k \to +\infty}f'(k) = 0$$

Let $\bar{k}$ be the steady state capital stock for the optimal planning problem.

**a.**　For $k_0$ given, formulate and solve the optimal planning problem.

**b.**　For $k_0 > \bar{k}$, describe the optimal time path of $\{c_t, k_{t+1}\}_{t=0}^{\infty}$.

**c.**　For $k_0 < \bar{k}$, describe the optimal path of $\{c_t, k_{t+1}\}_{t=0}^{\infty}$.

**d.**　Let the saving rate $s_t$ be defined as the $s_t$ that satisfies

$$k_{t+1} = s_t f(k_t)+(1-\delta)k_t.$$

Here $s_t$ in general varies along a $\{c_t, k_{t+1}\}$ sequence. Say what you can about how $s_t$ varies as a function of $k_t$.

#### Exercise 11.14

A representative consumer has preferences over consumption streams ordered by $\sum_{t=0}^{\infty}\beta^t u(c), 0 < \beta < 1$, where $\beta \equiv \frac{1}{1+\rho}$, $c_t$ is consumption per worker, $\gamma > 0$, and

$$u(c) = \begin{cases}\frac{c^{1-\gamma}}{1-\gamma} & \text{if } \gamma > 0 \text{ and } \gamma \neq 1 \\ \log(c) & \text{if } \gamma = 1.\end{cases}$$

The consumer supplies one unit of labor inelastically. The technology is

$$y_t = f(k_t) = zk_t^{\alpha}, \quad 0 < \alpha < 1$$

where $y_t$ is output per worker, $k_t$ is capital per worker, $x_t$ is gross investment per worker, $g_t =$ government expenditures per worker, and

$$y_t = c_t+x_t+g_t$$
$$k_{t+1} = (1-\delta)k_t+x_t, \quad 0 < \delta < 1.$$

The government finances its expenditure stream $\{g_t\}$ by levying a stream of flat rate taxes $\{\tau_{ct}\}$ on the value of the consumption good purchased at $t$, a stream of flat rate taxes $\{\tau_{kt}\}$ on earnings from capital at $t$, and a stream of lump sum taxes $\{\tau_{ht}\}$. Let $\{q_t, q_t\eta_t, q_tw_t\}_{t=0}^{\infty}$ be a price system, where $q_t$ is the price of time $t$ consumption and investment goods, $q_t\eta_t$ is the price of renting capital at time $t$, and $q_tw_t$ is the price of renting labor at time $t$. All trades occur at time 0 and all prices are measured in units of the time 0 consumption good. The initial capital stock $k_0$ is given.

**a.**　Define a competitive equilibrium with taxes and government purchases.

**b.**　Assume that $g_t = 0$ for all $t \geq 0$ and that all taxes are also zero. Find the value $\bar{k}$ of the steady state capital per worker. Find a formula for the saving rate $\frac{x_t}{f(k_t)}$ at the steady state value of the capital stock.

**c.**　Suppose that the initial capital stock $k_0 = .5\bar{k}$, so that the economy starts below its steady state level. Describe (i.e., draw graphs showing) the time paths of $\{c_t, k_{t+1}, \bar{R}_{t+1}\}_{t=0}^{\infty}$ where $\bar{R}_{t+1} \equiv [(1-\delta)+f'(k_{t+1})]$.

**d.**　Starting from the same initial $k_0$ as in part c, assume now that $g_t = \bar{g} = \phi f(k_0) > 0$ for all $t \geq 0$ where $\phi \in (0, 1-\delta)$. Assume that the government finances its purchases by imposing lump sum taxes. Describe (i.e., draw graphs) showing the time paths of $\{c_t, k_{t+1}, \bar{R}_{t+1}\}_{t=0}^{\infty}$ and compare them to the outcomes that you obtained in part c. What outcomes differ? What outcomes, if any, are identical across the two economies? Please explain.

![Figure 11.3](../images/chapter11/fig11-3-yield-to-maturity.png)

*Figure 11.3: Yield to maturity $r_{0,t}$ at time 0 as a function of term to maturity $t$.*

**e.**　Starting from the same initial $k_0$ assumed in part c, assume now that $g_t = \bar{g} = \phi f(k_0) > 0$ for all $t \geq 0$ where $\phi \in (0, 1-\delta)$. Assume that the government must now finance these purchases by imposing a time-invariant tax rate $\bar{\tau}_k$ on capital each period. The government cannot impose lump sum taxes or any other kind of taxes to balance its budget. Please describe how to find a competitive equilibrium.

#### Exercise 11.15

The structure of the economy is identical to that described in the previous exercise. Let $r_{0,t}$ be the yield to maturity on a $t$ period bond at time 0, $t = 1, 2, \ldots,$. At time 0, Bloomberg reports the term structure of interest rates in figure 11.3. Please say what you can about the evolution of $\{c_t, k_{t+1}\}$ in this economy. Feel free to make any assumptions you need about fiscal policy $\{g_t, \tau_{kt}, \tau_{ct}, \tau_{ht}\}_{t=0}^{\infty}$ to make your answer coherent.

![Figure 11.4](../images/chapter11/fig11-4-capital-two-gamma.png)

*Figure 11.4: Capital stock as function of time in two economies with different values of $\gamma$.*

#### Exercise 11.16

The structure of the economy is identical to that described in exercise 11.14. Assume that $\{g_t, \tau_{ct}, \tau_{kt}\}_{t=0}^{\infty}$ are all constant sequences (their values don't change over time). In this problem, we ask you to infer differences across two economies in which all aspects of the economy are identical except the parameter $\gamma$ in the utility function.[30] In both economies, $\gamma > 0$. In one economy, $\gamma > 0$ is high and in the other it is low. Among other identical features, the two economies have identical government policies and identical initial capital stocks.

**a.**　Please look at figure 11.4. Please tell which outcome for $\{k_{t+1}\}_{t=0}^{\infty}$ describes the low $\gamma$ economy, and which describes the high $\gamma$ economy. Please explain your reasoning.

**b.**　Please look at figure 11.5. Please tell which outcome for $\{f'(k_t)\}_{t=0}^{\infty}$ describes the low $\gamma$ economy, and which describes the high $\gamma$ economy. Please explain your reasoning.

**c.**　Please plot time paths of consumption for the low $\gamma$ and the high $\gamma$ economies.

> **[Note 30]**　It is possible that lump sum taxes differ across the two economies. Assume that lump sum taxes are adjusted to balance the government budget.

![Figure 11.5](../images/chapter11/fig11-5-marginal-product-two-gamma.png)

*Figure 11.5: Marginal product of capital as function of time in two economies with different values of $\gamma$.*

#### Exercise 11.17

The structure of the economy is identical to that described in exercise 11.16. Assume that $\{\tau_{ct}, \tau_{kt}\}_{t=0}^{\infty}$ are constant sequences (their values don't change over time) but that $\{g_t\}_{t=0}^{\infty}$ follows the path described in panel **c** of figure 11.6 – it takes a once and for all jump at time $t = 10$. Lump sum taxes adjust to balance the government budget. Panels **a** and **b** give consumption paths for two economies that are identical except in one respect. In one of the economies, the time 10 jump in $g$ had been anticipated since time 0, while in the other, the jump in $g$ that occurs at time 10 is completely unanticipated at time 10. Please tell which panel corresponds to which view of the arrival of news about the path of $g_t$. Please say as much as you can about how $\{k_{t+1}\}_{t=0}^{\infty}$ and the interest rate behave in these two economies.

![Figure 11.6](../images/chapter11/fig11-6-consumption-g-panels.png)

*Figure 11.6: Panels a and b: consumption $c_t$ as function of time in two economies. Panel c: government expenditures $g_t$ as a function of time.*

#### Exercise 11.18

A planner chooses sequences $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize

$$\sum_{t=0}^{\infty}\beta^t u\left(c_t-\alpha c_{t-1}\right), \quad \alpha \in (-1,1), \quad \beta \in (0,1)$$

subject to

$$k_{t+1}+c_t = f(k_t)+(1-\delta)k_t, \quad \delta \in (0,1), \quad c_t \geq 0$$

where

$$u(x) = \begin{cases}\frac{x^{1-\gamma}}{1-\gamma} & \text{if } \gamma > 0 \text{ and } \gamma \neq 1 \\ \log(x) & \text{if } \gamma = 1\end{cases}$$

and $(k_0, c_{-1})$ are given initial conditions. Here $u' > 0, u'' < 0$, and $\lim_{c \downarrow 0}u'(c) = 0$. If $\alpha > 0$, it indicates that the consumer has a ‘habit’; if $\alpha < 0$, it indicates that the consumption good is somewhat durable.

**a.**　Find a complete set of first-order necessary conditions for the planner's problem.

**b.**　Define an optimal steady state.

**c.**　Find optimal steady state values for $(k, f'(k), c)$.

**d.**　For given initial conditions $(k_0, c_{-1})$, describe as completely as you can an algorithm for computing a path $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ that solves the planning problem.

#### Exercise 11.19 The Invisible Hand, I

Please consider once again the “Foreseen jump in $g$” experiment studied in section 11.9. This exercise asks you to put yourself in the shoes of the representative household and to think through the optimum problem that it faces within a competitive equilibrium at time 0.

**a.**　Please describe the signals that the market sends to the household after the new $\{g_t\}_{t=0}^{\infty}$ policy materializes at time 0. Please list all of the objects that “the market” (also known as “the invisible hand”) presents as exogenous to the representative household.

**b.**　Please describe how the “Big $K$” part of a “Big $K$, little $k$” argument is used to determine all of those objects exogenous to the household. *Hint*: This is accomplished by applying the shooting algorithm in section 11.9.

**c.**　Please explain thoroughly how the representative household chooses to respond to the signals presented to it by the market at time 0.

**d.**　Given the objects that the market presents to the representative household, please tell how you would could a shooting algorithm to compute the path of $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ chosen by the household.

**e.**　Please describe how to complete a “Big $K$, little $k$” argument using your answers to parts c and d.

#### Exercise 11.20 The Invisible Hand, II

Please consider again the “Foreseen jump in $\tau_n$” experiment in section 11.12. Like the previous problem, this one puts you into the shoes of the representative household and asks you to think through the optimum problem that it faces within a competitive equilibrium with distorting taxes at time 0.

**a.**　Please describe the signals that the market sends to the household after the new $\{\tau_{nt}\}_{t=0}^{\infty}$ policy materializes at time 0. Please list all objects that “the market” presents as exogenous to the representative household.

**b.**　Keeping in mind that there is a “Big $K$, little $k$” argument in the background, please provide a complete explanation for why the household chooses the paths of $\{c_t, n_t, k_t\}_{t=0}^{\infty}$ displayed in figure 11.12.3.
