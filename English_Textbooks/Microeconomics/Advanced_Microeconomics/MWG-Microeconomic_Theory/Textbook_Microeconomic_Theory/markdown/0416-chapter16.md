---
title: "Chapter 16: Equilibrium and Its Basic Welfare Properties"
book: "Mas-Colell, Whinston & Green, Microeconomic Theory"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Microeconomic_Theory.pdf"
pdf_pages: "565-597"
printed_pages: "545-577"
transcribed: "2026-11-13"
---

# CHAPTER 16　Equilibrium and Its Basic Welfare Properties

## 16.A　Introduction

With this chapter, we begin our systematic study of equilibrium in economies where agents act as price takers. We consider a world with $L$ commodities in which consumers and firms interact through a market system. In this market system, a price is quoted for every commodity, and economic agents take these prices as independent of their individual actions.

We concentrate in this chapter on a presentation of the basic welfare properties of equilibria. Some more advanced topics in welfare economics are discussed in Chapter 18 and in Part V.

We begin, in Section 16.B, by specifying the formal model of an economy to be studied here and for the rest of Part IV. Its essential ingredients—commodities, consumers, and firms—we have already encountered in Part I. The remainder of Section 16.B introduces the main concepts that will concern us throughout the chapter. We define first the normative notion of a *Pareto optimal allocation*, an allocation with the property that it is impossible to make any consumer better off without making some other consumer worse off. Then, we present two notions of price-taking equilibrium: *Walrasian (or competitive) equilibrium*, and its generalization, a *price equilibrium with transfers*. The Walrasian equilibrium concept applies to the case of a *private ownership economy*, in which a consumer's wealth is derived from her ownership of endowments and from claims to profit shares of firms. The more general notion of a price equilibrium with transfers allows instead for an arbitrary distribution of wealth among consumers.

The remaining sections of the chapter are devoted to exploring the relationships between these equilibrium concepts and Pareto optimality.

Section 16.C focuses on the statement of the (very weak) conditions implying that every price equilibrium with transfers (and, hence, every Walrasian equilibrium) results in a Pareto optimal allocation. This is the *first fundamental theorem of welfare economics*, a formal expression for competitive market economies of Adam Smith's claimed "invisible hand" property of markets.

In Section 16.D, we study the converse issue. We state conditions (convexity assumptions are the crucial ones) under which every Pareto optimal allocation can be supported as a price equilibrium with transfers. This result is known as the *second fundamental theorem of welfare economics*. It tells us that if its assumptions are satisfied, then through the use of appropriate lump-sum wealth transfers, a welfare authority can, in principle, implement any desired Pareto optimal allocation as a price-taking equilibrium. We also discuss the practical limitations of this result.

In Section 16.E, we introduce the problem of maximizing a *social welfare function* and relate it to the Pareto optimality concept. We uncover a close formal relationship between these two notions of welfare optimality.

Section 16.F reexamines the Pareto optimality concept and associated results by making differentiability assumptions and analyzing first-order conditions. There we see how equilibrium prices can be interpreted as the Lagrange multipliers, or shadow prices, that arise in the associated Pareto optimality problem.

Section 16.G discusses several applications of the concepts and results previously developed. We first present some examples that rely on particular interpretations of the $L$ abstract commodities; one of them concerns the case of *public goods*. We then consider an application of our results to a world with nonconvex production sets, which leads to a brief exposition of the theory of *marginal cost pricing*.

Appendix A deals with some technical issues concerning the boundedness of the set of feasible allocations and the existence of Pareto optima.

Classical accounts of the material at the heart of this chapter are given by Koopmans (1957), Debreu (1959), and Arrow and Hahn (1971).

## 16.B　The Basic Model and Definitions

In this chapter, we study an economy composed of $I > 0$ consumers and $J > 0$ firms in which there are $L$ commodities. These $L$ commodities can be given many possible interpretations; we discuss some examples in Section 16.G.

Each consumer $i = 1, \dots, I$ is characterized by a consumption set $X_i \subset \mathbb{R}^L$ and a preference relation $\succcurlyeq_i$ defined on $X_i$. We assume that these preferences are rational (i.e., complete and transitive). Chapters 1 to 3 provide an extensive discussion of these concepts.

Each firm $j = 1, \dots, J$ is characterized by a technology, or production set, $Y_j \subset \mathbb{R}^L$. We assume that every $Y_j$ is nonempty and closed. See Chapter 5 for a discussion of production sets and their properties.

The initial resources of commodities in the economy—that is, the economy's *endowments*—are given to us by a vector $\bar\omega = (\bar\omega_1, \dots, \bar\omega_L) \in \mathbb{R}^L$.

Thus, the basic data on preferences, technologies, and resources for this economy are summarized by $\left((\{X_i, \succcurlyeq_i\})_{i=1}^{I}, \{Y_j\}_{j=1}^{J}, \bar\omega\right)$.

The Edgeworth box pure exchange economy discussed in Section 15.B, for example, corresponds to the case in which $L = 2$, $I = 2$, $X_1 = X_2 = \mathbb{R}^2_+$, $J = 1$, and $Y_1 = -\mathbb{R}^2_+$ (the disposal technology). More generally, we say that an economy is a *pure exchange economy* if its only technological possibility is that of free disposal, that is, if $Y_j = -\mathbb{R}^L_+$ for all $j = 1, \dots, J$.

**Definition 16.B.1:**　An *allocation* $(x, y) = (x_1, \dots, x_I, y_1, \dots, y_J)$ is a specification of a consumption vector $x_i \in X_i$ for each consumer $i = 1, \dots, I$ and a production vector $y_j \in Y_j$ for each firm $j = 1, \dots, J$. An allocation $(x, y)$ is *feasible* if $\sum_i x_{\ell i} = \bar\omega_\ell + \sum_j y_{\ell j}$ for every commodity $\ell$. That is, if

$$
\sum_i x_i = \bar\omega + \sum_j y_j.
\tag{16.B.1}
$$

We denote the set of feasible allocations by

$$
A = \left\{(x, y) \in X_1 \times \cdots \times X_I \times Y_1 \times \cdots \times Y_J: \sum_i x_i = \bar\omega + \sum_j y_j\right\} \subset \mathbb{R}^{L(I+J)}.
$$

The notion of a socially desirable outcome that we focus on is that of a *Pareto optimal allocation*.

**Definition 16.B.2:**　A feasible allocation $(x, y)$ is *Pareto optimal* (or *Pareto efficient*) if there is no other allocation $(x', y') \in A$ that *Pareto dominates* it, that is, if there is no feasible allocation $(x', y')$ such that $x'_i \succcurlyeq_i x_i$ for all $i$ and $x'_i \succ_i x_i$ for some $i$.

An allocation is Pareto optimal if there is no waste: It is impossible to make any consumer strictly better off without making some other consumer worse off. Note that the Pareto optimality concept does not concern itself with distributional issues. For example, in a pure exchange economy, an allocation that gives all of society's endowments to one consumer who has strongly monotone preferences is necessarily Pareto optimal.

In Appendix A, we provide conditions on the primitives of the economy implying that the set of feasible allocations $A$ is nonempty, closed, and bounded and that Pareto optimal allocations exist.

*Private Ownership Economies*

Throughout Part IV, we study the properties of competitive *private ownership economies*. In such economies, every good is traded in a market at publicly known prices that consumers and firms take as unaffected by their own actions. Consumers trade in the marketplace to maximize their well-being, and firms produce and trade to maximize profits. The wealth of consumers is derived from individual endowments of commodities and from ownership claims (*shares*) to the profits of the firms, which are therefore thought of as being owned by consumers.[1]

Formally, consumer $i$ has an initial endowment vector of commodities $\omega_i \in \mathbb{R}^L$ and a claim to a share $\theta_{ij} \in [0, 1]$ of the profits of firm $j$ (where $\bar\omega = \sum_i \omega_i$ and $\sum_i \theta_{ij} = 1$ for every firm $j$). Thus, the basic preference, technological, resource, and ownership data of a private ownership economy are summarized by $\left((\{X_i, \succcurlyeq_i\})_{i=1}^{I}, \{Y_j\}_{j=1}^{J}, \{(\omega_i, \theta_{i1}, \dots, \theta_{iJ})\}_{i=1}^{I}\right)$.

The notion of a price-taking equilibrium for a competitive private ownership economy is that of a *Walrasian equilibrium*.

**Definition 16.B.3:**　Given a private ownership economy specified by $\left((\{X_i, \succcurlyeq_i\})_{i=1}^{I}, \{Y_j\}_{j=1}^{J}, \{(\omega_i, \theta_{i1}, \dots, \theta_{iJ})\}_{i=1}^{I}\right)$, an allocation $(x^*, y^*)$ and a price vector $p = (p_1, \dots, p_L)$ constitute a *Walrasian* (or *competitive*) *equilibrium* if:

(i) For every $j$, $y_j^*$ maximizes profits in $Y_j$; that is,

$$
p \cdot y_j \le p \cdot y_j^* \qquad \text{for all } y_j \in Y_j.
$$

(ii) For every $i$, $x_i^*$ is maximal for $\succcurlyeq_i$ in the budget set[2]

$$
\left\{x_i \in X_i: p \cdot x_i \le p \cdot \omega_i + \sum_j \theta_{ij}\, p \cdot y_j^*\right\}.
$$

(iii) $\sum_i x_i^* = \bar\omega + \sum_j y_j^*$.

Condition (i) of Definition 16.B.3 says that at a Walrasian equilibrium, firms are maximizing their profits given the equilibrium prices $p$. The logic of profit maximization is examined extensively in Chapter 5. Condition (ii) says that consumers are maximizing their well-being given, first, the equilibrium prices and, second, the wealth derived from their holdings of commodities and from their shares of profits. See Chapter 3 for extensive discussion of preference maximization. Finally, condition (iii) says that markets must clear at an equilibrium; that is, all consumers and firms must be able to achieve their desired trades at the going market prices.

*Price Equilibria with Transfers*

The aim of this chapter is to relate the idea of Pareto optimality to supportability by means of price-taking behavior. To this end, it is useful to introduce a notion of equilibrium that allows for a more general determination of consumers' wealth levels than that in a private ownership economy. By way of motivation, we can imagine a situation where a social planner is able to carry out (lump-sum) redistributions of wealth, and where society's aggregate wealth can therefore be redistributed among consumers in any desired manner.

**Definition 16.B.4:**　Given an economy specified by $\left((\{X_i, \succcurlyeq_i\})_{i=1}^{I}, \{Y_j\}_{j=1}^{J}, \bar\omega\right)$, an allocation $(x^*, y^*)$ and a price vector $p = (p_1, \dots, p_L)$ constitute a *price equilibrium with transfers* if there is an assignment of wealth levels $(w_1, \dots, w_I)$ with $\sum_i w_i = p \cdot \bar\omega + \sum_j p \cdot y_j^*$ such that

(i) For every $j$, $y_j^*$ maximizes profits in $Y_j$; that is,

$$
p \cdot y_j \le p \cdot y_j^* \qquad \text{for all } y_j \in Y_j.
$$

(ii) For every $i$, $x_i^*$ is maximal for $\succcurlyeq_i$ in the budget set

$$
\{x_i \in X_i: p \cdot x_i \le w_i\}.
$$

(iii) $\sum_i x_i^* = \bar\omega + \sum_j y_j^*$.

The concept of a price equilibrium with transfers requires only that there be *some* wealth distribution such that allocation $(x^*, y^*)$ and price vector $p \in \mathbb{R}^L$ constitute an equilibrium. It captures the idea of price-taking market behavior without any supposition about the determination of consumers' wealth levels. Note that a Walrasian equilibrium is a special case of an equilibrium with transfers. It amounts to the case in which, for every $i$, consumer $i$'s wealth level is determined by the initial endowment vector $\omega_i$ and by the profit shares $(\theta_{i1}, \dots, \theta_{iJ})$ without any further wealth transfers, that is, where $w_i = p \cdot \omega_i + \sum_j \theta_{ij}\, p \cdot y_j^*$ for all $i = 1, \dots, I$.

> **[Note 1]**　Recall from Section 5.G that, under our present assumptions, the consumer-owners of a firm are unanimously in favor of the objective of profit maximization.

> **[Note 2]**　The terminology "$x_i$ is maximal for $\succcurlyeq_i$ in set $B$" means that $x_i$ is a preference-maximizing choice for consumer $i$ in the set $B$; that is, $x_i \in B$ and $x_i \succcurlyeq_i x'_i$ for all $x'_i \in B$.
## 16.C　The First Fundamental Theorem of Welfare Economics

The first fundamental theorem of welfare economics states conditions under which any price equilibrium with transfers, and in particular any Walrasian equilibrium, is a Pareto optimum. For competitive market economies, it provides a formal and very general confirmation of Adam Smith's asserted "invisible hand" property of the market. A single, very weak assumption, the *local nonsatiation of preferences* (see Section 3.B), is all that is required for the result. Notably, we need not appeal to any convexity assumption whatsoever.

Recall the definition of locally nonsatiated preferences from Section 3.B (Definition 3.B.3).

**Definition 16.C.1:**　The preference relation $\succcurlyeq_i$ on the consumption set $X_i$ is *locally nonsatiated* if for every $x_i \in X_i$ and every $\varepsilon > 0$, there is an $x_i' \in X_i$ such that $\|x_i' - x_i\| \le \varepsilon$ and $x_i' \succ_i x_i$.

