---
title: "Chapter 14 Asset Pricing Empirics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "588-613"
printed_pages: "549-574"
transcribed: "2026-12-24"
---

## Chapter 14 Asset Pricing Empirics

### 14.1. Introduction

In chapter 13, we repeatedly encountered a random variable that in this chapter we shall call a stochastic discount factor $m_{t+1}$, namely

$$m_{t+1}=\beta\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}, \tag{14.1.1}$$

where $\beta$ is a discount factor, $\gamma$ is a coefficient of relative risk aversion, and $C_t$ is the consumption of a representative consumer. The random process $\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}$ contributes the stochastic part of the stochastic discount factor. The asset pricing theories in chapter 13 assert that for any asset $j$ traded by a representative consumer, its one period gross return $R_{j,t+1}$ must satisfy

$$E_t(m_{t+1}R_{j,t+1})=1. \tag{14.1.2}$$

Empirically, for the stochastic discount factor (14.1.1), restriction (14.1.2) fails to work well when applied to data on returns of stocks and risk-free bonds. Mehra and Prescott (1985) called this failure the “equity premium puzzle.” As we explain in this chapter, a substantial part of the problem is that with aggregate U.S. data for $C_t$ and “reasonable” values for $\gamma$, $\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}$ is insufficiently volatile. This chapter first describes what is commonly meant by “reasonable” values for $\gamma$. Then we describe the equity premium puzzle, other affiliated asset pricing puzzles, and some approaches to explaining them. Our major theme is how to modify the standard CRRA stochastic discount factor (14.1.1) in ways that can make (14.1.2) fit key features of the returns data better. We shall study some theories that increase the volatility of the stochastic discount factor by multiplying $\beta\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}$ with a volatile random variable that reflects either aspects of the preferences of a representative consumer or heterogeneity in the distribution of consumption within a collection of consumers. We conclude this chapter in section 14.11 by describing a widely used way of explaining expected rate of return discrepancies by cutting a Gordian knot by using a good fitting and conveniently parameterized stochastic discount factor that is divorced from consumer preferences.

### 14.2. Interpretation of risk-aversion parameter

To understand why the large measured equity premium is a puzzle, it is important to interpret $\gamma$ in (14.1.1), a parameter that measures attitudes about gambles over events governed by a known probability distribution. Economists’ prejudice that reasonable values of the coefficient of relative risk aversion must be below 3 comes from experiments that confront people with gambles drawn from well understood probability distributions.

The asset-pricing literature often uses the constant relative risk-aversion utility function

$$u(C)=\frac{C^{1-\gamma}}{1-\gamma}.$$

Note that

