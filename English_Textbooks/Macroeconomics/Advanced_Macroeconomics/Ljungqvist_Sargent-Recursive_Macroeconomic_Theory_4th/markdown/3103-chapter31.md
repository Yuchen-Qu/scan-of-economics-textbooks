---
title: "Chapter 31 Foundations of Aggregate Labor Supply"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1382–1395"
printed_pages: "1343–1356"
transcribed: "2026-12-24"
---

### 31.7. Earnings shocks

Next we study how earnings shocks affect an agent's choice of career length. Following Ljungqvist and Sargent (2014), we study an unanticipated permanent earnings shock, which will enable us to highlight forces that will also be at work in richer environments. For additional analytical simplicity, we assume a flat earnings profile, no discounting, and that utility is logarithmic in consumption. The parameter restriction $B>1$ guarantees a strictly interior solution to lifetime labor supply (at least prior to the unanticipated earnings shock).

As in our basic setup in section 31.2.1, an agent can choose to work at the wage rate $w$, and solves a deterministic lifetime labor supply problem. The optimal solution at an interior solution is the constant consumption level in expression (31.2.8), $\bar c=w/B$, and a career length that is given by expression (31.2.11), $1/B$. Since an agent is indifferent to the timing of his labor supply, we are free to assume that he starts to work at time $t_0\in(0,1-1/B)$, and continues to work his entire optimally chosen career length, i.e., the agent is intent on retiring at age

$$\bar R=t_0+1/B. \tag{31.7.1}$$

An employed agent pays off debt and accumulates assets for retirement, with asset holdings at time $t\in[t_0,\bar R]$ as given by

$$A(t)=\int_{0}^{t_0}-\bar c\,ds+\int_{t_0}^{t}(w-\bar c)\,ds=w(t-t_0)-\frac{w}{B}t, \tag{31.7.2}$$

where we have invoked the optimal consumption level, $\bar c=w/B$. Before starting to work, an agent finances consumption by borrowing and hence, there is some date $\bar t\in(t_0,\bar R)$ at which an employed has just repaid his debt, $A(\bar t)=0$, and starts to accumulate assets for retirement, where

$$A(\bar t)=w(\bar t-t_0)-\frac{w}{B}\bar t=0 \implies \bar t=\frac{B}{B-1}t_0. \tag{31.7.3}$$

Consider an unanticipated mid-career earnings shock at time $\hat t\in[t_0,\bar R]$, when the wage rate unexpectedly jumps from $w$ to $\hat w$ for $t\in[\hat t,1]$. Subject to the asset holdings $A(\hat t)$ that were accumulated under the old optimal plan, the shock prompts the agent to maximize the remainder of his lifetime utility,

$$\int_{\hat t}^{1}\left[\log(\hat c_t)-B\hat n_t\right]dt$$

by choosing new values $\hat c_t\geq0$ and $\hat n_t\in\{0,1\}$ of consumption and labor supply, respectively, for $t\in[\hat t,1]$. The agent's revised optimal plan prescribes a constant consumption path over the interval $[\hat t,1]$ and a new retirement age $\hat R\in[\hat t,1]$.

For the agent who after the unanticipated wage shock at $\hat t$ chooses to work until $R\in[\hat t,1]$, the sum of the financial assets already accumulated at time $\hat t$, $A(\hat t)$, and the present value of future labor income becomes

$$A(\hat t)+\int_{\hat t}^{R}\hat w\,ds=w(\hat t-t_0)-\frac{w}{B}\hat t+\hat w(R-\hat t). \tag{31.7.4}$$

This expression divided by $1-\hat t$ is then the constant consumption rate over the remaining lifetime $1-\hat t$, since the time $\hat t$ present value of financial plus nonfinancial wealth must equal the present value of consumption over the period $[\hat t,1]$.

The agent's optimal retirement age thus solves

$$\max_{R\in[\hat t,1]}\left\{(1-\hat t)\log\left[\frac{w(\hat t-t_0)-\frac{w}{B}\hat t+\hat w(R-\hat t)}{1-\hat t}\right]-B(R-\hat t)\right\}.$$

