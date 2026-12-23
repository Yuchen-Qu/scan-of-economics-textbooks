---
title: "Chapter 8: Consumption"
book: "Romer, Advanced Macroeconomics, 5th Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "387-438"
printed_pages: "368-419"
transcribed: "2026-11-30"
---
# Chapter 8　CONSUMPTION

This chapter and the next investigate households' consumption choices and firms' investment decisions. Consumption and investment are important to both growth and fluctuations. With regard to growth, the division of society's resources between consumption and various types of investment—in physical capital, human capital, and research and development—is central to standards of living in the long run. That division is determined by the interaction of households' allocation of their incomes between consumption and saving given the rates of return and other constraints they face, and firms' investment demand given the interest rates and other constraints they face. With regard to fluctuations, consumption and investment make up the vast majority of the demand for goods. Thus to understand how such forces as government purchases, technology, and monetary policy affect aggregate output, we must understand how consumption and investment are determined.

　There are two other reasons for studying consumption and investment. First, much of the most insightful empirical work in macroeconomics in recent decades has been concerned with consumption and investment. These two chapters therefore have an unusually intensive empirical focus. Second, analyzing consumption and investment is essential to understanding financial markets. Households' choices about how to save and borrow in financial markets are crucial to their consumption decisions, and how financial markets value output in different states of the world is crucial to firms' investment decisions. This chapter and the next examine consumption and investment both in cases where financial markets function perfectly and in cases where they do not. Chapter 10 then studies how those decisions meet in financial markets and investigates a range of issues involving the interaction of financial markets and the macroeconomy.

## 8.1　Consumption under Certainty: The Permanent-Income Hypothesis

### Assumptions

Although we have already examined aspects of individuals' consumption decisions in our investigations of the Ramsey and Diamond models in Chapter 2 and of real-business-cycle theory in Chapter 5, here we start with a simple case. Consider an individual who lives for $T$ periods whose lifetime utility is

$$U=\sum_{t=1}^{T}u(C_t),\quad u'(\bullet)>0,\quad u''(\bullet)<0,\tag{8.1}$$

where $u(\bullet)$ is the instantaneous utility function and $C_t$ is consumption in period $t$. The individual has initial wealth of $A_0$ and labor incomes of $Y_1$, $Y_2$, . . . , $Y_T$ in the $T$ periods of his or her life; the individual takes these as given. The individual can save or borrow at an exogenous interest rate, subject only to the constraint that any outstanding debt be repaid at the end of his or her life. For simplicity, this interest rate is set to 0.[1] Thus the individual's budget constraint is

$$\sum_{t=1}^{T}C_t\le A_0+\sum_{t=1}^{T}Y_t.\tag{8.2}$$

> **[Note 1]**　Note that we have also assumed that the individual's discount rate is zero (see [8.1]). Assuming that the interest rate and the discount rate are equal but not necessarily zero would have almost no effect on the analysis in this section and the next. And assuming that they need not be equal would have only modest effects.

### Behavior

Since the marginal utility of consumption is always positive, the individual satisfies the budget constraint with equality. The Lagrangian for his or her maximization problem is therefore

$$\mathcal{L}=\sum_{t=1}^{T}u(C_t)+\lambda\left(A_0+\sum_{t=1}^{T}Y_t-\sum_{t=1}^{T}C_t\right).\tag{8.3}$$

The first-order condition for $C_t$ is

$$u'(C_t)=\lambda.\tag{8.4}$$

　Since (8.4) holds in every period, the marginal utility of consumption is constant. And since the level of consumption uniquely determines its marginal utility, this means that consumption must be constant. Thus $C_1=C_2=\cdots=C_T$. Substituting this fact into the budget constraint yields

$$C_t=\frac{1}{T}\left(A_0+\sum_{\tau=1}^{T}Y_{\tau}\right)\quad\text{for all }t.\tag{8.5}$$

　The term in parentheses is the individual's total lifetime resources. Thus (8.5) states that the individual divides his or her lifetime resources equally among each period of life.

### Implications

This analysis implies that the individual's consumption in a given period is determined not by income that period, but by income over his or her entire lifetime. In the terminology of Friedman (1957), the right-hand side of (8.5) is *permanent income*, and the difference between current and permanent income is *transitory income*. Equation (8.5) implies that consumption is determined by permanent income.

　To see the importance of the distinction between permanent and transitory income, consider the effect of a windfall gain of amount $Z$ in the first period of life. Although this windfall raises current income by $Z$, it raises permanent income by only $Z/T$. Thus if the individual's horizon is fairly long, the windfall's impact on current consumption is small. One implication is that a temporary tax cut may have little impact on consumption.

　Our analysis also implies that although the time pattern of income is not important to consumption, it is critical to saving. The individual's saving in period $t$ is the difference between income and consumption:

$$\begin{aligned}S_t&=Y_t-C_t\\&=\left(Y_t-\frac{1}{T}\sum_{\tau=1}^{T}Y_{\tau}\right)-\frac{1}{T}A_0,\end{aligned}\tag{8.6}$$

　where the second line uses (8.5) to substitute for $C_t$. Thus saving is high when income is high relative to its average—that is, when transitory income is high. Similarly, when current income is less than permanent income, saving is negative. Thus the individual uses saving and borrowing to smooth the path of consumption. This is the key idea of the permanent-income hypothesis of Modigliani and Brumberg (1954) and Friedman (1957).

### What Is Saving?

At a more general level, the basic idea of the permanent-income hypothesis is a simple insight about saving: saving is future consumption. As long as an individual does not save just for the sake of saving, he or she saves to consume in the future. The saving may be used for conventional consumption later in life, or bequeathed to the individual's children for their consumption, or even used to erect monuments to the individual upon his or her death. But as long as the individual does not value saving in itself, the decision about the division of income between consumption and saving is driven by preferences between present and future consumption and information about future consumption prospects.

　This observation suggests that many common statements about saving may be incorrect. For example, it is often asserted that poor individuals save a smaller fraction of their incomes than the wealthy because their incomes are little above the level needed to provide a minimal standard of living. But this claim overlooks the fact that individuals who have trouble obtaining even a low standard of living today may also have trouble obtaining that standard in the future. Thus their saving is likely to be determined by the time pattern of their income, just as it is for the wealthy.

　To take another example, consider the common assertion that individuals' concern about their consumption relative to others' tends to raise their consumption as they try to “keep up with the Joneses.” Again, this claim fails to recognize what saving is: since saving represents future consumption, saving less implies consuming less in the future, and thus falling further behind the Joneses. Thus one can just as well argue that concern about relative consumption causes individuals to try to catch up with the Joneses in the future, and thus lowers rather than raises current consumption.[2]

> **[Note 2]**　For more on how individuals' concern about their consumption relative to others' affects saving once one recognizes that saving represents future consumption, see n. 16 below.

### Empirical Application: Understanding Estimated Consumption Functions

The traditional Keynesian consumption function posits that consumption is determined by current disposable income. Keynes (1936) argued that “the amount of aggregate consumption mainly depends on the amount of aggregate income,” and that this relationship “is a fairly stable function.” He claimed further that “it is also obvious that a higher absolute level of income. . . will lead, as a rule, to a greater *proportion* of income being saved” (Keynes, 1936, pp. 96–97; emphasis in original).

　The importance of the consumption function to Keynes's analysis of fluctuations led many researchers to estimate the relationship between consumption and current income. Contrary to Keynes's claims, these studies did not demonstrate a consistent, stable relationship. Across households at a point in time, the relationship is indeed of the type that Keynes postulated; an example of such a relationship is shown in Panel (a) of Figure 8.1.

![FIGURE 8.1](../images/chapter8/fig8-1-consumption-income-forms.png)

*FIGURE 8.1　Some different forms of the relationship between current income and consumption*

　But within a country over time, aggregate consumption is essentially proportional to aggregate income; that is, one sees a relationship like that in Panel (b) of the figure. Further, the cross-section consumption function differs across groups. For example, the slope of the estimated consumption function is similar for whites and blacks, but the intercept is higher for whites. This is shown in Panel (c) of the figure.

　As Friedman (1957) demonstrates, the permanent-income hypothesis provides a straightforward explanation of all these findings. To see this, it is helpful to extend the model slightly in two directions from the simple formulation we have been considering. In keeping with the fact that thus far we are only analyzing consumption under certainty, the extension will introduce variation across individuals and over time in a setting without uncertainty.

　The first modification is to explicitly introduce different individuals, who we will index by $i$. Since transitory income is defined as the difference between current and permanent income, we can write the current income of individual $i$ in period $t$ as the sum of his or her permanent and transitory income:

$$Y_{it}=Y_i^{P}+Y_{it}^{T}.\tag{8.7}$$

　Note that because an individual's permanent income is his or her average lifetime resources, $Y^{P}$ does not have a $t$ subscript. We assume that across individuals at a point in time, $Y_{it}^{T}$ has a mean of zero and is uncorrelated with $Y_i^{P}$.[3]

> **[Note 3]**　There are situations where these assumptions could fail. For example, in a short-lived recession that especially reduces the incomes of the rich, $Y_{it}^{T}$ is likely to have a negative mean and to be negatively correlated with $Y_i^{P}$. But since most income fluctuations at the individual level reflect idiosyncratic rather than aggregate factors, the assumptions are likely to be reasonably accurate.

　The second modification is to relax the assumption that there is no variation in the amounts individuals want to consume over time—that is, that the instantaneous utility function, $u(\bullet)$, is the same each period. As Friedman recognized, events such as a medical emergency or the wedding of a child cause fluctuations in consumption that are unrelated to income. A simple way to model this is to change the expression for utility in equation (8.1) to:

$$U_i=\sum_{t=1}^{T}u(C_{it}-e_{it}).\tag{8.8}$$

　The $e_{it}$'s are assumed to have mean zero over each individual's lifetime, and in any period, to have mean zero and be uncorrelated across individuals with $Y_i^{P}$ and $Y_{it}^{T}$. Because we are not yet considering uncertainty, we assume that each individual knows the values that his or her $e$'s will take.

　Analysis paralleling that we used to derive equation (8.5) shows that when utility is given by (8.8), $C_{it}-e_{it}$ is constant over time. In addition, recall that the mean of $e_{it}$ over an individual's lifetime is zero. It follows that consumption is given by

$$C_{it}=Y_i^{P}+e_{it}.\tag{8.9}$$

　$e_{it}$ is referred to as “transitory consumption.”[4]

> **[Note 4]**　Note that behavior is unchanged if utility is given by $U_i=\sum_{t=1}^{T}u(C_{it}-e_{it})+v_{it}$ rather than by (8.8). An injury requiring extra medical spending might correspond to a case where $e_{it}>0$ and $v_{it}<0$. The wedding of a child might correspond to a case where $e_{it}>0$ and $v_{it}>0$.

　With these assumptions, we can see what happens if we run a cross-section regression of consumption on a constant and current income. Since the time period is the same for all observations in the regression, we drop the $t$ subscript for simplicity. Thus the regression is:

$$C_i=a+bY_i+u_i.\tag{8.10}$$

　In a univariate regression, the estimated coefficient on the right-hand-side variable is the ratio of the covariance of the right-hand-side and left-hand-side variables to the variance of the right-hand-side variable. In this case, this implies

$$\begin{aligned}\hat{b}&=\frac{\operatorname{Cov}(Y_i,C_i)}{\operatorname{Var}(Y_i)}\\&=\frac{\operatorname{Cov}(Y_i^{P}+Y_i^{T},Y_i^{P}+e_{it})}{\operatorname{Var}(Y_i^{P}+Y_i^{T})}\\&=\frac{\operatorname{Var}(Y_i^{P})}{\operatorname{Var}(Y_i^{P})+\operatorname{Var}(Y_i^{T})}.\end{aligned}\tag{8.11}$$

　Here the second line uses the facts that current income equals the sum of permanent and transitory income and that consumption equals permanent income plus transitory consumption. The third line uses the assumptions that across individuals at a point in time, the correlations of permanent and temporary income, transitory consumption and permanent income, and transitory consumption and transitory income are all zero.

　In addition, the estimated constant term in a univariate regression equals the mean of the left-hand-side variable minus the estimated slope coefficient times the mean of the right-hand-side variable. Thus,

$$\begin{aligned}\hat{a}&=\bar{C}-\hat{b}\bar{Y}\\&=(1-\hat{b})\bar{Y}^{P},\end{aligned}\tag{8.12}$$

　where the second line uses the assumptions that the means of transitory consumption and transitory income across individuals are zero.

　Thus the permanent-income hypothesis predicts that the key determinant of the slope of an estimated consumption function, $\hat{b}$, is the relative variation in permanent and transitory income. Intuitively, an individual with higher current income than another will consume more than the other only to the extent that his or her permanent income is higher. When the variation in permanent income is much greater than the variation in transitory income, almost all differences in current income reflect differences in permanent income; thus consumption rises nearly one-for-one with current income. But when the variation in permanent income is small relative to the variation in transitory income, little of the variation in current income comes from variation in permanent income, and so consumption rises little with current income.

　This analysis can be used to understand the estimated consumption functions in Figure 8.1. Equations (8.11) and (8.12) imply that a regression of consumption on income across individuals should yield an estimated slope coefficient that is positive and less than 1, and an estimated intercept that is positive. This is precisely what researchers have found.

　Now consider differences between blacks and whites. The relative variances of permanent and transitory income are similar for the two groups, and so the estimates of $b$ are similar. But blacks' average incomes are lower than whites'; as a result, the estimate of $a$ for blacks is lower than the estimate for whites (see [8.12]). Thus the permanent-income hypothesis attributes the different consumption patterns of blacks and whites to the different average incomes of the two groups, and not to any differences in tastes or culture.

　We have not explicitly worked out the implications of the permanent-income hypothesis for a regression of aggregate consumption on aggregate income using time-series data. Intuitively, however, in a sample of any substantial length, almost all the variation in aggregate income reflects long-run growth—that is, permanent increases in the economy's resources. Thus, it is not surprising that estimates of the slope coefficient from such regressions are quite high, as shown in panel (b) of Figure 8.1.[5]

> **[Note 5]**　Our analysis of cross-section regressions suggests that when the variance of permanent income is very large relative to that of transitory income, as is likely the case with a long time series of aggregate data, the estimated intercept will be close to zero, consistent with what researchers have found. Understanding why the estimated slope is noticeably less than 1, however, requires bringing in additional considerations. For example, one factor that may be important to the slope being less than 1 is turnover among generations and long-run growth: since the young generally save and the old generally dissave, the fact that each generation is wealthier than the previous one implies that the young's saving is greater than the old's dissaving, and thus that aggregate consumption is less than aggregate income.

## 8.2　Consumption under Uncertainty: The Random-Walk Hypothesis

### Individual Behavior

We now extend our analysis to account for uncertainty. In particular, suppose there is uncertainty about the individual's labor income each period (the $Y_t'$s). Continue to assume that both the interest rate and the discount rate are zero. In addition, suppose that the instantaneous utility function, $u(\bullet)$, is quadratic. Thus the individual maximizes

$$E[U]=E\left[\sum_{t=1}^{T}\left(C_t-\frac{a}{2}C_t^2\right)\right],\quad a>0.\tag{8.13}$$

We will assume that the individual's wealth is such that consumption is always in the range where marginal utility is positive. As before, the individual must pay off any outstanding debts at the end of life. Thus the budget constraint is again given by equation (8.2), $\sum_{t=1}^{T}C_t\le A_0+\sum_{t=1}^{T}Y_t$.

