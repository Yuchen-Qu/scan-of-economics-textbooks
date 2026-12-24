---
title: "Chapter 21 Incentives and Insurance"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "910-935"
printed_pages: "871-896"
transcribed: "2026-12-24"
---

## Chapter 21 Incentives and Insurance

### 21.1. Insurance with recursive contracts

This chapter studies a planner who designs an efficient contract to supply insurance in the presence of incentive constraints. We pursue two themes, one substantive, the other technical. The substantive theme is a tension between offering insurance and providing incentives. A planner offers “stick and carrot” incentives that adjust an agent’s future consumption in ways that provide incentives to adhere to an arrangement at the cost of providing less than ideal insurance. Balancing incentives against insurance shapes the evolution of distributions of wealth and consumption.

The technical theme is how memory can be encoded recursively and how incentive problems can be managed with contracts that remember and promise. Contracts issue rewards that depend on the history either of publicly observable outcomes or of an agent’s announcements about his privately observed outcomes. Histories are large-dimensional objects. But Spear and Srivastava (1987), Thomas and Worrall (1988), Abreu, Pearce, and Stacchetti (1990), and Phelan and Townsend (1991) discovered that the dimension can be contained by using an accounting system cast solely in terms of a “promised value,” a one-dimensional object that summarizes enough aspects of an agent’s history. Working with promised values permits us to formulate contract design problems recursively.

Three basic models are set within a single physical environment but assume different structures of information, enforcement, and storage possibilities. The first adapts a model of Thomas and Worrall (1988) and Kocherlakota (1996b) that has all information being public and focuses on commitment or enforcement problems. The second is a model of Thomas and Worrall (1990) that has an incentive problem coming from private information but that assumes away commitment and enforcement problems. Common to both of these models is that the insurance contract is assumed to be the *only* vehicle for households to transfer wealth across states of the world and over time. The third model, created by Allen (1985) and Cole and Kocherlakota (2001), extends Thomas and Worrall’s (1990) model by introducing private storage that cannot be observed publicly. Because it lets households self-insure as in chapters 17 and 18, the possibility of private storage reduces *ex ante* welfare by limiting the amount of social insurance that can be attained when incentive constraints are present. We shall see that a model with private storage has an interesting connection to one of the Bewley models discussed in chapter 18.

### 21.2. Basic environment

Imagine a village with a large number of *ex ante* identical households. Each household has preferences over consumption streams that are ordered by

$$E_{-1}\sum_{t=0}^{\infty}\beta^t u(c_t), \tag{21.2.1}$$

where $u(c)$ is an increasing, strictly concave, and twice continuously differentiable function, $\beta\in(0,1)$ is a discount factor, and $E_{-1}$ is the mathematical expectation not conditioning on any information available at time 0 or later. Each household receives a stochastic endowment stream $\{y_t\}_{t=0}^{\infty}$, where for each $t\geq 0$, $y_t$ is independently and identically distributed according to the discrete probability distribution $\mathrm{Prob}(y_t=\bar y_s)=\Pi_s$, where $s\in\{1,2,\ldots,S\}\equiv\mathbf S$ and $\bar y_{s+1}>\bar y_s$. The consumption good is not storable. At time $t\geq 1$, the household has received a history of endowments $h_t=(y_t,y_{t-1},\ldots,y_0)$. Endowment processes are distributed independently and identically both across time and across households.

In this setting, if there were a competitive equilibrium with complete markets as described in chapter 8, at date 0 households would trade history- and date-contingent claims. Since households are *ex ante* identical, each household would consume the per capita endowment in every period, and its lifetime utility would be

$$v_{\mathrm{pool}}=\sum_{t=0}^{\infty}\beta^t u\left(\sum_{s=1}^{S}\Pi_s\bar y_s\right)=\frac{1}{1-\beta}u\left(\sum_{s=1}^{S}\Pi_s\bar y_s\right). \tag{21.2.2}$$

Households would thus insure away all risks from their individual endowment processes. But the incentive constraints that we are about to specify make this allocation unattainable. For each specification of incentive constraints, we solve a planning problem. Following a tradition started by Green (1987), we assume that a “moneylender” or “planner” is the only person in the village who has access to a risk-free loan market outside the village. The moneylender can borrow or lend at a constant one-period risk-free gross interest rate $R=\beta^{-1}$. Households cannot borrow or lend with each other, and can trade only with the moneylender. The moneylender is committed to honor his promises. We will study three alternative types of incentive constraints.

(a) Both the money lender and the household observe the household’s history of endowments at each time $t$. Although the moneylender can commit to honor a contract, households cannot commit and at any time are free to walk away from an arrangement with the moneylender and live in perpetual autarky thereafter. They must be induced not to do so by the structure of the contract. This is a model of “one-sided commitment” in which the contract must be “self-enforcing”. That is, it must be structured to induce the household to prefer to conform to it.

(b) Households *can* make commitments and enter into enduring and binding contracts with the moneylender, but they have private information about their own incomes. The moneylender can see neither their income nor their consumption. Instead, exchanges between the moneylender and a household must be based on the household’s own reports about income realizations. An incentive-compatible contract induces a household to report its income truthfully.

(c) The environment is the same as b except that now households have access to a storage technology that cannot be observed by the moneylender. Households can store nonnegative amounts of goods at a risk-free gross return of $R$ equal to the interest rate that the moneylender faces in the outside credit market. Since the moneylender can both borrow and lend at the interest rate $R$ outside of the village, the private storage technology does not change the economy’s aggregate resource constraint, but it does affect the set of incentive-compatible contracts between the moneylender and the households.

When we compute efficient allocations for each of these three environments, we find that the dynamics of the implied consumption allocations differ dramatically. As an indication of the different outcomes that emerge, Figures 21.2.1 and 21.2.2 depict consumption streams that are associated with the same realization of a random endowment stream for households living in environments a, b, and c, respectively.[1] For all three of these economies, we set $u(c)=-\gamma^{-1}\exp(-\gamma c)$ with $\gamma=.7$, $\beta=.8$, $[\bar y_1,\ldots,\bar y_{10}]=[6,7,\ldots,10]$, and $\Pi_s=\frac{1-\lambda}{1-\lambda^{10}}\lambda^{s-1}$ with $\lambda=.4$. In all three environments, before date 0, the households have entered into efficient contracts with the moneylender. We have initiated values for a villager that allow the money lender just to break even. Of consumption outcomes evidently differ substantially across the three environments, increasing monotonically and then flattening out in environment a, stochastically heading “south” in environment b, and stochastically heading “north” in environment c. These sample path properties reflect how the contract copes with the three different frictions that we have put into the environment relative to the frictionless chapter 7 setting. This chapter explains why sample paths of consumption differ so much across these three settings.

![Figure 21.2.1](../images/chapter21/fig21-2-1-consumption-paths-environment-ab.png)

*Figure 21.2.1: Left panel: typical consumption path in environment a. Right panel: typical consumption path in environment b.*

