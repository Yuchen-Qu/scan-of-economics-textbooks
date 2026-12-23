---
title: "Chapter 10 Solutions: Competitive Markets"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "233–268"
printed_pages: "10-1—10-36"
transcribed: "2026-12-02"
---

# Chapter 10　Competitive Markets
**10.B.1.**　(a) Suppose that a feasible allocation $(x,y)$ is strongly Pareto efficient, and take any allocation $(x',y')$ for which $u_i(x_i') > u_i(x_i)$ for all $i$. Then, by strong Pareto efficiency of $(x,y)$, $(x',y')$ cannot be feasible. This, $(x,y)$ must also be weakly Pareto efficient.

(b) [First printing errata: omit the assumption of inferiority, it plays no role given that $X_1 = X_2 = \mathbb{R}_+$ for all $i$.]

Suppose that a feasible allocation $(x,y)$ is not strongly Pareto efficient, i.e. that there exists a feasible allocation $(x',y')$ for which $u_i(x_i') \ge u_i(x_i)$ for all $i$, and $u_k(x_k') > u_k(x_k)$ for some $k$. Since $X_1 = \mathbb{R}^L_+$ and preferences are strongly monotone, we must also have $u_k(x_k') > u_k(x_k) \ge u_k(0)$, and therefore $x_k' \ne 0$. Therefore, we must have $x_{ks}' > 0$ for at least one commodity $s$.

Let

$$\begin{aligned} x_{il}'' &= x_{il}' && \text{for } i \ne k,\ l \ne s; \\ x_{is}'' &= x_{is}' + \frac{1}{I-1}\varepsilon && \text{for } i \ne k; \\ x_{kl}'' &= x_{kl}' && \text{for } l \ne s; \\ x_{ks}'' &= x_{ks}' - \varepsilon. \end{aligned}$$

Intuitively, we are redistributing a small amount $\varepsilon$ of commodity $s$ from consumer $k$ to all the other consumers, so that they become better off than under the original allocation $(x,y)$. Observe that as long as $0 < \varepsilon < x_{ks}'$, $(x'', y')$ will be a feasible allocation. By strong monotonicity of preferences, we must have $u_i(x_i'') > u_i(x_i') \ge u_i(x_i)$ for $i \ne k$, for any $\varepsilon > 0$. By continuity of $u_k(\cdot)$, we must have $u_k(x_k'') > u_k(x_k)$ for $\varepsilon > 0$ small enough. Therefore, we can find an $\varepsilon > 0$ small enough such that the corresponding allocation $(x'', y')$ is feasible and makes every consumer strictly better off. Therefore, the original allocation $(x,y)$ is not weakly Pareto efficient. Together with part (a) above, this implies that the notions of strong and weak Pareto efficiency are equivalent.

(c) [First printing errata: omit the assumption of interiority, it plays no role given that $X_1 = X_2 = \mathbb{R}_+$ for all $i$.]

Let $I = 2$, $L = 1$, $X_1 = X_2 = \mathbb{R}_+$, $u_1(x_1) \equiv 0$, $u_2(x_2) = x_2$, $\omega > 0$, $Y = -\mathbb{R}_+$ (no production). Then $(x_1, x_2) = (\omega/2, \omega/2)$ is a weakly Pareto efficient allocation, but it is not strongly Pareto efficient. Since consumer 1's preferences are not strongly monotone, we cannot reallocate utility from consumer 1 to consumer 2 to make every weak Pareto improvement a strong Pareto improvement, as we did in part (b).

**10.B.2.**　Suppose that the allocation $(x_1^*, \dots, x_I^*, y_1^*, \dots, y_J^*)$ and price vector $p^* \in \mathbb{R}^L$ constitute a competitive equilibrium. Then the allocation $(x_1^*, \dots, x_I^*, y_1^*, \dots, y_J^*)$ and price vector $\alpha p^*$ ($\alpha > 0$) also constitute a competitive equilibrium:

(i) Profit maximization:

$y_j^*$ solves $\max_{y_j \in Y_j} p^* \cdot y_j$ $\Longrightarrow$ $y_j^*$ solves $\max_{y_j \in Y_j} \alpha p^* \cdot y_j = \alpha \max_{y_j \in Y_j} p^* \cdot y_j$

(ii) Utility maximization:

Consumer $i$'s new budget constraint is

$$\alpha p^* \cdot x_i \le \alpha p^* \cdot \omega_i + \sum_{j=1}^{J} \theta_{ij} (\alpha p^* \cdot y_j^*) \iff p^* \cdot x_i \le p^* \cdot \omega_i + \sum_{j=1}^{J} \theta_{ij} (p^* \cdot y_j^*),$$

which is consumer $i$'s old budget constraint. Therefore,

$x_i$ solves $\max_{x_i \in X_i} u_i(x_i)$ s.t. the new budget constraint $\iff x_i$ solves $\max_{x_i \in X_i} u_i(x_i)$ s.t. the old budget constraint.

(iii) Market clearing: $\sum_{i=1}^{I} x_{li}^* = \omega_l + \sum_{j=1}^{J} y_{lj}^*$ for each $l = 1, \dots, L$ - does not depend on prices at all.

**10.C.1.**　(a) The consumer solves

$$\max \sum_{l=1}^{L} \log x_l \qquad \text{s.t.} \quad \sum_{l=1}^{L} p_l x_l \le w.$$

The first-order condition for the Lagrangian of this program can be written as $x_l = \lambda/p_l$, $l=1,\dots,L$, where $\lambda > 0$. Substituting in the budget constraint, we find $\lambda = w/L$, therefore the demand function can be written as

$$x_l(p,w) = \frac{w}{L p_l}.$$

The wealth effect is $\partial x_l(p,w)/\partial w = \frac{1}{L p_l}$.

(b) As $L \to \infty$, the wealth effect $\partial x_l(p,w)/\partial w \to 0$.

**10.C.2.**　(a) The consumer solves $\max_{(x,m)} \alpha + \beta \ln x + m$ s.t. $p x + m \le \omega_m$. The first-order condition (assuming interior solution) yields $x(p) = \beta/p$.

The firm solves $\max_{q \ge 0} pq - \sigma q$. The firm's first-order condition (assuming interior solution) is $p = \sigma$.

(b) From the two first-order conditions and the consumer's budget constraint, the competitive equilibrium is $p^* = \sigma$, $x^* = \beta/\sigma$, $m^* = \omega_m - \beta$.

**10.C.3.**　(a) Assuming interior solution, the first-order condition is $c_j'(q_j^*) = \lambda > 0$ for all $j$.

(b) $C'(q) = \sum_{j=1}^{J} c_j'(q_j^*) \, dq_j^*/dq = \sum_{j=1}^{J} \lambda \, dq_j^*/dq = \lambda \, d\left(\sum_{j=1}^{J} q_j^*\right)/dq = \lambda \, dq/dq = \lambda$. Therefore, $C'(q) = c_j'(q_j^*)$ for all $j$.

(c) Each firm $j$ solves $\max_{q_j} pq_j - c_j(q_j)$. The first-order condition (assuming interior solution) is $c_j'(q_j) = p$. If $p = C'(q)$, then we have $c_j'(q_j) = C'(q)$ for every $j$. If $c_j'(\cdot)$ is strictly increasing for all $j$, we must have $q_j = q_j^*(q)$ - the solution to the central authority's program in part (a) for total output $q$. Therefore, $\sum_{j=1}^{J} q_j = \sum_{j=1}^{J} q_j^*(q) = q$. In other words, if the market price is $C'(q)$, then the industry produces $q$. Therefore, $C'(\cdot)$ is the inverse of the industry supply function.

**10.C.4.**　(a) The central authority's problem can be written as

$$\max_{(x_1, \dots, x_I) \ge 0} \sum_{i=1}^{I} \phi_i(x_i) \qquad \text{s.t.} \quad \sum_{i=1}^{I} x_i \le x.$$

Assuming interior solution, the first-order condition is $\phi_i'(x_i^*) = \lambda > 0$ for all $i$.

(b) $\gamma'(x) = \sum_{i=1}^{I} \phi_i'(x_i^*) \, dx_i^*/dx = \sum_{i=1}^{I} \lambda \, dx_i^*/dx = \lambda \, d\left(\sum_{i=1}^{I} x_i^*\right)/dx = \lambda \, dx/dx = \lambda$. Therefore, $\gamma'(x) = \phi_i'(x_i^*)$ for all $i$.

(c) Each consumer solves $\max_{x_i} \phi_i(x_i) - P x_i$. The first-order condition (assuming interior solution) is $\phi_i'(x_i) = P$. If $P = \gamma'(x)$, then we have $\phi_i'(x_i) = \gamma'(x)$ for every $i$. If $\phi_i'(\cdot)$ is strictly decreasing for all $i$, we must have $x_i = x_i^*(x)$ - the solution to the central authority's program in part (a) above for total consumption $x$. Therefore, $\sum_{i=1}^{I} x_i = \sum_{i=1}^{I} x_i^*(x) = x$. In other words, if the market price is $\gamma'(x)$, then the aggregate demand is $x$. Therefore, $\gamma'(\cdot)$ is the inverse of the aggregate demand function.

**10.C.5.**　The system of equations (10.C.4)-(10.C.6) here takes the following form:
$$\begin{aligned} \phi_i'(x_i^*) &= p^* + t, & i &= 1, \dots, I, \\ c_j'(q_j^*) &= p^*, & j &= 1, \dots, J, \\ \sum_{i=1}^{I} x_i^* &= \sum_{j=1}^{J} q_j^*. \end{aligned}$$

These equations describe the equilibrium $(x^*, q^*, p^*)$ as an implicit function of $t$. Differentiating with respect to $t$, we get
$$\begin{aligned} \phi_i''(x_i^*) \, x_i^{*\prime}(t) &= p^{*\prime}(t) + 1, & i &= 1, \dots, I, \\ c_j''(q_j^*) \, q_j^{*\prime}(t) &= p^{*\prime}(t), & j &= 1, \dots, J, \\ \sum_{i=1}^{I} x_i^{*\prime}(t) &= \sum_{j=1}^{J} q_j^{*\prime}(t). \end{aligned}$$

This system of linear equations should be solved for $(x_i^{*\prime}(t), q_j^{*\prime}(t), p^{*\prime}(t))$. This can be easily done, for e:ample, by expressing $dx_i^*/dt$ and $dq_j^*/dt$ from the first two sets of equations and substituting into the third equation. We obtain
$$(p^{*\prime}(t) + 1) \sum_{i=1}^{I} [\phi_i''(x_i^*)]^{-1} = p^{*\prime}(t) \sum_{j=1}^{J} [c_j''(q_j^*)]^{-1}.$$

From here we can express $p^{*\prime}(t)$:
$$p^{*\prime}(t) = \frac{\sum_{i=1}^{I} [\phi_i''(x_i^*)]^{-1}}{\sum_{i=1}^{I} [\phi_i''(x_i^*)]^{-1} - \sum_{j=1}^{J} [c_j''(q_j^*)]^{-1}}.$$

Compare to the expression on page 324 of the textbook.

**10.C.6.**　(a) If the specific tax $t$ is levied on the consumer, then he pays $p + t$ for every unit of the good, and the demand at market price $p$ becomes $x(p + t)$. The equilibrium market price $p^C$ is determined from equalizing demand and supply:
$$x(p^C + t) = q(p^C).$$

On the other hand, if the specific tax $t$ is levied on the producer, then he collects $p - t$ from every unit of the good sold, and the supply at market price $p$ becomes $q(p - t)$. The equilibrium market price $p^P$ is determined from equalizing demand and supply:
$$x(p^P) = q(p^P - t).$$

It is easy to see that $p$ solves the first equation if and only if $p + t$ solves the second one. Therefore, $p^P = p^C + t$, which is the ultimate cost of the good to consumers in both cases. The amount purchased in both cases is
$$x(p^P) = x(p^C + t).$$

(b) If the ad valorem tax $\tau$ is levied on the consumer, then he pays $(1+\tau)p$ for every unit of the good, and the demand at market price $p$ becomes $x((1+\tau)p)$. The equilibrium market price $p^C$ is determined from equalizing demand and supply:
$$x((1+\tau)p^C) = q(p^C). \qquad (1)$$

On the other hand, if the ad valorem tax $\tau$ is levied on the producer, collects $(1-\tau)p$ from then he pays $(1+\tau)p$ for every unit of the good sold, and the supply at market price $p$ becomes $q((1-\tau)p)$. The equilibrium market price $p^P$ is determined from equalizing demand and supply:
$$x(p^P) = q((1-\tau)p^P). \qquad (2)$$

Consider the excess demand function for this case:
$$z(p) = x(p) - q((1-\tau)p).$$

Since $x(\cdot)$ is non-increasing and $q(\cdot)$ is non-decreasing, $z(p)$ must be non-increasing. From (1) we have
$$\begin{aligned} z((1+\tau)p^C) &= x((1+\tau)p^C) - q((1-\tau)((1+\tau)p^C)) = \\ &= x((1+\tau)p^C) - q((1-\tau^2)p^C) \ge \\ &\ge x((1+\tau)p^C) - q(p^C) = 0, \end{aligned}$$
taking into account that $q(\cdot)$ is non-decreasing and using (1).

Therefore, $z((1+\tau)p^C) \ge 0$ and $z(p^P) = 0$. Since $z(\cdot)$ is non-increasing, this implies that $(1+\tau)p^C \le p^P$. In words, levying the ad valorem tax on consumers leads to a lower cost on consumers than levying the same tax on producers. (In the same way it can be shown that levying the ad valorem tax on consumers leads to a higher price for producers than levying the same tax to producers).

If $q(\cdot)$ is strictly increasing, the argument can be strengthened to obtain the strict inequality: $(1+\tau)p^C < p^P$. On the other hand, when the supply is perfectly inelastic, i.e. $q(p) = \bar{q} = \mathrm{const}$, then (1) and (2) combined yield $x((1+\tau)p^C) = \bar{q} = x(p^P)$, and therefore $p^P = (1+\tau)p^C$. Here both taxes result in the same cost to consumers. However, the producers still bear a higher burden when the tax is levied directly on them: $(1-\tau)p^P = (1-\tau)(1+\tau)p^C < p^C$. Therefore, the two taxes are still not fully equivalent.

The intuition behind these results is simple: with a tax, there is always a wedge between the "consumer price" and the "producer price". Levying an ad valorem tax on the producer price, therefore, results in a higher tax burden (and a higher tax revenue) than levying the same percentage tax no the lower consumer price.

**10.C.7.**　To compute the price received by producers, we can use equation (10.C.8) in the textbook:
$$\begin{aligned} p_*'(0) &= -\frac{x'(p_*)}{x'(p_*) - q'(p_*)} = -\frac{A\varepsilon p_*^{\varepsilon-1}}{A\varepsilon p_*^{\varepsilon-1} - \alpha\gamma p_*^{\gamma-1}} \\ &= -\frac{A\varepsilon p_*^{\varepsilon}}{A\varepsilon p_*^{\varepsilon} - \alpha\gamma p_*^{\gamma}} = -\frac{\varepsilon x(p_*)}{\varepsilon x(p_*) - \gamma q(p_*)} = -\frac{\varepsilon}{\varepsilon - \gamma}. \end{aligned}$$

