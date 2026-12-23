---
title: "Chapter 22: Elements of Welfare Economics and Axiomatic Bargaining"
book: "Mas-Colell, Whinston & Green, Microeconomic Theory"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Microeconomic_Theory.pdf"
pdf_pages: "837-876"
printed_pages: "817-856"
transcribed: "2026-11-17"
---

# CHAPTER 22　Elements of Welfare Economics and Axiomatic Bargaining

## 22.A　Introduction

In this chapter, we continue our study of welfare economics. The main difference from Chapter 21 is that here the cardinal aspects of individual utility functions will be at center stage. Moreover, we will not eschew exploring the implications of assuming that utilities are interpersonally comparable.

In Section 22.B, we present the concept of the *utility possibility set*. We also emphasize the distinction between first-best and second-best welfare problems.

In Section 22.C, we first posit the existence of a policy maker, or social planner, endowed with coherent objectives in the form of a *social welfare function*. The role of policy consists, precisely, in the maximization of the social welfare function subject to the constraint represented by the utility possibility set. We then analyze a variety of practically useful examples. The section concludes with a brief discussion of the *compensation criterion*.

In Section 22.D, we probe the extent to which interpersonal comparisons of utility underlie the use of social welfare functions. We do this by analyzing the implications of axioms that postulate the invariance of social preferences to changes in the origins and units of individual utility functions. This section links naturally with Chapter 21 as, again, it relies on the concept of a social welfare functional and, through a different road, it takes us back to Arrow's impossibility theorem.

Sections 22.E and 22.F deal with a somewhat different topic: axiomatic bargaining theory. The aim is now to formulate and analyze reasonable criteria for dividing among several agents the *gains* (or *losses*) from a cooperative endeavor.

In Section 22.E, we study the simplest case: that in which either there is complete cooperation (with the possible outcomes of cooperation described by a utility possibility set) or the outcome is a given *threat point*. We present several solutions for this case, among them the classical *Nash bargaining solution*.

In Section 22.F, we restrict ourselves to the situation in which the utility is transferable among agents. We allow, however, for the possibility of cooperation among subgroups of agents. A classical solution is then the *Shapley value*, of which we give a brief account. We also provide an illustration of an interesting application of the Shapley value to a problem of allocating joint costs to individual projects.

## 22.B　Utility Possibility Sets

As a first step in the study of policy decision problems, this section is concerned with the description of the set of options available to a policy maker. The following section will consider the objectives of the policy maker.[1]

> **[Note 1]**　For general introductions to public economics, see Atkinson and Stiglitz (1980), Laffont (1988), and Starrett (1988). At a more advanced level, see Guesnerie (1995). Phelps (1973) contains a good compilation of basic articles emphasizing conceptual foundations.

The starting point of the analysis is a nonempty *set of alternatives* $X$ and a collection of $I$ agents. In contrast with Chapter 21, where we used preference relations, we will now assume that agents' tastes are given to us in the form of utility functions $u_i: X \rightarrow \mathbb{R}$. One may wonder what is the exact meaning of the utility values $u_i(x)$: Do they have cardinal or ordinal significance? Are they comparable across individuals? These questions will be considered in Section 22.D. For current purposes there is no need to answer them.

It is a traditional, and firm, principle of welfare economics that policy making should not be *paternalistic*. At a minimum, this means that alternatives that cannot be distinguished from the standpoint of agents' tastes should not be distinguished by the policy maker either. We are therefore led to the idea that only the agents' utility values for the different alternatives should matter and therefore that the relevant constraint set for the policy maker is the *utility possibility set* [introduced by Samuelson (1947)], which we now define.

**Definition 22.B.1:** The *utility possibility set* (UPS) is the set

$$
U=\{(u_1,\ldots,u_I)\in\mathbb{R}^I:u_1\le u_1(x),\ldots,u_I\le u_I(x)\ \text{for some}\ x\in X\}\subset\mathbb{R}^I.
$$

The *Pareto frontier* of $U$ is formed by the utility vectors $u=(u_1,\ldots,u_I)\in U$ for which there is no other $u'=(u_1',\ldots,u_I')\in U$ with $u_i'\ge u_i$ for every $i$ and $u_i'>u_i$ for some $i$.

To gain some insight into the characteristics of UPSs, and in particular, into the important distinction between *first-best* and *second-best* policy problems, we discuss some examples.

**Example 22.B.1:** *Exchange Economies.* Suppose that we focus on the exchange and production economies with $L$ commodities and $I$ consumers studied in Chapter 10 and in Part IV. The set of alternatives $X\subset\mathbb{R}^{LI}$ then stands for the set of feasible consumption allocations $x=(x_1,\ldots,x_I)$. The utility functions of the different consumers have the form $u_i(x)=u_i(x_i)$; that is, consumer $i$'s utility from an allocation depends only on her own consumption. In Exercise 22.B.1 you are asked to show that under standard conditions (including the concavity of the utility functions), the UPS of this economy is a convex set. In the particular case where the utility functions are quasilinear,[2] we saw in Section 10.D that the boundary of $U$ is a hyperplane. The general case and the quasilinear case are illustrated in Figures 22.B.1 and 22.B.2, respectively. ■

> **[Note 2]**　As usual, in this case we also neglect the nonnegativity constraints on numeraire.

![Figure 22.B.1 (left)](../images/chapter22/fig22B1-utility-possibility-set.png)
*Figure 22.B.1 (left) A utility possibility set.*

![Figure 22.B.2 (right)](../images/chapter22/fig22B2-transferable-utility.png)
*Figure 22.B.2 (right) A utility possibility set: transferable utility.*

Example 22.B.1 corresponds to a first-best situation. A *first-best problem* is one in which the constraints defining $X$ are only those imposed by technology and resources. The policy maker cannot produce from a void and, therefore, must respect these constraints, but otherwise she can appeal to any conceivable policy instrument. If, as is often the case, there are other restrictions on the usable instruments, we say that we have a *second-best problem*. The restrictions can be of many sorts: legal, institutional, or, more fundamentally, informational. The last type were amply illustrated in Chapters 13 and 14 (and will be seen again in Chapter 23). We should warn, however, that the conceptual distinction between first-best and second-best problems is not sharp. In a sense, adverse selection or agency restrictions are as primitive as technologies and endowments.

**Example 22.B.2:** *Ramsey Taxation.* Consider a quasilinear economy with three goods, of which the third is the numeraire. The numeraire good can be freely transferred across consumers (more formally, one of the policy instruments available to the policy maker is the lump-sum redistribution of wealth). The first two goods are produced from the numeraire at a constant marginal cost equal to 1. Consumers face market prices that are equal to marginal cost plus a commodity tax whose level is fixed by the policy maker. Tax proceeds are returned to the economy in lump-sum form. Finally, the amounts consumed are those determined by the demand functions of the different consumers.

We know from the second welfare theorem (Section 16.D) that any utility vector in the first-best UPS can be reached with the above instruments (it suffices to set the tax rates at a zero level and distribute wealth appropriately). But suppose that we now have an unavoidable distortion—the policy maker is constrained to raise a total amount $R$ of tax receipts. This has then become a second-best problem. To determine the corresponding second-best UPS, note first that, since the numeraire is freely transferable across consumers, the boundary of this set is still linear, as in the first-best case (i.e., as in Figure 22.B.2). Hence, to place this boundary it suffices to find the level of prices $p_1,p_2$ that maximizes $v(p_1,p_2)$, the indirect utility function of a representative consumer (which, up to an increasing transformation, equals the aggregate consumer surplus; see Section 4.D and Chapter 10 for these concepts).[3]

> **[Note 3]**　Because total surplus equals consumer surplus plus the fixed amount of tax revenues $R$, by maximizing consumer surplus we maximize total surplus. We note also that the assumption that the amount $R$ must be raised through commodity taxation is somewhat artificial in a context where lump-sum redistribution is possible. We make the assumption, in this and the next example, merely to be pedagogical. Alternatively, we could rule out the possibility of lump-sum transfers. In this case the exercise carried out in this example (and the next) determines the first-order conditions for the problem of maximizing the sum of individual utilities (the “purely utilitarian social welfare function” in the terminology of Section 22.C).

Denote by $x_1(p_1,p_2)$ and $x_2(p_1,p_2)$ the aggregate demand functions. Then we must solve the problem

$$
\begin{aligned}
\mathrm{Max}_{p_1,p_2}\quad & v(p_1,p_2)\\
\text{s.t.}\quad & (p_1-1)x_1(p_1,p_2)+(p_2-1)x_2(p_1,p_2)\ge R.
\end{aligned}
$$

Suppose, to take the simplest case, that the utility functions of the different consumers are additively separable. This means that the two demand functions can be written as $x_1(p_1)$ and $x_2(p_2)$. Then the first-order conditions satisfied by a solution $(\bar p_1,\bar p_2)$ of the maximization problem are (carry out the calculation in Exercise 22.B.2):

There is $\lambda<0$, such that

$$
\lambda(\bar p_1-1)\frac{dx_1(\bar p_1)}{dp_1}=(1-\lambda)x_1(\bar p_1)
$$

and

$$
\lambda(\bar p_2-1)\frac{dx_2(\bar p_2)}{dp_2}=(1-\lambda)x_2(\bar p_2).
$$

Denoting by $t_\ell=(\bar p_\ell-1)/\bar p_\ell$ the tax rate on good $\ell$, we can write this condition in elasticity form as

$$
t_1=\frac{\alpha}{\varepsilon_1(\bar p_1)}\qquad\text{and}\qquad t_2=\frac{\alpha}{\varepsilon_2(\bar p_2)}\qquad\text{for some}\ \alpha>0.\tag{22.B.1}
$$

Expression (22.B.1) is known as the *Ramsey taxation formula* [because of Ramsey (1927)]. An implication of it is that if the demand for good 1 is uniformly less elastic than that for good 2, then the optimal tax rate for good 1 is higher. This makes sense: For example, if the demand for good 1 is totally inelastic then there is no deadweight loss from taxation of this good (see Section 10.C) and therefore we could reach the first-best optimum by taxing only this good.[4] ■

> **[Note 4]**　We should warn that the formulas in (22.B.1) constitute only first-order conditions. As we shall see in the forthcoming examples, second-best problems are frequently nonconvex and therefore the satisfaction of first-order conditions does not guarantee that we have determined a true maximum.

**Example 22.B.3:** *Compensatory Distortion.* The basic economy is as in Example 22.B.2, except that we do not necessarily assume that the utility functions of the consumers are additively separable. The distortion is now of a different type. We assume that $p_1$ is fixed at some level $\hat p_1>1$.[5] The policy instruments are any transfer of numeraire across agents and the level of a commodity tax on the second good. The net revenue in the two markets is given back to consumers in a lump-sum form. The solution $\bar p_2$ of the surplus-maximization problem is then characterized by the first-order conditions (see Exercise 22.B.3)

> **[Note 5]**　More generally, we could think of the market for good 1 as being beyond the control of the policy maker and giving rise, perhaps because of a monopolistic structure, to a price higher than marginal cost.

$$
(\hat p_1-1)\frac{\partial x_1(\hat p_1,\bar p_2)}{\partial p_2}+(\bar p_2-1)\frac{\partial x_2(\hat p_1,\bar p_2)}{\partial p_2}=0.\tag{22.B.2}
$$

Note that except in the separable case, where $\partial x_1(\hat p_1,\bar p_2)/\partial p_2=0$, we have $\bar p_2\ne1$; that is, even if the initial distortion involves only the first market, second-best efficiency requires creating a compensatory distortion in the second market [this point was emphasized by Lipsey and Lancaster (1956)]. This is an intuitive result: suppose that we were to put $p_2=1$; then the last (infinitesimal) unit demanded of the second good makes a contribution $p_2-1=0$ to the total surplus (recall that $p_2$ will equal the marginal utility for good 2). Therefore, a small tax on good 2 is desirable because its effect is to divert some demand toward good 1, where the contribution to total surplus of the last unit demanded is $\hat p_1-1>0$. ■

**Example 22.B.4:** *Few Policy Instruments.* In Examples 22.B.2 and 22.B.3 we have assumed that the unrestricted transfer of numeraire across consumers is one of the instruments available to the policy maker. Because of this, in those two examples the UPS had a “full” frontier, that is, a frontier that is an $(I-1)$-dimensional surface. In addition, quasilinearity insured that this surface was flat (and therefore that the UPS was convex). We now explore the implications of limiting the extent to which the numeraire is transferable.

We assume that we have two goods and that the utility functions of $I$ consumers are quasilinear with respect to the first good (which is untaxed). Arbitrary transfers of numeraire are not permitted, however. The policy maker now has a single instrument: a commodity tax (or subsidy) on the second good. Again, this good can be produced at unit marginal cost. The policy maker's surplus (or deficit) is given back to the consumers *according to some fixed rule* (hence, no arbitrary transfers of numeraire are permitted). Say, to be specific, that this rule is that the surplus-deficit is absorbed by the first consumer. Then the (second-best) UPS is [denoting by $v_i(p_2)$ the indirect utility function of consumer $i$]

$$
U=\{u\in\mathbb{R}^I:u\le\left(v_1(p_2)+(p_2-1)\textstyle\sum_i x_i(p_2),v_2(p_2),\ldots,v_I(p_2)\right)\ \text{for some}\ p_2>0\}.
$$

Two points are worth observing. The first is that $U$ does not need to be convex (you should show this in Exercise 22.B.4; recall from Proposition 3.D.3 that the indirect utility functions are quasi-convex). An example is represented in Figure 22.B.3. The second is that $U$ is defined by means of a single parameter, $p_2$, and therefore its Pareto frontier (which, naturally, lies in $\mathbb{R}^I$) is one-dimensional. See Figure 22.B.4 for a case with $I=3$. This feature is entirely typical. As long as the instruments available to the policy maker are fewer than $I-1$ in number, the frontier of the UPS cannot be $(I-1)$-dimensional. Note that when there is free transferability of numeraire across the $I$ consumers, this automatically gives us the necessary minimum of $I-1$ instruments. ■

![Figure 22.B.3 (left)](../images/chapter22/fig22B3-nonconvex-second-best.png)
*Figure 22.B.3 (left) A nonconvex second-best utility possibility set (Example 22.B.4).*

![Figure 22.B.4 (right)](../images/chapter22/fig22B4-second-best-few-instruments.png)
*Figure 22.B.4 (right) A second-best utility possibility set for a case with few instruments: low-dimensional Pareto frontier (Example 22.B.4).*

**Example 22.B.5:** *First-best Nonconvexities.* In Example 22.B.4 the possible nonconvexity of the UPS is due to the second-best nature of this set. If lump-sum transfers of numeraire were allowed, then the corresponding first-best UPS would be convex. Yet a first-best UPS may also be nonconvex. Two familiar sources of nonconvexities in first-best problems are indivisibilities and externalities. As for the first, suppose that there are two locations and two agents with identical locational tastes (in particular, they both prefer the same location). There are only two possible assignments of individuals to locations and therefore the UPS will be as in Figure 22.B.5. As for externalities, suppose that there is a single good and that the utility functions of two consumers are $u_1(x_1)=x_1$ and $u_2(x_1,x_2)=x_2/x_1$. Then the UPS is as in Figure 22.B.6 (see Appendix A of Chapter 11 for more on nonconvexities due to externalities). ■

![Figure 22.B.5](../images/chapter22/fig22B5-first-best-locational.png)
*Figure 22.B.5 A nonconvex utility possibility set for a first-best locational problem (Example 22.B.5).*

![Figure 22.B.6](../images/chapter22/fig22B6-nonconvex-externalities.png)
*Figure 22.B.6 A nonconvex utility possibility set for a first-best problem with externalities (Example 22.B.5).*

