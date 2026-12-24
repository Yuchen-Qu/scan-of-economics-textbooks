---
title: "Chapter 27 Fiscal-Monetary Theories of Inflation"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1192–1202"
printed_pages: "1153–1163"
transcribed: "2026-12-24"
---

### 27.6. Time consistency of monetary policy

The optimality of the Friedman rule was derived in the previous section under the assumption that the government can commit to a plan for its future actions. The Ramsey plan is not time consistent and requires that the government have a technology to bind itself to it. In each period along the Ramsey plan, the government is tempted to levy an unannounced inflation tax in order to reduce future distortionary labor taxes. Rather than examine this time consistency problem due to distortionary taxation, we now turn to another time consistency problem arising from a situation where surprise inflation can reduce unemployment.

Kydland and Prescott (1977) and Barro and Gordon (1983a, 1983b) study the time consistency problem and credible monetary policies in reduced-form models with a trade-off between surprise inflation and unemployment. In their spirit, Ireland (1997) proposes a model with microeconomic foundations that gives rise to such a trade-off because monopolistically competitive firms set nominal goods prices before the government sets monetary policy.[17] The government is here tempted to create surprise inflation that erodes firms' markups and stimulates employment above a suboptimally low level. But any anticipated inflation has negative welfare effects that arise as a result of a postulated cash-in-advance constraint. More specifically, anticipated inflation reduces the real value of nominal labor income that can be spent or invested first in the next period, thereby distorting incentives to work.

The following setup modifies Ireland's model and assumes that each household has some market power with respect to its labor supply while a single good is produced by perfectly competitive firms.

> **[Note 17]**　Ireland's model takes most of its structure from those developed by Svensson (1986) and Rotemberg (1987). See Rotemberg and Woodford (1997) and King and Wolman (1999) for empirical implementations of related models.

#### 27.6.1. Model with monopolistically competitive wage setting

There is a continuum of households indexed on the unit interval, $i\in[0,1]$. At time $t$, household $i$ consumes $c_{it}$ of a single consumption good and supplies labor $n_{it}\ge 0$.[18] The preferences of the household are

$$\sum_{t=0}^{\infty}\beta^t\left(\frac{c_{it}^{\gamma}}{\gamma}-n_{it}\right), \tag{27.6.1}$$

where $\beta\in(0,1)$ and $\gamma\in(0,1)$. The parameter restriction on $\gamma$ ensures that the household's utility is well defined at zero consumption.

The technology for producing the single consumption good is

$$y_t=\left(\int_0^1 n_{it}^{\frac{1-\alpha}{1+\alpha}}\,di\right)^{\frac{1+\alpha}{1-\alpha}}, \tag{27.6.2}$$

where $y_t$ is per capita output and $\alpha\in(0,1)$. The technology has constant returns to scale in labor inputs, and if all types of labor are supplied in the same quantity $n_t$, we have $y_t=n_t$. The marginal product of labor of type $i$ is

$$\frac{\partial y_t}{\partial n_{it}}=\left(\int_0^1 n_{it}^{\frac{1-\alpha}{1+\alpha}}\,di\right)^{\frac{2\alpha}{1-\alpha}}n_{it}^{\frac{-2\alpha}{1+\alpha}}=\left(\frac{y_t}{n_{it}}\right)^{\frac{2\alpha}{1+\alpha}}\equiv\hat w(y_t,n_{it}). \tag{27.6.3}$$

The single good is produced by a large number of competitive firms that are willing to pay a real wage to labor of type $i$ equal to the marginal product in equation (27.6.3).

The definition of the function $\hat w(y_t,n_{it})$ with its two arguments $y_t$ and $n_{it}$ is motivated by the first of the following two assumptions on households' labor-supply behavior.[19]

1. When maximizing the rent of its labor supply, household $i$ perceives that it can affect the marginal product $\hat w(y_t,n_{it})$ through the second argument, while $y_t$ is taken as given.

> **[Note 18]**　For analytical simplicity, we assume that the households can supply any nonnegative amount of labor. When we imposed a finite time endowment in the first edition of this book, we had to confront the issue of labor rationing across firms along some equilibrium paths.

> **[Note 19]**　Analogous assumptions are made implicitly by Ireland (1997), who takes the aggregate price index as given in the monopolistically competitive firms' profit maximization problem, and disregards firms' profitability when computing the output effect of a monetary policy deviation.

