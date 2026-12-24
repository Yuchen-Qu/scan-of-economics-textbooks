---
title: "Chapter 29 Equilibrium Search, Matching, and Lotteries"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1273–1287"
printed_pages: "1234–1248"
transcribed: "2026-12-24"
---

### 29.7. Employment effects of layoff taxes

The models of employment determination in this chapter can be used to address the question, how do layoff taxes affect an economy's employment? Hopenhayn and Rogerson (1993) apply the model of employment lotteries to this very question and conclude that a layoff tax would reduce the level of employment. Mortensen and Pissarides (1999b) reach the opposite conclusion in a matching model. We will here examine these results by scrutinizing the economic forces at work in different frameworks. The purpose is both to gain further insights into the workings of our theoretical models and to learn about possible effects of layoff taxes.[7]

Common features of many analyses of layoff taxes are as follows: The productivity of a job evolves according to a Markov process, and a bad enough realization triggers a layoff. The government imposes a tax $\tau$ on each layoff.

The tax revenues are handed back as equal lump-sum transfers to all agents, denoted by $T$ per capita.

Here, we assume the simplest possible Markov process for productivities. A new job has productivity $p_0$. In all future periods, with probability $\xi$, the worker keeps the productivity from last period, and with probability $1-\xi$, the worker draws a new productivity from a distribution $G(p)$.

In our numerical examples, the model period is 2 weeks, and the assumption that $\beta = 0.9985$ then implies an annual real interest rate of 4 percent. The initial productivity of a new job is $p_0 = 0.5$, and $G(p)$ is taken to be a uniform distribution on the unit interval. An employed worker draws a new productivity on average once every two years when we set $\xi = 0.98$.

#### 29.7.1. A model of employment lotteries with layoff taxes

In a model of employment lotteries, a market-clearing wage $w$ equates the demand and supply of labor. The constant-returns-to-scale technology implies that this wage is determined from the supply side, as follows. At the beginning of a period, let $V(p)$ be the firm's value of an employee with productivity $p$:

$$V(p) = \max\left\{ p - w + \beta\left[\xi V(p) + (1-\xi)\int V(p')\,dG(p')\right] - \tau \right\}, \tag{29.7.1}$$

Given a value of $w$, the solution to this Bellman equation is a reservation productivity $\bar p$. If there exists an equilibrium with strictly positive employment, the equilibrium wage must be such that new hires exactly break even, so that

$$V(p_0) = p_0 - w + \beta\left[\xi V(p_0) + (1-\xi)\int V(p')\,dG(p')\right] = 0$$

$$\Rightarrow w = p_0 + \beta(1-\xi)\tilde{V}, \tag{29.7.2}$$

where $\tilde{V} \equiv \int V(p')\,dG(p')$.

To compute $\tilde{V}$, we first look at the value of $V(p)$ when $p \geq \bar p$,

$$V(p)\big|_{p\geq\bar p} = p - w + \beta\left[\xi V(p) + (1-\xi)\tilde{V}\right]$$

$$= p - w + \beta\xi\left\{p - w + \beta\left[\xi V(p) + (1-\xi)\tilde{V}\right]\right\} + \beta(1-\xi)\tilde{V}$$

$$= (1+\beta\xi)\left[p - w + \beta(1-\xi)\tilde{V}\right] + \beta^2\xi^2 V(p)$$

$$= \frac{p - w + \beta(1-\xi)\tilde{V}}{1-\beta\xi} = \frac{p - p_0}{1-\beta\xi}, \tag{29.7.3}$$

where the first equalities are obtained through successive substitutions of $V(p)$, and the last equality incorporates equation (29.7.2). We can then use equation (29.7.3) to find an expression for $\tilde{V}$,

$$\tilde{V} = \int_{-\infty}^{\bar p} -\tau\,dG(p) + \int_{\bar p}^{\infty} V(p)\,dG(p) = -\tau G(\bar p) + \int_{\bar p}^{\infty}\frac{p - p_0}{1-\beta\xi}\,dG(p). \tag{29.7.4}$$

From Bellman equation (29.7.1), the reservation productivity satisfies

$$\bar p - w + \beta\left[\xi V(\bar p) + (1-\xi)\tilde{V}\right] = -\tau.$$

After imposing equation (29.7.2) and $V(\bar p) = -\tau$, we find

