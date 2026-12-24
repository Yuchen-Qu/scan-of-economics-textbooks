---
title: "Chapter 30 Matching Models Mechanics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1330–1341"
printed_pages: "1291–1302"
transcribed: "2026-12-24"
---

### 30.4. Overlapping generations in one matching function

To emphasize the important role of congestion externalities, it is useful to study a matching model in which workers are heterogeneous along one or more dimensions, for example, age. Chéron, Hairault, and Langot (2013) and Menzio, Telyukova, and Visschers (2016) study overlapping generations models under alternative arrangements in which unemployed workers either enter a single matching function or are assigned to type-specific matching functions. In this section, we adopt a framework of Chéron, Hairault and Langot. They assume a single matching function and an exogenous retirement age $T+1$. Each period, a retiring generation is replaced by a new generation of the same size, normalized to unity. All newborn workers enter the labor market being unemployed.

At the beginning of each period, a new productivity is drawn from a differentiable cumulative distribution function $G(\epsilon)$ for each newly filled job and also for each ongoing job. The continuous random variable $\epsilon$ has the support $[\underline{\epsilon}, 1]$. After observing the job productivity, the firm decides whether to operate the job. If a job is not operated, the match between the firm and worker is broken, and the worker returns to the pool of unemployed. In an equilibrium, jobs with productivities below age-specific reservation productivities $R_i$ for workers of age $i$ are terminated. This setting gives rise to intergenerational labor market externalities like those in the heterogeneous jobs model of section 29.4.

We assume that the worst productivity realization $\underline{\epsilon}$ is so low that it triggers job separations for any age in the decentralized equilibrium as well as in the social planner solution. Hence, all reservation productivities are at interior solutions. If that requires a negative parameter value $\underline{\epsilon}$, it can be thought of as a ’labor hoarding cost’ for a (temporarily) non-productive job, which can only be avoided by breaking the match and not operating the job.

#### 30.4.1. A steady state

In a steady state, there is a list of time-invariant unemployment rates $\{u_i\}_{i=1}^{T}$, where the index $i$ denotes the age of workers. Since newborn workers enter as unemployed, $u_1 = 1$. Given equilibrium market tightness $\theta$ and reservation productivities $\{R_i\}_{i=2}^{T}$, unemployment rates across ages evolve as

$$u_i = u_{i-1}\left[1 - \theta q(\theta)\left(1 - G(R_i)\right)\right] + (1 - u_{i-1})G(R_i), \tag{30.4.1}$$

for $i = 2,\ldots,T$. Note that the unemployed of age $i-1$ can be matched to jobs in the subsequent period and hence the reservation productivity $R_i$ determines which of those jobs are operated. Total unemployment is $u = \sum_{i=1}^{T} u_i$, with an economy-wide unemployment rate of $u/T$.

For a job with productivity $\epsilon$ that is matched and acceptable to a worker of age $i$ (i.e., $\epsilon \geq R_i$), a firm’s value, $J_i(\epsilon)$, and an employed worker’s value, $E_i(\epsilon)$, are

$$J_i(\epsilon) = \epsilon - w_i(\epsilon) + \beta\left[\int_{R_{i+1}}^{1} J_{i+1}(\epsilon')dG(\epsilon') + G(R_{i+1})V\right] \tag{30.4.2}$$

$$V = -c + \beta q(\theta)\sum_{i=2}^{T}\left[\frac{u_{i-1}}{u}\left(\int_{R_i}^{1} J_i(\epsilon)dG(\epsilon) + G(R_i)V\right)\right] + \beta(1 - q(\theta))V \tag{30.4.3}$$

$$E_i(\epsilon) = w_i(\epsilon) + \beta\left[\int_{R_{i+1}}^{1} E_{i+1}(\epsilon')dG(\epsilon') + G(R_{i+1})U_{i+1}\right] \tag{30.4.4}$$

