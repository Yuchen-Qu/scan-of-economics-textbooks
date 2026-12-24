---
title: "Chapter 26 Two Topics in International Trade"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1154–1161"
printed_pages: "1115–1122"
transcribed: "2026-12-24"
---

### 26.4. Another model

Fuchs and Lippi (2006) are motivated by a vision about the nature of monetary unions that was not well captured by work in the previous literature. In particular, earlier work (1) assumed away commitment problems between members that would occur within an ongoing currency union, and (2) modeled the consequences of abandoning a currency as reversion to a worst case outcome of a repeated game played by independent monetary-fiscal authorities. The Fuchs-Lippi paper repairs both these deficiencies by (1) imposing participation constraints each period for each member within a currency union, and (2) assuming that the consequence of a breakup is to move to the *best* outcome of the game played by independent monetary-fiscal authorities.

Here is the setup. Two countries have ideal levels of a policy setting (e.g., an interest rate) that are each hit by country-specific idiosyncratic shocks. The history of these shocks is common knowledge. When not in a union, the countries play a repeated game. The best equilibrium outcome is the point to which the countries revert after a breakup. When in a union, the two countries play another repeated game. The authors model the benefit of being in the union as making it harder to effect a surprise change than it is outside it, thereby making it easier to abstain from opportunistic monetary policy that, e.g., exploits the Phillips curve to get short run benefits in exchange for long-run costs.

The authors use ‘dynamic programming squared’ to express equilibrium strategies within the currency union game in terms of the current observed shock vector and continuation values. The union chooses a ‘public good’, namely, the common policy each period. It is a weighted average of the ideal points for the two individual countries, with the weights being tilted a country whose participation constraint is binding that period. The authors show that there are three possible cases: (1) the shocks and initial continuation values are such that only country A’s constraint is binding, in which case the policy tilts toward country A’s ideal point; (2) only country B’s participation constraint is binding, in which case the policy tilts toward country B’s ideal point; (3) the continuation values and shocks are such that both countries’ participation constraints are binding. In case (3), the currency union breaks up.

Depending on specifications of functional forms, preferences, and the joint distribution of shocks, case (3) may or may not be possible. When it is, one can use the model to calculate waiting times to breakup of a union. Many currency unions have broken up in the past, an observation that could be used to help reverse engineer parameter values — something that the authors don’t do.

It is interesting to compare this model with an earlier risk-sharing model of Thomas and Worrall and Kocherlakota that we studied in chapter 21. In that model, there was no case 3 and the analogue of the union, the relationship between the firm and the worker in Thomas and Worrall or between two consumers in Kocherlakota, lasts forever. One never observes defaults along the equilibrium path. What is the source of the different outcome in the Fuchs-Lippi model? The answer hinges on the part of the payoff structure of the Fuchs-Lippi model that captures the ‘public good’ aspect of the monetary union policy choice. Both countries have to live with the same setting of a policy instrument and what one gains the other does not necessarily lose. In the chapter 21 model, each period when one person gets more, the other necessarily gets less, creating a symmetry in the participation constraints that prevents them from binding simultaneously.

### 26.5. Concluding remarks

Although substantive details differ, mechanically the models of this chapter work much like models that we studied in chapters 19, 21, and 24. The key idea is to cope with binding incentive constraints (in this case, participation constraints), partly by changing the continuation values for those agents whose incentive constraints are binding. For example, that creates “intertemporal tie-ins” that Bond and Park interpret as “gradualism.”

### A. Computations for Atkeson's model

It is instructive to compute a numerical example of the optimal contract for Atkeson’s (1988) model. Following Atkeson, we work with the following numerical example. Assume $u(c)=2c^{.5}$, $\lambda(I)=\left(\frac{I}{Y_n+2M}\right)^{.5}$, $g_i(Y_j)=\frac{\exp^{-\alpha_i Y_j}}{\sum_{k=1}^n\exp^{-\alpha_i Y_k}}$, with $n=5,Y_1=100,Y_n=200,M=100,\alpha_1=\alpha_2=-.5,\delta=.9$. Here is a version of Atkeson’s numerical algorithm:

1. First, solve the Bellman equation (26.2.5) and (26.2.6) for the autarky value $U(Q)$. Use a polynomial for the value function.[11]

