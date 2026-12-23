---
title: "Chapter 11 Fiscal Policies in a Growth Model"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "430-457"
printed_pages: "391-418"
transcribed: "2026-12-23"
---

## Chapter 11 Fiscal Policies in a Growth Model

### 11.1. Introduction

This chapter studies effects of technology and fiscal shocks on equilibrium outcomes in a nonstochastic growth model. We use the model to state some classic doctrines about the effects of various types of taxes and also as a laboratory to exhibit numerical techniques for approximating equilibria and to display the structure of dynamic models in which decision makers have perfect foresight about future government decisions. Foresight imparts effects on prices and allocations that precede government actions that cause them.

Following Hall (1971), we augment a nonstochastic version of the standard growth model with a government that purchases a stream of goods and that finances itself with an array of distorting flat-rate taxes. We take government behavior as exogenous,[1] which means that for us a government is simply a list of sequences for government purchases $\{g_t\}_{t=0}^{\infty}$ and taxes $\{\tau_{ct}, \tau_{kt}, \tau_{nt}, \tau_{ht}\}_{t=0}^{\infty}$. Here $\tau_{ct}, \tau_{kt}, \tau_{nt}$ are, respectively, time-varying flat-rate rates on consumption, earnings from capital, and labor earnings; and $\tau_{ht}$ is a lump-sum tax (a “head tax” or “poll tax”).

> **[Note 1]**　In chapter 16, we take up a version of the model in which the government chooses taxes to maximize the utility of a representative consumer.

Distorting taxes prevent a competitive equilibrium allocation from solving a planning problem. Therefore, to compute an equilibrium allocation and price system, we solve a system of nonlinear difference equations consisting of the first-order conditions for decision makers and the other equilibrium conditions. We first use a method called shooting. It produces an accurate approximation. Less accurate but in some ways more revealing approximations can be found by following Hall (1971), who solved a linear approximation to the equilibrium conditions. We apply the lag operators described in appendix A of chapter 2 to find and represent the solution in a way that is especially helpful in revealing the dynamic effects of perfectly foreseen alterations in taxes and expenditures and how current values of endogenous variables respond to paths of future exogenous variables.[2]

> **[Note 2]**　See Sargent (1987a) for a more comprehensive account of lag operators. By using lag operators, we extend Hall's results to allow arbitrary fiscal policy paths.

### 11.2. Economy

#### 11.2.1. Preferences, technology, information

There is no uncertainty, and decision makers have perfect foresight. A representative household has preferences over nonnegative streams of a single consumption good $c_t$ and leisure $1-n_t$ that are ordered by

$$\sum_{t=0}^{\infty}\beta^t U(c_t, 1-n_t), \quad \beta \in (0,1) \tag{11.2.1}$$

where $U$ is strictly increasing in $c_t$ and $1-n_t$, twice continuously differentiable, and strictly concave. We require that $c_t \geq 0$ and $n_t \in [0,1]$. We'll typically assume that $U(c, 1-n) = u(c) + v(1-n)$. Common alternative specifications in the real business cycle literature are $U(c, 1-n) = \log c + \zeta \log(1-n)$ and $U(c, 1-n) = \log c + \zeta(1-n)$.[3] We shall also focus on another frequently studied special case that has $v = 0$ so that $U(c, 1-n) = u(c)$.

The technology is

$$g_t + c_t + x_t \leq F(k_t, n_t) \tag{11.2.2a}$$

$$k_{t+1} = (1-\delta)k_t + x_t \tag{11.2.2b}$$

where $\delta \in (0,1)$ is a depreciation rate, $k_t$ is the stock of physical capital, $x_t$ is gross investment, and $F(k,n)$ is a linearly homogeneous production function with positive and decreasing marginal products of capital and labor.[4]

> **[Note 3]**　See Hansen (1985) for a comparison of these two specifications. Both of these specifications fulfill the necessary conditions for the existence of a balance growth path set forth by King, Plosser, and Rebelo (1988), which require that income and substitution effects cancel in an appropriate way.
>
> **[Note 4]**　In section 11.11, we modify the production function to admit labor augmenting technical change, a form that respects the King, Plosser, and Rebelo (1988) necessary conditions for the existence of a balance growth path.

#### 11.2.2. Components of a competitive equilibrium

It is sometimes convenient to eliminate $x_t$ from (11.2.2) and express the technology as

$$g_t + c_t + k_{t+1} \leq F(k_t, n_t) + (1-\delta)k_t. \tag{11.2.3}$$

There is a competitive equilibrium with all trades occurring at time 0. The household owns capital, makes investment decisions, and rents capital and labor to a representative production firm. The representative firm uses capital and labor to produce goods with the production function $F(k_t, n_t)$. A price system is a triple of sequences $\{q_t, \eta_t, w_t\}_{t=0}^{\infty}$, where $q_t$ is the time 0 pretax price of one unit of investment or consumption at time $t$ ($x_t$ or $c_t$), $\eta_t$ is the pretax price at time $t$ that the household receives from the firm for renting capital at time $t$, and $w_t$ is the pretax price at time $t$ that the household receives for renting labor to the firm at time $t$. The prices $w_t$ and $\eta_t$ are expressed in terms of time $t$ goods, while $q_t$ is expressed in terms of the numeraire at time 0.

We extend the chapter 8 definition of a competitive equilibrium to include activities of a government. We say that a government expenditure and tax plan that satisfy a budget constraint is budget feasible. A set of competitive equilibria is indexed by alternative budget-feasible government policies.

The household faces the budget constraint:

$$\sum_{t=0}^{\infty}q_t\left\{(1+\tau_{ct})c_t + [k_{t+1} - (1-\delta)k_t]\right\} \leq \sum_{t=0}^{\infty}q_t\left\{\eta_t k_t - \tau_{kt}(\eta_t - \delta)k_t + (1-\tau_{nt})w_t n_t - \tau_{ht}\right\}. \tag{11.2.4}$$

Here we have assumed that the government gives a depreciation allowance $\delta k_t$ from the gross rentals on capital $\eta_t k_t$ and so collects taxes $\tau_{kt}(\eta_t-\delta)k_t$ on rentals from capital. The government faces the budget constraint

$$\sum_{t=0}^{\infty}q_t g_t \leq \sum_{t=0}^{\infty}q_t\left\{\tau_{ct}c_t + \tau_{kt}(\eta_t-\delta)k_t + \tau_{nt}w_t n_t + \tau_{ht}\right\}. \tag{11.2.5}$$

There is a sense in which we have given the government access to too many kinds of taxes, because when lump-sum taxes are available, the government should not use any distorting taxes. We include all of these taxes because, like Hall (1971), we want a framework that is sufficiently general to allow us to analyze how the various taxes distort production and consumption decisions.

### 11.3. The term structure of interest rates

The price system $\{q_t\}_{t=0}^{\infty}$ evidently embeds within it a term structure of interest rates. It is convenient to represent $q_t$ as

