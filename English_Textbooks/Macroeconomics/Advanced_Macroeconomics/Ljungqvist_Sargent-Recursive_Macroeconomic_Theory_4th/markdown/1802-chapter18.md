---
title: "Chapter 18 Incomplete Markets Models"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "852-877"
printed_pages: "813-838"
transcribed: "2026-12-24"
---

## Chapter 18 Incomplete Markets Models

This is the version of the quantity theory of money that prevails in this model. Price levels $p_t$ for all $t\geq 0$ increase proportionately with $M_0$.

Since there are generally multiple stationary equilibrium inflation rates, which one should we select? We recommend choosing the one with the highest rate of return to currency, that is, the lowest inflation tax. This selection gives “classical” comparative statics: increasing $G$ causes $r$ to fall. In distinct but related settings, Marcet and Sargent (1989) and Bruno and Fischer (1990) give learning procedures that select the same equilibrium we have recommended. Marimon and Sunder (1993) describe experiments with human subjects that support this selection rule.

Alterations in the debt limit $\phi$ affect the inflation rate. Raising $\phi$ causes the $Ea(r)$ curve to shift to the left, and lowers $r$. It is even possible for such an increase in $\phi$ to cause all stationary equilibria to vanish. This experiment indicates why governments intent on raising seigniorage might want to restrict private borrowing. See Bryant and Wallace (1984) for an extensive theoretical elaboration of this and related points. See Sargent and Velde (1995) for a practical example from the French Revolution.

### 18.12. Exchange rate indeterminacy

We can modify the preceding model to display a version of Kareken and Wallace's (1980) theory of exchange rate indeterminacy. Consider a model consisting of two countries, each of which is a Bewley economy with stationary money demand function $Ea_i(r)$ in country $i$. The same single consumption good is available in each country. Residents of both countries are free to hold the currency of either country. Households of either country are indifferent between the two currencies as long as their rates of return are equal. Let $p_{i,t}$ be the price level in country $i$, and let $p_{1,t}=e_t p_{2,t}$ define the time $t$ exchange rate $e_t$. The gross return on currency $i$ between $t-1$ and $t$ is $(1+r)=\left(\frac{p_{i,t-1}}{p_{i,t}}\right)$ for $i=1,2$. Equality of rates of return implies $e_t=e_{t-1}=e$ for all $t$ and therefore $p_{1,t}=e p_{2,t}$ for all $t$.

Country $i$ finances a fixed expenditure level $G_i$ by printing its own currency. Let $\bar a_i$ be the stationary level of real balances in country $i$'s currency.

Stationary versions of the two countries' budget constraints are

$$\bar a_1=\bar a_1(1+r)+G_1, \tag{18.12.1}$$

$$\bar a_2=\bar a_2(1+r)+G_2, \tag{18.12.2}$$

Sum these to get

$$\bar a_1+\bar a_2=\frac{(G_1+G_2)}{-r}.$$

Setting this curve against $Ea_1(r)+Ea_2(r)$ determines a stationary equilibrium rate of return $r$. To determine the initial price level and exchange rate, we use the time 0 budget constraints of the two governments. The time 0 budget constraint for country $i$ is

$$\frac{M_{i,1}}{p_{i,0}}=\frac{M_{i,0}}{p_{i,0}}+G_i$$

or

$$\bar a_i=\frac{M_{i,0}}{p_{i,0}}+G_i. \tag{18.12.3}$$

Add these and use $p_{1,0}=e p_{2,0}$ to get

$$(\bar a_1+\bar a_2)-(G_1+G_2)=\frac{M_{1,0}+e M_{2,0}}{p_{1,0}}.$$

This is one equation in two variables $(e,p_{1,0})$. If there is a solution for some $e\in(0,+\infty)$, then there is a solution for any other $e\in(0,+\infty)$. In this sense, the equilibrium exchange rate is indeterminate.

Equation (18.12.3) is a quantity theory of money stated in terms of the initial “world money supply” $M_{1,0}+e M_{2,0}$.

### 18.13. Interest on currency

Bewley (1980, 1983) studied whether Friedman's recommendation to pay interest on currency could improve outcomes in a stationary equilibrium, and possibly even support an optimal allocation. He found that when $\beta<1$, Friedman's rule could improve things but could not implement an optimal allocation, for reasons we now describe.

As in the earlier fiat money model, there is one asset, fiat currency, issued by a government. Households cannot borrow $(b=0)$. The consumer's budget constraint is

$$m_{t+1}+p_t c_t\leq(1+\tilde r)m_t+p_t w s_t-\tau p_t$$

where $m_{t+1}\geq 0$ is currency carried over from $t$ to $t+1$, $p_t$ is the price level at $t$, $\tilde r$ is nominal interest on currency paid by the government, and $\tau$ is a real lump-sum tax. This tax is used to finance the interest payments on currency. The government's budget constraint at $t$ is

$$M_{t+1}=M_t+\tilde r M_t-\tau p_t,$$

where $M_t$ is the nominal stock of currency per person at the beginning of $t$.

There are two versions of this model: one where the government pays explicit interest while keeping the nominal stock of currency fixed, another where the government pays no explicit interest but varies the stock of currency to pay interest through deflation.

For each setting, we can show that paying interest on currency, where currency holdings continue to obey $m_t\geq 0$, can be viewed as a device for weakening the impact of this nonnegativity constraint. We establish this point for each setting by showing that the household's problem is isomorphic with Aiyagari's problem as expressed in (18.3.1), (18.5.3), and (18.5.4).

#### 18.13.1. Explicit interest

In the first setting, the government leaves the money supply fixed, setting $M_{t+1}=M_t\ \forall t$, and undertakes to support a constant price level. These settings make the government budget constraint imply

$$\tau=\tilde r M/p.$$

Substituting this into the household's budget constraint and rearranging gives

$$\frac{m_{t+1}}{p}+c_t\leq\frac{m_t}{p}(1+\tilde r)+ws_t-\tilde r\frac{M}{p}$$