Examples 22.B.4 and 22.B.5 have provided instances where the UPS is nonconvex. There is a procedure that permits one, in principle, to convexify the UPS. It consists of allowing the policy maker to randomize over her set of feasible policies. If random outcomes are evaluated by the different agents according to their expected utility (see Chapter 6), then the (expected, or ex ante) UPS is convex since it is just the set of convex combinations of the utility vectors in the UPS associated with deterministic policies. There is no general theoretical reason to prevent the policy making from randomizing. On the other hand, the *practical* admissibility of stochastic policies cannot be decided on a priori grounds either.

We conclude this section with a final example [borrowed from Atkinson (1973)] that highlights the contrast between first-best and second-best problems.

**Example 22.B.6:** *Unproductive Taxation.* Suppose that there are two commodities and two consumers. We call the first commodity “labor”, or leisure, and the second the “consumption good.” There is a total of one unit of labor which is entirely owned by the first consumer. The consumption good can be produced by the first consumer from labor at a constant marginal cost of 1 (there is also free disposal). The first consumer has a utility function $u_1(x_{11},x_{21})$ and the second has $u_2(x_{22})$. In Figure 22.B.7 we illustrate the construction of the first-best Pareto frontier for this model. Suppose that $u_1$ is given. Then, subject to attaining the level of utility $u_1$ for consumer 1, we want to give to consumer 2 as much utility as possible. If consumer 1 gets $(\bar x_{11},\bar x_{21})$ then the labor supply is $1-\bar x_{11}$ and the amount of consumption good available for consumer 2 is $1-\bar x_{11}-\bar x_{21}$. Thus, we should first determine $(\bar x_{11},\bar x_{21})$ by minimizing $x_{11}+x_{21}$ subject to $u_1(x_{11},x_{21})\ge u_1$, and then let $u_2=u_2(1-\bar x_{11}-\bar x_{21})$.

![Figure 22.B.7](../images/chapter22/fig22B7-construction-first-best.png)
*Figure 22.B.7 Construction of the first-best Pareto frontier for Example 22.B.6.*

We now study the second-best problem where consumer 1 cannot be forced to supply labor. The only available policy instrument for providing consumption good to consumer 2 is a linear tax $t(1-x_{11})$ on whatever amount of labor the first consumer *decides to supply* given the tax rate. The construction of the second-best frontier is illustrated in Figure 22.B.8. For $t\ge0$, consumer 1 will choose $x_{11}$ so as to maximize $u_1(x_{11},(1-t)(1-x_{11}))$. Observe that this is as if she had chosen the point in her offer curve corresponding to the price vector $(1,1/(1-t))$. Denote this point by $x_1(t)=(x_{11}(t),x_{21}(t))$. The utility of consumer 2 is then $u_2(t(1-x_{11}(t)))$.

![Figure 22.B.8 (left)](../images/chapter22/fig22B8-construction-second-best.png)
*Figure 22.B.8 (left) Construction of the second-best Pareto frontier for Example 22.B.6.*

![Figure 22.B.9 (right)](../images/chapter22/fig22B9-first-second-best-ups.png)
*Figure 22.B.9 (right) First-best and second-best utility possibility sets for the unproductive taxation example (Example 22.B.6).*

The first-best and second-best UPS are displayed in Figure 22.B.9.[6] In the second-best case the figure also depicts the locus of utility pairs $Q\subset\mathbb{R}^I$ obtained as $t$ ranges from 0 to 1, that is,

