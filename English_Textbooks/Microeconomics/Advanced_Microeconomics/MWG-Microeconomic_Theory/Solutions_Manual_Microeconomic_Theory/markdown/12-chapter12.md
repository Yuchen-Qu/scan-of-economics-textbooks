---
title: "Chapter 12 Solutions: Market Power"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "291–342"
printed_pages: "12-1—12-52"
transcribed: "2026-12-02"
---

# Chapter 12　Market Power

**12.B.1.**　(a) The monopolists maximizes $x(p)p - c(x(p))$, which leads to the following first order condition: $x'(p^m)\cdot p^m + x(p^m) = c'(x(p^m))\cdot x'(p^m)$.

Rearranging this we get $\frac{p^m - c'(x(p^m))}{p^m} = \frac{1}{\varepsilon(p^m)}$, where the elasticity of demand is $\varepsilon(p^m) = -x'(p^m)\cdot\frac{p^m}{x(p^m)}$.

(b) If $c'(x(p^m)) > 0$ always, then $\frac{p^m - c'(x(p^m))}{p^m} < \frac{p^m - 0}{p^m} = 1$. Therefore $1/\varepsilon(p^m) < 1$, or $\varepsilon(p^m) > 1$.

**12.B.2.**　(a) The monopolist's problem is to maximize $\alpha p^{-\varepsilon}(p - c)$, which yields the FOC $\alpha(1 - \varepsilon)p^{-\varepsilon} + c\alpha\varepsilon p^{-\varepsilon-1} = 0$, which gives us $p^m = \frac{-c\varepsilon}{1 - \varepsilon} < 0$, so the problem is not well defined.

(b) Using the monopolists FOC, $p^m = \frac{-c\varepsilon}{1 - \varepsilon}$, we get $q^m = \alpha\left(\frac{-c\varepsilon}{1 - \varepsilon}\right)^{-\varepsilon}$.

Consumer surplus given price $p$: $S(p) = \int_p^\infty x(t)dt = \frac{\alpha p^{1-\varepsilon}}{(\varepsilon - 1)}$. The deadweight welfare loss can be calculated by subtracting from the consumer surplus under competitive pricing, the consumer surplus plus profits under monopoly pricing:

$$DL = \frac{\alpha c^{1-\varepsilon}}{(\varepsilon - 1)} - \frac{\alpha}{(\varepsilon - 1)}\left(\frac{-c\varepsilon}{1 - \varepsilon}\right)^{1-\varepsilon} - \left(\frac{-c\varepsilon}{1 - \varepsilon} - c\right)\alpha\left(\frac{-c\varepsilon}{1 - \varepsilon}\right)^{-\varepsilon} = \frac{\alpha}{1 - \varepsilon}\left[\frac{1}{\varepsilon - 1} - \left(\frac{-\varepsilon}{1 - \varepsilon}\right)^{-\varepsilon}\right]c^{1-\varepsilon}$$

(c) After some messy algebra one can show that the deadweight welfare loss is decreasing in $\varepsilon$ (i.e. $\partial DL(\varepsilon)/\partial\varepsilon < 0$). As $\varepsilon$ increases the demand becomes more elastic without changing the size of the market, which forces the monopolist to price closer and closer to the competitive price. In the limit as $\varepsilon \to \infty$, the deadweight welfare loss goes to zero and the monopolist charges the competitive price.

**12.B.3.**　Assume the partial derivatives satisfy $x_1 < 0$, $x_{11} < 0$, $c_1 > 0$, and $c_{11} > 0$ (these are standard assumptions). The monopolist's problem is $\max\ x(p,\theta)p - c(x(p,\theta),\phi)$. which yields the FOC,

$$x_1(p,\theta)\cdot p + x(p,\theta) - c_1(x(p,\theta),\phi)\cdot x_1(p,\theta) = 0.$$

Differentiating with respect to $\theta$ gives us:

$$\frac{\partial p}{\partial\theta} = \frac{-(p - c_1)x_{12} + x_2(x_1c_{11} - 1)}{2x_1 + (p - c_1)x_{11} - x_1^2c_{11}},$$

and under our assumptions above we will have $\partial p/\partial\theta > 0$ if $x_2 > 0$ and $x_{12} > 0$.

Differentiating the FOC with respect to $\phi$ gives us:

$$\frac{\partial p}{\partial\theta} = \frac{x_1c_{12}}{2x_1 + (p - c_1)x_{11} - x_1^2c_{11}},$$

and under our assumptions above we will have $\partial p/\partial\phi > 0$ if $c_{12} > 0$.

**12.B.4.**　Suppose $c_1 > c_2$, and $p_1$, $p_2$ are the monopoly prices given marginal costs $c_1$, $c_2$ respectively. By revealed preference of the monopolist we have $(p_1 - c_1)x(p_1) \ge (p_2 - c_1)x(p_2)$ and $(p_2 - c_2)x(p_2) \ge (p_1 - c_2)x(p_1)$. Adding these two inequalities and rearranging yields $(c_1 - c_2)(x(p_2) - x(p_1)) \ge 0$, and since $c_1 > c_2$ it must be that $x(p_2) \ge x(p_1)$. Therefore we must have that $p_2 \le p_1$, or the monopoly price is increasing in $c$.

　Suppose in general, that $p_1$, $p_2$ and $q_1$, $q_2$ are the monopoly prices and quantities given cost of $c(q_1,\phi_1)$, $c(q_2,\phi_2)$ respectively [that is, $q_i = x(p_i)$]. By revealed preference we must have that, $p_1q_1 - c(q_1,\phi_1) \ge p_2q_2 - c(q_2,\phi_1)$ and $p_2q_2 - c(q_2,\phi_2) \ge p_1q_1 - c(q_1,\phi_2)$. Adding these two inequalities and rearranging yields, $[c(q_1,\phi_2) - c(q_2,\phi_2)] - [c(q_1,\phi_1) - c(q_2,\phi_1)] \ge 0$, or

$$\int_{\phi_1}^{\phi_2}\int_{q_2}^{q_1}\frac{\partial^2c(q,\phi)}{\partial q\partial\phi}\ dq d\phi \ge 0.$$

So, if $\frac{\partial^2c(q,\phi)}{\partial q\partial\phi} \ge 0$, then $\phi_1 < \phi_2$ implies $q_2 < q_1$ and therefore $p_2 > p_1$. Thus, the monopoly price is increasing in $\phi$. This is the condition we needed in exercise 12.B.3 to get $\partial p/\partial\phi > 0$.

**12.B.5.**　(a) Since each consumer desires at most one unit, the monopolist will not gain by introducing a quantity discount. Since the monopolist is unable to discern any particular consumer's preferences he cannot price discriminate. Thus it is optimal for the monopolist to simply charge a price per unit.

(b) Since the monopolist is unable to discern any particular consumer's preferences he cannot price discriminate. However, suppose the monopolists charges different prices for different quantities bought. Denote the price for $q$ units by $p(q)$. Since resale is costless and the resale market is competitive, the unit price of the good in the resale market must equals $\min_q(p(q)/q)$. This implies that consumers will only buy a quantity equal to $q^* = \mathrm{Argmin}_q(p(q)/q)$ and then they resell each unit for $p(q^*)/q^*$. Thus, the monopolist is just as well off by charging a price per unit of $p(q^*)$.

**12.B.6.**　Let $t$ be the tax/subsidy per unit of output: The monopolist maximizes $p(q) - c(q) - tq$, and the FOC is $p'(q)q + p(q) - c'(q) - t = 0$. Since we want an efficient outcome, the monopolist must choose $q$ so that $p(q) = c'(q)$, which implies that we need $t = p'(q)q < 0$, which in turn implies that the government subsidizes the monopoly.

**12.B.7.**　(a) In a competitive equilibrium we must have $p^m = p^w = c$, and therefore $x_m = a - \theta_m c$, and $x_w = a - \theta_w c$.

(b) If the monopolist will serve both markets it solves,

$$\max\ (a - \theta_m p)(p - c) + (a - \theta_w p)(p - c).$$

The FOC yields $p^* = \frac{a}{\theta_m + \theta_w} + \frac{c}{2}$. However, since the women are willing to pay higher prices than men for the same quantities ($\theta_m > \theta_w$) then it may be better to charge a price above $\frac{a}{\theta_m}$. This cannot be captured in the program above since it causes negative quantities in the men's demand, so we have to compare the solution $p^*$ above to the solution of $\max\ (a - \theta_w p)(p - c)$ which yields $\hat p = \frac{a}{2\theta_w} + \frac{c}{2}$. Figure 12.B.7 shows the two cases.

![Figure 12.B.7](../images/chapter12/fig12B7-kinked-demand-mr-jump.png)

*Figure 12.B.7*

Due to the kink in the demand curve, the marginal revenue curve MR has a jump at that point (the dashed line). When equating the marginal cost, c, to MR, we could have one or two solutions. When we have one solution, it means that c cuts MR only to the left of the discontinuity, or only to the right. If c cuts MR only to the left, then the optimal price is above $a/\theta_m$ and we only serve the women. If c cuts MR only to the right, then the optimal price is below $a/\theta_m$ and we serve both markets. When we have two solutions, then c cuts MR both to the left and to the right of the discontinuity, and this is shown in the figure by points x and y. When the monopolist moves from point x to y (i.e., from $\hat p$ to $p^*$) it loses profits equal to the triangle A, and gains profits equal to the triangle B. The costs and benefits of such a move will determine if $\hat p$ is optimal (only the women are served) or if $p^*$ is (both markets are served).

(c) Given quantity $X$, we maximize consumer surplus by solving,

$$\max\ \int_0^{q_m}p_m(x)dx + \int_0^{q_w}p_w(x)dx$$

$$s.t.\ q_m + q_w = X$$

and letting $\lambda$ denote the Lagrange multiplier we get the FOCs $p_m(q_m) = \lambda$ and $p_w(q_w) = \lambda$, which yield $p_m(q_m) = p_w(q_m)$, or, $\frac{(a - q_m)}{\theta_m} = \frac{(a - q_w)}{\theta_w}$. Together with the constraint we solve for $q_m$ and $q_w$.

(d) The discriminatory monopolist solves

$$\max_{p_m,p_w}\ (a - \theta_m p_m)(p_m - c) + (a - \theta_w p_w)(p_w - c),$$

which FOC's yield $p_m = \frac{a + c\theta_m}{2\theta_m}$, and $p_w = \frac{a + c\theta_w}{2\theta_w}$. These prices yield quantities of $q_m = (a - c\theta_m)/2$, and $q_w = (a - c\theta_w)/2$. Note that aggregate output under price discrimination is equal to the aggregate output without price discrimination if both markets were served ($Q = a - \frac{(\theta_m + \theta_w)c}{2}$). From part (c), we know that the welfare maximizing distribution for a given output is to set $p_m(q^m) = p_w(q^w)$, which is the case without price discrimination when both markets are served. Notice that under price discrimination $p_m(q^m) \ne p_w(q^w)$ if $\theta_m \ne \theta_w$, which implies that welfare is lower under price discrimination. If, however, without price discrimination only the women were served, then by allowing the monopolist to discriminate it will open the men's market (assuming that $c < \frac{a}{\theta_m}$) without changing the price in the women's market. This means that there is added surplus from the men's market and welfare under price discrimination is higher than welfare when price discrimination is forbidden.

**12.B.8.**　(a) The monopolists intertemporal problem is

$$\max_{q_1,q_2}\ (a - bq_1 - c)q_1 + (a - bq_2 - (c - mq_1))q_2,$$