Intuitively, the local nonsatiation condition will be satisfied if there are some desirable commodities. Note also a significant implication of the condition: if $\succcurlyeq_i$ is continuous and locally nonsatiated, then any closed consumption set $X_i$ must be unbounded. Otherwise, there would by necessity exist a global (hence, local) satiation point (see Exercise 16.C.1).

**Proposition 16.C.1:**　(*First Fundamental Theorem of Welfare Economics*) If preferences are locally nonsatiated, and if $(x^*, y^*, p)$ is a price equilibrium with transfers, then the allocation $(x^*, y^*)$ is Pareto optimal. In particular, any Walrasian equilibrium allocation is Pareto optimal.

**Proof:**　Suppose that $(x^*, y^*, p)$ is a price equilibrium with transfers and that the associated wealth levels are $(w_1, \dots, w_I)$. Recall that $\sum_i w_i = p\cdot\bar\omega + \sum_j p\cdot y_j^*$.

The preference maximization part of the definition of a price equilibrium with transfers [i.e., part (ii) of Definition 16.B.4] implies that

$$
\text{If } x_i \succ_i x_i^* \text{ then } p\cdot x_i > w_i. \tag{16.C.1}
$$

That is, anything that is strictly preferred by consumer $i$ to $x_i^*$ must be unaffordable to her. The significance of the local nonsatiation condition for the purpose at hand is that with it (16.C.1) implies an additional property:

$$
\text{If } x_i \succcurlyeq_i x_i^* \text{ then } p\cdot x_i \ge w_i. \tag{16.C.2}
$$

That is, anything that is at least as good as $x_i^*$ is at best just affordable. This property is easily verified (you are asked to do so in Exercise 16.C.2).

Now consider an allocation $(x, y)$ that Pareto dominates $(x^*, y^*)$. That is, $x_i \succcurlyeq_i x_i^*$ for all $i$ and $x_i \succ_i x_i^*$ for some $i$. By (16.C.2), we must have $p\cdot x_i \ge w_i$ for all $i$, and by (16.C.1) $p\cdot x_i > w_i$ for some $i$. Hence,

$$
\sum_i p\cdot x_i > \sum_i w_i = p\cdot\bar\omega + \sum_j p\cdot y_j^*.
$$

Moreover, because $y_j^*$ is profit maximizing for firm $j$ at price vector $p$, we have $p\cdot\bar\omega + \sum_j p\cdot y_j^* \ge p\cdot\bar\omega + \sum_j p\cdot y_j$. Thus,

$$
\sum_i p\cdot x_i > p\cdot\bar\omega + \sum_j p\cdot y_j. \tag{16.C.3}
$$

But then $(x, y)$ cannot be feasible. Indeed, $\sum_i x_i = \bar\omega + \sum_j y_j$ implies $\sum_i p\cdot x_i = p\cdot\bar\omega + \sum_j p\cdot y_j$, which contradicts (16.C.3). We conclude that the equilibrium allocation $(x^*, y^*)$ must be Pareto optimal. $\blacksquare$

![Figure 16.C.1](../images/chapter16/fig16C1-price-equilibrium-not-pareto.png)

*Figure 16.C.1　A price equilibrium with transfers that is not a Pareto optimum.*

The central idea in the proof of Proposition 16.C.1 can be put as follows: At any feasible allocation $(x, y)$, the total cost of the consumption bundles $(x_1, \dots, x_I)$, evaluated at prices $p$, must be equal to the social wealth at those prices, $p\cdot\bar\omega + \sum_j p\cdot y_j$. Moreover, because preferences are locally nonsatiated, if $(x, y)$ Pareto dominates $(x^*, y^*)$ then the total cost of consumption bundles $(x_1, \dots, x_I)$ at prices $p$, and therefore the social wealth at those prices, must exceed the total cost of the equilibrium consumption allocation $p\cdot(\sum_i x_i^*) = p\cdot\bar\omega + \sum_j p\cdot y_j^*$. But by the profit-maximization of Definition 16.B.4, there are no technologically feasible production levels that attain a value of social wealth at prices $p$ in excess of $p\cdot\bar\omega + \sum_j p\cdot y_j^*$.

The importance of the nonsatiation assumption for the result can be seen in Figure 16.C.1, which depicts an Edgeworth box where local nonsatiation fails for consumer 1 (note that consumer 1's indifference "curve" is thick) and where the allocation $x^*$, a price equilibrium for the price vector $p = (p_1, p_2)$ (you should verify this), is not Pareto optimal. Consumer 1 is indifferent about a move to allocation $x$, and consumer 2, having strongly monotone preferences, is strictly better off. (See Exercise 16.C.3 for a first welfare theorem compatible with satiation.)

Two points about Proposition 16.C.1 should be noted. First, although the result may appear to follow from very weak hypotheses, our theoretical structure already incorporates two strong assumptions: *universal price quoting of commodities* (market completeness) and *price taking* by economic agents. In Part III, we studied a number of circumstances (externalities, market power, and asymmetric information) in which these conditions are not satisfied and market equilibria fail to be Pareto optimal. Second, the first welfare theorem is entirely silent about the desirability of the equilibrium allocation from a distributional standpoint. In Section 16.D, we study the second fundamental theorem of welfare economics. That result, a partial converse to the first welfare theorem, gives us conditions under which any desired distributional aims can be achieved through the use of competitive (price-taking) markets.

## 16.D　The Second Fundamental Theorem of Welfare Economics

The second fundamental welfare theorem gives conditions under which a Pareto optimum allocation can be supported as a price equilibrium with transfers. It is a converse of the first welfare theorem in the sense that it tells us that, under its assumptions, we can achieve any desired Pareto optimal allocation as a market-based equilibrium using an appropriate lump-sum wealth distribution scheme.

The second welfare theorem is more delicate than the first, and its validity requires additional assumptions. To see this, reconsider some of the examples discussed in Chapter 15. In Figure 15.C.3 (a) we saw that in a one-consumer, one-firm economy a Pareto optimal allocation may not be supportable as an equilibrium if the firm's technology is not convex. Figure 15.B.14 depicted a similar failure in a two-consumer Edgeworth box economy where the preferences of one consumer were not convex. Both figures suggest that the assumption of convexity will have to play a central role in establishing the second welfare theorem. Notice that convexity was not appealed to in any way for the first welfare theorem in Section 16.C.

The Edgeworth box of Figure 15.B.10(a) illustrates a different type of failure of supportability by means of prices. In that figure, both consumers have convex preferences, but the Pareto optimal allocation $(\omega_1, \omega_2)$ cannot be supported as a price equilibrium with transfers; $\omega_2$ is an optimal demand for consumer 2 for any price vector $p = (p_1, p_2) \ge 0$ when her wealth is $w_2 = p\cdot\omega_2$, but $\omega_1$ is an optimal demand for consumer 1 for no price vector $p \ge 0$ and wealth level $w_1$.

It is convenient to tackle the problems raised by these two types of examples in two steps. The first step consists of establishing a version of the second fundamental theorem in which the sort of failure arising in Figure 15.B.10(a) is allowed. This is accomplished by defining the concept of a *price quasiequilibrium with transfers*, a weakening of the notion of a price equilibrium with transfers. We prove that if all preferences and technologies are convex, any Pareto optimal allocation can be achieved as a price quasiequilibrium with transfers. The second step consists of giving sufficient conditions for a price quasiequilibrium to be a full-fledged equilibrium. This division of labor is convenient because the first step is very general and isolates the central role of convexity, whereas the assumptions for the second step tend to be more special, often being tailored to the particulars of the model under consideration.

The definition of a quasiequilibrium with transfers, Definition 16.D.1, is identical to Definition 16.B.4 except that the preference maximization condition that anything preferred to $x_i^*$ must cost more than $w_i$ (i.e., "if $x_i \succ_i x_i^*$, then $p\cdot x_i > w_i$") is replaced by the weaker requirement that anything preferred to $x_i^*$ cannot cost less than $w_i$ (i.e., "if $x_i \succ_i x_i^*$, then $p\cdot x_i \ge w_i$").

**Definition 16.D.1:**　Given an economy specified by $((X_i, \succcurlyeq_i)_{i=1}^I, \{Y_j\}_{j=1}^J, \bar\omega)$, an allocation $(x^*, y^*)$ and a price vector $p = (p_1, \dots, p_L) \neq 0$ constitute a *price quasiequilibrium with transfers* if there is an assignment of wealth levels $(w_1, \dots, w_I)$ with $\sum_i w_i = p\cdot\bar\omega + \sum_j p\cdot y_j^*$ such that

　(i) For every $j$, $y_j^*$ maximizes profits in $Y_j$; that is,

$$
p\cdot y_j \le p\cdot y_j^* \qquad \text{for all } y_j \in Y_j.
$$

　(ii) For every $i$, if $x_i \succ_i x_i^*$, then $p\cdot x_i \ge w_i$.

　(iii) $\sum_i x_i^* = \bar\omega + \sum_j y_j^*$.

Part (ii) of Definition 16.D.1 is implied by the preference maximization condition of the definition of a price equilibrium with transfers [part (ii) of Definition 16.B.4]: If $x_i^*$ is preference maximizing in the set $\{x_i \in X_i: p\cdot x_i \le w_i\}$, then no $x_i \succ_i x_i^*$ with $p\cdot x_i < w_i$ can exist. Hence, any price equilibrium with transfers is a price quasiequilibrium with transfers. However, as we discuss later in this section, the converse is not true.

Note also that when consumers' preferences are locally nonsatiated, part (ii) of Definition 16.D.1 implies $p\cdot x_i^* \ge w_i$ for every $i$.[3] In addition, from part (iii), we get $\sum_i p\cdot x_i^* = p\cdot\bar\omega + \sum_j p\cdot y_j^* = \sum_i w_i$. Therefore, under the assumption of locally nonsatiated preferences, which we always make, we must have $p\cdot x_i^* = w_i$ for every $i$. This means that we could just as well not mention the $w_i$'s explicitly and replace part (ii) of Definition 16.D.1 by

　(ii′) If $x_i \succ_i x_i^*$ then $p\cdot x_i \ge p\cdot x_i^*$.

That is, allocation $(x^*, y^*)$ and price vector $p$ constitute a price quasiequilibrium with transfers if and only if conditions (i), (ii′), and (iii) hold.[4] Moreover, with locally nonsatiated preferences, condition (ii′) is equivalent to saying that $x_i^*$ is expenditure minimizing on the set $\{x_i \in X_i: x_i \succcurlyeq_i x_i^*\}$ (see Exercise 16.D.1). Thus, our discussion later in this section of the conditions under which a price quasiequilibrium with transfers is a price equilibrium with transfers can be interpreted in the locally nonsatiated case as providing conditions under which expenditure minimization on the set $\{x_i \in X_i: x_i \succcurlyeq_i x_i^*\}$ implies preference maximization on the set $\{x_i \in X_i: p\cdot x_i \le p\cdot x_i^*\} = \{x_i \in X_i: p\cdot x_i \le w_i\}$. $\blacksquare$

> **[Note 3]**　To see this, observe that if preferences are locally nonsatiated and $p\cdot x_i^* < w_i$, then close to $x_i^*$ there is an $x_i$ with $x_i \succ_i x_i^*$ and $p\cdot x_i < w_i$, contradicting condition (ii) of Definition 16.D.1.

> **[Note 4]**　A similar observation applies, incidentally, to the definition of price equilibrium with transfers (Definition 16.B.4). If preferences are locally nonsatiated, we get an equivalent definition by not referring explicitly to the $w_i$'s and replacing part (ii) of the definition by (ii′): If $x_i \succ_i x_i^*$ then $p\cdot x_i > p\cdot x_i^*$. Thus, in this locally nonsatiated case, condition (ii′) says that $x_i^*$ is preference maximizing on $\{x_i \in X_i: p\cdot x_i \le p\cdot x_i^*\}$.

Proposition 16.D.1 states a version of the second fundamental welfare theorem.

**Proposition 16.D.1:**　(*Second Fundamental Theorem of Welfare Economics*) Consider an economy specified by $((X_i, \succcurlyeq_i)_{i=1}^I, \{Y_j\}_{j=1}^J, \bar\omega)$, and suppose that every $Y_j$ is convex and every preference relation $\succcurlyeq_i$ is convex [i.e., the set $\{x_i' \in X_i: x_i' \succ_i x_i\}$ is convex for every $x_i \in X_i$] and locally nonsatiated. Then, for every Pareto optimal allocation $(x^*, y^*)$, there is a price vector $p = (p_1, \dots, p_L) \neq 0$ such that $(x^*, y^*, p)$ is a price quasiequilibrium with transfers.

**Proof:**　In its essence, the proof is just an application of the separating hyperplane theorem for convex sets (see Section M.G. of the Mathematical Appendix). To facilitate comprehension, we organize the proof into a number of small steps.

We begin by defining, for every $i$, the set $V_i$ of consumptions preferred to $x_i^*$, that is, $V_i = \{x_i \in X_i: x_i \succ_i x_i^*\} \subseteq \mathbb{R}^L$. Then define

$$
V = \sum_i V_i = \Big\{ \sum_i x_i \in \mathbb{R}^L: x_1 \in V_1, \dots, x_I \in V_I \Big\}
$$

and

$$
Y = \sum_j Y_j = \Big\{ \sum_j y_j \in \mathbb{R}^L: y_1 \in Y_1, \dots, y_J \in Y_J \Big\}.
$$

Thus, $V$ is the set of aggregate consumption bundles that could be split into $I$ individual consumptions, each preferred by its corresponding consumer to $x_i^*$.[5] The set $Y$ is simply the aggregate production set. Note that the set $Y + \{\bar\omega\}$, which geometrically is the aggregate production set with its origin shifted to $\bar\omega$, is the set of aggregate bundles producible with the given technology and endowments and usable, in principle, for consumption.

*Step 1: Every set $V_i$ is convex.*　Suppose that $x_i \succ_i x_i^*$ and $x_i' \succ_i x_i^*$. Take $0 \le \alpha \le 1$. We want to prove that $\alpha x_i + (1 - \alpha)x_i' \succ_i x_i^*$. Because preferences are complete, we can assume without loss of generality that $x_i \succcurlyeq_i x_i'$. Therefore, by convexity of preferences, we have $\alpha x_i + (1 - \alpha)x_i' \succcurlyeq_i x_i'$, which by transitivity yields the desired conclusion: $\alpha x_i + (1 - \alpha)x_i' \succ_i x_i^*$ [recall part (iii) of Proposition 1.B.1].

*Step 2: The sets $V$ and $Y + \{\bar\omega\}$ are convex.*　This is just a general, and easy-to-prove, mathematical fact: The sum of any two (and therefore any number of) convex sets is convex.

*Step 3: $V \cap (Y + \{\bar\omega\}) = \emptyset$.*　This is a consequence of the Pareto optimality of $(x^*, y^*)$. If there were a vector both in $V$ and in $Y + \{\bar\omega\}$, then this would mean that with the given endowments and technologies it would be possible to produce an aggregate vector that could be used to give every consumer $i$ a consumption bundle that is preferred to $x_i^*$.

*Step 4: There is $p = (p_1, \dots, p_L) \neq 0$ and a number $r$ such that $p\cdot z \ge r$ for every $z \in V$ and $p\cdot z \le r$ for every $z \in Y + \{\bar\omega\}$.*　This follows directly from the separating hyperplane theorem (see Section M.G. the Mathematical Appendix). It is illustrated in Figure 16.D.1.

![Figure 16.D.1](../images/chapter16/fig16D1-separation-argument.png)

*Figure 16.D.1　The separation argument in the proof of the second welfare theorem.*

*Step 5: If $x_i \succcurlyeq_i x_i^*$ for every $i$ then $p\cdot(\sum_i x_i) \ge r$.*　Suppose that $x_i \succcurlyeq_i x_i^*$ for every $i$. By local nonsatiation, for each consumer $i$ there is a consumption bundle $\hat x_i$ arbitrarily close to $x_i$ such that $\hat x_i \succ_i x_i$, and therefore $\hat x_i \in V_i$. Hence, $\sum_i \hat x_i \in V$, and so $p\cdot(\sum_i \hat x_i) \ge r$, which, taking the limit as $\hat x_i \to x_i$, gives $p\cdot(\sum_i x_i) \ge r$.[5]

> **[Note 5]**　Geometrically, what we have done here is show that the set $\sum_i \{x_i \in X_i: x_i \succcurlyeq_i x_i^*\}$ is contained in the closure of $V$ (see Section M.F. of the Mathematical Appendix for this concept), which, in turn, is contained in the half-space $\{v \in \mathbb{R}^L: p\cdot v \ge r\}$.

*Step 6: $p\cdot(\sum_i x_i^*) = p\cdot(\bar\omega + \sum_j y_j^*) = r$.*　Because of step 5, we have $p\cdot(\sum_i x_i^*) \ge r$. On the other hand, $\sum_i x_i^* = \sum_j y_j^* + \bar\omega \in Y + \{\bar\omega\}$, and therefore $p\cdot(\sum_i x_i^*) \le r$. Thus, $p\cdot(\sum_i x_i^*) = r$. Since $\sum_i x_i^* = \bar\omega + \sum_j y_j^*$, we also have $p\cdot(\bar\omega + \sum_j y_j^*) = r$.

*Step 7: For every $j$, we have $p\cdot y_j \le p\cdot y_j^*$ for all $y_j \in Y_j$.*　For any firm $j$ and $y_j \in Y_j$, we have $y_j + \sum_{h \neq j} y_h^* \in Y$. Therefore,

$$
p\cdot\Big(\bar\omega + y_j + \sum_{h \neq j} y_h^*\Big) \le r = p\cdot\Big(\bar\omega + y_j^* + \sum_{h \neq j} y_h^*\Big).
$$

Hence, $p\cdot y_j \le p\cdot y_j^*$.

*Step 8: For every $i$, if $x_i \succ_i x_i^*$, then $p\cdot x_i \ge p\cdot x_i^*$.*　Consider any $x_i \succ_i x_i^*$. Because of steps 5 and 6, we have

$$
p\cdot\Big(x_i + \sum_{k \neq i} x_k^*\Big) \ge r = p\cdot\Big(x_i^* + \sum_{k \neq i} x_k^*\Big).
$$

Hence, $p\cdot x_i \ge p\cdot x_i^*$.

*Step 9: The wealth levels $w_i = p\cdot x_i^*$ for $i = 1, \dots, I$ support $(x^*, y^*, p)$ as a price quasiequilibrium with transfers.*　Conditions (i) and (ii) of Definition 16.D.1 follow from steps 7 and 8; condition (iii) follows from the feasibility of the Pareto optimal allocation $(x^*, y^*)$. $\blacksquare$

In Exercise 16.D.2, you are asked to show that the local nonsatiation condition is required in Proposition 16.D.1.

When will a price quasiequilibrium with transfers be a price equilibrium with transfers? The example in Figure 15.B.10(a), reproduced in Figure 16.D.2, indicates that there is indeed a problem. Figure 16.D.2 depicts the quasiequilibrium associated with the Pareto optimal allocation labeled $x^*$. The unique price vector (normalizing $p_1 = 1$) that supports $x^*$ as a quasiequilibrium allocation is $p = (1, 0)$; the associated wealth levels are $w_1 = p\cdot x_1^* = (1, 0)\cdot(0, x_{21}^*) = 0$ and $w_2 = p\cdot x_2^*$. However, although the consumption bundle $x_1^*$ satisfies part (ii) of Definition 16.D.1 (indeed, $p\cdot x_1 \ge 0 = w_1$ for any $x_1 \ge 0$), it is not consumer 1's preference-maximizing bundle in her budget set $\{(x_{11}, x_{21}) \in \mathbb{R}_+^2: (1, 0)\cdot(x_{11}, x_{21}) \le 0\} = \{(x_{11}, x_{21}) \in \mathbb{R}_+^2: x_{11} = 0\}$.

![Figure 16.D.2](../images/chapter16/fig16D2-quasi-equilibrium-not-equilibrium.png)

*Figure 16.D.2　A price quasi-equilibrium that is not a price equilibrium.*

![Figure 16.D.3](../images/chapter16/fig16D3-cheaper-consumption.png)

*Figure 16.D.3　Suppose there exists a "cheaper consumption" (an $x_i' \in X_i$ such that $p\cdot x_i' < w_i$). Then if the preferred set does intersect the budget set ($p\cdot x_i \le w_i$ for some $x_i \succ_i x_i^*$), it follows that the preferred set does intersect the interior of the budget set ($p\cdot x_i < w_i$ for some $x_i \succ_i x_i^*$).*

An important feature of the example just discussed, however, is that consumer 1's wealth level at the quasiequilibrium is zero. As we shall see, this is key to the failure of the quasiequilibrium to be an equilibrium. Our next result provides a sufficient condition under which the condition "$x_i \succ_i x_i^*$ implies $p\cdot x_i \ge w_i$" is equivalent to the preference maximization condition "$x_i \succ_i x_i^*$ implies $p\cdot x_i > w_i$."

**Proposition 16.D.2:**　Assume that $X_i$ is convex and $\succcurlyeq_i$ is continuous. Suppose also that the consumption vector $x_i^* \in X_i$, the price vector $p$, and the wealth level $w_i$ are such that $x_i \succ_i x_i^*$ implies $p\cdot x_i \ge w_i$. Then, if there is a consumption vector $x_i' \in X_i$ such that $p\cdot x_i' < w_i$ [a *cheaper consumption* for $(p, w_i)$], it follows that $x_i \succ_i x_i^*$ implies $p\cdot x_i > w_i$.[6]

**Proof:**　The idea of the proof is indicated in Figure 16.D.3 (where we take $p\cdot x_i^* = w_i$ only because this is the leading case; the fact plays no role in the proof). Suppose that, contrary to the assertion of the proposition, there is an $x_i \succ_i x_i^*$ with $p\cdot x_i = w_i$. By the cheaper consumption assumption, there exists an $x_i' \in X_i$ such that $p\cdot x_i' < w_i$. Then for all $\alpha \in [0, 1]$, we have $\alpha x_i + (1 - \alpha)x_i' \in X_i$ and $p\cdot(\alpha x_i + (1 - \alpha)x_i') < w_i$.[7] But if $\alpha$ is close enough to 1, the continuity of $\succcurlyeq_i$ implies that $\alpha x_i + (1 - \alpha)x_i' \succ_i x_i^*$, which constitutes a contradiction because we have then found a consumption bundle that is preferred to $x_i^*$ and costs less than $w_i$. $\blacksquare$

