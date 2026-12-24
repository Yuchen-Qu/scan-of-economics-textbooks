---
title: "Chapter 22 Equilibrium without Commitment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "972-997"
printed_pages: "933-958"
transcribed: "2026-12-24"
---

## Chapter 22 Equilibrium without Commitment

### 22.1. Two-sided lack of commitment

In section 21.3 of the previous chapter, we studied insurance without commitment. That was a “small open economy” analysis since the moneylender could borrow or lend resources outside of the village at a given interest rate. Recall also the asymmetry in the environment where villagers could not make any commitments while the moneylender was assumed to be able to commit. We will now study a closed system without access to an outside credit market. Any household’s consumption in excess of its own endowment must then come from the endowments of other households in the economy. We will also adopt the symmetric assumption that no one is able to make commitments. That is, any contract prescribing an exchange of goods today in anticipation of future exchanges of goods represents a sustainable allocation only if current and future exchanges satisfy participation constraints for all households involved in the contractual arrangement. Households are free to walk away from the arrangement at any point in time and thereafter to live in autarky. Such a contract design problem with participation constraints on both sides of an exchange represents a problem with two-sided lack of commitment, as compared to the problem with one-sided lack of commitment in section 21.3.

This chapter draws on the work of Thomas and Worrall (1988, 1994) and Kocherlakota (1996b). At the end of the chapter, we also discuss market arrangements for decentralizing the constrained Pareto optimal allocation, as studied by Kehoe and Levine (1993) and Alvarez and Jermann (2000).

### 22.2. A closed system

Thomas and Worrall’s (1988) model of self-enforcing wage contracts is an antecedent to our villager-moneylender environment. The counterpart to our moneylender in their model is a risk-neutral firm that forms a long-term relationship with a risk-averse worker. In their model, there is also a competitive spot market for labor where a worker is paid $y_t$ at time $t$. The worker is always free to walk away from the firm and work in that spot market. But if he does, he can never again enter into a long-term relationship with another firm. The firm seeks to maximize the discounted stream of expected future profits by designing a long-term wage contract that is self-enforcing in the sense that it never gives the worker an incentive to quit. In a contract that stipulates a wage $c_t$ at time $t$, the firm earns time $t$ profits of $y_t-c_t$ (as compared to hiring a worker in the spot market for labor). If Thomas and Worrall had assumed a commitment problem only on the part of the worker, their model would be formally identical to our villager-moneylender environment. However, Thomas and Worrall also assume that the firm itself can renege on a wage contract and buy labor at the random spot market wage. Hence, they require that in a self-enforcing wage contract neither party ever wants to renege.

Kocherlakota (1996b) studies a model similar to Thomas and Worrall’s.[1] Kocherlakota’s counterpart to Thomas and Worrall’s firm is a risk-averse second household. In Kocherlakota’s model, two households receive stochastic endowments. The contract design problem is to find an insurance/transfer arrangement that reduces consumption risk while respecting participation constraints: both households must be induced each period not to walk away from the arrangement. Kocherlakota uses his model in an interesting way to help interpret empirically estimated conditional consumption-income covariances that seem to violate the hypothesis of complete risk sharing. Kocherlakota investigates the extent to which those failures reflect impediments to enforcement represented by his participation constraints.

> **[Note 1]**　The working paper of Thomas and Worrall (1994) also analyzed a multiple agent closed model like Kocherlakota’s. Thomas and Worrall’s (1994) analysis evolved into an article by Ligon, Thomas, and Worrall (2002) that we discuss in section 22.13.

To create a stationary stochastic environment, Kocherlakota assumes two-sided lack of commitment. In our model of villagers facing a moneylender in section 21.3, imperfect risk sharing is temporary and so would not prevail in a stochastic steady state. In Kocherlakota’s model, imperfect risk sharing can be perpetual. There are equal numbers of two types of households in the village. Each of the households has the preferences, endowments, and autarkic utility possibilities described in chapter 21. Here we assume that the endowments of the two types of households are perfectly negatively correlated. Whenever a household of type 1 receives $\bar y_s$, a household of type 2 receives $1-\bar y_s$. We assume that $y_t$ is independently and identically distributed according to the discrete probability distribution $\mathrm{Prob}(y_t=\bar y_s)=\Pi_s$, where we assume that $\bar y_s\in[0,1]$. We also assume that the $\Pi_s$’s are such that the distribution of $y_t$ is identical to that of $1-y_t$. Also, now the planner has access to neither borrowing nor lending opportunities, and is confined to reallocating consumption goods between the two types of households. This limitation leads to two participation constraints. At time $t$, the type 1 household receives endowment $y_t$ and consumption $c_t$, while the type 2 household receives $1-y_t$ and $1-c_t$.

In this setting, an allocation is said to be sustainable[2] if for all $t\geq 0$ and for all histories $h_t$

$$u(c_t)-u(y_t)+\beta E_t\sum_{j=1}^{\infty}\beta^{j-1}[u(c_{t+j})-u(y_{t+j})]\geq 0, \tag{22.2.1a}$$

$$u(1-c_t)-u(1-y_t)+\beta E_t\sum_{j=1}^{\infty}\beta^{j-1}[u(1-c_{t+j})-u(1-y_{t+j})]\geq 0. \tag{22.2.1b}$$

> **[Note 2]**　Kocherlakota says $subgame$ $perfect$ rather than $sustainable$.

Let $\Gamma$ denote the set of sustainable allocations. We seek the following function:

$$Q(\triangle)=\max_{\{c_t\}} E_{-1}\sum_{t=0}^{\infty}\beta^t[u(1-c_t)-u(1-y_t)] \tag{22.2.2a}$$

subject to

$$\{c_t\}\in\Gamma, \tag{22.2.2b}$$

$$E_{-1}\sum_{t=0}^{\infty}\beta^t[u(c_t)-u(y_t)]\geq \triangle. \tag{22.2.2c}$$

The function $Q(\triangle)$ depicts a (constrained) Pareto frontier by portraying the maximized value of the expected lifetime utility of the type 2 household subject to the type 1 household receiving an expected lifetime utility that exceeds its autarkic welfare level by at least $\triangle$ utils. To find this Pareto frontier, we first solve for the consumption dynamics that characterize all efficient contracts. From these optimal consumption dynamics, it will be straightforward to compute the $ex$ $ante$ division of gains from an efficient contract.

### 22.3. Recursive formulation

We choose to study Kocherlakota’s model using the approach proposed by Thomas and Worrall.[3] Thomas and Worrall (1988) formulate the contract design problem as a dynamic program, where the state of the system $prior$ to the current period’s endowment realization is given by a vector $[x_1\ x_2\ \ldots\ x_s\ \ldots\ x_S]$. Here $x_s$ is the value of the expression on the left side of (22.2.1a) that is promised to a type 1 agent conditional on the current period’s endowment realization being $\bar y_s$. Let $Q_s(x_s)$ then denote the corresponding value of expression (22.2.1b) that is promised to a type 2 agent.[4] When the endowment realization $\bar y_s$ is associated with a promise to a type 1 agent equal to $x_s=x$, we can write the Bellman equation as

> **[Note 3]**　Kocherlakota instead extended the approach that we used in the villager-moneylender model of section 21.3 to an environment with two-sided lack of commitment. We followed Kocherlakota in chapter 15 of the first edition of this book. However, when applied to problems with two-sided lack of commitment, this approach encounters a technical difficulty associated with possible kinks in the Pareto frontier. (We first encountered this difficulty when we assigned a version of exercise 22.3 to our students.) Thomas and Worrall’s approach avoids this nondifferentiability problem by using conditional Pareto frontiers, one for each realization of the endowment.
> **[Note 4]**　$Q_s(\cdot)$ is a Pareto frontier conditional on the endowment realization $\bar y_s$, while $Q(\cdot)$ in (22.2.2a) is an $ex$ $ante$ Pareto frontier before observing any endowment realization.

