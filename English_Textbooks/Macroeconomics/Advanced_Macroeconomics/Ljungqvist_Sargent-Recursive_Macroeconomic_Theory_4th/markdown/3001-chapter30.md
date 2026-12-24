---
title: "Chapter 30 Matching Models Mechanics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1308–1321"
printed_pages: "1269–1282"
transcribed: "2026-12-24"
---

### 30.1. Introduction

We reserve the term search models to denote ones in the spirit of McCall (1970), like the search-island model of Lucas and Prescott (1974) described in section 29.2. What are now widely called matching models have matching functions that are designed to represent congestion externalities concisely.[1,2] This chapter explores some of the mechanics of matching models, especially those governing the responses of labor market outcomes to productivity shocks.

> **[Note 1]**　We encountered these earlier in section 29.3. In chapter 6, the word ‘matching’ described Jovanovic's (1979a) analysis of a process in which workers and firms gradually learn about match quality. In macro labor, the term ‘matching models’ has come instead to mean models that postulate matching functions.

> **[Note 2]**　Petrongolo and Pissarides (2001) call the matching function a black box because it describes outcomes of labor market frictions without explicitly modeling them.

To get big responses of unemployment to movements in productivity, matching models require a high elasticity of market tightness with respect to productivity. Shimer (2005) pointed out that for common calibrations of what was then a standard matching model, the elasticity of market tightness is too low to explain business cycle fluctuations. To increase that elasticity, researchers reconfigured matching models in various ways: by elevating the utility of leisure, by making wages sticky, by assuming alternating-offer wage bargaining, by introducing costly acquisition of credit, or by assuming fixed matching costs. Ljungqvist and Sargent (2017) showed that beneath this apparent diversity there resides an essential unity: all of these redesigned matching models increase responses of unemployment to movements in productivity by diminishing what Ljungqvist and Sargent called the *fundamental surplus* fraction, a name they gave to an upper bound on the fraction of a job's output that the *invisible hand* can allocate to vacancy creation. Business cycle and welfare state dynamics of an entire class of reconfigured matching models operate through this common channel.

Across a variety of matching models, the fundamental surplus fraction is the single intermediate channel through which economic forces generating a high elasticity of market tightness with respect to productivity must operate. Differences in the fundamental surplus explain why unemployment responds sensitively to movements in productivity in some matching models but not in others. The role of the fundamental surplus in generating that response sensitivity transcends diverse matching models having very different outcomes along other dimensions that include the elasticity of wages with respect to productivity and whether or not outside values affect bargaining outcomes.

For any model with a matching function, to arrive at the fundamental surplus take the output of a job, then deduct the sum of the value of leisure, the annuitized values of layoff costs and training costs and a worker's ability to exploit a firm's cost of delay under alternating-offer wage bargaining, and any other items that must be set aside. The fundamental surplus is an upper bound on what the invisible hand could allocate to vacancy creation. If that fundamental surplus constitutes a small fraction of a job's output, it means that a given change in productivity translates into a much larger percentage change in the fundamental surplus. Because such large movements in the amount of resources that could potentially be used for vacancy creation cannot be offset by the invisible hand, significant variations in market tightness ensue, causing large movements in unemployment.

In contrast to search models, matching models with inputs of unemployed workers and vacancies in matching functions are typically plagued by externalities. What types of workers – perhaps differentiated by education, skill, age – and what types of jobs – perhaps differentiated by required skills and strengths – does the analyst make sit within the same matching functions? Broadly speaking, matching analyses can be divided into those that focus on congestion externalities, and those that seek to eliminate such externalities, in order to facilitate analytical tractability. For example, we describe a way of proliferating matching functions and assigning workers to them that can be interpreted as expressing ‘directed search’ and that succeeds in arresting congestion externalities and improving analytic tractability along some dimensions.

