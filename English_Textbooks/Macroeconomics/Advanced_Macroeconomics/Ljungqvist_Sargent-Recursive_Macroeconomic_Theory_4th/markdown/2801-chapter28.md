---
title: "Chapter 28 Credit and Currency"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1210–1218"
printed_pages: "1171–1179"
transcribed: "2026-12-24"
---

### 28.1. Credit and currency with long-lived agents

This chapter describes Townsend's (1980) turnpike model of money and puts it to work. The model uses a particular pattern of heterogeneity of endowments and locations to create a demand for currency. The model is more primitive than the shopping time model of chapter 27. As with the overlapping generations model, the turnpike model starts from a setting in which diverse intertemporal endowment patterns across agents prompt borrowing and lending. If something prevents loan markets from operating, it is possible that an unbacked currency can play a role in helping agents smooth their consumption over time. Following Townsend, we shall eventually appeal to locational heterogeneity as the force that causes loan markets to fail in this way.

The turnpike model can be viewed as a simplified version of the stochastic model proposed by Truman Bewley (1980). We use the model to study a number of interrelated issues and theories, including (1) a permanent income model of consumption, (2) a Ricardian doctrine that government borrowing and taxes have equivalent economic effects, (3) some restrictions on the operation of private loan markets needed in order that unbacked currency be valued, (4) a theory of inflationary finance, (5) a theory of the optimal inflation rate and the optimal behavior of the currency stock over time, (6) a "legal restrictions" theory of inflationary finance, and (7) a theory of exchange rate indeterminacy.[1]

> **[Note 1]**　Some of the analysis in this chapter follows Manuelli and Sargent (2010). Also see Chatterjee and Corbae (1996) and Ireland (1994) for analyses of policies within a turnpike environment.

### 28.2. Preferences and endowments

There is one consumption good. It cannot be produced or stored. The total amount of goods available each period is constant at $N$. There are $2N$ households, divided into equal numbers $N$ of two types, according to their endowment sequences. The two types of households, dubbed odd and even, have endowment sequences

$$\{y_t^o\}_{t=0}^{\infty} = \{1,0,1,0,\ldots\},$$

$$\{y_t^e\}_{t=0}^{\infty} = \{0,1,0,1,\ldots\}.$$

Households of both types order consumption sequences $\{c_t^h\}$ according to the common utility function

$$U = \sum_{t=0}^{\infty}\beta^t u(c_t^h),$$

where $\beta\in(0,1)$, and $u(\cdot)$ is twice continuously differentiable, increasing, and strictly concave, and satisfies

$$\lim_{c\downarrow 0} u'(c) = +\infty. \tag{28.2.1}$$

### 28.3. Complete markets

As a benchmark, we study a version of the economy with complete markets. Later, we shall more or less arbitrarily shut down many of the markets to make room for money.

#### 28.3.1. A Pareto problem

Consider the following Pareto problem: Let $\theta\in[0,1]$ be a weight indexing how much a social planner likes odd agents. The problem is to choose consumption sequences $\{c_t^o,c_t^e\}_{t=0}^{\infty}$ to maximize

$$\theta \sum_{t=0}^{\infty}\beta^t u(c_t^o) + (1-\theta)\sum_{t=0}^{\infty}\beta^t u(c_t^e), \tag{28.3.1}$$

subject to

$$c_t^e + c_t^o = 1,\quad t\geq 0. \tag{28.3.2}$$

The first-order conditions are

$$\theta u'(c_t^o) - (1-\theta)u'(c_t^e) = 0.$$

Substituting the constraint (28.3.2) into this first-order condition and rearranging gives the condition

$$\frac{u'(c_t^o)}{u'(1-c_t^o)} = \frac{1-\theta}{\theta}. \tag{28.3.3}$$

Since the right side is independent of time, the left must be also, so that condition (28.3.3) determines the one-parameter family of optimal allocations

$$c_t^o = c^o(\theta),\quad c_t^e = 1-c^o(\theta).$$

