---
title: "Chapter 5 Linear Quadratic Dynamic Programming"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "168-194"
printed_pages: "129-155"
transcribed: "2026-12-23"
---

## Chapter 5 Linear Quadratic Dynamic Programming

### 5.1. Introduction

This chapter describes the class of dynamic programming problems in which the return function is quadratic and the transition function is linear. This specification leads to the widely used optimal linear regulator problem, for which the Bellman equation can be solved quickly using linear algebra. We consider the special case in which the return function and transition function are both time invariant, though the mathematics is almost identical when they are permitted to be deterministic functions of time.

After studying a recursive formulation and the associated Bellman equation, in section 5.5 we analyze a Lagrangian formulation that provides useful insights about how Lagrange multipliers on transition laws relate to gradients of value functions. These insights help us in chapter 19 when we study how the methods of this chapter apply to problems in which a Stackelberg leader chooses a sequence of actions to manipulate future decisions of a collection agents whose decisions depend on forecasts of the leader's decisions. In that chapter, we shall get a sharp characterization of the time inconsistency of a Stackelberg plan.

In section 5.6 we tell how the Kalman filtering problem from chapter 2 relates to the linear-quadratic dynamic programming problem. Suitably reinterpreted, formulas that solve the optimal linear regulator are the Kalman filter.

### 5.2. The optimal linear regulator problem

The undiscounted optimal linear regulator problem is to maximize over choice of $\{u_t\}_{t=0}^{\infty}$ the criterion

$$-\sum_{t=0}^{\infty}\left\{x_t'Rx_t + u_t'Qu_t\right\}, \tag{5.2.1}$$

subject to $x_{t+1} = Ax_t + Bu_t$, $x_0$ given. Here $x_t$ is an $(n \times 1)$ vector of state variables, $u_t$ is a $(k \times 1)$ vector of controls, $R$ is a positive semidefinite symmetric matrix, $Q$ is a positive definite symmetric matrix, $A$ is an $(n \times n)$ matrix, and $B$ is an $(n \times k)$ matrix.

We guess that the value function is quadratic, $V(x) = -x'Px$, where $P$ is a positive semidefinite symmetric matrix. Using the transition law to eliminate next period's state, the Bellman equation becomes

$$-x'Px = \max_u\{-x'Rx - u'Qu - \left(Ax + Bu\right)'P\left(Ax + Bu\right)\}. \tag{5.2.2}$$

The first-order necessary condition for the maximum problem on the right side of equation (5.2.2) is[1]