(We have multiplied both the numerator and the denominator by $p_*$ and used the fact that $p_*$ is an equilibrium price, therefore $x(p_*) = q(p_*)$.) The price paid by consumers is $p_* + t$, and its derivative with respect to $t$ at $t = 0$ is
$$p_*'(0) + 1 = -\frac{\varepsilon}{\varepsilon - \gamma} + 1 = -\frac{\gamma}{\varepsilon - \gamma}.$$

From these expressions we can see that when $\gamma = 0$ (supply is perfectly inelastic) or $\varepsilon \to -\infty$ (demand is perfectly elastic), the price paid by consumers is unchanged, and the price received by producers decreases by the amount of the tax. On the other hand, when $\varepsilon = 0$ (demand is perfectly inelastic) or $\gamma \to \infty$ (supply is perfectly elastic), the price received by producers is unchanged and the price paid by consumers increases by the amount of the tax.

Computing the elasticity of the equilibrium price with respect to changes in $k = 1+\tau$ is left as an exercise.

**10.C.8.**　(a) Each firm's profit can be written as
$$\pi(q, \alpha) = p(\alpha)\, q - c(q, \alpha).$$

The first-order condition of the firm's profit-maximization problem can be written as
$$p(\alpha) = c_q(q, \alpha). \qquad (FOC)$$

Denoting the solution of the firms' problem by $q_*(\alpha)$, we can write the firms' reduced-form profits $\pi_*(\alpha) = \pi(q_*(\alpha), \alpha)$.

Using the Envelope Theorem (in simple words, taking into account that $\partial \pi(q,\alpha)/\partial q = 0$ at $q = q_*(\alpha)$), we can write
$$\pi_*'(\alpha) = \partial \pi(q_*(\alpha), \alpha)/\partial \alpha = p'(\alpha)\, q_*(\alpha) - c_\alpha(q_*(\alpha), \alpha). \qquad (*)$$

By assumption $c_\alpha(\cdot) \le 0$, and it is the first term, $p'(\alpha)\, q_*(\alpha)$, which may present problems.

To determine how the market clearing price depends on $\alpha$, consider the following system of two equations:
$$\begin{aligned} p'(\alpha) &= c_{qq}(q_*(\alpha), \alpha)\, q_*'(\alpha) + c_{q\alpha}(q_*(\alpha), \alpha), \\ x'(p(\alpha))\, p'(\alpha) &= J q_*'(\alpha). \end{aligned}$$

The first equation is obtained by differentiating (FOC), the second by differentiating the market clearing condition $x(p(\alpha)) = J q_*(\alpha)$ (both with respect to $\alpha$). Eliminating $q_*'(\alpha)$ from the system, we can solve for $p'(\alpha)$:
$$p'(\alpha) = c_{q\alpha}/(1 - J^{-1} c_{qq} x'(p(\alpha)))$$

(for convenience we have omitted arguments in the derivatives of $c(\cdot)$). Now we can rewrite (*) as
$$\pi_*'(\alpha) = c_{q\alpha}\, q_*(\alpha)/(1 - J^{-1} c_{qq} x'(p(\alpha))) - c_\alpha.$$

(b) The last expression can be rewritten as
$$\pi_*'(\alpha) = [c_{q\alpha}\, q_*(\alpha) - c_\alpha + c_\alpha\, J^{-1} c_{qq} x'(p(\alpha))]/[1 - J^{-1} c_{qq} x'(p(\alpha))].$$

Remember that by assumption $c_{qq} > 0$ (costs are strictly convex in $q$), and $x' \le 0$. Therefore, the denominator of the fraction is always positive, and
$$\mathrm{sign}\, \pi_*'(\alpha) = \mathrm{sign}\, [c_{q\alpha}\, q_*(\alpha) - c_\alpha + c_\alpha\, J^{-1} c_{qq} x'(p(\alpha))]. \qquad (**)$$

Since by assumption $c_\alpha > 0$, $c_{qq} > 0$, and $x' \le 0$, the last term must be non-positive, and
$$\begin{aligned} \mathrm{sign}\, \pi_*'(\alpha) &\le \mathrm{sign}\, [c_{q\alpha}\, q_*(\alpha) - c_\alpha] = \\ &= \mathrm{sign}\, \partial/\partial q\, [c_\alpha(q,\alpha)/q] \text{ at } q = q_*(\alpha). \end{aligned}$$

Thus, in order for profits to be increasing in $\alpha$ for any demand function, is sufficient to have $\partial/\partial q\, [c_\alpha(q,\alpha)/q] \le 0$ at $q = q_*(\alpha)$.

On the other hand, if this condition is not satisfied, we can take a demand function with $|x'(p(\alpha))|$ sufficiently small. For such a demand function, the last term in the right-hand side of (**) will be very small, and we will have
$$\mathrm{sign}\, \pi_*'(\alpha) = \mathrm{sign}\, [c_{q\alpha}\, q_*(\alpha) - c_\alpha] > 0,$$
i.e. profits increase in $\alpha$.

(c) If $\alpha$ is the price of factor input $k$, then by Shepard's lemma (Proposition 5.C.2 (vi)) $c_\alpha$ is the conditional demand for factor $k$. Then the condition $c_{q\alpha} \le 0$ means that the conditional demand for $k$ is non-increasing in output. i.e. that $k$ is an inferior factor.

