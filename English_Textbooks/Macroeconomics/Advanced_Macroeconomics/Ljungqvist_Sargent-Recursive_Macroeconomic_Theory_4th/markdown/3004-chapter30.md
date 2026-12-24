---
title: "Chapter 30 Matching Models Mechanics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1342–1352"
printed_pages: "1303–1313"
transcribed: "2026-12-24"
---

### 30.5. Directed search: age-specific matching functions

Following Menzio, Telyukova and Visschers (2016), we now assume age-specific matching functions. Within a particular submarket and matching function, firms post vacancies for a particular age of unemployed workers; only workers of that age are allowed to sit in that matching function. Such a directed search setting leads to a block recursive structure in which agents’ value and policy functions and measures of market tightness are independent of the distribution of workers across states of employment and unemployment. Two important features are (1) computation of equilibria simplifies; (2) the congestion externalities of section 30.4 vanish because there is no longer a mixture of heterogeneous workers sitting inside a matching function.

To facilitate a transparent presentation, we shut down differences in productivity, each employed worker produces $y$; and let age be the only source of heterogeneity. Matches break up exogenously with probability $s$.

#### 30.5.1. Value functions and market tightness

A key difference from the section 30.4 setting is that there are now age-specific measures of market tightness $\theta_i$ and values of vacancy creation $V_i$. Corresponding to value functions (30.4.2)–(30.4.5), we have

$$J_i = y - w_i + \beta(1-s)J_{i+1} \tag{30.5.1}$$

$$V_i = -c + \beta q(\theta_i)J_{i+1} \tag{30.5.2}$$

$$E_i = w_i + \beta[(1-s)E_{i+1} + sU_{i+1}] \tag{30.5.3}$$

$$U_i = z + \beta\theta_i q(\theta_i)E_{i+1} + \beta[1-\theta_i q(\theta_i)]U_{i+1}$$

$$= z + \beta U_{i+1} + \beta\theta_i q(\theta_i)[E_{i+1}-U_{i+1}], \tag{30.5.4}$$

where we have already imposed the zero-profit condition in vacancy creation on the right sides of these equations. After also imposing $V_i=0$ on the left side of (30.5.2), a zero-profit condition becomes

$$q(\theta_i) = \frac{c}{\beta J_{i+1}}. \tag{30.5.5}$$

The age-specific match surplus is given by

$$S_i = J_i + E_i - U_i \tag{30.5.6}$$

and as before, Nash bargaining determines how this surplus is shared by a worker and a firm according to

$$E_i - U_i = \phi S_i = \frac{\phi}{1-\phi}J_i. \tag{30.5.7}$$

After substituting expressions (30.5.5) and (30.5.7) into (30.5.4), the value of an unemployed worker of age $i$ becomes

$$U_i = z + \beta U_{i+1} + \beta\theta_i\frac{c}{\beta J_{i+1}}\frac{\phi}{1-\phi}J_{i+1} = z + \beta U_{i+1} + \frac{\phi}{1-\phi}c\theta_i. \tag{30.5.8}$$

Next, substitutions of expressions (30.5.1), (30.5.3) and (30.5.8) into (30.5.6), yield an equation for the match surplus in terms of market tightness;

$$S_i = J_i + E_i - U_i = y - w_i + \beta(1-s)J_{i+1}$$

$$+ w_i + \beta[(1-s)E_{i+1} + sU_{i+1}] - \left[z + \beta U_{i+1} + \frac{\phi}{1-\phi}c\theta_i\right]$$

$$= y - z - \frac{\phi}{1-\phi}c\theta_i + \beta(1-s)S_{i+1}$$

$$= \sum_{j=0}^{T-i}\beta^j(1-s)^j\left[y - z - \frac{\phi}{1-\phi}c\theta_{i+j}\right], \tag{30.5.9}$$

where the last equality emerges after continued substitutions of subsequent match surpluses at higher ages, $S_{i+j}$, with the terminal value $S_{T+1}=0$.

