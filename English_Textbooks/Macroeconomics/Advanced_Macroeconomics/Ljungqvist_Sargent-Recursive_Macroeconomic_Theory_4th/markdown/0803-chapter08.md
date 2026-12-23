---
title: "Chapter 8 Equilibrium with Complete Markets (Exercises)"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "340-369"
printed_pages: "301-330"
transcribed: "2026-12-23"
---

It now follows from (8.C.13) that if both consumers have the same discount factor, $\beta_1=\beta_2$, and if both hold the same true beliefs $\pi^1(s)=\pi^2(s)=\pi(s)$ for all $s\in S$, then the ratio of consumer 1's consumption to consumer 2's consumption diverges to $+\infty$. Given that feasibility (market clearing) imposes an upper bound on consumer 1's consumption, $c_t^1(s^t)\leq Y_t(s^t)$, we conclude that $c_T^2(s^T)\to 0$ as $T$ goes to infinity, i.e., consumer 2's consumption vanishes with probability one. In contrast, in a complete market economy, the consumption allocation would be invariant to calendar time and just depend on the aggregate endowment realization (and a set of time-invariant Pareto weights).

Actually, our finding in this example does not depend on the beliefs held by consumer 2, since his subjective probabilities $\{\pi^2(s);s\in S\}$ are absent from equilibrium expression (8.C.13). For the sake of the argument, suppose that consumer 2 holds the true beliefs but that consumer 1 has incorrect beliefs. As shown above, for $\{\pi^1(s);s\in S\}$ sufficiently close to $\{\pi(s);s\in S\}$, consumer 2's consumption eventually vanishes. This differs from the outcome in the complete market economy that we studied in section 8.B.1, where the consumer with the true beliefs would eventually consume the entire aggregate endowment.

Using the same line of reasoning, another implication of (8.C.13) is that even if consumer 1 is marginally less patient than consumer 2, $\beta_1<\beta_2$, and allowing for the possibility that consumer 1 also has marginally incorrect beliefs, it still follows that consumer 2's consumption goes to zero as time goes to infinity. The consumption of a more patient consumer with more accurate beliefs could not vanish in a complete market economy.

#### 8.C.3. Beneficial market incompleteness

Modifying the preceding example, we now assume that the preference parameter of consumer 1 is $\gamma=1$, i.e., both consumers have a logarithmic utility function, and that discount factors are identical, $\beta_1=\beta_2=\beta$. According to (8.C.11), $\xi^1(\tilde{s})=1$ for all $\tilde{s}\in S$ and hence, the consumption ratio $c_t^1(\tilde{s}^t)/c_t^2(\tilde{s}^t)$ in (8.C.13) remains constant over time. In this incomplete markets economy, it turns out that the consumption allocation does not depend on whether consumers' beliefs are correct or incorrect. Furthermore, the allocation equals the allocation that would prevail in a complete markets economy with correct beliefs. This outcome motivates our section title `'beneficial'` market incompleteness; we use quotation marks to acknowledge a paternalistic view that the welfare of consumers who maximize expected utility are to be evaluated from the perspective of true probabilities.[22]

> **[Note 22]**　One qualification to calling it 'beneficial' market incompleteness is that an consumer with subjective probabilities that differ from the true probabilities would at any point in time prefer to make other choices if there were complete rather than incomplete markets and thus, the consumer is constantly under the subjective perception of being deprived of preferable options that he could have chosen under complete markets. One countercriticism in favor of the paternalistic view is that with utility functions defined over actual consumption at each point in time, what matters are the histories of consumption that will eventually be realized. That is, there is no loss of utility *per se* from a deluded consumer holding dismal subjective beliefs about future consequences of having had to make choices from a restricted set of options. But rather, market incompleteness is beneficial by compelling the consumer period-by-period to choose a better allocation (in terms of expected utility under the true probability distribution).

First, we compute the allocation of a complete markets economy in which everyone has correct beliefs. Referring to our sections 8.6.1 and 8.6.2 analysis of an economy with a common utility function of the constant relative risk-aversion (CRRA) form, an equilibrium allocation assigns consumers constant fractions of the aggregate endowment at all times and histories. Those fractions equal consumers' shares of the aggregate present-value wealth evaluated at the competitive equilibrium price vector. Let $\lambda_i$ denote the consumption share of consumer $i$. Using the good in period 0 as numeraire, Arrow-Debreu security prices are

$$q_t^0(s^t)=\beta^t\pi_t(s^t)\frac{[\lambda_iY_t(s^t)]^{-1}}{[\lambda_iY_0(s^0)]^{-1}}=\beta^t\pi_t(s^t)\frac{Y_0(s^0)}{Y_t(s^t)}. \tag{8.C.15}$$

The value of consumer 1's wealth is $\sum_{t=1}^\infty\sum_{s^t}q_t^0(s^t)Y_t(s^t)$ and consumer 2's wealth is $Y_0(s^0)$, so the share $\lambda_2$ of consumer 2 is

$$\lambda_2=\frac{Y_0(s^0)}{Y_0(s^0)+\sum_{t=1}^{\infty}\sum_{s^t}q_t^0(s^t)Y_t(s^t)}=\frac{Y_0(s^0)}{Y_0(s^0)+\frac{\beta Y_0(s^0)}{1-\beta}}=1-\beta, \tag{8.C.16}$$

where the second equality invokes the equilibrium expression for prices (8.C.15). The corresponding consumption share of consumer 1 is $\lambda_1=\beta$.

Second, we verify that regardless of whether consumers' beliefs are correct, the allocation equals the equilibrium allocation for the incomplete markets economy. We have already verified equality for $t=0$ because the allocation $c_0^2(s^0)=\lambda_2Y_0(s^0)=(1-\beta)Y_0(s^0)$ is indeed the consumption of consumer 2 in an incomplete market economy, as given by (8.C.5a), where consumer 2 consumes a fraction $(1-\beta)$ of his initially accumulated wealth $a_0^2(s^0)=Y_0(s^0)$. To confirm that it is the equilibrium allocation for all future periods, we conjecture that consumption shares $(\lambda_1,\lambda_2)$ constitute an incomplete market equilibrium, then compute the implied equilibrium prices $p_t(s^t)$ from Euler equations. Next, given those prices, we compute consumers' choices of consumption and verify that they coincide with the conjectured consumption shares $(\lambda_1,\lambda_2)$. We do this with consumer 2's Euler equation (8.C.6),

$$p_t(s^t)=\beta\frac{Y_{t+1}(\tilde{s}^{t+1})[\lambda_2Y_{t+1}(\tilde{s}^{t+1})]^{-1}}{[\lambda_2Y_t(s^t)]^{-1}}=\beta Y_t(s^t). \tag{8.C.17}$$

Given these prices, we use consumer 2's decision rule in (8.C.5b) to compute his asset choice at time 0, $b_1^2(s^0)=\beta Y_0(s^0)/p_0(s^0)=1$, i.e., consumer 2 purchases one unit of the asset with asset payoffs next period equal to $\mu_1(s^1)=Y_1(s^1)$. It follows that consumer 2's beginning-of-period wealth in period 1 is $a_1^2(s^1)=Y_1(s^1)$, so we can apply the same reasoning to period 1: according to decision rules (8.C.5), consumer 2 consumes a fraction $(1-\beta)$ of $a_1^2(s^1)$ and saves the rest by purchasing assets $b_2^2(s^1)=\beta a_1^2(s^1)/p_1(s^1)=1$. This continues *ad infinitum*, where in each period, consumer 2 lends a fraction $\beta$ of his accumulated wealth to consumer 1 in exchange for consumer 1's entire endowment next period. In this way we verify our conjecture that the incomplete market economy has an equilibrium allocation with constant consumption shares $(\lambda_1,\lambda_2)=(\beta,1-\beta)$. Because our argument has not involved any mathematical expectations, consumers' beliefs can be either correct or incorrect.[23]