The first-order condition for $R$ is

$$\frac{(1-\hat t)\hat w}{w(\hat t-t_0)-\frac{w}{B}\hat t+\hat w(R-\hat t)}-B\begin{cases}<0,&\text{corner solution }\hat R=\hat t;\\=0,&\text{interior solution }\hat R\in[\hat t,1];\\>0,&\text{corner solution }\hat R=1;\end{cases} \tag{31.7.5}$$

where $\hat R$ is the optimal retirement age after the wage shock at time $\hat t$. At an interior solution to $\hat R$, first-order condition (31.7.5) holds with equality,

$$\frac{(1-\hat t)}{B}=\frac{w}{\hat w}(\hat t-t_0)-\frac{w}{\hat w}\frac{1}{B}\hat t+\hat R-\hat t.$$

After adding $t_0$ to both sides of this equation, and using expression (31.7.1) for the original retirement age, $\bar R=t_0+1/B$, the post-shock retirement age $\hat R$ at an interior solution relates to the original retirement age $\bar R$ as follows:

$$\hat R=\bar R+\frac{\hat w-w}{\hat w}\left[\frac{B-1}{B}\hat t-t_0\right]=\bar R+\frac{\hat w-w}{\hat w}(\hat t-\bar t)\frac{B-1}{B}, \tag{31.7.6}$$

where the second equality is obtained by using expression (31.7.3) to substitute out $t_0$.

Evidently, the sign of the revision $\hat R-\bar R$ to an unanticipated wage shock depends (i) on whether $\hat w>w$ or $\hat w<w$, and (ii) on whether $\hat t$ is greater than or smaller than $\bar t$, where $\bar t$ defined in (31.7.3) is the point in time when the asset holdings of an employed agent turns from being negative to being positive. In response to a negative earnings shock, $\hat w<w$, the agent reduces (increases) his lifetime labor supply if his time $\hat t$ asset holdings are positive (negative), i.e., if $A(\hat t)>0$ ($A(\hat t)<0$), which means that the shock occurs at a time $\hat t>\bar t$ ($\hat t<\bar t$). In contrast, in response to a positive wage shock, $\hat w>w$, the agent increases (decreases) her lifetime labor supply if her current asset holdings are positive (negative).

These strong predictions based merely on the signs of the earnings shock and an agent's asset holdings, follow from the assumption that preferences are consistent with balanced growth. Ljungqvist and Sargent (2012) generalize the result to a larger class of such preferences and allow for the earnings-experience profile in section 31.4.

#### 31.7.1. Interpretation of wealth and substitution effects

For an agent with positive asset holdings at $\hat t$, a negative wage shock means that returns to working fall relative to the marginal value of his wealth. That induces the agent to enjoy more leisure because doing that has now become relatively less expensive. But with negative asset holdings at $\hat t$, a negative wage shock compels the agent to supply more labor both to pay off time $\hat t$ debt and to moderate the adverse effect of the shock on his future consumption.

With a positive wage shock, leisure becomes more expensive, causing the agent to substitute away from leisure and toward consumption. This force makes lifetime labor supply increase for an agent with positive wealth. But why does a positive wage shock lead to a reduction in life-time labor supply when time $\hat t$ assets are negative?

In the case of a positive wage shock and negative time $\hat t$ assets, consider a hypothetical asset path that would have prevailed if the agent had enjoyed the higher wage rate $\hat w$ from the beginning starting at $t=0$. Along that hypothetical path, the agent would have been even further in debt at $\hat t$ (since the optimal constant consumption level would have been equal to $\hat w/B$, as given by (31.2.8)). So at $\hat t$, the agent actually finds himself richer at $\hat t$ than he would have in our hypothetical scenario. Because there is less debt to be repaid at $\hat t$, the agent chooses to supply less labor than he would have in the hypothetical scenario. In other words, it is not optimal to make up for what would have been past underconsumption relative to our hypothetical path, so the agent chooses instead to enjoy more leisure because he has relatively less debt at $\hat t$ than he would along the hypothetical path.

### 31.8. Time averaging in a Bewley model

