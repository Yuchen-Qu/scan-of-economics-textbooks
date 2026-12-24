---
title: "Chapter 29 Equilibrium Search, Matching, and Lotteries"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1246–1259"
printed_pages: "1207–1220"
transcribed: "2026-12-24"
---

### 29.1. Introduction

This chapter presents various equilibrium models of the labor market. We describe (1) Lucas and Prescott's version of search in an island model; (2) some matching models in the style of Mortensen, Pissarides, and Diamond; and (3) a model of employment lotteries as formulated by Rogerson and Hansen.

Chapter 6 studied the optimization problem of a single unemployed worker who searches for a job by drawing from an exogenous wage offer distribution. We now turn to a model with a continuum of workers who interact across a large number of spatially separated labor markets. Phelps (1970, introductory chapter) recommended such an “island economy” as a good model of labor market frictions. We present an analysis in the spirit of Lucas and Prescott's (1974) version of such an economy. Workers on an island can choose to work at the market-clearing wage in their own labor market or seek their fortune by moving to another island and its labor market. In an equilibrium, agents tend to move to islands that experience good productivity shocks, while an island with bad productivity may see some of its labor force depart. Frictional unemployment arises because moves between labor markets take time.

A distinct approach to modeling unemployment is the matching framework described by Diamond (1982), Mortensen (1982), and Pissarides (1990). This framework postulates a matching function that maps measures of unemployment and vacancies into a measure of matches. A match pairs a worker and a firm, who then have to bargain about how to share the “match surplus,” that is, the value that will be lost if the two parties cannot agree and break the match. In contrast to the island model with price-taking behavior and no externalities, the decentralized outcome in the matching framework is in general not efficient. Unless parameter values satisfy a knife-edge restriction, there will be either too many or too few vacancies posted in an equilibrium. The efficiency problem is further exacerbated if it is assumed that heterogeneous jobs must be created via a single matching function. This assumption creates a tension between getting an efficient mix of jobs and an efficient total supply of jobs.

As a comparison point for models with search and matching frictions, we also study a frictionless aggregate labor market but assume that labor is indivisible. For example, agents are constrained to work either full time or not at all. This kind of assumption has been used in the real business cycle literature to generate unemployment. If markets for contingent claims exist, Hansen (1985) and Rogerson (1988) show that employment lotteries can be welfare enhancing and that they imply that only a fraction of agents will be employed in an equilibrium. Using this model and the other two frameworks that we have mentioned, we analyze how layoff taxes affect an economy's employment level. The different models yield very different conclusions, shedding further light on the economic forces at work in the various frameworks.

To illustrate another application of search and matching, we study Kiyotaki and Wright's (1993) search model of money. Agents who differ with respect to their taste for different goods meet pairwise and at random. In this model, fiat money can potentially ameliorate the problem of “double coincidence of wants.”

### 29.2. An island model

The model here is a simplified version of Lucas and Prescott's (1974) “island economy.” There is a continuum of agents populating a large number of spatially separated labor markets. Each island is endowed with an aggregate production function $\theta f(n)$, where $n$ is the island's employment level and $\theta > 0$ is an idiosyncratic productivity shock. The production function satisfies

$$f' > 0, \quad f'' < 0, \quad \text{and} \quad \lim_{n \to 0} f'(n) = \infty. \tag{29.2.1}$$

