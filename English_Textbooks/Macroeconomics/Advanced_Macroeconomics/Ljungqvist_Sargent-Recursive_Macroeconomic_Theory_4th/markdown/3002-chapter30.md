---
title: "Chapter 30 Matching Models Mechanics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1322–1330"
printed_pages: "1283–1291"
transcribed: "2026-12-24"
---

### 30.3. Business cycle simulations

To illustrate that a small fundamental surplus fraction is essential for generating ample unemployment volatility over the business cycle in matching models, we use Hall's (2005) specification with discrete time and a random productivity process. The monthly discount factor $\beta$ corresponds to a 5-percent annual rate and the value of leisure is $z = 0.40$. The elasticity of matching with respect to unemployment is $\alpha = 0.235$, and the exogenous monthly separation rate is $s = 0.034$. Aggregate productivity takes on five values $y_s$ uniformly spaced around a mean of one on the interval $[0.9935, 1.00565]$, and is governed by a monthly transition probability matrix $\Pi$ with probabilities that are zero except as follows: $\pi_{1,2} = \pi_{4,5} = 2(1 - \rho)$, $\pi_{2,3} = \pi_{3,4} = 3(1 - \rho)$, with the upper triangle of the transition matrix symmetrical to the lower triangle and the diagonal elements equal to one minus the sums of the nondiagonal elements. The resulting serial correlation of $y$ is $\rho$, which is parameterized to be $\rho = 0.9899$. To facilitate the sensitivity analysis, following Ljungqvist and Sargent (2017), we alter Hall's model period from one month to one day.

#### 30.3.1. Hall's sticky wage

Following Hall (2005), we posit a fixed wage $\hat{w} = 0.9657$, which equals the flexible wage that would prevail at the median productivity level under standard Nash bargaining (with equal bargaining weights, $\phi = 0.5$). Figure 30.3.1 reproduces Hall's figures 2 and 4 for those two models. The solid line and the upper dotted line depict unemployment rates at different productivities for the sticky-wage model and the standard Nash-bargaining model, respectively.[9] Unemployment is almost invariant to productivity under Nash bargaining but responds sensitively under the sticky wage. These outcomes are explained by differences in job-finding rates, as shown by the dashed line and the lower dotted line for the sticky-wage model and the standard Nash-bargaining model, respectively,

![Figure 30.3.1](../images/chapter30/fig30-3-1-sticky-wage.png)

*Figure 30.3.1: Sticky-wage model. Unemployment rates and daily job-finding rates at different productivities (given a fixed wage $\hat{w} = 0.9657$), where the dotted lines with almost no slopes are counterparts from a standard Nash-bargaining model.*

expressed at our daily frequency.[10] Under the sticky wage, high productivities cause firms to post many vacancies, making it easy for unemployed workers to find jobs, while the opposite is true when productivity is low.

We conduct a sensitivity analysis of the choice of the fixed wage $\hat{w}$. The solid line in Figure 30.3.2 shows how the average unemployment rate varies with the fixed wage $\hat{w}$. A small set of wages spans outcomes ranging from very low to very high average unemployment rates. Small variations in a fixed wage close to productivity generate large changes in the fundamental surplus fraction, $(y - \hat{w})/y$. Free entry of firms makes that map directly into the amount of resources devoted to vacancy creation. The dashed line in Figure 30.3.2 delineates implications for the volatility of unemployment. The standard deviation of unemployment is nearly zero at the left end of the graph where the job-finding probability is almost one for all productivity levels. Unemployment volatility then increases for higher constant wages until, outside of the graph at the right end, vacancy creation becomes so unprofitable that average unemployment converges to its maximum of 100 percent, causing there to be no more fluctuations.

![Figure 30.3.2](../images/chapter30/fig30-3-2-fixed-wage-volatility.png)

*Figure 30.3.2: Sticky-wage model. Average unemployment rate and standard deviation of unemployment for different postulated values of the fixed wage.*

At Hall's fixed wage $\hat{w} = 0.9657$, Figure 30.3.2 shows a standard deviation of unemployment equal to 1.80 percentage points, which is close to the target of 1.54 to which Hall (2005) calibrated his model.

#### 30.3.2. Hagedorn and Manovskii's high value of leisure

It turns out that by elevating the value of leisure, the standard Nash-bargaining model can attain the same volatility of unemployment as does the sticky wage model of the previous subsection. To illustrate this, we use Hall's (2005) parameterized environment but now simply assume standard Nash wage bargaining in order to study Hagedorn and Manovskii's (2008) analysis of the consequences of positing a high value $z = 0.960$ of leisure and a low bargaining power of workers $\phi = 0.0135$. These parameter values imply a high standard deviation of 1.4 percentage points for unemployment. Figure 30.3.3, which depicts outcomes for different constellations of $z \in [0.4, .99]$ and $\phi \in [0.001, 0.5]$, sheds light on the sensitivity of outcomes to the choice of parameters. To construct the figure, for each pair $(z, \phi)$, we adjusted the efficiency parameter $A$ of the matching function to make the average unemployment rate stay at 5.5 percent. Because

