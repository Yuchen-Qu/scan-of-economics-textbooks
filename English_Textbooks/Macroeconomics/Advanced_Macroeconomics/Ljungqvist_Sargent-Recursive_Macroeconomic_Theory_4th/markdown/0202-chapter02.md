---
title: "Chapter 2 Time Series (continued)"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "96-122"
printed_pages: "57-83"
transcribed: "2026-12-23"
---

### 2.7. The Kalman filter

As a fruitful application of the population regression formula (2.5.6), we derive the celebrated Kalman filter for the state space system for $t \ge 0$:[15]

$$x_{t+1} = Ax_t + Cw_{t+1} \tag{2.7.1}$$

$$y_t = Gx_t + v_t \tag{2.7.2}$$

where $x_t$ is an $n \times 1$ state vector and $y_t$ is an $m \times 1$ vector of signals on the hidden state; $w_{t+1}$ is a $p \times 1$ vector iid sequence of normal random variables with mean 0 and identity covariance matrix, and $v_t$ is another iid vector sequence of normal random variables with mean zero and covariance matrix $R$. We assume that $w_{t+1}$ and $v_s$ are orthogonal (i.e., $Ew_{t+1}v_s' = 0$) for all $t+1$ and $s$ greater than or equal to 0. We assume that

$$x_0 \sim \mathcal{N}\left(\hat{x}_0, \Sigma_0\right). \tag{2.7.3}$$

We assume that we observe $y_t, \ldots, y_0$ but not $x_t, \ldots, x_0$ at time $t$. We know all first and second moments implied by the structure (2.7.1), (2.7.2), (2.7.3).

We work forward in time, starting at time $t = 0$ before we observe $y_0$. Specification (2.7.2), (2.7.3) implies that the conditional distribution of $y_0$ is

$$y_0 \sim \mathcal{N}\left(G\hat{x}_0, G\Sigma_0G' + R\right). \tag{2.7.4}$$

For $t \ge 0$, let $y^t = [y_t, y_{t-1}, \ldots, y_0]$. We want seek an expression for the probability distribution of $y_t$ conditional on history $y^{t-1}$ that has a convenient recursive representation. The Kalman filter attains that by constructing recursive formulas for objects $\hat{x}_t, \Sigma_t$ that appear in the following generalization of (2.7.4)

$$y_t \sim \mathcal{N}\left(G\hat{x}_t, G\Sigma_tG' + R\right). \tag{2.7.5}$$

The objects $\hat{x}_t, \Sigma_t$ characterize the population regression $\hat{x}_t = E[x_t|y_{t-1}, \ldots, y_0]$ and the covariance matrix $\Sigma_t = E(x_t - \hat{x}_t)(x_t - \hat{x}_t)'$.

At each date, our approach is to regress what we don't know on what we know. Let's start at date $t = 0$. We arrive at date 0 knowing $\hat{x}_0, \Sigma_0$. Then we observe $y_0$ and make inferences. It will turn out that among the objects with which we leave time $t = 0$ will be $\hat{x}_1, \Sigma_1$. This gives a perspective from which “we are in the same situation at the start of period 1 that we were at the start of period 0”, an insight that activates a recursion.

We use the insight that the information in $y_0$ that is new relative to the information $(\hat{x}_0, \Sigma_0)$ that we knew before observing $y_0$ is $a_0 \equiv y_0 - G\hat{x}_0$. Thus, before we observe $y_0$, we regard $x_0$ as a random vector with mean $\hat{x}_0$ and covariance matrix $\Sigma_0$. Then we observe the random vector $y_0$ linked to $x_0$ by the time 0 version of equation (2.7.2). We form revised beliefs about the mean of $x_0$ after observing $y_0$ by computing the distribution of $x_0$ conditional on $y_0$. The conditional mean $E[x_0|y_0] = \hat{x}_0 + L_0(y_0 - G\hat{x}_0)$ satisfies the appropriate version of the population regression formula (2.5.6), namely,

$$x_0 - \hat{x}_0 = L_0\left(y_0 - G\hat{x}_0\right) + \eta \tag{2.7.6}$$

where $\eta$ is a matrix of least squares residuals whose orthogonality to $(y_0 - G\hat{x}_0)$ characterizes $L_0$ as population least squares regression coefficients. The least squares orthogonality conditions are

$$E\left(x_0 - \hat{x}_0\right)\left(y_0 - G\hat{x}_0\right)' = L_0E\left(y_0 - G\hat{x}_0\right)\left(y_0 - G\hat{x}_0\right)'.$$

Evaluating the moment matrices and solving for $L_0$ gives the formula

$$L_0 = \Sigma_0G'\left(G\Sigma_0G' + R\right)^{-1}. \tag{2.7.7}$$

Having constructed $E[x_0|y_0]$, we can construct $\hat{x}_1 = E[x_1|y_0]$ as follows.[16] Equation (2.7.1) implies that $E[x_1|\hat{x}_0] = A\hat{x}_0$ and that

$$x_1 = A\hat{x}_0 + A\left(x_0 - \hat{x}_0\right) + Cw_1. \tag{2.7.8}$$

Furthermore, applying (2.7.6) shows that $Ex_1|y_0 = A\hat{x}_0 + AL_0(y_0 - G\hat{x}_0)$, which we express as

$$\hat{x}_1 = A\hat{x}_0 + K_0\left(y_0 - G\hat{x}_0\right). \tag{2.7.9}$$

where

$$K_0 = A\Sigma_0G'\left(G\Sigma_0G' + R\right)^{-1}. \tag{2.7.10}$$

> **[Note 15]**　In exercise 2.22, we ask you to derive the Kalman filter for a state space system that uses a different timing convention and that allows the state and measurement noises to be correlated.

> **[Note 16]**　It is understood that we know $\hat{x}_0$. Instead of writing $E[x_1|y_0, \hat{x}_0]$, we choose simply to write $E[x_1|y_0]$, but we intend the meaning to be the same. More generally, when we write $E[x_t|y^{t-1}]$, it is understood that the mathematical expectation is also conditioned on $\hat{x}_0$.

Subtract (2.7.9) from (2.7.8) to get

$$x_1 - \hat{x}_1 = A\left(x_0 - \hat{x}_0\right) + Cw_1 - K_0\left(y_0 - G\hat{x}_0\right). \tag{2.7.11}$$

Use this equation and $y_0 = Gx_0 + v_0$ to compute the following formula for the conditional variance $E(x_1 - \hat{x}_1)(x_1 - \hat{x}_1)' = \Sigma_1$:

$$\Sigma_1 = \left(A - K_0G\right)\Sigma_0\left(A - K_0G\right)' + \left(CC' + K_0RK_0'\right). \tag{2.7.12}$$

Thus, we have deduced the conditional distribution $x_1|y_0 \sim \mathcal{N}(\hat{x}_1, \Sigma_1)$. Collecting equations, we can write

$$\begin{aligned}a_0 &= y_0 - G\hat{x}_0 \\ K_0 &= A\Sigma_0G'\left(G\Sigma_0G' + R\right)^{-1} \\ \hat{x}_1 &= A\hat{x}_0 + K_0a_0 \\ \Sigma_1 &= CC' + K_0RK_0' + \left(A - K_0G\right)\Sigma_0\left(A - K_0G\right)'.\end{aligned} \tag{2.7.13a-d}$$

Among the outcomes of system (2.7.13) is a conditional mean, covariance pair $(\hat{x}_1, \Sigma_1)$. It is appropriate to view system (2.7.13) as a mapping a mean, covariance pair $(\hat{x}_0, \Sigma_0)$ into a mean, covariance pair $(\hat{x}_1, \Sigma_1)$, with auxiliary intermediate outputs $(a_0, K_0)$. The Kalman filter iterates on this mapping to arrive at the following recursions for $t \ge 0$:

$$\begin{aligned}a_t &= y_t - G\hat{x}_t \\ K_t &= A\Sigma_tG'\left(G\Sigma_tG' + R\right)^{-1} \\ \hat{x}_{t+1} &= A\hat{x}_t + K_ta_t \\ \Sigma_{t+1} &= CC' + K_tRK_t' + \left(A - K_tG\right)\Sigma_t\left(A - K_tG\right)'.\end{aligned} \tag{2.7.14a-d}$$

System (2.7.14) is the celebrated Kalman filter, and $K_t$ is called the Kalman gain. Substituting for $K_t$ from (2.7.14b) allows us to rewrite (2.7.14d) as

$$\Sigma_{t+1} = A\Sigma_tA' + CC' - A\Sigma_tG'\left(G\Sigma_tG' + R\right)^{-1}G\Sigma_tA'. \tag{2.7.15}$$

Equation (2.7.15) is known as a matrix Riccati difference equation that restricts a sequence of covariance matrices $\{\Sigma_t\}_{t=0}^\infty$.[17]

> **[Note 17]**　In a different context, we shall encounter equations that will remind us of (2.7.14b), (2.7.15). See chapter 5, page 142.

#### 2.7.0.1. Gram-Schmidt process

The Kalman filter in effect uses a sequence of least squares projections called a Gram-Schmidt process to construct an orthogonal basis for the information set $y_{t-1}, y_{t-2}, \ldots, y_0$. Instead of computing $E[x_t|y_{t-1}, y_{t-2}, \ldots, y_0]$ as one big least squares regression, the Gram-Schmidt process computes a sequence of much smaller regressions on successive components $a_s$ of an orthogonal basis $[a_{t-1}, a_{t-2}, \ldots, a_0]$ for the linear space spanned by $[y_{t-1}, y_{t-2}, \ldots, y_0]$.

The random vector $a_t = y_t - E[y_t|y_{t-1}, \ldots, y_0]$ is called the 'innovation' for $y_t$ with respect to the information set $y^{t-1}$. It is the part of $y_t$ that cannot be predicted from past values of $y$. Note that $Ea_ta_t' = (G\Sigma_tG' + R)$, the moment matrix whose inverse appears on the right side of the least squares regression formula (2.7.14b). A direct calculation that uses $a_t = G(x_t - \hat{x}_t) + v_t$ and $a_{t-1} = G(x_{t-1} - \hat{x}_{t-1}) + v_{t-1}$ to compute expected values of products shows that $Ea_ta_{t-1}' = 0$, and more generally that $E[a_t|a_{t-1}, \ldots, a_0] = 0$.[18]

Sometimes (2.7.14) is called a 'whitening filter' that takes a process $\{y_t\}$ of signals as an input and produces a process $\{a_t\}$ of innovations as an output. The linear space $H(a^t)$ is an orthogonal basis for the linear space $H(y^t)$.

#### 2.7.0.2. Hidden Markov model

System (2.7.1), (2.7.2), (2.7.3) is an example of a hidden Markov model. The stochastic process $\{y_t\}_{t=0}^\infty$ of observables is not Markov, but the hidden process $\{x_t\}_{t=0}^\infty$ is Markov, and so is the process $\{\hat{x}_t, \Sigma_t\}$ that constitutes sufficient statistics for the probability distributions of $y_t$ conditional on $[y_{t-1}, y_{t-2}, \ldots, y_0]$.

> **[Note 18]**　An alternative argument based on first principles proceeds as follows. Let $H(y^t)$ denote the linear space of all linear combinations of $y^t$. Note that $a_{t+1} = y_{t+1} - Ey_{t+1}y^t$; that $a_t \in H(y^t)$; that by virtue of being a least-squares error, $a_{t+1} \perp H(y^t)$; and that therefore $a_{t+1} \perp a_t$, and more generally, $a_{t+1} \perp a^t$. Thus, $\{a_t\}$ is a 'white noise' process of innovations to the $\{y_t\}$ process.

### 2.8. Estimation again

The innovations representation that emerges from the Kalman filter is

$$\begin{aligned}\hat{x}_{t+1} &= A\hat{x}_t + K_ta_t \\ y_t &= G\hat{x}_t + a_t\end{aligned} \tag{2.8.1a, 2.8.1b}$$

where for $t \ge 1$, $\hat{x}_t = E[x_t|y^{t-1}]$ and $Ea_ta_t' = G\Sigma_tG' + R \equiv \Omega_t$. Evidently, for $t \ge 1$, $E[y_t|y^{t-1}] = G\hat{x}_t$ and the distribution of $y_t$ conditional on $y^{t-1}$ is $\mathcal{N}(G\hat{x}_t, \Omega_t)$. The objects $G\hat{x}_t, \Omega_t$ emerging from the Kalman filter are thus sufficient statistics for the distribution of $y_t$ conditioned on $y^{t-1}$ for $t \ge 1$. The sufficient statistics and also the innovation $a_t = y_t - G\hat{x}_t$ can be calculated recursively from (2.7.14). The unconditional distribution of $y_0$ is evidently $\mathcal{N}(G\hat{x}_0, \Omega_0)$.

As a counterpart to (2.6.2), we can factor the likelihood function for a sample $(y_T, y_{T-1}, \ldots, y_0)$ as

$$f\left(y_T, \ldots, y_0\right) = f\left(y_T|y^{T-1}\right)f\left(y_{T-1}|y^{T-2}\right)\cdots f\left(y_1|y_0\right)f\left(y_0\right). \tag{2.8.2}$$

The log of the conditional density of the $m \times 1$ vector $y_t$ is

$$\log f\left(y_t|y^{t-1}\right) = -.5m\log\left(2\pi\right) - .5\log\det\left(\Omega_t\right) - .5a_t'\Omega_t^{-1}a_t. \tag{2.8.3}$$

We can use (2.8.3) and (2.7.14) to evaluate the likelihood function (2.8.2) recursively for a given set of parameter values $\theta$ that underlie the matrices $A, G, C, R$. Such calculations are at the heart of efficient strategies for computing maximum-likelihood estimators of free parameters.[19]

The likelihood function is also an essential object for a Bayesian statistician.[20] It completely summarizes how the data influence the Bayesian posterior via the following application of Bayes' law. Where $\theta$ is our parameter vector, $y_0^T$ our data record, and $\tilde{p}(\theta)$ a probability density that summarizes our prior 'views' or 'information' about $\theta$ *before* seeing $y_0^T$; our views about $\theta$ *after* seeing $y_0^T$ are described by a *posterior probability* $\tilde{p}(\theta|y_0^T)$ that is constructed from Bayes's law via

$$\tilde{p}\left(\theta|y_0^T\right) = \frac{f\left(y_0^T|\theta\right)\tilde{p}\left(\theta\right)}{\int f\left(y_0^T|\theta\right)\tilde{p}\left(\theta\right)d\theta},$$

where the denominator is the marginal joint density $f(y_0^T)$ of $y_0^T$.

> **[Note 19]**　See Hansen (1982); Eichenbaum (1991); Christiano and Eichenbaum (1992); Burnside, Eichenbaum, and Rebelo (1993); and Burnside and Eichenbaum (1996a, 1996b) for alternative estimation strategies.

> **[Note 20]**　See Canova (2007), Christensen and Kiefer (2009), and DeJong and Dave (2011) for extensive descriptions of how Bayesian and maximum likelihood methods can be applied to macroeconomic and other dynamic models.

### 2.9. Vector autoregressions and the Kalman filter

#### 2.9.1. Conditioning on the semi-infinite past of $y$

