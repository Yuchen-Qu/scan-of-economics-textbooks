---
title: "Chapter 12 Recursive Competitive Equilibrium: II"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "510-541"
printed_pages: "471-502"
transcribed: "2026-12-23"
---

## Chapter 12 Recursive Competitive Equilibrium: II

### 12.1. Endogenous aggregate state variable

For pure endowment stochastic economies, chapter 8 described two types of competitive equilibria, one in the style of Arrow and Debreu with markets that convene at time 0 and trade a complete set of history-contingent securities, another with markets that meet each period and trade a complete set of one-period-ahead state-contingent securities called Arrow securities. Though their price systems and trading protocols differ, both types of equilibria support identical equilibrium allocations. Chapter 8 described how to transform the Arrow-Debreu price system into one for pricing Arrow securities. The key step in transforming an equilibrium with time 0 trading into one with sequential trading was to account for how individuals' wealth evolve as time passes in a time 0 trading economy. In a time 0 trading economy, individuals do not make any trades other than those executed in period 0, but the present value of those portfolios change as time passes and as uncertainty gets resolved. So in period $t$ after some history $s^t$, we used the Arrow-Debreu prices to compute the value of an individual's purchased claims to current and future goods net of his outstanding liabilities. We could then show that these wealth levels (and the associated consumption choices) could also be attained in a sequential-trading economy where there are only markets in one-period Arrow securities that reopen in each period.

In chapter 8 we also demonstrated how to obtain a recursive formulation of the equilibrium with sequential trading. This required us to assume that individuals' endowments were governed by a Markov process. Under that assumption we could identify a state vector in terms of which the Arrow securities could be cast. This (aggregate) state vector then became a component of the state vector for each individual's problem. This transformation of price systems is easy in the pure exchange economies of chapter 8 because in equilibrium, the relevant state variable, wealth, is a function solely of the current realization of the exogenous Markov state variable. The transformation is more subtle in economies in which part of the aggregate state is endogenous in the sense that it emerges from the *history* of equilibrium interactions of agents' decisions. In this chapter, we use the basic stochastic growth model (sometimes also called the real business cycle model) as a laboratory for moving from an equilibrium with time 0 trading to a sequential equilibrium with trades of Arrow securities.[1] We also formulate a recursive competitive equilibrium with trading in Arrow securities by using a version of the “Big $K$, little $k$” device that is often used in macroeconomics.

> **[Note 1]**　The stochastic growth model was formulated and fully analyzed by Brock and Mirman (1972). It is a workhorse for studying macroeconomic fluctuations. Kydland and Prescott (1982) used the framework to study quantitatively the importance of persistent technology shocks for business cycle fluctuations. Other researchers have used the stochastic growth model as a point of departure when exploring the implications of injecting various frictions into that otherwise frictionless environment.

### 12.2. The stochastic growth model

Here we spell out the basic ingredients of the stochastic growth model: preferences, endowment, technology, and information. The environment is the same as in chapter 11 except that we now allow for a stochastic technology level. In each period $t\ge0$, there is a realization of a stochastic event $s_t\in S$. Let the history of events up to time $t$ be denoted $s^t=[s_t,s_{t-1},\dots,s_0]$. The unconditional probability of observing a particular sequence of events $s^t$ is given by a probability measure $\pi_t(s^t)$. We write conditional probabilities as $\pi_\tau(s^\tau|s^t)$, which is the probability of observing $s^\tau$ conditional on the realization of $s^t$. In this chapter, we assume that the state $s_0$ in period 0 is nonstochastic, and hence $\pi_0(s_0)=1$ for a particular $s_0\in\mathbf{S}$. We use $s^t$ as a commodity space in which goods are differentiated by histories.

A representative household has preferences over nonnegative streams of consumption $c_t(s^t)$ and leisure $\ell_t(s^t)$ that are ordered by

$$\sum_{t=0}^\infty\sum_{s^t}\beta^t u[c_t(s^t),\ell_t(s^t)]\pi_t(s^t) \tag{12.2.1}$$

where $\beta\in(0,1)$ and $u$ is strictly increasing in its two arguments, twice continuously differentiable, strictly concave, and satisfies the Inada conditions

$$\lim_{c\to0}u_c(c,\ell)=\lim_{\ell\to0}u_\ell(c,\ell)=\infty.$$

In each period, the representative household is endowed with one unit of time that can be devoted to leisure $\ell_t(s^t)$ or labor $n_t(s^t)$:

$$1=\ell_t(s^t)+n_t(s^t). \tag{12.2.2}$$

The only other endowment is a capital stock $k_0$ at the beginning of period 0. The technology is

$$c_t(s^t)+x_t(s^t)\le A_t(s^t)F(k_t(s^{t-1}),n_t(s^t)), \tag{12.2.3a}$$

$$k_{t+1}(s^t)=(1-\delta)k_t(s^{t-1})+x_t(s^t), \tag{12.2.3b}$$

where $F$ is a twice continuously differentiable, constant-returns-to-scale production function with inputs capital $k_t(s^{t-1})$ and labor $n_t(s^t)$, and $A_t(s^t)$ is a stochastic process of Harrod-neutral technology shocks. Outputs are the consumption good $c_t(s^t)$ and the investment good $x_t(s^t)$. In (12.2.3b), the investment good augments a capital stock that is depreciating at the rate $\delta$. Negative values of $x_t(s^t)$ are permissible, which means that the capital stock can be reconverted into the consumption good.

We assume that the production function satisfies standard assumptions of positive but diminishing marginal products,

$$F_i(k,n)>0,\quad F_{ii}(k,n)<0,\quad \text{for } i=k,n;$$

and the Inada conditions,

$$\begin{aligned}&\lim_{k\to0}F_k(k,n)=\lim_{n\to0}F_n(k,n)=\infty, \\ &\lim_{k\to\infty}F_k(k,n)=\lim_{n\to\infty}F_n(k,n)=0.\end{aligned}$$

Since the production function has constant returns to scale, we can define

$$F(k,n)\equiv nf(\hat k)\quad\text{where}\quad \hat k\equiv\frac{k}{n}. \tag{12.2.4}$$

Another property of a linearly homogeneous function $F(k,n)$ is that its first derivatives are homogeneous of degree 0, and thus the first derivatives are functions only of the ratio $\hat k$. In particular, we have

$$F_k(k,n)=\frac{\partial nf(k/n)}{\partial k}=f'(\hat k), \tag{12.2.5a}$$

$$F_n(k,n)=\frac{\partial nf(k/n)}{\partial n}=f(\hat k)-f'(\hat k)\hat k. \tag{12.2.5b}$$

### 12.3. Lagrangian formulation of the planning problem

The planner chooses an allocation $\{c_t(s^t),\ell_t(s^t),x_t(s^t),n_t(s^t),k_{t+1}(s^t)\}_{t=0}^\infty$ to maximize (12.2.1) subject to (12.2.2) and (12.2.3), the initial capital stock $k_0$, and the stochastic process for the technology level $A_t(s^t)$. To solve this planning problem, we form the Lagrangian

$$\begin{aligned}L=&\sum_{t=0}^\infty\sum_{s^t}\beta^t\pi_t(s^t)\{u(c_t(s^t),1-n_t(s^t))\\ &+\mu_t(s^t)[A_t(s^t)F(k_t(s^{t-1}),n_t(s^t))+(1-\delta)k_t(s^{t-1})-c_t(s^t)-k_{t+1}(s^t)]\}\end{aligned}$$

where $\mu_t(s^t)$ is a process of Lagrange multipliers on the technology constraint. First-order conditions with respect to $c_t(s^t)$, $n_t(s^t)$, and $k_{t+1}(s^t)$, respectively, are

$$u_c(s^t)=\mu_t(s^t), \tag{12.3.1a}$$

$$u_\ell(s^t)=u_c(s^t)A_t(s^t)F_n(s^t), \tag{12.3.1b}$$

$$\begin{aligned}u_c(s^t)\pi_t(s^t)=\beta&\sum_{s^{t+1}|s^t}u_c(s^{t+1})\pi_{t+1}(s^{t+1})\\ &\left[A_{t+1}(s^{t+1})F_k(s^{t+1})+(1-\delta)\right],\end{aligned} \tag{12.3.1c}$$

