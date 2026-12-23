---
title: "Chapter 9 Solutions: Dynamic Games"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "209–232"
printed_pages: "9-1—9-23"
transcribed: "2026-12-02"
---

# Chapter 9　Dynamic Games
**9.B.1**　There are 5 subgames, each one beginning at a different node of the game (this includes the whole game itself).

**9.B.2**　(a) Clearly if $\sigma^\circ$ is a Nash equilibrium of $\Gamma_E$, and $\Gamma_E$ is the only proper subgame of $\Gamma_E$, then $\sigma^\circ$ induces a NE in every proper subgame of the game $\Gamma_E$. Thus, by definition $\sigma^\circ$ is a subgame perfect NE of $\Gamma_E$.

(b) Assume in negation that $\sigma^\circ$ is a subgame perfect equilibrium of $\Gamma_E$, but it does not induce a subgame perfect Nash equilibrium in every proper subgame of $\Gamma_E$. Then there exists a proper subgame (say, $\Pi_E$) of $\Gamma_E$ in which the restriction of $\sigma^\circ$ to $\Pi_E$ is not a SPNE. This implies that there exists a proper subgame (say, $\Omega_E$) of $\Pi_E$ in which the restriction of $\sigma^\circ$ to $\Omega_E$ is not a NE. Since $\Omega_E$ is a proper subgame of $\Pi_E$ and $\Pi_E$ is a proper subgame of $\Gamma_E$, then $\Omega_E$ is also a proper subgame of $\Gamma_E$. Therefore, $\sigma^\circ$ does not induce a NE in a proper subgame of $\Gamma_E$ - contradiction.

**9.B.3**　Let player 1's pure strategy be $s_1 \in \{L,R\}$, player 2's be $s_2 \in \{a,b\}$, and player 3's be $s_3 = (x,y,z)$ where $x,y,z \in \{l,r\}$, $x$ is what 3 does after player 1 played L, $y$ is what 3 does after 1 played R and 2 played a, and $z$ is what 3 does after 1 played R and 2 played b. The pure strategy SPNE identified in the example is (R,a,(r,r,l)), which is easily seen to be a NE. Three other NE which are not SPNE but yield the same outcome are (R,a,(l,r,l)), (R,a,(l,r,r)) and (R,a,(r,r,r)). For each of these NE, player 3 is not choosing a rational move for some of his nodes. If player 3 is reached, he will always do the best thing for himself, therefore if 1 plays L, 3 will play r. To support this as a NE we need strategies for 2 and 3 that give player 1 less than -1 in the subgame starting from player 2's node, but recall that these strategies need not be subgame perfect. Therefore, (L,b,(r,r,r)) would be another NE, in which player 3 is again not acting sequentially rational. There can be no NE with player 2 being reached and then choosing b, since after this move 3 will choose l, giving 2 a payoff of -1. Player 2 will then prefer to deviate and play a, resulting in a higher payoff no matter what 3 will do then.

**9.B.4**　Proposition 9.B.1 claims that in any game, in which no player has the same payoffs at any two terminal nodes, there exists a unique SPNE. Now suppose one of the players has the same payoff at one of the terminal nodes. This means that he will be indifferent between two actions that lead to either one of them. However, since the game is zero-sum, the other player will also be indifferent between the payoffs resulting from these two actions. Thus, in a finite zero-sum game of perfect information, there may exists many different (in terms of the strategies played) SPNE (because of potential indifference of the player between different terminal nodes), but all of them will yield the same payoffs for the players, i.e. there are unique SPNE payoffs.

**9.B.5**　Note: for parts (a) and (b), $m_i$ denotes the number of strategies that player i has. For the remainder of the question, $m_i$ denotes the move of player i. This is done to be consistent with the question.

(a) Since the game is simultaneous, each player i has $m_i$ pure strategies. If we allow for mixed strategies then each player has a continuum of strategies: $\Sigma_i = \left( (p_1,\dots,p_{m_i}) \in \mathbb{R}^{m_i}_+ : p_k \ge 0\ \forall\ k,\ \sum_{k=1}^{m_i} p_k = 1 \right)$.

(b) Since player 1 moves first, he cannot make his strategies contingent on any history, thus he still has $m_1$ (pure) strategies. Player 2 can, however, condition her play on player 1's move, thus allowing her to specify one of $m_2$ actions for each of player 1's $m_1$ plays. Therefore, she has $(m_2)^{m_1}$ (pure) strategies. There is, of course, a continuum of mixed strategies.

(c) Assume in negation that for all $(m_1,m_2)$ and $(m_1',m_2')$ where either $m_1 \ne m_1'$ or $m_2 \ne m_2'$ we have that $\phi_i(m_1,m_2) \ne \phi_i(m_1',m_2')$ for both $i=1,2$. Then, due to lack of indifference (the negation condition) player 2 will have a unique best response at each of her nodes. By backward induction, and by lack of indifference, player 1 will have a unique best response to the SPNE strategy of player 2, which contradicts multiple SPNE.

