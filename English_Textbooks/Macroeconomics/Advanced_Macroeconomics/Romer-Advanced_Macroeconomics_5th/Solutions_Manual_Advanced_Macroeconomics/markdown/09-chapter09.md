---
title: "Solutions to Chapter 9"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "222-226"
printed_pages: "9-19–9-23"
transcribed: "2026-12-02"
---

# SOLUTIONS TO CHAPTER 9

## Problem 9.1

**(a)** Given $K$ and the fixed quantity demanded, $Y$, the firm will hire enough labor to meet that demand. Given the production function

$$(1)\quad Y=K^{\alpha}L^{1-\alpha},$$

the firm will hire

$$(2)\quad L=Y^{1/(1-\alpha)}K^{-\alpha/(1-\alpha)}.$$

**(b)** Substituting equation (2) for the firm's choice of $L$ into the profit function, $R=PY-WL-r_K K$, we have

$$(3)\quad R=PY-W\left[Y^{1/(1-\alpha)}K^{-\alpha/(1-\alpha)}\right]-r_K K.$$

**(c)** The first-order condition for the firm's choice of $K$ is

$$(4)\quad \frac{\partial R}{\partial K}=\frac{\alpha}{1-\alpha}W Y^{1/(1-\alpha)}K^{[-\alpha/(1-\alpha)]-1}-r_K=0,$$

or simply

$$(5)\quad \frac{\alpha}{1-\alpha}W Y^{1/(1-\alpha)}K^{-1/(1-\alpha)}=r_K.$$

For the value of $K$ in equation (5) to be a maximum, we require $\partial^2 R/\partial K^2$ to be negative. This derivative is

$$(6)\quad \frac{\partial^2 R}{\partial K^2}=\left(\frac{-1}{1-\alpha}\right)\frac{\alpha}{1-\alpha}W Y^{1/(1-\alpha)}K^{(\alpha-2)/(1-\alpha)}<0.$$

The derivative is negative, and thus the second-order condition is satisfied, because $\alpha<1$.

**(d)** Solving equation (5) for $K$ gives us

$$(7)\quad K^{1/(1-\alpha)}=\left(\frac{\alpha}{1-\alpha}\right)\frac{W Y^{1/(1-\alpha)}}{r_K}.$$

Taking both sides of equation (7) to the exponent $(1-\alpha)$ gives us the firm's choice of $K$:

$$(8)\quad K=\left(\frac{\alpha}{1-\alpha}\right)^{1-\alpha}\left(\frac{W}{r_K}\right)^{(1-\alpha)}Y.$$

Thus changes in the price of the firm's product do not directly affect the profit-maximizing choice of $K$, although changes in $P$ likely change $Y$. The elasticity of $K$ with respect to the wage, $W$, is $(1-\alpha)$, which is positive. Its elasticity with respect to the rental price of capital, $r_K$, is $-(1-\alpha)$, which is negative. Finally, the elasticity of $K$ with respect to the quantity demanded is one.

## Problem 9.2

**(a)** At each point in time from $t$ to $t+T$, the firm can deduct $P_K/T$ from its taxable income. This allows it to save $\tau(P_K/T)$ in taxes at each point in time from $t$ to $t+T$, where $\tau$ is the marginal tax rate. If $i$ is the constant interest rate, the present value of the reduction in the firm's corporate tax liabilities, denoted $X$, is given by the following expression:

$$(1)\quad X=\int_{s=t}^{t+T}e^{-i(s-t)}\tau(P_K/T)\,\mathrm{d}s,$$

which implies

$$(2)\quad X=\tau(P_K/T)\int_{s=t}^{t+T}e^{-i(s-t)}\,\mathrm{d}s=\tau(P_K/T)\left[\left.-\frac{1}{i}e^{-i(s-t)}\right|_{s=t}^{s=t+T}\right]=\tau(P_K/T)\left[\frac{1-e^{-iT}}{i}\right].$$

Since the after-tax price of the capital good, denoted $P_K^{AT}$, is its pretax price, $P_K$, minus the present value of the tax saving that results, we have

$$(3)\quad P_K^{AT}=P_K-\tau(P_K/T)\left[\frac{1-e^{-iT}}{i}\right]=P_K\left[1-(\tau/T)\left(\frac{1-e^{-iT}}{i}\right)\right].$$

**(b)** An increase in inflation, $\pi$, without a change in the real interest rate, $r$, increases the nominal interest rate, $i$. From equation (1), the present value of the reduction in the firm's corporate tax liabilities as a result of purchasing the capital good is

$$(4)\quad X=\tau(P_K/T)\int_{s=t}^{t+T}e^{-i(s-t)}\,\mathrm{d}s.$$

The change in the present value of the reduction in the firm's corporate tax liabilities due to a change in the nominal interest rate is therefore

$$(5)\quad \frac{\partial X}{\partial i}=\tau(P_K/T)\int_{s=t}^{t+T}-(s-t)e^{-i(s-t)}\,\mathrm{d}s=-\tau(P_K/T)\int_{s=t}^{t+T}(s-t)e^{-i(s-t)}\,\mathrm{d}s<0.$$

The increase in $i$ reduces the present value of the tax savings from purchasing the capital good. Therefore, it increases the after-tax price of the capital good.

## Problem 9.3

From equation (9.4) in the text, the real user cost of capital is

$$(1)\quad r_K(t)=\left[r(t)+\delta-(\dot{p}_K(t)/p_K(t))\right]p_K(t),$$

where $r(t)$ is the relevant real interest rate, $\delta$ is the rate of depreciation, and $p_K(t)$ is the real price of capital. Here, capital refers to owner-occupied housing. The after-tax real interest rate for owner-occupied housing is $r(t)-\tau i(t)$ where $\tau$ is the marginal tax rate. This is because nominal interest payments are tax deductible.

Intuitively, if an individual foregoes selling her home, she does lose $r(t)p_K(t)$ – the interest she could obtain by selling it and saving the proceeds – but she does get the bonus of deducting her nominal interest payments from her income. Thus she receives $\tau$ times $i(t)p_K(t)$ in tax savings by holding on to her home, which reduces the user cost of capital. Thus for owner-occupied housing, equation (1) becomes

$$(2)\quad r_K(t)=\left[r(t)-\tau i(t)+\delta-(\dot{p}_K(t)/p_K(t))\right]p_K(t).$$

Substituting $i(t)=r(t)+\pi(t)$ into equation (2) gives us

$$(3)\quad r_K(t)=\left[r(t)-\tau r(t)-\tau\pi(t)+\delta-(\dot{p}_K(t)/p_K(t))\right]p_K(t),$$

which implies

$$(4)\quad r_K(t)=\left[(1-\tau)r(t)-\tau\pi(t)+\delta-(\dot{p}_K(t)/p_K(t))\right]p_K(t).$$

To see how an increase in inflation for a given real interest rate affects $r_K(t)$, take the derivative of $r_K(t)$ with respect to $\pi(t)$:

$$(5)\quad \partial r_K(t)/\partial\pi(t)=-\tau p_K(t)<0.$$

An increase in inflation reduces the user cost of owner-occupied housing since it increases tax-deductible nominal interest payments. Thus an increase in inflation increases the desired stock of owner-occupied housing.

## Problem 9.4

**(a)** The instantaneous utility from the choice of garbage creation, $G$, at any point in time $t$ is given by

$$(1)\quad u(t)=-\frac{a}{2}G(t)^2.$$

We can see from the figure at right that at each point in time, the individual would maximize utility by choosing $G(t)=0$. In addition, since the choice of $G$ at any point in time is independent of the choice at any other point in time, it is optimal to choose $G(t)=0$ for all $t$.

![Figure 9-1](../images/chapter9/fig9-1-utility-from-garbage-creation.png)

*Instantaneous utility from garbage creation: a downward parabola in $G(t)$ peaking at zero, so any positive amount of garbage lowers utility.*

**(b)** The current-value Hamiltonian is given by

$$(2)\quad H(T(t),G(t))=-\frac{a}{2}G(t)^2+\mu(t)G(t),$$

where $G(t)$ is the control variable, $T(t)$ is the state variable – the variable whose value is determined by past decisions – and the shadow value of the state variable, $\mu(t)$, is the costate variable.

**(c)** The first condition that characterizes the optimum is that the derivative of the Hamiltonian with respect to the control variable equals $0$ at each point in time. So we require

$$(3)\quad -aG(t)+\mu(t)=0.$$

The second condition is that the derivative of the Hamiltonian with respect to the state variable equals the discount rate times the costate variable minus the derivative of the costate variable with respect to time. Here, that condition is

$$(4)\quad 0=\rho\mu(t)-\dot{\mu}(t).$$

Rearranging equation (4) gives us the following expression for the growth rate of $\mu$:

$$(5)\quad \frac{\dot{\mu}(t)}{\mu(t)}=\rho.$$

Solving equation (3) for $G(t)$ gives us

$$(6)\quad G(t)=\frac{1}{a}\mu(t),$$

Since $a$ is a constant, equation (6) implies that the growth rate of $G(t)$ equals the growth rate of $\mu(t)$ and is therefore given by

$$(7)\quad \frac{\dot{G}(t)}{G(t)}=\rho.$$

Thus the optimal choice of $G$ at any time $t$, given the initial choice of $G(0)$ is given by

