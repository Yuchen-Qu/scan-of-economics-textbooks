---
title: "Chapter 22 Equilibrium without Commitment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "998-1025"
printed_pages: "959-986"
transcribed: "2026-12-24"
---

As an example, let the current consumption and continuation value of the type 1 household be $\bar c_k$ and $v(\bar c_k)=\hat v$, and suppose that the household next period realizes the endowment $\bar y_{k+1}$. It follows that the participation constraint of the type 1 household is binding and that the optimal solution in (22.8.1) is to award the household a consumption level $\underline c_{k+1}$ and continuation value $v(\underline c_{k+1})$. That is, the household is induced not to defect into autarky by increasing its consumption, $\underline c_{k+1}>\bar c_k$, but its continuation value is kept unchanged, $v(\underline c_{k+1})=\hat v$. Suppose next that the type 1 household experiences $\bar y_k$ in the following period. This time it will be the participation constraint of the type 2 households that binds and the optimal solution in (22.8.1) prescribes that the type 1 household is awarded consumption $\bar c_k$ and continuation value $v(\bar c_k)=\hat v$. Hence, only consumption levels but not continuation values are adjusted in these two realizations with alternating binding participation constraints.

We use a three-state example in section 22.11 to elaborate on the point that even though an incoming continuation value lies in the interior of the range of permissible continuation values in (22.7.1f), a binding participation constraint still might not trigger a change in the outgoing continuation value because there may not exist any efficient way to deliver a changed continuation value. Continuation values that do not respond to binding participation constraints are a manifestation of the possibility that the Pareto frontier $P(\cdot)$ need not be differentiable everywhere on the interval $[v_{\mathrm{aut}},v_{\max}]$, as shown in section 22.8.2.

### 22.10. A two-state example: amnesia overwhelms memory

In this example and the three-state example of the following section, we use the term “continuation value” to denote the state variable of Kocherlakota (1996b) as described in the preceding section.[9] That is, at the end of a period, the continuation value $v$ is the promised expected utility to the type 1 agent that will be delivered at the start of the next period.

> **[Note 9]**　See Krueger and Perri (2003b) for another analysis of a two-state example.

Assume that there are only two possible endowment realizations, $S=2$, with $\{\bar y_1,\bar y_2\}=\{1-\bar y,\bar y\}$, where $\bar y\in(.5,1)$. Each endowment realization is equally likely to occur, $\{\Pi_1,\Pi_2\}=\{0.5,0.5\}$. Hence, the two types of agents face the same $ex$ $ante$ welfare level in autarky,

$$v_{\mathrm{aut}}=\frac{.5}{1-\beta}\big[u(\bar y)+u(1-\bar y)\big].$$

We will focus on parameterizations for which there exist no first-best sustainable allocations (i.e., $\bar c_{\min}<\underline c_{\max}$, which here amounts to $\bar c_1<\underline c_2$). An efficient allocation will then asymptotically enter the ergodic consumption set in (22.6.4) that here is given by two points, $\{\bar c_1,\underline c_2\}$. Because of the symmetry in preferences and endowments, it must be true that $\underline c_2=1-\bar c_1\equiv\bar c$, where we let $\bar c$ denote the consumption allocated to an agent whose participation constraint is binding and $1-\bar c$ be the consumption allocated to the other agent.

Before determining the optimal values $\{1-\bar c,\bar c\}$, we will first verify that any such stationary allocation delivers the same continuation value to both types of agent. Let $v^+$ be the continuation value for the consumer who last received a high endowment and let $v^-$ be the continuation value for the consumer who last received a low endowment. The promise-keeping constraint for $v^+$ is

$$v^+=.5\big[u(\bar c)+\beta v^+\big]+.5\big[u(1-\bar c)+\beta v^-\big]$$

and the promise-keeping constraint for $v^-$ is

$$v^-=.5\big[u(\bar c)+\beta v^+\big]+.5\big[u(1-\bar c)+\beta v^-\big].$$

Notice that the promise-keeping constraints make $v^+$ and $v^-$ identical. Therefore, there is a unique stationary continuation value $\bar v\equiv v^+=v^-$ that is independent of the current period endowment, as established in section 22.9.1 for $S=2$. Setting $v^+=v^-=\bar v$ in one of the two equations above and solving gives the stationary continuation value:

$$\bar v=\frac{.5}{1-\beta}\big[u(\bar c)+u(1-\bar c)\big]. \tag{22.10.1}$$

To determine the optimal $\bar c$ in this two-state example, we use the following two facts. First, $\bar c$ is the lower bound of the consumption interval $[\underline c_2,\bar c_2]$; $\bar c$ is the consumption level that should be awarded to the type 1 agent when she experiences the highest endowment $\bar y_2=\bar y$ and we want to maximize the welfare of the type 2 agent subject to the type 1 agent’s participation constraint. Second, $\bar c$ belongs also to the ergodic set $\{\bar c_1,\underline c_2\}$ that characterizes the stationary efficient allocation, and we know that the associated efficient continuation values are then the same for all agents and given by $\bar v$ in (22.10.1). The maximization problem above can therefore be written as

$$\max_{\bar c}\ u(1-\bar c)+\beta\bar v \tag{22.10.2a}$$

subject to

$$u(\bar c)+\beta\bar v-\big[u(\bar y)+\beta v_{\mathrm{aut}}\big]\geq 0, \tag{22.10.2b}$$

where $\bar v$ is given by (22.10.1). We graphically illustrate how $\bar c$ is chosen in order to maximize (22.10.2a) subject to (22.10.2b) in Figures 22.10.1 and 22.10.2 for utility function $(1-\gamma)^{-1}c^{1-\gamma}$ and parameter values $(\beta,\gamma,\bar y)=(.85,1.1,.6)$. It can be verified numerically that $\bar c=.536$. Figure 22.10.1 shows (22.10.2a) as a decreasing function of $\bar c$ in the interval $[.5,.6]$. Figure 22.10.2 plots the left side of (22.10.2b) as a function of $\bar c$. Values of $\bar c$ for which the expression is negative are not sustainable (i.e., values less than .536). Values of $\bar c$ for which the expression is nonnegative are sustainable. Since the welfare of the agent with a low endowment realization in (22.10.2a) is decreasing as a function of $\bar c$ in the interval $[.5,.6]$, the best sustainable value of $\bar c$ is the lowest value for which the expression in (22.10.2b) is nonnegative. This value for $\bar c$ gives the most risk sharing that is compatible with the participation constraints.

![Figure 22.10.1](../images/chapter22/fig22-10-1-welfare-low-endowment.png)

*Figure 22.10.1: Welfare of the agent with low endowment as a function of $\bar c$.*

![Figure 22.10.2](../images/chapter22/fig22-10-2-participation-constraint-gap.png)

