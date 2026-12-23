---
title: "Chapter 6 Search and Unemployment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "241-261"
printed_pages: "202-222"
transcribed: "2026-12-23"
---

#### 6.A.2. Example 5: a Jovanovic model

Here is a simplified version of the search model of Jovanovic (1979a). A newly unemployed worker draws a job offer from a distribution given by $\mu_i = \operatorname{Prob}(w_1 = \tilde w_i)$, where $w_1$ is the first-period wage. Let $\mu$ be the $(n \times 1)$ vector with $i$th component $\mu_i$. After an offer is drawn, subsequent wages associated with the job evolve according to a Markov chain with time-varying transition matrices

$$P_t\left(i, j\right) = \operatorname{Prob}\left(w_{t+1} = \tilde w_j|w_t = \tilde w_i\right),$$

for $t = 1, \ldots, T$. We assume that for times $t > T$, the transition matrices $P_t = I$, so that after $T$ a job's wage does not change anymore with the passage of time. We specify the $P_t$ matrices to capture the idea that the worker-firm pair is learning more about the quality of the match with the passage of time. For example, we might set

$$P_t = \begin{bmatrix} 1 - q^t & q^t & 0 & 0 & \cdots & 0 & 0 \\ q^t & 1 - 2q^t & q^t & 0 & \cdots & 0 & 0 \\ 0 & q^t & 1 - 2q^t & q^t & \cdots & 0 & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 0 & 0 & 0 & 0 & \cdots & 1 - 2q^t & q^t \\ 0 & 0 & 0 & 0 & \cdots & q^t & 1 - q^t \end{bmatrix}.$$

where $q \in (0, 1)$. In the following numerical examples, we use a slightly more general form of transition matrix in which (except at endpoints of the distribution),

$$\begin{aligned} \operatorname{Prob}\left(w_{t+1} = \tilde w_{k\pm m}|w_t = \tilde w_k\right) &= P_t\left(k, k \pm m\right) = q^t \\ P_t\left(k, k\right) &= 1 - 2q^t. \end{aligned} \tag{6.A.1}$$

Here $m \geq 1$ is a parameter that indexes the spread of the distribution.

At the beginning of each period, a previously matched worker is exposed with probability $\lambda \in (0, 1)$ to the event that the match dissolves. We then have a set of Bellman equations

$$v_t = \max\{\bar w + \beta\left(1 - \lambda\right)P_tv_{t+1} + \beta\lambda Q, \beta Q + \bar c\}, \tag{6.A.2a}$$

for $t = 1, \ldots, T$, and

$$v_{T+1} = \max\{\bar w + \beta\left(1 - \lambda\right)v_{T+1} + \beta\lambda Q, \beta Q + \bar c\}, \tag{6.A.2b}$$

$$\begin{aligned} Q &= \mu'v_1 \otimes \mathbf{1} \\ \bar c &= c \otimes \mathbf{1} \end{aligned}$$

where $\otimes$ is the Kronecker product, and $\mathbf{1}$ is an $(n \times 1)$ vector of ones. These equations can be solved by using calculations of the kind described previously. The optimal policy is to set a sequence of reservation wages $\{\bar w_j\}_{j=1}^T$.

##### Wage distributions

We can use recursions to compute probability distributions of wages at tenures $1, 2, \ldots, n$. Let the reservation wage for tenure $j$ be $\bar w_j = \tilde w_{\rho(j)}$, where $\rho(j)$ is the index associated with the cutoff wage. For $i \geq \rho(1)$, define

$$\delta_1\left(i\right) = \operatorname{Prob}\left\{w_1 = \tilde w_i \mid w_1 \geq \bar w_1\right\} = \frac{\mu_i}{\sum_{h=\rho(1)}^n \mu_h}.$$

Then

$$\gamma_2\left(j\right) = \operatorname{Prob}\left\{w_2 = \tilde w_j \mid w_1 \geq \bar w_1\right\} = \sum_{i=\rho(1)}^n P_1\left(i, j\right)\delta_1\left(i\right).$$

For $i \geq \rho(2)$, define

$$\delta_2\left(i\right) = \operatorname{Prob}\left\{w_2 = \tilde w_i \mid w_2 \geq \bar w_2 \cap w_1 \geq \bar w_1\right\}$$

or

$$\delta_2\left(i\right) = \frac{\gamma_2\left(i\right)}{\sum_{h=\rho(2)}^n \gamma_2\left(h\right)}.$$

Then

$$\gamma_3\left(j\right) = \operatorname{Prob}\left\{w_3 = \tilde w_j \mid w_2 \geq \bar w_2 \cap w_1 \geq \bar w_1\right\} = \sum_{i=\rho(2)}^n P_2\left(i, j\right)\delta_2\left(i\right).$$

Next, for $i \geq \rho(3)$, define $\delta_3(i) = \operatorname{Prob}\left\{w_3 = \tilde w_i \mid \left(w_3 \geq \bar w_3\right) \cap \left(w_2 \geq \bar w_2\right) \cap \left(w_1 \geq \bar w_1\right)\right\}$. Then

$$\delta_3\left(i\right) = \frac{\gamma_3\left(i\right)}{\sum_{h=\rho(3)}^n \gamma_3\left(h\right)}.$$

Continuing in this way, we can define the wage distributions $\delta_1(i), \delta_2(i), \delta_3(i), \ldots$. The mean wage at tenure $k$ is given by

$$\sum_{i \geq \rho(k)} \tilde w_i\delta_k\left(i\right).$$

##### Separation probabilities

The probability of rejecting a first period offer is $Q(1) = \sum_{h<\rho(1)} \mu_h$. The probability of separating at the beginning of period $j \geq 2$ is $Q(j) = \sum_{h<\rho(j)} \gamma_j(h)$.

