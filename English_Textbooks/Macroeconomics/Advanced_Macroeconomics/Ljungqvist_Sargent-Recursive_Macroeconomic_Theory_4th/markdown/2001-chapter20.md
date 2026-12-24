---
title: "Chapter 20 Two Ramsey Problems Revisited"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "896-909"
printed_pages: "857-870"
transcribed: "2026-12-24"
---

## Chapter 20 Two Ramsey Problems Revisited

### 20.1. Introduction

This chapter formulates Ramsey problems recursively for the Lucas and Stokey (1983) economy with complete markets studied in section 16.12 of chapter 16 and the Aiyagari, Marcet, Sargent, and Seppälä (2002) (AMSS) economy with only a risk-free bond being traded studied in section 16.15. As in chapter 19, to apply dynamic programming we define state vectors artfully. A key state variable will be a forward-looking variable that summarizes optimal responses of private agents to a Ramsey plan.

Recursive formulations can deepen understandings. We describe a sense in which the dimension of the state is lower in the Lucas Stokey model than in the AMSS model. Accompanying that difference in dimension are different dynamics of government debt.

### 20.2. The Lucas-Stokey economy

We begin with the Lucas-Stokey (1983) economy. Throughout this chapter we assume that $s$ is governed by a finite state Markov chain with states $s\in\{1,\ldots,S\}=\mathcal S$, initial distribution $\pi_0(s_0)$, and transition matrix $\Pi$, where $\Pi(s'|s)=\mathrm{Prob}(s_{t+1}=s'|s_t=s)$. Government purchases $g(s)$ are an exact time-invariant function of $s$. The representative household's preferences are ordered by

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)u[c_t(s^t),\ell_t(s^t)], \tag{20.2.1}$$

where $\pi_t(s^t)$ is a joint density over $s^t$ induced by $\pi_0,\Pi$. Feasibility requires $n_t(s^t)+\ell_t(s^t)=1$ and

$$c_t(s^t)+g_t(s_t)=n_t(s^t). \tag{20.2.2}$$

The government faces a sequence of budget constraints whose time $t\geq 0$ component is

$$g_t(s_t)=\tau_t^n(s^t)n_t(s^t)+\sum_{s_{t+1}}p_{t+1}(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)-b_t(s_t|s^{t-1}), \tag{20.2.3}$$

where the technology pins down the pre-tax wage rate to unity, $p_{t+1}(s_{t+1}|s^t)$ is the competitive equilibrium price of one-period Arrow state-contingent securities, and $b_t(s_t|s^{t-1})$ is government debt falling due at time $t$, history $s^t$. The representative household confronts a sequence of budget constraints whose time $t\geq 0$ component is

$$c_t(s^t)+\sum_{s_{t+1}}p_{t+1}(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)=[1-\tau_t^n(s^t)]n_t(s^t)+b_t(s_t|s^{t-1}). \tag{20.2.4}$$

First-order conditions for the household's problem imply

$$1-\tau_t^n(s^t)=\frac{u_\ell(s^t)}{u_c(s^t)} \tag{20.2.5}$$

$$p_{t+1}(s_{t+1}|s^t)=\beta\Pi(s_{t+1}|s_t)\frac{u_c(s^{t+1})}{u_c(s^t)}. \tag{20.2.6}$$

The single implementability condition constraining the Ramsey planner's choice of an allocation, equation (16.12.2), is

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)[u_c(s^t)c_t(s^t)-u_\ell(s^t)n_t(s^t)]-u_c(s^0)b_0=0. \tag{20.2.7}$$

#### 20.2.1. Finding the state is an art

Define the level of government debt scaled by the marginal utility of consumption today as

$$x_t(s^t)\equiv u_c(s^t)b_t(s_t|s^{t-1}).$$

Substituting from (20.2.5), (20.2.6), and the feasibility condition (20.2.2) into (20.2.4) gives

$$x_t(s^t)=u_c(s^t)[n_t(s^t)-g_t(s_t)]-u_\ell(s^t)n_t(s^t)+\beta\sum_{s_{t+1}\in\mathcal S}\Pi(s_{t+1}|s_t)x_{t+1}(s^{t+1}). \tag{20.2.8}$$

As noted in chapter 16, equation (20.2.8) shares the structure of a simple asset pricing equation with $x_t$ being analogous to the price of an asset at time $t$ that appears to be a purely “forward-looking” variable. But using a logic encountered in chapter 19, we shall use $x_t$ as a state variable that at dates $t\geq 1$ confronts what we shall call a continuation Ramsey planner.

