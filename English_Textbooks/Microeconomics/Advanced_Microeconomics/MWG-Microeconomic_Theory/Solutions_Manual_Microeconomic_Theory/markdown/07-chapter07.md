---
title: "Chapter 7 Solutions: Basic Elements of Noncooperative Games"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "181–185"
printed_pages: "7-1—7-5"
transcribed: "2026-12-02"
---

# Chapter 7　Basic Elements of Noncooperative Games

**7.C.1**

![Figure 7.C.1](../images/chapter7/fig7C1-game-tree.png)

*Figure 7.C.1*

**7.D.1**　Player $i$ has $M_1 \times M_2 \times M_3 \times \cdots \times M_N$ strategies in this game. □

**7.D.2**

![Figure 7.D.2](../images/chapter7/fig7D2-payoff-matrix.png)

*Figure 7.D.2*

**7.E.1**　(a) In order to specify a strategy for player 1, we need to determine his moves in all of the three information sets in which he moves. Thus a typical strategy for player 1 can be written as a triple. The set of strategies for player 1 are:

$$S_1 = \{(L, x, x), (L, x, y), (L, y, x), (L, y, y), (M, x, x), (M, x, y), (M, y, x), (M, y, y), (R, x, x), (R, x, y), (R, y, x), (R, y, y)\}$$

　If player 1 uses strategy $(L, x, y)$, he plays $L$ at the root of the game, $x$ in his information set following his move $M$ (we refer to this information set as “Information Set 2”) and $y$ in his information set following his move $R$. We refer to this information set as “Information set 3”.

　Similarly player 2’s strategy specify her move at her information set (we refer to tho this information set as “Information Set 1”). Thus, $S_2 = \{(l), (r)\}$.

(b) A behavior strategy for player 1 consists of a randomization of his possible moves at each information set in which he has to move. Suppose that at the root, player 1 plays $L$, $M$, and $R$ with probabilities of $p_1$, $p_2$ and $p_3$ respectively ($p_1 + p_2 + p_3 = 1$); at information set 2, player 1 plays $x$, $y$ with probabilities of $q_1$ and $q_2$ respectively ($q_1 + q_2 = 1$); at information set 3, player 1 plays $x$, $y$ with probabilities of $s_1$ and $s_2$ respectively.

　Assume that player 2 plays $l$ and $r$ with probabilities $\sigma(l)$ and $\sigma(r)$ respectively ($\sigma(l) + \sigma(r) = 1$). Thus, if player 1 is using the above behavioral strategy and player 2 is using this mixed strategy, the probability that we reach each terminal node will be:

$$\Pr(T_0) = p_1;\; \Pr(T_1) = p_2 \sigma(l) q_1;\; \Pr(T_2) = p_2 \sigma(l) q_2;\; \Pr(T_3) = p_2 \sigma(r) q_1;$$

$$\Pr(T_4) = p_2 \sigma(r) q_2;\; \Pr(T_6) = p_3 \sigma(l) r_2;\; \Pr(T_7) = p_3 \sigma(r) r_1;\; \Pr(T_8) = p_3 \sigma(r) r_2.$$

　Now the following mixed strategy for player 1 is realization equivalent to the above behavior strategy:

$(L, x, x)$ with probability $p_1$, $(M, x, x)$ with probability $p_2 q_1$,

$(M, y, x)$ with probability $p_2 q_2$, $(R, x, x)$ with probability $p_3 r_1$,

$(R, x, y)$ with probability $p_3 r_2$. [Note: $p_1 + p_2 q_1 + p_2 q_2 + p_3 r_1 + p_3 r_2 = p_1 + p_2(q_1 + q_2) + p_3(r_1 + r_2) = p_1 + p_2\,1 + p_3\,1 = 1$]

　If player 1 is using the above mixed strategy and player 2 is using the mixed strategy $\sigma$, the probability that we reach each terminal node will be the same as shown before for the behavior strategy. Therefore, the above mixed strategy is realization equivalent to the behavior strategy.

(c) Suppose that player 1 uses the following mixed strategy:

$(L, x, x)$ with probability $p_1$; $(L, x, y)$ with probability $p_2$,

$(L, y, x)$ with probability $p_3$; $(L, y, y)$ with probability $p_4$,

$(M, x, x)$ with probability $p_5$; $(M, x, y)$ with probability $p_6$,

$(M, y, x)$ with probability $p_7$; $(M, y, y)$ with probability $p_8$,

$(R, x, x)$ with probability $p_9$; $(R, x, y)$ with probability $p_{10}$,

$(R, y, x)$ with probability $p_{11}$; $(R, y, y)$ with probability $p_{12}$.

{$p_i \geq 0$ for all $i$ and $\sum p_i = 1$}

　If Player 2 uses the mixed strategy $\sigma$, the probability that we reach each terminal node will be:

$$\Pr(T_0) = p_1 + p_2 + p_3 + p_4,\; \Pr(T_1) = (p_5 + p_6)\sigma(l),$$

