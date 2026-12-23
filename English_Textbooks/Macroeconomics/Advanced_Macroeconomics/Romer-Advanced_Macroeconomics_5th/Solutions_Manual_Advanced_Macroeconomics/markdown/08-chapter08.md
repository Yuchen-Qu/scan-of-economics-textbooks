---
title: "Solutions to Chapter 8"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "171-203"
printed_pages: "8-1–8-33"
transcribed: "2026-12-01"
---

# SOLUTIONS TO CHAPTER 8

*The manual gives no solutions for Problems 8.19 and 8.20.*

## Problem 8.1

**(a)** The present value of lifetime consumption must be less than or equal to the present value of lifetime income (the individual has no initial wealth). Thus we have

$$(1)\quad \int_{t=0}^{T}C(t)\,\mathrm{d}t\le\int_{t=0}^{T}Y(t)\,\mathrm{d}t.$$

Since the individual's income is $Y(t)=Y_0+gt$ for $0\le t<R$ and $Y(t)=0$ for $R\le t\le T$, the present value of lifetime income is

$$(2)\quad \int_{t=0}^{T}Y(t)\,\mathrm{d}t=\int_{t=0}^{R}(Y_0+gt)\,\mathrm{d}t.$$

Solving this integral gives us

$$(3)\quad \int_{t=0}^{R}(Y_0+gt)\,\mathrm{d}t=\left[Y_0 t+\frac{1}{2}gt^{2}\right]_{t=0}^{R},$$

or simply

$$(4)\quad \int_{t=0}^{R}(Y_0+gt)\,\mathrm{d}t=RY_0+\frac{1}{2}gR^{2}.$$

Substituting equation (4) into equation (1) gives us the lifetime budget constraint:

$$(5)\quad \int_{t=0}^{T}C(t)\,\mathrm{d}t\le RY_0+\frac{1}{2}gR^{2}.$$

**(b)** Since $u''(\bullet)<0$ and the interest rate and discount rate are equal to zero here, the analysis in Section 8.1 implies that utility-maximization requires consumption to be constant. The budget constraint then implies that consumption at each point in time is equal to lifetime resources divided by the length of life. As shown in part (a), lifetime resources are given by $RY_0+\frac{1}{2}gR^{2}$ and thus the constant level of consumption is given by

$$(6)\quad \bar{C}=\frac{R}{T}\left[Y_0+\frac{1}{2}gR\right].$$

Note that equation (6) can be derived more formally using the calculus of variations, the informal Lagrangian approach introduced in Chapter 2, or an Euler-equation argument.

**(c)** The individual's wealth at any time t is the sum of saving from time 0 to time t, or

$$(7)\quad W(t)=\int_{\tau=0}^{t}S(\tau)\,\mathrm{d}\tau,$$

where S represents the individual's saving and W represents her wealth. Saving at time t is the difference between income and consumption, or

$$(8)\quad S(t)=Y(t)-C(t).$$

Thus saving is given by

$$(9)\quad S(t)=\begin{cases}Y_0+gt-\bar{C} & \text{for}\quad 0\le t<R\\ -\bar{C} & \text{for}\quad R\le t\le T.\end{cases}$$

Intuitively, the individual dissaves when current income is less than mean lifetime income (as it is in retirement when current income is zero) and saves when current income is greater than mean lifetime income.

For $0\le t<R$, wealth is given by

$$(10)\quad W(t)=\int_{\tau=0}^{t}S(\tau)\,\mathrm{d}\tau=\int_{\tau=0}^{t}[Y_0+g\tau-\bar{C}]\,\mathrm{d}\tau.$$

Solving the integral in (18) gives us

$$(11)\quad W(t)=\left[Y_0\tau+\frac{1}{2}g\tau^{2}-\bar{C}\tau\right]_{\tau=0}^{t},$$

or

$$(12)\quad W(t)=Y_0 t+\frac{1}{2}gt^{2}-\bar{C}t.$$

Equation (12) can be rewritten as

$$(13)\quad W(t)=t\left[Y_0+\frac{1}{2}gt-\bar{C}\right].$$

For $R\le t\le T$, wealth is equal to

$$(14)\quad W(t)=\int_{\tau=R}^{t}S(\tau)\,\mathrm{d}\tau+W(R),$$

where W(R) is wealth at the time the individual retires. We can substitute t = R into equation (13) to determine wealth at retirement. This gives us

$$(15)\quad W(R)=R\left[Y_0+\frac{1}{2}gR-\bar{C}\right].$$

Since $\bar{C}=(R/T)[Y_0+(1/2)gR]$, equation (15) can be rewritten as

$$(16)\quad W(R)=R\left[\frac{T}{R}\bar{C}-\bar{C}\right],$$

which simplifies to

$$(17)\quad W(R)=(T-R)\bar{C}.$$

Equation (17) is intuitive: since the individual receives no income in retirement, consumption when retired must be financed by the wealth built up during the individual's working life. Since (T − R) is the amount of time spent in retirement, and since the individual consumes $\bar{C}$ per unit time, wealth at retirement must equal $(T-R)\bar{C}$.

Substituting equation (17) and the fact that $S(t)=-\bar{C}$ for $R\le t\le T$ into equation (14) yields

$$(18)\quad W(t)=(T-R)\bar{C}-\int_{\tau=R}^{t}\bar{C}\,\mathrm{d}\tau.$$

Solving the integral in equation (18) leaves us with

$$(19)\quad W(t)=(T-R)\bar{C}-\bar{C}(t-R),$$

or simply

$$(20)\quad W(t)=(T-t)\bar{C}.$$

**(d)** Thus the individual begins positive saving once current income exceeds mean lifetime income. Wealth is maximized at retirement, after which wealth is run down to finance consumption until – from equation (20) – wealth equals zero at time T, the end of life.

The pattern implied by our analysis is shown in the figures below.

![Figure 8-1](../images/chapter8/fig8-1-life-cycle-consumption-and-wealth-paths.png)

*Two panels for the life-cycle example of Problem 8.1: at left, income, which rises as $Y_0+gt$ until retirement and equals zero thereafter, together with consumption, which is constant at the level $\bar{C}$; at right, wealth, which rises at an increasing rate during working life, reaches its maximum of $(T-R)\bar{C}$ at retirement, and then declines at a constant rate until it equals zero at the end of life.*

The left-hand figure depicts income and consumption as functions of time, assuming that income at time 0 exceeds the constant level of consumption. The bold line shows income which equals $Y_0+gt$ until retirement and equals 0 thereafter. Consumption is constant at the level $\bar{C}$.

The right-hand figure depicts wealth as a function of time. The slope of the wealth curve equals saving which in turn is equal to the difference between income and consumption in the figure on the left. Wealth rises (at an increasing rate) during working life since income exceeds consumption (by an increasing amount); wealth reaches a maximum of $(T-R)\bar{C}$ at retirement. During retirement – between periods R and T – wealth declines at a constant rate until it reaches zero at the end of life. Given the shape of the wealth function, this pattern of wealth accumulation over the life cycle is known as "hump saving".

## Problem 8.2

Since transitory income is on average equal to zero, we can interpret average income as average permanent income. Thus we are told that, on average, farmers (F) have lower permanent income than nonfarmers (NF) do, or $\bar{Y}_{F}^{P}<\bar{Y}_{NF}^{P}$. We can interpret the fact that farmers' incomes fluctuate more from year to year as implying that the variance of transitory income for farmers is larger than the variance of transitory income for nonfarmers, or $\mathrm{var}(Y_{F}^{T})>\mathrm{var}(Y_{NF}^{T})$.

Consider the following cross-section regression of consumption on a constant and current income:

$$(1)\quad C_i=a+bY_i+u_i,$$

The permanent-income hypothesis assumes that current consumption $C_i$ is equal to permanent income plus transitory consumption or $Y_i^{P}+e_i$, and that current income $Y_i$ is equal to the sum of permanent income and transitory income or $Y_i^{P}+Y_i^{T}$. From equation (8.11) in the text, the Ordinary Least Squares (OLS) estimator of b takes the form

$$(2)\quad \hat{b}=\frac{\mathrm{var}(Y_i^{P})}{\mathrm{var}(Y_i^{P})+\mathrm{var}(Y_i^{T})}.$$

If $\mathrm{var}(Y_i^{P})$ is the same across the two groups, the fact that $\mathrm{var}(Y_{F}^{T})>\mathrm{var}(Y_{NF}^{T})$ implies the estimated slope coefficient should be smaller for farmers than it is for nonfarmers. This means that the estimated impact on consumption of a marginal increase in current income is smaller for farmers than for nonfarmers. Why? For farmers, the increase in current income is more likely coming from an increase in transitory income and thus, according to the permanent-income hypothesis, should have a smaller impact on consumption.

From equation (8.12) in the text, the OLS estimator of the constant term takes the form

$$(3)\quad \hat{a}=(1-\hat{b})\bar{Y}^{P}.$$

The fact that farmers, on average, have lower permanent incomes than nonfarmers tends to make the estimated constant term smaller for farmers. As we just explained, however, $\hat{b}$ is smaller for farmers than it is for nonfarmers. This tends to make the estimated constant term larger for farmers than for nonfarmers. The effect on the estimated constant term is therefore ambiguous.

We can, say, however, that at the average level of permanent income for farmers, the estimated consumption function for farmers is expected to lie below the one for nonfarmers. Thus if the two estimated consumption functions do cross, they cross at a level of income less than $\bar{Y}_{F}^{P}$. Why? Consider a member of each group whose income equals the average income among farmers. Since there are many more nonfarmers with permanent incomes above this level than there are with permanent incomes below it, the nonfarmer's permanent income is much more likely to be greater than her current income than less. As a result, nonfarmers with this current income have on average higher permanent income; thus on average they consume more than their income. For the farmer, in contrast, her permanent income is about as likely to be more than current income as it is to be less; as a result, farmers with this current income on average have the same permanent income, and thus on average they consume their income. Thus the consumption function for farmers is expected to lie below the one for nonfarmers at the average level of income for farmers.

## Problem 8.3

**(a)** We need to find an expression for $[(C_{t+2}+C_{t+3})/2]-[(C_t+C_{t+1})/2]$. We can write $C_{t+1}$, $C_{t+2}$ and $C_{t+3}$ in terms of $C_t$ and the e's. Specifically, we can write

$$(1)\quad C_{t+1}=C_t+e_{t+1},$$

$$(2)\quad C_{t+2}=C_{t+1}+e_{t+2}=C_t+e_{t+1}+e_{t+2},\quad\text{and}$$

$$(3)\quad C_{t+3}=C_{t+2}+e_{t+3}=C_t+e_{t+1}+e_{t+2}+e_{t+3},$$

where we have used equation (1) in deriving (2) and equation (2) in deriving (3). Using equations (1) through (3), the change in measured consumption from one two-period interval to the next is

$$(4)\quad \frac{C_{t+2}+C_{t+3}}{2}-\frac{C_t+C_{t+1}}{2}=\frac{(C_t+e_{t+1}+e_{t+2})+(C_t+e_{t+1}+e_{t+2}+e_{t+3})}{2}-\frac{C_t+(C_t+e_{t+1})}{2},$$

which simplifies to

$$(5)\quad \frac{C_{t+2}+C_{t+3}}{2}-\frac{C_t+C_{t+1}}{2}=\frac{e_{t+3}+2e_{t+2}+e_{t+1}}{2}.$$

**(b)** Through similar manipulations as in part (a), the previous value of the change in measured consumption would be

$$(6)\quad \frac{C_t+C_{t+1}}{2}-\frac{C_{t-2}+C_{t-1}}{2}=\frac{e_{t+1}+2e_t+e_{t-1}}{2}.$$

Using equations (5) and (6), the covariance between successive changes in measured consumption is

$$(7)\quad \begin{aligned}\mathrm{cov}\left[\left(\frac{C_{t+2}+C_{t+3}}{2}-\frac{C_t+C_{t+1}}{2}\right),\left(\frac{C_t+C_{t+1}}{2}-\frac{C_{t-2}+C_{t-1}}{2}\right)\right]\\=\mathrm{cov}\left[\left(\frac{e_{t+3}+2e_{t+2}+e_{t+1}}{2}\right),\left(\frac{e_{t+1}+2e_t+e_{t-1}}{2}\right)\right].\end{aligned}$$

Since the e's are uncorrelated with each other and since $e_{t+1}$ is the only value of e that appears in both expressions, the covariance reduces to

$$(8)\quad \mathrm{cov}\left[\left(\frac{C_{t+2}+C_{t+3}}{2}-\frac{C_t+C_{t+1}}{2}\right),\left(\frac{C_t+C_{t+1}}{2}-\frac{C_{t-2}+C_{t-1}}{2}\right)\right]=\frac{\sigma_e^{2}}{4},$$

