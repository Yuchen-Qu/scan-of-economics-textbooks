---
title: "Chapter 16 Optimal Taxation with Commitment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "756-778"
printed_pages: "717-739"
transcribed: "2026-12-24"
---

## Chapter 16 Optimal Taxation with Commitment

### 16.16. Nominal debt as state-contingent real debt

We now turn to a monetary economy of Lucas and Stokey (1983) that, with special preferences, Chari, Christiano, and Kehoe (1996) used to study the optimality of the Friedman rule and whether equilibrium price level adjustments can transform nominal non-state-contingent debt into state-contingent real debt. In particular, Chari, Christiano and Kehoe restricted preferences to satisfy Assumption 1 below in order to show optimality of the Friedman rule. They stated no additional conditions to reach their conclusion that, under an appropriate policy, non-state-contingent nominal government debt can be transformed into state-contingent real debt. However, we find that their statements about the equivalence of allocations under these two debt structures require stronger assumptions because of a potential sign-switching problem with optimal debt across state realizations at a point in time. To obtain Chari, Christiano and Kehoe's conclusion, we add our Assumption 2 below.

Our strategy is to follow Chari, Christiano, and Kehoe. First, in subsection 16.16.2, we find a Ramsey plan and an associated Ramsey allocation for a nonmonetary economy with state-contingent government debt. Then, in subsection 16.16.3, we state conditions on fundamentals that allow that same allocation to be supported by a Ramsey plan for a monetary economy having only nominal non-state-contingent debt.

A key outcome here is that the Ramsey equilibrium in the monetary economy makes the price level fluctuate in response to government expenditure shocks. The price level adjusts to deliver history-contingent returns to holders of government debt required to support the Ramsey allocation. This structure includes many, if not most, components of a ‘fiscal theory of the price level’.[20] That it does so in a coherent way can help us describe a set of contentious issues associated with some expositions of fiscal theories of the price level. We take up this theme in section 16.17, and again in chapter 27.

> **[Note 20]**　We admit that some writers could legitimately beg to differ here because we have chosen to express the fiscal theory of the price level within the straightjacket of a rational expectations competitive equilibrium in an Arrow-Debreu complete markets economy. Some would argue that the fiscal theory of the price level can dispense with auxiliary assumptions like rational expectations and complete markets.

#### 16.16.1. Setup and main ideas

The production technology is as in (16.12.1) except that there are now two distinct goods being produced; a ‘cash good’ and a ‘credit good’. Let $c_{1t}(s^t)$ and $c_{2t}(s^t)$ denote the household's consumption of the cash good and the credit good, respectively, while government consumption $g_t(s_t)$ is made up of credit goods only. The feasibility condition becomes

$$c_{1t}(s^t)+c_{2t}(s^t)+g_t(s_t)=n_t(s^t). \tag{16.16.1}$$

The household's preferences are ordered by

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\,u\big[c_{1t}(s^t),c_{2t}(s^t),\ell_t(s^t)\big],\ \beta\in(0,1) \tag{16.16.2}$$

where $u$ is increasing, strictly concave, and twice continuously differentiable in all of its arguments. Moreover, the utility function satisfies the Inada conditions

$$\lim_{c_1\downarrow 0}u_1(s^t)=\lim_{c_2\downarrow 0}u_2(s^t)=\lim_{\ell\downarrow 0}u_3(s^t)=+\infty,$$

where $u_j$ is the derivative of $u$ with respect to its $j$th argument.

In period $t$, households trade money, assets, and goods in particular ways. At the start of period $t$, after observing the current state $s_t$, households trade money and assets in a centralized securities market. The assets are one-period, state-noncontingent, nominal discount bonds. Let $M_{t+1}(s^t)$ and $B_{t+1}(s^t)$ denote the money and the nominal bonds held at the end of the securities market trading. Let $R_t(s^t)$ denote the gross nominal interest rate, so $1/R_t(s^t)$ is the purchase price of bonds. After securities trading, each household splits into a worker and a shopper. The shopper must use the money to purchase cash goods. To purchase credit goods, the shopper issues one-period nominal claims that are to be settled in the securities market in the next period. The worker is paid in cash at the end of the period. He adds this cash to any cash unexpended during shopping and carries it into the next period.

The household's budget constraint in the securities market is

$$\begin{aligned}M_{t+1}(s^t)+B_{t+1}(s^t)/R_t(s^t) &= B_t(s^{t-1})\\&+M_t(s^{t-1})-P_{t-1}(s^{t-1})c_{1t-1}(s^{t-1})-P_{t-1}(s^{t-1})c_{2t-1}(s^{t-1})\\&+P_{t-1}(s^{t-1})\big[1-\tau_{t-1}^n(s^{t-1})\big]n_{t-1}(s^{t-1}), \tag{16.16.3}\end{aligned}$$

where $P$ is the nominal price of goods. The left side of (16.16.3) is the nominal value of assets held at the end of securities market trading. The first term on the right side is the value of nominal debt bought in the preceding period. The next two terms on the right side are the shopper's unspent cash. The fourth term is the payment for credit goods, and the last term is after-tax labor earnings. Purchases of cash goods must satisfy a cash-in-advance constraint:

$$P_t(s^t)c_{1t}(s^t)\leq M_{t+1}(s^t). \tag{16.16.4}$$

Let $\lambda_t(s^t)$ and $\mu_t(s^t)$ be the Lagrange multipliers on constraints (16.16.3) and (16.16.4), respectively. The first-order conditions for the household's problem are

$$c_{1t}(s^t):\ \beta^t\pi_t(s^t)u_1(s^t)=P_t(s^t)\left[\mu_t(s^t)+\sum_{s^{t+1}|s^t}\lambda_{t+1}(s^{t+1})\right], \tag{16.16.5a}$$

$$c_{2t}(s^t):\ \beta^t\pi_t(s^t)u_2(s^t)=P_t(s^t)\sum_{s^{t+1}|s^t}\lambda_{t+1}(s^{t+1}), \tag{16.16.5b}$$

$$n_t(s^t):\ \beta^t\pi_t(s^t)u_3(s^t)=P_t(s^t)\big[1-\tau_t^n(s^t)\big]\sum_{s^{t+1}|s^t}\lambda_{t+1}(s^{t+1}), \tag{16.16.5c}$$

$$M_{t+1}(s^t):\ \lambda_t(s^t)=\mu_t(s^t)+\sum_{s^{t+1}|s^t}\lambda_{t+1}(s^{t+1}), \tag{16.16.5d}$$

$$B_{t+1}(s^t):\ \lambda_t(s^t)/R_t(s^t)=\sum_{s^{t+1}|s^t}\lambda_{t+1}(s^{t+1}). \tag{16.16.5e}$$

