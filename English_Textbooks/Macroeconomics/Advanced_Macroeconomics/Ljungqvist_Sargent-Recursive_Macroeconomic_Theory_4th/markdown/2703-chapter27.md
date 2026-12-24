---
title: "Chapter 27 Fiscal-Monetary Theories of Inflation"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1182–1191"
printed_pages: "1143–1152"
transcribed: "2026-12-24"
---

### 27.4. An example of exchange rate (in)determinacy

As an illustration of the Kareken-Wallace exchange rate indeterminacy and the Sims-Woodford fiscal theory of the price level, consider the following version of the two-country environment in section 27.3.10:

$$y_1=y_2=y/2, \tag{27.4.1a}$$

$$g_1=g_2=0, \tag{27.4.1b}$$

$$B_1=B_2=0, \tag{27.4.1c}$$

$$M_{10}=M_{20}, \tag{27.4.1d}$$

$$\frac{M_{1t+1}}{M_{1t}}=\frac{M_{2t+1}}{M_{2t}}=1+\epsilon>1, \quad \forall t\ge 0. \tag{27.4.1e}$$

The governments in the two countries have no purchases to finance and no bond holdings. The seigniorage raised by printing money is handed over as lump-sum transfers to the households in each country, respectively. The budget constraint of government $i$ is

$$-\tau_i=\frac{M_{it+1}-M_{it}}{p_{it}}=x_i, \tag{27.4.2}$$

where the negative lump-sum tax, $-\tau_i$, is equal to the real value of the country's seigniorage, $x_i$.

To operationalize the concept of exchange rate indeterminacy, we assume that there is a 'sunspot' variable that can take on three values at the start of the economy.[14] Each realization of the sunspot variable is associated with a particular belief about the equilibrium value of the exchange rate $e\in\{0,1,\infty\}$ that will prevail in period 0 and forever thereafter. That is, depending on the sunspot realization, all households will coordinate on one of the following three beliefs about the equilibrium outcome in the world money market:

> **[Note 14]**　Sunspots were introduced by Cass and Shell (1983) to explain "excess market volatility." Sunspots represent extrinsic uncertainty not related to the fundamentals of the economy.

1. the currency of country 2 is worthless ($e=0$ and $p_{2t}=\infty,\forall t\ge 0$);

2. the two currencies are traded one for one ($e=1$ and $p_{1t}=p_{2t},\forall t\ge 0$);

3. the currency of country 1 is worthless ($e=\infty$ and $p_{1t}=\infty,\forall t\ge 0$).

We assume that all households share the same belief about the sunspot process, and that each sunspot realization is perceived to occur with the same probability equal to $1/3$.

We also postulate that all households are risk-averse with identical preferences and as stated in (27.4.1a) that they have the same constant endowment stream. As initial conditions, the representative household in country $i$ owns the beginning-of-period money stock $M_{i0}$ of its country.

#### 27.4.1. Trading before sunspot realization

The equilibrium allocation in this economy will depend on whether or not households can trade before observing the sunspot realization. In chapter 8, we assumed that all trade took place after any uncertainty had been resolved in the first period. In our current setting, this would translate into households trading after the sunspot realization, i.e., after the agents have seen the sunspot and therefore after the coordination of beliefs about the equilibrium value of the exchange rate. In cases *i*) and *iii*), this implies that the households in the country with a valued currency will be better off because their initial money holdings are valuable and they will receive lump-sum transfers equal to their government's revenue from seigniorage in each period. In case *ii*), all households are equally well off in the world economy because of identical budget constraints.

Alternatively, we can assume that households can trade in markets before the sunspot realization. In a complete market world, agents would be able to trade in contingent claims with payoffs conditional on the sunspot realization. Given the symmetries in the environment with respect to preferences, endowment and expected asset/transfer outcomes associated with the sunspot process, the equilibrium allocation will be one of perfect pooling with each household consuming $y/2$ in every period.[15] Hence, the households will use security markets to pool the risks associated with the sunspot process. Given the *ex ante* symmetry in possible sunspot realizations, it follows that equilibrium contingent-claim prices will be such that a household in country $i$ can afford to trade half of its initial money holdings, $M_{i0}/2$, and half of the entitlement to its future stream of lump-sum transfers, $x_i/2$, in exchange for the corresponding quantities from a household in the other country. As a result, these diversified portfolios enable each household to finance a smooth consumption stream equal to $y/2$ in every period regardless of the sunspot realization.