Under conditions summarized, for example, by Anderson, Hansen, McGrattan, and Sargent (1996), iterations on (2.7.14b), (2.7.14d) converge to time-invariant $K, \Sigma$ for any positive semi-definite initial covariance matrix $\Sigma_0$. A time-invariant matrix $\Sigma_t = \Sigma$ that solves (2.7.14d) is the covariance matrix of $x_t$ around $Ex_t|\{y_{-\infty}^{t-1}\}$, where $\{y_{-\infty}^{t-1}\}$ denotes the semi-infinite history of $y_s$ for all dates on or before $t-1$.[21]

#### 2.9.2. A time-invariant VAR

Suppose that the fixed point of (2.7.14d) just described exists. If we initiate (2.7.14d) from this fixed point $\Sigma$, then the innovations representation becomes time invariant:

$$\begin{aligned}\hat{x}_{t+1} &= A\hat{x}_t + Ka_t \\ y_t &= G\hat{x}_t + a_t\end{aligned} \tag{2.9.1a, 2.9.1b}$$

where $Ea_ta_t' = G\Sigma G' + R$. Use (2.9.1) to express $\hat{x}_{t+1} = (A - KG)\hat{x}_t + Ky_t$. If we assume that the eigenvalues of $A - KG$ are bounded in modulus below

> **[Note 21]**　The Matlab program `kfilter.m` implements the time-invariant Kalman filter, allowing for correlation between the $w_{t+1}$ and $v_t$ Also see exercise 2.22.

unity,[22] we can solve the preceding equation to get

$$\hat{x}_{t+1} = \sum_{j=0}^{\infty}\left(A - KG\right)^jKy_{t-j}. \tag{2.9.2}$$

Then solving (2.9.1b) for $y_t$ gives the *vector autoregression*

$$y_t = G\sum_{j=0}^{\infty}\left(A - KG\right)^jKy_{t-j-1} + a_t, \tag{2.9.3}$$

where by construction