$$\bar p = p_0 - (1-\beta\xi)\tau \equiv \bar p(\tau). \tag{29.7.5}$$

Equations (29.7.5), (29.7.4), and (29.7.2) can be used to solve for the equilibrium wage $w = w(\tau)$.

In a stationary equilibrium, let $\mu$ be the mass of new jobs created in every period. The mass of jobs with productivity $p_0$ that have not yet experienced a new productivity draw can then be expressed as

$$\mu\sum_{i=0}^{\infty}\xi^i = \frac{\mu}{1-\xi}, \tag{29.7.6}$$

and the mass of jobs that have experienced a new productivity draw and are still operating is given by

$$\sum_{i=0}^{\infty}\xi^i \mu(1-\xi)\left[1-G(\bar p)\right]\sum_{j=0}^{\infty}\left\{\xi + (1-\xi)\left[1-G(\bar p)\right]\right\}^j = \frac{\mu}{1-\xi}\frac{1-G(\bar p)}{G(\bar p)}. \tag{29.7.7}$$

After equating the sum of these two kinds of jobs to $N$ (which we use to denote the total mass of all jobs), we get the following steady-state relationship:

$$\mu = N G(\bar p)(1-\xi). \tag{29.7.8}$$

The firms generate aggregate profits $\Pi$. These profits are here computed gross of aggregate layoff taxes, i.e., $\Pi + T$. (Recall that the government hands back layoff tax revenues to the representative agent as a lump-sum transfer $T$.) Using the masses of jobs in expressions (29.7.6) and (29.7.7), we have

$$\Pi + T = \frac{\mu}{1-\xi}(p_0-w) + \frac{\mu}{1-\xi}\frac{1-G(\bar p)}{G(\bar p)}\int_{\bar p}^{\infty}\frac{p-w}{1-G(\bar p)}\,dG(p) = N\left[G(\bar p)(p_0-w) + \int_{\bar p}^{\infty}(p-w)\,dG(p)\right], \tag{29.7.9}$$

where the last inequality invokes relationship (29.7.8).

In a stationary equilibrium with wage $w$ and a gross interest rate $1/\beta$, the representative agent's optimization problem reduces to the static problem:

$$\max_{c,\psi} u(c) - \psi A, \quad \text{subject to } c \leq \psi w + \Pi + T,\; c \geq 0,\; \psi \in [0,1], \tag{29.7.10}$$

where the profits $\Pi$ and the lump-sum transfer $T$ are taken as given by the agents.[8] We let $\psi^*$ denote the optimally chosen probability of working. It is equal to $N$ in equilibrium; the corresponding optimal consumption level is

$$c^* = Nw + \Pi + T = N\left[G(\bar p)p_0 + \int_{\bar p}^{\infty}p\,dG(p)\right], \tag{29.7.11}$$

where we have invoked expression (29.7.9). Hence, the steady-state expected lifetime utility of an agent before seeing the outcome of any employment lottery is equal to

$$\sum_{t=0}^{\infty}\beta^t\left[u(c^*) - \psi^* A\right].$$

Following Hopenhayn and Rogerson (1993), the preference specification is $u(c) = \log(c)$ and the disutility of work is calibrated to match an employment to population ratio equal to 0.6, which leads us to choose $A = 1.6$. Figures 29.7.1–29.7.5 show how equilibrium outcomes vary with the layoff tax. The curves labelled $L$ pertain to the model of employment lotteries. As derived in equation (29.7.5), the reservation productivity in Figure 29.7.1 falls when it becomes more costly to lay off workers. Figure 29.7.2 shows how the decrease in number of layoffs is outweighed by the higher tax per layoff, so total layoff taxes as a fraction of GNP increase over almost the whole range. Figure 29.7.3 reveals changing job prospects, where the probability of working falls with a higher layoff tax (which is equivalent to falling employment in a model of employment lotteries). The welfare loss associated with a layoff tax is depicted in Figure 29.7.4 as the amount of consumption that an agent would be willing to give up in exchange for a steady state with no layoff tax, and the “willingness to pay” is expressed as a fraction of per capita consumption at a zero layoff tax.

