---
title: "Chapter 8 Solutions: Simultaneous-Move Games"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "186–208"
printed_pages: "8-1—8-23"
transcribed: "2026-12-02"
---

# Chapter 8　Simultaneous-Move Games
**8.B.1**　Firm $i$ chooses $h_i$ to maximize $\alpha \sum_j h_j + \beta \left(\prod_j h_j\right) - w_i (h_i)^2$. The F.O.C. is: $\alpha + \beta \left(\prod_{j \neq i} h_j\right) - 2 w_i h_i = 0$. The best response function for firm $i$ is therefore: $h_i = \left[\alpha + \beta \left(\prod_{j \neq i} h_j\right)\right] \frac{1}{2 w_i}$. Therefore firm $i$ has a strictly dominant strategy iff $\beta = 0$, i.e., if the best response function of $i$ is not dependent on the action of the other firms. If $\beta = 0$, firm $i$’s strictly dominant strategy is $h_i = \frac{\alpha}{2 w_i}$.

**8.B.2**　(a) Suppose $s_i^1 \in S_i$ and $s_i^2 \in S_i$ are two weakly dominant strategies for player $i$. This implies that $u_i(s_i^1, s_{-i}) \geq u_i(s_i^*, s_{-i})$ $\forall s_i^* \in S_i$ and $\forall s_{-i} \in S_{-i}$, and $u_i(s_i^2, s_{-i}) \geq u_i(s_i^*, s_{-i})$ $\forall s_i^* \in S_i$ and $\forall s_{-i} \in S_{-i}$. In particular, $u_i(s_i^1, s_{-i}) \geq u_i(s_i^2, s_{-i})$ and $u_i(s_i^2, s_{-i}) \geq u_i(s_i^1, s_{-i})$ $\forall s_{-i} \in S_{-i}$. Therefore, $u_i(s_i^1, s_{-i}) = u_i(s_i^2, s_{-i})$ $\forall s_{-i} \in S_{-i}$.

(b)

![Figure 8.B.2](../images/chapter8/fig8B2-two-weak-dominants.png)

*Figure 8.B.2*

　Both of player 1’s strategies (U) and (D) are weakly dominant. However, player 2 prefers that player 1 uses strategy (U).

**8.B.3**　Suppose not. Assume bidder $i$ bids $b_i > v_i$. Then if some other bidder bids something larger than $b_i$, bidder $i$ is just as well of as if he would have bid $v_i$. If all other players bid lower than $v_i$, then bidder $i$ obtains the object and pays the amount of the second highest bid. If the second highest bid is $b_j < v_i$, this results in the same payoff for player $i$ as if he bid $v_i$. However, suppose that the second highest bid of the other is $b_j > v_i$. Then, by bidding $b_i$ bidder $i$ will win the object and obtain a negative payoff. By bidding $v_i$ he will not win the object and obtain a payoff of zero. Therefore, bidding $b_i > v_i$ is weakly dominated by bidding $v_i$.

　Suppose bidder $i$ bids $b_i < v_i$. Then if all other bidders bid something smaller than $b_i$, bidder $i$ is just as well of as if he would have bid $v_i$. He will win the object and pay the the second highest bid. If some other player bids higher than $v_i$, then bidder $i$ does not win the object regardless whether he bids $b_i$ or $v_i$. However, suppose that nobody bids higher than $v_i$ and the highest bid of the other players is $b_j$ with $b_i < b_j < v_i$. Then by bidding $b_i$ bidder $i$ will not win the object, therefore getting a payoff of 0. By bidding $v_i$, he would win the object, pay $b_j < v_i$, and thus obtain a payoff of $v_i - b_j > 0$. Therefore, bidding $b_i < v_i$ is weakly dominated by bidding $v_i$. This argument implies that bidding $v_i$ is a weakly dominant strategy.

**8.B.4**　Call the set of strategies for player $i$ that remain after $N$ rounds of deletion of strictly dominated strategies $\Sigma_i^N$. Suppose $s_i \in \Sigma_i^N$ is a strictly dominated strategy given the strategies $\Sigma_{-i}^N$ of the other players Therefore, there exists a strategy $s_i^* \in \Sigma_i^N$, which is not a strictly dominated strategy given $\Sigma_{-i}^N$, which strictly dominates $s_i$. Suppose further that $s_i$ will not be deleted in the $N+1$ round.

　Since $s_i$ was strictly dominated by $s_i^*$ given $\Sigma_{-i}^N$, it will still be strictly dominated by $s_i^*$ given $\Sigma_{-i}^{N+1} \subseteq \Sigma_{-i}^N$, and $s_i^* \in \Sigma_i^{N+1}$ (with the given assumptions). Thus the strategy $s_i$ will be deleted in the next round.

　(Note: If $s_i$ is only weakly dominated by $s_i^*$ given $\Sigma_{-i}^N$, then $s_i$ may no longer be weakly dominated given $\Sigma_{-i}^{N+1}$ since $\Sigma_{-i}^{N+1}$ may no longer include the strategies of the opponent relative to which some other strategy of player $i$ will strictly be better. Thus the order of deletion does matter for the set of strategies surviving a process of iterated deletion of weakly dominated strategies).

**8.B.5**　(a) Suppose, player $j$ produces $q_j$. Player $i$’s best response can be calculated by maximizing (this is symmetric for both players):

$$\max\ [a - b(q_i + q_j) - c] q_i$$

which yields the F.O.C: $[a - b(2q_i + q_j) - c] = 0$, so the best response is: $b_i(q_j) = \frac{a-c}{2b} - \frac{q_j}{2}$.

　Now, since $q_1 \geq 0$, $q_2 \leq (a-c)/2b$ (all other strategies would be strictly dominated by $q_2 = (a-c)/2b$). Therefore, since $q_2 \leq (a-c)/2b$, we have that $q_1 \geq (a-c)/2b - (a-c)/4b = (a-c)/4b$. Thus, since $q_1 \geq (a-c)/4b$, then $q_2 \leq (a-c)/2b - (a-c)/8b = 3(a-c)/8b$. Continuing in this fashion we will obtain: $q = (a-c)/2b - q/2$. Thus, after successive elimination of strictly dominated strategies, $q_1 = q_2 = (a-c)/3b$.

(b) Suppose, player $j$ produces $q_j$ and player $h$ produces $q_h$. Player $i$’s best response can be calculated by maximizing $[a - b(q_i + q_j + q_h) - c]q_i$, which yields the F.O.C $[a - b(2q_i + q_j + q_h) - c] = 0$, implying the best response: $b_i(q_j, q_h) = (a-c)/2b - (q_j + q_h)/2$.