and the FOCs yield $q_1^m = q_2^m = \frac{a - c}{2b - m} > 0$ (by the exercise's assumptions).

(b) A benevolent social planner maximizes total surplus (assuming no discounting of the future, we just add up both periods' consumer surplus, to both periods' firm's profits, and subtract both periods' costs),

$$\max_{q_1,q_2}\ SW = \int_0^{q_1}p(x)dx + \int_0^{q_2}p(x)dx - cq_1 - (c - mq_1)q_2 = a(q_1 + q_2) - \frac{1}{2}b(q_1^2 + q_2^2) - cq_1 - (c - mq_1)q_2$$

and the FOCs are,

　(i)　$(a - bq_1) + mq_2 = c$,

　(ii)　$(a - bq_2) = c - mq_1$,

which yield $q_1^* = q_2^* = \frac{a - c}{b - m} > 0$. Comparing this with the monopoly quantities we see that $q_i^m < q_i^*$. The way we wrote down the FOCs show that in fact there is a sense of "price equals marginal cost". Recall that price is marginal surplus, and the left hand side of both FOCs is exactly the effective marginal surplus from each period's good: In the first period, aside from marginal consumer surplus, given $q_2$, any additional unit of $q_1$ reduces marginal cost next period by $mq_2$. The right hand side is the effective marginal cost in each period.

(c) As we have seen, the social planner would want to produce more in every period. By increasing the output in the first period above $q_i^m$, welfare in the first period will be higher, and this will lead to a lower second period marginal cost. This lower second period marginal cost will induce the monopolist to produce more in the second period and will therefore further increase welfare.

**12.B.9.**　(a) The monopolist will solve

$$\max_{q,I}\ p(q)\cdot q - c(I)\cdot q - I,$$

which yields the FOCs are

　(i)　$p'(q^m)\cdot q^m + p(q^m) = c(I^m)$,

　(ii)　$-c'(I^m)q^m = 1$.

(b) The social planner will maximize total surplus,

$$\max_{q,I}\ \int_0^q p(x)dx - c(I)q - I,$$

and the FOCs are,

　(iii)　$p(q^*) = c(I^*)$,

　(iv)　$-c'(I^*)q^* = 1$.

The monopolist produces less output than is socially optimal, $q^m < q^*$, and price is above marginal cost. Given this, equations (ii) and (iv) imply that $-c'(I^*) < -c'(I^m)$, which in turn implies that $I^* > I^m$. Note, however, that given the output level of the monopolist, he chooses the optimal level of investment.

(c) Given a level $\hat I$ set by the government, the monopolist will set q to maximize its profits, i.e., it will set q to equate MR = MC. Therefore, the governments problem is to maximize social surplus subject to the monopolist's behavior. That is,

$$\max_{q,I}\ \int_0^q p(x)dx - c(I)q - I$$

$$s.t.\ p'(q)\cdot q + p(q) = c(I)$$

The Lagrangian is $L = \int_0^q p(x)dx - c(I)q - I - \lambda[p'(q)q + p(q) - c(I)]$, which yields the FOCs,

　(v)　$p(q) - c(I) - \lambda[p''(q)q + 2p'(q)] = 0$,

　(vi)　$-c'(\hat I)(\hat q - \lambda) = 1$.

Note that (vi) implies that the chosen investment level $\hat I$ is not optimal given the quantity $\hat q$, and since $\lambda > 0$ we will have $\hat I$ greater than optimal given $\hat q$. The intuition is that in this second-best environment, the social planner chooses an investment level larger than optimal for the given level of output in order to induce the monopolist to produce more.

**12.B.10.**　Let $p(x,q)$ be the inverse demand function for a given quality level q. Since $x(p,q)$ is decreasing in p and increasing in q, then $p(x,q)$ is decreasing in x and increasing in q, and the monopolist solves,

$$\max_{x,q}\ p(x,q)x - c(x,q),$$

and the FOCs are,

　(i)　$p(x^m,q^m) + p_1(x^m,q^m)x^m = c_1(x^m,q^m)$,

　(ii)　$p_2(x^m,q^m)x^m = c_2(x^m,q^m)$.

Given a quantity set by the monopolist, $x^m$, if the social planner could set the quality q it would maximizes social surplus,

$$\max_q\ \int_0^{x^m} p(s,q)ds - c(x^m,q),$$

and the FOC is,

$$\int_0^{x^m} p(s,q^*)ds = c_2(x^m,q^*),$$

so that generally we will have $q^* \ne q^m$, i.e., the monopolist will generally not choose quality optimally given his quantity. The intuition is that given the quantity picked by the monopolist, the social planner cares about the marginal change in quality over the whole market (i.e., the average marginal change $[\int_0^x p_2(x,s)dx]/x$) while the monopolist only cares about the marginal value of quality to the marginal consumer (i.e. $p_2(q,s)$). Note that for linear demand in quality, the two will coincide.

**12.C.1.**　Following the arguments in the textbook, we cannot have a Nash Equilibrium (NE) with $p_i > c$ for all i. Note also that $p_1 = p_2 = ... = p_J = c$ is a NE - none of the firms can gain by raising its price and it will lose money if it lowers its price. Extending the argument given in the textbook one can show that if at least two firms charge $p = c$ and all the other firms charge at least c we have a NE. Therefore there will be multiple Nash equilibrium, all yielding the competitive price.

**12.C.2.**　Assume in negation that there is a mixed strategy Nash equilibrium (NE). It must be characterized by firm 1 mixing between prices $p_1^1$ and $p_1^2$ with probabilities $q_1^1$ and $q_1^2 = 1 - q_1^1$ respectively, and firm 2 mixing between prices $p_2^1$ and $p_2^2$ with probabilities $q_2^1$ and $q_2^2 = 1 - q_2^1$ respectively. In any NE both firms cannot lose money so we cannot have that for some i both $p_i^1 < c$ and $p_i^2 < c$. If for some i both $p_i^1 > c$ and $p_i^2 > c$, then j≠i can gain by setting $p_j^1 = p_j^2 = \mathrm{Min}(p_i^1,p_i^2) - \varepsilon$. Therefore, we cannot have that for some i both $p_i^1 > c$ and $p_i^2 > c$. The only remaining case is that for both players we have (w.l.o.g.) $p_i^1 > c$ and $p_i^2 < c$. But then firm j can gain by setting $p_j^1 = p_j^2 = p_i^1 - \varepsilon$. This argument contradicts the existence of a mixed strategy Nash NE, therefore only a pure strategy NE can exist, and Proposition 12.C.1 proves that $p_1 = p_2 = c$ is the unique pure strategy NE.

**12.C.3.**　(a)　Let $n \in \mathbb{N}$ satisfy $(n-1)\Delta \le c < n\Delta$. We have to show that both firms charging $n\Delta$ is a pure strategy Nash equilibrium (NE) of this game. Note first that both firms get a strictly positive profit by using this strategy. Neither firm wants to raise its price - if one of them did so, its sales would be zero and it would make zero profit. Neither firm wants to lower its price - if one of them did lower its price to at least $(n-1)\Delta$, then it would make negative or at most zero profit. Therefore, both firms charging $n\Delta$ is a pure strategy equilibrium. It also follows from the above argument that, given that the other firm charges $n\Delta$, charging $n\Delta$ is the unique best response. Hence it is not weakly dominated by any other strategy.

(b)　This follows form (a) above and from the fact that and $n\Delta \to c$ as $\Delta \to 0$.

**12.C.4.**　(a)　First, there cannot be an equilibrium in which both $p_1$ and $p_2$ are strictly above $c_2$ (by the same argument as for the symmetric case). Second, firm 2 does not charge less than $c_2$, since it would otherwise make a negative profit. Third, firm 1 can guarantee itself a profit as close as possible to $(c_2-c_1)q(c_2)$, by charging $c_2-\varepsilon$. Since the price charged cannot exceed $c_2$, this profit is also the highest that firm 1 can obtain. Unless one assumes that at common price $c_2$ firm 1 gets all the demand there is no equilibrium - firm 1 will want to choose $\varepsilon$ as close as possible, but different from, 0. Such an $\varepsilon$ does not exist. One can define the equilibrium as the limit, so $p_1 = c_2$ and firm 1's profit is $(c_2-c_1)q(c_2)$. When the monopoly price of firm 1 is lower than $c_2$, then it will charge this price without worrying about firm 2's threat (so in this case there exist an equilibrium)

(b)　Let $n \in \mathbb{N}$ satisfy $(n-1)\Delta \le c_2 < n\Delta$. Firm 1 charging $(n-1)\Delta$ and firm 2 charging $n\Delta$ constitute a pure strategy NE of this game, which does not involve the play of weakly dominated strategies. As $\Delta \to 0$, $(n-1)\Delta \to c_2$, so the equilibrium approaches the NE of part (a) above.

　Note that, firm 1 charging $(n-x)\Delta$ and firm 2 charging $(n-x+1)\Delta$, with x such that $c_1 \le (n-x-1)\Delta \le c_2$, also constitutes NE.

**12.C.5.**　The first q agents bidding $v_{q+1}$ and agent i with $i > q$ bidding $v_{i+1}$ (the agent with the lowest valuation can bid anything strictly lower than his valuation) is a pure strategy Nash equilibrium not involving weakly dominated strategies. Clearly, the first q players cannot do better. Bidding higher will only reduce their payoff. If they bid lower, they will lose the object and therefore not make a positive payoff (if they bid $v_{q+2}$ they will have 50% chance of loosing). Players with $i > q$ cannot do better by bidding lower, they will still not win the object and obtain a payoff of 0. By bidding higher, they will only be able to have a chance to win the object if they bid at least $v_{q+1}$. However, if they win the object they will have a negative payoff, since $v_i - v_{q+1} \le 0$ for all $i > q$. Thus they do not gain by changing their bid. Clearly, this is a competitive equilibrium since the demand at this price is q, which equals the fixed supply.

　Suppose there exists a pure strategy NE, in which one of the buyers 1 through q, assume player $j \le q$, did not receive a unit. Then one of the other buyers, assume player $i > q$, must have received a unit. Since player i could have bid 0 and therefore obtain a payoff of 0, he has to get a positive payoff in the NE, which implies that his bid was at most $v_i$. Since player j did not get the object his payoff was 0. However, he could have bid slightly above $v_i$ and obtain a strictly positive payoff of $v_j - v_i$ (since $j > i$), a Contradiction, since player j did not use his best-response. Thus in every pure strategy NE, buyers i through q receive a unit.

**12.C.6.**　Each firm j maximizes $\{a - b(q_j+q_k) - c\}\cdot q_j$, and the FOC is $a - 2bq_j - bq_k - c = 0$ (when $q_j > 0$), which yields the best response function $b_j(q_k) = \mathrm{Max}(0,(a - c - bq_k)/(2b))$. To calculate the Nash equilibrium we have two equations (both BR functions) with two variables since we set $b_j(q_k) = q_j$ to get the equilibrium. Straightforward algebra yields the results.

**12.C.7.**　Using equation 12.C.6 and plugging in the linear demand curve we obtain

$$-bQ^*/J + (a - bQ^*) = c,$$

which yields $Q^* = [J/(J+1)]\cdot[(a-c)/b]$, and $p = (a+Jc)/(J+1)$. For J = 1, we get the monopoly quantity (a-c)/2b and price (a+c)/2. Clearly the price falls and the quantity increases as J increases. In addition, as J → ∞, the price goes to the competitive price c and the quantity goes to the competitively supplied quantity (a-c)/b.

**12.C.8.**　(a)　Firm j maximizes

$$\max_{q_j \ge 0}\ p(q_j + Q_{-j})q_j - c(q_j),$$

The set of $q_j$'s which solve this maximization problem clearly depends only on $Q_{-j}$, and we can denote this set by $b(Q_{-j})$.

(b)　Consider the following example: there are 10 consumers of which 5 value the good at $10$ dollars and the other 5 value the good at $5$ dollars, where each consumer only wishes to buy one unit of the good. There are two firms with zero marginal (and fixed) costs. If $q_2 = 0$ then both $q_1 = 5$ and $q_1 = 10$ are best response quantities for firm 1 which yield the (monopoly) profits of $50$ dollars.

(c)　We will use a revealed preference argument. When the total output of other firms is $\hat Q$, firm j prefers to produce $\hat q$ rather than producing $Q + q - \hat Q$. (This quantity has been chosen to keep total output the same as when j responds optimally with $q$ to other firms' producing $Q$.) Formally:

$$p(\hat Q + \hat q)\hat q - c(\hat q) \ge p(\hat Q +(q + Q - \hat Q))\cdot(q + Q - \hat Q)- c(q + Q - \hat Q) = p(Q + q)\cdot(q + Q - \hat Q) - c(Q + q - \hat Q).$$

Similarly, when the total output of other firms is $Q$, firm j prefers to produce $q$ rather than producing $\hat Q + \hat q - Q$. Formally:

$$p(Q + q)q - c(q) \ge p(Q +(\hat Q + \hat q - Q))\cdot(\hat Q + \hat q - Q) - c(\hat Q + \hat q - Q) = p(\hat Q + \hat q)\cdot(\hat Q + \hat q - Q) - c(\hat Q + \hat q - Q).$$

Adding up the two inequalities and rearranging terms, we obtain

$$(Q - \hat Q)[p(\hat Q + \hat q) - p(Q + q)] \ge [c(q) - c(q + Q - \hat Q)] - [c(\hat q + \hat Q - Q) - c(\hat q)] \tag{*}$$

Suppose in negation that $\hat Q + \hat q < Q + q$. Since $p(\cdot)$ is a decreasing function and $\hat Q > Q$, this implies that the left-hand side of (*) is negative. To analyze the right-hand side, observe that our negation assumption implies that $q + Q - \hat Q > \hat q$. Using this and the convexity of $c(\cdot)$, it is easy to see that the right-hand side of (*) is positive. This contradicts the inequality in (*). Therefore, we must have $\hat Q + \hat q \ge Q + q$.

Take a point $(Q,q)$, with $q \in b(Q)$. Take an increasing sequence $Q_k \to Q$, and a corresponding sequence $q_k \in b(Q_k)$. By the result above, we have $Q_k + q_k \le Q + q$. Therefore, $q_k \le Q + q - Q_k$. But then

$$\liminf\ q_k \le Q + q - \lim\ Q_k = q.$$

Mathematically, this implies that the infimum of $b(Q)$ is upper semicontinuous in $Q$. In words, $b(\cdot)$ can jump only upward.

When $b(\cdot)$ is a function, the above conclusion implies that $b(Q) + Q$ is increasing in $Q$. If $b(\cdot)$ is in addition differentiable at $Q$, we must have $b'(Q) + 1 \ge 0$, i.e. $b'(Q) \ge -1$.

(d)　Since price is decreasing in total quantity and by convexity of $c(\cdot)$ average costs are increasing for each firm, there must exist a quantity $\bar q$ such that it is never a best response to produces $\bar q$, i.e., $b(Q) \in [0,\bar q]$ for all $Q$. Using this fact, and the upper semicontinuity of the infimum of $b(Q)$ established above, we can prove existence of a fixed point which will be a symmetric Cournot equilibrium i.e., that $q^* \in b((J-1)q^*)$. This is formally established in the Lemma presented in:

　Roberts, J. and H. Sonnenschein (1976) "On the Existence of Cournot Equilibrium without Concave Profit Functions," JET 13:112-117.

(e)　Consider the following example: there are 10 consumers which all value the good at $10$ dollars and each wishes to buy only one unit of the good. There are two firms with zero marginal (and fixed) costs. Any pair of quantities $(q_1,q_2) = (x,10 - x)$ where $0 \le x \le 10$ will be a Cournot equilibrium.

(f)　We will show that if the demand curve $p(q)$ is strictly concave, the symmetric Nash equilibrium is the unique Nash equilibrium in pure strategies. (Strict concavity $p(q)$ is equivalent to strict concavity of the demand function $x(\cdot) = p^{-1}(\cdot)$.) The proof utilizes the following claims, which follow from the strict concavity of $p(q)$:

　Claim 1: The best-response correspondence $b(Q_{-j})$ is single-valued, i.e. $b(\cdot)$ is a function.

　Proof: Firm j's profit maximization program formulated in part (a) is strictly convex, therefore, its solution is unique.

　Claim 2: $b(Q)$ is non-increasing, i.e. best-response curves are downward-sloping.

　Proof: Suppose that $Q \le \hat Q$, and let $q = b(Q)$, $\hat q = b(\hat Q)$. Using a revealed preference argument, we obtain

$$p(q+Q)q - c(q) \ge p(\hat q+Q)\hat q - c(\hat q),$$

$$p(\hat q+\hat Q)\hat q - c(\hat q) \ge p(q+\hat Q)q - c(q).$$

Adding up the inequalities and rearranging terms, we have

$$[p(\hat q+Q) - p(q+\hat Q)]\hat q \le [p(q+Q) - p(q+\hat Q)]q \tag{*}$$

Suppose in negation that $q < \hat q$. As $p(\cdot)$ is strictly concave and downward-sloping, and $Q \le \hat Q$, we must then have

$$p(q+\hat Q) - p(\hat q+\hat Q) > p(q+Q) - p(q+\hat Q) \ge 0.$$

Multiplying by $\hat q$, we obtain

$$[p(q+\hat Q) - p(\hat q+\hat Q)]\hat q > [p(q+Q) - p(q+\hat Q)]\hat q \ge [p(q+Q) - p(q+\hat Q)]q,$$

which contradicts (*). Therefore, we must have $q \ge \hat q$.

　Claim 3: $Q < \hat Q \Rightarrow b(Q) + Q < b(\hat Q) + \hat Q$, i.e. the slope of the best-response function is strictly greater than -1.

　Proof: We can use the same revealed preference argument as in part (b). The only modification is that due to uniqueness of a firm's best-response (Claim 1), the revealed preference inequalities can be written as strict. Continuing as in part (a), we obtain the claim.

　Claim 4: The symmetric pure strategy Nash equilibrium is unique.

　Proof: This follows from the fact that best-response curves are downward sloping (Claim 2). Suppose in negation that there are two symmetric Nash equilibria, $q$ and $q'$, and that $q > q'$. Since $q$ is a Nash equilibrium, we must have $q = b((J-1)q)$. Using the fact that $b(\cdot)$ and $q > q'$, we obtain

$$q' < q = b((J-1)q) \le b((J-1)q'),$$

which means that $q'$ cannot be a Nash equilibrium - contradiction. Thus, the symmetric pure strategy Nash equilibrium is unique. (The existence of such an equilibrium has been shown in part (d)).

Using Claims 1-4, we can finally prove that no asymmetric pure strategy equilibrium exists. Suppose in negation that this is not true, i.e. that there exists a Nash equilibrium $(q_1^*, ..., q_J^*)$ in which $q_l^* \ne q_k^*$ for a certain pair of firms l, k. Let $Q^* = \sum_{j \ne l,k} q_j^*$. Consider the two-firm Cournot game between firms j and k where the output of all other firms is fixed at $Q^*$. If $(q_1^*, ..., q_J^*)$ was a Nash equilibrium in the original game, then $(q_l^*, q_k^*)$ must constitute a Nash equilibrium in the two-firm game. The demand curve in this game is $p(Q^* + q)$, which is strictly concave in $q$ as long as $p(\cdot)$ is strictly concave. Let $b(\cdot)$ be each firm's best-response function in this two-firm game. Let $q^{\circ}$ be the symmetric Nash equilibrium of this game (which is unique by Claim 4), i.e. $q^{\circ} = b(q^{\circ})$. Suppose without loss of generality that $q_l^* \le q^{\circ}$ (If we had $q_l^* > q^{\circ}$, then by Claim 2, $q_k^* = b(q_l^*) \le b(q^{\circ}) = q^{\circ}$, and we would switch firms l and k). If we had $q_l^* = q^{\circ}$, then we would also have $q_k^* = b(q_l^*) = b(q^{\circ}) = q^{\circ}$, which would contradict our negation assumption that $q_l^* \ne q_k^*$. Therefore, we must have

$$q_l^* < q^{\circ}. \tag{1}$$

and therefore

$$q_k^* = b(q_l^*) \ge q^{\circ}. \tag{2}$$

Using Claim 3, (1) implies that

$$q_l^* + q_k^* = q_l^* + b(q_l^*) > q^{\circ} + b(q^{\circ}) = 2q^{\circ}.$$

But using the result of part (b), (2) implies that

$$q_l^* + q_k^* = q_k^* + b(q_k^*) \le q^{\circ} + b(q^{\circ}) = 2q^{\circ},$$

which contradicts the previous inequality. Therefore, in the Nash equilibrium $(q_1^*, ..., q_J^*)$ every two firms should produce the same outputs.

The last part of the proof is easily understood geometrically. Consider the space $(q_l, q_k)$. Claim 3 implies that to the left of the point $(q^{\circ}, q^{\circ})$, firm l's best response curve lies above the $(-45^{\circ})$ line passing through $(q^{\circ}, q^{\circ})$, while firm k's best-response curve lies below that line. Therefore, they can never intersect to the left of $(q^{\circ}, q^{\circ})$.

**12.C.9.**　(a)　In a Nash equilibrium $(q_j^{\circ}, q_{-j}^{\circ})$, each firm j maximizes its profits:

$$\max_{q_j \ge 0}\ \pi_j(q_j, q_{-j}^{\circ}) = (a - b(q_j + q_{-j}^{\circ}))q_j - c_jq_j.$$

The objective function of this problem is concave in $q_j$. Therefore, $q_j = 0$ solves this problem if and only if $\partial\pi_j(q_j, q_{-j}^{\circ})/\partial q_j\big|_{q_j=0} = a - bq_{-j}^{\circ} - c_j \le 0$. If this inequality holds and firm j does not produce in this equilibrium, the rival firm (−j) maximizes as a monopolist against the linear demand firm, and its optimal output is given by $q_{-j}^* = (a - c_{-j})/(2b)$. Substituting in the above inequality, we see that firm j may not produce in a Nash equilibrium if and only if $c_j \ge (a+c_{-j})/2$. Since we always have $a > c_{-j}$, the necessary condition for firm j not producing is $c_j > c_{-j}$, i.e. only firm 1 may not produce in a Nash equilibrium. Thus, if

$$c_1 \ge (a + c_2)/2 \tag{*}$$

the output pair $(0, (a - c_2)/(2b))$ constitutes a Nash equilibrium.

Now, let us solve for an equilibrium where both firms produce. First-order conditions for the two firms' maximization problems can be written as

$$a - bq_2^{\circ} - 2bq_1^{\circ} - c_1 = 0,$$

$$a - bq_1^{\circ} - 2bq_2^{\circ} - c_2 = 0.$$

The solution to this system of equations is given by

$$q_1^{\circ} = (a + c_2 - 2c_1)/(3b), \tag{**}$$

$$q_2^{\circ} = (a + c_1 - 2c_2)/(3b).$$

Whenever inequality (*) is satisfied, the first expression in (**) produces $q_1^{\circ} < 0$, which means that there is no equilibrium where both firms produce positive amounts. The only Nash equilibrium in this case has firm 1 produce zero. On the other hand, whenever (*) is violated, firm 1 has to produce a positive amount in equilibrium, and the equilibrium outputs are given by (**).

(b)　As (**) shows, each firm's output increases as its own cost decreases, and as its rival's cost increases. Equilibrium profits are given by

$$\pi_1^{\circ} = p(q_1^{\circ} + q_2^{\circ})q_1^{\circ} - c_1q_1^{\circ} = (a - 2c_1 + c_2)/(9b),$$

$$\pi_2^{\circ} = p(q_1^{\circ} + q_2^{\circ})q_2^{\circ} - c_2q_2^{\circ} = (a - 2c_2 + c_1)/(9b).$$

Each firm's profit increases as its own cost decreases, and as its rival's cost increases.

(c)　In Nash equilibrium, each firm solves

$$\max_{q_j \ge 0}\ p(q_j + Q_{-j}^{\circ})q_j - c_jq_j,$$

where $Q_{-j}^{\circ} = \sum_{k \ne j} q_k^{\circ}$. Without loss of generality, assume that all the J firms we consider produce positive quantities in equilibrium. (Otherwise, we would focus on the set of producing firms.) Differentiating the objective function with respect to $q_j$, we obtain the following first-order condition:

$$p - c_j = -p'(Q)q_j = (-p'(Q)Q/p)\cdot(q_j/Q) = (1/\varepsilon)p\alpha_j,$$

where $Q = q_j + Q_{-j}^{\circ}$ is the total industry output, $p = p(Q)$ is the market price, $\alpha_j = q_j/Q$ is the market share of firm j, and $\varepsilon$ is the elasticity of market demand curve. Industry profits can be written as the sum of individual firms' profits:

$$\Pi = \sum_{j=1}^{J}\pi_j = \sum_{j=1}^{J}(p - c_j)q_j = \sum_{j=1}^{J}(p\alpha_jq_j)/\varepsilon = \sum_{j=1}^{J}p\alpha_j^2(Q/\varepsilon) = H\cdot(pQ/\varepsilon),$$

where H is the Herfindahl index. Therefore, $\Pi/(pQ) = H/\varepsilon$.

**12.C.10.**　(a)　Each firm i chooses its output $q_i \ge 0$ to maximize its profits $p(Q_{-i} + q_i)q_i - \alpha_i\tilde c(q_i)$. Assuming a positive solution, the first-order condition for this maximization problem is

$$p(Q) = \alpha_i\tilde c'(q_i) - p'(Q)q_i \tag{FOC}$$

where Q is the total output. Since $\tilde c(\cdot)$ is increasing and convex, the right-hand side of (FOC) is increasing in $\alpha_i$ and decreasing in $q_i$. Since (FOC) holds for every firm, we must have $q_i > q_j$ whenever $\alpha_j > \alpha_i$.

Subtracting (FOC) for firm i from (FOC) for firm j gives:

$$\alpha_j\tilde c'(q_j) - \alpha_i\tilde c'(q_i) = -p'(Q)(q_i - q_j).$$

If $\alpha_j > \alpha_i$ then $q_i > q_j$, and the last equality implies that $\alpha_j\tilde c'(q_j) > \alpha_i\tilde c'(q_i)$. Therefore, marginal costs across firms are not equalized, which implies that the aggregate output is not produced efficiently.

(b)　The welfare loss in this case is equal to the loss of consumer surplus due to non-competitive pricing plus the higher production cost due to productive inefficiency. The latter loss has not been considered in section 10.E.

(c)　The Cournot equilibrium output and price level obtained in Exercise 12.C.9 are

$$q_1 = (a-2c_1+c_2)/3b,$$

$$q_2 = (a-2c_2+c_1)/3b,$$

$$p = (a+c_1+c_2)/3.$$

Total profits of the two firms can now be computed as

$$(p - c_1)q_1 + (p - c_2)q_2 = (2a^2 + 5c_1^2 + 5c_2^2 - 2a(c_1+c_2) - 8c_1c_2)/9b.$$

Consumer surplus can be computed as

$$\int_0^{q_1+q_2} p(q)dq = (aq - bq^2/2)\Big|_0^{q_1+q_2} = (a-c_1-c_2)(5a+c_1+c_2)/18b.$$

Adding up total profits and consumer surplus, and differentiating with respect to $c_1$, we obtain

$$\partial S/\partial c_1 = (9c_1 - 9c_2 - 4a)/9b.$$

This derivative is positive when $c_1 > c_2 + (4/9)a$, i.e. when firm 1's costs are substantially higher when firm 2's costs. In this case a decrease in $c_1$ reduces social welfare. The reason is that when $c_1$ slightly falls, firm 1 steals more business from firm 2, which raises production inefficiency. When $c_1$ is substantially larger than $c_2$, this effect actually dominates the increase in consumer surplus due to a lower price.

**12.C.11.**　(a)　Suppose firm 2 charges $p_2 = p(q_1 + q_2)$. If firm 1 charges $p_1 \le p(q_1 + q_2)$, it will sell at its full capacity, and its profit will be equal to $(p_1 - c)q_1$. Therefore, firm 1 will not find it optimal to charge a price lower than $p(q_1 + q_2)$.

Suppose instead that firm 1 charges a price above $p(q_1 + q_2)$. Given the described mode of rationing, firm 1's residual demand will be $x(p_1) - q_1$. Therefore, firm 1 acts as a monopolist with the residual demand given by the inverse demand function $p(q_1 + q_2)$, and its profit maximization problem can be written as

$$\mathrm{Max}_{x_1 \le q_1}\ [p(x_1 + q_2) - c]x_1.$$

Given that firm 2 sells $q_2$, the optimal output for firm 1 is $b(q_2)$. However, since by assumption $b(q_2)$ exceeds firm 1's capacity $q_1$, producing $b(q_2)$ is not possible. Given the assumptions of the exercise, firm 1's objective function is concave in $x_1$, therefore it is optimal for firm 1 to produce the closest feasible amount to $b(q_2)$, which is $q_1$. This is achieved by firm 1's charging $p(q_1 + q_2)$.

Therefore, it is optimal for firm 1 to charge $p(q_1 + q_2)$, given that firm 2 does so. By a symmetric argument, firm 2 also finds it optimal to charge $p(q_1 + q_2)$, given that firm 1 does so. Therefore, $p_1 = p_2 = p(q_1 + q_2)$ constitutes a Nash equilibrium of this game.

(b)　[First printing errata: you need to assume that $p(q_1 + q_2) > c$.] Observe that given that $p(q_1 + q_2) > c$, each firm can make a positive profit by regardless of its rival's strategy by offering a very low price. Therefore, in a NE both firms must make positive sales.

　We will look for a NE $(p_1, p_2)$. Suppose first that the firms charge different prices, i.e. that $p_i < p_j$. Since firm j makes positive sales, firm i must sell at full capacity. Then firm i can slightly increase $p_i$ while still selling at full capacity, which would raise firm i's profit.

　Therefore, the firms cannot charge different prices in a pure-strategy NE, and we can restrict attention to equilibria where $p_1 = p_2$. There are three cases to consider:

　(i) If $p_1 = p_2 > p(q_1 + q_2)$, then at least one firm sells below capacity, and this firm would be better off by slightly lowering its price and either selling at full capacity or stealing all customers from the rival.

　(ii) If instead $p_1 = p_2 < p(q_1 + q_2)$, then both firms sell at full capacity. Then each firm could gain by increasing its price to $p(q_1 + q_2)$, which would still enable it to sell at full capacity.

　(iii) Finally, suppose that $p_1 = p_2 = p(q_1 + q_2)$ and $q_i > b(q_j)$. Consider firm i's raising its price above $p(q_1 + q_2)$. As shown in part (a), firm i's best response would be to sell $q_i > b(q_j)$, which is now feasible (in contrast to (a)). For this purpose, firm i should set a price higher than $p(q_1 + q_2)$, therefore, this case does not describe an equilibrium.

　As all possible cases have been exhausted, there is no pure strategy NE.

**12.C.12.**　(a)　Assume that $\pi^i_{11}(q_i,q_j) < 0$, i = 1, 2. The first-order condition for firm i's profit maximization problem is $\pi^i_1(b_i(q_j),q_j) = 0$. Differentiating with respect to $q_j$ gives:

$$\partial b_i(q_j)/\partial q_j = -\pi^i_{12}(b_i(q_j),q_j)/\pi^i_{11}(b_i(q_j),q_j).$$

Therefore, the sign of $\partial b_i(q_j)/\partial q_j$ coincides with the sign of $\pi^i_{12}(b_i(q_j),q_j)$. In words, firm i's best-response function is increasing (decreasing) provided that $\pi^i_{12}$ is positive (negative).

(b)　In the Cournot model

$$\pi^i(q_i,q_j) = p(q_i+q_j)q_i - c(q_i).$$

Then $\pi^i_{12}(q_i,q_j) = p''(q_i+q_j)q_i + p'(q_i+q_j)$, which is negative if $p(\cdot)$ is downward sloping and not too convex. Therefore, the "normal" slope of best response functions in the Cournot model is negative.

**12.C.13.**　For definiteness, suppose that it is firm that is playing its best response to $p_2$, and suppose in negation that some consumers strictly prefer not to purchase. This situation is depicted in Figure 12.C.6(a) in the textbook. Consider a small reduction in firm 1's price $p_1$. As long as firm 1 does not start to compete with firm 2, its sales are given by the consumer x who is indifferent between buying from firm 1 and not buying at all: $p_1 + tx = v$, which gives $x(p_1) = (v - p_1)/t$. Firm 1's profit can then be written as

$$\pi_1(p_1) = (p_1 - c)x(p_1) = (p_1 - c)(v - p_1)/t.$$

Differentiating with respect to $p_1$, we obtain

$$\pi'_1(p_1) = (v+c-2p_1)/t.$$

By assumption, some consumers strictly prefer not to buy rather than buying from firm 1, so at least this should be true for the consumer living at point z = 1, which means that $p_1 > v - t$. Substituting this inequality in the expression for $\pi'_1(p_1)$, we obtain $\pi'_1(p_1) < (c+2t-v)/t$, which is negative by assumption. Therefore, by raising $p_1$ slightly firm 1 could raise its profit, which contradicts the assumption that firm 1 is playing its best response.

**12.C.14.**　There can be three types of equilibria $(p_i^{\circ}, p_j^{\circ})$ in the model:

　Type 1: The consumer who is indifferent between buying from the two firms strictly prefers buying to not buying. The indifferent consumer is located at distance x from firm i, where $p_i^{\circ} + xt = p_j^{\circ} + (1-x)t$, and therefore $x = (t - p_i^{\circ} + p_j^{\circ})/2t$. The utility of this consumer from buying from firm i is $v - p_i^{\circ} - xt = v - t/2 - (p_i^{\circ} + p_j^{\circ})/2$. This consumer strictly prefers buying when

$$v > (p_i^{\circ} + p_j^{\circ})/2 + t/2 \tag{1}$$

In a type 1 equilibrium, the firms compete for a positive measure of consumers and each firm's demand is affected by the other firm's price.

　Type 2: The consumer who is indifferent between buying from the two firms strictly prefers not buying to buying. Given the derivation above, this happens if and only if

$$v < (p_i^{\circ} + p_j^{\circ})/2 + t/2 \tag{2}$$

In a type 2 equilibrium, the sets of consumers buying from each firm are separate, and each firm's demand is unaffected by the other firm;s price.

　Type 3: The consumer who is indifferent between buying from the two firms is also indifferent between buying and not buying. Given the derivation above, this happens if and only if

$$v = (p_i^{\circ} + p_j^{\circ})/2 + t/2 \tag{3}$$

In a type 3 equilibrium, if a firm lowers its price slightly, it starts stealing customers from the rival firm. On the other hand, if a firm raises its price slightly, the lost customers do not buy from the rival firm - they do not buy at all.

(a)-(b)　In a type 1 equilibrium, if firm i changes its price slightly from $p_i^{\circ}$ to $p_i$, its demand will be determined by the consumer x who is indifferent between buying from the two firms:

$$p_i + xt = p_j^{\circ} + (1-x)t.$$

Therefore, $x_i(p_i, p_j^{\circ}) = (t+p_j^{\circ}-p_i)M/2t$. Firm i chooses $p_i$ to maximize profits:

$$\mathrm{Max}_{p_i}\ (p_i - c)x_i(p_i, p_j^{\circ}) = (p_i - c)(t + p_j^{\circ} - p_i)M/2t.$$

The first-order condition for this program is

$$(t + p_j^{\circ} - 2p_i + c)M/2t = 0.$$

The first-order condition for firm j is symmetric. Combining the two first-order conditions, we obtain $p_i^{\circ} = p_j^{\circ} = c + t$. Using (1), we see that this will indeed constitute a type 1 equilibrium if and only if $v > c + 3/2\,t$.

(c)　In a type 2 equilibrium, if firm i changes its price slightly from $p_i^{\circ}$ to $p_i$, its demand will be determined by the consumer at the distance $x < 1/2$ from the firm who is indifferent between buying from firm i and not buying at all:

$$p_i + xt = v.$$

Therefore, $x_i(p_i, p_j^{\circ}) = (v-p_i)M/t$. Firm i chooses $p_i$ to maximize profits:

$$\mathrm{Max}_{p_i}\ (p_i - c)x_i(p_i, p_j^{\circ}) = (p_i - c)(v - p_i)M/t.$$

The first-order condition for this program is

$$(v - 2p_i + c)M/t = 0.$$

From here firm i's equilibrium price $p_i^{\circ}$ can be determined:

$$p_i^{\circ} = (v + c)/2.$$

From a symmetric derivation for firm j,

$$p_j^{\circ} = (v + c)/2.$$

Using (2), we see that this will indeed constitute a type 2 equilibrium if and only if $v < c + t$.

(d)　In a type 3 equilibrium, if firm i raises its price slightly from $p^{\circ} = v - t/2$ to $p_i$, its demand will be determined by the consumer who is indifferent between buying from firm i and not buying at all:

$$p_i + xt = v.$$

Therefore, $x_i(p_i, p_j^{\circ}) = x_i^{+}(p_i, p_j^{\circ}) = (v-p_i)M/t$ for $p_i \ge p_i^{\circ}$. Since firm i chooses $p_i$ to maximize profits, a slight increase in $p_i$ from $p_i^{\circ}$ should not increase profits:

$$\partial/\partial p_i\ (p_i-c)x_i^{+}(p_i,p_j^{\circ})\big|_{p_i=p_i^{\circ}} = \partial/\partial p_i\ (p_i - c)(v-p_i)M/t\ \big|_{p_i=p_i^{\circ}} = (v - 2p_i^{\circ} + c)M/t \le 0,$$

i.e.,

$$v \le 2p_i^{\circ} - c \tag{i.1}$$

A symmetric derivation for firm j yields

$$v \le 2p_j^{\circ} - c \tag{j.1}$$

Also in a type 3 equilibrium, if firm i lowers its price slightly from $p_i^{\circ}$ to $p_i$, its demand will be determined by the consumer who is indifferent between buying from firm i and buying from firm j:

$$p_i + xt = p_j^{\circ} + (1-x)t.$$

Therefore, $x_i(p_i, p_j^{\circ}) = x_i^{-}(p_i, p_j^{\circ}) = (t+p_j^{\circ}-p_i)M/2t$ for $p_i \le p_i^{\circ}$. Since firm i chooses $p_i$ to maximize profits, a slight decrease in $p_i$ from $p_i^{\circ}$ should not increase profits:

$$\partial/\partial p_i\ (p_i-c)x_i^{-}(p_i,p_j^{\circ})\big|_{p_i=p_i^{\circ}} = \partial/\partial p_i\ (p_i-c)(t+p_j^{\circ}-p_i)M/2t\ \big|_{p_i=p_i^{\circ}} = (t + p_j^{\circ} - 2p_i^{\circ} + c)M/2t \ge 0,$$

i.e.,

$$t + p_j^{\circ} - 2p_i^{\circ} + c \ge 0 \tag{i.2}$$

A symmetric derivation for firm j yields

$$t + p_i^{\circ} - 2p_j^{\circ} + c \ge 0 \tag{j.2}$$

Adding (i.1) and (j.1) and using (3), one obtains $v \ge c + t$. Adding (i.2) and (j.2) and using (3), one obtains $v \le c + 3t/2$. Therefore, type 3 equilibria can only exist when

$$c + t \le v \le c + 3t/2 \tag{*}$$

On the other hand, when (*) holds, $p_i^{\circ} = p_j^{\circ} = v - t/2$ satisfies (3), (i.1), (j.1), (i.2), (j.2), and is therefore a symmetric type 3 equilibrium. When the inequalities in (*) hold strictly, there also exists a continuum of asymmetric equilibria:

$$p_i^{\circ} = v - t/2 + \varepsilon, \qquad p_j^{\circ} = v - t/2 - \varepsilon,$$

where $\varepsilon$ is small enough in absolute value.

(e)　In a type 1 equilibrium (cases (a)-(b)), a reduction in t makes competition more intense, prices and profits fall. At the same time, in a symmetric type 3 equilibrium, a small reduction in t increases prices and profits. However, when t falls substantially, a type 3 equilibrium is no longer possible, and the game switches to a type 1 equilibrium.

**12.C.15.**　The consumer who is indifferent between buying from firm i and firm j is located at distance x from firm i, where

$$p_i + tx^2 = p_j + t(1-x)^2.$$

From here we obtain the demand for firm i's product:

$$x_i(p_i,p_j) = [1/2 + (p_j - p_i)/2t]\,M.$$

(Observe that the demand is the same as for linear transportation costs. The equilibrium is therefore also going to be the same.)

We are looking for an equilibrium $(p_i^{\circ},p_j^{\circ})$. In equilibrium, firm i solves

$$\mathrm{Max}_{p_i}\ (p_i - c)\,x_i(p_i,p_j^{\circ}) = (p_i - c)\,[1/2 + (p_j^{\circ} - p_i)/2t]\,M.$$

The first-order condition for this maximization program is

$$[t + p_j^{\circ} - 2p_i^{\circ} + c]\,M/2t = 0.$$

A symmetric derivation for firm j yields

$$[t + p_i^{\circ} - 2p_j^{\circ} + c]\,M/2t = 0.$$

Solving these two equations, one obtains $p_i^{\circ} = p_j^{\circ} = c + t$.

**12.C.16.**　If the circumference of the circle is 1, then the firms are located $1/J$ apart from each other. We will be looking for a symmetric equilibrium where all firms charge $p^{\circ}$. Suppose that firm i deviates and charges $p_i$. Then the consumer who is indifferent between buying from firm i and firm i+1 will be located at the distance x from firm i, where x solves

$$p_i + tx^2 = p^{\circ} + t(1/J - x)^2.$$

Observe that since consumers on both sides of firm i buy its product, the demand for the product is going to be $x_i(p_i,p^{\circ}) = 2xM$. Using the equation above, we find

$$x_i(p_i,p^{\circ}) = [1/J + (p^{\circ} - p_i)J/t]\,M.$$

In equilibrium, firm i solves

$$\mathrm{Max}_{p_i}\ (p_i - c)\,x_i(p_i,p^{\circ}) = (p_i - c)\,[1/J + (p^{\circ} - p_i)J/t]\,M.$$

The first-order condition for this maximization program is

$$[1/J + (p^{\circ} - 2p_i + c)J/t]\,M = 0$$

Substituting the equilibrium value $p_i = p^{\circ}$, we can solve for $p^{\circ}$:

$$p^{\circ} = c + t/J^2.$$

As t → 0 or J → 0, we have $p^{\circ} \to c$. Intuitively, as the transportation costs fall or the number of firms grows without bound, the industry becomes extremely competitive and price goes down to marginal cost.

**12.C.17.**　For now, assume that prices are such that both firms sell positive amounts, i.e. that there exists a consumer who is indifferent between buying from the two firms. This consumer is located at the distance x from firm 1, where

$$p_1 + tx = p_2 + t(1-x).$$

From here we obtain the demands for the two firms' products:

$$x_1(p_1,p_2) = [1/2 + (p_2 - p_1)/2t]\,M,$$

$$x_2(p_1,p_2) = [1/2 + (p_1 - p_2)/2t]\,M.$$

We are looking for an equilibrium $(p_1^{\circ},p_2^{\circ})$. In equilibrium, firm 1 solves

$$\mathrm{Max}_{p_1}\ \pi_1 = (p_1 - c_1)\,x_1(p_1,p_2^{\circ}) = (p_1 - c_1)\,[1/2 + (p_2^{\circ} - p_1)/2t]\,M.$$

The first-order condition for this maximization program is

$$[t + p_2^{\circ} - 2p_1^{\circ} + c_1]\,M/2t = 0.$$

A symmetric derivation for firm j yields

$$[t + p_1^{\circ} - 2p_2^{\circ} + c_2]\,M/2t = 0.$$

Solving these two equations, one obtains

$$p_1^{\circ} = (2c_1 + c_2)/3 + t,$$

$$p_2^{\circ} = (2c_2 + c_1)/3 + t.$$

After substituting these expressions into the expressions for profits, we obtain

$$\pi_1^{\circ} = \frac{t^2}{2}\left(1 + \frac{c_2 - c_1}{3t}\right)^2,$$

$$\pi_2^{\circ} = \frac{t^2}{2}\left(1 + \frac{c_1 - c_2}{3t}\right)^2.$$

An increase in each firm's costs increases its equilibrium price and reduces its equilibrium profit.

Now we have to check when firm 2 (the higher-cost firm) makes no sales. The equilibrium demand for firm 2's product is

$$x_2(p_1^{\circ},p_2^{\circ}) = [1/2 + (p_1^{\circ} - p_2^{\circ})/2t]\,M = [1/2 + (c_1 - c_2)/6t]\,M.$$

When $c_2 - c_1 < 6t$, this demand is positive, both firms make positive sales, and our equilibrium analysis is correct. When $c_2 - c_1 \ge 6t$, in equilibrium firm 2 makes no sales. Since firm 2 can offer any price greater than $c_2$, in equilibrium firm 1 prices so that $p_1 + t = c_2$, i.e. the consumer living next to firm 2 is indifferent between buying from the two firms.

**12.C.18.**　(a) Firm 1 chooses $q_1$ knowing that given its choice, firm 2 will produce $b_2(q_1)$, where $b_2(q_1)$ is firm 2's best-response function. Firm 1's program, therefore, is

$$\mathrm{Max}_{q_1}\ \pi^1(q_1,b_2(q_1)),$$

The first-order condition for this program can be written as

$$\pi^1_1(q_1,b_2(q_1)) = -\pi^1_2(q_1,b_2(q_1))\,b'_2(q_1) < 0$$

(since $\pi^1_2(q_1,b_2(q_1)) < 0$ and $b'_2(q_1) < 0$). If the firms instead choose quantities simultaneously, the first-order condition becomes

$$\pi^1_1(q_1,b_2(q_1)) = 0.$$

Since $\pi^1_{11}(q_1,b_2(q_1)) < 0$, this implies that the Stackelberg leader picks a larger quantity in equilibrium than in the Cournot game. Since the best response function of firm 2 is downward-sloping with a slope larger than - (see Exercise 12.C.8(c)), this implies that the follower picks a smaller quantity and aggregate output increases (and therefore price decreases). Since the leader could have chosen the Cournot quantity, we know that his profits as a Stackelberg leader are higher. The follower produces less and obtains a lower price than in the Cournot outcome, which implies that his profits are lower.

(b) See Figure 12.C.18.  $N$ denotes the Nash equilibrium outcome, while $S$ denotes the equilibrium of the Stackelberg game.

![Figure 12.C.18](../images/chapter12/fig12C18-stackelberg-vs-nash.png)

*Figure 12.C.18*

**12.C.19.**　See Exercise 8.B.5.

**12.C.20.**　In a Nash equilibrium $(\dot{q}_1,\dot{q}_2)$, firm $j$ solves

$$\mathrm{Max}_{q_j \ge 0}\ p(q_j + \dot{q}_k)\,q_j - c(q_j).$$

Assuming positive production levels, the first-order conditions for the two firms can be written as

$$p'(\dot{q}_1 + \dot{q}_2)\,\dot{q}_1 + p(\dot{q}_1 + \dot{q}_2) = c'(\dot{q}_1),$$

$$p'(\dot{q}_1 + \dot{q}_2)\,\dot{q}_2 + p(\dot{q}_1 + \dot{q}_2) = c'(\dot{q}_2).$$

Adding these two equalities yields

$$p'(\dot{q}_1+\dot{q}_2)(\dot{q}_1+\dot{q}_2)/2 + p(\dot{q}_1+\dot{q}_2) = (c'(\dot{q}_1) + c'(\dot{q}_2))/2.$$

Observe that since $c(\cdot)$ is convex, $c'(\cdot)$ is increasing, and therefore

$$(c'(\dot{q}_1) + c'(\dot{q}_2))/2 \le (c'(\dot{q}_1+\dot{q}_2) + c'(\dot{q}_1+\dot{q}_2))/2 = c'(\dot{q}_1+\dot{q}_2).$$

Combining this with the previous equality, we obtain

$$p'(\dot{q}_1+\dot{q}_2)(\dot{q}_1+\dot{q}_2)/2 + p(\dot{q}_1+\dot{q}_2) \le c'(\dot{q}_1+\dot{q}_2). \tag{*}$$

Since $p'(\cdot) < 0$, (*) implies that

$$p(\dot{q}_1+\dot{q}_2) > c'(\dot{q}_1+\dot{q}_2),$$

i.e. the Cournot equilibrium price is higher than the competitive price at the same aggregate output level.

Next we show that $\dot{q}_1 + \dot{q}_2 > q^m$, i.e., that the equilibrium duopoly price $p(\dot{q}_1+\dot{q}_2)$ is strictly less than the monopoly price $p(q^m)$. The argument is in two parts.

First, we argue that $\dot{q}_1 + \dot{q}_2 \ge q^m$. To see this, suppose that $q^m > \dot{q}_1 + \dot{q}_2$. By increasing its quantity to $\hat{q}_j = q^m - \dot{q}_k$, firm $j$ would (weakly) increase the joint profit of the two firms (the firms' joint profit then equals the monopoly profit level, its largest possible level). In addition, because aggregate quantity increases, price must fall, and so firm $k$ is strictly worse off. This implies that firm $j$ is strictly better off, and so firm $j$ would have a profitable deviation if $q^m > \dot{q}_1 + \dot{q}_2$. We conclude that we must have $\dot{q}_1 + \dot{q}_2 \ge q^m$.

Second, condition (*) implies that we cannot have $\dot{q}_1 + \dot{q}_2 = q^m$ because then

$$p'(q^m)q^m/2 + p(q^m) \le c'(q^m),$$

which is incompatible with the monopoly first-order condition (12.B.4) in the textbook. Thus, we must have $\dot{q}_1 + \dot{q}_2 > q^m$.

**12.D.1.**　(a) Monopoly profit in period t is

$$\max_{p}\ \gamma^{t}\,x(p)\,(p-c) = \gamma^{t}\,\max_{p}\ x(p)\,(p-c) = \gamma^{t}\,\Pi^m.$$

If a firm deviates at $t = \tau$, it can obtain $\gamma^{\tau}\Pi^m$ in that period, and it will get zero forever after. If it does not deviate, its payoff is

$$\gamma^{\tau}\sum_{t=0}^{\infty}(\gamma\delta)^{t}\,\Pi^m/2 = 1/(1-\gamma\delta)\,\gamma^{\tau}\,\Pi^m/2.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\gamma\delta)\,\gamma^{\tau}\,\Pi^m/2 \ge \gamma^{\tau}\,\Pi^m,\quad \text{or}\ \ \delta \ge 1/2\gamma.$$

(b) If a firm deviates, it can obtain $\Pi^m$ in that period, and it will get zero forever after. If it does not deviate, its payoff is

$$\sum_{t=0}^{\infty}(\gamma\delta)^{t}\,\Pi^m/2 = 1/(1-\gamma\delta)\,\Pi^m/2.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\gamma\delta)\,\Pi^m/2 \ge \Pi^m,\quad \text{or}\ \ \delta \ge 1/2\gamma.$$

(c) If a firm deviates, it can obtain $\sum_{t=0}^{K-1}\delta^{t}\,\Pi^m = (1-\delta^{K})/(1-\delta)\,\Pi^m$ in the next $K$ periods, and it will get zero forever after. If it does not deviate, its payoff is

$$\sum_{t=0}^{\infty}\delta^{t}\,\Pi^m/2 = 1/(1-\delta)\,\Pi^m/2.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\delta)\,\Pi^m/2 \ge (1-\delta^{K})/(1-\delta)\Pi^m,\quad \text{or}\ \ \delta \ge (1/2)^{1/K}.$$

**12.D.2.**　Let $\Pi^{\circ} > 0$ be the firms' equilibrium joint profits, which in equilibrium are split equally among firms. The best deviation for a firm is to undercut the rivals by a small $\varepsilon$, in which case it can steal all the demand and obtain almost as much as $\Pi^{\circ}$ in that period. In the following punishment phase, the deviator will get zero forever after. If the firm does not deviate, its payoff is

$$\sum_{t=0}^{\infty}\delta^{t}\,\Pi^{\circ}/J.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\delta)\Pi^{\circ}/J \ge \Pi^m,\quad \text{or}\ \ \delta \ge (J-1)/J.$$

