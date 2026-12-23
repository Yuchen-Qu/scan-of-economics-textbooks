---
title: "Chapter 6 Search and Unemployment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "196-220"
printed_pages: "157-181"
transcribed: "2026-12-23"
---

## Chapter 6 Search and Unemployment

### 6.1. Introduction

This chapter applies dynamic programming to a choice between two actions, to accept or reject a take-it-or-leave-it job offer. An unemployed worker faces a probability distribution of wage offers or job characteristics from which a limited number of offers are drawn each period. Given his perception of the probability distribution of offers, the worker must devise a strategy for deciding when to accept an offer.

The theory of search is a tool for studying unemployment. Search theory puts unemployed workers in a setting where they sometimes choose to reject available offers and to remain unemployed now because they prefer to wait for better offers later. We use the theory to study how workers respond to variations in the rate of unemployment compensation, the perceived riskiness of wage distributions, the probability of being fired, the quality of information about jobs, and the frequency with which a wage distribution can be sampled.

This chapter provides an introduction to the techniques used in the search literature and a sampling of search models. The chapter studies ideas introduced in two important papers by McCall (1970) and Jovanovic (1979a). These papers differ in the search technologies with which they confront an unemployed worker.[1] We also study a related model of occupational choice by Neal (1999).

We hope to convey some of the excitement that Robert E. Lucas, Jr. (1987, p.57) expressed when he wrote this about the McCall search model: “Questioning a McCall worker is like having a conversation with an out-of-work friend: ‘Maybe you are setting your sights too high’ or ‘Why did you quit your old job before you had a new one lined up?’ This is real social science: an attempt to model, to *understand*, human behavior by visualizing the situations people find

> **[Note 1]**　Stigler's (1961) important early paper studied a search technology different from both McCall's and Jovanovic's. In Stigler's model, an unemployed worker has to choose in advance a number $n$ of offers to draw, from which he takes the highest wage offer. Stigler's formulation of the search problem was not sequential.

themselves in, the options they face and the pros and cons as they themselves see them.” The modifications of the basic McCall model by Jovanovic, Neal, and in the various sections and exercises of this chapter all come from visualizing aspects of the situations in which workers find themselves.

### 6.2. Preliminaries

This section describes elementary properties of probability distributions that are used extensively in search theory.

#### 6.2.1. Nonnegative random variables

We begin with some properties of nonnegative random variables that possess finite first moments. Consider a random variable $p$ with a cumulative probability distribution function $F(P)$ defined by $\operatorname{Prob}\{p \leq P\} = F(P)$. We assume that $F(0) = 0$, that is, that $p$ is nonnegative. We assume that $F$, a nondecreasing function, is continuous from the right. We also assume that there is an upper bound $B < \infty$ such that $F(B) = 1$, so that $p$ is bounded with probability 1.

The mean of $p$, $Ep$, is defined by

$$Ep = \int_0^B p \, dF\left(p\right). \tag{6.2.1}$$

Let $u = 1 - F(p)$ and $v = p$ and use the integration-by-parts formula $\int_a^b u \, dv = uv\big|_a^b - \int_a^b v \, du$, to verify that

$$\int_0^B \left[1 - F\left(p\right)\right]dp = \int_0^B p \, dF\left(p\right).$$

Thus, we have the following formula for the mean of a nonnegative random variable:

$$Ep = \int_0^B \left[1 - F\left(p\right)\right]dp = B - \int_0^B F\left(p\right)dp. \tag{6.2.2}$$

Now consider two independent random variables $p_1$ and $p_2$ drawn from the distribution $F$. Consider the event $\{(p_1 < p) \cap (p_2 < p)\}$, which by the independence assumption has probability $F(p)^2$. The event $\{(p_1 < p) \cap (p_2 < p)\}$ is equivalent to the event $\{\max(p_1, p_2) < p\}$, where “max” denotes the maximum. Therefore, if we use formula (6.2.2), the random variable $\max(p_1, p_2)$ has mean

$$E\max\left(p_1, p_2\right) = B - \int_0^B F\left(p\right)^2dp. \tag{6.2.3}$$

Similarly, if $p_1, p_2, \ldots, p_n$ are $n$ independent random variables drawn from $F$, we have $\operatorname{Prob}\{\max(p_1, p_2, \ldots, p_n) < p\} = F(p)^n$ and

$$M_n \equiv E\max\left(p_1, p_2, \ldots, p_n\right) = B - \int_0^B F\left(p\right)^ndp, \tag{6.2.4}$$

where $M_n$ is defined as the expected value of the maximum of $p_1, \ldots, p_n$.

#### 6.2.2. Mean-preserving spreads

Rothschild and Stiglitz introduced the idea of a mean-preserving spread as a convenient way to characterize the riskiness of two distributions with the same mean. Consider a class of distributions with the same mean. We index this class by a parameter $r$ belonging to some set $R$. For the $r$th distribution we denote $\operatorname{Prob}\{p \leq P\} = F(P, r)$ and assume that $F(P, r)$ is differentiable with respect to $r$ for all $P \in [0, B]$. We assume that there is a single finite $B$ such that $F(B, r) = 1$ for all $r$ in $R$ and that $F(0, r) = 0$ for all $r$ in $R$, so that we are considering a class of distributions $R$ for nonnegative, bounded random variables.

From equation (6.2.2), we have

$$Ep = B - \int_0^B F\left(p, r\right)dp. \tag{6.2.5}$$

Therefore, two distributions with the same value of $\int_0^B F(\theta, r)d\theta$ have identical means. We write this as the identical means condition:

(i) $$\qquad\qquad\qquad \int_0^B \left[F\left(\theta, r_1\right) - F\left(\theta, r_2\right)\right]d\theta = 0.$$

Two distributions $r_1, r_2$ are said to satisfy the *single-crossing property* if there exists a $\hat\theta$ with $0 < \hat\theta < B$ such that

(ii) $$\qquad\qquad F\left(\theta, r_2\right) - F\left(\theta, r_1\right) \leq 0 \,(\geq 0) \qquad \text{when} \quad \theta \geq (\leq) \, \hat\theta.$$

![Figure 6.2.1](../images/chapter6/fig6-2-1-single-crossing.png)

*Figure 6.2.1: Two distributions, $r_1$ and $r_2$, that satisfy the single-crossing property.*

