---
title: "Chapter 8 Equilibrium with Complete Markets"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "288-313"
printed_pages: "249-273"
transcribed: "2026-12-23"
---

## Chapter 8 Equilibrium with Complete Markets

### 8.1. Time 0 versus sequential trading

This chapter describes competitive equilibria of a pure exchange infinite horizon economy with stochastic endowments. These are useful for studying risk sharing, asset pricing, and consumption. We describe two systems of markets: an *Arrow-Debreu* structure with complete markets in dated contingent claims all traded at time 0, and a sequential-trading structure with complete one-period *Arrow securities*. These two entail different assets and timings of trades, but have identical consumption allocations. Both are referred to as complete markets economies. They allow more comprehensive sharing of risks than do the incomplete markets economies to be studied in chapters 17 and 18, or the economies with imperfect enforcement or imperfect information, studied in chapters 21 and 22.

### 8.2. The physical setting: preferences and endowments

In each period $t \geq 0$, there is a realization of a stochastic event $s_t \in S$. Let the history of events up and until time $t$ be denoted $s^t = [s_0, s_1, \ldots, s_t]$. The unconditional probability of observing a particular sequence of events $s^t$ is given by a probability measure $\pi_t(s^t)$. For $t > \tau$, we write the probability of observing $s^t$ conditional on the realization of $s^{\tau}$ as $\pi_t(s^t|s^{\tau})$. In this chapter, we shall assume that trading occurs after observing $s_0$, which we capture by setting $\pi_0(s_0) = 1$ for the initially given value of $s_0$.[1]

In section 8.9 we shall follow much of the literatures in macroeconomics and econometrics and assume that $\pi_t(s^t)$ is induced by a Markov process. We wait to impose that special assumption until section 8.9 because some important findings do not require making that assumption.

> **[Note 1]**　Most of our formulas carry over to the case where trading occurs before $s_0$ has been realized; just postulate a nondegenerate probability distribution $\pi_0(s_0)$ over the initial state.

There are $I$ consumers named $i = 1, \ldots, I$. Consumer $i$ owns a stochastic endowment of one good $y_t^i(s^t)$ that depends on the history $s^t$. The history $s^t$ is publicly observable. Consumer $i$ purchases a history-dependent consumption plan $c^i = \{c_t^i(s^t)\}_{t=0}^{\infty}$ and orders these consumption streams by

$$U_i\left(c^i\right) = \sum_{t=0}^{\infty}\sum_{s^t}\beta^tu_i\left[c_t^i\left(s^t\right)\right]\pi_t\left(s^t\right), \tag{8.2.1}$$

where $0 < \beta < 1$. The right side is equal to $E_0\sum_{t=0}^{\infty}\beta^tu_i(c_t^i)$, where $E_0$ is the mathematical expectation operator, conditioned on $s_0$. Here $u_i(c)$ is an increasing, twice continuously differentiable, strictly concave function of consumption $c \geq 0$ of one good. The utility function satisfies the Inada condition[2]

$$\lim_{c\downarrow 0}u_i'(c) = +\infty.$$

Throughout the body of this chapter, we adopt the assumption, routinely employed in much of macroeconomics, that consumers share probabilities $\pi_t(s^t)$ for all $t$ and $s^t$.[3]

A *feasible allocation* satisfies

$$\sum_i c_t^i\left(s^t\right) \leq \sum_i y_t^i\left(s^t\right) \tag{8.2.2}$$

for all $t$ and for all $s^t$.

> **[Note 2]**　This Inada condition implies that each agent chooses strictly positive consumption for every date-history pair. Those interior solutions enable us to confine our analysis to Euler equations that hold with equality and also guarantee that ‘natural debt limits’ don’t bind in economies with sequential trading of Arrow securities.
>
> **[Note 3]**　Exercises 8.15 - 8.19 study examples in which we replace (8.2.1) with
>
> $$U_i\left(c^i\right) = \sum_{t=0}^{\infty}\sum_{s^t}\beta^tu_i\left[c_t^i\left(s^t\right)\right]\pi_t^i\left(s^t\right),$$
>
> where $\pi^i(s^t)$ is a personal probability distribution specific to consumer $i$. Blume and Easley (2006) studied such settings and focused particularly on whose beliefs ultimately influence tails of allocations and prices. We discuss related consequences of heterogeneous beliefs and heterogenous discounting in appendices to this chapter.

### 8.3. Alternative trading arrangements

For a two-event stochastic process $s_t \in S = \{0, 1\}$, the trees in Figures 8.3.1 and 8.3.2 give two portraits of how histories $s^t$ unfold. From the perspective of time 0 given $s_0 = 0$, Figure 8.3.1 portrays all prospective histories possible up to time 3. Figure 8.3.2 portrays a *particular* history that it is known the economy has indeed followed up to time 2, together with the two possible one-period continuations into period 3 that can occur after that history.

![Figure 8.3.1](../images/chapter8/fig8-3-1-arrow-debreu-commodity-space.png)

*Figure 8.3.1: The Arrow-Debreu commodity space for a two-state Markov chain. At time 0, there are trades in time $t = 3$ goods for each of the eight nodes that signify histories that can possibly be reached starting from the node at time 0.*

In this chapter we shall study two distinct trading arrangements that correspond, respectively, to the two views of the economy in Figures 8.3.1 and 8.3.2. One is what we shall call the Arrow-Debreu structure. Here markets meet at time 0 to trade claims to consumption at all times $t > 0$ and that are contingent on all possible histories up to $t$, $s^t$. In that economy, at time 0, consumers trade claims on the time $t$ consumption good *at all nodes* $s^t$ and for all $t \geq 1$. After time 0, no further trades occur, but deliveries agreed to at time 0 are made. The other economy has *sequential* trading of only one-period-ahead state-contingent claims. Here trades of one-period ahead state-contingent claims occur at each date $t \geq 0$. Trades for history $s^{t+1}$-contingent date $t+1$ goods occur only at the *particular* date $t$ history $s^t$ that has been reached at $t$, as in Figure 8.3.2. It turns out that these two trading arrangements support identical equilibrium allocations. Those allocations share the notable property that they are functions only of the *aggregate* endowment realization $\sum_{i=1}^{I}y_t^i(s^t)$ and time-invariant parameters describing the initial distribution of wealth.

![Figure 8.3.2](../images/chapter8/fig8-3-2-commodity-space-arrow-securities.png)

*Figure 8.3.2: The commodity space with Arrow securities. At date $t = 2$, there are trades in time 3 goods for only those time $t = 3$ nodes that can be reached from the realized time $t = 2$ history (0, 0, 1).*

#### 8.3.1. History dependence

A natural measure of consumer $i$’s luck in life is $\{y_0^i(s_0), y_1^i(s^1), \ldots, \}$, whose time $t$ component evidently in general depends on the history $s^t$. A question that will occupy us in this chapter and in chapters 18 and 21 is whether, after trading, the consumer’s consumption allocation at time $t$ is also history dependent. Remarkably, in the complete markets models of this chapter, the consumption allocation at time $t$ depends only on some time-invariant parameters that describe the time 0 initial distribution of wealth and on the realization of the aggregate endowment realization at time $t$, and not in addition on the particular history that led to that aggregate endowment. The market incompleteness of chapter 18 and the information and enforcement frictions of chapter 21 will break that result and put history dependence into equilibrium allocations.

### 8.4. Pareto problem