> **[Note 15]**　See Lucas (1982) for a perfect pooling equilibrium in a two-country world with two currencies. However, Lucas considers only *intrinsic* uncertainty arising from stochastic endowment streams.

We have constructed a rational expectations equilibrium where the equilibrium exchange rate is influenced by a sunspot process. But even though the exchange rate can take on three different values in this example, the households are insulated from any real effects because of their trades in complete markets prior to the sunspot realization. In this world, each government is assumed to print more of its currency each period at the net rate $\epsilon>0$ and hand over the newly printed money to its households as lump-sum transfers. The households in turn have entered into contingent-claim contracts that oblige them to hand over half of this newly printed currency to a household in the other country, while receiving half of that other household's government transfer. Given a sunspot realization that is associated with either case *i*) or case *iii*) above, it follows that these deliveries of newly printed currencies between households are valuable in one direction but not in the other direction.

#### 27.4.2. Fiscal theory of the price level

How can a fiscal theory of the price level overcome this indeterminacy of the exchange rate? In the spirit of section 27.3.11, suppose that each government sets a real level of seigniorage given by

$$x_1=x_2=0.5\cdot f\!\left(\frac{1}{1+\epsilon}\right)\left[1-\frac{1}{1+\epsilon}\right].$$

From equations (27.3.10) and (27.3.11), we see that the governments split the total world seigniorage associated with a gross money growth rate equal to $1+\epsilon$. Given such policies, both governments can satisfy their budget constraints only if the equilibrium exchange rate is indeed $e=1$. Hence, the fiscal theory of the price level here would claim that case *ii*) is the only viable rational expectations equilibrium. In the words of Kocherlakota and Phelan (1999), "the fiscal theory of the price level is, at its core, a device for selecting equilibria from the continuum which can exist in monetary models."

Kocherlakota and Phelan (1999) are skeptical about this recommendation for selecting an equilibrium. The fiscal theory proposes to rule out other equilibria by specifying government policies in such a way that government budget constraints hold only for one particular exchange rate. But what would happen if the sunspot realization signals case *i*) or case *iii*) to the households so that they actually abandon one currency, making it worthless? The fiscal theory formulated by Sims and Woodford contains no answer to this question. Critics of the fiscal theory of the price level instead prefer to specify government policies so that a government's budget constraint is satisfied for *all* hypothetical outcomes, including $e\in\{0,\infty\}$. For example, a government that finds itself issuing a worthless currency could surrender its aspiration to make lump-sum transfers with strictly positive value to its citizens, while the other government would accept that the value of the transfer of newly printed money to its citizens has doubled in real terms. But of course, this remedy to the puzzle would refute the fiscal theory of the price level and once again render the exchange rate indeterminate.

#### 27.4.3. A game theoretic view of the fiscal theory of the price level

Bassetto (2002) agrees with criticisms of the fiscal theory of the price level that question how the government can adopt a fiscal policy without being concerned about outcomes that could make the policy infeasible. Bassetto reformulates the fiscal theory of the price level in terms of a game. The essence of his argument is that in order to select an equilibrium, a government must specify strategies for all arbitrary outcomes so that its desired outcome is the only one that can be supported as an equilibrium outcome, merely on the basis of individual rationality of private actors.

Bassetto (2002) studies a government that seeks to finance occasional deficits by issuing debt in a model with 'trading posts.' In such a trading environment it might happen that not all government debt can be sold because private agents fail to submit enough bids. What would the equilibrium outcome be then? The fiscal theory formulated by Sims and Woodford contains no answer since it presupposes that the government budget constraint will be satisfied for a given fiscal policy. Bassetto provides an answer by arguing that the government should formulate a strategy for that and all other arbitrary outcomes. Specifically, the following government strategy supports the desired fiscal policy as a unique equilibrium outcome. If some debt cannot be sold, the government responds by increasing taxes to make up for the present shortfall, but without altering future taxes. Thus, "the onset of a debt crisis would be accompanied by an increase in the amount of resources that are offered in repayment of debt and hence an increase in the rate of return of government debt. As a consequence, any rational household would respond to a debt crisis by lending the government *more*, rather than less, which ensures that no such crisis can occur in an equilibrium."[16]