> **[Note 23]**　Why don't consumers' beliefs matter in the incomplete markets economy? Actually, our assertion that no expectations were involved in the above reasoning is subject to a qualification. That qualification is best seen by replacing consumer 2's Euler equation in the above reasoning with that of consumer 1, as given by (8.C.4). This switch reinserts expectations into our reasoning, but as before for consumer 2 in (8.C.6), these expectations now also vanish for consumer 1 when the product $\mu_{t+1}(s^{t+1})[c_{t+1}^1(s^{t+1})]^{-1}$ is constant across realizations of next period's stochastic event $s_{t+1}$.

What features of the example explain why the equilibrium allocation of the incomplete market economy, with or without correct beliefs, equals that of the complete market economy with correct beliefs? Starting with the case of correct beliefs, we know from section 8.6.1 that a common utility function of the constant relative risk-aversion (CRRA) form implies that an efficient allocation prescribes that each consumer consumes a constant share of the aggregate endowment in all periods and all states. So it seems to be important that the exogenously specified payoffs of the single asset in the incomplete market economy are perfectly correlated with the aggregate endowment.

What role is played by the exogenous package of Arrow securities implicit in the single asset in the incomplete market economy? How can we be certain that this mix can support the same allocation that would prevail in a complete market economy? The answer is that consumer 1 owns the entire aggregate endowment after period 0 and hence, the efficient risk sharing characterized here by having each distinct consumer consume a constant fraction of the aggregate endowment can be achieved by trading Arrow securities for each possible state next period in proportion to the realizations of the aggregate endowment in those states. The trades implicit in the bundle associated with the single asset in the incomplete market economy accomplish exactly this.

## Exercises

*Exercise 8.1*　**Family economics, I**

There is one consumption good and one input, labor. A family has two members named 1 and 2. The family is run by person 1. His welfare function is

$$\lambda_1\log c_1+\lambda_2[\log c_2-n_2],$$

where $\lambda_1$ and $\lambda_2$ are positive Pareto weights, $c_1,c_2$ are consumption of person 1 and person 2, respectively, and $n_2$ is labor supplied by person 2. Person 2 has no labor but is endowed with $s$ units of the consumption good, where $s>0$. Feasible allocations satisfy

$$c_1+c_2\leq n_2+s.$$

**a.**　Formulate the Pareto problem as a Lagrangian.

**b.**　Solve the Pareto problem for an optimal allocation and Lagrange multiplier.

**c.**　Interpret the Lagrange multiplier as a “shadow price”, and tell the object of which it is the shadow price.

**d.**　Describe how the family could be reorganized as a competitive economy, being careful to identify an initial distribution of property and a price system.

**e.**　Compute a competitive equilibrium of the economy that you identified in part **d**.

**f.**　Please tell how $n_2$ would respond to different values of $s$.

*Exercise 8.2*　**Family economics, II**

Modify the economy in exercise 8.1 in the following way only. Instead of being endowed with $s$ units of consumption, household 1 is endowed with 1 unit of the consumption good; and one unit of labor now produces $sn_2$ units of the consumption good, where $s>0$. So a feasible allocation now satisfies

$$c_1+c_2\leq sn_2+1.$$

Preferences are identical with those described in exercise 8.25. Please answer counterparts of parts **a** – **f** for this family.

*Exercise 8.3*　**Existence of representative consumer**

Suppose consumers 1 and 2 have one-period utility functions $u(c_1)$ and $w(c_2)$, respectively, where $u$ and $w$ are both increasing, strictly concave, twice differentiable functions of a scalar consumption rate. Let $c>0$ be the total amount of the single consumption good available to be allocated between consumers 1 and 2. Where $\theta\in(0,1)$ is a Pareto weight, consider the Pareto problem:

$$v_\theta(c)=\max_{\{c_1,c_2\}}[\theta u(c_1)+(1-\theta)w(c_2)]$$

subject to the constraint $c_1+c_2=c$. Show that the solution of this problem has the form of a concave utility function $v_\theta(c)$, which depends on the Pareto weight $\theta$. Where $\{c_1(c,\theta),c_2(c,\theta)\}$ is a Pareto optimal allocation, show that $v_\theta'(c)=\theta u'(c_1(c,\theta))=(1-\theta)w'(c_2(c,\theta))$.

The function $v_\theta(c)$ is the utility function of a *representative consumer*. A representative consumer always lurks within a complete markets competitive equilibrium even with heterogeneous preferences. At a competitive equilibrium, the marginal utilities of the representative agent and each and every agent are proportional.

*Exercise 8.4*　**Term structure of interest rates**

Consider an economy with a single consumer. There is one good in the economy, which arrives in the form of an exogenous endowment obeying[24]

$$y_{t+1}=\lambda_{t+1}y_t,$$

where $y_t$ is the endowment at time $t$ and $\{\lambda_{t+1}\}$ is governed by a two-state Markov chain with transition matrix

$$P=\begin{bmatrix}p_{11}&1-p_{11}\\1-p_{22}&p_{22}\end{bmatrix},$$

and initial distribution $\pi_\lambda=\begin{bmatrix}\pi_0&1-\pi_0\end{bmatrix}$. The value of $\lambda_t$ is given by $\bar{\lambda}_1=.98$ in state 1 and $\bar{\lambda}_2=1.03$ in state 2. Assume that the history of $y_s,\lambda_s$ up to $t$ is observed at time $t$. The consumer has endowment process $\{y_t\}$ and has preferences over consumption streams that are ordered by

$$E_0\sum_{t=0}^\infty\beta^tu(c_t)$$

where $\beta\in(0,1)$ and $u(c)=\frac{c^{1-\gamma}}{1-\gamma}$, where $\gamma\geq1$.

**a.**　Define a competitive equilibrium, being careful to name all of the objects of which it consists.

**b.**　Tell how to compute a competitive equilibrium.

For the remainder of this problem, suppose that $p_{11}=.8$, $p_{22}=.85$, $\pi_0=.5$, $\beta=.96$, and $\gamma=2$. Suppose that the economy begins with $\lambda_0=.98$ and $y_0=1$.

**c.**　Compute the (unconditional) average growth rate of consumption, computed before having observed $\lambda_0$.

**d.**　Compute the time 0 prices of three risk-free discount bonds, in particular, those promising to pay one unit of time $j$ consumption for $j=0,1,2$, respectively.

> **[Note 24]**　Such a specification was adopted by Mehra and Prescott (1985).

**e.**　Compute the time 0 prices of three bonds, in particular, ones promising to pay one unit of time $j$ consumption contingent on $\lambda_j=\bar{\lambda}_1$ for $j=0,1,2$, respectively.

**f.**　Compute the time 0 prices of three bonds, in particular, ones promising to pay one unit of time $j$ consumption contingent on $\lambda_j=\bar{\lambda}_2$ for $j=0,1,2$, respectively.

**g.**　Compare the prices that you computed in parts d, e, and f.

*Exercise 8.5*　**An economy consists of two infinitely lived consumers named $i=1,2$. There is one nonstorable consumption good. Consumer $i$ consumes $c_t^i$ at time $t$. Consumer $i$ ranks consumption streams by**

$$\sum_{t=0}^\infty\beta^tu(c_t^i),$$

where $\beta\in(0,1)$ and $u(c)$ is increasing, strictly concave, and twice continuously differentiable. Consumer 1 is endowed with a stream of the consumption good $y_t^i=1,0,0,1,0,0,1,\ldots$. Consumer 2 is endowed with a stream of the consumption good $0,1,1,0,1,1,0,\ldots$. Assume that there are complete markets with time 0 trading.

**a.**　Define a competitive equilibrium.

**b.**　Compute a competitive equilibrium.

**c.**　Suppose that one of the consumers markets a derivative asset that promises to pay .05 units of consumption each period. What would the price of that asset be?

*Exercise 8.6*　**Consider a pure endowment economy with a single representative consumer; $\{c_t,d_t\}_{t=0}^\infty$ are the consumption and endowment processes, respectively.** Feasible allocations satisfy

$$c_t\leq d_t.$$

The endowment process is described by[25]