The productivity shock takes on $m$ possible values, $\theta_1 < \theta_2 < \cdots < \theta_m$, and the shock is governed by strictly positive transition probabilities, $\pi(\theta, \theta') > 0$. That is, an island with a current productivity shock of $\theta$ faces a probability $\pi(\theta, \theta')$ that its next period's shock is $\theta'$. The productivity shock is persistent in the sense that the cumulative distribution function, $\operatorname{Prob}(\theta' \le \theta_k | \theta) = \sum_{i=1}^k \pi(\theta, \theta_i)$, is a decreasing function of $\theta$.

At the beginning of a period, agents are distributed in some way over the islands. After observing the productivity shock, the agents decide whether or not to move to another island. A mover forgoes his labor earnings in the period of the move, whereas he can choose the destination with complete information about current conditions on all islands. An agent's decision to work or to move is taken so as to maximize the expected present value of his earnings stream. Wages are determined competitively, so that each island's labor market clears with a wage rate equal to the marginal product of labor. We will study stationary equilibria.

#### 29.2.1. A single market (island)

The state of a single market is given by its productivity level $\theta$ and its beginning-of-period labor force $x$. In an equilibrium, there will be functions mapping this state into an employment level, $n(\theta, x)$, and a wage rate, $w(\theta, x)$. These functions must satisfy the market-clearing condition

$$w(\theta, x) = \theta f'[n(\theta, x)]$$

and the labor supply constraint

$$n(\theta, x) \le x.$$

Let $v(\theta, x)$ be the value of the optimization problem for an agent finding himself in market $(\theta, x)$ at the beginning of a period. Let $v_u$ be the expected value obtained next period by an agent leaving the market, a value to be determined by conditions in the aggregate economy. The value now associated with leaving the market is then $\beta v_u$. The Bellman equation can then be written as

$$v(\theta, x) = \max \left\{ \beta v_u,\; w(\theta, x) + \beta E[v(\theta', x') | \theta, x] \right\}, \tag{29.2.2}$$

where the conditional expectation refers to the evolution of $\theta'$ and $x'$ if the agent remains in the same market.

The value function $v(\theta, x)$ is equal to $\beta v_u$ whenever there are any agents leaving the market. It is instructive to examine the opposite situation when no one leaves the market. This means that the current employment level is $n(\theta, x) = x$ and the wage rate becomes $w(\theta, x) = \theta f'(x)$. Concerning the continuation value for next period, $\beta E[v(\theta', x') | \theta, x]$, there are two possibilities:

*Case i:* All agents remain, and some additional agents arrive next period. The arrival of new agents corresponds to a continuation value of $\beta v_u$ in the market. Any value less than $\beta v_u$ would not attract any new agents, and a value higher than $\beta v_u$ would be driven down by a larger inflow of new agents. It follows that the current value function in equation (29.2.2) can under these circumstances be written as

$$v(\theta, x) = \theta f'(x) + \beta v_u.$$

*Case ii:* All agents remain, and no additional agents arrive next period. In this case $x' = x$, and the lack of new arrivals implies that the market's continuation value is less than or equal to $\beta v_u$. The current value function becomes

$$v(\theta, x) = \theta f'(x) + \beta E[v(\theta', x) | \theta] \le \theta f'(x) + \beta v_u.$$

After putting both of these cases together, we can rewrite the value function in equation (29.2.2) as follows:

$$v(\theta, x) = \max \left\{ \beta v_u,\; \theta f'(x) + \min \left\{ \beta v_u,\; \beta E[v(\theta', x) | \theta] \right\} \right\}. \tag{29.2.3}$$

Given a value for $v_u$, this functional equation has a unique solution $v(\theta, x)$ that is nondecreasing in $\theta$ and nonincreasing in $x$.

On the basis of agents' optimization behavior, we can study the evolution of the island's labor force. There are three possible cases:

*Case 1:* Some agents leave the market. An implication is that no additional workers will arrive next period, when the beginning-of-period labor force will be equal to the current employment level, $x' = n$. The current employment level, equal to $x'$, can then be computed from the condition that agents remaining in the market receive the same utility as the movers, given by $\beta v_u$,

$$\theta f'(x') + \beta E[v(\theta', x') | \theta] = \beta v_u. \tag{29.2.4}$$

This equation implicitly defines $x^+(\theta)$ such that $x' = x^+(\theta)$ if $x \ge x^+(\theta)$.