$$q_t = q_0\frac{q_1}{q_0}\frac{q_2}{q_1}\cdots\frac{q_t}{q_{t-1}} = q_0 m_{0,1}m_{1,2}\cdots m_{t-1,t}$$

where $m_{t,t+1} = q_{t+1}/q_t$. We can represent the one-period discount factor $m_{t,t+1}$ as

$$m_{t,t+1} = R_{t,t+1}^{-1} = \frac{1}{1+r_{t,t+1}} \approx \exp(-r_{t,t+1}). \tag{11.3.1}$$

Here $R_{t,t+1}$ is the gross one-period rate of interest between $t$ and $t+1$ and $r_{t,t+1}$ is the net one-period rate of interest between $t$ and $t+1$. Notice that $q_t$ can also be expressed as

$$\begin{aligned}q_t &= q_0\exp(-r_{0,1})\exp(-r_{1,2})\cdots\exp(-r_{t-1,t})\\ &= q_0\exp\left(-(r_{0,1} + r_{1,2} + \cdots + r_{t-1,t})\right)\\ &= q_0\exp(-tr_{0,t})\end{aligned}$$

where

$$r_{0,t} = t^{-1}(r_{0,1} + r_{1,2} + \cdots + r_{t-1,t}). \tag{11.3.2}$$

Here $r_{0,t}$ is the net $t$-period rate of interest between 0 and $t$. Since $q_t$ is the time 0 price of one unit of time $t$ consumption, $r_{0,t}$ is said to be the yield to maturity on a ‘zero coupon bond’ that matures at time $t$. A zero coupon bond promises no coupons before the date of maturity and pays only the principal due at the date of maturity. Equation (11.3.2) expresses the expectations theory of the term structure of interest rates, according to which interest rates on $t$-period (long) loans are averages of rates on one period (short) loans expected to prevail over the horizon of the long loan. More generally, the $s$-period long rate at time $t$ is

$$r_{t,t+s} = \frac{1}{s}(r_{t,t+1} + r_{t+1,t+2} + \cdots + r_{t+s-1,t+s}). \tag{11.3.3}$$

A graph of $r_{t,t+s}$ against $s$ for $s = 1, 2, \ldots, S$ is called the (real) yield curve at $t$.

An insight about the expectations theory of the term structure of interest rates can be gleaned from computing gross one-period holding period returns on zero coupon bonds of maturities $1, 2, \ldots$. Consider the gross return earned by someone who at time 0 purchases one unit of time $t$ consumption for $q_t$ units of the numeraire and then sells it at time 1. The person pays $q_t/q_0$ units of time 0 consumption goods to earn $q_t/q_1$ units of time 1 consumption goods. The gross rate of return from this trade measured in time 1 consumption goods per unit of time 0 consumption goods is $q_0/q_1$, which does not depend on the date $t$ of the good bought at time 0 and then sold at time 1. Evidently, at time 0 the one-period return is identical for pure discount bonds of all maturities $t \geq 1$. More generally, at time $t$ the one-period holding period gross return on zero coupon bonds of all maturities equals $q_t/q_{t+1}$.

A way to characterize the expectations theory of the term structure of interest rates is by the requirement that the price vector $\{q_t\}_{t=0}^{\infty}$ of zero coupon bonds must be such that one-period holding period yields are equated across zero coupon bonds of all maturities. Note also how the price system $\{q_t\}_{t=0}^{\infty}$ contains forecasts of one-period holding period yields on zero coupon bonds of all maturities at all dates $t \geq 0$.

In subsequent sections, we'll indicate how the growth model with taxes and government expenditures links the term structure of interest rates to aspects of government fiscal policy.

### 11.4. Digression: sequential version of government budget constraint

We have used the time 0 trading abstraction described in chapter 8. Sequential trading of one-period risk-free debt can also support the equilibrium allocations that we shall study in this chapter. It is especially useful explicitly to describe the sequence of one-period government debt that is implicit in the equilibrium tax policies here.

We presume that the government enters period 0 with no government debt.[5] Define total tax collections as $T_t = \tau_{ct}c_t + \tau_{kt}(\eta_t-\delta)k_t + w_t\tau_{nt}n_t + \tau_{ht}$ and express the government budget constraint as

$$\sum_{t=0}^{\infty}q_t(g_t - T_t) = 0. \tag{11.4.1}$$

This can be written as

$$g_0 - T_0 = \sum_{t=1}^{\infty}\frac{q_t}{q_0}(T_t - g_t),$$

which states that the government deficit $g_0 - T_0$ at time 0 equals the present value of future government surpluses. Here $B_0 \equiv \sum_{t=1}^{\infty}\frac{q_t}{q_0}(T_t - g_t)$ is the value of government debt issued at time 0, denominated in units of time 0 goods. We can use this definition of $B_0$ to deduce

$$B_0\frac{q_0}{q_1} = T_1 - g_1 + \sum_{t=2}^{\infty}\frac{q_t}{q_1}(T_t - g_t)$$

or, by recalling from the previous subsection that $R_{0,1} \equiv q_0/q_1$ denotes the gross one-period real interest rate between time 0 and time 1,

$$B_0 R_{0,1} = T_1 - g_1 + B_1$$

where now

$$B_1 \equiv \sum_{t=2}^{\infty}\frac{q_t}{q_1}(T_t - g_t)$$

is the value of government debt issued in period 1 in units of time 1 consumption. Iterating this construction forward gives us a sequence of period-by-period government budget constraints

$$g_t + R_{t-1,t}B_{t-1} = T_t + B_t \tag{11.4.2}$$

for $t \geq 1$, where $R_{t-1,t} = q_{t-1}/q_t$ and

$$B_t \equiv \sum_{s=t+1}^{\infty}\frac{q_s}{q_t}(T_s - g_s). \tag{11.4.3}$$

> **[Note 5]**　Letting $B_{-1} = 0$ be the government debt owed at time $-1$ allows us to apply equation (11.4.2) to date $t = 0$ too.

The left side of equation (11.4.2) is time $t$ government expenditures including interest and principal payments on its debt, while the right side is total revenues including those raised by issuing new one-period debt in the amount $B_t$.

Thus, embedded in a government policy that satisfies (11.2.5) is a sequence of one-period government debts satisfying (11.4.3). The value of government debt at $t$ is the present value of government surpluses from date $t+1$ onward. Equation (11.4.3) states that government debts at time $t$ signal future surpluses. Equation (11.4.2) can be represented as

$$B_t - B_{t-1} = g_t - T_t + r_{t-1,t}B_{t-1}. \tag{11.4.4}$$

Here $g_t - T_t$ is what is commonly called either the net-of-interest government deficit or the operational government deficit or the primary government deficit, while $r_{t-1,t}B_{t-1}$ are net interest payments on the government debt and $g_t - T_t + r_{t-1,t}B_{t-1}$ is the gross-of-interest government deficit. Equation (11.4.4) asserts that the change in government debt equals the gross-of-interest government deficit.