> **[Note 16]**　A similar strategy would establish Bassetto's version of the fiscal theory of the price level in section 27.4.2. For example, suppose that each government promises to increase taxation in order to purchase its currency if it turns worthless, say, at the price level that would have prevailed in case *ii*). Such strategies can effectively rule out cases *i*) and *iii*) as equilibrium outcomes, and make exchange rate $e=1$ the only possible equilibrium.

Because Bassetto's argument works equally well in a real economy, the preceding paragraph did not mention money or nominal prices. Moreover, our omission of money seems appropriate since Bassetto studies a cashless economy where the relative price of goods and nominal bonds merely determines the value of the unit of account (the 'dollar'). Atkeson et al. (2010) extend the analysis to a monetary economy, and follow the same approach to multiplicity of equilibria that we took in the cash-in-advance model in section 16.17.3. While theirs is a new-Keynesian model, they analyze sunspot equilibria that satisfy a constraint similar to ours when we imposed an unchanged value for the denominator of equation (16.16.7), without any constraint on each individual next-period price level. In the analysis of Atkeson et al. (2010), the corresponding restriction on sunspot equilibria is that the expected inflation is unchanged when perturbing the sunspot-driven uncertainty in next period's price level.

Note that different versions of the fiscal theory of the price level share the same key assumption that a government can fully commit to its policy or strategy. In chapters 24 and 25, we study credible government policies – policies that a government would like to enact under all circumstances.

### 27.5. Optimal inflation tax: the Friedman rule

Given lump-sum taxation, the sixth monetary doctrine (about the "optimum quantity" of money) establishes the optimality of the Friedman rule. The optimal policy is to satiate the economy with real balances by generating a deflation that drives the net nominal interest rate to zero. In a stationary economy, there can be deflation only if the government retires currency with a government surplus. We now ask if such a costly scheme remains optimal when all government revenues must be raised through distortionary taxation. Or would the Ramsey plan then include an inflation tax on money holdings whose rate depends on the interest elasticity of money demand?

Following Correia and Teles (1996), we show that even with distortionary taxation the Friedman rule is the optimal policy under a transaction technology (27.2.4) that satisfies a homogeneity condition.

Earlier analyses of the optimal tax on money in models with transaction technologies include Kimbrough (1986), Faig (1988), and Guidotti and Vegh (1993). Chari, Christiano, and Kehoe (1996) also develop conditions for the optimality of the Friedman rule in models with cash and credit goods (see section 16.16), and money in the utility function.

#### 27.5.1. Economic environment

We convert our shopping time monetary economy into a production economy with labor $n_t$ as the only input in a linear technology:

$$c_t+g_t=n_t. \tag{27.5.1}$$

The household's time constraint becomes

$$1=\ell_t+s_t+n_t. \tag{27.5.2}$$

The shopping technology is now assumed to be homogeneous of degree $\nu\ge 0$ in consumption $c_t$ and real money balances $\hat m_{t+1}\equiv m_{t+1}/p_t$;

$$s_t=H(c_t,\hat m_{t+1})=c_t^{\nu}H\!\left(1,\frac{\hat m_{t+1}}{c_t}\right), \quad \text{for } c_t>0. \tag{27.5.3}$$

By Euler's theorem we have

$$H_c(c,\hat m)c+H_{\hat m}(c,\hat m)\hat m=\nu H(c,\hat m). \tag{27.5.4}$$

For any consumption level $c$, we also assume a point of satiation in real money balances $\psi c$ such that

$$H_{\hat m}(c,\hat m)=H(c,\hat m)=0, \quad \text{for } \hat m\ge\psi c. \tag{27.5.5}$$

#### 27.5.2. Household's optimization problem

After replacing net income $(y-\tau_t)$ in equation (27.2.7) by $(1-\tau_t)(1-\ell_t-s_t)$, consolidation of budget constraints yields the household's present-value budget constraint

$$\sum_{t=0}^{\infty}q_t^0\left(c_t+\frac{i_t}{1+i_t}\hat m_{t+1}\right)=\sum_{t=0}^{\infty}q_t^0(1-\tau_t)(1-\ell_t-s_t)+b_0+\frac{m_0}{p_0}, \tag{27.5.6}$$

where we have used equation (27.2.8), and $q_t^0$ is the Arrow-Debreu price

$$q_t^0=\prod_{i=0}^{t-1}R_i^{-1}$$

