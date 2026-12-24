---
title: "Chapter 29 Equilibrium Search, Matching, and Lotteries"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1259–1273"
printed_pages: "1220–1234"
transcribed: "2026-12-24"
---

### 29.4. Matching model with heterogeneous jobs

Acemoglu (1997), Bertola and Caballero (1994), and Davis (1995) explore matching models where heterogeneity on the job supply side must be negotiated through a single matching function, which gives rise to additional externalities. Here, we will study an infinite horizon version of Davis's model, which assumes that heterogeneous jobs are created in the same labor market with only one matching function. We extend our basic matching framework as follows: Let there be $I$ types of jobs. A filled job of type $i$ produces $y^i$. The cost in each period of creating a measure $v^i$ of vacancies of type $i$ is given by a strictly convex upward-sloping cost schedule, $C^i(v^i)$. In a decentralized equilibrium, we will assume that vacancies are competitively supplied at a price equal to the marginal cost of creating an additional vacancy, $C^{i\prime}(v^i)$, and we retain the assumption that firms employ at most one worker. Another implicit assumption is that $\{y^i, C^i(\cdot)\}$ are such that all types of jobs are created in both the decentralized steady state and the socially optimal steady state.

#### 29.4.1. A steady state

In a steady state, there will be a time-invariant distribution of employment and vacancies across types of jobs. Let $\eta^i$ be the fraction of type $i$ jobs among all vacancies. With respect to a job of type $i$, the value of an employed worker, $E^i$, and a firm's values of a filled job, $J^i$, and a vacancy, $V^i$, are given by

$$J^i = y^i - w^i + \beta[sV^i + (1 - s)J^i], \tag{29.4.1}$$

$$V^i = -C^{i\prime}(v^i) + \beta\{q(\theta)J^i + [1 - q(\theta)]V^i\}, \tag{29.4.2}$$

$$E^i = w^i + \beta[sU + (1 - s)E^i], \tag{29.4.3}$$

$$U = z + \beta\left\{\theta q(\theta)\sum_j \eta^j E^j + [1 - \theta q(\theta)]U\right\}, \tag{29.4.4}$$

where the value of being unemployed, $U$, reflects that the probabilities of being matched with different types of jobs are equal to the fractions of these jobs among all vacancies.

After imposing a zero-profit condition on all types of vacancies, we arrive at the analogue to equation (29.3.6),

$$w^i = y^i - \frac{r + s}{q(\theta)} C^{i\prime}(v^i). \tag{29.4.5}$$

As before, Nash bargaining can be shown to give rise to still another characterization of the wage,

$$w^i = z + \phi\left[y^i - z + \theta\sum_j \eta^j C^{j\prime}(v^j)\right], \tag{29.4.6}$$

which should be compared to equation (29.3.13). After setting the two wage expressions (29.4.5) and (29.4.6) equal to each other, we arrive at a set of equilibrium conditions for the steady-state distribution of vacancies and the labor market tightness,

$$y^i - z = \frac{r + s + \phi\theta q(\theta)\frac{\sum_j \eta^j C^{j\prime}(v^j)}{C^{i\prime}(v^i)}}{(1 - \phi)q(\theta)} C^{i\prime}(v^i). \tag{29.4.7}$$

When we next turn to the efficient allocation in the current setting, it will be useful to manipulate equation (29.4.7) in two ways. First, subtract from this equilibrium expression for job $i$ the corresponding expression for job $j$,

$$y^i - y^j = \frac{r + s}{(1 - \phi)q(\theta)}\left[C^{i\prime}(v^i) - C^{j\prime}(v^j)\right]. \tag{29.4.8}$$

Second, multiply equation (29.4.7) by $v^i$ and sum over all types of jobs,

$$\sum_i v^i(y^i - z) = \frac{r + s + \phi\theta q(\theta)}{(1 - \phi)q(\theta)} \sum_i v^i C^{i\prime}(v^i). \tag{29.4.9}$$

(This expression is reached after invoking $\eta^j \equiv v^j/\sum_h v^h$, and an interchange of summation signs.)

#### 29.4.2. Welfare analysis

The social planner's optimization problem becomes

$$\max_{\{v_t^i, n_{t+1}^i\}_{t,i}} \sum_{t=0}^{\infty} \beta^t\left[\sum_j y^j n_t^j + z\left(1 - \sum_j n_t^j\right) - \sum_j C^j(v_t^j)\right], \tag{29.4.10a}$$