##### Numerical examples

Figures 6.A.1, 6.A.2, and 6.A.3 report some numerical results for three versions of this model. For all versions, we set $\beta = .95, c = 0, q = .5$, and $T + 1 = 21$. For all three examples, we used a wage grid with 60 equispaced points on the interval $[0, 10]$.

For the initial distribution $\mu$ we used the uniform distribution. We used a sequence of transition matrices of the form (6.A.1), with a “gap” parameter of $m$. For the first example, we set $m = 6$ and $\lambda = 0$, while the second sets $m = 10$ and $\lambda = 0$ and third sets $m = 10$ and $\lambda = .1$.

Figure 6.A.1 shows the reservation wage falls as $m$ increases from 6 to 10, and that it falls further when the probability of being fired $\lambda$ rises from zero to $.1$. Figure 6.A.2 shows the same pattern for average wages. Figure 6.A.3 displays quit probabilities for the first two models. They fall with tenure, with shapes and heights that depend to some degree on $m, \lambda$.

### Exercises

*Exercise 6.1*　**Being unemployed with a chance of an offer**

An unemployed worker samples wage offers on the following terms: each period, with probability $\phi$, $1 > \phi > 0$, she receives no offer (we may regard this as a wage offer of zero forever). With probability $(1 - \phi)$ she receives an offer to work for $w$ forever, where $w$ is drawn from a cumulative distribution function $F(w)$. Assume that $F(0) = 0, F(B) = 1$ for some $B > 0$. Successive draws across periods are independently and identically distributed. The worker chooses a strategy to maximize

$$E\sum_{t=0}^{\infty} \beta^ty_t, \qquad \text{where} \quad 0 < \beta < 1,$$

![Figure 6.A.1](../images/chapter6/fig6-a-1-reservation-wages.png)

*Figure 6.A.1: Reservation wages as a function of tenure for model with three different parameter settings $[m = 6, \lambda = 0]$ (the dots), $[m = 10, \lambda = 0]$ (the line with circles), and $[m = 10, \lambda = .1]$ (the dashed line).*

![Figure 6.A.2](../images/chapter6/fig6-a-2-mean-wages.png)

*Figure 6.A.2: Mean wages as a function of tenure for model with three different parameter settings $[m = 6, \lambda = 0]$ (the dots), $[m = 10, \lambda = 0]$ (the line with circles), and $[m = 10, \lambda = .1]$ (the dashed line).*

![Figure 6.A.3](../images/chapter6/fig6-a-3-quit-probabilities.png)

*Figure 6.A.3: Quit probabilities as a function of tenure for Jovanovic model with $[m = 6, \lambda = 0]$ (line with dots) and $[m = 10, \lambda = .1]$ (the line with circles).*

$y_t = w$ if the worker is employed, and $y_t = c$ if the worker is unemployed. Here $c$ is unemployment compensation, and $w$ is the wage at which the worker is employed. Assume that, having once accepted a job offer at wage $w$, the worker stays in the job forever.

Let $v(w)$ be the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$ for an unemployed worker who has offer $w$ in hand and who behaves optimally. Write the Bellman equation for the worker's problem.

*Exercise 6.2*　**Two offers per period**

Consider an unemployed worker who each period can draw *two* independently and identically distributed wage offers from the cumulative probability distribution function $F(w)$. The worker will work forever at the same wage after having once accepted an offer. In the event of unemployment during a period, the worker receives unemployment compensation $c$. The worker derives a decision rule to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$, where $y_t = w$ or $y_t = c$, depending on whether she is employed or unemployed. Let $v(w)$ be the value of $E\sum_{t=0}^{\infty} \beta^ty_t$ for a currently unemployed worker who has best offer $w$ in hand.

**a.**　Formulate the Bellman equation for the worker's problem.

**b.**　Prove that the worker's reservation wage is *higher* than it would be had the worker faced the same $c$ and been drawing only *one* offer from the same distribution $F(w)$ each period.

*Exercise 6.3*　**A random number of offers per period**

An unemployed worker is confronted with a random number, $n$, of job offers each period. With probability $\pi_n$, the worker receives $n$ offers in a given period, where $\pi_n \geq 0$ for $n \geq 1$, and $\sum_{n=1}^N \pi_n = 1$ for $N < +\infty$. Each offer is drawn independently from the same distribution $F(w)$. Assume that the number of offers $n$ is independently distributed across time. The worker works forever at wage $w$ after having accepted a job and receives unemployment compensation of $c$ during each period of unemployment. He chooses a strategy to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$ where $y_t = c$ if he is unemployed, $y_t = w$ if he is employed.

Let $v(w)$ be the value of the objective function of an unemployed worker who has best offer $w$ in hand and who proceeds optimally. Formulate the Bellman equation for this worker.

*Exercise 6.4*　**Cyclical fluctuations in number of job offers**

Modify exercise 6.3 as follows: Let the number of job offers $n$ follow a Markov process, with

$$\begin{aligned} \operatorname{Prob}\{&\text{Number of offers next period} = m|\text{Number of offers this period} = n\} \\ &= \pi_{mn}, \qquad m = 1, \ldots, N, \quad n = 1, \ldots, N \\ \sum_{m=1}^N \pi_{mn} &= 1 \qquad \text{for} \quad n = 1, \ldots, N. \end{aligned}$$

Here $[\pi_{mn}]$ is a “stochastic matrix” generating a Markov chain. Keep all other features of the problem as in exercise 6.3. The worker gets $n$ offers per period, where $n$ is now generated by a Markov chain so that the number of offers is possibly correlated over time.