(d) Since player 2 has no indifference, she will have a unique best response after she is reached. Let $(m_1^*,m_2^*)$ be the NE for the game in (a) yielding a payoff of $\pi_1$ to player 1. Clearly, player 1 playing $m_1^*$ and player 2 playing $m_2^*$ at each of her nodes is a NE in the extensive form game. However, this is not necessarily a SPNE since player 2 is not necessarily playing a best response at each of her nodes. Note that in any SPNE player 2 will play $m_2^*$ after player 1 plays $m_1^*$, therefore player 1 can promise himself a payoff of $\pi_1$. Given player 2's unique SPNE strategy in the sequential game, player 1 can therefore do at least as well as the NE $(m_1^*,m_2^*)$ in any SPNE. This conclusion would not necessarily hold for NE of the sequential game - low payoffs for player 1 could be sustained in a NE with incredible threats by player 2.

(e) (1) Consider the normal and extensive form versions of a game depicted in Figure 9.B.5(e.1):

![Figure 9.B.5(e.1)](../images/chapter9/fig9B5e1-normal-and-extensive.png)

*Figure 9.B.5(e.1)*

In this game condition (ii) holds for some strategy pairs. It is easy to see (by backward induction) that any path in the extensive form game can be supported by a SPNE. Therefore, if we consider the NE (U,R) in the normal form version, then the conclusion of part (d) does not hold.

(2) Consider the normal and extensive form versions of the "matching pennies" game depicted in figure 9.B.5(e.2):

![Figure 9.B.5(e.2)](../images/chapter9/fig9B5e2-matching-pennies.png)

*Figure 9.B.5(e.2)*

The unique mixed strategy NE in the normal for game gives each player an expected payoff of 1/2. It is easily seen, however, that the only two SPNE in the extensive form game, (U,(R,L)) and (L,(R,L)), give player 1 a payoff of 0. Again, the conclusion of part (d) does not hold.

**9.B.6**　To find the mixed strategy equilibrium of the post-entry subgame, suppose that firm E plays Small with probability x and Large with probability 1-x; firm I plays Small with probability y and Large with probability 1-y. For firm I to be indifferent between playing Small and Large we need: -6x - 1(1-x) = 1x - 3(1-x), or x = 2/9. For firm E to be indifferent between playing Small and Large we need: -6y - 1(1-y) = 1y - 3(1-y), or y = 2/9. Thus in the mixed strategy equilibrium of the post-entry game firms E and I play Small with probability 2/9. This gives both firms a payoff of -19/9, which will cause firm E to choose not to enter. Therefore, the following strategies constitute a SPNE: firm E plays Out at the first node and randomizes between Small and Large in the second node (with probabilities 2/9 and 7/9 respectively). Firm I plays Small with probability 2/9 and Large with probability 7/9 given that firm E entered.

**9.B.7**　Consider the last period of the game. The offering player will offer (v, 0) and the offered player will accept. In the second to last period, the offering player will offer the other player a share that will make him indifferent between accepting now and rejecting and obtaining v in the next period. With the given cost c for making an offer, the offered player in the second to last period will accept any offer that gives him at least v - c. Thus, the offering player in the second to last period offers (c, v-c). Similarly, we can show that the offering player in the third to last period offers (v, 0).

If T is odd, then the player 1 will be the last player to make an offer. Thus, he will offer (v, 0) in every period in which he makes offers and accept an offer if he obtains at least v-c. Player 2 will offer (c, v-c) in every period in which she makes offers and accept if she obtains a non-negative payoff. The result is that in the first period player 1 will offer (v, 0) and player 2 will accept.

If T is even, then the player 2 will be the last player to make an offer. Thus she will offer (0, v) in every period in which she makes offers and accept an offer if she obtains at least v-c. Player 1 will offer (c, v-c) in every period in which he makes offers and accept if he obtains a non-negative payoff. The result is that in the first period player 1 will offer (c, v-c) and player 2 will accept.

The argument above holds for any finite game, but if $T = \infty$, then there can be many SPNE of this game. For an analysis of this case we refer to: Rubinstein, A. (1982) "Perfect Equilibria in a Bargaining Model," *Econometrica*, 50:97:109.