$$E\left[a_ty_{t-j-1}'\right] = 0 \quad \forall j \ge 0. \tag{2.9.4}$$

The orthogonality conditions (2.9.4) identify (2.9.3) as a vector autoregression.

> **[Note 22]**　Anderson, Hansen, McGrattan, and Sargent (1996) show assumptions that guarantee that the eigenvalue of $A - KG$ are bounded in modulus below unity.

#### 2.9.3. Interpreting VARs

Equilibria of economic models (or linear or log-linear approximations to them – see chapter 11 and the examples in section 2.12 of this chapter and appendix C of chapter 14) typically take the form of the state space system (2.7.1),(2.7.2). This hidden Markov model disturbs the evolution of the state $x_t$ by the $p \times 1$ shock vector $w_{t+1}$ and it perturbs the $m \times 1$ vector of observed variables $y_t$ by the $m \times 1$ vector of measurement errors. Thus, $p + m$ shocks impinge on $y_t$. An economic theory typically makes $w_{t+1}, v_t$ be directly interpretable as shocks that impinge on preferences, technologies, endowments, information sets, and measurements. The state space system (2.7.1),(2.7.2) is a representation of the stochastic process $y_t$ in terms of these interpretable shocks. But the typical situation is that these shocks can not be recovered directly from the $y_t$s, even when we know the matrices $A, G, C, R$.

The innovations representation (2.9.1a), (2.9.1b) represents the stochastic process $y_t$ in terms of an $m \times 1$ vector of shocks $a_t$ that would be recovered by running an infinite-order (population) vector autoregression for $y_t$. Because of its role in constructing the mapping from the original representation (2.7.1),(2.7.2) to the one associated with the vector autoregression (2.9.3), the Kalman filter is a very useful tool for interpreting vector autoregressions.

### 2.10. Applications of the Kalman filter

#### 2.10.1. Muth's reverse engineering exercise

Phillip Cagan (1956) and Milton Friedman (1957) posited that to form expectations of future values of a scalar $y_t$, people use the following “adaptive expectations” scheme:

$$y_{t+1}^* = K\sum_{j=0}^{\infty}\left(1 - K\right)^jy_{t-j} \tag{2.10.1a}$$

or

$$y_{t+1}^* = \left(1 - K\right)y_t^* + Ky_t, \tag{2.10.1b}$$

where $y_{t+1}^*$ is people's expectation.[23] Friedman used this scheme to describe people's forecasts of future income. Cagan used it to model their forecasts of inflation during hyperinflations. Cagan and Friedman did not assert that the scheme is an optimal one, and so did not fully defend it. Muth (1960) wanted to understand the circumstances under which this forecasting scheme would be optimal. Therefore, he sought a stochastic process for $y_t$ such that equation (2.10.1) would be optimal. In effect, he posed and solved an “inverse optimal prediction” problem of the form “You give me the forecasting scheme; I have to find the stochastic process that makes the scheme optimal.” Muth solved the problem using classical (nonrecursive) methods. The Kalman filter was first described in print in the same year as Muth's solution of this problem (Kalman, 1960). The Kalman filter lets us solve Muth's problem quickly.

Muth studied the model

$$x_{t+1} = x_t + w_{t+1} \tag{2.10.2a}$$

$$y_t = x_t + v_t, \tag{2.10.2b}$$

> **[Note 23]**　See Hamilton (1994) and Kim and Nelson (1999) for diverse applications of the Kalman filter. Appendix B (see Technical Appendixes) briefly describes a discrete-state nonlinear filtering problem.

where $y_t, x_t$ are scalar random processes, and $w_{t+1}, v_t$ are mutually independent i.i.d. Gaussian random processes with means of zero and variances $Ew_{t+1}^2 = Q, Ev_t^2 = R$, and $Ev_sw_{t+1} = 0$ for all $t, s$. The initial condition is that $x_0$ is Gaussian with mean $\hat{x}_0$ and variance $\Sigma_0$. Muth sought formulas for $\hat{x}_{t+1} = E[x_{t+1}|y^t]$, where $y^t = [y_t, \ldots, y_0]$.

![Figure 2.10.1](../images/chapter2/fig2-10-1-fixed-point.png)

*Figure 2.10.1: Graph of $f(\Sigma) = \frac{\Sigma(R+Q)+QR}{\Sigma+R}$, $Q = R = 1$, against the 45-degree line. Iterations on the Riccati equation for $\Sigma_t$ converge to the fixed point.*

For this problem, $A = 1, CC' = Q, G = 1$, making the Kalman filtering equations become

$$K_t = \frac{\Sigma_t}{\Sigma_t + R} \tag{2.10.3a}$$

$$\Sigma_{t+1} = \Sigma_t + Q - \frac{\Sigma_t^2}{\Sigma_t + R}. \tag{2.10.3b}$$

The second equation can be rewritten

$$\Sigma_{t+1} = \frac{\Sigma_t\left(R + Q\right) + QR}{\Sigma_t + R}. \tag{2.10.4}$$

For $Q = R = 1$, Figure 2.10.1 plots the function $f(\Sigma) = \frac{\Sigma(R+Q)+QR}{\Sigma+R}$ appearing on the right side of equation (2.10.4) for values $\Sigma \ge 0$ against the 45-degree

line. Note that $f(0) = Q$. This graph identifies the fixed point of iterations on $f(\Sigma)$ as the intersection of $f(\cdot)$ and the 45-degree line. That the slope of $f(\cdot)$ is less than unity at the intersection assures us that the iterations on $f$ will converge as $t \to +\infty$ starting from any $\Sigma_0 \ge 0$.

Muth studied the solution of this problem as $t \to \infty$. Evidently, $\Sigma_t \to \Sigma_\infty \equiv \Sigma$ is the fixed point of a graph like Figure 2.10.1. Then $K_t \to K$ and the formula for $\hat{x}_{t+1}$ becomes

$$\hat{x}_{t+1} = \left(1 - K\right)\hat{x}_t + Ky_t \tag{2.10.5}$$

where $K = \frac{\Sigma}{\Sigma+R} \in (0, 1)$. This is a version of Cagan's adaptive expectations formula. It can be shown that $K \in [0, 1]$ is an increasing function of $\frac{Q}{R}$. Thus, $K$ is the fraction of the innovation $a_t$ that should be regarded as 'permanent' and $1 - K$ is the fraction that is purely transitory. Iterating backward on equation (2.10.5) gives $\hat{x}_{t+1} = K\sum_{j=0}^{t}(1 - K)^jy_{t-j} + (1 - K)^{t+1}\hat{x}_0$, which is a version of Cagan and Friedman's geometric distributed lag formula. Using equations (2.10.2), we find that $E[y_{t+j}|y^t] = E[x_{t+j}|y^t] = \hat{x}_{t+1}$ for all $j \ge 1$. This result in conjunction with equation (2.10.5) establishes that the adaptive expectation formula (2.10.5) gives the optimal forecast of $y_{t+j}$ for all horizons $j \ge 1$. This finding is remarkable because for most processes, the optimal forecast will depend on the horizon. That there is a single optimal forecast for all horizons justifies the term *permanent income* that Milton Friedman (1955) chose to describe the forecast of income.

The dependence of the forecast on horizon can be studied using the formulas

$$E\left[x_{t+j}|y^{t-1}\right] = A^j\hat{x}_t \tag{2.10.6a}$$

$$E\left[y_{t+j}|y^{t-1}\right] = GA^j\hat{x}_t \tag{2.10.6b}$$

In the case of Muth's example,

$$E\left[y_{t+j}|y^{t-1}\right] = \hat{y}_t = \hat{x}_t \quad \forall j \ge 0.$$

For Muth's model, the innovations representation is

$$\hat{x}_{t+1} = \hat{x}_t + Ka_t$$

$$y_t = \hat{x}_t + a_t,$$

where $a_t = y_t - E[y_t|y_{t-1}, y_{t-2}, \ldots]$. The innovations representation implies that

$$y_{t+1} - y_t = a_{t+1} + \left(K - 1\right)a_t. \tag{2.10.7}$$

Equation (2.10.7) represents $\{y_t\}$ as a process whose first difference is a first-order moving average process. Notice how Friedman's adaptive expectations coefficient $K$ appears in this representation.

#### 2.10.2. Jovanovic's application

In chapter 6, we will describe a version of Jovanovic's (1979) matching model, at the core of which is a “signal-extraction” problem that simplifies Muth's problem. Let $x_t, y_t$ be scalars with $A = 1, C = 0, G = 1, R > 0$. Let $x_0$ be Gaussian with mean $\mu$ and variance $\Sigma_0$. Interpret $x_t$ (which is evidently constant with this specification) as the hidden value of $\theta$, a “match parameter”. Let $y^t$ denote the history of $y_s$ from $s = 0$ to $s = t$. Define $m_t \equiv \hat{x}_{t-1} = E[\theta|y^t]$ and $\Sigma_{t+1} = E(\theta - m_t)^2$. Then the Kalman filter becomes

$$m_t = \left(1 - K_t\right)m_{t-1} + K_ty_t \tag{2.10.8a}$$

$$K_t = \frac{\Sigma_t}{\Sigma_t + R} \tag{2.10.8b}$$

$$\Sigma_{t+1} = \frac{\Sigma_tR}{\Sigma_t + R}. \tag{2.10.8c}$$

The recursions are to be initiated from $(m_{-1}, \Sigma_0)$, a pair that embodies all “prior” knowledge about the position of the system. It is easy to see from Figure 2.10.1 that when $CC' \equiv Q = 0$, $\Sigma = 0$ is the limit point of iterations on equation (2.10.8c) starting from any $\Sigma_0 \ge 0$. Thus, the value of the match parameter is eventually learned.

It is instructive to write equation (2.10.8c) as

$$\frac{1}{\Sigma_{t+1}} = \frac{1}{\Sigma_t} + \frac{1}{R}. \tag{2.10.9}$$

The reciprocal of the variance is often called the *precision* of the estimate. According to equation (2.10.9) the precision increases without bound as $t$ grows, and $\Sigma_{t+1} \to 0$.[24]

> **[Note 24]**　As a further special case, consider when there is zero precision initially $(\Sigma_0 = +\infty)$. Then solving the difference equation (2.10.9) gives $\frac{1}{\Sigma_t} = t/R$. Substituting this into equations (2.10.8) gives $K_t = (t+1)^{-1}$, so that the Kalman filter becomes $m_0 = y_0$ and $m_t = [1 - (t+1)^{-1}]m_{t-1} + (t+1)^{-1}y_t$, which implies that $m_t = (t+1)^{-1}\sum_{s=0}^{t} y_t$, the sample mean, and $\Sigma_t = R/t$.

We can represent the Kalman filter in the form

$$m_{t+1} = m_t + K_{t+1}a_{t+1}$$

which implies that

$$E\left(m_{t+1} - m_t\right)^2 = K_{t+1}^2\sigma_{a,t+1}^2$$

where $a_{t+1} = y_{t+1} - m_t$ and the variance of $a_t$ is equal to $\sigma_{a,t+1}^2 = (\Sigma_{t+1} + R)$ from equation (5.6.5). This implies

$$E\left(m_{t+1} - m_t\right)^2 = \frac{\Sigma_{t+1}^2}{\Sigma_{t+1} + R}.$$

For the purposes of our discrete-time counterpart of the Jovanovic model in chapter 6, it will be convenient to represent the motion of $m_{t+1}$ by means of the equation

$$m_{t+1} = m_t + g_{t+1}u_{t+1}$$

where $g_{t+1} \equiv \left(\frac{\Sigma_{t+1}^2}{\Sigma_{t+1}+R}\right)^{.5}$ and $u_{t+1}$ is a standardized i.i.d. normalized and standardized with mean zero and variance 1 constructed to obey $g_{t+1}u_{t+1} \equiv K_{t+1}a_{t+1}$.

### 2.11. The spectrum

For a covariance stationary stochastic process, all second moments can be encoded in a complex-valued matrix called the *spectral density* matrix. The autocovariance sequence for the process determines the spectral density. Conversely, the spectral density can be used to determine the autocovariance sequence.

Under the assumption that $A$ is a stable matrix,[25] the state $x_t$ converges to a unique covariance stationary probability distribution as $t$ approaches infinity. The spectral density matrix of this covariance stationary distribution $S_x(\omega)$ is defined to be the Fourier transform of the covariogram of $x_t$:

$$S_x\left(\omega\right) \equiv \sum_{\tau=-\infty}^{\infty} C_x\left(\tau\right)e^{-i\omega\tau}. \tag{2.11.1}$$

For the system (2.4.1), the spectral density of the stationary distribution is given by the formula

$$S_x\left(\omega\right) = \left[I - Ae^{-i\omega}\right]^{-1}CC'\left[I - A'e^{+i\omega}\right]^{-1}, \quad \forall \omega \in [-\pi, \pi]. \tag{2.11.2}$$

The spectral density summarizes all covariances. They can be recovered from $S_x(\omega)$ by the Fourier inversion formula[26]

$$C_x\left(\tau\right) = (1/2\pi)\int_{-\pi}^{\pi} S_x\left(\omega\right)e^{+i\omega\tau}d\omega.$$

Setting $\tau = 0$ in the inversion formula gives

$$C_x\left(0\right) = (1/2\pi)\int_{-\pi}^{\pi} S_x\left(\omega\right)d\omega,$$