$$(8)\quad G(t)=G(0)e^{\rho t}.$$

Thus any path of $G$ in which $G$ grows at a constant rate equal to the discount rate, $\rho$, satisfies these optimality conditions.

**(d)** The transversality condition is that the limit of the product of the discounted costate variable and the state variable equals $0$. Here, that condition is

$$(9)\quad \lim_{t\to\infty}e^{-\rho t}\mu(t)T(t)=0.$$

We can simplify the limit in equation (9). From equation (5), we know that

$$(10)\quad \mu(t)=aG(t).$$

Substituting equation (10) into equation (9) gives us

$$(11)\quad \lim_{t\to\infty}e^{-\rho t}aG(t)T(t)=0.$$

Substituting equation (8) into equation (11) yields

$$(12)\quad \lim_{t\to\infty}e^{-\rho t}aG(0)e^{\rho t}T(t)=0,$$

which simplifies to

$$(13)\quad \lim_{t\to\infty}aG(0)T(t)=0.$$

Since $\dot{T}(t)=G(t)$, the stock of trash, $T(t)$, is simply the "sum" of all garbage created from time $0$ to time $t$. Thus for this limit to equal $0$, the only possible path for the creation of garbage is for $G(0)$ to equal $0$. More formally,

$$(14)\quad T(t)=\int_{\tau=0}^{t}G(\tau)\,\mathrm{d}\tau.$$

Using equation (8) to substitute for $G(\tau)$ gives us

$$(15)\quad T(t)=\int_{\tau=0}^{t}G(0)e^{\rho\tau}\,\mathrm{d}\tau.$$

Thus the limit in equation (13) will only equal $0$ if $G(0)$ equals $0$. Equation (8) then implies $G(t)$ will equal $0$ at all points in time.

**(e)** The solutions in part (c) other than $G(t)=0$ for all $t$ – all paths in which garbage creation grows at a constant rate equal to the discount rate – look optimal because they satisfy the Euler equation. That is, they all satisfy the condition that the individual cannot be better off by slightly reducing garbage creation at one moment in time and then slightly increasing it in the subsequent moment. On these paths, what's going on is that at every moment the individual attaches a positive value to garbage. The valuation is internally consistent over time; a moment after time $t$, the positive value the individual assigned to garbage at $t$ looks right, because she assigns an even higher value to garbage at $(t+\varepsilon)$. So the individual keeps piling up garbage in the belief that it will eventually prove to be very valuable. Only when we bring in the transversality condition do we rule out paths like this, where asymptotically some (or in this case, all) the value of the state variable is coming from the belief that it will be valuable in the future rather than from actual payoffs.

## Problem 9.5

**(a)** The planner's problem is to maximize the discounted value of lifetime utility for the representative household, which is given by

$$(1)\quad U=\int_{t=0}^{\infty}e^{-\beta t}\frac{c(t)^{1-\theta}}{1-\theta}\,\mathrm{d}t,\qquad \beta\equiv\rho-n-(1-\theta)g,$$

subject to the capital-accumulation equation given by

$$(2)\quad \dot{k}(t)=f(k(t))-c(t)-(n+g)k(t).$$

The control variable is the variable that can be controlled freely by the planner, consumption per unit of effective labor, $c(t)$. The state variable is the variable with the property that its value at any time is determined by past decisions of the planner. Here, that is capital per unit of effective labor, $k(t)$. Finally, the shadow value of the state variable is the costate variable, denoted $\mu(t)$.

The current-value Hamiltonian is thus

$$(3)\quad H(k(t),c(t))=\frac{c(t)^{1-\theta}}{1-\theta}+\mu(t)\left[f(k(t))-c(t)-(n+g)k(t)\right].$$

**(b)** The first condition characterizing the optimum is that the derivative of the Hamiltonian with respect to the control variable at each point is zero, or

$$(4)\quad \frac{\partial H(k(t),c(t))}{\partial c(t)}=c(t)^{-\theta}-\mu(t)=0.$$

The second condition is that the derivative of the Hamiltonian with respect to the state variable equals the discount rate times the costate variable minus the derivative of the costate variable with respect to time, or

$$(5)\quad \frac{\partial H(k(t),c(t))}{\partial k(t)}=\mu(t)f'(k(t))-\mu(t)(n+g)=\beta\mu(t)-\dot{\mu}(t).$$

The final condition is the transversality condition. The limit as $t$ goes to infinity of the discounted value of the costate variable times the state variable equals zero, or

$$(6)\quad \lim_{t\to\infty}e^{-\beta t}\mu(t)k(t)=0.$$

**(c)** From equation (4) we have

$$(7)\quad \mu(t)=c(t)^{-\theta}.$$

Taking the time derivative of both sides of equation (7) yields

$$(8)\quad \dot{\mu}(t)=-\theta c(t)^{-\theta-1}\dot{c}(t)=-\theta c(t)^{-\theta}\frac{\dot{c}(t)}{c(t)}.$$

From equation (5), we have