*Figure 22.10.2: The participation constraint is satisfied for values of $\bar c$ for which the difference $u(\bar c)+\beta\bar v-[u(\bar y)+\beta v_{\mathrm{aut}}]$ plotted here is positive.*

#### 22.10.1. Pareto frontier

It is instructive to find the entire set of sustainable values $V$. In addition to the value $\bar v$ above associated with a stationary sustainable allocation, other values can be sustained, for example, by promising a value $\hat v>\bar v$ to a type 1 agent who has yet to receive a low endowment realization. Thus, let $\hat v$ be a promised value to such a consumer and let $c^+$ be the consumption assigned to that consumer in the event that his endowment is high. Then promise keeping for the two types of agents requires

$$\hat v=.5\big[u(c^+)+\beta\hat v\big]+.5\big[u(1-\bar c)+\beta\bar v\big], \tag{22.10.3a}$$

$$P(\hat v)=.5\big[u(1-c^+)+\beta P(\hat v)\big]+.5\big[u(\bar c)+\beta\bar v\big]. \tag{22.10.3b}$$

If the type 1 consumer receives the high endowment, sustainability of the allocation requires

$$u(c^+)+\beta\hat v\geq u(\bar y)+\beta v_{\mathrm{aut}}, \tag{22.10.4a}$$

$$u(1-c^+)+\beta P(\hat v)\geq u(1-\bar y)+\beta v_{\mathrm{aut}}. \tag{22.10.4b}$$

If the type 2 consumer receives the high endowment, awarding him $\bar c,\bar v$ automatically satisfies the sustainability requirements because these are already built into the construction of the stationary sustainable value $\bar v$.

Let’s solve for the $highest$ sustainable initial value of $\hat v$, namely, $v_{\max}$. To do so, we must solve the three equations formed by the promise-keeping constraints (22.10.3a) and (22.10.3b) and the participation constraint (22.10.4b) of a type 2 agent when it receives $1-\bar y$ at equality:

$$u(1-c^+)+\beta P(\hat v)=u(1-\bar y)+\beta v_{\mathrm{aut}}. \tag{22.10.5}$$

Equation (22.10.3b) and (22.10.5) are two equations in $(c^+,P(v_{\max}))$. After solving them, we can solve (22.10.3a) for $v_{\max}$. Substituting (22.10.5) into (22.10.3b) gives

$$P(v_{\max})=.5\big[u(1-\bar y)+\beta v_{\mathrm{aut}}\big]+.5\big[u(\bar c)+\beta\bar v\big]. \tag{22.10.6}$$

But from the participation constraint of a high endowment household in a stationary allocation, recall that $u(\bar c)+\beta\bar v=u(\bar y)+\beta v_{\mathrm{aut}}$. Substituting this into (22.10.6) and rearranging gives

$$P(v_{\max})=v_{\mathrm{aut}}$$

and therefore by (22.10.5), $c^+=\bar y$.[10] Solving (22.10.3a) for $v_{\max}$ we find

$$v_{\max}=\frac{1}{2-\beta}\big[u(\bar y)+u(1-\bar c)+\beta\bar v\big]. \tag{22.10.7}$$

> **[Note 10]**　According to our general characterization of the $ex$ $ante$ division of the gains of an efficient contract in section 22.5, it can be viewed as determined by an implicit initial consumption level $c_\triangle\in[\bar y_1,\bar y_S]$. Notice that the present calculations have correctly computed the upper bound of that interval for our two-state example, $\bar y_S=\bar y_2\equiv\bar y$.

Now let us study what happens when we set $v\in(\bar v,v_{\max})$ and drive $v$ toward $\bar v$ from above. Totally differentiating (22.10.3a) and (22.10.3b), we find

$$\frac{dP(\hat v)}{d\hat v}=-\frac{u'(1-c^+)}{u'(c^+)}.$$

Evidently

$$\lim_{v\downarrow\bar v}\frac{dP(v)}{dv}=-\frac{u'(1-\bar c)}{u'(\bar c)}<-1.$$

By symmetry,

$$\lim_{v\uparrow\bar v}\frac{dP(v)}{dv}=-\frac{u'(\bar c)}{u'(1-\bar c)}>-1.$$

Thus, there is a kink in the value function $P(v)$ at $v=\bar v$. At $\bar v$, the value function is not differentiable as established in section 22.8.2 when two adjacent consumption intervals are disjoint. At $\bar v$, $P'(v)$ exists only in the sense of a subgradient in the interval $[-u'(1-\bar c)/u'(\bar c),-u'(\bar c)/u'(1-\bar c)]$. Figure 22.10.3 depicts the kink in $P(v)$.

![Figure 22.10.3](../images/chapter22/fig22-10-3-kink-pareto-frontier.png)

*Figure 22.10.3: The kink in $P(v)$ at the stationary value of $v$ for the two-state symmetric example.*

#### 22.10.2. Interpretation

Recall our characterization of the optimal consumption dynamics in (22.4.3). Consumption remains unchanged between periods when neither participation constraint binds, and hence the efficient contract displays memory or history dependence. When either of the participation constraints binds, history dependence is limited to selecting either the lower or the upper bound of a consumption range $[\underline c_j,\bar c_j]$, where the range and its bounds are functions of the current endowment realization $\bar y_j$. After someone’s participation constraint has once been binding, history becomes irrelevant, because past consumption has no additional impact on the level of current consumption.

In our two-state example, there are only two consumption ranges, $[\bar c_1,\underline c_1]$ and $[\underline c_2,\bar c_2]$. And as a consequence, the asymptotic consumption distribution has only two points, $\bar c_1$ and $\underline c_2$ (or in our notation, $1-\bar c$ and $\bar c$). It follows that history becomes irrelevant because consumption is then determined by the endowment realization. Thus, it can be said that “amnesia overwhelms memory” in this example, and the asymptotic distribution of continuation values becomes degenerate with a single point $\bar v$.[11]

> **[Note 11]**　If we adopt the recursive formulation of Thomas and Worrall in (22.3.1), amnesia manifests itself as a time-invariant state vector $[x_1,x_2]$ where $x_1=u(1-\bar c)-u(1-\bar y)+\beta[\bar v-v_{\mathrm{aut}}]$ and $x_2=u(\bar c)-u(\bar y)+\beta[\bar v-v_{\mathrm{aut}}]$.

### 22.11. A three-state example

As the two-state example stresses, any variation of continuation values in an efficient allocation requires that the environment be such that when a household’s participation constraint is binding, the planner has room to increase both the current consumption and the continuation value of that household. In the stationary allocation in the two-state example, there is no room to adjust the continuation value because of the restrictions that promise keeping imposes. We now analyze the stationary allocation of a three-state ($S=3$) example in which the environment still limits the planner’s ability to manipulate continuation values, but nevertheless sometimes allows adjustments in the continuation value.

