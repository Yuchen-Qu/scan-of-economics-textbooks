---
title: "Chapter 25 Credible Government Policies: II"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1107–1121"
printed_pages: "1068–1082"
transcribed: "2026-12-24"
---

![Figure 25.3.2](../images/chapter25/fig25-3-2-theta-policy.png)

*Figure 25.3.2: $\theta_{t+1}$ as function of $\theta_t$ together with initial condition $\theta_0$ and fixed point $\theta^*$ under Ramsey plan.*

![Figure 25.3.3](../images/chapter25/fig25-3-3-policy-functions.png)

*Figure 25.3.3: Policy functions showing $\theta'$, $m$, $h$ and $x$ as functions of $\theta$.*

![Figure 25.3.4](../images/chapter25/fig25-3-4-time-series.png)

*Figure 25.3.4: Time series of $\theta$, $m$, $h$, $x$ under Ramsey plan.*

### 25.4. Chang's formulation

This section describes Chang's (1998) way of formulating competitive equilibria, the set $\Omega$ of marginal utilities associated with continuation competitive equilibria, and a Ramsey plan.

#### 25.4.1. Competitive equilibrium

DEFINITION: A *government policy* is a pair of sequences $(\vec{h},\vec{x})$ where $h_t\in\Pi\ \forall t\ge 0$. A *price system* is a nonnegative value of money sequence $\vec{q}$. An *allocation* is a triple of nonnegative sequences $(\vec{c},\vec{m},\vec{y})$.

It is required that time $t$ components $(m_t,x_t,h_t)\in E$.

DEFINITION: Given $M_{-1}$, a government policy $(\vec{h},\vec{x})$, price system $\vec{q}$, and allocation $(\vec{c},\vec{m},\vec{y})$ are said to be a *competitive equilibrium* if

i. $m_t=q_tM_t$ and $y_t=f(x_t)$.
ii. The government budget constraint (25.2.4) is satisfied.
iii. Given $\vec{q},\vec{x},\vec{y}$, $(\vec{c},\vec{m})$ solves the household's problem.

### 25.5. Inventory of key objects

Chang constructs the following objects.

1. A *set* $\Omega$ *of initial marginal utilities of money* $\theta_0$.

Let $\Omega$ denote the set of initial promised marginal utilities of money $\theta_0$ associated with competitive equilibria. Chang exploits the fact that a competitive equilibrium consists of a first period outcome $(h_0,m_0,x_0)$ and a continuation competitive equilibrium with marginal utility of money $\theta_1\in\Omega$.

2. *Competitive equilibria that have a recursive representation.*

A competitive equilibrium with a recursive representation consists of an initial $\theta_0$ and a four-tuple of functions $(h,m,x,\Psi)$ mapping $\theta$ into this period's $(h,m,x)$ and next period's $\theta$, respectively.[5] A competitive equilibrium starts from a four-tuple $(x_0,h_0,m_0,\theta_1)$ such that $(x_0,h_0,m_0)\in E$, $\theta_1\in\Omega$, and restrictions (25.2.4) and (25.2.8) are satisfied at $t=0$. Thereafter it can be represented recursively by iterating on

$$h_t=h(\theta_t)$$

$$m_t=m(\theta_t)$$

$$x_t=x(\theta_t) \tag{25.5.1}$$

$$\theta_{t+1}=\Psi(\theta_t)$$

starting from $\theta_1$ The range and domain of $\Psi(\cdot)$ are both $\Omega$.

3. *A recursive representation of a Ramsey plan.*

A recursive representation of a Ramsey plan is a recursive competitive equilibrium $\theta_0,(h,m,x,\Psi)$ that, among all recursive competitive equilibria, maximizes $\sum_{t=0}^\infty \beta^t[u(c_t)+v(q_tM_t)]$. The Ramsey planner chooses $\theta_0,(h,m,x,\Psi)$ from among the set of recursive competitive equilibria at time 0. Iterations on the function $\Psi$ determine subsequent $\theta_t$'s that summarize the aspects of the continuation competitive equilibria that influence the household's decisions. At time 0, the Ramsey planner commits to this implied sequence $\{\theta_t\}_{t=0}^\infty$ and therefore to an associated sequence of continuation competitive equilibria.[6]