which shows that the spectral density decomposes covariance across frequencies.[27] A formula used in the process of generalized method of moments (GMM) estimation emerges by setting $\omega = 0$ in equation (2.11.1), which gives

$$S_x\left(0\right) \equiv \sum_{\tau=-\infty}^{\infty} C_x\left(\tau\right).$$

> **[Note 25]**　It is sufficient that the only eigenvalue of $A$ not strictly less than unity in modulus is that associated with the constant, which implies that $A$ and $C$ fit together in a way that validates (2.11.2).

> **[Note 26]**　Spectral densities for continuous-time systems are discussed by Kwakernaak and Sivan (1972). For an elementary discussion of discrete-time systems, see Sargent (1987a). Also see Sargent (1987a, chap. 11) for definitions of the spectral density function and methods of evaluating this integral.

> **[Note 27]**　More interestingly, the spectral density achieves a decomposition of covariance into components that are orthogonal across frequencies.

![Figure 2.11.1](../images/chapter2/fig2-11-1-impulse-spectrum.png)

*Figure 2.11.1: Impulse response, spectrum, covariogram, and sample path of process $(1 - 1.3L + .7L^2)y_t = w_t$.*

![Figure 2.11.2](../images/chapter2/fig2-11-2-impulse-spectrum.png)

*Figure 2.11.2: Impulse response, spectrum, covariogram, and sample path of process $(1 - .9L)y_t = w_t$.*

#### 2.11.1. Examples

To give some practice in reading spectral densities, we used the Matlab program bigshow3.m to generate Figures 2.11.2, 2.11.3, 2.11.1, and 2.11.4. The program

![Figure 2.11.3](../images/chapter2/fig2-11-3-impulse-spectrum.png)

*Figure 2.11.3: Impulse response, spectrum, covariogram, and sample path of process $(1 - .8L^1)y_t = w_t$.*

![Figure 2.11.4](../images/chapter2/fig2-11-4-impulse-spectrum.png)

*Figure 2.11.4: Impulse response, spectrum, covariogram, and sample path of process $(1 - .98L)y_t = (1 - .7L)w_t$.*

takes as an input a univariate process of the form

$$a\left(L\right)y_t = b\left(L\right)w_t,$$

where $w_t$ is a univariate martingale difference sequence with unit variance, where $a(L) = 1 - a_2L - a_3L^2 - \cdots - a_nL^{n-1}$ and $b(L) = b_1 + b_2L + \cdots + b_nL^{n-1}$, and where we require that $a(z) = 0$ imply that $|z| > 1$. The program computes and displays a realization of the process, the impulse response function from $w$ to $y$, and the spectrum of $y$. By using this program, a reader can teach himself to read spectra and impulse response functions. Figure 2.11.2 is for the pure autoregressive process with $a(L) = 1 - .9L, b = 1$. The spectrum sweeps downward in what C.W.J. Grauger (1966) called the “typical spectral shape” for an economic time series. Figure 2.11.3 sets $a = 1 - .8L^4, b = 1$. This is a process with a strong seasonal component. That the spectrum peaks at $\pi$ and $\pi/2$ is a telltale sign of a strong seasonal component. Figure 2.11.1 sets $a = 1 - 1.3L + .7L^2, b = 1$. This is a process that has a spectral peak in the interior of $(0, \pi)$ and cycles in its covariogram.[28] Figure 2.11.4 sets $a = 1 - .98L, b = 1 - .7L$. This is a version of a process studied by Muth (1960). After the first lag, the impulse response declines as $.99^j$, where $j$ is the lag length.

> **[Note 28]**　See Sargent (1987a) for a more extended discussion.

### 2.12. Example: the LQ permanent income model

To illustrate several of the key ideas of this chapter, this section describes the linear quadratic savings problem whose solution is a rational expectations version of the permanent income model of Friedman (1956) and Hall (1978). We use this model as a vehicle for illustrating impulse response functions, alternative notions of the state, the idea of cointegration, and an invariant subspace method.

The LQ permanent income model is a modification (and not quite a special case, for reasons that will be apparent later) of the following “savings problem” to be studied in chapter 17. A consumer has preferences over consumption streams that are ordered by the utility functional

$$E_0\sum_{t=0}^{\infty}\beta^tu\left(c_t\right) \tag{2.12.1}$$

where $E_t$ is the mathematical expectation conditioned on the consumer's time $t$ information, $c_t$ is time $t$ consumption, $u(c)$ is a strictly concave one-period utility function, and $\beta \in (0, 1)$ is a discount factor. The consumer maximizes (2.12.1) by choosing a consumption, borrowing plan $\{c_t, b_{t+1}\}_{t=0}^{\infty}$ subject to the sequence of budget constraints

$$c_t + b_t = R^{-1}b_{t+1} + y_t \tag{2.12.2}$$

where $y_t$ is an exogenous stationary endowment process, $R$ is a constant gross risk-free interest rate, $b_t$ is one-period risk-free debt maturing at $t$, and $b_0$ is a given initial condition. We shall assume that $R^{-1} = \beta$. For example, we might assume that the endowment process has the state-space representation

$$z_{t+1} = A_{22}z_t + C_2w_{t+1} \tag{2.12.3a}$$

$$y_t = U_yz_t \tag{2.12.3b}$$

where $w_{t+1}$ is an i.i.d. process with mean zero and identity contemporaneous covariance matrix, $A_{22}$ is a stable matrix, its eigenvalues being strictly below unity in modulus, and $U_y$ is a selection vector that identifies $y$ with a particular linear combination of the $z_t$. We impose the following condition on the consumption, borrowing plan:

$$E_0\sum_{t=0}^{\infty}\beta^tb_t^2 < +\infty. \tag{2.12.4}$$

This condition suffices to rule out Ponzi schemes. The *state* vector confronting the household at $t$ is $\begin{bmatrix} b_t & z_t \end{bmatrix}'$, where $b_t$ is its one-period debt falling due at the beginning of period $t$ and $z_t$ contains all variables useful for forecasting its future endowment. We impose this condition to rule out an always-borrow scheme that would allow the household to enjoy bliss consumption forever. The rationale for imposing this condition is to make the solution resemble the solution of problems to be studied in chapter 17 that impose nonnegativity on the consumption path. First-order conditions for maximizing (2.12.1) subject to (2.12.2) are[29]

$$E_tu'\left(c_{t+1}\right) = u'\left(c_t\right), \quad \forall t \ge 0. \tag{2.12.5}$$

For the rest of this section we assume the quadratic utility function $u(c_t) = -.5(c_t - \gamma)^2$, where $\gamma$ is a bliss level of consumption. Then (2.12.5) implies[30]

$$E_tc_{t+1} = c_t. \tag{2.12.6}$$

> **[Note 29]**　We shall study how to derive this first-order condition in detail in later chapters.

