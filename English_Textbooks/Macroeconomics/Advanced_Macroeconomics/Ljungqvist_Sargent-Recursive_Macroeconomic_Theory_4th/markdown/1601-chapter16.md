---
title: "Chapter 16 Optimal Taxation with Commitment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "700-727"
printed_pages: "661-688"
transcribed: "2026-12-24"
---

## Chapter 16 Optimal Taxation with Commitment

### 16.1. Introduction

This chapter formulates a dynamic optimal taxation problem called a Ramsey problem whose solution is called a Ramsey plan. The government's goal is to maximize households' welfare subject to raising prescribed revenues through distortionary taxation. When designing an optimal policy, the government takes into account the competitive equilibrium reactions by consumers and firms to the tax system. We first study a nonstochastic economy, then a stochastic economy.

The model is a competitive equilibrium version of the basic neoclassical growth model with a government that finances an exogenous stream of government purchases. In the simplest version, the production factors are raw labor and physical capital on which the government levies distorting flat-rate taxes. The problem is to determine optimal sequences for the two tax rates. In a nonstochastic economy, Chamley (1986) and Judd (1985b) show in related settings that if an equilibrium has an asymptotic steady state, then the optimal policy is eventually to set the tax rate on capital to zero.[1] This remarkable result asserts that capital income taxation serves neither efficiency nor redistributive purposes in the long run. The conclusion follows immediately from time-additively separable utility, a constant-returns-to-scale production technology, competitive markets, and a complete set of flat-rate taxes. However, if the tax system is incomplete, the limiting value of the optimal capital tax can differ from zero. To illustrate this possibility, we follow Correia (1996) and study a case with an additional fixed production factor that cannot be taxed by the government.

> **[Note 1]**　Straub and Werning (2015) offer corrections to Chamley's (1986) and Judd's (1985b) results about an asymptotically zero tax rate on capital for specifications in which preferences are nonadditive intertemporally, the government budget must be balanced each period, and an infinite sequence of restrictions is imposed on the sequence of tax rates on capital. Our treatment here steers clear of these situations by assuming time-additively separable utility, a government that can freely access debt markets (subject to the usual no-Ponzi constraints), and a restriction on the capital tax rate only in the initial period.

In a stochastic version of the model with complete markets, we find indeterminacy of state-contingent debt and capital taxes. Infinitely many plans implement the same competitive equilibrium allocation. For example, two such plans are (1) that the government issues risk-free bonds and lets the capital tax rate depend on the current state, or (2) that the government fixes the capital tax rate one period ahead and lets debt be state contingent. While the state-by-state capital tax rates cannot be pinned down, an optimal plan does determine the current market value of next period's tax payments across states of nature. Dividing by the current market value of capital income gives a measure that we call the *ex ante capital tax rate*. If there exists a stationary Ramsey allocation, Zhu (1992) shows that for some special utility functions, the Ramsey plan prescribes a zero *ex ante* capital tax rate that can be implemented by setting a zero tax on capital income. But except for those preferences, Zhu concludes that the *ex ante* capital tax rate should vary around zero, in the sense that there is a positive measure of states with positive tax rates and a positive measure of states with negative tax rates. Chari, Christiano, and Kehoe (1994) perform numerical simulations and conclude that an optimal *ex ante* capital tax rate is approximately zero.

To gain further insights, we turn to Lucas and Stokey (1983) who analyze a complete-markets model without physical capital. Examples of deterministic and stochastic government expenditure streams bring out the important role of government debt in smoothing tax distortions over both time and states. State-contingent government debt is used as an “insurance policy” that allows the government to smooth taxes across states. In this complete markets model, the current value of the government's debt reflects the current and likely future path of government expenditures rather than anything about its past. This feature of an optimal debt policy is especially apparent when government expenditures follow a Markov process because then the beginning-of-period state-contingent government debt is a function of the current state only and hence there are no lingering effects of past government expenditures. Aiyagari, Marcet, Sargent, and Seppälä (2002) alter that outcome by assuming that the government can issue only risk-free debt. Not having access to state-contingent debt constrains the government's ability to smooth taxes over states and allows past values of government expenditures to have persistent effects on both future tax rates and debt levels. Reasoning by analogy from the savings problem of chapter 17 to an optimal taxation problem, Barro (1979) asserted that tax revenues would be a martingale that is cointegrated with government debt. Barro thus predicted persistent effects of government expenditures that are absent from the Ramsey plan in Lucas and Stokey's model. Aiyagari et. al.'s suspension of complete markets goes a long way toward rationalizing outcomes Barro had described.

In a monetary economy in which a government can trade only nominal debt bearing a risk-free nominal interest rate, Chari, Christiano, and Kehoe (1996) construct an optimal monetary policy that implements the same Ramsey allocation that would prevail if the government were also able to issue state-contingent real debt. An optimal monetary policy accomplishes that by engineering state-contingent inflation that transforms non-state-contingent nominal debt into state-contingent real debt. Systematic variations in the nominal price level rearrange real government obligations across states in the following ways. In bad times that are associated with high government expenditures, it is optimal to raise the price level so that real returns on nominal debt are relatively small; while for symmetric reasons it is optimal to lower the price level in good times that are associated with low government expenditures. We also use the Chari, Christiano, and Kehoe (1996) framework to compare views about the ‘fiscal theory of the price level.’ Because it spells out all of the details, the model of Chari el al. delivers a coherent general equilibrium analysis of the determinants of the nominal price level and real government indebtedness at each node of an Arrow-Debreu event tree. We return to the fiscal theory of the price level in chapter 27.

Jones, Manuelli, and Rossi (1997) augment a nonmonetary, nonstochastic growth model by allowing human capital accumulation. They make the particular assumption that the technology for human capital accumulation is linearly homogeneous in a stock of human capital and a flow of inputs coming from current output. Under this special constant returns assumption, they show that a zero limiting tax applies also to labor income; that is, the return to human capital should not be taxed in the limit. Instead, the government should resort to a consumption tax. But for a particular class of preferences, even this consumption tax, and therefore all taxes, should be zero in the limit when it is optimal during a transition period for the government to amass enough claims on the private economy that interest earnings suffice to finance government expenditures. While these successive results on optimal taxation require ever more stringent assumptions, the basic prescription for a zero capital tax in a nonstochastic steady state is an implication of time-additively separable utility, a constant-returns-to-scale production technology, competitive markets, and a complete set of flat-rate taxes.

Throughout the chapter we maintain the assumption that the government can commit to future tax rates.

### 16.2. A nonstochastic economy

An infinitely lived representative household likes consumption, leisure streams $\{c_t,\ell_t\}_{t=0}^\infty$ that give higher values of

$$\sum_{t=0}^{\infty}\beta^t u(c_t,\ell_t),\ \beta\in(0,1), \tag{16.2.1}$$

where $u$ is increasing, strictly concave, and three times continuously differentiable in consumption $c$ and leisure $\ell$. The household is endowed with one unit of time that can be used for leisure $\ell_t$ and labor $n_t$:

$$\ell_t+n_t=1. \tag{16.2.2}$$

The single good is produced with labor $n_t$ and capital $k_t$. Output can be consumed by the household, used by the government, or used to augment the capital stock. The technology is

$$c_t+g_t+k_{t+1}=F(k_t,n_t)+(1-\delta)k_t, \tag{16.2.3}$$

where $\delta\in(0,1)$ is the rate at which capital depreciates and $\{g_t\}_{t=0}^\infty$ is an exogenous sequence of government purchases. We assume a standard concave production function $F(k,n)$ that exhibits constant returns to scale. By Euler's theorem on homogeneous functions, linear homogeneity of $F$ implies