In a version of a Bewley model with incomplete markets (see chapter 18), Chang and Kim (2007) demonstrate how indivisible labor is associated with a high labor supply elasticity when the infinitely-lived agents engage in 'time averaging,' i.e., alternating between work and leisure. In such an incomplete-markets model, agents accumulate assets not only because of the standard precautionary motive to self-insure against productivity shocks, but also to finance planned spells of leisure.

We abstract from aggregate productivity shocks, but otherwise postulate the same neoclassical growth model (and its calibration) as that of Chang and Kim (2007). The economy is populated by a continuum (measure one) of agents who have identical preferences but experience different idiosyncratic productivity shocks. An agent's preference specification is similar to that of section 31.2 except that now time is discrete, agents live forever, and there is uncertainty;

$$E_0\sum_{t=0}^{\infty}\beta^t[\log(c_t)-Bn_t], \tag{31.8.1}$$

where $E_t$ is the expectation operator conditional on information at time $t$, and $\beta\in(0,1)$ is the agent's subjective discount factor. An agent who works in period $t$ supplies $z_t$ efficiency units of labor where the idiosyncratic productivity level $z_t$ varies exogenously according to a stochastic process with a transition probability distribution function $\pi(z'|z)=\mathrm{Prob}(z_{t+1}\leq z'|z_t=z)$, which has a unique unconditional stationary cumulative distribution function $G(z)$.[8]

> **[Note 8]**　As compared to Chang and Kim (2007), we let our parameter $B$ in preference specification (31.8.1) replace their composite of three parameters, $B\bar h^{1+1/\gamma}/(1+1/\gamma)$, since the separate identification of e.g. a curvature parameter $\gamma$ has no significance under the assumption of indivisible labor. Likewise, our normalization of time supplied when working, $n=1$, as compared to their separate parameter $\bar h$ also lacks significance as long as our disutility parameter $B$ has the same value as their composite of three parameters, and so long as we properly scale the productivity shocks so that the implied processes for an agent's efficiency units of labor are the same.

The aggregate production function is Cobb-Douglas and exhibits constant returns to scale,

$$F(L_t,K_t)=L_t^\alpha K_t^{1-\alpha},$$

where $L_t$ and $K_t$ are the aggregates of efficiency units of labor and of physical capital. Capital depreciates at rate $\delta$ each period.

#### 31.8.1. Incomplete markets

A stationary equilibrium has a constant interest rate $r$ and a constant wage rate $w$ per efficiency unit of labor. The state variables for an agent's problem are then his beginning-of-period assets $a$, before receiving interest earnings, and his productivity $z$. The agent's value function is

$$V(a,z)=\max_{n,c,a'}\left\{\log(c)-Bn+\beta\int V(a',z')\,d\pi(z'|z)\right\}, \tag{31.8.2}$$

subject to

$$a'=(1+r)a+wzn-c, \tag{31.8.3}$$

$$n\in\{0,1\},\ c\geq0,\ a'\geq\hat a,$$

where savings must satisfy a borrowing constraint, $a'\geq\hat a$. The solution to this problem includes a decision rule for labor supply, $n(a,z)$, consumption, $c(a,z)$, and asset holdings, $a'(a,z)$.

After substituting budget constraint (31.8.3) into the utility function in (31.8.2), we take a first-order condition with respect to $a'$ and obtain an Euler equation,

$$\frac{1}{c(a,z)}=\beta\int V_1(a',z')\,d\pi(z'|z)=\beta(1+r)\int\frac{1}{c(a',z')}\,d\pi(z'|z), \tag{31.8.4}$$

into which we have substituted the decision rule for consumption, $c(a,z)$, and applied the Benveniste-Scheinkman formula $V_1(a',z')=(1+r)u'(c(a',z'))$.

Firms' profit maximization ensures that

$$w=F_1(L,K)=(1-\alpha)\left(\frac{K}{L}\right)^\alpha, \tag{31.8.5a}$$

$$r=F_2(L,K)-\delta=\alpha\left(\frac{K}{L}\right)^{\alpha-1}-\delta. \tag{31.8.5b}$$

Associated with a stationary equilibrium is a time-invariant distribution of agents across asset holdings and productivities, $J(a,z)$. The invariant distribution satisfies