$$Q_s(x)=\max_{c,\{\chi_j\}_{j=1}^S}\{u(1-c)-u(1-\bar y_s)+\beta\sum_{j=1}^S\Pi_j Q_j(\chi_j)\} \tag{22.3.1a}$$

subject to

$$u(c)-u(\bar y_s)+\beta\sum_{j=1}^S\Pi_j\chi_j\geq x, \tag{22.3.1b}$$

$$\chi_j\geq 0,\qquad j=1,\ldots,S; \tag{22.3.1c}$$

$$Q_j(\chi_j)\geq 0,\qquad j=1,\ldots,S; \tag{22.3.1d}$$

$$c\in[0,1], \tag{22.3.1e}$$

where expression (22.3.1b) is the promise-keeping constraint, expression (22.3.1c) is the participation constraint for the type 1 agent, and expression (22.3.1d) is the participation constraint for the type 2 agent. The set of feasible $c$ is given by expression (22.3.1e).

Thomas and Worrall prove the existence of a compact interval that contains all permissible continuation values $\chi_j$:

$$\chi_j\in[0,\bar x_j]\text{ for }j=1,2,\ldots,S. \tag{22.3.1f}$$

Thomas and Worrall also show that the Pareto-frontier $Q_j(\cdot)$ is decreasing, strictly concave, and continuously differentiable on $[0,\bar x_j]$. The bounds on $\chi_j$ are motivated as follows. The contract cannot award the type 1 agent a value of $\chi_j$ less than zero because that would correspond to an expected future lifetime utility below the agent’s autarky level. There exists an upper bound $\bar x_j$ above which the planner would never find it optimal to award the type 1 agent a continuation value conditional on next period’s endowment realization being $\bar y_j$. It would simply be impossible to deliver a higher continuation value because of the participation constraints. In particular, the upper bound $\bar x_j$ is such that

$$Q_j(\bar x_j)=0. \tag{22.3.2}$$

Here a type 2 agent receives an expected lifetime utility equal to his autarky level if the next period’s endowment realization is $\bar y_j$ and a type 1 agent is promised the upper bound $\bar x_j$. Our two- and three-state examples in sections 22.10 and 22.11 illustrate what determines $\bar x_j$.

Attach Lagrange multipliers $\mu$, $\beta\Pi_j\lambda_j$, and $\beta\Pi_j\theta_j$ to expressions (22.3.1b), (22.3.1c), and (22.3.1d), then get the following first-order conditions for $c$ and $\chi_j$:[5]

$$c:\quad -u'(1-c)+\mu u'(c)=0, \tag{22.3.3a}$$

$$\chi_j:\quad \beta\Pi_j Q_j'(\chi_j)+\mu\beta\Pi_j+\beta\Pi_j\lambda_j+\beta\Pi_j\theta_j Q_j'(\chi_j)=0. \tag{22.3.3b}$$

> **[Note 5]**　Here we are proceeding under the conjecture that the nonnegativity constraints on consumption in (22.3.1e), $c\geq 0$ and $1-c\geq 0$, are not binding. This conjecture is confirmed below when it is shown that optimal consumption levels satisfy $c\in[\bar y_1,\bar y_S]$.

By the envelope theorem,

$$Q_s'(x)=-\mu. \tag{22.3.4}$$

After substituting (22.3.4) into (22.3.3a) and (22.3.3b), respectively, the optimal choices of $c$ and $\chi_j$ satisfy

