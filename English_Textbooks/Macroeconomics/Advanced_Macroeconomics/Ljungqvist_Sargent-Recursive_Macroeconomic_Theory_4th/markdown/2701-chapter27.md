---
title: "Chapter 27 Fiscal-Monetary Theories of Inflation"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1162–1171"
printed_pages: "1123–1132"
transcribed: "2026-12-24"
---

## Chapter 27 Fiscal-Monetary Theories of Inflation

### 27.1. The issues

This chapter introduces some issues in monetary theory that mostly revolve around coordinating monetary and fiscal policies. We start from the observation that complete markets models have no role for inconvertible currency, and therefore assign zero value to it.[1] We describe one way to alter a complete markets economy so that a positive value is assigned to an inconvertible currency: we impose a transaction technology with shopping time and real money balances as inputs.[2] We use the model to illustrate 10 doctrines in monetary economics. Most of these doctrines transcend many of the details of the model. The important thing about the transactions technology is that it makes demand for currency a decreasing function of the rate of return on currency. Our monetary doctrines mainly emerge from manipulating that demand function and the government's intertemporal budget constraint under alternative assumptions about government monetary and fiscal policy.[3]

> **[Note 1]**　In complete markets models, money holdings would only serve as a store of value. The following transversality condition would hold in a nonstochastic economy:
>
> $$\lim_{T\to\infty}\prod_{t=0}^{T-1}R_t^{-1}\frac{m_{T+1}}{p_T}=0.$$
>
> The real return on money, $p_t/p_{t+1}$, would have to equal the return $R_t$ on other assets, which, substituted into the transversality condition, yields
>
> $$\lim_{T\to\infty}\prod_{t=0}^{T-1}\frac{p_{t+1}}{p_t}\frac{m_{T+1}}{p_T}=\lim_{T\to\infty}\frac{m_{T+1}}{p_0}=0.$$
>
> That is, an inconvertible money (i.e., one for which $\lim_{T\to\infty}m_{T+1}>0$) must be valueless, $p_0=\infty$.

> **[Note 2]**　See Bennett McCallum (1983) for an early shopping time specification.

> **[Note 3]**　Many of the doctrines were originally developed in setups differing in details from the one in this chapter.

After describing our 10 doctrines, we use the model to analyze two important issues: the validity of Friedman's rule in the presence of distorting taxation, and its sustainability in the face of a time consistency problem. Here, we use the methods for solving an optimal taxation problem with commitment in chapter 16, and for characterizing a credible government policy in chapter 24.

### 27.2. A shopping time monetary economy

Consider an endowment economy with no uncertainty. A representative household has one unit of time. There is a single good of constant amount $y>0$ each period $t\ge 0$. The good can be divided between private consumption $\{c_t\}_{t=0}^{\infty}$ and government purchases $\{g_t\}_{t=0}^{\infty}$, subject to

$$c_t+g_t=y. \tag{27.2.1}$$

The preferences of the household are ordered by

$$\sum_{t=0}^{\infty}\beta^t u(c_t,\ell_t), \tag{27.2.2}$$

where $\beta\in(0,1)$, $c_t\ge 0$ and $\ell_t\ge 0$ are consumption and leisure at time $t$, respectively, and $u_c,u_\ell>0$, $u_{cc},u_{\ell\ell}<0$, and $u_{c\ell}\ge 0$. With one unit of time per period, the household's time constraint becomes

$$1=\ell_t+s_t. \tag{27.2.3}$$

We use $u_c(t)$ and so on to denote time $t$ values of the indicated objects, evaluated at an allocation to be understood from the context.

To acquire the consumption good, the household allocates time to shopping. The amount of shopping time $s_t$ needed to purchase a particular level of consumption $c_t$ is negatively related to the household's holdings of real money balances $m_{t+1}/p_t$. Specifically, the shopping or transaction technology is

$$s_t=H\left(c_t,\frac{m_{t+1}}{p_t}\right), \tag{27.2.4}$$

where $H,H_c,H_{cc},H_{m/p,m/p}\ge 0$, $H_{m/p},H_{c,m/p}\le 0$. A parametric example of this transaction technology is

$$H\left(c_t,\frac{m_{t+1}}{p_t}\right)=\frac{c_t}{\left(m_{t+1}/p_t\right)^\epsilon}, \tag{27.2.5}$$