　To describe the individual's behavior, we use our usual Euler equation approach. Specifically, suppose that the individual has chosen first-period consumption optimally given the information available, and suppose that he or she will choose consumption in each future period optimally given the information then available. Now consider a reduction in $C_1$ of $dC$ from the value the individual has chosen and an equal increase in consumption at some future date from the value he or she would have chosen. If the individual is optimizing, a marginal change of this type does not affect expected utility. Since the marginal utility of consumption in period 1 is $1-aC_1$, the change has a utility cost of $(1-aC_1)dC$. And since the marginal utility of period-$t$ consumption is $1-aC_t$, the change has an expected utility benefit of $E_1[1-aC_t]dC$, where $E_1[\bullet]$ denotes expectations conditional on the information available in period 1. Thus if the individual is optimizing,

$$1-aC_1=E_1[1-aC_t],\quad\text{for }t=2,3,\ldots,T.\tag{8.14}$$

Since $E_1[1-aC_t]$ equals $1-aE_1[C_t]$, this implies

$$C_1=E_1[C_t],\quad\text{for }t=2,3,\ldots,T.\tag{8.15}$$

　The individual knows that his or her lifetime consumption will satisfy the budget constraint, (8.2), with equality. Thus the expectations of the two sides of the constraint must be equal:

$$\sum_{t=1}^{T}E_1[C_t]=A_0+\sum_{t=1}^{T}E_1[Y_t].\tag{8.16}$$

Equation (8.15) implies that the left-hand side of (8.16) is $TC_1$. Substituting this into (8.16) and dividing by $T$ yields

$$C_1=\frac{1}{T}\left(A_0+\sum_{t=1}^{T}E_1[Y_t]\right).\tag{8.17}$$

That is, the individual consumes $1/T$ of his or her expected lifetime resources.

### Implications

Equation (8.15) implies that the expectation as of period 1 of $C_2$ equals $C_1$. More generally, reasoning analogous to what we have just done implies that each period, expected next-period consumption equals current consumption. This implies that changes in consumption are unpredictable. By the definition of expectations, we can write

$$C_t=E_{t-1}[C_t]+e_t,\tag{8.18}$$

where $e_t$ is a variable whose expectation as of period $t-1$ is zero. Thus, since $E_{t-1}[C_t]=C_{t-1}$, we have

$$C_t=C_{t-1}+e_t.\tag{8.19}$$

This is Hall's famous result that the permanent-income hypothesis implies that consumption follows a random walk (Hall, 1978).[6] The intuition for this result is straightforward: if consumption is expected to change, the individual can do a better job of smoothing consumption. Suppose, for example, that consumption is expected to rise. This means that the current marginal utility of consumption is greater than the expected future marginal utility of consumption, and thus that the individual is better off raising current consumption. Thus the individual adjusts his or her current consumption to the point where consumption is not expected to change.

> **[Note 6]**　Strictly speaking, the theory implies that consumption follows a *martingale* (a series whose changes are unpredictable) and not necessarily a random walk (a martingale whose changes are i.i.d.). The common practice, however, is to refer to martingales as random walks.

　In addition, our analysis can be used to find what determines the change in consumption, $e$. Consider for concreteness the change from period 1 to period 2. Reasoning parallel to that used to derive (8.17) implies that $C_2$ equals $1/(T-1)$ of the individual's expected remaining lifetime resources:

$$\begin{aligned}C_2&=\frac{1}{T-1}\left(A_1+\sum_{t=2}^{T}E_2[Y_t]\right)\\&=\frac{1}{T-1}\left(A_0+Y_1-C_1+\sum_{t=2}^{T}E_2[Y_t]\right),\end{aligned}\tag{8.20}$$

where the second line uses the fact that $A_1=A_0+Y_1-C_1$. We can rewrite the expectation as of period 2 of income over the remainder of life, $\sum_{t=2}^{T}E_2[Y_t]$, as the expectation of this quantity as of period 1, $\sum_{t=2}^{T}E_1[Y_t]$, plus the information learned between period 1 and period 2, $\sum_{t=2}^{T}E_2[Y_t]-\sum_{t=2}^{T}E_1[Y_t]$. Thus we can rewrite (8.20) as

$$C_2=\frac{1}{T-1}\left[A_0+Y_1-C_1+\sum_{t=2}^{T}E_1[Y_t]+\left(\sum_{t=2}^{T}E_2[Y_t]-\sum_{t=2}^{T}E_1[Y_t]\right)\right].\tag{8.21}$$

From (8.17), $A_0+Y_1+\sum_{t=2}^{T}E_1[Y_t]$ equals $TC_1$. Thus (8.21) becomes

$$\begin{aligned}C_2&=\frac{1}{T-1}\left[TC_1-C_1+\left(\sum_{t=2}^{T}E_2[Y_t]-\sum_{t=2}^{T}E_1[Y_t]\right)\right]\\&=C_1+\frac{1}{T-1}\left(\sum_{t=2}^{T}E_2[Y_t]-\sum_{t=2}^{T}E_1[Y_t]\right).\end{aligned}\tag{8.22}$$

Equation (8.22) states that the change in consumption between period 1 and period 2 equals the change in the individual's estimate of his or her lifetime resources divided by the number of periods of life remaining.

　Finally, note that the individual's behavior exhibits certainty equivalence: as (8.17) shows, the individual consumes the amount he or she would if his or her future incomes were certain to equal their means; that is, uncertainty about future income has no impact on consumption.

　To see the intuition for this certainty-equivalence behavior, consider the Euler equation relating consumption in periods 1 and 2. With a general instantaneous utility function, this condition is

$$u'(C_1)=E_1[u'(C_2)].\tag{8.23}$$

When utility is quadratic, marginal utility is linear. Thus the expected marginal utility of consumption is the same as the marginal utility of expected consumption. That is, since $E_1[1-aC_2]=1-aE_1[C_2]$, for quadratic utility (8.23) is equivalent to

$$u'(C_1)=u'(E_1[C_2]).\tag{8.24}$$

This implies $C_1=E_1[C_2]$.

　This analysis shows that quadratic utility is the source of certainty-equivalence behavior: if utility is not quadratic, marginal utility is not linear, and so (8.24) does not follow from (8.23). We return to this point in Section 8.6.[7]

> **[Note 7]**　Although the specific result that the change in consumption has a mean of zero and is unpredictable (equation [8.19]) depends on the assumption of quadratic utility (and on the assumption that the discount rate and the interest rate are equal), the result that departures of consumption growth from its average value are not predictable arises under more general assumptions. See Problem 8.5.

## 8.3　Empirical Application: Two Tests of the Random-Walk Hypothesis

Hall's random-walk result ran strongly counter to existing views about consumption.[8] The traditional view of consumption over the business cycle implies that when output declines, consumption declines but is expected to recover; thus it implies that there are predictable movements in consumption. Hall's extension of the permanent-income hypothesis, in contrast, predicts that when output declines unexpectedly, consumption declines only by the amount of the fall in permanent income; as a result, it is not expected to recover.

> **[Note 8]**　Indeed, when Hall first presented the paper deriving and testing the random-walk result, one prominent macroeconomist told him that he must have been on drugs when he wrote the paper.

　Because of this divergence in the predictions of the two views, a great deal of effort has been devoted to testing whether predictable changes in income produce predictable changes in consumption. The hypothesis that consumption responds to predictable income movements is referred to as *excess sensitivity* of consumption (Flavin, 1981).[9]

> **[Note 9]**　The permanent-income hypothesis also makes predictions about how consumption responds to unexpected changes in income. In the model of Section 8.2, for example, the response to news is given by equation (8.22). The hypothesis that consumption responds less than the permanent-income hypothesis predicts to unexpected changes in income is referred to as *excess smoothness* of consumption. Since excess sensitivity concerns expected changes in income and excess smoothness concerns unexpected changes, it is possible for consumption to be excessively sensitive and excessively smooth at the same time. For more on excess smoothness, see, for example, Flavin (1993) and Problem 8.6.

### Campbell and Mankiw's Test Using Aggregate Data

The random-walk hypothesis implies that the change in consumption is unpredictable; thus it implies that no information available at time $t-1$ can be used to forecast the change in consumption from $t-1$ to $t$. One approach to testing the random-walk hypothesis is therefore to regress the change in consumption on variables that are known at $t-1$. If the random-walk hypothesis is correct, the coefficients on the variables should not differ systematically from zero.

　This is the approach that Hall took in his original work. He was unable to reject the hypothesis that lagged values of either income or consumption cannot predict the change in consumption. He did find, however, that lagged stock-price movements have statistically significant predictive power for the change in consumption.

　The disadvantage of this approach is that the results are hard to interpret. For example, Hall's result that lagged income does not have strong predictive power for consumption could arise not because predictable changes in income do not produce predictable changes in consumption, but because lagged values of income are of little use in predicting income movements. Similarly, it is hard to gauge the importance of the rejection of the random-walk prediction using stock-price data.

　Campbell and Mankiw (1989) therefore use an instrumental-variables approach to test Hall's hypothesis against a specific alternative. The alternative they consider is that some fraction of consumers simply spend their current income, and the remainder behave according to Hall's theory. This alternative implies that the change in consumption from period $t-1$ to period $t$ equals the change in income between $t-1$ and $t$ for the first group of consumers, and equals the change in estimated permanent income between $t-1$ and $t$ for the second group. Thus if we let $\lambda$ denote the fraction of consumption that is done by consumers in the first group, the change in aggregate consumption is

$$\begin{aligned}C_t-C_{t-1}&=\lambda(Y_t-Y_{t-1})+(1-\lambda)e_t\\&\equiv\lambda Z_t+v_t,\end{aligned}\tag{8.25}$$

where $e_t$ is the change in consumers' estimate of their permanent income from $t-1$ to $t$.

　$Z_t$ and $v_t$ are almost surely correlated. Times when income increases greatly are usually also times when households receive favorable news about their total lifetime incomes. But this means that the right-hand-side variable in (8.25) is positively correlated with the error term. Thus estimating (8.25) by ordinary least squares leads to estimates of $\lambda$ that are biased upward.

　As described in Section 4.4, the solution to correlation between the right-hand-side variable and the error term is to use instrumental variables rather than OLS. The usual problem in using IV is finding valid instruments: it is often hard to find variables that one can be confident are uncorrelated with the residual. But in cases where the residual comes from new information between $t-1$ and $t$, theory tells us that there are many candidate instruments: any variable that is known as of time $t-1$ is not systematically correlated with the residual.

　To carry out their test, Campbell and Mankiw measure consumption as real purchases of consumer nondurables and services per person, and income as real disposable income per person. The data are quarterly, and the sample period is 1953–1986. They consider various sets of instruments. They find that lagged changes in income have almost no predictive power for future changes. This suggests that Hall's failure to find predictive power of lagged income movements for consumption is not strong evidence against the traditional view of consumption. As a base case, they therefore use lagged values of the change in consumption as instruments. When three lags are used, the estimate of $\lambda$ is 0.42, with a standard error of 0.16; when five lags are used, the estimate is 0.52, with a standard error of 0.13. Other specifications yield similar results.

　Thus Campbell and Mankiw's estimates suggest quantitatively large and statistically significant departures from the predictions of the random-walk model: consumption appears to increase by about fifty cents in response to an anticipated one-dollar increase in income, and the null hypothesis of no effect is strongly rejected. At the same time, the estimates of $\lambda$ are far below 1. Thus the results also suggest that the permanent-income hypothesis is important to understanding consumption.[10]

> **[Note 10]**　In addition, when there are more instruments than right-hand-side variables, the IV approach has *overidentifying restrictions* that can be tested. If the lagged changes in consumption are valid instruments, they are uncorrelated with $v$. This implies that once we have extracted all the information in the instruments about income growth, they should have no additional predictive power for the left-hand-side variable: if they do, that means that they are correlated with $v$, and thus that they are not valid instruments. This implication can be tested by regressing the estimated residuals from (8.25) on the instruments and testing whether the instruments have any explanatory power. Specifically, one can show that under the null hypothesis of valid instruments, the $R^2$ of this regression times the number of observations is asymptotically distributed $\chi^2$ with degrees of freedom equal to the number of overidentifying restrictions—that is, the number of instruments minus the number of endogenous variables.

　One limitation of Campbell and Mankiw's analysis concerns their treatment of the residual. As we discussed, one factor that affects $v_t$ in equation (8.25) is news about permanent income. If that is the *only* factor, we can be confident that any variable known as of $t-1$ is not systematically correlated with $v_t$. But there is no reason to suppose that this is the case: changes in the real interest rate (discussed in the next section), measurement error, changes in taste, and so on can also affect $v_t$. This complication implies that the mere fact that a variable is known at $t-1$ does not necessarily mean that it is not systematically correlated with the residual. Thus, there are grounds to be cautious about Campbell and Mankiw's results.

### Hsieh's Test Using Household Data

Testing the random-walk hypothesis with aggregate data has several disadvantages. Most obviously, the number of observations is small. In addition, it is difficult to find variables with much predictive power for changes in income; it is therefore hard to test the key prediction of the random-walk hypothesis that predictable changes in income are not associated with predictable changes in consumption. And as we just discussed, once we recognize that the residual reflects more than news, it is difficult to find instruments that one can be confident are not systematically correlated with the residual. Finally, the theory concerns individuals' consumption, and additional assumptions are needed for the predictions of the model to apply to aggregate data. Entry and exit of households from the population, for example, can cause the predictions of the theory to fail in the aggregate even if they hold for each household individually.

　Because of these considerations, many investigators have examined consumption behavior using data on individual households. Hsieh (2003) identifies a particularly interesting set of predictable changes in income. His main focus is on the *Alaska Permanent Fund*. The state of Alaska obtains substantial revenues from oil royalties. Each October, it distributes a large portion of those revenues by making an equal payment to each resident of the state. The payments are large; in recent years, they have often been over \$1000 per person. The size of the payment for a year is known reasonably accurately well in advance. Thus the payments are the source of substantial predictable movements in income. The permanent-income hypothesis predicts that consumption does not rise when the payments are made, since their arrival provides no information about permanent income.

　It is possible that consumption behavior is different in Alaska than in other states for reasons other than the presence of the Permanent Fund; an obvious example is that Alaska's weather is different. As a result, simply asking whether the consumption of Alaska residents rises more rapidly than the consumption of residents of other states in October and the immediately following months would not provide a persuasive test of the permanent-income hypothesis. Hsieh's strategy is therefore to focus on the cross-section and time-series variation in the payments within Alaska. Specifically, he asks whether consumption rises more (in percentage terms) in the fourth quarter for households whose payments are larger relative to their incomes, and whether it rises more in the fourth quarter in years when the payments are larger relative to average incomes.

　A natural way to implement this idea would be analogous to Campbell and Mankiw's. That is, one could imagine running a time-series/cross-section regression among Alaskan households of the change in consumption on the change in income, instrumenting for the change in income with information known at time $t-1$ about payments from the Permanent Fund. The coefficient on the change in income would then show the fraction of the anticipated income change that was spent when the income was received. Unfortunately, however, Hsieh does not have high-frequency data on income. He therefore uses a slightly different approach. He has quarterly consumption data and (loosely speaking) annual income data. His baseline specification is