Since $(J-1)/J$ increases in $J$, as $J$ increases, $\delta$ has to increase in order for collusion to be still sustainable. Therefore, as the number of firms increases, it is harder to sustain a collusive outcome.

**12.D.3.**　(a) Example 12.C.1 in the textbook solves for the static Nash equilibrium in the game. The equilibrium yields the Cournot outcome in which each firm makes a profit of $(a-c)^2/9b$. The maximum gain from deviation can be obtained by playing the best response to $q^m/2 = (a-c)/4b$, which is $3(a-c)/8b$. This maximum gain is $9/64\,(a-c)^2/b$. Monopoly profit can be calculated to be $(a-c)^2/4b$. The payoff from deviating is

$$9(a-c)^2/64b + \sum_{t=1}^{\infty}\delta^{t}\,(a-c)^2/9b = 9(a-c)^2/64b + \delta/(1-\delta)\,(a-c)^2/9b.$$

The payoff from not deviating is

$$\sum_{t=0}^{\infty}\delta^{t}\,(a-c)^2/8b = 1/(1-\delta)\,(a-c)^2/8b.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\delta)\,(a-c)^2/8b \ge 9(a-c)^2/64b + \delta/(1-\delta)\,(a-c)^2/9b,\quad \text{or}\ \ \delta \ge 9/17.$$