$$F(k,n)=F_k k+F_n n. \tag{16.2.4}$$

Let $u_c$ be the derivative of $u(c_t,\ell_t)$ with respect to consumption; $u_\ell$ is the derivative with respect to $\ell$. We use $u_c(t)$ and $F_k(t)$ and so on to denote the time $t$ values of the indicated objects, evaluated at an allocation to be understood from the context.

#### 16.2.1. Government

The government finances its stream of purchases $\{g_t\}_{t=0}^\infty$ by levying flat-rate, time-varying taxes on earnings from capital at rate $\tau_t^k$ and earnings from labor at rate $\tau_t^n$. The government can also trade one-period bonds, sequential trading of which suffices to accomplish any intertemporal trade in a world without uncertainty. Let $b_t$ be government indebtedness to the private sector, denominated in time $t$-goods, maturing at the beginning of period $t$. The government's budget constraint is

$$g_t=\tau_t^k r_t k_t+\tau_t^n w_t n_t+\frac{b_{t+1}}{R_t}-b_t, \tag{16.2.5}$$

where $r_t$ and $w_t$ are the market-determined rental rate of capital and the wage rate for labor, respectively, denominated in units of time $t$ goods, and $R_t$ is the gross rate of return on one-period bonds held from $t$ to $t+1$. Interest earnings on bonds are assumed to be tax exempt; this assumption is innocuous for bond exchanges between the government and the private sector.

#### 16.2.2. Household

A representative household chooses $\{c_t,n_t,k_{t+1},b_{t+1}\}_{t=0}^\infty$ to maximize expression (16.2.1) subject to the following sequence of budget constraints:

$$c_t+k_{t+1}+\frac{b_{t+1}}{R_t}=(1-\tau_t^n)w_t n_t+(1-\tau_t^k)r_t k_t+(1-\delta)k_t+b_t, \tag{16.2.6}$$

for $t\ge 0$. With $\beta^t\lambda_t$ as the Lagrange multiplier on the time $t$ budget constraint, the first-order conditions are

$$c_t:\quad u_c(t)=\lambda_t, \tag{16.2.7}$$

$$n_t:\quad u_\ell(t)=\lambda_t(1-\tau_t^n)w_t, \tag{16.2.8}$$

$$k_{t+1}:\quad \lambda_t=\beta\lambda_{t+1}\left[(1-\tau_{t+1}^k)r_{t+1}+1-\delta\right], \tag{16.2.9}$$

$$b_{t+1}:\quad \lambda_t\frac{1}{R_t}=\beta\lambda_{t+1}. \tag{16.2.10}$$

Substituting equation (16.2.7) into equations (16.2.8) and (16.2.9), we obtain

$$u_\ell(t)=u_c(t)(1-\tau_t^n)w_t, \tag{16.2.11a}$$

$$u_c(t)=\beta u_c(t+1)\left[(1-\tau_{t+1}^k)r_{t+1}+1-\delta\right]. \tag{16.2.11b}$$

Moreover, equations (16.2.9) and (16.2.10) imply

$$R_t=(1-\tau_{t+1}^k)r_{t+1}+1-\delta, \tag{16.2.12}$$

which is a condition not involving any quantities that the household is free to adjust. Because only one financial asset is needed to accomplish all intertemporal trades in a world without uncertainty, condition (16.2.12) constitutes a no-arbitrage condition for trades in capital and bonds that ensures that these two assets have the same rate of return. This no-arbitrage condition can be obtained by consolidating two consecutive budget constraints; constraint (16.2.6) and its counterpart for time $t+1$ can be merged by eliminating the common quantity $b_{t+1}$ to get

$$\begin{aligned} c_t+\frac{c_{t+1}}{R_t}+\frac{k_{t+2}}{R_t}+\frac{b_{t+2}}{R_t R_{t+1}}=&(1-\tau_t^n)w_t n_t\\ &+\frac{(1-\tau_{t+1}^n)w_{t+1}n_{t+1}}{R_t}+\left[\frac{(1-\tau_{t+1}^k)r_{t+1}+1-\delta}{R_t}-1\right]k_{t+1}\\ &+(1-\tau_t^k)r_t k_t+(1-\delta)k_t+b_t, \end{aligned} \tag{16.2.13}$$

where the left side is the use of funds and the right side measures the resources at the household's disposal. If the term multiplying $k_{t+1}$ is not zero, the household can make its budget set unbounded either by buying an arbitrarily large $k_{t+1}$ when $(1-\tau_{t+1}^k)r_{t+1}+1-\delta>R_t$, or, in the opposite case, by selling capital short to achieve an arbitrarily large negative $k_{t+1}$. In such arbitrage transactions, the household would finance purchases of capital or invest the proceeds from short sales in the bond market between periods $t$ and $t+1$. Thus, to ensure the existence of a competitive equilibrium with bounded budget sets, condition (16.2.12) must hold.

If we continue the process of recursively using successive budget constraints to eliminate successive $b_{t+j}$ terms, begun in equation (16.2.13), we arrive at the household's present-value budget constraint,

$$\sum_{t=0}^{\infty}\left(\prod_{i=0}^{t-1}R_i^{-1}\right)c_t=\sum_{t=0}^{\infty}\left(\prod_{i=0}^{t-1}R_i^{-1}\right)(1-\tau_t^n)w_t n_t+\left[(1-\tau_0^k)r_0+1-\delta\right]k_0+b_0, \tag{16.2.14}$$

where we have imposed the transversality conditions

$$\lim_{T\rightarrow\infty}\left(\prod_{i=0}^{T-1}R_i^{-1}\right)k_{T+1}=0, \tag{16.2.15}$$

$$\lim_{T\rightarrow\infty}\left(\prod_{i=0}^{T-1}R_i^{-1}\right)\frac{b_{T+1}}{R_T}=0. \tag{16.2.16}$$

As discussed in chapter 13, the household would not like to violate these transversality conditions by choosing $k_{t+1}$ or $b_{t+1}$ to be larger, because alternative feasible allocations with higher consumption in finite time would yield higher lifetime utility. A consumption/savings plan that made either expression negative would not be possible because the household would not find anybody willing to be on the lending side of the implied transactions.

#### 16.2.3. Firms

In each period, the representative firm takes $(r_t,w_t)$ as given, rents capital and labor from households, and maximizes profits,

$$\Pi=F(k_t,n_t)-r_t k_t-w_t n_t. \tag{16.2.17}$$

The first-order conditions for this problem are

$$r_t=F_k(t), \tag{16.2.18a}$$

$$w_t=F_n(t). \tag{16.2.18b}$$

In words, inputs should be employed until the marginal product of the last unit is equal to its rental price. With constant returns to scale, we get the standard result that pure profits are zero and the size of an individual firm is indeterminate.

An alternative way of establishing the equilibrium conditions for the rental price of capital and the wage rate for labor is to substitute equation (16.2.4) into equation (16.2.17) to get

$$\Pi=[F_k(t)-r_t]k_t+[F_n(t)-w_t]n_t.$$

If the firm's profits are to be nonnegative and finite, the terms multiplying $k_t$ and $n_t$ must be zero; that is, condition (16.2.18) must hold. These conditions imply that in any equilibrium, $\Pi=0$.

### 16.3. The Ramsey problem

We shall use symbols without subscripts to denote the one-sided infinite sequence for the corresponding variable, e.g., $c\equiv\{c_t\}_{t=0}^\infty$.

**Definition:** A *feasible allocation* is a sequence $(k,c,\ell,g)$ that satisfies equation (16.2.3).

**Definition:** A *price system* is a 3-tuple of nonnegative bounded sequences $(w,r,R)$.

**Definition:** A *government policy* is a 4-tuple of sequences $(g,\tau^k,\tau^n,b)$.