$$\gamma=\frac{-Cu''(C)}{u'(C)},$$

which is the individual’s coefficient of relative risk aversion. We want to interpret the parameter $\gamma$ in terms of a preference for avoiding risk. Following Pratt (1964), consider offering two alternatives to a consumer who starts off with risk-free consumption level $C$: he can receive $C-\Delta_C$ with certainty or a lottery paying $C-y$ with probability $.5$ and $C+y$ with probability $.5$. For given $y$ and $C$, we seek a $\Delta_C=\Delta_C(y,C)$ that leaves the consumer indifferent between these two choices. That is, we want a function $\Delta_C(y,C)$ that solves

$$u[C-\Delta_C(y,C)]=.5u(C+y)+.5u(C-y). \tag{14.2.1}$$

For given values of $C,y$, we can solve the nonlinear equation (14.2.1) for $\Delta_C$. Alternatively, for small values of $y$, we can appeal to Pratt’s local argument. A Taylor series expansion of $u(C-\Delta_C)$ around the point $C$ gives[1]

$$u(C-\Delta_C)=u(C)-\Delta_C u'(C)+O\left(\Delta_C^2\right). \tag{14.2.2}$$

> **[Note 1]**　Here $O(\cdot)$ means terms of order at most $(\cdot)$, while $o(\cdot)$ means terms of smaller order than $(\cdot)$.

Taking a Taylor series expansion of $u(C+\tilde y)$ around the point $C$ gives

$$u(C+\tilde y)=u(C)+\tilde y u'(C)+\frac{1}{2}\tilde y^2u''(C)+O\left(\tilde y^3\right), \tag{14.2.3}$$

where $\tilde y$ is the random variable that takes value $y$ with probability $.5$ and $-y$ with probability $.5$. Taking expectations on both sides gives

$$Eu(C+\tilde y)=u(C)+\frac{1}{2}y^2u''(C)+o\left(y^2\right). \tag{14.2.4}$$

Equating formulas (14.2.2) and (14.2.4) and ignoring the higher-order terms gives

$$\Delta_C(y,C)\approx\frac{1}{2}y^2\left[\frac{-u''(C)}{u'(C)}\right].$$

For the constant relative risk-aversion utility function, we have

$$\Delta_C(y,C)\approx\frac{1}{2}y^2\frac{\gamma}{C}.$$

This can be expressed as

$$\Delta_C/y\approx\frac{1}{2}\gamma(y/C). \tag{14.2.5}$$

The left side is the percentage premium that the consumer is willing to pay to avoid a fair bet of size $y$; the right side is one-half $\gamma$ times the ratio of the size of the bet $y$ to his initial consumption level $C$.

Following Cochrane (1997), think of confronting someone with initial consumption of $\$50{,}000$ per year with a 50–50 chance of winning or losing $y$ dollars. How much would the person be willing to pay to avoid that risk? For $C=50{,}000$, we calculated $\Delta_C$ from equation (14.2.1) for values of $y=10,100,1000,5000$ (see Table 14.2.1). A common reaction to these premia is that for values of $\gamma$ even as high as 5, they are too big. This is one important source of macroeconomists’ prejudice that $\gamma$ should not be much higher than 2 or 3. Please see the quotation from Robert E. Lucas, Jr., that appears later in this chapter.

| $\gamma \backslash y$ | 10 | 100 | 1,000 | 5,000 |
|---|---|---|---|---|
| 2 | .02 | .2 | 20 | 500 |
| 5 | .05 | 5 | 50 | 1,217 |
| 10 | .1 | 1 | 100 | 2,212 |

*Table 14.2.1: Risk premium $\Delta_C(y,C)$ for various values of $y$ and $\gamma$ when $C=50{,}000$.*

### 14.3. The equity premium puzzle

Table 14.3.1 depicts empirical first and second moments of yields on relatively riskless bonds and risky equity in the U.S. data over the 90-year period 1889–1978. The average real yield on the Standard & Poor’s 500 index was 7 percent, while the average yield on short-term debt was only 1 percent. The equity premium puzzle is that with aggregate consumption data, it takes an extraordinarily large value of the coefficient of relative risk aversion to generate such a large gap between the returns on equities and risk-free securities.[2]

| | Mean | $1+r^s_{t+1}$ | $1+r^b_{t+1}$ | $C_{t+1}/C_t$ |
|---|---|---|---|---|
| $1+r^s_{t+1}$ | 1.070 | 0.0274 | 0.00104 | 0.00219 |
| $1+r^b_{t+1}$ | 1.010 | | 0.00308 | $-0.000193$ |
| $C_{t+1}/C_t$ | 1.018 | | | 0.00127 |

*Table 14.3.1: Summary statistics for U.S. annual data, 1889–1978. The quantity $1+r^s_{t+1}$ is the real return to stocks, $1+r^b_{t+1}$ is the real return to relatively riskless bonds, and $C_{t+1}/C_t$ is the growth rate of per capita real consumption of nondurables and services. Source: Kocherlakota (1996a, Table 1), who uses the same data as Mehra and Prescott (1985).*

> **[Note 2]**　For insightful reviews and lists of possible resolutions of the equity premium puzzle, see Aiyagari (1993), Kocherlakota (1996a), and Cochrane (1997).

We choose to proceed in the fashion of Hansen and Singleton (1983) and to illuminate the equity premium puzzle by studying unconditional averages of Euler equations under the assumptions that returns are log normal. Let the real rates of return on stocks and bonds between periods $t$ and $t+1$ be denoted $1+r^s_{t+1}$ and $1+r^b_{t+1}$, respectively. In our Lucas tree model, these numbers would be given by $1+r^s_{t+1}=(y_{t+1}+p_{t+1})/p_t$ and $1+r^b_{t+1}=R_{1t}$. Concerning the real rate of return on bonds, we now use time subscript $t+1$ to allow for uncertainty at time $t$ about its realization. Since the numbers in Table 14.3.1 are computed on the basis of nominal bonds, real bond yields are subject to inflation uncertainty. To allow that and to switch notation, we rewrite Euler equations (13.2.4) and (13.2.5) as

$$1=\beta E_t\left[(1+r^i_{t+1})\frac{u'(C_{t+1})}{u'(C_t)}\right],\quad \text{for }i=s,b. \tag{14.3.1}$$

We posit these stochastic processes for consumption and rates of return:

$$\frac{C_{t+1}}{C_t}=\bar c_\triangle\exp\left\{\varepsilon_{c,t+1}-\sigma_c^2/2\right\}, \tag{14.3.2}$$

$$1+r^i_{t+1}=(1+\bar r^i)\exp\left\{\varepsilon_{i,t+1}-\sigma_i^2/2\right\},\quad \text{for }i=s,b, \tag{14.3.3}$$

where exp is the exponential function and $\{\varepsilon_{c,t+1},\varepsilon_{s,t+1},\varepsilon_{b,t+1}\}$ are jointly normally distributed with zero means, variances $\{\sigma_c^2,\sigma_s^2,\sigma_b^2\}$, and possibly nonzero covariances. Thus, the logarithm of consumption growth and the logarithms of rates of return are jointly normally distributed. When the logarithm of a random variable $\eta$ is normally distributed with some mean $\mu$ and variance $\sigma^2$, the mean of $\eta$ is $\exp(\mu+\sigma^2/2)$. Thus, the mean of consumption growth and the means of real yields on stocks and bonds are here equal to $\bar c_\triangle$, $1+\bar r^s$, and $1+\bar r^b$, respectively.

Assume the utility function $u(C_t)=(C_t^{1-\gamma}-1)/(1-\gamma)$. After substituting this utility function and the stochastic processes (14.3.2) and (14.3.3) into equation (14.3.1), we take unconditional expectations of equation (14.3.1). By the law of iterated expectations, we obtain

$$\begin{aligned}1&=\beta E\left[(1+r^i_{t+1})\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}\right],\\ &=\beta(1+\bar r^i)\bar c_\triangle^{-\gamma}E\left\{\exp\left[\varepsilon_{i,t+1}-\sigma_i^2/2-\gamma\left(\varepsilon_{c,t+1}-\sigma_c^2/2\right)\right]\right\}\\ &=\beta(1+\bar r^i)\bar c_\triangle^{-\gamma}\exp\left[(1+\gamma)\gamma\sigma_c^2/2-\gamma\operatorname{cov}(\varepsilon_i,\varepsilon_c)\right],\\ &\quad \text{for }i=s,b,\end{aligned} \tag{14.3.4}$$

where the second equality follows from the expression in braces being log normally distributed. Taking logarithms of equation (14.3.4) yields

$$\log(1+\bar r^i)=-\log(\beta)+\gamma\log(\bar c_\triangle)-(1+\gamma)\gamma\sigma_c^2/2+\gamma\operatorname{cov}(\varepsilon_i,\varepsilon_c),\quad \text{for }i=s,b. \tag{14.3.5}$$

It is informative to interpret equation (14.3.5) for the risk-free interest rate in Bohn’s model of section 13.10.2 under the auxiliary assumption of log normally distributed dividend growth, so that equilibrium consumption growth is given by equation (14.3.2). Since interest rates are time invariant, we have $\operatorname{cov}(\varepsilon_b,\varepsilon_c)=0$. In the case of risk neutral agents ($\gamma=0$), equation (14.3.5) has the familiar implication that the interest rate is equal to the inverse of the subjective discount factor $\beta$, regardless of any uncertainty. In the case of deterministic growth ($\sigma_c^2=0$), the second term of equation (14.3.5) says that the safe interest rate is positively related to the coefficient of relative risk aversion $\gamma$, as we also found in the example of Figure 13.10.1. Likewise, the downward pressure on the interest rate due to uncertainty in Figure 13.10.1 shows up as the third term of equation (14.3.5).[3] This downward pressure as $\sigma_c^2$ grows reflects the workings of a precautionary savings motive of the type to be discussed in chapter 17. At a given $\gamma$, a higher $\sigma_c^2$ induces people to want to save more. The risk-free rate must decline to prevent them from doing so.

> **[Note 3]**　Since the term involves the square of $\gamma$, the safe interest rate must eventually be a decreasing function of the coefficient of relative risk aversion when $\sigma_c^2>0$, but only at very high and therefore uninteresting values for the coefficient of relative risk aversion.

We now turn to the equity premium by taking the difference between the expressions for the rates of return on stocks and bonds, as given by equation (14.3.5),

$$\log(1+\bar r^s)-\log(1+\bar r^b)=\gamma\left[\operatorname{cov}(\varepsilon_s,\varepsilon_c)-\operatorname{cov}(\varepsilon_b,\varepsilon_c)\right]. \tag{14.3.6}$$

Using the approximation $\log(1+r)\approx r$, and noting that the covariance between consumption growth and real yields on bonds in Table 14.3.1 is virtually zero, we can write the theory’s interpretation of the historical equity premium as

$$\bar r^s-\bar r^b\approx\gamma\operatorname{cov}(\varepsilon_s,\varepsilon_c). \tag{14.3.7}$$

After approximating $\operatorname{cov}(\varepsilon_s,\varepsilon_c)$ with the covariance between consumption growth and real yields on stocks in Table 14.3.1, equation (14.3.7) states that an equity premium of 6 percent would require a $\gamma$ of 27. Kocherlakota (1996a, p. 52) summarized the prevailing view that “a vast majority of economists believe that values [of $\gamma$] above ten (or, for that matter, above five) imply highly implausible behavior on the part of individuals.”[4] This constitutes the equity premium puzzle. Mehra and Prescott (1985) and Weil (1989) point out that an additional puzzle relates to the low observed historical mean of the riskless rate of return. We describe this *risk-free rate puzzle* in section 14.6.[5]

> **[Note 4]**　The assertion that high values of $\gamma$ are unreasonable is is based on calculations along the lines of Pratt’s described in the preceding section.

> **[Note 5]**　For $\beta<0.99$, equation (14.3.5) for bonds with data from Table 14.3.1 produces a coefficient of relative risk aversion of at least 27. If we use the lower variance of the growth rate of U.S. consumption in post–World War II data, the implied $\gamma$ exceeds 200, as noted by Aiyagari (1993).

Expression (14.3.7) indicates how excess returns compensate for risk. Assets that give low returns in bad consumption states (i.e., assets for which $\operatorname{cov}(\varepsilon_s,\varepsilon_c)>0$) are not useful for hedging consumption risk. Therefore, such assets have low prices, meaning that they are associated with high excess returns.

### 14.4. Market price of risk

Gallant, Hansen, and Tauchen (1990) and Hansen and Jagannathan (1991) interpret the equity premium puzzle in terms of the high “market price of risk” implied by time series data on asset returns. The market price of risk is defined in terms of asset prices and their one-period payoffs. Let $q_t$ be the time $t$ price of an asset bearing a one-period payoff $p_{t+1}$. A household with time separable preferences $E_0\sum_{t=0}^\infty\beta^tu(C_t)$ has an Euler equation for holdings of this asset that can be represented as

$$q_t=E_t(m_{t+1}p_{t+1}) \tag{14.4.1}$$

where $m_{t+1}=\frac{\beta u'(C_{t+1})}{u'(C_t)}$ serves as a stochastic discount factor for discounting the stochastic payoff $p_{t+1}$. Using the definition of a conditional covariance, equation (14.4.1) can be written

$$q_t=E_tm_{t+1}E_tp_{t+1}+\operatorname{cov}_t(m_{t+1},p_{t+1}).$$

Applying the Cauchy-Schwarz inequality[6] to the covariance term in the preceding equation gives

$$\frac{q_t}{E_tm_{t+1}}\ge E_tp_{t+1}-\left(\frac{\sigma_t(m_{t+1})}{E_tm_{t+1}}\right)\sigma_t(p_{t+1}), \tag{14.4.2}$$

where $\sigma_t$ denotes a conditional standard deviation. As an example of (14.4.2), let the payoff $p_{t+1}$ be a *return* $R_{t+1}$ on an asset, so that $q_t=1$. In this case, (14.4.2) implies

$$E_tR_{t+1}\le R_{f,t+1}+\left(\frac{\sigma_t(m_{t+1})}{E_tm_{t+1}}\right)\sigma_t(R_{t+1}), \tag{14.4.3}$$

where $R^{-1}_{f,t+1}=E_tm_{t+1}$ is the reciprocal of the risk-free interest rate. Inequality (14.4.3) says that the return on any security is bounded by the sum of the risk-free rate $R_{f,t+1}$ and the market price of risk times the conditional standard deviation of the return. The market price of risk is the increase in the expected rate of return needed to compensate an investor for bearing a unit increase in the standard deviation of returns along the efficient frontier.[7]

> **[Note 6]**　The Cauchy-Schwarz inequality is $\frac{|\operatorname{cov}_t(m_{t+1},p_{t+1})|}{\sigma_t(m_{t+1})\sigma_t(p_{t+1})}\le 1$. To get equation (14.4.2) from the preceding equation, we use the $\operatorname{cov}_t(m_{t+1},p_{t+1})\ge-\sigma_t(p_{t+1})\sigma_t(m_{t+1})$ branch of the Cauchy-Schwarz inequality.

> **[Note 7]**　An asset’s Sharpe ratio is defined as $\frac{E_tR_{t+1}-R_{f,t+1}}{\sigma_t(R_{t+1})}$, i.e., its excess return relative to its standard deviation. A Sharpe ratio measures the excess return relative to the standard deviation. The market price of risk is the maximal Sharpe ratio. Assets (or portfolios of assets) whose returns attain the bound are said to be on the efficient mean-standard deviation frontier.

Gallant, Hansen, and Tauchen (1990) and Hansen and Jagannathan (1991) used asset prices and returns alone to estimate the market price of risk, without imposing the link to consumption data implied by a particular specification of a stochastic discount factor. Their version of the equity premium puzzle is that the market price of risk implied by the asset market data alone is much higher than can be reconciled with the aggregate consumption data, say, with a specification that $m_{t+1}=\beta\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}$. Aggregate consumption is not volatile enough to make the standard deviation of the object high enough for the reasonable values of $\gamma$ that we have discussed.

In the next section, we describe how Hansen and Jagannathan coaxed evidence about the market price of risk $\left(\frac{\sigma_t(m_{t+1})}{E_tm_{t+1}}\right)$ from asset prices and one-period returns.

### 14.5. Hansen-Jagannathan bounds

The section 14.3 Hansen-Singleton (1983) exposition of the equity premium puzzle based on the log normal specification of returns was tied to particular parametric specifications of preferences and the distribution of asset returns. Hansen and Jagannathan (1991) described a less structured way of stating an equity premium puzzle. Their work can be regarded as extending Robert Shiller’s and Stephen LeRoy’s earlier work on variance bounds.[8] We present one of Hansen and Jagannathan’s bounds.

> **[Note 8]**　See Hansen’s (1982a) early call for such a generalization.

Until now, we have worked with theories that price assets by using a particular “stochastic discount factor” $m_{t+1}=\beta\frac{u'(C_{t+1})}{u'(C_t)}$. The theories assert that the price at $t$ of an asset with one-period random payoff $p_{t+1}$ is $E_tm_{t+1}p_{t+1}$. Hansen and Jagannathan were interested in settings in which the stochastic discount factor can assume other forms.

#### 14.5.1. Law of one price implies that $EmR=1$

This section briefly indicates how a very weak theoretical restriction on prices and returns implies that there exists a stochastic discount factor $m$ that satisfies $EmR_j=1$ for the return $R_j$ on any asset $j$. In fact, when markets are incomplete there exist *many* different random variables $m$ that satisfy $EmR_j=1$. We have to say very little about consumers’ preferences to get this result, a “law of one price” being enough.

Following Hansen and Jagannathan, let $x_j$ be a random payoff on a security. Let there be $J$ primitive securities, so $j=1,\ldots,J$. Let $x$ be a $J\times 1$ vector of random payoffs on the primitive securities. Assume that the $J\times J$ matrix $Exx'$ exists and that so does its inverse $(Exx')^{-1}$. Also assume that a $J\times 1$ vector $q$ of prices of the primitive securities is observed, where the $j$th component of $q$ is the price of the $j$th component of the payoff vector $x$. Consider forming portfolios, i.e., linear combinations of the primitive securities. How do prices of portfolios relate to the prices of the primitive securities from which they have been formed?

