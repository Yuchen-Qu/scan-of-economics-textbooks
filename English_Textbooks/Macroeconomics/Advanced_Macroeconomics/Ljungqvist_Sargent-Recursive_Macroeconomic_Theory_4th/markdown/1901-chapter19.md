---
title: "Chapter 19 Dynamic Stackelberg Problems"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "878-895"
printed_pages: "839-856"
transcribed: "2026-12-24"
---

## Chapter 19 Dynamic Stackelberg Problems

### 19.1. History dependence

Except for chapter 16, previous chapters described decision problems that are recursive in what we can call “natural” state variables, meaning state variables that describe stocks of capital, wealth, and information that helps forecast future values of prices and quantities that impinge on utilities or profits. In problems that are recursive in the natural state variables, optimal decision rules are functions of the natural state variables.

Kydland and Prescott (1977) and Calvo (1978) gave macroeconomic examples of decision problems that are not recursive in natural state variables. At time 0, a government chooses actions for all $t\geq 0$, knowing that it confronts a competitive market composed of many small private agents whose decisions are influenced by their *forecasts* of the government's future actions. In particular, what private agents choose to do at date $t$ depends partly on what they expect the government to do at dates $t+j$, $\forall t\geq 0$. In a rational expectations equilibrium in a nonstochastic setting, the government's actions at time $t\geq 1$ equal private agents' earlier forecasts of those actions. Knowing that, the government uses its time $t\geq 1$ actions to influence earlier actions by private agents. The rational expectations equilibrium concept requires that the government confirm private sector forecasts. That prevents the government's decision problem from being recursive in natural state variables and makes the government's decision rule at $t$ depend on the *history* of the natural state variables from time 0 to time $t$.

It took time for economists to learn how to formulate policy problems of this type recursively. Prescott (1977) asserted that recursive optimal control theory (i.e., dynamic programming) did not apply to problems with this structure. This chapter and chapters 20, 21, and 24 describe how Prescott's initial pessimism about the inapplicability of optimal control theory was overturned.[1]

> **[Note 1]**　The important contribution by Kydland and Prescott (1980) dissipated Prescott's initial pessimism.

An important finding is that if the natural state variables are augmented with appropriate ‘forward looking’ state variables, this class of problems can be made recursive. This affords computational advantages and yields substantial insights. This chapter displays these within the tractable framework of linear-quadratic problems.

### 19.2. The Stackelberg problem

To exhibit the essential structure of the decision problems that concerned Kydland and Prescott (1977) and Calvo (1979), this chapter uses the optimal linear regulator problem of chapter 5 to solve a linear-quadratic version of what is known as a dynamic Stackelberg problem.[2] In some examples, the Stackelberg leader is a government or Pareto planner and the Stackelberg follower as a representative agent or private sector. In section 19.5, we'll give industrial organization application with another interpretation of these two types of agent.

> **[Note 2]**　In some settings it is called a Ramsey problem. See chapters 16 and 20.

Let $z_t$ be an $n_z\times 1$ vector of natural state variables, $x_t$ an $n_x\times 1$ vector of endogenous forward-looking variables, and $u_t$ a vector of variables chosen by the Stackelberg leader. Included in $x_t$ are prices and quantities that adjust instantaneously to clear markets at time $t$. The $z_t$ vector is inherited from the past. The vector $x_t$ is determined purely by *future* values of $z$ and $u$. Nevertheless, at $t\geq 1$, $x_t$ is inherited from the past because values of $z$ and $u$ for all $t\geq 0$ are set by a Stackelberg plan devised at time 0.

**Remark:** For $t\geq 1$, $x_t$ will turn out to be both a *forward-looking* and a *backward-looking* variable. It is forward looking because it depends on forecasts of future actions of the Stackelberg leader. It is backward looking because it is a promise about time $t$ outcomes that was chosen earlier by the Stackelberg leader.

Let $y_t=\begin{bmatrix}z_t\\x_t\end{bmatrix}$. Let $u_t$ be a vector of variables chosen by the Stackelberg leader at $t$. Define the leader's one-period loss function[3]

$$r(y,u)=y'Ry+u'Qu. \tag{19.2.1}$$

> **[Note 3]**　The problem assumes that there are no cross products between states and controls in the return function. There is a simple transformation that converts a problem whose return function has cross products into an equivalent problem that has no cross products. For example, see Hansen and Sargent (2008, chapter 4, pp. 72-73).