**a.**　Let $v(w, n)$ be the value of $E\sum_{t=0}^{\infty} \beta^ty_t$ for an unemployed worker who has received $n$ offers this period, the best of which is $w$. Formulate the Bellman equation for the worker's problem.

**b.**　Show that the optimal policy is to set a reservation wage $\overline{w}(n)$ that depends on the number of offers received this period.

*Exercise 6.5*　**Choosing the number of offers**

An unemployed worker must choose the number of offers $n$ to solicit. At a cost of $k(n)$ the worker receives $n$ offers this period. Here $k(n + 1) > k(n)$ for $n \geq 1$. The number of offers $n$ must be chosen in advance at the beginning of the period and cannot be revised during the period. The worker wants to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$. Here $y_t$ consists of $w$ each period she is employed but not searching, $[w - k(n)]$ the first period she is employed but searches for $n$ offers, and $[c - k(n)]$ each period she is unemployed but solicits and rejects $n$ offers. The offers are each independently drawn from $F(w)$. The worker who accepts an offer works forever at wage $w$.

Let $Q$ be the value of the problem for an unemployed worker who has not yet chosen the number of offers to solicit. Formulate the Bellman equation for this worker.

*Exercise 6.6*　**Mortensen externality**

Two parties to a match (say, worker and firm) jointly draw a match parameter $\theta$ from a c.d.f. $F(\theta)$. Once matched, they stay matched forever, each one deriving a benefit of $\theta$ per period from the match. Each unmatched pair of agents can influence the number of offers received in a period in the following way. The worker receives $n$ offers per period, where $n = f(c_1 + c_2)$ and $c_1$ represents the resources the worker devotes to searching and $c_2$ represents the resources the typical firm devotes to searching. Symmetrically, the representative firm receives $n$ offers per period where $n = f(c_1 + c_2)$. (We shall define the situation so that firms and workers have the same reservation $\theta$ so that there is never unrequited love.) Both $c_1$ and $c_2$ must be chosen at the beginning of the period, prior to searching during the period. Firms and workers have the same preferences, given by the expected present value of the match parameter $\theta$, net of search costs. The discount factor $\beta$ is the same for worker and firm.

**a.**　Consider a Nash equilibrium in which party $i$ chooses $c_i$, taking $c_j$, $j \neq i$, as given. Let $Q_i$ be the value for an unmatched agent of type $i$ before the level of $c_i$ has been chosen. Formulate the Bellman equation for agents of types 1 and 2.

**b.**　Consider the social planning problem of choosing $c_1$ and $c_2$ sequentially so as to maximize the criterion of $\lambda$ times the utility of agent 1 plus $(1 - \lambda)$ times the utility of agent 2, $0 < \lambda < 1$. Let $Q(\lambda)$ be the value for this problem for two unmatched agents before $c_1$ and $c_2$ have been chosen. Formulate the Bellman equation for this problem.

**c.**　Comparing the results in a and b, argue that, in the Nash equilibrium, the optimal amount of resources has not been devoted to search.

*Exercise 6.7*　**Variable labor supply**

An unemployed worker receives each period a wage offer $w$ drawn from the distribution $F(w)$. The worker has to choose whether to accept the job—and therefore to work forever—or to search for another offer and collect $c$ in unemployment compensation. The worker who decides to accept the job must choose the number of hours to work in each period. The worker chooses a strategy to maximize

$$E\sum_{t=0}^{\infty} \beta^tu\left(y_t, l_t\right), \qquad \text{where} \quad 0 < \beta < 1,$$

and $y_t = c$ if the worker is unemployed, and $y_t = w(1 - l_t)$ if the worker is employed and works $(1 - l_t)$ hours; $l_t$ is leisure with $0 \leq l_t \leq 1$.

Analyze the worker's problem. Argue that the optimal strategy has the reservation wage property. Show that the number of hours worked is the same in every period.

*Exercise 6.8*　**Wage growth rate and the reservation wage**

An unemployed worker receives each period an offer to work for wage $w_t$ forever, where $w_t = w$ in the first period and $w_t = \phi^tw$ after $t$ periods on the job. Assume $\phi > 1$, that is, wages increase with tenure. The initial wage offer is drawn from a distribution $F(w)$ that is constant over time (entry-level wages are stationary); successive drawings across periods are independently and identically distributed.

The worker's objective function is to maximize

$$E\sum_{t=0}^{\infty} \beta^ty_t, \qquad \text{where} \quad 0 < \beta < 1,$$

and $y_t = w_t$ if the worker is employed and $y_t = c$ if the worker is unemployed, where $c$ is unemployment compensation. Let $v(w)$ be the optimal value of the objective function for an unemployed worker who has offer $w$ in hand. Write the Bellman equation for this problem. Argue that, if two economies differ only in the growth rate of wages of employed workers, say $\phi_1 > \phi_2$, the economy with the higher growth rate has the smaller reservation wage. *Note:* Assume that $\phi_i\beta < 1$, $i = 1, 2$.

*Exercise 6.9*　**Search with a finite horizon**

Consider a worker who lives two periods. In each period the worker, if unemployed, receives an offer of lifetime work at wage $w$, where $w$ is drawn from a distribution $F$. Wage offers are identically and independently distributed over time. The worker's objective is to maximize $E\{y_1 + \beta y_2\}$, where $y_t = w$ if the worker is employed and is equal to $c$—unemployment compensation—if the worker is not employed.

Analyze the worker's optimal decision rule. In particular, establish that the optimal strategy is to choose a reservation wage in each period and to accept any offer with a wage at least as high as the reservation wage and to reject offers below that level. Show that the reservation wage decreases over time.

*Exercise 6.10*　**Finite horizon and mean-preserving spread**