$$\ln\left(\frac{C_{hy}^{Q4}}{C_{hy}^{Q3}}\right)=a_0+a_1\left(\frac{PFD_yFamilySize_{hy}}{Y_{hy}}\right)+a'_2X_{hy}+e_{hy}.\tag{8.26}$$

Here $h$ indexes households, $y$ indexes years, $Q3$ and $Q4$ denote the third and fourth quarters of a year, $C$ is consumption, $PFD$ is the Permanent Fund payment per resident, *FamilySize* is the number of household members, $Y$ is income, and $X$ is a vector of control variables. Both $C$ and $Y$ are measured at monthly rates. Thus, $a_1$ measures the extent to which the growth rate of consumption from the third quarter to the fourth quarter is greater for households whose Permanent Fund payments are larger relative to their incomes. The permanent-income hypothesis predicts that, because the size of the payments is known well before the fourth quarter, consumption should not respond when the payments are made; that is, $a_1$ should be zero. If consumption depends on current income, on the other hand, $a_1$ is positive. Indeed, if $C_{hy}^{Q3}$ and $Y_{hy}$ are of similar magnitudes, $a_1$ is roughly the marginal propensity to consume within the quarter out of anticipated changes in income.

　As always, the concern about estimating a regression by OLS is the possibility of systematic correlation between the residual and the right-hand-side variables. In this case, the key right-hand-side variable is the Permanent Fund measure. One factor in $e$ is new information about permanent income. But since the Permanent Fund payment is already known when $C^{Q3}$ is chosen, theory tells us that it cannot be systematically correlated with information about permanent income that arrives after the third quarter. If that were the only thing in $e$, we could therefore estimate an equation along the lines of (8.26) without controls. But, as we discussed in the context of Campbell and Mankiw's test, other factors influence $e$, and theory does not rule out the possibility that they are correlated with the right-hand-side variable. As a concrete example, suppose that larger families tend to have more lavish holiday celebrations. If so, they would have bigger increases in consumption in the fourth quarter for reasons unrelated to their larger Permanent Fund payments. The result would be upward bias in the estimate of $a_1$.

　Hsieh addresses this concern in three ways. The first is to note that it is hard to think of plausible sources of a large correlation between $e$ and *PFD*; for example, the holiday-celebration example, while possible in principle, does not seem likely to be quantitatively important. Second, if one is concerned about correlation between one source of variation in the right-hand-side variable and $e$, one can control for that variation, and so not use it in estimating the response of consumption to the Permanent Fund payments. For example, concerns about correlation operating through family size can be addressed by including a measure of family size (or even multiple measures) in $X$. And third, Hsieh examines not only consumption growth from the third quarter to the fourth quarter, but also from the fourth quarter to the first quarter of the next year. The permanent-income hypothesis predicts no relation with Permanent Fund payments, while the view that consumption depends on current income predicts that consumption falls by more (or rises by less) for families that received larger payments in the fourth quarter.

　Hsieh's baseline estimate of $a_1$ is 0.0002 with a standard error of 0.0324. A quick way of summarizing this result is to say that the $t$-statistic for the null hypothesis of $a_1=0$ is just 0.01—and that the result is therefore a stunning triumph of the permanent-income hypothesis.

　As we discussed in Section 3.6, however, it never makes sense to look only at $t$-statistics. A small $t$-statistic could arise either because the data strongly contradict any economically important relationship between consumption and the Permanent Fund payments or because the data are essentially uninformative. Thus, as always, it is important to look not at the $t$-statistic, but at the confidence interval. The two-standard-error confidence interval for Hsieh's estimate is (−0.064, 0.065). Recall that $a_1$ is approximately the marginal propensity to consume out of predictable changes in income. Hsieh's result is strong evidence against any value of $a_1$ above about 0.07. In short, his result suggests that consumption responds little to the predictable changes in income from Permanent Fund payments, and thus that the permanent-income hypothesis provides an excellent approximation to how consumers respond to the payments. That is—in contrast to the example we discussed in Section 3.6—this is a case where it turns out that just looking at the $t$-statistic does not lead us astray. Hsieh also finds that his baseline results are quite robust to a range of variations and additional controls, that looking at consumption growth from the fourth quarter to the first quarter gives similar results, and that the available information about households' debt and saving is largely consistent with the results for consumption.

### Discussion

Hsieh's finding is unusual in this literature. Many researchers looking at individual-level data find that consumption responds to predictable changes in income; examples include Shea (1995); Parker (1999); Souleles (1999); Shapiro and Slemrod (2003); Stephens and Unayama (2011); Parker, Souleles, Johnson, and McClelland (2013); and Baugh, Ben-David, and Park (2014). And Campbell and Mankiw obtain the same finding with aggregate data.

　The predictable income changes that Hsieh considers are much larger than those considered in most other papers testing the permanent-income hypothesis. And because they occur every year and affect every resident of the state, they are also very salient. Hsieh therefore proposes that the main reason for the difference between his result and most others in this literature is that the permanent-income hypothesis provides a good description of how households respond to large, salient predictable changes in income, where the stakes are large and the cost of obtaining the relevant information is low, but not to smaller and less prominent predictable income changes. Consistent with this interpretation, Paxson (1993) and Browning and Collado (2001) find that the permanent-income hypothesis provides an excellent description of individual consumption behavior in the face of large seasonal fluctuations in labor income.

　To provide direct evidence about his proposed explanation, Hsieh examines how the households in his sample respond to one of the smaller types of predictable income movements that previous work has considered: anticipated income-tax refunds. He finds that for these income changes, the permanent-income hypothesis is clearly rejected, with consumption changing substantially when households receive their payments (even though households have enough information to largely know the size of their refunds well in advance). The finding of different responses to different types of predictable changes in income *by the same households* appears to provide strong support for Hsieh's proposed interpretation of his results.

　Unfortunately, however, we should not go too far in drawing conclusions from these findings, for two reasons. First, cyclical fluctuations in income are much smaller and much less obviously predictable than the movements considered by Hsieh, Paxson, and Browning and Collado. Thus the behavior of consumption over the business cycle seems more likely to resemble its behavior in response to the smaller, less salient income movements, where the permanent-income hypothesis has generally been found to fail, than to resemble its behavior in response to the movements considered by Hsieh and others. Certainly Campbell and Mankiw's findings are consistent with this view. Thus, although Hsieh's main result (that involving the Permanent Fund payments) supports the permanent-income hypothesis, his proposed interpretation of his full set of results appears to point in the direction of not using the hypothesis to model how consumption responds to cyclical income movements.

　Second, recent work by Kueng (2016) finds that when Hsieh's analysis is redone using newly available data, his results do not survive: Kueng finds that the new data point to large failures of the permanent-income hypothesis in response to the Permanent Fund payments. Hsieh's and Kueng's work demonstrate the important points that a paper can advance knowledge even if its main conclusions are later shown to probably be wrong, and that even analysis that appears to be careful, thorough, and persuasive is worth reexamining.

## 8.4　The Interest Rate and Saving

An important issue concerning consumption involves its response to rates of return. For example, many economists have argued that more favorable tax treatment of interest income would increase saving, and thus increase growth. But if consumption is relatively unresponsive to the rate of return, such policies would have little effect. Understanding the impact of rates of return on consumption is thus important.

### The Interest Rate and Consumption Growth

We begin by extending the analysis of consumption under certainty in Section 8.1 to allow for a nonzero interest rate. This largely repeats material in Section 2.2; for convenience, however, we quickly repeat that analysis here.

　Once we allow for a nonzero interest rate, the individual's budget constraint is that the present value of lifetime consumption not exceed initial wealth plus the present value of lifetime labor income. For the case of a constant interest rate and a lifetime of $T$ periods, this constraint is

$$\sum_{t=1}^{T}\frac{1}{(1+r)^t}C_t\leq A_0+\sum_{t=1}^{T}\frac{1}{(1+r)^t}Y_t,\tag{8.27}$$

where $r$ is the interest rate and where all variables are discounted to period 0.

　When we allow for a nonzero interest rate, it is also useful to allow for a nonzero discount rate. In addition, it simplifies the analysis to assume that the instantaneous utility function takes the constant-relative-risk-aversion form used in Chapter 2: $u(C_t)=C_t^{1-\theta}/(1-\theta)$, where $\theta$ is the coefficient of relative risk aversion (the inverse of the elasticity of substitution between consumption at different dates). Thus the utility function, (8.1), becomes

$$U=\sum_{t=1}^{T}\frac{1}{(1+\rho)^t}\frac{C_t^{1-\theta}}{1-\theta},\tag{8.28}$$

where $\rho$ is the discount rate.

　Now consider our usual experiment of a decrease in consumption in some period, period $t$, accompanied by an increase in consumption in the next period by $1+r$ times the amount of the decrease. Optimization requires that a marginal change of this type has no effect on lifetime utility. Since the marginal utilities of consumption in periods $t$ and $t+1$ are $C_t^{-\theta}/(1+\rho)^t$ and $C_{t+1}^{-\theta}/(1+\rho)^{t+1}$, this condition is

$$\frac{1}{(1+\rho)^t}C_t^{-\theta}=(1+r)\frac{1}{(1+\rho)^{t+1}}C_{t+1}^{-\theta}.\tag{8.29}$$

We can rearrange this condition to obtain

$$\frac{C_{t+1}}{C_t}=\left(\frac{1+r}{1+\rho}\right)^{1/\theta}.\tag{8.30}$$

　This analysis implies that once we allow for the possibility that the real interest rate and the discount rate are not equal, consumption need not be a random walk: consumption is rising over time if $r$ exceeds $\rho$ and falling if $r$ is less than $\rho$. In addition, if there are variations in the real interest rate, there are variations in the predictable component of consumption growth. Hansen and Singleton (1983), Hall (1988b), Campbell and Mankiw (1989), and others therefore examine how much consumption growth responds to variations in the real interest rate. For the most part they find that it responds relatively little, which suggests that the intertemporal elasticity of substitution is low (that is, that $\theta$ is high).

### The Interest Rate and Saving in the Two-Period Case

Although an increase in the interest rate reduces the ratio of first-period to second-period consumption, it does not necessarily follow that the increase reduces first-period consumption and thereby raises saving. The complication is that the change in the interest rate has not only a substitution effect, but also an income effect. Specifically, if the individual is a net saver, the increase in the interest rate allows him or her to attain a higher path of consumption than before.

　The qualitative issues can be seen in the case where the individual lives for only two periods. For this case, we can use the standard indifference-curve diagram shown in Figure 8.2. For simplicity, assume the individual has no initial wealth. Thus in $(C_1,C_2)$ space, the individual's budget constraint goes through the point $(Y_1,Y_2)$: the individual can choose to consume his or her income each period. The slope of the budget constraint is $-(1+r)$: giving up 1 unit of first-period consumption allows the individual to increase second-period consumption by $1+r$. When $r$ rises, the budget constraint continues to go through $(Y_1,Y_2)$ but becomes steeper; thus it pivots clockwise around $(Y_1,Y_2)$.

　In panel (a), the individual is initially at the point $(Y_1,Y_2)$; that is, saving is initially zero. In this case the increase in $r$ has no income effect—the individual's initial consumption bundle continues to be on the budget constraint. Thus first-period consumption necessarily falls, and so saving necessarily rises.

　In panel (b), $C_1$ is initially less than $Y_1$, and thus saving is positive. In this case the increase in $r$ has a positive income effect—the individual can now afford strictly more than his or her initial bundle. The income effect acts to decrease saving, whereas the substitution effect acts to increase it. The overall effect is ambiguous; in the case shown in the figure, saving does not change.

　Finally, in panel (c) the individual is initially borrowing. In this case both the substitution and income effects reduce first-period consumption, and so saving necessarily rises.

　Since the stock of wealth in the economy is positive, individuals are on average savers rather than borrowers. Thus the overall income effect of a rise in the interest rate is positive. An increase in the interest rate thus has two competing effects on overall saving, a positive one through the substitution effect and a negative one through the income effect.

### Complications

This discussion appears to imply that unless the elasticity of substitution between consumption in different periods is large, increases in the interest rate are unlikely to bring about substantial increases in saving. There are two reasons, however, that the importance of this conclusion is limited.

![FIGURE 8.2](../images/chapter8/fig8-2-interest-rate-two-period-case.png)

*FIGURE 8.2　The interest rate and consumption choices in the two-period case*

　First, many of the changes we are interested in do not involve just changes in the interest rate. For tax policy, the relevant experiment is usually a change in composition between taxes on interest income and other taxes that leaves government revenue unchanged. As Problem 8.7 asks you to show, such a change has only a substitution effect, and thus necessarily shifts consumption toward the future.

　Second, and more subtly, if individuals have long horizons, small changes in saving can accumulate over time into large changes in wealth (Summers, 1981a). To see this, first consider an individual with an infinite horizon and constant labor income. Suppose that the interest rate equals the individual's discount rate. From (8.30), this means that the individual's consumption is constant. The budget constraint then implies that the individual consumes the sum of interest and labor incomes: any higher steady level of consumption implies violating the budget constraint, and any lower level implies failing to satisfy the constraint with equality. That is, the individual maintains his or her initial wealth level regardless of its value: the individual is willing to hold any amount of wealth if $r=\rho$. A similar analysis shows that if $r>\rho$, the individual's wealth grows without bound, and that if $r<\rho$, his or her wealth falls without bound. Thus the long-run supply of capital is perfectly elastic at $r=\rho$.

　Summers shows that similar, though less extreme, results hold in the case of long but finite lifetimes. Suppose, for example, that $r$ is slightly larger than $\rho$, that the intertemporal elasticity of substitution is small, and that labor income is constant. The facts that $r$ exceeds $\rho$ and that the elasticity of substitution is small imply that consumption rises slowly over the individual's lifetime. But with a long lifetime, this means that consumption is much larger at the end of life than at the beginning. But since labor income is constant, this in turn implies that the individual gradually builds up considerable savings over the first part of his or her life and gradually decumulates them over the remainder. As a result, when horizons are finite but long, wealth holdings may be highly responsive to the interest rate in the long run even if the intertemporal elasticity of substitution is small.[11]

> **[Note 11]**　Carroll (1997) shows, however, that the presence of uncertainty and precautionary saving (discussed in Sections 8.6 and 8.7) can greatly weaken this conclusion.

## 8.5　Consumption and Risky Assets

Individuals can invest in many assets, almost all of which have uncertain returns. Extending our analysis to account for multiple assets and risk raises some new issues concerning both household behavior and asset markets.

### The Conditions for Individual Optimization

Consider an individual reducing consumption in period $t$ by an infinitesimal amount and using the resulting saving to buy an asset, $i$, that produces a potentially uncertain stream of payoffs, $D^i_{t+1},D^i_{t+2},\ldots$. If the individual is optimizing, the marginal utility he or she forgoes from the reduced consumption in period $t$ must equal the expected sum of the discounted marginal utilities of the future consumption provided by the asset's payoffs. If we let $P^i_t$ denote the price of the asset, this condition is

$$u'(C_t)P^i_t=E_t\left[\sum_{k=1}^{\infty}\frac{1}{(1+\rho)^k}u'(C_{t+k})D^i_{t+k}\right]\quad\text{for all }i.\tag{8.31}$$

