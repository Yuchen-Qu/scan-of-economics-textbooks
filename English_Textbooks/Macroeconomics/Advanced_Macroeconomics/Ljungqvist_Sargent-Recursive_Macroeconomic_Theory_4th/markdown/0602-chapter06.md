---
title: "Chapter 6 Search and Unemployment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "221-240"
printed_pages: "182-201"
transcribed: "2026-12-23"
---

probability on their having actually sampled from $G$ than from $F$, while the reverse is true when nature draws permanently from $F$.

### 6.7. An equilibrium price distribution

The McCall search model confronts a worker with a given distribution of wages. In this section, we ask why firms might conceivably choose to confront an *ex ante* homogenous collection of workers with a nontrivial distribution of wages. Knowing that the workers have a reservation wage policy, why would a firm ever offer a worker *more* than the reservation wage? That question challenges us to think about whether it is possible to conceive of a coherent setting in which it would be optimal for a collection of profit maximizing firms somehow to make decisions that generate a distribution of wages.

In this section, we take up this question, but for historical reasons investigate it in the context of a sequential search model in which buyers seek the lowest price.[14] Buyers can draw additional offers from a known distribution at a fixed cost $c$ for each additional *batch* of $n$ independent draws from a known price distribution. Both within and across batches, successive draws are independent. The buyer's optimal strategy is to set a reservation price and to continue drawing until the first time a price less than the reservation price has been offered. Let $\bar p$ be the reservation price.

Rothschild (1973) posed the following challenge for a model in which there is a large number of identical buyers each of whom has reservation price $\bar p$. If all sellers know the reservation price $\bar p$, why would any of them offer a price less than $\bar p$? This cogent question points to a force for the price distribution to collapse, an outcome that would destroy the motive for search behavior on the part of buyers. Thus, the challenge is to construct an *equilibrium* version of a search model in which it is in firms' interest to generate the non-trivial price distribution that sustains buyers' search activities.

Burdett and Judd (1983) met this challenge by creating an environment in which *ex ante* identical buyers *ex post* receive differing numbers of price offers that are drawn from a common distribution set by firms. They construct

> **[Note 14]**　See Burdett and Mortensen (1998) for a parallel analysis of the analogous issues in a model of job search.

an equilibrium in which a continuum of profit maximizing sellers are content to generate this distribution of prices. Sellers set their prices to maximize expected profit per customer. But sellers don't know the number of other offers that a prospective customer has received. Heterogeneity in the number of offers received by buyers together with seller's ignorance of the number and nature of *other* offers received by a *particular* customer creates a tradeoff between profit per customer and volume that makes possible a non-degenerate equilibrium price distribution. Firms that post higher prices are lower-volume sellers. Firms that post lower prices are higher-volume sellers. There exists an equilibrium distribution of prices in which all types of firms expect to earn the same profit per potential customer.

#### 6.7.1. A Burdett-Judd setup

A continuum of buyers purchases a single good from one among a continuum of firms. Each firm contacts a fixed measure $\nu$ of potential buyers. The firms produce a homogeneous good at zero marginal cost. Each firm takes the c.d.f. of prices charged by other firms as given and chooses a price. The firm wants to maximize its expected profits per consumer. A firm's expected profit per consumer equals its price times the probability that its price is the minimum among the set of acceptable offers received by the buyer. The distribution of prices set by other firms impinges on a firm's expected profits because it affects the probability that its offer will be accepted by a buyer.

#### 6.7.2. Consumer problem with noisy search

A consumer wants to purchase a good for a minimum price. Firms make offers that buyers can view as being drawn from a distribution of nonnegative prices with cumulative distribution function $G(P) = \operatorname{Prob}(p \leq P)$ with $G(\underline{P}) = 0, G(B) = 1$. Assume that $G$ is continuously differentiable and so has an associated probability density. A buyer's search activity is divided into batches. Within each batch the buyer receives a random number of offers drawn from the same distribution $G$. Burdett and Judd call this structure ‘noisy search’. In particular, at a cost of $c > 0$ per search round, with probability $q \in (0, 1)$ a buyer receives one offer drawn from $G$ and with probability $1 - q$ receives two offers. Thus, a ‘round’ consists of a ‘compound lottery’ first of a random number of draws, then that number of i.i.d. random draws price offers from the c.d.f. $G$. A buyer can recall offers within a round but not across rounds. Evidently, $\operatorname{Prob}\{\min(p_1, p_2) \geq p\} = (1 - G(p))^2$ and $\operatorname{Prob}\{\min(p_1, p_2) \leq p\} = 1 - (1 - G(p))^2$. Then *ex ante* the c.d.f. of low prices drawn in a single round is

$$H\left(p\right) = qG\left(p\right) + \left(1 - q\right)\left(1 - \left(1 - G\left(p\right)\right)^2\right). \tag{6.7.1}$$

Let $v(p)$ be the expected price including future search costs of a consumer who has already paid $c$, has offer $p$ in hand, and is about to decide whether to accept or reject the offer. The Bellman equation is

$$v\left(p\right) = \min_{\text{accept, reject}}\left\{p, c + \int_{\underline{P}}^B v\left(p'\right)dH\left(p'\right)\right\}. \tag{6.7.2}$$

The reservation price $\tilde p$ satisfies $v(\tilde p) = \tilde p = c + \int_{\underline{P}}^{\tilde p}p'dH(p')$, which implies[15]

$$c = \int_{\underline{P}}^{\tilde p}H\left(p\right)dp. \tag{6.7.3}$$

Combining equation (6.7.3) with the formula $Ep = \int_{\underline{P}}^{\tilde p}(1 - H(p))dp$ for the mean of a nonnegative random variable implies that the reservation price $\tilde p$ satisfies

$$\tilde p = c + E\tilde p,$$