$$
Q=\{(u_1(x_1(t)),u_2(t(1-x_{11}(t)))\in\mathbb{R}^2:0\le t\le1\}.
$$

> **[Note 6]**　Again, the second-best frontier may or may not be convex.

Note that $Q$ does not coincide with the Pareto set of the second-best UPS because it exhibits a characteristic nonmonotonicity. The economic intuition underlying it is clear: if $t$ is low, consumer 2 will get very little of the consumption good; but if $t$ is very high, the situation is not much better. Consumer 2 will now get a large fraction of the labor supplied by consumer 1, but for precisely this reason not much labor will be supplied by consumer 1. ■

We can distill yet another lesson from Example 22.B.6. We see in Figure 22.B.9 that it is quite possible for the first-best and second-best Pareto frontiers to have some points in common; that is, there may well be second-best Pareto optima that are first-best Pareto optima. Yet Figure 22.B.9 tells us that it would be quite silly to select a point in the second-best Pareto frontier merely according to the criterion of proximity to the first-best frontier. The resulting selection may be distributionally very biased.[7] The investigation of more sensible selection criteria will be the purpose of Section 22.C.

> **[Note 7]**　We may add that it may also be uninteresting from the point of view of policy: in Figure 22.B.9 the only second-best policy that yields a first-best result is $t=0$, that is, no policy at all!

## 22.C　Social Welfare Functions and Social Optima

In Section 22.B we described the constraint set of the policy maker, or social planner. The next question is which particular policy is to be selected. The application of the Pareto principle eliminates any policy that leads to utility vectors not in the Pareto frontier. Yet this still leaves considerable room for choice,[8] which, by necessity, must now involve trading off the utility of some agent against that of others. In this section we assume that the policy maker has an explicit and consistent criterion to carry off this task. Specifically, we assume that this criterion is given by a *social welfare function* $W(u)=W(u_1,\ldots,u_I)$ that aggregates individuals' utilities into social utilities. We can imagine that $W(u)$ reflects the distributional value judgments underlying the decisions of the policy maker.[9] In Section 22.E (and subsequent ones) we will discuss a somewhat different approach, one that puts more emphasis on the bargaining, or arbitration, aspects of the determination of the final policy selection.

> **[Note 8]**　Only exceptionally will the Pareto frontier consist of a single point. Recall also that, as we saw in Example 22.B.3, in second-best situations with few instruments, the requirement of Pareto optimality may not succeed in ruling out many policies.

> **[Note 9]**　This approach to welfare economics was first taken by Bergson (1938) and Samuelson (1947).

In the current section, we refrain from questioning the assumption of *interpersonal comparability of utility*, which is implicit in our use of levels of individual utility as arguments in the aggregator function $W(u_1,\ldots,u_I)$. Section 22.D, which links with the analysis of Chapter 21, is devoted to investigating this matter.

Thus, for a given social welfare function $W(\cdot)$ and utility possibility set $U\subset\mathbb{R}^I$, the policy maker's problem is

$$
\begin{aligned}
\mathrm{Max}\quad & W(u_1,\ldots,u_I)\\
\text{s.t.}\quad & (u_1,\ldots,u_I)\in U.
\end{aligned}
\tag{22.C.1}
$$

A vector of utilities, or the underlying policies, solving problem (22.C.1) is called a *social optimum*. If the problem has a second-best nature, and we want to emphasize this fact, then we may refer to a *constrained social optimum*.

We now present and discuss some of the interesting properties that a social welfare function (SWF) may, or may not, satisfy.

　(i) *Nonpaternalism*. This first property is already implicit in the concept itself of a SWF. It prescribes that in the expression of social preferences only the individual utilities matter: Two alternatives that are considered indifferent by every agent should also be socially indifferent. The planner does not have direct preferences on the final alternatives.

　(ii) *Paretian property*. Granted the previous property, the *Paretian* property is an uncontroversial complement to it. It simply says that $W(\cdot)$ is increasing; that is, if $u'_i\ge u_i$ for all $i$, then $W(u')\ge W(u)$, and if $u'_i>u_i$ for all $i$, then $W(u')>W(u)$. We also say that $W(\cdot)$ is *strictly Paretian* if it is strictly increasing; that is, if $u'_i\ge u_i$ for all $i$ and $u'_i>u_i$ for at least one $i$, then $W(u')>W(u)$. If $W(\cdot)$ is strictly Paretian then a solution to (22.C.1) is necessarily a Pareto optimum.

![Figure 22.C.1 (left)](../images/chapter22/fig22C1-symmetric-swf.png)
*Figure 22.C.1 (left) A symmetric social welfare function.*

![Figure 22.C.2 (right)](../images/chapter22/fig22C2-symmetric-optimum.png)
*Figure 22.C.2 (right) The optimum of a symmetric, strictly concave social welfare function on a symmetric and convex utility possibility set is egalitarian.*

　(iii) *Symmetry*. The *symmetry* property asserts that in evaluating social welfare all agents are on the same footing. Formally, $W(\cdot)$ is symmetric if $W(u)=W(u')$ whenever the entries of the vector $u$ [e.g., $u=(2,4,5)$] constitute a permutation of the entries of the vector $u'$ [e.g., $u'=(4,5,2)$]. In other words, the names of the agents are of no consequence, only the frequencies of the different utility values matter. The indifference curves of a symmetric $W(\cdot)$ are represented in Figure 22.C.1 for a two-agent case. Geometrically, each indifference curve is symmetric with respect to the diagonal. Note also that, because of this, if the indifference surfaces are smooth then the marginal rates of substitution at any $u=(u_1,\ldots,u_I)$ with identical coordinates are all equal to 1.

　(iv) *Concavity*. Finally, a most important property is the *concavity* of $W(\cdot)$. We saw in Chapter 6 that, in the context of uncertainty, the (strict) concavity of a utility function implies an aversion to risk. Similarly, in the current welfare-theoretic context it can be interpreted as an *aversion to inequality* condition. A straightforward way to see this is to simply note that if $W(\cdot)$ is concave and $W(u)=W(u')$, then $W(\tfrac{1}{2}u+\tfrac{1}{2}u')\ge W(u)$ [with the inequality strict if $u\ne u'$ and $W(\cdot)$ is strictly concave]. Another is to observe that if the UPS is convex and symmetric, then the utility vector that assigns the same utility value to every agent is a social optimum of any symmetric and concave SWF (see Figure 22.C.2 and Exercise 22.C.1).[10] Thus, with convex UPSs and concave, symmetric SWFs some inequality is called for only if, as will typically be the case, the UPS is not symmetric.

> **[Note 10]**　The set $U\subset\mathbb{R}^I$ is symmetric if $u\in U$ implies $u'\in U$ for any $u'\in\mathbb{R}^L$ that differs from $u$ only by a permutation of its entries. The interpretation of the symmetry property of a UPS is that there is no bias in the ability to produce utility for different agents. In other words, from the point of view of their possible contributions to social welfare, all agents are identical.

It is to be emphasized that in general, and especially for second-best problems, the UPS may not be convex. This means that even if $W(\cdot)$ is concave the identification of social optima is not an easy task. A utility vector that satisfies the first-order conditions of problem (22.C.1) may not satisfy the second-order conditions or, if it does, it still may not constitute a global maximum.

We can gain further insights by discussing some important instances of social welfare functions.

![Figure 22.C.3](../images/chapter22/fig22C3-three-swfs.png)
*Figure 22.C.3 Social welfare functions. (a) Purely utilitarian. (b) Maximin or Rawlsian. (c) Generalized utilitarian.*

**Example 22.C.1:** *Utilitarian*. A SWF $W(u)$ is *purely utilitarian* if it has the form $W(u)=\sum_i u_i$ [or, in the nonsymmetric situation, $W(u)=\sum_i \beta_i u_i$]. In this case, the indifference hypersurfaces of $W(\cdot)$ are hyperplanes. They are represented in Figure 22.C.3(a). Note that $W(\cdot)$ is strictly Paretian.

In the purely utilitarian case, increases or decreases in individual utilities translate into identical changes in social utility. The use of the purely utilitarian principle goes back to the very birth of economics as a theoretical discipline. In Exercise 22.C.2 you are asked to develop an interpretation of the purely utilitarian SWF as the expected utility of a single individual “behind the veil of ignorance.” Another line of defense, based also on expected utility theory, has been offered by Harsanyi (1955); see Exercise 22.C.3.

Because only the total amount of utility matters, the purely utilitarian SWF is *neutral towards the inequality in the distribution of utility*. It is important not to read *into* this statement more than it says. In particular, it does not say “distribution of wealth.” For example, if there is a fixed amount of wealth to be distributed among individuals and these have strictly concave utility functions for wealth, then the purely utilitarian social optimum will be unique and distribute wealth so as to equalize the marginal utility of wealth across consumers. If, say, the utility functions are identical across individuals then this will choose as the unique social optimum the vector in the Pareto frontier that assigns the same utility to every agent (see Exercise 22.C.1 for generalizations). ■

**Example 22.C.2:** *Maximin*. A SWF is of *maximin* or *Rawlsian* type [because of Rawls (1971)] if it has the form $W(u)=\mathrm{Min}\,\{u_1,\ldots,u_I\}$ [or, in the nonsymmetric case, $W(u)=\mathrm{Min}\,\{\beta_1u_1,\ldots,\beta_Iu_I\}$]. In other words, social utility equals the utility value of the worst-off individual. It follows that the social planning problem becomes one of maximizing the utility of the worst-off individual.[11] The (L-shaped) indifference curves of the maximin SWF are represented in Figure 22.C.3(b).

> **[Note 11]**　One could refine this criterion by adopting a *lexical*, or *serial*, maximin decision rule. First maximize the utility of the worst-off, then choose among the solutions of this first problem by maximizing the utility of the next worst-off, and so on. With this, the objectives of the policy maker can still be expressed by a *leximin* social welfare ordering of utility vectors, but the ordering is not continuous and cannot be represented by a SWF (compare with Example 3.C.1). Even so, the refinement is natural and important. For example, we are then guaranteed that the social optimum is a Pareto optimum. You are asked to show all this in Exercise 22.C.4. Note that the maximin SWF is Paretian but not strictly Paretian. This makes for some difficulties. In Figure 22.C.4 the point at the boundary of $U$ with equal coordinates is a maximin optimum but not a Pareto optimum. In the figure we have selected as “maximin optimum” the leximin optimum (which, by definition, is a maximin optimum itself).

![Figure 22.C.4 (left)](../images/chapter22/fig22C4-maximin-optimum.png)
*Figure 22.C.4 (left) A maximin optimum for Example 22.B.6.*

![Figure 22.C.5 (right)](../images/chapter22/fig22C5-range-generalized.png)
*Figure 22.C.5 (right) Range of generalized utilitarian optima for Example 22.B.6 and the constant elasticity SWF of Example 22.C.4 ($\rho\in[0,\infty)$).*

It is reasonably intuitive that this concave SWF will have strong egalitarian implications. In fact, the preference for equality is quite extreme. Suppose, in effect, that $U\in\mathbb{R}^I$ is an arbitrary UPS and that $u\in U$ has all its coordinates equal. Then $u$ fails to be the Rawlsian social optimum only if $u$ is not Pareto optimal. Hence, if there is a $u=(u_1,\ldots,u_I)$ in the Pareto frontier of $U$ with all its coordinates equal, then $u$ is a maximin optimum. Note, in contrast, that for a purely utilitarian SWF we reached the social optimum at complete equality only in the case where $U$ is convex and symmetric. In Figure 22.C.4, which continues the analysis of Example 22.B.6, we depict a situation where maximin optimization leads to the selection of a policy (a tax level) that does not yield complete equality. Nonetheless, even in this case, the purely utilitarian social optimum is significantly more unequal than the maximin optimum. ■

**Example 22.C.3:** *Generalized Utilitarian*. A SWF is *generalized utilitarian* if it has the form $W(u)=\sum_i g(u_i)$ [or, in the nonsymmetric case, $W(u)=\sum_i g_i(u_i)$], where $g(\cdot)$ is an increasing, concave function. The generalized utilitarian SWF is strictly Paretian and could be regarded as an instance of the purely utilitarian case where the individual utility functions $u_i(\cdot)$ have been replaced by $g(u_i(\cdot))$. This is not, however, a conceptually useful point of view. The point is precisely that, given the individual utility functions, there is a deliberate social decision to attach decreasing social weight to successive units of individual utility. The social indifference curves for this case are represented in Figure 22.C.3(c).

We can also verify in Figure 22.C.4 and 22.C.5 that the equality implications of the generalized utilitarian SWF are intermediate between those of the purely utilitarian and of the maximin SWFs. ■

**Example 22.C.4:** *Constant Elasticity*. An instance of generalized utilitarian functions that is very useful in applications is provided by the family defined by social utility functions $g(\cdot)$ whose marginal utilities have constant elasticity. This is a family in which attitudes towards inequality can be adjusted by means of a single parameter $\rho\ge 0$.

For the rest of the example, individual utility values are restricted to be nonnegative. Then, for any $\rho\ge 0$, we let

$$
g_\rho(u_i)=(1-\rho)u_i^{1-\rho}\qquad\text{if }\rho\ne1,
$$

and

$$
g_\rho(u_i)=\ln u_i\qquad\text{if }\rho=1.
$$

Note that, as claimed, the elasticity of $g'_\rho(u_i)$ is constant because we have $u_i g''_\rho(u_i)/g'_\rho(u_i)=-\rho$ for all values $u_i$. Taking into account that, for $\rho\ne1$, $h(W)=[1/(1-\rho)]W^{1/(1-\rho)}$ is an increasing transformation of $W$, we can represent the generalized utilitarian social preferences in a particularly convenient manner as

$$
W_\rho(u)=\Big(\sum_i u_i^{1-\rho}\Big)^{1/1-\rho}\qquad\text{for }\rho\ne1,
$$

and

$$
W_\rho(u)=\sum_i \ln u_i\qquad\text{for }\rho=1.
$$

Thus, we obtain the CES functions that are well known from demand and production theories (see Exercises 3.C.6 and 5.C.10, respectively). Note that for $\rho=0$ we get $W_0(u)=\sum_i u_i$, the purely utilitarian case, and as $\rho\to\infty$ we get $W_\rho(u)=\mathrm{Min}\,\{u_1,\ldots,u_I\}$, the maximin case. (See Exercise 22.C.5.)

In Figure 22.C.5 we depict the range of solutions to Example 22.B.6 as we vary $\rho$. We see that as the aversion to inequality increases (that is, as $\rho\to\infty$) the optimal tax rate increases. Note, however, that even for very high $\rho$ we do not approach complete equality. On the other hand, none of these second-best solutions corresponds to the point in the Pareto frontier that is also Pareto optimal for the first-best problem. The latter distributes utility so unequally that the equity considerations underlying any symmetric and concave SWF leads us to sacrifice some first-best efficiency for an equity gain. ■

*The Compensation Principle*

We could ask ourselves to what an extent we can do welfare economics *without* social welfare functions. If the purpose of the SWF is the determination of optimal points in a given Pareto frontier, then resorting to them seems indispensable. This is the usage of social welfare functions that we have emphasized up to now; but in practice this is not the only usage. Often, the policy problem is given to us as one of choosing among several different utility possibility sets; these may correspond, for example, to the UPS associated with different levels of a basic policy variable.[12] If we have a social welfare function $W(\cdot)$, then the choice among two utility possibility sets $U$ and $U'$ should be determined by comparing the social utility of the optimum in $U$ with that of the optimum in $U'$. However, even if there is no explicit social welfare function one may attempt to say something meaningful about this problem using revealed preference-like ideas. This is the approach underlying the *compensation principle* (already encountered in Sections 4.D and 10.E).

> **[Note 12]**　Formally, we can reduce this problem to the previous one by considering the overall UPS formed by the union of the UPSs over which we have to choose. But this may not be the most convenient thing to do because it loses the sequential presentation of the problem (first choose among UPS, then choose the utility vector).

Let us first take the simplest case: that in which we have two utility possibility sets such that $U\subset U'$. Then one is very tempted to conclude that $U'$ should be preferred to $U$. This would certainly be the case if the points that would be chosen within each of $U$ and $U'$ were the optima of a social welfare function. But even if no social welfare function is available the set $U'$ might still be considered superior to $U$ according to the following *strong compensation test*: For any possible $u\in U$ there is a $u'\in U'$ such that $u'_i\ge u_i$ for every $i$. That is, wherever we are in $U$ it is possible to move to $U'$ and compensate agents in a manner that insures that every agent is made (weakly) better off by the change to $U'$. If the compensation is actually made, so that every agent will indeed be made better off by a switch from $U$ to $U'$, there is no doubt that the switch should be recommended. But if compensation will not occur, matters are not so clear: By choosing $U'$ over $U$ based only on a *potential* compensation we are neglecting quite drastically any distributional implication of the policy change. In fact, it is even possible that the change leads to a purely egalitarian worsening (see Exercise 22.C.6).

![Figure 22.C.6](../images/chapter22/fig22C6-weak-compensation.png)
*Figure 22.C.6 $U'$ passes the weak compensation test over $(U,u)$.*

Recall from Section 10.D that in the quasilinear case we always have $U\subset U'$ or $U'\subset U$. This is because the boundaries of these sets are hyperplanes determined by the unit vector (hence parallel). In addition, this property also guarantees that the strong compensation criterion (which in Sections 3.D and 10.E we called simply the compensation criterion) coincides with the choice we would make using a purely utilitarian social welfare function. In this quasilinear case, therefore, the strong compensation criterion does not neglect distributional issues to a larger extent than do purely egalitarian social welfare functions.

Matters are more delicate when we compare two utility possibility sets $U$ and $U'$ which are such that one is not included in the other, that is, whose frontiers cross (see Figure 22.C.6). Suppose that we know that the outcome with utility possibility set $U$ is the vector $u\in U$, and that we are considering a move to $U'$.[13] If $u\in U'$, and we were to allocate utility optimally in $U'$ according to a social welfare function, then the move to $U'$ would be advisable. More generally, whenever $u\in U'$, the move from $(U,u)$ to $U'$ passes the following *weak compensation test*: There is a $u'\in U'$ such that $u'_i\ge u_i$ for every $i$. That is, given that we know that the outcome at $U$ is $u$, we could move to $U'$ and compensate every agent in a manner that makes every agent (weakly) better off. In Figure 22.C.6, $U'$ passes the test with respect to $(U,u)$ but not with respect to $(U,\hat{u})$.

> **[Note 13]**　For example, the original $U$ could correspond to some underlying economy and $u$ could be the utility values of a market equilibrium.

Again, if the compensation is actually paid, then the weak compensation criterion carries weight. If it is not paid, then it is subject to two serious criticisms. The first is the same as before (it disregards distributional consequences). The second is that it may lead to paradoxes. As in Figure 22.C.7, it is possible to have two utility possibility sets $U$ and $U'$, with respective outcomes $u\in U$ and $u'\in U'$, such that $U'$ passes the weak compensation test over $(U,u)$ and $U$ passes the weak compensation test over $(U',u')$. In Exercise 22.C.7 you are asked to provide a more explicit example of this possibility in an economic context. Further elaborations are contained in Exercise 22.C.8.

![Figure 22.C.7](../images/chapter22/fig22C7-compensation-paradox.png)
*Figure 22.C.7 A paradox: $U'$ passes the weak compensation test over $(U,u)$, and $U$ passes the weak compensation test over $(U',u')$.*

## 22.D Invariance Properties of Social Welfare Functions

In this section, we probe deeper into the meaning of the comparisons of individual utilities implicit in the definition of a social welfare function. The significance of the matter derives from the fact that whereas a policy maker may be able to identify individual cardinal utility functions (from revealed risk behavior, say), it may actually do so but only up to a choice of origins and units. Fixing these parameters unavoidably involves making value judgments about the social weight of the different agents. It is therefore worth examining the extent to which such judgments may be avoided. Thus, following an approach to the problem taken by d'Aspremont and Gevers (1977), Roberts (1980), and Sen (1977), we explore such questions as: What are the implications for social decisions of requiring that social preferences be independent of the units, or the origins, of individual utility functions?[14]

> **[Note 14]**　In addition to the previous references, you can consult Moulin (1988) for a succinct presentation of the material of this section.

To answer these types of questions, we need to contemplate the dependence of social preferences on profiles of individual utility functions. Thus, the social welfare functionals introduced in Chapter 21 provide a natural starting point for our analysis. However, we modify their definition slightly by specifying that individual characteristics are given to us in the form of individual utility functions $\tilde u_i(\cdot)$ rather than as individual preference relations.

From now on we are given a set of alternatives $X$. We denote by $\mathscr{U}$ the set of all possible utility functions on $X$, and by $\mathscr{R}$ the set of all possible rational (i.e., complete and transitive) preference relations on $X$.

**Definition 22.D.1:** Given a set $X$ of alternatives, a *social welfare functional* $F:\mathscr{U}^I\to\mathscr{R}$ is a rule that assigns a rational preference relation $F(\tilde u_1,\ldots,\tilde u_I)$ among the alternatives in the domain $X$ to every possible profile of individual utility functions $(\tilde u_1(\cdot),\ldots,\tilde u_I(\cdot))$ defined on $X$. The strict preference relation derived from $F(\tilde u_1,\ldots,\tilde u_I)$ is denoted $F_{\mathrm p}(\tilde u_1,\ldots,\tilde u_I)$.[15]

> **[Note 15]**　That is, $x\,F_{\mathrm p}(\tilde u_1,\ldots,\tilde u_I)\,y$ if $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$ but not $y\,F(\tilde u_1,\ldots,\tilde u_I)\,x$.

As in Chapter 21, we will concern ourselves only with social welfare functionals that are Paretian.

**Definition 22.D.2:** The social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ satisfies the (weak) *Pareto property*, or is *Paretian*, if, for any profile $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ and any pair $x,y\in X$, we have that $\tilde u_i(x)\ge\tilde u_i(y)$ for all $i$ implies $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$, and also that $\tilde u_i(x)>\tilde u_i(y)$ for all $i$ implies $x\,F_{\mathrm p}(\tilde u_1,\ldots,\tilde u_I)\,y$.

The first issue to explore is the relationship between these social welfare functionals and the social welfare functions of Section 22.C. A social welfare function $W(\cdot)$ assigns a social utility *value* to profiles $(u_1,\ldots,u_I)\in\mathbb{R}^I$ of individual utility *values*, whereas a social welfare functional assigns social *preferences* to profiles $(\tilde u_1,\ldots,\tilde u_I)$ of individual utility *functions* (or, in Section 21.C, of individual preference relations). From a social welfare function $W(\cdot)$ we can generate a social welfare functional simply by letting $F(\tilde u_1,\ldots,\tilde u_I)$ be the preference relation in $X$ induced by the utility function $\tilde u(x)=W(\tilde u_1(x),\ldots,\tilde u_I(x))$. The converse may not be possible, however. In order to be able to “factor” a social welfare functional through a social welfare function, the following necessary condition must, at the very least, be satisfied. Suppose that the profile of utility functions changes, but that the profiles of utility values for two given alternatives remain unaltered; then the social ordering among these alternatives should not change (since the value given by the social welfare function to each alternative has not changed). That is, the social ordering among two given alternatives should depend only on the profiles of individual utility values for these alternatives. Apart from being formulated in terms of utilities, this property is analogous to the pairwise independence condition for social welfare functionals (Definition 21.C.3). We keep the same term and state the condition formally in Definition 22.D.3.

**Definition 22.D.3:** The social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ satisfies the *pairwise independence condition* if, whenever $x,y\in X$ are two alternatives and $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$, $(\tilde u'_1,\ldots,\tilde u'_I)\in\mathscr{U}^I$ are two utility function profiles with $\tilde u_i(x)=\tilde u'_i(x)$ and $\tilde u_i(y)=\tilde u'_i(y)$ for all $i$, we have

$$
x\,F(\tilde u_1,\ldots,\tilde u_I)\,y\quad\Leftrightarrow\quad x\,F(\tilde u'_1,\ldots,\tilde u'_I)\,y.
$$

The necessary pairwise independence condition is almost sufficient: In Proposition 22.D.1 we now see that if the number of alternatives is greater than 2, and the Pareto and pairwise independence conditions are satisfied, then we can derive from the social welfare functional a social preference relation defined on profiles $(u_1,\ldots,u_I)\in\mathbb{R}^I$ of utility values.[16] A standard continuity condition then allows us to represent this preference relation by means of a function $W(u_1,\ldots,u_I)$, thereby yielding a social welfare function.

> **[Note 16]**　In Exercise 22.D.1 you can find examples showing that the Pareto condition and the restriction on the number of alternatives cannot be dispensed with for the result of Proposition 22.D.1.

**Proposition 22.D.1:** Suppose that there are at least three alternatives in $X$ and that the Paretian social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ satisfies the pairwise independence condition. Then there is a rational preference relation $\succsim$ defined on $\mathbb{R}^I$ [that is, on profiles $(u_1,\ldots,u_I)\in\mathbb{R}^I$ of individual utility values] that generates $F(\cdot)$. In other words, for every profile of utility functions $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ and for every pair of alternatives $x,y\in X$ we have

$$
x\,F(\tilde u_1,\ldots,\tilde u_I)\,y\quad\Leftrightarrow\quad(\tilde u_1(x),\ldots,\tilde u_I(x))\succsim(\tilde u_1(y),\ldots,\tilde u_I(y)).
$$

**Proof:** The desired conclusion dictates directly how $\succsim$ should be constructed. Consider any pair of utility profiles $u=(u_1,\ldots,u_I)\in\mathbb{R}^I$ and $u'=(u'_1,\ldots,u'_I)\in\mathbb{R}^I$. Then we let $u\succsim u'$ if $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$ for some pair $x,y\in X$ and a profile $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ with $\tilde u_i(x)=u_i$ and $\tilde u_i(y)=u'_i$ for every $i$. We argue first that the conclusion $u\succsim u'$ is independent of the particular two alternatives and the profile of utility functions chosen. Independence of the utility functions chosen is an immediate consequence of the statement of the pairwise independence condition. Proving independence of the pair chosen is a bit more delicate.

It suffices to show that if we have concluded that $u\succsim u'$ by means of a pair $x,y$, then, for any third alternative $z$ (recall that by assumption there are third alternatives), we obtain the same conclusion using the pairs $x,z$ or $z,y$.[17] We carry out the argument for $x,z$ (in Exercise 22.D.2 you are asked to do the same for $z,y$). To this effect, take a profile of utility functions $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ with $\tilde u_i(x)=u_i$, $\tilde u_i(y)=u'_i$, and $\tilde u_i(z)=u'_i$ for every $i$. Because we have concluded that $u\succsim u'$ using the pair $x,y$, we must have $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$. By the Pareto property, we also have $y\,F(\tilde u_1,\ldots,\tilde u_I)\,z$. Hence, by the transitivity of $F(\tilde u_1,\ldots,\tilde u_I)$, we obtain $x\,F(\tilde u_1,\ldots,\tilde u_I)\,z$, which is the property we wanted.

It remains to prove that $\succsim$ is complete and transitive. Completeness follows simply from the fact that the preference relation $F(\tilde u_1,\ldots,\tilde u_I)$ is complete for any $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$. As for transitivity, let $u\succsim u'\succsim u''$, where $u,u',u''\in\mathbb{R}^I$. Take three alternatives $x,y,z\in X$ and a profile of utility functions $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ with $\tilde u_i(x)=u_i$, $\tilde u_i(y)=u'_i$, and $\tilde u_i(z)=u''_i$ for every $i$. Since $u\succsim u'$ and $u'\succsim u''$, it must be that $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$ and $y\,F(\tilde u_1,\ldots,\tilde u_I)\,z$. Because of the transitivity of $F(u_1,\ldots,u_I)$, this implies $x\,F(\tilde u_1,\ldots,\tilde u_I)\,z$, and so $u\succsim u''$. Hence, $\succsim$ is transitive. $\blacksquare$

> **[Note 17]**　Indeed, suppose that we initially used the pair $(x,y)$. Consider any other pair $(v,w)$. If $v=x$ or $w=y$ then we have just claimed that we get the same ordering between $u$ and $u'$. Hence, let $v\ne x$ and $w\ne y$. If, in addition, $v\ne y$, then we reach the same ordering by the chain of replacements: $(x,y)\to(v,y)\to(v,w)$. Similarly, if $w\ne x$ we can use $(x,y)\to(x,w)\to(v,w)$. There remains the case $(v,w)=(y,x)$. Here we use a third alternative, $z$, and the chain $(x,y)\to(x,z)\to(y,z)\to(y,x)$.

By the Pareto condition, the social preference relation $\succsim$ obtained in Proposition 22.D.1 is monotone. You are asked to show this formally in Exercise 22.D.3.

**Exercise 22.D.3:** Show that if the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ satisfies the Pareto property, then a social preference relation $\succsim$ on utility profiles for which the conclusion of Proposition 22.D.1 holds must be monotone in the sense that if $u'\ge u$ then $u'\succsim u$, and if $u'\gg u$ then $u'\succ u$.

The social preference relation $\succsim$ on $\mathbb{R}^I$ obtained in Proposition 22.D.1 need not be continuous or representable by a utility function. Consider, for example, a lexical dictatorship (say that there are two agents and let $u\succ u'$ if $u_1>u'_1$ or if $u_1=u'_1$ and $u_2>u'_2$) and recall from Example 3.C.1 that this type of ordering is not representable by a utility function. Nonetheless, we want to focus on social welfare functions and so from now on we will simply assume that we deal only with social welfare functionals that, in addition to the assumptions of Proposition 22.D.1, yield a continuous social preference relation $\succsim$ on $\mathbb{R}^I$. As in Section 3.C, such a social preference relation can then be represented by a utility function: in fact, a continuous one. This is then our social welfare function $W(u_1,\ldots,u_I)$. Note that any increasing, continuous transformation of $W(\cdot)$ is also an admissible social welfare function.

In summary, we have seen that the existence of a social welfare function generating a given social welfare functional amounts, with some minor qualifications, to the satisfaction of the pairwise independence condition by the social welfare functional. Therefore, we will concern ourselves from now on with a social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ that can be generated from an increasing and continuous social welfare function $W:\mathbb{R}^I\to\mathbb{R}$, or equivalently, from a monotone and continuous rational preference relation $\succsim$ on $\mathbb{R}^I$. We will discover that, in this context, natural utility invariance requirements on the social welfare functional have quite drastic effects on the form that we can choose for $W(\cdot)$ and, therefore, on the social welfare functional itself.

**Definition 22.D.4:** We say that the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ is *invariant to common cardinal transformations* if $F(\tilde u_1,\ldots,\tilde u_I)=F(\tilde u'_1,\ldots,\tilde u'_I)$ whenever the profiles of utility functions $(\tilde u_1,\ldots,\tilde u_I)$ and $(\tilde u'_1,\ldots,\tilde u'_I)$ differ only by a common change of origin and units, that is, whenever there are numbers $\beta>0$ and $\alpha$ such that $\tilde u_i(x)=\beta\tilde u'_i(x)+\alpha$ for all $i$ and $x\in X$. If the invariance is only with respect to common changes of origin (i.e., we require $\beta=1$) or of units (i.e., we require $\alpha=0$), then we say that $F(\cdot)$ is *invariant to common changes of origin or of units*, respectively.

It is hard to quarrel with the requirement of invariance with respect to common cardinal transformations. Even if the policy maker has the ability to compare the utilities of different agents, the notion of an absolute unit or an absolute zero is difficult to comprehend.

We begin by analyzing the implications of invariance with respect to common changes of origin. Suppose that the social welfare functional is generated from the social welfare function $W(\cdot)$. We claim that the invariance with respect to common changes of origin can hold only if $W(u)=W(u')$ implies $W(u+\alpha e)=W(u'+\alpha e)$ for all profiles of utility values $u\in\mathbb{R}^I$, $u'\in\mathbb{R}^I$ and $\alpha\in\mathbb{R}$, where $e=(1,\ldots,1)$ is the unit vector. Indeed, let $W(u)=W(u')$ and $W(u+\alpha e)<W(u'+\alpha e)$. Consider a pair $x,y\in X$ and profile $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ with $\tilde u_i(x)=u_i$ and $\tilde u_i(y)=u'_i$ for every $i$. Then $x\,F(\tilde u_1,\ldots,\tilde u_I)\,y$. However, $x\,F(\tilde u'_1,\ldots,\tilde u'_I)\,y$ does not hold when $\tilde u'_i(\cdot)=\tilde u_i(\cdot)+\alpha$, contradicting the invariance to common changes of origin.

![Figure 22.D.1](../images/chapter22/fig22D1-origin-invariance.png)
*Figure 22.D.1 Indifference map of a social welfare function invariant to identical changes of utility origins.*

Geometrically, the assertion that $W(u)=W(u')$ implies $W(u+\alpha e)=W(u'+\alpha e)$ says that the indifference curves of $W(\cdot)$ are parallel with respect to $e$—they are obtained from each other by translations along the $e$ direction (see Figure 22.D.1). In Proposition 23.D.2 [due to Roberts (1980)], we show that this property has an important implication: up to an increasing transformation, the social welfare function can be written as a sum of a purely utilitarian social welfare function and a dispersion term.

**Proposition 22.D.2:** Suppose that the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ is generated from a continuous and increasing social welfare function. Suppose also that $F(\cdot)$ is invariant to common changes of origins. Then the social welfare functional can be generated from a social welfare function of the form

$$
W(u_1,\ldots,u_I)=\bar u-g(u_1-\bar u,\ldots,u_I-\bar u),\tag{22.D.1}
$$

where $\bar u=(1/I)\sum_i u_i$.

Moreover, if $F(\cdot)$ is also independent of common changes of units, that is, fully invariant to common cardinal transformations, then $g(\cdot)$ is homogeneous of degree one on its domain: $\{s\in\mathbb{R}^I:\sum_i s_i=0\}$.

**Proof:** By assumption the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ can be generated by a continuous and monotone preference relation $\succsim$ on $\mathbb{R}^I$. Moreover the invariance to identical changes of units implies that if $u\sim u'$ then $u+\alpha e\sim u'+\alpha e$ for any $\alpha\in\mathbb{R}$.

We now construct a particular utility function $W(\cdot)$ for $\succsim$. Because of continuity and monotonicity of $\succsim$ there is, for every $u\in\mathbb{R}^I$, a single number $\alpha$ such that $u\sim\alpha e$. Let $W(u)$ denote this number. That is, $W(u)$ is defined by $u\sim W(u)e$. (See Figure 22.D.2 for a depiction.) Because of the monotonicity of preferences, $W(\cdot)$ is a legitimate utility representation for $\succsim$.[18]

> **[Note 18]**　Up to here this is identical to the parallel construction in consumption theory carried out in Proposition 3.C.1. We refer to the proof of the latter for details.

The first part of the proof will be concluded if we show that $W(u)-\bar u$ depends only on the vector of deviations $(u_1-\bar u,\ldots,u_I-\bar u)=u-\bar ue$, that is, that if $u-\bar ue=u'-\bar u'e$ then $W(u)-\bar u=W(u')-\bar u'$. But this is true because $u\sim W(u)e$ and the invariance to common changes of origin imply that if $u-\bar ue=u'-\bar u'e$ then

$$
u'=u+(\bar u'-\bar u)e\sim W(u)e+(\bar u'-\bar u)e=[W(u)+(\bar u'-\bar u)]e
$$

and therefore, $W(u')=W(u)+(\bar u'-\bar u)$ as we wanted. The construction is illustrated in Figure 22.D.2.[19]

> **[Note 19]**　We can gain some intuition on the form of this utility function by noticing its similarity to the quasilinear representations in consumer theory. Here we can write any vector $u\in\mathbb{R}^I$ as $u=\bar ue+(u-\bar ue)$ and indifference sets can be obtained by parallel displacements in the direction $e$. In consumer theory we can write any vector $x\in\mathbb{R}^L$ as $x=(x_1,0,\ldots,0)+(0,x_2,\ldots,x_L)$ and indifference sets are parallel in the direction $(1,0,\ldots,0)$. Similarly, the conclusion in both cases is that there is a utility function that is linearly additive in the first term (i.e., in the direction in which indifference sets are parallel).

![Figure 22.D.2](../images/chapter22/fig22D2-construction-swf.png)
*Figure 22.D.2 Construction of the social welfare function of form (22.D.1) for the invariant to identical changes of origin case.*

To prove the second part, suppose that $F(\cdot)$ is also invariant to common changes of units. Because $F(\cdot)$ is generated from $W(\cdot)$, this can only happen if for every $u\sim u'$ and $\beta>0$ we have $\beta u\sim\beta u'$. But then $u\sim W(u)e$ implies $\beta u\sim\beta W(u)e$, and so $W(\beta u)=\beta W(u)$ for any $u\in\mathbb{R}^I$ and $\beta>0$. That is, $W(\cdot)$ is homogeneous of degree one, and since $g(\cdot)$ coincides with $-W(\cdot)$ on the domain where $\bar u=0$, we conclude that $g(\cdot)$ is also homogeneous of degree one. $\blacksquare$

Going further, if the policy maker is not empowered with the ability to compare the absolute levels of utility across consumers, then the social welfare functional must satisfy more demanding invariance notions.

**Definition 22.D.5:** The social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ *does not allow interpersonal comparisons of utility* if $F(\tilde u_1,\ldots,\tilde u_I)=F(\tilde u'_1,\ldots,\tilde u'_I)$ whenever there are numbers $\beta_i>0$ and $\alpha_i$ such that $\tilde u_i(x)=\beta_i\tilde u'_i(x)+\alpha_i$ for all $i$ and $x$. If the invariance is only with respect to independent changes of origin (i.e., we require $\beta_i=1$ for all $i$), or only with respect to independent changes of units (i.e., we require that $\alpha_i=0$ for all $i$), then we say that $F(\cdot)$ is *invariant to independent changes of origins or of units*, respectively.

We have then Proposition 22.D.3.[20]

> **[Note 20]**　See d'Aspremont and Gevers (1977) for more results of this type.

**Proposition 22.D.3:** Suppose that the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ can be generated from an increasing, continuous social welfare function. If $F(\cdot)$ is invariant to independent changes of origins, then $F(\cdot)$ can be generated from a social welfare function $W(\cdot)$ of the purely utilitarian (but possibly nonsymmetric) form. That is, there are constants $b_i\ge0$, not all zero, such that

$$
W(u_1,\ldots,u_I)=\sum_i b_iu_i\qquad\text{for all }i.\tag{22.D.2}
$$

Moreover, if $F(\cdot)$ is also invariant to independent changes of units [i.e., if $F(\cdot)$ does not allow for interpersonal comparisons of utility], then $F$ is dictatorial: There is an agent $h$ such that, for every pair $x,y\in X$, $\tilde u_h(x)>\tilde u_h(y)$ implies $x\,F_{\mathrm p}(\tilde u_1,\ldots,\tilde u_I)\,y$.

**Proof:** Suppose that $\succsim$ is the continuous preference relation on $\mathbb{R}^I$ that generates the given $F(\cdot)$. For a representation of the form (22.D.2) to exist, we require that the indifference sets of $\succsim$ be parallel hyperplanes. Since we already know from Proposition 22.D.2 that those sets are all parallel in the direction $e$, it suffices to show that they must be hyperplanes, that is, that if we take two $u,u'\in\mathbb{R}^I$ such that $u\sim u'$, then for $u''=\tfrac12u+\tfrac12u'$ we also have $u''\sim u\sim u'$.

The invariance of $F(\cdot)$ with respect to independent changes of origins means, in terms of $\succsim$, that for any $\alpha\in\mathbb{R}^I$ we have $u+\alpha\succsim u''+\alpha$ if and only if $u\succsim u''$. Take $\alpha=\tfrac12(u'-u)$. Then $u+\alpha=u''$ and $u''+\alpha=u'$. Hence, $u\succsim u''$ if and only if $u''\succsim u'$. If $u\succsim u''$ then $u''\succsim u'$ and so $u''\sim u$. If $u''\succ u$ then $u'\succ u''$ which contradicts $u\sim u'$. We conclude that $u''\sim u\sim u'$, as we wanted.

Once we know that indifference sets are parallel hyperplanes, the same construction as in the Proof of Proposition 22.D.2 will give us a $W(\cdot)$ of the form (22.D.2). In addition, the Pareto property yields $b_i\ge0$ for all $i$.

Finally, suppose that $F(\cdot)$ is also invariant to independent changes of units. Then dictatorship follows simply. Choose an agent $h$ with $b_h>0$. Take $u,u'\in\mathbb{R}^I$ with $u_h>u'_h$. Then, by invariance to independent changes of units, we have that $\sum_i b_iu_i>\sum_i b_iu'_i$ if and only if $b_hu_h+\varepsilon\sum_{i\ne h}b_iu_i>b_hu'_h+\varepsilon\sum_{i\ne h}b_iu'_i$ for any $\varepsilon>0$. Therefore, since $b_hu_h>b_hu'_h$, we get, by choosing $\varepsilon>0$ small enough, that $\sum_i b_iu_i>\sum_i b_iu'_i$. Thus, agent $h$ is a dictator (show, in Exercise 22.D.4, that in fact $b_i=0$ for all $i\ne h$). $\blacksquare$

We point out that for the dictatorship conclusion of Proposition 22.D.3, it is not necessary that $F(\cdot)$ be generated from a social welfare function. It suffices that it be generated from a social preference relation on $\mathbb{R}^I$.

Proposition 22.D.3 (extended in the manner indicated in the last paragraph) has as a corollary the Arrow impossibility theorem of Chapter 21 (Proposition 21.C.1), which is, in this manner, obtained by a very different methodology. Indeed, suppose that $F(\cdot)$ is a social welfare functional defined, as was done in Chapter 21, on profiles of preference relations $(\succsim_1,\ldots,\succsim_I)\in\mathscr{R}^I$. Then we can construct a social welfare functional $F'(\cdot)$ defined on profiles of utility functions $(\tilde u_1,\ldots,\tilde u_I)\in\mathscr{U}^I$ by letting $F'(\tilde u_1,\ldots,\tilde u_I)=F(\succsim_1,\ldots,\succsim_I)$, where $\succsim_i$ is the preference relation induced by the utility function $\tilde u_i(\cdot)$. In Exercise 22.D.5 you are asked to verify, first, that $F'(\cdot)$ inherits the Paretian and pairwise independence conditions from $F(\cdot)$, second, that $F'(\cdot)$ does not allow for interpersonal comparisons of utility and, third, that a dictator for $F'(\cdot)$ is a dictator for $F(\cdot)$.

Other invariance properties of social welfare functionals have been found to be of interest. We mention two.

We say that the social welfare functional $F:\mathscr{U}^I\to\mathscr{R}$ is *invariant to common ordinal transformations* if $F(\tilde u_1,\ldots,\tilde u_I)=F(\tilde u'_1,\ldots,\tilde u'_I)$ whenever there is an increasing function $\gamma(\cdot)$ such that $\tilde u_i(x)=\gamma(\tilde u'_i(x))$ for every $x\in X$ and all $i$. The interpretation of this invariance is that although the social planner has no notion of individual utility scales she can, nonetheless, recognize that one individual is better off than another (but the question “by how much?” is meaningless). An example is provided by the social welfare functional induced by the symmetric Rawlsian social welfare function $W(u)=\mathrm{Min}\,\{u_1,\ldots,u_I\}$. With this SWF, the ordering over policies depends only on the ability to determine the worse-off individual (see Exercise 22.D.8 for further elaboration).

We say that a social welfare function $W(\cdot)$ generating a given social welfare functional $F:\mathscr{U}^I\to\mathbb{R}$ is *independent of irrelevant individuals* if, when we split the set of agents into any two groups, the social preference among utility vectors in one of the groups is independent of the level at which we fix the utilities of the agents in the other group (we should add that, if so desired, the condition can be formulated directly in terms of the social welfare functional). This is a sensible requirement: It says that the distributional judgments concerning the inhabitants of, say, California, should be independent of the individual welfare levels of the inhabitants of, say, Massachusetts.

As in the formally similar situation in consumer theory (Exercise 3.G.4), a social welfare function for $I>2$ agents that is continuous, increasing, and independent of irrelevant individuals has, up to an increasing transformation, the *additively separable form* $W(u)=\sum_i g_i(u_i)$; that is, $W(u)$ is generalized utilitarian, possible nonsymmetric. Moreover, under weak conditions it is also true that the only social welfare functions that, up to increasing transformations, both admit an additively separable form and are invariant to common changes of origin are the utilitarian $W(u)=\sum_i b_iu_i$. Thus, from an invariance viewpoint we can arrive at the utilitarian form for a social welfare function by two roads: one, Proposition 22.D.3, is based on invariance to independent changes of origins; the other, just mentioned, is based on independence of irrelevant individuals and invariance to common changes of origins. See Maskin (1978) for more on this.

**Example 22.D.1:** Fix an alternative $x^*$ and define a social welfare functional $F(\cdot)$ by associating to every profile of individual utility functions $(\tilde u_1,\ldots,\tilde u_I)$ the social preference relation generated by a utility function $V(x)=\sum_i g_i(\tilde u_i(x)-\tilde u_i(x^*))$. Then, informally, this social welfare functional is both invariant to independent changes of origins and independent of irrelevant individuals, but it is neither utilitarian nor dictatorial. Note, however, that this functional cannot be generated from a social welfare function because it is not pairwise independent: the social preference among two alternatives *may depend on the utility of the third alternative* $x^*$. $\blacksquare$

## 22.E The Axiomatic Bargaining Approach

In this section, we briefly review an alternative approach to the determination of *reasonable* social compromises. The role of a planner endowed with her own preferences is now replaced by that of an (implicit) *arbitrator* who tries to distribute the gains from trade or, more generally, from cooperation in a manner that reflects “fairly” the bargaining strength of the different agents. The origin of the theory is game-theoretic. However, it sidelines the construction of explicit noncooperative bargaining games (such as those considered in Appendix A of Chapter 9) by adopting an *axiomatic* point of view. Thus, the approach is more related to ideas of cooperative game theory (as reviewed in Appendix A of Chapter 18).[21]

> **[Note 21]**　For general introductions to the material of this section, see Roth (1979), Moulin (1988), and Thomson (1995).

For current purposes, the description of a *bargaining problem* among $I$ agents is composed of two elements: a *utility possibility set* $U\subset\mathbb{R}^I$ and a *threat*, or *status-quo*, *point* $u^*\in U$. The set $U$ represents the allocations of utility that can be settled on if there is cooperation among the different agents. The point $u^*$ is the outcome that will occur if there is a breakdown of cooperation. Note that cooperation requires the unanimous participation of all agents, in which case, to repeat, the available utility options are given by $U\subset\mathbb{R}^I$. If one agent does not participate, then the only possible outcome is the vector $u^*$. This setup is completely general with two agents and, because of this, the two-agent case is our central reference case in this section. With more than two agents, the assumption is a bit extreme, since we may want to allow for the possibility of partial cooperation. We take up this possibility in Section 22.F.

Throughout this section we assume that $U\subset\mathbb{R}^I$ is convex and closed and that it satisfies the free disposal property $U-R^I_+\subset U$ (i.e. if $u'\le u$ and $u\in U$ then $u'\in U$). As in Definition 22.B.1, $U\subset\mathbb{R}^I$ could be generated from a set of underlying alternatives $X$, which could well include lotteries over deterministic outcomes.[22] For simplicity we also assume that $u^*$ is interior to $U$ and that $\{u\in U:u\ge u^*\}$ is bounded.

> **[Note 22]**　In principle, the underlying set $X$ and the corresponding utility functions on $X$ could be different for different $U\subset\mathbb{R}^I$. For the theory that follows all that matters is the utility set $U$.

**Definition 22.E.1:**　A *bargaining solution* is a rule that assigns a solution vector $f(U,u^*)\in U$ to every bargaining problem $(U,u^*)\).[23]

> **[Note 23]**　Thus, a bargaining solution is a choice rule in the sense of Chapter 1. If an underlying alternative set $X$ is kept fixed and, therefore, the form of $U$, generated as in Definition 22.B.1, depends only on the utility functions, we can also regard the bargaining solution as a choice of function in the sense of Definition 21.E.1.

We devote the rest of this section to a discussion of some of the properties one may want to impose on $f(\cdot)$ and to a presentation of four examples of bargaining solutions: the *egalitarian*, the *utilitarian*, the *Nash* and the *Kalai–Smorodinsky solutions*. We should emphasize, however, that a strong assumption has already been built into the formalization of our problem: we are implicitly assuming that the solution depends on the set $X$ of feasible alternatives only through the resulting utility values.

**Definition 22.E.2:**　The bargaining solution $f(\cdot)$ is *independent of utility origins* (IUO), or *invariant to independent changes of origins*, if for any $\alpha=(\alpha_1,\ldots,\alpha_I)\in\mathbb{R}^I$ we have

$$
f_i(U',u^*+\alpha)=f_i(U,u^*)+\alpha_i\qquad\text{for every }i
$$

whenever $U'=\{(u_1+\alpha_1,\ldots,u_I+\alpha_I):u\in U\}$.

The IUO property says that the bargaining solution does not depend on absolute scales of utility. From now on we assume that this property holds. Note that we therefore always have $f(U,u^*)=f(U-\{u^*\},0)+u^*$. This allows us to normalize our problems to $u^*=0$. From now on we do so and simply write $f(U)$ for $f(U,0)$.

![Figure 22.E.1](../images/chapter22/fig22E1-symmetry.png)
*Figure 22.E.1 The symmetry property for bargaining solutions.*

It should not be forgotten, however, that a change in the threat point (which will now show up as a change in $U$) will affect the point settled on.

**Definition 22.E.3:**　The bargaining solution $f(\cdot)$ is *independent of utility units* (IUU), or *invariant to independent changes of units*, if for any $\beta=(\beta_1,\ldots,\beta_I)\in\mathbb{R}^I$ with $\beta_i>0$ for all $i$, we have

$$
f_i(U')=\beta_if_i(U)\qquad\text{for every }i
$$

whenever $U'=\{(\beta_1u_1,\ldots,\beta_Iu_I):u\in U\}$.[24]

> **[Note 24]**　Geometrically, $U'$ is obtained from $U$ by stretching the different axes by the rescaling factors $(\beta_1,\ldots,\beta_I)$.

With independence of utility origins (implicitly assumed in Definition 22.E.3), independence of utility units tells us that, although the bargaining solution uses cardinal information on preferences, it does not in any way involve interpersonal comparisons of utilities.

**Definition 22.E.4:**　The bargaining solution $f(\cdot)$ satisfies the *Pareto* property $(P)$, or is *Paretian*, if, for every $U$, $f(U)$ is a (weak) Pareto optimum, that is, there is no $u\in U$ such that $u_i>f_i(U)$ for every $i$.

**Definition 22.E.5:**　The bargaining solution $f(\cdot)$ satisfies the property of *symmetry* (S) if whenever $U\subset\mathbb{R}^I$ is a symmetric set (i.e., $U$ remains unaltered under permutations of the axes;[25] see Figure 22.E.1), we have that all the entries of $f(U)$ are equal.

> **[Note 25]**　More precisely, if $u\in U$ then $u'\in U$ for any $u'$ differing from $u$ only by a permutation of its entries.

The interpretation of the symmetry property is straightforward: if, as reflected in $U$, all agents are identical, then the gains from cooperation are split equally.

**Definition 22.E.6:**　The bargaining solution $f(\cdot)$ satisfies the property of *individual rationality* (IR) if $f(U)\ge0$.

In words: the cooperative solution does not give any agent less than the threat point (recall also that, after normalization, we consider only sets $U$ with $0\in U$). It is a sensible property: if some agent got less than zero, then she would do better by opting out and bringing about the breakdown of negotiation.

The next property is more substantial.

![Figure 22.E.2](../images/chapter22/fig22E2-iia.png)
*Figure 22.E.2 The property of independence of irrelevant alternatives for bargaining solutions.*

**Definition 22.E.7:**　The bargaining solution satisfies the property of *independence of irrelevant alternatives* (IIA) if, whenever $U'\subset U$ and $f(U)\in U'$, it follows that $f(U')=f(U)$.

The IIA condition says that if $f(U)$ is the “reasonable” outcome in $U$ and we consider a $U'$ that is smaller than $U$ but retains the feasibility of $f(U)$, that is, we only eliminate from $U$ “irrelevant alternatives,” then $f(U)$ remains the reasonable outcome (see Figure 22.E.2). This line of justification would be quite persuasive if we could replace “reasonable” by “best.” Indeed, if $f(U)$ has been obtained as the unique maximizer on $U$ of some social welfare function $W(u)$, then the IIA condition is clearly satisfied [if $f(U)$ maximizes $W(\cdot)$ on $U$ then it also maximizes $W(\cdot)$ on $U'\subset U$]. We note that while the converse is not true, it is nonetheless the case that, in practice, the interesting examples where IIA is satisfied involve the maximization of some SWF.

We proceed to present four examples of bargaining solutions. To avoid repetition, we put on record that all of them satisfy the Paretian, symmetry, and individual rationality properties (as well as; by the formulation itself, the independence of utility origins). You are asked to verify this in Exercise 22.E.1. In Exercise 22.E.2 you are asked to construct examples violating some of these conditions.

**Example 22.E.1:**　*Egalitarian Solution*. At the egalitarian solution $f_e(\cdot)$, the gains from cooperation are split equally among the agents. That is, for every bargaining problem $U\subset\mathbb{R}^I$, $f_e(U)$ is the vector in the frontier of $U$ with all its coordinates equal. Figure 22.E.3 depicts the case $I=2$. Note also that, as illustrated in the figure, every $f_e(U)$ maximizes the Rawlsian social welfare function $\mathrm{Min}\,\{u_1,\ldots,u_I\}$ on $U$.

The egalitarian solution satisfies the IIA property (verify this). Clearly, for this solution, utility units are comparable across agents, and so the IUU property is not satisfied.[26] ■

> **[Note 26]**　Do not forget that the utility values are not absolute values but rather utility differences from the threat point. It is because of this that changes of origins do not matter.

**Example 22.E.2:**　*Utilitarian Solution*. For every $U$ we now let $f_u(U)$ be a maximizer of $\sum_iu_i$ on $U\cap\mathbb{R}^I_+$. If $U$ is strictly convex, then this point is uniquely defined and, therefore, on the domain of strictly convex bargaining problems the IIA property is satisfied. As with the previous example, the solution violates the IUU condition. Figure 22.E.4 illustrates the utilitarian solution in the case $I=2$. ■

![Figure 22.E.3 (left)](../images/chapter22/fig22E3-egalitarian.png)
*Figure 22.E.3 (left) The egalitarian solution for bargaining problems.*

![Figure 22.E.4 (right)](../images/chapter22/fig22E4-utilitarian.png)
*Figure 22.E.4 (right) The utilitarian solution for bargaining problems.*

![Figure 22.E.5](../images/chapter22/fig22E5-nash.png)
*Figure 22.E.5 The Nash solution for bargaining problems.*

**Example 22.E.3:**　*Nash Solution*. For this solution, we take a position intermediate between the two previous examples by requiring that $f_n(U)$ be the point in $U\cap\mathbb{R}^I_+$ that maximizes the product of utilities $u_1\times\cdots\times u_I$, or, equivalently, that maximizes $\sum_i\ln u_i$ (this corresponds to the case $\rho=1$ in Example 22.C.4). In Figure 22.E.5, we provide an illustration for $I=2$. In this case, the Nash solution has a simple geometry: $f_n(U)$ is the boundary point of $U$ through which we can draw a tangent line with the property that its midpoint in the positive orthant is precisely the given boundary point $f_n(U)$; see Exercise 22.E.3.

As with the egalitarian and the utilitarian examples, the Nash solution satisfies the IIA property (because it is defined by the maximization of a strictly concave function). Interestingly, and in contrast to those solutions, *the condition of independence of utility units* (IUU) *holds for the Nash solution*. To see this, note that $\sum_i\ln u'_i\ge\sum_i\ln u_i$ is equivalent to $\sum_i\ln \beta_iu_i=\sum_i\ln u_i+\sum_i\ln \beta_i\ge\sum_i\ln u'_i+\sum_i\ln \beta_i=\sum_i\ln \beta_iu'_i$ for any constants $\beta_i>0$. The Nash solution is therefore invariant to whatever origins or units we wish to fix. It depends only on the cardinal characteristics of the utility functions of the agents over the underlying set of alternatives.

There is a way to view the Nash solution as a synthesis of the egalitarian and the utilitarian solutions designed to accomplish the invariance to units: *Given a bargaining problem $U$, the Nash solution is the only utility outcome that, for some rescaling of units of utility, coincides simultaneously with the utilitarian and the egalitarian solutions.* More formally, suppose that $\eta_i>0$ are transformation rates of the given units into new units comparable across agents. If the utilitarian and the egalitarian solutions coincide when applied to the rescaled $U'$ ($=\{(\eta_1u_1,\ldots,\eta_Iu_I):(u_1,\ldots,u_I)\in U\}$) then the chosen point $\hat u\in U$ must be such that, first, it maximizes $\sum_i\eta_iu_i$ on $U$ and, second, for some $\gamma>0$ it satisfies $\eta_1\hat u_1=\cdots=\eta_I\hat u_I=\gamma$, that is, $\eta_i=\gamma(1/\hat u_i)$ for every $i$. Consider now any $u'\in U$. We have $\sum_i\eta_iu'_i\le\sum_i\eta_i\hat u_i$ and therefore $\sum_i(1/\hat u_i)u'_i\le\sum_i(1/\hat u_i)\hat u_i$. Since $(1/\hat u_1,\ldots,1/\hat u_I)$ is the gradient of the concave function $\sum_i\ln u_i$ at $(\hat u_1,\ldots,\hat u_I)$, this implies $\sum_i\ln u'_i\le\sum_i\ln\hat u_i$ (see Section M.C of the Mathematical Appendix). Hence $\hat u$ maximizes $\sum_i\ln u_i$ on $U$, that is, $\hat u=f_n(U)$.[27] See Figure 22.E.6 for an illustration of the argument. In Exercise 22.E.3 you should show the converse—that the Nash solution is simultaneously utilitarian and egalitarian for appropriate choice of units.

> **[Note 27]**　To repeat in more geometric terms: the hyperplane with normal $(\eta_1,\ldots,\eta_I)$ passing through $\hat u$ leaves $U$ below it (because of the utilitarian property). Thus, it suffices to show that the set $\{u:\sum_i\ln u_i\le\sum_i\ln\hat u_i\}$ lies above the hyperplane. But note that this follows from the fact that, because of the egalitarian property, $(\eta_1,\ldots,\eta_I)$ is proportional to $(1/\hat u_1,\ldots,1/\hat u_I)$, which is the gradient of the concave function $\sum_i\ln u_i$ at $\hat u$.

![Figure 22.E.6](../images/chapter22/fig22E6-nash-rescaling.png)
*Figure 22.E.6 For some rescaling factors ($\eta_1,\eta_2$) the Nash solution is simultaneously egalitarian and utilitarian.*

The Nash solution was proposed by Nash (1950), who also established the notable fact that it is the only solution that satisfies all the conditions so far.

**Proposition 22.E.1:**　The Nash solution is the only bargaining solution that is independent of utility origins and units, Paretian, symmetric, and independent of irrelevant alternatives.[28]

> **[Note 28]**　Note that we do not assume individual rationality explicitly: it turns out to be implied by the other conditions.

**Proof:**　We have already shown in the discussion of Example 22.E.4 that the Nash solution satisfies the properties claimed. To establish the converse, suppose we have a candidate solution $f(\cdot)$ satisfying all the properties. By the independence of utility origins, we can assume, as we have done so far, that $f(\cdot)$ is defined on sets where the threat point has been normalized to the origin. Given now an arbitrary $U$, let $\hat u=f_n(U)$ and consider the sets

$$
U'=\{u\in\mathbb{R}^I:\textstyle\sum_i u_i/\hat u_i\le1\}\qquad\text{and}\qquad U''=\{u\in\mathbb{R}^I:\sum_i u_i\le1\}.
$$

![Figure 22.E.7 (left)](../images/chapter22/fig22E7-nash-characterization.png)
*Figure 22.E.7 (left) The Nash solution is determined uniquely from the independence of utility origins and units, symmetry, Pareto, and independence of irrelevant alternatives properties (Proposition 22.E.1).*

See Figure 22.E.7 for an illustration in the case $I=2$. Note that $U\subset U'$ because the concave function $\sum_i\ln u_i$ has gradient $(1/\hat u_1,\ldots,1/\hat u_I)$ at $\hat u$, the point where it reaches its maximum value in the convex set $U$. The set $U''$ is symmetric and, therefore, by the symmetry and Paretian properties, we conclude that $f(U'')=(1,\ldots,1)$. By the independence of utility units, it then follows that $f(U')=(\hat u_1,\ldots,\hat u_I)=\hat u$ [observe that $u\in U''$ if and only if $(\hat u_1u_1,\ldots,\hat u_Iu_I)\in U'$]. Finally, since $\hat u\in U$ and $U\subset U'$, the independence of irrelevant alternatives property yields $f(U)=\hat u=f_n(U)$, which is the result we wanted. ■

![Figure 22.E.8 (right)](../images/chapter22/fig22E8-kalai-smorodinsky.png)
*Figure 22.E.8 (right) The Kalai–Smorodinsky solution for bargaining problems.*

**Example 22.E.4:**　*Kalai–Smorodinsky Solution*. This will be an example of a solution that does not satisfy the independence of irrelevant alternatives property. It was proposed by Kalai and Smorodinsky (1975). Given a bargaining problem $U\subset\mathbb{R}^I$, denote by $u^i(U)\in\mathbb{R}$ the maximum utility value that agent $i$ could attain by means of some vector in $U\cap\mathbb{R}^I_+$. See Figure 22.E.8 for the case $I=2$. To motivate the solution suppose that agent $i$ has all the bargaining power (i.e., she can make a take-or-leave offer to the remaining agents). Then the outcome would give $u^i(U)$ to agent $i$ and nothing to the remaining ones.[29] Hence, we could regard the numbers $u^i(U)$ as rough measures of the contributions of the respective agents to the cooperative endeavor and argue, perhaps, that if cooperation takes place then the solution should be the Pareto optimal allocation where the utilities of the different agents are proportional to $(u^1(U),\ldots,u^I(U))$; in other words, where utilities are proportional to the expected utilities that would obtain if we chose with equal probability the agent making a take-or-leave offer. This is precisely the Kalai–Smorodinsky solution $f_k(U)$. Its construction is indicated in Figure 22.E.8.

The Kalai–Smorodinsky solution satisfies the Paretian and the symmetry properties. As with the Nash solution, *it does not involve interpersonal comparisons of utilities*. However, it is different from the Nash solution and, therefore (by Proposition 22.E.1), it cannot satisfy the IIA property. In Exercise 22.E.4 you are asked to verify all this. ■

> **[Note 29]**　We neglect cases where the utility vector that gives $u^i(U)$ to agent $i$ and nothing to the remaining ones is Pareto dominated.

![Figure 22.E.9](../images/chapter22/fig22E9-nonmonotonicity.png)
*Figure 22.E.9 Lack of monotonicity of the utilitarian, Nash, and Kalai–Smorodinsky bargaining solutions.*

The conditions summarized so far are by no means an exhaustive list of the properties that have been found to be of interest in the study of the bargaining problem. We conclude with a few informal comments about some others.

　(i) *Linearity, or decomposability, properties*. Suppose that given two bargaining problems, $U\subset\mathbb{R}^I$ and $U'\subset\mathbb{R}^I$, we consider $\alpha U+(1-\alpha)U'\subset\mathbb{R}^I$, for $\alpha\in[0,1]$; we may think of this as, for example, a randomization between the two problems. Then we may want $f(\alpha U+(1-\alpha)U')=\alpha f(U)+(1-\alpha)f(U')$; that is, we may wish that all agents be indifferent between coming to a settlement before or after the resolution of uncertainty. This is a strong requirement, and none of the solutions we have studied satisfies it. In fact, it can be shown that, essentially (i.e., with a few other weak conditions), it is only satisfied by the modified version of the utilitarian solution that does not impose individual rationality. The same conclusion is reached if we consider $U+U'$ and ask that the overall settlement $f(U+U')$ equals the sequential settlement $f(U'+\{f(U)\}),f(U)$. Recall that by the IUO condition the last expression equals $f(U')+f(U)$.

　(ii) *Monotonicity properties*. A bargaining solution $f(\cdot)$ is *monotone* if $f(U)\le f(U')$ whenever $U\subset U'$, that is, if whenever the utility possibility set expands (keeping the threat point fixed at the origin), it is to everyone’s advantage. The monotonicity requirement is stronger than may appear at first sight because the utility possibility set may expand in ways that are very asymmetric across agents. In fact, you can verify in Figure 22.E.9 that neither the utilitarian, nor the Nash, nor the Kalai–Smorodinsky solutions satisfy monotonicity. On the other hand, the egalitarian solution clearly does. In Exercise 22.E.5 you are invited to verify that the egalitarian solution is essentially the only symmetric and Paretian bargaining solution that satisfies the monotonicity condition. In Exercise 22.E.6 you can also check that the Kalai–Smorodinsky solution for $I=2$ is characterized, with the IUO, IUU, P, and S properties, by a certain condition of partial monotonicity.

　(iii) *Consistency properties*. This type of property concerns the mutual fit of the bargaining solutions when we apply them to problems with different numbers of agents. Let $f^I(\cdot)$ be a family of bargaining solutions (one for every set of agents $I$). Suppose, to be specific, that we start with $I=\{1,2,3\}$. Take any $i$, say $i=1$, and imagine that, conditional on final cooperation, we give agent 1 the utility level $f^I_1(U)$, but that after making this commitment we reopen the negotiation between the two remaining agents. These two agents then have to find a settlement between themselves in the set $U'=\{(u_2,u_3):(f^I_1(U),u_2,u_3)\in U\}\subset\mathbb{R}^2$. It is then natural to apply the solution in our family, that is, $f^{I\setminus\{1\}}(U')$. Our family is consistent if $f^{I\setminus\{1\}}(U')=(f^I_2(U),f^I_3(U))$. In words: the renegotiation leads exactly to the outcome of the initial negotiation. The utilitarian and the Nash solution are consistent (in general, any solution obtained by maximizing a generalized utilitarian SWF is consistent; see Exercise 22.E.7). The Kalai–Smorodinsky solution is not (verify this in Exercise 22.E.8). It is an interesting, and nontrivial, fact that the consistency axiom can be used instead of IIA in the characterization of the Nash solution [see Lensberg (1987) and Thomson and Lensberg (1992)].

## 22.F Coalitional Bargaining: The Shapley Value

The analysis of Section 22.E is limited in one important respect: it does not contemplate the possibility of situations intermediate between the full cooperation of all agents and the complete breakdown represented by the threat-point outcome. When there are more than two agents this is definitely restrictive. In this section, we make allowance for the possibility of *partial cooperation* and discuss how this may influence the eventual distribution of the gains from cooperation.

　We are given a set $I$ of agents and we proceed by specifying a possible set of utility outcomes to every potential subset of cooperators $S\subset I$. When $S\neq I$ these utility outcomes are interpreted as a description of what may occur if bargaining breaks down and the members of $S$ end up cooperating among themselves. For the purpose of simplicity, we limit ourselves to the case where utility is comparable across agents (we fix individual units to have the same social utility value) and freely transferable among them. We can then represent the total amount of utility available to the members of $S\subset I$, if they cooperate, by a number $v(S)$ or, equivalently, by the utility possibility set $\{u\in\mathbb{R}^S:\sum_{i\in S}u_i\le v(S)\}$. In cooperative game theory, which we reviewed in Appendix A of Chapter 18, the rule that assigns $v(S)$ to every $S\subset I$ is known as a *game in characteristic form*, a subset $S\subset I$ is usually referred to as a *coalition*, and the number $v(S)$ is known as the *worth* of the coalition $S$.

　The situation in which there are no gains from partial cooperation is captured by a characteristic form where $v(S)=\sum_{i\in S}v(i)$ for every $S\neq I$. When we interpret the vector $(v(1),\ldots,v(I))$ as the threat point, this situation reduces to the bargaining problem studied in Section 22.E. In the current world of transferable utility, the egalitarian, Nash, and Kalai–Smorodinsky bargaining solutions[30] lead to the same proposal: The gains from cooperation should be split equally among the agents; that is, agent $i\in I$ should get

$$
v(i)+\frac{1}{I}\left(v(I)-\sum_{h\in I}v(h)\right).
$$

> **[Note 30]**　The utilitarian solution is not uniquely defined in the transferable utility case.

In fact, any bargaining solution that is independent of utility origins, Paretian, and symmetric makes this recommendation (Exercise 22.F.1).

　The question we will try to answer in this section is the following: *Assume that, in an environment of games in characteristic form, all the members of $I$ decide on cooperation, and therefore on distributing $v(I)$ among themselves. What is then the proper generalization of the equal split solution?* It stands to reason that the solution will have to reflect, in some manner, the numbers $v(S)$, $S\subset I$, since these incorporate the information on how valuable the contribution of a particular agent is compared to that of another.

**Definition 22.F.1:**　Given the set of agents $I$, a *cooperative solution* $f(\cdot)$ is a rule that assigns to every game $v(\cdot)$ in characteristic form a utility allocation $f(v)\in\mathbb{R}^I$ that is feasible for the entire group, that is, such that $\sum_if_i(v)\le v(I)$.

　Reiterating the analytical strategy of Section 22.E, we continue by stating a number of desirable properties for a solution. The first three are merely variations of properties already encountered above.

**Definition 22.F.2:**　The cooperative solution $f(\cdot)$ is *independent of utility origins and of common changes of utility units* if, whenever we have two characteristic forms $v(\cdot)$ and $v'(\cdot)$ such that $v(S)=\beta v'(S)+\sum_{i\in S}\alpha_i$ for every $S\subset I$ and some numbers $\alpha_1,\ldots,\alpha_I$, and $\beta>0$, it follows that $f(v)=\beta f(v')+(\alpha_1,\ldots,\alpha_I)$.

　From now on we assume the property of Definition 22.F.2. Because of it we can, in particular, normalize $v(\cdot)$ to $v(i)=0$ for all $i$.

**Definition 22.F.3:**　The cooperative solution $f(\cdot)$ is *Paretian* if $\sum_if_i(v)=v(I)$, for every characteristic form $v(\cdot)$.

**Definition 22.F.4:**　The cooperative solution $f(\cdot)$ is *symmetric* if the following property holds: Suppose that two characteristic forms, $v(\cdot)$ and $v'(\cdot)$ differ only by a permutation $\pi:I\to I$ of the names of the agents; that is, $v'(S)=v(\pi(S))$ for all $S\subset I$. Then the solution also differs only by this permutation; that is, $f_i(v')=f_{\pi(i)}(v)$ for all $i$.

　The property defined next, in Definition 22.F.5, underlines the fact that we are trying to solve not the welfare-theoretic problem of distributing total utility equitably but rather the more limited problem of distributing equitably the *surplus* that can be attributed to the cooperation among agents, given the realities of the particular bargaining situation captured by the characteristic form.

**Definition 22.F.5:**　The cooperative solution $f(\cdot)$ satisfies the *dummy axiom* if, for all games $v(\cdot)$ and all agents $i$ such that $v(S\cup\{i\})=v(S)$ for all $S\subset I$, we have $f_i(v)=v(i)$ $(=0)$. In words: If agent $i$ is a *dummy* (i.e., does not contribute anything to any coalition), then agent $i$ does not receive any share of the surplus.

　There are a number of cooperative solutions that satisfy the above properties. The most important is the *Shapley value* [proposed by Shapley (1953)]. We refer to Appendix A of Chapter 18 on cooperative game theory for examples, motivation, and extended discussion of this concept. Here we limit ourselves to offering a definition.

　Suppose that we consider an arbitrary ordering of the agents or, formally, an arbitrary permutation $\pi$ of the names $\{1,\ldots,I\}$. Then

$$
g_{v,\pi}(i)=v(\{h:\pi(h)\le\pi(i)\})-v(\{h:\pi(h)<\pi(i)\})
$$

represents how much agent $i$ contributes when she joins the group of her predecessors in the ordering. This is the amount the predecessors would agree to pay $i$ if she had all the negotiating power, that is, if she could make a take-it-or-leave-it offer.[31] Note that $\sum_ig_{v,\pi}(i)=v(I)$ for all permutations $\pi$.

> **[Note 31]**　In other words, an offer that, if rejected by some predecessor, would permanently preclude the possibility of agent $i$ or any successor from joining the coalition of the predecessors. To verify the informal claim that the offer will be $g_{v,\pi}(i)$, determine how much the last agent in the ordering will get and proceed by backward induction.

　The agents do not come to us ordered. They all stand on the same footing. We may account for this by giving every agent the same chance of being in any position, thereby making all positions equally likely. Equivalently, we could take the (equal weighting) average of agent $i$ contributions over all permutations $\pi$ (there are $I!$ of these). This is precisely the Shapley value solution.

**Definition 22.F.6:**　The Shapley value solution $f_s(\cdot)$ is defined by

$$
f_{si}(v)=\frac{1}{I!}\sum_{\pi}g_{v,\pi}(i).\qquad\text{for every }i.
\tag{22.F.1}
$$

　It is simple to verify that $f_s(\cdot)$ satisfies all the properties listed so far (see Exercise 22.F.2). For further discussion, see Exercises 22.F.3 and 22.F.4 (and, to repeat, Appendix A of Chapter 18). In Exercise 22.F.5 we describe another cooperative solution (the nucleolus).

*The Cost-Allocation Problem*

The following discussion is in the nature of an appendix as there is no immediate conceptual connection with the previous material. The link is that we again make use of the Shapley value.[32]

> **[Note 32]**　See Young (1994) for an introductory account to cost-allocation and related problems.

　Suppose that we have a set $I$ of *projects* and that a policy decision to carry them forward has already been taken. For some reason (e.g., accounting or financing rules), the total cost $C(I)$ must be allocated exactly to the different projects; that is, we must specify $(c_1,\ldots,c_I)$ such that $\sum_ic_i=C(I)$. What is a reasonable way to determine such *cost allocation rules*? This is the cost-allocation problem.

　We must first of all emphasize that, from the point of view of first-best optimality, the cost allocation rules *should not* be used to guide investment, that is, to decide which projects to carry out. Loosely speaking, we have seen in Section 16.G that the correct efficiency prices for inputs (note that we can think of projects as inputs to the production function for welfare) do not need to cover total cost exactly (see Exercises 22.F.6 and 22.F.7). Because we wish to avoid the temptation to use cost allocation rules in this way we insist that the set of projects to be implemented be exogenously given.

　An alternative would be to recognize that the cost-covering constraint confers to the welfare problem a second-best nature. That is, we could attempt to maximize social welfare subject to the condition that input (i.e., project) prices must be fixed at levels that exactly cover costs. This approach was taken by Boiteux (1956) in the context of the theory of the regulated firm, and the solution is closely related to Ramsey pricing (see Example 22.B.2 and Exercise 22.F.6).

　Any welfare-theoretic approach, however, would need to use information on individual preferences. If this cannot, or should not, be done, we are still left with an unresolved problem. A suggested approach proceeds then as follows: suppose that we have information on the cost of every subset of projects (this is far from an innocuous demand); that is, we know $C(T)$ for every $T\subset I$. Then, formally, $C(\cdot)$ is a cooperative game in characteristic form and we could resort to the Shapley value as a way to split $C(I)$ among the different projects. An example may help to clarify the point.

**Example 22.F.1:**　This is a favorite example for academics. A professor of economics based in the United States is planning a grand tour of Europe that will take her to three universities, one in Britain (B), one in Spain (S), and one in Germany (G). The total air fare comes to 1600 dollars. How is this to be reimbursed by the three institutions? Suppose that after some research it turns out that $C(\mathrm{B})=C(\mathrm{S})=C(\mathrm{G})=800$, $C(\mathrm{BS})=C(\mathrm{BG})=1000$, and $C(\mathrm{SG})=1400$. The Shapley value calculation (carry it out!) then gives $c_B=400$ and $c_S=c_G=600$. This split does indeed seem to reflect well the comparative ease of managing a side trip to Britain if already going to some of the other destinations. $\blacksquare$

## REFERENCES

d'Aspremont, C., and L. Gevers. (1977). Equity and the informational basis of collective choice. *Review of Economic Studies* **44**: 199–209.

Atkinson, A. (1973). How progressive should income-tax be? In *Economic Justice, Selected Readings*, edited by E. Phelps. London: Penguin Books.

Atkinson, A., and J. Stiglitz. (1980). *Lectures on Public Economics*. New York: McGraw-Hill.

Bergson, A. (1938). A reformulation of certain aspects of welfare economics. *Quarterly Journal of Economics* **52**: 310–34.

Boiteux, M. (1956). Sur la gestion des monopoles publiques astreints à l'équilibre budgétaire. *Econometrica* **24**: 22–40. [Translated in *Journal of Economic Theory* (1991) **3**: 219–40.]

Harsanyi, J. (1955). Cardinal welfare, individual ethics, and interpersonal comparability of utility. *Journal of Political Economy* **61**: 309–21. [Also in Phelps (1973).]

Guesnerie, R. (1995). *A Contribution to the Pure Theory of Taxation*, Cambridge, U.K.: Cambridge University Press.

Kalai, E., and M. Smorodinsky. (1975). Other solutions to Nash's bargaining problem. *Econometrica* **43**: 513–18.

Laffont, J.-J. (1988). *Fundamentals of Public Economics*. Cambridge, Mass.: MIT Press.

Lipsey, R. C., and K. Lancaster. (1956). The general theory of second best. *Review of Economic Studies* **24**: 11–32.

Lensberg, T. (1987). Stability and collective rationality. *Econometrica* **55**: 935–62.

Maskin, E. (1978). A theorem on utilitarianism. *Review of Economic Studies* **42**: 93–96.

Moulin, H. (1988). *Axioms of Cooperative Decision Making*, Cambridge, U.K.: Cambridge University Press.

Nash, J. F. (1950). The bargaining problem. *Econometrica* **28**: 155–62.

Phelps, E., ed. (1973). *Economic Justice, Selected Reading*. London: Penguin Books.

Ramsey, F. (1927). A contribution to the theory of taxation. *Economic Journal* **37**: 47–61.

Rawls, J. (1971). *A Theory of Justice*. Cambridge, Mass.: Harvard University Press.

Roberts, K. (1980). Possibility theorems with interpersonally comparable welfare levels. *Review of Economic Studies* **47**: 409–20.

Roth, A. (1979). *Axiomatic Models of Bargaining*. New York: Springer-Verlag.

Samuelson, P. (1947). *Foundations of Economic Analysis*. Cambridge, Mass.: Harvard University Press.

Sen, A. (1977). On weights and measures: informational constraints in social welfare analysis. *Econometrica* **45**: 1539–72.

Shapley, L. (1953). A value for *n*-person games. In *Contributions to the Theory of Games II*. *Annals of Mathematics Studies*, 28, edited by H. Kuhn, and A. Tucker. Princeton, N.J.: Princeton University Press.

Starrett, D. A. (1988). *Foundations of Public Economics*. Cambridge, U.K.: Cambridge University Press.

Thomson, W., and T. Lensberg. (1992). *The Theory of Bargaining with a Variable Number of Agents*. Cambridge, U.K.: Cambridge University Press.

Thomson, W. (1995). Cooperative models of bargaining. In *Handbook of Game Theory, Vol. II*, edited by R. Aumann, and S. Hart. Amsterdam: North-Holland.

Young, H. P. (1994). *Equity. In Theory and Practice*. Princeton, N.J.: Princeton University Press.

## EXERCISES

**22.B.1**$^{\mathrm{A}}$　Give sufficient conditions for the convexity of the first-best utility possibility set in the context of the exchange economies of Example 22.B.1.

**22.B.2**$^{\mathrm{A}}$　Derive the first-order conditions stated in Example 22.B.2.

**22.B.3**$^{\mathrm{A}}$　Derive the first-order conditions (22.B.2) of Example 22.B.3.

**22.B.4**$^{\mathrm{B}}$　Show as explicitly as you can that the utility possibility set of Example 22.B.4 may not be convex.

**22.C.1**$^{\mathrm{A}}$　Suppose that the utility possibility set $U\subset\mathbb{R}^I$ is symmetric and convex. Show that the social optimum of an increasing, symmetric, strictly concave social welfare function $W(\cdot)$ assigns the same utility values to every agent. [*Note:* A set $U$ is symmetric if $u\in U$ implies $u'\in U$ for any $u'$ obtained from $u$ by a permutation of its entries.] Observe that the same conclusion obtains if $W(\cdot)$ is allowed to be just concave, as in the utilitarian case, but $U$ is required to be strictly convex.

**22.C.2**$^{\mathrm{A}}$　Suppose that we contemplate a decision maker in an original position (or *ex-ante*, or *behind the veil of ignorance*) before the occurrence of a state of the world that will determine which of $I$ possible identities the decision maker will have. There is a finite set $X_i$ of possible final outcomes in identity $i$. Denote $X=X_1\times\cdots\times X_I$.

　(a) Appeal to the theory of state-dependent utility presented in Section 6.E to justify a utility function on $X$ of the form

$$
U(x_1,\ldots,x_I)=u_1(x_1)+\cdots+u_I(x_I).
$$

Interpret and discuss the implications of this utility function for the usage of a purely utilitarian social welfare function.

　(b) Suppose that $X_1=\cdots=X_I$ and the preference relation on $X$ defined by the utility function in (a) is symmetric. What does this imply for the form of the utility function? Discuss and interpret.

**22.C.3**$^{\mathrm{B}}$　We have $N$ final social outcomes and we consider a set of alternatives $X$ that is the set of lotteries over these outcomes. An alternative can be represented by the list of probabilities assigned to the different final outcomes, that is, $p=(p_1,\ldots,p_N)$ where $p_n\ge 0$ for every $n$ and $p_1+\cdots+p_N=1$.

　We assume that we are given a social preference relation $\succcurlyeq$ on $X$ that is continuous and conforms to the independence axiom. Thus, it can be represented by a utility function of the expected utility form

$$
U(p)=u_1p_1+\cdots+u_Np_N.
$$

From now on we assume that this social utility function $U(\cdot)$ defined on $X$ is given.

　(a) Suppose that there are two final outcomes and that they are specified by which of two individuals will receive a certain indivisible object. Suppose also that social preferences are symmetric in the sense that there is social indifference between the lottery that gives the object to individual 1 for sure and the lottery that gives the object to individual 2 for sure. Show that all the lotteries must then be socially indifferent. Discuss and interpret this conclusion. Is it plausible to you? If you wanted to escape from it, how would you do it? What does this all say about the independence axiom as applied to social decisions?

　Suppose now that there are $I$ agents and that in addition to the social utility function $U(\cdot)$ we are also given $I$ individual preference relations $\succcurlyeq_i$ defined on the same set of lotteries $X$. We assume that they are also represented by utility functions of the expected utility form

$$
U_i(p)=u_{1i}p_1+\cdots+u_{Ni}p_N\qquad\text{for }i=1,\ldots,I.
$$

We say that the social utility function $U(\cdot)$ is *Paretian* if we have $U(p)>U(p')$ whenever $U_i(p)>U_i(p')$ for every $i$.

　(b) Consider a case with $N=3$ and $I=2$ and illustrate, in the 2-dimensional simplex of lotteries, how the indifference map of the utility functions of the two agents and of the social utility function fit together when the social utility function is Paretian.

　(c) Exhibit a case where the Paretian condition determines uniquely the social indifference map (recall that we are always assuming the independence axiom for social preferences!). Argue, however, that in general the Paretian condition does not determine uniquely the social indifference map. In fact, exhibit an example where any social utility function is Paretian.

　(d) Argue (you can restrict yourself to $N=3$ and $I=2$) that if the social utility function $U(p)$ is Paretian then it can be written in the form

$$
U(p)=\beta_1U_1(p)+\cdots+\beta_IU_I(p)
$$

where $\beta_i\ge 0$ for every $i$ and $\beta_i\neq 0$ for some $i$. What does this conclusion say for the usage of a purely utilitarian social welfare function? Interpret the $\beta_i$ weights, as well as the fact that they need not be equal across individuals.

**22.C.4**$^{\mathrm{A}}$　The *leximin* ordering, or preference relation, on $\mathbb{R}^I$ has been mentioned in footnote 11 of this chapter when discussing the Rawlsian SWF. It is formally defined as follows. Given a vector $u=(u_1,\ldots,u_I)$ let $u^r\in\mathbb{R}^I$ be the vector that is the *nondecreasing rearrangement* of $u$. That is, the entries of $u^r$ are in nondecreasing order and its numerical values (multiplicities included) are the same as for $u$. We then say that the vector $u$ is at least as good as the vector $\hat{u}$ in the leximin order if $u^r$ is at least as good as $\hat{u}^r$ in the lexicographic ordering introduced in Example 3.C.1.

　(a) Interpet the definition of the leximin as a refinement of the Rawlsian preference relation.

　(b) Show that the leximin ordering cannot be represented by a utility function. It is enough to show this for $I=2$.

　(c) (Harder) Show that the social optimum of a leximin ordering is a Pareto optimum. You can limit yourself to the case $I=3$.

**22.C.5**$^{\mathrm{B}}$　Consider the constant elasticity family of social welfare functions (Example 22.C.4). Argue that $W_\rho(u)\to\mathrm{Min}\ \{u_1,\ldots,u_I\}$ as $\rho\to\infty$.

**22.C.6**$^{\mathrm{A}}$　Suppose that $U$ and $U'$ are utility possibility sets and that we associate with them Pareto optimal utility outcomes $\bar{u}\in U$ and $\bar{u}'\in U'$, respectively. Show graphically that:

　(a) It is possible for $U'$ to pass the strong compensation test over $U$ and yet for the outcome with $U'$ to be worse than the outcome with $U$, as measured by the purely utilitarian SWF.

　(b) If the utility possibility sets are derived from a quasilinear economy and $U'$ passes the weak compensation test over $U$, then it also passes the strong compensation test and, moreover, the outcome for $U'$ is a utilitarian improvement over the outcome for $U$. Is this conclusion valid if we evaluate social welfare by a nonutilitarian SWF?

**22.C.7**$^{\mathrm{B}}$　Construct an explicit example of two Edgeworth box economies, differing only in their distributions of the initial endowments, such that the utility possibility set of each one passes the weak compensation test over the utility possibility set of the other, when the utility outcome in the latter is chosen to correspond to one of its competitive equilibria.

**22.C.8**$^{\mathrm{A}}$　Suppose we have two utility possibility sets $U$, $U'$ with respective outcomes $u\in U$ and $u'\in U'$. We say that $(U',u')$ passes the *Kaldor compensation test* over $(U,u)$ if $U'$ passes the weak compensation test over $(U,u)$ and $U$ *does not* pass the weak compensation test over $(U',u')$.

　(a) For $I=2$, represent graphically a situation where Kaldor comparability is possible and one where it is not.

　(b) Observe that Kaldor comparability is asymmetric. Define your terms.

　(c) Show that Kaldor comparability may not be transitive.

**22.D.1**$^{\mathrm{B}}$　In this exercise we verify the indispensability of the assumptions of Proposition 22.D.1.

　(a) Suppose there are three agents and only two alternatives, that is, $X=\{x,y\}$. The social welfare functional is given by

$$
x\,F(\tilde{u}_1,\tilde{u}_2,\tilde{u}_3)\,y\qquad\text{if and only if}\qquad\tilde{u}_i(x)\ge\tilde{u}_i(y)\text{ for every }i
$$

and

$$
y\,F(\tilde{u}_1,\tilde{u}_2,\tilde{u}_3)\,x\qquad\text{if and only if}\qquad\tilde{u}_i(y)\ge\tilde{u}_i(x)\text{ for at least one }i.
$$

Check that the social preference relation is always complete, that the social welfare functional cannot be represented by means of a social welfare function, and that only the condition on the number of alternatives fails from Proposition 22.D.1.

　(b) Now we have three agents and three alternatives, that is, $X=\{x,y,z\}$. The social welfare functional is given by

$$
x\,F_p(\tilde{u}_1,\ldots,\tilde{u}_I)\,y\,F_p(\tilde{u}_1,\ldots,\tilde{u}_I)\,z
$$

for every $(\tilde{u}_1,\ldots,\tilde{u}_I)\in\mathscr{U}^I$. Show that, again, no representation by means of a social welfare function is possible and that, of the assumptions of Proposition 22.D.1, only the Paretian property fails to be satisfied.

　(c) Exhibit an example in which the only condition of Proposition 22.D.1 that fails to be satisfied is pairwise independence.

**22.D.2**$^{\mathrm{A}}$　Carry out the verification requested in the second paragraph of the proof of Proposition 22.D.1.

**22.D.3**$^{\mathrm{A}}$　In text.

**22.D.4**$^{\mathrm{A}}$　A social welfare functional $F$ is *lexically dictatorial* if there is a list of $n>0$ agents $h_1,\ldots,h_n$ such that the strict preference of $h_1$ prevails socially, the strict preference of $h_2$ prevails among the alternatives for which $h_1$ is indifferent, and so on.

　(a) Show that if $F$ is lexically dictatorial then $F$ is Paretian, is pairwise independent, and does not allow for interpersonal comparisons of utility.

　(b) Under what conditions can a social welfare functional that is lexically dictatorial be generated from a social welfare function?

　(c) Show that if a dictatorial social welfare functional is generated from a social welfare function $W(u)=\sum_ib_iu_i$, then $b_i=0$ for every $i$ distinct from the dictator.

**22.D.5**$^{\mathrm{C}}$　Complete the proof of Arrow's impossibility theorem along the lines suggested in the last paragraph prior to the small-type text at the end of Section 22.D. (Assume that Proposition 22.D.3 is valid under the weakened assumption that $F$ is generated from a social preference relation on $\mathbb{R}^I$.)

**22.D.6**$^{\mathrm{B}}$　This exercise is concerned with social welfare functions satisfying expression (22.D.1).

　(a) Show that the nonsymmetric utilitarian function $W(u)=\sum_ib_iu_i$ can be written in the form (22.D.1).

　(b) Show that if $W(\cdot)$ is symmetric and $g(0)=0$ then $g(\cdot)\ge 0$.

　(c) Show that the symmetric Rawlsian social welfare function $W(u)=\mathrm{Min}\ \{u_1,\ldots,u_I\}$ can be written in the form (22.D.1). What about nonsymmetric Rawlsian social welfare functions? [*Hint:* Check the condition of invariance to common changes of origins.]

　(d) Give other examples satisfying (22.D.1), in particular, examples with $g(\cdot)\ge 0$ and intermediate between the utilitarian and the Rawlsian cases. Interpret them.

　(e) Argue that if in (22.D.1) the function $g(\cdot)$ is homogeneous of degree one and differentiable, then it must be linear (and so we are back to the utilitarian case).

**22.D.7**$^{\mathrm{B}}$　Consider the constant elasticity family of social welfare functions studied in Example 22.C.4.

　(a) Show that the social welfare functionals derived from SWFs in this family are invariant to common changes of units.

　(b) Show that the only members of this family which are also invariant to common changes of origins, and therefore admit a representation in the form (22.D.1), are the purely utilitarian (i.e., $\rho=0$) and the Rawlsian (i.e., $\rho=\infty$).

**22.D.8**$^{\mathrm{B}}$　This is an exercise on the property of invariance to common ordinal transformation.

　(a) Show that the symmetric, Rawlsian social welfare function satisfies the property.

　(b) Show that the anti-Rawlsian function $W(u)=\mathrm{Max}\ \{u_1,\ldots,u_I\}$ also satisfies it.

　(c) Show that the property is satisfied for dictatorial social welfare functionals.

　(d) (Harder) Suppose that $I=2$ and $W(u)=W(u')$ for two vectors $u,u'\in\mathbb{R}^2$, with $u'_1<u_1<u_2<u'_2$. Assume also that $W(\cdot)$ is increasing. Show that the induced social welfare functional cannot be invariant to identical ordinal transformations. From this, argue informally (you can do it graphically) that for $I=2$ a continuous, increasing social welfare function that is also invariant to identical ordinal transformations must be either dictatorial, Rawlsian, or anti-Rawlsian.

**22.E.1**$^{\mathrm{A}}$　Verify that the bargaining solutions in Examples 22.E.1 to 22.E.4 are independent of utility origins, Paretian, symmetric, and individually rational. It is enough if you do so for $I=2$.

**22.E.2**$^{\mathrm{A}}$　State nonsymmetric versions of the four bargaining solutions studied in Section 22.E (egalitarian, utilitarian, Nash, and Kalai–Smorodinsky). Motivate them.

**22.E.3**$^{\mathrm{B}}$　This is an exercise on the Nash solution.

　(a) Verify that for $I=2$, $f_n(U)$ is the boundary point of $U$ through which we can draw a tangent line with the property that its midpoint in the positive orthant is precisely the given boundary point $f_n(U)$.

　(b) Verify that if $U\subset\mathbb{R}^I$ is a bargaining problem then there are rescaling units for the individual utilities with the property that the Nash solution becomes simultaneously egalitarian and utilitarian.

**22.E.4**$^{\mathrm{A}}$　Verify that the Kalai–Smorodinsky solution satisfies the property of independence of utility units but violates the property of independence of irrelevant alternatives. You can restrict yourself to $I=2$.

**22.E.5**$^{\mathrm{B}}$　This is an exercise on the monotonicity property.

　(a) Show that the egalitarian solution is the only bargaining solution that is independent of utility origins, Paretian, symmetric and monotonic. [*Hint:* Consider first a family of symmetric utility possibility sets with linear boundaries. Notice then that for any two sets $U$, $U'$ we always have $U\cap U'\subset U$ and $U\cap U'\subset U'.]

　(b) (Harder) Suppose that $f(\cdot)$ is a bargaining solution that is independent of utility origins, Paretian, and strongly monotonic [if $U\subset U'$ then $f(U)\le f(U')$ and, in addition, if $f(U)$ is interior to $U'$ then $f(U)\ll f(U')$]. Show that there is a curve in $\mathbb{R}^I$ starting at the origin and strictly increasing such that, for every $U$, $f(U)$ is the intersection point of the boundary of $U$ with this curve. You can restrict yourself to the case $I=2$.

**22.E.6**$^{\mathrm{C}}$　Let $I=2$. A bargaining solution $f(\cdot)$ is *partially monotone* if when $U\subset U'$ and $u^i(U)=u^i(U')$, that is, $U'$ expands $U$ only in the direction of agent $j\neq i$, we have $f_j(U')\ge f_j(U)$ for $j\neq i$. Argue that the Kalai–Smorodinsky solution is characterized by the following properties: independence of utility origins and units, Pareto, symmetry, and partial monotonicity. [*Hint:* use sets $U$ such that $U'\subset U$ and $u^1(U)=u^1(U')$, $u^2(U)=u^2(U')$.]

**22.E.7**$^{\mathrm{A}}$　Consider a family of bargaining solutions $f^I(\cdot)$ such that, for every set of agents $I$, $f^I(\cdot)$ is independent of utility origins and is generated by maximizing the social welfare function $\sum_ig(u_i)$ on normalized bargaining problems $U\subset\mathbb{R}^I$, where $g(\cdot)$ is increasing, strictly concave, and independent of the particular $I$ considered. Show that the family $f^I$ is consistent.

**22.E.8**$^{\mathrm{C}}$　Show by example that the Kalai–Smorodinsky solution is not consistent. It is enough to consider three agents and its subgroups of two agents.

**22.E.9**$^{\mathrm{A}}$　This exercise is aimed at showing the independence of the assumptions of Proposition 22.E.1. To this effect, give five examples such that for each of the five assumptions of Proposition 22.E.1 there is one of the examples that violates this assumption but satisfies the remaining four.

**22.E.10**$^{\mathrm{A}}$　Give an example of a utilitarian bargaining solution (Example 22.E.2) that violates the property of independence of irrelevant alternatives. [*Hint:* It suffices to consider $I=2$. Also, the violation should involve sets $U$ that are convex but not strictly convex.]

**22.E.11**$^{\mathrm{C}}$　Go back to the infinite horizon Rubinstein's bargaining model discussed in the Appendix A to Chapter 9 (specifically, Example 9.AA.2). The only modification is that the two agents are risk averse on the amount of money they get. That is, each has an increasing, concave, differentiable utility function $u_i(m_i)$ on the nonnegative amounts of money that they receive. The factor of discount $\delta<1$ is the same for the two agents. Also $u_i(0)=0$. The total amount of money is $m$.

　(a) Write down the equations for a subgame perfect Nash equilibrium (SPNE) *in stationary strategies*. Argue that there is a single configuration of utility payoffs that can be obtained as payoffs of a SPNE in stationary strategies.

　(b) Consider the utility possibility set

$$
U=\{(u_1(m_1),u_2(m_2))\in\mathbb{R}^2:m_1+m_2=m\}-\mathbb{R}^2_+.
$$

Show that if $\delta$ is close to 1 then the payoffs of a SPNE in stationary strategies are nearly equal to the Nash bargaining solution payoffs.

　(c) (Harder) Argue that every payoff configuration of a SPNE can be obtained as the payoff configuration of a SPNE in stationary strategies. Thus, the uniqueness result presented in Example 9.AA.2 extends to the case in which the agents have strictly concave, possibly different, utility functions for money.

**22.F.1**$^{\mathrm{A}}$　Show that in the transferable utility case any bargaining solution that is invariant to independent changes of origin, symmetric, and Paretian divides the gains from cooperation equally among the agents.

**22.F.2**$^{\mathrm{A}}$　Show that the Shapley value cooperative solution presented in Section 22.F satisfies the following properties: invariance to independent changes of utility origins, invariance to common changes of utility units, Paretian, symmetry, and the dummy axiom..

**22.F.3**$^{\mathrm{A}}$　Suppose that for a given set of agents $I$ we take two characteristic forms $v$ and $v'$ and consider their sum $v+v'$; that is, $v+v'$ is the characteristic form where $(v+v')(S)=v(S)+v'(S)$ for every $S\subset I$.

　(a) Verify that the Shapley value is *linear* in the characteristic form; that is, $f_{si}(v+v')=f_{si}(v)+f_{si}(v')$ for all $v$, $v'$ and $i$.

　(b) Interpret the linearity property as a postulate that agents are indifferent to the timing of resolution of uncertainty when we randomize among bargaining situations.

**22.F.4**$^{\mathrm{C}}$　The linearity property of the previous exercise can be restated in a perhaps more intuitive form. We say that a characteristic form $v(\cdot)$ is a *unanimity game* if for some $T\subset I$ we have that $v(S)=v(T)$ if $T\subset S$, and $v(S)=0$ otherwise (thus, the bargaining situations of Section 22.E correspond to $T=I$).

　(a) Show that the independence of utility origins and invariance to common changes of utility units, Pareto, symmetry, and dummy axiom properties imply that, for a unanimity game $v(\cdot)$, any cooperative solution $f(\cdot)$ assigns the values $f_i(v)=(1/T)v(I)$ if $i\in T$, and $f_i(v)=0$ otherwise.

　(b) We say that the cooperative solution $f(\cdot)$ is *weakly linear* if for any $v$ and $v'$ differing only by a unanimity game [i.e., there is $T\subset I$ and $\alpha\in\mathbb{R}$ such that $v'(S)=v(S)+\alpha$ if $T\subset S$, and $v'(S)=v(S)$ otherwise] we have that $f_i(v')=f_i(v)+\alpha/T$ if $i\in T$, and $f_i(v')=f_i(v)$ otherwise. Show that if, in addition to the properties listed in (a), the cooperative solution $f(\cdot)$ is weakly linear, then it is fully linear, that is, $f(v+v')=f(v)+f(v')$ for any two characteristic forms $v$ and $v'$.

　(c) Show that the Shapley value is the only cooperative solution that satisfies the following properties: independence of utility origins and invariance to common changes of utility units, Paretian, symmetry, dummy axiom, and linearity.

**22.F.5**$^{\mathrm{C}}$　In this exercise we describe another cooperative solution for a game in characteristic form: the *nucleolus*. For simplicity we do it for the particular case in which $I=3$, $v(1)=v(2)=v(3)=0$, and $0\le v(S)\le v(I)$, for any group $S$ of two agents.

　Given a utility vector $u=(u_1,u_2,u_3)\ge 0$ and an $S\subset I$ the *excess* of $S$ at $u$ is $e(u,S)=v(S)-\sum_{i\in S}u_i$. We define the *first maximum excess* as $m_1(u)=\mathrm{Max}\ \{e(u,S):1<\#S<3\}$. Choose a two-agent coalition $S$ such that $m_1(u)=e(u,S)$. Then we define the *second maximum excess* as $m_2(u)=\mathrm{Max}\ \{e(u,S'):1<\#S'<3\text{ and }S'\neq S\}$.

　We say that an exactly feasible [i.e., $\sum_{i\in I}u_i=v(I)$] utility profile $u=(u_1,u_2,u_3)\ge 0$ is in the nucleolus if for any other such profile $u'$ we have either $m_1(u)<m_1(u')$ or $m_1(u)=m_1(u')$ and $m_2(u)\le m_2(u')$.

　(a) Show that if $u=(u_1,u_2,u_3)$ is in the nucleolus then either the three excesses for two-agent coalitions are identical or two are identical and the third is larger.

　(b) Show that there is one and only one utility profile in the nucleolus. [*Hint:* Argue first that there is a two-agent coalition $S$ such that $e(u,S)=m_1(u)$ for every profile in the nucleolus.] From now on we refer to this profile as the *nucleolus solution*.

　(c) Argue that the nucleolus solution is symmetric.

　(d) Suppose that agent 1 is a dummy. Then $u_1=0$ at the nucleolus solution.

　(e) Suppose that $\frac{1}{2}v(I)\le v(S)$ for any coalition $S$ of two agents. Show then that at the nucleolus profile the three excesses for two-agent coalitions are identical.

　(f) Compute and compare the Shapley value and the nucleolus for the characteristic form: $v(1)=v(2)=v(3)=0$, $v(\{1,2\})=v(\{1,3\})=4$, $v(\{2,3\})=5$, $v(I)=6$.

　(g) Show that if the core is nonempty (see Appendix A to Chapter 18 for the definition of the core in this context) then the nucleolus utility profile belongs to the core.

**22.F.6**$^{\mathrm{B}}$　Consider a regulated firm that produces an output by means of a cost function $c(q)$. Assuming a quasilinear economy, the consumer surplus generated by $q$ is $S(q)$.

　(a) Suppose that $c(q)$ is strictly concave (i.e., strictly increasing returns to scale). Show that at the first-best price the firm will not cover costs. Conversely, for any $q$ suppose that the price $p(q)$ is determined so that the cost is covered; that is, $p(q)=c(q)/q$. Show that if $q$ is then determined so as to have $p(q)=S'(q)$, we will not reach the first-best optimum. Illustrate graphically.

　(b) Suppose that the quantity produced, $q$, has to be determined under the constraint that with $p=S'(q)$ we have $pq\ge c(q)$. Solve this second-best welfare problem. Illustrate graphically.

　(c) Interpret the units of output as “projects.” For any production decision $q$, what is the cost allocation suggested by the Shapley value?

**22.F.7**$^{\mathrm{C}}$　This exercise is similar to Exercise 22.F.6, except that the firm now produces two outputs under the separable cost functions $c_1(q_1)$, $c_2(q_2)$. The surplus $S_1(q_1)+S_2(q_2)$ is also separable.

　(a) The second-best problem [first studied by Boiteux (1956)] is now richer than in Exercise 22.F.6. Suppose that the quantities $q_1$, $q_2$ have to be determined so that with $p_1=S'(q_1)$ and $p_2=S'(q_2)$ we have $p_1q_1+p_2q_2\ge c_1(q_1)+c_2(q_2)$ (equivalently, at the chosen prices demand must be served and cost covered). Derive first-order conditions for this problem. Make them as similar as possible to the Ramsey formula of Example 22.B.2.

　(b) (Harder) Interpret the units of outputs as projects. Suppose that these units are very small, so that a given production decision $(q_1,q_2)\gg 0$ represents the implementation of many projects of each of the two types. Can you guess, given $(q_1,q_2)$, what is an approximate value for the cost allocation suggested by the Shapley value? [*Hint:* For most orderings of projects, any particular project will have preceding it an almost perfect sample of all the projects.]

　(c) Suppose that for the productions $(\bar{q}_1,\bar{q}_2)$, the Shapley value cost allocation assigns cost per unit of $c_1$ and $c_2$ (note that “projects” of the same type receive the same cost imputation). Suppose also that $c_1=\partial S_1(\bar{q}_1)/\partial q_1$ and $c_2=\partial S_2(\bar{q}_2)/\partial q_2$. Interpret. Argue that, in general, these productions will not correspond to either the first-best or the second-best optima of the problem.