$$Q_s'(x)=-\frac{u'(1-c)}{u'(c)}, \tag{22.3.5a}$$

$$Q_s'(x)=(1+\theta_j)Q_j'(\chi_j)+\lambda_j. \tag{22.3.5b}$$

### 22.4. Equilibrium consumption

#### 22.4.1. Consumption dynamics

From equation (22.3.5a), the consumption $c$ of a type 1 agent is an increasing function of the promised value $x$. The properties of the Pareto frontier $Q_s(x)$ imply that $c$ is a differentiable function of $x$ on $[0,\bar x_s]$. Since $x\in[0,\bar x_s]$, $c$ is contained in the nonempty compact interval $[\underline c_s,\bar c_s]$, where

$$Q_s'(0)=-\frac{u'(1-\underline c_s)}{u'(\underline c_s)}\qquad\text{and}\qquad Q_s'(\bar x_s)=-\frac{u'(1-\bar c_s)}{u'(\bar c_s)}.$$

Thus, if $c=\underline c_s$, $x=0$, so that a type 1 agent gets no gain from the contract from then on. If $c=\bar c_s$, $Q_s(x)=Q_s(\bar x_s)=0$, so that a type 2 agent gets no gain.

Equation (22.3.5a) can be expressed as

$$c=g(Q_s'(x)), \tag{22.4.1}$$

where $g$ is a continuously and strictly decreasing function. By substituting the inverse of that function into equation (22.3.5b), we obtain the expression

$$g^{-1}(c)=(1+\theta_j)g^{-1}(c_j)+\lambda_j, \tag{22.4.2}$$

where $c$ is again the current consumption of a type 1 agent and $c_j$ is his next period’s consumption when next period’s endowment realization is $\bar y_j$. The optimal consumption dynamics implied by an efficient contract are evidently governed by whether or not agents’ participation constraints are binding. For any given endowment realization $\bar y_j$ next period, only one of the participation constraints in (22.3.1c) and (22.3.1d) can bind. Hence, there are three regions of interest for any given realization $\bar y_j$:

1. Neither participation constraint binds. When $\lambda_j=\theta_j=0$, the consumption dynamics in (22.4.2) satisfy

$$g^{-1}(c)=g^{-1}(c_j)\quad\Longrightarrow\quad c=c_j,$$

where $c=c_j$ follows from the fact that $g^{-1}(\cdot)$ is a strictly decreasing function. Hence, consumption is independent of the endowment and the agents are offered full insurance against endowment realizations so long as there are no binding participation constraints. The constant consumption allocation is determined by the “temporary relative Pareto weight” $\mu$ in equation (22.3.3a).

2. The participation constraint of a type 1 person binds ($\lambda_j>0$), but $\theta_j=0$. Thus, condition (22.4.2) becomes

$$g^{-1}(c)=g^{-1}(c_j)+\lambda_j\quad\Longrightarrow\quad g^{-1}(c)>g^{-1}(c_j)\quad\Longrightarrow\quad c<c_j.$$

The planner raises the consumption of the type 1 agent in order to satisfy his participation constraint. The strictly positive Lagrange multiplier, $\lambda_j>0$, implies that (22.3.1c) holds with equality, $\chi_j=0$. That is, the planner raises the welfare of a type 1 agent just enough to make her indifferent between choosing autarky and staying with the optimal insurance contract. In effect, the planner minimizes the change in last period’s relative welfare distribution that is needed to induce the type 1 agent not to abandon the contract. The welfare of the type 1 agent is raised both through the mentioned higher consumption $c_j>c$ and through the expected higher future consumption. Recall our earlier finding that implies that the new higher consumption level will remain unchanged so long as there are no binding participation constraints. It follows that the contract for agent 1 displays $amnesia$ when agent 1’s participation constraint is binding, because the previously promised value $x$ becomes irrelevant for the consumption allocated to agent 1 from now on.

3. The participation constraint of a type 2 person binds ($\theta_j>0$), but $\lambda_j=0$. Thus, condition (22.4.2) becomes

$$g^{-1}(c)=(1+\theta_j)g^{-1}(c_j)\quad\Longrightarrow\quad g^{-1}(c)<g^{-1}(c_j)\quad\Longrightarrow\quad c>c_j,$$

where we have used the fact that $g^{-1}(\cdot)$ is a negative number. This situation is the mirror image of the previous case. When the participation constraint of the type 2 agent binds, the planner induces the agent to remain with the optimal contract by increasing her consumption $(1-c_j)>(1-c)$ but only by enough that she remains indifferent to the alternative of choosing autarky, $Q_j(\chi_j)=0$. And once again, the change in the welfare distribution persists in the sense that the new consumption level will remain unchanged so long as there are no binding participation constraints. The amnesia property prevails again.

We can assemble these results to characterize the contract by arguing that when $c<\underline c_j$, the participation constraint of the type 1 agent binds, while if $c>\bar c_j$, the participation constraint of a type 2 agent binds. Thus, assume that $c<\underline c_j$. Then since it must be that $c_j\geq\underline c_j$, it follows that $c\leq\underline c_j$, so we must be in the region where the participation constraint of the type 1 agent binds, which in turn implies that $c_j=\underline c_j$. A symmetric argument that applies when the participation constraint of a type 2 argument applies, allowing us to summarize the consumption dynamics of an efficient contract as follows. Given the current consumption $c$ of the type 1 agent, next period’s consumption conditional on next period’s endowment realization $\bar y_j$ satisfies

$$c_j=\begin{cases}\underline c_j & \text{if } c<\underline c_j \text{ (p.c. of type 1 binds)},\\ c & \text{if } c\in[\underline c_j,\bar c_j] \text{ (p.c. of neither type binds)},\\ \bar c_j & \text{if } c>\bar c_j \text{ (p.c. of type 2 binds)}.\end{cases} \tag{22.4.3}$$

#### 22.4.2. Consumption intervals cannot contain each other

We will show that

$$\bar y_k>\bar y_q\quad\Longrightarrow\quad \bar c_k>\bar c_q\ \text{and}\ \underline c_k>\underline c_q. \tag{22.4.4}$$

Hence, no consumption interval can contain another. Depending on parameter values, the consumption intervals can be either overlapping or disjoint.

As an intermediate step, it is useful to first verify that the following assertion is correct for any $k,q=1,2,\ldots,S$, and for any $x\in[0,\bar x_q]$:

$$Q_k(x+u(\bar y_q)-u(\bar y_k))=Q_q(x)+u(1-\bar y_q)-u(1-\bar y_k). \tag{22.4.5}$$

After invoking functional equation (22.3.1), the left side of (22.4.5) is equal to

$$Q_k(x+u(\bar y_q)-u(\bar y_k))=\max_{c,\{\chi_j\}_{j=1}^S}\{u(1-c)-u(1-\bar y_k)+\beta\sum_{j=1}^S\Pi_j Q_j(\chi_j)\}$$

subject to

$$u(c)-u(\bar y_k)+\beta\sum_{j=1}^S\Pi_j\chi_j\geq x+u(\bar y_q)-u(\bar y_k)$$

and (22.3.1c)–(22.3.1e); and the right side of (22.4.5) is equal to

$$Q_q(x)+u(1-\bar y_q)-u(1-\bar y_k)=\max_{c,\{\chi_j\}_{j=1}^S}\{u(1-c)-u(1-\bar y_q)+\beta\sum_{j=1}^S\Pi_j Q_j(\chi_j)\}+u(1-\bar y_q)-u(1-\bar y_k)$$

subject to

$$u(c)-u(\bar y_q)+\beta\sum_{j=1}^S\Pi_j\chi_j\geq x$$

and (22.3.1c)–(22.3.1e). We can then verify (22.4.5).[6] And after differentiating that expression with respect to $x$,

$$Q_k'(x+u(\bar y_q)-u(\bar y_k))=Q_q'(x). \tag{22.4.6}$$

> **[Note 6]**　The two optimization problems on the left and the right sides of expression (22.4.5) share the common objective of maximizing the expected utility of the type 2 agent, minus an identical constant. The optimization is subject to the same constraints, $u(c)-u(\bar y_q)+\beta\sum_{j=1}^S\Pi_j\chi_j\geq x$ and (22.3.1c)–(22.3.1e). Hence, they are identical well-defined optimization problems. The observant reader should not be concerned with the fact that $Q_k(\cdot)$ on the left side of (22.4.5) might be evaluated at a promised value outside of the range $[0,\bar x_k]$. This causes no problem because the optimization problem imposes no participation constraint in the current period, in contrast to the restrictions on future continuation values in (22.3.1c) and (22.3.1d).

To show that $\bar y_k>\bar y_q$ implies $\bar c_k>\bar c_q$, set $x=\bar x_q$ in expression (22.4.5),

$$Q_k(\bar x_q+u(\bar y_q)-u(\bar y_k))=u(1-\bar y_q)-u(1-\bar y_k)>0, \tag{22.4.7}$$

where we have used $Q_q(\bar x_q)=0$. After also invoking $Q_k(\bar x_k)=0$ and the fact that $Q_k(\cdot)$ is decreasing, it follows from $Q_k(\bar x_q+u(\bar y_q)-u(\bar y_k))>0$ that

$$\bar x_k>\bar x_q+u(\bar y_q)-u(\bar y_k).$$

So by the strict concavity of $Q_k(\cdot)$, we have

$$Q_k'(\bar x_k)<Q_k'(\bar x_q+u(\bar y_q)-u(\bar y_k))=Q_q'(\bar x_q), \tag{22.4.8}$$

where the equality is given by (22.4.6). Finally, by using function (22.4.1) and the present finding that $Q_k'(\bar x_k)<Q_q'(\bar x_q)$, we can verify our assertion that

$$\bar c_k=g(Q_k'(\bar x_k))>g(Q_q'(\bar x_q))=\bar c_q.$$

We leave it to the reader as an exercise to construct a symmetric argument to show that $\bar y_k>\bar y_q$ implies $\underline c_k>\underline c_q$.

#### 22.4.3. Endowments are contained in the consumption intervals

We will show that

$$\bar y_s\in[\underline c_s,\bar c_s],\quad\forall s;\quad\text{and}\quad \bar y_1=\underline c_1\ \text{and}\ \bar y_S=\bar c_S. \tag{22.4.9}$$

First, we show that $\bar y_s\leq\bar c_s$ for all $s$; and $\bar y_S=\bar c_S$. Let $x=\bar x_s$ in the functional equation (22.3.1), then $c=\bar c_s$ and

$$u(1-\bar c_s)-u(1-\bar y_s)+\beta\sum_{j=1}^S\Pi_j Q_j(\chi_j)=0 \tag{22.4.10}$$

with $\{\chi_j\}_{j=1}^S$ being optimally chosen. Since $Q_j(\chi_j)\geq 0$, it follows immediately that

$$u(1-\bar c_s)-u(1-\bar y_s)\leq 0\quad\Longrightarrow\quad \bar y_s\leq\bar c_s.$$

To establish strict equality for $s=S$, we note that

$$Q_j'(\chi_j)\geq Q_j'(\bar x_j)\geq Q_S'(\bar x_S),$$

where the first weak inequality follows from the fact that all permissible $\chi_j\leq\bar x_j$ and $Q_j(\cdot)$ is strictly concave, and the second weak inequality is given by (22.4.8). In fact, we showed above that the second inequality holds strictly for $j<S$ and therefore, by the condition for optimality in (22.3.5b),

$$Q_S'(\bar x_S)=(1+\theta_j)Q_j'(\chi_j)\quad\text{with}\quad \theta_j>0,\text{ for }j<S;\quad\text{and}\quad \theta_S=0,$$

which imply $\chi_j=\bar x_j$ for all $j$. After also invoking the corresponding expression (22.4.10) for $s=S$, we can complete the argument:

$$\beta\sum_{j=1}^S\Pi_j Q_j(\bar x_j)=0\quad\Longrightarrow\quad u(1-\bar c_S)-u(1-\bar y_S)=0\quad\Longrightarrow\quad \bar y_S=\bar c_S.$$

We leave it as an exercise for the reader to construct a symmetric argument showing that $\bar y_s\geq\underline c_s$ for all $s$; and $\bar y_1=\underline c_1$.

#### 22.4.4. All consumption intervals are nondegenerate (unless autarky is the only sustainable allocation)

Suppose that the consumption interval associated with endowment realization $\bar y_k$ is degenerate, i.e., $\underline c_k=\bar c_k=\bar y_k$. (The last inequality follows from section 22.4.3, where we established that the endowment is contained in the consumption interval.) Since the consumption interval is degenerate, it follows that the range of permissible continuation values associated with endowment realization $\bar y_k$ is also degenerate, i.e., $\chi_k\in[0,\bar x_k]=\{0\}$. Recall that $\chi_k$ is the number of utils awarded to the type 1 household over and above its autarkic welfare level, given endowment realization $\bar y_k$:

$$0=\chi_k=u(\bar y_k)-u(\bar y_k)+\beta\sum_{j=1}^S\Pi_j\chi_j,$$

where we have invoked the degenerate consumption interval, $c=\bar y_k$, and where $\chi_j$ are optimally chosen subject to the constraints $\chi_j\geq 0$ for all $j\in\mathbf S$. It follows immediately that $\chi_j=0$ for all $j\in\mathbf S$, given the current endowment realization $\bar y_k$.

Due to the degenerate range of continuation values associated with endowment realization $\bar y_k$, i.e., $\chi_k\in\{0\}$, it must be the case that the type 2 household also receives its autarkic welfare level, given endowment realization $\bar y_k$:[7]

$$0=Q_k(\chi_k)=u(1-\bar y_k)-u(1-\bar y_k)+\beta\sum_{j=1}^S\Pi_j Q_j(\chi_j)$$

> **[Note 7]**　Obviously, there would be a contradiction if the type 2 household were to receive $Q_k(\chi_k)>0$. The reason is that then it would be possible to transfer current consumption from the type 2 household to the type 1 household without violating the type 2 household’s participation constraint, and hence the consumption interval associated with endowment realization $\bar y_k$ could not be degenerate.

where we have invoked the degenerate consumption interval, and where continuation values $Q_j(\chi_j)$ are subject to the constraints $Q_j(\chi_j)\geq 0$ for all $j\in\mathbf S$. It follows immediately that $Q_j(\chi_j)=0$ for all $j\in\mathbf S$, given the current endowment realization $\bar y_k$. Hence, given endowment realization $\bar y_k$, we have continuation values of the type 2 household satisfying $Q_j(\chi_j)=0$, so it must be the case that the optimally chosen $\chi_j$ are set at their maximum permissible values, $\chi_j=\bar x_j$. Moreover, we know from above that the optimal values also satisfy $\chi_j=0$, and therefore we can conclude that $\bar x_j=0$ for all $j\in\mathbf S$.

We have shown that if one consumption interval is degenerate, then all consumption intervals must be degenerate, i.e., $\underline c_s=\bar c_s=\bar y_s$ for all $s\in\mathbf S$. This finding seems rather intuitive. A degenerate consumption interval associated with any endowment realization $\bar y_k$ implies that, given the realization of $\bar y_k$, none of the households has anything to gain from the optimal contract, neither from current transfers nor from future risk sharing. That can only happen if autarky is the only sustainable allocation.

### 22.5. Pareto frontier and ex ante division of the gains

We have characterized the optimal consumption dynamics of any efficient contract. The consumption intervals $\{[\underline c_j,\bar c_j]\}_{j=1}^S$ and the updating rules in (22.4.3) are identical for all efficient contracts. The $ex$ $ante$ division of gains from an efficient contract can be viewed as being determined by an implicit past consumption level, $c_\triangle\in[\underline c_1,\bar c_S]$: by (22.4.9), this can also be written as $c_\triangle\in[\bar y_1,\bar y_S])$. A contract with an implicit past consumption level $c_\triangle=\underline c_1$ gives all of the surplus to the type 2 agent and none to the type 1 agent. This follows immediately from the updating rules in (22.4.3) that prescribe a first-period consumption level equal to $c_j$ if the endowment realization is $\bar y_j$. The corresponding promised value to the type 1 agent, conditional on endowment realization $\bar y_j$, is $\chi_j=0$. Thus, the $ex$ $ante$ gain to the type 1 agent in expression (22.2.2c) becomes

$$\triangle\big|_{c_\triangle=\underline c_1}=\sum_{j=1}^S\Pi_j\chi_j\big|_{c_\triangle=\underline c_1}=0.$$

Similarly, we can show that a contract with an implicit consumption level $c_\triangle=\bar c_S$ gives all of the surplus to the type 1 agent and none to the type 2 agent. The updating rules in (22.4.3) will then prescribe a first-period consumption level equal to $\bar c_j$ if the endowment realization is $\bar y_j$ with a corresponding promised value of $\chi_j=\bar x_j$. We can compute the $ex$ $ante$ gain to the type 1 agent as

$$\triangle\big|_{c_\triangle=\bar c_S}=\sum_{j=1}^S\Pi_j\bar x_j\equiv\triangle_{\max}.$$

For these two endpoints of the interval $c_\triangle\in[\underline c_1,\bar c_S]$, the $ex$ $ante$ gains attained by the type 2 agent in expression (22.2.2a) become

$$Q(\triangle)\big|_{c_\triangle=\underline c_1}=Q(0)=\sum_{j=1}^S\Pi_j Q_j(0)=\triangle_{\max},$$

$$Q(\triangle)\big|_{c_\triangle=\bar c_S}=Q(\triangle_{\max})=\sum_{j=1}^S\Pi_j Q_j(\bar x_j)=0,$$

where the equality $Q(0)=\triangle_{\max}$ follows from the symmetry of the environment with respect to the type 1 and type 2 agents’ preferences and endowment processes.

### 22.6. Consumption distribution

#### 22.6.1. Asymptotic distribution

The asymptotic consumption distribution depends sensitively on whether there exists a first-best sustainable allocation. We say that a sustainable allocation is $first$ $best$ if the participation constraint of neither agent ever binds. As we have seen, nonbinding participation constraints imply that consumption remains constant over time. Thus, a first-best sustainable allocation can exist only if the intersection of all the consumption intervals $\{[\underline c_j,\bar c_j]\}_{j=1}^S$ is nonempty. Define the following two critical numbers

$$\bar c_{\min}\equiv\min\{\bar c_j\}_{j=1}^S=\bar c_1, \tag{22.6.1a}$$

$$\underline c_{\max}\equiv\max\{\underline c_j\}_{j=1}^S=\underline c_S, \tag{22.6.1b}$$

where the two equalities are implied by (22.4.4). A necessary and sufficient condition for the existence of a first-best sustainable allocation is that $\bar c_{\min}\geq\underline c_{\max}$. Within a first-best sustainable allocation, there is complete risk sharing.

For high enough values of $\beta$, sufficient endowment risk, and enough curvature of $u(\cdot)$, there will exist a set of first-best sustainable allocations, i.e., $\bar c_{\min}\geq\underline c_{\max}$. If the $ex$ $ante$ division of the gains is then given by an implicit initial consumption level $c_\triangle\in[\underline c_{\max},\bar c_{\min}]$, it follows by the updating rules in (22.4.3) that consumption remains unchanged forever, and therefore the asymptotic consumption distribution is degenerate.

But what happens if the $ex$ $ante$ division of gains is associated with an implicit initial consumption level outside of this range, or if there does not exist any first-best sustainable allocation ($\bar c_{\min}<\underline c_{\max}$)? To understand the convergence of consumption to an asymptotic distribution in general, we make the following observations. According to the updating rules in (22.4.3), any increase in the consumption of a type 1 person between two consecutive periods has consumption attaining the lower bound of some consumption interval. It follows that in periods of increasing consumption, the consumption level is bounded above by $\underline c_{\max}(=\underline c_S)$ and hence increases can occur only if the initial consumption level is less than $\underline c_{\max}$. Similarly, any decrease in consumption between two consecutive periods has consumption attain the upper bound of some consumption interval. It follows that in periods of decreasing consumption, consumption is bounded below by $\bar c_{\min}(=\bar c_1)$ and hence decreases can only occur if initial consumption is higher than $\bar c_{\min}$. Given a current consumption level $c$, we can then summarize the permissible range for next-period consumption $c'$ as follows:

$$\text{if }c\leq\underline c_{\max}\text{ then }c'\in[\min\{c,\bar c_{\min}\},\underline c_{\max}], \tag{22.6.2a}$$

$$\text{if }c\geq\bar c_{\min}\text{ then }c'\in[\bar c_{\min},\max\{c,\underline c_{\max}\}]. \tag{22.6.2b}$$

#### 22.6.2. Temporary imperfect risk sharing

We now return to the case that there exist first-best sustainable allocations, $\bar c_{\min}\geq\underline c_{\max}$, but we let the $ex$ $ante$ division of gains be given by an implicit initial consumption level $c_\triangle\notin[\underline c_{\max},\bar c_{\min}]$. The permissible range for next-period consumption, as given in (22.6.2), and the support of the asymptotic consumption becomes

$$\text{if }c\leq\underline c_{\max}\quad\text{then}\quad c'\in[c,\underline c_{\max}]\quad\text{and}\quad \lim_{t\rightarrow\infty}c_t=\underline c_{\max}=\underline c_S, \tag{22.6.3a}$$

$$\text{if }c\geq\bar c_{\min}\quad\text{then}\quad c'\in[\bar c_{\min},c]\quad\text{and}\quad \lim_{t\rightarrow\infty}c_t=\bar c_{\min}=\bar c_1. \tag{22.6.3b}$$

We have monotone convergence in (22.6.3a) for two reasons. First, consumption is bounded from above by $\underline c_{\max}$. Second, consumption cannot decrease when $c\leq\bar c_{\min}$ and by assumption $\bar c_{\min}\geq\underline c_{\max}$, so consumption cannot decrease when $c\leq\underline c_{\max}$. It follows immediately that $\underline c_{\max}$ is an absorbing point that is attained as soon as the endowment $\bar y_S$ is realized with its consumption level $\underline c_S=\underline c_{\max}$. Similarly, the explanation for monotone convergence in (22.6.3b) goes as follows. First, consumption is bounded from below by $\bar c_{\min}$. Second, consumption cannot increase when $c\geq\underline c_{\max}$ and by assumption $\bar c_{\min}\geq\underline c_{\max}$, so consumption cannot increase when $c\geq\bar c_{\min}$. It follows immediately that $\bar c_{\min}$ is an absorbing point that is attained as soon as the endowment $\bar y_1$ is realized with its consumption level $\bar c_1=\bar c_{\min}$.

These convergence results assert that imperfect risk sharing is at most temporary if the set of first-best sustainable allocations is nonempty. Notice that when an economy begins with an implicit initial consumption outside of the interval of sustainable constant consumption levels, the subsequent monotone convergence to the closest endpoint of that interval is reminiscent of our earlier analysis of the moneylender and the villagers with one-sided lack of commitment in section 21.3. In the current setting, the agent who is relatively disadvantaged under the initial welfare assignment will see her consumption weakly increase over time until she has experienced the endowment realization that is most favorable to her. From there on, the consumption level remains constant forever, and the participation constraints will never bind again.

#### 22.6.3. Permanent imperfect risk sharing

If the set of first-best sustainable allocations is empty ($\bar c_{\min}<\underline c_{\max}$), it breaks the monotone convergence to a constant consumption level. The updating rules in (22.4.3) imply that the permissible range for next-period consumption in (22.6.2) will ultimately shrink to $[\bar c_{\min},\underline c_{\max}]$, regardless of the initial welfare assignment. If the implicit initial consumption lies outside of that set, consumption is bound to converge to it, again because of the monotonicity of consumption when $c\leq\bar c_{\min}$ or $c\geq\underline c_{\max}$. And as soon as there is a binding participation constraint with an associated consumption level that falls inside of the interval $[\bar c_{\min},\underline c_{\max}]$, the updating rules in (22.4.3) will never take us outside of this interval again. Thereafter, the only observed consumption levels belong to the ergodic set

$$\left\{[\bar c_{\min},\underline c_{\max}]\bigcap\{\underline c_j,\bar c_j\}_{j=1}^S\right\}, \tag{22.6.4}$$

with a unique asymptotic distribution. Within this invariant set, the participation constraints of both agents occasionally bind, reflecting imperfections in risk sharing.

If autarky is the only sustainable allocation, then each consumption interval is degenerate with $\underline c_j=\bar c_j=\bar y_j$ for all $j\in\mathbf S$, as discussed in section 22.4.4. Hence, the ergodic consumption set in (22.6.4) is then trivially equal to the set of endowment levels, $\{\bar y_j\}_{j=1}^S$.

### 22.7. Alternative recursive formulation

Kocherlakota (1996b) used an alternative recursive formulation of the contract design problem, one that more closely resembles our treatment of the moneylender villager economy of section 21.3. After replacing the argument in the function of (22.2.2a) by the expected utility of the type 1 agent, Kocherlakota writes the Bellman equation as

$$P(v)=\max_{\{c_s,w_s\}_{s=1}^S}\sum_{s=1}^S\Pi_s\{u(1-c_s)+\beta P(w_s)\} \tag{22.7.1a}$$

subject to

$$\sum_{s=1}^S\Pi_s[u(c_s)+\beta w_s]\geq v, \tag{22.7.1b}$$

$$u(c_s)+\beta w_s\geq u(\bar y_s)+\beta v_{\mathrm{aut}},\qquad s=1,\ldots,S; \tag{22.7.1c}$$

$$u(1-c_s)+\beta P(w_s)\geq u(1-\bar y_s)+\beta v_{\mathrm{aut}},\ s=1,\ldots,S; \tag{22.7.1d}$$

$$c_s\in[0,1], \tag{22.7.1e}$$

$$w_s\in[v_{\mathrm{aut}},v_{\max}]. \tag{22.7.1f}$$

Here the planner comes into a period with a state variable $v$ that is a promised expected utility to the type 1 agent. Before observing the current endowment realization, the planner chooses a consumption level $c_s$ and a continuation value $w_s$ for each possible realization of the current endowment. This state-contingent portfolio $\{c_s,w_s\}_{s=1}^S$ must deliver at least the promised value $v$ to the type 1 agent, as stated in (22.7.1b), and must also be consistent with the agents’ participation constraints in (22.7.1c) and (22.7.1d).

Notice the difference in timing with our presentation, which we have based on Thomas and Worrall’s (1988) analysis. Kocherlakota’s planner leaves the current period with only one continuation value $w_s$ and postpones the question of how to deliver that promised value across future states until the beginning of next period but $before$ observing next period’s endowment. In contrast, in our setting, in the current period the planner chooses a state-contingent set of continuation values for the next period, $\{\chi_j\}_{j=1}^S$, where $\chi_j$ is the number of utils that the type 1 agent’s expected utility should exceed her autarky level in the next period if that period’s endowment is $\bar y_j$. We can evidently express Kocherlakota’s one state variable in terms of our state vector,

$$w_s=\sum_{j=1}^S\Pi_j[\chi_j+u(\bar y_j)+\beta v_{\mathrm{aut}}]=v_{\mathrm{aut}}+\sum_{j=1}^S\Pi_j\chi_j,$$

where $v_{\mathrm{aut}}$ is the $ex$ $ante$ welfare level in autarky as given by (21.3.2). Similarly, Kocherlakota’s upper bound on permissible values of next period’s continuation value in (22.7.1f) is related to our upper bounds $\{\bar x_j\}_{j=1}^S$,

$$v_{\max}=v_{\mathrm{aut}}+\sum_{j=1}^S\Pi_j\bar x_j=v_{\mathrm{aut}}+\triangle_{\max}.$$

### 22.8. Pareto frontier revisited

Given our earlier characterization of the optimal solution, we can map Kocherlakota’s promised value $v$ into an implicit promised consumption level $c_\triangle\in[\underline c_1,\bar c_S]=[\bar y_1,\bar y_S]$. Let that mapping be encoded in the function $v(c_\triangle)$. Hence, given a promised a value $v(c_\triangle)$, the optimal consumption dynamics in section 22.4.1 instruct us to set Kocherlakota’s choice variables, $\{c_s,w_s\}_{s=1}^S$, as follows:

$$c_s=c_\triangle+\max\{0,\underline c_s-c_\triangle\}-\max\{0,c_\triangle-\bar c_s\}, \tag{22.8.1a}$$

$$w_s=v(c_s). \tag{22.8.1b}$$

For a given value of $c_\triangle$, we define the following three sets that partition the set $\mathbf S$ of endowment realizations:

$$\mathbf S^o(c_\triangle)\equiv\{j\in\mathbf S:\ c_\triangle\in(\underline c_j,\bar c_j)\}, \tag{22.8.2a}$$

$$\mathbf S^-(c_\triangle)\equiv\{j\in\mathbf S:\ c_\triangle\geq\bar c_j\}, \tag{22.8.2b}$$

$$\mathbf S^+(c_\triangle)\equiv\{j\in\mathbf S:\ c_\triangle\leq\underline c_j\}. \tag{22.8.2c}$$

According to our characterization of consumption intervals in (22.4.4), these three sets are mutually exclusive and their union is equal to $\mathbf S$. $\mathbf S^o(c_\triangle)$ is the set of states, i.e., endowment realizations, for which the optimal consumption level is $c_s=c_\triangle$. But if the endowment realization falls outside of $\mathbf S^o(c_\triangle)$, the optimal consumption $c_s$ is determined by either the upper or lower bound of the consumption interval associated with that endowment realization. In particular, for $s\in\mathbf S^-(c_\triangle)$, consumption should drop to the upper bound of the consumption interval, $c_s=\bar c_s$; and for $s\in\mathbf S^+(c_\triangle)$, consumption should increase to the lower bound of the consumption interval, $c_s=\underline c_s$.

The continuation value $v(c_\triangle)$ can then be expressed as

$$v(c_\triangle)=\sum_{s\in\mathbf S^o(c_\triangle)}\Pi_s[u(c_\triangle)+\beta v(c_\triangle)]+\sum_{s\in\mathbf S^-(c_\triangle)}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s\in\mathbf S^+(c_\triangle)}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)] \tag{22.8.3}$$

