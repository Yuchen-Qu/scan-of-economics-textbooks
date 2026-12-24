---
title: "Chapter 23 Optimal Unemployment Insurance"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1026-1036"
printed_pages: "987-997"
transcribed: "2026-12-24"
---

## Chapter 23 Optimal Unemployment Insurance

### 23.1. History-dependent unemployment insurance

This chapter applies the recursive contract machinery studied in chapters 21, 22, and 24 in contexts that are simple enough that we can go a long way toward computing optimal contracts by hand. The contracts encode history dependence by mapping an initial promised value and a random time $t$ observation into a time $t$ consumption allocation and a continuation value to bring into next period. We use recursive contracts to study good ways of providing consumption insurance when incentive problems come from the insurance authority's inability to observe the effort that an unemployed person exerts searching for a job. We begin by studying a setup of Shavell and Weiss (1979) and Hopenhayn and Nicolini (1997) that focuses on a single isolated spell of unemployment followed by permanent employment. Later we take up settings of Wang and Williamson (1996) and Zhao (2001) with alternating spells of employment and unemployment in which the planner has limited information about a worker's effort while he is on the job, in addition to not observing his search effort while he is unemployed. Here history dependence manifests itself in an optimal contract with intertemporal tie-ins across these spells. Zhao uses her model to rationalize unemployment compensation that replaces a fraction of a worker's earnings on his or her previous job.

### 23.2. A one-spell model

This section describes a model of optimal unemployment compensation along the lines of Shavell and Weiss (1979) and Hopenhayn and Nicolini (1997). We shall use the techniques of Hopenhayn and Nicolini to analyze a model closer to Shavell and Weiss's. An unemployed worker orders stochastic processes of consumption and search effort $\{c_t,a_t\}_{t=0}^\infty$ according to

$$E\sum_{t=0}^{\infty}\beta^t[u(c_t)-a_t] \tag{23.2.1}$$

where $\beta\in(0,1)$ and $u(c)$ is strictly increasing, twice differentiable, and strictly concave. We assume that $u(0)$ is well defined. We require that $c_t\ge 0$ and $a_t\ge 0$. All jobs are alike and pay wage $w>0$ units of the consumption good each period forever. An unemployed worker searches with effort $a$ and with probability $p(a)$ receives a permanent job at the beginning of the next period. Once a worker has found a job, he is beyond the grasp of the unemployment insurance agency.[1] Furthermore, $a=0$ when the worker is employed. The probability of finding a job is $p(a)$ where $p$ is an increasing and strictly concave and twice differentiable function of $a$, satisfying $p(a)\in[0,1]$ for $a\ge 0$, $p(0)=0$. The consumption good is nonstorable. The unemployed worker has no savings and cannot borrow or lend. The insurance agency is the unemployed worker's only source of consumption smoothing over time and across states.

> **[Note 1]**　This is Shavell and Weiss's assumption, but not Hopenhayn and Nicolini's. Hopenhayn and Nicolini allow the unemployment insurance agency to impose history-dependent taxes on previously unemployed workers. Since there is no incentive problem after the worker has found a job, it is optimal for the agency to provide an employed worker with a constant level of consumption, and hence, the agency imposes a permanent per-period history-dependent tax on a previously unemployed worker. See exercise 23.2.

#### 23.2.1. The autarky problem

As a benchmark, we first study the fate of the unemployed worker who has no access to unemployment insurance. Because employment is an absorbing state for the worker, we work backward from that state. Let $V^e$ be the expected sum of discounted one-period utilities of an employed worker. Once the worker is employed, $a=0$, making his period utility be $u(c)-a=u(w)$ forever. Therefore,

$$V^e=\frac{u(w)}{(1-\beta)}. \tag{23.2.2}$$

Now let $V^u$ be the expected present value of utility for an unemployed worker who chooses the current period pair $(c,a)$ optimally. The Bellman equation for $V^u$ is

$$V^u=\max_{a\ge 0}\big\{u(0)-a+\beta[p(a)V^e+(1-p(a))V^u]\big\}. \tag{23.2.3}$$

