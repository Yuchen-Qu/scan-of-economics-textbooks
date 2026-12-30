---
title: "Chapter 23: Incentives and Mechanism Design"
book: "Mas-Colell, Whinston & Green, Microeconomic Theory"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Microeconomic_Theory.pdf"
pdf_pages: "877-936"
printed_pages: "857-925"
transcribed: "2026-11-17"
---

# CHAPTER 23　Incentives and Mechanism Design

## 23.A　Introduction

In Chapter 21, we studied how individual preferences might be aggregated into social preferences and ultimately into a collective decision. However, an important feature of many settings in which collective decisions must be made is that individuals' actual preferences are not publicly observable. As a result, in one way or another, individuals must be relied upon to reveal this information.

In this chapter, we study how this information can be elicited, and the extent to which the information revelation problem constrains the ways in which social decisions can respond to individual preferences. This topic is known as the *mechanism design problem*.

Mechanism design has many important applications throughout economics. The design of voting procedures, the writing of contracts among parties who will come to have private information, and the construction of procedures for deciding upon public projects or environmental standards are all examples.[1]

> **[Note 1]**　Simple examples of the last two applications were encountered in Sections 14.C and 11.E, respectively.

The chapter is organized as follows. In Section 23.B, we introduce the mechanism design problem. We begin by illustrating the difficulties introduced by the need to elicit agents' preferences. We also define and discuss the concepts of *social choice functions* (already introduced in Section 21.E), *ex post efficiency*, *mechanisms*, *implementation*, *direct revelation mechanisms*, and *truthful implementation*.

In Section 23.C, we identify the circumstances under which a social choice function can be implemented in *dominant strategy equilibria* when agents' preferences are private information. Our analysis begins with a formal statement and proof of the *revelation principle*, a result that tells us that we can restrict attention to direct revelation mechanisms that induce agents to truthfully reveal their preferences. Using this fact, we then study the constraints that the information revelation problem puts on the set of implementable social choice functions. We first present the important *Gibbard–Satterthwaite theorem*, which provides a very negative conclusion for cases in which individual preferences can take unrestricted forms. In the rest of the section, we go on to study the special case of *quasilinear environments*, discussing in detail *Groves–Clarke mechanisms*.

In Section 23.D, we study implementation in *Bayesian Nash equilibria*. We begin by discussing the *expected externality mechanism* as an example of how the weaker Bayesian implementation concept can allow us to implement a wider range of social choice functions than is possible with dominant strategy implementation. We go on to provide a characterization of Bayesian implementable social choice functions for the case in which agents have quasilinear preferences that are linear in their type. As an application of this result, we prove the remarkable *revenue equivalence theorem* for auctions.

In Section 23.E, we consider the possibility that participation in a mechanism may be voluntary and study how the need to satisfy the resulting *participation constraints* limits the set of implementable social choice functions. Here we prove the important *Myerson–Satterthwaite theorem*, which shows that, under very general conditions, it is impossible to achieve ex post efficiency in bilateral trade settings when agents have private information and trade is voluntary.

In Section 23.F, we discuss the welfare comparison of mechanisms, defining the notions of *ex ante* and *interim incentive efficiency*, and providing several illustrations of the computation of welfare optimal Bayesian mechanisms.

Appendices A and B are devoted to, first, a discussion of the issue of multiple equilibria in mechanism design and, second, the issue of mechanism design when agents know each others' types but the mechanism designer does not (so-called *complete information environments*).

References for further reading are provided at the start of the various sections. We would be remiss, however, not to mention here two early seminal articles: Mirrlees (1971) and Hurwicz (1972).

## 23.B　The Mechanism Design Problem

In this section, we provide an introduction to the *mechanism design problem* that we study in detail in the rest of the chapter.

To begin, consider a setting with $I$ agents, indexed by $i=1,\ldots,I$. These agents must make a collective choice from some set $X$ of possible alternatives. Prior to the choice, however, each agent $i$ privately observes his preferences over the alternatives in $X$. Formally, we model this by supposing that agent $i$ privately observes a parameter, or signal, $\theta_i$ that determines his preferences. We will often refer to $\theta_i$ as agent $i$'s *type*. The set of possible types for agent $i$ is denoted $\Theta_i$. Each agent $i$ is assumed to be an expected utility maximizer, whose Bernoulli utility function when he is of type $\theta_i$ is $u_i(x,\theta_i)$. The ordinal preference relation over pairs of alternatives in $X$ that is associated with utility function $u_i(x,\theta_i)$ is denoted $\succcurlyeq_i(\theta_i)$. Agent $i$'s set of possible preference relations over $X$ is therefore given by

$$
\mathscr{R}_i=\{\succcurlyeq_i:\ \succcurlyeq_i=\succcurlyeq_i(\theta_i)\ \text{for some}\ \theta_i\in\Theta_i\}.
$$

Note that because $\theta_i$ is observed only by agent $i$, in the language of Section 8.E we are in a setting characterized by *incomplete information*. As in Section 8.E, we suppose that agents' types are drawn from a commonly known prior distribution. In particular, denoting a profile of the agents' types by $\theta=(\theta_1,\ldots,\theta_I)$, the probability density over the possible realizations of $\theta\in\Theta_1\times\cdots\times\Theta_I$ is $\phi(\cdot)$. The probability density $\phi(\cdot)$ as well as the sets $\Theta_1,\ldots,\Theta_I$ and the utility functions $u_i(\cdot,\theta_i)$ are assumed to be common knowledge among the agents, but the specific value of each agent $i$'s type is observed only by $i$.[2]

> **[Note 2]**　The formulation here is restrictive in one sense: in some settings of interest, agents' preferences over outcomes depend not only on their own observed signals but also on signals observed by others (e.g., agent $i$'s preferences over whether to hold a picnic indoors may depend on agent $j$'s knowledge of likely weather conditions). Through most of this chapter, we focus on the case in which an agent's preferences depend only on his own signal, known as the *private values* case. We generalize our analysis in Section 23.F.

Because the agents' preferences depend on the realizations of $\theta=(\theta_1,\ldots,\theta_I)$, the agents may want the collective decision to depend on $\theta$. To capture this dependence formally, we introduce in Definition 23.B.1 the notion of a *social choice function*, a concept already discussed in Section 21.E.[3]

> **[Note 3]**　In Section 21.E an agent's type was equivalent to his ordinal preferences over $X$, and so a social choice function was defined there simply as a mapping from $\mathscr{R}_1\times\cdots\times\mathscr{R}_I$ to $X$. Moreover, it was assumed there that for all $i$ we have $\mathscr{R}_i=\mathscr{R}$, the set of all possible ordinal preference orderings on $X$.

**Definition 23.B.1:** *A social choice function* is a function $f:\Theta_1\times\cdots\times\Theta_I\to X$ that, for each possible profile of the agents' types $(\theta_1,\ldots,\theta_I)$, assigns a collective choice $f(\theta_1,\ldots,\theta_I)\in X$.[4]

> **[Note 4]**　Two points should be noted about this definition. First, it restricts attention to *deterministic* social choice functions. This is largely for expository purposes; although much of the chapter considers deterministic social choice functions, in Sections 23.D to 23.F we allow social choice functions that assign *lotteries* over $X$. Second, as in Section 21.E, we limit our attention to single-valued choice functions.

One desirable feature for a social choice function to satisfy is the property of *ex post efficiency* described in Definition 23.B.2.

**Definition 23.B.2:** The social choice function $f:\Theta_1\times\cdots\times\Theta_I\to X$ is *ex post efficient* (or *Paretian*) if for no profile $\theta=(\theta_1,\ldots,\theta_I)$ is there an $x\in X$ such that $u_i(x,\theta_i)\ge u_i(f(\theta),\theta_i)$ for every $i$, and $u_i(x,\theta_i)>u_i(f(\theta),\theta_i)$ for some $i$.

Definition 23.B.2 says that a social welfare function is ex post efficient if it selects, for every profile $\theta=(\theta_1,\ldots,\theta_I)$, an alternative $f(\theta)\in X$ that is Pareto optimal given the agents' utility functions $u_1(\cdot,\theta_1),\ldots,u_I(\cdot,\theta_I)$.

The problem faced by the agents is that the $\theta_i$'s are not publicly observable, and so for the social choice $f(\theta_1,\ldots,\theta_I)$ to be chosen when the agents' types are $(\theta_1,\ldots,\theta_I)$, each agent $i$ must be relied upon to disclose his type $\theta_i$. However, for a given social choice function $f(\cdot)$, an agent may not find it to be in his best interest to reveal this information truthfully. We illustrate this information revelation problem in Examples 23.B.1 through 23.B.4, which range from very abstract to more applied settings.

