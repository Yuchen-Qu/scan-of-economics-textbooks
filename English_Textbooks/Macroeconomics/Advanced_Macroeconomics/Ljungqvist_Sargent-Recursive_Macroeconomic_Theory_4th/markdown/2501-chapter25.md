---
title: "Chapter 25 Credible Government Policies: II"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1098–1106"
printed_pages: "1059–1067"
transcribed: "2026-12-24"
---

## Chapter 25 Credible Government Policies: II

### 25.1. History-dependent government policies

Chapter 24 began with a static setting in which a pair of (private sector, government) actions $(x,y)$ belongs to a set $C \in \mathbb{R}^2$ of competitive equilibria. We formed a dynamic economy by infinitely repeating the static economy for $t=0,1,\cdots$, so that a competitive equilibrium for the repeated economy was simply a sequence $\{x_t,y_t\}_{t=0}^\infty$ with $(x_t,y_t)\in C$ of competitive equilibria for the static economy. We studied dynamics that come from a benevolent continuation government's incentives to confirm private forecasts of its time $t$ actions $y_t$ on the basis of histories of outcomes observed through time $t-1$.

In more general settings, a competitive equilibrium of an infinite horizon economy is itself a sequence having dynamics coming from private agents' decision making. In this chapter, we describe how Chang (1998) and Phelan and Stacchetti (2001) studied credible public policies in such economies, first, by characterizing a competitive equilibrium recursively as we did in chapters 19 and 20 when we posed Stackelberg problems and Ramsey problems, and, second, by adapting arguments of Abreu, Pearce, and Stachetti (APS) that we learned in chapter 24.

In the model of this chapter, there are two sources of history dependence, each encoded with its own “forward looking” state variable. One state variable indexes a continuation competitive equilibrium. The other state variable is a discounted present value that an earlier government decision maker had promised that subsequent government decision makers would deliver. These state variables bring distinct sources of history dependence. In this chapter, we describe how recursive methods can be used to analyze both. A key message is that to represent credible government plans recursively, it is necessary to expand the dimension of the state beyond those used in either chapters 19 and 20 or in chapter 24. Roberto Chang's (1998) model is our laboratory.

### 25.2. The setting

Chang adapts a model of Calvo (1978) in which government actions at time $t$ affect components of a forward-looking household's utilities at times before $t$. A Ramsey planner recognizes these effects when at time 0 it designs once-and-for-all a joint tax-collection, money-expansion plan for times $t\ge 0$.

For a sequence of scalars $\vec{z}\equiv\{z_t\}_{t=0}^\infty$, let $\vec{z}^t=(z_0,\cdots,z_t)$, $\vec{z}_t=(z_t,z_{t+1},\cdots)$. An infinitely lived representative agent and an infinitely lived government exist at dates $t=0,1,\cdots$. Objects in play are an initial condition $M_{-1}$ of nominal money supplies or demands, a sequence of inverse money growth rates $\vec{h}$ and an implied sequence of nominal money holdings $\vec{M}$, a sequence of inverse price levels also called values of money $\vec{q}$, a sequence of real money holdings $\vec{m}$, a sequence of total tax collections $\vec{x}$, a sequence of per capita rates of consumption $\vec{c}$, and a sequence of per capita incomes $\vec{y}$. A representative household chooses sequences $(\vec{c},\vec{m})$ of consumption and real balances. A benevolent government chooses sequences $(\vec{M},\vec{h},\vec{x})$ subject to a sequence of budget constraints and constraints imposed by the requirement that a competitive equilibrium prevails. In equilibrium, the price of money sequence $\vec{q}$ reconciles decisions of the government and the representative household.

#### 25.2.1. Household problem

A representative household brings nominal cash balances $M_{-1}$ into period 0. The household faces a nonnegative value of money sequence $\vec{q}$ and sequences $\vec{y},\vec{x}$ of income and total tax collections, respectively. The household chooses nonnegative sequences $\vec{c},\vec{M}$ of consumption and nominal balances, respectively, to maximize

