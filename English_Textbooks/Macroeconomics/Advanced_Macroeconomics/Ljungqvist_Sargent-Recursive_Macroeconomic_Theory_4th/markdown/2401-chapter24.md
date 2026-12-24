---
title: "Chapter 24 Credible Government Policies: I"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1050-1064"
printed_pages: "1011-1025"
transcribed: "2026-12-24"
---

## Chapter 24 Credible Government Policies: I

### 24.1. Introduction

Kydland and Prescott (1977) opened the modern discussion of time consistency in macroeconomics with some examples that show how outcomes differ in otherwise identical economies when the assumptions about the timing of government policy choices are altered.[1] In particular, they compared a timing protocol in which a government chooses its (possibly history-contingent) policies once and for all at the beginning of time with one in which the government chooses sequentially. Because outcomes are worse when the government chooses sequentially, Kydland and Prescott's examples illustrate the superiority of the once-and-for-all choice timing protocol for the government.

Subsequent work on time consistency focused on how a reputation can improve outcomes when a government chooses sequentially.[2] The issue is whether constraints confronting the government and private sector expectations can be arranged so that a government adheres to an expected pattern of behavior because it would worsen its reputation if it did not.

A “folk theorem” from game theory states that if there is no discounting of future payoffs, then many first-period payoffs can be sustained as equilibria of a repeated version of a game. A main purpose of this chapter is to study how discounting of future payoffs affects the set of outcomes that are attainable with a reputational mechanism.

Modern formulations of reputational models of government policy use and extend ideas from dynamic programming. Each period, a government faces choices whose consequences include a first-period return and a reputation to pass on to next period. Under rational expectations, any reputation that the government carries into next period must be one that it will want to confirm. We shall study the set of possible values that the government can attain with reputations that it could conceivably want to confirm.

This chapter and chapter 25 apply an apparatus of Abreu, Pearce, and Stacchetti (1986, 1990) (APS) to reputational equilibria in a class of macroeconomic models. APS use ideas from dynamic programming.[3] Their work exploits the insight that it is more convenient to work with the set of continuation values associated with equilibrium strategies than it is to work directly with the set of equilibrium strategies. We use an economic model like those of Chari, Kehoe, and Prescott (1989) and Stokey (1989, 1991) to exhibit what Chari and Kehoe (1990) call sustainable government policies and what Stokey calls credible public policies. The literature on sustainable or credible government policies in macroeconomics adapts ideas from the literature on repeated games so that they can be applied in contexts in which a single agent (a government) behaves strategically, and in which all other agents' behavior can be summarized in terms of a system of expectations about government actions together with competitive equilibrium outcomes that respond to the government's actions.[4]

#### 24.1.1. Diverse sources of history dependence

The theory of credible government policy uses particular kinds of history dependence to render credible a sequence of actions chosen by a sequence of policy makers. Here *credible* means an action that the public rationally expects the government to take because it thinks it is in the government's interest to do so. Hence, a *credible* action is one that the government *wants* to implement. By way of contrast, in chapter 19, we encountered a distinct source of history dependence in the policy of a Ramsey planner or Stackelberg leader. There history dependence came from the requirement that it is necessary to account for constraints that dynamic aspects of private sector behavior put on the time $t$ action of a Ramsey planner or Stackelberg leader who at time 0 makes once-and-for-all choices of intertemporal sequences. History dependence came from the requirement that the Ramsey planner's time $t$ action must confirm private sector expectations that the Ramsey planner had chosen at time 0 partly to influence private sector outcomes in periods $0,\ldots,t-1$.