$$U_i = z + \beta\theta q(\theta)\left[\int_{R_{i+1}}^{1} E_{i+1}(\epsilon')dG(\epsilon') + G(R_{i+1})U_{i+1}\right] + \beta(1 - \theta q(\theta))U_{i+1}$$

$$= z + \beta U_{i+1} + \beta\theta q(\theta)\int_{R_{i+1}}^{1}\left[E_{i+1}(\epsilon') - U_{i+1}\right]dG(\epsilon'), \tag{30.4.5}$$

where the value $V$ of a vacancy reflects a firm’s probabilities of being matched with workers of different ages. A free entry condition requires that a vacancy earn zero expected profits, $V = 0$, and so equation (30.4.3) can be rewritten as

$$q(\theta) = \frac{c}{\beta\sum_{i=2}^{T}\frac{u_{i-1}}{u}\int_{R_i}^{1} J_i(\epsilon)dG(\epsilon)}. \tag{30.4.6}$$

The expression for the value of an unemployed worker of age $i$ in the second equality of equation (30.4.5) shows that a successful match earns the worker a surplus of employment over the value of remaining unemployed, $E_{i+1}(\epsilon') - U_{i+1}$.

For an acceptable firm-worker match with a worker of age $i$ and job productivity $\epsilon \geq R_i$, the match surplus is

$$S_i(\epsilon) = J_i(\epsilon) + E_i(\epsilon) - U_i \geq 0. \tag{30.4.7}$$

Nash bargaining implies that the surplus is divided between a worker and a firm according to

$$E_i(\epsilon) - U_i = \phi S_i(\epsilon) = \frac{\phi}{1 - \phi}J_i(\epsilon). \tag{30.4.8}$$

After substituting expressions (30.4.2), (30.4.4) and (30.4.5) in equation (30.4.7), the surplus of an acceptable match becomes

$$S_i(\epsilon) = \epsilon - z + \beta\int_{R_{i+1}}^{1}\left[J_{i+1}(\epsilon') + E_{i+1}(\epsilon')\right]dG(\epsilon') - \beta\left[1 - G(R_{i+1})\right]U_{i+1}$$

$$- \beta\theta q(\theta)\int_{R_{i+1}}^{1}\left[E_{i+1}(\epsilon') - U_{i+1}\right]dG(\epsilon')$$

$$= \epsilon - z + \beta\left[1 - \theta q(\theta)\phi\right]\int_{R_{i+1}}^{1} S_{i+1}(\epsilon')dG(\epsilon'), \tag{30.4.9}$$

where the last equality invokes (30.4.7) for match surpluses in period $t+1$, and associated Nash bargaining outcomes (30.4.8), $E_{i+1}(\epsilon') - U_{i+1} = \phi S_{i+1}(\epsilon')$.

We conclude that the surplus function satisfies

$$S_i(\epsilon) = \max\left\{\epsilon - z + \beta\left[1 - \theta q(\theta)\phi\right]\int_{\underline{\epsilon}}^{1} S_{i+1}(\epsilon')dG(\epsilon'),\, 0\right\}. \tag{30.4.10}$$

The value $R_i$ of the productivity $\epsilon$ at which the first argument behind the max operator is zero is

$$R_i = z - \beta\left[1 - \theta q(\theta)\phi\right]\int_{\underline{\epsilon}}^{1} S_{i+1}(\epsilon')dG(\epsilon'). \tag{30.4.11}$$

Since the surplus function is zero for a worker who has retired from the labor market, $S_{T+1}(\epsilon') = 0$, so we see from equation (30.4.11) that reservation productivity in the last period before retirement is $R_T = z$, i.e., acceptable jobs are those having productivities above the value of leisure for an unemployed worker. Furthermore, before the worker’s last period in the labor market, the reservation productivity is strictly less than $z$ because by staying in the match, a firm-worker pair is assured of a new productivity draw next period, and without having to incur any vacancy posting costs.[15]

#### 30.4.2. Reservation productivity is increasing in age

By substituting (30.4.11) in (30.4.10), the match surplus can be expressed as

$$S_i(\epsilon) = \max\left\{\epsilon - R_i,\, 0\right\}. \tag{30.4.12}$$

We will now confirm that the reservation productivity is strictly increasing in age, $R_i < R_{i+1}$ and hence the match surplus in (30.4.12) decreases in age, $S_i(\epsilon) \geq S_{i+1}(\epsilon)$. Use expression (30.4.12) and apply integration by parts to the integral over the future surplus in equation (30.4.11):

$$\int_{R_{i+1}}^{1} S_{i+1}(\epsilon')dG(\epsilon') = \int_{R_{i+1}}^{1} [\epsilon' - R_{i+1}]dG(\epsilon')$$

$$= [1 - R_{i+1}]G(1) - [R_{i+1} - R_{i+1}]G(R_{i+1}) - \int_{R_{i+1}}^{1} G(\epsilon')d\epsilon'$$

$$= 1 - R_{i+1} - \int_{R_{i+1}}^{1} G(\epsilon')d\epsilon' = \int_{R_{i+1}}^{1} [1 - G(\epsilon')]d\epsilon'. \tag{30.4.13}$$

Since $S_{i+1}(\epsilon') = 0$ for $\epsilon' < R_{i+1}$, we have appropriately integrated over the region at which values are not zero. Substituting expression (30.4.13) into equation (30.4.11) shows how reservation productivities are determined recursively

$$R_i = z - \beta\left[1 - \theta q(\theta)\phi\right]\int_{R_{i+1}}^{1} [1 - G(\epsilon')]d\epsilon' \tag{30.4.14a}$$

for $i = 2,\ldots,T - 1$, and

$$R_T = z. \tag{30.4.14b}$$

The momentum of the reduction in the reservation productivity when going from age $T$ to $T-1$ continues throughout the recursions, as the integral in (30.4.14a) is computed for a successively widened range when working backward; that is, the negative of the enlarged term with the integral on the right side of (30.4.14a) causes the reservation productivity for the next younger age on the left side of (30.4.14a) to become smaller, which in the subsequent recursion further widens the range of integration and hence further reduces the right side of (30.4.14a), and so on. Thus, the reservation productivity is strictly increasing in age.

The described feedback loop is an equilibrium outcome as follows. On the one hand, when the reservation productivity is increasing in age, the range of acceptable productivity draws shrinks over the life cycle, and hence the expected match surplus unambiguously falls with age. On the other hand, since the expected match surplus for older workers is lower, labor hoarding on their jobs becomes less valuable, and hence their reservation productivities are higher than those of younger workers. At the very end, for workers of the highest age $T$ in the labor market, who will be retired next period, labor hoarding cannot be rational so the reservation productivity becomes equal to the value of leisure.

#### 30.4.3. Wage rate is decreasing in age

The outcome that the reservation productivity increases with age means that employed older workers have a higher average productivity than younger ones. However, as measured by wage rates conditional on job productivity, we shall now show that older workers earn less than younger workers. Recall from wage equation (29.3.11) in the standard matching model that the equilibrium wage is a function of both a job’s productivity and a worker’s value of unemployment. The latter decreases with a worker’s age in our model.

After substituting expression (30.4.6) for $q(\theta)$ in equation (30.4.5) and utilizing Nash bargaining outcome (30.4.8), the value of an unemployed worker of age $i$ becomes

$$U_i = z + \beta U_{i+1} + \frac{\phi}{1 - \phi}\theta c\kappa_{i+1}, \tag{30.4.15}$$

where

$$\kappa_{i+1} \equiv \frac{\int_{R_{i+1}}^{1} S_{i+1}(\epsilon')dG(\epsilon')}{\sum_{j=2}^{T}\frac{u_{j-1}}{u}\int_{R_j}^{1} S_j(\epsilon)dG(\epsilon)}. \tag{30.4.16}$$

Since the surplus function is decreasing in age, it follows that $\kappa_i > \kappa_{i+1}$ is also decreasing in age. In addition, starting with the terminal value $U_{T+1} = 0$ and then working backwards, the value of unemployment in equation (30.4.15) can be shown to be decreasing in age.

To compute the equilibrium wage for a worker of age $i$, we start with the Nash bargaining outcome in expression (30.4.8)

$$E_i(\epsilon) - U_i = \phi\left[J_i(\epsilon) + E_i(\epsilon) - U_i\right] \tag{30.4.17}$$

and rearrange it to get

$$(1 - \phi)U_i = E_i(\epsilon) - \phi\left[J_i(\epsilon) + E_i(\epsilon)\right]$$

$$= w_i(\epsilon) - \phi\epsilon + (1 - \phi)\beta G(R_{i+1})U_{i+1}$$

$$+ \beta\int_{R_{i+1}}^{1}\left\{E_{i+1}(\epsilon') - \phi\left[J_{i+1}(\epsilon') + E_{i+1}(\epsilon')\right]\right\}dG(\epsilon')$$

$$= w_i(\epsilon) - \phi\epsilon + (1 - \phi)\beta G(R_{i+1})U_{i+1} + (1 - \phi)\beta[1 - G(R_{i+1})]U_{i+1}$$

$$+ \beta\int_{R_{i+1}}^{1}\left\{E_{i+1}(\epsilon') - U_{i+1} - \phi\left[J_{i+1}(\epsilon') + E_{i+1}(\epsilon') - U_{i+1}\right]\right\}dG(\epsilon')$$

$$= w_i(\epsilon) - \phi\epsilon + (1 - \phi)\beta U_{i+1},$$

where the second equality is obtained by eliminating $J_i(\epsilon)$ and $E_i(\epsilon)$ by using equations (30.4.2) and (30.4.4), and the third equality follows from adding and subtracting $(1 - \phi)\beta[1 - G(R_{i+1})]U_{i+1}$. The integral on the right side of the third equality is zero according to Nash bargaining outcome (30.4.17); after further simplification, we arrive at the last fourth equality. From the outermost left and right sides of the above succession of equalities the equilibrium wage of a worker of age $i$ satisfies

$$w_i(\epsilon) = \phi\epsilon + (1 - \phi)[U_i - \beta U_{i+1}].$$

After eliminating $U_i$ by using equation (30.4.15), we arrive at

$$w_i(\epsilon) = z + \phi\left[\epsilon - z + \theta c\kappa_{i+1}\right]. \tag{30.4.18}$$

Since $\kappa_{T+1} = 0$, it follows that the wage in the last period before retirement is $w_T = z + \phi(\epsilon - z)$, i.e., the worker receives the outside payoff to an unemployed worker, $z$, plus a worker’s Nash bargaining share of the surplus from a one-period match, $\phi(\epsilon - z)$. Wages before that last period ($i < T$) are higher by virtue of the higher outside value of younger workers as captured by the term $\phi\theta c\kappa_{i+1}$ in expression (30.4.18), which is decreasing in age.

#### 30.4.4. Welfare analysis

We study a planning problem with equal Pareto weights on subsequent generations and individual agents who do not discount the future, $\beta = 1$. An optimal allocation maximizes steady-state output net of vacancy costs plus the value of leisure enjoyed by the unemployed. Given an unemployment rate $u_{i-1}$ at the end of age $i-1$, the output of workers of age $i$ is the product of the fraction of age $i$ workers employed, $[u_{i-1}\theta q(\theta) + 1 - u_{i-1}][1 - G(R_i)]$, and their average productivity, $[1 - G(R_i)]^{-1}\int_{R_i}^{1} \epsilon dG(\epsilon)$. Omitting the constant $zu_1$ from the objective function, the planner’s optimization problem becomes

$$\max_{\theta,\{R_i,u_i\}_{i=2}^{T}} \sum_{i=2}^{T}\left\{[u_{i-1}\theta q(\theta) + 1 - u_{i-1}]\int_{R_i}^{1} \epsilon dG(\epsilon) + z u_i\right\} - c\theta\sum_{j=1}^{T}u_j$$

subject to

$$u_i = u_{i-1}\left\{1 - \theta q(\theta)[1 - G(R_i)]\right\} + (1 - u_{i-1})G(R_i)$$

for $i = 2,\ldots,T$, given $u_1 = 1$.

First-order necessary conditions at interior solutions are

$$\theta:\quad \sum_{i=2}^{T} u_{i-1}[q(\theta) + \theta q'(\theta)]\int_{R_i}^{1} \epsilon dG(\epsilon) - c\sum_{j=1}^{T}u_j$$

$$- \sum_{i=2}^{T}\lambda_i[q(\theta) + \theta q'(\theta)][1 - G(R_i)]u_{i-1} = 0$$

$$R_i:\quad [u_{i-1}\theta q(\theta) + 1 - u_{i-1}](-R_i g(R_i))$$

$$+ \lambda_i\left[u_{i-1}\theta q(\theta)g(R_i) + (1 - u_{i-1})g(R_i)\right] = 0$$

$$u_i:\quad z - c\theta - \lambda_i + [\theta q(\theta) - 1]\int_{R_{i+1}}^{1} \epsilon dG(\epsilon)$$

$$+ \lambda_{i+1}\left\{1 - \theta q(\theta)[1 - G(R_{i+1})] - G(R_{i+1})\right\} = 0,$$

where the last two terms on the left side of the last equation should be understood to be zero for the last period before retirement, $u_T$, i.e., the first-order condition becomes $z - c\theta - \lambda_T = 0$. After rearranging and simplifying, let us rewrite the first-order conditions as

$$\theta:\quad cu = q(\theta)[1 - \alpha]\sum_{i=2}^{T}u_{i-1}\left\{\int_{R_i}^{1} \epsilon dG(\epsilon) - \lambda_i[1 - G(R_i)]\right\} \tag{30.4.19}$$

$$R_i:\quad \lambda_i = R_i \tag{30.4.20}$$

$$u_i:\quad \lambda_i = z - c\theta - [1 - \theta q(\theta)]$$

$$\cdot\left\{\int_{R_{i+1}}^{1} \epsilon dG(\epsilon) - \lambda_{i+1}[1 - G(R_{i+1})]\right\}, \tag{30.4.21}$$

where $u$ is total unemployment, $u = \sum_{j=1}^{T}u_j$, and $\alpha$ is the elasticity of matching with respect to unemployment, $\alpha = -q'(\theta)\theta/q(\theta)$, as described in equation (29.3.1). By substituting (30.4.20) into (30.4.19) and (30.4.21), and by applying integration by parts,[16] the following equations characterize the optimum of the Pareto problem:

$$q(\theta) = \frac{c}{[1 - \alpha]\sum_{i=2}^{T}\frac{u_{i-1}}{u}\int_{R_i}^{1} [1 - G(\epsilon)]d\epsilon} \tag{30.4.22}$$

$$R_i = z - c\theta - [1 - \theta q(\theta)]\int_{R_{i+1}}^{1} [1 - G(\epsilon)]d\epsilon \tag{30.4.23a}$$

for $i = 2,\ldots,T - 1$, and

$$R_T = z - c\theta. \tag{30.4.23b}$$

Given a market tightness $\theta$, it follows immediately from equations (30.4.23) that the socially optimal reservation productivity is increasing in age, just as it is in the decentralized or market economy analyzed above. However, note that the reservation productivity (30.4.23b) in the last period before retirement is lower than the corresponding reservation productivity (30.4.14b) in the market economy, which seems to suggest that an optimal labor market policy calls for employment subsidies for older workers that lower the reservation productivities attached to hiring them. We will confirm this conjecture and also show that employment of younger workers should be taxed.

To prepare to study an optimal labor market policy, it is useful to substitute expression (30.4.22) for $q(\theta)$ in equation (30.4.23a)

$$R_i + \int_{R_{i+1}}^{1} [1 - G(\epsilon)]d\epsilon = z - c\theta + \frac{\theta c}{1 - \alpha}\hat{\kappa}_{i+1}, \tag{30.4.24}$$

where

$$\hat{\kappa}_{i+1} \equiv \frac{\int_{R_{i+1}}^{1} [1 - G(\epsilon)]d\epsilon}{\sum_{j=2}^{T}\frac{u_{j-1}}{u}\int_{R_j}^{1} [1 - G(\epsilon)]d\epsilon} \tag{30.4.25}$$

for $i = 2,\ldots,T - 1$. Add and subtract $\theta c\hat{\kappa}_{i+1}$ to the right side of equation (30.4.24) to get

$$R_i + \int_{R_{i+1}}^{1} [1 - G(\epsilon)]d\epsilon = z - c\theta[1 - \hat{\kappa}_{i+1}] + \frac{\alpha}{1 - \alpha}\theta c\hat{\kappa}_{i+1}. \tag{30.4.26}$$

#### 30.4.5. The optimal policy

The optimal allocation can be supported by age-specific subsidies $\delta_i$ to employment (taxes if negative)[17] so long as workers’ bargaining strength $\phi$ satisfies the Hosios condition, $\phi = \alpha$. We will assume that the Hosios condition holds along with our assumption from the previous section that $\beta = 1$.

Introducing subsidies to employment alters equation (30.4.10) for the match surplus to

$$S_i(\epsilon) = \max\left\{\epsilon + \delta_i - z + \beta[1 - \theta q(\theta)\phi]\int_{\underline{\epsilon}}^{1} S_{i+1}(\epsilon')dG(\epsilon'),\, 0\right\}. \tag{30.4.27}$$

In addition, equation (30.4.2) for a firm’s value of a filled job is modified to become

$$J_i(\epsilon) = \epsilon + \delta_i - w_i(\epsilon) + \beta\int_{R_{i+1}}^{1} J_{i+1}(\epsilon')dG(\epsilon'). \tag{30.4.28}$$

Following the same steps used to derive wages in section 30.4.3, we arrive at

$$w_i(\epsilon) = z + \phi[\epsilon + \delta_i - z + \theta c\kappa_{i+1}]. \tag{30.4.29}$$

At the reservation productivity $R_i$, we know that $J_i(R_i) = 0$ so from equation (30.4.28), we have

$$0 = R_i + \delta_i - w_i(R_i) + \beta(1 - \phi)\int_{R_{i+1}}^{1} S_{i+1}(\epsilon')dG(\epsilon')$$

$$= R_i + \delta_i - w_i(R_i) + \beta(1 - \phi)\int_{R_{i+1}}^{1} [1 - G(\epsilon')]d\epsilon', \tag{30.4.30}$$

where the first equality invokes the Nash bargaining outcome (30.4.8), $J_{i+1}(\epsilon') = (1 - \phi)S_{i+1}(\epsilon')$, and the second equality uses expression (30.4.13). Similar invocations of relationships (30.4.8) and (30.4.13) in the no-profit condition (30.4.6) and in equation (30.4.16) for $\kappa_{i+1}$ establish that

$$q(\theta) = \frac{c}{\beta(1 - \phi)\sum_{i=2}^{T}\frac{u_{i-1}}{u}\int_{R_i}^{1} [1 - G(\epsilon)]d\epsilon} \tag{30.4.31}$$

$$\kappa_{i+1} = \hat{\kappa}_{i+1}, \tag{30.4.32}$$

respectively, where $\hat{\kappa}_{i+1}$ is given by equation (30.4.25).

After substituting expression (30.4.29) for $w_i(R_i)$ in equation (30.4.30), and using equation (30.4.32), we find that an equilibrium is characterized by

$$R_i + \beta\int_{R_{i+1}}^{1} [1 - G(\epsilon)]d\epsilon = z - \delta_i + \frac{\phi}{1 - \phi}\theta c\hat{\kappa}_{i+1}, \tag{30.4.33}$$

By comparing expressions (30.4.26) and (30.4.33), and recalling our assumptions that $\phi = \alpha$ and $\beta = 1$, it follows that an age-specific employment subsidy of $\delta_i = c\theta[1 - \hat{\kappa}_{i+1}]$ would attain the socially optimal reservation productivity whenever the market tightness is the same. By inspecting equations (30.4.22) and (30.4.31), we can also confirm (via a circular or fixed-point argument) that market tightness $\theta$ is indeed the same whenever the reservation productivites are the same.

Thus, we have shown that employment in the last period before retirement, should be subsidized by $\delta_T = c\theta$. Subsidies $\delta_i = c\theta[1 - \hat{\kappa}_{i+1}]$ to employment at earlier ages taper off with time to retirement, since $\hat{\kappa}_{i+1}$ is decreasing in age; at a sufficiently young age, the subsidy becomes negative and turns into a tax on employment of young workers (when $\hat{\kappa}_{i+1} > 1$). Note that, except for one caveat, $\hat{\kappa}_{i+1}$ as defined in (30.4.25) is the expected next-period surplus for an employed worker of age $i$ relative to a weighted average across employed workers of all ages, where the weights are age-specific unemployment, $u_i$, as a fraction of total unemployment, $u$. The caveat is that these weights sum to less than one because unemployment of the youngest generation, $u_1 = 1$, is included in $u$ while there are no employed workers in that generation. However, this caveat just serves to emphasize that there is a critical cutoff age $i$ at which $\hat{\kappa}_{j+1} > 1$ for all $j \leq i$, since the expected next-period surplus of such a young employed worker, which tends to be greater than an economy-wide weighted average, is compared to something less than a weighted average of expected next-period surpluses of all employed workers.

The justification for the subsidy $\delta_T = c\theta$ to employed workers in the last period before retirement is that if one of them joins the ranks of the unemployed, the economy incurs a vacancy cost per unemployed equal to $c\theta$ with no potential gain in terms of future matches. So long as this cost exceeds a worker’s value of leisure when unemployed net of the output in the present job, $c\theta \geq z - \epsilon$, it is socially optimal for the worker to remain employed; the subsidy accomplishes this by lowering the reservation productivity to $R_T = z - c\theta$. Similarly, employed workers further from retirement are also subsidized, but by less, in order to ameliorate congestion in the matching function. Interestingly, the argument is reversed for sufficiently young workers whose employment should instead be taxed, because otherwise they would fail to internalize the positive externality that they exert in the matching function.

> **[Note 15]**　When a worker has all the bargaining power, $\phi = 1$, we see from equation (30.4.11) that the reservation productivity at age $i < T$ would be less than $z$ if and only if the job finding rate of an unemployed worker is less than one, $\theta q(\theta) < 1$, which reflects the worker’s value of staying on the job in order to be assured of a new productivity draw next period. But of course, if $\phi = 1$, there would not exist an equilibrium with job creation since firms then could not recover their vacancy costs. The other extreme of a firm having all the bargaining power, $\phi = 0$, is consistent with job creation in an equilibrium. With such lopsided bargaining power, the equilibrium wage would be the value of leisure, $w_i(\epsilon) = z$ (see equation (30.4.18) below); and at reservation productivity $R_i$ in equation (30.4.11), the firm would be just indifferent to operating the job and incurring the loss $w_i(R_i) - R_i = z - R_i$ in return for the expected present value of the total match surplus next period, $\beta\int_0^1 S_{i+1}(\epsilon')dG(\epsilon')$.

> **[Note 16]**　Integration by parts yields
>
> $$\int_{R_i}^{1} \epsilon dG(\epsilon) = G(1) - R_i G(R_i) - \int_{R_i}^{1} G(\epsilon)d\epsilon = R_i[1 - G(R_i)] + \int_{R_i}^{1} [1 - G(\epsilon)]d\epsilon,$$
>
> where the last equality is obtained by adding and subtracting $R_i$.

> **[Note 17]**　We assume that any deficit or surplus from the proposed scheme of employment subsidies and taxes are offset with lump-sum transfers imposed on all agents.