The Arrow-Debreu budget constraint (11.4.1) automatically enforces a ‘no-Ponzi scheme’ condition on the path of government debt $\{B_t\}$. To see this, first recall that $q_s/q_t = R_{t,t+1}^{-1}\cdots R_{s-1,s}^{-1}$ and write (11.4.3) as

$$B_t = \sum_{s=t+1}^{T}\frac{q_s}{q_t}(T_s - g_s) + \sum_{s=T+1}^{\infty}\frac{q_s}{q_t}(T_s - g_s)$$

or

$$B_t \equiv \sum_{s=t+1}^{T}\frac{q_s}{q_t}(T_s - g_s) + \frac{q_T}{q_t}B_T$$

or

$$B_t \equiv \sum_{s=t+1}^{T}\frac{q_s}{q_t}(T_s - g_s) + R_{t,t+1}^{-1}\cdots R_{T-1,T}^{-1}B_T.$$

An argument like that in subsection 11.5.1 can be applied to show that in an equilibrium $\lim_{T \rightarrow +\infty}q_T B_{T+1} = 0$.

#### 11.4.1. Irrelevance of maturity structure of government debt

At time $t$, the government issues a list of bonds that in the aggregate promise to pay a stream $\{\xi_s^t\}_{s=1}^{\infty}$ of goods at time $s > t$ satisfying

$$B_t = \sum_{s=t+1}^{\infty}\frac{q_s}{q_t}\xi_s^t. \tag{11.4.5}$$

The only restriction that our model puts on the term structure of payments $\{\xi_s^t\}_{s=1}^{\infty}$ is that it must satisfy

$$\sum_{s=t+1}^{\infty}\frac{q_s}{q_t}\xi_s^t = \sum_{s=t+1}^{\infty}\frac{q_s}{q_t}(T_s - g_s) \equiv B_t \tag{11.4.6}$$

The model of this chapter asserts that one payment stream $\{\xi_s^t\}_{s=t+1}^{\infty}$ that satisfies (11.4.6) is as good as any other. The model pins down the total value of the continuation government IOU stream $\{\xi_s^t\}_{s=t+1}^{\infty}$ at each $t$, but it leaves the maturity structure of payments, whether early or late, for example, undetermined.[6] Two polar examples of maturity structures of the government debt are:

1. All debt consists of *one-period pure discount bonds* that are rolled over every period:

$$\xi_s^t = \begin{cases}\bar{\xi}^t & \text{if } s = t+1\\ 0 & \text{if } s \geq t+2\end{cases}$$

where $\bar{\xi}^t$ satisfies $\frac{q_{t+1}}{q_t}\bar{\xi}^t = B_t$.

2. All debt consists of *consols* that in the aggregate promise to pay a constant total coupon $\hat{\xi}^t$ for $s \geq t+1$, where $\hat{\xi}^t$ satisfies

$$\hat{\xi}^t\sum_{s=t+1}^{\infty}\frac{q_s}{q_t} = B_t.$$

> **[Note 6]**　For models that restrict the maturity structure of government debt by imposing more imperfections than we does this chapter, see Lucas and Stokey (1983), Angeletos (2002), Buera and Nicolini (2004), and Shin (2007). Lucas and Stokey show how to set the maturity structure of debt payments to induce a sequence of authorities responsible for choosing flat rate taxes on labor to implement a Ramsey plan. Angeletos (2002), Buera and Nicolini (2004), and Shin (2007) use variations over time in the maturity structure of risk-free government debt to complete markets.

The sequence of period-by-period net returns on the government debt $\{r_{t,t+1}B_t\}_{t=0}^{\infty}$ is independent of the government's choice of sequences $\{\{\xi_s^t\}_{s=t+1}^{\infty}\}_{t=0}^{\infty}$.

### 11.5. Competitive equilibria with distorting taxes