In settings in which private agents face genuinely dynamic decision problems having their own endogenous state variables like various forms of physical and human capital, *both* sources of history dependence influence a credible policy. It can be subtle to disentangle the economic forces contributing to history dependence in government policies in such settings. However, for special examples that deprive private agents' decision problems of any ‘natural’ state variables, we can isolate the source of history dependence coming from the requirement that a government policy must be credible. We consider only such examples in this chapter for the avowed purpose of isolating the source of history dependence coming from credibility considerations and distinguishing it from the chapter 19 source that instead comes from the need to respect substantial dynamics coming from equilibrium private sector behavior. Having isolated one source of history dependence in chapter 19 and another in the present chapter, we proceed in chapter 25 to activate both sources of history dependence and then to seek a recursive representation for a credible government policy in that more comprehensive setting.

### 24.2. One-period economy

There is a continuum of households, each of which chooses an action $\xi\in X$. A government chooses an action $y\in Y$. The sets $X$ and $Y$ are compact. The average level of $\xi$ across households is denoted $x\in X$. The utility of a particular household is $u(\xi,x,y)$ when it chooses $\xi$, when the average household's choice is $x$, and when the government chooses $y$. The payoff function $u(\xi,x,y)$ is strictly concave and continuously differentiable in $\xi$ and $y$.[5]

#### 24.2.1. Competitive equilibrium

For given levels of $y$ and $x$, the representative household faces the problem $\max_{\xi\in X}u(\xi,x,y)$. Let the maximizer be a function $\xi=f(x,y)$. When a household believes that the government's choice is $y$ and that the average level of other households' choices is $x$, it acts to set $\xi=f(x,y)$. Because all households are alike, this fact implies that the actual level of $x$ is $f(x,y)$. For the representative household's expectations about the average to be consistent with the average outcome, we require that $\xi=x$, or $x=f(x,y)$. This makes the representative agent representative. We use the following:[6]

**Definition 1:** A *competitive equilibrium* or a *rational expectations equilibrium* is an $x\in X$ that satisfies $x=f(x,y)$.

A competitive equilibrium satisfies $u(x,x,y)=\max_{\xi\in X}u(\xi,x,y)$.

For each $y\in Y$, let $x=h(y)$ denote the corresponding competitive equilibrium. We adopt:

**Definition 2:** The set of competitive equilibria is $C=\{(x,y)\mid u(x,x,y)=\max_{\xi\in X}u(\xi,x,y)\}$, or equivalently $C=\{(x,y)\mid x=h(y)\}$.

#### 24.2.2. Ramsey problem

The following timing of actions underlies a *Ramsey plan*. First, the government selects a $y\in Y$. Then, knowing the government's choice of $y$, the aggregate of households responds with a competitive equilibrium. The government evaluates policies $y\in Y$ with the payoff function $u(x,x,y)$; that is, the government is benevolent.

In choosing $y$, the government has to forecast how the economy will respond. We assume that the government correctly forecasts that the economy will respond to $y$ with a competitive equilibrium, $x=h(y)$. We use these definitions:

**Definition 3:** The *Ramsey problem* is $\max_{y\in Y}u[h(y),h(y),y]$, or equivalently $\max_{(x,y)\in C}u(x,x,y)$.

**Definition 4:** The policy that attains the maximum for the Ramsey problem is denoted $y^R$. Let $x^R=h(y^R)$. Then $(y^R,x^R)$ is called the *Ramsey outcome* or *Ramsey plan*.

Two remarks about the Ramsey problem are in order. First, the Ramsey outcome is typically inferior to the “dictatorial outcome” that solves the unrestricted problem $\max_{x\in X,y\in Y}u(x,x,y)$, because the restriction $(x,y)\in C$ is in general binding. Second, the timing of actions is important. The Ramsey problem assumes that the government chooses first and must stick with its choice regardless of how private agents subsequently choose $x\in X$.

If the government were granted the opportunity to reconsider its plan *after* households had chosen $x=x^R$, the government would in general want to deviate from $y^R$ because often there exists an $\alpha\neq y^R$ for which $u(x^R,x^R,\alpha)>u(x^R,x^R,y^R)$. The “time consistency problem” is the incentive the government would have to deviate from the Ramsey plan if it were allowed to react *after* households had set $x=x^R$. In this one-period setting, to support the Ramsey plan requires a timing protocol that forces the government to choose first.