#### 28.3.2. A complete markets equilibrium

A household takes the price sequence $\{q_t^0\}$ as given and chooses a consumption sequence to maximize $\sum_{t=0}^{\infty}\beta^t u(c_t)$ subject to the budget constraint

$$\sum_{t=0}^{\infty}q_t^0 c_t \leq \sum_{t=0}^{\infty}q_t^0 y_t.$$

The household's Lagrangian is

$$L = \sum_{t=0}^{\infty}\beta^t u(c_t) + \mu\sum_{t=0}^{\infty}q_t^0(y_t-c_t),$$

where $\mu$ is a nonnegative Lagrange multiplier. The first-order conditions for the household's problem are

$$\beta^t u'(c_t) \leq \mu q_t^0,\quad = \text{ if } c_t > 0.$$

**DEFINITION 1:** A *competitive equilibrium* is a price sequence $\{q_t^0\}_{t=0}^{\infty}$ and an allocation $\{c_t^o,c_t^e\}_{t=0}^{\infty}$ that have the property that (a) given the price sequence, the allocation solves the optimum problem of households of both types; and (b) $c_t^o + c_t^e = 1$ for all $t\geq 0$.

To find an equilibrium, we have to produce an allocation and a price system for which we can verify that the first-order conditions of both households are satisfied. We start with a guess inspired by the constant-consumption property of the Pareto optimal allocation. We guess that $c_t^o = c^o, c_t^e = c^e\ \forall t$, where $c^e + c^o = 1$. This guess and the first-order condition for the odd agents imply