*Case 2:* All agents remain in the market, and some additional workers arrive next period. The arriving workers must expect to attain the value $v_u$, as discussed in case *i*. That is, next period's labor force $x'$ must be such that

$$E[v(\theta', x') | \theta] = v_u. \tag{29.2.5}$$

This equation implicitly defines $x^-(\theta)$ such that $x' = x^-(\theta)$ if $x \le x^-(\theta)$. It can be seen that $x^-(\theta) < x^+(\theta)$.

*Case 3:* All agents remain in the market, and no additional workers arrive next period. This situation was discussed in case *ii*. It follows here that $x' = x$ if $x^-(\theta) < x < x^+(\theta)$.

#### 29.2.2. The aggregate economy

The previous section assumed an exogenous value to search, $v_u$. This assumption will be maintained in the first part of this section on the aggregate economy. The approach amounts to assuming a perfectly elastic outside labor supply with reservation utility $v_u$. We end the section by showing how to endogenize the value to search in the face of a given inelastic aggregate labor supply.

Define a set $X$ of possible labor forces in a market as follows:

$$X \equiv \begin{cases} \left\{ x \in \{ x^-(\theta_i), x^+(\theta_i) \}_{i=1}^m : x^+(\theta_1) \le x \le x^-(\theta_m) \right\}, & \text{if } x^+(\theta_1) \le x^-(\theta_m); \\ \left\{ x \in [x^-(\theta_m), x^+(\theta_1)] \right\}, & \text{otherwise}. \end{cases}$$

The set $X$ is the ergodic set of labor forces in a stationary equilibrium. This can be seen by considering a single market with an initial labor force $x$. Suppose that $x > x^+(\theta_1)$; the market will then eventually experience the least advantageous productivity shock with a next period's labor force of $x^+(\theta_1)$. Thereafter, the island can at most attract a labor force $x^-(\theta_m)$ associated with the most advantageous productivity shock. Analogously, if the market's initial labor force is $x < x^-(\theta_m)$, it will eventually have a labor force of $x^-(\theta_m)$ after experiencing the most advantageous productivity shock. Its labor force will thereafter never fall below $x^+(\theta_1)$, which is the next period's labor force of a market experiencing the least advantageous shock (given a current labor force greater than or equal to $x^+(\theta_1)$). Finally, in the case that $x^+(\theta_1) > x^-(\theta_m)$, any initial distribution of workers such that each island's labor force belongs to the closed interval $[x^-(\theta_m), x^+(\theta_1)]$ can constitute a stationary equilibrium. This would be a parameterization of the model where agents do not find it worthwhile to relocate in response to productivity shocks.

In a stationary equilibrium, a market's transition probabilities among states $(\theta, x)$ are given by

$$\Gamma(\theta', x' | \theta, x) = \pi(\theta, \theta') \cdot I \left( \begin{array}{l} [x' = x^+(\theta) \text{ and } x \ge x^+(\theta)] \text{ or} \\ [x' = x^-(\theta) \text{ and } x \le x^-(\theta)] \text{ or} \\ [x' = x \text{ and } x^-(\theta) < x < x^+(\theta)] \end{array} \right),$$

for $x, x' \in X$ and all $\theta, \theta'$; where $I(\cdot)$ is the indicator function that takes on the value 1 if any of its arguments are true and 0 otherwise. These transition probabilities define an operator $P$ on distribution functions $\Psi_t(\theta, x; v_u)$ as follows: Suppose that at a point in time, the distribution of productivity shocks and labor forces across markets is given by $\Psi_t(\theta, x; v_u)$, then the next period's distribution is

$$\Psi_{t+1}(\theta', x'; v_u) = P\Psi_t(\theta', x'; v_u) = \sum_{x \in X} \sum_{\theta} \Gamma(\theta', x' | \theta, x) \Psi_t(\theta, x; v_u).$$

Except for the case when the stationary equilibrium involves no reallocation of labor, the described process has a unique stationary distribution, $\Psi(\theta, x; v_u)$.