which states that the reservation price equals the cost of one additional round of search plus the mean price drawn from one more round of noisy search. The challenge is to construct an equilibrium price distribution $G$, and thus an implied distribution $H$, in which most firms choose to post prices less than the buyer's reservation price $\tilde p$.

> **[Note 15]**　The Bellman equation implies $\tilde p = c + \int_{\tilde p}^Bv(p')dH(p')$, which can be rearranged to become $\int_{\tilde p}^B(\tilde p - p)dH(p) = c$. Let $u = \tilde p - p$ and $dv = dH(p)$ and apply the integration by parts formula $\int udv = uv - \int vdu$ to the previous equality to get $\int_{\underline{P}}^{\tilde p}H(p)dp = c$.

#### 6.7.3. Firms

For simplicity and to focus our attention entirely on the search problem, we assume that the good costs firms nothing to produce. In setting its price, we assume that a firm seeks to maximize expected profit per customer. A firm makes an offer to a customer without knowing whether this is the only offer available to the customer or whether the customer, having drawn two offers, possibly has a lower offer in hand. The firm begins by computing the fraction of its customers who will have received one offer and the fraction of its customers who will have received only one offer. Let there be a large number $\nu$ of total potential buyers per batch, consisting of $\nu q$ persons each of whom receives one offer and $\nu(1 - q)$ people each of whom receives two offers. The total number of offers is evidently $\nu(1q + 2(1 - q)) = \nu(2 - q)$. Evidently, the fraction of all offers that is received by customers who have received one offer is $\frac{\nu q}{\nu(2 - q)} = \frac{q}{2 - q}$. This calculation induces a typical firm to believe that the fraction of its customers who receive one offer is

$$\hat q = \frac{q}{2 - q} \tag{6.7.4}$$

and the fraction who receive two offers is $1 - \hat q = \frac{2(1 - q)}{2 - q}$. The firm regards $\hat q$ as its estimate of the probability that a given customer has received only its offer, while it thinks that a fraction $1 - \hat q$ of its customers has also received a competing offer from another firm.

There is a continuum of firms each of which takes as given a price offer distribution of other firms with c.d.f. $G(p)$, where $G(\underline{P}) = 0, G(\bar p) = 1$. We have assume that $G$ is differentiable.[16] This distribution satisfies the outcome that in equilibrium no firm makes an offer exceeding the buyer's reservation price $\tilde p$. Let $Q(p)$ be the probability that a consumer will accept an offer $p$, where $\underline{P} \leq p \leq \bar p$. Evidently, a consumer who receives *one* offer $p < \tilde p$ will accept it with probability 1. But only a fraction $1 - G(p)$ of consumer who receive *two* offers will accept an offer $p < \tilde p$. Why? because $1 - G(p)$ is the

> **[Note 16]**　Burdett and Judd (1983, p. 959, lemma 1) show that an equilibrium $G$ is differentiable when $q \in (0, 1)$ and $\bar p > 0$. Their argument goes as follows. Suppose to the contrary that there is a positive probability attached to a single price $p' \in (0, \bar p)$. Consider a firm that contemplates charging $p'$. When $q < 1$, the firm knows that there is a positive probability that a prospective consumer has received another offer also of $p'$. If the firm lowers its offer infinitesimally, it can expect to steal that customer and thereby increase its expected profits. Therefore, a decision to charge $p'$ can't maximize expected profits for a typical firm. We have been led to a contradiction by assuming that $G$ has a discontinuity at $p'$.

fraction of consumers whose *other* offer exceeds $p$; so a fraction $G(p)$ of two-offer customers who receive offer $p$ will reject it because they have received an offer lower than $p$. Therefore, the overall probability that a randomly encountered consumer will accept an offer $p \in [\underline{P}, \tilde p]$ is

$$Q\left(p\right) = \hat q + \left(1 - \hat q\right)\left(1 - G\left(p\right)\right). \tag{6.7.5}$$

#### 6.7.4. Equilibrium

The objects in play are a reservation price $\tilde p$ and a value function $v(p)$ for a typical buyer; and a c.d.f. $G(p)$ of prices that is the outcome of the independent price-setting decisions of individual firms and that is taken as given by all buyers and sellers.

DEFINITION: An equilibrium is a c.d.f. of price offers $G(p)$ on domain $[\underline{P}, \tilde p]$, a c.d.f. of per-batch price offers to consumers $H(p)$, and a reservation price $\tilde p$ such that (i) the c.d.f. of offers to buyers $H(p)$ satisfies (6.7.1); (ii) $\tilde p$ is an optimal reservation price for buyers that satisfies $c = \int_{\underline{P}}^{\tilde p}dH(p)$; and (iii) firms are indifferent with respect to charging any $p \in [\underline{P}, \tilde p]$; therefore, firms choose $p$ by randomizing using $G(p)$.

We confirm an equilibrium by using a guess-and-verify method. Make the following guess for an equilibrium c.d.f. $G(p)$.[17] First, set

$$\underline{P} = \hat q\tilde p \tag{6.7.6}$$

and then set

$$G\left(p\right) = \begin{cases}0 & \text{if } p \leq \underline{P} \\ 1 - \frac{\tilde p - p}{\tilde p}\frac{\hat q}{1 - \hat q} & \text{if } p \in \left[\underline{P}, \tilde p\right] \\ 1 & \text{if } p > \tilde p.\end{cases} \tag{6.7.7}$$

Under this guess, $Q(p)$ becomes

$$Q\left(p\right) = \frac{\tilde p\hat q}{p} \quad \forall p \in \left[\underline{P}, \tilde p\right].$$

> **[Note 17]**　We can make sure that the buyer's search problem is consistent with this guess by setting $c$ to confirm (6.7.3).

Therefore, the expected profit per customer for a firm that sets price $p \in [\underline{P}, \tilde p]$ is