Subject to an initial condition for $z_0$, but not for $x_0$, a Stackelberg leader at time 0 wants to maximize

$$-\sum_{t=0}^{\infty}\beta^t r(y_t,u_t) \tag{19.2.2}$$

in light of the model

$$\begin{bmatrix}I&0\\G_{21}&G_{22}\end{bmatrix}\begin{bmatrix}z_{t+1}\\x_{t+1}\end{bmatrix}=\begin{bmatrix}\hat A_{11}&\hat A_{12}\\\hat A_{21}&\hat A_{22}\end{bmatrix}\begin{bmatrix}z_t\\x_t\end{bmatrix}+\hat B u_t. \tag{19.2.3}$$

We shall explain the meaning of the second block of equations in system (19.2.3) soon. We assume that the matrix on the left is invertible, so that we can multiply both sides of the above equation by its inverse to obtain

$$\begin{bmatrix}z_{t+1}\\x_{t+1}\end{bmatrix}=\begin{bmatrix}A_{11}&A_{12}\\A_{21}&A_{22}\end{bmatrix}\begin{bmatrix}z_t\\x_t\end{bmatrix}+B u_t \tag{19.2.4}$$

or

$$y_{t+1}=Ay_t+Bu_t. \tag{19.2.5}$$

At time 0, the leader maximizes (19.2.2) by choosing $\{u_t,x_t,z_{t+1}\}_{t=0}^{\infty}$ subject to (19.2.4) and an initial condition for $z_0$.[4]

> **[Note 4]**　Miller and Salmon (1982, 1985), Hansen, Epple, and Roberds (1985), Pearlman, Currie, and Levine (1986), Sargent (1987a, chapter XIII), Pearlman (1992), and others have studied versions of this problem.

The optimal decision rule is history dependent, meaning that $u_t$ depends not only on $z_t$ but also on lags of $z$. History dependence has two sources: (a) the leader's commitment at time 0 to a sequence of rules,[5] and (b) the forward-looking behavior of the Stackelberg followers embedded in the second block of equations (19.2.4).

> **[Note 5]**　The leader would make different choices were it to choose sequentially, that is, were it to select its time $t$ action at time $t$.

The second block of equations of (19.2.3) or (19.2.4) typically includes first-order conditions for Stackelberg followers' optimization problems (i.e., their Euler equations). These summarize the forward-looking aspect of followers' behavior. We shall provide an example in section 19.5 in which the last $n_x$ equations of (19.2.4) or (19.2.5) constitute *implementability constraints* that are formed by the Euler equations of a competitive fringe or private sector. When combined with a stability condition to be imposed below, these Euler equations summarize the followers' best responses to the sequence of actions by the Stackelberg leader. The leader uses its understanding of these responses to manipulate the followers' actions.

To indicate features of the problem that make $x_t$ a vector of forward-looking variables, write the second block of system (19.2.3) as

$$x_t=\phi_1 z_t+\phi_2 z_{t+1}+\phi_3 u_t+\phi_0 x_{t+1}, \tag{19.2.6}$$

where $\phi_0=\hat A_{22}^{-1}G_{22}$. The models we study in this chapter typically satisfy

**Condition A:** The eigenvalues of $\phi_0$ are bounded in modulus by 1.[6]

> **[Note 6]**　It will suffice if the eigenvalues of $\phi_0$ are bounded in modulus by $\beta^{-.5}$.

Condition A makes equation explosive if “solved backward” but stable if “solved forward”.[7] So we solve equation (19.2.6) forward to get

$$x_t=\sum_{j=0}^{\infty}\phi_0^j[\phi_1 z_{t+j}+\phi_2 z_{t+j+1}+\phi_3 u_{t+j}]. \tag{19.2.7}$$

> **[Note 7]**　See appendix A of chapter 2 and chapter 5. Also, see Sargent (1987a, chapter IX).

In choosing $u_t$ for $t\geq 1$ at time 0, the leader takes into account how future $z$'s and $u$'s affect earlier $x$'s through equation (19.2.7).