**Example 23.B.1:** *An Abstract Social Choice Setting.* In the most abstract case, we are given a set $X$ and, for each agent $i$, a set $\mathscr{R}_i$ of possible rational preference orderings on $X$. To consider a very simple example, suppose that $X=\{x,y,z\}$ and that $I=2$. Suppose also that agent 1 has one possible type, so that $\Theta_1=\{\bar\theta_1\}$, and that agent 2 has two possible types, so that $\Theta_2=\{\theta'_2,\theta''_2\}$. The agents' possible preference orderings $\mathscr{R}_1=\{\succcurlyeq_1(\bar\theta_1)\}$ and $\mathscr{R}_2=\{\succcurlyeq_2(\theta'_2),\succcurlyeq_2(\theta''_2)\}$ are given by

<!-- No table number or title printed in the source; the agents' possible preference orderings are set in three columns (Example 23.B.1). -->
![Preference orderings in Example 23.B.1](../images/chapter23/fig23B1-preference-ordering.png)

<!--
\caption{Preference orderings of the agents' possible types (Example 23.B.1; no table number or title in the source)}
\label{tab:23B1-preference-ordering}
\begin{tabular}{c c c}
$\succcurlyeq_1(\bar\theta_1)$ & $\succcurlyeq_2(\theta'_2)$ & $\succcurlyeq_2(\theta''_2)$ \\
\cline{1-1}\cline{2-2}\cline{3-3}
$x$ & $z$ & $y$ \\
$y$ & $y$ & $x$ \\
$z$ & $x$ & $z$ \\
\end{tabular}
-->

[A higher positioned alternative is strictly preferred to a lower positioned one; so, for example, $x\succ_1(\bar\theta_1)y\succ_1(\bar\theta_1)z$.]

Now suppose that the agents wish to implement the ex post efficient social choice function $f(\cdot)$ with

$$
f(\bar\theta_1,\theta'_2)=y\qquad\text{and}\qquad f(\bar\theta_1,\theta''_2)=x.
$$

If so, then agent 2 must be relied upon to truthfully reveal his preferences. But it is apparent that he will not find it in his interest to do so: When $\theta_2=\theta''_2$, agent 2 will wish to lie and claim that his type is $\theta'_2$.

In abstract social choice settings, a case of central interest arises when $\mathscr{R}_i$ is, for each agent $i$, equal to $\mathscr{R}$, the set of all possible rational preference relations on $X$. In this case, an agent has many possible false claims that he can make and, intuitively, it may be very difficult for a social choice function always to induce the agents to reveal their preferences truthfully. We will see a formal illustration of this point in Section 23.C when we present the Gibbard–Satterthwaite theorem. $\blacksquare$

**Example 23.B.2:** *A Pure Exchange Economy.* Consider a pure exchange economy with $L$ goods and $I$ consumers in which agent $i$ has consumption set $\mathbb{R}^L_+$ and endowment vector $\omega_i=(\omega_{1i},\ldots,\omega_{Li})\gg 0$ (see Chapter 15). The set of alternatives is

$$
X=\{(x_1,\ldots,x_I):\ x_i\in\mathbb{R}^L_+\ \text{and}\ \sum_i x_{\ell i}\le\sum_i \omega_{\ell i}\ \text{for}\ \ell=1,\ldots,L\}.
$$

In this setting it may be natural to suppose that $\mathscr{R}_i$, each consumer $i$'s set of possible preference relations over alternatives in $X$, is a subset of $\mathscr{R}_E$, the set of individualistic (i.e., depending on $x_i$ only), monotone, and convex preference relations on $X$.

To consider a simple example, suppose that $I=2$, that consumer 1 has only one possible type, so that $\Theta_1=\{\bar\theta_1\}$ and $\mathscr{R}_1=\{\succcurlyeq_1(\bar\theta_1)\}$, and that for consumer 2 we have $\mathscr{R}_2=\mathscr{R}_E$. Imagine then that we try to implement a social choice function that, for each pair $(\succcurlyeq_1(\theta_1),\succcurlyeq_2(\theta_2))$, chooses a Walrasian equilibrium allocation (note that this social choice function is ex post efficient). As Figure 23.B.1 illustrates, consumer 2 will not generally find it optimal to reveal his preferences truthfully. In the figure, $f(\bar\theta_1,\theta'_2)$ is the unique Walrasian equilibrium when preferences are $(\succcurlyeq_1(\bar\theta_1),\succcurlyeq_2(\theta'_2))$ [it is the unique intersection of the consumers' offer curves $OC_1$ and $OC'_2$ occurring at a point other than the endowment point]. However, by claiming that he has type $\theta''_2$, which has as its offer curve $OC''_2$, consumer 2 can obtain the allocation $f(\bar\theta_1,\theta''_2)$ [the unique Walrasian equilibrium allocation when preferences are $(\succcurlyeq_1(\bar\theta_1),\succcurlyeq_2(\theta''_2))$], an allocation that he strictly prefers to $f(\bar\theta_1,\theta'_2)$ when his preferences are $\succcurlyeq_2(\theta'_2)$. $\blacksquare$

![Figure 23.B.1](../images/chapter23/fig23B1-walrasian-equilibrium.png)
*Figure 23.B.1 In the social choice function that selects a Walrasian equilibrium for each preference profile, agent 2 has an incentive to claim to be type $\theta''_2$ when he is really type $\theta'_2$.*

**Example 23.B.3:** *A Public Project.* Consider a situation in which $I$ agents must decide whether to undertake a public project, such as building a bridge, whose cost must be funded by the agents themselves. An outcome is a vector $x=(k,t_1,\ldots,t_I)$, where $k\in\{0,1\}$ is the decision whether to build the bridge ($k=1$ if the bridge is built, and $k=0$ if not), and $t_i\in\mathbb{R}$ is a monetary transfer to (or from, if $t_i<0$) agent $i$. The cost of the project is $c\ge 0$ and so the set of feasible alternatives for the $I$ agents is

$$
X=\{(k,t_1,\ldots,t_I):\ k\in\{0,1\},\ t_i\in\mathbb{R}\ \text{for all}\ i,\ \text{and}\ \sum_i t_i\le -ck\}.
$$

The constraint $\sum_i t_i\le -ck$ reflects the fact that there is no source of outside funding for the agents (so that we must have $c+\sum_i t_i\le 0$ if $k=1$, and $\sum_i t_i\le 0$ if $k=0$). We assume that type $\theta_i$'s Bernoulli utility function has the quasilinear form

$$
u_i(x,\theta_i)=\theta_i k+(\bar m_i+t_i),
$$

where $\bar m_i$ is agent $i$'s initial endowment of the numeraire (“money”) and $\theta_i\in\mathbb{R}$. We can then interpret $\theta_i$ as agent $i$'s willingness to pay for the bridge.

In this context, the social choice function $f(\theta)=(k(\theta),t_1(\theta),\ldots,t_I(\theta))$ is ex post efficient if, for all $\theta$,

$$
k(\theta)=\begin{cases} 1 & \text{if}\ \sum_i \theta_i\ge c, \\ 0 & \text{otherwise,} \end{cases} \tag{23.B.1}
$$

and

$$
\sum_i t_i(\theta)=-ck(\theta). \tag{23.B.2}
$$

Suppose that the agents wish to implement a social choice function that satisfies (23.B.1) and (23.B.2) and in which an egalitarian contribution rule is followed, that is, in which $t_i(\theta)=-(c/I)k(\theta)$. To consider a simple example, suppose that $\Theta_i=\{\bar\theta_i\}$ for $i\ne 1$ (so that all agents other than agent 1 have preferences that are known) and $\Theta_1=[0,\infty)$. Suppose also that $c>\sum_{i\ne 1}\bar\theta_i>c(I-1)/I$. These inequalities imply, first, that with this social choice function agent 1's type is critical for whether the bridge is built (if $\theta_1\ge c-\sum_{i\ne 1}\bar\theta_i$ it is; if $\theta_1<c-\sum_{i\ne 1}\bar\theta_i$ it is not), and that the sum of the utilities of agents $2,\ldots,I$ is strictly greater if the bridge is built under this egalitarian contribution rule than if it is not built [since $\sum_{i\ne 1}\bar\theta_i-c(I-1)/I>0$].

Let us examine agent 1's incentives for truthfully revealing his type when $\theta_1=c-\sum_{i\ne 1}\bar\theta_i+\varepsilon$ for $\varepsilon>0$. If agent 1 reveals his true preferences, the bridge will be built because

$$
\left(c-\sum_{i\ne 1}\bar\theta_i+\varepsilon\right)+\sum_{i\ne 1}\bar\theta_i>c.
$$

Agent 1's utility in this case is

$$
\begin{aligned}
\theta_1+\bar m_1-\frac{c}{I}&=\left(c-\sum_{i\ne 1}\bar\theta_i+\varepsilon\right)+\bar m_1-\frac{c}{I}\\
&=\left(\frac{c(I-1)}{I}-\sum_{i\ne 1}\bar\theta_i+\varepsilon\right)+\bar m_1.
\end{aligned}
$$

But, for $\varepsilon>0$ small enough, this is less than $\bar m_1$, which is agent 1's utility if he instead claims that $\theta_1=0$, a claim that results in the bridge not being built. Thus, agent 1 will prefer not to tell the truth. Intuitively, under this allocation rule, when agent 1 causes the bridge to be built he has a positive externality on the other agents (in the aggregate). Because he fails to internalize this effect, he has an incentive to understate his benefit from the project. $\blacksquare$

**Example 23.B.4:** *Allocation of a Single Unit of an Indivisible Private Good.* Consider a setting in which there is a single unit of an indivisible private good to be allocated to one of $I$ agents. Monetary transfers can also be made. An outcome here may be represented by a vector $x=(y_1,\ldots,y_I,t_1,\ldots,t_I)$, where $y_i=1$ if agent $i$ gets the good, $y_i=0$ if agent $i$ does not get the good, and $t_i$ is the monetary transfer received by agent $i$. The set of feasible alternatives is then

$$
X=\{(y_1,\ldots,y_I,t_1,\ldots,t_I):\ y_i\in\{0,1\}\ \text{and}\ t_i\in\mathbb{R}\ \text{for all}\ i,\ \sum_i y_i=1,\ \text{and}\ \sum_i t_i\le 0\}.
$$

We suppose that type $\theta_i$'s Bernoulli utility function takes the quasilinear form

$$
u_i(x,\theta_i)=\theta_i y_i+(\bar m_i+t_i),
$$

where $\bar m_i$ is once again agent $i$'s initial endowment of the numeraire (“money”). Here $\theta_i\in\mathbb{R}$ can be viewed as agent $i$'s valuation of the good, and we take the set of possible valuations for agent $i$ to be $\Theta_i=[\underline\theta_i,\bar\theta_i]\subset\mathbb{R}$.

In this situation, a social choice function $f(\theta)=(y_1(\theta),\ldots,y_I(\theta),t_1(\theta),\ldots,t_I(\theta))$ is ex post efficient if it always allocates the good to the agent who has the highest valuation (or to one of them if there are several) and if it involves no waste of the numeraire; that is, if for all $\theta=(\theta_1,\ldots,\theta_I)\in\Theta_1\times\cdots\times\Theta_I$,

$$
y_i(\theta)(\theta_i-\mathrm{Max}\{\theta_1,\ldots,\theta_I\})=0\qquad\text{for all}\ i
$$

and

$$
\sum_i t_i(\theta)=0.
$$

Two special cases that have received a great deal of attention in the literature deserve mention. The first is the case of *bilateral trade*. In this case we have $I=2$; agent 1 is interpreted as the initial owner of the good (the “seller”), and agent 2 is the potential purchaser of the good (the “buyer”). When $\underline\theta_2>\bar\theta_1$ there are certain to be gains from trade regardless of the realizations of $\theta_1$ and $\theta_2$; when $\underline\theta_1>\bar\theta_2$ there are certain to be no gains from trade; finally, if $\underline\theta_2<\bar\theta_1$ and $\underline\theta_1<\bar\theta_2$ then there may or may not be gains from trade, depending on the realization of $\theta$.

The second special case is the *auction* setting. Here, one agent, whom we shall designate as agent 0, is interpreted as the seller of the good (the “auctioneer”) and is assumed to derive no value from it (more generally, the seller might have a known value $\theta_0=\bar\theta_0$ different from zero). The other agents, $1,\ldots,I$, are potential buyers (the “bidders”).[5]

> **[Note 5]**　Note that, for ease of notation, we take there to be $I+1$ agents in the auction setting.

To illustrate the problem with information revelation in this example, consider an auction setting with two buyers ($I=2$). In the previous examples, we simplified the discussion of information revelation by assuming that only one agent has more than one possible type. We now suppose instead that both buyers' (privately observed) valuations $\theta_i$ are drawn independently from the uniform distribution on $[0,1]$ and that this fact is common knowledge among the agents. Consider the social choice function $f(\theta)=(y_0(\theta),y_1(\theta),y_2(\theta),t_0(\theta),t_1(\theta),t_2(\theta))$ in which

$$
y_1(\theta)=1\qquad\text{if}\ \theta_1\ge\theta_2;\qquad=0\ \text{if}\ \theta_1<\theta_2 \tag{23.B.3}
$$

$$
y_2(\theta)=1\qquad\text{if}\ \theta_1<\theta_2;\qquad=0\ \text{if}\ \theta_1\ge\theta_2 \tag{23.B.4}
$$

$$
y_0(\theta)=0\qquad\text{for all}\ \theta \tag{23.B.5}
$$

$$
t_1(\theta)=-\theta_1 y_1(\theta) \tag{23.B.6}
$$

$$
t_2(\theta)=-\theta_2 y_2(\theta) \tag{23.B.7}
$$

$$
t_0(\theta)=-(t_1(\theta)+t_2(\theta)). \tag{23.B.8}
$$

In this social choice function, the seller gives the good to the buyer with the highest valuation (to buyer 1 if there is a tie) and this buyer gives the seller a payment equal to his valuation (the other, low-valuation buyer makes no transfer payment to the seller). Note that $f(\cdot)$ is not only ex post efficient but also is very attractive for the seller: if $f(\cdot)$ can be implemented, the seller will capture all of the consumption benefits that are generated by the good.

Suppose we try to implement this social choice function. Assume that the buyers are expected utility maximizers. We now ask: If buyer 2 always announces his true value, will buyer 1 find it optimal to do the same? For each value of $\theta_1$, buyer 1's problem is to choose the valuation to announce, say $\hat\theta_1$, so as to solve

$$
\mathrm{Max}_{\hat\theta_1}\ (\theta_1-\hat\theta_1)\,\mathrm{Prob}\,(\theta_2\le\hat\theta_1)
$$

or

$$
\mathrm{Max}_{\hat\theta_1}\ (\theta_1-\hat\theta_1)\hat\theta_1.
$$

The solution to this problem has buyer 1 set $\hat\theta_1=\theta_1/2$. We see then that if buyer 2 always tells the truth, truth telling is *not* optimal for buyer 1. A similar point applies to buyer 2. Intuitively, for this social choice function, a buyer has an incentive to understate his valuation so as to lower the transfer he must make in the event that he has the highest announced valuation and gets the good. The cost to him of doing this is that he gets the good less often, but this is a cost worth incurring to at least some degree.[6] Thus, we again see that there may be a problem in implementing certain social choice functions in settings in which information is privately held. (For a similar point in the bilateral trade context, see Exercise 23.B.2.)

> **[Note 6]**　This trade-off is similar to that faced by a monopolist (see Section 12.B): when the monopolist raises his price, he lowers his sales but makes more on his remaining sales.

Although buyers have an incentive to lie given the social choice function described in (23.B.3) to (23.B.8), this is *not* true of *all* social choice functions in this auction setting. To see this point, suppose we try to implement the social choice function $\tilde f(\cdot)$ that has the same allocation rule as that above [i.e., in which the functions $y_i(\cdot)$ for $i=0,1,2$ are the same as those described in (23.B.3) to (23.B.5)] but instead has transfer functions

$$
t_1(\theta)=-\theta_2 y_1(\theta)
$$

$$
t_2(\theta)=-\theta_1 y_2(\theta)
$$

$$
t_0(\theta)=-(t_1(\theta)+t_2(\theta)).
$$

In this social choice function, instead of buyer $i$ paying the seller an amount equal to his own valuation $\theta_i$ if he wins the object, he now pays $\theta_j$, where $j\ne i$; that is, he pays an amount equal to the *second-highest valuation*. Consider buyer 1's incentives for truth telling now. If buyer 2 announces his valuation to be $\hat\theta_2\le\theta_1$, buyer 1 can receive a utility of $(\theta_1-\hat\theta_2)\ge 0$ by truthfully announcing that his valuation is $\theta_1$. For any other announcement, buyer 1's resulting utility is either the same (if he announces a valuation of at least $\hat\theta_2$) or zero (if he announces a valuation below $\hat\theta_2$). So if $\hat\theta_2\le\theta_1$, announcing the truth is weakly best for buyer 1. On the other hand, if buyer 2's announced valuation is $\hat\theta_2>\theta_1$, then buyer 1's utility is 0 if he reveals his true valuation. However, buyer 1 can receive only a negative utility by making a false claim that gets him the good (a claim that his valuation is at least $\hat\theta_2$). We conclude that truth telling is optimal for buyer 1 regardless of what buyer 2 announces. Formally, in the language of the theory of games, truth telling is a weakly dominant strategy for buyer 1 (see Section 8.B). A similar conclusion follows for buyer 2. Thus, this social choice function *is* implementable even though the buyers' valuations are private information: it suffices to simply ask each buyer to report his type, and then to choose $\tilde f(\theta)$.[7] $\blacksquare$

> **[Note 7]**　For other examples of implementable social choice functions, see Exercise 23.B.1.

Examples 23.B.1 to 23.B.4 suggest that when agents' types are privately observed the information revelation problem may constrain the set of social choice functions that can be successfully implemented. With these examples as motivation, we can now pose the central question that is our focus in this chapter: *What social choice functions can be implemented when agents' types are private information?*

To answer this question, we need in principle to begin by thinking of all the possible ways in which a social choice function might be implemented. In the above examples we have implicitly imagined a very simple scenario in which each agent $i$ is asked to directly reveal $\theta_i$ and then, given the announcements $(\hat\theta_1,\ldots,\hat\theta_I)$, the alternative $f(\hat\theta_1,\ldots,\hat\theta_I)\in X$ is chosen. But this is not the only way a social choice function might be implemented. In particular, a given social choice function might be *indirectly* implemented by having the agents interact through some type of institution in which there are rules governing the actions the agents may take and how these actions translate into a social outcome. To illustrate this point, Examples 23.B.5 and 23.B.6 study two commonly used auction institutions.

**Example 23.B.5:** *First-Price Sealed-Bid Auction.* Consider again the auction setting introduced in Example 23.B.4. In a *first-price sealed-bid auction* each potential buyer $i$ is allowed to submit a sealed bid, $b_i\ge 0$. The bids are then opened and the buyer with the highest bid gets the good and pays an amount equal to his bid to the seller.[8]

> **[Note 8]**　If there are several highest bids, we suppose that the lowest numbered of these bidders gets the good. We could equally well randomize among the highest bidders if there are more than one, but this would require that we expand the set of alternatives to $\Delta(X)$, the set of all lotteries over $X$. In fact, we do precisely this when we study auctions in Sections 23.D and 23.F.

To be specific, consider again the case where there are two potential buyers ($I=2$) and each $\theta_i$ is independently drawn from the uniform distribution on $[0,1]$. We will look for an equilibrium in which each buyer's strategy $b_i(\cdot)$ takes the form $b_i(\theta_i)=\alpha_i\theta_i$ for $\alpha_i\in[0,1]$. Suppose that buyer 2's strategy has this form, and consider buyer 1's problem. For each $\theta_1$ he wants to solve

$$
\mathrm{Max}_{b_1\ge 0}\ (\theta_1-b_1)\,\mathrm{Prob}\,(b_2(\theta_2)\le b_1).
$$

Since buyer 2's highest possible bid is $\alpha_2$ (he submits a bid of $\alpha_2$ when $\theta_2=1$), it is evident that buyer 1 should never bid more than $\alpha_2$. Moreover, since $\theta_2$ is uniformly distributed on $[0,1]$ and $b_2(\theta_2)\le b_1$ if and only if $\theta_2\le(b_1/\alpha_2)$, we can write buyer 1's problem as

$$
\mathrm{Max}_{b_1\in[0,\alpha_2]}\ (\theta_1-b_1)(b_1/\alpha_2).
$$

The solution to this problem is

$$
b_1(\theta_1)=\begin{cases} \tfrac12\theta_1 & \text{if}\ \tfrac12\theta_1\le\alpha_2, \\ \alpha_2 & \text{if}\ \tfrac12\theta_1>\alpha_2. \end{cases}
$$

By similar reasoning,

$$
b_2(\theta_2)=\begin{cases} \tfrac12\theta_2 & \text{if}\ \tfrac12\theta_2\le\alpha_1, \\ \alpha_1 & \text{if}\ \tfrac12\theta_2>\alpha_1. \end{cases}
$$

Letting $\alpha_1=\alpha_2=\tfrac12$, we see that the strategies $b_i(\theta_i)=\tfrac12\theta_i$ for $i=1,2$ constitute a Bayesian Nash equilibrium for this auction. Thus, there is a Bayesian Nash equilibrium of this first-price sealed-bid auction that indirectly yields the outcomes specified by the social choice function $f(\theta)=(y_0(\theta),y_1(\theta),y_2(\theta),t_0(\theta),t_1(\theta),t_2(\theta))$ in which

$$
y_1(\theta)=1\qquad\text{if}\ \theta_1\ge\theta_2;\qquad=0\ \text{if}\ \theta_1<\theta_2 \tag{23.B.9}
$$

$$
y_2(\theta)=1\qquad\text{if}\ \theta_1<\theta_2;\qquad=0\ \text{if}\ \theta_1\ge\theta_2 \tag{23.B.10}
$$

$$
y_0(\theta)=0\qquad\text{for all}\ \theta \tag{23.B.11}
$$

$$
t_1(\theta)=-\tfrac12\theta_1 y_1(\theta) \tag{23.B.12}
$$

$$
t_2(\theta)=-\tfrac12\theta_2 y_2(\theta) \tag{23.B.13}
$$

$$
t_0(\theta)=-(t_1(\theta)+t_2(\theta)). \tag{23.B.14}
$$

$\blacksquare$

**Example 23.B.6:** *Second-Price Sealed-Bid Auction.*[9] Once again, consider the auction setting described in Example 23.B.4. In a *second-price sealed-bid auction*, each potential buyer $i$ is allowed to submit a sealed bid, $b_i\ge 0$. The bids are then opened and the buyer with the highest bid gets the good, but now he pays the seller an amount equal to the *second-highest bid*.[10]

> **[Note 9]**　This auction is also called a *Vickrey auction*, after Vickrey (’1961).

> **[Note 10]**　If there is more than one highest bid, we again select the lowest-numbered of these bidders.

By reasoning that parallels that at the end of Example 23.B.4, the strategy $b_i(\theta_i)=\theta_i$ for all $\theta_i\in[0,1]$ is a weakly dominant strategy for each buyer $i$ (see Exercise 23.B.3). Thus, when $I=2$ the second-price sealed-bid auction implements the social choice function $f(\theta)=(y_0(\theta),y_1(\theta),y_2(\theta),t_0(\theta),t_1(\theta),t_2(\theta))$ in which

$$
y_1(\theta)=1\qquad\text{if}\ \theta_1\ge\theta_2;\qquad=0\ \text{if}\ \theta_1<\theta_2
$$

$$
y_2(\theta)=1\qquad\text{if}\ \theta_1<\theta_2;\qquad=0\ \text{if}\ \theta_1\ge\theta_2
$$

$$
y_0(\theta)=0\qquad\text{for all}\ \theta
$$

$$
t_1(\theta)=-\theta_2 y_1(\theta)
$$

$$
t_2(\theta)=-\theta_1 y_2(\theta)
$$

$$
t_0(\theta)=-(t_1(\theta)+t_2(\theta)).
$$

Examples 23.B.5 and 23.B.6 illustrate that, as a general matter, we need to consider not only the possibility of directly implementing social choice functions by asking agents to reveal their types but also their indirect implementation through the design of institutions in which the agents interact. The formal representation of such an institution is known as a *mechanism*.

**Definition 23.B.3:** *A mechanism* $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ is a collection of $I$ strategy sets $(S_1,\ldots,S_I)$ and an outcome function $g:S_1\times\cdots\times S_I\to X$.

A mechanism can be viewed as an institution with rules governing the procedure for making the collective choice. The allowed actions of each agent $i$ are summarized by the strategy set $S_i$, and the rule for how agents' actions get turned into a social choice is given by the outcome function $g(\cdot)$.

Formally, the mechanism $\Gamma$ combined with possible types $(\Theta_1,\ldots,\Theta_I)$, probability density $\phi(\cdot)$, and Bernoulli utility functions $(u_1(\cdot),\ldots,u_I(\cdot))$ defines a Bayesian game of incomplete information. That is, letting $\tilde u_i(s_1,\ldots,s_I,\theta_i)=u_i(g(s_1,\ldots,s_I),\theta_i)$, the game

$$
[I,\ \{S_i\},\ \{\tilde u_i(\cdot)\},\ \Theta_1\times\cdots\times\Theta_I,\ \phi(\cdot)]
$$

is exactly the type of Bayesian game studied in Section 8.E. Note that a mechanism could in principle be a complex dynamic procedure, in which case the elements of the strategy sets $S_i$ would consist of contingent plans of action (see Chapter 7).[11]

> **[Note 11]**　Note also that we are representing the game created by a mechanism using its normal form. For all the analysis that follows in the text this will be sufficient. In Appendix B, however, we consider a case where the extensive form representation is used.

For the auction setting, the first-price sealed-bid auction is the mechanism in which $S_i=\mathbb{R}_+$ for all $i$ and, given the bids $(b_1,\ldots,b_I)\in\mathbb{R}^I_+$, the outcome function $g(b_1,\ldots,b_I)=(\{y_i(b_1,\ldots,b_I)\}_{i=1}^I,\{t_i(b_1,\ldots,b_I)\}_{i=1}^I)$ is such that

$$
y_i(b_1,\ldots,b_I)=1\qquad\text{if and only if}\qquad i=\mathrm{Min}\{j:\ b_j=\mathrm{Max}\{b_1,\ldots,b_I\}\},
$$

$$
t_i(b_1,\ldots,b_I)=-b_i y_i(b_1,\ldots,b_I).
$$

In the second-price sealed-bid auction, on the other hand, we have the same strategy sets and functions $y_i(\cdot)$, but instead $t_i(b_1,\ldots,b_I)=-\mathrm{Max}\{b_j:j\ne i\}\,y_i(b_1,\ldots,b_I)$.

A strategy for agent $i$ in the game of incomplete information created by a mechanism $\Gamma$ is a function $s_i:\Theta_i\to S_i$ giving agent $i$'s choice from $S_i$ for each possible type in $\Theta_i$ that he might have. Loosely put, we say that a mechanism *implements* social choice function $f(\cdot)$ if there is an equilibrium of the game induced by the mechanism that yields the same outcomes as $f(\cdot)$ for each possible profile of types $\theta=(\theta_1,\ldots,\theta_I)$. This is stated formally in Definition 23.B.4.

**Definition 23.B.4:** The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *implements* social choice function $f(\cdot)$ if there is an equilibrium strategy profile $(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ of the game induced by $\Gamma$ such that $g(s_1^*(\theta_1),\ldots,s_I^*(\theta_I))=f(\theta_1,\ldots,\theta_I)$ for all $(\theta_1,\ldots,\theta_I)\in\Theta_1\times\cdots\times\Theta_I$.

Note, however, that we have not specified in Definition 23.B.4 exactly what we mean by an “equilibrium”. This is because, as we have seen in Part II, there is no single equilibrium concept that is universally agreed upon as *the* appropriate solution concept for games. As a result, the mechanism design literature has investigated the implementation question for a variety of solution concepts. In Sections 23.C and 23.D we focus on two central solution concepts: dominant strategy equilibrium and Bayesian Nash equilibrium.[12]

> **[Note 12]**　Appendix B considers several other equilibrium concepts in the special context of *complete information* settings in which the players observe each others' types.

Note also that the notion of implementation that we have adopted in Definition 23.B.4 is in one sense a weak one: in particular, the mechanism $\Gamma$ may have *more than one equilibrium*, but Definition 23.B.4 requires only that *one of them* induce outcomes in accord with $f(\cdot)$. Implicitly, then, Definition 23.B.4 assumes that, if multiple equilibria exist, the agents will play the equilibrium that the mechanism designer wants. Throughout the chapter we shall stick to this notion of implementation. Appendix A is devoted to a further discussion of this issue.

The identification of all social choice functions that are implementable may seem like a daunting task because, in principle, it appears that we need to consider all possible mechanisms—a very large set. Fortunately, an important result known as the *revelation principle* (to be formally stated and proven in Sections 23.C and 23.D) tells us that we can often restrict attention to the very simple type of mechanisms that we were implicitly considering at the outset, that is, mechanisms in which each agent is asked to reveal his type, and given the announcements $(\hat\theta_1,\ldots,\hat\theta_I)$, the alternative chosen is $f(\hat\theta_1,\ldots,\hat\theta_I)\in X$.[13] These are known as *direct revelation mechanisms*, and formally constitute a special case of the mechanisms of Definition 23.B.3.

> **[Note 13]**　Some early versions of the revelation principle were derived by Gibbard (1973), Green and Laffont (1977), Myerson (1979), and Dasgupta, Hammond and Maskin (1979).

**Definition 23.B.5:** *A direct revelation mechanism* is a mechanism in which $S_i=\Theta_i$ for all $i$ and $g(\theta)=f(\theta)$ for all $\theta\in\Theta_1\times\cdots\times\Theta_I$.

Moreover, as we shall see, the revelation principle also tells us that we can further restrict our attention to direct revelation mechanisms in which *truth telling is an optimal strategy for each agent*. This fact motivates the notion of *truthful implementation* that we introduce in Definition 23.B.6 (we are again purposely vague in the definition about the equilibrium concept we wish to employ).

**Definition 23.B.6:** The social choice function $f(\cdot)$ is *truthfully implementable* (or *incentive compatible*) if the direct revelation mechanism $\Gamma=(\Theta_1,\ldots,\Theta_I,f(\cdot))$ has an equilibrium $(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ in which $s_i^*(\theta_i)=\theta_i$ for all $\theta_i\in\Theta_i$, and all $i=1,\ldots,I$; that is, if truth telling by each agent $i$ constitutes an equilibrium of $\Gamma=(\Theta_1,\ldots,\Theta_I,f(\cdot))$.

To offer a hint as to why we may be able to restrict attention to direct revelation mechanisms that induce truth telling, we briefly verify that the social choice functions that are implemented indirectly through the first-price and second-price sealed-bid auctions of Examples 23.B.5 and 23.B.6 can also be truthfully implemented using a direct revelation mechanism. In fact, for the second-price sealed-bid auction of Example 23.B.6 we have already seen this fact, because the social choice function implemented by the second-price auction is exactly the social choice function that we studied at the end of Example 23.B.4 in which truth telling is a weakly dominant strategy for both buyers. Example 23.B.7 considers the first-price sealed-bid auction.

**Example 23.B.7:** *Truthful Implementation of the Social Choice Function Implemented by the First-Price Sealed-Bid Auction.* When facing the direct revelation mechanism $(\Theta_1,\ldots,\Theta_I,f(\cdot))$ with $f(\theta)=(y_0(\theta),y_1(\theta),y_2(\theta),t_0(\theta),t_1(\theta),t_2(\theta))$ satisfying (23.B.9) to (23.B.14), buyer 1's optimal announcement $\hat\theta_1$ when he has type $\theta_1$ solves

$$
\mathrm{Max}_{\hat\theta_1}\ (\theta_1-\tfrac12\hat\theta_1)\,\mathrm{Prob}\,(\theta_2\le\hat\theta_1)
$$

or

$$
\mathrm{Max}_{\hat\theta_1}\ (\theta_1-\tfrac12\hat\theta_1)\hat\theta_1.
$$

The first-order condition for this problem gives $\hat\theta_1=\theta_1$. So truth telling is buyer 1's optimal strategy given that buyer 2 always tells the truth. A similar conclusion follows for buyer 2. Thus, the social choice function implemented by the first-price sealed-bid auction (in a Bayesian Nash equilibrium) can also be truthfully implemented (in a Bayesian Nash equilibrium) through a direct revelation mechanism. That is, the social choice function (23.B.9) to (23.B.14) is incentive compatible. $\blacksquare$

Because of the revelation principle, when we explore in Sections 23.C and 23.D the constraints that incomplete information about types puts on the set of implementable social choice functions, we will be able to restrict our analysis to identifying those social choice functions that can be truthfully implemented.

Finally, we note that, in some applications, participation in the mechanism may be *voluntary*, and so a social choice function must not only induce truthful revelation of information but must also satisfy certain *participation* (or *individual rationality*) *constraints* if it is to be successfully implemented. In Sections 23.C and 23.D, however, we shall abstract from issues of participation to focus exclusively on the information revelation problem. We introduce participation constraints in Section 23.E.

## 23.C　Dominant Strategy Implementation

In this section, we study implementation in *dominant strategies*.[14] Throughout we follow the notation introduced in Section 23.B: The vector of agents' types $\theta=(\theta_1,\ldots,\theta_I)$ is drawn from the set $\Theta=\Theta_1\times\cdots\times\Theta_I$ according to a probability density $\phi(\cdot)$, and agent $i$'s Bernoulli utility function over the alternatives in $X$ given his type $\theta_i$ is $u_i(x,\theta_i)$. We also adopt the notational convention of writing $\theta_{-i}=(\theta_1,\ldots,\theta_{i-1},\theta_{i+1},\ldots,\theta_I)$, $\theta=(\theta_i,\theta_{-i})$, and $\Theta_{-i}=\Theta_1\times\cdots\times\Theta_{i-1}\times\Theta_{i+1}\times\cdots\times\Theta_I$. A mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ is a collection of $I$ sets $S_1,\ldots,S_I$, each $S_i$ containing agent $i$'s possible actions (or plans of action), and an outcome function $g:S\to X$, where $S=S_1\times\cdots\times S_I$. As discussed in Section 23.B, a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ combined with possible types $(\Theta_1,\ldots,\Theta_I)$, density $\phi(\cdot)$, and Bernoulli utility functions $(u_1(\cdot),\ldots,u_I(\cdot))$ defines a Bayesian game of incomplete information (see Section 8.E). We will also often write $s_{-i}=(s_1,\ldots,s_{i-1},s_{i+1},\ldots,s_I)$, $s=(s_i,s_{-i})$, and $S_{-i}=S_1\times\cdots\times S_{i-1}\times S_{i+1}\times\cdots\times S_I$.

> **[Note 14]**　Good sources for further reading on the subject of this section are Dasgupta, Hammond and Maskin (1979) and Green and Laffont (1979).

Recall from Section 8.B that a strategy $s_i$ is a weakly dominant strategy for a player $i$ in a game if it gives him at least as large a payoff as any of his other possible strategies for every possible strategy that his rivals might play. In the present incomplete information environment, strategy $s_i:\Theta_i\to S_i$ is a weakly dominant strategy for agent $i$ in mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ if, for all $\theta_i\in\Theta_i$ and all possible strategies for agents $j\ne i$, $s_{-i}(\cdot)=[s_1(\cdot),\ldots,s_{i-1}(\cdot),s_{i+1}(\cdot),\ldots,s_I(\cdot)]$,[15]

$$
E_{\theta_{-i}}\left[u_i(g(s_i(\theta_i), s_{-i}(\theta_{-i})), \theta_i)|\theta_i\right] \ge E_{\theta_{-i}}\left[u_i(g(\hat s_i, s_{-i}(\theta_{-i})), \theta_i)|\theta_i\right] \qquad \text{for all } \hat s_i\in S_i.
\tag{23.C.1}
$$

> **[Note 15]**　The expectation in (23.C.1) is taken over realizations of $\theta_{-i}\in\Theta_{-i}$.

Condition (23.C.1) holding for all $s_{-i}(\cdot)$ and $\theta_i$ is equivalent to the condition that, for all $\theta_i\in\Theta_i$,

$$
u_i(g(s_i(\theta_i), s_{-i}), \theta_i) \ge u_i(g(\hat s_i, s_{-i}), \theta_i)
\tag{23.C.2}
$$

for all $\hat s_i\in S_i$ and all $s_{-i}\in S_{-i}$.[16] This leads to Definition 23.C.1.

> **[Note 16]**　Condition (23.C.2) follows from (23.C.1) simply by setting $s_{-i}(\theta_{-i})=s_{-i}$ for all $\theta_{-i}\in\Theta_{-i}$. To see that (23.C.2) implies (23.C.1), consider the case where $S_{-i}$ is a finite set. Then, for any $s_i$,
>
> $$
> E_{\theta_{-i}}\left[u_i(g(s_i, s_{-i}(\theta_{-i})), \theta_i)|\theta_i\right] = \sum_{s_{-i}\in S_{-i}} \mathrm{Prob}(s_{-i}(\theta_{-i})=s_{-i})\,u_i(g(s_i, s_{-i}), \theta_i).
> $$
>
> Thus, (23.C.2) implies (23.C.1).

**Definition 23.C.1:** The strategy profile $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ is a *dominant strategy equilibrium* of mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ if, for all $i$ and all $\theta_i\in\Theta_i$,

$$
u_i(g(s_i^*(\theta_i), s_{-i}), \theta_i) \ge u_i(g(s'_i, s_{-i}), \theta_i)
$$

for all $s'_i\in S_i$ and all $s_{-i}\in S_{-i}$.

We now specialize Definition 23.B.4 to the notion of dominant strategy equilibrium.

**Definition 23.C.2:** The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *implements the social choice function* $f(\cdot)$ *in dominant strategies* if there exists a dominant strategy equilibrium of $\Gamma$, $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$, such that $g(s^*(\theta))=f(\theta)$ for all $\theta\in\Theta$.

The concept of dominant strategy implementation is of special interest because if we can find a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ that implements $f(\cdot)$ in dominant strategies, then this mechanism implements $f(\cdot)$ in a very strong and robust way. This is true in several senses. First, we can feel fairly confident that a rational agent who has a (weakly) dominant strategy will indeed play it.[17] Unlike the equilibrium strategies in Nash-related equilibrium concepts, a player need not correctly forecast his opponents' play to justify his play of a dominant strategy. Second, although we have assumed that the agents know the probability density $\phi(\cdot)$ over realizations of the types $(\theta_1,\ldots,\theta_I)$, and hence can deduce the correct conditional probability distribution over realizations of $\theta_{-i}$, if $\Gamma$ implements $f(\cdot)$ in dominant strategies this implementation will be robust even if agents have incorrect, and perhaps even contradictory, beliefs about this distribution. In particular, agent $i$'s beliefs regarding the distribution of $\theta_{-i}$ do not affect the dominance of his strategy $s_i^*(\cdot)$.[18] Third, it follows that if $\Gamma$ implements $f(\cdot)$ in dominant strategies then it does so regardless of the probability density $\phi(\cdot)$. Thus, the same mechanism can be used to implement $f(\cdot)$ for any $\phi(\cdot)$. One advantage of this is that if the mechanism designer is an outsider (say, the “government”), he need not know $\phi(\cdot)$ to successfully implement $f(\cdot)$.

> **[Note 17]**　We leave aside the question of what might happen if an agent has *several* weakly dominant strategies. This is the issue of multiple equilibria that we discuss in Appendix A. Even so, we at least mention one conclusion from that discussion: The problem of multiple equilibria is relatively small when we are dealing with dominant strategy equilibrium.

> **[Note 18]**　In fact, the implementation of $f(\cdot)$ using $\Gamma$ is also robust to substantial relaxations of the hypothesis that agents maximize expected utility.

As we noted in Section 23.B, to identify whether a particular social choice function $f(\cdot)$ is implementable, we need, in principle, to consider all possible mechanisms. Fortunately, it turns out that for dominant strategy implementation it suffices to ask whether a particular $f(\cdot)$ is truthfully implementable in the sense introduced in Definition 23.C.3.

**Definition 23.C.3:** The social choice function $f(\cdot)$ is *truthfully implementable in dominant strategies* (or *dominant strategy incentive compatible*, or *strategy-proof*, or *straightforward*) if $s_i^*(\theta_i)=\theta_i$ for all $\theta_i\in\Theta_i$ and $i=1,\ldots,I$ is a dominant strategy equilibrium of the direct revelation mechanism $\Gamma=(\Theta_1,\ldots,\Theta_I,f(\cdot))$. That is, if for all $i$ and all $\theta_i\in\Theta_i$,

$$
u_i(f(\theta_i, \theta_{-i}), \theta_i) \ge u_i(f(\hat\theta_i, \theta_{-i}), \theta_i)
\tag{23.C.3}
$$

for all $\hat\theta_i\in\Theta_i$ and all $\theta_{-i}\in\Theta_{-i}$.

The ability to restrict our inquiry, without loss of generality, to the question of whether $f(\cdot)$ is truthfully implementable is a consequence of what is known as the *revelation principle for dominant strategies*.

**Proposition 23.C.1:** (*The Revelation Principle for Dominant Strategies*) Suppose that there exists a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ that implements the social choice function $f(\cdot)$ in dominant strategies. Then $f(\cdot)$ is truthfully implementable in dominant strategies.

**Proof:** If $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ implements $f(\cdot)$ in dominant strategies, then there exists a profile of strategies $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ such that $g(s^*(\theta))=f(\theta)$ for all $\theta$ and, for all $i$ and all $\theta_i\in\Theta_i$,

$$
u_i(g(s_i^*(\theta_i), s_{-i}), \theta_i) \ge u_i(g(\hat s_i, s_{-i}), \theta_i)
\tag{23.C.4}
$$

for all $\hat s_i\in S_i$ and all $s_{-i}\in S_{-i}$. Condition (23.C.4) implies, in particular, that for all $i$ and all $\theta_i\in\Theta_i$,

$$
u_i(g(s_i^*(\theta_i), s_{-i}^*(\theta_{-i})), \theta_i) \ge u_i(g(s_i^*(\hat\theta_i), s_{-i}^*(\theta_{-i})), \theta_i)
\tag{23.C.5}
$$

for all $\hat\theta_i\in\Theta_i$ and all $\theta_{-i}\in\Theta_{-i}$. Since $g(s^*(\theta))=f(\theta)$ for all $\theta$, (23.C.5) means that, for all $i$ and all $\theta_i\in\Theta_i$,

$$
u_i(f(\theta_i, \theta_{-i}), \theta_i) \ge u_i(f(\hat\theta_i, \theta_{-i}), \theta_i)
$$

for all $\hat\theta_i\in\Theta_i$ and all $\theta_{-i}\in\Theta_{-i}$. But, this is precisely condition (23.C.3), the condition for $f(\cdot)$ to be truthfully implementable in dominant strategies. $\blacksquare$

The intuitive idea behind the revelation principle for dominant strategies can be put as follows: Suppose that the indirect mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ implements $f(\cdot)$ in dominant strategies, and that in this indirect mechanism each agent $i$ finds playing $s_i^*(\theta_i)$ when his type is $\theta_i$ better than playing any other $s_i\in S_i$ for any choices $s_{-i}\in S_{-i}$ by agents $j\ne i$. Now consider altering this mechanism simply by introducing a mediator who says to each agent $i$: “You tell me your type, and when you say your type is $\theta_i$, I will play $s_i^*(\theta_i)$ for you.” Clearly, if $s_i^*(\theta_i)$ is agent $i$'s optimal choice for each $\theta_i\in\Theta_i$ in the initial mechanism $\Gamma$ for any strategies chosen by the other agents, then agent $i$ will find telling the truth to be a dominant strategy in this new scheme. But this means that we have found a way to truthfully implement $f(\cdot)$.

The implication of the revelation principle is that to identify the set of social choice functions that are implementable in dominant strategies, we need only identify those that are truthfully implementable. In principle, for any $f(\cdot)$, this is just a matter of checking the inequalities (23.C.3).

The inequalities (23.C.3), which are necessary and sufficient for a social choice function $f(\cdot)$ to be truthfully implementable in dominant strategies, can be usefully thought of in terms of a certain *weak preference reversal property*. In particular, consider any agent $i$ and any pair of possible types for $i$, $\theta'_i$ and $\theta''_i$. If truth telling is a dominant strategy for agent $i$, then for any $\theta_{-i}\in\Theta_{-i}$ we must have

$$
u_i(f(\theta'_i, \theta_{-i}), \theta'_i) \ge u_i(f(\theta''_i, \theta_{-i}), \theta'_i)
$$

and

$$
u_i(f(\theta''_i, \theta_{-i}), \theta''_i) \ge u_i(f(\theta'_i, \theta_{-i}), \theta''_i).
$$

That is, agent $i$'s preference ranking of $f(\theta'_i,\theta_{-i})$ and $f(\theta''_i,\theta_{-i})$ must *weakly reverse* when his type changes from $\theta'_i$ to $\theta''_i$, with him weakly preferring alternative $f(\theta'_i,\theta_{-i})$ to $f(\theta''_i,\theta_{-i})$ when his type is $\theta'_i$, but weakly preferring alternative $f(\theta''_i,\theta_{-i})$ to $f(\theta'_i,\theta_{-i})$ when his type is $\theta''_i$. In the reverse direction, if this weak preference reversal property holds for *all* $\theta_{-i}\in\Theta_{-i}$ and *all* pairs $\theta'_i,\theta''_i\in\Theta_i$, then truth telling is indeed a dominant strategy for agent $i$ (check this in Exercise 23.C.1).

This weak preference reversal property can be succinctly stated using agent $i$'s *lower contour sets*. Define the lower contour set of alternative $x$ when agent $i$ has type $\theta_i$ by (see Section 3.B):

$$
L_i(x, \theta_i) = \{z\in X: u_i(x, \theta_i) \ge u_i(z, \theta_i)\}.
$$

Using this lower contour set we get the characterization of the set of social choice functions that can be truthfully implemented in dominant strategies that is given in Proposition 23.C.2.

**Proposition 23.C.2:** The social choice function $f(\cdot)$ is truthfully implementable in dominant strategies if and only if for all $i$, all $\theta_{-i}\in\Theta_{-i}$, and all pairs of types for agent $i$, $\theta'_i$ and $\theta''_i\in\Theta_i$, we have

$$
f(\theta''_i, \theta_{-i}) \in L_i(f(\theta'_i, \theta_{-i}), \theta'_i) \quad \text{and} \quad f(\theta'_i, \theta_{-i}) \in L_i(f(\theta''_i, \theta_{-i}), \theta''_i).
\tag{23.C.6}
$$

The idea behind this preference reversal characterization of the social choice functions that can be truthfully implemented in dominant strategies is illustrated in Figures 23.C.1 and 23.C.2. In Figure 23.C.1, we represent the social choice function $f(\cdot)$ for each possible configuration of types $(\theta_1,\theta_2)$ in a situation in which there are two agents ($I=2$), two possible values of $\theta_1$, and three possible values of $\theta_2$. Consider agent 1's incentives to tell the truth. If truth telling is a weakly dominant strategy for agent 1, then when his type changes from $\theta'_1$ to $\theta''_1$, he must experience a weak preference reversal between outcomes $f(\theta'_1,\theta_2)$ and $f(\theta''_1,\theta_2)$ for each possible value of $\theta_2$. A similar point applies for agent 2.

![Figure 23.C.1](../images/chapter23/fig23C1-revelation-matrix.png)
*Figure 23.C.1 For agent 1 to find truth telling to be his dominant strategy, he must experience a weak preference reversal between outcomes $f(\theta'_1, \theta_2)$ and $f(\theta''_1, \theta_2)$ when his type changes from $\theta'_1$ to $\theta''_1$, for each possible value of $\theta_2$.*

<!--
\caption{Outcomes $f(\theta_1,\theta_2)$ of the social choice function for each type profile (Figure 23.C.1)}
\label{tab:23C1-revelation-matrix}
\begin{tabular}{cc|c|c|c|}
\multicolumn{2}{c}{} & \multicolumn{3}{c}{$\theta_2$} \\
\multicolumn{2}{c}{} & \multicolumn{1}{c}{$\theta'_2$} & \multicolumn{1}{c}{$\theta''_2$} & \multicolumn{1}{c}{$\theta'''_2$} \\ \cline{3-5}
\multirow{2}{*}{$\theta_1$} & $\theta'_1$ & $f(\theta'_1,\theta'_2)$ & $f(\theta'_1,\theta''_2)$ & $f(\theta'_1,\theta'''_2)$ \\ \cline{3-5}
 & $\theta''_1$ & $f(\theta''_1,\theta'_2)$ & $f(\theta''_1,\theta''_2)$ & $f(\theta''_1,\theta'''_2)$ \\ \cline{3-5}
\end{tabular}
-->

![Figure 23.C.2](../images/chapter23/fig23C2-single-crossing.png)
*Figure 23.C.2 The weak preference reversal property of Proposition 23.C.2 when preferences satisfy the single-crossing property.*

Figure 23.C.2 depicts a change in some agent $i$'s type from $\theta'_i$ to $\theta''_i$ in an exchange setting in which agent $i$'s preferences satisfy the *single-crossing property* that we discussed in Sections 13.C and 14.C. In the figure, we denote agent $i$'s allocation in outcome $f(\theta_1,\theta_2)$ by $f_i(\theta_1,\theta_2)$. According to Proposition 23.C.2, $f_i(\theta''_i,\theta_{-i})$ must lie in the shaded region of the figure if truth telling is to be a dominant strategy for agent $i$. Thus, the characterization in Proposition 23.C.2 can be seen as a multiperson extension of the truth-telling constraints that we encountered in Section 14.C (here they must hold for every possible $\theta_{-i}\in\Theta_{-i}$).

In the remainder of this section we explore in more detail the characteristics of social choice functions that can be truthfully implemented in dominant strategies.

*The Gibbard-Satterthwaite Theorem*

The Gibbard-Satterwaite theorem was discovered independently in the early 1970s by the two named authors [Gibbard (1973), Satterthwaite (1975)]. It is an impossibility result similar in spirit to Arrow's theorem (Proposition 21.C.1), and has shaped the course of research on incentives and implementation to a great extent. It shows that for a very general class of problems there is no hope of implementing satisfactory social choice functions in dominant strategies.

In what follows, we let $\mathscr{P}$ denote the set of all rational preference relations $\succcurlyeq$ on $X$ having the property that no two alternatives are indifferent, and we recall that $\mathscr{R}_i=\{\succcurlyeq_i: \succcurlyeq_i=\succcurlyeq_i(\theta_i) \text{ for some } \theta_i\in\Theta_i\}$ is agent $i$'s set of possible ordinal preference relations over $X$. We denote by $f(\Theta)$ the image of $f(\cdot)$; that is, $f(\Theta)=\{x\in X: f(\theta)=x \text{ for some } \theta\in\Theta\}$. In Definitions 23.C.4 and 23.C.5 we also recall two properties of social choice functions introduced and discussed in Section 21.E.

**Definition 23.C.4:** The social choice function $f(\cdot)$ is *dictatorial* if there is an agent $i$ such that, for all $\theta=(\theta_1,\ldots,\theta_I)\in\Theta$,

$$
f(\theta) \in \{x\in X: u_i(x,\theta_i) \ge u_i(y,\theta_i) \text{ for all } y\in X\}.
$$

In words: A social choice function is dictatorial if there is an agent $i$ such that $f(\cdot)$ always chooses one of $i$'s top-ranked alternatives.

**Definition 23.C.5:** The social choice function $f(\cdot)$ is *monotonic* if, for any $\theta$, if $\theta'$ is such that $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta'_i)$ for all $i$ [i.e., if $L_i(f(\theta),\theta_i)$ is weakly included in $L_i(f(\theta),\theta'_i)$ for all $i$], then $f(\theta')=f(\theta)$.

Monotonicity requires the following: Suppose that $f(\theta)=x$, and that the $I$ agents' types change to a $\theta'=(\theta'_1,\ldots,\theta'_I)$ with the property that no agent finds that some alternative that was weakly worse for him than $x$ when his type was $\theta_i$ becomes strictly preferred to $x$ when his type is $\theta'_i$. Then $x$ must still be the social choice. The monotonicity property is illustrated in Figure 23.C.3 for an exchange setting. In the figure, $f_i(\theta_i,\theta_{-i})$ represents agent $i$'s allocation in outcome $f(\theta_i,\theta_{-i})$. The figure depicts a change in agent $i$'s type from $\theta_i$ to a $\theta'_i$ having the property that $L_i(f(\theta_i,\theta_{-i}),\theta_i)\subset L_i(f(\theta_i,\theta_{-i}),\theta'_i)$. If $f(\cdot)$ is monotonic, then $f(\theta'_i,\theta_{-i})=f(\theta_i,\theta_{-i})$.

![Figure 23.C.3](../images/chapter23/fig23C3-monotonicity.png)
*Figure 23.C.3 If $f(\cdot)$ is monotonic, then $f(\theta'_i, \theta_{-i}) = f(\theta_i, \theta_{-i})$.*

With these definitions we now state and prove the Gibbard-Satterthwaite theorem.

**Proposition 23.C.3:** (*The Gibbard-Satterthwaite Theorem*) Suppose that $X$ is finite and contains at least three elements, that $\mathscr{R}_i=\mathscr{P}$ for all $i$, and that $f(\Theta)=X$.[19] Then the social choice function $f(\cdot)$ is truthfully implementable in dominant strategies if and only if it is dictatorial.

> **[Note 19]**　Strictly speaking, finiteness of the set $X$ is not required for the result. But in the absence of finiteness, our assumption that agents are expected utility maximizers may not be compatible with the condition that $\mathscr{R}_i=\mathscr{P}$ (e.g., if $X=\mathbb{R}^L_+$, the lexicographic preference relation studied in Example 3.C.1 is a strict preference relation that is not representable by a utility function). For a proof that Proposition 23.C.3 continues to be true if we let $X$ be an arbitrary set and $\mathscr{R}_i$ be the set of all *continuous* preferences on $X$, see Barberà and Peleg (1990).

**Proof:** It is immediate that a dictatorial $f(\cdot)$ is truthfully implementable (check for yourself that every agent will tell the truth). We now show that if $f(\cdot)$ is truthfully implementable in dominant strategies then it must be dictatorial. The argument consists of three steps.

*Step 1: If $\mathscr{R}_i=\mathscr{P}$ for all $i$, and $f(\cdot)$ is truthfully implementable in dominant strategies, then $f(\cdot)$ is monotonic.*

Consider two profiles of types $\theta$ and $\theta'$ such that $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta'_i)$ for all $i$. We want to show that $f(\theta')=f(\theta)$. Let us begin by determining $f(\theta'_1,\theta_2,\ldots,\theta_I)$. By Proposition 23.C.2 we know that we must have $f(\theta'_1,\theta_2,\ldots,\theta_I)\in L_1(f(\theta),\theta_1)$. Hence, $f(\theta'_1,\theta_2,\ldots,\theta_I)\in L_1(f(\theta),\theta'_1)$. But Proposition 23.C.2 also implies that $f(\theta)\in L_1(f(\theta'_1,\theta_2,\ldots,\theta_I),\theta'_1)$. Since, by hypothesis, no two alternatives can be indifferent in preference relation $\succcurlyeq_1(\theta'_1)$, this must imply that $f(\theta'_1,\theta_2,\ldots,\theta_I)=f(\theta)$. The same line of argument can be used to show next that $f(\theta'_1,\theta'_2,\theta_3,\ldots,\theta_I)=f(\theta)$. Indeed, proceeding iteratively, we establish that $f(\theta')=f(\theta)$. Thus, $f(\cdot)$ is monotonic.

*Step 2: If $\mathscr{R}_i=\mathscr{P}$ for all $i$, $f(\cdot)$ is monotonic, and $f(\Theta)=X$, then $f(\cdot)$ is ex post efficient.*

To verify this, suppose not. Then there is a $\theta\in\Theta$ and a $y\in X$ such that $u_i(y,\theta_i)>u_i(f(\theta),\theta_i)$ for all $i$ (recall that no two alternatives can be indifferent). Because $f(\Theta)=X$, there exists a $\theta'\in\Theta$ such that $f(\theta')=y$. Now choose a vector of types $\theta''\in\Theta$ such that, for all $i$, $u_i(y,\theta''_i)>u_i(f(\theta),\theta''_i)>u_i(z,\theta''_i)$ for all $z\ne f(\theta),y$. (Remember that all preferences in $\mathscr{P}$ are possible.) Since $L_i(y,\theta'_i)\subset L_i(y,\theta''_i)$ for all $i$, monotonicity implies that $f(\theta'')=y$. But, since $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta''_i)$ for all $i$, monotonicity also implies that $f(\theta'')=f(\theta)$: a contradiction because $y\ne f(\theta)$. Hence, $f(\cdot)$ must be ex post efficient.

*Step 3: A social choice function $f(\cdot)$ that is monotonic and ex post efficient is necessarily dictatorial.*

Step 3 follows directly from Proposition 21.E.1.

Together, steps 1 to 3 establish the result. $\blacksquare$

It should be noted that the conclusion of Proposition 23.C.3 does *not* follow if $X$ contains two elements. For example, in this case, a majority voting social choice function (see Section 21.E) is both nondictatorial and truthfully implementable in dominant strategies (Exercise 23.C.2).

Note also that when $\mathscr{R}_i=\mathscr{P}$ for all $i$, any ex post efficient social choice function *must* have $f(\Theta)=X$ (verify this in Exercise 23.C.3). Thus, the Gibbard-Satterthwaite theorem tells us that when $\mathscr{R}_i=\mathscr{P}$ for all $i$, and $X$ contains more than two elements, the only ex post efficient social choice functions that are truthfully implementable in dominant strategies are dictatorial social choice functions.

Given this negative conclusion, if we are to have any hope of implementing desirable social choice functions, we must either weaken the demands of our implementation concept by accepting implementation by means of less robust equilibrium notions (such as Bayesian Nash equilibria) or we must focus on more restricted environments. In the remainder of this section, we follow the latter course, studying the possibilities for implementing desirable social choice functions in dominant strategies when preferences take a quasilinear form. Section 23.D explores the former possibility: It studies implementation in Bayesian Nash equilibria.

Proposition 23.C.3 is readily extended in two ways. First, the result's conclusion still follows whenever $\mathscr{R}_i$ contains $\mathscr{P}$ (the set of all rational preference relations having the property that no two alternatives are indifferent), and so it extends to environments in which individual indifference is possible. This is stated formally in Corollary 23.C.1.

**Corollary 23.C.1:** Suppose that $X$ is finite and contains at least three elements, that $\mathscr{P}\subset\mathscr{R}_i$ for all $i$, and that $f(\Theta)=X$. Then the social choice function $f(\cdot)$ is truthfully implementable in dominant strategies if and only if it is dictatorial.

**Proof:** It is again immediate that a dictatorial social choice function is truthfully implementable. We now show that under the stated hypotheses $f(\cdot)$ must be dictatorial if it is truthfully implementable.

An implication of Proposition 23.C.3 is that there must be an agent $h$ such that $f(\theta)\in\{x\in X: u_h(x,\theta_h)\ge u_h(y,\theta_h) \text{ for all } y\in X\}$ whenever $\succcurlyeq_i(\theta_i)\in\mathscr{P}$ for all $i$ (see Exercise 23.C.4). Without loss of generality, let this be agent $I$. Suppose now that the result is not true. Then there is a profile of types $\theta'\in\Theta$ such that $f(\theta')\notin\{x\in X: u_I(x,\theta'_I)\ge u_I(y,\theta'_I) \text{ for all } y\in X\}$. Let $z\in\{x\in X: u_I(x,\theta'_I)\ge u_I(y,\theta'_I) \text{ for all } y\in X\}$. Now consider a profile of types $\theta''\in\Theta$ such that (i) $\succcurlyeq_i(\theta''_i)\in\mathscr{P}$ for all $i=1,\ldots,I$; (ii) for all agents $i\ne I$, $u_i(f(\theta'),\theta''_i)>u_i(z,\theta''_i)>u_i(x,\theta''_i)$ for all $x\notin\{f(\theta'),z\}$; and (iii) $u_I(z,\theta''_I)>u_I(f(\theta'),\theta''_I)>u_I(x,\theta''_I)$ for all $x\notin\{f(\theta'),z\}$. Consider the profile of types $(\theta''_1,\theta'_2,\ldots,\theta'_I)$. By Proposition 23.C.2, we must have $f(\theta')\in L_1(f(\theta''_1,\theta'_2,\ldots,\theta'_I),\theta''_1)$, and so it must be that $f(\theta''_1,\theta'_2,\ldots,\theta'_I)=f(\theta')$. The same argument can be applied iteratively for all $i\ne I$ to show that $f(\theta''_1,\ldots,\theta''_{I-1},\theta'_I)=f(\theta')$. Next, note that (by Proposition 23.C.2) we must have $f(\theta''_1,\ldots,\theta''_{I-1},\theta'_I)\in L_I(f(\theta''),\theta''_I)$. Hence, $f(\theta'')\in\{z,f(\theta')\}$. But (by Proposition 23.C.2) we must also have $f(\theta'')\in L_I(f(\theta''_1,\ldots,\theta''_{I-1},\theta'_I),\theta'_I)$, and since $u_I(z,\theta'_I)>u_I(f(\theta'),\theta'_I)$ this means we cannot have $f(\theta'')=z$. Hence, $f(\theta'')=f(\theta')$. But, since $u_I(z,\theta''_I)>u_I(f(\theta'),\theta''_I)$, this contradicts agent $I$ being a dictator whenever $\succcurlyeq_i(\theta_i)\in\mathscr{P}$ for all $i$. $\blacksquare$

As our second extension, we can derive a related dictatorship result for social choice functions whose image $f(\Theta)$ is smaller than $X$. We first offer Definition 23.C.6.

**Definition 23.C.6:** The social choice function $f(\cdot)$ is *dictatorial on set* $\hat X\subset X$ if there exists an agent $i$ such that, for all $\theta=(\theta_1,\ldots,\theta_I)\in\Theta$, $f(\theta)\in\{x\in\hat X: u_i(x,\theta_i)\ge u_i(y,\theta_i) \text{ for all } y\in\hat X\}$.

This weaker notion of dictatorship requires only that $f(\cdot)$ select one of the dictator's most preferred alternatives in $\hat X$, rather than in $X$.

**Corollary 23.C.2:** Suppose that $X$ is finite, that the number of elements in $f(\Theta)$ is at least three, and that $\mathscr{P}\subset\mathscr{R}_i$ for all $i=1,\ldots,I$. Then $f(\cdot)$ is truthfully implementable in dominant strategies if and only if it is dictatorial on the set $f(\Theta)$.

**Proof:** It is immediate that $f(\cdot)$ is truthfully implementable if it is dictatorial on the set $f(\Theta)$, and so we now show that under the stated hypotheses $f(\cdot)$ must be dictatorial on set $f(\Theta)$. If $f:\Theta\to X$ is truthfully implementable in dominant strategies when the set of alternatives is $X$, then the social choice function $\hat f:\Theta\to f(\Theta)$ which has $\hat f(\theta)=f(\theta)$ for all $\theta\in\Theta$ is truthfully implementable in dominant strategies when the set of alternatives is $f(\Theta)$. By Corollary 23.C.1, $\hat f(\cdot)$ must be dictatorial. Hence, $f(\cdot)$ is dictatorial on the set $f(\Theta)$. $\blacksquare$

The implication flowing from Corollary 23.C.2 is therefore this: When $\mathscr{R}_i\subset\mathscr{P}$ for all $i$, the set of social choice functions which have an image that contains at least three elements and which are truthfully implementable in dominant strategies is exactly the set of social choice functions that can be implemented (indirectly) by restricting the set of possible choices to some subset $\hat X\subset X$ and assigning a single agent $i$ to choose from within this set.

*Quasilinear Environments: Groves–Clarke Mechanisms*

In this subsection we focus on the special, but much studied, class of environments in which agents have quasilinear preferences. In particular, an alternative is now a vector $x=(k,t_1,\ldots,t_I)$, where $k$ is an element of a finite set $K$, to be called the “project choice,” and $t_i\in\mathbb{R}$ is a transfer of a numeraire commodity (“money”) to agent $i$. Agent $i$'s utility function takes the quasilinear form

$$
u_i(x, \theta_i) = v_i(k, \theta_i) + (\bar m_i + t_i),
$$

where $\bar m_i$ is agent $i$'s endowment of the numeraire. We assume that we are dealing with a closed system in which the $I$ agents have no outside source of financing. The set of alternatives is therefore[20]

$$
X = \left\{(k,t_1,\ldots,t_I): k\in K,\ t_i\in\mathbb{R} \text{ for all } i, \text{ and } \sum_i t_i \le 0\right\}.
$$

> **[Note 20]**　Observe that $X$ is not a compact set. This explains what might appear as a small paradox: In this setting, there are no dictatorial social choice functions because any agent $i$, when allowed to pick his best alternative in $X$, faces no bound on how much money he can extract from the other agents.

Note that this environment encompasses the cases studied in Examples 23.B.3 and 23.B.4:

**Example 23.C.1:** *A Public Project.* We can fit a generalized version of the public project setting of Example 23.B.3 into the framework outlined above. To do so, let $K$ contain the possible levels of a public project (e.g., if $K=\{0,1\}$, then either the project is “not done” or “done”) and denote by $c(k)$ the cost of project level $k\in K$. Suppose that $\tilde v_i(k,\theta_i)$ is agent $i$'s *gross* benefit from project level $k$ and that, in the absence of any other transfers, projects will be financed through equal contribution [i.e., each agent $i$ will pay the amount $c(k)/I$].[21] Then, we can write agent $i$'s *net* benefit from project level $k$ when his type is $\theta_i$ as $v_i(k,\theta_i)=\tilde v_i(k,\theta_i)-(c(k)/I)$. The $t_i$'s are now transfers over and above the payments $c(k)/I$. $\blacksquare$

> **[Note 21]**　Nothing we do depends on this choice for the “base” method of contribution.

**Example 23.C.2:** *Allocation of a Single Unit of an Indivisible Private Good.* Consider the environment described in Example 23.B.4 in which an indivisible unit of a private good is to be allocated to one of $I$ agents. Here the “project choice” $k=(y_1,\ldots,y_I)$ represents the allocation of the private good and $K=\{(y_1,\ldots,y_I): y_i\in\{0,1\} \text{ for all } i \text{ and } \sum_i y_i=1\}$. Agent $i$'s valuation function takes the form $v_i(k,\theta_i)=\theta_i y_i$. $\blacksquare$

A social choice function in this quasilinear environment takes the form $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ where, for all $\theta\in\Theta$, $k(\theta)\in K$ and $\sum_i t_i(\theta)\le 0$. Note that if the social choice function $f(\cdot)$ is ex post efficient then, for all $\theta\in\Theta$, $k(\theta)$ must satisfy

$$
\sum_{i=1}^I v_i(k(\theta), \theta_i) \ge \sum_{i=1}^I v_i(k, \theta_i) \qquad \text{for all } k\in K.
\tag{23.C.7}
$$

We begin with a result that identifies a class of social choice functions that satisfy (23.C.7) and that are truthfully implementable in dominant strategies.

**Proposition 23.C.4:** Let $k^*(\cdot)$ be a function satisfying (23.C.7). The social choice function $f(\cdot)=(k^*(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is truthfully implementable in dominant strategies if, for all $i=1,\ldots,I$,

$$
t_i(\theta) = \left[\sum_{j\ne i} v_j(k^*(\theta), \theta_j)\right] + h_i(\theta_{-i}),
\tag{23.C.8}
$$

where $h_i(\cdot)$ is an arbitrary function of $\theta_{-i}$.

**Proof:** If truth is not a dominant strategy for some agent $i$, then there exist $\theta_i$, $\hat\theta_i$, and $\theta_{-i}$ such that

$$
v_i(k^*(\hat\theta_i, \theta_{-i}), \theta_i) + t_i(\hat\theta_i, \theta_{-i}) > v_i(k^*(\theta_i, \theta_{-i}), \theta_i) + t_i(\theta_i, \theta_{-i}).
$$

Substituting from (23.C.8) for $t_i(\hat\theta_i,\theta_{-i})$ and $t_i(\theta_i,\theta_{-i})$, this implies that

$$
\sum_{j=1}^I v_j(k^*(\hat\theta_i, \theta_{-i}), \theta_j) > \sum_{j=1}^I v_j(k^*(\theta), \theta_j),
$$

which contradicts $k^*(\cdot)$ satisfying (23.C.7). Thus, $f(\cdot)$ must be truthfully implementable in dominant strategies. $\blacksquare$

A direct revelation mechanism $\Gamma=(\Theta_1,\ldots,\Theta_I,f(\cdot))$ in which $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ satisfies (23.C.7) and (23.C.8) is known as a *Groves mechanism* or *Groves scheme* [after Groves (1973)].[22] In a Groves mechanism, given the announcements $\theta_{-i}$ of agents $j\ne i$, agent $i$'s transfer depends on his announced type only through his announcement's effect on the project choice $k^*(\theta)$. Moreover, the change in agent $i$'s transfer that results when his announcement changes the project decision $k$ is exactly equal to the effect of this change in $k$ on agents $j\ne i$. Put differently, the change in agent $i$'s transfer reflects exactly the *externality* that he is imposing on the other agents. As a result, agent $i$ is led to internalize this externality and make an announcement—namely, truth—that leads to a level of $k$ that maximizes the $I$ agents' joint payoff from the project, $\sum_i v_i(k,\theta_i)$.

> **[Note 22]**　We will sometimes be a little loose in our terminology and simply refer to a social choice function $f(\cdot)$ satisfying (23.C.7) and (23.C.8) as a Groves mechanism.

A special case of a Groves mechanism was discovered independently by Clarke (1971) and is known as the *Clarke, or pivotal, mechanism*. This mechanism corresponds to the case in which $h_i(\theta_{-i})=-\sum_{j\ne i} v_j(k^*_{-i}(\theta_{-i}),\theta_j)$ where, for all $\theta_{-i}\in\Theta_{-i}$, $k^*_{-i}(\theta_{-i})$ satisfies

$$
\sum_{j\ne i} v_j(k^*_{-i}(\theta_{-i}), \theta_j) \ge \sum_{j\ne i} v_j(k, \theta_j) \qquad \text{for all } k\in K.
$$

That is, $k^*_{-i}(\theta_{-i})$ is the project level that would be ex post efficient if there were only the $I-1$ agents $j\ne i$. Agent $i$'s transfer in the Clarke mechanism is then given by

$$
t_i(\theta) = \left[\sum_{j\ne i} v_j(k^*(\theta), \theta_j)\right] - \left[\sum_{j\ne i} v_j(k^*_{-i}(\theta_{-i}), \theta_j)\right].
$$

Note that agent $i$'s transfer is 0 if his announcement does not change the project decision relative to what would be ex post efficient for agents $j\ne i$ in isolation [i.e., if $k^*(\theta)=k^*_{-i}(\theta_{-i})$], and is negative if it does change the project decision [i.e., if $k^*(\theta)\ne k^*_{-i}(\theta_{-i})$], that is, if agent $i$ is “pivotal” to the efficient project choice. Thus, in the Clarke mechanism agent $i$ pays a tax equal to his effect on the other agents if he is pivotal to the project decision, and he pays nothing otherwise.[23]

> **[Note 23]**　Note that the social choice function of the Clarke mechanism satisfies the feasibility condition that $\sum_i t_i(\theta)\le 0$ for all $\theta$. Indeed, examining (23.C.8), we see that a sufficient (but *not* necessary) condition for a Groves scheme to satisfy the condition that $\sum_i t_i(\theta)\le 0$ for all $\theta$ is that
>
> $$
> h_i(\theta_{-i}) \le -\sum_{j\ne i} v_j(k^*_{-i}(\theta_{-i}), \theta_j) \qquad \text{for all } \theta_{-i}\in\Theta_{-i}.
> $$

It is interesting to note that in the case of allocation of a single indivisible unit of a private good, the Clarke mechanism is precisely the social choice function implemented by the second-price sealed-bid auction (see Example 23.B.6). In particular: (i) $k^*(\theta)$ is the allocation rule that gives the item to the agent with the highest valuation; (ii) agent $i$ is pivotal precisely when he is the buyer with the highest valuation; and (iii) when he is pivotal his “tax” is exactly equal to the second-highest valuation (in particular, in this case $\sum_{j\ne i} v_j(k^*(\theta),\theta_j)=0$, and $\sum_{j\ne i} v_j(k^*_{-i}(\theta_{-i}),\theta_j)$ is equal to the amount of the second-highest valuation).

We have seen so far that social choice functions satisfying (23.C.7) and (23.C.8) are truthfully implementable in dominant strategies. Are these the only social choice functions satisfying (23.C.7) that are truthfully implementable? The result given in Proposition 23.C.5 [due to Green and Laffont (1979)] provides one set of conditions under which the answer is “yes.”[24] In it, we let $\mathscr{V}$ denote the set of all possible functions $v:K\to\mathbb{R}$.

> **[Note 24]**　For another, see the small-type discussion at the end of this section and Exercise 23.C.10.

**Proposition 23.C.5:** Suppose that for each agent $i=1,\ldots,I$, $\{v_i(\cdot,\theta_i):\theta_i\in\Theta_i\}=\mathscr{V}$; that is, every possible valuation function from $K$ to $\mathbb{R}$ arises for some $\theta_i\in\Theta_i$. Then a social choice function $f(\cdot)=(k^*(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ in which $k^*(\cdot)$ satisfies (23.C.7) is truthfully implementable in dominant strategies only if $t_i(\cdot)$ satisfies (23.C.8) for all $i=1,\ldots,I$.

**Proof:** Note first that we can always write

$$
t_i(\theta_i, \theta_{-i}) = \sum_{j\ne i} v_j(k^*(\theta_i, \theta_{-i}), \theta_j) + h_i(\theta_i, \theta_{-i}).
\tag{23.C.9}
$$

What we want to show, then, is that the function $h_i(\cdot)$ must in fact be independent of $\theta_i$ if $f(\cdot)$ is truthfully implementable in dominant strategies. Suppose that it is not; that is, that $f(\cdot)$ is truthfully implementable in dominant strategies but that for some $\theta_i$, $\hat\theta_i$, and $\theta_{-i}$, we have $h_i(\theta_i,\theta_{-i})\ne h_i(\hat\theta_i,\theta_{-i})$. We now consider two distinct cases.

(i) $k^*(\theta_i,\theta_{-i})=k^*(\hat\theta_i,\theta_{-i})$: If $f(\cdot)$ is truthfully implementable in dominant strategies, then by (23.C.3) we have

$$
v_i(k^*(\theta_i, \theta_{-i}), \theta_i) + t_i(\theta_i, \theta_{-i}) \ge v_i(k^*(\hat\theta_i, \theta_{-i}), \theta_i) + t_i(\hat\theta_i, \theta_{-i})
$$

and

$$
v_i(k^*(\hat\theta_i, \theta_{-i}), \hat\theta_i) + t_i(\hat\theta_i, \theta_{-i}) \ge v_i(k^*(\theta_i, \theta_{-i}), \hat\theta_i) + t_i(\theta_i, \theta_{-i}).
$$

Since, $k^*(\theta_i,\theta_{-i})=k^*(\hat\theta_i,\theta_{-i})$, these two inequalities imply that $t_i(\theta_i,\theta_{-i})=t_i(\hat\theta_i,\theta_{-i})$, and so by (23.C.9) we have $h_i(\theta_i,\theta_{-i})=h_i(\hat\theta_i,\theta_{-i})$: a contradiction.

(ii) $k^*(\theta_i,\theta_{-i})\ne k^*(\hat\theta_i,\theta_{-i})$: Suppose, without loss of generality, that $h_i(\theta_i,\theta_{-i})>h_i(\hat\theta_i,\theta_{-i})$. Consider the type $\theta_i^\varepsilon\in\Theta_i$ such that

$$
v_i(k, \theta_i^\varepsilon) = \begin{cases} -\sum_{j\ne i} v_j(k^*(\theta_i,\theta_{-i}), \theta_j) & \text{if } k=k^*(\theta_i,\theta_{-i}) \\ -\sum_{j\ne i} v_j(k^*(\hat\theta_i,\theta_{-i}), \theta_j) + \varepsilon & \text{if } k=k^*(\hat\theta_i,\theta_{-i}) \\ -\infty & \text{otherwise}. \end{cases}
\tag{23.C.10}
$$

We will argue that for a sufficiently small $\varepsilon>0$, type $\theta_i^\varepsilon$ will strictly prefer to falsely report that he is type $\theta_i$ when the other agents' types are $\theta_{-i}$. To see this, note first that $k^*(\theta_i^\varepsilon,\theta_{-i})=k^*(\hat\theta_i,\theta_{-i})$ since setting $k=k^*(\hat\theta_i,\theta_{-i})$ maximizes $v_i(k,\theta_i^\varepsilon)+\sum_{j\ne i} v_j(k,\theta_j)$. Thus, truth telling being a dominant strategy requires that

$$
v_i(k^*(\hat\theta_i, \theta_{-i}), \theta_i^\varepsilon) + t_i(\theta_i^\varepsilon, \theta_{-i}) \ge v_i(k^*(\theta_i, \theta_{-i}), \theta_i) + t_i(\theta_i, \theta_{-i}),
$$

or, substituting, from (23.C.9) and (23.C.10),

$$
\varepsilon + h_i(\theta_i^\varepsilon, \theta_{-i}) \ge h_i(\theta_i, \theta_{-i}).
$$

But by the logic of part (i), $h_i(\theta_i^\varepsilon,\theta_{-i})=h_i(\hat\theta_i,\theta_{-i})$ because $k^*(\theta_i^\varepsilon,\theta_{-i})=k^*(\hat\theta_i,\theta_{-i})$. This gives

$$
\varepsilon + h_i(\hat\theta_i, \theta_{-i}) \ge h_i(\theta_i, \theta_{-i}).
\tag{23.C.11}
$$

By hypothesis we have $h_i(\theta_i,\theta_{-i})>h_i(\hat\theta_i,\theta_{-i})$, and so (23.C.11) must be violated for small enough $\varepsilon>0$. This completes the proof. $\blacksquare$

Thus, when all possible functions $v_i(\cdot)$ can arise for some $\theta_i\in\Theta_i$, the only social choice functions satisfying (23.C.7) that are truthfully implementable in dominant strategies are those in the Groves class.

*Groves mechanisms and budget balance*

Up to this point, we have studied whether we can implement in dominant strategies a social choice function that always results in an efficient choice of $k$ [one satisfying (23.C.7)]. But ex post efficiency also requires that none of the numeraire be wasted, that is, that we satisfy the *budget balance condition*:

$$
\sum_i t_i(\theta) = 0 \qquad \text{for all } \theta\in\Theta.
\tag{23.C.12}
$$

We now briefly explore when fully ex post efficient social choice functions [those satisfying *both* (23.C.7) *and* (23.C.12)] can be truthfully implemented in dominant strategies.

Unfortunately, in many cases it is impossible to truthfully implement fully ex post efficient social choice functions in dominant strategies. For example, the result [due to Green and Laffont (1979)] in Proposition 23.C.6, whose proof we omit, shows that if the set of possible types for each agent is sufficiently rich, then no social choice functions that are truthfully implementable in dominant strategies are ex post efficient.[25]

> **[Note 25]**　For another negative result, see the small-type discussion at the end of this section and Exercise 23.C.10.

**Proposition 23.C.6:** Suppose that for each agent $i=1,\ldots,I$, $\{v_i(\cdot,\theta_i):\theta_i\in\Theta_i\}=\mathscr{V}$; that is, every possible valuation function from $K$ to $\mathbb{R}$ arises for some $\theta_i\in\Theta_i$. Then there is no social choice function $f(\cdot)=(k^*(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ that is truthfully implementable in dominant strategies and is ex post efficient, that is, that satisfies (23.C.7) and (23.C.12).

Thus, under the hypotheses of Proposition 23.C.6, the presence of private information means that the $I$ agents must either accept some waste of the numeraire [i.e., have $\sum_i t_i(\theta)<0$ for some $\theta$, as in the Clarke mechanism] or give up on always having an efficient project selection [i.e., have a project selection $k(\theta)$ that does not satisfy (23.C.7) for some $\theta$].

One special case in which a more positive result does obtain arises when there is at least one agent whose preferences are known. For notational purposes, let this agent be denoted “agent 0”, and let there still be $I$ agents, denoted $i=1,\ldots,I$, whose preferences are private information (so that we are now letting there be $I+1$ agents in total). The simplest case of this phenomenon, of course, occurs when agent 0 has no preferences over the project choice $k$, that is, when his preferences are $u_0(x)=\bar m_0+t_0$. We saw one example of this kind in Example 23.B.4 when we considered auction settings (agent 0 is then the seller). Another example arises in the case of a public project when the project affects only a subset of the agents in the economy (so that agent 0 represents all of the other agents in the economy).

When there is such an agent, ex post efficiency of the social choice function still requires that (23.C.7) be satisfied; but now ex post efficiency is compatible with *any* transfer functions $t_1(\cdot),\ldots,t_I(\cdot)$ for the $I$ agents with private information, as long as we set $t_0(\theta)=-\sum_{i\ne 0} t_i(\theta)$ for all $\theta$. That is, in this $(I+1)$-agent setting, the Groves mechanisms identified in Proposition 23.C.4 (in which only agents $i=1,\ldots,I$ announce their types) are ex post efficient as long as we set the transfer of agent 0 to be $t_0(\theta)=-\sum_{i\ne 0} t_i(\theta)$ for all $\theta$. In essence, the presence of an “outside” agent 0 who has no private information allows us to break the budget balance condition for those agents who do have privately observed types.

We should offer, however, one immediate caveat to this seemingly positive result: Up to this point, we have not worried about whether agents will find it in their interest to participate in the mechanism. As we will see in Section 23.E, when participation is voluntary, it may be that no ex post efficient social choice function is implementable in dominant strategies even when such an outside agent exists.

*The differentiable case*

It is common in applications to encounter cases in which $K=\mathbb{R}$, the $v_i(\cdot,\theta_i)$ functions are assumed to be twice continuously differentiable with $\partial^2 v_i(k,\theta_i)/\partial k^2<0$ and $\partial^2 v_i(k,\theta_i)/\partial k\partial\theta_i\ne 0$ at all $(k,\theta_i)$, and each $\theta_i$ is drawn from an interval $[\underline\theta_i,\bar\theta_i]\subset\mathbb{R}$ with $\underline\theta_i\ne\bar\theta_i$. In this case a great deal can be said about the set of social choice functions that can be truthfully implemented in dominant strategies. Exercise 23.C.9 develops this point fully. Here we will simply show how, in this environment, we can easily derive a number of our previous results.

Note first that for any continuously differentiable social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$, if truth telling is a dominant strategy for agent $i$, then agent $i$'s first-order condition implies that, for all $\theta_{-i}$,

$$
\frac{\partial v_i(k(\theta_i,\theta_{-i}), \theta_i)}{\partial k}\frac{\partial k(\theta_i,\theta_{-i})}{\partial\theta_i} + \frac{\partial t_i(\theta_i,\theta_{-i})}{\partial\theta_i} = 0
\tag{23.C.13}
$$

at all $\theta_i\in(\underline\theta_i,\bar\theta_i)$. Integrating (23.C.13) with respect to the variable $\theta_i$, this implies that for all profiles of types $(\theta_i,\theta_{-i})$ we have

$$
t_i(\theta_i, \theta_{-i}) = t_i(\underline\theta_i, \theta_{-i}) - \int_{\underline\theta_i}^{\theta_i} \frac{\partial v_i(k(s,\theta_{-i}), s)}{\partial k}\frac{\partial k(s,\theta_{-i})}{\partial s}\,ds.
\tag{23.C.14}
$$

Consider now any social choice function $f(\cdot)=(k^*(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ that satisfies (23.C.7). Under our present assumptions $k^*(\cdot)$ must satisfy, for all $\theta$,

$$
\sum_{j=1}^I \frac{\partial v_j(k^*(\theta), \theta_j)}{\partial k} = 0.
\tag{23.C.15}
$$

Moreover, using the implicit function theorem and our assumptions on the $v_i(\cdot)$ functions, we see that $k^*(\cdot)$ is continuously differentiable and that it has nonzero partial derivatives, $\partial k^*(\theta)/\partial\theta_i\ne 0$ for all $i$.

We now substitute for $\partial v_i(k^*(s,\theta_{-i}),s)/\partial k$ in (23.C.14) using (23.C.15). Doing so, we derive that, for all profiles $(\theta_i,\theta_{-i})$,

$$
\begin{aligned}
t_i(\theta_i, \theta_{-i}) &= t_i(\underline\theta_i, \theta_{-i}) + \int_{\underline\theta_i}^{\theta_i}\left(\sum_{j\ne i}\frac{\partial v_j(k^*(s,\theta_{-i}), \theta_j)}{\partial k}\right)\frac{\partial k(s,\theta_{-i})}{\partial s}\,ds \\
&= t_i(\underline\theta_i, \theta_{-i}) + \int_{k^*(\underline\theta_i,\theta_{-i})}^{k^*(\theta_i,\theta_{-i})}\left(\sum_{j\ne i}\frac{\partial v_j(k, \theta_j)}{\partial k}\right)dk \\
&= t_i(\underline\theta_i, \theta_{-i}) + \sum_{j\ne i} v_j(k^*(\theta_i,\theta_{-i}), \theta_j) - \sum_{j\ne i} v_j(k^*(\underline\theta_i,\theta_{-i}), \theta_j).
\end{aligned}
$$

But this is true if and only if $t_i(\theta)$ satisfies (23.C.8). Thus, in this setting, Groves mechanisms are the only social choice functions satisfying (23.C.7) that are truthfully implementable in dominant strategies.[26]

> **[Note 26]**　This argument generalizes to any case in which $k^*(\cdot)$ is continuously differentiable.

Consider now the question of budget balance when there is no outside agent. We will show that satisfying (23.C.15) and budget balance is impossible in this differentiable setting when $I=2$ [for $I>2$ see Laffont and Maskin (1980) and Exercise 23.C.10]. By (23.C.13), for all $\theta=(\theta_1,\theta_2)$, we have

$$
\frac{\partial t_1(\theta)}{\partial\theta_1} = -\frac{\partial v_1(k^*(\theta), \theta_1)}{\partial k}\frac{\partial k^*(\theta)}{\partial\theta_1}
$$

and

$$
\frac{\partial t_2(\theta)}{\partial\theta_2} = -\frac{\partial v_2(k^*(\theta), \theta_2)}{\partial k}\frac{\partial k^*(\theta)}{\partial\theta_2}.
$$

Thus, for all $\theta=(\theta_1,\theta_2)$,

$$
-\frac{\partial^2 t_1(\theta)}{\partial\theta_1\partial\theta_2} = \frac{\partial^2 v_1(k^*(\theta), \theta_1)}{\partial k^2}\frac{\partial k^*(\theta)}{\partial\theta_2}\frac{\partial k^*(\theta)}{\partial\theta_1} + \frac{\partial v_1(k^*(\theta), \theta_1)}{\partial k}\frac{\partial^2 k^*(\theta)}{\partial\theta_1\partial\theta_2}
\tag{23.C.16}
$$

and

$$
-\frac{\partial^2 t_2(\theta)}{\partial\theta_1\partial\theta_2} = \frac{\partial^2 v_2(k^*(\theta), \theta_2)}{\partial k^2}\frac{\partial k^*(\theta)}{\partial\theta_1}\frac{\partial k^*(\theta)}{\partial\theta_2} + \frac{\partial v_2(k^*(\theta), \theta_2)}{\partial k}\frac{\partial^2 k^*(\theta)}{\partial\theta_1\partial\theta_2},
\tag{23.C.17}
$$

If we have budget balance, then $t_1(\theta)=-t_2(\theta)$ for all $\theta$, and so we must have $\partial^2 t_1(\theta)/\partial\theta_1\partial\theta_2=-\partial^2 t_2(\theta)/\partial\theta_1\partial\theta_2$. But this would imply, by adding (23.C.16) and (23.C.17), and using (23.C.15), that

$$
\left[\frac{\partial^2 v_1(k^*(\theta), \theta_1)}{\partial k^2} + \frac{\partial^2 v_2(k^*(\theta), \theta_2)}{\partial k^2}\right]\frac{\partial k^*(\theta)}{\partial\theta_1}\frac{\partial k^*(\theta)}{\partial\theta_2} = 0,
$$

which is impossible under our assumptions.

## 23.D　Bayesian Implementation

In this section, we study implementation in *Bayesian Nash equilibrium*.[27] Throughout we follow the notation introduced in Section 23.B: The vector of agents' types $\theta=(\theta_1,\ldots,\theta_I)$ is drawn from set $\Theta=\Theta_1\times\cdots\times\Theta_I$ according to probability density $\phi(\cdot)$, and agent $i$'s Bernoulli utility function over the alternatives in $X$ given his type $\theta_i$ is $u_i(x,\theta_i)$. We also adopt the notational convention of writing $\theta_{-i}=(\theta_1,\ldots,\theta_{i-1},\theta_{i+1},\ldots,\theta_I)$ and $\theta=(\theta_i,\theta_{-i})$. A mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ is a collection of $I$ sets $S_1,\ldots,S_I$, each $S_i$ containing agent $i$'s possible actions (or plans of action), and an outcome function $g:S\to X$, where $S=S_1\times\cdots\times S_I$. As discussed in Section 23.B, the mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ combined with possible types $(\Theta_1,\ldots,\Theta_I)$, density $\phi(\cdot)$, and Bernoulli utility functions $(u_1(\cdot),\ldots,u_I(\cdot))$ defines a Bayesian game of incomplete information (see Section 8.E). We will also often write $s_{-i}=(s_1,\ldots,s_{i-1},s_{i+1},\ldots,s_I)$, $s=(s_i,s_{-i})$, and $s(\cdot)=(s_i(\cdot),s_{-i}(\cdot))$ where $s_{-i}(\cdot)=(s_1(\cdot),\ldots,s_{i-1}(\cdot),s_{i+1}(\cdot),\ldots,s_I(\cdot))$.

We begin by defining the concept of a Bayesian Nash equilibrium (see also Section 8.E) and specializing Definition 23.B.4 to the notion of implementation in Bayesian Nash equilibrium.[28]

**Definition 23.D.1:** The strategy profile $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ is a *Bayesian Nash equilibrium* of mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ if, for all $i$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(g(s_i^*(\theta_i),s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(g(\hat s_i,s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right]
$$

for all $\hat s_i\in S_i$.

**Definition 23.D.2:** The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *implements the social choice function* $f(\cdot)$ *in Bayesian Nash equilibrium* if there is a Bayesian Nash equilibrium of $\Gamma$, $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$, such that $g(s^*(\theta))=f(\theta)$ for all $\theta\in\Theta$.

As with implementation in dominant strategies (see Section 23.C), we will see that a social choice function is Bayesian implementable if and only if it is truthfully implementable in the sense given in Definition 23.D.3.

**Definition 23.D.3:** The social choice function $f(\cdot)$ is *truthfully implementable in Bayesian Nash equilibrium* (or *Bayesian incentive compatible*) if $s_i^*(\theta_i)=\theta_i$ for all $\theta_i\in\Theta_i$, and $i=1,\ldots,I$ is a Bayesian Nash equilibrium of the direct revelation mechanism $\Gamma=(\Theta_1,\ldots,\Theta_I,f(\cdot))$. That is, if for all $i=1,\ldots,I$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(f(\theta_i,\theta_{-i}),\theta_i)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(f(\hat\theta_i,\theta_{-i}),\theta_i)|\theta_i\right] \tag{23.D.1}
$$

for all $\hat\theta_i\in\Theta_i$.

The ability to restrict our inquiry, without loss of generality, to the question of whether $f(\cdot)$ is truthfully implementable is a consequence of the *revelation principle for Bayesian Nash equilibrium*.

> **[Note 27]**　Good sources for further reading on the subject of this section are Myerson (1991) and Fudenberg and Tirole (1991).

> **[Note 28]**　As in Section 8.E, we restrict our attention to pure strategy equilibria.

**Proposition 23.D.1:** (*The Revelation Principle for Bayesian Nash Equilibrium*) Suppose that there exists a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ that implements the social choice function $f(\cdot)$ in Bayesian Nash equilibrium. Then $f(\cdot)$ is truthfully implementable in Bayesian Nash equilibrium.

**Proof:** If $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ implements $f(\cdot)$ in Bayesian Nash equilibrium, then there exists a profile of strategies $s^*(\cdot)=(s_1^*(\cdot),\ldots,s_I^*(\cdot))$ such that $g(s^*(\theta))=f(\theta)$ for all $\theta$, and for all $i$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(g(s_i^*(\theta_i),s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(g(\hat s_i,s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right] \tag{23.D.2}
$$

for all $\hat s_i\in S_i$. Condition (23.D.2) implies, in particular, that for all $i$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(g(s_i^*(\theta_i),s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(g(s_i^*(\hat\theta_i),s_{-i}^*(\theta_{-i})),\theta_i)|\theta_i\right] \tag{23.D.3}
$$

for all $\hat\theta_i\in\Theta_i$. Since $g(s^*(\theta))=f(\theta)$ for all $\theta$, (23.D.3) means that, for all $i$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(f(\theta_i,\theta_{-i}),\theta_i)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(f(\hat\theta_i,\theta_{-i}),\theta_i)|\theta_i\right] \tag{23.D.4}
$$

for all $\hat\theta_i\in\Theta_i$. But, this is precisely condition (23.D.1), the condition for $f(\cdot)$ to be truthfully implementable in Bayesian Nash equilibrium. ■

The basic idea behind the revelation principle for Bayesian Nash equilibrium parallels that given for the revelation principle for dominant strategy implementation (Proposition 23.C.1): If in mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ each agent finds that, when his type is $\theta_i$, choosing $s_i^*(\theta_i)$ is his best response to the other agents' strategies, then if we introduce a mediator who says “Tell me your type, $\theta_i$, and I will play $s_i^*(\theta_i)$ for you,” each agent will find truth telling to be an optimal strategy given that all other agents tell the truth. That is, truth telling will be a Bayesian Nash equilibrium of this direct revelation game.

The implication of the revelation principle is, once again, that to identify the set of implementable social choice functions (now in Bayesian Nash equilibrium) we need only identify those that are truthfully implementable.[29]

We can note immediately that the Bayesian implementation concept is a strictly weaker notion than the notion of dominant strategy implementation. Since every dominant strategy equilibrium is necessarily a Bayesian Nash equilibrium, any social choice function that is implementable in dominant strategies is a fortiori implementable in Bayesian Nash equilibrium. Intuitively put, when we compare the requirements for truthful implementation of a social choice function $f(\cdot)$ in dominant strategies and in Bayesian Nash equilibrium given in equations (23.C.3) and (23.D.1), respectively, we see that, with Bayesian implementation, truth telling need only give agent $i$ his highest payoff *averaging over all possible types $\theta_{-i}$ that might arise for the other agents*. In contrast, the dominant strategy concept requires that truth telling be agent $i$'s best strategy *for every possible $\theta_{-i}$*. Thus, we can reasonably hope to be able to successfully implement a wider range of social choice functions in Bayesian Nash equilibrium than in dominant strategies. The drawback, of course, is that we can be less confident about this implementation relative to implementation in dominant strategies because it depends on the agents (and any outside mechanism designer) knowing the density $\phi(\cdot)$ of agents' types, as well as on the plausibility of the Nash assumption that the agents' have mutually correct expectations about each others' strategy choices (see Section 8.D).

In what follows in the remainder of this section, we first provide an example that illustrates that we can indeed implement a wider range of social choice functions with Bayesian implementation. Specifically, we show that in the quasilinear environment studied in Section 23.C, whenever the agents' types are statistically independent of one another, we can *always* Bayesian implement at least one ex post efficient social choice function (i.e., one that both has an efficient project choice and satisfies budget balance). In Section 23.C we saw that it may not be possible to accomplish this with dominant strategy implementation (recall Proposition 23.C.6 and the small-type discussion at the end of that section). After showing this, we then examine the properties of Bayesian implementable social choice functions in greater detail, concentrating on the special case in which agents have quasilinear utility functions that are linear in their type. As an application of this analysis, we prove the *revenue equivalence theorem* for auctions.

> **[Note 29]**　Note that Proposition 23.D.1 is what we implicitly relied on in Section 14.C when, in studying the principal–agent problem with hidden information, we restricted our focus to direct revelation mechanisms that induced truth telling by the agent. Formally, Proposition 23.D.1 tells us that the equilibrium outcome arising from any contract between the principal and the agent can be replicated using a direct revelation mechanism that induces the agent to truthfully reveal his type.

*The Expected Externality Mechanism*

Let us return to the quasilinear setting studied in Section 23.C. In particular, an alternative is now a vector $x=(k,t_1,\ldots,t_I)$, where $k$ is an element of a finite set $K$, and $t_i\in\mathbb{R}$ is a transfer of a numeraire commodity (“money”) to agent $i$. Agent $i$'s utility function takes the quasilinear form

$$
u_i(x,\theta_i)=v_i(k,\theta_i)+(\bar m_i+t_i), \tag{23.D.5}
$$

where $\bar m_i$ is agent $i$'s endowment of the numeraire.[30] For simplicity, we shall henceforth normalize $\bar m_i=0$ for all $i$. We assume here that the $I$ agents have no outside source of financing, and so $X=\{(k,t_1,\ldots,t_I): k\in K, t_i\in\mathbb{R}\ \text{for all } i, \text{ and } \sum_i t_i\le 0\}$. A social choice function in this environment takes the form $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$. Note that if $f(\cdot)$ is ex post efficient then, for all $\theta\in\Theta$,

$$
\sum_i v_i(k(\theta),\theta_i)\ge \sum_i v_i(k,\theta_i) \qquad \text{for all } k\in K \tag{23.D.6}
$$

and

$$
\sum_i t_i(\theta)=0. \tag{23.D.7}
$$

In Proposition 23.C.6 we saw that conditions exist in which no social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ satisfying both (23.D.6) and (23.D.7) is truthfully implementable in dominant strategies. We will now show that it is *possible* to implement such a social choice function in Bayesian Nash equilibrium whenever the agents' types are statistically independent of one another [i.e., when the density $\phi(\cdot)$ has the form $\phi(\theta)=\phi_1(\theta_1)\times\cdots\times\phi_I(\theta_I)$].[31]

To verify this, let $k^*(\cdot)$ satisfy (23.D.6) and consider a social choice function $f(\cdot)=(k^*(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ in which, for all $i=1,\ldots,I$,

$$
t_i(\theta)=E_{\tilde\theta_{-i}}\left[\sum_{j\ne i} v_j(k^*(\theta_i,\tilde\theta_{-i}),\tilde\theta_j)\right]+h_i(\theta_{-i}), \tag{23.D.8}
$$

where, for now, we take $h_i(\cdot)$ to be an arbitrary function of $\theta_{-i}$. Note that the expectational term in (23.D.8) represents the *expected benefits* of agents $j\ne i$ when agent $i$ announces his type to be $\theta_i$ and agents $j\ne i$ tell the truth. (As such, it is a function of only agent $i$'s actual announcement $\theta_i$—it is *not* a function of the actual announcements $\theta_{-i}$ of agents $j\ne i$.) Thus, the change in agent $i$'s transfer when he changes his announced type is exactly equal to the *expected externality* of this change on agents $j\ne i$.

> **[Note 30]**　Unlike the analysis in Section 23.C (see Exercise 23.C.11), the developments that follow depend not only on preferences over certain outcomes having a quasilinear form but also on the fact that, with this Bernoulli utility function, each agent $i$ is risk neutral with respect to lotteries over his monetary transfer.

We check first that any social choice function $f(\cdot)$ with the form (23.D.8) is Bayesian incentive compatible. To see this, note that when agents $j\ne i$ announce their types truthfully, agent $i$ finds that truth telling is his optimal strategy because (using statistical independence of $\theta_i$ and $\theta_{-i}$)

$$
\begin{aligned}
E_{\theta_{-i}}[v_i(k^*(\theta),\theta_i)+t_i(\theta)|\theta_i] &= E_{\theta_{-i}}\left[\sum_{j=1}^{I} v_j(k^*(\theta),\theta_j)\right]+E_{\theta_{-i}}[h_i(\theta_{-i})]\\
&\ge E_{\theta_{-i}}\left[\sum_{j=1}^{I} v_j(k^*(\hat\theta_i,\theta_{-i}),\theta_j)\right]+E_{\theta_{-i}}[h_i(\theta_{-i})]\\
&= E_{\theta_{-i}}[v_i(k^*(\hat\theta_i,\theta_{-i}),\theta_j)+t_i(\hat\theta_i,\theta_{-i})|\theta_i]
\end{aligned}
$$

for all $\hat\theta_i\in\Theta_i$, where the inequality follows because $k^*(\cdot)$ satisfies (23.D.6).

What remains is to show that we can choose the $h_i(\cdot)$ functions (for $i=1,\ldots,I$) so that we also satisfy the budget balance condition (23.D.7). For notational ease, define $\xi_i(\theta_i)=E_{\tilde\theta_{-i}}[\sum_{j\ne i} v_j(k^*(\theta_i,\tilde\theta_{-i}),\tilde\theta_j)]$. We now let

$$
h_i(\theta_{-i})=-\left(\frac{1}{I-1}\right)\sum_{j\ne i}\xi_j(\theta_j), \tag{23.D.9}
$$

for $i=1,\ldots,I$. With this choice for the $h_i(\cdot)$ functions, we have

$$
\begin{aligned}
\sum_i t_i(\theta) &= \sum_i \xi_i(\theta_i)+\sum_i h_i(\theta_{-i})\\
&= \sum_i \xi_i(\theta_i)-\left(\frac{1}{I-1}\right)\sum_i\sum_{j\ne i}\xi_j(\theta_j)\\
&= \sum_i \xi_i(\theta_i)-\left(\frac{1}{I-1}\right)\sum_i (I-1)\xi_i(\theta_i)\\
&= 0.
\end{aligned}
$$

Intuitively, the form of the $h_i(\cdot)$ functions in (23.D.9) can be thought of as follows: We have seen that when the agents' types are $(\theta_1,\ldots,\theta_I)$, each agent $i=1,\ldots,I$ receives a payment equal to $\xi_i(\theta_i)$ [the first term in (23.D.8)]. Now, if each agent contributes an equal $1/(I-1)$ share of *all* of the other agents' payments, the payments from a given agent $i$ to each of the other $I-1$ agents will total $[1/(I-1)]\sum_{j\ne i}\xi_j(\theta_j)$, and agent $i$ will receive from these agents in return payments that total to $\xi_i(\theta_i)$. Agent $i$'s net transfer will therefore be $\xi_i(\theta_i)-(1/(I-1))\sum_{j\ne i}\xi_j(\theta_j)$.

This direct revelation mechanism is known as the *expected externality mechanism* [due to d'Aspremont and Gérard-Varet (1979) and Arrow (1979)]. In summary, we have shown that when agents' Bernoulli utility functions take the form in (23.D.5), and agents' types are statistically independent, there is an ex post efficient social choice function that is implementable in Bayesian Nash equilibrium.

Although this is an interesting result, it is not the end of the story, even when we restrict our attention to Bernoulli utility functions of the form (23.D.5) and a statistically independent distribution of types. The reason is that while the expected externality mechanism implements an ex post efficient social choice function, its transfer functions imply a particular distribution of utility across the various types of the agents, and we may wish to consider other mechanisms, possibly ones involving social choice functions that are not ex post efficient, that alter this distribution.

One reason why this may be important is that, in many applications of interest, agents are free to opt out of the mechanism, and so any mechanism that we wish to implement must not only be incentive compatible in the sense that we have studied so far, but must also satisfy *individual rationality* (or *participation*) constraints that assure that each agent $i$ actually wishes to participate in the mechanism. If the expected externality mechanism does not satisfy these constraints, we will need to consider other mechanisms that do. We will have more to say about this issue in Sections 23.E and 23.F, but for now suffice it to say that for this reason, as well as others, we may be interested in identifying *all* of the social choice functions that are Bayesian implementable in this environment.

In the remainder of this section we do this for the special, but often-studied, class of cases in which agents' preferences take a form that is linear in their type, and their types are independently distributed.

*Bayesian Incentive Compatibility with Linear Utility*

Suppose now that each agent $i$'s Bernoulli utility function takes the form

$$
u_i(x,\theta_i)=\theta_i v_i(k)+(\bar m_i+t_i).
$$

As before, we shall normalize $\bar m_i=0$ for all $i$. We also suppose that each agent $i$'s type lies in an interval $\Theta_i=[\underline\theta_i,\bar\theta_i]\subset\mathbb{R}$ with $\underline\theta_i\ne\bar\theta_i$, and that the agents' types are statistically independent. We let the distribution function of $\theta_i$ be denoted $\Phi_i(\cdot)$, and we assume that it has an associated density $\phi_i(\cdot)$ satisfying $\phi_i(\theta_i)>0$ for all $\theta_i\in[\underline\theta_i,\bar\theta_i]$.

We begin by deriving a necessary and sufficient condition for a social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ to be Bayesian incentive compatible. It is convenient to define $\bar t_i(\hat\theta_i)=E_{\theta_{-i}}[t_i(\hat\theta_i,\theta_{-i})]$; this is agent $i$'s expected transfer given that he announces his type to be $\hat\theta_i$ and that all agents $j\ne i$ truthfully reveal their types. Likewise, we let $\bar v_i(\hat\theta_i)=E_{\theta_{-i}}[v_i(k(\hat\theta_i,\theta_{-i}))]$ denote agent $i$'s expected “benefit” conditional on announcing $\hat\theta_i$. Because of the form of agents' utility functions, we can write agent $i$'s expected utility when he is type $\theta_i$ and announces his type to be $\hat\theta_i$ (assuming that all agents $j\ne i$ tell the truth) as[32]

$$
E_{\theta_{-i}}[u_i(f(\hat\theta_i,\theta_{-i}),\theta_i)|\theta_i]=\theta_i\bar v_i(\hat\theta_i)+\bar t_i(\hat\theta_i). \tag{23.D.10}
$$

It is also convenient to define for each $i$ the function

$$
U_i(\theta_i)=\theta_i\bar v_i(\theta_i)+\bar t_i(\theta_i),
$$

giving agent $i$'s expected utility from the mechanism conditional on his type being $\theta_i$ when he and all other agents report their true types.

**Proposition 23.D.2:** The social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is Bayesian incentive compatible if and only if, for all $i=1,\ldots,I$,

$$
\text{(i)}\quad \bar v_i(\cdot) \text{ is nondecreasing}. \tag{23.D.11}
$$

$$
\text{(ii)}\quad U_i(\theta_i)=U_i(\underline\theta_i)+\int_{\underline\theta_i}^{\theta_i}\bar v_i(s)\,ds \qquad \text{for all } \theta_i. \tag{23.D.12}
$$

**Proof:** (i) *Necessity*. Bayesian incentive compatibility implies that for each $\hat\theta_i>\theta_i$ we have

$$
U_i(\theta_i)\ge \theta_i\bar v_i(\hat\theta_i)+\bar t_i(\hat\theta_i)=U_i(\hat\theta_i)+(\theta_i-\hat\theta_i)\bar v_i(\hat\theta_i)
$$

and

$$
U_i(\hat\theta_i)\ge \hat\theta_i\bar v_i(\theta_i)+\bar t_i(\theta_i)=U_i(\theta_i)+(\hat\theta_i-\theta_i)\bar v_i(\theta_i).
$$

Thus,

$$
\bar v_i(\hat\theta_i)\ge \frac{U_i(\hat\theta_i)-U_i(\theta_i)}{\hat\theta_i-\theta_i}\ge \bar v_i(\theta_i). \tag{23.D.13}
$$

Expression (23.D.13) immediately implies that $\bar v_i(\cdot)$ must be nondecreasing (recall that we have taken $\hat\theta_i>\theta_i$). In addition, letting $\hat\theta_i\to\theta_i$ in (23.D.13) implies that for all $\theta_i$ we have

$$
U_i'(\theta_i)=\bar v_i(\theta_i)
$$

and so

$$
U_i(\theta_i)=U_i(\underline\theta_i)+\int_{\underline\theta_i}^{\theta_i}\bar v_i(s)\,ds \qquad \text{for all } \theta_i.
$$

(ii) *Sufficiency*. Consider any $\theta_i$ and $\hat\theta_i$ and suppose without loss of generality that $\theta_i>\hat\theta_i$. If (23.D.11) and (23.D.12) hold, then

$$
\begin{aligned}
U_i(\theta_i)-U_i(\hat\theta_i) &= \int_{\hat\theta_i}^{\theta_i}\bar v_i(s)\,ds\\
&\ge \int_{\hat\theta_i}^{\theta_i}\bar v_i(\hat\theta_i)\,ds\\
&= (\theta_i-\hat\theta_i)\bar v_i(\hat\theta_i).
\end{aligned}
$$

Hence,

$$
U_i(\theta_i)\ge U_i(\hat\theta_i)+(\theta_i-\hat\theta_i)\bar v_i(\hat\theta_i)=\theta_i\bar v_i(\hat\theta_i)+\bar t_i(\hat\theta_i).
$$

Similarly, we can derive that

$$
U_i(\hat\theta_i)\ge U_i(\theta_i)+(\hat\theta_i-\theta_i)\bar v_i(\theta_i)=\hat\theta_i\bar v_i(\theta_i)+\bar t_i(\theta_i).
$$

So $f(\cdot)$ is Bayesian incentive compatible. ■

Proposition 23.D.2 shows that to identify all Bayesian incentive compatible social choice functions in the linear setting, we can proceed as follows: First identify which functions $k(\cdot)$ lead every agent $i$'s expected benefit function $\bar v_i(\cdot)$ to be nondecreasing. Then, for each such function, identify the expected transfer functions $\bar t_1(\cdot),\ldots,\bar t_I(\cdot)$ that satisfy condition (23.D.12) of the proposition. Substituting for $U_i(\cdot)$, these are precisely the expected transfer functions that satisfy, for $i=1,\ldots,I$,

$$
\bar t_i(\theta_i)=\bar t_i(\underline\theta_i)+\underline\theta_i v_i(\underline\theta_i)-\theta_i v_i(\theta_i)+\int_{\underline\theta_i}^{\theta_i}\bar v_i(s)\,ds
$$

for some constant $\bar t_i(\underline\theta_i)$. Finally, choose any set of transfer functions $(t_1(\theta),\ldots,t_I(\theta))$ such that $E_{\theta_{-i}}[t_i(\theta_i,\theta_{-i})]=\bar t_i(\theta_i)$ for all $\theta_i$. In general, there are many such functions $t_i(\cdot,\cdot)$; one, for example, is simply $t_i(\theta_i,\theta_{-i})=\bar t_i(\theta_i)$.[33]

> **[Note 31]**　See Fudenberg and Tirole (1991) for a discussion of the case of correlated types and for further references.

> **[Note 32]**　Observe that the agent's preferences here over his expected benefit $\bar v_i$ and expected transfer $\bar t_i$ satisfy the single-crossing property that played a prominent role in Sections 13.C and 14.C.

> **[Note 33]**　However, if we wish the social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ to satisfy some further properties, such as budget balance, only a subset (possibly an empty one) of the transfer functions generating the expected transfer functions $(\bar t_1(\theta_1),\ldots,\bar t_I(\theta_I))$ may have these properties.

We now illustrate one implication of this characterization result for the auction setting introduced in Example 23.B.4. Some further implications of Proposition 23.D.2 are derived in Sections 23.E and 23.F.

*Auctions: the revenue equivalence theorem*

Let us consider again the auction setting introduced in Example 23.B.4: Agent 0 is the seller of an indivisible object from which he derives no value, and agents $1,\ldots,I$ are potential buyers.[34] It will be convenient, however, to generalize the set of possible alternatives relative to those considered in Example 23.B.4 by allowing for a *random* assignment of the object. Thus, we now take $y_i(\theta)$ to be buyer $i$'s *probability* of getting the object when the vector of announced types is $\theta=(\theta_1,\ldots,\theta_I)$. Buyer $i$'s expected utility when the profile of types for the $I$ buyers is $\theta=(\theta_1,\ldots,\theta_I)$ is then $\theta_i y_i(\theta)+t_i(\theta)$. Note that buyer $i$ is risk neutral with respect to lotteries both over transfers and over the allocation of the good.

This setting corresponds in the framework studied in Proposition 23.D.2 to the case where we take $k=(y_1,\ldots,y_I)$, $K=\{(y_1,\ldots,y_I): y_i\in[0,1] \text{ for all } i=1,\ldots,I \text{ and } \sum_i y_i\le 1\}$, and $v_i(k)=y_i$. Thus, to apply Proposition 23.D.2 we can write $\bar v_i(\hat\theta_i)=\bar y_i(\hat\theta_i)$, where $\bar y_i(\hat\theta_i)=E_{\theta_{-i}}[y_i(\hat\theta_i,\theta_{-i})]$ is the probability that $i$ gets the object conditional on announcing his type to be $\hat\theta_i$ when agents $j\ne i$ announce their types truthfully, and $U_i(\theta_i)=\theta_i\bar y_i(\theta_i)+\bar t_i(\theta_i)$.

> **[Note 34]**　We note that our assumption that the seller in an auction setting derives no value from the object is not necessary for the revenue equivalence theorem. (As we shall see, the result characterizes the expected revenues generated for the seller in different auctions, and so is valid for any utility function that the seller might have.) In the absence of this assumption, however, the seller in an auction will generally care about more than just the expected revenue he receives.

We can now establish a remarkable result, known as the *revenue equivalence theorem*.[35]

**Proposition 23.D.3:** (*The Revenue Equivalence Theorem*) Consider an auction setting with $I$ risk-neutral buyers, in which buyer $i$'s valuation is drawn from an interval $[\underline\theta_i,\bar\theta_i]$ with $\underline\theta_i\ne\bar\theta_i$ and a strictly positive density $\phi_i(\cdot)>0$, and in which buyers' types are statistically independent. Suppose that a given pair of Bayesian Nash equilibria of two different auction procedures are such that for every buyer $i$: (i) For each possible realization of $(\theta_1,\ldots,\theta_I)$, buyer $i$ has an identical probability of getting the good in the two auctions; and (ii) Buyer $i$ has the same expected utility level in the two auctions when his valuation for the object is at its lowest possible level. Then these equilibria of the two auctions generate the same expected revenue for the seller.

**Proof:** By the revelation principle, we know that the social choice function that is (indirectly) implemented by the equilibrium of any auction procedure must be Bayesian incentive compatible. Thus, we can establish the result by showing that if two Bayesian incentive compatible social choice functions in this auction setting have the same functions $(y_1(\theta),\ldots,y_I(\theta))$ and the same values of $(U_1(\underline\theta_1),\ldots,U_I(\underline\theta_I))$ then they generate the same expected revenue for the seller.

To show this, we derive an expression for the seller's expected revenue from an arbitrary Bayesian incentive compatible mechanism. Note, first, that the seller's expected revenue is equal to $\sum_{i=1}^{I}E[-t_i(\theta)]$. Now,

$$
\begin{aligned}
E[-t_i(\theta)] &= E_{\theta_i}[-\bar t_i(\theta_i)]\\
&= \int_{\underline\theta_i}^{\bar\theta_i}[\bar y_i(\theta_i)\theta_i-U_i(\theta_i)]\phi_i(\theta_i)\,d\theta_i\\
&= \int_{\underline\theta_i}^{\bar\theta_i}\left(\bar y_i(\theta_i)\theta_i-U_i(\underline\theta_i)-\int_{\underline\theta_i}^{\theta_i}\bar y_i(s)\,ds\right)\phi_i(\theta_i)\,d\theta_i\\
&= \left[\int_{\underline\theta_i}^{\bar\theta_i}\left(\bar y_i(\theta_i)\theta_i-\int_{\underline\theta_i}^{\theta_i}\bar y_i(s)\,ds\right)\phi_i(\theta_i)\,d\theta_i\right]-U_i(\underline\theta_i).
\end{aligned}
$$

Moreover, integration by parts implies that

$$
\begin{aligned}
\int_{\underline\theta_i}^{\bar\theta_i}\left(\int_{\underline\theta_i}^{\theta_i}\bar y_i(s)\,ds\right)\phi_i(\theta_i)\,d\theta_i &= \left(\int_{\underline\theta_i}^{\bar\theta_i}\bar y_i(\theta_i)\,d\theta_i\right)-\left(\int_{\underline\theta_i}^{\bar\theta_i}\bar y_i(\theta_i)\Phi_i(\theta_i)\,d\theta_i\right)\\
&= \int_{\underline\theta_i}^{\bar\theta_i}\bar y_i(\theta_i)(1-\Phi_i(\theta_i))\,d\theta_i.
\end{aligned}
$$

Substituting, we see that

$$
E[-\bar t_i(\theta_i)]=\left[\int_{\underline\theta_i}^{\bar\theta_i}\bar y_i(\theta_i)\left(\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}\right)\phi_i(\theta_i)\,d\theta_i\right]-U_i(\underline\theta_i), \tag{23.D.14}
$$

or, equivalently,

$$
E[-\bar t_i(\theta_i)]=\left[\int_{\underline\theta_1}^{\bar\theta_1}\cdots\int_{\underline\theta_I}^{\bar\theta_I} y_i(\theta_1,\ldots,\theta_I)\left(\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}\right)\left(\prod_{j=1}^{I}\phi_j(\theta_j)\right)d\theta_I\cdots d\theta_1\right]-U_i(\underline\theta_i). \tag{23.D.15}
$$

Thus, the seller's expected revenue is equal to

$$
\begin{aligned}
&\left[\int_{\underline\theta_1}^{\bar\theta_1}\cdots\int_{\underline\theta_I}^{\bar\theta_I}\left[\sum_{i=1}^{I} y_i(\theta_1,\ldots,\theta_I)\left(\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}\right)\right]\left(\prod_{j=1}^{I}\phi_j(\theta_j)\right)d\theta_I\cdots d\theta_1\right]\\
&\qquad -\sum_{i=1}^{I}U_i(\underline\theta_i).
\end{aligned}
\qquad \tag{23.D.16}
$$

By inspection of (23.D.16), we see that any two Bayesian incentive compatible social choice functions that generate the same functions $(y_1(\theta),\ldots,y_I(\theta))$ and the same values of $(U_1(\underline\theta_1),\ldots,U_I(\underline\theta_I))$ generate the same expected revenue for the seller. ■

As an example of the application of Proposition 23.D.3, consider the equilibria of the first-price and second-price sealed-bid auctions that we identified in Examples 23.B.5 and 23.B.6 (where the buyers' valuations were independently drawn from the uniform distribution on $[0,1]$). For these equilibria, the conditions of the revenue equivalence theorem are satisfied: in both auctions the buyer with the highest valuation always gets the good and a buyer with a zero valuation has an expected utility of zero. Thus, the revenue equivalence theorem tells us that the seller receives exactly the same level of expected revenue in these equilibria of the two auctions (you can confirm this fact in Exercise 23.D.3). More generally, it can be shown that in any *symmetric auction setting* (i.e., one where the buyers' valuations are independently drawn from identical distributions), the conditions of the revenue equivalence theorem will be met for *any* Bayesian Nash equilibrium of the first-price sealed-bid auction and the (dominant strategy) equilibrium of the second-price sealed-bid auction (see Exercise 23.D.4 for a consideration of symmetric equilibria in these settings). We can conclude from Proposition 23.D.3, therefore, that in any such setting the first-price and second-price sealed-bid auctions generate exactly the same revenue for the seller.

> **[Note 35]**　Versions of the revenue equivalence theorem have been derived by many authors; see McAfee and McMillan (1987) and Milgrom (1987) for references as well as for a further discussion of the result.

## 23.E　Participation Constraints

In Sections 23.B to 23.D, we have studied the constraints that the presence of private information puts on the set of implementable social choice functions. Our analysis up to this point, however, has assumed implicitly that each agent $i$ has no choice but to participate in any mechanism chosen by the mechanism designer. That is, agent $i$'s discretion was limited to choosing his optimal actions within those allowed by the mechanism.

In many applications, however, agents' participation in the mechanism is *voluntary*. As a result, the social choice function that is to be implemented by a mechanism must not only be incentive compatible but must also satisfy certain *participation* (or *individual rationality*) *constraints* if it is to be successfully implemented. In this section, we provide a brief discussion of these additional constraints on the set of implementable social choice functions. By way of motivating our study, Example 23.E.1 provides a simple illustration of how the presence of participation constraints may limit the set of social choice functions that can be successfully implemented.

**Example 23.E.1:** *Participation Constraints in Public Project Choice.* Consider the following simple example of public project choice (recall our initial discussion of public project choice in Example 23.B.3). A decision must be made whether to do a given project or not, so that $K=\{0,1\}$. There are two agents, 1 and 2. For each agent $i$, $\Theta_i=\{\underline\theta,\bar\theta\}$, so that each agent either has a valuation of $\underline\theta$, or a valuation of $\bar\theta$. We shall assume that $\bar\theta>2\underline\theta>0$. The cost of the project is $c\in(2\underline\theta,\bar\theta)$. Suppose that we want to implement a social choice function having an ex post efficient project choice; that is, one that has $k^*(\theta_1,\theta_2)=1$ if either $\theta_1$ or $\theta_2$ is equal to $\bar\theta$, and $k^*(\theta_1,\theta_2)=0$ if $\theta_1=\theta_2=\underline\theta$. In the absence of the need to insure voluntary participation, we know from Section 23.C that we can implement some such social choice function in dominant strategies using a Groves scheme.

Suppose, however, that each agent has the option of withdrawing from the mechanism at any time (perhaps by withdrawing from the group), and that, if he does, he will not enjoy the benefits of the project if it is done, but will also avoid paying any monetary transfers. Can we implement a social choice function that achieves voluntary participation and that has an ex post efficient project choice?[36] The answer is “no.” To see this, note that if agent 1 can withdraw at any time, then to insure his participation it must be that $t_1(\underline\theta,\bar\theta)\ge-\underline\theta$. That is, it must be that whenever his valuation for the project is $\underline\theta$, he pays no more than $\underline\theta$ toward the cost of the project. Now consider what agent 1's transfer must be when both agents announce that they have valuation $\bar\theta$: If truth telling is to be a dominant strategy, then $t_1(\bar\theta,\bar\theta)$ must satisfy

$$
\bar\theta k^*(\bar\theta,\bar\theta)+t_1(\bar\theta,\bar\theta)\ge \bar\theta k^*(\underline\theta,\bar\theta)+t_1(\underline\theta,\bar\theta),
$$

or, substituting for $k^*(\bar\theta,\bar\theta)$ and $k^*(\underline\theta,\bar\theta)$,

$$
\bar\theta+t_1(\bar\theta,\bar\theta)\ge \bar\theta+t_1(\underline\theta,\bar\theta).
$$

Since $t_1(\underline\theta,\bar\theta)\ge-\underline\theta$, this implies that $t_1(\bar\theta,\bar\theta)\ge-\underline\theta$. Thus, we conclude that agent 1 must not make a contribution toward the cost of the project that exceeds $\underline\theta$ when $(\theta_1,\theta_2)=(\bar\theta,\bar\theta)$. Moreover, by symmetry, we have exactly the same constraint for agent 2's transfer when $(\theta_1,\theta_2)=(\bar\theta,\bar\theta)$, namely, $t_2(\bar\theta,\bar\theta)\ge-\underline\theta$. Hence, $t_1(\bar\theta,\bar\theta)+t_2(\bar\theta,\bar\theta)\ge-2\underline\theta$. But if this is so, then because $2\underline\theta<c$, the feasibility condition $t_1(\bar\theta,\bar\theta)+t_2(\bar\theta,\bar\theta)\le-c$ cannot be satisfied. We conclude, therefore, that it is impossible to implement a social choice function with an ex post efficient project choice when the agents can withdraw from the mechanism at any time.

Note also that the presence of an “outside agent” (say “agent 0”) who does not care about the project decision does not help at all here when that agent can also withdraw from the mechanism at any time. This is because, to insure this agent's participation, his transfer $t_0(\theta_1,\theta_2)$ must be nonnegative for every realization of $(\theta_1,\theta_2)$. In particular, we must have $t_0(\bar\theta,\bar\theta)\ge 0$, and so we must fail to satisfy the feasibility condition $t_0(\bar\theta,\bar\theta)+t_1(\bar\theta,\bar\theta)+t_2(\bar\theta,\bar\theta)\le -c$. ■

> **[Note 36]**　Note that any social choice function that *fails* to have both agents participate is necessarily *ex post* inefficient because one of the agents is excluded from the benefits of the project.

As a general matter, we can distinguish among three stages at which participation constraints may be relevant in any particular application. First, as in Example 23.E.1, an agent $i$ may be able to withdraw from the mechanism at the *ex post stage* that arises after the agents have announced their types and an outcome in $X$ has been chosen. Formally, suppose that agent $i$ can receive a utility of $\bar u_i(\theta_i)$ by withdrawing from the mechanism when his type is $\theta_i$.[37] Then, to insure agent $i$'s participation, we must satisfy the *ex post participation* (or *individual rationality*) *constraints*[38]

$$
u_i(f(\theta_i,\theta_{-i}),\theta_i)\ge \bar u_i(\theta_i) \qquad \text{for all } (\theta_i,\theta_{-i}). \tag{23.E.1}
$$

In other circumstances, agent $i$ may only be able to withdraw from the mechanism at the *interim stage* that arises after the agents have each learned their type but before they have chosen their actions in the mechanism. Letting $U_i(\theta_i|f)=E_{\theta_{-i}}[u_i(f(\theta_i,\theta_{-i}),\theta_i)|\theta_i]$ denote agent $i$'s *interim expected utility* from social choice function $f(\cdot)$ when his type is $\theta_i$, agent $i$ will participate in a mechanism that implements social choice function $f(\cdot)$ when he is of type $\theta_i$ if and only if $U_i(\theta_i|f)$ is not less than $\bar u_i(\theta_i)$. Thus, *interim participation* (or *individual rationality*) *constraints* for agent $i$ require that

$$
U_i(\theta_i|f)=E_{\theta_{-i}}[u_i(f(\theta_i,\theta_{-i}),\theta_i)|\theta_i]\ge \bar u_i(\theta_i) \qquad \text{for all } \theta_i. \tag{23.E.2}
$$

In still other cases, agent $i$ might only be able to refuse to participate at the *ex ante stage* that arises before the agents learn their types. Letting $U_i(f)=E_{\theta_i}[U_i(\theta_i|f)]=E[u_i(f(\theta_i,\theta_{-i}),\theta_i)]$ denote agent $i$'s ex ante expected utility from a mechanism that implements social choice function $f(\cdot)$, the *ex ante participation* (or *individual rationality*) *constraint* for agent $i$ is

$$
U_i(f)\ge E_{\theta_i}[\bar u_i(\theta_i)]. \tag{23.E.3}
$$

Participation constraints are of the ex ante variety when the agents can agree to be bound by the mechanism prior to learning their types. When, instead, agents know their types prior to the time at which they can agree to be bound by the mechanism, we face interim participation constraints.[39] Finally, if there is no way to bind the agents to the assigned outcomes of the mechanism against their will, then we face ex post participation constraints.[40]

> **[Note 37]**　We assume that agent $i$'s utility from withdrawal depends only on his own type.

> **[Note 38]**　We assume throughout that it is always optimal to insure that each agent is always willing to participate. In fact, however, there is no loss of generality from assuming this: When agents can “not participate,” any outcome that can arise when some subset $I'$ of the $I$ agents does not participate, say $x'$, should be included in the set $X$. Because we can always have the mechanism select $x'$ in the circumstances when this subset of agents would have refused to participate, if the set $X$ is defined appropriately we can always replicate the outcome of any mechanism that causes nonparticipation with a mechanism in which all agents are always willing to participate.

> **[Note 39]**　Recall that the assumption in a Bayesian game that types are drawn from a common prior density is often merely a modeling device for how agents form beliefs about each others' types (see Section 8.E). That is, for analytical purposes we may be representing a setting in which agents' types are already determined but are only privately observed by assuming that there has been a prior random draw of types from a commonly known distribution; but there may not actually be any such prior stage at which agents could possibly interact.

> **[Note 40]**　For example, if the mechanism can lead an agent into bankruptcy, the provisions of bankruptcy law provide an effective lower bound on ex post utilities.

Note that if $f(\cdot)$ satisfies (23.E.1), then it satisfies (23.E.2); and, in turn, if it satisfies (23.E.2), then it satisfies (23.E.3). However, the reverse is not true. Thus, the constraints imposed by voluntary participation are most severe when agents can withdraw at the ex post stage, and least severe when they can withdraw only at the ex ante stage.

In summary, when agents' types are privately observed, the set of social choice functions that can be successfully implemented are those that satisfy not only the conditions identified in Sections 23.C and 23.D for incentive compatibility (in, respectively, either a dominant strategy or Bayesian sense, depending on the equilibrium concept we employ) but also any participation constraints that are relevant in the environment under study.

In the remainder of this section, we illustrate further the limitations on the set of implementable social choice functions that may be caused by participation constraints by studying the important *Myerson–Satterthwaite theorem* [due to Myerson and Satterthwaite (1983)].

*The Myerson–Satterthwaite Theorem*

Consider again the bilateral trade setting introduced in Example 23.B.4. Agent 1 is the seller of an indivisible object and has a valuation for the object that lies in the interval $\Theta_1=[\underline\theta_1,\bar\theta_1]\subset\mathbb{R}$; agent 2 is the buyer and has a valuation that lies in $\Theta_2=[\underline\theta_2,\bar\theta_2]\subset\mathbb{R}$. The two valuations are statistically independent, and $\theta_i$ has distribution function $\Phi_i(\cdot)$ with an associated density $\phi_i(\cdot)$ satisfying $\phi_i(\theta_i)>0$ for all $\theta_i\in[\underline\theta_i,\bar\theta_i]$. We let $y_i(\theta)$ denote the probability that agent $i$ receives the good given types $\theta=(\theta_1,\theta_2)$, and so agent $i$'s expected utility given $\theta$ is $\theta_i y_i(\theta)+t_i(\theta)$ (we normalize $\bar m_i=0$ for all $i$).

The expected externality mechanism studied in Section 23.D shows that in this setting we can Bayesian implement an ex post efficient social choice function (or what, in this environment, we might call a “trading rule”). A problem arises with the expected externality mechanism, however, when trade is voluntary. In this case, every type of buyer and seller must have nonnegative expected gains from trade if he is to participate. In particular, if a seller of type $\theta_1$ is to participate in a mechanism that implements social choice function $f(\cdot)$, that is, if participation in the mechanism is to be *individually rational* for this type of seller, it must be that $U_1(\theta_1|f)\ge\theta_1$, because this seller can achieve an expected utility of $\theta_1$ by not participating in the mechanism and simply consuming the good. Likewise, a buyer of type $\theta_2$ can always earn zero by refusing to participate, and so we must have $U_2(\theta_2|f)\ge 0$. Unfortunately, these interim participation constraints are not satisfied in the expected externality mechanism (you are asked to verify this in Exercise 23.E.1).

The *Myerson–Satterthwaite Theorem* tells us the following disappointing piece of news: Whenever gains from trade are possible, but are not certain,[41] there is *no* ex post efficient social choice function that is both Bayesian incentive compatible and satisfies these interim participation constraints. Thus, under the conditions of the theorem, the presence of both private information and voluntary participation implies that it is impossible to achieve ex post efficiency. (For an illustration of the result for specific functional forms, see Exercise 23.E.7.)

**Proposition 23.E.1:** (*The Myerson–Satterthwaite Theorem*) Consider a bilateral trade setting in which the buyer and seller are risk neutral, the valuations $\theta_1$ and $\theta_2$ are independently drawn from the intervals $[\underline\theta_1,\bar\theta_1]\subset\mathbb{R}$ and $[\underline\theta_2,\bar\theta_2]\subset\mathbb{R}$ with strictly positive densities, and $(\underline\theta_1,\bar\theta_1)\cap(\underline\theta_2,\bar\theta_2)\ne\emptyset$. Then there is no Bayesian incentive compatible social choice function that is ex post efficient and gives every buyer type and every seller type nonnegative expected gains from participation.

**Proof:** The argument consists of two steps:

*Step 1: In any Bayesian incentive compatible and interim individually rational social choice function $f(\cdot)=[y_1(\cdot),y_2(\cdot),t_1(\cdot),t_2(\cdot)]$ in which $y_1(\theta_1,\theta_2)+y_2(\theta_1,\theta_2)=1$ and $t_1(\theta_1,\theta_2)+t_2(\theta_1,\theta_2)=0$, we must have*

$$
\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_2(\theta_1,\theta_2)\left[\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}\right)-\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\right]\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\ge 0. \tag{23.E.4}
$$

To see this, note first that the same argument that leads to (23.D.15) can be applied here to give [throughout the proof we suppress the argument $f$ in $U_i(\theta_i|f)$ and simply write $U_i(\theta_i)$]:

$$
E[-\bar t_2(\theta_2)]=\left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_2(\theta_1,\theta_2)\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right]-U_2(\underline\theta_2). \tag{23.E.5}
$$

Also, because (23.D.12) implies that

$$
U_1(\underline\theta_1)=U_1(\bar\theta_1)-\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_1(\theta_1,\theta_2)\phi_2(\theta_2)\,d\theta_2\,d\theta_1,
$$

condition (23.D.15) also implies that

$$
E[-\bar t_1(\theta_1)]=\left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_1(\theta_1,\theta_2)\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right]-U_1(\bar\theta_1). \tag{23.E.6}
$$

Then, since $y_1(\theta_1,\theta_2)=1-y_2(\theta_1,\theta_2)$ we have

$$
\begin{aligned}
E[-\bar t_1(\theta_1)] &= \left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2}\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right]\\
&\quad -\left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_2(\theta_1,\theta_2)\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right]-U_1(\bar\theta_1).
\end{aligned}
$$

But

$$
\begin{aligned}
&\left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2}\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right] = \left[\int_{\underline\theta_1}^{\bar\theta_1}\left[\theta_1\phi_1(\theta_1)+\Phi_1(\theta_1)\right]d\theta_1\right]\\
&= \left[\theta_1\Phi_1(\theta_1)\right]_{\underline\theta_1}^{\bar\theta_1}\\
&= \bar\theta_1.
\end{aligned}
$$

Thus,

$$
E[-\bar t_1(\theta_1)]=\bar\theta_1-\left[\int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_2(\theta_1,\theta_2)\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1\right]-U_1(\bar\theta_1). \tag{23.E.7}
$$

Now, the fact that $t_1(\theta_1,\theta_2)+t_2(\theta_1,\theta_2)=0$ implies that $E[-t_1(\theta_1,\theta_2)]+E[-t_2(\theta_1,\theta_2)]=0$. So, adding (23.E.5) and (23.E.7) we see that

$$
\begin{aligned}
\left[U_1(\bar\theta_1)-\bar\theta_1\right]+U_2(\underline\theta_2) ={}& \int_{\underline\theta_1}^{\bar\theta_1}\int_{\underline\theta_2}^{\bar\theta_2} y_2(\theta_1,\theta_2)\left[\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}\right)-\left(\theta_1+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right)\right]\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2\,d\theta_1.
\end{aligned}
$$

But individual rationality implies that $U_1(\bar\theta_1)\ge\bar\theta_1$ and $U_2(\underline\theta_2)\ge 0$, which establishes (23.E.4).

*Step 2: Condition (23.E.4) cannot be satisfied if $y_2(\theta_1,\theta_2)=1$ whenever $\theta_2>\theta_1$ and $y_2(\theta_1,\theta_2)=0$ whenever $\theta_2<\theta_1$.*

Suppose it were. Then the left-hand side of (23.E.4) could be written as

$$
\begin{aligned}
&\int_{\underline\theta_2}^{\bar\theta_2}\int_{\underline\theta_1}^{\mathrm{Min}\{\theta_2,\bar\theta_1\}}\left[\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}-\theta_1\right)\phi_1(\theta_1)-\Phi_1(\theta_1)\right]\phi_2(\theta_2)\,d\theta_1\,d\theta_2\\
&= \int_{\underline\theta_2}^{\bar\theta_2}\left[\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}-\theta_1\right)\Phi_1(\theta_1)\right]_{\underline\theta_1}^{\mathrm{Min}\{\theta_2,\bar\theta_1\}}\phi_2(\theta_2)\,d\theta_2\\
&= \int_{\underline\theta_2}^{\bar\theta_2}\left[\left(\theta_2-\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}-\mathrm{Min}\{\theta_2,\bar\theta_1\}\right)\Phi_1(\mathrm{Min}\{\theta_2,\bar\theta_1\})\right]\phi_2(\theta_2)\,d\theta_2\\
&= -\int_{\underline\theta_2}^{\bar\theta_1}\left[1-\Phi_2(\theta_2)\right]\Phi_1(\theta_2)\,d\theta_2+\int_{\bar\theta_1}^{\bar\theta_2}\left[(\theta_2-\bar\theta_1)\phi_2(\theta_2)+(\Phi_2(\theta_2)-1)\right]d\theta_2\\
&= -\int_{\underline\theta_2}^{\bar\theta_1}\left[1-\Phi_2(\theta_2)\right]\Phi_1(\theta_2)\,d\theta_2+\left[(\theta_2-\bar\theta_1)(\Phi_2(\theta_2)-1)\right]_{\bar\theta_1}^{\bar\theta_2}\\
&= -\int_{\underline\theta_2}^{\bar\theta_1}\left[1-\Phi_2(\theta_2)\right]\Phi_1(\theta_2)\,d\theta_2
\end{aligned}
$$

< 0,

where the inequality follows because $\bar\theta_1>\underline\theta_2$ and $\underline\theta_1<\bar\theta_2$. This contradicts (23.E.4) and completes the argument. ■

Recalling the revelation principle for Bayesian Nash equilibrium (Proposition 23.D.1), the implication of the Myerson–Satterthwaite theorem can be put as follows: Consider *any* voluntary trading institution that regulates trade between the buyer and the seller. This includes, for example, any bargaining process in which the parties can make offers and counteroffers to each other, as well as any arbitration mechanism in which the parties tell a third party their types and this third party then decides whether trade will occur and at what price.[42] By the revelation principle, we know that the social choice function that is indirectly implemented in a Bayesian Nash equilibrium[43] of such a mechanism must be Bayesian incentive compatible. Moreover, since participation is voluntary, this social choice function $f(\cdot)$ must satisfy the interim individual rationality constraints that $U_1(\theta_1|f)\ge\theta_1$ for all $\theta_1$ and $U_2(\theta_2|f)\ge 0$ for all $\theta_2$. Thus, the Myerson–Satterthwaite theorem tells us that, under its assumptions, no voluntary trading institution can have a Bayesian Nash equilibrium that leads to an ex post efficient outcome for all realizations of the buyer's and seller's valuations.

> **[Note 41]**　That is, whenever $(\underline\theta_1,\bar\theta_1)\cap(\underline\theta_2,\bar\theta_2)\ne\emptyset$ (or equivalently, $\bar\theta_2>\underline\theta_1$ and $\bar\theta_1>\underline\theta_2$), so that for some realizations of $\theta=(\theta_1,\theta_2)$ there are gains from trade but for others there are not.

> **[Note 42]**　Strictly speaking, for a direct application of Proposition 23.E.1, the date of delivery and consumption of the good must be fixed (so the bargaining processes studied in Appendix A of Chapter 9 would not count). But through a suitable reinterpretation Proposition 23.E.1 can be applied to settings in which trade may take place over real time, where not only delivery of the good matters but also the *time of delivery* (see Exercise 23.E.4 for details).

> **[Note 43]**　And, hence, in any perfect Bayesian or sequential equilibrium (see Section 9.C).

## 23.F　Optimal Bayesian Mechanisms

In Sections 23.B and 23.E we have been concerned with the identification of implementable social choice functions in environments characterized by incomplete information about agents' preferences. In this section, we shift our focus to the welfare evaluation of implementable social choice functions. We begin by developing several welfare criteria that extend the notion of Pareto efficiency that we have used throughout the book in the context of economies with complete information to these incomplete information settings. With these welfare notions in hand, we then discuss several examples that illustrate the characterization of optimal social choice functions (and, by implication, the optimal direct revelation mechanisms that implement them). We restrict our focus throughout this section to implementation in Bayesian Nash equilibria, discussed in detail in Section 23.D. Unless otherwise noted, we also adopt the assumptions and notation of Section 23.D. Good sources for further reading on the subject of this section are Holmstrom and Myerson (1983), Myerson (1991), and Fudenberg and Tirole (1991).

For economies in which agents' preferences are known with certainty, the concept of Pareto efficiency (or Pareto optimality) provides a minimal test that any welfare optimal outcome $x\in X$ should pass: There should be no other feasible outcome $\hat x\in X$ with the property that some agents are strictly better off with outcome $\hat x$ than with outcome $x$, and no agent is worse off.

The extension of this welfare test to social choice functions in settings of incomplete information should read something like the following:

The social choice function $f(\cdot)$ is efficient if it is feasible and if there is no other feasible social choice function that makes some agents strictly better off, and no agents worse off.

To operationalize this idea, however, we need to be more specific about two things: First, what exactly do we mean by a social choice function being “feasible”? Second, precisely what do we mean when we say that no other feasible social choice function “makes some agents strictly better off, and no agent worse off”?

Let us consider the first of these issues. The identification of the set of feasible social choice functions when agents' preferences are private information has been discussed extensively in Sections 23.D and 23.E. Suppose that we define the set

$$
F_{BIC}=\{f:\Theta\to X: f(\cdot)\text{ is Bayesian incentive compatible}\}. \tag{23.F.1}
$$

The elements of set $F_{BIC}$ in any particular application are the social choice functions that satisfy condition (23.D.1), the condition that assures that there is a Bayesian Nash equilibrium of the direct revelation mechanism $\Gamma=(\Theta_1,\dots,\Theta_I,f(\cdot))$ in which truth telling is each agent's equilibrium strategy.

Likewise, following the discussion in Section 23.E, we can also define the set

$$
F_{IR}=\{f:\Theta\to X: f(\cdot)\text{ is individually rational}\}. \tag{23.F.2}
$$

The set $F_{IR}$ contains those social choice functions that satisfy whichever of the three types of individual rationality (or participation) constraints (23.E.1)–(23.E.3) are relevant in the application being studied. If no individual rationality constraints are relevant (i.e., if agents' participation is not voluntary), then we simply have $F_{IR}=\{f:\Theta\to X\}$, the set of all possible social choice functions.

The content of our discussion in Sections 23.D and 23.E is therefore that the set of feasible social choice functions in environments in which agents' types are private information is precisely $F^*=F_{BIC}\cap F_{IR}$. Following Myerson (1991), we call this the *incentive feasible set* to emphasize that it is the set of feasible social choice functions when, because of incomplete information, incentive compatibility conditions must be satisfied.

Now consider the second issue: What do we mean when we say that no other feasible social choice function would “make some agents strictly better off, and no agents worse off”? The critical issue here has to do with the *timing* of our welfare analysis. In particular, is the welfare analysis occurring *before* the agents (privately) learn their types, or *after*? The former amounts to a welfare analysis conducted at what we called in Section 23.E the *ex ante stage* (the point in time at which agents have not yet learned their types); the latter corresponds to what we called in Section 23.E the *interim stage* (the point in time after each agent has learned his type, but before the agents' types are publicly revealed). To formally define the different welfare criteria that arise in these two cases, let us once again denote by $U_i(\theta_i|f)$ agent $i$'s expected utility from social choice function $f(\cdot)$ conditional on being of type $\theta_i$. Also let $U_i(f)=E_{\theta_i}[U_i(\theta_i|f)]$ denote agent $i$'s ex ante expected utility from social choice function $f(\cdot)$. We can now state Definitions 23.F.1 and 23.F.2.

**Definition 23.F.1:** Given any set of feasible social choice functions $F$, the social choice function $f(\cdot)\in F$ is *ex ante efficient in $F$* if there is no $\hat f(\cdot)\in F$ having the property that $U_i(\hat f)\ge U_i(f)$ for all $i=1,\dots,I$, and $U_i(\hat f)>U_i(f)$ for some $i$.

**Definition 23.F.2:** Given any set of feasible social choice functions $F$, the social choice function $f(\cdot)\in F$ is *interim efficient in $F$* if there is no $\hat f(\cdot)\in F$ having the property that $U_i(\theta_i|\hat f)\ge U_i(\theta_i|f)$ for all $\theta_i\in\Theta_i$ and all $i=1,\dots,I$, and $U_i(\theta_i|\hat f)>U_i(\theta_i|f)$ for some $i$ and $\theta_i\in\Theta_i$.

The motivation for the ex ante efficiency test is straightforward: If agents have not yet learned their types, then when comparing two feasible social choice functions we should evaluate each agent's well-being using his expected utility over all of his possible types. However, when our welfare analysis occurs after agents have (privately) learned their types, things are a bit trickier. Although the agents each know their types, we—as outsiders—do not know them. Thus, the appropriate notion for us to adopt in saying that one social choice function $\hat f(\cdot)$ welfare dominates another social choice function $f(\cdot)$ is that $\hat f(\cdot)$ makes every possible type of every agent at least as well off as does $f(\cdot)$, and makes some type of some agent strictly better off. This leads to the concept of interim efficiency given in Definition 23.F.2.

Proposition 23.F.1 compares these two notions of efficiency.

**Proposition 23.F.1:** Given any set of feasible social choice functions $F$, if the social choice function $f(\cdot)\in F$ is ex ante efficient in $F$, then it is also interim efficient in $F$.

**Proof:** Suppose that $f(\cdot)$ is ex ante efficient in $F$ but is not interim efficient in $F$. Then there exists an $\hat f(\cdot)\in F$ such that $U_i(\theta_i|\hat f)\ge U_i(\theta_i|f)$ for all $\theta_i\in\Theta_i$ and all $i=1,\dots,I$, and $U_i(\theta_i|\hat f)>U_i(\theta_i|f)$ for some $i$ and $\theta_i\in\Theta_i$. But since, for all $i$, $U_i(f)=E_{\theta_i}[U_i(\theta_i|f)]$ and $U_i(\hat f)=E_{\theta_i}[U_i(\theta_i|\hat f)]$, it follows that $U_i(\hat f)\ge U_i(f)$ for all $i=1,\dots,I$, and $U_i(\hat f)>U_i(f)$ for some $i$, contradicting the hypothesis that $f(\cdot)$ is ex ante efficient in $F$. ■

The ex ante efficiency concept is more demanding than is interim efficiency (and so fewer social choice functions $f(\cdot)$ pass the ex ante efficiency test) because a social choice function $\hat f(\cdot)$ can raise every agent's ex ante expected utility relative to the social choice function $f(\cdot)$ even though $\hat f(\cdot)$ may lead some type of some agent $i$ to have a lower expected utility than he does with $f(\cdot)$.

Putting together the elements developed above, we conclude that when agents' types are already determined at the time we are conducting our welfare analysis, the proper notion of efficiency of a social choice function in an environment with incomplete information is interim efficiency in $F^*$, the set of Bayesian incentive compatible and individually rational social choice functions.[44] On the other hand, if our analysis is conducted prior to agents learning their types, then the proper notion of efficiency is ex ante efficiency in $F^*$.[45] These two notions are often called simply *ex ante incentive efficiency* and *interim incentive efficiency* [the terminology is due to Holmstrom and Myerson (1983)], where the modifier “incentive” is meant to convey the point that the set $F^*$ is being used.[46]

> **[Note 44]**　These cases often correspond to situations in which our assumption that the agents' types are drawn from a known prior distribution is being used merely as a device to model agents' beliefs about each others' types, as described in Section 8.E, rather than as a description of any actual prior time at which the agents could interact or our welfare analysis might have been done.

> **[Note 45]**　This case often arises in contracting problems when, at the time of contracting, the agents anticipate that they will later come to acquire private information about their types. Then the natural welfare standard to use in comparing different contracts (i.e., different mechanisms) is the ex ante criterion. The principal–agent model studied in Section 14.C and Example 23.F.1 below is an example along these lines.

> **[Note 46]**　However, since the relevant individual rationality constraints vary from one application to another, it is usually clearer to describe precisely the set $F$ within which efficiency is being evaluated.

These two welfare notions differ from the ex post efficiency criterion introduced in Definition 23.B.2. To see their relationship to it more clearly, Definition 23.F.3 develops the ex post efficiency notion in a manner that parallels Definitions 23.F.1 and 23.F.2.

**Definition 23.F.3:** Given any set of feasible social choice functions $F$, the social choice function $f(\cdot)\in F$ is *ex post efficient in $F$* if there is no $\hat f(\cdot)\in F$ having the property that $u_i(\hat f(\theta),\theta_i)\ge u_i(f(\theta),\theta_i)$ for all $i=1,\dots,I$ and all $\theta\in\Theta$, and $u_i(\hat f(\theta),\theta_i)>u_i(f(\theta),\theta_i)$ for some $i$ and $\theta\in\Theta$.

The ex post efficiency test in Definition 23.F.3 conducts its welfare evaluation at the ex post stage at which all agents' information has been publicly revealed. Using this definition, we see that a social choice function $f(\cdot)$ is ex post efficient in the sense of Definition 23.B.2 if and only if it is ex post efficient in the sense of Definition 23.F.3 when we take $F=\{f:\Theta\to X\}$.

Note that the criterion of ex post efficiency in $\{f:\Theta\to X\}$, or more generally, of ex post efficiency in $F_{IR}$ when individual rationality constraints are present, ignores issues of incentive compatibility. As a result, it is appropriate as a welfare criterion only if agents' types are in fact publicly observable. Because $F^*\subset F_{IR}$, allocations that are ex ante or interim incentive efficient need not be ex post efficient in this sense. Indeed, the Myerson–Satterthwaite theorem (Proposition 23.E.1) provides an illustration of this phenomenon for the bilateral trade setting: under its assumptions, no element of $F^*$ is ex post efficient. Examples 23.F.1 to 23.F.3 provide further illustrations. (For one way in which the notion of ex post efficiency is nevertheless still of interest in settings with privately observed types, see Exercise 23.F.1.)

Note also that even in settings in which agents' types are public information, the use of ex post efficiency in $F_{IR}$ as our welfare criterion is appropriate only when agents' types are already determined. When our welfare analysis instead occurs prior to agents learning their types, the appropriate notion is instead the stronger criterion that $f(\cdot)$ be ex ante efficient in $F_{IR}$. These two notions are sometimes called *ex post classical efficiency* and *ex ante classical efficiency* [again, the terminology is due to Holmstrom and Myerson (1983)] to indicate that no incentive constraints are involved in defining the feasible set of social choice functions.

In the remainder of this section we study three examples in which we characterize welfare optimal social choice functions. In Examples 23.F.1 and 23.F.2, it is supposed that one agent who receives no private information chooses a mechanism to maximize his expected utility subject to both incentive compatibility constraints and interim individual rationality constraints for the other agents. These two examples therefore amount to a characterization of one particular interim incentive efficient mechanism. In Example 23.F.3, we provide a full characterization of the sets of interim and ex ante incentive efficient social choice functions for a simple setting of bilateral trade with adverse selection.

**Example 23.F.1:** *A Principal–Agent Problem with Hidden Information.* In Section 14.C we studied principal–agent problems with hidden information for the case in which the agent has two possible types. Here we consider the case where the agent may have a continuum of types. Recall from Section 14.C that in the principal–agent problem with hidden information, the principal faces the problem of designing an optimal (i.e., payoff maximizing) contract for an agent who will come to possess private information. In doing so, the principal faces both incentive constraints and a reservation utility constraint for the agent. Recall also from Section 14.C that, in the limiting case in which the agent is infinitely risk averse, the agent must be guaranteed his reservation utility for each possible type he may come to have, and so this contracting problem is identical to the contracting problem that would arise if the agent already knew his type at the time of contracting. Here we shall set things up directly in these terms, assuming that the agent already possesses this information when contracting occurs. With this formulation, the principal's optimal contract can be viewed as implementing one particular interim incentive efficient social choice function. (When the agent actually does not know his type at the time of contracting and is infinitely risk averse, then this social choice function is also ex ante incentive efficient.)

To introduce our notation, we suppose that the agent (individual 1) may take some observable action $e\in\mathbb{R}_+$ (his “effort” or “task” level) and receives a monetary payment from the principal of $t_1$. The agent's type is drawn from the interval $[\underline\theta,\bar\theta]$, where $\underline\theta<\bar\theta<0$, according to the distribution function $\Phi(\cdot)$ which has an associated density function $\phi(\cdot)$ that is strictly positive on $[\underline\theta,\bar\theta]$. We assume that this distribution satisfies the property that $[\theta-((1-\Phi(\theta))/\phi(\theta))]$ is nondecreasing in $\theta$.[47]

> **[Note 47]**　For a discussion of how the analysis changes when this assumption is not satisfied, see Fudenberg and Tirole (1991).

The agent's Bernoulli utility function when his type is $\theta$ is $u_1(e,t_1,\theta)=t_1+\theta g(e)$, where $g(\cdot)$ is a differentiable function with $g(0)=0$, $g(e)>0$ for $e>0$, $g'(0)=0$, $g'(e)>0$ for $e>0$, and $g''(\cdot)>0$; that is, $\theta g(e)$ represents the agent's disutility of effort (recall that $\theta<0$), with higher effort levels leading to an increasing level of disutility to the agent. Note that a larger (i.e., less negative) level of $\theta$ lowers, at any level of $e$, both the agent's total level of disutility and his marginal disutility from any increase in $e$. As noted above, we suppose that the agent must be guaranteed an expected utility level of at least $\bar u$ for each possible type he may have.

The principal (individual 0) has no private information. His Bernoulli utility function is $u_0(e,t_0)=v(e)+t_0$, where $t_0$ is his net transfer and $v(\cdot)$ is a differentiable function satisfying $v'(\cdot)>0$ and $v''(\cdot)<0$.

A contract between the principal and the agent can be viewed as specifying a mechanism in the sense we have used throughout this chapter. By the revelation principle for Bayesian Nash equilibrium (Proposition 23.D.1), the equilibrium outcome induced by such a contract, formally a social choice function that maps each possible agent type into effort and transfer levels, can always be duplicated using a direct revelation mechanism that induces truth telling. Thus, the principal can confine his search for an optimal contract to the set of Bayesian incentive compatible social choice functions $f(\cdot)=(e(\cdot),t_0(\cdot),t_1(\cdot))$ that give the agent an expected utility of at least $\bar u$ for every possible value of $\theta$. In what follows, we shall (without loss of generality) restrict attention in our search for the principal's optimal contract to contracts that have $t_0(\theta)=-t_1(\theta)$ for all $\theta$ (i.e., that involve no waste of numeraire).

The principal's problem can therefore be stated as

$$
\begin{aligned}
\mathrm{Max}_{f(\cdot)=(e(\cdot),t_1(\cdot))}&\quad E[v(e(\theta))-t_1(\theta)]\\
\text{s.t. }& f(\cdot)\text{ is Bayesian incentive compatible and}\\
&\quad\text{individually rational.}
\end{aligned}
$$

The present model falls into the class of models with linear utility studied in Section 23.D [specifically, in the notation of Proposition 23.D.2, $k=e$, $v_1(k)=g(e)$, and $\bar v_1(\theta)=g(e(\theta))$ here]. Letting $U_1(\theta)=t_1(\theta)+\theta g(e(\theta))$ denote the agent's utility if his type is $\theta$ and he tells the truth, Proposition 23.D.2 can be used to restate the principal's problem in terms of choosing the functions $e(\cdot)$ and $U_1(\cdot)$ to solve

$$
\begin{aligned}
&\mathrm{Max}_{e(\cdot),U_1(\cdot)}\quad E[v(e(\theta))+\theta g(e(\theta))-U_1(\theta)]\\
&\text{s.t.}\quad \text{(i) } e(\cdot)\text{ is nondecreasing}\\
&\phantom{\text{s.t.}\quad}\text{(ii) } U_1(\theta)=U_1(\underline\theta)+\int_{\underline\theta}^{\theta}g(e(s))\,ds\text{ for all }\theta\\
&\phantom{\text{s.t.}\quad}\text{(iii) } U_1(\theta)\ge \bar u\text{ for all }\theta.
\end{aligned}
\qquad \tag{23.F.3}
$$

Constraints (i) and (ii) are the necessary and sufficient conditions for the principal's contract to be Bayesian incentive compatible, adapted from Proposition 23.D.2 [constraint (i) follows because $g(\cdot)$ is increasing in $e$], while constraint (iii) is the agent's individual rationality constraint.

Note first that if constraint (ii) is satisfied, then constraint (iii) will be satisfied if and only if $U_1(\underline\theta)\ge\bar u$. As a result, we can replace constraint (iii) with

$$
(\text{iii}')\quad U_1(\underline\theta)\ge \bar u.
$$

Next, substituting for $U_1(\theta)$ in the objective function from constraint (ii), and then integrating by parts in a fashion similar to the steps leading to (23.D.14), problem (23.F.3) can be restated as

$$
\begin{aligned}
&\mathrm{Max}_{e(\cdot),U_1(\underline\theta)}\quad \left[\int_{\underline\theta}^{\bar\theta}\left\{v(e(\theta))+g(e(\theta))\left(\theta-\frac{1-\Phi(\theta)}{\phi(\theta)}\right)\right\}\phi(\theta)\,d\theta\right]-U_1(\underline\theta)\\
&\text{s.t.}\quad \text{(i) } e(\cdot)\text{ is nondecreasing}\\
&\phantom{\text{s.t.}\quad}\text{(iii}'\text{) } U_1(\underline\theta)\ge \bar u.
\end{aligned}
\qquad \tag{23.F.4}
$$

It is now immediate from (23.F.4) that in any solution we must in fact have $U_1(\underline\theta)=\bar u$. Thus, we can write the principal's problem as one of choosing $e(\cdot)$ to solve

$$
\begin{aligned}
&\mathrm{Max}_{e(\cdot)}\quad \left[\int_{\underline\theta}^{\bar\theta}\left\{v(e(\theta))+g(e(\theta))\left(\theta-\frac{1-\Phi(\theta)}{\phi(\theta)}\right)\right\}\phi(\theta)\,d\theta\right]-\bar u\\
&\text{s.t.}\quad \text{(i) } e(\cdot)\text{ is nondecreasing.}
\end{aligned}
\qquad \tag{23.F.5}
$$

Suppose for the moment that we can ignore constraint (i). Then the optimal function $e(\cdot)$ must satisfy the first-order condition[48]

> **[Note 48]**　It can be shown that under our assumptions, the optimal contract is interior, that is, has $e(\theta)>0$ for (almost) all $\theta$.

$$
v'(e(\theta))+g'(e(\theta))\left(\theta-\frac{1-\Phi(\theta)}{\phi(\theta)}\right)=0\qquad\text{for all }\theta. \tag{23.F.6}
$$

But note that, under our assumption that $[\theta-((1-\Phi(\theta))/\phi(\theta))]$ is nondecreasing in $\theta$, the implicit function theorem applied to (23.F.6) tells us that any solution $e(\cdot)$ to this relaxed problem must in fact be nondecreasing. Thus, (23.F.6) characterizes the solution to the principal's actual problem (see Section M.K of the Mathematical Appendix). The optimal $U_1(\cdot)$ [and, hence, $t_1(\cdot)$] is then calculated from constraint (ii) of (23.F.3) using this optimal $e(\cdot)$ and the fact that $U_1(\underline\theta)=\bar u$.

It is interesting to compare this solution with the optimal contract for the case in which the agent's type is observable. This contract solves

$$
\begin{aligned}
&\mathrm{Max}_{e(\cdot),t_1(\cdot)}\quad E[v(e(\theta))-t_1(\theta)]\\
&\text{s.t.}\quad t_1(\theta)+\theta g(e(\theta))\ge \bar u\text{ for all }\theta.
\end{aligned}
$$

Hence, the optimal task level in this complete information contract is the level $e^*(\theta)$ that satisfies, for all $\theta$,

$$
v'(e^*(\theta))+g'(e^*(\theta))\theta=0.
$$

Note that $e^*(\theta)$ is the level that arises in any ex post (classically) efficient social choice function. In contrast, the principal's optimal $e(\cdot)$ when $\theta$ is private information is such that

$$
v'(e(\theta))+g'(e(\theta))\theta
\begin{cases}
>0 & \text{at all }\theta<\bar\theta,\\
=0 & \text{at }\theta=\bar\theta.
\end{cases}
$$

We see then that $e(\theta)<e^*(\theta)$ for all $\theta<\bar\theta$, and $e(\bar\theta)=e^*(\bar\theta)$. This is a version of the same result that we saw for the two-type case in Section 14.C. In the optimal contract, the type of agent with the lowest disutility from effort (here type $\bar\theta$; in Section 14.C, type $\theta_H$) takes an ex post efficient action, while all other types have their effort levels distorted downward. The reason is also the same: doing so helps reduce the amount the agent's utility exceeds his reservation utility for types $\theta>\underline\theta$ (his so-called *information rents*). To see this point heuristically, suppose that starting with some function $e(\cdot)$ we lower $e(\hat\theta)$ by an amount $de<0$ for some type $\hat\theta\in(\underline\theta,\bar\theta)$ and lower this type's transfer to keep his utility unchanged.[49] The decrease in the transfer paid to type $\hat\theta$ is $\hat\theta g'(e(\hat\theta))\,de$, while the direct effect on the principal is $v'(e(\hat\theta))\,de$. At the same time, according to constraint (ii), this change in $e(\hat\theta)$ lowers the utility level, and hence the transfer, that must be given to all types $\theta>\hat\theta$ by exactly $g'(e(\hat\theta))\,de$. The expected value of this reduction in the transfers paid to these types is $-(1-\Phi(\hat\theta))g'(e(\hat\theta))\,de$. If the original $e(\cdot)$ is an optimum, the sum of the first two changes in the principal's profits (those for type $\hat\theta$) weighted by the density of type $\hat\theta$, $[v'(e(\hat\theta))+\hat\theta g'(e(\hat\theta))]\phi(\hat\theta)\,de$, plus the reduction in payments to types $\theta>\hat\theta$, $-(1-\Phi(\hat\theta))g'(e(\hat\theta))\,de$, must equal zero. This gives exactly (23.F.6). ■

> **[Note 49]**　We say “heuristically” because to do this rigorously we need to perform this reduction in $e$ over an interval of types and then take limits.

**Example 23.F.2:** *Optimal Auctions.* We consider again the auction setting introduced in Example 23.B.4. Here we determine the optimal auction for the seller of an indivisible object (agent 0) when there are $I$ buyers, indexed by $i=1,\dots,I$. Each buyer has a Bernoulli utility function $\theta_i y_i(\theta)+t_i(\theta)$, where $y_i(\theta)$ is the probability that agent $i$ gets the good when the agents' types are $\theta=(\theta_1,\dots,\theta_I)$. In addition, each buyer $i$'s type is independently drawn according to the distribution function $\Phi_i(\cdot)$ on $[\underline\theta_i,\bar\theta_i]\subset\mathbb{R}$ with $\underline\theta_i\ne\bar\theta_i$ and associated density $\phi_i(\cdot)$ that is strictly positive on $[\underline\theta_i,\bar\theta_i]$. We assume also that, for $i=1,\dots,I$,

$$
\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}
$$

is nondecreasing in $\theta_i$.[50]

> **[Note 50]**　For a discussion of the case in which this assumption is not met, see Myerson (1981).

A social choice function in this environment is a function $f(\cdot)=(y_0(\cdot),\dots,y_I(\cdot),t_0(\cdot),\dots,t_I(\cdot))$ having the properties that, for all $\theta\in\Theta$, $y_i(\theta)\in[0,1]$ for all $i$, $\sum_{i\ne 0}y_i(\theta)=1-y_0(\theta)$, and $t_0(\theta)=-\sum_{i\ne 0}t_i(\theta)$.[51] The seller wishes to choose the Bayesian incentive compatible social choice function that maximizes his expected revenue $E_\theta[t_0(\theta)]=-E_\theta[\sum_{i\ne 0}t_i(\theta)]$ but faces the interim individual rationality constraints that $U_i(\theta_i)=\theta_i\bar y_i(\theta_i)+\bar t_i(\theta_i)\ge 0$ for all $\theta_i$ and $i\ne 0$ [as in Section 23.D, $\bar y_i(\theta_i)$ and $\bar t_i(\theta_i)$ are agent $i$'s probability of getting the good and expected transfer conditional on announcing his type to be $\theta_i$] because buyers are always free not to participate. The seller's optimal choice is therefore a particular element of the set of interim incentive efficient social choice functions.

> **[Note 51]**　Once again we restrict attention, without loss of generality, to social choice functions involving no waste of either the numeraire or the good (there is always an optimal social choice function for the seller with this form).

The seller's problem can be written as one of choosing functions $y_1(\cdot),\dots,y_I(\cdot)$ and $U_1(\cdot),\dots,U_I(\cdot)$ to solve

$$
\begin{aligned}
&\mathrm{Max}_{\{y_i(\cdot),U_i(\cdot)\}_{i=1}^{I}}\quad \sum_{i\ne 0}\int_{\underline\theta_i}^{\bar\theta_i}\left[\bar y_i(\theta_i)\theta_i-U_i(\theta_i)\right]\phi_i(\theta_i)\,d\theta_i\\
&\text{s.t.}\quad \text{(i) } \bar y_i(\cdot)\text{ is nondecreasing for all } i\ne 0.\\
&\phantom{\text{s.t.}\quad}\text{(ii) For all }\theta: y_i(\theta)\in[0,1]\text{ for all } i\ne 0,\ \sum_{i\ne 0}y_i(\theta)\le 1.\\
&\phantom{\text{s.t.}\quad}\text{(iii) } U_i(\theta_i)=U_i(\underline\theta_i)+\int_{\underline\theta_i}^{\theta_i}\bar y_i(s)\,ds\text{ for all } i\ne 0\text{ and }\theta_i.\\
&\phantom{\text{s.t.}\quad}\text{(iv) } U_i(\theta_i)\ge 0\text{ for all } i\ne 0\text{ and }\theta_i.
\end{aligned}
\qquad \tag{23.F.7}
$$

We note first that if constraint (iii) is satisfied then constraint (iv) will be satisfied if and only if $U_i(\underline\theta_i)\ge 0$ for all $i\ne 0$. As a result, we can replace constraint (iv) with

$$
(\text{iv}')\quad U_i(\underline\theta_i)\ge 0\text{ for all } i\ne 0\text{ and }\theta_i.
$$

Next, substituting into the objective function for $U_i(\theta_i)$ using constraint (iii), and following the same steps that led to (23.D.16), the seller's problem can be written as one of choosing the $y_i(\cdot)$ functions and the values $U_1(\underline\theta_1),\dots,U_I(\underline\theta_I)$ to maximize

$$
\int_{\underline\theta_1}^{\bar\theta_1}\cdots\int_{\underline\theta_I}^{\bar\theta_I}\left[\sum_{i=1}^{I}y_i(\theta_1,\dots,\theta_I)\left(\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}\right)\right]\left[\prod_{i=1}^{I}\phi_i(\theta_i)\right]d\theta_I\cdots d\theta_1-\sum_{i=1}^{I}U_i(\underline\theta_i)
$$

subject to constraints (i), (ii), and (iv′). It is evident that the solution must have $U_i(\underline\theta_i)=0$ for all $i=1,\dots,I$. Hence, the seller's problem reduces to choosing functions $y_1(\cdot),\dots,y_I(\cdot)$ to maximize

$$
\int_{\underline\theta_1}^{\bar\theta_1}\cdots\int_{\underline\theta_I}^{\bar\theta_I}\left[\sum_{i=1}^{I}y_i(\theta_1,\dots,\theta_I)\left(\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}\right)\right]\left[\prod_{i=1}^{I}\phi_i(\theta_i)\right]d\theta_I\cdots d\theta_1
\qquad \tag{23.F.8}
$$

subject to constraints (i) and (ii).

Let us ignore constraint (i) for the moment. Define

$$
J_i(\theta_i)=\theta_i-\frac{1-\Phi_i(\theta_i)}{\phi_i(\theta_i)}.
$$

Then inspection of (23.F.8) indicates that $y_1(\cdot),\dots,y_I(\cdot)$ is a solution to this relaxed problem if and only if for all $i=1,\dots,I$ we have

$$
\begin{aligned}
&y_i(\theta)=1\quad\text{if } J_i(\theta_i)>\mathrm{Max}\left\{0,\mathrm{Max}_{h\ne i}J_h(\theta_h)\right\}\\
\text{and}\quad
&y_i(\theta)=0\quad\text{if } J_i(\theta_i)<\mathrm{Max}\left\{0,\mathrm{Max}_{h\ne i}J_h(\theta_h)\right\}.
\end{aligned}
\qquad \tag{23.F.9}
$$

[Note that $J_i(\theta_i)=\mathrm{Max}\{0,\mathrm{Max}_{h\ne i}J_h(\theta_h)\}$ is a zero probability event.] But, given our assumption that $J_i(\cdot)$ is nondecreasing in $\theta_i$, (23.F.9) implies that $y_i(\cdot)$ is nondecreasing in $\theta_i$, which in turn implies that $\bar y_i(\cdot)$ is nondecreasing. Thus, the solution to this relaxed problem actually satisfies constraint (i), and so is a solution to the seller's overall problem (see Section M.K of the Mathematical Appendix). The optimal transfer functions can then be set as $t_i(\theta)=U_i(\theta_i)-\theta_i\bar y_i(\theta_i)$, where $U_i(\underline\theta_i)$ is calculated from constraint (iii).

A few things should be noted about (23.F.9). First, observe that when the various agents have differing distribution functions $\Phi_i(\cdot)$, the agent $i$ who has the largest value of $J_i(\theta_i)$ is *not* necessarily the same as the agent who has the highest valuation for the object. Thus, the seller's optimal auction need not be ex post (classically) efficient.

Second, in the case of *symmetric* bidders in which $\underline\theta_i=\underline\theta$ and $J_i(\cdot)=J(\cdot)$ for $i=1,\dots,I$, when $\underline\theta>0$ is large enough so that $J(\underline\theta)>0$, the optimal auction always gives the object to the bidder with the highest valuation and also leaves each bidder with an expected utility of zero when his valuation attains its lowest possible value. We can therefore conclude, using the revenue equivalence theorem (Proposition 23.D.3), that the first-price and second-price sealed-bid auctions are both optimal in this case.

Third, the optimal auction has a nice interpretation in terms of monopoly pricing. Consider, for example, the case in which $I=1$ and $\underline\theta_1=0$. Then conditions (23.F.9) tell us that the optimal auction gives the object to the buyer (agent 1) if and only if $J_1(\theta_1)=[\theta_1-((1-\Phi_1(\theta_1))/\phi_1(\theta_1))]>0$. Suppose we think instead of the seller in this circumstance simply naming a price $p$ and letting the buyer then decide whether to buy at this price. The seller's expected revenue from this scheme is $p(1-\Phi_1(p))$, and so the first-order condition for his optimal posted price, say $p^*$, is $(1-\Phi_1(p^*))-p^*\phi_1(p^*)=0$, or equivalently, $J_1(p^*)=0$. Since $J_1(\cdot)$ is nondecreasing, we see that with this optimal posted price policy a buyer of type $\theta_1$ gets the good with probability 1 if $J_1(\theta_1)>0$, and with probability 0 if $J_1(\theta_1)<0$, exactly as in the optimal auction derived above. Indeed, given the revenue equivalence theorem we can conclude that in this case this simple posted price scheme is an optimal mechanism for the seller. [For more on the monopoly interpretation of optimal auctions, see Exercise 23.F.5 and Bulow and Roberts (1989).] ■

Throughout the chapter, we have restricted attention to “private values” settings in which agents' utilities depend only on their own types. In a number of settings of economic interest, however, an agent $i$'s utility depends not only on his own type, $\theta_i$, but also on the types of other agents, $\theta_{-i}$. That is, agent $i$'s Bernoulli utility function may take the form $u_i(x,\theta)$ rather than $u_i(x,\theta_i)$, where $\theta=(\theta_i,\theta_{-i})$. Fortunately, all of the concepts of implementation for Bayesian Nash equilibrium that we have studied in Sections 23.D to 23.F extend readily to this case. For example, we can say that the social choice function $f:\Theta\to X$ is Bayesian incentive compatible if for all $i$ and all $\theta_i\in\Theta_i$,

$$
E_{\theta_{-i}}\left[u_i(f(\theta_i,\theta_{-i}),\theta)|\theta_i\right]\ge E_{\theta_{-i}}\left[u_i(f(\hat\theta_i,\theta_{-i}),\theta)|\theta_i\right] \tag{23.F.10}
$$

for all $\hat\theta_i\in\Theta_i$. Our third and last example, which studies a simple bilateral trade setting with adverse selection (see Section 13.B for more on adverse selection), falls within this class of models. Another difference from the analysis of Examples 23.F.1 and 23.F.2 is that here we shall characterize the *entire sets* of both ex ante and interim incentive efficient social choice functions.

**Example 23.F.3:** *Bilateral Trade with Adverse Selection* [from Myerson (1991)]. Consider a bilateral trade setting in which there is a seller (agent 1) and a potential buyer (agent 2) of one unit of an indivisible private good. The good may be of high quality or low quality, but only the seller observes which is the case. To model this, we let the seller have two possible types, so that $\Theta_1=\{\theta_L,\theta_H\}$, and we assume that $\mathrm{Prob}(\theta_H)=.2$. Both the buyer's and the seller's utilities from consumption of the good depend on the seller's type. In particular, letting $y$ denote the probability that the buyer receives the good, and letting $t$ denote the amount of any monetary transfer from the buyer to the seller, we suppose that[52]

$$
\begin{aligned}
u_1(y,t|\theta_L)&=t+20(1-y), & u_1(y,t|\theta_H)&=t+40(1-y),\\
u_2(y,t|\theta_L)&=30y-t, & u_2(y,t|\theta_H)&=50y-t.
\end{aligned}
\qquad \tag{23.F.11}
$$

> **[Note 52]**　We assume that there is no waste of either the good or the numeraire, so that the probability that either the buyer or the seller consumes the good is 1, and any transfer from the buyer goes to the seller.

A social choice function in this setting assigns a probability of trade and a transfer for each possible value of $\theta_1$, and so can be represented by a vector $(y_L,t_L,y_H,t_H)$. We suppose that trade is voluntary, and that as a result any feasible social choice function must satisfy interim individual rationality constraints for both the buyer and the seller. For the seller this means that, for each type he may have, his expected utility must be no less than his utility from refusing to participate and simply consuming the good. Hence, we must have

$$
t_L+20(1-y_L)\ge 20\qquad(\mathrm{IR}_{1L}) \tag{23.F.12}
$$

$$
t_H+40(1-y_H)\ge 40.\qquad(\mathrm{IR}_{1H}) \tag{23.F.13}
$$

For the buyer, on the other hand, interim individual rationality simply requires that he receive nonnegative expected utility from participation (recall that he does not observe $\theta_1$). Hence, we must have

$$
.2(50y_H-t_H)+.8(30y_L-t_L)\ge 0.\qquad(\mathrm{IR}_2) \tag{23.F.14}
$$

Note from (23.F.11) that if $\theta_1$ were publicly observable then, for each value of $\theta_1$, there would be gains from trade between the buyer and the seller. Because of this fact, any ex post (classically) efficient social choice function has $y_H=y_L=1$ (see Exercise 23.F.8).

Because $\theta_1$ is only privately observed, the set of feasible social choice functions is the incentive feasible set $F^*$, the set of Bayesian incentive compatible and (interim) individually rational social choice functions. In the present context, the social choice function $(y_L,t_L,y_H,t_H)$ is Bayesian incentive compatible if

$$
t_H+40(1-y_H)\ge t_L+40(1-y_L)\qquad(\mathrm{IC}_H) \tag{23.F.15}
$$

and

$$
t_L+20(1-y_L)\ge t_H+20(1-y_H).\qquad(\mathrm{IC}_L) \tag{23.F.16}
$$

Condition (23.F.15) requires that truth telling be an optimal strategy for the seller when his type is $\theta_H$; (23.F.16) is the condition for truth telling to be optimal when his type is $\theta_L$. Thus, $(y_L,t_L,y_H,t_H)$ is a feasible social choice function if and only if it satisfies the incentive compatibility constraints (23.F.15)–(23.F.16) and the interim individual rationality constraints (23.F.12)–(23.F.14).

These constraints imply that *any* feasible social choice function possesses the following three properties (Exercise 23.F.9 asks you to establish these points):

　(i) No feasible social choice function is ex post (classically) efficient.

　(ii) In any feasible social choice function, $y_H\le y_L$ and $t_H\le t_L$.

　(iii) In any feasible social choice function, the expected gains from trade for a low-quality seller are at least as large as the expected gains from trade for a high-quality seller, that is, $t_L-20y_L\ge t_H-40y_H$.

We now proceed to characterize the interim and ex ante incentive efficient social choice functions for this bilateral trade problem. To determine the interim incentive efficient social choice functions, we need to determine the $(y_L,t_L,y_H,t_H)$ that solve, for each possible choice of $\bar u_{1H}\ge 0$ and $\bar u_2\ge 0$, the following problem (we have simplified the incentive compatibility and individual rationality constraints by eliminating constants on both sides of the inequalities, and have removed a constant from the objective function as well[53]):

$$
\begin{aligned}
&\mathrm{Max}_{(y_L\in[0,1],\,t_L,\,y_H\in[0,1],\,t_H)}\quad t_L-20y_L\\
&\text{s.t.}\quad \text{(i) } t_H-40y_H\ge t_L-40y_L\\
&\phantom{\text{s.t.}\quad}\text{(ii) } t_L-20y_L\ge t_H-20y_H\\
&\phantom{\text{s.t.}\quad}\text{(iii) } t_H-40y_H\ge \bar u_{1H}\\
&\phantom{\text{s.t.}\quad}\text{(iv) } .2(50y_H-t_H)+.8(30y_L-t_L)\ge \bar u_2.
\end{aligned}
\qquad \tag{23.F.17}
$$

> **[Note 53]**　In essence, we have expressed all of these in terms of the agents' *gains from trade*.

Problem (23.F.17) characterizes interim incentive efficient social choice functions by maximizing the interim expected utility of the type $\theta_L$ seller subject to giving the type $\theta_H$ seller an interim expected utility of at least $\bar u_{1H}\ge 0$, giving the buyer an interim expected utility of $\bar u_2\ge 0$ (since the buyer acquires no private information, this is equivalent to giving him an ex ante expected utility of $\bar u_2$), and satisfying the seller's incentive compatibility constraints.

We now proceed to characterize the solution to problem (23.F.17) through a series of steps.

*Step 1: Any solution to problem (23.F.17) has $y_L=1$; that is, in any interim incentive efficient social choice function, trade is certain to occur when the good is of low quality.*

To see this, suppose that $(y_L^*,t_L^*,y_H^*,t_H^*)$ solves (23.F.17) but that $y_L^*<1$. Consider a change to social choice function $(\hat y_L,\hat t_L,\hat y_H,\hat t_H)=(y_L^*+\varepsilon,t_L^*+30\varepsilon,y_H^*,t_H^*)$ where $\varepsilon>0$. For a sufficiently small $\varepsilon>0$, this new social choice function satisfies all of the constraints of problem (23.F.17) (check this), and raises the value of the objective function—but this contradicts the optimality of $(y_L^*,t_L^*,y_H^*,t_H^*)$.

*Step 2: Any solution to problem (23.F.17) has $y_H<1$; that is, in any interim incentive efficient social choice function, trade does not occur with certainty when the good is of high quality.*

Given step 1, if a solution to (23.F.17), say $(y_L^*,t_L^*,y_H^*,t_H^*)$ has $y_H^*=1$, then $(y_L^*,t_L^*,y_H^*,t_H^*)$ is ex post (classically) efficient (i.e., it has $y_L^*=y_H^*=1$). But we have already noted above that no such social choice function is incentive feasible (i.e., is an element of $F^*$).

*Step 3: In any solution to (23.F.17), constraint (ii) is binding (i.e., holds with equality).*

Suppose that the social choice function $(y_L^*,t_L^*,y_H^*,t_H^*)$ is a solution to (23.F.17) in which constraint (ii) is not binding in the solution. Consider instead the social choice function $(\hat y_L,\hat t_L,\hat y_H,\hat t_H)=(y_L^*,t_L^*+\varepsilon,y_H^*+\varepsilon,t_H^*+45\varepsilon)$ for $\varepsilon>0$. For small enough $\varepsilon>0$, this alternative social choice function satisfies all of the constraints of problem (23.F.17) (note that it satisfies $\hat y_H<1$ because, by step 2, $y_H^*<1$; check the other constraints too). Moreover, it yields a larger value of the objective function of (23.F.17) than $(y_L^*,t_L^*,y_H^*,t_H^*)$—a contradiction. This establishes step 3.

*Step 4: If constraint (ii) binds and $y_L\ge y_H$, then constraint (i) is necessarily satisfied.*

If constraint (ii) binds then $t_H-t_L=20(y_H-y_L)$. If $y_L\ge y_H$ then this implies that $t_H-t_L\ge 40(y_H-y_L)$, or, equivalently, $t_H-40y_H\ge t_L-40y_L$. Hence, constraint (i) is satisfied.

Given steps 1 to 4, we can simplify problem (23.F.17). In particular, we see that $(y_L,t_L,y_H,t_H)$ is interim incentive efficient if and only if $y_L=1$ and $(t_L,y_H,t_H)$ solve

$$
\begin{aligned}
&\mathrm{Max}_{(t_L\in[0,1],\,y_H,\,t_H\in[0,1])}\quad t_L-20\\
&\text{s.t.}\quad \text{(ii}'\text{) } t_L-20=t_H-20y_H.\\
&\phantom{\text{s.t.}\quad}\text{(iii) } t_H-40y_H\ge \bar u_{1H}.\\
&\phantom{\text{s.t.}\quad}\text{(iv) } .2(50y_H-t_H)+.8(30-t_L)\ge \bar u_2.
\end{aligned}
\qquad \tag{23.F.18}
$$

Substituting from constraint (ii′) of problem (23.F.18) for $t_L$ in its objective function and in constraint (iv) we see that we can determine the optimal values of $(y_H,t_H)$ by solving

$$
\begin{aligned}
&\mathrm{Max}_{(y_H\in[0,1],\,t_H)}\quad t_H-20y_H\\
&\text{s.t.}\quad \text{(ii) } t_H-40y_H\ge \bar u_{1H}.\\
&\phantom{\text{s.t.}\quad}\text{(iv}'\text{) } 26y_H-t_H+8\ge \bar u_2.
\end{aligned}
\qquad \tag{23.F.19}
$$

The solution for a given pair of values of $\bar u_{1H}\ge 0$ and $\bar u_2\ge 0$ is depicted in Figure 23.F.1. The pairs $(y_H,t_H)$ that satisfy constraints (ii) and (iv′) of (23.F.19) lie in the shaded set. Also drawn are two level sets of the objective function $t_H-20y_H$. The optimal pair $(y_H,t_H)$ for these values of $\bar u_{1H}$ and $\bar u_2$ is the point labeled $(y_H^*,t_H^*)$. The corresponding values of $t_L$ and $y_L$ in this interim incentive efficient social choice function are then $y_L^*=1$ and $t_L^*=20+t_H^*-20y_H^*$.

![Figure 23.F.1](../images/chapter23/fig23F1-optimal-level-left.png)
*Figure 23.F.1 (left) The optimal level of $(y_H,t_H)$ in problem (23.F.19) for a given pair $(\bar u_H,\bar u_2)\ge 0$.*

![Figure 23.F.2](../images/chapter23/fig23F2-shaded-set-right.png)
*Figure 23.F.2 (right) The shaded set contains those pairs $(y_H,t_H)$ arising in interim incentive efficient social choice functions.*

The shaded set in Figure 23.F.2, $\{(y_H,t_H): y_H\in[0,1],\ t_H\ge 40y_H$, and $t_H\le 26y_H+8\}$, depicts *all* of the pairs $(y_H,t_H)$ that arise in interim incentive efficient social choice functions. These are determined by performing the analysis in Figure 23.F.1 for each possible pair $(\bar u_{1H},\bar u_2)\ge 0$ [a sample pair $(\hat y_H,\hat t_H)$ is also depicted in Figure 23.F.2]. Note that in any interim incentive efficient social choice function we have $y_H\le 4/7$. As above, for each pair $(\hat y_H,\hat t_H)$ in this set, we can determine an interim incentive efficient social choice function $(\hat y_L,\hat t_L,\hat y_H,\hat t_H)$ by setting $\hat y_L=1$ and $\hat t_L=20+\hat t_H-20\hat y_H$.

Now, out of this set of interim incentive efficient social choice functions, which are ex ante incentive efficient? (Recall that the set of ex ante incentive efficient social choice functions is a subset of the interim incentive efficient set. Note also that although we now employ an ex ante welfare criterion, the set of participation constraints defining $F^*$ continue to be the same interim participation constraints used above.) The buyer's and seller's ex ante expected utilities in an interim incentive efficient social choice function $(y_L,t_L,y_H,t_H)$ are

$$
U_1=.8\left(t_L+20(1-y_L)\right)+.2\left(t_H+40(1-y_H)\right)
$$

and

$$
U_2=.8(30y_L-t_L)+.2(50y_H-t_H).
$$

Since $y_L=1$ and $t_L=20+t_H-20y_H$ in any interim incentive efficient social choice function, these expected utilities can be written as functions of only $(y_H,t_H)$ as follows:

$$
U_1=24+t_H-24y_H,\qquad U_2=8+26y_H-t_H.
$$

In Figure 23.F.3, for an arbitrary point $(\hat y_H,\hat t_H)$ in set $\{(y_H,t_H): y_H\in[0,1],\ t_H\ge 40y_H$, and $t_H\le 26y_H+8\}$, the pairs $(y_H,t_H)$ in the shaded set raise the ex ante expected utilities of both the buyer and the seller. As can be seen from this figure, no pair $(y_H,t_H)$ that is not on the $t_H=40y_H$ boundary of the set $\{(y_H,t_H): y_H\in[0,1],\ t_H\ge 40y_H$, and $t_H\le 26y_H+8\}$ can be ex ante incentive efficient. Moreover, each pair $(y_H,t_H)$ on this boundary is part of an ex ante incentive efficient social choice function. The set of $(y_H,t_H)$ pairs in ex ante incentive efficient social choice functions

![Figure 23.F.3](../images/chapter23/fig23F3-ex-ante-set.png)
*Figure 23.F.3 The set of ex ante incentive efficient social choice functions corresponds to those interim incentive efficient social choice functions with $(y_H,t_H)$ lying in the heavily traced line segment.*

is therefore precisely the heavily traced line segment in Figure 23.F.3.[54] Notice that in every such social choice function the interim individual rationality constraint for a high-quality seller binds: the high-quality seller receives no gains from trade. ■

> **[Note 54]**　Note that $y_H\le 4/7<1$ in any ex ante incentive efficient social choice function. This may seem at odds with our conclusion in Section 13.B that the ex ante efficient outcome that gives firms zero expected profits has all workers accepting employment in a firm (the structure of the model in Section 13.B parallels that here). The difference is that in Section 13.B we did not impose any interim individual rationality constraints on the workers, effectively supposing that the government could compel workers to participate (pay any taxes, etc.). See Exercise 23.F.10.

## APPENDIX A: IMPLEMENTATION AND MULTIPLE EQUILIBRIA

The notion of implementation that we have employed throughout the chapter (e.g., in Definition 23.B.4) is weaker in one potentially important respect than what we might want: Although a mechanism $\Gamma$ may implement the social choice function $f(\cdot)$ in the sense of having *an* equilibrium whose outcomes coincide with $f(\cdot)$ for all $\theta\in\Theta$, there may be *other* equilibria of $\Gamma$ whose outcomes do *not* coincide with $f(\cdot)$. In essence, we have implicitly assumed that the agents will play the equilibrium that the mechanism designer wants if there is more than one.[55]

> **[Note 55]**　One possible argument for this assumption is that in a direct revelation mechanism that truthfully implements social choice function $f(\cdot)$, the truth-telling equilibrium may be focal (in the sense discussed in Section 8.D).

This suggests that if a mechanism designer wishes to be fully confident that the mechanism $\Gamma$ does indeed yield the outcomes associated with $f(\cdot)$, he might instead want to insist upon the stronger notion of implementation given in Definition 23.AA.1 (as in Definition 23.B.4, we are deliberately vague here about the equilibrium concept to be employed).

**Definition 23.AA.1:**　The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *strongly implements* social choice function $f:\Theta_1\times\cdots\times\Theta_I\to X$ if every equilibrium strategy profile $(s_1^{*}(\cdot),\ldots,s_I^{*}(\cdot))$ of the game induced by $\Gamma$ has the property that $g(s_1^{*}(\theta_1),\ldots,s_I^{*}(\theta_I))=f(\theta_1,\ldots,\theta_I)$ for all $(\theta_1,\ldots,\theta_I)$.[56]

> **[Note 56]**　The “strong” terminology is not standard; in the literature it is not uncommon, for example, to see the strong implementation concept simply referred to as “implementation.”

Let us consider first the implications of this stronger concept for implementation in dominant strategy equilibria. In Exercise 23.C.8 we have already seen a case where, in the direct revelation mechanism that truthfully implements a social choice function $f(\cdot)$ in dominant strategies, some player has more than one dominant strategy, and when he plays one of these dominant strategies the outcome in $f(\cdot)$ does not result (see also Exercises 23.AA.1 and 23.AA.2). Thus, with dominant strategy implementation we may have mechanisms that implement a social choice function $f(\cdot)$ but that do not strongly implement it.

Nevertheless, there are at least two reasons why the multiple equilibrium problem may not be too severe with dominant strategy implementation. First, whenever each agent's dominant strategy in a mechanism $\Gamma$ that implements $f(\cdot)$ is in fact a *strictly* dominant strategy (rather than just a weakly dominant one), mechanism $\Gamma$ also strongly implements $f(\cdot)$. This is always the case, for example, in any environment in which agents' preferences never involve indifference between any two elements of $X$. Second, when a player has two weakly dominant strategies, he is of necessity indifferent between them for any strategies than the other agents choose. Thus, to play the “right” equilibrium in this case, it is only necessary that each agent be willing to resolve his indifference in the way we desire.

In contrast, with Nash-based equilibrium concepts such as Bayesian Nash equilibrium, if mechanism $\Gamma$ has two equilibria, then in each equilibrium each player may have a strict preference for his equilibrium strategy given that the other agents are playing their respective equilibrium strategies. Having agents play the “right” equilibrium is then not just a matter of resolving indifference but rather of generating expectations that the desired equilibrium is the one that will occur. Example 23.AA.1 illustrates the problem.

**Example 23.AA.1:**　*Multiple Equilibria in the Expected Externality Mechanism.* Consider again the expected externality mechanism of Section 23.D. Suppose that we are in a setting with two agents ($I=2$) in which a decision must be made regarding a public project (see Example 23.B.3). The project may be either done ($k=1$) or not done ($k=0$). Each agent's valuation (net of funding the project) is either $\theta_L$ or $\theta_H$ (so $\Theta_i=\{\theta_L,\theta_H\}$ for $i=1,2$), where $\theta_H>0>\theta_L$ and $\theta_L+\theta_H>0$. The agents' valuations are statistically independent with $\mathrm{Prob}(\theta_i=\theta_L)=\lambda\in(0,1)$ for $i=1,2$.

In the expected externality mechanism, each agent $i$ announces his valuation and agent $i$'s transfer when the announced types are $(\theta_1,\theta_2)$ has the form $t_i(\theta_i,\theta_{-i})=E_{\tilde\theta_{-i}}[\tilde\theta_{-i}k^{*}(\theta_i,\tilde\theta_{-i})]+h_i(\theta_{-i})$, where $k^{*}(\theta_1,\theta_2)=0$ if $\theta_1=\theta_2=\theta_L$, and $k^{*}(\theta_1,\theta_2)=1$ otherwise.

As we saw in Section 23.D, in one Bayesian Nash equilibrium of this mechanism, truth telling is each agent's equilibrium strategy. But this truth-telling equilibrium is *not* the only Bayesian Nash equilibrium. In particular, there is an equilibrium in which both agents always claim that $\theta_H$ is their type. To see this, consider agent $i$'s optimal strategy if agent $-i$ will always announce $\theta_H$. Whichever announcement agent $i$ makes, the project is done. Thus, regardless of his actual type, agent $i$'s direct benefit (i.e., $\theta_i k^{*}(\theta_1,\theta_2)$) is not affected by his announcement (it is $\theta_L$ if he is of type $\theta_L$, and $\theta_H$ if he is of type $\theta_H$). It follows that agent $i$'s optimal strategy is to make an announcement that maximizes his expected transfer. Now, agent $i$'s expected transfer if he announces $\theta_H$ is $(\lambda\theta_L+(1-\lambda)\theta_H)+h_i(\theta_H)$, whereas if he announces $\theta_L$ his expected transfer is $(1-\lambda)\theta_H+h_i(\theta_H)$. Hence, agent $i$ will prefer to announce $\theta_H$ regardless of his type if agent $-i$ is doing the same. It follows that both agents always announcing $\theta_H$, and the project consequently always being done, constitutes a second Bayesian Nash equilibrium of this mechanism. $\blacksquare$

We shall not pursue here the characterization of social choice functions that can be strongly implemented in Bayesian Nash equilibria. A good source of further reading on this subject is Palfrey (1992). We also refer to Appendix B, where we discuss many of these issues for the special context of complete information environments.

There are, however, two important points about strong implementation that we wish to stress here. First, when trying to strongly implement a social choice function $f(\cdot)$, we *cannot* generally restrict attention to direct revelation mechanisms. The reason is that when we replace a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ with a direct revelation mechanism, as envisioned by the revelation principle, we may introduce new, undesirable equilibria. (See Exercises 23.C.8 and 23.AA.1 for an illustration.) Second, because a social choice function $f(\cdot)$ can be strongly implemented only if it can be implemented in the weaker sense studied in the text of the chapter, all of the necessary conditions for implementation that we have derived are *still* necessary for $f(\cdot)$ to be strongly implemented. Thus, for example, the conclusions of the Gibbard–Satterthwaite theorem (Proposition 23.C.3), the revenue equivalence theorem (Proposition 23.D.3), and the Myerson–Satterthwaite theorem (Proposition 23.E.1) all continue to be valid when we seek strong implementation.

Throughout the chapter we have restricted attention to single-valued social choice functions. It is sometimes natural, however, to consider social choice *correspondences* that can specify more than one acceptable alternative for a given profile of agent types. In this case, we would say that mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ strongly implements the social choice correspondence $f(\cdot)$ if every equilibrium $s^{*}(\cdot)$ of the game induced by $\Gamma$ has the property that $g(s^{*}(\theta))\in f(\theta)$, that is, if, for every $\theta$, all possible equilibrium outcomes are acceptable alternatives according to $f(\cdot)$.

## APPENDIX B: IMPLEMENTATION IN ENVIRONMENTS WITH COMPLETE INFORMATION

In this appendix we provide a brief discussion of implementation in complete information environments. An excellent source for further reading on this subject is the survey by Moore (1992) [see also Maskin (1985)].

In the complete information case we suppose that each agent will observe not only his own preference parameter $\theta_i$, but also the preference parameters $\theta_{-i}$ of all other agents. However, while the agents will observe each others' preference parameters, we suppose that no outsider does. Thus, despite the agents' abilities to observe $\theta$, there is still an implementation problem: Because no outsider (such as a court) will observe $\theta$, the agents cannot write an enforceable ex ante agreement saying that they will choose outcome $f(\theta)$ when agents' preferences are $\theta$. Rather, they can only agree to participate in some mechanism in which equilibrium play yields $f(\theta)$ if $\theta$ is realized.[57]

> **[Note 57]**　This type of setting is often natural in contracting problems, where it is frequently reasonable to suppose that the parties will come to know a lot about each other that is not verifiable by any outside enforcer of their contract.

Note that a complete information setting can be viewed as a special case of the general environment considered throughout this chapter, in which the probability density $\phi(\cdot)$ on $\Theta$ has the (degenerate) property that each agent's observation of his “type” is completely informative about the types of the other agents.[58]

> **[Note 58]**　Thus, we can think of the complete information environment as a case in which agents receive signals that are perfectly correlated. There are several ways to formalize this. Perhaps the simplest is to suppose that each agent $i$'s preference parameter is drawn from some set $\Theta_i$. An agent's *signal* (or *type*), which is now represented by $\bar\theta_i=(\theta_{i1},\ldots,\theta_{iI})\in\bar\Theta$, is a vector giving agent $i$'s observation of his and every other agent's preference parameters. Thus, the set of possible “types” for agent $i$ in the sense in which we have used this term throughout the chapter, is now $\bar\Theta_i=\bar\Theta$ for each $i=1,\ldots,I$. The probability density $\phi(\cdot)$ on the set of possible types $\bar\Theta_1\times\cdots\times\bar\Theta_I$ then satisfies the property that $\phi(\bar\theta_1,\ldots,\bar\theta_I)>0$ if and only if $\bar\theta_1=\cdots=\bar\theta_I$, and agent $i$'s Bernoulli utility function has the form $u_i(x,\bar\theta_i)=\bar u_i(x,\theta_{ii})$.

To begin, observe that the set of social choice functions that are dominant strategy implementable is unaffected by the presence of complete information because an agent's belief about the types of other agents does not affect his set of dominant strategies.[59] [Indeed, recall our comment in Section 23.C that if mechanism $\Gamma$ implements social choice function $f(\cdot)$ in dominant strategies, then it does so for *any* $\phi(\cdot)$.]

> **[Note 59]**　The same is true for strong implementation in dominant strategies.

This is *not* the case, however, for implementation in Nash-based equilibrium concepts, such as Bayesian Nash equilibrium. Recall that in complete information environments, the Bayesian Nash equilibrium concept reduces to our standard notion of Nash equilibrium. This motivates Definition 23.BB.1.

**Definition 23.BB.1:**　The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *implements the social choice function $f(\cdot)$ in Nash equilibrium* if, for each profile of the agents' preference parameters $\theta=(\theta_1,\ldots,\theta_I)\in\Theta$, there is a Nash equilibrium of the game induced by $\Gamma$, $s^{*}(\theta)=(s_1^{*}(\theta),\ldots,s_I^{*}(\theta))$, such that $g(s^{*}(\theta))=f(\theta)$. The mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ *strongly implements the social choice function $f(\cdot)$ in Nash equilibrium* if, for each profile of the agents' preference parameters $\theta=(\theta_1,\ldots,\theta_I)\in\Theta$, every Nash equilibrium of the game induced by $\Gamma$ results in outcome $f(\theta)$.

The first point to note about implementation in Nash equilibria is that if we are satisfied with the weaker notion of implementation that we have employed throughout the text of the chapter (as opposed to the strong implementation concept discussed in Appendix A), then *any* social choice function can be implemented in Nash equilibrium as long as $I\ge 3$. To see this, consider the following mechanism: each agent $i$ simultaneously announces a profile of types for each of the $I$ agents. If at least $I-1$ agents announce the same profile, say $\hat\theta$, then we select outcome $f(\hat\theta)$. Otherwise we select outcome $x_0\in X$ ($x_0$ is arbitrary). With this mechanism, for every profile $\theta$, there is a Nash equilibrium in which every agent announces $\theta$, and the resulting outcome is $f(\theta)$, because no agent can affect the outcome by unilaterally deviating.

Although this mechanism implements $f(\cdot)$ in Nash equilibrium, it is obviously not a very attractive mechanism [i.e., its implementation of $f(\cdot)$ is not very convincing] because there are so many other Nash equilibria that do not result in outcome $f(\theta)$ when the preference profile is $\theta$. Indeed, with this mechanism, given the profile of preference parameters $\theta$, there is a Nash equilibrium resulting in $x$ for every $x\in f(\Theta)=\{x\in X:$ there is a $\theta\in\Theta$ such that $f(\theta)=x\}$. We see then that for Nash implementation with $I\ge 3$, the *entire* problem of satisfactorily implementing a given social choice function revolves around the issue of successfully dealing with the multiple equilibrium problem discussed in Appendix A.

Given this observation, what social choice functions can we strongly implement in Nash equilibrium? The simple but powerful result in Proposition 23.BB.1 comes from Maskin's (1977) path-breaking paper on Nash implementation.

**Proposition 23.BB.1:**　If the social choice function $f(\cdot)$ can be strongly implemented in Nash equilibrium, then $f(\cdot)$ is monotonic.[60]

> **[Note 60]**　See Definition 23.C.5.

**Proof:**　Suppose that $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ strongly implements $f(\cdot)$. Then when the preference parameter profile is $\theta$, there is a Nash equilibrium resulting in outcome $f(\theta)$; that is, there is a strategy profile $s^{*}=(s_1^{*},\ldots,s_I^{*})$ having the properties that $g(s^{*})=f(\theta)$ and $g(\hat s_i,s_{-i}^{*})\in L_i(f(\theta),\theta_i)$ for all $\hat s_i\in S_i$ and all $i$.[61] Now suppose that $f(\cdot)$ is not monotonic. Then there exists another profile of preference parameters $\theta'\in\Theta$ such that $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta'_i)$ for all $i$, but $f(\theta')\ne f(\theta)$. But $s^{*}$ is also a Nash equilibrium under preference parameter profile $\theta'$, because $g(\hat s_i,s_{-i}^{*})\in L_i(f(\theta),\theta'_i)$ for all $\hat s_i\in S_i$ and all $i$. Hence, $\Gamma$ does not strongly implement $f(\cdot)$—a contradiction. $\blacksquare$

> **[Note 61]**　Recall that $L_i(x,\theta_i)\subset X$ is agent $i$'s lower contour set for outcome $x\in X$ when agent $i$'s preference parameter is $\theta_i$.

As an illustration of the restriction imposed by monotonicity, Proposition 23.BB.2 records one implication of this result.

**Proposition 23.BB.2:**　Suppose that $X$ is finite and contains at least three elements, that $\mathscr{R}_i=\mathscr{P}$ for all $i$, and that $f(\Theta)=X$. Then the social choice function $f(\cdot)$ is strongly implementable in Nash equilibrium if and only if it is dictatorial.

**Proof:**　To strongly implement a dictatorial social choice function in Nash equilibrium, we need only let the dictator choose an alternative from $X$. In the other direction, the result follows from steps 2 and 3 of the proof of the Gibbard–Satterthwaite theorem (Proposition 23.C.3). $\blacksquare$

One lesson to be learned from Propositions 23.BB.1 and 23.BB.2 is that dealing with the multiple equilibrium problem can potentially impose very significant restrictions on the set of implementable social choice functions.

Maskin (1977) also showed that, when $I>2$, monotonicity is *almost*, but not quite, a sufficient condition for strong implementation [we omit the proof; see Moore (1992) for a discussion of this and more recent results, including consideration of the case $I=2$]. Maskin's added condition, known as *no veto power*, requires that if $I-1$ agents all rank some alternative $x$ as their best alternative then $x=f(\theta)$.

**Proposition 23.BB.3:**　If $I\ge 3$, $f(\cdot)$ is monotonic, and $f(\cdot)$ satisfies no veto power, then $f(\cdot)$ is strongly implementable in Nash equilibrium.

No veto power should be thought of as a very weak additional requirement; indeed, in any setting in which there is a desirable and transferable private good, it is trivially satisfied: no two agents then ever have the same top-ranked alternative (each wants to get all of the available transferable private good). Thus, in these commonly studied environments, monotonicity of $f(\cdot)$ is a necessary and sufficient condition for $f(\cdot)$ to be strongly implementable in Nash equilibrium.

A multivalued social choice correspondence $f(\cdot)$ is said to be monotonic if whenever $x\in f(\theta)$ and $L_i(x,\theta_i)\subset L_i(x,\theta'_i)$ for all $i$ then $x\in f(\theta')$. The necessary and sufficient conditions for Nash implementation in Propositions 23.BB.1 and 23.BB.3 carry over to the multivalued case. [In fact, for Proposition 23.BB.3, Maskin's result actually establishes that there is a mechanism that has, for each preference profile $\theta$, a set of Nash equilibrium outcomes exactly equal to the set $f(\theta)$; this type of implementation of a social choice correspondence is commonly called *full implementation*.] It may be verified, for example, that if $f(\theta)$ is equal to the Pareto set for all $\theta$ (the set of all ex post efficient outcomes in $X$ given preference profile $\theta$), then $f(\cdot)$ is monotonic. Thus, in any setting with a transferable good, the Pareto set social choice correspondence is strongly implementable in Nash equilibrium.

*Implementation using Extensive Form Games: Subgame Perfect Implementation*

So far we have seen that the need to “knock out” undesirable equilibria (formalized through the notion of strong implementation) can significantly restrict the set of implementable social choice functions. This suggests the possibility that we may be more successful if we use instead a refinement of the Nash equilibrium concept. Indeed, recent work has shown that such refinements can be very powerful. Here we briefly illustrate how, by considering *dynamic* mechanisms and employing the equilibrium concepts for dynamic games discussed in Section 9.B, we can expand the set of strongly implementable social choice functions.

**Example 23.BB.1:**　*[Adapted from Moore and Repullo (1988)].* Consider a pure exchange economy (see Example 23.B.2) with two consumers in which each consumer has two possible individualistic preference relations: if $\theta_i=\theta_i^C$, then consumer $i$ has Cobb-Douglas preferences; if $\theta_i=\theta_i^L$, then consumer $i$ has Leontief preferences. These two possible preference relations for consumers 1 and 2 are depicted in Figure 23.BB.1.

Suppose that we wish to strongly implement the social choice function

$$
f(\theta)=\begin{cases}x^C & \text{if } \theta_1=\theta_1^C,\\ x^L & \text{if } \theta_1=\theta_1^L,\end{cases}
$$

where $x^C$ and $x^L$ are the allocations depicted in Figure 23.BB.1. Note that consumer 1 always prefers $x^C$ to $x^L$, and the reverse is true for consumer 2. By inspection of

![Figure 23.BB.1](../images/chapter23/fig23BB1-preferences-outcomes.png)
*Figure 23.BB.1 Preferences and outcomes in Example 23.BB.1.*

Figure 23.BB.1, we see that $f(\cdot)$ is not monotonic, because $L_i(x^C,\theta_i^C)\subset L_i(x^C,\theta_i^L)$ for $i=1,2$ but $f(\theta_1^L,\theta_2^L)\ne f(\theta_1^C,\theta_2^C)$. Hence, by Proposition 23.BB.1, $f(\cdot)$ cannot be strongly implemented in Nash equilibrium.

Suppose, instead, that we construct the following three-stage dynamic mechanism:

*Stage 1:*　Agent 1 announces either “L” or “C.” If he announces “L,” $x^L$ is immediately chosen. If he announces “C,” we go to stage 2.

*Stage 2:*　Agent 2 says either “agree” or “challenge.” If he says “agree,” then $x^C$ is immediately chosen. If he says “challenge,” then we go to stage 3.

*Stage 3:*　Agent 1 chooses between the allocations $y$ and $z$ depicted in Figure 23.BB.1.

It is straightforward to verify that, for each possible profile of preferences $\theta=(\theta_1,\theta_2)$, the unique subgame perfect Nash equilibrium of this dynamic game of perfect information results in outcome $f(\theta)$ (see Exercise 23.BB.1). Thus, $f(\cdot)$ *can* be strongly implemented if we consider dynamic mechanisms and take subgame perfect Nash equilibrium as the appropriate solution concept for the games induced by these mechanisms. $\blacksquare$

In fact, Moore and Repullo (1988) [see also Moore (1990)] show that the use of dynamic mechanisms and subgame perfection expands the set of strongly implementable social choice functions dramatically compared to the use of the Nash equilibrium concept. Even stronger results are possible with other refinements; see, for example, Palfrey and Srivastava (1991) for a study of strong implementation in undominated Nash equilibrium (i.e., Nash equilibria in which no agent is playing a weakly dominated strategy).[62]

> **[Note 62]**　Very positive results have also been obtained recently for implementation in iteratively undominated strategies; see, for example, Abreu and Matsushima (1994).

## REFERENCES

Abreu, D., and H. Matsushima. (1994). Exact implementation. *Journal of Economic Theory* **64**: 1–19.

Arrow, K. (1979). The property rights doctrine and demand revelation under incomplete information. In *Economics and Human Welfare*, edited by M. Boskin. New York: Academic Press.

Barberà, S., and B. Peleg. (1990). Strategy-proof voting schemes with continuous preferences. *Social Choice and Welfare* **7**: 31–38.

Baron, D., and R. B. Myerson. (1982). Regulating a monopolist with unknown costs. *Econometrica* **50**: 911–30.

Bulow, J., and J. Roberts. (1989). The simple economics of optimal auctions. *Journal of Political Economy* **97**: 1060–90.

Clarke, E. H. (1971). Multipart pricing of public goods. *Public Choice* **2**: 19–33.

Cramton, P., R. Gibbons, and P. Klemperer. (1987). Dissolving a partnership efficiently. *Econometrica* **55**: 615–32.

Dana, J. D., Jr., and K. Spier. (1994). Designing a private industry: Government auctions with endogenous market structure. *Journal of Public Economics* **53**: 127–47.

Dasgupta, P., P. Hammond, and E. Maskin. (1979). The implementation of social choice rules: Some general results on incentive compatibility. *Review of Economic Studies* **46**: 185–216.

d'Aspremont, C., and L. A. Gérard-Varet. (1979). Incentives and incomplete information. *Journal of Public Economics* **11**: 25–45.

Fudenberg, D., and J. Tirole. (1991). *Game Theory*. Cambridge, Mass.: MIT Press.

Gibbard, A. (1973). Manipulation of voting schemes. *Econometrica* **41**: 587–601.

Green, J. R., and J.-J. Laffont. (1977). Characterization of satisfactory mechanisms for the revelation of preferences for public goods. *Econometrica* **45**: 427–38.

Green, J. R., and J.-J. Laffont. (1979). *Incentives in Public Decision Making*. Amsterdam: North-Holland.

Gresik, T. A., and M. A. Satterthwaite. (1989). The rate at which a simple market becomes efficient as the number of traders increases: An asymptotic result for optimal trading mechanisms. *Journal of Economic Theory* **48**: 304–32.

Groves, T. (1973). Incentives in teams. *Econometrica* **41**: 617–31.

Holmstrom, B., and R. B. Myerson. (1983). Efficient and durable decision rules with incomplete information. *Econometrica* **51**: 1799–1819.

Hurwicz, L. (1972). On informationally decentralized systems. In *Decision and Organization*, edited by C. B. McGuire, and R. Radner. Amsterdam: North-Holland.

Laffont, J.-J., and E. Maskin. (1980). A differential approach to dominant strategy mechanisms. *Econometrica* **48**: 1507–20.

Maskin, E. (1977). Nash equilibrium and welfare optimality. MIT Working Paper.

Maskin, E. (1985). The theory of implementation in Nash equilibrium: A survey. In *Social Goals and Social Organization: Essays in Honor of Elisha Pazner*, edited by L. Hurwicz, D. Schmeidler, and H. Sonnenschein. Cambridge, U.K.: Cambridge University Press.

Maskin, E., and J. Riley. (1984). Monopoly with incomplete information. *Rand Journal of Economics* **15**: 171–96.

McAfee, R. P., and J. McMillan. (1987). Auctions and bidding. *Journal of Economic Literature* **25**: 699–738.

Milgrom, P. R. (1987). Auction theory. In *Advances in Economic Theory: Fifth World Congress*, edited by T. Bewley. Cambridge, U.K.: Cambridge University Press.

Mirrlees, J. (1971). An exploration in the theory of optimal income taxation. *Review of Economic Studies* **38**: 175–208.

Moore, J. (1992). Implementation, contracts, and renegotiation in environments with complete information. In *Advances in Economic Theory: Sixth World Congress*, vol. I, edited by J.-J. Laffont. Cambridge, U.K.: Cambridge University Press.

Moore, J., and R. Repullo. (1988). Subgame perfect implementation. *Econometrica* **56**: 1191–1220.

Myerson, R. B. (1979). Incentive compatibility and the bargaining problem. *Econometrica* **47**: 61–73.

Myerson, R. B. (1981). Optimal auction design. *Mathematics of Operation Research* **6**: 58–73.

Myerson, R. B. (1991). *Game Theory: Analysis of Conflict*. Cambridge, Mass.: Harvard University Press.

Myerson, R. B., and M. A. Satterthwaite. (1983). Efficient mechanisms for bilateral trading. *Journal of Economic Theory* **28**: 265–81.

Palfrey, T. R. (1992). Implementation in Bayesian equilibrium: The multiple equilibrium problem in mechanism design. In *Advances in Economic Theory: Sixth World Congress*, vol. I, edited by J.-J. Laffont. Cambridge, U.K.: Cambridge University Press.

Palfrey, T., and S. Srivastava. (1991). Nash implementation using undominated strategies. *Econometrica* **59**: 479–501.

Satterthwaite, M. A. (1975). Strategy-proofness and Arrow’s conditions: Existence and correspondence theorems for voting procedures and social welfare functions. *Journal of Economic Theory* **10**: 187–217.

Vickrey, W. (1961). Counterspeculation, auctions, and competitive sealed tenders. *Journal of Finance* **16**: 8–37.

## EXERCISES

**23.B.1**$^{\mathrm{A}}$　Consider the setting explored in Example 23.B.1, where $\mathscr{R}_1=\{\succcurlyeq_1(\bar\theta_1)\}$ and $\mathscr{R}_2=\{\succcurlyeq_2(\theta'_2),\succcurlyeq_2(\theta''_2)\}$. For each of the following social choice functions $f(\cdot)$, will agent 2 be willing to truthfully reveal his preferences?

　(a) $f(\bar\theta_1,\theta'_2)=y$, $f(\bar\theta_1,\theta''_2)=y$.

　(b) $f(\bar\theta_1,\theta'_2)=z$, $f(\bar\theta_1,\theta''_2)=x$.

　(c) $f(\bar\theta_1,\theta'_2)=z$, $f(\bar\theta_1,\theta''_2)=y$.

　(d) $f(\bar\theta_1,\theta'_2)=z$, $f(\bar\theta_1,\theta''_2)=z$.

　(e) $f(\bar\theta_1,\theta'_2)=y$, $f(\bar\theta_1,\theta''_2)=z$.

**23.B.2**$^{\mathrm{A}}$　Consider a bilateral trade setting (see Example 23.B.4) in which both the seller's (agent 1) and the buyer's (agent 2) types are drawn independently from the uniform distribution on $[0,1]$. Suppose that we try to implement the social choice function $f(\cdot)=(y_1(\cdot),y_2(\cdot),t_1(\cdot),t_2(\cdot))$ such that

$$
\begin{aligned}
y_1(\theta_1,\theta_2)&=1\ \text{if }\theta_1\ge\theta_2;\ =0\ \text{if }\theta_1<\theta_2.\\
y_2(\theta_1,\theta_2)&=1\ \text{if }\theta_2>\theta_1;\ =0\ \text{if }\theta_2\le\theta_1.\\
t_1(\theta_1,\theta_2)&=\tfrac12(\theta_1+\theta_2)y_2(\theta_1,\theta_2).\\
t_2(\theta_1,\theta_2)&=-\tfrac12(\theta_1+\theta_2)y_2(\theta_1,\theta_2).
\end{aligned}
$$

Suppose that the seller truthfully reveals his type for all $\theta_1\in[0,1]$. Will the buyer find it worthwhile to reveal his type? Interpret.

**23.B.3**$^{\mathrm{B}}$　Show that $b_i(\theta_i)=\theta_i$ for all $\theta_i\in[0,1]$ is a weakly dominant strategy for each agent $i$ in the second-price sealed-bid auction.

**23.B.4**$^{\mathrm{C}}$　Consider a bilateral trade setting (see Example 23.B.4) in which both the seller's and the buyer's types are drawn independently from the uniform distribution on $[0,1]$.

　(a) Consider the *double auction* mechanism in which the seller (agent 1) and buyer (agent 2) each submit a sealed bid, $b_i\ge 0$. If $b_1\ge b_2$, the seller keeps the good and no monetary transfer is made; while if $b_2>b_1$, the buyer gets the good and pays the seller the amount $\tfrac12(b_1+b_2)$. (The interpretation is that the seller's bid is his minimum acceptable price, while the buyer's is his maximum acceptable price; if trade occurs, the price splits the difference between these amounts.) Solve for a Bayesian Nash equilibrium of this game in which each agent $i$'s strategy takes the form $b_i(\theta_i)=\alpha_i+\beta_i\theta_i$. What social choice function does this equilibrium of this mechanism implement? Is it ex post efficient?

　(b) Show that the social choice function derived in (a) is incentive compatible; that is, that it can be truthfully implemented in Bayesian Nash equilibrium.

**23.C.1**$^{\mathrm{A}}$　Verify that if the preference reversal property [condition (23.C.6)] is satisfied for all $i$ and all $\theta'_i$, $\theta''_i$, and $\theta_{-i}$, then $f(\cdot)$ is truthfully implementable in dominant strategies.

**23.C.2**$^{\mathrm{B}}$　Show that, for any $I$, when $X$ contains two elements (say, $X=\{x_1,x_2\}$), then any majority voting social choice function [i.e., a social choice function that always chooses alternative $x_i$ if more agents prefer $x_i$ over $x_j$ than prefer $x_j$ over $x_i$ (it may select either $x_1$ or $x_2$ if the number of agents preferring $x_1$ over $x_2$ equals the number preferring $x_2$ over $x_1$)] is truthfully implementable in dominant strategies.

**23.C.3**$^{\mathrm{A}}$　Show that when $\mathscr{R}_i=\mathscr{P}$ for all $i$, any ex post efficient social choice function $f(\cdot)$ has $f(\Theta)=X$.

**23.C.4**$^{\mathrm{A}}$　Show that if $f:\Theta\to X$ is truthfully implementable in dominant strategies when the set of possible types is $\Theta_i$ for $i=1,\ldots,I$, then when each agent $i$'s set of possible types is $\hat\Theta_i\subseteq\Theta_i$ (for $i=1,\ldots,I$) the social choice function $\hat f:\hat\Theta\to X$ satisfying $\hat f(\theta)=f(\theta)$ for all $\theta\in\hat\Theta$ is truthfully implementable in dominant strategies.

**23.C.5**$^{\mathrm{C}}$　Show that in an environment with single-peaked preferences having the property that no two alternatives are indifferent (see Section 21.D) and an odd number of agents, the (unique) social choice function that always selects a Condorcet winner (see Section 21.D) is truthfully implementable in dominant strategies.

**23.C.6**$^{\mathrm{C}}$　The property of a social choice function identified in Proposition 23.C.2 is called *independent person-by-person monotonicity* (IPM) by Dasgupta, Hammond, and Maskin (1979). In this exercise, we investigate its relationship with the *monotonicity* property defined in Definition 23.C.5.

　(a) Show by means of an example that if $f(\cdot)$ satisfies IPM, it need not be monotonic (this can be done with a very simple example).

　(b) Show by means of an example that if $f(\cdot)$ is monotonic, it need not satisfy IPM.

　(c) Prove that if $f(\cdot)$ satisfies IPM, and if $\mathscr{R}_i\subset\mathscr{P}$ for all $i$, then $f(\cdot)$ is monotonic.

　(d) Prove that if $f(\cdot)$ is monotonic, and $\mathscr{R}_i=\mathscr{P}$ for all $i$, then $f(\cdot)$ satisfies IPM.

**23.C.7**$^{\mathrm{C}}$　A social welfare functional $F(\cdot)$ (see Section 21.C) satisfies the property of *nonnegative responsiveness* if for all $x,y\in X$, and for any two pairs of profiles of preferences for the $I$ agents $(\succcurlyeq_1,\ldots,\succcurlyeq_I)$ and $(\succcurlyeq'_1,\ldots,\succcurlyeq'_I)$ such that $x\succcurlyeq_i y\Rightarrow x\succcurlyeq'_i y$ and $x\succ_i y\Rightarrow x\succ'_i y$ for all $i$, we have

$$
x\,F(\succcurlyeq_1,\ldots,\succcurlyeq_I)\,y\Rightarrow x\,F(\succcurlyeq'_1,\ldots,\succcurlyeq'_I)\,y
$$

and

$$
x\,F_p(\succcurlyeq_1,\ldots,\succcurlyeq_I)\,y\Rightarrow x\,F_p(\succcurlyeq'_1,\ldots,\succcurlyeq'_I)\,y,
$$

where $x\,F_p(\cdot)\,y$ means “$x\,F(\cdot)\,y$ and not $y\,F(\cdot)\,x$.” Show that if the social choice function $f(\cdot)$ maximizes a social welfare functional $F(\cdot)$ satisfying nonnegative responsiveness [in the sense that for all $(\theta_1,\ldots,\theta_I)$ we have $f(\theta_1,\ldots,\theta_I)=\{x\in X: x\,F(\succcurlyeq_1(\theta_1),\ldots,\succcurlyeq_I(\theta_I))\,y$ for all $y\in X\}$], then $f(\cdot)$ is truthfully implementable in dominant strategies.

**23.C.8**$^{\mathrm{A}}$　Suppose that $I=2$, $X=\{a,b,c,d,e\}$, $\Theta_1=\{\theta'_1,\theta''_1\}$, and $\Theta_2=\{\theta'_2,\theta''_2\}$, and that the agents' possible preferences are ($a$–$b$ means that alternatives $a$ and $b$ are indifferent):

<!-- No table number or title printed in the source; the agents' possible preferences are set in four columns (Exercise 23.C.8; $a$–$b$ means $a$ and $b$ are indifferent). -->
![Preference orderings in Exercise 23.C.8](../images/chapter23/fig23C8-preference-ordering.png)

<!--
\caption{Preference orderings of the agents' possible types (Exercise 23.C.8; no table number or title in the source; $a$--$b$ means $a$ and $b$ are indifferent)}
\label{tab:23C8-preference-ordering}
\begin{tabular}{c c c c}
$\succcurlyeq_1(\theta'_1)$ & $\succcurlyeq_1(\theta''_1)$ & $\succcurlyeq_2(\theta'_2)$ & $\succcurlyeq_2(\theta''_2)$ \\
\hline
$a$--$b$ & $a$ & $a$--$b$ & $a$ \\
$c$ & $b$ & $c$ & $b$ \\
$d$ & $d$ & $d$ & $d$ \\
$e$ & $c$ & $e$ & $c$ \\
 & $e$ &  & $e$ \\
\end{tabular}
-->

Consider the social choice function

$$
f(\theta)=
\begin{cases}
b & \text{if }\theta=(\theta'_1,\theta'_2),\\
a & \text{otherwise}.
\end{cases}
$$

　(a) Is $f(\cdot)$ ex post efficient?

　(b) Does it satisfy the property identified in Proposition 23.C.2?

　(c) Examine the direct revelation mechanism that truthfully implements $f(\cdot)$. Is truth telling each agent's *unique* (weakly) dominant strategy? Show that if an agent chooses his untruthful (weakly) dominant strategy, then $f(\cdot)$ is not implemented.

**23.C.9**$^{\mathrm{C}}$　Suppose that $K=\mathbb{R}$, the $v_i(\cdot,\theta_i)$ functions are assumed to be twice continuously differentiable, $\theta_i$ is drawn from an interval $[\underline\theta_i,\bar\theta_i]$, $\partial^2 v_i(k,\theta_i)/\partial k^2<0$, and $\partial^2 v_i(k,\theta_i)/\partial k\partial\theta_i>0$. Show that the continuously differentiable social choice function $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is truthfully implementable in dominant strategies if and only if, for all $i=1,\ldots,I$,

$$
k(\theta)\ \text{is nondecreasing in }\theta_i
$$

and

$$
t_i(\theta_i,\theta_{-i})=t_i(\bar\theta_i,\theta_{-i})-\int_{\underline\theta_i}^{\theta_i}\frac{\partial v_i(k(s,\theta_{-i}),s)}{\partial k}\frac{\partial k(s,\theta_{-i})}{\partial s}\,ds.
$$

**23.C.10**$^{\mathrm{B}}$　(B. Holmstrom) Consider the quasilinear environment studied in Section 23.C. Let $k^*(\cdot)$ denote any project decision rule that satisfies (23.C.7). Also define the function $V^*(\theta)=\sum_i v_i(k^*(\theta),\theta_i)$.

　(a) Prove that there exists an ex post efficient social choice function [i.e., one that satisfies condition (23.C.7) *and* the budget balance condition (23.C.12)] that is truthfully implementable in dominant strategies if and only if the function $V^*(\cdot)$ can be written as $V^*(\theta)=\sum_i V_i(\theta_{-i})$ for some functions $V_1(\cdot),\ldots,V_I(\cdot)$ having the property that $V_i(\cdot)$ depends only on $\theta_{-i}$ for all $i$.

　(b) Use the result in part (a) to show that when $I=3$, $K=\mathbb{R}$, $\Theta_i=\mathbb{R}_+$ for all $i$, and $v_i(k,\theta_i)=\theta_i k-(\tfrac12)k^2$ for all $i$ an ex post efficient social choice function exists that is truthfully implementable in dominant strategies. (This result extends to any $I>2$.)

　(c) Now suppose that the $v_i(k,\theta_i)$ functions are such that $V^*(\cdot)$ is an $I$-times continuously differentiable function. Argue that a necessary condition for an ex post efficient social choice function to exist is that, at all $\theta$,

$$
\frac{\partial^I V^*(\theta)}{\partial\theta_1\cdots\partial\theta_I}=0.
$$

(In fact, this is a sufficient condition as well.)

　(d) Use the result in (c) to verify that, under the assumptions made in the small type discussion at the end of Section 23.C, when $I=2$ no ex post efficient social choice function is truthfully implementable in dominant strategies.

**23.C.11**$^{\mathrm{A}}$　Consider a quasilinear environment, but now suppose that each agent $i$ has a Bernoulli utility function of the form $u_i(v_i(k,\theta_i)+\bar m_i+t_i)$ with $u'_i(\cdot)>0$. That is, preferences over certain outcomes take a quasilinear form, but risk preferences are unrestricted. Verify that Proposition 23.C.4 is unaffected by this change.

**23.D.1**$^{\mathrm{B}}$　[Based on an example in Myerson (1991)] A buyer and a seller are bargaining over the sale of an indivisible good. The buyer's valuation is $\theta_b=10$. The seller's valuation takes one of two values: $\theta_s\in\{0,9\}$. Let $t$ be the period in which trade occurs ($t=1,2,\ldots$) and let $p$ be the price agreed. Both the buyer and the seller have discount factor $\delta<1$.

　(a) What is the set $X$ of alternatives in this setting?

　(b) Suppose that in a Bayesian Nash equilibrium of this bargaining process, trade occurs immediately when the seller's valuation is $0$ and the price agreed to when the seller has valuation $\theta_s$ is $(10+\theta_s)/2$. What is the earliest possible time at which trade can occur when the seller's valuation is $9$?

**23.D.2**$^{\mathrm{B}}$　Consider a bilateral trade setting in which each $\theta_i$ ($i=1,2$) is independently drawn from a uniform distribution on $[0,1]$.

　(a) Compute the transfer functions in the expected externality mechanism.

　(b) Verify that truth telling is a Bayesian Nash equilibrium.

**23.D.3**$^{\mathrm{A}}$　Reconsider the first-price and second-price sealed-bid auctions studied in Examples 23.B.5 and 23.B.6. Verify that the revenue equivalence theorem holds for the equilibria identified there.

**23.D.4**$^{\mathrm{C}}$　Consider a first-price sealed-bid auction with $I$ symmetric buyers. Each buyer's valuation is independently drawn from the interval $[\underline\theta,\bar\theta]$ according to the strictly positive density $\phi(\cdot)$.

　(a) Show that the buyer's equilibrium bid function is nondecreasing in his type.

　(b) Argue that in any symmetric equilibrium $(b^*(\cdot),\ldots,b^*(\cdot))$ there can be no interval of types $(\theta',\theta'')$, $\theta'\ne\theta''$, such that $b^*(\theta)$ is the same for all $\theta\in(\theta',\theta'')$. Conclude that $b^*(\cdot)$ must therefore be strictly increasing.

　(c) Argue, using the revenue equivalence theorem, that any symmetric equilibrium of such an auction must yield the seller the same expected revenue as in the (dominant strategy) equilibrium of the second-price sealed-bid auction.

**23.D.5**$^{\mathrm{C}}$　For the same assumptions as in Exercise 23.D.4, consider a sealed-bid *all-pay* auction in which every buyer submits a bid, the highest bidder receives the good, and *every* buyer pays the seller the amount of his bid *regardless of whether he wins*. Argue that any symmetric equilibrium of this auction also yields the seller the same expected revenue as the sealed-bid second-price auction. [*Hint:* Follow similar steps as in Exercise 23.D.4.]

**23.D.6**$^{\mathrm{C}}$　Suppose that $I$ symmetric individuals wish to acquire the single remaining ticket to a concert. The ticket office opens at 9 a.m. on Monday. Each individual must decide what time to go to get on line: the first individual to get on line will get the ticket. An individual who waits $t$ hours incurs a (monetary equivalent) disutility of $\beta t$. Suppose also that an individual showing up after the first one can go home immediately and so incurs no waiting cost. Individual $i$'s value of receiving the ticket is $\theta_i$, and each individual's $\theta_i$ is independently drawn from a uniform distribution on $[0,1]$. What is the expected value of the number of hours that the first individual in line will wait? [*Hint:* Note the analogy to a first-price sealed-bid auction and use the revenue equivalence theorem.] How does this vary when $\beta$ doubles? When $I$ doubles?

**23.E.1**$^{\mathrm{B}}$　Consider again a bilateral trade setting in which each $\theta_i$ ($i=1,2$) is independently drawn from a uniform distribution on $[0,1]$. Suppose now that by refusing to participate in the mechanism a seller with valuation $\theta_1$ receives expected utility $\theta_1$ (he simply consumes the good), whereas a buyer with valuation $\theta_2$ receives expected utility $0$ (he simply consumes his endowment of the numeraire, which we have normalized to equal $0$). Show that in the expected externality mechanism there is a type of buyer or seller who will strictly prefer not to participate.

**23.E.2**$^{\mathrm{A}}$　Argue that when the assumptions of Proposition 23.E.1 hold in the bilateral trade setting:

　(a) There is no social choice function $f(\cdot)$ that is dominant strategy incentive compatible and interim individually rational (i.e., that gives each agent $i$ nonnegative gains from participation conditional on his type $\theta_i$, for all $\theta_i$).

　(b) There is no social choice function $f(\cdot)$ that is Bayesian incentive compatible and ex post individually rational [i.e., that gives each agent nonnegative gains from participation for every pair of types $(\theta_1,\theta_2)$].

**23.E.3**$^{\mathrm{B}}$　Show by means of an example that when the buyer and seller in a bilateral trade setting both have a discrete set of possible valuations, social choice functions may exist that are Bayesian incentive compatible, ex post efficient, and individually rational. [*Hint:* It suffices to let each have two possible types.] Conclude that the assumption of a strictly positive density is required for the Myerson–Satterthwaite theorem.

**23.E.4**$^{\mathrm{B}}$　A seller ($i=1$) and a buyer ($i=2$) are bargaining over the sale of an indivisible good. Trade can occur at discrete periods $t=1,2,\ldots$. Both the buyer and the seller have discount factor $\delta<1$. The buyer's and seller's valuations are drawn independently with positive densities from $[\underline\theta_2,\bar\theta_2]$ and $[\underline\theta_1,\bar\theta_1]$, respectively. Assume that $(\underline\theta_2,\bar\theta_2)\cap(\underline\theta_1,\bar\theta_1)\ne\varnothing$. Note that in this setting ex post efficiency requires that trade occur in period 1 whenever $\theta_2>\theta_1$, and that trade not occur whenever $\theta_1>\theta_2$. Use the Myerson–Satterthwaite theorem to show that, in this setting with discounting, no voluntary trading process can achieve ex post efficiency.

**23.E.5**$^{\mathrm{B}}$　Suppose there is a *continuum* of buyers and sellers (with quasilinear preferences). Each seller initially has one unit of an indivisible good and each buyer initially has none. A seller's valuation for consumption of the good is $\theta_1\in[\underline\theta_1,\bar\theta_1]$, which is independently and identically drawn from distribution $\Phi_1(\cdot)$ with associated strictly positive density $\phi_1(\cdot)$. A buyer's valuation from consumption of the good is $\theta_2\in[\underline\theta_2,\bar\theta_2]$, which is independently and identically drawn from distribution $\Phi_2(\cdot)$ with associated strictly positive density $\phi_2(\cdot)$.

　(a) Characterize the trading rule in an ex post efficient social choice function. Which buyers and sellers end up with a unit of the good?

　(b) Exhibit a social choice function that has the trading rule you identified in (a), is Bayesian incentive compatible, and is individually rational. [*Hint:* Think of a “competitive” mechanism.] Conclude that the inefficiency identified in the Myerson–Satterthwaite theorem goes away as the number of buyers and sellers grows large. [For a formal examination showing that, with a finite number of traders, the efficiency loss goes to zero as the number of traders grows large, see Gresik and Satterthwaite (1989).]

**23.E.6**$^{\mathrm{B}}$　Consider a bilateral trading setting in which *both* agents initially own one unit of a good. Each agent $i$'s ($i=1,2$) valuation per unit consumed of the good is $\theta_i$. Assume that $\theta_i$ is independently drawn from a uniform distribution on $[0,1]$.

　(a) Characterize the trading rule in an ex post efficient social choice function.

　(b) Consider the following mechanism: Each agent submits a bid; the highest bidder buys the other agent's unit of the good and pays him the amount of his bid. Derive a symmetric Bayesian Nash equilibrium of this mechanism. [*Hint:* Look for one in which an agent's bid is a linear function of his type.]

　(c) What is the social choice function that is implemented by this mechanism? Verify that it is Bayesian incentive compatible. Is it ex post efficient? Is it individually rational [which here requires that $U_i(\theta_i)\ge\theta_i$ for all $\theta_i$ and $i=1,2$]? Intuitively, why is there a difference from the conclusion of the Myerson–Satterthwaite theorem? [See Cramton, Gibbons, and Klemperer (1987) for a formal analysis of these “partnership division” problems.]

**23.E.7**$^{\mathrm{B}}$　Consider a bilateral trade setting in which the buyer's and seller's valuations are drawn independently from the uniform distribution on $[0,1]$.

　(a) Show that if $f(\cdot)$ is a Bayesian incentive compatible and interim individually rational social choice function that is ex post efficient, the sum of the buyer's and seller's expected utilities under $f(\cdot)$ cannot be less than $5/6$.

　(b) Show that, in fact, there is no social choice function (whether Bayesian incentive compatible and interim individually rational or not) in which the sum of the buyer's and seller's expected utilities exceeds $2/3$.

**23.F.1**$^{\mathrm{C}}$　Consider the quasilinear setting studied in Sections 23.C and 23.D. Show that if the social choice function $f(\cdot)\in F^*$ is ex post classically efficient in $F_{IR}$ then it is both ex ante and interim incentive efficient in $F^*$. [From this fact, we see that if an ex post classically efficient social choice function can be implemented in a setting with privately observed types (i.e., if it is incentive feasible), then no other incentive feasible social choice function can welfare dominate it. Note, however, that there may be *other* ex ante or interim incentive efficient social choice functions that are not ex post efficient; for example, you can verify that in Example 23.F.1 there is an ex post classically efficient social choice function that is incentive feasible, but the particular interim incentive efficient social choice function derived in the example is not ex post efficient.]

**23.F.2**$^{\mathrm{B}}$　[Based on Maskin and Riley (1984)] A monopolist seller produces a good with constant returns to scale at a cost of $c>0$ per unit. The monopolist sells to a consumer whose preference for the product the monopolist cannot observe. A consumer of type $\theta>0$ derives a utility of $\theta v(x)-t$ when he consumes $x$ units of the monopolist's product and pays the monopolist a total of $t$ dollars for these units. Assume that $v'(\cdot)>0$ and $v''(\cdot)<0$. The set of possible consumer types is $[\underline\theta,\bar\theta]$ with $\bar\theta>\underline\theta>0$, and the distribution of types is $\Phi(\cdot)$, with an associated strictly positive density function $\phi(\cdot)>0$. Assume that $[\theta-((1-\Phi(\theta))/\phi(\theta))]$ is nondecreasing in $\theta$.

　Characterize the monopolist's optimal selling mechanism to this consumer, assuming that a consumer of type $\theta$ can always choose not to buy at all, thereby deriving a utility of $0$.

**23.F.3**$^{\mathrm{C}}$　An auction with a *reserve price* is an auction in which there is a minimum allowable bid. Suppose that in the auction setting of Example 23.F.2 the $I$ buyers are symmetric and that $\underline\theta=0$. Argue that a second-price sealed-bid auction with a reserve price is an optimal auction in this case. What is the optimal reserve price? Can you think of a modified second-price sealed-bid auction that is optimal in the general (nonsymmetric) case?

**23.F.4**$^{\mathrm{B}}$　Derive the optimal $y_i(\cdot)$ functions in the auction setting of Example 23.F.2 when the seller's valuation for the object is $\theta_0>0$.

**23.F.5**$^{\mathrm{B}}$　Suppose that a monopolist seller who has two potential buyers has a total of one divisible unit to sell; that is, production costs are zero up to one unit, and infinite beyond that. The demand function of buyer $i$ is the decreasing function $x_i(p)$ for $i=1,2$. The monopolist can name distinct prices for the two buyers.

　(a) Characterize the monopolist's optimal prices.

　(b) Relate your answer in (a) to the optimal auction derived in Example 23.F.2. [For more on this, see Bulow and Roberts (1989).]

**23.F.6**$^{\mathrm{C}}$　[Based on Baron and Myerson (1982)]. Consider the optimal regulatory scheme for a regulator of a monopolist who has known demand function $x(p)$, with $x'(p)<0$, and a privately observed constant marginal cost of production $\theta$. The regulator can set the monopolist's price and can make a transfer from or to the monopolist, so the set of outcomes is $X=\{(p,t): p>0$ and $t\in\mathbb{R}\}$. The regulator must guarantee the monopolist a nonnegative profit regardless of his production costs to prevent the monopolist from shutting down. The monopolist's marginal cost $\theta$ is drawn from $[\underline\theta,\bar\theta]$ with $\bar\theta>\underline\theta>0$ according to the distribution function $\Phi(\cdot)$, which has an associated strictly positive density function $\phi(\cdot)>0$. Assume that $\Phi(\theta)/\phi(\theta)$ is nondecreasing in $\theta$. Denote a type-$\theta$ monopolist's profit from outcome $(p,t)$ by $\pi(p,t,\theta)=(p-\theta)x(p)+t$.

　(a) Adapt the characterization in Proposition 23.D.2 to this application.

　(b) Suppose that the regulator wants to design a direct revelation regulatory scheme $(p(\cdot),t(\cdot))$ that maximizes the expected value of a weighted sum of consumer and producer surplus,

$$
\int_{p(\theta)}^{\infty}x(s)\,ds+\alpha\pi(p(\theta),t(\theta),\theta),
$$

where $\alpha<1$. Characterize the regulator's optimal regulatory scheme. What if $\alpha\ge 1$?

**23.F.7**$^{\mathrm{C}}$　[Based on Dana and Spier (1994)] Two firms, $j=1,2$, compete for the right to produce in a given market. A social planner designs an optimal auction of production rights to maximize the expected value of social welfare as measured by

$$
W=\sum_j \pi_j+S+(\lambda-1)\sum_j t_j,
$$

where $t_j$ denotes the transfer from firm $j$ to the planner, $S$ is consumer surplus, $\pi_j$ is the gross (pretransfer) profit of firm $j$, and $\lambda>1$ is the shadow cost of public funds. The auction specifies transfers for each of the firms and a market structure; that is, it either awards neither firm production rights, awards only one firm production rights (thereby making that firm an unregulated monopolist), or gives production rights to both firms (thereby making them compete as unregulated duopolists).

　Each firm $j$ privately observes its fixed cost of production $\theta_j$. The fixed cost levels $\theta_1$ and $\theta_2$ are independently distributed on $[\underline\theta,\bar\theta]$ with continuously differentiable density function $\phi(\cdot)$ and distribution function $\Phi(\cdot)$. Assume that $\Phi(\cdot)/\phi(\cdot)$ is increasing in $\theta$. The firms have common marginal cost $c<1$ and produce a homogeneous product for which the market inverse demand function is $p(x)=1-x$ (this is publicly known). If both firms are awarded production rights, they interact as Cournot competitors (see Section 12.C).

　Characterize the planner's optimal auction of production rights.

**23.F.8**$^{\mathrm{A}}$　Show that any ex post classically efficient social choice function in Example 23.F.3 has $y_L=y_H=1$.

**23.F.9**$^{\mathrm{B}}$　Show that in the model of Example 23.F.3:

　(a) No feasible social choice function is ex post efficient.

　(b) In any feasible social choice function, $y_H\le y_L$ and $t_H\le t_L$.

　(c) In any feasible social choice function, the expected gains from trade of a low-quality seller are at least as large as the expected gains from trade of a high-quality seller; that is, $t_L-20y_L\ge t_H-40y_H$.

**23.F.10**$^{\mathrm{B}}$　Characterize the sets of interim and ex ante incentive efficient social choice functions in the model of Example 23.F.3 when trade is not voluntary for the seller (but it is voluntary for the buyer).

**23.AA.1**$^{\mathrm{B}}$　Reconsider Exercise 23.C.8. Exhibit a mechanism $\Gamma=(S_1,\ldots,S_I,g(\cdot))$ that is not a direct revelation mechanism that truthfully implements $f(\cdot)$ in dominant strategies and for which each agent has a *unique* (weakly) dominant strategy.

**23.AA.2**$^{\mathrm{B}}$　Let $K=\{k_0,k_1,\ldots,k_N\}$ be the set of possible projects and suppose that, for each agent $i$, $\{v_i(\cdot,\theta_i): \theta_i\in\Theta_i\}=\mathscr{V}$, that is, that every possible valuation function from $K$ to $\mathbb{R}$ arises for some $\theta_i\in\Theta_i$. Do players in a Groves mechanism have a unique (weakly) dominant strategy? Consider instead a mechanism in which each agent $i$ is allowed to announce a *normalized* valuation function, that is, a function such that $v_i(k_0)=0$. Suppose that $k^*(\cdot)$ and the Groves transfers are calculated using these announcements. Does each agent have a unique (weakly) dominant strategy in this normalized Groves mechanism?

**23.BB.1**$^{\mathrm{A}}$　Consider the dynamic mechanism in Example 23.BB.1.

　(a) For each possible preference profile, write down its normal form and identify its Nash equilibria.

　(b) For each possible preference profile, identify this mechanism's subgame perfect Nash equilibria.

**23.BB.2**$^{\mathrm{B}}$　Is a social choice function that is implementable in dominant strategies necessarily implementable in Nash equilibrium? What if we are interested in strong implementation instead?

**23.BB.3**$^{\mathrm{C}}$　Consider a setting of public project choice (see Example 23.B.3) in which $K=\{0,1\}$. Let $\theta_i$ denote agent $i$'s benefit if the project is done (i.e., if $k=1$); normalize the value from $k=0$ to equal zero. Assume that $\Theta_i=\mathbb{R}$. In this setting, the only mechanisms that involve an ex post efficient project choice are Groves mechanisms. Let $k^*(\cdot)$ denote the project choice rule in such a mechanism. Also, suppose that $I\ge 3$. The transfers in a Groves mechanism are characterized by two properties:

　(i) if $k^*(\theta_i,\theta_{-i})=k^*(\theta'_i,\theta_{-i})$, then $t_i(\theta_i,\theta_{-i})=t_i(\theta'_i,\theta_{-i})$;

　(ii) if $k^*(\theta_i,\theta_{-i})=1$ and $k^*(\theta'_i,\theta_{-i})=0$, then $t_i(\theta_i,\theta_{-i})-t_i(\theta'_i,\theta_{-i})=\sum_{j\ne i}\theta_j$.

Which, if any, of these two properties must be satisfied by any Nash implementable social choice function that involves an ex post efficient project choice?