$$pQ\left(p\right) = \tilde p\hat q, \tag{6.7.8}$$

which is evidently independent of the firm's choice of offer $p$ in the interval $[\underline{P}, \tilde p]$. The firm is indifferent about the price it offers on this interval. In particular, notice that The right side of equality (6.7.8) is the product of the fraction of a firm's buyers receiving one offer, $\hat q$, times the reservation price $\tilde p$. This is the expected profit per customer of a firm that charges the reservation price. The left side of equality (6.7.8) is the product of the price $p$ times probability $Q(p)$ that a buyer will accept price $p$, which as we have noted equals the expected profit per customer for a firm that sets price $p$.

We assume that firms randomize over choices of $p$ in such a way that $G(p)$ given by (6.7.7) emerges as the c.d.f. for prices.

#### 6.7.5. Special cases

The Burdett-Judd model isolates forces for the price distribution to collapse and countervailing forces that can sustain a nontrivial price distribution.

1. Consider the special case in which $q = 1$ (and therefore $\hat q = 1$). Here, $\underline{P} = \tilde p$. The formula (6.7.7) shows that the distribution of prices collapses. This case exhibits the Rothschild challenge with which we began.

2. Next, consider the opposite special case in which $q = 0$ (and therefore $\hat q = 0$). Here, $\underline{P} = 0$ and the c.d.f. $G(p) = 1\forall p \in [\underline{P}, \tilde p]$. Bertrand competition drives all prices down to the marginal cost of production, which we have assumed to be zero. This case exhibits another force for the price distribution to collapse, again in the spirit of Rothschild's challenge.

3 Finally, consider the general case in which $q \in (0, 1)$ and therefore $\hat q \in (0, 1)$. When $q$ is strictly in the interior of $[\underline{P}, \tilde p]$, we can sustain a nontrivial distribution of prices. Firms are indifferent between being high volume, low price sellers and high price, low volume sellers. The equilibrium price distribution $G(p)$ renders a firm's expected profits per prospective customer $pQ(p)$ independent of $p$.

### 6.8. Jovanovic's matching model

Another interesting effort to confront Rothschild's questions about the source of the equilibrium wage (or price) distribution comes from matching models, in which the main idea is to reinterpret $w$ not as a wage but instead, more broadly, as a parameter characterizing the entire quality of a match occurring between a pair of agents. The variable $w$ is regarded as a summary measure of the productivities or utilities jointly generated by the activities of the match. We can consider pairs consisting of a firm and a worker, a man and a woman, a house and an owner, or a person and a hobby. The idea is to analyze the way in which matches form and maybe also dissolve by viewing both parties to the match as being drawn from populations that are statistically homogeneous to an outside observer, even though the match is idiosyncratic from the perspective of the parties to the match.

Jovanovic (1979a) used a model of this kind supplemented by an hypothesis that both sides of a match behave optimally but only gradually learn about the quality of the match. Jovanovic was motivated by a desire to explain three features of labor market data: (1) on average, wages rise with tenure on the job, (2) quits are negatively correlated with tenure (that is, a quit has a higher probability of occurring earlier in tenure than later), and (3) the probability of a subsequent quit is negatively correlated with the current wage rate. Jovanovic's insight was that each of these empirical regularities could be interpreted as reflecting the operation of a matching process with gradual learning about match quality.

We consider a simplified version of Jovanovic's model of matching. (Prescott and Townsend, 1980, describe a discrete-time version of Jovanovic's model, which has been simplified here.) A market has two sides that could be variously interpreted as consisting of firms and workers, or men and women, or owners and renters, or lakes and fishermen. Following Jovanovic, we shall adopt the firm-worker interpretation here. An unmatched worker and a firm form a pair and jointly draw a random match parameter $\theta$ from a probability distribution with cumulative distribution function $\operatorname{Prob}\{\theta \leq s\} = F(s)$. Here the match parameter reflects the marginal productivity of the worker in the match. In the first period, before the worker decides whether to work at this match or to wait and to draw a new match next period from the same distribution $F$, the worker and the firm both observe only $y = \theta + u$, where the random noise $u$ is uncorrelated with $\theta$. Thus, in the first period, the worker-firm pair receives only a noisy observation on $\theta$. This situation corresponds to that when both sides of the market form only an error-ridden impression of the quality of the match at first. On the basis of this noisy observation, the firm, which is imagined to operate competitively under constant returns to scale, offers to pay the worker the conditional expectation of $\theta$, given $(\theta + u)$, for the first period, with the understanding that in subsequent periods it will pay the worker the expected value of $\theta$, depending on whatever additional information both sides of the match receive.[18] Given this policy of the firm, the worker decides whether to accept the match and to work this period for $E[\theta|(\theta + u)]$ or to refuse the offer and draw a new match parameter $\theta'$ and noisy observation on it, $(\theta' + u')$, next period. If the worker decides to accept the offer in the first period, then in the second period both the firm and the worker are assumed to observe the true value of $\theta$. This situation corresponds to that in which both sides learn about each other and about the quality of the match. In the second period the firm offers to pay the worker $\theta$ then and forever more. The worker next decides whether to accept this offer or to quit, be unemployed this period, and draw a new match parameter and a noisy observation on it next period.

We can conveniently think of this process as having three stages. Stage 1 is the “predraw” stage, in which a previously unemployed worker has yet to draw the one match parameter and the noisy observation on it that he is entitled to draw after being unemployed the previous period. We let $Q$ denote the expected present value of wages, before drawing, of a worker who was unemployed last period and who behaves optimally. The second stage of the process occurs after the worker has drawn a match parameter $\theta$, has received the noisy observation of $(\theta + u)$ on it, and has received the firm's wage offer of $E[\theta|(\theta + u)]$ for this period. At this stage, the worker decides whether to accept this wage for this period and the prospect of receiving $\theta$ in all subsequent periods. The third stage occurs in the next period, when the worker and firm discover the true value of $\theta$ and the worker must decide whether to work at $\theta$ this period and in all subsequent periods that he remains at this job (match).

