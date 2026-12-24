---
title: "Chapter 31 Foundations of Aggregate Labor Supply"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1396–1409"
printed_pages: "1357–1370"
transcribed: "2026-12-24"
---

### 31.9. L and S equivalence meets C and K's agents

Krusell et al. (2008) conjecture that the equivalence result of Ljungqvist and Sargent (2007) in continuous time described in section 31.2 extends to a deterministic version of Chang and Kim's (2007) discrete-time framework in section 31.8. Remove the productivity shocks and normalize an agent's efficiency units of labor to one in the latter framework ($z_t=1$ for all $t$). Then Krusell et al. (2008) show how agents choose the constant consumption stream in expression (31.2.8), $\bar c=w/B$, when the steady-state interest rate is equal to the rate of subjective discounting, $1+r=1/\beta$. Krusell et al. (2008) indicate the existence of stationary equilibrium in which agents support that constant consumption stream by alternating between spells of working and enjoying leisure ('time averaging'). They argue that the aggregate allocation is the same as if markets had been complete and there had been employment lotteries.

#### 31.9.1. Guess the value function

Since we are removing the productivity shocks from the model of section 31.8, an agent's single state variable in a stationary equilibrium is his beginning-of-period asset level $a$, before receiving interest earnings. We guess, and will then verify, that an agent's value function $V(a)$ takes the form,

$$V(a)=\begin{cases}\frac{\log\left[\frac{1-\beta}{\beta}a+w\right]-B}{1-\beta}&\text{if }a\le\underline a;\\[4pt]\frac{1}{1-\beta}\left(\log\left[\frac{w}{B}\right]-1\right)+\frac{B}{\beta w}a&\text{if }a\in(\underline a,\bar a);\\[4pt]\frac{\log\left[\frac{1-\beta}{\beta}a\right]}{1-\beta}&\text{if }a\ge\bar a.\end{cases} \tag{31.9.1}$$

To appreciate what motivates our guess, we begin with some observations. In a stationary equilibrium with $1+r=1/\beta$ and no uncertainty, an agent's intertemporal Euler equation (31.8.4) implies constant consumption over time.[10]

> **[Note 10]**　Because of the equality between the market interest rate $1+r$ and the rate of subjective discounting $1/\beta$, any consumption path that varies over time can be improved upon by shifting consumption from periods of high to periods of low consumption. An agent's employment status does not matter since preference specification (31.8.1) is additively separable in consumption and leisure.

Thus, any asset accumulation or decumulation by an agent can only be motivated by that agent's desire to engage in time averaging with respect to his labor supply. For an agent with assets in some range $(\underline a,\bar a)$, we shall show that time averaging is indeed optimal because it enables him to finance an optimal constant consumption level $\bar c=w/B$. But first we discuss our guess of the value function outside of this asset range.

If an agent has too little (too much) assets, he will choose to work forever (to never work) and to consume the highest affordable constant consumption level associated with that labor supply plan. Consider an agent whose beginning-of-period assets $a\le\underline a$ are so low that if he works forever and consumes the highest affordable constant consumption, $w+ra$, that consumption level will be less than or equal to $\bar c=w/B$. We can verify later that such a poor agent will indeed choose to work forever and to consume $w+ra$ in each period. After invoking $r=(1/\beta)-1$, the critical asset limit $\underline a$ is

$$w+\frac{1-\beta}{\beta}\underline a=\frac{w}{B},$$

$$\underline a=\frac{\beta w}{1-\beta}[B^{-1}-1]. \tag{31.9.2}$$

If $n_t=1$ and $c_t=w+ra$ for all $t$, preference specification (31.8.1) yields lifetime utility given by the conjectured value function (31.9.1) when $a\le\underline a$.[11]

Next, consider an agent whose beginning-of-period assets $a\ge\bar a$ are so high that if he never works and consumes the highest affordable constant consumption, $ra$, that consumption level will be greater than or equal to $\bar c=w/B$. We can later verify that such a rich agent will indeed choose never to work and to consume $ra$ in each period. After invoking $r=(1/\beta)-1$, the critical asset limit $\bar a$ is