As a benchmark against which to measure allocations attained by a market economy, we seek efficient allocations. An allocation is said to be efficient if it is Pareto optimal, meaning that it has the property that any reallocation that makes one consumer strictly better off also makes one or more other consumers worse off. We can find efficient allocations by posing a Pareto problem for a fictitious social planner. The planner attaches nonnegative *Pareto weights* $\lambda_i, i = 1, \ldots, I$ to the consumers’ utilities and chooses allocations $c^i, i = 1, \ldots, I$ to maximize

$$W = \sum_{i=1}^{I}\lambda_iU_i\left(c^i\right) \tag{8.4.1}$$

subject to (8.2.2). We call an allocation *efficient* if it solves this problem for some set of nonnegative $\lambda_i$’s. Let $\theta_t(s^t)$ be a nonnegative Lagrange multiplier on the feasibility constraint (8.2.2) for time $t$ and history $s^t$, and form the Lagrangian

$$L = \sum_{t=0}^{\infty}\sum_{s^t}\left\{\sum_{i=1}^{I}\lambda_i\beta^tu_i\left(c_t^i\left(s^t\right)\right)\pi_t\left(s^t\right) + \theta_t\left(s^t\right)\sum_{i=1}^{I}\left[y_t^i\left(s^t\right) - c_t^i\left(s^t\right)\right]\right\}.$$

The first-order condition for maximizing $L$ with respect to $c_t^i(s^t)$ is

$$\beta^tu_i'\left(c_t^i\left(s^t\right)\right)\pi_t\left(s^t\right) = \lambda_i^{-1}\theta_t\left(s^t\right) \tag{8.4.2}$$

for each $i, t, s^t$. Taking the ratio of (8.4.2) for consumers $i$ and $1$, respectively, gives

$$\frac{u_i'\left(c_t^i\left(s^t\right)\right)}{u_1'\left(c_t^1\left(s^t\right)\right)} = \frac{\lambda_1}{\lambda_i} \tag{8.4.3}$$

which implies

$$c_t^i\left(s^t\right) = u_i'^{-1}\left(\lambda_i^{-1}\lambda_1u_1'\left(c_t^1\left(s^t\right)\right)\right). \tag{8.4.4}$$

Substituting (8.4.4) into feasibility condition (8.2.2) at equality gives

$$\sum_i u_i'^{-1}\left(\lambda_i^{-1}\lambda_1u_1'\left(c_t^1\left(s^t\right)\right)\right) = \sum_i y_t^i\left(s^t\right). \tag{8.4.5}$$

Equation (8.4.5) is one equation in the one unknown $c_t^1(s^t)$. The right side of (8.4.5) is the realized aggregate endowment, so the left side is a function only of the aggregate endowment. Thus, given $\{\lambda_i\}_{i=1}^{I}$, $c_t^1(s^t)$ depends only on the current realization of the aggregate endowment and not separately either on the date $t$ or on the specific history $s^t$ leading up to that aggregate endowment or the cross-section distribution of individual endowments realized at $t$. Equation (8.4.4) then implies that for all $i$, $c_t^i(s^t)$ depends only on the aggregate endowment realization. We thus have:

PROPOSITION 1: An efficient allocation is a function of the realized aggregate endowment and does not depend separately on either the specific history $s^t$ leading up to that aggregate endowment or on the cross-section distribution of individual endowments realized at $t$: $c_t^i(s^t) = c_{\tau}^i(\tilde{s}^{\tau})$ for $s^t$ and $\tilde{s}^{\tau}$ such that $\sum_j y_t^j(s^t) = \sum_j y_{\tau}^j(\tilde{s}^{\tau})$.

To compute an optimal allocation, first solve (8.4.5) for $c_t^1(s^t)$, then solve (8.4.4) for $c_t^i(s^t)$. Note from (8.4.4) that only the ratios of the Pareto weights matter, so that we are free to normalize the weights, e.g., to impose $\sum_i \lambda_i = 1$.

#### 8.4.1. Time invariance of Pareto weights

Through equations (8.4.4) and (8.4.5), the allocation $c_t^i(s^t)$ assigned to consumer $i$ depends in a time-invariant way on the aggregate endowment $\sum_j y_t^j(s^t)$. Consumer $i$’s share of the aggregate endowment varies directly with his Pareto weight $\lambda_i$. In chapter 21, we shall see that the constancy through time of the Pareto weights $\{\lambda_j\}_{j=1}^{I}$ is a telltale sign that there are no enforcement- or information-related incentive problems in this economy. When we introduce those imperfections into the environment, the time invariance of Pareto weights evaporates.

### 8.5. Time 0 trading: Arrow-Debreu securities

We now describe how an optimal allocation can be attained by a competitive equilibrium with the Arrow-Debreu timing. Consumers trade a complete set of dated history-contingent claims to consumption. Trades occur at time 0, after $s_0$ has been realized. At $t = 0$, consumers can exchange claims on time $t$ consumption, contingent on history $s^t$ at price $q_t^0(s^t)$, measured in some unit of account. The superscript 0 refers to the date at which trades occur, while the subscript $t$ refers to the date that deliveries are to be made. The consumer’s budget constraint is

$$\sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)c_t^i\left(s^t\right) \leq \sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)y_t^i\left(s^t\right). \tag{8.5.1}$$

The consumer’s problem is to choose $c^i$ to maximize expression (8.2.1) subject to inequality (8.5.1).

Underlying the *single* budget constraint (8.5.1) is the fact that multilateral trades are possible through a clearing operation that keeps track of net claims.[4] All trades occur at time 0. After time 0, trades that were agreed to at time 0 are executed, but no more trades occur.

Attach a Lagrange multiplier $\mu_i$ to each consumer’s budget constraint (8.5.1). We obtain the first-order conditions for the consumer’s problem:

$$\frac{\partial U_i\left(c^i\right)}{\partial c_t^i\left(s^t\right)} = \mu_iq_t^0\left(s^t\right), \tag{8.5.2}$$

for all $i, t, s^t$. The left side is the derivative of total utility with respect to the time $t$, history $s^t$ component of consumption. Each consumer has its own Lagrange multiplier $\mu_i$ that is independent of time. With specification (8.2.1) of the utility functional, we have

$$\frac{\partial U_i\left(c^i\right)}{\partial c_t^i\left(s^t\right)} = \beta^tu_i'\left[c_t^i\left(s^t\right)\right]\pi_t\left(s^t\right). \tag{8.5.3}$$

This expression implies that equation (8.5.2) can be written

$$\beta^tu_i'\left[c_t^i\left(s^t\right)\right]\pi_t\left(s^t\right) = \mu_iq_t^0\left(s^t\right). \tag{8.5.4}$$

> **[Note 4]**　In the language of modern payments systems, this is a system with net settlements, not gross settlements, of trades.

We use the following definitions:

DEFINITIONS: A *price system* is a sequence of functions $\{q_t^0(s^t)\}_{t=0}^{\infty}$. An *allocation* is a list of sequences of functions $c^i = \{c_t^i(s^t)\}_{t=0}^{\infty}$, one for each $i$.

DEFINITION: A *competitive equilibrium* is a feasible allocation and a price system such that, given the price system, the allocation solves each consumer’s problem.

Notice that equation (8.5.4) implies

$$\frac{u_i'\left[c_t^i\left(s^t\right)\right]}{u_j'\left[c_t^j\left(s^t\right)\right]} = \frac{\mu_i}{\mu_j} \tag{8.5.5}$$