**Remark:** We can regard $x_t$ in equation (19.2.6) or (19.2.7) as indexing the optimal behavior of the followers in response to a Stackelberg plan $\{u_t\}_{t=0}^{\infty}$. In chapters 20 and 25, we use counterparts to $x_t$ to index competitive equilibria with distorting taxes. In equation (19.2.6), the effects of $\{u_{t+j}\}_{j=1}^{\infty}$ on $x_t$ are all intermediated through $x_{t+1}$.

**Remark:** The certainty equivalence principle stated in chapter 5 allows us to work with a nonstochastic model. We would attain the same decision rule for the Stackelberg leader if we were to replace $x_{t+1}$ with the forecast $E_t x_{t+1}$ and to add a shock process $C\epsilon_{t+1}$ to the right side of (19.2.4), where $\epsilon_{t+1}$ is an i.i.d. random vector with mean zero and identity covariance matrix.

### 19.3. Timing protocol

For any vector $a_t$, define $\vec a_t=[a_t,a_{t+1},\ldots]$.

**Definition:** Given $z_0$, the Stackelberg problem is to choose $\vec u_0,\vec x_0,\vec z_1$ that maximize criterion (19.2.2) subject to (19.2.4) for $t\geq 0$. A Stackelberg plan $(\vec u_0,\vec x_0,\vec z_1)$ solves the Stackelberg problem starting from a given $z_0$.

The timing protocol underlying a Stackelberg plan is:

i. Nature chooses $z_0$.

ii. The Stackelberg leader chooses $\vec u_0$.

iii. The Stackelberg follower chooses $\vec x_0$ and an outcome path $\vec z_1$ emerges.

The Stackelberg leader understands how the objects in item (iii) depend on its choice of $\vec u_0$.

This description of a Stackelberg plan views it from a static point of view in terms of sequences chosen at time 0. In the following section, we describe a way to decentralize decisions of the Stackelberg leader over time.

### 19.4. Recursive formulation

To assemble a Stackelberg problem recursively, we formulate two Bellman equations in two sets of state variables.

#### 19.4.1. Two Bellman equations

Define a feasible set of $(\vec y_1,\vec u_0)$ sequences

$$\Omega(y_0)=\{(\vec y_1,\vec u_0):y_{t+1}=Ay_t+Bu_t,\ \forall t\geq 0\}$$

In the definition of $\Omega(y_0)$, $y_0$ is taken as given. We express the Stackelberg problem in terms of two subproblems:

**Subproblem 1:**

$$v(y_0)=\max_{(\vec y_1,\vec u_0)\in\Omega(y_0)}-\sum_{t=0}^{\infty}\beta^t r(y_t,u_t) \tag{19.4.1}$$

**Subproblem 2:**

$$w(z_0)=\max_{x_0}v(y_0) \tag{19.4.2}$$

#### 19.4.2. Subproblem 1

The value function $v(y)$ in subproblem 1 satisfies the Bellman equation

$$v(y)=\max_{u,y^*}\{-r(y,u)+\beta v(y^*)\} \tag{19.4.3}$$

where maximization is subject to

$$y^*=Ay+Bu, \tag{19.4.4}$$

and $y^*$ denotes next period's value of $y$. The problem takes the form of the linear quadratic dynamic programming problem studied in chapter 5. Substituting the (correct) guess $v(y)=-y'Py$ into Bellman equation (19.4.3) gives

$$-y'Py=\max_{u,y^*}\{-y'Ry-u'Qu-\beta y^{*'}Py^*\},$$

which as in chapter 5 gives rise to the algebraic matrix Riccati equation