Note that in the example of Figure 16.D.2, we have $w_1 = 0$ in the price quasiequilibrium supporting allocation $x^*$, and so there is no cheaper consumption for $(p, w_1)$.[8]

As a consequence of Proposition 16.D.2, we have Proposition 16.D.3.

**Proposition 16.D.3:**　Suppose that for every $i$, $X_i$ is convex, $0 \in X_i$, and $\succcurlyeq_i$ is continuous. Then any price quasiequilibrium with transfers that has $(w_1, \dots, w_I) \gg 0$ is a price equilibrium with transfers.

> **[Note 6]**　If, as in all our applications, $\succcurlyeq_i$ is locally nonsatiated and $w_i = p\cdot x_i^*$, then Proposition 16.D.2 offers sufficient conditions for the equivalence of the statements "$x_i^*$ minimizes expenditure relative to $p$ in the set $\{x_i \in X_i: x_i \succcurlyeq_i x_i^*\}$" and "$x_i^*$ is maximal for $\succcurlyeq_i$ in the budget set $\{x_i \in X_i: p\cdot x_i \le p\cdot x_i^*\}$."

> **[Note 7]**　A similar argument can be used to show that if $X_i$ is convex and the Walrasian demand function $x_i(p, w_i)$ is well defined, then there is a cheaper consumption for $(p, w_i)$ if and only if there is an $x_i'$ arbitrarily close to $x_i(p, w_i)$ with $p\cdot x_i' < w_i$. In the Appendix A of Chapter 3 the latter concept was called the *locally cheaper consumption condition*.

> **[Note 8]**　Note also that Proposition 16.D.2 generalizes the result in Proposition 3.E.1(ii), which assumed local nonsatiation, $w_i = p\cdot x_i^* > 0$, and $X_i = \mathbb{R}_+^L$.

Consider the implications of Proposition 16.D.3 for a pure exchange economy in which $\bar\omega \gg 0$ and every consumer has $X_i = \mathbb{R}_+^L$ and continuous, locally nonsatiated preferences. In such an economy, by free disposal and profit maximization, we must have $p \ge 0$ and $p \neq 0$ at any price quasiequilibrium.[9] Thus, under these assumptions, any price quasiequilibrium with transfers in which $x_i^* \gg 0$ for all $i$ is a price equilibrium with transfers (since $w_i = p\cdot x_i^* > 0$ for all $i$). But there is more. Suppose that, in addition, preferences are strongly monotone. Then we must have $p \gg 0$ in any price quasiequilibrium with transfers. To see this, note that $p \ge 0$, $p \neq 0$, and $\bar\omega \gg 0$ imply that $\sum_i w_i = p\cdot\bar\omega > 0$ and therefore that $w_i > 0$ for *some* $i$. But by Proposition 16.D.2, this consumer must then be maximizing her preferences in her budget set $\{x_i \in \mathbb{R}_+^L: p\cdot x_i \le w_i\}$, which, by strong monotonicity of preferences, cannot occur if prices are not strictly positive. Once we know that we must have $p \gg 0$, we can conclude that *any* price quasiequilibrium with transfers in this economy is a price equilibrium with transfers: if consumer $i$'s allocation satisfies $x_i^* \neq 0$, then $p\cdot x_i^* = w_i > 0$ and Proposition 16.D.2 applies. On the other hand, if $x_i^* = 0$, then $w_i = 0$ and the result follows from the fact that $x_i^* = 0$ is the only vector in the set $\{x_i \in \mathbb{R}_+^L: p\cdot x_i \le 0\}$. (Exercise 16.D.3 asks you to extend the arguments presented in this paragraph to the case of an economy with production.)

The second welfare theorem (combined with Propositions 16.D.2 and 16.D.3) identifies conditions under which any Pareto optimal allocation can be implemented through competitive markets and offers a strong conceptual affirmation of the use of competitive markets, even for dealing with distributional concerns. Yet, it is important to discuss some of the practical limitations on the use of this theoretical result.

The first observation to make is that a planning authority wishing to implement a particular Pareto optimal allocation must be able to insure that the supporting prices $(p_1, \dots, p_L)$ will be taken as given by consumers and firms. If the market structure is such that price-taking behavior would not automatically hold (say, because economic agents are not all of negligible size), then the planning authority must somehow enforce these prices, either by monitoring all transactions or, perhaps, by credibly offering to buy or sell any amount of any good $\ell$ at price $p_\ell$.