$$J(a^o,z^o)=\int_{a'\leq a^o,\ z'\leq z^o}\left\{\int\mathbf I(a'=a'(a,z))\,d\pi(z'|z)\,dJ(a,z)\right\}da'\,dz',$$

where $\mathbf I(\cdot)$ is an indicator function that equals 1 if its argument is true and 0 otherwise.

Markets for labor, capital, and goods clear:

$$L=\int zn(a,z)\,dJ(a,z),$$

$$K=\int a\,dJ(a,z),$$

$$F(L,K)+(1-\delta)K=\int\{a'(a,z)+c(a,z)\}\,dJ(a,z).$$

#### 31.8.2. Complete markets

An allocation for an economy with complete markets solves an assignment problem that confronts a representative family with a continuum of family members. The family tells each member what to consume and when to work. When preferences are additively separable in consumption and leisure, optimal consumption is the same for everyone, regardless of work status. The family sends the most productive members to work. In particular, the representative family sets a reservation productivity $z^*$ such that members with productivities greater than or equal to $z^*$ work while the others do not. The value function of the representative family satisfies

$$V(a)=\max_{z^*,c,a'}\left\{\log(c)-B[1-G(z^*)]+\beta V(a')\right\}, \tag{31.8.6}$$

where the maximization is subject to

$$a'=(1+r)a+w\int_{z^*}^{\infty}z\,dG(z)-c, \tag{31.8.7}$$

$$c\geq0,\ a'\geq\hat a.$$

The representative family solves a deterministic problem because it has a continuum of members. The ex ante probability that a single member draws from a particular interval of productivities equals the post fraction of the family's members drawing from that interval.

First-order conditions with respect to $c$, $a'$ and $z^*$ at interior solutions are:

$$\frac{1}{c}-\lambda=0, \tag{31.8.8a}$$

$$-\lambda+\beta V'(a')=0, \tag{31.8.8b}$$

$$BG'(z^*)+\lambda w[-z^*G'(z^*)]=0. \tag{31.8.8c}$$

In a steady state, consumption is constant over time. Application of the Benveniste-Scheinkman formula gives $V'(a)=(1+r)u'(c)$, so it follows from first-order conditions (31.8.8a) and (31.8.8b) that

$$1+r=\frac{1}{\beta}=1-\delta+\alpha\left(\frac{K}{L}\right)^{\alpha-1}, \tag{31.8.9}$$

where the second equality invokes profit-maximization condition (31.8.5b). The optimal consumption level is obtained from conditions (31.8.8a) and (31.8.8c):

$$c=\frac{wz^*}{B}. \tag{31.8.10}$$

The equilibrium capital stock held by the representative family is $K=a=a'$, which together with expressions (31.8.9) and (31.8.10) can be substituted into budget constraint (31.8.7):

$$K=\frac{1}{\beta}K+w\int_{z^*}^{\infty}z\,dG(z)-\frac{wz^*}{B}. \tag{31.8.11}$$

After dividing expression (31.8.11) by the integral in that expression, i.e., by the family's supply of efficiency units of labor, which in equilibrium equals $L$, we obtain

$$\frac{K}{L}=\frac{1}{\beta}\frac{K}{L}+w-\frac{wz^*}{B\int_{z^*}^{\infty}z\,dG(z)}. \tag{31.8.12}$$

We can now solve for a stationary equilibrium in three steps. First, we use the second equality in expression (31.8.9) to determine the equilibrium capital-labor ratio, $K/L$, in terms of parameters. Next, given the capital-labor ratio, we can compute the wage rate from profit-maximization condition (31.8.5a). Finally, with the capital-labor ratio and the wage rate in hand, expression (31.8.12) becomes one equation to be solved for the equilibrium value of the reservation productivity $z^*$.

#### 31.8.3. Simulations of Prescott taxation

We adopt the calibration of Chang and Kim (2007) except that we shut down aggregate productivity shocks. To highlight differences and similarities across our incomplete- and complete-market versions of the economy, we compute equilibrium outcomes under Prescott's tax and transfer scheme in section 31.3.1.