$$\frac{1-\beta}{\beta}\bar a=\frac{w}{B},$$

$$\bar a=\frac{\beta w}{1-\beta}B^{-1}. \tag{31.9.3}$$

> **[Note 11]**　Under the implicit but necessary parameter restriction for an equilibrium with time averaging, $B>1$, note that asset limit $\underline a$ in (31.9.2) is negative, i.e., only agents who are initially indebted, $a<0$, could conceivably want to choose to work forever with constant consumption equal to $w+ra$.

If $n_t=0$ and $c_t=ra$ for all $t$, preference specification (31.8.1) does yield lifetime utility given by the conjectured value function (31.9.1) when $a\ge\bar a$.

To complete our guess about the value function, draw a straight line between the end point $V(\underline a)$ and the starting point $V(\bar a)$ for the segments with $a\le\underline a$ and $a\ge\bar a$, respectively. This guess is motivated by the insight from section 31.2 that time averaging can under some conditions replace employment lotteries and attain linear combinations in the space of utilities when employment is a discrete choice variable. The linear segment for the value function is expressed in (31.9.1) when $a\in(\underline a,\bar a)$. Note that the slope with respect to assets, $B/(\beta w)$, is the same as the derivative at the end point of the preceding segment for the value function ($a\le\underline a$) as well as the derivative at the starting point of the succeeding segment for the value function ($a\ge\bar a$):

$$V'(a)\Big|_{a\uparrow\underline a}=\frac{\beta^{-1}}{\frac{1-\beta}{\beta}\underline a+w}=\frac{B}{\beta w}$$

$$V'(a)\Big|_{a\downarrow\bar a}=\frac{1}{(1-\beta)\bar a}=\frac{B}{\beta w},$$

where we have invoked expression (31.9.2) and (31.9.3) for $\underline a$ and $\bar a$, respectively.

#### 31.9.2. Verify optimality of time averaging

Without productivity shocks, Bellman equation (31.8.2) can be simplified to

$$V(a)=\max\left\{\begin{aligned}\max_{a'}\{\log((1+r)a+w-a')-B+\beta V(a')\},\\ \max_{a'}\{\log((1+r)a-a')+\beta V(a')\}\end{aligned}\right\}, \tag{31.9.4}$$

where the first max operator selects whether to work, and the budget constraints are substituted into the utility functions. Given our conjectured value function (31.9.1), we solve the optimization problem on the right side of (31.9.4) to verify that our conjectured value function $V(a)$ does indeed emerge on left side of (31.9.4).

Note that the conjectured value function (31.9.1) is (weakly) concave so that the two inner optimization problems (one for working, another for not working) on the right side of (31.9.4) are both concave programming problems. Moreover, since the conjectured value function is continuous and differentiable everywhere, we can solve each optimization problem (for working and for not working) one by one, using first-order conditions, and compare the values. Let $W(a,1)$ and $W(a,0)$ denote the value of working and not working, respectively, and hence, $V(a)=\max\{W(a,1),W(a,0)\}$.

We start by verifying the conjectured value function for $a\in(\underline a,\bar a)$ when time averaging should be an optimal policy. First, conditional on working, take a first-order condition with respect to $a'$ in the first inner optimization problem on the right side of (31.9.4)