Let $c\in\mathbb{R}^J$ be a vector of portfolio weights. The random payoff on a portfolio with weights $c$ is $c\cdot x$. Define the space of payoffs attainable from portfolios of the primitive securities:

$$P\equiv\{p:p=c\cdot x\ \text{for some }c\in\mathbb{R}^J\}.$$

We want to price portfolios, that is, pay outs in $P$. We seek a price functional $\phi$ mapping $P$ into $\mathbb{R}$: $\phi:P\rightarrow\mathbb{R}$.

The observed price of the $j$th primitive security must satisfy $q_j=\phi(x_j)$, so the $J\times1$ vector $q$ of observed prices of primitive securities satisfies $q=\phi(x)$. The pricing functional $\phi$ values a portfolio with payoff $c\cdot x\in P$ at $\phi(c\cdot x)$. We can replicate the payoff of the portfolio $p=c\cdot x$ by purchasing primitive securities in amounts $c_1,\ldots,c_J$ and paying $c_1q_1+\cdots+c_Jq_J=c\cdot q$. A *law of one price* asserts that these two ways of purchasing payoff $p\in P$ should have the same cost:

$$\phi(c\cdot x)=c_1\phi(x_1)+c_2\phi(x_2)+\cdots+c_J\phi(x_J). \tag{14.5.1}$$