2. The nominal wage for labor of type $i$ at time $t$ is chosen by household $i$ at the very beginning of period $t$. Given the nominal wage $w_{it}$, household $i$ is obliged to deliver any amount of labor $n_{it}$ that is demanded in the economy.

The government's only task is to increase or decrease the money supply by making lump-sum transfers $(x_t-1)M_t$ to the households, where $M_t$ is the per capita money supply at the beginning of period $t$ and $x_t$ is the gross growth rate of money in period $t$:

$$M_{t+1}=x_t M_t. \tag{27.6.4}$$

Following Ireland (1997), we assume that $x_t\in[\beta,\bar x]$. These bounds on money growth ensure the existence of a monetary equilibrium. The lower bound will be shown to yield a zero net nominal interest rate in a stationary equilibrium, whereas the upper bound $\bar x<\infty$ guarantees that households never abandon the use of money altogether.

During each period $t$, events unfold as follows for household $i$: The household starts period $t$ with money $m_{it}$ and real private bonds $b_{it}$, and the household sets the nominal wage $w_{it}$ for its type of labor. After the wage is determined, the government chooses a nominal transfer $(x_t-1)M_t$ to be handed over to the household. Thereafter, the household enters the asset market to settle maturing bonds $b_{it}$ and to pick a new portfolio composition with money and real bonds $b_{i,t+1}$. After the asset market has closed, the household splits into a shopper and a worker.[20] During period $t$, the shopper purchases $c_{it}$ units of the single good subject to the cash-in-advance constraint,

$$\frac{m_{it}}{p_t}+\frac{(x_t-1)M_t}{p_t}+b_{it}-\frac{b_{i,t+1}}{R_t}\ge c_{it}, \tag{27.6.5}$$

where $p_t$ and $R_t$ are the price level and the real interest rate, respectively. Given the household's predetermined nominal wage $w_{it}$, the worker supplies all the labor $n_{it}$ demanded by firms. At the end of period $t$ when the goods market has closed, the shopper and the worker reunite, and the household's money holdings $m_{i,t+1}$ now equal the worker's labor income $w_{it}n_{it}$ plus any unspent cash from the shopping round. Thus, the budget constraint of the household becomes[21]

$$\frac{m_{it}}{p_t}+\frac{(x_t-1)M_t}{p_t}+b_{it}+\frac{w_{it}}{p_t}n_{it}=c_{it}+\frac{b_{i,t+1}}{R_t}+\frac{m_{i,t+1}}{p_t}. \tag{27.6.6}$$

> **[Note 20]**　The interpretation that the household splits into a shopper and a worker follows Lucas's (1980b) cash-in-advance framework. It embodies the constraint on transactions recommended by Clower (1967).

> **[Note 21]**　The assumptions of constant returns to scale and perfect competition in the goods market imply that profits of firms are zero.

#### 27.6.2. Perfect foresight equilibrium

We first study household $i$'s optimization problem under perfect foresight. Given initial assets $(m_{i0},b_{i0})$ and sequences of prices $\{p_t\}_{t=0}^{\infty}$, real interest rates $\{R_t\}_{t=0}^{\infty}$, output levels $\{y_t\}_{t=0}^{\infty}$, and nominal transfers $\{(x_t-1)M_t\}_{t=0}^{\infty}$, the household maximizes expression (27.6.1) by choosing sequences of consumption $\{c_{it}\}_{t=0}^{\infty}$, labor supply $\{n_{it}\}_{t=0}^{\infty}$, money holdings $\{m_{i,t+1}\}_{t=0}^{\infty}$, real bond holdings $\{b_{i,t+1}\}_{t=0}^{\infty}$, and nominal wages $\{w_{it}\}_{t=0}^{\infty}$ that satisfy cash-in-advance constraints (27.6.5) and budget constraints (27.6.6), with the real wage equaling the marginal product of labor of type $i$ at each point in time, $w_{it}/p_t=\hat w(y_t,n_{it})$. The last constraint ensures that the household's choices of $n_{it}$ and $w_{it}$ are consistent with competitive firms' demand for labor of type $i$. Let us incorporate this constraint into budget constraint (27.6.6) by replacing the real wage $w_{it}/p_t$ by the marginal product $\hat w(y_t,n_{it})$. With $\beta^t\mu_{it}$ and $\beta^t\lambda_{it}$ as the Lagrange multipliers on the time $t$ cash-in-advance constraint and budget constraint, respectively, the first-order conditions at an interior solution are