Consider a worker who draws every period a job offer to work forever at wage $w$. Successive offers are independently and identically distributed drawings from a distribution $F_i(w)$, $i = 1, 2$. Assume that $F_1$ has been obtained from $F_2$ by a mean-preserving spread. The worker's objective is to maximize

$$E\sum_{t=0}^T \beta^ty_t, \qquad 0 < \beta < 1,$$

where $y_t = w$ if the worker has accepted employment at wage $w$ and is zero otherwise. Assume that both distributions, $F_1$ and $F_2$, share a common upper bound, $B$.

**a.**　Show that the reservation wages of workers drawing from $F_1$ and $F_2$ coincide at $t = T$ and $t = T - 1$.

**b.**　Argue that for $t \leq T - 2$ the reservation wage of the workers that sample wage offers from the distribution $F_1$ is higher than the reservation wage of the workers that sample from $F_2$.

**c.**　Now introduce unemployment compensation: the worker who is unemployed collects $c$ dollars. Prove that the result in part a no longer holds; that is, the reservation wage of the workers that sample from $F_1$ is higher than the one corresponding to workers that sample from $F_2$ for $t = T - 1$.

*Exercise 6.11*　**Pissarides' analysis of taxation and variable search intensity**

An unemployed worker receives each period a zero offer (or no offer) with probability $[1 - \pi(e)]$. With probability $\pi(e)$ the worker draws an offer $w$ from the distribution $F$. Here $e$ stands for effort—a measure of search intensity—and $\pi(e)$ is increasing in $e$. A worker who accepts a job offer can be fired with probability $\alpha$, $0 < \alpha < 1$. The worker chooses a strategy, that is, whether to accept an offer or not and how much effort to put into search when unemployed, to maximize

$$E\sum_{t=0}^{\infty} \beta^ty_t, \qquad 0 < \beta < 1,$$

where $y_t = w$ if the worker is employed with wage $w$ and $y_t = 1 - e + z$ if the worker spends $e$ units of leisure searching and does not accept a job. Here $z$ is unemployment compensation. For the worker who searched and accepted a job, $y_t = w - e - T(w)$; that is, in the first period the wage is net of search costs. Throughout, $T(w)$ is the amount paid in taxes when the worker is employed. We assume that $w - T(w)$ is increasing in $w$. Assume that $w - T(w) = 0$ for $w = 0$, that if $e = 0$, then $\pi(e) = 0$—that is, the worker gets no offers—and that $\pi'(e) > 0$, $\pi''(e) < 0$.

**a.**　Analyze the worker's problem. Establish that the optimal strategy is to choose a reservation wage. Display the condition that describes the optimal choice of $e$, and show that the reservation wage is independent of $e$.

**b.**　Assume that $T(w) = t(w - a)$ where $0 < t < 1$ and $a > 0$. Show that an increase in $a$ decreases the reservation wage and increases the level of effort, increasing the probability of accepting employment.

**c.**　Show under what conditions a change in $t$ has the opposite effect.

*Exercise 6.12*　**Search and financial income**

An unemployed worker receives every period an offer to work forever at wage $w$, where $w$ is drawn from the distribution $F(w)$. Offers are independently and identically distributed. Every agent has another source of income, which we denote $\epsilon_t$, that may be regarded as financial income. In every period all agents get a realization of $\epsilon_t$, which is independently and identically distributed over time, with distribution function $G(\epsilon)$. We also assume that $w_t$ and $\epsilon_t$ are independent. The objective of a worker is to maximize

$$E\sum_{t=0}^{\infty} \beta^ty_t, \qquad 0 < \beta < 1,$$

where $y_t = w + \phi\epsilon_t$ if the worker has accepted a job that pays $w$, and $y_t = c + \epsilon_t$ if the worker remains unemployed. We assume that $0 < \phi < 1$ to reflect the fact that an employed worker has less time to collect financial income. Assume $1 > \operatorname{Prob}\{w \geq c + (1 - \phi)\epsilon\} > 0$.

Analyze the worker's problem. Write down the Bellman equation, and show that the reservation wage increases with the level of financial income.

*Exercise 6.13*　**Search and asset accumulation**

A previously unemployed worker receives an offer to work forever at wage $w$, but only if he chooses to do so, where $w$ is drawn from the distribution $F(w)$. Previously employed workers receive no offers to work. But a previously employed worker is free to quit in any period, receive unemployment compensation that period, and so become a previously unemployed worker in the following period. Wage offers are identically and independently distributed over time. The worker maximizes

$$E\sum_{t=0}^{\infty} \beta^t\left(u\left(c_t\right) + v\left(l_t\right)\right), \qquad 0 < \beta < 1,$$

where $c_t$ is consumption and $l_t$ is leisure. Assume that $u(c)$ is strictly increasing, twice continuously differentiable, bounded, and strictly concave, while $v(l)$ is strictly increasing, twice continuously differentiable, and strictly concave; that $c_t \geq 0$; and that $l_t \in \{0, 1\}$, so that the person can either work full time (here $l_t = 0$) or not at all (here $l_t = 1$). A gross return on assets $a_t$ held between $t$ and $t + 1$ is $R_{t+1}$ and is i.i.d. with c.d.f. $H(R)$. The budget constraint is given by

$$a_{t+1} \leq R_{t+1}\left(a_t + w_t - c_t\right)$$

if the worker has a job that pays $w_t$. The random gross return $R_{t+1}$ is observed at the beginning of period $t + 1$ before the worker chooses $n_{t+1}, c_{t+1}$. If the worker is unemployed, the budget constraint is $a_{t+1} \leq R_{t+1}(a_t + z - c_t)$ and $l_t = 1$. Here $z$ is unemployment compensation. It is assumed that $a_t$, the worker's asset position, cannot be negative. This is a no-borrowing assumption. Write a Bellman equation for this problem.