4. *A credible government policy with a recursive representation.*

Here there is no time 0 Ramsey planner. Instead there is a sequence of government decision makers. The time $t$ decision maker chooses time $t$ government actions after forecasting what future government decision makers will do. Let $w=\sum_{t=0}^\infty \beta^t[u(c_t)+v(q_tM_t)]$ be a value associated with a particular competitive equilibrium. A recursive representation of a credible government policy is a pair of initial conditions $(w_0,\theta_0)$ and a five-tuple of functions[7]

$$h(w_t,\theta_t),m(h_t,w_t,\theta_t),x(h_t,w_t,\theta_t),\chi(h_t,w_t,\theta_t),\Psi(h_t,w_t,\theta_t)$$

mapping $w_t,\theta_t$ and in some cases $h_t$ into $\hat{h}_t,m_t,x_t,w_{t+1}$, and $\theta_{t+1}$, respectively. Starting from initial condition $(w_0,\theta_0)$, a credible government policy can be constructed by iterating on these functions in the following order that respects the within-period timing:

$$\hat{h}_t=h(w_t,\theta_t)$$

$$m_t=m(h_t,w_t,\theta_t)$$

$$x_t=x(h_t,w_t,\theta_t) \tag{25.5.2}$$

$$w_{t+1}=\chi(h_t,w_t,\theta_t)$$

$$\theta_{t+1}=\Psi(h_t,w_t,\theta_t).$$

Here it is to be understood that $\hat{h}_t$ is the action that the government policy instructs the government to take, while $h_t$ possibly not equal to $\hat{h}_t$ is some other action that the government is free to take at time $t$. The plan is called credible if it is in the time $t$ government's interest to execute it. Credibility requires that the plan be such that for all possible choices of $h_t$ that are consistent with competitive equilibria,

$$u(f(x(\hat{h}_t,w_t,\theta_t)))+v(m(\hat{h}_t,w_t,\theta_t))+\beta\chi(\hat{h}_t,w_t,\theta_t)$$

$$\ge u(f(x(h_t,w_t,\theta_t)))+v(m(h_t,w_t,\theta_t))+\beta\chi(h_t,w_t,\theta_t),$$

so that at each instance and circumstance of choice, a government attains a weakly higher lifetime utility for the consumer with continuation value $w_{t+1}=\Psi(h_t,w_t,\theta_t)$ by adhering to the plan and confirming the associated time $t$ action $\hat{h}_t$ that the public had expected earlier.[8]

Please note the subtle change in arguments of the functions used to represent a competitive equilibrium and a Ramsey plan, on the one hand, and a credible government plan, on the other hand. The extra arguments appearing in the functions used to represent a credible plan come from allowing the government to contemplate disappointing the private sector's expectation about its time $t$ choice $\hat{h}_t$. A credible plan induces the government to confirm the private sector's expectation. The recursive representation of the plan uses the evolution of the continuation value $w$ to deter the government from disappointing the private sector's expectations.

Technically, both the Ramsey plan and the credible plan incorporate history dependence. For the Ramsey plan, this is encoded in the dynamics of the state variable $\theta_t$, a promised marginal utility that the Ramsey plan delivers to the private sector. For a credible government plan, the evolution of the two-dimensional state vector $(w_t,\theta_t)$ encodes history dependence.

### 25.6. Analysis

A competitive equilibrium is a triple of sequences $(\vec{m},\vec{x},\vec{h})\in E^\infty$.

DEFINITION: $CE=\{(\vec{m},\vec{x},\vec{h})\in E^\infty$ such that (25.2.4), (25.2.5), and (25.2.6) are satisfied.$\}$