Using the stationary distribution $\Psi(\theta, x; v_u)$, we can compute the economy's average labor force per market,

$$\bar{x}(v_u) = \sum_{x \in X} \sum_{\theta} x \, \Psi(\theta, x; v_u),$$

where the argument $v_u$ makes explicit that the construction of a stationary equilibrium rests on the maintained assumption that the value to search is exogenously given by $v_u$. The economy's equilibrium labor force $\bar{x}$ varies negatively with $v_u$. In a stationary equilibrium with labor movements, a higher value to search is only consistent with higher wage rates, which in turn require higher marginal products of labor, that is, a smaller labor force on the islands.

From an economy-wide viewpoint, it is the size of the labor force that is fixed, let's say $\hat{x}$, and the value to search that adjusts to clear the markets. To find a stationary equilibrium for a particular $\hat{x}$, we trace out the schedule $\bar{x}(v_u)$ for different values of $v_u$. The equilibrium pair $(\hat{x}, v_u)$ can then be read off at the intersection $\bar{x}(v_u) = \hat{x}$, as illustrated in Figure 29.2.1.

![Figure 29.2.1](../images/chapter29/fig29-2-1-average-labor-force-vs-search-value.png)

*Figure 29.2.1: The curve maps an economy's average labor force per market, $\bar{x}$, into the stationary equilibrium value to search, $v_u$.*

### 29.3. A matching model

Another model of unemployment is the matching framework, as described by Diamond (1982), Mortensen (1982), and Pissarides (1990). The basic model is as follows: Let there be a continuum of identical workers with measure normalized to 1. The workers are infinitely lived and risk neutral. The objective of each worker is to maximize the expected discounted value of leisure and labor income. The leisure enjoyed by an unemployed worker is denoted $z$, while the current utility of an employed worker is given by the wage rate $w$. The workers' discount factor is $\beta = (1 + r)^{-1}$.

The production technology is constant returns to scale, with labor as the only input. Each employed worker produces $y$ units of output. Without loss of generality, suppose each firm employs at most one worker. A firm entering the economy incurs a vacancy cost $c$ in each period when looking for a worker, and in a subsequent match the firm's per-period earnings are $y - w$. All matches are exogenously destroyed with per-period probability $s$. Free entry implies that the expected discounted stream of a new firm's vacancy costs and earnings is equal to zero. The firms have the same discount factor as the workers (who would be the owners in a closed economy).

The measure of successful matches in a period is given by a matching function $M(u, v)$, where $u$ and $v$ are the aggregate measures of unemployed workers and vacancies. The matching function is increasing in both its arguments, concave, and homogeneous of degree 1. By the homogeneity assumption, we can write the probability of filling a vacancy as $q(v/u) \equiv M(u, v)/v$. The ratio between vacancies and unemployed workers, $\theta \equiv v/u$, is commonly labelled the *tightness* of the labor market. The probability that an unemployed worker will be matched in a period is $\theta q(\theta)$. We will assume that the matching function has the Cobb-Douglas form, which implies constant elasticities,

$$M(u, v) = A u^\alpha v^{1-\alpha}, \qquad \frac{\partial M(u, v)}{\partial u} \frac{u}{M(u, v)} = -q'(\theta) \frac{\theta}{q(\theta)} = \alpha, \tag{29.3.1}$$

where $A > 0$, $\alpha \in (0, 1)$, and the last equality will be used repeatedly in our derivations that follow.

Finally, the wage rate is assumed to be determined in a Nash bargain between a matched firm and worker. Let $\phi \in [0, 1)$ denote the worker's bargaining strength, or his weight in the Nash product, as described in the next subsection.

#### 29.3.1. A steady state

In a steady state, the measure of laid-off workers in a period, $s(1 - u)$, must be equal to the measure of unemployed workers gaining employment, $\theta q(\theta) u$. The steady-state unemployment rate can therefore be written as

