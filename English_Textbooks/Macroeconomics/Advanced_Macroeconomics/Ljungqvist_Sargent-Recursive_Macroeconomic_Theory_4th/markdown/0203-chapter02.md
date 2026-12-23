---
title: "Chapter 2 Time Series (continued)"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "122-143"
printed_pages: "83-104"
transcribed: "2026-12-23"
---

#### 2.A.2. A second-order difference equation *(continued)*

Thus, we obtained equation (2.A.7) by “solving stable roots (in this case $\lambda_1$ backward, and unstable roots (in this case $\lambda_2$) forward”. Equation (2.A.7) has a form that we shall encounter often. $\lambda_1y_t$ is called the 'feedback part' and $-\frac{\lambda_2^{-1}}{1 - \lambda_2^{-1}L^{-1}}u_{t+1}$ is called the “feed-forward part” of the solution. We have already encountered solutions of this form. Thus, notice that equation (2.12.20) from subsection 2.12.2 is almost of this form, 'almost' because in equation (2.12.20), $\lambda_1 = 1$. In section 5.5 of chapter 5 we return to these ideas in a more general setting.

### Exercises

*Exercise 2.1*　Consider the Markov chain $(P, \pi_0) = \left(\begin{bmatrix} .9 & .1 \\ .3 & .7 \end{bmatrix}, \begin{bmatrix} .5 \\ .5 \end{bmatrix}\right)$, and a random variable $y_t = \overline{y}x_t$ where $\overline{y} = \begin{bmatrix} 1 \\ 5 \end{bmatrix}$. Compute the likelihood of the following three histories for $y_t$ for $t = 0, 1, \ldots, 4$:

**a.**　$1, 5, 1, 5, 1$.

**b.**　$1, 1, 1, 1, 1$.

**c.**　$5, 5, 5, 5, 5$.

*Exercise 2.2*　Consider a two-state Markov chain. Consider a random variable $y_t = \overline{y}x_t$ where $\overline{y} = \begin{bmatrix} 1 \\ 5 \end{bmatrix}$. It is known that $E(y_{t+1}|x_t) = \begin{bmatrix} 1.8 \\ 3.4 \end{bmatrix}$ and that $E(y_{t+1}^2|x_t) = \begin{bmatrix} 5.8 \\ 15.4 \end{bmatrix}$. Find a transition matrix consistent with these conditional expectations. Is this transition matrix unique (i.e., can you find another one that is consistent with these conditional expectations)?

*Exercise 2.3*　Consumption is governed by an $n$-state Markov chain $P, \pi_0$ where $P$ is a stochastic matrix and $\pi_0$ is an initial probability distribution. Consumption takes one of the values in the $n \times 1$ vector $\overline{c}$. A consumer ranks stochastic processes of consumption $t = 0, 1 \ldots$ according to

$$E\sum_{t=0}^{\infty}\beta^tu\left(c_t\right)$$

where $E$ is the mathematical expectation and $u(c) = \frac{c^{1-\gamma}}{1-\gamma}$ for some parameter $\gamma \ge 1$. Let $u_i = u(\overline{c}_i)$. Let $v_i = E[\sum_{t=0}^{\infty}\beta^tu(c_t)|x_0 = \overline{c}_i]$ and $V = Ev$, where $\beta \in (0, 1)$ is a discount factor.

**a.**　Let $u$ and $v$ be the $n \times 1$ vectors whose $i$th components are $u_i$ and $v_i$, respectively. Verify the following formulas for $v$ and $V$: $v = (I - \beta P)^{-1}u$, and $V = \sum_i \pi_{0,i}v_i$.

**b.**　Consider the following two Markov processes:

Process 1: $\pi_0 = \begin{bmatrix} .5 \\ .5 \end{bmatrix}$, $P = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$.

Process 2: $\pi_0 = \begin{bmatrix} .5 \\ .5 \end{bmatrix}$, $P = \begin{bmatrix} .5 & .5 \\ .5 & .5 \end{bmatrix}$.

For both Markov processes, $\overline{c} = \begin{bmatrix} 1 \\ 5 \end{bmatrix}$.

Assume that $\gamma = 2.5, \beta = .95$. Compute the unconditional discounted expected utility $V$ for each of these processes. Which of the two processes does the consumer prefer? Redo the calculations for $\gamma = 4$. Now which process does the consumer prefer?

**c.**　An econometrician observes a sample of 10 observations of consumption rates for our consumer. He knows that one of the two preceding Markov processes generates the data, but he does not know which one. He assigns equal “prior probability” to the two chains. Suppose that the 10 successive observations on consumption are as follows: $1, 1, 1, 1, 1, 1, 1, 1, 1, 1$. Compute the likelihood of this sample under process 1 and under process 2. Denote the likelihood function $\text{Prob}(\text{data}|\text{Model}_i), i = 1, 2$.

**d.**　Suppose that the econometrician uses Bayes' law to revise his initial probability estimates for the two models, where in this context Bayes' law states:

$$\text{Prob}\left(M_i\right)|\text{data} = \frac{\left(\text{Prob}\left(\text{data}\right)|M_i\right)\cdot\text{Prob}\left(M_i\right)}{\sum_j\text{Prob}\left(\text{data}\right)|M_j\cdot\text{Prob}\left(M_j\right)}$$

where $M_i$ denotes model $i$. The denominator of this expression is the unconditional probability of the data. After observing the data sample, what probabilities does the econometrician place on the two possible models?

**e.**　Repeat the calculation in part d, but now assume that the data sample is $1, 5, 5, 1, 5, 5, 1, 5, 1, 5$.

*Exercise 2.4*　Consider the univariate stochastic process

$$y_{t+1} = \alpha + \sum_{j=1}^{4}\rho_jy_{t+1-j} + cw_{t+1}$$

where $w_{t+1}$ is a scalar martingale difference sequence adapted to $J_t = \begin{bmatrix} w_t, \ldots, w_1, y_0, y_{-1}, y_{-2}, y_{-3} \end{bmatrix}$, $\alpha = \mu(1 - \sum_j \rho_j)$ and the $\rho_j$'s are such that the matrix

$$A = \begin{bmatrix} \rho_1 & \rho_2 & \rho_3 & \rho_4 & \alpha \\ 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{bmatrix}$$

has all of its eigenvalues in modulus bounded below unity.

**a.**　Show how to map this process into a first-order linear stochastic difference equation.

**b.**　For each of the following examples, if possible, assume that the initial conditions are such that $y_t$ is covariance stationary. For each case, state the appropriate initial conditions. Then compute the covariance stationary mean and variance of $y_t$ assuming the following parameter sets of parameter values:

*i.*　$\rho = \begin{bmatrix} 1.2 & -.3 & 0 & 0 \end{bmatrix}$, $\mu = 10, c = 1$.

*ii.*　$\rho = \begin{bmatrix} 1.2 & -.3 & 0 & 0 \end{bmatrix}$, $\mu = 10, c = 2$.

*iii.*　$\rho = \begin{bmatrix} .9 & 0 & 0 & 0 \end{bmatrix}$, $\mu = 5, c = 1$.

*iv.*　$\rho = \begin{bmatrix} .2 & 0 & 0 & .5 \end{bmatrix}$, $\mu = 5, c = 1$.

*v.*　$\rho = \begin{bmatrix} .8 & .3 & 0 & 0 \end{bmatrix}$, $\mu = 5, c = 1$.

*Hint 1:*　The Matlab command `X=doubleJ(A,C*C')` computes the solution of the matrix equation $AXA' + CC' = X$.[39]

*Hint 2:*　The mean vector is the eigenvector of $A$ associated with a unit eigenvalue, scaled so that the mean of unity in the state vector is unity.

**c.**　For each case in part b, compute the $h_j$'s in $E_ty_{t+s} = \gamma_0 + \sum_{j=0}^{3}h_jy_{t-j}$.

**d.**　For each case in part b, compute the $\tilde{h}_j$'s in $E_t\sum_{k=0}^{\infty}.95^ky_{t+k} = \sum_{j=0}^{3}\tilde{h}_jy_{t-j}$.

**e.**　For each case in part b, compute the autocovariance $E(y_t - \mu_y)(y_{t-k} - \mu_y)$ for the three values $k = 1, 5, 10$.

*Exercise 2.5*　A consumer's rate of consumption follows the stochastic process

$$\begin{aligned} c_{t+1} &= \alpha_c + \sum_{j=1}^{2}\rho_jc_{t-j+1} + \sum_{j=1}^{2}\delta_jz_{t-j+1} + \psi_1w_{1,t+1} \\ z_{t+1} &= \sum_{j=1}^{2}\gamma_jc_{t-j+1} + \sum_{j=1}^{2}\theta_jz_{t-j+1} + \psi_2w_{2,t+1} \end{aligned} \tag{1}$$

> **[Note 39]**　Matlab code for this book is at [www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip).

where $w_{t+1}$ is a $2 \times 1$ martingale difference sequence, adapted to $J_t = \begin{bmatrix} w_t & \ldots & w_1 & c_0 & c_{-1} & z_0 & z_{-1} \end{bmatrix}$, with contemporaneous covariance matrix $Ew_{t+1}w_{t+1}'|J_t = I$, and the coefficients $\rho_j, \delta_j, \gamma_j, \phi_j$ are such that the matrix

$$A = \begin{bmatrix} \rho_1 & \rho_2 & \delta_1 & \delta_2 & \alpha_c \\ 1 & 0 & 0 & 0 & 0 \\ \gamma_1 & \gamma_2 & \phi_1 & \phi_2 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{bmatrix}$$

has eigenvalues bounded strictly below unity in modulus.

The consumer evaluates consumption streams according to

$$V_0 = E_0\sum_{t=0}^{\infty}.95^tu\left(c_t\right), \tag{2}$$

where the one-period utility function is

$$u\left(c_t\right) = -.5\left(c_t - 60\right)^2. \tag{3}$$

**a.**　Find a formula for $V_0$ in terms of the parameters of the one-period utility function (3) and the stochastic process for consumption.

**b.**　Compute $V_0$ for the following two sets of parameter values:

*i.*　$\rho = \begin{bmatrix} .8 & -.3 \end{bmatrix}$, $\alpha_c = 1, \delta = \begin{bmatrix} .2 & 0 \end{bmatrix}$, $\gamma = \begin{bmatrix} 0 & 0 \end{bmatrix}$, $\phi = \begin{bmatrix} .7 & -.2 \end{bmatrix}$, $\psi_1 = \psi_2 = 1$.

*ii.*　Same as for part i except now $\psi_1 = 2, \psi_2 = 1$.

*Hint:*　Remember `doublej.m`.

*Exercise 2.6*　Consider the stochastic process $\{c_t, z_t\}$ defined by equations (1) in exercise 2.5. Assume the parameter values described in part b, item i. If possible, assume the initial conditions are such that $\{c_t, z_t\}$ is covariance stationary.

**a.**　Compute the initial mean and covariance matrix that make the process covariance stationary.

**b.**　For the initial conditions in part a, compute numerical values of the following population linear regression:

$$c_{t+2} = \alpha_0 + \alpha_1z_t + \alpha_2z_{t-4} + w_t$$

where $Ew_t\begin{bmatrix} 1 & z_t & z_{t-4} \end{bmatrix} = \begin{bmatrix} 0 & 0 & 0 \end{bmatrix}$.

*Exercise 2.7*　Get the Matlab programs bigshow3.m and freq.m from [www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip). Use bigshow3 to compute and display a simulation of length 80, an impulse response function, and a spectrum for each of the following scalar stochastic processes $y_t$. In each of the following, $w_t$ is a scalar martingale difference sequence adapted to its own history and the initial values of lagged $y$'s.

**a.**　$y_t = w_t$.

**b.**　$y_t = (1 + .5L)w_t$.

**c.**　$y_t = (1 + .5L + .4L^2)w_t$.

**d.**　$(1 - .999L)y_t = (1 - .4L)w_t$.

**e.**　$(1 - .8L)y_t = (1 + .5L + .4L^2)w_t$.

**f.**　$(1 + .8L)y_t = w_t$.

**g.**　$y_t = (1 - .6L)w_t$.

Study the output and look for patterns. When you are done, you will be well on your way to knowing how to read spectral densities.

*Exercise 2.8*　This exercise deals with Cagan's money demand under rational expectations. A version of Cagan's (1956) demand function for money is

$$m_t - p_t = -\alpha\left(p_{t+1} - p_t\right), \alpha > 0, \ t \ge 0, \tag{1}$$

where $m_t$ is the log of the nominal money supply and $p_t$ is the price level at $t$. Equation (1) states that the demand for real balances varies inversely with the expected rate of inflation, $(p_{t+1} - p_t)$. There is no uncertainty, so the expected inflation rate equals the actual one. The money supply obeys the difference equation

$$\left(1 - L\right)\left(1 - \rho L\right)m_t^s = 0 \tag{2}$$

subject to initial condition for $m_{-1}^s, m_{-2}^s$. In equilibrium,

$$m_t \equiv m_t^s \ \forall t \ge 0 \tag{3}$$

(i.e., the demand for money equals the supply). For now assume that

$$|\rho\alpha/\left(1 + \alpha\right)| < 1. \tag{4}$$

An *equilibrium* is a $\{p_t\}_{t=0}^{\infty}$ that satisfies equations (1), (2), and (3) for all $t$.

**a.**　Find an expression for an equilibrium $p_t$ of the form

$$p_t = \sum_{j=0}^{n}w_jm_{t-j} + f_t. \tag{5}$$

Please tell how to get formulas for the $w_j$ for all $j$ and the $f_t$ for all $t$.

**b.**　How many equilibria are there?

**c.**　Is there an equilibrium with $f_t = 0$ for all $t$?

**d.**　Briefly tell where, if anywhere, condition (4) plays a role in your answer to part a.

**e.**　For the parameter values $\alpha = 1, \rho = 1$, compute and display all the equilibria.

*Exercise 2.9*　The $n \times 1$ state vector of an economy is governed by the linear stochastic difference equation

$$x_{t+1} = Ax_t + C_tw_{t+1} \tag{1}$$

where $C_t$ is a possibly time-varying matrix (known at $t$) and $w_{t+1}$ is an $m \times 1$ martingale difference sequence adapted to its own history with $Ew_{t+1}w_{t+1}'|J_t = I$, where $J_t = \begin{bmatrix} w_t & \ldots & w_1 & x_0 \end{bmatrix}$. A scalar one-period payoff $p_{t+1}$ is given by

$$p_{t+1} = Px_{t+1} \tag{2}$$

The stochastic discount factor for this economy is a scalar $m_{t+1}$ that obeys

$$m_{t+1} = \frac{Mx_{t+1}}{Mx_t}. \tag{3}$$

Finally, the price at time $t$ of the one-period payoff is given by $q_t = f_t(x_t)$, where $f_t$ is some possibly time-varying function of the state. That $m_{t+1}$ is a stochastic discount factor means that

$$E\left(m_{t+1}p_{t+1}|J_t\right) = q_t. \tag{4}$$

**a.**　Compute $f_t(x_t)$, describing in detail how it depends on $A$ and $C_t$.

**b.**　Suppose that an econometrician has a time series data set $X_t = \begin{bmatrix} z_t & m_{t+1} & p_{t+1} & q_t \end{bmatrix}$, for $t = 1, \ldots, T$, where $z_t$ is a strict subset of the variables in the state $x_t$. Assume that investors in the economy see $x_t$ even though the econometrician sees only a subset $z_t$ of $x_t$. Briefly describe a way to use these data to test implication (4). (Possibly but perhaps not useful hint: recall the law of iterated expectations.)

*Exercise 2.10*　Let $P$ be a transition matrix for a Markov chain. Suppose that $P'$ has two distinct eigenvectors $\pi_1, \pi_2$ corresponding to unit eigenvalues of $P'$. Scale $\pi_1$ and $\pi_2$ so that they are vectors of probabilities (i.e., elements are nonnegative and sum to unity). Prove for any $\alpha \in [0, 1]$ that $\alpha\pi_1 + (1 - \alpha)\pi_2$ is an invariant distribution of $P$.

*Exercise 2.11*　Consider a Markov chain with transition matrix

$$P = \begin{bmatrix} 1 & 0 & 0 \\ .2 & .5 & .3 \\ 0 & 0 & 1 \end{bmatrix}$$

with initial distribution $\pi_0 = \begin{bmatrix} \pi_{1,0} & \pi_{2,0} & \pi_{3,0} \end{bmatrix}'$. Let $\pi_t = \begin{bmatrix} \pi_{1t} & \pi_{2t} & \pi_{3t} \end{bmatrix}'$ be the distribution over states at time $t$. Prove that for $t > 0$

$$\pi_{1t} = \pi_{1,0} + .2\left(\frac{1 - .5^t}{1 - .5}\right)\pi_{2,0}$$

$$\pi_{2t} = .5^t\pi_{2,0},$$

$$\pi_{3t} = \pi_{3,0} + .3\left(\frac{1 - .5^t}{1 - .5}\right)\pi_{2,0}.$$

*Exercise 2.12*　Let $P$ be a transition matrix for a Markov chain. For $t = 1, 2, \ldots$, prove that the $j$th column of $(P')^t$ is the distribution across states at $t$ when the initial distribution is $\pi_{j,0} = 1, \pi_{i,0} = 0 \forall i \ne j$.

*Exercise 2.13*　A household has preferences over consumption processes $\{c_t\}_{t=0}^{\infty}$ that are ordered by

$$-.5\sum_{t=0}^{\infty}\beta^t\left[\left(c_t - 30\right)^2 + .000001b_t^2\right] \tag{1}$$

where $\beta = .95$. The household chooses a consumption, borrowing plan to maximize (1) subject to the sequence of budget constraints

$$c_t + b_t = \beta b_{t+1} + y_t$$

for $t \ge 0$, where $b_0$ is an initial condition, $\beta^{-1}$ is the one-period gross risk-free interest rate, $b_t$ is the household's one-period debt that is due in period $t$, and $y_t$ is its labor income, which obeys the second-order autoregressive process

$$\left(1 - \rho_1L - \rho_2L^2\right)y_{t+1} = \left(1 - \rho_1 - \rho_2\right)5 + .05w_{t+1}$$

where $\rho_1 = 1.3, \rho_2 = -.4$.

**a.**　Define the *state* of the household at $t$ as $x_t = \begin{bmatrix} 1 & b_t & y_t & y_{t-1} \end{bmatrix}'$ and the *control* as $u_t = (c_t - 30)$. Then express the transition law facing the household in the form (2.4.22). Compute the eigenvalues of $A$. Compute the zeros of the characteristic polynomial $(1 - \rho_1z - \rho_2z^2)$ and compare them with the eigenvalues of $A$. (*Hint:* To compute the zeros in Matlab, set `a = [.4 −1.3 1]` and call `roots(a)`. The zeros of $(1 - \rho_1z - \rho_2z^2)$ equal the *reciprocals* of the eigenvalues of the associated $A$.)

**b.**　Write a Matlab program that uses the Howard improvement algorithm (2.4.30) to compute the household's optimal decision rule for $u_t = c_t - 30$. Tell how many iterations it takes for this to converge (also tell your convergence criterion).

**c.**　Use the household's optimal decision rule to compute the law of motion for $x_t$ under the optimal decision rule in the form

$$x_{t+1} = \left(A - BF^{*}\right)x_t + Cw_{t+1},$$

where $u_t = -F^{*}x_t$ is the optimal decision rule. Using Matlab, compute the impulse response function of $\begin{bmatrix} c_t & b_t \end{bmatrix}'$ to $w_{t+1}$. Compare these with the theoretical expressions (2.12.18).

*Exercise 2.14*　Consider a Markov chain with transition matrix

$$P = \begin{bmatrix} .5 & .5 & 0 & 0 \\ .1 & .9 & 0 & 0 \\ 0 & 0 & .9 & .1 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

with state space $X = \{e_i, i = 1, \ldots, 4\}$ where $e_i$ is the $i$th unit vector. A random variable $y_t$ is a function $y_t = \begin{bmatrix} 1 & 2 & 3 & 4 \end{bmatrix}x_t$ of the underlying state.

**a.**　Find all stationary distributions of the Markov chain.

**b.**　Can you find a stationary distribution for which the Markov chain ergodic?

**c.**　Compute all possible limiting values of the sample mean $\frac{1}{T}\sum_{t=0}^{T-1}y_t$ as $T \to \infty$.

*Exercise 2.15*　Suppose that a scalar is related to a scalar white noise $w_t$ with variance 1 by $y_t = h(L)w_t$ where $h(L) = \sum_{j=0}^{\infty}L^jh_j$ and $\sum_{j=0}^{\infty}h_j^2 < +\infty$. Then a special case of formula (2.11.2) coupled with the observer equation $y_t = Gx_t$ implies that the spectrum of $y$ is given by

$$S_y\left(\omega\right) = h\left(\exp\left(-i\omega\right)\right)h\left(\exp\left(i\omega\right)\right) = \left|h\left(\exp\left(-i\omega\right)\right)\right|^2$$

where $h(\exp(-i\omega)) = \sum_{j=0}^{\infty}h_j\exp(-i\omega j)$.

In a famous paper, Slutsky investigated the consequences of applying the following filter to white noise: $h(L) = (1 + L)^n(1 - L)^m$ (i.e., the convolution of $n$ two-period moving averages with $m$ difference operators). Compute and plot the spectrum of $y$ for $\omega \in [-\pi, \pi]$ for the following choices of $m, n$:

**a.**　$m = 10, n = 10$.

**b.**　$m = 10, n = 40$.

**c.**　$m = 40, n = 10$.

**d.**　$m = 120, n = 30$.

**e.**　Comment on these results.

*Hint:*　Notice that $h(\exp(-i\omega)) = (1 + \exp(-i\omega))^n(1 - \exp(-i\omega))^m$.

*Exercise 2.16*　Consider an $n$-state Markov chain with state space $X = \{e_i, i = 1, \ldots, n\}$ where $e_i$ is the $i$th unit vector. Consider the indicator variable $I_{it} = e_ix_t$ which equals 1 if $x_t = e_i$ and 0 otherwise. Suppose that the chain has a unique stationary distribution and that it is ergodic. Let $\pi$ be the stationary distribution.

**a.**　Verify that $EI_{it} = \pi_i$.

**b.**　Prove that

$$\frac{1}{T}\sum_{t=0}^{T-1}I_{it} = \pi_i$$

as $T \to \infty$ with probability one with respect to the stationary distribution $\pi$.

*Exercise 2.17*　**Lake model**

A worker can be in one of two states, state 1 (unemployed) or state 2 (employed). At the beginning of each period, a previously unemployed worker has probability $\lambda = \int_{\overline{w}}^{B}dF(w)$ of becoming employed. Here $w$ is his reservation wage and $F(w)$ is the c.d.f. of a wage offer distribution. We assume that $F(0) = 0, F(B) = 1$. At the beginning of each period an unemployed worker draws one and only one wage offer from $F$. Successive draws from $F$ are i.i.d. The worker's decision rule is to accept the job if $w \ge \overline{w}$, and otherwise to reject it and remain unemployed one more period. Assume that $\overline{w}$ is such that $\lambda \in (0, 1)$. At the beginning of each period, a previously employed worker is fired with probability $\delta \in (0, 1)$. Newly fired workers must remain unemployed for one period before drawing a new wage offer.

**a.**　Let the state space be $X = \{e_i, i = 1, 2\}$ where $e_i$ is the $i$th unit vector. Describe the Markov chain on $X$ that is induced by the description above. Compute all stationary distributions of the chain. Under what stationary distributions, if any, is the chain ergodic?

**b.**　Suppose that $\lambda = .05, \delta = .25$. Compute a stationary distribution. Compute the fraction of his life that an infinitely lived worker would spend unemployed.

**c.**　Drawing the initial state from the stationary distribution, compute the joint distribution $g_{ij} = \text{Prob}(x_t = e_i, x_{t-1} = e_j)$ for $i = 1, 2, j = 1, 2$.

**d.**　Define an indicator function by letting $I_{ij,t} = 1$ if $x_t = e_i, x_{t-1} = e_j$ at time $t$, and 0 otherwise. Compute

$$\lim_{T \to \infty}\frac{1}{T}\sum_{t=1}^{T}I_{ij,t}$$

for all four $i, j$ combinations.

**e.**　Building on your results in part d, construct method of moments estimators of $\lambda$ and $\delta$. Assuming that you know the wage offer distribution $F$, construct a method of moments estimator of the reservation wage $\overline{w}$.

**f.**　Compute maximum likelihood estimators of $\lambda$ and $\delta$.

**g.**　Compare the estimators you derived in parts e and f.

**h.**　*Extra credit.* Compute the asymptotic covariance matrix of the maximum likelihood estimators of $\lambda$ and $\delta$.

*Exercise 2.18*　**Random walk**

A Markov chain has state space $X = \{e_i, i = 1, \ldots, 4\}$ where $e_i$ is the unit vector and transition matrix

$$P = \begin{bmatrix} 1 & 0 & 0 & 0 \\ .5 & 0 & .5 & 0 \\ 0 & .5 & 0 & .5 \\ 0 & 0 & 0 & 1 \end{bmatrix}.$$

A random variable $y_t = \overline{y}x_t$ is defined by $\overline{y} = \begin{bmatrix} 1 & 2 & 3 & 4 \end{bmatrix}$.

**a.**　Find all stationary distributions of this Markov chain.

**b.**　Under what stationary distributions, if any, is this chain ergodic? Compute invariant functions of $P$.

**c.**　Compute $E[y_{t+1}|x_t]$ for $x_t = e_i, i = 1, \ldots, 4$.

**d.**　Compare your answer to part (c) with (2.2.12). Is $y_t = \overline{y}'x_t$ invariant? If not, what hypothesis of Theorem 2.2.4 is violated?

**e.**　The stochastic process $y_t = \overline{y}'x_t$ is evidently a bounded martingale. Verify that $y_t$ converges almost surely to a constant. To what constant(s) does it converge?

*Exercise 2.19*　**IQ**

An infinitely lived person's 'true intelligence' $\theta \sim \mathcal{N}(100, 100)$, i.e., mean 100, variance 100. For each date $t \ge 0$, the person takes a 'test' with the outcome being a univariate random variable $y_t = \theta + v_t$, where $v_t$ is an iid process with distribution $\mathcal{N}(0, 100)$. The person's initial IQ is $IQ_0 = 100$ and at date $t \ge 1$ before the date $t$ test is taken it is $IQ_t = E\theta|y^{t-1}$, where $y^{t-1}$ is the history of test scores from date 0 until date $t - 1$.

**a.**　Give a recursive formula for $IQ_t$ and for $E(IQ_t - \theta)^2$.

**b.**　Use Matlab to simulate 10 draws of $\theta$ and associated paths of $y_t, IQ_t$ for $t = 0, \ldots, 50$.

**c.**　Prove that $\lim_{t \to \infty}E(IQ_t - \theta)^2 = 0$.

*Exercise 2.20*　**Random walk**

A scalar process $x_t$ follows the process

$$x_{t+1} = x_t + w_{t+1}$$

where $w$ is an iid $\mathcal{N}(0, 1)$ scalar process and $x_0 \sim \mathcal{N}(\hat{x}_0, \Sigma_0)$. Each period, an observer receives two signals in the form of a $2 \times 1$ vector $y_t$ that obeys

$$y_t = \begin{bmatrix} 1 \\ 1 \end{bmatrix}x_t + v_t$$

where the $2 \times 1$ process $v_t$ is iid with distribution $v_t \sim \mathcal{N}(0, R)$ where $R = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$.

**a.**　Suppose that $\Sigma_0 = 1.36602540378444$. For $t \ge 0$, find formulas for $E[x_t|y^{t-1}]$, where $y^{t-1}$ is the history of $y_s$ for $s$ from 0 to $t - 1$.

**b.**　Verify numerically that the matrix $A - KG'$ in formula (2.9.3) is stable.

**c.**　Find an infinite-order vector autoregression for $y_t$.

*Exercise 2.21*　**Impulse response for VAR**

Find the impulse response function for the state space representation (2.9.1) associated with a vector autoregression.

*Exercise 2.22*　**Kalman filter with cross-products**

Consider the state space system

$$x_{t+1} = Ax_t + Cw_{t+1}$$

$$y_{t+1} = Gx_t + Dw_{t+1}$$

where $x_t$ is an $n \times 1$ state vector $w_{t+1}$ is an $m \times 1$ iid process with distribution $\mathcal{N}(0, I)$, $y_t$ is an $m \times 1$ vector of observed variables, and $x_0 \sim \mathcal{N}(\hat{x}_0, \Sigma_0)$. For $t \ge 1$, $\hat{x}_t = E[x_t|y^t]$ where $y^t = \begin{bmatrix} y_t, \ldots, y_1 \end{bmatrix}$ and $\Sigma_t = E(x_t - \hat{x}_t)(x_t - \hat{x}_t)'$.

**a.**　Show how to select $w_{t+1}, C$, and $D$ so that $Cw_{t+1}$ and $Dw_{t+1}$ are mutually uncorrelated processes. Also give an example in which $Cw_{t+1}$ and $Dw_{t+1}$ are correlated.

**b.**　Construct a recursive representation for $\hat{x}_t$ of the form:

$$\hat{x}_{t+1} = A\hat{x}_t + K_ta_{t+1}$$

$$y_{t+1} = G\hat{x}_t + a_{t+1}$$

where $a_{t+1} = y_{t+1} - E[y_{t+1}|y^t]$ for $t \ge 0$ and verify that

$$K_t = \left(CD' + A\Sigma_tG'\right)\left(DD' + G\Sigma_tG'\right)^{-1}$$

$$\Sigma_{t+1} = \left(A - K_tG\right)\Sigma_t\left(A - K_tG\right)' + \left(C - K_tD\right)\left(C - K_tD\right)'$$

and $Ea_{t+1}a_{t+1}' = G\Sigma_tG' + DD'$. *Hint*: apply the population regression formula.

*Exercise 2.23*　**A monopolist, learning, and ergodicity**

A monopolist produces a quantity $Q_t$ of a single good in every period $t \ge 0$ at zero cost. At the beginning of each period $t \ge 0$, before output price $p_t$ is observed, the monopolist sets quantity $Q_t$ to maximize

$$E_{t-1}p_tQ_t \tag{1}$$

where $p_t$ satisfies the linear inverse demand curve

$$p_t = a - bQ_t + \sigma_p\epsilon_t \tag{2}$$

where $b > 0$ is a constant known to the firm, $\epsilon_t$ is an i.i.d. scalar with distribution $\epsilon_t \sim \mathcal{N}(0, 1)$, and the constant in the inverse demand curve $a$ is a scalar random variable unknown to the firm and whose unconditional distribution is $a \sim \mathcal{N}(\mu_a, \sigma_a^2)$, where $\mu_a > 0$ is large relative to $\sigma_a > 0$. Assume that the random variable $a$ is independent of $\epsilon_t$ for all $t$. Before the firm chooses $Q_0$, it knows the unconditional distribution of $a$, but not the realized value of $a$. For each $t \ge 0$, the firm wants to estimate $a$ because it wants to make a good decision about output $Q_t$. At the end of each period $t$, when it must set $Q_{t+1}$, the firm observes $p_t$ and also of course knows the value of $Q_t$ that it had set. In (1), for $t \ge 1$, $E_{t-1}(\cdot)$ denotes the mathematical expectation conditional on

the history of signals $p_s, Q_s, s = 0, \ldots, t - 1$; for $t = 0$, $E_{t-1}(\cdot)$ denotes the expectation conditioned on no previous observations of $p_t, Q_t$.

**a.**　What is the optimal setting for $Q_0$? For each date $t \ge 0$, determine the firm's optimal setting for $Q_t$ as a function of the information $p^{t-1}, Q^{t-1}$ that the firm has when it sets $Q_t$.

**b.**　Under the firm's optimal policy, is the pair $(p_t, Q_t)$ Markov?

**c.**　'Finding the state is an art.' Find a recursive representation of the firm's optimal policy for setting $Q_t$ for $t \ge 0$. Interpret the state variables that you propose.

**d.**　Under the firm's optimal rule for setting $Q_t$, does the random variable $E_{t-1}p_t$ converge to a constant as $t \to +\infty$? If so, prove that it does and find the limiting value. If not, tell why it does not converge.

**e.**　Now suppose that instead of maximizing (1) each period, there is a single infinitely lived monopolist who once and for all before time 0 chooses a plan for an entire sequence $\{Q_t\}_{t=0}^{\infty}$, where the $Q_t$ component has to be a measurable function of $(p^{t-1}, q^{t-1})$, and where the monopolist's objective is to maximize

$$E_{-1}\sum_{t=0}^{\infty}\beta^tp_tQ_t \tag{3}$$

where $\beta \in (0, 1)$ and $E_{-1}$ denotes the mathematical expectation conditioned on the null history. Get as far as you can in deriving the monopolist's optimal sequence of decision rules.

*Exercise 2.24*　**Stationarity**

A pair of scalar stochastic processes $(z_t, y_t)$ evolves according to the state system for $t \ge 0$:

$$z_{t+1} = .9z_t + w_{t+1}$$

$$y_t = z_t + v_t$$

where $w_{t+1}$ and $v_t$ are mutually uncorrelated scalar Gaussian random variables with means of 0 and variances of 1. Furthermore, $Ew_{t+1}v_s = 0$ for all $t, s$ pairs. In addition, $z_0 \sim \mathcal{N}(\hat{z}_0, \Sigma_0)$.

**a.**　Is $\{z_t\}$ Markov? Explain.

**b.**　Is $\{y_t\}$ Markov? Explain.

**c.**　Define what it would mean for the scalar process $\{z_t\}$ to be *covariance stationary*.

**d.**　Find values of $(\hat{z}_0, \Sigma_0)$ that make the process for $\{z_t\}$ covariance stationary.

**e.**　Assume that $y_t$ is observable, but that $z_t$ is not. Define what it would mean for the scalar process $y_t$ to be *covariance stationary*.

**f.**　Describe in as much detail as you can how to represent the distribution of $y_t$ conditional on the infinite history $y^{t-1}$ in the form $y_t \sim \mathcal{N}(E[y_t|y^{t-1}], \Omega_t)$.

*Exercise 2.25*　**Consumption**

**a.**　Please use formulas (2.12.18) to verify formulas (2.12.21) and (2.12.23)-(2.12.24) of subsection 2.12.3.

**b.**　Please use formulas (2.10.3) to compute the decision rules in formulas (2.12.21) and (2.12.23) for the following parameter values: $\beta = .95, \sigma_1 = \sigma_2 = 1$.

**c.**　Please use formulas (2.10.3) to compute the decision rules in formulas (2.12.21) and (2.12.23) for the following parameter values: $\beta = .95, \sigma_1 = 2, \sigma_2 = 1$.

**d.**　Please use formula (2.12.20) to confirm formulas (2.12.22) and (2.12.25).

*Exercise 2.26*　**Math and verbal IQ's**

An infinitely lived person's 'true intelligence' $\theta$ has two components, math ability $\theta_1$ and verbal ability $\theta_2$, where $\theta \sim \mathcal{N}\left(\begin{bmatrix} 100 \\ 100 \end{bmatrix}, \begin{bmatrix} 100 & 0 \\ 0 & 100 \end{bmatrix}\right)$. For each date $t \ge 0$, the person takes a single 'test' with the outcome being a univariate random variable $y_t = G_t\theta + v_t$, where $v_t$ is an iid process with distribution $\mathcal{N}(0, 50)$ and $G_t = \begin{bmatrix} .9 & .1 \end{bmatrix}$ for $t = 0, 2, 4, \ldots$ and $G_t = \begin{bmatrix} .01 & .99 \end{bmatrix}$ for $t = 1, 3, 5, \ldots$. Here the person takes a math test at $t$ even and a verbal test at $t$ odd (but you have to know how to read English to survive the math test, and you have to know how to tell time in order to plan your time allocation well for the verbal test). The person's initial IQ vector is $IQ_0 = \begin{bmatrix} 100 \\ 100 \end{bmatrix}$ and at date $t \ge 1$ before the date $t$ test is taken it is $IQ_t = E\theta|y^{t-1}$, where $y^{t-1}$ is the history of test scores from date 0 until date $t - 1$.

**a.**　Give a recursive formula for $IQ_t$ and for $E(IQ_t - \theta)(IQ_t - \theta)'$.

**b.**　Use Matlab to simulate 10 draws of $\theta$ and associated paths of $y_t, IQ_t$ for $t = 0, \ldots, 50$.

**c.**　Show computationally or analytically that $\lim_{t \to +\infty}E(IQ_t - \theta)(IQ_t - \theta)' = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$.

*Exercise 2.27*　**Permanent income model again**

Each of two consumers named $i = 1, 2$ has preferences over consumption streams that are ordered by the utility functional

$$E_0\sum_{t=0}^{\infty}\beta^tu\left(c_t^i\right) \tag{1}$$

where $E_t$ is the mathematical expectation conditioned on the consumer's time $t$ information, $c_t^i$ is time $t$ consumption of consumer $i$ at time $t$, $u(c)$ is a strictly concave one-period utility function, and $\beta \in (0, 1)$ is a discount factor. The consumer maximizes (1) by choosing a consumption, borrowing plan $\{c_t^i, b_{t+1}^i\}_{t=0}^{\infty}$ subject to the sequence of budget constraints

$$c_t^i + b_t^i = R^{-1}b_{t+1}^i + y_t^i$$

where $y_t$ is an exogenous stationary endowment process, $R$ is a constant gross risk-free interest rate, $b_t^i$ is one-period risk-free debt maturing at $t$, and $b_0^i = 0$ is a given initial condition. Assume that $R^{-1} = \beta$. We impose the following condition on the consumption, borrowing plan of consumer $i$:

$$E_0\sum_{t=0}^{\infty}\beta^t\left(b_t^i\right)^2 < +\infty.$$

Assume the quadratic utility function $u(c_t) = -.5(c_t - \gamma)^2$, where $\gamma > 0$ is a bliss level of consumption. Negative consumption rates are allowed.

Let $s_t \in \{0, 1\}$ be an i.i.d. process with $\text{Prob}(s_t = 1) = \text{Prob}(s_1 = 0) = .5$. The endowment process of consumer 1 is $y_t^1 = 1 - .5s_t$ and the endowment process of person 2 is $y_t^2 = .5 + .5s_t$. Thus, the two consumers' endowment processes are perfectly negatively correlated i.i.d. processes with means of .75.

**a.**　Find optimal decision rules for consumption for both consumers. Prove that the consumers' optimal decisions imply the following laws of motion for $b_t^1, b_t^2$:

$$b_{t+1}^1\left(s_t = 0\right) = b_t^1 - .25$$

$$b_{t+1}^1\left(s_t = 1\right) = b_t^1 + .25$$

$$b_{t+1}^2\left(s_t = 0\right) = b_t^2 + .25$$

$$b_{t+1}^2\left(s_t = 1\right) = b_t^2 - .25$$

**b.**　Show that for each consumer, $c_t^i, b_t^i$ are co-integrated.

**c.**　Verify that $b_{t+1}^i$ is risk-free in the sense that conditional on information available at time $t$, it is independent of news arriving at time $t + 1$.

**d.**　Verify that with the initial conditions $b_0^1 = b_0^2 = 0$, the following two equalities obtain:

$$b_t^1 + b_t^2 = 0 \quad \forall t \ge 1$$

$$c_t^1 + c_t^2 = 1.5 \quad \forall t \ge 1$$

Use these conditions to interpret the decision rules that you have computed as describing a closed pure consumption loans economy in which consumers 1 and 2 borrow and lend with each other and in which the risk-free asset is a one-period IOU from one of the consumers to the other.

**e.**　Define the 'stochastic discount factor of consumer $i$' as $m_{t+1}^i = \frac{\beta u'(c_{t+1}^i)}{u'(c_t^i)}$. Show that the stochastic discount factors of consumer 1 and 2 are

$$m_{t+1}^1 = \begin{cases} \beta + .25\frac{\beta(1-\beta)}{(\bar{\gamma}-c_t^1)}, & \text{if } s_{t+1} = 0; \\ \beta - .25\frac{\beta(1-\beta)}{(\bar{\gamma}-c_t^1)}, & \text{if } s_{t+1} = 1; \end{cases}.$$

$$m_{t+1}^2 = \begin{cases} \beta - .25\frac{\beta(1-\beta)}{(\bar{\gamma}-c_t^2)}, & \text{if } s_{t+1} = 0; \\ \beta + .25\frac{\beta(1-\beta)}{(\bar{\gamma}-c_t^2)}, & \text{if } s_{t+1} = 1; \end{cases}.$$

Are the stochastic discount factors of the two consumers equal?

**f.**　Verify that $E_tm_{t+1}^1 = E_tm_{t+1}^2 = \beta$.

*Exercise 2.28*　**Invertibility**

A univariate stochastic process $y_t$ has a first-order moving average representation

$$y_t = \epsilon_t - 2\epsilon_{t-1} \tag{1}$$

where $\{\epsilon_t\}$ is an i.i.d. process distributed $\mathcal{N}(0, 1)$.

**a.**　Argue that $\epsilon_t$ cannot be expressed as linear combination of $y_{t-j}, j \ge 0$ where the sum of the squares of the weights is finite. This means that $\epsilon_t$ is not in the space spanned by square summable linear combinations of the infinite history $y^t$.

**b.**　Write equation (1) as a state space system, indicating the matrices $A, C, G$.

**c.**　Using the matlab program kfilter.m to compute an innovations representation for $\{y_t\}$. Verify that the innovations representation for $y_t$ can be represented as

$$y_t = a_t - .5a_{t-1} \tag{2}$$

where $a_t = y_t - E[y_t|y^{t-1}]$ is a serially uncorrelated process. Compute the variance of $a_t$. Is it larger or smaller than the variance of $\epsilon_t$?

**d.**　Find an autoregressive representation for $y_t$ of the form

$$y_t = \sum_{j=1}^{\infty}A_jy_{t-j} + a_t \tag{3}$$

where $Ea_ty_{t-j} = 0$ for $j \ge 1$. (*Hint*: either use formula (2) or else remember formula (2.9.3).)

**e.**　Is $y_t$ Markov? Is $\begin{bmatrix} y_t & y_{t-1} \end{bmatrix}'$ Markov? Is $\begin{bmatrix} y_t & y_{t-1} & \cdots & y_{t-10} \end{bmatrix}'$ Markov?

**f.**　*Extra credit.* Verify that $\epsilon_t$ *can* be expressed as a square summable linear combination of $y_{t+j}, j \ge 1$.

*Exercise 2.29*　**Pure prediction**

Consider the Bellman equation

$$\mu_t = Rx_t + A'\mu_{t+1}, \tag{1}$$

where $x_{t+1} = Ax_t$. Here $x_t$ is an $n \times 1$ vector, $A$ is an $n \times n$ stable matrix, and $R$ is an $n \times n$ positive definite matrix.

**a.**　Show that

$$\mu_t = R\sum_{j=0}^{\infty}A'^jx_{t+j} \tag{2}$$

is a solution of the forward-looking difference equation (1).

**a.**　Guess that $\mu_t = Px_t$, then verify that

$$P = R + A'PA. \tag{3}$$

**c.**　Please compare formula (3) for $P$ with formula (2.4.10) for the unconditional covariance matrix of a vector governed by an autoregression.

**d.**　Please compare formula (3) with the formula (2.4.25) for $P$ that is a key step in the Howard policy improvement algorithm.

**e.**　Can you invent a counterpart of the Howard policy improvement algorithm to compute a time-invariant version of the Kalman filter?

*Exercise 2.30*　**Phelps and Pollak (1968) meet Howard**

A sequence of decision makers at dates $t = 0, 1, \ldots$, chooses $\{x_{t+1}, u_t\}_{t=0}^{\infty}$ subject to

$$x_{t+1} = Ax_t + Bu_t, \quad t \ge 0$$

where $A$ is an $n \times n$ matrix, $B$ is an $n \times k$ matrix, $u_t$ is a $k \times 1$ vector of time $t$ “controls”, and $x_0$ is a given initial condition. Let $r(x_t, u_t) = -(x_t'Rx_t + u_t'Qu_t)$, where $R$ and $Q$ are positive definite matrices. A time $t$ decision maker chooses $u_t, x_{t+1}$. A time $t$ decision maker's preferences are ordered by

$$r\left(x_t, u_t\right) + \delta\sum_{j=1}^{\infty}\beta^jr\left(x_{t+j}, u_{t+j}\right), \tag{0}$$

where $\beta \in (0, 1)$ and $\delta \in (0, 1]$.

**a.**　Let $V(x)$ solve the following Bellman equation:

$$V\left(x\right) = r\left(x, -Fx\right) + \beta V\left(\left(A - BF\right)x\right). \tag{1}$$

Please interpret $V(x)$; i.e., please complete the sentence “$V(x)$ is the value of $\ldots$”.

**b.**　For a given matrix $F$, please guess a functional form for $V(x)$, then describe an algorithm for solving the functional equation (1) for $V(x)$. Please get as far as you can in computing $V(x)$.

**c.**　Consider the functional equation

$$U\left(x\right) = \max_u\left\{r\left(x, u\right) + \delta\beta V\left(Ax + Bu\right)\right\}, \tag{2}$$

where $V(x)$ satisfies the Bellman equation (1). Further, let $U(x)$ be attained by $u = -Gx$, so that

$$U\left(x\right) = r\left(x, -Gx\right) + \delta\beta V\left(\left(A - BG\right)x\right). \tag{2}$$

Please interpret $U(x)$ as a value function.

**d.**　Please define a Markov perfect equilibrium for the sequence of problems solved by the sequence of decision makers who choose $\{u_t\}_{t=0}^{\infty}$.

**e.**　Please describe how to compute a Markov perfect equilibrium in this setting.

**f.**　Please compare your algorithm for computing a Markov perfect equilibrium with the Howard policy improvement algorithm.

**g.**　Let $\vec{a}_0 = \{a_t\}_{t=0}^{\infty}$. Define $\vec{a}_1 = \{a_t\}_{t=1}^{\infty}$ as the continuation of the sequence $\vec{a}_0$. Is a continuation of a Markov perfect equilibrium a Markov perfect equilibrium?

**h.**　Suppose instead that there is a dictator who at time $0$ chooses $\{u_t\}_{t=0}^{\infty}$ to maximize the time $t = 0$ value of the criterion (0). Please write Bellman equations and tell how to solve them for an optimal plan for the time $0$ dictator.

**i.**　Given $x_1$, a time $1$ dictator chooses $\{u_t\}_{t=1}^{\infty}$ to maximize utility function (0) for time $t$. Is a continuation of the time $0$ dictator's plan the time $1$ dictator's plan?

**j.**　Can you restrict $\delta \in (0, 1]$ so that the time $0$ dictator's plan equals the outcome of the Markov perfect equilibrium that you described above?