To arrive at a characterization of equilibrium market tightness in terms of primitives, we start by deriving two expressions for wages that must be satisfied in an equilibrium. A first expression is based on the no-profit condition for vacancy creation. Specifically, solve forward for the value of a filled job in equation (30.5.1)

$$J_{i+1} = y - w_{i+1} + \beta(1-s)J_{i+2} = \sum_{j=0}^{T-i-1}\beta^j(1-s)^j[y-w_{i+1+j}]$$

$$= \frac{1-\beta^{T-i}(1-s)^{T-i}}{1-\beta(1-s)}y - \sum_{j=0}^{T-i-1}\beta^j(1-s)^j w_{i+1+j}. \tag{30.5.10}$$

By substituting this expression into (30.5.5), multiplying through by $[1-\beta(1-s)]$, and rearranging, we obtain

$$[1-\beta(1-s)]\sum_{j=0}^{T-i-1}\beta^j(1-s)^j w_{i+1+j} = [1-\beta^{T-i}(1-s)^{T-i}]y - \frac{r+s}{q(\theta_i)}c, \tag{30.5.11}$$

where the last term uses $\beta^{-1}[1-\beta(1-s)] = [1-r-(1-s)] = r+s$. A second expression requires that wage payments are consistent with Nash bargaining. Specifically, use equations (30.5.3) and (30.5.8) and solve forward for a worker’s part of the match surplus:

$$E_{i+1}-U_{i+1} = w_{i+1} + \beta[(1-s)E_{i+2} + sU_{i+2}] - \left[z + \beta U_{i+2} + \frac{\phi}{1-\phi}c\theta_{i+1}\right]$$

$$= w_{i+1}-z - \frac{\phi}{1-\phi}c\theta_{i+1} + \beta(1-s)[E_{i+2}-U_{i+2}]$$

$$= \sum_{j=0}^{T-i-1}\beta^j(1-s)^j w_{i+1+j} - \frac{1-\beta^{T-i}(1-s)^{T-i}}{1-\beta(1-s)}z$$

$$- \frac{\phi}{1-\phi}c\sum_{j=0}^{T-i-1}\beta^j(1-s)^j\theta_{i+1+j}. \tag{30.5.12}$$

By substituting (30.5.10) and (30.5.12) into (30.5.7), $(1-\phi)[E_{i+1}-U_{i+1}] = \phi J_{i+1}$, and rearranging, we arrive at

$$[1-\beta(1-s)]\sum_{j=0}^{T-i-1}\beta^j(1-s)^j w_{i+1+j} = [1-\beta^{T-i}(1-s)^{T-i}][\phi y + (1-\phi)z]$$

$$+ [1-\beta(1-s)]\phi c\sum_{j=0}^{T-i-1}\beta^j(1-s)^j\theta_{i+1+j}. \tag{30.5.13}$$

Set the right sides of (30.5.11) and (30.5.13) equal to each other and rearrange to get

$$[1-\beta(1-s)]\frac{\phi}{1-\phi}c\sum_{j=0}^{T-i-1}\beta^j(1-s)^j\theta_{i+1+j}$$

$$= [1-\beta^{T-i}(1-s)^{T-i}][y-z] - \frac{r+s}{(1-\phi)q(\theta_i)}c. \tag{30.5.14}$$

This expression determines age-specific market tightnesses and is a counterpart of expression (29.3.14) in the standard matching model with infinitely-lived workers.[18]

> **[Note 18]**　By imposing an infinite lifespan, $T=\infty$, and constant market tightness, $\theta_i=\theta$, expression (30.5.14) reduces to (29.3.14). Likewise, the same manipulations of expressions (30.5.11) and (30.5.13), including the imposition of constant wages, $w_i=w$, yield expressions (29.3.6) and (29.3.11) in the standard matching model with infinitely-lived workers.

Equilibrium market tightnesses can be computed recursively. Starting at age $T$, firms choose not to create any vacancies, $\theta_T=0$, since workers of age $T$ are known to retire next period, and hence there would be no return to investing in such vacancies. Solving backward, measures of market tightness can then be computed recursively from expression (30.5.14).