![Figure 21.2.2](../images/chapter21/fig21-2-2-consumption-path-environment-c.png)

*Figure 21.2.2: Typical consumption path in environment c.*

> **[Note 1]**　The dotted lines in these figures indicate the consumption allocation under a hypothetical ‘complete markets’ arrangement that would give each of a continuum of *ex ante* identical villagers consumption always equal to mean income. We thank Sebastian Graves for writing Python code that computes optimal value functions and the policy functions that attain them for these three environments.

### 21.3. One-sided no commitment

Our first incentive problem is a lack of commitment. A moneylender is committed to honor his promises, but villagers are free to walk away from their contract with the moneylender at any time. The moneylender designs a contract that the villager wants to honor at every moment and contingency. Such a contract is said to be self-enforcing. In chapter 22, we shall study another economy in which there is no moneylender, only another villager, and when no one is able to keep prior commitments. Such a contract design problem with participation constraints on both sides of an exchange represents a problem with two-sided lack of commitment, in contrast to the problem with one-sided lack of commitment treated here.[2]

> **[Note 2]**　For an earlier two-period model of a one-sided commitment problem, see Holmström (1983).

#### 21.3.1. Self-enforcing contract

A moneylender can borrow or lend resources from outside the village but the villagers cannot. A contract is a sequence of functions $c_t=f_t(h_t)$ for $t\geq 0$, where $h_t=(y_t,\ldots,y_0)$. The sequence of functions $\{f_t\}$ assigns a history-dependent consumption stream $c_t=f_t(h_t)$ to the household. The contract specifies that each period, the villager contributes his time $t$ endowment $y_t$ to the moneylender who then returns $c_t$ to the villager. From this arrangement, the moneylender earns an *ex ante* expected present value

$$P_{-1}=E_{-1}\sum_{t=0}^{\infty}\beta^t(y_t-f_t(h_t)). \tag{21.3.1}$$

By plugging the associated consumption process into expression (21.2.1), we find that the contract assigns the villager an expected present value of $v=E_{-1}\sum_{t=0}^{\infty}\beta^t u(f_t(h_t))$.

The contract must be self-enforcing. At any point in time, the household is free to walk away from the contract and thereafter consume its endowment stream. Thus, if the household walks away from the contract, it must live in autarky evermore. The *ex ante* value associated with consuming the endowment stream, to be called the autarky value, is

$$v_{\mathrm{aut}}=E_{-1}\sum_{t=0}^{\infty}\beta^t u(y_t)=\frac{1}{1-\beta}\sum_{s=1}^{S}\Pi_s u(\bar y_s). \tag{21.3.2}$$

At time $t$, *after* having observed its current-period endowment, the household can guarantee itself a present value of utility of $u(y_t)+\beta v_{\mathrm{aut}}$ by consuming its own endowment. The moneylender’s contract must offer the household at least this utility at every possible history and every date. Thus, the contract must satisfy

$$u[f_t(h_t)]+\beta E_t\sum_{j=1}^{\infty}\beta^{j-1}u[f_{t+j}(h_{t+j})]\geq u(y_t)+\beta v_{\mathrm{aut}}, \tag{21.3.3}$$

for all $t\geq 0$ and for all histories $h_t$. Equation (21.3.3) is called the *participation constraint* for the villager. A contract that satisfies equation (21.3.3) is said to be *sustainable*.

#### 21.3.2. Recursive formulation and solution

A difficulty with constraints like equation (21.3.3) is that there are so many of them: the dimension of the argument $h_t$ grows exponentially with $t$. Fortunately, there is a recursive way to describe an interesting subset of history-dependent contracts. In particular, consider the following way of representing a contract $\{f_t\}$ recursively in terms of a state variable $x_t$:

$$c_t=g(x_t,y_t),\qquad x_{t+1}=\ell(x_t,y_t).$$

Here $g$ and $\ell$ are time-invariant functions. Notice that by iterating the $\ell(\cdot)$ function $t$ times starting from $(x_0,y_0)$, one obtains

$$x_t=m_t(x_0;y_{t-1},\ldots,y_0),\quad t\geq 1.$$

Thus, $x_t$ summarizes histories of endowments $h_{t-1}$. In this sense, $x_t$ is a “backward-looking” variable.

A remarkable fact is that the appropriate state variable $x_t$ is a *promised expected discounted future value* $v_t=E_{t-1}\sum_{j=0}^{\infty}\beta^j u(c_{t+j})$. This “forward-looking” variable summarizes a stream of future utilities. We shall formulate the contract recursively by having the moneylender arrive at $t$, before $y_t$ is realized, with a previously made promised value $v_t$. He delivers $v_t$ by letting $c_t$ and the continuation value $v_{t+1}$ both respond to $y_t$. In terms of $v_t(h_{t-1})$, the participation constraint (21.3.3) becomes

$$v_t(h_{t-1})=u(f_t(h_t))+\beta v_{t+1}(h_t)\geq u(y_t)+\beta v_{\mathrm{aut}}.$$

We shall treat the promised value $v$ as a *state* variable, then formulate a functional equation for a moneylender. The moneylender gives a prescribed value $v$ by delivering a state-dependent current consumption $c$ and a promised value starting tomorrow, say $v'$, where $c$ and $v'$ each depend on the current endowment $y$ and the preexisting promise $v$. The moneylender chooses $c$ and $v'$ to provide the promised value $v$ in a way that maximizes his profits (21.3.1).

Each period, the household must be induced to surrender the time $t$ endowment $y_t$ to the moneylender, who possibly gives some of it to other households and invests the rest outside the village at a constant risk-free one-period gross interest rate of $\beta^{-1}$. In exchange, the moneylender delivers a state-contingent consumption stream to the household that keeps it participating in the arrangement every period and after every history. The moneylender wants to do this in the most efficient way, that is, the profit-maximizing way. Let $v$ be the expected discounted future utility previously promised to a villager. Let $P(v)$ be the expected present value of the “profit stream” $\{y_t-c_t\}$ for a moneylender who delivers promised value $v$ in the optimal way. The optimum value $P(v)$ obeys the functional equation

$$P(v)=\max_{\{c_s,w_s\}}\sum_{s=1}^{S}\Pi_s[(\bar y_s-c_s)+\beta P(w_s)] \tag{21.3.4}$$

where the maximization is subject to the constraints

$$\sum_{s=1}^{S}\Pi_s[u(c_s)+\beta w_s]\geq v, \tag{21.3.5}$$

$$u(c_s)+\beta w_s\geq u(\bar y_s)+\beta v_{\mathrm{aut}},\quad s=1,\ldots,S; \tag{21.3.6}$$

$$c_s\in[c_{\min},c_{\max}], \tag{21.3.7}$$

$$w_s\in[v_{\mathrm{aut}},\bar v]. \tag{21.3.8}$$