Figure 29.7.5 reproduces Hopenhayn and Rogerson's (1993) result that employment falls with a higher layoff tax (except at the highest layoff taxes). Intuitively, from a private perspective, a higher layoff tax is like a deterioration in the production technology; the optimal change in the agents' employment lotteries will therefore depend on the strength of the substitution effect versus the income effect. The income effect is largely mitigated by the government's lump-sum transfer of the tax revenues back to the private economy. Thus, layoff taxes in models of employment lotteries have strong negative employment implications that are caused by substituting leisure for work. Formally, the logarithmic preference specification gives rise to an optimal choice of the probability of working, which is equal to the employment outcome, as given by

$$\psi^* = \frac{1}{A} - \frac{T+\Pi}{w}. \tag{29.7.12}$$

The precise employment effect here is driven by profit flows from firms gross of layoff taxes expressed in terms of the wage rate. Since these profits are to a large extent generated in order to pay for firms' future layoff taxes, a higher layoff tax tends to increase the accumulation of such funds with a corresponding negative effect on the optimal choice of employment.

*Negative employment effect of layoff taxes, when evaluated at $\tau = 0$.*

Under the assumption that $p_0 = 1$, i.e., the initial productivity of a new job is equal to the upper support of the uniform distribution $G(p)$ on the unit interval $[0,1]$, we will show that the derivative of equilibrium employment is strictly negative with respect to the layoff tax when evaluated at $\tau = 0$.

Expressions (29.7.4) and (29.7.9) can then be evaluated as follows:

$$\tilde{V} = -\tau\bar p + \left[\frac{1+\bar p}{2}-1\right]\frac{1-\bar p}{1-\beta\xi}, \tag{29.7.13}$$

and

$$\Pi + T = N\left[\bar p + (1-\bar p)\frac{1+\bar p}{2} - w\right]. \tag{29.7.14}$$

From equations (29.7.2) and (29.7.13),

$$w = 1 + \beta(1-\xi)\left[-\tau\bar p - \frac{(1-\bar p)^2}{2(1-\beta\xi)}\right],$$

and after substituting for $\bar p$ from (29.7.5)

$$w = 1 - \beta(1-\xi)\tau\left[1-\frac{(1-\beta\xi)\tau}{2}\right] \equiv w(\tau). \tag{29.7.15}$$

By substituting (29.7.14) into (29.7.12) and using expressions (29.7.5) and (29.7.15), we arrive at an equilibrium expression for $N$,

$$N(\tau) = \frac{2w(\tau)}{A\left[2\bar p(\tau) + 1 - \bar p(\tau)^2\right]}$$

with its derivative

$$\frac{dN(\tau)}{d\tau} = \frac{-2\beta(1-\xi)\bar p(\tau)\left[2\bar p(\tau)+1-\bar p(\tau)^2\right] + 4(1-\beta\xi)\left[1-\bar p(\tau)\right]w(\tau)}{A\left[2\bar p(\tau)+1-\bar p(\tau)^2\right]^2}.$$

Evaluating the derivative at $\tau = 0$, where $\bar p(0) = p_0 = 1$, we have

$$\left.\frac{dN(\tau)}{d\tau}\right|_{\tau=0} = \frac{-\beta(1-\xi)}{A} < 0.$$

This states that in general equilibrium, employment falls in response to the introduction of a layoff tax in our employment lottery model.

![Figure 29.7.1](../images/chapter29/fig29-7-1-reservation-productivity.png)

*Figure 29.7.1: Reservation productivity for different values of the layoff tax.*

![Figure 29.7.2](../images/chapter29/fig29-7-2-layoff-taxes-gnp.png)

*Figure 29.7.2: Total layoff taxes as a fraction of GNP for different values of the layoff tax.*

![Figure 29.7.3](../images/chapter29/fig29-7-3-probability-working.png)

*Figure 29.7.3: Probability of working in the model with employment lotteries and probability of finding a job within 10 weeks in the other models, for different values of the layoff tax.*

![Figure 29.7.4](../images/chapter29/fig29-7-4-welfare-loss.png)

*Figure 29.7.4: A job finder's welfare loss due to the presence of a layoff tax, computed as a fraction of per capita consumption at a zero layoff tax.*

![Figure 29.7.5](../images/chapter29/fig29-7-5-employment-index.png)

*Figure 29.7.5: Employment index for different values of the layoff tax. The index is equal to 1 at a zero layoff tax.*

#### 29.7.2. An island model with layoff taxes

To stay with the described technology in an island framework, let each job represent a separate island, and an agent moving to a new island experiences productivity $p_0$. We retain the feature that every agent bears the direct consequences of his decisions. He receives his marginal product $p$ when working and incurs the layoff tax $\tau$ if leaving his island. The Bellman equation can then be written as