$$\sum_{t=0}^\infty \beta^t\left[u(c_t)+v(q_tM_t)\right] \tag{25.2.1}$$

subject to

$$q_tM_t\le y_t+q_tM_{t-1}-c_t-x_t \tag{25.2.2}$$

$$q_tM_t\le \bar{m}. \tag{25.2.3}$$

Here $q_t$ is the reciprocal of the price level at $t$, also known as the value of money.

Chang assumes that $u:\mathbb{R}_+\to\mathbb{R}$ is twice continuously differentiable, strictly concave, and strictly increasing; that $v:\mathbb{R}_+\to\mathbb{R}$ is twice continuously differentiable and strictly concave; that $\lim_{c\to0}u'(c)=\lim_{m\to0}v'(m)=+\infty$; and that there is a finite level $m=m^f$ such that $v'(m^f)=0$.

The household takes real balances $m_t=q_tM_t$ out of period $t$. Inequality (25.2.2) is the household's time $t$ budget constraint. It tells how real balances $q_tM_t$ carried out of period $t$ depend on income, consumption, taxes, and real balances $q_tM_{t-1}$ carried into the period. Equation (25.2.3) imposes an exogenous upper bound $\bar{m}$ on the choice of real balances, where $\bar{m}\ge m^f$.

#### 25.2.2. Government

At each $t\ge 0$, the government chooses a sequence of inverse money growth rates with time $t$ component $h_t\equiv M_{t-1}/M_t\in\Pi\equiv[\underline{\pi},\bar{\pi}]$, where $0<\underline{\pi}<1<1/\beta\le\bar{\pi}$. The government faces a sequence of budget constraints with time $t$ component

$$-x_t=q_t(M_t-M_{t-1}),$$

which by using the definitions of $m_t$ and $h_t$ can also be expressed as

$$-x_t=m_t(1-h_t). \tag{25.2.4}$$

The restrictions $m_t\in[0,\bar{m}]$ and $h_t\in\Pi$ evidently imply that $x_t\in X\equiv[(\underline{\pi}-1)\bar{m},(\bar{\pi}-1)\bar{m}]$. We define the set $E\equiv[0,\bar{m}]\times\Pi\times X$ and require that $(m,h,x)\in E$.

To represent the idea that taxes are distorting, Chang assumes that per capita output satisfies

$$y_t=f(x_t), \tag{25.2.5}$$

where $f:\mathbb{R}\to\mathbb{R}$ satisfies $f(x)>0$, is twice continuously differentiable, $f''(x)<0$, and $f(x)=f(-x)$ for all $x\in\mathbb{R}$, so that subsidies and taxes are equally distorting. This approach summarizes the consequences of distorting taxes via the function $f(x)$ and abstains from modeling the distortions more deeply. A key part of the specification is that tax distortions are increasing in the absolute value of tax revenues.

The government is benevolent and chooses a competitive equilibrium that maximizes (25.2.1). Within-period timing of decisions is as follows: first, the government chooses $h_t$ and $x_t$; then given $\vec{q}$ and its expectations of future values of $x$ and $y$'s, the household chooses $m_t$; then output $y_t=f(x_t)$ is realized; and finally $c_t=y_t$. This within-period timing opens opportunities for the private sector to confront the government with choices framed by how the private sector responds whenever the government takes a time $t$ action that differs from what the private sector had expected. This consideration will shape credible government policies in section 25.7.

The model is designed to focus on intertemporal trade-offs between welfare benefits of deflation and welfare costs associated with the high tax collections required to retire money at rates that cause deflation. To promote welfare enhancing high real balances, a benevolent government wants a gradual deflation. A time 0 government can promote utility generating increases in real balances only by imposing distorting tax collections.

#### 25.2.3. Analysis of household's problem

Given nominal money balances $M_{-1}$ brought into period 0 and given the inverse price level sequence $\{q_t\}_{t=0}^\infty$, the household's problem is

