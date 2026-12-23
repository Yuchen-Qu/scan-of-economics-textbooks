---
title: "Chapter 8 Equilibrium with Complete Markets"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "313-339"
printed_pages: "274-300"
transcribed: "2026-12-23"
---

### 8.9. Recursive competitive equilibrium

We have established that equilibrium allocations are the same in the Arrow-Debreu economy with complete markets in dated contingent claims all traded at time 0 and in a sequential-trading economy with a complete set of one-period Arrow securities. This finding holds for arbitrary individual endowment processes $\{y_t^i(s^t)\}_i$ that are measurable functions of the history of events $s^t$, which in turn are governed by some arbitrary probability measure $\pi_t(s^t)$. At this level of generality, the pricing kernels $\tilde{Q}_t(s_{t+1}|s^t)$ and the wealth distributions $\tilde{a}_t(s^t)$ in the sequential-trading economy both depend on the history $s^t$, so both are time-varying functions of all past events $\{s_\tau\}_{\tau=0}^t$. This can make it difficult to formulate an economic model that can be used to confront empirical observations. We want a framework in which economic outcomes are functions of a limited number of “state variables” that summarize the effects of past events and current information. This leads us to make the following specialization of the exogenous forcing processes that facilitates a recursive formulation of the sequential-trading equilibrium.

#### 8.9.1. Endowments governed by a Markov process