2. Solve the Bellman equation for the full-insurance setting for the value function $W(Q)$ as follows. First, solve equation (26.2.9) for $I$. Then solve equation (26.2.13b) for $d(Y')=Y'-Q$ and compute $c=c(Q)$ from (26.2.13a). Since $c$ is constant, $W(Q)=u[c(Q)]$.

Now, solve the Bellman equation for the contract with limited commitment and unobserved action. First, approximate $V(Q)$ by a polynomial, using the method described in chapter 4. Next, iterate on the Bellman equation, starting from initial value function $V^0(Q)=W(Q)$ computed earlier. As Atkeson shows, it is important to start with a value function *above* $V(Q)$. We know that $W(Q)\ge V(Q)$.

Use the following steps:

1. Let $V^j(Q)$ be the value function at the $j$th iteration. Let $d$ be the vector $[d_1\ \ldots\ d_n]'$. Define

$$X(d)=\sum_i V^j(Y_i-d_i)[g_0(Y_i)-g_1(Y_i)]. \tag{26.A.1}$$

The first-order condition for the borrower’s problem (26.2.15e) is

$$-(1-\delta)u'(Q+b-I)+\delta\lambda'(I)X\ge 0,\ =0\text{ if }I>0.$$

Given a candidate continuation value function $V^j$, a value $Q$, and $b,d_1,\ldots,d_n$, solve the borrower’s first-order condition for a function

$$I=f(b,d_1,\ldots,d_n;Q).$$

Evidently, when $X(d)<0$, $I=0$. From equation (26.A.1) and the particular example,

$$I=f(b,d;Q)=\frac{\delta^2(Y_n+2M)X(d)^2}{4(1-\delta)^2+\delta^2(Y_n+2M)X(d)^2}(Q+b). \tag{26.A.2}$$

Summarize this equation in a Matlab function.

2. Use equation (26.A.2) and the constraint (26.2.15c) at equality to form

$$b=\delta\sum_i d_i g[Y_i,f(b,d)].$$

Solve this equation for a new function

$$b=m(d). \tag{26.A.3}$$

3. Write one step on the Bellman equation as

$$V^{j+1}(Q)=\max_d\left\{(1-\delta)u[Q+m(d)-f(m(d),d)]\right.$$

$$\quad+\delta\sum_i V^j(Y_i-d_i)g[Y_i,f(m(d),d)]$$

$$\quad-\sum_i\theta_i\bigl[\max(0,U(Y_i)-V^j(Y_i-d_i))\bigr]$$

$$\quad\left.-\sum_i\eta_i\max[0,-d_i-M]-\eta_0\max[0,m(d)-M]\right\}, \tag{26.A.4}$$

where $V^j(Q)$ is the value function at the $j$th iteration, and $\theta_i>0,\eta_i$ are positive penalty parameters designed to enforce the participation constraints (26.2.15d) and the restrictions on the size of borrowing and repayments. The idea is to set the $\theta_i$’s and $\eta_i$’s large enough to assure that $d$ is set so that constraint (26.2.15d) is satisfied for all $i$.

### Exercises

#### *Exercise 26.1*

Consider a version of Bond and Park’s model with $\gamma_S=.4$ and payoff functions (26.3.13a) and (26.3.13b), with

$$u_L(t_L)=-.5(t_L-.5)^2$$

$$u_W(t_L)=-.5t_L^2,$$

where $u_W(t_L)=u_L(t_L)+u_S(t_L)$.

**a.**　Compute the cutoff value $\beta_c$ from (26.3.23). For $\beta\in(\beta_c,1)$, compute $v_L^*,v_L^{**}$.

**b.**　Compute the constrained Pareto frontier. (Hint: In region II, use (26.3.35) for a grid of values $v_L$ satisfying $v_L>v_L^{**}$.)

**c.**　For a given $v_L\in(v_L^N,v_L^*)$, compute $e_S,e_S',y$.

#### *Exercise 26.2*

Consider the Bond-Park model analyzed above. Assume that in region III, $\mu_L>0,\mu_S=0$. Show that this leads to a contradiction.

> **[Note 11]**　We recommend the Schumaker shape-preserving spline mentioned in chapter 4 and described by Judd (1998).