Thus, consider an environment in which $S=3$. We assume that the distributions of $y_t$ and $1-y_t$ are identical. In particular, we let $\{\bar y_1,\bar y_2,\bar y_3\}=\{1-\bar y,0.5,\bar y\}$ and $\{\Pi_1,\Pi_2,\Pi_3\}=\{\Pi/2,1-\Pi,\Pi/2\}$ where $\bar y\in(.5,1]$ and $\Pi\in[0,1]$. Given parameter values such that there is no first-best sustainable allocation (i.e., $\bar c_1<\underline c_3$), we will study the efficient allocation that is attained asymptotically. According to (22.6.4), this ergodic consumption set is given by

$$\big\{[\bar c_1,\underline c_3]\bigcap\{\bar c_1,\underline c_2,\bar c_2,\underline c_3\}\big\}, \tag{22.11.1}$$

which contains at least two points $(\bar c_1,\underline c_3)$ and maybe two additional points $(\underline c_2,\bar c_2)$.

When there are no first-best sustainable allocations, the efficient stationary allocation must be such that the participation constraints of a type 1 person and a type 2 person bind in state 3 and state 1, respectively. Let $\bar c\in[0.5,1]$ and $\bar w^+$ be the consumption and continuation value allocated to the agent whose participation constraint is binding because his endowment is equal to $\bar y$:

$$u(\bar c)+\beta\bar w^+=u(\bar y)+\beta v_{\mathrm{aut}}. \tag{22.11.2}$$

In such a state, the agent whose participation constraint is not binding consumes $1-\bar c$ and is assigned continuation value $\bar w^-$. Because of the assumed symmetries with respect to preferences and endowments, we have $\bar c=\underline c_3=1-\bar c_1$.

The consumption allocation in state 2 depends on the different promised continuation values with which agents enter a period. The symmetry in our environment and the existence of only three states imply that there is a single consumption level $\hat c$ that is granted to the type of person that last realized the highest endowment $\bar y$. Let $\hat w^+$ be the continuation value that in state 2 is allocated to the type of person that last received endowment $\bar y$. According to our earlier characterization of an efficient allocation, the agents who realize the highest endowment $\bar y$ are induced not to defect into autarky by granting them both higher current consumption and a higher continuation value. Hence, state 2 is “payback time” for the agents who were promised a higher continuation value and it must be true that $\hat c\in[0.5,1]$. In state 2, the type of person that did not last receive $\bar y$ is allocated consumption $1-\hat c$ and continuation value $\hat w^-$. The participation constraint of this type of person might conceivably be binding in state 2,

$$u(1-\hat c)+\beta\hat w^-\geq u(0.5)+\beta v_{\mathrm{aut}}. \tag{22.11.3}$$

According to the optimal consumption dynamics in (22.4.3), we know that $\hat c=\min\{\bar c,\bar c_2\}$. That is, a person who had the highest endowment realization $\bar y$ with associated consumption level $\bar c$ will retain that consumption level when moving into state 2 ($\hat c=\bar c$) unless the participation constraint of the other agent becomes binding in state 2. In the latter case, the person who had the highest endowment realization is awarded consumption $\hat c=\bar c_2$ in state 2 and the participation constraint for the other person in (22.11.3) will hold with strict equality.

While there can exist four different consumption levels in the efficient stationary allocation, $\{1-\bar c,1-\hat c,\hat c,\bar c\}$, it is possible to have at most two distinct continuation values:

$$\bar w^+=\hat w^+=(\Pi/2)\big[u(\bar c)+\beta\bar w^+\big]+(1-\Pi)\big[u(\hat c)+\beta\hat w^+\big]+(\Pi/2)\big[u(1-\bar c)+\beta\bar w^-\big], \tag{22.11.4a}$$

$$\bar w^-=\hat w^-=(\Pi/2)\big[u(\bar c)+\beta\bar w^+\big]+(1-\Pi)\big[u(1-\hat c)+\beta\hat w^-\big]+(\Pi/2)\big[u(1-\bar c)+\beta\bar w^-\big]. \tag{22.11.4b}$$

As can be seen on the right side of (22.11.4a), the expressions for $\bar w^+$ and $\hat w^+$ are the same, and so $\bar w^+=\hat w^+\equiv w^+$. The same holds true for $\bar w^-$ and $\hat w^-$ in (22.11.4b), and hence $\bar w^-=\hat w^-\equiv w^-$. By manipulating equations (22.11.4), we can express the two continuation values in terms of $(\bar c,\hat c)$:

$$w^+=\left\{(\Pi/2)[1+\beta\kappa\Pi/2][u(\bar c)+u(1-\bar c)]+(1-\Pi)[u(\hat c)+\beta\kappa\Pi u(1-\hat c)/2]\right\}\cdot\left\{[1-\beta(1-\Pi)](1-\beta)\kappa\right\}^{-1} \tag{22.11.5a}$$

$$w^-=w^+-\frac{1-\Pi}{1-\beta(1-\Pi)}[u(\hat c)-u(1-\hat c)], \tag{22.11.5b}$$

where $\kappa=[1-(1-\Pi/2)\beta]^{-1}$.

To determine the optimal $\{\bar c,\hat c\}$ in this three-state example, it is helpful to focus on a state in which the agents realize different endowments, say, state 3 in which the type 1 agent realizes the highest endowment $\bar y$ and is awarded consumption level $\bar c$. We can then exploit the following two facts. First, $\bar c$ is the lower bound of the consumption interval $[\underline c_3,\bar c_3]$, so $\bar c$ is the consumption level that should be awarded to the type 1 agent when she experiences the highest endowment $\bar y_3=\bar y$ and we want to maximize the welfare of the type 2 agent subject to the type 1 agent’s participation constraint. Second, $\bar c$ belongs also to the ergodic set in (22.11.1) that characterizes the stationary efficient allocation, and we know that the associated efficient continuation values are $w^+$ for the agents with high endowment and $w^-$ for the other agents. By invoking functions (22.11.5) that express these continuation values in terms of $\{\bar c,\hat c\}$ and by using participation constraint (22.11.2) that determines permissible values of $\hat c$, the optimization problem above becomes:

$$\max_{\bar c,\hat c}\ u(1-\bar c)+\beta w^- \tag{22.11.6a}$$

subject to

$$u(\bar c)+\beta w^+-\big[u(\bar y)+\beta v_{\mathrm{aut}}\big]\geq 0 \tag{22.11.6b}$$

$$u(1-\hat c)+\beta w^--\big[u(0.5)+\beta v_{\mathrm{aut}}\big]\geq 0, \tag{22.11.6c}$$

where $w^-$ and $w^+$ are given by (22.11.5).