**9.B.8**　Take all the proper subgames that do not strictly contain another proper subgame. Since the whole game is finite, all proper subgames must be finite. Thus, by Proposition 8.D.2, there exists a mixed strategy NE in each of these subgames. Now construct a new finite game with terminal nodes at the root of each of the previous subgames, and associate the payoff for every player for each such terminal node by the payoff obtained from playing one of the mixed strategy NE in the subgame that followed in the original game. We can again look for all the proper subgames that do not strictly contain another proper subgame. Repeating the above process we can find the mixed strategy Nash equilibria in these subgames. Since the game is finite, repeating the above procedure will end after a finite number of rounds. We have therefore constructed a SPNE of the game. In every subgame players will play the strategies that constitute one of the mixed strategy Nash equilibria in this subgame.

**9.B.9**　The pure strategy NE of the one-shot game are $(a_2,b_2)$ and $(a_3,b_3)$. Thus any SPNE involves playing either of these in the second period. Thus, playing either of these strategies in both periods constitutes a SPNE. Additionally, the players could use them in any combination in the two periods. This results in the following two classes of SPNE (a total of four SPNE):

1) Player 1 plays $a_i$ and player 2 plays $b_i$ in both periods, $i \in \{2,3\}$.

2) Player 1 plays $a_i$ in the first period and $a_j$ in the second period; player 2 plays $b_i$ in the first period and $b_j$ in the second period, $i,j \in \{1,2\}$ and $i \ne j$.

However, there exist more SPNE in this game. The reason is that player 1 (or 2) can punish the other player by playing $a_3$ ($b_3$) in the second period, if the other player did not cooperate in the first period. [Note that this can only happen because there are more than one NE in the second stage]. This gives rise to two more classes of SPNE:

3) Player 1's strategy: Play $a_i$, $i \in \{1,2,3\}$ in period 1; Play $a_2$ in period 2 if player 2 played $b_1$ in period 1, otherwise play $a_3$.

Player 2's strategy: Play $b_1$ in period 1. Play $b_2$ in period 2 if player 1 played $a_i$ in period 1, otherwise play $b_3$.

4) Player 2's strategy: Play $b_i$, $i \in \{1,2,3\}$ in period 1; Play $b_2$ in period 2 if player 1 played $a_1$ in period 1, otherwise play $b_3$.

Player 1's strategy: Play $a_1$ in period 1. Play $a_2$ in period 2 if player 2 played $b_i$ in period 1, otherwise play $a_3$.

Too check that each of the 6 SPNE described by these classes in indeed a SPNE, note that by deviating a player looses 4 in the second period (no discounting), and no player can gain more than 3 in any of the described strategy profiles.

**9.B.10**　The simultaneous move game following the choice of both players to accommodate has the following Nash equilibria: both (U,l) and (D,r) if $x \ge 0$, and only (U,l) if $x < 0$. This implies that if $x < 0$, then the only continuation equilibrium payoffs after both firms accommodate is (3,1), and therefore the whole game will have the same SPNE as discussed in Example 9.B.2, except for the fact that the players will play (U, l) after they both accommodated.

If $x \ge 0$, the SPNE discussed in Example 9.B.3, with the addition that the players will play (U,l) after they both accommodated, will also constitute a SPNE in the modified game.

However, if $x \ge 0$, there will be additional SPNE. Now (D,r) is also a Nash equilibrium in the subgame after both players accommodated. In this case we can "replace" the simultaneous move game after the entry of firm E by the game in figure 9.B.10:

![Figure 9.B.10](../images/chapter9/fig9B10-accommodate-fight.png)

*Figure 9.B.10*

Suppose first that $x \ge 1$. Then player E playing In, both players accommodating, and then playing (D,r) constitutes another SPNE.

Now, suppose $0 \le x < 1$. For the given value of $x$, this subgame no longer has a pure strategy equilibrium. The mixed strategy Nash equilibrium of this subgame is as follows: Firm E plays Accommodate with probability 1/5 and Fight with probability 4/5. Firm I plays Accommodate with probability $1/(2-x)$ and Fight with probability $(1-x)/(2-x)$. Firm E's payoff in the subgame after its entry is therefore $(3x-2)/(2-x)$, which for $0 \le x < 2/3$ is negative. This analysis implies the following additional SPNE:

If $0 \le x < 2/3$, firm E will play Out at the first node, given that when firm E plays In, the firms play the mixed strategy NE described above in the reduced continuation game.

If $2/3 < x < 1$, firm E will play In at the first node, given that when firm E plays In, the firms play the mixed strategy NE described above in the reduced continuation game.

If $x = 2/3$, firm E will randomize between playing In and Out at the first node, given that when firm E plays In, the firms play the mixed strategy NE described above in the reduced continuation game.

**9.B.11**　Direct calculation show that it is not worth for firm A to stay in the market for t > 20, even if it has a monopoly position. Similarly, firm B will not benefit by staying in the market if t > 25. Consider period 20. This is the last period in which A could still be in. If B continues to stay in, it will obtain monopoly profits during periods 21 through 25 of:

$$(51-2\cdot 21) + (51-2\cdot 22) + (51-2\cdot 23) + (51-2\cdot 24) + (51-2\cdot 25) = 25.$$