*Exercise 6.14*　**Temporary unemployment compensation**

Each period an unemployed worker draws one, and only one, offer to work forever at wage $w$. Wages are i.i.d. draws from the c.d.f. $F$, where $F(0) = 0$ and $F(B) = 1$. The worker seeks to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$, where $y_t$ is the sum of the worker's wage and unemployment compensation, if any. The worker is entitled to unemployment compensation in the amount $\gamma > 0$ only during the *first* period that she is unemployed. After one period on unemployment compensation, the worker receives none.

**a.**　Write the Bellman equations for this problem. Prove that the worker's optimal policy is a time-varying reservation wage strategy.

**b.**　Show how the worker's reservation wage varies with the duration of unemployment.

**c.**　Show how the worker's “hazard of leaving unemployment” (i.e., the probability of accepting a job offer) varies with the duration of unemployment.

Now assume that the worker is also entitled to unemployment compensation if she quits a job. As before, the worker receives unemployment compensation in the amount of $\gamma$ during the first period of an unemployment spell, and zero during the remaining part of an unemployment spell. (To qualify again for unemployment compensation, the worker must find a job and work for at least one period.)

The timing of events is as follows. At the very beginning of a period, a worker who was employed in the previous period must decide whether or not to quit. The decision is irreversible; that is, a quitter cannot return to an old job. If the worker quits, she draws a new wage offer as described previously, and if she accepts the offer she immediately starts earning that wage without suffering any period of unemployment.