$$d_{t+1}=\lambda_{t+1}d_t.$$

> **[Note 25]**　See Mehra and Prescott (1985).

The growth rate $\lambda_{t+1}$ is described by a two-state Markov process with transition probabilities

$$P_{ij}=\text{Prob}(\lambda_{t+1}=\bar{\lambda}_j|\lambda_t=\bar{\lambda}_i).$$

Assume that

$$P=\begin{bmatrix}.8&.2\\.1&.9\end{bmatrix},$$

and that

$$\bar{\lambda}=\begin{bmatrix}.97\\1.03\end{bmatrix}.$$

In addition, $\lambda_0=.97$ and $d_0=1$ are both known at date 0. The consumer has preferences over consumption ordered by

$$E_0\sum_{t=0}^\infty\beta^t\frac{c_t^{1-\gamma}}{1-\gamma},$$

where $E_0$ is the mathematical expectation operator, conditioned on information known at time 0, $\gamma=2,\beta=.95$.

**Part I**

At time 0, after $d_0$ and $\lambda_0$ are known, there are complete markets in date- and history-contingent claims. The market prices are denominated in units of time 0 consumption goods.

**a.**　Define a competitive equilibrium, being careful to specify all the objects composing an equilibrium.

**b.**　Compute the equilibrium price of a claim to one unit of consumption at date 5, denominated in units of time 0 consumption, contingent on the following history of growth rates: $(\lambda_1,\lambda_2,\ldots,\lambda_5)=(.97,.97,1.03,.97,1.03)$. Please give a numerical answer.

**c.**　Compute the equilibrium price of a claim to one unit of consumption at date 5, denominated in units of time 0 consumption, contingent on the following history of growth rates: $(\lambda_1,\lambda_2,\ldots,\lambda_5)=(1.03,1.03,1.03,1.03,.97)$.

**d.**　Give a formula for the price at time 0 of a claim on the entire endowment sequence.

**e.**　Give a formula for the price at time 0 of a claim on consumption in period 5, contingent on the growth rate $\lambda_5$ being .97 (regardless of the intervening growth rates).

**Part II**

Now assume a different market structure. Assume that at each date $t\geq0$ there is a complete set of one-period forward Arrow securities.

**f.**　Define a (recursive) competitive equilibrium with Arrow securities, being careful to define all of the objects that compose such an equilibrium.

**g.**　For the representative consumer in this economy, for each state compute the “natural debt limits” that constrain state-contingent borrowing.

**h.**　Compute a competitive equilibrium with Arrow securities. In particular, compute both the pricing kernel and the allocation.

**i.**　An entrepreneur enters this economy and proposes to issue a new security each period, namely, a risk-free two-period bond. Such a bond issued in period $t$ promises to pay one unit of consumption at time $t+1$ for sure. Find the price of this new security in period $t$, contingent on $\lambda_t$.

*Exercise 8.7*

An economy consists of two consumers, named $i=1,2$. The economy exists in discrete time for periods $t\geq0$. There is one good in the economy, which is not storable and arrives in the form of an endowment stream owned by each consumer. The endowments to consumers $i=1,2$ are

$$y_t^1=s_t$$
$$y_t^2=1$$

where $s_t$ is a random variable governed by a two-state Markov chain with values $s_t=\bar{s}_1=0$ or $s_t=\bar{s}_2=1$. The Markov chain has time invariant transition probabilities denoted by $\pi(s_{t+1}=s'|s_t=s)=\pi(s'|s)$, and the probability distribution over the initial state is $\pi_0(s)$. The *aggregate endowment* at $t$ is $Y(s_t)=y_t^1+y_t^2$.

Let $c^i$ denote the stochastic process of consumption for agent $i$. Consumer $i$ orders consumption streams according to

$$U(c^i)=\sum_{t=0}^\infty\sum_{s^t}\beta^t\ln[c_t^i(s^t)]\pi_t(s^t),$$

where $\pi_t(s^t)$ is the probability of the history $s^t=(s_0,s_1,\ldots,s_t)$.

**a.**　Give a formula for $\pi_t(s^t)$.

**b.**　Let $\theta\in(0,1)$ be a Pareto weight on consumer 1. Consider the planning problem

$$\max_{c^1,c^2}\{\theta U(c^1)+(1-\theta)U(c^2)\}$$

where maximization is subject to

$$c_t^1(s^t)+c_t^2(s^t)\leq Y(s_t),\forall t,\forall s^t.$$

Solve the Pareto problem, taking $\theta$ as a parameter.

**c.**　Define a *competitive equilibrium* with history-dependent Arrow-Debreu securities traded once and for all at time 0. Be careful to define all of the objects that compose a competitive equilibrium.

**d.**　Compute the competitive equilibrium price system (i.e., find the prices of all Arrow-Debreu securities).

**e.**　Tell the relationship between the solutions (indexed by $\theta$) of the Pareto problem and the competitive equilibrium allocation. If you wish, refer to the two welfare theorems.

**f.**　Briefly tell how you can compute the competitive equilibrium price system *before* you have figured out the competitive equilibrium allocation.

**g.**　Now define a recursive competitive equilibrium with trading every period in one-period Arrow securities only. Describe all of the objects of which such an equilibrium is composed. (Please denominate the prices of one-period time $t+1$ state-contingent Arrow securities in units of time $t$ consumption.) Define “natural borrowing limits” for each consumer in each state. Tell how to compute these natural borrowing limits.

**h.**　Tell how to compute the prices of one-period Arrow securities. How many prices are there (i.e., how many numbers do you have to compute)? Compute all of these prices in the special case that $\beta=.95$ and $\pi(s_j|s_i)=P_{ij}$ where $P=\begin{bmatrix}.8&.2\\.3&.7\end{bmatrix}$.

**i.**　Within the one-period Arrow securities economy, a new asset is introduced. One of the consumers decides to market a one-period-ahead riskless claim to one unit of consumption. Compute the equilibrium price of this security when $s_t=0$ and when $s_t=1$. Justify your formula for these prices in terms of first principles.

**j.**　Within the one-period Arrow securities equilibrium, a new asset is introduced. One of the consumers decides to market a two-period-ahead riskless claim to one unit of consumption (a two-period real bill). Compute the equilibrium prices of this security when $s_t=0$ and when $s_t=1$.

**k.**　Within the one-period Arrow securities equilibrium, a new asset is introduced. One of the consumers decides at time $t$ to market five-period-ahead claims to consumption at $t+5$ contingent on the value of $s_{t+5}$. Compute the equilibrium prices of these securities when $s_t=0$ and $s_t=1$ and $s_{t+5}=0$ and $s_{t+5}=1$.

*Exercise 8.8*　**Optimal taxation**

The government of a small country must finance an exogenous stream of government purchases $\{g_t\}_{t=0}^\infty$. Assume that $g_t$ is described by a discrete-state Markov chain with transition matrix $P$ and initial distribution $\pi_0$. Let $\pi_t(g^t)$ denote the probability of history $g^t=g_t,g_{t-1},\ldots,g_0$, conditioned on $g_0$. The state of the economy is completely described by the history $g^t$. There are complete markets in date-history claims to goods. At time 0, after $g_0$ has been realized, the government can purchase or sell claims to time $t$ goods contingent on history $g^t$ at a price $p_t^0(g^t)=\beta^t\pi_t(g^t)$, where $\beta\in(0,1)$. The date-state prices are exogenous to the small country. The government finances its expenditures by raising history-contingent tax revenues of $R_t=R_t(g^t)$ at time $t$. The p value of its expenditures must not exceed the value of its revenues, where values are calculated using Arrow-Debreu prices to evaluate state-contingent streams of consumption goods.

Raising revenues by taxation is distorting. The government confronts a dead weight loss function $W(R_t)$ that measures the distortion at time $t$. Assume that $W$ is an increasing, twice differentiable, strictly convex function that satisfies $W(0)=0,W'(0)=0,W'(R)>0$ for $R>0$ and $W''(R)>0$ for $R\geq0$. The government devises a state-contingent taxation and borrowing plan to minimize