$$c_{it}:\ c_{it}^{\gamma-1}-\mu_{it}-\lambda_{it}=0, \tag{27.6.7a}$$

$$n_{it}:\ -1+\lambda_{it}\left[\frac{\partial\hat w(y_t,n_{it})}{\partial n_{it}}n_{it}+\hat w(y_t,n_{it})\right]=0, \tag{27.6.7b}$$

$$m_{i,t+1}:\ -\lambda_{it}\frac{1}{p_t}+\beta(\lambda_{i,t+1}+\mu_{i,t+1})\frac{1}{p_{t+1}}=0, \tag{27.6.7c}$$

$$b_{i,t+1}:\ -(\lambda_{it}+\mu_{it})\frac{1}{R_t}+\beta(\lambda_{i,t+1}+\mu_{i,t+1})=0. \tag{27.6.7d}$$

The first-order condition (27.6.7b) for the rent-maximizing labor supply $n_{it}$ can be rearranged to read

$$\hat w(y_t,n_{it})=\frac{\lambda_{it}^{-1}}{1+\epsilon_{it}^{-1}}=\frac{1+\alpha}{1-\alpha}\lambda_{it}^{-1}, \tag{27.6.8}$$

where

$$\epsilon_{it}=\left[\frac{\partial\hat w(y_t,n_{it})}{\partial n_{it}}\frac{n_{it}}{\hat w(y_t,n_{it})}\right]^{-1}=-\frac{1+\alpha}{2\alpha}<0.$$

The Lagrange multiplier $\lambda_{it}$ is the shadow value of relaxing the budget constraint in period $t$ by one unit, measured in “utils” at time $t$. Since preferences (27.6.1) are linear in the disutility of labor, $\lambda_{it}^{-1}$ is the value of leisure in period $t$ in terms of the units of the budget constraint at time $t$. Equation (27.6.8) is then the familiar expression that the monopoly price $\hat w(y_t,n_{it})$ should be set as a markup above marginal cost $\lambda_{it}^{-1}$, and the markup is inversely related to the absolute value of the demand elasticity of labor type $i$, $|\epsilon_{it}|$.

First-order conditions (27.6.7c) and (27.6.7d) for asset decisions can be used to solve for rates of return,

$$\frac{p_t}{p_{t+1}}=\frac{\lambda_{it}}{\beta(\lambda_{i,t+1}+\mu_{i,t+1})}, \tag{27.6.9a}$$

$$R_t=\frac{\lambda_{it}+\mu_{it}}{\beta(\lambda_{i,t+1}+\mu_{i,t+1})}. \tag{27.6.9b}$$

Whenever the Lagrange multiplier $\mu_{it}$ on the cash-in-advance constraint is strictly positive, money has a lower rate of return than bonds, or, equivalently, the net nominal interest rate is strictly positive, as shown in equation (27.2.8).

Given initial conditions $m_{i0}=M_0$ and $b_{i0}=0$, we now turn to characterizing an equilibrium under the additional assumption that the cash-in-advance constraint (27.6.5) holds with equality, even when it does not bind. Since all households are perfectly symmetric, they will make identical consumption and labor decisions, $c_{it}=c_t$ and $n_{it}=n_t$, so by goods market clearing and the constant-returns-to-scale technology (27.6.2), we have

$$c_t=y_t=n_t, \tag{27.6.10a}$$

and from the expression for the marginal product of labor in equation (27.6.3),

$$\hat w(y_t,n_t)=1. \tag{27.6.10b}$$

Equilibrium asset holdings satisfy $m_{i,t+1}=M_{t+1}$ and $b_{i,t+1}=0$. The substitution of equilibrium quantities into the cash-in-advance constraint (27.6.5) at equality yields

$$\frac{M_{t+1}}{p_t}=c_t, \tag{27.6.10c}$$

where a version of the “quantity theory of money” determines the price level, $p_t=M_{t+1}/c_t$. We now substitute this expression and conditions (27.6.7a) and (27.6.8) into equation (27.6.9a):