where $\epsilon>0$. This corresponds to a transaction cost that would arise in the frameworks of Baumol (1952) and Tobin (1956). When a household spends money holdings for consumption purchases at a constant rate $c_t$ per unit of time, $c_t(m_{t+1}/p_t)^{-1}$ is the number of trips to the bank, and $\epsilon$ is the time cost per trip to the bank.

#### 27.2.1. Household

The household maximizes expression (27.2.2) subject to the transaction technology (27.2.4) and the sequence of budget constraints

$$c_t+\frac{b_{t+1}}{R_t}+\frac{m_{t+1}}{p_t}=y-\tau_t+b_t+\frac{m_t}{p_t}. \tag{27.2.6}$$

Here, $m_{t+1}$ is nominal balances held between times $t$ and $t+1$; $p_t$ is the price level; $b_t$ is the real value of one-period government bond holdings that mature at the beginning of period $t$, denominated in units of time $t$ consumption; $\tau_t$ is a lump-sum tax at $t$; and $R_t$ is the real gross rate of return on one-period bonds held from $t$ to $t+1$. Maximization of expression (27.2.2) is subject to $m_{t+1}\ge 0$ for all $t\ge 0$,[4] no restriction on the sign of $b_{t+1}$ for all $t\ge 0$, and given initial stocks $m_0,b_0$.

> **[Note 4]**　Households cannot issue money.

After consolidating two consecutive budget constraints given by equation (27.2.6), we arrive at

$$c_t+\frac{c_{t+1}}{R_t}+\left(1-\frac{p_t}{p_{t+1}}\frac{1}{R_t}\right)\frac{m_{t+1}}{p_t}+\frac{b_{t+2}}{R_tR_{t+1}}+\frac{m_{t+2}/p_{t+1}}{R_t}=y-\tau_t+\frac{y-\tau_{t+1}}{R_t}+b_t+\frac{m_t}{p_t}. \tag{27.2.7}$$

To ensure a bounded budget set, the expression in parentheses multiplying nonnegative holdings of real balances must be greater than or equal to zero. Thus, we have the arbitrage condition,

$$1-\frac{p_t}{p_{t+1}}\frac{1}{R_t}=1-\frac{R_{mt}}{R_t}=\frac{i_t}{1+i_t}\ge 0, \tag{27.2.8}$$

where $R_{mt}\equiv p_t/p_{t+1}$ is the real gross return on money held from $t$ to $t+1$, that is, the inverse of the inflation rate, and $1+i_t\equiv R_t/R_{mt}$ is the gross nominal interest rate. The real return on money $R_{mt}$ must be less than or equal to the return on bonds $R_t$, because otherwise agents would be able to make arbitrarily large profits by choosing arbitrarily large money holdings financed by issuing bonds. In other words, the net nominal interest rate $i_t$ cannot be negative.

The Lagrangian for the household's optimization problem is

$$\sum_{t=0}^{\infty}\beta^t\bigg\{u(c_t,\ell_t)+\lambda_t\left(y-\tau_t+b_t+\frac{m_t}{p_t}-c_t-\frac{b_{t+1}}{R_t}-\frac{m_{t+1}}{p_t}\right)+\mu_t\left[1-\ell_t-H\left(c_t,\frac{m_{t+1}}{p_t}\right)\right]\bigg\}.$$

At an interior solution, the first-order conditions with respect to $c_t$, $\ell_t$, $b_{t+1}$, and $m_{t+1}$ are

$$u_c(t)-\lambda_t-\mu_t H_c(t)=0, \tag{27.2.9}$$

$$u_\ell(t)-\mu_t=0, \tag{27.2.10}$$

$$-\lambda_t\frac{1}{R_t}+\beta\lambda_{t+1}=0, \tag{27.2.11}$$

$$-\lambda_t\frac{1}{p_t}-\mu_t H_{m/p}(t)\frac{1}{p_t}+\beta\lambda_{t+1}\frac{1}{p_{t+1}}=0. \tag{27.2.12}$$

From equations (27.2.9) and (27.2.10),

$$\lambda_t=u_c(t)-u_\ell(t)H_c(t). \tag{27.2.13}$$

The Lagrange multiplier on the budget constraint is equal to the marginal utility of consumption reduced by the marginal disutility of having to shop for that increment in consumption. By substituting equation (27.2.13) into equation (27.2.11), we obtain an expression for the real interest rate,

$$R_t=\frac{1}{\beta}\frac{u_c(t)-u_\ell(t)H_c(t)}{u_c(t+1)-u_\ell(t+1)H_c(t+1)}. \tag{27.2.14}$$