After substituting (16.16.5d) into (16.16.5a), (16.16.5e) into (16.16.5b), and (16.16.5e) into (16.16.5c), respectively, the following conditions emerge

$$\beta^t\pi_t(s^t)u_1(s^t)=P_t(s^t)\lambda_t(s^t), \tag{16.16.6a}$$

$$\beta^t\pi_t(s^t)u_2(s^t)=P_t(s^t)\lambda_t(s^t)/R_t(s^t), \tag{16.16.6b}$$

$$\beta^t\pi_t(s^t)u_3(s^t)=P_t(s^t)\big[1-\tau_t^n(s^t)\big]\lambda_t(s^t)/R_t(s^t). \tag{16.16.6c}$$

By (16.16.6), marginal rates of substitution between goods and leisure satisfy

$$\frac{u_1(s^t)}{R_t(s^t)u_3(s^t)}=\frac{u_2(s^t)}{u_3(s^t)}=\frac{1}{1-\tau_t^n(s^t)}.$$

Hence, the marginal rate of substitution between the cash good and credit good equals the nominal interest rate,

$$\frac{u_1(s^t)}{u_2(s^t)}=R_t(s^t).$$

Another expression for the nominal interest rate is obtained by solving for $\lambda_t(s^t)$ from (16.16.6a) and a corresponding expression for $\lambda_{t+1}(s^{t+1})$, which are then substituted into (16.16.5e) to get

$$R_t(s^t)=\frac{u_1(s^t)/P_t(s^t)}{\beta\sum_{s_{t+1}}\pi_{t+1}(s^{t+1}|s^t)u_1(s^{t+1})/P_{t+1}(s^{t+1})}. \tag{16.16.7}$$

In an equilibrium, the nominal interest rate must satisfy $R_t(s^t)\geq 1$ because otherwise, households could make infinite profits by buying money and selling bonds. This inequality captures the much discussed zero lower bound on the net nominal interest rate $R_t(s^t)-1$.

Money is injected into and withdrawn from the economy through government open-market operations in the securities market. The constraint on open market operations is

$$\begin{aligned}M_{t+1}(s^t)-M_t(s^{t-1})+B_{t+1}(s^t)/R_t(s^t) &= B_t(s^{t-1})\\&+P_{t-1}(s^{t-1})g_{t-1}(s_{t-1})-P_{t-1}(s^{t-1})\tau_{t-1}^n(s^{t-1})n_{t-1}(s^{t-1}). \tag{16.16.8}\end{aligned}$$

The terms on the left side of this equation are the assets sold by the government. The first term on the right is the payment on debt incurred in the preceding period, the second term is the payment for government consumption, and the third term is tax receipts. Recall that government consumption consists solely of credit goods.

To ensure that the Ramsey problem is nontrivial in this environment, we follow Chari et al. (1996) and assume that households hold no nominal assets at the beginning of period 0, $M_0(s^{-1})=B_0(s^{-1})=0$.[21] Hence, the government constraint (16.16.8) in period 0 becomes

$$M_1(s^0)+B_1(s^0)/R_0(s^0)=0. \tag{16.16.9}$$

> **[Note 21]**　As in the case of our earlier restriction on the capital tax in period 0, the initial condition here restricts the government's access to nondistorting ways of financing its expenditures. In a monetary economy, if the initial stock of nominal assets held by households is positive, then welfare is maximized by increasing the initial price level to infinity. If the initial stock is negative, then welfare is maximized by setting the initial price level so low that those initial assets are sufficient to finance the government's entire stream of expenditures without ever having to levy distorting taxes.

Starting with (16.16.8), and then recursively eliminating debt issued in a preceding period, by using corresponding versions of (16.16.8), continuing all the way back to time 0 when (16.16.9) applies, we arrive at the following expression for how nominal, state-noncontingent debt evolves over time,

$$\begin{aligned}B_{t+1}(s^t) &= \sum_{j=0}^{t-1}\left(\prod_{k=j}^{t}R_k(s^k)\right)P_j(s^j)\big[g_j(s_j)-\tau_j^n(s^j)n_j(s^j)\big]\\&\quad+\sum_{j=1}^{t-1}\left(\prod_{k=j}^{t}R_k(s^k)\right)\big[1-R_{j-1}(s^{j-1})\big]M_j(s^{j-1})\\&\quad-R_t(s^t)M_{t+1}(s^t). \tag{16.16.10}\end{aligned}$$

Chari et al. (1996) maintain the following assumption:

**Assumption 1:** The utility function is of the form $u(c_1,c_2,\ell)=V(f(c_1,c_2),\ell)$ where $f$ is homothetic.

Under this assumption, Chari et al. (1996) demonstrate that the Friedman rule is optimal, i.e., the Ramsey equilibrium has $R_t(s^t)=1$ for all $s^t$. Despite the need to use some distorting taxes in the Ramsey equilibrium, it is not optimal to levy an inflation tax. Moreover, the Ramsey solution in our monetary economy with nominal, state-noncontingent debt yields an allocation that is identical to that in a frictionless nonmonetary economy in which the government issues (real) state-contingent debt. This finding enables us in the next section first to solve the Ramsey problem for the nonmonetary economy, and then to verify that the Ramsey allocation for the nonmonetary economy is also the Ramsey allocation for the monetary economy.

The reason that identical Ramsey allocations can prevail for the two economies is that the nominal, state-noncontingent debt in the monetary economy can in effect be transformed into state-contingent real debt by systematically varying the price level. In bad times associated with high government expenditures, it is optimal to raise the price level so that real debt payments can be made to be relatively small. In good times with low government expenditures, it is optimal to lower the price level to make real debt payments become relatively large.

The above description of an optimal policy potentially identifies a technical problem that could potentially invalidate the finding of Chari et al. (1996). Specifically, while monetary policy can be used to vary the size of real indebtedness at the beginning of a period, it can never alter the *sign* of the asset position inherited from last period. Hence, monetary policy cannot replicate a state-contingent debt policy in the nonmonetary economy if there is any period when the nonmonetary economy has positive state-contingent indebtedness under some realizations of the state and negative under others. Therefore, we must add the following assumption on primitives that will suffice to justify the finding of Chari et al. (1996).

**Assumption 2:** The Ramsey equilibrium in the nonmonetary economy with state-contingent debt has strictly positive indebtedness, $b_t(s^t)>0$, in all periods $t\geq 1$ after all histories $s^t$.

#### 16.16.2. Optimal taxation in a nonmonetary economy

Here we solve the Ramsey problem in a frictionless nonmonetary economy. Then in the next section, we will show how, under a particular monetary policy, the same optimal allocation can also be supported as an equilibrium of the monetary economy.