Here $w_s$ is the promised value with which the consumer will enter next period, given that $y=\bar y_s$ this period; $[c_{\min},c_{\max}]$ is a bounded set to which we restrict the choice of $c_t$ each period. We restrict the continuation value $w_s$ to be in the set $[v_{\mathrm{aut}},\bar v]$, where $\bar v$ is a very large number. Soon we’ll compute the highest value that the moneylender would ever want to set $w_s$. All we require now is that $\bar v$ exceed this value. Constraint (21.3.5) is the promise-keeping constraint. It requires that the contract deliver at least promised value $v$. Constraints (21.3.6), one for each state $s$, are the participation constraints. Evidently, $P$ must be a decreasing function of $v$ because the higher the consumption stream of the villager, the lower must be the profits of the moneylender.

The constraint set is convex. The one-period return function in equation (21.3.4) is concave. That the value function $P(v)$ that solves equation (21.3.4) is strictly concave as will become evident from our characterization of the optimal contract. Form the Lagrangian

$$L=\sum_{s=1}^{S}\Pi_s[(\bar y_s-c_s)+\beta P(w_s)]+\mu\left\{\sum_{s=1}^{S}\Pi_s[u(c_s)+\beta w_s]-v\right\}+\sum_{s=1}^{S}\lambda_s\left\{u(c_s)+\beta w_s-[u(\bar y_s)+\beta v_{\mathrm{aut}}]\right\}. \tag{21.3.9}$$

For each $v$ and for $s=1,\ldots,S$, the first-order conditions for maximizing $L$ with respect to $c_s,w_s$, respectively, are[3]

$$(\lambda_s+\mu\Pi_s)u'(c_s)=\Pi_s, \tag{21.3.10}$$

$$\lambda_s+\mu\Pi_s=-\Pi_s P'(w_s). \tag{21.3.11}$$

> **[Note 3]**　Please note that the $\lambda_s$’s depend on the promised value $v$. In particular, which $\lambda_s$’s are positive and which are zero will depend on $v$, with more of them being zero when the promised value $v$ is higher. See figure 21.3.1.

By the envelope theorem, if $P$ is differentiable, then $P'(v)=-\mu$. We will proceed under the assumption that $P$ is differentiable but it will become evident that $P$ is indeed differentiable when we understand the optimal contract.

Equations (21.3.10) and (21.3.11) imply the following relationship between $c_s$ and $w_s$:

$$u'(c_s)=-P'(w_s)^{-1}. \tag{21.3.12}$$

This condition states that the household’s marginal rate of substitution between $c_s$ and $w_s$, given by $u'(c_s)/\beta$, should equal the moneylender’s marginal rate of transformation as given by $-[\beta P'(w_s)]^{-1}$. The concavity of $P$ and $u$ means that equation (21.3.12) traces out a positively sloped curve in the $c,w$ plane, as depicted in Figure 21.3.1. We can interpret this condition as making $c_s$ a function of $w_s$. To complete the optimal contract, it will be enough to find how $w_s$ depends on the promised value $v$ and the income state $\bar y_s$.

Condition (21.3.11) can be written

$$P'(w_s)=P'(v)-\lambda_s/\Pi_s. \tag{21.3.13}$$

How $w_s$ varies with $v$ depends on which of two mutually exclusive and exhaustive sets of states $(s,v)$ falls into after the realization of $\bar y_s$: those in which the participation constraint (21.3.6) binds (i.e., states in which $\lambda_s>0$) or those in which it does not (i.e., states in which $\lambda_s=0$).

![Figure 21.3.1](../images/chapter21/fig21-3-1-consumption-promised-utility-c-w.png)

*Figure 21.3.1: Determination of consumption and promised utility $(c,w)$. Higher realizations of $\bar y_s$ are associated with higher indifference curves $u(c)+\beta w=u(\bar y_s)+\beta v_{\mathrm{aut}}$. For a given $v$, there is a threshold level $\bar y(v)$ above which the participation constraint is binding and below which the moneylender awards a constant level of consumption, as a function of $v$, and maintains the same promised value $w=v$. The cutoff level $\bar y(v)$ is determined by the indifference curve going through the intersection of a horizontal line at level $v$ with the “expansion path” $u'(c)P'(w)=-1$.*

**States where $\lambda_s>0$**

When $\lambda_s>0$, the participation constraint (21.3.6) holds with equality. When $\lambda_s>0$, (21.3.13) implies that $P'(w_s)<P'(v)$, which in turn implies, by the concavity of $P$, that $w_s>v$. Further, the participation constraint at equality implies that $c_s<\bar y_s$ (because $w_s>v\geq v_{\mathrm{aut}}$). Together, these results say that when the participation constraint (21.3.6) binds, the moneylender induces the household to consume less than its endowment today by raising its continuation value.

When $\lambda_s>0$, $c_s$ and $w_s$ solve the two equations

$$u(c_s)+\beta w_s=u(\bar y_s)+\beta v_{\mathrm{aut}}, \tag{21.3.14}$$

$$u'(c_s)=-P'(w_s)^{-1}. \tag{21.3.15}$$

The participation constraint holds with equality. Notice that these equations are independent of $v$. This property is a key to understanding the form of the optimal contract. It imparts to the contract what Kocherlakota (1996b) calls *amnesia*: when incomes $y_t$ are realized that cause the participation constraint to bind, the contract disposes of all history dependence and makes both consumption and the continuation value depend only on the current income state $y_t$. We portray amnesia by denoting the solutions of equations (21.3.14) and (21.3.15) by

$$c_s=g_1(\bar y_s), \tag{21.3.16a}$$

$$w_s=\ell_1(\bar y_s). \tag{21.3.16b}$$

Later, we’ll exploit the amnesia property to produce a computational algorithm.

**States where $\lambda_s=0$**

When the participation constraint does not bind, $\lambda_s=0$ and first-order condition (21.3.11) imply that $P'(v)=P'(w_s)$, which implies that $w_s=v$. Therefore, from (21.3.12), we can write $u'(c_s)=-P'(v)^{-1}$, so that consumption in state $s$ depends on promised utility $v$ but not on the endowment in state $s$. Thus, when the participation constraint does not bind, the moneylender awards

$$c_s=g_2(v), \tag{21.3.17a}$$

$$w_s=v, \tag{21.3.17b}$$

where $g_2(v)$ solves $u'[g_2(v)]=-P'(v)^{-1}$.

![Figure 21.3.2](../images/chapter21/fig21-3-2-consumption-endowment.png)

*Figure 21.3.2: The shape of consumption as a function of realized endowment, when the promised initial value is $v$.*

**The optimal contract**

Combining the branches of the policy functions for the cases where the participation constraint does and does not bind, we obtain

$$c=\max\{g_1(y),g_2(v)\}, \tag{21.3.18}$$

$$w=\max\{\ell_1(y),v\}. \tag{21.3.19}$$