$$\Pr(T_2) = (p_7 + p_8)\sigma(l),\; \Pr(T_3) = (p_5 + p_6)\sigma(r),\; \Pr(T_4) = (p_7 + p_8)\sigma(r),$$

$$\Pr(T_5) = (p_9 + p_{10})\sigma(l),\; \Pr(T_6) = (p_{11} + p_{12})\sigma(l),\; \Pr(T_7) = (p_9 + p_{10})\sigma(r),$$

$$\Pr(T_8) = (p_{11} + p_{12})\sigma(r).$$

　The following behavioral strategy for player 1 is realization equivalent:

　At the root of the game, player 1 plays $L$, $M$, $R$ with probabilities of $(p_1 + p_2 + p_3 + p_4)$, $(p_5 + p_6 + p_7 + p_8)$ and $(p_9 + p_{10} + p_{11} + p_{12})$ respectively; at information set 2, player 1 plays $x$, $y$ with probabilities of $(p_5 + p_6)/(p_5 + p_6 + p_7 + p_8)$ and $(p_7 + p_8)/(p_5 + p_6 + p_7 + p_8)$ respectively; at information set 3, player 1 plays $x$, $y$ with probabilities of $(p_9 + p_{10})/(p_9 + p_{10} + p_{11} + p_{12})$ and $(p_{11} + p_{12})/(p_9 + p_{10} + p_{11} + p_{12})$ respectively.

(d) Note that if player 1 reaches his (only) information set after player 2 moves, he will not remember whether he chose $M$ or $R$. Thus, the game is not of perfect recall.

　The result of part (b) still holds: there exists a mixed strategy for player 1 which is realization equivalent to any behavior strategy. Suppose player 1 uses the following behavior strategy:

　At information set 1, player 1 plays $L$, $M$, $R$ with probabilities of $p_1$, $p_2$ and $p_3$ respectively; at information set 2, player 1 plays $x$, $y$ with probabilities of $q_1$ and $q_2$ respectively. If player 2 is using the mixed strategy $\sigma$, then the probability that we reach each terminal node will be:

$$\Pr(T_0) = p_1,\; \Pr(T_1) = p_2 \sigma(l) q_1,\; \Pr(T_2) = p_2 \sigma(l) q_2,\; \Pr(T_3) = p_2 \sigma(r) q_1,$$

$$\Pr(T_4) = p_2 \sigma(r) q_2,\; \Pr(T_5) = p_3 \sigma(l) q_1,\; \Pr(T_6) = p_3 \sigma(l) q_2,\; \Pr(T_7) = p_3 \sigma(r) q_1,\; \Pr(T_8) = p_3 \sigma(r) q_2.$$

　The following mixed strategy for player 1 is realization equivalent:

$(L, x)$ with probability $p_1$, $(M, x)$ with probability $p_2 q_1$,

$(M, y)$ with probability $p_2 q_2$, $(R, x)$ with probability $p_3 q_1$,

$(M, y)$ with probability $p_3 q_2$.

　However, there does not always exist a behavior strategy that is realization equivalent to a mixed strategy. Consider the following example. Player 1 uses the mixed strategy playing $(M, x)$ and $(R, y)$ both with probability 1/2. Player 2 uses the pure strategy $(l)$. Suppose there exist a behavior strategy for player 1 which is realization equivalent to the mixed strategy: at the root of the game, player 1 plays $L$, $M$, $R$ with probabilities of $p_1$, $p_2$ and $p_3$ respectively; at his information set after player 2 moves, player 1 plays $x$, $y$ with probabilities of $q_1$ and $q_2$ respectively. The mixed strategy generates the following distribution over the terminal nodes:

$$\Pr(T_1) = \Pr(T_6) = 1/2$$

$$\Pr(T_0) = \Pr(T_2) = \Pr(T_3) = \Pr(T_4) = \Pr(T_5) = \Pr(T_7) = \Pr(T_8) = 0$$

　The behavior strategy generates:

$$\Pr(T_3) = \Pr(T_4) = \Pr(T_7) = \Pr(T_8) = 0$$

$$\Pr(T_0) = p_1,\; \Pr(T_1) = p_2 q_1,\; \Pr(T_2) = p_2 q_2,\; \Pr(T_5) = p_3 q_1,\; \Pr(T_6) = p_3 q_2.$$

　in order for these distributions to be equivalent, we need: $\Pr(T_1) = p_2 q_1 = 1/2 \Rightarrow p_2$ and $q_1 \neq 0$, $\Pr(T_2) = p_2 q_2 = 0 \Rightarrow q_2 = 0$ since $p_2 \neq 0$, $\Pr(T_6) = p_3 q_2 = 1/2$ which cannot hold since $q_2 = 0$, a contradiction. There exists no behavior strategy that is realization equivalent to the above mixed strategy.

　In a game that is not of perfect recall the following holds:

- for any behavior strategy there exists a mixed strategy that is realization equivalent,

- **not** for all mixed strategies does there exist a realization equivalent behavior strategy. [Note: for a general proof of these results refer to Fudenberg/Tirole (1991) *Game Theory*. MIT press, p. 87]
