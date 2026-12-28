# Measurement

Up until now we have used simple algebraic expressions to describe utility functions, production functions, demand curves, supply curves, and so on. For actual applications we have to estimate these functions using statistical techniques. The study of how to do this effectively is known as **econometrics**.

When we analyze data we generally are concerned with the following questions.

**Summarize.** How can we describe the data succinctly? Example: how many cups of coffee are consumed per person per day?

**Estimate.** How can we estimate some unknown parameters? Example: what is the elasticity of demand for coffee?

**Test.** How can we determine whether an unknown parameter satisfies some restriction? Example: do men and women drink the same amount of coffee per day on average?

**Forecast.** How can we forecast what the price of coffee will be next year?

**Predict.** How can we predict what would happen to some variable of interest if something changes? Example: if the government imposed a 10% tax on coffee what would happen to consumption?

There are a variety of statistical techniques that can be used to answer such questions, which we will explore in this chapter. Our primary focus will be on estimation and prediction, but we will say a few words about the other topics.

## 17.1 Summarize data

The simplest way to summarize data is with a table. For example, Table 17.1 depicts data from an online survey of 1,000 consumers who were asked, “On average how many cups of coffee do you drink per day?” The table shows that about 45% of those who responded indicated that they drink zero cups of coffee per day. Closer inspection reveals that 16% averaged one cup a day and about the same number drank two cups per day.

![Table 17.1](../images/chapter17/table17-1-coffee-survey.png)

<!--
\caption{Coffee consumption from an online survey.}
\label{tab:t17-1-coffee-survey}
\begin{tabular}{|c|c|c|c|c|}
\hline
0 cups & 1 cup & 2 cups & 3 cups & 4+ cups \\
\hline
0.448 & 0.163 & 0.161 & 0.110 & 0.119 \\
\hline
\end{tabular}
-->

*Table 17.1 Coffee consumption from an online survey*

This information can be presented in a more vivid way using a barplot (or barchart) as in Figure 17.1. In this chart it is clear that about the same fraction of respondents indicated they consumed 1 or 2 cups a day, and roughly the same number of respondents indicated they consumed 3 or 4+ cups per day.

We can also break down the information by category. The same survey reported gender of the respondents, so we could examine how reported coffee consumption varies across gender as in Table 17.2 or Figure 17.2. As before, a barplot summarizes the information in a way that is more readily understood. For example, it appears that a larger fraction of males than females report drinking 0 cups of coffee and that woman appear to drink more coffee than men overall.

It is often useful to compute various **summary statistics** based on the data. The **mean** number of cups of coffee consumed per day turns out to be 1.28. We can also compute **conditional means**, such as the average number of cups of coffee consumed by those who drink coffee, or the average number of cups of coffee consumed by males. Computing the conditional mean just involves computing an average over those consumers who satisfy the relevant condition (drink more than 0 cups per day, are males, and so on). In our sample, men drank 1.24 cups per day on average and women drank 1.39 cups per day.

![Table 17.2](../images/chapter17/table17-2-coffee-gender.png)

<!--
\caption{Average coffee consumption by gender.}
\label{tab:t17-2-coffee-gender}
\begin{tabular}{|c|c|c|}
\hline
Cups & Female & Male \\
\hline
0 & 0.176 & 0.219 \\
1 & 0.093 & 0.057 \\
2 & 0.079 & 0.070 \\
3 & 0.050 & 0.046 \\
4+ & 0.057 & 0.052 \\
\hline
\end{tabular}
-->

*Table 17.2 Average coffee consumption by gender*

![Figure 17.1](../images/chapter17/fig17-1-coffee-consumption-barplot.png)

*Figure 17.1 Coffee consumption in sample. The vertical distance indicates the fraction of the sample that said they consumed 0 to 4 or more cups of coffee per day.*

![Figure 17.2](../images/chapter17/fig17-2-coffee-consumption-gender.png)

*Figure 17.2 Coffee consumption by gender. The vertical height indicates the fraction of the sample that said they consumed the indicated number of cups of coffee per day.*

### EXAMPLE: Simpson's paradox

Conditional means can sometimes behave in surprising ways. Suppose that we plot coffee consumption as a function of income among men and women. A hypothetical relationship might look like Figure 17.3. Note that consumption is increasing in income for both men and women, but that overall consumption is decreasing in income. This phenomenon is an example of **Simpson's paradox**.

![Figure 17.3](../images/chapter17/fig17-3-simpsons-paradox.png)

*Figure 17.3 Simpson's paradox. In this hypothetical example, coffee consumption increases as income increases for both men and women (the two upward-sloping solid lines), but decreases as income increases overall.*