#### 24.2.3. Nash equilibrium

Consider an alternative timing protocol that confronts households with a forecasting problem because the government chooses after or simultaneously with the households. Assume that households forecast that, given $x$, the government will set $y$ to solve $\max_{y\in Y}u(x,x,y)$. We use:

**Definition 5:** A *Nash equilibrium* $(x^N,y^N)$ satisfies

(1) $(x^N,y^N)\in C$;

(2) Given $x^N$, $u(x^N,x^N,y^N)=\max_{\eta\in Y}u(x^N,x^N,\eta)$.

Condition (1) asserts that $x^N=h(y^N)$, or that the economy responds to $y^N$ with a competitive equilibrium. Thus, condition (1) says that given $(x^N,y^N)$, each individual household wants to set $\xi=x^N$; that is, the representative household has no incentive to deviate from $x^N$. Condition (2) asserts that given $x^N$, the government chooses a policy $y^N$ from which it has no incentive to deviate.[7]

We can use the solution of the problem in condition (2) to define the government's best response function $y=H(x)$. The definition of a Nash equilibrium can be phrased as a pair $(x,y)\in C$ such that $y=H(x)$.

There are two timings of choices for which a Nash equilibrium is a natural equilibrium concept. One is where households choose first, forecasting that the government will respond to the aggregate outcome $x$ by setting $y=H(x)$. Another is where the government and households choose simultaneously, in which case a Nash equilibrium $(x^N,y^N)$ depicts a situation in which everyone has rational expectations: given that each household expects the aggregate variables to be $(x^N,y^N)$, each household responds in a way to make $x=x^N$, and given that the government expects that $x=x^N$, it responds by setting $y=y^N$.

We let the values attained by the government under the Nash and Ramsey outcomes, respectively, be denoted $v^N=u(x^N,x^N,y^N)$ and $v^R=u(x^R,x^R,y^R)$. Because of the additional constraint embedded in the Nash equilibrium, outcomes are ordered according to

$$v^N=\max_{\{(x,y)\in C:y=H(x)\}}u(x,x,y)\leq\max_{(x,y)\in C}u(x,x,y)=v^R.$$

### 24.3. Nash and Ramsey outcomes

To illustrate these concepts, we consider two examples: taxation within a fully specified economy, and a black-box model with discrete choice sets.

#### 24.3.1. Taxation example

Each of a continuum of households has preferences over leisure $\ell$, private consumption $c$, and per capita government expenditures $g$. The one-period utility function is

$$U(\ell,c,g)=\ell+\log(\alpha+c)+\log(\alpha+g),\qquad \alpha\in(0,1/2).$$

Each household is endowed with one unit of time that can be devoted to leisure or labor. The production technology is linear in labor, and the economy's resource constraint is

$$\bar c+g=1-\bar\ell,$$

where $\bar c$ and $\bar\ell$ are the average levels of private consumption and leisure, respectively.

A benevolent government wants to maximize the utility of the representative household. A benevolent government that is subject only to the constraint imposed by the technology and would choose $\ell=0$ and $c=g=1/2$. This “dictatorial outcome” yields welfare $W^d=2\log(\alpha+1/2)$.

Competitive equilibrium in general imposes more restrictions on the allocations attainable by a benevolent government. Here we will focus on competitive equilibria where the government finances its expenditures by levying a flat-rate tax $\tau$ on labor income. The household's budget constraint at equality is $c=(1-\tau)(1-\ell)$. Given a government policy $(\tau,g)$, an individual household's optimal decision rule for leisure is

$$\ell(\tau)=\begin{cases}\frac{\alpha}{1-\tau}&\text{if }\tau\in[0,1-\alpha];\\ 1&\text{if }\tau>1-\alpha.\end{cases}$$