**10.C.9.**　The first-order condition of the firms' profit-maximization problem can be written as $p(w) = c_q(w, q)$. The market clearing condition can be written as $x(p(w)) = J q_*(w)$. Differentiating both equations with respect to $w$, we obtain the following system of two equations:
$$\begin{aligned} p'(w) &= c_{qq}(w, q_*(w))\, q_*'(w) + c_{qw}(w, q_*(w)), \\ x'(p(w))\, p'(w) &= J q_*'(w). \end{aligned}$$

Eliminating $q_*'(w)$ from the system, we can solve for $p'(w)$:
$$p'(w) = c_{qw}/(1 - J^{-1} c_{qq} x'(p(w)))$$

(for convenience we have omitted arguments in the derivatives of $c(\cdot)$).

Observe that the second-order condition for the firms' profit-maximization problem is $c_{qq} \ge 0$, and that in a partial equilibrium context we must have $x' \le 0$. It is then clear from the last expression for $p'(w)$ that the sign of $p'(w)$ coincides with the sign of $c_{qw}$.

If $w$ is the price of factor input $k$, then by Shepard's lemma (Proposition 5.C.2 (vi)) $c_q$ is the conditional demand for factor $k$. Then the condition $c_{wq} \le 0$ means that the conditional demand for $k$ is non-increasing in output. i.e. that $k$ is an inferior factor. Therefore, $p'(w) \le 0$ if and only if $k$ is an inferior factor.

**10.C.10.**　The first-order condition for the firms' profit-maximization problem can be written as $p = c'(q)$. The market clearing condition can be written as $x(p) = Jq$. Substituting the functional forms for $c'(\cdot)$ and $x(\cdot)$, we obtain the following system of equations:
$$\begin{aligned} p &= \beta q^{\eta}, \\ \alpha p^{\varepsilon} &= J q. \end{aligned}$$

Taking logs on both sides, we obtain a system of linear equations in $\log p$ and $\log q$. The solution of this system is
$$\begin{aligned} \log p &= (\log \beta + \eta \log \alpha - \eta \log J)/(1 - \varepsilon\eta), \\ \log q &= (\varepsilon \log \beta + \log \alpha - \log J)/(1 - \varepsilon\eta). \end{aligned}$$

From here we can compute the elasticities:
$$\begin{aligned} \partial \log p/\partial \log \alpha &= \eta/(1 - \varepsilon\eta), \\ \partial \log p/\partial \log \beta &= 1/(1 - \varepsilon\eta) \\ \partial \log q/\partial \log \alpha &= 1/(1 - \varepsilon\eta), \\ \partial \log q/\partial \log \beta &= \varepsilon/(1 - \varepsilon\eta). \end{aligned}$$

We see that increasing the elasticity of demand $|\varepsilon|$ reduces the sensitivity of $p$ and $q$ to shifts in $\alpha$, reduces the sensitivity of $p$ to shifts in $\beta$, but increases the sensitivity of $q$ to shifts in $\beta$. Similarly, increasing the inverse elasticity of supply $\eta$ reduces the sensitivity of $p$ and $q$ to shifts in $\beta$, reduces the sensitivity of $q$ to shifts in $\alpha$, but increases the sensitivity of $p$ to shifts in $\alpha$.

**10.C.11.**　Let us start with a situation where both firms' parameters are equal to $\alpha$, and then increase $\alpha_1$ and reduce $\alpha_2$ marginally in such a way that the competitive equilibrium price does not change.

Firm's $j$'s profit can be written as
$$\pi(q, \alpha_j) = pq - c(q, \alpha_j).$$

The first-order condition of the firm's profit-maximization problem can be written as
$$p(\alpha_j) = c_1(q, \alpha_j). \qquad (FOC)$$

Denoting the solution of the firms' problem by $q_*(\alpha)$, we can write the firms' reduced-form profits $\pi_*(\alpha_j) = \pi(q_*(\alpha_j), \alpha_j)$.

Using the Envelope Theorem (in simple words, taking into account that $\partial \pi(q, \alpha_j)/\partial q = 0$ at $q = q_*(\alpha_j)$), we can write
$$\pi_*'(\alpha_j) = \partial \pi(q_*(\alpha_j), \alpha_j)/\partial \alpha_j = c_2(q_*(\alpha_j), \alpha_j).$$

If $\alpha_1 - \alpha_2 = \Delta\alpha$, then
$$\pi_*(\alpha_1) - \pi_*(\alpha_2) \approx \pi_*'(\alpha)\, \Delta\alpha = c_2(q_*(\alpha), \alpha)\, \Delta\alpha.$$

**10.D.1.**　(i) Suppose in negation that $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ are both solutions to (10.D.2), and that $x_k \ne x_k'$ for some $k$. Take
$$x_i'' = 1/2\, x_i + 1/2\, x_i' \text{ for every } i = 1, \dots, I,$$
$$q_j'' = 1/2\, q_j + 1/2\, q_j' \text{ for every } j = 1, \dots, J.$$