To see the implications (8.31), suppose the individual holds the asset for only one period, and define the return on the asset, $r^i_{t+1}$, by $r^i_{t+1}=(D^i_{t+1}/P^i_t)-1$. (Note that here the payoff to the asset, $D^i_{t+1}$, includes not only any dividend payouts in period $t+1$, but also any proceeds from selling the asset.) Then (8.31) becomes

$$u'(C_t)=\frac{1}{1+\rho}E_t\left[(1+r^i_{t+1})u'(C_{t+1})\right]\quad\text{for all }i.\tag{8.32}$$

Since the expectation of the product of two variables equals the product of their expectations plus their covariance, we can rewrite this expression as

$$\begin{aligned}u'(C_t)=\frac{1}{1+\rho}\Big\{&E_t\left[1+r^i_{t+1}\right]E_t\left[u'(C_{t+1})\right]\\&+\operatorname{Cov}_t\left(1+r^i_{t+1},u'(C_{t+1})\right)\Big\}\quad\text{for all }i,\end{aligned}\tag{8.33}$$

where $\operatorname{Cov}_t(\bullet)$ is covariance conditional on information available at time $t$.

　If we assume that utility is quadratic, $u(C)=C-aC^2/2$, then the marginal utility of consumption is $1-aC$. Using this to substitute for the covariance term in (8.33), we obtain

$$u'(C_t)=\frac{1}{1+\rho}\left\{E_t\left[1+r^i_{t+1}\right]E_t\left[u'(C_{t+1})\right]-a\operatorname{Cov}_t\left(1+r^i_{t+1},C_{t+1}\right)\right\}.\tag{8.34}$$

　Equation (8.34) implies that in deciding whether to hold more of an asset, the individual is not concerned with how risky the asset is: the variance of the asset's return does not appear in (8.34). Intuitively, a marginal increase in holdings of an asset that is risky, but whose risk is not correlated with the overall risk the individual faces, does not increase the variance of the individual's consumption. Thus in evaluating that marginal decision, the individual considers only the asset's expected return.

　More generally, (8.34) implies that the aspect of riskiness that matters to the decision of whether to hold more of an asset is the relation between the asset's payoff and consumption. A central message of this analysis is that hedging risks is crucial to optimal portfolio choices. A steelworker whose future labor income depends on the health of the U.S. steel industry should avoid—or better yet, sell short—assets whose returns are positively correlated with the fortunes of the steel industry, such as shares in U.S. steel companies. Instead the worker should invest in assets whose returns move inversely with the health of the U.S. steel industry, such as foreign steel companies or U.S. aluminum companies.

　One implication of this analysis is that individuals should exhibit no particular tendency to hold shares of companies that operate in the individuals' own countries. In fact, because the analysis implies that individuals should avoid assets whose returns are correlated with other sources of risk to their consumption, it implies that their holdings should be skewed against domestic companies. For example, for plausible parameter values it predicts that the typical person in the United States should sell U.S. stocks short (Baxter and Jermann, 1997). In fact, however, individuals' portfolios are very heavily skewed toward domestic companies (French and Poterba, 1991). This pattern is known as *home bias*.

### Example: Asset Holdings with a Mean-Variance Objective
Function

To better understand household behavior in the presence of uncertain returns and multiple assets, it may help to consider a concrete example. A household lives for two periods, with objective function $u(C_1)+\beta E[u(C_2)]$. Assume that $u(C)$ can be written as a function of the mean and variance of $C$.[12] The household has no labor income. Instead, it is endowed with wealth of $W$ to allocate among four uses: first-period consumption and three assets. Asset 0 is completely safe, with rate of return $r_0$. Assets 1 and 2 are risky. Let $r_i$ denote the realized return on asset $i$; $\mu_1$ and $\mu_2$ the means of $r_1$ and $r_2$; and $\Sigma$ the variance-covariance matrix of the returns on the two risky assets. Finally, the household can hold negative as well as positive amounts of individual assets. Although the assumption that the household can sell assets short as easily as it can purchase them is obviously unrealistic, it simplifies the analysis greatly.

　To see the main messages of the example, it turns out to be enough to consider only a portion of the household's full optimization problem. Specifically, since the household's objective function is increasing in the mean of second-period consumption and decreasing in its variance, a necessary condition for optimization is that, given first-period consumption and the mean of second-period consumption, the variance of second-period consumption is as low as possible. To analyze this component of the household's problem, we need to find expressions for the mean and variance of $C_2$. Let $X_i$ denote the household's holdings of risky asset $i$. The household's budget constraint implies that its holdings of the safe asset are $W-(C_1+X_1+X_2)$. We can therefore write its second-period consumption as

$$\begin{aligned}C_2&=(1+r_0)\left[W-(C_1+X_1+X_2)\right]+(1+r_1)X_1+(1+r_2)X_2\\&=(1+r_0)(W-C_1)+(r_1-r_0)X_1+(r_2-r_0)X_2.\end{aligned}\tag{8.35}$$

In this expression, the coefficients on $X_1$ and $X_2$ are the differences between the returns on the risky assets and the risk-free return—that is, they are the assets' *excess returns*. Since (8.35) shows that it is excess returns that matter for how investments in the risky assets affect the household's consumption, for simplicity we normalize the risk-free return, $r_0$, to zero. Thus the excess returns on the risky assets are simply $r_1$ and $r_2$, and (8.35) becomes

$$C_2=(W-C_1)+r_1X_1+r_2X_2.\tag{8.36}$$

The mean and variance of $C_2$ are therefore

$$E[C_2]=(W-C_1)+\mu_1X_1+\mu_2X_2,\tag{8.37}$$

$$\operatorname{Var}(C_2)=\sigma_1^2X_1^2+\sigma_2^2X_2^2+2\sigma_{12}X_1X_2,\tag{8.38}$$

where the $\sigma_i^2$'s are the variances of the asset returns (that is, the diagonal elements of $\Sigma$), and $\sigma_{12}$ is their covariance (the off-diagonal element of $\Sigma$).

　This analysis implies that the Lagrangian for the problem of minimizing the variance of $C_2$ subject to obtaining a given mean, $\bar{C}_2$, is

$$\mathcal{L}=\sigma_1^2X_1^2+\sigma_2^2X_2^2+2\sigma_{12}X_1X_2+\lambda\{\bar{C}_2-[(W-C_1)+\mu_1X_1+\mu_2X_2]\}.\tag{8.39}$$

The first-order conditions for $X_1$ and $X_2$ are

$$2\sigma_1^2X_1+2\sigma_{12}X_2-\lambda\mu_1=0,\tag{8.40}$$

$$2\sigma_2^2X_2+2\sigma_{12}X_1-\lambda\mu_2=0.\tag{8.41}$$

Straightforward algebra then gives us

$$X_1=\frac{\sigma_2^2\mu_1-\sigma_{12}\mu_2}{\sigma_1^2\sigma_2^2-\sigma_{12}^2}\frac{\lambda}{2},\tag{8.42}$$

$$X_2=\frac{\sigma_1^2\mu_2-\sigma_{12}\mu_1}{\sigma_1^2\sigma_2^2-\sigma_{12}^2}\frac{\lambda}{2}.\tag{8.43}$$

　To interpret these conditions, consider first what happens if $\sigma_{12}=0$ (that is, if the returns on the two assets are uncorrelated). In this case, the household's holdings of asset $i$ are

$$X_i=\frac{\mu_i\lambda}{2\sigma_i^2}.\tag{8.44}$$

Equation (8.44) shows that when asset returns are uncorrelated, the household's holdings of a risky asset are proportional to its expected excess return and inversely proportional to its variance. In addition, a higher value of $\lambda$, which corresponds to the household placing a greater weight on mean consumption relative to its variance (or, equivalently, to lower risk aversion) increases the household's holdings of risky assets.

　Recall that our general analysis of optimal asset holdings shows that what enters the household's Euler equation for optimal holdings of an asset is the covariance of the asset's return with the marginal utility of consumption, not the variance of the asset's return (see equation [8.33]). It is therefore natural to wonder why the variance enters the expression for optimal asset holdings in our example. The answer is that the covariance of an asset's return with consumption (and hence with the marginal utility of consumption) is not exogenous but a function of asset holdings, and that that relationship depends on the variance of the return. To see this, continue to consider the case of $\sigma_{12}=0$. Assume $\mu_1>0$, and think about the household's decision of how much of asset 1 to buy. If it buys none, then the asset's return is uncorrelated with its consumption. Since the expected excess return on the asset is positive, the household therefore wants to buy some of the asset regardless of the variance of its return. But as its holdings of the asset increase from zero, the covariance between the return on the asset and the household's consumption becomes positive. And for given positive holdings of the asset, that covariance is increasing in the variance of the asset's return: equation (8.35), $C_2=(W-C_1)+r_1X_1+r_2X_2$, implies that in the case of uncorrelated asset returns, $\operatorname{Cov}(C_2,r_1)=X_1\sigma_1^2$. As a result, although a higher variance of the return does not affect the household's decision of whether to buy the asset at all, it does affect the amount it decides to buy.

　Equations (8.42) and (8.43) also show how the correlation between asset returns affects asset holdings. Consider, for example, a small increase in $\sigma_{12}$ from zero. Equation (8.42) shows

$$\begin{aligned}\left.\frac{\partial X_1}{\partial\sigma_{12}}\right|_{\sigma_{12}=0}&=\frac{-\mu_2}{\sigma_1^2\sigma_2^2}\frac{\lambda}{2}\\&=\frac{-X_2}{\sigma_1^2},\end{aligned}\tag{8.45}$$

where the second line uses (8.43) evaluated at $\sigma_{12}=0$. That is, if the returns on the two assets become positively correlated and the household is holding a positive amount of asset 2, asset 1 becomes less attractive, and so the household holds less of it.

　Finally, it is easy to extend the analysis to the case of $N$ risky assets. Let $\mu$ denote the vector of expected excess returns, $[\mu_1,\mu_2,\ldots,\mu_N]$, and $X$ the vector of risky asset holdings, $[X_1,X_2,\ldots,X_N]$. As before, $\Sigma$ denotes the variance-covariance matrix of returns on the risky assets. Then the Lagrangian for the variance-minimization problem is

$$\mathcal{L}=X'\Sigma X+\lambda\{\bar{C}_2-[(W-C_1)+\mu'X]\}.\tag{8.46}$$

The set of first-order conditions for the $X_i$'s is given by

$$2X'\Sigma=\lambda\mu,\tag{8.47}$$

which implies

$$X=\frac{\lambda}{2}\Sigma^{-1}\mu.\tag{8.48}$$

### The Mutual Fund Separation Theorem

One interesting feature of equations (8.42)–(8.43) in the case of two risky assets, and of equation (8.48) in the more general case, involves the effect of changes in the weight the household places on the mean of consumption relative to its variance. One might think that if one household is more risk averse than another, the composition of its holdings of risky assets will be more skewed toward assets with lower risk. Our analysis shows that this intuition is wrong: a fall in $\lambda$ (that is, a lower weight on the mean relative to the variance) leads to an equal proportional fall in the household's holdings of all risky assets. That is, greater risk aversion leads to an increase in holdings of the safe asset relative to risky assets, but not to a reallocation of relative holdings among different risky assets (Tobin, 1958).

　This result is known as the *mutual fund separation theorem*. The theorem states that (when preferences are mean-variance and there is a completely riskless asset), there is an optimal allocation of holdings of risky assets whose proportions are independent of the household's preferences concerning risk and return—that is, there is an optimal “mutual fund” of risky assets. Differences in preferences lead only to differences in the allocation of wealth between the safe asset and the mutual fund.

　To see the intuition for the theorem, consider an arbitrary portfolio of risky assets, and let $S$ denote the household's total saving, $W-C_1$. If the household buys none of the portfolio and puts all its saving in the safe asset, its second-period consumption has mean $S$ (since we have normalized the return on the safe asset to zero) and standard deviation zero. As the household moves some of its saving out of the safe asset and into the portfolio of risky assets, both the mean and the standard deviation of its second-period consumption change linearly with the amount invested in the portfolio. Thus as the household shifts out of the safe asset and into the portfolio, the mean and standard deviation of its second-period consumption move along a line (in standard deviation of $C_2$—mean of $C_2$ space) from $(0,S)$. This analysis implies that every possible portfolio gives the household access to a line from $(0,S)$ on the standard deviation—mean plane. Crucially, every household prefers to be on a higher line than a lower one, and so every household chooses the portfolio with the highest slope. Concretely, every household chooses the portfolio with the highest ratio of expected excess return to standard deviation of the return; in the terminology of finance, they choose the portfolio with the highest *Sharpe ratio*. Households' preferences about risk versus return then determine where on the line they choose to be—that is, how they divide their saving between the safe asset and the risky portfolio.

### The Consumption CAPM

So far, our analysis of financial markets takes assets' expected returns as given. But individuals' demands for assets determine these expected returns. If, for example, an asset's payoff is highly correlated with consumption, its price must be driven down to the point where its expected return is high for individuals to hold it.

　To see the implications of this observation for asset prices, suppose that all individuals are the same, and return to the general first-order condition, (8.31). Solving this expression for $P^i_t$ yields

$$P^i_t=E_t\left[\sum_{k=1}^{\infty}\frac{1}{(1+\rho)^k}\frac{u'(C_{t+k})}{u'(C_t)}D^i_{t+k}\right].\tag{8.49}$$

The term $[1/(1+\rho)^k]u'(C_{t+k})/u'(C_t)$ shows how the consumer values future payoffs, and therefore how much he or she is willing to pay for various assets. It is referred to as the *pricing kernel* or *stochastic discount factor*. Similarly, if we assume quadratic utility, we can find the implications of our analysis for expected returns by solving (8.34) for $E_t[1+r^i_{t+1}]$:

$$E_t\left[1+r^i_{t+1}\right]=\frac{1}{E_t\left[u'(C_{t+1})\right]}\left[(1+\rho)u'(C_t)+a\operatorname{Cov}_t\left(1+r^i_{t+1},C_{t+1}\right)\right].\tag{8.50}$$

Equation (8.50) states that the higher the covariance of an asset's payoff with consumption, the higher its expected return.

　We can simplify (8.50) by considering the return on a risk-free asset. If the payoff to an asset is certain, then the covariance of its payoff with consumption is zero. Thus the risk-free rate, $\bar{r}_{t+1}$, satisfies

$$1+\bar{r}_{t+1}=\frac{(1+\rho)u'(C_t)}{E_t\left[u'(C_{t+1})\right]}.\tag{8.51}$$

Subtracting (8.51) from (8.50) gives

