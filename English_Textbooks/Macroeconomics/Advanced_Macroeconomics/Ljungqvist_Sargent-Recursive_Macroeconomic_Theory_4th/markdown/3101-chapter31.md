---
title: "Chapter 31 Foundations of Aggregate Labor Supply"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1354–1367"
printed_pages: "1315–1328"
transcribed: "2026-12-24"
---

### 31.1. Introduction

The section 29.5 employment lotteries model for years served as the foundation of the high aggregate labor supply elasticity that generates big employment fluctuations in real business cycle models. In the original version of his Nobel prize lecture, Prescott (2005a) highlighted the central role of employment lotteries for real business cycle models when he asserted that “Rogerson’s aggregation result is every bit as important as the one giving rise to the aggregate production function.” But Prescott’s enthusiasm for employment lotteries has not been shared universally, especially by researchers who have studied labor market experiences of individual workers. For example, Browning, Hansen, and Heckman (1999) expressed doubts about the employment lotteries model when they asserted that “the employment allocation mechanism strains credibility and is at odds with the micro evidence on individual employment histories.” This chapter takes such criticisms of the employment lotteries to heart by investigating how the aggregate labor supply elasticity would be affected were we to replace employment lotteries and complete markets for consumption insurance with the incomplete markets arrangements that seem more natural to labor economists. This change reorients attention away from the fraction of its members that a representative family chooses to send to work at any moment, to *career lengths* chosen by individual workers who self-insure by saving and dissaving. We find that abandoning the employment lotteries coupled with complete consumption insurance claims trading assumed within many real business cycle models and replacing them with individual workers who self-insure by trading a risk-free bond does not by itself imperil that high aggregate labor supply elasticity championed by Prescott. The labor supply elasticity depends on whether shocks and government financed social security retirement schemes leave most workers on or off corners with respect to their retirement decisions, in a model of indivisible labor.

During the last half decade, macroeconomists have mostly abandoned employment lotteries in favor of ‘time-averaging’ and incomplete markets as an ‘aggregation’ theory for aggregate labor supply. This is undoubtedly a positive development because now researchers who may differ about the size of the aggregate labor supply elasticity can at least talk in terms of a common framework and can focus on their disagreements about the proper quantitative settings for a commonly agreed on set of parameters and constraints.

To convey these ideas, we build on an analysis of Ljungqvist and Sargent (2007), who in a particular continuous time model showed that the very same aggregate allocation and individual (expected) utilities that emerge from a Rogerson-style complete-market economy with employment lotteries are also attained in an incomplete-market economy without lotteries. In the Ljungqvist-Sargent setting, instead of trading probabilities of working at any point in time, agents choose fractions of their lifetimes to devote to work and use a credit market to smooth consumption across episodes of work and times of retirement.[1]

> **[Note 1]**　Larry Jones and Casey Mulligan anticipated aspects of this equivalence result. In the context of indivisible consumption goods, in the original 1988 version of his paper, Jones (2008) showed how timing could replace lotteries when there is no discounting. In the 2008 published version of his paper, he extended the analysis to cover the case of discounting. In comparing an indivisible-labor complete-market model and a representative-agent model with divisible labor, Mulligan (2001) suggested that the elimination of employment lotteries and complete markets for consumption claims from the former model might not make much of a quantitative difference; “The smallest labor supply decision has an infinitesimal effect on lifetime consumption and the marginal utility of wealth in the [divisible-labor] model, and a small-but-larger-than-infinitesimal effect on the marginal utility of wealth in the [indivisible-labor] model – as long as the effect on lifetime consumption is a small fraction of lifetime income or the marginal utility of wealth does not diminish too rapidly.” However, as we shall learn later in this chapter, these qualifications vanish when time is continuous, as well as for infinitely-lived agents in discrete time. As a discussant of Ljungqvist and Sargent (2007), Prescott (2007) endorsed their incomplete markets, career length model as a model of aggregate labor supply. In addition, he reduced his previous stress on the employment lotteries model by adding a new section, “The life cycle and labor indivisibility,” to the final version of his Nobel lecture published in America (Prescott 2006).