Simpson's paradox is not uncommon in real life. Table 17.3 shows the application and admission statistics for men and women to graduate school at the University of California, Berkeley in Fall 1973.

![Table 17.3](../images/chapter17/table17-3-berkeley-admissions.png)

<!--
\caption{Applicants and admissions to UC Berkeley, Fall 1973.}
\label{tab:t17-3-berkeley-admissions}
\begin{tabular}{|c|c|c|}
\hline
Gender & Applicants & Admitted \\
\hline
Men & 8442 & 44\% \\
Women & 4321 & 35\% \\
\hline
\end{tabular}
-->

*Table 17.3 Applicants and admissions to UC Berkeley, Fall 1973*

It appears that men are more likely to have been admitted than were women. Is this an example of gender bias? Table 17.4 breaks the data down by department. In this table, it is easy to see that no department was significantly biased in favor of men; in fact, most departments had a small bias towards women.

![Table 17.4](../images/chapter17/table17-4-admission-department.png)

<!--
\caption{Admission by department.}
\label{tab:t17-4-admission-department}
\begin{tabular}{|c|c|c|c|c|}
\hline
\multirow{2}{*}{Department} & \multicolumn{2}{c|}{Men} & \multicolumn{2}{c|}{Women} \\
\cline{2-5}
 & Applied & Admitted & Applied & Admitted \\
\hline
A & 825 & 62\% & 108 & 82\% \\
B & 560 & 63\% & 25 & 68\% \\
C & 325 & 37\% & 593 & 34\% \\
D & 417 & 33\% & 375 & 35\% \\
E & 191 & 28\% & 393 & 24\% \\
F & 272 & 6\% & 341 & 7\% \\
\hline
\end{tabular}
-->

*Table 17.4 Admission by department*

A report concluded that the explanation for this apparent paradox was that women tended to apply to departments with low admission rates, while men tended to apply to departments with high admission rates. Even though there was no evidence of bias at a department level, the overall statistics gave an impression of bias.[1]

> **[Note 1]**　P. J. Bickel, E. A. Hammel and J. W. O'Connell (1975). “Sex Bias in Graduate Admissions: Data from Berkeley.” *Science* 187 (4175): 398-404.

## 17.2 Test

In the previous section we saw that men drank 1.23 cups of coffee per day on average and women drank 1.39 cups per day on average. But this is just one particular sample of a thousand consumers. If we took a different sample, we would find different numbers. How confident can we be that the mean consumption of coffee by women exceeds the mean consumption of coffee by men in the entire population?

One way to answer this question is to pose it in the following way. Suppose that men and women actually drank the *same* amount of coffee per day. How likely would it be in a particular sample of 1,000 consumers to observe one group drinking 1.39 − 1.23 = 0.16 cups more than the other?

In our sample, it turns out that with a few additional assumptions the probability that we would see a difference at least this large is about 9.6%. In other words, if men and women had the same average consumption in the population, we would see an estimated difference of this magnitude or larger in roughly 1 out of 10 samples. Even though our sample shows that coffee consumption is somewhat different between men and women, we can't be confident that this relationship holds for the population as a whole.

## 17.3 Estimating demand using experimental data

Suppose you work for a company that sells coffee beans via a website. Your coffee currently sells for \$15 a pound, but you are contemplating cutting the price to \$14. You hope that you will sell more coffee at the lower price, but how much more? Is it worth cutting your price to get more sales?

In this case it is natural to run an experiment to see how the demand for coffee changes when the price changes. For example, you could cut the price of the coffee for a few weeks and see how much additional coffee you sell. If your profit goes up, it might make sense to make the sale price permanent.

Another possibility would be to put the coffee on sale in just a few states or cities and see what happens in those locations. If we try this experiment, it is important to recognize that there are other factors that affect the demand for coffee than just the price. For example, the amount of coffee you sell in a given region during a given period could vary with the season of the year or with the weather.

Ideally, you would choose which cities are treated using some random method such as a coin flip. Such **randomized treatment** helps eliminate sources of systematic bias.

It would also be a good idea to think about ways you could control for these systematic effects. For example, you could compare the sales in the cities where you cut the price to sales in those cities where you kept the price constant. Or you could collect data on weather in the cities you examine and use statistical techniques to control for the observed variation in weather.

In the language of statistics, the cities where you reduce the price of coffee is your **treatment group** and the cities where you leave the price of coffee constant is your **control group**. Running the experiment is simply a small-scale version of the policy you are thinking about implementing—namely, cutting the price for everyone. If you make the experiment as much like the proposed policy as possible, then the experiment will probably give you a pretty good idea about what would happen if you scaled the experiment up to the entire country.