To illustrate graphically how an efficient stationary allocation $\{\bar c,\hat c\}$ can be computed from optimization problem (22.11.6), we assume a utility function $c^{1-\gamma}/(1-\gamma)$ and parameter values $(\beta,\gamma,\Pi,\bar y)=(0.7,1.1,0.6,0.7)$. It should now be evident that we can restrict attention to consumption levels $\bar c\in[0.5,\bar y]$ and $\hat c\in[0.5,\bar c]$. Figure shows the sets $(\bar c,\hat c)\in[0.5,\bar y]\times[0.5,\bar c]$ that satisfy participation constraint (22.11.6b) and (22.11.6c), respectively. The intersection of these sets is depicted in Figure 22.11.2 where the circle indicates the efficient stationary allocation that maximizes (22.11.6a).

![Figure 22.11.1](../images/chapter22/fig22-11-1-participation-set-panels.png)

*Figure 22.11.1: Left panel: Pairs of $(\bar c,\hat c)$ that satisfy $u(\bar c)+\beta w^+\geq u(\bar y)+\beta v_{\mathrm{aut}}$. Right panel: Pairs of $(\bar c,\hat c)$ that satisfy $u(1-\hat c)+\beta w^-\geq u(0.5)+\beta v_{\mathrm{aut}}$.*

![Figure 22.11.2](../images/chapter22/fig22-11-2-sustainable-set-circle.png)

*Figure 22.11.2: Pairs of $(\bar c,\hat c)$ that satisfy $u(\bar c)+\beta w^+\geq u(\bar y)+\beta v_{\mathrm{aut}}$ and $u(1-\hat c)+\beta w^-\geq u(0.5)+\beta v_{\mathrm{aut}}$. The efficient stationary allocation within this set is marked with a circle.*

#### 22.11.1. Perturbation of parameter values

We also compute efficient stationary allocations for different values of $\Pi\in[0,1]$ while retaining all other parameter values. As a function of $\Pi$, the two panels of Figure 22.11.3 depict consumption levels and continuation values, respectively. For low values of $\Pi$, we see that there cannot be any risk sharing among the agents, so that autarky is the only sustainable allocation. The explanation for this is as follows. Given a low value of $\Pi$, an agent who has realized the high endowment $\bar y$ is heavily discounting the insurance value of any transfer in a future state when her endowment might drop to $1-\bar y$ because such a state occurs only with a small probability equal to $\Pi/2$. Hence, in order for that agent to surrender some of her endowment in the current period, she must be promised a significant combined payoff in that unlikely event of a low endowment in the future and a positive transfer in the most common state 2. But such promises are difficult to make compatible with participation constraints, because all agents will be discounting the value of any insurance arrangement as soon as the common state 2 is realized since then there is once again only a small probability of experiencing anything else.

When the probability of experiencing extreme values of the endowment realization is set sufficiently high, there exist efficient allocations that deliver risk sharing. When $\Pi$ exceeds 0.4 in the left panel of Figure 22.11.3, the lucky agent is persuaded to surrender some of her endowment, and her consumption becomes $\bar c<\bar y$. The lucky agent is compensated for her sacrifice not only through the insurance value of being entitled to an equivalent transfer in the future when she herself might realize the low endowment $1-\bar y$ but also through a higher consumption level in state 2, $\hat c>0.5$.[12] In fact, if the consumption smoothing motive could operate unhindered in this situation, the lucky agent’s consumption would indeed by equalized across states. But what hinders such an outcome is the participation constraint of the unlucky agent when entering state 2. It must be incentive compatible for that earlier unlucky agent to give up parts of her endowment in state 2 when both agents now have the same endowment and the value of the insurance arrangement lies in the future. Notice that this participation constraint of the earlier unlucky agent is no longer binding in our example when $\Pi$ is greater than 0.94, because the efficient allocation prescribes $\hat c=\bar c$. In terms of Thomas and Worrall’s characterization of the optimal consumption dynamics, the parameterization is then such that $\bar c_2>\underline c_3$ and the ergodic set in (22.11.1) is given by $\{\bar c_1,\underline c_3\}$ or, in our notation, by $\{1-\bar c,\bar c\}$.

> **[Note 12]**　Recall that we established in section 22.4.4 that $all$ consumption intervals are nongenerate if there is risk sharing. We can use this fact to prove that as soon as the parameter value for $\Pi$ exceeds the critical value where risk sharing becomes viable, it follows that $\hat c=\bar c_2>\bar y_2=0.5$.

The fact that the efficient allocation raises the consumption of the lucky agent in future realizations of state 2 is reflected in the spread of continuation values in the right panel of Figure 22.11.3. The spread vanishes only in the limit when $\Pi=1$ because then the three-state example turns into our two-state example of the preceding section where there is only a single continuation value. But while the planner is able to vary continuation values in the three-state example, there remains an important limitation to when those continuation values can be varied. Consider a parameterization with $\Pi\in(0.4,0.94)$ for which we know that $\hat c<\bar c$ in Figure 22.11.3. The agent who last experienced the highest endowment $\bar y$ is consuming $\hat c$ in state 2 in the efficient stationary allocation, and is awarded continuation value $w^+$. Suppose now that agent once again realizes the highest endowment $\bar y$ and his participation constraint becomes binding.

![Figure 22.11.3](../images/chapter22/fig22-11-3-consumption-continuation-panels.png)

*Figure 22.11.3: Left panel: Consumption levels as a function of $\Pi$. The solid line depicts $\bar c$, i.e., consumption in states 1 and 3 of a person who realizes the highest endowment $\bar y$. The dashed line depicts $\hat c$, i.e., consumption in state 2 of the type of person that was the last one to have received $\bar y$. Right panel: Continuation values as a function of $\Pi$. The solid line depicts $w^+$, i.e., continuation value of the type of person that was the last one to have received $\bar y$. The dashed line is the continuation value of the other type of person, i.e., $w^-$.*

To prevent him from defecting to autarky, the planner responds by raising his consumption to $\bar c(>\hat c)$ but keeps his continuation value unchanged at $w^+$. In other words, the optimal consumption dynamics in the efficient stationary allocation leaves no room for increasing the continuation value further. The unchanging continuation value is a reflection of the nondifferentiability of the Pareto frontier at $v=w^+$.

#### 22.11.2. Pareto frontier

As described in section 22.8, the $ex$ $ante$ division of the gains from an efficient contract can be viewed as determined by an implicit initial consumption level, $c_\triangle\in[\bar y_1,\bar y_S]$. In our symmetric environment, it is sufficient to focus on half of this range because the other half will just be the mirror image of those computations. Let us therefore compute the Pareto frontier for $c_\triangle\in[0.5,\bar y_3]\equiv[0.5,\bar y]$. We assume a parameterization such that the consumption intervals, $\{[\underline c_j,\bar c_j]\}_{j=1}^3$, are disjoint, i.e., the parameterization is such that $\hat c<\bar c$, which corresponds to a parameterization with $\Pi\in(0.4,0.94)$ in the left panel of Figure 22.11.3.