which can be rewritten as

$$v(c_\triangle)=\left(1-\beta\sum_{s\in\mathbf S^o(c_\triangle)}\Pi_s\right)^{-1}\left\{u(c_\triangle)\sum_{s\in\mathbf S^o(c_\triangle)}\Pi_s+\sum_{s\in\mathbf S^-(c_\triangle)}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s\in\mathbf S^+(c_\triangle)}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]\right\}. \tag{22.8.4}$$

Similarly, the promised value to the type 2 household can be expressed as

$$P(v(c_\triangle))=\left(1-\beta\sum_{s\in\mathbf S^o(c_\triangle)}\Pi_s\right)^{-1}\left\{u(1-c_\triangle)\sum_{s\in\mathbf S^o(c_\triangle)}\Pi_s+\sum_{s\in\mathbf S^-(c_\triangle)}\Pi_s[u(1-\bar c_s)+\beta P(v(\bar c_s))]+\sum_{s\in\mathbf S^+(c_\triangle)}\Pi_s[u(1-\underline c_s)+\beta P(v(\underline c_s))]\right\}. \tag{22.8.5}$$

#### 22.8.1. Values are continuous in implicit consumption

Both $v(c_\triangle)$ and $P(v(c_\triangle))$ are continuous in the implicit consumption level $c_\triangle$. From (22.8.4) and (22.8.5) this is trivially true when variations in $c_\triangle$ do not change the partition of states given by the sets $\mathbf S^o(\cdot)$, $\mathbf S^-(\cdot)$ and $\mathbf S^+(\cdot)$. It can also be shown to be true when variations in $c_\triangle$ do involve changes in the partition of states. As an illustration, let us compute the limiting values of $v(c_\triangle)$ when $c_\triangle$ approaches $\bar c_k$ from below and from above, respectively, where we recall that $\bar c_k$ is the upper bound of the consumption interval associated with endowment $\bar y_k$.