To have a complete set of tax instruments in the nonmonetary economy, we introduce a value-added tax on good 1, $\tau_t^{c1}(s^t)$; it becomes a subsidy when negative. The government's budget constraint at time $t$ after history $s^t$ becomes

$$\begin{aligned}\sum_{s_{t+1}}q_{t+1}^t(s_{t+1},s^t)b_{t+1}(s_{t+1}|s^t) &= b_t(s_t|s^{t-1})\\&+g_t(s_t)-\tau_t^n(s^t)n_t(s^t)-\tau_t^{c1}(s^t)c_{1t}(s^t), \tag{16.16.11}\end{aligned}$$

where as earlier, $b_{t+1}(s_{t+1}|s^t)$ is a state-contingent asset traded in period $t$ at the price $q_{t+1}^t(s_{t+1},s^t)$, in terms of time $t$ goods (not including any value-added tax on good 1).

The representative household maximizes expression (16.16.2) subject to its present-value budget constraint:

$$\begin{aligned}\sum_{t=0}^{\infty}\sum_{s^t}q_t^0(s^t)\big\{[1+\tau_t^{c1}(s^t)]c_{1t}(s^t)+c_{2t}(s^t)\big\} &= \sum_{t=0}^{\infty}\sum_{s^t}q_t^0(s^t)\big[1-\tau_t^n(s^t)\big]n_t(s^t). \tag{16.16.12}\end{aligned}$$

The first-order conditions for this problem imply

$$q_t^0(s^t)=\beta^t\pi(s^t)\frac{u_2(s^t)}{u_2(s^0)}, \tag{16.16.13a}$$

$$1+\tau_t^{c1}(s^t)=\frac{u_1(s^t)}{u_2(s^t)}, \tag{16.16.13b}$$

$$1-\tau_t^n(s^t)=\frac{u_3(s^t)}{u_2(s^t)}. \tag{16.16.13c}$$

After using these expressions to eliminate prices and taxes from the household's present-value budget constraint (16.16.12), the implementability condition in the Ramsey problem becomes

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\big[u_1(s^t)c_{1t}(s^t)+u_2(s^t)c_{2t}(s^t)-u_3(s^t)n_t(s^t)\big]=0. \tag{16.16.14}$$

The first-order conditions of the Ramsey problem with respect to consumption goods $c_{it}(s^t)$, $i=1,2$, are

$$(1+\Phi)u_i(s^t)+\Phi\left[\sum_{j=1}^{2}u_{ji}(s^t)c_{jt}(s^t)-u_{3i}(s^t)n_t(s^t)\right]=\theta_t(s^t), \tag{16.16.15}$$

where $\Phi$ and $\theta_t(s^t)$ are Lagrange multipliers on implementability condition (16.16.14) and resource constraint (16.16.1), respectively. After dividing by $u_i(s^t)$ and noting that by Assumption 1, $u_{3i}(s^t)/u_i(s^t)=V_{12}(s^t)/V_1(s^t)$, we have

$$(1+\Phi)+\Phi\left[\sum_{j=1}^{2}\frac{u_{ji}(s^t)c_{jt}(s^t)}{u_i(s^t)}-\frac{V_{12}(s^t)}{V_1(s^t)}n_t(s^t)\right]=\frac{\theta_t(s^t)}{u_i(s^t)}, \tag{16.16.16}$$

for $i=1,2$. Next, note that a utility function that satisfies Assumption 1 implies that the value of the summation on the left side of expression (16.16.16) is the same for $i=1$ and $i=2$.[22] Thus, the value of the entire left side

> **[Note 22]**　Recall that homotheticity, as in Assumption 1, implies that for any constant $\kappa>0$,
>
> $$\frac{u_1\big[\kappa c_{1t}(s^t),\kappa c_{2t}(s^t),n_t(s^t)\big]}{u_2\big[\kappa c_{1t}(s^t),\kappa c_{2t}(s^t),n_t(s^t)\big]}=\frac{u_1\big[c_{1t}(s^t),c_{2t}(s^t),n_t(s^t)\big]}{u_2\big[c_{1t}(s^t),c_{2t}(s^t),n_t(s^t)\big]}.$$
>
> Differentiating this expression with respect to $\kappa$ and evaluating at $\kappa=1$ gives
>
> $$\sum_{j=1}^{2}\frac{u_{j1}(s^t)c_{jt}(s^t)}{u_1(s^t)}=\sum_{j=1}^{2}\frac{u_{j2}(s^t)c_{jt}(s^t)}{u_2(s^t)}.$$

of expression (16.16.16) is the same for $i=1$ and $i=2$ and consequently, so must the value of the right side be, so that it follows that $u_1(s^t)=u_2(s^t)$. From expression (16.16.13b), we then conclude that the two consumption goods are taxed at the same rates, i.e., $\tau_t^{c1}(s^t)=0$.[23]

> **[Note 23]**　Given that we use tax instruments $\tau_t^{c1}(s^t)$ and $\tau_t^n(s^t)$ to control the tax wedges between $c_{1t}(s^t)$, $c_{2t}(s^t)$ and $\ell_t(s^t)$, equal taxation of the two goods implies $\tau_t^{c1}(s^t)=0$, and hence, the optimal tax wedge between goods consumption and leisure is attained with the labor tax. If we instead had formulated the problem with two separate value-added taxes on the two goods, $\tau_t^{c1}$ and $\tau_t^{c2}$, but no labor tax, the equal taxation result for goods would have meant $\tau_t^{c1}(s^t)=\tau_t^{c2}(s^t)$, where the level of that common value-added tax rate would have served the same role as the present labor tax, i.e., to establish the optimal tax wedge between goods consumption and leisure.

Given $\tau_t^{c1}(s^t)=0$, the government debt satisfies an expression analogous to expression (16.14.1), namely,

$$\begin{aligned}b_t(s_t|s^{t-1}) &= \tau_t^n(s^t)n_t(s^t)-g_t(s_t)\\&\quad+\sum_{j=1}^{\infty}\sum_{s^{t+j}|s^t}q_{t+j}^t(s^{t+j})\big[\tau_{t+j}^n(s^{t+j})n_{t+j}(s^{t+j})-g_{t+j}(s_{t+j})\big]\\&=\sum_{j=0}^{\infty}\sum_{s^{t+j}|s^t}\beta^j\pi_{t+j}(s^{t+j}|s^t)\frac{u_2(s^{t+j})}{u_2(s^t)}\\&\quad\cdot\left\{\big[1-\frac{u_3(s^{t+j})}{u_2(s^{t+j})}\big]\cdot\big[c_{1t+j}(s^{t+j})+c_{2t+j}(s^{t+j})+g_{t+j}(s^{t+j})\big]-g_{t+j}(s_{t+j})\right\}. \tag{16.16.17}\end{aligned}$$