![Figure 31.8.1](../images/chapter31/fig31-8-1-reservation-productivity.png)
*Figure 31.8.1: Reservation productivity as a function of asset holdings in the economy with incomplete markets (solid curves) and complete markets (dashed curves), respectively, where the lower (upper) curve refers to tax rate 0.30 (0.70).*

For labor tax rates of 0.30 and 0.70, respectively, reservation productivities as functions of asset holdings are displayed in Figure 31.8.1. In the incomplete-market economy (solid curves), an agent's reservation productivity increases in his asset holdings. A high asset level means that, everything else equal, an agent is poised to enjoy one of his intermittent spells of leisure, which will result in asset decumulation and his ultimate return to work. For an agent with high assets to postpone such a desired spell of leisure, the agent must experience a relatively high productivity to be willing to continue to work for a while. As one would expect, the reservation productivities for the higher tax rate 0.70 lie well above those for the lower tax rate 0.30, since Prescott's tax and transfer scheme is very potent in suppressing agents' labor supply and causing them to choose more leisure. In the complete-market economy, the single productivity cutoff (dashed curve) is indicative of a privately efficient allocation. It is the most productive agents who work at any point in time.

![Figure 31.8.2](../images/chapter31/fig31-8-2-productivity-distribution.png)
*Figure 31.8.2: Productivity distribution. The upper solid curve is the population productivity distribution, while the other two in descending order show the agents thereof who are employed in the incomplete-market economy given tax rate 0.30 and 0.70, respectively. The corresponding masses of employed agents in the complete-market economy are the halves of the population distribution to the right of a vertical dashed line, where the left (right) dashed line refers to tax rate 0.30 (0.70).*

The top solid curve in Figure 31.8.2 depicts the stationary distribution of productivities in the population. A dashed vertical line is the productivity cutoff in the complete-market economy, where the left (right) one refers to tax rate 0.30 (0.70), i.e., the same reservation productivity as the corresponding dashed line in Figure 31.8.1. All agents with productivities to the right of the dashed line work in the complete-market economy, and hence, the area under that portion of the population distribution equals the employment-population ratio. In the incomplete-market economy, the endogenous stationary distribution of agents across both productivities and asset holdings, $J(a,z)$, together with the decision rule for whether or not to work, $n(a,z)$, determine how many agents are at work at different productivity levels. Those employed workers in the incomplete-market economy are depicted by the solid curves that lie weakly below the top population curve, which in descending order refer to tax rates 0.30 and 0.70, respectively. As in the complete-market economy, virtually all agents with high productivities are working in the incomplete-market economy. But over a mid-range of productivities, there are significant differences between the two economies. On the one hand, some agents in the incomplete-market do not work but would have been working in the complete-market economy. The reason is that because their asset holdings are relatively high, their shadow value of additional wealth falls below the utility of leisure. On the other hand, other agents in the incomplete-market economy work but would not have worked in the complete-market economy. These agents have low asset holdings and so feel compelled to work despite their low productivities.

The work and asset decisions of individual agents in the incomplete-market economy determine the distribution of asset holdings, and the capital stock. For labor tax rates 0.30 and 0.70, respectively, the solid curves in Figure 31.8.3 depict the cumulative distribution function for asset holdings in the incomplete-market economy. At the high tax rate 0.70 (upper solid curve), asset holdings become concentrated at lower levels. As in the case of the elevated reservation productivities in Figure 31.8.1, taxation suppresses market activity in favor of leisure. In the complete-market economy, tax rate 0.70 is associated with a similar large decline in per capita asset holdings, as depicted by the vertical dashed lines in Figure 31.8.3 where the left (right) one refers to tax rate 0.70 (0.30).

![Figure 31.8.3](../images/chapter31/fig31-8-3-asset-distribution.png)
*Figure 31.8.3: Asset distribution. The lower (upper) solid curve is the cumulative distribution function for asset holdings in the incomplete-market economy when the tax rate is 0.30 (0.70). The right (left) vertical dashed line is the per capita asset holdings in the complete-market economy when the tax rate is 0.30 (0.70).*