Clearly, $(x_1'', \dots, x_I'', q_1'', \dots, q_J'')$ satisfies the constraint in (10.D.2), since both $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ do. As cost functions are convex, we must have
$$c_j(q_j'') \le 1/2\, c_j(q_j) + 1/2\, c_j(q_j') \text{ for every } j = 1, \dots, J.$$

As utility unctions $\phi_i$'s are strictly convex, we must have
$$\phi_i(x_i'') \ge 1/2\, \phi_i(x_i) + 1/2\, \phi_i(x_i') \text{ for every } i \ne k, \text{ and }$$
$$\phi_k(x_k'') > 1/2\, \phi_k(x_k) + 1/2\, \phi_k(x_k').$$

Adding up all the inequalities, we obtain
$$\begin{aligned} \sum_{i=1}^{I} \phi_i(x_i'') - \sum_{j=1}^{J} c_j(q_j'') &> 1/2\left[\sum_{i=1}^{I} \phi_i(x_i') - \sum_{j=1}^{J} c_j(q_j')\right] + \\ &+ 1/2\left[\sum_{i=1}^{I} \phi_i(x_i) - \sum_{j=1}^{J} c_j(q_j)\right], \end{aligned}$$

which contradicts the assumption that $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ are both solutions to (10.D.2).

Therefore, individual consumption levels $x_i$'s at a solution to (10.D.2) are uniquely determined.

(ii) The optimal aggregate production level is $\sum_{j=1}^{J} q_j = \sum_{i=1}^{I} x_i$, and it is uniquely determines since all the $x_i$'s are uniquely determined.

(iii) Now suppose that the cost functions $c_j(\cdot)$ are strictly convex. Suppose in negation that $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ are both solutions to (10.D.2), and that $q_k \ne q_k'$ for some $k$. Take
$$x_i'' = 1/2\, x_i + 1/2\, x_i' \text{ for every } i = 1, \dots, I,$$
$$q_j'' = 1/2\, q_j + 1/2\, q_j' \text{ for every } j = 1, \dots, J.$$

Clearly, $(x_1'', \dots, x_I'', q_1'', \dots, q_J'')$ satisfies the constraint in (10.D.2), since both $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ do. As cost functions are strictly convex, we must have
$$c_j(q_j'') \le 1/2\, c_j(q_j) + 1/2\, c_j(q_j') \text{ for every } j \ne k, \text{ and }$$
$$c_k(q_k'') < 1/2\, c_k(q_k) + 1/2\, c_k(q_k').$$

As utility unctions $\phi_i$'s are convex, we must have
$$\phi_i(x_i'') \ge 1/2\, \phi_i(x_i) + 1/2\, \phi_i(x_i') \text{ for every } i = 1, \dots, I.$$

Adding up all the inequalities, we obtain
$$\begin{aligned} \sum_{i=1}^{I} \phi_i(x_i'') - \sum_{j=1}^{J} c_j(q_j'') &> 1/2\left[\sum_{i=1}^{I} \phi_i(x_i') - \sum_{j=1}^{J} c_j(q_j')\right] + \\ &+ 1/2\left[\sum_{i=1}^{I} \phi_i(x_i) - \sum_{j=1}^{J} c_j(q_j)\right], \end{aligned}$$

which contradicts the assumption that $(x_1, \dots, x_I, q_1, \dots, q_J)$ and $(x_1', \dots, x_I', q_1', \dots, q_J')$ are both solutions to (10.D.2).

Therefore, individual production levels $q_j$'s at a solution to (10.D.2) are uniquely determined.

**10.D.2.**　The program (10.D.2) for the economy in Exercise 10.C.2 can be written as follows:
$$\max_{x\ge0}\ \phi(x) - c(x) + \omega_m = \alpha + \beta \ln x - \sigma x + \omega_m$$

The first-order condition yields $x^* = \beta/\sigma$. This is the same consumption (and production) level as that obtained in Exercise 10.C.2.

**10.D.3.**　(i) Suppose in negation that $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$ is a solution to (10.D.6), but not a Pareto optimal allocation. This means that there is an allocation $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ which is feasible (i.e. satisfies (2l), (2m), (3)), such that
$$m_i' + \phi_i(x_i') \ge m_i^* + \phi_i(x_i^*) \text{ for all } i = 1, \dots, I, \text{ and }$$
$$m_k' + \phi_k(x_k') > m_k^* + \phi_k(x_k^*) \text{ for some } k.$$

If $k = 1$, this means that the allocation $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ satisfies all the constraints in (10.D.6) and yields a higher value of the objective function than $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$, which contradicts the assumption that the latter allocation is a solution to (10.D.6).

Suppose, therefore, that $k > 1$. Let $\Delta = \{m_k' + \phi_k(x_k')\} - \{m_k^* + \phi_k(x_k^*)\}$. Take an allocation $\{x_i'', m_i''\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ which has some numeraire redistributed from consumer $k$ to consumer $1$:
$$m_1'' = m_1' + \Delta,$$
$$m_k'' = m_k' - \Delta,$$
and which otherwise coincides with the allocation $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$.

It is easy to see that the new allocation $\{x_i'', m_i''\}_{i=1}^{I}, \{z_j'', q_j''\}_{j=1}^{J}$ satisfies all the constraints in (10.D.6) and yields a higher value of the objective function than $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$, which contradicts the assumption that the latter allocation is a solution to (10.D.6).

(ii) Let $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$ be a Pareto optimal allocation and let $\bar{u}_i = m_i^* + \phi_i(x_i^*)$ for $i = 2, \dots, I$. We will prove that $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$ solves the program (10.D.6) with these utility levels.

First of all, it easy to see that $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$ satisfies all the constraints in (10.D.6). Suppose in negation that $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$ does not solve the program, i.e. that there is an allocation $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ which satisfies all the constraint and yields a higher value of the objective function. Since $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ satisfies (2l), (2m), (3), it is feasible. The constraint (1) implies that
$$m_i' + \phi_i(x_i') \ge m_i^* + \phi_i(x_i^*) \text{ for every } i = 1, \dots, I.$$

Since $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ yields a higher value of the objective function, we have
$$m_1' + \phi_1(x_1') > m_1^* + \phi_1(x_1^*).$$

Therefore, $\{x_i', m_i'\}_{i=1}^{I}, \{z_j', q_j'\}_{j=1}^{J}$ is a Pareto improvement over $\{x_i^*, m_i^*\}_{i=1}^{I}, \{z_j^*, q_j^*\}_{j=1}^{J}$, which contradicts the assumption that the latter allocation is Pareto optimal.

**10.D.4.**　The Lagrangian for he program (10.D.6) can be written as
$$L = m_1 + \phi_1(x_1) + \sum_{i=2}^{I} \alpha_i x_i + \sum_{j=1}^{J} \beta_j q_j + \sum_{i=2}^{I} \gamma_i \{m_i + \phi_i(x_i) - \bar{u}_i\} - \mu\left[\sum_{i=1}^{I} x_i - \sum_{j=1}^{J} q_j\right] - \nu\left[\sum_{i=1}^{I} m_i + \sum_{j=1}^{J} z_j - \omega_m\right] + \sum_{j=1}^{J} \kappa_j\{z_j - c_j(q_j)\},$$

where $\alpha_i$, $\beta_j$, $\mu$, $\nu$, $\kappa_j$, $\gamma_i$ are non-negative Lagrange multipliers.

The first-order conditions with respect to original variables are:
$$\partial L/\partial m_1 = 1 - \nu = 0 \Rightarrow \nu = 1;$$
$$\partial L/\partial m_i = \gamma_i - \nu = 0 \text{ for } i \ge 2 \Rightarrow \gamma_i = \nu \text{ for all } i \ge 2.$$
$$\partial L/\partial z_j = -\nu + \kappa_j = 0 \Rightarrow \kappa_j = \nu = 1 \text{ for all } j;$$
$$\partial L/\partial x_i = \alpha_i + \phi_i'(x_i) - \mu = 0 \text{ for all } i; \qquad (*)$$
$$\partial L/\partial q_j = \beta_j + \mu - \kappa_j c_j'(q_j) = \beta_j + \mu - c_j'(q_j) = 0 \text{ for all } j. \qquad (**)$$

Besides, there are first-order conditions with respect to dual variables and complementary slackness conditions. Complementary slackness conditions say that $\alpha_i x_i = 0$ for all $i$ and $\beta_j q_j = 0$ for all $j$. Using this, (*) and (**) become equivalent to conditions (10.D.3) and (10.D.4) in the textbook respectively. The first-order condition with respect to $\mu$ yields condition (10.D.5) in the textbook. The remaining conditions serve to pin dow the variables $m_i$ and $z_j$, which are not present in program (10.D.2).

**10.E.1.**　(a) To determine how the domestic market price $p$ depends on the tariff $\tau$, observe that the demand $x(p)$, the domestic supply is $J_d q_d(p)$, and the foreign supply is $J_f q_f(p - \tau)$, where $q_d(\cdot)$ and $q_f(\cdot)$ are the supply functions of the domestic and foreign firms correspondingly. The market clearing condition can then be written as $x(p) = J_d q_d(p) + J_f q_f(p - \tau)$. Differentiating this condition with respect to $\tau$ and solving for $p'(\tau)$, we obtain
$$p'(\tau)|_{\tau=0} = \frac{J_f q_f'(p)}{J_d q_d'(p) + J_f q_f'(p) - x'(p)}. \qquad (*)$$

As $c_f'(\cdot)$ are strictly convex, we have $c_f''(\cdot) > 0$, and therefore $q_f'(\cdot) < \infty$. The expression (*) then implies $p'(\tau) < 1$.

Domestic welfare is the sum of consumer surplus, domestic profits, and tax revenue (which can be, for example, distributed lump-sum to domestic consumers):
$$DW(\tau) = CS(p(\tau)) + J_d \pi_d(p(\tau)) + \tau J_f q_f(p(\tau) - \tau).$$

We will differentiate this expression at $\tau = 0$, taking into account that $CS'(p) = -x(p)$ (Roy's identity) and $\pi_d'(p) = q_d(p)$ (Hotelling's lemma):
$$\begin{aligned} DW'(\tau)|_{\tau=0} &= -x(p)p'(0) + J_d q_d(p)p'(0) + J_f q_f(p) = \\ &= [-x(p) + J_d q_d(p)]p'(0) + J_f q_f(p) = \\ &= -J_f q_f(p)\, p'(0) + J_f q_f(p) = \\ &= J_f q_f(p)\,[1 - p'(0)]. \end{aligned}$$

Since we have established that $p'(0) < 1$, we have $DW'(0) > 0$. i.e. the imposition of a small tariff raises domestic welfare.

(b) Now we have $c_f''(\cdot) = 0$, and therefore $q_f'(\cdot) = \infty$. From (*) we see that $p'(\tau) = 1$, and from the result of part (a) above,
$$DW'(0) = J_f q_f(p)\,[1 - p'(0)] = 0.$$

Thus, there is no first-order effect on domestic welfare from a small tariff, and we need to look at the second derivative to determine how domestic welfare is affected by a small tariff.

However, instead of computing the second derivative of $DW(\tau)$, one can answer the question with a simple observation. Observe that since foreign firms produce at constant returns to scale, they always have zero profits, and domestic welfare equals total welfare. Imposition of a tariff distorts the global economy away from the competitive equilibrium, and therefore lowers total welfare, which is equal to domestic welfare.

**10.E.2.**　Substitute $s = x(p)$:
$$\begin{aligned} CS(\hat{p}) &= \int_0^{x(\hat{p})} \{P(s) - \hat{p}\}\, ds = \int_{P(0)}^{P(x(\hat{p}))} [P(x(p)) - \hat{p}]\, dx(p) = \\ &= \int_{\infty}^{\hat{p}} [p - \hat{p}]\, dx(p) = [p - \hat{p}]\, x(p)\Big|_{\infty}^{\hat{p}} - \int_{\infty}^{\hat{p}} x(p)\, dp = \int_{\hat{p}}^{\infty} x(p)\, dp. \end{aligned}$$

(The second line carries out integration by parts.)

**10.E.3.**　(a) *[First printing errata: The first sentence should read: "Show that if $t_1' = 0$ and $t_l' = t_l c_l + t_l$ for all $l \ne 1$, then tax vector $t'$ raises the same amount of good $1$ as does tax vector $t$." ]*

Given constant returns to scale, in equilibrium a firm should receive $c_l$ units of numeraire for each unit of good $l$. Under the tax vector $t$, a consumer pays $c_l$ units of numeraire directly to the firm for each unit of good $l$. For this transaction, the consumer has to pay the government $t_l$ units of numeraire as a tax on good $l$, plus $c_l t_l$ units of numeraire as a tax on his transfer of numeraire to the firm. Thus, the total tax consumers pay on each unit of good $l$ is $t_l c_l + t_l$. This is the same amount as under the tax vector $t'$, and we know that $t_1' = 0$. Therefore, for each tax scheme there is an equivalent tax scheme which leaves numeraire untaxed.

(b) The government's problem is
$$\begin{aligned} \max_{(t_2, \dots, t_L)}\ & \sum_{l=2}^{L} CS_l(c_l + t_l) \\ \text{s.t.}\ & \sum_{l=2}^{L} t_l x_l(c_l + t_l) \ge R, \end{aligned}$$

where $x_l(p_l)$ is consumer demand in market $l$, and $CS_l(p_l)$ is consumer surplus in market $l$ given price $p_l$. The Lagrangian of this program is
$$L = \sum_{l=2}^{L} CS_l(c_l + t_l) + \lambda\left[\sum_{l=2}^{L} t_l x_l(c_l + t_l) - R\right],$$

where $\lambda \ge 0$ is the Lagrange multiplier with the constraint. Differentiating with respect to $t_l$ and using Roy's identity ($CS_l'(p_l) = -x_l(p_l)$), we obtain the following first-order condition:
$$-x_l(p_l) + \lambda\, [t_l x_l'(p_l) + x_l(p_l)] = 0$$

(for brevity we have substituted $p_l = c_l + t_l$). From here we can express $t_l$:
$$t_l = (1-\lambda)/\lambda\, x_l(p_l)/x_l'(p_l).$$

Denoting the elasticity of demand for good $l$ by $\varepsilon_l = p_l x_l'(p_l)/x_l(p_l)$, the last expression can be rewritten as
$$t_l/p_l = (1-\lambda)/\lambda\, 1/\varepsilon_l.$$

This result is known as the *inverse elasticity rule*: optimal rates of taxation are inversely proportional to demand elasticities.

(c) From the inverse elasticity rule, optimal tax rates on two goods should be equal if demand elasticities for the two goods are equal; and markets with less elastic demands should be taxed more heavily than markets with more elastic demands.

Using the argument in part (a), if $t = (t_1, 0, \dots, 0)$ is a tax scheme which taxes only numeraire, then $t' = (0, t_1 c_2, \dots, t_1 c_L)$ is an equivalent tax scheme leaving numeraire untaxed. Such a scheme sets equal tax rates on all (non-numeraire) goods, which is only optimal when all markets have equally elastic demands.

**10.F.1.**　(i) Suppose that $p > c'(0)$. Using Taylor expansion of $c(q)$ near zero, for a small $\varepsilon > 0$ we have $c(\varepsilon) = c(0) + c'(0)\varepsilon + o(\varepsilon) = c'(0)\varepsilon + o(\varepsilon)$. Therefore,
$$\pi(p) = \max_{q\ge0}\ pq - c(q) \ge p\varepsilon - \{c'(0)\varepsilon + o(\varepsilon)\} = \{p - c'(0)\}\varepsilon + o(\varepsilon) > 0$$
for $\varepsilon > 0$ sufficiently small.

(ii) Suppose that $p \le c'(0)$. Since $c(\cdot)$ is convex, we have
$$c(\varepsilon) \le \varepsilon/q\, c(q) + (1 - \varepsilon/q)\, c(0) = \varepsilon/q\, c(q)$$
for every $\varepsilon, q > 0$. Therefore,
$$c(q)/q \ge c(\varepsilon)/\varepsilon \to c'(0) \text{ as } \varepsilon \to 0,$$
and consequently $c(q) \ge c'(0)q$ for all $q \ge 0$. But then profits at any output $q$ can be bounded:
$$pq - c(q) \le pq - c'(0)q = [p - c'(0)]q \le 0.$$