where the choice of currency is subject to $m_{t+1}\geq 0$. With appropriate transformations of variables, this matches Aiyagari's setup of expressions (18.3.1), (18.5.3), and (18.5.4). In particular, take $r=\tilde r$, $\phi=\frac{M}{p}$, $\frac{m_{t+1}}{p}=\hat a_{t+1}\geq 0$. With these choices, the solution of the savings problem of a household living in an economy with aggregate real balances of $\frac{M}{p}$ and with nominal interest $\tilde r$ on currency can be read from the solution of the savings problem with the real interest rate $\tilde r$ and a borrowing constraint parameter $\phi\equiv\frac{M}{p}$. Let the solution of this problem be given by the policy function $a_{t+1}=g(a,s;r,\phi)$. Because we have set $\frac{m_{t+1}}{p}=\hat a_{t+1}\equiv a_{t+1}+\frac{M}{p}$, the condition that the supply of real balances equals the demand $E\frac{m_{t+1}}{p}=\frac{M}{p}$ is equivalent with $E\hat a(r)=\phi$. Note that because $a_t=\hat a_t-\phi$, the equilibrium can also be expressed as $Ea(r)=0$, where as usual $Ea(r)$ is the average of $a$ computed with respect to the invariant distribution $\lambda(a,s)$.

The preceding argument shows that an equilibrium of the money economy with $m_{t+1}\geq 0$, equilibrium real balances $\frac{M}{p}$, and explicit interest on currency $r$ therefore is isomorphic to a pure credit economy with borrowing constraint $\phi=\frac{M}{p}$. We formalize this conclusion in the following proposition:

**Proposition 3:** A stationary equilibrium with interest on currency financed by lump-sum taxation has the same allocation and interest rate as an equilibrium of Huggett's free banking model for debt limit $\phi$ equaling the equilibrium real balances from the monetary economy.

To compute an equilibrium with interest on currency, we use a “back-solving” method.[15] Thus, even though the spirit of the model is that the government names $\tilde r=r$ and commits itself to set the lump-sum tax needed to finance interest payments on whatever $\frac{M}{p}$ emerges, we can compute the equilibrium by naming $\frac{M}{p}$ first, then finding an $r$ that makes things work. In particular, we use the following steps:

> **[Note 15]**　See Sims (1989) and Diaz-Giménez, Prescott, Fitgerald, and Alvarez (1992) for explanations and applications of back-solving.

1. Set $\phi$ to satisfy $0\leq\phi\leq\frac{ws_1}{r}$. (We will elaborate on the upper bound in the next section.) Compute real balances and therefore $p$ by solving $\frac{M}{p}=\phi$.
2. Find $r$ from $E\hat a(r)=\frac{M}{p}$ or $Ea(r)=0$.
3. Compute the equilibrium tax rate from the government budget constraint $\tau=r\frac{M}{p}$.