it implies a a small fundamental surplus fraction, a high value of leisure is essential for obtaining large variations in market tightness and a high volatility of unemployment.

To match the elasticity of wages with respect to productivity, Hagedorn and Manovskii (2008) require a low bargaining power for workers. Given the above parameterization with $(z, \phi) = (0.960, 0.0135)$, we obtain a wage elasticity of 0.44, which is approximately the value that Hagedorn and Manovskii had targeted. To conduct a sensitivity analysis to variations in $z$ and $\phi$, Figure 30.3.4 employs the same computational approach underlying Figure 30.3.3. The figure confirms that a low $\phi$ is required to obtain a low wage elasticity.[11]

Taken together, Figures 30.3.3 and 30.3.4 seem to settle a difference of opinions in favor of Hagedorn and Manovskii (2008, p. 1696), who argued that “the volatility of labor market tightness is almost independent of $[\phi]$ and is determined only by the level of $z$.” Rogerson and Shimer (2011, p. 660) apparently disagreed when they instead emphasized that wages are rigid under the calibration of “Hagedorn and Manovskii (2008), although it is worth noting that the authors do not interpret their paper as one with wage rigidities. They calibrate ... a small value for the workers' bargaining power $[\phi]$. This significantly amplifies productivity shocks ...” But Figures 30.3.3 and 30.3.4 indicate that the low wage elasticity of Hagedorn and Manovskii (2008) is incidental to and neither necessary nor sufficient to obtain a high volatility of unemployment. We suggest that instead of stressing the importance of a rigid wage, as Rogerson and Shimer did, what should be concluded is the general principle that the fundamental surplus fraction must be small in order to amplify business cycle responses to productivity changes.

![Figure 30.3.3](../images/chapter30/fig30-3-3-nash-unemployment-std.png)

*Figure 30.3.3: Nash-bargaining model. Standard deviation of unemployment in percentage points for different constellations of the value of leisure $z$, and the bargaining power of workers $\phi$.*

![Figure 30.3.4](../images/chapter30/fig30-3-4-nash-wage-elasticity.png)

*Figure 30.3.4: Nash-bargaining model. Wage elasticity with respect to productivity for different constellations of the value of leisure $z$, and the bargaining power of workers $\phi$. (Note that the axes are rotated relative to Figure 30.3.3.)*

#### 30.3.3. Hall and Milgrom's alternating-offer bargaining

Hall and Milgrom's (2008) model of alternating-offer wage bargaining is another way to increase unemployment volatility. Except for the wage formation process, their environment is Hall's (2005). But Hall and Milgrom parameterize it differently. One difference between Hall and Milgrom's parameterization and Hall's (2005) plays an especially important role in setting the fundamental surplus: Hall and Milgrom' raised the value of leisure to $z = 0.71$ from Hall's value of $z = 0.40$. Section 30.2.8 taught us that the values of leisure and of the firm's cost of delay in bargaining $\gamma$ are likely to be critical determinants of the elasticity of market tightness with respect to productivity and hence of the volatility of unemployment.

But that is not what Hall and Milgrom (2008) chose to emphasize. Instead, they stressed how much the outside value of unemployment is suppressed in alternating-offer wage bargaining since disagreement no longer leads to unemployment but instead to another round of bargaining. So from Hall and Milgrom's perspective a key parameter is the exogenous rate $\delta$ at which parties break up between bargaining rounds. Figure 30.3.5 shows how different constellations of $(\gamma, \delta)$ affect the standard deviation of unemployment. For each pair $(\gamma, \delta)$, we adjust the efficiency parameter $A$ of the matching function to make the average unemployment rate stay at 5.5 percent. Because Hall and Milgrom (2008) assumed that productivity shocks are not the sole source of unemployment fluctuations, leading them to lower their target standard deviation of unemployment to 0.68 percentage points – a target attained with their parameterization $(\gamma, \delta) = (0.27, 0.0055)$ and reproduced in Figure 30.3.5.

Figure 30.3.5 supports our earlier finding that the cost of delay $\gamma$ together with the value of leisure $z$ are the keys to generating higher volatility of unemployment. Without a cost of delay sufficiently high to reduce the fundamental surplus fraction, the exogenous separation rate between bargaining rounds matters little.[12]

Although Hall and Milgrom (2008, p. 1670) notice that their “sum of $z$ and $\gamma$ is ... not very different from the value of $z$ by itself in ... Hagedorn and Manovskii's calibration” (as studied in our section 30.3.2), they deemphasized

![Figure 30.3.5](../images/chapter30/fig30-3-5-aob-unemployment-std.png)

