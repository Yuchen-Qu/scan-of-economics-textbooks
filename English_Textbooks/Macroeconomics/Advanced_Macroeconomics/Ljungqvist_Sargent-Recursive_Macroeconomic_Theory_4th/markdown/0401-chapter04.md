---
title: "Chapter 4 Practical Dynamic Programming"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "154-167"
printed_pages: "115-128"
transcribed: "2026-12-23"
---

## Chapter 4 Practical Dynamic Programming

### 4.1. The curse of dimensionality

We often encounter problems where it is impossible to attain closed forms for iterating on the Bellman equation. Then we have to adopt numerical approximations. This chapter describes two popular methods for obtaining numerical approximations. The first method replaces the original problem with another problem that forces the state vector to live on a finite and discrete grid of points, then applies discrete-state dynamic programming to this problem. The “curse of dimensionality” impels us to keep the number of points in the discrete state space small. The second approach uses polynomials to approximate the value function. Judd (1998) is a comprehensive reference about numerical analysis of dynamic economic models and contains many insights about ways to compute dynamic models.

### 4.2. Discrete-state dynamic programming

We introduce the method of discretization of the state space in the context of a particular discrete-state version of an optimal savings problem. An infinitely lived household likes to consume one good that it can acquire by spending labor income or accumulated savings. The household has an endowment of labor at time $t$, $s_t$, that evolves according to an $m$-state Markov chain with transition matrix $\mathcal{P}$ and state space $[s_1, s_2, \ldots, s_m]$. If the realization of the process at $t$ is $s_i$, then at time $t$ the household receives labor income of amount $ws_i$. The wage $w$ is fixed over time. We shall sometimes assume that $m = 2$, and that $s_t$ takes on value 0 in an unemployed state and 1 in an employed state. In this case, $w$ has the interpretation of being the wage of employed workers.

The household can choose to hold a single asset in discrete amounts $a_t \in \mathcal{A}$ where $\mathcal{A}$ is a grid $[a_1 < a_2 < \cdots < a_n]$. How the model builder chooses the

end points of the grid $\mathcal{A}$ is important, as we describe in detail in chapter 18 on incomplete market models. The asset bears a gross rate of return $r$ that is fixed over time.

The household's maximum problem, for given values of $(w, r)$ and given initial values $(a_0, s_0)$, is to choose a policy for $\{a_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E\sum_{t=0}^{\infty}\beta^tu\left(c_t\right), \tag{4.2.1}$$

subject to

$$\begin{aligned}c_t + a_{t+1} & = \left(r + 1\right)a_t + ws_t \\ c_t & \ge 0 \\ a_{t+1} & \in \mathcal{A}\end{aligned} \tag{4.2.2}$$

where $\beta \in (0, 1)$ is a discount factor and $r$ is fixed rate of return on the assets. We assume that $\beta(1 + r) < 1$. Here $u(c)$ is a strictly increasing, concave one-period utility function. Associated with this problem is the Bellman equation

$$v\left(a, s\right) = \max_{a' \in \mathcal{A}}\left\{u\left[\left(r + 1\right)a + ws - a'\right] + \beta Ev\left(a', s'\right)|s\right\}.$$

where $a$ is next period's value of asset holdings, and $s'$ is next period's value of the shock; here $v(a, s)$ is the optimal value of the objective function, starting from asset, employment state $(a, s)$. We seek a value function $v(a, s)$ that satisfies equation (18.2.3) and an associated policy function $a' = g(a, s)$ mapping this period's $(a, s)$ pair into an optimal choice of assets to carry into next period. Let assets live on the grid $\mathcal{A} = [a_1, a_2, \ldots, a_n]$. Then we can express the Bellman equation as

$$v\left(a_i, \bar{s}_j\right) = \max_{a_h \in \mathcal{A}}\left\{u\left[\left(r + 1\right)a_i + w\bar{s}_j - a_h\right] + \beta\sum_{l=1}^{m}\mathcal{P}_{jl}v\left(a_h, \bar{s}_l\right)\right\}, \tag{4.2.3}$$

for each $i \in [1, \ldots, n]$ and each $j \in [1, \ldots, m]$.

### 4.3. Bookkeeping