$$\mathcal{L}=\max_{\vec{c},\vec{M}}\min_{\vec{\lambda},\vec{\mu}}\sum_{t=0}^\infty \beta^t\left\{u(c_t)+v(M_tq_t)+\lambda_t[y_t-c_t-x_t+q_tM_{t-1}-q_tM_t]\right.$$

$$\left.+\mu_t[\bar{m}-q_tM_t]\right\},$$

where $\{\lambda_t\}_{t=0}^\infty,\{\mu_t\}_{t=0}^\infty$ are sequences of nonnegative Lagrange multipliers. First-order conditions with respect to $c_t$ and $M_t$, respectively, are[1]

$$u'(c_t)=\lambda_t$$

$$q_t[u'(c_t)-v'(M_tq_t)]\le \beta u'(c_{t+1})q_{t+1},\quad =\text{ if } M_tq_t<\bar{m}.$$

At this point, we substitute equilibrium restrictions $h_t=M_{t-1}/M_t$, $q_t=m_t/M_t$, and $c_t=f(x_t)$ into these first-order conditions to get

$$m_t[u'(f(x_t))-v'(m_t)]\le \beta u'(f(x_{t+1}))m_{t+1}h_{t+1},\quad =\text{ if } m_t<\bar{m}. \tag{25.2.6}$$

Define what Chang calls the ‘marginal utility of real balances’

$$\theta_{t+1}\equiv u'(f(x_{t+1}))m_{t+1}h_{t+1}, \tag{25.2.7}$$

so that we can write inequalities (25.2.6) as

$$m_t[u'(f(x_t))-v'(m_t)]\le \beta\theta_{t+1},\quad =\text{ if } m_t<\bar{m}. \tag{25.2.8}$$

#### 25.2.4. θ_{t+1} as intermediating variable

Inequalities (25.2.6) show that future paths $(\vec{x}_{t+1},\vec{m}_{t+1})$ influence $m_t$ entirely through their effects on the scalar $\theta_{t+1}$. The observation that the one dimensional promised marginal utility of real balances $\theta_{t+1}$ functions in this way is an important step in constructing a class of competitive equilibria that have a recursive representation. Because there is a set of government policies, there is a set of competitive equilibrium and therefore a set $\Omega$ of implied $\theta$'s defined by (25.2.7). How to find and characterize the set $\Omega$ are important parts of Chang's analysis.

### 25.3. Recursive approach to Ramsey problem

In this section, we temporarily postpone the question of how it is determined and pretend that we know the set $\Omega$; then we formulate the Ramsey problem for the Calvo-Chang model recursively using a method also employed in chapters 19 and 20. Using the implication of equation (25.2.4) that $m_th_t=m_t+x_t$ allows us to express $\theta_t$ as

$$\theta_t=u'(f(x_t))(m_t+x_t), \tag{25.3.1}$$

which allows us to express inequalities (25.2.8) as

$$\theta_t\le u'(f(x_t))x_t+v'(m_t)m_t+\beta\theta_{t+1},\quad =\text{ if } m_t<\bar{m},\ t\ge 0. \tag{25.3.2}$$

The Ramsey problem is to choose $\{x_t,m_t,h_t,\theta_t\}_{t=0}^\infty$ with $(m_t,h_t,x_t)\in E$ and $\theta_t\in\Omega$ to maximize

$$\sum_{t=0}^\infty \beta^t\{u(c_t)+v(m_t)\}$$

subject to equation (25.3.1) and the budget constraints (25.2.4) and Euler inequalities (25.3.2) for $t\ge 0$. As in chapters 19 and 20, we break this problem into two subproblems. Subproblem 1 confronts a sequence of continuation Ramsey planners, one for each $t\ge 1$. Subproblem 1 takes as given a state variable $\theta$ that for $t\ge 2$ was chosen by the preceding continuation Ramsey planner, and for $t=1$, by the Ramsey planner.[2] Subproblem 2 confronts the Ramsey planner, whose job is to choose $m_0,x_0,h_0$ as well as a $\theta\in\Omega$ to turn over to a time 1 continuation Ramsey planner.

#### 25.3.1. Subproblem 1: Continuation Ramsey problem