subject to

$$n_{t+1}^i = (1 - s)n_t^i + q\left(\frac{\sum_j v_t^j}{1 - \sum_j n_t^j}\right) v_t^i, \quad \forall i,\ t \geq 0, \tag{29.4.10b}$$

given

$$\{n_0^i\}_i. \tag{29.4.10c}$$

The first-order conditions with respect to $v_t^i$ and $n_{t+1}^i$, respectively, are

$$-\beta^t C^{i\prime}(v_t^i) + \lambda_t^i q(\theta_t) + \frac{q'(\theta_t)}{1 - \sum_j n_t^j}\sum_j \lambda_t^j v_t^j = 0, \tag{29.4.11}$$

$$-\lambda_t^i + \beta^{t+1}(y^i - z) + \lambda_{t+1}^i(1 - s) + \frac{q'(\theta_{t+1})\theta_{t+1}}{1 - \sum_j n_{t+1}^j}\sum_j \lambda_{t+1}^j v_{t+1}^j = 0. \tag{29.4.12}$$

To explore the efficient relative allocation of different types of jobs, we subtract from equation (29.4.11) the corresponding expression for job $j$,

$$\lambda_t^i - \lambda_t^j = \frac{\beta^t\left[C^{i\prime}(v_t^i) - C^{j\prime}(v_t^j)\right]}{q(\theta_t)}. \tag{29.4.13}$$

Next, we do the same computation for equation (29.4.12) and substitute equation (29.4.13) into the resulting expression evaluated at a stationary solution,

$$y^i - y^j = \frac{r + s}{q(\theta)}\left[C^{i\prime}(v^i) - C^{j\prime}(v^j)\right]. \tag{29.4.14}$$

A comparison of equation (29.4.14) to equation (29.4.8) suggests that there will be an efficient relative supply of different types of jobs in a decentralized equilibrium only if $\phi = 0$. For any strictly positive $\phi$, the difference in marginal costs of creating vacancies for two different jobs is smaller in the decentralized equilibrium as compared to the social optimum; that is, the decentralized equilibrium displays smaller differences in the distribution of vacancies across types of jobs. In other words, the decentralized equilibrium creates relatively too many “bad jobs” with low $y$'s or, equivalently, relatively too few “good jobs” with high $y$'s. The inefficiency in the mix of jobs disappears if the workers have no bargaining power so that the firms reap all the benefits of upgrading jobs.[1] But from before we know that workers' bargaining power is essential to correct an excess supply of the total number of vacancies.

To investigate the efficiency with respect to the total number of vacancies, multiply equation (29.4.11) by $v^i$ and sum over all types of jobs,

$$\sum_i \lambda_t^i v_t^i = \frac{\beta^t \sum_i v_t^i C^{i\prime}(v_t^i)}{q(\theta_t) + q'(\theta_t)\theta_t}. \tag{29.4.15}$$

Next, we do the same computation for equation (29.4.12) and substitute equation (29.4.15) into the resulting expression evaluated at a stationary solution,

$$\sum_i v^i(y^i - z) = \frac{r + s + \alpha\theta q(\theta)}{(1 - \alpha)q(\theta)} \sum_i v^i C^{i\prime}(v^i). \tag{29.4.16}$$

A comparison of equations (29.4.16) and (29.4.9) suggests the earlier result from the basic matching model; that is, an efficient total supply of jobs in a decentralized equilibrium calls for $\phi = \alpha$.[2] Hence, Davis (1995) concludes that there is a fundamental tension between the condition for an efficient mix of jobs ($\phi = 0$) and the standard condition for an efficient total supply of jobs ($\phi = \alpha$).

> **[Note 1]**　The interpretation that $\phi = 0$, which is needed to attain an efficient relative supply of different types of jobs in a decentralized equilibrium, can be made precise in the following way: Let $v$ and $n$ denote any sustainable stationary values of the economy's measure of total vacancies and employment rate, that is, $sn = q\left(\frac{v}{1-n}\right)v$. Solve the social planner's optimization problem in equation (29.4.10) subject to the additional constraints $\sum_i v_t^i = v$, $\sum_i n_{t+1}^i = n$ $\forall t \geq 0$, given $\{n_0^i : \sum_i n_0^i = n\}$. After applying the steps in the main text to the first-order conditions of this problem, we arrive at the very same expression (29.4.14). Thus, if $\{v, n\}$ is taken to be the steady-state outcome of the decentralized economy, it follows that equilibrium condition (29.4.8) satisfies efficiency condition (29.4.14) when $\phi = 0$.

> **[Note 2]**　The suggestion that $\phi = \alpha$, which is needed to attain an efficient total supply of jobs in a decentralized equilibrium, can be made precise in the following way. Suppose that the social planner is forever constrained to some arbitrary relative distribution, $\{\gamma^i\}$, of types of jobs and vacancies, where $\gamma^i \geq 0$ and $\sum_i \gamma^i = 1$. The constrained social planner's problem is then given by equations (29.4.10) subject to the additional restrictions $v_t^i = \gamma^i v_t$, $n_t^i = \gamma^i n_t$ $\forall t \geq 0$. That is, the only choice variables are now total vacancies and employment, $\{v_t, n_{t+1}\}$. After consolidating the two first-order conditions with respect to $v_t$ and $n_{t+1}$, and evaluating at a stationary solution, we obtain

$$\sum_j y^j \gamma^j - z = \frac{r + s + \alpha\theta q(\theta)}{(1 - \alpha)q(\theta)} \sum_j \gamma^j C^{j\prime}(\gamma^j v).$$

By multiplying both sides by $v$, we arrive at the very same expression (29.4.16). Thus, if the arbitrary distribution $\{\gamma^i\}$ is taken to be the steady-state outcome of the decentralized economy, it follows that equilibrium condition (29.4.9) satisfies efficiency condition (29.4.16) when $\phi = \alpha$.

#### 29.4.3. The allocating role of wages I: separate markets

The last section clearly demonstrates Hosios's (1990) characterization of the matching framework: “Though wages in matching-bargaining models are completely flexible, these wages have nonetheless been denuded of any allocating or signaling function: this is because matching takes place before bargaining and so search effectively precedes wage-setting.” In Davis's matching model, the problem of wages having no allocating role is compounded through the existence of heterogeneous jobs. But as discussed by Davis, this latter complication would be overcome if different types of jobs were *ex ante* sorted into separate markets. Equilibrium movements of workers across markets would then remove the tension between the optimal mix and the total supply of jobs. Different wages in different markets would serve an allocating role for the labor supply across markets, even though the equilibrium wage in each market would still be determined through bargaining after matching.

Let us study the outcome when there are such separate markets for different types of jobs and each worker can participate in only one market at a time. The modified model is described by equations (29.4.1), (29.4.2), and (29.4.3), where the market tightness variable is now also indexed by $i$ and $\theta^i$, and the new expression for the value of being unemployed is

$$U = z + \beta\{\theta^i q(\theta^i)E^i + [1 - \theta^i q(\theta^i)]U\}. \tag{29.4.17}$$

In an equilibrium, an unemployed worker attains the value $U$ regardless of which labor market he participates in. The characterization of a steady state proceeds along the same lines as before. Let us here reproduce only three equations that will be helpful in our reasoning. The wage in market $i$ and the annuity value of an unemployed worker can be written as

$$w^i = \phi y^i + (1 - \phi)\frac{r}{1+r}U, \tag{29.4.18}$$

$$\frac{r}{1+r}U = z + \frac{\phi \theta^i C^{i\prime}(v^i)}{1 - \phi}, \tag{29.4.19}$$

and the equilibrium condition for market $i$ becomes

$$y^i - z = \frac{r + s + \phi\theta^i q(\theta^i)}{(1 - \phi)q(\theta^i)} C^{i\prime}(v^i). \tag{29.4.20}$$

The social planner's objective function is the same as expression (29.4.10a), but the earlier constraint (29.4.10b) is now replaced by

$$n_{t+1}^i = (1 - s)n_t^i + q\left(\frac{v_t^i}{u_t^i}\right) v_t^i,$$

$$1 = \sum_j\left(u_t^j + n_t^j\right),$$

where $u_t^i$ is the measure of unemployed workers in market $i$. At a stationary solution, the first-order conditions with respect to $v_t^i$, $u_t^i$, and $n_{t+1}^i$ can be combined to read

$$y^i - z = \frac{r + s + \alpha\theta^i q(\theta^i)}{(1 - \alpha)q(\theta^i)} C^{i\prime}(v^i). \tag{29.4.21}$$

Equations (29.4.20) and (29.4.21) confirm Davis's finding that the social optimum can be attained with $\phi = \alpha$ as long as different types of jobs are sorted into separate markets.

It is interesting to note that the socially optimal wages, that is, equation (29.4.18) with $\phi = \alpha$, imply wage differences for *ex ante* identical workers. Wage differences here are not a sign of any inefficiency but rather necessary to ensure an optimal supply and composition of jobs. Workers with higher pay are compensated for an unemployment spell in their job market, which is on average longer.

#### 29.4.4. The allocating role of wages II: wage announcements

According to Moen (1997), we can reinterpret the socially optimal steady state in the last section as an economy with competitive wage announcements instead of wage bargaining with $\phi = \alpha$. Firms are assumed to freely choose a wage to announce, and then they join the market offering this wage without any bargaining. The socially optimal equilibrium is attained when workers as wage takers choose between labor markets, so that the value of an unemployed worker is equalized in the economy.

To demonstrate that wage announcements are consistent with the socially optimal steady state, consider a firm with a vacancy of type $i$ which is free to choose any wage $\tilde{w}$ and then join a market with this wage. A labor market with wage $\tilde{w}$ has a market tightness $\tilde{\theta}$ such that the value of unemployment is equal to the economy-wide value $U$. After replacing $w$, $E$, and $\theta$ in equations (29.4.3) and (29.4.17) by $\tilde{w}$, $\tilde{E}$, and $\tilde{\theta}$, we can combine these two expressions to arrive at a relationship between $\tilde{w}$ and $\tilde{\theta}$,

$$\tilde{w} = \frac{r}{1+r}U + \frac{r + s}{\tilde{\theta}q(\tilde{\theta})}\left(\frac{r}{1+r}U - z\right). \tag{29.4.22}$$

The expected present value of posting a vacancy of type $i$ for one period in market $(\tilde{w}, \tilde{\theta})$ is

$$-C^{i\prime}(v^i) + q(\tilde{\theta})\beta\sum_{t=0}^{\infty} \beta^t(1 - s)^t(y^i - \tilde{w}) = -C^{i\prime}(v^i) + q(\tilde{\theta})\frac{y^i - \tilde{w}}{r + s}.$$

After substituting equation (29.4.22) into this expression, we can compute the first-order condition with respect to $\tilde{\theta}$ as

$$q'(\tilde{\theta})\frac{y^i}{r + s} - \frac{z}{\tilde{\theta}^2} + \left[\frac{1}{\tilde{\theta}^2} - \frac{q'(\tilde{\theta})}{r + s}\right]\frac{r}{1+r}U = 0.$$

Since the socially optimal steady state is our conjectured equilibrium, we get the economy-wide value $U$ from equation (29.4.19) with $\phi$ replaced by $\alpha$. The substitution of this value for $U$ into the first-order condition yields

$$y^i - z = \frac{r + s + \alpha\tilde{\theta}q(\tilde{\theta})}{(1 - \alpha)q(\tilde{\theta})} \frac{\theta^i}{\tilde{\theta}} C^{i\prime}(v^i). \tag{29.4.23}$$

The right side is strictly decreasing in $\tilde{\theta}$, so by equation (29.4.21) the equality can only hold with $\tilde{\theta} = \theta^i$. We have therefore confirmed that the wages in an optimal steady state are such that firms would like freely to announce them and to participate in the corresponding markets without any wage bargaining. The equal value of an unemployed worker across markets ensures the participation of workers, who now also act as wage takers.

### 29.5. Employment lotteries

Consider a labor market without search and matching frictions but where labor is indivisible. An individual can supply either one unit of labor or no labor at all, as assumed by Hansen (1985) and Rogerson (1988). In such a setting, employment lotteries can be welfare enhancing. The argument is best understood in Rogerson's static model, but with physical capital (and its implication of diminishing marginal product of labor) removed from the analysis. We assume that a single good can be produced with labor, $n$, as the sole input in a constant returns to scale technology,

$$f(n) = \gamma n, \quad \text{where} \quad \gamma > 0. \tag{29.5.1}$$

In a competitive equilibrium, the equilibrium wage is then equal to $\gamma$. Following Hansen and Rogerson, the preferences of an individual are assumed to be additively separable in consumption, $c$, and labor,

$$u(c) - v(n).$$

The standard assumptions are that both $u$ and $v$ are twice continuously differentiable and increasing, but while $u$ is strictly concave, $v$ is convex. However, as pointed out by Rogerson, the precise properties of the function $v$ are not essential because of the indivisibility of labor. The only values of $v(n)$ that matter are $v(0)$ and $v(1)$. Let $v(0) = 0$ and $v(1) = A > 0$. An individual who can supply one unit of labor in exchange for $\gamma$ units of goods would then choose to do so if

$$u(\gamma) - A \geq u(0),$$

and otherwise the individual would choose not to work.

The proposed allocation might be improved upon by introducing employment lotteries. That is, each individual chooses a probability of working, $\psi \in [0,1]$, and he trades his stochastic labor earnings in contingency markets. We assume a continuum of agents so that the idiosyncratic risks associated with employment lotteries do not pose any aggregate risk, and the contingency prices are then determined by the probabilities of events occurring. (See chapters 8, 13, and 14.) Let $c_1$ and $c_2$ be the individual's choice of consumption when working and not working, respectively. The optimization problem becomes

$$\max_{c_1, c_2, \psi} \psi[u(c_1) - A] + (1 - \psi)u(c_2),$$

subject to

$$\psi c_1 + (1 - \psi)c_2 \leq \psi\gamma,$$

$$c_1, c_2 \geq 0, \quad \psi \in [0,1].$$

At an interior solution for $\psi$, the first-order conditions for consumption imply that $c_1 = c_2$,

$$\psi u'(c_1) = \psi\lambda,$$

$$(1 - \psi)u'(c_2) = (1 - \psi)\lambda,$$

where $\lambda$ is the multiplier on the budget constraint. Since there is no harm in also setting $c_1 = c_2$ when $\psi = 0$ or $\psi = 1$, the individual's maximization problem can be simplified to read

$$\max_{c, \psi} u(c) - \psi A, \tag{29.5.2}$$

subject to $c \leq \psi\gamma$, $c \geq 0$, $\psi \in [0,1]$.

The welfare-enhancing potential of employment lotteries is implicit in the relaxation of the earlier constraint that $\psi$ could only take on two values, 0 or 1. With employment lotteries, the marginal rate of transformation between leisure and consumption is equal to $\gamma$.

The solution to expression (29.5.2) can be characterized by considering three possible cases:

*Case 1.* $A/u'(0) \geq \gamma$.

*Case 2.* $A/u'(0) < \gamma < A/u'(\gamma)$.

*Case 3.* $A/u'(\gamma) \leq \gamma$.

The introduction of employment lotteries will only affect individuals' behavior in the second case. In the first case, if $A/u'(0) \geq \gamma$, it will under all circumstances be optimal not to work ($\psi = 0$), since the marginal value of leisure in terms of consumption exceeds the marginal rate of transformation even at a zero consumption level. In the third case, if $A/u'(\gamma) \leq \gamma$, it will always be optimal to work ($\psi = 1$), since the marginal value of leisure falls short of the marginal rate of transformation when evaluated at the highest feasible consumption per worker. The second case implies that expression (29.5.2) has an interior solution with respect to $\psi$ and that employment lotteries are welfare enhancing. The optimal value, $\psi^*$, is then given by the first-order condition

$$\frac{A}{u'(\gamma\psi^*)} = \gamma.$$

An example of the second case is shown in Figure 29.5.1. The situation here is such that the individual would choose to work in the absence of employment lotteries, because the curve $u(\gamma n) - u(0)$ is above the curve $v(n)$ when evaluated at $n = 1$. After the introduction of employment lotteries, the individual chooses the probability $\psi^*$ of working, and his welfare increases by $\triangle_\psi - \triangle$.

![Figure 29.5.1](../images/chapter29/fig29-5-1-employment-lottery.png)

*Figure 29.5.1: The optimal employment lottery is given by probability $\psi^*$ of working, which increases expected welfare by $\triangle_\psi - \triangle$ as compared to working full-time, $n = 1$.*

### 29.6. Lotteries for households versus lotteries for firms

Prescott (2005b) focuses on the role of nonconvexities at the level of individual households and production units in the study of business cycles. On the household side, he envisions indivisibilities in labor supply like those in the previous section, while on the firm side, he uses capacity constraints as an example. In spite of these nonconvexities at the micro level, where all units are assumed to be infinitesimal, Prescott points out that the aggregate economy is convex when there are lotteries for households and lotteries for firms that serve to smooth the nonconvexities and that thereby deliver both a stand-in household and a stand-in firm.

Prescott thus recommends an aggregation theory to rationalize a stand-in household that is analogous to better-known aggregation results that underlie the stand-in firm and the aggregate production function. He emphasizes the formal similarities associated with smoothing out nonconvexities by aggregating over firms, on the one hand, and aggregating over households, on the other. Here we shall argue that the economic interpretations that attach to these two types of aggregation make the two aggregation theories very different.[3] Perhaps this explains why this aggregation method has been applied more to firms than to households.[4]

Before turning to a critical comparison of the two aggregation theories, we first describe a simple technology that will capture the essence of Prescott's example of nonconvexities on the firm side, while leaving intact most of our analysis in section 29.5.

> **[Note 3]**　Our argument is based on Ljungqvist and Sargent's (2005) comment on Prescott (2005b).

> **[Note 4]**　Sherwin Rosen often used a lottery model for the household. Instead of analyzing why a particular individual chose higher education, Rosen modeled a family with a continuum of members that allocates fractions of its members to distinct educational choices that involve different numbers of years of schooling. See Ryoo and Rosen (2003).

#### 29.6.1. An aggregate production function

We replace our earlier linear technology (29.5.1) with a production technology based on a strictly concave function $g(\cdot)$,

$$g(0) = 0, \quad g(1) = \gamma, \quad g' > 0, \quad g'' < 0 \quad \Longrightarrow \quad g'(1) < \gamma.$$

The point of normalization, $g(1) = \gamma$, will be a focal point in our analysis, and the strict concavity of $g$ ensures that $g'(1) < \gamma$.

We assume that there is a continuum of firms and each firm has a production technology given by

$$f(n) = \begin{cases} g(n) & \text{if } n \geq 1, \\ 0 & \text{otherwise}, \end{cases} \tag{29.6.1}$$

where $n$ is the amount of labor employed in the firm. Note that production can take place only if the firm employs at least $n \geq 1$.[5] We normalize the measure of households in section 29.5 to unity and assume that there is a measure of firms equal to $Z < 1$, i.e., there are more households than firms. Each household owns an equal share of all firms.

In a competitive equilibrium where $N$ households are working, there will be $\min\{N, Z\}$ firms in operation. Because of the technological constraint in (29.6.1), firms will choose to operate only if they can employ at least one worker. Moreover, competitive forces will guarantee that the maximum number of firms is operating subject to the constraint that each firm employs at least one worker. This is an implication of our assumption of decreasing returns to scale in each firm. The assumption guarantees that it is profitable to operate many small firms rather than one large firm and that all operating firms will employ the same amount of labor. Thus, in a competitive equilibrium, aggregate output as a function of aggregate employment $N$ is given by

$$F(N) = \begin{cases} N\gamma & \text{if } N < Z, \\ Z\,g(N/Z) & \text{if } N \geq Z. \end{cases} \tag{29.6.2}$$

The aggregate production function in (29.6.2) can be understood as follows. In the first case, only $N$ firms are active and each employs one worker. Hence, aggregate output is equal to $N g(1) = N\gamma$, and the economy is operating at less than full capacity because there are idle firms ($N < Z$). In the second case, all $Z$ firms are active and each one employs the same amount of labor, $n = N/Z$. Hence, aggregate output is equal to $Z g(N/Z)$, and the economy is operating at full capacity in the sense that there are no idle firms. Note that the aggregate production function in (29.6.2) is convex even though individual firms are subject to a nonconvexity in (29.6.1).

> **[Note 5]**　As a clarification, note that we do not impose an integer constraint on employment in a firm. It is true that each household in section 29.5 faces the integer constraint of supplying either one unit of labor or no labor at all. However, a household that chooses to work can very well divide its one unit of labor across several firms.

We now turn to an example of time-varying capacity utilization to compare and criticize the aggregation theory underlying the stand-in household in section 29.5 and the aggregation theory underlying the aggregate production function in (29.6.2).[6]

> **[Note 6]**　There are three differences between Prescott's (2005b) example and ours, but none materially affects our illustration of time-varying capacity utilization. First, Prescott postulates an additional production factor, capital, that can also be freely allocated across firms. Second, Prescott assumes a technology for creating new firms. Third, Prescott studies technology shocks while we explore preference shocks.

#### 29.6.2. Time-varying capacity utilization

We assume that the stand-in household in section 29.5 is subject to an aggregate preference shock where the disutility of working can take on two different values, $A \in \{0, \bar{A}\}$. The parameters satisfy the following restrictions:

$$\frac{\bar{A}}{u'(0)} < \gamma, \qquad g'\left(\frac{1}{Z}\right) < \frac{\bar{A}}{u'\left[Z\,g\left(\frac{1}{Z}\right)\right]}. \tag{29.6.3}$$

These parameter restrictions are the analogue to the parameter restriction in case 2 of section 29.5. In particular, restrictions (29.6.3) guarantee an interior solution with respect to the employment lottery when $A = \bar{A}$, i.e., employment will then satisfy $N \in (0,1)$ where $N$ is both the measure of households working and the probability of an individual household working since the population of all households is normalized to one.

To see that parameter restrictions (29.6.3) guarantee an interior solution with respect to $N$ when $A = \bar{A}$, we will examine why neither $N = 0$ nor $N = 1$ can constitute an equilibrium. First, we can reject $N = 0$ with the following argument. Whenever $N < Z$, competition among firms drives up the equilibrium wage to $w = g(1) = \gamma$. That is, firms are then not a scarce input in production and, therefore, earn no rents. Given the equilibrium wage $w = \gamma$, the first inequality in (29.6.3) states that the stand-in household's first-order conditions would be violated if $N = 0$. Second, we can reject an equilibrium outcome with $N = 1$ as follows. At full employment, all firms are operating and aggregate output is given by $Z g(1/Z)$, which is also equal to per capita output since the measure of households is normalized to one. Moreover, according to section 29.5, households will trade in contingent claims prior to the outcome of the employment lottery so that each household's consumption is also given by $c = Z g(1/Z)$. The equilibrium wage at full employment is given by $w = g'(1/Z)$, i.e, the marginal product of labor in an individual firm that employs the same amount of labor as all other firms. Given the consumption outcome and wage rate when $N = 1$, we can ask if the stand-in household would indeed choose the probability of working equal to one that would be required in order for this allocation to constitute an equilibrium. According to the second inequality in (29.6.3), the answer is no because the stand-in household would then value a marginal increase in leisure more than the loss of wage income. Thus, we can conclude that parameter restrictions (29.6.3) guarantee an interior solution with respect to the probability of working when $A = \bar{A}$.

In contrast, when the preference shock is $A = 0$, the stand-in household will inelastically supply one unit of labor since there is no disutility of working. The economy will then be operating at full employment with no idle firms. Hence, different realizations of the preference shock $A \in \{0, \bar{A}\}$ will trigger changes in unemployment and potentially changes in capacity utilization, where the latter depends on the size of the given measure of firms. Everything else being equal, a higher $Z$ makes it more likely that the preference shock $\bar{A}$ entails idle firms in an equilibrium. The households and firms that are designated to be unemployed and idle, respectively, are determined by the outcome of lotteries among households and lotteries among firms. Prescott's assertion that the aggregation theory for households is the analogue of the aggregation theory for firms seems to be accurate. So what is the difference between these two aggregation theories?

An important distinction between firms and households is that firms have no independent preferences. They serve only as vehicles for generating rental payments for employed factors and profits for their owners. When a firm becomes inactive, the “firm” itself does not care whether it continues or ceases to exist. Our example of a nonconvex production technology that generates time-varying capacity utilization illustrates this point very well. The firms that do not find any workers stay idle; that is just as well for those idle firms because the firms in operation earn zero rents. In short, whether individual firms operate or remain idle is the end of the story in the aggregation theory behind the aggregate production function in (29.6.2). But in the aggregation theory behind the stand-in household's utility function in (29.5.2), it is really just the beginning. Individual households do have preferences and care about alternative states of the world. So the aggregation theory behind the stand-in household has an additional aspect that is not present in the theory that aggregates over firms, namely, it says how consumption and leisure are smoothed across households with the help of an extensive set of contingent claim markets. This market arrangement and randomization device stands at the center of the employment lottery model. To us, it seems that they make the aggregation theory behind the stand-in household fundamentally different than the well-known aggregation theory for the firm side.