We can choose a sufficiently small $\epsilon>0$ such that

$$\{\underline c_s,\bar c_s\}_{s=1}^S\bigcap[\bar c_k-\epsilon,\bar c_k+\epsilon]=\bar c_k.$$

In particular, the findings in (22.4.4) ensure that we can choose a sufficiently small $\epsilon$ so that this intersection contains no upper bounds on consumption intervals other than $\bar c_k$. Similarly, $\epsilon$ can be chosen sufficiently small that the intersection does not contain any lower bound on consumption intervals unless there exists a consumption interval with a lower bound that is exactly equal to $\bar c_k$, i.e., if for some $j\geq 1$, $\underline c_{k+j}=\bar c_k$. We will have to keep this possibility in mind as we proceed in our characterization of the sets $\mathbf S^o(\cdot)$, $\mathbf S^-(\cdot)$ and $\mathbf S^+(\cdot)$.

All three sets are constant for an implicit consumption $c_\triangle\in[\bar c_k-\epsilon,\bar c_k)$ with $\max\{\mathbf S^-(c_\triangle)\}=k-1$. For an implicit consumption $c_\triangle\in[\bar c_k,\bar c_k+\epsilon]$, the set $\mathbf S^-(c_\triangle)$ is constant with $\max\{\mathbf S^-(c_\triangle)\}=k$, while the configuration of the other two sets depends on which one of the following two possible cases applies.