This chapter studies how two camps of researchers, namely, those who champion high and low labor supply elasticities, respectively, both came to adopt the same theoretical framework.[2] The first part of the chapter revisits equivalence results between an employment lotteries model and a time-averaging model, then pursues various extensions to the time-averaging setup as a model of career length determination. The second half of the chapter retraces the steps that led Chang and Kim’s (2007) to discover a high labor supply elasticity in simulations of a Bewley with incomplete markets and indivisible labor. Chang and Kim’s agents optimally alternate between periods of work and leisure (they ‘time average’) to allocate consumption and leisure over their infinite lifespans. The chapter concludes by studying how Ljungqvist and Sargent’s (2007) equivalence result in continuous time with finitely-lived agents extends to a deterministic version of Chang and Kim’s (2007) discrete-time growth model inhabited by infinitely-lived agents.

> **[Note 2]**　This is the theme of Ljungqvist and Sargent (2011).

### 31.2. Equivalent allocations

Following Ljungqvist and Sargent (2007), consider an agent who lives in continuous time with a deterministic lifespan of unit length, and lifetime preferences given by

$$\int_{0}^{1} e^{-\rho t}\left[u(c_t)-v(n_t)\right]dt, \tag{31.2.1}$$

where $c_t \geq 0$ and $n_t \in \{0,1\}$ are consumption and labor supply at time $t$, respectively, and $\rho$ is his subjective discount rate. That $n_t \in \{0,1\}$ asserts that labor supply is indivisible. The instantaneous utility function over consumption, $u(c)$, is strictly increasing, strictly concave, and twice continuously differentiable. Since labor is indivisible, we need to specify only two points for the disutility of work $v(n)$, so we normalize $v(0)=0$ and let $v(1)=B>0$.

Until section 31.8, we assume a given wage rate $w$ and a given interest rate $r=\rho$.

#### 31.2.1. Choosing career length

At each point in time, an agent can work at a wage rate $w$ and can save or dissave at an interest rate $r$. An agent’s asset holdings at time $t$ are denoted by $a_t$ and its time derivative by $\dot{a}_t$. Initial assets are assumed to be zero, $a_0=0$, and the budget constraint at time $t$ is

$$\dot{a}_t = ra_t + wn_t - c_t, \tag{31.2.2}$$

with a terminal condition $a_1 \geq 0$. This is a no-Ponzi scheme condition.

To solve the agent’s optimization problem, we formulate the current-value Hamiltonian

$$H_t = u(c_t) - Bn_t + \lambda_t\left[ra_t + wn_t - c_t\right], \tag{31.2.3}$$

where $\lambda_t$ is the multiplier on constraint (31.2.2). It is called the costate variable associated with the state variable $a_t$. First-order conditions with respect to $c_t$ and $n_t$, respectively, are:

$$u'(c_t) - \lambda_t = 0, \tag{31.2.4a}$$

$$-B + \lambda_t w \begin{cases} < 0 & \text{if } n_t=0; \\ = 0 & \text{if indifferent to } n_t \in \{0,1\}; \\ > 0 & \text{if } n_t=1. \end{cases} \tag{31.2.4b}$$

Furthermore, the costate variable obeys the differential equation

$$\dot{\lambda}_t = \lambda_t\rho - \frac{\partial H_t}{\partial a_t} = \lambda_t[\rho-r]. \tag{31.2.5}$$

When $r=\rho$, Ljungqvist and Sargent (2007) show that the solution to this optimization problem yields the same lifetime utility as if the agent had access to employment lotteries and complete insurance markets (including consumption claims that are contingent on lottery outcomes). First, we note from equation (31.2.5) that when $r=\rho$ the costate variable is constant over time and hence, by equation (31.2.4a), the optimal consumption stream is constant over time, $c_t=\bar{c}$. Then after invoking optimality condition (31.2.4b), there are three possible cases with respect to the agent’s lifetime labor supply,

$$-B + u'(\bar{c})w \begin{cases} < 0 & \text{Case 1: } n_t=0 \text{ for all } t; \\ = 0 & \text{Case 2: indifference to } n_t \in \{0,1\} \text{ at any particular instance in time;} \\ > 0 & \text{Case 3: } n_t=1 \text{ for all } t. \end{cases} \tag{31.2.6}$$

These three cases stand as analogues to the three cases in the section 29.5 static model with employment lotteries. The agent finds it optimal never to work and always to work in the first and third case, respectively. The interesting case is the intermediate one in which the agent is indifferent between work and leisure at any particular instance in time. At such an interior solution for lifetime labor supply, optimality condition (31.2.6) at equality determines the optimal constant consumption stream,

$$u'(\bar{c}) = \frac{B}{w}. \tag{31.2.7}$$

Evidently, this is the counterpart to the consumption outcome in the employment lottery model. When utility is logarithmic in consumption, the optimal consumption level in expression (31.2.7) becomes