**Definition:** A *competitive equilibrium* is a feasible allocation, a price system, and a government policy such that (a) given the price system and the government policy, the allocation solves both the firm's problem and the household's problem; and (b) given the allocation and the price system, the government policy satisfies the sequence of government budget constraints (16.2.5).

There are many competitive equilibria, indexed by different government policies. This multiplicity motivates the Ramsey problem.

**Definition:** Given $k_0$ and $b_0$, the *Ramsey problem* is to choose a competitive equilibrium that maximizes expression (16.2.1).

To make the Ramsey problem interesting, we always impose a restriction on $\tau_0^k$, for example, by taking it as given at a small number, say, 0. This approach rules out taxing the initial capital stock via a so-called capital levy that would constitute a lump-sum tax, since $k_0$ is in fixed supply.[2]

> **[Note 2]**　According to our assumption on the technology in equation (16.2.3), capital is reversible and can be transformed back into the consumption good. Thus, the capital stock is a fixed factor for only one period at a time, so $\tau_0^k$ is the only tax that we need to restrict to ensure an interesting Ramsey problem.

### 16.4. Zero capital tax

Following Chamley (1986), we formulate the Ramsey problem as if the government chooses the after-tax rental rate of capital $\tilde r_t$, and the after-tax wage rate $\tilde w_t$:

$$\tilde r_t\equiv(1-\tau_t^k)r_t,\qquad \tilde w_t\equiv(1-\tau_t^n)w_t.$$

Using equations (16.2.18) and (16.2.4), Chamley expresses government tax revenues as

$$\begin{aligned} \tau_t^k r_t k_t+\tau_t^n w_t n_t&=(r_t-\tilde r_t)k_t+(w_t-\tilde w_t)n_t\\ &=F_k(t)k_t+F_n(t)n_t-\tilde r_t k_t-\tilde w_t n_t\\ &=F(k_t,n_t)-\tilde r_t k_t-\tilde w_t n_t. \end{aligned}$$

Substituting this expression into equation (16.2.5) consolidates the firm's first-order conditions with the government's budget constraint. The government's policy choice is also constrained by the aggregate resource constraint (16.2.3) and the household's first-order conditions (16.2.11). To solve the Ramsey problem, form a Lagrangian

$$\begin{aligned} L=\sum_{t=0}^{\infty}\beta^t\big\{&u(c_t,1-n_t)\\ &+\Psi_t\left[F(k_t,n_t)-\tilde r_t k_t-\tilde w_t n_t+\frac{b_{t+1}}{R_t}-b_t-g_t\right]\\ &+\theta_t[F(k_t,n_t)+(1-\delta)k_t-c_t-g_t-k_{t+1}]\\ &+\mu_{1t}[u_\ell(t)-u_c(t)\tilde w_t]\\ &+\mu_{2t}[u_c(t)-\beta u_c(t+1)(\tilde r_{t+1}+1-\delta)]\big\}, \end{aligned} \tag{16.4.1}$$

where $R_t=\tilde r_{t+1}+1-\delta$, as given by equation (16.2.12). Note that the household's budget constraint is not explicitly included because it is redundant when the government satisfies its budget constraint and the resource constraint holds.

The first-order condition for maximizing the Lagrangian (16.4.1) with respect to $k_{t+1}$ is

$$\theta_t=\beta\{\Psi_{t+1}[F_k(t+1)-\tilde r_{t+1}]+\theta_{t+1}[F_k(t+1)+1-\delta]\}. \tag{16.4.2}$$

The equation has a straightforward interpretation. A marginal increment of capital investment in period $t$ increases the quantity of available goods at time $t+1$ by the amount $[F_k(t+1)+1-\delta]$, which has a social marginal value $\theta_{t+1}$. In addition, there is an increase in tax revenues equal to $[F_k(t+1)-\tilde r_{t+1}]$, which enables the government to reduce its debt or other taxes by the same amount. The reduction of the “excess burden” equals $\Psi_{t+1}[F_k(t+1)-\tilde r_{t+1}]$. The sum of these two effects in period $t+1$ is discounted by the discount factor $\beta$ and set equal to the social marginal value of the initial investment good in period $t$, which is given by $\theta_t$.

Suppose that government expenditures stay constant after some period $T$, and assume that the solution to the Ramsey problem converges to a steady state; that is, all endogenous variables remain constant. Using equation (16.2.18a), the steady-state version of equation (16.4.2) is

$$\theta=\beta[\Psi(r-\tilde r)+\theta(r+1-\delta)]. \tag{16.4.3}$$

Now with a constant consumption stream, the steady-state version of the household's optimality condition for the choice of capital in equation (16.2.11b) is

$$1=\beta(\tilde r+1-\delta). \tag{16.4.4}$$

A substitution of equation (16.4.4) into equation (16.4.3) yields

$$(\theta+\Psi)(r-\tilde r)=0. \tag{16.4.5}$$

Since the marginal social value of goods $\theta$ is strictly positive and the marginal social value of reducing government debt or taxes $\Psi$ is nonnegative, it follows that $r$ must be equal to $\tilde r$, so that $\tau^k=0$. This analysis establishes the following celebrated result, versions of which were attained by Chamley (1986) and Judd (1985b).

**Proposition 1:** If there exists a steady-state Ramsey allocation, the associated limiting tax rate on capital is zero.

It is important to keep in mind that the zero tax on capital result pertains only to the limiting steady state. Our analysis is silent about how much capital is taxed in the transition period.

### 16.5. Primal approach to the Ramsey problem

In the formulation of the Ramsey problem in expression (16.4.1), Chamley reduced a pair of taxes $(\tau_t^k,\tau_t^n)$ and a pair of prices $(r_t,w_t)$ to just one pair of numbers $(\tilde r_t,\tilde w_t)$ by utilizing the firm's first-order conditions and equilibrium outcomes in factor markets. In a similar spirit, we will now eliminate all prices and taxes so that the government can be thought of as directly choosing a feasible allocation, subject to constraints that ensure the existence of prices and taxes such that the chosen allocation is consistent with the optimization behavior of households and firms. This primal approach to the Ramsey problem, as opposed to the dual approach in which tax rates are viewed as governmental decision variables, is used in Lucas and Stokey's (1983) analysis of an economy without capital. Here we will follow the setup of Jones, Manuelli, and Rossi (1997).

It is useful to compare our primal approach to the Ramsey problem with the formulation in (16.4.1). Following the derivations in section 16.2.2, the constraints associated with Lagrange multipliers $\Psi_t$ in (16.4.1) can be replaced with a single present-value budget constraint for either the government or the representative household. (One of them is redundant, since we are also imposing the aggregate resource constraint.) The problem simplifies nicely if we choose the present-value budget constraint of the household (16.2.14), in which future capital stocks have been eliminated with the use of no-arbitrage conditions. For convenience, we repeat the household's present-value budget constraint (16.2.14) here in the form:

$$\sum_{t=0}^{\infty}q_t^0 c_t=\sum_{t=0}^{\infty}q_t^0(1-\tau_t^n)w_t n_t+\left[(1-\tau_0^k)r_0+1-\delta\right]k_0+b_0. \tag{16.5.1}$$

In equation (16.5.1), $q_t^0$ is the Arrow-Debreu price

$$q_t^0=\prod_{i=0}^{t-1}R_i^{-1},\quad \forall t\ge 1; \tag{16.5.2}$$

with the numeraire $q_0^0=1$. Second, we use two constraints in expression (16.4.1) to replace prices $q_t^0$ and $(1-\tau_t^n)w_t$ in equation (16.5.1) with the household's marginal rates of substitution.

A stepwise summary of the primal approach is:

1. Obtain the first-order conditions of the household's and the firm's problems, as well as any arbitrage pricing conditions. Solve these conditions for $\{q_t^0,r_t,w_t,\tau_t^k,\tau_t^n\}_{t=0}^\infty$ as functions of the allocation $\{c_t,n_t,k_{t+1}\}_{t=0}^\infty$.

2. Substitute these expressions for taxes and prices in terms of the allocation into the household's present-value budget constraint. This is an intertemporal constraint involving only the allocation.

3. Solve for the Ramsey allocation by maximizing expression (16.2.1) subject to equation (16.2.3) and the “implementability condition” derived in step 2.

4. After the Ramsey allocation is solved, use the formulas from step 1 to find taxes and prices.

#### 16.5.1. Constructing the Ramsey plan

We now carry out the steps outlined in the preceding list of instructions.

*Step 1.* Let $\lambda$ be a Lagrange multiplier on the household's budget constraint (16.5.1). The first-order conditions for the household's problem are

$$c_t:\quad \beta^t u_c(t)-\lambda q_t^0=0,$$

$$n_t:\quad -\beta^t u_\ell(t)+\lambda q_t^0(1-\tau_t^n)w_t=0.$$

With the numeraire $q_0^0=1$, these conditions imply

$$q_t^0=\beta^t\frac{u_c(t)}{u_c(0)}, \tag{16.5.3a}$$

$$(1-\tau_t^n)w_t=\frac{u_\ell(t)}{u_c(t)}. \tag{16.5.3b}$$

As before, we can derive the arbitrage condition (16.2.12), which now reads

$$\frac{q_t^0}{q_{t+1}^0}=(1-\tau_{t+1}^k)r_{t+1}+1-\delta. \tag{16.5.4}$$

Profit maximization and factor market equilibrium imply equations (16.2.18).

*Step 2.* Substitute equations (16.5.3) and $r_0=F_k(0)$ into equation (16.5.1), so that we can write the household's budget constraint as

$$\sum_{t=0}^{\infty}\beta^t[u_c(t)c_t-u_\ell(t)n_t]-A=0, \tag{16.5.5}$$

where $A$ is given by

$$A=A(c_0,n_0,\tau_0^k,b_0)=u_c(0)\left\{\left[(1-\tau_0^k)F_k(0)+1-\delta\right]k_0+b_0\right\}. \tag{16.5.6}$$

*Step 3.* The Ramsey problem is to choose an allocation to maximize expression (16.2.1) subject to equation (16.5.5) and the feasibility constraint (16.2.3). As before, we proceed by assuming that government expenditures are small enough that the problem has a convex constraint set and that we can approach it using Lagrangian methods. In particular, let $\Phi$ be a Lagrange multiplier on equation (16.5.5) and define

$$V(c_t,n_t,\Phi)=u(c_t,1-n_t)+\Phi[u_c(t)c_t-u_\ell(t)n_t]. \tag{16.5.7}$$

Then form the Lagrangian

$$J=\sum_{t=0}^{\infty}\beta^t\{V(c_t,n_t,\Phi)+\theta_t[F(k_t,n_t)+(1-\delta)k_t-c_t-g_t-k_{t+1}]\}-\Phi A, \tag{16.5.8}$$

where $\{\theta_t\}_{t=0}^\infty$ is a sequence of Lagrange multipliers on the sequence of feasibility conditions (16.2.3). For given $k_0$ and $b_0$, we fix $\tau_0^k$ and maximize $J$ with respect to $\{c_t,n_t,k_{t+1}\}_{t=0}^\infty$. First-order conditions for this problem are[3]

$$c_t:\quad V_c(t)=\theta_t,\quad t\ge 1$$

$$n_t:\quad V_n(t)=-\theta_t F_n(t),\quad t\ge 1$$

$$k_{t+1}:\quad \theta_t=\beta\theta_{t+1}[F_k(t+1)+1-\delta],\quad t\ge 0$$

$$c_0:\quad V_c(0)=\theta_0+\Phi A_c$$

$$n_0:\quad V_n(0)=-\theta_0 F_n(0)+\Phi A_n.$$

> **[Note 3]**　Comparing the first-order condition for $k_{t+1}$ to the earlier one in equation (16.4.2), obtained under Chamley's alternative formulation of the Ramsey problem, note that the Lagrange multiplier $\theta_t$ is different across formulations. Specifically, the present specification of the objective function $V$ subsumes parts of the household's present-value budget constraint. To bring out this difference, a more informative notation would be to write $V_j(t,\Phi)$ for $j=c,n$ rather than just $V_j(t)$.

These conditions become

$$V_c(t)=\beta V_c(t+1)[F_k(t+1)+1-\delta],\quad t\ge 1 \tag{16.5.9a}$$

$$V_n(t)=-V_c(t)F_n(t),\quad t\ge 1 \tag{16.5.9b}$$

$$V_c(0)-\Phi A_c=\beta V_c(1)[F_k(1)+1-\delta], \tag{16.5.9c}$$

$$V_n(0)=[\Phi A_c-V_c(0)]F_n(0)+\Phi A_n. \tag{16.5.9d}$$

To these we add equations (16.2.3) and (16.5.5), which we repeat here for convenience:

$$c_t+g_t+k_{t+1}=F(k_t,n_t)+(1-\delta)k_t,\quad t\ge 0 \tag{16.5.10a}$$

$$\sum_{t=0}^{\infty}\beta^t[u_c(t)c_t-u_\ell(t)n_t]-A=0. \tag{16.5.10b}$$

We seek an allocation $\{c_t,n_t,k_{t+1}\}_{t=0}^\infty$, and a multiplier $\Phi$ that satisfies the system of difference equations formed by equations (16.5.9)–(16.5.10).[4]

*Step 4:* After an allocation has been found, obtain $q_t^0$ from equation (16.5.3a), $r_t$ from equation (16.2.18a), $w_t$ from equation (16.2.18b), $\tau_t^n$ from equation (16.5.3b), and finally $\tau_t^k$ from equation (16.5.4).

> **[Note 4]**　This system of nonlinear equations can be solved iteratively. First, fix $\Phi$, and solve equations (16.5.9) and (16.5.10a) for an allocation. Then check the implementability condition (16.5.10b), and increase or decrease $\Phi$ depending on whether the budget is in deficit or surplus. Note that the multiplier $\Phi$ is nonnegative because we are facing the constraint that the left-hand side of equation (16.5.10b) is greater than or equal to zero. That is, we are constrained by the equilibrium outcome that households fully exhaust their incomes and, hence, are not free to choose households' expenditures strictly less than their incomes.

#### 16.5.2. Revisiting a zero capital tax

Consider the special case in which there is a $T\ge 0$ for which $g_t=g$ for all $t\ge T$. Assume that there exists a solution to the Ramsey problem and that it converges to a time-invariant allocation, so that $c$, $n$, and $k$ are constant after some time. Then because $V_c(t)$ converges to a constant, the stationary version of equation (16.5.9a) implies

$$1=\beta(F_k+1-\delta). \tag{16.5.11}$$

Now because $c_t$ is constant in the limit, equation (16.5.3a) implies that $(q_t^0/q_{t+1}^0)\rightarrow\beta^{-1}$ as $t\rightarrow\infty$. Then the no-arbitrage condition for capital (16.5.4) becomes

$$1=\beta\left[(1-\tau^k)F_k+1-\delta\right]. \tag{16.5.12}$$

Equalities (16.5.11) and (16.5.12) imply that $\tau^k=0$.

### 16.6. Taxation of initial capital

Thus far, we have set $\tau_0^k$ at zero (or some other small fixed number). Now suppose that the government is free to choose $\tau_0^k$. The derivative of $J$ in equation (16.5.8) with respect to $\tau_0^k$ is