From a production perspective, what matters is the capital stock relative to the aggregate supply of efficiency units of labor. In the complete-market economy, that capital-labor ratio is determined by steady-state relationship (31.8.9) which does not depend on the labor tax rate (but would have depended on any intertemporal tax wedge such as a tax on capital income). Since the wage rate is a function of the capital-labor ratio in (31.8.5a), it follows in Figure 31.8.4 that the wage rate in the complete-market economy (dashed curve) is invariant to the labor tax rate. In contrast, the wage rate in the incomplete-market economy (solid curve) falls with the labor tax rate and lies above the wage rate of the complete-market economy. To understand the latter outcome, we recall that in a Bewley model like ours with infinitely-lived agents, the interest rate must fall below the subjective rate of discounting $\beta^{-1}$, which is the steady-state interest rate in the complete-market economy. Since the equilibrium interest rate is inversely related to the capital-labor ratio in expression (31.8.5b), it follows immediately that the capital-labor ratio is higher in the incomplete-market economy, and therefore by expression (31.8.5a), so is the wage rate.

Figure 31.8.5 shows that the fraction of the population employed is higher in the incomplete-market economy than in the complete-market economy. As seen in Figure 31.8.2, there are those agents who work and those who do not work in the incomplete-market economy, but who would have done the opposite if they instead had lived in the complete-market economy. Evidently, the group of agents who work in the incomplete-market economy but would not have worked in the complete-market economy is larger. With no insurance markets, agents on average work more in order to accumulate precautionary savings in the event of low productivity in the future.[9]

> **[Note 9]**　Marcet et al. (2007) conduct an analysis similar to that of Chang and Kim (2007) but where labor is divisible, $n_t\in[0,1]$, and the idiosyncratic productivity shock takes on only two values, $z_t\in\{0,1\}$. In addition to the precautionary savings effect that tends to increase the capital stock under uncertainty, they identify an ex post wealth effect on labor supply that can depress the aggregate hours of work as well as the capital stock in an incomplete-market economy. (See section 17.8.)

![Figure 31.8.4](../images/chapter31/fig31-8-4-wage-rate.png)
*Figure 31.8.4: Wage rate per efficiency unit of labor in the economy with incomplete markets (solid curve) and complete markets (dashed curve), as a function of the labor tax rate.*

![Figure 31.8.5](../images/chapter31/fig31-8-5-employment-ratio.png)
*Figure 31.8.5: Employment-population ratio in the economy with incomplete markets (solid line) and complete markets (dashed line), as a function of the labor tax rate. The dotted line represents the former economy with a less persistent productivity process.*

What makes the employment-population ratio to converge across the two economies at higher tax rates in Figure 31.8.5? A key reason is that Prescott's tax and transfer scheme effectively insures the agents by collecting tax revenues and then returning them lump sum as equal amounts to all agents. To explore how precautionary savings drive the employment wedge between the incomplete- and complete-market economies at low tax rates, consider the following perturbation of the idiosyncratic productivity process. Specifically, suppose that agents face a transition probability distribution function

$$\tilde\pi(z'|z;\lambda)=(1-\lambda)\pi(z'|z)+\lambda G(z'), \tag{31.8.13}$$

where $\lambda\in[0,1]$. For $\lambda=0$, the productivity process is the same as that of Chang and Kim (2007), while for $\lambda=1$, productivities are independent and identically distributed across agents and time, with realizations governed by the stationary unconditional distribution of Chang and Kim's process. Such perturbations do not affect equilibrium outcomes in the complete-market economy because they do not affect the constraints of the representative family. But agents in the incomplete-market are now ex ante relieved when they do not have to bear as much of the risk associated with the persistence of Chang and Kim's productivity process. The dotted line in Figure 31.8.5 shows equilibrium outcomes in the incomplete-market economy for $\lambda=0.1$, where employment is now closer to that of the complete-market economy.

A striking feature of Figure 31.8.5 is the high elasticity of aggregate labor supply to taxation in the complete-market as well as in the incomplete-market economy. This message is shared with the first part of this chapter when agents were finitely lived and at interior solutions with respect to their choices of career length.