**d.**　Write the Bellman equations for this problem. *Hint:* At the very beginning of a period, let $v^e(w)$ denote the value of a worker who was employed in the previous period with wage $w$ (before any wage draw in the current period). Let $v_1^u(w')$ be the value of an unemployed worker who has drawn wage offer $w'$ and who is entitled to unemployment compensation, if she rejects the offer. Similarly, let $v_2^u(w')$ be the value of an unemployed worker who has drawn wage offer $w'$ but who is not eligible for unemployment compensation.

**e.**　Characterize the three reservation wages, $\overline{w}^e$, $\overline{w}_1^u$, and $\overline{w}_2^u$, associated with the value functions in part d. How are they related to $\gamma$? (*Hint:* Two of the reservation wages are straightforward to characterize, while the remaining one depends on the actual parameterization of the model.)

*Exercise 6.15*　**Seasons, I**

An unemployed worker seeks to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$, where $\beta \in (0, 1)$, $y_t$ is her income at time $t$, and $E$ is the mathematical expectation operator. The person's income consists of one of two parts: unemployment compensation of $c$ that she receives each period she remains unemployed, or a fixed wage $w$ that the worker receives if employed. Once employed, the worker is employed forever with no chance of being fired. Every odd period (i.e., $t = 1, 3, 5, \ldots$) the worker receives one offer to work forever at a wage drawn from the c.d.f. $F(W) = \operatorname{Prob}(w \leq W)$. Assume that $F(0) = 0$ and $F(B) = 1$ for some $B > 0$. Successive draws from $F$ are independent. Every even period (i.e., $t = 0, 2, 4, \ldots$), the unemployed worker receives two offers to work forever at a wage drawn from $F$. Each of the two offers is drawn independently from $F$.

**a.**　Formulate the Bellman equations for the unemployed person's problem.

**b.**　Describe the form of the worker's optimal policy.

*Exercise 6.16*　**Seasons, II**

Consider the following problem confronting an unemployed worker. The worker wants to maximize

$$E_0\sum_0^{\infty} \beta^ty_t, \quad \beta \in (0, 1),$$

where $y_t = w_t$ in periods in which the worker is employed and $y_t = c$ in periods in which the worker is unemployed, where $w_t$ is a wage rate and $c$ is a constant level of unemployment compensation. At the start of each period, an unemployed worker receives one and only one offer to work at a wage $w$ drawn from a c.d.f. $F(W)$, where $F(0) = 0, F(B) = 1$ for some $B > 0$. Successive draws from $F$ are identically and independently distributed. There is no recall of past offers. Only unemployed workers receive wage offers. The wage is fixed as long as the worker remains in the job. The only way a worker can leave a job is if she is fired. At the *beginning* of each odd period ($t = 1, 3, \ldots$), a previously employed worker faces the probability of $\pi \in (0, 1)$ of being fired. If a worker is fired, she immediately receives a new draw of an offer to work at wage $w$. At each even period ($t = 0, 2, \ldots$), there is no chance of being fired.

**a.**　Formulate a Bellman equation for the worker's problem.

**b.**　Describe the form of the worker's optimal policy.

*Exercise 6.17*　**Gittins indexes for beginners**

At the end of each period,[20] a worker can switch between two jobs, A and B, to begin the following period at a wage that will be drawn at the beginning of next period from a wage distribution specific to job A or B, and to the worker's history of past wage draws from jobs of either type A or type B. The worker must decide to stay or leave a job at the end of a period after his wage for this period on his current job has been received, but before knowing what his wage would be next period in either job. The wage at either job is described by a job-specific $n$-state Markov chain. Each period the worker works at either job A or job B. At the end of the period, before observing next period's wage on either job, he chooses which job to go to next period. We use lowercase letters $(i, j = 1, \ldots, n)$ to denote states for job A, and uppercase letters $(I, J = 1, \ldots, n)$ for job B. There is no option of being unemployed.

> **[Note 20]**　See Gittins (1989) for more general versions of this problem.

Let $w_a(i)$ be the wage on job A when state $i$ occurs and $w_b(I)$ be the wage on job B when state $I$ occurs. Let $A = [A_{ij}]$ be the matrix of one-step transition probabilities between the states on job A, and let $B = [B_{ij}]$ be the matrix for job B. If the worker leaves a job and later decides to return to it, he draws the wage for his first new period on the job from the conditional distribution determined by his last wage working at that job.

The worker's objective is to maximize the expected discounted value of his lifetime earnings, $E_0\sum_{t=0}^{\infty} \beta^ty_t$, where $\beta \in (0, 1)$ is the discount factor, and where $y_t$ is his wage from whichever job he is working at in period $t$.

**a.**　Consider a worker who has worked at both jobs before. Suppose that $w_a(i)$ was the last wage the worker receives on job A and $w_b(I)$ the last wage on job B. Write the Bellman equation for the worker.
**b.**　Suppose that the worker is just entering the labor force. The first time he works at job A, the probability distribution for his initial wage is $\pi_a = (\pi_{a1}, \ldots, \pi_{an})$. Similarly, the probability distribution for his initial wage on job B is $\pi_b = (\pi_{b1}, \ldots, \pi_{bn})$ Formulate the decision problem for a new worker, who must decide which job to take initially. *Hint:* Let $v_a(i)$ be the expected discounted present value of lifetime earnings for a worker who was last in state $i$ on job A and has never worked on job B; define $v_b(I)$ symmetrically.

*Exercise 6.18*　**Jovanovic (1979b)**

An employed worker in the $t$th period of tenure on the current job receives a wage $w_t = x_t(1 - \phi_t - s_t)$ where $x_t$ is job-specific human capital, $\phi_t \in (0, 1)$ is the fraction of time that the worker spends investing in job-specific human capital, and $s_t \in (0, 1)$ is the fraction of time that the worker spends searching for a new job offer. If the worker devotes $s_t$ to searching at $t$, then with probability $\pi(s_t) \in (0, 1)$ at the beginning of $t + 1$ the worker receives a new job offer to begin working at new job-specific capital level $\mu'$ drawn from the c.d.f. $F(\cdot)$. That is, searching for a new job offer promises the prospect of instantaneously reinitializing job-specific human capital at $\mu'$. Assume that $\pi'(s) > 0, \pi''(s) < 0$. While on a given job, job-specific human capital evolves according to

$$x_{t+1} = G\left(x_t, \phi_t\right) = g\left(x_t\phi_t\right) - \delta x_t,$$

where $g'(\cdot) > 0, g''(\cdot) < 0$, $\delta \in (0, 1)$ is a depreciation rate, and $x_0 = \mu$ where $t$ is tenure on the job, and $\mu$ is the value of the “match” parameter drawn at the start of the current job. The worker is risk neutral and seeks to maximize $E_0\sum_{\tau=0}^{\infty} \beta^{\tau}y_{\tau}$, where $y_{\tau}$ is his wage in period $\tau$.

**a.**　Formulate the worker's Bellman equation.

**b.**　Describe the worker's decision rule for deciding whether to accept an offer $\mu'$ at the beginning of next period.

**c.**　Assume that $g(x\phi) = A(x\phi)^{\alpha}$ for $A > 0, \alpha \in (0, 1)$. Assume that $\pi(s) = s^{.5}$. Assume that $F$ is a discrete $n$-valued distribution with probabilities $f_i$; for example, let $f_i = n^{-1}$. Write a Matlab program to solve the Bellman equation. Compute the optimal policies for $\phi, s$ and display them.

*Exercise 6.19*　**Value function iteration and policy improvement algorithm**, donated by Pierre-Olivier Weill

The goal of this exercise is to study, in the context of a specific problem, two methods for solving dynamic programs: value function iteration and Howard's policy improvement. Consider McCall's model of intertemporal job search. An unemployed worker draws one offer from a c.d.f. $F$, with $F(0) = 0$ and $F(B) = 1$, $B < \infty$. If the worker rejects the offer, she receives unemployment compensation $c$ and can draw a new wage offer next period. If she accepts the offer, she works forever at wage $w$. The objective of the worker is to maximize the expected discounted value of her earnings. Her discount factor is $0 < \beta < 1$.

**a.**　Write the Bellman equation. Show that the optimal policy is of the reservation wage form. Write an equation for the reservation wage $w^*$.

**b.**　Consider the value function iteration method. Show that at each iteration, the optimal policy is of the reservation wage form. Let $w_n$ be the reservation wage at iteration $n$. Derive a recursion for $w_n$. Show that $w_n$ converges to $w^*$ at rate $\beta$.

**c.**　Consider Howard's policy improvement algorithm. Show that at each iteration, the optimal policy is of the reservation wage form. Let $w_n$ be the reservation wage at iteration $n$. Derive a recursion for $w_n$. Show that the rate of convergence of $w_n$ towards $w^*$ is locally quadratic. Specifically use a Taylor expansion to show that, for $w_n$ close enough to $w^*$, there is a constant $K$ such that $w_{n+1} - w^* \cong K(w_n - w^*)^2$.

*Exercise 6.20*

Different types of unemployed workers are identical, except that they sample from different wage distributions. Each period an unemployed worker of type $\alpha$ draws a single new offer to work forever at a wage $w$ from a cumulative distribution function $F_{\alpha}$ that satisfies $F_{\alpha}(w) = 0$ for $w < 0$, $F_{\alpha}(0) = \alpha, F_{\alpha}(B) = 1$, where $B > 0$ and $F_{\alpha}$ is a right continuous function mapping $[0, B]$ into $[0, 1]$. The c.d.f. of a type $\alpha$ worker is given by

$$F_{\alpha}\left(w\right) = \begin{cases} \alpha & \text{for}\; 0 \leq w \leq \alpha B\;; \\ w/B & \text{for}\; \alpha B < w < B - \alpha B\;; \\ 1 - \alpha & \text{for}\; B - \alpha B \leq w < B; \\ 1 & \text{for}\; w = B \end{cases}$$

where $\alpha \in [0, .5)$. An unemployed $\alpha$ worker seeks to maximize the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$, where $\beta \in (0, 1)$ and $y_t = w$ if the worker is employed and $y_t = c$ if he or she is unemployed, where $0 < c \leq B$ is a constant level of unemployment compensation. By choosing a strategy for accepting or rejecting job offers, the worker affects the distribution with respect to which the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$ is calculated. The worker cannot recall past offers. If a previously unemployed worker accepts an offer to work at wage $w$ this period, he must work forever at that wage (there is neither quitting nor firing nor searching for a new job while employed).

**a.**　Formulate a Bellman equation for a type $\alpha$ worker. Prove that the worker's optimal strategy is to set a time-invariant reservation wage.

**b.**　Consider two types of workers, $\alpha = 0$ and $\alpha = .3$. Can you tell which type of worker has a higher reservation wage?

**c.**　Which type of worker would you expect to find a job more quickly?

*Exercise 6.21*　**Searching for the lowest price**

A buyer wants to purchase an item at the lowest price, net of total search costs. At a cost of $c > 0$ per draw, the buyer can draw an offer to buy the item at a price $p$ that is drawn from the c.d.f. $F(P) = \operatorname{Prob}(p \leq P)$ where $F$ is a non-decreasing, right-continuous function with $F(\underline{B}) = 0, F(\overline{B}) = 1$, where $0 < \underline{B} < \overline{B} < +\infty$. All search occurs within one period.

**a.**　Find the buyer's optimal strategy.

**b.**　Find an expression for the expected value of the purchase price net of all search costs.

*Exercise 6.22*　**Quits**

Each period an unemployed worker draws one offer to work at a nonnegative wage $w$, where $w$ is governed by a c.d.f $F$ that satisfies $F(0) = 0$ and $F(B) = 1$ for some $B > 0$. The worker seeks to maximize the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$ where $y_t = w$ if the worker is employed and $c$ if the worker is unemployed. At the beginning of each period a worker employed at wage $w$ the previous period is exposed to a probability of $\alpha \in (0, 1)$ of having his job reclassified, which means that he will be given a new wage $w'$ drawn from $F$. A reclassified worker has the option of working at wage $w'$ until reclassified again, or quitting, receiving unemployment compensation of $c$ this period, and drawing a new wage offer the next period.

**a.**　Formulate the Bellman equation for an unemployed worker.

**b.**　Describe the decision rule for a previously *unemployed* worker.

**c.**　Describe the decision rule for quitting or staying for a previously *employed* worker.

**d.**　Describe how to compute the probability that a previously employed worker will quit.

*Exercise 6.23*　**A career ladder**

Each period a previously unemployed worker draws one offer to work at a non-negative wage $w$, where $w$ is governed by a c.d.f $F$ that satisfies $F(0) = 0$ and $F(B) = 1$ for some $B > 0$. The worker seeks to maximize the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$ where $\beta \in (0, 1)$ and $y_t = w$ if the worker is employed and $c$ if the worker is unemployed. At the beginning of each period a worker employed at wage $w$ the previous period is exposed to a probability of $\alpha \in (0, 1)$ of getting a promotion, which means that he will be given a new wage $\gamma w$ where $\gamma > 1$. This new wage will prevail until a next promotion.

**a.**　Formulate a Bellman equation for a previously employed worker.

**b.**　Formulate a Bellman equation for a previously unemployed worker.

**c.**　Describe the decision rule for an unemployed worker.

**d.**　Describe the decision rule for a previously employed worker.

*Exercise 6.24*　**Human capital**

A previously unemployed worker draws one offer to work at a wage $wh$, where $h$ is his level of human capital and $w$ is drawn from a c.d.f. $F$ where $F(0) = 0, F(B) = 1$ for $B > 0$. The worker retains $w$, but not $h$, so long as he remains in his current job (or employment spell). The worker knows his current level of $h$ before he draws $w$. Wage draws are independent over time. When employed, the worker's human capital $h$ evolves according to a discrete state Markov chain on the space $[\bar h_1, \bar h_2, \ldots, \bar h_n]$ with transition density $H^e$ where $H^e(i, j) = \operatorname{Prob}[h_{t+1} = \bar h_j|h_t = \bar h_i]$. When unemployed, the worker's human capital $h$ evolves according to a discrete state Markov chain on the same space $[\bar h_1, \bar h_2, \ldots, \bar h_n]$ with transition density $H^u$ where $H^u(i, j) = \operatorname{Prob}[h_{t+1} = \bar h_j|h_t = \bar h_i]$. The two transition matrices $H^e$ and $H^u$ are such that an employed worker's human capital grows probabilistically (meaning that it is more likely that next period's human capital will be higher than this period's) and an unemployed worker's human capital decays probabilistically (meaning that it is more likely that next period's human capital will be lower than this period's). An unemployed worker receives unemployment compensation of $c$ per period. The worker wants to maximize the expected value of $\sum_{t=0}^{\infty} \beta^ty_t$ where $y_t = wh_t$ when employed, and $c$ when unemployed. At the beginning of each period, employed workers receive their new human capital realization from the Markov chain $H^e$. Then they are free to quit, meaning that they surrender their previous $w$, retain their newly realized level of human capital but immediately become unemployed, and can immediately draw a new $w$ from $F$. They can accept that new draw immediately or else choose to be unemployed for at least one period while waiting for new opportunities to draw one $w$ offer per period from $F$.

**a.**　Obtain a Bellman equation or Bellman equations for the worker's problem.

**b.**　Describe qualitatively the worker's optimal decision rule. Do you think employed workers might ever decide to quit?

**c.**　Describe an algorithm to solve the Bellman equation or equations.

*Exercise 6.25*　**Markov wages**

Each period, a previously unemployed worker draws one offer to work forever at wage $w$. The worker wants to maximize $E\sum_{t=0}^{\infty} \beta^ty_t$, where $\beta \in (0, 1)$ and $y_t = c > 0$ if the worker is unemployed, and $y_t = w$ if the worker is employed. Quitting is not allowed and once hired the worker cannot be fired. Successive draws of the wage are from a Markov chain with transition probabilities arranged in the $n \times n$ transition matrix $P$ with $(i, j)$ element $P_{ij} = \operatorname{Prob}(w_{t+1} = \overline{w}_j|w_t = \overline{w}_i)$ where $\overline{w}_1 < \overline{w}_2 < \cdots < \overline{w}_n$.

**a.**　Construct a Bellman equation for the worker.

**b.**　Can you prove that the worker's optimal strategy is to set a reservation wage?

**c.**　Assume that $\beta = .95$, $c = 1$, $[\overline{w}_1 \quad \overline{w}_2 \quad \cdots \quad \overline{w}_n] = [1 \quad 2 \quad 3 \quad 4 \quad 5]$ and

$$P = \begin{bmatrix} .8 & .2 & 0 & 0 & 0 \\ .18 & .8 & .02 & 0 & 0 \\ .25 & .25 & 0 & .25 & .25 \\ 0 & 0 & .02 & .8 & .18 \\ 0 & 0 & 0 & .2 & .8 \end{bmatrix}.$$

Please write a Matlab or R or C++ program to solve the Bellman equation. Show the optimal policy function and the value function.

**d.**　Assume that all parameters are the same as in part c except for $\beta$, which now equals $.99$. Please find the optimal policy function and the optimal value function.

**e.**　Please discuss whether, why, and how your answers to parts c and d differ.

*Exercise 6.26*　**Neal model's Markov implications**

This will be yet another exercise that illustrates the theme that finding the state is an art. Consider the version of the Neal (1999) career choice model that we analyzed in the text. In the text, a worker's state is the job, career pair $\epsilon, \theta$ with which the worker enters the period. Knowing the structure of the outcome and the optimal decision rule, let's use figure 6.5.2 to partition the state space $(\epsilon, \theta)$ into three sets that define the three new states $s_t \in \{1, 2, 3\}$ that we'll use to define the states in a Markov chain. We say that $s_t = 1$ if the worker wants a “new life”, i.e., he wants to draw a new job, career pair next period. We say that $s_t = 2$ if the worker wants a new job, i.e., if he is content with his career $\theta$ but wants to draw a new job $\epsilon'$ next period. We say that $s_t = 3$ if the worker plans to remain in his current job, career pair next period. Let $P_{ij} = \operatorname{Prob}(s_{t+1} = j|s_t = i)$. Assume that the initial probability distribution is $\pi_0 = \operatorname{Prob}(s_0 = 1) = 1$.

**a.**　Show that $P$ has the following structure

$$P = \begin{bmatrix} 1 - P_{12} - P_{13} & P_{12} & P_{13} \\ 0 & 1 - P_{23} & P_{23} \\ 0 & 0 & 1 \end{bmatrix}$$

and please tell how to compute the nontrivial elements of $P$ from the information used to compute figure 6.5.2.

**b.**　Describe the invariant distribution(s) of the Markov chain $(\pi_0, P)$.

**c.**　Is the Markov chain ergodic?

**d.**　A labor economist has a panel of quarterly observations on a cohort of $N$ 1995 high school graduates who did not go to college but instead went to work immediately (so Neal's model seems to apply). The observations record dates at which workers switched jobs and whether or not those were also associated with new occupations. Please describe how the economist might use those data to estimate the probabilities $P_{ij}$ in Neal's model.

*Exercise 6.27*　**Neal model with unemployment**

Consider the following modification of the Neal (1999) model. A worker chooses career-job $(\theta, \epsilon)$ pairs subject to the following conditions. If employed, the worker's earnings at time $t$ equal $\theta_t + \epsilon_t$, where $\theta_t$ is a component specific to a *career* and $\epsilon_t$ is a component specific to a particular *job*. If unemployed, the worker receives unemployment compensation equal to $c$. The worker maximizes $E\sum_{t=0}^{\infty} \beta^ty_t$ where $y_t = (\theta_t + \epsilon_t)$ if the worker is employed and $y_t = c$ if the worker is unemployed. A *career* is a draw of $\theta$ from c.d.f. $F$; a *job* is a draw of $\epsilon$ from c.d.f. $G$. Successive draws are independent, and $G(0) = F(0) = 0$, $G(B_{\epsilon}) = F(B_{\theta}) = 1$. The worker can draw a new career only if he also draws a new job. However, the worker is free to retain his existing career $(\theta)$, and to draw a new job $(\epsilon')$ next period. The worker decides at the beginning of a period whether to stay in a career-job pair inherited from the past, stay in the inherited career but draw a new job *for next period*, or draw a new career-job pair $(\theta', \epsilon')$ *for next period*. If the worker decides to draw either a new $\theta'$ or a new $\epsilon'$ for next period, he or she must become unemployed this period.

**a.**　Let $v(\theta, \epsilon)$ be the optimal value of the problem at the beginning of a period for a worker currently having inherited career-job pair $(\theta, \epsilon)$ and who is about to decide whether to decide whether to become unemployed in order to draw a new career and or job next period. Formulate a Bellman equation.

**b.**　Characterize the worker's optimal policy.
