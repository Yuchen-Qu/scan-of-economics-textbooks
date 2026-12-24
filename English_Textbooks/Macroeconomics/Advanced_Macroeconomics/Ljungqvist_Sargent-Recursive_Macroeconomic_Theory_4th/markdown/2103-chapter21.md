---
title: "Chapter 21 Incentives and Insurance"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "963-971"
printed_pages: "924-932"
transcribed: "2026-12-24"
---

#### 21.A.3. Use of lotteries

In various implementations of this approach, a difficulty can be that the constraint set fails to be convex as a consequence of the structure of the incentive constraints. This problem has been overcome by Phelan and Townsend (1991) by convexifying the constraint set through randomization. Thus, Phelan and Townsend simplify the problem by extending the principal's choice to the space of lotteries over actions $a$ and outcomes $c,w'$. To introduce Phelan and Townsend's formulation, let $P(q|a)$ be a family of discrete probability distributions over discrete spaces of outputs and actions $Q,A$, and imagine that consumption and values are also constrained to lie in discrete spaces $C,W$, respectively. Phelan and Townsend instruct the principal to choose a probability distribution $\Pi(a,q,c,w')$ subject first to the constraint that for all fixed $(\bar a,\bar q)$

$$\sum_{C\times W}\Pi(\bar a,\bar q,c,w')=P(\bar q|\bar a)\sum_{Q\times C\times W}\Pi(\bar a,q,c,w') \tag{21.A.4a}$$