## 17.4 Effect of treatment

Another thing you could do to estimate how the demand for coffee would respond to a price cut is to send out coupons to a randomly chosen set of people and see how many people use these coupons to buy coffee.

The trouble with this procedure is that the people who redeem the coupons may be different from the population at large. It is likely that people who go to the trouble of using the coupons might be more price-sensitive on average than those who don't bother to use the coupons.

In the case of a coupon, some fraction of the population (the coupon users) are *choosing* to receive a lower price rather than simply facing a lower price for coffee. In general, those who *choose* to be treated are those who are more interested in the treatment and may be more likely to respond to it differently than the population as whole. So the impact of the treatment (the coupon) on those who choose to use it (the treated) could be quite different than the impact of a price cut for everyone.

On the other hand, sometimes you might be interested in the “effect of the treatment on the treated,” as opposed to the effect of treatment on the population. For example, if the policy you had in mind was sending out coupons to the entire population, then an experiment that involved sending out coupons to a subset of the population would be an appropriate experiment.

The key issue is whether the consumers are making a choice of whether or not to be treated (that is, to get the lower price). Ideally, the experiment will mimic the proposed policy as closely as possible.

## 17.5 Estimating demand using observational data

Let us now consider a different situation. Suppose now you are interested in estimating how the nationwide demand for coffee in the United States changes as the price changes. In this case there is no obvious way to do an experiment. Since you don't have experimental data, you have to use observational data.

The statistical tool that economists use most commonly to address problems of this sort is called regression. A regression is simply a way to express conditional expectations. For example, a regression could describe the expected consumption of coffee by a randomly chosen consumer, conditional on the consumer being female. When we estimate a regression we are trying to describe the relationship between a variable of interest (in our case coffee consumption) and other characteristics, such as gender, income, age, price, and so on. There are many varieties of regression, but we will focus on the simplest form, which is called ordinary least squares or OLS.

So suppose we are given some data on prices and quantity sold of coffee at different time periods. How can we use this data to estimate a demand function?

It is important to think about the data generation process: how was this data produced? We can apply some of the theory developed in earlier chapters on consumer choice.

Think of a consumer as purchasing two things, coffee ($x_1$) and “all other goods” ($x_2$). Good 2 is sometimes referred to as a composite commodity or quantity index, as described in Chapter 7.

Denote the price of coffee by $p_1$, the price of “all other goods” by $p_2$, and the total expenditure by $m$. The utility maximization problem for a single consumer is

$$\max_{x_1, x_2} u(x_1, x_2)$$

such that $p_1x_1 + p_2x_2 = m$.

We can write the demand function for coffee as

$$x_1 = D(p_1, p_2, m).$$

As mentioned in section 2.4, we can multiply prices and income by any positive constant and demand stays the same. So let us multiply prices and income by $1/p_2$. This gives us

$$x_1 = D(p_1/p_2, 1, m/p_2).$$

This says the demand for coffee is a function of the price of coffee relative to the price of all other goods and income relative to the price of all other goods. In practice, we compute these numbers by using a price index, like the Consumer Price Index (CPI) or Personal Consumption Expenditure price index (PCEPI). (See the discussion in Chapter 7 on index numbers to see how these are constructed.)

Now we can add up demand across all consumers to get aggregate demand. In order to avoid additional notation, we will use the same notation as above to write $x = D(p, m)$, where $x$ is now the aggregate demand for coffee, $p$ is the price of coffee divided by the CPI, $m$ is total consumer expenditure divided by the CPI, and $D(p, m)$ is the aggregate demand function.

### Functional form

We now need to pick an algebraic formula for the demand function. There are three forms for demand functions commonly used in practice.

**Linear demand.** $x = c + bp + dm$.

**Log-linear demand.** $\log(x) = \log(c) + b\log(p) + d\log(m)$.

**Semi-log demand.** $\log(x) = c + bp + dm$.

The most popular form is log-linear demand, since it is easy to interpret the coefficients. As we have seen in Chapter 15, section 8, $b$ and $d$ measure the price and income elasticity of demand, respectively. (In these expressions, all logarithms are natural logarithms.)

### Statistical model

Of course, we would not expect our model to fit perfectly, so we need to add an error term, denoted by $e_t$. The error term measures the difference between our ideal specification of demand and the actual observed demand. It can be interpreted as the cumulative effect of all the omitted, unobserved variables that affect demand.

So our final specification of the data-generating process is

$$\log(x_t) = \log(c) + b\log(p_t) + d\log(m_t) + e_t,$$