$$E_t\left[r^i_{t+1}\right]-\bar{r}_{t+1}=\frac{a\operatorname{Cov}_t\left(1+r^i_{t+1},C_{t+1}\right)}{E_t\left[u'(C_{t+1})\right]}.\tag{8.52}$$

Equation (8.52) states that the expected-return premium that an asset must offer relative to the risk-free rate is proportional to the covariance of its return with consumption.

　This model of the determination of expected asset returns is known as the *consumption capital-asset pricing model*, or *consumption CAPM*. The coefficient from a regression of an asset's return on consumption growth is known as its *consumption beta*. Thus the central prediction of the consumption CAPM is that the premiums that assets offer are proportional to their consumption betas (Breeden, 1979).[13]

　Finally, note that although this analysis makes asset prices endogenous, it still takes the distribution of payoffs (the $D^i_{t+k}$'s) and their covariances with consumption as given. Thus the analysis is still partial-equilibrium. We will have to wait until Section 10.1 for a model that fully endogenizes asset prices.

### Empirical Application: The Equity-Premium Puzzle

One of the most important implications of this analysis of assets' expected returns concerns the case where the risky asset is a broad portfolio of stocks. To see the issues involved, it is easiest to return to the Euler equation, (8.32), and to assume that individuals have constant-relative-risk-aversion utility rather than quadratic utility. With this assumption, the Euler equation becomes

$$C_t^{-\theta}=\frac{1}{1+\rho}E_t\left[(1+r^i_{t+1})C_{t+1}^{-\theta}\right],\tag{8.53}$$

where $\theta$ is the coefficient of relative risk aversion. If we divide both sides by $C_t^{-\theta}$ and multiply both sides by $1+\rho$, this expression becomes

$$1+\rho=E_t\left[(1+r^i_{t+1})\frac{C_{t+1}^{-\theta}}{C_t^{-\theta}}\right].\tag{8.54}$$

　Finally, it is convenient to let $g^c_{t+1}$ denote the growth rate of consumption from $t$ to $t+1$, $(C_{t+1}/C_t)-1$, and to omit the time subscripts. Thus we have

$$E[(1+r^i)(1+g^c)^{-\theta}]=1+\rho.\tag{8.55}$$

　To see the implications of (8.55), take a second-order Taylor approximation of the left-hand side around $r=g=0$. Computing the relevant derivatives yields

$$(1+r)(1+g)^{-\theta}\simeq1+r-\theta g-\theta gr+\frac{1}{2}\theta(\theta+1)g^2.\tag{8.56}$$

Thus we can rewrite (8.55) as

$$\begin{aligned}E[r^i]-\theta E[g^c]-\theta\{E[r^i]E[g^c]+\operatorname{Cov}(r^i,g^c)\}\\&\quad+\frac{1}{2}\theta(\theta+1)\{(E[g^c])^2+\operatorname{Var}(g^c)\}\simeq\rho.\end{aligned}\tag{8.57}$$

When the time period involved is short, the $E[r^i]E[g^c]$ and $(E[g^c])^2$ terms are small relative to the others.[14] Omitting these terms and solving the resulting expression for $E[r^i]$ yields

$$E[r^i]\simeq\rho+\theta E[g^c]+\theta\operatorname{Cov}(r^i,g^c)-\frac{1}{2}\theta(\theta+1)\operatorname{Var}(g^c).\tag{8.58}$$

Equation (8.58) implies that the difference between the expected returns on two assets, $i$ and $j$, satisfies

$$\begin{aligned}E[r^i]-E[r^j]&=\theta\operatorname{Cov}(r^i,g^c)-\theta\operatorname{Cov}(r^j,g^c)\\&=\theta\operatorname{Cov}(r^i-r^j,g^c).\end{aligned}\tag{8.59}$$

　In a famous paper, Mehra and Prescott (1985) show that it is difficult to reconcile observed returns on stocks and bonds with equation (8.59). Mankiw and Zeldes (1991) report a simple calculation that shows the essence of the problem. For the United States during the period 1890–1979 (which is the sample that Mehra and Prescott consider), the difference between the average return on the stock market and the return on short-term government debt—the *equity premium*—is about 6 percentage points. Over the same period, the standard deviation of the growth of consumption (as measured by real purchases of nondurables and services) is 3.6 percentage points, and the standard deviation of the excess return on the market is 16.7 percentage points; the correlation between these two quantities is 0.40. These figures imply that the covariance of consumption growth and the excess return on the market is 0.40(0.036)(0.167), or 0.0024.

　Equation (8.59) therefore implies that the coefficient of relative risk aversion needed to account for the equity premium is the solution to $0.06=\theta(0.0024)$, or $\theta=25$. This is an extraordinary level of risk aversion; it implies, for example, that individuals would rather accept a 17 percent reduction in consumption with certainty than risk a 50-50 chance of a 20 percent reduction. As Mehra and Prescott describe, other evidence suggests that risk aversion is much lower than this. Among other things, such a high degree of aversion to variations in consumption makes it puzzling that the average risk-free rate is close to zero despite the fact that consumption is growing over time.

　Furthermore, the equity-premium puzzle has become more severe in the period since Mehra and Prescott identified it. From 1979 to 2015, the average equity premium is 8 percentage points, which is somewhat higher than in Mehra and Prescott's sample period. More importantly, consumption growth has become more stable and less correlated with returns: the standard deviation of consumption growth over this period is 1.3 percentage points, the standard deviation of the excess market return is 16.8 percentage points, and the correlation between these two quantities is 0.33. These figures imply a coefficient of relative risk aversion of 0.08/[0.33(0.013)(0.168)], or about 103.

　The large equity premium, particularly when coupled with the low risk-free rate, is thus difficult to reconcile with household optimization. This *equity-premium puzzle* has stimulated a large amount of research, and many explanations for it have been proposed. No clear resolution of the puzzle has been provided, however.[15]

> **[Note 12]**　A simple case where this occurs is when $u(\bullet)$ is quadratic: if $u(C)=C-\frac{1}{2}aC^2$, then $E[u]=E[C]-\frac{1}{2}(E[C])^2-\frac{1}{2}a\operatorname{Var}(C)$. But as Problem 8.14 asks you to show, it also occurs if $u(\bullet)$ has the constant-absolute-risk-aversion form and asset returns are normally distributed.

> **[Note 13]**　The original CAPM assumes that investors are concerned with the mean and variance of the return on their portfolio rather than the mean and variance of consumption. That version of the model therefore focuses on *market betas*—that is, coefficients from regressions of assets' returns on the returns on the market portfolio—and predicts that expected-return premiums are proportional to market betas.

> **[Note 14]**　Indeed, for the continuous-time case, one can derive equation (8.58) without any approximations.

> **[Note 15]**　Proposed explanations include incomplete markets and transactions costs (Mankiw, 1986; Mankiw and Zeldes, 1991; Heaton and Lucas, 1996; Luttmer, 1999; and Problem 8.11); habit formation (Constantinides, 1990; Campbell and Cochrane, 1999); nonexpected utility (Weil, 1989b; Epstein and Zin, 1991; Bekaert, Hodrick, and Marshall, 1997); concern about equity returns for reasons other than just their implications for consumption (Benartzi and Thaler, 1995; Barberis, Huang, and Santos, 2001); gradual adjustment of consumption (Gabaix and Laibson, 2001; Parker, 2001); and a small probability of a catastrophic decline in consumption and equity prices (Barro, 2006).

## 8.6　Beyond the Permanent-Income
Hypothesis

The permanent-income hypothesis provides appealing explanations of many important features of consumption. For example, it explains why temporary tax cuts appear to have much smaller effects than permanent ones, and it accounts for many features of the relationship between current income and consumption, such as those described in Section 8.1.

　Yet there are also important features of consumption that appear inconsistent with the permanent-income hypothesis. For example, as described in Section 8.3, both macroeconomic and microeconomic evidence suggest that consumption often responds to predictable changes in income. And as we just saw, simple models of consumer optimization cannot account for the equity premium.

　Indeed, the permanent-income hypothesis fails to explain some central features of consumption behavior. One of the hypothesis's key predictions is that there should be no relation between the expected growth of an individual's income over his or her lifetime and the expected growth of his or her consumption: consumption growth is determined by the real interest rate and the discount rate, not by the time pattern of income.

### Background: Buffer-Stock Saving

　Carroll and Summers (1991) present extensive evidence that this prediction is incorrect. For example, individuals in countries where income growth is high typically have high rates of consumption growth over their lifetimes, and individuals in slowly growing countries typically have low rates of consumption growth. Similarly, typical lifetime consumption patterns of individuals in different occupations tend to match typical lifetime income patterns in those occupations. Managers and professionals, for example, generally have earnings profiles that rise steeply until middle age and then level off; their consumption profiles follow a similar pattern.

　More generally, most households have little wealth, and their consumption approximately tracks their income. As a result, as described in Section 8.3, their current income has a large role in determining their consumption. Nonetheless, these households have a small amount of saving that they use in the event of sharp falls in income or emergency spending needs. In the terminology of Deaton (1991), most households exhibit *buffer-stock* saving behavior. As a result, a small fraction of households hold the vast majority of wealth.

　These failings of the permanent-income hypothesis have motivated a large amount of work on extensions or alternatives to the theory. Three ideas that have received particular attention are precautionary saving, liquidity constraints, and departures from full optimization. This section touches on some of the issues raised by these ideas.[16]

> **[Note 16]**　Four extensions of the permanent-income hypothesis that we will not discuss are durability of consumption goods, habit formation, nonexpected utility, and complementarity between consumption and employment. For durability, see Mankiw (1982); Caballero (1990, 1993); Eberly (1994); and Problem 8.12. For habit formation, see Carroll, Overland, and Weil (1997); Dynan (2000); Fuhrer (2000); and Problem 8.13. For nonexpected utility, see Weil (1989b, 1990) and Epstein and Zin (1991). For complementarity, see Benhabib, Rogerson, and Wright (1991), Baxter and Jermann (1999), and Aguiar and Hurst (2005).

### Precautionary Saving

Recall that our derivation of the random-walk result in Section 8.2 was based on the assumption that utility is quadratic. Quadratic utility implies, however, that marginal utility reaches zero at some finite level of consumption and then becomes negative. It also implies that the utility cost of a given variance of consumption is independent of the level of consumption. This means that, since the marginal utility of consumption is declining, individuals have increasing absolute risk aversion: the amount of consumption they are willing to give up to avoid a given amount of uncertainty about the level of consumption rises as they become wealthier. These difficulties with quadratic utility suggest that marginal utility falls more slowly as consumption rises. That is, the third derivative of utility is almost certainly positive rather than zero.

　To see the effects of a positive third derivative, assume that both the real interest rate and the discount rate are zero, and consider again the Euler equation relating consumption in consecutive periods, equation (8.23): $u'(C_t)=E_t[u'(C_{t+1})]$. As described in Section 8.2, if utility is quadratic, marginal utility is linear, and so $E_t[u'(C_{t+1})]$ equals $u'(E_t[C_{t+1}])$. Thus in this case, the Euler equation reduces to $C_t=E_t[C_{t+1}]$. But if $u'''(\bullet)$ is positive, then $u'(C)$ is a convex function of $C$. In this case, $E_t[u'(C_{t+1})]$ exceeds $u'(E_t[C_{t+1}])$. But this means that if $C_t$ and $E_t[C_{t+1}]$ are equal, $E_t[u'(C_{t+1})]$ is greater than $u'(C_t)$, and so a marginal reduction in $C_t$ increases expected utility. Thus the combination of a positive third derivative of the utility function and uncertainty about future income reduces current consumption, and thus raises saving. This saving is known as *precautionary saving* (Leland, 1968).

　Panel (a) of Figure 8.3 shows the impact of uncertainty and a positive third derivative of the utility function on the expected marginal utility of consumption. Since $u''(C)$ is negative, $u'(C)$ is decreasing in $C$. And since $u'''(C)$ is positive, $u'(C)$ declines less rapidly as $C$ rises. If consumption takes on only two possible values, $C_L$ and $C_H$, each with probability $\frac{1}{2}$, the expected marginal utility of consumption is the average of marginal utility at these two values. In terms of the diagram, this is shown by the midpoint of the line connecting $u'(C_L)$ and $u'(C_H)$. As the diagram shows, the fact that $u'(C)$ is convex implies that this quantity is larger than marginal utility at the average value of consumption, $(C_L+C_H)/2$.

　Panel (b) depicts an increase in uncertainty. In particular, the low value of consumption, $C_L$, falls, and the high value, $C_H$, rises, with no change in their mean. When the high value of consumption rises, the fact that $u'''(C)$ is positive means that marginal utility falls relatively little; but when the low value falls, the positive third derivative magnifies the rise in marginal utility. As a result, the increase in uncertainty raises expected marginal utility for a given value of expected consumption. Thus the increase in uncertainty raises the incentive to save.

![FIGURE 8.3](../images/chapter8/fig8-3-third-derivative-marginal-utility.png)

*FIGURE 8.3　The effects of a positive third derivative of the utility function on the expected marginal utility of consumption*

　An important question, of course, is whether precautionary saving is quantitatively important. To address this issue, recall equation (8.58) from our analysis of the equity premium: $E[r^i]\simeq\rho+\theta E[g^c]+\theta\operatorname{Cov}(r^i,g^c)-\frac{1}{2}\theta(\theta+1)\operatorname{Var}(g^c)$. If we consider a risk-free asset and assume $\bar{r}=\rho$ for simplicity, this expression becomes

$$\rho\simeq\rho+\theta E[g^c]-\frac{1}{2}\theta(\theta+1)\operatorname{Var}(g^c),\tag{8.60}$$

or

$$E[g^c]\simeq\frac{1}{2}(\theta+1)\operatorname{Var}(g^c).\tag{8.61}$$

Thus the impact of precautionary saving on expected consumption growth depends on the variance of consumption growth and the coefficient of relative risk aversion.[17] If both are substantial, precautionary saving can have a large effect on expected consumption growth. If the coefficient of relative risk aversion is 4 (which is toward the high end of values that are viewed as plausible), and the standard deviation of households' uncertainty about their consumption 1 year ahead is 0.1 (which is consistent with the evidence in Dynan, 1993, and Carroll, 1992), (8.61) implies that precautionary saving raises expected consumption growth by $\frac{1}{2}(4+1)(0.1)^2$, or 2.5 percentage points.

> **[Note 17]**　For a general utility function, the $\theta+1$ term is replaced by $-Cu'''(C)/u''(C)$.

　This analysis implies that precautionary saving raises expected consumption growth; that is, it decreases current consumption and thus increases saving. But one of the basic features of household behavior we are trying to understand is that most households save very little. Carroll (1992, 1997) argues that the key to understanding this phenomenon is a combination of a precautionary motive for saving and a high discount rate. The high discount rate acts to decrease saving, offsetting the effect of the precautionary-saving motive.

　This hypothesis does not, however, provide a reason for the two forces to approximately balance, so that savings are typically close to zero. Rather, this view implies that households that are particularly impatient, that have particularly steep paths of expected income, or that have particularly weak precautionary-saving motives will have consumption far in excess of income early in life. Explaining the fact that there are not many such households requires something further.[18]

> **[Note 18]**　Carroll points out that an extreme precautionary-saving motive can in fact account for the fact that there are not many such households. Suppose the marginal utility of consumption approaches infinity as consumption approaches some low level, $C_0$. Then households will make certain their consumption is always above this level. As a result, they will choose to limit their debt if there is *any* chance of their income path being only slightly above the level that would finance steady consumption at $C_0$. But plausible changes in assumptions (such as introducing income-support programs or assuming large but finite marginal utility at $C_0$) eliminate this result.

### Liquidity Constraints

The permanent-income hypothesis assumes that individuals can borrow at the same interest rate at which they can save as long as they eventually repay their loans. Yet the interest rates that households pay on credit card debt, automobile loans, and other borrowing are often much higher than the rates they obtain on their savings. In addition, some individuals are unable to borrow more at any interest rate.

　Liquidity constraints can raise saving in two ways. First, and most obviously, whenever a liquidity constraint is binding, it causes the individual to consume less than he or she otherwise would. Second, even if the constraints are not currently binding, the fact that they may bind in the future reduces current consumption. Suppose, for example, there is some chance of low income in the next period. If there are no liquidity constraints and income turns out to be low, the individual can borrow to avoid a sharp fall in consumption. If there are liquidity constraints, however, a large fall in income causes a large fall in consumption unless the individual has savings. Thus liquidity constraints cause individuals to save as insurance against the effects of future falls in income.

　These points can be seen in a three-period model of the consumption behavior of an individual who may be liquidity-constrained. For concreteness, assume that the constraint takes the form that the individual cannot borrow at all. And to distinguish the effects of liquidity constraints from precautionary saving, assume that the instantaneous utility function is quadratic. In addition, continue to assume that the real interest rate and the discount rate are zero.

　Begin by considering the individual's behavior in period 2. Let $A_t$ denote assets at the end of period $t$. Since the individual lives for only three periods, $C_3$ equals $A_2+Y_3$, which in turn equals $A_1+Y_2+Y_3-C_2$. The individual's expected utility over the last two periods of life as a function of his or her choice of $C_2$ is therefore

$$\begin{aligned}U=&\left(C_2-\frac{1}{2}aC_2^2\right)+E_2\Big[(A_1+Y_2+Y_3-C_2)\\&-\frac{1}{2}a(A_1+Y_2+Y_3-C_2)^2\Big].\end{aligned}\tag{8.62}$$

The derivative of this expression with respect to $C_2$ is

$$\begin{aligned}\frac{\partial U}{\partial C_2}&=1-aC_2-(1-aE_2[A_1+Y_2+Y_3-C_2])\\&=a(A_1+Y_2+E_2[Y_3]-2C_2).\end{aligned}\tag{8.63}$$

This expression is positive for $C_2<(A_1+Y_2+E_2[Y_3])/2$, and negative otherwise. Thus, as we know from our earlier analysis, if the liquidity constraint does not bind, the individual chooses $C_2=(A_1+Y_2+E_2[Y_3])/2$. But if it does bind, he or she sets consumption to the maximum attainable level, which is $A_1+Y_2$. Thus,

$$C_2=\min\left\{\frac{A_1+Y_2+E_2[Y_3]}{2},A_1+Y_2\right\}.\tag{8.64}$$

Thus the liquidity constraint reduces current consumption if it is binding.

　Now consider the first period. If the liquidity constraint is not binding that period, the individual has the option of marginally raising $C_1$ and paying for this by reducing $C_2$. Thus if the individual's assets are not literally zero, the usual Euler equation holds. With the specific assumptions we are making, this means that $C_1$ equals the expectation of $C_2$.

　But the fact that the Euler equation holds does not mean that the liquidity constraints do not affect consumption. Equation (8.64) implies that if the probability that the liquidity constraint will bind in the second period is strictly positive, the expectation of $C_2$ as of period 1 is strictly less than the expectation of $(A_1+Y_2+E_2[Y_3])/2$. Now note that $A_1$ is given by $A_0+Y_1-C_1$, and that the law of iterated projections implies that $E_1[E_2[Y_3]]$ equals $E_1[Y_3]$. Thus,

$$C_1<\frac{A_0+Y_1+E_1[Y_2]+E_1[Y_3]-C_1}{2}.\tag{8.65}$$

Adding $C_1/2$ to both sides of this expression and then multiplying by $\frac{2}{3}$ yields

$$C_1<\frac{A_0+Y_1+E_1[Y_2]+E_1[Y_3]}{3}.\tag{8.66}$$

Thus even when the liquidity constraint does not bind currently, the possibility that it will bind in the future reduces consumption.

　Finally, if the value of $C_1$ that satisfies $C_1=E_1[C_2]$ (given that $C_2$ is determined by [8.64]) is greater than the individual's period-1 resources, $A_0+Y_1$, the first-period liquidity constraint is binding; in this case the individual consumes $A_0+Y_1$.

　Thus liquidity constraints alone, like precautionary saving alone, raise saving. Explaining why household wealth is often low on the basis of liquidity constraints therefore again requires appealing to a high discount rate. As before, the high discount rate tends to make households want to have high consumption. But with liquidity constraints, consumption cannot systematically exceed income early in life. Instead, households are constrained, and so their consumption follows their income.

　The combination of liquidity constraints and impatience can also explain why households typically have some savings. When there are liquidity constraints, a household with no wealth faces asymmetric risks from increases and decreases in income even if its utility is quadratic. A large fall in income forces a corresponding fall in consumption, and thus a large rise in the marginal utility of consumption. In contrast, a large rise in income causes the household to save, and thus leads to only a moderate fall in marginal utility. This is precisely the reason that the possibility of future liquidity constraints lowers consumption. Researchers who have examined this issue quantitatively, however, generally find that this effect is not large enough to account for even the small savings we observe. Thus they typically introduce a precautionary-saving motive as well. The positive third derivative of the utility function increases consumers' desire to insure themselves against the fall in consumption that would result from a fall in income, and so increases the consumers' savings beyond what would come about from liquidity constraints and quadratic utility alone.[19]

> **[Note 19]**　Gourinchas and Parker (2002) extend the analysis of impatience, liquidity constraints, and precautionary savings to the life cycle. Even a fairly impatient household wants to avoid a large drop in consumption at retirement. Gourinchas and Parker find that as a result, it appears that most households are mainly buffer-stock savers early in life but begin accumulating savings for retirement once they reach middle age.

### Empirical Application: Credit Limits and Borrowing

In the absence of liquidity constraints, an increase in the amount a particular lender is willing to lend will not affect consumption. But if there are binding liquidity constraints, such an increase will increase the consumption of households that are borrowing as much as they can. Moreover, by making it less likely that households will be up against their borrowing constraints in the future, the increase may raise the consumption of households that are not currently at their constraints.

　Gross and Souleles (2002) test these predictions by examining the impact of changes in the credit limits on households' credit cards. Their basic regression takes the form:

$$\Delta B_{it}=b_0\Delta L_{it}+b_1\Delta L_{i,t-1}+\cdots+b_{12}\Delta L_{i,t-12}+a'X_{it}+e_{it}.\tag{8.67}$$

Here $i$ indexes households and $t$ months, $B$ is interest-incurring credit-card debt, $L$ is the credit limit, and $X$ is a vector of control variables.

　An obvious concern about equation (8.67) is that credit-card issuers might tend to raise credit limits when cardholders are more likely to borrow more. That is, there might be correlation between $e$, which captures other influences on borrowing, and the $\Delta L$ terms. Gross and Souleles take various approaches to dealing with this problem. For example, in most specifications they exclude cases where cardholders request increases in their borrowing limits. Their most compelling approach uses institutional features of how card issuers adjust credit limits that induce variation in $\Delta L$ that is almost certainly unrelated to variations in $e$. Most issuers are unlikely to raise a card's credit limit for a certain number of months after a previous increase, with different issuers doing this for different numbers of months. Gross and Souleles therefore introduce a set of dummy variables, $D^{jn}$, where $D^{jn}_{it}$ equals 1 if and only if household $i$'s card is from issuer $j$ and $i$'s credit limit was increased $n$ months before month $t$. They then estimate (8.67) by instrumental variables, using the $D^{jn}$'s as the instruments.

　For Gross and Souleles's basic instrumental-variables specification, the sum of the estimated $b$'s in (8.67) is 0.111, with a standard error of 0.018. That is, a one-dollar increase in the credit limit is associated with an 11-cent increase in borrowing after 12 months. This estimate is highly robust to the estimation technique, control variables, and sample.[20]

> **[Note 20]**　Gross and Souleles have data on borrowers' other credit-card debt; they find no evidence that the increased borrowing in response to the increases in credit limits lowers other credit-card debt. However, since they do not have complete data on households' balance sheets, they cannot rule out the possibility that the increased borrowing is associated with lower debt of other types or increased asset holdings. But they argue that since interest rates on credit-card debt are quite high, this effect is unlikely to be large.

　Gross and Souleles then ask whether the increased borrowing is confined to households that are borrowing as much as they can. To do this, they split the sample by the utilization rate (the ratio of the credit-card balance to the credit limit) in month $t-13$ (the month before the earliest $\Delta L$ term in [8.67]). For households with initial utilization rates above 90 percent, the sum of the $b$'s is very large: 0.452 (with a standard error of 0.125). Crucially, however, it remains clearly positive for households with lower utilization rates: 0.158 (with a standard error of 0.060) when the utilization rate is between 50 and 90 percent, and 0.068 (with a standard error of 0.018) when the utilization rate is less than 50 percent. Thus the data support not just the prediction of the theory that changes in liquidity constraints matter for households that are currently constrained, but the more interesting prediction that they matter for households that are not currently constrained but may be in the future.

　Gross and Souleles do uncover one important pattern that is at odds with the model, however. Using a separate data set, they find that it is common for households to have both interest-incurring credit-card debt and liquid assets. For example, one-third of households with positive interest-incurring credit-card debt have liquid assets worth more than one month's income. Given the large difference between the interest rates on credit-card debt and liquid assets, these households appear to be forgoing a virtually riskless opportunity to save money. Thus this behavior is puzzling not just for theories of liquidity constraints, but for virtually all theories.

### Departures from Complete Optimization

The assumption of costless optimization is a powerful modeling device, and it provides a good first approximation to how individuals respond to many changes. At the same time, it does not provide a perfect description of how people behave. There are well-documented cases in which individuals appear to depart consistently and systematically from the predictions of standard models of utility maximization, and in which those departures are quantitatively important (see, for example, Tversky and Kahneman, 1974, and Loewenstein and Thaler, 1989). This may be the case with choices between consumption and saving. The calculations involved are complex, the time periods are long, and there is a great deal of uncertainty that is difficult to quantify. So instead of attempting to be completely optimizing, individuals may follow rules of thumb in choosing their consumption. Indeed, such rules of thumb may be the rational response to such factors as computation costs and fundamental uncertainty about how future after-tax income is determined. Examples of possible rules of thumb are that it is usually reasonable to spend one's current income and that assets should be dipped into only in exceptional circumstances. Relying on such rules may lead households to use saving and borrowing to smooth short-run income fluctuations; thus they will typically have some savings, and consumption will follow the predictions of the permanent-income hypothesis reasonably well at short horizons. But such behavior may also cause consumption to track income fairly closely over long horizons; thus savings will typically be small.

　One specific departure from full optimization that has received considerable attention is time-inconsistent preferences (for example, Laibson, 1997). There is considerable evidence that individuals (and animals as well) are impatient at short horizons but patient at long horizons. This leads to time inconsistency. Consider, for example, choices concerning consumption over a two-week period. When the period is in the distant future—when it is a year away, for instance—individuals typically have little preference for consumption in the first week over consumption in the second. Thus they prefer roughly equal levels of consumption in the two weeks. When the two weeks arrive, however, individuals often want to depart from their earlier plans and have higher consumption in the first week.

　Time inconsistency alone, like the other departures from the baseline model alone, cannot account for the puzzling features of consumption we are trying to understand. By itself, time inconsistency's main effect is to make consumers act as though they are impatient: at each point in time, individuals value current consumption greatly relative to future consumption, and so their consumption is high (Barro, 1999). And time inconsistency alone provides no reason for consumption to approximately track income, so that savings are close to zero. Other factors—liquidity constraints, the ability to save in illiquid forms (so that individuals can limit their future ability to indulge the strong preference they feel at each moment for current consumption), and perhaps a precautionary-saving motivation—appear needed for models with time inconsistency to fit the facts (Angeletos, Laibson, Repetto, Tobacman, and Weinberg, 2001).

### Conclusion

Two themes emerge from this discussion. First, no single factor can account for the main departures from the permanent-income hypothesis. Second, there is considerable agreement on the broad factors that must be present: a high degree of impatience (from either a high discount rate or time inconsistency with a perpetually high weight on current consumption); some force preventing consumption from running far ahead of income (either liquidity constraints or rules of thumb that stress the importance of avoiding debt); and a precautionary-saving motive.

## 8.7　A Dynamic-Programming Analysis of
Precautionary Saving

This section uses *dynamic programming* to analyze a model of consumption behavior when households have a precautionary-saving motive—that is, when the third derivative of their utility function is positive. The analysis serves three purposes. First—and probably least importantly—it delves deeper than the brief introduction in the previous section into how a precautionary-saving motive affects consumption and saving behavior. Second, it is a vehicle for introducing dynamic programming, a powerful technique that is used extensively in macroeconomics (as well as in other areas of economics). And third, because the model cannot be solved analytically, it is also a vehicle for providing a first look into the use of numerical methods to solve economic problems. Like dynamic programming, numerical methods are often used in macroeconomics. But since the best way to learn numerical methods is to actually use them, they are not in fact covered directly in this section, but are instead introduced through a series of problems at the end of the chapter that build on the material in this section.

### Assumptions

Conceptually, the model is relatively simple. An infinitely lived household maximizes the expected value of its lifetime utility, which is given by

$$U=\sum_{t=0}^{\infty}\beta^{t}u(C_{t}),\quad 0<\beta<1,\quad u'(\bullet)>0,\quad u''(\bullet)<0,\quad u'''(\bullet)>0.\tag{8.68}$$

$C_t$ is the household's consumption in period $t$; it is required to always be strictly positive. The household's labor income in period $t$, denoted $Y_t$, is i.i.d. over time, and is likewise assumed to always be strictly positive. $Y_t$ is realized before the household chooses $C_t$. The household can borrow and lend at a real interest rate that is constant and known, denoted $r$. Thus if we let $A_t$ denote the household's wealth at the start of period $t$ (that is, before $Y_t$ is realized and $C_t$ is chosen), $A_t$ evolves according to

$$A_{t+1}=(A_{t}+Y_{t}-C_{t})(1+r).\tag{8.69}$$

Notice that by assuming that all saving and borrowing are done at a fixed real interest rate, we are implicitly ruling out not only conventional risky assets, such as stocks, but also any insurance against low realizations of labor income. Since most fluctuations in income at the household level are due to factors specific to the household rather than to macroeconomic shocks, we are assuming *uninsurable idiosyncratic risk*.

　Two assumptions complete the model. The first is that the household is impatient. Specifically, we assume

$$(1+r)\beta<1.\tag{8.70}$$

This assumption implies that under certainty, the household would choose a path of consumption that declines over time.[21] Second, we need to rule out the possibility of the household running a Ponzi scheme. That is, we need to make sure that it cannot accumulate debt that it never repays in present-value terms. A simple way to accomplish this is to impose that the household cannot go into debt at all:[22]

$$C_{t}\le A_{t}+Y_{t}\quad\text{for all }t.\tag{8.71}$$

> **[Note 21]**　To see this, note that the Euler equation relating consumption at $t$ and $t+1$ under certainty is $u'(C_t)=(1+r)\beta u'(C_{t+1})$. With $(1+r)\beta<1$, satisfying this condition requires $u'(C_{t+1})>u'(C_t)$, which implies $C_{t+1}<C_t$.

> **[Note 22]**　Exogenously imposing the liquidity constraint is merely a shortcut way of ruling out Ponzi schemes, but is not essential. Since negative consumption is not possible, there is a limit to the amount that the household can borrow and be certain to repay (in present-value terms). Thus, some limit on the amount the household can borrow arises automatically from lenders' unwillingness to let the household run a Ponzi scheme.

### The Bellman Equation and the Solution of the Model

Although the model is not particularly complicated, it is not obvious how to solve it. The household faces uncertainty about its labor income over an infinite horizon. Thus it is not possible to spell out a plan for every possible path of income.

　Dynamic programming is extremely valuable in situations like this. The basic idea is to reduce a long-horizon problem (in this case, an infinite-horizon one) to a problem with just two periods, the current one and “the future,” and to summarize the future through a *value function*. We will work through the dynamic-programming approach to solving the model heuristically. Carroll (2012) provides a thorough formal treatment.

　Consider the household in period $t$. The household's resources when it chooses $C_t$ are its beginning-of-period wealth, $A_t$, and its current labor income, $Y_t$. Let $X_t$ denote those resources: $X_t\equiv A_t+Y_t$. Now define the value function, $V(X)$, as the expectation of the household's objective function from a given period forward, discounted to that period, if it has resources $X$ when it makes its choice of consumption for that period and if it behaves optimally in that period and all future ones.

　Three comments may be useful here. First, at this point the purpose of introducing the value function may seem mysterious. We are trying to find the household's optimal behavior, and all we have done is define a function that characterizes expected lifetime utility under the assumption that the household behaves optimally. If we do not know what optimal behavior is, how can that be helpful? That is a completely reasonable question; the answer should become clearer as we proceed.

　Second, note that the only argument of the value function is the household's resources in the current period, and, similarly, that the value function does not shift over time. These follow from the assumptions of the model. Think of two households, one at time $t$ and one at time $t'$, each with resources $X$. Regardless of $t$ and $t'$ and of how the households got to their current situations, they are the same in terms of their preferences over consumption in the current and all future periods, the distributions of their future labor incomes, and their available choices for consumption. Thus the expectations of the two households' objective functions from their current periods forward must be the same. One implication is that $X$ is the only state variable of the model: $X$ summarizes all information about the past relevant to the household's optimization from the current period forward.

　The facts that the value function has only one argument and that it is time-invariant are not essential. Dynamic programming can also be used to analyze problems with multiple state variables, finite horizons, deterministic time-varying preferences, and so on. The time-invariant, infinite-horizon structure of the current model merely makes it simpler and more elegant.

　Third, we have not proven that the value function exists. Thus we are neglecting some of what can make dynamic programming challenging. Carroll shows, however, that $V(\bullet)$ does exist for this setup.

　To begin to see the usefulness of the value function, consider the household's decision about consumption in period $t$. Its utility in period $t$ is $u(C_t)$. The value function tells us that expected utility from period $t+1$ forward as a function of $X_{t+1}$, discounted to period $t+1$, is $V(X_{t+1})$. The expectation of this as of period $t$ discounted to period $t$, is $\beta E_t[V(X_{t+1})]$. And equation (8.69) tells us that $X_{t+1}=(X_t-C_t)(1+r)+Y_{t+1}$. Thus, expected utility from period $t$ forward is $u(C_t)+\beta E_t[V((X_t-C_t)(1+r)+Y_{t+1})]$.

　Now recall that $V(X_t)$ is defined as the maximized value of expected utility starting in period $t$. Thus $V(X_t)$ must be the highest possible value of the sum of current utility and the discounted expected utility from period $t+1$ forward:

$$V(X_{t})=\max_{0\le C_{t}\le X_{t}}u(C_{t})+\beta E_{t}[V((X_{t}-C_{t})(1+r)+Y_{t+1})].\tag{8.72}$$

Equation (8.72) is the *Bellman equation* for this problem. The Bellman equation does not give us a closed-form expression for the value function. But it does define the value function in terms of itself and current-period utility, which is an enormous simplification relative to the infinite-horizon problem.

　Expression (8.72) provides a sense both of how one can establish that the value function exists and of how one can approximate the value function numerically. The value function is the fixed point (in function space) of equation (8.72); that is, it is the function with the property that if one enters it on the right-hand side of (8.72), the equation yields the same function back. Thus, think of choosing some arbitrary “initial” value function, $V^{0}(\bullet)$—for example, $V^{0}(X)=0$ for all $X$. Now define $V^{1}(X)$, $V^{2}(X)$, $V^{3}(X)$, $\ldots$ iteratively by:

$$V^{n+1}(X_{t})=\max_{0\le C_{t}\le X_{t}}u(C_{t})+\beta E_{t}[V^{n}((X_{t}-C_{t})(1+r)+Y_{t+1})].\tag{8.73}$$

Proving that the value function exists is then a matter of proving that the process described by (8.73) converges to a fixed function. And approximating the value function numerically is a matter of iterating until the process has approximately converged. This method of solving the problem numerically is known as *value-function iteration*.

　The final step is to find what the value function implies about the household's decision rule—that is, its choice of consumption as a function of $X$. Because there are constraints on its choice of consumption, we have to be careful about the possibility of corner solutions, particularly the possibility that it wants to consume all its available resources in some circumstances. If the constraints do not bind, the household's choice of $C_t$ is characterized by the first-order condition

$$u'(C_{t})-\beta(1+r)E_{t}[V'((X_{t}-C_{t})(1+r)+Y_{t+1})]=0.\tag{8.74}$$

But if $u'(X_t)-\beta(1+r)E_t[V'(Y_{t+1})]>0$, the household goes to the corner solution where $C_t=X_t$.[23] Combining these two conditions, we have that the general condition that characterizes $C_t$ is that it is the value in $[0,X_t]$ that satisfies

$$u'(C_{t})=\max\{\beta(1+r)E_{t}[V'((X_{t}-C_{t})(1+r)+Y_{t+1})],u'(X_{t})\}.\tag{8.75}$$