where the summation over $s^{t+1}|s^t$ means that we sum over all possible histories $\tilde s^{t+1}$ such that $\tilde s^t=s^t$.

### 12.4. Time 0 trading: Arrow-Debreu securities

In the style of Arrow and Debreu, we can support the allocation that solves the planning problem by a competitive equilibrium with time 0 trading of a complete set of date- and history-contingent securities. Trades occur among a representative household and two types of representative firms.[2]

> **[Note 2]**　One can also support the allocation that solves the planning problem with a less decentralized setting with only the first of our two types of firms, and in which the decision for making physical investments is assigned to the household. We assign that decision to a second type of firm because we want to price more items, in particular, the capital stock.

We let $[q^0,w^0,r^0,p_{k0}]$ be a price system where $p_{k0}$ is the price of a unit of the initial capital stock, and each of $q^0$, $w^0$, and $r^0$ is a stochastic process of prices for output and for renting labor and capital, respectively, and the time $t$ component of each is indexed by the history $s^t$. A representative household purchases consumption goods from a type I firm and sells labor services to the type I firm that operates the production technology (12.2.3a). The household owns the initial capital stock $k_0$ and at date 0 sells it to a type II firm. The type II firm operates the capital storage technology (12.2.3b), purchases new investment goods $x_t$ from a type I firm, and rents stocks of capital back to the type I firm.

We now describe the problems of the representative household and the two types of firms in the economy with time 0 trading.

#### 12.4.1. Household

The household maximizes

$$\sum_t\sum_{s^t}\beta^t u\left[c_t(s^t),1-n_t(s^t)\right]\pi_t(s^t) \tag{12.4.1}$$

subject to

$$\sum_{t=0}^\infty\sum_{s^t}q_t^0(s^t)c_t(s^t)\le\sum_{t=0}^\infty\sum_{s^t}w_t^0(s^t)n_t(s^t)+p_{k0}k_0. \tag{12.4.2}$$

First-order conditions with respect to $c_t(s^t)$ and $n_t(s^t)$, respectively, are

$$\beta^t u_c(s^t)\pi_t(s^t)=\eta q_t^0(s^t), \tag{12.4.3a}$$

$$\beta^t u_\ell(s^t)\pi_t(s^t)=\eta w_t^0(s^t), \tag{12.4.3b}$$

where $\eta>0$ is a multiplier on the budget constraint (12.4.2).

#### 12.4.2. Firm of type I

The representative firm of type I operates the production technology (12.2.3a) with capital and labor that it rents at market prices. For each period $t$ and each realization of history $s^t$, the firm enters into state-contingent contracts at time 0 to rent capital $k_t^I(s^t)$ and labor services $n_t(s^t)$. The type I firm seeks to maximize

$$\sum_{t=0}^\infty\sum_{s^t}\left\{q_t^0(s^t)\left[c_t(s^t)+x_t(s^t)\right]-r_t^0(s^t)k_t^I(s^t)-w_t^0(s^t)n_t(s^t)\right\} \tag{12.4.4}$$

subject to

$$c_t(s^t)+x_t(s^t)\le A_t(s^t)F\left(k_t^I(s^t),n_t(s^t)\right). \tag{12.4.5}$$

After substituting (12.4.5) into (12.4.4) and invoking (12.2.4), the firm's objective function can be expressed alternatively as

$$\sum_{t=0}^\infty\sum_{s^t}n_t(s^t)\left\{q_t^0(s^t)A_t(s^t)f\left(\hat k_t^I(s^t)\right)-r_t^0(s^t)\hat k_t^I(s^t)-w_t^0(s^t)\right\} \tag{12.4.6}$$

and the maximization problem can then be decomposed into two parts. First, conditional on operating the production technology in period $t$ and history $s^t$, the firm solves for the profit-maximizing capital-labor ratio, denoted $\hat k_t^{I*}(s^t)$. Second, given that capital-labor ratio $\hat k_t^{I*}(s^t)$, the firm determines the profit-maximizing level of its operation by solving for the optimal employment level, denoted $n_t^*(s^t)$.

The firm finds the profit-maximizing capital-labor ratio by maximizing the expression in curly brackets in (12.4.6). The first-order condition with respect to $\hat k_t^I(s^t)$ is

$$q_t^0(s^t)A_t(s^t)f'\left(\hat k_t^I(s^t)\right)-r_t^0(s^t)=0. \tag{12.4.7}$$

At the optimal capital-labor ratio $\hat k_t^{I*}(s^t)$ that satisfies (12.4.7), the firm evaluates the expression in curly brackets in (12.4.6) in order to determine the optimal level of employment $n_t(s^t)$. In particular, $n_t(s^t)$ is optimally set equal to zero or infinity if the expression in curly brackets in (12.4.6) is strictly negative or strictly positive, respectively. However, if the expression in curly brackets is zero in some period $t$ and history $s^t$, the firm would be indifferent to the level of $n_t(s^t)$, since profits are then equal to zero for all levels of operation in that period and state. Here, we summarize the optimal employment decision by using equation (12.4.7) to eliminate $r_t^0(s^t)$ in the expression in curly brackets in (12.4.6);

