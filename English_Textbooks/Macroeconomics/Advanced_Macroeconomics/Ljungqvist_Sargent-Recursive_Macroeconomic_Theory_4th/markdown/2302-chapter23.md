---
title: "Chapter 23 Optimal Unemployment Insurance"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1036-1049"
printed_pages: "997-1010"
transcribed: "2026-12-24"
---

### 23.3. A multiple-spell model with lifetime contracts

Rui Zhao (2001) modifies and extends features of Wang and Williamson's model. In her model, effort on the job affects output as well as the probability that the job will end. In Zhao's model, jobs randomly end, recurrently returning a worker to the state of unemployment. The probability that a job ends depends directly or indirectly on the effort that workers expend on the job. A planner observes the worker's output and employment status, but never his effort, and wants to insure the worker. Using recursive methods, Zhao designs a history-dependent assignment of unemployment benefits, if unemployed, and wages, if employed, that balance a planner's desire to insure the worker with the need to provide incentives to supply effort in work and search. The planner uses history dependence to tie compensation while unemployed (or employed) to earlier outcomes that partially inform the planner about the workers' efforts while employed (or unemployed). These intertemporal tie-ins give rise to what Zhao interprets broadly as a “replacement rate” feature that we seem to observe in unemployment compensation systems.

#### 23.3.1. The setup

In a special case of Zhao's model, there are two effort levels. Where $a\in\{a_L,a_H\}$ is a worker's effort and $\bar y_i>\bar y_{i-1}$, an employed worker produces $y_t\in[\bar y_1,\ldots,\bar y_n]$ with probability

$$\mathrm{Prob}(y_t=\bar y_i)=p(\bar y_i;a).$$

Zhao assumes:

**Assumption 1:** $p(\bar y_i;a)$ satisfies the monotone likelihood ratio property: $\frac{p(\bar y_i;a_H)}{p(\bar y_i;a_L)}$ increases as $\bar y_i$ increases.

At the end of each period, jobs end with probability $\pi_{eu}$. Zhao embraces one of two alternative assumptions about the job separation rate $\pi_{eu}$, allowing it to depend on either current output $y$ or current work effort $a$. She assumes:

**Assumption 2:** Either $\pi_{eu}(y)$ decreases with $y$ or $\pi_{eu}(a)$ decreases with $a$.

Unemployed workers produce nothing and search for a job subject to the following assumption about the job finding rate $\pi_{ue}(a)$:

**Assumption 3:** $\pi_{ue}(a)$ increases with $a$.

The worker's one-period utility function is $U(c,a)=u(c)-\phi(a)$ where $u(\cdot)$ is continuously differentiable, strictly increasing and strictly concave, and $\phi(a)$ is continuous, strictly increasing, and strictly convex. The worker orders random $\{c_t,a_t\}_{t=0}^\infty$ sequences according to

$$E\sum_{t=0}^{\infty}\beta^t U(c_t,a_t),\quad \beta\in(0,1). \tag{23.3.1}$$

We shall regard a planner as being a coalition of firms united with an unemployment insurance agency. The planner is risk neutral and can borrow and lend at a constant risk-free gross one-period interest rate of $R=\beta^{-1}$.

Let the worker's employment state be $s_t\in S=\{e,u\}$ where $e$ denotes employed, $u$ unemployed. The worker's output at $t$ is

$$z_t=\begin{cases}0&\text{if }s_t=u,\\ y_t&\text{if }s_t=e.\end{cases}$$

For $t\geq 1$, the time $t$ component of the publicly observed information is

$$x_t=(z_{t-1},s_t),$$

and $x_0=s_0$. At time $t$, the planner observes the history $x^t$ and the worker observes $(x^t,a^t)$.

The transition probability for $x_{t+1}\equiv(z_t,s_{t+1})$ can be factored as follows:

$$\pi(x_{t+1}|s_t,a_t)=\pi_z(z_t;s_t,a_t)\pi_s(s_{t+1};z_t,s_t,a_t) \tag{23.3.2}$$

where $\pi_z$ is the distribution of output conditioned on the state and the action, and $\pi_s$ encodes the transition probabilities of employment status conditional on output, current employment status, and effort. In particular, Zhao assumes that