This construction finds a constant tax that satisfies the government budget constraint and that supports a level of real balances in the interval $0\leq\frac{M}{p}\leq\frac{ws_1}{r}$. Evidently, the largest level of real balances that can be supported in equilibrium is the one associated with the natural debt limit. The levels of interest rates that are associated with monetary equilibria are in the range $0\leq r\leq r_{FB}$, where $Ea(r_{FB})=0$ and $r_{FB}$ is the equilibrium interest rate in the pure credit economy (i.e., Huggett's model) under the natural debt limit.

#### 18.13.2. The upper bound on $M/p$

To interpret the upper bound on attainable $\frac{M}{p}$, note that the government's budget constraint and the budget constraint of a household with zero real balances imply that $\tau=r\frac{M}{p}\leq ws$ for all realizations of $s$. Assume that the stationary distribution of real balances has a positive fraction of agents with real balances arbitrarily close to zero. Let the distribution of employment shocks $s$ be such that a positive fraction of these low-wealth consumers receive income $ws_1$ at any time. Then, for it to be feasible for the lowest wealth consumers to pay their lump-sum taxes, we must have $\tau\equiv r\frac{M}{p}\leq ws_1$ or $\frac{M}{p}\leq\frac{ws_1}{r}$.

In Figure 18.6.1, the equilibrium real interest rate $r$ can be read from the intersection of the $Ea(r)$ curve and the $r$-axis. Think of a graph with two $Ea(r)$ curves, one with the natural debt limit $\phi=\frac{s_1 w}{r}$, the other one with an ad hoc debt limit $\phi=\min[b,\frac{s_1 w}{r}]$ shifted to the right. The highest interest rate that can be supported by an interest on currency policy is evidently determined by the point where the $Ea(r)$ curve for the natural debt limit passes through the $r$-axis. This is higher than the equilibrium interest rate associated with any of the ad hoc debt limits, but must be below $\rho$. Note that $\rho$ is the interest rate associated with the optimal quantity of money. Thus, we have Aiyagari's (1994) graphical version of Bewley's (1983) result that the optimal quantity of money (Friedman's rule) cannot be implemented in this setting.

We summarize this discussion with a proposition about free banking and Friedman's rule:

**Proposition 4:** The highest interest rate that can be supported by paying interest on currency equals that associated with the pure credit (i.e., the pure inside money) model with the natural debt limit.

If $\rho>0$, Friedman's rule—to pay real interest on currency at the rate $\rho$—cannot be implemented in this model. The most that can be achieved by paying interest on currency is to eradicate the restriction that prevents households from issuing currency in competition with the government and to implement the free banking outcome.

#### 18.13.3. A very special case

Levine and Zame (2002) have studied a special limiting case of the preceding model in which the free banking equilibrium, which we have seen is equivalent to the best stationary equilibrium with interest on currency, is optimal. They attain this special case as the limit of a sequence of economies with $\rho\downarrow 0$. Heuristically, under the natural debt limits, the $Ea(r)$ curves converge to a horizontal line at $r=0$. At the limit $\rho=0$, the argument leading to Proposition 4 allows for the optimal $r=\rho$ equilibrium.

#### 18.13.4. Implicit interest through deflation

There is another arrangement equivalent to paying explicit interest on currency. Here the government aspires to pay interest through deflation, but abstains from paying explicit interest. This purpose is accomplished by setting $\tilde r=0$ and $\tau p_t=-g M_t$, where it is intended that the outcome will be $(1+r)^{-1}=(1+g)$, with $g<0$. The government budget constraint becomes $M_{t+1}=M_t(1+g)$. This can be written

$$\frac{M_{t+1}}{p_t}=\frac{M_t}{p_{t-1}}\frac{p_{t-1}}{p_t}(1+g).$$

We seek a steady state with constant real balances and inverse of the gross inflation rate $\frac{p_{t-1}}{p_t}=(1+r)$. Such a steady state implies that the preceding equation gives $(1+r)=(1+g)^{-1}$, as desired. The implied lump-sum tax rate is $\tau=-\frac{M_t}{p_{t-1}}(1+r)g$. Using $(1+r)=(1+g)^{-1}$, this can be expressed

$$\tau=\frac{M_t}{p_{t-1}}r.$$

The household's budget constraint with taxes set in this way becomes

$$c_t+\frac{m_{t+1}}{p_t}\leq\frac{m_t}{p_{t-1}}(1+r)+ws_t-\frac{M_t}{p_{t-1}}r \tag{18.13.1}$$

This matches Aiyagari's setup with $\frac{M_t}{p_{t-1}}=\phi$.

With these matches the steady-state equilibrium is determined just as though explicit interest were paid on currency. The intersection of the $Ea(r)$ curve with the $r$-axis determines the real interest rate. Given the parameter $b$ setting the debt limit, the interest rate equals that for the economy with explicit interest on currency.

### 18.14. Precautionary savings

As we have seen in the production economy with idiosyncratic labor income shocks, the steady-state capital stock is larger when agents have no access to insurance markets as compared to the capital stock in a complete markets economy. The “excessive” accumulation of capital can be thought of as the economy's aggregate amount of precautionary savings—a point emphasized by Huggett and Ospina (2000). The precautionary demand for savings is usually described as the extra savings caused by future income being random rather than determinate.[16]

> **[Note 16]**　Neng Wang (2003) describes an analytically tractable Bewley model with exponential utility. He is able to decompose the savings of an infinitely lived agent into three pieces: (1) a part reflecting a “rainy day” motive that would also be present with quadratic preferences; (2) a part coming from a precautionary motive; and (3) a dissaving component due to impatience that reflects the relative sizes of the interest rate and the consumer's discount rate. Wang computes the equilibrium of a Bewley model by hand and shows that, at the equilibrium interest rate, the second and third components cancel, effectively leaving the consumer to behave as a permanent-income consumer having a martingale consumption policy.

In a partial equilibrium savings problem, it has been known since Leland (1968) and Sandmo (1970) that precautionary savings in response to risk are associated with convexity of the marginal utility function, or a positive third derivative of the utility function. In a two-period model, the intuition can be obtained from the Euler equation, assuming an interior solution with respect to consumption:

$$u'[(1+r)a_0+w_0-a_1]=\beta(1+r)E_0u'[(1+r)a_1+w_1],$$

where $1+r$ is the gross interest rate, $w_t$ is labor income (endowment) in period $t=0,1$, $a_0$ is an initial asset level, and $a_1$ is the optimal amount of savings between periods 0 and 1. Now compare the optimal choice of $a_1$ in two economies where next period's labor income $w_1$ is either determinate and equal to $\bar w_1$, or random with a mean value of $\bar w_1$. Let $a_1^n$ and $a_1^s$ denote the optimal choice of savings in the nonstochastic and stochastic economy, respectively, that satisfy the Euler equations:

$$\begin{aligned} u'[(1+r)a_0+w_0-a_1^n]&=\beta(1+r)u'[(1+r)a_1^n+\bar w_1]\\ u'[(1+r)a_0+w_0-a_1^s]&=\beta(1+r)E_0u'[(1+r)a_1^s+w_1]\\ &>\beta(1+r)u'[(1+r)a_1^s+\bar w_1],\end{aligned}$$

where the strict inequality is implied by Jensen's inequality under the assumption that $u'''>0$. It follows immediately from these expressions that the optimal asset level is strictly greater in the stochastic economy as compared to the nonstochastic economy, $a_1^s>a_1^n$.

Versions of precautionary savings have been analyzed by Miller (1974), Sibley (1975), Zeldes (1989), Caballero (1990), Kimball (1990, 1993), and Carroll and Kimball (1996), to mention just a few other studies in a vast literature. Using numerical methods for a finite horizon savings problem and assuming a constant relative risk aversion utility function, Zeldes (1989) found that introducing labor income uncertainty made the optimal consumption function concave in assets. That is, the marginal propensity to consume out of assets or transitory income declines with the level of assets. In contrast, without uncertainty and when $\beta(1+r)=1$ (as assumed by Zeldes), the marginal propensity to consume depends only on the number of periods left to live, and is neither a function of the agent's asset level nor the present value of lifetime wealth.[17] Here we briefly summarize Carroll and Kimball's (1996) analytical explanation for the concavity of the consumption function that income uncertainty seemed to induce.

> **[Note 17]**　When $\beta(1+r)=1$ and there are $T$ periods left to live in a nonstochastic economy, consumption smoothing prescribes a constant consumption level $c$ given by $\sum_{t=0}^{T-1}\frac{c}{(1+r)^t}=\Omega$, which implies $c=\frac{r}{1+r}\left[1-\frac{1}{(1+r)^T}\right]^{-1}\Omega\equiv MPC_T\ \Omega$, where $\Omega$ is the agent's current assets plus the present value of her future labor income. Hence, the marginal propensity to consume out of an additional unit of assets or transitory income, $MPC_T$, is only a function of the time horizon $T$.

In a finite horizon model where both the interest rate and endowment are stochastic processes, Carroll and Kimball cast their argument in terms of the class of hyperbolic absolute risk aversion (HARA) one-period utility functions. These are defined by $\frac{u'''u'}{u''^2}=k$ for some number $k$. To induce precautionary savings, it must be true that $k>0$. Most commonly used utility functions are of the HARA class: quadratic utility has $k=0$, constant absolute risk aversion (CARA) corresponds to $k=1$, and constant relative risk aversion (CRRA) utility functions satisfy $k>1$.

Carroll and Kimball show that if $k>0$, then consumption is a concave function of wealth. Moreover, except for some special cases, they show that the consumption function is strictly concave; that is, the marginal propensity to consume out of wealth declines with increases in wealth. The exceptions to strict concavity include two well-known cases: CARA utility if all of the risk is to labor income (no rate-of-return risk), and CRRA utility if all of the risk is rate-of-return risk (no labor-income risk).

In the course of the proof, Carroll and Kimball generalize the result of Sibley (1975) that a positive third derivative of the utility function is inherited by the value function. For there to be precautionary savings, the third derivative of the value function with respect to assets must be positive; that is, the marginal utility of assets must be a convex function of assets. The case of the quadratic one-period utility is an example where there is no precautionary saving. Off corners, the value function is quadratic, and the third derivative of the value function is zero.[18]

> **[Note 18]**　In linear-quadratic models, decision rules for consumption and asset accumulation are independent of the variances of innovations to exogenous income processes.

Where precautionary saving occurs, and where the marginal utility of consumption is always positive, the consumption function becomes approximately linear for large asset levels.[19]

> **[Note 19]**　Roughly speaking, this follows from applying the Benveniste-Scheinkman formula and noting that, where $v$ is the value function, $v''$ is increasing in savings and $v''$ is bounded. This feature of the consumption function plays a decisive role in governing the behavior of a model of Krusell and Smith (1998), to which we now turn.

### 18.15. Models with fluctuating aggregate variables

That the aggregate equilibrium state variables are constant helps makes the preceding models tractable. This section describes a way to extend such models to situations with time-varying stochastic aggregate state variables.[20]

> **[Note 20]**　See Duffie, Geanakoplos, Mas-Colell, and McLennan (1994) for a general formulation and equilibrium existence theorem for such models. These authors cast doubt on whether in general the current distribution of wealth is enough to serve as a complete description of the history of the aggregate state. They show that in addition to the distribution of wealth, it can be necessary to add a sunspot to the state. See Miao (2003) for a later treatment and for an interpretation of the additional state variable in terms of a distribution of continuation values. See Marcet and Singleton (1999) for a computational strategy for incomplete markets models with a finite number of heterogeneous agents.

Krusell and Smith (1998) modified Aiyagari's (1994) model by adding an aggregate state variable $z$, a technology shock that follows a Markov process. Each household continues to receive an idiosyncratic labor-endowment shock $s$ that averages to the same constant value for each value of the aggregate shock $z$. The aggregate shock causes the size of the state of the economy to expand dramatically, because every household's wealth will depend on the history of the aggregate shock $z$, call it $z^t$, as well as the history of the household-specific shock $s^t$. That makes the joint histories of $z^t,s^t$ correlated across households, which in turn makes the cross-section distribution of $(k,s)$ vary randomly over time. Therefore, the interest rate and wage will also vary randomly over time.

One way to specify the state is to include the cross-section distribution $\lambda(k,s)$ each period among the state variables. Thus, the state includes a cross-section probability distribution of (capital, employment) pairs. In addition, a description of a recursive competitive equilibrium must include a law of motion mapping today's distribution $\lambda(k,s)$ into tomorrow's distribution.

#### 18.15.1. Aiyagari's model again

To prepare the way for Krusell and Smith's way of handling such a model, we recall the structure of Aiyagari's model. The household's Bellman equation in Aiyagari's model is

$$v(k,s)=\max_{c,k'}\{u(c)+\beta E[v(k',s')|s]\}, \tag{18.15.1}$$

where the maximization is subject to

$$c+k'=\tilde r k+ws+(1-\delta)k, \tag{18.15.2}$$

and the prices $\tilde r$ and $w$ are fixed numbers satisfying

$$\tilde r=\tilde r(K,N)=\alpha\left(\frac{K}{N}\right)^{\alpha-1} \tag{18.15.3a}$$

$$w=w(K,N)=(1-\alpha)\left(\frac{K}{N}\right)^\alpha. \tag{18.15.3b}$$

Recall that aggregate capital and labor $K,N$ are the average values of $k,s$ computed from

$$K=\int k\lambda(k,s)dkds \tag{18.15.4}$$

$$N=\int s\lambda(k,s)dkds. \tag{18.15.5}$$

Here we are following Aiyagari by assuming a Cobb-Douglas aggregate production function. The definition of a stationary equilibrium requires that $\lambda(k,s)$ be the stationary distribution of $(k,s)$ across households induced by the decision rule that attains the right side of equation (18.15.1).

#### 18.15.2. Krusell and Smith's extension

Krusell and Smith (1998) modify Aiyagari's model by adding an aggregate productivity shock $z$ to the price equations, emanating from the presence of $z$ in the production function. The shock $z$ is governed by an exogenous Markov process. Now the state must include $\lambda$ and $z$ too, so the household's Bellman equation becomes

$$v(k,s;\lambda,z)=\max_{c,k'}\{u(c)+\beta E[v(k',s';\lambda',z')|(s,z,\lambda)]\} \tag{18.15.6}$$

where the maximization is subject to

$$c+k'=\tilde r(K,N,z)k+w(K,N,z)s+(1-\delta)k \tag{18.15.7a}$$

$$\tilde r=\tilde r(K,N,z)=z\alpha\left(\frac{K}{N}\right)^{\alpha-1} \tag{18.15.7b}$$

$$w=w(K,N,z)=z(1-\alpha)\left(\frac{K}{N}\right)^\alpha \tag{18.15.7c}$$

$$\lambda'=H(\lambda,z) \tag{18.15.7d}$$

where $(K,N)$ is a stochastic processes determined from[21]

$$K_t=\int k\lambda_t(k,s)dkds \tag{18.15.8}$$

$$N_t=\int s\lambda_t(k,s)dkds. \tag{18.15.9}$$

> **[Note 21]**　In our simplified formulation, $N$ is actually constant over time. But in Krusell and Smith's model, $N$ too can be a stochastic process, because leisure is in the one-period utility function.

Here $\lambda_t(k,s)$ is the distribution of $k,s$ across households at time $t$. The distribution is itself a random function disturbed by the aggregate shock $z_t$.

Krusell and Smith make the plausible guess that $\lambda_t(k,s)$ is enough to complete the description of the state.[22],[23] The Bellman equation and the pricing functions induce the household to want to forecast the average capital stock $K$, in order to forecast future prices.

> **[Note 22]**　However, in general settings, this guess remains to be verified. Duffie, Geanakoplos, Mas-Colell, and McLennan (1994) give an example of an incomplete markets economy in which it is necessary to keep track of a longer history of the distribution of wealth.

> **[Note 23]**　Loosely speaking, that the individual moves through the distribution of wealth as time passes indicates that his implicit Pareto weight is fluctuating. That desire makes the household want to forecast the cross-section distribution of holdings of capital. To do so it consults the law of motion (18.15.7d).

**Definition:** A recursive competitive equilibrium is a pair of price functions $\tilde r,w$, a value function, a decision rule $k'=f(k,s;\lambda,z)$, and a law of motion $H$ for $\lambda(k,s)$ such that

(a) given the price functions and $H$, the value function solves the Bellman equation (18.15.6) and the optimal decision rule is $f$;

(b) the decision rule $f$ and the Markov processes for $s$ and $z$ imply that today's distribution $\lambda(k,s)$ is mapped into tomorrow's $\lambda'(k,s)$ by $H$.

The curse of dimensionality makes an equilibrium difficult to compute. Krusell and Smith propose a way to approximate an equilibrium using simulations.[24] First, they characterize the distribution $\lambda(k,s)$ by a finite set of moments of capital $m=(m_1,\ldots,m_I)$.

> **[Note 24]**　These simulations can be justified formally using lessons learned from the literature on convergence of least squares learning to rational expectations in self-referential environments. See footnote 5 of chapter 7, the paper by Marcet and Sargent (1989), and the book with extensions and many applications by Evans and Honkapohja (2001). They assume a parametric functional form for $H$ mapping today's $m$ into next period's value $m'$. They assume a form that can be conveniently estimated using least squares. They assume initial values for the parameters of $H$. Given $H$, they use numerical dynamic programming to solve the Bellman equation

$$v(k,s;m,z)=\max_{c,k'}\{u(c)+\beta E[v(k',s';m',z')|(s,z,m)]\}$$

subject to the assumed law of motion $H$ for $m$. They take the solution of this problem and draw a single long realization from the Markov process for $\{z_t\}$, say, of length $T$. For that particular realization of $z$, they then simulate paths of $\{k_t,s_t\}$ of length $T$ for a large number $M$ of households. They assemble these $M$ simulations into a history of $T$ empirical cross-section distributions $\lambda_t(k,s)$. They use the cross section at $t$ to compute the cross-section moments $m(t)$, thereby assembling a time series of length $T$ of the cross-section moments $m(t)$. They use this sample and nonlinear least squares to estimate the transition function $H$ mapping $m(t)$ into $m(t+1)$. They return to the beginning of the procedure, use this new guess at $H$, and continue, iterating to convergence of the function $H$.

Krusell and Smith compare the aggregate time series $K_t,N_t,\tilde r_t,w_t$ from this model with a corresponding representative agent (or complete markets) model. They find that the statistics for the aggregate quantities and prices for the two types of models are very close. Krusell and Smith interpret this result in terms of an “approximate aggregation theorem” that follows from two properties of their parameterized model. First, consumption as a function of wealth is concave but close to linear for moderate to high wealth levels. Second, most of the saving is done by the high-wealth people. These two properties mean that fluctuations in the distribution of wealth have only a small effect on the aggregate amount saved and invested. Thus, distribution effects are small. Also, for these high-wealth people, self-insurance works quite well, so aggregate consumption is not much lower than it would be for the complete markets economy.

Krusell and Smith compare the distributions of wealth from their model to the U.S. data. Relative to the data, the model with a constant discount factor generates too few very poor people and too many rich people. Krusell and Smith modify the model by making the discount factor an exogenous stochastic process. The discount factor switches occasionally between two values. Krusell and Smith find that a modest difference between two discount factors can bring the model's wealth distribution much closer to the data. Patient people become wealthier; impatient people eventually become poorer.

### 18.16. Concluding remarks

The models in this chapter pursue some of the adjustments that households make when their preferences and endowments give a motive to insure but markets offer limited opportunities to do so. We have studied settings where households' saving occurs through a single risk-free asset. Households use the asset to “self-insure,” by making intertemporal adjustments of the asset holdings to smooth their consumption. Their consumption rates at a given date become a function of their asset holdings, which in turn depend on the histories of their endowments. In pure exchange versions of the model, the equilibrium allocation becomes individual history specific, in contrast to the history-independence of the corresponding complete markets model.

The models of this chapter arbitrarily shut down or allow markets without explanation. The market structure is imposed, its consequences then analyzed. In chapters 21 and 22, we study a class of models for similar environments that, like the models of this chapter, make consumption allocations history dependent. But the spirit of the models in chapters 21 and 22 differs from those in this chapter in requiring that the trading structure be more firmly motivated by the environment. In particular, the models in chapters 21 and 22 posit a particular reason that complete markets do not exist, coming from enforcement or information problems, and then study how risk sharing among people can best be arranged.

### Exercises

#### Exercise 18.1 Random discount factor (Bewley-Krusell-Smith)

A household has preferences over consumption of a single good ordered by a value function defined recursively by $v(\beta_t,a_t,s_t)=u(c_t)+\beta_t E_t v(\beta_{t+1},a_{t+1},s_{t+1})$, where $\beta_t\in(0,1)$ is the time $t$ value of a discount factor, and $a_t$ is time $t$ holding of a single asset. Here $v$ is the discounted utility for a consumer with asset holding $a_t$, discount factor $\beta_t$, and employment state $s_t$. The discount factor evolves according to a three-state Markov chain with transition probabilities $P_{i,j}=\mathrm{Prob}(\beta_{t+1}=\bar\beta_j|\beta_t=\bar\beta_i)$. The discount factor and employment state at $t$ are both known. The household faces the sequence of budget constraints

$$a_{t+1}+c_t\leq(1+r)a_t+ws_t$$

where $s_t$ evolves according to an $n$-state Markov chain with transition matrix $\mathcal P$. The household faces the borrowing constraint $a_{t+1}\geq-\phi$ for all $t$.

Formulate Bellman equations for the household's problem. Describe an algorithm for solving the Bellman equations. (*Hint:* Form three coupled Bellman equations.)

#### Exercise 18.2 Mobility costs (Bertola)

A worker seeks to maximize $E\sum_{t=0}^{\infty}\beta^t u(c_t)$, where $\beta\in(0,1)$ and $u(c)=\frac{c^{1-\sigma}}{(1-\sigma)}$, and $E$ is the expectation operator. Each period, the worker supplies one unit of labor inelastically (there is no unemployment) and either $w^g$ or $w^b$, where $w^g>w^b$. A new “job” starts off paying $w^g$ the first period. Thereafter, a job earns a wage governed by the two-state Markov process governing transition between good and bad wages on all jobs; the transition matrix is

$$\begin{bmatrix} p & (1-p)\\ (1-p) & p\end{bmatrix}.$$

A new (well-paying) job is always available, but the worker must pay mobility cost $m>0$ to change jobs. That cost is paid at the beginning of the period that a worker decides to move. A worker's period $t$ budget constraint is

$$A_{t+1}+c_t+m I_t\leq R A_t+w_t,$$

where $R$ is a gross interest rate on assets, $c_t$ is consumption at $t$, $m>0$ is moving costs, $I_t$ is an indicator equaling 1 if the worker moves in period $t$, zero otherwise, and $w_t$ is the wage. Assume that $A_0>0$ is given and that the worker faces the no-borrowing constraint, $A_t\geq 0$ for all $t$.

**a.**　Formulate the Bellman equation for the worker.

**b.**　Write a Matlab program to solve the worker's Bellman equation. Show the optimal decision rules computed for the following parameter values: $m=.9$, $p=.8$, $R=1.02$, $\beta=.95$, $w^g=1.4$, $w^b=1$, $\sigma=4$. Use a range of assets levels of $[0,3]$. Describe how the decision to move depends on wealth.

**c.**　Compute the Markov chain governing the transition of the individual's state $(A,w)$. If it exists, compute the invariant distribution.

**d.**　In the fashion of Bewley, use the invariant distribution computed in part c to describe the distribution of wealth across a large number of workers all facing this same optimum problem.

#### Exercise 18.3 Unemployment

There is a continuum of workers with identical probabilities $\lambda$ of being fired each period when they are employed. With probability $\mu\in(0,1)$, each unemployed worker receives one offer to work at wage $w$ drawn from the cumulative distribution function $F(w)$. If he accepts the offer, the worker receives the offered wage each period until he is fired. With probability $1-\mu$, an unemployed worker receives no offer this period. The probability $\mu$ is determined by the function $\mu=f(U)$, where $U$ is the unemployment rate, and $f'(U)<0$, $f(0)=1$, $f(1)=0$. A worker's utility is given by $E\sum_{t=0}^{\infty}\beta^t y_t$, where $\beta\in(0,1)$ and $y_t$ is income in period $t$, which equals the wage if employed and zero otherwise. There is no unemployment compensation. Each worker regards $U$ as fixed and constant over time in making his decisions.

**a.**　For fixed $U$, write the Bellman equation for the worker. Argue that his optimal policy has the reservation wage property.

**b.**　Given the typical worker's policy (i.e., his reservation wage), display a difference equation for the unemployment rate. Show that a stationary unemployment rate must satisfy

$$\lambda(1-U)=f(U)[1-F(\bar w)]U,$$

where $\bar w$ is the reservation wage.

**c.**　Define a stationary equilibrium.

**d.**　Describe how to compute a stationary equilibrium. You don't actually have to compute it.

#### Exercise 18.4 Asset insurance

Consider the following setup. There is a continuum of households that maximize

$$E\sum_{t=0}^{\infty}\beta^t u(c_t),$$

subject to

$$c_t+k_{t+1}+\tau\leq y+\max(x_t,g)k_t^\alpha,\quad c_t\geq 0,\ k_{t+1}\geq 0,\ t\geq 0,$$

where $y>0$ is a constant level of income not derived from capital, $\alpha\in(0,1)$, $\tau$ is a fixed lump-sum tax, $k_t$ is the capital held at the beginning of $t$, $g\leq 1$ is an “investment insurance” parameter set by the government, and $x_t$ is a stochastic household-specific gross rate of return on capital. We assume that $x_t$ is governed by a two-state Markov process with stochastic matrix $\mathcal P$, which takes on the two values $\bar x_1>1$ and $\bar x_2<1$. When the bad investment return occurs, $(x_t=\bar x_2)$, the government supplements the household's return by $\max(0,g-\bar x_2)$.

The household-specific randomness is distributed identically and independently across households. Except for paying taxes and possibly receiving insurance payments from the government, households have no interactions with one another; there are no markets.

Given the government policy parameters $\tau,g$, the household's Bellman equation is

$$v(k,x)=\max_{k'}\{u[\max(x,g)k^\alpha-k'-\tau]+\beta\sum_{x'}v(k',x')\mathcal P(x,x')\}.$$

The solution of this problem is attained by a decision rule

$$k'=G(k,x),$$

that induces a stationary distribution $\lambda(k,x)$ of agents across states $(k,x)$.

The average (or per capita) physical output of the economy is

$$Y=\sum_k\sum_x(x\times k^\alpha)\lambda(k,x).$$

The average return on capital to households, including investment insurance, is

$$\nu=\sum_k\bar x_1 k^\alpha\lambda(k,x_1)+\max(g,\bar x_2)\sum_k k^\alpha\lambda(k,x_2),$$

which states that the government pays out insurance to all households for which $g>\bar x_2$.

Define a stationary equilibrium.

#### Exercise 18.5 Matching and job quality

Consider the following Bewley model, a version of which Daron Acemoglu and Robert Shimer (2000) calibrate to deduce quantitative statements about the effects of government-supplied unemployment insurance on the equilibrium level of unemployment, output, and workers' welfare. Time is discrete. Each of a continuum of ex ante identical workers can accumulate nonnegative amounts of a single risk-free asset bearing gross one-period rate of return $R$; $R$ is exogenous and satisfies $\beta R<1$. There are good jobs with wage $w_g$ and bad jobs with wage $w_b<w_g$. Both wages are exogenous. Unemployed workers must decide whether to search for good jobs or bad jobs. (They cannot search for both.) If an unemployment worker devotes $h$ units of time to search for a good job, a good job arrives with probability $m_g h$; $h$ units of time devoted to searching for bad jobs makes a bad job arrive with probability $m_b h$. Assume that $m_g<m_b$. Good jobs terminate exogenously each period with probability $\delta_g$, bad jobs with probability $\delta_b$. Exogenous terminations entitle an unemployed worker to unemployment compensation of $b$, which is independent of the worker's lagged earnings. However, each period, an unemployed worker's entitlement to unemployment insurance is exposed to an i.i.d. probability of $\phi$ of expiring. Workers who quit are not entitled to unemployment insurance.

Workers choose $\{c_t,h_t\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t(1-\theta)^{-1}(c_t(\bar h-h_t)^\eta)^{1-\theta},$$

where $\beta\in(0,1)$, and $\theta$ is a coefficient of relative risk aversion, subject to the asset accumulation equation

$$a_{t+1}=R(a_t+y_t-c_t)$$

and the no-borrowing condition $a_{t+1}\geq 0$; $\eta$ governs the substitutability between consumption and leisure. Unemployed workers eligible for unemployment insurance receive income $y_t=b$, while those not eligible receive 0. Employed workers with good jobs receive after-tax income of $y_t=w_g h(1-\tau)$, and those with bad jobs receive $y_t=w_b h(1-\tau)$. In equilibrium, the flat-rate tax is set so that the government budget for unemployment insurance balances. Workers with bad jobs have the option of quitting to search for good jobs.

Define a worker's composite state as his asset level, together with one of four possible employment states: (1) employed in a good job, (2) employed in a bad job, (3) unemployed and eligible for unemployment insurance; (4) unemployed and ineligible for unemployment insurance.

**a.**　Formulate value functions for the four types of employment states, and describe Bellman equations that link them.

**b.**　In the fashion of Bewley, define a stationary stochastic equilibrium, being careful to define all of the objects composing an equilibrium.

**c.**　Adjust the Bellman equations to accommodate the following modification. Assume that every period that a worker finds himself in a bad job, there is a probability $\delta_{upgrade}$ that the following period, the bad job is upgraded to a good job, conditional on not having been fired.

**d.**　Acemoglu and Shimer calibrate their model to U.S. high school graduates, then perform a local analysis of the consequences of increasing the unemployment compensation rate $b$. For their calibration, they find that there are substantial benefits to raising the unemployment compensation rate and that this conclusion prevails despite the presence of a “moral hazard problem” associated with providing unemployment insurance benefits in their model. The reason is that too many workers choose to search for bad rather than good jobs. They calibrate $\beta$ so that workers are sufficiently impatient that most workers with low assets search for bad jobs. If workers were more fully insured, more workers would search for better jobs. That would put a larger fraction of workers in good jobs and raise average productivity. In equilibrium, unemployed workers with high asset levels do search for good jobs, because their assets provide them with the “self-insurance” needed to support their investment in search for good jobs. Do you think that the modification suggested in part c would affect the outcomes of increasing unemployment compensation $b$?

#### Exercise 18.6 Gluing stationary equilibria

At time $-1$, there is a continuum of ex ante identical consumer named $i\in(0,1)$. Just before time 0, net assets $\tilde a(i;0)$ drawn from a cumulative distribution function $F$ are distributed to agents. Net assets may be positive or negative. Agent $i$'s net assets at the beginning of time 0 are then $a_0=\tilde a(i,0)$. (To conserve notation, we'll usually supress the $i$.) A typical consumer's labor income at time $t$ is $ws_t$ where where $w$ is a fixed positive number and $s_t$ evolves according to an $m$-state Markov chain with transition matrix $\mathcal P$. Think of initiating the process from the invariant distribution of $\mathcal P$ over $\bar s_i$'s. If the realization of the process at $t$ is $\bar s_i$, then at time $t$ the household receives labor income $w\bar s_i$. Let $a_t$ be the household's net assets at the beginning of period $t$. For given initial values $(a_0,s_0)$ and a given net risk-free interest rate $r$, a household chooses a policy for $\{c_t,a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t u(c_t), \tag{(1)}$$

subject to

$$\begin{aligned} c_t+a_{t+1}&=(1+r)a_t+ws_t\\ a_{t+1}&\in\mathcal A(r) \end{aligned} \tag{(2)}$$

where $\beta\in(0,1)$ is a discount factor; $u(c)$ is a strictly increasing, strictly concave, twice continuously differentiable one-period utility function satisfying the Inada condition $\lim_{c\downarrow 0}u'(c)=+\infty$; and $\beta(1+r)<1$; whether the set $\mathcal A(r)$ might depend on $r$ depends on whether or not we construct it from a natural borrowing limit or some tighter ad hoc limit.

**a.**　Describe an equilibrium of an incomplete markets model in the style of Mark Huggett in which the only asset traded is a risk-free private IOU. Please define all objects of which an equilibrium consists and the restrictions that equilibrium imposes on those objects.

**b.**　Let $\Lambda(a,s)$ be the joint probability distribution over $a,s$ in the equilibrium that you described in part a. How does $\Lambda(a,s)$ relate to the cumulative distribution function $F$ in the set up of the problem?

**c.**　Suppose that parameters are such that the equilibrium net interest rate $r$ is negative in your Hugget model. Call this interest rate $r_H<0$. Please draw a graph with the net interest rate on the coordinate axis and average net assets across agents on the ordinate axis and show $r_H$ as well as average savings across agents as a funtion of $r$.

**d.**　Now add a government to the model, starting from initial conditions consistent with the equilibrium $\Lambda(a,s)$ distribution associated with the Huggett equilibrium that you described in parts b and c. The government acts only at time 0, when it has budget constraint

$$T_{-1}=\frac{M_0}{p},\quad T_{-1}=\int\tilde T_{-1}(i)di,$$

where $p>0$ is the price level, $T_{-1}$ is the value of aggregate transfers of unbacked fiat currency from the government to consumers before the beginning of time 0, and $\tilde T_{-1}(i)$ is the real value of transfers awarded to consumer $i$. A typical household's budget constraint becomes

$$c_0+a_1\leq ws_0+(1+r_H)a_0+\tilde T_{-1}(i) \tag{(3)}$$

at time 0 and remains inequality (2) for $t\geq 1$.

**e.**　First, please define a stationary equilbrium of an incomplete markets model with valued unbacked fiat currency in the style of Bewley. Let $G$ be the cumulative distribution function of net assets $a$ in this equilbrium.

**f.**　*Extra credit:* Recalling that $F$ is the cross section CDF of net assets in the equliibrium of the Huggett model of part c and that $G$ is the cross section CDF of net assets in the equilibrium of the Bewley model of part e please describe a scheme for awarding the transfers of fiat money before the beginning of time 0 that (i) preserves the ranks of all assets in the wealth distribution, and (ii) moves the initial asset distribution from $F$ to $G$, where a consumer's initial net assets in the Bewley model are $a_B(i)=(1+r_0)a_H(i)+\tilde T_{-1}(i)$, where $a_H(i)$ were his initial assets in the Huggett model.

*Hint:* Recall that individuals $i$ are distributed according to a uniform distribution on $[0,1]$. Measured in units of time 0 consumption goods, let $\tilde T_{-1}(i)$ be the transfer to agent $i$. Guess that the transfer is $\tilde T_{-1}(i)=G^{-1}(i)-F^{-1}(i)$. Let $a_G(i)=a_F(i)+\tilde T_{-1}(i)$ be agent $i$'s initial assets after the transfer. Verify that the CDF of $a_G(i)$ is $G$ as desired.[25]

> **[Note 25]**　In effect, the guess recommends applying what is known as an “inverse probability integral transform” or “Smirnov transform”.

**g.**　*Extra credit:* Given the above transfer scheme for moving immediately from a stationary equilibrium of a Huggett model to a stationary equilibrium of a Bewley model with valued fiat money, taking as given their rankings in the initial wealth distribution, do all agents prefer one stationary equilibrium to the other? If so, which equilibrium do they prefer? If not all agents prefer one to the other, please describe computations that would allow you to sort agents into those who prefer to stay in the Huggett equilibrium and those who prefer to move to the Bewley equilibrium.

#### Exercise 18.7 Real bills

Consider the Bewley model with a constant stock $M_0$ of valued fiat money described in exercise 18.6. Consider a monetary authority that issues additional currency and that uses it to purchase one-period risk-free IOUs issued by consumers. The monetary authority's budget constraint is

$$A_{t+1}=A_t+\frac{M_{t+1}-M_t}{p},\quad t\geq 0 \tag{(1)}$$

subject to $A_{t+1}\geq 0$ for $t\geq 0$ and $A_0=0$, where $A_{t+1}$ is the stock of one-period IOU's that the monetary authority purchases at time $t$. Here we guess that $r=0$ and that $sp$ is the constant equilibrium price level in the Bewley economy with valued fiat currency from exercise 18.6. The equilibrium condition in the market for risk-free securities is now

$$A_{t+1}+Ea(0)=\frac{M_{t+1}}{p}. \tag{(2)}$$

**a.**　Solve the difference equation (1) backwards to verify that

$$A_{t+1}=\frac{M_{t+1}-M_0}{p}. \tag{(3)}$$

**b.**　Verify that if a constant price level $p$ satisfies $Ea(0)=\frac{M_0}{p}$, as in the original Bewley economy, then equilibrium condition (2) is satisfied at the same price level $p$ for any nonnegative sequence $\{A_{t+1}\}_{t=0}^{\infty}$ and associated money supply sequence $\{M_{t+1}\}_{t=0}^{\infty}$ that satisfy constraint (1).

**c.**　Argue that an increase in $M_0$, engineered as described in exercise 18.6, leads to an increase in the equilibrium $p$; but that increases in $M_t$ for $t\geq 1$ leave the price level unaffected.

**d.**　*Remark:* Sometimes $M_0$ is called outside money and $M_{t+1}-M_0$ is called inside money. It is called inside money because it is backed 100% by safe private IOUs. The real bills doctrine asserts that increases in inside money are not inflationary.