> **[Note 18]**　Jovanovic assumed firms to be risk neutral and to maximize the expected present value of profits. They compete for workers by offering wage contracts. In a long-run equilibrium the payments practices of each firm would be well understood, and this fact would support the described implicit contract as a competitive equilibrium.

We now add some more specific assumptions about the probability distribution of $\theta$ and $u$. We assume that $\theta$ and $u$ are independently distributed random variables. Both are normally distributed, $\theta$ being normal with mean $\mu$ and variance $\sigma_0^2$, and $u$ being normal with mean 0 and variance $\sigma_u^2$. Thus, we write

$$\theta \sim N\left(\mu, \sigma_0^2\right), \qquad u \sim N\left(0, \sigma_u^2\right). \tag{6.8.1}$$

In the first period, after drawing a $\theta$, the worker and firm both observe the noise-ridden version of $\theta$, $y = \theta + u$. Both worker and firm are interested in making inferences about $\theta$, given the observation $(\theta + u)$. They are assumed to use Bayes' law and to calculate the posterior probability distribution of $\theta$, that is, the probability distribution of $\theta$ conditional on $(\theta + u)$. The probability distribution of $\theta$, given $\theta + u = y$, is known to be normal, with mean $m_0$ and variance $\sigma_1^2$. Using the Kalman filtering formula in chapter 2, we have[19]

$$\begin{aligned} m_0 = E\left(\theta|y\right) &= E\left(\theta\right) + \frac{\operatorname{cov}\left(\theta, y\right)}{\operatorname{var}\left(y\right)}\left[y - E\left(y\right)\right] \\ &= \mu + \frac{\sigma_0^2}{\sigma_0^2 + \sigma_u^2}\left(y - \mu\right) \equiv \mu + K_0\left(y - \mu\right), \tag{6.8.2} \\ \sigma_1^2 = E\left[\left(\theta - m_0\right)^2|y\right] &= \frac{\sigma_0^2}{\sigma_0^2 + \sigma_u^2}\sigma_u^2 = K_0\sigma_u^2. \end{aligned}$$

After drawing $\theta$ and observing $y = \theta + u$ the first period, the firm is assumed to offer the worker a wage of $m_0 = E[\theta|(\theta + u)]$ the first period and a promise to pay $\theta$ for the second period and thereafter. The worker has the choice of accepting or rejecting the offer.

From equation (6.8.2) and the property that the random variable $y - \mu = \theta + u - \mu$ is normal, with mean zero and variance $(\sigma_0^2 + \sigma_u^2)$, it follows that $m_0$ is itself normally distributed, with mean $\mu$ and variance $\sigma_0^4/(\sigma_0^2 + \sigma_u^2) = K_0\sigma_0^2$:

$$m_0 \sim N\left(\mu, K_0\sigma_0^2\right). \tag{6.8.3}$$

Note that $K_0\sigma_0^2 < \sigma_0^2$, so that $m_0$ has the same mean but a smaller variance than $\theta$.

> **[Note 19]**　In the special case in which random variables are jointly normally distributed, linear least-squares projections equal conditional expectations.

#### 6.8.1. Recursive formulation and solution

The worker seeks to maximize the expected present value of wages. We now proceed to solve the worker's problem by working backward. At stage 3, the worker knows $\theta$ and is confronted by the firm with an offer to work this period and forever more at a wage of $\theta$. We let $J(\theta)$ be the expected present value of wages of a worker at stage 3 who has a known match $\theta$ in hand and who behaves optimally. The worker who accepts the match this period receives $\theta$ this period and faces the same choice at the same $\theta$ next period. (The worker can quit next period, though it will turn out that the worker who does not quit this period never will.) Therefore, if the worker accepts the match, the value of match $\theta$ is given by $\theta + \beta J(\theta)$, where $\beta$ is the discount factor. The worker who rejects the match must be unemployed this period and must draw a new match next period. The expected present value of wages of a worker who was unemployed last period and who behaves optimally is $Q$. Therefore, the Bellman equation is $J(\theta) = \max\{\theta + \beta J(\theta), \beta Q\}$. This equation is graphed in Figure 6.8.1 and evidently has the solution

$$J\left(\theta\right) = \begin{cases}\theta + \beta J\left(\theta\right) = \frac{\theta}{1 - \beta} & \text{for } \theta \geq \overline{\theta} \\ \beta Q & \text{for } \theta \leq \overline{\theta}.\end{cases} \tag{6.8.4}$$

The optimal policy is a reservation wage policy: accept offers $\theta \geq \overline{\theta}$, and reject offers $\theta \leq \overline{\theta}$, where $\theta$ satisfies

$$\frac{\overline{\theta}}{1 - \beta} = \beta Q. \tag{6.8.5}$$

We now turn to the worker's decision in stage 2, given the decision rule in stage 3. In stage 2, the worker is confronted with a current wage offer $m_0 = E[\theta|(\theta + u)]$ and a conditional probability distribution function that we write as $\operatorname{Prob}\{\theta \leq s|\theta + u\} = F(s|m_0, \sigma_1^2)$. (Because the distribution is normal, it can be characterized by the two parameters $m_0, \sigma_1^2$.) We let $V(m_0)$ be the expected present value of wages of a worker at the second stage who has offer $m_0$ in hand and who behaves optimally. The worker who rejects the offer is unemployed this period and draws a new match parameter next period. The expected present value of this option is $\beta Q$. The worker who accepts the offer receives a wage of $m_0$ this period and a probability distribution of wages of $F(\theta'|m_0, \sigma_1^2)$ for next period. The expected present value of this option is $m_0 + \beta\int J(\theta')dF(\theta'|m_0, \sigma_1^2)$.