The optimal policy is displayed graphically in Figures 21.3.1 and 21.3.2. To interpret the graphs, it is useful to study equations (21.3.6) and (21.3.12) for the case in which $w_s=v$. By setting $w_s=v$, we can solve these equations for a “cutoff value,” call it $\bar y(v)$, such that the participation constraint binds only when $\bar y_s\geq\bar y(v)$. To find $\bar y(v)$, we first solve equation (21.3.12) for the value $c_s$ associated with $v$ for those states in which the participation constraint is not binding:

$$u'[g_2(v)]=-P'(v)^{-1},$$

and then substitute this value into (21.3.6) at equality to solve for $\bar y(v)$:

$$u[\bar y(v)]=u[g_2(v)]+\beta(v-v_{\mathrm{aut}}). \tag{21.3.20}$$

By the concavity of $P$, the cutoff value $\bar y(v)$ is increasing in $v$.

Associated with a given level of $v_t\in(v_{\mathrm{aut}},\bar v)$, there are two numbers $g_2(v_t)$, $\bar y(v_t)$ such that if $y_t\leq\bar y(v_t)$ the moneylender offers the household $c_t=g_2(v_t)$ and leaves the promised utility unaltered, $v_{t+1}=v_t$. The moneylender is thus insuring the villager against the states $\bar y_s\leq\bar y(v_t)$ at time $t$. If $y_t>\bar y(v_t)$, the participation constraint binds, prompting the moneylender to induce the household to surrender some of its current-period endowment in exchange for a raised promised utility $v_{t+1}>v_t$. Promised values never decrease. They stay constant for low-$y$ states $\bar y_s<\bar y(v_t)$ and increase in high-endowment states that threaten to violate the participation constraint. Consumption stays constant during periods when the participation constraint fails to bind and increases during periods when it threatens to bind. Whenever the participation binds, the household makes a net transfer to the money lender in return for a higher promised continuation utility. A household that has ever realized the highest endowment $y_S$ is permanently awarded the highest consumption level with an associated promised value $\bar v$ that satisfies

$$u[g_2(\bar v)]+\beta\bar v=u(\bar y_S)+\beta v_{\mathrm{aut}}.$$

#### 21.3.3. Recursive computation of contract

As we will now show, a money lender that takes on a villager whose only alternative is to live in autarky will design a profit maximizing contract that delivers an initial promised value $v_0$ equal to $v_{\mathrm{aut}}$. Later, we will examine how the optimal contract would be modified if the initial promised value $v_0$ were to be greater than $v_{\mathrm{aut}}$.

We can compute the optimal contract recursively by using the fact that the villager will ultimately receive a constant welfare level equal to $u(\bar y_S)+\beta v_{\mathrm{aut}}$ after ever having experienced the maximum endowment $\bar y_S$. We can characterize the optimal policy in terms of numbers $\{\bar c_s,\bar w_s\}_{s=1}^{S}\equiv\{g_1(\bar y_s),\ell_1(\bar y_s)\}_{s=1}^{S}$ where $g_1(\bar y_s)$ and $\ell_1(\bar s)$ are given by (21.3.16). These numbers can be computed recursively by working backward as follows. Start with $s=S$ and compute $(\bar c_S,\bar w_S)$ from the nonlinear equations:

$$u(\bar c_S)+\beta\bar w_S=u(\bar y_S)+\beta v_{\mathrm{aut}}, \tag{21.3.21a}$$

$$\bar w_S=\frac{u(\bar c_S)}{1-\beta}. \tag{21.3.21b}$$

Working backward for $j=S-1,\ldots,1$, compute $\bar c_j,\bar w_j$ from the two nonlinear equations

$$u(\bar c_j)+\beta\bar w_j=u(\bar y_j)+\beta v_{\mathrm{aut}}, \tag{21.3.22a}$$

$$\bar w_j=[u(\bar c_j)+\beta\bar w_j]\sum_{k=1}^{j}\Pi_k+\sum_{k=j+1}^{S}\Pi_k[u(\bar c_k)+\beta\bar w_k]. \tag{21.3.22b}$$

These successive iterations yield the optimal contract characterized by $\{\bar c_s,\bar w_s\}_{s=1}^{S}$. *Ex ante*, before the time 0 endowment has been realized, the contract offers the household

$$v_0=\sum_{k=1}^{S}\Pi_k[u(\bar c_k)+\beta\bar w_k]=\sum_{k=1}^{S}\Pi_k[u(\bar y_k)+\beta v_{\mathrm{aut}}]=v_{\mathrm{aut}}, \tag{21.3.23}$$

where we have used (21.3.22a) to verify that the contract indeed delivers $v_0=v_{\mathrm{aut}}$.

Some additional manipulations will enable us to express $\{\bar c_j\}_{j=1}^{S}$ solely in terms of the utility function and the endowment process. First, solve for $\bar w_j$ from (21.3.22b),

$$\bar w_j=\frac{u(\bar c_j)\sum_{k=1}^{j}\Pi_k+\sum_{k=j+1}^{S}\Pi_k[u(\bar y_k)+\beta v_{\mathrm{aut}}]}{1-\beta\sum_{k=1}^{j}\Pi_k}, \tag{21.3.24}$$

where we have invoked (21.3.22a) when replacing $[u(\bar c_k)+\beta\bar w_k]$ by $[u(\bar y_k)+\beta v_{\mathrm{aut}}]$. Next, substitute (21.3.24) into (21.3.22a) and solve for $u(\bar c_j)$,

$$\begin{aligned}u(\bar c_j)&=\left[1-\beta\sum_{k=1}^{j}\Pi_k\right][u(\bar y_j)+\beta v_{\mathrm{aut}}]-\beta\sum_{k=j+1}^{S}\Pi_k[u(\bar y_k)+\beta v_{\mathrm{aut}}]\\&=u(\bar y_j)+\beta v_{\mathrm{aut}}-\beta u(\bar y_j)\sum_{k=1}^{j}\Pi_k-\beta^2v_{\mathrm{aut}}-\beta\sum_{k=j+1}^{S}\Pi_k u(\bar y_k)\\&=u(\bar y_j)+\beta v_{\mathrm{aut}}-\beta u(\bar y_j)\sum_{k=1}^{j}\Pi_k-\beta^2v_{\mathrm{aut}}-\beta\left[(1-\beta)v_{\mathrm{aut}}-\sum_{k=1}^{j}\Pi_k u(\bar y_k)\right]\\&=u(\bar y_j)-\beta\sum_{k=1}^{j}\Pi_k[u(\bar y_j)-u(\bar y_k)]. \end{aligned} \tag{21.3.25}$$

According to (21.3.25), $u(\bar c_1)=u(\bar y_1)$ and $u(\bar c_j)<u(\bar y_j)$ for $j\geq 2$. That is, a household that realizes a record high endowment of $\bar y_j$ must surrender some of that endowment to the moneylender unless the endowment is the lowest possible value $\bar y_1$. Households are willing to surrender parts of their endowments in exchange for promises of insurance (i.e., future state-contingent transfers) that are encoded in the associated continuation values, $\{\bar w_j\}_{j=1}^{S}$. For those unlucky households that have so far realized only endowments equal to $\bar y_1$, the profit-maximizing contract prescribes that the households retain their endowment, $\bar c_1=\bar y_1$ and by (21.3.22a), the associated continuation value is $\bar w_1=v_{\mathrm{aut}}$. That is, to induce those low-endowment households to adhere to the contract, the moneylender has only to offer a contract that assures them an autarky continuation value in the next period.