$Case$ $a$: $\bar c_k\neq\underline c_s$ for all $s\in\mathbf S$. Here it follows that the set $\mathbf S^+(c_\triangle)$ is constant for any implicit consumption $c_\triangle\in[\bar c_k-\epsilon,\bar c_k+\epsilon]$. Using (22.8.3), the limiting values of $v(c_\triangle)$ when $c_\triangle$ approaches $\bar c_k$ from below and from above, respectively, are then equal to

$$\lim_{c_\triangle\uparrow\bar c_k}v(c_\triangle)=\sum_{s\in\mathbf S^o(\bar c_k-\epsilon)}\Pi_s[u(\bar c_k)+\beta v(\bar c_k)]+\sum_{s=1}^{k-1}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s\in\mathbf S^+(\bar c_k-\epsilon)}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]$$

$$=\sum_{s\in\mathbf S^o(\bar c_k+\epsilon)}\Pi_s[u(\bar c_k)+\beta v(\bar c_k)]+\sum_{s=1}^{k}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s\in\mathbf S^+(\bar c_k+\epsilon)}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]=\lim_{c_\triangle\downarrow\bar c_k}v(c_\triangle). \tag{22.8.6}$$

$Case$ $b$: $\bar c_k=\underline c_{k+j}$ for some $j\geq 1$. Here it follows that the set $\mathbf S^+(c_\triangle)$ is constant with $\min\{\mathbf S^+(c_\triangle)\}=k+j$ for any implicit consumption $c_\triangle\in[\bar c_k-\epsilon,\bar c_k]$; and $\mathbf S^+(c_\triangle)$ is constant with $\min\{\mathbf S^+(c_\triangle)\}=k+j+1$ for any implicit consumption $c_\triangle\in(\bar c_k,\bar c_k+\epsilon]$. Using (22.8.3) and invoking the fact that $\underline c_{k+j}=\bar c_k$, the limiting values of $v(c_\triangle)$ when $c_\triangle$ approaches $\bar c_k$ from below and from above, respectively, are then equal to