![Figure 6.8.1](../images/chapter6/fig6-8-1-value-function-stage3.png)

*Figure 6.8.1: The function $J(\theta) = \max\{\theta + \beta J(\theta), \beta Q\}$. The reservation wage in stage 3, $\overline{\theta}$, satisfies $\overline{\theta}/(1 - \beta) = \beta Q$.*

The Bellman equation for the second stage therefore becomes

$$V\left(m_0\right) = \max\left\{m_0 + \beta\int J\left(\theta'\right)dF\left(\theta'|m_0, \sigma_1^2\right), \beta Q\right\}. \tag{6.8.6}$$

Note that both $m_0$ and $\beta\int J(\theta')dF(\theta'|m_0, \sigma_1^2)$ are increasing in $m_0$, whereas $\beta Q$ is a constant. For this reason a reservation wage policy will be an optimal one. The functional equation evidently has the solution

$$V\left(m_0\right) = \begin{cases}m_0 + \beta\int J\left(\theta'\right)dF\left(\theta'|m_0, \sigma_1^2\right) & \text{for } m_0 \geq \overline{m}_0 \\ \beta Q & \text{for } m_0 \leq \overline{m}_0.\end{cases} \tag{6.8.7}$$

If we use equation (6.8.7), an implicit equation for the reservation wage $\overline{m}_0$ is then

$$V\left(\overline{m}_0\right) = \overline{m}_0 + \beta\int J\left(\theta'\right)dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) = \beta Q. \tag{6.8.8}$$

Using equations (6.8.8) and (6.8.4), we shall show that $\overline{m}_0 < \overline{\theta}$, so that the worker becomes choosier over time with the firm. This force makes wages rise with tenure.

Using equations (6.8.4) and (6.8.5) repeatedly in equation (6.8.8), we obtain

$$\begin{aligned} &\overline{m}_0 + \frac{\overline{\theta}}{1 - \beta}\int_{-\infty}^{\overline{\theta}} dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) + \frac{\beta}{1 - \beta}\int_{\overline{\theta}}^{\infty}\theta'dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) \\ &= \frac{\overline{\theta}}{1 - \beta} = \frac{\overline{\theta}}{1 - \beta}\int_{-\infty}^{\overline{\theta}} dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) \\ &\quad + \frac{\overline{\theta}}{1 - \beta}\int_{\overline{\theta}}^{\infty} dF\left(\theta'|\overline{m}_0, \sigma_1^2\right). \end{aligned}$$

Rearranging this equation, we get

$$\overline{\theta}\int_{-\infty}^{\overline{\theta}} dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) - \overline{m}_0 = \frac{1}{1 - \beta}\int_{\overline{\theta}}^{\infty}\left(\beta\theta' - \overline{\theta}\right)dF\left(\theta'|\overline{m}_0, \sigma_1^2\right). \tag{6.8.9}$$

Now note the identity

$$\overline{\theta} = \int_{-\infty}^{\overline{\theta}}\overline{\theta}dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) + \left(\frac{1}{1 - \beta} - \frac{\beta}{1 - \beta}\right)\int_{\overline{\theta}}^{\infty}\overline{\theta}dF\left(\theta'|\overline{m}_0, \sigma_1^2\right). \tag{6.8.10}$$

Adding equation (6.8.10) to (6.8.9) gives

$$\overline{\theta} - \overline{m}_0 = \frac{\beta}{1 - \beta}\int_{\overline{\theta}}^{\infty}\left(\theta' - \overline{\theta}\right)dF\left(\theta'|\overline{m}_0, \sigma_1^2\right). \tag{6.8.11}$$

The right side of equation (6.8.11) is positive. The left side is therefore also positive, so that we have established that

$$\overline{\theta} > \overline{m}_0. \tag{6.8.12}$$

Equation (6.8.11) resembles equation (6.3.3) and has a related interpretation. Given $\overline{\theta}$ and $\overline{m}_0$, the right side is the expected benefit of a match $\overline{m}_0$, namely, the expected present value of the match in the event that the match parameter eventually turns out to exceed the reservation match $\overline{\theta}$ so that the match endures. The left side is the one-period cost of temporarily staying in a match paying less than the eventual reservation match value $\overline{\theta}$: having remained unemployed for a period in order to have the privilege of drawing the match parameter $\theta$, the worker has made an investment to acquire this opportunity and must make a similar investment to acquire a new one. Having only the noisy observation of $(\theta + u)$ on $\theta$, the worker is willing to stay in matches $m_0$ with $\overline{m}_0 < m_0 < \overline{\theta}$ because it is worthwhile to speculate that the match is really better than it seems now and will seem next period.

Now turning briefly to stage 1, we have defined $Q$ as the predraw expected present value of wages of a worker who was unemployed last period and who is about to draw a match parameter and a noisy observation on it. Evidently, $Q$ is given by

$$Q = \int V\left(m_0\right)dG\left(m_0|\mu, K_0\sigma_0^2\right) \tag{6.8.13}$$

where $G(m_0|\mu, K_0\sigma_0^2)$ is the normal distribution with mean $\mu$ and variance $K_0\sigma_0^2$, which, as we saw before, is the distribution of $m_0$.

Collecting some of the equations, we see that the worker's optimal policy is determined by

$$J\left(\theta\right) = \begin{cases}\theta + \beta J\left(\theta\right) = \frac{\theta}{1 - \beta} & \text{for } \theta \geq \overline{\theta} \\ \beta Q & \text{for } \theta \leq \overline{\theta}\end{cases} \tag{6.8.14}$$

$$V\left(m_0\right) = \begin{cases}m_0 + \beta\int J\left(\theta'\right)dF\left(\theta'|m_0, \sigma_1^2\right) & \text{for } m_0 \geq \overline{m}_0 \\ \beta Q & \text{for } m_0 \leq \overline{m}_0\end{cases} \tag{6.8.15}$$

$$\overline{\theta} - \overline{m}_0 = \frac{\beta}{1 - \beta}\int_{\overline{\theta}}^{\infty}\left(\theta' - \overline{\theta}\right)dF\left(\theta'|\overline{m}_0, \sigma_1^2\right) \tag{6.8.16}$$

$$Q = \int V\left(m_0\right)dG\left(m_0|\mu, K_0\sigma_0^2\right). \tag{6.8.17}$$

To analyze formally the existence and uniqueness of a solution to these equations, one would proceed as follows. Use equations (6.8.14), (6.8.15), and (6.8.16) to write a single functional equation in $V$,

$$\begin{aligned} V\left(m_0\right) = \max\bigg\{&m_0 + \beta\int\max\left[\frac{\theta}{1 - \beta}\ ,\right. \\ &\left.\beta\int V\left(m_1'\right)dG\left(m_1'|\mu, K_0\sigma_0^2\right)\right]dF\left(\theta|m_0, \sigma_1^2\right), \\ &\beta\int V\left(m_1'\right)dG\left(m_1'|\mu, K_0\sigma_0^2\right)\bigg\}. \end{aligned}$$

The expression on the right defines an operator, $T$, mapping continuous functions $V$ into continuous functions $TV$. This functional equation can be expressed $V = TV$. The operator $T$ can be directly verified to satisfy the following two properties: (1) it is monotone, that is, $v(m) \geq z(m)$ for all $m$ implies $(Tv)(m) \geq (Tz)(m)$ for all $m$; (2) for all positive constants $c$, $T(v + c) \leq Tv + \beta c$. These are Blackwell's sufficient conditions for the functional equation $Tv = v$ to have a unique continuous solution. See Appendix A on functional analysis (see Technical Appendixes).

#### 6.8.2. Endogenous statistics

We now proceed to calculate probabilities and expectations of some interesting events and variables. The probability that a previously unemployed worker accepts an offer is given by

$$\operatorname{Prob}\{m_0 \geq \overline{m}_0\} = \int_{\overline{m}_0}^{\infty} dG\left(m_0|\mu, K_0\sigma_0^2\right).$$

The probability that a previously unemployed worker accepts an offer and then quits the second period is given by

$$\operatorname{Prob}\{(\theta \leq \overline{\theta}) \cap (m_0 \geq \overline{m}_0)\} = \int_{\overline{m}_0}^{\infty}\int_{-\infty}^{\overline{\theta}} dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right).$$