$$\bar{c} = \frac{w}{B}, \qquad \text{if } u(c)=\log(c). \tag{31.2.8}$$

While the agent is indifferent between work and leisure at any particular instance in time, he cares about the integral of his work over his lifetime. His lifetime labor supply is determined by the agent’s present-value budget constraint at equality when financing the optimal constant consumption stream in expression (31.2.7). The present-value budget constraint is obtained from budget constraint (31.2.2), and the initial and terminal conditions for asset holdings, $a_0=a_1=0$:

$$w\int_{0}^{1}e^{-rt}n_t\,dt = \bar{c}\int_{0}^{1}e^{-rt}dt. \tag{31.2.9}$$

Thus, the optimal plan has the agent working a fraction of his lifetime, where the associated present value of labor income is given by expression (31.2.9). Many streams of lifetime labor supply yield the same present value of labor income in expression (31.2.9). The agent is indifferent among such alternative lifetime labor profiles because constancy of the associated present value of labor income implies constancy of the associated lifetime disutility of work in preference specification (31.2.1) when $\rho=r$. Hence, the agent is indeed indifferent about when he supplies his labor, as we also inferred from the second case of (31.2.6).

In subsequent sections 31.3–31.7, we will assume that $r=\rho=0$, i.e., no discounting. Under that assumption, the optimal fraction of a lifetime devoted to work, as given by present-value budget constraint (31.2.9), is the same regardless of when the agent supplies his labor,

$$T \equiv \int_{0}^{1} n_t\,dt = \frac{\bar{c}}{w}, \tag{31.2.10}$$

where $T$ denotes an agent’s choice of career length. When utility is logarithmic in consumption, equations (31.2.8) and (31.2.10) determine the optimal career length at an interior solution,

$$T = \frac{1}{B}, \qquad \text{if } u(c)=\log(c); \tag{31.2.11}$$

where for an interior solution we require that $B \geq 1$.

Next, we confirm that a corresponding employment lottery model yields the same (expected) lifetime utility to an agent and support the same set of aggregate allocations, i.e., the introduction of lotteries and complete consumption insurance does not matter in this economy.

#### 31.2.2. Employment lotteries

Consider a continuum $j \in [0,1]$ of ex ante identical agents like those in section 31.2.1. When markets are complete and there are employment lotteries to overcome the nonconvexity in labor supply, a decentralized market equilibrium is the solution to a planner problem, in which the planner weights are equal across all the ex ante identical agents. The planner chooses a consumption and employment allocation $c_{jt} \geq 0$, $n_{jt} \in \{0,1\}$ to maximize

$$\int_{0}^{1}\int_{0}^{1} e^{-\rho t}\left[u(c_{jt})-Bn_{jt}\right]dt\,dj \tag{31.2.12}$$

subject to

$$\int_{0}^{1}\int_{0}^{1} e^{-rt}\left[wn_{jt}-c_{jt}\right]dt\,dj \geq 0. \tag{31.2.13}$$

Here the planner can borrow and lend at the rate $r$ and send agents to work to earn the wage $w$.

The strict concavity of the utility function $u(\cdot)$ and our assumption that $r=\rho$ imply that the planner sets a constant consumption level across agents and across time, $c_{jt}=\bar{c}$ for all $j$ and $t$. The planner exposes each agent at time $t$ to a lottery that sends him to work with probability $\psi_t \in [0,1]$. The planner chooses $\bar{c}$ and $\psi_t$ to maximize

$$\int_{0}^{1} e^{-\rho t}\left[u(\bar{c})-B\psi_t\right]dt \tag{31.2.14}$$

subject to

$$\int_{0}^{1} e^{-rt}\left[w\psi_t-\bar{c}\right]dt \geq 0. \tag{31.2.15}$$

This problem resembles the ‘time averaging’ problem of a single agent in section 31.2.1. At an interior solution, the optimal constant consumption stream is once again given by equation (31.2.7), $u'(\bar{c})=B/w$. A multitude of employment lotteries can satisfy present-value budget constraint (31.2.15) to finance the optimal consumption choice. Agents would be indifferent among all of those alternative lottery designs. As before, identical present values of labor income for any two labor supply schemes imply identical (expected) lifetime disutilities of work for those two schemes since $\rho=r$.[3]