for all pairs $(i, j)$. Thus, ratios of marginal utilities between pairs of agents are constant across all histories and dates.

An equilibrium allocation solves equations (8.2.2), (8.5.1), and (8.5.5). Note that equation (8.5.5) implies that

$$c_t^i\left(s^t\right) = u_i'^{-1}\left\{u_1'\left[c_t^1\left(s^t\right)\right]\frac{\mu_i}{\mu_1}\right\}. \tag{8.5.6}$$

Substituting this into equation (8.2.2) at equality gives

$$\sum_i u_i'^{-1}\left\{u_1'\left[c_t^1\left(s^t\right)\right]\frac{\mu_i}{\mu_1}\right\} = \sum_i y_t^i\left(s^t\right). \tag{8.5.7}$$

The right side of equation (8.5.7) is the current realization of the aggregate endowment. Therefore, the left side, and so $c_t^1(s^t)$, must also depend only on the current aggregate endowment, as well as on the ratios $\{\frac{\mu_i}{\mu_1}\}_{i=2}^{I}$. It follows from equation (8.5.6) that the equilibrium allocation $c_t^i(s^t)$ for each $i$ depends only on the economy’s aggregate endowment as well as on $\{\frac{\mu_j}{\mu_1}\}_{j=2}^{I}$. We summarize this analysis in the following proposition:

PROPOSITION 2: The competitive equilibrium allocation is a function of the realized aggregate endowment and does not depend on time $t$ or the specific history or on the cross section distribution of endowments: $c_t^i(s^t) = c_{\tau}^i(\tilde{s}^{\tau})$ for all histories $s^t$ and $\tilde{s}^{\tau}$ such that $\sum_j y_t^j(s^t) = \sum_j y_{\tau}^j(\tilde{s}^{\tau})$.

#### 8.5.1. Equilibrium pricing function

Suppose that $c^i$, $i = 1, \ldots, I$ is an equilibrium allocation. Then the marginal condition (8.5.2) or (8.5.4) can be regarded as determining the price system $q_t^0(s^t)$ as a function of the equilibrium allocation assigned to consumer $i$, for any $i$. But to exploit this fact in computation, we need a way first to compute an equilibrium allocation without simultaneously computing prices. As we shall see soon, solving the planning problem provides a convenient way to do that.

Because the units of the price system are arbitrary, one of the prices can be normalized at any positive value. We shall set $q_0^0(s_0) = 1$, putting the price system in units of time 0 goods. This choice implies that $\mu_i = u_i'[c_0^i(s_0)]$.

#### 8.5.2. Optimality of equilibrium allocation

A competitive equilibrium allocation is a particular Pareto optimal allocation, one that sets the Pareto weights $\lambda_i = \mu_i^{-1}$. These weights are unique up to multiplication by a positive scalar. Furthermore, at a competitive equilibrium allocation, the *shadow prices* $\theta_t(s^t)$ for the associated planning problem equal competitive equilibrium prices $q_t^0(s^t)$ for goods to be delivered at date $t$ at history $s^t$. That allocations for the planning problem and the competitive equilibrium are identical reflects the two fundamental theorems of welfare economics (see Mas-Colell, Whinston, and Green (1995)). The first welfare theorem states that a competitive equilibrium allocation is efficient. The second welfare theorem states that there exist a price system and an initial distribution of wealth that can support an efficient allocation as a competitive equilibrium allocation.

#### 8.5.3. Interpretation of trading arrangement

In the competitive equilibrium with Arrow-Debreu timing, all trades occur at $t = 0$ in one market. Deliveries occur after $t = 0$, but no more trades. A vast clearing or credit system operates at $t = 0$. It ensures that condition (8.5.1) holds for each consumer $i$. A symptom of the once-and-for-all and net-clearing trading arrangement is that each consumer faces one budget constraint that restricts trades across all dates and histories.

In section 8.8, we describe another trading arrangement with more trading dates.

#### 8.5.4. Equilibrium computation

To compute an equilibrium, we have somehow to determine ratios of the Lagrange multipliers, $\mu_i/\mu_1$, $i = 1, \ldots, I$, that appear in equations (8.5.6) and (8.5.7). The following *Negishi algorithm* accomplishes this.[5]

**1.**　Fix a positive value for one $\mu_i$, say $\mu_1$, throughout the algorithm. Guess positive values for the remaining $\mu_i$’s. Then solve equations (8.5.6) and (8.5.7) for a candidate consumption allocation $c^i, i = 1, \ldots, I$.

**2.**　Use (8.5.4) for any consumer $i$ to solve for the price system $q_t^0(s^t)$.

**3.**　For $i = 1, \ldots, I$, check the budget constraint (8.5.1). For those $i$’s for which the cost of consumption exceeds the value of their endowment, raise $\mu_i$, while for those $i$’s for which the reverse inequality holds, lower $\mu_i$.

**4.**　Iterate to convergence on steps 1-3.

Multiplying all of the $\mu_i$’s by a positive scalar simply changes the units of the price system. That is why we are free to normalize as we have in step 1.

In general, the equilibrium price system and distribution of wealth are mutually determined. Along with the equilibrium allocation, they solve a vast system of simultaneous equations. The Negishi algorithm provides one way to solve those equations. In applications, it can be complicated to implement. Therefore, in order to simplify things, most of the examples and exercises in this chapter specialize preferences in a way that eliminates the dependence of equilibrium prices on the distribution of wealth.

> **[Note 5]**　See Negishi (1960).

### 8.6. Simpler computational algorithm

The preference specification in the following example enables us to avoid iterating on Pareto weights as in the Negishi algorithm.

#### 8.6.1. Example 1: risk sharing

Suppose that the agents have identical preference orderings where the one-period utility function is of the constant relative risk-aversion (CRRA) form

$$u\left(c\right) = \left(1 - \gamma\right)^{-1}c^{1-\gamma}, \quad \gamma > 0.$$

Then equation (8.5.5) implies

$$\left[c_t^i\left(s^t\right)\right]^{-\gamma} = \left[c_t^j\left(s^t\right)\right]^{-\gamma}\frac{\mu_i}{\mu_j}$$

or

$$c_t^i\left(s^t\right) = c_t^j\left(s^t\right)\left(\frac{\mu_i}{\mu_j}\right)^{-\frac{1}{\gamma}}. \tag{8.6.1}$$

Equation (8.6.1) states that time $t$ elements of consumption allocations to distinct agents are constant fractions of one another. With a power utility function, it says that individual consumption is perfectly correlated with the aggregate endowment or aggregate consumption.[6]

The fractions of the aggregate endowment assigned to each individual are independent of the realization of $s^t$. Thus, there is extensive cross-history and cross-time consumption sharing. The constant-fractions-of-consumption characterization comes from two aspects of the theory: (1) complete markets and (2) a homothetic one-period utility function.

> **[Note 6]**　Equation (8.6.1) implies that conditional on the history $s^t$, time $t$ consumption $c_t^i(s^t)$ is independent of the consumer’s individual endowment at $t, s^t$, $y_t^i(s^t)$. Mace (1991), Cochrane (1991), and Townsend (1994) have tested and rejected versions of this conditional independence hypothesis. In chapter 21, we study how particular impediments to trade explain these rejections.

#### 8.6.2. Implications for equilibrium computation

Equation (8.6.1) and the pricing formula (8.5.4) imply that an equilibrium price vector satisfies