Due to the linear technology and the fact that government expenditures enter additively in the utility function, the household's decision rule $\ell(\tau)$ is also the equilibrium value of individual leisure at a given tax rate $\tau$. Imposing government budget balance, $g=\tau(1-\ell)$, the representative household's welfare in a competitive equilibrium can be expressed as a function of $\tau$ and is equal to

$$W^c(\tau)=\ell(\tau)+\log\{\alpha+(1-\tau)[1-\ell(\tau)]\}+\log\{\alpha+\tau[1-\ell(\tau)]\}.$$

The Ramsey tax rate and allocation are determined by the solution to $\max_\tau W^c(\tau)$. It can be verified that because $\alpha\in(0,.5)$, the Ramsey plan sets $\tau<.5$, which produces an allocation in which $c$, $g$, and $1-\ell$ are all positive.

By way of contrast, the government's problem in a Nash equilibrium is $\max_\tau\{\ell+\log[\alpha+(1-\tau)(1-\ell)]+\log[\alpha+\tau(1-\ell)]\}$. If $\ell<1$, the optimizer is $\tau=.5$. There is a continuum of Nash equilibria indexed by $\tau\in[1-\alpha,1]$ where agents choose not to work, and consequently $c=g=0$. The only Nash equilibrium with production is $\tau=1/2$ with welfare level $W^c(1/2)$. This conclusion follows directly from the fact that the government's best response is $\tau=1/2$ for any $\ell<1$. These outcomes are illustrated numerically in Figure 24.3.1. Here the time inconsistency problem surfaces in the government's incentive, if offered the choice, to reset the tax rate $\tau$, after the household has set its labor supply.

![Figure 24.3.1](../images/chapter24/fig24-3-1-taxation-welfare.png)

*Figure 24.3.1: Welfare outcomes in the taxation example. The solid curve depicts the welfare associated with the set of competitive equilibria, $W^c(\tau)$. The set of Nash equilibria is the horizontal portion of the solid curve and the equilibrium at $\tau=1/2$. The Ramsey outcome is marked with an asterisk. The “time inconsistency problem” is indicated with the triangle showing the outcome if the government were able to reset $\tau$ after households had chosen the Ramsey labor supply. The dashed line describes the welfare level at the unconstrained optimum, $W^d$. The graph sets $\alpha=0.3$.*

The objects of the general setup in the preceding section can be mapped into the present taxation example as follows: $\xi=\ell$, $x=\bar\ell$, $X=[0,1]$, $y=\tau$, $Y=[0,1]$, $u(\xi,x,y)=\xi+\log[\alpha+(1-y)(1-\xi)]+\log[\alpha+y(1-x)]$, $f(x,y)=\ell(y)$, $h(y)=\ell(y)$, and $H(x)=1/2$ if $x<1$; and $H(x)\in[0,1]$ if $x=1$.

#### 24.3.2. Black-box example with discrete choice sets

Consider a black box example with $X=\{x_L,x_H\}$ and $Y=\{y_L,y_H\}$, in which $u(x,x,y)$ assume the values given in Table 24.3.1. Assume that values of $u(\xi,x,y)$ for $\xi\neq x$ are such that the values with asterisks for $\xi=x$ are competitive equilibria. In particular, we might assume that

$$u(\xi,x_i,y_j)=0\quad\text{when }\xi\neq x_i\text{ and }i=j,$$

$$u(\xi,x_i,y_j)=20\quad\text{when }\xi\neq x_i\text{ and }i\neq j.$$

These payoffs imply that $u(x_L,x_L,y_L)>u(x_H,x_L,y_L)$ (i.e., $3>0$), and $u(x_H,x_H,y_H)>u(x_L,x_H,y_H)$ (i.e., $10>0$). Therefore, $(x_L,x_L,y_L)$ and $(x_H,x_H,y_H)$ are competitive equilibria. Also, $u(x_H,x_H,y_L)<u(x_L,x_H,y_L)$ (i.e., $12<20$), so the dictatorial outcome cannot be supported as a competitive equilibrium.