$$P=R+\beta A'PA-\beta^2 A'PB(Q+\beta B'PB)^{-1}B'PA \tag{19.4.5}$$

and the optimal decision rule

$$u_t=-Fy_t, \tag{19.4.6}$$

where

$$F=\beta(Q+\beta B'PB)^{-1}B'PA. \tag{19.4.7}$$

#### 19.4.3. Subproblem 2

The value function $v(y_0)$ satisfies $v(y)=-y_0'Py_0$ or

$$v(y_0)=-z_0'P_{11}z_0-2x_0'P_{21}z_0-x_0'P_{22}x_0 \tag{19.4.8}$$

where

$$P=\begin{bmatrix}P_{11}&P_{12}\\P_{21}&P_{22}\end{bmatrix}.$$

Choose $x_0$ by equating to zero the gradient of $v(y_0)$ with respect to $x_0$:

$$-2P_{21}z_0-2P_{22}x_0=0,$$

which implies that

$$x_0=-P_{22}^{-1}P_{21}z_0. \tag{19.4.9}$$

We have solved subproblem 2.

**Remark:** From chapter 5, recall the formula $\mu_t=Py_t$ for the vector of shadow prices $\mu_t=\begin{bmatrix}\mu_{zt}\\\mu_{xt}\end{bmatrix}$ on the transition equations. The shadow price $\mu_{xt}$ evidently equals

$$\mu_{xt}=P_{21}z_t+P_{22}x_t. \tag{19.4.10}$$

So (19.4.9) is equivalent with

$$\mu_{x0}=0. \tag{19.4.11}$$

The Lagrange multiplier $\mu_{xt}$ measures the cost to the leader at $t\geq 0$ of confirming expectations about its time $t$ action that the followers held at dates $s<t$. Setting $\mu_{x0}=0$ reflects the situation that at time 0 there are no prior expectations to confirm. But when $\mu_{xt}\neq 0$ for $t\geq 1$, it indicates that it is costly to firm the followers' expectations about time $t\geq 1$ actions. The leader takes these costs into account when it weighs the costs and benefits of using its choice of $u_t$, $t\geq 1$ to influence $\{x_s\}_{s=0}^{t-1}$.

#### 19.4.4. Timing protocol

Equations (19.4.6) and (19.4.9) form a recursive representation of a Stackelberg plan that features the following timing protocol:

1. At times $t\geq 0$, a continuation Stackelberg leader takes $(z_t,x_t)$ as given and chooses $(u_t,z_{t+1},x_{t+1})$.
2. At time 0, a Stackelberg leader takes $z_0$ as given and chooses $(x_0,u_0,z_1,x_1)$.

Notice how we have distinguished between a continuation Stackelberg leader who chooses at time $t\geq 0$ and a Stackelberg leader who chooses at time $t=0$. In this timing protocol, the entirely forward looking vector $x_t$ that obeys (19.2.6) is part of the state vector confronting a continuation Stackelberg leader at times $t\geq 0$ but not part of the state confronting a Stackelberg leader at time $t=0$. It is presented to the continuation leader at time $t\geq 0$ as a promise to be kept. The time $t$ continuation leader delivers $x_t$ by choosing $u_t,z_{t+1},x_{t+1}$.[8]

> **[Note 8]**　See exercise 19.2 for a timing protocol that builds in time consistency.

#### 19.4.5. Time inconsistency

The two subproblems in section 19.4 express the time inconsistency of the optimal decisions of the Stackelberg leader. In the recursive representation of the Stackelberg program, different state variables confront a Stackelberg leader at $t=0$, on the one hand, and continuation Stackelberg leaders at dates $t\geq 0$, on the other. At $t=0$, the leader faces $z_0$ as a state vector and chooses the forward looking vector $x_0$ as well as the forward looking vector $x_1$ that will confront the continuation leader at time 1. At dates $t\geq 0$, a continuation leader confronts the state vector $x_t$ as values promised at time $t-1$ that must be confirmed at $t$.[9]

> **[Note 9]**　Another manifestation of time-inconsistency is that $\mu_{xt}$ is zero at $t=0$ and different from zero at $t\geq 1$.

Define $\vec a_1$ as the continuation of the sequence $\vec a_0$. A Stackelberg plan is a $(\vec u_0,\vec x_0,\vec z_1)$ that solves the Stackelberg problem starting from a given $z_0$.

**Time inconsistency:** A concise way to say that a Stackelberg plan is *time inconsistent* is to note that a continuation of a Stackelberg plan is not a Stackelberg plan.[10]

> **[Note 10]**　Why? Because $x_1$ does not solve subproblem 2 at $z_1$.

### 19.5. Large firm facing a competitive fringe

As an example, this section studies the equilibrium of an industry with a large firm that acts as a Stackelberg leader with respect to a competitive fringe.[11] The industry produces a single nonstorable homogeneous good. One large firm produces $Q_t$ and a representative firm in a competitive fringe produces $q_t$. The representative firm in the competitive fringe acts as a price taker and chooses sequentially. The large firm commits to a policy at time 0, taking into account its ability to manipulate the price sequence, both directly through the effects of its quantity choices on prices, and indirectly through the responses of the competitive fringe to its forecasts of prices.[12]

> **[Note 11]**　Sometimes the large firm is called ‘the monopolist’ even though there are actually many firms in the industry.

> **[Note 12]**　Hansen and Sargent (2012) use this model as a laboratory to illustrate an equilibrium concept featuring robustness in which at least one of the agents has doubts about the stochastic specification of the demand shock process.

The costs of production are $\mathcal C_t=eQ_t+.5gQ_t^2+.5c(Q_{t+1}-Q_t)^2$ for the large firm and $\sigma_t=dq_t+.5hq_t^2+.5c(q_{t+1}-q_t)^2$ for the competitive firm, where $d>0$, $e>0$, $c>0$, $g>0$, $h>0$ are cost parameters. There is a linear inverse demand curve

$$p_t=A_0-A_1(Q_t+\bar q_t)+v_t, \tag{19.5.1}$$

where $A_0,A_1$ are both positive and $v_t$ is a disturbance to demand governed by

$$v_{t+1}=\rho v_t+C_\epsilon\check\epsilon_{t+1} \tag{19.5.2}$$

and where $|\rho|<1$ and $\check\epsilon_{t+1}$ is an i.i.d. sequence of random variables with mean zero and variance 1. In (19.5.1), $\bar q_t$ is equilibrium output of the representative competitive firm. In equilibrium, $\bar q_t=q_t$, but we must distinguish between $q_t$ and $\bar q_t$ in posing the optimum problem of a competitive firm.

#### 19.5.1. The competitive fringe

The representative competitive firm regards $\{p_t\}_{t=0}^{\infty}$ as an exogenous stochastic process and chooses an output plan to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\{p_t q_t-\sigma_t\},\quad \beta\in(0,1) \tag{19.5.3}$$

subject to $q_0$ given, where $E_t$ is the mathematical expectation based on time $t$ information. Let $i_t=q_{t+1}-q_t$. We regard $i_t$ as the representative firm's control at $t$. The first-order conditions for maximizing (19.5.3) are

$$i_t=E_t\beta i_{t+1}-c^{-1}\beta h q_{t+1}+c^{-1}\beta E_t(p_{t+1}-d) \tag{19.5.4}$$

for $t\geq 0$. We appeal to the certainty equivalence principle stated on page 133 to justify working with a non-stochastic version of (19.5.4) formed by dropping the expectation operator and the random term $\check\epsilon_{t+1}$ from (19.5.2). We use an insight of Sargent (1979) and Townsend (1983).[13] Shift (19.5.1) forward one period, replace conditional expectations with realized values, use (19.5.1) to substitute for $p_{t+1}$ in (19.5.4), and set $q_t=\bar q_t$ and $i_t=\bar i_t$ for all $t\geq 0$ to get

$$\bar i_t=\beta\bar i_{t+1}-c^{-1}\beta h\bar q_{t+1}+c^{-1}\beta(A_0-d)-c^{-1}\beta A_1\bar q_{t+1}-c^{-1}\beta A_1 Q_{t+1}+c^{-1}\beta v_{t+1}. \tag{19.5.5}$$

> **[Note 13]**　They used this method to compute a rational expectations competitive equilibrium. The key step was to eliminate price and output by substituting from the inverse demand curve and the production function into the firm's first-order conditions to get a difference equation in capital.

Given sufficiently stable sequences $\{Q_t,v_t\}$, we can solve (19.5.5) and $\bar i_t=\bar q_{t+1}-\bar q_t$ to get a second-order difference equation in $\bar q_t$, then use the method for constructing a stable solution of a second order linear difference equation described in appendix A of chapter 2 to express the competitive fringe's output sequence as a function of the (tail of the) large firm's output sequence:

$$\bar q_{t+1}=\lambda\bar q_t+k_0+k_1\sum_{j=0}^{\infty}(\beta\lambda)^j Q_{t+j+1}+k_2\sum_{j=0}^{\infty}(\beta\lambda)^j v_{t+j+1},$$

where $\lambda\in(0,1)$ and the $k_i$'s are constants that are functions of demand and cost parameters. The dependence of $\bar q_{t+1}$ on future $Q_{t+j+1}$'s opens an avenue for the large firm to influence $\bar q_{t+1}$ by its choice of future $Q_{t+j+1}$'s. It is this feature that makes the large firm's problem fail to be recursive in the natural state variables $q$, $Q$. In effect, the large firm arrives at time $t+j$ not in the position of being able to take past values of $\bar q_t$ as given because these have already been influenced by the large firm's choice of $Q_{t+j}$. Instead, the large firm arrives at period $t>0$ facing the constraint that it must confirm the expectations about its time $t$ decision upon which the competitive fringe based its decisions at dates before $t$.

#### 19.5.2. The large firm's problem

The large firm views the competitive firm's sequence of Euler equations as constraints on its own opportunities. They are implementability constraints on the large firm's choices. Including the implementability constraints (19.5.5), we can represent the constraints in terms of the transition law facing the large firm:

$$\begin{bmatrix}1&0&0&0&0\\0&1&0&0&0\\0&0&1&0&0\\0&0&0&1&0\\A_0-d&1&-A_1&-A_1-h&c\end{bmatrix}\begin{bmatrix}1\\v_{t+1}\\Q_{t+1}\\\bar q_{t+1}\\i_{t+1}\end{bmatrix}=\begin{bmatrix}1&0&0&0&0\\0&\rho&0&0&0\\0&0&1&0&0\\0&0&0&1&1\\0&0&0&0&c/\beta\end{bmatrix}\begin{bmatrix}1\\v_t\\Q_t\\\bar q_t\\i_t\end{bmatrix}+\begin{bmatrix}0\\0\\1\\0\\0\end{bmatrix}u_t, \tag{19.5.6}$$

where $u_t=Q_{t+1}-Q_t$ is the control of the large firm. The last row portrays the implementability constraints (19.5.5). Represent (19.5.6) as

$$y_{t+1}=Ay_t+Bu_t. \tag{19.5.7}$$

Although we have included the competitive fringe's choice variable $i_t$ as a component of the “state” $y_t$ in the large firm's transition law (19.5.7), it is actually a “jump” variable. Nevertheless, the analysis in earlier sections of this chapter implies that the solution of the large firm's problem is encoded in the Riccati equation associated with (19.5.7) as the transition law. Let's decode it.

To match our general setup, we partition $y_t$ as $y_t'=[z_t'\ x_t']$ where $z_t'=[1\ v_t\ Q_t\ \bar q_t]$ and $x_t=i_t$. The large firm's problem is

$$\max_{\{u_t,p_{t+1},Q_{t+1},\bar q_{t+1},i_t\}}\sum_{t=0}^{\infty}\beta^t\{p_t Q_t-\mathcal C_t\}$$

subject to the given initial condition for $z_0$, equations (19.5.1) and (19.5.5) and $i_t=\bar q_{t+1}-\bar q_t$, as well as the laws of motion of the natural state variables $z$. Notice that the large firm in effect chooses the price sequence, as well as the quantity sequence of the competitive fringe, albeit subject to the restrictions imposed by the behavior of consumers, as summarized by the demand curve (19.5.1) and the implementability constraint (19.5.5) that describes the best responses of the competitive fringe.

By substituting (19.5.1) into the above objective function, the large firm's problem can be expressed as

$$\max_{\{u_t\}}\sum_{t=0}^{\infty}\beta^t\{(A_0-A_1(\bar q_t+Q_t)+v_t)Q_t-eQ_t-.5gQ_t^2-.5cu_t^2\} \tag{19.5.8}$$

subject to (19.5.7). This can be written

$$\max_{\{u_t\}}-\sum_{t=0}^{\infty}\beta^t\{y_t'Ry_t+u_t'Qu_t\} \tag{19.5.9}$$

subject to (19.5.7) where

$$R=-\begin{bmatrix}0&0&(A_0-e)/2&0&0\\0&0&1/2&0&0\\ (A_0-e)/2&1/2&-A_1-.5g&-A_1/2&0\\0&0&-A_1/2&0&0\\0&0&0&0&0\end{bmatrix}$$

and $Q=c/2$.

#### 19.5.3. Numerical example

We computed the optimal Stackelberg plan for parameter settings $A_0,A_1,\rho,C_\epsilon,c,d,e,g,h,\beta=100,1,.8,.2,1,20,20,.2,.2,.95$.[14] For these parameter values, a recursive representation of the Stackelberg plan is

$$u_t=(Q_{t+1}-Q_t)=[-83.98\ -0.78\ 0.95\ 1.31\ 2.07]\begin{bmatrix}z_t\\x_t\end{bmatrix}$$

for $t\geq 0$ and

$$x_0=[31.08\ 0.29\ -0.15\ -0.56]z_0.$$

> **[Note 14]**　These calculations were performed by the Matlab program oligopoly5.m or the Python program oligopoly.py.

### 19.6. Concluding remarks

We shall confront other problems in which optimal decision rules are history dependent in chapters 20, 21, 22, and 24 and shall see in various contexts how history dependence can be represented recursively by appropriately augmenting the natural state variables with forward-looking variables chosen by Stackelberg followers.[15] In chapters 21, 22, and 24, we make dynamic incentive and enforcement problems recursive by augmenting the state with continuation values of other decision makers.[16]

> **[Note 15]**　For another application of the techniques in this chapter and how they related to the method recommended by Kydland and Prescott (1980), see Evans and Sargent (2013).

> **[Note 16]**　In chapter 21, we describe Marcet and Marimon's (1992, 1999) method of constructing recursive contracts, which is closely related to the method that we have presented in this chapter.

### Exercises

#### Exercise 19.1

There is no uncertainty. For $t\geq 0$, a monetary authority sets the growth of the (log) of money according to

$$m_{t+1}=m_t+u_t \tag{1}$$

subject to the initial condition $m_0>0$ given. The demand for money is

$$m_t-p_t=-\alpha(p_{t+1}-p_t),\quad \alpha>0, \tag{2}$$

where $p_t$ is the log of the price level. Equation (2) can be interpreted as an Euler equation of holders of money.

**a.**　Briefly interpret how equation (2) makes the demand for real balances vary inversely with the expected rate of inflation. Temporarily (only for this part of the exercise) drop equation (1) and assume instead that $\{m_t\}$ is a given sequence satisfying $\sum_{t=0}^{\infty}m_t^2<+\infty$. Please verify that equation (2) implies that $p_t=(1-\lambda)m_t+\lambda p_{t+1}$, where $\lambda=\frac{\alpha}{1+\alpha}\in(0,1)$. Please solve this difference equation “forward” to express $p_t$ as a function of current and future values of $m_s$. Hint: If necessary, please review appendix A of chapter 2.

At time 0, a monetary authority chooses a possibly history-dependent strategy for setting $\{u_t\}_{t=0}^{\infty}$. (The monetary authority somehow commits to this strategy once and for all at time 0.) The monetary authority orders sequences $\{m_t,p_t\}_{t=0}^{\infty}$ according to

$$-\sum_{t=0}^{\infty}.95^t[p_t^2+u_t^2+.00001m_t^2]. \tag{3}$$

**b.**　Please briefly interpret this problem as one where the monetary authority wants to stabilize the price level, subject to costs of adjusting the money supply rapidly and a set of implementability constraints. (We include the term $.00001m_t^2$ for purely technical reasons that you need not discuss.)

**c.**　Please formulate a ‘dynamic programming squared’ problem to find the optimal sequence $\{u_t\}_{t=0}^{\infty}$. Please tell why it can be called a ‘dynamic programming squared’ problem.

**d.**　Define a plan and a continuation of a plan.

**e.**　Describe a recursive representation of the optimal plan.

**f.**　Tell whether you agree or disagree with the following statement. “A continuation of an optimal plan is an optimal plan.” Please describe the logic that causes you to agree or to disagree.

**g.**　Please describe formulas to compute all elements of an optimal plan. (You don't have to write a Matlab or Python program to implement those formulas, but a Matlab or Python programmer should be able to write a program based on your formulas.)

#### Exercise 19.2 Markov perfect policy makers

Now let's redo the optimal policy problem in exercise 19.1 with timing protocols like those in the Markov perfect equilibrium concept introduced in chapter 7. There is a sequence of monetary policy authorities, each in office for only one period. Let

$$L(p_t,m_t,u_t)=[p_t^2+u_t^2+.00001m_t^2].$$

The policy authority in office at time $t$ chooses $u_t$ to maximize

$$-\sum_{j=0}^{\infty}.95^j L(p_{t+j},m_{t+j},u_{t+j}) \tag{1}$$

subject to

$$m_{t+1}=m_t+u_t,$$

taking as given $m_t$. To make the time $t$ decision maker's problem well posed, we must attribute views about $\{p_{t+j},m_{t+j}\}_{j=1}^{\infty}$ to the time $t$ decision maker. In the Markov perfect spirit, we assume that the time $t$ policy maker takes as given a policy rule $u_{t+j}=\bar g m_{t+j}$ that it assumes will be chosen by all successor monetary policy authorities $j\geq 1$. We also assume that the date $t$ policy authority believes that $p_{t+j}=\bar h m_{t+j}$ for all $j\geq 1$. What about the public? If it were to believe that the law of motion of the money supply is

$$m_{t+1}=(1+\bar g)m_t$$

for all $t\geq 0$, then to satisfy the difference equation $p_t=(1-\lambda)m_t+\lambda p_{t+1}$, it would act to set the price level according to

$$p_t=\bar h m_t,\quad \text{where }\bar h=\frac{(1-\lambda)}{1-\lambda(1+\bar g)}, \tag{2}$$

and where we computed $\lambda\in(0,1)$ in the previous problem.

**a.**　Please verify that equation (2) solves $p_t=(1-\lambda)m_t+\lambda p_{t+1}$.

**b.**　Consider the value function

$$w(m_t)=-\sum_{j=0}^{\infty}\beta^j L(p_{t+j},m_{t+j},u_{t+j})$$

where

$$p_{t+j}=\bar h m_{t+j}$$

$$u_{t+j}=\bar g m_{t+j}$$

$$m_{t+j+1}=m_{t+j}+u_{t+j}.$$

Please interpret this value function in terms of the behavior that it assumes about (i) the sequence of monetary policy makers who choose $\{u_{t+j}\}_{j=0}^{\infty}$, and (ii) the money holders who choose $\{p_{t+j}\}_{j=0}^{\infty}$.

**c.**　Now please consider the following functional equation:

$$v(m_0)=\max_{u_0}\{-L(p_0,m_0,u_0)+\beta w(m_1)\} \tag{3}$$

where the maximization is subject to

$$m_1=m_0+u_0$$

$$p_0=\lambda\bar h[m_0+u_0]+(1-\lambda)m_0.$$

Please interpret the equation $p_0=\lambda\bar h[m_0+u_0]+(1-\lambda)m_0$ in terms of what it assumes about the beliefs of the money holders who set the price level at time 0. Please interpret the functional equation (3) in terms of the beliefs of the time 0 monetary authority who chooses $u_0$, in particular, its beliefs about the decisions of successor monetary authorities.

**d.**　Let the optimizer of the right side of equation (3) be $u_0=g m_0$. Please define a Markov perfect equilibrium. Tell who chooses what when. Also tell what each decision maker assumes about other pertinent decision makers.

**e.**　Please describe a computer algorithm for computing a Markov perfect equilibrium, being careful first to describe all of the objects comprising a Markov perfect equilibrium.

**f.**　Is a continuation of a Markov perfect equilibrium a Markov perfect equilibrium?

#### Exercise 19.3 Duopoly

An industry with two firms produces a single nonstorable homogeneous good. Firm $i=1,2$ produces $Q_{it}$. Costs of production for firm $i$ are $\mathcal C_{it}=eQ_{it}+.5gQ_{it}^2+.5c(Q_{i,t+1}-Q_{it})^2$, where $e>0$, $g>0$, $c>0$ are cost parameters. There is a linear inverse demand curve

$$p_t=A_0-A_1(Q_{1t}+Q_{2t})+v_t, \tag{19.1}$$

where $A_0,A_1$ are both positive and $v_t$ is a disturbance to demand governed by

$$v_{t+1}=\rho v_t$$

and where $|\rho|<1$. Assume that firm 1 is a Stackelberg leader and that firm 2 is a Stackelberg follower.

**a.**　Please formulate the decision problem of firm 2 and derive Euler equations that relate its current decisions to current and future decisions of firm 1.

**b.**　Please formulate the decision problem of firm 1 as Stackelberg leader. Please tell how to solve it.

**c.**　Describe calculations that answer the following question. Starting from an initial state $Q_{1,0},Q_{2,0}$ and situation in which firm 1 acts as Stackelberg leader and firm 2 acts as follower, how much would firm 2 be willing to pay to buy firm 1 and thereby acquire the ability to ac a monopolist?