For a discrete state space of small size, it is easy to solve the Bellman equation numerically by manipulating matrices. Here is how to write a computer program to iterate on the Bellman equation in the context of the preceding model of asset accumulation.[1] Let there be $n$ states $[a_1, a_2, \ldots, a_n]$ for assets and two states $[s_1, s_2]$ for employment status. For $j = 1, 2$, define $n \times 1$ vectors $v_j, j = 1, 2$, whose $i$th rows are determined by $v_j(i) = v(a_i, s_j), i = 1, \ldots, n$. Let $\mathbf{1}$ be the $n \times 1$ vector consisting entirely of ones. For $j = 1, 2$, define two $n \times n$ matrices $R_j$ whose $(i, h)$ elements are

$$R_j\left(i, h\right) = u\left[\left(r + 1\right)a_i + ws_j - a_h\right], \quad i = 1, \ldots, n, h = 1, \ldots, n.$$

Define an operator $T([v_1, v_2])$ that maps a pair of $n \times 1$ vectors $[v_1, v_2]$ into a pair of $n \times 1$ vectors $[tv_1, tv_2]$:[2]

$$tv_j\left(i\right) = \max_h\left\{R_j\left(i, h\right) + \beta\mathcal{P}_{j1}v_1\left(h\right) + \beta\mathcal{P}_{j2}v_2\left(h\right)\right\}$$

for $j = 1, 2$, or

$$\begin{aligned}tv_1 & = \max\left\{R_1 + \beta\mathcal{P}_{11}\mathbf{1}v_1' + \beta\mathcal{P}_{12}\mathbf{1}v_2'\right\} \\ tv_2 & = \max\left\{R_2 + \beta\mathcal{P}_{21}\mathbf{1}v_1' + \beta\mathcal{P}_{22}\mathbf{1}v_2'\right\}.\end{aligned} \tag{4.3.1}$$

Here it is understood that the “max” operator applied to an $(n \times m)$ matrix $M$ returns an $(n \times 1)$ vector whose $i$th element is the maximum of the $i$th row of the matrix $M$. These two equations can be written compactly as

$$\begin{bmatrix}tv_1 \\ tv_2\end{bmatrix} = \max\left\{\begin{bmatrix}R_1 \\ R_2\end{bmatrix} + \beta\left(\mathcal{P} \otimes \mathbf{1}\right)\begin{bmatrix}v_1' \\ v_2'\end{bmatrix}\right\}, \tag{4.3.2}$$

where $\otimes$ is the Kronecker product.[3]

> **[Note 1]**　Matlab versions of the program have been written by Gary Hansen, Selahattin İmrohoroğlu, George Hall, and Chao Wei.

> **[Note 2]**　Programming languages like Python, Julia, and Matlab execute maximum operations over vectors very efficiently. For example, for an $n \times m$ matrix $A$, the Matlab command `[r,index] = max(A)` returns the two ($1 \times m$) row vectors r, index, where $r_j = \max_i A(i, j)$ and index$_j$ is the row $i$ that attains $\max_i A(i, j)$ for column $j$ (i.e., index$_j = \text{argmax}_i A(i, j)$). This command performs $m$ maximizations simultaneously.

> **[Note 3]**　If A is an $m \times n$ matrix and B is a $p \times q$ matrix, then the Kronecker product $A \otimes B$ is the $mp \times nq$ block matrix $A \otimes B = \begin{bmatrix}a_{11}B & \cdots & a_{1n}B \\ \vdots & \ddots & \vdots \\ a_{m1}B & \cdots & a_{mn}B\end{bmatrix}$.

The Bellman equation $[v_1v_2] = T([v_1, v_2])$ can be solved by iterating to convergence on $[v_1, v_2]_{m+1} = T([v_1, v_2]_m)$.

### 4.4. Application of Howard improvement algorithm

Often computation speed is important. Exercise 3.1 showed that the policy improvement algorithm can be much faster than iterating on the Bellman equation. It is also easy to implement the Howard improvement algorithm in the present setting. At time $t$, the system resides in one of $N$ predetermined positions, denoted $x_i$ for $i = 1, 2, \ldots, N$. There exists a predetermined set $\mathcal{M}$ of $(N \times N)$ stochastic matrices $P$ that are the objects of choice. Here $P_{ij} = \text{Prob}\left[x_{t+1} = x_j \mid x_t = x_i\right], i = 1, \ldots, N; j = 1, \ldots, N$.