#### 30.5.2. Job finding rate is decreasing in age

To determine the dynamics of age-specific market tightness, we compute differences in match surpluses between two adjacent ages $i$ and $i+1$, for $i=1,2,\ldots,T-1$, using expression (30.5.9):

$$S_i-S_{i+1} = \sum_{j=0}^{T-i}\beta^j(1-s)^j[y-z] - \sum_{j=0}^{T-i-1}\beta^j(1-s)^j[y-z]$$

$$- \frac{\phi}{1-\phi}c\sum_{j=0}^{T-i}\beta^j(1-s)^j\theta_{i+j} + \frac{\phi}{1-\phi}c\sum_{j=0}^{T-i-1}\beta^j(1-s)^j\theta_{i+1+j}$$

$$= \beta^{T-i}(1-s)^{T-i}[y-z] - \frac{\phi}{1-\phi}c\theta_i$$

$$+ \frac{\phi}{1-\phi}c\sum_{j=0}^{T-i-1}\beta^j(1-s)^j[1-\beta(1-s)]\theta_{i+1+j}$$

$$= \beta^{T-i}(1-s)^{T-i}[y-z] - \frac{\phi}{1-\phi}c\theta_i$$

$$+ [1-\beta^{T-i}(1-s)^{T-i}][y-z] - \frac{r+s}{(1-\phi)q(\theta_i)}c$$

$$= y-z - \frac{r+s+\phi\theta_i q(\theta_i)}{(1-\phi)q(\theta_i)}c, \tag{30.5.15}$$

where we replace the term with the summation sign in the second equality by the right side of equation (30.5.14).

Under the assumption of long-lived workers, i.e., a large $T$, young workers’ experiences should resemble those of infinitely-lived workers. This can be confirmed from expression (30.5.15), evaluated at some young ages $i$ and $i+1$, for which match surpluses would have to be practically the same. Specifically, a near-zero value of the last equality in (30.5.15) shows that the equilibrium value of $\theta_i$ would be practically identical to that of market tightness in the standard matching model with infinitely-lived workers, as given by equation (29.3.14). The incentives of those firms and young workers to engage in job creation are practically identical with those in a standard matching model with infinitely-lived workers because the matches into which they enter will almost certainly break before workers retire, and at most of those future separations, the worker will still be much younger than retirement age $T+1$. Therefore, in the setting of this section, young workers’ experiences are similar to those of infinitely-lived workers.

Because workers have finite lives, equilibrium values of $\theta_i$ have to be less than market tightness in the standard matching model with infinitely-lived workers. Subject to the risk of workers retiring before an exogenous job destruction shock, the ‘invisible hand’ compensates firms that create vacancies with a higher probability of filling vacancies, i.e., a lower equilibrium value of market tightness. By the last equality in (30.5.15), it follows that $S_i-S_{i+1}$ is strictly positive, so match surpluses are decreasing in age, $S_i>S_{i+1}$. By substituting (30.5.7) into (30.5.5), $q(\theta_i)=c/(\beta(1-\phi)S_{i+1})$, we can confirm that market tightness also declines in age, and hence a worker’s job finding rate decreases with age.

The declining job finding rate becomes especially pronounced towards the end of a worker’s labor market career, more so with a low exogenous separation rate $s$, i.e., when jobs are expected to last long in the absence of retirement. As an illustration, Figure 30.5.1 reports a numerical example where the job finding index is a worker’s job finding probability relative to that of the youngest worker (with the highest job finding probability).[19] The axis labeled mean job duration, calculated as $1/s$, identifies different economies defined by their exogenous job destruction rate $s$. For each such economy, the age-specific job finding index is shown for older workers defined by their times to retirement.

![Figure 30.5.1](../images/chapter30/fig30-5-1-job-finding-index.png)

*Figure 30.5.1: Job finding index of older workers, defined by their time left until retirement, in different economies, defined by their mean job duration. The index is a worker’s job finding probability relative to that of the youngest worker in respective economy.*