$$\frac{\partial J}{\partial \tau_0^k}=\Phi u_c(0)F_k(0)k_0, \tag{16.6.1}$$

which is strictly positive for all $\tau_0^k$ as long as $\Phi>0$. The nonnegative Lagrange multiplier $\Phi$ measures the utility costs of raising government revenues through distorting taxes. Without distortionary taxation, a competitive equilibrium would attain the first-best outcome for the representative household, and $\Phi$ would be equal to zero, so that the household's (or equivalently, by Walras' Law, the government's) present-value budget constraint would not constrain the Ramsey planner beyond the technology constraints (16.2.3). In contrast, when the government has to use some of the tax rates $\{\tau_t^n,\tau_{t+1}^k\}_{t=0}^\infty$, the multiplier $\Phi$ is strictly positive and reflects the welfare cost of the distorted margins, implicit in the present-value budget constraint (16.5.10b), that govern the household's optimization behavior.

By raising $\tau_0^k$ and thereby increasing the revenues from lump-sum taxation of $k_0$, the government reduces its need to rely on future distortionary taxation, and hence the value of $\Phi$ falls. In fact, the ultimate implication of condition (16.6.1) is that the government should set $\tau_0^k$ high enough to drive $\Phi$ down to zero. In other words, the government should raise all revenues through a time 0 capital levy, then lend the proceeds to the private sector and finance government expenditures by using the interest from the loan; this would enable the government to set $\tau_t^n=0$ for all $t\ge 0$ and $\tau_t^k=0$ for all $t\ge 1$.

### 16.7. Nonzero capital tax due to incomplete taxation

The result that the limiting capital tax should be zero hinges on a complete set of flat-rate taxes. The consequences of incomplete taxation are illustrated by Correia (1996), who introduces an additional production factor $z_t$ in fixed supply $z_t=Z$ that cannot be taxed, $\tau_t^z=0$.

The new production function $F(k_t,n_t,z_t)$ exhibits constant returns to scale in all of its inputs. Profit maximization implies that the rental price of the new factor equals its marginal product:

$$p_t^z=F_z(t).$$

The only change to the household's present-value budget constraint (16.5.1) is that a stream of revenues is added to the right side:

$$\sum_{t=0}^{\infty}q_t^0 p_t^z Z.$$

Following our scheme of constructing the Ramsey plan, step 2 yields the following implementability condition:

$$\sum_{t=0}^{\infty}\beta^t\{u_c(t)[c_t-F_z(t)Z]-u_\ell(t)n_t\}-A=0, \tag{16.7.1}$$

where $A$ remains defined by equation (16.5.6). In step 3 we formulate

$$\begin{aligned} V(c_t,n_t,k_t,\Phi)&=u(c_t,1-n_t)\\ &+\Phi\{u_c(t)[c_t-F_z(t)Z]-u_\ell(t)n_t\}. \end{aligned} \tag{16.7.2}$$

In contrast to equation (16.5.7), $k_t$ enters now as an argument in $V$ because of the presence of the marginal product of the factor $Z$ (but we have chosen to suppress the quantity $Z$ itself, since it is in fixed supply).

Except for these changes of the functions $F$ and $V$, the Lagrangian of the Ramsey problem is the same as equation (16.5.8). The first-order condition with respect to $k_{t+1}$ is

$$\theta_t=\beta V_k(t+1)+\beta\theta_{t+1}[F_k(t+1)+1-\delta]. \tag{16.7.3}$$

Assuming the existence of a steady state, the stationary version of equation (16.7.3) becomes

$$1=\beta(F_k+1-\delta)+\beta\frac{V_k}{\theta}. \tag{16.7.4}$$

Condition (16.7.4) and the no-arbitrage condition for capital (16.5.12) imply an optimal value for $\tau^k$:

$$\tau^k=\frac{-V_k}{\theta F_k}=\frac{\Phi u_c Z}{\theta F_k}F_{zk}.$$

As discussed earlier, in a second-best solution with distortionary taxation, $\Phi>0$, so the limiting tax rate on capital is zero only if $F_{zk}=0$. Moreover, the sign of $\tau^k$ depends on the direction of the effect of capital on the marginal product of the untaxed factor $Z$. If $k$ and $Z$ are complements, the limiting capital tax is positive, and it is negative in the case where the two factors are substitutes.

Other examples of a nonzero limiting capital tax are presented by Stiglitz (1987) and Jones, Manuelli, and Rossi (1997), who assume that two types of labor must be taxed at the same tax rate. Once again, the incompleteness of the tax system makes the optimal capital tax depend on how capital affects the marginal products of the other factors.

### 16.8. A stochastic economy

We now turn to optimal taxation in a stochastic version of our economy. With the notation of chapter 8, we follow the setups of Zhu (1992) and Chari, Christiano, and Kehoe (1994). The stochastic state $s_t$ at time $t$ determines an exogenous shock both to the production function $F(\cdot,\cdot,s_t)$ and to government purchases $g_t(s_t)$. We use the history of events $s^t$ to define history-contingent commodities: $c_t(s^t)$, $\ell_t(s^t)$, and $n_t(s^t)$ are the household's consumption, leisure, and labor at time $t$ given history $s^t$, and $k_{t+1}(s^t)$ denotes the capital stock carried over to next period $t+1$. Following our earlier convention, $u_c(s^t)$ and $F_k(s^t)$ and so on denote the values of the indicated objects at time $t$ for history $s^t$, evaluated at an allocation to be understood from the context.

The household's preferences are ordered by

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)u[c_t(s^t),\ell_t(s^t)]. \tag{16.8.1}$$

The production function has constant returns to scale in labor and capital. Feasibility requires that

$$c_t(s^t)+g_t(s_t)+k_{t+1}(s^t)=F\left[k_t(s^{t-1}),n_t(s^t),s_t\right]+(1-\delta)k_t(s^{t-1}). \tag{16.8.2}$$

#### 16.8.1. Government

Given history $s^t$ at time $t$, the government finances its exogenous purchase $g_t(s_t)$ and any debt obligation by levying flat-rate taxes on earnings from capital at rate $\tau_t^k(s^t)$ and from labor at rate $\tau_t^n(s^t)$, and by issuing state-contingent debt. Let $b_{t+1}(s_{t+1}|s^t)$ be government indebtedness to the private sector at the beginning of period $t+1$ if event $s_{t+1}$ is realized. This state-contingent asset is traded in period $t$ at the price $p_t(s_{t+1}|s^t)$, in terms of time $t$ goods. The government's budget constraint becomes

$$\begin{aligned} g_t(s_t)=&\tau_t^k(s^t)r_t(s^t)k_t(s^{t-1})+\tau_t^n(s^t)w_t(s^t)n_t(s^t)\\ &+\sum_{s_{t+1}}p_t(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)-b_t(s_t|s^{t-1}), \end{aligned} \tag{16.8.3}$$

where $r_t(s^t)$ and $w_t(s^t)$ are the market-determined rental rate of capital and the wage rate for labor, respectively.

#### 16.8.2. Household

The representative household chooses $\{c_t(s^t),n_t(s^t),k_{t+1}(s^t),b_{t+1}(s_{t+1}|s^t)\}_{t=0}^\infty$ to maximize expression (16.8.1) subject to the following sequence of budget constraints:

$$\begin{aligned} c_t(s^t)+k_{t+1}(s^t)+\sum_{s_{t+1}}p_t(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)&=[1-\tau_t^k(s^t)]r_t(s^t)k_t(s^{t-1})+[1-\tau_t^n(s^t)]w_t(s^t)n_t(s^t)\\ &+(1-\delta)k_t(s^{t-1})+b_t(s_t|s^{t-1})\quad \forall t. \end{aligned} \tag{16.8.4}$$