A representative household chooses a sequence $\{c_t, n_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize (11.2.1) subject to (11.2.4). A representative firm chooses $\{k_t, n_t\}_{t=0}^{\infty}$ to maximize $\sum_{t=0}^{\infty}q_t[F(k_t, n_t) - \eta_t k_t - w_t n_t]$.[7] A budget-feasible government policy is an expenditure plan $\{g_t\}_{t=0}^{\infty}$ and a tax plan that satisfy (11.2.5). A feasible allocation is a sequence $\{c_t, x_t, n_t, k_t\}_{t=0}^{\infty}$ that satisfies (11.2.3).

Definition: A competitive equilibrium with distorting taxes is a budget-feasible government policy, a feasible allocation, and a price system such that, given the price system and the government policy, the allocation solves the household's problem and the firm's problem.

> **[Note 7]**　Note the contrast with the setup in chapter 12, which has two types of firms. Here we assign to the household the physical investment decisions made by the type II firms of chapter 12.

#### 11.5.1. The household: no-arbitrage and asset-pricing formulas

A no-arbitrage argument implies a restriction on prices and tax rates across time from which there emerges a formula for the “user cost of capital” (see Hall and Jorgenson, 1967). Collect terms in similarly dated capital stocks and thereby rewrite the household's budget constraint (11.2.4) as

$$\begin{aligned}\sum_{t=0}^{\infty}q_t\left[(1+\tau_{ct})c_t\right] &\leq \sum_{t=0}^{\infty}q_t(1-\tau_{nt})w_t n_t - \sum_{t=0}^{\infty}q_t\tau_{ht}\\ &\quad + \sum_{t=1}^{\infty}\left[((1-\tau_{kt})(\eta_t-\delta)+1)q_t - q_{t-1}\right]k_t\\ &\quad + \left[(1-\tau_{k0})(\eta_0-\delta)+1\right]q_0 k_0 - \lim_{T\rightarrow\infty}q_T k_{T+1}\end{aligned} \tag{11.5.1}$$

The terms $\left[(1-\tau_{k0})(\eta_0-\delta)+1\right]q_0 k_0$ and $-\lim_{T\rightarrow\infty}q_T k_{T+1}$ remain after creating the weighted sum in $k_t$'s for $t \geq 1$.

The household inherits a given $k_0$ that it takes as an initial condition, and it is free to choose any sequence $\{c_t, n_t, k_{t+1}\}_{t=0}^{\infty}$ that satisfies (11.5.1) where all prices and tax rates are taken as given. The objective of the household is to maximize lifetime utility (11.2.1), which is increasing in consumption $\{c_t\}_{t=0}^{\infty}$ and, for one of our preference specifications below, also increasing in leisure $\{1-n_t\}_{t=0}^{\infty}$.

All else equal, the household would be happier with larger values on the right side of (11.5.1), preferably plus infinity, which would enable it to purchase unlimited amounts of consumption goods. Because resources are finite, we know that the right side of the household's budget constraint must be bounded in an equilibrium. This fact leads to an important restriction on the price and tax sequences. If the right side of the household's budget constraint is to be bounded, then the terms multiplying $k_t$ for $t \geq 1$ must all equal zero because if any of them were strictly positive (negative) for some date $t$, the household could make the right side of (11.5.1) an arbitrarily large positive number by choosing an arbitrarily large positive (negative) value of $k_t$. On the one hand, if one such term were strictly positive for some date $t$, the household could purchase an arbitrarily large capital stock $k_t$ assembled at time $t-1$ with a present-value cost of $q_{t-1}k_t$ and then sell the rental services and the undepreciated part of that capital stock to be delivered at time $t$, with a present-value income of $[(1-\tau_{kt})(\eta_t-\delta)+1]q_t k_t$. If such a transaction were to yield a strictly positive profit, it would offer the consumer a pure arbitrage opportunity and the right side of (11.5.1) would become unbounded. On the other hand, if there is one term multiplying $k_t$ that is strictly negative for some date $t$, the household can make the right side of (11.5.1) arbitrarily large and positive by “short selling” capital by setting $k_t < 0$. The household could turn to purchasers of capital assembled at time $t-1$ and sell “synthetic” units of capital to them. Such a transaction need not involve any actual physical capital: the household could merely undertake trades that would give the other party to the transaction the same costs and incomes as those associated with purchasing capital assembled at time $t-1$. If such short sales of capital yield strictly positive profits, it would provide the consumer with a pure arbitrage opportunity and the right side of (11.5.1) would become unbounded. Therefore, the terms multiplying $k_t$ must equal zero for all $t \geq 1$, so that

$$\frac{q_t}{q_{t+1}} = \left[(1-\tau_{kt+1})(\eta_{t+1}-\delta)+1\right] \tag{11.5.2}$$

for all $t \geq 0$. These are zero-profit or no-arbitrage conditions. We have derived these conditions by using only the weak property that $U(c, 1-n)$ is increasing in consumption (i.e., that the household always prefers more to less).

It remains to be determined how the household sets the last term on the right side of (11.5.1), $-\lim_{T\rightarrow\infty}q_T k_{T+1}$. According to our preceding argument, the household would not purchase an amount of capital that would make this term strictly negative in the limit because that would reduce the right side of (11.5.1) and hence diminish the household's resources available for consumption. Instead, the household would like to make this term strictly positive and unbounded, so that the household could purchase unlimited amounts of consumption goods. But the market would stop the household from undertaking such a short sale in the limit, since no party would like to be on the other side of the transaction. This is obvious when considering a finite-horizon model where everyone would like to short sell capital in the very last period because there would then be no future period in which to fulfill the obligations of those short sales. Therefore, in our infinite-horizon model, as a condition of optimality, we impose the terminal condition that $-\lim_{T\rightarrow\infty}q_T k_{T+1} = 0$. Once we impose formula (11.5.5a) below linking $q_t$ to $U_{1t}$, this terminal condition puts the following restriction on the equilibrium allocation:

$$-\lim_{T\rightarrow\infty}\beta^T\frac{U_{1T}}{(1+\tau_{cT})}k_{T+1} = 0. \tag{11.5.3}$$

The household's initial capital stock $k_0$ is given. According to (11.5.1), its value is $\left[(1-\tau_{k0})(\eta_0-\delta)+1\right]q_0 k_0$.

#### 11.5.2. User cost of capital formula

The no-arbitrage conditions (11.5.2) can be rewritten as the following expression for the “user cost of capital” $\eta_{t+1}$:

$$\eta_{t+1} = \delta + \left(\frac{1}{1-\tau_{kt+1}}\right)\left(\frac{q_t}{q_{t+1}}-1\right). \tag{11.5.4}$$

Recalling from (11.3.1) that $m_{t,t+1}^{-1} = R_{t,t+1} = (1+r_{t,t+1}) = q_t/q_{t+1}$, equation (11.5.4) can be expressed as

$$\eta_{t+1} = \delta + \left(\frac{r_{t,t+1}}{1-\tau_{kt+1}}\right).$$

The user cost of capital takes into account the rate of taxation of capital earnings, the capital gain or loss from $t$ to $t+1$, and a depreciation cost.[8]

> **[Note 8]**　This is a discrete-time version of a continuous-time formula derived by Hall and Jorgenson (1967).

#### 11.5.3. Household first-order conditions

So long as the no-arbitrage conditions (11.5.2) prevail, households are indifferent about how much capital they hold. Recalling that the one-period utility function is $U(c, 1-n)$, let $U_1 = \frac{\partial U}{\partial c}$ and $U_2 = \frac{\partial U}{\partial 1-n}$ so that $\frac{\partial U}{\partial n} = -U_2$. Then we have that the household's first-order conditions with respect to $c_t, n_t$ are:

$$\beta^t U_{1t} = \mu q_t(1+\tau_{ct}) \tag{11.5.5a}$$

$$\beta^t U_{2t} \leq \mu q_t w_t(1-\tau_{nt}), \quad = \text{ if } n_t < 1, \tag{11.5.5b}$$

where $\mu$ is a nonnegative Lagrange multiplier on the household's budget constraint (11.2.4). Multiplying the price system by a positive scalar simply rescales the multiplier $\mu$, so we are free to choose a numeraire by setting $\mu$ to an arbitrary positive number.

#### 11.5.4. A theory of the term structure of interest rates

Equation (11.5.5a) allows us to solve for $q_t$ as a function of consumption

$$\mu q_t = \beta^t U_{1t}/(1+\tau_{ct}) \tag{11.5.6a}$$

or in the special case that $U(c_t, 1-n_t) = u(c_t)$

$$\mu q_t = \beta^t u'(c_t)/(1+\tau_{ct}). \tag{11.5.6b}$$

In conjunction with the observations made in subsection 11.3, these formulas link the term structure of interest rates to the paths of $c_t, \tau_{ct}$. The government policy $\{g_t, \tau_{ct}, \tau_{nt}, \tau_{kt}, \tau_{ht}\}_{t=0}^{\infty}$ affects the term structure of interest rates directly via $\tau_{ct}$ and indirectly via its impact on the path for $\{c_t\}_{t=0}^{\infty}$.

#### 11.5.5. Firm

Zero-profit conditions for the representative firm impose additional restrictions on equilibrium prices and quantities. The present value of the firm's profits is

$$\sum_{t=0}^{\infty}q_t\left[F(k_t, n_t) - w_t n_t - \eta_t k_t\right].$$

Applying Euler's theorem on linearly homogeneous functions to $F(k,n)$, the firm's present value is:

$$\sum_{t=0}^{\infty}q_t\left[(F_{kt}-\eta_t)k_t + (F_{nt}-w_t)n_t\right].$$

No-arbitrage (or zero-profit) conditions are:

$$\begin{aligned}\eta_t &= F_{kt}\\ w_t &= F_{nt}.\end{aligned} \tag{11.5.7}$$

### 11.6. Computing equilibria

The definition of a competitive equilibrium and the concavity conditions that we have imposed on preferences imply that an equilibrium is a price system $\{q_t, \eta_t, w_t\}$, a budget feasible government policy $\{g_t, \tau_t\} \equiv \{g_t, \tau_{ct}, \tau_{nt}, \tau_{kt}, \tau_{ht}\}$, and an allocation $\{c_t, n_t, k_{t+1}\}$ that solve the system of nonlinear difference equations consisting of (11.2.3), (11.5.2), (11.5.5), and (11.5.7) subject to the initial condition that $k_0$ is given and the terminal condition (11.5.3). In this chapter, we shall simplify things by treating $\{g_t, \tau_t\} \equiv \{g_t, \tau_{ct}, \tau_{nt}, \tau_{kt}\}$ as exogenous and then use $\sum_{t=0}^{\infty}q_t\tau_{ht}$ as a slack variable that we choose to balance the government's budget. We now attack this system of difference equations.

#### 11.6.1. Inelastic labor supply

We'll start with the following special case. (The general case is just a little more complicated, and we'll describe it below.) Set $U(c, 1-n) = u(c)$, so that the household gets no utility from leisure, and set $n = 1$. We define $f(k) = F(k, 1)$ and express feasibility as