$$(9)\quad \dot{\mu}(t)=\mu(t)\left[\beta-f'(k(t))+(n+g)\right].$$

Equating these two expressions for $\dot{\mu}(t)$ gives us

$$(10)\quad -\theta c(t)^{-\theta}\frac{\dot{c}(t)}{c(t)}=\mu(t)\left[\beta-f'(k(t))+(n+g)\right].$$

Substituting equation (7) for $\mu(t)$ and $f'(k(t))=r(t)$ into equation (10) yields

$$(11)\quad -\theta c(t)^{-\theta}\frac{\dot{c}(t)}{c(t)}=c(t)^{-\theta}\left[\beta-r(t)+(n+g)\right].$$

Canceling the $c(t)^{-\theta}$, dividing both sides by -$\theta$, and substituting for $\beta\equiv\rho-n-(1-\theta)g$ gives us

$$(12)\quad \frac{\dot{c}(t)}{c(t)}=\frac{r(t)-(n+g)-\rho+n+(1-\theta)g}{\theta},$$

which simplifies to

$$(13)\quad \frac{\dot{c}(t)}{c(t)}=\frac{r(t)-\rho-\theta g}{\theta}.$$

Equation (13) is identical to the Euler equation in the decentralized equilibrium. See equation (2.21) in the text.

**(d)** Dividing both sides of equation (9) by $\mu(t)$ leaves us with

$$(14)\quad \frac{\dot{\mu}(t)}{\mu(t)}=\beta+(n+g)-r(t),$$

where we have substituted for $f'(k(t))=r(t)$. Note that equation (14) can be written as

$$(15)\quad \partial\ln\mu(t)/\partial t=\beta+(n+g)-r(t).$$

Integrating both sides of equation (15) from time $\tau=0$ to time $\tau=t$ gives us

$$(16)\quad \ln\mu(t)-\ln\mu(0)=\left[\beta+(n+g)\right]\tau\Big|_{\tau=0}^{\tau=t}-\int_{\tau=0}^{t}r(\tau)\,\mathrm{d}\tau.$$

Using the definition of $R(t)$ and simplifying gives us

$$(17)\quad \ln\mu(t)=\ln\mu(0)+\beta t+(n+g)t-R(t).$$

Taking the exponential function of both sides of equation (17) yields

$$(18)\quad \mu(t)=\mu(0)e^{\beta t}e^{(n+g)t}e^{-R(t)}.$$

Thus $e^{-\beta t}\mu(t)$ is proportional to $e^{-R(t)}e^{(n+g)t}$.

This implies that the transversality condition, equation (6), is equivalent to

$$(19)\quad \lim_{t\to\infty}e^{-R(t)}e^{(n+g)t}k(t)=0.$$

From equation (2.16) in the text, the household's budget constraint, expressed in terms of limiting behavior, is given by

$$(20)\quad \lim_{t\to\infty}e^{-R(t)}e^{(n+g)t}k(t)\ge 0.$$

Comparing equations (19) and (20), we can see that the transversality condition will hold if and only if the budget constraint is met with equality. Thus we have shown that the solution to the social planner's problem in the Ramsey model is the same as the decentralized equilibrium. Hence that decentralized equilibrium must be Pareto efficient.

## Problem 9.6

The planner's problem is to choose the path of $L_A(t)$ to maximize the lifetime utility of the representative individual, given by

$$(1)\quad U=\int_{t=0}^{\infty}e^{-\rho t}\ln C(t)\,\mathrm{d}t,\qquad \rho>0.$$

Output in the Romer model is given by

$$(2)\quad Y(t)=A(t)^{(1-\phi)/\phi}L_Y(t).$$

The production function for new ideas is given by

$$(3)\quad \dot{A}(t)=BL_A(t)A(t).$$

Equilibrium in the labor market requires the sum of the number of workers engaged in R&D and the number of workers producing inputs to equal the fixed population, or

$$(4)\quad L_A(t)+L_Y(t)=\bar{L}.$$

We must now set-up the current-value Hamiltonian. The control variable is the variable that can be controlled freely by the planner, which is the path of $L_A(t)$. The state variable is the variable with the property that its value at any time is determined by past decisions of the planner. Here, that is the existing stock of knowledge, $A(t)$. Finally, the shadow value of the state variable is the costate variable, denoted $\lambda(t)$.

The current-value Hamiltonian is therefore given by

$$(5)\quad H(A(t),L_A(t))=\ln C(t)+\lambda(t)BL_A(t)A(t),$$

Because all output is consumed in this model, the representative individual's consumption is given by $1/\bar{L}$ times output. Thus we can write the Hamiltonian as

$$(6)\quad H(A(t),L_A(t))=\ln(Y(t)/\bar{L})+\lambda(t)BL_A(t)A(t).$$

Substituting equations (2) and (4) into equation (6) gives us

$$(7)\quad H(A(t),L_A(t))=\frac{1-\phi}{\phi}\ln A(t)+\ln\left(\frac{\bar{L}-L_A(t)}{\bar{L}}\right)+\lambda(t)BL_A(t)A(t).$$

To find the optimum we must use the three Hamiltonian conditions. The first condition characterizing the optimum is that the derivative of the Hamiltonian with respect to the control variable at each point in time is zero, or $\partial H/\partial L_A=0$. Taking the partial derivative using equation (7) gives us

$$(8)\quad \lambda(t)BA(t)=\frac{1}{\bar{L}-L_A(t)}.$$

The second condition is that the derivative of the Hamiltonian with respect to the state variable equals the discount rate times the costate variable minus the derivative of the costate variable with respect to time, or $\partial H/\partial A=\rho\lambda(t)-\dot{\lambda}(t)$. Taking the partial derivative using (7), we get

$$(9)\quad \frac{1-\phi}{\phi}\frac{1}{A(t)}+\lambda(t)BL_A(t)=\rho\lambda(t)-\dot{\lambda}(t).$$

The final condition is the transversality condition. The limit as $t$ goes to infinity of the discounted value of the costate variable times the state variable equals zero, or

$$(10)\quad \lim_{t\to\infty}e^{-\rho t}\lambda(t)A(t)=0.$$

If we restrict ourselves to a solution in which $L_A$ is constant this condition will be satisfied, since $\lambda(t)A(t)$ will be constant.

Dividing both sides of equation (9) by $\lambda(t)$ and rearranging gives us

$$(11)\quad \frac{\dot{\lambda}(t)}{\lambda(t)}=\rho-\frac{1-\phi}{\phi}\frac{1}{\lambda(t)A(t)}-BL_A(t)$$

Rearranging equation (8) yields

$$(12)\quad \frac{1}{\lambda(t)A(t)}=B(\bar{L}-L_A(t)).$$

Substituting equation (12) into equation (11) gives us

$$(13)\quad \frac{\dot{\lambda}(t)}{\lambda(t)}=\rho-\frac{1-\phi}{\phi}B(\bar{L}-L_A(t))-BL_A(t).$$

If $L_A(t)$ is constant, then from equation (8), so is $\lambda(t)A(t)$ and thus $\dot{\lambda}(t)/\lambda(t)=-\dot{A}(t)/A(t)$. Therefore, equation (13) becomes

$$(14)\quad \frac{\dot{A}(t)}{A(t)}=-\rho+\frac{1-\phi}{\phi}B(\bar{L}-L_A(t))+BL_A(t).$$

From equation (3), the production function for new ideas, we can write $\dot{A}(t)/A(t)=BL_A(t)$ so equation (14) becomes

$$(15)\quad BL_A(t)=-\rho+\frac{1-\phi}{\phi}B(\bar{L}-L_A(t))+BL_A(t).$$

Simplifying gives us

$$(16)\quad \frac{1-\phi}{\phi}BL_A(t)=\frac{1-\phi}{\phi}B\bar{L}-\rho.$$

Solving for the socially optimal constant value of $L_A$ then gives us

$$(17)\quad L_A^{\mathrm{OPT}}=\bar{L}-\frac{\phi}{1-\phi}\frac{\rho}{B}.$$

This is essentially equivalent to the socially optimal level of $L_A$ we solved for in chapter 3 as given by equation (3.49).

In chapter 3 we showed that the equilibrium value of $L_A$ (ignoring the possibility of $L_A<0$) was given by equation (3.43), or

$$(3.43)\quad L_A^{\mathrm{EQ}}=(1-\phi)\bar{L}-\frac{\phi\rho}{B}.$$

Thus the equilibrium and optimal levels of $L_A$ are related in the following way:

$$(18)\quad L_A^{\mathrm{EQ}}=(1-\phi)L_A^{\mathrm{OPT}}.$$

## Problem 9.7

The equation of motion for the market value of capital, $q$, is

$$(1)\quad \dot{q}(t)=rq(t)-\pi(K(t)),$$

where $\pi'(\bullet)<0$. The condition required for $\dot{q}=0$ is given by

$$(2)\quad q=\pi(K)/r.$$

The equation of motion for capital, $K$, is

$$(3)\quad \dot{K}(t)=f(q(t)),$$

where $f(q)=NC'^{-1}(q-1)$ with $f(1)=0$ and $f'(\bullet)>0$. The condition required for $\dot{K}=0$ is given by

$$(4)\quad q=1.$$

**(a)** The destruction of half of the capital stock does not cause either the $\dot{K}=0$ or the $\dot{q}=0$ loci to shift. Both are already drawn allowing for $K$ to vary. At the time of the destruction, $K$ falls to $K_0=K/2$.

For the economy to return to a stable equilibrium, $q$ must adjust so that the economy is on the saddle path. Thus $q$ must jump up to $q_0$, putting the economy at point A in the figure at right. Intuitively, since profits are higher at the lower $K$, the capital that is left is more valuable and so the market value of capital is now higher.

![Figure 9-2](../images/chapter9/fig9-2-phase-diagram-of-the-capital-destruction.png)

*The $\dot{K}=0$ and $\dot{q}=0$ loci: when half the capital stock is destroyed, $K$ falls to $K_0=K/2$ and $q$ jumps up to $q_0$ at point A, after which $q$ falls and $K$ rises back to the original equilibrium E.*

The economy then moves down the saddle path with $q$ falling and $K$ rising. Intuitively, the higher market value of capital attracts investment and so the capital stock begins to build back up. As it does so, profits begin to fall and thus so does the market value of capital. This process continues until the market value of capital returns to its long-run-equilibrium value of one and the capital stock is back at its original level. Hence the economy eventually returns to point E.

**(b)** Profits at a given $K$ are now $(1-\tau)\pi(K)$ rather than $\pi(K)$. The condition required for $\dot{q}=0$ is now given by

$$(5)\quad q=(1-\tau)\pi(K)/r.$$

At a given $K$, the value of $q$ that makes $\dot{q}=0$ is now lower so the new $\dot{q}=0$ locus lies below the old one. In addition, the slope of the $\dot{q}=0$ locus is $\partial q/\partial K=(1-\tau)\pi'(K)/r$ rather than $\pi'(K)/r$. With $(1-\tau)<1$, this new slope is less negative and so the $\dot{q}=0$ locus becomes flatter. The $\dot{K}=0$ locus is unaffected. See the figure at right.

![Figure 9-3](../images/chapter9/fig9-3-profit-tax-shifts-the-q-dot-zero-locus.png)

*Imposing a tax on profits leaves the $\dot{K}=0$ locus in place but shifts the $\dot{q}=0$ locus down and makes it flatter, so the new intersection of the two loci lies to the left of E on the same $q=1$ line.*

$K$, the stock of capital, cannot jump at the time of the implementation of the tax. Thus $q$ must jump down so that the economy is on the new saddle path at point A. Intuitively, since the government is now taking a fraction of profits, existing capital is less valuable and so the market value of capital falls. The economy then moves up the new saddle path with $K$ falling and $q$ rising. Intuitively, the lower market value of capital discourages investment and so the capital stock begins falling. As it does so, profits begin to rise and thus so does the market value of capital. This process continues until the market value of capital returns to its long-run-equilibrium value of one and the capital stock is at a permanently lower level. The economy winds up at point $E_{\mathrm{NEW}}$ in the diagram. The lower capital and thus higher pretax profits offset the fact that the government takes a fraction of those profits.

**(c)** One of the conditions required for optimization is that the firm invests to the point at which the cost of acquiring capital equals the value of that capital, $q$. With this tax on investment, the cost of acquiring a unit of capital is the purchase price (which is fixed at one) plus the tax, $\gamma$, plus the marginal adjustment cost, $C'(I)$. Thus analogous to equation (9.21) in the text, we now have

$$(6)\quad 1+\gamma+C'(I(t))=q(t).$$

Since $C'(0)$ is zero, equation (6) implies that $I(t)$ is zero (and thus $\dot{K}=0$) when $q(t)=1+\gamma$. So the equation of the $\dot{K}=0$ locus is now

$$(7)\quad q=1+\gamma.$$

![Figure 9-4](../images/chapter9/fig9-4-investment-tax-shifts-the-k-dot-zero-locus.png)

*An investment tax of $\gamma$ shifts the $\dot{K}=0$ locus up from $q=1$ to $q=1+\gamma$ while the $\dot{q}=0$ locus stays put, so the new intersection of the two loci sits above and to the left of E.*

Thus an investment tax of $\gamma$ shifts the $\dot{K}=0$ locus up by $\gamma$. The $\dot{q}=0$ locus is unaffected. See the figure.

$K$, the stock of capital, cannot jump at the time of the implementation of the tax. Thus $q$ must jump up so that the economy is on the new saddle path at point A. Intuitively, because the tax will reduce investment, it means that profits (neglecting the tax) will eventually be higher, and thus that existing capital is more valuable. The economy then moves up the new saddle path until it reaches point $E_{\mathrm{NEW}}$. The capital stock is permanently lower and the pretax market value of capital is equal to $1+\gamma$; the after-tax market value is again equal to one.

## Problem 9.8

The important point is that $q$ is anticipated to jump up discontinuously at the time of the capital levy, time $T$. Consider what is required, if there is a market for shares in firms, for individuals to be willing to hold those shares through the interval where the one-time tax on capital holdings is imposed. Consider the market value of capital an instant, $\varepsilon$, before the levy and an instant after the levy and then look at what happens as $\varepsilon$ goes to zero. The key point is that the market value of capital an instant before the levy, $q(T-\varepsilon)$, must equal $(1-f)$ times the market value of capital an instant after the levy. If it did not – considering the levy – holders of shares in firms would be expecting capital losses that they could avoid. Therefore, $q(T-\varepsilon)$ must equal $(1-f)q(T+\varepsilon)$ or

$$(1)\quad q(T-\varepsilon)/q(T+\varepsilon)=(1-f).$$

For example, if $f=0.10$ or ten percent, then the value of $q$ an instant before the levy must equal 90 percent of its value an instant after the levy. Thus at time $T$, $q$ jumps up to close that 10 percent gap. In addition, that jump must put the economy somewhere on the saddle path for the economy to return to a stable equilibrium.

Thus at the time of the news, $q$ must jump down, putting the economy at a point such as A in the figure at right. The economy is then in a region where both $q$ and $K$ are falling. Thus between the time of the news and the time the levy is imposed, the market value of capital and the capital stock are falling. Intuitively, firms begin decumulating capital in anticipation of the one-time levy.

Point A must be chosen so that at the time of the levy, $q$ can jump up by the required amount discussed above and that required jump must put the economy right on the saddle path. The stock of capital does not jump at the time of the levy. Thus at time $T$, the economy jumps from a point such as B to a point such as C where $q_B/q_C=(1-f)$.

![Figure 9-5](../images/chapter9/fig9-5-anticipated-capital-levy.png)

*Anticipating a capital levy: at the news $q$ drops to A, $q$ and $K$ then both fall until at time $T$ the economy jumps from B to C on the saddle path, and afterwards it moves down the saddle path back to E with $K$ restored.*

After the time of the levy, the economy moves down the saddle path, eventually returning to the original equilibrium at point E. Intuitively, after the one-time tax, because $K$ is now lower, profits are higher and so investment is attractive once again. Thus the capital stock begins rising back to its initial level.

## Problem 9.9

**(a)** The evolution of the stock of housing is given by

$$(1)\quad \dot{H}=I(p_H)-\delta H.$$

Thus the condition required for $\dot{H}=0$ is given by $I(p_H)=\delta H$. That is, for the stock of housing to remain constant, new investment in housing – which is an increasing function of the real price of housing – must exactly offset depreciation of the existing housing stock. Differentiating both sides of this expression with respect to $H$ gives us the following slope of the $\dot{H}=0$ locus:

$$(2)\quad I'(p_H)\mathrm{d}p_H/\mathrm{d}H=\delta,$$

or

$$(3)\quad \mathrm{d}p_H/\mathrm{d}H=\delta/I'(p_H)>0.$$

Since $I'(p_H)>0$, the $\dot{H}=0$ locus is upward-sloping in $(H,p_H)$ space.

Rental income plus capital gains must equal the exogenous rate of return, $r$, or

$$(4)\quad \frac{R(H)+\dot{p}_H}{p_H}=r.$$

Solving equation (4) for $\dot{p}_H$ yields

$$(5)\quad \dot{p}_H=rp_H-R(H).$$

Therefore the condition required for $\dot{p}_H=0$ is $rp_H-R(H)=0$ or $p_H=R(H)/r$. Differentiating both sides of this expression with respect to $H$ gives us the following slope of the $\dot{p}_H=0$ locus:

$$(6)\quad \mathrm{d}p_H/\mathrm{d}H=R'(H)/r.$$

Since $R'(H)<0$ – rent is a decreasing function of the stock of housing – the $\dot{p}_H=0$ locus is downward-sloping in $(H,p_H)$ space.

**(b)** Since $I'(p_H)>0$, then from equation (1), $\dot{H}$ is increasing in $p_H$. This means that above the $\dot{H}=0$ locus, $\dot{H}>0$ and so $H$ is rising. Intuitively, at a given $H$, if $p_H$ is higher than the price necessary to keep the stock of housing constant, investment – which is an increasing function of $p_H$ – is higher than necessary to offset depreciation. Thus the stock of housing is rising above the $\dot{H}=0$ locus. Similarly, below the $\dot{H}=0$ locus, $\dot{H}<0$ and so $H$ is falling. Intuitively, $p_H$ and thus investment are too low to offset depreciation and keep the stock of housing constant at a given $H$. Thus the stock of housing is falling below the $\dot{H}=0$ locus.

![Figure 9-6](../images/chapter9/fig9-6-housing-phase-diagram.png)

*The two loci in $(H,p_H)$ space: the $\dot{H}=0$ locus slopes up and the $\dot{p}_H=0$ locus slopes down, and the arrows record that $H$ falls below the upward-sloping locus while $p_H$ falls to the left of the downward-sloping one.*

Since $R'(H)<0$, then from equation (5), $\dot{p}_H$ is increasing in $H$. This means that to the right of the $\dot{p}_H=0$ locus, $\dot{p}_H>0$ and so $p_H$ is rising. Intuitively, at a given $p_H$, if $H$ is higher – and thus rent lower – than the level necessary to keep the price of housing constant, this lower rent must be offset by capital gains – a rising $p_H$ – if investors are to earn the required exogenous return of $r$. Similarly, to the left of the $\dot{p}_H=0$ locus, $\dot{p}_H<0$ and so $p_H$ is falling. If $H$ is lower – and thus rent higher – than the level necessary to keep the price of housing constant, this higher rent must be offset by capital losses for investors to earn the rate of return $r$.

**(c)** The $\dot{p}_H=0$ locus is defined by $p_H=R(H)/r$. A rise in $r$ means that the $p_H$ that makes $\dot{p}_H=0$ is now lower at a given $H$. Thus the new $\dot{p}_H$ locus lies below the old one. In addition, the slope of the $\dot{p}_H=0$ locus is $R'(H)/r$ and so the rise in $r$ makes the slope less negative. Thus the new $\dot{p}_H=0$ locus is flatter than the old one. The $\dot{H}=0$ locus is defined by $I(p_H)=\delta H$. Since $r$ does not appear in this equation, the $\dot{H}=0$ locus is unaffected.

At the time of the increase in $r$, $H$ – the stock of existing housing – cannot jump discontinuously. The real price of housing, $p_H$, must jump down to put the economy on the new saddle path. In the figure, at the time of the rise in $r$, the economy jumps from point E to point A.

![Figure 9-7](../images/chapter9/fig9-7-rise-in-the-interest-rate.png)

*A higher required return $r$ shifts the $\dot{p}_H=0$ locus down and flattens it, leaving the $\dot{H}=0$ locus in place: $p_H$ jumps down from E to A, and the economy then climbs the new saddle path to the new intersection of the two loci.*

The discontinuous downward jump in $p_H$ causes the amount of investment to jump down. Thus investment is no longer enough to offset depreciation at the initial value of $H$ – we are below the $\dot{H}=0$ locus – and so the stock of housing begins to fall. As $H$ begins to fall, rent begins to rise since $R'(H)<0$. As the economy moves up the new saddle path, the real price of housing is rising. This means that investment is rising back up since $I'(p_H)>0$. The economy eventually reaches point $E_{\mathrm{NEW}}$ where $p_H$ is constant at a new lower level and thus investment is constant at a new lower level. In addition, the stock of housing is constant at a new lower level. Finally, rent is higher.

**(d)** An important point is that the dynamics of the system are still governed by the original $\dot{p}_H=0$ and $\dot{H}=0$ loci until the actual time of the increase in $r$. At the time of the change, $H$ cannot jump and, importantly, neither can $p_H$. If $p_H$ did jump, an instant before the rise in $r$, people would be expecting capital gains or losses that could be arbitraged away. Thus right at the time of the increase in $r$, the economy must be somewhere on the new saddle path.

At the time of the news, since the stock of housing, $H$, cannot jump, $p_H$ must jump down so that the economy is at a point such as A in the figure at right. The economy is then below the $\dot{H}=0$ locus and so $H$ is falling. Intuitively, the price of housing is now lower and thus so is investment. It is no longer high enough to offset depreciation at the initial level of $H$ and so $H$ begins to fall. The economy is also to the left of the $\dot{p}_H=0$ locus – this locus does not shift until the rise in $r$ occurs – and so $p_H$ is falling. Thus between the time of the news and the time of the increase in $r$, $H$ is falling and so rent, $R$, is increasing. In addition, $p_H$ is falling and thus investment, which jumped down initially, continues to fall.

![Figure 9-8](../images/chapter9/fig9-8-anticipated-rise-in-the-interest-rate.png)

*Anticipating the rise in $r$: $p_H$ drops to A at the time of the news, $p_H$ and $H$ then both fall until the higher $r$ arrives, at which point the economy is at B on the new saddle path and climbs to the new intersection.*

Right at the time of the increase in $r$, the $\dot{p}_H=0$ locus shifts to the left and becomes flatter. The economy is at a point such as B on the new saddle path. The economy is still below the $\dot{H}=0$ locus and thus the stock of housing continues to fall while rent, $R$, continues to rise. The economy is now to the right of the relevant $\dot{p}_H=0$ locus, however, and so the real price of housing begins to rise and thus so does investment. The economy moves up the new saddle path until it reaches a new long-run equilibrium at point $E_{\mathrm{NEW}}$. At this new long-run equilibrium, $H$ is lower, $R$ is higher, $p_H$ is lower and $I$ is lower.

**(e)** Adjustment costs are not internal in this model. There are no direct costs of building housing in this setup. Internal costs are, as the text explains, the actual cost of building the new capital (here, housing) which can include the cost of training workers to do it and so on. This model exhibits external adjustment costs. As firms undertake more investment in housing, the real price of housing adjusts so that individuals do not wish to invest or disinvest at infinite rates.

**(f)** The $\dot{H}=0$ locus is not horizontal because investment depends on the real price of housing, $p_H$. Depreciation is proportional to the stock of housing and thus is higher at higher levels of $H$. Therefore, to keep $H$ constant at higher levels of $H$ requires more investment. But in order to have more investment, the price of housing must be higher since $I'(p_H)>0$. This means that the $\dot{H}=0$ locus is upward-sloping.

## Problem 9.10

**(a)** The costs of adjustment are now given by $C(\dot{\kappa}/\kappa)\kappa$. Since the capital-accumulation equation is given by $\dot{\kappa}=I-\delta\kappa$, this can be written as $C((I/\kappa)-\delta)\kappa$. The firm's profits at time $t$ are $\pi(K(t))\kappa(t)-I(t)-C([I(t)/\kappa(t)]-\delta)\kappa(t)$. Thus the present-value Hamiltonian is

$$(1)\quad H(\kappa(t),I(t))=\pi(K(t))\kappa(t)-I(t)-C\left(\frac{I(t)}{\kappa(t)}-\delta\right)\kappa(t)+q(t)\left[I(t)-\delta\kappa(t)\right].$$

**(b)** The first condition characterizing the optimum is that the derivative of the Hamiltonian with respect to the control variable at each point is zero. Here, the control variable is investment and thus

$$(2)\quad \frac{\partial H(\kappa(t),I(t))}{\partial I(t)}=-1-C'\left(\frac{\dot{\kappa}(t)}{\kappa(t)}\right)\frac{1}{\kappa(t)}\kappa(t)+q(t)=0.$$

The second condition is that the derivative of the Hamiltonian with respect to the state variable equals the discount rate times the costate variable minus the derivative of the costate variable with respect to time. Since the state variable is the capital stock, we have

$$(3)\quad \frac{\partial H(\kappa(t),I(t))}{\partial\kappa(t)}=\pi(K(t))-C'\left(\frac{\dot{\kappa}(t)}{\kappa(t)}\right)\left(\frac{-I(t)}{\kappa(t)^{2}}\right)\kappa(t)-C\left(\frac{\dot{\kappa}(t)}{\kappa(t)}\right)-\delta q(t)=rq(t)-\dot{q}(t).$$

The final condition is the transversality condition. The limit as $t$ goes to infinity of the present value of the costate variable times the state variable must be zero. Thus, we have

$$(4)\quad \lim_{t\to\infty}e^{-rt}q(t)\kappa(t)=0.$$

**(c)** Equation (2) states that each firm invests to the point at which the purchase price of capital plus the marginal adjustment cost equals the value of capital: $1+C'(\dot{\kappa}/\kappa)=q$. Since $C'(\dot{\kappa}/\kappa)$ is increasing in $\dot{\kappa}/\kappa$, this condition implies that $\dot{\kappa}/\kappa$ is increasing in $q$. And since $C'(0)$ is zero, it also implies that $\dot{\kappa}/\kappa$ is zero when $q$ equals one. Finally, note that since $q$ is the same for all firms, all firms choose the same value of $\dot{\kappa}/\kappa$. Thus the growth rate of the aggregate capital stock, $\dot{K}/K$, is given by the value of $\dot{\kappa}/\kappa$ that satisfies (2). Putting this information together, we can write

$$(5)\quad \dot{K}(t)/K(t)=f(q(t))\qquad f(1)=0,\ f'(\bullet)>0,$$

where $f(q)$ is the value of $\dot{K}/K$ that satisfies $C'(\dot{K}/K)=q-1$: $f(q)=C'^{-1}(q-1)$. Equation (5) implies that $K$ is increasing when $q>1$, decreasing when $q<1$ and constant when $q=1$. Thus the $\dot{K}=0$ locus is a horizontal line at $q=1$ when drawn in $(K,q)$ space.

**(d)** Rearranging equation (3) to solve for $\dot{q}(t)$ yields

$$(6)\quad \dot{q}(t)=(r+\delta)q(t)-\left[\pi(K(t))+C'\left(\frac{\dot{\kappa}(t)}{\kappa(t)}\right)\left(\frac{I(t)}{\kappa(t)}\right)-C\left(\frac{\dot{\kappa}(t)}{\kappa(t)}\right)\right].$$

To simplify this expression, note first that $1/\kappa$ equals $(\dot{\kappa}+\delta\kappa)/\kappa$ or $(\dot{\kappa}/\kappa)+\delta$. In addition, as we just showed, the growth rate of the representative firm's capital stock, $\dot{\kappa}/\kappa$, is the same as the growth rate of the industry-wide capital stock, $\dot{K}/K$. Thus we can rewrite equation (6) as

$$(7)\quad \dot{q}(t)=(r+\delta)q(t)-\left[\pi(K(t))+C'\left(\frac{\dot{K}(t)}{K(t)}\right)\left(\frac{\dot{K}(t)}{K(t)}+\delta\right)-C\left(\frac{\dot{K}(t)}{K(t)}\right)\right].$$

We can now use equation (5), $\dot{K}/K=f(q)$, to substitute for $\dot{K}/K$, and then use the fact that the definition of $f(\bullet)$ implies $C'(f(q))=q-1$. This yields

$$(8)\quad \dot{q}(t)=(r+\delta)q(t)-\left[\pi(K(t))+\left[q(t)-1\right]\left[f(q(t))+\delta\right]-C\left(f(q(t))\right)\right]\equiv G(K(t),q(t)).$$

**(e)** The condition $G(K,q)=0$ implicitly defines the locus of points in $(K,q)$ space for which $\dot{q}$ is zero. To see how $q$ varies with $K$ along this locus, we therefore implicitly differentiate this condition with respect to $K$. This yields

$$(9)\quad G_K(K,q)+G_q(K,q)\frac{\mathrm{d}q}{\mathrm{d}K}\Big|_{\dot{q}=0}=0,$$

or

$$(10)\quad \frac{\mathrm{d}q}{\mathrm{d}K}\Big|_{\dot{q}=0}=\frac{-G_K(K,q)}{G_q(K,q)},$$

where subscripts denote partial derivatives and $\mathrm{d}q/\mathrm{d}K\Big|_{\dot{q}=0}$ denotes the derivative of $q$ with respect to $K$ along the $\dot{q}=0$ locus.

Using equation (8) to compute the derivatives in (10) yields

$$(11)\quad G_K(K,q)=-\pi'(K),$$

and

$$(12)\quad G_q(K,q)=(r+\delta)-\left[(q-1)f'(q)+(f(q)+\delta)-C'(f(q))f'(q)\right]=r-f(q),$$

where we again use the fact that $C'(f(q))=q-1$.

Substituting equations (11) and (12) into equation (10) gives us

$$(13)\quad \frac{\mathrm{d}q}{\mathrm{d}K}\Big|_{\dot{q}=0}=\frac{\pi'(K)}{r-f(q)}.$$

Note that $f(q)$ is zero when $q$ equals one. Thus the slope of the $\dot{q}=0$ locus at the point where $q=1$ is simply $\pi'(K)/r$. Note that at this particular point, this slope is exactly the same as the slope of the $\dot{q}=0$ locus in the version of the model in the text where adjustment costs took the form $C(\dot{\kappa})$.

## Problem 9.11

**(a)** One of the conditions for optimization is that the marginal revenue product of capital, $\pi(K(t))$, equals its user cost, $rq(t)-\dot{q}(t)$. Rearranging this condition gives us the following equation of motion for $q$:

$$(1)\quad \dot{q}(t)=rq(t)-\pi(K(t)).$$

Substituting the profit function, $\pi(K)=a-bK$, into equation (1) gives us

$$(2)\quad \dot{q}(t)=rq(t)-a+bK(t).$$

The $\dot{q}=0$ locus is therefore given by

$$(3)\quad rq-a+bK=0,$$

or solving for $q$ as a function of $K$, we have

$$(4)\quad q=(a-bK)/r.$$

So the $\dot{q}=0$ locus has a constant slope of $-b/r$.

To find the long-run-equilibrium value of $K$, we need to find the intersection of the $\dot{q}=0$ locus – as given by equation (4) – and the $\dot{K}=0$ locus. The $\dot{K}=0$ locus is given by $q=1$, which means that we already know that the long-run-equilibrium value of $q$, $q^*$, is one. Substituting $q=1$ into equation (4) and solving for $K^*$ gives us

$$(5)\quad K^*=(a-r)/b.$$

We can now use the method of Section 2.6 to find the slope of the saddle path. We first need to solve for the equation of motion of $K(t)$. One of the conditions for optimization is that each firm invests to the point at which the purchase price of capital (which is fixed at one), plus the marginal adjustment cost, equals the value of capital, $q$. We are assuming quadratic costs of adjustment, $C(\dot{\kappa})=\alpha\dot{\kappa}^{2}/2$, and thus the marginal adjustment cost is

$$(6)\quad \partial C(\dot{\kappa})/\partial\dot{\kappa}=\alpha\dot{\kappa}.$$

Thus we have $1+\alpha\dot{\kappa}=q$, which implies

$$(7)\quad \dot{\kappa}=(q-1)/\alpha.$$

Since $q$ is the same for all firms, all firms choose the same value of investment, $\dot{\kappa}$. Thus the rate of change of the aggregate capital stock, $\dot{K}$, is given by

$$(8)\quad \dot{K}=N(q-1)/\alpha,$$

where $N$ is the number of firms.

Define $\tilde{q}=q-q^*$ and $\tilde{K}=K-K^*$. Since $q^*$ and $K^*$ are constants, $\dot{q}$ and $\dot{K}$ are equivalent to $\dot{\tilde{q}}$ and $\dot{\tilde{K}}$ respectively. Thus we can rewrite the equations of motion, equations (2) and (8), as

$$(9)\quad \dot{\tilde{q}}=rq-a+bK,\qquad\text{and}\qquad (10)\quad \dot{\tilde{K}}=N(q-1)/\alpha.$$

Dividing both sides of equation (9) by $\tilde{q}$ gives us

$$(11)\quad \frac{\dot{\tilde{q}}}{\tilde{q}}=\frac{rq-a+bK}{\tilde{q}}.$$

From equation (5), we can write

$$(12)\quad \tilde{K}=(bK-a+r)/b,$$

or rearranging to solve for $bK$:

$$(13)\quad bK=b\tilde{K}+a-r.$$

Substituting equation (13) into equation (10) gives us

$$(14)\quad \frac{\dot{\tilde{q}}}{\tilde{q}}=\frac{rq-a+b\tilde{K}+a-r}{\tilde{q}}=\frac{r(q-1)}{\tilde{q}}+\frac{b\tilde{K}}{\tilde{q}}=r+b\frac{\tilde{K}}{\tilde{q}},$$

where we have used the fact that $q^*=1$ so that $\tilde{q}\equiv q-q^*=q-1$.

Dividing both sides of equation (10) by $\tilde{K}$ and noting that $q^*=1$ we have

$$(15)\quad \frac{\dot{\tilde{K}}}{\tilde{K}}=\frac{N}{\alpha}\frac{\tilde{q}}{\tilde{K}}.$$

Equations (14) and (15) imply that the growth rates of $\tilde{q}$ and $\tilde{K}$ depend only on the ratio of $\tilde{q}$ to $\tilde{K}$. Given this, consider what happens if the values of $q$ and $K$ are such that $\tilde{q}$ and $\tilde{K}$ are falling at the same rate. This implies that the ratio of $\tilde{q}$ to $\tilde{K}$ is not changing, and thus that their growth rates are not changing. Thus $\tilde{q}$ and $\tilde{K}$ continue to fall at equal rates. In terms of a phase diagram, from a point at which $\tilde{q}$ and $\tilde{K}$ are falling at equal rates, the economy simply moves along a straight-line saddle path to $(K^*,q^*)$ with the distance from $(K^*,q^*)$ falling at a constant rate.

Let $\mu$ denote $\dot{\tilde{K}}/\tilde{K}$. Then equation (15) implies

$$(16)\quad \mu=\frac{N}{\alpha}\frac{\tilde{q}}{\tilde{K}},$$

or solving for the ratio of $\tilde{q}$ to $\tilde{K}$:

$$(17)\quad \frac{\tilde{q}}{\tilde{K}}=\frac{\alpha\mu}{N}.$$

From equation (14), the condition that $\dot{\tilde{q}}/\tilde{q}$ always equals $\dot{\tilde{K}}/\tilde{K}$ is thus

$$(18)\quad \mu=r+(bN/\alpha\mu),$$

or

$$(19)\quad \alpha\mu^{2}-\alpha r\mu-bN=0.$$

Using the quadratic formula to solve for $\mu$ yields

$$(20)\quad \mu=\frac{\alpha r\pm\sqrt{\alpha^{2}r^{2}+4\alpha bN}}{2\alpha}=\frac{r\pm\sqrt{r^{2}+(4bN/\alpha)}}{2}.$$

If $\mu$ is positive, then $\tilde{q}(t)=q(t)-q^*$ and $\tilde{K}(t)=K(t)-K^*$ are growing. That is, instead of moving along a straight line toward $(K^*,q^*)$, the economy is moving on a straight line away from $(K^*,q^*)$. Thus $\mu$ must be negative and hence

$$(21)\quad \mu_1=\frac{r-\sqrt{r^{2}+(4bN/\alpha)}}{2}.$$

Thus equation (17) with $\mu=\mu_1$ tells us how $q$ and $K$ must be related on the saddle path. Substituting equation (21) into equation (17) gives us

$$(22)\quad \frac{\tilde{q}}{\tilde{K}}\equiv\frac{q-q^*}{K-K^*}=\frac{\alpha\left[r-\sqrt{r^{2}+(4bN/\alpha)}\right]}{2N},$$

or solving for $q$ as a function of $K$:

$$(23)\quad q=q^*+\alpha\left[\frac{r-\sqrt{r^{2}+(4bN/\alpha)}}{2N}\right](K-K^*).$$

Thus, the slope of the saddle path is

$$(24)\quad \frac{\partial q}{\partial K}\Big|_{\mathrm{sp}}=\alpha\left[\frac{r-\sqrt{r^{2}+(4bN/\alpha)}}{2N}\right]<0.$$

## Problem 9.12

**(a)** Consider the situation in which $a(t+\tau)$ is certain to equal $E_t[a(t+\tau)]$ for all $\tau\ge 0$ so that there is no uncertainty. The value of $q$ at some date $t+\tau$ can then be written as the value of $q$ in period $t$ plus the "sum" of all the changes in $q$ from time $t$ to time $t+\tau$. More formally:

$$(1)\quad \hat{q}(t+\tau,t)=q(t)+\int_{s=t}^{\tau}\dot{\hat{q}}(t+s,t)\,\mathrm{d}s,$$

where $\hat{q}(t+\tau,t)$ denotes the path of $q$ when $a$ is certain to equal its expected value. Since $\dot{q}=rq-\pi(K)$, then with this profit function we have $\dot{q}=rq-a+bK$. Thus equation (1) can be written as

$$(2)\quad \hat{q}(t+\tau,t)=q(t)+\int_{s=t}^{\tau}\left[r\hat{q}(t+s,t)-E_t\left[a(t+s)\right]+b\hat{K}(t+s,t)\right]\mathrm{d}s,$$

where we have substituted in for $a(t+s)=E_t[a(t+s)]$ and where $\hat{K}(\bullet)$ denotes the path of $K$ given that $a$ is certain to equal its expected value.

Now consider the situation in which $a(t+\tau)$ is uncertain. Then the expected value, as of time $t$, of $q$ at some future date $t+\tau$ can be written as the value of $q$ in period $t$ plus the "sum" of all the expected changes in $q$ from time $t$ to time $t+\tau$. More formally:

$$(3)\quad E_t\left[q(t+\tau)\right]=q(t)+\int_{s=t}^{\tau}E_t\left[\dot{q}(t+s)\right]\mathrm{d}s.$$

Since equation (9.34) in the text, $E_t[\dot{q}(t)]=rq(t)-\pi(K(t))$, holds in all periods and since $\pi(K(t))=a-bK(t)$, we can write

$$(4)\quad E_{t+s}\left[\dot{q}(t+s)\right]=rq(t+s)-a(t+s)+bK(t+s).$$

Taking the expected value, as of information available at time $t$, of both sides of equation (4) yields

$$(5)\quad E_t\left[\dot{q}(t+s)\right]=rE_t\left[q(t+s)\right]-E_t\left[a(t+s)\right]+bE_t\left[K(t+s)\right],$$

where we have used the law of iterated projections so that $E_tE_{t+s}[\dot{q}(t+s)]=E_t[\dot{q}(t+s)]$. Substituting equation (5) into equation (3) gives us

$$(6)\quad E_t\left[q(t+\tau)\right]=q(t)+\int_{s=t}^{\tau}\left[rE_t\left[q(t+s)\right]-E_t\left[a(t+s)\right]+bE_t\left[K(t+s)\right]\right]\mathrm{d}s.$$

If $E_t[q(t+\tau)]=\hat{q}(t+\tau,t)$ for all $\tau\ge 0$, then the right-hand sides of equations (2) and (6) must be equal for all $\tau\ge 0$. Thus

$$(7)\quad \begin{aligned} &q(t)+\int_{s=t}^{\tau}\left[r\hat{q}(t+s,t)-E_t\left[a(t+s)\right]+b\hat{K}(t+s,t)\right]\mathrm{d}s= \\ &q(t)+\int_{s=t}^{\tau}\left[rE_t\left[q(t+s)\right]-E_t\left[a(t+s)\right]+bE_t\left[K(t+s)\right]\right]\mathrm{d}s. \end{aligned}$$

Again, using $E_t[q(t+\tau)]=\hat{q}(t+\tau,t)$ for all $\tau\ge 0$, this simplifies to

$$(8)\quad b\int_{s=t}^{\tau}\hat{K}(t+s,t)\,\mathrm{d}s=b\int_{s=t}^{\tau}E_t\left[K(t+s)\right]\mathrm{d}s.$$

Canceling the $b$'s and using Leibniz's rule to take the derivative of both sides of equation (8) with respect to $\tau$ gives us

$$(9)\quad K(t+\tau,t)=E_t\left[K(t+\tau)\right].$$

Equation (9) holds for all $\tau\ge 0$.

**(b)** Consider the situation in which $a(t+\tau)$ is certain to equal $E_t[a(t+\tau)]$ for all $\tau\ge 0$ so that there is no uncertainty. Then from equation (9.24) in the text, we can write the market value of capital at time $t$ as the present value of its future marginal revenue products and so

$$(10)\quad \hat{q}(t,t)=\int_{\tau=0}^{\infty}e^{-r\tau}\left[E_t\left[a(t+\tau)\right]-b\hat{K}(t+\tau,t)\right]\mathrm{d}\tau,$$

where we have used the facts that $\pi(K)=a-bK$ and $a(t+\tau)=E_t[a(t+\tau)]$. Now $\hat{q}(t,t)$ denotes the value of $q$ given that $a$ always equals its expected value and $\hat{K}(t+\tau,t)$ has the same meaning as in part (a). It is the path of $K$ given that $a$ is always certain to equal its expected value.

Now consider the situation where $a(t+\tau)$ is uncertain. Then, using $\pi(K)=a-bK$, equation (9.32) in the text becomes

$$(11)\quad q(t)=\int_{\tau=0}^{\infty}e^{-r\tau}\left[E_t\left[a(t+\tau)\right]-bE_t\left[K(t+\tau)\right]\right]\mathrm{d}\tau.$$

As shown in part (a), if $E_t[q(t+\tau)]=\hat{q}(t+\tau,t)$ for all $\tau\ge 0$, then $E_t[K(t+\tau)]=\hat{K}(t+\tau,t)$ for all $\tau\ge 0$. This means that the right-hand sides of equations (10) and (11) are equal and so $q(t)=\hat{q}(t,t)$. That is, for the case in which $\pi$ is linear and the uncertainty concerns the intercept of the $\pi$ function, the market value of capital is the same with the uncertainty as it is if the future values of the $\pi$ function are certain to equal their expected values.

Even with uncertainty, each firm invests to the point at which the cost of acquiring a unit of new capital equals the market value of capital. That is, investment satisfies

$$(12)\quad 1+C'(I(t))=q(t).$$

Since $C=\alpha I^{2}/2$, $C'(I)=\alpha I$. In addition, as we have just shown, $q(t)=\hat{q}(t,t)$. Thus equation (12) can be rewritten as

$$(13)\quad 1+\alpha I(t)=\hat{q}(t,t).$$

By definition, the change in each firm's capital stock is equal to $I(t)$. Since each firm faces the same $\hat{q}(t,t)$, they choose the same level of investment. Thus the change in the aggregate capital stock is given by $\dot{K}(t)=NI(t)$, where $N$ is the number of firms. Substituting this expression into equation (13) yields

$$(14)\quad 1+\alpha\dot{K}(t)/N=\hat{q}(t,t).$$

Solving (14) for $\dot{K}(t)$ gives us

$$(15)\quad \dot{K}(t)=N\left[\hat{q}(t,t)-1\right]/\alpha$$

Under these special circumstances – when $\pi$ is linear, the uncertainty concerns the intercept of the $\pi$ function, and adjustment costs are quadratic – investment is the same with the uncertainty as it is if the future values of the $\pi$ function are equal to their expected values with certainty.

## Problem 9.13

**(a)** The equation of motion for the market value of capital, $q$, is given by

$$(1)\quad \dot{q}(t)=rq(t)-\pi(K(t)),$$

where $\pi'(\bullet)<0$. The condition required for $\dot{q}=0$ is given by

$$(2)\quad q=\pi(K)/r.$$

A permanent upward shift of the $\pi(\bullet)$ function means that at any given $K$, the value of $q$ that makes $\dot{q}=0$ is higher. Assuming $\pi'(K)$ is still the same for any given $K$, the $\dot{q}=0$ locus shifts up without a change in slope. Since neither $c^{+}$ nor $c^{-}$ changes, the range of $q$ for which $\dot{K}=0$ is unchanged.

The economy starts at point $E^{+}$ in the figure at right, with a capital stock equal to $K_1$ and $q=1+c^{+}$. The $\dot{q}=0$ locus then shifts up. The stock of capital, $K$, cannot jump discontinuously at the time of the upward shift of the $\pi(\bullet)$ function.

![Figure 9-9](../images/chapter9/fig9-9-phase-diagram-of-the-baseline-case.png)

*Shift of the profit function: the $\dot{q}=0$ locus shifts up, $q$ jumps to A on the new saddle path, and then $K$ rises and $q$ falls until the economy reaches $E^{+}_{\mathrm{NEW}}$, where $q$ is back to $1+c^{+}$ and the capital stock is permanently higher at $K_1^{\mathrm{NEW}}$.*

Thus $q$ must jump to point A in the figure so that the economy is on the new saddle path. Intuitively, since the profit function has shifted up, existing capital is more valuable and so the market value of capital rises.

The economy then moves down the new saddle path with $K$ rising and $q$ falling. Intuitively, the higher market value of capital encourages investment and so the capital stock begins rising. As it does so, profits fall and thus so does the market value of capital. This process continues until we reach $E^{+}_{\mathrm{NEW}}$, at which point $q$ has returned to $1+c^{+}$ and the capital stock is permanently higher at $K_1^{\mathrm{NEW}}$.

**(b)** A permanent rise in the interest rate means that at any given $K$, the value of $q$ that makes $\dot{q}=0$ is lower; see equation (2). Thus the $\dot{q}=0$ locus shifts down. Since neither $c^{+}$ nor $c^{-}$ changes, the range of $q$ for which $\dot{K}=0$ is unchanged.

The economy starts at point $E^{+}$ in the figure at right, with $q=1+c^{+}$ capital equal to $K_1$.

![Figure 9-10](../images/chapter9/fig9-10-permanent-rise-in-the-interest-rate.png)

*A permanent rise in $r$: the $\dot{q}=0$ locus shifts down without a change in slope, and since $K$ cannot jump, $q$ falls to A at the initial capital stock $K_1$; if the shift is small enough, $q$ stays above $1-c^{-}$ and there are no further dynamics.*

At the time of the rise in $r$, $K$ cannot jump discontinuously. Thus $q$ must fall to the point on the $\dot{q}=0$ locus at the initial capital stock $K_1$. The economy moves to point A in the figure.

We will assume the fact that the rise in $r$ is "small" to imply that the new $\dot{q}=0$ locus does not shift down so much that the new value of $q$ at $K_1$ is less than $1-c^{-}$. Thus, as long as the shift of the $\dot{q}=0$ locus is small enough, $q$ is still in the range $[1-c^{-},1+c^{+}]$ and so investment does not change. The capital stock remains at $K_1$. There are no further dynamics.

**(c)** A rise in the cost of the first unit of positive investment, $c^{+}$, shifts the $1+c^{+}$ line up to $1+c^{+}_{\mathrm{NEW}}$. The range of values of $q$ for which $\dot{K}=0$ is now larger. Since $c^{+}$ does not appear in equation (2), the $\dot{q}=0$ locus is unaffected.

The economy starts at point $E^{+}$ in the figure at right with $q=1+c^{+}$ and the capital stock equal to $K_1$.

![Figure 9-11](../images/chapter9/fig9-11-rise-in-the-cost-of-positive-investment.png)

*A rise in $c^{+}$: the $1+c^{+}$ line shifts up to $1+c^{+}_{\mathrm{NEW}}$ and the $\dot{q}=0$ locus is unchanged; $q$ stays at $1+c^{+}$, now inside the wider range of values for which $\dot{K}=0$.*

Since $K$ does not jump discontinuously at the time of the rise in $c^{+}$ and since the $\dot{q}=0$ locus is unaffected, $q$ is in the range $[1-c^{-},1+c^{+}_{\mathrm{NEW}}]$ and so investment does not change. The capital stock remains at $K_1$, the market value of capital remains at $1+c^{+}$ and there are no dynamics.

**(d)** A fall in the cost of the first unit of positive investment, $c^{+}$, shifts the $1+c^{+}$ line down to $1+c^{+}_{\mathrm{NEW}}$. The range of values of $q$ for which $\dot{K}=0$ is now smaller. Since $c^{+}$ does not appear in equation (2), the $\dot{q}=0$ locus is unaffected.

The economy starts at point $E^{+}$ in the figure at right with $K=K_1$ and the market value of capital equal to $1+c^{+}$. After the fall in $c^{+}$, the initial value of $q$ is outside the range $[1-c^{-},1+c^{+}_{\mathrm{NEW}}]$. Since $K_1$ does not jump discontinuously, $q$ must fall so that the economy is on the new saddle path at point A in the figure. After $q$ jumps down, it still exceeds $1+c^{+}_{\mathrm{NEW}}$ and so investment rises; additional investment is now profitable at the initial level of the capital stock because of the drop in $c^{+}$. The economy moves down the new saddle path with $K$ rising and $q$ falling until we reach point $E^{+}_{\mathrm{NEW}}$. At that point, the capital stock is permanently higher at $K_1^{\mathrm{NEW}}$ and the market value of capital is permanently lower at $q=1+c^{+}_{\mathrm{NEW}}$.

![Figure 9-12](../images/chapter9/fig9-12-fall-in-the-cost-of-positive-investment.png)

*A fall in $c^{+}$: the $1+c^{+}$ line shifts down, $q$ is now above the new upper limit of the range for which $\dot{K}=0$, jumps down to A on the new saddle path, and then $K$ rises and $q$ falls to $E^{+}_{\mathrm{NEW}}$, where $K$ is permanently higher at $K_1^{\mathrm{NEW}}$.*

## Problem 9.14

**(a)** If the firm does not undertake the investment, its expected profits are zero. Thus we have

$$(1)\quad E[\pi^{\mathrm{NO}}]=0.$$

If the firm does undertake the investment, its expected profits are the certain payoff in period 1 plus the expected payoff in period 2 less the cost of undertaking the investment. Thus we have

$$(2)\quad E[\pi^{\mathrm{YES}}]=\pi_1+E[\pi_2]-I.$$

The firm will undertake the investment if its expected profits from doing so are greater than its expected profits from not investing, or when

$$(3)\quad E[\pi^{\mathrm{YES}}]>E[\pi^{\mathrm{NO}}],$$

or simply when

$$(4)\quad \pi_1+E[\pi_2]-I>0.$$

**(b)** Suppose the firm does not invest in period 1. Then in period 2, if $\pi_2>I$, it will invest and earn $\pi_2-I$. If $\pi_2<I$, it will not invest in period 2 and will earn zero. Thus the expected profits from not investing in period 1 are

$$(5)\quad E[\pi^{\mathrm{NO\,IN\,1}}]=\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I].$$

From equation (2), the expected profits from investing in period 1 are

$$(6)\quad E[\pi^{\mathrm{YES\,IN\,1}}]=\pi_1+E[\pi_2]-I.$$

Thus the difference in the firm's expected profits between not investing in period 1 and investing in period 1 are

$$(7)\quad E[\pi^{\mathrm{NO\,IN\,1}}]-E[\pi^{\mathrm{YES\,IN\,1}}]=\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I]-(\pi_1+E[\pi_2]-I).$$

Even if $\pi_1+E[\pi_2]-I>0$, as long as $\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I]$ is greater than $\pi_1+E[\pi_2]-I$, the firm's expected profits are higher if it does not invest in period 1 than if it does.

**(c)** The cost of waiting is that the firm foregoes any payoff in period 1. That is, it foregoes $\pi_1$ and hence

$$(8)\quad \text{cost of waiting}=\pi_1.$$

The benefit of waiting is that the firm can observe $\pi_2$, see if it is less than $I$, and decide not to invest and avoid a loss if this is the case. The expected loss that the firm avoids by waiting is equal to the probability that $\pi_2$ is less than $I$, multiplied by the expected loss given that $\pi_2<I$, which is $E[I-\pi_2\mid\pi_2<I]$. Hence

$$(9)\quad \text{benefit of waiting}=\mathrm{Prob}(\pi_2<I)E[I-\pi_2\mid\pi_2<I].$$

Note that by the definition of conditional expected values, we can write

$$(10)\quad E[\pi_2-I]=\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I]+\mathrm{Prob}(\pi_2<I)E[\pi_2-I\mid\pi_2<I].$$

Substituting this into equation (7) yields

$$(11)\quad\begin{aligned} &E[\pi^{\mathrm{NO\,IN\,1}}]-E[\pi^{\mathrm{YES\,IN\,1}}]=\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I]-\pi_1-\mathrm{Prob}(\pi_2>I)E[\pi_2-I\mid\pi_2>I] \\ &-\mathrm{Prob}(\pi_2<I)E[\pi_2-I\mid\pi_2<I].\end{aligned}$$

Note that we can write $\mathrm{Prob}(\pi_2<I)E[\pi_2-I\mid\pi_2<I]=-\mathrm{Prob}(\pi_2<I)E[I-\pi_2\mid\pi_2<I]$. Using this fact, equation (11) becomes

$$(12)\quad E[\pi^{\mathrm{NO\,IN\,1}}]-E[\pi^{\mathrm{YES\,IN\,1}}]=-\pi_1+\mathrm{Prob}(\pi_2<I)E[I-\pi_2\mid\pi_2<I].$$

Since $\pi_1$ is the cost of waiting and $\mathrm{Prob}(\pi_2<I)E[I-\pi_2\mid\pi_2<I]$ is the benefit of waiting, we do have

$$(13)\quad E[\pi^{\mathrm{NO\,IN\,1}}]-E[\pi^{\mathrm{YES\,IN\,1}}]=\text{benefit of waiting}-\text{cost of waiting}.$$

## Problem 9.15

**(a)** Consider the value of a unit of debt. It pays off one unit of output at time $t+\tau$, for all $\tau\ge 0$. The consumer values this payoff according to the marginal utility of consumption at each time $t+\tau$. Thus the value of having one unit of output at time $t+\tau$ rather than at $t$ is equal to the discounted marginal utility of consumption at time $t+\tau$ relative to the marginal utility of consumption at time $t$, which is given by $e^{-\rho\tau}u'(C(t+\tau))/u'(C(t))$. Thus the value of a unit of debt at time $t$ is simply the appropriately discounted "sum" of all the future payoffs, or

$$(1)\quad P(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\right]\mathrm{d}\tau.$$

Equity holders are the residual claimant and thus at time $t+\tau$, $\tau\ge 0$, they receive the additional profit generated by the marginal unit of capital, $\pi(K(t+\tau))$, minus the total amount paid to bond holders, which is $b$ (the total number of outstanding bonds). Again, individuals value this payoff at time $t+\tau$ according to the discounted marginal utility of consumption at time $t+\tau$ relative to the marginal utility of consumption at time $t$. Thus the value of the equity in the marginal unit of capital is

$$(2)\quad V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left(\pi(K(t+\tau))-b\right)\right]\mathrm{d}\tau.$$

