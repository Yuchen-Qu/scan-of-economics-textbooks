---
title: "Chapter 2 Time Series"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "68-95"
printed_pages: "29-56"
transcribed: "2026-12-23"
---

## Chapter 2 Time Series

### 2.1. Two workhorses

This chapter describes two tractable models of time series: finite state Markov chains and first-order stochastic linear difference equations. These models are organizing devices that put restrictions on a sequence of random vectors. They are useful because they describe a time series with parsimony. In later chapters, we shall make two uses each of Markov chains and stochastic linear difference equations: (1) to represent the exogenous information flows impinging on an agent or an economy, and (2) to represent an optimum or equilibrium outcome of agents' decision making. The Markov chain and the first-order stochastic linear difference both use a sharp notion of a state vector. A state vector summarizes the information about the current position of a system that is relevant for determining its future. The Markov chain and the stochastic linear difference equation will be useful tools for studying dynamic optimization problems.

### 2.2. Markov chains

A stochastic process is a sequence of random vectors. For us, the sequence will be ordered by a time index, taken to be the integers in this book. So we study discrete time models. We study a discrete-state stochastic process with the following property:

**MARKOV PROPERTY:** A stochastic process $\{x_t\}$ is said to have the *Markov property* if for all $k \ge 1$ and all $t$,

$$\text{Prob}\left(x_{t+1} \mid x_t, x_{t-1}, \ldots, x_{t-k}\right) = \text{Prob}\left(x_{t+1} \mid x_t\right).$$

We assume the Markov property and characterize the process by a *Markov chain*. A time-invariant Markov chain is defined by a triple of objects, namely, an $n$-dimensional state space consisting of vectors $e_i, i = 1, \ldots, n$, where $e_i$ is an $n \times 1$ unit vector whose $i$th entry is $1$ and all other entries are zero; an $n \times n$ *transition matrix* $P$, which records the probabilities of moving from one value of the state to another in one period; and an $(n \times 1)$ vector $\pi_0$ whose $i$th element is the probability of being in state $i$ at time 0: $\pi_{0i} = \text{Prob}(x_0 = e_i)$. The elements of matrix $P$ are

$$P_{ij} = \text{Prob}\left(x_{t+1} = e_j \mid x_t = e_i\right).$$

For these interpretations to be valid, the matrix $P$ and the vector $\pi_0$ must satisfy the following assumption:

**ASSUMPTION M:**
a. For $i = 1, \ldots, n$, the matrix $P$ satisfies

$$\sum_{j=1}^{n} P_{ij} = 1. \tag{2.2.1}$$

b. The vector $\pi_0$ satisfies

$$\sum_{i=1}^{n} \pi_{0i} = 1.$$

A matrix $P$ that satisfies property (2.2.1) is called a *stochastic matrix*. A stochastic matrix defines the probabilities of moving from one value of the state to another in one period. The probability of moving from one value of the state to another in *two* periods is determined by $P^2$ because

$$\begin{aligned}\text{Prob}(x_{t+2} = e_j \mid x_t = e_i) &= \sum_{h=1}^{n} \text{Prob}\left(x_{t+2} = e_j \mid x_{t+1} = e_h\right)\text{Prob}\left(x_{t+1} = e_h \mid x_t = e_i\right) \\ &= \sum_{h=1}^{n} P_{ih}P_{hj} = P_{ij}^{(2)},\end{aligned}$$

where $P_{ij}^{(2)}$ is the $i,j$ element of $P^2$. Let $P_{i,j}^{(k)}$ denote the $i,j$ element of $P^k$. By iterating on the preceding equation, we discover that

$$\text{Prob}\left(x_{t+k} = e_j \mid x_t = e_i\right) = P_{ij}^{(k)}.$$

The unconditional probability distributions of $x_t$ are determined by

$$\begin{aligned}\pi_1' &= \text{Prob}\left(x_1\right) = \pi_0' P \\ \pi_2' &= \text{Prob}\left(x_2\right) = \pi_0' P^2 \\ &\vdots \\ \pi_k' &= \text{Prob}\left(x_k\right) = \pi_0' P^k,\end{aligned}$$

where $\pi_t' = \text{Prob}(x_t)$ is the $(1 \times n)$ vector whose $i$th element is $\text{Prob}(x_t = e_i)$.

#### 2.2.1. Stationary distributions

Unconditional probability distributions evolve according to

$$\pi_{t+1}' = \pi_t' P. \tag{2.2.2}$$

An unconditional distribution is called *stationary* or *invariant* if it satisfies

$$\pi_{t+1} = \pi_t,$$

that is, if the unconditional distribution remains unaltered with the passage of time. From the law of motion (2.2.2) for unconditional distributions, a stationary distribution must satisfy

$$\pi' = \pi' P \tag{2.2.3}$$

or

$$\pi'(I - P) = 0.$$

Transposing both sides of this equation gives