$$\frac{M_{t+1}/c_t}{M_{t+2}/c_{t+1}}=\frac{\left[\frac{1-\alpha}{1+\alpha}\hat w(y_t,n_t)\right]^{-1}}{\beta c_{t+1}^{\gamma-1}},$$

which can be rearranged to read

$$c_t=\frac{1-\alpha}{1+\alpha}\frac{\beta}{x_{t+1}}c_{t+1}^{\gamma},$$

where we have used equations (27.6.4) and (27.6.10b). After taking the logarithm of this expression, we get

$$\log(c_t)=\log\left(\frac{1-\alpha}{1+\alpha}\beta\right)+\gamma\log(c_{t+1})-\log(x_{t+1}).$$

Since $0<\gamma<1$ and $x_{t+1}$ is bounded, this linear difference equation in $\log(c_t)$ can be solved forward to obtain

$$\log(c_t)=\frac{\log\left(\frac{1-\alpha}{1+\alpha}\beta\right)}{1-\gamma}-\sum_{j=0}^{\infty}\gamma^j\log(x_{t+1+j}), \tag{27.6.11}$$

where equilibrium considerations have prompted us to choose the particular solution that yields a bounded sequence.[22]

> **[Note 22]**　See the appendix to chapter 2 for the solution of scalar linear difference equations.

#### 27.6.3. Ramsey plan

The Ramsey problem is to choose a sequence of monetary growth rates $\{x_t\}_{t=0}^{\infty}$ that supports the perfect foresight equilibrium with the highest possible welfare; that is, the optimal choice of $\{x_t\}_{t=0}^{\infty}$ maximizes the representative household's utility in expression (27.6.1) subject to expression (27.6.11) and $n_t=c_t$. From the expression (27.6.11) it is apparent that the constraints on money growth, $x_t\in[\beta,\bar x]$, translate into lower and upper bounds on consumption, $c_t\in[\underline c,\bar c]$, where

$$\underline c=\left(\frac{\beta}{\bar x}\frac{1-\alpha}{1+\alpha}\right)^{\frac{1}{1-\gamma}},\quad \text{and}\quad \bar c=\left(\frac{1-\alpha}{1+\alpha}\right)^{\frac{1}{1-\gamma}}<1. \tag{27.6.12}$$

The Ramsey plan then follows directly from inspecting the one-period return of the Ramsey optimization problem,

$$\frac{c_t^{\gamma}}{\gamma}-c_t, \tag{27.6.13}$$

which is strictly concave and reaches a maximum at $c=1$. Thus, the Ramsey solution calls for $x_{t+1}=\beta$ for $t\ge 0$ in order to support $c_t=\bar c$ for $t\ge 0$. Notice that the Ramsey outcome can be supported by any initial money growth $x_0$. It is only future money growth rates that must be equal to $\beta$ in order to eliminate labor supply distortions that would otherwise arise from the cash-in-advance constraint if the return on money were to fall short of the return on bonds. The Ramsey outcome equalizes the returns on money and bonds; that is, it implements the Friedman rule with a zero net nominal interest rate.

It is instructive to highlight the inability of the Ramsey monetary policy to remove the distortions coming from monopolistic wage setting. Using the fact that the equilibrium real wage is unity, we solve for $\lambda_{it}$ from equation (27.6.8) and substitute into equation (27.6.7a),

$$c_{it}^{\gamma-1}=\mu_{it}+\frac{1+\alpha}{1-\alpha}>1. \tag{27.6.14}$$

The left side of equation (27.6.14) is the marginal utility of consumption. Since technology (27.6.2) is linear in labor, the marginal utility of consumption should equal the marginal utility of leisure in a first-best allocation. But the right side of equation (27.6.14) exceeds unity, which is the marginal utility of leisure given preferences (27.6.1). While the Ramsey monetary policy succeeds in removing distortions from the cash-in-advance constraint by setting the Lagrange multiplier $\mu_{it}$ equal to zero, the policy cannot undo the distortion of monopolistic wage setting manifested in the “markup” $(1+\alpha)/(1-\alpha)$.[23] Notice that the Ramsey solution converges to the first-best allocation when the parameter $\alpha$ goes to zero, that is, when households' market power goes to zero.