First, we study the formulas for computing $v$ and $P(v)$ in the range $c_\triangle\in[0.5,\hat c]$:

$$v=\frac{\Pi}{2}\big\{u(1-\bar c)+\beta w^-\big\}+(1-\Pi)\big\{u(c_\triangle)+\beta v\big\}+\frac{\Pi}{2}\big\{u(\bar c)+\beta w^+\big\},$$

$$P(v)=\frac{\Pi}{2}\big\{u(\bar c)+\beta w^+\big\}+(1-\Pi)\big\{u(1-c_\triangle)+\beta P(v)\big\}+\frac{\Pi}{2}\big\{u(1-\bar c)+\beta w^-\big\}.$$

When the type 1 agent is assigned an implicit initial consumption level $c_\triangle\in[0.5,\hat c]$, her consumption is indeed equal to $c_\triangle$ for any initial uninterrupted string of realizations of state 2 with some continuation value $v$, and the corresponding consumption of the type 2 agent is $1-c_\triangle$ with an associated continuation value $P(v)$. But as soon as either state 1 or state 3 is realized for the first time, the updating rules in (22.4.3) imply that the economy enters the ergodic set of the efficient stationary allocation. In particular, if state 1 is realized and the participation constraint of the type 2 agent becomes binding, the type 1 agent is awarded consumption $\bar c_1\equiv1-\bar c$ and continuation value $w^-$ while the type 2 agent consumes $1-\bar c_1\equiv\bar c$ with continuation value $P(w^-)=w^+$. But if state 3 is realized and the participation constraint of the type 1 agent becomes binding, the type 1 agent is awarded consumption $\underline c_3\equiv\bar c$ and continuation value $w^+$ while the type 2 agent consumes $1-\underline c_3\equiv1-\bar c$ with continuation value $P(w^+)=w^-$. Given implicit initial consumption level $c_\triangle$, we can solve for the initial welfare assignment $\{v,P(v)\}$.

![Figure 22.11.4](../images/chapter22/fig22-11-4-pareto-frontier-three-state.png)

*Figure 22.11.4: Pareto frontier $P(v)$ for the three-state symmetric example. Kinks occur at coordinates $(v,P(v))=(w^-,w^+)$ and $(v,P(v))=(w^+,w^-)$.*

We can use updating rules (22.4.3) to get formulas for computing $v$ and $P(v)$ in the range $c_\triangle\in[\bar c,\bar y]$:

$$v=\frac{\Pi}{2}\big\{u(1-\bar c)+\beta w^-\big\}+(1-\Pi)\big\{u(\hat c)+\beta w^+\big\}+\frac{\Pi}{2}\big\{u(c_\triangle)+\beta v\big\},$$

$$P(v)=\frac{\Pi}{2}\big\{u(\bar c)+\beta w^+\big\}+(1-\Pi)\big\{u(1-\bar c)+\beta w^-\big\}+\frac{\Pi}{2}\big\{u(1-c_\triangle)+\beta P(v)\big\}.$$

Concerning the remaining range of implicit initial consumption levels $c_\triangle\in(\hat c,\bar c)$, we can immediately verify that either pair of equations above can be used when setting $c_\triangle=\hat c$ in the first pair of equations or $c_\triangle=\bar c$ in the second pair of equations. Hence, the initial welfare assignment is the same for implicit initial consumption $c_\triangle\in[\hat c,\bar c]$, and it is given by $\{w^+,P(w^+)\}$. At this point in Figure 22.11.4 the Pareto frontier becomes nondifferentiable.

### 22.12. Empirical motivation

Kocherlakota was interested in the case of perpetual imperfect risk sharing because he wanted to use his model to think about the empirical findings from panel studies by Mace (1991), Cochrane (1991), and Townsend (1994). Those studies found that, after conditioning on aggregate income, individual consumption and earnings are positively correlated, belying the risk-sharing implications of the complete markets models with recursive utility of the type we studied in chapter 8. So long as no first-best allocation is sustainable, the action of the occasionally binding participation constraints lets the model with two-sided lack of commitment reproduce that positive conditional covariation. In recent work, Albarran and Attanasio (2003) and Kehoe and Perri (2003a, 2003b) pursue more implications of models like Kocherlakota’s.

### 22.13. Generalization

Our formal analysis has followed the approach taken by Thomas and Worrall (1988). We have converted the risk-neutral firm into a risk-averse household, as suggested by Kocherlakota (1996b). Another difference is that our analysis is cast in a general equilibrium setting while Thomas and Worrall formulate a partial equilibrium model where the firm implicitly has access to an outside credit market with a given gross interest rate of $\beta^{-1}$ when maximizing the expected present value of profits. However, this difference is not material, since an efficient contract is such that wages never exceed output.[13] Hence, Thomas and Worrall’s (1988) analysis can equally well be thought of as a general equilibrium analysis.

> **[Note 13]**　The outcome that efficient wages do not exceed output in Thomas and Worrall’s (1988) analysis is related to our ability to solve optimization problem (22.3.1) without imposing nonnegativity constraints on consumption. See footnote 5.

Ligon, Thomas, and Worrall (2002) further generalize the environment by assuming that the endowment follows a Markov process. This allows for the possibility of both aggregate and idiosyncratic risk and serial correlation. The efficient contract is characterized by an updating rule for the ratio of the marginal utilities of the two households that resembles our updating rule for consumption in (22.4.3). Each state of nature is associated with a particular interval of permissible ratios of marginal utilities. Given the current state and the previous period’s ratio of marginal utilities, the new ratio lies within the interval associated with the current state, such that the change is minimized. That is, if last period’s ratio falls outside of the current interval, then the ratio must change to an endpoint of the current interval, and one of the households will be constrained. But whenever possible, the ratio is kept constant over time.

This is consistent with our analysis in chapter 8 of competitive equilibria with complete markets (and full commitment). Expression (8.5.5) states that these unconstrained first-best allocations are such that ratios of marginal utilities between pairs of agents are constant across all histories and dates.

### 22.14. Decentralization

By imposing constraints on each household’s budget sets above and beyond those imposed by the standard household’s budget constraint, Kehoe and Levine (1993) describe how to decentralize the optimal allocation in an economy like Kocherlakota’s with complete competitive markets at time 0. Thus, let $q_t^0(h_t)$ be the Arrow-Debreu time 0 price of a unit of time $t$ consumption after history $h_t$. The two households’ budget constraints are