$$\left(Q + B'PB\right)u = -B'PAx, \tag{5.2.3}$$

which implies the feedback rule for $u$:

$$u = -\left(Q + B'PB\right)^{-1}B'PAx \tag{5.2.4}$$

or $u = -Fx$, where

$$F = \left(Q + B'PB\right)^{-1}B'PA. \tag{5.2.5}$$

Substituting the optimizer (5.2.4) into the right side of equation (5.2.2) and rearranging gives

$$P = R + A'PA - A'PB\left(Q + B'PB\right)^{-1}B'PA. \tag{5.2.6}$$

Equation (5.2.6) is called the *algebraic matrix Riccati equation*. It expresses the matrix $P$ as an implicit function of the matrices $R, Q, A, B$. Solving this equation for $P$ requires a computer whenever $P$ is larger than a $2 \times 2$ matrix.

> **[Note 1]**　We use the following rules for differentiating quadratic and bilinear matrix forms: $\frac{\partial x'Ax}{\partial x} = (A + A')x; \frac{\partial y'Bz}{\partial y} = Bz, \frac{\partial y'Bz}{\partial z} = B'y$. See appendix A of this chapter.

In exercise 5.1, you are asked to derive the Riccati equation for the case where the return function is modified to

$$-\left(u_t'Rx_t + u_t'Qu_t + 2u_t'Hx_t\right).$$

#### 5.2.1. Value function iteration

Under particular conditions to be discussed in section 5.4.1 about stability, equation (5.2.6) has a unique positive semidefinite solution that is approached in the limit as $j \rightarrow \infty$ by iterations on the matrix Riccati difference equation[2]

$$P_{j+1} = R + A'P_jA - A'P_jB\left(Q + B'P_jB\right)^{-1}B'P_jA, \tag{5.2.7a}$$

starting from $P_0 = 0$. The policy function associated with $P_j$ is

$$F_{j+1} = \left(Q + B'P_jB\right)^{-1}B'P_jA. \tag{5.2.7b}$$

Equation (5.2.7) is derived much like equation (5.2.6) except that one starts from the iterative version of the Bellman equation rather than from the asymptotic version.

#### 5.2.2. Discounted linear regulator problem

The discounted optimal linear regulator problem is to maximize

$$-\sum_{t=0}^{\infty}\beta^t\left\{x_t'Rx_t + u_t'Qu_t\right\}, \qquad 0 < \beta < 1, \tag{5.2.8}$$

subject to $x_{t+1} = Ax_t + Bu_t$, $x_0$ given. This problem leads to the following matrix Riccati difference equation modified for discounting:

$$P_{j+1} = R + \beta A'P_jA - \beta^2A'P_jB\left(Q + \beta B'P_jB\right)^{-1}B'P_jA. \tag{5.2.9}$$

The algebraic matrix Riccati equation is modified correspondingly. The value function for the infinite horizon problem is $V(x_0) = -x_0'Px_0$, where $P$ is the

> **[Note 2]**　If the eigenvalues of $A$ are bounded in modulus below unity, this result obtains, but much weaker conditions suffice. See Bertsekas (1976, chap. 4) and Sargent (1980).

limiting value of $P_j$ resulting from iterations on equation (5.2.9) starting from $P_0 = 0$. The optimal policy is $u_t = -Fx_t$, where $F = \beta(Q + \beta B'PB)^{-1}B'PA$.

The Matlab program `olrp.m` solves the discounted optimal linear regulator problem. Matlab has a variety of other programs that solve both discrete- and continuous-time versions of undiscounted optimal linear regulator problems.

#### 5.2.3. Policy improvement algorithm

The policy improvement algorithm can be applied to solve the discounted optimal linear regulator problem. We discussed aspects of this algorithm earlier in section 2.4.5.2. Starting from an initial $F_0$ for which the eigenvalues of $A - BF_0$ are less than $1/\sqrt{\beta}$ in modulus, the algorithm iterates on the two equations

$$P_j = R + F_j'QF_j + \beta\left(A - BF_j\right)'P_j\left(A - BF_j\right) \tag{5.2.10}$$
$$F_{j+1} = \beta\left(Q + \beta B'P_jB\right)^{-1}B'P_jA. \tag{5.2.11}$$

The first equation pins down the matrix for the quadratic form in the value function associated with using a fixed rule $F_j$ forever. The second equation gives the matrix for the optimal first-period decision rule for a two-period problem with second-period value function $-x^{*\prime}P_jx^{*}$ where $x^{*}$ is the second-period state. The first equation is an example of a *discrete Lyapunov* or *Sylvester* equation, which is to be solved for the matrix $P_j$ that determines the value $-x_t'P_jx_t$ that is associated with following policy $F_j$ forever. The solution of this equation can be represented in the form

$$P_j = \sum_{k=0}^{\infty}\beta^k\left(A - BF_j\right)^{'k}\left(R + F_j'QF_j\right)\left(A - BF_j\right)^k.$$

If the eigenvalues of the matrix $A - BF_j$ are bounded in modulus by $1/\sqrt{\beta}$, then a solution of this equation exists. There are several methods available for solving this equation.[3] The Matlab program `policyi.m` solves the undiscounted optimal linear regulator problem using policy iteration. This algorithm is typically much faster than the algorithm that iterates on the matrix Riccati equation. Later we shall present a third method for solving for $P$ that rests on the link between $P$ and shadow prices for the state vector.

> **[Note 3]**　The Matlab programs `dlyap.m` and `doublej.m` solve discrete Lyapunov equations. See Anderson, Hansen, McGrattan, and Sargent (1996).

### 5.3. The stochastic optimal linear regulator problem

The stochastic discounted linear optimal regulator problem is to choose a decision rule for $u_t$ to maximize

$$-E_0\sum_{t=0}^{\infty}\beta^t\left\{x_t'Rx_t + u_t'Qu_t\right\}, \qquad 0 < \beta < 1, \tag{5.3.1}$$

subject to $x_0$ given, and the law of motion

$$x_{t+1} = Ax_t + Bu_t + C\epsilon_{t+1}, \qquad t \geq 0, \tag{5.3.2}$$

where $\epsilon_{t+1}$ is an $(n \times 1)$ vector of random variables that is independently and identically distributed according to the normal distribution with mean vector zero and covariance matrix

$$E\epsilon_t\epsilon_t' = I. \tag{5.3.3}$$

(See Kwakernaak and Sivan, 1972, for an extensive study of the continuous-time version of this problem; also see Chow, 1981.)

The value function for this problem is

$$v\left(x\right) = -x'Px - d, \tag{5.3.4}$$

where $P$ is the unique positive semidefinite solution of the discounted algebraic matrix Riccati equation corresponding to equation (5.2.9). As before, it is the limit of iterations on equation (5.2.9) starting from $P_0 = 0$. The scalar $d$ is given by

$$d = \beta\left(1 - \beta\right)^{-1}\operatorname{trace}\left(PCC'\right). \tag{5.3.5}$$

Furthermore, the optimal policy continues to be given by $u_t = -Fx_t$, where

$$F = \beta\left(Q + \beta B'P'B\right)^{-1}B'PA. \tag{5.3.6}$$

A notable feature of this solution is:

Certainty equivalence principle: The decision rule (5.3.6) that solves the stochastic optimal linear regulator problem is identical with the decision rule for the corresponding nonstochastic linear optimal regulator problem.

Proof: Substitute guess (5.3.4) into the Bellman equation to obtain

$$v\left(x\right) = \max_u\left\{-x'Rx - u'Qu - \beta E\left[\left(Ax + Bu + C\epsilon\right)'P\left(Ax + Bu + C\epsilon\right)\right] - \beta d\right\},$$

where $\epsilon$ is the realization of $\epsilon_{t+1}$ when $x_t = x$ and where $E\epsilon|x = 0$. The preceding equation implies

$$\begin{aligned} v\left(x\right) = \max_u\{&-x'Rx - u'Qu - \beta E\{x'A'PAx + x'A'PBu \\ &+ x'A'PC\epsilon + u'B'PAx + u'B'PBu + u'B'PC\epsilon \\ &+ \epsilon'C'PAx + \epsilon'C'PBu + \epsilon'C'PC\epsilon\} - \beta d\}. \end{aligned}$$

Evaluating the expectations inside the braces and using $E\epsilon|x = 0$ gives

$$\begin{aligned} v\left(x\right) = \max_u -\{&x'Rx + u'Qu + \beta x'A'PAx + \beta 2x'A'PBu \\ &+ \beta u'B'PBu + \beta E\epsilon'C'PC\epsilon\} - \beta d. \end{aligned}$$

The first-order condition for $u$ is

$$\left(Q + \beta B'PB\right)u = -\beta B'PAx,$$

which implies equation (5.3.6). Using $E\epsilon'C'PC\epsilon = \operatorname{trace}(PCC')$, substituting equation (5.3.6) into the preceding expression for $v(x)$, and using equation (5.3.4) gives

$$P = R + \beta A'PA - \beta^2A'PB\left(Q + \beta B'PB\right)^{-1}B'PA,$$

and

$$d = \beta\left(1 - \beta\right)^{-1}\operatorname{trace}\left(PCC'\right). \qquad \blacksquare$$

#### 5.3.1. Discussion of certainty equivalence

The remarkable thing is that, although through $d$ the objective function (5.3.3) depends on $CC'$, the optimal decision rule $u_t = -Fx_t$ is independent of $CC'$. This is the message of equation (5.3.6) and the discounted algebraic Riccati equation for $P$, which are identical with the formulas derived earlier under certainty. In other words, the optimal decision rule $u_t = h(x_t)$ is independent of the problem's noise statistics.[4] The certainty equivalence principle is

> **[Note 4]**　Therefore, in linear quadratic versions of the optimum savings problem, there are no precautionary savings. Compare outcomes from section 2.12 of chapter 2 and chapters 17 and 18.

a special property of the optimal linear regulator problem and comes from the quadratic objective function, the linear transition equation, and the property $E(\epsilon_{t+1}|x_t) = 0$. Certainty equivalence does not characterize stochastic control problems generally.

### 5.4. Shadow prices in the linear regulator

For several purposes,[5] it is helpful to interpret the gradient $-2Px_t$ of the value function $-x_t'Px_t$ as a shadow price or Lagrange multiplier. Thus, associate with the Bellman equation the Lagrangian

$$\begin{aligned} -x_t'Px_t = V\left(x_t\right) = \min_{u_{t+1}}\max_{u_t,\,x_{t+1}} -\{&x_t'Rx_t + u_t'Qu_t + x_{t+1}'Px_{t+1} \\ &+ 2\mu_{t+1}'\left[Ax_t + Bu_t - x_{t+1}\right]\}, \end{aligned}$$

where $2\mu_{t+1}$ is a vector of Lagrange multipliers. The first-order necessary conditions for an optimum with respect to $u_t$ and $x_{t+1}$ are

$$2Qu_t + 2B'\mu_{t+1} = 0 \tag{5.4.1}$$
$$2Px_{t+1} - 2\mu_{t+1} = 0.$$

Using the transition law and rearranging gives the usual formula for the optimal decision rule, namely, $u_t = -(Q + B'PB)^{-1}B'PAx_t$. Notice that by (5.4.1), the shadow price vector satisfies $\mu_{t+1} = Px_{t+1}$.

In section 5.5, we shall describe a computational strategy that solves for $P$ by directly finding the optimal multiplier process $\{\mu_t\}$ and representing it as $\mu_t = Px_t$. This strategy exploits the *stability* properties of optimal solutions of the linear regulator problem, which we now briefly take up.

> **[Note 5]**　In a planning problem in a linear quadratic economy, the gradient of the value function has information from which competitive equilibrium prices can be coaxed. See Hansen and Sargent (2013).

#### 5.4.1. Stability

After substituting the optimal control $u_t = -Fx_t$ into the law of motion $x_{t+1} = Ax_t + Bu_t$, we obtain the optimal “closed-loop system” $x_{t+1} = (A - BF)x_t$. This difference equation governs the evolution of $x_t$ under the optimal control. The system is said to be *stable* if $\lim_{t\rightarrow\infty}x_t = 0$ starting from any initial $x_0 \in \Re^n$. Assume that the eigenvalues of $(A - BF)$ are distinct, and use the eigenvalue decomposition $(A - BF) = D\Lambda D^{-1}$ where the columns of $D$ are the eigenvectors of $(A - BF)$ and $\Lambda$ is a diagonal matrix of eigenvalues of $(A - BF)$. Write the “closed-loop” equation as $x_{t+1} = D\Lambda D^{-1}x_t$. The solution of this difference equation for $t > 0$ is readily verified by repeated substitution to be $x_t = D\Lambda^tD^{-1}x_0$. Evidently, the system is stable for all $x_0 \in \Re^n$ if and only if the eigenvalues of $(A - BF)$ are all strictly less than unity in absolute value. When this condition is met, $(A - BF)$ is said to be a “stable matrix.”[6]

A vast literature is devoted to characterizing the conditions on $A, B, R$, and $Q$ that imply that $F$ is such that the optimal closed-loop system matrix $(A - BF)$ is stable. These conditions are surveyed by Anderson, Hansen, McGrattan, and Sargent (1996) and can be briefly described here for the undiscounted case $\beta = 1$. Roughly speaking, the conditions on $A, B, R$, and $Q$ are as follows: First, $A$ and $B$ must be such that it is *possible* to pick a control law $u_t = -Fx_t$ that drives $x_t$ to zero eventually, starting from any $x_0 \in \Re^n$ [“the pair $(A, B)$ must be stabilizable”]. Second, the matrix $R$ must be such that it is *desirable* to drive $x_t$ to zero as $t \rightarrow \infty$.

It would take us too far afield to go deeply into this body of theory, but we can give a flavor of the results by considering the following special assumptions and their implications. Similar results can obtain under weaker conditions relevant for economic problems.[7]

Assumption A.1: The matrix $R$ is positive definite.

There immediately follows:

Proposition 1: Under assumption A.1, if a solution to the undiscounted regulator exists, it satisfies $\lim_{t\rightarrow\infty}x_t = 0$.

> **[Note 6]**　It is possible to amend the statements about stability in this section to permit $A - BF$ to have a single unit eigenvalue associated with a constant in the state vector. See chapter 2 for examples.

> **[Note 7]**　See Kwakernaak and Sivan (1972) and Anderson, Hansen, McGrattan, and Sargent (1996) for much weaker conditions.

Proof: If $x_t \neq 0$, then $\sum_{t=0}^{\infty}x_t'Rx_t \rightarrow \infty$. $\blacksquare$

Assumption A.2: The matrix $R$ is positive semidefinite.

Under assumption A.2, $R$ is similar to a triangular matrix $R^{*}$:

$$R = T'\begin{pmatrix}R_{11}^{*} & 0 \\ 0 & 0\end{pmatrix}T$$

where $R_{11}^{*}$ is positive definite and $T$ is nonsingular. Notice that $x_t'Rx_t = x_{1t}^{*\prime}R_{11}^{*}x_{1t}^{*}$ where $x_t^{*} = Tx_t = \begin{pmatrix}T_1 \\ T_2\end{pmatrix}x_t = \begin{pmatrix}x_{1t}^{*} \\ x_{2t}^{*}\end{pmatrix}$. Let $x_{1t}^{*} \equiv T_1x_t$. These calculations support:

Proposition 2: Suppose that a solution to the optimal linear regulator exists under assumption A.2. Then $\lim_{t\rightarrow\infty}x_{1t}^{*} = 0$.

The following definition is used in control theory:

Definition: The pair $(A, B)$ is said to be *stabilizable* if there exists a matrix $F$ for which $(A - BF)$ is a stable matrix.

The following indicates the flavor of a variety of stability theorems from control theory:[8],[9]

Theorem: If $(A, B)$ is stabilizable and $R$ is positive definite, then under the optimal rule $F$, $(A - BF)$ is a stable matrix.

In the next section, we assume that $A, B, Q, R$ satisfy conditions sufficient to invoke such a stability proposition, and we use that assumption to justify a solution method that solves the undiscounted linear regulator by searching among the many solutions of the *Euler equations* for a stable solution.

> **[Note 8]**　These conditions are discussed under the subjects of controllability, stabilizability, reconstructability, and detectability in the literature on linear optimal control. (For continuous-time linear system, these concepts are described by Kwakernaak and Sivan, 1972; for discrete-time systems, see Sargent, 1980.) These conditions subsume and generalize the transversality conditions used in the discrete-time calculus of variations (see Sargent, 1987a). That is, the case when $(A - BF)$ is stable corresponds to the situation in which it is optimal to solve “stable roots backward and unstable roots forward.” See Sargent (1987a, chap. 9). Hansen and Sargent (1981) describe the relationship between Euler equation methods and dynamic programming for a class of linear optimal control systems. Also see Chow (1981).

> **[Note 9]**　The conditions under which $(A - BF)$ is stable are also the conditions under which $x_t$ converges to a unique stationary distribution in the stochastic version of the linear regulator problem.

### 5.5. A Lagrangian formulation

This section describes a Lagrangian formulation of the optimal linear regulator.[10] Besides being useful computationally, this formulation carries insights about connections between stability and optimality and also opens the way to constructing solutions of dynamic systems not coming directly from an intertemporal optimization problem.[11] The formulation is also the basis for constructing fast algorithms for solving Riccati equations.

For the undiscounted optimal linear regulator problem, form the Lagrangian

$$\begin{aligned} \mathcal{L} = -\sum_{t=0}^{\infty}\{&x_t'Rx_t + u_t'Qu_t \\ &+ 2\mu_{t+1}'\left[Ax_t + Bu_t - x_{t+1}\right]\}. \tag{5.5.1} \end{aligned}$$

First-order conditions for maximization with respect to $\{u_t, x_{t+1}\}_{t=0}^{\infty}$ are

$$\begin{aligned} &2Qu_t + 2B'\mu_{t+1} = 0 \,,\; t \geq 0 \\ &\mu_t = Rx_t + A'\mu_{t+1} \,,\; t \geq 1. \tag{5.5.2} \end{aligned}$$

Define $\mu_0$ to be the vector of shadow prices of $x_0$ and apply an envelope condition to (5.5.1) to deduce that

$$\mu_0 = Rx_0 + A'\mu_1,$$

which is a time $t = 0$ counterpart to the second equation of system (5.5.1). Recall from the second equation of (5.4.1) that $\mu_{t+1} = Px_{t+1}$, where $P$ is the matrix that solves the algebraic Riccati equation. Thus, $\mu_t$ is the gradient of the value function. The Lagrange multiplier vector $\mu_t$ is often called the *costate* vector corresponding to the state vector $x_t$. Solve the first equation of (5.5.2) for $u_t$ in terms of $\mu_{t+1}$; substitute into the law of motion $x_{t+1} = Ax_t + Bu_t$; arrange the resulting equation and the second equation of (5.5.2) into the form

$$L\begin{pmatrix}x_{t+1} \\ \mu_{t+1}\end{pmatrix} = N\begin{pmatrix}x_t \\ \mu_t\end{pmatrix}, \; t \geq 0,$$

> **[Note 10]**　Such formulations are recommended by Chow (1997) and Anderson, Hansen, McGrattan, and Sargent (1996).

> **[Note 11]**　Blanchard and Kahn (1980); Whiteman (1983); Hansen, Epple, and Roberds (1985); and Anderson, Hansen, McGrattan and Sargent (1996) use and extend such methods.

where

$$L = \begin{pmatrix}I & BQ^{-1}B' \\ 0 & A'\end{pmatrix}, \quad N = \begin{pmatrix}A & 0 \\ -R & I\end{pmatrix}.$$

When $L$ is of full rank (i.e., when $A$ is of full rank), we can write this system as

$$\begin{pmatrix}x_{t+1} \\ \mu_{t+1}\end{pmatrix} = M\begin{pmatrix}x_t \\ \mu_t\end{pmatrix} \tag{5.5.3}$$

where

$$M \equiv L^{-1}N = \begin{pmatrix}A + BQ^{-1}B'A^{\prime -1}R & -BQ^{-1}B'A^{\prime -1} \\ -A^{\prime -1}R & A^{\prime -1}\end{pmatrix}. \tag{5.5.4}$$

We seek to solve the difference equation system (5.5.3) for a sequence $\{x_t\}_{t=0}^{\infty}$ that satisfies the initial condition for $x_0$ and a terminal condition $\lim_{t\rightarrow+\infty}x_t = 0$ that expresses our wish for a *stable* solution. We inherit our wish for stability of the $\{x_t\}$ sequence from a desire to maximize $-\sum_{t=0}^{\infty}\left[x_t'Rx_t + u_t'Qu_t\right]$, which requires that $x_t'Rx_t$ converge to zero.

To proceed, we study properties of the $(2n \times 2n)$ matrix $M$. It is helpful to introduce a $(2n \times 2n)$ matrix

$$J = \begin{pmatrix}0 & -I_n \\ I_n & 0\end{pmatrix}.$$

The rank of $J$ is $2n$.

Definition: A matrix $M$ is called *symplectic* if

$$MJM' = J. \tag{5.5.5}$$

It can be verified directly that $M$ in equation (5.5.4) is symplectic.

It follows from equation (5.5.5) and from the fact $J^{-1} = J' = -J$ that for any symplectic matrix $M$,

$$M' = J^{-1}M^{-1}J. \tag{5.5.6}$$

Equation (5.5.6) states that $M'$ is related to the inverse of $M$ by a similarity transformation. For square matrices, recall that (a) similar matrices share eigenvalues; (b) the eigenvalues of the inverse of a matrix are the inverses of the eigenvalues of the matrix; and (c) a matrix and its transpose have the same

eigenvalues. It then follows from equation (5.5.6) that the eigenvalues of $M$ occur in reciprocal pairs: if $\lambda$ is an eigenvalue of $M$, so is $\lambda^{-1}$.

Write equation (5.5.3) as

$$y_{t+1} = My_t \tag{5.5.7}$$

where $y_t = \begin{pmatrix}x_t \\ \mu_t\end{pmatrix}$. Consider the following triangularization of $M$

$$V^{-1}MV = \begin{pmatrix}W_{11} & W_{12} \\ 0 & W_{22}\end{pmatrix}$$

where each block on the right side is $(n \times n)$, where $V$ is nonsingular, and where $W_{22}$ has all its eigenvalues exceeding 1 in modulus and $W_{11}$ has all of its eigenvalues less than 1 in modulus. The *Schur decomposition* and the *eigenvalue decomposition* are two such decompositions.[12] Write equation (5.5.7) as

$$y_{t+1} = VWV^{-1}y_t. \tag{5.5.8}$$

The solution of equation (5.5.8) for arbitrary initial condition $y_0$ is evidently

$$y_t = V\begin{bmatrix}W_{11}^t & W_{12,t} \\ 0 & W_{22}^t\end{bmatrix}V^{-1}y_0 \tag{5.5.9}$$

where $W_{12,t} = W_{12}$ for $t = 1$ and for $t \geq 2$ obeys the recursion

$$W_{12,t} = W_{11}^{t-1}W_{12,t-1} + W_{12,t-1}W_{22}^{t-1}$$

and where $W_{ii}^t$ is $W_{ii}$ raised to the $t$th power.

Write equation (5.5.9) as

$$\begin{pmatrix}y_{1t}^{*} \\ y_{2t}^{*}\end{pmatrix} = \begin{bmatrix}W_{11}^t & W_{12,t} \\ 0 & W_{22}^t\end{bmatrix}\begin{pmatrix}y_{10} \\ y_{20}\end{pmatrix}$$

where $y_t^{*} = V^{-1}y_t$, and in particular where

$$y_{2t}^{*} = V^{21}x_t + V^{22}\mu_t, \tag{5.5.10}$$

> **[Note 12]**　Evan Anderson's Matlab program `schurg.m` attains a convenient Schur decomposition and is very useful for solving linear models with distortions. See McGrattan (1994) for examples of distorted economies whose equilibria can be computed using a Schur decomposition.

and where $V^{ij}$ denotes the $(i, j)$ piece of the partitioned $V^{-1}$ matrix.

Because $W_{22}$ is an unstable matrix, unless $y_{20}^{*} = 0$, $y_t^{*}$ will diverge. Let $V^{ij}$ denote the $(i, j)$ piece of the partitioned $V^{-1}$ matrix. To attain stability, we must impose $y_{20}^{*} = 0$, which from equation (5.5.10) implies

$$V^{21}x_0 + V^{22}\mu_0 = 0$$

or

$$\mu_0 = -\left(V^{22}\right)^{-1}V^{21}x_0.$$

This equation replicates itself over time in the sense that it implies

$$\mu_t = -\left(V^{22}\right)^{-1}V^{21}x_t. \tag{5.5.11}$$

But notice that because $(V^{21}\; V^{22})$ is the second row block of the inverse of $V$,

$$\left(V^{21}\; V^{22}\right)\begin{pmatrix}V_{11} \\ V_{21}\end{pmatrix} = 0$$

which implies

$$V^{21}V_{11} + V^{22}V_{21} = 0.$$

Therefore,

$$-\left(V^{22}\right)^{-1}V^{21} = V_{21}V_{11}^{-1}.$$

So we can write

$$\mu_0 = V_{21}V_{11}^{-1}x_0 \tag{5.5.12}$$

and

$$\mu_t = V_{21}V_{11}^{-1}x_t.$$

However, we know from equations (5.4.1) that $\mu_t = Px_t$, where $P$ occurs in the matrix that solves the Riccati equation (5.2.6). Thus, the preceding argument establishes that

$$P = V_{21}V_{11}^{-1}. \tag{5.5.13}$$

This formula provides us with an alternative, and typically computationally very efficient, way of computing the matrix $P$.

This same method can be applied to compute the solution of any system of the form (5.5.3) if a solution exists, even if the eigenvalues of $M$ fail to occur in reciprocal pairs. The method will typically work so long as the eigenvalues of $M$

split half inside and half outside the unit circle.[13] Systems in which eigenvalues (properly adjusted for discounting) fail to occur in reciprocal pairs arise when the system being solved is an equilibrium of a model in which there are distortions that prevent there being any optimum problem that the equilibrium solves. See Woodford (1999) for an application of such methods to solve for linear approximations of equilibria of a monetary model with distortions. See chapter 11 for some applications to an economy with distorting taxes.

### 5.6. The Kalman filter again

Suitably reinterpreted, the same recursion (5.2.7) that solves the optimal linear regulator also determines the celebrated *Kalman filter* that we derived in section 2.7 of chapter 2. Recall that the Kalman filter is a recursive algorithm for computing the mathematical expectation $E[x_t|y_{t-1}, \ldots, y_0]$ of a hidden state vector $x_t$, conditional on observing a history $y_t, \ldots, y_0$ of a vector of noisy signals on the hidden state. The Kalman filter can be used to formulate or simplify a variety of signal-extraction and prediction problems in economics.

We briefly remind the reader that the setting for the Kalman filter is the following linear state-space system.[14] Given $x_0 \sim \mathcal{N}(\hat x_0, \Sigma_0)$, let

$$x_{t+1} = Ax_t + Cw_{t+1} \tag{5.6.1a}$$
$$y_t = Gx_t + v_t \tag{5.6.1b}$$

where $x_t$ is an $(n \times 1)$ state vector, $w_t$ is an i.i.d. sequence Gaussian vector with $Ew_tw_t' = I$, and $v_t$ is an i.i.d. Gaussian vector orthogonal to $w_s$ for all $t, s$ with $Ev_tv_t' = R$; and $A, C$, and $G$ are matrices conformable to the vectors they multiply. Assume that the initial condition $x_0$ is unobserved but is known to have a Gaussian distribution with mean $\hat x_0$ and covariance matrix $\Sigma_0$. At time $t$, the history of observations $y^t = [y_t, \ldots, y_0]$ is available to estimate the location of $x_t$ and the location of $x_{t+1}$. The Kalman filter is a recursive algorithm for computing $\hat x_{t+1} = E[x_{t+1}|y^t]$. The algorithm is

$$\hat x_{t+1} = \left(A - K_tG\right)\hat x_t + K_ty_t \tag{5.6.2}$$

> **[Note 13]**　See Whiteman (1983); Blanchard and Kahn (1980); and Anderson, Hansen, McGrattan, and Sargent (1996) for applications and developments of these methods.

> **[Note 14]**　We derived the Kalman filter as a recursive application of population regression in chapter 2, page 57.

where

$$K_t = A\Sigma_tG'\left(G\Sigma_tG' + R\right)^{-1} \tag{5.6.3a}$$
$$\Sigma_{t+1} = A\Sigma_tA' + CC' - A\Sigma_tG'\left(G\Sigma_tG' + R\right)^{-1}G\Sigma_tA. \tag{5.6.3b}$$

Here $\Sigma_t = E(x_t - \hat x_t)(x_t - \hat x_t)'$, and $K_t$ is called the *Kalman gain*. Sometimes the Kalman filter is written in terms of the “innovation representation”

$$\hat x_{t+1} = A\hat x_t + K_ta_t \tag{5.6.4a}$$
$$y_t = G\hat x_t + a_t \tag{5.6.4b}$$

where $a_t \equiv y_t - G\hat x_t \equiv y_t - E[y_t|y^{t-1}]$. The random vector $a_t$ is called the *innovation* in $y_t$, being the part of $y_t$ that cannot be forecast linearly from its own past. Subtracting equation (5.6.4b) from (5.6.1b) gives $a_t = G(x_t - \hat x_t) + v_t$; multiplying each side by its own transpose and taking expectations gives the following formula for the innovation covariance matrix:

$$Ea_ta_t' = G\Sigma_tG' + R. \tag{5.6.5}$$

Equations (5.6.3) display extensive similarities to equations (5.2.7), the recursions for the optimal linear regulator. Indeed, the mathematical structures are identical when viewed properly. Note that equation (5.6.3b) is a Riccati equation. With the judicious use of matrix transposition and reversal of time, the two systems of equations (5.6.3) and (5.2.7) can be made to match.[15] See chapter 2, especially section 2.10, for some applications of the Kalman filter.[16]

> **[Note 15]**　See Hansen and Sargent (ch. 4, 2008) for an account of how the LQ dynamic programming problem and the Kalman filter are connected through duality. That chapter formulates the Kalman filtering problem in terms of a Lagrangian, then judiciously transforms the first-order conditions into an associated optimal linear regulator.

> **[Note 16]**　The Matlab program `kfilter.m` computes the Kalman filter. Matlab has several programs that compute the Kalman filter for discrete time and continuous time models.

### 5.7. Concluding remarks

In exchange for their restrictions, the linear quadratic dynamic optimization problems of this chapter acquire tractability. The Bellman equation leads to Riccati difference equations that are so easy to solve numerically that the curse of dimensionality loses most of its force. It is easy to solve linear quadratic control or filtering with many state variables. That it is difficult to solve those problems otherwise is why linear quadratic approximations are widely used.

In chapter 7, we go beyond the single-agent optimization problems of this chapter to study systems with multiple agents who simultaneously solve linear quadratic dynamic programming problems, with the decision rules of some agents influencing transition laws of variables appearing in other agents' decision problems. We introduce two related equilibrium concepts to reconcile different agents' decisions.

### A. Matrix formulas

Let $(z, x, a)$ each be $n \times 1$ vectors, $A, C, D$, and $V$ each be $(n \times n)$ matrices, $B$ an $(m \times n)$ matrix, and $y$ an $(m \times 1)$ vector. Then $\frac{\partial a'x}{\partial x} = a$, $\frac{\partial x'Ax}{\partial x} = (A + A')x$, $\frac{\partial^2(x'Ax)}{\partial x\partial x'} = (A + A')$, $\frac{\partial x'Ax}{\partial A} = xx'$, $\frac{\partial y'Bz}{\partial y} = Bz$, $\frac{\partial y'Bz}{\partial z} = B'y$, $\frac{\partial y'Bz}{\partial B} = yz'$.

The equation

$$A'VA + C = V$$

to be solved for $V$ is called a *discrete Lyapunov equation*, and its generalization

$$A'VD + C = V$$

is called the discrete *Sylvester equation*. The discrete Sylvester equation has a unique solution if and only if the eigenvalues $\{\lambda_i\}$ of $A$ and $\{\delta_j\}$ of $D$ satisfy the condition $\lambda_i\delta_j \neq 1 \; \forall \; i, j$.

## Exercises

*Exercise 5.1*　Consider the modified version of the optimal linear regulator problem where the objective is to maximize

$$-\sum_{t=0}^{\infty}\beta^t\left\{x_t'Rx_t + u_t'Qu_t + 2u_t'Hx_t\right\}$$

subject to the law of motion:

$$x_{t+1} = Ax_t + Bu_t.$$

Here $x_t$ is an $n \times 1$ state vector, $u_t$ is a $k \times 1$ vector of controls, and $x_0$ is a given initial condition. The matrices $R, Q$ are positive definite and symmetric. The maximization is with respect to sequences $\{u_t, x_t\}_{t=0}^{\infty}$.

**a.**　Show that the optimal policy has the form

$$u_t = -\left(Q + \beta B'PB\right)^{-1}\left(\beta B'PA + H\right)x_t,$$

where $P$ solves the algebraic matrix Riccati equation

$$P = R + \beta A'PA - \left(\beta A'PB + H'\right)\left(Q + \beta B'PB\right)^{-1}\left(\beta B'PA + H\right). \qquad (1)$$

**b.**　Write a Matlab program to solve equation (1) by iterating on $P$ starting from $P$ being a matrix of zeros.

*Exercise 5.2*　Verify that equations (5.2.10) and (5.2.11) implement the policy improvement algorithm for the discounted linear regulator problem.

*Exercise 5.3*　A household chooses $\{c_t, a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$-\sum_{t=0}^{\infty}\beta^t\left\{(c_t - b)^2 + \gamma i_t^2\right\}$$

subject to

$$c_t + i_t = ra_t + y_t$$
$$a_{t+1} = a_t + i_t$$
$$y_{t+1} = \rho_1y_t + \rho_2y_{t-1}.$$

Here $c_t, i_t, a_t, y_t$ are the household's consumption, investment, asset holdings, and exogenous labor income at $t$; while $b > 0, \gamma > 0, r > 0, \beta \in (0, 1)$, and $\rho_1, \rho_2$ are parameters, and $a_0, y_0, y_{-1}$ are initial conditions. Assume that $\rho_1, \rho_2$ are such that $(1 - \rho_1z - \rho_2z^2) = 0$ implies $|z| > 1$.

**a.** Map this problem into an optimal linear regulator problem.

**b.**　For parameter values $[\beta, (1 + r), b, \gamma, \rho_1, \rho_2] = (.95, .95^{-1}, 30, 1, 1.2, -.3)$, compute the household's optimal policy function using your Matlab program from exercise 5.1.

*Exercise 5.4*　Modify exercise 5.3 by assuming that the household seeks to maximize

$$-\sum_{t=0}^{\infty}\beta^t\left\{(s_t - b)^2 + \gamma i_t^2\right\}$$

Here $s_t$ measures consumption services that are produced by durables or habits according to

$$s_t = \lambda h_t + \pi c_t$$
$$h_{t+1} = \delta h_t + \theta c_t$$

where $h_t$ is the stock of the durable good or habit, $(\lambda, \pi, \delta, \theta)$ are parameters, and $h_0$ is an initial condition.

**a.** Map this problem into a linear regulator problem.

**b.** For the same parameter values as in exercise 5.3 and $(\lambda, \pi, \delta, \theta) = (1, .05, .95, 1)$, compute the optimal policy for the household.

**c.** For the same parameter values as in exercise 5.3 and $(\lambda, \pi, \delta, \theta) = (-1, 1, .95, 1)$, compute the optimal policy.

**d.** Interpret the parameter settings in part b as capturing a model of durable consumption goods, and the settings in part c as giving a model of habit persistence.

*Exercise 5.5*　A household's labor income follows the stochastic process

$$y_{t+1} = \rho_1y_t + \rho_2y_{t-1} + w_{t+1} + \gamma w_t,$$

where $w_{t+1}$ is a Gaussian martingale difference sequence with unit variance. Calculate

$$E_t\sum_{j=0}^{\infty}\beta^j\left[y_{t+j}|y^t, w^t\right],$$

where $y^t, w^t$ denotes the history of $y, w$ up to $t$.

**a.** Write a Matlab program to compute expression (1).

**b.**　Use your program to evaluate expression (1) for the parameter values $(\beta, \rho_1, \rho_2, \gamma) = (.95, 1.2, -.4, .5)$.

*Exercise 5.6*　**Finding the state is an art**

For $t \geq 0$, the endowment for a one-good economy $d_t$ is governed by the second order stochastic difference equation

$$d_{t+1} = \rho_0 + \rho_1d_t + \rho_2d_{t-1} + \sigma_d\epsilon_{t+1}$$

where $\epsilon_{t+1}$ is an i.i.d. process and $\epsilon_{t+1} \sim \mathcal{N}(0, 1)$, $\rho_0, \rho_1$, and $\rho_2$ are scalars, and $d_0, d_1$ are given initial conditions. A *stochastic discount factor* is given by $s_t = \beta^t(b_0 - b_1d_t)$, where $b_0$ is a positive scalar, $b_1 \geq 0$, and $\beta \in (0, 1)$. The value of the endowment at time 0 is defined to be

$$v_0 = E_0\sum_{t=0}^{\infty}s_td_t$$

and $E_0$ is the mathematical expectation operator conditioned on $d_0, d_{-1}$.

**a.**　Assume that $v_0$ in equation (1) is finite. Carefully describe a recursive algorithm for computing $v_0$.

**b.** Describe conditions on $\beta, \rho_1, \rho_2$ that are sufficient to make $v_0$ finite.

*Exercise 5.7*　**Dynamic Laffer curves**

The demand for currency in a small country is described by

$$M_t/p_t = \gamma_1 - \gamma_2p_{t+1}/p_t,$$

where $\gamma_1 > \gamma_2 > 0$, $M_t$ is the stock of currency held by the public at the end of period $t$, and $p_t$ is the price level at time $t$. There is no randomness in the country, so that there is perfect foresight. Equation (1) is a Cagan-like

demand function for currency, expressing real balances as an inverse function of the expected gross rate of inflation.

Speaking of Cagan, the government is running a permanent real deficit of $g$ per period, measured in goods, all of which it finances by currency creation. The government's budget constraint at $t$ is

$$(M_t - M_{t-1})/p_t = g,$$

where the left side is the real value of the new currency printed at time $t$. The economy starts at time $t = 0$, with the initial level of nominal currency stock $M_{-1} = 100$ being given.

For this model, define an *equilibrium* as a pair of *positive* sequences $\{p_t > 0, M_t > 0\}_{t=0}^{\infty}$ that satisfy equations (1) and (2) (portfolio balance and the government budget constraint, respectively) for $t \geq 0$, and the initial condition assigned for $M_{-1}$.

**a.** Let $\gamma_1 = 100, \gamma_2 = 50, g = .05$. Write a computer program to compute equilibria for this economy. Describe your approach and display the program.

**b.** Argue that there exists a continuum of equilibria. Find the *lowest* value of the initial price level $p_0$ for which there exists an equilibrium. (*Hint 1:* Notice the positivity condition that is part of the definition of equilibrium. *Hint 2:* Try using the general approach to solving difference equations described in section 5.5.)

**c.** Show that for all of these equilibria except the one that is associated with the minimal $p_0$ that you calculated in part b, the gross inflation rate and the gross money creation rate both eventually converge to the *same* value. Compute this value.

**d.** Show that there is a unique equilibrium with a lower inflation rate than the one that you computed in part b. Compute this inflation rate.

**e.** Increase the level of $g$ to $.075$. Compare the (eventual or asymptotic) inflation rate that you computed in part b and the inflation rate that you computed in part c. Are your results consistent with the view that “larger permanent deficits cause larger inflation rates”?

**f.** Discuss your results from the standpoint of the Laffer curve.

*Hint:* A Matlab program `dlqrmon.m` performs the calculations. It is available from the web site for the book.

*Exercise 5.8*　A government faces an exogenous stream of government expenditures $\{g_t\}$ that it must finance. Total government expenditures at $t$ consist of two components:

$$g_t = g_{Tt} + g_{Pt}$$

where $g_{Tt}$ is transitory expenditures and $g_{Pt}$ is permanent expenditures. At the beginning of period $t$, the government observes the history up to $t$ of both $g_{Tt}$ and $g_{Pt}$. Further, it knows the stochastic laws of motion of both, namely,

$$g_{Pt+1} = g_{Pt} + c_1\epsilon_{1,t+1}$$
$$g_{Tt+1} = (1 - \rho)\mu_T + \rho g_{Tt} + c_2\epsilon_{2t+1}$$

where $\epsilon_{t+1} = \begin{bmatrix}\epsilon_{1t+1} \\ \epsilon_{2t+1}\end{bmatrix}$ is an i.i.d. Gaussian vector process with mean zero and identity covariance matrix. The government finances its budget with a distorting taxes. If it collects $T_t$ total revenues at $t$, it bears a dead weight loss of $W(T_t)$ where $W(T_t) = w_1T_t + .5w_2T_t^2$, where $w_1, w_2 > 0$. The government's loss functional is

$$E\sum_{t=0}^{\infty}\beta^tW\left(T_t\right), \quad \beta \in (0, 1).$$

The government can purchase or issue one-period risk-free loans at a constant price $q$. Therefore, it faces a sequence of budget constraints

$$g_t + qb_{t+1} = T_t + b_t,$$

where $q^{-1}$ is the gross rate of return on one-period risk-free government loans. Assume that $b_0 = 0$. The government also faces the terminal value condition

$$\lim_{t\rightarrow\infty}\beta^tW'(T_t)b_{t+1} = 0,$$

which prevents it from running a Ponzi scheme. The government wants to design a tax collection strategy expressing $T_t$ as a function of the history of $g_{Tt}, g_{Pt}, b_t$ that *minimizes* (3) subject to (1), (2), and (4).

**a.**　Formulate the government's problem as a dynamic programming problem. Please carefully define the state and control for this problem. Write the Bellman equation in as much detail as you can. Tell a computational strategy for solving

the Bellman equation. Tell the forms of the optimal value function and the optimal decision rule.

**b.**　Using objects that you computed in part a, please state the form of the law of motion for the joint process of $g_{Tt}, g_{Pt}, T_t, b_{t+1}$ under the optimal government policy.

**Some background:** Assume now that the optimal tax rule that you computed above has been in place for a very long time. A macroeconomist who is studying the economy observes time series on $g_t, T_t$, but *not* on $b_t$ or the breakdown of $g_t$ into its components $g_{Tt}, g_{Pt}$. The macroeconomist has a very long time series for $[g_t, T_t]$ and proceeds to compute a *vector autoregression* for this vector.

**c.** Define a population vector autoregression for the $[g_t, T_t]$ process. (Feel free to assume that lag lengths are infinite if this simplifies your answer.)

**d.** Please tell precisely how the vector autoregression for $[g_t, T_t]$ depends on the parameters $[\rho, \beta, \mu, q, w_1, w_2, c_1, c_2]$ that determine the joint $[g_t, T_t]$ process according to the economic theory you used in part a.

**e.**　Now suppose that in addition to his observations on $[T_t, g_t]$, the economist gets an error-ridden time series on government debt $b_t$:

$$\tilde b_t = b_t + c_3w_{3t+1}$$

where $w_{3t+1}$ is an i.i.d. scalar Gaussian process with mean zero and unit variance that is orthogonal to $w_{is+1}$ for $i = 1, 2$ for all $s$ and $t$. Please tell how the vector autoregression for $[g_t, T_t, \tilde b_t]$ is related to the parameters $[\rho, \beta, \mu, q, w_1, w_2, c_1, c_2, c_3]$. Is there any way to use the vector autoregression to make inferences about those parameters?

*Exercise 5.9*

A planner chooses a contingency plan for $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ to maximize

$$-.5E_0\sum_{t=0}^{\infty}\beta^t\left[\left(c_t - b_t\right)^2 + ei_t^2\right]$$

subject to the technology

$$c_t + i_t = \gamma k_t + d_t$$
$$k_{t+1} = (1 - \delta)k_t + i_t,$$

the laws of motion for the exogenous shock processes

$$b_{t+1} = \mu_b\left(1 - \rho_b\right) + \rho_bb_t + \sigma_b\epsilon_{b,t+1}$$
$$d_{t+1} = \mu_d\left(1 - \rho_d\right) + \rho_dd_t + \sigma_d\epsilon_{d,t+1},$$

and given initial conditions $k_0, b_0, d_0$. Here $k_t$ is physical capital, $c_t$ is consumption, $b_t$ is a scalar stochastic process for bliss consumption, and $d_t$ is an exogenous endowment process, $\beta \in (0, 1)$, $e > 0$, $\delta \in (0, 1)$, $\rho_b \in (0, 1)$, $\rho_d \in (0, 1)$, and the adjustment cost parameter $e > 0$. Also, $\begin{bmatrix}\epsilon_{b,t+1} \\ \epsilon_{d,t+1}\end{bmatrix}$ is an i.i.d. process that is distributed $\sim \mathcal{N}(0, I)$. We assume that $\beta\gamma(1 - \delta) = 1$, a condition that Hall and Friedman imposed to form permanent income models of consumption. For convenience, group all parameters into the vector

$$\theta = \left[\beta \quad \delta \quad \gamma \quad e \quad \mu_b \quad \mu_d \quad \rho_b \quad \rho_d \quad \sigma_b \quad \sigma_d\right].$$

**Part I.** Assume that the planner knows all parameters of the model. At time $t$, the planner observes the history of $d_s, b_s, k_s$ for $s \leq t$.

**a.** Formulate the planning problem as a discounted dynamic programming problem.

**b.** Use the Bellman equation for the planning problem to describe the effects on the decision rule for $c_t$ and $k_{t+1}$ of an increase in $\sigma_b$. Tell the effects of an increase in $\sigma_d$.

**c.** Describe an algorithm to solve the Bellman equation.

**Part II.** An econometrician observes a time series $\{c_t, i_t\}_{t=0}^{T}$ for the economy described in part I. (This economy is either a socialist economy with a benevolent planner or a competitive economy with complete markets.) The econometrician does not observe $b_t, d_t, k_t$ for any $t$ but believes that

$$\begin{bmatrix}k_0 \\ b_0 \\ d_0\end{bmatrix} \sim \mathcal{N}\left(\mu_0, \Sigma_0\right).$$

The econometrician knows the value of $\beta$ but not the remaining parameters in $\theta$.

**a.** Describe as completely as you can how the econometrician can form maximum likelihood estimates of the remaining parameters in $\theta$ given his sample $\{c_t, i_t\}_{t=0}^{T}$. If possible, find a recursive representation of the likelihood function.

**b.** Suppose that the econometrician has a Bayesian prior distribution over the unknown parameters in $\theta$. Please describe an algorithm for constructing the Bayesian posterior distribution for these parameters.

*Exercise 5.10*

A consumer values consumption, asset streams $\{c_t, k_{t+1}\}_{t=0}^{\infty}$ according to

$$-.5E_0\sum_{t=0}^{\infty}\beta^t\left(c_t - b\right)^2$$

where $\beta \in (0, 1)$ and

$$k_{t+1} = R\left(k_t + y_t - c_t\right)$$
$$y_{t+1} = \mu_y\left(1 - \rho_1 - \rho_2\right) + \rho_1y_t + \rho_2y_{t-1} + \sigma_y\epsilon_{t+1}$$
$$c_t = \alpha y_t + \left(R - 1\right)k_t, \; \alpha \in (0, 1)$$

and $k_0, y_0, y_{-1}$ are given initial conditions, and $\epsilon_{t+1}$ is an i.i.d. shock with $\epsilon_{t+1} \sim \mathcal{N}(0, 1)$.

**a.** Tell how to compute the value of the objective function (1) under the prescribed decision rule for $c_t$. In particular, write a Bellman equation and get as far as you can in solving it.

**b.** Tell how to use the Howard policy improvement algorithm to get a better decision rule.

*Exercise 5.11*　**Firm level adjustment costs**

A competitive firms sells output $y_t$ at price $p_t$ and chooses a production plan to maximize

$$\qquad\qquad\qquad\qquad\sum_{t=0}^{\infty}\beta^tR_t$$

where

$$R_t = p_ty_t - .5d\left(y_{t+1} - y_t\right)^2$$

subject to $y_0$ being a given initial condition. Here $\beta \in (0, 1)$ is a discount factor, and $d > 0$ measures a cost of adjusting the rate of output. The firm is a price taker. The price $p_t$ lies on the demand curve

$$p_t = A_0 - A_1Y_t$$

where $A_0 > 0, A_1 > 0$ and $Y_t$ is the market-wide level of output, being the sum of output of $n$ identical firms. The firm believes that market-wide output follows the law of motion

$$Y_{t+1} = H_0 + H_1Y_t$$

where $Y_0$ is a known initial condition. The firm observes $Y_t$ and $y_t$ at time $t$ when it chooses $y_{t+1}$.

**a.** Formulate a Bellman equation for the firm.

**b.** For parameter values $\beta = .95, d = 2, A_0 = 100, A_1 = 1, H_0 = 200, H_1 = .8$, compute the firm's optimal value function and optimal decision rule.

*Exercise 5.12*　**Firm level adjustment cost, II**

A competitive firms sells output $y_t$ at price $p_t$ and chooses a production plan to maximize

$$E_0\sum_{t=0}^{\infty}\beta^tR_t$$

where $E_0$ denotes a mathematical expectation conditional on time 0 information,

$$R_t = p_ty_t - .5d\left(y_{t+1} - y_t\right)^2$$

subject to $y_0$ being a given initial condition. Here $\beta \in (0, 1)$ is a discount factor, and $d > 0$ measures a cost of adjusting the rate of output. The firm is a price taker. The price $p_t$ lies on the demand curve

$$p_t = A_0 - A_1Y_t + u_t$$

where $A_0 > 0, A_1 > 0$ and $Y_t$ is the market-wide level of output, being the sum of output of $n$ identical firms. In (3), $u_t$ is a demand shock that follows the first-order autoregressive process

$$u_{t+1} = \rho u_t + \sigma_u\epsilon_{t+1}$$

where $\epsilon_{t+1}$ is an i.i.d. scalar process with $\epsilon_{t+1} \sim \mathcal{N}(0, 1)$ and $|\rho| < 1$. The firm believes that market-wide output follows the law of motion

$$Y_{t+1} = H_0 + H_1Y_t + H_2u_t$$

where $Y_0$ is a known initial condition. The firm observes $P_t, Y_t$, and $y_t$ at time $t$ when it chooses $y_{t+1}$.

**a.** Formulate a Bellman equation for the firm.

**b.**　For parameter values $\beta = .95, d = 2, A_0 = 100, A_1 = 1, H_0 = 200, H_1 = .8, H_2 = 2, \rho = .9, \sigma_u = .05$, compute the firm's optimal value function and optimal decision rule.

*Exercise 5.13*　**Permanent income model**

A household chooses a process $\{c_t, a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\{-.5\left(c_t - b\right)^2 - .5\epsilon a_t^2\}, \quad \beta \in (0, 1)$$

subject to

$$a_{t+1} + c_t = Ra_t + y_t$$
$$y_{t+1} = \left(1 - \rho_1 - \rho_2\right) + \rho_1y_t + \rho_2y_{t-1} + \sigma_y\epsilon_{t+1}$$

where $c_t$ is consumption, $b > 0$ is a bliss level of consumption, $a_t$ is financial assets at the beginning of $t$, $R = \beta^{-1}$ is the gross rate of return on assets held from $t$ to $t + 1$, and $\epsilon_{t+1}$ is an i.i.d. scalar process with $\epsilon_{t+1} \sim \mathcal{N}(0, 1)$. The household faces known initial conditions $a_0, y_0, y_{-1}$.

**a.** Write a Bellman equation for the household's problem.

**b.** Compute the household's value function and optimal decision rule for the following parameter values: $b = 1000, \beta = .95, R = \beta^{-1}, \rho_1 = 1.2, \rho_2 = -.4, \sigma_y = .05, \epsilon = .000001$.

**c.** Compute the eigenvalues of $A - BF$.

**d.**　Compute the household's value function and optimal decision rule for the following parameter values: $b = 1000, \beta = .95, R = \beta^{-1}, \rho_1 = 1.2, \rho_2 = -.4, \sigma_y = .05, \epsilon = 0$. Compare what you obtain with your answers in part b.

*Exercise 5.14*　**Permanent income model again**

A household chooses a process $\{c_t, a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\{-.5\left(c_t - b\right)^2 - .5\epsilon a_t^2\}, \quad \beta \in (0, 1)$$

subject to

$$a_{t+1} + c_t = Ra_t + y_t$$
$$y_{t+1} = \left(1 - \rho_1 - \rho_2\right) + \rho_1y_t + \rho_2y_{t-3} + \sigma_y\epsilon_{t+1}$$

where $c_t$ is consumption, $b > 0$ is a bliss level of consumption, $a_t$ is financial assets at the beginning of $t$, $R = \beta^{-1}$ is the gross rate of return on assets held from $t$ to $t + 1$, and $\epsilon_{t+1}$ is an i.i.d. scalar process with $\epsilon_{t+1} \sim \mathcal{N}(0, 1)$. The household faces known initial conditions $a_0, y_0, y_{-1}, y_{-2}, y_{-3}$.

**a.** Write a Bellman equation for the household's problem.

**b.** Compute the household's value function and optimal decision rule for the following parameter values: $b = 1000, \beta = .95, R = \beta^{-1}, \rho_1 = .55, \rho_2 = .3, \sigma_y = .05, \epsilon = .000001$.

**c.** Compute the eigenvalues of $A - BF$.

**d.**　Compute the household's value function and optimal decision rule for the following parameter values: $b = 1000, \beta = .95, R = \beta^{-1}, \rho_1 = .55, \rho_2 = .3, \sigma_y = .05, \epsilon = 0$. Compare what you obtain with your answers in part b.