The left side is the price of a portfolio with portfolio weights $c$. The right side is a weighted sum of the prices of the individual primitive securities, with weights in the sum being given by the vector $c$. Equation (14.5.1) says that the portfolio and assets of comprising it should cost the same. Technically, equation (14.5.1) asserts that $\phi$ is a linear functional on $P$.

An aspect of the law of one price is that $\phi(c\cdot x)$ depends on $c\cdot x$, not on $c$. If any other portfolio has payoff $c\cdot x$, it should also be priced at $\phi(c\cdot x)$. Thus, two portfolios with the same payoff have the same price:

$$\phi(\check c\cdot x)=\phi(\hat c\cdot x)\ \text{if }\check c\cdot x=\hat c\cdot x.$$

If the $x$’s are returns, then $q=\mathbf{1}$, the unit vector, and

$$\phi(c\cdot x)=c\cdot\mathbf{1}.$$

#### 14.5.2. Inner product representation of price functional

Hansen and Jagannathan used a convenient representation of a linear functional. If $y$ is a scalar random variable, $E(yx)$ is the vector whose $j$th component is $E(yx_j)$. The cross-moments $E(yx)$ are called the inner product of $x$ and $y$. According to the Riesz representation theorem, a linear functional $\phi$ can be represented as the inner product of the random payoff $x$ with *some* scalar random variable $y$ that we call a stochastic discount factor.[9] Thus, a *stochastic discount factor* is a scalar random variable $y$ that verifies:

$$\phi(p)=E(yp)\ \forall p\in P. \tag{14.5.2}$$

> **[Note 9]**　See appendix A for a statement and proof of the Riesz representation theorem.

Equality (14.5.2) implies that the vector $q$ of prices of the primitive securities satisfies

$$q=E(yx). \tag{14.5.3}$$

The law of one price implies that a pricing functional is linear and that therefore there exists a stochastic discount factor. When markets are not complete, there exist many stochastic discount factors. Hansen and Jagannathan sought to characterize a set of admissible stochastic discount factors, meaning scalar random variables $y$ that satisfy (14.5.2).

Note

$$\operatorname{cov}(y,p)=E(yp)-E(y)E(p),$$

which implies that the price functional can be represented as

$$\phi(p)=E(y)E(p)+\operatorname{cov}(y,p).$$

This expresses the price of a portfolio as the expected value of the stochastic discount factor times the expected payoff plus the covariance between the stochastic discount factor and the payoff. Notice that $\phi(1)=E(y)$ so that the expected value of the stochastic discount factor is simply the price of a sure scalar payoff of unity.

The linearity of the pricing functional leaves open the possibility that prices of some portfolios are negative. That would open arbitrage opportunities. David Kreps (1979) showed that the principle that the price system should offer no arbitrage opportunities requires that the stochastic discount factor be strictly positive. For most of this section, we shall not impose the principle of no arbitrage, just the law of one price. Thus, at this point we do not require stochastic discount factors to be positive, though later we will study positive stochastic discount factors.

#### 14.5.3. Admissible stochastic discount factors

In previous sections we constructed structural models of the stochastic discount factor. Our theories often implied that

$$y=m_{t+1}\equiv\frac{\beta u'(C_{t+1})}{u'(C_t)}, \tag{14.5.4}$$

the intertemporal marginal rate of substitution of consumption today for consumption tomorrow. For a CRRA utility function $U(C)=(1-\gamma)C^{1-\gamma}$, this specification sets the stochastic discount factor to $\beta\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma}$. Hansen and Jagannathan wanted to impose less and to approach the data with a *class* of stochastic discount factors.[10] Given data on prices $q$ and payoffs $x$, Hansen and Jagannathan inferred properties of $y$ while imposing no more structure than linearity of the pricing functional (the law of one price). Imposing only this, they constructed bounds on the first and second moments of stochastic discount factors $y$ that are consistent with a given distribution of payoffs on a set of primitive securities. They used a variance decomposition associated with a linear regression to construct their bounds.

> **[Note 10]**　Hansen and Jagannathan note that one candidate for a stochastic discount factor is $y^*=x'(Exx')^{-1}q$. This can be verified directly by substituting into equation (14.5.3) and confirming that $q=E(y^*x)$. Thus, $Exy^*=E[xx'][Exx']^{-1}q=q$. Besides $y^*$, many other stochastic discount factors work, in the sense of pricing the random payoffs $x$ correctly, that is, recovering $q$ as their price. It can be verified directly that any other $y$ that satisfies $y=y^*+e$ is also a stochastic discount factor, where $e$ is orthogonal to $x$. Let $y_1$ and $y_2$ be two stochastic discount factors, so that $Ey_1x=Ey_2x$, which implies that $E(y_1-y_2)x=0$. Thus, the difference between two stochastic discount factors is orthogonal to $x$.

Hansen and Jagannathan assume that they observe $q$ and $Exx'$ and know the theoretical restriction $Eyx=q$. Though a stochastic discount factor $y$ is unobservable, we can represent it in terms of the population linear regression[11]

$$y=a+x'b+e \tag{14.5.5}$$

> **[Note 11]**　See chapter 2 for the definition and construction of a population linear regression.

where $e$ is orthogonal to $x$ and

$$b=[\operatorname{cov}(x,x)]^{-1}\operatorname{cov}(x,y),\qquad a=Ey-Ex'b.$$