> **[Note 3]**　For example, at the beginning of time, the planner can randomize over a constant fraction of agents $\bar{\psi}$ who are assigned to work for every $t \in [0,1]$, and a fraction $1-\bar{\psi}$ who are asked to specialize in leisure, where $\bar{\psi}$ is chosen to satisfy the planner’s intertemporal budget constraint (31.2.15). An alternative arrangement would be, at each time $t \in [0,1]$, the planner runs a lottery that sends a time invariant fraction $\bar{\psi}$ to work and a fraction $1-\bar{\psi}$ to leisure. Agents are indifferent between these alternative lottery designs since they yield the same expected lifetime disutility of work.

This argument suffices to establish the equivalence of aggregate allocations and expected utilities between the incomplete-market economy in section 31.2.1 and the employment-lotteries, complete-market economy of the present section. An agent’s optimal consumption is uniquely determined and identical across the two economies. For a given present-value of aggregate consumption, the same aggregate present-value of labor income can be attained with a multitude of intertemporal allocations for the aggregate measure of employed agents. Each of those alternative aggregate allocations is associated with either an incomplete-market economy where individual agents engage in time averaging or a complete-market economy with one of a variety of appropriate lottery designs. Since an agent’s expected disutility of work is the same under the alternative implementations, it follows that an agent’s expected utility is the same in the two economies.

### 31.3. Taxation and social security

We study taxation and social security in a continuous-time overlapping generations model. At each instance in time, there is a constant measure of newborn ex ante identical agents like those in section 31.2.1 entering the economy. Thus, the economy’s population and age structure stay constant over time. Our focus is not on the determination of intertemporal prices in this overlapping generations environment with its possible dynamic inefficiencies (see chapter 9), so we retain our small open economy assumption of an exogenously given interest rate, which also implies a given wage rate if the economy’s production technology is constant returns to scale in labor and capital.[4]

> **[Note 4]**　In the case of a constant-returns-to-scale Cobb-Douglas production function, equation (31.8.5b) shows how the interest rate in international capital markets determines the capital-labor ratio in a small open economy, which in turn determines the wage rate in (31.8.5a).

We assume that utility is logarithmic in consumption, $u(c)=\log(c)$, and that there is no discounting, $r=\rho=0$. The assumption of no discounting is inessential for most of our results, and where it matters we will take note. The analytical convenience is that the optimal career length is uniquely determined and does not depend on the timing of an agent’s lifetime labor supply, as shown in expressions (31.2.10) and (31.2.11).

As emphasized by Prescott (2005), if labor income is taxed and tax revenues are handed back lump sum to agents, a model with indivisible labor and employment lotteries exhibits a large labor supply elasticity. Under the equivalence result in section 31.2, we follow Ljungqvist and Sargent (2007) and demonstrate that the same high labor supply elasticity arises in the incomplete-market model where career lengths rather than the odds of working in employment lotteries are shortened in response to such a tax system.

In the spirit of Ljungqvist and Sargent (2012), we offer a qualification to the high labor supply elasticity in a model of lifetime labor supply. When a government program such as social security is associated with a large implicit tax on working beyond an official retirement age, there might not be much of an effect of taxation on career length for those agents who could be at a corner solution, strictly preferring to retire at the official retirement age.

#### 31.3.1. Taxation

If labor income is taxed at rate $\tau \in [0,1)$ and tax revenues are not returned to agents as transfers in any form, there would be no effect on labor supply, for the same reason that equilibrium career length (31.2.11) does not depend on the level of the wage $w$. The reason is that income and substitution effects cancel with variations in the net-of-tax wage rate under the assumption that preferences are consistent with balanced growth. But if instead all tax receipts are rebated lump sum to agents, the labor supply elasticity will be large.

Let $x$ be the present value of lump-sum transfers that each agent receives over his lifetime, as determined by the government budget constraint

$$\tau w T^{*} = x, \tag{31.3.1}$$

where $T^{*}$ is the equilibrium career length. Note that given a zero interest rate and a lifetime of unit length, $x$ is the instant-by-instant per capita lump-sum transfer that satisfies the government’s static budget constraint (31.3.1) as well as the present value of total lump-sum transfers paid to an agent over his lifetime.

As in section 31.2.1, an agent again chooses a unique constant consumption $\bar{c}$, and is indifferent among alternative labor supply paths that yield the particular present value of income that is required to finance his consumption choice. Under the present assumption of no discounting, all of those alternative labor supply paths have the same career length, i.e, the same fraction of an agent’s lifetime devoted to work, $T=\int_{0}^{1}n_t\,dt$. Hence, an agent’s optimization problem becomes