The first-order conditions for this problem imply

$$\frac{u_\ell(s^t)}{u_c(s^t)}=[1-\tau_t^n(s^t)]w_t(s^t), \tag{16.8.5a}$$

$$p_t(s_{t+1}|s^t)=\beta\frac{\pi_{t+1}(s^{t+1})}{\pi_t(s^t)}\frac{u_c(s^{t+1})}{u_c(s^t)}, \tag{16.8.5b}$$

$$u_c(s^t)=\beta E_t\{u_c(s^{t+1})\cdot[(1-\tau_{t+1}^k(s^{t+1}))r_{t+1}(s^{t+1})+1-\delta]\}, \tag{16.8.5c}$$

where $E_t$ is the mathematical expectation conditional on information available at time $t$, i.e., history $s^t$:

$$E_t x_{t+1}(s^{t+1})=\sum_{s^{t+1}|s^t}\frac{\pi_{t+1}(s^{t+1})}{\pi_t(s^t)}x_{t+1}(s^{t+1})=\sum_{s^{t+1}|s^t}\pi_{t+1}(s^{t+1}|s^t)x_{t+1}(s^{t+1}),$$

where the summation over $s^{t+1}|s^t$ means that we sum over all possible histories $\tilde s^{t+1}$ such that $\tilde s^t=s^t$.

Corresponding to the no-arbitrage condition (16.2.12) in the nonstochastic economy, conditions (16.8.5b) and (16.8.5c) imply

$$1=\sum_{s_{t+1}}p_t(s_{t+1}|s^t)\{[1-\tau_{t+1}^k(s^{t+1})]r_{t+1}(s^{t+1})+1-\delta\}. \tag{16.8.6}$$

And once again, this no-arbitrage condition can be obtained by consolidating the budget constraints of two consecutive periods. Multiply the time $t+1$ version of equation (16.8.4) by $p_t(s_{t+1}|s^t)$ and sum over all realizations $s_{t+1}$. The resulting expression can be substituted into equation (16.8.4) by eliminating $\sum_{s_{t+1}}p_t(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)$. To rule out arbitrage transactions in capital and state-contingent assets, the term multiplying $k_{t+1}(s^t)$ must be zero; this approach amounts to imposing condition (16.8.6). Similar no-arbitrage arguments were made in chapters 8 and 13.

As before, by repeated substitution of one-period budget constraints, we can obtain the household's present-value budget constraint:

$$\begin{aligned} \sum_{t=0}^{\infty}\sum_{s^t}q_t^0(s^t)c_t(s^t)=&\sum_{t=0}^{\infty}\sum_{s^t}q_t^0(s^t)[1-\tau_t^n(s^t)]w_t(s^t)n_t(s^t)\\ &+[(1-\tau_0^k)r_0+1-\delta]k_0+b_0, \end{aligned} \tag{16.8.7}$$

where we denote time 0 variables by the time subscript 0. The price system $q_t^0(s^t)$ conforms to the following formula, versions of which were displayed in chapter 8:

$$q_{t+1}^0(s^{t+1})=p_t(s_{t+1}|s^t)q_t^0(s^t)=\beta^{t+1}\pi_{t+1}(s^{t+1})\frac{u_c(s^{t+1})}{u_c(s^0)}. \tag{16.8.8}$$

Alternatively, equilibrium price (16.8.8) can be computed from the first-order conditions for maximizing expression (16.8.1) subject to equation (16.8.7) (and choosing the numeraire $q_0^0=1$). Furthermore, the no-arbitrage condition (16.8.6) can be expressed as

$$q_t^0(s^t)=\sum_{s^{t+1}|s^t}q_{t+1}^0(s^{t+1})\cdot\{[1-\tau_{t+1}^k(s^{t+1})]r_{t+1}(s^{t+1})+1-\delta\}. \tag{16.8.9}$$

In deriving the present-value budget constraint (16.8.7), we imposed two transversality conditions that specify that for any infinite history $s^\infty$,

$$\lim_{t\rightarrow+\infty}q_t^0(s^t)k_{t+1}(s^t)=0, \tag{16.8.10a}$$

$$\lim_{t\rightarrow+\infty}\sum_{s_{t+1}}q_{t+1}^0(\{s_{t+1},s^t\})b_{t+1}(s_{t+1}|s^t)=0, \tag{16.8.10b}$$

where the limits are taken over sequences of histories $s^t$ contained in the infinite history $s^\infty$.

#### 16.8.3. Firms

The static maximization problem of the representative firm remains the same. Thus, in a competitive equilibrium, production factors are paid their marginal products:

$$r_t(s^t)=F_k(s^t), \tag{16.8.11a}$$

$$w_t(s^t)=F_n(s^t). \tag{16.8.11b}$$

### 16.9. Indeterminacy of debt and capital taxes

Consider a feasible government policy $\{g_t(s_t),\tau_t^k(s^t),\tau_t^n(s^t),b_{t+1}(s_{t+1}|s^t);\forall s^t,s_{t+1}\}_{t\ge 0}$ with associated competitive allocation $\{c_t(s^t),n_t(s^t),k_{t+1}(s^t);\forall s^t\}_{t\ge 0}$. Note that the labor tax is uniquely determined by equations (16.8.5a) and (16.8.11b). However, there are infinitely many plans for state-contingent debt and capital taxes that can implement a particular competitive allocation.

Intuition for the indeterminacy of state-contingent debt and capital taxes can be gleaned from the household's first-order condition (16.8.5c), which states that capital tax rates affect the household's intertemporal allocation by changing the current market value of after-tax returns on capital. If a different set of capital taxes induces the same current market value of after-tax returns on capital, then they will also be consistent with the same competitive allocation. It remains only to verify that the change of capital tax receipts in different states can be offset by restructuring the government's issue of state-contingent debt. Zhu (1992) shows how such feasible alternative policies can be constructed.

Let $\{\epsilon_t(s^t);\forall s^t\}_{t\ge 0}$ be a random process such that

$$E_t u_c(s^{t+1})\epsilon_{t+1}(s^{t+1})r_{t+1}(s^{t+1})=0. \tag{16.9.1}$$

We can then construct an alternative policy for capital taxes and state-contingent debt, $\{\hat\tau_t^k(s^t),\hat b_{t+1}(s_{t+1}|s^t);\forall s^t,s_{t+1}\}_{t\ge 0}$, as follows:

$$\hat\tau_0^k=\tau_0^k, \tag{16.9.2a}$$

$$\hat\tau_{t+1}^k(s^{t+1})=\tau_{t+1}^k(s^{t+1})+\epsilon_{t+1}(s^{t+1}), \tag{16.9.2b}$$

$$\hat b_{t+1}(s_{t+1}|s^t)=b_{t+1}(s_{t+1}|s^t)+\epsilon_{t+1}(s^{t+1})r_{t+1}(s^{t+1})k_{t+1}(s^t), \tag{16.9.2c}$$

for $t\ge 0$. Compared to the original fiscal policy, we can verify that this alternative policy does not change the following:

1. The household's intertemporal consumption choice, governed by first-order condition (16.8.5c).

2. The current market value of all government debt issued at time $t$, when discounted with the equilibrium expression for $p_t(s_{t+1}|s^t)$ in equation (16.8.5b).

3. The government's revenue from capital taxation net of maturing government debt in any state $s^{t+1}$.

Thus, the alternative policy is feasible and leaves the competitive allocation unchanged.