where the error term is interpreted as the aggregate of all the other variables that might be correlated with coffee consumption.

Under certain conditions, ordinary least squares can be used to provide good estimates of the parameters $(b, c, d)$. The most important condition is that the price of coffee and total expenditure are not correlated with the error term.

It is not hard to see intuitively why this condition is necessary. The coefficient $b$ is supposed to measure how the demand for coffee changes as the price changes holding everything else constant. But if $p_t$ and $e_t$ are positively correlated in the data, then increases in $p_t$ will tend to be associated with increases in $e_t$ in our sample. So the observed change in $x_t$ will depend on both the change in $p_t$ and the change in $e_t$. In this case, we say that there is a confounding effect. We will get a poor estimate of how a change in price affects coffee consumption if other variables are changing systematically as the price of coffee changes.

The ideal way to ensure that the price of coffee is not correlated with the error term is to run an experiment. In this context that would mean choosing different prices of coffee and seeing how demand responds. However, as described above, experimental data of this sort would be difficult to collect for total coffee consumption. Often we are stuck with observational data.

Given what we know about the coffee market, is it likely that changes in the price of coffee would be correlated with factors that influence the demand for coffee? As it happens coffee beans are grown in dozens of countries and are sold on a world market. The supply of coffee beans varies significantly from year to year, with the important effects things such as weather, political events, changes in transportation costs, and so on. From the point of view of a particular country, the price of coffee varies exogenously, since it depend on factors that primarily affect the supply of coffee, not the demand for coffee.

### Estimation

All that remains is to actually do the estimation. We can use a statistics package such as R or Stata to estimate the regression described above. The estimated price elasticity turns out to be −0.077, and the estimated income elasticity turns out to be 0.34. This says that a 1% increase in price results in a 0.77% drop in coffee consumption, so demand for coffee is pretty inelastic. It turns out that this estimate is rather imprecise, but it is the best we can do with the available data.

## 17.6 Identification

In estimating the demand for coffee, we argued that the world price of coffee was exogenous from the point of view of a specific country. In terms of supply and demand, we are saying that supply curve facing a single country is more or less flat at the equilibrium price. The price could shift from year to year, depending on weather and other factors, and the resulting equilibria would trace out the demand curve, as shown in Figure 17.4.

![Figure 17.4](../images/chapter17/fig17-4-shift-in-supply.png)

*Figure 17.4 Shift in supply. In this example, the shifts in the supply curve of coffee trace out the demand curve.*

But suppose we are interested in the world demand for coffee. In this case it is unreasonable to assume that the price is determined exogenously; rather it is determined by the interaction of supply and demand.

For example, we might think that the supply of coffee is more or less fixed in a given year but varies from year to year depending on the weather. In this case, the supply curve shifts, but the demand curve remains constant, and the observed prices and quantities would still lie along the demand function. So estimating demand as a function of price would still make sense.

The problematic case is where both supply and demand are shifting, as in Figure 17.5. In this case, it is impossible to estimate either curve. Generally you can estimate a demand function if there is something that shifts supply and not demand, and you can estimate a supply function if there is something that shifts demand but not supply. But if both curves shift in unknown ways, we can't identify what is driving price changes and quantity changes. This is known as the identification problem.

![Figure 17.5](../images/chapter17/fig17-5-estimating-demand.png)

*Figure 17.5 Estimating demand. Here both demand and supply curves shift over time, so we can't estimate either curve without further information.*

## 17.7 What can go wrong?

Let us return to the simple demand estimation problem described earlier, but now consider a situation where the price of a product is set by the seller rather than the price being exogenously determined on world markets. To be specific, suppose a company called KoffeeTime makes a cold drink called Koffeetino. Over the years they have set the price according to market conditions. When the economic activity is slow, due to a recession, they see the sales of Koffeetino drop, so they quickly cut the price in response. When the economy is booming, they see the sales are high, so they raise the price.

This means that in the historical data we will see high prices associated with high sales and vice versa. The observed “demand curve” slopes up! What is going on? We usually think that high prices cause consumers to purchase less. Here the drop in consumption is causing the prices to be cut. But what is causing the drop in consumption? The answer, in this case, is that income has dropped due to the “bad times.” Income, in this case, is a confounding variable since it affects both the right-hand side and the left-hand side of the regression—both the price and the quantity.

For a fixed level of income, we would expect to see higher prices leading to less demand and lower prices leading to more demand for Koffeetino. If we add income to the regression (as theory tells us to do), then it is possible that we will get a meaningful estimate of price elasticity In econometric language, this is an example of missing variable bias: we failed to include an important variable in the regression and so we got a biased estimate of the effect.