$$\max_{\bar{c},T}\left\{\log(\bar{c})-BT\right\} \tag{31.3.2}$$

subject to

$$\bar{c} \leq (1-\tau)wT+x, \tag{31.3.3}$$

$$\bar{c} \geq 0,\;\; T \in [0,1].$$

Substitute budget constraint (31.3.3) into the objective function of (31.3.2), then compute a first-order condition with respect to career length at an interior solution,

$$\frac{(1-\tau)w}{(1-\tau)wT+x} - B = 0. \tag{31.3.4}$$

Substituting (31.3.1) into first-order condition (31.3.4) shows that equilibrium career length is

$$T^{*}(\tau) \equiv \frac{1-\tau}{B}. \tag{31.3.5}$$

We conclude that lifetime labor supply is highly elastic when labor is indivisible. According to expression (31.3.5), the elasticity of lifetime labor supply with respect to the net-of-tax rate $(1-\tau)$ is equal to one.

The reader can verify that a model with employment lotteries yield the same equilibrium consumption and the same (expected) lifetime utility of an agent. For example, we can adopt the first example of a lottery design in footnote 3, where the planner for each cohort of newborn agents, administers a lifetime employment lottery once and for all at the beginning of life that assigns a fraction $\psi \in [0,1]$ of agents to work always and a fraction $1-\psi$ always to enjoy leisure. This planner problem is identical to the time averaging planning problem above, provided that we replace the choice variable $T$ by $\psi$.

#### 31.3.2. Social security

Instead of returning tax receipts lump sum to agents as in section 31.3.1, we now assume that all revenues are used to finance a social security system in which agents are eligible to retire and collect benefits after an official retirement age $R$. All labor earnings are subject to a flat rate social security tax $\tau \in (0,1)$. Benefits after the agent’s chosen retirement date $T$, which may or may not equal $R$, equal a replacement rate $\rho$ times a worker’s average earnings, i.e., $\rho$ times the wage rate $w$. Agents who choose to retire after $R$ collect no benefits until they actually retire.

To construct an equilibrium, we set the two parameters $R$ and $\tau$ of the social security system, and then solve residually for a replacement rate $\rho$ that is consistent with a balanced government budget. At an equilibrium career length $\tilde{T}$, the government budget constraint is

$$\tau w\tilde{T} = \left(1-\max\{R,\tilde{T}\}\right)\rho w, \tag{31.3.6}$$

where the left side is tax revenues and the right side is social security benefits. The first (second) argument of the max operator presumes an equilibrium outcome in which workers retire before (after) the official retirement age. Note that the unit length of a lifetime implies that an age interval corresponds both to a fraction of an agent’s lifetime and also to a fraction of the population within that age interval at any point in time. From budget constraint (31.3.6) we can solve for the replacement rate,

$$\rho = \frac{\tau\tilde{T}}{1-\max\{R,\tilde{T}\}}. \tag{31.3.7}$$

An agent’s optimal career length solves

$$\max_{T\in[0,1]}\left\{\log\left[(1-\tau)wT+\rho w\min\{1-R,\,1-T\}\right]-BT\right\}, \tag{31.3.8}$$

where we have substituted the agent’s budget constraint into the utility function, and the arguments of the min operator appear in the same order as in the max operator of (31.3.6), i.e., the first (second) argument refers to the case when the agent chooses to work shorter (longer) than the official retirement age.

**Case with $\tilde{T} \leq R$**

In the case of an optimal career length $T \leq R$, the first-order condition of (31.3.8) at an interior solution (with respect to $T \leq R$) becomes

$$\frac{(1-\tau)w}{(1-\tau)wT+\rho w(1-R)} - B = 0. \tag{31.3.9}$$

By government budget balance in (31.3.7), $\rho=\tau\tilde{T}/(1-R)$, which can be substituted into (31.3.9) to yield an expression for equilibrium career length,

$$\tilde{T} = \frac{1-\tau}{B} \equiv T^{+}(\tau). \tag{31.3.10}$$

**Case with $\tilde{T} \geq R$**

In the case of an optimal career length $T \geq R$, the first-order condition of (31.3.8) at an interior solution (with respect to $T \geq R$) becomes

$$\frac{(1-\tau)w-\rho w}{(1-\tau)wT+\rho w(1-T)} - B \geq 0, \tag{31.3.11}$$