> **[Note 19]**　As in common parameterizations of matching models, the elasticity $\alpha$ of a Cobb-Douglas matching function with respect to unemployment and a worker’s bargaining power $\phi$ are set equal to each other and near the middle of the unit interval, $\alpha=\phi=0.5$, and the replacement ratio in unemployment is around half of worker productivity, $z/y=0.6$. The annual discount rate is 4 percent, and a worker’s labor market career lasts 45 years. (The model period is set to be one day.) For different economies indexed by their exogenous job destruction rates $s$, the vacancy cost $c$ and a multiplicative efficiency parameter $A$ in the matching function are chosen to yield an unemployment rate of 5 percent in a corresponding matching model with infinitely-lived workers. (When there is no calibration target for vacancies, fixing either $c$ or $A$ amounts to a normalization, with the other parameter then being used to target an unemployment rate.)

#### 30.5.3. Block recursive equilibrium computation

The value and policy functions and measures of market tightness described in the previous subsections are independent of the distributions of workers across age and employment and unemployment states. It is analytically convenient to be able to derive those quantities before computing distributions of workers in a steady state or along transition paths or in response to aggregate shocks. For an example of business cycle analysis in a matching model with directed search, see Menzio and Shi (2011) who bring out the benefits of such block recursive structures. They show how agents’ value and policy functions depend on the aggregate state of the economy through realization of aggregate shocks only, and not through endogenous distributions of workers across employment and unemployment states.

In our present framework, it is easy to compute a steady state. Under the assumption of a stationary population in which the number of new labor market entrants of age 1 equals the number of retiring workers of age $T+1$, the age-specific unemployment rates in a steady state are computed as follows. At age 1, all new entrants are unemployed since it takes at least one period to be matched with a vacancy, $u_1=1$. The unemployment rates for subsequent ages, $i=2,3,\ldots,T$, are then sequentially computed as

$$u_i = [1-\theta_{i-1}q(\theta_{i-1})]u_{i-1} + s(1-u_{i-1}). \tag{30.5.16}$$

Besides having enough matching functions to assure that each type of worker-job pair is matched within its own matching function, a block recursive equilibrium requires that matching and production technologies both exhibit constant returns to scale and that financial funds are available in perfectly elastic supply. The latter condition is actually an equilibrium outcome under a common assumption in the matching literature that preferences are linear in consumption. Linear preferences make workers not only risk neutral but also indifferent to the timing of consumption at a gross interest equal to the inverse of their subjective discount factor, $\beta^{-1}$, so that they are willing to finance new vacancy creation and to acquire ownership of existing firms, valued by their ‘match capital’ in filled jobs. Moreover, under the assumption of linear preferences, those asset holdings can be omitted from a worker’s Bellman equations because they do not affect equilibrium outcomes in labor markets.[20]

Other assumptions, such as a small open economy and an internationally given interest rate, could support a block recursive equilibrium, but even when block recursivity fails to prevail, the assumption of directed search simplifies equilibrium computation by eliminating congestion externalities that would otherwise arise if heterogeneous workers and jobs were to reside inside the same matching function.

> **[Note 20]**　Many expositions of matching models don’t spell out a general equilibrium but instead simply list workers and firms as separate actors, taking workers to be hand-to-mouth consumers of wage income or unemployment benefits, and firms as profit maximizers while being silent about how they are financed. But as suggested above, an equilibrium of a matching model with risk-neutral preferences can be interpreted as a general equilibrium analogous to ones in growth models of earlier chapters: workers own firms that are merely intermediaries who hire factors of production and operate technologies to maximize shareholder value.

#### 30.5.4. Welfare analysis