Therefore, $\pi(p) = \max_{q\ge0}\ pq - c(q) \le 0$.

**10.F.2.**　(a)

(i) Profit maximization $\Rightarrow p = c'(q) = \alpha + 2\beta q$.

(ii) Market clearing $\Rightarrow A - Bp = Jq$.

(iii) Free entry $\Rightarrow pq - c(q) = pq - K - \alpha q - \beta q^2 = 0$.

The solution to this system of equations is
$$\begin{aligned} q^* &= \sqrt{K/\beta}, \\ p^* &= \alpha + 2\sqrt{K\beta}, \\ J^* &= (A - \alpha B)\sqrt{\beta/K} - 2\alpha\beta. \end{aligned}$$

Aggregate output is $Q^* = J^*q^* = A - \alpha B - 2\alpha\beta\sqrt{K/\beta}$.

$p^*$ and $q^*$ are independent of $A$. This is not surprising, because $p^*$ and $q^*$ are entirely determined by technological parameters — $q^*$ is the optimal scale of production, and $p^*$ is the minimum average cost. $J^*$ and $Q^*$ are increasing in $A$.

(b) In the short run the number of firms $J^*$ is fixed, $p$ and $q$ are determined by profit maximization (i) and market clearing (ii). Since we are interested in market responses to short-run changes in demand, we can differentiate (i) and (ii) treating $p$ and $q$ as functions of $A$:
$$p'(A) = 2\beta q'(A),$$
$$1 - Bp'(A) = J^*q'(A).$$

We can now solve for $p'(A)$ and $q'(A)$:
$$p'(A) = 1/(J^* + 2\beta),$$
$$q'(A) = 2\beta/(J^* + 2\beta).$$

As $A$ increases, $J^* = (A - \alpha B)\sqrt{\beta/K} - 2\alpha\beta$ increases, and $p'(A)$ and $q'(A)$ fall. When $A \to \infty$, $J^* = (A - \alpha B)\sqrt{\beta/K} - 2\alpha\beta \to \infty$, and $p'(A) \to 0$. The intuition is simple: in a large market the equilibrium number of firms is large, each firm's production needs to change only slightly to accommodate a short-run shift in demand, and the market price becomes insensitive to short-run demand shifts.

**10.F.3.**　*[First printing errata: You need to assume that taxes are small, which is necessary for a definite comparison. Also, the condition $\phi''(\cdot) < 0$ in the third line of the exercise should instead be $\phi''(\cdot) > 0$.]* Let $p^*$, $q^*$, and $J^*$ denote respectively the market price, each firm's production, and the number of producing firms at the initial equilibrium. These variables should satisfy conditions (i)-(iii) on p.335 in the textbook.

Introduction of an ad valorem tax $\tau$ can be represented by replacing the demand function $x(p)$ with $x(p(1+\tau))$. This change leaves conditions (i) and (iii) intact. Therefore, the new long-run market price and firm output have to satisfy (i) and (iii), and thus have to coincide with $p^*$ and $q^*$. The new long-run equilibrium number of firms $\hat J$ is determined from the modified (ii):
$$x(p^*(1+\tau)) = \hat J q^*$$

Differentiating this expression with respect to $\tau$ and substituting $\tau = 0$, we obtain
$$\hat J'(0) = p^*x'(p^*)/q^* \tag{1}$$