**Contracts when $v_0>\bar w_1=v_{\mathrm{aut}}$**

We have shown how to compute the optimal contract when $v_0=\bar w_1=v_{\mathrm{aut}}$ by computing quantities $(\bar c_s,\bar w_s)$ for $s=1,\ldots,S$. Now suppose that we want to construct a contract that assigns initial value $v_0\in[\bar w_{k-1},\bar w_k)$ for $1<k\leq S$. Given $v_0$, we can deduce $k$, then solve for $\tilde c$ satisfying

$$v_0=\left(\sum_{j=1}^{k-1}\Pi_j\right)[u(\tilde c)+\beta v_0]+\sum_{j=k}^{S}\Pi_j[u(\bar c_j)+\beta\bar w_j]. \tag{21.3.26}$$

The optimal contract promises $(\tilde c,v_0)$ so long as the maximum $y_t$ to date is less than or equal to $\bar y_{k-1}$. When the maximum $y_t$ experienced to date equals $\bar y_j$ for $j\geq k$, the contract offers $(\bar c_j,\bar w_j)$.

It is plausible that a higher initial promised value $v_0>v_{\mathrm{aut}}$ can be delivered in the most cost-effective way by choosing a higher consumption level $\tilde c$ for households that experience low endowment realizations, $\tilde c>\bar c_j$ for $j=1,\ldots,k-1$. The reason is that those unlucky households have high marginal utilities of consumption. Therefore, transferring resources to them minimizes the resources that are needed to increase the *ex ante* promised expected utility. As for those lucky households that have received relatively high endowment realizations, the optimal contract prescribes an unchanged allocation characterized by $\{\bar c_j,\bar w_j\}_{j=k}^{S}$.

If we want to construct a contract that assigns initial value $v_0\geq\bar w_S$, the efficient solution is simply to find the constant consumption level $\tilde c$ that delivers lifetime utility $v_0$:

$$v_0=\sum_{j=1}^{S}\Pi_j[u(\tilde c)+\beta v_0]\quad\Longrightarrow\quad v_0=\frac{u(\tilde c)}{1-\beta}.$$

This contract trivially satisfies all participation constraints, and a constant consumption level maximizes the expected profit of delivering $v_0$.

**Summary of optimal contract**

Define

$$s(t)=\{j:\bar y_j=\max\{y_0,y_1,\ldots,y_t\}\}.$$

That is, $\bar y_{s(t)}$ is the maximum endowment that the household has experienced up until period $t$.

The optimal contract has the following features. To deliver promised value $v_0\in[v_{\mathrm{aut}},\bar w_S]$ to the household, the contract offers stochastic consumption and continuation values, $\{c_t,v_{t+1}\}_{t=0}^{\infty}$, that satisfy

$$c_t=\max\{\tilde c,\bar c_{s(t)}\}, \tag{21.3.27a}$$

$$v_{t+1}=\max\{v_0,\bar w_{s(t)}\}, \tag{21.3.27b}$$

where $\tilde c$ is given by (21.3.26).

#### 21.3.4. Profits

We can use (21.3.4) to compute expected profits from offering continuation value $\bar w_j$, $j=1,\ldots,S$. Starting with $P(\bar w_S)$, we work backward to compute $P(\bar w_k)$, $k=S-1,S-2,\ldots,1$:

$$P(\bar w_S)=\sum_{j=1}^{S}\Pi_j\left(\frac{\bar y_j-\bar c_S}{1-\beta}\right), \tag{21.3.28a}$$

$$P(\bar w_k)=\sum_{j=1}^{k}\Pi_j(\bar y_j-\bar c_k)+\sum_{j=k+1}^{S}\Pi_j(\bar y_j-\bar c_j)+\beta\left[\sum_{j=1}^{k}\Pi_j P(\bar w_k)+\sum_{j=k+1}^{S}\Pi_j P(\bar w_j)\right]. \tag{21.3.28b}$$

**Strictly positive profits for $v_0=v_{\mathrm{aut}}$**

We will now demonstrate that a contract that offers an initial promised value of $v_{\mathrm{aut}}$ is associated with strictly positive expected profits. In order to show that $P(v_{\mathrm{aut}})>0$, let us first examine the expected profit implications of the following limited obligation. Suppose that a household has just experienced $\bar y_j$ for the first time and that the limited obligation amounts to delivering $\bar c_j$ to the household in that period and in all future periods until the household realizes an endowment higher than $\bar y_j$. At the time of such a higher endowment realization in the future, the limited obligation ceases without any further transfers. Would such a limited obligation be associated with positive or negative expected profits? In the case of $\bar y_j=\bar y_1$, this would entail a deterministic profit equal to zero, since we have shown above that $\bar c_1=\bar y_1$. But what is true for other endowment realizations?

To study the expected profit implications of such a limited obligation for any given $\bar y_j$, we first compute an upper bound for the obligation’s consumption level $\bar c_j$ by using (21.3.25):

$$u(\bar c_j)=\left[1-\beta\sum_{k=1}^{j}\Pi_k\right]u(\bar y_j)+\beta\sum_{k=1}^{j}\Pi_k u(\bar y_k)\leq u\left(\left[1-\beta\sum_{k=1}^{j}\Pi_k\right]\bar y_j+\beta\sum_{k=1}^{j}\Pi_k\bar y_k\right),$$

where the weak inequality is implied by the strict concavity of the utility function, and evidently the expression holds with strict inequality for $j>1$. Therefore, an upper bound for $\bar c_j$ is

$$\bar c_j\leq\left[1-\beta\sum_{k=1}^{j}\Pi_k\right]\bar y_j+\beta\sum_{k=1}^{j}\Pi_k\bar y_k. \tag{21.3.29}$$

We can sort out the financial consequences of the limited obligation by looking separately at the first period and then at all future periods. In the first period, the moneylender obtains a nonnegative profit,

$$\bar y_j-\bar c_j\geq\bar y_j-\left(\left[1-\beta\sum_{k=1}^{j}\Pi_k\right]\bar y_j+\beta\sum_{k=1}^{j}\Pi_k\bar y_k\right)=\beta\sum_{k=1}^{j}\Pi_k[\bar y_j-\bar y_k], \tag{21.3.30}$$

where we have invoked the upper bound on $\bar c_j$ in (21.3.29). After that first period, the moneylender must continue to deliver $\bar c_j$ for as long as the household does not realize an endowment greater than $\bar y_j$. So the probability that the household remains within the limited obligation for another $t$ number of periods is $(\sum_{i=1}^{j}\Pi_i)^t$. Conditional on remaining within the limited obligation, the household’s average endowment realization is $(\sum_{k=1}^{j}\Pi_k\bar y_k)/(\sum_{k=1}^{j}\Pi_k)$. Consequently, the expected discounted profit stream associated with all future periods, expressed in first-period values, is