*Figure 30.3.5: Alternating-offer bargaining model. Standard deviation of unemployment in percentage points for different constellations of firms' cost of delay $\gamma$ in bargaining and the exogenous separation rate $\delta$ while bargaining.*

this similarity and instead emphasized differences in mechanisms across Hagedorn and Manovskii's model and theirs. Focusing on the fundamental surplus tells us that it is their similarity that should be stressed. Hall and Milgrom's and Hagedorn and Manovskii's models are united in requiring a small fundamental surplus fraction to generate high unemployment volatility over the business cycle.

#### 30.3.4. Matching and bargaining protocols in a DSGE model

Christiano, Eichenbaum and Trabandt (2016) compare consequences of assuming alternative-offer bargaining (AOB) and Nash bargaining in a dynamic stochastic general equilibrium (DSGE) model with a matching function. They find that, if they adjust structural parameters across the two models to fit the data, models parameters estimated under the two alternative assumptions are able to account for the data equally well. That includes comparable performance in generating observed unemployment volatility. The solid lines in Figure 30.3.6 depict responses of unemployment to a neutral technology shock that are virtually identical across the two models. But beneath those nearly identical responses there resides a substantial difference in estimates of a key parameter under the

![Figure 30.3.6](../images/chapter30/fig30-3-6-dsge-impulse-response.png)

*Figure 30.3.6: Impulse response of unemployment to a neutral technology shock in the DSGE analyses. The solid lines refer to estimates of AOB and Nash bargaining models, respectively. The dashed lines refer to perturbed models where parameter values for the replacement ratio and, in the AOB model, for a firm's cost to make a counteroffer are cut in half. The two solid (dashed) lines are almost indistinguishable, except for the Nash bargaining model being slightly below the AOB model.*

two assumptions, namely, the replacement rate from unemployment insurance, a parameter that corresponds to our value of leisure $z$. They estimate a value of 0.37 under the AOB model versus 0.88 with the Nash bargaining model.

Christiano et al. (2016, pp. 1551-1552) remark that their high estimate of the value of leisure in the Nash bargaining model “... is reminiscent of Hagedorn and Manovskii's (2008) argument that a high replacement ratio has the potential to boost the volatility of unemployment”.[13] To elaborate, Christiano et al. demonstrate that if they restrict the replacement rate in the Nash bargaining model to be the same as that of the AOB model and then recalculate the impulse response functions, then there occurs a dramatic deterioration in the performance of the Nash bargaining model. Thus, the dashed line in Figure 30.3.6 show how unemployment becomes much less responsive to a neutral technology shock under that perturbation in the replacement rate.

Christiano et al. (2016, p. 1547) proceed to interpret their low estimate of the value of leisure in the AOB model as meaning that “the replacement ratio does not play a critical role in the AOB model's ability to account for the data.” Their account conceals that the fundamental surplus is really at work once again. Christiano et al. generously conducted for us a perturbation of the AOB model that can be regarded as the analogue to their perturbation of the Nash bargaining model; namely, a cutting in half of both the replacement rate 0.37 and a firm's cost of delay in bargaining, where the latter in their model is a firm's cost of making a counteroffer calibrated to 0.6 of a firm's daily revenue per worker.[14] As sections 30.2.8 and 30.3.3 lead us to expect, this perturbation of the AOB model also brings a dramatic deterioration in performance, one as bad as that of the perturbed Nash bargaining model: the dashed lines depicting a dampened impulse response of unemployment to a neutral technology shock in Figure 30.3.6 are almost the same across the two perturbed models. We conclude from this exercise that contrary to what Christiano et al. say, the replacement ratio is critical in the AOB model too, and that what is needed to make the fundamental surplus fraction small in that model is a combination of very high values of the replacement rate and a firm's cost of delay in bargaining.

> **[Note 9]**　Unemployment is a state variable that is not just a function of the current productivity, as are all of the other variables, but depends on the history of the economy. But high persistence of productivity and the high job-finding rates make the unemployment rate that is observed at a given productivity level be well approximated by expression (29.3.2) evaluated at the market tightness $\theta$ prevailing at that productivity (see Hall (2005, p. 59)).

> **[Note 10]**　Our daily job-finding rates are roughly 1/30 of the monthly rates in Hall (2005, figures 2 and 4), confirming our conversion from a monthly to a daily frequency.

> **[Note 11]**　Note that the axes in Figure 30.3.4 are rotated relative to Figure 30.3.3, for easy viewing of the relationship.

> **[Note 12]**　To be specific, our formula (30.2.26) for the steady-state comparative statics is an approximation of the elasticity of market tightness at the rear end of Figure 30.3.5 where the exogenous rate $\delta$ at which parties break up between bargaining rounds is equal to Hall and Milgrom's (2008) assumed job destruction rate of 0.0014 per day.

> **[Note 13]**　See section 30.3.2 above.

> **[Note 14]**　Christiano et al. (2016) assume that it takes one day for a wage offer to be extended, with a firm and a worker alternating in making an offer.