| | $x_L$ | $x_H$ |
| --- | --- | --- |
| $y_L$ | $3^*$ | 12 |
| $y_H$ | 1 | $10^*$ |

*Table 24.3.1: One-period payoffs $u(x_i,x_i,y_j)$; $^*$ denotes $(x,y)\in C$; the Ramsey outcome is $(x_H,y_H)$ and the Nash equilibrium outcome is $(x_L,y_L)$.*

Figure 24.3.2 depicts a timing of choices that supports the Ramsey outcome for this example. The government chooses first, then walks away. The Ramsey outcome $(x_H,y_H)$ is the competitive equilibrium yielding the highest value of $u(x,x,y)$.

![Figure 24.3.2](../images/chapter24/fig24-3-2-ramsey-timing-tree.png)

*Figure 24.3.2: Timing of choices that supports Ramsey outcome. Here $P$ and $G$ denote nodes at which the public and the government, respectively, choose. The government has a commitment technology that binds it to “choose first.” The government chooses the $y\in Y$ that maximizes $u[h(y),h(y),y]$, where $x=h(y)$ is the function mapping government actions into equilibrium values of $x$.*

Figure 24.3.3 diagrams a timing of choices that supports the Nash equilibrium. Recall that by definition, every Nash equilibrium outcome has to be a competitive equilibrium outcome. We denote competitive equilibrium pairs $(x,y)$ with asterisks. The government sector chooses after knowing that the private sector has set $x$, and chooses $y$ to maximize $u(x,x,y)$. With this timing, if the private sector chooses $x=x_H$, the government has an incentive to set $y=y_L$, a setting of $y$ that does not support $x_H$ as a Nash equilibrium. The unique Nash equilibrium is $(x_L,y_L)$, which gives a lower utility $u(x,x,y)$ than does the competitive equilibrium $(x_H,y_H)$.

![Figure 24.3.3](../images/chapter24/fig24-3-3-nash-timing-tree.png)

*Figure 24.3.3: Timing of actions in a Nash equilibrium in which the private sector acts first. Here $G$ denotes a node at which the government chooses and $P$ denotes a node at which the public chooses. The private sector sets $x\in X$ before knowing the government's setting of $y\in Y$. Competitive equilibrium pairs $(x,y)$ are denoted with an asterisk. The unique Nash equilibrium is $(x_L,y_L)$.*

### 24.4. Reputational mechanisms: general idea

In a finitely repeated economy, the government will certainly behave opportunistically the last period, implying that nothing better than a Nash outcome can be supported the last period. In a finite horizon economy with a unique Nash equilibrium, we won't be able to sustain anything better than a Nash equilibrium outcome in *any* earlier period.[8]

We want to study situations in which a government might sustain a Ramsey outcome. Therefore, we shall study economies repeated an infinite number of times. Here a system of history-dependent expectations interpretable as a government reputation might be arranged to sustain something better than repetition of a Nash outcome. We strive to set things up so that the government so dearly wants to confirm a good reputation that it will not submit to the temptation to behave opportunistically. A reputation is said to be *sustainable* if it is always in the government's interests to confirm it.

A state variable that encodes a “reputation” is both “backward looking” and “forward looking.” It is backward looking because it remembers salient features of past behavior. It is forward-looking behavior because it measures something about what private agents expect the government to do in the future. We are about to study the ingenious machinery of Abreu, Pearce, and Stacchetti that astutely exploits these aspects of a reputational variable by recognizing that the ideal reputational state variable is a “promised value.”

#### 24.4.1. Dynamic programming squared

A sustainable reputation for the government is one that (a) the public, having rational expectations, wants to believe, and (b) the government wants to confirm. Rather than finding all possible sustainable reputations, Abreu, Pearce, and Stacchetti (henceforth APS) (1986, 1990) used dynamic programming to characterize all *values* for the government that are attainable with sustainable reputations. This section briefly describes their main ideas, while later sections fill in many details.