(b) The maximum gain from deviation can be obtained by playing the best response to $q$, which is $(a-c)/2b - q/2$. This maximum gain is $b[(a-c)/2b - q/2]^2$.

The payoff from deviating is

$$b[(a-c)/2b - q/2]^2 + \sum_{t=0}^{\infty}\delta^{t}\,(a-c)^2/9b =$$

$$= b[(a-c)/2b - q/2]^2 + \delta/(1-\delta)(a-c)^2/9b.$$

The payoff from not deviating is

$$\sum_{t=0}^{\infty}\delta^{t}\,(a-c)^2/4b = 1/(1-\delta)\,(a-c)^2/4b.$$

Therefore, deviation is not profitable if and only if

$$1/(1-\delta)\,(a-c)^2/4b = b[(a-c)/2b - q/2]^2 + \delta/(1-\delta)\,(a-c)^2/9b.$$

Thus,

$$\delta(q) = [(a-c)^2/4b - b[(a-c)/2b - q/2]^2]/[(a-c)^2/9b - b[(a-c)/2b - q/2]^2],$$

which is a decreasing, differentiable function of $q$.

**12.D.4.**　(a) The most profitable price that can be sustained for $\delta \in [1/2, 1)$ is the monopoly price. As Exercise 12.B.4 shows, the monopoly price is increasing in the cost of production $c$.