$$\sum_{t=0}^{\infty}\sum_{h_t}q_t^0(h_t)c_t(h_t)\leq\sum_{t=0}^{\infty}\sum_{h_t}q_t^0(h_t)y_t, \tag{22.14.1a}$$

$$\sum_{t=0}^{\infty}\sum_{h_t}q_t^0(h_t)(1-c_t(h_t))\leq\sum_{t=0}^{\infty}\sum_{h_t}q_t^0(h_t)(1-y_t). \tag{22.14.1b}$$

Kehoe and Levine augment these standard budget constraints with what were the planner’s “participation constraints” (22.2.1a), (22.2.1b), but which now have to be interpreted as exogenous restrictions on the households’ budget sets, one restriction for each consumer for each $t\geq0$ for each history $h_t$.

Adding those restrictions leaves the household’s budget sets convex. That allows all of the assumptions of the second welfare theorem to be fulfilled. That then implies that a competitive equilibrium (defined in the standard way to include optimization and market clearing, but with household budget sets being further restricted by (22.2.1)) will implement the planner’s optimal allocation.

Although mechanically this decentralization works like a charm, it can be argued that it conflicts with the spirit of a competitive equilibrium in which agents take prices as given and budget constraints are the only restrictions on agents’ consumption sets. Instead, participation constraints (22.2.1a) and (22.2.1b) are now modelled as direct restrictions on agents’ consumption possibility sets. Partly because of this controversial feature of the Kehoe-Levine decentralization, Alvarez and Jermann use another decentralization, one that imposes portfolio/solvency constraints and is cast in terms of sequential trading of Arrow securities. The endogenously determined solvency constraints are agent and state specific and ensure that the participation constraints are satisfied. We turn to the Alvarez-Jermann decentralization in the next section.

One can argue that the alternative decentralization simply converts one set of participation constraints into another. For both specifications, we have a substantial departure from a decentralized equilibrium under full commitment. When we remove the assumption of commitment, we assign a very demanding task to the “invisible hand” who now must not find market-clearing prices but must also check participation/solvency constraints for all agents and all states of the world.

### 22.15. Endogenous borrowing constraints

Alvarez and Jermann (2000) alter Kehoe and Levine’s decentralization to attain a model with sequentially complete markets in which households face what can be interpreted as endogenous borrowing constraints. Essentially, they accomplish this by showing how the standard quantity constraints on Arrow securities (see chapter 8) can be appropriately tightened to implement the optimal allocation as constrained by the participation constraints. Their idea is to find borrowing constraints tight enough to make the highest endowment agents adhere to the allocation, while letting prices alone prompt lower endowment agents to go along with it.

For expositional simplicity, we let $y_i(y)$ denote the endowment of a household of type $i$ when a representative household of type 1 receives $y$. Recall the earlier assumption that $[y_1(y),y_2(y)]=(y,1-y)$. The state of the economy is the current endowment realization $y$ and the beginning-of-period asset holdings $A=(A_1,A_2)$, where $A_i$ is the asset holding of a household of type $i$ and $A_1+A_2=0$. Because asset holdings add to zero, it is sufficient to use $A_1$ to characterize the wealth distribution. Define the state of the economy as

$$X=[y\quad A_1]'.$$