$CE$ is not empty because there exists a competitive equilibrium with $h_t=1$ for all $t\ge 1$, namely, an equilibrium with a constant money supply and constant price level. Chang establishes that $CE$ is also compact. Chang makes the following key observation that combines ideas of APS with insights of Kydland and Prescott (1980).

PROPOSITION: A continuation of a competitive equilibrium is a competitive equilibrium. That is, $(\vec{m},\vec{x},\vec{h})\in CE$ implies that $(\vec{m}_t,\vec{x}_t,\vec{h}_t)\in CE\ \forall t\ge 1$.

RAMSEY PROBLEM:

$$\max_{(\vec{m},\vec{x},\vec{h})\in E^\infty}\sum_{t=0}^\infty \beta^t[u(c_t)+v(m_t)]$$

subject to (25.2.4), (25.2.5), and (25.2.6). Evidently, associated with any competitive equilibrium $(m_0,x_0)$ is an implied value of $\theta_0=u'(f(x_0))(m_0+x_0)$.

To bring out a recursive structure inherent in the Ramsey problem, Chang defines the set

$$\Omega=\{\theta\in\mathbb{R}\text{ such that }\theta=u'(f(x_0))(m_0+x_0)\text{ for some }(\vec{m},\vec{x},\vec{h})\in CE\}.$$

Equation (25.2.6) inherits from the household's Euler equation for money holdings the property that the value of $m_0$ consistent with the representative household's choices depends on $(\vec{h}_1,\vec{m}_1)$. This dependence is captured by making $\Omega$ be the set of first period values of $\theta_0$ satisfying $\theta_0=u'(f(x_0))(m_0+x_0)$ for first period component $(m_0,h_0)$ of competitive equilibrium sequences $(\vec{m},\vec{x},\vec{h})$. Chang establishes that $\Omega$ is a nonempty and compact subset of $\mathbb{R}_+$.

Next Chang advances:

DEFINITION: $\Gamma(\theta)=\{(\vec{m},\vec{x},\vec{h})\in CE|\theta=u'(f(x_0))(m_0+x_0)\}$.

Thus, $\Gamma(\theta)$ is the set of competitive equilibrium sequences $(\vec{m},\vec{x},\vec{h})$ whose first period components $(m_0,h_0)$ deliver the prescribed value $\theta$ for first period marginal utility.

If we knew the sets $\Omega,\Gamma(\theta)$, we could use the following version of the two-subproblem approach described in section 25.3 to find the value of the Ramsey outcome to the representative household.

1. Find the indirect value function $w(\theta)$ defined as

$$w(\theta)=\max_{(\vec{m},\vec{x},\vec{h})\in\Gamma(\theta)}\sum_{t=0}^\infty \beta^t[u(f(x_t))+v(m_t)].$$

2. Compute the value of the Ramsey outcome by solving $\max_{\theta\in\Omega}w(\theta)$.

Chang states

PROPOSITION: $w(\theta)$ satisfies the Bellman equation

$$w(\theta)=\max_{x,m,h,\theta'}\{u(f(x))+v(m)+\beta w(\theta')\} \tag{25.6.1}$$

where the maximization is subject to

$$(m,x,h)\in E\text{ and }\theta'\in\Omega \tag{25.6.2}$$

$$\theta=u'(f(x))(m+x) \tag{25.6.3}$$

$$-x=m(1-h) \tag{25.6.4}$$

$$m\cdot[u'(f(x))-v'(m)]\le \beta\theta',\quad =\text{ if }m<\bar{m}. \tag{25.6.5}$$

Note that the proposition relies on knowing the set $\Omega$. To find $\Omega$, Chang uses a method reminiscent of chapter 24's APS iteration to convergence on an operator $B$ that maps continuation values into values. We want an operator that maps a continuation $\theta$ into a current $\theta$. Chang lets $Q$ be a nonempty, bounded subset of $\mathbb{R}$. Elements of the set $Q$ are candidates for continuation marginal utilities. Chang defines an operator

$$B(Q)=\{\theta\in\mathbb{R}:\text{ there is }(m,x,h,\theta')\in E\times Q\text{ such that}$$

$$(25.6.3),\ (25.6.4),\text{ and }(25.6.5)\text{ hold}\}$$

Thus, $B(Q)$ is the set of first period $\theta$'s attainable with $(m,x,h)\in E$ and some $\theta'\in Q$.

PROPOSITION:

i. $Q\subset B(Q)$ implies $B(Q)\subset\Omega$. ('self-generation')
ii. $\Omega=B(\Omega)$. ('factorization')

The proposition characterizes $\Omega$ as the largest fixed point of $B$. It is easy to establish that $B(Q)$ is a monotone operator. This property allows Chang to compute $\Omega$ as the limit of iterations on $B$ provided that iterations begin from a sufficiently large initial set.

#### 25.6.1. Notation

Let $\vec{h}^t=(h_0,h_1,\ldots,h_t)$ denote a history of inverse money creation rates with time $t$ component $h_t\in\Pi$. A *government strategy* $\sigma=\{\sigma_t\}_{t=0}^\infty$ is a $\sigma_0\in\Pi$ and for $t\ge 1$ a sequence of functions $\sigma_t:\Pi^{t-1}\to\Pi$. Chang restricts the government's choice of strategies to the following space:

$$CE_\pi=\{\vec{h}\in\Pi^\infty:\text{ there is some }(\vec{m},\vec{x})\text{ such that }(\vec{m},\vec{x},\vec{h})\in CE\}.$$

In words, $CE_\pi$ is the set of money growth sequences consistent with the existence of competitive equilibria. Chang observes that $CE_\pi$ is nonempty and compact.

DEFINITION: $\sigma$ is said to be *admissible* if for all $t\ge 1$ and after any history $\vec{h}^{t-1}$, the continuation $\vec{h}_t$ implied by $\sigma$ belongs to $CE_\pi$.

Admissibility of $\sigma$ means that anticipated policy choices associated with $\sigma$ are consistent with the existence of competitive equilibria after each possible subsequent history. After any history $\vec{h}^{t-1}$, admissibility restricts the government's choice in period $t$ to the set

$$CE_\pi^0=\{h\in\Pi:\text{ there is }\vec{h}\in CE_\pi\text{ with }h=h_0\}.$$

In words, $CE_\pi^0$ is the set of all first period money growth rates $h=h_0$, each of which is consistent with the existence of a sequence of money growth rates $\vec{h}$ starting from $h_0$ in the initial period and for which a competitive equilibrium exists.

REMARK: $CE_\pi^0=\{h\in\Pi:\text{ there is }(m,\theta')\in[0,\bar{m}]\times\Omega\text{ such that }mu'[f((h-1)m)-v'(m)]\le \beta\theta'\text{ with equality if }m<\bar{m}.\}$

DEFINITION: An *allocation rule* is a sequence of functions $\vec{\alpha}=\{\alpha_t\}_{t=0}^\infty$ such that $\alpha_t:\Pi^t\to[0,\bar{m}]\times X$.

Thus, the time $t$ component of $\alpha_t(h^t)$ is a pair of functions $(m_t(h^t),x_t(h^t))$.

DEFINITION: Given an admissible government strategy $\sigma$, an allocation rule $\alpha$ is called *competitive* if given any history $\vec{h}^{t-1}$ and $h_t\in CE_\pi^0$, the continuations of $\sigma$ and $\alpha$ after $(\vec{h}^{t-1},h_t)$ induce a competitive equilibrium sequence.

#### 25.6.2. An operator

At this point it is convenient to introduce an operator $D$ that can be used to compute a Ramsey plan. For computing a Ramsey plan, this operator is wasteful because it works with a state vector that is bigger than necessary. We introduce operator $D$ because it helps to prepare the way for Chang's operator $\tilde{D}(Z)$ that we shall define in section 25.7. It is also useful because a fixed point of the operator $D(Z)$ is a good guess for an initial set from which to initiate iterations on Chang's set-to-set operator $\tilde{D}(Z)$.

Let $S$ be the set of all pairs $(w,\theta)$ of competitive equilibrium values and associated initial marginal utilities. Let $W$ be a bounded set of values in $\mathbb{R}$.

Let $Z$ be a nonempty subset of $W\times\Omega$ and think of using pairs $(w',\theta')$ drawn from $Z$ as candidate continuation value, $\theta$ pairs. Define the operator

$$D(Z)=\{(w,\theta):\text{ there is }h\in CE_\pi^0$$

and a four-tuple $(m(h),x(h),w'(h),\theta'(h))\in[0,\bar{m}]\times X\times Z$

such that

$$w=u(f(x(h)))+v(m(h))+\beta w'(h) \tag{25.6.6}$$

$$\theta=u'(f(x(h)))(m(h)+x(h)) \tag{25.6.7}$$

$$x(h)=m(h)(h-1) \tag{25.6.8}$$

$$m(h)(u'(f(x(h)))-v'(m(h)))\le\beta\theta'(h) \tag{25.6.9}$$

with equality if $m(h)<\bar{m}.$}

It is possible to establish

PROPOSITION:

i. If $Z\subset D(Z)$, then $D(Z)\subset S$. ('self-generation')
ii. $S=D(S)$. ('factorization')

PROPOSITION:

i. Monotonicity of $D$: $Z\subset Z'$ implies $D(Z)\subset D(Z')$.
ii. $Z$ compact implies that $D(Z)$ is compact.

It can be shown that $S$ is compact and that therefore there exists a $(w,\theta)$ pair within $S$ that attains the highest possible value $w$. This $(w,\theta)$ pair is associated with a Ramsey plan. Further, we can compute $S$ by iterating to convergence on $D$ provided that one begins with a sufficiently large initial set $S_0$. As a useful by-products, the algorithm that finds the largest fixed point $S=D(S)$ also produces the Ramsey plan, its value $w$, and an associated continuation marginal of money that the Ramsey planner hands over to the first continuation Ramsey planner.

![Figure 25.6.1](../images/chapter25/fig25-6-1-sets-beta3.png)

*Figure 25.6.1: Sets of $(w,\theta)$ pairs associated with competitive equilibria (the larger set) and with sustainable plans (the smaller set) for $\beta=.3$. The Ramsey plan is associated with the $(w,\theta)$ pair denoted $R$, which among points in the larger set maximizes $w$. Attaining $R$ requires an initial $\theta$ equal to the projection of $R$ onto the vertical axis.*

The larger sets in figures 25.6.1 and 25.6.2 report sets of $(w,\theta)$ pairs associated with competitive equilibria for two parameterizations. (We will discuss the smaller sets in the next section about sustainable plans.) In both figures, $u(c)=\log(c),v(m)=\frac{1}{2000}(m\bar{m}-.5m^2)^{.5},f(x)=180-(.4x)^2$, and $\bar{m}=30$. In figure 25.6.1 $\beta=.3$ and $h$ is confined to the interval $[.9,2]$. In figure 25.6.2, $\beta=.8$ and $h$ is confined to the interval $[.9,1/.8]$. In both figures, the Ramsey outcome is associated with the $(w,\theta)$ pair denoted $R$, which among points in the larger set maximizes $w$. To find the initial $\theta$ associated with the Ramsey plan, project $R$ onto the vertical axis.[9] The value of the Ramsey plan is the projection of the point $R$ onto the horizontal axis.

![Figure 25.6.2](../images/chapter25/fig25-6-2-sets-beta8.png)

*Figure 25.6.2: Sets of $(w,\theta)$ pairs associated with competitive equilibria (the larger set) and with sustainable plans (the smaller set) for $\beta=.8$ The Ramsey plan is associated with the $(w,\theta)$ pair denoted $R$, which among points in the larger set maximizes $w$. Attaining $R$ requires an initial $\theta$ equal to the projection of $R$ onto the vertical axis.*

### 25.7. Sustainable plans

DEFINITION: A government strategy $\sigma$ and an allocation rule $\alpha$ constitute a *sustainable plan* (SP) if

i. $\sigma$ is admissible.
ii. Given $\sigma$, $\alpha$ is competitive.
iii. After any history $\vec{h}^{t-1}$, the continuation of $\sigma$ is optimal for the government; i.e., the sequence $\vec{h}_t$ induced by $\sigma$ after $\vec{h}^{t-1}$ maximizes (25.2.1) over $CE_\pi$ given $\alpha$.

REMARK: Given any history $\vec{h}^{t-1}$, the continuation of a sustainable plan is a sustainable plan.

DEFINITION: Let $\Theta=\{(\vec{m},\vec{x},\vec{h})\in CE:\text{ there is an SP whose outcome is }(\vec{m},\vec{x},\vec{h})\}$.

Sustainable outcomes are elements of $\Theta$.

Now consider the set

$$S=\{(w,\theta):\text{ there is a sustainable outcome }(\vec{m},\vec{x},\vec{h})\in\Theta\text{ with value}$$

$$w=\sum_{t=0}^\infty \beta^t[u(f(x_t))+v(m_t)]\text{ and such that }u'(f(x_0))(m_0+x_0)=\theta\}$$

Set $S$ is a compact subset of $W\times\Omega$, where $W=[\underline{w},\overline{w}]$ is the set of values associated with sustainable plans. Here $\underline{w}$ and $\overline{w}$ are finite bounds on the set of values. Because there is at least one sustainable plan, $S$ is nonempty.

Now recall the within-period timing protocol, which we can depict $(h,x)\to m=qM\to y=c$. With this timing protocol in mind, the time 0 component of an SP has the following components:

i. A period 0 action $\hat{h}\in\Pi$ that the public expects the government to take, together with subsequent within-period consequences $m(\hat{h}),x(\hat{h})$ when the government acts as the household had expected.
ii. For any first period action $h\neq\hat{h}$ with $h\in CE_\pi^0$, a pair of within-period consequences $m(h),x(h)$ when the government does not act as the household had expected.
iii. For every $h\in\Pi$, a pair $(w'(h),\theta'(h))\in S$ to carry into next period.

These components must be such that it is optimal for the government to choose $\hat{h}$ as expected; and for every possible $h\in\Pi$, the government budget constraint and the household's Euler equation must hold with continuation $\theta$ being $\theta'(h)$.

Given the timing protocol, the representative household's response to a government deviation to $h\neq\hat{h}$ from a prescribed $\hat{h}$ consists of a first period action $m(h)$ and associated subsequent actions, together with future equilibrium prices, captured by $(w'(h),\theta'(h))$.[10]

At this point, Chang introduces an idea of APS. Let $Z$ be a nonempty subset of $W\times\Omega$ and think of using pairs $(w',\theta')$ drawn from $Z$ as candidate continuation value, promised marginal utility of money pairs. Define the following operator:

$$\tilde{D}(Z)=\{(w,\theta):\text{ there is }\hat{h}\in CE_\pi^0\text{ and for each }h\in CE_\pi^0$$

a four-tuple $(m(h),x(h),w'(h),\theta'(h))\in[0,\bar{m}]\times X\times Z$

such that

$$w=u(f(x(\hat{h})))+v(m(\hat{h}))+\beta w'(\hat{h}) \tag{25.7.1}$$

$$\theta=u'(f(x(\hat{h})))(m(\hat{h})+x(\hat{h})) \tag{25.7.2}$$

and for all $h\in CE_\pi^0$

$$w\ge u(f(x(h)))+v(m(h))+\beta w'(h) \tag{25.7.3}$$

$$x(h)=m(h)(h-1) \tag{25.7.4}$$

and

$$m(h)(u'(f(x(h)))-v'(m(h)))\le\beta\theta'(h) \tag{25.7.5}$$

with equality if $m(h)<\bar{m}.$}

This operator adds the key incentive constraint (25.7.3) to the conditions that defined the $D(Z)$ operator from subsection 25.6.2. Condition (25.7.3) requires that the plan deter the government from wanting to take one-shot deviations when candidate continuation values are drawn from $Z$.

PROPOSITION:

i. If $Z\subset\tilde{D}(Z)$, then $\tilde{D}(Z)\subset S$. ('self-generation')
ii. $S=\tilde{D}(S)$. ('factorization')

PROPOSITION:

i. Monotonicity of $\tilde{D}$: $Z\subset Z'$ implies $\tilde{D}(Z)\subset\tilde{D}(Z')$.
ii. $Z$ compact implies that $\tilde{D}(Z)$ is compact.

Chang establishes that $S$ is compact and that therefore there exists a highest value SP and a lowest value SP. Further, the preceding structure allows Chang to compute $S$ by iterating to convergence on $\tilde{D}$ provided that one begins with a sufficiently large initial set $Z_0$.

The smaller sets in figures 25.6.1 and 25.6.2 show sets of $(w,\theta)$ pairs associated with sustainable plans. Comparing the sets associated with the 25.6.1 economy in which $\beta=.3$ with those associated with the 25.6.2 economy in which $\beta=.8$ indicates how raising $\beta$ expands the set of values associated with sustainable plans, and that for a sufficiently large $\beta<1$, it is possible to attain a $(w,\theta)$ pair associated with the Ramsey plan. For the low $\beta$ figure 25.6.1 economy, the Ramsey outcome is not sustainable, while for the high $\beta$ figure 25.6.2 economy, it is.

This structure delivers the following recursive representation of a sustainable plan: (1) choose an initial $(w_0,\theta_0)\in S$; (2) generate outcomes recursively by iterating on (25.5.2), which we repeat here for convenience:

$$\hat{h}_t=h(w_t,\theta_t)$$

$$m_t=m(h_t,w_t,\theta_t)$$

$$x_t=x(h_t,w_t,\theta_t)$$

$$w_{t+1}=\chi(h_t,w_t,\theta_t)$$

$$\theta_{t+1}=\Psi(h_t,w_t,\theta_t).$$

### 25.8. Concluding remarks

This chapter has studied how Roberto Chang (1998) encodes two sources of history dependence, each with its own “forward looking” state variable. One state variable indexes a continuation competitive equilibrium while the other is a discounted present value that an earlier government decision maker had promised that subsequent government decision makers would deliver. Chang represents credible government plans recursively in terms of these two state variables. The need to assure that government plans are credible impelled Chang to expand the dimension of the state beyond those used in either chapters 19 and 20 or in chapter 24.

> **[Note 5]**　Proposition 3 of Chang (1998) establishes that there exists a competitive equilibrium with such a recursive representation that solves the Ramsey problem. The proposition is silent about whether there exist additional competitive equilibria not having recursive representations that also solve the Ramsey problem.

> **[Note 6]**　In several contexts, Atkeson, Chari, and Kehoe (2010) show that to implement a Ramsey plan uniquely, it can be important to add $m_t$ to the right side of the arguments of the functions $x$ and $\Psi$ determining $x_t$ and $\theta_{t+1}$ in (25.5.1). Adding (what in their model amounts to a counterpart to) $m_t$ to these functions allows Atkeson, Chari, and Kehoe to express how the government would respond if the representative household were to deviate from the outcome $\hat{m}_t=m(\theta_t)$ prescribed by the Ramsey plan. They construct these augmented functions to provide incentives that deter private sector deviations from the Ramsey plan.

> **[Note 7]**　Again, in the spirit of footnote 5, there can exist additional credible plans that do not have a recursive representation.

> **[Note 8]**　The incentive constraint deters the government only from one-period deviations. But this is a context in which deterring one-period deviations is sufficient to deter multi-period deviations.

> **[Note 9]**　We thank Sebastian Graves for computing these sets and also the smaller ones to be described below. Graves used the outer approximation method of Judd, Yeltekin, and Conklin (2003) to compute this set. A public randomization device is introduced to convexify the set of equilibrium values.

> **[Note 10]**　The prescribed government action $\hat{h}$ equals the public's forecast of what the government would do.