$$\sum_{t=1}^{\infty}\beta^t\left[\sum_{i=1}^{j}\Pi_i\right]^t\left[\frac{\sum_{k=1}^{j}\Pi_k\bar y_k}{\sum_{k=1}^{j}\Pi_k}-\bar c_j\right]=\frac{\left[\beta\sum_{i=1}^{j}\Pi_i\right]}{1-\beta\sum_{i=1}^{j}\Pi_i}\left[\frac{\sum_{k=1}^{j}\Pi_k\bar y_k}{\sum_{k=1}^{j}\Pi_k}-\bar c_j\right]\geq-\beta\sum_{k=1}^{j}\Pi_k[\bar y_j-\bar y_k], \tag{21.3.31}$$

where the inequality is obtained after invoking the upper bound on $\bar c_j$ in (21.3.29). Since the sum of (21.3.30) and (21.3.31) is nonnegative, we conclude that the limited obligation at least breaks even in expectation. In fact, for $\bar y_j>\bar y_1$ we have that (21.3.30) and (21.3.31) hold with strict inequalities, and thus, each such limited obligation is associated with strictly positive profits.

Since the optimal contract with an initial promised value of $v_{\mathrm{aut}}$ can be viewed as a particular constellation of all of the described limited obligations, it follows immediately that $P(v_{\mathrm{aut}})>0$.

**Contracts with $P(v_0)=0$**

In exercise 21.2, you will be asked to compute $v_0$ such that $P(v_0)=0$. Here is a good way to do this. After computing the optimal contract for $v_0=v_{\mathrm{aut}}$, suppose that we can find some $k$ satisfying $1<k\leq S$ such that for $j\geq k$, $P(\bar w_j)\leq 0$ and for $j<k$, $P(\bar w_k)>0$. Use a zero-profit condition to find an initial $\tilde c$ level:

$$0=\sum_{j=1}^{k-1}\Pi_j(\bar y_j-\tilde c)+\sum_{j=k}^{S}\Pi_j[\bar y_j-\bar c_j+\beta P(\bar w_j)].$$

Given $\tilde c$, we can solve (21.3.26) for $v_0$.

However, such a $k$ will fail to exist if $P(\bar w_S)>0$. In that case, the efficient allocation associated with $P(v_0)=0$ is a trivial one. The moneylender would simply set consumption equal to the average endowment value. This contract breaks even on average, and the household’s utility is equal to the first-best unconstrained outcome, $v_0=v_{\mathrm{pool}}$, as given in (21.2.2).

#### 21.3.5. $P(v)$ is strictly concave and continuously differentiable

Consider a promised value $v_0\in[\bar w_{k-1},\bar w_k)$ for $1<k\leq S$. We can then use equation (21.3.26) to compute the amount of consumption $\tilde c(v_0)$ awarded to a household with promised value $v_0$, as long as the household is not experiencing an endowment greater than $\bar y_{k-1}$:

$$u[\tilde c(v_0)]=\frac{\left[1-\beta\sum_{j=1}^{k-1}\Pi_j\right]v_0-\sum_{j=k}^{S}\Pi_j[u(\bar c_j)+\beta\bar w_j]}{\sum_{j=1}^{k-1}\Pi_j}\equiv\Phi_k(v_0), \tag{21.3.32}$$

that is,

$$\tilde c(v_0)=u^{-1}[\Phi_k(v_0)]. \tag{21.3.33}$$

Since the utility function is strictly concave, it follows that $\tilde c(v_0)$ is strictly convex in the promised value $v_0$:

$$\tilde c'(v_0)=\frac{\left[1-\beta\sum_{j=1}^{k-1}\Pi_j\right]}{\sum_{j=1}^{k-1}\Pi_j}u^{-1\prime}[\Phi_k(v_0)]>0, \tag{21.3.34a}$$

$$\tilde c''(v_0)=\frac{\left[1-\beta\sum_{j=1}^{k-1}\Pi_j\right]^2}{\left[\sum_{j=1}^{k-1}\Pi_j\right]^2}u^{-1\prime\prime}[\Phi_k(v_0)]>0. \tag{21.3.34b}$$

Next, we evaluate the expression for expected profits in (21.3.4) at the optimal contract,

$$P(v_0)=\sum_{j=1}^{k-1}\Pi_j[\bar y_j-\tilde c(v_0)+\beta P(v_0)]+\sum_{j=k}^{S}\Pi_j[\bar y_j-\bar c_j+\beta P(\bar w_j)],$$

which can be rewritten as

$$P(v_0)=\frac{\sum_{j=1}^{k-1}\Pi_j[\bar y_j-\tilde c(v_0)]+\sum_{j=k}^{S}\Pi_j[\bar y_j-\bar c_j+\beta P(\bar w_j)]}{1-\beta\sum_{j=1}^{k-1}\Pi_j}.$$

We can now verify that $P(v_0)$ is strictly concave for $v_0\in[\bar w_{k-1},\bar w_k)$,

$$P'(v_0)=-\frac{\sum_{j=1}^{k-1}\Pi_j}{1-\beta\sum_{j=1}^{k-1}\Pi_j}\tilde c'(v_0)=-u^{-1\prime}[\Phi_k(v_0)]<0, \tag{21.3.35a}$$

$$P''(v_0)=-\frac{\sum_{j=1}^{k-1}\Pi_j}{1-\beta\sum_{j=1}^{k-1}\Pi_j}\tilde c''(v_0)=-\frac{\left[1-\beta\sum_{j=1}^{k-1}\Pi_j\right]}{\sum_{j=1}^{k-1}\Pi_j}u^{-1\prime\prime}[\Phi_k(v_0)]<0, \tag{21.3.35b}$$

where we have invoked expressions (21.3.34).

To shed light on the properties of the value function $P(v_0)$ around the promised value $\bar w_k$, we can establish that

$$\lim_{v_0\uparrow\bar w_k}\Phi_k(v_0)=\Phi_k(\bar w_k)=\Phi_{k+1}(\bar w_k), \tag{21.3.36}$$

where the first equality is a trivial limit of expression (21.3.32) while the second equality can be shown to hold because a rearrangement of that equality becomes merely a restatement of a version of expression (21.3.22b). On the basis of (21.3.36) and (21.3.33), we can conclude that the consumption level $\tilde c(v_0)$ is continuous in the promised value which in turn implies continuity of the value function $P(v_0)$. Moreover, expressions (21.3.36) and (21.3.35a) ensure that the value function $P(v_0)$ is continuously differentiable in the promised value.

#### 21.3.6. Many households