Equation (8.72) implicitly defines the value function. And the value function implicitly defines the household's decision rule, $C(X)$, by equation (8.75).

> **[Note 23]**　Similarly, if $u'(0)-\beta(1+r)E_t[V'(X_t(1+r)+Y_{t+1})]<0$, the household chooses the corner solution where it consumes nothing: $C_t=0$. However, if $u'(C)$ approaches infinity as $C$ approaches zero, the constraint that consumption cannot be negative never binds and the household never sets $C_t=0$.

### Discussion and Implications

It is rarely possible to find the value function and the decision rule analytically. As a result, the usual approach is to assume values for the parameters, a particular utility function, and a specific distribution for labor income and then use numerical techniques to approximate the solution.

　Figure 8.4 shows the decision rule, $C(X)$, for the case of $\beta=0.8$, $r=0$, constant-relative-risk-aversion utility with a coefficient of relative risk aversion of 2, and $Y$ distributed uniformly on [0,200]. The figure shows several features of consumption behavior that are typical of models like this one.

![FIGURE 8.4](../images/chapter8/fig8-4-consumption-decision-rule.png)

*FIGURE 8.4　Consumption as a function of current resources in a model of precautionary saving*

　The first two features are that consumption is increasing in current resources and that the marginal impact of an increase in resources on consumption falls as resources rise. The third feature is more interesting. At low levels of current resources, the expectation of next period's resources, $[X-C(X)](1+r)+E[Y]$, is greater than current resources, $X$; at a high level of resources, the expectation of next period's resources is less than current resources. Thus there is some critical level of $X$, $X^{*}$, such that $[X^{*}-C(X^{*})](1+r)+E[Y]=X^{*}$, so that expected next-period resources exactly equal current resources. It is reasonable to call $X^{*}$ the household's target level of wealth: when its resources are less than $X^{*}$, it behaves in a way that tends to cause them to rise, and when they are greater than $X^{*}$, it behaves in a way that tends to cause them to fall. Depending on parameter values, the utility function, and the distribution of labor income, $X^{*}$ can be large or small relative to average labor income. When it is small, the household's behavior matches what we have called buffer-stock saving: it normally keeps only a small cushion of assets as insurance against low labor income. In our example, $X^{*}$ is 169, or slightly less than two years' average labor income, $E[Y]$. Since $X^{*}$ includes current-period labor income, this corresponds to fairly low target wealth.