We can think of $x_t$ as indexing a competitive equilibrium with distorting taxes. Equation (20.2.8) shows implicitly how $x_t$ depends on future government policy, via marginal utilities $u_c$ and $u_\ell$ linked to government policies through the household's first-order necessary conditions (20.2.5) and (20.2.6). Roberto Chang (1998) extensively used a counterpart of $x_t$ to index competitive equilibria in this way in a model that we discuss in chapter 25.

#### 20.2.2. Intertemporal delegation

To express a Ramsey plan recursively, we imagine that a time 0 Ramsey planner is followed by a sequence of continuation Ramsey planners at times $t=1,2,\ldots$. A “continuation Ramsey planner” has a different objective function and faces different constraints than a Ramsey planner. A key step in representing a Ramsey plan recursively is to regard the marginal utility scaled government debts $x_t(s^t)=u_c(s^t)b_t(s_t|s^{t-1})$ as predetermined quantities that continuation Ramsey planners at times $t\geq 1$ are obligated to attain. A time $t\geq 1$ continuation Ramsey planner delivers $x_t$ by choosing a suitable $n_t$ and a list of $s_{t+1}$-contingent continuation quantities $x_{t+1}$ to impose on a time $t+1$ continuation Ramsey planner. A time $t\geq 1$ continuation Ramsey planner faces $x_t,s_t$ as state variables. A time 0 Ramsey planner faces $b_0$, not $x_0$, as a state variable. The time 0 Ramsey planner hands $x_1$ as a function of $s_1$ to a time 1 continuation Ramsey planner. These assignments of authorities and responsibilities across time express continuation Ramsey planners' obligations to implement their parts of a Ramsey plan that in chapter 16 we designed once-and-for-all at time 0.

#### 20.2.3. Bellman equations

Thus, as in chapter 19, we can frame the Ramsey problem posed by Lucas and Stokey in terms of two triples, each of which consists of a Bellman equation, a set of state variables, and a set of choice variables. One triple characterizes the decisions of the Ramsey planner at $t=0$, while the other describes the decisions faced by each of a sequence of continuation Ramsey planners at dates $t\geq 1$. Thus, as in chapter 19, we characterize the Ramsey problem recursively in terms of two subproblems.

#### 20.2.4. Subproblem 1: Continuation Ramsey problem

After $s_t$ has been realized at time $t\geq 1$, the state variables confronting the time $t$ continuation Ramsey planner are $(x_t,s_t)$. Let $V(x,s)$ be the value of a continuation Ramsey plan at $x_t=x,s_t=s$ for $t\geq 1$. The Bellman equation for a time $t\geq 1$ continuation Ramsey planner is

$$V(x,s)=\max_{n,\{x'(s')\}}\left\{u(n-g(s),1-n)+\beta\sum_{s'\in\mathcal S}\Pi(s'|s)V(x'(s'),s')\right\} \tag{20.2.9}$$

where maximization over $n$ and the $S$ elements of $x'(s')$ is subject to the single implementability condition

$$x=u_c[n-g(s)]-u_\ell n+\beta\sum_{s'\in\mathcal S}\Pi(s'|s)x'(s') \tag{20.2.10}$$