First we need some language. A *strategy profile* is a pair of plans, one each for the private sector and the government. The time $t$ components of the pair of plans maps the observed history of the economy into current-period outcomes $(x,y)$. A *subgame perfect equilibrium* (SPE) strategy profile has a current-period outcome being a competitive equilibrium $(x_t,y_t)$ whose $y_t$ component the government would want to confirm at each $t\geq 1$ and for every possible history of the economy.

To characterize SPEs, or at least a very interesting subset of them, the method of APS is to formulate a Bellman equation that describes the value to the government of a strategy profile and that portrays the idea that the government wants to confirm the private sector's beliefs about $y$. For each $t\geq 1$, the government's strategy describes its first-period action $y\in Y$, which, because the public had expected it, determines an associated first-period competitive equilibrium $(x,y)\in C$. Furthermore, the strategy implies two continuation values for the government at the beginning of next period, a continuation value $v_1$ if it carries out the first-period choice $y$, and another continuation value $v_2$ if for any reason the government deviates from the expected first-period choice $y$. Associated with the government's strategy is a current value $v$ that obeys the Bellman equation

$$v=(1-\delta)u(x,x,y)+\delta v_1,\qquad \tag{24.4.1a}$$

where $\delta\in(0,1)$ is a discount factor, $(x,y)\in C$, $v_1$ is a continuation value awarded for confirming the private sector's expectation that the government will choose action $y$ in the current period, and $(y,v_1)$ are constrained to satisfy the incentive constraint

$$v\geq(1-\delta)u(x,x,\eta)+\delta v_2,\quad \forall\eta\in Y,\qquad \tag{24.4.1b}$$

or equivalently

$$v\geq(1-\delta)u[x,x,H(x)]+\delta v_2,$$

where $H(x)=\arg\max_y u(x,x,y)$ is the government's opportunistic one period best policy in response to $x$. Here $v_2$ is the continuation value awarded to the government if it fails to confirm the private sector's expectation that $\eta=y$ this period. Because it receives the same continuation value $v_2$ for *any* deviation from $y$, if it does deviate, the government will choose the most rewarding action, which is to set $\eta=H(x)$.

Inequalities (24.4.1) define a Bellman equation that maps a *pair* of continuation values $(v_1,v_2)$ into a value $v$ and first-period outcomes $(x,y)$. Figure 24.4.1 illustrates this mapping for the infinitely repeated version of the taxation example. Given a pair $(v_1,v_2)$, the solid curve depicts $v$ in equation (24.4.1a), and the dashed curve describes the right side of the incentive constraint (24.4.1b). The region in which the solid curve is above the dashed curve identifies tax rates and competitive equilibria that satisfy (24.4.1b) at the prescribed continuation values $(v_1,v_2)$. As can be seen, when $\delta=.8$, tax rates below 18 percent cannot be sustained for the particular $(v_1,v_2)$ pair we have chosen.

APS calculate the *set* of equilibrium values by iterating on the mapping defined by the Bellman equation (24.4.1). Let $W$ be a set of candidate continuation values. As we vary $(v_1,v_2)\in W\times W$, the Bellman equation traces out a *set* of values, say, $v\in B(W)$. Thus, the Bellman equation maps *sets* of continuation values $W$ (from which we can draw a *pair* of continuation values $(v_1,v_2)\in W\times W$) into sets of current values $v\in B(W)$. To qualify as SPE values, we require that $W\subset B(W)$, i.e., the continuation values drawn from $W$ must themselves be *values* that are in turn supported by continuation values drawn from the same set $W$. APS assert that the largest set for which $W=B(W)$ is the set of all SPE values. APS show how iterations on the Bellman equation can determine the set of equilibrium values, provided that one starts with a big enough but bounded initial set of candidate continuation values. Furthermore, after that set of values has been found, APS show how to find a strategy that attains any equilibrium value in the set. The remainder of the chapter describes details of APS's formulation as applied in our setting. We shall see why APS want to get their hands on the entire set of equilibrium values.