　The final implication is related to the previous ones. When the household's current resources are low, its consumption moves almost one-for-one with those resources; thus its consumption behavior is close to hand-to-mouth. Intuitively, when the household has low savings and gets a low draw of income, its impatience causes it to consume almost all its available resources despite the risk of another low draw of labor income. But when the household's current resources are high, its consumption moves much less strongly with those resources. In that case, the household's behavior is closer to that of an impatient permanent-income consumer—that is, its consumption is on average falling, but it does not respond strongly to temporary fluctuations in income.

　These qualitative features of the household's decision rule are largely robust. The one notable exception is that there are cases where for low values of $X$, behavior is not just close to hand-to-mouth, but fully hand-to-mouth. That is, there are cases where for low values of $X$, the household chooses the corner solution $C=X$ (so that $C(X)$ corresponds to the 45-degree line for low values of $X$), with the result that changes in current income translate one-for-one into changes in current consumption.

　Finally, this discussion has said nothing about how the numerical approximation to the optimal decision rule shown in Figure 8.4 was constructed. Problem 8.16 asks you to approximate the decision rule numerically for a closely related example using a relatively simple approach, and Problems 8.17 through 8.20 explore some extensions and variations. The goal is not to delve into the nitty-gritty of numerical algorithms, efficient solution methods, and analyses of approximation errors, but just to introduce some issues and ideas in numerical analysis and expose you to some basics.

### Problems

**8.1. Life-cycle saving.** (Modigliani and Brumberg, 1954.) Consider an individual who lives from 0 to $T$, and whose lifetime utility is given by $U=\int_{t=0}^{T}u(C(t))dt$, where $u'(\bullet)>0$, $u''(\bullet)<0$. The individual's income is $Y_0+gt$ for $0\le t<R$, and 0 for $R\le t\le T$. The retirement age, $R$, satisfies $0<R<T$. The interest rate is zero, the individual has no initial wealth, and there is no uncertainty.

　(a) What is the individual's lifetime budget constraint?

　(b) What is the individual's utility-maximizing path of consumption, $C(t)$?

　(c) What is the path of the individual's wealth as a function of $t$?

**8.2.** The average income of farmers is less than the average income of non-farmers, but fluctuates more from year to year. Given this, how does the permanent-income hypothesis predict that estimated consumption functions for farmers and nonfarmers differ?

**8.3. The time-averaging problem.** (Working, 1960.) Actual data do not give consumption at a point in time, but average consumption over an extended period, such as a quarter. This problem asks you to examine the effects of this fact.

　Suppose that consumption follows a random walk: $C_t=C_{t-1}+e_t$, where $e$ is white noise. Suppose, however, that the data provide average consumption over two-period intervals; that is, one observes $(C_t+C_{t+1})/2$, $(C_{t+2}+C_{t+3})/2$, and so on.

　(a) Find an expression for the change in measured consumption from one two-period interval to the next in terms of the $e$'s.

　(b) Is the change in measured consumption uncorrelated with the previous value of the change in measured consumption? In light of this, is measured consumption a random walk?

　(c) Given your result in part (a), is the change in consumption from one two-period interval to the next necessarily uncorrelated with anything known as of the first of these two-period intervals? Is it necessarily uncorrelated with anything known as of the two-period interval immediately preceding the first of the two-period intervals?

　(d) Suppose that measured consumption for a two-period interval is not the average over the interval, but consumption in the second of the two periods. That is, one observes $C_{t+1}$, $C_{t+3}$, and so on. In this case, is measured consumption a random walk?

**8.4.** In the model of Section 8.2, uncertainty about future income does not affect consumption. Does this mean that the uncertainty does not affect expected lifetime utility?

**8.5.** (This follows Hansen and Singleton, 1983.) Suppose instantaneous utility is of the constant-relative-risk-aversion form, $u(C_t)=C_t^{1-\theta}/(1-\theta)$, $\theta>0$. Assume that the real interest rate, $r$, is constant but not necessarily equal to the discount rate, $\rho$.

　(a) Find the Euler equation relating $C_t$ to expectations concerning $C_{t+1}$.

　(b) Suppose that the log of income is distributed normally, and that as a result the log of $C_{t+1}$ is distributed normally; let $\sigma^2$ denote its variance conditional on information available at time $t$. Rewrite the expression in part (a) in terms of $\ln C_t$, $E_t[\ln C_{t+1}]$, $\sigma^2$, and the parameters $r$, $\rho$, and $\theta$. (Hint: If a variable $x$ is distributed normally with mean $\mu$ and variance $V$, $E[e^{x}]=e^{\mu}e^{V/2}$.)

　(c) Show that if $r$ and $\sigma^2$ are constant over time, the result in part (b) implies that the log of consumption follows a random walk with drift: $\ln C_{t+1}=a+\ln C_t+u_{t+1}$, where $u$ is white noise.

　(d) How do changes in each of $r$ and $\sigma^2$ affect expected consumption growth, $E_t[\ln C_{t+1}-\ln C_t]$? Interpret the effect of $\sigma^2$ on expected consumption growth in light of the discussion of precautionary saving in Section 8.6.

**8.6. A framework for investigating excess smoothness.** Suppose that $C_t$ equals $[r/(1+r)]\{A_t+\sum_{s=0}^{\infty}E_t[Y_{t+s}]/(1+r)^s\}$, and that $A_{t+1}=(1+r)(A_t+Y_t-C_t)$.

　(a) Show that these assumptions imply that $E_t[C_{t+1}]=C_t$ (and thus that consumption follows a random walk) and that $\sum_{s=0}^{\infty}E_t[C_{t+s}]/(1+r)^s=A_t+\sum_{s=0}^{\infty}E_t[Y_{t+s}]/(1+r)^s$.

　(b) Suppose that $\Delta Y_t=\phi\Delta Y_{t-1}+u_t$, where $u$ is white noise. Suppose that $Y_t$ exceeds $E_{t-1}[Y_t]$ by 1 unit (that is, suppose $u_t=1$). By how much does consumption increase?

　(c) For the case of $\phi>0$, which has a larger variance, the innovation in income, $u_t$, or the innovation in consumption, $C_t-E_{t-1}[C_t]$? Do consumers use saving and borrowing to smooth the path of consumption relative to income in this model? Explain.

**8.7.** Consider the two-period setup analyzed in Section 8.4. Suppose that the government initially raises revenue only by taxing interest income. Thus the individual's budget constraint is $C_1+C_2/[1+(1-\tau)r]\le Y_1+Y_2/[1+(1-\tau)r]$, where $\tau$ is the tax rate. The government's revenue is 0 in period 1 and $\tau r(Y_1-C_1^{0})$ in period 2, where $C_1^{0}$ is the individual's choice of $C_1$ given this tax rate. Now suppose the government eliminates the taxation of interest income and instead institutes lump-sum taxes of amounts $T_1$ and $T_2$ in the two periods; thus the individual's budget constraint is now $C_1+C_2/(1+r)\le(Y_1-T_1)+(Y_2-T_2)/(1+r)$. Assume that $Y_1$, $Y_2$, and $r$ are exogenous.

　(a) What condition must the new taxes satisfy so that the change does not affect the present value of government revenues?

　(b) If the new taxes satisfy the condition in part (a), is the old consumption bundle, $(C_1^{0},C_2^{0})$, not affordable, just affordable, or affordable with room to spare?

　(c) If the new taxes satisfy the condition in part (a), does first-period consumption rise, fall, or stay the same?

**8.8.** Consider a stock that pays dividends of $D_t$ in period $t$ and whose price in period $t$ is $P_t$. Assume that consumers are risk-neutral and have a discount rate of $r$; thus they maximize $E[\sum_{t=0}^{\infty}C_t/(1+r)^t]$.