A second observation is that the information of a planning authority that wants to use the second welfare theorem must be very good indeed. To begin with, it must have sufficiently good information to identify the Pareto optimal allocation to be implemented and to compute the right supporting price vector. For this purpose, the authority must know, at least, the statistical joint distribution of preferences, endowments, and other relevant characteristics of the agents that actually exist in the economy. However, to implement the correct transfer levels for each consumer, the planning authority must know *more*: it must have the ability to tell who is who by observing each individual's private characteristics (e.g., preferences and endowments) perfectly. Such information is extremely unlikely to be available in practice; as a result, most common transfer schemes fail to be lump-sum schemes. For example, if the planning authority wants to transfer wealth from those who have a great deal of a highly valuable labor skill to those who do not, the only way it may have to tell which consumers are which may be by observing their *actual* earnings. But if transfers are based on observed earnings, they will cease to be lump-sum in nature. Individuals will recognize that by altering their earnings, they will change their tax burden.

Finally, even if the planning authority observes all the required information, it must actually have the power to enforce the necessary wealth transfers through some tax-and-transfer mechanism that individuals cannot evade.

Because of these informational and enforceability limitations, it is in practice unlikely that extensive lump-sum taxation will be possible.[10] We shall see in Section 18.D that if these types of transfers are not possible, then the second welfare theorem collapses in the sense that, for a typical economy, only a limited range of Pareto optima are supportable by means of prices supplemented by the usual sort of taxation systems. For the typical economy, redistribution schemes are *distortionary*; that is, they trade off distributional aims against Pareto optimality. The analysis of this trade-off is the subject of *second-best* welfare economics, some elements of which are presented in Chapter 22. (Chapter 23 discusses in much more depth what is and what is not implementable by a planning authority who faces informational and enforceability constraints.)

In summary, the second welfare theorem is a very useful *theoretical* reference point. But it is far from a direct prescription for policy practice. On the contrary, by pointing out what is necessary to achieve any desired Pareto optimal allocation, it serves a cautionary purpose.

It is clear from our discussion that convexity plays a central role in the second welfare theorem. But it is a role that deserves a very important qualification. The interpretation of the second welfare theorem is at its strongest when the number of economic agents is large. This is so because the price-taking assumption is then enforced by the market itself (otherwise, it is almost inescapable that there must be some sort of centralized mechanism guaranteeing the fixity of prices). It turns out, however, that if consumers are numerous (in the limit, a continuum), and if the nonconvexities of production sets are bounded in a certain sense, then the assumptions of convex preferences and production sets are *not* required for the second welfare theorem.