The matrices $P$ satisfy $P_{ij} \ge 0$, $\sum_{j=1}^{N}P_{ij} = 1$, and additional restrictions dictated by the problem at hand that determine the set $\mathcal{M}$. The one-period return function is represented as $c_P$, a vector of length $N$, and is a function of $P$. The $i$th entry of $c_P$ denotes the one-period return when the state of the system is $x_i$ and the transition matrix is $P$. The Bellman equation is

$$v_P\left(x_i\right) = \max_{P \in \mathcal{M}}\{c_P\left(x_i\right) + \beta\sum_{j=1}^{N}P_{ij}v_P\left(x_j\right)\}$$

or

$$v_P = \max_{P \in \mathcal{M}}\left\{c_P + \beta Pv_P\right\}. \tag{4.4.1}$$

We can express this as

$$v_P = Tv_P,$$

where $T$ is the operator defined by the right side of (4.4.1). Following Putterman and Brumelle (1979) and Putterman and Shin (1978), define the operator

$$B = T - I,$$

so that

$$Bv = \max_{P \in \mathcal{M}}\left\{c_P + \beta Pv\right\} - v.$$

In terms of the operator $B$, the Bellman equation is

$$Bv = 0. \tag{4.4.2}$$

The policy improvement algorithm consists of iterations on the following two steps.

1. For fixed $P_n$, solve

$$\left(I - \beta P_n\right)v_{P_n} = c_{P_n} \tag{4.4.3}$$

for $v_{P_n}$.

2. Find $P_{n+1}$ such that

$$c_{P_{n+1}} + \left(\beta P_{n+1} - I\right)v_{P_n} = Bv_{P_n} \tag{4.4.4}$$

Step 1 is accomplished by setting

$$v_{P_n} = \left(I - \beta P_n\right)^{-1}c_{P_n}. \tag{4.4.5}$$

Step 2 amounts to finding a policy function (i.e., a stochastic matrix $P_{n+1} \in \mathcal{M}$) that solves a two-period problem with $v_{P_n}$ as the terminal value function.

Following Putterman and Brumelle, the policy improvement algorithm can be interpreted as a version of Newton's method for finding the zero of $Bv = v$. Using equation (4.4.3) for $n+1$ to eliminate $c_{P_{n+1}}$ from equation (4.4.4) gives

$$\left(I - \beta P_{n+1}\right)v_{P_{n+1}} + \left(\beta P_{n+1} - I\right)v_{P_n} = Bv_{P_n},$$

which implies

$$v_{P_{n+1}} = v_{P_n} + \left(I - \beta P_{n+1}\right)^{-1}Bv_{P_n}. \tag{4.4.6}$$

From equation (4.4.4), $(\beta P_{n+1} - I)$ can be regarded as the gradient of $Bv_{P_n}$, which supports the interpretation of equation (4.4.6) as implementing Newton's method.[4]

> **[Note 4]**　Newton's method for finding the solution of $G(z) = 0$ is to iterate on $z_{n+1} = z_n - G'(z_n)^{-1}G(z_n)$.

### 4.5. Numerical implementation

We shall illustrate Howard's policy improvement algorithm by applying it to our savings example. Consider a feasible policy function $a' = g(k, s)$. For each $j$, define the $n \times n$ matrices $J_j$ by

