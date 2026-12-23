---
title: "Solutions to Chapter 13"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "322-344"
printed_pages: "13-1–13-23"
transcribed: "2026-12-02"
---

## Problem 13.1

**(a) (i)** Taking the time derivative of $d(t)=D(t)/Y(t)$ gives us

$$(1)\quad \dot{d}(t)=\frac{\dot{D}(t)Y(t)-D(t)\dot{Y}(t)}{Y(t)^{2}}.$$

Substituting $\dot{D}(t)=\delta(t)$, which says that the rate of change of the amount of debt outstanding equals the budget deficit, and the fact that $\dot{Y}(t)=Y(t)g$, which follows from the fact that output grows at rate $g$, and simplifying gives us

$$(2)\quad \dot{d}(t)=\frac{\delta(t)}{Y(t)}-\frac{D(t)g}{Y(t)}.$$

Substituting the assumption that the deficit-to-output ratio is constant, $\delta(t)/Y(t)=a$, and using the definition of $d(t)=D(t)/Y(t)$, yields

$$(3)\quad \dot{d}(t)=a-gd(t).$$

**(a) (ii)** The phase diagram for the ratio of debt to output is depicted in the figure at right.

![Figure 13-1](../images/chapter13/fig13-1-13-1aii-debt-phase.png)

*Phase diagram in $(d,\dot{d})$ space for a constant deficit-to-output ratio: equation (3) is a straight line with slope $-g$, so the debt ratio converges to $a/g$ from either side.*

In $(d,\dot{d})$ space, equation (3) is a line with slope equal to $-g$. We can see that the system is stable. If the debt-to-output ratio is less than $a/g$, $\dot{d}(t)>0$ and so $d(t)$ rises toward $a/g$.

Similarly, if the debt-to-output ratio is greater than $a/g$, $\dot{d}(t)<0$ and so $d(t)$ falls toward $a/g$.

Note that the value of the debt-to-output ratio to which the economy converges is increasing in the deficit-to-output ratio, $a$, and decreasing in the growth rate of output, $g$.

**(b) (i)** Once again, taking the time derivative of $d(t)=D(t)/Y(t)$ gives us

$$(4)\quad \dot{d}(t)=\frac{\dot{D}(t)Y(t)-D(t)\dot{Y}(t)}{Y(t)^{2}}.$$

Substituting $\dot{D}(t)=\delta(t)=aY(t)+r(d(t))D(t)$ and the fact that $\dot{Y}(t)=Y(t)g$ into equation (4) and simplifying gives us

$$(5)\quad \dot{d}(t)=a+\frac{r(d(t))D(t)}{Y(t)}-\frac{D(t)g}{Y(t)}.$$

Using the definition of $d(t)=D(t)/Y(t)$, yields

$$(6)\quad \dot{d}(t)=a+[r(d(t))-g]d(t).$$

**(b) (ii)** When plotted in $(d,\dot{d})$ space, the slope of the locus given by equation (6) equals $r(d(t))-g$. Given the assumptions about the behavior of $r$, this slope is negative for large negative values of $d(t)$ and increases as $d$ increases and so equation (6) defines a convex function as depicted in the figures below.

Once again, $\dot{d}(t)=a>0$ when $d(t)$ equals zero. And $\dot{d}(t)=0$ if $d(t)=\frac{a}{g-r(d(t))}$.

The case in which $a$ is sufficiently small that $\dot{d}$ is negative for some values of $d$ is depicted on the left-hand side. In this case, $d_{1}$ is a stable equilibrium whereas $d_{2}$ is not. If the debt-to-output ratio starts off less than $d_{2}$, it converges to $d_{1}$. If the debt-to-output ratio starts off greater than $d_{2}$, it rises without bound.

The case in which $a$ is sufficiently large that $\dot{d}$ is positive for all values of $d$ is depicted in the figure on the right-hand side below. In this case, $d$ will always be rising and there is no stable equilibrium.

![Figure 13-2](../images/chapter13/fig13-2-13-1bii-debt-phase-two.png)

*Phase diagrams for the case in which the interest rate depends on the debt ratio: the left-hand panel has $a$ small enough that $\dot{d}$ is negative for some $d$, with $d_{1}$ stable and $d_{2}$ unstable; the right-hand panel has $a$ large enough that $\dot{d}$ is positive for every $d$, so there is no stable equilibrium.*

## Problem 13.2

Throughout, we will assume $U'(\bullet)>0$ and $U''(\bullet)<0$. In addition, since the expected value of $Y_{2}$ is equal to $Y_{1}$, we can write $Y_{2}=Y_{1}+\varepsilon$ with $E[\varepsilon]=0$.

**(a)** The individual's problem is to choose $C_{1}$ and $C_{2}$ in order to maximize $U(C_{1})+E[U(C_{2})]$ subject to

$$(1)\quad C_{2}=(1-\tau_{1})Y_{1}-C_{1}+(1-\tau_{2})(Y_{1}+\varepsilon).$$

We can substitute for $C_{2}$ and solve the following unconstrained problem of choosing $C_{1}$:

$$(2)\quad \max\ U(C_{1})+E\left[U\left((1-\tau_{1})Y_{1}-C_{1}+(1-\tau_{2})(Y_{1}+\varepsilon)\right)\right].$$

The first-order condition is given by

$$(3)\quad U'(C_{1})+E[U'(C_{2})(-1)]=0,$$

or simply

$$(4)\quad U'(C_{1})=E[U'(C_{2})].$$

If the individual is optimizing, the marginal utility of consumption in period one must equal the expected marginal utility of consumption in period two.

**(b)** If $Y_{2}$ is not random, the first-order condition reduces to $U'(C_{1})=U'(C_{2})$. With $U''(\bullet)<0$ everywhere, this implies that $C_{1}=C_{2}$. If utility is quadratic then $U'(C_{2})$ is a linear function of $C_{2}$ and so $E[U'(C_{2})]=U'(E[C_{2}])$. Thus the first-order condition given by equation (2) can be rewritten as $U'(C_{1})=U'(E[C_{2}])$. Since $U''(\bullet)<0$ everywhere, this implies that $C_{1}=E[C_{2}]$.