To see the idea behind this, it is useful to consider the one-consumer economy depicted in Figure 16.D.4 where, because of nonconvexities, the (trivially Pareto optimal) allocation $x_1 = \bar\omega$ cannot be price supported. Suppose, however, that we replicate the economy so that we have two consumers and the total endowments are *doubled* to $2\bar\omega$. Again, the allocation $x_1 = x_2 = \bar\omega$ cannot be price supported, but now *this symmetric allocation is no longer a Pareto optimum*. In Figure 16.D.5, we can see that the asymmetric allocation $x_1' = \bar\omega + (1, -1)$ and $x_2' = \bar\omega + (-1, 1)$ Pareto dominates $x_1 = x_2 = \bar\omega$. It certainly does not follow from this that with just two replicas any allocation that cannot be price supported is not a Pareto optimum. (In Figure 16.D.6, we represent the Edgeworth box associated with Figure 16.D.5. We have drawn it so that the allocation $x'$ is actually Pareto optimal and yet cannot be price supported.) However, what can be shown is that if the number of replicas is large enough, then any feasible allocation that fails (significantly) to be price supportable can be Pareto dominated, and therefore any Pareto optimum must be (almost) price supportable. (See Exercise 16.D.4 for more on this.)[11]

![Figure 16.D.4](../images/chapter16/fig16D4-one-consumer-nonconvex.png)

*Figure 16.D.4　A one-consumer economy (without production) where the initial endowment is not supportable by prices.*

![Figure 16.D.5](../images/chapter16/fig16D5-two-consumer-replica.png)

*Figure 16.D.5　Allocation $(x_1', x_2')$ Pareto dominates allocation $(\bar\omega, \bar\omega)$ in a two-consumer replica of the economy in Figure 16.D.4.*

![Figure 16.D.6](../images/chapter16/fig16D6-pareto-not-supportable.png)

*Figure 16.D.6　Allocation $x' = (x_1', x_2')$ is Pareto optimal but not price supportable.*

> **[Note 9]**　Indeed, if we had $p_\ell < 0$, then unboundedly large profits could be generated through disposal of the $\ell$th good.

> **[Note 10]**　Note that the extent of the required lump-sum taxation depends not only on the final wealth levels $(w_1, \dots, w_I)$ but also on the initial situation. For example, if we are in private ownership economy, then the net transfer to consumer $i$ is $w_i - p\cdot\omega_i - \sum_j \theta_{ij}\, p\cdot y_j^*$ and so depends on the consumer's initial endowments. The Walrasian equilibria correspond to the no-taxation situations; and the farther from the Walrasian wealth levels that we try to go, the larger the required transfer.

> **[Note 11]**　Two facts established in Chapter 17 lend plausibility to this claim. First, in Section 17.I, we show that convexity is not required for the (approximate) existence of a Walrasian equilibrium in a large economy. Second, in Section 17.C, we argue that the second welfare theorem can be rephrased as an assertion of the existence of a Walrasian equilibrium for economies in which endowments are distributed in a particular manner, and it can therefore be seen as implied by the conditions guaranteeing the general existence of Walrasian equilibria.
## 16.E　Pareto Optimality and Social Welfare Optima

In this section, we discuss the relationship between the Pareto optimality concept and the maximization of a social welfare function (see Section 4.D and Chapter 22 for more on this concept).

Given a family $u_i(\cdot)$ of (continuous) utility functions representing the preferences $\succsim_i$ of the $I$ consumers, we can capture the attainable vectors of utility levels for an economy specified by $((X_i,\succsim_i)_{i=1}^I, \{Y_j\}_{j=1}^J, \bar\omega)$ by means of the *utility possibility set*:

$$
\begin{aligned}
U = \{(u_1,\dots,u_I)\in\mathbb{R}^I:\ &\text{there is a feasible allocation } (x,y) \text{ such that}\\
&u_i\le u_i(x_i)\ \text{for } i=1,\dots,I\}.
\end{aligned}
$$

![Figure 16.E.1](../images/chapter16/fig16E1-utility-possibility-set.png)

*Figure 16.E.1　The utility possibility set.*

![Figure 16.E.2](../images/chapter16/fig16E2-convex-utility-possibility-set.png)

*Figure 16.E.2　A convex utility possibility set.*

Figure 16.E.1 depicts this set for a two-consumer economy. (Note that we show $U\subset\mathbb{R}^I$ as a closed set; Appendix A discusses sufficient conditions to guarantee that the set is indeed closed.)

By the definition of Pareto optimality, the utility values of a Pareto optimal allocation must belong to the boundary of the utility possibility set.[12] More precisely, we define the *Pareto frontier* $UP$, also shown in Figure 16.E.1, by

$$
\begin{aligned}
UP = \{(u_1,\dots,u_I)\in U:\ &\text{there is no } (u_1',\dots,u_I')\in U \text{ such that } u_i'\ge u_i\\
&\text{for all } i \text{ and } u_i'>u_i \text{ for some } i\}.
\end{aligned}
$$

> **[Note 12]**　However, not every point in the boundary must be Pareto optimal. Go back, for example, to Figure 16.C.1: The utility values associated with $x^*$ belong to the boundary of the utility possibility set because it is impossible to make *both* consumers better off. Yet, $x^*$ is not a Pareto optimum.

Proposition 16.E.1 is then intuitive.

**Proposition 16.E.1:**　A feasible allocation $(x,y)=(x_1,\dots,x_I,y_1,\dots,y_J)$ is a Pareto optimum if and only if $(u_1(x_1),\dots,u_I(x_I))\in UP$.

**Proof:**　If $(u_1(x_1),\dots,u_I(x_I))\notin UP$, then there is $(u_1',\dots,u_I')\in U$ such that $u_i'\ge u_i(x_i)$ for all $i$ and $u_i'>u_i(x_i)$ for some $i$. But $(u_1',\dots,u_I')\in U$ only if there is a feasible allocation $(x',y')$ such that $u_i(x_i')\ge u_i'$ for all $i$. It follows then that $(x',y')$ Pareto dominates $(x,y)$. Conversely, if $(x,y)$ is not a Pareto optimum, then it is Pareto dominated by some feasible $(x',y')$, which means that $u_i(x_i')\ge u_i(x_i)$ for all $i$ and $u_i(x_i')>u_i(x_i)$ for some $i$. Hence, $(u_1(x_1),\dots,u_I(x_I))\notin UP$. $\blacksquare$

We also note that if every $X_i$ and every $Y_j$ is convex, and if the utility functions $u_i(\cdot)$ are concave, then the utility possibility set $U$ is convex (see Exercise 16.E.2).[13] One such utility possibility set is represented in Figure 16.E.2.

> **[Note 13]**　It can be shown that under a mild technical strengthening of the strict convexity assumption on preferences (essentially the same condition used to guarantee differentiability of the Walrasian demand function in Appendix A of Chapter 3), there are in the family of utility functions $u_i(\cdot)$ that represent $\succsim_i$ some utility functions that are not only quasiconcave but also concave.

Suppose now that society's distributional principles can be summarized in a *social welfare function* $W(u_1,\dots,u_I)$ assigning social utility values to the various possible vectors of utilities for the $I$ consumers. We concentrate here on a particularly simple class of social welfare functions: those that take the *linear* form

$$
W(u_1,\dots,u_I)=\sum_i\lambda_i u_i
$$

for some constants $\lambda=(\lambda_1,\dots,\lambda_I)$.[14] Letting $u=(u_1,\dots,u_I)$, we can also write $W(u)=\lambda\cdot u$. Because social welfare should be nondecreasing in the consumer's utility levels, we assume that $\lambda\ge 0$.

> **[Note 14]**　See Chapter 22 for a discussion of more general types of social welfare functions.

Armed with a linear social welfare function, we can select points in the utility possibility set $U$ that maximize our measure of social welfare by solving

$$
\max_{u\in U}\ \lambda\cdot u.
\tag{16.E.1}
$$

![Figure 16.E.3](../images/chapter16/fig16E3-maximizing-linear-social-welfare.png)

*Figure 16.E.3　Maximizing a linear social welfare function.*

Figure 16.E.3 depicts the solution to problem (16.E.1). As the figure suggests, we have the result presented in Proposition 16.E.2.

**Proposition 16.E.2:**　If $u^*=(u_1^*,\dots,u_I^*)$ is a solution to the social welfare maximization problem (16.E.1) with $\lambda\gg 0$, then $u^*\in UP$, that is, $u^*$ is the utility vector of a Pareto optimal allocation. Moreover, if the utility possibility set $U$ is convex, then for any $\bar u=(\bar u_1,\dots,\bar u_I)\in UP$, there is a vector of welfare weights $\lambda=(\lambda_1,\dots,\lambda_I)\ge 0$, $\lambda\ne 0$, such that $\lambda\cdot\bar u\ge\lambda\cdot u$ for all $u\in U$, that is, such that $\bar u$ is a solution to the social welfare maximization problem (16.E.1).

**Proof:**　The first part is immediate: if $u^*$ were not Pareto optimal, then there would exist a $u\in U$ with $u\ge u^*$ and $u\ne u^*$; and so because $\lambda\gg 0$, we would have $\lambda\cdot u>\lambda\cdot u^*$.

For the second part, note that if $\bar u\in UP$, then $\bar u$ is in the boundary of $U$. By the supporting hyperplane theorem (see Section M.G of the Mathematical Appendix), there exists a $\lambda\ne 0$ such that $\lambda\cdot\bar u\ge\lambda\cdot u$ for all $u\in U$. Moreover, since the set $U$ has been constructed so that $U-\mathbb{R}_+^I\subset U$, we must have $\lambda\ge 0$ (indeed, if $\lambda_i<0$, then by choosing a $u\in U$ with $u_i<0$ large enough in absolute value, we would have $\lambda\cdot u>\lambda\cdot\bar u$). $\blacksquare$

Proposition 16.E.2 tells us that for economies with convex utility possibility sets, there is a close relation between Pareto optima and linear social welfare optima: Every linear social welfare optimum with weights $\lambda\gg 0$ is Pareto optimal, and every Pareto optimal allocation (and hence, every Walrasian equilibrium) is a social welfare optimum for *some* welfare weights $(\lambda_1,\dots,\lambda_I)\ge 0$.[15]

> **[Note 15]**　The necessity of allowing for some $\lambda_i$ to equal zero in the second part of this statement parallels the similar feature encountered in the characterization of efficient production vectors in Proposition 5.F.2.

As usual, in the absence of convexity of the set $U$, we cannot be assured that a Pareto optimum can be supported as a maximum of a linear social welfare function. The point $\hat u$ in Figure 16.E.1 provides an example where it cannot.

By using the social welfare weights associated with a particular Pareto optimal allocation (perhaps a Walrasian equilibrium), we can view the latter as the welfare optimum in a certain single-consumer, single-firm economy. To see this, let $(x^*,y^*)$ be a Pareto optimal allocation and suppose that $\lambda=(\lambda_1,\dots,\lambda_I)\gg 0$ is a vector of welfare weights supporting $U$ at $(u_1(x_1^*),\dots,u_I(x_I^*))$. Define then a utility function $u_\lambda(\bar x)$ on aggregate consumption vectors in $\bar X=\sum_i X_i\subset\mathbb{R}^L$ by

$$
\begin{aligned}
u_\lambda(\bar x)=\max_{(x_1,\dots,x_I)}\ &\sum_i\lambda_i u_i(x_i)\\
\text{s.t.}\ &x_i\in X_i \text{ for all } i \text{ and } \sum_i x_i=\bar x.
\end{aligned}
\tag{16.E.2}
$$

The utility function $u_\lambda(\cdot)$ is the (direct) utility function of a *normative representative consumer* in the sense discussed in Section 4.D (see, in particular, Exercise 4.D.4). Letting $Y=\sum_j Y_j$ be the aggregate production set, the pair $(\sum_i x_i^*,\sum_j y_j^*)$ is then a solution to the problem

$$
\begin{aligned}
\max_{\bar x}\ &u_\lambda(\bar x)\\
\text{s.t.}\ &\bar x=\bar\omega+\bar y,\ \bar x\in\bar X,\ \bar y\in Y.
\end{aligned}
$$

![Figure 16.E.4](../images/chapter16/fig16E4-representative-consumer.png)

*Figure 16.E.4　Maximizing the utility of a representative consumer.*

This solution is depicted in Figure 16.E.4.

It is important to emphasize, however, that the particular utility function chosen for the representative consumer depends on the weights $(\lambda_1,\dots,\lambda_I)$ and therefore on the Pareto optimal allocation under consideration.

## 16.F　First-Order Conditions for Pareto Optimality

This section intends to be pedagogical. The emphasis is not on minimal assumptions, and its pace is deliberately slow. Making differentiability assumptions, we show how prices and the optimality properties of price-taking behavior emerge naturally from an examination of the first-order conditions associated with Pareto optimality problems. Along the way we redo, and in some aspects also generalize, the analysis in Sections 16.C and 16.D on the two fundamental welfare theorems.[16]

> **[Note 16]**　Early contributions along the line of the discussion in this section are Allais (1953), Lange (1942), and Samuelson (1947).

To begin with, we assume that the consumption set of every consumer is $\mathbb{R}_+^L$ and that preferences are represented by utility functions $u_i(x_i)$ that are twice continuously differentiable and satisfy $\nabla u_i(x_i)\gg 0$ at all $x_i$ (hence, preferences are strongly monotone). We also normalize so that $u_i(0)=0$.

The production set of firm $j$ takes the form $Y_j=\{y\in\mathbb{R}^L: F_j(y)\le 0\}$, where $F_j(y)=0$ defines firm $j$'s transformation frontier. We assume that $F_j:\mathbb{R}^L\to\mathbb{R}$ is twice continuously differentiable, that $F_j(0)\le 0$, and that $\nabla F_j(y_j)=(\partial F_j(y_j)/\partial y_{1j},\dots,\partial F_j(y_j)/\partial y_{Lj})\gg 0$ for all $y_j\in\mathbb{R}^L$. The meaning of the last condition is that if $F_j(y_j)=0$, so that $y_j$ is in the transformation frontier of $Y_j$, then any attempt to produce more of some output or use less of some input makes the value of $F_j(\cdot)$ positive and pushes us out of $Y_j$ (in other words, $y_j$ is production efficient, in the sense discussed in Section 5.F, in the production set $Y_j$).[17]

> **[Note 17]**　For expository convenience, we have taken every $F_j(\cdot)$ to be defined on the entire $\mathbb{R}^L$. A consequence of this (and the assumption that $\nabla F_j(y_j)\gg 0$ for all $y_j$) is that every commodity is both an input and an output of the production process. Because this is unrealistic, we emphasize that no more than expository ease is involved here.

Note that, for the moment, no convexity assumptions have been made on preferences or production sets.

The problem of identifying the Pareto optimal allocations for this economy can be reduced to the selection of allocations

$$
(x,y)=(x_1,\dots,x_I, y_1,\dots,y_J)\in\mathbb{R}_+^{LI}\times\mathbb{R}^{LJ}
$$

that solve the following problem:

$$
\begin{aligned}
&\max\ u_1(x_{11},\dots,x_{L1})\\
&\text{s.t.}\ (1)\ u_i(x_{1i},\dots,x_{Li})\ge\bar u_i\quad i=2,\dots,I\\
&\phantom{\text{s.t.}\ }(2)\ \sum_i x_{\ell i}\le\bar\omega_\ell+\sum_j y_{\ell j}\quad \ell=1,\dots,L\\
&\phantom{\text{s.t.}\ }(3)\ F_j(y_{1j},\dots,y_{Lj})\le 0\quad j=1,\dots,J.
\end{aligned}
\tag{16.F.1}
$$

Problem (16.F.1) states the Pareto optimality problem as one of trying to maximize the well-being of consumer 1 subject to meeting certain required utility levels for the other consumers in the economy [constraints (1)] and the resource and technological limitations on what is feasible [constraints (2) and (3), respectively]. By solving problem (16.F.1) for varying required levels of utility for these other consumers $(\bar u_2,\dots,\bar u_I)$, we can identify all the Pareto optimal allocations for this economy. Indeed, you should pause to convince yourself of this by solving Exercise 16.F.1.

**Exercise 16.F.1:**　Show that any allocation that is a solution to problem (16.F.1) is Pareto optimal and that any Pareto optimal allocation for this economy must be a solution to problem (16.F.1) for *some* choice of utility levels $(\bar u_2,\dots,\bar u_I)$. [*Hint:* Use the fact that preferences are strongly monotone.]

Because utility functions are normalized to take nonnegative values, from now on we consider only required utility levels that satisfy $\bar u_i\ge 0$ for all $i$.

The point of Exercise 16.F.1 can be seen by examining the utility possibility set $U$ in Figure 16.F.1. If we fix a required nonnegative utility level for consumer 2, we can locate a point on the frontier of the utility possibility set $U$ by maximizing consumer 1's utility subject to the required utility constraint for consumer 2. By varying 2's required utility level, we trace out the set of Pareto optimal points.

![Figure 16.F.1](../images/chapter16/fig16F1-parameterizing-frontier.png)

*Figure 16.F.1　Parameterizing the frontier of the utility possibility set when $I=2$ by the required utility level of consumer 2.*

Under our assumptions (recall that $\bar u_i\ge 0$ for $i\ge 2$), all the constraints of problem (16.F.1) will be binding at a solution. Denote by $(\delta_2,\dots,\delta_I)\ge 0$, $(\mu_1,\dots,\mu_L)\ge 0$, and $(\gamma_1,\dots,\gamma_J)\ge 0$ the multipliers associated with the constraints (1), (2), and (3) of problem (16.F.1), respectively, and define $\delta_1=1$. In Exercise 16.F.2, you are asked to verify that the first-order (Kuhn-Tucker) necessary conditions for problem (16.F.1) can be written as follows (all the derivatives, here and elsewhere in this section, are evaluated at the solution):[18]

$$
x_{\ell i}:\ \delta_i\frac{\partial u_i}{\partial x_{\ell i}}-\mu_\ell
\begin{cases}
\le 0\\
=0 \ \text{if } x_{\ell i}>0
\end{cases}
\qquad\text{for all } i,\ell,
\tag{16.F.2}
$$

$$
y_{\ell j}:\ \mu_\ell-\gamma_j\frac{\partial F_j}{\partial y_{\ell j}}=0
\qquad\text{for all } j,\ell.
\tag{16.F.3}
$$

> **[Note 18]**　Recall that for expository ease we are not imposing any boundary constraints on the vectors $y_j$. We also note that the assumption of strictly positive gradients of the functions $u_i(\cdot)$ and $F_j(\cdot)$ implies that the constraint qualification for the necessity of the Kuhn-Tucker conditions is satisfied. (See Section M.K of the Mathematical Appendix for the specifics of first-order conditions for optimization problems under constraints.)

As is well known from Kuhn-Tucker theory (see Section M.K of the Mathematical Appendix), the value of the multiplier $\mu_\ell$ at an optimal solution is exactly equal to the increase in consumer 1's utility derived from a relaxation of the corresponding constraint, that is, from a marginal increase in the available social endowment $\bar\omega_\ell$ of good $\ell$. Thus, the multiplier $\mu_\ell$ can be interpreted as the marginal value or "shadow price" (in terms of consumer 1's utility) of good $\ell$. The multiplier $\delta_i$, on the other hand, equals the marginal change in consumer 1's utility if we decrease the utility requirement $\bar u_i$ that must be met for consumer $i\ne 1$. Condition (16.F.2) therefore says that, at an optimal interior allocation, the increase in the utility of any consumer $i$ from receiving an additional unit of good $\ell$, weighted (if $i\ne 1$) by the amount that relaxing consumer $i$'s utility constraint is worth in terms of raising consumer 1's utility, should be equal to the marginal value $\mu_\ell$ of good $\ell$.

Similarly, the multiplier $\gamma_j$ can be interpreted as the marginal benefit from relaxing the $j$th production constraint or, equivalently, the marginal cost from tightening it. Hence, $\gamma_j(\partial F_j/\partial y_{\ell j})$ is the marginal cost of increasing $y_{\ell j}$ and thereby effectively tightening the constraint on the net outputs of the other goods. Condition (16.F.3) says, then, that at an optimum this marginal cost is equated, for every $j$, to the marginal benefit $\mu_\ell$ of good $\ell$.

If we suppose that we have an interior solution (i.e., $x_i\gg 0$ for all $i$), then conditions (16.F.2) and (16.F.3) imply that three types of ratio conditions must hold (see Exercise 16.F.3):

$$
\frac{\partial u_i/\partial x_{\ell i}}{\partial u_i/\partial x_{\ell'i}}=\frac{\partial u_{i'}/\partial x_{\ell i'}}{\partial u_{i'}/\partial x_{\ell'i'}}
\qquad\text{for all } i,i',\ell,\ell'.
\tag{16.F.4}
$$

$$
\frac{\partial F_j/\partial y_{\ell j}}{\partial F_j/\partial y_{\ell'j}}=\frac{\partial F_{j'}/\partial y_{\ell j'}}{\partial F_{j'}/\partial y_{\ell'j'}}
\qquad\text{for all } j,j',\ell,\ell'.
\tag{16.F.5}
$$

$$
\frac{\partial u_i/\partial x_{\ell i}}{\partial u_i/\partial x_{\ell'i}}=\frac{\partial F_j/\partial y_{\ell j}}{\partial F_j/\partial y_{\ell'j}}
\qquad\text{for all } i,j,\ell,\ell'.
\tag{16.F.6}
$$

Condition (16.F.4) says that in any Pareto optimal allocation, all consumers' marginal rates of substitution between every pair of goods must be equalized [see Figures 15.B.11(b) and 15.B.12 for an illustration in the two-good, two-consumer case]; condition (16.F.5) says that all firms' marginal rates of transformation between every pair of goods must be equalized [see Figure 15.D.2(b) for an illustration in the two-good, two-firm case]; and condition (16.D.6) says that every consumer's marginal rate of substitution must equal every firm's marginal rate of transformation for all pairs of goods [see Figure 15.C.2 for an illustration in the case of the one-consumer, one-firm model with two goods].

Conditions (16.F.4) to (16.F.6) correspond to three types of efficiency embodied in a Pareto optimal allocation (see Exercise 16.F.4).

　(i) *Optimal allocation of available goods across consumers.*　Given some aggregate amounts $(\bar x_1,\dots,\bar x_L)$ of goods available for consumption purposes, we want to distribute them to maximize consumer 1's well-being while meeting the utility requirements $(\bar u_2,\dots,\bar u_I)$ for consumers $2,\dots,I$. That is, we want to solve

$$
\begin{aligned}
&\max_{(x_1,\dots,x_I)}\ u_1(x_{11},\dots,x_{L1})\\
&\text{s.t.}\ (1)\ u_i(x_{1i},\dots,x_{Li})\ge\bar u_i\quad i=2,\dots,I\\
&\phantom{\text{s.t.}\ }(2)\ \sum_i x_{\ell i}\le\bar x_\ell\quad \ell=1,\dots,L.
\end{aligned}
\tag{16.F.7}
$$

The first-order conditions for this problem lead to condition (16.F.4).

　(ii) *Efficient production across technologies.*　The aggregate production vector should be *efficient* in the sense discussed in Section 5.F. That is, it should be impossible to reassign production plans across individual production sets so as to produce, in the aggregate, more of a particular output (or use less of it as an input) without producing less of another. Focusing, in particular, on the first good, this means that given required total productions $(\bar y_2,\dots,\bar y_L)$ of the other goods, we want to solve

$$
\begin{aligned}
&\max_{(y_1,\dots,y_J)}\ \sum_j y_{1j}\\
&\text{s.t.}\ (1)\ \sum_j y_{\ell j}\ge\bar y_\ell\quad \ell=2,\dots,L\\
&\phantom{\text{s.t.}\ }(2)\ F_j(y_j)\le 0\quad j=1,\dots,J.
\end{aligned}
\tag{16.F.8}
$$

The first-order conditions for this problem lead to condition (16.F.5).

　(iii) *Optimal aggregate production levels.*　We also must have picked aggregate production levels that generate a desirable assortment of commodities available for consumption. Keeping the utility requirements $(\bar u_2,\dots,\bar u_I)$ fixed, let $u(\bar x_1,\dots,\bar x_L)$ and $f(\bar y_2,\dots,\bar y_L)$ denote, respectively, the value functions for problems (16.F.7) and (16.F.8). Then we want to solve

$$
\begin{aligned}
&\max_{(\bar y_1,\dots,\bar y_L)}\ u(\bar\omega_1+\bar y_1,\dots,\bar\omega_L+\bar y_L)\\
&\text{s.t.}\ \bar y_1\le f(\bar y_2,\dots,\bar y_L).
\end{aligned}
\tag{16.F.9}
$$

The first-order conditions for this problem lead to condition (16.F.6).

To explore the relationship of the first-order conditions (16.F.2) and (16.F.3) to the first and second welfare theorems, we make the further, and substantive, assumption that every $u_i(\cdot)$ is a quasiconcave function (hence, preferences are convex) and that every $F_j(\cdot)$ is a convex function (hence, production sets are convex). The virtue of this assumption is that with it we do not have to worry about second-order conditions; in all the maximization problems to be considered, the first-order necessary conditions are automatically sufficient.

In this differentiable, convex framework, conditions (16.F.2) and (16.F.3) can be used to establish a version of the two welfare theorems. To see this, note first that $(x^*,y^*,p)$ is a price equilibrium with transfers (with associated wealth levels $w_i=p\cdot x_i^*$ for $i=1,\dots,I$) if and only if the first-order conditions for the budget-constrained utility maximization problems

$$
\begin{aligned}
&\max_{x_i\ge 0}\ u_i(x_i)\\
&\text{s.t.}\ p\cdot x_i\le w_i
\end{aligned}
$$

and the profit maximization problems

$$
\begin{aligned}
&\max_{y_j}\ p\cdot y_j\\
&\text{s.t.}\ F_j(y_j)\le 0
\end{aligned}
$$

are satisfied. Denoting by $\alpha_i$ and $\beta_j$ the respective multipliers for the constraints of these problems, the first-order conditions [evaluated at $(x^*,y^*)$] can be written as follows:

$$
x_{\ell i}:\ \frac{\partial u_i}{\partial x_{\ell i}}-\alpha_i p_\ell
\begin{cases}
\le 0\\
=0 \ \text{if } x_{\ell i}>0
\end{cases}
\qquad\text{for all } i,\ell,
\tag{16.F.10}
$$

$$
y_{\ell j}:\ p_\ell-\beta_j\frac{\partial F_j}{\partial y_{\ell j}}=0
\qquad\text{for all } i,\ell.
\tag{16.F.11}
$$

Letting $\mu_\ell=p_\ell$, $\delta_i=1/\alpha_i$, and $\gamma_j=\beta_j$, we see that there is an exact correspondence between conditions (16.F.2)–(16.F.3) and (16.F.10)–(16.F.11). Since both sets of conditions are necessary and sufficient for their respective problems, this implies that the allocation $(x^*,y^*)$ is Pareto optimal if and only if it is a price equilibrium with transfers with respect to some price vector $p=(p_1,\dots,p_L)$. Note, moreover, that the equilibrium price $p_\ell$ exactly equals $\mu_\ell$, the marginal value of good $\ell$ in the Pareto optimality problem.

Suppose that, in addition, every $u_i(\cdot)$ is concave. Then it is also instructive to examine the marginal conditions for the maximization of a linear social welfare function (see Section 16.E). Consider the problem

$$
\begin{aligned}
&\max_{x,y}\ \sum_i\lambda_i u_i(x_{1i},\dots,x_{Li})\\
&\text{s.t.}\ (1)\ \sum_i x_{\ell i}\le\bar\omega_\ell+\sum_j y_{\ell j}\quad \ell=1,\dots,L\\
&\phantom{\text{s.t.}\ }(2)\ F_j(y_{1j},\dots,y_{Lj})\le 0\quad j=1,\dots,J,
\end{aligned}
\tag{16.F.12}
$$

where $\lambda_i>0$ for all $i$. Letting $(\psi_1,\dots,\psi_L)$ and $(\eta_1,\dots,\eta_J)$ denote the multipliers on constraints (1) and (2), respectively, the necessary and sufficient first-order conditions for this problem can be written as follows:

$$
x_{\ell i}:\ \lambda_i\frac{\partial u_i}{\partial x_{\ell i}}-\psi_\ell
\begin{cases}
\le 0\\
=0 \ \text{if } x_{\ell i}>0
\end{cases}
\qquad\text{for all } i,\ell,
\tag{16.F.13}
$$

$$
y_{\ell j}:\ \psi_\ell-\eta_j\frac{\partial F_j}{\partial y_{\ell j}}=0
\qquad\text{for all } j,\ell.
\tag{16.F.14}
$$

Note that by letting $\delta_i=\lambda_i/\lambda_1$, $\mu_\ell=\psi_\ell/\lambda_1$, and $\gamma_j=\eta_j/\lambda_1$, we have an exact correspondence between (16.F.2)–(16.F.3) and (16.F.13)–(16.F.14). Therefore, any solution to (16.F.13) and (16.F.14) is a solution to (16.F.2) and (16.F.3), and hence, a Pareto optimum.[19] Conversely, any Pareto optimum that for some multipliers satisfies (16.F.2) and (16.F.3) is also a solution of (16.F.13) and (16.F.14), and consequently of problem (16.F.12), for an appropriate choice of $\lambda=(\lambda_1,\dots,\lambda_I)$.

It is also enlightening to compare (16.F.13) and (16.F.14) with the first-order conditions (16.F.10) and (16.F.11) for the optimization problems associated with a price equilibrium with transfers. We get an exact correspondence between them by letting $p_\ell=\psi_\ell$, $\alpha_i=1/\lambda_i$, and $\beta_j=\eta_j$. Once again, the price $p_\ell$ represents the marginal social value of good $\ell$. In addition, note that $\alpha_i$, which is the marginal utility of wealth for consumer $i$ at prices $p$ and wealth level $w_i=p\cdot x_i^*$, equals the reciprocal of $\lambda_i$. Hence, we can draw the conclusion presented in Proposition 16.F.1.

> **[Note 19]**　Recall that by the concavity–convexity assumptions, (16.F.2)–(16.F.3) and (16.F.13)–(16.F.14) are necessary and sufficient conditions for their respective problems.

**Proposition 16.F.1:**　Under the assumptions made about the economy [in particular, the concavity of every $u_i(\cdot)$ and the convexity of every $F_j(\cdot)$], every Pareto optimal allocation (and, hence, every price equilibrium with transfers) maximizes a weighted sum of utilities subject to the resource and technological constraints. Moreover, the weight $\lambda_i$ of the utility of the $i$th consumer equals the reciprocal of consumer $i$'s marginal utility of wealth evaluated at the supporting prices and imputed wealth.

## 16.G　Some Applications

In this section, we present some applications of the ideas covered in the previous sections of the chapter. We first discuss three examples that introduce particular interpretations of the commodity space. We then present an extension of the second welfare theorem that relies on a concept of *marginal cost pricing*.

*Interpretations of the Commodity Space*

Up to now we have treated our commodities as abstractly defined objects. This has not been for formalism's sake, but to facilitate a wide applicability of the theory.

It is easy to think of the case in which commodities are distinct, physically tradeable real objects. But there are many other interesting possibilities. The theory presented in the previous sections has proven to be remarkably flexible and subtle in the interpretations that can be given to the commodities, consumption sets, preferences, and production sets.

Two important examples, *commodities contingent on the state of the world* and *dated commodities*, are discussed extensively in Chapters 19 and 20, respectively. For the sake of completeness, we devote a few words to contingent commodities in this section. We then briefly discuss two other examples: *occupational choice* and *public goods*.

**Example 16.G.1:**　*Contingent Commodities.*　An interesting use of artificial commodities appears in the area of general equilibrium under uncertainty. A full formal description is presented in Chapter 19, but the basic idea can be conveyed here. The usefulness of a commodity may depend on uncertain, external circumstances. For example, medical care is much more important if one is ill than if one is healthy. To ensure an efficient allocation of resources, we have to make sure not only that the right commodities are delivered to the right people but also that they are allocated under the right circumstances, that is, according to the realization of the uncertain external states. To model this type of resource allocation problem, we can use the concept of a *contingent commodity*. A commodity such as medical care can be subdivided into many different "artificial commodities," each of which has the interpretation "medical care is provided under circumstance $s$." For example, suppose that there are $I$ consumers in the economy, each of whom may turn out ex post to be either "sick" or "healthy." A consumer's need for medical care depends, of course, on her state of health. From an economy-wide perspective, there are then $2^I$ different states of nature, each corresponding to a different configuration of ill health across the population. We can therefore imagine $2^I$ different commodities called "medical care," one for each of these configurations. A consumer buying "medical care in state $s$" receives care when state $s$ occurs.[20]

One of the strengths of general equilibrium theory is its ability to deal easily with an arbitrary number of commodities. There are very few results that depend on the number of commodities, and none of them is of general interest. Therefore, even though it seems difficult to conceive of a very large number of markets for a very large number of contingent commodities, all the welfare propositions that we have developed turn out to be easily applicable to this uncertainty setting (to be sure, we are taking a theoretical, rather than a practical perspective here). In Chapter 19, we discuss these points in more detail. $\blacksquare$

> **[Note 20]**　Thus, to purchase medical care when she is sick, the consumer actually buys a large number of different "contingent medical care commodities" (in fact, $2^{I-1}$ of them).

**Example 16.G.2:**　*Occupational Choice.*　Suppose that every individual could, in principle, work either as a classics scholar or as an economics professor. But not all individuals are equally good at both things. A way to capture the different comparative advantage is to assume that for every individual $i$, there is an $\alpha_i\ge 0$ measuring how many "effective hours of economics professorial services" it takes to produce "an effective hour of classical scholarship." A relatively low $\alpha_i$ indicates comparative advantage in classical scholarship. Suppose also that every individual $i$ has an amount $\bar T_i$ of professorial hours that she can supply; we assume that 1 professorial hour can produce 1 effective hour of economics professorial services or $1/\alpha_i$ effective hours of classical scholarship by individual $i$. There is a single consumption good on which the individual $i$ can spend her earnings.

It is important to be able to imbed this problem in our formal structure because we certainly want to be able to analyze how, for example, competitive labor markets will perform when individuals have *occupational choices* as well as choices about how *much* labor to supply.

This is how it can be done (it is not the only possible way): suppose we list consumption and effective hours supplied as a three-dimensional vector $(c_i,t_{ci},t_{ei})$, where $c_i$ is individual $i$'s consumption and $t_{ci}\le 0$ and $t_{ei}\le 0$ are the effective hours spent working as a classics scholar and as an economics professor, respectively. Because the latter two quantities are supplies—that is, services offered by the individual to the market—we follow the convention of measuring them as negative numbers. We can then define the consumption set of individual $i$ as

$$
X_i=\{(c_i,t_{ci},t_{ei}): c_i\ge 0,\ t_{ci}\le 0,\ t_{ei}\le 0,\ \bar T_i+t_{ei}+\alpha_i t_{ci}\ge 0\}.
$$

One should interpret the nonpositivity constraints as the inability to consume labor services. The amount $\bar T_i+t_{ei}+\alpha_i t_{ci}$ is the time available for leisure activities. Preferences are defined on $X_i$. Because the consumption good is desirable, the local nonsatiation condition is satisfied. The assumption that preferences are continuous and convex is also natural. We can complete the model by having a concave production function $f(z_c,z_e)$ that transforms input combinations $(z_c,z_e)$ of effective hours of classics and economics scholarship, respectively, into the consumption good.

We now have a complete general equilibrium system to which we can pose a number of interesting questions: If the occupational choice is directed by a competitive (i.e., price-taking) market system, will the outcome result in an efficient exploitation of comparative advantage? Conversely, can every efficient arrangement of occupations be sustained by a market system (supplemented perhaps by lump-sum transfers)? The results of Sections 16.C and 16.D tell us that the answer to both questions is in the affirmative. $\blacksquare$

**Example 16.G.3:**　*Public Goods.*　The notion of a "public good" and the more general concept of an "externality" were discussed in Chapter 11, where we also introduced the key idea of "personalized" prices.[21] Consequently, we can be rather brief here. (The basic references on public goods were also given in Chapter 11.)

> **[Note 21]**　In fact, the current discussion is more general than the one in Chapter 11 because there we restricted ourselves to a quasilinear setting.

Suppose there are $I$ consumers and two commodities; a "private" good, say labor, and a public good (the theory presented extends without essential modification to any number of private or public goods). A *private good* is like the goods discussed up to now: A unit of the good can be consumed only once, so if consumer $i$ consumes it then it is unavailable for consumption by others. We let $x_{1i}$ denote consumer $i$'s consumption of the private good. But in the case of a (pure) *public good*, its consumption by consumer $i$ does not prevent its availability to other consumers. Thus, if $x_2$ is the total amount of public good produced, then $x_2$ can be made available at no extra cost to *every* consumer.

We assume that every consumer $i$ has the consumption set $\mathbb{R}_+^2$ and continuous, convex, locally nonsatiated preferences $\succsim_i$ defined on pairs $(x_{1i},x_2)$. The model is completed by having some amount $\bar\omega_1$ of the private good as the initial total endowment (there is no endowment of the public good) and a firm that transforms amounts $z\in\mathbb{R}_+$ of the private good into the public good by means of an increasing, concave production function $f(z)$.

An allocation $((x_{11},\dots,x_{1I},x_2),(q,z))\ge 0$ is feasible if

$$
q\le f(z),\quad \sum_i x_{1i}+z=\bar\omega_1,\quad \text{and}\quad q=x_2.
$$

It is Pareto optimal if there is no other feasible allocation $((x_{11}',\dots,x_{1I}',x_2'),(q',z'))$ such that $(x_{1i}',x_2')\succsim_i(x_{1i},x_2)$ for all $i$ and $(x_{1i}',x_2')\succ_i(x_{1i},x_2)$ for some $i$.

We now describe this model in an artificial but equivalent way, with the advantage, that, formally speaking, it reduces the public commodities to private ones and therefore makes the results of Sections 16.C and 16.D applicable. The "trick" is to define a personalized commodity $x_{2i}$ for every consumer $i$, to be interpreted as "commodity 2 as received by the $i$th consumer." Formally, consumer $i$ cares only about good 1 and the $i$th personalized commodity. We therefore denote her consumption bundle by $x_i=(x_{1i},x_{2i})$. The single firm is now viewed as producing a *joint* bundle of personalized commodities with a technology that produces these commodities in fixed proportions. Formally, its (convex) production set is

$$
Y=\{(-z,q_1,\dots,q_I)\in\mathbb{R}_+^{I+1}: z\ge 0\ \text{and}\ q_1=\cdots=q_I=q\le f(z)\}.
$$

With this reinterpretation, the model fits into the structure analyzed throughout the chapter. A price equilibrium with transfers for this artificial economy is known as a *Lindahl equilibrium*.[22]

> **[Note 22]**　More properly, we should say a *Lindahl equilibrium with transfers*.

**Definition 16.G.1:**　A *Lindahl equilibrium* for the public goods economy is a price equilibrium with transfers for the artificial economy with personalized commodities. That is, an allocation $(x_1^*,\dots,x_I^*,q^*,z^*)\in\mathbb{R}^{2I}\times\mathbb{R}\times\mathbb{R}$ and a price system $(p_1,p_{21},\dots,p_{2I})\in\mathbb{R}^{I+1}$ constitute a Lindahl equilibrium if there is a set of wealth levels $(w_1,\dots,w_I)$ satisfying $\sum_i w_i=\sum_i p_1 x_{1i}^*+(\sum_i p_{2i})q^*-p_1 z^*$ and such that:

　(i) $q^*\le f(z^*)$ and $(\sum_i p_{2i})q^*-p_1 z^*\ge(\sum_i p_{2i})q-p_1 z$ for all $(q,z)$ with $z\ge 0$ and $q\le f(z)$.

　(ii) For every $i$, $x_i^*=(x_{1i}^*,x_{2i}^*)$ is maximal for $\succsim_i$ in the set $\{(x_{1i},x_{2i})\in X_i: p_1 x_{1i}+p_{2i}x_{2i}\le w_i\}$.

　(iii) $\sum_i x_{1i}^*+z^*=\bar\omega_1$ and $x_{2i}^*=q^*$ for every $i$.

The first and second fundamental welfare theorems tell us that every Lindahl equilibrium is Pareto optimal and every Pareto optimal allocation can be implemented using a Lindahl equilibrium (with appropriate wealth transfers and, perhaps, with the usual quasiequilibrium qualification).[23] There is an important caveat, however: unlike economies where with large numbers of agents each agent becomes small relative to the size of the market, in markets for personalized goods, each consumer is necessarily large with respect to the market in her personalized good. As we multiply the number of consumers, we also multiply, as a matter of definition, the number of commodities. As a result, it is very unlikely that the critical assumption of price taking will be satisfied. Thus, the descriptive content of this equilibrium concept is low.

> **[Note 23]**　Suppose that the production function $f(\cdot)$ is differentiable and the indifference curves are smooth, and consider a Lindahl equilibrium that is interior. Then preference maximization implies that $p_{2i}/p_1=-MRS^i_{21}$, where $MRS^i_{21}$ is consumer $i$'s marginal rate of substitution of good 2 for good 1. On the other hand, profit maximization entails $\sum_i p_{2i}/p_1=-MRT_{21}$, where $MRT_{21}$ is the firm's marginal rate of transformation of good 2 for good 1 (the marginal cost of output in terms of input). Hence, in any Lindahl equilibrium, we must have $\sum_i MRS^i_{21}=MRT_{21}$, which is exactly the Samuelson optimality condition for a public good (see Section 11.G for its derivation in the case of quasilinear preferences).

Nevertheless, the second welfare theorem may still be of some interest. In particular, it tells us that *if* the planning authority has a means to enforce the prices, then we have a mechanism involving voluntary purchases of the public good that achieves the desired Pareto optimal allocation. Even for this purpose, however, further difficulties arise that are inherent to the public goods setting: First, to calculate the personalized supporting prices, statistical information (e.g. information on the distribution of preferences across the economy) will not do; the fact that prices are personalized means that personal, private information is required. This information may be difficult to get because individuals will often not have incentives to reveal this information truthfully (see Chapters 11 and 23 for more on this issue). Second, for a personalized market voluntary mechanism to work, individuals must expect to receive precisely the amount of public good they purchase. This requires that the public good be *excludable*; that is, there must be some procedure to deny total or partial use of the public good to anyone who does not pay for it. In many cases, such exclusion is difficult, if not impossible (consider, for example, national defense). $\blacksquare$

*Nonconvex Production Technologies and Marginal Cost Pricing*

The second welfare theorem runs into difficulties in the presence of nonconvex production sets (in this section, we do not question the assumption of convexity on the consumption side). In the first place, large nonconvexities caused by the presence of fixed costs or extensive increasing returns lead to a world of a small number of large firms (in the limit, production efficiency may require a single firm, a so-called "natural monopoly"), making the assumption of price taking less plausible. Yet, even if price taking can somehow be relied on (perhaps because a planning authority can enforce prices), it may still be impossible to support a given Pareto optimal allocation. Examples are provided by Figures 15.C.3(a) and 16.G.1. In Figure 16.G.1, at the only relative prices that could support the production $y^*$ locally, the firm sustains a loss and would rather avoid it by shutting down. In Figure 15.C.3(a), on the other hand, not even local profit maximization can be guaranteed (see the discussion in Section 15.C).

![Figure 16.G.1](../images/chapter16/fig16G1-loss-at-supporting-prices.png)

*Figure 16.G.1　The firm incurs a loss at the prices that locally support the Pareto optimal allocation.*

Although nonconvexities may prevent us from supporting the Pareto optimal production allocation as a profit-maximizing choice, under the differentiability assumptions of Section 16.F we can use the first-order necessary conditions derived there to formulate a weaker result that parallels the second welfare theorem (see Exercise 16.G.1).

**Proposition 16.G.1:**　Suppose that the basic assumptions of Section 16.F hold[24] and that, in addition, all consumers have convex preferences (so utility functions are quasiconcave). If $(x^*,y^*)$ is Pareto optimal, then there exists a price vector $p=(p_1,\dots,p_L)$ and wealth levels $(w_1,\dots,w_I)$ with $\sum_i w_i=p\cdot\bar\omega+\sum_j p\cdot y_j^*$ such that:

　(i) For any firm $j$, we have

$$
p=\gamma_j\nabla F_j(y_j^*) \quad\text{for some } \gamma_j>0.
\tag{16.G.1}
$$

　(ii) For any $i$, $x_i^*$ is maximal for $\succsim_i$ in the budget set

$$
\{x_i\in X_i: p\cdot x_i\le w_i\}.
$$

　(iii) $\sum_i x_i^*=\bar\omega+\sum_j y_j^*$.

> **[Note 24]**　That is, the assumptions leading up to conditions (16.F.2) and (16.F.3).

The type of equilibrium represented by conditions (i) to (iii) of Proposition 16.G.1 is called a *marginal cost price equilibrium with transfers*. The motivation for this terminology comes from the one-output, one-input case.[25]

> **[Note 25]**　We point out that for the general case, the term *marginal cost price equilibrium* is, strictly speaking, inappropriate. Exercise 16.G.3 explains why. However, the terminology is by now standard, and we retain it.

![Figure 16.G.2](../images/chapter16/fig16G2-marginal-cost-not-pareto.png)

*Figure 16.G.2　A marginal cost price equilibrium need not be Pareto optimal.*

**Exercise 16.G.2:**　Suppose there are only two goods: an input and an output. Show that in this case, condition (16.G.1) simply says that the price of the input must equal the price of the output multiplied by the marginal productivity of the input or, equivalently, that the price of the output equals its marginal cost.

As we have noted, condition (16.G.1) does *not* imply that the $(y_1^*,\dots,y_J^*)$ are profit-maximizing production plans for price-taking firms. The condition says only that small changes in production plans have no first-order effect on profit. But small changes may still have positive second-order effects (as in Figure 15.C.3, where at a marginal cost price equilibrium the firm actually chooses the production that *minimizes* profits among the efficient productions) and at any rate, larger changes may increase profits (as in Figure 16.G.1). Thus, to achieve allocation $(x^*,y^*)$ may require that a regulatory agency prevent the managers of nonconvex firms from attempting to maximize profits at the given prices $p$.[26]

> **[Note 26]**　In the context of Figure 16.G.1, the regulator could reach the desired outcome by merely prohibiting the firm from shutting down and otherwise letting it maximize profits at the "supporting" prices (assuming that the firm will act as a price taker; otherwise, the regulator may also need to enforce those prices).

See Quinzii (1992) for extensive background and discussion on the material presented in this section.


It should be noted that the converse result to Proposition 16.G.1, which would assert that every marginal cost price equilibrium is Pareto optimal, is *not true*. In Figure 16.G.2, for example, we show a one-consumer economy with a nonconvex production set. In the figure, $x^*$ is a marginal cost price equilibrium with transfers for the price system $p=(1,1)$. Yet, allocation $x'$ yields the consumer a higher utility. Informally, this occurs because marginal cost pricing neglects second-order conditions and it may therefore happen that, as at allocation $x^*$, the second-order conditions for the social utility maximization problem are not fulfilled. As a result, satisfaction of the first-order marginal optimality conditions (which in the case of Figure 16.G.2 amounts simply to the tangency of the indifference curve and the production surface) does not ensure that the allocation is Pareto optimal. (See Exercise 16.G.4 for more on this topic.)

## APPENDIX A: TECHNICAL PROPERTIES OF THE SET OF FEASIBLE ALLOCATIONS

The set of feasible allocations is

$$
\begin{aligned}
A=\{(x_1,\dots,x_I,y_1,\dots,y_J)\in X_1\times\cdots\times X_I\times Y_1\times\cdots\times Y_J:\ &\sum_i x_i=\bar\omega+\sum_j y_j\}\\
&\subset\mathbb{R}^{LI}\times\mathbb{R}^{LJ}.
\end{aligned}
$$

Our economic problem would not be very interesting if there were no feasible allocations for the economy or if we could give every consumer an unboundedly large consumption vector. We might therefore simply assume that $A$ is nonempty, bounded, and, for good measure, closed (i.e., nonempty and compact). In Chapter 17, where this technical point becomes important for the study of the existence of Walrasian equilibria, we assume exactly this. Nonetheless, it is useful to give, once and for all, a set of sufficient conditions for these very basic properties to hold.

**Proposition 16.AA.1:**　Suppose that

　(i) Every $X_i$:

　　(i.1) is closed;

　　(i.2) is bounded below (i.e., there is $r>0$ such that $x_{\ell i}>-r$ for every $\ell$ and $i$; in words, no consumer can supply to the market an arbitrarily large amount of any good).

　(ii) Every $Y_j$ is closed. Moreover, the aggregate production set $Y=\sum_j Y_j$:[27]

　　(ii.1) is convex;

　　(ii.2) admits the possibility of inaction (i.e., $0\in Y$);

　　(ii.3) satisfies the no-free-lunch property (i.e., $y\ge 0$ and $y\in Y$ implies $y=0$);

　　(ii.4) is irreversible ($y\in Y$ and $-y\in Y$ implies $y=0$).

Then the set of feasible allocations $A$ is closed and bounded [i.e., there is $r>0$ such that $|x_{\ell i}|<r$ and $|y_{\ell j}|<r$ for all $i$, $j$, $\ell$ and any $(x,y)\in A$]. If, moreover, $-\mathbb{R}_+^L\subset Y$ and we can choose $\hat x_i\in X_i$ for every $i$ in such a manner that $\sum_i\hat x_i\le\bar\omega$, then $A$ is nonempty.

> **[Note 27]**　See Section 5.B for a discussion of conditions (ii.1) to (ii.4).

**Proof:**　The proof of this proposition is rather technical, and we shall not give it. Nonetheless, we shall say a few words regarding the logic of the result.

The nonemptiness part is clear enough because we have $\hat x_i\in X_i$ for every $i$ and $\sum_i\hat x_i-\bar\omega\in-\mathbb{R}_+^L\subset Y$. Thus, an allocation with individual consumptions $(\hat x_1,\dots,\hat x_I)$ and aggregate production vector $\sum_i\hat x_i-\bar\omega$ is feasible.

Similarly, the closedness of $A$ is a direct consequence of the closedness assumptions on the consumption and production sets (see Exercise 16.AA.1).

What remains is to show that $A$ is bounded. To gain some understanding, suppose that $J=1$ and $X_i=\mathbb{R}_+^L$ for every $i$ (as long as every $X_i$ is bounded below, the argument for general consumption sets is similar). In Figure 16.AA.1, we represent the set of feasible aggregate consumption bundles $(Y+\{\bar\omega\})\cap\mathbb{R}_+^L$, that is, the set of nonnegative vectors obtained when the origin of $Y$ is shifted to $\bar\omega\ge 0$. It is intuitive from the figure that this set can be unbounded above only if $Y$ contains nonnegative, nonzero vectors and so violates the no-free-lunch condition.

![Figure 16.AA.1](../images/chapter16/fig16AA1-compact-feasible-set.png)

*Figure 16.AA.1　The set of feasible aggregate consumption vectors is compact.*

You should verify, however, that this intuition also depends on three facts: $0\in Y$, $Y$ is closed, and $Y$ is convex (see Exercise 16.AA.2). Note now that if the set of feasible aggregate consumptions is bounded, then, a fortiori, so are the sets of feasible individual consumptions and the set of feasible productions (because $J=1$, we get this set by subtracting $\bar\omega$ from each feasible aggregate consumption vector). Hence, $A$ is bounded.

The case with several production sets is more delicate, and it is here that the irreversibility assumption comes to the rescue. Very informally, we can derive, as in the preceding paragraph, the boundedness of feasible *aggregate* productions and feasible individual consumptions. Now, the only way that unboundedness would be possible at the individual production level while remaining bounded in the aggregate is if, so to speak, the unboundedness in one individual production plan was to be canceled by the unboundedness of another. However, this would imply that the collection of all technologies in the economy (i.e., the aggregate production set) allows the reversal of some technologies (see Exercise 16.AA.3 for more details). Incidentally, it can also be shown that irreversibility, with the other assumptions, yields the closedness of $Y$, so we do not actually need to assume this separately. $\blacksquare$

Proposition 16.AA.2 gives an important implication of the compactness of the set of feasible allocations for the form of the utility possibility set.

**Proposition 16.AA.2:**　Suppose that the set of feasible allocations $A$ is nonempty, closed, and bounded and that utility functions $u_i(\cdot)$ are continuous. Then the utility possibility set $U$ is closed and bounded above.

**Proof:**　Note that $U=U'-\mathbb{R}_+^L$ where

$$
U'=\{(u_1(x_1),\dots,u_I(x_I)): (x,y)\in A\}\subset\mathbb{R}^L.
$$

Thus, $U'$ is the image of the compact set $A$ under a continuous function and is therefore itself a compact set (see Section M.F of the Mathematical Appendix). From this, the closedness and the boundedness above of $U=U'-\mathbb{R}_+^L$ follow directly. $\blacksquare$

## REFERENCES

Allais, M. (1953). *Traité d'économie pure*. Paris: Publications du CNRS.

Arrow, K., and F. Hahn. (1971). *General Competitive Analysis*. San Francisco: Holden-Day.

Debreu, G. (1959). *Theory of Value*. New York: Wiley.

Koopmans, T. (1957). *Three Essays on the State of Economic Science*. New York: McGraw-Hill.

Lange, O. (1942). The foundation of welfare economics. *Econometrica* **10**: 215–228.

Quinzii, M. (1992). *Increasing Returns and Efficiency*. New York: Oxford University Press.

Samuelson, P. (1947). *Foundations of Economic Analysis*. Cambridge, Mass.: Harvard University Press.

## EXERCISES

**16.C.1**$^{\mathrm{B}}$　Show that if a consumption set $X_i\subset\mathbb{R}^L$ is nonempty, closed, and bounded and the preference relation $\succsim_i$ on $X_i$ is continuous, then $\succsim_i$ cannot be locally nonsatiated. [*Hint:* Show that the continuous utility function representing $\succsim_i$ must have a maximum of $X_i$; see Section M.F of the Mathematical Appendix on this.]

**16.C.2**$^{\mathrm{A}}$　Suppose that the preference relation $\succsim_i$ is locally nonsatiated and that $x_i^*$ is maximal for $\succsim_i$ in set $\{x_i\in X_i: p\cdot x_i\le w_i\}$. Prove that the following property holds: "If $x_i\succsim_i x_i^*$ then $p\cdot x_i\ge w_i$."

**16.C.3**$^{\mathrm{B}}$　In this exercise you are asked to establish the first welfare theorem under a set of assumptions compatible with satiation. Suppose that every $X_i$ is nonempty and convex and that every $\succsim_i$ is strictly convex (i.e., if $x_i'\succsim_i x_i$ and $x_i'\ne x_i$ then $\alpha x_i'+(1-\alpha)x_i\succ_i x_i$ whenever $0<\alpha<1$). Prove the following:

　(a) Every $i$ can have at most one global satiation point and preferences are locally nonsatiated at any consumption bundle different from the single global satiation point.

　(b) Any price equilibrium with transfers is a Pareto optimum.

**16.C.4**$^{\mathrm{A}}$　Suppose that for each individual there is a "pleasure function" depending on her own consumption only, given by $u_i(x_i)$. Every individual's utility depends positively on her own and everyone else's "pleasure" according to the utility function

$$
U_i(x_1,\dots,x_I)=U_i(u_1(x_1),u_2(x_2),\dots,u_I(x_I)).
$$

Show that if $x=(x_1,\dots,x_I)$ is Pareto optimal relative to the $U_i(\cdot)$'s, then $(x_1,\dots,x_I)$ is also a Pareto optimum relative to the $u_i$'s. Does this mean that a community of altruists can use competitive markets to attain Pareto optima? Does your argument depend on the concavity of the $u_i$'s, or the $U_i$'s?

**16.D.1**$^{\mathrm{A}}$　Prove that if preferences are locally nonsatiated then the condition: "if $x_i\succsim_i x_i^*$ then $p\cdot x_i\ge p\cdot x_i^*$" is equivalent to the condition: "$x_i^*$ is expenditure minimizing for the price vector $p$ in the set $\{x_i\in X_i: x_i\succsim_i x_i^*\}$."

**16.D.2**$^{\mathrm{B}}$　Exhibit a one-firm, one-consumer economy in which the production set is convex, the preference relation is continuous and convex, and there is nevertheless a Pareto optimal allocation that can be supported neither as a price equilibrium with transfers nor as a price quasiequilibrium with transfers. Which condition of Proposition 16.D.1 fails?

**16.D.3**$^{\mathrm{B}}$　Suppose that we have an economy with continuous and strongly monotone preferences (consumption sets are $X_i=\mathbb{R}_+^L$). Suppose also that a strictly positive production is possible; that is, there are $y_j\in Y_j$ such that $\sum_j y_j+\bar\omega\gg 0$. Prove that any price quasiequilibrium with transfers must be a price equilibrium with transfers. [*Hint:* Show first that $w_i>0$ for some $i$ and then argue that $p\gg 0$.]

**16.D.4**$^{\mathrm{C}}$　Consider a two-good exchange economy with $r$ identical consumers. The consumption set is $\mathbb{R}_+^2$, the individual endowments are $\omega\in\mathbb{R}_{++}^2$, and the preferences are continuous and strongly monotone but not necessarily convex. Argue that the symmetric allocation in which every consumer gets her initial allocation is either a Walrasian equilibrium (for some price vector $p$) or, if it is not, then for $r$ large enough it is not a Pareto optimum. [*Hint:* the differentiable case is simpler.]

**16.E.1**$^{\mathrm{B}}$　Given a utility possibility set $U$, denote by $U'\subset U$ the subset actually achieved by feasible allocations:

$$
U'=\{(u_1(x_1),\dots,u_I(x_I)): \sum_i x_i=\sum_j y_j+\bar\omega \text{ for some } y_j\in Y_j\}.
$$

(Relative to $U'$, the set $U$ allows for free disposal of utility).

　(a) Give a two-consumer, two-commodity exchange example showing that it is possible for a point of $U'$ to belong to the boundary of $U$ and *not* be a Pareto optimum.

　(b) Suppose that every $Y_j$ satisfies free disposal and $0\in Y_j$. Also, assume that for every $i$, $X_i=\mathbb{R}_+^L$ and $\succsim_i$ is continuous and strongly monotone. Show that any boundary point of $U$ that belongs to $U'$ is then a Pareto optimum. [*Hint:* Let $u_i(0)=0$ for all $i$ and show first that $U'=U\cap\mathbb{R}_+^L$. Next argue that if $u\in U$ is a Pareto optimum and $0\le u'\le u$, $u'\ne u$, then we must be able to reach $u'$ with a surplus of goods relative to $u$.]

　(c) Consider an exchange economy with consumption sets equal to $\mathbb{R}_+^L$, continuous, locally nonsatiated preferences, and a strictly positive total endowment vector. Show that if $u=(u_1,\dots,u_I)$ is the utility vector corresponding to a price quasiequilibrium with transfers then $u$ cannot be in the interior of $U$; that is, there is no feasible allocation yielding higher utility to *every* consumer. [*Hint:* Show that $w_i>0$ for some $i$ and then apply Proposition 16.D.2.]

**16.E.2**$^{\mathrm{B}}$　Show that the utility possibility set $U$ of an economy with convex production and consumption sets and with concave utility functions is convex.

**16.F.1**$^{\mathrm{B}}$　In text.

**16.F.2**$^{\mathrm{A}}$　Derive the first-order conditions (16.F.2) and (16.F.3) of the maximization problem (16.F.1).

**16.F.3**$^{\mathrm{A}}$　Derive conditions (16.F.4), (16.F.5), and (16.F.6) from the first-order conditions (16.F.2) and (16.F.3).

**16.F.4**$^{\mathrm{A}}$　Derive the first-order conditions (16.F.4), (16.F.5), and (16.F.6) from problems (16.F.7), (16.F.8), and (16.F.9), respectively.

**16.G.1**$^{\mathrm{A}}$　Prove Proposition 16.G.1 using the first-order conditions (16.F.2) and (16.F.3).

**16.G.2**$^{\mathrm{A}}$　In text.

**16.G.3**$^{\mathrm{B}}$　Exhibit graphically a one-consumer, one-firm economy with two inputs and one output where at the (unique) marginal cost price equilibrium, cost is *not* minimized. [*Hint:* Choose the production function to violate quasiconcavity.]

**16.G.4**$^{\mathrm{B}}$　Show that under the general conditions of Section 16.G if there is a single consumer (perhaps a normative representative consumer) with convex preferences, then there exists at least one marginal cost price equilibrium that is an optimum.

**16.G.5**$^{\mathrm{B}}$　In a certain economy there are two commodities, education ($e$) and food ($f$), produced by using labor ($L$) and land ($T$) according to the production functions

$$
e=(\text{Min}\{L,T\})^2 \qquad\text{and}\qquad f=(LT)^{1/2}
$$

There is a single consumer with the utility function

$$
u(e,f)=e^{\alpha}f^{(1-\alpha)},
$$

and endowment $(\omega_L,\omega_T)$. To ease the calculations, take $\omega_L=\omega_T=1$ and $\alpha=\tfrac{1}{2}$.

　(a) Find the optimal allocation of the endowments to their productive uses.

　(b) Recognizing that the production of education entails increasing returns to scale, the government of this economy decides to control the education industry and finance its operation with a lump-sum tax on the consumer. The consumption of education is competitive in the sense that the consumer can choose any amount of education and food desired at the going prices. The food industry remains competitive in both its production and consumption aspects. Assuming that the education industry minimizes cost, find the marginal cost of education at the optimum. Show that if this price of education were announced, together with a lump-sum tax to finance the deficit incurred when the education sector produces the optimal amount at this price for its product, then the consumer's choice of education will be at the optimal level.

　(c) What is the level of the lump-sum tax necessary to decentralize this optimum in the manner described in (b)?

Now suppose there are two consumers and that their preferences are identical to those above. One owns all of the land and the other owns all of the labor. In this society, arbitrary lump-sum taxes are not possible. It is the law that any deficit incurred by a public enterprise must be covered by a tax on the value of land.

　(d) In appropriate notation, write the transfer from the landowner as a function of the government's planned production of education.

　(e) Find a marginal cost price equilibrium for this economy where transfers have to be compatible with the transfer function specified in (d). Is it Pareto optimal?

**16.AA.1**$^{\mathrm{A}}$　Show that if every $X_i$ and every $Y_j$ is closed, then the set $A$ of feasible allocations is closed.

**16.AA.2**$^{\mathrm{B}}$　Show that $(Y+\{\bar\omega\})\cap\mathbb{R}_+^L$ is compact if the following four assumptions are satisfied: (i) $Y$ is closed, (ii) $Y$ is convex, (iii) $0\in Y$, and (iv) if $v\in Y\cap\mathbb{R}_+^L$ then $v=0$. Exhibit graphically four examples showing that each of the four assumptions is indispensable.

**16.AA.3**$^{\mathrm{B}}$　Suppose that $Y=Y_1+Y_2\subset\mathbb{R}_+^L$ satisfies the assumptions given in Exercise 16.AA.2 and that $0\in Y_1$, $0\in Y_2$. Argue that if the irreversibility assumption holds for $Y$ then $\{y_1\in Y_1: y_1+y_2+\bar\omega\ge 0 \text{ for some } y_2\in Y_2\}$ is bounded.