$$\frac{1}{(1+r)a+w-a'}=\beta V'(a'),$$

$$a'=\frac{1}{\beta}a+w-\frac{w}{B}. \tag{31.9.5}$$

Here we have invoked the conjectured steady-state interest rate, $1+r=\beta^{-1}$, and proceeded as if $a'$ also falls in the range $(\underline a,\bar a)$ where the conjectured value function (31.9.1) has derivative $V'(a')=B/(\beta w)$. Since $a'$ exceeds $a$, it follows that $a$ must fall below some upper bound $a^\star<\bar a$ in order for $a'\in(\underline a,\bar a)$, where that upper bound $a^\star$ is given by[12]

$$a^\star=\bar a-\beta w<\bar a. \tag{31.9.6}$$

Given the optimal choice of $a'$ in expression (31.9.5), we can compute from the budget constraint that the implied consumption level is $c=w/B$. With

> **[Note 12]**　Using expression (31.9.5) for $a'$, the upper bound $a^\star$ on asset level $a$ that ensures $a'\le\bar a$, can be solved from
>
> $$\frac{1}{\beta}a^\star+w-\frac{w}{B}=\bar a.$$
>
> Multiplying both sides by $\beta$, and subtracting and adding $\bar a$ on the right side, yield
>
> $$a^\star+\beta w-\frac{\beta w}{B}=\beta\bar a-\bar a+\bar a.$$
>
> After invoking expression (31.9.3) for $\bar a$, we find that the last term on the left side is equal to the first two terms on the right side, and hence, we have arrived at the equality in (31.9.6).

choices of both $a'$ and $c$ in hand, we can compute the value of working,

$$\begin{aligned}W(a,1)&=\log(c)-B+\beta V(a')\\&=\log\left(\frac{w}{B}\right)-B+\beta\left\{\frac{1}{1-\beta}\left[\log\left(\frac{w}{B}\right)-1\right]+\frac{B}{\beta w}\left[\frac{1}{\beta}a+w-\frac{w}{B}\right]\right\}\\&=\frac{1}{1-\beta}\left[\log\left(\frac{w}{B}\right)-1\right]+\frac{B}{\beta w}a=V(a),\end{aligned}$$

and hence, we have confirmed that working yields a value equal to our conjectured value function when $a\in(\underline a,a^\star)$, where the upper bound $a^\star$ ensures that $a'\in(\underline a,\bar a)$.

Next, conditional on not working, the first-order condition with respect to $a'$ in the second inner optimization problem on the right side of (31.9.4) is

$$\frac{1}{(1+r)a-a'}=\beta V'(a'),$$

$$a'=\frac{1}{\beta}a-\frac{w}{B}, \tag{31.9.7}$$

where we have invoked the conjectured steady-state interest rate, $1+r=\beta^{-1}$, and proceeded as if $a'$ also falls in the range $(\underline a,\bar a)$ where the conjectured value function (31.9.1) has the derivative $V'(a')=B/(\beta w)$. Since $a'$ falls below $a$, it follows that $a$ must exceed some lower bound $a_\star>\underline a$ in order for $a'\in(\underline a,\bar a)$, where that lower bound $a_\star$ is given by[13]

$$a_\star=\underline a+\beta w>\underline a. \tag{31.9.8}$$

Given the optimal choice of $a'$ in expression (31.9.7), we can compute from the budget constraint that the implied consumption level is $c=w/B$. With

> **[Note 13]**　Using expression (31.9.7) for $a'$, the lower bound $a_\star$ on asset level $a$ that ensures $a'\ge\underline a$, can be solved from
>
> $$\frac{1}{\beta}a_\star-\frac{w}{B}=\underline a.$$
>
> Multiplying both sides by $\beta$, and subtracting and adding $\underline a$ on the right side, yield
>
> $$a_\star-\frac{\beta w}{B}=\beta\underline a-\underline a+\underline a.$$
>
> After invoking expression (31.9.2) for $\underline a$, we find that the first two terms on the right side is greater than the last term on the left side by an amount $\beta w$, and hence, we have arrived at the equality in (31.9.8).

choices of both $a'$ and $c$ in hand, we can compute the value of not working

$$\begin{aligned}W(a,0)&=\log(c)+\beta V(a')\\&=\log\left(\frac{w}{B}\right)+\beta\left\{\frac{1}{1-\beta}\left[\log\left(\frac{w}{B}\right)-1\right]+\frac{B}{\beta w}\left[\frac{1}{\beta}a-\frac{w}{B}\right]\right\}\\&=\frac{1}{1-\beta}\left[\log\left(\frac{w}{B}\right)-1\right]+\frac{B}{\beta w}a=V(a),\end{aligned}$$

and hence, we have confirmed that not working yields a value equal to our conjectured value function when $a\in(a_\star,\bar a)$, where the lower bound $a_\star$ ensures that $a'\in(\underline a,\bar a)$.

Following steps similar to above, we leave as an exercise for the reader to complete the verification of conjectured value function (31.9.1) (or consult the appendix of Krusell et al. (2008)). In particular, we can show that an agent with assets $a\in(\underline a,a_\star)$ ($a\in(a^\star,\bar a)$) strictly prefers to work (not to work) so that his next period's assets $a'$ do not fall outside of the asset range $(\underline a,\bar a)$. Thus, we conclude that agents with assets $a\in(\underline a,\bar a)$ find it optimal to engage in time averaging, i.e., to alternate between work and leisure, to finance an optimal consumption level $\bar c=w/B$ with asset holdings fluctuating within the range $a\in(\underline a,\bar a)$. Also, we can verify that an agent with assets $a\le\underline a$ ($a\ge\bar a$) strictly prefers to work forever (never to work) and choose the highest affordable constant consumption of $c=w+ra$ ($c=ra$).

Krusell et al. (2008) assume that $\beta>0.5$, which is required for $a_\star<a^\star$.[14] Together with expressions (31.9.6) and (31.9.8), it then follows that $\underline a<a_\star<a^\star<\bar a$. Another implicit assumption of Krusell et al. (2008) is that the preference parameter for the disutility of work is high enough so that there exist interior solutions to an agent's lifetime labor supply problem. In our formulation, that parameter restriction is $B>1$.

> **[Note 14]**　To derive a parameter restriction that ensures $a_\star<a^\star$, we substitute expression (31.9.2) and (31.9.3) for $\underline a$ and $\bar a$, respectively, into expression (31.9.8) and (31.9.6) for $a_\star$ and $a^\star$, respectively,
>
> $$a_\star=\underline a+\beta w=\frac{\beta w}{1-\beta}[B^{-1}-1]+\beta w<\frac{\beta w}{1-\beta}B^{-1}-\beta w=\bar a-\beta w=a^\star,$$
>
> which simplifies to $\beta>0.5$.

#### 31.9.3. Equivalence of time averaging and lotteries

Krusell et al. (2008) argue that there exists a stationary equilibrium for the incomplete-market economy where all agents engage in time averaging with assets in the range $(\underline a,\bar a)$, and the aggregate values of $K$ and $L$ are the same as in a corresponding complete-market economy with employment lotteries.

We have already studied equilibrium outcomes in a more general version of the complete-market economy in section 31.8.2. Under our present assumption that all agents have a constant productivity level that is normalized to one, equation (31.8.10) shows that the optimal consumption level is $c=w/B$, and the aggregate labor supply is given by the appropriate version of equation (31.8.12):

$$\frac{K}{L}=\frac{1}{\beta}\frac{K}{L}+w-\frac{w}{BL}, \tag{31.9.9}$$

where once again the capital-labor ratio $K/L$ and the wage $w$ are determined by equations (31.8.9) and (31.8.5a). Hence, we can solve for the aggregate labor supply $L$ from equation (31.9.9).

In the stationary equilibrium of the incomplete-market economy with time averaging, agents are indifferent to alternative lifetime labor supply paths that yield equal present values of labor income. In a competitive equilibrium, an 'invisible hand' arranges agents' labor and savings decisions so that at every point in time, the aggregate labor supply and aggregate asset holdings equal the same constant aggregates $L$ and $K$ as those in the complete-markets economy. An equilibrium interest equal to $1+r=1/\beta$ makes a constant consumption $\bar c=w/B$ be the optimal choice for the worker-consumer.

### 31.10. Two pillars for high elasticity at extensive margin

The high labor supply elasticity at an interior solution for career length rests on two pillars – indivisibilities in labor supply and time separable preferences. Labor supply indivisibilities cause workers to divide their lifetimes into parts working and not working. Time-separable preferences make the choice between those two parts occur at a constant per-period disutility of work, generating that high elasticity of labor supply at an interior solution for career length, i.e., at an extensive margin.

The labor-supply-indivisibility pillar is typically justified by the observation that workers' hours of work are mostly bunched at a few common values with the 'full-time' value predominating. Alternative assumptions about technologies and preferences can generate that outcome. Simple examples include a setup cost at work and a fixed disutility of work. The time-separable-preferences pillar is typically justified as doing a good job of approximating workers' wishes to rest and refresh between periods.

### 31.11. No pillars at intensive margin

No pillars have yet been discovered that would imply a high labor supply elasticity at an intensive margin. Examples of utility functions that generate a high elasticity at an intensive margin have been constructed, but they are very special and seem to rest on no general principles about preferences. We illustrate the absence of pillars by studying reasoning behind a claim by Rogerson and Wallenius (2013, hereafter RW) that "based on existing estimates of the size of nonconvexities and measures of full-time work prior to retirement, it is hard to rationalize values of the IES [intertemporal elasticity of substitution for labor at the intensive margin] that are less than 0.75 [at the full-time work option]."

After documenting that typical retirements seem to be abrupt transitions from full-time work $n_f$ to not working, RW argue that it is reasonable to assume that workers have an option to work part-time at $n_p$. They argue that because few workers are observed to exercise that option, the claim in quotes that we have just cited follows. Thus, they write: "In particular, consider the case in which there is one part-time option available, characterized by hours $n_p=0.5\,n_f$, and that the wage per unit of time for this option" relative to the full-time option is $w_p/w_f\approx0.75$. RW assume that the disutility of work is given by

$$v^{RW}(n)=\frac{1}{1-\frac{1}{\gamma}}\left[1-(1-n)^{1-\frac{1}{\gamma}}\right], \tag{31.11.1}$$

which exhibits a constant IES $\gamma$ for leisure, and an IES for labor of $\gamma(1-n)/n$. We can show that RW would have derived an even higher lower bound of 2.4 for the IES at the intensive margin if they had instead assumed the same functional form with a constant IES $\phi$ for labor that they used in Prescott et al. (2009), namely,

$$v^{P}(n)=n^{1+\frac{1}{\phi}}. \tag{31.11.2}$$

Since it seems that (31.11.1) and (31.11.2) both can work as disutility of work functions that reinforce RW's claim, it is tempting to hope that there is a pillar for a high elasticity at the intensive margin operating here. Unfortunately, that hope would be misplaced because it is easy to demonstrate that RW's claim is brittle and won't survive with other reasonable disutility of work functions. To establish this, by simply blending the two RW disutility functions (31.11.1) and (31.11.2) we can show that RW's analysis would instead show that the IES at the intensive margin can be made arbitrarily low.

#### 31.11.1. Special example of high elasticity at intensive margin

In a time-averaging model with two work options, full-time work is preferred over part-time work if the lower average utility per unit of time under the latter is not sufficient to compensate for the lower part-time wage rate:

$$\frac{v^i(\epsilon^n n_f)}{\epsilon^n n_f}\Big/\frac{v^i(n_f)}{n_f}\ge\frac{\epsilon^w w_f}{w_f}, \tag{31.11.3}$$

where $\epsilon^n$ and $\epsilon^w$ are the part-time fractions of the full-time hours of work ($\epsilon^n=n_p/n_f$) and wage rate ($\epsilon^w=w_p/w_f$), respectively.

For preference specification (31.11.2), condition (31.11.3) becomes

$$\phi\ge\frac{\log(\epsilon^n)}{\log(\epsilon^w)}$$

and hence, under RW's values $\epsilon^n=0.5$ and $\epsilon^w=0.75$, the worker prefers the full-time option over the part-time option whenever the IES $\phi$ for labor is greater than 2.4. RW do not assume these preferences. Instead, they assume (31.11.1), for which condition (31.11.3) yields a lower bound of 0.77 on the IES for labor at full-time work $n_f$, which supports RW's claim quoted above.[15] We depict that parameterization of (31.11.1) as the solid line in Figure 31.11.1; the figure normalizes the disutility of work to be one at full-time work $n_f$.

> **[Note 15]**　While it is inconsequential for preference specification (31.11.2), the specific value of $n_f\in(0,1)$ is central to RW's preference specification (31.11.1). RW set $n_f=0.385$, which they justify by observing that full-time work on an annual basis constitutes 2,000 hours out of an assumed total discretionary time of 5,200 hours.

![Figure 31.11.1](../images/chapter31/fig31-11-1-disutility-of-work.png)
*Figure 31.11.1: Disutility of work where the solid line depicts $v^{RW}(\cdot)$ with IES for labor equal to 0.77 at $n_f$; and the dashed lines represent alternative parameterizations of $v^{LS}(\cdot)$ with an IES at $n_f$ of around 0.1, 0.2, 0.3, 0.4, 0.5, 0.6 and 0.7, respectively, when moving from left to right at the top of the figure.*

#### 31.11.2. Fragility of the special example

RW's finding that the IES for labor must be high to match observations depends sensitively on assuming utility function (31.11.1) or (31.11.2). Ljungqvist and Sargent (2018) establish that sensitivity by blending those two utility functions to get an alternative one:

$$v^{LS}(n)=\mu_1 v^{RW}(n)+\mu_2 v^{P}(\max\{0,n-n_p\}). \tag{31.11.4}$$

The utility function (31.11.4) augments the RW disutility of work, $v^{RW}(n)$, with extra disutility for hours of work above $n_p$ measured by the Prescott et al. (2009) disutility $v^{P}(\max\{0,n-n_p\})$. Specifically, to parameterize the dashed-line utility functions in Figure 31.11.1, we can proceed as follows. We set a common preference parameter $\gamma$ in $v^{RW}(\cdot)$ to be larger than the value deduced in the preceding subsection and select a weight $\mu_1$ that assures that $v^{LS}(n_p)=0.5\cdot0.75$. Each dashed line in the figure is constructed using a different value of $\phi$ in $v^{P}(\cdot)$ and an appropriately adjusted weight $\mu_2$ that assures that $v^{LS}(n_f)=1$.[16]

> **[Note 16]**　By setting $\gamma$ and $\mu_1$ as described in the text, we are assured that $\mu_1 v^{RW}(n_f)<1$, which leaves room for a positive quantity $\mu_2 v^{P}(n_f-n_p)>0$ to be part of $v^{LS}(n_f)=1$. The weights $\mu_1$ and $\mu_2$ then satisfy
>
> $$\mu_1=\frac{0.5\cdot0.75}{v^{RW}(n_p)}\quad\text{and}\quad \mu_2=\frac{1-\mu_1 v^{RW}(n_f)}{v^{P}(n_f-n_p)}.$$
>
> For the record, but without any particular significance, the dashed lines in Figure 31.11.1 are drawn for a parameter $\gamma$ that is twice as large as the one for the solid line (0.96 instead of 0.48), and the values of the parameter $\phi$ are set equal to 0.14, 0.24, 0.33, 0.43, 0.53, 0.63 and 0.73, respectively, when moving across the dashed lines from left to right at the top of the figure.

The utility functions in Figure 31.11.1 are normalized to be one at $n_f$; by construction, they attain the value $0.5\cdot0.75$ at $n_p$. Hence, a worker with any of those preferences would be indifferent between working full time or part time at an interior solution to career length. RW use that indifference to establish a lower bound on the IES for labor, given utility function $v^{RW}(\cdot)$. Without relying on any other nonconvexity than the one used by RW, our alternative utility functions $v^{LS}(\cdot)$ in Figure 31.11.1 demonstrate fragility of RW's conclusion that "it is hard to rationalize values of the IES that are less than 0.75." To the contrary, Ljungqvist and Sargent (2018) showed that it is easy by simply blending preferences that were actually used by RW themselves in closely related contexts.[17]

> **[Note 17]**　The reasoning behind our parameterization of the two components in $v^{LS}$ is as follows. Regarding (31.11.1) with a constant IES $\gamma$ for leisure, we note that the IES for work, as given by $\gamma(1-n)/n$, asymptotes to infinity when hours of work goes to zero. Therefore, for some initial range of hours of work, the IES for labor will necessarily be high, and that heightened willingness to substitute intertemporally means that the disutility of work increases almost linearly over an initial range of hours of work. Thus, with a relatively high $\gamma$, our utility function (31.11.4) relies on an initial extended nearly linear segment of $v^{RW}$ that serves to suppress the attraction of the part-time work option. In specification (31.11.2) with a constant IES $\phi$ for work, a lower value of $\phi$ means an accelerated growth in disutility because at any level of supplied hours, less willingness to substitute intertemporally necessarily shows up as a relatively larger increase in the disutility of work, i.e., in a more convex shape. Thus, with a low value of $\phi$, our utility function (31.11.4) unleashes that strong growth component $v^{P}$ closer to $n_f$, eventually coming to dominate the curvature of our utility function; so the IES for labor at the full-time work option is close to the assumed small value of $\phi$.

While utility functions (31.11.1) and (31.11.2) are often used to estimate labor supply elasticities at intensive margins, the parametric specifications are best thought of as local approximations of the curvature at some observed hours of work. Instead, RW chose to draw dramatic conclusions from the assumption of a globally constant IES for leisure. (They would have drawn even more dramatic ones if they had assumed a globally constant IES for labor). In our judgement, drawing sweeping conclusions about the labor supply elasticity at the intensive margin from such a shaky extrapolation from a reasonable local property of a utility function to a global one falls far short of providing the general economic forces provided by the two pillars that support a high elasticity at the extensive margin.

### 31.12. Concluding remarks

A high aggregate labor supply elasticity hinges on a substantial fraction of agents being at an interior solution with respect to their lifetime labor supplies. This finding emerges from models with finitely-lived agents who choose career length and also in Chang and Kim's (2007) model of infinitely-lived agents who engage in time averaging across periods of work and leisure.

When agents are finitely lived, two forces can lower the labor supply elasticity: (1) government financed social security retirement schemes that leave agents at a corner solution with respect to their choices of career lengths, and (2) large adverse labor market shocks towards the end of working lives that prematurely terminate careers by pushing the shadow value of additional labor earnings below the utility of leisure in early retirement.

It is an occasion to celebrate that two camps of researchers, namely, those who have championed high and low labor supply elasticities, have come together in adopting the same theoretical framework. Nevertheless, the serious division between the two camps about quantitative magnitudes of labor supply elasticities persists. But we see the emergence of agreement over a basic theoretical framework as genuine progress relative to the earlier stalemate when proponents of employment lotteries used macroeconomic observations to build support for their aggregation theory, while opponents brought a different set of microeconomic observations to refute the employment lotteries allocation mechanism.[18]

> **[Note 18]**　It would be a mistake to regard the abandonment of a stand-in household with its employment lotteries as unconditional surrender to the other tradition in macroeconomics of overlapping generations models that has commonly postulated incomplete markets. The reason is that earlier work in the overlapping generations tradition has often postulated an exogenous
>
> retirement age, shutting down the key choice focused on in time-averaging models of career choice. It is the possibility of interior solutions to lifetime labor supply in combination with indivisible labor that have led real business cycle researchers like Prescott (2006) to embrace lifecycle models of labor supply.

To illustrate how far we have come, we revisit our own section 29.6 reasoning, where we are concerned about an asymmetry between idle firms and idle workers in a particular model. While idle firms are truly indifferent about their operating status because operating firms are just breaking even without making any profits, "the aggregation theory behind the stand-in household has an additional aspect that is not present in the theory that aggregates over firms, namely, it says how consumption and leisure are smoothed across households with the help of an extensive set of contingent claim markets. This market arrangement and randomization device stands at the center of the employment lottery model. To us, it seems that they make the aggregation theory behind the stand-in household fundamentally different than the well-known aggregation theory for the firm side." Well, we now also can assert that this difference is not important for those households who, being at an interior solution for lifetime labor supply, are about to choose whether to supply more of their indivisible labor by extending their careers before retiring.

Having a diverse group of researchers focus on a common set of observations on lifetime labor supply within a common theoretical framework bodes well for the eventual arrival of what we hope will be the "labor supply elasticity accord" foretold by Ljungqvist and Sargent (2011).