$$q_t^0\left(s^t\right) = \mu_i^{-1}\alpha_i^{-\gamma}\beta^t\left(\overline{y}_t\left(s^t\right)\right)^{-\gamma}\pi_t\left(s^t\right), \tag{8.6.2}$$

where $c_t^i(s_t) = \alpha_i\overline{y}_t(s^t)$, $\overline{y}_t(s^t) = \sum_i y_t^i(s^t)$, and $\alpha_i$ is consumer $i$’s fixed consumption share of the aggregate endowment. We are free to normalize the price system by setting $\mu_i\alpha_i^{-\gamma}$ for one consumer to an arbitrary positive number.

The homothetic CRRA preference specification that leads to equation (8.6.2) allows us to compute an equilibrium using the following steps:

1. Use (8.6.2) to compute an equilibrium price system.

2. Use this price system and consumer $i$’s budget constraint to compute

$$\alpha_i = \frac{\sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)y_t^i\left(s^t\right)}{\sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)\overline{y}_t\left(s^t\right)}.$$

Thus, consumer $i$’s fixed consumption share $\alpha_i$ equals its share of aggregate wealth evaluated at the competitive equilibrium price vector.

#### 8.6.3. Example 2: no aggregate uncertainty

In this example, the endowment structure is sufficiently simple that we can compute an equilibrium without assuming a homothetic one-period utility function. Let the stochastic event $s_t$ take values on the unit interval $[0, 1]$. There are two consumers, with $y_t^1(s^t) = s_t$ and $y_t^2(s^t) = 1 - s_t$. Note that the aggregate endowment is constant, $\sum_i y_t^i(s^t) = 1$. Then equation (8.5.7) implies that $c_t^1(s^t)$ is constant over time and across histories, and equation (8.5.6) implies that $c_t^2(s^t)$ is also constant. Thus, the equilibrium allocation satisfies $c_t^i(s^t) = \bar{c}^i$ for all $t$ and $s^t$, for $i = 1, 2$. Then from equation (8.5.4),