$$(I - P')\pi = 0, \tag{2.2.4}$$

which determines $\pi$ as an eigenvector (normalized to satisfy $\sum_{i=1}^{n} \pi_i = 1$) associated with a unit eigenvalue of $P'$. We say that $P, \pi$ is a *stationary Markov chain* if the initial distribution $\pi$ is such that (2.2.3) holds.

The fact that $P$ is a stochastic matrix (i.e., it has nonnegative elements and satisfies $\sum_j P_{ij} = 1$ for all $i$) guarantees that $P$ has at least one unit eigenvalue, and that there is at least one eigenvector $\pi$ that satisfies equation (2.2.4). This stationary distribution may not be unique because $P$ can have a repeated unit eigenvalue.

**Example 1.** A Markov chain

$$P = \begin{bmatrix} 1 & 0 & 0 \\ .2 & .5 & .3 \\ 0 & 0 & 1 \end{bmatrix}$$

has two unit eigenvalues with associated stationary distributions $\pi' = [1 \quad 0 \quad 0]$ and $\pi' = [0 \quad 0 \quad 1]$. Here states 1 and 3 are both *absorbing* states. Furthermore, any initial distribution that puts zero probability on state 2 is a stationary distribution. See exercises 2.10 and 2.11.

**Example 2.** A Markov chain

$$P = \begin{bmatrix} .7 & .3 & 0 \\ 0 & .5 & .5 \\ 0 & .9 & .1 \end{bmatrix}$$

stationary distribution $\pi' = [0 \quad .6429 \quad .3571]$ associated with its single unit eigenvalue. Here states 2 and 3 form an *absorbing subset* of the state space.

#### 2.2.2. Asymptotic stationarity

We often ask the following question about a Markov process: for an arbitrary initial distribution $\pi_0$, do the unconditional distributions $\pi_t$ approach a stationary distribution

$$\lim_{t \to \infty} \pi_t = \pi_\infty,$$

where $\pi_\infty$ solves equation (2.2.4)? If the answer is yes, then does the limit distribution $\pi_\infty$ depend on the initial distribution $\pi_0$? If the limit $\pi_\infty$ is independent of the initial distribution $\pi_0$, we say that the process is *asymptotically stationary with a unique invariant distribution*. We call a solution $\pi_\infty$ a *stationary distribution* or an *invariant distribution* of $P$.

We state these concepts formally in the following definition:

**Definition 2.2.1.** Let $\pi_\infty$ be a unique vector that satisfies $(I - P')\pi_\infty = 0$. If for all initial distributions $\pi_0$ it is true that $P^{t'}\pi_0$ converges to the same
$\pi_\infty$, we say that the Markov chain is asymptotically stationary with a unique invariant distribution.

The following theorems describe conditions under which a Markov chain is asymptotically stationary.

**Theorem 2.2.1.**　Let $P$ be a stochastic matrix with $P_{ij} > 0\ \forall (i,j)$. Then $P$ has a unique stationary distribution, and the process is asymptotically stationary.

**Theorem 2.2.2.**　Let $P$ be a stochastic matrix for which $P_{ij}^n > 0\ \forall (i,j)$ for some value of $n \ge 1$. Then $P$ has a unique stationary distribution, and the process is asymptotically stationary.

The conditions of Theorem 2.2.1 (and Theorem 2.2.2) state that from any state there is a positive probability of moving to any other state in one (or $n$) steps. Please note that some of the examples below will violate the conditions of Theorem 2.2.2 for any $n$.

#### 2.2.3. Forecasting the state

The minimum mean squared error forecast of the state next period is the conditional mathematical expectation:

$$E\left[x_{t+1} \mid x_t = e_i\right] = \begin{bmatrix} P_{i1} \\ P_{i2} \\ \vdots \\ P_{in} \end{bmatrix} = P'e_i = P_{i\cdot}'. \tag{2.2.5}$$

where $P_{i\cdot}'$ denotes the transpose of the $i$th row of the matrix $P$. In section B.2 of this book's appendix B, we use this equation to motivate the following first-order stochastic difference equation for the state:

$$x_{t+1} = P'x_t + v_{t+1} \tag{2.2.6}$$

where $v_{t+1}$ is a random disturbance that evidently satisfies $E[v_{t+1}|x_t] = 0$.

Now let $\overline{y}$ be an $n \times 1$ vector of real numbers and define $y_t = \overline{y}'x_t$, so that $y_t = \overline{y}_i$ if $x_t = e_i$. Evidently, we can write

$$y_{t+1} = \overline{y}'P'x_t + \overline{y}'v_{t+1}. \tag{2.2.7}$$

The pair of equations (2.2.6), (2.2.7) becomes a simple example of a hidden Markov model when the observation $y_t$ is too coarse to reveal the state. See section B.2 of technical appendix B for a discussion of such models.

#### 2.2.4. Forecasting functions of the state

From the conditional and unconditional probability distributions that we have listed, it follows that the unconditional expectations of $y_t$ for $t \ge 0$ are determined by $Ey_t = (\pi_0'P^t)\overline{y}$. Conditional expectations are determined by

$$E\left(y_{t+1} \mid x_t = e_i\right) = \sum_j P_{ij}\overline{y}_j = (P\overline{y})_i \tag{2.2.8}$$

$$E\left(y_{t+2} \mid x_t = e_i\right) = \sum_k P_{ik}^{(2)}\overline{y}_k = (P^2\overline{y})_i \tag{2.2.9}$$

and so on, where $P_{ik}^{(2)}$ denotes the $(i,k)$ element of $P^2$ and $(\cdot)_i$ denotes the $i$th row of the matrix $(\cdot)$. An equivalent formula from (2.2.6), (2.2.7) is $E[y_{t+1}|x_t] = \overline{y}'P'x_t = x_t'P\overline{y}$, which equals $(P\overline{y})_i$ when $x_t = e_i$. Notice that

$$\begin{aligned}E\left[E\left(y_{t+2} \mid x_{t+1} = e_j\right) \mid x_t = e_i\right] &= \sum_j P_{ij}\sum_k P_{jk}\overline{y}_k \\ &= \sum_k \left(\sum_j P_{ij}P_{jk}\right)\overline{y}_k = \sum_k P_{ik}^{(2)}\overline{y}_k = E\left(y_{t+2} \mid x_t = e_i\right).\end{aligned}$$

Equation the first and last terms yields $E[E(y_{t+2}|x_{t+1})|x_t] = E[y_{t+2}|x_t]$. This is an example of the “law of iterated expectations.” The law of iterated expectations states that for any random variable $z$ and two information sets $J, I$ with $J \subset I$, $E[E(z|I)|J] = E(z|J)$. As another example of the law of iterated expectations, notice that

$$Ey_1 = \sum_j \pi_{1,j}\overline{y}_j = \pi_1'\overline{y} = (\pi_0'P)\overline{y} = \pi_0'(P\overline{y})$$

and that

$$E\left[E\left(y_1 \mid x_0 = e_i\right)\right] = \sum_i \pi_{0,i}\sum_j P_{ij}\overline{y}_j = \sum_j \left(\sum_i \pi_{0,i}P_{ij}\right)\overline{y}_j = \pi_1'\overline{y} = Ey_1.$$

#### 2.2.5. Forecasting functions

There are powerful formulas for forecasting functions of a Markov state. Again, let $\overline{y}$ be an $n \times 1$ vector and consider the random variable $y_t = \overline{y}'x_t$. Then

$$E\left[y_{t+k} \mid x_t = e_i\right] = \left(P^k\overline{y}\right)_i$$

where $(P^k\overline{y})_i$ denotes the $i$th row of $P^k\overline{y}$. Stacking all $n$ rows together, we express this as

$$E\left[y_{t+k} \mid x_t\right] = P^k\overline{y}. \tag{2.2.10}$$

We also have

$$\sum_{k=0}^{\infty} \beta^k E\left[y_{t+k} \mid x_t = \overline{e}_i\right] = \left[(I - \beta P)^{-1}\overline{y}\right]_i,$$

where $\beta \in (0,1)$ guarantees existence of $(I - \beta P)^{-1} = (I + \beta P + \beta^2P^2 + \cdots)$. The matrix $(I - \beta P)^{-1}$ is called a “resolvent operator.”

#### 2.2.6. Enough one-step-ahead forecasts determine $P$

One-step-ahead forecasts of a sufficiently rich set of random variables characterize a Markov chain. In particular, one-step-ahead conditional expectations of $n$ independent functions (i.e., $n$ linearly independent vectors $h_1, \ldots, h_n$) uniquely determine the transition matrix $P$. Thus, let $E[h_{k,t+1}|x_t = e_i] = (Ph_k)_i$. We can collect the conditional expectations of $h_k$ for all initial states $i$ in an $n \times 1$ vector $E[h_{k,t+1}|x_t] = Ph_k$. We can then collect conditional expectations for the $n$ independent vectors $h_1, \ldots, h_n$ as $Ph = J$ where $h = [h_1 \quad h_2 \quad \ldots \quad h_n]$ and $J$ is the $n \times n$ matrix consisting of all conditional expectations of all $n$ vectors $h_1, \ldots, h_n$. If we know $h$ and $J$, we can determine $P$ from $P = Jh^{-1}$.

#### 2.2.7. Invariant functions and ergodicity

Let $P, \pi$ be a stationary $n$-state Markov chain with the state space $X = [e_i, i = 1, \ldots, n]$. An $n \times 1$ vector $\overline{y}$ defines a random variable $y_t = \overline{y}'x_t$. Let $E[y_\infty|x_0]$ be the expectation of $y_s$ for $s$ very large, conditional on the initial state. The following is a useful precursor to a law of large numbers:

**Theorem 2.2.3.**　Let $\overline{y}$ define a random variable as a function of an underlying state $x$, where $x$ is governed by a stationary Markov chain $(P, \pi)$. Then

$$\frac{1}{T}\sum_{t=1}^{T} y_t \to E\left[y_\infty \mid x_0\right] \tag{2.2.11}$$

with probability 1.

To illustrate Theorem 2.2.3, consider the following example:

**Example:** Consider the Markov chain $P = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \pi_0 = \begin{bmatrix} p \\ (1-p) \end{bmatrix}$ for $p \in (0,1)$. Consider the random variable $y_t = \overline{y}'x_t$ where $\overline{y} = \begin{bmatrix} 10 \\ 0 \end{bmatrix}$. The chain has two possible sample paths, $y_t = 10, t \ge 0$, which occurs with probability $p$ and $y_t = 0, t \ge 0$, which occurs with probability $1 - p$. Thus, $\frac{1}{T}\sum_{t=1}^{T} y_t \to 10$ with probability $p$ and $\frac{1}{T}\sum_{t=1}^{T} y_t \to 0$ with probability $(1 - p)$.

The outcomes in this example indicate why we might want something more than (2.2.11). In particular, we would like to be free to replace $E[y_\infty|x_0]$ with the constant unconditional mean $E[y_t] = E[y_0]$ associated with the stationary distribution $\pi$. To get this outcome, we must strengthen what we assume about $P$ by using the following concepts.

Suppose that $(P, \pi)$ is a stationary Markov chain. Imagine repeatedly drawing $x_0$ from $\pi$ and then generating $x_t, t \ge 1$ by successively drawing from transition densities given by the matrix $P$. We use

**Definition 2.2.2.**　A random variable $y_t = \overline{y}'x_t$ is said to be *invariant* if $y_t = y_0, t \ge 0$, for all realizations of $x_t, t \ge 0$ that occur with positive probability under $(P, \pi)$.

Thus, a random variable $y_t$ is invariant (or “an invariant function of the state”) if it remains constant at $y_0$ while the underlying state $x_t$ moves through the state space $X$. Notice how the definition leaves open the possibility that $y_0$
itself might differ across sample paths indexed by different draws of the initial condition $x_0$ from the initial (and stationary) density $\pi$.

The stationary Markov chain $(P,\pi)$ induces a joint density $f(x_{t+1},x_t)$ over $(x_{t+1},x_t)$ that is independent of calendar time $t$; $P,\pi$ and the definition $y_t = \overline{y}'x_t$ also induce a joint density $f_y(y_{t+1},y_t)$ that is independent of calendar time. In what follows, we compute mathematical expectations with respect to the joint density $f_y(y_{t+1},y_t)$.

For a finite-state Markov chain, the following theorem gives a convenient way to characterize invariant functions of the state.

**Theorem 2.2.4.**　Let $(P,\pi)$ be a stationary Markov chain. If

$$E\left[y_{t+1} \mid x_t\right] = y_t \tag{2.2.12}$$

then the random variable $y_t = \overline{y}'x_t$ is invariant.

*Proof:* By using the law of iterated expectations, notice that

$$\begin{aligned}E\left(y_{t+1} - y_t\right)^2 &= E\left[E\left(y_{t+1}^2 - 2y_{t+1}y_t + y_t^2\right) \mid x_t\right] \\ &= E\left[Ey_{t+1}^2|x_t - 2E(y_{t+1}|x_t)y_t + Ey_t^2|x_t\right] \\ &= Ey_{t+1}^2 - 2Ey_t^2 + Ey_t^2 \\ &= 0,\end{aligned}$$

where the middle term on the right side of the second line uses that $E[y_t|x_t] = y_t$, the middle term on the right side of the third line uses hypothesis (2.2.12), and the third line uses the hypothesis that $\pi$ is a stationary distribution. In a finite Markov chain, if $E(y_{t+1} - y_t)^2 = 0$, then $y_{t+1} = y_t$ for all $y_{t+1}, y_t$ that occur with positive probability under the stationary distribution. $\blacksquare$

As we shall have reason to study in chapters 17 and 18, *any* (not necessarily stationary) stochastic process $y_t$ that satisfies (2.2.12) is said to be a *martingale*. Theorem 2.2.4 tells us that a martingale that is a function of a finite-state stationary Markov state $x_t$ must be constant over time. This result is a special case of the martingale convergence theorem that underlies some remarkable results about savings to be studied in chapter 17.[1]

> **[Note 1]**　Theorem 2.2.4 tells us that a stationary martingale process has so little freedom to move that it has to be constant forever, not just eventually, as asserted by the martingale convergence theorem.

Equation (2.2.12) can be expressed as $P\overline{y} = \overline{y}$ or

$$(P - I)\overline{y} = 0, \tag{2.2.13}$$

which states that an invariant function of the state is a (right) eigenvector of $P$ associated with a unit eigenvalue. Thus, associated with unit eigenvalues of $P$ are (1) left eigenvectors that are stationary distributions of the chain (recall equation (2.2.4)), and (2) right eigenvectors that are invariant functions of the chain (from equation (2.2.13)).

**Definition 2.2.3.**　Let $(P,\pi)$ be a stationary Markov chain. The chain is said to be *ergodic* if the only invariant functions $\overline{y}$ are constant with probability 1 under the stationary unconditional probability distribution $\pi$, i.e., $\overline{y}_i = \overline{y}_j$ for all $i,j$ with $\pi_i > 0, \pi_j > 0$.

**REMARK:** Let. $\tilde{\pi}^{(1)}, \tilde{\pi}^{(2)}, \ldots, \tilde{\pi}^{(m)}$ be $m$ distinct 'basis' stationary distributions for an $n$ state Markov chain with transition matrix $P$. Each $\tilde{\pi}^{(k)}$ is an $(n \times 1)$ left eigenvector of $P$ associated with a distinct unit eigenvalue. Each $\pi^{(j)}$ is scaled to be a probability vector (i.e., its components are nonnegative and sum to unity). The set $S$ of *all* stationary distributions is convex. An element $\pi_b \in S$ can be represented as

$$\pi_b = b_1\tilde{\pi}^{(1)} + b_2\tilde{\pi}^{(2)} + \cdots + b_m\tilde{\pi}^{(m)},$$

where $b_j \ge 0, \sum_j b_j = 1$ is a probability vector.

**REMARK:** A stationary density $\pi_b$ for which the pair $(P, \pi_b)$ is an ergodic Markov chain is an extreme point of the convex set $S$, meaning that it can be represented as $\pi_b = \tilde{\pi}^{(j)}$ for one of the 'basis' stationary densities.

A law of large numbers for Markov chains is:

**Theorem 2.2.5.**　Let $\overline{y}$ define a random variable on a stationary and ergodic Markov chain $(P, \pi)$. Then

$$\frac{1}{T}\sum_{t=1}^{T} y_t \to E\left[y_0\right] \tag{2.2.14}$$

with probability 1.

This theorem tells us that the time series average converges to the population mean of the stationary distribution.
Three examples illustrate these concepts.

**Example 1.** A chain with transition matrix $P = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ has a unique stationary distribution $\pi = [.5 \quad .5]'$ and the invariant functions are $[\alpha \quad \alpha]'$ for any scalar $\alpha$. Therefore, the process is ergodic and Theorem 2.2.5 applies.

**Example 2.** A chain with transition matrix $P = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$ has a continuum of stationary distributions $\gamma\begin{bmatrix} 1 \\ 0 \end{bmatrix} + (1-\gamma)\begin{bmatrix} 0 \\ 1 \end{bmatrix}$ for any $\gamma \in [0,1]$ and invariant functions $\begin{bmatrix} 0 \\ \alpha_1 \end{bmatrix}$ and $\begin{bmatrix} \alpha_2 \\ 0 \end{bmatrix}$ for any scalars $\alpha_1, \alpha_2$. Therefore, the process is not ergodic when $\gamma \in (0,1)$, for note that neither invariant function is constant across states that receive positive probability according to a stationary distribution associated with $\gamma \in (0,1)$. Therefore, the conclusion (2.2.14) of Theorem 2.2.5 does not hold for an initial stationary distribution associated with $\gamma \in (0,1)$, although the weaker result Theorem 2.2.3 does hold. When $\gamma \in (0,1)$, nature chooses state $i = 1$ or $i = 2$ with probabilities $\gamma, 1 - \gamma$, respectively, at time 0. Thereafter, the chain remains stuck in the realized time 0 state. Its failure ever to visit the unrealized state prevents the sample average from converging to the population mean of an arbitrary function $\overline{y}$ of the state. Notice that conclusion (2.2.14) of Theorem 2.2.5 does hold for the stationary distributions associated with $\gamma = 0$ and $\gamma = 1$.

**Example 3.** A chain with transition matrix $P = \begin{bmatrix} .8 & .2 & 0 \\ .1 & .9 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ has a continuum of stationary distributions $\gamma[\frac{1}{3} \quad \frac{2}{3} \quad 0]' + (1-\gamma)[0 \quad 0 \quad 1]'$ for $\gamma \in [0,1]$ and invariant functions $\alpha_1[1 \quad 1 \quad 0]'$ and $\alpha_2[0 \quad 0 \quad 1]'$ for any scalars $\alpha_1, \alpha_2$. The conclusion (2.2.14) of Theorem 2.2.5 does not hold for the stationary distributions associated with $\gamma \in (0,1)$, but Theorem 2.2.3 does hold. But again, conclusion (2.2.14) does hold for the stationary distributions associated with $\gamma = 0$ and $\gamma = 1$.

#### 2.2.8. Simulating a Markov chain

It is easy to simulate a Markov chain using a random number generator. The Matlab program `markov.m` does the job. We'll use this program in some later chapters.[2]

> **[Note 2]**　An index in the back of the book lists Matlab programs.

#### 2.2.9. The likelihood function

Let $P$ be an $n \times n$ stochastic matrix with states $1, 2, \ldots, n$. Let $\pi_0$ be an $n \times 1$ vector with nonnegative elements summing to 1, with $\pi_{0,i}$ being the probability that the state is $i$ at time 0. Let $i_t$ index the state at time $t$. The Markov property implies that the probability of drawing the path $(x_0, x_1, \ldots, x_{T-1}, x_T) = (\overline{e}_{i_0}, \overline{e}_{i_1}, \ldots, \overline{e}_{i_{T-1}}, \overline{e}_{i_T})$ is

$$\begin{aligned}L &\equiv \text{Prob}\left(\overline{x}_{i_T}, \overline{x}_{i_{T-1}}, \ldots, \overline{x}_{i_1}, \overline{x}_{i_0}\right) \\ &= P_{i_{T-1},i_T}P_{i_{T-2},i_{T-1}} \cdots P_{i_0,i_1}\pi_{0,i_0}.\end{aligned} \tag{2.2.15}$$

The probability $L$ is called the *likelihood*. It is a function of both the sample realization $x_0, \ldots, x_T$ and the parameters of the stochastic matrix $P$. For a sample $x_0, x_1, \ldots, x_T$, let $n_{ij}$ be the number of times that there occurs a one-period transition from state $i$ to state $j$. Then the likelihood function can be written

$$L = \pi_{0,i_0}\prod_i \prod_j P_{i,j}^{n_{ij}},$$

a *multinomial* distribution.

Formula (2.2.15) has two uses. A first, which we shall encounter often, is to describe the probability of alternative histories of a Markov chain. In chapter 8, we shall use this formula to study prices and allocations in competitive equilibria.

A second use is for estimating the parameters of a model whose solution is a Markov chain. Maximum likelihood estimation for free parameters $\theta$ of a Markov process works as follows. Let the transition matrix $P$ and the initial distribution $\pi_0$ be functions $P(\theta), \pi_0(\theta)$ of a vector of free parameters $\theta$. Given a sample $\{x_t\}_{t=0}^T$, regard the likelihood function as a function of the parameters $\theta$. As the estimator of $\theta$, choose the value that maximizes the likelihood function $L$.

### 2.3. Continuous-state Markov chain

In chapter 8, we shall use a somewhat different notation to express the same ideas. This alternative notation can accommodate either discrete- or continuous-state Markov chains. We shall let $S$ denote the state space with typical element $s \in S$. Let state transitions be described by the cumulative distribution function $\Pi(s'|s) = \text{Prob}(s_{t+1} \le s'|s_t = s)$ and let the initial state $s_0$ be described by the cumulative distribution function $\Pi_0(s) = \text{Prob}(s_0 \le s)$. The *transition density* is $\pi(s'|s) = \frac{d}{ds'}\Pi(s'|s)$ and the initial density is $\pi_0(s) = \frac{d}{ds}\Pi_0(s)$. For all $s \in S, \pi(s'|s) \ge 0$ and $\int_{s'} \pi(s'|s)ds' = 1$; also $\int_s \pi_0(s)ds = 1$.[3] Corresponding to (2.2.15), the density over history $s^t = [s_t, s_{t-1}, \ldots, s_0]$ is

$$\pi\left(s^t\right) = \pi\left(s_t|s_{t-1}\right) \cdots \pi\left(s_1|s_0\right)\pi_0\left(s_0\right). \tag{2.3.1}$$

For $t \ge 1$, the time $t$ unconditional distributions evolve according to

$$\pi_t(s_t) = \int_{s_{t-1}} \pi\left(s_t|s_{t-1}\right)\pi_{t-1}\left(s_{t-1}\right)ds_{t-1}.$$

A stationary or *invariant* distribution satisfies

$$\pi_\infty(s') = \int_s \pi\left(s'|s\right)\pi_\infty(s)ds,$$

which is the counterpart to (2.2.3).

**DEFINITION:** A Markov chain $(\pi(s'|s), \pi_0(s))$ is said to be *stationary* if $\pi_0$ satisfies

$$\pi_0(s') = \int_s \pi(s'|s)\pi_0(s)ds.$$

**DEFINITION:** Paralleling our discussion of finite-state Markov chains, we can say that the function $\phi(s)$ is *invariant* if

$$\int \phi(s')\pi(s'|s)ds' = \phi(s).$$

A stationary continuous-state Markov process is said to be *ergodic* if the only invariant functions $\phi(s')$ are constant with probability 1 under the stationary distribution $\pi_\infty$.

> **[Note 3]**　Thus, when $S$ is discrete, $\pi(s_j|s_i)$ corresponds to $P_{i,j}$ in our earlier notation.

A law of large numbers for Markov processes states:

**Theorem 2.3.1.**　Let $y(s)$ be a random variable, a measurable function of $s$, and let $(\pi(s'|s), \pi_0(s))$ be a stationary and ergodic continuous-state Markov process. Assume that $E|y| < +\infty$. Then

$$\frac{1}{T}\sum_{t=1}^{T} y_t \to Ey = \int y(s)\pi_0(s)ds$$

with probability 1 with respect to the distribution $\pi_0$.

### 2.4. Stochastic linear difference equations

The first-order linear vector stochastic difference equation is a useful example of a continuous-state Markov process. Here we use $x_t \in \Re^n$ rather than $s_t$ to denote the time $t$ state and specify that the initial distribution $\pi_0(x_0)$ is Gaussian with mean $\mu_0$ and covariance matrix $\Sigma_0$, and that the transition density $\pi(x'|x)$ is Gaussian with mean $Ax$ and covariance $CC'$.[4] This specification pins down the joint distribution of the stochastic process $\{x_t\}_{t=0}^\infty$ via formula (2.3.1). The joint distribution determines all moments of the process.

This specification can be represented in terms of the first-order stochastic linear difference equation

$$x_{t+1} = Ax_t + Cw_{t+1} \tag{2.4.1}$$

for $t = 0, 1, \ldots$, where $x_t$ is an $n \times 1$ state vector, $x_0$ is a random initial condition drawn from a probability distribution with mean $Ex_0 = \mu_0$ and covariance matrix $E(x_0 - \mu_0)(x_0 - \mu_0)' = \Sigma_0$, $A$ is an $n \times n$ matrix, $C$ is an $n \times m$ matrix, and $w_{t+1}$ is an $m \times 1$ vector satisfying the following:

**ASSUMPTION A1:** $w_{t+1}$ is an i.i.d. process satisfying $w_{t+1} \sim \mathcal{N}(0, I)$.

> **[Note 4]**　An $n \times 1$ vector $z$ that is multivariate normal has the density function $f(z) = (2\pi)^{-.5n}|\Sigma|^{-.5}\exp\left(-.5(z-\mu)'\Sigma^{-1}(z-\mu)\right)$, where $\mu = Ez$ and $\Sigma = E(z-\mu)(z-\mu)'$.

We can weaken the Gaussian assumption A1. To focus only on first and second moments of the $x$ process, it is sufficient to make the weaker assumption:

**ASSUMPTION A2:** $w_{t+1}$ is an $m \times 1$ random vector satisfying:

$$E_t w_{t+1} | J_t = 0 \tag{2.4.2a}$$
$$E w_{t+1} w_{t+1}' | J_t = I, \tag{2.4.2b}$$

where $J_t = [w_t, w_{t-1}, \ldots, w_1, x_0]$ is the information set at $t$, and $E[\cdot|J_t]$ denotes the conditional expectation. We impose no distributional assumptions beyond (2.4.2). A sequence $\{w_{t+1}\}$ satisfying equation (2.4.2a) is said to be a martingale difference sequence adapted to $J_t$.

An even weaker assumption is

**ASSUMPTION A3:** $w_{t+1}$ is a process satisfying

$$Ew_{t+1} = 0$$

for all $t$ and

$$Ew_t w_{t-j}' = \begin{cases} I, & \text{if } j = 0; \\ 0, & \text{if } j \ne 0. \end{cases}$$

A process satisfying assumption A3 is said to be a vector “white noise.”[5]

Assumption A1 or A2 implies assumption A3 but not vice versa. Assumption A1 implies assumption A2 but not vice versa. Assumption A3 is sufficient to justify the formulas that we report below for second moments. We shall often append an observation equation $y_t = Gx_t$ to equation (2.4.1) and deal with the augmented system

$$x_{t+1} = Ax_t + Cw_{t+1} \tag{2.4.3a}$$
$$y_t = Gx_t. \tag{2.4.3b}$$

Here $y_t$ is a vector of variables observed at $t$, which may include only some linear combinations of $x_t$. The system (2.4.3) is often called a linear *state-space system*.

> **[Note 5]**　Note that (2.4.2a) by itself allows the distribution of $w_{t+1}$ conditional on $J_t$ to be heteroskedastic.

**Example 1.** Scalar second-order autoregression: Assume that $z_t$ and $w_t$ are scalar processes and that

$$z_{t+1} = \alpha + \rho_1 z_t + \rho_2 z_{t-1} + w_{t+1}.$$

Represent this relationship as the system

$$\begin{bmatrix} z_{t+1} \\ z_t \\ 1 \end{bmatrix} = \begin{bmatrix} \rho_1 & \rho_2 & \alpha \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} z_t \\ z_{t-1} \\ 1 \end{bmatrix} + \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix}w_{t+1}$$

$$z_t = \begin{bmatrix} 1 & 0 & 0 \end{bmatrix}\begin{bmatrix} z_t \\ z_{t-1} \\ 1 \end{bmatrix}$$

which has form (2.4.3).

**Example 2.** First-order scalar mixed moving average and autoregression: Let

$$z_{t+1} = \rho z_t + w_{t+1} + \gamma w_t.$$

Express this relationship as

$$\begin{bmatrix} z_{t+1} \\ w_{t+1} \end{bmatrix} = \begin{bmatrix} \rho & \gamma \\ 0 & 0 \end{bmatrix}\begin{bmatrix} z_t \\ w_t \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \end{bmatrix}w_{t+1}$$

$$z_t = \begin{bmatrix} 1 & 0 \end{bmatrix}\begin{bmatrix} z_t \\ w_t \end{bmatrix}.$$

**Example 3.** Vector autoregression: Let $z_t$ be an $n \times 1$ vector of random variables. We define a vector autoregression by a stochastic difference equation

$$z_{t+1} = \sum_{j=1}^{4} A_j z_{t+1-j} + C_y w_{t+1}, \tag{2.4.4}$$

where $w_{t+1}$ is an $n \times 1$ martingale difference sequence satisfying equation (2.4.2) with $x_0' = [z_0 \quad z_{-1} \quad z_{-2} \quad z_{-3}]$ and $A_j$ is an $n \times n$ matrix for each $j$. We can map equation (2.4.4) into equation (2.4.1) as follows:

$$\begin{bmatrix} z_{t+1} \\ z_t \\ z_{t-1} \\ z_{t-2} \end{bmatrix} = \begin{bmatrix} A_1 & A_2 & A_3 & A_4 \\ I & 0 & 0 & 0 \\ 0 & I & 0 & 0 \\ 0 & 0 & I & 0 \end{bmatrix}\begin{bmatrix} z_t \\ z_{t-1} \\ z_{t-2} \\ z_{t-3} \end{bmatrix} + \begin{bmatrix} C_y \\ 0 \\ 0 \\ 0 \end{bmatrix}w_{t+1}. \tag{2.4.5}$$

Define $A$ as the state transition matrix in equation (2.4.5). Assume that $A$ has all of its eigenvalues bounded in modulus below unity. Then equation (2.4.1) can be initialized so that $z_t$ is *covariance stationary*, a term we define soon.

#### 2.4.1. First and second moments

We can use equation (2.4.1) to deduce the first and second moments of the sequence of random vectors $\{x_t\}_{t=0}^\infty$. A sequence of random vectors is called a *stochastic process*.

**Definition 2.4.1.**　A stochastic process $\{x_t\}$ is said to be *covariance stationary* if it satisfies the following two properties: (a) the mean is independent of time, $Ex_t = Ex_0$ for all $t$, and (b) the sequence of autocovariance matrices $E(x_{t+j} - Ex_{t+j})(x_t - Ex_t)'$ depends on the separation between dates $j = 0, \pm 1, \pm 2, \ldots$, but not on $t$.

We use

**Definition 2.4.2.**　A square real valued matrix $A$ is said to be *stable* if all of its eigenvalues modulus are strictly less than unity.

We shall often find it useful to assume that (2.4.3) takes the special form

$$\begin{bmatrix} x_{1,t+1} \\ x_{2,t+1} \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & \tilde{A} \end{bmatrix}\begin{bmatrix} x_{1,t} \\ x_{2t} \end{bmatrix} + \begin{bmatrix} 0 \\ \tilde{C} \end{bmatrix}w_{t+1} \tag{2.4.6}$$

where $\tilde{A}$ is a stable matrix. That $\tilde{A}$ is a stable matrix implies that the only solution of $(\tilde{A} - I)\mu_2 = 0$ is $\mu_2 = 0$ (i.e., 1 is *not* an eigenvalue of $\tilde{A}$). It follows that the matrix $A = \begin{bmatrix} 1 & 0 \\ 0 & \tilde{A} \end{bmatrix}$ on the right side of (2.4.6) has one eigenvector associated with a single unit eigenvalue: $(A - I)\begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} = 0$ implies $\mu_1$ is an arbitrary scalar and $\mu_2 = 0$. The first equation of (2.4.6) implies that $x_{1,t+1} = x_{1,0}$ for all $t \ge 0$. Picking the initial condition $x_{1,0}$ pins down a particular eigenvector $\begin{bmatrix} x_{1,0} \\ 0 \end{bmatrix}$ of $A$. As we shall see soon, this eigenvector is our candidate for the unconditional mean of $x$ that makes the process covariance stationary.

We will make an assumption that guarantees that there exists an initial condition $(\mu_0, \Sigma_0) = (Ex_0, E(x - Ex_0)(x - Ex_0)')$ that makes the $x_t$ process covariance stationary. Either of the following conditions works:

**CONDITION A1:** All of the eigenvalues of $A$ in (2.4.3) are strictly less than 1 in modulus.

**CONDITION A2:** The state-space representation takes the special form (2.4.6) and all of the eigenvalues of $\tilde{A}$ are strictly less than 1 in modulus.
To discover the first and second moments of the $x_t$ process, we regard the initial condition $x_0$ as being drawn from a distribution with mean $\mu_0 = Ex_0$ and covariance $\Sigma_0 = E(x - Ex_0)(x - Ex_0)'$. We shall deduce starting values for the mean and covariance that make the process covariance stationary, though our formulas are also useful for describing what happens when we start from other initial conditions that generate transient behavior that stops the process from being covariance stationary.

Taking mathematical expectations on both sides of equation (2.4.1) gives

$$\mu_{t+1} = A\mu_t \tag{2.4.7}$$

where $\mu_t = Ex_t$. We will assume that all of the eigenvalues of $A$ are strictly less than unity in modulus, except possibly for one that is affiliated with the constant terms in the various equations. Then $x_t$ possesses a stationary mean defined to satisfy $\mu_{t+1} = \mu_t$, which from equation (2.4.7) evidently satisfies

$$(I - A)\mu = 0, \tag{2.4.8}$$

which characterizes the mean $\mu$ as an eigenvector associated with the single unit eigenvalue of $A$. The condition that the remaining eigenvalues of $A$ are less than unity in modulus implies that starting from any $\mu_0$, $\mu_t \to \mu$.[6]

Notice that

$$x_{t+1} - \mu_{t+1} = A(x_t - \mu_t) + Cw_{t+1}. \tag{2.4.9}$$

From equation (2.4.9), we can compute that the law of motion of the covariance matrices $\Sigma_t \equiv E(x_t - \mu_t)(x_t - \mu_t)'$. Thus,

$$E\left(x_{t+1} - \mu_{t+1}\right)\left(x_{t+1} - \mu_{t+1}\right)' = AE\left(x_t - \mu_t\right)\left(x_t - \mu_t\right)'A' + CC'$$

or

$$\Sigma_{t+1} = A\Sigma_t A' + CC'.$$

> **[Note 6]**　To understand this, assume that the eigenvalues of $A$ are distinct, and use the representation $A = P\Lambda P^{-1}$ where $\Lambda$ is a diagonal matrix of the eigenvalues of $A$, arranged in descending order of magnitude, and $P$ is a matrix composed of the corresponding eigenvectors. Then equation (2.4.7) can be represented as $\mu_{t+1}^* = \Lambda\mu_t^*$, where $\mu_t^* \equiv P^{-1}\mu_t$, which implies that $\mu_t^* = \Lambda^t\mu_0^*$. When all eigenvalues but the first are less than unity, $\Lambda^t$ converges to a matrix of zeros except for the $(1,1)$ element, and $\mu_t^*$ converges to a vector of zeros except for the first element, which stays at $\mu_{0,1}^*$, its initial value, which we are free to set equal to 1, to capture the constant. Then $\mu_t = P\mu_t^*$ converges to $P_1\mu_{0,1}^* = P_1$, where $P_1$ is the eigenvector corresponding to the unit eigenvalue.

A fixed point of this matrix difference equation evidently satisfies

$$\Sigma_\infty = A\Sigma_\infty A' + CC'. \tag{2.4.10}$$

A fixed point $\Sigma_\infty$ is the covariance matrix $E(x_t - \mu)(x_t - \mu)'$ under a stationary distribution of $x$. Equation (2.4.10) is a *discrete Lyapunov equation* in the $n \times n$ matrix $\Sigma_\infty$. It can be solved with the Matlab program `doublej.m`.

By virtue of (2.4.1) and (2.4.7), note that for $j \ge 0$

$$(x_{t+j} - \mu_{t+j}) = A^j(x_t - \mu_t) + Cw_{t+j} + \cdots + A^{j-1}Cw_{t+1}.$$

Postmultiplying both sides by $(x_t - \mu_t)'$ and taking expectations shows that the autocovariance sequence satisfies

$$\Sigma_{t+j,t} \equiv E\left(x_{t+j} - \mu_{t+j}\right)\left(x_t - \mu_t\right)' = A^j\Sigma_t. \tag{2.4.11}$$

Note that $\Sigma_{t+j,t}$ depends on both $j$, the gap between dates, and $t$, the earlier date.

In the special case that $\Sigma_t = \Sigma_\infty$ that solves the discrete Lyapunov equation (2.4.10), $\Sigma_{t+j,t} = A_0^j\Sigma_\infty$ and so depends only on the gap $j$ between time periods. In this case, an autocovariance matrix sequence $\{\Sigma_{t+j,t}\}_{j=0}^\infty$ is often also called an *autocovariogram*.

Suppose that $y_t = Gx_t$. Then $\mu_{yt} = Ey_t = G\mu_t$ and

$$E\left(y_{t+j} - \mu_{yt+j}\right)\left(y_t - \mu_{yt}\right)' = G\Sigma_{t+j,t}G', \tag{2.4.12}$$

for $j = 0, 1, \ldots$. Equations (2.4.12) show that the autocovariogram for a stochastic process governed by a stochastic linear difference equation obeys the nonstochastic version of that difference equation.

#### 2.4.2. Summary of moment formulas

| Object | Formula |
| --- | --- |
| unconditional mean | $\mu_{t+1} = A\mu_t$ |
| unconditional covariance | $\Sigma_{t+1} = A\Sigma_t A' + CC'$ |
| $E[x_t \mid x_0]$ | $A^tx_0$ |
| $E(x_t - E_0x_t)(x_t - E_0x_t)'$ | $\sum_{h=0}^{t-1} A^hCC'(A^h)'$ |
| stationary mean | $(I - A)\mu = 0$ |
| stationary variance | $\Sigma_\infty = A\Sigma_\infty A' + CC'$ |
| stationary autocovariance | $\Sigma_{t+j,t} = A^j\Sigma_\infty$ |

The accompanying table summarizes some formulas for various conditional and unconditional first and second moments of the state $x_t$ governed by our linear stochastic state space system $A, C, G$. In section 2.5, we select some moments and use them to form population linear regressions.

#### 2.4.3. Impulse response function

Suppose that the eigenvalues of $A$ not associated with the constant are bounded above in modulus by unity. Using the lag operator $L$ defined by $Lx_{t+1} \equiv x_t$, express equation (2.4.1) as

$$(I - AL)x_{t+1} = Cw_{t+1}. \tag{2.4.13}$$

Iterate equation (2.4.1) forward from $t = 0$ to get

$$x_t = A^tx_0 + \sum_{j=0}^{t-1} A^jCw_{t-j} \tag{2.4.14}$$

Evidently,

$$y_t = GA^tx_0 + G\sum_{j=0}^{t-1} A^jCw_{t-j} \tag{2.4.15}$$

and $Ey_t|x_0 = GA^tx_0$. Equations (2.4.14) and (2.4.15) are examples of a moving average representation. Viewed as a function of lag $j$, $h_j = A^jC$ or $\tilde{h}_j = GA^jC$ is called the *impulse response function*. The moving average representation and the associated impulse response function show how $x_{t+j}$ or $y_{t+j}$ is affected by
lagged values of the shocks, the $w_{t+1}$'s. Thus, the contribution of a shock $w_{t-j}$ to $x_t$ is $A^jC$.[7]

Equation (2.4.15) implies that the $t$-step ahead conditional covariance matrices are given by

$$E\left(y_t - Ey_t|x_0\right)\left(y_t - Ey_t|x_0\right)' = G\left[\sum_{h=0}^{t-1} A^hCC'A^{h'}\right]G'. \tag{2.4.16}$$

> **[Note 7]**　The Matlab programs `dimpulse.m` and `impulse.m` compute impulse response functions.

#### 2.4.4. Prediction and discounting

From equation (2.4.1) we can compute the useful prediction formulas

$$E_t x_{t+j} = A^jx_t \tag{2.4.17}$$

for $j \ge 1$, where $E_t(\cdot)$ denotes the mathematical expectation conditioned on $x^t = (x_t, x_{t-1}, \ldots, x_0)$. Let $y_t = Gx_t$, and suppose that we want to compute $E_t \sum_{j=0}^{\infty} \beta^j y_{t+j}$. Evidently,

$$E_t \sum_{j=0}^{\infty} \beta^j y_{t+j} = G\left(I - \beta A\right)^{-1}x_t, \tag{2.4.18}$$

provided that the eigenvalues of $\beta A$ are less than unity in modulus. Equation (2.4.18) tells us how to compute an expected discounted sum, where the discount factor $\beta$ is constant.

#### 2.4.5. Geometric sums of quadratic forms

In some applications, we want to calculate

$$\alpha_t = E_t \sum_{j=0}^{\infty} \beta^j x_{t+j}'Yx_{t+j}$$

where $x_t$ obeys the stochastic difference equation (2.4.1) and $Y$ is an $n \times n$ matrix. To get a formula for $\alpha_t$, we use a guess-and-verify method. We guess that $\alpha_t$ can be written in the form

$$\alpha_t = x_t'\nu x_t + \sigma, \tag{2.4.19}$$

where $\nu$ is an $(n \times n)$ matrix and $\sigma$ is a scalar. The definition of $\alpha_t$ and the guess (2.4.19) imply[8]

$$\begin{aligned}\alpha_t &= x_t'Yx_t + \beta E_t\left(x_{t+1}'\nu x_{t+1} + \sigma\right) \\ &= x_t'Yx_t + \beta E_t\left[\left(Ax_t + Cw_{t+1}\right)'\nu\left(Ax_t + Cw_{t+1}\right) + \sigma\right] \\ &= x_t'\left(Y + \beta A'\nu A\right)x_t + \beta\ \text{trace}\left(\nu CC'\right) + \beta\sigma.\end{aligned}$$

It follows that $\nu$ and $\sigma$ satisfy

$$\begin{aligned}\nu &= Y + \beta A'\nu A \\ \sigma &= \beta\sigma + \beta\ \text{trace}\ \nu CC'.\end{aligned} \tag{2.4.20}$$

The first equation of (2.4.20) is a *discrete Lyapunov equation* in the square matrix $\nu$ and can be solved by using one of several algorithms.[9] After $\nu$ has been computed, the second equation can be solved for the scalar $\sigma$.

We mention two important applications of formulas (2.4.19) and (2.4.20).

> **[Note 8]**　Here we use the fact that for two conformable matrices $A, B$, $\text{trace}AB = \text{trace}BA$ to deduce $E(w_{t+1}'C'\nu Cw_{t+1}) = E\text{trace}(\nu Cw_{t+1}w_{t+1}'C') = \text{trace}(\nu CEw_{t+1}w_{t+1}'C') = \text{trace}(\nu CC')$.

> **[Note 9]**　The Matlab control toolkit has a program called `dlyap.m` that works when all of the eigenvalues of $A$ are strictly less than unity; the program called `doublej.m` works even when there is a unit eigenvalue associated with the constant.

#### 2.4.5.1. Asset pricing

Let $y_t$ be governed by the state-space system (2.4.3). In addition, assume that there is a scalar random process $z_t$ given by

$$z_t = Hx_t.$$

Regard the process $y_t$ as a payout or dividend from an asset, and regard $\beta^jz_t$ as a stochastic discount factor. The price of a perpetual claim on the stream of payouts is

$$\alpha_t = E_t\sum_{j=0}^{\infty}\left(\beta^jz_{t+j}\right)y_{t+j}. \tag{2.4.21}$$

To compute $\alpha_t$, we simply set $Y = H'G$ in (2.4.19) and (2.4.20). In this application, the term $\sigma$ functions as a risk premium; it is zero when $C = 0$.

#### 2.4.5.2. Evaluation of dynamic criterion

Let a state $x_t$ be governed by

$$x_{t+1} = Ax_t + Bu_t + Cw_{t+1} \tag{2.4.22}$$

where $u_t$ is a control vector that is set by a decision maker according to a fixed rule

$$u_t = -F_0x_t. \tag{2.4.23}$$

Substituting (2.4.23) into (2.4.22) gives

$$x_{t+1} = A_ox_t + Cw_{t+1}$$

where $A_o = A - BF_0$. We want to compute the *value function*

$$v(x_0) = -E_0\sum_{t=0}^{\infty}\beta^t\left[x_t'Rx_t + u_t'Qu_t\right]$$

for fixed positive definite matrices $R$ and $Q$, fixed decision rule $F_0$ in (2.4.23) and arbitrary initial condition $x_0$. Formulas (2.4.19) and (2.4.20) apply with $Y = R + F_0'QF_0$ and $A$ being replaced by $A_o = A - BF_0$. Express the solution as

$$v(x_0) = -x_0'P_0x_0 - \sigma \tag{2.4.24}$$

where by applying formulas (2.4.19) and (2.4.20), $P_0$ satisfies the following formula:

$$P_0 = R + F_0'QF_0 + \beta\left(A - BF_0\right)'P_0\left(A - BF_0\right), \tag{2.4.25}$$

which can be recognized to be a discrete Lyapunov equation of the form of the first equation (2.4.20). Given $F_0$, formula (2.4.25) determines the matrix $P_0$ in the value function that describes the expected discounted value of the sum of payoffs from sticking forever with this decision rule.

Now consider the following one-period problem. Suppose that we must use decision rule $F_0$ from time 1 onward, so that the value at time 1 on starting from state $x_1$ is

$$v(x_1) = -x_1'P_0x_1 - \sigma. \tag{2.4.26}$$

Taking $u_t = -F_0x_t$ as given for $t \ge 1$, what is the best choice of $u_0$? This leads to the optimum problem:

$$\max_{u_0} -\left\{x_0'Rx_0 + u_0'Qu_0 + \beta E\left(Ax_0 + Bu_0 + Cw_1\right)'P_0\left(Ax_0 + Bu_0 + Cw_1\right) + \beta\sigma\right\}. \tag{2.4.27}$$

The first-order conditions for this problem can be rearranged to attain

$$u_0 = -F_1x_0 \tag{2.4.28}$$

where

$$F_1 = \beta\left(Q + \beta B'P_0B\right)^{-1}B'P_0A. \tag{2.4.29}$$

Given $P_0$, formula (2.4.29) gives the best decision rule $u_0 = -F_1x_0$ if at $t = 0$ you are permitted only a one-period deviation from the rule $u_t = -F_0x_t$ that has to be used for $t \ge 1$. If $F_1 \ne F_0$, we say that the decision maker would accept the opportunity to deviate from $F_0$ for one period.

It is tempting to iterate on (2.4.29) and (2.4.25) as follows to seek a decision rule from which a decision maker would not want to deviate for one period: (1) given an $F_0$, find $P_0$; (2) reset $F$ equal to the $F_1$ found in step 1, then to substitute it for $F_0$ in (2.4.25) to compute a new $P$, call it $P_1$; (3) return to step 1 and iterate to convergence. This leads to the two equations

$$\begin{aligned}P_j &= R + F_j'QF_j + \beta\left(A - BF_j\right)'P_j\left(A - BF_j\right) \\ F_{j+1} &= \beta\left(Q + \beta B'P_jB\right)^{-1}B'P_jA\end{aligned} \tag{2.4.30}$$

which are to be initialized from an arbitrary $F_0$ that ensures that $\sqrt{\beta}(A - BF_0)$ is a stable matrix. After this process has converged, one cannot find a value-increasing one-period deviation from the limiting decision rule $u_t = -F_\infty x_t$.[10]

As we shall see in chapter 4, this is an excellent algorithm for solving a dynamic programming problem. It is an example of the Howard policy improvement algorithm. In chapter 5, we describe an alternative algorithm that iterates on the following equations

$$\begin{aligned}P_{j+1} &= R + F_j'QF_j + \beta\left(A - BF_j\right)'P_j\left(A - BF_j\right) \\ F_j &= \beta\left(Q + \beta B'P_jB\right)^{-1}B'P_jA,\end{aligned} \tag{2.4.31}$$

that is to be initialized from an arbitrary positive semi-definite matrix $P_0$.[11]

> **[Note 10]**　It turns out that if you don't want to deviate for one period, then you would never want to deviate, so that the limiting rule is optimal.

> **[Note 11]**　$P_0 = 0$ is a popular choice.

### 2.5. Population regression

This section explains the notion of a population regression equation. Suppose that we have a state-space system (2.4.3) with initial conditions that make it covariance stationary. We can use the preceding formulas to compute the second moments of any pair of random variables. These moments let us compute a linear regression. Thus, let $X$ be a $p \times 1$ vector of random variables somehow selected from the stochastic process $\{y_t\}$ governed by the system (2.4.3). For example, let $p = 2m$, where $y_t$ is an $m \times 1$ vector, and take $X = \begin{bmatrix}y_t \\ y_{t-1}\end{bmatrix}$ for any $t \ge 1$.

Let $Y$ be any scalar random variable selected from the $m \times 1$ stochastic process $\{y_t\}$. For example, take $Y = y_{t+1,1}$ for the same $t$ used to define $X$, where $y_{t+1,1}$ is the first component of $y_{t+1}$.

We consider the following least-squares approximation problem: find a $1 \times p$ vector of real numbers $\beta$ that attain

$$\min_\beta E\left(Y - \beta X\right)^2. \tag{2.5.1}$$

Here $\beta X$ is being used to estimate $Y$, and we want the value of $\beta$ that minimizes the expected squared error. The first-order necessary condition for minimizing
$E(Y - \beta X)^2$ with respect to $\beta$ is

$$E\left(Y - \beta X\right)X' = 0, \tag{2.5.2}$$

which can be rearranged as[12]

$$\beta = \left(EYX'\right)\left[E\left(XX'\right)\right]^{-1}. \tag{2.5.3}$$

By using the formulas (2.4.8), (2.4.10), (2.4.11), and (2.4.12), we can compute $EXX'$ and $EYX'$ for whatever selection of $X$ and $Y$ we choose. The condition (2.5.2) is called the least-squares normal equation. It states that the projection error $Y - \beta X$ is orthogonal to $X$. Therefore, we can represent $Y$ as

$$Y = \beta X + \epsilon \tag{2.5.4}$$

where $E\epsilon X' = 0$. Equation (2.5.4) is called a population regression equation, and $\beta X$ is called the least-squares projection of $Y$ on $X$ or the least-squares regression of $Y$ on $X$. The vector $\beta$ is called the population least-squares regression vector. The law of large numbers for continuous-state Markov processes, Theorem 2.3.1, states conditions that guarantee that sample moments converge to population moments, that is, $\frac{1}{S}\sum_{s=1}^{S} X_sX_s' \to EXX'$ and $\frac{1}{S}\sum_{s=1}^{S} Y_sX_s' \to EYX'$. Under those conditions, sample least-squares estimates converge to $\beta$.

There are as many such regressions as there are ways of selecting $Y, X$. We have shown how a model (e.g., a triple $A, C, G$, together with an initial distribution for $x_0$) restricts a regression. Going backward, that is, telling what a given regression tells about a model, is more difficult. Many regressions tell little about the model, and what little they have to say can be difficult to decode. As we indicate in sections 2.6 and 2.8, the likelihood function completely describes what a given data set says about a model in a way that is straightforward to decode.

> **[Note 12]**　That $EX'X$ is nonnegative definite implies that the second-order conditions for a minimum of condition (2.5.1) are satisfied.

#### 2.5.1. Multiple regressors

Now let $Y$ be an $n \times 1$ vector of random variables and think of regression solving the least squares problem for each of them to attain a representation

$$Y = \beta X + \epsilon \tag{2.5.5}$$

where $\beta$ is now $n \times p$ and $\epsilon$ is now an $n \times 1$ vector of least squares residuals. The population regression coefficients are again given by

$$\beta = E\left(YX'\right)\left[E\left(XX'\right)\right]^{-1}. \tag{2.5.6}$$

We will use this formula repeatedly in section 2.7 to derive the Kalman filter.

### 2.6. Estimation of model parameters

We have shown how to map the matrices $A, C$ into all of the second moments of the stationary distribution of the stochastic process $\{x_t\}$. Linear economic models typically give $A, C$ as functions of a set of deeper parameters $\theta$. We shall give examples of such models in chapters 4 and 5. Such a model and the formulas of this chapter give us a mapping from $\theta$ to these theoretical moments of the $\{x_t\}$ process. That mapping is an important ingredient of econometric methods designed to estimate a wide class of linear rational expectations models (see Hansen and Sargent, 1980, 1981). Briefly, these methods use the following procedures to match theory to data. To simplify, we shall assume that at time $t$, observations are available on the entire state $x_t$. As discussed in section 2.8, the details are more complicated if only a subset of the state vector or a noisy signal of the state is observed, though the basic principles remain the same.

Given a sample of observations for $\{x_t\}_{t=0}^T \equiv x_t, t = 0, \ldots, T$, the likelihood function is defined as the joint probability distribution $f(x_T, x_{T-1}, \ldots, x_0)$. The likelihood function can be *factored* using

$$\begin{aligned}f(x_T, \ldots, x_0) &= f\left(x_T|x_{T-1}, \ldots, x_0\right)f\left(x_{T-1}|x_{T-2}, \ldots, x_0\right)\cdots \\ &\quad f\left(x_1|x_0\right)f\left(x_0\right),\end{aligned} \tag{2.6.1}$$

where in each case $f$ denotes an appropriate probability distribution. For system (2.4.1), $f(x_{t+1}|x_t, \ldots, x_0) = f(x_{t+1}|x_t)$, which follows from the Markov
property possessed by equation (2.4.1). Then the likelihood function has the recursive form

$$f(x_T, \ldots, x_0) = f\left(x_T|x_{T-1}\right)f\left(x_{T-1}|x_{T-2}\right)\cdots f\left(x_1|x_0\right)f\left(x_0\right). \tag{2.6.2}$$

If we assume that the $w_t$'s are Gaussian, then the conditional distribution $f(x_{t+1}|x_t)$ is Gaussian with mean $Ax_t$ and covariance matrix $CC'$. Thus, under the Gaussian distribution, the log of the conditional density of the $n$ dimensional vector $x_{t+1}$ becomes

$$\begin{aligned}\log f\left(x_{t+1}|x_t\right) &= -.5n\log\left(2\pi\right) - .5\ \log\det\ \left(CC'\right) \\ &\quad - .5\left(x_{t+1} - Ax_t\right)'\left(CC'\right)^{-1}\left(x_{t+1} - Ax_t\right)\end{aligned} \tag{2.6.3}$$

Given an assumption about the distribution of the initial condition $x_0$, equations (2.6.2) and (2.6.3) can be used to form the likelihood function of a sample of observations on $\{x_t\}_{t=0}^T$. One computes maximum likelihood estimates by using a hill-climbing algorithm to maximize the likelihood function with respect to free parameters that determine $A, C$.[13]

When the state $x_t$ is not observed, we need to go beyond the likelihood function for $\{x_t\}$. One approach uses filtering methods to build up the likelihood function for the subset of observed variables.[14] In section 2.7, we derive the Kalman filter as an application of the population regression formulas of section 2.5. Then in section 2.8, we use the Kalman filter as a device that tells us how to find state variables that allow us recursively to form a likelihood function for observations of variables that are not themselves Markov.

> **[Note 13]**　For example, putting those free parameters into a vector $\theta$, think of $A, C$ as being the matrix functions $A(\theta), C(\theta)$.

> **[Note 14]**　See Hamilton (1994), Canova (2007), DeJong and Dave (2011), and section 2.8 below.