$$\text{if}\quad \left\{q_t^0(s^t)A_t(s^t)\left[f\left(\hat k_t^{I*}(s^t)\right)-f'\left(\hat k_t^{I*}(s^t)\right)\hat k_t^{I*}(s^t)\right]-w_t^0(s^t)\right\}\quad\begin{cases}<0, & \text{then } n_t^*(s^t)=0;\\ =0, & \text{then } n_t^*(s^t) \text{ is indeterminate};\\ >0, & \text{then } n_t^*(s^t)=\infty.\end{cases} \tag{12.4.8}$$

In an equilibrium, both $k_t^I(s^t)$ and $n_t(s^t)$ are strictly positive and finite, so expressions (12.4.7) and (12.4.8) imply the following equilibrium prices:

$$q_t^0(s^t)A_t(s^t)F_k(s^t)=r_t^0(s^t) \tag{12.4.9a}$$

$$q_t^0(s^t)A_t(s^t)F_n(s^t)=w_t^0(s^t) \tag{12.4.9b}$$

where we have invoked (12.2.5).

#### 12.4.3. Firm of type II

The representative firm of type II operates technology (12.2.3b) to transform output into capital. The type II firm purchases capital at time 0 from the household sector and thereafter invests in new capital, earning revenues by renting capital to the type I firm. It maximizes

$$-p_{k0}k_0^{II}+\sum_{t=0}^\infty\sum_{s^t}\left\{r_t^0(s^t)k_t^{II}(s^{t-1})-q_t^0(s^t)x_t(s^t)\right\} \tag{12.4.10}$$

subject to

$$k_{t+1}^{II}(s^t)=(1-\delta)k_t^{II}(s^{t-1})+x_t(s^t). \tag{12.4.11}$$

Note that the firm's capital stock in period 0, $k_0^{II}$, is bought without any uncertainty about the rental price in that period while the investment in capital for a future period $t$, $k_t^{II}(s^{t-1})$, is conditioned on the realized history $s^{t-1}$. Thus, the type II firm manages the risk associated with technology constraint (12.2.3b) that states that capital must be assembled one period prior to becoming an input for production. In contrast, the type I firm of the previous subsection can choose how much capital $k_t^I(s^t)$ to rent in period $t$ conditioned on history $s^t$.

After substituting (12.4.11) into (12.4.10) and rearranging, the type II firm's objective function can be written as

$$\begin{aligned}k_0^{II}&\left\{-p_{k0}+r_0^0(s_0)+q_0^0(s_0)(1-\delta)\right\}+\sum_{t=0}^\infty\sum_{s^t}k_{t+1}^{II}(s^t)\\ &\cdot\left\{-q_t^0(s^t)+\sum_{s^{t+1}|s^t}\left[r_{t+1}^0(s^{t+1})+q_{t+1}^0(s^{t+1})(1-\delta)\right]\right\},\end{aligned} \tag{12.4.12}$$

where the firm's profit is a linear function of investments in capital. The profit-maximizing level of the capital stock $k_{t+1}^{II}(s^t)$ in expression (12.4.12) is equal to zero or infinity if the associated multiplicative term in curly brackets is strictly negative or strictly positive, respectively. However, for any expression in curly brackets in (12.4.12) that is zero, the firm would be indifferent to the level of $k_{t+1}^{II}(s^t)$, since profits then equal zero for all levels of investment. In an equilibrium, $k_0^{II}$ and $k_{t+1}^{II}(s^t)$ are strictly positive and finite, so each expression in curly brackets in (12.4.12) must equal zero, and hence equilibrium prices must satisfy

$$p_{k0}=r_0^0(s_0)+q_0^0(s_0)(1-\delta), \tag{12.4.13a}$$

$$q_t^0(s^t)=\sum_{s^{t+1}|s^t}\left[r_{t+1}^0(s^{t+1})+q_{t+1}^0(s^{t+1})(1-\delta)\right]. \tag{12.4.13b}$$

#### 12.4.4. Equilibrium prices and quantities

According to equilibrium conditions (12.4.9), each input in the production technology is paid its marginal product, and hence profit maximization of the type I firm ensures an efficient allocation of labor services and capital. But nothing is said about the equilibrium quantities of labor and capital. Profit maximization of the type II firm imposes no-arbitrage restrictions (12.4.13) across prices $p_{k0}$ and $\{r_t^0(s^t),q_t^0(s^t)\}$. But nothing is said about the specific equilibrium value of an individual price. To solve for equilibrium prices and quantities, we turn to the representative household's first-order conditions (12.4.3).

After substituting (12.4.9b) into the household's first-order condition (12.4.3b), we obtain

$$\beta^t u_\ell(s^t)\pi_t(s^t)=\eta q_t^0(s^t)A_t(s^t)F_n(s^t); \tag{12.4.14a}$$

and then by substituting (12.4.13b) and (12.4.9a) into (12.4.3a),

$$\begin{aligned}\beta^t u_c(s^t)\pi_t(s^t)&=\eta\sum_{s^{t+1}|s^t}\left[r_{t+1}^0(s^{t+1})+q_{t+1}^0(s^{t+1})(1-\delta)\right]\\ &=\eta\sum_{s^{t+1}|s^t}q_{t+1}^0(s^{t+1})\left[A_{t+1}(s^{t+1})F_k(s^{t+1})+(1-\delta)\right].\end{aligned} \tag{12.4.14b}$$

Next, we use $q_t^0(s^t)=\beta^t u_c(s^t)\pi_t(s^t)/\eta$ as given by the household's first-order condition (12.4.3a) and the corresponding expression for $q_{t+1}^0(s^{t+1})$ to substitute into (12.4.14a) and (12.4.14b), respectively. This step produces expressions identical to the planner's first-order conditions (12.3.1b) and (12.3.1c), respectively. In this way, we have verified that the allocation in the competitive equilibrium with time 0 trading is the same as the allocation that solves the planning problem.

Given the equivalence of allocations, it is standard to compute the competitive equilibrium allocation by solving the planning problem since the latter problem is a simpler one. We can compute equilibrium prices by substituting the allocation from the planning problem into the household's and firms' first-order conditions. All relative prices are then determined, and in order to pin down absolute prices, we would also have to pick a numeraire. Any such normalization of prices is tantamount to setting the multiplier $\eta$ on the household's present value budget constraint equal to an arbitrary positive number. For example, if we set $\eta=1$, we are measuring prices in units of marginal utility of the time 0 consumption good. Alternatively, we can set $q_0^0(s_0)=1$ by setting $\eta=u_c(s_0)$. We can compute $q_t^0(s^t)$ from (12.4.3a), $w_t^0(s^t)$ from (12.4.3b), and $r_t^0(s^t)$ from (12.4.9a). Finally, we can compute $p_{k0}$ from (12.4.13a) to get $p_{k0}=r_0^0(s_0)+q_0^0(s_0)(1-\delta)$.

#### 12.4.5. Implied wealth dynamics

Even though trades are only executed at time 0 in the Arrow-Debreu market structure, we can study how the representative household's wealth evolves over time. For that purpose, after a given history $s^t$, we convert all prices, wages, and rental rates that are associated with current and future deliveries so that they are expressed in terms of time $t$, history $s^t$ consumption goods, i.e., we change the numeraire:

$$q_\tau^t(s^\tau)\equiv\frac{q_\tau^0(s^\tau)}{q_t^0(s^t)}=\beta^{\tau-t}\frac{u_c(s^\tau)}{u_c(s^t)}\pi_\tau(s^\tau|s^t), \tag{12.4.15a}$$

$$w_\tau^t(s^\tau)\equiv\frac{w_\tau^0(s^\tau)}{q_t^0(s^t)}, \tag{12.4.15b}$$

$$r_\tau^t(s^\tau)\equiv\frac{r_\tau^0(s^\tau)}{q_t^0(s^t)}. \tag{12.4.15c}$$

In chapter 8 we asked the question, what is the implied wealth of a household at time $t$ after history $s^t$ when excluding the endowment stream? Here we ask the same question except that now instead of endowments, we exclude the value of labor. For example, the household's net claim to delivery of goods in a future period $\tau\ge t$, contingent on history $s^\tau$, is given by $[q_\tau^t(s^\tau)c_\tau(s^\tau)-w_\tau^t(s^\tau)n_\tau(s^\tau)]$, as expressed in terms of time $t$, history $s^t$ consumption goods. Thus, the household's wealth, or the value of all its current and future net claims, expressed in terms of the date $t$, history $s^t$ consumption good, is

$$\begin{aligned}\Upsilon_t(s^t)&\equiv\sum_{\tau=t}^\infty\sum_{s^\tau|s^t}\{q_\tau^t(s^\tau)c_\tau(s^\tau)-w_\tau^t(s^\tau)n_\tau(s^\tau)\}\\ &=\sum_{\tau=t}^\infty\sum_{s^\tau|s^t}\{q_\tau^t(s^\tau)[A_\tau(s^\tau)F(k_\tau(s^{\tau-1}),n_\tau(s^\tau))\\ &\qquad+(1-\delta)k_\tau(s^{\tau-1})-k_{\tau+1}(s^\tau)]-w_\tau^t(s^\tau)n_\tau(s^\tau)\}\\ &=\sum_{\tau=t}^\infty\sum_{s^\tau|s^t}\{q_\tau^t(s^\tau)[A_\tau(s^\tau)(F_k(s^\tau)k_\tau(s^{\tau-1})+F_n(s^\tau)n_\tau(s^\tau))\\ &\qquad+(1-\delta)k_\tau(s^{\tau-1})-k_{\tau+1}(s^\tau)]-w_\tau^t(s^\tau)n_\tau(s^\tau)\}\\ &=\sum_{\tau=t}^\infty\sum_{s^\tau|s^t}\{r_\tau^t(s^\tau)k_\tau(s^{\tau-1})+q_\tau^t(s^\tau)[(1-\delta)k_\tau(s^{\tau-1})-k_{\tau+1}(s^\tau)]\}\\ &=r_t^t(s^t)k_t(s^{t-1})+q_t^t(s^t)(1-\delta)k_t(s^{t-1})\\ &\quad+\sum_{\tau=t+1}^\infty\sum_{s^{\tau-1}|s^t}\left\{\sum_{s^\tau|s^{\tau-1}}\left[r_\tau^t(s^\tau)+q_\tau^t(s^\tau)(1-\delta)\right]-q_{\tau-1}^t(s^{\tau-1})\right\}k_\tau(s^{\tau-1})\\ &=\left[r_t^t(s^t)+(1-\delta)\right]k_t(s^{t-1}),\end{aligned} \tag{12.4.16}$$

where the first equality uses the equilibrium outcome that consumption is equal to the difference between production and investment in each period, the second equality follows from Euler's theorem on linearly homogeneous functions,[3] the third equality invokes equilibrium input prices in (12.4.9), the fourth equality is merely a rearrangement of terms, and the final, fifth equality acknowledges that $q_t^t(s^t)=1$ and that each term in curly brackets is zero because of equilibrium price condition (12.4.13b).

> **[Note 3]**　According to Euler's theorem on linearly homogeneous functions, our constant-returns-to-scale production function satisfies
>
> $$F(k,n)=F_k(k,n)k+F_n(k,n)n.$$

### 12.5. Sequential trading: Arrow securities

As in chapter 8, we now demonstrate that sequential trading in one-period Arrow securities provides an alternative market structure that preserves the allocation from the time 0 trading equilibrium. In the production economy with sequential trading, we will also have to include markets for labor and capital services that reopen in each period.

We guess that at time $t$ after history $s^t$, there exist a wage rate $\tilde w_t(s^t)$, a rental rate $\tilde r_t(s^t)$, and Arrow security prices $\tilde Q_t(s_{t+1}|s^t)$. The *pricing kernel* $\tilde Q_t(s_{t+1}|s^t)$ is to be interpreted as follows: $\tilde Q_t(s_{t+1}|s^t)$ gives the price of one unit of time $t+1$ consumption, contingent on the realization $s_{t+1}$ at $t+1$, when the history at $t$ is $s^t$.

#### 12.5.1. Household

At each date $t\ge0$ after history $s^t$, the representative household buys consumption goods $\tilde c_t(s^t)$, sells labor services $\tilde n_t(s^t)$, and trades claims to date $t+1$ consumption, whose payment is contingent on the realization of $s_{t+1}$. Let $\tilde a_t(s^t)$ denote the claims to time $t$ consumption that the household brings into time $t$ in history $s^t$. Thus, the household faces a sequence of budget constraints for $t\ge0$, where the time $t$, history $s^t$ budget constraint is

$$\tilde c_t(s^t)+\sum_{s_{t+1}}\tilde a_{t+1}(s_{t+1},s^t)\tilde Q_t(s_{t+1}|s^t)\le\tilde w_t(s^t)\tilde n_t(s^t)+\tilde a_t(s^t), \tag{12.5.1}$$

where $\{\tilde a_{t+1}(s_{t+1},s^t)\}$ is a vector of claims on time $t+1$ consumption, one element of the vector for each value of the time $t+1$ realization of $s_{t+1}$.

To rule out Ponzi schemes, we must impose borrowing constraints on the household's asset position. We could follow the approach of chapter 8 and compute state-contingent *natural debt limits*, where the counterpart to the earlier present value of the household's endowment stream would be the present value of the household's time endowment. Alternatively, we just impose that the household's indebtedness in any state next period, $-\tilde a_{t+1}(s_{t+1},s^t)$, is bounded by some arbitrarily large constant. Such an arbitrary debt limit works well for the following reason. As long as the household is constrained so that it cannot run a true Ponzi scheme with an unbounded budget constraint, equilibrium forces will ensure that the representative household willingly holds the market portfolio. In the present setting, we can for example set that arbitrary debt limit equal to zero, as will become clear as we go along.

Let $\eta_t(s^t)$ and $\nu_t(s^t;s_{t+1})$ be the nonnegative Lagrange multipliers on the budget constraint (12.5.1) and the borrowing constraint with an arbitrary debt limit of zero, respectively, for time $t$ and history $s^t$. The Lagrangian can then be formed as

$$\begin{aligned}L=&\sum_{t=0}^\infty\sum_{s^t}\left\{\beta^t u(\tilde c_t(s^t),1-\tilde n_t(s^t))\pi_t(s^t)\right.\\ &+\eta_t(s^t)\left[\tilde w_t(s^t)\tilde n_t(s^t)+\tilde a_t(s^t)-\tilde c_t(s^t)-\sum_{s_{t+1}}\tilde a_{t+1}(s_{t+1},s^t)\tilde Q_t(s_{t+1}|s^t)\right]\\ &\left.+\nu_t(s^t;s_{t+1})\tilde a_{t+1}(s^{t+1})\right\},\end{aligned}$$

for a given initial wealth level $\tilde a_0$. In an equilibrium, the representative household will choose interior solutions for $\{\tilde c_t(s^t),\tilde n_t(s^t)\}_{t=0}^\infty$ because of the assumed Inada conditions. The Inada conditions on the utility function ensure that the household will set neither $\tilde c_t(s^t)$ nor $\ell_t(s^t)$ equal to zero, i.e., $\tilde n_t(s^t)<1$. The Inada conditions on the production function guarantee that the household will always find it desirable to supply some labor, $\tilde n_t(s^t)>0$. Given these interior solutions, the first-order conditions for maximizing $L$ with respect to $\tilde c_t(s^t)$, $\tilde n_t(s^t)$ and $\{\tilde a_{t+1}(s_{t+1},s^t)\}_{s_{t+1}}$ are

$$\beta^t u_c(\tilde c_t(s^t),1-\tilde n_t(s^t))\pi_t(s^t)-\eta_t(s^t)=0, \tag{12.5.2a}$$

$$-\beta^t u_\ell(\tilde c_t(s^t),1-\tilde n_t(s^t))\pi_t(s^t)+\eta_t(s^t)\tilde w_t(s^t)=0, \tag{12.5.2b}$$

$$-\eta_t(s^t)\tilde Q_t(s_{t+1}|s^t)+\nu_t(s^t;s_{t+1})+\eta_{t+1}(s_{t+1},s^t)=0, \tag{12.5.2c}$$

for all $s_{t+1}$, $t$, $s^t$. Next, we proceed under the conjecture that the arbitrary debt limit of zero will not be binding, and hence the Lagrange multipliers $\nu_t(s^t;s_{t+1})$ are all equal to zero. After setting those multipliers equal to zero in equation (12.5.2c), the first-order conditions imply the following conditions for the optimal choices of consumption and labor:

$$\tilde w_t(s^t)=\frac{u_\ell(\tilde c_t(s^t),1-\tilde n_t(s^t))}{u_c(\tilde c_t(s^t),1-\tilde n_t(s^t))}, \tag{12.5.3a}$$

$$\tilde Q_t(s_{t+1}|s^t)=\beta\frac{u_c(\tilde c_{t+1}(s^{t+1}),1-\tilde n_{t+1}(s^{t+1}))}{u_c(\tilde c_t(s^t),1-\tilde n_t(s^t))}\pi_t(s^{t+1}|s^t), \tag{12.5.3b}$$

for all $t$, $s^t$, and $s_{t+1}$.

#### 12.5.2. Firm of type I

At each date $t\ge0$ after history $s^t$, a type I firm is a production firm that chooses a quadruple $\{\tilde c_t(s^t),\tilde x_t(s^t),\tilde k_t^I(s^t),\tilde n_t(s^t)\}$ to solve a static optimum problem:

$$\max\left\{\tilde c_t(s^t)+\tilde x_t(s^t)-\tilde r_t(s^t)\tilde k_t^I(s^t)-\tilde w_t(s^t)\tilde n_t(s^t)\right\} \tag{12.5.4}$$

subject to

$$\tilde c_t(s^t)+\tilde x_t(s^t)\le A_t(s^t)F(\tilde k_t^I(s^t),\tilde n_t(s^t)). \tag{12.5.5}$$

The zero-profit conditions are

$$\tilde r_t(s^t)=A_t(s^t)F_k(s^t), \tag{12.5.6a}$$

$$\tilde w_t(s^t)=A_t(s^t)F_n(s^t). \tag{12.5.6b}$$

If conditions (12.5.6) are violated, the type I firm either makes infinite profits by hiring infinite capital and labor, or else it makes negative profits for any positive output level, and therefore shuts down. If conditions (12.5.6) are satisfied, the firm makes zero profits and its size is indeterminate. The firm of type I is willing to produce any quantities of $\tilde c_t(s^t)$ and $\tilde x_t(s^t)$ that the market demands, provided that conditions (12.5.6) are satisfied.

#### 12.5.3. Firm of type II

A type II firm transforms output into capital, stores capital, and earns its revenues by renting capital to the type I firm. Because of the technological assumption that capital can be converted back into the consumption good, we can without loss of generality consider a two-period optimization problem where a type II firm decides how much capital $\tilde k_{t+1}^{II}(s^t)$ to store at the end of period $t$ after history $s^t$ in order to earn a stochastic rental revenue $\tilde r_{t+1}(s^{t+1})\tilde k_{t+1}^{II}(s^t)$ and liquidation value $(1-\delta)\tilde k_{t+1}^{II}(s^t)$ in the following period. The firm finances itself by issuing state-contingent debt to the households, so future income streams can be expressed in today's values by using prices $\tilde Q_t(s_{t+1}|s^t)$. Thus, at each date $t\ge0$ after history $s^t$, a type II firm chooses $\tilde k_{t+1}^{II}(s^t)$ to solve the optimum problem

$$\max_{\tilde k_{t+1}^{II}(s^t)}\left\{-1+\sum_{s_{t+1}}\tilde Q_t(s_{t+1}|s^t)\left[\tilde r_{t+1}(s^{t+1})+(1-\delta)\right]\right\}. \tag{12.5.7}$$

The zero-profit condition is

$$1=\sum_{s_{t+1}}\tilde Q_t(s_{t+1}|s^t)\left[\tilde r_{t+1}(s^{t+1})+(1-\delta)\right]. \tag{12.5.8}$$

The size of the type II firm is indeterminate. So long as condition (12.5.8) is satisfied, the firm breaks even at any level of $\tilde k_{t+1}^{II}(s^t)$. If condition (12.5.8) is not satisfied, either it can earn infinite profits by setting $\tilde k_{t+1}^{II}(s^t)$ to be arbitrarily large (when the right side exceeds the left), or it earns negative profits for any positive level of capital (when the right side falls short of the left), and so chooses to shut down.

#### 12.5.4. Equilibrium prices and quantities

We leave it to the reader to follow the approach taken in chapter 8 to show the equivalence of allocations attained in the sequential equilibrium and the time 0 equilibrium, $\{\tilde c_t(s^t),\tilde \ell_t(s^t),\tilde x_t(s^t),\tilde n_t(s^t),\tilde k_{t+1}(s^t)\}_{t=0}^\infty=\{c_t(s^t),\ell_t(s^t),x_t(s^t),n_t(s^t),k_{t+1}(s^t)\}_{t=0}^\infty$. The trick is to guess that the prices in the sequential equilibrium satisfy

$$\tilde Q_t(s_{t+1}|s^t)=q_{t+1}^t(s^{t+1}), \tag{12.5.9a}$$

$$\tilde w_t(s^t)=w_t^t(s^t), \tag{12.5.9b}$$

$$\tilde r_t(s^t)=r_t^t(s^t). \tag{12.5.9c}$$

The other set of guesses is that the representative household chooses asset portfolios given by $\tilde a_{t+1}(s_{t+1},s^t)=\Upsilon_{t+1}(s^{t+1})$ for all $s_{t+1}$. When showing that the household can afford these asset portfolios together with the prescribed quantities of consumption and leisure, we will find that the required initial wealth is equal to

$$\tilde a_0=[r_0^0(s_0)+(1-\delta)]k_0=p_{k0}k_0,$$

i.e., the household in the sequential equilibrium starts out at the beginning of period 0 owning the initial capital stock, which is then sold to a type II firm at the same competitive price as in the time 0 trading equilibrium.

#### 12.5.5. Financing a type II firm

A type II firm finances purchases of $\tilde k_{t+1}^{II}(s^t)$ units of capital in period $t$ after history $s^t$ by issuing one-period state-contingent claims that promise to pay

$$[\tilde r_{t+1}(s^{t+1})+(1-\delta)]\tilde k_{t+1}^{II}(s^t)$$

consumption goods tomorrow in state $s_{t+1}$. In units of today's time $t$ consumption good, these payouts are worth

$$\sum_{s_{t+1}}\tilde Q_t(s_{t+1}|s^t)\left[\tilde r_{t+1}(s^{t+1})+(1-\delta)\right]\tilde k_{t+1}^{II}(s^t)$$

(by virtue of (12.5.8)). The firm breaks even by issuing these claims. Thus, the firm of type II is entirely owned by its creditor, the household, and it earns zero profits.

Note that the economy's end-of-period wealth as embodied in $\tilde k_{t+1}^{II}(s^t)$ in period $t$ after history $s^t$ is willingly held by the representative household. This follows immediately from fact that the household's desired beginning-of-period wealth next period is given by $\tilde a_{t+1}(s^{t+1})$ and is equal to $\Upsilon_{t+1}(s^{t+1})$, as given by (12.4.16). Thus, the equilibrium prices entice the representative household to enter each future period with a strictly positive net asset level that is equal to the value of the type II firm. We have then confirmed the correctness of our earlier conjecture that the arbitrary debt limit of zero is not binding in the household's optimization problem.

### 12.6. Recursive formulation

Following the approach taken in chapter 8, we have established that the equilibrium allocations are the same in the Arrow-Debreu economy with complete markets at time 0 and in a sequential-trading economy with complete one-period Arrow securities. This finding holds for an arbitrary technology process $A_t(s^t)$, defined as a measurable function of the history of events $s^t$ which in turn are governed by some arbitrary probability measure $\pi_t(s^t)$. At this level of generality, all prices $\{\tilde Q_t(s_{t+1}|s^t),\tilde w_t(s^t),\tilde r_t(s^t)\}$ and the capital stock $k_{t+1}(s^t)$ in the sequential-trading economy depend on the history $s^t$. That is, these objects are time-varying functions of all past events $\{s_\tau\}_{\tau=0}^t$.

In order to obtain a recursive formulation and solution to both the social planning problem and the sequential-trading equilibrium, we make the following specialization of the exogenous forcing process for the technology level.

#### 12.6.1. Technology is governed by a Markov process

Let the stochastic event $s_t$ be governed by a Markov process, $[s\in\mathbf{S},\pi(s'|s),\pi_0(s_0)]$. We keep our earlier assumption that the state $s_0$ in period 0 is nonstochastic and hence $\pi_0(s_0)=1$ for a particular $s_0\in\mathbf{S}$. The sequences of probability measures $\pi_t(s^t)$ on histories $s^t$ are induced by the Markov process via the recursions

$$\pi_t(s^t)=\pi(s_t|s_{t-1})\pi(s_{t-1}|s_{t-2})\ldots\pi(s_1|s_0)\pi_0(s_0).$$

Next, we assume that the aggregate technology level $A_t(s^t)$ in period $t$ is a time-invariant measurable function of its level in the last period and the current stochastic event $s_t$, i.e., $A_t(s^t)=A\left(A_{t-1}(s^{t-1}),s_t\right)$. For example, here we will proceed with the multiplicative version

$$A_t(s^t)=s_tA_{t-1}(s^{t-1})=s_0\,s_1\cdots s_t\,A_{-1},$$

given the initial value $A_{-1}$.

#### 12.6.2. Aggregate state of the economy

The specialization of the technology process enables us to adapt the recursive construction of chapter 8 to incorporate additional components of the state of the economy. Besides information about the current value of the stochastic event $s$, we need to know last period's technology level, denoted $A$, in order to determine current technology level, $sA$, and to forecast future technology levels. This additional element $A$ in the aggregate state vector does not constitute any conceptual change from what we did in chapter 8. We are merely including one more state variable that is a direct mapping from exogenous stochastic events, and it does not depend on any endogenous outcomes.

But we also need to expand the aggregate state vector with an endogenous component of the state of the economy, namely, the beginning-of-period capital stock $K$. Given the new state vector $X\equiv[K\ A\ s]$, we are ready to explore recursive formulations of both the planning problem and the sequential-trading equilibrium. This state vector is a complete summary of the economy's current position. It is all that is needed for a planner to compute an optimal allocation and it is all that is needed for the “invisible hand” to call out prices and implement the first-best allocation as a competitive equilibrium.

We proceed as follows. First, we display the Bellman equation associated with a recursive formulation of the planning problem. Second, we use the same state vector $X$ for the planner's problem as a state vector in which to cast the Arrow securities in a competitive economy with sequential trading. Then we define a competitive equilibrium and show how the prices for the sequential equilibrium are embedded in the decision rules and the value function of the planning problem.

### 12.7. Recursive formulation of the planning problem

We use capital letters $C,N,K$ to denote objects in the planning problem that correspond to $c,n,k$, respectively, in the household's and firms' problems. We shall eventually equate them, but not until we have derived an appropriate formulation of the household's and firms' problems in a recursive competitive equilibrium. The Bellman equation for the planning problem is

$$v(K,A,s)=\max_{C,N,K'}\left\{u(C,1-N)+\beta\sum_{s'}\pi(s'|s)v(K',A',s')\right\} \tag{12.7.1}$$

subject to

$$K'+C\le AsF(K,N)+(1-\delta)K, \tag{12.7.2a}$$

$$A'=As. \tag{12.7.2b}$$

Using the definition of the state vector $X=[K\ A\ s]$, we denote the optimal policy functions as

$$C=\Omega^C(X), \tag{12.7.3a}$$

$$N=\Omega^N(X), \tag{12.7.3b}$$

$$K'=\Omega^K(X). \tag{12.7.3c}$$

Equations (12.7.2b), (12.7.3c), and the Markov transition density $\pi(s'|s)$ induce a transition density $\Pi(X'|X)$ on the state $X$.

For convenience, define the functions

$$U_c(X)\equiv u_c(\Omega^C(X),1-\Omega^N(X)), \tag{12.7.4a}$$

$$U_\ell(X)\equiv u_\ell(\Omega^C(X),1-\Omega^N(X)), \tag{12.7.4b}$$

$$F_k(X)\equiv F_k(K,\Omega^N(X)), \tag{12.7.4c}$$

$$F_n(X)\equiv F_n(K,\Omega^N(X)). \tag{12.7.4d}$$

The first-order conditions for the planner's problem can be represented as[4]

$$U_\ell(X)=U_c(X)AsF_n(X), \tag{12.7.5a}$$

$$1=\beta\sum_{X'}\Pi(X'|X)\frac{U_c(X')}{U_c(X)}[A's'F_K(X')+(1-\delta)]. \tag{12.7.5b}$$

> **[Note 4]**　We are using the envelope condition
>
> $$v_K(K,A,s)=U_c(X)[AsF_k(X)+(1-\delta)].$$

### 12.8. Recursive formulation of sequential trading

We seek a competitive equilibrium with sequential trading of one-period-ahead state-contingent securities (i.e., Arrow securities). To do this, we must use a “Big $K$, little $k$” trick of the type used in chapter 7.

#### 12.8.1. A “Big $K$, little $k$” device

Relative to the setup described in chapter 8, we have augmented the time $t$ state of the economy by both last period's technology level $A_{t-1}$ and the current aggregate value of the endogenous state variable $K_t$. We assume that decision makers act as if their decisions do not affect current or future prices. In a sequential market setting, prices depend on the state, of which $K_t$ is part. Of course, *in the aggregate*, decision makers choose the motion of $K_t$, so that we require a device that makes them ignore this fact when they solve their decision problems (we want them to behave as perfectly competitive price takers, not monopolists). This consideration induces us to carry along both “Big $K$” and “little $k$” in our computations. Big $K$ is an endogenous state variable[5] that is useful for forecasting prices. Big $K$ is a component of the state that agents regard as beyond their control when solving their optimum problems. Values of little $k$ are chosen by firms and consumers. While we distinguish $k$ and $K$ when posing the decision problems of the household and firms, to impose equilibrium we set $K=k$ *after* firms and consumers have optimized.

> **[Note 5]**　More generally, Big $K$ can be a vector of endogenous state variables that impinge on equilibrium prices.

#### 12.8.2. Price system

To decentralize the economy in terms of one-period Arrow securities, we need a description of the aggregate state in terms of which one-period state-contingent payoffs are defined. We proceed by guessing that the appropriate description of the state is the same vector $X$ that constitutes the state for the planning problem. We temporarily forget about the optimal policy functions for the planning problem and focus on a decentralized economy with sequential trading and one-period prices that depend on $X$. We specify *price functions* $r(X),w(X),Q(X'|X)$, that represent, respectively, the rental price of capital, the wage rate for labor, and the price of a claim to one unit of consumption next period when next period's state is $X'$ and this period's state is $X$. (Forgive us for recycling the notation for $r$ and $w$ from the previous sections on the formulation of history-dependent competitive equilibria with commodity space $s^t$.) The prices are all measured in units of this period's consumption good. We also take as given an arbitrary candidate for the law of motion for $K$:

$$K'=G(X). \tag{12.8.1}$$

Equation (12.8.1) together with (12.7.2b) and a given subjective transition density $\hat\pi(s'|s)$ induce a subjective transition density $\hat\Pi(X'|X)$ for the state $X$. For now, $G$ and $\hat\pi(s'|s)$ are arbitrary. We wait until later to impose other equilibrium conditions, including rational expectations in the form of some restrictions on $G$ and $\hat\pi$.

#### 12.8.3. Household problem

The perceived law of motion (12.8.1) for $K$ and the induced transition probabilities $\hat\Pi(X'|X)$ describe the beliefs of a representative household. The Bellman equation of the household is

$$J(a,X)=\max_{c,n,\bar a(X')}\left\{u(c,1-n)+\beta\sum_{X'}J(\bar a(X'),X')\hat\Pi(X'|X)\right\} \tag{12.8.2}$$

subject to

$$c+\sum_{X'}Q(X'|X)\bar a(X')\le w(X)n+a. \tag{12.8.3}$$

Here $a$ represents the wealth of the household denominated in units of current consumption goods and $\bar a(X')$ represents next period's wealth denominated in units of next period's consumption good. Denote the household's optimal policy functions as

$$c=\sigma^c(a,X), \tag{12.8.4a}$$

$$n=\sigma^n(a,X), \tag{12.8.4b}$$

$$\bar a(X')=\sigma^a(a,X;X'). \tag{12.8.4c}$$

Let

$$\bar u_c(a,X)\equiv u_c(\sigma^c(a,X),1-\sigma^n(a,X)), \tag{12.8.5a}$$

$$\bar u_\ell(a,X)\equiv u_\ell(\sigma^c(a,X),1-\sigma^n(a,X)). \tag{12.8.5b}$$

Then we can represent the first-order conditions for the household's problem as

$$\bar u_\ell(a,X)=\bar u_c(a,X)w(X), \tag{12.8.6a}$$

$$Q(X'|X)=\beta\frac{\bar u_c(\sigma^a(a,X;X'),X')}{\bar u_c(a,X)}\hat\Pi(X'|X). \tag{12.8.6b}$$

#### 12.8.4. Firm of type I

Recall from subsection 12.5.2 the static optimum problem of a type I firm in a sequential equilibrium. In the recursive formulation of that equilibrium, the optimum problem of a type I firm can be written as

$$\max_{c,x,k,n}\left\{c+x-r(X)k-w(X)n\right\} \tag{12.8.7}$$

subject to

$$c+x\le AsF(k,n). \tag{12.8.8}$$

The zero-profit conditions are

$$r(X)=AsF_k(k,n), \tag{12.8.9a}$$

$$w(X)=AsF_n(k,n). \tag{12.8.9b}$$

#### 12.8.5. Firm of type II

Recall from subsection 12.5.3 the optimum problem of a type II firm in a sequential equilibrium. In the recursive formulation of that equilibrium, the optimum problem of a type II firm can be written as

$$\max_{k'}k'\left\{-1+\sum_{X'}Q(X'|X)[r(X')+(1-\delta)]\right\}. \tag{12.8.10}$$

The zero-profit condition is

$$1=\sum_{X'}Q(X'|X)[r(X')+(1-\delta)]. \tag{12.8.11}$$

### 12.9. Recursive competitive equilibrium

So far, we have taken the price functions $r(X)$, $w(X)$, $Q(X'|X)$ and the perceived law of motion (12.8.1) for $K'$ and the associated induced state transition probability $\hat\Pi(X'|X)$ as given arbitrarily. We now impose equilibrium conditions on these objects and make them outcomes of the analysis.[6]

> **[Note 6]**　An important function of the rational expectations hypothesis is to remove agents' expectations in the form of $\hat\pi$ and $\hat\Pi$ from the list of free parameters of the model.

When solving their optimum problems, the household and firms take the endogenous state variable $K$ as given. However, we want $K$ to be determined by the equilibrium interactions of households and firms. Therefore, we impose $K=k$ *after* solving the optimum problems of the household and the two types of firms. Imposing equality afterward makes the household and the firms be price takers.

#### 12.9.1. Equilibrium restrictions across decision rules

We shall soon define an equilibrium as a set of pricing functions, a perceived law of motion for the $K'$, and an associated $\hat\Pi(X'|X)$ such that when the firms and the household take these as given, the household's and firms' decision rules *imply* the law of motion for $K$ (12.8.1) after substituting $k=K$ and other market clearing conditions. We shall remove the arbitrary nature of both $G$ and $\hat\pi$ and therefore also $\hat\Pi$ and thereby impose rational expectations.

We now proceed to find the restrictions that this notion of equilibrium imposes across agents' decision rules, the pricing functions, and the perceived law of motion (12.8.1). If the state-contingent debt issued by the type II firm is to match that demanded by the household, we must have

$$\bar a(X')=[r(X')+(1-\delta)]K', \tag{12.9.1a}$$

and consequently beginning-of-period assets in a household's budget constraint (12.8.3) have to satisfy

$$a=[r(X)+(1-\delta)]K. \tag{12.9.1b}$$

By substituting equations (12.9.1) into a household's budget constraint (12.8.3), we get

$$\sum_{X'}Q(X'|X)[r(X')+(1-\delta)]K'=[r(X)+(1-\delta)]K+w(X)n-c. \tag{12.9.2}$$

Next, by recalling equilibrium condition (12.8.11) and the fact that $K'$ is a predetermined variable when entering next period, it follows that the left side of (12.9.2) is equal to $K'$. After also substituting equilibrium prices (12.8.9) into the right side of (12.9.2), we obtain

$$\begin{aligned}K'&=[AsF_k(k,n)+(1-\delta)]K+AsF_n(k,n)n-c\\ &=AsF(K,\sigma^n(a,X))+(1-\delta)K-\sigma^c(a,X),\end{aligned} \tag{12.9.3}$$

where the second equality invokes Euler's theorem on linearly homogeneous functions and equilibrium conditions $K=k$, $N=n=\sigma^n(a,X)$ and $C=c=\sigma^c(a,X)$. To express the right side of equation (12.9.3) solely as a function of the current aggregate state $X=[K\ A\ s]$, we also impose equilibrium condition (12.9.1b)

$$\begin{aligned}K'&=AsF\left(K,\sigma^n([r(X)+(1-\delta)]K,X)\right)\\ &\quad+(1-\delta)K-\sigma^c([r(X)+(1-\delta)]K,X).\end{aligned} \tag{12.9.4}$$

Given the arbitrary perceived law of motion (12.8.1) for $K'$ that underlies the household's optimum problem, the right side of (12.9.4) is the *actual* law of motion for $K'$ that is implied by the household's and firms' optimal decisions. In equilibrium, we want $G$ in (12.8.1) not to be arbitrary but to be an *outcome*. We want to find an equilibrium perceived law of motion (12.8.1). By way of imposing rational expectations, we require that the perceived and actual laws of motion be identical. Equating the right sides of (12.9.4) and the perceived law of motion (12.8.1) gives

$$\begin{aligned}G(X)&=AsF\left(K,\sigma^n([r(X)+(1-\delta)]K,X)\right)\\ &\quad+(1-\delta)K-\sigma^c([r(X)+(1-\delta)]K,X).\end{aligned} \tag{12.9.5}$$

Please remember that the right side of this equation is itself implicitly a function of $G$, so that (12.9.5) is to be regarded as instructing us to find a fixed point equation of a mapping from a perceived $G$ and a price system to an actual $G$. This functional equation requires that the perceived law of motion for the capital stock $G(X)$ equals the actual law of motion for the capital stock that is determined jointly by the decisions of the household and the firms in a competitive equilibrium.

**Definition:** A *recursive competitive equilibrium with Arrow securities* is a price system $r(X)$, $w(X)$, $Q(X'|X)$, a perceived law of motion $K'=G(X)$ and associated induced transition density $\hat\Pi(X'|X)$, a household value function $J(a,X)$, and decision rules $\sigma^c(a,X)$, $\sigma^n(a,x)$, $\sigma^a(a,X;X')$ such that:

**a.**　Given $r(X)$, $w(X)$, $Q(X'|X)$, $\hat\Pi(X'|X)$, the functions $\sigma^c(a,X)$, $\sigma^n(a,X)$, $\sigma^a(a,X;X')$ and the value function $J(a,X)$ solve the household's optimum problem;

**b.**　For all $X$, $r(X)=AF_k\left(K,\sigma^n([r(X)+(1-\delta)]K,X)\right)$, and

$$w(X)=AF_n\left(K,\sigma^n([r(X)+(1-\delta)]K,X)\right);$$

**c.**　$Q(X'|X)$ and $r(X)$ satisfy (12.8.11);

**d.**　The functions $G(X)$, $r(X)$, $\sigma^c(a,X)$, $\sigma^n(a,X)$ satisfy (12.9.5);

**e.**　$\hat\pi=\pi$.

Item a enforces optimization by the household, given the prices it faces and its expectations. Item b requires that the type I firm break even at every capital stock and at the labor supply chosen by the household. Item c requires that the type II firm break even. Market clearing is implicit when item d requires that the perceived and actual laws of motion of capital are equal. Item e and the equality of the perceived and actual $G$ imply that $\hat\Pi=\Pi$. Thus, items d and e impose rational expectations.

#### 12.9.2. Using the planning problem

Rather than directly attacking the fixed point problem (12.9.5) that is the heart of the equilibrium definition, we'll guess a candidate $G$ as well as a price system, then describe how to verify that they form an equilibrium. As our candidate for $G$, we choose the decision rule (12.7.3c) for $K'$ from the planning problem. As sources of candidates for the pricing functions, we again turn to the planning problem and choose:

$$r(X)=AF_k(X), \tag{12.9.6a}$$

$$w(X)=AF_n(X), \tag{12.9.6b}$$

$$Q(X'|X)=\beta\Pi(X'|X)\frac{U_c(X')}{U_c(X)}[A's'F_K(X')+(1-\delta)]. \tag{12.9.6c}$$

In an equilibrium it will turn out that the household's decision rules for consumption and labor supply will match those chosen by the planner:[7]

$$\Omega^C(X)=\sigma^c([r(X)+(1-\delta)]K,X), \tag{12.9.7a}$$

$$\Omega^N(X)=\sigma^n([r(X)+(1-\delta)]K,X). \tag{12.9.7b}$$

> **[Note 7]**　The two functional equations (12.9.7) state restrictions that a recursive competitive equilibrium imposes across the household's decision rules $\sigma$ and the planner's decision rules $\Omega$.

The key to verifying these guesses is to show that the first-order conditions for both types of firms and the household are satisfied at these guesses. We leave the details to an exercise. Here we are exploiting some consequences of the welfare theorems, transported this time to a recursive setting with an endogenous aggregate state variable.

### 12.10. Concluding remarks

The notion of a recursive competitive equilibrium was introduced by Lucas and Prescott (1971) and Mehra and Prescott (1979). The application in this chapter is in the spirit of those papers but differs substantially in details. In particular, neither of those papers worked with Arrow securities, while the focus of this chapter has been to manage an endogenous state vector in terms of which it is appropriate to cast Arrow securities.

### A. The permanent income model revisited

This appendix is a variation on the theme that ‘many single agent models can be reinterpreted as general equilibrium models’.

#### 12.A.1. Reinterpreting the single-agent model

In this appendix, we cast the single-agent linear quadratic permanent income model of section 2.12 of chapter 2 as a competitive equilibrium with time 0 trading of a complete set of history-contingent securities. We begin by reformulating the model in that chapter as a planning problem. The planner has utility functional

$$E_0\sum_{t=0}^\infty\beta^t u(\bar c_t) \tag{12.A.1}$$

where $E_t$ is the mathematical expectation conditioned on the consumer's time $t$ information, $\bar c_t$ is time $t$ consumption, $u(c)=-.5(\gamma-\bar c_t)^2$, and $\beta\in(0,1)$ is a discount factor. The planner maximizes (12.A.1) by choosing a consumption, borrowing plan $\{\bar c_t,b_{t+1}\}_{t=0}^\infty$ subject to the sequence of budget constraints

$$\bar c_t+b_t=R^{-1}b_{t+1}+y_t \tag{12.A.2}$$

where $y_t$ is an exogenous stationary endowment process, $R$ is a constant gross risk-free interest rate, $-R^{-1}b_t\equiv\bar k_t$ is the stock of an asset that bears a risk free one-period gross return of $R$, and $b_0$ is a given initial condition. We assume that $R^{-1}=\beta$ and that the endowment process has the state-space representation

$$z_{t+1}=A_{22}z_t+C_2w_{t+1} \tag{12.A.3a}$$

$$y_t=U_yz_t \tag{12.A.3b}$$

where $w_{t+1}$ is an i.i.d. process with mean zero and identity contemporaneous covariance matrix, $A_{22}$ is a stable matrix, its eigenvalues being strictly below unity in modulus, and $U_y$ is a selection vector that identifies $y$ with a particular linear combination of $z_t$. As shown in chapter 2, the solution of what we now interpret as a planning problem can be represented as the following versions of equations (2.12.9) and (2.12.20), respectively:

$$\bar c_t=(1-\beta)\left[U_y(I-\beta A_{22})^{-1}z_t-R\bar k_t\right] \tag{12.A.4}$$

$$\bar k_{t+1}=\bar k_t+RU_y(I-\beta A_{22})^{-1}(A_{22}-I)z_t. \tag{12.A.5}$$

We can represent the optimal consumption, capital accumulation path compactly as

$$\begin{bmatrix}\bar k_{t+1}\\ z_{t+1}\end{bmatrix}=A\begin{bmatrix}\bar k_t\\ z_t\end{bmatrix}+\begin{bmatrix}0\\ C_2\end{bmatrix}w_{t+1} \tag{12.A.6}$$

$$\bar c_t=S_c\begin{bmatrix}\bar k_t\\ z_t\end{bmatrix} \tag{12.A.7}$$

where the matrices $A,S_c$ can readily be constructed from the solutions and specifications just mentioned. In addition, it is useful to have at our disposal the marginal utility of consumption process $p_t^0\equiv(\gamma-\bar c_t)$, which can be represented as

$$p_t^0(z^t)=S_p\begin{bmatrix}\bar k_t\\ z_t\end{bmatrix} \tag{12.A.8}$$

and where $S_p$ can be constructed easily from $S_c$. Solving equation (12.A.5) recursively shows that $k_{t+1}$ is a function $k_{t+1}(z^t;k_0)$ of history $z^t$. In equation (12.A.8), $\bar k_t$ encodes the history dependence of $p_t^0(z^t)$.

Equations (12.A.6), (12.A.7), (12.A.8) together with the equation $r_t^0=\alpha$ to be explained below turn out to be representations of the equilibrium price system in the competitive equilibrium to which we turn next.

#### 12.A.2. Decentralization and scaled prices

Let $q_t^0(z^t)$ the time 0 price of a unit of time $t$ consumption at history $z^t$. Let $\pi_t(z^t)$ the probability density of the history $z^t$ induced by the state-space representation (12.A.3). Define the adjusted Arrow-Debreu price scaled by discounting and probabilities as

$$p_t^0(z^t)=\frac{q_t^0(z^t)}{\beta^t\pi_t(z^t)}. \tag{12.A.9}$$

We find it convenient to express a representative consumer's problem and a representative firm's problem in terms of these scaled Arrow-Debreu prices.

Evidently, the present value of consumption, for example, can be represented as

$$\begin{aligned}\sum_{t=0}^\infty\sum_{z^t}q_t^0(z^t)c_t(z^t)&=\sum_{t=0}^\infty\sum_{z^t}\beta^t p_t^0(z^t)c_t(z^t)\pi_t(z^t)\\ &=E_0\sum_{t=0}^\infty\beta^t p_t(z^t)c_t(z^t).\end{aligned}$$

Below, it will be convenient for us to represent present values as conditional expectations of discounted sums as is done in the second line.

We let $r_t^0(z^t)$ be the rental rate on capital, again scaled analogously to (12.A.9). Both the consumer and the firm take these processes as given.

The consumer owns and operates the technology for accumulating capital. The consumer owns the endowment process $\{y_t\}_{t=0}^\infty$, which it sells to a firm that operates a production technology. The consumer rents capital to the firm. The firm uses the endowment and capital to produce output that it sells to the consumer at a competitive price. The consumer divides his time $t$ purchases between consumption $c_t$ and gross investment $x_t$.

##### 12.A.2.1. The consumer

Let $\{p_t^0(z^t),r_t^0(z^t)\}_{t=0}^\infty$ be a price system, each component of which takes the form of a ‘scaled Arrow-Debreu price’ (attained by dividing a time-0 Arrow-Debreu price by a discount factor times a probability, as in the previous subsection). The representative consumer's problem is to choose processes $\{c_t,k_{t+1}\}_{t=0}^\infty$ to maximize

$$-.5E_0\sum_{t=0}^\infty\beta^t(\gamma-c_t)^2 \tag{12.A.10}$$

subject to

$$E_0\sum_{t=0}^\infty\beta^t p_t^0(z^t)o_t(z^t)=E_0\sum_{t=0}^\infty\beta^t\left(p_t^0(z^t)y_t+r_t^0(z^t)k_t(z^t)\right) \tag{12.A.11}$$

$$k_{t+1}=(1-\delta)k_t+x_t \tag{12.A.12}$$

$$o_t(z^t)=c_t(z^t)+x_t(z^t) \tag{12.A.13}$$

where $k_0$ is a given initial condition. Here $x_t$ is gross investment and $k_t$ is physical capital owned by the household and rented to firms. The consumer purchases output $o_t=c_t+x_t$ from competitive firms. The consumer sells its endowment $y_t$ and rents its capital $k_t$ to firms at prices $p_t^0(z^t)$ and $r_t^0(z^t)$. Equation (12.A.12) is the law of motion for physical capital, where $\delta\in(0,1)$ is a depreciation rate.

##### 12.A.2.2. The firm

A competitive representative firm chooses processes $\{k_t,c_t,x_t\}_{t=0}^\infty$ to maximize

$$E_0\sum_{t=0}^\infty\beta^t\left\{p_t^0(z^t)o_t(z^t)-p_t^0(z^t)y_t-r_t^0(z^t)k_t\right\} \tag{12.A.14}$$

subject to the physical technology

$$o_t(z^t)=\alpha k_t+y_t(z_t), \tag{12.A.15}$$

where $\alpha>0$. Since the marginal product of capital is $\alpha$, a good guess is that

$$r_t^0(z^t)=\alpha. \tag{12.A.16}$$

#### 12.A.3. Matching equilibrium and planning allocations

We impose the condition

$$\alpha+(1-\delta)=R. \tag{12.A.17}$$

This makes the gross rates of return in investment identical in the planning and decentralized economies. In particular, if we substitute equation (12.A.12) into equation (12.A.15) and remember that $b_t\equiv Rk_t$, we obtain (12.A.2).

It is straightforward to verify that the allocation $\{\bar k_{t+1},\bar c_t\}_{t=0}^\infty$ that solves the planning problem is a competitive equilibrium allocation.

As in chapter 7, we have distinguished between the planning allocation $\{\bar k_{t+1},\bar c_t\}_{t=0}^\infty$ that determines the equilibrium price functions defined in subsection 12.A.1 and the allocation chosen by the representative firm and the representative consumer who face those prices as price takers. This is yet another example of the ‘big K, little k’ device from chapter 7.

#### 12.A.4. Interpretation

As we saw in section 2.12 of chapter 2 and also in representation (12.A.4) (12.A.5) here, what is now *equilibrium* consumption is a random walk. Why, despite his preference for a *smooth* consumption path, does the representative consumer accept fluctuations in his consumption? In the complete markets economy of this appendix, the consumer believes that it is possible for him completely to smooth consumption over time and across histories by purchasing and selling history contingent claims. But at the equilibrium prices facing him, the consumer prefers to tolerate fluctuations in consumption over time and across histories.