**(b)** Adding equation (2) to $b$ times equation (1) gives us the following market value of the claim on the marginal unit of capital:

$$(3)\quad P(t)b+V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}bE_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\right]\mathrm{d}\tau+\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left(\pi(K(t+\tau))-b\right)\right]\mathrm{d}\tau.$$

Combining the integrals yields

$$(4)\quad P(t)b+V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left(b+\pi(K(t+\tau))-b\right)\right]\mathrm{d}\tau,$$

and thus

$$(5)\quad P(t)b+V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\pi(K(t+\tau))\right]\mathrm{d}\tau.$$

The division of financing between bonds and equity as captured by $b$, the number of outstanding bonds, does not affect the market value of the claims on the marginal unit of capital. The present discounted value of that unit of capital is determined by its expected effect on the path of profits. Since the division of $\pi(K(t+\tau))$ between bonds and equity does not affect the size of $\pi(K(t+\tau))$, it does not affect the market value of the claim on the unit of capital.

**(c)** The market value of each of the $n$ assets is given by

$$(6)\quad V_i(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}d_i(t+\tau)\right]\mathrm{d}\tau.$$

There will be $n$ equations of the form of (6). Adding these $n$ equations together gives us the following total value of the $n$ financial instruments:

$$(7)\quad V_1(t)+\ldots+V_n(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left(d_1(t+\tau)+\ldots+d_n(t+\tau)\right)\right]\mathrm{d}\tau.$$