The first-order condition for this problem is

$$\beta p'(a)[V^e-V^u]\le 1, \tag{23.2.4}$$

with equality if $a>0$. Since there is no state variable in this infinite horizon problem, there is a time-invariant optimal search intensity $a$ and an associated value of being unemployed $V^u$. Let $V_{\mathrm{aut}}=V^u$ denote the solution of Bellman equation (23.2.3).

Equations (23.2.3) and (23.2.4) form the basis for an iterative algorithm for computing $V^u=V_{\mathrm{aut}}$. Let $V_j^u$ be the estimate of $V_{\mathrm{aut}}$ at the $j$th iteration. Use this value in equation (23.2.4) and solve for an estimate of effort $a_j$. Use this value in a version of equation (23.2.3) with $V_j^u$ on the right side to compute $V_{j+1}^u$. Iterate to convergence.

#### 23.2.2. Unemployment insurance with full information

As another benchmark, we study the provision of insurance with full information. An insurance agency can observe and control the unemployed person's consumption and search effort. The agency wants to design an unemployment insurance contract to give the unemployed worker expected discounted utility $V>V_{\mathrm{aut}}$. The planner wants to deliver value $V$ in the most efficient way, meaning the way that minimizes expected discounted cost, using $\beta$ as the discount factor. We formulate the optimal insurance problem recursively. Let $C(V)$ be the expected discounted cost of giving the worker expected discounted utility $V$. The cost function is strictly convex because a higher $V$ implies a lower marginal utility of the worker; that is, additional expected “utils” can be awarded to the worker only at an increasing marginal cost in terms of the consumption good. Given $V$, the planner assigns first-period pair $(c,a)$ and promised continuation value $V^u$, should the worker be unlucky and not find a job; $(c,a,V^u)$ will all be chosen to be functions of $V$ and to satisfy the Bellman equation

$$C(V)=\min_{c,a,V^u}\big\{c+\beta[1-p(a)]C(V^u)\big\}, \tag{23.2.5}$$

where the minimization is subject to the promise-keeping constraint

$$V\le u(c)-a+\beta\{p(a)V^e+[1-p(a)]V^u\}. \tag{23.2.6}$$

Here $V^e$ is given by equation (23.2.2), which reflects the assumption that once the worker is employed, he is beyond the reach of the unemployment insurance agency. The right side of Bellman equation (23.2.5) is attained by policy functions $c=c(V)$, $a=a(V)$, and $V^u=V^u(V)$. The promise-keeping constraint, equation (23.2.6), asserts that the 3-tuple $(c,a,V^u)$ attains at least $V$. Let $\theta$ be the Lagrange multiplier on constraint (23.2.6). At an interior solution, the first-order conditions with respect to $c$, $a$, and $V^u$, respectively, are