![Figure 24.4.1](../images/chapter24/fig24-4-1-continuation-mapping.png)

*Figure 24.4.1: Mapping of continuation values $(v_1,v_2)$ into values $v$ in the infinitely repeated version of the taxation example. The solid curve depicts $v=(1-\delta)u[\ell(\tau),\ell(\tau),\tau]+\delta v_1$. The dashed curve is the right side of the incentive constraint, $v\geq(1-\delta)u\{\ell(\tau),\ell(\tau),H[\ell(\tau)]\}+\delta v_2$, where $H$ is the government's best response function. The part of the solid curve that is above the dashed curve shows competitive equilibrium values that are sustainable for continuation values $(v_1,v_2)$. The parameterization is $\alpha=0.3$ and $\delta=0.8$, and the continuation values are set as $(v_1,v_2)=(-0.6,-0.63)$.*

#### 24.4.2. Etymology of ‘dynamic programming squared’

Why do we call it ‘dynamic programming squared’? There are two reasons.

1. The construction works by mapping *two* continuation values into one, in contrast to ordinary dynamic programming, which maps *one* continuation value tomorrow into one value function today.
2. A continuation value plays a double role, one as a promised value that summarizes expectations of the rewards associated with future outcomes, another as a state variable that summarizes the history of past outcomes. In the present setting, a subgame perfect equilibrium strategy profile can be represented recursively in terms of an initial value $v_1\in\mathbb{R}$ and the following 3-tuple of functions:

$$x_t=z^h(v_t)$$

$$y_t=z^g(v_t)$$

$$v_{t+1}=\mathcal{V}(v_t,x_t,\eta_t),\ \forall\eta_t\in Y,$$

the first two of which map a promised value into a private sector decision and a government action, while the third maps a promised value and an action pair into a promised value to carry into tomorrow. By iterating these functions, we can deduce that the triple of functions $z^h,z^g,\mathcal{V}$ induces a strategy profile that maps histories of outcomes into sequences of outcomes. The capacity to represent a subgame perfect equilibrium recursively affords immense simplifications in terms of the number of functions we must carry.

> **[Note 1]**　Consider two extensive-form versions of the “battle of the sexes” game described by Kreps (1990), one in which the man chooses first, the other in which the woman chooses first. Backward induction recovers different outcomes in these two different games. Though they share the same choice sets and payoffs, these are different games.

> **[Note 2]**　Barro and Gordon (1983a, 1983b) are early contributors to this literature. See Kenneth Rogoff (1989) for a survey.

> **[Note 3]**　This chapter closely follows Stacchetti (1991), who applies Abreu, Pearce, and Stacchetti (1986, 1990) to a more general class of models than that treated here. Stacchetti also studies a class of setups in which the private sector observes only a noise-ridden signal of the government's actions.

> **[Note 4]**　For descriptions of theories of credible government policy, see Chari and Kehoe (1990), Stokey (1989, 1991), Rogoff (1989), and Chari, Kehoe, and Prescott (1989). For applications of the framework of Abreu, Pearce, and Stacchetti, see Chang (1998) and Phelan and Stacchetti (1999).

> **[Note 5]**　The discrete-choice examples given later violate some of these assumptions in non essential ways.

> **[Note 6]**　See the definition of a rational expectations equilibrium in chapter 7.

> **[Note 7]**　Much of the language of this chapter is borrowed from game theory, but the object under study is not a game, because we do not specify all of the objects that formally define a game. In particular, we do not specify the payoffs to all agents for all feasible choices. We only specify the payoffs $u(\xi,x,y)$ where each private agent chooses the same value of $\xi$.

> **[Note 8]**　If there are multiple Nash equilibria, it is sometimes possible to sustain a better-than-Nash equilibrium outcome for a while in a finite horizon economy. See exercise 24.1, which uses an idea of Benoit and Krishna (1985).