The combination of equations (27.2.11) and (27.2.12) yields

$$\frac{R_t-R_{mt}}{R_t}\lambda_t=-\mu_t H_{m/p}(t), \tag{27.2.15}$$

which sets the cost equal to the benefit of the marginal unit of real money balances held from $t$ to $t+1$, all expressed in time $t$ utility. The cost of holding money balances instead of bonds is lost interest earnings $(R_t-R_{mt})$ discounted at the rate $R_t$ and expressed in time $t$ utility when multiplied by the shadow price $\lambda_t$. The benefit of an additional unit of real money balances is the savings in shopping time $-H_{m/p}(t)$ evaluated at the shadow price $\mu_t$. By substituting equations (27.2.10) and (27.2.13) into equation (27.2.15), we get

$$\left(1-\frac{R_{mt}}{R_t}\right)\left[\frac{u_c(t)}{u_\ell(t)}-H_c(t)\right]+H_{m/p}(t)=0, \tag{27.2.16}$$

with $u_c(t)$ and $u_\ell(t)$ evaluated at $\ell_t=1-H(c_t,m_{t+1}/p_t)$. Equation (27.2.16) implicitly defines a money demand function

$$\frac{m_{t+1}}{p_t}=F(c_t,R_{mt}/R_t), \tag{27.2.17}$$

which is increasing in both of its arguments, as can be shown by applying the implicit function rule to expression (27.2.16).

#### 27.2.2. Government

The government finances the purchase of the stream $\{g_t\}_{t=0}^{\infty}$ subject to the sequence of budget constraints

$$g_t=\tau_t+\frac{B_{t+1}}{R_t}-B_t+\frac{M_{t+1}-M_t}{p_t}, \tag{27.2.18}$$

where $B_0$ and $M_0$ are given. Here $B_t$ is government indebtedness to the private sector, denominated in time $t$ goods, maturing at the beginning of period $t$, and $M_t$ is the stock of currency that the government has issued as of the beginning of period $t$.

#### 27.2.3. Equilibrium

We use the following definitions:

**DEFINITION:** A *price system* is a pair of positive sequences $\{R_t,p_t\}_{t=0}^{\infty}$.

**DEFINITION:** We take as exogenous sequences $\{g_t,\tau_t\}_{t=0}^{\infty}$. We also take $B_0=b_0$ and $M_0=m_0>0$ as given. An *equilibrium* is a price system, a consumption sequence $\{c_t\}_{t=0}^{\infty}$, a sequence for government indebtedness $\{B_t\}_{t=1}^{\infty}$, and a positive sequence for the money supply $\{M_t\}_{t=1}^{\infty}$ for which the following statements are true: (a) given the price system and taxes, the household's optimum problem is solved with $b_t=B_t$ and $m_t=M_t$; (b) the government's budget constraint is satisfied for all $t\ge 0$; and (c) $c_t+g_t=y$.

#### 27.2.4. "Short run" versus "long run"

We shall study government policies designed to ascribe a definite meaning to a distinction between outcomes in the "short run" (initial date) and the "long run" (stationary equilibrium). We assume

$$\begin{aligned} g_t &= g, \quad \forall t\ge 0;\\ \tau_t &= \tau, \quad \forall t\ge 1;\\ B_t &= B, \quad \forall t\ge 1. \end{aligned} \tag{27.2.19}$$

We permit $\tau_0\ne\tau$ and $B_0\ne B$.

These settings of policy variables are designed to let us study circumstances in which the economy is in a stationary equilibrium for $t\ge 1$, but starts from some other position at $t=0$. We have enough free policy variables to discuss two alternative meanings that the theoretical literature has attached to the phrase "open market operations."

#### 27.2.5. Stationary equilibrium

We seek an equilibrium for which

$$\begin{aligned} p_t/p_{t+1} &= R_m, \quad \forall t\ge 0;\\ R_t &= R, \quad \forall t\ge 0;\\ c_t &= c, \quad \forall t\ge 0;\\ s_t &= s, \quad \forall t\ge 0. \end{aligned} \tag{27.2.20}$$

Substituting equations (27.2.20) into equations (27.2.14) and (27.2.17) yields

$$\begin{aligned} R &= \beta^{-1},\\ \frac{m_{t+1}}{p_t} &= f(R_m), \end{aligned} \tag{27.2.21}$$