To illustrate the time consistency problem, we now solve for the Ramsey plan when the initial nominal wages are taken as given, $w_{i0}=w_0\in[\beta M_0,\bar x M_0]$. First, setting the initial period 0 aside, it is straightforward to show that the solution for $t\ge 1$ is the same as before. That is, the optimal policy calls for $x_{t+1}=\beta$ for $t\ge 1$ in order to support $c_t=\bar c$ for $t\ge 1$. Second, given $w_0$, the first-best outcome $c_0=1$ can be attained in the initial period by choosing $x_0=w_0/M_0$. The resulting money supply $M_1=w_0$ will then serve to transact $c_0=1$ at the equilibrium price $p_0=w_0$. Specifically, firms are happy to hire any number of workers at the wage $w_0$ when the price of the good is $p_0=w_0$. At the price $p_0=w_0$, the goods market clears at full employment, since shoppers seek to spend their real balances $M_1/p_0=1$. The labor market also clears because workers are obliged to deliver the demanded $n_0=1$. Finally, money growth $x_1$ can be chosen freely and does not affect the real allocation of the Ramsey solution. The reason is that, because of the preset wage $w_0$, there cannot be any labor supply distortions at time 0 arising from a low return on money holdings between periods 0 and 1.

> **[Note 23]**　The government would need to use fiscal instruments, that is, subsidies and taxation, to correct the distortion from monopolistically competitive wage setting.

#### 27.6.4. Credibility of the Friedman rule

Our comparison of the Ramsey equilibria with or without a preset initial wage $w_0$ hints at the government's temptation to create positive monetary surprises that will increase employment. We now ask if the Friedman rule is credible when the government lacks the commitment technology implicit in the Ramsey optimization problem. Can the Friedman rule be supported with a trigger strategy where a government deviation causes the economy to revert to the worst possible subgame perfect equilibrium?

Using the concepts and notation of chapter 24, we specify the objects of a strategy profile and state the definition of a subgame perfect equilibrium (SPE). Even though households possess market power with respect to their labor type, they remain atomistic vis-à-vis the government. We therefore stay within the framework of chapter 24 where the government behaves strategically, and the households' behavior can now be summarized as a “monopolistically competitive equilibrium” that responds nonstrategically to the government's choices. At every date $t$ for all possible histories, a strategy of the households $\sigma^h$ and a strategy of the government $\sigma^g$ specify actions $\tilde w_t\in\tilde W$ and $x_t\in X\equiv[\beta,\bar x]$, respectively, where

$$\tilde w_t=\frac{w_t}{M_t},\quad \text{and}\quad x_t=\frac{M_{t+1}}{M_t}.$$

That is, the actions multiplied by the beginning-of-period money supply $M_t$ produce a nominal wage and a nominal money supply. (This scaling of nominal variables is used by Ireland, 1997, throughout his analysis, since the size of the nominal money supply at the beginning of a period has no significance *per se*.)

**DEFINITION:** A strategy profile $\sigma=(\sigma^h,\sigma^g)$ is a subgame perfect equilibrium if, for each $t\ge 0$ and each history $(\tilde w^{t-1},x^{t-1})\in\tilde W^t\times X^t$,

1. Given the trajectory of money growth rates $\{x_{t-1+j}=x(\sigma|_{(\tilde w^{t-1},x^{t-1})})_j\}_{j=1}^{\infty}$, the wage-setting outcome $\tilde w_t=\sigma_t^h(\tilde w^{t-1},x^{t-1})$ constitutes a monopolistically competitive equilibrium.

2. The government cannot strictly improve the households' welfare by deviating from $x_t=\sigma_t^g(\tilde w^{t-1},x^{t-1})$, that is, by choosing some other money growth rate $\eta\in X$ with the implied continuation strategy profile $\sigma|_{(\tilde w^t,x^{t-1},\eta)}$.

Besides changing to a “monopolistically competitive equilibrium,” the main difference from Definition 6 of chapter 24 lies in requirement (1). The equilibrium in period $t$ can no longer be stated in terms of an isolated government action at time $t$ but requires the trajectory of the current and all future money growth rates, generated by the strategy profile $\sigma|_{(\tilde w^{t-1},x^{t-1})}$. The monopolistically competitive equilibrium in requirement (1) is understood to be the perfect foresight equilibrium described previously. When the government is contemplating a deviation in requirement (2), the equilibrium is constructed as follows: In period $t$ when the deviation takes place, equilibrium consumption $c_t$ is a function of $\eta$ and $\tilde w_t$ as implied by the cash-in-advance constraint at equality,