$$\begin{aligned}\pi_s(u;0,u,a)&=1-\pi_{ue}(a)\\\pi_s(e;0,u,a)&=\pi_{ue}(a)\\\pi_s(u;y,e,a)&=\pi_{eu}(y,a)\\\pi_s(e;y,e,a)&=1-\pi_{eu}(y,a).\end{aligned} \tag{23.3.3}$$

#### 23.3.2. A recursive lifetime contract

Consider a worker with beginning-of-period employment status $s$ and promised value $v$. For given $(v,s)$, let $w(z,s')$ be the continuation value of promised utility (23.3.1) for next period when today's output is $z$ and tomorrow's employment state is $s'$. At the beginning of next period, $(z,s')$ will be the labor market outcome most recently observed by the planner. Let $W=\{W_s\}_{s\in\{u,e\}}$ be two compact sets of continuation values, one set for $s=u$ and another for $s=e$. For each $(v,s)$, a recursive contract specifies a recommended effort level $a$ today, an output-contingent consumption level $c(z)$ today, and continuation values $w(z,s')$ to be used to reset $v$ tomorrow.

For each $(v,s)$, the contract $(a,c(z),w(z,s'))$ must satisfy:

$$\sum_z\pi_z(z;s,a)\left(u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,a)w(z,s')\right)-\phi(a)=v \tag{23.3.4}$$

and

$$\begin{aligned}\sum_z\pi_z(z;s,a)\left(u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,a)w(z,s')\right)-\phi(a)\geq\\\sum_z\pi_z(z;s,\tilde a)\left(u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,\tilde a)w(z,s')\right)-\phi(\tilde a)\quad\forall\tilde a.\end{aligned} \tag{23.3.5}$$

Constraint (23.3.4) entails *promise keeping*, while (23.3.5) are the incentive-compatibility or “effort-inducing” constraints. In addition, a contract has to satisfy $\underline c\leq c(z)\leq\bar c$ for all $z$ and $w(z,s')\in W_{s'}$ for all $(z,s')$. A contract is said to be *incentive compatible* if it satisfies the incentive compatibility constraints (23.3.5).[6]

**Definition:** A recursive contract $(a,c(z),w(z,s'))$ is said to be *feasible with respect to $W$* for a given $(v,s)$ pair if it is incentive compatible in state $s$, delivers promised value $v$, and $w(z,s')\in W_{s'}$ for all $(z,s')$.

Let $C(v,s)$ be the minimum cost to the planner of delivering promised value $v$ to a worker in employment state $s$. We can represent the Bellman equation for $C(v,s)$ in terms of the following two-part optimization:

$$\Psi(v,s,a)=\min_{c(z),w(z,s')}\left\{\sum_z\pi_z(z;s,a)\left(-z+c(z)+\beta\sum_{s'}\pi_s(s';z,s,a)C(w(z,s'),s')\right)\right\} \tag{23.3.6a}$$

subject to constraints (23.3.4) and (23.3.5), and

$$C(v,s)=\min_{a\in[a_L,a_H]}\Psi(v,s,a). \tag{23.3.6b}$$

The function $\Psi(v,s,a)$ assumes that the worker exerts effort level $a$. Later, we shall typically assume that parameters are such that $C(v,s)=\Psi(v,s,a_H)$, so that the planner finds it optimal always to induce high effort. Put a Lagrange multiplier $\lambda(v,s,a)$ on the promise-keeping constraint (23.3.4) and another multiplier $\nu(v,s,a)$ on the effort-inducing constraint (23.3.5) given $a$, and form the Lagrangian:

$$\begin{aligned}L=&\sum_z\pi_z(z;s,a)\Bigg\{-z+c(z)+\beta\sum_{s'}\pi_s(s';z,s,a)C(w(z,s'),s')\\&-\lambda(v,s,a)\left[u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,a)w(z,s')-\phi(a)-v\right]\\&-\nu(v,s,a)\left[u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,a)w(z,s')-\phi(a)\right.\\&\left.-\frac{\pi_z(z;s,\tilde a)}{\pi_z(z;s,a)}\left(u(c(z))+\beta\sum_{s'}\pi_s(s';z,s,\tilde a)w(z,s')-\phi(\tilde a)\right)\right]\Bigg\},\end{aligned}$$

where $\tilde a\in\{a_L,a_H\}$ and $\tilde a\neq a$. First-order conditions for $c(z)$ and $w(z,s')$, respectively, are

$$\frac{1}{u'(c(z))}=\lambda(v,s,a)+\nu(v,s,a)\left(1-\frac{\pi_z(z;s,\tilde a)}{\pi_z(z;s,a)}\right) \tag{23.3.7a}$$

$$C_v(w(z,s'),s')=\lambda(v,s,a)+\nu(v,s,a)\left[1-\frac{\pi_z(z;s,\tilde a)}{\pi_z(z;s,a)}\frac{\pi_s(s';s,z,\tilde a)}{\pi_s(s';z,s,a)}\right]. \tag{23.3.7b}$$

The envelope conditions are

$$\Psi_v(v,s,a)=\lambda(v,s,a) \tag{23.3.8a}$$

$$C_v(v,s)=\Psi_v(v,s,a^*) \tag{23.3.8b}$$

where $a^*$ is the planner's optimal choice of $a$.

To deduce the dynamics of compensation, Zhao's strategy is to study the first-order conditions (23.3.7) and envelope conditions (23.3.8) under two cases, $s=u$ and $s=e$.

#### 23.3.3. Compensation dynamics when unemployed

In the unemployed state ($s=u$), the first-order conditions become

$$\frac{1}{u'(c)}=\lambda(v,u,a) \tag{23.3.9a}$$

$$C_v(w(0,e),u)=\lambda(v,u,a)+\nu(v,u,a)\left[1-\frac{1-\pi_{ue}(\tilde a)}{1-\pi_{ue}(a)}\right] \tag{23.3.9b}$$

$$C_v(w(0,e),e)=\lambda(v,u,a)+\nu(v,u,a)\left[1-\frac{\pi_{ue}(\tilde a)}{\pi_{ue}(a)}\right]. \tag{23.3.9c}$$

The effort-inducing constraint (23.3.5) can be rearranged to become

$$\beta(\pi_{ue}(a)-\pi_{ue}(\tilde a))(w(0,e)-w(0,u))\geq\phi(a)-\phi(\tilde a).$$

Like Hopenhayn and Nicolini, Zhao describes how compensation and effort depend on the duration of unemployment:

**Proposition:** To induce high search effort, unemployment benefits must *fall* over an unemployment spell.

**Proof:** When search effort is high, the effort-inducing constraint binds. By assumption 3,

$$\frac{1-\pi_{ue}(a_L)}{1-\pi_{ue}(a_H)}>1>\frac{\pi_{ue}(a_L)}{\pi_{ue}(a_H)}.$$

These inequalities and the first-order condition (23.3.9) then imply

$$C_v(w(0,e),e)>\Psi_v(v,u,a_H)>C_v(w(0,u),u). \tag{23.3.10}$$

Let $c_u(t),v_u(t)$, respectively, be consumption and the continuation value for an unemployed worker. Equations (23.3.9) and the envelope conditions imply

$$\frac{1}{u'(c_u(t))}=\Psi_v(v_u(t),u,a_H)>C_v(v_u(t+1),u)=\frac{1}{u'(c_u(t+1))}. \tag{23.3.11}$$

Concavity of $u$ then implies that $c_u(t)>c_u(t+1)$. In addition, notice that

$$C_v(w(0,u),u)-C_v(v,u)=\nu(v,u,a_H)\left(1-\frac{1-\pi_{ue}(a_L)}{1-\pi_{ue}(a_H)}\right), \tag{23.3.12}$$

which follows from the first-order conditions (23.3.9) and the envelope conditions. Equation (23.3.12) implies that continuation values fall with the duration of unemployment. ■

#### 23.3.4. Compensation dynamics while employed

When the worker is employed, for each promised value $v$, the contract specifies output-contingent consumption and continuation values $a\ c(y),w(y,s')$. When $s=e$, the first-order conditions (23.3.7) become

$$\frac{1}{u'(c(y))}=\lambda(v,e,a)+\nu(v,e,a)\left(1-\frac{p(y;\tilde a)}{p(y;a)}\right) \tag{23.3.13a}$$

$$C_v(w(y,u),u)=\lambda(v,e,a)+\nu(v,e,a)\left(1-\frac{p(y;\tilde a)}{p(y;a)}\frac{\pi_{eu}(y,\tilde a)}{\pi_{eu}(y,a)}\right) \tag{23.3.13b}$$

$$C_v(w(y,e),e)=\lambda(v,e,a)+\nu(v,e,a)\left(1-\frac{p(y;\tilde a)}{p(y;a)}\frac{1-\pi_{eu}(y,\tilde a)}{1-\pi_{eu}(y,a)}\right). \tag{23.3.13b}$$

Zhao uses these first-order conditions to characterize how compensation depends on output:

**Proposition:** To induce high work effort, wages and continuation values increase with current output.

**Proof:** For any $y>\tilde y$, let $d=\frac{p(\tilde y;a_L)}{p(\tilde y;a_H)}-\frac{p(y;a_L)}{p(y;a_H)}$. Assumption 1 about $p(y;a)$ implies that $d>0$. The first-order conditions (23.3.13) imply that

$$\frac{1}{u'(c(y))}-\frac{1}{u'(c(\tilde y))}=\nu(v,e,a)d>0, \tag{23.3.14a}$$

$$C_v(w(y,u),u)-C_v(w(\tilde y,u),u)\propto\nu(v,e,a)d>0, \tag{23.3.14b}$$

$$C_v(w(y,e),e)-C_v(w(\tilde y,e),e)\propto\nu(v,e,a)d>0. \tag{23.3.14c}$$

Concavity of $u$ and convexity of $C$ give the result. ■

In the following proposition, Zhao shows how continuation values at the start of unemployment spells should depend on the history of the worker's outcomes during previous employment and unemployment spells.

**Proposition:** If the job separation rate depends on current output, then the replacement rate immediately after a worker loses a job is 100%. If the job separation rate depends on work effort, then the replacement rate is less than 100%.

**Proof:** If the job separation rate depends on *output*, the first-order conditions (23.3.13) imply

$$\frac{1}{u'(c(y))}=C_v(w(y,u),u)=C_v(w(y,e),e)). \tag{23.3.15}$$

This is because $\pi_{eu}(y,\tilde a)=\pi_{eu}(y,a)$ when the job separation rate depends on output. Let $c_e(t),c_u(t)$ be consumption of employed and unemployed workers, and let $v_e(t),v_u(t)$ be the assigned promised values at $t$. Then

$$\frac{1}{u'(c_e(t))}=C_v(v_{u,t+1},u)=\frac{1}{c_u(t+1)}$$

where the first equality follows from (23.3.15) and the second from the envelope condition. If the job separation rate depends on *work effort*, then the first-order conditions (23.3.13) imply

$$\frac{1}{u'(c(y))}-C_v(w(y,u),u)=\nu(v,e,a)\frac{p(y;a_L)}{p(y;a_H)}\left(\frac{\pi_{eu}(a_L)}{\pi_{eu}(a_H)}-1\right). \tag{23.3.16}$$

Assumption 2 implies that the right side of (23.3.16) is positive, which implies that $\frac{1}{u'(c_e(t))}>C_v(v_u(t+1),u)=\frac{1}{u'(c_u(t+1))}$. ■

#### 23.3.5. Summary

A worker in Zhao's model enters a lifetime contract that makes compensation respond to the history of outputs on the current and past jobs, as well as on the durations of all previous spells of unemployment.[7] Her model has the outcome that compensation at the beginning of an unemployment spell varies directly with the compensation attained on the previous job. This aspect of her model offers a possible explanation for why unemployment insurance systems often feature a “replacement rate” that gives more unemployment insurance payments to workers who had higher wages in their prior jobs.

### 23.4. Concluding remarks

The models that we have studied in this chapter isolate the worker from capital markets so that the worker cannot transfer consumption across time or states except by adhering to the contract offered by the planner. If the worker in the models of this chapter were allowed to save or issue a risk-free asset bearing a gross one-period rate of return approaching $\beta^{-1}$, it would interfere substantially with the planner's ability to provide incentives by manipulating the worker's continuation value in response to observed current outcomes. In particular, forces identical to those analyzed in the Cole and Kocherlakota setup that we analyzed at length in chapter 21 would circumscribe the planner's ability to supply insurance. In the context of unemployment insurance models like that of this chapter, this point has been studied in detail in papers by Ivan Werning (2002) and Kocherlakota (2004).

Pavoni and Violante (2007) substantially extended models like those in this chapter to perform positive and normative analysis of a sequence of government programs that try efficiently to provide insurance, training, and proper incentives for unemployed and undertrained workers to reenter employment.

## Exercises

#### *Exercise 23.1* **Optimal unemployment compensation**

**a.**　Write a program to compute the autarky solution, and use it to reproduce Hopenhayn and Nicolini's calibration of $r$, as described in text.

**b.**　Use your calibration from part a. Write a program to compute the optimum value function $C(V)$ for the insurance design problem with incomplete information. Use the program to form versions of Hopenhayn and Nicolini's table 1, column 4 for three different initial values of $V$, chosen by you to belong to the set $(V_{\mathrm{aut}},V^e)$.

#### *Exercise 23.2* **Taxation after employment**

Show how the functional equation (23.2.5), (23.2.6) would be modified if the planner were permitted to tax workers after they became employed.

#### *Exercise 23.3* **Optimal unemployment compensation with unobservable wage offers**

Consider an unemployed person with preferences given by

$$E\sum_{t=0}^{\infty}\beta^t u(c_t),$$

where $\beta\in(0,1)$ is a subjective discount factor, $c_t\geq 0$ is consumption at time $t$, and the utility function $u(c)$ is strictly increasing, twice differentiable, and strictly concave. Each period the worker draws one offer $w$ from a uniform wage distribution on the domain $[w_L,w_H]$ with $0\leq w_L<w_H<\infty$. Let the cumulative density function be denoted $F(x)=\mathrm{Prob}\{w\leq x\}$, and denote its density by $f$, which is constant on the domain $[w_L,w_H]$. After the worker has accepted a wage offer $w$, he receives the wage $w$ per period forever. He is then beyond the grasp of the unemployment insurance agency. During the unemployment spell, any consumption smoothing has to be done through the unemployment insurance agency because the worker holds no assets and cannot borrow or lend.

**a.**　Characterize the worker's optimal reservation wage when he is entitled to a time-invariant unemployment compensation $b$ of indefinite duration.

**b.**　Characterize the optimal unemployment compensation scheme under full information. That is, we assume that the insurance agency can observe and control the unemployed worker's consumption and reservation wage.

**c.**　Characterize the optimal unemployment compensation scheme under asymmetric information where the insurance agency cannot observe wage offers, though it can observe and control the unemployed worker's consumption. Discuss the optimal time profile of the unemployed worker's consumption level.

#### *Exercise 23.4* **Full unemployment insurance**

An unemployed worker orders stochastic processes of consumption, search effort $\{c_t,a_t\}_{t=0}^\infty$ according to

$$E\sum_{t=0}^{\infty}\beta^t[u(c_t)-a_t]$$

where $\beta\in(0,1)$ and $u(c)$ is strictly increasing, twice differentiable, and strictly concave. It is required that $c_t\geq 0$ and $a_t\geq 0$. All jobs are alike and pay wage $w>0$ units of the consumption good each period forever. After a worker has found a job, the unemployment insurance agency can tax the employed worker at a rate $\tau$ consumption goods per period. The unemployment agency can make $\tau$ depend on the worker's unemployment history. The probability of finding a job is $p(a)$, where $p$ is an increasing and strictly concave and twice differentiable function of $a$, satisfying $p(a)\in[0,1]$ for $a\geq 0$, $p(0)=0$. The consumption good is nonstorable. The unemployed person cannot borrow or lend and holds no assets. If the unemployed worker is to do any consumption smoothing, it has to be through the unemployment insurance agency. The insurance agency can observe the worker's search effort and can control his consumption. An employed worker's consumption is $w-\tau$ per period.

**a.**　Let $V_{\mathrm{aut}}$ be the value of an unemployed worker's expected discounted utility when he has no access to unemployment insurance. An unemployment insurance agency wants to insure unemployed workers and to deliver expected discounted utility $V>V_{\mathrm{aut}}$ at minimum expected discounted cost $C(V)$. The insurance agency also uses the discount factor $\beta$. The insurance agency controls $c,a,\tau$, where $c$ is consumption of an unemployed worker. The worker pays the tax $\tau$ only after he becomes employed. Formulate the Bellman equation for $C(V)$.

#### *Exercise 23.5* **Two effort levels**

An unemployment insurance agency wants to insure unemployed workers in the most efficient way. An unemployed worker receives no income and chooses a sequence of search intensities $a_t\in\{0,a\}$ to maximize the utility functional

$$(1)\qquad E_0\sum_{t=0}^{\infty}\beta^t\{u(c_t)-a_t\},\quad \beta\in(0,1)$$

where $u(c)$ is an increasing, strictly concave, and twice continuously differentiable function of consumption of a single good. There are two values of the search intensity, 0 and $a$. The probability of finding a job at the beginning of period $t+1$ is

$$(2)\qquad \pi(a_t)=\begin{cases}\pi(a),&\text{if }a_t=a;\\ \pi(0)<\pi(a),&\text{if }a_t=0,\end{cases}$$

where we assume that $a>0$. Note that the worker exerts search effort in period $t$ and possibly receives a job at the beginning of period $t+1$. Once the worker finds a job, he receives a fixed wage $w$ forever, sets $a=0$, and has continuation utility $V^e=\frac{u(w)}{1-\beta}$. The consumption good is not storable and workers can neither borrow nor lend. The unemployment agency can borrow and lend at a constant one-period risk-free gross interest rate of $R=\beta^{-1}$. The unemployment agency cannot observe the worker's effort level.

**Subproblem A**

**a.**　Let $V$ be the value of (1) that the unemployment agency has promised an unemployed worker at the start of a period (before he has made his search decision). Let $C(V)$ be the minimum cost to the unemployment insurance agency of delivering promised value $V$. Assume that the unemployment insurance agency wants the unemployed worker to set $a_t=a$ for as long as he is unemployed (i.e., it wants to promote high search effort). Formulate a Bellman equation for $C(V)$, being careful to specify any promise-keeping and incentive constraints. (Assume that there are no participation constraints: the unemployed worker must participate in the program.)

**b.**　Show that if the incentive constraint binds, then the unemployment agency offers the worker benefits that decline as the duration of unemployment grows.

**c.**　Now alter assumption (2) so that $\pi(a)=\pi(0)$. Do benefits still decline with increases in the duration of unemployment? Explain.

**Subproblem B**

**d.**　Now assume that the unemployment insurance agency can tax the worker after he has found a job, so that his continuation utility upon entering a state of employment is $\frac{u(w-\tau)}{1-\beta}$, where $\tau$ is a tax that is permitted to depend on the duration of the unemployment spell. Defining $V$ as above, formulate the Bellman equation for $C(V)$.

**e.**　Show how the tax $\tau$ responds to the duration of unemployment.

#### *Exercise 23.6* **Partially observed search effort**

Consider the following modification of a model of Hopenhayn and Nicolini. An insurance agency wants to insure an infinitely lived unemployed worker against the risk that he will not find a job. With probability $p(a)$, an unemployed worker who searches with effort $a$ this period will find a job that earns wage $w$ in consumption units per period. That job will start next period, last forever, and the worker will never quit it. With probability $1-p(a)$ he will find himself unemployed again at the beginning of next period. We assume that $p(a)$ is an increasing and strictly concave and twice differentiable function of $a$ with $p(a)\in[0,1]$ for $a\geq 0$ and $p(0)=0$. The insurance agency is the worker's only source of consumption (there is no storage or saving available to the worker). The worker values consumption according to a twice continuously differentiable and strictly concave utility function $u(c)$ where $u(0)$ is finite. While unemployed, the worker's utility is $u(c)-a$; when he is employed it is $u(w)$ (no effort $a$ need be applied when he is working).

With exogenous probability $d\in(0,1)$ the insurance agency observes the search effort of a worker who searched last period but did not find a job. With probability $1-d$, the insurance agency does not observe the last-period search intensity of an unemployed worker who was not successful in finding a job period.

Let $V$ be the expected discounted utility of an unemployed worker who is searching for work this period. Let $C(V)$ be the minimum cost to the unemployment insurance agency of delivering $V$ to the unemployed worker.

**a.**　Formulate a Bellman equation for $C(V)$.

**b.**　Get as far as you can in analyzing how the unemployment compensation contract offered to the worker depends on the duration of unemployment and the history of observed search efforts that are detected by the UI agency.

*Hint:* you might want to allow the continuation value when unemployed to depend on last period's search effort when it is observed.

> **[Note 6]**　We assume two-sided commitment to the contract and therefore ignore the participation constraints that Zhao imposes on the contract. She requires that continuation values $w(z,s')$ be at least as great as the autarky values $V_{s',\mathrm{aut}}$ for each $(z,s')$.

> **[Note 7]**　We have analyzed a version of Zhao's model in which the worker is committed to obey the contract. Zhao incorporates an enforcement problem in her model by allowing the worker to accept an outside option each period.