(b) Let $p_m(c)$ be the optimal monopoly price as a function of cost, and $\pi_m(c)$ be the resulting monopoly profit. Let $\dot{c}$ be the marginal cost in period one and $c \ge \dot{c}$ be the marginal cost starting from period two. When $c = \dot{c}$, the monopoly price and profits can be sustained in period 1 (see Proposition 12.D.1). When $c$ is raised above $\dot{c}$, the gain from deviating in period one stays the same, but the future payoff from complying falls. Therefore, only lower profits can be supported in period one.

Formally, the highest profits in period 1 can be supported by the strategies which result in the best collusive equilibrium after compliance and revert to the Bertrand punishment after a deviation. The best collusive equilibrium starting from period 2 brings the firms $\pi_m(c)$ in every period. The highest supportable joint profits $\dot{\pi}$ in period 1 therefore have to satisfy

$$\dot{\pi}/2 \le \dot{\pi} + \delta/(1-\delta)\,\pi_m(c)/2,\quad \text{i.e.}\ \ \dot{\pi} \le \delta/(1-\delta)\,\pi_m(c).$$

Observe that by assumption $\delta/(1-\delta) \ge 1/2$. We need to consider two cases:

Case (i): $\delta/(1-\delta)\,\pi_m(c) \ge \pi_m(\dot{c})$ - a small cost increase. Then monopoly profits can still be sustained in period 1, and the most profitable price will still be $p_m(\dot{c})$. The highest sustainable price may be higher than $p_m(\dot{c})$, but an increase in $c$ reduces it.