To illustrate the two types of matching analyses that either emphasize or eliminate externalities, we turn to aging as one key source of heterogeneity. Chéron, Hairault and Langot (2013), and Menzio, Telyukova and Visschers (2016) study overlapping generations models in which unemployed workers either enter a single matching function or are assigned to type-specific matching functions. In a version of the model of Chéron, Hairault and Langot, we show that it is optimal to subsidize the continuing employment of old workers and to tax that of young workers in order properly to rearrange the age composition of unemployed workers sitting inside a single matching function. The age-specific matching functions of Menzio, Telyukova and Visschers make those externalities vanish and unleash market forces that make job finding rates decrease with age. Equilibrium computation turns out to be ‘block recursive’ because agents' value and policy functions depend on realizations of exogenous shocks but not on the distribution of agents across employment and unemployment states. This makes it easy to compute out-of-steady-state dynamics as well as equilibria with aggregate shocks.

### 30.2. Fundamental surplus

With exogenous separation, a comparative steady state analysis decomposes the elasticity of market tightness with respect to productivity into two multiplicative factors, both of which are bounded from below by unity. In a matching model of variety $j$, let $\eta_{\theta,y}^{j}$ be the elasticity of market tightness $\theta$ with respect to productivity $y$:

$$\eta_{\theta,y}^{j} \equiv \frac{d\theta}{dy}\frac{y}{\theta} = \Upsilon^{j}\frac{y}{y-x^{j}}. \tag{30.2.1}$$

The first factor $\Upsilon^{j}$ has an upper bound coming from a consensus about values of the elasticity of matching with respect to unemployment. The second factor $y/(y-x^{j})$ is the inverse of what we define to be the ‘fundamental surplus fraction’. The fundamental surplus $y-x^{j}$ equals a quantity that deducts from productivity $y$ a value $x^{j}$ that the ‘invisible hand’ cannot allocate to vacancy creation, a quantity whose economic interpretation differs across models. Unlike $\Upsilon^{j}$, the fraction $y/(y-x^{j})$ has no widely agreed upon upper bound. To get a high elasticity of market tightness requires that $y/(y-x^{j})$ must be large, i.e., that what we call the fundamental surplus fraction must be small.[3] Across reconfigured matching models, many details differ, but what ultimately matters is the fundamental surplus.

> **[Note 3]**　We call $y-x$ the fundamental surplus and $(y-x)/y$ the fundamental surplus fraction.

#### 30.2.1. Sensitivity of unemployment to market tightness

To set the stage for studying how small changes in productivity can have large effects on unemployment, we start by computing the elasticity of unemployment with respect to market tightness. The derivative of steady-state unemployment in equation (29.3.2) with respect to market tightness is

$$\frac{du}{d\theta} = -\frac{s[q(\theta)+\theta q'(\theta)]}{[s+\theta q(\theta)]^{2}} = -\left[1+\frac{\theta q'(\theta)}{q(\theta)}\right]\frac{u q(\theta)}{s+\theta q(\theta)} = -(1-\alpha)\frac{u q(\theta)}{s+\theta q(\theta)},$$

where the second equality uses equation (29.3.2) and factors $q(\theta)$ from the expression in square brackets of the numerator, and the third equality is obtained after invoking the constant elasticity of matching with respect to unemployment, $\alpha = -q'(\theta)\theta/q(\theta)$. So the elasticity of unemployment with respect to market tightness is

$$\eta_{u,\theta} = -(1-\alpha)\frac{\theta q(\theta)}{s+\theta q(\theta)} = -(1-\alpha)\left(1-\frac{s}{s+\theta q(\theta)}\right) = -(1-\alpha)(1-u),$$

where the second equality is obtained after adding and subtracting $s$ to the numerator, and the last third equality invokes expression (29.3.2).

Thus, to shed light on what contributes to significant volatility in unemployment, we seek forces that can make market tightness $\theta$ highly elastic with respect to productivity.

#### 30.2.2. Nash bargaining model