$$E_0\sum_{t=0}^\infty\beta^tW(R_t), \tag{1}$$

where $E_0$ is the mathematical expectation conditioned on $g_0$.

Suppose that $g_t$ takes two possible values, $\bar{g}_1=.2$ (peace) and $\bar{g}_2=1$ (war) and that $P=\begin{bmatrix}.8&.2\\.5&.5\end{bmatrix}$. Suppose that $g_0=.2$. Finally, suppose that $W(R)=.5R^2$.

**a.**　Please write out (1) long hand, i.e., write out an explicit expression for the mathematical expectation $E_0$ in terms of a summation over the appropriate probability distribution.

**b.**　Compute the optimal tax and borrowing plan. In particular, give analytic expressions for $R_t=R_t(g^t)$ for all $t$ and all $g^t$.

**c.**　There is an equivalent market setting in which the government can buy and sell one-period Arrow securities each period. Find the price of one-period Arrow securities at time $t$, denominated in units of the time $t$ good.

**d.**　Let $B_t(g_t)$ be the one-period Arrow securities at $t$ that the government issued for state $g_t$ at time $t-1$. For $t>0$, compute $B_t(g_t)$ for $g_t=\bar{g}_1$ and $g_t=\bar{g}_2$.

**e.**　Use your answers to parts b and d to describe the government's optimal policy for taxing and borrowing.

*Exercise 8.9*　**A competitive equilibrium**

An endowment economy consists of two type of consumers. Consumers of type 1 order consumption streams of the one good according to

$$\sum_{t=0}^\infty\beta^tc_t^1$$

and consumers of type 2 order consumption streams according to

$$\sum_{t=0}^\infty\beta^t\ln(c_t^2)$$

where $c_t^i\geq0$ is the consumption of a type $i$ consumer and $\beta\in(0,1)$ is a common discount factor. The consumption good is tradable but nonstorable. There are equal numbers of the two types of consumer. The consumer of type 1 is endowed with the consumption sequence

$$y_t^1=\mu>0\quad\forall t\geq0$$

where $\mu>0$. The consumer of type 2 is endowed with the consumption sequence

$$y_t^2=\begin{cases}0&\text{if }t\geq0\text{ is even}\\\alpha&\text{if }t\geq0\text{ is odd}\end{cases}$$

where $\alpha=\mu(1+\beta^{-1})$.

**a.**　Define a competitive equilibrium with time 0 trading. Be careful to include definitions of all of the objects of which a competitive equilibrium is composed.

**b.**　Compute a competitive equilibrium allocation with time 0 trading.

**c.**　Compute the time 0 wealths of the two types of consumers using the competitive equilibrium prices.

**d.**　Define a competitive equilibrium with sequential trading of Arrow securities.

**e.**　Compute a competitive equilibrium with sequential trading of Arrow securities.

*Exercise 8.10*　**Corners**

A pure endowment economy consists of two type of consumers. Consumers of type 1 order consumption streams of the one good according to

$$\sum_{t=0}^\infty\beta^tc_t^1$$

and consumers of type 2 order consumption streams according to

$$\sum_{t=0}^\infty\beta^t\ln(c_t^2)$$

where $c_t^i\geq0$ is the consumption of a type $i$ consumer and $\beta\in(0,1)$ is a common discount factor. Please note the nonnegativity constraint on consumption of each person (the force of this is that $c_t^i$ is *consumption*, not *production*). The consumption good is tradable but nonstorable. There are equal numbers of the two types of consumer. The consumer of type 1 is endowed with the consumption sequence

$$y_t^1=\mu>0\quad\forall t\geq0$$

where $\mu>0$. The consumer of type 2 is endowed with the consumption sequence

$$y_t^2=\begin{cases}0&\text{if }t\geq0\text{ is even}\\\alpha&\text{if }t\geq0\text{ is odd}\end{cases}$$

where

$$\alpha=\mu(1+\beta^{-1}). \tag{1}$$

**a.**　Define a competitive equilibrium with time 0 trading. Be careful to include definitions of all of the objects of which a competitive equilibrium is composed.

**b.**　Compute a competitive equilibrium allocation with time 0 trading. Compute the equilibrium price system. Please also compute the sequence of one-period gross interest rates. Do they differ between odd and even periods?

**c.**　Compute the time 0 wealths of the two types of consumers using the competitive equilibrium prices.

**d.**　Now consider an economy identical to the preceding one except in one respect. The endowment of consumer 1 continues to be 1 each period, but we assume that the endowment of consumer 2 is larger (though it continues to be zero in every even period). In particular, we alter the assumption about endowments in condition (1) to the new condition

$$\alpha>\mu(1+\beta^{-1}).$$

Compute the competitive equilibrium allocation and price system for this economy.

**e.**　Compute the sequence of one-period interest rates implicit in the equilibrium price system that you computed in part d. Are interest rates higher or lower than those you computed in part b?

*Exercise 8.11*　**Equivalent martingale measure**

Let $\{d_t(s_t)\}_{t=0}^\infty$ be a stream of payouts. Suppose that there are complete markets. From (8.5.4) and (8.7.1), the price at time 0 of a claim on this stream of dividends is