Since $d_1(t+\tau)+\ldots+d_n(t+\tau)=\pi(K(t+\tau))$, we can rewrite equation (7) as

$$(8)\quad V_1(t)+\ldots+V_n(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\pi(K(t+\tau))\right]\mathrm{d}\tau.$$

The total market value of the $n$ financial instruments is determined by the expected effect on the path of profits of the marginal unit of capital. It does not depend upon the individual payoffs to the assets.

**(d)** The value of a unit of debt continues to be given by equation (1). The value of a unit of equity is now

$$(9)\quad V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left\{(1-\theta)\left[\pi(K(t+\tau))-b\right]\right\}\right]\mathrm{d}\tau.$$

Adding equation (9) to $b$ times equation (1) gives the following market value of the claims on the marginal unit of capital:

$$(10)\quad P(t)b+V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}bE_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\right]\mathrm{d}\tau+\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left\{(1-\theta)\left[\pi(K(t+\tau))-b\right]\right\}\right]\mathrm{d}\tau.$$

Combining the integrals yields

$$(11)\quad P(t)b+V(t)=\int_{\tau=0}^{\infty}e^{-\rho\tau}E_t\left[\frac{u'(C(t+\tau))}{u'(C(t))}\left[(1-\theta)\pi(K(t+\tau))+\theta b\right]\right]\mathrm{d}\tau.$$

Now the division of the financing between bonds and equity does matter. The number of bonds issued, $b$, does affect the market value of the claim on the marginal unit of capital. The division of the additional profits between bonds and capital does affect the size of those profits. Specifically, a switch toward debt financing increases profits since interest payments are tax deductible.