$$J_j\left(a, a'\right) = \begin{cases}1 & \text{if } g\left(a, s_j\right) = a' \\ 0 & \text{otherwise}.\end{cases}$$

Here $j = 1, 2, \ldots, m$ where $m$ is the number of possible values for $s_t$, and $J_j(a, a')$ is the element of $J_j$ with rows corresponding to initial assets $a$ and columns to terminal assets $a'$. For a given policy function $a' = g(a, s)$ define the $n \times 1$ vectors $r_j$ with rows corresponding to

$$r_j\left(a\right) = u\left[\left(r + 1\right)a + ws_j - g\left(a, s_j\right)\right], \tag{4.5.1}$$

for $j = 1, \ldots, m$.

Suppose the policy function $a' = g(a, s)$ is used forever. Let the value associated with using $g(a, s)$ forever be represented by the $m$ ($n \times 1$) vectors $[v_1, \ldots, v_m]$, where $v_j(a_i)$ is the value starting from state $(a_i, s_j)$. Suppose that $m = 2$. The vectors $[v_1, v_2]$ obey

$$\begin{bmatrix}v_1 \\ v_2\end{bmatrix} = \begin{bmatrix}r_1 \\ r_2\end{bmatrix} + \begin{bmatrix}\beta\mathcal{P}_{11}J_1 & \beta\mathcal{P}_{12}J_1 \\ \beta\mathcal{P}_{21}J_2 & \beta\mathcal{P}_{22}J_2\end{bmatrix}\begin{bmatrix}v_1 \\ v_2\end{bmatrix}.$$

Then

$$\begin{bmatrix}v_1 \\ v_2\end{bmatrix} = \left[I - \beta\begin{pmatrix}\mathcal{P}_{11}J_1 & \mathcal{P}_{12}J_1 \\ \mathcal{P}_{21}J_2 & \mathcal{P}_{22}J_2\end{pmatrix}\right]^{-1}\begin{bmatrix}r_1 \\ r_2\end{bmatrix}. \tag{4.5.2}$$

Here is how to implement the Howard policy improvement algorithm.

*Step 1.* For an initial feasible policy function $g_{\tau}(a, j)$ for $\tau = 1$, form the $r_j$ matrices using equation (4.5.1), then use equation (4.5.2) to evaluate the vectors of values $[v_1^{\tau}, v_2^{\tau}]$ implied by using that policy forever.

*Step 2.* Use $[v_1^{\tau}, v_2^{\tau}]$ as the terminal value vectors in equation (4.4.2), and perform one step on the Bellman equation to find a new policy function $g_{\tau+1}(a, s)$ for $\tau + 1 = 2$. Use this policy function, increment $\tau$ by 1, and repeat step 1.

*Step 3.* Iterate to convergence on steps 1 and 2.

#### 4.5.1. Modified policy iteration

Researchers have had success using the following modification of policy iteration: for $k \ge 2$, iterate $k$ times on the Bellman equation. Take the resulting policy function and use equation (4.5.2) to produce a new candidate value function. Then starting from this terminal value function, perform another $k$ iterations on the Bellman equation. Continue in this fashion until the decision rule converges.

### 4.6. Sample Bellman equations

This section presents some examples. The first two examples involve no optimization, just computing discounted expected utility. Appendix A of chapter 6 describes some related examples based on search theory.

#### 4.6.1. Example 1: calculating expected utility

Suppose that the one-period utility function is the constant relative risk aversion form $u(c) = c^{1-\gamma}/(1 - \gamma)$. Suppose that $c_{t+1} = \lambda_{t+1}c_t$ and that $\{\lambda_t\}$ is an $n$-state Markov process with transition matrix $P_{ij} = \text{Prob}(\lambda_{t+1} = \bar{\lambda}_j|\lambda_t = \bar{\lambda}_i)$. Suppose that we want to evaluate discounted expected utility

$$V\left(c_0, \lambda_0\right) = E_0\sum_{t=0}^{\infty}\beta^tu\left(c_t\right), \tag{4.6.1}$$

where $\beta \in (0, 1)$. We can express this equation recursively:

$$V\left(c_t, \lambda_t\right) = u\left(c_t\right) + \beta E_tV\left(c_{t+1}, \lambda_{t+1}\right) \tag{4.6.2}$$

We use a guess-and-verify technique to solve equation (4.6.2) for $V(c_t, \lambda_t)$. Guess that $V(c_t, \lambda_t) = u(c_t)w(\lambda_t)$ for some function $w(\lambda_t)$. Substitute the guess into equation (4.6.2), divide both sides by $u(c_t)$, and rearrange to get

$$w\left(\lambda_t\right) = 1 + \beta E_t\left(\frac{c_{t+1}}{c_t}\right)^{1-\gamma}w\left(\lambda_{t+1}\right)$$

or

$$w_i = 1 + \beta\sum_{j}P_{ij}\left(\lambda_j\right)^{1-\gamma}w_j. \tag{4.6.3}$$

Equation (4.6.3) is a system of linear equations in $w_i, i = 1, \ldots, n$ whose solution can be expressed as

$$w = \left[1 - \beta P\text{ diag}\left(\lambda_1^{1-\gamma}, \ldots, \lambda_n^{1-\gamma}\right)\right]^{-1}\mathbf{1}$$

where $\mathbf{1}$ is an $n \times 1$ vector of ones.

#### 4.6.2. Example 2: risk-sensitive preferences

Suppose we modify the preferences of the previous example to be of the recursive form

$$V\left(c_t, \lambda_t\right) = u\left(c_t\right) + \beta\mathcal{R}_tV\left(c_{t+1}, \lambda_{t+1}\right), \tag{4.6.4}$$

where

$$\mathcal{R}_t\left(V\right) = \left(\frac{2}{\sigma}\right)\log E_t\left[\exp\left(\frac{\sigma V_{t+1}}{2}\right)\right] \tag{4.6.5}$$

is an operator used by Jacobson (1973), Whittle (1990), and Hansen and Sargent (1995) to induce a preference for robustness to model misspecification.[5] Here $\sigma \le 0$; when $\sigma < 0$, it represents a concern for model misspecification, or an extra sensitivity to risk.

> **[Note 5]**　Also see Epstein and Zin (1989) and Weil (1989) for a version of the $\mathcal{R}_t$ operator.

We leave it to the reader to propose a method for computing an approximation to a value function that solves the functional equation (4.6.4). (*Hint*: the method used in example 1 will not apply directly because the homogeneity property exploited there fails to prevail now.)

#### 4.6.3. Example 3: costs of business cycles

Robert E. Lucas, Jr., (1987) proposed that the cost of business cycles be measured in terms of a proportional upward shift in the consumption process that would be required to make a representative consumer indifferent between its random consumption allocation and a nonrandom consumption allocation with the same mean. This measure of business cycles is the fraction $\Omega$ that satisfies

$$E_0\sum_{t=0}^{\infty}\beta^tu\left[\left(1 + \Omega\right)c_t\right] = \sum_{t=0}^{\infty}\beta^tu\left[E_0\left(c_t\right)\right]. \tag{4.6.6}$$

Suppose that the utility function and the consumption process are as in example 1. Then for given $\Omega$, the calculations in example 1 can be used to calculate the left side of equation (4.6.6). In particular, the left side just equals $u[(1 + \Omega)c_0]w(\lambda)$, where $w(\lambda)$ is calculated from equation (4.6.3). To calculate the right side, we have to evaluate

$$E_0c_t = c_0\sum_{\lambda_t,\ldots,\lambda_1}\lambda_t\lambda_{t-1}\cdots\lambda_1\pi\left(\lambda_t|\lambda_{t-1}\right)\pi\left(\lambda_{t-1}|\lambda_{t-2}\right)\cdots\pi\left(\lambda_1|\lambda_0\right), \tag{4.6.7}$$

where the summation is over all possible *paths* of growth rates between 0 and $t$. In the case of i.i.d. $\lambda_t$, this expression simplifies to

$$E_0c_t = c_0\left(E\lambda\right)^t, \tag{4.6.8}$$

where $E\lambda_t$ is the unconditional mean of $\lambda$. Under equation (4.6.8), the right side of equation (4.6.6) is easy to evaluate.

Given $\gamma, \pi$, a procedure for constructing the cost of cycles—more precisely, the costs of deviations from mean trend—to the representative consumer is first to compute the right side of equation (4.6.6). Then we solve the following equation for $\Omega$:

$$u\left[\left(1 + \Omega\right)c_0\right]w\left(\lambda_0\right) = \sum_{t=0}^{\infty}\beta^tu\left[E_0\left(c_t\right)\right].$$

Using a closely related but somewhat different stochastic specification, Lucas (1987) calculated $\Omega$. He assumed that the endowment is a geometric trend with growth rate $\mu$ plus an i.i.d. shock with mean zero and variance $\sigma_z^2$. Starting from a base $\mu = \mu_0$, he found $\mu, \sigma_z$ pairs to which the household is indifferent,

assuming various values of $\gamma$ that he judged to be within a reasonable range.[6] Lucas found that for reasonable values of $\gamma$, it takes a very small adjustment in the trend rate of growth $\mu$ to compensate for even a substantial increase in the “cyclical noise” $\sigma_z$, which meant to him that the costs of business cycle fluctuations are small.

Subsequent researchers have studied how other preference specifications would affect the calculated costs. Tallarini (1996, 2000) used a version of the preferences described in example 2 and found larger costs of business cycles when parameters are calibrated to match data on asset prices. Hansen, Sargent, and Tallarini (1999) and Alvarez and Jermann (1999) considered local measures of the cost of business cycles and provided ways to link them to the equity premium puzzle, to be studied in chapter 14.

> **[Note 6]**　See chapter 14 for a discussion of reasonable values of $\gamma$. See Table 1 of Manuelli and Sargent (1988) for a correction to Lucas's calculations.

### 4.7. Polynomial approximations

Judd (1998) describes a method for iterating on the Bellman equation using a polynomial to approximate the value function and a numerical optimizer to perform the optimization at each iteration. We describe this method in the context of the Bellman equation for a particular problem that we shall encounter later.

In chapter 21, we shall study Hopenhayn and Nicolini's (1997) model of optimal unemployment insurance. A planner wants to provide incentives to an unemployed worker to search for a new job while also partially insuring the worker against bad luck in the search process. The planner seeks to deliver discounted expected utility $V$ to an unemployed worker at minimum cost while providing proper incentives to search for work. Hopenhayn and Nicolini show that the minimum cost $C(V)$ satisfies the Bellman equation

$$C\left(V\right) = \min_{V^u}\left\{c + \beta\left[1 - p\left(a\right)\right]C\left(V^u\right)\right\} \tag{4.7.1}$$

where $c, a$ are given by

$$c = u^{-1}\left[\max\left(0, V + a - \beta\left\{p\left(a\right)V^e + \left[1 - p\left(a\right)\right]V^u\right\}\right)\right]. \tag{4.7.2}$$

and

$$a = \max\left\{0, \frac{\log\left[r\beta\left(V^e - V^u\right)\right]}{r}\right\}. \tag{4.7.3}$$

Here $V$ is a discounted present value that an insurer has promised to an unemployed worker, $V_u$ is a value for next period that the insurer promises the worker if he remains unemployed, $1 - p(a)$ is the probability of remaining unemployed if the worker exerts search effort $a$, and $c$ is the worker's consumption level. Hopenhayn and Nicolini assume that $p(a) = 1 - \exp(ra)$, $r > 0$.

#### 4.7.1. Recommended computational strategy

To approximate the solution of the Bellman equation (4.7.1), we apply a computational procedure described by Judd (1996, 1998). The method uses a polynomial to approximate the $i$th iterate $C_i(V)$ of $C(V)$. This polynomial is stored on the computer in terms of $n + 1$ coefficients. Then at each iteration, the Bellman equation is to be solved at a small number $m \ge n + 1$ values of $V$. This procedure gives values of the $i$th iterate of the value function $C_i(V)$ at those particular $V$'s. Then we interpolate (or “connect the dots”) to fill in the continuous function $C_i(V)$. Substituting this approximation $C_i(V)$ for $C(V)$ in equation (4.7.1), we pass the minimum problem on the right side of equation (4.7.1) to a numerical minimizer. Programming languages like Matlab and Gauss have easy-to-use algorithms for minimizing continuous functions of several variables. We solve one such numerical problem minimization for each node value for $V$. Doing so yields optimized value $C_{i+1}(V)$ at those node points. We then interpolate to build up $C_{i+1}(V)$. We iterate on this scheme to convergence. Before summarizing the algorithm, we provide a brief description of Chebyshev polynomials.

#### 4.7.2. Chebyshev polynomials

Where $n$ is a nonnegative integer and $x \in \Re$, the $n$th Chebyshev polynomial, is

$$T_n\left(x\right) = \cos\left(n\cos^{-1}x\right). \tag{4.7.4}$$

Given coefficients $c_j, j = 0, \ldots, n$, the $n$th-order Chebyshev polynomial approximator is

$$C_n\left(x\right) = c_0 + \sum_{j=1}^{n}c_jT_j\left(x\right). \tag{4.7.5}$$

We are given a real-valued function $f$ of a single variable $x \in [-1, 1]$. For computational purposes, we want to form an approximator to $f$ of the form (4.7.5). Note that we can store this approximator simply as the $n + 1$ coefficients $c_j; j = 0, \ldots, n$. To form the approximator, we evaluate $f(x)$ at $n + 1$ carefully chosen points, then use a least-squares formula to form the $c_j$'s in equation (4.7.5). Thus, to interpolate a function of a single variable $x$ with domain $x \in [-1, 1]$, Judd (1996, 1998) recommends evaluating the function at the $m \ge n + 1$ points $x_k, k = 1, \ldots, m$, where

$$x_k = \cos\left(\frac{2k - 1}{2m}\pi\right), k = 1, \ldots, m. \tag{4.7.6}$$

Here $x_k$ is the zero of the $k$th Chebyshev polynomial on $[-1, 1]$. Given the $m \ge n + 1$ values of $f(x_k)$ for $k = 1, \ldots, m$, choose the least-squares values of $c_j$

$$c_j = \frac{\sum_{k=1}^{m}f\left(x_k\right)T_j\left(x_k\right)}{\sum_{k=1}^{m}T_j\left(x_k\right)^2}, j = 0, \ldots, n \tag{4.7.7}$$

#### 4.7.3. Algorithm: summary

In summary, applied to the Hopenhayn-Nicolini model, the numerical procedure consists of the following steps:

1. Choose upper and lower bounds for $V^u$, so that $V$ and $V^u$ will be understood to reside in the interval $[\underline{V}^u, \overline{V}^u]$. In particular, set $\overline{V}^u = V^e - \frac{1}{\beta p'(0)}$, the bound required to assure positive search effort, computed in chapter 21. Set $\underline{V}^u = V_{rmaut}$.
2. Choose a degree $n$ for the approximator, a Chebyshev polynomial, and a number $m \ge n + 1$ of nodes or grid points.
3. Generate the $m$ zeros of the Chebyshev polynomial on the set $[1, -1]$, given by (4.7.6).
4. By a change of scale, transform the $z_i$'s to corresponding points $V_i^u$ in $[\underline{V}^u, \overline{V}^u]$.
5. Choose initial values of the $n + 1$ coefficients in the Chebyshev polynomial, for example, $c_j = 0, \ldots, n$. Use these coefficients to define the function $C_i(V^u)$ for iteration number $i = 0$.
6. Compute the function $\tilde{C}_i(V) \equiv c + \beta[1 - p(a)]C_i(V^u)$, where $c, a$ are determined as functions of $(V, V^u)$ from equations (4.7.2) and (4.7.3). This computation builds in the functional forms and parameters of $u(c)$ and $p(a)$, as well as $\beta$.
7. For each point $V_\ell^u$, use a numerical minimization program to find $C_{i+1}(V_\ell^u) = \min_{V^u}\tilde{C}_i(V_u)$.
8. Using these $m$ values of $C_{j+1}(V_\ell^u)$, compute new values of the coefficients in the Chebyshev polynomials by using “least squares” [formula (4.7.7)]. Return to step 5 and iterate to convergence.

#### 4.7.4. Shape-preserving splines

Judd (1998) points out that because they do not preserve concavity, using Chebyshev polynomials to approximate value functions can cause problems. He recommends the Schumaker quadratic shape-preserving spline. It ensures that the objective in the maximization step of iterating on a Bellman equation will be concave and differentiable (Judd, 1998, p. 441). Using Schumaker splines avoids the type of internodal oscillations associated with other polynomial approximation methods. The exact interpolation procedure is described in Judd (1998, p. 233). A relatively small number of nodes usually is sufficient. Judd and Solnick (1994) find that this approach outperforms linear interpolation and discrete-state approximation methods in a deterministic optimal growth problem.[7]

> **[Note 7]**　The Matlab program `schumaker.m` (written by Leonardo Rezende of the University of Illinois) can be used to compute the spline. Use the Matlab command `ppval` to evaluate the spline.

### 4.8. Concluding remarks

This chapter has described two of three standard methods for approximating solutions of dynamic programs numerically: discretizing the state space and using polynomials to approximate the value function. The next chapter describes the third method: making the problem have a quadratic return function and linear transition law. A benefit of making the restrictive linear-quadratic assumptions is that they make solving a dynamic program easy by exploiting the ease with which stochastic linear difference equations can be manipulated.