$$\theta=\frac{1}{u'(c)}, \tag{23.2.7a}$$

$$C(V^u)=\theta\left[\frac{1}{\beta p'(a)}-(V^e-V^u)\right], \tag{23.2.7b}$$

$$C'(V^u)=\theta. \tag{23.2.7c}$$

The envelope condition $C'(V)=\theta$ and equation (23.2.7c) imply that $C'(V^u)=C'(V)$. Strict convexity of $C$ then implies that $V^u=V$. Applied repeatedly over time, $V^u=V$ makes the continuation value remain constant during the entire spell of unemployment. Equation (23.2.7a) determines $c$, and equation (23.2.7b) determines $a$, both as functions of the promised $V$. That $V^u=V$ then implies that $c$ and $a$ are held constant during the unemployment spell. Thus, the unemployed worker's consumption $c$ and search effort $a$ are both “fully smoothed” during the unemployment spell. But the worker's consumption is not smoothed across states of employment and unemployment unless $V=V^e$.

#### 23.2.3. The incentive problem

The preceding efficient insurance scheme requires that the insurance agency control both $c$ and $a$. It will not do for the insurance agency simply to announce $c$ and then allow the worker to choose $a$. Here is why. The agency delivers a value $V^u$ higher than the autarky value $V_{\mathrm{aut}}$ by doing two things. It *increases* the unemployed worker's consumption $c$ and *decreases* his search effort $a$. But the prescribed search effort is *higher* than what the worker would choose if he were to be guaranteed consumption level $c$ while he remains unemployed. This follows from equations (23.2.7a) and (23.2.7b) and the fact that the insurance scheme is costly, $C(V^u)>0$, which imply $[\beta p'(a)]^{-1}>(V^e-V^u)$. But look at the worker's first-order condition (23.2.4) under autarky. It implies that if search effort $a>0$, then $[\beta p'(a)]^{-1}=[V^e-V^u]$, which is inconsistent with the preceding inequality $[\beta p'(a)]^{-1}>(V^e-V^u)$ that prevails when $a>0$ under the social insurance arrangement. If he were free to choose $a$, the worker would therefore want to fulfill (23.2.4), either at equality so long as $a>0$, or by setting $a=0$ otherwise. Starting from the $a$ associated with the social insurance scheme, he would establish the desired equality in (23.2.4) by *lowering* $a$, thereby decreasing the term $[\beta p'(a)]^{-1}$ (which also lowers $(V^e-V^u)$ when the value of being unemployed $V^u$ increases). If an equality can be established before $a$ reaches zero, this would be the worker's preferred search effort; otherwise the worker would find it optimal to accept the insurance payment, set $a=0$, and never work again. Thus, since the worker does not take the cost of the insurance scheme into account, he would choose a search effort below the socially optimal one. The efficient contract exploits the agency's ability to control *both* the unemployed worker's consumption *and* his search effort.

#### 23.2.4. Unemployment insurance with asymmetric information

Following Shavell and Weiss (1979) and Hopenhayn and Nicolini (1997), now assume that the unemployment insurance agency cannot observe or enforce $a$, though it can observe and control $c$. The worker is free to choose $a$, which puts expression (23.2.4), the worker's first-order condition under autarky, back in the picture.[2] Given any contract, the individual will choose search effort according to the first-order condition (23.2.4). This fact leads the insurance agency to design the unemployment insurance contract to respect this restriction. Thus, the recursive contract design problem is now to minimize the right side of equation (23.2.5) subject to expression (23.2.6) and the incentive constraint (23.2.4).

> **[Note 2]**　We are assuming that the worker's best response to the unemployment insurance arrangement is completely characterized by the first-order condition (23.2.4), an instance of the so-called “first-order” approach to incentive problems.

Since the restrictions (23.2.4) and (23.2.6) are not linear and generally do not define a convex set, it becomes difficult to provide conditions under which the solution to the dynamic programming problem results in a convex function $C(V)$. As discussed in Appendix A of chapter 21, this complication can be handled by convexifying the constraint set through the introduction of lotteries. However, a common finding is that optimal plans do not involve lotteries, because convexity of the constraint set is a sufficient but not necessary condition for convexity of the cost function. Following Hopenhayn and Nicolini (1997), we therefore proceed under the assumption that $C(V)$ is strictly convex in order to characterize the optimal solution.

Let $\eta$ be the multiplier on constraint (23.2.4), while $\theta$ continues to denote the multiplier on constraint (23.2.6). But now we replace the weak inequality in (23.2.6) by an equality. The unemployment insurance agency cannot award a higher utility than $V$ because that might violate an incentive-compatibility constraint for exerting the proper search effort in earlier periods. At an interior solution, the first-order conditions with respect to $c$, $a$, and $V^u$, respectively, are[3]

> **[Note 3]**　Hopenhayn and Nicolini let the insurance agency also choose $V^e$, the continuation value from $V$, if the worker finds a job. This approach reflects their assumption that the agency can tax a previously unemployed worker after he becomes employed. See exercise 23.2.

$$\theta=\frac{1}{u'(c)}, \tag{23.2.8a}$$

$$C(V^u)=\theta\left[\frac{1}{\beta p'(a)}-(V^e-V^u)\right]-\eta\frac{p''(a)}{p'(a)}(V^e-V^u), \tag{23.2.8b}$$

$$C'(V^u)=\theta-\eta\frac{p'(a)}{1-p(a)}, \tag{23.2.8c}$$

where the second equality in equation (23.2.8b) follows from strict equality of the incentive constraint (23.2.4) when $a>0$. As long as the insurance scheme is associated with costs, so that $C(V^u)>0$, first-order condition (23.2.8b) implies that the multiplier $\eta$ is strictly positive. The first-order condition (23.2.8c) and the envelope condition $C'(V)=\theta$ together allow us to conclude that $C'(V^u)<C'(V)$. Convexity of $C$ then implies that $V^u<V$. After we have also used equation (23.2.8a), it follows that in order to provide the proper incentives, the consumption of the unemployed worker must decrease as the duration of the unemployment spell lengthens. It also follows from (23.2.4) at equality that search effort $a$ rises as $V^u$ falls, i.e., it rises with the duration of unemployment.

The duration dependence of benefits is designed to provide incentives to search. To see this, from (23.2.8c), notice how the conclusion that consumption falls with the duration of unemployment depends on the assumption that more search effort raises the prospect of finding a job, i.e., that $p'(a)>0$. If $p'(a)=0$, then (23.2.8c) and the strict convexity of $C$ imply that $V^u=V$. Thus, when $p'(a)=0$, there is no reason for the planner to make consumption fall with the duration of unemployment.

#### 23.2.5. Computed example

For parameters chosen by Hopenhayn and Nicolini, Figure 23.2.1 displays the replacement ratio $c/w$ as a function of the duration of the unemployment spell.[4] This schedule was computed by finding the optimal policy functions

$$V_{t+1}^u=f(V_t^u)$$

$$c_t=g(V_t^u).$$

> **[Note 4]**　This figure was computed using the Matlab programs hugo.m, hugo1a.m, hugofoc1.m, valhugo.m. These are available in the subdirectory hugo, which contains a readme file. These programs were composed by various members of Economics 233 at Stanford in 1998, especially Eva Nagypal, Laura Veldkamp, and Chao Wei.

![Figure 23.2.1](../images/chapter23/fig23-2-1-replacement-effort-duration.png)

*Figure 23.2.1: Top panel: replacement ratio $c/w$ as a function of duration of unemployment in the Shavell-Weiss model. Bottom panel: effort $a$ as a function of duration.*

and iterating on them, starting from some initial $V_0^u>V_{\mathrm{aut}}$, where $V_{\mathrm{aut}}$ is the autarky level for an unemployed worker. Notice how the replacement ratio declines with duration. Figure 23.2.1 sets $V_0^u$ at 16,942, a number that has to be interpreted in the context of Hopenhayn and Nicolini's parameter settings.

We computed these numbers using the parametric version studied by Hopenhayn and Nicolini.[5] Hopenhayn and Nicolini chose parameterizations and parameters as follows: They interpreted one period as one week, which led them to set $\beta=.999$. They took $u(c)=\frac{c^{(1-\sigma)}}{1-\sigma}$ and set $\sigma=.5$. They set the wage $w=100$ and specified the hazard function to be $p(a)=1-\exp(-ra)$, with $r$ chosen to give a hazard rate $p(a^*)=.1$, where $a^*$ is the optimal search effort under autarky. To compute the numbers in Figure 23.2.1 we used these same settings.

> **[Note 5]**　In section 4.7.3, we described a computational strategy of iterating to convergence on the Bellman equation (23.2.5), subject to expressions (23.2.6) at equality, and (23.2.4).

#### 23.2.6. Computational details

Exercise 23.1 asks the reader to solve the Bellman equation numerically. In doing so, it is useful to note that there are natural lower and upper bounds to the set of continuation values $V^u$. The lower bound is the expected lifetime utility in autarky, $V_{\mathrm{aut}}$. To compute the upper bound, represent condition (23.2.4) as

$$V^u\ge V^e-[\beta p'(a)]^{-1},$$

with equality if $a>0$. If there is zero search effort, then $V^u\ge V^e-[\beta p'(0)]^{-1}$. Therefore, to rule out zero search effort we require

$$V^u<V^e-[\beta p'(0)]^{-1}.$$

(Remember that $p''(a)<0$.) This step gives our upper bound for $V^u$.

To formulate the Bellman equation numerically, we suggest using the constraints to eliminate $c$ and $a$ as choice variables, thereby reducing the Bellman equation to a minimization over the one choice variable $V^u$. First express the promise-keeping constraint (23.2.6) as $u(c)=V+a-\beta\{p(a)V^e+[1-p(a)]V^u\}$. That is, consumption is equal to

$$c=u^{-1}(V+a-\beta[p(a)V^e+(1-p(a))V^u]). \tag{23.2.9}$$

Similarly, solving the inequality (23.2.4) for $a$ and using the assumed functional form for $p(a)$ leads to

$$a=\max\left\{0,\frac{\log[r\beta(V^e-V^u)]}{r}\right\}. \tag{23.2.10}$$

Formulas (23.2.9) and (23.2.10) express $(c,a)$ as functions of $V$ and the continuation value $V^u$. Using these functions allows us to write the Bellman equation in $C(V)$ as

$$C(V)=\min_{V^u}\{c+\beta[1-p(a)]C(V^u)\} \tag{23.2.11}$$

where $c$ and $a$ are given by equations (23.2.9) and (23.2.10).

#### 23.2.7. Interpretations

The substantial downward slope in the replacement ratio in Figure 23.2.1 comes entirely from the incentive constraints facing the planner. We saw earlier that without private information, the planner would smooth consumption over the unemployment spell by keeping the replacement ratio constant. In the situation depicted in Figure 23.2.1, the planner can't observe the worker's search effort and therefore makes the replacement ratio fall and search effort rise as the duration of unemployment increases, especially early in an unemployment spell. There is a “carrot-and-stick” aspect to the replacement rate and search effort schedules: the “carrot” occurs in the forms of high compensation and low search effort early in an unemployment spell. The “stick” occurs in the low compensation and high effort later in the spell. We shall see this carrot-and-stick feature in some of the credible government policies analyzed in chapters 24, 25, and 26.

The planner offers declining benefits and asks for increased search effort as the duration of an unemployment spell rises in order to provide unemployed workers with proper incentives, not to punish an unlucky worker who has been unemployed for a long time. The planner believes that a worker who has been unemployed a long time is unlucky, not that he has done anything wrong (i.e., not lived up to the contract). Indeed, the contract is designed to induce the unemployed workers to search in the way the planner expects. The falling consumption and rising search effort of the unlucky ones with long unemployment spells are simply the prices that have to be paid for the common good of providing proper incentives.

#### 23.2.8. Extension: an on-the-job tax

Hopenhayn and Nicolini allow the planner to tax the worker *after* he becomes employed, and they let the tax depend on the duration of unemployment. Giving the planner this additional instrument substantially decreases the rate at which the replacement ratio falls during a spell of unemployment. Instead, the planner makes use of a more powerful tool: a *permanent* bonus or tax after the worker becomes employed. Because it endures, this tax or bonus is especially potent when the discount factor is high. In exercise 23.2, we ask the reader to set up the functional equation for Hopenhayn and Nicolini's model.

#### 23.2.9. Extension: intermittent unemployment spells

In Hopenhayn and Nicolini's model, employment is an absorbing state and there are no incentive problems after a job is found. There are not multiple spells of unemployment. Wang and Williamson (1996) built a model in which there can be multiple unemployment spells, and in which there is also an incentive problem on the job. As in Hopenhayn and Nicolini's model, search effort affects the probability of finding a job. In addition, while on a job, effort affects the probability that the job ends and that the worker becomes unemployed again. Each job pays the same wage. In Wang and Williamson's setup, the promised value keeps track of the duration and number of spells of employment as well as of the number and duration of spells of unemployment. One contract transcends employment and unemployment.