coming from constraint (16.12.11). Here $u_c$ and $u_\ell$ are today's marginal utilities.[1] For each given value of $x,s$, the continuation Ramsey planner chooses $n$ and one $x'(s')$ for each $s'\in\mathcal S$. Associated with a value function $V(x,s)$ that solves Bellman equation (20.2.9) are $S+1$ time-invariant policy functions

$$n_t=f(x_t,s_t),\quad t\geq 1$$

$$x_{t+1}(s_{t+1})=h(s_{t+1};x_t,s_t),\quad s_{t+1}\in\mathcal S,\ t\geq 1. \tag{20.2.11}$$

#### 20.2.5. Subproblem 2: Ramsey problem

Let $W(b,s)$ be the value of a Ramsey plan at time 0 at $b_0=b$ and $s_0=s$. Let $x'(s_1)$ be the value of $x$ next period when next period's value of $s$ is $s_1$. The Bellman equation for the time 0 Ramsey planner is

$$W(b_0,s_0)=\max_{n_0,\{x'(s_1)\}}u(n_0-g_0,1-n_0)+\beta\sum_{s_1\in\mathcal S}\Pi(s_1|s_0)V(x'(s_1),s_1) \tag{20.2.12}$$

where maximization over $n_0$ and the $S$ elements of $x'(s_1)$ is subject to the time 0 implementability condition

$$u_cb_0=u_c[n_0-g_0]-u_\ell n_0+\beta\sum_{s_1\in\mathcal S}\Pi(s_1|s_0)x'(s_1) \tag{20.2.13}$$

coming from constraint (16.12.11) at time 0. Associated with a value function $W(b_0,s_0)$ that solves Bellman equation (20.2.12) are $S+1$ time 0 policy functions

$$n_0=f_0(b_0,s_0)$$

$$x_1(s_1)=h_0(s_1;b_0,s_0). \tag{20.2.14}$$

Notice the appearance of state variables $(b_0,s_0)$ in the time 0 policy functions (20.2.14) for a Ramsey planner versus $(x_t,s_t)$ in the policy functions (20.2.11) for time $t\geq 1$ continuation Ramsey planners. As we shall discuss below, the presence of these distinct state variables is the device that allows us to represent and compute a Ramsey plan recursively despite its time inconsistency.[2]

#### 20.2.6. First-order conditions

**Remark:** The value function $V(x_t,s_t)$ of the time $t$ continuation Ramsey planner equals $E_t\sum_{\tau=t}^{\infty}\beta^{\tau-t}u(c_t,\ell_t)$, where consumption and leisure processes are evaluated along the original time 0 Ramsey plan.

Attach a Lagrange multiplier $\Phi_1$ to constraint (20.2.10) and a Lagrange multiplier $\Phi_0$ to constraint (20.2.13). Working backwards, the first-order conditions for the time $t\geq 1$ constrained maximization problem on the right side of the continuation Ramsey planner's Bellman equation (20.2.9) are

$$\beta\Pi(s'|s)V_x(x'(s'),s')-\beta\Pi(s'|s)\Phi_1=0 \tag{20.2.15}$$

for $x'(s'),s'\in\mathcal S$, and

$$(1+\Phi_1)(u_c-u_\ell)+\Phi_1[n(u_{\ell\ell}-u_{\ell c})+(n-g(s))(u_{cc}-u_{c\ell})]=0 \tag{20.2.16}$$

for $n$. Given $\Phi_1$, equation (20.2.16) is one equation to be solved for $n$ as a function of $s$ (or of $g(s)$). Equation (20.2.15) implies $V_x(x'(s'),s')=\Phi_1$, while an envelope condition is $V_x(x,s)=\Phi_1$, so it follows that

$$V_x(x'(s'),s')=V_x(x,s)=\Phi_1. \tag{20.2.17}$$

For the time 0 problem on the right side of the Ramsey planner's Bellman equation (20.2.12), the first-order conditions are

$$V_x(x'(s_1),s_1)=\Phi_0 \tag{20.2.18}$$

for $x'(s_1),s_1\in\mathcal S$, and

$$(1+\Phi_0)(u_c-u_\ell)+\Phi_0[n_0(u_{\ell\ell}-u_{\ell c})+(n_0-g(s_0))(u_{cc}-u_{c\ell})]-\Phi_0(u_{cc}-u_{c\ell})b_0=0. \tag{20.2.19}$$

Compare first-order conditions (20.2.16) for $t\geq 1$ and (20.2.19) for $t=0$. An additional term is present in (20.2.19) except in the three special cases in which (a) $b_0=0$, or (b) $u_{cc}=u_{c\ell}=0$, i.e., preferences are quasi-linear in consumption, or (c) initial government assets are sufficiently large to finance all government purchases with interest earned from those assets, so that $\Phi_0=0$.

Except in these special cases, the allocation and the labor tax rate as functions of $s_t$ differ between dates $t=0$ and subsequent dates $t\geq 1$. The presence of the extra term $\Phi_0[u_{cc}(s_0)-u_{c\ell}(s_0)]b_0$ in the first-order condition at time 0 expresses the incentive for the Ramsey planner to manipulate Arrow-Debreu prices in order to affect $u_c(s_0)b_0=x_0$.

Thankfully, the first order conditions here agree with first-order conditions (16.12.3) derived when we formulated a Ramsey plan in the space of sequences in section 16.12 of chapter 16.

#### 20.2.7. State variable degeneracy

Equations (20.2.17) and (20.2.18) imply that

$$\Phi_0=\Phi_1$$

and that

$$V_x(x_t,s_t)=\Phi_0 \tag{20.2.20}$$

for all $t\geq 1$. When $V$ is concave in $x$, equation (20.2.20) implies “state-variable degeneracy” along a Ramsey plan in the sense that for $t\geq 1$, $x_t$ will be a time-invariant function of $s_t$. Given $\Phi_0$, this function mapping $s_t$ into $x_t$ can be expressed as a vector $\vec x$ that solves equation (16.12.14) for $n$ and $c$ as functions of $g$ that are associated with $\Phi=\Phi_0$.

#### 20.2.8. Symptom and source of time inconsistency

While the marginal utility adjusted level of government debt $x_t(s^t)$ is a key state variable for the continuation Ramsey planners at $t\geq 1$, it is not a state variable at time 0. The time 0 Ramsey planner faces $b_0$, not $x_0=u_c(s_0)b_0$, as a state variable. The discrepancy in state variables faced by the time 0 Ramsey planner and the time $t\geq 1$ continuation Ramsey planners captures the differing obligations and incentives faced by the time 0 Ramsey planner and the time $t\geq 1$ continuation Ramsey planners. While the time 0 Ramsey planner is obligated to honor government debt $b_0$ measured in time 0 consumption goods, its choice of a policy can alter the marginal utility of time 0 consumption goods. Thus, the time 0 Ramsey planner can manipulate the value of government debt as measured by $u_c(s_0)b_0$. In contrast, time $t\geq 1$ continuation Ramsey planners are obligated not to alter values of debt, as measured by $u_c(s^t)b_t(s_t|s^{t-1})$, that they inherit from an earlier Ramsey planner or continuation Ramsey planner.

When government expenditures $g_t$ are a time invariant function of a Markov state $s_t$, a Ramsey plan and associated Ramsey allocation feature marginal utilities of consumption $u_c(s^t)$ that, given $\Phi$, for $t\geq 1$ depend only on $s_t$, but that for $t=0$ depend on $b_0$ as well. This means that $u_c(s^t)$ will be a time invariant function of $s_t$ for $t\geq 1$, but except when $b_0=0$, a different function for $t=0$. This in turn means that prices of one-period Arrow securities $p_{t+1}(s_{t+1}|s_t)=p(s_{t+1}|s_t)$ will be the *same* time invariant functions of $(s_{t+1},s_t)$ for $t\geq 1$, but a different function $p_0(s_1|s_0)$ for $t=0$, except when $b_0=0$. The differences between these time 0 and time $t\geq 1$ objects reflect the workings of the Ramsey planner's incentive to manipulate Arrow security prices and, through them, the burden of initial government debt $b_0$. (For an illustration, see section 16.13.4 of chapter 16.)

### 20.3. Recursive formulation of AMSS model

We now describe a recursive version of the Aiyagari, Marcet, Sargent, and Seppälä (2002) economy that we studied in section 16.15. The AMSS economy is identical with the Lucas-Stokey (1983) economy except that instead of trading history-contingent securities or Arrow securities, the government and household are allowed to trade only a one-period risk-free bond. As we saw in section 16.15, from the point of view of the Ramsey planner, the restriction to one-period risk-free securities leaves intact the single implementability constraint on allocations in the Lucas-Stokey economy, while adding measurability constraints on functions of tails of allocations at each time and history, functions that represent the present values of government surpluses. In this section, we explore how these measurability constraints alter the Bellman equations for a time 0 Ramsey planner and for time $t\geq 1$, history $s^t$ continuation Ramsey planners.

#### 20.3.1. Recasting state variables

In the AMSS setting, the government faces a sequence of budget constraints

$$\tau_t^n(s^t)n_t(s^t)-T_t(s^t)+b_{t+1}(s^t)/R_t(s^t)=g_t(s_t)+b_t(s^{t-1}),$$

where $R_t(s^t)$ is the gross risk-free rate of interest between $t$ and $t+1$ at history $s^t$ and $T_t(s^t)$ are nonnegative transfers. In most of this chapter, we shall set transfers to zero. When $T_t(s^t)\equiv 0$, the household faces a sequence of budget constraints

$$b_t(s^{t-1})+(1-\tau_t^n(s^t))n_t(s^t)=c_t(s^t)+b_{t+1}(s^t)/R_t(s^t). \tag{20.3.1}$$

As we saw in section 16.15, the household's first-order conditions are $u_c(s^t)=\beta R_t(s^t)E_tu_c(s^{t+1})$ and $(1-\tau_t^n(s^t))u_c(s^t)=u_\ell(s^t)$. Using these to eliminate $R_t(s^t)$ and $\tau_t^n(s^t)$ from (20.3.1) gives

$$b_t(s^{t-1})+\frac{u_\ell(s^t)}{u_c(s^t)}n_t(s^t)=c_t(s^t)+\frac{\beta[E_tu_c(s^{t+1})]b_{t+1}(s^t)}{u_c(s^t)} \tag{20.3.2}$$

or

$$u_c(s^t)b_t(s^{t-1})+u_\ell(s^t)n_t(s^t)=u_c(s^t)c_t(s^t)+\beta[E_tu_c(s^{t+1})]b_{t+1}(s^t). \tag{20.3.3}$$

For the purpose of posing a recursive version of the Ramsey problem, define

$$x_t(s^t)\equiv\beta b_{t+1}(s^t)E_tu_c(s^{t+1})=u_c(s^t)\frac{b_{t+1}(s^t)}{R_t(s^t)} \tag{20.3.4}$$

and represent household budget constraint (20.3.3) at time $t$, history $s^t$ as

$$\frac{u_c(s^t)x_{t-1}(s^{t-1})}{\beta E_{t-1}u_c(s^t)}=u_c(s^t)c_t(s^t)-u_\ell(s^t)n_t(s^t)+x_t(s^t) \tag{20.3.5}$$

for $t\geq 1$.

#### 20.3.2. Measurability constraints

Write equation (20.3.2) as

$$b_t(s^{t-1})=c_t(s^t)-\frac{u_\ell(s^t)}{u_c(s^t)}n_t(s^t)+\frac{\beta[E_tu_c(s^{t+1})]b_{t+1}(s^t)}{u_c(s^t)}. \tag{20.3.6}$$

The right side of equation (20.3.6) expresses the time $t$ value of government debt in terms of a linear combination of terms whose individual components are measurable with respect to $s^t$ but whose sum has to equal $b_t(s^{t-1})$ and so be measurable with respect to $s^{t-1}$. These are the measurability constraints, described in section 16.15, that the AMSS model adds to the single implementation condition (20.2.7) imposed by the Lucas and Stokey model.[3]

#### 20.3.3. Bellman equations

Let $V(x_-,s_-)$ be the continuation value of a continuation Ramsey plan at $x_{t-1}=x_-,s_{t-1}=s_-$ for $t\geq 1$. Let $W(b,s)$ be the value of the Ramsey plan at time 0 at $b_0=b$ and $s_0=s$.

For $t\geq 1$, the value function for a continuation Ramsey planner satisfies the Bellman equation

$$V(x_-,s_-)=\max_{\{n(s),x(s)\}}\sum_s\Pi(s|s_-)[u(n(s)-g(s),1-n(s))+\beta V(x(s),s)] \tag{20.3.7}$$

subject to the following collection of implementability constraints, one for each $s\in\mathcal S$:

$$\frac{u_c(s)x_-}{\beta\sum_{\tilde s}\Pi(\tilde s|s_-)u_c(\tilde s)}=u_c(s)(n(s)-g(s))-u_\ell(s)n(s)+x(s). \tag{20.3.8}$$

We attach a distinct Lagrange multiplier $\mu(s)$ to implementability constraint (20.3.8) for each $s$. A continuation Ramsey planner solves an *ex ante* problem. A continuation Ramsey planner at $t\geq 1$ takes $(x_{t-1},s_{t-1})=(x_-,s_-)$ as given and chooses $(n(s_t),x(s_t))=(n(s),x(s))$ for $s\in\mathcal S$ before $s_t$ is realized. The Ramsey planner takes $(b_0,s_0)$ as given and chooses $(n_0,x_0)$. The Bellman equation for the time $t=0$ Ramsey planner is

$$W(b_0,s_0)=\max_{n_0,x_0}u(n_0-g_0,1-n_0)+\beta V(x_0,s_0) \tag{20.3.9}$$

subject to

$$u_c(s_0)b_0=u_c(s_0)(n_0-g_0)-u_\ell(s_0)n_0+x_0. \tag{20.3.10}$$

#### 20.3.4. Martingale replaces state-variable degeneracy

Let $\mu(s)\Pi(s|s_-)$ be a Lagrange multiplier on constraint (20.3.8) for state $s$. The continuation Ramsey planner's first-order condition with respect to $x(s)$ is

$$\beta V_x(x(s),s)=-\mu(s). \tag{20.3.11}$$

Applying the envelope theorem to Bellman equation (20.3.7) gives

$$V_x(x_-,s_-)=-\sum_s\Pi(s|s_-)\mu(s)\frac{u_c(s)}{\beta\sum_{\tilde s}\Pi(\tilde s|s_-)u_c(\tilde s)}. \tag{20.3.12}$$

Equations (20.3.11) and (20.3.12) imply that

$$V_x(x_-,s_-)=\sum_s\left(\Pi(s|s_-)\frac{u_c(s)}{\sum_{\tilde s}\Pi(\tilde s|s_-)u_c(\tilde s)}\right)V_x(x(s),s), \tag{20.3.13}$$

which states that $V_x(x,s)$ is a ‘risk-adjusted martingale’, meaning that it is a martingale with respect to the probability distribution over $s^t$ sequences generated by the twisted transition probability matrix:[4]

$$\check\Pi(s|s_-)\equiv\Pi(s|s_-)\frac{u_c(s)}{\sum_{\tilde s}\Pi(\tilde s|s_-)u_c(\tilde s)}.$$

**Remark:** Suppose that instead of imposing $T_t=0$, we impose a nonnegativity constraint $T_t\geq 0$ on transfers and consider the special case of quasi-linear preferences, $u(c,\ell)=c+H(\ell)$. In this case, $V_x(x,s)\leq 0$ is a non-positive martingale. By the martingale convergence theorem, $V_x(x,s)$ converges almost surely.[5] When the Markov chain $\Pi(s|s_-)$ and the function $g(s)$ are such that $g_t$ is perpetually random, $V_x(x,s)$ almost surely converges to zero. For quasi-linear preferences, the first-order condition with respect to $n(s)$ becomes

$$(1+\mu(s))(1-u_\ell(s))+\mu(s)n(s)u_{\ell\ell}(s)=0.$$

Since $\mu(s)=-\beta V_x(x(s),x)$ converges to zero, in the limit $u_\ell(s)=1=u_c(s)$, so that the tax rate on labor converges to zero. In the limit, the government accumulates sufficient assets to finance all expenditures from earnings on those assets, returning any excess revenues to the household as nonnegative lump sum transfers.

**Remark:** Along a Ramsey plan, the state variable $x_t=x_t(s^t)$ becomes a function of the history $s^t$ and also the initial government debt $b_0$.

**Remark:** In our recursive formulation of the Lucas-Stokey model in section 20.2, we found that the counterpart to $V_x(x,s)$ is time invariant and equal to the Lagrange multiplier on the single time 0 implementability condition present in the original version of that model cast in terms of choice of sequences. We saw that the time invariance of $V_x(x,s)$ in the Lucas-Stokey model is the source of the state variable degeneracy (i.e., $x_t$ is an exact function of $s_t$), a key feature of the Lucas-Stokey model. That $V_x(x,s)$ varies over time according to a twisted martingale means that there is no state-variable degeneracy in the AMSS model. Both $x$ and $s$ are needed to describe the state. This property of the AMSS model is what transmits a twisted martingale-like component to consumption, employment, and the tax rate.

### 20.4. Concluding remarks

The next several chapters construct Bellman equations for diverse applications in which implementability conditions inherited from various frictions require us to choose state variables artfully.

> **[Note 1]**　Equation (20.2.10) expresses a competitive equilibrium $x$ today in terms of a current period allocation $(c,n)$ and a continuation competitive equilibrium $x'(s')$ for each state $s'$ tomorrow. See Chang (1998) and chapter 25 for another application of this idea.

> **[Note 2]**　Please recall our discussion of Edward C. Prescott's 1977 paper entitled “Should Control Theory Be Used for Economic Stabilization?” in chapter 1 and how Prescott's pessimism about the applicability of recursive approaches to optimal policy design problems did not survive for long. Kydland and Prescott (1980) corrected Prescott (1977) by constructing a Bellman equation for continuation Ramsey planners at times $t\geq 1$.

> **[Note 3]**　These measurability constraints put the equilibrium allocation in a “marketable subspace” in the sense of Duffie and Shafer (1985).

> **[Note 4]**　It is easy to verify that $\check\Pi(s|s_-)$ is a legitimate Markov transition matrix, in particular, that the transition probabilities are nonnegative and sum to 1 for each $s_-$.

> **[Note 5]**　For a discussion of the martingale convergence theorem see the appendix to chapter 17.