This problem confronts a continuation Ramsey planner at each $t\ge 1$. The problem takes $\theta$ as given. Let $J(\theta)$ be the optimal value function for a continuation Ramsey planner facing $\theta$ as a state variable that he is obligated to deliver by choosing $(m,x)$ that satisfy equation (25.3.4b). The value function $J(\theta)$ satisfies the Bellman equation

$$J(\theta)=\max_{x,m,h,\theta'}\{u(f(x))+v(m)+\beta J(\theta')\} \tag{25.3.3}$$

where maximization is subject to

$$\theta\le u'(f(x))x+v'(m)m+\beta\theta',\ =\text{ if } m<\bar{m} \tag{25.3.4a}$$

$$\theta=u'(f(x))(m+x) \tag{25.3.4b}$$

$$-x=m(1-h) \tag{25.3.4c}$$

$$(m,h,x)\in E \tag{25.3.4d}$$

$$\theta'\in\Omega \tag{25.3.4d}$$

The right side of Bellman equation (25.3.3) is attained by policy functions

$$x=x(\theta)$$

$$m=m(\theta)$$

$$h=h(\theta) \tag{25.3.5}$$

$$\theta'=g(\theta).$$

#### 25.3.2. Subproblem 2: Ramsey problem

A Ramsey planner faces different opportunities and constraints than do continuation Ramsey planners. The Ramsey planner does not inherit a $\theta_0$ that it must deliver with a suitable choice of $(m_0,h_0,x_0)$ but instead chooses one. Let $H$ be the value of the Ramsey problem. It satisfies

$$H=\max_{h,m,x,\theta} u(f(x))+v(m)+\beta J(\theta) \tag{25.3.6}$$

where maximization is subject to

$$m[u'(f(x))-v'(m)]\le \beta\theta,\ =\text{ if } m<\bar{m} \tag{25.3.7a}$$

$$-x=m(1-h) \tag{25.3.7b}$$

$$(m,h,x)\in E \tag{25.3.7c}$$

$$\theta\in\Omega \tag{25.3.7d}$$

The maximized value $H$ is attained by a triple $(h_0,m_0,x_0)$ of time 0 choices and a continuation $\theta\in\Omega$ to pass on to a time 1 continuation Ramsey planner. To find remaining settings of the Ramsey plan, we iterate on (25.3.5) starting from the $\theta$ chosen by the Ramsey planner to deduce a continuation Ramsey tax plan $\{x_t\}_{t=1}^\infty$ and associated continuation inverse money growth, real balance sequence $\{h_t,m_t\}_{t=1}^\infty$. Time inconsistency manifests itself in $(x_0,h_0,m_0)\neq(x_1,h_1,m_1)$, so that a continuation of a Ramsey plan is not a Ramsey plan, as encountered in other contexts in chapters 19 and 20.

An equivalent way to express subproblem 2 is

$$H=\max_{\theta,m,x,h} J(\theta) \tag{25.3.8}$$

where maximization is subject to

$$\theta=u'(f(x))(m+x) \tag{25.3.9a}$$

and restrictions (25.3.7b) and (25.3.7c).[3]

#### 25.3.3. Finding set Ω