#### 16.16.3. Optimal policy in a corresponding monetary economy

We want to verify our conjecture that the optimal allocation of the nonmonetary economy with state-contingent debt can be attained in the monetary economy with state-noncontingent nominal debt under a monetary policy that implements the Friedman rule, i.e., $R_t(s^t)=1$ for all $s^t$.

At the beginning of any period $t>0$ and history $s^t$, given outstanding nominal assets $\{M_t(s^{t-1}),B_t(s^{t-1})\}$ and last period's price level $P_{t-1}(s^{t-1})$, the government targets a current price level equal to

$$P_t(s^t)=\frac{\big\{P_{t-1}(s^{t-1})\big[g_{t-1}(s_{t-1})-\tau_{t-1}^n(s^{t-1})n_{t-1}(s^{t-1})\big]+M_t(s^{t-1})+B_t(s^{t-1})\big\}}{b_t(s_t|s^{t-1})}, \tag{16.16.18}$$

which is evidently a function of the beginning-of-period indebtedness of the corresponding nonmonetary economy, $b_t(s_t|s^{t-1})>0$. The government attains the target by conducting open-market operations to make the money supply become

$$M_{t+1}(s^t)=P_t(s^t)c_{1t}(s^t), \tag{16.16.19}$$

and the resulting nominal debt level $B_{t+1}(s^t)$ is given by (16.16.8), or equivalently, by (16.16.10). Note that, if our conjecture $R_t(s^t)=1$ is correct, policy rule (16.16.18) and government budget constraint (16.16.8) imply

$$\frac{M_{t+1}(s^t)+B_{t+1}(s^t)}{P_t(s^t)}=b_t(s_t|s^{t-1}). \tag{16.16.20}$$

We now proceed as if our conjecture is correct, and verify that the gross nominal interest rate given by expression (16.16.7) would indeed equal to unity under the government policy we have described. The key steps in verifying that the policy attains $R_t(s^t)=1$ are:

$$\begin{aligned}R_t(s^t) &= \frac{u_2(s^t)/P_t(s^t)}{\beta\sum_{s_{t+1}}\pi_{t+1}(s^{t+1}|s^t)u_2(s^{t+1})/P_{t+1}(s^{t+1})}\\&=\frac{1/P_t(s^t)}{\sum_{s_{t+1}}q_{t+1}^t(s_{t+1},s^t)/P_{t+1}(s^{t+1})}\\&=\frac{1/P_t(s^t)}{\sum_{s_{t+1}}q_{t+1}^t(s_{t+1},s^t)\frac{b_{t+1}(s_{t+1}|s^t)}{P_t(s^t)\big[g_t(s_t)-\tau_t^n(s^t)\big]+M_{t+1}(s^t)+B_{t+1}(s^t)}}\\&=\frac{g_t(s_t)-\tau_t^n(s^t)+b_t(s_t|s^{t-1})}{\sum_{s_{t+1}}q_{t+1}^t(s_{t+1},s^t)b_{t+1}(s_{t+1}|s^t)}=1.\end{aligned}$$

Under our conjecture, the first equality above substitutes $u_2(s^t)=u_1(s^t)$ into expression (16.16.7). The second equality uses expression (16.16.13a) for the price of state-contingent claims in the nonmonetary economy. The third equality uses policy rule (16.16.18) for the price level $P_{t+1}(s^{t+1})$, while the fourth equality invokes expression (16.16.20). The last equality follows from government budget constraint (16.16.11) in the nonmonetary economy and hence, we have confirmed that our conjecture $R_t(s^t)=1$ is correct.

Next, even though it is redundant, it is instructive to verify that the government budget constraint of the nonmonetary economy implies the budget constraint of the monetary economy. Starting with government budget constraint (16.16.11) in the nonmonetary economy with $\tau_t^{c1}(s^t)=0$, we use expression (16.16.13a) for the price of state-contingent claims (where $u_2(s^t)=u_1(s^t)$), and eliminate all state-contingent debt by using policy rule (16.16.18),

$$\begin{aligned}&\sum_{s_{t+1}}\beta\pi_{t+1}(s^{t+1}|s^t)\frac{u_1(s^{t+1})}{u_1(s^t)}\\&\quad\cdot\frac{P_t(s^t)}{P_{t+1}(s^{t+1})}\left\{\big[g_t(s_t)-\tau_t^n(s^t)n_t(s^t)\big]+\frac{M_{t+1}(s^t)+B_{t+1}(s^t)}{P_t(s^t)}\right\}\\&=\frac{P_{t-1}(s^{t-1})}{P_t(s^t)}\left\{\big[g_{t-1}(s_{t-1})-\tau_{t-1}^n(s^{t-1})n_{t-1}(s^{t-1})\big]+\frac{M_t(s^{t-1})+B_t(s^{t-1})}{P_{t-1}(s^{t-1})}\right\}\\&\quad+g_t(s_t)-\tau_t^n(s^t)n_t(s^t).\end{aligned}$$

Invoking equilibrium expression (16.16.7) for the nominal interest rate, this expression can be written

$$\begin{aligned}&\big[R_t(s^t)\big]^{-1}\left\{\big[g_t(s_t)-\tau_t^n(s^t)n_t(s^t)\big]+\frac{M_{t+1}(s^t)+B_{t+1}(s^t)}{P_t(s^t)}\right\}\\&=\frac{P_{t-1}(s^{t-1})}{P_t(s^t)}\left\{\big[g_{t-1}(s_{t-1})-\tau_{t-1}^n(s^{t-1})n_{t-1}(s^{t-1})\big]+\frac{M_t(s^{t-1})+B_t(s^{t-1})}{P_{t-1}(s^{t-1})}\right\}\\&\quad+g_t(s_t)-\tau_t^n(s^t)n_t(s^t).\end{aligned}$$

Since we have confirmed that $R_t(s^t)=1$ under the postulated monetary policy, this expression can then be simplified to become government budget constraint (16.16.8) in the monetary economy.

#### 16.16.4. Sticky prices

Schmitt-Grohe and Uribe (2004a) and Siu (2004) analyze optimal monetary and fiscal policies in economies in which the government can issue only *nominal* risk-free debt. Unanticipated inflation makes risk-free nominal debt state contingent in real terms and provides a motive for the government to make inflation vary. Schmitt-Grohe and Uribe and Siu both focus on how price stickiness would affect the government's use of fluctuations in inflation as an indirect way of introducing state-contingent debt. They find that even a very small amount of price stickiness causes the volatility of the optimal inflation rate to become very small. Thus, the government abstains from using the indirect inflation channel for synthesizing state-contingent debt. The authors relate their finding to the aspect of Aiyagari's et al.'s (2002) calculations for an economy with no state-contingent debt, mentioned in footnote 11 of this chapter, that the Ramsey allocation in their economy without state-contingent debt closely approximates that for the economy with complete markets.