In the standard version of the Nash bargaining model, the equilibrium expression (29.3.14) for market tightness can be rewritten as

$$\frac{1-\phi}{c}(y-z) = \frac{r+s}{q(\theta)} + \phi\theta. \tag{30.2.2}$$

Implicit differentiation yields

$$\frac{d\theta}{dy} = -\frac{\frac{1-\phi}{c}}{-\left(\frac{-q'(\theta)(r+s)}{q(\theta)^{2}}+\phi\right)} = -\frac{\left(\frac{r+s}{q(\theta)}+\phi\theta\right)\frac{1}{y-z}}{-\left(\frac{\alpha(r+s)}{\theta q(\theta)}+\phi\right)} = \frac{(r+s)+\phi\theta q(\theta)}{\alpha(r+s)+\phi\theta q(\theta)}\frac{\theta}{y-z} \equiv \Upsilon^{\mathrm{Nash}}\frac{\theta}{y-z}, \tag{30.2.3}$$

where the second equality is obtained after using equation (30.2.2) to rearrange the numerator, while in the denominator, we invoke the constant elasticity of matching with respect to unemployment; the third equality follows from multiplying and dividing by $\theta q(\theta)$. The elasticity of market tightness with respect to productivity is then given by

$$\eta_{\theta,y} = \frac{(r+s)+\phi\theta q(\theta)}{\alpha(r+s)+\phi\theta q(\theta)}\frac{y}{y-z} \equiv \Upsilon^{\mathrm{Nash}}\frac{y}{y-z}. \tag{30.2.4}$$

This multiplicative decomposition of the elasticity of market tightness is central to our analysis. Similar decompositions prevail in all of the reconfigured matching models to be described below and those in Ljungqvist and Sargent (2017). The first factor $\Upsilon^{\mathrm{Nash}}$ in expression (30.2.4), has counterparts in other setups. A consensus about reasonable parameter values bounds its contribution to the elasticity of market tightness. Hence, the magnitude of the elasticity of market tightness depends mostly on the second factor in expression (30.2.4), i.e., the inverse of what we define to be the fundamental surplus fraction.

In the standard matching model with Nash bargaining, the fundamental surplus is simply what remains after deducting the worker's value of leisure from productivity; $x = z$ in expression (30.2.1). To induce them to work, workers have to receive at least the value of leisure, so the invisible hand cannot allocate that value to vacancy creation.

#### 30.2.3. Shimer's critique

Shimer (2005) observed that the average job finding rate $\theta q(\theta)$ is large relative to the observed value of the sum of the net interest rate and the separation rate $(r+s)$. When combined with reasonable parameter values for a worker's bargaining power $\phi$ and the elasticity of matching with respect to unemployment $\alpha$, this implies that the first factor $\Upsilon^{\mathrm{Nash}}$ in expression (30.2.4), is close to its lower bound of unity. More generally, the first factor in (30.2.4) is bounded from above by $1/\alpha$. Because reasonable values of the elasticity $\alpha$ imply an upper bound on the first factor, the second factor $y/(y-z)$ in expression (30.2.4) becomes critical for generating movements in market tightness. For values of leisure within a commonly assumed range well below productivity, the second factor is not large enough to generate the high volatility of market tightness associated with observed business cycles. This is Shimer's critique.

Shimer (2005, pp. 39-40) documented that comparisons of steady states described by expression (30.2.4) provide a good approximation to average outcomes from simulations of an economy subject to aggregate productivity shocks. Inspired by his finding, we will derive steady states under some alternative specifications. These will shed light on properties of stochastic simulations to be reported in section 30.3.

#### 30.2.4. Relationship to worker's outside value

By rearranging equation (29.3.8) and imposing the first Nash-bargaining outcome of equations (29.3.10), $E-U = \phi S$, the worker's outside value can be expressed as

$$U = \frac{z}{1-\beta} + \frac{\beta}{1-\beta}\theta q(\theta)\phi S = \frac{z}{1-\beta} + \Psi_u^{\mathrm{m.surplus}} + \Psi_u^{\mathrm{extra}}, \tag{30.2.5}$$

where the second equality decomposes $U$ into three nonnegative parts: (i) the capitalized value of choosing leisure in all future periods, $z(1-\beta)^{-1}$; (ii) the sum of the discounted values of the worker's share of match surpluses in his or her as yet unformed future matches[4]

$$\Psi_u^{\mathrm{m.surplus}} = \frac{r+s}{r}\frac{\theta q(\theta)}{r+s+\theta q(\theta)}\phi S; \tag{30.2.6}$$

> **[Note 4]**　Let $\Psi_n^{\mathrm{m.surplus}}$ be the analogous capital value of an employed worker's share of all match surpluses over lifetime, including current employment. The capital values $\Psi_u^{\mathrm{m.surplus}}$ and $\Psi_n^{\mathrm{m.surplus}}$ solve the Bellman equations
>
> $$\Psi_u^{\mathrm{m.surplus}} = 0 + \beta\left\{\theta q(\theta)\Psi_n^{\mathrm{m.surplus}}+[1-\theta q(\theta)]\Psi_u^{\mathrm{m.surplus}}\right\},$$
>
> $$\Psi_n^{\mathrm{m.surplus}} = \psi + \beta\left\{(1-s)\Psi_n^{\mathrm{m.surplus}}+s\Psi_u^{\mathrm{m.surplus}}\right\},$$
>
> where $\psi$ is an annuity that, when paid for the duration of a match, has the same expected present value as a worker's share of the match surplus, $E-U=\phi S$:
>
> $$\sum_{t=0}^{\infty}\beta^{t}(1-s)^{t}\psi = \phi S \quad\Longrightarrow\quad \psi = (r+s)\beta\phi S.$$

and, key to our new perspective, (iii) the parts of fundamental surpluses from future employment matches that are not allocated to match surpluses

$$\Psi_u^{\mathrm{extra}} = \frac{\theta q(\theta)}{r+s}\Psi_u^{\mathrm{m.surplus}}, \tag{30.2.7}$$

which can be deduced from equation (30.2.5) after replacing $\Psi_u^{\mathrm{m.surplus}}$ with expression (30.2.6).

We can use decomposition (30.2.5) of a worker's outside value $U$ to shed light on the activities of the ‘invisible hand’ that make the elasticity of market tightness with respect to productivity be low for common calibrations of matching models. Those parameter settings entail a value of leisure $z$ well below productivity and a significant share $\phi$ of match surpluses being awarded to workers, which together with a high job finding probability $\theta q(\theta)$ imply that the sum $\Psi_u^{\mathrm{m.surplus}}+\Psi_u^{\mathrm{extra}}$ in equation (30.2.5) forms a substantial part of a worker's outside value. Furthermore, $\Psi_u^{\mathrm{extra}}$ is the much larger term in that sum, which follows from expression (30.2.7) and the assumption that $\theta q(\theta)$ is large relative to $r+s$. That big term $\Psi_u^{\mathrm{extra}}$ makes it easy for the invisible hand to realign a worker's outside value in a way that leaves the match surplus almost unchanged when productivity changes. Offsetting changes in $\Psi_u^{\mathrm{extra}}$ can absorb the impact of productivity shocks so that resources devoted to vacancy creation can remain almost unchanged, which in turn explains why unemployment does not respond sensitively to productivity.

But in Hagedorn and Manovskii's (2008) calibration with a high value of leisure, the fundamental-surplus components of a worker's outside value are so small that there is little room for the invisible hand to realign things as we have described, making the equilibrium amount of resources allocated to vacancy creation respond sensitively to variations in productivity. That results in a high elasticity of market tightness with respect to productivity. Put differently, since the fundamental surplus is a part of productivity, it follows that a given change in productivity translates into a greater percentage change in the fundamental surplus by a factor of $y/(y-z)$, i.e., the inverse of the fundamental surplus fraction. Thus, the small fundamental surplus fraction in calibrations like Hagedorn and Manovskii's having high values of leisure imply large percentage changes in the fundamental surplus. Such large changes in the amount of resources that could potentially be used for vacancy creation cannot be offset by the invisible hand and hence variations in productivity lead to large variations in vacancy creation, resulting in a high elasticity of market tightness with respect to productivity.[5]

> **[Note 5]**　It is instructive to consider a single perturbation, $\phi=0$, to common calibrations of the standard matching model, for which a worker's outside value in expression (30.2.5) solely equals the capitalized value of leisure and the worker receives no part of fundamental surpluses, $\Psi_u^{\mathrm{m.surplus}}+\Psi_u^{\mathrm{extra}}=0$. What explains that the elasticity of market tightness with respect to productivity remains low for such perturbed parameter settings in which large fundamental surpluses end up affecting only firms' profits that in equilibrium are all used for vacancy creation? The answer lies precisely in the outcome that firms' profits would then be truly large; therefore, even though variations in productivity then affect firms' profits directly, the percentage wise impact of productivity shocks on such huge profits is negligible, so market tightness and unemployment hardly changes. This shows that decomposition (30.2.5) of a worker's outside value can only go so far to shed light on the sensitivity of market tightness to changes in productivity, because what ultimately matters is evidently the size of the fundamental surplus fraction in expression (30.2.4).

#### 30.2.5. Relationship to match surplus

How does the fundamental surplus relate to the match surplus? The fundamental surplus is an upper bound on resources that the invisible hand can allocate to vacancy creation. Its magnitude as a fraction of output is the prime determinant of the elasticity of market tightness with respect to productivity.[6] In contrast, although it is directly connected to resources that are devoted to vacancy creation, match surplus that is small relative to output has no direct bearing on the elasticity of market tightness. Recall that in the standard matching model, the zero-profit condition for vacancy creation implies that the expected present value of a firm's share of match surpluses equals the average cost of filling a vacancy. Since common calibrations award firms a significant share of match surpluses, and since vacancy cost expenditures are calibrated to be relatively small, it follows that equilibrium match surpluses must form small parts of output across various matching models, regardless of the elasticity of market tightness in any particular model.

> **[Note 6]**　We express the fundamental surplus as a flow value while the match surplus is typically a capitalized value.

Fundamental surpluses yield match surpluses, which in turn include firms' profits. A small fundamental surplus fraction necessarily implies small match surpluses and small firms' profits. But small match surpluses and small firms' profits don't necessarily imply small fundamental surpluses. Therefore, the size of the fundamental surplus fraction is the only reliable indicator of the magnitude of the elasticity of market tightness with respect to productivity, a situation conveyed by expression (30.2.4).

#### 30.2.6. Fixed matching cost

Pissarides (2009) contributed what for us is another good laboratory in which to study the pervasive role of the fundamental surplus when he argued that fixed matching costs increase the elasticity of market tightness with respect to productivity. So in addition to a vacancy posting cost $c$ per period, we now assume that a firm incurs a fixed cost $H$ when matching with a worker. Our job is to verify that the addition of these costs diminishes the fundamental surplus fraction.

Under the assumption that a fixed matching cost $H$ is incurred after the firm and the worker have bargained over the consummation of a match (e.g., a training cost before work commences),[7] the match surplus $S$ becomes

$$S = \left\{\sum_{t=0}^{\infty}\beta^{t}(1-s)^{t}[y-(1-\beta)U]\right\}-H = \frac{y-(1-\beta)U-(1-\beta(1-s))H}{1-\beta(1-s)}. \tag{30.2.8}$$

By Nash bargaining, the firm receives $S_f$ and the worker $S_w$:

$$S_f = (1-\phi)S \quad \text{and} \quad S_w = \phi S. \tag{30.2.9}$$

A worker's value as unemployed is

$$U = z + \beta[\theta q(\theta)S_w+U],$$

which by using (30.2.9) can be rearranged to

$$U = \frac{z+\beta\theta q(\theta)\frac{\phi}{1-\phi}S_f}{1-\beta}. \tag{30.2.10}$$

> **[Note 7]**　For the alternative assumption that the firm incurs the fixed matching cost before bargaining with the worker, as well as for analyses of layoff costs upon separation, see Ljungqvist and Sargent (2017).

Equations (30.2.8), (30.2.9) and (30.2.10) imply that a firm's match surplus satisfies

$$S_f = (1-\phi)\frac{y-z-\beta(r+s)H}{\beta(r+s)+\beta\theta q(\theta)\phi}, \tag{30.2.11}$$

where we have used $\beta=(1+r)^{-1}$ and $1-\beta(1-s)=\beta(r+s)$.

A firm's match surplus must also satisfy the zero profit condition for vacancy creation:

$$c = \beta q(\theta)S_f \quad\Longrightarrow\quad S_f = \frac{c}{\beta q(\theta)}. \tag{30.2.12}$$

Expressions (30.2.11) and (30.2.12) for a firm's match surplus imply that the equilibrium $\theta$ satisfies

$$\frac{1-\phi}{c}[y-z-\beta(r+s)H] = \frac{r+s}{q(\theta)}+\phi\theta. \tag{30.2.13}$$

Paralleling the steps of implicit differentiation in subsection 30.2.2, we arrive at the elasticity of market tightness with respect to productivity for the model with a fixed matching cost:

$$\eta_{\theta,y} = \Upsilon^{\mathrm{Nash}}\frac{y}{y-z-\beta(r+s)H}. \tag{30.2.14}$$

The only difference between the elasticity of market tightness with a fixed matching cost (30.2.14) and the earlier expression (30.2.4) without such a cost is the additional term $\beta(r+s)H$ that is deducted from the fundamental surplus. So long as the firm continues to operate, this is an annuity payment $a$ having the same expected present value as the fixed matching cost:

$$\sum_{t=0}^{\infty}\beta^{t}(1-s)^{t}a = H \quad\Longrightarrow\quad a = [1-\beta(1-s)]H = \beta(r+s)H.$$

The “invisible hand” cannot allocate those resources to vacancy creation, so it is appropriate to subtract this annuity value when computing the fundamental surplus.

We have thus reaffirmed Pissarides's (2009) insight that the addition of a fixed matching cost increases the elasticity of market tightness and shown how the effect works through the fundamental surplus. In addition, our analysis thus adds the insight that the quantitative effect coming from that fixed cost is inversely related to the size of the fundamental surplus fraction.

#### 30.2.7. Sticky wages

The standard assumption of Nash bargaining in matching models is one way to determine a wage, but not the only one. Matching frictions create a range of wages that a firm and worker both prefer to breaking a match. Hall noted that a constant wage can be consistent with no private inefficiencies in contractual arrangements within a matching model. That motivated Hall (2005) to assume sticky wages, in the form of a constant wage in his main analysis, as a way of responding to the Shimer critique. Hall posited a ‘wage norm’ $\hat{w}$ inside the Nash bargaining set that must be paid to workers. Here we show that an appropriately defined fundamental surplus fraction determines how does such a constant wage affects the elasticity of market tightness with respect to productivity.

Given a constant wage $w=\hat{w}$, an equilibrium is characterized by the zero-profit condition for vacancy creation in expression (29.3.6) of the standard matching model

$$\hat{w} = y-\frac{r+s}{q(\theta)}c. \tag{30.2.15}$$

There exists an equilibrium for any constant wage $\hat{w}\in[z,y-(r+s)c]$. The lower bound is a worker's utility of leisure and the upper bound is determined by the zero-profit condition for vacancy creation evaluated at the point where the probability of a firm filling a vacancy is at its maximum value of $q(\theta)=1$. After implicitly differentiating (30.2.15), we can compute the elasticity of market tightness as

$$\eta_{\theta,y} = \frac{1}{\alpha}\frac{y}{y-\hat{w}} \equiv \Upsilon^{\mathrm{sticky}}\frac{y}{y-\hat{w}}. \tag{30.2.16}$$

This equation resembles the earlier one for $\eta_{\theta,y}$ in (30.2.4). Not surprisingly, if the constant wage equals the value of leisure, $\hat{w}=z$, then the elasticity (30.2.16) is equal to that earlier elasticity of market tightness in the standard matching model with Nash bargaining when the worker has a zero bargaining weight, $\phi=0$. With such lopsided bargaining power, the equilibrium wage would indeed be the constant value $z$ of leisure.

This outcome reminds us that the first factor in expression (30.2.4) can play only a limited role in magnifying the elasticity $\eta_{\theta,y}$ because it is bounded from above by the inverse of the elasticity of matching with respect to unemployment, $\alpha$. In (30.2.16), the upper bound is attained. So again it is the second factor, the inverse of the fundamental surplus fraction, that tells whether the elasticity of market tightness is high or low. The pertinent definition of the fundamental surplus is now the difference between productivity and the stipulated constant wage.

In Hall's (2005) model, all of the fundamental surplus goes to vacancy creation (as also occurs in the standard matching model with Nash bargaining when the worker's bargaining weight is zero). A given percentage change in productivity is multiplied by a factor $y/(y-\hat{w})$ to become a larger percentage change in the fundamental surplus. Because all of the fundamental surplus now goes to vacancy creation, there is a correspondingly magnified impact on unemployment. Numerical simulations of economies with aggregate productivity shocks in section 30.3.1 reaffirm this interpretation.

#### 30.2.8. Alternating-offer wage bargaining

Hall and Milgrom (2008) proposed yet another response to the Shimer critique. Instead of Nash bargaining, a firm and a worker take turns making wage offers. The threat is not to break up and receive outside values, but instead to continue to bargain because that choice has a strictly higher payoff than accepting the outside option. After each unsuccessful bargaining round, the firm incurs a cost of delay $\gamma>0$ while the worker enjoys the value of leisure $z$. There is also a probability $\delta$ that the job opportunity is exogenously destroyed between bargaining rounds, sending the worker to the unemployment pool.

It is optimal for both bargaining parties to make barely acceptable offers. The firm always offers $w^{f}$ and the worker always offers $w^{w}$. Consequently, in an equilibrium, the first wage offer is accepted. Hall and Milgrom assume that firms make the first wage offer.

Hall and Milgrom (2008, p. 1673) chose to emphasize that “the limited influence of unemployment [the outside value of workers] on the wage results in large fluctuations in unemployment under plausible movements in [productivity].” It is more accurate to emphasize that the key force is actually that an appropriately defined fundamental surplus fraction has to be calibrated to be small. Without a small fundamental surplus fraction, it matters little that the outside value has been prevented from influencing bargaining. To illustrate this, we compute the elasticity of market tightness with respect to productivity and look under the hood.

After a wage agreement, a firm's value of a filled job, $J$, and the value of an employed worker, $E$, are still given by expressions (29.3.3) and (29.3.7) in the standard matching model. These can be rearranged to become

$$E = \frac{w+\beta s U}{1-\beta(1-s)}, \tag{30.2.17}$$

$$J = \frac{y-w}{1-\beta(1-s)}, \tag{30.2.18}$$

where we have imposed a zero-profit condition $V=0$ on vacancy creation in the second expression. Thus, using expression (30.2.17), the indifference condition for a worker who has just received a wage offer $w^{f}$ from the firm and is choosing whether to decline the offer and wait until the next period to make a counteroffer $w^{w}$ is

$$\frac{w^{f}+\beta s U}{1-\beta(1-s)} = z+\beta\left[(1-\delta)\frac{w^{w}+\beta s U}{1-\beta(1-s)}+\delta U\right]. \tag{30.2.19}$$

Using expression (30.2.18), the analogous condition for a firm contemplating a counteroffer from the worker is

$$\frac{y-w^{w}}{1-\beta(1-s)} = -\gamma+\beta(1-\delta)\frac{y-w^{f}}{1-\beta(1-s)}. \tag{30.2.20}$$

After collecting and simplifying the terms that involve the worker's outside value $U$, expression (30.2.19) becomes

$$\frac{w^{f}}{1-\beta(1-s)} = z+\beta(1-\delta)\frac{w^{w}}{1-\beta(1-s)}+\beta\frac{1-\beta}{1-\beta(1-s)}(\delta-s)U. \tag{30.2.21}$$

As emphasized by Hall and Milgrom, the worker's outside value $U$ has a small influence on bargaining: when $\delta=s$, the outside value disappears from expression (30.2.21). That is, with bargaining that ends either with an agreement or with destruction of the job, the outside value will matter only if job destruction probabilities differ before and after reaching an agreement. To strengthen Hall and Milgrom's (2008) observation that under their bargaining protocol the outside value has at most a small influence, we proceed under the assumption that $\delta=s$, which makes the two indifference conditions (30.2.21) and (30.2.20) become

$$w^{f} = (1-\tilde{\beta})z+\tilde{\beta}w^{w} \tag{30.2.22}$$

$$y-w^{w} = -(1-\tilde{\beta})\gamma+\tilde{\beta}(y-w^{f}), \tag{30.2.23}$$

where $\tilde{\beta}\equiv\beta(1-s)$. Solve for $w^{w}$ from (30.2.23) and substitute into (30.2.22) to get

$$w^{f} = \frac{(1-\tilde{\beta})[z+\tilde{\beta}(y+\gamma)]}{1-\tilde{\beta}^{2}} = \frac{z+\tilde{\beta}(y+\gamma)}{1+\tilde{\beta}}. \tag{30.2.24}$$

This is the wage that a firm would immediately offer a worker when first matched; the offer would be accepted.[8] In an equilibrium, this wage must also be consistent with the no-profit condition for vacancy creation. Substitution of $w=w^{f}$ from expression (30.2.24) into the no-profit condition (29.3.6) of the standard matching model results in the following expression for equilibrium market tightness:

$$\frac{z+\tilde{\beta}(y+\gamma)}{1+\tilde{\beta}} = y-\frac{r+s}{q(\theta)}c. \tag{30.2.25}$$

After implicit differentiation, we compute the elasticity of market tightness

$$\eta_{\theta,y} = \frac{1}{\alpha}\frac{y}{y-z-\tilde{\beta}\gamma} \equiv \Upsilon^{\mathrm{sticky}}\frac{y}{y-z-\tilde{\beta}\gamma}, \tag{30.2.26}$$

where the fundamental surplus is the productivity that remains after making deductions for the value of leisure $z$ and a firm's discounted cost of delay $\tilde{\beta}\gamma$. The latter item captures the worker's prospective gains from his ability to exploit the cost that delay imposes on the firm. What remains of productivity is the fundamental surplus that could potentially be allocated by the ‘invisible hand’ to vacancy creation in an equilibrium.

To summarize, the alternative bargaining protocol of Hall and Milgrom (2008) does suppress the influence of the worker's outside value during bargaining. But this outcome would be irrelevant if Hall and Milgrom had not calibrated a small fundamental surplus fraction, as numerically illustrated in their own parameterized model in section 30.3.3.

> **[Note 8]**　When firms make the first wage offer, a necessary condition for an equilibrium is that $w^{f}$ in expression (30.2.24) is less than productivity $y$, i.e., the parameters must satisfy $z+\tilde{\beta}\gamma<y$.