$$\lim_{c_\triangle\uparrow\bar c_k}v(c_\triangle)=\sum_{s=k}^{k+j-1}\Pi_s[u(\bar c_k)+\beta v(\bar c_k)]+\sum_{s=1}^{k-1}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s=k+j}^{S}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]$$

$$=\sum_{s=k+1}^{k+j}\Pi_s[u(\bar c_k)+\beta v(\bar c_k)]+\sum_{s=1}^{k}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s=k+j+1}^{S}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]=\lim_{c_\triangle\downarrow\bar c_k}v(c_\triangle). \tag{22.8.7}$$

We have shown that $v(c_\triangle)$ is continuous at the upper bound of any consumption interval even though the partition of states changes at such a point. Similarly, we can show that $v(c_\triangle)$ is continuous at the lower bound of any consumption interval. And in the same manner, we can also establish that $P(v(c_\triangle))$ is continuous in the implicit consumption $c_\triangle$.

#### 22.8.2. Differentiability of the Pareto frontier

Consider an implicit consumption level $c_\triangle\in[\bar y_1,\bar y_S]$ that falls strictly inside at least one consumption interval. We can then use expressions (22.8.4) and (22.8.5) to compute the derivative of the Pareto frontier at $v(c_\triangle)$ by differentiating with respect to $c_\triangle$:

$$P'(v(c_\triangle))=\frac{dP(v(c_\triangle))/dc_\triangle}{dv(c_\triangle)/dc_\triangle}=-\frac{u'(1-c_\triangle)}{u'(c_\triangle)}. \tag{22.8.8}$$

It can be verified that (22.8.8) is the derivative of the Pareto frontier so long as the set $\mathbf S^o(c_\triangle)$ remains nonempty. That is, changes in the set $\mathbf S^o(c_\triangle)$ induced by varying $c_\triangle$ do not affect the expression for the derivative in (22.8.8). This follows from the fact that the derivatives are the same to the left and to the right of an implicit consumption level where the set $\mathbf S^o(c_\triangle)$ changes, and the fact that $v(c_\triangle)$ and $P(v(c_\triangle))$ are continuous in the implicit consumption level, as shown in section 22.8.1. It can also be verified that the derivative in (22.8.8) exists in the knife-edged case that occurs when $\mathbf S^o(c_\triangle)$ becomes empty at a single point because two adjacent consumption intervals share only one point, i.e., when $\bar c_k=\underline c_{k+1}$, which implies that $\mathbf S^o(\bar c_k)=\mathbf S^o(\underline c_{k+1})=\emptyset$.

The Pareto frontier becomes nondifferentiable when two adjacent consumption intervals are disjoint. Consider such a situation where an implicit consumption level $c_\triangle\in[\bar y_1,\bar y_S]$ does not fall inside any consumption interval, which implies that the set $\mathbf S^o(c_\triangle)$ is empty. Let $\bar y_k$ and $\bar y_{k+1}$ be the endowment realizations associated with the consumption interval to the left and to the right of $c_\triangle$, respectively. That is,

$$\bar c_k<c_\triangle<\underline c_{k+1}.$$

According to (22.8.3), the continuation value for any implicit consumption level $c\in[\bar c_k,\underline c_{k+1}]$ is then constant and equal to

$$\hat v=\sum_{s\in\mathbf S^-(c_\triangle)}\Pi_s[u(\bar c_s)+\beta v(\bar c_s)]+\sum_{s\in\mathbf S^+(c_\triangle)}\Pi_s[u(\underline c_s)+\beta v(\underline c_s)]. \tag{22.8.9}$$

By using expression (22.8.8), we can compute the derivative of the Pareto frontier on the left side and the right side of $\hat v$,

$$\lim_{v\uparrow\hat v}P'(v)=\lim_{c\uparrow\bar c_k}\frac{dP(v(c))/dc}{dv(c)/dc}=-\frac{u'(1-\bar c_k)}{u'(\bar c_k)},$$

$$\lim_{v\downarrow\hat v}P'(v)=\lim_{c\downarrow\underline c_{k+1}}\frac{dP(v(c))/dc}{dv(c)/dc}=-\frac{u'(1-\underline c_{k+1})}{u'(\underline c_{k+1})}.$$

Since $\bar c_k<\underline c_{k+1}$, it follows that

$$\lim_{v\uparrow\hat v}P'(v)>\lim_{v\downarrow\hat v}P'(v)$$

and hence, the Pareto frontier is not differentiable at $\hat v$.[8]

> **[Note 8]**　Kocherlakota (1996b) prematurely assumed that Thomas and Worrall’s (1988) demonstration of the differentiability of the Pareto frontier $Q_s(\cdot)$ would imply that his conceptually different frontier $P(\cdot)$ would be differentiable. Koeppl (2003) uses the approach of Benveniste and Scheinkman (1979) to establish a sufficient condition for differentiability of the Pareto frontier $P(v)$. For a given value of $v$, the sufficient condition is that there exists at least one realization of the endowment such that the participation constraints are not binding for any household in that state, i.e., our set $\mathbf S^o(c_\triangle)$ should be nonempty for the implicit consumption level $c_\triangle$ associated with that particular value of $v$. That condition is sufficient but not necessary, since we have seen above that $P(v)$ is also differentiable at a knife-edged case with $c_\triangle=\bar c_k=\underline c_{k+1}$, even though the set $\mathbf S^o(c_\triangle)$ would then be empty.

### 22.9. Continuation values à la Kocherlakota

#### 22.9.1. Asymptotic distribution is nondegenerate for imperfect risk sharing (except when S = 2)

Here we assume that there exist sustainable allocations other than autarky but that first-best outcomes are not attainable, i.e., there exist sustainable allocations with imperfect risk sharing. Kocherlakota (1996b, Proposition 4.2) states that the continuation values will then converge to a unique nondegenerate distribution. Here we will verify that the claim of a nondegenerate asymptotic distribution is correct except for when there are only two states ($S=2$).

The assumption that the distribution of $y_t$ is identical to that of $1-y_t$ means that

$$\Pi_j=\Pi_{S+1-j}, \tag{22.9.1a}$$

$$\bar y_j=1-\bar y_{S+1-j}, \tag{22.9.1b}$$

for all $j\in\mathbf S$. The symmetric environment bestows symmetry on the consumption intervals of section 22.4

$$\bar c_j=1-\underline c_{S+1-j}, \tag{22.9.1c}$$

for all $j\in\mathbf S$, and symmetry on the continuation values of the type 1 and type 2 household

$$v(c_\triangle)=P(v(1-c_\triangle)). \tag{22.9.1d}$$

As discussed in section 22.6.1, the condition for the nonexistence of first-best sustainable allocations is that $\bar c_{\min}<\underline c_{\max}$, which by (22.6.1) is the same as

$$\bar c_1<\underline c_S\quad\Longrightarrow\quad \underline c_S>0.5 \tag{22.9.2}$$

where the implication follows from using $\bar c_1=1-\underline c_S$ as given by (22.9.1c). It is quite intuitive that the consumption interval $[\underline c_S,\bar c_S]$ associated with the highest endowment realization $\bar y_S$ cannot contain the average value of the stochastic endowment, $\sum_{i=1}^S\Pi_i\bar y_i=0.5$. Otherwise, there would certainly exist first-best sustainable allocations, a contradiction.

To prove the existence of a nondegenerate asymptotic distribution of continuation values, it is sufficient to show that the continuation value of an agent experiencing the highest endowment, say, the type 1 household, exceeds the continuation value of the other agent who is then experiencing the lowest endowment, say, the type 2 household. Given her current realization of the highest endowment $\bar y_S$, the type 1 household is awarded the highest consumption level $\underline c_S(=\underline c_{\max})$ in the ergodic consumption set of (22.6.4). Conditional on next period’s endowment realization $\bar y_i$, the type 1 household’s consumption $\hat c_i$ in the next period is determined by (22.8.1a), where $c_\triangle=\underline c_S$. From (22.4.4) we know that $\underline c_S\geq\underline c_i$ for all $i\in\mathbf S$, so next period’s consumption of the type 1 household as determined by (22.8.1a) can be written as

$$\hat c_i=\min\{\bar c_i,\underline c_S\}. \tag{22.9.3}$$

Given the vector $\{\hat c_i\}_{i=1}^S$ for next period’s consumption, we can use (22.8.3) to compute the type 1 household’s outgoing continuation value in the current period,

$$v(\underline c_S)=\sum_{i=1}^S\Pi_i[u(\hat c_i)+\beta v(\hat c_i)].$$

Next, we are interested in computing the difference between the continuation values of the type 1 and the type 2 households,

$$v(\underline c_S)-P(v(\underline c_S)))=\sum_{i=1}^S\Pi_i[u(\hat c_i)+\beta v(\hat c_i)-u(1-\hat c_i)-\beta P(v(\hat c_i))]$$