### 16.17. Relation to fiscal theories of the price level

In chapter 27, we take up monetary-fiscal theories of inflation, including one that has been christened a ‘fiscal theory of the price level’. The model of the previous section includes components that combine to give rise to all of the forces active in that theory. As emphasized by Niepelt (2004), accounts of that theory are too often at best incomplete because they leave implicit aspects of an underlying general equilibrium model. For that reason, we find it enlightening to interpret statements about the fiscal theory of the price level within the context of a coherent general equilibrium model like that of Chari, Christiano, and Kehoe (1996).

#### 16.17.1. Budget constraint versus asset pricing equation

To take a prominent example, Cochrane (2005) asserts that under a fiat money system there exists no government budget constraint, only a *valuation equation* for nominal government debt. To express Cochrane's point of view within the economy of Chari, Christiano, and Kehoe (1996), solve for $b_t(s_t|s^{t-1})$ from policy rule (16.16.18) and substitute the outcome into (16.16.17) to get

$$\begin{aligned}&\frac{M_t(s^{t-1})+B_t(s^{t-1})+P_{t-1}(s^{t-1})\big[g_{t-1}(s_{t-1})-\tau_{t-1}^n(s^{t-1})\big]}{P_t(s^t)}\\&=\tau_t^n(s^t)n_t(s^t)-g_t(s_t)\\&\quad+\sum_{j=1}^{\infty}\sum_{s^{t+j}|s^t}q_{t+j}^t(s^{t+j})\big[\tau_{t+j}^n(s^{t+j})n_{t+j}(s^{t+j})-g_{t+j}(s_{t+j})\big]. \tag{16.17.1}\end{aligned}$$

The left side is the stock of nominal liabilities of the government outstanding at the beginning of period $t$ divided by the equilibrium price level $P_t(s^t)$. The right side is the real value of future government surpluses. Cochrane notes the resemblance of this equation to an asset pricing equation and interprets it as a fiscal theory of the price level by asserting that news about the right side of (16.17.1) will cause immediate adjustments in the price level that he regards as ‘revaluations’ of the government's outstanding stock of government debt.