If firm A were to stay in at period 20, then B will obtain its duopoly profits of 10.5 - 20 = -9.5 in period. The net profit for firm B of staying in at period 19 is therefore 25 - 9.5 = 15.5 > 0. Thus, at period 20 firm B will stay in no matter if firm A is in the market or not. This implies that if firm A stays in at period 20 it will make a loss of $(105 - 10\cdot 20) = -95$, which in turn implies that firm A will stay out from period 19 on.

The above argument can be applied backward and we will get the (unique) SPNE of this game. However, the following reasoning applies: The analysis above shows that with rational play firm 2 will exit after firm 1. Therefore, as far as firm 1 is concerned, it will never make monopoly profits. It follows that we only need calculate the last period in which firm 1 makes positive duopoly profits and this will be the last period in which both firms enter the market. In later periods, firm 2 will be in the market alone (until period 25). The unique SPNE is: For t = 1,2, ...,10  both firms stay in; in t = 11, 12, ..., 25 A is out an B stays in; for $t \ge 26$ both firms are out.

**9.B.12**　The unique SPNE strategies are as follows:

The offering player i offers $\left[ \frac{1-\delta_j}{1-\delta_i\delta_j}\cdot v,\ \frac{\delta_j-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v \right]$. The offered player j accepts if and only if he is given a share of at least $\frac{\delta_j-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v$. To show that these strategies form a SPNE, suppose that the offered player j does not accept the offer. Then he will offer $\frac{1-\delta_i}{1-\delta_i\delta_j}\cdot v$ in the next period and the current offered player i will accept (if j offers less then i won't accept given the strategies). Player j's payoff will be $\delta_j\cdot\frac{1-\delta_i}{1-\delta_i\delta_j}\cdot v = \frac{\delta_j-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v$. Therefore he did not benefit by deviating. Suppose the offering player i deviates and uses a different strategy. He clearly does not benefit by offering more than $\frac{\delta_j-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v$ to player j. Suppose then that he offers less.

Player j will not accept, and offer $\frac{\delta_i-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v$ to player i in the next period. Player i will then accept and obtain a payoff of $\delta_i\cdot\frac{\delta_i-\delta_i\delta_j}{1-\delta_i\delta_j}\cdot v = \delta_i^2\cdot\frac{1-\delta_i}{1-\delta_i\delta_j}\cdot v < \frac{1-\delta_j}{1-\delta_i\delta_j}\cdot v$. Thus he will choose not to deviating from the above strategy.

**9.B.13**　In the exercise with the cost of delay $c$ being equal for both players, there will generally be many SPNE of this game. For an analysis of this case we refer to:

Rubinstein, A. (1982) "Perfect Equilibria in a Bargaining Model," *Econometrica*, 50:97-109 (pp. 107-108).

**9.B.14**　(a) The extensive form of the game is depicted in figure 9.B.14(a) below (the letter "d" is used instead of $\delta$). Simple backward induction leads to the unique SPNE which is shown by arrows in the figure: Firm E enters at $t=0$, and always plays In thereafter. Firm I plays Accommodate for all $t=1,2,3$.

![Figure 9.B.14(a)](../images/chapter9/fig9B14a-extensive-form.png)

*Figure 9.B.14(a)*

(b) The extensive form of the modified game is depicted in figure 9.B.14(b). Using Backward induction, firm I will always play Accommodate in period $t=3$, and therefore if $t=3$ is reached, firm E will play In. This causes firm I to choose Fight in $t=2$ since this causes firm E to exit the market, and due to condition A.2 we have that for firm I:

$$z + \delta y + \delta^2 x = z + \delta(y + \delta x) > z + \delta(1 + \delta)z = z + \delta z + \delta^2 z.$$

This causes firm E to choose Out in $t=2$. Working backward we get that at $t=1$, firm I chooses Accommodate and firm E chooses In. However, the choice of firm E at $t=0$ depends on the value of $k$. If $k > 1$ then firm E will choose not to enter, and if $k < 1$ then E will enter. For $k = 1$ both are part of the (unique) continuation SPNE, so there are two SPNE in this case.

![Figure 9.B.14(b)](../images/chapter9/fig9B14b-modified-game.png)

*Figure 9.B.14(b)*

**9.C.1**　First, if $\sigma$ is a NE then (i) and (ii) must hold. If (i) weren't satisfied, then some player's information set is reached with positive probability in which he is not playing a best response to his opponents' strategies, contradicting the fact that $\sigma$ is a NE. If (ii) were not satisfied then some player's information set is reached with positive probability in which his beliefs are not correct given his, and his opponents' strategies. Therefore, this cannot be an equilibrium.

Second, if (i) and (ii) are satisfied, then $\sigma$ is clearly a NE since at each information set which is reached with positive probability, sequential rationality implies that each player is playing a best response to his opponents' strategies, with correct beliefs at each such information set.

**9.C.2**　Let $\sigma_F$ be the probability that firm I fights after entry, let $\mu_1$ be firm I's belief that $\mathrm{In}_1$ was E's strategy if entry has occurred and let $\sigma_0$, $\sigma_1$, $\sigma_2$ denote the probabilities with which firm E actually chooses Out, $\mathrm{In}_1$, and $\mathrm{In}_2$ respectively.

As in example 9.C.3, we cannot have $\mu_1 < 2/3$ (same analysis). We could, however, have $\mu_1 > 2/3$ : In this case firm I will play "Fight" with probability 1, and having $\gamma < 0$ implies that firm E will choose "Out", which supports any beliefs in the information set of firm I. This concludes that one class of weak perfect Bayesian equilibria is with $\mu_1 \ge 2/3$, firm E playing "Out" and firm I playing "Fight".

The second class of weak PBE is where $\mu_1 = 2/3$, and the analysis is as in example 9.C.3 with $\sigma_F = 1/(\gamma+2)$, and $(\sigma_0,\sigma_1,\sigma_2) = (0,\tfrac{2}{3},\tfrac{1}{3})$. This, however, is an equilibrium only if $\gamma$ is "large enough" in the interval $(-1,0)$. When $\gamma$ is close to $-1$, then $\sigma_F$ is close to 1, and the expected payment for firm E of the strategy $(\sigma_0,\sigma_1,\sigma_2) = (0,\tfrac{2}{3},\tfrac{1}{3})$ is close to $-1$, therefore E would choose "Out" with probability 1. If, on the other hand, $\gamma$ is close to 0, then $\sigma_F$ is close to $\tfrac{1}{2}$, and the expected payment for firm E of the strategy $(\sigma_0,\sigma_1,\sigma_2) = (0,\tfrac{2}{3},\tfrac{1}{3})$ is close to 1, and E would be happy with the mixed strategy described.

The set of $\gamma$'s for which the equilibrium of example 9.C.3 will still be an equilibrium can be calculated.

**9.C.3**　(a) For given values of $\lambda$ and $\delta$, there exists the following weak perfect Bayesian equilibrium (WPBE):

Case 1: $\lambda[(1-\delta)v_H + \delta v_L] + (1-\lambda)\delta v_L \ge v_L$.

The seller will demand a price of $(1-\delta)v_H + \delta v_L$ in the first period and $v_L$ in the second period. A buyer of type L will buy the good if the price is at most $v_L$. A buyer of type H will buy the good in the first period if the price is at most $(1-\delta)v_H + \delta v_L$ and in the second period if the price is at most $v_H$.

To show that these strategies constitute an equilibrium suppose the high type buyer deviates and does not buy in the first period. Then he will buy the good in the second period and obtain a payoff of $\delta(v_H - v_L)$. Buying in the first period gives him a payoff of $v_H - (1-\delta)v_H - \delta v_L = \delta(v_H - v_L)$. Thus he does not benefit by deviating. A player of type L does not benefit by deviating and accepting in the first period since he will obtain a negative payoff. The seller will not benefit by demanding a higher price in the first period since nobody will buy at that price (both types will then buy in the second period). Suppose he offers a lower price. If this price is higher than $v_L$, then only the high type will buy, and the seller will obtain a lower price without increasing his sales volume. Suppose he offers the good for $v_L$, then both types will buy the good and the seller will make a profit of $v_L$. If he uses the above strategy he will make a profit of $\lambda[(1-\delta)v_H + \delta v_L] + (1-\lambda)\delta v_L \ge v_L$, therefore he will not deviate.

Case 2: $\lambda[(1-\delta)v_H + \delta v_L] + (1-\lambda)\delta v_L < v_L$.

The seller will offer the good for $v_L$ in every period, and both types buy the good in period 1.

Clearly, both types of buyers will not benefit by deviating, since they obtain the good for the "lowest possible price" $v_L$, and the analysis of Case 1 shows that the seller will not deviate with the assumption of case 2.

(b) Suppose the buyer offers the good for the price x in the first period and y in the second period (clearly, $x,y \in [\underline{v},\bar v]$). Then there exists a unique type $v^*$ who is indifferent between buying the good in the first period or in the second period, $v^* - x = \delta(v^* - y)$, or $v^* = \frac{x - \delta y}{1 - \delta}$. Given that all types $v \ge v^*$ will buy the good in period 1, in equilibrium we must have that the price y was set to maximize the second period profits:

$$y\cdot \Pr\{v \ge y \mid v < v^*\} = y\cdot\left(1 - \frac{y - \underline{v}}{v^* - \underline{v}}\right) = \frac{y(v^* - y)}{v^*}.$$

The FOC implies that the optimum will be attained at $y = \frac{v^*}{2}$. Plugging this into the expression for $v^*$, we obtain: $v^* = \frac{x}{1 - \delta/2}$. The expressions for y and $v^*$ obtained imply that if the seller charges x in the first period he will charge $\frac{x}{2 - \delta}$ in the second period, all buyers of type $v \ge v^* = \frac{x}{1 - \delta/2}$ will buy in the first period, and all types with $\frac{x}{1 - \delta/2} \ge v \ge \frac{x}{2 - \delta}$ will buy in the second period. The seller's profits will thus be:

$$\Pi = \left[\bar v - \frac{x}{1 - \delta/2}\right]\cdot x + \delta\cdot\frac{x}{2 - \delta}\cdot\left[\frac{x}{1 - \delta/2} - \frac{x}{2 - \delta}\right]$$

$$= \left[\bar v - \frac{x}{1 - \delta/2}\right]\cdot x + \delta\cdot\left[\frac{x}{2 - \delta}\right]^2$$

The optimal selling price for the first period can be obtained by maximizing

Summing up, the weak perfect Bayesian equilibrium of this game is as follows: The seller offers the good for $x = \frac{\bar v(2 - \delta)^2}{8 - 6\delta}$ in the first period and for $y = \frac{\bar v(2 - \delta)}{8 - 6\delta}$ in period 2. All buyers of type $v \in \left[\frac{\bar v(2 - \delta)}{4 - 3\delta},\ \bar v\right]$ will buy in period 1, and all buyers of type $v \in \left[\frac{\bar v(2 - \delta)}{8 - 6\delta},\ \frac{\bar v(2 - \delta)}{4 - 3\delta}\right]$ will buy in period 2.

**9.C.4**　[First Printing Errata: in part (c) it should read "Now allow Ms. P, after..."]

$$u_P(s,\lambda) = \begin{cases} \lambda\pi - c_P & \text{for } s \le \lambda\pi - c_d \\ s & \text{for } s \ge \lambda\pi - c_d \end{cases}$$

$$u_D(s,\lambda) = \begin{cases} -\lambda\pi - c_d & \text{for } s \le \lambda\pi - c_d \\ -s & \text{for } s \ge \lambda\pi - c_d \end{cases}$$

Therefore, Ms. P's expected payoff for an offer s will be given by (recall that beliefs for Ms. P are determined by $f(\lambda)$):

$$E_\lambda u_P(s,\lambda) = \int_0^{(s-c_d)/\pi} (\lambda\pi - c_P) f(\lambda) d\lambda + \int_{(s-c_d)/\pi}^{1} s f(\lambda) d\lambda = \int_0^{(s-c_d)/\pi} (\lambda\pi - c_P) f(\lambda) d\lambda + s\left[1 - F\!\left(\frac{s-c_d}{\pi}\right)\right]$$

Ms. P will choose s to maximize this expression, and the FOC (assuming an interior solution) yields the pure strategy of Ms. P who solves:

$$(i)\quad 1 - F\!\left(\frac{s-c_d}{\pi}\right) = \frac{c_d + c_P}{\pi}\cdot f\!\left(\frac{s-c_d}{\pi}\right).$$

(b) Implicit differentiation of (i) above yields

$$(ii)\quad -\left[\frac{c_d + c_P}{\pi^2}\cdot f'\!\left(\frac{s-c_d}{\pi}\right) + \frac{1}{\pi}\cdot f\!\left(\frac{s-c_d}{\pi}\right)\right]ds + \frac{1}{\pi}\cdot f\!\left(\frac{s-c_d}{\pi}\right)dc_P - \left[\frac{c_d + c_P}{\pi^2}\cdot f'\!\left(\frac{s-c_d}{\pi}\right)\right]dc_d + \left[\frac{s + c_P}{\pi^2}\cdot f\!\left(\frac{s-c_d}{\pi}\right) + \frac{(c_d + c_P)(s-c_d)}{\pi^3}\cdot f'\!\left(\frac{s-c_d}{\pi}\right)\right]d\pi = 0$$

which will determine the change in the optimal value of s given changes in any of the parameters. For example, if $\lambda$ were uniformly distributed on the interval [0,1] then the expression in (ii) reduces to $s = \pi - c_P$ so that we have $\frac{ds}{d\pi} = 1$, $\frac{ds}{dc_P} = -1$, and $\frac{ds}{dc_d} = 0$.

For an analysis of this problem see:

Nalebuff, B. (1987) "Credible Pretrial Negotiation," *Rand Journal of Economics*, 18(2):198-210.

**9.C.5**　For an analysis of this problem see:

Nalebuff, B. (1987) "Credible Pretrial Negotiation," *Rand Journal of Economics*, 18(2):198-210.

**9.C.6**　Example 9.C.3: Since the example restricts attention to $\gamma > 0$, there is a unique Weak Perfect Bayesian Equilibrium (WPBE). Since every Sequential Equilibrium (SE) is a WPBE, this is the only candidate for a SE. Let the sequences of strategies be: For firm I, $(\sigma_F^n, \sigma_A^n) = (\frac{1}{2+\gamma} - \frac{1}{n}, \frac{1}{n})$, and for firm E, $(\sigma_O^n, \sigma_1^n, \sigma_2^n) = (\frac{1}{n}, \frac{2}{3} - \frac{1}{2n}, \frac{1}{3} - \frac{1}{2n})$, where $n = 1,2,\dots$. Clearly, these strategies converge to the WPBE strategies described in the textbook. The sequence of strategies for firm E generates a unique sequence of beliefs that firm E played $\mathrm{In}_1$ as follows:

$$\mu_1^n = \frac{\frac{2}{3} - \frac{1}{2n}}{\frac{2}{3} - \frac{1}{2n} + \frac{1}{3} - \frac{1}{2n}} = \frac{4n - 3}{6n - 6}\ \xrightarrow[n \to \infty]{}\ \frac{2}{3}.$$

Thus, the WPBE described is a SE.

Example 9.C.4: The WPBE described in the textbook cannot be a SE since the only beliefs consistent with any mixed strategy of player 1 is $(\frac{1}{2}, \frac{1}{2})$ in player 2's information set. Thus the unique SE must have player 2 believe that if his information set is reached then each node is as likely as the other. This causes him to play "r" if his information set is reached (since $\frac{1}{2}\cdot 10 + \frac{1}{2}\cdot 2 > 5$), which in turn induces player 1 to play "y". This is the unique SE (which is also a WPBE).

Example 9.C.5: The WPBE described in the text can be supported as a SE. Let a strategy of firm E be $(\sigma_O, \sigma_F, \sigma_A)$, the probabilities of playing (Out), (In,Fight), and (In,Accommodate) respectively. Let a strategy of firm I be $(\sigma_f, \sigma_a)$, the probabilities of playing Fight, and Accommodate respectively (if reached). Consider the following sequences of strategies: For firm E, $(\sigma_O^n, \sigma_F^n, \sigma_A^n) = (1 - \frac{1}{n}, \frac{n-1}{2n}, \frac{1}{2n})$, and for firm I, $(\sigma_f^n, \sigma_a^n) = (1 - \frac{1}{n}, \frac{1}{n})$. These sequences converge to the strategies described, and furthermore generate the belief sequence:

$$\mu_F^n = \frac{\frac{n-1}{2n}}{\frac{n-1}{2n} + \frac{1}{2n}}\ \xrightarrow[n \to \infty]{}\ 1.$$

This supports the described strategies as a SE.

Another SE (and WPBE) is where firm E plays (In,Accommodate) and firm I plays Accommodate. This is supported by the sequences of strategies: For firm E, $(\sigma_O^n, \sigma_F^n, \sigma_A^n) = (\frac{1}{2n}, \frac{1}{2n}, 1 - \frac{1}{n})$, and for firm I, $(\sigma_f^n, \sigma_a^n) = (\frac{1}{n}, 1 - \frac{1}{n})$.

**9.C.7**　(a) The extensive form game is given in figure 9.C.7(a).

![Figure 9.C.7(a)](../images/chapter9/fig9C7a-extensive-form.png)

*Figure 9.C.7(a)*

The set of pure strategies for player 1 is $S_1 = (B,T)$, and for player 2 is $S_2 = (DD,DU,UD,UU)$ where playing $AB$ means playing $A$ at node $v_2$ and $B$ at node $v_3$. By backward induction it is easy to see that the unique SPNE is $(B,DU)$. There are two more classes of NE: (i) Player 1 plays T, and player 2 plays UU with probability $p$ and DU with probability $1-p$, with $p \ge \frac{2}{3}$, and (ii) Player 1 plays B, and player 2 plays DU with probability $p$ and DD with probability $1-p$, with $p \ge \frac{1}{3}$.

(b) In this case the extensive form game, and its equivalent normal form game, are depicted in figure 9.C.7(b).

![Figure 9.C.7(b)](../images/chapter9/fig9C7b-normal-form.png)

*Figure 9.C.7(b)*

Since playing T is a strictly dominant strategy for player 1, we have a unique NE: (T,U).

(c) The modified game is depicted in figure 9.C.7(c).

![Figure 9.C.7(c)](../images/chapter9/fig9C7c-nature.png)

*Figure 9.C.7(c)*

$I_k$ denotes player 2's information set after she observes $k \in (B,T)$, $r$ is the probability she assigns to the event that player 1 played B after she finds herself in information set $I_B$, and similarly $q$ is the probability she assigns to the event that player 1 played B after she finds herself in information set $I_T$.

Let $s \in [0,1]$ denote the probability that player 1 plays B. We can have three possible situations in a WPBE: First, player 1 playing $s = 1$; second, player 1 playing $s = 0$; and third, player 1 playing $s \in (0,1)$. Player 1 playing $s = 1$ cannot be part of a WPBE. Indeed, if this were the case we must have $q = r = 1$, which implies that player 2 will always play D. But given that 2 always plays D, player 1 will prefer to deviate and play T. Second, player 1 playing $s = 0$ is part of a WPBE. Indeed, if this is the case we must have $q = r = 0$, which implies that player 2 will always play U, and given that 2 always plays U, player 1 will prefer to to play T. Thus, player 1 playing T and player 2 playing U in each of her information sets is a WPBE.

To consider the possibility of a WPBE with $s \in (0,1)$, we first note that this will induce a unique pair of probability beliefs $q$ and $r$ derived by Bayes rule. In particular, in such an equilibrium we must have:

$$r = \frac{s\cdot p}{(1-s)(1-p) + s\cdot p},\ \ \text{and}\ \ q = \frac{s(1-p)}{s(1-p) + p(1-s)}.$$

Simple algebra shows that $s \ge (<)\ p$ if and only if $q \ge (<)\ \frac{1}{2}$, and that $s \ge (<)\ (1-p)$ if and only if $r \ge (<)\ \frac{1}{2}$. This observation allows us to concentrate on 4 cases as follows:

(i) $s > p$ and $s > (1-p)$: In this case we must have $q > \frac{1}{2}$ and $r > \frac{1}{2}$. This implies that player 2 will always play D, which in turn implies that player 1's best response is $s = 0$. Therefore there cannot be a WPBE in this case.

(ii) $s < p$ and $s < (1-p)$: In this case we must have $q < \frac{1}{2}$ and $r < \frac{1}{2}$. This implies that player 2 will always play U, which in turn implies that player 1's best response is $s = 0$. This coincides with the pure strategy WPBE described earlier.

(iii) $(1-p) < s < p$ (which implies $p > \frac{1}{2}$) In this case we must have $q < \frac{1}{2}$ and $r > \frac{1}{2}$. This implies that player 2 will play U in information set $I_T$ and will play D in information set $I_B$. Player 1's best response will now depend on $p$.

Playing B will give 1 an expected payoff of $4p + 1(1-p)$, and playing T will give him $2p + 5(1-p)$. If $p \ne \frac{2}{3}$ then player 1 will have a unique best response which rules out such WPBE. However, if $p = \frac{2}{3}$ then we have a mixed strategy WPBE as follows: player 1 plays B with probability $s \in (\frac{1}{3}, \frac{2}{3})$, and player 2 will play U in information set $I_T$ and will play D in information set $I_B$.

(iv) $p < s < (1-p)$: (which implies $p < \frac{1}{2}$) This case is symmetric to case (iii) above. If $p \ne \frac{1}{3}$ then player 1 will have a unique best response which rules out such WPBE. However, if $p = \frac{1}{3}$ the we have a mixed strategy WPBE as follows: player 1 plays B with probability $s \in (\frac{1}{3}, \frac{2}{3})$, and player 2 will play D in information set $I_T$ and will play U in information set $I_B$.

To conclude, there exists a unique pure strategy WPBE as described earlier, and if $p$ is randomly drawn from the interval (0,1) then the pure strategy WPBE is the unique WPBE with probability 1. However, if $p = \frac{1}{3}$ or $p = \frac{2}{3}$ then in addition there exists a mixed strategy WPBE as described in cases (iii) and (iv) above.

**9.D.1**　In a similar manner to the proof of proposition 9.B.1, let $N$ be the maximal number of moves from a terminal node to the root of the tree. The statement is clearly true for $N = 1$ because only one player will have to play at this node, and since no two terminal nodes give him the same payoffs, he will have a unique optimal strategy that is not weakly dominated. Now suppose that the result is true for $N = n-1$, and consider the case where $N = n$. Let the set of final decision nodes (those that are before the terminal nodes) be $V^0$. Since for every player no two terminal nodes yield the same payoffs, then at each node $v_k \in V^0$ there is a unique optimal strategy for the player at that node. Let $\sigma_k$ be this unique strategy. We can therefore associate with each node $v_k \in V^0$ a payoff to all players given $\sigma_k$. These payoffs induce a game with $N = n-1$, and by our hypothesis this game has a unique prediction obtained through iterated removal of weakly dominated strategies. Playing the optimal strategy in the $n$'th node given the unique prediction of the $N = n-1$ game will give us the unique prediction obtained through iterated removal of weakly dominated strategies.