$$c_t=\frac{\eta M_t}{p_t}=\frac{\eta M_t}{w_t}=\frac{\eta}{\tilde w_t}, \tag{27.6.15}$$

where we use the equilibrium condition $p_t=w_t$. Starting in period $t+1$, the deviation has triggered a switch to a new perfect foresight equilibrium with a trajectory of money growth rates given by $\{x_{t+j}=x(\sigma|_{(\tilde w^t,x^{t-1},\eta)})_j\}_{j=1}^{\infty}$.

We conjecture that the worst SPE has $c_t=\underline c$ for all periods, and the candidate strategy profile $\hat\sigma$ is

$$\hat\sigma_t^h=\frac{\bar x}{\underline c}\quad \forall t,\quad \forall(\tilde w^{t-1},x^{t-1});$$

$$\hat\sigma_t^g=\bar x\quad \forall t,\quad \forall(\tilde w^{t-1},x^{t-1}).$$

The strategy profile instructs the government to choose the highest permissible money growth rate $\bar x$ for all periods and for all histories. Similarly, the households are instructed to set the nominal wages that would constitute a perfect foresight equilibrium when money growth will always be at its maximum. Thus, requirement (1) of an SPE is clearly satisfied. It remains to show that the government has no incentive to deviate. Since the continuation strategy profile is $\hat\sigma$ regardless of the history, the government needs only to find the best response in terms of the one-period return (27.6.13). After substituting the household's action $\tilde w_t=\bar x/\underline c$ into equation (27.6.15), we get $c_t=\underline c\eta/\bar x$, so the best response of the government is to follow the proposed strategy $\bar x$. We conclude that the strategy profile $\hat\sigma$ is indeed an SPE, and it is the worst, since $\underline c$ is the lower bound on consumption in any perfect foresight equilibrium.

We are now ready to address the credibility of the Friedman rule. The best chance for the Friedman rule to be credible is if a deviation triggers a reversion to the worst possible subgame perfect equilibrium given by $\hat\sigma$. The condition for credibility becomes

$$\frac{\frac{\bar c^{\gamma}}{\gamma}-\bar c}{1-\beta}\ge\left(\frac{1}{\gamma}-1\right)+\beta\frac{\frac{\underline c^{\gamma}}{\gamma}-\underline c}{1-\beta}. \tag{27.6.16}$$

By following the Friedman rule, the government removes the labor supply distortion coming from a binding cash-in-advance constraint and keeps output at $\bar c$. By deviating from the Friedman rule, the government creates a positive monetary surprise that increases output to its efficient level of unity, thereby eliminating the distortion caused by monopolistically competitive wage setting as well. However, this deviation destroys the government's reputation, and the economy reverts to an equilibrium that induces the government to inflate at the highest possible rate thereafter, and output falls to $\underline c$. Hence, the Friedman rule is credible if and only if equation (27.6.16) holds.

The Friedman rule is the more likely to be credible, the higher is the exogenous upper bound on money growth $\bar x$, since $\underline c$ depends negatively on $\bar x$. In other words, a higher $\bar x$ translates into a larger penalty for deviating, so the government becomes more willing to adhere to the Friedman rule to avoid this penalty. In the limit when $\bar x$ becomes arbitrarily large, $\underline c$ approaches zero and condition (27.6.16) reduces to

$$\left(\frac{1-\alpha}{1+\alpha}\right)^{\frac{\gamma}{1-\gamma}}\left(\frac{1}{\gamma}-\frac{1-\alpha}{1+\alpha}\right)\ge(1-\beta)\left(\frac{1}{\gamma}-1\right),$$

where we have used the expression for $\bar c$ in equations (27.6.12). The Friedman rule can be sustained for a sufficiently large value of $\beta$. The government has less incentive to deviate when households are patient and put a high weight on future outcomes. Moreover, the Friedman rule is credible for a sufficiently small value of $\alpha$, which is equivalent to households having little market power. The associated small distortion from monopolistically competitive wage setting means that the potential welfare gain of a monetary surprise is also small, so the government is less tempted to deviate from the Friedman rule.