with the numeraire $q_0^0=1$. We have also imposed the transversality conditions,

$$\lim_{T\to\infty}q_T^0\frac{b_{T+1}}{R_T}=0, \tag{27.5.7a}$$

$$\lim_{T\to\infty}q_T^0\hat m_{T+1}=0. \tag{27.5.7b}$$

Given the satiation point in equation (27.5.5), real money balances held for transaction purposes are bounded from above by $\psi$. Real balances may also be held purely for savings purposes if money is not dominated in rate of return by bonds, but an agent would never find it optimal to accumulate balances that violate the transversality condition. Thus, for whatever reason money is being held, condition (27.5.7b) must hold in an equilibrium.

Substitute $s_t=H(c_t,\hat m_{t+1})$ into equation (27.5.6), and let $\lambda$ be the Lagrange multiplier on this present-value budget constraint. At an interior solution, the first-order conditions of the household's optimization problem become

$$c_t:\ \beta^t u_c(t)-\lambda q_t^0\big[(1-\tau_t)H_c(t)+1\big]=0, \tag{27.5.8a}$$

$$\ell_t:\ \beta^t u_\ell(t)-\lambda q_t^0(1-\tau_t)=0, \tag{27.5.8b}$$

$$\hat m_{t+1}:\ -\lambda q_t^0\left[(1-\tau_t)H_{\hat m}(t)+\frac{i_t}{1+i_t}\right]=0. \tag{27.5.8c}$$

From conditions (27.5.8a) and (27.5.8b), we obtain

$$\frac{u_\ell(t)}{1-\tau_t}=u_c(t)-u_\ell(t)H_c(t). \tag{27.5.9}$$

The left side of equation (27.5.9) is the utility of extra leisure obtained from giving up one unit of disposable labor income, which at the optimum should equal the marginal utility of consumption reduced by the disutility of shopping for the marginal unit of consumption, given by the right side of equation (27.5.9). Using condition (27.5.8b) and the corresponding expression for $t=0$ with the numeraire $q_0^0=1$, the Arrow-Debreu price $q_t^0$ can be expressed as

$$q_t^0=\beta^t\frac{u_\ell(t)}{u_\ell(0)}\frac{1-\tau_0}{1-\tau_t}; \tag{27.5.10}$$

and by condition (27.5.8c),

$$\frac{i_t}{1+i_t}=-(1-\tau_t)H_{\hat m}(t). \tag{27.5.11}$$

This last condition equalizes the cost of holding one unit of real balances (the left side) with the opportunity value of the shopping time that is released by an additional unit of real balances, measured on the right side by the extra after-tax labor income that can be generated.

#### 27.5.3. Ramsey plan

Following the method for solving a Ramsey problem in chapter 16, we use the household's first-order conditions to eliminate prices and taxes from its present-value budget constraint. Specifically, we substitute equations (27.5.10) and (27.5.11) into equation (27.5.6), and then multiply by $u_\ell(0)/(1-\tau_0)$. After also using equation (27.5.9), the implementability condition becomes

$$\sum_{t=0}^{\infty}\beta^t\big\{[u_c(t)-u_\ell(t)H_c(t)]c_t-u_\ell(t)H_{\hat m}(t)\hat m_{t+1}-u_\ell(t)(1-\ell_t-s_t)\big\}=0,$$

where we have assumed zero initial assets, $b_0=m_0=0$. Finally, we substitute $s_t=H(c_t,\hat m_{t+1})$ into this expression and invoke Euler's theorem (27.5.4), to arrive at

$$\sum_{t=0}^{\infty}\beta^t\big\{u_c(t)c_t-u_\ell(t)[1-\ell_t-(1-\nu)H(c_t,\hat m_{t+1})]\big\}=0. \tag{27.5.12}$$

The Ramsey problem is to maximize expression (27.2.2) subject to equation (27.5.12) and a feasibility constraint that combines equations (27.5.1) through (27.5.3):

$$1-\ell_t-H(c_t,\hat m_{t+1})-c_t-g_t=0. \tag{27.5.13}$$

Let $\Phi$ and $\{\theta_t\}_{t=0}^{\infty}$ be a Lagrange multiplier on equation (27.5.12) and a sequence of Lagrange multipliers on equation (27.5.13), respectively. First-order conditions for this problem are