The resulting tax revenue is $\hat R(\tau) = \tau p^*q^*\hat J$. The second-order Taylor expansion of this function around $\tau = 0$ can be computed as
$$\begin{aligned} \hat R(\tau) &\approx \hat R'(0)\,\tau + \hat R''(0)\,\tau^2/2 = \\ &= p^*q^*\{(\tau\hat J'(\tau) + \hat J(\tau))|_{\tau=0}\,\tau + (\tau\hat J''(\tau) + 2\hat J'(\tau))|_{\tau=0}\,\tau^2/2\} = \\ &= p^*q^*\hat J\tau + p^*q^*\hat J'(\tau)\tau^2 \tag{2}\end{aligned}$$

Introduction of a per firm tax $T$, on the other hand, modifies the free entry condition (iii), so that now it can be written as $p^0q^0 - c(q^0) - T = 0$. The profit maximization condition (i) yields $p^0 = c'(q^0)$. Combining with the previous equation and substituting our cost function we can write
$$\phi'(q^0) = (\phi(q^0) + K + T)/q^0.$$

This equation determines $q^0$. Differentiating it with respect to $T$, we obtain
$$q^{0\prime}(T) = (\phi''(q^0)q^0)^{-1}.$$

The number of firms $J^0$ can be determined from (ii) and the profit maximization condition:
$$x(\phi'(q^0)) = J^0q^0.$$

Differentiating this equation with respect to $T$ and evaluating at $T = 0$, we obtain
$$\begin{aligned} J^{0\prime}(0) &= \{x'(\phi'(q^0))\phi''(q^0) - J^0\}\,q^{0\prime}(T)/q^0\big|_{T=0} \\ &= \{x'(p^*)\phi''(q^*) - J^*\}/(\phi''(q^*)q^{*2}). \tag{3}\end{aligned}$$

The tax revenue from the per firm tax is $R^0(T) = TJ^0(T)$. The second-order Taylor expansion of this function around $T = 0$ can be computed as
$$\begin{aligned} R^0(T) &\approx R^{0\prime}(0)T + R^{0\prime\prime}(0)T^2/2 = \\ &= (TJ^{0\prime}(T) + J^0(T))|_{T=0}T + (TJ^{0\prime\prime}(T) + 2J^{0\prime}(T))|_{T=0}T^2/2 = \\ &= J^*T + J^{0\prime}(0)T^2 \end{aligned}$$

Since at the initial equilibrium the two taxes raise the same revenue, we must have $T = \tau p^*q^*$. Substituting in the last Taylor expansion, we obtain
$$R^0(T) \approx p^*q^*J^*\tau + (p^*q^*)^2J^{0\prime}(0)\tau^2 \tag{4}$$

Comparing (2) and (4), we see that the first-order terms in $\tau$ coincide, and the second-order difference can be computed using (1) and (3):
$$\begin{aligned} R^0(T) - \hat R(\tau) &\approx p^*q^*\{p^*q^*J^{0\prime}(0) - \hat J'(0)\}\tau^2 = \\ &= p^*q^*\{p^*x'(p^*)/q^* - p^*J^*/(\phi''(q^*)q^*) - p^*x'(q^*)/q^*\}\tau^2 = \\ &= -p^{*2}\tau^2J^*/\phi''(q^*) < 0. \end{aligned}$$

Therefore, a small ad valorem tax raises more revenue than the corresponding per firm tax.

**10.F.4.**　*[First printing errata: you should assume that $c(w, q)$ is a twice continuously differentiable function, and that most efficient scale is uniquely defined.]*

(i) The long-run equilibrium price and output of each firm are given by the following conditions:
$$\left\{\begin{aligned} &\text{Profit maximization} \Rightarrow p = c_q(w, q), \\ &\text{Free entry} \Rightarrow pq - c(w, q) = 0. \end{aligned}\right.$$

Let $f(w,q) = c(w,q)/q$ be a firm's average cost. These equations imply that
$$f_q(w,q) = c_q(w,q)/q - c(w,q)/q^2 = (p - p)/q = 0.$$

Intuitively, this is the first-order condition for a firm's operating at the minimum average cost in a long-run equilibrium. Now the above system can be rewritten as
$$\bar p(w) = f(w,\bar q(w)) \tag{1}$$
$$f_q(w,\bar q(w)) = 0, \tag{2}$$

where $\bar p(w)$ and $\bar q(w)$ are equilibrium price and firm output as a function of $w$. To find out how equilibrium price depends on $w$, differentiate (1) with respect to the input price vector $w$ and use (2):
$$\nabla\bar p(w) = \nabla_w f(w,\bar q(w)) + f_q(w,\bar q(w))\,\nabla_w\bar q(w) = \nabla_w f(w,\bar q(w)) \tag{*}$$

Now, using the definition of $f(w,q(w))$ and Shephard's Lemma (Proposition 5.C.2 in the textbook), we obtain
$$\nabla\bar p(w) = \nabla_w f(w,\bar q(w)) = \nabla_w c(w,\bar q(w))/\bar q(w) = z(w,\bar q(w))/\bar q \ge 0,$$

where $z(w, q)$ is a firm's input demand function. Therefore, the long-run equilibrium price is non-increasing in factor prices.

(ii) Take any $\alpha > 0$, and substitute $\alpha w$ instead of $w$ in equations (1), (2):
$$\bar p(\alpha w) = f(\alpha w, \bar q(\alpha w)) \tag{1'}$$
$$f_q(\alpha w, \bar q(\alpha w)) = 0. \tag{2'}$$

Using the definition of $f(w,q)$ and homogeneity of $c(w,q)$ in $w$ (Proposition 5.C.2 in the textbook), we obtain
$$f(\alpha w, q) = c(\alpha w, q)/q = \alpha c(w,q)/q = \alpha f(w,q),$$
$$f_q(\alpha w, q) = \alpha f_q(w,q).$$

Therefore, equation (2') can be rewritten as $f_q(w,\bar q(\alpha w)) = 0$, which together with equation (2) implies that $\bar q(\alpha w) = \bar q(w)$. Using this fact, the above derivations, and (1), equation (1') can be rewritten as
$$\bar p(\alpha w) = \alpha f(w,\bar q(\alpha w)) = \alpha f(w,\bar q(w)) = \alpha \bar p(w),$$
which means that $\bar p(w)$ is homogeneous of degree one in $w$.

(iii) Differentiating (*) with respect to the input price vector $w$ and using (2), we obtain
$$\begin{aligned} D^2\bar p(w) &= D_w^2 f(w,\bar q(w)) + \partial/\partial q\,[\nabla_w f(w,\bar q(w))]\,\nabla_w\bar q(w) = \\ &= D_w^2 f(w,\bar q(w)) + \nabla_w f_q(w,\bar q(w))\,\nabla_w\bar q(w) = D_w^2 f(w,\bar q(w)). \end{aligned}$$

(The order of differentiation has been changed, which we can do due to the twice continuous differentiability of $f(\cdot,\cdot)$.) Now, using the definition of $f(w,q(w))$, we obtain
$$D^2\bar p(w) = D_w^2 f(w,\bar q(w)) = D_w^2 c(w,\bar q(w))/\bar q(w).$$

According to Proposition 5.C.2 in the textbook, $c(w,q)$ is a concave function of $w$, and thus $D_w^2 c(w,\bar q(w))$ is a negative semidefinite matrix. Therefore, $D^2\bar p(w)$ is negative semidefinite, too, which implies that $\bar p(w)$ is a concave function of $w$.

**10.F.5.**　(a) Let $q_L(p)$ be a firm's long-run choice of output as a function of its price, with $p^*$ being the initial price and $q^* = q_L(p^*)$ the initial output. Let $z_k(p) = z_k(w, q_L(p))$ be the optimal choice of factor $k$ when output price is $p$, with $z_k^* = z_k(p^*)$. Denote by $q_L(p|z_k)$ the firm's short-run choice of output as a function of $p$, the output price, and $z_k$ the fixed input of factor $k$. Let $\pi_S(p|z_k)$ denote the short-run profits as a function of output price $p$ and factor $k$'s input $z_k$. Then the long-run profit function can be expressed as $\pi_L(p) = \pi_S(p|z_k(p))$. Since the firm can always keep its short-run demand of factor $k$ in the long run, we must have $\pi_L(p) \ge \pi_S(p|z_k^*)$ for all $p$. Moreover, we know that the initial situation was a long-run equilibrium, which implies that $\pi_L(p^*) = \pi_S(p|z_k(p^*)) = \pi_S(p|z_k^*)$. Therefore, the function $h(p) = \pi_L(p) - \pi_S(p|z_k^*)$ achieves its minimum value of zero at $p = p^*$. For this to hold, the following second-order condition has to be satisfied:
$$h''(p^*) = \pi_L''(p^*) - \pi_S''(p^*|z_k^*) \ge 0.$$

By Hotelling's lemma, $q_L(p) = \pi_L'(p)$ and $q_S(p) = \pi_S'(p|z_k^*)$. Therefore, the last inequality can be rewritten as
$$q_L'(p^*) \ge q_S'(p^*).$$

(b) We will hold the number of firms $J$ fixed both in the long run and in the short run. (If free entry occurs in the long run, then the equilibrium price will go back to its original level which is the minimum average cost, and the question becomes trivial.) If each firm's supply function is $q(\cdot)$, the market-clearing condition can be written as
$$x(p,\alpha) = Jq(p(\alpha)).$$

Differentiating with respect to $\alpha$, we obtain
$$x_\alpha(p,\alpha) + x_p(p,\alpha)p'(\alpha) = Jq'(p(\alpha))p'(\alpha)$$

From here we can express $p'(\alpha)$:
$$p'(\alpha^*) = x_\alpha/[Jq'(p^*) - x_p], \tag{*}$$

where $\alpha^*$ is the initial value of $\alpha$, $p^* = p(\alpha^*)$, $x_\alpha = x_\alpha(p^*, \alpha^*)$, $x_p = x_p(p^*, \alpha^*)$. From the exercise's assumptions, both the numerator and denominator of the fraction are positive. Denoting by $p_S(\alpha)$ and $p_L(\alpha)$ the short-run and long-run price responses as functions of $\alpha$ respectively and using (*), we can write
$$p_L'(\alpha^*) = x_\alpha/[Jq_L'(p^*) - x_p] \le x_\alpha/[Jq_S'(p^*) - x_p] = p_S'(\alpha^*),$$

i.e. the long-run response of the market price to a marginal increase in $\alpha$ is smaller than the short-run response.

The aggregate consumption in the market is $Q(\alpha) = x(p(\alpha),\alpha)$. Differentiating with respect to $\alpha$ and using the result from part (a), we obtain
$$Q'(\alpha^*) = x_\alpha + x_p\, p'(\alpha^*)$$

Denoting by $p_S(\alpha)$ and $p_L(\alpha)$ the short-run and long-run aggregate consumption as functions of $\alpha$ respectively and using (*) and $x'(p) < 0$, we obtain
$$Q_S'(\alpha^*) = x_\alpha + x_p\, p_S'(\alpha^*) \le x_\alpha + x_p\, p_L'(\alpha^*) = Q_L'(\alpha^*),$$

i.e. the long-run response of the aggregate consumption to a marginal increase in $\alpha$ is larger than the short-run response.

**10.F.6.**　First we derive the long-run cost function for the Cobb-Douglas technology:
$$\begin{aligned} c(q) &= \min_{(z_1,z_2)}\ w_1z_1 + w_2z_2 \\ &\text{s.t.}\quad z_1^\alpha z_2^{1-\alpha} \ge q. \end{aligned}$$

The first-order condition for this program can be written as
$$w_1/w_2 = \alpha z_2/((1-\alpha)z_1).$$

Together with the binding constraint in the program, this gives us factor demands:
$$z_1(q) = [\alpha w_2/((1-\alpha)w_1)]^{1-\alpha}\, q,$$
$$z_2(q) = [((1-\alpha)w_1/\alpha w_2)]^{\alpha}\, q.$$

Therefore, we can write $c(q) = w_1z_1 + w_2z_2 = Aq$, where
$$A = w_1[\alpha w_2/((1-\alpha)w_1)]^{1-\alpha} + w_2[((1-\alpha)w_1/\alpha w_2)]^{\alpha} = w_1^\alpha w_2^{1-\alpha}/\alpha^\alpha(1-\alpha)^{1-\alpha}.$$

The long-run equilibrium is given by

(i) Profit maximization $\Rightarrow p = c'(q) = A$.

(ii) Market clearing $\Rightarrow a - bp = Jq$.

(iii) Free entry $\Rightarrow pq - c(q) = pq - Aq = (p - A)q = 0$.

Observe that since technology exhibits constant return to scale, profit maximization (condition (i)) automatically implies zero profits (condition (iii)). Also, the number of firms and the scale of every firm are indeterminate. Condition (i) gives the equilibrium price $p^* = A$, and condition (ii) gives the aggregate output $Q^* = J^*q^* = a - bp^* = a - bA$.

In the short run capital $z_1$ is fixed at $z_1^*$, and the number of firms $J$ is fixed at $J^*$. From $f(z_1, z_2) = q$ we get the short-run demand for labor
$$z_2^S(q|z_1^*) = q^{1/(1-\alpha)}/z_1^{*\alpha/(1-\alpha)}.$$

The short-run cost function is
$$c(q|z_1^*) = w_1z_1^* + w_2z_2^S(q|z_1^*) = w_1z_1^* + w_2q^{1/(1-\alpha)}/z_1^{*\alpha/(1-\alpha)}.$$

The first-order condition for the firm's profit maximization is
$$p = c'(q|z_1^*) = w_2/(1-\alpha)\cdot(q/z_1^*)^{\alpha/(1-\alpha)}$$

Now, $z_1^*$ can be computed as the long-run demand for capital:
$$z_1^* = z_1(q^*) = [\alpha w_2/((1-\alpha)w_1)]^{1-\alpha}\, q^*,$$

and the first-order condition can be rewritten as
$$p = w_1^\alpha w_2^{(1-\alpha)}/\alpha^\alpha(1-\alpha)^{1-\alpha}\cdot(q/q^*)^{\alpha/(1-\alpha)} = A\,(q/q^*)^{\alpha/(1-\alpha)}.$$

From here we can solve for the short-run supply function of a firm:
$$q^S(p) = q^*(p/A)^{(1-\alpha)/\alpha}.$$

The short-run supply function of the industry is
$$Q^S(p) = J^*q^S(p) = J^*q^*(p/A)^{(1-\alpha)/\alpha} = Q^*(p/A)^{(1-\alpha)/\alpha}.$$

**10.G.1.**　(i) Firm $j$ solves
$$\max_{q_j\in\mathbb{R}^M_+}\ \sum_{m=1}^M p_m^* q_{mj} - c_j(q_{1j},\ ...,\ q_{Mj}).$$

The first-order conditions for all firms are
$$p_m^* \le \partial c_j(q_{1j}^*,\ ...,\ q_{Mj}^*)/\partial q_{mj},\ \text{with equality if } q_{mj}^* > 0, \tag{1}$$
$$m = 1,\ ...,\ M,\ j = 1,\ ...,\ J.$$

The firms' first-order conditions give $JM$ equations.

Consumer $i$ solves
$$\begin{aligned} \max_{x_i\in\mathbb{R}^M_+,\ m_i\in\mathbb{R}}\ & m_i + \sum_{m=1}^M \phi_i(x_{1i},\ ...,\ x_{Mi}) \\ \text{s.t.}\ & m_i + \sum_{m=1}^M p_m^* x_{mi} \le \omega_i + \sum_{j=1}^J \theta_{ij}\left(\sum_{m=1}^M p_m^* q_{mj}^* - c_j(q_{1j}^*,\ ...,\ q_{Mj}^*)\right). \end{aligned}$$

The first-order conditions for all consumers are
$$\partial\phi_i(x_{1i}^*,\ ...,\ x_{Mi}^*)/\partial x_{mi} \le p_m^*,\ \text{with equality if } x_{mi}^* > 0, \tag{2}$$
$$m = 1,\ ...,\ M,\ i = 1,\ ...,\ I.$$

The consumers' first-order conditions give $IM$ equations.

The market-clearing conditions are
$$\sum_{i=1}^I x_{mi}^* = \sum_{j=1}^J q_{mj}^*,\quad m = 1,\ ...,\ M. \tag{3}$$

(By Lemma 10.B.1, we do not need to check that the market for numeraire clears.)

Thus, we have the total of $JM + IM + M = (J + I + 1)M$ equations and $(J + I + 1)M$ unknowns – prices, output vectors, and consumption vectors.

Since the equations (1), (2), and (3) do not contain consumers' wealth levels $\omega_i$, the set of solutions to these equations is independent of consumer wealth.

(ii) Consider the following welfare-maximization problem:
$$\begin{aligned} \max_{x_i\in\mathbb{R}^M_+,\ q_j\in\mathbb{R}^M_+}\ & \sum_{i=1}^I \phi_i(x_{1i},\ ...,\ x_{Mi}) - \sum_{j=1}^J c_j(q_{1j},\ ...,\ q_{Mj}) + \omega \\ \text{s.t.}\ & \sum_{i=1}^I x_{mi} - \sum_{j=1}^J q_{mj} = 0,\ m = 1,\ ...,\ M. \tag{*} \end{aligned}$$

By examining the first-order conditions to (*), it is easy to see that an allocation $(x_1^*,\ ...,\ x_I^*,\ q_1^*,\ ...,\ q_J^*)$ solves (*) if and only if $(p^*,\ x_1^*,\ ...,\ x_I^*,\ q_1^*,\ ...,\ q_J^*)$ solves (1)–(3) for some price vector $p^*$.

(For conciseness, every variable here has $M$ components corresponding to the non-numeraire goods.)

Suppose in negation that $(p,\ x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(p',\ x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ are both solutions to (1) – (3), and therefore to (*), and that $x_k \ne x_k'$ for some $k$. Take
$$x_i'' = 1/2\, x_i + 1/2\, x_i'\ \text{for every } i = 1,\ ...,\ I,$$
$$q_j'' = 1/2\, q_j + 1/2\, q_j'\ \text{for every } j = 1,\ ...,\ J.$$

Clearly, $(x_1'',\ ...,\ x_I'',\ q_1'',\ ...,\ q_J'')$ satisfies the constraint in (*), since both $(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ do. As cost functions are convex, we must have
$$c_j(q_j'') \le 1/2\, c_j(q_j) + 1/2\, c_j(q_j')\ \text{for every } j = 1,\ ...,\ J.$$

As utility unctions $\phi_i$'s are strictly convex, we must have
$$\phi_i(x_i'') \ge 1/2\, \phi_i(x_i) + 1/2\, \phi_i(x_i')\ \text{for every } i \ne k,\ \text{and}$$
$$\phi_k(x_k'') > 1/2\, \phi_k(x_k) + 1/2\, \phi_k(x_k').$$

Adding up all the inequalities, we obtain
$$\begin{aligned} \sum_{i=1}^I \phi_i(x_i'') - \sum_{j=1}^J c_j(q_j'') > & 1/2\left[\sum_{i=1}^I \phi_i(x_i') - \sum_{j=1}^J c_j(q_j')\right] + \\ & + 1/2\left[\sum_{i=1}^I \phi_i(x_i) - \sum_{j=1}^J c_j(q_j)\right], \end{aligned}$$
which contradicts the assumption that $(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ are both solutions to (*).

Therefore, individual consumption levels $x_i$'s at a solution to (*), and thus at a solution to (1)–(3), are uniquely determined.

(iii) The optimal aggregate production levels are $\sum_{j=1}^J q_j = \sum_{i=1}^I x_i$, and they are uniquely determines since all the $x_i$'s are uniquely determined.

(iv) Now suppose that the cost functions $c_j(\cdot)$ are strictly convex.

Suppose in negation that $(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ are both solutions to (1)–(3), and therefore to (*), and that $q_k \ne q_k'$ for some $k$. Take
$$x_i'' = 1/2\, x_i + 1/2\, x_i'\ \text{for every } i = 1,\ ...,\ I,$$
$$q_j'' = 1/2\, q_j + 1/2\, q_j'\ \text{for every } j = 1,\ ...,\ J.$$

Clearly, $(x_1'',\ ...,\ x_I'',\ q_1'',\ ...,\ q_J'')$ satisfies the constraint in (10.D.2), since both $(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ do. As cost functions are strictly convex, we must have
$$c_j(q_j'') \le 1/2\, c_j(q_j) + 1/2\, c_j(q_j')\ \text{for every } j \ne k,\ \text{and}$$
$$c_k(q_k'') < 1/2\, c_k(q_k) + 1/2\, c_k(q_k').$$

As utility unctions $\phi_i$'s are convex, we must have
$$\phi_i(x_i'') \ge 1/2\, \phi_i(x_i) + 1/2\, \phi_i(x_i')\ \text{for every } i = 1,\ ...,\ I.$$

Adding up all the inequalities, we obtain
$$\begin{aligned} \sum_{i=1}^I \phi_i(x_i'') - \sum_{j=1}^J c_j(q_j'') > & 1/2\left[\sum_{i=1}^I \phi_i(x_i') - \sum_{j=1}^J c_j(q_j')\right] + \\ & + 1/2\left[\sum_{i=1}^I \phi_i(x_i) - \sum_{j=1}^J c_j(q_j)\right], \end{aligned}$$
which contradicts the assumption that $(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J)$ and $(x_1',\ ...,\ x_I',\ q_1',\ ...,\ q_J')$ are both solutions to (*).

Therefore, individual production levels $q_j$'s at a solution to (*), and thus at a solution to (1)–(3), are uniquely determined.

**10.G.2.**　The first-order conditions (1) in Exercise 10.G.1 give for output of good $l$:
$$p_l^* \le c_l'(q_{lj}^*),\ \text{with equality if } q_{lj}^* > 0,\ j = 1,\ ...,\ J. \tag{1}$$

The first-order conditions (2) in Exercise 10.G.2 give for consumption of good $l$:
$$\phi_{li}'(x_{li}^*) \le p_l^*,\ \text{with equality if } x_{li}^* > 0,\ i = 1,\ ...,\ I. \tag{2}$$

The market clearing condition for good $l$ is
$$\sum_{i=1}^I x_{li}^* = \sum_{j=1}^J q_{lj}^*. \tag{3}$$

(1)–(3) is a system of $J+I+1$ equations with $J+I+1$ unknowns – $(p_l^*,\ x_{1l}^*,\ ...,\ x_{Il}^*,\ q_{1l}^*,\ ...,\ q_{Jl}^*)$. These equations do not contain prices and quantities in the other markets. From these equations, the price and quantities in market $l$ can be determined independently of other markets.

Total welfare can be computed as
$$\begin{aligned} S(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J) &= \sum_{i=1}^I \phi_i(x_i) - \sum_{j=1}^J c_j(q_j) \\ &= \left[\sum_{i=1}^I \phi_{li}(x_{li}) - \sum_{j=1}^J c_{lj}(q_{lj})\right] + \left[\sum_{i=1}^I \phi_{-li}(x_{-li}) - \sum_{j=1}^J c_{-lj}(q_{-lj})\right] \\ &= S_l(x_{1l},\ ...,\ x_{Il},\ q_{1l},\ ...,\ q_{Jl}) + S_{-l}(x_{-l,1},\ ...,\ x_{-l,I},\ q_{-l,1},\ ...,\ q_{-l,J}). \end{aligned}$$

The first term describes the surplus in market $l$, and the second term describes the surplus in all the other markets. The first term takes the form
$$S_l(x_{1l},\ ...,\ x_{Il},\ q_{1l},\ ...,\ q_{Jl}) = \sum_{i=1}^I \phi_{li}(x_{li}) - \sum_{j=1}^J c_{lj}(q_{lj}),$$
which is exactly equation (10.E.1) in the textbook. The welfare analysis of market $l$ can proceed in the same way as in Section 10.E, without consideration of other markets.

If all goods are separable, every market $l$ can be solved independently of others using equations (1)–(3). Moreover, total surplus can be written as
$$\begin{aligned} S(x_1,\ ...,\ x_I,\ q_1,\ ...,\ q_J) &= \sum_{i=1}^I \phi_i(x_i) - \sum_{j=1}^J c_j(q_j) \\ &= \sum_{l=1}^L \left[\sum_{i=1}^I \phi_{li}(x_{li}) - \sum_{j=1}^J c_{lj}(q_{lj})\right] = \sum_{l=1}^L S_l(x_{1l},\ ...,\ x_{Il},\ q_{1l},\ ...,\ q_{Jl}). \end{aligned}$$

Therefore, welfare analysis of every market can be performed independently of other markets.

**10.G.3.**　(a) Let $p_2^*$, $p_3^*$ be the market prices of goods 2 and 3, let $x_2^*$, $x_3^*$ be consumption of these goods by each consumer (since all consumers are identical, the will consume the same amounts), and let $q_2^*$, $q_3^*$ be production of these goods by the firm. Assuming $(x_2^*,\ x_3^*) \gg 0$, the market equilibrium with taxes $t_1$, $t_2$ on goods 1 and 2 is a solution to the following equations, which are a modification of conditions (1)–(3) of Exercise 10.G.1:
$$p_2^* = c_2 + t_2; \tag{1.1}$$
$$p_3^* = c_3 + t_3; \tag{1.2}$$
$$p_2^* = \partial\phi(x_2^*,x_3^*)/\partial x_2; \tag{2.1}$$
$$p_3^* = \partial\phi(x_2^*,x_3^*)/\partial x_3; \tag{2.2}$$
$$I x_2^* = q_2^*; \tag{3.1}$$
$$I x_3^* = q_3^*. \tag{3.2}$$

Equations (1.1) and (1.2) pin down equilibrium prices, and equations (2.1), (2.2) pin down consumption of goods 2 and 3. Equations (3.1) and (3.2) pin down aggregate production levels. Since production exhibits constant returns to scale, aggregate production can be allocated across firms in an arbitrary fashion.

Assuming that tax revenue is redistributed lump-sum across consumers, aggregate surplus can be computed as
$$S = I\phi(x_2^*, x_3^*) - (c_2 q_2^* + c_3 q_3^*) = I\phi(x_2^*, x_3^*) - c_2 I x_2^* - c_3 I x_3^*.$$

Let $x_2^*(p_2, p_3)$ and $x_3^*(p_2, p_3)$ be consumer demand functions, i.e. the solutions to (2.2), (2.3). Then aggregate surplus can be expressed as a function of taxes:
$$\begin{aligned} S(t_2, t_3) = & I\{\phi(x_2^*(c_2+t_2,\ c_3+t_3),\ x_3^*(c_2+t_2,\ c_3+t_3)) - \\ & - c_2 x_2^*(c_2+t_2,\ c_3+t_3) - c_3 x_3^*(c_2+t_2,\ c_3+t_3)\} \tag{*} \end{aligned}$$

When we set $t_3 = 0$ and differentiate with respect to $t_2$, using (2.1); (2.2); (1.1), (1.2), we obtain
$$\begin{aligned} \partial S(t_2, 0)/\partial t_2 = & I[(p_2^* - c_2)\partial x_2^*(c_2+t_2,\ c_3)/\partial p_2 + (p_3^* - c_3)\partial x_3^*(c_2+t_2,\ c_3)/\partial t_2] = \\ & = t_2 I \partial x_2^*(c_2+t_2,\ c_3)/\partial p_2. \end{aligned}$$

Thus, the marginal welfare change is the same as the marginal change in the area between supply and demand curves for good 2 (the derivative of expression (10.E.6) in the textbook), holding the price of good 3 constant at $c_3$.

(b) When we differentiate (*) with respect to $t_2$, using (2.1), (2.2), (1.1), (1.2), we obtain
$$\partial S(t_2, t_3)/\partial t_2 = I[t_2 \partial x_2^*(c_2+t_2,\ c_3+t_3)/\partial p_2 + t_3 \partial x_3^*(c_2+t_2,\ c_3+t_3)/\partial p_2].$$

The first term in the expression is the change in the area between supply and demand curves for good 2 (the derivative of expression (10.E.6) in the textbook), holding the price of good 3 constant at $c_3+t_3$. The sign of the second term is the sign of $\partial x_3^*(p_2, p_3)/\partial p_2$. This derivative is positive when goods 2 and 3 are substitutes, then the area measure would overstate the welfare loss from taxation. When goods 2 and 3 are complements, this derivative is negative, and the area measure would understate the welfare loss from taxation.

**10.G.4.**　Differentiating (*) in Exercise 10.G.3 with respect to $t_2$ and $t_3$, we obtain
$$\partial S(t_2, t_3)/\partial t_2 = I[t_2\, \partial x_2^*(c_2+t_2,\ c_3+t_3)/\partial p_2 + t_3\, \partial x_3^*(c_2+t_2,\ c_3+t_3)/\partial p_2];$$
$$\partial S(t_2, t_3)/\partial t_3 = I[t_2\, \partial x_2^*(c_2+t_2,\ c_3+t_3)/\partial p_3 + t_3\, \partial x_3^*(c_2+t_2,\ c_3+t_3)/\partial p_3].$$

Now, $S(t_2, t_3) - S(0,0)$ can be expressed, for example, as
$$S(t_2, t_3) - S(0,0) = S(t_2, 0) - S(0,0) + S(t_2, t_3) - S(t_2, 0) =$$
$$= \int_0^{t_2} \partial S(s,0)/\partial p_2\ ds + \int_0^{t_3} \partial S(t_2,s)/\partial p_3\ ds =$$
$$= \int_0^{t_2} I s\, \partial x_2^*(c_2+s,\ c_3)/\partial p_2\ ds +$$
$$+ \int_0^{t_3} I[t_2\, \partial x_2^*(c_2+t_2,\ c_3+s)/\partial p_3 + s\, \partial x_3^*(c_2+t_2,\ c_3+s)/\partial p_3]\ ds.$$

**10.G.5.**　(a) Let $p_2^*$, $p_3^*$ be the market prices of goods 2 and 3, let $x_2^*$, $x_3^*$ be consumption of these goods by each consumer (since all consumers are identical, the will consume the same amounts), and let $q_{2j}^*$, $q_{3j}^*$ be production of these goods by firm $j$. Assuming $(x_2^*,\ x_3^*) \gg 0$, the market equilibrium with taxes $t_1$, $t_2$ on goods 1 and 2 is a solution to the following equations, which are a modification of conditions (1)–(3) of Exercise 10.G.1:
$$p_2^* = c_2'(q_2^*) + t_2; \tag{1.1}$$
$$p_3^* = c_3'(q_3^*) + t_3; \tag{1.2}$$
$$p_2^* = \partial\phi(x_2^*,x_3^*)/\partial x_2; \tag{2.1}$$
$$p_3^* = \partial\phi(x_2^*,x_3^*)/\partial x_3; \tag{2.2}$$
$$I x_2^* = q_2^*; \tag{3.1}$$
$$I x_3^* = q_3^*. \tag{3.2}$$

Eliminating prices and outputs from the equations, we obtain
$$\partial\phi(x_2^*,x_3^*)/\partial x_2 = c_2'(Ix_2^*) + t_2 \tag{1}$$
$$\partial\phi(x_2^*,x_3^*)/\partial x_3 = c_3'(Ix_3^*) + t_3 \tag{2}$$

Now, we differentiate these two equations with respect to $t_2$, treating $x_2^*$ and $x_3^*$ as functions of $t_2$:
$$\phi_{22}\, x_2' + \phi_{22}\, x_3' = I\, c_2''\, x_2' + 1$$
$$\phi_{23}\, x_2' + \phi_{33}\, x_3' = I c_3''\, x_3'$$

(To avoid cumbersome expressions, we have defined $\phi_{ls} = \partial\phi(x_2^*,x_3^*)/\partial x_l\partial x_s$, $c_l'' = c_l''(Ix_l^*)$, $x_l' = dx_l^*/dt_2$).

From the above two equations we can express $x_3'$:
$$x_3' = \phi_{23}/[\phi_{23}^2 - \phi_{22}\phi_{33} + I c_2''\phi_{33} + I c_3''\phi_{22} - I^2 c_2''c_3''].$$

Differentiating equation (1.2), we now obtain:
$$dp_3^*/dt_2 = I c_3'' x_3' = I c_3''\phi_{23}/[\phi_{23}^2 - \phi_{22}\phi_{33} + I c_2''\phi_{33} + I c_3''\phi_{22} - I^2 c_2''c_3''].$$

Since $u(\cdot)$ is concave, $D^2u(\cdot)$ must be negative semidefinite, which implies, in particular, that $\phi_{22}$ it follows that $\phi_{22} \le 0$, $\phi_{33} \le 0$, $\phi_{23}^2 - \phi_{22}\phi_{33} \le 0$. Since the cost functions are strictly convex, we must have $c_2'' > 0$, $c_3'' > 0$. These inequalities together imply that the denominator of the above expression for $dp_3^*/dt_2$ is always negative. Therefore, the sign of $dp_3^*/dt_2$ is negative the sign of $\phi_{23}$. When $\phi_{23} < 0$, goods 1 and 2 are substitutes, and an increase in $t_2$ raises $p_3^*$. Conversely, when $\phi_{23} > 0$, goods 1 and 2 are complements, and an increase in $t_2$ reduces $p_3^*$.

(b) *[First printing errata: Assume that $c(q_2,\ q_3) = c_2q_2 + c_3(q_3)$. ]*

Assuming that tax revenue is redistributed lump-sum across consumers, aggregate surplus can be computed as
$$S = I\phi(x_2^*,x_3^*) - (c_2q_2^* + c_3(q_3^*)) = I\phi(x_2^*,x_3^*) - c_2 I x_2^* - c_3(I x_3^*).$$

Let $x_2^*(p_2, p_3)$ and $x_3^*(p_2, p_3)$ be consumer demand functions, i.e. the solutions to (2.2), (2.3). Then aggregate surplus can be expressed as a function of taxes:
$$\begin{aligned} S(t_2, t_3) = & I\{\phi(x_2^*(c_2+t_2,\ p_3^*),\ x_3^*(c_2+t_2,\ p_3^*)) - \\ & - c_2 x_2^*(c_2+t_2,\ p_3^*)\} - c_3(I x_3^*(c_2+t_2,\ p_3^*)) \end{aligned}$$

Differentiating the above expression with respect to $t_2$ and using (2.1), (2.2), (1.1), and (1.2), we obtain
$$\begin{aligned} \partial S(t_2, t_3)/\partial t_2 = & I t_2\, \partial x_2^*(c_2+t_2,\ p_3^*)/\partial p_2 + I t_3\, \partial x_3^*(c_2+t_2,\ p_3^*)/\partial p_2 + \\ & + [I t_2\, \partial x_2^*(c_2+t_2, p_3^*)/\partial p_3 + I t_3\, \partial x_3^*(c_2+t_2, p_3^*)/\partial p_3]\, dp_3^*/dt_2. \tag{*} \end{aligned}$$

Now, in Exercise 10.G.3 we calculate this derivative assuming that $p_3^*$ is fixed at $c_3 + t_3$, i.e. $dp_3^*/dt_2 = 0$. This is fine when technology exhibits constant returns to scale, because then the equilibrium price of good 3 is unaffected by $t_2$. But in the present case, an increase in $t_2$ raises $p_3^*$ when goods are substitutes and lowers $p_3$ when goods are complements (as shown in part (a)).

How would ignoring this effect bias are calculation of the welfare loss?

We always know that $\partial x_3^*(\cdot,\cdot)/\partial p_3 < 0$. With complements, $\partial x_2^*(\cdot,\cdot)/\partial p_3 < 0$, and we know from part (a) that $dp_3^*/dt_2 < 0$. Thus, ignoring using the formula in Exercise 10.G.3 (b) ignoring the correction terms in (*) would result in an overstatement of the welfare loss. With substitutes, $\partial x_2^*(\cdot,\cdot)/\partial p_3 > 0$, and we know from part (a) that $dp_3^*/dt_2 > 0$. Thus, the first correction term is is negative and the second correction term is positive. The net effect is unclear. If $t_3 = 0$, the formula in Exercise 10.G.3 (b) would be overstating the welfare loss. But if $t_3$ is large and $t_2$ is close to zero, the formula in Exercise 10.G.3 (b) would be understating the welfare loss (which would actually be a gain).