Niepelt (2004) objects to isolating equation (16.17.1) and interpreting it in this way. Niepelt's perspective can be expressed neatly within the Chari, Christiano, and Kehoe model. Here it is the stochastic process for the price level that is an equilibrium object that adjusts to create a stochastic process of realized return on nominal government debt that does the same job as state-contingent real government debt. Within an equilibrium, individuals are never ‘surprised’ or ‘disappointed’ by rate of return realizations on nominal government debt. As the economy passes from one Arrow-Debreu node to its successor, Cochrane's favorite equation (16.17.1) of course prevails (along with other equations such as the household's intertemporal optimization conditions that help determine a continuation equilibrium), but it is potentially misleading to promote equation by itself (16.17.1) to the status of a complete theory of the price level.

#### 16.17.2. Disappearance of quantity theory?

Actually, a version of the quantity theory coexists along with equation (16.17.1) in the Chari, Christiano, and Kehoe model. To see this, note that the government can set the initial price level $P_0(s^0)$ to any positive number by executing an appropriate time 0 open market operation.[24] Thus, we can regard the time 0 government budget constraint (16.16.9) as a constraint on a time 0 open market operation. The government can set the nominal money supply $M_1(s^0)>0$ to an arbitrary positive number subject to the constraint $B_1(s^0)=-M_1(s^0)$ that holds under the Friedman rule. The government issues money to purchase nominally denominated bonds subject to $B_1(s^0)=-M_1(s^0)$, as given by government budget constraint (16.16.9) under the Friedman rule. The household is willing to issue these bonds in exchange for money. Presuming that the cash-in-advance constraint is satisfied with equality, the price level and money supply then conform to $P_0(s^0)c_{10}(s^0)=M_1(s^0)$, which is a version of the quantity theory equation for the price level at time 0.[25] This equation provides the basis for a sharp statement of the quantity theory: with fiscal policy being held constant, a time 0 open market operation that increases $M_1(s^0)$ leads to a proportionate increase in the price level at all histories and dates while leaving the equilibrium allocation and real rates of return unaltered.

> **[Note 24]**　The argument of this subsection treats time 0 in a peculiar way because no endogenous variables inherited from the past impede independently manipulating time 0 (and all subsequent) nominal quantities. This special treatment of time 0 also characterizes many other presentations of the quantity theory of money as a ‘pure units change’ experiment that multiplies nominal quantities at all dates and all histories by the same positive scalar. Commenting on a paper by Robert Townsend at the Minneapolis Federal Reserve Bank in 1985, Ramon Marimon asked ‘when is time 0?', thereby anticipating doubts expressed by Niepelt (2004).

> **[Note 25]**　Under the Friedman rule with a zero nominal interest rate, the household would be indifferent between holding excess balances of money above and beyond cash-in-advance constraint (16.16.4) or holding of nominal government bonds. Likewise, the government would be indifferent about whether to issue nominal indebtedness in the form of nominal bonds or money, because both liabilities carry the same cost to the government, either in the form of interest payments on bonds or open-market repurchases of money to deliver a deflation that amounts to the same real return on money as on bonds. However, while the composition of nominal government liabilities is indeterminate under the Friedman rule, the total amount of such liabilities and hence, the price level is determinate.

#### 16.17.3. Price level indeterminacy under interest rate peg

Sargent and Wallace (1975) established that an interest rate peg leads to price level indeterminacy in an *ad hoc* macroeconomic model. We demonstrate how the same result arises in two different forms in the Chari, Christiano, and Kehoe model. First, using an argument similar to that of the quantity theory in section 16.17.2, we show that a proportionate increase in the price level at all histories and dates is consistent with a given interest rate peg. Second, we extend the indeterminacy result to an economy with ongoing sunspot uncertainty.

We simplify our analysis by setting all distortionary taxes, government consumption, and government bond issues equal to zero. We assume that the government can levy a real lump sum tax $\tau_t^h(s^t)$ on the household at time $t$ after history $s^t$. A negative value of $\tau_t^h(s^t)$ means a lump sum transfer to the household. As with other taxes, the lump sum tax is payable in money and paid to the government in the securities market; when $\tau_t^h(s^t)$ is negative, the household receives the lump sum transfer as money in the securities market. The new version of government budget constraint (16.16.8) becomes

$$M_{t+1}(s^t)-M_t(s^{t-1})=-P_t(s^t)\tau_t^h(s^t), \tag{16.17.2}$$

where now the government uses the revenues from lump sum taxation to alter the money supply in the securities market. The new version of government constraint (16.16.9) in period 0 is

$$M_1(s^0)=-P_0(s^0)\tau_0^h(s^0). \tag{16.17.3}$$

Under an interest rate peg, the government stands ready to accommodate any money demand that arises at the pegged interest rate. What will be the resulting equilibrium price level? Note from interest rate expression (16.16.7) that any proportionate increase in the price level at all histories and dates is consistent with a given interest rate peg. This means that the price level is indeterminate under an interest rate peg.

We now turn to a form of price level indeterminacy that can be driven by ongoing sunspot uncertainty. For a given interest rate peg $R_t(s^t)$ and a current price level $P_t(s^t)$, interest rate expression (16.16.7) implies a unique magnitude for the denominator of that equation, but not for the individual price levels $P_{t+1}(s^{t+1})$ after each history $s^{t+1}$ in the next period. There exist equilibria in which next period's price level depend on a sunspot, so long as restriction (16.16.7) is satisfied with respect to the expected inverse of next period's price level, weighted by the marginal utilities in different states next period. Hence, when the government stands ready to accommodate any such system of expectations, an interest rate peg is associated with price level indeterminacy.

#### 16.17.4. Monetary or fiscal theory of the price level?

Sargent and Wallace (1975) show that the price level becomes determinate under a money supply rule, and the same holds true in the Chari, Christiano, and Kehoe model. Specifically, when the equilibrium nominal interest is strictly positive, it follows that cash-in-advance constraint (16.16.4) holds with equality and thus, the price level is given by $P_t(s^t)=M_{t+1}(s^t)/c_{1t}(s^t)$. Price level determinacy also prevails under the Friedman rule with a zero nominal interest rate, as discussed in footnote 25. Thus, in this economy the government's ability to control the money supply gives it the ability to control the price level.

While the analysis of Sargent and Wallace (1975) is typically viewed as describing a monetary theory of the price level, proponents of the fiscal theory of the price level might reply that it is really fiscal policy as summarized by right side of government budget constraint (16.17.2) that determines the price level. If we ignore period 0, we can confirm that assertion. The argument goes as follows. Instead of thinking in terms of the quantity of money needed to support a price level $P_t(s^t)$, the government proceeds by calculating the implied real value of households' money balances carried over from last period, $M_t(s^{t-1})/P_t(s^t)$, and if that quantity is higher (lower) than the quantity of cash goods that will be transacted in the present period, $c_{1t}(s^t)$, the government sets a lump sum tax (transfer) equal to the difference,

$$\tau_t^h(s^t)=\frac{M_t(s^{t-1})}{P_t(s^t)}-c_{1t}(s^t). \tag{16.17.4}$$

After using cash-in-advance constraint (16.16.4) at equality to eliminate the last term in expression (16.17.4), this is just government budget constraint (16.17.2). Hence, for the same reason that a money supply rule achieved price level determinacy so would the prescribed lump sum tax associated with the required fiscal policy.

So far, so good for the fiscal theory of the price level. But in the present economy, the fiscal theory runs into trouble for period 0. Since we have assumed that there are no outstanding money balances at the beginning of period 0, the fiscal policy according to expression (16.17.4) becomes

$$\tau_0^h(s^0)=-c_{10}(s^0). \tag{16.17.5}$$

That is, since the government supplies all money balances in period 0, the fiscal policy prescribes a lump sum transfer (negative tax) equal to the quantity of cash goods that will be transacted in period 0. But what will the equilibrium price level be? Because expression (16.17.5) lacks the first term on the right side of expression (16.17.4) in all subsequent periods, there is effectively no anchor for the price level in period 0. We conclude that, in contrast to an admissible exogenous process for the nominal money supply, an admissible exogenous process for real lump sum taxes and transfers is associated with price level indeterminacy because any positive number $P_0(s^0)$ can serve as the equilibrium price level in period 0.[26]

> **[Note 26]**　A monetary model with a cash-in-advance constraint like (16.16.4), is well suited to deliver a conclusion that control of the money supply can lead to price level determinacy. Because by assumption, money must be used in exchanges and therefore, cash-in-advance constraint (16.16.4) takes on the appearance of a quantity-theory-of-money equation. But this support for a particular currency's value vanishes if there are substitutes that can provide the same transaction services, like a foreign country's currency, or if money is valued because of dynamic inefficiency in an overlapping generations model, as analyzed in chapter 9. When revisiting the fiscal theory of the price level in sections 27.3 and 27.4, we will return to these issues in the context of a two-country (two-currency) overlapping generations model.

A reader might regard this way of disarming a fiscal theory of the price level as a knife-edged result because any positive initial money balances, $M_0(s^{-1})>0$, would render the price level determinate. Perhaps, but this special example motivates us to return to the fiscal theory of the price level in chapter 27, and section 27.4.3 in particular, where we discuss Bassetto's (2002) reformulation of that theory. In criticizing the valuation-equation view of the government budget constraint in section 16.17.1, Bassetto argues that the fiscal theory of the price level should be cast as a game where government strategies are specified for arbitrary outcomes, not just equilibrium outcomes. Such a complete specification of a policy scheme is crucial for determining whether the scheme implements a unique equilibrium, or whether instead it leaves room for multiple equilibria indexed by systems of private sector expectations.

### 16.18. Zero tax on human capital

Returning to a nonmonetary, nonstochastic growth model, Jones, Manuelli, and Rossi (1997) show that the optimality of a limiting zero tax also applies to labor income in a model with human capital, $h_t$, so long as the technology for accumulating human capital displays constant returns to scale in the stock of human capital and goods used (not including raw labor).

We postulate the following human capital technology,

$$h_{t+1}=(1-\delta_h)h_t+H(x_{ht},h_t,n_{ht}), \tag{16.18.1}$$

where $\delta_h\in(0,1)$ is the rate at which human capital depreciates. The function $H$ describes how new human capital is created with the input of a market good $x_{ht}$, the stock of human capital $h_t$, and raw labor $n_{ht}$. Human capital is in turn used to produce “efficiency units” of labor $e_t$,

$$e_t=M(x_{mt},h_t,n_{mt}), \tag{16.18.2}$$

where $x_{mt}$ and $n_{mt}$ are the market good and raw labor used in the process. We assume that both $H$ and $M$ are homogeneous of degree one in market goods $(x_{jt},j=h,m)$ and human capital $(h_t)$, and twice continuously differentiable with strictly decreasing (but everywhere positive) marginal products of all factors.

The number of efficiency units of labor $e_t$ replaces our earlier argument for labor in the production function, $F(k_t,e_t)$. The household's preferences are still described by expression (16.2.1), with leisure $\ell_t=1-n_{ht}-n_{mt}$. The economy's aggregate resource constraint is

$$\begin{aligned}c_t+g_t+k_{t+1}+x_{mt}+x_{ht} &= F\big[k_t,M(x_{mt},h_t,n_{mt})\big]+(1-\delta)k_t. \tag{16.18.3}\end{aligned}$$

The household's present-value budget constraint is

$$\begin{aligned}\sum_{t=0}^{\infty}q_t^0(1+\tau_t^c)c_t &= \sum_{t=0}^{\infty}q_t^0\big[(1-\tau_t^n)w_te_t-(1+\tau_t^m)x_{mt}-x_{ht}\big]\\&\quad+\big[(1-\tau_0^k)r_0+1-\delta\big]k_0+b_0, \tag{16.18.4}\end{aligned}$$

where we have added $\tau_t^c$ and $\tau_t^m$ to the set of tax instruments, to enhance the government's ability to control various margins. Substitute equation (16.18.2) into equation (16.18.4), and let $\lambda$ be the Lagrange multiplier on this budget constraint, while $\alpha_t$ denotes the Lagrange multiplier on equation (16.18.1). The household's first-order conditions are then

$$c_t:\ \beta^t u_c(t)-\lambda q_t^0(1+\tau_t^c)=0, \tag{16.18.5a}$$

$$n_{mt}:\ -\beta^t u_\ell(t)+\lambda q_t^0(1-\tau_t^n)w_tM_n(t)=0, \tag{16.18.5b}$$

$$n_{ht}:\ -\beta^t u_\ell(t)+\alpha_tH_n(t)=0, \tag{16.18.5c}$$

$$x_{mt}:\ \lambda q_t^0\big[(1-\tau_t^n)w_tM_x(t)-(1+\tau_t^m)\big]=0, \tag{16.18.5d}$$

$$x_{ht}:\ -\lambda q_t^0+\alpha_tH_x(t)=0, \tag{16.18.5e}$$

$$h_{t+1}:\ -\alpha_t+\lambda q_{t+1}^0(1-\tau_{t+1}^n)w_{t+1}M_h(t+1)+\alpha_{t+1}[1-\delta_h+H_h(t+1)]=0. \tag{16.18.5f}$$

Substituting equation (16.18.5e) into equation (16.18.5f) yields

$$\frac{q_t^0}{H_x(t)}=q_{t+1}^0\left[\frac{1-\delta_h+H_h(t+1)}{H_x(t+1)}+(1-\tau_{t+1}^n)w_{t+1}M_h(t+1)\right]. \tag{16.18.6}$$

We now use the household's first-order conditions to simplify the sum on the right side of the present-value constraint (16.18.4). First, note that homogeneity of $H$ implies that equation (16.18.1) can be written as

$$h_{t+1}=(1-\delta_h)h_t+H_x(t)x_{ht}+H_h(t)h_t.$$

Solve for $x_{ht}$ with this expression, use $M$ from equation (16.18.2) for $e_t$, and substitute into the sum on the right side of equation (16.18.4), which then becomes

$$\sum_{t=0}^{\infty}q_t^0\left\{(1-\tau_t^n)w_tM_x(t)x_{mt}+(1-\tau_t^n)w_tM_h(t)h_t-(1+\tau_t^m)x_{mt}-\frac{h_{t+1}-[1-\delta_h+H_h(t)]h_t}{H_x(t)}\right\}.$$

Here we have also invoked the homogeneity of $M$. First-order condition (16.18.5d) implies that the term multiplying $x_{mt}$ is zero, $[(1-\tau_t^n)w_tM_x(t)-(1+\tau_t^m)]=0$. After rearranging, we are left with

$$\begin{aligned}&\left[\frac{1-\delta_h+H_h(0)}{H_x(0)}+(1-\tau_0^n)w_0M_h(0)\right]h_0-\sum_{t=1}^{\infty}h_t\left\{\frac{q_{t-1}^0}{H_x(t-1)}\right.\\&\quad\left.-q_t^0\left[\frac{1-\delta_h+H_h(t)}{H_x(t)}+(1-\tau_t^n)w_tM_h(t)\right]\right\}. \tag{16.18.7}\end{aligned}$$

However, the term in braces is zero by first-order condition (16.18.6), so the sum on the right side of equation (16.18.4) simplifies to the very first term in this expression.

Following our standard scheme of constructing the Ramsey plan, a few more manipulations of the household's first-order conditions are needed to solve for prices and taxes in terms of the allocation. We first assume that $\tau_0^c=\tau_0^k=\tau_0^n=\tau_0^m=0$. If the numeraire is $q_0^0=1$, then condition (16.18.5a) implies

$$q_t^0=\beta^t\frac{u_c(t)}{u_c(0)}\frac{1}{1+\tau_t^c}. \tag{16.18.8a}$$

From equations (16.18.5b) and (16.18.8a) and $w_t=F_e(t)$, we obtain

$$(1+\tau_t^c)\frac{u_\ell(t)}{u_c(t)}=(1-\tau_t^n)F_e(t)M_n(t), \tag{16.18.8b}$$

and, by equations (16.18.5c), (16.18.5e), and (16.18.8a),

$$(1+\tau_t^c)\frac{u_\ell(t)}{u_c(t)}=\frac{H_n(t)}{H_x(t)}, \tag{16.18.8c}$$

and equation (16.18.5d) with $w_t=F_e(t)$ yields

$$1+\tau_t^m=(1-\tau_t^n)F_e(t)M_x(t). \tag{16.18.8d}$$

For a given allocation, expressions (16.18.8) allow us to recover prices and taxes in a recursive fashion: (16.18.8c) defines $\tau_t^c$ and (16.18.8a) can be used to compute $q_t^0$, (16.18.8b) sets $\tau_t^n$, and (16.18.8d) pins down $\tau_t^m$.

Only one task remains to complete our strategy of determining prices and taxes that achieve any allocation. The additional condition (16.18.6) characterizes the household's intertemporal choice of human capital, which imposes still another constraint on the price $q_t^0$ and the tax $\tau_t^n$. Our determination of $\tau_t^n$ in equation (16.18.8b) can be thought of as manipulating the margin that the household faces in its static choice of supplying effective labor $e_t$, but the tax rate also affects the household's dynamic choice of human capital $h_t$. Thus, in the Ramsey problem, we will have to impose the extra constraint that the allocation is consistent with the same $\tau_t^n$ entering both equations (16.18.8b) and (16.18.6). To find an expression for this extra constraint, solve for $(1-\tau_t^n)$ from equation (16.18.8b) and a lagged version of equation (16.18.6), which are then set equal to each other. We eliminate the price $q_t^0$ by using equations (16.18.8a) and (16.18.8c), and the final constraint becomes

$$u_\ell(t-1)H_n(t)=\beta u_\ell(t)H_n(t-1)\cdot\left[1-\delta_h+H_h(t)+H_n(t)\frac{M_h(t)}{M_n(t)}\right]. \tag{16.18.9}$$

Proceeding to step 2 in constructing the Ramsey plan, we use condition (16.18.8a) to eliminate $q_t^0(1+\tau_t^c)$ in the household's budget constraint (16.18.4). After also invoking the simplified expression (16.18.7) for the sum on the right side of (16.18.4), the implementability condition can be written as

$$\sum_{t=0}^{\infty}\beta^t u_c(t)c_t-\tilde A=0, \tag{16.18.10}$$

where $\tilde A$ is given by

$$\begin{aligned}\tilde A &= \tilde A(c_0,n_{m0},n_{h0},x_{m0},x_{h0})\\&=u_c(0)\left\{\left[\frac{1-\delta_h+H_h(0)}{H_x(0)}+F_e(0)M_h(0)\right]h_0+[F_k(0)+1-\delta_k]k_0+b_0\right\}.\end{aligned}$$

In step 3, we define

$$V(c_t,n_{mt},n_{ht},\Phi)=u(c_t,1-n_{mt}-n_{ht})+\Phi u_c(t)c_t, \tag{16.18.11}$$

and formulate a Lagrangian,

$$\begin{aligned}J=\sum_{t=0}^{\infty}\beta^t\Big\{&V(c_t,n_{mt},n_{ht},\Phi)+\theta_t\Big[F[k_t,M(x_{mt},h_t,n_{mt})]+(1-\delta)k_t\\&\quad-c_t-g_t-k_{t+1}-x_{mt}-x_{ht}\Big]\\&+\nu_t[(1-\delta_h)h_t+H(x_{ht},h_t,n_{ht})-h_{t+1}]\Big\}-\Phi\tilde A. \tag{16.18.12}\end{aligned}$$

This formulation would correspond to the Ramsey problem if it were not for the missing constraint (16.18.9). Following Jones, Manuelli, and Rossi (1997), we will solve for the first-order conditions associated with equation (16.18.12), and when it is evaluated at a steady state, we can verify that constraint (16.18.9) is satisfied even though it has not been imposed. Thus, if both the problem in expression (16.18.12) and the proper Ramsey problem with constraint (16.18.9) converge to a unique steady state, they will converge to the same steady state.

The first-order conditions for equation (16.18.12) evaluated at the steady state are

$$c:\ V_c=\theta \tag{16.18.13a}$$

$$n_m:\ V_{n_m}=-\theta F_eM_n \tag{16.18.13b}$$

$$n_h:\ V_{n_h}=-\nu H_n \tag{16.18.13c}$$

$$x_m:\ 1=F_eM_x \tag{16.18.13d}$$

$$x_h:\ \theta=\nu H_x \tag{16.18.13e}$$

$$h:\ 1=\beta\left(1-\delta_h+H_h+\frac{\theta}{\nu}F_eM_h\right) \tag{16.18.13f}$$

$$k:\ 1=\beta(1-\delta_k+F_k). \tag{16.18.13g}$$

Note that $V_{n_m}=V_{n_h}$, so by conditions (16.18.13b) and (16.18.13c),

$$\frac{\theta}{\nu}=\frac{H_n}{F_eM_n}, \tag{16.18.14}$$

which we substitute into equation (16.18.13g),

$$1=\beta\left(1-\delta_h+H_h+H_n\frac{M_h}{M_n}\right). \tag{16.18.15}$$

Condition (16.18.15) coincides with constraint (16.18.9), evaluated in a steady state. In other words, we have confirmed that the problem (16.18.12) and the proper Ramsey problem with constraint (16.18.9) share the same steady state, under the maintained assumption that both problems converge to a unique steady state.

What is the optimal $\tau^n$? The substitution of equation (16.18.13e) into equation (16.18.14) yields

$$H_x=\frac{H_n}{F_eM_n}. \tag{16.18.16}$$

The household's first-order conditions (16.18.8b) and (16.18.8c) imply in a steady state that

$$(1-\tau^n)H_x=\frac{H_n}{F_eM_n}. \tag{16.18.17}$$

It follows immediately from equations (16.18.16) and (16.18.17) that $\tau^n=0$. Given $\tau^n=0$, conditions (16.18.8d) and (16.18.13d) imply $\tau^m=0$. We conclude that in the present model neither labor nor capital should be taxed in the limit.

### 16.19. Should all taxes be zero?

The optimal steady-state tax policy of the model in the previous section is to set $\tau^k=\tau^n=\tau^m=0$. However, in general, this implies $\tau^c\neq 0$. To see this point, use equation (16.18.8b) and $\tau^n=0$ to get

$$1+\tau^c=\frac{u_c}{u_\ell}F_eM_n. \tag{16.19.1}$$

From equations (16.18.13a) and (16.18.13b)

$$F_eM_n=-\frac{V_{n_m}}{V_c}=\frac{u_\ell+\Phi u_{c\ell}c}{u_c+\Phi(u_c+u_{cc}c)}. \tag{16.19.2}$$

Hence,

$$1+\tau^c=\frac{u_cu_\ell+\Phi u_cu_{c\ell}c}{u_cu_\ell+\Phi(u_cu_\ell+u_{cc}u_\ell c)}. \tag{16.19.3}$$

As discussed earlier, a first-best solution without distortionary taxation has $\Phi=0$, so $\tau^c$ should trivially be set equal to zero. In a second-best solution, $\Phi>0$ and we get $\tau^c=0$ if and only if

$$u_cu_{c\ell}c=u_cu_\ell+u_{cc}u_\ell c, \tag{16.19.4}$$

which is in general not satisfied. However, Jones, Manuelli, and Rossi (1997) point out one interesting class of utility functions that is consistent with equation (16.19.4):

$$u(c,\ell)=\begin{cases}\frac{c^{1-\sigma}}{1-\sigma}v(\ell) & \text{if }\sigma>0,\ \sigma\neq 1\\[4pt]\ln(c)+v(\ell) & \text{if }\sigma=1.\end{cases}$$

If a steady state exists, the optimal solution for these preferences is eventually to set all taxes equal to zero. It follows that the optimal plan involves collecting tax revenues in excess of expenditures in the initial periods. When the government has amassed claims against the private sector so large that the interest earnings suffice to finance $g$, all taxes are set equal to zero. Since the steady-state interest rate is $R=\beta^{-1}$, we can use the government's budget constraint (16.2.5) to find the corresponding value of government indebtedness

$$b=\frac{\beta}{\beta-1}g<0.$$