Since there are infinitely many ways of constructing sequences of random variables $\{\epsilon_t(s^t)\}$ that satisfy equation (16.9.1), it follows that the competitive allocation can be implemented by many different plans for capital taxes and state-contingent debt. It is instructive to consider two special cases where there is no uncertainty one period ahead about one of the two policy instruments. We first take the case of risk-free one-period bonds. In period $t$, the government issues bonds that promise to pay $\bar b_{t+1}(s^t)$ at time $t+1$ with certainty. Let the amount of bonds be such that their present market value is the same as that for the original fiscal plan,

$$\sum_{s_{t+1}}p_t(s_{t+1}|s^t)\bar b_{t+1}(s^t)=\sum_{s_{t+1}}p_t(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t).$$

After invoking the equilibrium expression for prices (16.8.5b), we can solve for the constant $\bar b_{t+1}(s^t)$

$$\bar b_{t+1}(s^t)=\frac{E_t u_c(s^{t+1})b_{t+1}(s_{t+1}|s^t)}{E_t u_c(s^{t+1})}. \tag{16.9.3}$$

The change in capital taxes needed to offset this shift to risk-free bonds is then implied by equation (16.9.2c):

$$\epsilon_{t+1}(s^{t+1})=\frac{\bar b_{t+1}(s^t)-b_{t+1}(s_{t+1}|s^t)}{r_{t+1}(s^{t+1})k_{t+1}(s^t)}. \tag{16.9.4}$$

We can check that equations (16.9.3) and (16.9.4) describe a permissible policy by substituting these expressions into equation (16.9.1) and verifying that the restriction is indeed satisfied.

Next, we examine a policy where the capital tax is not contingent on the realization of the current state but is already set in the previous period. Let $\bar\tau_{t+1}(s^t)$ be the capital tax rate in period $t+1$, conditional on information at time $t$. We choose $\bar\tau_{t+1}(s^t)$ so that the household's first-order condition (16.8.5c) is unaffected:

$$E_t\{u_c(s^{t+1})[(1-\bar\tau_{t+1}^k(s^t))r_{t+1}(s^{t+1})+1-\delta]\}=E_t\{u_c(s^{t+1})[(1-\tau_{t+1}^k(s^{t+1}))r_{t+1}(s^{t+1})+1-\delta]\},$$

which gives

$$\bar\tau_{t+1}^k(s^t)=\frac{E_t u_c(s^{t+1})\tau_{t+1}^k(s^{t+1})r_{t+1}(s^{t+1})}{E_t u_c(s^{t+1})r_{t+1}(s^{t+1})}. \tag{16.9.5}$$

Thus, the alternative policy in equations (16.9.2) with capital taxes known one period in advance is accomplished by setting

$$\epsilon_{t+1}(s^{t+1})=\bar\tau_{t+1}^k(s^t)-\tau_{t+1}^k(s^{t+1}).$$

### 16.10. A Ramsey plan under uncertainty

We now ask what competitive allocation should be chosen by a benevolent government; that is, we solve the Ramsey problem for the stochastic economy. The computational strategy is in principle the same given in our recipe for a nonstochastic economy.

Step 1, in which we use private first-order conditions to solve for prices and taxes in terms of the allocation, has already been accomplished with equations (16.8.5a), (16.8.8), (16.8.9), and (16.8.11). In step 2, we use these expressions to eliminate prices and taxes from the household's present-value budget constraint (16.8.7), which leaves us with

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)[u_c(s^t)c_t(s^t)-u_\ell(s^t)n_t(s^t)]-A=0, \tag{16.10.1}$$

where $A$ is still given by equation (16.5.6). Proceeding to step 3, we define

$$V[c_t(s^t),n_t(s^t),\Phi]=u[c_t(s^t),1-n_t(s^t)]+\Phi[u_c(s^t)c_t(s^t)-u_\ell(s^t)n_t(s^t)], \tag{16.10.2}$$

where $\Phi$ is a Lagrange multiplier on equation (16.10.1). Then form the Lagrangian

$$\begin{aligned} J=\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\{&V[c_t(s^t),n_t(s^t),\Phi]\\ &+\theta_t(s^t)[F(k_t(s^{t-1}),n_t(s^t),s_t)+(1-\delta)k_t(s^{t-1})\\ &-c_t(s^t)-g_t(s_t)-k_{t+1}(s^t)]\}-\Phi A, \end{aligned} \tag{16.10.3}$$

where $\{\theta_t(s^t);\forall s^t\}_{t\ge 0}$ is a sequence of Lagrange multipliers. For given $k_0$ and $b_0$, we fix $\tau_0^k$ and maximize $J$ with respect to $\{c_t(s^t),n_t(s^t),k_{t+1}(s^t);\forall s^t\}_{t\ge 0}$.

The first-order conditions for the Ramsey problem are

$$c_t(s^t):\quad V_c(s^t)=\theta_t(s^t),\quad t\ge 1;$$

$$n_t(s^t):\quad V_n(s^t)=-\theta_t(s^t)F_n(s^t),\quad t\ge 1;$$

$$k_{t+1}(s^t):\quad \theta_t(s^t)=\beta\sum_{s^{t+1}|s^t}\frac{\pi_{t+1}(s^{t+1})}{\pi_t(s^t)}\theta_{t+1}(s^{t+1})\cdot[F_k(s^{t+1})+1-\delta],\quad t\ge 0;$$

where we have left out the conditions for $c_0$ and $n_0$, which are different because they include terms related to the initial stocks of capital and bonds. The first-order conditions for the problem imply, for $t\ge 1$,

$$V_c(s^t)=\beta E_t V_c(s^{t+1})[F_k(s^{t+1})+1-\delta], \tag{16.10.4a}$$

$$V_n(s^t)=-V_c(s^t)F_n(s^t). \tag{16.10.4b}$$

These expressions reveal an interesting property of the Ramsey allocation. If the stochastic process $s$ is Markov, equations (16.10.4) suggest that the allocations from period 1 onward can be described by time-invariant allocation rules $c(s,k)$, $n(s,k)$, and $k'(s,k)$.[5]

> **[Note 5]**　To emphasize that the second-best allocation depends critically on the extent to which the government has to resort to distortionary taxation, we might want to include the constant $\Phi$ as an explicit argument in $c(s,k)$, $n(s,k)$, and $k'(s,k)$.

### 16.11. Ex ante capital tax varies around zero

In a nonstochastic economy, we proved that if the equilibrium converges to a steady state, then the optimal limiting capital tax is zero. The counterpart to a steady state in a stochastic economy is a stationary equilibrium. Therefore, we now assume that the process on $s$ follows a Markov process with transition probabilities $\pi(s'|s)\equiv\text{Prob}(s_{t+1}=s'|s_t=s)$. As noted in the previous section, this assumption implies that the allocation rules are time-invariant functions of $(s,k)$.

If the economy converges to a stationary equilibrium, the stochastic process $\{s_t,k_t\}$ is a stationary, ergodic Markov process on the compact set $\mathbf S\times[0,\bar k]$ where $\mathbf S$ is a finite set of possible realizations for $s_t$ and $\bar k$ is an upper bound on the capital stock.[6]

> **[Note 6]**　An upper bound on the capital stock can be constructed as follows:
>
> $$\bar k=\max\{\bar k(s):F[\bar k(s),1,s]=\delta\bar k(s);\ s\in\mathbf S\}.$$

Because of the indeterminacy of state-contingent government debt and capital taxes, it is not possible uniquely to characterize a stationary distribution of realized capital tax rates, but we can study the *ex ante* capital tax rate

$$\bar\tau_{t+1}^k(s^t)=\frac{\sum_{s_{t+1}}p_t(s_{t+1}|s^t)\tau_{t+1}^k(s^{t+1})r_{t+1}(s^{t+1})}{\sum_{s_{t+1}}p_t(s_{t+1}|s^t)r_{t+1}(s^{t+1})} \tag{16.11.1}$$