Case (ii): $\delta/(1-\delta)\,\pi_m(c) < \pi_m(\dot{c})$ - a large cost increase. Then monopoly profits in period 1 can no longer be sustained. (As an extreme case, imagine $c=\infty$, in which case no profits can be sustained in period 1.) Therefore, the monopoly price can no longer be sustained in period 1, nor any higher price. The most profitable price will now be the highest sustainable price, and it will be lower than $p_m(\dot{c})$.

**12.D.5.**　Let $\pi_H$ and $\pi_L$ be the profits the firms collect in high and low states respectively:

$$\pi_H = (p_H - c)\,x(p_H),$$

$$\pi_L = (p_L - c)\,\alpha x(p_L).$$

In order for the strategies described to constitute an equilibrium, a firm should not find it profitable to deviate in either high or low states. If a firm deviates in a high state, it can undercut the rival by a small $\varepsilon$ and collect $\pi_H$. The deviator will be punished by a reversion to Bertrand competition and will collect zero profits thereafter. If the firm does not deviate, it collects $\pi_H/2$ in the current period, and its expected present value of future profits is

$$1/2\,(\delta + \delta^2 + \ldots)(\lambda\pi_H(p_H) + (1-\lambda)\pi_L(p_L)) =$$

$$= 1/2\,\delta/(1-\delta)\,(\lambda\pi_H(p_H) + (1-\lambda)\pi_L(p_L)).$$

Therefore, the incentive constraint in the high state can be written as

$$\pi_H/2 \le 1/2\,\delta/(1-\delta)\,(\lambda\pi_H + (1-\lambda)\pi_L). \tag{IC_H}$$

Similarly, if a firm deviates in a low state, it can collect $\pi_H$ in this period and will collect zero profits thereafter. If the firm does not deviate, it collects $\pi_L/2$ in the current period, and its expected present value of future profits is $\delta/(1-\delta)\,(\lambda\pi_H + (1-\lambda)\pi_L)$. Therefore, the incentive constraint in the low state can be written as

$$\pi_L/2 \le 1/2\,\delta/(1-\delta)\,(\lambda\pi_H + (1-\lambda)\pi_L). \tag{IC_L}$$

(a) If $p_H = p_L = p^m$, then $\pi_L = (p^m - c)\alpha x(p^m) = \alpha\pi_H$. Substituting in the incentive constraints $(IC_H)$ and $(IC_L)$, we obtain

$$1 \le \delta/(1-\delta)\,(\lambda + (1-\lambda)\alpha),$$

$$\alpha \le \delta/(1-\delta)\,(\lambda + (1-\lambda)\alpha).$$

Since $\alpha < 1$, the first constraint clearly implies the second one.

Expressing $\delta$ from the first constraint, we obtain

$$\delta \ge \underline{\delta} = 1/(1+\lambda + (1-\lambda)\alpha).$$

It is easy to see that $\underline{\delta} \in (1/2, 1)$. When $\delta \ge \underline{\delta}$, there is a SPNE in which both firms set $p_H = p_L = p^m$.

(b) From the above derivation it is clear that when $\delta < \underline{\delta}$, charging $p^m$ in all periods in both states would violate $(IC_H)$. To find out which prices are sustainable, we rewrite $(IC_H)$ as

$$\pi_H \le \frac{\delta(1-\lambda)}{1 - \delta - \lambda\delta}\,\pi_L.$$

Observe that $\pi_L \le \pi_L^m = (p^m - c)\alpha x(p^m)$. Therefore, in order for a price $p_H$ to be sustainable in high demand periods, it should satisfy $(p_H - c)x(p_H) \le [\delta(1-\lambda)/(1-\delta-\lambda\delta)]\,(p^m - c)\alpha x(p^m)$.

Observe that a price higher than $p^m$ is not sustainable in the high periods, because the deviator would have the option of undercutting by charging $p^m$. The maximum price sustainable in the high periods is therefore the smallest root of the following equation:

$$(p_H - c)\,x(p_H) = \frac{\delta(1-\lambda)}{1-\delta-\lambda\delta}\,(p^m - c)\,\alpha x(p^m). \tag{*}$$

Suppose that this root is $\dot{p}_H$, and the corresponding profit in the high periods is $\dot{\pi}_H = (\dot{p}_H - c)x(\dot{p}_H)$. Since the right-hand side of (*) is increasing in $\delta$, and we know that $\delta < \underline{\delta}$, we can write

$$\dot{\pi}_H \ge \frac{\delta(1-\lambda)}{1-\underline{\delta}-\lambda\underline{\delta}}\,\pi_L^m = \pi_L^m/\alpha > \pi_L^m.$$

Since the profit pair $(\dot{\pi}_H, \pi_L^m)$ is known to satisfy $(IC_H)$ and $\dot{\pi}_H > \pi_L^m$, it is easy to see that $(IC_L)$ is also satisfied. In words, it is possible to sustain the highest possible profit $\dot{\pi}_H$ in the high demand periods and at the same time the monopoly profit $\pi_L^m$ in the low demand periods. This equilibrium outcome is optimal for the firms. Observe that in this equilibrium $p_H = \dot{p}_H < p^m = p_L$, i.e. the price in high demand periods is lower than the price in low demand periods. Intuitively, collusion is harder to sustain in high demand periods, because the gains from deviation are higher, and the future expected benefit of cooperation is the same as in the low demand periods.

(c) Now $\delta < 1/2$. Suppose in negation that either $\pi_H > 0$ or $\pi_L > 0$. Then we must have $\lambda\pi_H + (1-\lambda)\pi_L > 0$. $(IC_H)$ yields

$$\pi_H < \lambda\pi_H + (1-\lambda)\pi_L.$$

Similarly, $(IC_L)$ yields

$$\pi_L < \lambda\pi_H + (1-\lambda)\pi_L.$$

Multiplying the first inequality by $\lambda$ and the second one by $1-\lambda$ and adding up, we obtain

$$\lambda\pi_H + (1-\lambda)\pi_L < \lambda\pi_H + (1-\lambda)\pi_L,$$

which is false. Therefore, we have $\pi_H = \pi_L = 0$, and consequently $p_H = p_L = c$.

**12.E.1.**　In a two-stage model the most efficient firm is not necessarily active. Take the following example: $p(q) = 1 - q$, $c_1 = 1/2$, $c_2 = 2/5$, entry cost $K = 1/17$. Firm one entering and charging $p = 3/4$ and firm 2 not entering is a SPNE of the two stage game (As shown in Exercise 12.C.4, if both firms enter, the second stage equilibrium price is 1/2, and firm 2 will make a profit of 1/20 which is not high enough to compensate for the fixed cost.) However, firm 2 is more efficient than firm 1.

**12.E.2.**

$$\pi_j = p(Jq_j)\,q_j - c(q_j).$$