$$V(p) = \max\left\{ p - z + \beta\left[\xi V(p) + (1-\xi)\int V(p')\,dG(p')\right] - \tau + \beta^T V(p_0) \right\}, \tag{29.7.16}$$

where $z$ is the forgone utility of leisure when working and $T$ is the number of periods it takes to move to another island.[9] The solution to this equation is a reservation productivity $\bar p$.

If there exists an equilibrium with agents working, we must have

$$V(p_0) = p_0 - z + \beta\left[\xi V(p_0) + (1-\xi)\int V(p')\,dG(p')\right]$$

$$\Rightarrow \beta(1-\xi)\tilde{V} = (1-\beta\xi)V(p_0) + z - p_0, \tag{29.7.17}$$

where $\tilde{V} \equiv \int V(p')\,dG(p')$.

If the equilibrium entails agents moving between islands, the reservation productivity, by equation (29.7.16), satisfies

$$\bar p - z + \beta\left[\xi V(\bar p) + (1-\xi)\tilde{V}\right] = -\tau + \beta^T V(p_0),$$

and, after imposing equation (29.7.17) and $V(\bar p) = -\tau + \beta^T V(p_0)$,

$$\bar p = p_0 - (1-\beta\xi)\left[\tau + (1-\beta^T)V(p_0)\right]. \tag{29.7.18}$$

Note that if agents could move instantaneously between islands, $T = 0$, the reservation productivity would be the same as in the model of employment lotteries, given by equation (29.7.5).

A higher layoff tax also reduces the reservation productivity in the island model; that is, an increase in $\tau$ outweighs the drop in the second term in square brackets in equation (29.7.18). For a formal proof, let us make explicit that the value function and the reservation productivity are functions of the layoff tax, $V(p;\tau)$ and $\bar p(\tau)$. Consider two layoff taxes, $\tau$ and $\tau'$, such that $\tau' > \tau \geq 0$, and denote the difference $\Delta\tau = \tau' - \tau$. We can then construct a lower bound for $V(p;\tau')$ in terms of $V(p;\tau)$. In response to the higher layoff tax $\tau'$, the agent can always keep his decision rule associated with $V(p;\tau)$ and an upper bound for his extra layoff tax payments would be that he paid $\Delta\tau$ in the current period and every $T$th period from there on,

$$V(p;\tau') > V(p,\tau) - \sum_{i=0}^{\infty}\beta^{iT}\Delta\tau, \tag{29.7.19}$$

where the strict inequality follows from the fact that it cannot be optimal to constantly move. In addition, the agent might be able to select a better decision rule than the one associated with $\tau$. In fact, the reservation productivity must fall in response to a higher layoff tax whenever there is an interior solution with respect to $\bar p$, as given by equation (29.7.18). By using equations (29.7.18) and (29.7.19), we have

$$\bar p(\tau') - \bar p(\tau) = -(1-\beta\xi)\left\{\Delta\tau + (1-\beta^T)\left[V(p_0;\tau') - V(p_0;\tau)\right]\right\}$$

$$< -(1-\beta\xi)\left[\Delta\tau - (1-\beta^T)\sum_{i=0}^{\infty}\beta^{iT}\Delta\tau\right] = 0.$$

The numerical illustration in Figures 29.7.1 through 29.7.5 is based on a value of leisure $z = 0.25$ and a length of transition between jobs $T = 7$; that is, unemployment spells last 14 weeks. The curves that pertain to the island model are labeled $S$. The effects of layoff taxes on the reservation productivity, the economy's total layoff taxes, and the welfare of a recent job finder are all similar to the outcomes in the model of employment lotteries. The sharp difference appears in Figure 29.7.5 depicting the effect on the economy's employment. In the island model where agents are left to fend for themselves, a lower reservation productivity is synonymous with both less labor reallocation and lower unemployment. Lower unemployment is thus attained at the cost of a less efficient labor allocation.

Layoff taxes also cause employment to rise in the general version of the island model. For a given expected value of arriving on a new island $v_u$, the value function in equation (29.2.3) is replaced by

$$v(\theta,x) = \max\left\{\beta v_u - \tau,\; \theta f'(x) + \min\left\{\beta v_u,\; \beta E[v(\theta',x)|\theta]\right\}\right\}, \tag{29.7.20}$$