$$a_0=\sum_{t=0}^\infty\sum_{s^t}\beta^t\frac{u'(c_t^i(s^t))}{\mu_i}\pi_t(s^t)d_t(s_t).$$

Show that this $a_0$ can also be represented as

$$\begin{aligned}a_0&=\sum_t b_t\sum_{s^t}d_t(s_t)\tilde{\pi}_t(s^t)\\&=\tilde{E}_0\sum_{t=0}^\infty b_td_t(s_t)\end{aligned} \tag{1}$$

where $\tilde{E}$ is the mathematical expectation with respect to the twisted measure $\tilde{\pi}_t(s^t)$ defined by

$$\tilde{\pi}_t(s^t)=b_t^{-1}\beta^t\frac{u'(c_t^i(s^t))}{\mu_i}\pi_t(s^t)$$
$$b_t=\sum_{s^t}\beta^t\frac{u'(c_t^i(s^t))}{\mu_i}\pi_t(s^t).$$

Prove that $\tilde{\pi}_t(s^t)$ is a probability measure. Interpret $b_t$ itself as a price of particular asset. Note: $\tilde{\pi}_t(s^t)$ is called an *equivalent martingale measure*. See chapters 13 and 14.

*Exercise 8.12*　**Harrison-Kreps prices**

Show that the asset price in (1) of exercise 8.11 can also be represented as

$$\begin{aligned}a_0&=\sum_{t=0}^\infty\sum_{s^t}\beta^tp_t^0(s^t)d_t(s^t)\pi_t(s^t)\\&=E_0\sum_{t=0}^\infty\beta^tp_t^0d_t\end{aligned}$$

where $p_t^0(s^t)=q_t^0(s^t)/[\beta^t\pi_t(s^t)]$.

*Exercise 8.13*　**Early resolution of uncertainty**

An economy consists of two consumers named $i=1,2$. Each consumer evaluates streams of a single consumption good according to $\sum_{t=0}^\infty\sum_{s^t}\beta^tu[c_t^i(s^t)]\pi_t(s^t)$. Here $u(c)$ is an increasing, twice continuously differentiable, strictly concave function of consumption $c$ of one good. The utility function satisfies the Inada condition $\lim_{c\downarrow0}u'(c)=+\infty$. A feasible allocation satisfies $\sum_ic_t^i(s^t)\leq\sum_iy^i(s_t)$. The consumers' endowments of the one nonstorable good are both functions of a state variable $s_t\in\mathbf{S}=\{0,1,2\}$; $s_t$ is described by a time invariant Markov chain with initial distribution $\pi_0=\begin{bmatrix}0&1&0\end{bmatrix}'$ and transition density defined by the stochastic matrix

$$P=\begin{bmatrix}1&0&0\\.5&0&.5\\0&0&1\end{bmatrix}.$$

The endowments of the two consumers are

$$y_t^1=s_t/2$$
$$y_t^2=1-s_t/2.$$

**a.**　Define a competitive equilibrium with Arrow securities.

**b.**　Compute a competitive equilibrium with Arrow securities.

**c.**　By hand, simulate the economy. In particular, for every possible realization of the histories $s^t$, describe time series of $c_t^1,c_t^2$ and the wealth levels $a_t^i$ of the consumers. (Note: Usually this would be an impossible task by hand, but this problem has been set up to make the task manageable.)

*Exercise 8.14*　donated by Pierre-Olivier Weill

An economy is populated by a continuum of infinitely lived consumers of types $j\in\{0,1\}$, with a measure one of each. There is one nonstorable consumption good arriving in the form of an endowment stream owned by each consumer. Specifically, the endowments are

$$y_t^0(s_t)=(1-s_t)\bar{y}^0$$
$$y_t^1(s_t)=s_t\bar{y}^1,$$

where $s_t$ is a two-state time-invariant Markov chain valued in $\{0,1\}$ and $\bar{y}^0<\bar{y}^1$. The initial state is $s_0=1$. Transition probabilities are denoted $\pi(s'|s)$ for $(s,s')\in\{0,1\}^2$, where $'$ denotes a next period value. The aggregate endowment is $y_t(s_t)\equiv(1-s_t)\bar{y}^0+s_t\bar{y}^1$. Thus, this economy fluctuates stochastically between recessions $y_t(0)=\bar{y}^0$ and booms $y_t(1)=\bar{y}^0$. In a recession, the aggregate endowment is owned by type 0 consumers, while in a boom it is owned by a type 1 consumers. A consumer orders consumption streams according to:

$$U(c^j)=\sum_{t=0}^\infty\sum_{s^t}\beta^t\pi(s^t|s_0)\frac{c_t^j(s^t)^{1-\gamma}}{1-\gamma},$$

where $s^t=(s_t,s_{t-1},\ldots,s_0)$ is the history of the state up to time $t$, $\beta\in(0,1)$ is the discount factor, and $\gamma>0$ is the coefficient of relative risk aversion.

**a.**　Define a competitive equilibrium with time 0 trading. Compute the price system $\{q_t^0(s^t)\}_{t=0}^\infty$ and the equilibrium allocation $\{c^j(s^t)\}_{t=0}^\infty$, for $j\in\{0,1\}$.

**b.**　Find a utility function $\bar{U}(c)=E_0(\sum_{t=0}^\infty\beta^tu(c_t))$ such that the price system $q_t^0(s^t)$ and the aggregate endowment $y_t(s_t)$ is an equilibrium allocation of the single-agent economy $(\bar{U},\{y_t(s_t)\}_{t=0}^\infty)$. How does your answer depend on the initial distribution of endowments $y_t^j(s_t)$ among the two types $j\in\{0,1\}$? How would you defend the representative agent assumption in this economy?

**c.**　Describe the equilibrium allocation under the following three market structures: (i) at each node $s^t$, agents can trade only claims on their entire endowment streams; (ii) at each node $s^t$, there is a complete set of one-period ahead Arrow securities; and (iii) at each node $s^t$, agents can only trade two risk-free assets, namely, a one-period zero-coupon bond that pays one unit of consumption for sure at $t+1$ and a two-period zero-coupon bond that pays one unit of the consumption good for sure at $t+2$. How would you modify your answer in the absence of aggregate uncertainty?

**d.**　Assume that $\pi(1|0)=1$, $\pi(0|1)=1$, and as before $s_0=1$. Compute the allocation in an equilibrium with time 0 trading. Does the type $j=1$ agent always consume the largest share of the aggregate endowment? How does it depend on parameter values? Provide economic intuition for your results.

**e.**　Assume that $\pi(1|0)=1$ and $\pi(0|1)=1$. Remember that $s_0=1$. Assume that at $t=1$ agent $j=0$ is given the option to default on her financial obligation. For example, in the time 0 trading economy, these obligations are deliveries of goods. Upon default, it is assumed that the agent is excluded from the market and has to consume her endowment forever. Will the agent ever exercise her option to default?

*Exercise 8.15*　**Diverse beliefs, I**

A pure endowment economy is populated by two consumers. Consumer $i$ has preferences over history-contingent consumption sequences $\{c_t^i(s^t)\}$ that are ordered by

$$\sum_{t=0}^\infty\sum_{s^t}\beta^tu(c_t^i(s^t))\pi_t^i(s^t),$$

where $u(c)=\ln(c)$ and where $\pi_t^i(s^t)$ is a density that consumer $i$ assigns to history $s^t$. The state space is time invariant. In particular, $s_t\in S=\{0,.5,1\}$ for all $t\geq0$. Only two histories are possible for $t=0,1,2,\ldots$:

$$\text{history }1:.5,1,1,1,1,\ldots$$
$$\text{history }2:.5,0,0,0,0,\ldots$$

Consumer 1 assigns probability 1/3 to history 1 and probability 2/3 to history 2, while consumer 2 assigns probability 2/3 to history 1 and probability 1/3 to history 2. Nature assigns equal probabilities to the two histories. The endowments of the two consumers are:

$$y_t^1=s_t$$
$$y_t^2=1-s_t.$$

**a.**　Define a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities.

**b.**　Compute a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities.

**c.**　Is the equilibrium allocation Pareto optimal?

*Exercise 8.16*　**Diverse beliefs, II**

Consider the following $I$ person pure endowment economy. There is a state variable $s_t\in S$ for all $t\geq0$. Let $s^t$ denote a history of $s$ from 0 to $t$. The time $t$ aggregate endowment is a function of the history, so $Y_t=Y_t(s^t)$. Agent $i$ attaches a personal probability of $\pi_t^i(s^t)$ to history $s^t$. The history $s^t$ is observed by all $I$ people at time $t$. Assume that for all $i$, $\pi_t^i(s_t)>0$ if and only if $\pi_t^1(s_t)>0$ (so the consumers agree about which histories have positive probability). Consumer $i$ ranks consumption plans $c_t^i(s^t)$ that are measurable functions of histories via the expected utility functional

$$\sum_{t=0}^\infty\sum_{s^t}\beta^t\ln(c_t^i(s^t))\pi_t^i(s^t) \tag{1}$$

The ownership structure of the economy is not yet determined.

A planner puts positive Pareto weights $\lambda_i>0$ on consumers $i=1,\ldots,I$ and solves a time 0 Pareto problem that respects each consumer's preferences as represented by (1).

**a.**　Show how to solve for a Pareto optimal allocation. Display an expression for $c_t^i(s^t)$ as a function of $Y_t(s^t)$ and other pertinent variables.

**b.**　Under what circumstances does the Pareto plan imply complete risk-sharing among the $I$ consumers?

**c.**　Under what circumstances does the Pareto plan imply an allocation that is not history dependent? By 'not history dependent', we mean that $Y_t(s^t)=Y_t(\tilde{s}^t)$ would imply the same allocation at time $t$?

**d.**　For a given set of Pareto weights, find an associated equilibrium price vector and an initial distribution of wealth among the $I$ consumers that makes the Pareto allocation be the allocation associated with a competitive equilibrium with time 0 trading of history-contingent claims on consumption.

**e.**　Find a formula for the equilibrium price vector in terms of equilibrium quantities and the beliefs of consumers.

**f.**　Suppose that $I=2$. Show that as $\lambda_2/\lambda_1\to+\infty$, the planner would distribute initial wealth in a way that makes consumer 2's beliefs more and more influential in determining equilibrium prices.

*Exercise 8.17*　**Diverse beliefs, III**

An economy consists of two consumers named $i=1,2$. Each consumer evaluates streams of a single nonstorable consumption good according to

$$\sum_{t=0}^\infty\sum_{s^t}\beta^t\ln[c_t^i(s^t)]\pi_t^i(s^t).$$

Here $\pi_t^i(s^t)$ is consumer $i$'s subjective probability over history $s^t$. A feasible allocation satisfies $\sum_ic_t^i(s^t)\leq\sum_iy^i(s_t)$ for all $t\geq0$ and for all $s^t$. The consumers' endowments of the one good are functions of a state variable $s_t\in\mathbf{S}=\{0,1,2\}$. In truth, $s_t$ is described by a time invariant Markov chain with initial distribution $\pi_0=\begin{bmatrix}0&1&0\end{bmatrix}'$ and transition density defined by the stochastic matrix

$$P=\begin{bmatrix}1&0&0\\.5&0&.5\\0&0&1\end{bmatrix}$$

where $P_{ij}=\text{Prob}[s_{t+1}=j-1|s_t=i-1]$ for $i=1,2,3$ and $j=1,2,3$. The endowments of the two consumers are

$$y_t^1=s_t/2$$
$$y_t^2=1-s_t/2.$$

In part I, both consumers know the true probabilities over histories $s^t$ (i.e., they know both $\pi_0$ and $P$). In part II, the two consumers have different subjective probabilities.

**Part I:**

Assume that both consumers know $(\pi_0,P)$, so that $\pi_t^1(s^t)=\pi_t^2(s^t)$ for all $t\geq0$ for all $s^t$.

**a.**　Show how to deduce $\pi_t^i(s^t)$ from $(\pi_0,P)$.

**b.**　Define a competitive equilibrium with sequential trading of Arrow securities.

**c.**　Compute a competitive equilibrium with sequential trading of Arrow securities.

**d.**　By hand, simulate the economy. In particular, for every possible realization of the histories $s^t$, describe time series of $c_t^1,c_t^2$ and the wealth levels for the two consumers.

**Part II:**

Now assume that while consumer 1 knows $(\pi_0,P)$, consumer 2 knows $\pi_0$ but thinks that $P$ is

$$\hat{P}=\begin{bmatrix}1&0&0\\.4&0&.6\\0&0&1\end{bmatrix}.$$

**e.**　Deduce $\pi_t^2(s^t)$ from $(\pi_0,\hat{P})$ for all $t\geq0$ for all $s^t$.

**f.**　Formulate and solve a Pareto problem for this economy.

**g.**　Define an equilibrium with time 0 trading of a complete set of Arrow-Debreu history-contingent securities.

**h.**　Compute an equilibrium with time 0 trading of a complete set of Arrow-Debreu history-contingent securities.

**i.**　Compute an equilibrium with sequential trading of Arrow securities. For every possible realization of $s^t$ for all $t\geq0$, please describe time series of $c_t^1,c_t^2$ and the wealth levels for the two consumers.

*Exercise 8.18*　**Diverse beliefs, IV**

A pure exchange economy is populated by two consumers. Consumer $i$ has preferences over history-contingent consumption sequences $\{c_t^i(s^t)\}$ that are ordered by

$$\sum_{t=0}^\infty\sum_{s^t}\beta^tu(c_t^i(s^t))\pi_t^i(s^t),$$

where $u(c)=\ln(c)$, $\beta\in(0,1)$, and $\pi_t^i(s^t)$ is a density that consumer $i$ assigns to history $s^t$. The state space is time invariant. In particular, $s_t\in S=\{0,.5,1\}$ for all $t\geq0$. Only two histories are possible for $t=0,1,2,\ldots$:

$$\text{history }1:.5,1,1,1,1,\ldots$$
$$\text{history }2:.5,0,0,0,0,\ldots$$

Consumer 1 assigns probability 1 to history 1 and probability 0 to history 2, while consumer 2 assigns probability 0 to history 1 and probability 1 to history 2. Nature assigns equal probabilities to the two histories. The endowments of the two consumers are:

$$y_t^1=s_t$$
$$y_t^2=1-s_t.$$

**a.**　Formulate and solve a Pareto problem for this economy.

**b.**　Define a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities.

**c.**　Does a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities exist for this economy? If it does, compute it. If it does not, explain why.

*Exercise 8.19*　**Diverse beliefs, V**

A pure exchange economy is populated by two consumers. Consumer $i$ has preferences over history-contingent consumption sequences $\{c_t^i(s^t)\}$ that are ordered by

$$\sum_{t=0}^\infty\sum_{s^t}\beta^tu(c_t^i(s^t))\pi_t^i(s^t),$$

where $u(c)=\ln(c)$, $\beta\in(0,1)$, and $\pi_t^i(s^t)$ is a density that consumer $i$ assigns to history $s^t$. The state space is time invariant. In particular, $s_t\in S=\{0,.5,1\}$ for all $t\geq0$. Only two histories are possible for $t=0,1,2,\ldots$:

$$\text{history }1:.5,1,1,1,1,\ldots$$
$$\text{history }2:.5,0,0,0,0,\ldots$$

Consumer 1 assigns probability 1 to history 1 and probability 0 to history 2, while consumer 2 assigns probability 0 to history 1 and probability 1 to history 2.

Nature assigns equal probabilities to the two histories. The endowments of the two consumers are:

$$y_t^1=1-s_t$$
$$y_t^2=s_t.$$

**a.**　Formulate and solve a Pareto problem for this economy.

**b.**　Define a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities.

**c.**　Does a competitive equilibrium with sequential trading of a complete set of one-period Arrow securities exist for this economy? If it does, compute it. If it does not, explain why.

*Exercise 8.20*　**Risk-free bonds**

An economy consists of a single representative consumer who ranks streams of a single nonstorable consumption good according to $\sum_{t=0}^\infty\sum_{s^t}\beta^t\ln[c_t(s^t)]\pi_t(s^t)$. Here $\pi_t(s^t)$ is the subjective probability that the consumer attaches to a history $s^t$ of a Markov state $s_t$, where $s_t\in\{1,2\}$. Assume that the subjective probability $\pi_t(s^t)$ equals the objective probability. Feasibility for this pure endowment economy is expressed by the condition $c_t\leq y_t$, where $y_t$ is the endowment at time $t$. The endowment is exogenous and governed by

$$y_{t+1}=\lambda_{t+1}\lambda_t\cdots\lambda_1y_0$$

for $t\geq0$ where $y_0>0$. Here $\lambda_t$ is a function of the Markov state $s_t$. Assume that $\lambda_t=1$ when $s_t=1$ and $\lambda_t=1+\zeta$ when $s_t=2$, where $\zeta>0$. States $s^t=[s_t,\ldots,s_0]$ are known at time $t$, but future states are not. The state $s_t$ is described by a time invariant Markov chain with initial probability distribution $\pi_0=\begin{bmatrix}1&0\end{bmatrix}'$ and transition density defined by the stochastic matrix

$$P=\begin{bmatrix}P_{11}&P_{12}\\P_{21}&P_{22}\end{bmatrix}$$

where $P_{ij}=\text{Prob}[s_{t+1}=j|s_t=i]$ for $i=1,2$ and $j=1,2$. Assume that $P_{ij}\geq0$ for all pairs $(i,j)$.

**a.**　Show how to deduce $\pi_t(s^t)$ from $(\pi_0,P)$.

**b.**　Define a competitive equilibrium with sequential trading of Arrow securities.

**c.**　Compute a competitive equilibrium with sequential trading of Arrow securities.

**d.**　Let $p_t^b$ be the time $t$ price of a risk-free claim to one unit of consumption at time $t+1$. Define a competitive equilibrium with sequential trading of risk-free claims to consumption one period ahead.

**e.**　Let $R_t=(p_t^b)^{-1}$ be the one-period risk-free gross interest rate. Give a formula for $R_t$ and tell how it depends on the history $s^t$.

**f.**　Suppose that $\beta=.95,\zeta=.02$ and $P=\begin{bmatrix}1&0\\.5&.5\end{bmatrix}$. Please compute $R_t$ when $s_t=1$. Then compute $R_t$ when $s_t=2$.

**g.**　What parts of your answers depend on assuming that the subjective probability $\pi_t(s^t)$ equals the objective probability?

*Exercise 8.21*　**Entropy**

Let $\tilde{f}(s)$ and $f(s)$ be two alternative probability density functions for a random variable $s$. Define the relative entropy of $f$ with respect to $\tilde{f}$ by

$$\text{ent}(f,\tilde{f})=\int\log\left(\frac{\tilde{f}(s)}{f(s)}\right)\tilde{f}(s)ds=\int\log\left(\frac{\tilde{f}(s)}{f(s)}\right)\left(\frac{\tilde{f}(s)}{f(s)}\right)f(s)ds.$$

Prove that $\text{ent}(f,\tilde{f})\geq0$ and that $\text{ent}(\tilde{f},\tilde{f})=0$.

**Hint 1:** Define $m(s)=\left(\frac{\tilde{f}(s)}{f(s)}\right)$ and express entropy as

$$\int m(s)\log m(s)f(s)ds.$$

**Hint 2:** Verify that $m\log m\geq m-1$.

**Hint 3:** Verify that $\int m(s)f(s)=1$.

*Exercise 8.22*　**Heterogeneous beliefs again**

Consider an example of the heterogeneous beliefs economy described in Appendix B of this chapter. Suppose that $S=\{0,1\},I=2$, and that agent $i$ believes that $s_t$ is independently and identically distributed with $\text{Prob}(s_t=0)=\alpha_i$. Assume that $u_i(c_t^i)=\log c_t^i$ for both consumers. The aggregate endowment is $y_t(s^t)=1-.5s_t$. Feasibility requires $c_t^1+c_t^2\leq y_t(s^t)$. A time 0 Pareto planner puts weight $\lambda\in(0,1)$ on consumer 1 and weight $(1-\lambda)$ on consumer 2. Suppose that $\{s_t\}_{t=1}^\infty$ is truly independently and identically distributed with $\text{Prob}(s_t=0)=\tilde{\alpha}$. Assume that $I=2,\alpha_2=\tilde{\alpha},\alpha_1\neq\tilde{\alpha}$, so that consumer 2 knows the true distribution, while consumer 1 does not.

**a.**　Let $L_t^2(s^t)=\frac{\pi_t^2(s^t)}{\pi_t^1(s^t)}$. Show that a Pareto optimal allocation satisfies

$$c_t^2(s^t)=\left[\frac{(1-\lambda)L^2(s^t)}{\lambda+(1-\lambda)L_t^2(s^t)}\right]y_t(s^t).$$

**b.**　Find a formula for the price $\tilde{Q}(s_{t+1}|s^t)$ of Arrow securities.

**c.**　State assumptions under which you can show that

$$\tilde{Q}_t(s_{t+1}|s^t)\to\beta\left(\frac{y_t(s_t)}{y_{t+1}(s_{t+1})}\right)\pi_t^2(s_{t+1}|s^t),$$

as $t\to+\infty$ in some sense. Describe the sense in which what you claim is true.

**d.**　Use your findings from part **c** to argue that the “tail” of the economy resembles a representative consumer economy.

*Exercise 8.23*　**Recursive version of Pareto problem**

**a.**　Please reread section 8.12.

**b.**　Assume exactly the same setting as in section 8.12, except now assume that consumer 1 believes probabilities $\Pi_s^1$ and that consumer two believes probabilities $\Pi_s^2$.

**c.**　Formulate a recursive version of the Pareto problem in terms of the Bellman equation

$$P(v)=\max_{\{c_s,w_s\}}\sum_{i=s}^{S}[u_2(1-c_s)+\beta P(w_s)]\Pi_s^2$$

where the maximization is subject to

$$\sum_{s=1}^{S}[u_1(c_s)+\beta w_s]\Pi_s^1\geq v$$

where $c_s$ is consumption assigned to consumer 1, $1-c_s$ is consumption assigned to consumer 2, $v$ is the promised value assigned to consumer 1, $w_s$ is a continuation value assigned to consumer 1, $P(v)$ is the value attained by consumer 2, and $P(w_s)$ is the continuation value assigned to consumer 2.

**d.**　Assuming that $P(v)$ is concave and differentiable, find first-order conditions for $c_s,w_s$ for $s=1,\ldots,S$.

**e.**　Argue that these first-order conditions imply that for states $i$ such that $\frac{\Pi_s^1}{\Pi_s^2}>1$, the Pareto planner gives larger values of *both* $c_s^1$ and $w_s^1$ than he or she does in states for which $\frac{\Pi_s^1}{\Pi_s^2}<1$.

**f.**　How do the outcomes described in item **e** relate to the asymptotic outcomes described in Appendix B of this chapter?

*Exercise 8.24*　**Recovering probabilities from prices**

Consider a representative agent economy with an exogenous endowment of a single consumption good governed by a two-state Markov chain with state $s_t\in\{1,2\}$ having transition matrix $P$ with typical element $P_{ij}=\text{Prob}(s_{t+1}=j|s_t=i)$. The representative consumer's endowment $y_t$ is a time invariant function $y(s_t)>0$ of the Markov state. So is his consumption. The representative consumer orders consumption streams by

$$E_0\sum_{t=0}^\infty\beta^tu(c_t),$$

where $\beta\in(0,1)$ and $u(c)=\frac{1}{1-\gamma}c^{1-\gamma}$ for $\gamma>0$. At each date $t\geq0$, there are complete markets in $h$-step ahead Arrow securities of horizons $h=1,2$. Recall formula (8.10.3) for the $h$-step ahead Arrow securities prices, which for convenience we repeat here

$$Q_h(s_{t+h}|s_t)=\sum_{s_{t+1}}Q_1(s_{t+1}|s_t)Q_{h-1}(s_{t+h}|s_{t+1}).$$

**a.**　With an abuse of notation, arrange the one-period Arrow security prices into a $2\times2$ matrix $Q$ defined according to

$$Q_{ij}=Q(s_{t+1}=j|s_t=i).$$

Then show that formula (8.10.3) can be represented as

$$Q^h=QQ^{h-1}$$

for $h\geq2$.

**b.**　Suppose that you observe a complete set of one and two period ahead Arrow securities prices for *one* and only one state $i$. That is, you know the $i$th row of both $Q$ and $Q^2$. Show how you can recover both rows of $Q$ from this information.

**c.**　Recall that consumption of a representative consumer is a time-invariant function of the Markov state. Find a formula for each element of $Q$ in terms of $\beta,\gamma$, the consumption rates in the two states, and $P$.

**d.**　Prove that if you know all elements of $Q$, you can infer $\beta$ and all elements of $P$ even if you don't know $\gamma$.

*Exercise 8.25*　**Recovering probabilities from prices, II**

Consider a representative agent economy with an exogenous endowment of a single consumption good whose geometric growth rate is governed by a two-state Markov chain with state $s_t\in\{1,2\}$ having transition matrix $P$ with typical element $P_{ij}=\text{Prob}(s_{t+1}=j|s_t=i)$. The growth rate of the consumer's endowment $y_t$ is a time invariant function $\lambda(s_t)>0$ of the Markov state. The endowment obeys $y_{t+1}=\lambda_{t+1}y_t$ for $t\geq0$. The representative consumer orders consumption streams by

$$E_0\sum_{t=0}^\infty\beta^tu(c_t),$$

where $\beta\in(0,1)$ and $u(c)=\frac{1}{1-\gamma}c^{1-\gamma}$ for $\gamma>0$. There are complete markets in one and two period Arrow securities.

**a.**　With an abuse of notation, arrange the one-period Arrow security prices into a $2\times2$ matrix $Q$ defined according to

$$Q_{ij}=Q(s_{t+1}=j|s_t=i).$$

Then show that formula (8.10.3) can be represented as

$$Q^h=QQ^{h-1}$$

for $h\geq2$.

**b.**　Suppose that you observe all one and two period Arrow securities prices for a single state $i$. That is, you know the $i$th row of both $Q$ and $Q^2$. Show how you can recover both rows of $Q$ from this information.

**c.**　Find a formula for each element of $Q$ in terms of $\beta,\gamma$, and $P$.

**d.**　Prove that if you know all elements of $Q$, you *cannot* infer $\beta$ and all elements of $P$ even if you know $\gamma$.

*Exercise 8.26*　**Recovering probabilities from prices, III**

Consider a representative agent economy with an exogenous endowment of a single consumption good governed by a two-state Markov chain with state $s_t\in\{1,2\}$ having transition matrix $P$ with typical element $P_{ij}=\text{Prob}(s_{t+1}=j|s_t=i)$. The representative consumer's endowment $y_t$ is a time invariant function $y(s_t)>0$ of the Markov state. So is his consumption $c_t=c(s_t)$. The representative consumer orders consumption streams by

$$E_0\sum_{t=0}^\infty\beta^tu(c_t),$$

where $\beta\in(0,1)$, $u(c)=\frac{1}{1-\gamma}c^{1-\gamma}$ for $\gamma>0$, and $E_0$ denotes a mathematical expectation conditioned on date 0 information, in this case the time 0 value $s_0$ of the state. At each date $t\geq0$, there are complete markets in one-step ahead Arrow securities. There are also markets in $h$-period risk-free pure discount bonds. A risk-free pure discount $h$-period bond issued at $t$ promises to pay one unit of consumption at date $t+h$ for sure. At time $t$, the equilibrium price of a sure claim on one unit of consumption at time $t+h$ is $p_{t+h}^t$.

**a.**　Please present a formula for a stochastic discount factor for pricing $h$-period ahead risky claims for this economy. Is this stochastic discount factor unique?

**b.**　Please find formulas for the equilibrium price $p_{t+h}^t$ of $h$-period risk-free pure discount bonds for $h\geq1$.

**c.**　At a single date $t$, you observe the state of the economy $s_t$. You also observe $p_{t+h}^t$ for $h=1,2,3,4$. Your friend tells you that from these four observations you can infer $\beta,P_{11},P_{22}$, and $\left(\frac{c(1)}{c(2)}\right)^{-\gamma}$ for this economy. Do you agree? Provide an argument.

*Exercise 8.27*　**Corners**

Consider an economy with exogenous endowments governed by a Markov chain with matrix $P=\begin{bmatrix}\lambda&(1-\lambda)\\1-\delta&\delta\end{bmatrix}$ that governs transitions of a state $s_t\in\{\bar{s}_1,\bar{s}_2\}$, where $\lambda\in(0,1),\delta\in(0,1)$. The initial probability distribution of $s_0$ is $\pi_0$. The Markov chain induces a sequence $\{\pi_t(s^t)\}_{t=0}^\infty$ of distributions over histories $s^t=[s_t,s_{t-1},\ldots,s_0]$. There are equal numbers of two types of consumers. A consumer of type $i$ receives an exogenous endowment $y^i(s_t)\geq0$ of a nonstorable consumption good at time, Markov state $t,s_t$. Consumers of type 1 order consumption streams of the one good according to

$$V_1=\sum_{t=0}^\infty\sum_{s^t}\beta^tc_t^1(s^t)\pi_t(s^t)$$

and consumers of type 2 order consumption streams according to

$$V_2=\sum_{t=0}^\infty\sum_{s^t}\beta^t\ln(c_t^2(s^t))\pi_t(s^t)$$

where $c_t^i(s^t)\geq0$ is the consumption of a type $i$ consumer and $\beta\in(0,1)$ is a common discount factor. Please note the nonnegativity constraint on consumption of each person (the force of this is that $c_t^i$ is *consumption*, not *production*). The consumption good is tradable but nonstorable. There are equal numbers of the two types of consumer.

**a.**　A Pareto planner chooses a consumption allocation to maximize the criterion

$$\alpha V_1+(1-\alpha)V_2,$$

where $\alpha\in(0,1)$. Maximization is subject to the feasibility restrictions $\sum_ic_t^i(s^t)\leq\sum_iy^i(s_t)$ for all $t\geq0$ for all $s^t$. Please characterize a Pareto optimal allocation and get as far as you can in computing it. Under what circumstances is the constraint $c_t^i(s^t)\geq0$ binding? When it is binding, how is the optimal allocation related to the aggregate endowment $y^1(s_t)+y^2(s_t)$?

**b.**　Please define a competitive equilibrium with trading each period $t\geq0$ at each history $s^t$ of a complete set of Arrow one-period-ahead state-contingent securities, being careful to include descriptions of all objects that comprise a competitive equilibrium.

**c.**　Compute all objects that comprise a competitive equilibrium with trading each period $t\geq0$ at each history $s^t$ of a complete set of Arrow one-period-ahead state-contingent securities under the following alternative auxiliary assumptions:

**Auxiliary Assumption 1:** The equilibrium allocation is such that the restrictions $c_t^i(s^t)\geq0$ never bind for any $i$.

**Auxiliary Assumption 2:** The equilibrium allocation is such that the restrictions $c_t^i(s^t)\geq0$ always bind for some $i$.

*Exercise 8.28*　**Recovering probabilities from prices, IV**

Consider an economy with an exogenous endowment governed by a Markov chain with transition matrix $P=\begin{bmatrix}\lambda&(1-\lambda)\\1-\delta&\delta\end{bmatrix}$ that governs transitions of a state $s_t\in\{\bar{s}_1,\bar{s}_2\}$, where $\lambda\in(0,1),\delta\in(0,1)$. The initial distribution over $s_0$ is $\pi_0$. The Markov chain induces a sequence $\{\pi_t(s^t)\}_{t=0}^\infty$ of distributions over histories $s^t=[s_t,s_{t-1},\ldots,s_0]$. There is a representative consumer who orders consumption plans according to

$$\sum_{t=0}^\infty\sum_{s^t}\beta^tu(c_t(s^t))\pi_t(s^t)$$

where $u(c)=(1-\gamma)^{-1}c^{1-\gamma}$ and $\gamma>0$ and $\beta\in(0,1)$. There is one consumer called the representative consumer. The representative consumer's endowment is $y_t=\bar{y}_1>0$ if $s_t=\bar{s}_1$ and $y_t=\bar{y}_2>0$ if $s_t=\bar{s}_2$.

**a.**　Define a competitive equilibrium with trading at each date, history pair $t,s^t$ of one-period-ahead Arrow state contingent securities. Please define all components of a competitive equilibrium, including the allocation and the price system.

**b.**　Show that equilibrium one-period Arrow state-contingent security prices can be arranged into a $(2\times2)$ matrix $Q^{(1)}$ whose $(i,j)$ component $Q_{i,j}^{(1)}$ is the price of one unit of consumption when Markov state $s_{t+1}=\bar{s}_j$ tomorrow when the Markov state $s_t$ today is in state $\bar{s}_i$. Please give formulas for all elements of $Q^{(1)}$ in terms of the fundamental parameters of the economy $\beta,\gamma,\lambda,\delta,\bar{y}_1,\bar{y}_2$.

**c.**　Define a competitive equilibrium with trading at each date, history pair $t,s^t$ of both one-period-ahead and two-period-ahead Arrow state contingent securities. Let two-period Arrow state-contingent security prices be arranged into a $(2\times2)$ matrix $Q^{(2)}$ whose $(i,j)$ component $Q_{i,j}^{(2)}$ is the price of one unit of consumption when Markov state $s_{t+2}=\bar{s}_j$ two periods ahead when the Markov state $s_t$ today is in state $\bar{s}_i$. Please give formulas for all elements of $Q^{(2)}$ in terms of the fundamental parameters of the economy $\beta,\gamma,\lambda,\delta,\bar{y}_1,\bar{y}_2$.

**d.**　(“inverse problem”) An outsider observes this economy. The outsider knows the theoretical structure of the economy but does not know the parameter values $[\lambda,\delta,\beta,\gamma,\bar{y}_1,\bar{y}_2]$. But at a particular date at which $s_t=\bar{s}_1$, the outsider observes

$$[Q^{(1)}(1,1),Q^{(1)}(1,2),Q^{(2)}(1,1),Q^{(2)}(1,2)].$$

Please interpret these observations. From these observations alone, can the outsider infer $\lambda,\delta,\beta$? Please explain your answer.