$$u = \frac{s}{s + \theta q(\theta)}. \tag{29.3.2}$$

To determine the equilibrium value of $\theta$, we now turn to the situations faced by firms and workers, and we impose the no-profit condition for vacancies and the Nash bargaining outcome on firms' and workers' payoffs.

A firm's value of a filled job $J$ and a vacancy $V$ are given by

$$J = y - w + \beta [sV + (1 - s)J], \tag{29.3.3}$$

$$V = -c + \beta \{ q(\theta) J + [1 - q(\theta)] V \}. \tag{29.3.4}$$

That is, a filled job turns into a vacancy with probability $s$, and a vacancy turns into a filled job with probability $q(\theta)$. After invoking the condition that vacancies earn zero profits, $V = 0$, equation (29.3.4) becomes

$$J = \frac{c}{\beta q(\theta)}, \tag{29.3.5}$$

which we substitute into equation (29.3.3) to arrive at

$$w = y - \frac{r + s}{q(\theta)} c. \tag{29.3.6}$$

The wage rate in equation (29.3.6) ensures that firms with vacancies break even in an expected present-value sense. In other words, a firm's match surplus must be equal to $J$ in equation (29.3.5) in order for the firm to recoup its average discounted costs of filling a vacancy.

The worker's share of the match surplus is the difference between the value of an employed worker $E$ and the value of an unemployed worker $U$,

$$E = w + \beta [sU + (1 - s)E], \tag{29.3.7}$$

$$U = z + \beta \{ \theta q(\theta) E + [1 - \theta q(\theta)] U \}, \tag{29.3.8}$$

where an employed worker becomes unemployed with probability $s$ and an unemployed worker finds a job with probability $\theta q(\theta)$. The worker's share of the match surplus, $E - U$, has to be related to the firm's share of the match surplus, $J$, in a particular way to be consistent with Nash bargaining. Let the total match surplus be denoted $S = (E - U) + J$, which is shared according to the Nash product

$$\max_{(E-U), J} (E - U)^\phi J^{1-\phi} \tag{29.3.9}$$

subject to $S = E - U + J$,

with solution

$$E - U = \phi S \quad \text{and} \quad J = (1 - \phi) S. \tag{29.3.10}$$

After solving equations (29.3.3) and (29.3.7) for $J$ and $E$, respectively, and substituting them into equations (29.3.10), we get

$$w = \frac{r}{1+r} U + \phi \left( y - \frac{r}{1+r} U \right). \tag{29.3.11}$$

The expression is quite intuitive when seeing $r(1 + r)^{-1} U$ as the annuity value of being unemployed. The wage rate is just equal to this outside option plus the worker's share $\phi$ of the one-period match surplus. The annuity value of being unemployed can be obtained by solving equation (29.3.8) for $E - U$ and substituting this expression and equation (29.3.5) into equations (29.3.10),

$$\frac{r}{1+r} U = z + \frac{\phi \theta c}{1 - \phi}. \tag{29.3.12}$$

Substituting equation (29.3.12) into equation (29.3.11), we obtain still another expression for the wage rate,

$$w = z + \phi(y - z + \theta c). \tag{29.3.13}$$

That is, the Nash bargaining results in the worker receiving compensation for lost leisure $z$ and a fraction $\phi$ of both the firm's output in excess of $z$ and the economy's average vacancy cost per unemployed worker.

The two expressions for the wage rate in equations (29.3.6) and (29.3.13) determine jointly the equilibrium value for $\theta$,

$$y - z = \frac{r + s + \phi \theta q(\theta)}{(1 - \phi) q(\theta)} c. \tag{29.3.14}$$

This implicit function for $\theta$ ensures that vacancies are associated with zero profits, and that firms' and workers' shares of the match surplus are the outcome of Nash bargaining.

#### 29.3.2. Welfare analysis