and equation (29.2.4) changes to

$$\theta f'(n) + \beta E[v(\theta',n)|\theta] = \beta v_u - \tau. \tag{29.7.21}$$

Lucas and Prescott (1974, p. 205) describe how a mobility cost like $\tau$ dampens the reallocation of labor and shifts the curve $\bar x(v_u)$ in Figure 29.2.1 downward. The result is a decrease in unemployment and a decrease in the equilibrium value of $v_u$. Hence, Lucas and Prescott note “that lower average unemployment is not, in general, associated with higher welfare for workers.” They also suggest that the analysis could conceivably “help to account for the observed differences in average unemployment across occupations and among countries.”

#### 29.7.3. A matching model with layoff taxes

We now modify the matching model to incorporate a layoff tax, and the exogenous destruction of jobs is replaced by the described Markov process for a job's productivity. A job is now endogenously destroyed when the outside option, taking the layoff tax into account, is higher than the value of maintaining the match. The match surplus, $S_i(p)$, is a function of the job's current productivity $p$ and can be expressed as

$$S_i(p) + U_i = \max\left\{ p + \beta\left[\xi S_i(p) + (1-\xi)\int S_i(p')\,dG(p')\right] + U_i,\; U_i - \tau \right\}, \tag{29.7.22}$$

where $U_i$ is once again the agent's outside option, that is, the value of being unemployed. Both $S_i(p)$ and $U_i$ are indexed by $i$, since we will explore the implications of two alternative specifications of the Nash product, $i \in \{a, b\}$,

$$\left[E_a(p)-U_a\right]^\phi J_a(p)^{1-\phi}, \tag{29.7.23}$$

$$\left[E_b(p)-U_b\right]^\phi \left[J_b(p)+\tau\right]^{1-\phi}. \tag{29.7.24}$$

Specification (29.7.23) leads to the usual result that the worker receives a fraction $\phi$ of the match surplus, while the firm gets the remaining fraction $(1-\phi)$,

$$E_a(p)-U_a = \phi S_a(p) \quad \text{and} \quad J_a(p) = (1-\phi)S_a(p). \tag{29.7.25}$$

The alternative specification (29.7.24) adopts the assumption of Saint-Paul (1995) that the layoff cost changes the firm's threat point from 0 to $-\tau$, and thereby increases the worker's relative share of the match surplus. Solving for the corresponding surplus-sharing rules, we get

$$E_b(p)-U_b = \phi(S_b(p)+\tau), \quad J_b(p) = (1-\phi)S_b(p) - \phi\tau. \tag{29.7.26}$$

The worker's continuation value outside of the match associated with Nash product (29.7.23) or (29.7.24), respectively, is

$$U_a = z + \beta\left[\theta q(\theta)\phi S_a(p_0) + U_a\right], \tag{29.7.27}$$

$$U_b = z + \beta\left\{\theta q(\theta)\phi\left[S_b(p_0)+\tau\right] + U_b\right\}. \tag{29.7.28}$$

The equilibrium conditions that firms post vacancies until the expected profits are driven down to zero become

$$(1-\phi)S_a(p_0) = \frac{c}{\beta q(\theta)}, \tag{29.7.29}$$

$$(1-\phi)S_b(p_0) - \phi\tau = \frac{c}{\beta q(\theta)}, \tag{29.7.30}$$

for Nash products (29.7.23) and (29.7.24), respectively.

In the calibration, we choose a matching function $M(u,v) = 0.01\,u^{0.5}v^{0.5}$, a worker's bargaining strength $\phi = 0.5$, and the same value of leisure as in the island model, $z = 0.25$. Qualitatively, the results in Figures 29.7.1 through 29.7.4 are the same across all the models considered here. The curve labeled $Ma$ pertains to the matching model in which the workers' relative share of the match surplus is constant, while the curve $Mb$ refers to the model in which the share is positively related to the layoff tax. However, matching model $Mb$ does stand out. Its reservation productivity plummets in response to the layoff tax in Figure 29.7.1, and is close to zero at $\tau = 11$. A zero reservation productivity means that labor reallocation comes to a halt, and the economy's tax revenues fall to zero in Figure 29.7.2. The more dramatic outcomes under $Mb$ have to do with layoff taxes increasing workers' relative share of the match surplus. The equilibrium condition (29.7.30) requiring that firms finance incurred vacancy costs with retained earnings from the matches becomes exceedingly difficult to satisfy when a higher layoff tax erodes the fraction of match surpluses going to firms. Firms can break even only if the expected time to fill a vacancy is cut dramatically; that is, there has to be a large number of unemployed workers for each posted vacancy. This equilibrium outcome is reflected in the sharply falling probability of a worker finding a job within 10 weeks in Figure 29.7.3. As a result, there are larger welfare costs in model $Mb$, as shown by the welfare loss of a job finder in Figure 29.7.4. The welfare loss of an unemployed agent is even larger in model $Mb$, whereas the differences between employed and unemployed agents in the three other model specifications are negligible (not shown in any figure).