> **[Note 30]**　A linear marginal utility is essential for deriving (2.12.6) from (2.12.5). Suppose instead that we had imposed the following more standard assumptions on the utility function: $u'(c) > 0, u''(c) < 0, u'''(c) > 0$ and required that $c \ge 0$. The Euler equation remains (2.12.5). But the fact that $u''' < 0$ implies via Jensen's inequality that $E_tu'(c_{t+1}) > u'(E_tc_{t+1})$. This inequality together with (2.12.5) implies that $E_tc_{t+1} > c_t$ (consumption is said to be a 'submartingale'), so that consumption stochastically diverges to $+\infty$. The consumer's savings also diverge to $+\infty$. Chapter 17 discusses this 'precautionary savings' divergence result in depth.

> **[Note 31]**　That $c_t$ can be negative explains why we impose condition (2.12.4) instead of an upper bound on the level of borrowing, such as the natural borrowing limit of chapters 8, 17, and 18.

Along with the quadratic utility specification, we allow consumption $c_t$ to be negative.[31]

To deduce the optimal decision rule, we have to solve the system of difference equations formed by (2.12.2) and (2.12.6) subject to the boundary condition (2.12.4). To accomplish this, solve (2.12.2) forward and impose $\lim_{T \to +\infty}\beta^Tb_{T+1} = 0$ to get

$$b_t = \sum_{j=0}^{\infty}\beta^j\left(y_{t+j} - c_{t+j}\right). \tag{2.12.7}$$

Imposing $\lim_{T \to +\infty}\beta^Tb_{T+1} = 0$ suffices to impose (2.12.4) on the debt path. Take conditional expectations on both sides of (2.12.7) and use (2.12.6) and the law of iterated expectations to deduce

$$b_t = \sum_{j=0}^{\infty}\beta^jE_ty_{t+j} - \frac{1}{1-\beta}c_t \tag{2.12.8}$$

or

$$c_t = \left(1 - \beta\right)\left[\sum_{j=0}^{\infty}\beta^jE_ty_{t+j} - b_t\right]. \tag{2.12.9}$$

If we define the net rate of interest $r$ by $\beta = \frac{1}{1+r}$, we can also express this equation as

$$c_t = \frac{r}{1+r}\left[\sum_{j=0}^{\infty}\beta^jE_ty_{t+j} - b_t\right]. \tag{2.12.10}$$

Equation (2.12.9) or (2.12.10) expresses consumption as equaling economic *income*, namely, a constant marginal propensity to consume or interest factor $\frac{r}{1+r}$ times the sum of nonfinancial wealth $\sum_{j=0}^{\infty}\beta^jE_ty_{t+j}$ and financial wealth $-b_t$. Notice that (2.12.9) or (2.12.10) represents $c_t$ as a function of the *state* $\begin{bmatrix} b_t, z_t \end{bmatrix}$ confronting the household, where from (2.12.3) $z_t$ contains the information useful for forecasting the endowment process.

#### 2.12.1. Another representation

Pulling together our preceding results, we can regard $z_t, b_t$ as the time $t$ state, where $z_t$ is an *exogenous* component of the state and $b_t$ is an *endogenous* component of the state vector. The system can be represented as

$$z_{t+1} = A_{22}z_t + C_2w_{t+1}$$

$$b_{t+1} = b_t + U_y\left[\left(I - \beta A_{22}\right)^{-1}\left(A_{22} - I\right)\right]z_t$$

$$y_t = U_yz_t$$

$$c_t = \left(1 - \beta\right)\left[U_y\left(I - \beta A_{22}\right)^{-1}z_t - b_t\right].$$

Another way to understand the solution is to show that *after* the optimal decision rule has been obtained, there is a point of view that allows us to regard the state as being $c_t$ together with $z_t$ and to regard $b_t$ as an outcome. Following Hall (1978), this is a sharp way to summarize the implication of the LQ permanent income theory. We now proceed to transform the state vector in this way.

To represent the solution for $b_t$, substitute (2.12.9) into (2.12.2) and after rearranging obtain

$$b_{t+1} = b_t + \left(\beta^{-1} - 1\right)\sum_{j=0}^{\infty}\beta^jE_ty_{t+j} - \beta^{-1}y_t. \tag{2.12.11}$$

Next, shift (2.12.9) forward one period and eliminate $b_{t+1}$ by using (2.12.2) to obtain

$$c_{t+1} = \left(1 - \beta\right)\sum_{j=0}^{\infty}E_{t+1}\beta^jy_{t+j+1} - \left(1 - \beta\right)\left[\beta^{-1}\left(c_t + b_t - y_t\right)\right].$$

If we add and subtract $\beta^{-1}(1 - \beta)\sum_{j=0}^{\infty}\beta^jE_ty_{t+j}$ from the right side of the preceding equation and rearrange, we obtain

$$c_{t+1} - c_t = \left(1 - \beta\right)\sum_{j=0}^{\infty}\beta^j\left(E_{t+1}y_{t+j+1} - E_ty_{t+j+1}\right). \tag{2.12.12}$$

The right side is the time $t+1$ innovation to the expected present value of the endowment process $y$. It is useful to express this innovation in terms of a moving average representation for income $y_t$. Suppose that the endowment process has the moving average representation[32]

$$y_{t+1} = d\left(L\right)w_{t+1} \tag{2.12.13}$$

where $w_{t+1}$ is an i.i.d. vector process with $Ew_{t+1} = 0$ and contemporaneous covariance matrix $Ew_{t+1}w_{t+1}' = I$, $d(L) = \sum_{j=0}^{\infty}d_jL^j$, where $L$ is the lag operator, and the household has an information set[33] $w^t = \begin{bmatrix} w_t, w_{t-1}, \ldots \end{bmatrix}$ at time $t$. Then notice that

$$y_{t+j} - E_ty_{t+j} = d_0w_{t+j} + d_1w_{t+j-1} + \cdots + d_{j-1}w_{t+1}.$$

It follows that

$$E_{t+1}y_{t+j} - E_ty_{t+j} = d_{j-1}w_{t+1}. \tag{2.12.14}$$

Using (2.12.14) in (2.12.12) gives

$$c_{t+1} - c_t = \left(1 - \beta\right)d\left(\beta\right)w_{t+1}. \tag{2.12.15}$$

The object $d(\beta)$ is the present value of the moving average coefficients in the representation for the endowment process $y_t$.

After all of this work, we can represent the optimal decision rule for $c_t, b_{t+1}$ in the form of the two equations (2.12.12) and (2.12.8), which we repeat here for convenience:

$$c_{t+1} = c_t + \left(1 - \beta\right)\sum_{j=0}^{\infty}\beta^j\left(E_{t+1}y_{t+j+1} - E_ty_{t+j+1}\right) \tag{2.12.16}$$

$$b_t = \sum_{j=0}^{\infty}\beta^jE_ty_{t+j} - \frac{1}{1-\beta}c_t. \tag{2.12.17}$$

Equation (2.12.17) asserts that the household's debt due at $t$ equals the expected present value of its endowment minus the expected present value of its consumption stream. A high debt thus indicates a large expected present value of 'surpluses' $y_t - c_t$.

Recalling the form of the endowment process (2.12.3), we can compute

$$E_t\sum_{j=0}^{\infty}\beta^jz_{t+j} = \left(I - \beta A_{22}\right)^{-1}z_t$$

$$E_{t+1}\sum_{j=0}^{\infty}\beta^jz_{t+j+1} = \left(I - \beta A_{22}\right)^{-1}z_{t+1}$$

$$E_t\sum_{j=0}^{\infty}\beta^jz_{t+j+1} = \left(I - \beta A_{22}\right)^{-1}A_{22}z_t.$$

Substituting these formulas into (2.12.16) and (2.12.17) and using (2.12.3a) gives the following representation for the consumer's optimum decision rule:[34]

$$c_{t+1} = c_t + \left(1 - \beta\right)U_y\left(I - \beta A_{22}\right)^{-1}C_2w_{t+1} \tag{2.12.18a}$$

$$b_t = U_y\left(I - \beta A_{22}\right)^{-1}z_t - \frac{1}{1-\beta}c_t \tag{2.12.18b}$$

$$y_t = U_yz_t \tag{2.12.18c}$$

$$z_{t+1} = A_{22}z_t + C_2w_{t+1} \tag{2.12.18d}$$

Representation (2.12.18) reveals several things about the optimal decision rule. (1) The *state* consists of the endogenous part $c_t$ and the exogenous part $z_t$. These contain all of the relevant information for forecasting future $c, y, b$. Notice that financial assets $b_t$ have disappeared as a component of the state because they are properly encoded in $c_t$. (2) According to (2.12.18), consumption is a random walk with innovation $(1 - \beta)d(\beta)w_{t+1}$ as implied also by (2.12.15). This outcome confirms that the Euler equation (2.12.6) is built into the solution. That consumption is a random walk of course implies that it does not possess an asymptotic stationary distribution, at least so long as $z_t$ exhibits perpetual random fluctuations, as it will generally under (2.12.3).[35] This feature is inherited partly from the assumption that $\beta R = 1$. (3) The impulse

> **[Note 32]**　Representation (2.12.3) implies that $d(L) = U_y(I - A_{22}L)^{-1}C_2$.

> **[Note 33]**　A moving average representation for a process $y_t$ is said to be *fundamental* if the linear space spanned by $y^t$ is equal to the linear space spanned by $w^t$. A time-invariant innovations representation, attained via the Kalman filter as in section 2.7, is by construction fundamental.

> **[Note 34]**　See appendix A of chapter 17 for a reinterpretation of precisely these outcomes in terms of a competitive equilibrium of a model with a complete set of markets in history- and date-contingent claims to consumption.

> **[Note 35]**　The failure of consumption to converge will occur again in chapter 17 when we drop quadratic utility and assume that consumption must be nonnegative.

response function of $c_t$ is a box: for all $j \ge 1$, the response of $c_{t+j}$ to an increase in the innovation $w_{t+1}$ is $(1 - \beta)d(\beta) = (1 - \beta)U_y(I - \beta A_{22})^{-1}C_2$. (4) Solution (2.12.18) reveals that the joint process $c_t, b_t$ possesses the property that Granger and Engle (1987) called *cointegration*. In particular, *both* $c_t$ and $b_t$ are non-stationary because they have unit roots (see representation (2.12.11) for $b_t$), but there is a linear combination of $c_t, b_t$ that *is* stationary provided that $z_t$ is stationary. From (2.12.17), the linear combination is $(1 - \beta)b_t + c_t$. Accordingly, Granger and Engle would call $\left[(1 - \beta)\ \ 1\right]$ a cointegrating vector that, when applied to the nonstationary vector process $\begin{bmatrix} b_t & c_t \end{bmatrix}'$, yields a process that is asymptotically stationary. Equation (2.12.8) can be arranged to take the form

$$\left(1 - \beta\right)b_t + c_t = \left(1 - \beta\right)E_t\sum_{j=0}^{\infty}\beta^jy_{t+j}, \tag{2.12.19}$$

which asserts that the 'cointegrating residual' on the left side equals the conditional expectation of the geometric sum of future incomes on the right.[36]

> **[Note 36]**　See Campbell and Shiller (1988) and Lettau and Ludvigson (2001, 2004) for interesting applications of related ideas.

#### 2.12.2. Debt dynamics

If we subtract equation (2.12.18b) evaluated at time $t$ from equation (2.12.18b) evaluated at time $t+1$ we obtain

$$b_{t+1} - b_t = U_y\left(I - \beta A_{22}\right)^{-1}\left(z_{t+1} - z_t\right) - \frac{1}{1-\beta}\left(c_{t+1} - c_t\right).$$

Substituting $z_{t+1} - z_t = (A_{22} - I)z_t + C_2w_{t+1}$ and equation (2.12.18a) into the above equation and rearranging gives

$$b_{t+1} - b_t = U_y\left(I - \beta A_{22}\right)^{-1}\left(A_{22} - I\right)z_t. \tag{2.12.20}$$

#### 2.12.3. Two classic examples

We illustrate formulas (2.12.18) with the following two examples. In both examples, the endowment follows the process $y_t = z_{1t} + z_{2t}$ where

$$\begin{bmatrix} z_{1t+1} \\ z_{2t+1} \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}\begin{bmatrix} z_{1t} \\ z_{2t} \end{bmatrix} + \begin{bmatrix} \sigma_1 & 0 \\ 0 & \sigma_2 \end{bmatrix}\begin{bmatrix} w_{1t+1} \\ w_{2t+1} \end{bmatrix}$$

where $w_{t+1}$ is an i.i.d. $2 \times 1$ process distributed as $\mathcal{N}(0, I)$. Here $z_{1t}$ is a permanent component of $y_t$ while $z_{2t}$ is a purely transitory component.

**Example 1.** Assume that the consumer observes the state $z_t$ at time $t$. This implies that the consumer can construct $w_{t+1}$ from observations of $z_{t+1}$ and $z_t$. Application of formulas (2.12.18) implies that

$$c_{t+1} - c_t = \sigma_1w_{1t+1} + \left(1 - \beta\right)\sigma_2w_{2t+1}. \tag{2.12.21}$$

Since $1 - \beta = \frac{r}{1+r}$ where $R = (1+r)$, formula (2.12.21) shows how an increment $\sigma_1w_{1t+1}$ to the permanent component of income $z_{1t+1}$ leads to a permanent one-for-one increase in consumption and no increase in savings $-b_{t+1}$; but how the purely transitory component of income $\sigma_2w_{2t+1}$ leads to a permanent increment in consumption by a fraction $(1 - \beta)$ of transitory income, while the remaining fraction $\beta$ is saved, leading to a permanent increment in $-b$. Application of formula (2.12.20) to this example shows that

$$b_{t+1} - b_t = -z_{2t} = -\sigma_2w_{2t}, \tag{2.12.22}$$

which confirms that none of $\sigma_1w_{1t}$ is saved, while all of $\sigma_2w_{2t}$ is saved.

**Example 2.** Assume that the consumer observes $y_t$, and its history up to $t$, but not $z_t$ at time $t$. Under this assumption, it is appropriate to use an *innovation representation* to form $A_{22}, C_2, U_y$ in formulas (2.12.18). In particular, using our results from section 2.10.1, the pertinent state space representation for $y_t$ is

$$\begin{bmatrix} y_{t+1} \\ a_{t+1} \end{bmatrix} = \begin{bmatrix} 1 & -(1 - K) \\ 0 & 0 \end{bmatrix}\begin{bmatrix} y_t \\ a_t \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \end{bmatrix}a_{t+1}$$

$$y_t = \begin{bmatrix} 1 & 0 \end{bmatrix}\begin{bmatrix} y_t \\ a_t \end{bmatrix}$$

where $K$ is the Kalman gain and $a_t = y_t - E[y_t|y^{t-1}]$. From subsection 2.10.1, we know that $K \in [0, 1]$ and that $K$ increases as $\frac{\sigma_1^2}{\sigma_2^2}$ increases, i.e., as the ratio

of the variance of the permanent shock to the variance of the transitory shock to income increases. Applying formulas (2.12.18) implies

$$c_{t+1} - c_t = \left[1 - \beta\left(1 - K\right)\right]a_{t+1} \tag{2.12.23}$$

where the endowment process can now be represented in terms of the univariate innovation to $y_t$ as

$$y_{t+1} - y_t = a_{t+1} - \left(1 - K\right)a_t. \tag{2.12.24}$$

Equation (2.12.24) indicates that the consumer regards a fraction $K$ of an innovation $a_{t+1}$ to $y_{t+1}$ as *permanent* and a fraction $1 - K$ as purely transitory. He permanently increases his consumption by the full amount of his estimate of the permanent part of $a_{t+1}$, but by only $(1 - \beta)$ times his estimate of the purely transitory part of $a_{t+1}$. Therefore, in total he permanently increments his consumption by a fraction $K + (1 - \beta)(1 - K) = 1 - \beta(1 - K)$ of $a_{t+1}$ and saves the remaining fraction $\beta(1 - K)$ of $a_{t+1}$. According to equation (2.12.24), the first difference of income is a first-order moving average, while (2.12.23) asserts that the first difference of consumption is i.i.d. Application of formula (2.12.20) to this example shows that

$$b_{t+1} - b_t = \left(K - 1\right)a_t, \tag{2.12.25}$$

which indicates how the fraction $K$ of the innovation to $y_t$ that is regarded as permanent influences the fraction of the innovation that is saved.

#### 2.12.4. Spreading consumption cross section

Starting from an arbitrary initial distribution for $c_0$ and say the asymptotic stationary distribution for $z_0$, if we were to apply formulas (2.4.11) and (2.4.12) to the state space system (2.12.18), the common unit root affecting $c_t, b_t$ would cause the time $t$ variance of $c_t$ to grow linearly with $t$. If we think of the initial distribution as describing the joint distribution of $c_0, b_0$ for a cross section of ex ante identical households 'born' at time 0, then these formulas would describe the evolution of the cross-section for $b_t, c_t$ as the population of households ages. The distribution would spread out.[37]

> **[Note 37]**　See Deaton and Paxton (1994) and Storesletten, Telmer, and Yaron (2004) for evidence that cross section distributions of consumption spread out with age.

#### 2.12.5. Invariant subspace approach

We can glean additional insights about the structure of the optimal decision rule by solving the decision problem in a mechanical but quite revealing way that easily generalizes to a host of problems, as we shall see later in chapter 5. We can represent the system consisting of the Euler equation (2.12.6), the budget constraint (2.12.2), and the description of the endowment process (2.12.3) as

$$\begin{bmatrix} \beta & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} b_{t+1} \\ z_{t+1} \\ c_{t+1} \end{bmatrix} = \begin{bmatrix} 1 & -U_y & 1 \\ 0 & A_{22} & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} b_t \\ z_t \\ c_t \end{bmatrix} + \begin{bmatrix} 0 \\ C_2 \\ C_1 \end{bmatrix}w_{t+1} \tag{2.12.26}$$

where $C_1$ is an undetermined coefficient. Premultiply both sides by the inverse of the matrix on the left and write

$$\begin{bmatrix} b_{t+1} \\ z_{t+1} \\ c_{t+1} \end{bmatrix} = \tilde{A}\begin{bmatrix} b_t \\ z_t \\ c_t \end{bmatrix} + \tilde{C}w_{t+1}. \tag{2.12.27}$$

We want to find solutions of (2.12.27) that satisfy the no-explosion condition (2.12.4). We can do this by using machinery to be introduced in chapter 5. The key idea is to discover what part of the vector $\begin{bmatrix} b_t & z_t & c_t \end{bmatrix}'$ is truly a *state* from the view of the decision maker, being inherited from the past, and what part is a *costate* or *jump* variable that can adjust at $t$. For our problem $b_t, z_t$ are truly components of the state, but $c_t$ is free to adjust. The theory determines $c_t$ at $t$ as a function of the true state variables $[b_t, z_t]$. A powerful approach to determining this function is the following so-called invariant subspace method of chapter 5. Obtain the eigenvector decomposition of $\tilde{A}$:

$$\tilde{A} = V\Lambda V^{-1}$$

where $\Lambda$ is a diagonal matrix consisting of the eigenvalues of $\tilde{A}$ and $V$ is a matrix of the associated eigenvectors. Let $V^{-1} \equiv \begin{bmatrix} V^{11} & V^{12} \\ V^{21} & V^{22} \end{bmatrix}$. Then applying formula (5.5.12) of chapter 5 implies that if (2.12.4) is to hold, the jump variable $c_t$ must satisfy

$$c_t = -\left(V^{22}\right)^{-1}V^{21}\begin{bmatrix} b_t \\ z_t \end{bmatrix}. \tag{2.12.28}$$

Formula (2.12.28) gives the unique value of $c_t$ that ensures that (2.12.4) is satisfied, or in other words, that the state remains in the “stabilizing subspace.”

Notice that the variables on the right side of (2.12.28) conform with those called for by (2.12.10): $-b_t$ is there as a measure of financial wealth, and $z_t$ is there because it includes all variables that are useful for forecasting the future endowments that appear in (2.12.10).

### 2.13. Concluding remarks

In addition to giving us tools for thinking about time series, the Markov chain and the stochastic linear difference equation have each introduced us to the notion of the state vector as a description of the present position of a system.[38] Subsequent chapters use both Markov chains and stochastic linear difference equations. In the next chapter we study decision problems in which the goal is optimally to manage the evolution of a state vector that can be partially controlled.

> **[Note 38]**　See Quah (1990) and Blundell and Preston (1998) for applications of some of the tools of this chapter and of chapter 5 to studying some puzzles associated with a permanent income model.

### A. Linear difference equations

#### 2.A.1. A first-order difference equation

This section describes the solution of a linear first-order scalar difference equation. First, let $|\lambda| < 1$, and let $\{u_t\}_{-\infty}^{\infty}$ be a bounded sequence of scalar real numbers. Let $L$ be the lag operator defined by $Lx_t \equiv x_{t-1}$ and let $L^{-1}$ be the forward shift operator defined by $L^{-1}x_t \equiv x_{t+1}$. Then

$$\left(1 - \lambda L\right)y_t = u_t, \forall t \tag{2.A.1}$$

has the solution

$$y_t = \left(1 - \lambda L\right)^{-1}u_t + k\lambda^t \tag{2.A.2}$$

for any real number $k$. You can verify this fact by applying $(1 - \lambda L)$ to both sides of equation (2.A.2) and noting that $(1 - \lambda L)\lambda^t = 0$. To pin down $k$ we need one condition imposed from outside (e.g., an initial or terminal condition) on the path of $y$.

Now let $|\lambda| > 1$. Rewrite equation (2.A.1) as

$$y_{t-1} = \lambda^{-1}y_t - \lambda^{-1}u_t, \forall t \tag{2.A.3}$$

or

$$\left(1 - \lambda^{-1}L^{-1}\right)y_t = -\lambda^{-1}u_{t+1}. \tag{2.A.4}$$

A solution is

$$y_t = -\lambda^{-1}\left(\frac{1}{1 - \lambda^{-1}L^{-1}}\right)u_{t+1} + k\lambda^t \tag{2.A.5}$$

for any $k$. To verify that this is a solution, check the consequences of operating on both sides of equation (2.A.5) by $(1 - \lambda L)$ and compare to (2.A.1).

Solution (2.A.2) exists for $|\lambda| < 1$ because the distributed lag in $u$ converges. Solution (2.A.5) exists when $|\lambda| > 1$ because the distributed lead in $u$ converges. When $|\lambda| > 1$, the distributed lag in $u$ in (2.A.2) may diverge, so that a solution of this form does not exist. The distributed lead in $u$ in (2.A.5) need not converge when $|\lambda| < 1$.

#### 2.A.2. A second-order difference equation

Now consider the second order difference equation

$$\left(1 - \lambda_1L\right)\left(1 - \lambda_2L\right)y_{t+1} = u_t \tag{2.A.6}$$

where $\{u_t\}$ is a bounded sequence, $y_0$ is an initial condition, $|\lambda_1| < 1$ and $|\lambda_2| > 1$. We seek a bounded sequence $\{y_t\}_0^{\infty}$ that satisfies (2.A.6). Using insights from the previous subsection, operate on both sides of (2.A.6) by the forward inverse of $(1 - \lambda_2L)$ to rewrite equation (2.A.6) as

$$\left(1 - \lambda_1L\right)y_{t+1} = -\frac{\lambda_2^{-1}}{1 - \lambda_2^{-1}L^{-1}}u_{t+1}$$

or

$$y_{t+1} = \lambda_1y_t - \lambda_2^{-1}\sum_{j=0}^{\infty}\lambda_2^{-j}u_{t+j+1}. \tag{2.A.7}$$