There is a complete set of markets in one-period Arrow securities. In particular, let $Q(X'|X)$ be the price of one unit of consumption in state $X'$ tomorrow given state $X$ today. A household of type $i$ with beginning-of-period assets $a$ can purchase and sell these securities subject to the budget constraint

$$c+\sum_{X'}Q(X'|X)a(X')\leq y^i(y)+a, \tag{22.15.1}$$

where $a(X')$ is the quantity purchased (if positive) or sold (if negative) of Arrow securities that pay one unit of consumption tomorrow if $X'$ is realized, and also subject to the borrowing constraints

$$a(X')\geq B^i(X'). \tag{22.15.2}$$

Notice that there is one constraint for each next period state $X'$ and that the borrowing constraints reflect history dependence through the presence of $A'$.

The Bellman equation for the household in the decentralized economy is

$$V^i(a,X)=\max_{c,\{a(X')\}_{X'\in\mathbf X}}\left\{u(c)+\beta\sum_{X'}V^i[a(X'),X']\Pi(X'|X)\right\}$$

subject to the budget constraint (22.15.1) and borrowing constraints (22.15.2). The equilibrium law of motion for the asset distribution, $A_1$ is embedded in the conditional distribution $\Pi(X'|X)$.

Alvarez and Jermann define a competitive equilibrium with borrowing constraints in a standard way, with the qualification that among the equilibrium objects are the borrowing constraints $B^i(X')$, functions that the households take as given. Alvarez and Jermann show how to choose the borrowing constraints to make the allocation that solves the planning problem be an equilibrium allocation. They do so by construction, identifying the elements of the borrowing constraints that are binding from having identified the states in the planning problem where one or another agent’s participation constraint is binding.

It is easy for Alvarez and Jermann to compute the equilibrium pricing kernel from the allocation that solves the planning problem. The pricing kernel satisfies

$$q(X'|X)=\max_{i=1,2}\beta\frac{u'[c^i(a',X')]}{u'[c^i(a,X)]}\Pi(X'|X), \tag{22.15.3}$$

where $c^i(a,X)$ is the consumption decision rule of a household of type $i$ with beginning-of-period assets $a$.[14] People with the highest valuation of an asset buy it. Buyers of state-contingent securities are unconstrained, so they equate their marginal rate of substitution to the price of the asset. At equilibrium prices, sellers of state-contingent securities will occasionally like to issue more, but are constrained from doing so by state-by-state restrictions on the amounts that they can sell. Thus, the intertemporal marginal rate of substitution of an agent whose participation constraint (or borrowing constraint) is not binding determines the pricing kernel.

> **[Note 14]**　For the two-state example with $\beta=.85$, $\gamma=1.1$, $\bar y=.6$, described in Figure 22.10.1, we computed that $\bar c=.536$, which implies that the risk-free interest rate is 1.0146. Note that with complete markets the risk-free claim would be $\beta^{-1}=1.1765$.

A binding participation constraint translates into a binding borrowing constraint in the previous period. A participation constraint for some state at $t$ restricts the amount of state-contingent debts that can be issued for that state at $t-1$. In effect, constrained and unconstrained agents have their own “personal interest rates” at which they are just indifferent between borrowing or lending an infinitesimally more. A constrained agent wants to consume more today at equilibrium prices (i.e., at the shadow prices (22.15.3) evaluated at the solution of the planning problem), and thus has a high personal interest rate. He would like to sell more of the state-contingent security than he is allowed to at the equilibrium state-date prices. An agent would like to sell state-contingent claims on consumption tomorrow in those states in which he will be well endowed tomorrow. But those high endowment states are also the ones in which he will have an incentive to default. He must be restrained from doing so by limiting the volume of debt that he is able to carry into those high endowment states. This limits his ability to smooth consumption across high and low endowment states. Thus, his consumption and continuation value increases when he enters one of those high endowment states precisely because he has been prevented from selling enough claims to smooth his consumption over time and across states.

From a general equilibrium perspective, when sellers of a state-contingent security are constrained with respect to the quantities that they can issue, it follows that the price is bid up when unconstrained buyers are competing for a smaller volume of that security. This tendency of lowering the yield on individual Arrow securities explains Alvarez and Jermann’s result that interest rates are lower, when compared to a corresponding complete markets economy, a property shared with the Bewley economies studied in chapter 18.[15]

> **[Note 15]**　In exercise 22.4, we ask the reader to compute the allocation and interest rate in such an economy.

Alvarez and Jermann study how the state-contingent prices (22.15.3) behave as they vary the discount factor and the stochastic process for $y$. They use the additional fluctuation in the stochastic discount factor injected by the participation constraints to explain some asset pricing puzzles. See Zhang (1997) and Lustig (2000, 2003) for further developments.

### 22.16. Concluding remarks

The model in this chapter assumes that the economy reverts to an autarkic allocation in the event that a household chooses to deviate from the allocation assigned in the contract. Of course, assigning autarky continuation values to everyone puts us inside the Pareto frontier and so is inefficient. In terms of sustaining an allocation, the important feature of the autarky allocation is just the continuation value that it assigns to an agent who is tempted to default, i.e., an agent whose participation constraint binds. Kletzer and Wright (2000) recognize that it can be possible to promise an agent who is tempted to default an autarky continuation value while giving those agents whose participation constraints aren’t binding enough to stay on the Pareto frontier. Continuation values that lie on the Pareto frontier are said to be renegotiation proof.

Further research about how to model the consequences of default in these settings is likely to be fruitful. By permitting coalitions of consumers to break away and thereafter share risks among themselves, Genicot and Ray (2003) refine a notion of sustainability in a multi-consumer economy.

### Exercises

#### *Exercise 22.1* **Lagrangian method with two-sided no commitment**

Consider the model of Kocherlakota with two-sided lack of commitment. Two consumers each have preferences $E_0\sum_{t=0}^{\infty}\beta^t u(c_i(t))$, where $u$ is increasing, twice differentiable, and strictly concave, and where $c_i(t)$ is the consumption of consumer $i$. The good is not storable, and the consumption allocation must satisfy $c_1(t)+c_2(t)\leq1$. In period $t$, consumer 1 receives an endowment of $y_t\in[0,1]$, and consumer 2 receives an endowment of $1-y_t$. Assume that $y_t$ is i.i.d. over time and is distributed according to the discrete distribution $\mathrm{Prob}(y_t=y_s)=\Pi_s$. At the start of each period, after the realization of $y_s$ but before consumption has occurred, each consumer is free to walk away from the loan contract.

**a.**　Find expressions for the expected value of autarky, before the state $y_s$ is revealed, for consumers of each type. (Note: These need not be equal.)

**b.**　Using the Lagrangian method, formulate the contract design problem of finding an optimal allocation that for each history respects feasibility and the participation constraints of the two types of consumers.

**c.**　Use the Lagrangian method to characterize the optimal contract as completely as you can.

#### *Exercise 22.2* **A model of Dixit, Grossman, and Gul (2000)**

For each date $t\geq0$, two political parties divide a “pie” of fixed size 1. Party 1 receives a sequence of shares $y=\{y_t\}_{t\geq0}$ and has utility function $E\sum_{t=0}^{\infty}\beta^t U(y_t)$, where $\beta\in(0,1)$, $E$ is the mathematical expectation operator, and $U(\cdot)$ is an increasing, strictly concave, twice differentiable period utility function. Party 2 receives share $1-y_t$ and has utility function $E\sum_{t=0}^{\infty}\beta^t U(1-y_t)$. A state variable $X_t$ is governed by a Markov process; $X$ resides in one of $K$ states. There is a partition $S_1,S_2$ of the state space. If $X_t\in S_1$, party 1 chooses the division $y_t,1-y_t$, where $y_t$ is the share of party 1. If $X_t\in S_2$, party 2 chooses the division. At each point in time, each party has the option of choosing “autarky,” in which case its share is 1 when it is in power and zero when it is not in power.

Formulate the optimal history-dependent sharing rule as a recursive contract. Formulate the Bellman equation. (Hint: Let $V[u^0(x),x]$ be the optimal value for party 1 in state $x$ when party 2 is promised value $u^0(x)$.)

#### *Exercise 22.3* **Two-state numerical example of social insurance**

Consider an endowment economy populated by a large number of individuals with identical preferences,

$$E\sum_{t=0}^{\infty}\beta^t u(c_t)=E\sum_{t=0}^{\infty}\beta^t\left(4c_t-\frac{c_t^2}{2}\right),$$

with $\beta=0.8$. With respect to endowments, the individuals are divided into two types of equal size. All individuals of a particular type receive zero goods with probability 0.5 and two goods with probability 0.5 in any given period. The endowments of the two types of individuals are perfectly negatively correlated so that the per capita endowment is always one good in every period.

The planner attaches the same welfare weight to all individuals. Without access to outside funds or borrowing and lending opportunities, the planner seeks to provide insurance by simply reallocating goods between the two types of individuals. The design of the social insurance contract is constrained by a lack of commitment on behalf of the individuals. The individuals are free to walk away from any social arrangement, but they must then live in autarky evermore.

**a.**　Compute the optimal insurance contract when the planner lacks memory; that is, transfers in any given period can be a function only of the current endowment realization.

**b.**　Can the insurance contract in part a be improved if we allow for history-dependent transfers?

**c.**　Explain how the optimal contract changes when the parameter $\beta$ goes to 1. Explain how the optimal contract changes when the parameter $\beta$ goes to zero.

#### *Exercise 22.4* **Kehoe-Levine without risk**

Consider an economy in which each of two types of households has preferences over streams of a single good that are ordered by $v=\sum_{t=0}^{\infty}\beta^t u(c_t)$, where $u(c)=(1-\gamma)^{-1}(c+b)^{1-\gamma}$ for $\gamma\geq1$ and $\beta\in(0,1)$, and $b>0$. For $\epsilon>0$ and $t\geq0$, households of type 1 are endowed with an endowment stream $y_{1,t}=1+\epsilon$ in even-numbered periods and $y_{1,t}=1-\epsilon$ in odd-numbered periods. Households of type 2 own an endowment stream of $y_{2,t}$ that equals $1-\epsilon$ in even periods and $1+\epsilon$ in odd periods. There are equal numbers of the two types of household. For convenience, you can assume that there is one of each type of household.

Assume that $\beta=.8$, $b=5$, $\gamma=2$, and $\epsilon=.5$.

**a.**　Compute autarky levels of discounted utility $v$ for the two types of households. Call them $v_{\mathrm{aut},h}$ and $v_{\mathrm{aut},\ell}$.

**b.**　Compute the competitive equilibrium allocation and prices. Here assume that there are no enforcement problems.

**c.**　Compute the discounted utility to each household for the competitive equilibrium allocation. Denote them $v_i^{CE}$ for $i=1,2$.

**d.**　Verify that the competitive equilibrium allocation is not self-enforcing in the sense that at each $t>0$, some households would prefer autarky to the competitive equilibrium allocation.

**e.**　Now assume that there are enforcement problems because at the beginning of each period, each household can renege on contracts and other social arrangements with the consequence that it receives the autarkic allocation from that period on. Let $v_i$ be the discounted utility at time 0 of consumer $i$. Formulate the consumption smoothing problem of a planner who wants to maximize $v_1$ subject to $v_2\geq\tilde v_2$, and constraints that make the allocation self-enforcing.

**f.**　Find an efficient self-enforcing allocation of the periodic form $c_{1,t}=\check c,2-\check c,\check c,\ldots$ and $c_{2,t}=2-\check c,\check c,2-\check c,\ldots$, where continuation utilities of the two agents oscillate between two values $v_h$ and $v_\ell$. Compute $\check c$. Compute discounted utilities $v_h$ for the agent who receives $1+\epsilon$ in the period and $v_\ell$ for the agent who receives $1-\epsilon$ in the period. Plot consumption paths for the two agents for (i) autarky, (ii) complete markets without enforcement problems, and (iii) complete markets with the enforcement constraint. Plot continuation utilities for the two agents for the same three allocations. Comment on them.

**g.**　Compute one-period gross interest rates in the complete markets economies with and without enforcement constraints. Plot them over time. In which economy is the interest rate higher? Explain.

**h.**　Keep all parameters the same, but gradually increase the discount factor. As you raise $\beta$ toward 1, compute interest rates as in part g. At what value of $\beta$ do interest rates in the two economies become equal? At that value of $\beta$ is either participation constraint ever binding?

#### *Exercise 22.5* **The kink**

A pure endowment economy consists of two $ex$ $ante$ identical consumers each of whom values streams of a single nondurable consumption good according to the utility functional

$$v=E\sum_{t=0}^{\infty}\beta^t u(c_t),\qquad\beta\in(0,1),$$

where $E$ is the mathematical expectation operator and $u(\cdot)$ is a strictly concave, increasing, and twice continuously differentiable function. The endowment sequence of consumer 1 is an i.i.d. process with $\mathrm{Prob}(y_t=\bar y)=.5$ and $\mathrm{Prob}(y_t=1-\bar y)=.5$ where $\bar y\in[.5,1)$. The endowment sequence of consumer 2 is identically distributed with that of consumer 1, but perfectly negatively correlated with it: whenever consumer 1 receives $\bar y$, consumer 2 receives $1-\bar y$.

**Part I. (Complete markets)**

In this part, please assume that there are no enforcement (or commitment) problems.

**a.**　Solve the Pareto problem for this economy, attaching equal weights to the two types of consumer.

**b.**　Show how to decentralize the allocation that solves the Pareto problem with a competitive equilibrium with $ex$ $ante$ (i.e., before time 0) trading of a complete set of history-contingent commodities. Please calculate the price of a one-period risk-free security.

**Part II. (Enforcement problems)**

In this part, assume that there are enforcement problems. In particular, assume that there is two-sided lack of commitment.

**c.**　Pose an $ex$ $ante$ Pareto problem in which, after having observed its current endowment but before receiving his allocation from the Pareto planner, each consumer is free at any time to defect from the social contract and live thereafter in autarky. Show how to compute the value of autarky for each type of consumer.

**d.**　Call an allocation sustainable if neither household would ever choose to defect to autarky. Formulate the enforcement-constrained Pareto problem recursively. That is, please write a programming problem that can be used to compute an optimal sustainable allocation.

**e.**　Under what circumstance will the allocation that you found in part I solve the enforcement-constrained Pareto problem in part d? I.e., state conditions on $u,\beta,\bar y$ that are sufficient to make the enforcement constraints never bind.

*Some useful background:* For the remainder of this problem, please assume that $u,\beta,\bar y$ are such that the allocation computed in part I is not sustainable. Recall that the amnesia property implies that the consumption allocated to an agent whose participation constraint is binding is independent of the $ex$ $ante$ promised value with which he enters the period. With the present i.i.d., two-state, symmetric endowment pattern, $ex$ $ante$, each period each of our two agents has an equal chance that it is his participation constraint that is binding. In a symmetric sustainable allocation, let each agent enter the period with the same $ex$ $ante$ promised value $v$, and let $\bar c$ be the consumption allocated to the high endowment agent whose participation constraint is binding and let $1-\bar c$ be the consumption allocated to the low endowment agent whose participation constraint is not binding. By the above argument, $\bar c$ is independent of the promised value $v$ that an agent enters the period with, which means that the current allocation to both types of agent does not depend on the promised value with which they entered the period. And in a symmetric stationary sustainable allocation, both consumers enter each period with the same promised value $v$.

**f.**　Please give a formula for the promised value $v$ within a symmetric stationary sustainable allocation.

**g.**　Use a graphical argument to show how to determine the $v,\bar c$ that are associated with an optimal stationary symmetric allocation.

**h.**　In the optimal stationary sustainable allocation that you computed in part g, why doesn’t the planner adjust the continuation value of the consumer whose participation constraint is binding?

**i.**　Alvarez and Jermann showed that, provided that the usual constraints on issuing Arrow securities are tightened enough, the optimal sustainable allocation can be decentralized by trading in a complete set of Arrow securities with price

$$q(y'|y)=\max_{i=1,2}\beta\frac{u'(c_{t+1}^i(y'))}{u'(c_t^i(y))}.5,$$

where $q(y'|y)$ is the price of one unit of consumption tomorrow, contingent on tomorrow’s endowment of the type 1 person being $y'$ when it is $y$ today. This formula has each Arrow security being priced by the agent whose participation constraint is not binding. Heuristically, the agent who wants to buy the state-contingent security determines its price because the agent who wants to sell it is constrained from selling more by a limitation on the quantity of Arrow securities that he can promise to deliver in that future state. Evidently the gross rate of interest on a one-period risk-free security is

$$R(y)=\frac{1}{\sum_{y'}q(y'|y)},$$

for $y=\bar y$ and $y=1-\bar y$.

For the case in which the parameters are such that the allocation computed in part I is not sustainable (so that the participation constraints bind), please compute the risk-free rate of interest. Is it higher or lower than that for the complete markets economy without enforcement problems that you analyzed in part I?