Consider a large village in which a moneylender faces a continuum of such households. At the beginning of time $t=0$, before the realization of $y_0$, the moneylender offers each household $v_{\mathrm{aut}}$ (or maybe just a small amount more). As time unfolds, the moneylender executes the contract for each household. A society of such households would experience a “fanning out” of the distributions of consumption and continuation values across households for a while, to be followed by an eventual “fanning in” as the cross-sectional distribution of consumption asymptotically becomes concentrated at the single point $g_2(\bar v)$ computed earlier (i.e., the minimum $c$ such that the participation constraint will never again be binding). Notice that early on the moneylender would on average, across villagers, be collecting money from the villagers, depositing it in the bank, and receiving the gross interest rate $\beta^{-1}$ on the bank balance. Later he could be using the interest on his account outside the village to finance payments to the villagers. Eventually, the villagers are completely insured, i.e., they experience no fluctuations in their consumptions.

For a contract that offers initial promised value $v_0\in[v_{\mathrm{aut}},\bar w_S]$, constructed as above, we can compute the dynamics of the cross-section distribution of consumption by appealing to a law of large numbers of the kind used in chapter 18. At time 0, after the time 0 endowments have been realized, the cross-section distribution of consumption is evidently

$$\mathrm{Prob}\{c_0=\tilde c\}=\left(\sum_{s=1}^{k-1}\Pi_s\right), \tag{21.3.37a}$$

$$\mathrm{Prob}\{c_0\leq\bar c_j\}=\left(\sum_{s=1}^{j}\Pi_s\right),\ j\geq k. \tag{21.3.37b}$$

After $t$ periods,

$$\mathrm{Prob}\{c_t=\tilde c\}=\left(\sum_{s=1}^{k-1}\Pi_s\right)^{t+1}, \tag{21.3.38a}$$

$$\mathrm{Prob}\{c_t\leq\bar c_j\}=\left(\sum_{s=1}^{j}\Pi_s\right)^{t+1},\ j\geq k. \tag{21.3.38b}$$

From the cumulative distribution functions (21.3.37) and (21.3.38), it is easy to compute the corresponding densities

$$f_{j,t}=\mathrm{Prob}(c_t=\bar c_j) \tag{21.3.39}$$

where here we set $\bar c_j=\tilde c$ for all $j<k$. These densities allow us to compute the evolution over time of the moneylender’s bank balance. Starting with initial balance $\beta^{-1}B_{-1}=0$ at time 0, the moneylender’s balance at the bank evolves according to

$$B_t=\beta^{-1}B_{t-1}+\left(\sum_{j=1}^{S}\Pi_j\bar y_j-\sum_{j=1}^{S}f_{j,t}\bar c_j\right) \tag{21.3.40}$$

for $t\geq 0$, where $B_t$ denotes the end-of-period balance in period $t$. Let $\beta^{-1}=1+r$. After the cross-section distribution of consumption has converged to a distribution concentrated on $\bar c_S$, the moneylender’s bank balance will obey the difference equation

$$B_t=(1+r)B_{t-1}+E(y)-\bar c_S, \tag{21.3.41}$$

where $E(y)$ is the mean of $y$.

A convenient formula links $P(v_0)$ to the tail behavior of $B_t$, in particular, to the behavior of $B_t$ after the consumption distribution has converged to $\bar c_S$. Here we are once again appealing to a law of large numbers so that the expected profits $P(v_0)$ becomes a nonstochastic present value of profits associated with making a promise $v_0$ to a large number of households. Since the moneylender lets all surpluses and deficits accumulate in the bank account, it follows that $P(v_0)$ is equal to the present value of the sum of any future balances $B_t$ and the continuation value of the remaining profit stream. After all households’ promised values have converged to $\bar w_S$, the continuation value of the remaining profit stream is evidently equal to $\beta P(\bar w_S)$. Thus, for $t$ such that the distribution of $c$ has converged to $\bar c_s$, we deduce that

$$P(v_0)=\frac{B_t+\beta P(\bar w_S)}{(1+r)^t}. \tag{21.3.42}$$

Since the term $\beta P(\bar w_S)/(1+r)^t$ in expression (21.3.42) will vanish in the limit, the expression implies that the bank balances $B_t$ will eventually change at the gross rate of interest. If the initial $v_0$ is set so that $P(v_0)>0$ ($P(v_0)<0$), then the balances will eventually go to plus infinity (minus infinity) at an exponential rate. The asymptotic balances would be constant only if the initial $v_0$ is set so that $P(v_0)=0$. This has the following implications. First, recall from our calculations above that there can exist an initial promised value $v_0\in[v_{\mathrm{aut}},\bar w_S]$ such that $P(v_0)=0$ only if it is true that $P(\bar w_S)\leq 0$, which by (21.3.28a) implies that $E(y)\leq\bar c_S$. After imposing $P(v_0)=0$ and using the expression for $P(\bar w_S)$ in (21.3.28a), equation (21.3.42) becomes $B_t=-\beta\frac{E(y)-\bar c_S}{1-\beta}$, or

$$B_t=\frac{\bar c_S-E(y)}{r}\geq 0,$$

where we have used the definition $\beta^{-1}=1+r$. Thus, if the initial promised value $v_0$ is such that $P(v_0)=0$, then the balances will converge when all households’ promised values converge to $\bar w_S$. The interest earnings on those stationary balances will equal the one-period deficit associated with delivering $\bar c_S$ to every household while collecting endowments per capita equal to $E(y)\leq\bar c_S$.

After enough time has passed, all of the villagers will be perfectly insured because according to (21.3.38), $\lim_{t\to+\infty}\mathrm{Prob}(c_t=\bar c_S)=1$. How much time it takes to converge depends on the distribution $\Pi$. Eventually, everyone will have received the highest endowment realization sometime in the past, after which his continuation value remains fixed. Thus, this is a model of temporary imperfect insurance, as indicated by the eventual “fanning in” of the distribution of continuation values.

#### 21.3.7. An example

Figures 21.3.3 and 21.3.4 summarize aspects of the optimal contract for a version of our economy in which each household has an i.i.d. endowment process that is distributed as

$$\mathrm{Prob}(y_t=\bar y_s)=\frac{1-\lambda}{1-\lambda^S}\lambda^{s-1}$$

where $\lambda\in(0,1)$ and $\bar y_s=s+5$ is the $s$th possible endowment value, $s=1,\ldots,S$. The typical household’s one-period utility function is $u(c)=(1-\gamma)^{-1}c^{1-\gamma}$, where $\gamma$ is the household’s coefficient of relative risk aversion. We have assumed the parameter values $(\beta,S,\gamma,\lambda)=(.5,20,2,.95)$. The initial promised value $v_0$ is set so that $P(v_0)=0$.

The moneylender’s bank balance in Figure 21.3.3, panel d, starts at zero. The moneylender makes money at first, which he deposits in the bank. But as time passes, the moneylender’s bank balance converges to the point that he is earning just enough interest on his balance to finance the extra payments he must make to pay $\bar c_S$ to each household each period. These interest earnings make up for the deficiency of his per capita period income $E(y)$, which is less than his per period per capita expenditures $\bar c_S$.