Let $\pi(s'|s)$ be a Markov chain with given initial distribution $\pi_0(s)$ and state space $s \in S$. That is, $\text{Prob}(s_{t+1} = s'|s_t = s) = \pi(s'|s)$ and $\text{Prob}(s_0 = s) = \pi_0(s)$. As we saw in chapter 2, the chain induces a sequence of probability measures $\pi_t(s^t)$ on histories $s^t$ via the recursions

$$\pi_t(s^t) = \pi(s_t|s_{t-1})\pi(s_{t-1}|s_{t-2}) \ldots \pi(s_1|s_0)\pi_0(s_0). \tag{8.9.1}$$

In this chapter, we have assumed that trading occurs after $s_0$ has been observed, which we capture by setting $\pi_0(s_0) = 1$ for the initially given value of $s_0$.

Because of the Markov property, the conditional probability $\pi_t(s^t|s^\tau)$ for $t > \tau$ depends only on the state $s_\tau$ at time $\tau$ and does not depend on the history before $\tau$,

$$\pi_t(s^t|s^\tau) = \pi(s_t|s_{t-1})\pi(s_{t-1}|s_{t-2}) \ldots \pi(s_{\tau+1}|s_\tau). \tag{8.9.2}$$

Next, we assume that consumers' endowments in period $t$ are time invariant measurable functions of $s_t$, $y_t^i(s^t) = y^i(s_t)$ for each $i$. All of our previous results continue to hold, but the Markov assumption for $s_t$ imparts further structure to equilibrium prices and quantities.

#### 8.9.2. Equilibrium outcomes inherit the Markov property

Proposition 2 asserted a particular kind of history independence of the equilibrium allocation that prevails under any stochastic process for the endowments. In particular, each individual's consumption is a function only of the current realization of the aggregate endowment and does not depend on the specific history leading to that outcome.[11] Under our present assumption that $y_t^i(s^t) = y^i(s_t)$ for each $i$, it follows immediately that

$$c_t^i(s^t) = \bar{c}^i(s_t). \tag{8.9.3}$$

Substituting (8.9.2) and (8.9.3) into (8.8.6) shows that the pricing kernel in the sequential-trading equilibrium is a function only of the current state,

$$\tilde{Q}_t(s_{t+1}|s^t) = \beta \frac{u_i'(\bar{c}^i(s_{t+1}))}{u_i'(\bar{c}^i(s_t))}\pi(s_{t+1}|s_t) \equiv Q(s_{t+1}|s_t). \tag{8.9.4}$$

After similar substitutions with respect to equation (8.7.5), we can also establish history independence of relative prices in the Arrow-Debreu economy:

PROPOSITION 4: If time $t$ endowments are a function of a Markov state $s_t$, the Arrow-Debreu equilibrium price of date-$t \geq 0$, history $s^t$ consumption goods expressed in terms of date $\tau$ ($0 \leq \tau \leq t$), history $s^\tau$ consumption goods is not history dependent: $q_t^\tau(s^t) = q_k^j(\tilde{s}^k)$ for $j, k \geq 0$ such that $t - \tau = k - j$ and $[s_\tau, s_{\tau+1}, \ldots, s_t] = [\tilde{s}_j, \tilde{s}_{j+1}, \ldots, \tilde{s}_k]$.

Using this proposition, we can verify that both the natural debt limits (8.8.2) and consumers' wealth levels (8.8.1) exhibit history independence,

$$A_t^i(s^t) = \bar{A}^i(s_t), \tag{8.9.5}$$

$$\Upsilon_t^i(s^t) = \bar{\Upsilon}^i(s_t). \tag{8.9.6}$$

The finding concerning wealth levels (8.9.6) conveys a useful insight into how the sequential-trading competitive equilibrium attains the first-best outcome in which no idiosyncratic risk is borne by individual consumers. In particular, each consumer enters every period with a wealth level that is independent of past realizations of his endowment. That is, his past trades have fully insured him against the idiosyncratic outcomes of his endowment. And from that very same insurance motive, the consumer now enters the present period with a wealth level that is a function of the current state $s_t$. It is a state-contingent wealth level that was chosen by the consumer in the previous period $t - 1$, and this wealth will be just sufficient to continue a trading strategy previously designed to insure against future idiosyncratic risks. The optimal holding of wealth is a function of $s_t$ alone because the current state $s_t$ determines the current endowment and the current pricing kernel and contains all information relevant for predicting future realizations of the consumer's endowment process as well as future prices. It can be shown that a consumer especially wants higher wealth levels for those states next period that either make his next period endowment low or more generally signal poor future prospects for its endowment into the more distant future. But aggregate shocks cannot be diversified away. An “invisible hand” uses the pricing kernel $Q(s_t|s_{t-1})$ and cleared markets to coordinate consumers' transactions at time $t - 1$ in such a way that consumers bear only aggregate risk.

> **[Note 11]**　Of course, the equilibrium allocation also depends on the distribution of $\{y_t^i(s^t)\}$ *processes* across agents $i$, as reflected in the relative values of the Lagrange multipliers $\mu_i$.

#### 8.9.3. Recursive formulation of optimization and equilibrium

The fact that the pricing kernel $Q(s'|s)$ and the endowment $y^i(s)$ are both functions only of a Markov state $s$ motivates us to seek a recursive formulation of the consumer's optimization problem. Consumer $i$'s state at time $t$ is its wealth $a_t^i$ and the current realization $s_t$. We seek a pair of optimal policy functions $h^i(a, s)$, $g^i(a, s, s')$ such that the consumer's optimal decisions are

$$c_t^i = h^i(a_t^i, s_t), \tag{8.9.7a}$$

$$a_{t+1}^i(s_{t+1}) = g^i(a_t^i, s_t, s_{t+1}). \tag{8.9.7b}$$

Let $v^i(a, s)$ be the optimal value of consumer $i$'s problem starting from state $(a, s)$; $v^i(a, s)$ is the maximum expected discounted utility that consumer $i$ with current wealth $a$ can attain in state $s$. The Bellman equation for the consumer's problem is

$$v^i(a, s) = \max_{c, \hat{a}(s')} \left\{ u_i(c) + \beta \sum_{s'} v^i[\hat{a}(s'), s']\pi(s'|s) \right\} \tag{8.9.8}$$

where the maximization is subject to the following version of constraint (8.8.3):

$$c + \sum_{s'} \hat{a}(s')Q(s'|s) \leq y^i(s) + a \tag{8.9.9}$$

and also

$$c \geq 0, \tag{8.9.10a}$$

$$-\hat{a}(s') \leq \bar{A}^i(s'), \qquad \forall s'. \tag{8.9.10b}$$

Let the optimum decision rules be

$$c = h^i(a, s), \tag{8.9.11a}$$

$$\hat{a}(s') = g^i(a, s, s'). \tag{8.9.11b}$$

Note that the solution of the Bellman equation implicitly depends on $Q(\cdot|\cdot)$ because it appears in the constraint (8.9.9). In particular, use the first-order conditions for the problem on the right of equation (8.9.8) and the Benveniste-Scheinkman formula and rearrange to get

$$Q(s_{t+1}|s_t) = \frac{\beta u_i'(c_{t+1}^i)\pi(s_{t+1}|s_t)}{u_i'(c_t^i)}, \tag{8.9.12}$$

where it is understood that $c_t^i = h^i(a_t^i, s_t)$ and $c_{t+1}^i = h^i(a_{t+1}^i(s_{t+1}), s_{t+1}) = h^i(g^i(a_t^i, s_t, s_{t+1}), s_{t+1})$.

DEFINITION: A *recursive competitive equilibrium* is an initial distribution of wealth $\vec{a}_0$, a set of borrowing limits $\{\bar{A}^i(s)\}_{i=1}^I$, a pricing kernel $Q(s'|s)$, sets of value functions $\{v^i(a, s)\}_{i=1}^I$, and decision rules $\{h^i(a, s), g^i(a, s, s')\}_{i=1}^I$ such that

**(a)** The state-by-state borrowing constraints satisfy the recursion

$$\bar{A}^i(s) = y^i(s) + \sum_{s'} Q(s'|s)\bar{A}^i(s'|s). \tag{8.9.13}$$

**(b)** For all $i$, given $a_0^i$, $\bar{A}^i(s)$, and the pricing kernel, the value functions and decision rules solve the consumer's problem;

**(c)** For all realizations of $\{s_t\}_{t=0}^\infty$, the consumption and asset portfolios $\{\{c_t^i, \{\hat{a}_{t+1}^i(s')\}_{s'}\}_i\}_t$ implied by the decision rules satisfy $\sum_i c_t^i = \sum_i y^i(s_t)$ and $\sum_i \hat{a}_{t+1}^i(s') = 0$ for all $t$ and $s'$.

We shall use the recursive competitive equilibrium concept extensively in our discussion of asset pricing in chapter 13.

#### 8.9.4. Computing an equilibrium with sequential trading of Arrow-securities

We use example 4 from subsection 8.6.5 to illustrate the following algorithm for computing an equilibrium in an economy with sequential trading of a complete set of Arrow securities:

**1.**　Compute an equilibrium of the Arrow-Debreu economy with time 0 trading.

**2.**　Set the equilibrium allocation for the sequential trading economy to the equilibrium allocation from Arrow-Debreu time 0 trading economy.

**3.**　Compute equilibrium prices from formula (8.9.12) for a Markov economy or the corresponding formula (8.8.8) for a non-Markov economy.

**4.**　Compute debt limits from (8.9.13).

**5.**　Compute portfolios of one-period Arrow securities by first computing implied time $t$, history $s^t$ wealth $\Upsilon_t^i(s^t)$ from (8.8.1) evaluated at the Arrow-Debreu equilibrium prices, then set $a_t^i(s_t) = \Upsilon_t^i(s^t)$.

Applying this procedure to example 4 from section 8.6.5 gives us the price system $Q_0(s_1 = 1|s_0 = 1) = \beta$, $Q_0(s_1 = 0|s_0 = 1) = 0$, $Q_1(s_2 = 1|s_1 = 1) = .5\beta$, $Q_1(s_2 = 0|s_1 = 0) = .5\beta$ and $Q_t(s_{t+1} = 1|s_t = 1) = Q_t(s_{t+1} = 0|s_t = 0) = \beta$ for $t \geq 2$. Also, $\Upsilon_t^i(s^t) = 0$ for $i = 1, 2$ and $t = 0, 1$. For $t \geq 2$, $\Upsilon_t^1(s_t = 1) = \sum_{\tau \geq t}\beta^{\tau-t}[.5 - 1] = \frac{-.5}{1-\beta}$ and $\Upsilon_t^2(s_t = 1) = \sum_{\tau \geq t}\beta^{\tau-t}[.5 - 0] = \frac{.5}{1-\beta}$. Therefore, in period 1, the first consumer trades Arrow securities in amounts $a_2^1(s_2 = 1) = \frac{-.5}{1-\beta}$, $a_2^1(s_2 = 0) = \frac{.5}{1-\beta}$, while the second consumer trades Arrow securities in amounts $a_2^1(s_2 = 1) = \frac{.5}{1-\beta}$, $a_2^1(s_2 = 0) = \frac{-.5}{1-\beta}$ After period 2, the consumers perpetually roll over their debts or assets of either $\frac{.5}{1-\beta}$ or $\frac{-.5}{1-\beta}$.

### 8.10. $j$-step pricing kernel

We are sometimes interested in the price at time $t$ of a claim to one unit of consumption at date $\tau > t$ contingent on the time $\tau$ state being $s_\tau$, *regardless* of the particular history by which $s_\tau$ is reached at $\tau$. We let $Q_j(s'|s)$ denote the $j$-step pricing kernel to be interpreted as follows: $Q_j(s'|s)$ gives the price of one unit of consumption $j$ periods ahead, contingent on the state in that future period being $s'$, given that the current state is $s$. For example, $j = 1$ corresponds to the one-step pricing kernel $Q(s'|s)$.

With markets in all possible $j$-step-ahead contingent claims, the counterpart to constraint (8.8.3), the consumer's budget constraint at time $t$, is

$$c_t^i + \sum_{j=1}^{\infty}\sum_{s_{t+j}} Q_j(s_{t+j}|s_t)z_{t,j}^i(s_{t+j}) \leq y^i(s_t) + a_t^i. \tag{8.10.1}$$

Here $z_{t,j}^i(s_{t+j})$ is consumer $i$'s holdings at the end of period $t$ of contingent claims that pay one unit of the consumption good $j$ periods ahead at date $t+j$, contingent on the state at date $t+j$ being $s_{t+j}$. The consumer's wealth in the next period depends on the chosen asset portfolio and the realization of $s_{t+1}$,

$$a_{t+1}^i(s_{t+1}) = z_{t,1}^i(s_{t+1}) + \sum_{j=2}^{\infty}\sum_{s_{t+j}} Q_{j-1}(s_{t+j}|s_{t+1})z_{t,j}^i(s_{t+j}).$$

The realization of $s_{t+1}$ determines which element of the vector of one-period-ahead claims $\{z_{t,1}^i(s_{t+1})\}$ pays off at time $t+1$, and also the capital gains and losses inflicted on the holdings of longer horizon claims implied by equilibrium prices $Q_j(s_{t+j+1}|s_{t+1})$.

With respect to $z_{t,j}^i(s_{t+j})$ for $j > 1$, use the first-order condition for the problem on the right of (8.9.8) and the Benveniste-Scheinkman formula and rearrange to get

$$Q_j(s_{t+j}|s_t) = \sum_{s_{t+1}} \frac{\beta u_i'[c_{t+1}^i(s_{t+1})]\pi(s_{t+1}|s_t)}{u_i'(c_t^i)}Q_{j-1}(s_{t+j}|s_{t+1}). \tag{8.10.2}$$

This expression, evaluated at the competitive equilibrium consumption allocation, characterizes two adjacent pricing kernels.[12] Together with first-order condition (8.9.12), formula (8.10.2) implies that the kernels $Q_j$, $j = 2, 3, \ldots$, can be computed recursively:

> **[Note 12]**　According to expression (8.9.3), the equilibrium consumption allocation is not history dependent, so that $(c_t^i, \{c_{t+1}^i(s_{t+1})\}_{s_{t+1}}) = (\bar{c}^i(s_t), \{\bar{c}^i(s_{t+1})\}_{s_{t+1}})$. Because marginal conditions hold for all consumers, the characterization of pricing kernels in (8.10.2) holds for any $i$.

$$Q_j(s_{t+j}|s_t) = \sum_{s_{t+1}} Q_1(s_{t+1}|s_t)Q_{j-1}(s_{t+j}|s_{t+1}). \tag{8.10.3}$$

#### 8.10.1. Arbitrage-free pricing

It is useful briefly to describe how arbitrage free pricing theory deduces restrictions on asset prices by manipulating budget sets with redundant assets. We now present an arbitrage argument as an alternative way of deriving restriction (8.10.3) that was established above by using consumers' first-order conditions evaluated at the equilibrium consumption allocation. In addition to $j$-step-ahead contingent claims, we illustrate the arbitrage-free pricing theory by augmenting the trading opportunities in our Arrow securities economy by letting the consumer also trade an ex-dividend Lucas tree. Because markets are already complete, these additional assets are redundant. They have to be priced in a way that leaves the budget set unaltered.[13]

Assume that at time $t$, in addition to purchasing a quantity $z_{t,j}(s_{t+j})$ of $j$-step-ahead claims paying one unit of consumption at time $t+j$ if the state takes value $s_{t+j}$ at time $t+j$, the consumer also purchases $N_t$ units of a stock or Lucas tree. Let the ex-dividend price of the tree at time $t$ be $p(s_t)$. Next period, the tree pays a dividend $d(s_{t+1})$ depending on the state $s_{t+1}$. Ownership of the $N_t$ units of the tree at the beginning of $t+1$ entitles the consumer to a claim on $N_t[p(s_{t+1}) + d(s_{t+1})]$ units of time $t+1$ consumption.[14] As before, let $a_t$ be the wealth of the consumer, apart from his endowment, $y(s_t)$. In this setting, the augmented version of constraint (8.10.1), the consumer's budget constraint, is

$$c_t + \sum_{j=1}^{\infty}\sum_{s_{t+j}} Q_j(s_{t+j}|s_t)z_{t,j}(s_{t+j}) + p(s_t)N_t \leq a_t + y(s_t) \tag{8.10.4a}$$

> **[Note 13]**　That the additional assets are redundant follows from the fact that trading Arrow securities is sufficient to complete markets.

> **[Note 14]**　We calculate the price of this asset using a different method in chapter 13.

and

$$\begin{aligned} a_{t+1}(s_{t+1}) &= z_{t,1}(s_{t+1}) + [p(s_{t+1}) + d(s_{t+1})]N_t \\ &\quad + \sum_{j=2}^{\infty}\sum_{s_{t+j}} Q_{j-1}(s_{t+j}|s_{t+1})z_{t,j}(s_{t+j}). \end{aligned} \tag{8.10.4b}$$

Multiply equation (8.10.4b) by $Q_1(s_{t+1}|s_t)$, sum over $s_{t+1}$, solve for $\sum_{s_{t+1}} Q_1(s_{t+1}|s_t)z_{t,1}(s_t)$, and substitute this expression in (8.10.4a) to get

$$\begin{aligned} &c_t + \left\{ p(s_t) - \sum_{s_{t+1}} Q_1(s_{t+1}|s_t)[p(s_{t+1}) + d(s_{t+1})] \right\} N_t \\ &+ \sum_{j=2}^{\infty}\sum_{s_{t+j}} \left\{ Q_j(s_{t+j}|s_t) - \sum_{s_{t+1}} Q_{j-1}(s_{t+j}|s_{t+1})Q_1(s_{t+1}|s_t) \right\} z_{t,j}(s_{t+j}) \\ &+ \sum_{s_{t+1}} Q_1(s_{t+1}|s_t)a_{t+1}(s_{t+1}) \leq a_t + y(s_t). \end{aligned} \tag{8.10.5}$$

If the two terms in braces are not zero, the consumer can attain unbounded consumption and future wealth by purchasing or selling either the stock (if the first term in braces is not zero) or a state-contingent claim (if any of the terms in the second set of braces is not zero). Therefore, so long as the utility function has no satiation point, in any equilibrium, the terms in the braces must be zero. Thus, we have the arbitrage-free pricing formulas

$$p(s_t) = \sum_{s_{t+1}} Q_1(s_{t+1}|s_t)[p(s_{t+1}) + d(s_{t+1})], \tag{8.10.6a}$$

$$Q_j(s_{t+j}|s_t) = \sum_{s_{t+1}} Q_{j-1}(s_{t+j}|s_{t+1})Q_1(s_{t+1}|s_t). \tag{8.10.6b}$$

These are called *arbitrage-free pricing formulas* because if they were violated, there would exist an *arbitrage*. An arbitrage is defined as a risk-free transaction that earns positive profits.

### 8.11. Term structure of yields on risk-free claims

Assume that we are in the setting of section 8.9. Recall formula (8.9.12) for the price $Q_\tau(s_{t+\tau}|s_t)$ of a $\tau$-period ahead Arrow security in Markov state $s_t$. At time $t$ in Markov state $s_t$, the price of a risk-free claim on one unit of consumption at time $t+\tau$ is[15]

$$p_\tau(s_t) = \sum_{s_{t+\tau}} Q_\tau(s_{t+\tau}|s_t).$$

At time $t$, the “yield to maturity” or just “yield” of a sure claim to one unit of time $t+j$ consumption is the scalar $\rho_\tau(s_t)$ that satisfies

$$p_\tau(s_t) = \exp(-\tau\rho_\tau(s_t))$$

or

$$\rho_\tau(s_t) = -\frac{\log p_\tau(s_t)}{\tau}. \tag{8.11.1}$$

The vector $\rho_\tau(s_t)_{\tau=1}^T$ is called the “term structure of interest rates.” Theories of the term structure of interest rates to be outlined in chapters 13 and 14 seek to explain the evolution of $\rho_\tau(s_t)_{\tau=1}^T$ over time.

#### 8.11.1. Constructing yields

Often prices $p_\tau(s_t)$ are not observed directly because claims to risk-free promises to goods $t+j$ periods ahead are not traded. But when enough distinct *bundles* of such claims are traded, there are ways to estimate the $p_\tau(s_t)$'s by appropriately unbundling a set of bond prices. Here is a brief account of how. Suppose that at time $t$ observations are available on the prices of bonds $i = 1, \ldots, I$. The $i$th bond is a claim to a stream of risk-free claims to $d_{i,t+\tau}$ units of time $t+\tau$ consumption for horizons $\tau = 1, 2, \ldots, T$. Some components of $d_{i,t+\tau}$ can be zero. According to our theory, the observed price $v_{i,t}$ of bond $i$ at $t$ satisfies

$$v_{i,t}(s_t) = \sum_{\tau=1}^{T} d_{i,t+\tau}p_\tau(s_t).$$

> **[Note 15]**　The one-period gross *return* on this risk-free claim on consumption at time $t+\tau$ is risky and equals
>
> $$R_\tau(s_{t+1}, s_t) = \frac{p_{\tau-1}(s_{t+1}) - p_\tau(s_t)}{p_\tau(s_t)}.$$

Represent this equation for our collection of bonds as $i = 1, \ldots, I$ as

$$\begin{bmatrix} v_{1,t} \\ v_{2,t} \\ \vdots \\ v_{I,t} \end{bmatrix} = \begin{bmatrix} d_{1,t+1} & d_{1,t+2} & \cdots & d_{1,t+\tau} \\ d_{2,t+1} & d_{2,t+2} & \cdots & d_{2,t+\tau} \\ \vdots & \vdots & & \vdots \\ d_{I,t+1} & d_{I,t+2} & \cdots & d_{I,t+\tau} \end{bmatrix}\begin{bmatrix} p_1(s_t) \\ p_2(s_t) \\ \vdots \\ p_I(s_t) \end{bmatrix}$$

or

$$V_t = D_tP_t.$$

If we observe $V_t$ and $D_t$, we can recover the prices $P_t$ by applying an appropriate inverse or generalized inverse to each side of this matrix equation. If $I = T$ and $D_t$ is of full rank, we use

$$P_t = D_t^{-1}V_t,$$

while if $I > T$ we use the least squares formula

$$\hat{P}_t = (D_t'D_t)^{-1}D_t'V_t \tag{8.11.2}$$

and if $T > I$ we use the formula

$$\hat{P}_t = D_t'(D_tD_t')^{-1}V_t. \tag{8.11.3}$$

We use formula (8.11.2) when there are too many securities and formula (8.11.3) when there are too few securities relative to the primitive securities whose prices $P_t$ we want to infer. After we have constructed $P_t$ or $\hat{P}_t$, we construct yields from equation (8.11.1).

### 8.12. Recursive version of Pareto problem

At the outset of this chapter, we characterized Pareto optimal allocations. By formulating a Pareto problem recursively, this section gives a preview of things to come in chapters 21 and 24. For this purpose, we consider a special case of the section 8.6.3 example 2 of an economy with a constant aggregate endowment and two types of consumer with $y_t^1 = s_t$, $y_t^2 = 1 - s_t$. We assume that the $s_t$ process is i.i.d., so that $\pi_t(s^t) = \pi(s_t)\pi(s_{t-1}) \cdots \pi(s_0)$. Also, let's assume that $s_t$ has a discrete distribution so that $s_t \in [\bar{s}_1, \ldots, \bar{s}_S]$ with probabilities $\Pi_i = \text{Prob}(s_t = \bar{s}_i)$ where $\bar{s}_{i+1} > \bar{s}_i$ and $\bar{s}_1 \geq 0$ and $\bar{s}_S \leq 1$.

In our recursive formulation, each period a planner delivers a pair of previously promised discounted utility streams by assigning a state-contingent consumption allocation today and a pair of state-contingent promised discounted utility streams starting tomorrow. Both the state-contingent consumption today and the promised discounted utility tomorrow are functions of the initial promised discounted utility levels.

Define $v$ as the expected discounted utility of a type 1 person and $P(v)$ as the maximal expected discounted utility that can be offered to a type 2 person, given that a type 1 person is offered at least $v$. Each of these expected values is to be evaluated before the realization of the state at the initial date.

The Pareto problem is to choose stochastic processes $\{c_t^1(s^t), c_t^2(s^t)\}_{t=0}^\infty$ to maximize $P(v)$ subject to $c_t^1(s^t) + c_t^2(s^t) = 1$ and the utility constraint $\sum_{t=0}^\infty\sum_{s^t}\beta^tu_1(c_t^1(s^t))\pi_t(s^t) \geq v$. In terms of the competitive equilibrium allocation calculated for the section 8.6.3 example 2 economy above, let $\bar{c} = \bar{c}^1$ be the constant consumption allocated to a type 1 person and $1 - \bar{c} = \bar{c}^2$ be the constant consumption allocated to a type 2 person. Since we have shown that the competitive equilibrium allocation is a Pareto optimal allocation, we already know one point on the Pareto frontier $P(v)$. In particular, when a type 1 person is promised $v = u_1(\bar{c})/(1-\beta)$, a type 2 person attains life-time utility $P(v) = u_2(1-\bar{c})/(1-\beta)$.

We can express the discounted values $v$ and $P(v)$ recursively[16] as

$$v = \sum_{s=1}^{S}[u_1(c_s) + \beta w_s]\Pi_i$$

> **[Note 16]**　This is our first example of a 'dynamic program squared'. We call it that because the state variable $v$ that appears in the Bellman equation for $P(v)$ itself satisfies another Bellman equation.

and

$$P(v) = \sum_{s=1}^{S}[u_2(1 - c_s) + \beta P(w_s)]\Pi_s,$$

where $c_s$ is consumption of the type 1 person in state $s$, $w_s$ is the continuation value assigned to the type 1 person in state $s$; and $1 - c_s$ and $P(w_s)$ are the consumption and the continuation value, respectively, assigned to a type 2 person in state $s$. Assume that the continuation values $w_s \in V$, where $V$ is a set of admissible discounted values of utility. In this section, we assume that $V = [u_1(\epsilon)/(1-\beta), u_1(1)/(1-\beta)]$ where $\epsilon \in (0,1)$ is an arbitrarily small number.

In effect, before the realization of the current state, a Pareto optimal allocation offers the type 1 person a state-contingent vector of consumption $c_s$ in state $s$ and a state-contingent vector of continuation values $w_s$ in state $s$, with each $w_s$ itself being a present value of one-period future utilities. In terms of the pair of values $(v, P(v))$, we can express the Pareto problem recursively as

$$P(v) = \max_{\{c_s, w_s\}_{s=1}^S}\sum_{s=1}^{S}[u_2(1 - c_s) + \beta P(w_s)]\Pi_s \tag{8.12.1}$$

where the maximization is subject to

$$\sum_{s=1}^{S}[u_1(c_s) + \beta w_s]\Pi_s \geq v \tag{8.12.2}$$

where $c_s \in [0, 1]$ and $w_s \in V$.

To solve the Pareto problem, form the Lagrangian

$$L = \sum_{s=1}^{S}\Pi_s[u_2(1 - c_s) + \beta P(w_s) + \theta(u_1(c_s) + \beta w_s)] - \theta v$$

where $\theta$ is a Lagrange multiplier on constraint (8.12.2). First-order conditions with respect to $c_s$ and $w_s$, respectively, are

$$-u_2'(1 - c_s) + \theta u_1'(c_s) = 0, \tag{8.12.3a}$$

$$P'(w_s) + \theta = 0. \tag{8.12.3b}$$

The envelope condition is $P'(v) = -\theta$. Thus, (8.12.3b) becomes $P'(w_s) = P'(v)$. But $P(v)$ happens to be strictly concave, so this equality implies $w_s = v$.

Therefore, any solution of the Pareto problem leaves the continuation value $w_s$ independent of the state $s$. Equation (8.12.3a) implies that

$$\frac{u_2'(1 - c_s)}{u_1'(c_s)} = -P'(v). \tag{8.12.4}$$

Since the right side of (8.12.4) is independent of $s$, so is the left side, and therefore $c$ is independent of $s$. And since $v$ is constant over time (because $w_s = v$ for all $s$), it follows that $c$ is constant over time.

Notice from (8.12.4) that $P'(v)$ serves as a relative Pareto weight on the type 1 person. The recursive formulation brings out that, because $P'(w_s) = P'(v)$, the relative Pareto weight remains constant over time and is independent of the realization of $s_t$. The planner imposes complete risk sharing.

In chapter 21, we shall encounter recursive formulations again. Impediments to risk sharing that occur in the form either of enforcement or of information constraints will impel the planner sometimes to make continuation values respond to the current realization of shocks to endowments or preferences.

### 8.13. Concluding remarks

The framework in this chapter serves much of macroeconomics either as foundation or straw man (“benchmark” is a kinder phrase than “straw man”). It is the foundation of extensive literatures on asset pricing and risk sharing. We describe the literature on asset pricing in more detail in chapters 13 and 14. The model also serves as benchmark, or point of departure, for a variety of models designed to confront observations that seem inconsistent with complete markets. In particular, for models with exogenously imposed incomplete markets, see chapters 17 on precautionary saving and 18 on incomplete markets. For models with endogenous incomplete markets, see chapters 21 and 22 on enforcement and information problems. For models of money, see chapters 27 and 28. To take monetary theory as an example, complete markets models assign no role to money because they contain an efficient multilateral trading mechanism, with such extensive netting of claims that no additional asset is required to facilitate bilateral exchanges. Any modern model of money introduces frictions that impede complete markets. Some monetary models (e.g., the cash-in-advance model of Lucas, 1981) impose minimal impediments to complete markets in ways that preserve many of the asset-pricing implications of complete markets models while also activating classical monetary doctrines like the quantity theory of money. The shopping time model of chapter 27 is constructed in a similar spirit. Other monetary models, such as the Townsend turnpike model of chapter 28 or the Kiyotaki-Wright search model of chapter 29, impose more extensive frictions on multilateral exchanges and leave the complete markets model farther behind. Before leaving the complete markets model, we'll put it to work in several of the following chapters.

## Appendices: Departures from key assumptions

The finding that the equilibrium consumption of a consumer depends in a time-invariant way on the aggregate endowment hinges on this chapter's assumptions that there are complete markets and that consumers share the same discount factor and the same probabilities. In appendix A, we show that when consumers have heterogeneous discount factors, equilibrium allocations eventually entail efficient immiseration: at equilibrium prices, less patient consumers choose to consume almost nothing as time approaches infinity. In appendix B, we show that when consumers have heterogeneous beliefs, as time passes equilibrium allocations assign less and less to those with less accurate beliefs. Consumers' asset choices accompany these outcomes in ways that reflect their disparate probability assessments. Appendix C shows that if markets are incomplete, there no longer prevails an inextricable link between either the degree of patience or the accuracy of beliefs and which consumers continue to consume asymptotically. Instead, many things can happen.

### A. Heterogenous discounting

We now modify (8.2.1) to allow for heterogeneous discount factors. Let $\beta_i$ denote the subjective discount factor of consumer $i$, where $1 > \beta_1 \geq \beta_2 \ldots \geq \beta_I > 0$. Counterparts to first-order conditions (8.4.3) for the Pareto problem become

$$\left[\frac{\beta_i}{\beta_1}\right]^t\frac{u_i'(c_t^i(s^t))}{u_1'(c_t^1(s^t))} = \frac{\lambda_1}{\lambda_i}. \tag{8.A.1}$$

These imply that ratios of marginal utilities in an efficient allocation are no longer time invariant. Specifically, let $\lambda_i^t$ be the Pareto weight attached to consumer $i$'s utility in a remainder Pareto problem at date $t$. It is instructive to normalize the weight assigned to the most patient consumer at the value assigned in the initial time $t = 0$ Pareto problem, i.e., $\lambda_1^t = \lambda_1$ for all $t \geq 0$. From expression (8.A.1) we can then infer that the continuation Pareto weight on consumer $i$'s utility satisfies

$$\lambda_i^t = \left[\frac{\beta_i}{\beta_1}\right]^t\lambda_i,$$

where $\lambda_i$ is the weight on consumer $i$'s utility in the initial Pareto problem. For a consumer $i$ with $\beta_i < \beta_1$, $\lambda_i^t$ converges to zero. The most patient type of consumer eventually consumes everything.

### B. Heterogenous beliefs

Instead of our highly restrictive specification (8.2.1), namely,

$$U_i(c^i) = \sum_{t=0}^{\infty}\sum_{s^t}\beta^t u_i[c_t^i(s^t)]\pi_t(s^t),$$

we could follow Debreu (1954, 1959) and impute more general preferences to consumer $i$. We could just posit $I$ distinct preference orderings $U_i(c^i)$. The functions $U_i(c^i)$ could directly specify attitudes about tradeoffs among consumption goods at different times and histories. There is no need to say anything directly about how likely the $s^\infty$ paths are from anyone's point of view, including the planner's. To the Pareto planner, all that matters are the preferences $U_i(c^i)$ of the $I$ consumers and the aggregate resources available at different dates and histories. The outcome of a Pareto problem is an allocation across people for all times and all histories. The theory can be silent about probabilities over histories $\{s^\infty\}$.

We break that silence when we assign probabilities $\pi_t(s^t)$ over histories $s^t$ to someone either inside the model or outside the model. In the body of this chapter, we assigned the same probabilities to all agents inside the model. In particular, when we adopted our restrictive expected utility specification (8.2.1), we imputed a common probability specification $\{\pi_t(s^t)\}$ to all consumers $i = 1, \ldots, I$. At various points in the body of the chapter and in chapters 13 and 14 about asset pricing, we go beyond that to impute the same common probability model shared by agents inside the model both to outside economists and to 'nature'. Nature is also often called the actual history-generating or data-generating mechanism. Imputing common beliefs to everyone inside a model, to nature, and to the author of the model too, is to embrace the “rational expectations hypothesis.” Widely used in macroeconomics, finance, and public finance, this “communism of probability models” assumption imposes substantially more structure than did Debreu. By equating probability distributions across all agents inside a model, nature, and an outside econometrician, the rational expectations hypothesis eliminates parameters that would be required to describe heterogeneous beliefs. In doing this it combines and confounds distinct roles that actual and perceived probabilities $\pi_t(s^t)$ play in influencing not only actual outcomes but also individuals' preferences, and through them, Pareto optimal allocations and competitive equilibrium prices. To indicate some of these conceptually distinct roles, it is useful temporarily to abandon the assumption of common beliefs and to follow Blume and Easley (2006) by considering a setting with disparate beliefs. This will allow us to evaluate Milton Friedman's (1953, p. 22) conjecture that, by redistributing wealth towards people with more accurate beliefs, market forces eventually make outcomes resemble a rational expectations equilibrium.

Thus, suppose that we modify the utility functional (8.2.1) for consumer $i$ to allow for different personal probabilities

$$U_i(c^i) = \sum_{t=0}^{\infty}\sum_{s^t}\beta^t u_i(c_t^i(s^t))\pi_t^i(s^t). \tag{8.B.1}$$

With preferences altered in this way, assume that the planner maximizes the same welfare function $W$ defined in (8.4.1). Then counterparts to first-order conditions (8.4.3) become

$$\frac{\pi_t^i(s^t)}{\pi_t^1(s^t)}\frac{u_i'(c_t^i(s^t))}{u_1'(c_t^1(s^t))} = \frac{\lambda_1}{\lambda_i}. \tag{8.B.2}$$

The likelihood ratios $\pi_t^i(s^t)/\pi_t^1(s^t)$, which are identically unity when there are common beliefs, now influence optimal allocations. For a given vector of time 0 Pareto weights $\{\lambda_i\}_{i=1}^I$, the Pareto planner assigns relatively more consumption to people who place higher probabilities on a date-history pair.

It is useful once again to let $\lambda_t^i(s^t)$ be the Pareto weight attached to consumer $i$'s utility in a remainder or continuation Pareto problem as of date $t$, history $s^t$. A continuation Pareto planner chooses a continuation allocation $\{c_\tau^i(s^\tau); \text{for all } \tau \geq t, s^\tau|s^t\}$, $i = 1, \ldots, I$ to maximize

$$W_t(s^t) = \sum_i \lambda_i^t(s^t)\sum_{\tau=t}^{\infty}\sum_{s^\tau|s^t}\beta^t u_i(c_\tau^i(s^\tau))\pi_\tau^i(s^\tau|s^t).$$

Under heterogenous beliefs, the allocations chosen by every continuation planner equal continuations of the original allocation provided that continuation Pareto weights satisfy

$$\lambda_i^t(s^t) = \left[\frac{\pi_t^i(s^t)}{\pi_t^1(s^t)}\right]\lambda_i.$$

#### 8.B.1. Example: one type's beliefs are closer to the truth

The Pareto problem above does not mention nature's probability specification. But sometimes we want to compute a distribution of consumption implied by (8.B.2) under a probability distribution that we pretend is nature's. We now describe an example that illustrates the principle that the consumer whose probability specification is closest to nature's will eventually consume the entire aggregate endowment.

Suppose that $s_t$ is truly independent and identically distributed and that $\text{Prob}(s_t = s) = \pi(s) > 0$ for all $s \in S$, and $\sum_s \pi(s) = 1$. Consumer $i$ also believes that $s_t$ is independent and identically distributed but with subjective probabilities $\text{Prob}(s_t = s) = \pi^i(s) > 0$ for all $s \in S$, and $\sum_s \pi^i(s) = 1$. The entropy of the actual distribution $\pi$ relative to consumer $i$'s distribution $\pi^i$ is

$$\text{ent}(\pi, \pi^i) = \sum_s \pi(s)\log\left(\frac{\pi(s)}{\pi^i(s)}\right).$$

Relative entropy is a nonnegative function that attains a minimum value of 0 when $\pi^i = \pi$.[17] Relative entropy measures the divergence of probability distribution $\pi^i$ from probability distribution $\pi$.[18]

Let the beliefs of consumer 1 be closer to the truth than those of other consumers, as measured by relative entropy, so that $\text{ent}(\pi, \pi^i) > \text{ent}(\pi, \pi^1) \geq 0$ for all $i > 1$. Under our assumption of i.i.d. uncertainty, first-order conditions (8.B.2) can be written

> **[Note 17]**　To show that relative entropy is a nonnegative function, note that the negative of $\text{ent}(\pi, \pi^i)$ is bounded from above by zero:
>
> $$-\text{ent}(\pi, \pi^i) = \sum_s \pi(s)\log\left(\frac{\pi^i(s)}{\pi(s)}\right) \leq \log\left(\sum_s \pi(s)\frac{\pi^i(s)}{\pi(s)}\right) = \log\left(\sum_s \pi^i(s)\right) = 0,$$
>
> where the weak inequality follows from Jensen's inequality and concavity of the natural log function. Equality holds for $\pi^i = \pi$, and by strict concavity of the log function, $\text{ent}(\pi, \pi^i) > 0$ for all $\pi^i \neq \pi$.

> **[Note 18]**　Relative entropy also governs statistical properties of likelihood ratio tests for discriminating one statistical model from another in large samples.

$$\frac{u_i'(c_t^i(s^t))}{u_1'(c_t^1(s^t))} = \frac{\lambda_1}{\lambda_i}\frac{\Pi_{\tau=0}^t \pi^1(s_\tau)}{\Pi_{\tau=0}^t \pi^i(s_\tau)} = \frac{\lambda_1}{\lambda_i}\frac{\Pi_{\tau=0}^t \dfrac{\pi(s_\tau)}{\pi^i(s_\tau)}}{\Pi_{\tau=0}^t \dfrac{\pi(s_\tau)}{\pi^1(s_\tau)}}, \tag{8.B.3}$$

where the second equality is obtained after multiplying and dividing by $\pi_t(s^t) = \Pi_{\tau=0}^t \pi(s_\tau)$. After taking logarithms and then dividing by $t$, expression (8.B.3) becomes

$$\frac{1}{t}\log\left[\frac{u_i'(c_t^i(s^t))}{u_1'(c_t^1(s^t))}\right] = \frac{1}{t}\log\left(\frac{\lambda_1}{\lambda_i}\right) + \frac{1}{t}\sum_{\tau=0}^{t}\left[\log\left(\frac{\pi(s_\tau)}{\pi^i(s_\tau)}\right) - \log\left(\frac{\pi(s_\tau)}{\pi^1(s_\tau)}\right)\right].$$

Since the log likelihood ratios $\log\left(\frac{\pi(s_\tau)}{\pi^i(s_\tau)}\right)$ are independent and identically distributed random variables, by the law of large numbers

$$\frac{1}{t}\sum_{\tau=0}^{t}\log\left(\frac{\pi(s_\tau)}{\pi^i(s_\tau)}\right) \to \sum_s \pi(s)\log\left(\frac{\pi(s)}{\pi^i(s)}\right) = \text{ent}(\pi, \pi^i).$$

Consequently,

$$\frac{1}{t}\log\left[\frac{u_i'(c_t^i(s^t))}{u_1'(c_t^1(s^t))}\right] \to \text{ent}(\pi, \pi^i) - \text{ent}(\pi, \pi^1) > 0, \tag{8.B.4}$$

so the strictly positive right side implies that the ratio of marginal utilities diverges to $+\infty$ for all $i > 1$. Since the marginal utility in the denominator is bounded below because of the finite aggregate endowment, we conclude that the marginal utility of consumer $i$ goes to infinity and hence $\lim_t c_t^i(s^t) \to 0$.

This example is a special case of Blume and Easley's (2006) more general proposition that in the limit as $t \to +\infty$, the consumer with beliefs closest to the truth, as measured by relative entropy, receives the entire allocation.

#### 8.B.2. Equilibrium prices reflect beliefs

Do competitive equilibrium prices “accurately reflect available information?” If “accurately” means “embed correct probability assessments,” the theory presented in this appendix answers “no, not at first, but yes asymptotically”. The “yes asymptotically” answer formalizes Milton Friedman's assertion that competition and survival of the fittest will eventually align the personal beliefs reflected in competitive equilibrium prices of risky securities with the objective probabilities that generate the data.

#### 8.B.3. Mispricing?

In our example, what drives the divergence outcome is that the consumer with the less accurate beliefs “pays too much” when buying insurance and “accepts too little” when selling insurance. The inexorable working of the law of large numbers eventually transfers more and more wealth to consumers with more accurate beliefs.

#### 8.B.4. Learning

While we have presented simple examples in which agents don't learn about probabilities, the same basic force continues to drive outcomes when consumers can learn. Thus, Blume and Easley (2006) presented richer examples with heterogeneous beliefs across agents who update using Bayes' rule. Blume and Easley's analysis covers cases in which the sole source of heterogeneity is that different Bayesian agents have different priors. They construct examples in which agents with either a looser or a less accurate prior receive equilibrium allocations that approach zero asymptotically. Relative entropies again play a key role.

#### 8.B.5. Role of complete markets

In the body of this chapter, we showed that Pareto optimal consumption allocations are competitive equilibrium allocations for two alternative trading structures with complete markets, one with trading of many securities only at time 0, and another with trading each period $t \geq 0$ of far fewer one-period securities. In studying these structures, we maintained the homogeneous beliefs of preference specification (8.2.1). Equivalence of Pareto optimal allocations to competitive equilibrium allocations also applies to the heterogenous beliefs setting of this appendix.

The assertions about limiting allocations that we have made in this appendix all come from manipulating first-order condition (8.B.2) for our Pareto problem. These assertions about outcomes in complete markets economies don't carry over to incomplete market economies, for example, of the type to be analyzed in chapter 18. Indeed, there exist examples of incomplete markets economies in which the consumption of the consumer with *less* accurate beliefs grows over time.[19]

> **[Note 19]**　See Blume and Easley (2006) and Cogley, Sargent, and Tsyrennikov (2014).

### C. Incomplete markets

Beker and Chattopadhyay (2010) analyze infinite horizon economies with two consumers, one good, and incomplete markets. So long as an equilibrium remains effectively constrained by market incompleteness, Beker and Chattopadhyay prove that either (a) the consumption of both consumers is arbitrarily close to zero infinitely often, or (b) the consumption of one consumer converges to zero. The result prevails whether or not beliefs are heterogeneous. Moreover, a consumer whose consumption eventually vanishes can be marginally more patient or have more accurate beliefs than another consumer whose consumption remains positive. These outcomes stand in contrast to those with complete markets, as illustrated by an example to be presented in section 8.C.2.

To attain an outcome in which both consumers' consumptions remain positive, Beker and Chattopadhyay show that it is sufficient to assume that individuals' endowments are uniformly positive and governed by a Markov process. Imposition of a uniform bound on the value of a consumer's debt prevents a consumer's consumption from vanishing: even the most unfortunate run of low endowments will eventually be interrupted by lucky draws of higher endowments that had not earlier been fully mortgaged to support past consumption.[20]

A possible limitation of by Beker and Chattopadhyay's analysis is that they assumed that equilibrium outcomes are such that consumers' Euler equations always hold with equality. But in an incomplete-market economy in which Ponzi schemes are ruled out by imposing ad hoc borrowing limits, a consumer's Euler equation will occasionally hold as a strict inequality (see chapter 17).

To assure that Euler equations always hold with equality in an equilibrium, we recommend loosening borrowing limits as much as possible by imposing *natural debt limits*. As discussed in chapter 18, natural debt limits in an incomplete-market economy depend on worst-case scenarios, i.e., they require that if a worst possible state were to last forever, a consumer would be able to service debt set at his natural debt limit by setting consumption identically to zero forever. Under our maintained assumption that preferences satisfy an Inada condition that asserts that the marginal utility of consumption becomes infinite when consumption goes to zero, it follows that a consumer will always choose debt to be strictly less than his natural debt limit, making the Euler equation hold with equality always.

#### 8.C.1. An example economy

There are two types of consumers in equal numbers, so we refer to one representative consumer for each type, indexed by $i = 1, 2$. Agent $i$ has preferences ordered by

$$U_i(c^i) = \sum_{t=0}^{\infty}\sum_{s^t}\beta_i^t u_i[c_t^i(s^t)]\pi_t^i(s^t), \tag{8.C.1}$$

where $u_1(c) = c^{1-\gamma}/(1-\gamma)$, for $\gamma \in (0, 1)$ and $\gamma > 1$, and $u_2(c) = \ln(c)$. For all $t \geq 0$, and all $s^t$ the true probabilities $\pi_t(s^t) > 0$ and the subjective probabilities $\pi_t^i(s^t) > 0$ for all $i$. The aggregate endowment is always strictly positive and stochastic: for all $t \geq 0$ and all $s^t$, $Y_t(s^t) > 0$; and there exist $s^{t+1}|s^t$ and $\tilde{s}^{t+1}|s^t$ such that $Y_{t+1}(s^{t+1}) \neq Y_{t+1}(\tilde{s}^{t+1})$. Agent 2 receives the

> **[Note 20]**　Finding that nobody's consumption asymptotically vanishes in an incomplete-market economy with Markov endowments is reassuring for the way we compute stationary equilibria in the class of so-called Bewley models of chapter 18.

entire aggregate endowment in the initial period 0, but nothing there afterwards: $(y_0^1(s^0), y_0^2(s^0)) = (0, Y_0(s^0))$ and $(y_t^1(s^t), y_t^2(s^t)) = (Y_t(s^t), 0)$ for all $t > 0$ and all $s^t$.

Agents sequentially trade a single one-period asset available in zero net supply having exogenous gross payoffs $\mu_{t+1}(s^{t+1}) > 0$ for all $t \geq 0$ and all $s^{t+1}$. One unit of the asset acquired in period $t$ at history $s^t$ bears gross payoff $\mu_{t+1}(s_{t+1}, s^t)$ at $t+1$ when state $s_{t+1}$ is realized. Let $b_{t+1}^i(s^t)$ denote the quantity of the single asset purchased (or sold, if the quantity is negative) by consumer $i$ at an equilibrium price $p_t(s^t)$. The one-period budget constraint of consumer $i$ is

$$c_t^i(s^t) + p_t(s^t)b_{t+1}^i(s^t) \leq a_t^i(s^t), \tag{8.C.2}$$

where $a_t^i(s^t)$ is consumer $i$'s accumulated wealth at the beginning of period $t$, history $s^t$, including his endowment (this differs from our definition of $a_t^i(s^t)$ in the body of this chapter that excluded current period's endowment), i.e.,

$$a_t^i(s^t) = \mu_t(s^t)b_t^i(s^{t-1}) + y_t^i(s^t). \tag{8.C.3}$$

Agent $i$'s choice of asset $b_{t+1}^i(s^t)$ satisfies an Euler equation

$$p_t(s^t) = \beta_i\frac{\sum_{s^{t+1}|s^t}\pi_{t+1}^i(s^{t+1}|s^t)\mu_{t+1}(s^{t+1})[c_{t+1}^i(s^{t+1})]^{-\gamma}}{[c_t^i(s^t)]^{-\gamma}}, \tag{8.C.4}$$

with preference parameter $\gamma > 0$ for consumer 1 and $\gamma = 1$ for consumer 2.

Agent 2's logarithmic utility function and the fact that his sole endowment is received at time 0 imply that consumer 2's decision rules are[21]

$$c_t^2(s^t) = (1 - \beta_2)a_t^2(s^t), \tag{8.C.5a}$$

> **[Note 21]**　We guess, and then verify, that consumer 2's value function takes the form $v_t(a_t^2(s^t), s^t) = \ln[a_t^2(s^t)]/(1 - \beta_2) + \hat{v}_t(s^t)$, i.e., the value function can be decomposed into two additively separable terms. The consumer can exert control over wealth in the first term, while the second term is a function of prices that are taken as given by the consumer. The Bellman equation, with our guess of the value function, becomes
>
> $$v_t(a_t^2(s^t), s^t) = \max_{b_{t+1}^2(s^t)}\left\{\ln\left[a_t^2(s^t) - p_t(s^t)b_{t+1}^2(s^t)\right] + \beta_2\sum_{s^{t+1}|s^t}\pi_{t+1}^2(s^{t+1}|s^t)\left(\frac{\ln\left[\mu_{t+1}(s^{t+1})b_{t+1}^2(s^t)\right]}{1 - \beta_2} + \hat{v}_{t+1}(s^{t+1})\right)\right\}, \tag{$\star$}$$
>
> where the budget constraint (8.C.2) and the law of motion for wealth (8.C.3) are substituted into the utility function and the next period's value function, respectively. Taking a first-order condition with respect to $b_{t+1}^2(s^t)$ and rearranging, yields asset decision rule (8.C.5b), which after substituted into budget constraint (8.C.2), yields consumption decision rule (8.C.5a). Next, we substitute this optimal choice into the right side of $(\star)$, and rearrange,
>
> $$\begin{aligned} v_t(a_t^2(s^t), s^t) &= \frac{\ln[a_t^2(s^t)]}{1 - \beta_2} + \ln(1 - \beta_2) + \beta_2\sum_{s^{t+1}|s^t}\pi_{t+1}^2(s^{t+1}|s^t) \\ &\quad \cdot\left(\frac{1}{1 - \beta_2}\ln\left[\beta_2\frac{\mu_{t+1}(s^{t+1})}{p_t(s^t)}\right] + \hat{v}_{t+1}(s^{t+1})\right) \equiv \frac{\ln[a_t^2(s^t)]}{1 - \beta_2} + \hat{v}_t(s^t), \end{aligned}$$
>
> which is the form of value function that we had conjectured. Another way to demonstrate the optimality of decision rules (8.C.5), is to consider the corresponding finite-horizon problem and recursively, compute time-dependent value functions as well as decision rules. As the remainder problem goes to infinity, the decision rules can be shown to converge to (8.C.5).

$$b_{t+1}^2(s^t) = \beta_2a_t^2(s^t)/p_t(s^t), \tag{8.C.5b}$$

so consumer 2 consumes a constant fraction $(1 - \beta_2)$ of his beginning-of-period wealth and saves the rest. Substituting decision rule (8.C.5a) for next period's consumption $c_{t+1}^2(s^{t+1})$ in consumer 2's Euler equation (8.C.4) and invoking the law of motion for wealth in (8.C.3) gives

$$\begin{aligned} p_t(s^t) &= \beta_2\frac{\sum_{s^{t+1}|s^t}\pi_{t+1}^2(s^{t+1}|s^t)\mu_{t+1}(s^{t+1})[(1 - \beta_2)\mu_{t+1}(s^{t+1})b_{t+1}^2(s^t)]^{-1}}{[c_t^2(s^t)]^{-1}} \\ &= \beta_2\frac{[(1 - \beta_2)b_{t+1}^2(s^t)]^{-1}\sum_{s^{t+1}|s^t}\pi_{t+1}^2(s^{t+1}|s^t)}{[c_t^2(s^t)]^{-1}} \\ &= \beta_2\frac{\mu_{t+1}(\tilde{s}^{t+1})[c_{t+1}^2(\tilde{s}^{t+1})]^{-1}}{[c_t^2(s^t)]^{-1}}, \end{aligned} \tag{8.C.6}$$

for any $\tilde{s}^{t+1}|s^t$. Equality (8.C.6) implies that the product $\mu_{t+1}(s^{t+1})[c_{t+1}^2(s^{t+1})]^{-1}$ of two $s^{t+1}$-measurable random variables equals an $s^t$-measurable random variable.

Market clearing dictates that

$$c_t^1(s^t) = Y_t(s^t) - c_t^2(s^t), \tag{8.C.7a}$$

$$b_{t+1}^1(s^t) = -b_{t+1}^2(s^t), \tag{8.C.7b}$$

for all $t \geq 0$ and all $s^t$. For $t > 0$, we can use consumer 2's consumption decision rule (8.C.5a) and the law of motion for wealth in (8.C.3) to express consumption market clearing condition (8.C.7a) as

$$c_t^1(s^t) = Y_t(s^t) - (1 - \beta_2)\mu_t(s^t)b_t^2(s^{t-1}), \tag{8.C.8}$$

for all $t > 0$ and all $s^t$.

To characterize an equilibrium, it is useful to compute

$$\xi_t^i(\tilde{s}^t) = \frac{\mu_t(\tilde{s}^t)[c_t^i(\tilde{s}^t)]^{-\gamma}}{\sum_{s^t|s^{t-1}}\pi_t^i(s^t|s^{t-1})\mu_t(s^t)[c_t^i(s^t)]^{-\gamma}}, \tag{8.C.9}$$

for $\tilde{s}^t|s^{t-1}$. The random variable $\xi_t^i(\tilde{s}^t)$ has conditional mean one. For consumer 2, we showed in (8.C.6) that the product $\mu_t(s^t)[c_t^2(s^t)]^{-1}$ is constant across realizations of the stochastic event $s_t$ and hence, $\xi_t^2(\tilde{s}^t) = 1$. For consumer 1, we can use market-clearing condition (8.C.8) to deduce

$$\xi_t^1(\tilde{s}^t) = \frac{\mu_t(\tilde{s}^t)[Y_t(\tilde{s}^t) - (1 - \beta_2)\mu_t(\tilde{s}^t)b_t^2(s^{t-1})]^{-\gamma}}{\sum_{s^t|s^{t-1}}\pi_t^1(s^t|s^{t-1})\mu_t(s^t)[Y_t(s^t) - (1 - \beta_2)\mu_t(s^t)b_t^2(s^{t-1})]^{-\gamma}} \tag{8.C.10}$$

for $\tilde{s}^t|s^{t-1}$.

#### 8.C.2. Asset payoff correlated with i.i.d. aggregate endowment

We now assume that asset payoffs are perfectly correlated with the aggregate endowment, $\mu_t(s^t) = Y_t(s^t)$ that in turn is governed by an i.i.d. process, $Y_t(s^t) = Y(s_t)$ with probability $\pi_t(s^t) = \pi(s_t) > 0$, for $s_t \in S$. Agent $i$ knows that the stochastic outcomes are governed by an i.i.d. process; his subjective probabilities are $\pi^i(s) > 0$ for $s \in S$.

Substituting $\mu_t(s^t) = Y_t(s^t)$ into (8.C.10) yields

$$\begin{aligned} \xi_t^1(\tilde{s}^t) &= \frac{[Y_t(\tilde{s}^t)]^{1-\gamma}[1 - (1 - \beta_2)b_t^2(s^{t-1})]^{-\gamma}}{\sum_{s^t|s^{t-1}}\pi_t^1(s^t|s^{t-1})[Y_t(s^t)]^{1-\gamma}[1 - (1 - \beta_2)b_t^2(s^{t-1})]^{-\gamma}} \\ &= \frac{[Y(\tilde{s}_t)]^{1-\gamma}}{\sum_{s \in S}\pi^1(s)[Y(s)]^{1-\gamma}} \equiv \xi^1(\tilde{s}_t), \end{aligned} \tag{8.C.11}$$

where the second equality invokes the assumption of i.i.d. aggregate endowment.

Substituting $\mu_t(s^t) = Y_t(s^t)$ into Euler equation (8.C.4) and equating the left sides for consumers 1 and 2, thereby eliminating $p_t(s^t)$, yields

$$\beta_1\frac{\sum_{s^{t+1}|s^t}\pi_{t+1}^1(s^{t+1}|s^t)Y_{t+1}(s^{t+1})[c_{t+1}^1(s^{t+1})]^{-\gamma}}{[c_t^1(s^t)]^{-\gamma}} = \beta_2\frac{Y_{t+1}(\tilde{s}^{t+1})[c_{t+1}^2(\tilde{s}^{t+1})]^{-1}}{[c_t^2(s^t)]^{-1}}, \tag{8.C.12}$$

where the expression for consumer 2 is taken from (8.C.6). Recall that we can pick any $\tilde{s}^{t+1}|s^t$, because the product $\mu_{t+1}(\tilde{s}^{t+1})[c_{t+1}^2(\tilde{s}^{t+1})]^{-1}$ is constant across realizations of $\tilde{s}^{t+1}|s^t$. Now let $\tilde{s}_{t+1}$ denote the particular event that is realized at time $t+1$ so that the realized history becomes $\tilde{s}^{t+1}$. Next, multiply and divide the left side of (8.C.12) by $Y_{t+1}(\tilde{s}^{t+1})[c_{t+1}^1(\tilde{s}^{t+1})]^{-\gamma}$,

$$\beta_1\frac{1}{\xi_{t+1}^1(\tilde{s}^{t+1})}\frac{[c_{t+1}^1(\tilde{s}^{t+1})]^{-\gamma}}{[c_t^1(s^t)]^{-\gamma}} = \beta_2\frac{[c_{t+1}^2(\tilde{s}^{t+1})]^{-1}}{[c_t^2(s^t)]^{-1}},$$

then rearrange to get

$$\begin{aligned} \frac{[c_{t+1}^1(\tilde{s}^{t+1})]^{\gamma}}{c_{t+1}^2(\tilde{s}^{t+1})} &= \frac{\beta_1}{\beta_2}\frac{1}{\xi_{t+1}^1(\tilde{s}^{t+1})}\frac{[c_t^1(\tilde{s}^t)]^{\gamma}}{c_t^2(\tilde{s}^t)} \\ &= \left[\frac{\beta_1}{\beta_2}\right]^{t+1}\frac{1}{\prod_{j=1}^{t+1}\xi^1(\tilde{s}_j)}\frac{[c_0^1(\tilde{s}^0)]^{\gamma}}{c_0^2(\tilde{s}^0)}, \end{aligned} \tag{8.C.13}$$

where the second equality is obtained by iterating. We have also invoked the assumption of an i.i.d. stochastic process so that $\xi_t^1(\tilde{s}^t) = \xi^1(\tilde{s}_t)$, as defined in (8.C.11).

Given a preference parameter $\gamma \neq 1$ for consumer 1, we now show that $\Pi_{j=1}^T \xi^1(\tilde{s}_j) \to 0$ as $T$ goes to infinity for $\{\pi^1(s); s \in S\}$ sufficiently close to $\{\pi(s); s \in S\}$. It suffices to show that $\lim_{T \to \infty}\frac{1}{T}\sum_{j=1}^T\log(\xi^1(\tilde{s}_j)) < 0$, i.e.,

$$\left[\lim_{T \to \infty}\frac{1}{T}\sum_{j=1}^{T}\log\left([Y(\tilde{s}_j)]^{1-\gamma}\right)\right] - \log\left(\sum_{s \in S}\pi^1(s)[Y(s)]^{1-\gamma}\right) < 0. \tag{8.C.14}$$

Since the aggregate endowment is an i.i.d. process, by the law of large numbers,

$$\frac{1}{T}\sum_{j=1}^{T}\log\left([Y(\tilde{s}_j)]^{1-\gamma}\right) \to \sum_{s \in S}\pi(s)\log\left([Y(s)]^{1-\gamma}\right),$$

and so, by Jensen's inequality, there exists $\epsilon > 0$ such that

$$\left[\lim_{T \to \infty}\frac{1}{T}\sum_{j=1}^{T}\log\left([Y(\tilde{s}_j)]^{1-\gamma}\right)\right] - \log\left(\sum_{s \in S}\pi(s)[Y(s)]^{1-\gamma}\right) < -\epsilon,$$

where by continuity, the inequality in (8.C.14) also holds for $\{\pi^1(s); s \in S\}$ sufficiently close to $\{\pi(s); s \in S\}$.