where $\sigma_e^{2}$ denotes the variance of the e's. So the change in measured consumption is correlated with its previous value. Since the covariance is positive, this means that if measured consumption in the two-period interval (t, t + 1) is greater than measured consumption in the two-period interval (t − 2, t − 1), measured consumption in (t + 2, t + 3) will tend to be greater than measured consumption in (t, t + 1). When a variable follows a random walk, successive changes in the variable are uncorrelated. For example, with actual consumption in this model, we have $C_t-C_{t-1}=e_t$ and $C_{t+1}-C_t=e_{t+1}$. Since $e_t$ and $e_{t+1}$ are uncorrelated, successive changes in actual consumption are uncorrelated. Thus if $C_t$ were bigger than $C_{t-1}$, it would not mean that $C_{t+1}$ would tend to be higher than $C_t$. Since successive changes in measured consumption are correlated, measured consumption is not a random walk. The change in measured consumption today does provide us with some information as to what the change in measured consumption is likely to be tomorrow.

**(c)** From equation (5), the change in measured consumption from (t, t + 1) to (t + 2, t + 3) depends on $e_{t+1}$, the innovation to consumption in period t + 1. But this is known as of t + 1, which is part of the first two-period interval. Thus the change in consumption from one two-period interval to the next is not uncorrelated with everything known as of the first two-period interval. However, it is uncorrelated with everything known in the two-period interval immediately preceding (t, t + 1). From equation (5), $e_{t+3}$, $e_{t+2}$ and $e_{t+1}$ are all unknown as of the two-period interval (t − 2, t − 1).

**(d)** We can write $C_{t+3}$ as a function of $C_{t+1}$ and the e's. Specifically, we can write

$$(9)\quad C_{t+3}=C_{t+2}+e_{t+3}=C_{t+1}+e_{t+2}+e_{t+3}.$$

Thus the change in measured consumption from one two-period interval to the next is

$$(10)\quad C_{t+3}-C_{t+1}=C_{t+1}+e_{t+2}+e_{t+3}-C_{t+1}=e_{t+2}+e_{t+3}.$$

The same calculations would yield the previous value of the change in measured consumption,

$$(11)\quad C_{t+1}-C_{t-1}=e_t+e_{t+1}.$$

And so the covariance between successive changes in measured consumption is

$$(12)\quad \mathrm{cov}[(C_{t+3}-C_{t+1}),(C_{t+1}-C_{t-1})]=\mathrm{cov}[(e_{t+2}+e_{t+3}),(e_t+e_{t+1})].$$

Since the e's are uncorrelated with each other, the covariance is zero. Thus measured consumption is a random walk in this case. The amount that $C_{t+1}$ differs from $C_{t-1}$ does not provide any information about what the difference between $C_{t+1}$ and $C_{t+3}$ will be.

## Problem 8.4

The uncertainty about future income – although it does not affect consumption – does affect expected lifetime utility. From equation (8.13) in the text, expected lifetime utility is given by

$$(1)\quad E_1[U]=E_1\left[\sum_{t=1}^{T}\left(C_t-\frac{a}{2}C_t^{2}\right)\right],$$

where $a>0$. This can be rewritten as

$$(2)\quad E_1[U]=\sum_{t=1}^{T}\left(E_1[C_t]-\frac{a}{2}E_1[C_t^{2}]\right).$$

Since the expected value of consumption in all periods after t is equal to $C_1$, or

$$(3)\quad E_1[C_t]=C_1,$$

we can write

$$(4)\quad C_t=C_1+e_t,$$

where $E_1[e_t]=0$ and $\mathrm{var}(e_t)=\sigma_{e_t}^{2}$. Equation (4) holds for all periods and so substituting (4) into (2) yields

$$(5)\quad E_1[U]=\sum_{t=1}^{T}\left(E_1[C_1+e_t]-\frac{a}{2}E_1[(C_1+e_t)^{2}]\right).$$

Since $E_1[C_1]=C_1$ and $E_1[e_t]=0$, this becomes

$$(6)\quad E_1[U]=\sum_{t=1}^{T}\left(C_1-\frac{a}{2}C_1^{2}-\frac{a}{2}E_1[e_t^{2}]\right).$$

Since $E_1[e_t^{2}]=\mathrm{var}(e_t)=\sigma_{e_t}^{2}$, equation (6) can be written as

$$(7)\quad E_1[U]=\sum_{t=1}^{T}\left(C_1-\frac{a}{2}C_1^{2}-\frac{a}{2}\sigma_{e_t}^{2}\right).$$

If $C_t=C_1$ with certainty so that $e_t=0$ and $\mathrm{var}(e_t)=\sigma_{e_t}^{2}=0$, lifetime utility would be

$$(8)\quad U=\sum_{t=1}^{T}\left(C_1-\frac{a}{2}C_1^{2}\right).$$

Since $C_1$ is the same whether or not there is uncertainty, we can see by comparing equations (7) and (8) that if there is uncertainty – so that $\mathrm{var}(e_t)=\sigma_{e_t}^{2}>0$ – expected lifetime utility is lower.

## Problem 8.5

**(a)** Consider the usual experiment of a decrease in consumption by a small (formally, infinitesimal) amount dC in period t. With the CRRA utility function given by

$$(1)\quad u(C_t)=C_t^{1-\theta}/(1-\theta),$$

the marginal utility of consumption in period t is $C_t^{-\theta}$. Thus the change has a utility cost of

$$(2)\quad \text{utility cost}=C_t^{-\theta}\,\mathrm{d}C.$$

The marginal utility of consumption in period t + 1 is $C_{t+1}^{-\theta}$. With a real interest rate of r, the individual gets to consume an additional $(1+r)\mathrm{d}C$ in period t + 1. This has a discounted expected utility benefit of

$$(3)\quad \text{expected utility benefit}=\frac{1}{1+\rho}E_t\left[C_{t+1}^{-\theta}(1+r)\mathrm{d}C\right].$$

If the individual is optimizing, a marginal change of this type does not affect expected utility. This means that the utility cost must equal the expected utility benefit or

$$(4)\quad C_t^{-\theta}=\frac{1+r}{1+\rho}E_t\left[C_{t+1}^{-\theta}\right],$$

where we have (rather informally) canceled the dC's. Equation (4) is the Euler equation.

**(b)** For any variable x, $e^{\ln x}=x$, and so we can write

$$(5)\quad E_t\left[C_{t+1}^{-\theta}\right]=E_t\left[e^{-\theta\ln C_{t+1}}\right].$$

Using the hint in the question—if $x\sim N(\mu,V)$ then $E[e^{x}]=e^{\mu}e^{V/2}$—then since the log of consumption is distributed normally, we have

$$(6)\quad \begin{aligned}E_t\left[C_{t+1}^{-\theta}\right]&=E_t\left[e^{-\theta E_t[\ln C_{t+1}]}e^{\theta^{2}\sigma^{2}/2}\right]\\&=e^{-\theta E_t[\ln C_{t+1}]}e^{\theta^{2}\sigma^{2}/2}.\end{aligned}$$

In the first line, we have used the fact that conditional on time t information, the variance of log consumption is $\sigma^{2}$. In addition, we have written the mean of log consumption in period t + 1, conditional on time t information, as $E_t[\ln C_{t+1}]$. Finally, in the last line we have used the fact that $e^{-\theta E_t[\ln C_{t+1}]}e^{\theta^{2}\sigma^{2}/2}$ is simply a constant.

Substituting equation (6) back into equation (2) and taking the log of both sides yields

$$(7)\quad -\theta\ln C_t=\ln(1+r)-\ln(1+\rho)-\theta E_t[\ln C_{t+1}]+\theta^{2}\sigma^{2}/2.$$

Dividing both sides of equation (7) by $(-\theta)$ leaves us with

$$(8)\quad \ln C_t=E_t[\ln C_{t+1}]+[\ln(1+\rho)-\ln(1+r)]/\theta-\theta\sigma^{2}/2.$$

**(c)** Rearranging equation (8) to solve for $E_t[\ln C_{t+1}]$ gives us

$$(9)\quad E_t[\ln C_{t+1}]=\ln C_t+[\ln(1+r)-\ln(1+\rho)]/\theta+\theta\sigma^{2}/2.$$

Equation (9) implies that consumption is expected to change by the constant amount $[\ln(1+r)-\ln(1+\rho)]/\theta+\theta\sigma^{2}/2$ from one period to the next. Changes in consumption other than this deterministic amount are unpredictable. By the definition of expectations we can write

$$(10)\quad E_t[\ln C_{t+1}]=\ln C_t+[\ln(1+r)-\ln(1+\rho)]/\theta+\theta\sigma^{2}/2+u_{t+1},$$

where the u's have mean zero and are serially uncorrelated. Thus log consumption follows a random walk with drift where $[\ln(1+r)-\ln(1+\rho)]/\theta+\theta\sigma^{2}/2$ is the drift parameter.

**(d)** From equation (9), expected consumption growth is

$$(11)\quad E_t[\ln C_{t+1}-\ln C_t]=[\ln(1+r)-\ln(1+\rho)]/\theta+\theta\sigma^{2}/2.$$

Clearly, a rise in r raises expected consumption growth. We have

$$(12)\quad \frac{\partial E_t[\ln C_{t+1}-\ln C_t]}{\partial r}=\frac{1}{\theta}\frac{1}{(1+r)}>0.$$

Note that the smaller is $\theta$—the bigger is the elasticity of substitution, $1/\theta$—the more that consumption growth increases due to a given increase in the real interest rate.

An increase in $\sigma^{2}$ also increases consumption growth since

$$(13)\quad \frac{\partial E_t[\ln C_{t+1}-\ln C_t]}{\partial\sigma^{2}}=\frac{\theta}{2}>0.$$

It is straightforward to verify that the CRRA utility function has a positive third derivative. From equation (1), $u'(C_t)=C_t^{-\theta}$ and $u''(C_t)=-\theta C_t^{-\theta-1}$. Thus