But, in reality, there are always omitted variables—we can never have a complete list of everything that affects demand. For example, it may be that weather affects Koffeetino. In years with particularly cold temperatures sales fall and in warm years sales rise. The company may respond by raising or lowering price in response to the change in sales, leading to the same problem we had before.

As mentioned earlier, omitted variables that are not correlated with price are not much of a problem. But omitted variables that are correlated with price (confounding variables) can result in biased estimates. This will often be the case when the price is chosen, since the choice may depend on lots of things that the econometrician may not subsequently observe.

As it turns out, there are ways to address this problem that are covered in more advanced courses. Experiments are the gold standard, but sometimes observational data can be used to estimate causal effects even without explicit experiments.

## 17.8 Policy evaluation

A common reason to estimate the magnitude of some effect is that we are contemplating some policy change. Ideally, we would run an experiment on a small scale to estimate the impact of the proposed change. But, as we have seen, it is sometimes difficult or costly to run such an experiment. Sometimes we can find a natural experiment that is similar to the ideal experiment we would run if we could.

For example, in 2008 the State of Oregon ran a lottery among low-income adults to determine who would be allowed to apply for Medicare. A year after this lottery, the treatment group—those who were allowed to apply for Medicare—were substantially more likely to be covered by health insurance than those who weren't allowed to apply.[2]

The researchers were able to see how the treated group differed from the control group. In the first year of the study, it turned out that the treated group had higher health care utilization, lower out-of-pocket medical expenditures and medical debt, and better self-reported physical and mental health than the control group. One might reasonably expect that this would carry over to larger populations who were offered the chance to sign up for Medicare.

> **[Note 2]**　Amy Finkelstein et. al., “The Oregon Health Insurance Experiment: Evidence from the First Year,” [http://economics.mit.edu/files/6796](http://economics.mit.edu/files/6796).

Of course, offering people the opportunity to sign up for Medicare is different from extending it to the entire population. In the first case, people still choose to apply and those who apply could be different from the entire population in relevant ways.

### EXAMPLE: Crime and police

It is important to distinguish correlation and causation. A classic example: if we observe more police in precincts with high crime rates, can we conclude that police cause crime? Of course not. A more likely explanation is that the causality runs the other direction: more police were assigned to high crime areas because they had high crime.

If we use statistical procedures to estimate the relationship between numbers of police and crime rates, we may well see a positive relationship (more police are associated with more crime). However, that says nothing about what would happen if we deliberately assigned more police to a given precinct.

In order to understand the causal impact of police on crime rates, we need to understand (1) how police were assigned to precincts in the historical data and (2) how the assignment of additional police to a given precinct changes crime rates.

Ideally we would use a controlled experiment to determine how the number of police affects crime rates. However, sometimes there might be a “natural experiment” that mimics such a random assignment. For example, the police department in Washington, DC, increases the number of police on the street during periods when there are security alerts concerning elevated risk of terrorist activity. Two economists examined the data on crime reports for these days and found that crime was substantially lower, particularly for auto theft.[3]

> **[Note 3]**　Jonathan Klick and Alexander Tababrok, “Using Terror Alert Levels to Estimate the Effect of Police on Crime,” *Journal of Law and Economics* 48:1 (April 2005), 267–79.

## Summary

1\. Statistics can be used to summarize, estimate, test, and predict.

2\. Omitted variable bias occurs when the analyst fails to include an important variable in the regression that is correlated with other variables. In this case the omitted variable is known as a confounding variable.

3\. Observational data can only tell us about correlations, but we normally need experiments to determine causality.

4\. However, in some cases there are natural experiments that can be useful in answering questions of interest.

5\. It is important to distinguish between the effect of a policy that applies to the entire population and the effect of a policy that applies only to those who choose to participate.

6\. In general, in evaluating a policy proposal, the experiment used should be as close as possible to the policy being considered.

## REVIEW QUESTIONS

1\. When the Titanic sank in 1912, both male and female crew members had a higher survival rate than the third-class passengers. However, overall the third-class passengers had a higher survival rate than the crew. What do we call this phenomenon?

2\. Suppose that you want to test the hypothesis that a coin has a probability of $1/2$ of coming up heads when you flip it. You flip it 5 times and it comes up heads every time. How likely is it that you would see a pattern of 5 heads in a row if true probability of coming up heads is $1/2$?

3\. Suppose we estimate a demand function of the form $x = e^{c+bp}$, where $p$ is price, $x$ is the quantity consumed, and $b$ is a parameter. What is this functional form called?