Figure 6.2.1 illustrates the single-crossing property. If two distributions $r_1$ and $r_2$ satisfy properties (i) and (ii), we can regard distribution $r_2$ as having been obtained from $r_1$ by a process that shifts probability toward the tails of the distribution while keeping the mean constant.

Properties (i) and (ii) imply the following property:

(iii) $$\qquad\qquad \int_0^y \left[F\left(\theta, r_2\right) - F\left(\theta, r_1\right)\right]d\theta \geq 0, \qquad 0 \leq y \leq B.$$

Rothschild and Stiglitz regard properties (i) and (iii) as defining the concept of a “mean-preserving spread.” In particular, a distribution indexed by $r_2$ is said to have been obtained from a distribution indexed by $r_1$ by a mean-preserving spread if the two distributions satisfy (i) and (iii).[2]

> **[Note 2]**　Rothschild and Stiglitz (1970, 1971) use properties (i) and (iii) to characterize mean-preserving spreads rather than (i) and (ii) because (i) and (ii) fail to possess transitivity. That is, if $F(\theta, r_2)$ is obtained from $F(\theta, r_1)$ via a mean-preserving spread in the sense that the term has in (i) and (ii), and $F(\theta, r_3)$ is obtained from $F(\theta, r_2)$ via a mean-preserving spread in the sense of (i) and (ii), it does not follow that $F(\theta, r_3)$ satisfies the single-crossing property (ii) vis-à-vis distribution $F(\theta, r_1)$. A definition based on (i) and (iii), however, does provide a transitive ordering, which is a desirable feature for a definition designed to order distributions according to their riskiness.

For infinitesimal changes in $r$, Diamond and Stiglitz use the differential versions of properties (i) and (iii) to rank distributions with the same mean in order of riskiness. An increment in $r$ is said to represent a mean-preserving increase in risk if

(iv) $$\qquad\qquad\qquad \int_0^B F_r\left(\theta, r\right)d\theta = 0$$

(v) $$\qquad\qquad\qquad \int_0^y F_r\left(\theta, r\right)d\theta \geq 0, \qquad 0 \leq y \leq B,$$ where $F_r(\theta, r) = \partial F(\theta, r)/\partial r$.

### 6.3. McCall's model of intertemporal job search

We now consider an unemployed worker who is searching for a job under the following circumstances: Each period the worker draws one offer $w$ from the same wage distribution $F(W) = \operatorname{Prob}\{w \leq W\}$, with $F(0) = 0$, $F(B) = 1$ for $B < \infty$. The worker has the option of rejecting the offer, in which case he or she receives $c$ this period in unemployment compensation and waits until next period to draw another offer from $F$; alternatively, the worker can accept the offer to work at $w$, in which case he or she receives a wage of $w$ per period forever. Neither quitting nor firing is permitted.

Let $y_t$ be the worker's income in period $t$. We have $y_t = c$ if the worker is unemployed and $y_t = w$ if the worker has accepted an offer to work at wage $w$. The unemployed worker devises a strategy to maximize the mathematical expectation of $\sum_{t=0}^{\infty}\beta^ty_t$ where $0 < \beta < 1$ is a discount factor.

Let $v(w)$ be the expected value of $\sum_{t=0}^{\infty}\beta^ty_t$ for a previously unemployed worker who has offer $w$ in hand, who is deciding whether to accept or to reject it, and who behaves optimally. We assume no recall. The value function $v(w)$ satisfies the Bellman equation

$$v\left(w\right) = \max_{\text{accept, reject}}\left\{\frac{w}{1 - \beta}, c + \beta\int_0^B v\left(w'\right)dF\left(w'\right)\right\}, \tag{6.3.1}$$

where the maximization is over the values of outcomes associated with the two actions: (1) *accept* the wage offer $w$ and work forever at wage $w$, or (2) *reject* the offer, receive $c$ this period, and draw a new offer $w'$ from distribution $F$ next period. The value of accepting the offer is $\frac{w}{1-\beta}$, the present value of the constant wage. The value of rejecting the offer is the unemployment compensation $c$ received today plus the discounted expected value $\beta\int_0^B v(w')$ of drawing a new offer and deciding optimally tomorrow. Figure 6.3.1 graphs the functional equation (6.3.1) and reveals that its solution is of the form

$$v\left(w\right) = \begin{cases}\frac{\overline{w}}{1 - \beta} = c + \beta\int_0^B v\left(w'\right)dF\left(w'\right) & \text{if} \quad w \leq \overline{w} \\ \frac{w}{1 - \beta} & \text{if} \quad w \geq \overline{w}.\end{cases} \tag{6.3.2}$$

![Figure 6.3.1](../images/chapter6/fig6-3-1-reservation-wage.png)

*Figure 6.3.1: The function $v(w) = \max\{w/(1 - \beta), c + \beta\int_0^B v(w')dF(w')\}$. The reservation wage $\overline{w} = (1 - \beta)[c + \beta\int_0^B v(w')dF(w')]$.*

Using equation (6.3.2), we can convert the functional equation (6.3.1) in the value function $v(w)$ into an ordinary equation in the reservation wage $\overline{w}$. Evaluating $v(\overline{w})$ and using equation (6.3.2), we have

