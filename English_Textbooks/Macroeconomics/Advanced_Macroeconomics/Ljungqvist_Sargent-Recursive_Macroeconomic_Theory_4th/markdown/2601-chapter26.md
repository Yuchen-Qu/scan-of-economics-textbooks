---
title: "Chapter 26 Two Topics in International Trade"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1122–1132"
printed_pages: "1083–1093"
transcribed: "2026-12-24"
---

## Chapter 26 Two Topics in International Trade

### 26.1. Two dynamic contracting problems

This chapter studies two models in which recursive contracts are used to overcome incentive problems commonly thought to occur in international trade. The first is Andrew Atkeson's model of lending in the context of a dynamic setting that contains both a moral hazard problem due to asymmetric information and an enforcement problem due to borrowers' option to disregard the contract. It is a considerable technical achievement that Atkeson managed to include both of these elements in his contract design problem. But this substantial technical accomplishment is not just showing off. As we shall see, both the moral hazard and the self-enforcement requirement for the contract are required in order to explain the feature of observed repayments that Atkeson was after: that the occurrence of especially low output realizations prompt the contract to call for net repayments from the borrower to the lender, exactly the occasions when an unhampered insurance scheme would have lenders extend credit to borrowers.

The second is Bond and Park's model of a recursive contract that induces two countries to adopt free trade when they begin with a pair of promised values that implicitly determine the distribution of eventual welfare gains from trade liberalization. The new policy is accomplished by a gradual relaxation of tariffs, accompanied by trade concessions. Bond and Park's model of gradualism is all about the dynamics of promised values that are used optimally to manage participation constraints.

### 26.2. Moral hazard and difficult enforcement

Andrew Atkeson (1991) designed a model to explain how, in defiance of the pattern predicted by complete markets models, low output realizations in various countries in the mid-1980s prompted international lenders to ask those countries for net repayments. A complete markets model would have net flows to a borrower during periods of bad endowment shocks. Atkeson's idea was that information and enforcement problems could produce the observed outcome. Thus, Atkeson's model combines two features of the models we have seen in chapter 21: incentive problems from private information and participation constraints coming from enforcement problems.

Atkeson showed that the optimal contract handles enforcement and information problems through the shape of the repayment schedule, thereby indirectly manipulating continuation values. Continuation values respond only by updating a single state variable, a measure of resources available to the borrower, that appears in the optimum value function, which in turn is affected only through the repayment schedule. Once this state variable is taken into account, promised values do not appear as independently manipulated state variables.[1]

Atkeson's model brings together several features. He studies a "borrower" who by himself is situated like a planner in a stochastic growth model, with the only vehicle for saving being a stochastic investment technology. Atkeson adds the possibility that the planner can also borrow subject to both participation and information constraints.

A borrower lives for $t=0,1,2,\ldots$. He begins life with $Q_0$ units of a single good. At each date $t\ge0$, the borrower has access to an investment technology. If $I_t\ge0$ units of the good are invested at $t$, $Y_{t+1}=f(I_t,\varepsilon_{t+1})$ units of time $t+1$ goods are available, where $\varepsilon_{t+1}$ is an i.i.d. random variable. Let $g(Y_{t+1},I_t)$ be the probability density of $Y_{t+1}$ conditioned on $I_t$. It is assumed that increased investment shifts the distribution of returns toward higher returns.

The borrower has preferences over consumption streams ordered by

$$(1-\delta)E_0\sum_{t=0}^\infty \delta^t u(c_t) \tag{26.2.1}$$

where $\delta\in(0,1)$ and $u(\cdot)$ is increasing, strictly concave, twice continuously differentiable, and $u'(0)=+\infty$.

Atkeson used various technical conditions to render his model tractable. He assumed that for each investment $I$, $g(Y,I)$ has finite support $(Y_1,\ldots,Y_n)$, with $Y_n>Y_{n-1}>\cdots>Y_1$. He assumed that $g(Y_i,I)>0$ for all values of $I$ and all states $Y_i$, making it impossible precisely to infer $I$ from $Y$. He further assumed that the distribution $g(Y,I)$ is given by the convex combination of two underlying distributions $g_0(Y)$ and $g_1(Y)$ as follows:

$$g(Y,I)=\lambda(I)g_0(Y)+[1-\lambda(I)]g_1(Y), \tag{26.2.2}$$

where $g_0(Y_i)/g_1(Y_i)$ is monotone and increasing in $i$, $0\le\lambda(I)\le1$, $\lambda'(I)>0$, and $\lambda''(I)\le0$ for all $I$. Note that