$$c_t:\ u_c(t)+\Phi\{u_{cc}(t)c_t+u_c(t)-u_{\ell c}(t)[1-\ell_t-(1-\nu)H(c_t,\hat m_{t+1})]+(1-\nu)u_\ell(t)H_c(t)\}-\theta_t[H_c(t)+1]=0, \tag{27.5.14a}$$

$$\ell_t:\ u_\ell(t)+\Phi\{u_{c\ell}(t)c_t+u_\ell(t)-u_{\ell\ell}(t)[1-\ell_t-(1-\nu)H(c_t,\hat m_{t+1})]\}=-\theta_t, \tag{27.5.14b}$$

$$\hat m_{t+1}:\ H_{\hat m}(t)[\Phi(1-\nu)u_\ell(t)-\theta_t]=0. \tag{27.5.14c}$$

The first-order condition for real money balances (27.5.14c) is satisfied when either $H_{\hat m}(t)=0$ or

$$\theta_t=\Phi(1-\nu)u_\ell(t). \tag{27.5.15}$$

We now show that equation (27.5.15) cannot be a solution of the problem. Notice that when $\nu>1$, equation (27.5.15) implies that the multipliers $\Phi$ and $\theta_t$ will either be zero or have opposite signs. Such a solution is excluded because $\Phi$ is nonnegative, while the insatiable utility function implies that $\theta_t$ is strictly positive. When $\nu=1$, a strictly positive $\theta_t$ also excludes equation (27.5.15) as a solution. To reject equation (27.5.15) for $\nu\in[0,1)$, we substitute equation (27.5.15) into equation (27.5.14b),

$$u_\ell(t)+\Phi\{u_{c\ell}(t)c_t+\nu u_\ell(t)-u_{\ell\ell}(t)[1-\ell_t-(1-\nu)H(c_t,\hat m_{t+1})]\}=0,$$

which is a contradiction because the left side is strictly positive, given our assumption that $u_{c\ell}(t)\ge 0$. We conclude that equation (27.5.15) cannot characterize the solution of the Ramsey problem when the transaction technology is homogeneous of degree $\nu\ge 0$, so the solution has to be $H_{\hat m}(t)=0$. In other words, the social planner follows the Friedman rule and satiates the economy with real balances. According to condition (27.5.8c), this aim can be accomplished with a monetary policy that sustains a zero net nominal interest rate.

As an illustration of how the Ramsey plan is implemented, suppose that $g_t=g$ in all periods. Example 1 of chapter 16 presents the Ramsey plan for this case if there were no transaction technology and no money in the model. The optimal outcome is characterized by a constant allocation $(\hat c,\hat n)$ and a constant tax rate $\hat\tau$ that supports a balanced government budget. We conjecture that the Ramsey solution to the present monetary economy shares that real allocation. But how can it do so in the present economy with its additional constraint in the form of a transaction technology? First, notice that the preceding Ramsey solution calls for satiating the economy with real balances, so there will be no time allocated to shopping in the Ramsey outcome. Second, the real balances needed to satiate the economy are constant over time and equal to

$$\frac{M_{t+1}}{p_t}=\psi\hat c, \quad \forall t\ge 0, \tag{27.5.16}$$

and the real return on money is equal to the constant real interest rate,

$$\frac{p_t}{p_{t+1}}=R, \quad \forall t\ge 0. \tag{27.5.17}$$

Third, the real balances in equation (27.5.16) also equal the real value of assets acquired by the government in period 0 from selling the money supply $M_1$ to the households. These government assets earn a net real return in each future period equal to

$$(R-1)\psi\hat c=R\frac{M_t}{p_{t-1}}-\frac{M_{t+1}}{p_t}=\frac{p_{t-1}}{p_t}\frac{M_t}{p_{t-1}}-\frac{M_{t+1}}{p_t}=\frac{M_t-M_{t+1}}{p_t},$$

where we have invoked equations (27.5.16) and (27.5.17) to show that the interest earnings just equal the funds for retiring currency from circulation in all future periods needed to sustain an equilibrium in the money market with a zero net nominal interest rate. It is straightforward to verify that households would be happy to incur the indebtedness of the initial period. They use the borrowed funds to acquire money balances and meet future interest payments by surrendering some of these money balances. Yet their real money balances are unchanged over time because of the falling price level. In this way, money holdings are costless to the households, and their optimal decisions with respect to consumption and labor are the same as in the nonmonetary version of this economy.