which holds with equality except under a binding corner solution with $T=1$. However, such a corner solution can be ruled out as an equilibrium outcome because government budget balance in (31.3.7) would imply that the replacement rate goes to infinity; hence, it must be optimal for a worker to retire prior to the end of his lifetime. After substituting $\rho=\tau\tilde{T}/(1-\tilde{T})$ into the denominator of (31.3.11) at equality, we obtain an expression for equilibrium career length

$$\tilde{T} = \frac{1-\tau-\rho}{B} = \frac{1-\frac{\tau}{1-\tilde{T}}}{B}, \tag{31.3.12}$$

where the second equality follows when we also substitute out for the second appearance of $\rho$.

Expression (31.3.12) can be rearranged to become

$$B\tilde{T}^{2}-(1+B)\tilde{T}+1-\tau = 0. \tag{31.3.13}$$

The smaller root of this quadratic equation determines equilibrium career length:

$$\tilde{T} = \frac{1+B-\sqrt{(1+B)^{2}-4B(1-\tau)}}{2B} \equiv T^{-}(\tau), \tag{31.3.14}$$

where $\tilde{T}^{-}(0)=1/B$; $T^{-}(\tau)$ decreases monotonically to zero as $\tau$ goes to one.[5]

> **[Note 5]**　After setting $\tau=0$ in quadratic equation (31.3.13), the two roots are
>
> $$\frac{1+B\pm\sqrt{1+2B+B^{2}-4B}}{2B} = \frac{1+B\pm\sqrt{(1-B)^{2}}}{2B} = \frac{1+B\pm|1-B|}{2B} = \frac{1+B\pm(B-1)}{2B} = \left(1,\frac{1}{B}\right),$$
>
> where we have invoked our parameter restriction $B \geq 1$ to evaluate the absolute value of $|1-B|=B-1$. The smaller root constitutes the equilibrium career length since it agrees with the agent’s choice in (31.2.11).

From equation (31.3.10) that defines $T^{+}(\tau)$ and from equation (31.3.12) that implicitly defines $T^{-}(\tau)$, it follows immediately that $T^{+}(\tau)>T^{-}(\tau)$ for $\tau \in (0,1)$. We can now state a proposition that describes how the retirement age $\tilde{T}$ chosen in equilibrium depends on the official social security retirement age.

PROPOSITION: Given an official retirement age $R \in (0,1)$ and a tax rate $\tau \in (0,1)$, the equilibrium career length $\tilde{T}(R,\tau)$ is unique and given by

i) if $R \leq T^{-}(\tau)$, then $\tilde{T}(R,\tau)=T^{-}(\tau)$ (retire *after* the official retirement age);

ii) if $R \geq T^{+}(\tau)$, then $\tilde{T}(R,\tau)=T^{+}(\tau)$ (retire *before* the official retirement age);

iii) otherwise, $\tilde{T}(R,\tau)=R$ (retire *at* the official retirement age).

Given $R=0.6$, the solid curve in Figure 31.3.1 displays equilibrium career length as a function of $\tau$. Within a range of tax rates between 16–40 percent, equilibrium career length does not respond to changes in the tax rate because agents are at a corner solution and strictly prefer to retire at the official retirement age $R$. Away from that corner, career length is highly sensitive to the social security tax rate $\tau$ in Figure 31.3.1.

![Figure 31.3.1](../images/chapter31/fig31-3-1-social-security.png)

*Figure 31.3.1: Social security. Solid curve depicts equilibrium career length as a function of a social security tax rate $\tau$, given an official retirement age $R=0.6$. At low (high) tax rates, $\tau<0.16$ ($\tau>0.40$), an agent retires after (before) the official retirement age, where the actual retirement age lies along the curve $T^{-}(\tau)$ ($T^{+}(\tau)$), given a disutility of work $B=1$.*

When an equilibrium has agents retiring before the official retirement age, $R>\tilde{T}=T^{+}(\tau)$, equilibrium career length (31.3.10) is identical to outcome (31.3.5) under the Prescott tax system. The reasons are that (a) under our assumption that average earnings alone determine the replacement rate without regard to career length, agents regard their social security contributions purely as a tax and perceive no extra benefits accruing to them from paying it, while (b) the present value of future social security payments operates like a lump sum transfer when optimal career length falls short of the official retirement age. The sensitivity of career length to social security taxation is even larger in an equilibrium that has agents retiring after the official retirement age, $R<\tilde{T}=T^{-}(\tau)$, because the marginal decision about career length is then also distorted by the loss of benefits incurred from working beyond the official retirement age, as shown by the first equality in expression (31.3.12).