defined as the ratio of current market value of taxes on capital income to the present market value of capital income. After invoking the equilibrium price of equation (16.8.5b), we see that this expression is identical to equation (16.9.5). Recall that equation (16.9.5) resolved the indeterminacy of the Ramsey plan by pinning down a unique fixed capital tax rate for period $t+1$ conditional on information at time $t$. It follows that the alternative interpretation of $\bar\tau_{t+1}^k(s^t)$ in equation (16.11.1) as the *ex ante* capital tax rate offers a unique measure across the multiplicity of capital tax schedules under the Ramsey plan. Moreover, it is quite intuitive that one way for the government to tax away, in present value terms, a fraction $\bar\tau_{t+1}^k(s^t)$ of next period's capital income is to set a constant tax rate exactly equal to that number.

Let $P^\infty(\cdot)$ be the probability measure over the outcomes in such a stationary equilibrium. We now state the proposition of Zhu (1992) that the *ex ante* capital tax rate in a stationary equilibrium either equals zero or varies around zero.

**Proposition 2:** If there exists a stationary Ramsey allocation, the *ex ante* capital tax rate is such that

(a) either $P^\infty(\bar\tau_t^k=0)=1$, or $P^\infty(\bar\tau_t^k>0)>0$ and $P^\infty(\bar\tau_t^k<0)>0$;

(b) $P^\infty(\bar\tau_t^k=0)=1$ if and only if $P^\infty[V_c(c_t,n_t,\Phi)/u_c(c_t,\ell_t)=\Lambda]=1$ for some constant $\Lambda$.

A sketch of the proof is provided in the next subsection. Let us just add here that the two possibilities with respect to the *ex ante* capital tax rate are not vacuous. One class of utilities that imply $P^\infty(\bar\tau_t^k=0)=1$ is

$$u(c_t,\ell_t)=\frac{c_t^{1-\sigma}}{1-\sigma}+v(\ell_t),$$

for which the ratio $V_c(c_t,n_t,\Phi)/u_c(c_t,\ell_t)$ is equal to $[1+\Phi(1-\sigma)]$, which plays the role of the constant $\Lambda$ required by Proposition 2. Chari, Christiano, and Kehoe (1994) solve numerically for Ramsey plans when the preferences do not satisfy this condition. In their simulations, the *ex ante* tax on capital income remains approximately equal to zero.

To revisit the result on the optimality of a zero capital tax in a nonstochastic economy, it is trivially true that the ratio $V_c(c_t,n_t,\Phi)/u_c(c_t,\ell_t)$ is constant in a nonstochastic steady state. In a stationary equilibrium of a stochastic economy, Proposition 2 extends this result: for some utility functions, the Ramsey plan prescribes a zero *ex ante* capital tax rate that can be implemented by setting a zero tax on capital income. But except for such special classes of preferences, Proposition 2 states that the *ex ante* capital tax rate should fluctuate around zero, in the sense that $P^\infty(\bar\tau_t^k>0)>0$ and $P^\infty(\bar\tau_t^k<0)>0$.

#### 16.11.1. Sketch of the proof of Proposition 2

Note from equation (16.11.1) that $\bar\tau_{t+1}^k(s^t)\ge(\le)0$ if and only if

$$\sum_{s_{t+1}}p_t(s_{t+1}|s^t)\tau_{t+1}^k(s^{t+1})r_{t+1}(s^{t+1})\ge(\le)0,$$

which, together with equation (16.8.6), implies

$$1\le(\ge)\sum_{s_{t+1}}p_t(s_{t+1}|s^t)[r_{t+1}(s^{t+1})+1-\delta].$$

Substituting equations (16.8.5b) and (16.8.11a) into this expression yields

$$u_c(s^t)\le(\ge)\beta E_t u_c(s^{t+1})[F_k(s^{t+1})+1-\delta] \tag{16.11.2}$$

if and only if $\bar\tau_{t+1}^k(s^t)\ge(\le)0$.

Define

$$H(s^t)\equiv\frac{V_c(s^t)}{u_c(s^t)}. \tag{16.11.3}$$

Using equation (16.10.4a), we have

$$u_c(s^t)H(s^t)=\beta E_t u_c(s^{t+1})H(s^{t+1})[F_k(s^{t+1})+1-\delta]. \tag{16.11.4}$$

By formulas (16.11.2) and (16.11.4), $\bar\tau_{t+1}^k(s^t)\ge(\le)0$ if and only if

$$H(s^t)\ge(\le)\frac{E_t\omega(s^{t+1})H(s^{t+1})}{E_t\omega(s^{t+1})}, \tag{16.11.5}$$

where $\omega(s^{t+1})\equiv u_c(s^{t+1})[F_k(s^{t+1})+1-\delta]$.

Since a stationary Ramsey equilibrium has time-invariant allocation rules $c(s,k)$, $n(s,k)$, and $k'(s,k)$, it follows that $\bar\tau_{t+1}^k(s^t)$, $H(s^t)$, and $\omega(s^t)$ can also be expressed as functions of $(s,k)$. The stationary version of expression (16.11.5) with transition probabilities $\pi(s'|s)$ becomes

$$\bar\tau^k(s,k)\ge(\le)0\quad\text{if and only if}$$

$$H(s,k)\ge(\le)\frac{\sum_{s'}\pi(s'|s)\omega[s',k'(s,k)]H[s',k'(s,k)]}{\sum_{s'}\pi(s'|s)\omega[s',k'(s,k)]}\equiv\Gamma H(s,k). \tag{16.11.6}$$

Note that the operator $\Gamma$ is a weighted average of $H[s',k'(s,k)]$ and that it has the property that $\Gamma H^*=H^*$ for any constant $H^*$.

Under some regularity conditions, $H(s,k)$ attains a minimum $H^-$ and a maximum $H^+$ in the stationary equilibrium. That is, there exist equilibrium states $(s^-,k^-)$ and $(s^+,k^+)$ such that

$$P^\infty[H(s,k)\ge H^-]=1, \tag{16.11.7a}$$

$$P^\infty[H(s,k)\le H^+]=1, \tag{16.11.7b}$$

where $H^-=H(s^-,k^-)$ and $H^+=H(s^+,k^+)$. We will now show that if

$$P^\infty[H(s,k)\ge\Gamma H(s,k)]=1, \tag{16.11.8a}$$

or

$$P^\infty[H(s,k)\le\Gamma H(s,k)]=1, \tag{16.11.8b}$$

then there must exist a constant $H^*$ such that

$$P^\infty[H(s,k)=H^*]=1. \tag{16.11.8c}$$

First, take equation (16.11.8a) and consider the state $(s,k)=(s^-,k^-)$ that is associated with a set of possible states in the next period, $\{s',k'(s,k);\forall s'\in\mathbf S\}$. By equation (16.11.7a), $H(s',k')\ge H^-$, and since $H(s,k)=H^-$, condition (16.11.8a) implies that $H(s',k')=H^-$. We can repeat the same argument for each $(s',k')$, and thereafter for the equilibrium states that they map into, and so on. Thus, using the ergodicity of $\{s_t,k_t\}$, we obtain equation (16.11.8c) with $H^*=H^-$. A similar reasoning can be applied to equation (16.11.8b), but we now use $(s,k)=(s^+,k^+)$ and equation (16.11.7b) to show that equation (16.11.8c) is implied.

By the correspondence in expression (16.11.6) we have established part (a) of Proposition 2. Part (b) follows after recalling definition (16.11.3); the constant $H^*$ in equation (16.11.8c) is the sought-after $\Lambda$.