$$q_t^0\left(s^t\right) = \beta^t\pi_t\left(s^t\right)\frac{u_i'\left(\bar{c}^i\right)}{\mu_i}, \tag{8.6.3}$$

for all $t$ and $s^t$, for $i = 1, 2$. Consumer $i$’s budget constraint implies

$$\frac{u_i'\left(\bar{c}^i\right)}{\mu_i}\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t\left(s^t\right)\left[\bar{c}^i - y_t^i\left(s^t\right)\right] = 0.$$

Solving this equation for $\bar{c}^i$ gives

$$\bar{c}^i = (1 - \beta)\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t\left(s^t\right)y_t^i\left(s^t\right). \tag{8.6.4}$$

Summing equation (8.6.4) verifies that $\bar{c}^1 + \bar{c}^2 = 1$.[7]

#### 8.6.4. Example 3: periodic endowment processes

Consider the special case of the previous example in which $s_t$ is deterministic and alternates between the values 1 and 0; $s_0 = 1$, $s_t = 0$ for $t$ odd, and $s_t = 1$ for $t$ even. Thus, the endowment processes are perfectly predictable sequences $(1, 0, 1, \ldots)$ for the first agent and $(0, 1, 0, \ldots)$ for the second agent. Let $\tilde{s}^t$ be the history of $(1, 0, 1, \ldots)$ up to $t$. Evidently, $\pi_t(\tilde{s}^t) = 1$, and the probability assigned to all other histories up to $t$ is zero. The equilibrium price system is then

$$q_t^0\left(s^t\right) = \begin{cases} \beta^t, & \text{if } s^t = \tilde{s}^t; \\ 0, & \text{otherwise;} \end{cases}$$

when using the time 0 good as numeraire, $q_0^0(\tilde{s}_0) = 1$. From equation (8.6.4), we have

$$\bar{c}^1 = (1 - \beta)\sum_{j=0}^{\infty}\beta^{2j} = \frac{1}{1 + \beta}, \tag{8.6.5a}$$

$$\bar{c}^2 = (1 - \beta)\beta\sum_{j=0}^{\infty}\beta^{2j} = \frac{\beta}{1 + \beta}. \tag{8.6.5b}$$

> **[Note 7]**　If we let $\beta^{-1} = 1 + r$, where $r$ is interpreted as the risk-free rate of interest, then note that (8.6.4) can be expressed as
>
> $$\bar{c}^i = \left(\frac{r}{1 + r}\right)E_0\sum_{t=0}^{\infty}(1 + r)^{-t}y_t^i\left(s^t\right).$$
>
> Hence, equation (8.6.4) is a version of Milton Friedman’s permanent income model, which asserts that a consumer with zero financial assets consumes the annuity value of its human wealth defined as the expected discounted value of its labor income (which for present purposes we take to be $y_t^i(s^t)$). In the present example, the consumer completely smooths its consumption across time and histories, something that the consumer in Friedman’s model typically cannot do. See chapter 17.

Consumer 1 consumes more every period because he is richer by virtue of receiving his endowment earlier.

#### 8.6.5. Example 4

In this example, we assume that the one-period utility function is $\frac{c^{1-\gamma}}{1-\gamma}$. There are two consumers named $i = 1, 2$. Their endowments are $y_t^1 = y_t^2 = .5$ for $t = 0, 1$ and $y_t^1 = s_t$ and $y_t^2 = 1 - s_t$ for $t \geq 2$. The event space $S = \{0, 1\}$ and $s_t$ is governed by a Markov chain with probability $\pi(s_0 = 1) = 1$ for the initial state and time-varying transition probabilities $\pi_1(s_1 = 1|s_0 = 1) = 1$, $\pi_2(s_2 = 1|s_1 = 1) = \pi_2(s_2 = 0|s_1 = 1) = .5$, $\pi_t(s_t = 1|s_{t-1} = 1) = 1$, $\pi_t(s_t = 0|s_{t-1} = 0) = 1$ for $t > 2$. This specification implies that $\pi_t(1, 1, \ldots, 1, 1, 1) = .5$ and $\pi_t(0, 0, \ldots, 0, 1, 1) = .5$ for all $t > 2$.

We can apply the method of subsection 8.6.2 to compute an equilibrium. The aggregate endowment is $\overline{y}_t(s^t) = 1$ for all $t$ and all $s^t$. Therefore, an equilibrium price vector is $q_1^0(1, 1) = \beta$, $q_2^0(0, 1, 1) = q_2^0(1, 1, 1) = .5\beta^2$ and $q_t^0(1, 1, \ldots, 1, 1) = q_t^0(0, 0, \ldots, 1, 1) = .5\beta^t$ for $t > 2$. Use these prices to compute the value of agent $i$’s endowment: $\sum_t\sum_{s^t}q_t^0(s^t)y_t^i(s^t) = \sum_t\beta^t.5[.5 + .5 + 0 + \ldots + 0] + \sum_t\beta^t.5[.5 + .5 + 1 + \ldots + 1] = 2\sum_t\beta^t.5[.5 + .5 + \ldots + .5] = .5\sum_t\beta^t = \frac{.5}{1-\beta}$. Consumer $i$’s budget constraint is satisfied when he consumes a constant consumption of $.5$ each period in each state: $c_t^i(s^t) = .5$ for all $t$ for all $s^t$.

In subsection 8.9.4, we shall use the equilibrium allocation from the Arrow-Debreu economy in this example to synthesize an equilibrium in an economy with sequential trading.

### 8.7. Primer on asset pricing

Many asset-pricing models assume complete markets and price an asset by breaking it into a sequence of history-contingent claims, evaluating each component of that sequence with the relevant “state price deflator” $q_t^0(s^t)$, then adding up those values. The asset is *redundant*, in the sense that it offers a bundle of history-contingent dated claims, each component of which has already been priced by the market. While we shall devote chapters 13 and 14 entirely to asset-pricing theories, it is useful to give some pricing formulas at this point because they help illustrate the complete market competitive structure.

#### 8.7.1. Pricing redundant assets

Let $\{d_t(s^t)\}_{t=0}^{\infty}$ be a stream of claims on time $t$, history $s^t$ consumption, where $d_t(s^t)$ is a measurable function of $s^t$. The price of an asset entitling the owner to this stream must be

$$p_0^0\left(s_0\right) = \sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)d_t\left(s^t\right). \tag{8.7.1}$$

If this equation did not hold, someone could make unbounded profits by synthesizing this asset through purchases or sales of history-contingent dated commodities and then either buying or selling the asset. We shall elaborate this arbitrage argument below and later in chapter 13 on asset pricing.

#### 8.7.2. Riskless consol

As an example, consider the price of a *riskless consol*, that is, an asset offering to pay one unit of consumption for sure each period. Then $d_t(s^t) = 1$ for all $t$ and $s^t$, and the price of this asset is

$$\sum_{t=0}^{\infty}\sum_{s^t}q_t^0\left(s^t\right). \tag{8.7.2}$$

#### 8.7.3. Riskless strips

As another example, consider a sequence of *strips* of payoffs on the riskless consol. The time $t$ strip is just the payoff process $d_{\tau} = 1$ if $\tau = t \geq 0$, and $0$ otherwise. Thus, the owner of the strip is entitled to the time $t$ coupon only. The value of the time $t$ strip at time 0 is evidently

$$\sum_{s^t}q_t^0\left(s^t\right).$$

Compare this to the price of the consol (8.7.2). We can think of the $t$-period riskless strip as a $t$-period zero-coupon bond. See appendix C of chapter 14 for an account of a closely related model of yields on such bonds.

#### 8.7.4. Tail assets

Return to the stream of dividends $\{d_t(s^t)\}_{t\geq 0}$ generated by the asset priced in equation (8.7.1). For $\tau \geq 1$, suppose that we strip off the first $\tau - 1$ periods of the dividend and want the time 0 value of the remaining dividend stream $\{d_t(s^t)\}_{t\geq \tau}$. Specifically, we seek the value of this asset for a particular possible realization of $s^{\tau}$. Let $p_{\tau}^0(s^{\tau})$ be the time 0 price of an asset that entitles the owner to dividend stream $\{d_t(s^t)\}_{t\geq \tau}$ if history $s^{\tau}$ is realized,

$$p_{\tau}^0\left(s^{\tau}\right) = \sum_{t\geq \tau}\sum_{s^t|s^{\tau}}q_t^0\left(s^t\right)d_t\left(s^t\right), \tag{8.7.3}$$

where the summation over $s^t|s^{\tau}$ means that we sum over all possible subsequent histories $\tilde{s}^t$ such that $\tilde{s}^{\tau} = s^{\tau}$. When the units of the price are time 0, state $s_0$ goods, the normalization is $q_0^0(s_0) = 1$. To convert the price into units of time $\tau$, history $s^{\tau}$ consumption goods, divide by $q_{\tau}^0(s^{\tau})$ to get

$$p_{\tau}^{\tau}\left(s^{\tau}\right) \equiv \frac{p_{\tau}^0\left(s^{\tau}\right)}{q_{\tau}^0\left(s^{\tau}\right)} = \sum_{t\geq \tau}\sum_{s^t|s^{\tau}}\frac{q_t^0\left(s^t\right)}{q_{\tau}^0\left(s^{\tau}\right)}d_t\left(s^t\right). \tag{8.7.4}$$

Notice that[8]

$$\begin{aligned} q_t^{\tau}\left(s^t\right) \equiv \frac{q_t^0\left(s^t\right)}{q_{\tau}^0\left(s^{\tau}\right)} &= \frac{\beta^tu_i'\left[c_t^i\left(s^t\right)\right]\pi_t\left(s^t\right)}{\beta^{\tau}u_i'\left[c_{\tau}^i\left(s^{\tau}\right)\right]\pi_{\tau}\left(s^{\tau}\right)} \\ &= \beta^{t-\tau}\frac{u_i'\left[c_t^i\left(s^t\right)\right]}{u_i'\left[c_{\tau}^i\left(s^{\tau}\right)\right]}\pi_t\left(s^t|s^{\tau}\right). \end{aligned} \tag{8.7.5}$$

> **[Note 8]**　Because the marginal conditions hold for all consumers, this condition holds for all $i$.

Here $q_t^{\tau}(s^t)$ is the price of one unit of consumption delivered at time $t$, history $s^t$ in terms of the date $\tau$, history $s^{\tau}$ consumption good; $\pi_t(s^t|s^{\tau})$ is the probability of history $s^t$ conditional on history $s^{\tau}$ at date $\tau$. Thus, the price at time $\tau$, history $s^{\tau}$ for the “tail asset” is

$$p_{\tau}^{\tau}\left(s^{\tau}\right) = \sum_{t\geq \tau}\sum_{s^t|s^{\tau}}q_t^{\tau}\left(s^t\right)d_t\left(s^t\right). \tag{8.7.6}$$

When we want to create a time series of, say, equity prices, we use the “tail asset” pricing formula (8.7.6). An equity purchased at time $\tau$ entitles the owner to the dividends from time $\tau$ forward. Our formula (8.7.6) expresses the asset price in terms of prices with time $\tau$, history $s^{\tau}$ good as numeraire.

#### 8.7.5. One-period returns

The one-period version of equation (8.7.5) is

$$q_{\tau+1}^{\tau}\left(s^{\tau+1}\right) = \beta\frac{u_i'\left[c_{\tau+1}^i\left(s^{\tau+1}\right)\right]}{u_i'\left[c_{\tau}^i\left(s^{\tau}\right)\right]}\pi_{\tau+1}\left(s^{\tau+1}|s^{\tau}\right).$$

The right side is the one-period *pricing kernel* at time $\tau$. If we want to find the price at time $\tau$ at history $s^{\tau}$ of a claim to a random payoff $\omega(s_{\tau+1})$, we use

$$p_{\tau}^{\tau}\left(s^{\tau}\right) = \sum_{s_{\tau+1}}q_{\tau+1}^{\tau}\left(s^{\tau+1}\right)\omega\left(s_{\tau+1}\right)$$

or

$$p_{\tau}^{\tau}\left(s^{\tau}\right) = E_{\tau}\left[\beta\frac{u'\left(c_{\tau+1}\right)}{u'\left(c_{\tau}\right)}\omega\left(s_{\tau+1}\right)\right], \tag{8.7.7}$$

where $E_{\tau}$ is the conditional expectation operator. We have deleted the $i$ subscripts on the utility function and the $i$ superscripts on consumption, with the understanding that equation (8.7.7) is true for any consumer $i$; we have also rendered implicit the dependence of $c_{\tau}$ on $s^{\tau}$.

Let $R_{\tau+1} \equiv \omega(s_{\tau+1})/p_{\tau}^{\tau}(s^{\tau})$ be the one-period gross *return* on the asset. Then for any asset, equation (8.7.7) implies

$$1 = E_{\tau}\left[\beta\frac{u'\left(c_{\tau+1}\right)}{u'\left(c_{\tau}\right)}R_{\tau+1}\right] \equiv E_{\tau}\left[m_{\tau+1}R_{\tau+1}\right]. \tag{8.7.8}$$

The term $m_{\tau+1} \equiv \beta u'(c_{\tau+1})/u'(c_{\tau})$ functions as a *stochastic discount factor*. Like $R_{\tau+1}$, it is a random variable measurable with respect to $s_{\tau+1}$, given $s^{\tau}$. Equation (8.7.8) is a restriction on the conditional moments of returns and $m_{t+1}$. Applying the law of iterated expectations to equation (8.7.8) gives the unconditional moments restriction

$$1 = E\left[\beta\frac{u'\left(c_{\tau+1}\right)}{u'\left(c_{\tau}\right)}R_{\tau+1}\right] \equiv E\left[m_{\tau+1}R_{\tau+1}\right]. \tag{8.7.9}$$

In chapters 13 and 14 we shall see many more instances of this equation.

In the next section, we display another market structure in which the one-period pricing kernel $q_{t+1}^t(s^{t+1})$ also plays a decisive role. This structure uses the celebrated one-period “Arrow securities,” the sequential trading of which substitutes perfectly for the comprehensive trading of long horizon claims at time 0.

### 8.8. Sequential trading

This section describes an alternative market structure that preserves both the equilibrium allocation and the key one-period asset-pricing formula (8.7.7).

#### 8.8.1. Arrow securities

We build on an insight of Arrow (1964). At each date $t \geq 0$, only at the history $s^t$ actually realized, trades occur in a complete set of claims to one-period-ahead state-contingent consumption. A competitive equilibrium of this sequential-trading economy attains the same allocation as the competitive equilibrium with all trades at time 0 that we described earlier.

#### 8.8.2. Financial wealth as an endogenous state variable

A key step in constructing a sequential-trading arrangement is to identify a variable to serve as the state in a value function for the consumer at date $t$ and history $s^t$. We find this state by taking an equilibrium allocation and price system for the (Arrow-Debreu) time 0 trading structure and applying a guess-and-verify method. We begin by asking the following question. In the competitive equilibrium where all trading takes place at time 0, what is the implied continuation wealth of consumer $i$ at time $t$ after history $s^t$? The answer is obtained by summing up the value of the consumer’s holdings of claims to current and future consumption at time $t$ and history $s^t$. Since history $s^t$ has been realized, we discard all claims contingent on time $t$ histories $\tilde{s}^t \neq s^t$ that were not realized. Hence, the implied wealth is determined simply by the trades that were undertaken by consumer $i$ at the outset of a time 0 trading equilibrium, when the consumer can be thought of as having sold the entire endowment stream on the right side of budget constraint (8.5.1) in order to acquire the contingent consumption claims on the left side of budget constraint (8.5.1).

The differences in a sequential-trading arrangement are that (Arrow) one-period securities are traded period by period, and that consumers retain the ownership to their endowment processes throughout time. Hence, from the perspective of a sequential-trading arrangement, the wealth of consumer $i$ at a point in time can be decomposed into *financial wealth* and *non-financial wealth*.[9] Financial wealth at time $t$ after history $s^t$ is the consumer’s beginning-of-period holdings of Arrow securities that are contingent on the current state $s_t$ being realized, while the present value of the consumer’s current and future endowment constitutes non-financial wealth. From Arrow’s (1964) insight that the two trading arrangements yield identical equilibrium allocations, a consumer’s financial wealth in a sequential trading equilibrium should be equal to its continuation wealth in a time 0 trading equilibrium minus the continuation value of its current and future endowment (i.e., its non-financial wealth), also evaluated in terms of prices for a time-0-trading competitive equilibrium. Thus, the financial wealth of consumer $i$ at time $t$ after history $s^t$, expressed in terms of the date $t$, history $s^t$ consumption good is

$$\Upsilon_t^i\left(s^t\right) = \sum_{\tau=t}^{\infty}\sum_{s^{\tau}|s^t}q_{\tau}^t\left(s^{\tau}\right)\left[c_{\tau}^i\left(s^{\tau}\right) - y_{\tau}^i\left(s^{\tau}\right)\right]. \tag{8.8.1}$$

> **[Note 9]**　In some applications, financial wealth is also called ‘non-human wealth’ and non-financial wealth is called ‘human wealth’.

Notice that budget constraint (8.5.1) at equality implies that each consumer starts with zero financial wealth at time 0, $\Upsilon_0^i(s^0) = 0$ for all $i$. At $t > 0$, financial wealth $\Upsilon_t^i(s^t)$ typically differs from zero for consumer $i$, but it sums to zero across $i$,

$$\sum_{i=1}^{I}\Upsilon_t^i\left(s^t\right) = 0, \qquad \forall t, s^t,$$

which follows from feasibility constraint (8.2.2) at equality. That is, the Arrow securities that make up financial wealth are in zero net supply – positive holdings of some consumers constitute indebtedness of the other consumers who have issued those securities.

#### 8.8.3. Reopening markets

Formula (8.7.5) takes the form of a pricing function for a complete markets economy with date- and history-contingent commodities whose markets can be regarded as having been reopened at date $\tau$, history $s^{\tau}$, starting from a distribution of wealth implied by the tails of each consumer’s endowment and consumption streams for a complete markets economy that originally convened at $t = 0$. We leave it as an exercise to the reader to prove the following proposition.

PROPOSITION 3: Start from the distribution of time $t$, history $s^t$ financial wealth that is implicit in a time 0 Arrow-Debreu equilibrium. If markets are reopened at date $t$ after history $s^t$, no trades occur. That is, given the price system (8.7.5), all consumers choose to continue the tails of their original consumption plans.

#### 8.8.4. Debt limits

In moving from the Arrow-Debreu economy to one with sequential trading, we propose to match the time $t$, history $s^t$ wealth of the consumer in the sequential economy with the equilibrium tail wealth $\Upsilon_t^i(s^t)$ from the Arrow-Debreu economy computed in equation (8.8.1). But first we have to say something about debt limits, objects that were only implicit in the time 0 budget constraint (8.5.1) in the Arrow-Debreu economy. In moving to the sequential formulation, we restrict asset trades to prevent Ponzi schemes. We want the weakest possible restrictions. We synthesize restrictions that work by starting from the equilibrium allocation of the Arrow-Debreu economy (with time 0 markets), and find some state-by-state debt limits that support the equilibrium allocation that emerged from the Arrow-Debreu economy under a sequential trading arrangement. Often we’ll refer to these weakest possible debt limits as the “natural debt limits.” These limits come from the common sense requirement that it has to be *feasible* for the consumer to repay his state contingent debt in every possible state. Together with our assumption that $c_t^i(s^t)$ must be nonnegative, that feasibility requirement leads to the natural debt limits.

Let $q_{\tau}^t(s^{\tau})$ be the Arrow-Debreu price, denominated in units of the date $t$, history $s^t$ consumption good. Consider the value of the tail of agent $i$’s endowment sequence at time $t$ in history $s^t$:

$$A_t^i\left(s^t\right) = \sum_{\tau=t}^{\infty}\sum_{s^{\tau}|s^t}q_{\tau}^t\left(s^{\tau}\right)y_{\tau}^i\left(s^{\tau}\right). \tag{8.8.2}$$

We call $A_t^i(s^t)$ the *natural debt limit* at time $t$ and history $s^t$. It is the maximal value that agent $i$ can repay starting from that period, assuming that his consumption is zero always. With sequential trading, we shall require that consumer $i$ at time $t-1$ and history $s^{t-1}$ cannot promise to pay more than $A_t^i(s^t)$ conditional on the realization of $s_t$ tomorrow, because it will not be feasible to repay more. Consumer $i$ at time $t-1$ faces one such borrowing constraint for each possible realization of $s_t$.

#### 8.8.5. Sequential trading

There is a sequence of markets in one-period-ahead state-contingent claims. At each date $t \geq 0$, consumers trade claims to date $t+1$ consumption, whose payment is contingent on the realization of $s_{t+1}$. Let $\tilde{a}_t^i(s^t)$ denote the claims to time $t$ consumption, other than its time $t$ endowment $y_t^i(s^t)$, that consumer $i$ brings into time $t$ in history $s^t$. Suppose that $\tilde{Q}_t(s_{t+1}|s^t)$ is a *pricing kernel* to be interpreted as follows: $\tilde{Q}_t(s_{t+1}|s^t)$ is the price of one unit of time $t+1$ consumption, contingent on the realization $s_{t+1}$ at $t+1$, when the history at $t$ is $s^t$. The consumer faces a sequence of budget constraints for $t \geq 0$, where the time $t$, history $s^t$ budget constraint is

$$\tilde{c}_t^i\left(s^t\right) + \sum_{s_{t+1}}\tilde{a}_{t+1}^i\left(s_{t+1}, s^t\right)\tilde{Q}_t\left(s_{t+1}|s^t\right) \leq y_t^i\left(s^t\right) + \tilde{a}_t^i\left(s^t\right). \tag{8.8.3}$$

At time $t$, a consumer chooses $\tilde{c}_t^i(s^t)$ and $\{\tilde{a}_{t+1}^i(s_{t+1}, s^t)\}$, where $\{\tilde{a}_{t+1}^i(s_{t+1}, s^t)\}$ is a vector of claims on time $t+1$ consumption, there being one element of the vector for each value of the time $t+1$ realization of $s_{t+1}$. To rule out Ponzi schemes, we impose the state-by-state borrowing constraints

$$-\tilde{a}_{t+1}^i\left(s^{t+1}\right) \leq A_{t+1}^i\left(s^{t+1}\right), \tag{8.8.4}$$

where $A_{t+1}^i(s^{t+1})$ is computed in equation (8.8.2).

Let $\eta_t^i(s^t)$ and $\nu_t^i(s^t; s_{t+1})$ be nonnegative Lagrange multipliers on the budget constraint (8.8.3) and the borrowing constraint (8.8.4), respectively, for time $t$ and history $s^t$. Form the Lagrangian

$$\begin{aligned} L^i = \sum_{t=0}^{\infty}\sum_{s^t}\bigg\{&\beta^tu_i\left(\tilde{c}_t^i(s^t)\right)\pi_t(s^t) \\ &+ \eta_t^i(s^t)\left[y_t^i(s^t) + \tilde{a}_t^i(s^t) - \tilde{c}_t^i(s^t) - \sum_{s_{t+1}}\tilde{a}_{t+1}^i(s_{t+1}, s^t)\tilde{Q}_t(s_{t+1}|s^t)\right] \\ &+ \sum_{s_{t+1}}\nu_t^i(s^t; s_{t+1})\left[A_{t+1}^i(s^{t+1}) + \tilde{a}_{t+1}^i(s^{t+1})\right]\bigg\}, \end{aligned}$$

for a given initial wealth $\tilde{a}_0^i(s_0)$. First-order conditions for maximizing $L^i$ with respect to $\tilde{c}_t^i(s^t)$ and $\{\tilde{a}_{t+1}^i(s_{t+1}, s^t)\}_{s_{t+1}}$ are

$$\beta^tu_i'\left(\tilde{c}_t^i(s^t)\right)\pi_t(s^t) - \eta_t^i(s^t) = 0, \tag{8.8.5a}$$

$$-\eta_t^i(s^t)\tilde{Q}_t(s_{t+1}|s^t) + \nu_t^i(s^t; s_{t+1}) + \eta_{t+1}^i(s_{t+1}, s^t) = 0, \tag{8.8.5b}$$

for all $s_{t+1}$, $t$, $s^t$. The natural debt limits (8.8.4) do not bind and the Lagrange multipliers $\nu_t^i(s^t; s_{t+1})$ all equal zero for the following reason: if there were any history $s^{t+1}$ leading to a binding natural debt limit, the consumer would from then on have to set consumption equal to zero in order to honor its debt. Because the consumer’s utility function satisfies the Inada condition $\lim_{c\downarrow 0}u_i'(c) = +\infty$, that would mean that all future marginal utilities would be infinite. Thus, it would be easy to find alternative affordable allocations that yield higher expected utility by postponing earlier consumption to periods after such a binding constraint.

After setting $\nu_t^i(s^t; s_{t+1}) = 0$ in equation (8.8.5b), the first-order conditions imply the following restrictions on the optimal consumption allocation:

$$\tilde{Q}_t\left(s_{t+1}|s^t\right) = \beta\frac{u_i'\left(\tilde{c}_{t+1}^i(s^{t+1})\right)}{u_i'\left(\tilde{c}_t^i(s^t)\right)}\pi_t\left(s^{t+1}|s^t\right), \tag{8.8.6}$$

for all $s_{t+1}$, $t$, $s^t$.

DEFINITION: A *distribution of wealth* is a vector $\vec{a}_t(s^t) = \{\tilde{a}_t^i(s^t)\}_{i=1}^{I}$ satisfying $\sum_i \tilde{a}_t^i(s^t) = 0$.

DEFINITION: A *competitive equilibrium with sequential trading of one-period Arrow securities* is an initial distribution of wealth $\vec{a}_0(s_0)$, a collection of borrowing limits $\{A_t^i(s^t)\}$ satisfying (8.8.2) for all $i$, for all $t$, and for all $s^t$, a feasible allocation $\{\tilde{c}^i\}_{i=1}^{I}$, and pricing kernels $\tilde{Q}_t(s_{t+1}|s^t)$ such that **(a)** given the pricing kernels and $\tilde{a}_0^i(s_0)$ and the borrowing limits $\{A_t^i(s^t)$ for all $i$, the consumption allocation $\tilde{c}^i$ and portfolio $\{\tilde{a}_{t+1}^i(s_{t+1}, s^t)\}$ solves the consumer’s problem for all $i$; and **(b)** for all realizations of $\{s^t\}_{t=0}^{\infty}$, allocations and portfolios $\{\tilde{c}_t^i(s^t), \{\tilde{a}_{t+1}^i(s_{t+1}, s^t)\}\}_i$ satisfy $\sum_i \tilde{c}_t^i(s^t) = \sum_i y_t^i(s^t)$ and $\sum_i \tilde{a}_{t+1}^i(s_{t+1}, s^t) = 0$.

This definition leaves open the initial distribution of wealth. We’ll say more about the initial distribution of wealth soon.

#### 8.8.6. Equivalence of allocations

By making an appropriate guess about the form of the pricing kernels, it is easy to show that a competitive equilibrium allocation of the complete markets model with time 0 trading is also an allocation for a competitive equilibrium with sequential trading of one-period Arrow securities, one with a particular initial distribution of wealth. Thus, take $q_t^0(s^t)$ as given from the Arrow-Debreu equilibrium and suppose that the pricing kernel $\tilde{Q}_t(s_{t+1}|s^t)$ makes the following recursion true:

$$q_{t+1}^0\left(s^{t+1}\right) = \tilde{Q}_t\left(s_{t+1}|s^t\right)q_t^0\left(s^t\right),$$

or

$$\tilde{Q}_t\left(s_{t+1}|s^t\right) = q_{t+1}^t\left(s^{t+1}\right), \tag{8.8.7}$$

where recall that $q_{t+1}^t(s^{t+1}) = \frac{q_{t+1}^0(s^{t+1})}{q_t^0(s^t)}$.

Let $\{c_t^i(s^t)\}$ be a competitive equilibrium allocation in the Arrow-Debreu economy. If equation (8.8.7) is satisfied, that allocation is also a sequential-trading competitive equilibrium allocation. To show this fact, take the consumer’s first-order conditions (8.5.4) for the Arrow-Debreu economy from two successive periods and divide one by the other to get

$$\frac{\beta u_i'\left[c_{t+1}^i(s^{t+1})\right]\pi\left(s^{t+1}|s^t\right)}{u_i'\left[c_t^i(s^t)\right]} = \frac{q_{t+1}^0\left(s^{t+1}\right)}{q_t^0\left(s^t\right)} = \tilde{Q}_t\left(s_{t+1}|s^t\right). \tag{8.8.8}$$

If the pricing kernel satisfies equation (8.8.7), this equation is equivalent with the first-order condition (8.8.6) for the sequential-trading competitive equilibrium economy. It remains for us to choose the initial wealth of the sequential-trading equilibrium so that the sequential-trading competitive equilibrium duplicates the Arrow-Debreu competitive equilibrium allocation.

We conjecture that the initial wealth vector $\vec{a}_0(s_0)$ of the sequential-trading economy should be chosen to be the zero vector. This is a natural conjecture, because it means that each consumer must rely on its own endowment stream to finance consumption, in the same way that consumers are constrained to finance their history-contingent purchases for the infinite future at time 0 in the Arrow-Debreu economy. To prove that the conjecture is correct, we must show that the zero initial wealth vector enables consumer $i$ to finance $\{c_t^i(s^t)\}$ and leaves no room to increase consumption in any period after any history.

The proof proceeds by guessing that, at time $t \geq 0$ and history $s^t$, consumer $i$ chooses a portfolio given by $\tilde{a}_{t+1}^i(s_{t+1}, s^t) = \Upsilon_{t+1}^i(s^{t+1})$ for all $s_{t+1}$. The value of this portfolio expressed in terms of the date $t$, history $s^t$ consumption good is

$$\begin{aligned} \sum_{s_{t+1}}\tilde{a}_{t+1}^i\left(s_{t+1}, s^t\right)\tilde{Q}_t\left(s_{t+1}|s^t\right) &= \sum_{s^{t+1}|s^t}\Upsilon_{t+1}^i\left(s^{t+1}\right)q_{t+1}^t\left(s^{t+1}\right) \\ &= \sum_{\tau=t+1}^{\infty}\sum_{s^{\tau}|s^t}q_{\tau}^t\left(s^{\tau}\right)\left[c_{\tau}^i\left(s^{\tau}\right) - y_{\tau}^i\left(s^{\tau}\right)\right], \end{aligned} \tag{8.8.9}$$

where we have invoked expressions (8.8.1) and (8.8.7).[10] To demonstrate that consumer $i$ can afford this portfolio strategy, we now use budget constraint (8.8.3) to compute the implied consumption plan $\{\tilde{c}_{\tau}^i(s^{\tau})\}$. First, in the initial period $t = 0$ with $\tilde{a}_0^i(s_0) = 0$, substitution of equation (8.8.9) into budget constraint (8.8.3) at equality yields

$$\tilde{c}_0^i(s_0) + \sum_{t=1}^{\infty}\sum_{s^t}q_t^0\left(s^t\right)\left[c_t^i\left(s^t\right) - y_t^i(s^t)\right] = y_t^i(s_0) + 0.$$

This expression together with budget constraint (8.5.1) at equality imply $\tilde{c}_0^i(s_0) = c_0^i(s_0)$. In other words, the proposed portfolio is affordable in period 0 and the associated consumption plan is the same as in the competitive equilibrium of the Arrow-Debreu economy. In all consecutive future periods $t > 0$ and histories $s^t$, we replace $\tilde{a}_t^i(s^t)$ in constraint (8.8.3) by $\Upsilon_t^i(s^t)$, and after noticing that the value of the asset portfolio in (8.8.9) can be written as

$$\sum_{s_{t+1}}\tilde{a}_{t+1}^i\left(s_{t+1}, s^t\right)\tilde{Q}_t\left(s_{t+1}|s^t\right) = \Upsilon_t^i\left(s^t\right) - \left[c_t^i\left(s^t\right) - y_t^i\left(s^t\right)\right], \tag{8.8.10}$$

it follows immediately from (8.8.3) that $\tilde{c}_t^i(s^t) = c_t^i(s^t)$ for all periods and histories.

> **[Note 10]**　We have also used the following identities,

$$q_{\tau}^{t+1}\left(s^{\tau}\right)q_{t+1}^t\left(s^{t+1}\right) = \frac{q_{\tau}^0\left(s^{\tau}\right)}{q_{t+1}^0\left(s^{t+1}\right)}\frac{q_{t+1}^0\left(s^{t+1}\right)}{q_t^0\left(s^t\right)} = q_{\tau}^t\left(s^{\tau}\right) \text{ for } \tau > t.$$

We have shown that the proposed portfolio strategy attains the same consumption plan as in the competitive equilibrium of the Arrow-Debreu economy, but what precludes consumer $i$ from further increasing current consumption by reducing some component of the asset portfolio? The answer lies in the debt limit restrictions to which the consumer must adhere. In particular, if the consumer wants to ensure that consumption plan $\{c_\tau^i(s^\tau)\}$ can be attained starting next period in all possible future states, the consumer should subtract the value of this commitment to future consumption from the natural debt limit in (8.8.2). Thus, the consumer is facing a state-by-state borrowing constraint that is more restrictive than restriction (8.8.4): for any $s^{t+1}$,

$$-\tilde{a}_{t+1}^i\left(s^{t+1}\right) \leq A_{t+1}^i\left(s^{t+1}\right) - \sum_{\tau=t+1}^{\infty}\sum_{s^\tau|s^{t+1}}q_\tau^{t+1}\left(s^\tau\right)c_\tau^i\left(s^\tau\right) = -\Upsilon_{t+1}^i\left(s^{t+1}\right),$$

or

$$\tilde{a}_{t+1}^i\left(s^{t+1}\right) \geq \Upsilon_{t+1}^i\left(s^{t+1}\right).$$

Hence, consumer $i$ does not want to increase consumption at time $t$ by reducing next period’s wealth below $\Upsilon_{t+1}^i(s^{t+1})$ because that would jeopardize attaining the preferred consumption plan that satisfies first-order conditions (8.8.6) for all future periods and histories.