Here $\operatorname{cov}(x,x)=E(xx')-E(x)E(x)'$. We have data that allow us to estimate the second-moment matrix of $x$, but no data on $y$ and therefore no data on $\operatorname{cov}(x,y)$. But we do have data on $q$, the vector of security prices. So Hansen and Jagannathan proceeded to use the data on $q,x$ to infer *something* but not everything about $\operatorname{cov}(x,y)$. Notice that $q=E(yx)$ implies $\operatorname{cov}(x,y)=q-E(y)E(x)$. Therefore,

$$b=[\operatorname{cov}(x,x)]^{-1}[q-E(y)E(x)]. \tag{14.5.6}$$

Given a guess about $E(y)$, asset payoffs $x$ and prices $q$ can be used to estimate $b$. That the residuals in the projection equation (14.5.5) are orthogonal to $x$ induces the variance decomposition

$$\operatorname{var}(y)=\operatorname{var}(x'b)+\operatorname{var}(e).$$

Therefore

$$[\operatorname{var}(x'b)]^{.5}\le\sigma(y), \tag{14.5.7}$$

where $\sigma(y)$ denotes the standard deviation of the random variable $y$. The left side of (14.5.7) is a lower bound on the standard deviation of all stochastic discount factors with assumed mean $E(y)$ used to compute $b$ in equation (14.5.6).[12] For various specifications, Hansen and Jagannathan used expressions (14.5.6) and (14.5.7) to compute a lower bound on $\sigma(y)$ as a function of $E(y)$, thereby tracing out a frontier of admissible stochastic discount factors in terms of their means and standard deviations.

> **[Note 12]**　The stochastic discount factors are not necessarily positive. Hansen and Jagannathan (1991) derive another bound that imposes positivity.

We focus on the case in which no risk-free asset is included among the basis securities underlying $x$. For this case Hansen and Jagannathan calculate a lower bound on $\sigma(y)$ as a function of an unknown value of $E(y)$. They do this for data on gross returns on a set of assets. For a set of returns, $q=\mathbf{1}$ so that equation (14.5.6) becomes

$$b=[\operatorname{cov}(x,x)]^{-1}[\mathbf{1}-E(y)E(x)]. \tag{14.5.8}$$

The bound is computed by solving equation (14.5.8) and

$$\sqrt{b'\operatorname{cov}(x,x)b}\le\sigma(y) \tag{14.5.9}$$

for every $E(y)$ of interest. Thus, we can compute the bound for various values of $E(y)$ by using equation (14.5.8) to compute $b$, then using that $b$ in expression (14.5.9) to compute the lower bound on $\sigma(y)$. Taking into account how equation (14.5.8) makes $b$ depend on $E(y)$, the bound on the left side of (14.5.9) is a parabola as a function of $E(y)$.[13]

> **[Note 13]**　Recall that a (gross) return for an asset with price $q$ and payoff $x$ is defined as $z=x/q$. A return is risk free if $z$ is constant. Then note that if there is an asset with risk-free return $z^{RF}\in x$, it follows that $E(yz^{RF})=z^{RF}Ey=1$, and therefore $Ey$ is a known constant. So when one of the assets bears a risk-free return, only one point on the frontier is of interest, the one with the known $E(y)$.

We shall use quarterly data on returns on two basic assets, namely, the real return on a value-weighted NYSE stock return and the real return on U.S. Treasury bills over the period 1948-2005 to compute the Hansen-Jagannathan bound on the left side of inequality (14.5.9). We report the bound in figure 14.6.1, which contains other information about the predicted behavior of the stochastic discount factor of a consumer with time-separable CRRA preferences, to be explained in the next section.

### 14.6. Failure of CRRA to attain HJ bound

For time-separable CRRA preferences with discount factor $\beta$, the stochastic discount factor $m_{t+1}$ is simply the marginal rate of substitution:

$$m_{t+1}=\beta\left(\frac{C_{t+1}}{C_t}\right)^{-\gamma} \tag{14.6.1}$$

where $\gamma$ is the coefficient of relative risk aversion and $C_t$ is consumption. Let $c_t=\log C_t$ and express (14.6.1) as

$$m_{t+1}=\beta\exp\left(-\gamma(c_{t+1}-c_t)\right). \tag{14.6.2}$$

For aggregate U.S. data on per capita consumption of nondurables and services, a good approximation to the data is the following model that makes the log of per capita consumption a random walk with drift:

$$c_t=\mu+c_{t-1}+\sigma_c\varepsilon_t,\quad \{\varepsilon_t\}\ i.i.d.\sim\mathcal{N}(0,1). \tag{14.6.3}$$

With this model for consumption growth, (14.6.2) becomes

$$m_{t+1}=\beta\exp(-\gamma\mu-\gamma\sigma_c\varepsilon_{t+1}), \tag{14.6.4}$$

and the log of the stochastic discount factor is

$$\log m_{t+1}=\log\beta-\gamma\mu-\gamma\sigma_c\varepsilon_{t+1}, \tag{14.6.5}$$

which is a normal random variable with mean $\log\beta-\gamma\mu$ and variance $\gamma^2\sigma_c^2$. To compute the mean and standard deviation of stochastic discount factor (14.6.4), we use:

**Property:** If $\log X\sim\mathcal{N}(\mu_x,\sigma_x^2)$, then $E(X)=\exp\left(\mu_x+\frac{1}{2}\sigma_x^2\right)$ and $\operatorname{std}(X)=\frac{E(X)}{\sqrt{\exp(\sigma_x^2)-1}}$. Here std denotes a standard deviation.

Applying this property, we find that the mean $E(m)$ and standard deviation $\sigma(m)$ are[14]

$$Em_{t+1}=E[m]=\beta\exp\left[-\gamma\mu+\frac{\sigma_c^2\gamma^2}{2}\right] \tag{14.6.6}$$

and

$$\operatorname{std}(m_{t+1})\equiv\sigma(m)=E(m)\left\{\exp\left[\sigma_c^2\gamma^2\right]-1\right\}^{\frac{1}{2}} \tag{14.6.7}$$

Notice that for small $\sigma_c^2\gamma^2$, $\left\{\exp\left[\sigma_c^2\gamma^2\right]-1\right\}^{\frac{1}{2}}\approx\sigma_c\gamma$, so that the market price of risk is $\frac{\operatorname{std}(m_{t+1})}{E(m_{t+1})}\approx\sigma_c\gamma$.

Another convenient way to express the stochastic discount factor $m_{t+1}$ given by (14.6.4) is first to represent it in terms of a discount rate $\rho$, namely, $\beta=\exp(-\rho)$. Then equation (14.6.4) is equivalent with

$$m_{t+1}=\exp\left(-r_t-\frac{1}{2}\sigma_c^2\gamma^2-\gamma\sigma_c\varepsilon_{t+1}\right) \tag{14.6.8}$$

$$r_t=\rho+\gamma\mu-\frac{1}{2}\sigma_c^2\gamma^2. \tag{14.6.9}$$

> **[Note 14]**　Let log consumption growth be a random variable $g$ with probability density $\phi(\cdot)$ having finite moments $\zeta_j=\int g^j\phi(g)dg$ for all orders $j\ge 1$. Then note that $Em\equiv\beta E\exp(-\gamma g)$ and that $E\exp(-\gamma g)$ is a moment generating function with power series $1-\gamma\zeta_1+\frac{\gamma^2}{2}\zeta_2-\frac{\gamma^3}{3!}\zeta_3+\cdots$. Therefore, the gross risk-free rate $E(m)$ depends on moments of the log consumption growth process of all orders. Stanley Zin (2002) named this a “never a dull moment” and indicated how one could adjust higher moments of log consumption growth to fit asset pricing observations while also fitting lower moments of a log consumption growth process.

![Figure 14.6.1](../images/chapter14/fig14-6-1-hj-bound-crra.png)

*Figure 14.6.1: Solid line: Hansen-Jagannathan volatility bounds for quarterly returns on the value-weighted NYSE and Treasury Bill, 1948-2005. Crosses: Mean and standard deviation for intertemporal marginal rate of substitution for CRRA time separable preferences. The coefficient of relative risk aversion, $\gamma$ takes values 1, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50 and the discount factor $\beta=0.995$.*

Notice that $Em_{t+1}=\exp(-r_t)$, so $r_t$ is the one-period net rate of return on a risk-free claim, often appropriately called the short rate. Equation (14.6.9) shows how discounting in preferences ($\rho$), consumption growth ($\mu$), taste for smooth consumption ($\gamma$), and a precautionary savings motive $\left(\frac{1}{2}\sigma_c^2\gamma^2\right)$ all affect the short rate. In a literature on exponential quadratic stochastic discount factors to be discussed in section 14.11, the loading $\gamma\sigma_c$ of the log of the stochastic discount factor on the innovation $\varepsilon_{t+1}$ is called the price of consumption growth risk. That loading equals the market price of risk computed above.

Figure 14.6.1 plots Hansen-Jagannathan bounds. They form the parabola in the upper right corner and were constructed using quarterly data on two returns, the real return on a value-weighted NYSE stock return and the real return on U.S. Treasury bills over the period 1948-2005 in conjunction with inequality (14.5.8). The figure also reports the locus of $E(m)$ and $\sigma(m)$ implied by equations (14.6.6) and (14.6.7) traced out by different values of $\gamma$. The figure shows that while high values of $\gamma$ deliver high $\sigma(m)$, high values of $\gamma$ also push $E(m)$, the reciprocal of the risk-free rate down and away from the Hansen and Jagannathan bounds. The *equity premium puzzle* is the observation that it takes a very high value of $\gamma$ to make $\sigma(m)$ high with CRRA preferences. The *risk-free rate puzzle* of Weil (1990) is that with the CRRA stochastic discount factor (14.6.4), setting $\gamma$ higher pushes $E(m)$ downward and increasingly to the left of the Hansen-Jagannathan bounds.

The risk free rate puzzle focuses on equations (14.6.6) and (14.6.7). The time separable CRRA specification causes two conceptually distinct consumer attitudes to find expression through a single parameter $\gamma$.

1. **Effects of $\gamma$ on $\sigma(m)/E(m)$**　Equation (14.6.7) shows that increases in $\gamma$ unambiguously increase the market price of risk $\frac{\sigma(m)}{E(m)}\approx\sigma_c\gamma$. Here $\gamma$ is playing its role of expressing the consumer’s distaste for atemporal gambles. Higher values of $\gamma$ indicate more hatred of risk and a higher price of risk.

2. **Effects of $\gamma$ on $E(m)$**　Countervailing effects of increases in $\gamma$ on $E(m)$ are visible in equation (14.6.6). Through the term $\exp(-\gamma\mu)$, $\gamma$ expresses the representative consumer’s distaste for deviations of consumption from a smooth path across time. The consumption growth rate parameter $\mu$ induces deviations from intertemporal consumption smoothness, while $\gamma$ multiplicatively affects an adjustment of the risk-free interest needed to compensate the consumer for accepting paths that are not smooth intertemporally, regardless of how risky they are. Here, $\gamma$ is expressing views about intertemporal substitution of consumption today for consumption tomorrow. The parameter $\gamma$ also affects $E(m)$ through the term $\exp\left(\frac{\sigma_c^2\gamma^2}{2}\right)$, which reflects a precautionary savings motive to be analyzed in chapter 17 that comes from the consumer’s dislike of risky consumption streams, a dislike that increases with $\gamma$ and is compensated for by a *higher* $E(m)$.

Empirically, the estimates of $\mu$ and $\sigma_c$ in Table 14.6.1 are the same order of magnitude. Thus, $\mu$ is two orders of magnitude larger than $\sigma_c^2$, which makes increases in $\gamma$ drive $E(m)$ *down* through its precautionary-savings effect on the term $\exp(-\gamma\mu)$ much faster than it drives $E(m)$ *up* through its effect on $\exp\left(\frac{\sigma_c^2\gamma^2}{2}\right)$. This is why increases in $\gamma$ push $E(m)$ downward, at least for all but extraordinarily large $\gamma$’s.[15]

> **[Note 15]**　This observation underlies an insight of Kocherlakota (1990), who pointed out that by adjusting $(\beta,\gamma)$ pairs suitably, it is possible to attain the Hansen-Jagannathan bounds for the random walk model of log consumption and CRRA time-separable preferences, thus explaining both the equity premium and the risk-free rate. Doing so requires a very high $\gamma$ and $\beta>1$.

| Parameter | Estimate |
|---|---|
| $\mu$ | 0.004952 |
| $\sigma_c$ | 0.005050 |

*Table 14.6.1: Estimates from quarterly U.S. data 1948:2-2005:4.*

In conclusion, the fact that the same parameter $\gamma$ expresses two attitudes – atemporal risk aversion and intertemporal substitution aversion – leads to Weil’s risk-free rate puzzle as captured by our figure 14.6.1. In the next section, we describe how Tallarini (2000) made progress by assigning to $\gamma$ only the single job of describing risk aversion while using a new parameter $\eta$ to describe attitudes toward intertemporal substitution. By proceeding this way, Tallarini was able to find values of the risk aversion parameter $\gamma$ that push the $(E(m),\sigma(m))$ pair toward the Hansen and Jagannathan bounds.

### 14.7. Non-expected utility

To separate risk aversion from intertemporal substitution, Tallarini (2000) assumed preferences that can be described by a recursive non-expected utility value function iteration à la Kreps and Porteus (1978), Epstein and Zin (1989), and Weil (1990), namely,[16]

$$V_t=W(C_t,\xi(V_{t+1})). \tag{14.7.1}$$

> **[Note 16]**　Obstfeld (1994) and Dolmas (1998) used recursive preferences to study costs of consumption fluctuations.

Here $W$ is an aggregator function that maps today’s consumption $C$ and a function $\xi$ of tomorrow’s random continuation value $V_{t+1}$ into a value $V_t$ today; $\xi(\cdot)$ is a “certainty equivalent” function that maps a random variable $V_{t+1}$ that is measurable with respect to next period’s information into a random variable that is measurable with respect to this period’s information:

$$\xi(V_{t+1})=f^{-1}(E_tf(V_{t+1})),$$

where $f$ is a concave function that describes attitudes toward atemporal risk, for example:

$$f(z)=\begin{cases}z^{1-\gamma}, & \text{if }0<\gamma\neq 1\\ \log z, & \text{if }\gamma=1,\end{cases} \tag{14.7.2}$$

and $\gamma$ is the coefficient of relative risk aversion. In recursion (14.7.1), attitudes toward intertemporal substitution are expressed through the aggregator $W$, while attitudes toward risk are expressed through the concave utility function $f$ that underlies $\xi$.

To express intertemporal substitution, Epstein and Zin (1991) used the CES aggregator

$$W(C,\xi)=\begin{cases}\left[(1-\beta)C^{1-\eta}+\beta\xi^{1-\eta}\right]^{\frac{1}{1-\eta}}, & \text{if }0<\eta\neq 1\\ C^{1-\beta}\xi^\beta, & \text{if }\eta=1,\end{cases} \tag{14.7.3}$$

where $\frac{1}{\eta}$ is the intertemporal elasticity of substitution, that is, the elasticity of substitution between consumption today and the certainty equivalent $\xi$ of continuation utility tomorrow. Setting $\gamma=\eta$ gives the special case of additive power utility with discount factor $\beta$.

Tallarini (2000) used a special case of this model. He set $\eta=1$ in the aggregator function (14.7.3) and used the power function (14.7.2) for his certainty equivalent function. These choices led Tallarini to use the following recursion to define preferences over risky consumption streams $\{C_t\}_{t=0}^\infty$:

$$V_t=C_t^{1-\beta}\left[E_t\left(V_{t+1}^{1-\gamma}\right)\right]^{\frac{1}{1-\gamma}\beta}.$$

Taking logs gives

$$\log V_t=(1-\beta)c_t+\frac{\beta}{1-\gamma}\log E_t\left(V_{t+1}^{1-\gamma}\right)$$

or

$$\frac{\log V_t}{(1-\beta)}=c_t+\frac{\beta}{(1-\gamma)(1-\beta)}\log E_t\left(V_{t+1}^{1-\gamma}\right). \tag{14.7.4}$$

For our purposes, it is useful to represent (14.7.4) in another way. Define $U_t\equiv\log V_t/(1-\beta)$ and

$$\theta\equiv\frac{-1}{(1-\beta)(1-\gamma)}. \tag{14.7.5}$$

Then (14.7.4) is equivalent with

$$U_t=c_t-\beta\theta\log E_t\left[\exp\left(\frac{-U_{t+1}}{\theta}\right)\right]. \tag{14.7.6}$$

For now, $\theta$ is just a particular function of the interpretable parameters $\beta$ and $\gamma$. But later in subsection 14.8.4, $\theta$ will become an interpretable parameter of independent interest.

Equation (14.7.6) is the risk-sensitive recursion of Hansen and Sargent (1995).[17] In the special case that $\gamma=1$ (or $\theta=+\infty$), application of L’Hopital’s rule verifies that recursion (14.7.6) becomes a discounted expected utility recursion

$$U_t=c_t+\beta E_tU_{t+1}.$$

> **[Note 17]**　Tallarini defined $\sigma=2(1-\beta)(1-\gamma)$ in order to interpret his recursion in terms of the risk-sensitivity parameter $\sigma$ of Hansen and Sargent (1995), who regarded negative values of $\sigma$ as enhancing risk aversion.

To solve recursion (14.7.6), we use a guess and verify method. We continue to assume that the log consumption process is a random walk with drift (14.6.3) and seek to solve (14.7.6). Guess a linear value function

$$U_t=k_0+k_1c_t, \tag{14.7.7}$$

where $k_0,k_1$ are scalar constants. Then solve the Bellman equation:

$$k_0+k_1c=c-\beta\theta\log E_t\exp\left(\frac{-\left(k_0+k_1[\mu+c+\sigma_c\varepsilon_{t+1}]\right)}{\theta}\right) \tag{14.7.8}$$

for $k_0$ and $k_1$. Direct calculations that again use the properties of log normal random variables show that $k_0=\frac{\beta}{(1-\beta)^2}\left[\mu-\frac{\sigma_c^2}{2\theta(1-\beta)}\right]$ and $k_1=\frac{1}{1-\beta}$, so that

$$U_t=\frac{\beta}{(1-\beta)^2}\left[\mu-\frac{\sigma_c^2}{2\theta(1-\beta)}\right]+\frac{1}{1-\beta}c_t. \tag{14.7.9}$$

#### 14.7.1. Another representation of the utility recursion

When log consumption follows the random walk with drift (14.6.3) or more broadly is a member of a class of models that makes the conditional distribution of $c_{t+1}$ be Gaussian, another way to express recursion (14.7.6) is

$$U_t=c_t+\beta E_tU_{t+1}-\frac{\beta}{2\theta}\operatorname{var}_t(U_{t+1}), \tag{14.7.10}$$

where $\operatorname{var}_t(U_{t+1})$ denotes the conditional variance of continuation utility $U_{t+1}$. Using (14.7.5) to eliminate $\theta$ in favor of $\gamma$, we can also express (14.7.10) as

$$U_t=c_t+\beta E_tU_{t+1}+\frac{\beta(1-\gamma)(1-\beta)}{2}\operatorname{var}_t(U_{t+1}). \tag{14.7.11}$$

When $\theta<+\infty$ or $\gamma>1$, representation (14.7.10) generalizes the ordinary time separable expected utility recursion by making the consumer care not only about the conditional expectation of continuation utility but also its conditional variance.

According to (14.7.10), when $\theta<+\infty$ the consumer dislikes conditional variance in continuation utility.[18] This means that the consumer cares about both the timing of the resolution of uncertainty and the persistence of risk. When $\theta=+\infty$, he cares about neither. Figures 14.7.1 and 14.7.2 show payoffs (displayed above the nodes) and transition probabilities (the fractions above the lines connecting nodes) for four plans. When $0<\theta<+\infty$ the consumer prefers early resolution of risk (he prefers plan A to plan B in figure 14.7.1), while he is indifferent to the timing of risk when $\theta=+\infty$.[19] When $0<\theta<+\infty$, the consumer dislikes persistence of risk (he prefers plan C to plan D in figure 14.7.2), while when $\theta=+\infty$ he is indifferent to the persistence of risk.[20]

> **[Note 18]**　Equation (14.7.10) is a discrete time version of the stochastic differential utility model of Duffie and Epstein (1992).

> **[Note 19]**　See Kreps and Porteus (1978).

> **[Note 20]**　See Duffie and Epstein (1992).

![Figure 14.7.1](../images/chapter14/fig14-7-1-early-late-resolution.png)

*Figure 14.7.1: Plan A has early resolution of uncertainty. Plan B has late resolution of uncertainty.*

![Figure 14.7.2](../images/chapter14/fig14-7-2-iid-persistent-risk.png)

*Figure 14.7.2: Plan C has i.i.d. risk. Plan D has persistent risk.*

#### 14.7.2. Stochastic discount factor

With preferences induced by the risk-sensitive recursion (14.7.6), calculating the intertemporal rate of substitution shows that the stochastic discount factor is[21]

$$m_{t+1}=\left(\beta\frac{C_t}{C_{t+1}}\right)\left(\frac{\exp\left(-\theta^{-1}U_{t+1}\right)}{E_t\left[\exp\left(-\theta^{-1}U_{t+1}\right)\right]}\right), \tag{14.7.12}$$

> **[Note 21]**　Appendix B describes how to compute a stochastic discount factor for risk-sensitive preferences by appropriately differentiating utility functionals with respect to $C_t$ and $C_{t+1}$ in particular states at time $t+1$.

or

$$m_{t+1}=\left(\beta\frac{C_t}{C_{t+1}}\right)\left(\frac{\exp\left((1-\beta)(1-\gamma)U_{t+1}\right)}{E_t\left[\exp\left((1-\beta)(1-\gamma)U_{t+1}\right)\right]}\right). \tag{14.7.13}$$

The term $g(\varepsilon_{t+1})\equiv\left(\frac{\exp((1-\beta)(1-\gamma)U_{t+1})}{E_t[\exp((1-\beta)(1-\gamma)U_{t+1})]}\right)$ is a nonnegative random variable whose conditional expectation is unity by construction. This makes it interpretable as a *likelihood ratio*, i.e., the ratio of one probability density to another. Direct calculations using (14.7.13) and (14.7.9) show that the likelihood ratio $g$ satisfies

$$g(\varepsilon_{t+1})\equiv\left(\frac{\exp\left((1-\beta)(1-\gamma)U_{t+1}\right)}{E_t\left[\exp\left((1-\beta)(1-\gamma)U_{t+1}\right)\right]}\right)=\exp\left(w\varepsilon_{t+1}-\frac{1}{2}w^2\right) \tag{14.7.14}$$

where

$$w=-\frac{\sigma_c}{\theta(1-\beta)}. \tag{14.7.15}$$

Using the definition of $\theta$ in (14.7.5), we can also express $w$ as

$$w=\sigma_c(1-\gamma). \tag{14.7.16}$$

Thus, for a log consumption process described by a random walk with drift (14.6.3), the stochastic discount factor (14.7.12) becomes

$$\begin{aligned}m_{t+1}&=\beta\exp\left(-(c_{t+1}-c_t)\right)\exp\left(w\varepsilon_{t+1}-\frac{1}{2}w^2\right)\\ &=\beta\exp\left(-\left(\mu+\sigma_c\varepsilon_{t+1}-\sigma_c(1-\gamma)\varepsilon_{t+1}+\frac{1}{2}\sigma_c^2(1-\gamma)^2\right)\right)\end{aligned} \tag{14.7.17}$$

where we have used (14.7.16) in moving from the first line to the second. Therefore,

$$\log m_{t+1}=\log\beta-\mu-\gamma\sigma_c\varepsilon_{t+1}-\frac{1}{2}\sigma_c^2(1-\gamma)^2, \tag{14.7.18}$$

so that $\log m_{t+1}\sim\mathcal{N}\left(\log\beta-\mu-\frac{1}{2}\sigma_c^2(1-\gamma)^2,\gamma^2\sigma_c^2\right)$.

Applying standard properties of log normal random variables to formula (14.7.17) for the stochastic discount factor gives

$$Em_{t+1}=\beta\exp\left[-\mu+\frac{\sigma_c^2}{2}(2\gamma-1)\right] \tag{14.7.19}$$

$$\frac{\sigma(m)}{E[m]}=\left\{\exp\left[\sigma_c^2\gamma^2\right]-1\right\}^{\frac{1}{2}}\approx\sigma_c\gamma. \tag{14.7.20}$$

Please compare these two to the corresponding formulas (14.6.6), (14.6.7) for the time-separable CRRA specification. The salient difference is that $\gamma$ no longer appears in the key component $\exp(-\mu)$ of $E(m)$ in (14.7.19), while it does appear in the corresponding term in formula (14.6.6) coming from time separable CRRA preferences. Tallarini made $\gamma$ disappear there by locking the inverse intertemporal rate of substitution parameter $\eta$ at unity while still allowing what is now a pure risk aversion parameter $\gamma$ to vary. This arrests the force causing $E(m)$ in (14.6.6) to fall as $\gamma$ rises and allows Tallarini to avoid the risk-free rate puzzle and to approach the Hansen-Jagannathan bounds as the risk aversion parameter $\gamma$ increases.

To connect to the exponential quadratic stochastic discount factor models of section 14.11, we can represent Tallarini’s stochastic discount factor (14.7.17) as

$$m_{t+1}=\exp\left(-r_t-\frac{1}{2}\sigma_c^2\gamma^2-\sigma_c\gamma\varepsilon_{t+1}\right) \tag{14.7.21}$$

$$r_t=\rho+\mu-\frac{1}{2}\sigma_c^2(2\gamma-1), \tag{14.7.22}$$

where $r_t$ is again the risk-free one period net rate of interest and $\sigma_c\gamma$ is again the market price of risk.[22] Notice how variations in $\gamma$ have a very small effect on $r_t$, unlike in formula (14.6.9) for the standard case of time separable CRRA preferences. Increases in $\gamma$ now increase the market price of risk without substantially decreasing $r_t$, thus sidestepping the risk-free rate puzzle.

> **[Note 22]**　By using formula (14.7.16) for $w$, we can show that an equivalent representation for $m_{t+1}$ is
>
> $$m_{t+1}=\exp\left(-r_t-\frac{1}{2}\sigma_c^2\gamma^2-\sigma_c\varepsilon_{t+1}+w\varepsilon_{t+1}\right). \tag{14.7.23}$$
>
> Tallerini interpreted $\sigma_c-w=\sigma_c\gamma$ as the market price of risk. In section 14.8, we shall instead interpret $\sigma_c$ in this expression as the market price of risk and $-w$ as a market price of *uncertainty*.

Figure 14.7.3 is a version of Tallarini’s (2000) key figure for our data on quarterly returns on the value-weighted NYSE and Treasury Bill, 1948-2005. It uses formulas (14.6.6), (14.6.7) to compute loci of $(E(m),\sigma(m))$ pairs for different values of the risk-aversion parameter $\gamma$. When it is compared to the corresponding figure 14.6.1 for time separable CRRA preferences, this figure registers a striking success for Tallarini. Notice how increasing $\gamma$ pushes the volatility of the stochastic discount factor upward toward the Hansen-Jagannathan bounds while leaving $E(m)$ unaffected, thus avoiding the risk-free rate puzzle of Weil (1990). A risk aversion coefficient $\gamma=50$ almost succeeds in attaining the Hansen-Jagannathan bounds.[23]

> **[Note 23]**　By adjusting the calibrated value of $\beta$ upward, it would be possible to move all the circles in figure 14.7.3 to the right, thus moving them closer to the Hansen-Jagannathan bound.

![Figure 14.7.3](../images/chapter14/fig14-7-3-hj-bound-epstein-zin.png)

*Figure 14.7.3: Solid line: Hansen-Jagannathan volatility bounds for quarterly returns on the value-weighted NYSE and Treasury bill, 1948–2005. Circles: Mean and standard deviation for intertemporal marginal rate of substitution generated by Epstein-Zin preferences with random walk consumption. Crosses: Mean and standard deviation for intertemporal marginal rate of substitution for CRRA time separable preferences. The coefficient of relative risk aversion $\gamma$ takes on the values 1, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50 and the discount factor $\beta=0.995$.*

#### 14.7.3. Twisted probability distributions

Under model (14.6.3) for log consumption growth, the distribution of the i.i.d. innovation $\varepsilon_{t+1}$ is

$$\phi(\varepsilon_{t+1})=\frac{1}{\sqrt{2\pi}}\exp\left(-\frac{\varepsilon_{t+1}^2}{2}\right)\sim\mathcal{N}(0,1).$$

If we multiply the density $\phi$ by the likelihood ratio $g(\varepsilon_{t+1})=\exp\left(w\varepsilon_{t+1}-\frac{w^2}{2}\right)$ that emerged in (14.7.14) above, we obtain the “twisted” probability density $\hat\phi=\phi g$ or

$$\hat\phi(\varepsilon_{t+1})=\frac{1}{\sqrt{2\pi}}\exp\left(-\frac{(\varepsilon_{t+1}-w)^2}{2}\right)\sim\mathcal{N}(w,1).$$

It follows that the twisted probability model for $c_{t+1}-c_t$ is

$$c_{t+1}-c_t=(\mu+\sigma_c w)+\sigma_c\hat\varepsilon_{t+1}, \tag{14.7.24}$$

where $\hat\varepsilon_{t+1}\sim\mathcal{N}(0,1)$.

In an environment in which the original model (14.6.3) governs log consumption growth, Tallarini’s stochastic discount factor would emerge from a representative consumer whose Euler equations for an asset with stochastic gross return $R_{t+1}$ are for some reason

$$\hat E_t\beta\left(\frac{C_t}{C_{t+1}}\right)R_{t+1}=1, \tag{14.7.25}$$

where $\hat E_t(\cdot)$ denotes a conditional expectation taken with respect to the twisted conditional probability distribution for $c_{t+1}$, and $\beta\left(\frac{C_t}{C_{t+1}}\right)$ is the ordinary stochastic discount factor associated with time separable logarithmic preferences. Equation (14.7.25) could emerge from a setting in which a representative agent orders consumption streams according to the time separable logarithmic utility recursion $U_t=c_t+\beta\hat E_tU_{t+1}$ because he has the wrong probability model (14.7.24) instead of the probability model (14.6.3) from which nature draws consumption. In the next section, we describe a setting in which a representative consumer behaves in this way for another reason.