$$g_I(Y,I)=\lambda'(I)[g_0(Y)-g_1(Y)], \tag{26.2.3}$$

where $g_I$ denotes the derivative with respect to $I$. Moreover, the assumption that increased investment shifts the distribution of returns toward higher returns implies

$$\sum_i Y_i[g_0(Y_i)-g_1(Y_i)]>0. \tag{26.2.4}$$

We shall consider the borrower's choices in three environments: (1) autarky, (2) lending from risk-neutral lenders under complete observability of the borrower's choices and complete enforcement, and (3) lending under incomplete observability and limited enforcement. Environment 3 is Atkeson's. We can use environments 1 and 2 to construct bounds on the value function for performing computations described in an appendix.

#### 26.2.1. Autarky

Suppose that there are no lenders. Thus, the "borrower" is just an isolated household endowed with the technology. The household chooses $(c_t,I_t)$ to maximize expression (26.2.1) subject to

$$c_t+I_t\le Q_t$$

$$Q_{t+1}=Y_{t+1}.$$

The optimal value function $U(Q)$ for this problem satisfies the Bellman equation

$$U(Q)=\max_{Q\ge I\ge0}\{(1-\delta)u(Q-I)+\delta\sum_{Q'}U(Q')g(Q',I)\}. \tag{26.2.5}$$

The first-order condition for $I$ is

$$-(1-\delta)u'(Q-I)+\delta\sum_{Q'}U(Q')g_I(Q',I)\le0,\quad =0\text{ if }I>0. \tag{26.2.6}$$

This first-order condition implicitly defines a rule for accumulating capital under autarky.

#### 26.2.2. Investment with full insurance

We now consider an environment in which in addition to investing $I$ in the technology, the borrower can issue Arrow securities at a vector of prices $q(Y',I)$, where we let $'$ denote next period's values, and $d(Y')$ the quantity of one-period Arrow securities issued by the borrower; $d(Y')$ is the number of units of next period's consumption good that the borrower promises to deliver. Lenders observe the level of investment $I$, and so the pricing kernel $q(Y',I)$ depends explicitly on $I$. Thus, for a promise to pay one unit of output next period contingent on next-period output realization $Y'$, for each level of $I$, the borrower faces a different price. (As we shall soon see, in Atkeson's model lenders cannot observe $I$, making it impossible to condition the price on $I$.) We shall assume that the Arrow securities are priced by risk-neutral investors who also have one-period discount factor $\delta$. This implies prices of Arrow securities

$$q(Y',I)=\delta g(Y',I), \tag{26.2.7}$$

that in turn imply that the gross one-period risk-free interest rate is $\delta^{-1}$.

In a complete markets world where there is no problem with information or enforcement, the borrower's optimal investment decision is not a function of the borrower's own holdings of the good. Instead, the optimal investment level maximizes the project's present value when evaluated at the prices for Arrow securities:

$$\max_{I\ge0}\left\{-I+\sum_{Y'}Y'q(Y',I)\right\}, \tag{26.2.8}$$

and after imposing expression (26.2.7)

$$\max_{I\ge0}\left\{-I+\delta\sum_{Y'}Y'g(Y',I)\right\}.$$

Hence, when the prices for Arrow securities are determined by risk-neutral investors, the optimal investment level maximizes the project's expected payoffs discounted at the risk-free interest rate $\delta^{-1}$. The first-order condition for $I$ is

$$\sum_{Y'}Y'g_I(Y',I)\le\delta^{-1},\quad =\delta^{-1}\text{ if }I>0; \tag{26.2.9}$$

and after invoking equation (26.2.3)

$$\lambda'(I)\sum_{Y'}Y'[g_0(Y')-g_1(Y')]\le\delta^{-1},\quad =\delta^{-1}\text{ if }I>0.$$

This condition uniquely determines the investment level $I$, since the left side is decreasing in $I$ and must eventually approach zero because of the upper bound on $\lambda(I)$.

We formulate the borrower's budget constraints recursively as

$$c-\sum_{Y'}q(Y',I^*)d(Y')+I^*\le Q \tag{26.2.10a}$$

$$Q'=Y'-d(Y'), \tag{26.2.10b}$$

where $I^*$ is the solution to investment problem (26.2.8). The optimal value $W(Q)$ for a borrower with goods $Q$ satisfies the Bellman equation

$$W(Q)=\max_{c,d(Y')}\{(1-\delta)u(c)+\delta\sum_{Y'}W[Y'-d(Y')]g(Y',I^*) \tag{26.2.11}$$

$$+\mu[Q-c+\sum_{Y'}q(Y',I^*)d(Y')-I^*]\},$$

where $\mu$ is a Lagrange multiplier on expression (26.2.10a). First-order conditions with respect to $c,d(Y')$, respectively, are

$$c:\ (1-\delta)u'(c)-\mu=0, \tag{26.2.12a}$$

$$d(Y'):\ -\delta W'[Y'-d(Y')]g(Y',I^*)+\mu q(Y',I^*)=0. \tag{26.2.12b}$$

By substituting (26.2.7) and (26.2.12a) into first-order condition (26.2.12b), we obtain

$$-W'[Y'-d(Y')]+(1-\delta)u'(c)=0,$$

and after invoking the Benveniste-Scheinkman condition, $W'(Q')=(1-\delta)u'(c')$, we arrive at the consumption-smoothing result $c'=c$. This in turn implies, via the status of $Q$ as the state variable in the Bellman equation, that $Q'=Q=Q_0$. Thus, the solution has $I$ constant over time at a level $I^*$ determined by equation (26.2.9), and $c$ and the functions $d(Y')$ satisfying

$$c+I^*=Q_0+\sum_{Y'}q(Y',I^*)d(Y') \tag{26.2.13a}$$

$$d(Y')=Y'-Q_0. \tag{26.2.13b}$$

The borrower borrows a constant $\sum_{Y'}q(Y',I^*)d(Y')$ each period, invests the same $I^*$ each period, and makes high repayments when $Y'$ is high and low repayments when $Y'$ is low. This is the standard full-insurance solution.

We now turn to Atkeson's setting where the borrower does better than under autarky but worse than with the loan contract under perfect enforcement and observable investment. Atkeson found a contract with value $V(Q)$ for which $U(Q)\le V(Q)\le W(Q)$. We shall want to compute $W(Q)$ and $U(Q)$ in order to compute the value of the borrower under the more restricted contract.

#### 26.2.3. Limited commitment and unobserved investment

Atkeson designed an optimal recursive contract that copes with two impediments to risk sharing: (1) moral hazard, that is, hidden action: the lender cannot observe the borrower's action $I_t$ that affects the probability distribution of returns $Y_{t+1}$; and (2) one-sided limited commitment: the borrower is free to default on the contract and can choose to revert to autarky at any state.

Each period, the borrower confronts a two-period-lived, risk-neutral lender who is endowed with $M>0$ in each period of his life. Each lender can lend or borrow at a risk-free gross interest rate of $\delta^{-1}$ and must earn an expected return of at least $\delta^{-1}$ if he is to lend to the borrower. The lender is also willing to borrow at this same expected rate of return. The lender can lend up to $M$ units of consumption to the borrower in the first period of his life, and could repay (if the borrower lends) up to $M$ units of consumption in the second period of his life. The lender lends $b_t\le M$ units to the borrower and gets a state-contingent repayment $d(Y_{t+1})$, where $-M\le d(Y_{t+1})$, in the second period of his life. That the repayment is state contingent lets the lender insure the borrower.

A lender is willing to make a one-period loan to the borrower, but only if the loan contract ensures repayment. The borrower will fulfill the contract only if he wants. The lender observes $Q$, but observes neither $C$ nor $I$. Next period, the lender can observe $Y_{t+1}$. He bases the repayment on that observation.

Where $c_t+I_t-b_t=Q_t$, Atkeson's optimal recursive contract takes the form

$$d_{t+1}=d(Y_{t+1},Q_t) \tag{26.2.14a}$$

$$Q_{t+1}=Y_{t+1}-d_{t+1} \tag{26.2.14b}$$

$$b_t=b(Q_t). \tag{26.2.14c}$$

The repayment schedule $d(Y_{t+1},Q_t)$ depends only on observables and is designed to recognize the limited commitment and moral hazard problems.

Notice how $Q_t$ is the only state variable in the contract. Atkeson uses the apparatus of Abreu, Pearce, and Stacchetti (1990), discussed in chapter 24, to show that the state can be taken to be $Q_t$, and that it is not necessary to keep track of the history of past $Q$'s. Atkeson obtains the following Bellman equation. Let $V(Q)$ be the optimum value of a borrower in state $Q$ under the optimal contract. Let $A=(c,I,b,d(Y'))$, all to be chosen as functions of $Q$. The Bellman equation is

$$V(Q)=\max_A\left\{(1-\delta)u(c)+\delta\sum_{Y'}V[Y'-d(Y',Q)]g(Y',I)\right\} \tag{26.2.15a}$$

subject to

$$c+I-b\le Q,\ b\le M,\ -d(Y',Q)\le M,\ c\ge0,\ I\ge0 \tag{26.2.15b}$$

$$b\le\delta\sum_{Y'}d(Y')g(Y',I) \tag{26.2.15c}$$

$$V[Y'-d(Y')]\ge U(Y') \tag{26.2.15d}$$

$$I=\arg\max_{\tilde I\in[0,Q+b]}\{(1-\delta)u(Q+b-\tilde I)+\delta\sum_{Y'}V[Y'-d(Y',Q)]g(Y',\tilde I)\}. \tag{26.2.15e}$$

Condition (26.2.15b) is feasibility. Condition (26.2.15c) is a rationality constraint for lenders: it requires that the gross return from lending to the borrower be at least as great as the alternative yield available to lenders, namely, the risk-free gross interest rate $\delta^{-1}$. Condition (26.2.15d) says that in every state tomorrow, the borrower must want to comply with the contract; thus the value of affirming the contract (the left side) must be at least as great as the value of autarky. Condition (26.2.15e) states that the borrower chooses $I$ to maximize his expected utility under the contract.

There are many value functions $V(Q)$ and associated contracts $b(Q),d(Y',Q)$ that satisfy conditions (26.2.15). Because we want the optimal contract, we want the $V(Q)$ that is the largest (hopefully, pointwise). The usual strategy of iterating on the Bellman equation, starting from an arbitrary guess $V^0(Q)$, say, 0, will not work in this case because high candidate continuation values $V(Q')$ are needed to support good current-period outcomes. But a modified version of the usual iterative strategy does work, which is to make sure that we start with a large enough initial guess at the continuation value function $V^0(Q')$. Atkeson (1988, 1991) verified that the optimal contract can be constructed by iterating to convergence on conditions (26.2.15), provided that the iterations begin from a large enough initial value function $V^0(Q)$. (See the appendix for a computational exercise using Atkeson's iterative strategy.) He adapted ideas from Abreu, Pearce, and Stacchetti (1990) to show this result.[2] In the next subsection, we shall form a Lagrangian in which the role of continuation values is explicitly accounted for.

**Binding participation constraint**

Atkeson motivated his work as an effort to explain why countries often experience capital outflows in the very-low-income periods in which they would be borrowing more in a complete markets setting. The optimal contract associated with conditions (26.2.15) has the feature that Atkeson sought: the borrower makes net repayments $d_t>b_t$ in states with low output realizations.

Atkeson establishes this property using the following argument. First, to permit him to capture the borrower's best response with a first-order condition, he assumes the following conditions about the outcomes:[3]

ASSUMPTIONS: For the optimum contract

$$\sum_i d_i[g_0(Y_i)-g_1(Y_i)]\ge0. \tag{26.2.16}$$

This makes the value of repayments increasing in investment. In addition, assume that the borrower's constrained optimal investment level is interior.

Atkeson assumes conditions (26.2.16) and (26.2.2) to justify using the first-order condition for the right side of equation (26.2.15e) to characterize the investment decision. The first-order condition for investment is

$$-(1-\delta)u'(Q+b-I)+\delta\sum_i V(Y_i-d_i)g_I(Y_i,I)=0.$$

#### 26.2.4. Optimal capital outflows under distress

To deduce a key property of the repayment schedule, we will follow Atkeson by introducing a continuation value $\tilde V$ as an additional choice variable in a programming problem that represents a form of the contract design problem. Atkeson shows how (26.2.15) can be viewed as the outcome of a more elementary programming problem in which the contract designer chooses the continuation value function from a set of permissible values.[4] Following Atkeson, let $U_d(Y_i)\equiv\tilde V(Y_i-d(Y_i))$ where $\tilde V(Y_i-d(Y_i))$ is a continuation value function to be chosen by the author of the contract. Atkeson shows that we can regard the contract author as choosing a continuation value function along with the elements of $A$, but that in the end it will be optimal for him to choose the continuation values to satisfy the Bellman equation (26.2.15a).

We follow Atkeson and regard the $U_d(Y_i)$'s as choice variables. They must satisfy $U_d(Y_i)\le V(Y_i-d_i)$, where $V(Y_i-d_i)$ satisfies the Bellman equation (26.2.15). Form the Lagrangian

$$J(A,U_d,\mu)=(1-\delta)u(c)+\delta\sum_i U_d(Y_i)g(Y_i,I) \tag{26.2.17}$$

$$+\mu_1(Q+b-c-I)$$

$$+\mu_2[\delta\sum_i d_i g(Y_i,I)-b]$$

$$+\delta\sum_i\mu_3(Y_i)g(Y_i,I)[U_d(Y_i)-U(Y_i)]$$

$$+\mu_4[-(1-\delta)u'(Q+b-I)+\delta\sum_i U_d(Y_i)g_I(Y_i,I)]$$

$$+\delta\sum_i\mu_5(Y_i)g(Y_i,I)[V(Y_i-d_i)-U_d(Y_i)],$$

where the $\mu_j$'s are nonnegative Lagrange multipliers. To investigate the consequences of a binding participation constraint, rearrange the first-order condition with respect to $U_d(Y_i)$ to get

$$1+\mu_4\frac{g_I(Y_i,I)}{g(Y_i,I)}=\mu_5(Y_i)-\mu_3(Y_i), \tag{26.2.18}$$

where $g_I/g=\lambda'(I)[\frac{g_0(Y_i)-g_1(Y_i)}{g(Y,I)}]$, which is negative for low $Y_i$ and positive for high $Y_i$. All the multipliers are nonnegative. Then evidently when the left side of equation (26.2.18) is negative, we must have $\mu_3(Y_i)>0$, so that condition (26.2.15d) is binding and $U_d(Y_i)=U(Y_i)$. Therefore, $V(Y_i-d_i)=U(Y_i)$ for states with $\mu_3(Y_i)>0$. Atkeson uses this finding to show that in states $Y_i$ where $\mu_3(Y_i)>0$, new loans $b'$ cannot exceed repayments $d_i=d(Y_i)$. This conclusion follows from the following argument. The optimality condition (26.2.15e) implies that $V(Q)$ will satisfy

$$V(Q)=\max_{I\in[0,Q+b]}\{u(Q+b-I)+\delta\sum_{Y'}V(Y'-d(Y'))g(Y',I)\}. \tag{26.2.19}$$

Using the participation constraint (26.2.15d) on the right side of (26.2.19) implies

$$V(Q)\ge\max_{I\in[0,Q+b]}\left\{u(Q+b-I)+\delta\sum_{Y'}U(Y'_i)g(Y',I)\right\}\equiv U(Q+b) \tag{26.2.20}$$

where $U$ is the value function for the autarky problem (26.2.5). In states in which $\mu_3>0$, we know that, first, $V(Q)=U(Y)$, and, second, that by (26.2.20) $V(Q)\ge U(Y+(b-d))$. But we also know that $U$ is increasing. Therefore, we must have that $(b-d)\le0$, for otherwise $U$ being increasing induces a contradiction. We conclude that for those low-$Y_i$ states for which $\mu_3>0$, $b\le d(Y_i)$, meaning that there are no capital inflows for these states.[5]

Capital outflows in bad times provide good incentives because they occur only at output realizations so low that they are more likely to occur when the borrower has undertaken too little investment. Their role is to provide incentives for the borrower to invest enough to make it unlikely that those low-output states will occur. The occurrence of capital outflows at low outputs is not called for by the complete markets contract (26.2.13b). On the contrary, the complete markets contract provides a "capital inflow" to the lender in low-output states. That the pair of functions $b_t=b(Q_t)$, $d_t=d(Y_t,Q_{t-1})$ forming the optimal contract specifies repayments in those distressed states is how the contract provides incentives for the borrower to make investment decisions that reduce the likelihood that combinations of $(Y_t,Q_t,Q_{t-1})$ will occur that trigger capital outflows under distress.

We remind the reader of the remarkable feature of Atkeson's contract that the repayment schedule and the state variable $Q$ "do all the work." Atkeson's model's contract manages to encode all history dependence in an extremely economical fashion. In the end, there is no need, as occurred in the problems that we studied in chapter 21, to add a promised value as an independent state variable.

> **[Note 1]**　To understand how Atkeson achieves this outcome, the reader should also digest the approach described in chapter 24.

> **[Note 2]**　See chapter 24 for some work with the Abreu, Pearce, and Stacchetti structure, and for how, with history dependence, dynamic programming principles direct attention to sets of continuation value functions. The need to handle a set of continuation values appropriately is why Atkeson must initiate his iterations from a sufficiently high initial value function.

> **[Note 3]**　The first assumption makes the lender prefer that the borrower would make larger rather than smaller investments. See Rogerson (1985b) for conditions needed to validate the first-order approach to incentive problems.

> **[Note 4]**　See Atkeson (1991) and chapter 24.

> **[Note 5]**　This argument highlights the important role of limited enforcement in producing capital outflows at low output realizations.