$$\Pi(a,q,c,w')\geq 0 \tag{21.A.4b}$$

$$\sum_{A\times Q\times C\times W}\Pi(a,q,c,w')=1. \tag{21.A.4c}$$

Equation (21.A.4a) simply states that $\mathrm{Prob}(\bar a,\bar q)=\mathrm{Prob}(\bar q|\bar a)\mathrm{Prob}(\bar a)$. The remaining pieces of (21.A.4) just require that “probabilities are probabilities.” The counterpart of Spear-Srivastava's equation (21.A.1) is

$$w=\sum_{A\times Q\times C\times W}\{u(c,a)+\beta w'\}\Pi(a,q,c,w'). \tag{21.A.5}$$

The counterpart to Spear-Srivastava's equation (21.A.2) for each $a,\hat a$ is

$$\sum_{Q\times C\times W}\{u(c,a)+\beta w'\}\Pi(c,w'|q,a)P(q|a)\geq \sum_{Q\times C\times W}\{u(c,\hat a)+\beta w'\}\Pi(c,w'|q,a)P(q|\hat a).$$

Here $\Pi(c,w'|q,a)P(q|\hat a)$ is the probability of $(c,w',q)$ if the agent claims to be working $a$ but is actually working $\hat a$. Express

$$\Pi(c,w'|q,a)P(q|\hat a)=\Pi(c,w'|q,a)P(q|a)\frac{P(q|\hat a)}{P(q|a)}=\Pi(c,w',q|a)\cdot \frac{P(q|\hat a)}{P(q|a)}.$$

To write the incentive constraint as

$$\sum_{Q\times C\times W}\{u(c,a)+\beta w'\}\Pi(c,w',q|a)\geq \sum_{Q\times C\times W}\{u(c,\hat a)+\beta w'\}\Pi(c,w',q|\hat a)\cdot \frac{P(q|\hat a)}{P(q|a)}.$$

Multiplying both sides by the unconditional probability $P(a)$ gives expression (21.A.6).

$$\sum_{Q\times C\times W}\{u(c,a)+\beta w'\}\Pi(a,q,c,w')\geq \sum_{Q\times C\times W}\{u(c,\hat a)+\beta w'\}\frac{P(q|\hat a)}{P(q|a)}\Pi(a,q,c,w') \tag{21.A.6}$$

The Bellman equation for the principal's problem is

$$v(w)=\max_{\Pi}\{(q-c)+\beta v(w')\}\Pi(a,q,c,w'), \tag{21.A.7}$$

where the maximization is over the probabilities $\Pi(a,q,c,w')$ subject to equations (21.A.4), (21.A.5), and (21.A.6). The problem on the right side of equation (21.A.7) is a linear programming problem. Think of each of $(a,q,c,w')$ being constrained to a discrete grid of points. Then, for example, the term $(q-c)+\beta v(w')$ on the right side of equation (21.A.7) can be represented as a *fixed* vector that multiplies a vectorized version of the probabilities $\Pi(a,q,c,w')$. Similarly, each of the constraints (21.A.4), (21.A.5), and (21.A.6) can be represented as a linear inequality in the choice variables, the probabilities $\Pi$. Phelan and Townsend compute solutions of these linear programs to iterate on the Bellman equation (21.A.7). Note that at each step of the iteration on the Bellman equation, there is one linear program to be solved for each point $w$ in the space of grid values for $W$.

In practice, Phelan and Townsend have found that lotteries are often redundant in the sense that most of the $\Pi(a,q,c,w')$'s are zero, and few 1.

### Exercises

#### *Exercise 21.1* **Thomas and Worrall meet Markov**

A household orders sequences $\{c_t\}_{t=0}^\infty$ by

$$E\sum_{t=0}^{\infty}\beta^t u(c_t),\qquad \beta\in(0,1)$$

where $u$ is strictly increasing, twice continuously differentiable, and strictly concave with $u'(0)=+\infty$. The good is nondurable. The household receives an endowment of the consumption good of $y_t$ that obeys a discrete-state Markov chain with $P_{ij}=\mathrm{Prob}(y_{t+1}=\bar y_j|y_t=\bar y_i)$, where the endowment $y_t$ can take one of the $I$ values $[\bar y_1,\ldots,\bar y_I]$.

**a.**　Conditional on having observed the time $t$ value of the household's endowment, a social insurer wants to deliver expected discounted utility $v$ to the household in the least costly way. The insurer observes $y_t$ at the beginning of every period, and contingent on the observed history of those endowments, can make a transfer $\tau_t$ to the household. The transfer can be positive or negative and can be enforced without cost. Let $C(v,i)$ be the minimum expected discounted cost to the insurance agency of delivering promised discounted utility $v$ when the household has just received endowment $\bar y_i$. (Let the insurer discount with factor $\beta$.) Write a Bellman equation for $C(v,i)$.

**b.**　Characterize the consumption plan and the transfer plan that attains $C(v,i)$; find an associated law of motion for promised discounted value.

**c.**　Now assume that the household is isolated and has no access to insurance. Let $v^a(i)$ be the expected discounted value of utility for a household in autarky, conditional on current income being $\bar y_i$. Formulate Bellman equations for $v^a(i),i=1,\ldots,I$.

**d.**　Now return to the problem of the insurer mentioned in part b, but assume that the insurer cannot enforce transfers because each period the consumer is free to walk away from the insurer and live in autarky thereafter. The insurer must structure a history-dependent transfer scheme that prevents the household from ever exercising the option to revert to autarky. Again, let $C(v,i)$ be the minimum cost for an insurer that wants to deliver promised discounted utility $v$ to a household with current endowment $i$. Formulate Bellman equations for $C(v,i),i=1,\ldots,I$. Briefly discuss the form of the law of motion for $v$ associated with the minimum cost insurance scheme.

#### *Exercise 21.2* **Wealth dynamics in moneylender model**

Consider the model in the text of the village with a moneylender. The village consists of a large number (e.g., a continuum) of households, each of which has an i.i.d. endowment process that is distributed as

$$\mathrm{Prob}(y_t=\bar y_s)=\frac{1-\lambda}{1-\lambda^S}\lambda^{s-1}$$

where $\lambda\in(0,1)$ and $\bar y_s=s+5$ is the $s$th possible endowment value, $s=1,\ldots,S$. Let $\beta\in(0,1)$ be the discount factor and $\beta^{-1}$ the gross rate of return at which the moneylender can borrow or lend. The typical household's one-period utility function is $u(c)=(1-\gamma)^{-1}c^{1-\gamma}$, where $\gamma$ is the household's coefficient of relative risk aversion. Assume the parameter values $(\beta,S,\gamma,\lambda)=(.5,20,2,.95)$.

*Hint:* The formulas given in the section 21.3.3 will be helpful in answering the following questions.

**a.**　Using Matlab, compute the optimal contract that the moneylender offers a villager, assuming that the contract leaves the villager indifferent between refusing and accepting the contract.

**b.**　Compute the expected profits that the moneylender earns by offering this contract for an initial discounted utility that equals the one that the household would receive in autarky.

**c.**　Let the cross-section distribution of consumption at time $t\geq 0$ be given by the c.d.f. $\mathrm{Prob}(c_t\leq \bar C)=F_t(\bar C)$. Compute $F_t$. Plot it for $t=0$, $t=5$, $t=10$, $t=500$.

**d.**　Compute the moneylender's savings for $t\geq 0$ and plot it for $t=0,\ldots,100$.

**e.**　Now adapt your program to find the initial level of promised utility $v>v_{\mathrm{aut}}$ that would set $P(v)=0$.

#### *Exercise 21.3* **Thomas and Worrall (1988)**

There is a competitive spot market for labor always available to each of a continuum of workers. Each worker is endowed with one unit of labor each period that he supplies inelastically to work either permanently for “the company” or each period in a new one-period job in the spot labor market. The worker's productivity in either the spot labor market or with the company is an i.i.d. endowment process that is distributed as

$$\mathrm{Prob}(w_t=\bar w_s)=\frac{1-\lambda}{1-\lambda^S}\lambda^{s-1}$$

where $\lambda\in(0,1)$ and $\bar w_s=s+5$ is the $s$th possible marginal product realization, $s=1,\ldots,S$. In the spot market, the worker is paid $w_t$. In the company, the worker is offered a history-dependent payment $\omega_t=f_t(h_t)$ where $h_t=w_t,\ldots,w_0$. Let $\beta\in(0,1)$ be the discount factor and $\beta^{-1}$ the gross rate of return at which the company can borrow or lend. The worker cannot borrow or lend. The worker's one-period utility function is $u(\omega)=(1-\gamma)^{-1}w^{1-\gamma}$ where $\omega$ is the period wage from the company, which equals consumption, and $\gamma$ is the worker's coefficient of relative risk aversion. Assume the parameter values $(\beta,S,\gamma,\lambda)=(.5,20,2,.95)$.

The company's discounted expected profits are

$$E\sum_{t=0}^{\infty}\beta^t(w_t-\omega_t).$$

The worker is free to walk away from the company at the start of any period, but must then stay in the spot labor market forever. In the spot labor market, the worker receives continuation value

$$v_{\mathrm{spot}}=\frac{Eu(w)}{1-\beta}.$$

The company designs a history-dependent compensation contract that must be sustainable (i.e., self-enforcing) in the face of the worker's freedom to enter the spot labor market at the beginning of period $t$ after he has observed $w_t$ but before he receives the $t$ period wage.

*Hint:* Do these questions ring a bell? See exercise 21.2.

**a.**　Using Matlab, compute the optimal contract that the company offers the worker, assuming that the contract leaves the worker indifferent between refusing and accepting the contract.

**b.**　Compute the expected profits that the firm earns by offering this contract for an initial discounted utility that equals the one that the worker would receive by remaining forever in the spot market.

**c.**　Let the distribution of wages that the firm offers to its workers at time $t\geq 0$ be given by the c.d.f. $\mathrm{Prob}(\omega_t\leq \bar w)=F_t(\bar w)$. Compute $F_t$. Plot it for $t=0$, $t=5$, $t=10$, $t=500$.

**d.**　Plot an expected wage-tenure profile for a new worker.

**e.**　Now assume that there is competition among companies and free entry. New companies enter by competing for workers by raising initial promised utility with the company. Adapt your program to find the initial level of promised utility $v>v_{\mathrm{spot}}$ that would set expected profits from the average worker $P(v)=0$.

#### *Exercise 21.4* **Thomas-Worrall meet Phelan-Townsend**

Consider the Thomas Worrall environment and denote $\Pi(y)$ the density of the i.i.d. endowment process, where $y$ belongs to the discrete set of endowment levels $Y=[\bar y_1,\ldots,\bar y_S]$. The one-period utility function is $u(c)=(1-\gamma)^{-1}(c-a)^{1-\gamma}$ where $\gamma>1$ and $\bar y_S>a>0$.

Discretize the set of transfers $B$ and the set of continuation values $W$. We assume that the discrete set $B\subset(a-\bar y_S,\bar b]$. Notice that with the one-period utility function above, the planner could never extract more than $a-\bar y_S$ from the agent. Denote $\Pi^v(b,w|y)$ the joint density over $(b,w)$ that the planner offers the agent who reports $y$ and to whom he has offered beginning-of-period promised value $v$. For each $y\in Y$ and each $v\in W$, the planner chooses a set of conditional probabilities $\Pi^v(b,w|y)$ to satisfy the Bellman equation

$$P(v)=\max_{\Pi^v(b,w,y)}\sum_{B\times W\times Y}[-b+\beta P(w)]\Pi^v(b,w,y) \tag{(1)}$$

subject to the following constraints:

$$v=\sum_{B\times W\times Y}[u(y+b)+\beta w]\Pi^v(b,w,y) \tag{(2)}$$

$$\sum_{B\times W}[u(y+b)+\beta w]\Pi^v(b,w|y)\geq \sum_{B\times W}[u(y+b)+\beta w]\Pi^v(b,w|\tilde y),\quad \forall(y,\tilde y)\in Y\times Y \tag{(3)}$$

$$\Pi^v(b,w,y)=\Pi(y)\Pi^v(b,w|y),\quad \forall(b,w,y)\in B\times W\times Y \tag{(4)}$$

$$\sum_{B\times W\times Y}\Pi^v(b,w,y)=1. \tag{(5)}$$

Here (2) is the promise-keeping constraint, (3) are the truth-telling constraints, and (4), (5) are restrictions imposed by the laws of probability.

**a.**　Verify that given $P(w)$, one step on the Bellman equation is a linear programming problem.

**b.**　Set $\beta=.94$, $a=5$, $\gamma=3$. Let $S,N_B,N_W$ be the number of points in the grids for $Y,B,W$, respectively. Set $S=10$, $N_B=N_W=25$. Set $Y=[6,\ 7,\ \ldots,\ 15]$, $\mathrm{Prob}(y_t=\bar y_s)=S^{-1}$. Set $W=[w_{\min},\ldots,w_{\max}]$ and $B=[b_{\min},\ldots,b_{\max}]$, where the intermediate points in $W$ and $B$, respectively, are equally spaced. Please set $w_{\min}=\frac{1}{1-\beta}\frac{1}{1-\gamma}(y_{\min}-a)^{1-\gamma}$ and $w_{\max}=w_{\min}/20$ (these are negative numbers, so $w_{\min}<w_{\max}$). Also set $b_{\min}=(1-y_{\max}+.33)$ and $b_{\max}=y_{\max}-y_{\min}$.

For these parameter values, compute the optimal contract by formulating a linear program for one step on the Bellman equation, then iterating to convergence on it.

**c.**　Notice the following probability laws:

$$\mathrm{Prob}(b_t,w_{t+1},y_t|w_t)\equiv\Pi^{w_t}(b_t,w_{t+1},y_t)$$

$$\mathrm{Prob}(w_{t+1}|w_t)=\sum_{b\in B,y\in Y}\Pi^{w_t}(b,w_{t+1},y)$$

$$\mathrm{Prob}(b_t,y_t|w_t)=\sum_{w_{t+1}\in W}\Pi^{w_t}(b_t,w_{t+1},y_t).$$

Please use these and other probability laws to compute $\mathrm{Prob}(w_{t+1}|w_t)$. Show how to compute $\mathrm{Prob}(c_t)$, assuming a given initial promised value $w_0$.

**d.**　Assume that $w_0\approx -2$. Compute and plot $F_t(c)=\mathrm{Prob}(c_t\leq c)$ for $t=1,5,10,100$. Qualitatively, how do these distributions compare with those for the simple village and moneylender model with no information problem and one-sided lack of commitment?

#### *Exercise 21.5* **The IMF**

Consider the problem of a government of a small country that has to finance an exogenous stream of expenditures $\{g_t\}$. For time $t\geq 0$, $g_t$ is i.i.d. with $\mathrm{Prob}(g_t=\bar g_s)=\pi_s$ where $\pi_s>0$, $\sum_{s=1}^{S}\pi_s=1$ and $0<\bar g_1<\cdots<\bar g_S$. Raising revenues by taxation is distorting. In fact, the government confronts a dead-weight loss function $W(T_t)$ that measures the distortion at time $t$. Assume that $W$ is an increasing, twice continuously differentiable, strictly convex function that satisfies $W(0)=0$, $W'(0)=0$, $W'(T)>0$ for $T>0$ and $W''(T)>0$ for $T\geq 0$. The government's intertemporal loss function for taxes is such that it wants to minimize

$$E_{-1}\sum_{t=0}^{\infty}\beta^t W(T_t),\qquad \beta\in(0,1)$$

where $E_{-1}$ is the mathematical expectation before $g_0$ is realized. If it cannot borrow or lend, the government's budget constraint is $g_t=T_t$. In fact, the government is unable to borrow and lend except through an international coalition of lenders called the IMF. If it does not have an arrangement with the IMF, the country is in autarky and the government's loss is the value

$$v_{\mathrm{aut}}=E\sum_{t=0}^{\infty}\beta^t W(g_t).$$

The IMF itself is able to borrow and lend at a constant risk-free gross rate of interest of $R=\beta^{-1}$. The IMF offers the country a contract that gives the country a net transfer of $g_t-T_t$. A contract is a sequence of functions for $t\geq 0$, the time $t$ component of which maps the history $g^t$ into a net transfer $g-T_t$. The IMF has the ability to commit to the contract. However, the country cannot commit to honor the contract. Instead, at the beginning of each period, after $g_t$ has been realized but before the net transfer $g_t-T_t$ has been received, the government can default on the contract, in which case it receives loss $W(g_t)$ this period and the autarky value ever after. A contract is said to be sustainable if it is immune to the threat of repudiation, i.e., if it provides the country with the incentive not to leave the arrangement with the IMF. The present value of the contract to the IMF is

$$E\sum_{t=0}^{\infty}\beta^t(T_t-g_t).$$

**a.**　Write a Bellman equation that can be used to find an optimal sustainable contract.

**b.**　Characterize an optimal sustainable contract that delivers initial promised value $v_{\mathrm{aut}}$ to the country (i.e., a contract that renders the country indifferent between accepting and not accepting the IMF contract starting from autarky).

**c.**　Can you say anything about a typical pattern of government tax collections $T_t$ and distortions $W(T_t)$ over time for a country in an optimal sustainable contract with the IMF? What about the average pattern of government surpluses $T_t-g_t$ across a panel of countries with identical $g_t$ processes and $W$ functions? Would there be a “cohort” effect in such a panel (i.e., would the calendar date when the country signed up with the IMF matter)?

**d.**　If the optimal sustainable contract gives the country value $v_{\mathrm{aut}}$, can the IMF expect to earn anything from the contract?
