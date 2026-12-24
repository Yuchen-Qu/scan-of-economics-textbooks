---
title: "Chapter 18 Incomplete Markets Models"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "824-851"
printed_pages: "785-812"
transcribed: "2026-12-24"
---

## Chapter 18 Incomplete Markets Models

### 18.1. Introduction

In the complete markets model of chapter 8, the optimal consumption allocation is not history dependent; the allocation depends on the current value of the Markov state variable only. This outcome reflects the comprehensive opportunities to insure risks that markets provide. This chapter and chapters 21 and 22 describe settings with more impediments to exchanging risks. These reduced opportunities make allocations history dependent. In this chapter, the history dependence is encoded in the dependence of a household's consumption on the household's current asset holdings. In chapters 21 and 22, history dependence is encoded in the dependence of the consumption allocation on a continuation value promised by a planner or principal.

The present chapter describes a particular type of incomplete markets model. The models have a large number of *ex ante* identical but *ex post* heterogeneous agents who trade a single security. For most of this chapter, we study models with no aggregate uncertainty and no variation of an aggregate state variable over time (so macroeconomic time series variation is absent). But there is much uncertainty at the individual level. Households' only option is to “self-insure” by managing a stock of a single asset to buffer their consumption against adverse shocks. We study several models that differ mainly with respect to the particular asset that is the vehicle for self-insurance, for example, fiat currency or capital.

The tools for constructing these models are discrete-state discounted dynamic programming, used to formulate and solve problems of the individuals, and Markov chains, used to compute a stationary wealth distribution. The models produce a stationary wealth distribution that is determined simultaneously with various aggregates that are defined as means across corresponding individual-level variables.

We begin by recalling our discrete-state formulation of a single-agent infinite horizon savings problem. We then describe several economies in which households face some version of this infinite horizon savings problem, and where some of the prices taken parametrically in each household's problem are determined by the average behavior of all households.

This class of models was invented by Bewley (1977, 1980, 1983, 1986), partly to study a set of classic issues in monetary theory. The second half of this chapter joins that enterprise by using the model to represent inside and outside money, a free banking regime, a subtle limit to the scope of Friedman's optimal quantity of money, a model of international exchange rate indeterminacy, and some related issues.

The chapter closes by describing work of Krusell and Smith (1998) that extended the domain of such models to include a time-varying stochastic aggregate state variable. As we shall see, this innovation makes the state of the household's problem include the time $t$ cross-section distribution of wealth, an immense object.

Researchers have used calibrated versions of Bewley models to give quantitative answers to questions including the welfare costs of inflation (İmrohoroğlu, 1992), the risk-sharing benefits of unfunded social security systems (İmrohoroğlu, İmrohoroğlu, and Joines, 1995), the benefits of insuring unemployed people (Hansen and İmrohoroğlu, 1992), and the welfare costs of taxing capital (Aiyagari, 1995). Also see Heathcote, Storesletten, and Violante (2008), and Krueger, Perri, Pistaferri, and Violante (2010). See Kaplan and Violante (2010) for a quantitative study of how much insurance consumers seem to attain beyond the self-insurance allowed in Bewley models. Heathcote, Storesletten, and Violante (2012) combine ideas of Bewley with those of Constantinides and Duffie (1996) to build a model of partial insurance. Heathcote, Perri, and Violante (2010) present an enlightening account of recent movements in the distributions of wages, earnings, and consumption across people and across time in the U.S.

### 18.2. A savings problem

Recall the discrete-state savings problem described in chapters 4. The household's labor income at time $t$, $s_t$, evolves according to an $m$-state Markov chain with transition matrix $\mathcal P$. Think of initiating the process from the invariant distribution of $\mathcal P$ over $\bar s_i$'s. If the realization of the process at $t$ is $\bar s_i$, then at time $t$ the household receives labor income $w\bar s_i$. Thus, employment opportunities determine the labor income process. We shall sometimes assume that $m$ is 2, and that $s_t$ takes the value 0 in an unemployed state and 1 in an employed state.