$$k_{t+1} = f(k_t) + (1-\delta)k_t - g_t - c_t. \tag{11.6.1}$$

Notice that $F_k(k, 1) = f'(k)$ and $F_n(k, 1) = f(k) - f'(k)k$. Substitute (11.5.5a), (11.5.7), and (11.6.1) into (11.5.2) to get

$$\begin{aligned}&\frac{u'(f(k_t) + (1-\delta)k_t - g_t - k_{t+1})}{(1+\tau_{ct})}\\ &\quad - \beta\frac{u'(f(k_{t+1}) + (1-\delta)k_{t+1} - g_{t+1} - k_{t+2})}{(1+\tau_{ct+1})}\times\\ &\quad \left[(1-\tau_{kt+1})(f'(k_{t+1})-\delta)+1\right] = 0.\end{aligned} \tag{11.6.2}$$

Given the government policy sequences, (11.6.2) is a second-order difference equation in capital. We can also express (11.6.2) as

$$u'(c_t) = \beta u'(c_{t+1})\frac{(1+\tau_{ct})}{(1+\tau_{ct+1})}\left[(1-\tau_{kt+1})(f'(k_{t+1})-\delta)+1\right]. \tag{11.6.3}$$

To compute an equilibrium, we must find a solution of the difference equation (11.6.2) that satisfies two boundary conditions. As mentioned above, one boundary condition is supplied by the given level of $k_0$ and the other by (11.5.3). To determine a particular terminal value $k_{\infty}$, we restrict the path of government policy so that it converges, a way to impose (11.5.3).

#### 11.6.2. The equilibrium steady state

Tax rates and government expenditures serve as forcing functions for the difference equations (11.6.1) and (11.6.3). Let $z_t = \begin{bmatrix}g_t & \tau_{kt} & \tau_{ct}\end{bmatrix}'$ and write (11.6.2) as

$$H(k_t, k_{t+1}, k_{t+2}; z_t, z_{t+1}) = 0. \tag{11.6.4}$$

To allow convergence to a steady state, we assume government policies that are eventually constant, i.e., that satisfy

$$\lim_{t\rightarrow\infty}z_t = z. \tag{11.6.5}$$

When we actually solve our models, we'll set a date $T$ after which all components of the forcing sequences that comprise $z_t$ are constant. A terminal steady-state capital stock $k$ evidently solves

$$H(k, k, k, z, z) = 0. \tag{11.6.6}$$

For our model, we can solve (11.6.6) by hand. In a steady state, (11.6.3) becomes

$$1 = \beta\left[(1-\bar{\tau}_k)(f'(k)-\delta)+1\right].$$

Notice that an eventually constant consumption tax $\bar{\tau}_c$ does not distort $k$ vis-à-vis its value in an economy without distorting taxes. Letting $\beta = \frac{1}{1+\rho}$, we can express the preceding equation as

$$\delta + \frac{\rho}{1-\bar{\tau}_k} = f'(k). \tag{11.6.7}$$

When $\tau_k = 0$, equation (11.6.7) becomes $(\rho+\delta) = f'(k)$, which is a celebrated formula for the so-called “augmented Golden Rule” capital-labor ratio.

When the exogenous sequence $\{g_t\}_{t=0}^{\infty}$ converges, the steady state capital-labor ratio that solves $(\rho+\delta) = f'(k)$ is the asymptotic value of the capital-labor ratio that would be approached by a benevolent planner who chooses $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize $\sum_{t=0}^{\infty}\beta^t u(c_t)$ subject to $k_0$ given and the sequence of constraints $c_t + k_{t+1} + g_t \leq f(k_t) + (1-\delta)k_t$.

#### 11.6.3. Computing the equilibrium path with the shooting algorithm

Having computed the terminal steady state, we are now in a position to apply the shooting algorithm to compute an equilibrium path that starts from an arbitrary initial condition $k_0$, assuming a possibly time-varying path of government policy.[9] The shooting algorithm solves the two-point boundary value problem by searching for an initial $c_0$ that makes the Euler equation (11.6.2) and the feasibility condition (11.2.3) imply that $k_S \approx k$, where $S$ is a finite but large time index meant to approximate infinity and $k$ is the terminal steady value associated with the policy being analyzed. We let $T$ be the value of $t$ after which all components of $z_t$ are constant. Here are the steps of the algorithm.[10]

1. Solve (11.6.4) for the terminal steady-state $k$ that is associated with the permanent policy vector $z$ (i.e., find the solution of (11.6.7)).
2. Select a large time index $S >> T$ and guess an initial consumption rate $c_0$. (A good guess comes from the linear approximation to be described in section 11.10.) Compute $u'(c_0)$ and solve (11.6.1) for $k_1$.
3. For $t = 0$, use (11.6.3) to solve for $u'(c_{t+1})$. Then invert $u'$ and compute $c_{t+1}$. Use (11.6.1) to compute $k_{t+2}$.
4. Iterate on step 3 to compute candidate values $\hat{k}_t$, $t = 1, \ldots, S$.
5. Compute $\hat{k}_S - k$.
6. If $\hat{k}_S > k$, raise $c_0$ and compute a new $\hat{k}_t$, $t = 1, \ldots, S$.
7. If $\hat{k}_S < k$, lower $c_0$.
8. In this way, search for a value of $c_0$ that makes $\hat{k}_S \approx k$.
9. Compute $\sum_{t=0}^{\infty}q_t\tau_{ht}$ that satisfies the government budget constraint at equality.

> **[Note 9]**　We recommend a suite of computer programs called dynare. We have used dynare to execute the numerical experiments described in this chapter. See Barillas, Bhandari, Bigio, Colacito, Juillard, Kitao, Matthes, Sargent, and Shin (2012) for dynare code that performs these and other calculations. See [http://www.dynare.org](http://www.dynare.org).
>
> **[Note 10]**　This algorithm proceeds in the spirit of the invariant-subspace method (implemented via a Schur decomposition) for solving the first-order conditions associated with the optimal linear regulator that we described in section 5.5 of chapter 5.

#### 11.6.4. Other equilibrium quantities

After we solve (11.6.2) for an equilibrium $\{k_t\}$ sequence, we can recover other equilibrium quantities and prices from the following equations:

$$c_t = f(k_t) + (1-\delta)k_t - k_{t+1} - g_t \tag{11.6.8a}$$

$$q_t = \beta^t u'(c_t)/(1+\tau_{ct}) \tag{11.6.8b}$$

$$\eta_t = f'(k_t) \tag{11.6.8c}$$

$$w_t = f(k_t) - k_t f'(k_t) \tag{11.6.8d}$$

$$\bar{R}_{t+1} = \frac{(1+\tau_{ct})}{(1+\tau_{ct+1})}\left[(1-\tau_{kt+1})(f'(k_{t+1})-\delta)+1\right] = \frac{(1+\tau_{ct})}{(1+\tau_{ct+1})}R_{t,t+1} \tag{11.6.8e}$$

$$R_{t,t+1}^{-1} = m_{t,t+1} = \beta\frac{u'(c_{t+1})}{u'(c_t)}\frac{(1+\tau_{ct})}{(1+\tau_{ct+1})} \tag{11.6.8f}$$

$$r_{t,t+1} \equiv R_{t,t+1} - 1 = (1-\tau_{k,t+1})(f'(k_{t+1})-\delta) \tag{11.6.8g}$$

It is convenient to express (11.6.3) as

$$u'(c_t) = \beta u'(c_{t+1})\bar{R}_{t+1} \tag{11.6.8h}$$

or

$$\bar{R}_{t+1}^{-1} = \beta u'(c_{t+1})/u'(c_t).$$

The left side of this equation is the rate which the market and the tax system allow the household to substitute consumption at $t$ for consumption at $t+1$. The right side is the rate at which the household is willing to substitute consumption at $t$ for consumption at $t+1$.

An equilibrium satisfies equations (11.6.8). In the case of constant relative risk aversion (CRRA) utility $u(c) = (1-\gamma)^{-1}c^{1-\gamma}$, $\gamma \geq 1$, (11.6.8h) implies

$$\log\left(\frac{c_{t+1}}{c_t}\right) = \gamma^{-1}\log\beta + \gamma^{-1}\log\bar{R}_{t+1}, \tag{11.6.9}$$

which shows that the log of consumption growth varies directly with $\bar{R}_{t+1}$. Variations in distorting taxes have effects on consumption and investment that are intermediated through this equation, as several experiments below highlight.

#### 11.6.5. Steady-state $\bar{R}$

Using (11.6.7) and formula (11.6.8e), we can determine that the steady state value of $\bar{R}_{t+1}$ is[11]

$$\bar{R}_{t+1} = (1+\rho). \tag{11.6.10}$$

> **[Note 11]**　To compute steady states, we assume that all tax rates and government expenditures are constant from some date $T$ forward.

#### 11.6.6. Lump-sum taxes available

If the government can impose lump-sum taxes, we can implement the shooting algorithm for a specified $g, \tau_k, \tau_c$, solve for equilibrium prices and quantities, and then find an associated value for $q \cdot \tau_h = \sum_{t=0}^{\infty}q_t\tau_{ht}$ that balances the government budget. This calculation treats the present value of lump-sum taxes as a residual that balances the government budget. In calculations presented later in this chapter, we shall assume that lump-sum taxes are available and so shall use this procedure.

#### 11.6.7. No lump-sum taxes available

If lump-sum taxes are not available, then an additional step is required to compute an equilibrium. In particular, we have to ensure that taxes and expenditures are such that the government budget constraint (11.2.5) is satisfied at an equilibrium price system with $\tau_{ht} = 0$ for all $t \geq 0$. Braun (1994) and McGrattan (1994b) accomplish this by employing an iterative algorithm that alters a particular distorting tax until (11.2.5) is satisfied. The idea is first to compute a candidate equilibrium for one arbitrary tax policy with possibly nonzero lump sum taxes, then to check whether the government budget constraint is satisfied. Usually we will find that lump sum taxes must be levied to balance the government budget in this candidate equilibrium. To find an equilibrium with zero lump sum taxes, we can proceed as follows. If the government budget would have have a deficit in present value without lump sum taxes (i.e., if the present value of lump sum taxes is positive in the candidate equilibrium), then either decrease some elements of the government expenditure sequence or increase some elements of the tax sequence and try again. Because there exist so many equilibria, the class of tax and expenditure processes has to be restricted drastically to narrow the search for an equilibrium.[12]

### 11.7. A digression on back-solving

The shooting algorithm takes sequences for $g_t$ and the various tax rates as given and finds paths of the allocation $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ and the price system that solve the system of difference equations formed by (11.6.3) and (11.6.8). Thus, the shooting algorithm views government policy as exogenous and the price system and allocation as endogenous. Sims (1989) proposed another way to solve the growth model that exchanges the roles of some exogenous and endogenous variables. In particular, his back-solving approach takes a path $\{c_t\}_{t=0}^{\infty}$ as given, and then proceeds as follows.

*Step 1:*　Given $k_0$ and sequences for the various tax rates, solve (11.6.3) for a sequence $\{k_{t+1}\}$.

*Step 2:*　Given the sequences for $\{c_t, k_{t+1}\}$, solve the feasibility condition (11.6.8a) for a sequence of government expenditures $\{g_t\}_{t=0}^{\infty}$.

*Step 3:*　Solve formulas (11.6.8b)–(11.6.8e) for an equilibrium price system.

The present model can be used to illustrate other applications of back-solving. For example, we could start with a given process for $\{q_t\}$, use (11.6.8b) to solve for $\{c_t\}$, and proceed as in steps 1 and 2 above to determine processes for $\{k_{t+1}\}$ and $\{g_t\}$, and then finally compute the remaining prices from the as yet unused equations in (11.6.8).

Sims recommended this method because it adopts a flexible or “symmetric” attitude toward exogenous and endogenous variables. Diaz-Giménez, Prescott, Fitzgerald, and Alvarez (1992), Sargent and Smith (1997), and Sargent and Velde (1999) have all used the method. We shall not use it in the remainder of this chapter, but it is a useful method to have in our toolkit.[13]

> **[Note 12]**　See chapter 16 for theories about how to choose taxes in socially optimal ways.
>
> **[Note 13]**　Constantinides and Duffie (1996) used back-solving to reverse engineer a cross-section of endowment processes that, with incomplete markets, would prompt households to consume their endowments at a given stochastic process of asset prices.

### 11.8. Effects of taxes on equilibrium allocations and prices

We use the model to analyze the effects of government expenditure and tax sequences. The household can affect his payments of a *distorting* by altering a decision. The household cannot affect his payments of a *nondistorting* tax. In the present model, $\tau_k, \tau_c, \tau_n$ are distorting taxes and the lump-sum tax $\tau_h$ is nondistorting. We can deduce the following outcomes from (11.6.8) and (11.6.7).

**1. Lump-sum taxes and Ricardian equivalence.**　Suppose that the distorting taxes are all zero and that only lump-sum taxes are used to raise government revenues. Then the equilibrium allocation is identical with one that solves a version of a planning problem in which $g_t$ is taken as an exogenous stream that is deducted from output. To verify this claim, notice that lump-sum taxes appear nowhere in formulas (11.6.8), and that these equations are identical with the first-order conditions and feasibility conditions for a planning problem. The timing of lump-sum taxes is irrelevant because only the present value of taxes $\sum_{t=0}^{\infty}q_t\tau_{ht}$ appears in the budget constraints of the government and the household.

**2. When the labor supply is inelastic, constant $\tau_c$ and $\tau_n$ are not distorting.**　When the labor supply is inelastic, $\tau_n$ is not a distorting tax. A *constant* level of $\tau_c$ is not distorting.

**3. Variations in $\tau_c$ over time are distorting.**　They affect the path of capital and consumption through equation (11.6.8g).

**4. Capital taxation is distorting.**　Constant levels of the capital tax $\tau_k$ are distorting (see (11.6.8g) and (11.6.7)).

### 11.9. Transition experiments with inelastic labor supply

We continue to study the special case with $U(c, 1-n) = u(c)$. Figures 11.9.1 through 11.9.5 apply the shooting algorithm to an economy with $u(c) = (1-\gamma)^{-1}c^{1-\gamma}$, $f(k) = k^{\alpha}$ with parameter values $\alpha = .33, \delta = .2, \beta = .95$ and an initial constant level of $g$ of $.2$. All of the experiments except one to be described in figure 11.9.2 set the critical utility curvature parameter $\gamma = 2$. We initially set all distorting taxes to zero and consider perturbations of them that we describe in the experiments below.

Figures 11.9.1 to 11.9.5 show responses to foreseen once-and-for-all increases in $g$, $\tau_c$, and $\tau_k$, that occur at time $T = 10$, where $t = 0$ is the initial time period. Prices induce effects that precede the policy changes that cause them. We start all of our experiments from an initial steady state that is appropriate for the pre-jump settings of all government policy variables. In each panel, a dashed line displays a value associated with the steady state at the initial constant values of the policy vector. A solid line depicts an equilibrium path under the new policy. It starts from the value that was associated with an initial steady state that prevailed before the policy change at $T = 10$ was announced. *Before* date $t = T = 10$, the response of each variable is entirely due to expectations about future policy changes. *After* date $t = 10$, the response of each variable represents a purely transient response to a new stationary level of the “forcing function” in the form of the exogenous policy variables. That is, before $t = T$, the forcing function is changing as date $T$ approaches; after date $T$, the policy vector has attained its new permanent level, so that the only sources of dynamics are transient.

Discounted *future* values of fiscal variables impinge on current outcomes, where the discount rate in question is endogenous, while departures of the capital stock from its terminal steady-state value set in place a force for it to decay toward its steady state rate at a particular rate. These two forces, discounting of the future and transient decay back toward the terminal steady state, are evident in the experiments portrayed in Figures 11.9.1–11.9.5. In section 11.10.6, we express the decay rate as a function of the key curvature parameter $\gamma$ in the one-period utility function $u(c) = (1-\gamma)^{-1}c^{1-\gamma}$, and we note that the endogenous rate at which future fiscal variables are discounted is tightly linked to that decay rate.

![Figure 11.9.1](../images/chapter11/fig11-9-1-forecast-increase-g.png)

*Figure 11.9.1: Response to foreseen once-and-for-all increase in $g$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, g$. The dashed line is the original steady state.*

![Figure 11.9.4](../images/chapter11/fig11-9-4-increase-tau-c.png)

*Figure 11.9.4: Response to foreseen once-and-for-all increase in $\tau_c$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, \tau_c$.*

![Figure 11.9.2](../images/chapter11/fig11-9-2-increase-g-two-gamma.png)

*Figure 11.9.2: Response to foreseen once-and-for-all increase in $g$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, g$. The dashed lines show the original steady state. The solid lines are for $\gamma=2$, while the dashed-dotted lines are for $\gamma=.2$*

**Foreseen jump in $g_t$.**　Figure 11.9.1 shows the effects of a foreseen permanent increase in $g$ at $t = T = 10$ that is financed by an increase in lump-sum taxes. Although the steady-state value of the capital stock is unaffected (this follows from the fact that $g$ disappears from the steady state version of the Euler equation (11.6.2)), consumers make the capital stock vary over time. If the government consumes more, the household must consume less. The competitive economy sends a signal to consumers that they must consume less in the form of an increase in the stream of lump sum taxes that the government uses to finance the increase in its expenditures. Because consumers care about the present value of lump-sum taxes and are indifferent to their timing, an adverse wealth effect on consumption precedes the actual rise in government expenditures. Consumers choose immediately to increase their saving in response to the adverse wealth effect that they suffer from the increase in lump-sum taxes that finances the permanently higher level of government expenditures. Because the present value of lump-sum taxes jumps immediately, consumption also falls immediately in anticipation of the increase in government expenditures. This leads to a gradual build-up of capital in the dates between 0 and $T$, followed by a gradual fall after $T$. Variation over time in the capital stock helps smooth consumption over time, so that the main force at work is the consumption-smoothing motive featured in Milton Friedman's permanent income theory. The variation over time in $\bar{R}$ reconciles the consumer to a consumption path that is not completely smooth. According to (11.6.9), the gradual increase and then the decrease in capital are inversely related to variations in the gross interest rate that reconcile the household to a consumption path that varies over time.

![Figure 11.9.3](../images/chapter11/fig11-9-3-term-structure-g.png)

*Figure 11.9.3: Response to foreseen once-and-for-all increase in $g$ at $t=10$. From left to right, top to bottom: $c, q, r_{t,t+1}$ and yield curves $r_{t,t+s}$ for $t=0$ (solid line), $t=10$ (dash-dotted line) and $t=60$ (dashed line); term to maturity $s$ is on the $x$ axis for the yield curve, time $t$ for the other panels.*

Figure 11.9.2 compares the responses to a foreseen increase in $g$ at $t = 10$ for two economies, our original economy with $\gamma = 2$, shown in the solid line, and an otherwise identical economy with $\gamma = .2$, shown in the dashed-dotted line. The utility curvature parameter $\gamma$ governs the household's willingness to substitute consumption across time. Lowering $\gamma$ increases the household's willingness to substitute consumption across time. This shows up in the equilibrium outcomes in figure 11.9.2. For $\gamma = .2$, consumption is much less smooth than when $\gamma = 2$, and is closer to being a mirror image of the government expenditure path, staying high until government expenditures rise at $t = 10$. There are much smaller build ups and draw downs of capital, and this leads to smaller fluctuations in $\bar{R}$ and $\eta$. These two experiments reveal the dependence of the strength of both the ‘feedforward’ anticipation effect and the ‘feedback’ transient effect that wears off initial conditions on the magnitude of $\gamma$. We discuss this more later in section 11.10.6 with the aid of equation (11.10.16).

![Figure 11.9.5](../images/chapter11/fig11-9-5-increase-tau-k.png)

*Figure 11.9.5: Response to foreseen increase in $\tau_k$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, \tau_k$. The solid lines depict equilibrium outcomes when $\gamma=2$, the dashed-dotted lines when $\gamma=.2$.*

For $\gamma = 2$ again, figure 11.9.3 describes the response of $q_t$ and the term structure of interest rates to a foreseen increase in $g_t$ at $t = 10$. The second panel on the top compares $q_t$ for the initial steady state with $q_t$ after the increase in $g$ is foreseen at $t = 0$, while the third panel compares the implied short rate $r_t$ computed via the section 11.3 formula $r_{t,t+1} = -\log(q_{t+1}/q_t) = -\log\left[\beta\frac{u'(c_{t+1})}{u'(c_t)}\frac{(1+\tau_{ct})}{(1+\tau_{c,t+1})}\right]$ and the fourth panel reports the term structure of interest rates $r_{t,t+s}$ computed via formula (11.3.3) for $t = 0, 10$ and $t = 60$ in three separate yield curves for those three dates. In this panel, the term to maturity $s$ is on the $x$ axis, while in the other panels, calendar time $t$ is on the $x$ axis. In this model, $q_t = \beta^t c_t^{-\gamma}$ and $r_{t,t+1} = -\log\left[\beta\left(\frac{c_{t+1}}{c_t}\right)^{-\gamma}\right]$, so the term structure of interest rates reflects the equilibrium path for $\{c_t\}_{t=0}^{\infty}$. At $t = 60$, the system has converged to the new steady state and the term structure of interest rates is flat. At $t = 10$, the term structure of interest rates is upward sloping because, as the top left panel showing consumption reveals, the *rate of growth* of consumption is expected to increase over time. At $t = 0$, the term structure of interest rate is ‘U-shaped’, declining until maturity 10, then increasing for longer maturities. This pattern reflects the pattern for consumption growth, which declines at an increasing rate until $t = 10$, then at a decreasing rate after that.

**Foreseen jump in $\tau_c$.**　Figure 11.9.4 portrays the response to a foreseen increase in the consumption tax. As we have remarked, with an inelastic labor supply, the Euler equation (11.6.2) and the other equilibrium conditions show that *constant* consumption taxes do not distort decisions, but that anticipated *changes* in them do. Indeed, (11.6.2) or (11.6.3) indicates that a foreseen increase in $\tau_{ct}$ (i.e., a decrease in $\frac{(1+\tau_{ct})}{(1+\tau_{ct+1})}$) operates like an *increase* in $\tau_{kt}$. Notice that while all variables in Figure 11.9.4 eventually return to their initial steady-state values, the anticipated increase in $\tau_{ct}$ leads to an immediate jump in consumption at time 0, followed by a consumption binge that sends the capital stock downward until the date $t = T = 10$, at which $\tau_{ct}$ rises. The fall in capital causes $\bar{R}$ to rise over time, which via (11.6.9) requires the growth rate of consumption to rise until $t = T$. The jump in $\tau_c$ at $t = T = 10$ causes $\bar{R}$ to be depressed below 1, which via (11.6.9) accounts for the drastic fall in consumption at $t = 10$. From date $t = T$ onward, the effects of the anticipated distortion stemming from the fluctuation in $\tau_{ct}$ are over, and the economy is governed by the transient dynamic response associated with a capital stock that is now below the appropriate terminal steady-state capital stock. From date $T$ onward, capital must rise. That requires austerity: consumption plummets at date $t = T = 10$. As the interest rate gradually falls, consumption grows at a diminishing rate along the path toward the terminal steady state.

**Foreseen jump in $\tau_{kt}$.**　For the two $\gamma$ values 2 and $.2$, Figure 11.9.5 shows the response to a foreseen permanent jump in $\tau_{kt}$ at $t = T = 10$. Because the path of government expenditures is held fixed, the increase in $\tau_{kt}$ is accompanied by a reduction in the present value of lump-sum taxes that leaves the government budget balanced. The increase in $\tau_{kt}$ has effects that precede it. Capital starts declining immediately due to a rise in current consumption and a growing flow of consumption. The after-tax gross rate of return on capital starts rising at $t = 0$ and increases until $t = 9$. It falls precipitously at $t = 10$ (see formula (11.6.8e) because of the foreseen jump in $\tau_k$. Thereafter, $\bar{R}$ rises, as required by the transition dynamics that propel $k_t$ toward its new lower steady state. Consumption is lower in the new steady state because the new lower steady-state capital stock produces less output. Consumption is smoother when $\gamma = 2$ than when $\gamma = .2$. Alterations in $\bar{R}$ accompany effects of the tax increase at $t = 10$ on consumption at earlier and later dates.

So far we have explored consequences of foreseen once-and-for-all changes in government policy. Next we describe some experiments in which there is a foreseen one-time change in a policy variable (a “pulse”).

**Foreseen one-time pulse in $g_{10}$.**　Figure 11.9.6 shows the effects of a foreseen one-time increase in $g_t$ at date $t = 10$ that is financed entirely by alterations in lump sum taxes. Consumption drops immediately, then falls further over time in anticipation of the one-time surge in $g$. Capital is accumulated before $t = 10$. At $t = T = 10$, capital jumps downward because the government consumes it. The reduction in capital is accompanied by a jump in $\bar{R}$ above its steady-state value. The gross return $\bar{R}$ then falls toward its steady rate level and consumption rises at a diminishing rate toward its steady-state value. This experiment highlights what again looks like a version of a permanent income theory response to a foreseen decrease in the resources available for the public to spend (that is what the increase in $g$ is about), with effects that are modified by the general equilibrium adjustments of the gross return $\bar{R}$.

![Figure 11.9.6](../images/chapter11/fig11-9-6-pulse-increase-g.png)

*Figure 11.9.6: Response to foreseen one-time pulse increase in $g$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, g$.*