$$=\sum_{i=1}^S\Pi_i[u(\hat c_i)+\beta v(\hat c_i)-u(1-\hat c_{S+1-i})-\beta P(v(\hat c_{S+1-i}))]$$

$$=\sum_{i=1}^S\Pi_i[u(\hat c_i)+\beta v(\hat c_i)-u(1-\hat c_{S+1-i})-\beta v(1-\hat c_{S+1-i})], \tag{22.9.4}$$

where the second equality emerges from the symmetric probabilities in (22.9.1a), and the third equality follows from (22.9.1d). To establish that the difference in (22.9.4) is strictly positive, it is sufficient to show that

$$\hat c_i\geq 1-\hat c_{S+1-i},$$

or, by using (22.9.3),

$$\min\{\bar c_i,\underline c_S\}\geq 1-\min\{\bar c_{S+1-i},\underline c_S\} \tag{22.9.5}$$

for all $i\in\mathbf S$, and at least one of them holds with strict inequality. The proof proceeds by considering four possible cases for each $i\in\mathbf S$.

$Case$ $a$: $\bar c_i\leq\underline c_S$ and $\bar c_{S+1-i}\leq\underline c_S$. According to (22.9.1c) $\bar c_{S+1-i}=1-\underline c_i$, so inequality (22.9.5) can then be written as

$$\bar c_i\geq 1-\bar c_{S+1-i}=\underline c_i\ \text{which is true since}\ \bar c_i>\underline c_i\ \text{for all}\ i\in\mathbf S,$$

as established in section 22.4.4.

$Case$ $b$: $\bar c_i\leq\underline c_S$ and $\bar c_{S+1-i}>\underline c_S$. According to (22.9.1c) $\bar c_i=1-\underline c_{S+1-i}$, so inequality (22.9.5) can then be written as

$$\bar c_i=1-\underline c_{S+1-i}\geq 1-\underline c_S\ \text{which is true since}\ \underline c_{S+1-i}<\underline c_S\ \text{for all}\ i\neq 1,$$

as established in section 22.4.2.

$Case$ $c$: $\bar c_i>\underline c_S$ and $\bar c_{S+1-i}\leq\underline c_S$. According to (22.9.1c) $\bar c_{S+1-i}=1-\underline c_i$, so inequality (22.9.5) can then be written as

$$\underline c_S\geq 1-\bar c_{S+1-i}=\underline c_i\ \text{which is true since}\ \underline c_S>\underline c_i\ \text{for all}\ i\neq S,$$

as established in section 22.4.2.

$Case$ $d$: $\bar c_i>\underline c_S$ and $\bar c_{S+1-i}>\underline c_S$. The inequality (22.9.5) can then be written as

$$\underline c_S\geq 1-\underline c_S\ \text{which is true since}\ \underline c_S>0.5$$

as established in (22.9.2).

We can conclude that the inequality (22.9.5) holds with $strict$ inequality with only two exceptions: (1) when $i=1$ and case b applies; and (2) when $i=S$ and case c applies. It follows that the difference in (22.9.4) is definitely strictly positive if there are more than two states, and hence the asymptotic distribution of continuation values is nondegenerate. But what about when there are only two states ($S=2$)? Since $\bar c_1<\underline c_S$ by (22.9.2) and $\bar c_S>\underline c_S$, it follows that case b applies when $i=1$ and case c applies when $i=2=S$. Therefore, the difference in (22.9.4) is zero, and thus the continuation value of an agent experiencing the highest endowment is equal to that of the other agent who is then experiencing the lowest endowment. Since there are no other continuation values in an economy with only two possible endowment realizations, it follows that the asymptotic distribution of continuation values is degenerate when there are only two states ($S=2$).

A two-state example in section 22.10 illustrates our findings. The intuition for the degenerate asymptotic distribution of continuation values is straightforward. On the one hand, the planner would like to vary continuation values and thereby avoid large changes in current consumption that would otherwise be needed to satisfy binding participation constraints. But, on the other hand, different continuation values presuppose that there exist “intermediate” states in which a higher continuation value can be awarded. In our two-state example, the participation constraint of either one or the other type of agent always binds, and the asymptotic distribution is degenerate with only one continuation value.

#### 22.9.2. Continuation values do not always respond to binding participation constraints

Evidently, continuation values will eventually not respond to binding participation constraints in a two-state economy, since we have just shown that the asymptotic distribution is degenerate with only one continuation value. But the outcome that continuation values might not respond to binding participation constraints occurs even with more states when endowments are i.i.d. In fact, it is present whenever the consumption intervals of two adjacent endowment realizations, $\bar y_k$ and $\bar y_{k+1}$, do not overlap, i.e., when $\bar c_k<\underline c_{k+1}$. Here is how the argument goes.

Since $\bar c_k<\underline c_{k+1}$ it follows from (22.6.4) that both $\bar c_k$ and $\underline c_{k+1}$ belong to the ergodic set of consumption. Moreover, (22.4.4) implies that $\mathbf S^o(\bar c_k)=\mathbf S^o(\underline c_{k+1})=\emptyset$, where $\mathbf S^o(\cdot)$ is defined in (22.8.2a). Using expression (22.8.3), we can compute a common continuation value $v(\bar c_k)=v(\underline c_{k+1})=\hat v$, where $\hat v$ is given by (22.8.9) when that expression is evaluated for any $c_\triangle\in[\bar c_k,\underline c_{k+1}]$. Given this identical continuation value, it follows that there are situations where households’ continuation values will not respond to binding participation constraints.