The probability that a previously unemployed worker accepts an offer the first period and also elects not to quit the second period is given by

$$\operatorname{Prob}\{(\theta \geq \overline{\theta}) \cap (m_0 \geq \overline{m})\} = \int_{\overline{m}_0}^{\infty}\int_{\overline{\theta}}^{\infty} dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right).$$

The mean wage of those employed the first period is given by

$$\overline{w}_1 = \frac{\int_{\overline{m}_0}^{\infty} m_0 dG\left(m_0|\mu, K_0\sigma_0^2\right)}{\int_{\overline{m}_0}^{\infty} dG\left(m_0|\mu, K_0\sigma_0^2\right)}, \tag{6.8.18}$$

whereas the mean wage of those workers who are in the second period of tenure is given by

$$\overline{w}_2 = \frac{\int_{\overline{m}_0}^{\infty}\int_{\overline{\theta}}^{\infty}\theta dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right)}{\int_{\overline{m}_0}^{\infty}\int_{\overline{\theta}}^{\infty} dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right)}. \tag{6.8.19}$$

We shall now prove that $\overline{w}_2 > \overline{w}_1$, so that wages rise with tenure. After substituting $m_0 = \int\theta dF(\theta|m_0, \sigma_1^2)$ into equation (6.8.18),

$$\begin{aligned} \overline{w}_1 &= \frac{\int_{\overline{m}_0}^{\infty}\int_{-\infty}^{\infty}\theta dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right)}{\int_{\overline{m}_0}^{\infty} dG\left(m_0|\mu, K_0\sigma_0^2\right)} \\ &= \frac{1}{\int_{\overline{m}_0}^{\infty} dG\left(m_0|\mu, K_0\sigma_0^2\right)}\bigg\{\int_{\overline{m}_0}^{\infty}\int_{-\infty}^{\overline{\theta}}\theta dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right) \\ &\quad + \overline{w}_2\int_{\overline{m}_0}^{\infty}\int_{\overline{\theta}}^{\infty} dF\left(\theta|m_0, \sigma_1^2\right)dG\left(m_0|\mu, K_0\sigma_0^2\right)\bigg\} \\ &< \frac{\int_{\overline{m}_0}^{\infty}\left\{\overline{\theta}F\left(\overline{\theta}|m_0, \sigma_1^2\right) + \overline{w}_2\left[1 - F\left(\overline{\theta}|m_0, \sigma_1^2\right)\right]\right\}dG\left(m_0|\mu, K_0\sigma_0^2\right)}{\int_{\overline{m}_0}^{\infty} dG\left(m_0|\mu, K_0\sigma_0^2\right)} \\ &< \overline{w}_2. \end{aligned}$$

It is quite intuitive that the mean wage of those workers who are in the second period of tenure must exceed the mean wage of all employed in the first period. The former group is a subset of the latter group where workers with low productivities, $\theta < \overline{\theta}$, have left. Since the mean wages are equal to the true average productivity in each group, it follows that $\overline{w}_2 > \overline{w}_1$.

The model thus implies that “wages rise with tenure,” both in the sense that mean wages rise with tenure and in the sense that $\overline{\theta} > \overline{m}_0$, which asserts that the lower bound on second-period wages exceeds the lower bound on first-period wages. That wages rise with tenure was observation 1 that Jovanovic sought to explain.