　Now, since $q_2, q_3 \geq 0$, $q_1 \leq (a-c)/2b$ (all other strategies would strictly be dominated by $q_1 = (a-c)/2b$). Thus, since $q_1 \leq (a-c)/2b$ and similarly $q_3 \leq (a-c)/2b$, we have $q_2 \geq (a-c)/2b - [2(a-c)/2b]/2 = 0$. Therefore, successive elimination of strictly dominated strategies, implies that $q_1, q_2, q_3 \geq 0$ and $q_1, q_2, q_3 \leq (a-c)/2b$. However, a unique prediction cannot be obtained.

**8.B.6**　Suppose $s_i^*$ is strictly dominated by the strategy $\sigma_i^*$. Suppose further that $\sigma_i$ is a mixed strategy in which $s_i^*$ is played with strictly positive probability $\sigma_i(s_i^*) > 0$. We claim that $\sigma_i$ is strictly dominated by the mixed strategy $\sigma_i'$, which is equivalent to $\sigma_i$ except that instead of playing $s_i^*$ with probability $\sigma_i(s_i^*)$ it plays $\sigma_i^*$ with probability $\sigma_i(s_i^*)$. This follows since:

$$u_i(\sigma_i, \sigma_{-i}) = \sum_{s_i} \sigma_i(s_i) u_i(s_i, \sigma_{-i})$$

$$= \sum_{s_i \neq s_i^*} \sigma_i(s_i) u_i(s_i, \sigma_{-i}) + \sigma_i(s_i^*) u_i(s_i^*, \sigma_{-i})$$

$$< \sum_{s_i \neq s_i^*} \sigma_i(s_i) u_i(s_i, \sigma_{-i}) + \sigma_i(s_i^*) u_i(\sigma_i^*, \sigma_{-i})$$