$$q_t^0 = \frac{\beta^t u'(c^o)}{\mu^o},$$

or

$$q_t^0 = q_0^0\beta^t, \tag{28.3.4}$$

where we are free to normalize by setting $q_0^0 = 1$. For odd agents, the right side of the budget constraint evaluated at the prices given in equation (28.3.4) is then

$$\frac{1}{1-\beta^2},$$

and for even households it is

$$\frac{\beta}{1-\beta^2}.$$

The left side of the budget constraint evaluated at these prices is

$$\frac{c^i}{1-\beta},\quad i = o, e.$$

For both of the budget constraints to be satisfied with equality, we evidently require that

$$c^o = \frac{1}{\beta+1} \tag{28.3.5}$$

$$c^e = \frac{\beta}{\beta+1}.$$

The price system given by equation (28.3.4) and the constant-over-time allocations given by equations (28.3.5) are a competitive equilibrium.

Notice that the competitive equilibrium allocation corresponds to a particular Pareto optimal allocation.

#### 28.3.3. Ricardian proposition

We temporarily add a government to the model. The government levies lump-sum taxes on agents of type $i=o,e$ at time $t$ of $\tau_t^i$. The government uses the proceeds to finance a constant level of government purchases of $G\in(0,1)$ each period $t$. Consumer $i$'s budget constraint is

$$\sum_{t=0}^{\infty}q_t^0 c_t^i \leq \sum_{t=0}^{\infty}q_t^0(y_t^i-\tau_t^i).$$

The government's budget constraint is

$$\sum_{t=0}^{\infty}q_t^0 G = \sum_{i=o,e}\sum_{t=0}^{\infty}q_t^0\tau_t^i.$$

We modify Definition 1 as follows:

**DEFINITION 2:** A *competitive equilibrium* is a price sequence $\{q_t^0\}_{t=0}^{\infty}$, a tax system $\{\tau_t^o,\tau_t^e\}_{t=0}^{\infty}$, and an allocation $\{c_t^o,c_t^e,G_t\}_{t=0}^{\infty}$ such that given the price system and the tax system the following conditions hold: (a) the allocation solves each consumer's optimum problem; (b) the government budget constraint is satisfied for all $t\geq 0$; and (c) $N(c_t^o + c_t^e) + G_t = N$ for all $t\geq 0$.

Let the present value of the taxes imposed on consumer $i$ be $\tau^i \equiv \sum_{t=0}^{\infty}q_t^0\tau_t^i$. Then it is straightforward to verify that the equilibrium price system is still equation (28.3.4) and that equilibrium allocations are

$$c^o = \frac{1}{\beta+1} - \tau^o(1-\beta)$$

$$c^e = \frac{\beta}{\beta+1} - \tau^e(1-\beta).$$

This equilibrium features a "Ricardian proposition":

**PROPOSITION:** The equilibrium is invariant to changes in the timing of tax collections that leave unaltered the present value of lump-sum taxes assigned to each agent.

#### 28.3.4. Loan market interpretation

Define total time $t$ tax collections as $\tau_t = \sum_{i=o,e}\tau_t^i$, and write the government's budget constraint as

$$(G_0-\tau_0) = \sum_{t=1}^{\infty}\frac{q_t^0}{q_0^0}(\tau_t-G_t) \equiv B_1,$$

where $B_1$ can be interpreted as government debt issued at time 0 and due at time 1. Notice that $B_1$ equals the present value of the future (i.e., from time 1 onward) government *surpluses* $(\tau_t-G_t)$. The government's budget constraint can also be represented as

$$\frac{q_0^0}{q_1^0}(G_0-\tau_0) + (G_1-\tau_1) = \sum_{t=2}^{\infty}\frac{q_t^0}{q_1^0}(\tau_t-G_t) \equiv B_2,$$

or

$$R_1 B_1 + (G_1-\tau_1) = B_2,$$

where $R_1 = \frac{q_0^0}{q_1^0}$ is the gross rate of return between time 0 and time 1, measured in time 1 consumption goods per unit of time 0 consumption good. More generally, we can represent the government's budget constraint by the sequence of budget constraints

$$R_t B_t + (G_t-\tau_t) = B_{t+1},\quad t\geq 0,$$

subject to the boundary condition $B_0 = 0$. In the equilibrium computed here, $R_t = \beta^{-1}$ for all $t\geq 1$.

Similar manipulations of consumers' budget constraints can be used to express them in terms of sequences of one-period budget constraints. That no opportunities are lost to the government or the consumers by representing the budget sets in this way lies behind the following fact: The Arrow-Debreu allocation in this economy can be implemented with a sequence of one-period loan markets.

### 28.4. A monetary economy

In the following section, we shut down *all* loan markets, and also set government expenditures $G=0$.

We keep preferences and endowment patterns as they were in the preceding economy, but we rule out all intertemporal trades achieved through borrowing and lending or trading of future-dated consumptions. We replace complete markets with a fiat money mechanism. At time 0, the government endows each of the $N$ even agents with $M/N$ units of an unbacked or inconvertible currency. Odd agents are initially endowed with zero units of the currency. Let $p_t$ be the time $t$ price level, denominated in dollars per time $t$ consumption good. We seek an equilibrium in which currency is valued $(p_t < +\infty\ \forall t\geq 0)$ and in which each period agents not endowed with goods pass currency to agents who are endowed with goods. Contemporaneous exchanges of currency for goods are the only exchanges that we, the model builders, permit. (Later, Townsend will give us a defense or reinterpretation of this high-handed shutting down of markets.)

Given the sequence of prices $\{p_t\}_{t=0}^{\infty}$, the household's problem is to choose nonnegative sequences $\{c_t,m_t\}_{t=0}^{\infty}$ to maximize $\sum_{t=0}^{\infty}\beta^t u(c_t)$ subject to

$$m_t + p_t c_t \leq p_t y_t + m_{t-1},\quad t\geq 0, \tag{28.4.1}$$

where $m_t$ is currency held from $t$ to $t+1$. Form the household's Lagrangian

$$L = \sum_{t=0}^{\infty}\beta^t\{u(c_t) + \lambda_t(p_t y_t + m_{t-1}-m_t-p_t c_t)\},$$

where $\{\lambda_t\}$ is a sequence of nonnegative Lagrange multipliers. The household's first-order conditions for $c_t$ and $m_t$, respectively, are

$$u'(c_t) \leq \lambda_t p_t,\quad = \text{ if } c_t > 0,$$

$$-\lambda_t + \beta\lambda_{t+1} \leq 0,\quad = \text{ if } m_t > 0.$$

Substituting the first condition at equality into the second gives

$$\frac{\beta u'(c_{t+1})}{p_{t+1}} \leq \frac{u'(c_t)}{p_t},\quad = \text{ if } m_t > 0. \tag{28.4.2}$$

**DEFINITION 3:** A *competitive equilibrium* is an allocation $\{c_t^o,c_t^e\}_{t=0}^{\infty}$, nonnegative money holdings $\{m_t^o,m_t^e\}_{t=-1}^{\infty}$, and a nonnegative price level sequence $\{p_t\}_{t=0}^{\infty}$ such that (a) given the price level sequence and $(m_{-1}^o,m_{-1}^e)$; the allocation solves the optimum problems of both types of households; and (b) $c_t^o + c_t^e = 1$, $m_{t-1}^o + m_{t-1}^e = M/N$, for all $t\geq 0$.

The periodic nature of the endowment sequences prompts us to guess the following two-parameter form of stationary equilibrium:

$$\{c_t^o\}_{t=0}^{\infty} = \{c_0,1-c_0,c_0,1-c_0,\ldots\}, \tag{28.4.3}$$

$$\{c_t^e\}_{t=0}^{\infty} = \{1-c_0,c_0,1-c_0,c_0,\ldots\},$$

and $p_t = p$ for all $t\geq 0$. To determine the two undetermined parameters $(c_0,p)$, we use the first-order conditions and budget constraint of the odd agent at time 0. His endowment sequence for periods 0 and 1, $(y_0^o,y_1^o) = (1,0)$, and the Inada condition (28.2.1) ensure that both of his first-order conditions at time 0 will hold with equality. That is, his desire to set $c_0^o > 0$ can be met by consuming some of the endowment $y_0^o$, and the only way for him to secure consumption in the following period 1 is to hold strictly positive money holdings $m_0^o > 0$. From his first-order conditions at equality, we obtain

$$\frac{\beta u'(1-c_0)}{p} = \frac{u'(c_0)}{p},$$

which implies that $c_0$ is to be determined as the root of

$$\beta - \frac{u'(c_0)}{u'(1-c_0)} = 0. \tag{28.4.4}$$

Because $\beta < 1$, it follows that $c_0 \in (.5,1)$. To determine the price level, we use the odd agent's budget constraint at $t=0$, evaluated at $m_{-1}^o = 0$ and $m_0^o = M/N$, to get

$$p c_0 + M/N = p\cdot 1,$$

or

$$p = \frac{M}{N(1-c_0)}. \tag{28.4.5}$$

![Figure 28.4.1](../images/chapter28/fig28-4-1-tradeoff-time-t-and-t-plus-1.png)

**Figure 28.4.1:** The trade-off between time $t$ and time $(t+1)$ consumption faced by agent $o(e)$ in equilibrium for $t$ even (odd). For $t$ even, $c_t^o = c_0$, $c_{t+1}^o = 1-c_0$, $m_t^o = p(1-c_0)$, and $m_{t+1}^o = 0$. The slope of the indifference curve at $X$ is $-u'(c_t^h)/\beta u'(c_{t+1}^h) = -u'(c_0)/\beta u'(1-c_0) = -1$, and the slope of the indifference curve at $Y$ is $-u'(1-c_0)/\beta u'(c_0) = -1/\beta^2$.

From equation (28.4.4), it follows that for $\beta < 1$, $c_0 > 0.5$ and $1-c_0 < 0.5$. Thus, both types of agents experience fluctuations in their consumption sequences in this monetary equilibrium. Because Pareto optimal allocations have constant consumption sequences for each type of agent, this equilibrium allocation is not Pareto optimal.