$$d\pi_j/dJ = [p(Jq_j) - c'(q_j)]\,dq_j/dJ + p'(Jq_j)\,q_j\,d(Jq_j)/dJ < 0,$$

since $[p(Jq_j) - c'(q_j)] > 0$ by (A3), $dq_j/dJ < 0$ by (A2), $p'(\cdot) < 0$, and $d(Jq_j)/dJ > 0$ by (A1).

**12.E.3.**　The socially optimal number of firms $J^{\circ}$ solves

$$\max_{J}\ W(J) = \int_{0}^{Jq_j} p(s)\,ds - J\,c(q_j) - J\,K.$$

Example 12.E.1: $q_j = (a-c)/b\ 1/(J+1)$, $p(Q) = a - bQ$, $c(Q) = cQ$.

The first-order condition to the welfare maximization problem yields

$$J^{\circ} = [(a-c)^2/bK]^{1/3} - 1.$$

The equilibrium number of entrants in Example 12.E.1 is

$$\dot{J} = [(a-c)^2/bK]^{1/2} - 1.$$

As $K \to 0$, both $J^{\circ}$ and $\dot{J}$ tend to infinity, but $J^{\circ}$ at a higher rate. As for the welfare loss from excess entry, it is

$$W(J^{\circ}) - W(\dot{J}) = \int_{\dot{Q}}^{Q^{\circ}} p(s)\,ds - c(Q^{\circ} - \dot{Q}) - (J^{\circ} - \dot{J})K,$$

where $Q^{\circ} = J^{\circ}q_{j^{\circ}}$, $\dot{Q} = \dot{J}q_{\dot{j}}$.

Observe that this expression is bounded by $K(\dot{J} - J^{\circ})$, since the social loss of excess entry arises from replicating the fixed cost $K$. It is easy to see that $\lim_{K \to 0} K(\dot{J} - J^{\circ}) = 0$, which implies that the welfare loss goes to zero as $K$ goes to zero.

(Example 12.E.2): Since two firms in this Example already bring price down to marginal cost, the socially optimal number of firms $J^{\circ}$ is either one or two. If $J^{\circ} = 1$, free entry results in the socially optimal number of firms. If $J^{\circ} = 2$, free entry yields one firm less than socially optimal. The welfare loss in this case is

$$W(J^{\circ}) - W(\dot{J}) = \int_{\dot{Q}}^{Q^{\circ}} p(s)\,ds - c(Q^{\circ} - \dot{Q}) - (J^{\circ} - \dot{J})K,$$

where $Q^{\circ} = J^{\circ}q_{j^{\circ}} = (a-c)/b$, $\dot{Q} = \dot{J}q_{\dot{j}} = q^m = (a-c)/2b$. However, as $K \to 0$, we must have $J^{\circ} = 2$, and therefore, there is no welfare loss from free entry.

**12.E.4.**　Since the firms form a cartel no matter how many firms enter the market, industry output and price will be unchanged by the number of firms in the industry. Only the aggregate fixed costs increase as the number of firms increase. Therefore, the optimal number of firms in this industry is one.

If the planner cannot control entry, the equilibrium number of firms will be $\dot{J} = \pi^m/K$. In terms of welfare this means that free entry leads to a complete dissipation of monopoly profits, without any benefit to consumers.

**12.E.5.**　We assume that entering firms do not choose their locations. No matter how many firms enter, they spread evenly around the circle.

According to the solution of Exercise 12.C.16, if $J$ firms have entered, the second-stage equilibrium price is

$$p^{\circ} = c + t/J^2.$$

Since each firm in equilibrium serves $I/J$ customers, its profits are

$$(p^{\circ} - c)\,I/J = tI/J^3.$$

The equilibrium number of firms in the two-stage entry game is determined by equalizing these second-stage profits to the fixed cost of entry $K$. We obtain

$$\dot{J} = (tI/K)^{1/3}.$$

By assumption of Exercise 12.C.16, consumers' valuation for the product is high enough so that they always buy. In this situation the social planner does not care about the market price. Aggregate production/consumption is $I$, regardless of the price and of the number of firms producing. The number of firms affects only the aggregate fixed costs and the aggregate transportation costs. The social planner's decision will be determined by the tradeoff between the two.

To compute the transportation costs, observe that if a consumer lives at a distance $x \le 1/(2J)$ to the right from firm $j$, his transportation costs are $tx^2$. The density of consumers on the circle is $I$. Therefore, the aggregate transportation costs of consumers with $x \in [0, 1/(2J)]$ is

$$\int_{0}^{1/(2J)} tx^2\,I\,dx = tI/(24J^3).$$

The aggregate transportation costs are obtained by multiplying this result by $2J$, which gives $It/(12J^2)$. The social planner's program can now be written as

$$\min_{J}\ tI/(12J^2) + JK.$$

The first-order condition is $tI/(6J^3) = K$, from where we obtain the socially optimal number of firms

$$J^{\circ} = (tI/6K)^{1/3}.$$

Observe that the socially optimal number of firms here is smaller than the free-entry equilibrium number. The "business stealing" effect here dominates the tendency to insufficient entry resulting from non-appropriation of social surplus when products are differentiated. (See also Mankiw and Winston, 1986.)

**12.E.6.**　Suppose there is a SPNE of the two-stage entry game where $J$ firms enter, and each active firm produces $q_j$. We want to show that this will also be a Nash equilibrium outcome of the one-stage entry game. To show this, we need to consider all possible deviations in the one-stage entry game. There are three kinds of deviations: an active firm may change its output, an active firm may choose to stay inactive, and an inactive firm may choose to become active. We will show that all these deviations are unprofitable:

(i) If an active firm could profitably change its output, then this would not be a Nash equilibrium outcome of the second stage of the two-stage game. Therefore, this would not be a SPNE outcome of the two-stage game, which contradicts our assumption.

(ii) If an active firm preferred to stay inactive in the one-stage game, this would mean that the firm's equilibrium profits are negative. But then this would not be a SPNE of the two-stage game.

(iii) Suppose that an inactive firm prefers to enter and produce some quantity $q$. Then entering and producing $q$ would also be a profitable deviation in the two-stage game. Indeed, the $J$ rival firms would respond to the entry by choosing their outputs to be $q_{J+1}$. By condition (A2) in Section 12.E of the textbook, $q_{J+1} \ge q_j$. In words, in the two-stage game the active firms would respond to another entrant by reducing their outputs. But this means that when the deviator produces $q$, the market price and consequently the deviator's profits are higher in the two stage game than in the one-stage game. Therefore, the original outcome would not be a SPNE of the two-stage game.

(Exercise: show that Cournot competition satisfies condition (A2).)

The reverse statement is not true, which can be seen from the following example: $p(q) = 1 - q$, $K = 1/16$ and $c = 1/4$. As follows from the analysis in Example 12.E.1 in the textbook, the equilibrium of the two-stage game has two firms active, each firm producing $1/4$. However, in the one-stage game on firm active and producing $3/8$ is a NE (The best any other firm can do given that one firm produces $3/8$ is to produce $3/16$ which gives this firm a profit of $9/256 < 1/16$, i.e. not high enough to cover the entry cost.)

Suppose that there is an equilibrium of the one-stage game where $J$ firms are active. Using the notation of Section 12.E, this implies that $\pi_j \ge 0$ (otherwise a firm would prefer to stay inactive). But then the two-stage equilibrium number of firms is at least $J$ (adopting the convention that an indifferent firm enters). In other words, we cannot have less firms active in the two-stage game then in the one-stage game.

**12.E.7.**　Suppose in negation there is an equilibrium in which $J^{\circ}q^{\circ} \ne x(c^{\circ})$. If $J^{\circ}q^{\circ} > x(c^{\circ})$, then the industry price is below $c^{\circ}$ and all firms make negative profits, which cannot constitute a NE. Suppose that instead $J^{\circ}q^{\circ} < x(c^{\circ})$, i.e. the industry price $p$ is higher than $c^{\circ}$. Then a firm could enter the market charging $c^{\circ}+\epsilon$, producing $q^{\circ}$, and making a positive profit of $\epsilon q^{\circ}$. Therefore any equilibrium has $J^{\circ}q^{\circ} = x(c^{\circ})$. Since there exist an integer $J^{\circ}$ such that $J^{\circ}q^{\circ} = x(c^{\circ})$, such an equilibrium exists.

**12.F.1.**　[First printing errata: Assume that $p(\cdot)$ and $c(\cdot)$ are twice continuously differentiable.]

Assume for simplicity that $c(0) = 0$, and restrict attention to $\alpha \ge 1$. If the demand function for the market of size $\alpha$ is $X(p) = \alpha x(p)$, then the inverse demand function for this market is $P(Q) = p(Q/\alpha)$. Firm $j$'s best response is obtained by solving

$$\max_{q_j \ge 0}\ p((Q_{-j} + q_j)/\alpha)\,q_j - c(q_j). \qquad (*)$$

Since setting $q_j = 0$ is always an option, any solution to the problem satisfies $p((Q_{-j} + q_j)/\alpha)q_j - c(q_j) \ge 0$. Therefore, at any solution $q_j$ we must have $c(q_j)/q_j \le p((Q_{-j} + q_j)/\alpha) \le p(0)$. Note that $c(0) = 0$ and $c''(\cdot) > 0$ imply that $c(q)/q$ is strictly increasing in $q$. Therefore, we must have $q_j \le \bar{q}_j$, where $\bar{q}_j$ solves $c(\bar{q}_j)/\bar{q}_j = p(0)$.

The Kuhn-Tucker conditions for $(*)$ can be written as

$$p'((q_j+Q_{-j})/\alpha)\,q_j + p((q_j+Q_{-j})/\alpha) - c'(q_j) \le 0, \qquad = 0 \text{ if } q_j > 0.$$

Denote the solution to $(*)$ as $b(Q_{-j}|\alpha)$. Define $\bar{Q}_{-j}$ so that $p(\bar{Q}_{-j}) = c'(0)$. Then from the Kuhn-Tucker conditions we know that

$$b(Q_{-j}|\alpha) = 0 \text{ if } Q_{-j} \ge \alpha\bar{Q}_{-j}, \qquad > 0 \text{ if } Q_{-j} < \alpha\bar{Q}_{-j}.$$

Now, let us focus on the case where $Q_{-j} < \alpha\bar{Q}_{-j}$. Substituting $q_j = b(Q_{-j}|\alpha)$ in the Kuhn-Tucker condition and differentiating with respect to $Q_{-j}$, we obtain

$$\partial b(Q_{-j}|\alpha)/\partial Q_{-j} = -\frac{\phi(Q_{-j}|\alpha)}{\phi(Q_{-j}|\alpha) + p'((b(Q_{-j}|\alpha)+Q_{-j})/\alpha)/\alpha - c''(b(Q_{-j}|\alpha))/\alpha},$$

where $\phi(Q_{-j}|\alpha) = p''((b(Q_{-j}|\alpha)+Q_{-j})/\alpha)\,b(Q_{-j}|\alpha)/\alpha^2 + p'((b(Q_{-j}|\alpha)+Q_{-j})/\alpha)/\alpha$.

We know that $p'(\cdot) \le 0$ and $c''(\cdot) \le 0$. Hence, the result will be proved once we show that $\phi(Q_{-j}|\alpha) < 0$ for $\alpha$ large enough.

Note that Kuhn-Tucker conditions imply that

$$p((b(Q_{-j}|\alpha)+Q_{-j})/\alpha) \ge c'(b(Q_{-j}|\alpha)/\alpha) \ge c'(0) = c'(0) = p(\bar{Q}_{-j})$$

Hence, we must have $(b(Q_{-j}|\alpha)+Q_{-j})/\alpha \le \bar{Q}_{-j}$. Define

$$\bar{p}' = \max\{p'(Q) \mid Q \in [0, \bar{Q}_{-j}]\} < 0,$$

$$\bar{p}'' = \max\{p''(Q) \mid Q \in [0, \bar{Q}_{-j}]\}.$$

Then we have $\phi(Q_{-j}|\alpha) \le |\bar{p}''|\,\bar{q}_j/\alpha^2 + \bar{p}'/\alpha \sim \bar{p}'/\alpha < 0$ for $\alpha$ large enough, which proves the result.

**12.F.2.**　(a) Aggregate demand is $X(p) = Ix(p) = I(a - bp)$. Inverting this function, we obtain the inverse demand function: $P(x) = A - Bx$, where $A = a/b$ and $B = 1/bI$.

(b) **Two-Stage Entry Model:**

Example 12.E.1 in the textbook solves for the equilibrium in the two-stage entry model with Cournot competition and linear demand $P(x) = A - Bx$. The equilibrium number of firms $\dot{J}$ (ignoring the integer problem) is given by

$$\dot{J} + 1 = (A-c)/(BK)^{1/2} = (a - bc)(I/bK)^{1/2}.$$

The equilibrium output per firm is then determined in Example 12.E.1 (Exercise 12.C.7):

$$q_{\dot{j}} = (A-c)/B(\dot{J}+1) = (IbK)^{1/2}.$$

The equilibrium aggregate output is $\dot{J}q_{\dot{j}}$, and the equilibrium price is equal to

$$P(\dot{J}q_{\dot{j}}) = A - B\dot{J}q_{\dot{j}} = A - B(\dot{J}+1)q_{\dot{j}} + Bq_{\dot{j}} = A - B(A-c)/B + Bq_{\dot{j}} = c + Bq_{\dot{j}} = c + (K/Ib)^{1/2} \to c \text{ as } I \to \infty.$$

Therefore, consumer (per capita) surplus increases to the competitive level as $I \to \infty$.

**One-Stage Entry Model:** As shown in Exercise 12.E.6, the number of active firms in an equilibrium of the one-stage game cannot exceed $\dot{J}$, the equilibrium number of firms in the two-stage game obtained above. What is the minimum number of active firms in the one-stage game? Suppose that $J$ firms are active in an equilibrium of the game, each firm producing $q_j$. If an inactive firm decides to deviate and enter, its optimal output choice $q$ will solve

$$\max_{q}\ (A - B(Jq_j + q) - c)\,q.$$

The first-order condition yields $q^{\circ} = (A - BJq_j - c)/2B$. Substituting $q_j$ from Example 12.E.1, we obtain $q^{\circ} = (A - c)/2B(J+1)$. The deviation will not be profitable if

$$K \ge (A - B(Jq_j + q^{\circ}) - c)\,q^{\circ} = (A-c)^2/4B(J+1)^2.$$

This gives a lower bound on the number of active firms in equilibrium of the one-stage game:

$$J + 1 \ge J^{\circ} + 1 = (A-c)/2(BK)^{1/2} = (a - bc)(I/bK)^{1/2}/2$$

(we have substituted $A$ and $B$ from part (a)). When $J^{\circ}$ firms are active in the market, each firm will produce

$$q_{j^{\circ}} = (A-c)/B(J^{\circ}+1) = I(a-bc)/(J^{\circ}+1) = 2(IbK)^{1/2}.$$

The corresponding upper bound on the equilibrium market price is

$$P(Jq_{j^{\circ}}) = A - BJ^{\circ}q_{j^{\circ}} = A - B(J^{\circ}+1)q_{j^{\circ}} + Bq_{j^{\circ}} = A - B(A-c)/B + Bq_{j^{\circ}} = c + Bq_{j^{\circ}} = c + 2(K/Ib)^{1/2} \to c \text{ as } I \to \infty.$$

Therefore, consumer (per capita) surplus in any equilibrium of the one-stage entry model converges to the competitive level as $I \to \infty$.

**12.F.3.**　For a fixed $\alpha$, we can use the result of exercise 12.E.3.

**12.F.4.**　[First printing errata: The demand function for firm $j$ as a function of the price vector is given by $x_j(p) = \alpha(\gamma - \beta p_j/\bar p^{1+\epsilon})$, where $\bar p = \sum_k p_k/J$, and $\epsilon > 0$.]

First we solve for the second-stage Nash equilibrium. Each active firm $j$ solves

$$\max_{p_j}\ p_j x_j(p) = p_j\,\alpha(\gamma - \beta p_j/\bar p^{1+\epsilon}).$$

Differentiating with respect to $p_j$ and taking into account that $\bar p$ depends on $p_j$, we obtain the following first-order condition:

$$\gamma - 2\beta\,p_j/\bar p^{1+\epsilon} + \beta(1+\epsilon)\,p_j^2/(J\bar p^{2+\epsilon}) = 0.$$

To find a symmetric equilibrium, substitute $p_j = \bar p$ and solve for $\bar p$. This gives

$$\bar p = [\frac{\beta}{\gamma}(2 - \frac{1+\epsilon}{J})]^{1/\epsilon}.$$

The equilibrium second-period profit for each firm, with $J$ active firms, is therefore

$$\pi_j = \bar p\,\alpha(\gamma - \beta\bar p/\bar p^{1+\epsilon}) = \alpha\gamma\,[\frac{\beta}{\gamma}(2 - \frac{1+\epsilon}{J})]^{1/\epsilon}\,(1 - \frac{1+\epsilon}{J})/(2 - \frac{1+\epsilon}{J}).$$

Observe that as $J \to \infty$, $\pi_j \to \pi^{\circ} = \frac{1}{2}\alpha\gamma\,[\frac{2\beta}{\gamma}]^{1/\epsilon}$. When $\alpha$ (the size of the market) or $\beta$ (the substitution parameter) are large enough, we have $\pi^{\circ} > K$. Therefore, in equilibrium of the two-stage game infinitely many firms will enter. However, the competitive limit (Proposition 12.F.1) will not be achieved: the price will converge to $[\frac{2\beta}{\gamma}]^{1/\epsilon} > 0$, while the marginal cost is zero.

**12.G.1.**

**The Cournot Duopoly**

The equilibrium for this model $(q_1^{\circ},q_2^{\circ})$ has been obtained in Exercise 12.C.9(a). Assuming that both firms produce, the equilibrium is

$$q_1^{\circ} = (a + c_2 - 2c_1)/3b,$$

$$q_2^{\circ} = (a + c_1 - 2c_2)/3b.$$

From here we see that $\partial q_2^{\circ}/\partial c_1 = 2/3b > 0$. When firm 1's cost goes up, firm 2's equilibrium quantity goes up. Firm 1's equilibrium profit is

$$\pi_1(q_1^{\circ},q_2^{\circ}\,|\,c_1) = (a - b(q_1^{\circ} + q_2^{\circ}))q_1^{\circ} - cq_1^{\circ}.$$

The strategic effect on firm 1 is

$$\partial\pi_1(q_1^{\circ},q_2^{\circ}\,|\,c_1)/\partial q_2\ \partial q_2^{\circ}/\partial c_1 = -bq_1^{\circ}\,\partial q_2^{\circ}/\partial c_1 < 0.$$

Intuitively, an increase in firm 1's cost makes firm 2 more aggressive, which strategically hurts firm 1.

**The Linear City Model**

Assuming that prices are such that both firms produce, the equilibrium $(p_1^{\circ},p_2^{\circ})$ has been obtained in Exercise 12.C.17:

$$p_1^{\circ} = (2c_1 + c_2)/3 + t,$$

$$p_2^{\circ} = (2c_2 + c_1)/3 + t.$$

From here we see that $\partial p_2^{\circ}/\partial c_1 = 1/3 > 0$. When firm 1's cost goes up, firm 2's equilibrium price goes up.

Firm 1's equilibrium profit is

$$\pi_1(p_1^{\circ},p_2^{\circ}\,|\,c_1) = (p_1^{\circ} - c_1)\,[1/2 + (p_2^{\circ} - p_1^{\circ})/2t]\,M$$

The strategic effect on firm 1 is

$$\partial\pi_1(p_1^{\circ},p_2^{\circ}\,|\,c_1)/\partial p_2\ \partial p_2^{\circ}/\partial c_1 = 1/2\,(p_1^{\circ} - c_1)\,\partial q_2^{\circ}/\partial c_1 > 0.$$

Intuitively, an increase in firm 1's cost makes firm 2 less aggressive, which is strategically beneficial for firm 1.

**12.AA.1.**　[First printing errata:The statement in the exercise is incorrect. Here is a counterexample:]

|  | L | R |
| --- | --- | --- |
| U | -1, 9 | -1, 10 |
| D | -10, -1 | 0, 0 |

The only NE of this game is (D,R). However, for some $\delta$ we can sustain (U,L) in a SPNE using Nash reversion strategies. If player 1 deviates and plays D, he will lose 9 immediately and gain 1 forever after; he will prefer not do this provided that $9 \ge \delta/(1-\delta)$, i.e. $\delta \le 0.9$. If player 2 deviates and plays R, she will gain 1 immediately and lose 9 forever after; she will prefer not to do this provided that $1 \le 9\delta/(1-\delta)$, i.e. $\delta \ge 0.1$. Using Lemma 12.AA.1, we see that (U,L) can be sustained in a SPNE using Nash reversion strategies if and only if $0.1 \le \delta \le 0.9$.

Intuitively, (U,L) can be sustained in a SPNE using Nash reversion, because player 1, whose payoff is below its Nash equilibrium level, is playing his short-run best response. Thus, any deviation brings short-run losses to player 1, and If he is sufficiently impatient, he will choose not to deviate despite a permanent future gain. On the other hand, player 2 who receives a higher than NE payoff, will not deviate if he is sufficiently patient.

The correct statement which is the closest to the statement in the textbook is as follows: No pair of actions $q$ such that

$$\pi_i(q_1,q_2) < \pi_i(q_1^{\circ},q_2^{\circ}) \text{ for all } i = 1,2 \text{ can be sustained as a stationary SPNE outcome path using Nash reversion.}$$

To prove this statement, observe that by assumption $(q_1^{\circ},q_2^{\circ})$ is the unique NE, and therefore $(q_1,q_2)$ is not a NE. Thus, one of the players has a profitable short-run deviation. Suppose for definiteness that it is player 1, and that his profitable short-run deviation is $q_1'$, i.e. $\pi_1(q_1', q_2) > \pi_1(q_1,q_2)$. If player 1 deviates in this way, the game will revert to the Nash equilibrium, and player 1 will receive $\pi_1(q_1^{\circ},q_2^{\circ})$ forever after. Since we know that $\pi_1(q_1^{\circ},q_2^{\circ}) > \pi_1(q_1,q_2)$, by deviating player 1 can increase his payoff in very period of the game. Therefore, $(q_1,q_2)$ cannot be sustained in a SPNE using Nash reversion.

**12.AA.2.**　The first-order Taylor expansion of $\pi_i(q_1,q_j)$ in the neighborhood of $(q_1^{\circ},q_j^{\circ})$ is

$$\pi_i(q_1,q_j) \approx \pi_i(q_1^{\circ},q_j^{\circ}) + \partial\pi_i(q_1^{\circ},q_j^{\circ})/\partial q_1\,(q_1 - q_1^{\circ}) + \partial\pi_i(q_1^{\circ},q_j^{\circ})/\partial q_j\,(q_j - q_j^{\circ}).$$

Since $(q_1^{\circ},q_j^{\circ})$ is a Nash equilibrium, we must have $\partial\pi_i(q_1^{\circ},q_j^{\circ})/\partial q_i = 0$. Therefore,

$$\pi_i(q_1,q_j) \approx \pi_i(q_1^{\circ},q_j^{\circ}) + \partial\pi_i(q_1^{\circ},q_j^{\circ})/\partial q_j\,(q_j - q_j^{\circ}), \quad i = 1,2. \tag{*}$$

Since by assumption $\partial\pi_i(q_1^{\circ},q_j^{\circ})/\partial q_j \neq 0$ for $i = 1,2$, there exists a point $(q_1,q_2)$ close enough to $(q_1^{\circ},q_2^{\circ})$ such that $\pi_i(q_1,q_2) < \pi_i(q_1^{\circ},q_2^{\circ})$ for $i = 1,2$. Consider a strategy profile where the players are to play an outcome path involving $(q_1,q_2)$ in period one and $(q_1^{\circ},q_2^{\circ})$ in every period thereafter, and where the outcome path is restarted after a deviation. This strategy profile gives player $i$ the payoff $v_i' = \pi_i(q_1,q_2) + \delta/(1-\delta)\,\pi_i(q_1^{\circ},q_2^{\circ})$. We have

$$(1-\delta)\,v_i' = (1-\delta)\,\pi_i(q_1,q_2) + \delta\,\pi_i(q_1^{\circ},q_2^{\circ}) < \pi_i(q_1^{\circ},q_2^{\circ}),$$

as required by the proposition. It only remains to show that the described strategy profile constitutes a SPNE.

To do this, it will be useful to estimate $\hat\pi_1(q_j)$ (using the notation of Appendix A in the textbook). For this purpose, we can write $\hat\pi_1(q_j) = \pi_1(b_1(q_j), q_j)$, and differentiate with respect to $q_j$ at the point $q_j^{\circ}$:

$$\hat\pi_1'(q_j^{\circ}) = \partial\pi_1(q_1^{\circ},q_j^{\circ})/\partial q_1\,b_1'(q_j^{\circ}) + \partial\pi_1(q_1^{\circ},q_j^{\circ})/\partial q_j.$$

Since $q_1^{\circ}$ is a best-response to $q_j^{\circ}$, we must have $\partial\pi_1(q_1^{\circ},q_j^{\circ})/\partial q_1 = 0$. Therefore,

$$\hat\pi_1'(q_j^{\circ}) = \partial\pi_1(q_1^{\circ},q_j^{\circ})/\partial q_j.$$

Since $(q_1,q_2)$ can be chosen to be as close as necessary to $(q_1^{\circ},q_2^{\circ})$, we can use the Taylor expansion of $\hat\pi_1(q_j)$ around $q_j^{\circ}$:

$$\hat\pi_1(q_j) \approx \pi_1(q_1^{\circ},q_j^{\circ}) + \partial\pi_1(q_1^{\circ},q_j^{\circ})/\partial q_j\,(q_j - q_j^{\circ}) \approx \pi_1(q_1,q_j) < (1-\delta)\,\pi_1(q_1,q_2) + \delta\,\pi_1(q_1^{\circ},q_2^{\circ}) = (1-\delta)\,v_1'. \tag{**}$$

(We have made use of $(*)$.) Now we can finally check that the strategies above constitute a SPNE by checking all possible deviations after two types of histories: those which prescribe playing $(q_1^{\circ},q_2^{\circ})$ forever, and those which prescribe playing $(q_1,q_2)$ in the next period (this occurs in period one or immediately after a deviation).

(i) As has been discussed in Appendix A, the strategies prescribing playing $(q_1^{\circ},q_2^{\circ})$ forever constitute a SPNE, and therefore no player can profitably deviate.

(ii) Suppose that player $i$ deviates after a history which prescribes playing $(q_1,q_2)$ in the next period. If this deviation continues for $T$ periods (we also allow for $T = \infty$), player $j$ will keep playing $q_j$ for $T+1$ periods, and player $i$ will get at most $(1 + \ldots + \delta^{T-1})\,\hat\pi_1(q_j) + \delta^{T}v_1' < (1-\delta^{T})v_1' + \delta^{T}v_1' = v_1'$, which is what player $i$ would get if he did not deviate. (We have made use of $(**)$.)

Therefore, both kinds of deviations are unprofitable, and the strategies constitute a SPNE.

**12.BB.1.**　Figure 12.BB.1 describes the case where entry deterrence is possible but not inevitable, and where point S lies to the right of point Z. This figure is a small modification of Figure 12.BB.8 in the textbook.

Geometrically it is clear that $k_{\pi} \ge q_1(S) > q_1(Z) = k_Z$. Since entry is not blocked, point Z is to the right of the incumbent's optimal monopoly point. In words, $k_Z$ is higher than the monopoly output, but lower than $k_{\pi}$. Therefore, by the argument on p.427 of the book, the incumbent prefers to deter entry.

![Figure 12.BB.1](../images/chapter12/fig12BB1-entry-deterrence-frontier.png)

*Figure 12.BB.1*

**12.BB.2.**　Observe that when accommodating, the incumbent ends up producing less then when deterring entry. In order for the incumbent to be indifferent between these two outcomes, the equilibrium price in case of accommodation must be higher than in case of deterrence. Also, in case of accommodation the fixed cost of production is duplicated. Therefore social welfare is higher if the incumbent chooses deterrence.

As we have seen in Section 12.E of the textbook, an entrant may decide to enter even when it lowers social welfare. This may happen because of the "business stealing" effect - by entering, the entrant incurs a negative externality on other firms in the market. It is thus not surprising that entry deterrence may sometimes raise social welfare.

**12.BB.3.**　If firm I enters at both ends of the city, then firm E will not enter. Indeed, if firm E entered in this situation at one of the ends, it would engage in Bertrand competition with firm I's plant existing at this location, it would collect zero profits and would not be able to cover the fixed cost of entry.

Now consider the situation where firm I has entered at one end of the city. If firm E enters at the other end, the analysis of Example 12.C.2 suggests that it will collect $tM/2 - F$ in net profits. Entering on top of firm I is clearly dominated by not entering at all, in which case firm E gets zero. Therefore, firm E will enter at the opposite end if and only if $tM/2 > F$.

Now let us go back one stage and examine firm I's decision. Firm I has three choices:

(i) Firm I can enter at both ends and become a monopoly. Then firm I has a choice: it can either charge a price at which the midpoint consumer buys or charge a price at which the consumer does not buy. If firm firm I chooses the first option, it will charge the maximum possible price $v-t/2$. Firm I may consider to switch to the second option by raising its price and losing some customers. Suppose that it charges some $p > v-t/2$. Then the demand at each end will be $M(v-p)/t$. Firm I's profits will then be $\pi(p) = 2(p - c)M(v-p)/t$. Differentiating with respect to $p$, we obtain

$$\pi'(p) = 2M(v + c - 2p) < 2M(v + c - 2v + t) = 2M(c + t - v) < 0,$$

since by assumption $v > c + 3t$. Therefore, firm I will choose to charge $v-t/2$, and its net profit will be $M(v - t/2 - c) - 2F$.

(ii) Firm I can enter at one end. Then if $tM/2 > F$, firm E will enter at the opposite end. The resulting competition will bring the net profit of $tM/2 - F$ to firm E. On the other hand, if $tM/2 > F$, firm E will not enter at all. Then firm I again a choice: it can either charge a price at which the most distant consumer buys or charge a price at which the consumer does not buy. If firm firm I chooses the first option, it will charge the maximum possible price $v-t$. Firm I may consider to switch to the second option by raising its price and losing some customers. Suppose that it charges some $p > v-t$. Then the demand will be $M(v-p)/t$. Firm I's profits will then be $\pi(p) = (p - c)M(v-p)/t$. Differentiating with respect to $p$, we obtain

$$\pi'(p) = M(v + c - 2p) < M(v + c - 2v + 2t) = M(c + 2t - v) < 0,$$

since by assumption $v > c + 3t$. Therefore, firm I will choose to charge $v-t$, and its net profit will be $M(v - t - c) - F$.

(iii) If firm one does not enter at all, its net profit is zero.

All these cases can be summarized as follows:

If $F < Mt/2$, firm I will never choose not to enter, since it always gets positive profits from entering. If it enters at both ends, it gets $M(v - t/2 - c) - F$, while if it enters at one end, it gets $Mt/2 - F$. Since by assumption $v > c + 3t$, firm I will choose to enter at both ends and deter firm E's entry.

If $F > Mt/2$, firm E's entry is not a threat. Firm I decides whether it wants to be a monopolist with two plants, a monopolist with one plant, or not to enter at all. With two plants firm I will get $M(v - t/2 - c) - 2F$, while with one plant firm I will get $M(v - t - c) - F$. The difference in profits is $Mt/2 - F < 0$, therefore firm I would rather enter with one plant than with two. On the other hand, if $F > M(v - t - c)$, firm I will not enter at all.

We can now summarize how the equilibrium outcome depends on $F$:

If $F < Mt/2$ then firm I enters at both ends, firm E does not enter.

If $Mt/2 < F < M(v - t - c)$ then firm I enters at one end, firm E does not enter.

If $M(v - t - c) < F$ then neither firm enters.

There is a simple intuitive explanation for why firm E never enters in this game. The reason is that whenever firm E could enter and collect a positive profit, firm I could preempt by entering at the same site and collecting at least as high a profit. In general, we can expect firm I to collect strictly higher profits by preemption because then it does not have to compete with itself. This is called the *efficiency effect*. For a more detailed discussion, see Jean Tirole's "The Theory of Industrial Organization", 1988, section 8.6.2.

This effect does not work, however, when firm I can only enter with one plant. Now when $F < Mt/2$, firm I will only able to enter at one end of the city, and firm E will enter at the other end. Preemption becomes infeasible.