Because directed search eliminates congestion externalities, we can expect a decentralized equilibrium to be Pareto optimal, conditional on Hosios efficiency conditions being satisfied. Moreover, the block recursive structure in the present framework means that the welfare maximum of each generation can be studied in isolation from other generations. The reason is that a block recursive structure eliminates feedbacks from aggregates to outcomes that can be deduced from individual decision problems. Recall that value and policy functions and measures of market tightness can be derived before computing distributions of workers across age and employment and unemployment states. Our discussion in the previous subsection alerts us to one caveat attached to this consequence of block recursiveness in our present overlapping generations framework: each new generation enters the economy as unemployed and without the resources needed to create the vacancies that will allow them eventually to become employed. But this caveat constitutes no obstacle to connecting the welfare analysis of a single generation to that of the overall economy, since all agents are indifferent to intertemporal trades that occur at a gross rate of return $\beta^{-1}$. That is, any earlier born worker with resources available in the present period and who will be alive next period, is willing to postpone consumption to fund vacancy creation in the present period in exchange for repayment with interest next period.

The planner’s optimization problem for a single generation $i$ becomes

$$\max_{\theta_1,\{\theta_i,u_i\}_{i=2}^{T}} z u_1 - \theta_1 u_1 c$$

$$+ \sum_{i=2}^{T}\beta^{i-1}\{ y[(1-s)(1-u_{i-1}) + \theta_{i-1}q(\theta_{i-1})u_{i-1}] + z u_i - \theta_i u_i c\}$$

subject to

$$u_i = [1-\theta_{i-1}q(\theta_{i-1})]u_{i-1} + s(1-u_{i-1}), \quad \text{for } i=2,\ldots,T,$$

given $u_1=1$.

The optimal choice of market tightness for the last age is $\theta_T=0$ since there is a cost term for posting such vacancies but no future return because workers will retire at age $T+1$. First-order conditions for remaining choice variables are