We constrain holdings of a single asset to a grid $\mathcal A=[0<\bar a_1<\bar a_2<\cdots<\bar a_n]$. For given values of $(w, r)$ and given initial values $(a_0, s_0)$, the household chooses a policy for $\{c_t,a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t u(c_t), \tag{18.2.1}$$

subject to

$$\begin{aligned} c_t+a_{t+1}&=(1+r)a_t+ws_t\\ a_{t+1}&\in\mathcal A \end{aligned} \tag{18.2.2}$$

where $\beta\in(0, 1)$ is a discount factor; $u(c)$ is a strictly increasing, strictly concave, twice continuously differentiable one-period utility function satisfying the Inada condition $\lim_{c\downarrow 0}u'(c)=+\infty$; and $\beta(1+r)<1$.[1]

> **[Note 1]**　The Inada condition makes consumption nonnegative, and this fact plays a role in justifying the natural debt limit below.

The Bellman equation, for each $i\in[1,\ldots,m]$ and each $h\in[1,\ldots,n]$, is

$$v(\bar a_h,\bar s_i)=\max_{a'\in\mathcal A}\{u[(1+r)\bar a_h+w\bar s_i-a']+\beta\sum_{j=1}^{m}\mathcal P(i,j)v(a',\bar s_j)\}, \tag{18.2.3}$$

where $a'$ is next period's value of asset holdings. Here $v(a, s)$ is the optimal value of the objective function, starting from asset-employment state $(a, s)$. Note that the grid $\mathcal A$ incorporates upper and lower limits on the quantity that can be borrowed (i.e., the amount of the asset that can be issued). The upper bound on $\mathcal A$ is restrictive. In some of our prior theoretical discussions, especially in chapter 17, it was important to dispense with that upper bound.

#### 18.2.1. Wealth-employment distributions

In chapter 4, we described how to solve equation (18.2.3) for a value function $v(a, s)$ and an associated policy function $a'=g(a, s)$ mapping this period's $(a, s)$ pair into an optimal choice of assets to carry into next period.

Define the unconditional distribution of $(a_t, s_t)$ pairs, $\lambda_t(a, s)=\Prob(a_t=a, s_t=s)$. The exogenous Markov transition matrix $\mathcal P$ on $s$ and the optimal policy function $a'=g(a, s)$ induce a law of motion for the distribution $\lambda_t$, namely,

$$\Prob(a_{t+1}=a',s_{t+1}=s')=\sum_{a_t}\sum_{s_t}\Prob(a_{t+1}=a'|a_t=a,s_t=s)\cdot\Prob(s_{t+1}=s'|s_t=s)\cdot\Prob(a_t=a,s_t=s),$$

or

$$\lambda_{t+1}(a',s')=\sum_a\sum_s\lambda_t(a,s)\Prob(s_{t+1}=s'|s_t=s)\cdot\mathcal I(a',a,s),$$

where we define the indicator function $\mathcal I(a',a,s)=1$ if $a'=g(a,s)$, and 0 otherwise.[2] The indicator function $\mathcal I(a',a,s)=1$ identifies the time $t$ states $a, s$ that are sent into $a'$ at time $t+1$. The preceding equation can be expressed

$$\lambda_{t+1}(a',s')=\sum_s\sum_{\{a:a'=g(a,s)\}}\lambda_t(a,s)\mathcal P(s,s'). \tag{18.2.4}$$

> **[Note 2]**　This construction exploits the fact that the optimal policy is a deterministic function of the state, which comes from the concavity of the objective function and the convexity of the constraint set.

A time-invariant probability distribution $\lambda$ that solves equation (18.2.4) (i.e., one for which $\lambda_{t+1}=\lambda_t$) is called a *stationary distribution*. In chapter 2, we described two ways to compute a stationary distribution for a Markov chain. One way is in effect to iterate to convergence on equation (18.2.4). An alternative is to create a Markov chain that describes the solution of the optimum problem, then to compute an invariant distribution from a left eigenvector associated with a unit eigenvalue of the stochastic matrix (see chapter 2).

To deduce this Markov chain, we map the pair $(a, s)$ of vectors into a single state vector $x$ as follows. For $i=1,\ldots,n$, $h=1,\ldots,m$, let the $j$th element of $x$ be the pair $(a_i, s_h)$, where $j=(i-1)m+h$. Denote $x'=[(\bar a_1,\bar s_1),(\bar a_1,\bar s_2),\ldots,(\bar a_1,\bar s_m),(\bar a_2,\bar s_1),\ldots,(\bar a_2,\bar s_m),\ldots,(\bar a_n,\bar s_1),\ldots,(\bar a_n,\bar s_m)]$. The optimal policy function $a'=g(a, s)$ and the Markov chain $\mathcal P$ on $s$ induce a Markov chain for $x$ via the formula

$$\Prob[(a_{t+1}=a',s_{t+1}=s')|(a_t=a,s_t=s)]=\Prob(a_{t+1}=a'|a_t=a,s_t=s)\cdot\Prob(s_{t+1}=s'|s_t=s)=\mathcal I(a',a,s)\mathcal P(s,s'),$$

where $\mathcal I(a',a,s)=1$ is defined as above. This formula defines an $N\times N$ matrix $P$, where $N=n\cdot m$. This is the Markov chain on the household's state vector $x$.[3]

> **[Note 3]**　Matlab programs to be described later in this chapter create the Markov chain for the joint $(a, s)$ state.

Suppose that the Markov chain associated with $P$ is asymptotically stationary and has a unique invariant distribution $\pi_\infty$. Typically, all states in the Markov chain will be recurrent, and the individual will occasionally revisit each state. For long samples, the distribution $\pi_\infty$ tells the fraction of time that the household spends in each state. We can “unstack” the state vector $x$ and use $\pi_\infty$ to deduce the stationary probability measure $\lambda(\bar a_i,\bar s_h)$ over $(\bar a_i,\bar s_h)$ pairs, where

$$\lambda(\bar a_i,\bar s_h)=\Prob(a_t=\bar a_i,s_t=\bar s_h)=\pi_\infty(j),$$

and where $\pi_\infty(j)$ is the $j$th component of the vector $\pi_\infty$, and $j=(i-1)m+h$.

#### 18.2.2. Reinterpretation of the distribution λ

The solution of the household's optimum savings problem induces a stationary distribution $\lambda(a, s)$ that tells the fraction of time that an infinitely lived agent spends in state $(a, s)$. We want to reinterpret $\lambda(a, s)$. Thus, let $(a, s)$ index the state of a particular household at a particular time period $t$, and assume that there is a cross-section of households distributed over states $(a, s)$. We start the economy at time $t=0$ with a cross-section $\lambda(a, s)$ of households that we want to repeat over time. The models in this chapter arrange the initial distribution and other things so that the cross-section distribution of agents over individual state variables $(a, s)$ remains constant over time even though the state of the individual household is a stochastic process.

In a model of this type, for a given interest rate $r$, the population mean

$$E(a)(r)=\sum_{a,s}\lambda(a,s)g(a,s)$$

has two interpretations. First, it is the average asset level experienced by a single household, where here the average is *across time*. Second, it is the average asset level held by the economy as a whole, where here the average is *across households* indexed by $(a, s)$ pairs. The spirit of what we shall call ‘Bewley models’ is to make $r$ an equilibrium object that adjusts to set $E(a)(r)$ equal to a particular value. We shall study several models of this type, where the models differ in how we formulate the value to which $E(a)(r)$ must be equated through an appropriate adjustment of $r$.

#### 18.2.3. Example 1: a pure credit model

Mark Huggett (1993) studied a pure consumption loans economy. Each of a continuum of households has access to a centralized loan market in which it can borrow or lend at a constant net risk-free interest rate of $r$. Each household's endowment is governed by the Markov chain $(\mathcal P,\bar s)$. The household can either borrow or lend at a constant risk-free rate. However, total borrowing cannot exceed $\phi>0$, where $\phi$ is a parameter set by Huggett. A household's setting of next period's level of assets is restricted to the discrete set $\mathcal A=[\bar a_1,\ldots,\bar a_m]$, where the lower bound on assets is $\bar a_1=-\phi$. Later we'll discuss alternative ways to set $\phi$, and how it relates to a natural borrowing limit.[4] For now, we simply note the fact that $\phi$ must be set so that it is feasible for the consumer to honor his loans with probability 1. Otherwise, it is not coherent to posit that loans are risk-free.

> **[Note 4]**　For a related discussion of borrowing limits in economies with sequential trading of IOU's, see chapter 8.

The solution of a typical household's problem is a policy function $a'=g(a, s)$ that induces a stationary distribution $\lambda(a, s)$ over states. Huggett uses the following definition:

**Definition:** Given a borrowing limit $\phi$, a *stationary equilibrium* is an interest rate $r$, a policy function $g(a, s)$, and a stationary distribution $\lambda(a, s)$ for which

(a) Given $r$, the policy function $g(a, s)$ solves the household's optimum problem;

(b) The probability distribution $\lambda(a, s)$ is the invariant distribution of the Markov chain on $(a, s)$ induced by the Markov chain $(\mathcal P,\bar s)$ and the optimal policy $g(a, s)$;

(c) When $\lambda(a, s)$ describes the cross-section of households at each date, the loan market clears

$$\sum_{a,s}\lambda(a,s)g(a,s)=0.$$

#### 18.2.4. Equilibrium computation

Huggett computed equilibria by using an iterative algorithm that adjusted $r$ to make $\sum_{a,s}\lambda(a,s)g(a,s)=0$. He fixed an $r=r_j$ for $j=0$, and for that $r$ solved the household's problem for a policy function $g_j(a, s)$ and an associated stationary distribution $\lambda_j(a, s)$. Then he checked to see whether the loan market clears at $r_j$ by computing

$$\sum_{a,s}\lambda_j(a,s)g(a,s)=e_j^*.$$

If $e_j^*>0$, Huggett lowered $r_{j+1}$ below $r_j$ and recomputed excess demand, continuing these iterations until he found an $r$ at which excess demand for loans is zero.

#### 18.2.5. Example 2: a model with capital

The next model was created by Rao Aiyagari (1994). He used a version of the savings problem in an economy with many agents and interpreted the single asset as homogeneous physical capital, denoted $k$. The capital holdings of a household evolve according to

$$k_{t+1}=(1-\delta)k_t+x_t,$$

where $\delta\in(0, 1)$ is a depreciation rate and $x_t$ is gross investment. The household's consumption is constrained by

$$c_t+x_t=\tilde r k_t+ws_t,$$

where $\tilde r$ is the rental rate on capital and $w$ is a competitive wage, to be determined later. The preceding two equations can be combined to become

$$c_t+k_{t+1}=(1+\tilde r-\delta)k_t+ws_t,$$

which agrees with equation (18.2.2) if we take $a_t\equiv k_t$ and $r\equiv\tilde r-\delta$.

There is a large number of households with identical preferences (18.2.1) whose distribution across $(k, s)$ pairs is given by $\lambda(k, s)$, and whose average behavior determines $(w, r)$ as follows: Households are identical in their preferences, the Markov processes governing their employment opportunities, and the prices that they face. However, they differ in their histories $s_0^t=\{s_h\}_{h=0}^{t}$ of employment opportunities, and therefore in the capital that they have accumulated. Each household has its own history $s_0^t$ as well as its own initial capital $k_0$. The productivity processes are assumed to be independent across households. The behavior of the collection of these households determines the wage and interest rate $(w, r)$.

Assume an initial distribution across households of $\lambda(k, s)$. The average level of capital per household $K$ satisfies

$$K=\sum_{k,s}\lambda(k,s)g(k,s),$$

where $k'=g(k, s)$. Assuming that we start from the invariant distribution, the average level of employment is

$$N=\xi_\infty'\bar s,$$

where $\xi_\infty$ is the invariant distribution associated with $\mathcal P$ and $\bar s$ is the exogenously specified vector of individual employment rates. The average employment rate is exogenous, but the average level of capital is endogenous.

There is an aggregate production function whose arguments are the average levels of capital and employment. The production function determines the rental rates on capital and labor from the first-order conditions

$$w=\partial F(K,N)/\partial N,\qquad \tilde r=\partial F(K,N)/\partial K,$$

where $F(K, N)=AK^\alpha N^{1-\alpha}$ and $\alpha\in(0, 1)$.

We now have identified all of the objects in terms of which a stationary equilibrium is defined.

**Definition of Equilibrium:** A *stationary equilibrium* is a policy function $g(k, s)$, a probability distribution $\lambda(k, s)$, and positive real numbers $(K, r, w)$ such that

(a) The prices $(w, r)$ satisfy

$$\begin{aligned} w&=\partial F(K,N)/\partial N\\ r&=\partial F(K,N)/\partial K-\delta; \end{aligned} \tag{18.2.5}$$

(b) The policy function $g(k, s)$ solves the household's optimum problem;

(c) The probability distribution $\lambda(k, s)$ is a stationary distribution associated with $[g(k, s),\mathcal P]$; that is, it satisfies

$$\lambda(k',s')=\sum_s\sum_{\{k:k'=g(k,s)\}}\lambda(k,s)\mathcal P(s,s');$$

(d) The cross-section average value of $K$ is implied by the average of the households' decisions

$$K=\sum_{k,s}\lambda(k,s)g(k,s).$$

#### 18.2.6. Computation of equilibrium

Aiyagari computed an equilibrium of the model by defining a mapping from $K\in\mathbb R$ into $\mathbb R$, with the property that a fixed point of the mapping is an equilibrium $K$. Here is an algorithm for finding a fixed point:

1. For fixed value of $K=K_j$ with $j=0$, compute $(w, r)$ from equation (18.2.5), then solve the household's optimum problem. Use the optimal policy $g_j(k, s)$ to deduce an associated stationary distribution $\lambda_j(k, s)$.

2. Compute the average value of capital associated with $\lambda_j(k, s)$, namely,

$$K_j^*=\sum_{k,s}\lambda_j(k,s)g_j(k,s).$$

3. For a fixed “relaxation parameter” $\xi\in(0, 1)$, compute a new estimate of $K$ from method[5]

$$K_{j+1}=\xi K_j+(1-\xi)K_j^*.$$

4. Iterate on this scheme to convergence.

Later, we shall display some computed examples of equilibria of both Huggett's model and Aiyagari's model. But first we shall analyze some features of both models more formally.

> **[Note 5]**　By setting $\xi<1$, the relaxation method often converges to a fixed point in cases in which direct iteration (i.e., setting $\xi=0$) fails to converge.

### 18.3. Unification and further analysis

We can display salient features of several models by using a graphical apparatus of Aiyagari (1994). We shall show relationships among several models that have identical household sectors but make different assumptions about the single asset being traded.

For convenience, recall the basic savings problem. The household's objective is to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t u(c_t) \tag{18.3.1a}$$

$$c_t+a_{t+1}=ws_t+(1+r)a_t \tag{18.3.1b}$$

subject to the borrowing constraint

$$a_{t+1}\geq -\phi. \tag{18.3.1c}$$

We now temporarily suppose that $a_{t+1}$ can take any real value exceeding $-\phi$. Thus, we now suppose that $a_t\in[-\phi,+\infty)$. We occasionally find it useful to express the discount factor $\beta\in(0, 1)$ in terms of a discount rate $\rho$ as $\beta=\frac{1}{1+\rho}$. In equation (18.3.1b), we sometimes express $w$ as a given function $\psi(r)$ of the net interest rate $r$.

### 18.4. The nonstochastic savings problem when β(1 + r) < 1

It is useful briefly to study the nonstochastic version of the savings problem when $\beta(1+r)<1$. For $\beta(1+r)=1$, we studied this problem in chapter 17. To get the nonstochastic savings problem, assume that $s_t$ is permanently fixed at some positive level $s$. Associated with the household's maximum problem is the Lagrangian

$$L=\sum_{t=0}^{\infty}\beta^t\{u(c_t)+\theta_t[(1+r)a_t+ws-c_t-a_{t+1}]\}, \tag{18.4.1}$$

where $\{\theta_t\}_{t=0}^{\infty}$ is a sequence of nonnegative Lagrange multipliers on the budget constraint. The first-order conditions for this problem are

$$u'(c_t)\geq \beta(1+r)u'(c_{t+1}),\quad =\text{ if }a_{t+1}>-\phi. \tag{18.4.2}$$

When $a_{t+1}>-\phi$, the first-order condition implies

$$u'(c_{t+1})=\frac{1}{\beta(1+r)}u'(c_t), \tag{18.4.3}$$

which because $\beta(1+r)<1$ in turn implies that $u'(c_{t+1})>u'(c_t)$ and $c_{t+1}<c_t$. Consumption is declining during periods when the household is not borrowing constrained, so $\{c_t\}_{t=0}^{\infty}$ is a monotone decreasing sequence. If $\{c_t\}_{t=0}^{\infty}$ is bounded below, either because of an Inada condition $\lim_{c\downarrow 0}u'(c)=+\infty$ or a nonnegativity constraint on $c_t$, then $c_t$ will converge as $t\to+\infty$. When it converges, the household will be “borrowing constrained”.

We can compute the steady level of consumption when the household eventually becomes permanently stuck at the borrowing constraint. Set $a_{t+1}=a_t=-\phi$. This and (18.3.1b) gives

$$c_t=\bar c=ws-r\phi. \tag{18.4.4}$$

This is the amount of labor income remaining after paying the net interest on the debt at the borrowing limit. The household would like to shift consumption from tomorrow to today but can't.

If we solve the budget constraint (18.3.1b) forward, we obtain the present-value budget constraint

$$a_0=(1+r)^{-1}\sum_{t=0}^{\infty}(1+r)^{-t}(c_t-ws). \tag{18.4.5}$$

Thus, when $\beta(1+r)<1$, the household's consumption plan can be found by solving equations (18.4.5), (18.4.4), and (18.4.3) for an initial $c_0$ and a date $T$ after which the debt limit is binding and $c_t$ is constant.

If consumption is required to be nonnegative,[6] equation (18.4.4) implies that the debt limit must satisfy

$$\phi\leq\frac{ws}{r}. \tag{18.4.6}$$

We call the right side the *natural debt limit*. If $\phi<\frac{ws}{r}$, we say that we have imposed an *ad hoc* debt limit.

> **[Note 6]**　Consumption must be nonnegative, for example, if we impose the Inada condition discussed earlier.

We have deduced that when $\beta(1+r)<1$, if a steady-state level exists, consumption is given by equation (18.4.4) and assets by $a_t=-\phi$.

Now turn to the case that $\beta(1+r)=1$. Here equation (18.4.3) implies that $c_{t+1}=c_t$ and the budget constraint implies $c_t=ws+ra$ and $a_{t+1}=a_t=a_0$. So when $\beta(1+r)=1$, any $a_0$ is a stationary value of $a$. It is optimal forever to roll over initial assets.

In summary, in the deterministic case, the steady-state demand for assets is $-\phi$ when $(1+r)<\beta^{-1}$ (i.e., when $r<\rho$); and it equals $a_0$ when $r=\rho$. Letting the steady-state level be $\bar a$, we have

$$\bar a=\begin{cases}-\phi,&\text{if }r<\rho;\\ a_0,&\text{if }r=\rho,\end{cases}$$

where $\beta=(1+\rho)^{-1}$. When $r=\rho$, we say that the steady-state asset level $\bar a$ is indeterminate.

### 18.5. Borrowing limits: natural and ad hoc

We return to the stochastic case and take up the issue of debt limits. Imposing $c_t\geq 0$ implies the emergence of what Aiyagari calls a natural debt limit. Thus, imposing $c_t\geq 0$ and solving equation (18.3.1b) forward gives

$$a_t\geq -\frac{1}{1+r}\sum_{j=0}^{\infty}ws_{t+j}(1+r)^{-j}. \tag{18.5.1}$$

Since the right side is a random variable, not known at $t$, we have to supplement equation (18.5.1) to obtain the borrowing constraint. One possible approach is to replace the right side of equation (18.5.1) with its conditional expectation, and to require equation (18.5.1) to hold in expected value. But this expected value formulation is incompatible with the notion that the loan is risk free, and that the household can repay it for sure. We want to impose a restriction that will guarantee that it is feasible for the household to repay its debt for all possible sequences of income realizations. If we insist that equation (18.5.1) hold almost surely for all $t\geq 0$, then we obtain the constraint that emerges by replacing $s_t$ with $\min s\equiv\bar s_1$, which yields

$$a_t\geq -\frac{\bar s_1 w}{r}. \tag{18.5.2}$$

Aiyagari (1994) calls this the natural debt limit. To accommodate possibly more stringent debt limits, beyond those dictated by the notion that it is feasible to repay the debt for sure, Aiyagari specifies the debt limit as

$$a_t\geq -\phi, \tag{18.5.3}$$

where

$$\phi=\min\left[b,\frac{\bar s_1 w}{r}\right], \tag{18.5.4}$$

and $b>0$ is an arbitrary parameter defining an *ad hoc* debt limit.

#### 18.5.1. A candidate for a single state variable

For the special case in which $s$ is i.i.d., Aiyagari showed how to cast the model in terms of a single state variable to appear in the household's value function. To synthesize a single state variable, note that the “disposable resources” available to be allocated at $t$ are $z_t=ws_t+(1+r)a_t+\phi$. Thus, $z_t$ is the sum of the current endowment, current savings at the beginning of the period, and the maximal borrowing capacity $\phi$. This can be rewritten as

$$z_t=ws_t+(1+r)\hat a_t-r\phi$$

where $\hat a_t\equiv a_t+\phi$. In terms of the single state variable $z_t$, the household's budget set can be represented recursively as

$$c_t+\hat a_{t+1}\leq z_t \tag{18.5.5a}$$

$$z_{t+1}=ws_{t+1}+(1+r)\hat a_{t+1}-r\phi \tag{18.5.5b}$$

where we must have $\hat a_{t+1}\geq 0$. The Bellman equation is

$$v(z_t,s_t)=\max_{\hat a_{t+1}\geq 0}\{u(z_t-\hat a_{t+1})+\beta Ev(z_{t+1},s_{t+1})\}. \tag{18.5.6}$$

Here $s_t$ appears in the state vector purely as an information variable for predicting the employment component $s_{t+1}$ of next period's disposable resources $z_{t+1}$, conditional on the choice of $\hat a_{t+1}$ made this period. Therefore, it disappears from both the value function and the decision rule in the i.i.d. case.

More generally, with a serially correlated state, associated with the solution of the Bellman equation is a policy function

$$\hat a_{t+1}=A(z_t,s_t). \tag{18.5.7}$$

#### 18.5.2. Supermartingale convergence again

Let's revisit a main issue from chapter 17, but now consider the possible case $\beta(1+r)<1$. From equation (18.5.5a), optimal consumption satisfies $c_t=z_t-A(z_t,s_t)$. The optimal policy obeys the Euler inequality:

$$u'(c_t)\geq \beta(1+r)E_t u'(c_{t+1}),\quad =\text{ if }\hat a_{t+1}>0. \tag{18.5.8}$$

We can use equation (18.5.8) to deduce significant aspects of the limiting behavior of mean assets as a function of $r$. Following Chamberlain and Wilson (2000) and others, to deduce the effect of $r$ on the mean of assets, we analyze the limiting behavior of consumption implied by the Euler inequality (18.5.8). Define

$$M_t=\beta^t(1+r)^t u'(c_t)\geq 0.$$

Then $M_{t+1}-M_t=\beta^t(1+r)^t[\beta(1+r)u'(c_{t+1})-u'(c_t)]$. Equation (18.5.8) can be written

$$E_t(M_{t+1}-M_t)\leq 0, \tag{18.5.9}$$

which asserts that $M_t$ is a supermartingale. Because $M_t$ is nonnegative, the supermartingale convergence theorem applies. It asserts that $M_t$ converges almost surely to a nonnegative random variable $\bar M$: $M_t\to_{\text{a.s.}}\bar M$.

It is interesting to consider three cases: (1) $\beta(1+r)>1$; (2) $\beta(1+r)<1$, and (3) $\beta(1+r)=1$. In case 1, the fact that $M_t$ converges implies that $u'(c_t)$ converges to zero almost surely. Because $u'(c_t)>0$ and $u''(c_t)<0$, this fact then implies that $c_t\to+\infty$ and that the consumer's asset holdings diverge to $+\infty$. Chamberlain and Wilson (2000) show that such results also characterize the borderline case (3) (see chapter 17). In case 2, convergence of $M_t$ leaves open the possibility that $u'(c)$ does not converge almost surely. To take a simple example of nonconvergence in case 2, consider the case of a nonstochastic endowment. Under the natural borrowing constraint, the consumer chooses to drive $u'(c)\to+\infty$ as time passes and so asymptotically chooses to impoverish himself. The marginal utility $u'(c)$ diverges.

It is easier to analyze the borderline case $\beta(1+r)=1$ in the special case that the employment process is independently and identically distributed, meaning that the stochastic matrix $\mathcal P$ has identical rows.[7] In this case, $s_t$ provides no information about $z_{t+1}$, and so $s_t$ can be dropped as an argument of both $v(\cdot)$ and $A(\cdot)$. For the case in which $s_t$ is i. i. d., Aiyagari (1994) uses the following argument by contradiction to show that if $\beta(1+r)=1$, then $z_t$ diverges to $+\infty$. Assume that there is some upper limit $z_{\max}$ such that $z_{t+1}\leq z_{\max}=ws_{\max}+(1+r)A(z_{\max})-r\phi$. Then when $\beta(1+r)=1$, the strict concavity of the value function, the Benveniste-Scheinkman formula, and equation (18.5.8) imply

$$v'(z_{\max})\geq E_t v'\big[ws_{t+1}+(1+r)A(z_{\max})-r\phi\big]>v'[ws_{\max}+(1+r)A(z_{\max})-r\phi]=v'(z_{\max}),$$

which is a contradiction.

> **[Note 7]**　See chapter 17 for a closely related proof.

### 18.6. Average assets as a function of r

In the next several sections, we use versions of a graph of Aiyagari (1994) to analyze several models. The graph plots the average level of assets as a function of $r$. In the model with capital, the graph is constructed to incorporate the equilibrium dependence of the wage $w$ on $r$. In models without capital, like Huggett's, the wage is fixed. We shall focus on situations where $\beta(1+r)<1$.

We consider cases where the optimal decision rule $A(z_t, s_t)$ and the Markov chain for $s$ induce a Markov chain jointly for assets and $s$ that has a unique invariant distribution. For fixed $r$, let $Ea(r)$ denote the mean level of assets $a$ and let $E\hat a(r)=Ea(r)+\phi$ be the mean level of assets plus borrowing capacity $\hat a=a+\phi$, where the mean is taken with respect to the invariant distribution. Here it is understood that $Ea(r)$ is a function of $\phi$; when we want to make the dependence explicit we write $Ea(r;\phi)$. Also, as we have said, where the single asset is capital, it is appropriate to make the wage $w$ a function of $r$. This approach incorporates the way different values of $r$ affect average capital, the marginal product of labor, and therefore the wage.

The preceding analysis applying the supermartingale convergence theorem implies that as $\beta(1+r)$ goes to 1 from below (i.e., $r$ goes to $\rho$ from below), $Ea(r)$ diverges to $+\infty$. This feature is reflected in the shape of the $Ea(r)$ curve in Figure 18.6.1.[8]

> **[Note 8]**　As discussed in Aiyagari (1994), $Ea(r)$ need not be a monotonically increasing function of $r$, especially because $w$ can be a function of $r$.

![Figure 18.6.1](../images/chapter18/fig18-6-1-demand-capital-interest-rate.png)

*Figure 18.6.1: Demand for capital and determination of interest rate. The Ea(r) curve is constructed for a fixed wage that equals the marginal product of labor at level of capital K1. In the nonstochastic version of the model with capital, the equilibrium interest rate and capital stock are (ρ, K0), while in the stochastic version they are (r, K1). For a version of the model without capital in which w is fixed at this same fixed wage, the equilibrium interest rate in Huggett's pure credit economy occurs at the intersection of the Ea(r) curve with the r-axis.*

Figure 18.6.1 assumes that the wage $w$ is fixed in drawing the $Ea(r)$ curve. Later, we will discuss how to draw a similar curve, making $w$ adjust as the function of $r$ that is induced by the marginal productivity conditions for positive values of $K$. For now, we just assume that $w$ is fixed at the value equal to the marginal product of labor when $K=K_1$, the equilibrium level of capital in the model. The equilibrium interest rate is determined at the intersection of the $Ea(r)$ curve with the marginal productivity of capital curve. Notice that the equilibrium interest rate $r$ is lower than $\rho$, its value in the nonstochastic version of the model, and that the equilibrium value of capital $K_1$ exceeds the equilibrium value $K_0$ (determined by the marginal productivity of capital at $r=\rho$ in the nonstochastic version of the model.)

For a pure credit version of the model like Huggett's, but the same $Ea(r)$ curve, the equilibrium interest rate is determined by the intersection of the $Ea(r)$ curve with the $r$-axis.

![Figure 18.6.2](../images/chapter18/fig18-6-2-shift-phi-Ea.png)

*Figure 18.6.2: The effect of a shift in φ on the Ea(r) curve. Both Ea(r) curves are drawn assuming that the wage is fixed.*

For the purpose of comparing some of the models that follow, it is useful to note the following aspect of the dependence of $Ea(0)$ on $\phi$:

**Proposition 1:** When $r=0$, the optimal rule $\hat a_{t+1}=A(z_t, s_t)$ is independent of $\phi$. This implies that for $\phi>0$, $Ea(0;\phi)=Ea(0;0)-\phi$.

**Proof:** It is sufficient to note that when $r=0$, $\phi$ disappears from the right side of equation (18.5.5b) (the consumer's budget constraint). Therefore, the optimal rule $\hat a_{t+1}=A(z_t, s_t)$ does not depend on $\phi$ when $r=0$. More explicitly, when $r=0$, add $\phi$ to both sides of the household's budget constraint to get

$$(a_{t+1}+\phi)+c_t\leq(a_t+\phi)+ws_t.$$

If the household's problem with $\phi=0$ is solved by the decision rule $a_{t+1}=g(a_t,z_t)$, then the household's problem with $\phi>0$ is solved with the same decision rule evaluated at $a_{t+1}+\phi=g(a_t+\phi,z_t)$. $\blacksquare$

Thus, it follows that at $r=0$, an increase in $\phi$ displaces the $Ea(r)$ curve to the left by the same amount. See Figure 18.6.2. We shall use this result to analyze several models.

In the following sections, we use a version of Figure 18.6.1 to compute equilibria of various models. For models without capital, the figure is drawn assuming that the wage is fixed. Typically, the $Ea(r)$ curve will have the same shape as Figure 18.6.1. In Huggett's model, the equilibrium interest rate is determined by the intersection of the $Ea(r)$ curve with the $r$-axis, reflecting that the asset (pure consumption loans) is available in zero net supply. In some models with money, the availability of fiat currency as a perfect substitute for consumption loans creates a positive net supply.

![Figure 18.6.3](../images/chapter18/fig18-6-3-two-Ea-b.png)

*Figure 18.6.3: Two Ea(r) curves, one with b = 6, the other with b = 3, with w fixed at w = 1. Notice that at r = 0, the difference between the two curves is 3, the difference in the b's.*

### 18.7. Computed examples

We used some Matlab programs that solve discrete-state dynamic programming problems to compute some examples.[9] We discretized the space of assets from $-\phi$ to a parameter $a_{\max}=16$ with step size .2.

The utility function is $u(c)=(1-\mu)^{-1}c^{1-\mu}$, with $\mu=3$. We set $\beta=.96$. We used two specifications of the Markov process for $s$. First, we used Tauchen's (1986) method to get a discrete-state Markov chain to approximate a first-order autoregressive process

$$\log s_t=\rho\log s_{t-1}+u_t,$$

where $u_t$ is a sequence of i.i.d. Gaussian random variables. We set $\rho=.2$ and the standard deviation of $u_t$ equal to $.4\sqrt{1-\rho^2}$. We used Tauchen's method with $N=7$ being the number of points in the grid for $s$.

For the second specification, we assumed that $s$ is i.i.d. with mean 1.0903. For this case, we compared two settings for the variance: .22 and .68. Figures 18.6.3 and 18.7.1 plot the $Ea(r)$ curves for these various specifications. Figure 18.7.1 plots $Ea(r)$ for the first case of serially correlated $s$. The two $E[a(r)]$ curves correspond to two distinct settings of the ad hoc debt constraint. One is for $b=3$, the other for $b=6$. Figure 18.7.2 plots the invariant distribution of asset holdings for the case in which $b=3$ and the interest rate is determined at the intersection of the $Ea(r)$ curve and the $r$-axis.

Figure 18.7.1 summarizes a precautionary savings experiment for the i.i.d. specification of $s$. Two $Ea(r)$ curves are plotted. For each, we set the ad hoc debt limit $b=0$. The $Ea(r)$ curve further to the right is the one for the higher variance of the endowment shock $s$. Thus, a larger variance in the random shock causes increased savings.

Keep these graphs in mind as we turn to analyze some particular models in more detail.

> **[Note 9]**　The Matlab programs used to compute the $Ea(r)$ functions are bewley99.m, bewley99v2.m, aiyagari2.m, bewleyplot.m, and bewleyplot2.m. The program markovapprox.m implements Tauchen's method for approximating a continuous autoregressive process with a Markov chain. A program markov.m simulates a Markov chain. The programs can be downloaded from [www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip).

![Figure 18.7.1](../images/chapter18/fig18-7-1-two-Ea-variance.png)

*Figure 18.7.1: Two Ea(r) curves when b = 0 and the endowment shock s is i.i.d. but with different variances; the curve with circles belongs to the economy with the higher variance.*

![Figure 18.7.2](../images/chapter18/fig18-7-2-invariant-distribution.png)

*Figure 18.7.2: The invariant distribution of capital when b = 3.*

### 18.8. Several Bewley models

We consider several models in which a continuum of households faces the same savings problem. Their behavior generates the asset demand function $Ea(r;\phi)$. The models share the same family of $Ea(r;\phi)$ curves as functions of $\phi$, but differ in their settings of $\phi$ and in their interpretations of the supply of the asset. The models are (1) Aiyagari's (1994, 1995) model in which the risk-free asset is either physical capital or private IOUs, with physical capital being the net supply of the asset; (2) Huggett's model (1993), where the asset is private IOUs, available in zero net supply; (3) Bewley's model of fiat currency; (4) modifications of Bewley's model to permit an inflation tax; and (5) modifications of Bewley's model to pay interest on currency, either explicitly or implicitly through deflation.

#### 18.8.1. Optimal stationary allocation

Because there is no aggregate risk and the aggregate endowment is constant, a stationary optimal allocation would have consumption constant over time for each household. Each household's consumption plan would have constant consumption over time. The implicit risk-free interest rate associated with such an allocation would be $r=\rho$, where recall that $\beta=(1+\rho)^{-1}$. In the version of the model with capital, the stationary aggregate capital stock solves

$$F_K(K,N)-\delta=\rho. \tag{18.8.1}$$

Equation (18.8.1) restricts the stationary optimal capital stock in the nonstochastic optimal growth model of Cass (1965) and Koopmans (1965). The stationary level of capital is $K_0$ in Figure 18.6.1, depicted as the ordinate of the intersection of the marginal productivity net of depreciation curve with a horizontal line $r=\rho$. As we saw before, the horizontal line at $r=\rho$ acts as a “long-run” demand curve for savings for a nonstochastic version of the savings problem. The stationary optimal allocation matches the one produced by a nonstochastic growth model. We shall use the risk-free interest rate $r=\rho$ as a benchmark against which to compare some alternative incomplete market allocations. Aiyagari's (1994) model replaces the horizontal line $r=\rho$ with an upward-sloping curve $Ea(r)$, causing the stationary equilibrium interest rate to fall and the capital stock to rise relative to the savings model with a risk-free endowment sequence.

### 18.9. A model with capital and private IOUs

Figure 18.6.1 can be used to depict the equilibrium of Aiyagari's model described above. The single asset is capital. There is an aggregate production function $Y=F(K,N)$, and $w=F_N(K,N)$, $r+\delta=F_K(K,N)$. We can invert the marginal condition for capital to deduce a downward-sloping curve $K=K(r)$. This is drawn as the curve labeled $F_K-\delta$ in Figure 18.6.1. We can use the marginal productivity conditions to deduce a factor price frontier $w=\psi(r)$. For fixed $r$, we use $w=\psi(r)$ as the wage in the savings problem and then deduce $Ea(r)$. We want the equilibrium $r$ to satisfy

$$Ea(r)=K(r). \tag{18.9.1}$$

The equilibrium interest rate occurs at the intersection of $Ea(r)$ with the $F_K-\delta$ curve. See Figure 18.6.1.[10]

> **[Note 10]**　Recall that Figure 18.6.1 was drawn for a fixed wage $w$, fixed at the value equal to the marginal product of labor when $K=K_1$. Thus, the new version of Figure 18.6.1 that incorporates $w=\psi(r)$ has a new curve $Ea(r)$ that intersects the $F_K-\delta$ curve at the same point $(r_1,K_1)$ as the old curve $Ea(r)$ with the fixed wage. Further, the new $Ea(r)$ curve would not be defined for negative values of $K$.

It follows from the shape of the curves that the equilibrium capital stock $K_1$ exceeds $K_0$, the capital stock required at the given level of total labor to make the interest rate equal $\rho$. There is capital overaccumulation in the stochastic version of the model.

### 18.10. Private IOUs only

It is easy to compute the equilibrium of Mark Huggett's (1993) model with Figure 18.6.1. Recall that in Huggett's model the one asset consists of risk-free loans issued by other households. There are no “outside” assets. This fits the basic model, with $a_t$ being the quantity of loans owed to the individual at the beginning of $t$. The equilibrium condition is

$$Ea(r,\phi)=0, \tag{18.10.1}$$

which is depicted as the intersection of the $Ea(r)$ curve in Figure 18.6.1 with the $r$-axis. There is a family of such curves, one for each value of the “ad hoc” debt limit. Relaxing the ad hoc debt limit (by driving $b\to+\infty$) sends the equilibrium interest rate upward toward the intersection of the furthest to the left $Ea(r)$ curve, the one that is associated with the natural debt limit, with the $r$-axis.

#### 18.10.1. Limitation of what credit can achieve

The equilibrium condition (18.10.1) and $\lim_{r\nearrow\rho}Ea(r)=+\infty$ imply that the equilibrium value of $r$ is less than $\rho$, for all values of the debt limit respecting the natural debt limit. This outcome supports the following conclusion:

**Proposition 2:** (Suboptimality of equilibrium with credit) The equilibrium interest rate associated with the natural debt limit is the highest one that Huggett's model can support. This interest rate falls short of $\rho$, the interest rate that would prevail in a complete markets world.[11]

> **[Note 11]**　Huggett used the model to study how tightening the ad hoc debt limit parameter $b$ would reduce the risk-free rate far enough below $\rho$ to explain the “risk-free rate” puzzle.

#### 18.10.2. Proximity of r to ρ

Notice how in Figure 18.6.3 the equilibrium interest rate $r$ gets closer to $\rho$ as the borrowing constraint is relaxed. How close it can get under the natural borrowing limit depends on several key parameters of the model: (1) the discount factor $\beta$, (2) the curvature of $u(\cdot)$, (3) the persistence of the endowment process, and (4) the volatility of the innovations to the endowment process. When he selected a plausible $\beta$ and $u(\cdot)$ and then calibrated the persistence and volatility of the endowment process to U.S. panel data on workers' earnings, Huggett (1993) found that under the natural borrowing limit, $r$ is quite close to $\rho$ and that the household can achieve substantial self-insurance.[12] We shall encounter an echo of this finding when we review Krusell and Smith's (1998) finding that under their calibration of idiosyncratic risk, a real business cycle model with complete markets does a good job of approximating the prices and the aggregate allocation of a model with identical preferences and technology but in which only a single asset, physical capital, can be traded.

> **[Note 12]**　This result depends sensitively on how one specifies the left tail of the endowment distribution. Notice that if the minimum endowment $\bar s_1$ is set to zero, then the natural borrowing limit is zero. However, Huggett's calibration permits positive borrowing under the natural borrowing limit.

#### 18.10.3. Inside money or free banking interpretation

Huggett's can be viewed as a model of pure “inside money,” or of circulating private IOUs. Every person is a “banker” in this setting, being entitled to issue “notes” or evidences of indebtedness, subject to the debt limit (18.5.3). A household has issued more IOU notes of its own than it holds of those issued by others whenever $a_{t+1}<0$.

There are several ways to think about the “clearing” of notes imposed by equation (18.10.1). Here is one: In period $t$, trading occurs in subperiods as follows. First, households realize their $s_t$. Second, some households choose to set $a_{t+1}<a_t\leq 0$ by issuing new IOUs in the amount $-a_{t+1}+a_t$. Other households with $a_t<0$ may decide to set $a_{t+1}\geq 0$, meaning that they want to “redeem” their outstanding notes and possibly acquire notes issued by others. Third, households go to the market and exchange goods for notes. Fourth, notes are “cleared” or “netted out” in a centralized clearinghouse: positive holdings of notes issued by others are used to retire possibly negative initial holdings of one's own notes. If a person holds positive amounts of notes issued by others, some of these are used to retire any of his own notes outstanding. This clearing operation leaves each person with a particular $a_{t+1}$ to carry into the next period, with no owner of IOUs also being in the position of having some notes outstanding.

There are other ways to interpret the trading arrangement in terms of circulating notes that implement multilateral long-term lending among corresponding “banks”: notes issued by individual A and owned by B are “honored” or redeemed by individual C by being exchanged for goods.[13] In a different setting, Kocherlakota (1996b) and Kocherlakota and Wallace (1998) describe such trading mechanisms.

> **[Note 13]**　It is possible to tell versions of this story in which notes issued by one individual or group of individuals are “extinguished” by another.

Under the natural borrowing limit, we might think of this pure consumption loans or inside money model as a model of free banking. In the model, households' ability to issue IOUs is restrained only by the requirement that all loans be risk-free and of one period in duration. Later, we'll use the equilibrium allocation of this free banking model as a benchmark against which to judge the celebrated Friedman rule in a model with outside money and a severe borrowing limit.

We now tighten the borrowing limit enough to make room for some “outside money.”

#### 18.10.4. Bewley's basic model of fiat money

This version of the model is set up to generate a demand for fiat money, an inconvertible currency supplied in a fixed nominal amount by an entity outside the model called the government. Individuals can hold currency, but not issue it. To map the individual's problem into problem (18.3.1), we let $m_{t+1}/p=a_{t+1}$, $b=\phi=0$, where $m_{t+1}$ is the individual's holding of currency from $t$ to $t+1$, and $p$ is a constant price level. With a constant price level, $r=0$. With $b=\phi=0$, $\hat a_t=a_t$. Currency is the only asset that can be held. The fixed supply of currency is $M$. The condition for a stationary equilibrium is

$$Ea(0)=\frac{M}{p}. \tag{18.10.2}$$

This equation is to be solved for $p$. The equation states a version of the quantity theory of money.

Since $r=0$, we need some ad hoc borrowing constraint (i.e., $b<\infty$) to make this model have a stationary equilibrium. If we relax the borrowing constraint from $b=0$ to permit some borrowing (letting $b>0$), $Ea(r)$ shifts to the left, causing $Ea(0)$ to fall and the stationary price level to rise.

Let $\bar m=Ea(0,\phi=0)$ be the solution of equation (18.10.2) when $\phi=0$. Proposition 1 tells how to construct a set of stationary equilibria, indexed by $\phi\in(0,\bar m)$, which have identical allocations but different price levels. Given an initial stationary equilibrium with $\phi=0$ and a price level satisfying equation (18.10.2), we construct the equilibrium for $\phi\in(0,\bar m)$ by setting $\hat a_t$ for the new equilibrium equal to $\hat a_t$ for the old equilibrium for each person for each period.

This set of equilibria highlights how expanding the amount of “inside money,” by substituting for “outside” money, causes the value of outside money (currency) to fall. The construction also indicates that if we set $\phi>\bar m$, then there exists no stationary monetary equilibrium with a finite positive price level. For $\phi>\bar m$, $Ea(0)<0$, indicating a force for the interest rate to rise and for private IOUs to dominate currency in rate of return and to drive it out of the model.

This outcome leads us to consider proposals to get currency back into the model by paying interest on it. Before we do, let's consider some situations more often observed, where a government raises revenues by an inflation tax.

### 18.11. A model of seigniorage

The household side of the model is described in the previous section; we continue to summarize this in a stationary demand function $Ea(r)$. We suppose that $\phi=0$, so individuals cannot borrow. But now the government augments the nominal supply of currency over time to finance a fixed aggregate flow of real purchases $G$. The government budget constraint at $t\geq 0$ is

$$M_{t+1}=M_t+p_t G, \tag{18.11.1}$$

which for $t\geq 1$ can be expressed

$$\frac{M_{t+1}}{p_t}=\frac{M_t}{p_{t-1}}\left(\frac{p_{t-1}}{p_t}\right)+G.$$

We shall seek a stationary equilibrium with $\frac{p_{t-1}}{p_t}=(1+r)$ for $t\geq 1$ and $\frac{M_{t+1}}{p_t}=\bar a$ for $t\geq 0$. These guesses make the previous equation become

$$\bar a=\frac{G}{-r}. \tag{18.11.2}$$

For $G>0$, this is a rectangular hyperbola in the southeast quadrant. A stationary equilibrium value of $r$ is determined at an intersection of this curve with $Ea(r)$ (see Figure 18.11.1). Evidently, when $G>0$, an equilibrium net interest rate $r<0$; $-r$ can be regarded as an inflation tax. Notice that if there is one equilibrium net interest rate, there is typically more than one. This is a consequence of the Laffer curve present in this model.[14] Typically if a stationary equilibrium exists, there are at least two stationary inflation rates that finance the government budget. This conclusion follows from the fact that both curves in Figure 18.11.1 have positive slopes.

![Figure 18.11.1](../images/chapter18/fig18-11-1-two-stationary-rates.png)

*Figure 18.11.1: Two stationary equilibrium rates of return on currency that finance the constant government deficit G.*

After $r$ is determined, the initial price level can be determined by the time 0 version of the government budget constraint (18.11.1), namely,

$$\bar a=M_0/p_0+G.$$

> **[Note 14]**　A Laffer curve exists when government revenues from a tax are not a monotonic function of a tax rate.