![Figure 21.3.3](../images/chapter21/fig21-3-3-optimal-contract-panels.png)

*Figure 21.3.3: Optimal contract when $P(v_0)=0$. Panel a: $\bar c_s$ as function of maximum $\bar y_s$ experienced to date. Panel b: $\bar w_s$ as function of maximum $\bar y_s$ experienced. Panel c: $P(\bar w_s)$ as function of maximum $\bar y_s$ experienced. Panel d: The moneylender’s bank balance.*

![Figure 21.3.4](../images/chapter21/fig21-3-4-cdf-consumption.png)

*Figure 21.3.4: Cumulative distribution functions $F_t(c_t)$ for consumption for $t=0,2,5,10,25,100$ when $P(v_0)=0$ (later dates have c.d.f.s shifted to right).*

### 21.4. A Lagrangian method

Marcet and Marimon (1992, 1999) have proposed an approach that applies to most of the contract design problems of this chapter. They form a Lagrangian and use the Lagrange multipliers on incentive constraints to keep track of promises. Their approach extends the work of Kydland and Prescott (1980) and is related to Hansen, Epple, and Roberds’ (1985) formulation for linear quadratic environments.[4] We can illustrate the method in the context of the preceding model.

> **[Note 4]**　Marcet and Marimon’s method is a variant of the method used to compute Stackelberg or Ramsey plans in chapter 19. See chapter 19 for a more extensive review of the history of the ideas underlying Marcet and Marimon’s approach, in particular, some work from Great Britain in the 1980s by Miller, Salmon, Pearlman, Currie, and Levine.

Marcet and Marimon’s approach would be to formulate the problem directly in the space of stochastic processes (i.e., random sequences) and to form a Lagrangian for the moneylender. The contract specifies a stochastic process for consumption obeying the following constraints:

$$u(c_t)+E_t\sum_{j=1}^{\infty}\beta^j u(c_{t+j})\geq u(y_t)+\beta v_{\mathrm{aut}},\ \forall t\geq 0, \tag{21.4.1a}$$

$$E_{-1}\sum_{t=0}^{\infty}\beta^t u(c_t)\geq v, \tag{21.4.1b}$$

where $E_{-1}(\cdot)$ denotes the conditional expectation before $y_0$ has been realized. Here $v$ is the initial promised value to be delivered to the villager starting in period 0. Equation (21.4.1a) gives the participation constraints.

The moneylender’s Lagrangian is

$$J=E_{-1}\sum_{t=0}^{\infty}\beta^t\left\{(y_t-c_t)+\alpha_t\left[E_t\sum_{j=0}^{\infty}\beta^j u(c_{t+j})-[u(y_t)+\beta v_{\mathrm{aut}}]\right]\right\}+\phi\left[E_{-1}\sum_{t=0}^{\infty}\beta^t u(c_t)-v\right], \tag{21.4.2}$$

where $\{\alpha_t\}_{t=0}^{\infty}$ is a stochastic process of nonnegative Lagrange multipliers on the participation constraint of the villager and $\phi$ is the strictly positive multiplier on the initial promise-keeping constraint that states that the moneylender must deliver $v$. It is useful to transform the Lagrangian by making use of the following equality, which is a version of the “partial summation formula of Abel” (see Apostol, 1975, p. 194):

$$\sum_{t=0}^{\infty}\beta^t\alpha_t\sum_{j=0}^{\infty}\beta^j u(c_{t+j})=\sum_{t=0}^{\infty}\beta^t\mu_t u(c_t), \tag{21.4.3}$$

where

$$\mu_t=\mu_{t-1}+\alpha_t,\quad \text{with}\ \mu_{-1}=0. \tag{21.4.4}$$

Formula (21.4.3) can be verified directly. If we substitute formula (21.4.3) into formula (21.4.2) and use the law of iterated expectations to justify $E_{-1}E_t(\cdot)=E_{-1}(\cdot)$, we obtain

$$J=E_{-1}\sum_{t=0}^{\infty}\beta^t\left\{(y_t-c_t)+(\mu_t+\phi)u(c_t)-(\mu_t-\mu_{t-1})[u(y_t)+\beta v_{\mathrm{aut}}]\right\}-\phi v. \tag{21.4.5}$$

For a given value $v$, we seek a saddle point: a maximum with respect to $\{c_t\}$, a minimum with respect to $\{\mu_t\}$ and $\phi$. The first-order condition with respect to $c_t$ is

$$u'(c_t)=\frac{1}{\mu_t+\phi}, \tag{21.4.6a}$$

which is a version of equation (21.3.12). Thus, $-(\mu_t+\phi)$ equals $P'(w)$ from the previous section, so that the multipliers encode the information contained in the derivative of the moneylender’s value function. We also have the complementary slackness conditions

$$u(c_t)+E_t\sum_{j=1}^{\infty}\beta^j u(c_{t+j})-[u(y_t)+\beta v_{\mathrm{aut}}]\geq 0,\quad =0\ \text{if}\ \alpha_t>0; \tag{21.4.6b}$$

$$E_{-1}\sum_{t=0}^{\infty}\beta^t u(c_t)-v=0. \tag{21.4.6c}$$

Equation (21.4.6) together with the transition law (21.4.4) characterizes the solution of the moneylender’s maximization problem.

To explore the time profile of the optimal consumption process, we now consider some period $t\geq 0$ when $(y_t,\mu_{t-1},\phi)$ are known. First, we tentatively try the solution $\alpha_t=0$ (i.e., the participation constraint is not binding). Equation (21.4.4) instructs us then to set $\mu_t=\mu_{t-1}$, which by first-order condition (21.4.6a) implies that $c_t=c_{t-1}$. If this outcome satisfies participation constraint (21.4.6b), we have our solution for period $t$. If not, it signifies that the participation constraint binds. In other words, the solution has $\alpha_t>0$ and $c_t>c_{t-1}$.

Thus, equations (21.4.4) and (21.4.6a) immediately show us that $c_t$ is a nondecreasing random sequence, that $c_t$ stays constant when the participation constraint is not binding, and that it rises when the participation constraint binds.

The numerical computation of a solution to equation (21.4.5) is complicated by the fact that slackness conditions (21.4.6b) and (21.4.6c) involve conditional expectations of future endogenous variables $\{c_{t+j}\}$. Marcet and Marimon (1992) handle this complication by resorting to the parameterized expectation approach; that is, they replace the conditional expectation by a parameterized function of the state variables.[5] Marcet and Marimon (1992, 1999) describe a variety of other examples using the Lagrangian method. See Kehoe and Perri (2002) for an application to an international trade model.

> **[Note 5]**　For details on the implementation of the parameterized expectations approach in a simple growth model, see den Haan and Marcet (1990). The parameterized expectations method was applied by Krusell and Smith (1998) to compute an approximate equilibrium of an incomplete markets model with a fluctuating aggregate state variable. See chapter 18.