where we define $f(R_m)\equiv F(c,R_m/R)$ and we have suppressed the constants $c$ and $R$ in the money demand function $f(R_m)$ in a stationary equilibrium. Notice that $f'(R_m)\ge 0$, an inequality that plays an important role below.

Substituting equations (27.2.19), (27.2.20), and (27.2.21) into the government budget constraint (27.2.18), using the equilibrium condition $M_t=m_t$, and rearranging gives

$$g-\tau+B(R-1)/R=f(R_m)(1-R_m), \quad \forall t\ge 1. \tag{27.2.22}$$

Given the policy variables $(g,\tau,B)$, equation (27.2.22) determines the stationary rate of return on currency $R_m$. In (27.2.22), $g-\tau$ is the net of interest deficit, sometimes called the operational deficit; $g-\tau+B(R-1)/R$ is the gross of interest government deficit; and $f(R_m)(1-R_m)$ is the rate of seigniorage revenues from printing currency.[5] The inflation tax rate is $(1-R_m)$ and the quantity of real balances $f(R_m)$ is the base of the inflation tax.

> **[Note 5]**　The stationary value of seigniorage per period is given by
>
> $$\frac{M_{t+1}-M_t}{p_t}=\frac{M_{t+1}}{p_t}-\frac{M_t}{p_{t-1}}\frac{p_{t-1}}{p_t}=f(R_m)(1-R_m).$$

#### 27.2.6. Initial date (time 0)

Because $M_1/p_0=f(R_m)$, the government budget constraint at $t=0$ can be written

$$M_0/p_0=f(R_m)-(g+B_0-\tau_0)+B/R. \tag{27.2.23}$$

#### 27.2.7. Equilibrium determination

Given the policy parameters $(g,\tau,\tau_0,B)$, the initial stocks $B_0$ and $M_0$, and the equilibrium gross real interest rate $R=\beta^{-1}$, equations (27.2.22) and (27.2.23) determine $(R_m,p_0)$. The two equations are recursive: equation (27.2.22) determines $R_m$, then equation (27.2.23) determines $p_0$.

![Figure 27.2.1](../images/chapter27/fig27-2-1-seigniorage-intersection.png)

*Figure 27.2.1: The stationary rate of return on currency, $R_m$, is determined by the intersection between the stationary gross of interest deficit $g-\tau+B(R-1)/R$ and the stationary seigniorage $f(R_m)(1-R_m)$.*

![Figure 27.2.2](../images/chapter27/fig27-2-2-initial-money-real-value.png)

*Figure 27.2.2: Given $R_m$, the real value of initial money balances $M_0/p_0$ is determined by $f(R_m)-(g+B_0-\tau_0)+B/R$. Thus, the price level $p_0$ is determined because $M_0$ is given.*

It is useful to illustrate the determination of an equilibrium with a parametric example. Let the utility function and the transaction technology be given by

$$u(c_t,l_t)=\frac{c_t^{1-\delta}}{1-\delta}+\frac{l_t^{1-\alpha}}{1-\alpha},$$

$$H(c_t,m_{t+1}/p_t)=\frac{c_t}{1+m_{t+1}/p_t},$$

where the latter is a modified version of equation (27.2.5), so that transactions can be carried out even in the absence of money.

For parameter values $(\beta,\delta,\alpha,c)=(0.96,0.7,0.5,0.4)$, Figure 27.2.1 displays the stationary gross of interest deficit $g-\tau+B(R-1)/R$ and the stationary seigniorage $f(R_m)(1-R_m)$;[6] Figure 27.2.2 shows $f(R_m)-(g+B_0-\tau_0)+B/R$. Stationary equilibrium is determined as follows: name constant values $\{g,\tau,B\}$ which imply a stationary gross of interest deficit $g-\tau+B(R-1)/R$, then read an associated stationary value $R_m$ from Figure 27.2.1 that satisfies equation (27.2.22); for this value of $R_m$, find the value of $f(R_m)-(g+B_0-\tau_0)+B/R$ in Figure 27.2.2 which is equal to $M_0/p_0$ by equation (27.2.23). Thus, the initial price level $p_0$ is determined because $M_0$ is given in period 0.

> **[Note 6]**　For our parameterization in Figure 27.2.1, households choose to hold zero money balances for $R_m<0.15$, so at these rates there is no seigniorage collected. Seigniorage turns negative for $R_m>1$ because the government is then continuously withdrawing money from circulation to raise the real return on money above 1.