　(a) Show that equilibrium requires $P_t=E_t[(D_{t+1}+P_{t+1})/(1+r)]$ (assume that if the stock is sold, this happens after that period's dividends have been paid).

　(b) Assume that $\lim_{s\to\infty}E_t[P_{t+s}/(1+r)^s]=0$ (this is a *no-bubbles* condition; see the next problem). Iterate the expression in part (a) forward to derive an expression for $P_t$ in terms of expectations of future dividends.

**8.9. Bubbles.** Consider the setup of the previous problem without the assumption that $\lim_{s\to\infty}E_t[P_{t+s}/(1+r)^s]=0$.

　(a) **Deterministic bubbles.** Suppose that $P_t$ equals the expression derived in part (b) of Problem 8.8 plus $(1+r)^tb$, $b>0$.

　　(i) Is consumers' first-order condition derived in part (a) of Problem 8.8 still satisfied?

　　(ii) Can $b$ be negative? (Hint: Consider the strategy of never selling the stock.)

　(b) **Bursting bubbles.** (Blanchard, 1979.) Suppose that $P_t$ equals the expression derived in part (b) of Problem 8.8 plus $q_t$, where $q_t$ equals $(1+r)q_{t-1}/\alpha$ with probability $\alpha$ and equals 0 with probability $1-\alpha$.

　　(i) Is consumers' first-order condition derived in part (a) of Problem 8.8 still satisfied?

　　(ii) If there is a bubble at time $t$ (that is, if $q_t>0$), what is the probability that the bubble has burst by time $t+s$ (that is, that $q_{t+s}=0$)? What is the limit of this probability as $s$ approaches infinity?

　(c) **Intrinsic bubbles.** (Froot and Obstfeld, 1991.) Suppose that dividends follow a random walk: $D_t=D_{t-1}+e_t$, where $e$ is white noise.

　　(i) In the absence of bubbles, what is the price of the stock in period $t$?

　　(ii) Suppose that $P_t$ equals the expression derived in (i) plus $b_t$, where $b_t=(1+r)b_{t-1}+ce_t$, $c>0$. Is consumers' first-order condition derived in part (a) of Problem 8.8 still satisfied? In what sense do stock prices overreact to changes in dividends?

**8.10. The Lucas asset-pricing model.** (Lucas, 1978.) Suppose the only assets in the economy are infinitely lived trees. Output equals the fruit of the trees, which is exogenous and cannot be stored; thus $C_t=Y_t$, where $Y_t$ is the exogenously determined output per person and $C_t$ is consumption per person. Assume that initially each consumer owns the same number of trees. Since all consumers are assumed to be the same, this means that, in equilibrium, the behavior of the price of trees must be such that, each period, the representative consumer does not want to either increase or decrease his or her holdings of trees.

　Let $P_t$ denote the price of a tree in period $t$ (assume that if the tree is sold, the sale occurs after the existing owner receives that period's output). Finally, assume that the representative consumer maximizes $E[\sum_{t=0}^{\infty}\ln C_t/(1+\rho)^t]$.

　(a) Suppose the representative consumer reduces his or her consumption in period $t$ by an infinitesimal amount, uses the resulting saving to increase his or her holdings of trees, and then sells these additional holdings in period $t+1$. Find the condition that $C_t$ and expectations involving $Y_{t+1}$, $P_{t+1}$, and $C_{t+1}$ must satisfy for this change not to affect expected utility. Solve this condition for $P_t$ in terms of $Y_t$ and expectations involving $Y_{t+1}$, $P_{t+1}$, and $C_{t+1}$.

　(b) Assume that $\lim_{s\to\infty}E_t[(P_{t+s}/Y_{t+s})/(1+\rho)^s]=0$. Given this assumption, iterate your answer to part (a) forward to solve for $P_t$. (Hint: Use the fact that $C_{t+s}=Y_{t+s}$ for all $s$.)

　(c) Explain intuitively why an increase in expectations of future dividends does not affect the price of the asset.

　(d) Does consumption follow a random walk in this model?

**8.11. The equity premium and the concentration of aggregate shocks.** (Mankiw, 1986.) Consider an economy with two possible states, each of which occurs with probability one-half. In the good state, each individual's consumption is 1. In the bad state, fraction $\lambda$ of the population consumes $1-(\phi/\lambda)$ and the remainder consumes 1, where $0<\phi<1$ and $\phi\le\lambda\le1$. $\phi$ measures the reduction in average consumption in the bad state, and $\lambda$ measures how broadly that reduction is shared.

　Consider two assets, one that pays off 1 unit in the good state and one that pays off 1 unit in the bad state. Let $p$ denote the relative price of the bad-state asset to the good-state asset.

　(a) Consider an individual whose initial holdings of the two assets are zero, and consider the experiment of the individual marginally reducing (that is, selling short) his or her holdings of the good-state asset and using the proceeds to purchase more of the bad-state asset. Derive the condition for this change not to affect the individual's expected utility.

　(b) Since consumption in the two states is exogenous and individuals are ex ante identical, $p$ must adjust to the point where it is an equilibrium for individuals' holdings of both assets to be zero. Solve the condition derived in part (a) for this equilibrium value of $p$ in terms of $\phi$, $\lambda$, $U'(1)$, and $U'(1-(\phi/\lambda))$.

　(c) Find $\partial p/\partial\lambda$.

　(d) Show that if utility is quadratic, $\partial p/\partial\lambda=0$.

　(e) Show that if $U'''(\bullet)$ is everywhere positive, $\partial p/\partial\lambda<0$.

**8.12. Consumption of durable goods.** (Mankiw, 1982.) Suppose that, as in Section 8.2, the instantaneous utility function is quadratic and the interest rate and the discount rate are zero. Suppose, however, that goods are durable; specifically, $C_t=(1-\delta)C_{t-1}+X_t$, where $X_t$ is purchases in period $t$ and $0\le\delta<1$.

　(a) Consider a marginal reduction in purchases in period $t$ of $dX_t$. Find values of $dX_{t+1}$ and $dX_{t+2}$ such that the combined changes in $X_t$, $X_{t+1}$, and $X_{t+2}$ leave the present value of spending unchanged (so $dX_t+dX_{t+1}+dX_{t+2}=0$) and leave $C_{t+2}$ unchanged (so $(1-\delta)^{2}dX_t+(1-\delta)dX_{t+1}+dX_{t+2}=0$).

　(b) What is the effect of the change in part (a) on $C_t$ and $C_{t+1}$? What is the effect on expected utility?

　(c) What condition must $C_t$ and $E_t[C_{t+1}]$ satisfy for the change in part (a) not to affect expected utility? Does $C$ follow a random walk?

　(d) Does $X$ follow a random walk? (Hint: Write $X_t-X_{t-1}$ in terms of $C_t-C_{t-1}$ and $C_{t-1}-C_{t-2}$.) Explain intuitively. If $\delta=0$, what is the behavior of $X$?

**8.13. Habit formation and serial correlation in consumption growth.** Suppose that the utility of the representative consumer, individual $i$, is given by $\sum_{t=1}^{T}[1/(1+\rho)^t](C_{it}/Z_{it})^{1-\theta}/(1-\theta)$, $\rho>0$, $\theta>0$, where $Z_{it}$ is the “reference” level of consumption. Assume the interest rate is constant at some level, $r$, and that there is no uncertainty.

　(a) **External habits.** Suppose $Z_{it}=C_{t-1}^{\phi}$, $0\le\phi\le1$. Thus the reference level of consumption is determined by aggregate consumption, which individual $i$ takes as given.

　　(i) Find the Euler equation for the experiment of reducing $C_{it}$ by $dC$ and increasing $C_{i,t+1}$ by $(1+r)dC$. Express $C_{i,t+1}/C_{i,t}$ in terms of $C_t/C_{t-1}$ and $(1+r)/(1+\rho)$.

　　(ii) In equilibrium, the consumption of the representative consumer must equal aggregate consumption: $C_{it}=C_t$ for all $t$. Use this fact to express current consumption growth, $\ln C_{t+1}-\ln C_t$, in terms of lagged consumption growth, $\ln C_t-\ln C_{t-1}$, and anything else that is relevant. If $\phi>0$ and $\theta=1$, does habit formation affect the behavior of consumption? What if $\phi>0$ and $\theta>1$? Explain your results intuitively.

　(b) **Internal habits.** Suppose $Z_t=C_{i,t-1}$. Thus the reference level of consumption is determined by the individual's own level of past consumption (and the parameter $\phi$ is fixed at 1).

　　(i) Find the Euler equation for the experiment considered in part (a)(i). (Note that $C_{it}$ affects utility in periods $t$ and $t+1$, and $C_{i,t+1}$ affects utility in $t+1$ and $t+2$.)

　　(ii) Let $g_t\equiv(C_t/C_{t-1})-1$ denote consumption growth from $t-1$ to $t$. Assume that $\rho=r=0$ and that consumption growth is close to zero (so that we can approximate expressions of the form $(C_t/C_{t-1})^{\gamma}$ with $1+\gamma g_t$, and can ignore interaction terms). Using your results in (i), find an approximate expression for $g_{t+2}-g_{t+1}$ in terms of $g_{t+1}-g_t$ and anything else that is relevant. Explain your result intuitively.

**8.14. Precautionary saving with constant-absolute-risk-aversion utility.** Consider an individual who lives for two periods and has constant-absolute-risk-aversion utility, $U=-e^{-\gamma C_1}-e^{-\gamma C_2}$, $\gamma>0$. The interest rate is zero and the individual has no initial wealth, so the individual's lifetime budget constraint is $C_1+C_2=Y_1+Y_2$. $Y_1$ is certain, but $Y_2$ is normally distributed with mean $\overline{Y}_2$ and variance $\sigma^2$.

　(a) With an instantaneous utility function $u(C)=-e^{-\gamma C}$, $\gamma>0$, what is the sign of $U'''(C)$?

　(b) What is the individual's expected lifetime utility as a function of $C_1$ and the exogenous parameters $Y_1$, $\overline{Y}_2$, $\sigma^2$, and $\gamma$? (Hint: See the hint in Problem 8.5, part (b).)

　(c) Find an expression for $C_1$ in terms of $Y_1$, $\overline{Y}_2$, $\sigma^2$, and $\gamma$. What is $C_1$ if there is no uncertainty? How does an increase in uncertainty affect $C_1$?

**8.15. Time-inconsistent preferences.** Consider an individual who lives for three periods. In period 1, his or her objective function is $\ln c_1+\delta\ln c_2+\delta\ln c_3$, where $0<\delta<1$. In period 2, it is $\ln c_2+\delta\ln c_3$. (Since the individual's period-3 choice problem is trivial, the period-3 objective function is irrelevant.) The individual has wealth of $W$ and faces a real interest rate of zero.

　(a) Find the values of $c_1$, $c_2$, and $c_3$ under the following assumptions about how they are determined:

　　(i) *Commitment:* The individual chooses $c_1$, $c_2$, and $c_3$ in period 1.

　　(ii) *No commitment, naivete:* The individual chooses $c_1$ in period 1 to maximize the period-1 objective function, thinking he or she will also choose $c_2$ to maximize this objective function. In fact, however, the individual chooses $c_2$ to maximize the period-2 objective function.

　　(iii) *No commitment, sophistication:* The individual chooses $c_1$ in period 1 to maximize the period-1 objective function, realizing that he or she will choose $c_2$ in period 2 to maximize the period-2 objective function.

　(b)(i) Use your answers to parts (a)(i) and (a)(ii) to explain in what sense the individuals' preferences are time-inconsistent.

　　(ii) Explain intuitively why sophistication does not produce different behavior than naivete.

**8.16.** Consider the dynamic programming problem that leads to Figure 8.4. This problem asks you to solve the problem numerically with one change: preferences are logarithmic, so that $u(C)=\ln C$. Specifically, it asks you to approximate the value function by value-function iteration, along the lines of equation (8.73), with $V^{0}(X)$ assumed to equal zero for all $X$.

　(a) As a preliminary, explain why $V^{1}(X)=\ln X$.

　(b) Since it is not literally possible to find $V^{n}(X)$ for every $X$ from 0 to infinity, proceed by *discretizing* the problem. Choose an $N$, and define $e\equiv100/N$. Now, assume that $Y$ can take on only the values $e,3e,5e,\dots,200-e$, each with probability $1/N$. Likewise, assume that $C$ can only take on the values $e,3e,5e,\dots$, and find the $V^{n}(X)$'s only for $X$ equal to $e,3e,5e,\dots$, up to some upper bound $B$ that you choose (and assume that $V^{n}(X)=V^{n}(B)$ for $X>B$). Finally, only do some finite number of iterations. (Use whatever programming language or software you wish; MATLAB is a natural candidate.) Plot or sketch the resulting $V(\bullet)$.

　(c) Comment briefly on the process of solving the problem numerically. For example, explain why you chose the values of $N$, $B$, and the number of iterations that you did. Did you encounter anything unexpected?

　(d) Using the value function you found, find $C(\bullet)$, and plot or sketch that.

　(e) Compare the $C(\bullet)$ you found with that in Figure 8.4. What are the main similarities? The main differences?

**8.17.** Consider the following seemingly small variation on part (b) of Problem 8.16. Choose an $N$, and define $e\equiv200/N$. Now, assume that $Y$ can take on only the values $0,e,2e,3e,\dots,200$, each with probability $1/(N+1)$. Likewise, assume that $C$ can only take on the values $0,e,2e,3e,\dots$, and find the $V^{n}(X)$'s only for $X$ equal to $0,e,2e,\dots$ up to some upper bound $B$ that you choose (and assume that $V^{n}(X)=V^{n}(B)$ for $X>B$).

　Show (analytically, not numerically) that value-function iteration using this numerical algorithm converges to $V(X)=-\infty$ for all $X$. (Hint: If you get stuck, try it with $N=2$, $B=300$.)[24]

> **[Note 24]**　The intended message here is that numerical analysis is not as easy as it seems. Both the approach in part (b) of Problem 8.16 and the approach in this problem probably seem reasonable at first glance. But they give completely different answers.

**8.18.** This problem asks you to use your analysis in Problem 8.16 to see how a one-time income shock affects the path of consumption starting from different situations. Specifically, under the same assumptions about the household's preferences and the distribution of $Y$ as in Problem 8.16, plot, as a function of time, the difference between the paths of $C$ for a household with a realized path of income of $\{10,100,100,100,\dots\}$ and a household with a realized path of income of $\{100,100,100,100,\dots\}$:

　(a) In the case where both households enter the initial period with $A=10$. (Recall that $A_t$ is the household's wealth at the start of period $t$—that is, before $Y_t$ is realized and $C_t$ is chosen.)

　(b) In the case where both households enter the initial period with $A=200$.

　(c) Discuss your results. Are there any noteworthy similarities between the results in parts (a) and (b)? Any noteworthy differences?

**8.19.** Consider Problem 8.16. Change something about the model (the natural candidates are the utility function, the value of $\beta$, the value of $r$, and the distribution of $Y$) and find the new $V(\bullet)$ and $C(\bullet)$ functions. Discuss how the change in assumptions changes the results, and explain the intuition.

**8.20.** Problem 8.16 had you use a very primitive way of tackling the problem numerically. How might one do better? (Some candidates might involve interpolation or extrapolation, or not making the points you consider equally spaced.)