In Figure 29.7.5, matching model $Ma$ looks very much like the island model with increasing employment, and matching model $Mb$ displays initially falling employment, similar to the model of employment lotteries. The later sharp reversal of the employment effect in the $Mb$ model is driven by our choice of a Markov process with rather little persistence. (For a comparison, see Ljungqvist, 2002, who explores Markov formulations with more persistence.)

Mortensen and Pissarides (1999a) propose still another bargaining specification where expression (29.7.23) is the Nash product when a worker and a firm meet for the first time, while the Nash product in expression (29.7.24) characterizes all their consecutive negotiations. The idea is that the firm will not incur any layoff tax if the firm and worker do not agree on a wage in the first encounter; that is, there is never an employment relationship. In contrast, the firm's threat point is weakened in future negotiations with an already employed worker because the firm would then have to pay a layoff tax if the match were broken up. We will here show that, except for the wage profile, this alternative specification is equivalent to just assuming Nash product (29.7.23) for all periods. The intuition is that the modified wage profile under the Mortensen and Pissarides assumption is equivalent to a new hire posting a bond equal to his share of the future layoff tax.

First, we compute the wage associated with expression (29.7.23), $w_a(p)$, from the expression for a firm's match surplus,

$$J_a(p) = p - w_a(p) + \beta\left[\xi J_a(p) + (1-\xi)\int J_a(p')\,dG(p')\right], \tag{29.7.31}$$

which together with equation (29.7.25) implies

$$w_a(p) = p - (1-\phi)S_a(p) + \beta\left[\xi(1-\phi)S_a(p) + (1-\xi)\int(1-\phi)S_a(p')\,dG(p')\right]. \tag{29.7.32}$$

Second, we verify that the present value of these wages is exactly equal to that of Mortensen and Pissarides' bargaining scheme for any completed job, under the maintained hypothesis that the two formulations have the same match surplus $S_a(p)$. Let $J_1(p)$ and $J_+(p)$ denote the firm's match surplus with Mortensen and Pissarides' specification in the first period and all future periods, respectively. The solutions to the maximization of their Nash products are

$$J_1(p) = (1-\phi)S_a(p), \quad J_+(p) = (1-\phi)S_a(p) - \phi\tau. \tag{29.7.33}$$

The associated wage functions can be written as

$$w_1(p) = p - J_1(p) + \beta\left[\xi J_+(p) + (1-\xi)\int J_+(p')\,dG(p')\right]$$

$$= w_a(p) - \beta\phi\tau,$$

$$w_+(p) = p - J_+(p) + \beta\left[\xi J_+(p) + (1-\xi)\int J_+(p')\,dG(p')\right]$$

$$= w_a(p) + r\beta\phi\tau,$$

where the second equalities follow from equations (29.7.32) and (29.7.33), and $r \equiv \beta^{-1} - 1$. It can be seen that the wage under the Mortensen and Pissarides' specification is reduced in the first period by the worker's share of any future layoff tax, and future wages are increased by an amount equal to the net interest on this posted “bond.” In other words, the present value of a worker's total compensation for any completed job is identical for the two specifications. It follows that the present value of a firm's match surplus is also identical across specifications. We have thereby confirmed that the same equilibrium allocation is supported by Nash product (29.7.23) and Mortensen and Pissarides' alternative bargaining formulation.

> **[Note 7]**　The analysis is based on Ljungqvist's (2002) study of layoff taxes in different models of employment determination.

> **[Note 8]**　As above, we are normalizing the measure of agents to unity so that aggregate variables also represent per capita outcomes.

> **[Note 9]**　Note that we have left out the lump-sum transfer from the government because it does not affect the optimization problem.