A planner would choose an allocation that maximizes the discounted value of output and leisure net of vacancy costs. The social optimization problem does not involve any uncertainty because the aggregate fractions of successful matches and destroyed matches are just equal to the probabilities of these events. The social planner's problem of choosing the measure of vacancies, $v_t$, and next period's employment level, $n_{t+1}$, can then be written as

$$\max_{\{v_t, n_{t+1}\}_t} \sum_{t=0}^{\infty} \beta^t [ y n_t + z(1 - n_t) - c v_t ], \tag{29.3.15}$$

subject to

$$n_{t+1} = (1 - s) n_t + q\left( \frac{v_t}{1 - n_t} \right) v_t, \tag{29.3.16}$$

given $n_0$.

The first-order conditions with respect to $v_t$ and $n_{t+1}$, respectively, are

$$-\beta^t c + \lambda_t [ q'(\theta_t) \theta_t + q(\theta_t) ] = 0, \tag{29.3.17}$$

$$-\lambda_t + \beta^{t+1}(y - z) + \lambda_{t+1} \left[ (1 - s) + q'(\theta_{t+1}) \theta_{t+1}^2 \right] = 0, \tag{29.3.18}$$

where $\lambda_t$ is the Lagrangian multiplier on equation (29.3.16). Let us solve for $\lambda_t$ from equation (29.3.17), and substitute into equation (29.3.18) evaluated at a stationary solution

$$y - z = \frac{r + s + \alpha \theta q(\theta)}{(1 - \alpha) q(\theta)} c. \tag{29.3.19}$$

A comparison of this social optimum to the private outcome in equation (29.3.14) shows that the decentralized equilibrium is only efficient if $\phi = \alpha$. If the workers' bargaining strength $\phi$ exceeds (falls below) $\alpha$, the equilibrium job supply is too low (high). Recall that $\alpha$ is both the elasticity of the matching function with respect to the measure of unemployment, and the negative of the elasticity of the probability of filling a vacancy with respect to $\theta_t$. In its latter meaning, a high $\alpha$ means that an additional vacancy has a large negative impact on all firms' probability of filling a vacancy; the social planner would therefore like to curtail the number of vacancies by granting workers a relatively high bargaining power. Hosios (1990) shows how the efficiency condition $\phi = \alpha$ is a general one for the matching framework.

It is instructive to note that the social optimum is equivalent to choosing the worker's bargaining power $\phi$ such that the value of being unemployed is maximized in a decentralized equilibrium. To see this point, differentiate the value of being unemployed (29.3.12) to find the slope of the indifference in the space of $\phi$ and $\theta$,

$$\frac{\partial \theta}{\partial \phi} = -\frac{\theta}{\phi(1 - \phi)},$$

and use the implicit function rule to find the corresponding slope of the equilibrium relationship (29.3.14),

$$\frac{\partial \theta}{\partial \phi} = -\frac{y - z + \theta c}{[ \phi - (r + s) q'(\theta) q(\theta)^{-2} ] c}.$$

We set the two slopes equal to each other because a maximum would be attained at a tangency point between the highest attainable indifference curve and equation (29.3.14) (both curves are negatively sloped and convex to the origin):

$$y - z = \frac{(r + s) \frac{\alpha}{\phi} + \phi \theta q(\theta)}{(1 - \phi) q(\theta)} c. \tag{29.3.20}$$

When we also require that the point of tangency satisfy the equilibrium condition (29.3.14), it can be seen that $\phi = \alpha$ maximizes the value of being unemployed in a decentralized equilibrium. The solution is the same as the social optimum because the social planner and an unemployed worker both prefer an optimal rate of investment in vacancies, one that takes matching externalities into account.

#### 29.3.3. Size of the match surplus

The size of the match surplus depends naturally on the output $y$ produced by the worker, which is lost if the match breaks up and the firm is left to look for another worker. In principle, this loss includes any returns to production factors used by the worker that cannot be adjusted immediately. It might then seem puzzling that a common assumption in the matching literature is to exclude payments to physical capital when determining the size of the match surplus (see, e.g., Pissarides, 1990). Unless capital can be moved without friction in the economy, this exclusion of payments to physical capital must rest on some implicit assumption of outside financing from a third party that is removed from the wage bargain between the firm and the worker. For example, suppose the firm's capital is financed by a financial intermediary that demands specific rental payments in order not to ask for the firm's bankruptcy. As long as the financial intermediary can credibly distance itself from the firm's and worker's bargaining, it would be rational for the two latter parties to subtract the rental payments from the firm's gross earnings and bargain over the remainder.

In our basic matching model, there is no physical capital, but there is investment in vacancies. Let us consider the possibility that a financial intermediary provides a single firm funding for this investment. The simplest contract would be that the intermediary hand over funds $c$ to a firm with a vacancy in exchange for a promise that the firm pay $\epsilon$ in every future period of operation. If the firm cannot find a worker in the next period, it fails and the intermediary writes off the loan, and otherwise the intermediary receives the stipulated interest payment $\epsilon$ so long as a successful match stays in business. This agreement with a single firm will have a negligible effect on the economy-wide values of market tightness $\theta$ and the value of being unemployed $U$. Let us examine the consequences for the particular firm involved and the worker it meets.

Under the conjecture that a match will be acceptable to both the firm and the worker, we can compute the interest payment $\epsilon$ needed for the financial intermediary to break even in an expected present-value sense,

$$c = q(\theta) \beta \sum_{t=0}^{\infty} \beta^t (1 - s)^t \epsilon \quad \Longrightarrow \quad \epsilon = \frac{r + s}{q(\theta)} c. \tag{29.3.21}$$

A successful match will then generate earnings net of the interest payment equal to $\tilde{y} = y - \epsilon$. To determine how the match surplus is split between the firm and the worker, we replace $y$, $w$, $J$, and $E$ in equations (29.3.3) and (29.3.7), and (29.3.9) by $\tilde{y}$, $\tilde{w}$, $\tilde{J}$, and $\tilde{E}$. That is, $\tilde{J}$ and $\tilde{E}$ are the values to the firm and the worker, respectively, for this particular filled job. We treat $\theta$, $V$, and $U$ as constants, since they are determined in the rest of the economy. The Nash bargaining can then be seen to yield

$$\tilde{w} = \frac{r}{1+r} U + \phi \left( \tilde{y} - \frac{r}{1+r} U \right) = \frac{r}{1+r} U + \frac{\phi^2 (r + s)}{(1 - \phi) q(\theta)} c,$$

where the first equality corresponds to the previous equation (29.3.11). The second equality is obtained after invoking $\tilde{y} = y - \epsilon$ and equations (29.3.12), (29.3.14), and (29.3.21), and the resulting expression confirms the conjecture that the match is acceptable to the worker who receives a wage in excess of the annuity value of being unemployed. The firm will, of course, be satisfied with any positive $\tilde{y} - \tilde{w}$ because it has not incurred any costs whatsoever in order to form the match,

$$\tilde{y} - \tilde{w} = \frac{\phi (r + s)}{q(\theta)} c > 0,$$

where we once again have used $\tilde{y} = y - \epsilon$, equations (29.3.12), (29.3.14), and (29.3.21), and the preceding expression for $\tilde{w}$. Note that $\tilde{y} - \tilde{w} = \phi \epsilon$ with the following interpretation: If the interest payment on the firm's investment, $\epsilon$, was not subtracted from the firm's earnings prior to the Nash bargain, the worker would receive an increase in the wage equal to his share $\phi$ of the additional “match surplus.” The present financial arrangement saves the firm this extra wage payment, and the saving becomes the firm's profit. Thus, a single firm with the proposed contract would have a strictly positive present value when entering the economy of the previous subsection. If there were unlimited entry of new firms having access to intermediaries offering such a contract, those profits would be competed away. We ask the reader to characterize equilibrium outcomes under free entry.