$$= u_i(\sigma_i', \sigma_{-i}) \qquad \text{for all } \sigma_{-i} \in \Delta(S_{-i}).$$

**8.B.7**　Suppose in negation that $\sigma_i$ is a strictly dominant mixed strategy of player $i$, and suppose, $s_i^1, \ldots, s_i^N$ are the pure strategies that are played with positive probability in the mixed strategy $\sigma_i$. Since $\sigma_i$ is a strictly dominant strategy: $u_i(\sigma_i, s_{-i}) > u_i(s_i^*, s_{-i})$ $\forall s_i^* \in S_i$ and $\forall s_{-i} \in S_{-i}$. In particular, $u_i(\sigma_i, s_{-i}) > u_i(s_i^j, s_{-i})$ $\forall j = 1, \ldots, N$. This implies that

$$u_i(\sigma_i, s_{-i}) > \sum_{j=1}^{N} \left[\sigma_i(s_i^j) u_i(s_i^j, s_{-i})\right] = u_i(\sigma_i, s_{-i}), \text{ a contradiction.}$$

**8.C.1**　Notice that the elimination of strategies that are never a best-response is more demanding than strictly dominated strategy elimination. Thus, in every round of elimination, the deletion of never a best response deletes more strategies than the deletion of strictly dominated strategies.

　Therefore, if the elimination of strictly dominated strategies yields a unique prediction in a game, then the elimination of strategies that are never a best-response cannot yield more than one strategy. Since a rationalizable strategy always exist, the elimination of strategies that are never a best-response will then also yield a unique prediction.

　If the unique rationalizable strategy is not the unique prediction after elimination of strictly dominated strategies, then there exist a round of elimination in which this unique rationalizable strategy was strictly dominated. However, if this strategy was strictly dominated it was also never a best-response. This contradicts the assumption that the strategy is rationalizable. Therefore, both procedures must yield the same prediction.

**8.C.2**　Call the set of strategies for player $i$ that remain after $N$ rounds of deletion of never best-response strategies $\Sigma_i^N$. Suppose $s_i$ is never a best-response to any strategy in $\Sigma_{-i}^N$. Suppose further that $s_i$ will not be deleted in the $N+1$ round. Since $s_i$ was never a best response to a strategy in $\Sigma_{-i}^N$, it will clearly not be a best-response to a strategy in $\Sigma_{-i}^{N+1} \subseteq \Sigma_{-i}^N$. Thus this strategy will be deleted in the next round.

**8.C.3**　Suppose that $s_1$ is a pure strategy of player 1 that is never a best response for any mixed strategy of player 2. Suppose in negation that $s_1$ is not strictly dominated. Construct the following correspondence for any $\sigma_i \in \Delta(S_i)$ for $i = 1, 2$:

$$(\sigma_1, \sigma_2) \to \{\hat\sigma_1 \mid \hat\sigma_1 \in \operatorname{argmax} g_1(\sigma_1, \sigma_2)\} \times \{\hat\sigma_2 \mid g_1(s_1, \hat\sigma_2) \succcurlyeq g_1(\sigma_1, \hat\sigma_2)\}.$$

　The first part of this correspondence is the best response function for player 1 and therefore satisfies all the conditions of the Kakutani fixed point theorem. The second part of the correspondence is the set of mixed strategies of player 2, for which $s_1$ is not strictly dominated (it is a non-empty set since $s_1$ is not a strictly dominated strategy. i.e., it is not strictly dominated by $\sigma_1$). Therefore, the second part of the correspondence is convex valued and upper hemicontinuous due to the usual assumptions. Thus, by Kakutani’s theorem there exists a fixed point $(\sigma_1^*, \sigma_2^*)$ of this correspondence such that $g_1(s_1, \sigma_2^*) \succcurlyeq g_1(\sigma_1^*, \sigma_2^*)$ from the second part of the correspondence, and $g_1(\sigma_1^*, \sigma_2^*) \succcurlyeq g_1(\sigma_1, \sigma_2^*)$ for all $\sigma_1 \in \Delta(S_1)$. Therefore, $g_1(s_1, \sigma_2^*) \succcurlyeq g_1(\sigma_1, \sigma_2^*)$ for all $\sigma_1 \in \Delta(S_1)$, which contradicts the assumption that $s_1$ is a pure strategy of player 1 that is never a best response for any mixed strategy of player 2. Therefore, if $s_1$ is a pure strategy of player 1 that is never a best response for any mixed strategy of player 2, then $s_1$ is strictly dominated by some mixed strategy of player 1.

**8.C.4**　[First Printing Errata: a typo appears in the lower left box of the payoff matrix. Player 1’s payoff should be $\pi + 4\varepsilon$ and **not** $\eta + 4\varepsilon$.]

　For the continuation of this answer, a strategy for player 2 is to play u with probability $\alpha$ and D with probability $1-\alpha$, and for player 3 is to play l with probability $\beta$ and r with probability $1-\beta$. Denote by $P_A$ the expected payoff of player 1 when action $A \in \{L, M, R\}$ is taken given $\alpha$ and $\beta$. Direct calculation and simple algebra yield:

$$P_M = \pi + \left(\frac{3\alpha + 3\beta}{2} - 3\alpha\beta - 1\right)\eta$$

$$P_L = \pi + (2\beta - 1)\varepsilon$$

$$P_R = \pi + (1 - 2\beta)\varepsilon$$

(a) To show that M is never a best response to any pair of strategies of players 2 and 3, $(\alpha, \beta)$, we have three cases:

**Case 1: $\beta > 1/2$**

　Note that in this case $\partial P_M / \partial \alpha = \eta[3/2 - 3\beta] < 0$. Thus the highest payoff for player 1 if he plays M is obtained when $\alpha = 0$, and his payoff will be $P_M(\alpha = 0) = \pi + \eta\left[\frac{3}{2}\beta - 1\right] < \pi + 4\varepsilon\left[\frac{3}{2}\beta - 1\right] < \pi + 4\varepsilon[2\beta - 1] = P_L$. Further note that $P_L$ is independent of $\alpha$, so that these inequalities hold for all $\alpha$. Therefore, M cannot be a best response in this case.

**Case 2: $\beta < 1/2$**

　Now, $\partial P_M / \partial \alpha > 0$, the highest payoff for player 1 if he plays M is obtained when $\alpha = 1$, and his payoff is $P_M(\alpha = 1) = \pi + \eta\left[\frac{3}{2} + \frac{3}{2}\beta - 3\beta - 1\right] = \pi + \eta\left[\frac{1}{2} - \frac{3}{2}\beta\right] < \pi + \eta\left[\frac{1}{2} - \frac{3}{2}\beta + \frac{1}{2} - \beta\right] < \pi + 4\varepsilon[1 - 2\beta] = P_R$. Further note that $P_R$ is independent of $\alpha$, so that these inequalities hold for all $\alpha$. Therefore, M cannot be a best response in this case.

**Case 3: $\beta = 1/2$**

　In this case $P_M = \pi - \frac{\eta}{4} < \pi = P_R = P_L$. This concludes that M can never be a best response.

(b) Suppose in negation that there exists a mixed strategy, in which player 1 plays R with probability $\gamma$ and L with probability $1-\gamma$, that strictly dominates M.

**Case 1: $\gamma \leq 1/2$**

　If $\beta = 0$ and $\alpha = 1$ then $P_M = \pi + \eta/2 > \pi$. The mixed strategy will give a payoff of $\pi - 4\varepsilon(1-2\gamma) \leq \pi$. Therefore, M cannot be a strictly dominated by the mixed strategy in this case.

**Case 2: $\gamma > 1/2$**

　If $\beta = 1$ and $\alpha = 0$ then $P_M = \pi + \eta/2 > \pi$. The mixed strategy will give a payoff of $\pi - 4\varepsilon(2\gamma-1) \leq \pi$. Therefore, M cannot be a strictly dominated by the mixed strategy in this case. This implies a contradiction, so that M cannot be strictly dominated.

(c) Suppose players correlate in the following way: Players 2 and 3 play (U, r) with probability 1/2 and (D, l) with probability 1/2. Any mixed strategy for player 1 involving only L and R will give him a payoff of $\pi$. However, playing M will yield him a payoff of $\pi + \eta/2$. Thus M is a best-response to the above correlated strategy of player 2 and 3.

**8.D.1**　We know already from section 8.C that $a_4$ and $b_4$ are not rationalizable strategies. Thus, these strategies cannot be played with positive probability in a mixed strategy Nash equilibrium. Suppose that there exists a mixed strategy equilibrium in which $a_1$ and $a_3$ are both played with a strictly positive probability. Then the expected payoff from playing either one of them has to be equal (see exercise 8.D.2). This implies that the probability that player 2 plays $b_1$ has to be equal to the probability that he plays $b_3$. Now, suppose that player 2 plays $b_1$ and $b_3$ with probability $\alpha$ and $b_2$ with probability $1-2\alpha$. The expected payoff for player 1 obtained by playing either $a_1$ or $a_3$ equals: $7\alpha + (1-2\alpha)2$. The expected payoff for player 1 when playing $a_2$ equals: $5\alpha + 5\alpha + (1-2\alpha)3 = 10\alpha + (1-2\alpha)3 > 7\alpha + (1-2\alpha)2$. Therefore, in a mixed strategy equilibrium $a_1$ and $a_3$ cannot both be played with positive probability since playing $a_2$ would give the player a larger payoff.

　Suppose, there exists a mixed strategy equilibrium in which player 1 plays $a_1$ and $a_2$ with strictly positive probability. Clearly, player 2’s best response to this strategy of player 1 does not involve playing $b_3$ with strictly positive probability (given the strategy of player 1, playing $b_2$ is strictly better for player 2). Thus player 2 will play $b_1$ with probability $\beta$ and $b_2$ with probability $1-\beta$. The payoff for player 1 from playing $a_1$ equals: $(1-\beta)2$, playing $a_2$ yields: $5\beta + (1-\beta)3 > (1-\beta)2$. Therefore, in a mixed strategy equilibrium $a_1$ and $a_2$ cannot both be played with strictly positive probability since playing $a_2$ is always better.

　Similarly, it can be shown that there exists no mixed strategy equilibrium in which $a_2$ and $a_3$ are both played with strictly positive probability. Therefore, player 1 always plays $a_2$ in a Nash equilibrium. Player 2 will then play his best response $b_2$. Thus $(a_2, b_2)$ being played with certainty is the unique mixed strategy equilibrium.

**8.D.2**　We will show that any Nash equilibrium (NE) must be in $S^\infty$, the set of strategies which survive iterated strict dominance. Since it is assumed that this set contains one element, this will prove the required result.

　Let $(s_1^*, s_2^*, \ldots, s_I^*)$ be a (mixed) NE and suppose in negation that it does not survive iterated strict dominance. Let $i$ be the player whose strategy is first ruled out in the iterative process (say in the $k$th round). Therefore, there exists $\sigma_i$ and $a_i$ such that $u_i(\sigma_i, s_{-i}^*) > u_i(a_i, s_{-i}^*)$ $\forall s_{-i} \in S_{-i}^{k-1}$, and $a_i$ is played with positive probability $s_i^*(a_i)$. Since $k$ is the first round at which any of the NE strategies, $(s_1^*, s_2^*, \ldots, s_I^*)$, are ruled out, we must have that $s_{-i}^* \in S_{-i}^{k-1}$. Hence, $u_i(\sigma_i, s_{-i}^*) > u_i(a_i, s_{-i}^*)$. Let the strategy $s_i'$ be derived from $s_i^*$ except that any probability of playing $a_i$ is replaced by playing $\sigma_i$. We thus have that:

$$u_i(s_i', s_{-i}^*) = u_i(s_i^*, s_{-i}^*) + s_i^*(a_i) \cdot [u_i(\sigma_i, s_{-i}^*) - u_i(a_i, s_{-i}^*)] > u_i(s_i^*, s_{-i}^*)$$

　which contradicts the assumption that $(s_1^*, s_2^*, \ldots, s_I^*)$ is a NE.

**8.D.3**　First of all, notice that the first auction bid is a simultaneous move game where a strategy for a player consists of a bid. Let $b_1$ be the bid of Player 1, and $b_2$ be the bid of Player 2.

(i)　If $b_1 > b_2$, Player 1 gets the object and pays $b_1$ for it; Player 2 does not get the object. Thus, in this case:

$$\begin{cases} u_1(b_1, b_2) = v_1 - b_1 \quad [\text{1's valuation of the object minus what he has to pay for it].} \\ u_2(b_1, b_2) = 0 \end{cases}$$

(ii)　Similarly, if $b_2 > b_1$:

$$\begin{cases} u_1(b_1, b_2) = 0 \\ u_2(b_1, b_2) = v_2 - b_2 \end{cases}$$

(iii)　If $b_1 = b_2$, each player gets the object with probability $\frac{1}{2}$:

$$u_1(b_1 + b_2) = \frac{1}{2}(v_1 - b_1) + \frac{1}{2} \cdot 0 = \frac{(v_1 - b_1)}{2}.$$

　Similarly: $u_2(b_1, b_2) = \frac{(v_2 - b_2)}{2}$

　Therefore, we have for $i, j \in \{1, 2\}$, $i \neq j$:

$$u_i(b_1, b_2) = \begin{cases} 0, & b_i < b_j \\ \frac{1}{2}(v_i - b_i), & b_1 = b_2 \\ (v_i - b_i), & b_i > b_j \end{cases}$$

(a) We claim that no strategy for player 1 is strictly dominated. Suppose in negation that $b_1$ is strictly dominated by $b_1'$, i.e., for any $b_2$: $u_1(b_1', b_2) > u_1(b_1, b_2)$. Take $b_2^* = \max (b_1, b_1') + 1$, then: $b_2^* > b_1$, and $b_2^* > b_1'$. Hence, $u_1(b_1', b_2^*) = u_1(b_1, b_2^*) = 0$, a contradiction. Therefore, no strategy for player 1 is strictly dominated. Similarly, one can prove that no strategy for player 2 is strictly dominated, and thus no strategies are strictly dominated.

(b) We now claim that any strategy $b_1$ for Player 1 such that $b_1 > v_1$, is weakly dominated by $v_1$. Note that, if $b_1 > v_1$:

- (i) If $b_2 < v_1$: $u_1(v_1, b_2) = v_1 - v_1 = 0$；$u_1(b_1, b_2) = v_1 - b_1 < 0 = u(v_1, b_2)$
- (ii) If $b_2 = v_1$: $u_1(v_1, b_2) = \frac{1}{2}(v_1 - v_1) = 0$；$u_1(b_1, b_2) = v_1 - b_1 < 0 = u_1(v_1, b_2)$
- (iii) If $v_1 < b_2 < b_1$: $u_1(v_1, b_2) = 0$；$u_1(b_1, b_2) = v_1 - b_1 < 0 = u_1(v_1, b_2)$
- (iv) If $v_1 < b_2 = b_1$: $u_1(v_1, b_2) = 0$；$u_1(b_1, b_2) = 1/2(v_1 - b_1) < 0 = u_1(v_1, b_2)$
- (v) If $b_2 > b_1$: $u_1(v_1, b_2) = 0$；$u_1(b_1, b_2) = 0 = u_1(v_1, b_2)$

　Thus, in all cases, $u_1(v_1, b_2) \geq u_1(b_1, b_2)$, and in some cases strict inequality holds. Thus, $b_1 > v_1$ is weakly dominated by $v_1$. Similarly, any strategy $b_2$ for Player 2 such that $b_2 > v_2$ is weakly dominated by $v_2$.

　Now suppose $v_1 > 2$. We claim that, in this case, $b_1 = 1$ weakly dominates $b_1' = 0$. Observe that:

- (i) If $b_2 = 0$: $u_1(1, 0) = v_1 - 1$；$u_1(0, 0) = \frac{1}{2}v_1$，since $v_1 > 2$, $u_1(1, 0) - u_1(0, 0) = (v_1 - 1) - \frac{v_1}{2} = \frac{v_1}{2} - 1 > 0$
- (ii) If $b_2 = 1$: $u_1(1, 1) = \frac{1}{2}(v_1 - 1) > 0$；$u_1(0, 1) = 0$
- (iii) If $b_2 > 1$: $u_1(1, b_2) = u_1(0, b_2) = 0$.

　Thus, in all cases $u_1(1, b_2) \geq u_1(0, b_2)$, with strict inequality in some cases.

　Finally, suppose that $v_1 \in (1, 2)$. We claim that, in this case, $b_1 = v_1 - 1$ weakly dominates $b_1 = v_1$:

- (i) If $b_2 < v_1 - 1$: $u_1(v_1 - 1, b_2) = 1 > 0 = u_1(v_1, b_2)$
- (ii) If $b_2 = v_1 - 1$: $u(v_1 - 1, b_2) = 1/2 > 0 = u_1(v_1, b_2)$
- (iii) If $b_2 > v_1 - 1$: $u(v_1 - 1, b_2) = 0 = u_1(v_1, b_2)$

　Thus, in all cases, $u(v_1 - 1, b_2) \geq u(v_1, b_2)$, with strict inequality in (i) and (ii). Similarly, it can be shown that:

- if $v_2 > 2$, $b_2 = 1$ weakly dominates $b_2' = 0$
- if $v_2 \geq 1$, $b_2 = v_2 - 1$ weakly dominates $b_2' = v_2$

(c) Define the best response correspondence for Player 1 as the set of maximizers of 1's utility, given the strategy for 2. We already have the expression for $u_1(b_1, b_2)$; in order to find out the best response correspondence, all we have to do is maximize this function. Denoting this best response by $R_1(b_2)$, direct maximization of $u(b_1, b_2)$ yields:

$$R_1(b_2) = \begin{cases} \{b_2 + 1\}, & \text{if } b_2 < v_1 - 2 \\ \{b_2, b_2 + 1\}, & \text{if } b_2 = v_1 - 2 \\ \{b_2\}, & \text{if } b_2 = v_1 - 1 \\ \{0, 1, 2, \ldots, v_1\}, & \text{if } b_2 = v_1 \\ \{0, 1, 2, \ldots, b_2 - 1\} & \text{if } b_2 > v_1 \end{cases}$$

　Similarly, if $R_2(b_1)$ is the best response correspondence for Player 2:

$$R_2(b_1) = \begin{cases} \{b_1 + 1\}, & \text{if } b_1 < v_2 - 2 \\ \{b_1, b_1 + 1\}, & \text{if } b_1 = v_2 - 2 \\ \{b_1\}, & \text{if } b_1 = v_2 - 1 \\ \{0, 1, \ldots, v_2\}, & \text{if } b_1 = v_2 \\ \{0, 1, \ldots, b_1 - 1\}, & \text{if } b_1 > v_2 \end{cases}$$

　A Nash equilibrium is a pair $(b_1^*, b_2^*)$ where $b_1^* \in R_1(b_2^*)$, and $b_2^* \in R_2(b_1^*)$. It can be verified that a NE always exists, and, for sufficiently large values of $v_1$ and $v_2$ Nash equilibria are not unique.

　More explicitly, it can be shown that, for $v_1, v_2 \geq 2$ the following are Nash equilibria:

- (i) If $v_1 = v_2$: $(v_1, v_2)$, $(v_1 - 1, v_2 - 1)$, $(v_1 - 2, v_2 - 2)$
- (ii) If $v_1 = v_2 + 1$: $(v_1 - 1, v_1 - 2)$, $(v_1 - 2, v_1 - 2)$
- (iii) If $v_2 = v_1 + 1$: $(v_2 - 2, v_2 - 1)$, $(v_2 - 2, v_2 - 2)$
- (iv) If $v_1 > v_2 + 1$: $(v_1 - x, v_1 - x - 1)$, with $1 \leq x \leq v_1 - v_2$

　　Note: if $v_1 = v_2 + 2$: $(v_1 - 2, v_1 - 2)$ is also a NE.

- (v) If $v_2 > v_1 + 1$: $(v_2 - x - 1, v_2 - x)$, with $1 \leq x \leq v_2 - v_1$

　Thus, generally, uniqueness of NE does not hold, although existence does.

**8.D.4**　(a) If player $i$ demands $y \geq 100$, then any strategy of player $j$ with $x \geq 0$ is payoff equivalent. Therefore, there exists no strictly dominated strategy.

(b) Any strategy demanding more than \$100 is weakly dominated.

**Case 1:** player 2 demands $y \geq 100$. Then any strategy of player 1 with $x \geq 0$ is payoff equivalent. **Case 2:** player 2 demands $0 \leq y < 100$. Then, player 1 could demand $x = 100 - y$ and would obtain a payoff of $100 - y$. Demanding $x > 100$ will give player 1 a payoff of 0. Therefore, any strategy demanding more than \$100 is weakly dominated.

(c) Any pair $(x, 100 - x)$ with $100 \geq x \geq 0$ is a pure strategy Nash equilibrium of this game.

**Proof:** Suppose, player 1 demands $x$ with $100 \geq x \geq 0$. If player 2 demands $y = 100 - x$, his payoff will equal $100 - x \geq 0$. If player 2 demands $y > 100 - x$, the demands sum to more than \$100 and both players get 0. If player 2 demands $0 \leq y < 100 - x$, he will obtain his demand and therefore be worse off than if he would have demanded $100 - x$. Thus, if player 1 demands $x$, player 2's best response is to demand $y = 100 - x$. Similarly if player 2 demands $100 - x$, player 1's best response is to demand $x$.

**8.D.5**　(a) Let $x_1$ be the location of Vendor 1 and $x_2$ be the location of Vendor 2. Thus, we can associate a strategy for Player $i$ with $x_i \in [0, 1]$. First, let us find out the payoff function for each of the vendors. Since the price of the ice cream is regulated, we can identify the profit of each vendor with the number of customers s/he gets. Suppose that $x_1 < x_2$. In this case, all consumers located to the left of (below) $\frac{x_1 + x_2}{2}$ will purchase from Vendor 1, while all customers located to the right of $\frac{x_1 + x_2}{2}$ will buy ice cream from Vendor 2. Thus:

$$u_1(x_1, x_2) = \frac{x_1 + x_2}{2} \qquad (=\text{length of } [0, \tfrac{x_1 + x_2}{2}])$$

$$u_2(x_1, x_2) = 1 - \frac{x_1 + x_2}{2} \qquad (=\text{length of } [\tfrac{x_1 + x_2}{2}, 1])$$

　We can derive a similar result for $x_2 < x_1$:

$$u_1(x_1, x_2) = 1 - \frac{x_1 + x_2}{2}$$

$$u_2(x_1, x_2) = \frac{x_1 + x_2}{2}$$

　Now, if $x_1 = x_2$, the vendors split the business so that $u_1(x_1, x_2) = u_2(x_1, x_2) = \frac{1}{2}$. Thus, summarizing:

$$u_1(x_1, x_2) = \begin{cases} \frac{x_1 + x_2}{2}, & x_1 < x_2 \\ \frac{1}{2}, & x_1 = x_2 \\ 1 - \frac{x_1 + x_2}{2}, & x_1 > x_2 \end{cases}$$

$$u_2(x_1, x_2) = \begin{cases} 1 - \frac{x_1 + x_2}{2}, & x_1 < x_2 \\ \frac{1}{2}, & x_1 = x_2 \\ \frac{x_1 + x_2}{2}, & x_1 > x_2 \end{cases}$$

　It is straightforward to check that $x_1 = x_2 = 1/2$ constitutes a NE (no firm can do better by deviating). To show uniqueness, suppose first that $x_1 = x_2 < 1/2$. Then any firm can do better by moving by $\varepsilon > 0$ to the right, since it will sell almost $1 - x_1 > 1/2$ units rather than $1/2$ units. Similarly it can be shown that $x_1 = x_2 > 1/2$ does not constitute a NE. Suppose now that $x_1 < x_2$. Then firm 1 can do better by moving to $x_2 - \varepsilon$, with $\varepsilon > 0$, therefore this could not have been a NE. Similarly it can be shown that $x_1 > x_2$ does not constitute a NE.

(b) Suppose that an equilibrium $(x_1^*, x_2^*, x_3^*)$ exists. Suppose, first, that $x_1^* = x_2^* = x_3^*$. Then each firm will sell 1/3. But any firm can increase its sales by moving to the right (if $x_1^* = x_2^* = x_3^* < 1/2$) or the left (if $x_1^* = x_2^* = x_3^* \geq 1/2$), a contradiction. Suppose that two firms locate at the same point, let's say $x_1^* = x_2^*$. If $x_1^* = x_2^* < x_3^*$, then firm 3 can do better by moving to $x_1^* + \varepsilon$. If $x_1^* = x_2^* > x_3^*$, then firm 3 can do better by moving to $x_1^* - \varepsilon$, a contradiction. Finally, suppose that all 3 firms are located at different points. But then the firm that is located the farthest on the right will be able to increase its sales by moving to the left by $\varepsilon > 0$, a contradiction. Thus, there exists no pure strategy NE in this game.

**8.D.6**　**Case 1: u > w and l > y.**

　In this case player 1 always plays his dominant strategy $a_1$. Player 2 will play his best response to this strategy, i.e. if $v > m$ he will play $b_1$, if $v < m$ he will play $b_2$ and otherwise he will be indifferent.

**Case 2: u < w and l < y.**

　In this case player 1 always plays his dominant strategy $a_2$. Player 2 will play his best response to this strategy, i.e. if $x > z$ he will play $b_1$, if $x < z$ he will play $b_2$ and otherwise he will be indifferent.

**Case 3: v > m and x > z.**

　In this case player 2 always plays his dominant strategy $b_1$. Player 2 will play his best response to this strategy, i.e. if $u > w$ he will play $a_1$, if $u < w$ he will play $a_2$ and otherwise he will be indifferent.

**Case 4: v < m and x < z.**

　In this case player 2 always plays his dominant strategy $b_2$. Player 2 will play his best response to this strategy, i.e. if $l > y$ he will play $a_1$, if $l < y$ he will play $a_2$ and otherwise he will be indifferent.

**Case 5: all other cases.**

　Suppose player 2 plays $b_1$ with probability $\alpha$ and $b_2$ with probability $1-\alpha$. Player 1's best response will be a mixed strategy if he obtains the same payoff from playing either of his strategies:

$$\alpha u + (1-\alpha)l = \alpha w + (1-\alpha)y, \quad \Rightarrow \quad \alpha = \frac{y - l}{u + y - l - w}.$$

　Similarly suppose player 1 plays $a_1$ with probability $\beta$ and $a_2$ with probability $1-\beta$. Player 2's best response will be a mixed strategy if he obtains the same payoff from playing either of his strategies:

$$\beta v + (1-\beta)x = \beta m + (1-\beta)z, \quad \Rightarrow \quad \beta = \frac{z - x}{v + z - x - m}.$$

　Player 1 playing $a_1$ ($a_2$) with probability $\beta$ ($1-\beta$) and player 2 playing $b_1$ ($b_2$) with probability $\alpha$ ($1-\alpha$) as defined above is a mixed strategy Nash equilibrium.

**8.D.7**　(a) Suppose $\underline{w}_i = u_i(\sigma_i^*, \sigma_{-i}^*)$. The following is true by definition:

$$\underline{v}_i = \min_{\sigma_{-i}} [\max_{\sigma_i} u_i(\sigma_i, \sigma_{-i})] \geq \min_{\sigma_{-i}} [u_i(\sigma_i^*, \sigma_{-i})] = u_i(\sigma_i^*, \sigma_{-i}^*) = \underline{w}_i.$$

(b) Suppose $(\sigma_i^*, \sigma_{-i}^*)$ is a mixed strategy Nash equilibrium. We have: $u_i(\sigma_i^*, \sigma_{-i}^*) = \max_{\sigma_i} u_i(\sigma_i, \sigma_{-i}^*)$ and $u_{-i}(\sigma_i^*, \sigma_{-i}^*) = \max_{\sigma_{-i}} u_{-i}(\sigma_i^*, \sigma_{-i})$. Since this is a zero-sum game we can rewrite the second equality:

$$-u_{-i}(\sigma_i^*, \sigma_{-i}^*) = \max_{\sigma_{-i}} [-u_i(\sigma_i^*, \sigma_{-i})] \quad \text{or,} \quad u_i(\sigma_i^*, \sigma_{-i}^*) = \min_{\sigma_{-i}} u_i(\sigma_i^*, \sigma_{-i}).$$

　This yields: $\max_{\sigma_i} u_i(\sigma_i, \sigma_{-i}^*) = u_i(\sigma_i^*, \sigma_{-i}^*) = \min_{\sigma_{-i}} u_i(\sigma_i^*, \sigma_{-i})$. Now, $\min_{\sigma_{-i}} [\max_{\sigma_i} u_i(\sigma_i, \sigma_{-i})] \leq \max_{\sigma_i} u_i(\sigma_i, \sigma_{-i}^*) = u_i(\sigma_i^*, \sigma_{-i}^*)$, and also $u_i(\sigma_i^*, \sigma_{-i}^*) = \min_{\sigma_{-i}} u_i(\sigma_i^*, \sigma_{-i}) \leq \max_{\sigma_i} [\min_{\sigma_{-i}} u_i(\sigma_i, \sigma_{-i})]$. Taking these two inequalities together we get:

$$\underline{v}_i = \min_{\sigma_{-i}} [\max_{\sigma_i} u_i(\sigma_i, \sigma_{-i})] \leq u_i(\sigma_i^*, \sigma_{-i}^*) \leq \max_{\sigma_i} [\min_{\sigma_{-i}} u_i(\sigma_i, \sigma_{-i})] = \underline{w}_i.$$

　But we know from (a) above that $\underline{v}_i \geq \underline{w}_i$. Therefore, we must have:

$$\underline{v}_i = u_i(\sigma_i^*, \sigma_{-i}^*) = \underline{w}_i.$$

(c) Suppose $(\sigma_i^*, \sigma_{-i}^*)$ and $(\sigma_i', \sigma_{-i}')$ are mixed strategy Nash equilibria. We must therefore have that:

(i) $u_i(\sigma_i^*, \sigma_{-i}^*) \geq u_i(\sigma_i', \sigma_{-i}^*) = -u_{-i}(\sigma_i', \sigma_{-i}^*) \geq -u_{-i}(\sigma_i', \sigma_{-i}') = u_i(\sigma_i', \sigma_{-i}')$

(ii) $u_i(\sigma_i^*, \sigma_{-i}^*) = -u_{-i}(\sigma_i^*, \sigma_{-i}^*) \leq -u_{-i}(\sigma_i^*, \sigma_{-i}') = u_i(\sigma_i^*, \sigma_{-i}') \leq u_i(\sigma_i', \sigma_{-i}')$

　(these inequalities follow from the properties of NE and from the zero-sum property). From part (b) we know that $u_i(\sigma_i', \sigma_{-i}') = u_i(\sigma_i^*, \sigma_{-i}^*) = \underline{v}_i = \underline{w}_i$. This, together with (i) and (ii) above yield:

$$\underline{v}_i = u_i(\sigma_i', \sigma_{-i}') \leq u_i(\sigma_i', \sigma_{-i}^*) \leq u_i(\sigma_i^*, \sigma_{-i}^*) \leq u_i(\sigma_i^*, \sigma_{-i}') \leq u_i(\sigma_i', \sigma_{-i}') = \underline{v}_i$$

　Therefore, $u_i(\sigma_i', \sigma_{-i}^*) = u_i(\sigma_i^*, \sigma_{-i}^*) = u_i(\sigma_i^*, \sigma_{-i}') = u_i(\sigma_i', \sigma_{-i}') = \underline{v}_i$.

　Since $(\sigma_i^*, \sigma_{-i}^*)$ is an equilibrium we have: $u_i(\sigma_i^*, \sigma_{-i}^*) \geq u_i(\sigma_i, \sigma_{-i}^*) \quad \forall \sigma_i$, so $u_i(\sigma_i', \sigma_{-i}^*) = u_i(\sigma_i^*, \sigma_{-i}^*) \geq u_i(\sigma_i, \sigma_{-i}^*) \quad \forall \sigma_i$. Similarly, $u_{-i}(\sigma_i', \sigma_{-i}') \geq u_{-i}(\sigma_i', \sigma_{-i}) \quad \forall \sigma_{-i}$, so $u_{-i}(\sigma_i', \sigma_{-i}^*) = u_{-i}(\sigma_i', \sigma_{-i}') \geq u_{-i}(\sigma_i', \sigma_{-i}) \quad \forall \sigma_{-i}$ (Note, that $u_{-i}(\sigma_i', \sigma_{-i}^*) = u_{-i}(\sigma_i', \sigma_{-i}')$ since $u_i(\sigma_i', \sigma_{-i}^*) = u_i(\sigma_i', \sigma_{-i}')$ and the game is zero-sum). This implies that $(\sigma_i', \sigma_{-i}^*)$ is a mixed strategy Nash equilibrium. Similarly it can be shown that $(\sigma_i^*, \sigma_{-i}')$ is a mixed strategy NE.

**8.D.8**　Let $(\sigma_i, \sigma_{-i})$ be a mixed strategy Nash equilibrium, and suppose in negation that $\sigma_i$ assigns strictly positive probability to the pure strategies $s_i^1$ and $s_i^2$, i.e. $\sigma_i$ is not degenerate. This implies that $s_i^1$ and $s_i^2$ are each a best response to $\sigma_{-i}$ and $u_i(s_i^1, \sigma_{-i}) = u_i(s_i^2, \sigma_{-i})$. By the convexity of $S_i$, $\alpha s_i^1 + (1-\alpha)s_i^2 \in S_i$, and since $u_i$ is strictly quasiconvex we have that $u_i(\alpha s_i^1 + (1-\alpha)s_i^2, \sigma_{-i}) > u_i(s_i^1, \sigma_{-i}) = u_i(s_i^2, \sigma_{-i})$ for all $\alpha \in (0,1)$. This contradicts the fact that $s_i^1$ and $s_i^2$ are each best response to $\sigma_{-i}$. Therefore, any mixed strategy NE of this game must be degenerate.

**8.D.9**　(a) Playing L or R is quite risky, since we do not know what player 1 will be playing. The risk of obtaining a payoff of -49 is very large compared to the payoff of 1 if player 2 played L, and the risk of obtaining a payoff of -100 is very large compared to the payoff of 2 if player 2 played LL or R. Therefore, it seems "reasonable" to play M.

(b) The two pure Nash equilibria of this game are (U,LL) and (D,R). To check for mixed strategy Nash equilibrium, player 1 must mix between U (with probability p) and D (with probability 1-p). Player 2 then has 11 possible mixing combinations: {LL,L}, {LL,M}, {LL,R}, {L,M}, {L,R}, {M,R}, {M,L,R}, {LL,M,R}, {LL,L,R}, {LL,L,M}, and {LL,L,M,R}. We will show that only the first combination, {LL,L}, is part of a mixed strategy NE.

　For player 2 to mix between LL and L (with probabilities $q$ and $1-q$ respectively), we must have that $p \cdot (2) + (1-p) \cdot (-100) = p \cdot (1) + (1-p) \cdot (-49)$ which yields $p = \frac{51}{52}$. The utility of player 2 from each strategy is then: $u_2(LL) = u_2(L) = \frac{1}{26}$, $u_2(M) = 0$, and $u_2(R) < 0$. Then, for player 1 to mix between U and D, we must have: $q \cdot (100) + (1-q) \cdot (-100) = q \cdot (-100) + (1-q) \cdot (100)$ which yields $q = \frac{1}{2}$, and $u_1(U) = u_1(D) = 0$. Therefore, $p = \frac{1}{26}$ and $q = \frac{1}{2}$ is a mixed strategy NE. For the rest of the answer we call this "NE*". We now show that no other mixing combination of player 2 can be part of a mixed strategy NE.

(i) If player 2 mixes with the combination {LL,M}, we must have $p = \frac{50}{51}$, which gives utilities $u_2(LL) = u_2(M) = 0$, and $u_2(L) = \frac{1}{51} > 0$, so this cannot be part of a mixed strategy NE.

(ii) If player 2 mixes with the combination {LL,R}, we must have $p = \frac{1}{2}$, which gives utilities $u_2(LL) = u_2(R) = -49$, and $u_2(M) = 0$, so this cannot be part of a mixed strategy NE.

(iii) If player 2 mixes with one of the combinations {L,M}, {L,R}, {M,R}, {M,L,R}, then player 1 will have D as a strict best response, which in turn has R as player 2's strict best response.

(iv) If player 2 mixes with one of the combinations {LL,M,R}, {LL,L,R}, or {LL,L,M,R}, then the analysis of (ii) above implies that this cannot be part of a mixed strategy NE.

(v) If player 2 mixes with the combination {LL,L,M} then the analysis of (i) above implies that this cannot be part of a mixed strategy NE.

(c) The choice in part a) is not part of any NE described above. It is easy to see that strategy M is rationalizable: If player 1 plays $p = \frac{1}{2}$ then M is the unique best response of player 2.

(d) If preplay communication is possible, the players can agree to play one of the pure strategy NE, which are payoff equivalent and Pareto dominant for both players. Therefore, player 2 will play either LL or R depending on the agreed upon equilibrium.

**8.E.1**　There are four pure strategies contingent on the type of player:

AA: Attack if either weak or strong type,

AN: Attack if strong and Not Attack if weak,

NA: Not Attack if strong and Attack if weak,

NN: Never attack.

The expected payoff of each pair of strategies can be easily computed and are given in Figure 8.E.1.

![Figure 8.E.1](../images/chapter8/fig8E1-payoff-matrix.png)

*Figure 8.E.1*

Any NE of this normal form game is a Bayesian NE of the original game.

**Case 1: M > w > s, and w > M/2 > s**

　From the above payoffs we can see that (AA,AN) and (AN,AA) are both pure strategy Bayesian Nash equilibria.

**Case 2: M > w > s, and M/2 < s**

　From the above payoffs we can see that (AA,NN) and (NN,AA) are both pure strategy Bayesian Nash equilibria.

**Case 3: w > M > s, and M/2 < s**

　From the above payoffs we can see that (AN,AN), (AA,NN) and (NN,AA) are pure strategy Bayesian Nash equilibria.

**Case 4: w > M > s, and M/2 > s**

　From the above payoffs we can see that (AA,AN), (AN,AA) and (AN,AN) are pure strategy Bayesian Nash equilibria.

**8.E.2**　(a) Suppose that all the bidders, use the bidding function $b(v)$, that is if their valuation is $v$ they bid $b(v)$. The expected payoff for a bidder whose valuation is $v_i$ is given by:

$$(v_i - b(v_i)) \cdot \Pr(b(v_i) > b(v_j)) + 0 \cdot \Pr(b(v_i) < b(v_j)).$$

(Note that we ignore a tie since it is a zero probability event given that $b(v_i)$ is a monotonic linear function.)   Since both players use the same monotonic linear bidding function then $\Pr(b(v_i) > b(v_j)) = \Pr(v_i > v_j) = v_i/\bar v$ (since the valuations are uniformly distributed on $[0, \bar v]$). $b(v)$ will in fact be the equilibrium bidding function if it is not better for a player to pretend that his valuation is different. To check this let us solve a bidders problem whose valuation is $v_i$ and who has to decide whether he wants to pretend to have a different valuation $v'$. The bidder maximizes: $(v_i - b(v)) \cdot (v/\bar v)$, and the FOC is:

　$(v_i - b(v))/\bar v - b'(v)\, v/\bar v = 0$. $b(v)$ is an equilibrium bidding function if it is optimal for the bidder not to pretend to have a different valuation, that is, if $v = v_i$ is the optimal solution to the above FOC, i.e., if

　$(v_i - b(v_i))/\bar v - b'(v_i)\, v_i/\bar v = 0$. This is a differential equation that has to be satisfied by the bidding function $b(v)$ in order to be an equilibrium bidding function. The solution to this differential equation is $b(v) = v/2$. Thus a bidder whose valuation is $v$ will bid $v/2$ (a monotonic linear function).

(b) We can proceed as above by assuming that all bidders use the same bidding function $b(v)$. Now, $\Pr(b(v_i) > b(v_j)\ \forall j \neq i) = \Pr(v_i > v_j\ \forall j \neq i) = (v_i)^{I-1}/\bar v$. Proceeding as in a) above, we get the following differential equation:

$$(I-1)(v_i - b(v_i))(v_i)^{I-2}/\bar v - b'(v_i)(v_i)^{I-1}/\bar v = 0.$$

The solution to this differential equation is $b(v) = \frac{I-1}{I}\cdot v$. As $I \to \infty$, $b(v) = \frac{I-1}{I}\cdot v \to v$, i.e., as the number of players goes to infinity each player will bid his valuation.

**8.E.3**　A firm of type $i = H$ or $L$, will maximize its expected profit, taken as given that the other firm will supply $q_H$ or $q_L$ depending whether this firm is of type H or L. A type $i \in (H,L)$ firm 1 will maximize:

$$\max_{q_i^1} (1-\mu)[(a - b(q_i^1 + q_H^2) - c_i)q_i^1] + \mu[(a - b(q_i^1 + q_L^2) - c_i)q_i^1]$$

The FOC yields: $(1-\mu)[a - b(2q_i^1 + q_H^2) - c_i] + \mu[a - b(2q_i^1 + q_L^2) - c_i] = 0$. In a symmetric Bayesian Nash equilibrium: $q_H^1 = q_H^2 = q_H$ and $q_L^1 = q_L^2 = q_L$. Plugging this into the F.O.C we get the following two equations:

$$(1-\mu)[a - 3b\, q_H - c_H] + \mu[a - b(2q_H + q_L) - c_H] = 0,$$

$$(1-\mu)[a - b(q_H + 2q_L) - c_L] + \mu[a - 3b\, q_L - c_L] = 0.$$

Therefore, we obtain that:

$$q_H = \left[a - c_H + \frac{\mu}{2}(c_L - c_H)\right]\cdot\frac{1}{3b},$$

$$q_L = \left[a - c_L + \frac{1-\mu}{2}(c_H - c_L)\right]\cdot\frac{1}{3b}.$$

**8.F.1**　For the proof of Proposition 8.F.1, we refer to:

　Selten, R. (1975) "Reexamination of the Perfectness Concept for Equilibrium Points in Extensive Games," *International Journal of Game Theory*.

Another good source is Section 8.4 in Fudenberg & Tirole, (1991) *Game Theory*, MIT press.

**8.F.2**　For the solution of this question we refer to:

　van Damme, E. (1983). *Refinements of the Nash Equilibrium Concept*. Berlin: Springer-Verlag (pp. 28-31).

**8.F.3**　For the proof of this statement, we refer to:

　Selten, R. (1975) "Reexamination of the Perfectness Concept for Equilibrium Points in Extensive Games," *International Journal of Game Theory*.

Another good source is Section 8.4 in Fudenberg & Tirole, (1991) *Game Theory*, MIT press.