$$\frac{\overline{w}}{1 - \beta} = c + \beta\int_0^{\overline{w}}\frac{\overline{w}}{1 - \beta}dF\left(w'\right) + \beta\int_{\overline{w}}^B\frac{w'}{1 - \beta}dF\left(w'\right)$$

or

$$\begin{aligned} \frac{\overline{w}}{1 - \beta}\int_0^{\overline{w}}dF\left(w'\right) &+ \frac{\overline{w}}{1 - \beta}\int_{\overline{w}}^B dF\left(w'\right) \\ &= c + \beta\int_0^{\overline{w}}\frac{\overline{w}}{1 - \beta}dF\left(w'\right) + \beta\int_{\overline{w}}^B\frac{w'}{1 - \beta}dF\left(w'\right) \end{aligned}$$

or

$$\overline{w}\int_0^{\overline{w}}dF\left(w'\right) - c = \frac{1}{1 - \beta}\int_{\overline{w}}^B \left(\beta w' - \overline{w}\right)dF\left(w'\right).$$

Adding $\overline{w}\int_{\overline{w}}^B dF(w')$ to both sides gives

$$\left(\overline{w} - c\right) = \frac{\beta}{1 - \beta}\int_{\overline{w}}^B \left(w' - \overline{w}\right)dF\left(w'\right). \tag{6.3.3}$$

Equation (6.3.3) is often used to characterize the reservation wage $\overline{w}$. The left side is the cost of searching one more time when an offer $\overline{w}$ is in hand. The right side is the expected benefit of searching one more time in terms of the expected present value associated with drawing $w' > \overline{w}$. Equation (6.3.3) instructs the agent to set $\overline{w}$ so that the cost of searching one more time equals the benefit.

#### 6.3.1. Characterizing reservation wage

Let us define the function on the right side of equation (6.3.3) as

$$h\left(w\right) = \frac{\beta}{1 - \beta}\int_w^B \left(w' - w\right)dF\left(w'\right). \tag{6.3.4}$$

Notice that $h(0) = Ew\beta/(1-\beta)$, that $h(B) = 0$, and that $h(w)$ is differentiable, with derivative given by[3]

$$h'\left(w\right) = -\frac{\beta}{1 - \beta}\left[1 - F\left(w\right)\right] < 0.$$

> **[Note 3]**　To compute $h'(w)$, we apply Leibniz's rule to equation (6.3.4). Let $\phi(t) = \int_{\alpha(t)}^{\beta(t)}f(x, t)dx$ for $t \in [c, d]$. Assume that $f$ and $f_t$ are continuous and that $\alpha, \beta$ are differentiable on $[c, d]$. Then Leibniz's rule asserts that $\phi(t)$ is differentiable on $[c, d]$ and
>
> $$\phi'(t) = f\left[\beta(t), t\right]\beta'(t) - f\left[\alpha(t), t\right]\alpha'(t) + \int_{\alpha(t)}^{\beta(t)}f_t\left(x, t\right)dx.$$
>
> To apply this formula to the equation in the text, let $w$ play the role of $t$.

We also have

$$h''\left(w\right) = \frac{\beta}{1 - \beta}F'\left(w\right) > 0,$$

so that $h(w)$ is convex to the origin. Figure 6.3.2 graphs $h(w)$ against $(w - c)$ and indicates how $\overline{w}$ is determined. From Figure 6.3.2 it is apparent that an increase in unemployment compensation $c$ leads to an increase in $\overline{w}$.

![Figure 6.3.2](../images/chapter6/fig6-3-2-h-w-reservation.png)

*Figure 6.3.2: The reservation wage $\overline{w}$ that satisfies $\overline{w} - c = [\beta/(1 - \beta)]\int_{\overline{w}}^B(w' - \overline{w})dF(w') \equiv h(\overline{w})$.*

To get another useful characterization of $\overline{w}$, we express equation (6.3.3) as

$$\begin{aligned} \overline{w} - c &= \frac{\beta}{1 - \beta}\int_{\overline{w}}^B \left(w' - \overline{w}\right)dF\left(w'\right) + \frac{\beta}{1 - \beta}\int_0^{\overline{w}}\left(w' - \overline{w}\right)dF\left(w'\right) \\ &\quad - \frac{\beta}{1 - \beta}\int_0^{\overline{w}}\left(w' - \overline{w}\right)dF\left(w'\right) \\ &= \frac{\beta}{1 - \beta}Ew - \frac{\beta}{1 - \beta}\overline{w} - \frac{\beta}{1 - \beta}\int_0^{\overline{w}}\left(w' - \overline{w}\right)dF\left(w'\right) \end{aligned}$$

or

$$\overline{w} - \left(1 - \beta\right)c = \beta Ew - \beta\int_0^{\overline{w}}\left(w' - \overline{w}\right)dF\left(w'\right).$$

Applying integration by parts to the last integral on the right side and rearranging, we have

$$\overline{w} - c = \beta\left(Ew - c\right) + \beta\int_0^{\overline{w}}F\left(w'\right)dw'. \tag{6.3.5}$$

At this point it is useful to define the function

$$g\left(s\right) = \int_0^s F\left(p\right)dp. \tag{6.3.6}$$

This function has the characteristics that $g(0) = 0$, $g(s) \geq 0$, $g'(s) = F(s) > 0$, and $g''(s) = F'(s) > 0$ for $s > 0$. Then equation (6.3.5) can be represented as $\overline{w} - c = \beta(Ew - c) + \beta g(\overline{w})$. Figure 6.3.3 uses equation (6.3.5) to determine $\overline{w}$.

#### 6.3.2. Effects of mean-preserving spreads

Figure 6.3.3 can be used to establish two propositions about $\overline{w}$. First, given $F$, $\overline{w}$ increases when the rate of unemployment compensation $c$ increases. Second, given $c$, a mean-preserving increase in risk causes $\overline{w}$ to increase. This second proposition follows directly from Figure 6.3.3 and the characterization (iii) or (v) of a mean-preserving increase in risk. From the definition of $g$ in equation (6.3.6) and the characterization (iii) or (v), a mean-preserving spread causes an upward shift in $\beta(Ew - c) + \beta g(w)$.

Since an increase in unemployment compensation and a mean-preserving increase in risk both raise the reservation wage, it follows from the expression for the value function in equation (6.3.2) that unemployed workers are also better

![Figure 6.3.3](../images/chapter6/fig6-3-3-reservation-g.png)

*Figure 6.3.3: The reservation wage, $\overline{w}$, that satisfies $\overline{w} - c = \beta(Ew - c) + \beta\int_0^{\overline{w}}F(w')dw' \equiv \beta(Ew - c) + \beta g(\overline{w})$.* off with both such increases. It is obvious that an increase in unemployment compensation raises the welfare of unemployed workers but it might seem surprising that a mean-preserving increase in risk does too. Intuition for this latter finding can be gleaned from the result in option pricing theory that the value of an option is an increasing function of the variance in the price of the underlying asset. This is so because the option holder chooses to accept payoffs only from the right tail of the distribution. In our context, the unemployed worker has the option to accept a job and the asset value of a job offering wage rate $w$ is equal to $w/(1 - \beta)$. Under a mean-preserving increase in risk, the higher incidence of very good wage offers increases the value of searching for a job while the higher incidence of very bad wage offers is not detrimental because the option to work will not be exercised at such low wages.

#### 6.3.3. Allowing quits

Thus far, we have supposed that the worker cannot quit. It happens that had we allowed the worker to quit and search again, after being unemployed one period, he would never exercise that option. To see this point, recall that the reservation wage $\overline{w}$ in (6.3.2) satisfies

$$v\left(\overline{w}\right) = \frac{\overline{w}}{1 - \beta} = c + \beta\int v\left(w'\right)dF\left(w'\right). \tag{6.3.7}$$

Suppose the agent has in hand an offer to work at wage $w$. Assuming that the agent behaves optimally after any rejection of a wage $w$, we can compute the lifetime utility associated with three mutually exclusive alternative ways of responding to that offer:

A1. Accept the wage and keep the job forever:

$$\frac{w}{1 - \beta}.$$

A2. Accept the wage but quit after $t$ periods:

$$\frac{w - \beta^tw}{1 - \beta} + \beta^t\left(c + \beta\int v\left(w'\right)dF\left(w'\right)\right) = \frac{w}{1 - \beta} - \beta^t\frac{w - \overline{w}}{1 - \beta}.$$

A3. Reject the wage:

$$c + \beta\int v\left(w'\right)dF\left(w'\right) = \frac{\overline{w}}{1 - \beta}.$$

We conclude that if $w < \overline{w}$,

$$A1 \prec A2 \prec A3,$$

and if $w > \overline{w}$,

$$A1 \succ A2 \succ A3.$$

The three alternatives yield the same lifetime utility when $w = \overline{w}$.

#### 6.3.4. Waiting times

It is straightforward to derive the probability distribution of the waiting time until a job offer is accepted. Let $N$ be the random variable “length of time until a successful offer is encountered,” with the understanding that $N = 1$ if the first job offer is accepted. Let $\lambda = \int_0^{\overline{w}}dF(w')$ be the probability that a job offer is rejected. Then we have $\operatorname{Prob}\{N = 1\} = (1 - \lambda)$. The event that $N = 2$ is the event that the first draw is less than $\overline{w}$, which occurs with probability $\lambda$, and that the second draw is greater than $\overline{w}$, which occurs with probability $(1 - \lambda)$. By virtue of the independence of successive draws, we have $\operatorname{Prob}\{N = 2\} = (1 - \lambda)\lambda$. More generally, $\operatorname{Prob}\{N = j\} = (1 - \lambda)\lambda^{j-1}$, so the waiting time is geometrically distributed. The mean waiting time $\overline{N}$ is given by

$$\begin{aligned} \overline{N} = \sum_{j=1}^{\infty}j \cdot \operatorname{Prob}\{N = j\} &= \sum_{j=1}^{\infty}j\left(1 - \lambda\right)\lambda^{j-1} = \left(1 - \lambda\right)\sum_{j=1}^{\infty}\sum_{k=1}^{j}\lambda^{j-1} \\ &= \left(1 - \lambda\right)\sum_{k=0}^{\infty}\sum_{j=1}^{\infty}\lambda^{j-1+k} = \left(1 - \lambda\right)\sum_{k=0}^{\infty}\lambda^k\left(1 - \lambda\right)^{-1} = \left(1 - \lambda\right)^{-1}. \end{aligned}$$

That is, the mean waiting time to a successful job offer equals the reciprocal of the probability of accepting an offer on a single trial.[4]

To illustrate the power of a recursive approach, we can also compute the mean waiting time $\overline{N}$ as follows. First, because the environment is stationary and associated with a constant reservation wage and a constant probability of escaping unemployment, it follows that in any period the “remaining” mean waiting time for all unemployed workers equals $\overline{N}$. That is, all unemployed workers face a mean waiting time of $\overline{N}$ regardless of how long of an unemployment spell they have endured. Second, the mean waiting time $\overline{N}$ must then be equal to the weighted sum of two possible outcomes: either the worker accepts a job next period, with probability $(1 - \lambda)$; or she remains unemployed in the next period, with probability $\lambda$. In the first case, the worker will have ended her unemployment after one last period of unemployment while in the second case, the worker will have suffered one period of unemployment *and* will face a remaining mean waiting time of $\overline{N}$ periods. Hence, the mean waiting time must satisfy:

$$\overline{N} = \left(1 - \lambda\right) \cdot 1 + \lambda \cdot \left(1 + \overline{N}\right) \qquad \Longrightarrow \qquad \overline{N} = \left(1 - \lambda\right)^{-1}.$$

> **[Note 4]**　An alternative way of deriving the mean waiting time is to use the algebra of $z$ transforms. Define $h(z) = \sum_{j=0}^{\infty}h_jz^j$ and note that $h'(z) = \sum_{j=1}^{\infty}jh_jz^{j-1}$ and $h'(1) = \sum_{j=1}^{\infty}jh_j$. (For an introduction to $z$ transforms, see Gabel and Roberts, 1973.) The $z$ transform of the sequence $(1 - \lambda)\lambda^{j-1}$ is given by $\sum_{j=1}^{\infty}(1 - \lambda)\lambda^{j-1}z^j = (1 - \lambda)z/(1 - \lambda z)$. Evaluating $h'(z)$ at $z = 1$ gives, after some simplification, $h'(1) = 1/(1 - \lambda)$. Therefore, we have that the mean waiting time is $(1 - \lambda)\sum_{j=1}^{\infty}j\lambda^{j-1} = 1/(1 - \lambda)$.

We invite the reader to prove that, given $F$, the mean waiting time increases with increases in the rate of unemployment compensation, $c$.

#### 6.3.5. Firing

We now consider a modification of the job search model in which each period after the first period on the job the worker faces probability $\alpha$ of being fired, where $1 > \alpha > 0$. The probability $\alpha$ of being fired next period is assumed to be independent of tenure. A previously unemployed worker samples wage offers from a time-invariant and known probability distribution $F$. Unemployed workers receive unemployment compensation in the amount $c$. The worker receives a time-invariant wage $w$ on a job until she is fired. A worker who is fired becomes unemployed for one period before drawing a new wage. Only previously employed workers are fired. A previously employed worker who is fired at the beginning of a period cannot draw a new wage offer that period but must be unemployed for one period.

Let $\hat v(w)$ be the expected present value of income of a previously unemployed worker who has offer $w$ in hand and who behaves optimally. If she rejects the offer, she receives $c$ in unemployment compensation this period and next period draws a new offer $w'$ whose value to her now is $\beta\int\hat v(w')dF(w')$. If she rejects the offer, $\hat v(w) = c + \beta\int\hat v(w')dF(w')$. If she accepts the offer, she receives $w$ this period; next period with probability $1 - \alpha$, she is not fired and therefore what she receives is worth $\beta\hat v(w)$ today; with probability $\alpha$, she is fired next period, which has the consequence that after one period of unemployment she draws a new wage, an outcome that today is worth $\beta[c + \beta\int\hat v(w')dF(w')]$. Therefore, if she accepts the offer

$$\hat v\left(w\right) = w + \beta\left(1 - \alpha\right)\hat v\left(w\right) + \beta\alpha\left[c + \beta\int\hat v\left(w'\right)dF\left(w'\right)\right].$$

Thus, the Bellman equation becomes[5]

$$\hat v\left(w\right) = \max_{\text{accept, reject}}\left\{w + \beta\left(1 - \alpha\right)\hat v\left(w\right) + \beta\alpha\left[c + \beta E\hat v\right], c + \beta E\hat v\right\},$$

where $E\hat v = \int\hat v(w')dF(w')$. Here the appearance of $\hat v(w)$ on the right side recognizes that if the worker had accepted wage offer $w$ last period with expected discounted present value $\hat v(w)$, the stationarity of the problem (i.e., the fact that $F, \alpha, c$ are all fixed) makes $\hat v(w)$ also be the continuation value associated with retaining this job next period. This equation has a solution of the form[6]

$$\hat v\left(w\right) = \begin{cases}\frac{w + \beta\alpha\left[c + \beta E\hat v\right]}{1 - \beta\left(1 - \alpha\right)}, & \text{if } w \geq \overline{w} \\ c + \beta E\hat v, & w \leq \overline{w}\end{cases}$$

where $\overline{w}$ solves

$$\frac{\overline{w} + \beta\alpha\left[c + \beta E\hat v\right]}{1 - \beta\left(1 - \alpha\right)} = c + \beta E\hat v,$$

which can be rearranged as

$$\frac{\overline{w}}{1 - \beta} = c + \beta\int\hat v\left(w'\right)dF\left(w'\right). \tag{6.3.8}$$

We can compare the reservation wage in (6.3.8) to the reservation wage in expression (6.3.7) when there was no risk of being fired. The two expressions look identical but the reservation wages differ because the value functions differ. In particular, $\hat v(w)$ is strictly less than $v(w)$. This is an immediate implication of our argument that it cannot be optimal to quit if you have accepted a wage strictly greater than the reservation wage in the situation without possible firings (see section 6.3.3). So even though workers who face no possible firings can mimic outcomes in situations where they would facing possible firings by occasionally “firing themselves” by quitting into unemployment, they choose not to do so because that would lower their expected present value of income. Since the employed workers in the situation where they face possible firings are worse off than employed workers in the situation without possible firings, it follows that $\hat v(w)$ lies strictly below $v(w)$ over the whole domain because, even at wages that are rejected, the value function partly reflects a stream of future outcomes whose expectation is less favorable in the situation in which workers face a chance of being fired.

> **[Note 5]**　If a worker who is fired at the beginning of a period were to have the opportunity to draw a new offer that same period, then the Bellman equation would instead be
>
> $$\hat v\left(w\right) = \max_{\text{accept, reject}}\left\{w + \beta\left(1 - \alpha\right)\hat v\left(w\right) + \beta\alpha\int\hat v\left(w'\right)dF\left(w'\right), c + \beta\int\hat v\left(w'\right)dF\left(w'\right)\right\}.$$

> **[Note 6]**　That it takes this form can be established by guessing that $\hat v(w)$ is nondecreasing in $w$. This guess implies the equation in the text for $\hat v(w)$, which is nondecreasing in $w$. This argument verifies that $\hat v(w)$ is nondecreasing, given the uniqueness of the solution of the Bellman equation.

Since the value function $\hat v(w)$ with firings lies strictly below the value function $v(w)$ without firings, it follows from (6.3.8) and (6.3.7) that the reservation wage $\overline{w}$ is strictly lower with firings. There is less of a reason to hold out for high-paying jobs when a job is expected to last for a shorter period of time. That is, unemployed workers optimally invest less in search when the payoffs associated with wage offers have gone down because of the probability of being fired.

### 6.4. A lake model

Consider an economy consisting of a continuum of *ex ante* identical workers living in the environment described in the previous section. These workers move recurrently between unemployment and employment. The mean duration of each spell of employment is $\alpha^{-1}$ and the mean duration of unemployment is $[1 - F(\overline{w})]^{-1}$. The average unemployment rate $U_t$ across the continuum of workers obeys the difference equation

$$U_{t+1} = \alpha\left(1 - U_t\right) + F\left(\overline{w}\right)U_t,$$

where $\alpha$ is the hazard rate of escaping employment and $[1 - F(\overline{w})]$ is the hazard rate of escaping unemployment. Solving this difference equation for a stationary solution, i.e., imposing $U_{t+1} = U_t = U$, gives

$$U = \frac{\alpha}{\alpha + 1 - F\left(\overline{w}\right)} \qquad \Longrightarrow \qquad U = \frac{\frac{1}{1 - F\left(\overline{w}\right)}}{\frac{1}{1 - F\left(\overline{w}\right)} + \frac{1}{\alpha}}. \tag{6.4.1}$$

Equation (6.4.1) expresses the stationary unemployment rate in terms of the ratio of the average duration of unemployment to the sum of average durations of unemployment and employment. The unemployment rate, being an average across workers at each moment, thus reflects the average outcomes experienced by workers *across time*. This way of linking economy-wide averages at a point in time with the time-series average for a representative worker is our first encounter with a class of models sometimes referred to as Bewley models, which we shall study in depth in chapter 18.

This model of unemployment is sometimes called a lake model and can be depicted as in Figure 6.4.1, with two lakes denoted $U$ and $1 - U$ representing volumes of unemployment and employment, and streams of rate $\alpha$ from the $1 - U$ lake to the $U$ lake and of rate $1 - F(\overline{w})$ from the $U$ lake to the $1 - U$ lake. Equation (6.4.1) allows us to study the determinants of the unemployment rate in terms of the hazard rate of becoming unemployed $\alpha$ and the hazard rate of escaping unemployment $1 - F(\overline{w})$.

![Figure 6.4.1](../images/chapter6/fig6-4-1-lake-model.png)

*Figure 6.4.1: Lake model with flows of rate $\alpha$ from employment state $1 - U$ to unemployment state $U$ and of rate $[1 - F(\overline{w})]$ from $U$ to $1 - U$.*

### 6.5. A model of career choice

This section describes a model of occupational choice that Derek Neal (1999) used to understand employment histories of recent high school graduates. Neal wanted to explain why young men often switch jobs *and* careers early in their work histories, then later focus their searches for jobs within a single career, and finally settle down in a particular job. Neal's model can be regarded as a simplified version of Brian McCall's (1991) model.

A worker chooses career-job $(\theta, \epsilon)$ pairs subject to the following conditions: There is no unemployment. The worker's earnings at time $t$ equal $\theta_t + \epsilon_t$, where $\theta_t$ is a component specific to a *career* and $\epsilon_t$ is a component specific to a particular *job*. The worker maximizes $E\sum_{t=0}^{\infty}\beta^t(\theta_t + \epsilon_t)$. A *career* is a draw of $\theta$ from c.d.f. $F$; a *job* is a draw of $\epsilon$ from c.d.f. $G$. Successive draws are independent, and $G(0) = F(0) = 0$, $G(B_\epsilon) = F(B_\theta) = 1$. The worker can draw a new career only if he also draws a new job. However, the worker is free to retain his existing career $\theta$, and to draw a new job $\epsilon'$. The worker decides at the beginning of a period whether to stay in a career-job pair inherited from the past, stay in an inherited career but draw a new job, or draw a new career-job pair. There is no opportunity to recall past jobs or careers.

Let $v(\theta, \epsilon)$ be the optimal value of the problem at the beginning of a period for a worker currently having inherited career-job pair $(\theta, \epsilon)$ and who is about to decide whether to draw a new career and or job. The value function $v(\theta, \epsilon)$ satisfies the Bellman equation

$$v\left(\theta, \epsilon\right) = \max\left\{\theta + \epsilon + \beta v\left(\theta, \epsilon\right),\ \theta + \int\left[\epsilon' + \beta v\left(\theta, \epsilon'\right)\right]dG\left(\epsilon'\right),\ \int\int\left[\theta' + \epsilon' + \beta v\left(\theta', \epsilon'\right)\right]dF\left(\theta'\right)dG\left(\epsilon'\right)\right\}. \tag{6.5.1}$$

Maximization is over three possible actions: (1) retain the present job-career pair; (2) retain the present career but draw a new job; and (3) draw both a new job and a new career. We might nickname these three alternatives ‘stay put’, ‘new job’, ‘new life’. The value function is increasing in both $\theta$ and $\epsilon$.

Figures 6.5.1 and 6.5.2 display the optimal value function and the optimal decision rule for Neal's model where $F$ and $G$ are each distributed according to discrete uniform distributions on $[0, 5]$ with 50 evenly distributed discrete values for each of $\theta$ and $\epsilon$ and $\beta = .95$. We computed the value function by iterating to convergence on the Bellman equation. The optimal policy is characterized by three regions in the $(\theta, \epsilon)$ space. For high enough values of $\epsilon + \theta$, the worker stays put. For high $\theta$ but low $\epsilon$, the worker retains his career but searches for a better job. For low values of $\theta + \epsilon$, the worker finds a new career and a new job. In figures 6.5.1 and 6.5.2, the decision to *retain* both job and career occurs in the high $\theta$, high $\epsilon$ region of the state space; the decision to retain career $\theta$ but search for a new job $\epsilon'$ occurs in the high $\theta$ and low $\epsilon$ region of the state space; and the decision to ‘get a new life’ by drawing both a new $\theta'$ and a new $\epsilon'$ occurs in the low $\theta$, low $\epsilon$ region.[7]

![Figure 6.5.1](../images/chapter6/fig6-5-1-value-function.png)

*Figure 6.5.1: Optimal value function for Neal's model with $\beta = .95$. The value function is flat in the reject $(\theta, \epsilon)$ region; increasing in $\theta$ only in the keep-career-but-draw-new-job region; and increasing in both $\theta$ and $\epsilon$ in the stay-put region.*

When the career-job pair $(\theta, \epsilon)$ is such that the worker chooses to stay put, the value function in (6.5.1) attains the value $(\theta + \epsilon)/(1 - \beta)$. Of course, this happens when the decision to stay put weakly dominates the other two actions, which occurs when

$$\frac{\theta + \epsilon}{1 - \beta} \geq \max\left\{C\left(\theta\right), Q\right\}, \tag{6.5.2}$$

> **[Note 7]**　The computations were performed by the Matlab program neal2.m.

![Figure 6.5.2](../images/chapter6/fig6-5-2-decision-rule.png)

*Figure 6.5.2: Optimal decision rule for Neal's model. For $(\theta, \epsilon)$'s within the white area, the worker changes both jobs and careers. In the grey area, the worker retains his career but draws a new job. The worker accepts $(\theta, \epsilon)$ in the black area.* where $Q$ is the value of drawing both a new job and a new career,

$$Q \equiv \int\int\left[\theta' + \epsilon' + \beta v\left(\theta', \epsilon'\right)\right]dF\left(\theta'\right)dG\left(\epsilon'\right),$$

and $C(\theta)$ is the value of keeping $\theta$ but drawing a new job $\epsilon'$:

$$C\left(\theta\right) = \theta + \int\left[\epsilon' + \beta v\left(\theta, \epsilon'\right)\right]dG\left(\epsilon'\right).$$

For a given career $\theta$, a job $\overline{\epsilon}(\theta)$ makes equation (6.5.2) hold with equality. Evidently, $\overline{\epsilon}(\theta)$ solves

$$\overline{\epsilon}\left(\theta\right) = \max\left[\left(1 - \beta\right)C\left(\theta\right) - \theta, \left(1 - \beta\right)Q - \theta\right].$$

The decision to stay put is optimal for any career-job pair $(\theta, \epsilon)$ that satisfies $\epsilon \geq \overline{\epsilon}(\theta)$. When this condition is not satisfied, the worker will draw either a new career-job pair $(\theta', \epsilon')$ or only a new job $\epsilon'$. Retaining a career $\theta$ is optimal when

$$C\left(\theta\right) \geq Q. \tag{6.5.3}$$

We can solve (6.5.3) for the critical career value $\overline{\theta}$ satisfying

$$C\left(\overline{\theta}\right) = Q. \tag{6.5.4}$$

Thus, independently of $\epsilon$, the worker will never abandon any career $\theta \geq \overline{\theta}$. The decision rule for accepting the current career can thus be expressed as follows: accept the current career $\theta$ if $\theta \geq \overline{\theta}$ or if the current career-job pair $(\theta, \epsilon)$ satisfies $\epsilon \geq \overline{\epsilon}(\theta)$.

We can say more about the cutoff value $\overline{\epsilon}(\theta)$ in the retain-$\theta$ region $\theta \geq \overline{\theta}$. When $\theta \geq \overline{\theta}$, because we know that the worker will keep $\theta$ forever, it follows that

$$C\left(\theta\right) = \frac{\theta}{1 - \beta} + \int J\left(\epsilon'\right)dG\left(\epsilon'\right),$$

where $J(\epsilon)$ is the optimal value of $\sum_{t=0}^{\infty}\beta^t\epsilon_t$ for a worker who has already decided to keep career $\theta$, who has just drawn $\epsilon$, and who can draw a new job $\epsilon'$ next period. The Bellman equation for $J$ is

$$J\left(\epsilon\right) = \max\left\{\frac{\epsilon}{1 - \beta}, \epsilon + \beta\int J\left(\epsilon'\right)dG\left(\epsilon'\right)\right\}. \tag{6.5.5}$$

This resembles the Bellman equation for the optimal value function for the basic McCall model, with a slight modification. The optimal policy is of the reservation-job form: keep the job $\epsilon$ if $\epsilon \geq \overline{\epsilon}$, otherwise try a new job next period. The absence of $\theta$ from (6.5.5) implies that in the range $\theta \geq \overline{\theta}$, $\overline{\epsilon}$ is independent of $\theta$.

These results explain some features of the value function plotted in Figure 6.5.1 At the boundary separating the “new life” and “new job” regions of the $(\theta, \epsilon)$ plane, equation (6.5.4) is satisfied. At the boundary separating the “new job” and “stay put” regions, $\frac{\theta + \epsilon}{1 - \beta} = C(\theta) = \frac{\theta}{1 - \beta} + \int J(\epsilon')dG(\epsilon')$. Finally, between the “new life” and “stay put” regions, $\frac{\theta + \epsilon}{1 - \beta} = Q$, which defines a diagonal line in the $(\theta, \epsilon)$ plane (see Figure 6.5.2). The value function is the constant value $Q$ in the “get a new life” region (i.e., the region in which the optimal decision is to draw a new $(\theta, \epsilon)$ pair). Equation (6.5.3) helps us understand why there is a set of high $\theta$'s in Figure 6.5.2 for which $v(\theta, \epsilon)$ rises with $\theta$ but is flat with respect to $\epsilon$.

Probably the most interesting feature of the model is that it is possible to draw a $(\theta, \epsilon)$ pair that makes the value of keeping the career $(\theta)$ and drawing a new job match $(\epsilon')$ exceed both the value of stopping search and the value of starting again to search from the beginning by drawing a new $(\theta', \epsilon')$ pair. This outcome occurs when a large $\theta$ is drawn with a small $\epsilon$. In this case, it can occur that $\theta \geq \overline{\theta}$ and $\epsilon < \overline{\epsilon}(\theta)$.[8]

Viewed as a normative model for young workers, Neal's model tells them: don't shop for a firm until you have found a career you like. As a positive model, it predicts that workers will not switch careers after they have settled on one. Neal presents data indicating that while this stark prediction does not hold up perfectly, it is a good first approximation. He suggests that extending the model to include learning, along the lines of Jovanovic's model to be described in section 6.8, could help explain the later career switches that his model misses.[9]

> **[Note 8]**　Pavan (2011) builds on Neal's model in interesting ways.

> **[Note 9]**　Neal's model can be used to deduce waiting times to the event $(\theta \geq \overline{\theta}) \cup (\epsilon \geq \overline{\epsilon}(\theta))$. The first event within the union is choosing a career that is never abandoned. The second event is choosing a permanent job. Neal used the model to approximate and interpret observed career and job switches of young workers.

### 6.6. Offer distribution unknown

Consider the following modification of the McCall search model. An unemployed worker wants to maximize the expected present value of $\sum_{t=0}^{\infty}\beta^ty_t$ where $y_t$ equals wage $w$ when employed and unemployment compensation $c$ when unemployed. Each period the worker receives one offer to work forever at a wage $w$ drawn from one of two cumulative distribution functions $F$ or $G$, where $F(0) = G(0) = 0$ and $F(B) = G(B) = 1$ for $B > 0$. Nature draws from the same distribution, either $F$ or $G$, at all dates and the worker knows this, but he or she does not know whether it is $F$ or $G$. At time 0 *before* drawing a wage offer, the worker attaches probability $\pi_{-1} \in (0, 1)$ to the distribution being $F$. We assume that the distributions have densities $f$ and $g$, respectively, and that they have common support. Before drawing a wage at time 0, the worker thus believes that the density of $w_0$ is $h(w_0; \pi_{-1}) = \pi_{-1}f(w_0) + (1 - \pi_{-1})g(w_0)$. After drawing $w_0$, the worker uses Bayes' law to deduce that the posterior probability that the density is $f(w)$ is[10]

$$\pi_0 = \frac{\pi_{-1}f\left(w_0\right)}{\pi_{-1}f\left(w_0\right) + \left(1 - \pi_{-1}\right)g\left(w_0\right)}.$$

More generally, after observing $w_t$ for the $t$th draw, the worker believes that the probability that $w_{t+1}$ is to be drawn from distribution $F$ is

$$\pi_t = \frac{\pi_{t-1}f\left(w_t\right)/g\left(w_t\right)}{\pi_{t-1}f\left(w_t\right)/g\left(w_t\right) + \left(1 - \pi_{t-1}\right)} \tag{6.6.1}$$

and that the density of $w_{t+1}$ is

$$h\left(w_{t+1}; \pi_t\right) = \pi_tf\left(w_{t+1}\right) + \left(1 - \pi_t\right)g\left(w_{t+1}\right). \tag{6.6.2}$$

Notice that

$$\begin{aligned} E\left(\pi_t \mid \pi_{t-1}\right) &= \int\left[\frac{\pi_{t-1}f(w)}{\pi_{t-1}f(w) + \left(1 - \pi_{t-1}\right)g(w)}\right]\left[\pi_{t-1}f(w) + \left(1 - \pi_{t-1}\right)g(w)\right]dw \\ &= \pi_{t-1}\int f(w)dw \\ &= \pi_{t-1}, \end{aligned}$$

so that the process $\pi_t$ is a *martingale* bounded by 0 and 1. (In the first line in the above string of equalities, the term in the first set of brackets is just $\pi_t$ as a function of $w_t$, while the term in the second set of brackets is the density of $w_t$ conditional on $\pi_{t-1}$.) Notice that here we are computing $E(\pi_t \mid \pi_{t-1})$ under the subjective density described in the second term in brackets. It follows from the martingale convergence theorem (see appendix A of chapter 17) that $\pi_t$ converges almost surely to a random variable in $[0, 1]$. Practically, this means that probability one is attached to sample paths $\{\pi_t\}_{t=0}^{\infty}$ that converge. However, different sample paths can converge to different limiting values. The limit points of $\{\pi_t\}_{t=0}^{\infty}$ as $t \rightarrow +\infty$ thus constitute a random variable with what is in general a non-trivial distribution.

> **[Note 10]**　The worker's initial beliefs induce a joint probability distribution over a potentially infinite sequence of draws $w_0, w_1, \dots$. Bayes' law is simply an application of the laws of probability to compute the conditional distribution of the $t$th draw $w_t$ conditional on $[w_0, \dots, w_{t-1}]$. Since we assume from the start that the decision maker *knows* the joint distribution and the laws of probability, one respectable view is that Bayes' law is less a ‘theory of learning’ than a statement about the consequences of information inflows for a decision maker who thinks he knows the truth (i.e., a joint probability distribution) from the beginning.

Let $v(w_t, \pi_t)$ be the optimal value of the problem for a previously unemployed worker who has just drawn $w$ and updated $\pi$ according to (6.6.1). The Bellman equation is

$$v\left(w, \pi_t\right) = \max_{\text{accept, reject}}\left\{\frac{w}{1 - \beta}, c + \beta\int v\left(w', \pi_{t+1}\left(w'\right)\right)h\left(w'; \pi_t\right)dw'\right\} \tag{6.6.3}$$

subject to (6.6.1) and (6.6.2). The state vector is the worker's current draw $w$ and his post-draw estimate of the probability that the distribution is $f$. The second term on the right side of (6.6.3) integrates the value function evaluated at next period's state vector with respect to the worker's subjective distribution $h(w'; \pi_t)$ of next period's draw $w'$. The value function for next period recognizes that $\pi_{t+1}$ will be updated in a way that depends on $w'$ via Bayes' law as captured by equation (6.6.1). Evidently, the optimal policy is to set a reservation wage $\overline{w}(\pi_t)$ that depends on $\pi_t$.

As an example, we have computed the optimal policy by backward induction assuming that $f$ is a uniform distribution on $[0, 2]$ while $g$ is a beta distribution with parameters $(3, 1.2)$.[11] We set unemployment compensation $c = .6$ and the discount factor $\beta = .95$.[12] The two densities are plotted in figure 6.6.1, which shows that the $g$ density provides better prospects for the worker than does the uniform $f$ density. It stands to reason that the worker's reservation wage falls as the posterior probability $\pi$ that he places on density $f$ rises, as figure 6.6.2 confirms.

Figure 6.6.3 shows empirical cumulative distribution functions for durations of unemployment and $\pi$ at time of job acceptance under two alternative assumptions about whether the uniform distribution $F$ or the beta distribution $G$ permanently governs the wage. We constructed these by simulating the model 10,000 times at the parameter values just given, starting from a common initial condition for beliefs $\pi_{-1} = .5$ and assuming that, unbeknownst to the worker, either the uniform density $f(w)$ or the beta density $g(w)$ truly governs successive wage draws. Only when $\pi_t$ approaches 1 will workers have learned that nature is drawing from $f$ and not $g$. Evidently, most workers accept jobs long before a law of large numbers has enough time to teach them for sure which of the two densities from which nature draws wage offers. Thus, workers usually

> **[Note 11]**　The beta distribution for $w$ is characterized by a density $g(w; \alpha, \gamma) \propto w^{\alpha-1}(1 - w)^{(\gamma-1)}$, where the factor of proportionality is chosen to make the density integrate to 1.

> **[Note 12]**　The Matlab programs search_learn_francisco_3.m and search_learn_beta_2.m perform these calculations.

![Figure 6.6.1](../images/chapter6/fig6-6-1-two-densities.png)

*Figure 6.6.1: Two densities for wages, a uniform $f(w)$ and $g(w)$ that is a beta distribution with parameters 3, 1.2.*

![Figure 6.6.2](../images/chapter6/fig6-6-2-reservation-pi.png)

*Figure 6.6.2: The reservation wage as a function of the posterior probability $\pi$ that the worker thinks that the wage is drawn from the uniform density $f$.* choose not to collect enough observations for them to learn for sure which distribution governs wage offers. In both panels, the lower line shows the cumulative distribution function when nature draws from $F$ and the lower panel shows the c.d.f. when nature draws from $G$.[13]

![Figure 6.6.3](../images/chapter6/fig6-6-3-cdfs.png)

*Figure 6.6.3: Top panel: CDF of duration of unemployment; bottom panel: CDF of $\pi$ at time worker accepts wage and leaves unemployment. In each panel, the lower filled line is the CDF when nature permanently draws from the uniform density $f$ while the dotted line is the CDF when nature permanently draws from the beta density $g$.*

A comparison of the CDF's when nature draws from $F$ and $G$, respectively, is revealing. When $G$ prevails, the cumulative distribution functions in the top panel reveal that workers typically accept jobs earlier than when $F$ prevails. This captures what the interrogator of an unemployed McCall worker in the passage of Lucas cited in the introduction might have had in mind when he said ‘Maybe you are setting your sights too high’. The bottom panel reveals that when nature permanently draws from $G$, employed workers put a higher

> **[Note 13]**　It is a useful exercise to use recall formula (6.2.2) for the mean of a nonnegative random variable and then glance at the CDFs in the bottom panel to approximate the mean $\pi_t$ at time of job acceptance.