Jovanovic's model also explains observation 2, that quits are negatively correlated with tenure. The model implies that quits occur between the first and second periods of tenure. Having decided to stay for two periods, the worker never quits.

The model also accounts for observation 3, namely, that the probability of a subsequent quit is negatively correlated with the current wage rate. The probability of a subsequent quit is given by

$$\operatorname{Prob}\{\theta' < \overline{\theta}|m_0\} = F\left(\overline{\theta}|m_0, \sigma_1^2\right),$$

which is evidently negatively correlated with $m_0$, the first-period wage. Thus, the model explains each observation that Jovanovic sought to interpret. In the version of the model that we have studied, a worker eventually becomes permanently matched with probability 1. If we were studying a population of such workers of fixed size, all workers would eventually be absorbed into the state of being permanently matched. To provide a mechanism for replenishing the stock of unmatched workers, one could combine Jovanovic's model with the “firing” model in section 6.3.5. By letting matches $\theta$ “go bad” with probability $\lambda$ each period, one could presumably modify Jovanovic's model to get the implication that, with a fixed population of workers, a fraction would remain unmatched each period because of the dissolution of previously acceptable matches.

### 6.9. A longer horizon version of Jovanovic's model

Here we consider a $T + 1$ period version of Jovanovic's model, in which learning about the quality of the match continues for $T$ periods before the quality of the match is revealed by “nature.” (Jovanovic assumed that $T = \infty$.) We use the recursive projection technique (the Kalman filter) of chapter 2 to handle the firm's and worker's sequential learning. The prediction of the true match quality can then easily be updated with each additional noisy observation.

A firm-worker pair jointly draws a match parameter $\theta$ at the start of the match, which we call the beginning of period 0. The value $\theta$ is revealed to the pair only at the beginning of the $(T + 1)$th period of the match. After $\theta$ is drawn but before the match is consummated, the firm-worker pair observes $y_0 = \theta + u_0$, where $u_0$ is random noise. At the beginning of each period of the match, the worker-firm pair draws another noisy observation $y_t = \theta + u_t$ on the match parameter $\theta$. The worker then decides whether or not to continue the match for the additional period. Let $y^t = \{y_0, \ldots, y_t\}$ be the firm's and worker's information set at time $t$. We assume that $\theta$ and $u_t$ are independently distributed random variables with $\theta \sim \mathcal{N}(\mu, \Sigma_0)$ and $u_t \sim \mathcal{N}(0, \sigma_u^2)$. For $t \geq 0$ define $m_t = E[\theta|y^t]$ and $m_{-1} = \mu$. The conditional means $m_t$ and variances $E(\theta - m_t)^2 = \Sigma_{t+1}$ can be computed with the Kalman filter via the formulas from chapter 2:

$$m_t = \left(1 - K_t\right)m_{t-1} + K_t y_t \tag{6.9.1a}$$

$$K_t = \frac{\Sigma_t}{\Sigma_t + R} \tag{6.9.1b}$$

$$\Sigma_{t+1} = \frac{\Sigma_t R}{\Sigma_t + R}, \tag{6.9.1c}$$

where $R = \sigma_u^2$ and $\Sigma_0$ is the unconditional variance of $\theta$. The recursions are to be initiated from $m_{-1} = \mu$, and given $\Sigma_0$.

Using the formulas from chapter 2, we have that conditional on $y^t$, $m_{t+1} \sim \mathcal{N}(m_t, K_{t+1}\Sigma_{t+1})$ and $\theta \sim \mathcal{N}(m_t, \Sigma_{t+1})$ where $\Sigma_0$ is the unconditional variance of $\theta$.

#### 6.9.1. The Bellman equations

For $t \geq 0$, let $v_t(m_t)$ be the value of the worker's problem at the beginning of period $t$ for a worker who optimally estimates that the match value is $m_t$ after having observed $y^t$. At the start of period $T + 1$, we suppose that the value of the match is revealed without error. Thus, at time $T$, $\theta \sim \mathcal{N}(m_T, \Sigma_{T+1})$. The firm-worker pair estimates $\theta$ by $m_t$ for $t = 0, \ldots, T$, and by $\theta$ for $t \geq T + 1$. Then the following functional equations characterize the solution of the problem:

$$v_{T+1}\left(\theta\right) = \max\left\{\frac{\theta}{1 - \beta}, \beta Q\right\}, \tag{6.9.2}$$

$$v_T\left(m\right) = \max\left\{m + \beta\int v_{T+1}\left(\theta\right)dF\left(\theta|m, \Sigma_{T+1}\right), \beta Q\right\}, \tag{6.9.3}$$

$$\begin{aligned} &v_t\left(m\right) = \max\left\{m + \beta\int v_{t+1}\left(m'\right)dF\left(m'|m, K_{t+1}\Sigma_{t+1}\right), \beta Q\right\}, \\ &\qquad t = 0, \ldots, T - 1, \tag{6.9.4} \end{aligned}$$

$$Q = \int v_0\left(m\right)dF\left(m|\mu, K_0\Sigma_0\right), \tag{6.9.5}$$

with $K_t$ and $\Sigma_t$ from the Kalman filter. Starting from $v_{T+1}$ and reasoning backward, it is evident that the worker's optimal policy is to set reservation wages $\overline{m}_t$, $t = 0, \ldots, T$ that satisfy

$$\begin{aligned} &\overline{m}_{T+1} = \overline{\theta} = \beta\left(1 - \beta\right)Q, \\ &\overline{m}_T + \beta\int v_{T+1}\left(\theta\right)dF\left(\theta|\overline{m}_T, \Sigma_{T+1}\right) = \beta Q, \tag{6.9.6} \\ &\overline{m}_t + \beta\int v_{t+1}\left(m'\right)dF\left(m'|\overline{m}_t, K_{t+1}\Sigma_{t+1}\right) = \beta Q, \quad t = 1, \ldots, T - 1. \end{aligned}$$

To compute a solution to the worker's problem, we can define a mapping from $Q$ into itself, with the property that a fixed point of the mapping is the optimal value of $Q$. Here is an algorithm:

**a.**　Guess a value of $Q$, say $Q^i$ with $i = 1$.

**b.**　Given $Q^i$, compute sequentially the value functions in equations (6.9.2) through (6.9.4). Let the solutions be denoted $v_{T+1}^i(\theta)$ and $v_t^i(m)$ for $t = 0, \ldots, T$.

**c.**　Given $v_1^i(m)$, evaluate equation (6.9.5) and call the solution $\tilde Q^i$.

**d.**　For a fixed “relaxation parameter” $g \in (0, 1)$, compute a new guess of $Q$ from

$$Q^{i+1} = gQ^i + \left(1 - g\right)\tilde Q^i.$$

**e.**　Iterate on this scheme to convergence.

We now turn to the case where the true $\theta$ is never revealed by nature, that is, $T = \infty$. Note that $(\Sigma_{t+1})^{-1} = (\sigma_u^2)^{-1} + (\Sigma_t)^{-1}$, so $\Sigma_{t+1} < \Sigma_t$ and $\Sigma_{t+1} \rightarrow 0$ as $t \rightarrow \infty$. In other words, the accuracy of the prediction of $\theta$ becomes arbitrarily good as the information set $y^t$ becomes large. Consequently, the firm and worker eventually learn the true $\theta$, and the value function “at infinity” becomes

$$v_{\infty}\left(\theta\right) = \max\left\{\frac{\theta}{1 - \beta}, \beta Q\right\},$$

and the Bellman equation for any finite tenure $t$ is given by equation (6.9.4), and $Q$ in equation (6.9.5) is the value of an unemployed worker. The optimal policy is a reservation wage $\overline{m}_t$, one for each tenure $t$. In fact, in the absence of a final date $T + 1$ when $\theta$ is revealed by nature, the solution is actually a time-invariant policy function $\overline{m}(\sigma_t^2)$ with an acceptance and a rejection region in the space of $(m, \sigma^2)$.

To compute a numerical solution when $T = \infty$, we would still have to rely on the procedure that we have outlined based on the assumption of some finite date when the true $\theta$ is revealed, say in period $\hat T + 1$. The idea is to choose a sufficiently large $\hat T$ so that the conditional variance of $\theta$ at time $\hat T$, $\sigma_{\hat T}^2$, is close to zero. We then examine the approximation that $\sigma_{T+1}^2$ is equal to zero. That is, equations (6.9.2) and (6.9.3) are used to truncate an otherwise infinite series of value functions.

### 6.10. Concluding remarks

The situations analyzed in this chapter are ones in which a currently unemployed worker rationally chooses to refuse an offer to work, preferring to remain unemployed today in exchange for better prospects tomorrow. The worker is voluntarily unemployed in one sense, having chosen to reject the current draw from the distribution of offers. In this model, the activity of unemployment is an investment incurred to improve the situation faced in the future. A theory in which unemployment is voluntary permits an analysis of the forces impinging on the choice to remain unemployed. Thus we can study the response of the worker's decision rule to changes in the distribution of offers, the rate of unemployment compensation, the number of offers per period, and so on.

Chapter 23 studies the optimal design of unemployment compensation. That issue is a trivial one in the present chapter with risk-neutral agents and no externalities. Here the government should avoid any policy that affects the workers' decision rules since it would harm efficiency, and the first-best way of pursuing distributional goals is through lump-sum transfers. In contrast, chapter 23 assumes risk-averse agents and incomplete insurance markets, which together with information asymmetries, make for an intricate contract design problem in the provision of unemployment insurance.

Chapter 29 presents various equilibrium models of search and matching. We study workers searching for jobs in an island model, workers and firms forming matches in a model with a “matching function,” and how a medium of exchange can overcome the problem of “double coincidence of wants” in a search model of money.

## A. More numerical dynamic programming

This appendix describes two more examples using the numerical methods of chapter 4.

#### 6.A.1. Example 4: search

An unemployed worker wants to maximize $E_0\sum_{t=0}^{\infty}\beta^t y_t$ where $y_t = w$ if the worker is employed at wage $w$, $y_t = 0$ if the worker is unemployed, and $\beta \in (0, 1)$. Each period an unemployed worker draws a positive wage from a discrete-state Markov chain with transition matrix $P$. Thus, wage offers evolve according to a Markov process with transition probabilities given by

$$P\left(i, j\right) = \operatorname{Prob}\left(w_{t+1} = \tilde w_j|w_t = \tilde w_i\right).$$

Once he accepts an offer, the worker works forever at the accepted wage. There is no firing or quitting. Let $v$ be an $(n \times 1)$ vector of values $v_i$ representing the optimal value of the problem for a worker who has offer $w_i$, $i = 1, \ldots, n$ in hand and who behaves optimally. The Bellman equation is

$$v_i = \max_{\text{accept,reject}}\left\{\frac{w_i}{1 - \beta}, \beta\sum_{j=1}^{n} P_{ij}v_j\right\}$$

or

$$v = \max\{\tilde w/(1 - \beta), \beta Pv\}.$$

Here $\tilde w$ is an $(n \times 1)$ vector of possible wage values. This matrix equation can be solved using the numerical procedures described earlier. The optimal policy depends on the structure of the Markov chain $P$. Under restrictions on $P$ making $w$ positively serially correlated, the optimal policy has the following reservation wage form: there is a $\overline{w}$ such that the worker should accept an offer $w$ if $w \geq \overline{w}$.