The preceding calculations assume that we know the set $\Omega$. We describe Chang's method for constructing $\Omega$ later in this chapter, but also provide a brief sketch here. Chang uses backward induction in the style of Abreu, Pearce, and Stachetti. Thus, Chang starts by guessing a compact set $\Omega_0$ of candidate continuation $\theta$'s. For a reason to be explained momentarily, it is important for Chang to start with guess $\Omega_0$ that contains $\Omega$. He defines a three-tuple $(x_0,h_0,m_0)\in E$ and a $\theta_1\in\Omega_0$ that together satisfy time 0 versions of restrictions (25.2.4) and (25.2.8) as “admissible with respect to $\Omega_0$”. Notice that if the guess $\Omega_0$ happens to equal $\Omega$, then being admissible with respect to $\Omega_0$ means that $(x_0,h_0,m_0)$ would be time $t=0$ variables for a competitive equilibrium that is associated with a continuation competitive equilibrium marginal utility of money $\theta_1$, because $\theta_1$ is in $\Omega$. But because $\Omega_0$ might be bigger than $\Omega$, Chang can't be sure that a four-tuple $(x_0,h_0,m_0,\theta_1)$ that is admissible with respect to $\Omega_0$ represents a competitive equilibrium. Therefore, he proceeds as follows. He starts by seeking all four-tuples $(x_0,h_0,m_0)$ that are admissible with respect to $\Omega_0$. For each admissible four-tuple he calculates a value $\theta_0=u'(f(x_0))(m_0+x_0)$. He then constructs a set, call it $\Omega_1$, of all such $\theta_0$'s associated with four-tuples that are admissible with respect to $\Omega_0$. In this way, Chang constructs an operator $D$ that maps a set $\Omega_0$ of candidate continuation $\theta_1$'s into a set $\Omega_1$ of implied time 0 $\theta_0$'s. Call this operator $D$. Chang constructs $\Omega$ by iterating to convergence on $D$. Chang shows that if he starts with a big enough set $\Omega_0$, this algorithm converges to $\Omega$. Chang's proof strategy relies on verifying that $D$ is monotone.

#### 25.3.4. An example

Figures 25.3.1, 25.3.2, 25.3.3, and 25.3.4 describe policies that attain Bellman equation (25.3.3)-(25.3.4) for fundamentals $u(c)=\log(c)$, $v(m)=\frac{1}{2000}(m\bar{m}-.5m^2)^{.5}$, $f(x)=180-(.4x)^2$, and $\bar{m}=30$, $\beta=9$ with $h$ is confined to the interval $[.8,1.3]$. The domain for each of the functions reported in these figures is the set $\Omega$ of marginal utilities of money affiliated with competitive equilibria, which we computed by the method described in subsection 25.3.3. Figure 25.3.1 shows $\theta_0$, the maximizer of value function $J(\theta)$ of a continuation Ramsey planner; it also shows the limit point $\theta_\infty\equiv\lim_{t\to+\infty}\theta_t$ that the marginal utility

![Figure 25.3.1](../images/chapter25/fig25-3-1-value-function.png)

*Figure 25.3.1: Value function $J(\theta)$ for continuation Ramsey planner.*

of money under a Ramsey plan approaches as $t\to+\infty$. Figure 25.3.1 shows $\theta'$ as a function of $\theta$. The policy functions in figure 25.3.3 and the time series that they imply displayed in figure 25.3.4 show how the Ramsey planner gradually raises the tax rate $x_t$ and the inverse money growth rate $h_t$, measures that cause real balances $m_t$ gradually to rise. The Ramsey planner wants to push up real balances $m$ but dislikes the distorting taxes $x$ required to make the inverse money growth rate bigger than 1. The Ramsey planner also understands that the household's forward looking behavior makes its demand for real balances depend inversely on future rates of inflation and therefore on future inverse money growth rates.[4] Therefore, a Ramsey planner who plans to set high inverse money growth rates at dates $t\ge 1$ reaps benefits in terms of higher real balances at time 0. By setting time 0 inverse money growth and distorting taxes to be high, the Ramsey planner reaps no such benefits from higher real balances at date $t<0$. The different structures of payoffs to the Ramsey planner from settings of $x_t,h_t$ at different dates accounts for the Ramsey planner's decision gradually to raise inverse money growth rates and distorting taxes.

> **[Note 1]**　The special conditions imposed by Chang assure that these first-order conditions are both necessary and sufficient within a competitive equilibrium. Discounting and a bounded marginal utility of consumption assure satisfaction of a transversality condition.

> **[Note 2]**　We can also think of the entire sequence $\{\theta_t\}_{t=0}^\infty$ as having been chosen a Ramsey planner at time $t=0$.

> **[Note 3]**　Please note that in equation (25.3.6), $\theta$ is next period's value of $\theta$ to be handed over to a continuation Ramsey planner, while in equation (25.3.8), $\theta$ is a time 0 value of $\theta$.

> **[Note 4]**　See the analysis of a demand function for money that highlights this channel in exercise 19.1 of chapter 19.