**(c)** We are now told that $U'(\bullet)>0$, $U''(\bullet)<0$ and $U'''(\bullet)>0$. In this case, marginal utility is a convex function of consumption and so by Jensen's inequality $E[U'(C_{2})]>U'(E[C_{2}])$. Combining this with the first-order condition, $U'(C_{1})=E[U'(C_{2})]$, yields $U'(C_{1})>U'(E[C_{2}])$. Since $U'(\bullet)>0$ and $U''(\bullet)<0$ we have $C_{1}<E[C_{2}]$. The individual plans in such a way that if second-period income turns out to be equal to its expected value, $C_{2}$ would turn out to be higher than $C_{1}$. Thus, in the face of uncertainty and with $U'''(\bullet)>0$, the individual undertakes "precautionary saving".

**(d)** The government cuts first-period taxes, $\tau_{1}$, and raises second-period taxes, $\tau_{2}$, in such a way that expected tax revenue remains unchanged. Expected tax revenue, $\bar{R}$, can be expressed as $\tau_{1}Y_{1}+\tau_{2}E[Y_{1}+\varepsilon]=\bar{R}$. Using the fact that $E[\varepsilon]=0$, we can solve for $\tau_{2}$:

$$(5)\quad \tau_{1}Y_{1}+\tau_{2}Y_{1}=\bar{R},$$

which implies that

$$(6)\quad \tau_{2}=\bar{R}/Y_{1}-\tau_{1}.$$

To keep $\bar{R}$ constant, the change in taxes must satisfy

$$(7)\quad \partial\tau_{2}/\partial\tau_{1}=-1.$$

The question is whether this change in the timing of taxes alters the individual's consumption behavior. Substitute equation (1) into the first-order condition, equation (4), to obtain

$$(8)\quad U'(C_{1})=E\left[U'\left((1-\tau_{1})Y_{1}-C_{1}+(1-\tau_{2})(Y_{1}+\varepsilon)\right)\right].$$

Differentiating both sides of this equation with respect to $\tau_{1}$ yields

$$(9)\quad U''(C_{1})\partial C_{1}/\partial\tau_{1}=E\left[U''(C_{2})\{-Y_{1}-\partial C_{1}/\partial\tau_{1}-(Y_{1}+\varepsilon)\partial\tau_{2}/\partial\tau_{1}\}\right].$$

Substituting equation (7), $\partial\tau_{2}/\partial\tau_{1}=-1$, into equation (9) gives us

$$(10)\quad U''(C_{1})\partial C_{1}/\partial\tau_{1}=E\left[U''(C_{2})(-Y_{1}-\partial C_{1}/\partial\tau_{1}+Y_{1}+\varepsilon)\right],$$

which simplifies to

$$(11)\quad U''(C_{1})\partial C_{1}/\partial\tau_{1}=E[U''(C_{2})(-\partial C_{1}/\partial\tau_{1})]+E[U''(C_{2})\varepsilon],$$

or

$$(12)\quad \left[U''(C_{1})+E[U''(C_{2})]\right]\partial C_{1}/\partial\tau_{1}=E[U''(C_{2})\varepsilon].$$

Now use the fact that for any two random variables X and Y, $E[XY]=E[X]E[Y]+\mathrm{cov}[X,Y]$:

$$(13)\quad \left[U''(C_{1})+E[U''(C_{2})]\right]\partial C_{1}/\partial\tau_{1}=E[U''(C_{2})]E[\varepsilon]+\mathrm{cov}[U''(C_{2}),\varepsilon].$$

Finally, $E[\varepsilon]=0$ and thus the change in first-period consumption due to this change in the timing of taxes is given by

$$(14)\quad \frac{\partial C_{1}}{\partial\tau_{1}}=\frac{\mathrm{cov}[U''(C_{2}),\varepsilon]}{U''(C_{1})+E[U''(C_{2})]}.$$

**(e)** If $Y_{2}$ is not random then $\varepsilon=0$ always and thus the covariance in the numerator of equation (14) is 0. In addition, if utility is quadratic, then $U''(\bullet)$ is a constant and again the covariance is 0. In both cases, $\partial C_{1}/\partial\tau_{1}=0$ and thus first-period consumption does not change in response to the tax cut.

**(f)** In the case of $U'''(\bullet)>0$ we need to show that $\partial C_{1}/\partial\tau_{1}<0$. That is, we need to show that $C_{1}$ rises in response to the reduction in $\tau_{1}$. Intuitively, the higher is $\varepsilon$, the higher will be $C_{2}$. The individual simply consumes any extra random income in the second period. If $U'''(\bullet)>0$, then as $C_{2}$ rises so will $U''(C_{2})$, and thus it will be the case that $\mathrm{cov}[U''(C_{2}),\varepsilon]>0$. The denominator of equation (14) will be negative since $U''(\bullet)<0$ and thus $\partial C_{1}/\partial\tau_{1}<0$ as required. The intuition is that the change in the timing of taxes leaves the individual with the same expected after-tax lifetime income, but more of it comes with certainty in the first period. If the individual is undertaking precautionary saving - and if $U'''(\bullet)>0$ she is - the amount of such saving will be reduced and she will consume more in the first period.

## Problem 13.3

In the Barro tax-smoothing model in which output and the real interest rate are constant, the government finds it optimal to set taxes equal to a constant such that its budget constraint is satisfied with equality.

Thus the government will find it optimal to set taxes such that $T<G_{H}$. That is, during the war from time $0\leq t\leq \tau$, $T<G_{H}$ and so the government runs a deficit and its debt will be growing over time. The deficit, which equals the rate of change of debt, will be

$$(1)\quad \dot{D}(t)=G_{H}-T+rD(t)>0.$$

Even though the primary deficit, $G_{H}-T$, is constant, the total deficit will be rising over time since the government debt outstanding and thus interest payments on that debt, $rD(t)$, are rising.

At time $\tau$, government debt will be positive: $D(\tau)>0$. To satisfy its budget constraint at that time, taxes must have been set so that $T=G_{L}+rD(\tau)>G_{L}$. Thus for $t>\tau$, the budget will balance so that the deficit is zero and the debt will then be constant at its level as of time $\tau$. See the figures below.

![Figure 13-3](../images/chapter13/fig13-3-13-3-barro-two.png)

*The Barro tax-smoothing path: the left-hand panel shows purchases $G_{H}$ dropping to $G_{L}$ at time $\tau$ against the constant tax rate $T$; the right-hand panel shows debt $D$ rising while $G=G_{H}$ and constant after $\tau$.*

## Problem 13.4

**(a)** First, we will use dynamic programming (see Section 11.4, the Shapiro-Stiglitz model, for more information regarding this technique) to find an expression for the expected present value of the revenue the government must raise when $G=G_{H}$, denoted $V_{H}(\Delta t)$. This expression is given by

$$(1)\quad V_{H}(\Delta t)=\int_{t=0}^{\Delta t}e^{-rt}e^{-at}(G_{H}+rD)\mathrm{d}t+e^{-r\Delta t}[e^{-a\Delta t}V_{H}(\Delta t)+(1-e^{-a\Delta t})V_{L}(\Delta t)].$$

The first term on the right-hand side of (1) reflects the revenue the government must raise during the interval $(0,\Delta t)$. The probability that government spending is still high at time $t$ is $e^{-at}$, in which case the government must raise $G_{H}+rD$. The $e^{-rt}$ term discounts this using the constant interest rate, $r$. The second term reflects revenue needs after $\Delta t$. At time $\Delta t$, government purchases are still high with probability $e^{-a\Delta t}$, and have switched to being low with probability $(1-e^{-a\Delta t})$. $V_{H}$ and $V_{L}$ denote the expected present value of the revenue the government must raise in each case. And this is then discounted by the $e^{-r\Delta t}$ term.

The integral in (1) can be solved as follows:

$$(2)\quad \int_{t=0}^{\Delta t}e^{-(a+r)t}(G_{H}+rD)\mathrm{d}t=(G_{H}+rD)\left[\frac{-1}{a+r}e^{-(a+r)t}\right]_{t=0}^{\Delta t},$$

which simplifies to

$$(3)\quad \int_{t=0}^{\Delta t}e^{-(a+r)t}(G_{H}+rD)\mathrm{d}t=\frac{G_{H}+rD}{a+r}\left[1-e^{-(a+r)\Delta t}\right].$$

Substituting equation (3) into (1) yields

$$(4)\quad V_{H}(\Delta t)=\frac{G_{H}+rD}{a+r}[1-e^{-(a+r)\Delta t}]+e^{-(a+r)\Delta t}V_{H}(\Delta t)+e^{-r\Delta t}(1-e^{-a\Delta t})V_{L}(\Delta t),$$

and collecting terms in $V_{H}(\Delta t)$ gives us

$$(5)\quad V_{H}(\Delta t)[1-e^{-(a+r)\Delta t}]=\frac{G_{H}+rD}{a+r}[1-e^{-(a+r)\Delta t}]+e^{-r\Delta t}(1-e^{-a\Delta t})V_{L}(\Delta t),$$

or simply

$$(6)\quad V_{H}(\Delta t)=\frac{G_{H}+rD}{a+r}+\frac{e^{-r\Delta t}(1-e^{-a\Delta t})}{1-e^{-(a+r)\Delta t}}V_{L}(\Delta t).$$

As described in Section 11.4, we now take the limit of the expression in (6) as the interval of time goes to zero. This requires using l'Hopital's rule. The derivative with respect to $\Delta t$ of the numerator of the second term on the right-hand side of (6) is $-re^{-r\Delta t}+(a+r)e^{-(a+r)\Delta t}$. The limit of this as $\Delta t\to 0$ is $a$. The derivative of the denominator of that same term is $(a+r)e^{-(a+r)\Delta t}$ which goes to $(a+r)$ as $\Delta t\to 0$. Thus, as $\Delta t\to 0$, we have

$$(7)\quad V_{H}=\frac{G_{H}+rD}{a+r}+\frac{a}{a+r}V_{L}=\frac{G_{H}+rD+aV_{L}}{a+r}.$$

Rearranging (7) gives an expression that can be interpreted as an asset-pricing condition:

$$(8)\quad rV_{H}=(G_{H}+rD)-a(V_{H}-V_{L}).$$

Similar analysis to the above would yield the following expression for $V_{L}$, the expected present value of the revenue the government must raise when $G=G_{L}$:

$$(9)\quad rV_{L}=(G_{L}+rD)-b(V_{L}-V_{H}),$$

or

$$(10)\quad V_{L}=\frac{G_{L}+rD+bV_{H}}{b+r}.$$

We can now solve (7) and (10) for $V_{H}$ and $V_{L}$. Substituting equation (7) into equation (9) yields

$$(11)\quad rV_{L}=G_{L}+rD-b\left[V_{L}-\frac{G_{H}+rD+aV_{L}}{a+r}\right]=G_{L}+rD-b\left(\frac{rV_{L}-G_{H}-rD}{a+r}\right).$$

Collecting the terms in $V_{L}$ yields

$$(12)\quad \left(r+\frac{br}{a+r}\right)V_{L}=G_{L}+rD+\frac{b}{a+r}(G_{H}+rD),$$

which simplifies to

$$(13)\quad \left[\frac{r(a+b+r)}{a+r}\right]V_{L}=G_{L}+\frac{b}{a+r}G_{H}+\frac{r(a+b+r)}{a+r}D,$$

and thus we have

$$(14)\quad V_{L}=\frac{(a+r)G_{L}+bG_{H}}{r(a+b+r)}+D.$$

Substituting (14) into (7) yields

$$(15)\quad V_{H}=\frac{G_{H}+rD+a\left[\frac{(a+r)G_{L}+bG_{H}}{r(a+b+r)}+D\right]}{a+r},$$

which implies

$$(16)\quad V_{H}=\frac{aG_{L}}{r(a+b+r)}+\frac{[r(a+b+r)+ab]G_{H}}{(a+r)r(a+b+r)}+D.$$

Note that $r(a+b+r)+ab=br+r(a+r)+ab=b(a+r)+r(a+r)=(a+r)(b+r)$, and so

$$(17)\quad V_{H}=\frac{aG_{L}+(b+r)G_{H}}{r(a+b+r)}+D.$$

Equations (14) and (17) give the expected present value of the revenue the government must raise as a function of its expenditures, the amount of debt outstanding, and the parameters of the model. With quadratic distortion costs and constant output, the optimal policy is for taxes to be expected to be constant also. Thus, when government spending is high, the government expects to impose a tax, $T_{H}$, such that

$$(18)\quad \int_{t=0}^{\infty}e^{-rt}T_{H}\mathrm{d}t=V_{H}.$$

Solving the integral and using equation (17) for $V_{H}$ yields

$$(19)\quad \frac{1}{r}T_{H}=\frac{aG_{L}+(b+r)G_{H}}{r(a+b+r)}+D,$$

or simply

$$(20)\quad T_{H}=\frac{aG_{L}+(b+r)G_{H}}{a+b+r}+rD.$$

Similar analysis would show that when $G=G_{L}$, the government sets taxes, $T_{L}$, equal to

$$(21)\quad T_{L}=\frac{(a+r)G_{L}+bG_{H}}{a+b+r}+rD.$$

**(b)** From equations (20) and (21) we can see that the path of taxes during an interval in which $G$ is constant is driven by the path of outstanding debt, $D$. In general, the change in debt - or the budget deficit - is given by

$$(22)\quad \dot{D}=G-T+rD.$$

From equation (20), the path of taxes during an interval in which $G$ equals $G_{H}$ is given by

$$(23)\quad \dot{T}_{H}=r\dot{D}=r(G_{H}-T_{H}+rD).$$

Substituting equation (20) for $T_{H}$ into equation (23) yields

$$(24)\quad \dot{T}_{H}=r\left[G_{H}-\left(\frac{aG_{L}+(b+r)G_{H}}{a+b+r}+rD\right)+rD\right],$$

which simplifies to

$$(25)\quad \dot{T}_{H}=r\left[\frac{(a+b+r)G_{H}-aG_{L}-(b+r)G_{H}}{a+b+r}\right],$$

or

$$(26)\quad \dot{T}_{H}=\frac{ar(G_{H}-G_{L})}{a+b+r}>0.$$

As long as $G$ equals $G_{H}$, the government runs a deficit and taxes are thus increasing over time because of the increased interest on the outstanding debt. Intuitively, the government knows there is a probability that its expenditures will fall in the future and so it runs a deficit to smooth taxes over time.

At the moment that $G$ falls to $G_{L}$, taxes will drop from $T_{H}$ to $T_{L}$. The path of taxes when $G$ equals $G_{L}$ is again driven by the path of outstanding debt, so that

$$(27)\quad \dot{T}_{L}=r\dot{D}=r(G_{L}-T_{L}+rD).$$

Substituting equation (21) for $T_{L}$ yields

$$(28)\quad \dot{T}_{L}=r\left[G_{L}-\left(\frac{(a+r)G_{L}+bG_{H}}{a+b+r}+rD\right)+rD\right],$$

which simplifies to

$$(29)\quad \dot{T}_{L}=r\left[\frac{(a+b+r)G_{L}-bG_{H}-(a+r)G_{L}}{a+b+r}\right],$$

or

$$(30)\quad \dot{T}_{L}=\frac{br(G_{L}-G_{H})}{a+b+r}<0.$$

As long as $G$ equals $G_{L}$, the government runs a surplus and taxes are thus decreasing over time because of the decreased interest on the outstanding debt. Intuitively, the government knows there is a probability that its expenditures will rise in the future and so it runs a surplus to smooth taxes over time.

## Problem 13.5

It is true that the model has an implication about the long run that is clearly incorrect and undesirable. But as with all models, we need to look at whether this is important for the issues the model was meant to address. This implication about the long run does not mean that the model does not provide a good approximation to actual and/or optimal fiscal policy in the short and medium terms.

The motive for studying tax smoothing is to examine its implications for the behavior of deficits over short and moderate time frames. And in fact, the model does provide interesting implications for the behavior of deficits during such short-run phenomena as wars and recessions. The simplifying assumptions that give rise to the result that the tax rate is a random walk - and thus that the tax rate would eventually exceed 100 percent or become negative - should only be considered problematic if they cause the model to give incorrect answers to the questions it was meant to address.

## Problem 13.6

If everyone votes truthfully in each two-way contest, policy A would beat policy B by a vote of two to one and policy B would beat policy C by a vote of two to one. If society's preferences exhibited transitivity we would then expect policy A should beat policy C. But instead policy C would defeat policy A by a vote of two to one.

Thus the order of the pairwise voting would determine the outcome. If policies A and B were voted on first, C would be the eventual winner whereas, for example, if policies B and C were voted on first, A would be the eventual winner. Thus the voting choice essentially reverts back to the choice of agenda.

Also note that this provides for the incentive not to vote truthfully. For example, consider Voter 2. If the first vote is between policies B and C and Voter 2 votes truthfully (as do the other voters), then A - Voter 2's least-desired outcome - would be the eventual winner. If, however, Voter 2 casts her ballot for policy C in the first vote then C wins that vote and goes on to beat A in the second vote. Thus Voter 2 winds up better off with her second-best alternative by misrepresenting her preferences in that first vote.

## Problem 13.7

Since the real interest rate is assumed to be zero, the period-1 policymaker has no interest payments on the initial debt, $D_{0}$. Thus the period-1 budget constraint remains

$$(1)\quad M_{1}+N_{1}=W+D,$$

where $W$ is the economy's endowment and $D$ is the amount of debt the period-1 policymaker issues. In period 2, the policymaker must now pay off the initial debt, $D_{0}$, plus whatever was borrowed in the first period. Thus the period-2 constraint is

$$(2)\quad M_{2}+N_{2}=W-(D+D_{0}).$$

As explained in the text, the period-2 policymaker simply devotes all available resources, which are now given by $W-(D+D_{0})$, to the type of government purchases preferred by the period-2 median voter.

Consider the first period and assume the period-1 median voter has $\alpha=1$. Her expected utility, denoted $E[V]$, as a function of $D$ is given by

$$(3)\quad E[V]=U(W+D)+\pi U(W-(D+D_{0}))+(1-\pi)U(0).$$

The first term on the right-hand side of (3) reflects the fact that with $\alpha=1$ for the median voter, the period-1 policymaker chooses $M_{1}=W+D$ and $N_{1}=0$ and thus receives utility $U(W+D)$. With probability $\pi$, the period-2 median voter has $\alpha=1$ and devotes all available resources, $W-(D+D_{0})$, to military goods giving utility $U(W-(D+D_{0}))$ to the period-1 policymaker. Finally, with probability $(1-\pi)$, the period-2 median voter has $\alpha=0$ and so all available resources are devoted to non-military goods giving $U(0)$ to the period-1 policymaker.

The first-order condition for the period-1 policymaker's choice of $D$ is

$$(4)\quad U'(W+D)-\pi U'(W-(D+D_{0}))=0.$$

To see how the first-period deficit, $D=M_{1}+N_{1}-W$, responds to a change in $D_{0}$, implicitly differentiate equation (4) with respect to $D_{0}$ to obtain

$$(5)\quad U''(W+D)\frac{\partial D}{\partial D_{0}}-\pi U''(W-(D+D_{0}))\left(-\frac{\partial D}{\partial D_{0}}-1\right)=0.$$

Collecting the terms in $\partial D/\partial D_{0}$ gives us

$$(6)\quad \left[U''(W+D)+\pi U''(W-(D+D_{0}))\right]\frac{\partial D}{\partial D_{0}}=-\pi U''(W-(D+D_{0})),$$

and thus

$$(7)\quad \frac{\partial D}{\partial D_{0}}=\frac{-\pi U''(W-(D+D_{0}))}{U''(W+D)+\pi U''(W-(D+D_{0}))}.$$

Since $U''(\bullet)<0$ and $\pi$ is between zero and one, we can see that $-1<\partial D/\partial D_{0}<0$.

Similar analysis for the case in which the period-1 median voter has $\alpha=0$ would yield the following expression for the change in the first-period deficit due to a change in $D_{0}$:

$$(8)\quad \frac{\partial D}{\partial D_{0}}=\frac{-(1-\pi)U''(W-(D+D_{0}))}{U''(W+D)+(1-\pi)U''(W-(D+D_{0}))},$$

and so again we have $-1<\partial D/\partial D_{0}<0$.

Thus an increase in initial debt reduces the period-1 deficit; that is, it reduces borrowing by the first-period policymaker. An increase in debt, all else equal, reduces the resources available to the period-2 policymaker since she is the one that must pay off this initial debt. In this model, the reason there are deficits is that there is a positive probability that the period-2 policymaker will devote the economy's resources to an activity that, in the view of the period-1 policymaker, simply wastes resources. The period-1 policymaker therefore has an incentive to reduce resources available in the second period by transferring resources from the second period to the first period by borrowing.

There is, however, also a chance that the period-2 policymaker will share the same preferences as the period-1 policymaker and devote all resources to the same type of purchases. But since an increase in initial debt reduces the resources available in period two, it reduces the amount the period-2 policymaker can purchase and thus increases the marginal utility of purchases in the second period. Since it is optimal to smooth purchases over time this would mean that the period-1 policymaker would have incentive to transfer resources to the second period to the extent that it is possible that the period-2 policymaker shares the same preferences. And this competing incentive increases as initial debt increases. Thus the period-1 policymaker borrows less the higher is the initial level of debt.

## Problem 13.8

**(a)** Consider an individual with $\alpha=1$; that is, someone who prefers military goods. In period one, with probability $\pi$ the median voter also has $\alpha=1$ and so the policymaker purchases all military goods giving the individual utility of $U(W+D)$. With probability $(1-\pi)$, the median voter has $\alpha=0$ resulting in the purchase of all non-military goods giving the individual $U(0)$.

Similarly in period two, with probability $\pi$ the median voter has $\alpha=1$ and so the policymaker devotes all available resources, $W-D$, to military goods giving utility of $U(W-D)$ to the $\alpha=1$ individual. With probability $(1-\pi)$, the median voter has $\alpha=0$ resulting in the purchase of all non-military goods giving the individual $U(0)$.

Thus the individual with $\alpha=1$ has expected utility, denoted $E[V]$, given by

$$(1)\quad E[V]=\pi U(W+D)+(1-\pi)U(0)+\pi U(W-D)+(1-\pi)U(0).$$

**(b)** The first-order condition for this individual's most preferred value of $D$ is

$$(2)\quad \frac{\partial E[V]}{\partial D}=\pi U'(W+D)+\pi U'(W-D)(-1)=0,$$

or

$$(3)\quad U'(W+D)=U'(W-D).$$

With a well-behaved utility function, for example with $U''(\bullet)<0$ everywhere, this implies

$$(4)\quad W+D=W-D,$$

and thus implies

$$(5)\quad D=0.$$

The individual prefers a balanced budget so that no debt is issued.

**(c)** Similarly for someone with $\alpha=0$ - someone who prefers all non-military goods - expected utility is given by

$$(6)\quad E[V]=\pi U(0)+(1-\pi)U(W+D)+\pi U(0)+(1-\pi)U(W-D).$$

The first-order condition is given by

$$(7)\quad \frac{\partial E[V]}{\partial D}=(1-\pi)U'(W+D)+(1-\pi)U'(W-D)(-1)=0,$$

or

$$(8)\quad U'(W+D)=U'(W-D),$$

and thus, again, this implies

$$(9)\quad D=0.$$

**(d)** Since all voters prefer $D=0$, so does the median voter and thus the policymaker will pursue a balanced budget policy and not issue any debt.

**(e)** A balanced-budget requirement forces $D=0$ for everyone. Without a requirement, the period-1 policymaker would choose $D$ freely. Thus it is possible that an $\alpha=0$ individual would choose a different $D$ than an $\alpha=1$ individual; in fact, unless $\pi=1/2$, they definitely would choose different values of $D$. Thus, answering part (d) does not answer the question of whether individuals will support a balanced-budget requirement.

## Problem 13.9

**(a)** Since $\alpha=1$, the period-1 median voter - who controls policy in both periods one and two - purchases all military goods in those two periods giving utility of $U(W+D_{1})$ in the first period and $U(W+D_{2})$ in the second period, where $D_{i}$ represents the amount of debt issued in period $i$. In the third period, with probability $\pi$ the period-3 median voter has $\alpha=1$ and devotes all available resources, $W-D_{1}-D_{2}$, to military purchases giving utility of $U(W-D_{1}-D_{2})$ to the $\alpha=1$ individual. With probability $(1-\pi)$, the period-3 median voter purchases all non-military goods giving utility of $U(0)$ to the $\alpha=1$ individual. Thus expected utility for someone with $\alpha=1$, denoted $E[V]$, is

$$(1)\quad E[V]=U(W+D_{1})+U(W+D_{2})+\pi U(W-D_{1}-D_{2})+(1-\pi)U(0).$$

The period-1 median voter chooses $D_{1}$ and $D_{2}$. The first-order conditions are

$$(2)\quad \frac{\partial E[V]}{\partial D_{1}}=U'(W+D_{1})-\pi U'(W-D_{1}-D_{2})=0,$$

and

$$(3)\quad \frac{\partial E[V]}{\partial D_{2}}=U'(W+D_{2})-\pi U'(W-D_{1}-D_{2})=0.$$

Equations (2) and (3) imply

$$(4)\quad U'(W+D_{1})=U'(W-D_{2}).$$

With $U''(\bullet)<0$ everywhere, this implies

$$(5)\quad W+D_{1}=W+D_{2},$$

and so

$$(6)\quad D_{1}=D_{2}.$$

Thus the policymaker issues the same amount of debt in each of the first two periods and so purchases in each of the first two periods, $M_{1}=W+D_{1}$ and $M_{2}=W+D_{2}$, must also be equal.

**(b)** To see the way in which the amount of debt issued in period two, $D_{2}$, varies with $\pi$ we can implicitly differentiate the first-order condition given by equation (3) with respect to $\pi$. Note that we are treating $D_{1}$ as given since we are assuming that the change in $\pi$ occurs after period one and thus after $D_{1}$ has been chosen. We have

$$(7)\quad U''(W+D_{2})\frac{\partial D_{2}}{\partial\pi}+(-1)U'(W-D_{1}-D_{2})+(-\pi)U''(W-D_{1}-D_{2})\left(-\frac{\partial D_{2}}{\partial\pi}\right)=0.$$

Collecting the terms in $\partial D_{2}/\partial\pi$ gives us

$$(8)\quad \left[U''(W+D_{2})+\pi U''(W-D_{1}-D_{2})\right]\frac{\partial D_{2}}{\partial\pi}=U'(W-D_{1}-D_{2}),$$

and thus

$$(9)\quad \frac{\partial D_{2}}{\partial\pi}=\frac{U'(W-D_{1}-D_{2})}{U''(W+D_{2})+\pi U''(W-D_{1}-D_{2})}<0,$$

since $U'(\bullet)>0$ and $U''(\bullet)<0$. Thus a fall in $\pi$ increases $D_{2}$. Thus the policymaker issues more debt and increases purchases in period two after the news that it is less likely that the period-3 median voter also prefers military goods. Intuitively, since it is now more likely that the period-3 median voter will prefer non-military goods, which the period-1 median voter deems wasteful, the period-1 median voter transfers more resources from the third period to the second period by borrowing more and devotes the additional resources with certainty to the type of good she prefers.

## Problem 13.10

**(a)** The period-2 policymaker's objective function is

$$(1)\quad F_{2}=U+\alpha_{2}[V(G_{1})+V(G_{2})].$$

Substituting for private utility, $U=W-C(T_{1})-C(T_{2})$, and using the fact that taxes in period two must equal government consumption plus debt, $T_{2}=G_{2}+D$, gives us

$$(2)\quad F_{2}=W-C(T_{1})-C(G_{2}+D)+\alpha_{2}[V(G_{1})+V(G_{2})].$$

The period-2 policymaker takes $W$, $T_{1}$, and $D$ as given and thus the first-order condition is

$$(3)\quad \frac{\partial F_{2}}{\partial G_{2}}=-C'(G_{2}+D)+\alpha_{2}V'(G_{2})=0.$$

**(b)** Implicitly differentiating equation (3) with respect to $D$ yields

$$(4)\quad -C''(G_{2}+D)\left[\frac{\partial G_{2}}{\partial D}+1\right]+\alpha_{2}V''(G_{2})\frac{\partial G_{2}}{\partial D}=0,$$

or

$$(5)\quad \left[\alpha_{2}V''(G_{2})-C''(G_{2}+D)\right]\frac{\partial G_{2}}{\partial D}=C''(G_{2}+D).$$

This implies

$$(6)\quad \frac{\partial G_{2}}{\partial D}=\frac{C''(G_{2}+D)}{\alpha_{2}V''(G_{2})-C''(G_{2}+D)}<0,$$

since $C''(\bullet)>0$ and $V''(\bullet)<0$. Thus an increase in debt reduces the period-2 policymaker's choice of government consumption.

**(c)** The period-1 policymaker's objective function, substituting for private utility, is

$$(7)\quad F_{1}=W-C(T_{1})-C(T_{2})+\alpha_{1}[V(G_{1})+V(G_{2})].$$

Note that $G_{2}$ is a function of $D$ or $G_{2}=G_{2}(D)$, and that since $D=G_{1}-T_{1}$ we can write $T_{1}=G_{1}-D$. In addition, $T_{2}=G_{2}+D$. Thus (7) becomes

$$(8)\quad F_{1}=W-C(G_{1}-D)-C(G_{2}(D)+D)+\alpha_{1}[V(G_{1})+V(G_{2}(D))].$$

The first-order conditions for the choices of $G_{1}$ and $D$ are

$$(9)\quad \frac{\partial F_{1}}{\partial G_{1}}=-C'(G_{1}-D)+\alpha_{1}V'(G_{1})=0,$$

and

$$(10)\quad \frac{\partial F_{1}}{\partial D}=-C'(G_{1}-D)(-1)-C'(G_{2}(D)+D)[G_{2}'(D)+1]+\alpha_{1}V'(G_{2}(D))G_{2}'(D)=0.$$

**(d)** Solving equation (3) for $V'(G_{2}(D))$ gives us

$$(11)\quad V'(G_{2}(D))=\frac{C'(G_{2}(D)+D)}{\alpha_{2}}.$$

Substituting equation (11) into equation (10) yields

$$(12)\quad C'(G_{1}-D)-C'(G_{2}(D)+D)[G_{2}'(D)+1]+\frac{\alpha_{1}}{\alpha_{2}}C'(G_{2}(D)+D)G_{2}'(D)=0,$$

which can be rewritten as

$$(13)\quad C'(G_{1}-D)-C'(G_{2}(D)+D)=C'(G_{2}(D)+D)G_{2}'(D)-\frac{\alpha_{1}}{\alpha_{2}}C'(G_{2}(D)+D)G_{2}'(D).$$

Collecting terms on the right-hand side of (13) gives us

$$(14)\quad C'(G_{1}-D)-C'(G_{2}(D)+D)=C'(G_{2}(D)+D)G_{2}'(D)\left(1-\frac{\alpha_{1}}{\alpha_{2}}\right).$$

As shown in part (b), $G_{2}'(D)<0$ and since $C'(\bullet)>0$, then if $\alpha_{1}<\alpha_{2}$, the right-hand side of (14) is negative. Thus

$$(15)\quad C'(G_{1}-D)-C'(G_{2}(D)+D)<0,$$

or

$$(16)\quad C'(G_{1}-D)<C'(G_{2}(D)+D).$$

Since $C''(\bullet)>0$ this implies

$$(17)\quad G_{1}-D<G_{2}(D)+D.$$

Since $D=G_{1}-T_{1}$ or $T_{1}=G_{1}-D$ and $T_{2}=G_{2}(D)+D$, this is equivalent to

$$(18)\quad T_{1}<T_{2}.$$

Intuitively, if $\alpha_{1}<\alpha_{2}$ this means the period-1 policymaker values government consumption less than the period-2 policymaker. Thus the period-1 policymaker attempts to "enforce discipline" on the period-2 policymaker. The lower-$\alpha$ policymaker in period one keeps taxes low and thus passes along a relatively higher level of $D$ to force the period-2 policymaker to choose a lower level of government consumption.

**(e)** Not necessarily. If $\alpha_{1}<\alpha_{2}$, the period-1 policymaker will choose a lower level of government purchases than the period-2 policymaker. To see this, substitute equations (3) and (9) into the first-order condition given by (10):

$$(19)\quad \alpha_{1}V'(G_{1})-\alpha_{2}V'(G_{2}(D))[G_{2}'(D)+1]+\alpha_{1}V'(G_{2}(D))G_{2}'(D)=0,$$

which can be rewritten as

$$(20)\quad \alpha_{1}V'(G_{1})=V'(G_{2}(D))[-\alpha_{1}G_{2}'(D)+\alpha_{2}(G_{2}'(D)+1)],$$

which implies

$$(21)\quad \frac{V'(G_{1})}{V'(G_{2}(D))}=\frac{\alpha_{2}}{\alpha_{1}}+\left(\frac{\alpha_{2}-\alpha_{1}}{\alpha_{1}}\right)G_{2}'(D).$$

Adding and subtracting $(\alpha_{2}-\alpha_{1})/\alpha_{1}$ from the right-hand side of (21) yields

$$(22)\quad \frac{V'(G_{1})}{V'(G_{2}(D))}=\frac{\alpha_{2}}{\alpha_{1}}-\frac{\alpha_{2}-\alpha_{1}}{\alpha_{1}}+\left(\frac{\alpha_{2}-\alpha_{1}}{\alpha_{1}}\right)[G_{2}'(D)+1],$$

or simply

$$(23)\quad \frac{V'(G_{1})}{V'(G_{2}(D))}=1+\left(\frac{\alpha_{2}-\alpha_{1}}{\alpha_{1}}\right)[G_{2}'(D)+1].$$

From equation (6), we can see that $G_{2}'(D)>-1$ or $G_{2}'(D)+1>0$. In addition, our assumption is that $\alpha_{2}-\alpha_{1}>0$. Thus

$$(24)\quad \frac{V'(G_{1})}{V'(G_{2}(D))}>1,$$

or $V'(G_{1})>V'(G_{2}(D))$. Since $V'(\bullet)<0$, this implies $G_{1}<G_{2}(D)$. Thus, not only does the period-1 policymaker choose a lower level of taxes, she also chooses a lower level of government consumption than the period-2 policymaker. Thus $D=G_{1}-T_{1}=T_{2}-G_{2}$ can be either positive or negative.

## Problem 13.11

**(a)** As $T$, the amount of taxes that reform requires, falls then $V'(X)$ at $X=A$ also falls since

$$(1)\quad V'(X=A)=\frac{[B-(W-T)]-2A}{B-A},$$

and we have

$$(2)\quad \frac{\partial V'(X=A)}{\partial T}=\frac{1}{B-A}>0.$$

In the case in which $V'(X)$ at $X=A$ was already negative, it is now more negative and there is no effect on workers' offer or the probability of reform. Workers continue to offer $X^{*}=A$ and the probability of reform, $P(X^{*})$, continues to equal one.

If initially $V'(X)$ at $X=A$ was positive and the change in $T$ is small enough, $V'(X=A)$ will still be positive. In this case, from equation (13.37) in the text, workers' offer is

$$(3)\quad X^{*}=\frac{B-(W-T)}{2},$$

and so

$$(4)\quad \frac{\partial X^{*}}{\partial T}=\frac{1}{2}>0.$$

Thus a fall in $T$ reduces workers' offer. From equation (13.38) in the text, the probability of reform is

$$(5)\quad P(X^{*})=\frac{B+(W-T)}{2(B-A)},$$

and so

$$(6)\quad \frac{\partial P(X^{*})}{\partial T}=\frac{-1}{2(B-A)}<0.$$

The fall in $T$ increases the probability of reform in this case.

Finally, if $V'(X)$ at $X=A$ was initially positive and the change in $T$ is large enough, it will become negative. In this case, workers' offer will now be $X^{*}=A$ and reform will now occur with certainty.

**(b)** An increase in $B$, the upper bound on capitalists' pre-tax payoff from reform, means that $V'(X)$ at $X=A$ also increases since

$$(7)\quad \frac{\partial V'(X=A)}{\partial B}=\frac{(B-A)-[B-(W-T)]+2A}{(B-A)^{2}}=\frac{(W-T)+A}{(B-A)^{2}}>0.$$

Thus, if initially $V'(X)$ at $X=A$ was positive, it still will be. Workers' offer continues to be given by equation (3) and

$$(8)\quad \frac{\partial X^{*}}{\partial B}=\frac{1}{2}>0.$$

Thus workers' offer increases. That is, with an increase in the upper bound on capitalists' payoff, workers ask capitalists to pay a greater share of the costs of reform. Using equation (5) we have

$$(9)\quad \frac{\partial P(X^{*})}{\partial B}=\frac{2(B-A)-[B+(W-T)]2}{4(B-A)^{2}}=\frac{-[A+(W-T)]}{2(B-A)^{2}}<0.$$

The increase in $B$ causes the probability of reform to fall.

If initially $V'(X)$ at $X=A$ was negative and the rise in $B$ is small enough, it will continue to be negative. There will be no effect on workers' offer, which continues to be $X^{*}=A$, or on the probability of reform, which continues to be one. If, however, the rise in $B$ is large enough, $V'(X)$ at $X=A$ becomes positive in which case workers' offer will now be greater than $A$ and the probability of reform will fall below one.

**(c)** An upward shift in the distribution of capitalists' payoff - an equal increase in $A$ and $B$ - means that $V'(X)$ at the new $X=A'$ will be lower than $V(X)$ at the original $X=A$. We can see this since

$$(10)\quad V'(X=A)=\frac{[B-(W-T)]-2A}{B-A}.$$

An equal increase in $A$ and $B$ leaves the denominator unchanged and reduces the numerator.

In the case in which $V'(X)$ at $X=A$ was negative, it is now more negative at the new $X=A'$. Thus workers' offer rises and equals the new $A'$ and the probability of reform continues to be one.

If initially $V'(X)$ at $X=A$ was positive and the change in $A$ and $B$ is small enough, $V'(X)$ will still be positive at the new $X=A'$. Note that $A$ does not enter workers' offer here and so we need only examine the derivative of $X^{*}$ with respect to $B$:

$$(11)\quad \frac{\partial X^{*}}{\partial B}=\frac{1}{2}>0.$$

Hence workers' offer rises proportionately less than $B$ (or $A$). From equation (5) which gives the probability of reform, we can see that the probability of reform increases since the numerator rises whereas the denominator is unchanged.

Finally, if $V'(X)$ at $X=A$ was positive and the change in $A$ and $B$ is large enough, $V'(X)$ at the new $X=A'$ will be negative. Thus workers' offer will equal the new $A'$ and the probability of reform becomes one.

## Problem 13.12

**(a)** If the capitalists accept the workers' proposal and reform occurs, their payoff is $\pi-X$. If they reject the proposal, their payoff is now $-C$, $C\ge 0$, rather than zero. They therefore accept when $\pi-X>-C$, or $\pi>X-C$. Since $\pi$ is distributed uniformly on $[A,B]$, this probability is

$$(1)\quad P(X)=\begin{cases}1 & \text{if } X-C\le A \text{ or } X\le A+C\\ \frac{B-(X-C)}{B-A} & \text{if } A<X-C<B \text{ or } A+C<X<B+C\\ 0 & \text{if } X-C\ge B \text{ or } X\ge B+C,\end{cases}$$

where we have used the fact that for $A+C<X<B+C$, $P(X)=P(\pi>X-C)=1-P(\pi<X-C)$ which in turns equals $1-[(X-C)-A]/(B-A)$ or simply $[B-(X-C)]/(B-A)$.

The workers receive $(W-T)+X$ if their proposal is accepted and $-C$ if it is rejected. Their expected payoff, $V(X)$, therefore equals $P(X)[(W-T)+X]+[1-P(X)](-C)$. Using equation (1), this equals

$$(2)\quad V(X)=\begin{cases}(W-T)+X & \text{if } X\le A+C\\ \frac{[B-(X-C)][(W-T)+X+F]}{B-A}+\left[1-\frac{B-(X-C)}{B-A}\right](-C) & \text{if } A+C<X<B+C\\ -C & \text{if } X\ge B+C.\end{cases}$$

As in the model in the text, there are two possibilities. First, the workers may choose a value of $X$ in the interior of $[A+C,B+C]$ so that the probability of the capitalists accepting the proposal is strictly between zero and one. Second, the workers may make the least-generous proposal that they know will be accepted for sure, which is $X=A+C$.

Using equation (2) to find the derivative of $V(X)$ with respect to $X$ for $A+C<X<B+C$ yields

$$(3)\quad V'(X)=\frac{B-(W-T)-2X-C+C}{B-A}=\frac{[B-(W-T)]-2X}{B-A}.$$

Note that $V''(X)$ is negative over the whole range we are considering. Thus if $V'(X)$ is negative at $X=A+C$, it is negative over all $[A+C,B+C]$. In this case, workers propose $X=A+C$, the least-generous proposal they know will be accepted for sure. This occurs when $V'(X=A+C)<0$ or when $[B-(W-T)]-2(A+C)<0$.

The alternative is for $V'(X)$ to be positive at $X=A+C$. In this case, the optimum is interior to the interval $[A+C,B+C]$ and is defined by $V'(X)=0$. From equation (3), this occurs when $[B-(W-T)]-2X=0$. Thus, analogous to equation (13.37) in the text, we have

$$(4)\quad X^{*}=\begin{cases}A+C & \text{if } [B-(W-T)]-2(A+C)\le 0\\ \frac{B-(W-T)}{2} & \text{if } [B-(W-T)]-2(A+C)>0.\end{cases}$$

Thus, using equation (1) and substituting for $X^{*}$, we have the following expression for the equilibrium probability that the proposal is accepted:

$$(5)\quad P(X^{*})=\begin{cases}1 & \text{if } [B-(W-T)]-2(A+C)\le 0\\ \frac{B+(W-T)+2C}{B-A} & \text{if } [B-(W-T)]-2(A+C)>0.\end{cases}$$

Equation (5) is analogous to equation (13.38) in the text.

**(b)** If, in equilibrium, $V'(X)$ at $X=A+C$ is less than or equal to zero, then workers offer $X^{*}=A+C$ and $P(X^{*})=1$. In this case, workers get $(W-T)+(A+C)$ and capitalists expected payoff is $E[\pi]-(A+C)$. Thus social welfare, $SW(X^{*})$, is given by

$$(6)\quad SW(X^{*})=(W-T)+(A+C)+E[\pi]-(A+C)=(W-T)+E[\pi].$$

Since $\pi$ is distributed uniformly on $[A,B]$, $E[\pi]=(A+B)/2$ and thus

$$(7)\quad SW(X^{*})=(W-T)+(A+B)/2.$$

From equation (3), we can see that $V'(X)$ evaluated at $X=A+C$ is decreasing in $C$. Thus if $V'(X)$ is negative initially, it still will be after an increase in $C$ and social welfare will remain unchanged as reform still occurs with probability one. Social welfare is higher with reform than without and so initially if $V'(X)$ at $X=A+C$ is positive and the increase in $C$ is large enough, it becomes negative at the new $X=A+C'$. The reform now occurs with certainty and social welfare is therefore higher.

Finally, if $V'(X)$ at $X=C$ was initially positive and the rise in $C$ is small enough, $V'(X)$ at the new $X=A+C'$ will still be positive. We need to determine equilibrium social welfare in this case and the change in equilibrium social welfare due to a change in $C$.

For workers, the expected payoff, denoted $V(X^{*})$, equals the probability of acceptance times the payoff from acceptance plus the probability of rejection - which is one minus the probability of acceptance - times the payoff from rejection, or from equation (2),

$$(8)\quad V(X^{*})=\frac{[B-(X^{*}-C)][(W-T)+X^{*}]}{B-A}+\left[1-\frac{B-(X^{*}-C)}{B-A}\right](-C),$$

which can be rewritten as

$$(9)\quad V(X^{*})=\frac{[B-(X^{*}-C)](W-T)}{B-A}+\frac{[B-(X^{*}-C)]X^{*}}{B-A}+\frac{[A-(X^{*}-C)]C}{B-A}.$$

For capitalists, if $\pi$ turns out to be less than $X^{*}-C$, they reject the proposal and receive $-C$. If $\pi$ turns out to be greater than $X^{*}-C$, they accept the proposal and receive $\pi-X^{*}$. Since $\pi$ is distributed uniformly on $[A,B]$, the probability density function of $\pi$ over that interval is $f(\pi)=1/(B-A)$. Thus, capitalists' expected payoff, denoted $K(X^{*})$, is given by

$$(10)\quad K(X^{*})=\int_{\pi=A}^{X^{*}-C}\frac{-C}{B-A}\mathrm{d}\pi+\int_{\pi=X^{*}-C}^{B}\frac{\pi-X^{*}}{B-A}\mathrm{d}\pi.$$

The first integral on the right-hand side of equation (10) is given by

$$(11)\quad \int_{\pi=A}^{X^{*}-C}\frac{-C}{B-A}\mathrm{d}\pi=\frac{-C[(X^{*}-C)-A]}{B-A}=\frac{[A-(X^{*}-C)]C}{B-A}.$$

The second integral on the right-hand side of (10) is given by

$$(12)\quad \int_{\pi=X^{*}-C}^{B}\frac{\pi-X^{*}}{B-A}\mathrm{d}\pi=\frac{1}{B-A}\left[\frac{1}{2}\pi^{2}-X^{*}\pi\right]_{\pi=X^{*}-C}^{B},$$

or

$$(13)\quad \int_{\pi=X^{*}-C}^{B}\frac{\pi-X^{*}}{B-A}\mathrm{d}\pi=\frac{1}{B-A}\left[\frac{1}{2}B^{2}-BX^{*}-\frac{1}{2}(X^{*}-C)^{2}+(X^{*}-C)X^{*}\right],$$

which can be factored as follows:

$$(14)\quad \int_{\pi=X^{*}-C}^{B}\frac{\pi-X^{*}}{B-A}\mathrm{d}\pi=\frac{1}{2(B-A)}\left[B^{2}-(X^{*}-C)^{2}\right]-\frac{1}{B-A}[B-(X^{*}-C)]X^{*}.$$

Social welfare, which is the sum of the expected payoffs of workers and capitalists, can be obtained by adding equations (9), (11), and (14):

$$(15)\quad SW(X^{*})=\frac{[B-(X^{*}-C)](W-T)}{B-A}+2\frac{[A-(X^{*}-C)]C}{B-A}+\frac{[B^{2}-(X^{*}-C)^{2}]}{2(B-A)}.$$

Since $X^{*}$ does not depend on $C$ - see equation (4) - the change in equilibrium social welfare due to a change in the cost of a crisis, $C$, is

$$(16)\quad \frac{\partial SW(X^{*})}{\partial C}=\frac{(W-T)+2A-2X^{*}+4C}{B-A}+\frac{2X^{*}-2C}{2(B-A)}=\frac{2(W-T)+4A+6C-2X^{*}}{2(B-A)}.$$

Substituting for $X^{*}=[B-(W-T)]/2$ gives us

$$(17)\quad \frac{\partial SW(X^{*})}{\partial C}=\frac{2(W-T)+4A+6C-B+(W-T)}{2(B-A)}=\frac{3(W-T)+4A+6C-B}{2(B-A)}.$$

Thus, depending on the magnitude of $B$ relative to $3(W-T)+4A+6C$, an increase in the cost of a crisis can, but does not necessarily, increase social welfare. So, for example, a high value of $B$ - the upper bound on capitalists' pre-tax payoff from reform - makes it less likely that an increase in the cost of a crisis will increase social welfare.

## Problem 13.13

**(a)** If the capitalists accept the workers' proposal and reform occurs, their payoff is $\pi+F-X$, where $F>0$ is the amount of aid they receive from the international agency. If they reject the proposal, they receive zero. They therefore accept when $\pi+F-X>0$, or $\pi>X-F$. Since $\pi$ is distributed uniformly on $[A,B]$, this probability is

$$(1)\quad P(X)=\begin{cases}1 & \text{if } X-F\le A \text{ or } X\le A+F\\ \frac{B-(X-F)}{B-A} & \text{if } A<X-F<B \text{ or } A+F<X<B+F\\ 0 & \text{if } X-F\ge B \text{ or } X\ge B+F,\end{cases}$$

where we have used the fact that for $A+F<X<B+F$, $P(X)=P(\pi>X-F)=1-P(\pi<X-F)$ which in turns equals $1-[(X-F)-A]/(B-A)$ or simply $[B-(X-F)]/(B-A)$.

The workers receive $(W-T)+X+F$ if their proposal is accepted and zero if it is rejected. Their expected payoff, $V(X)$, therefore equals $P(X)[(W-T)+X+F]$. Using equation (1), this equals

$$(2)\quad V(X)=\begin{cases}(W-T)+X+F & \text{if } X\le A+F\\ \frac{[B-(X-F)][(W-T)+X+F]}{B-A} & \text{if } A+F<X<B+F\\ 0 & \text{if } X\ge B+F.\end{cases}$$

As in the model in the text, there are two possibilities. First, the workers may choose a value of $X$ in the interior of $[A+F,B+F]$ so that the probability of the capitalists accepting the proposal is strictly between zero and one. Second, the workers may make the least-generous proposal that they know will be accepted for sure, which is $X=A+F$.

Using equation (2) to find the derivative of $V(X)$ with respect to $X$ for $A+F<X<B+F$ yields

$$(3)\quad V'(X)=\frac{B-(W-T)-2X-F+F}{B-A}=\frac{[B-(W-T)]-2X}{B-A}.$$

Note that $V''(X)$ is negative over the whole range we are considering. Thus if $V'(X)$ is negative at $X=A+F$, it is negative over all $[A+F,B+F]$. In this case, workers propose $X=A+F$, the least-generous proposal they know will be accepted for sure. This occurs when $V'(X=A+F)<0$ or when $[B-(W-T)]-2(A+F)<0$.

The alternative is for $V'(X)$ to be positive at $X=A+F$. In this case, the optimum is interior to the interval $[A+F,B+F]$ and is defined by $V'(X)=0$. From equation (3), this occurs when $[B-(W-T)]-2X=0$. Thus, analogous to equation (13.37) in the text, we have

$$(4)\quad X^{*}=\begin{cases}A+F & \text{if } [B-(W-T)]-2(A+F)\le 0\\ \frac{B-(W-T)}{2} & \text{if } [B-(W-T)]-2(A+F)>0.\end{cases}$$

Thus, using equation (1) and substituting for $X^{*}$, we have the following expression for the equilibrium probability that the proposal is accepted:

$$(5)\quad P(X^{*})=\begin{cases}1 & \text{if } [B-(W-T)]-2(A+F)\le 0\\ \frac{B+(W-T)+2F}{B-A} & \text{if } [B-(W-T)]-2(A+F)>0.\end{cases}$$

Comparing equation (5) to equation (13.38) in the text, we can see that the presence of $F>0$, the positive amount of aid, increases the probability of reform, if reform did not already occur with certainty. If $F$ is large enough, reform now occurs with probability one since, as discussed above, reform occurs with certainty if $[B-(W-T)]-2(A+F)<0$.

Otherwise, from equation (5), we can see that $P(X^{*})$ rises as $F$ rises since

$$(6)\quad \frac{\partial P(X^{*})}{\partial F}=\frac{2}{B-A}>0.$$

We now need to determine the impact of the international aid on social welfare, defined as the sum of the expected payoffs of workers and capitalists. If, in equilibrium, $V'(X)$ at $X=A+F$ is less than or equal to zero, then workers offer $X^{*}=A+F$ and $P(X^{*})=1$. In this case, workers get $(W-T)+X^{*}+F$ or simply $(W-T)+A+2F$. Capitalists expected payoff is $E[\pi]-X^{*}+F$ or simply $E[\pi]-A$. Thus social welfare, $SW(X^{*})$, is given by

$$(7)\quad SW(X^{*})=(W-T)+A+2F+E[\pi]-A=(W-T)+2F+E[\pi].$$

Since $\pi$ is distributed uniformly on $[A,B]$, $E[\pi]=(A+B)/2$ and thus

$$(8)\quad SW(X^{*})=(W-T)+2F+(A+B)/2.$$

From equation (3), we can see that $V'(X)$ evaluated at $X=A+F$ is decreasing in $F$. Thus if $V'(X)$ is negative initially, it still will be. Here, since reform would have occurred anyway, social welfare simply increases by the total payoff from the international agency, which is $2F$, and the entire amount of aid is extracted by workers.

If initially, $V'(X)$ at $X=A$ was positive and $F$ is large enough, the aid causes $V'(X)$ at $X=A+F$ to be negative so that reform now occurs with certainty. Since social welfare is higher with reform, social welfare is higher in this case also.

Finally, if $V'(X)$ at $X=A$ was initially positive and $F$ is small enough, $V'(X)$ at $X=A+F$ will still be positive. We need to determine equilibrium social welfare in this case. Equation (2) describes workers' expected payoff. It equals the probability of acceptance times the payoff from acceptance; the payoff from rejection is zero. Thus, from equation (2),

$$(9)\quad V(X^{*})=\frac{[B-(X^{*}-F)][(W-T)+X^{*}+F]}{B-A}.$$

Substituting $X^{*}=[B-(W-T)]/2$ into equation (9) gives us

$$(10)\quad V(X^{*})=\frac{\left[B-\left(\frac{B-(W-T)}{2}\right)+F\right]\left[(W-T)+\left(\frac{B-(W-T)}{2}\right)+F\right]}{B-A},$$

which simplifies to

$$(11)\quad V(X^{*})=\frac{[2B-B+(W-T)+2F][2(W-T)+B-(W-T)+2F]}{4(B-A)},$$

and thus workers' expected payoff is given by

$$(12)\quad V(X^{*})=\frac{[B+(W-T)+2F]^{2}}{4(B-A)}.$$

For capitalists, if $\pi$ turns out to be less than $X^{*}-F$, they reject the proposal and receive zero. If $\pi$ turns out to be greater than $X^{*}-F$, they accept the proposal and receive $\pi-X^{*}+F$ or $\pi-(X^{*}-F)$. Since $\pi$ is distributed uniformly on $[A,B]$, the probability density function of $\pi$ over that interval is $f(\pi)=1/(B-A)$. Thus, capitalists' expected payoff, denoted $K(X^{*})$, is given by

$$(13)\quad K(X^{*})=\int_{\pi=X^{*}-F}^{B}\frac{\pi-(X^{*}-F)}{B-A}\mathrm{d}\pi.$$

Solving the integral in equation (13) gives us

$$(14)\quad K(X^{*})=\frac{1}{B-A}\left[\frac{1}{2}\pi^{2}-(X^{*}-F)\pi\right]_{\pi=X^{*}-F}^{B},$$

which simplifies to

$$(15)\quad K(X^{*})=\frac{1}{B-A}\left[\frac{1}{2}B^{2}-(X^{*}-F)B-\frac{1}{2}(X^{*}-F)^{2}+(X^{*}-F)^{2}\right],$$

which can be factored as

$$(16)\quad K(X^{*})=\frac{1}{2(B-A)}\left[B^{2}-2B(X^{*}-F)+(X^{*}-F)^{2}\right]=\frac{1}{2(B-A)}\left[B-(X^{*}-F)\right]^{2}.$$

Substituting $X^{*}=[B-(W-T)]/2$ into equation (16) gives us

$$(17)\quad K(X^{*})=\frac{1}{2(B-A)}\left[B-\left(\frac{B-(W-T)}{2}\right)+F\right]^{2}=\frac{1}{8(B-A)}\left[B+(W-T)+2F\right]^{2}.$$

Total social welfare is the sum of the expected payoffs for workers and capitalists. Adding equations (12) and (17) gives us

$$(18)\quad SW(X^{*})=V(X^{*})+K(X^{*})=\frac{[B+(W-T)+2F]^{2}}{4(B-A)}+\frac{[B+(W-T)+2F]^{2}}{8(B-A)},$$

or simply

$$(19)\quad SW(X^{*})=\frac{3[B+(W-T)+2F]^{2}}{8(B-A)}.$$

From equation (19), we can see that social welfare is increasing in $F$ and so the aid package from the international agency does raise social welfare unambiguously.

## Problem 13.14

**(a)** The representative from district $j$ will maximize the utility of the representative person in that district, which is given by

$$(1)\quad U_{j}=E+V(G_{j})-C(T),$$

subject to the budget constraint given by

$$(2)\quad \sum_{i=1}^{M}G_{i}=MT,$$

which can be rewritten as

$$(3)\quad T=\frac{\sum_{i=1}^{M}G_{i}}{M}.$$

Substituting equation (3) into equation (1) gives us

$$(4)\quad U_{j}=E+V(G_{j})-C\left(\frac{\sum_{i=1}^{M}G_{i}}{M}\right).$$

The first-order condition is given by

$$(5)\quad \frac{\partial U_{j}}{\partial G_{j}}=V'(G_{j})-C'\left(\frac{\sum_{i=1}^{M}G_{i}}{M}\right)\frac{1}{M}=0,$$

or

$$(6)\quad V'(G_{j})=\frac{1}{M}C'\left(\frac{\sum_{i=1}^{M}G_{i}}{M}\right).$$

**(b)** We want a value of $G$, denoted $G^{N}$, that is optimal for a representative to choose given that all other representatives are choosing that level. Substituting that common choice of $G^{N}$ for $G_{j}$ and all the $G_{i}$'s in the condition defining the optimal choice of $G$, equation (6), gives us

$$(7)\quad V'(G^{N})=\frac{1}{M}C'\left(\frac{\sum_{i=1}^{M}G^{N}}{M}\right)=\frac{1}{M}C'\left(\frac{MG^{N}}{M}\right),$$

or simply

$$(8)\quad V'(G^{N})=\frac{1}{M}C'(G^{N}).$$

Representatives choose a level of the local public good, $G^{N}$, such that the marginal utility of $G^{N}$ equals only their district's share of the marginal distortion costs of the taxes needed to finance that good.

**(c)** To see if the Nash equilibrium is Pareto efficient, we can examine the social planner's problem. A social planner would maximize the sum of the utilities of the representative person in each district, which is given by

$$(9)\quad \sum_{j=1}^{M}U_{j}=\sum_{j=1}^{M}\left[E+V(G_{j})-C\left(\frac{\sum_{i=1}^{M}G_{i}}{M}\right)\right],$$

where we have already substituted for the budget constraint using equation (3). Equation (9) simplifies to

$$(10)\quad \sum_{j=1}^{M}U_{j}=ME+\sum_{j=1}^{M}V(G_{j})-MC\left(\frac{\sum_{i=1}^{M}G_{i}}{M}\right).$$

The social planner chooses the same level of the public good in each district, which we can denote $\bar{G}$. Thus equation (10) becomes

$$(11)\quad \sum_{j=1}^{M}U_{j}=ME+\sum_{j=1}^{M}V(\bar{G})-MC\left(\frac{M\bar{G}}{M}\right)=ME+MV(\bar{G})-MC(\bar{G}).$$

The first-order condition for the choice of $\bar{G}$ is

$$(12)\quad \frac{\partial\sum_{j=1}^{M}U_{j}}{\partial\bar{G}}=MV'(\bar{G})-MC'(\bar{G})=0,$$

or simply

$$(13)\quad V'(\bar{G})=C'(\bar{G}).$$

The social planner equates the marginal utility of the level of the local public good with the total marginal distortion costs of the taxes required to finance that good. Comparing equations (6) and (13), then since $V''(\bullet)<0$, we can see that the social planner chooses a lower level of $G$ for each district than the representatives do in the Nash equilibrium. That is, the Nash equilibrium involves an inefficiently high level of local public goods.

Intuitively, in the decentralized equilibrium, an increase in the level of a local public good in any given district gives the representative person in that district marginal utility of $V'(G)$. But the marginal cost of the distortion caused by the extra taxation needed to finance that good is borne by all individuals in all districts. Essentially, there is a negative externality from higher government purchases. Since individuals in any given district do not bear all the costs of extra purchases in that district, purchases are inefficiently high.

## Problem 13.15

**(a)** The representative from district $j$ will maximize the utility of the representative person in that district, which is given by

$$(1)\quad U_{j}=E+V(G_{j})-C(T),$$

subject to the budget constraint given by

$$(2)\quad D+\sum_{i=1}^{M}G_{i}=MT,$$

which can be rewritten as

$$(3)\quad T=\frac{D}{M}+\frac{\sum_{i=1}^{M}G_{i}}{M}.$$

Substituting equation (3) into equation (1) gives us

$$(4)\quad U_{j}=E+V(G_{j})-C\left(\frac{D}{M}+\frac{\sum_{i=1}^{M}G_{i}}{M}\right).$$

The first-order condition is given by

$$(5)\quad \frac{\partial U_{j}}{\partial G_{j}}=V'(G_{j})-C'\left(\frac{D}{M}+\frac{\sum_{i=1}^{M}G_{i}}{M}\right)\frac{1}{M}=0.$$

The Nash equilibrium value of $G$, denoted $G^{N}$, is the one that is optimal for a representative to choose given that all other representatives are choosing that level. Substituting that common choice of $G^{N}$ for $G_{j}$ and all the $G_{i}$'s into equation (5), the condition defining the optimal choice of $G$, gives us

$$(6)\quad V'(G^{N})-\frac{1}{M}C'\left(\frac{D}{M}+G^{N}\right)=0.$$

To see how $G^{N}$ is affected by changes in the initial amount of debt, we can implicitly differentiate equation (6) with respect to $D$, which yields

$$(7)\quad V''(G^{N})\frac{\partial G^{N}}{\partial D}-\frac{1}{M}C''\left(\frac{D}{M}+G^{N}\right)\left[\frac{\partial G^{N}}{\partial D}+\frac{1}{M}\right]=0.$$

Collecting the terms in $\partial G^{N}/\partial D$ gives us

$$(8)\quad \left[V''(G^{N})-\frac{1}{M}C''\left(\frac{D}{M}+G^{N}\right)\right]\frac{\partial G^{N}}{\partial D}=\frac{1}{M^{2}}C''\left(G^{N}+\frac{D}{M}\right),$$

and thus

$$(9)\quad \frac{\partial G^{N}}{\partial D}=\frac{\frac{1}{M^{2}}C''\left(G^{N}+\frac{D}{M}\right)}{V''(G^{N})-\frac{1}{M}C''\left(\frac{D}{M}+G^{N}\right)}<0,$$

since $C''(\bullet)>0$ and $V''(\bullet)<0$. Thus an increase in initial debt reduces the Nash equilibrium level of the local public good.

**(b)** As explained in the solution to Problem 13.14, the representatives would choose an inefficiently high level of local public goods in the first period; the distortion costs of the taxation needed to finance those goods would be inefficiently high. As shown in part (a), the representatives know that by having $D>0$, they can reduce the purchases of public goods and thus the distortion costs of the taxes because a positive value of debt will reduce the inefficiently high level of government purchases in the second period.

**(c)** If representatives were to choose $D$ before the first-period value of $G$ is determined, the representatives would choose not to issue any debt. It is true that with $D=0$, there will be distortion in the choice of local public goods each period as shown in Problem 13.14; the level of local public goods will be inefficiently high. Choosing $D>0$ reduces the choice of local public goods in the second period, as shown in part (a), which at the margin is desirable. But analogous reasoning would show that it would raise the choice of local public goods in the first period, which at the margin is undesirable. Thus having $D>0$ does not clearly counteract the "common-pool" distortion. In addition, it introduces departures from tax-smoothing and expenditure-smoothing, and thus it appears that representatives would not choose to issue any debt.

## Problem 13.16

The probability density function of $T$ is given by

$$(1)\quad f(T)=\begin{cases}\frac{1}{2X} & \text{if } \mu-x\le T\le \mu+x\\ 0 & \text{otherwise}.\end{cases}$$

The associated cumulative distribution function is given by

$$(2)\quad F(T)=\begin{cases}0 & \text{if } T<\mu-X\\ \frac{T-(\mu-X)}{2X} & \text{if } \mu-x\le T\le \mu+x\\ 1 & \text{if } T>\mu-X.\end{cases}$$

The probability of a default equals the probability that tax revenue, $T$, is less than the amount due on the debt, $RD$, and thus equals $F(RD)$. So from equation (2), we can see that the probability of default, $\pi$, is given by

$$(3)\quad \pi=F(RD)=\begin{cases}0 & \text{if } RD<\mu-X \text{ or } R<(\mu-X)/D\\ \frac{RD-(\mu-X)}{2X} & \text{if } \mu-x\le RD\le \mu+x \text{ or } (\mu-x)/D\le R\le (\mu+x)/D\\ 1 & \text{if } RD>\mu+X \text{ or } R>(\mu+X)/D.\end{cases}$$

The other equilibrium condition describing combinations of $R$ and $\pi$ for which investors are willing to hold the economy's debt is still given by

$$(4)\quad \pi=\frac{R-\bar{R}}{R}.$$

Equations (3) and (4) are depicted in the figure at right. This shows the possible situation of multiple equilibria. Under the plausible dynamics described in the text, the equilibrium at A is stable whereas the equilibrium at B is not. Another stable equilibrium occurs when investors are unwilling to hold the economy's debt at any interest rate.

![Figure 13-4](../images/chapter13/fig13-4-13-16-default-multiple-equilibria.png)

*The probability of default against the interest factor: the two equilibrium conditions of (3) and (4) intersect twice, at A (stable) and at B (unstable), so multiple equilibria are possible.*

**(a)** A rise in $\mu$ represents an upward shift in the distribution of possible tax revenue without a change in its dispersion. The probability of default line shifts to the right by the change in $\mu$. The locus given by equation (4) is unaffected. The stable equilibrium would now involve a lower interest factor and a lower probability of default.

**(b)** A fall in $X$ represents a decrease in the dispersion of possible tax revenue without a change in its expected value. The locus given by equation (4) is unaffected. The slope of the probability of default line is given by $\partial\pi/\partial R=D/2X$. Thus this line essentially rotates; it becomes steeper over a smaller range and still goes through the point $(\pi=1/2,R=\mu/D)$. If the original intersection between the two equilibrium conditions was at $RD<\mu$ or $R<\mu/D$ (as in the case depicted in the figure above), the new stable equilibrium would involve a lower interest factor and a lower probability of default.