$$\theta_i:\quad -\beta^{i-1}u_i c + \beta^i y[q(\theta_i)+\theta_i q'(\theta_i)]u_i$$

$$- \beta^i\lambda_{i+1}[q(\theta_i)+\theta_i q'(\theta_i)]u_i = 0, \quad i=1,\ldots,T-1$$

$$u_i:\quad \beta^{i-1}[z-\theta_i c] - \beta^{i-1}\lambda_i + \beta^i y[-(1-s)+\theta_i q(\theta_i)]$$

$$- \beta^i\lambda_{i+1}[1-\theta_i q(\theta_i)-s] = 0, \quad i=2,\ldots,T-1$$

$$u_T:\quad \beta^{T-1}[z-\theta_T c] - \beta^{T-1}\lambda_T = 0.$$

After rearranging and simplifying, the first-order conditions can be written

$$\theta_i:\quad c = \beta q(\theta_i)[1-\alpha](y-\lambda_{i+1}), \quad \text{for } i=1,\ldots,T-1 \tag{30.5.17}$$

$$u_i:\quad \lambda_i = z-\theta_i c - \beta[1-\theta_i q(\theta_i)-s](y-\lambda_{i+1}),$$

$$\text{for } i=2,\ldots,T-1 \tag{30.5.18}$$

$$u_T:\quad \lambda_T = z, \tag{30.5.19}$$

where $\alpha$ is the elasticity of matching with respect to unemployment, $\alpha=-q'(\theta)\theta/q(\theta)$, and the last expression invokes $\theta_T=0$. These equations enable us to solve backward for measures of optimal market tightness. Starting with terminal shadow value $\lambda_T=z$, equation (30.5.17) for $i=T-1$ determines optimal market tightness $\theta_{T-1}$. Next, given $\lambda_T$ and $\theta_{T-1}$, equation (30.5.18) for $i=T-1$ determines $\lambda_{T-1}$, and in that manner, we can continue solving backward until we eventually recover all measures of optimal market tightness.

By applying this algorithm, the optimal market tightness $\theta_i$, for $i=1,\ldots,T-1$, can be expressed recursively as

$$[1-\beta^{T-i}(1-s)^{T-i}][y-z]$$

$$= \left(\frac{r+s}{(1-\alpha)q(\theta_i)} + [1-\beta(1-s)]\frac{\alpha}{1-\alpha}\sum_{j=0}^{T-i-1}\beta^j(1-s)^j\theta_{i+1+j}\right)c. \tag{30.5.20}$$

Comparing this with equilibrium expression (30.5.14) confirms our conjecture that the equilibrium allocation is Pareto optimal so long as a worker’s bargaining power is equal to the elasticity of matching with respect to unemployment, $\phi=\alpha$.

### 30.6. Concluding remarks

Ljungqvist and Sargent (2017) showed that in a variety of matching models, productivity changes affect both business cycle and welfare state dynamics through a single intermediate channel called the fundamental surplus. Thus, in studying welfare state dynamics, Mortensen and Pissarides (1999b) and Ljungqvist and Sargent (2007) attribute the outbreak of European unemployment after the late 1970s to changes in the economic environment in conjunction with the generous unemployment benefits offered by European government, i.e., a higher $z$ in the formulation of matching models in this chapter. In a matching model with directed search by workers with permanently different productivities, Mortensen and Pissarides (1999b) model ‘skill-biased’ technology shocks in terms of a mean preserving spread of the distribution of productivities. There is a convex inverse relationship between the unemployment rate and worker productivity across submarkets, so moving workers to a lower range of productivities causes a larger increase in unemployment than a decrease that would caused by moving workers to higher productivities. Because the relationship becomes more convex for a higher value of $z$, unemployment increases more in high $z$ Europe than in low $z$ America. In a matching model with skill accumulation and unemployment benefits that are paid as a fixed replacement rate of a worker’s past earnings, Ljungqvist and Sargent (2007) study how European unemployment erupts in ‘turbulent’ times, modeled as an increased risk of skill loss at layoff events, both under random search in a single matching function but more so under directed search. They conclude that “the cost of posting vacancies is the lynchpin, or to use a less kind metaphor, the tail that wags the dog, of matching models.” Then how is it that vacancy costs that are commonly calibrated to be small relative to aggregate output turn out to wag the dog in some matching models but not in others? The answer is that it all depends on whether the fundamental surplus fraction is small. Here it helps to remember that the fundamental surplus fraction serves as an upper bound on the fraction of a job’s output that the invisible hand can allocate to vacancy creation.

As mentioned in the introduction of this chapter as well as in the concluding remarks of chapter 29, an important difference between matching models and search models is whether there are congestion externalities. It is helpful to recall how Lucas and Prescott (1974) and Pissarides (1992) summarized these distinct frameworks. In their search-island economy, Lucas and Prescott remarked that “the injury a searching worker imposes on his fellows is of exactly the type as the injury a seller of any good imposes on his fellow sellers: the equilibrium expected return from job search serves the function of any other equilibrium price of signalling to suppliers the correct social return from an additional unit supplied.” Things are very different in Pissarides’s (1992) matching model with two-period-lived overlapping generations in which workers who remain unemployed in the first period of life lose skills. Because all unemployed workers congest the same matching function, “a temporary shock to employment can persist for a long time [outlasting the maximum duration of any worker’s unemployment]. The key mechanism is a thin market externality that reduces the supply of jobs when the duration of unemployment increases. ... persistence and multiple equilibria are possible even with constant returns production and matching technologies.”

Directed search in matching models disarms congestion externalities because heterogeneous workers (and/or heterogeneous jobs) no longer sit in the same matching function. Directed search simultaneously simplifies equilibrium computation and eradicates congestion externalities.[21] In some matching models with directed search, all types of heterogeneous workers prefer to sit in their assigned matching functions, but there are other models populated by some workers who would like to ‘sneak’ into another matching function. For example, an older worker in section 30.5 would prefer to sit in a matching function with younger workers and thereby enjoy a higher job finding probability. A firm encountering such a deviant job applicant would be disappointed with that worker’s type, but nevertheless to recover some of its sunk vacancy-posting cost would engage in Nash bargaining with the older worker and form a match because the match surplus is positive.

> **[Note 21]**　Scope for beneficial government interventions remain in matching models with directed search whenever the elasticity of a matching function with respect to unemployment does not equal a worker’s Nash bargaining power $\phi$, i.e., whenever the Hosios efficiency condition is violated.