$$(14)\quad u'''(C_t)=-\theta(-\theta-1)C_t^{-\theta-2}=(\theta^{2}+\theta)C_t^{-\theta-2}>0.$$

So an individual with a CRRA utility function exhibits the precautionary saving behavior explained in Section 8.6. A rise in uncertainty (as measured by $\sigma^{2}$, the variance of log consumption) increases saving and thus expected consumption growth.

## Problem 8.6

**(a)** Substituting the expression for consumption in period t, which is

$$(1)\quad C_t=\frac{r}{1+r}\left[A_t+\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]}{(1+r)^{s}}\right],$$

into the expression for wealth in period t + 1, which is

$$(2)\quad A_{t+1}=(1+r)[A_t+Y_t-C_t],$$

gives us

$$(3)\quad A_{t+1}=(1+r)\left[A_t+Y_t-\frac{r}{1+r}A_t-\frac{r}{1+r}\left(Y_t+\frac{E_t[Y_{t+1}]}{1+r}+\frac{E_t[Y_{t+2}]}{(1+r)^{2}}+\ldots\right)\right].$$

Obtaining a common denominator of $(1+r)$ and then canceling the $(1+r)$'s gives us

$$(4)\quad A_{t+1}=A_t+Y_t-r\left(\frac{E_t[Y_{t+1}]}{1+r}+\frac{E_t[Y_{t+2}]}{(1+r)^{2}}+\ldots\right).$$

Since equation (1) holds in all periods, we can write consumption in period t + 1 as

$$(5)\quad C_{t+1}=\frac{r}{1+r}\left[A_{t+1}+\sum_{s=0}^{\infty}\frac{E_{t+1}[Y_{t+1+s}]}{(1+r)^{s}}\right].$$

Substituting equation (4) into equation (5) yields

$$(6)\quad C_{t+1}=\frac{r}{1+r}\left[A_t+Y_t-r\left(\frac{E_t[Y_{t+1}]}{1+r}+\frac{E_t[Y_{t+2}]}{(1+r)^{2}}+\ldots\right)+\left(E_{t+1}[Y_{t+1}]+\frac{E_{t+1}[Y_{t+2}]}{1+r}+\ldots\right)\right].$$

Taking the expectation, conditional on time t information, of both sides of equation (6) gives us

$$(7)\quad E_t[C_{t+1}]=\frac{r}{1+r}\left[A_t+Y_t-r\left(\frac{E_t[Y_{t+1}]}{1+r}+\frac{E_t[Y_{t+2}]}{(1+r)^{2}}+\ldots\right)+\left(E_t[Y_{t+1}]+\frac{E_t[Y_{t+2}]}{1+r}+\ldots\right)\right],$$

where we have used the law of iterated projections so that for any variable x, $E_t[E_{t+1}[x_{t+2}]]=E_t[x_{t+2}]$. If this did not hold, individuals would be expecting to revise their estimate either upward or downward and thus their original expectation could not have been rational. Collecting terms in equation (7) gives us

$$(8)\quad E_t[C_{t+1}]=\frac{r}{1+r}\left[A_t+Y_t-\left(1-\frac{r}{1+r}\right)E_t[Y_{t+1}]+\left(\frac{1}{1+r}-\frac{r}{(1+r)^{2}}\right)E_t[Y_{t+2}]+\ldots\right],$$

which simplifies to

$$(9)\quad E_t[C_{t+1}]=\frac{r}{1+r}\left[A_t+Y_t+\frac{E_t[Y_{t+1}]}{1+r}+\frac{E_t[Y_{t+2}]}{(1+r)^{2}}+\ldots\right].$$

Using summation notation, and noting that $E_t[Y_t]=Y_t$, we have

$$(10)\quad E_t[C_{t+1}]=\frac{r}{1+r}\left[A_t+\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]}{(1+r)^{s}}\right].$$

The right-hand sides of equations (1) and (10) are equal and thus

$$(11)\quad E_t[C_{t+1}]=C_t.$$

Consumption follows a random walk; changes in consumption are unpredictable.

Since consumption follows a random walk, the best estimate of consumption in any future period is simply the value of consumption in this period. That is, for any $s\ge 0$, we can write

$$(12)\quad E_t[C_{t+s}]=C_t.$$

Using equation (12), we can write the present value of the expected path of consumption as

$$(13)\quad \sum_{s=0}^{\infty}\frac{E_t[C_{t+s}]}{(1+r)^{s}}=\sum_{s=0}^{\infty}\frac{C_t}{(1+r)^{s}}=C_t\sum_{s=0}^{\infty}\frac{1}{(1+r)^{s}}.$$

Since $1/(1+r)<1$, the infinite sum on the right-hand side of (13) converges to $1/[1-1/(1+r)]=(1+r)/r$ and thus

$$(14)\quad \sum_{s=0}^{\infty}\frac{E_t[C_{t+s}]}{(1+r)^{s}}=\frac{1+r}{r}C_t.$$

Substituting equation (1) for $C_t$ into the right-hand side of equation (14) yields

$$(15)\quad \begin{aligned}\sum_{s=0}^{\infty}\frac{E_t[C_{t+s}]}{(1+r)^{s}}&=\frac{1+r}{r}\left[A_t+\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]}{(1+r)^{s}}\right]\\&=A_t+\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]}{(1+r)^{s}}.\end{aligned}$$

Equation (15) states that the present value of the expected path of consumption equals initial wealth plus the present value of the expected path of income.

**(b)** Taking the expected value, as of time t − 1, of both sides of equation (1) yields

$$(16)\quad E_{t-1}[C_t]=\frac{r}{1+r}\left[A_t+\sum_{s=0}^{\infty}\frac{E_{t-1}[Y_{t+s}]}{(1+r)^{s}}\right],$$

where we have used the fact that $A_t=(1+r)[A_{t-1}+Y_{t-1}-C_{t-1}]$ is not uncertain as of t − 1. In addition, we have used the law of iterated projections so that $E_{t-1}[E_t[Y_{t+s}]]=E_{t-1}[Y_{t+s}]$. Subtracting equation (16) from equation (1) gives us the innovation in consumption:

$$(17)\quad C_t-E_{t-1}[C_t]=\frac{r}{1+r}\left[\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]}{(1+r)^{s}}-\sum_{s=0}^{\infty}\frac{E_{t-1}[Y_{t+s}]}{(1+r)^{s}}\right]=\frac{r}{1+r}\left[\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}\right].$$

The innovation in consumption will be fraction $r/(1+r)$ of the present value of the change in expected lifetime income.

The next step is to determine the present value of the change in expected lifetime income. That is, we need to determine

$$(18)\quad \sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}=\left[Y_t-E_{t-1}[Y_t]\right]+\left[\frac{E_t[Y_{t+1}]-E_{t-1}[Y_{t+1}]}{1+r}\right]+\left[\frac{E_t[Y_{t+2}]-E_{t-1}[Y_{t+2}]}{(1+r)^{2}}\right]+\ldots.$$

In what follows, "expected to be higher" means "expected, as of period t, to be higher than it was, as of period t − 1". We are told that $u_t=1$ and thus

$$(19)\quad Y_t-E_{t-1}[Y_t]=1.$$

In period t + 1, since $\Delta Y_{t+1}=\phi\Delta Y_t+u_{t+1}$, the change in $Y_{t+1}$ is expected to be $\phi\Delta Y_t=\phi$ higher. Thus the level of $Y_{t+1}$ is expected to be higher by $1+\phi$. Thus

$$(20)\quad \frac{E_t[Y_{t+1}]-E_{t-1}[Y_{t+1}]}{1+r}=\frac{1+\phi}{1+r}.$$

In period t + 2, since $\Delta Y_{t+2}=\phi\Delta Y_{t+1}+u_{t+2}$, the change in $Y_{t+2}$ is expected to be higher by $\phi\Delta Y_{t+1}=\phi^{2}$. Thus the level of $Y_{t+2}$ is expected to be higher by $1+\phi+\phi^{2}$. Therefore, we have

$$(21)\quad \frac{E_t[Y_{t+2}]-E_{t-1}[Y_{t+2}]}{(1+r)^{2}}=\frac{1+\phi+\phi^{2}}{(1+r)^{2}}.$$

The pattern should be clear. We have

$$(22)\quad \sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}=1+\frac{1+\phi}{1+r}+\frac{1+\phi+\phi^{2}}{(1+r)^{2}}+\frac{1+\phi+\phi^{2}+\phi^{3}}{(1+r)^{3}}+\ldots.$$

Note that this infinite series can be rewritten as

$$(23)\quad \begin{aligned}\sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}&=\left[1+\frac{1}{1+r}+\frac{1}{(1+r)^{2}}+\ldots\right]+\left[\frac{\phi}{1+r}+\frac{\phi}{(1+r)^{2}}+\frac{\phi}{(1+r)^{3}}\right]+\\&\quad\left[\frac{\phi^{2}}{(1+r)^{2}}+\frac{\phi^{2}}{(1+r)^{3}}+\ldots\right]+\ldots.\end{aligned}$$

For ease of notation, define $\gamma\equiv 1/(1+r)$. Then the first sum on the right-hand side of (23) converges to $1/(1-\gamma)$. The second sum converges to $\phi\gamma/(1-\gamma)$. The third sum converges to $\phi^{2}\gamma^{2}/(1-\gamma)$. And so on. Thus equation (23) can be rewritten as

$$(24)\quad \sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}=\frac{1}{1-\gamma}\left[1+\phi\gamma+\phi^{2}\gamma^{2}+\ldots\right]=\frac{1}{(1-\gamma)}\frac{1}{(1-\phi\gamma)}.$$

Using the definition of $\gamma$ to rewrite equation (24) yields

$$(25)\quad \sum_{s=0}^{\infty}\frac{E_t[Y_{t+s}]-E_{t-1}[Y_{t+s}]}{(1+r)^{s}}=\frac{1}{1-[1/(1+r)]}\frac{1}{1-[\phi/(1+r)]}=\frac{(1+r)}{r}\frac{(1+r)}{(1+r-\phi)}.$$

Substituting equation (25) into equation (24) gives us the following change in consumption:

$$(26)\quad C_t-E_{t-1}C_t=\frac{r}{(1+r)}\left[\frac{(1+r)}{r}\frac{(1+r)}{(1+r-\phi)}\right]=\frac{(1+r)}{(1+r-\phi)}.$$

**(c)** The variance of the innovation in consumption is

$$(27)\quad \mathrm{var}(C_t-E_{t-1}[C_t])=\mathrm{var}\left[\frac{(1+r)}{(1+r-\phi)}u_t\right]=\left[\frac{(1+r)}{(1+r-\phi)}\right]^{2}\mathrm{var}(u_t)>\mathrm{var}(u_t).$$

Since $(1+r)/(1+r-\phi)>1$, the variance of the innovation in consumption is greater than the variance of the innovation in income. Intuitively, an innovation to income means that, on average, the consumer will experience further changes in income in the same direction in future periods.

It is not clear whether consumers use saving and borrowing to smooth consumption relative to income. Income is not stationary, so it is not obvious what it means to smooth it.

## Problem 8.7

**(a)** The present value of the lump-sum taxes is $T_1+[T_2/(1+r)]$. The present value of the tax on interest income is $[r/(1+r)]\tau(Y_1-C_1^{0})$, where $\tau$ is the tax rate on interest income. The government must choose $T_1$ and $T_2$ so that these two quantities are equal, or

$$(1)\quad T_1+\frac{T_2}{1+r}=\frac{r}{1+r}\tau(Y_1-C_1^{0}).$$

**(b)** Suppose the new taxes satisfy condition (1). This means that at the point where the individual consumes $C_1^{0}$, she pays the same with the new lump-sum tax as she did with the old tax on interest income. That is, right at $C_1^{0}$, the individual's after-tax lifetime income is the same under both tax schemes. Thus at $C_1^{0}$, the individual has just enough to consume $C_2^{0}$ in the second period under both tax schemes. This means that the new budget line must go through $(C_1^{0},C_2^{0})$ just as the old one did. Since $(C_1^{0},C_2^{0})$ lies right on the new budget line, it is just affordable.

**(c)** First-period consumption must fall. Consider the figure at right. Point E represents the endowment, $(Y_1,Y_2)$. The budget line under the tax on interest income has slope $-[1+(1-\tau)r]$ for $C_1<Y_1$; for $C_1>Y_1$ there is no positive saving and therefore no tax on interest income so that the slope equals $-(1+r)$.

![Figure 8-2](../images/chapter8/fig8-2-tax-on-interest-income-budget-line.png)

*The tax on interest income versus a revenue-neutral lump-sum tax: the taxed budget line has slope $-[1+(1-\tau)r]$ for $C_1<Y_1$ and slope $-(1+r)$ beyond the endowment point E, while the revenue-neutral lump-sum tax shifts the line to one through the initial optimum $(C_1^{0},C_2^{0})$ with slope $-(1+r)$, so the new tangency moves first-period consumption down to $C_1^{\mathrm{NEW}}$ and second-period consumption up to $C_2^{\mathrm{NEW}}$.*

As explained in part (b), the budget line with revenue-neutral, lump-sum taxes goes through the initial optimum consumption bundle, $(C_1^{0},C_2^{0})$. It has slope equal to $-(1+r)$. With saving no longer taxed, then for any $C_1<Y_1$, giving up one unit of period-one consumption yields more units of period-two consumption. Specifically, it yields $(1+r)$ rather than $[1+(1-\tau)r]$. From the figure, we can see that the new tangency must involve lower consumption in the first period.

Intuitively, the government has set the tax rate so that there is no income effect from the change in policy, only a substitution effect. Thus, since the rate of return on saving increases, the individual chooses to save more and consume less in the first period.

## Problem 8.8

**(a)** Consider the following experiment. In period t, the individual reduces consumption by a small (formally, infinitesimal) amount dC and uses the proceeds to purchase stock. Since one unit of stock costs $P_t$, dC will buy the individual $\mathrm{d}C/P_t$ units of stock. This change has a utility cost of dC since utility is linear in consumption.

In period t + 1, the individual will receive $D_{t+1}[\mathrm{d}C/P_t]$ in dividends which she can consume. She can then sell the stock, receiving $P_{t+1}[\mathrm{d}C/P_t]$ which she can also consume. The discounted expected utility benefit of doing this is $E_t[[1/(1+r)][D_{t+1}+P_{t+1}][\mathrm{d}C/P_t]]$. If the individual is optimizing, a marginal change of this type must leave expected utility unchanged. Thus the utility cost must equal the expected utility benefit, or

$$(1)\quad \mathrm{d}C=E_t\left[\left(\frac{1}{1+r}\right)(D_{t+1}+P_{t+1})\frac{\mathrm{d}C}{P_t}\right].$$

Canceling the dC's, which is somewhat informal, and multiplying both sides of the resulting expression by $P_t$ yields

$$(2)\quad P_t=E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right].$$

**(b)** Equation (2) holds in all periods and so we can write

$$(3)\quad P_{t+1}=E_{t+1}\left[\frac{D_{t+2}+P_{t+2}}{1+r}\right].$$

Substituting equation (3) into equation (2) gives us

$$(4)\quad P_t=E_t\left[\frac{D_{t+1}}{1+r}\right]+E_t\left[E_{t+1}\left[\frac{D_{t+2}+P_{t+2}}{(1+r)^{2}}\right]\right].$$

Now we can use the law of iterated projections. For a variable x, $E_t[E_{t+1}[x_{t+2}]]=E_t[x_{t+2}]$. Equation (4) then becomes

$$(5)\quad P_t=E_t\left[\frac{D_{t+1}}{1+r}+\frac{D_{t+2}}{(1+r)^{2}}\right]+E_t\left[\frac{P_{t+2}}{(1+r)^{2}}\right].$$

We could now substitute for $P_{t+2}$ and then $P_{t+3}$ and so on. We would have

$$(6)\quad P_t=E_t\left[\frac{D_{t+1}}{1+r}+\frac{D_{t+2}}{(1+r)^{2}}+\ldots+\frac{D_{t+s}}{(1+r)^{s}}\right]+E_t\left[\frac{P_{t+s}}{(1+r)^{s}}\right].$$

Imposing the no-bubbles condition that $\lim_{s\to\infty}E_t[P_{t+s}/(1+r)^{s}]=0$, we can write $P_t$ as

$$(7)\quad P_t=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right].$$

Equation (7) says that the price of the stock is the present value of the stream of expected future dividends.

## Problem 8.9

**(a)(i)** With the bubble term, the price of the stock in period t is now

$$(1)\quad P_t=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right]+(1+r)^{t}b.$$

We need to see if such a price path satisfies the individual's first-order condition, which is given by

$$(2)\quad P_t=E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right].$$

Specifically, then, we need to see if the right-hand sides of equations (1) and (2) are equivalent. Since equation (1) holds every period, we can write the price of the stock in period t + 1 as

$$(3)\quad P_{t+1}=\sum_{s=1}^{\infty}E_{t+1}\left[\frac{D_{t+1+s}}{(1+r)^{s}}\right]+(1+r)^{t+1}b.$$

Dividing both sides of equation (3) by (1 + r) and then taking the time-t expectation of both sides of the resulting expression gives us

$$(4)\quad E_t\left[\frac{P_{t+1}}{1+r}\right]=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+1+s}}{(1+r)^{s+1}}\right]+(1+r)^{t}b,$$

where we have used the law of iterated projections so that $E_t[E_{t+1}[x_{t+2}]]=E_t[x_{t+2}]$ for any variable x. Now add $E_t[D_{t+1}/(1+r)]$ to both sides of equation (4) to obtain

$$(5)\quad E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right]=E_t\left[\frac{D_{t+1}}{1+r}\right]+\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+1+s}}{(1+r)^{s+1}}\right]+(1+r)^{t}b=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right]+(1+r)^{t}b.$$

Thus the right-hand sides of equations (1) and (2) are equivalent and so the proposed price path satisfies the individual's first-order condition. In this case, consumers are willing to pay more than the present value of the stream of expected future dividends. That is because they anticipate the price of the stock will keep rising so that they can enjoy capital gains that exactly offset the premium they are paying.

**(a)(ii)** If b were negative, then as $t\to\infty$, the bubble term, $(1+r)^{t}b$, would go to minus infinity. Thus the price of the stock would eventually become negative and go to minus infinity. But that is not possible. The stock would never sell for a negative price. The strategy of just holding on to the stock and never selling it would avoid the capital loss from selling at a negative price. Or even more simply, an individual could just throw her stock certificate away rather than sell it for a negative price. Thus b cannot be negative.

**(b)(i)** With this bubble term, the price of the stock in period t is

$$(6)\quad P_t=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right]+q_t,$$

where $q_t$ equals $(1+r)q_{t-1}/\alpha$ with probability $\alpha$ and equals zero with probability $(1-\alpha)$. Again, we need to see if the right-hand side of equation (6) is equivalent to the right-hand side of equation (2), the first-order condition. Since equation (6) holds in every period, we can write the price of the stock in period t + 1 as

$$(7)\quad P_{t+1}=\sum_{s=1}^{\infty}E_{t+1}\left[\frac{D_{t+1+s}}{(1+r)^{s}}\right]+q_{t+1}.$$

Taking the time t expectation of both sides of equation (7) and using the law of iterated projections, we have

$$(8)\quad E_t[P_{t+1}]=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+1+s}}{(1+r)^{s}}\right]+\frac{(1+r)q_t}{\alpha}\alpha+(0)(1-\alpha)=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+1+s}}{(1+r)^{s}}\right]+(1+r)q_t.$$

Dividing both sides of equation (8) by (1 + r) and then adding $E_t[D_{t+1}/(1+r)]$ to both sides of the resulting expression gives us

$$(9)\quad E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right]=E_t\left[\frac{D_{t+1}}{1+r}\right]+\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+1+s}}{(1+r)^{s+1}}\right]+q_t=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right]+q_t.$$

Thus the right-hand sides of equations (6) and (2) are equivalent and so the proposed price path satisfies the individual's first-order condition.

**(b)(ii)** The probability that the bubble has burst by time t + s is the probability that it bursts in t + 1 plus the probability that it bursts in t + 2, given that it did not burst in t + 1, plus the probability that it bursts in t + 3, given that it did not burst in t + 1 or t + 2 and so on. The probability that the bubble bursts in period t + 1 is $(1-\alpha)$. The probability that the bubble bursts in t + 2, given that it did not burst in period t + 1 is given by $\alpha(1-\alpha)$. The probability that the bubble bursts in t + 3, given that it did not burst in periods t + 1 or t + 2 is $\alpha^{2}(1-\alpha)$. And so on, up to the probability that the bubble bursts in period s, given that it has not burst in any previous period, which is $\alpha^{s-1}(1-\alpha)$. Thus the probability that the bubble has burst by time t + s is given by the sum of all these probabilities, or

$$(10)\quad \text{Prob}(\text{burst by }t+s)=(1-\alpha)(1+\alpha+\alpha^{2}+\ldots+\alpha^{s-1}).$$

As we allow s to go to infinity, then since $\alpha<1$, $1+\alpha+\alpha^{2}+\ldots+\alpha^{s-1}$ converges to $1/(1-\alpha)$. Thus the probability that the bubble has burst by time t + s, as s goes to infinity is $(1-\alpha)/(1-\alpha)$ or simply one.

**(c)(i)** The price of the stock in period t, in the absence of bubbles, is given by

$$(11)\quad P_t=\sum_{s=1}^{\infty}E_t\left[\frac{D_{t+s}}{(1+r)^{s}}\right].$$

If dividends follow a random walk, then $E_t[D_{t+s}]=D_t$ for any $s\geq 0$. Since changes in dividends are unpredictable, the best estimate of dividends in any future period is what dividends are today. Thus $P_t$ can be written as

$$(12)\quad P_t=\sum_{s=1}^{\infty}\frac{D_t}{(1+r)^{s}}=D_t\sum_{s=1}^{\infty}\frac{1}{(1+r)^{s}}=D_t\left[\frac{1}{1+r}+\frac{1}{(1+r)^{2}}+\ldots\right].$$

With $1/(1+r)<1$, we have

$$(13)\quad \frac{1}{1+r}+\frac{1}{(1+r)^{2}}+\ldots=\frac{1/(1+r)}{1-[1/(1+r)]}=\frac{1/(1+r)}{r/(1+r)}=\frac{1}{r}.$$

Substituting equation (13) into equation (12) gives us the following price of the stock in period t:

$$(14)\quad P_t=D_t/r.$$

**(c)(ii)** With the bubble term, the price of the stock in period t is given by

$$(15)\quad P_t=(D_t/r)+b_t=(D_t/r)+(1+r)b_{t-1}+ce_t.$$

We need to see if the right-hand side of equation (15) is equivalent to the right-hand side of equation (2), the first-order condition. Since equation (15) holds every period, we can write the price of the stock in period t + 1 as

$$(16)\quad P_{t+1}=(D_{t+1}/r)+(1+r)b_t+ce_{t+1}=[(D_t+e_{t+1})/r]+(1+r)b_t+ce_{t+1},$$

where we have used the fact that $D_{t+1}=D_t+e_{t+1}$. Dividing both sides of equation (16) by (1 + r) and taking the time-t expectation of the resulting expression gives us

$$(17)\quad E_t\left[\frac{P_{t+1}}{1+r}\right]=\frac{D_t}{r(1+r)}+b_t.$$

Adding $E_t[D_{t+1}/(1+r)]$ to both sides of equation (17) gives us

$$(18)\quad E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right]=E_t\left[\frac{D_{t+1}}{1+r}\right]+\frac{D_t}{r(1+r)}+b_t=\frac{rD_t+D_t}{r(1+r)}+b_t=\frac{(1+r)D_t}{r(1+r)}+b_t,$$

and thus finally

$$(19)\quad E_t\left[\frac{D_{t+1}+P_{t+1}}{1+r}\right]=\frac{D_t}{r}+b_t.$$

Therefore, the right-hand sides of equations (15) and (2) are equivalent and thus the first-order condition is satisfied. With this formulation, the innovation to dividends, e, gets built into the bubble. Thus a positive realization of e does not just raise the expected path of dividends, it also raises the path of the bubble and the current price responds to both of these changes. It is in this sense that the price of the stock overreacts to changes in dividends.

## Problem 8.10

**(a)** Suppose the individual reduces her consumption by a small (formally infinitesimal) amount dC in period t. The utility cost of doing this equals the marginal utility of consumption in period t, $1/C_t$, times dC. Thus we have

$$(1)\quad \text{utility cost}=\mathrm{d}C/C_t.$$

This reduction in consumption allows the individual to purchase $\mathrm{d}C/P_t$ trees in period t. In period t + 1, the individual receives the extra output from her additional holdings of trees. She gets to consume an extra $[\mathrm{d}C/P_t]Y_{t+1}$. The individual then sells her additional holdings of trees for $[\mathrm{d}C/P_t]P_{t+1}$ and consumes the proceeds. Thus her total extra consumption in period t + 1 is given by $[\mathrm{d}C/P_t]Y_{t+1}+[\mathrm{d}C/P_t]P_{t+1}$. The marginal utility of consumption in period t + 1 is $1/C_{t+1}$. Thus the expected discounted utility benefit from this action is

$$(2)\quad \text{expected utility benefit}=E_t\left[\frac{1}{1+\rho}\frac{1}{C_{t+1}}\left(\frac{\mathrm{d}C}{P_t}Y_{t+1}+\frac{\mathrm{d}C}{P_t}P_{t+1}\right)\right].$$

If the individual is optimizing, a marginal change of this type must leave expected utility unchanged. This means that the utility cost must equal the expected utility benefit, or

$$(3)\quad \frac{\mathrm{d}C}{C_t}=E_t\left[\frac{1}{1+\rho}\frac{1}{C_{t+1}}\frac{\mathrm{d}C}{P_t}(Y_{t+1}+P_{t+1})\right].$$

Canceling the dC's (which is somewhat informal) gives us

$$(4)\quad \frac{1}{C_t}=E_t\left[\frac{1}{1+\rho}\frac{1}{C_{t+1}}\frac{1}{P_t}(Y_{t+1}+P_{t+1})\right].$$

We can now solve equation (4) for $P_t$ in terms of $Y_t$ and expectations involving $Y_{t+1}$, $P_{t+1}$ and $C_{t+1}$. Note that we can replace $C_t$ with $Y_t$ and that $P_t$ is not uncertain at time t. Using these facts, equation (4) can be rewritten as

$$(5)\quad \frac{1}{Y_t}=\frac{1}{P_t}E_t\left[\frac{1}{1+\rho}\frac{1}{C_{t+1}}(Y_{t+1}+P_{t+1})\right].$$

Solving equation (5) for the price of a tree in period t gives us

$$(6)\quad P_t=\frac{Y_t}{1+\rho}E_t\left[\frac{Y_{t+1}+P_{t+1}}{C_{t+1}}\right].$$

**(b)** Since $C_{t+s}=Y_{t+s}$ for all $s\geq 0$, equation (6) can be written as

$$(7)\quad P_t=\frac{Y_t}{1+\rho}E_t\left[1+\frac{P_{t+1}}{Y_{t+1}}\right]=\frac{Y_t}{1+\rho}+\frac{Y_t}{1+\rho}E_t\left[\frac{P_{t+1}}{Y_{t+1}}\right].$$

Equation (7) holds for all periods and so we can write the price of a tree in period t + 1 as

$$(8)\quad P_{t+1}=\frac{Y_{t+1}}{1+\rho}+\frac{Y_{t+1}}{1+\rho}E_{t+1}\left[\frac{P_{t+2}}{Y_{t+2}}\right].$$

Substituting equation (8) into equation (7) yields

$$(9)\quad P_t=\frac{Y_t}{1+\rho}+\frac{Y_t}{1+\rho}E_t\left[\frac{1}{1+\rho}+\frac{1}{1+\rho}E_{t+1}\left[\frac{P_{t+2}}{Y_{t+2}}\right]\right].$$

Now use the law of iterated projections that states that for any variable x, $E_t[E_{t+1}[x_{t+2}]]=E_t[x_{t+2}]$, to obtain

$$(10)\quad P_t=\frac{Y_t}{1+\rho}+\frac{Y_t}{(1+\rho)^{2}}+\frac{Y_t}{(1+\rho)^{2}}E_t\left[\frac{P_{t+2}}{Y_{t+2}}\right].$$

After repeated substitutions, we will have

$$(11)\quad P_t=\frac{Y_t}{1+\rho}+\frac{Y_t}{(1+\rho)^{2}}+\ldots+\frac{Y_t}{(1+\rho)^{s}}+\frac{Y_t}{(1+\rho)^{s}}E_t\left[\frac{P_{t+s}}{Y_{t+s}}\right].$$

Imposing the no-bubbles condition that $\lim_{s\to\infty}E_t[(P_{t+s}/Y_{t+s})/(1+\rho)^{s}]=0$, the price of a tree in period t can be written as

$$(12)\quad P_t=Y_t\left[\frac{1}{1+\rho}+\frac{1}{(1+\rho)^{2}}+\ldots\right].$$

Since $1/(1+\rho)<1$, the sum converges and we can write

$$(13)\quad P_t=Y_t\left[\frac{1/(1+\rho)}{1-[1/(1+\rho)]}\right]=Y_t\left[\frac{1/(1+\rho)}{\rho/(1+\rho)}\right].$$

Thus, finally, the price of a tree in period t is

$$(14)\quad P_t=Y_t/\rho.$$

**(c)** There are two effects of an increase in the expected value of dividends at some future date. First, at a given marginal utility of consumption, the higher expected dividends increase the attractiveness of owning trees. This tends to raise the current price of a tree. Since consumption equals dividends in this model, however, higher expected dividends in that future period mean higher consumption and lower marginal utility of consumption in that future period. This tends to reduce the attractiveness of owning trees – the tree is going to pay off more in a time when marginal utility is expected to be low – and thus tends to lower the current price of a tree. In the case of logarithmic utility, these two forces exactly offset each other, leaving the current price of a tree unchanged in the face of a rise in expected future dividends.

**(d)** The path of consumption is equivalent to the path of output. Thus if output follows a random walk, so does consumption. But if output does not follow a random walk, then consumption does not either.

## Problem 8.11

**(a)** Suppose the individual reduces her holdings of the good-state asset by a small (formally, infinitesimal) amount $\mathrm{d}A_G$. This change means that if the good state occurs – which it will, with probability 1/2 – the individual loses $\mathrm{d}A_G$ times the marginal utility of consumption in the good state, which is $U'(1)$. Thus

$$(1)\quad \text{expected utility loss}=U'(1)\mathrm{d}A_G/2.$$

Since p represents the relative price of the bad-state asset to the good-state asset, selling $\mathrm{d}A_G$ of the good-state asset allows the individual to purchase $\mathrm{d}A_G/p$ of the bad-state asset. This means that if the bad state occurs – which it will, with probability 1/2 – the individual gains $\mathrm{d}A_G/p$ times the expected marginal utility of consumption in the bad state. Fraction $\lambda$ of the population consumes $1-(\phi/\lambda)$ in the bad state and fraction $(1-\lambda)$ consumes one. Thus the expected marginal utility of consumption in the bad state is $\lambda U'(1-(\phi/\lambda))+(1-\lambda)U'(1)$. Putting all of this together, we have

$$(2)\quad \text{expected utility benefit}=[\mathrm{d}A_G/p][\lambda U'(1-(\phi/\lambda))+(1-\lambda)U'(1)]/2.$$

If the individual is optimizing, this change in holdings of the two assets must leave expected utility unchanged. Thus the expected utility loss must equal the expected utility gain, or

$$(3)\quad U'(1)\mathrm{d}A_G/2=[\mathrm{d}A_G/p][\lambda U'(1-(\phi/\lambda))+(1-\lambda)U'(1)]/2.$$

**(b)** From equation (3), canceling the 1/2's and the $\mathrm{d}A_G$'s (which is somewhat informal), we have

$$(4)\quad U'(1)=[1/p][\lambda U'(1-(\phi/\lambda))+(1-\lambda)U'(1)].$$

Solving equation (4) for p gives us

$$(5)\quad p=\frac{\lambda U'(1-(\phi/\lambda))+(1-\lambda)U'(1)}{U'(1)}.$$

**(c)** The change in the equilibrium relative price of the bad-state asset to the good-state asset due to a change in $\lambda$ is

$$(6)\quad \frac{\partial p}{\partial\lambda}=U'(1-(\phi/\lambda))+\lambda U''(1-(\phi/\lambda))(\phi/\lambda^{2})-U'(1),$$

which simplifies to

$$(7)\quad \frac{\partial p}{\partial\lambda}=U'(1-(\phi/\lambda))-U'(1)+U''(1-(\phi/\lambda))(\phi/\lambda).$$

**(d)** If utility is quadratic, then $U'(C)$ is a linear function of C since $U''(C)$ is a constant. See the figure at right. We can calculate the slope of the $U'(C)$ line as

$$(8)\quad \text{slope}=\frac{U'(1-(\phi/\lambda))-U'(1)}{1-(\phi/\lambda)-1},$$

or

$$(9)\quad \text{slope}=\frac{U'(1-(\phi/\lambda))-U'(1)}{-\phi/\lambda}.$$

![Figure 8-3](../images/chapter8/fig8-3-imperfect-information-slope-of-marginal-utility-line.png)

*The $U'(C)$ line when utility is quadratic: marginal utility is linear in C, so the straight line through $\left[1-(\phi/\lambda),U'(1-\phi/\lambda)\right]$ and $\left[1,U'(1)\right]$ has slope $U''(1-\phi/\lambda)$, the constant slope of the whole line.*

We also know that the slope of this line is $U''(C)$ at any value of C and in particular it equals $U''(1-(\phi/\lambda))$. Equating these two expressions for the slope gives us

$$(10)\quad \frac{U'(1-(\phi/\lambda))-U'(1)}{-\phi/\lambda}=U''(1-(\phi/\lambda)),$$

and hence

$$(11)\quad U'(1-(\phi/\lambda))-U'(1)+(\phi/\lambda)U''(1-(\phi/\lambda))=0.$$

The left-hand side of equation (11) is $\partial p/\partial\lambda$ and thus it equals zero as required. With quadratic utility, a marginal change in the concentration of aggregate shocks has no effect on the relative price of the bad-state asset to the good-state asset.

**(e)** If $U'''(\bullet)>0$ everywhere, then $U'(C)$ is a convex function of C; $U''(C)$ rises, or becomes less negative, as C rises. Just as in part (d), we can draw in a straight line that goes through $[1-\phi/\lambda,U'(1-\phi/\lambda)]$ as well as $[1,U'(1)]$. Again, the line will have slope equal to

$$\text{slope}=\frac{U'(1-(\phi/\lambda))-U'(1)}{-\phi/\lambda}.$$

![Figure 8-4](../images/chapter8/fig8-4-convex-marginal-utility-and-the-slope-line.png)

*The $U'(C)$ curve when $U'''(\bullet)$ is everywhere positive: marginal utility is convex in C, so the straight line through $\left[1-(\phi/\lambda),U'(1-\phi/\lambda)\right]$ and $\left[1,U'(1)\right]$ is flatter (less negative) than the curve at $1-\phi/\lambda$.*

However, from the figure, we can see that the slope of this line is less negative, or greater, than the slope of $U'(C)$ at $1-(\phi/\lambda)$, which is $U''(1-(\phi/\lambda))$. That is, we have

$$(12)\quad \frac{U'(1-(\phi/\lambda))-U'(1)}{-\phi/\lambda}>U''(1-(\phi/\lambda)),$$

or simply

$$(13)\quad U'(1-(\phi/\lambda))-U'(1)+(\phi/\lambda)U''(1-(\phi/\lambda))<0.$$

The left-hand side of equation (13) is $\partial p/\partial\lambda$ and thus $\partial p/\partial\lambda<0$. If $U'''(\bullet)$ is everywhere positive, a fall in $\lambda$ causes p to rise. That is, a marginal increase in the concentration of the aggregate shock – a fall in $\lambda$ – causes the relative price of the bad-state asset to the good-state asset to rise.

## Problem 8.12

**(a)** The change in purchases in period t, $\mathrm{d}X_t$, must leave the present value of spending unchanged, so that

$$(1)\quad \mathrm{d}X_t+\mathrm{d}X_{t+1}+\mathrm{d}X_{t+2}=0.$$

In addition, it must leave consumption in period t + 2 unchanged, or

$$(2)\quad (1-\delta)^{2}\mathrm{d}X_t+(1-\delta)\mathrm{d}X_{t+1}+\mathrm{d}X_{t+2}=0.$$

To see why equation (2) must hold, note that we can write the change in $C_t$ as $\mathrm{d}C_t=\mathrm{d}X_t$. The change in $C_{t+1}$ is $\mathrm{d}C_{t+1}=(1-\rho)\mathrm{d}C_t+\mathrm{d}X_{t+1}$ or substituting for $\mathrm{d}C_t$, we have $\mathrm{d}C_{t+1}=(1-\rho)\mathrm{d}X_t+\mathrm{d}X_{t+1}$. The change in $C_{t+2}$ is $\mathrm{d}C_{t+2}=(1-\delta)\mathrm{d}C_{t+1}+\mathrm{d}X_{t+2}$ or substituting for $\mathrm{d}C_{t+1}$, we have $\mathrm{d}C_{t+2}=(1-\delta)^{2}\mathrm{d}X_t+(1-\delta)\mathrm{d}X_{t+1}+\mathrm{d}X_{t+2}$. Thus if $C_{t+2}$ is not to change, equation (2) must hold.

Thus we have two equations in two unknowns. Solving equation (1) for $\mathrm{d}X_{t+2}$ gives us

$$(3)\quad \mathrm{d}X_{t+2}=-\mathrm{d}X_t-\mathrm{d}X_{t+1}.$$

Substituting equation (3) into equation (2) yields

$$(4)\quad (1-\delta)^{2}\mathrm{d}X_t+(1-\delta)\mathrm{d}X_{t+1}-\mathrm{d}X_t-\mathrm{d}X_{t+1}=0.$$

Expanding and collecting terms gives us

$$(5)\quad \mathrm{d}X_t[1-2\delta+\delta^{2}-1]+[1-\delta-1]\mathrm{d}X_{t+1}=0,$$

and thus

$$(6)\quad \mathrm{d}X_{t+1}=(\delta-2)\mathrm{d}X_t.$$

Substituting equation (6) into equation (3) yields

$$(7)\quad \mathrm{d}X_{t+2}=-\mathrm{d}X_t-(\delta-2)\mathrm{d}X_t,$$

and thus

$$(8)\quad \mathrm{d}X_{t+2}=(1-\delta)\mathrm{d}X_t.$$

**(b)** Since $C_t=(1-\delta)C_{t-1}+X_t$, then

$$(9)\quad \mathrm{d}C_t=\mathrm{d}X_t.$$

Since $C_{t+1}=(1-\delta)C_t+X_{t+1}$, then

$$(10)\quad \mathrm{d}C_{t+1}=(1-\delta)\mathrm{d}C_t+\mathrm{d}X_{t+1}.$$

Substituting equations (9) and (6) into equation (10) gives us

$$(11)\quad \mathrm{d}C_{t+1}=(1-\delta)\mathrm{d}X_t+(\delta-2)\mathrm{d}X_t=-\mathrm{d}X_t.$$

Since only $C_t$ and $C_{t+1}$ are changed – $C_{t+2}$ is unchanged by construction – we only need to look at expected utility in periods t and t + 1. Since instantaneous utility is quadratic, the marginal utility of consumption in period t is $1-aC_t$. Thus the change in utility in period t is $(1-aC_t)(\mathrm{d}X_t)$. The marginal utility of consumption in period t + 1 is given by $1-aC_{t+1}$. Since $\mathrm{d}C_{t+1}=-\mathrm{d}X_t$, the change in expected utility in period t + 1 is the expected value of $(1-aC_{t+1})(-\mathrm{d}X_t)$.

**(c)** For this change in expected utility to be zero – as it must be, if the individual is optimizing – we require

$$(12)\quad (1-aC_t)(\mathrm{d}X_t)+\text{expected value of }[(1-aC_{t+1})(-\mathrm{d}X_t)]=0.$$

Canceling the $\mathrm{d}X_t$'s (which is somewhat informal), subtracting one from both sides and then dividing both sides by $(-a)$ yields

$$(13)\quad \text{expected value of }C_{t+1}=C_t.$$

Thus consumption follows a random walk since changes in consumption are unpredictable. The best estimate of consumption in period t + 1 is simply what consumption equals this period.

**(d)** Rearranging $C_t=(1-\delta)C_{t-1}+X_t$ to solve for $X_t$ gives us

$$(14)\quad X_t=C_t-(1-\delta)C_{t-1}.$$

Equation (14) holds for all periods and so we can write

$$(15)\quad X_{t-1}=C_{t-1}-(1-\delta)C_{t-2}.$$

Subtracting equation (15) from equation (14) gives us

$$(16)\quad X_t-X_{t-1}=C_t-(1-\delta)C_{t-1}-C_{t-1}+(1-\delta)C_{t-2},$$

which implies

$$(17)\quad X_t-X_{t-1}=(C_t-C_{t-1})-(1-\delta)(C_{t-1}-C_{t-2}).$$

Since consumption is a random walk, we can write

$$(18)\quad C_t=C_{t-1}+u_t,$$

where $u_t$ is a variable whose expectation as of $t-1$ is zero. Using equation (18), and the fact that (18) holds in all periods, equation (17) can be rewritten as

$$(19)\quad X_t-X_{t-1}=u_t-(1-\delta)u_{t-1}.$$

Equation (19) states that the change in purchases from $t-1$ to t has a predictable component, a component that is known as of $t-1$, which is $u_{t-1}$, the innovation to consumption in period $t-1$. Thus purchases of durable goods will not follow a random walk.

As explained in Section 8.2, any change in expected lifetime resources is spread out equally among consumption in each remaining period of the individual's life. Although we are simplifying by using a discount rate of zero, the basic ideas are general.

Now suppose that in period $t-1$, the individual's estimate of lifetime resources changes in such a way that $C_{t-1}$ is one unit higher than $C_{t-2}$, that is, $u_{t-1}=1$. This also means that expected consumption in all future periods is one unit higher than it used to be. To get $C_{t-1}$ up by one, purchases in period $t-1$ must be one higher than they were expected to be. But now look at the change in purchases from $t-1$ to t. From equation (19), the expectation (as of period $t-1$) of the change in purchases from $t-1$ to t is $-(1-\delta)$, since $u_{t-1}$ is assumed to equal one.

Intuitively, some of the new goods purchased in period $t-1$ will still be around in period t. Thus to keep expected consumption in period t at the new higher path, one higher than it was before, it is not expected to be necessary to buy one unit of goods all over again. The individual only has to purchase enough to replace the fraction of the extra $t-1$ purchases that depreciated, which is fraction $\delta$. Thus purchases in period t are expected to be less than purchases in $t-1$. Specifically, they are expected to be lower by the amount that does not depreciate, which is $(1-\delta)$. Thus, as of period $t-1$, part of the change in purchases between $t-1$ and t is predictable and thus purchases do not follow a random walk.

Now consider what happens if $\delta=0$, the case of no depreciation. Then from equation (19), the expectation (as of period $t-1$) of the change in purchases from $t-1$ to t is $-1$. Now all of the new goods purchased in period $t-1$ will still be around in period t. Thus to keep expected consumption at its new higher path, one higher than it was before, it is not expected to be necessary to purchase anything new in period t. Thus purchases are expected to fall by the whole amount of the innovation in purchases the previous period.

## Problem 8.13

**(a)(i)** Suppose $Z_{it}=C_{t-1}^{\phi}$, where $\phi\in[0,1]$ so the reference level of consumption is aggregate consumption in the previous period, which an individual takes as given. To find the Euler equation using the perturbation approach, we know that

$$(1)\quad U'(C_{it})\mathrm{d}C=[1/(1+\rho)](1+r)U'(C_{i,t+1})\mathrm{d}C.$$

Using the utility function to find the marginal utilities in periods t and t+1 gives us

$$(2)\quad \left(\frac{C_{it}}{Z_{it}}\right)^{-\theta}\frac{1}{Z_{it}}=\frac{1+r}{1+\rho}\left(\frac{C_{i,t+1}}{Z_{i,t+1}}\right)^{-\theta}\frac{1}{Z_{i,t+1}},$$

which simplifies to

$$(3)\quad \left(\frac{C_{it}}{Z_{it}}\right)^{-\theta}\frac{Z_{i,t+1}}{Z_{it}}=\frac{1+r}{1+\rho}\left(\frac{C_{i,t+1}}{Z_{i,t+1}}\right)^{-\theta}.$$

Solving for the ratio of consumption in the two periods yields

$$(4)\quad \frac{C_{i,t+1}}{C_{it}}=\left(\frac{1+r}{1+\rho}\right)^{\frac{1}{\theta}}\left(\frac{Z_{i,t+1}}{Z_{it}}\right)^{\frac{\theta-1}{\theta}}.$$

Substituting the assumption that $Z_{it}=C_{t-1}^{\phi}$ gives us

$$(5)\quad \frac{C_{i,t+1}}{C_{it}}=\left(\frac{1+r}{1+\rho}\right)^{\frac{1}{\theta}}\left(\frac{C_{t}}{C_{t-1}}\right)^{\phi\frac{\theta-1}{\theta}}.$$

**(a)(ii)** We know that in equilibrium $C_t=C_{it}$ for all t. Substituting this into our Euler equation yields

$$(6)\quad \frac{C_{t+1}}{C_{t}}=\left(\frac{1+r}{1+\rho}\right)^{\frac{1}{\theta}}\left(\frac{C_{t}}{C_{t-1}}\right)^{\phi\frac{\theta-1}{\theta}}.$$

Taking logs gives us

$$(7)\quad \ln C_{t+1}-\ln C_{t}=\frac{1}{\theta}[\ln(1+r)-\ln(1+\rho)]+\frac{\theta-1}{\theta}\phi[\ln C_{t}-\ln C_{t-1}].$$

When $\theta=1$ so that we have log utility, the growth rate of consumption is thus given by

$$(8)\quad \ln C_{t+1}-\ln C_{t}=\ln(1+r)-\ln(1+\rho).$$

Note that for small values of x, we can use the approximation that $\ln(1+x)\cong x$ allowing us to write

$$(9)\quad \ln C_{t+1}-\ln C_{t}\cong r-\rho.$$

With log utility, consumption growth depends only on the interest rate and the rate of time preference; habit formation does not affect the behavior of consumption. In the utility function, the individual's consumption choice and the reference level of consumption are separable. The reference level does not affect the individual's marginal utility of consumption because she assumes her choice of consumption does not affect the reference level and so the reference level does not impact the individual's choice of consumption. In contrast, when $\theta>1$, the marginal utility of consumption is affected by the reference level of consumption, which is aggregate consumption in the previous period. If the individual chooses to consume less today, the utility cost depends on aggregate consumption yesterday. The utility benefit of consuming more tomorrow then depends on aggregate consumption today. From equation (8) we can see that the implication is that consumption growth this period depends positively on consumption growth last period.

**(b)(i)** Suppose $Z_t=C_{i,t-1}$ so that $\phi=1$ and the reference level of consumption is determined by the individual's own level of past consumption so individuals internalize their habit. Individuals maximize

$$(12)\quad U=\sum_{t=1}^{T}\left(\frac{1}{1+\rho}\right)^{t}\frac{1}{1-\theta}\left(\frac{C_{it}}{C_{i,t-1}}\right)^{1-\theta}.$$

The perturbation method would then imply the marginal utility lost today by giving up a small amount of consumption would equal the discounted marginal utility gain of increasing consumption tomorrow by (1 + r) times the small change in consumption or

$$(13)\quad U'(C_{it})\mathrm{d}C=[1/(1+\rho)](1+r)U'(C_{i,t+1})\mathrm{d}C.$$

Since consumption today affects both utility today and utility tomorrow (through habit formation), the marginal utility loss in period t is given by

$$(14)\quad U'(C_{it})=\left(\frac{C_{it}}{C_{i,t-1}}\right)^{-\theta}\frac{1}{C_{i,t-1}}+\frac{1}{1+\rho}\left(\frac{C_{i,t+1}}{C_{it}}\right)^{-\theta}\left(-\frac{C_{i,t+1}}{C_{it}^{2}}\right),$$

which simplifies to

$$(15)\quad U'(C_{it})=\left(\frac{C_{it}}{C_{i,t-1}}\right)^{-\theta}\frac{1}{C_{i,t-1}}-\frac{1}{1+\rho}\left(\frac{C_{i,t+1}}{C_{it}}\right)^{1-\theta}\left(\frac{1}{C_{it}}\right).$$

Similarly, the marginal utility gain in period t + 1 is given by

$$(16)\quad U'(C_{i,t+1})=\left(\frac{C_{i,t+1}}{C_{it}}\right)^{-\theta}\frac{1}{C_{it}}-\frac{1}{1+\rho}\left(\frac{C_{i,t+2}}{C_{i,t+1}}\right)^{1-\theta}\left(\frac{1}{C_{i,t+1}}\right).$$

The Euler equation is then

$$(17)\quad \left[\left(\frac{C_{it}}{C_{i,t-1}}\right)^{-\theta}\frac{C_{it}}{C_{i,t-1}}-\frac{1}{1+\rho}\left(\frac{C_{i,t+1}}{C_{it}}\right)^{1-\theta}\right]\frac{1}{C_{it}}=\frac{1+r}{1+\rho}\left[\left(\frac{C_{i,t+1}}{C_{it}}\right)^{-\theta}\frac{C_{i,t+1}}{C_{it}}-\frac{1}{1+\rho}\left(\frac{C_{i,t+2}}{C_{i,t+1}}\right)^{1-\theta}\right]\frac{1}{C_{i,t+1}},$$

which simplifies to

$$(18)\quad \left[\left(\frac{C_{it}}{C_{i,t-1}}\right)^{1-\theta}-\frac{1}{1+\rho}\left(\frac{C_{i,t+1}}{C_{it}}\right)^{1-\theta}\right]\frac{C_{i,t+1}}{C_{it}}=\frac{1+r}{1+\rho}\left[\left(\frac{C_{i,t+1}}{C_{it}}\right)^{1-\theta}-\frac{1}{1+\rho}\left(\frac{C_{i,t+2}}{C_{i,t+1}}\right)^{1-\theta}\right].$$

**(b)(ii)** Let $g_t\equiv(C_t/C_{t-1})-1$ denote consumption growth from t − 1 to t. Assuming consumption growth is close to zero, we can approximate expressions of the form $(C_t/C_{t-1})^{\gamma}$ with $1+\gamma g_t$, and since we are assuming that r = ρ = 0, expression (18) becomes

$$(19)\quad \{[1+(1-\theta)g_t]-[1+(1-\theta)g_{t+1}]\}(1+g_{t+1})\cong[1+(1-\theta)g_{t+1}]-[1+(1-\theta)g_{t+2}].$$

After rearranging the terms we obtain

$$(20)\quad (1-\theta)(g_t-g_{t+1})(1+g_{t+1})\cong(1-\theta)(g_{t+1}-g_{t+2}).$$

Multiplying both sides by -1/(1 − θ), we arrive at

$$(21)\quad (g_{t+2}-g_{t+1})\cong(g_{t+1}-g_t)(1+g_{t+1}).$$

Finally, assuming consumption growth is small, we can ignore the interaction term (g_{t+1} − g_t)g_{t+1} leaving us with

$$(22)\quad (g_{t+2}-g_{t+1})\cong(g_{t+1}-g_t)$$

In this model, the change in the growth rate of consumption between successive periods is (approximately) equal and so the growth rate of consumption increases over time. To smooth marginal utilities of consumption across time, since there is a habit term that agents internalize, they must have an increasing consumption growth rate. This allows them to keep up with the habit and thus attain constant marginal utilities.

## Problem 8.14

**(a)** Taking the derivative of the instantaneous utility function,

$$(1)\quad u(C)=-e^{-\gamma C}$$

with respect to C gives us

$$(2)\quad u'(C)=-e^{-\gamma C}(-\gamma)=\gamma e^{-\gamma C}.$$

The second derivative is given by

$$(3)\quad u''(C)=\gamma e^{-\gamma C}(-\gamma)=-\gamma^{2}e^{-\gamma C}.$$

The third derivative is

$$(4)\quad u'''(C)=-\gamma^{2}e^{-\gamma C}(-\gamma)=\gamma^{3}e^{-\gamma C}>0.$$

The third derivative is positive since $\gamma>0$ and the exponential function is everywhere positive. Thus the constant-absolute-risk-aversion utility function implies the precautionary-saving behavior described in Section 8.6.

**(b)** Solving the individual's lifetime budget constraint for second-period consumption gives us

$$(5)\quad C_2=Y_1+Y_2-C_1.$$

Substituting equation (5) into the two-period utility function yields

$$(6)\quad U=-e^{-\gamma C_1}-e^{-\gamma(Y_1+Y_2-C_1)}=-e^{-\gamma C_1}-e^{-\gamma Y_1}e^{-\gamma Y_2}e^{\gamma C_1}.$$

Since only $Y_2$ is uncertain, the expected value of lifetime utility is given by

$$(7)\quad E[U]=-e^{-\gamma C_1}-e^{-\gamma Y_1}e^{\gamma C_1}E[e^{-\gamma Y_2}].$$

We are told that $Y_2\sim N(\bar{Y}_2,\sigma^{2})$ and so $-\gamma Y_2\sim N(-\gamma\bar{Y}_2,\gamma^{2}\sigma^{2})$. Using the hint in Problem 8.5, part (b) that states that if a variable x is normally distributed with mean $\mu$ and variance V, $E[e^{x}]=e^{\mu}e^{V/2}$, we can write

$$(8)\quad E[e^{-\gamma Y_2}]=e^{-\gamma\bar{Y}_2}e^{\gamma^{2}\sigma^{2}/2}.$$

Substituting equation (8) into equation (7) yields

$$(9)\quad E[U]=-e^{-\gamma C_1}-e^{-\gamma Y_1}e^{\gamma C_1}e^{-\gamma\bar{Y}_2}e^{\gamma^{2}\sigma^{2}/2}.$$

Equation (9) gives the individual's expected lifetime utility as a function of $C_1$ and the exogenous parameters $Y_1$, $\bar{Y}_2$, $\sigma^{2}$, and $\gamma$.

**(c)** The individual chooses $C_1$ in order to maximize expected lifetime utility as given by equation (9). The first-order condition is

$$(10)\quad \frac{\partial E[U]}{\partial C_1}=-e^{-\gamma C_1}(-\gamma)-e^{-\gamma Y_1}e^{\gamma C_1}e^{-\gamma\bar{Y}_2}e^{\gamma^{2}\sigma^{2}/2}(\gamma)=0.$$

This simplifies to

$$(11)\quad e^{-\gamma C_1}=e^{-\gamma Y_1}e^{\gamma C_1}e^{-\gamma\bar{Y}_2}e^{\gamma^{2}\sigma^{2}/2}.$$

Taking the natural logarithm of both sides of equation (11) gives us

$$(12)\quad -\gamma C_1=-\gamma Y_1+\gamma C_1-\gamma\bar{Y}_2+\gamma^{2}\sigma^{2}/2.$$

Dividing both sides of equation (12) by $\gamma$ and then subtracting $C_1$ from both sides yields

$$(13)\quad -2C_1=-Y_1-\bar{Y}_2+\gamma\sigma^{2}/2.$$

The optimal choice of $C_1$ is thus given by

$$(14)\quad C_1=\frac{Y_1+\bar{Y}_2}{2}-\frac{\gamma\sigma^{2}}{4}.$$

If there is no uncertainty so that $\sigma^{2}=0$ and thus $Y_2=\bar{Y}_2$ with certainty, first-period consumption is given by

$$(15)\quad C_1=\frac{Y_1+\bar{Y}_2}{2}.$$

In this case, the individual simply consumes half of lifetime income in the first period (recall that the interest rate is zero and the individual has no initial wealth). To see how an increase in uncertainty affects first-period consumption, take the derivative of $C_1$ with respect to $\sigma^{2}$:

$$(16)\quad \frac{\partial C_1}{\partial\sigma^{2}}=-\frac{\gamma}{4}<0.$$

An increase in uncertainty lowers first-period consumption and thus increases saving. As expected, the individual undertakes precautionary saving in the face of uncertainty.

## Problem 8.15

**(a)(i)** Under commitment, the individual chooses $c_1$, $c_2$, and $c_3$ to maximize

$$(1)\quad U_1=\ln c_1+\delta\ln c_2+\delta\ln c_3,$$

where $0<\delta<1$. With a real interest rate of zero and wealth of W, the individual's consumption choices must satisfy $c_1+c_2+c_3=W$. We can solve an unconstrained optimization; $c_3=W-c_1-c_2$ can be substituted into equation (1) yielding

$$(2)\quad U_1=\ln c_1+\delta\ln c_2+\delta\ln(W-c_1-c_2).$$

Thus the individual chooses $c_1$ and $c_2$ to maximize (2) with $c_3$ determined by $c_3=W-c_1-c_2$. The first-order conditions are

$$(3)\quad \frac{\partial U_1}{\partial c_1}=\frac{1}{c_1}-\frac{\delta}{W-c_1-c_2}=0,\ \text{and}$$

$$(4)\quad \frac{\partial U_1}{\partial c_2}=\frac{\delta}{c_2}-\frac{\delta}{W-c_1-c_2}=0.$$

From equation (3) we have

$$(5)\quad \delta c_1=W-c_1-c_2,$$

or

$$(6)\quad (1+\delta)c_1=W-c_2,$$

and thus

$$(7)\quad c_1=\frac{W-c_2}{1+\delta}.$$

From equation (4) we have

$$(8)\quad c_2=W-c_1-c_2,$$

or simply

$$(9)\quad c_2=(W-c_1)/2.$$

Substituting equation (9) into equation (7) yields

$$(10)\quad c_1=\frac{1}{1+\delta}\left[W-\frac{W-c_1}{2}\right]=\frac{W+c_1}{2(1+\delta)}.$$

Solving for $c_1$ gives us

$$(11)\quad c_1[2(1+\delta)-1]=W,$$

or simply

$$(12)\quad c_1=\frac{W}{1+2\delta}.$$

Equation (12) gives the individual's optimal choice of first-period consumption under commitment. To solve for second-period consumption, substitute equation (12) into (9):

$$(13)\quad c_2=\frac{1}{2}\left(W-\frac{W}{1+2\delta}\right)=\frac{W}{1+2\delta}\left(\frac{1+2\delta-1}{2}\right),$$

which simplifies to

$$(14)\quad c_2=\frac{\delta W}{1+2\delta}.$$

It should be clear from the first-period objective function that $c_2$ and $c_3$ will be equal but to verify this, substitute equations (12) and (14) into the constraint, $c_3=W-c_1-c_2$, to obtain

$$(15)\quad c_3=W-\frac{W}{1+2\delta}-\frac{\delta W}{1+2\delta}=\frac{W+2\delta W-W-\delta W}{1+2\delta},$$

which simplifies to

$$(16)\quad c_3=\frac{\delta W}{1+2\delta}.$$

**(a)(ii)** In period 2, the individual chooses $c_2$ taking her choice of $c_1$ – which was made last period – as given and with the constraint that $c_3=W-c_1-c_2$. Thus the individual chooses $c_2$ to maximize

$$(17)\quad U_2=\ln c_2+\delta\ln[W-c_1-c_2].$$

The first-order condition is given by

$$(18)\quad \frac{\partial U_2}{\partial c_2}=\frac{1}{c_2}-\frac{\delta}{W-c_1-c_2}=0.$$

Solving for $c_2$ as a function of W and $c_1$ yields

$$(19)\quad \delta c_2=W-c_1-c_2,$$

or simply

$$(20)\quad c_2=\frac{W-c_1}{1+\delta}.$$

This means that third-period consumption as a function of W and the choice of $c_1$ is given by

$$(21)\quad c_3=W-c_1-\frac{W-c_1}{1+\delta}=\frac{(1+\delta)(W-c_1)-(W-c_1)}{1+\delta},$$

or simply

$$(22)\quad c_3=\frac{\delta(W-c_1)}{1+\delta}.$$

The individual chooses $c_1$ in period 1 just as she did under commitment since she (wrongly) believes she will choose $c_2$ in the same way as under commitment. Thus, again we have

$$(23)\quad c_1=\frac{W}{1+2\delta}.$$

Substituting equation (23) into equation (20) yields

$$(24)\quad c_2=\frac{1}{1+\delta}\left[W-\frac{W}{1+2\delta}\right]=\frac{W}{1+\delta}\left[\frac{1+2\delta-1}{1+2\delta}\right],$$

or simply

$$(25)\quad c_2=\frac{2\delta W}{(1+\delta)(1+2\delta)}.$$

Finally, we can obtain third-period consumption by substituting equation (23) into equation (22):

$$(26)\quad c_3=\frac{\delta}{1+\delta}\left[W-\frac{W}{1+2\delta}\right]=\frac{\delta}{1+\delta}\left[\frac{2\delta W}{1+2\delta}\right],$$

or simply

$$(27)\quad c_3=\frac{2\delta^{2}W}{(1+\delta)(1+2\delta)}.$$

**(a)(iii)** Now, in period 1, the individual chooses $c_1$ realizing that her choices of $c_2$ and $c_3$ – which will be functions of her choice of $c_1$ – will be given by equations (20) and (22). Thus we can substitute (20) and (22) into the period-1 objective function:

$$(28)\quad U=\ln c_1+\delta\left[\ln\left(\frac{W-c_1}{1+\delta}\right)\right]+\delta\left[\ln\left(\frac{\delta(W-c_1)}{1+\delta}\right)\right].$$

The first-order condition for the optimal choice of period-1 consumption is

$$(29)\quad \frac{\partial U}{\partial c_1}=\frac{1}{c_1}+\delta\left[\frac{-1}{W-c_1}\right]+\delta\left[\frac{-1}{W-c_1}\right]=0,$$

which simplifies to

$$(30)\quad \frac{1}{c_1}=\frac{2\delta}{W-c_1}.$$

Solving for $c_1$ yields

$$(31)\quad 2\delta c_1=W-c_1,$$

or simply

$$(32)\quad c_1=\frac{W}{1+2\delta}.$$

Note that the choice of period-1 consumption is the same here as it was under "naïveté". Since $c_2$ and $c_3$ will be chosen the same way as under "naïveté", they will be the same also and are once again given by equations (25) and (27).

**(b)(i)** The individual's preferences are time-inconsistent because the optimal choice of period-2 consumption that is made in the first period is no longer the optimal choice once period 2 actually arrives. This is illustrated by the fact that if the individual does not commit to period-2 consumption in the first period, then when period 2 arrives she chooses

$$(25)\quad c_2=\frac{2\delta W}{(1+\delta)(1+2\delta)},$$

rather than the choice she had originally made in the first period, which was

$$(14)\quad c_2=\frac{\delta W}{1+2\delta}.$$

And, in fact, since $2/(1+\delta)>1$, she chooses a higher value of period-2 consumption once period 2 actually arrives.

We can see from the period-1 objective function that in the first period the individual is indifferent between period-2 and period-3 consumption; they are both discounted by δ. But when period 2 actually occurs, we can see from the period-2 objective function that the individual then prefers period-2 consumption over period-3 consumption.

**(b)(ii)** The key to the result that sophistication does not affect behavior is the assumption of log utility. The intuition behind this result is very similar to the intuition behind the version of the Tabellini-Alesina model with logarithmic utility that is presented in Section 13.5.

Think of a sophisticated individual contemplating a marginal decrease in $c_1$, relative to what a naive individual would do. The naive individual believes she will allocate the increase in saving equally between $c_2$ and $c_3$ and that marginal utility will be the same in the two future periods. The sophisticated individual realizes that she will, in fact, devote most of the increase in saving to $c_2$ and that $c_2$ will be high. The individual does not particularly value $c_2$ thus marginal utility in period 2 will be low. This tends to make the increase in saving look relatively less attractive to the sophisticated individual than to the naive individual.

But the sophisticated individual also realizes that some of the increase in saving will be devoted to $c_3$, which will be low. The individual values $c_3$ as much as $c_2$ and thus marginal utility will be high in period 3. This tends to make the increase in saving look relatively more attractive to the sophisticated individual than to the naive individual.

With log utility, these two effects exactly offset each other. With a general utility function, a sophisticated individual can consume either more or less in the first period than a naive individual.

## Problem 8.16

**(a)** The first iteration of the value function is $\ln(x)$ because our initial guess was $V^0(x)=0$. Therefore, the Bellman Equation for $V^1(x)$ is

$$(1)\quad V^1(x)=\max_{c\le x}u(c)+0,$$

subject to $x'=R(x-c)+y'$. This function is maximized when $x=c$, which gives $V^1(x)=u(x)=\ln(x)$.

**(b)** See Sections I and II of the MATLAB code at the end of this chapter and the figure below.

![Figure 8-5](../images/chapter8/fig8-5-value-function-under-income-shocks.png)

*Value function produced by the grid-search iteration: it rises steeply at low levels of current resources and then flattens out, approaching an asymptote a little below 23.*

**(c)** The numbers were chosen to allow the code to run in a reasonable amount of time but produce relatively good-looking results. The maximum asset level was chosen to be large relative to income, and the grid spacing was chosen to be relatively small. Rather than specify convergence criteria, the program simply loops for as many iterations as the user specifies. See Section I of the MATLAB code.

**(d)** See Sections I and II of the MATLAB code and the following figure.

![Figure 8-6](../images/chapter8/fig8-6-consumption-function-and-45-degree-line.png)

*Consumption function against the 45-degree line: it starts from the origin, stays close to the 45-degree line while resources are small, and falls progressively further below it as resources rise, so that high current resources are split between consumption and saving.*

**(e)** The consumption function graphed in the figure above is more steeply sloped than the one in Figure 8.4. At every level of cash on hand/assets, consumption is higher in the new consumption function than the one plotted in the text.

## Problem 8.17

The basic idea is that with log utility, households will not want zero consumption because that yields utility equal to $-\infty$. In addition, because there is a positive probability of having zero income the following period, households will not want to consume all their current wealth. Doing so would result in a positive probability of having zero consumption the next period, which would yield discounted expected utility of $-\infty$. With the coarse grid of choices, however, households end up being unable to avoid this situation.

To show that value-function iteration converges to $V(X_t)=-\infty$ for all possible states of $X$, we will use proof by induction. We will first show that $V^1(X_t)=-\infty$ for $X_t=0$. We will then show that if the $k$th iteration of the value function, $V^k(X_t)$, equals $-\infty$ for all $X_t<X_n$, then the $(k+1)$st iteration, $V^{k+1}(X_t)$, will equal $-\infty$ for all $X_t<X_{n+1}$.

The first thing to note is that $V^1(X_t)=\ln X_t$ for all $X_t\in[0,B]$. That is, the first iteration of the value function equals $\ln X_t$ for all possible values of $X_t$. To see this, note that the Bellman equation is given by

$$(1)\quad V(X_t)=\max_{C_t\in[0,X_t]}\ln(C_t)+\beta E_t\left[V((X_t-C_t)+Y_{t+1})\right],$$

where we are assuming that $r=0$ as it is in the dynamic programming problem that leads to Figure 8.4 in the text. Given our initial guess of $V^0(X_t)=0$ for all $X_t$, this becomes

$$(2)\quad \begin{aligned}V^1(X_t)&=\max_{C_t\in[0,X_t]}\ln(C_t)+\beta E_t\left[V^0((X_t-C_t)+Y_{t+1})\right]\\&=\max_{C_t\in[0,X_t]}\ln(C_t)+0.\end{aligned}$$

Thus utility is maximized when the household consumes all resources so that $C_t=X_t$. Thus we have

$$(3)\quad V^1(X_t)=\ln X_t.$$

For the first value in our grid, $X_t=0$, we therefore have

$$(4)\quad \begin{aligned}V^1(X_t=0)&=\ln 0\\&=-\infty,\end{aligned}$$

as required. Now assume that for all values of $X_t$ less than some value $X_n$ in our grid, the $k$th iteration of the value function equals $-\infty$. That is, assume that for all $X_t<X_n$, we have $V^k(X_t)=-\infty$. Using value-function iteration, $V^{k+1}$ is given by the following Bellman equation

$$(5)\quad V^{k+1}(X_t)=\max_{C_t\in[0,X_t]}\ln(C_t)+\beta E_t\left[V^k((X_t-C_t)+Y_{t+1})\right].$$

Given our assumption, for any $X_t$ in our choice grid that is less than $X_n$, if income were to equal $0$, then $V^k((X_t-C_t)+Y_{t+1})=V^k(X_t-C_t)=-\infty$ for any positive value of consumption that is less than $X_t$. Since income equals $0$ with positive probability $1/(N+1)$, then $E_t\left[V^k((X_t-C_t)+Y_{t+1})\right]=-\infty$ for all $X_t<X_n$. And so $V^{k+1}(X_t)=-\infty$ for any $X_t<X_n$. We must now show, using a similar argument, that it is also true for $X_t=X_n$.

There are two possibilities to consider. First, assume that when $X_t=X_n$, the household chooses zero consumption. With log utility, this gives current utility equal to $-\infty$ as required. Instead, assume that when $X_t=X_n$, the household chooses positive consumption. If income the following period were to equal zero, positive consumption implies that accumulated wealth in the next period will be less than accumulated wealth in this period, $X_n$. Thus, by our assumption that for $X_t<X_n$, $V^k(X_t)=-\infty$, we know that the $k$th iteration of the value function evaluated at that resulting level of wealth, $X_t-C_t$, will equal $-\infty$. Since the probability of receiving zero income the following period is positive and equal to $1/(N+1)$, we know that $E_t\left[V^k((X_t-C_t)+Y_{t+1})\right]=-\infty$. Thus with positive consumption,

$$(6)\quad \begin{aligned}V^{k+1}(X_t)&=\max_{C_t\in[0,X_t]}\ln(C_t)+\beta E_t\left[V^k((X_t-C_t)+Y_{t+1})\right]\\&=-\infty,\end{aligned}$$

for $X_t=X_n$ and thus it is true for all $X_t<X_{n+1}$. Thus we have shown that: $V^1(X_t)=-\infty$ for $X_t=0$; and that if the $k$th iteration of the value function, $V^k(X_t)$ equals $-\infty$ for all $X_t<X_n$, then the $(k+1)$st iteration of the value function, $V^{k+1}(X_t)$, equals $-\infty$ for all $X_t<X_{n+1}$. Thus our proof by induction is complete.

## Problem 8.18

**(a) and (b)** See Section III of the MATLAB code at the end of this chapter and the figures below.

![Figure 8-7](../images/chapter8/fig8-7-consumption-impulse-responses.png)

*Consumption after a one-period shock under four initial conditions: households that start with low assets rise toward expected income, those that start with high assets and low initial income fall toward it, and all four paths settle at 100 within about ten periods.*

![Figure 8-8](../images/chapter8/fig8-8-cash-on-hand-impulse-responses.png)

*Cash-on-hand for the same four initial conditions: low-asset households save up to the buffer stock level, while high-asset households run their assets down to it, and all four paths converge to the same level.*

**(c)** The results show that in all cases, consumption eventually equals expected income (100) and buffer stock savings are constant. In the low initial assets case, households save until they reach the buffer stock level, with low initial consumption. In the high initial assets case, households spend down their assets until they reach the buffer stock level.

### MATLAB code

```matlab
% Value Function Iteration Grid Search + Impulse Response -- Benjamin Scuderi
% This code can be used as a sample solution to Romer, Advanced
% Macroeconomics (5th Edition), Problems 8.16 and 8.18
clear; close all;

% Problem:
% max V(x) = c^(1-theta)/(1-theta) + beta*E[V(x)]
% s.t. x(t+1) = (1+r)*(x(t)-c(t)) + y(t+1) and c(t) <= x(t)

% SECTION I) MODEL PARAMETERS (Problem 8.16, parts b and d)

% Economic parameters
beta  = .80;  % Discount rate
r     = .00;  % Interest rate
theta = 1.0;  % CRRA

% Numerical parameters
itr   = 25;   % Number of iterations (sugg. 4/5 to debug)
e     = .5;   % Grid spacing (sugg. 2 to debug, .5 to plot)
UBX   = 1000; % Upper bound on assets       X =  Min(x, UBX)
UBY   = 200;  % Upper bound in income draws Y ~ Unif[0, UBY]

% Parameters for impulse response simulation
Y_init = 10;  % Initial income
Y_base = 100; % Base income
A_low  = 10;  % Low initial asset level
A_high = 200; % High initial asset level
t      = 10;  % Number of time periods

% SECTION II) VALUE FUNCTION ITERATION (Problem 8.16, part b)

% Construct grid and initial value functon and consumption guesses (0)
X  = e:e:UBX-e;                   % Asset grid
Y  = e:e:UBY-e;                   % Income grid
ev = (1/length(Y))*ones(size(Y)); % Useful vector for computing expected value
V  = zeros(size(X));              % Intialize vector to store value function
C  = zeros(size(X));              % Intialize vector to store consumption function

% Loop over specified number of iterations
h = waitbar(0,'Please Wait');     % Handy progress bar
tic
for i = 2:itr+1

    v_i = zeros(size(X)); % Initialize temporary vector to store iteration of value function
    b   = 1;              % Initialize index placeholder

    % Loop over asset levels and compute value function values at each consumption level
    for x = 1:length(X)
        waitbar((((i-2)+(x/length(X)))/itr,h,['Please Wait: Iterations (' num2str(i-1) '/' num2str(itr) ') and Asset Value (' num2str(x) '/' num2str(length(X)) ')']);
        % Compute expected utility for each consumption choice -- takes advantage of MATLAB's matrix operations to avoid loops
        if theta ~= 1
            e_c = (X(1:x).^(1-theta)/(1-theta)) + beta*ev*V(min(round(((1+r)*(X(x)-X(1:x)')+Y)/e),length(X)))';
        else
            e_c = log(X(1:x)) + beta*ev*V(min(round(((1+r)*(X(x)-X(1:x)')+Y)/e),length(X)))';
        end


        [v_i(x), c] = max(e_c(b:x)); % Select the value of consumption that maximizes utility
        b    = b + c - 1;            % Reconcile indicies of asset and consumption vectors
        C(x) = X(b);                 % Assign optimal consumption value for given asset level
    end

    display(['Max. diff, ' num2str(i-2) ' to ' num2str(i-1) ': ' num2str(max(abs(V-v_i)))]) % Display maximum difference between iterations to guage covnvergence
    V   = v_i; % Store new value of value function
end
close(h)
toc;

% Save estimated functions
csvwrite(['data_vfi_b' num2str(beta) '_r' num2str(r) '_crra' num2str(theta) '.csv'],[X' C' V']);

% Plot the value function (Problem 8.16, part b)
clf
plot(X,V,'k','LineWidth', 2); hold on; box off;
xlim([0 200]);
ylim([0,25]);
ylabel('Value Function');
xlabel('Current resources');
print -dpdf figure_value_function.pdf;

% Plot consumption function against a 45-degree line (Problem 8.16, parts d and e)
clf
plot(X,C,'k','LineWidth', 2); hold on; box off;
plot(X,X,'k','LineWidth', 2); hold on; box off;
ang([0 0 ],12,[0 pi/4],'k-'); hold on; box off;
axis equal;
ylim([0 200]);
xlim([0 200]);
ylabel('Consumption');
xlabel('Current resources');
text(15,8,'45°');
print -dpdf figure_consumption_function.pdf;

% SECTION III) IMPULSE RESPONSE FUNCTIONS (Problem 8.18)

% Part A) Low initial assets
[C_t_10_10,  A_t_10_10 ]   = irf(A_low, Y_init, Y_base, t, C, X, r);
[C_t_10_100, A_t_10_100]   = irf(A_low, Y_base, Y_base, t, C, X, r);

% Part B) High initial assets
[C_t_200_10,  A_t_200_10 ] = irf(A_high, Y_init, Y_base, t, C, X, r);
[C_t_200_100, A_t_200_100] = irf(A_high, Y_base, Y_base, t, C, X, r);

% Plot results for consumption (Problem 8.18, parts a, b, and c)
clf
plot(1:1:t, C_t_10_10,   'LineWidth', 2); hold on;
plot(1:1:t, C_t_10_100,  'LineWidth', 2); hold on;
plot(1:1:t, C_t_200_10,  'LineWidth', 2); hold on;
plot(1:1:t, C_t_200_100, 'LineWidth', 2); hold on;
title('Consumption');
ylabel('Consumption');
xlabel('Time');
legend('Low Initial Assets, Low Inital Income','Low Initial Assets, Constant Income','High Intial Assets, Low Initial Income','High Initial Assets, Constant Income');
print -dpdf figure_consumption_irf.pdf;

% Plot results for cash on hand
clf
plot(1:1:t, A_t_10_10,   'LineWidth', 2); hold on;
plot(1:1:t, A_t_10_100,  'LineWidth', 2); hold on;
plot(1:1:t, A_t_200_10,  'LineWidth', 2); hold on;
plot(1:1:t, A_t_200_100, 'LineWidth', 2); hold on;
title('Cash-on-Hand');
ylabel('Cash-on-Hand');
xlabel('Time');
legend('Low Initial Assets, Low Inital Income','Low Initial Assets, Constant Income','High Intial Assets, Low Initial Income','High Initial Assets, Constant Income');
print -dpdf figure_assets_irf.pdf;

% Function to calculate impulse response
function [C_t A_t] = irf(A, Y_init, Y_base, t, C, X, r)
    C_t    = zeros([1 t]);   % Intialize vector for consumption path
    A_t    = zeros([1 t]);   % Intialize vector for asset path
    A_t(1) = Y_init + A;     % Assign inital asset  level
    C_t(1) = C(X == A_t(1)); % Assign initial consumption level

    for i = 2:t
        A_t(i) = (1+r)*(A_t(i-1) - C_t(i-1)) + Y_base; % Use previous consumption level to calculate new asset level
        C_t(i) = C(min(find(X > A_t(i))) - 1);         % Map calculated asset level to new consumption choice
    end
end

% Extra: Function to plot angle measure
function h = ang(centre,radius,span,style)
    % ANG
    % Plots an angle arc with specified position and circumference.
    % Example:
    %                 ang([3 2],5,[0 pi/2],'k-')
    % Plots an arc with centre (3,2) and radius (5) that represents
    % The angle specified from 0 to pi/2, and with the preferred style 'k-'.
    % Draws heavily from Zhenhai Wang's circle function on the File Exchange.
    %
    % Husam Aldahiyat, October, 2008.

    theta = linspace(span(1),span(2),100);
    rho = ones(1,100) * radius;
    [x,y] = pol2cart(theta,rho);
    x = x + centre(1);
    y = y + centre(2);
    h = plot(x,y,style);
end
```
