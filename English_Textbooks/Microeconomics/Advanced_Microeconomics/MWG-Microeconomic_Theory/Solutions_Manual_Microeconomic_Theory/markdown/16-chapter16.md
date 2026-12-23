---
title: "Chapter 16 Solutions: Equilibrium and Its Basic Welfare Properties"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "417–434"
printed_pages: "16-1—16-18"
transcribed: "2026-12-03"
---

# Chapter 16　Equilibrium and Its Basic Welfare Properties

**16.C.1**　By Proposition 3.C.1, there exists a continuous utility function $u_i:X_i\to\mathbb{R}$ that represents $\succsim_i$.  Since $X_i$ is nonempty, closed, and bounded, Theorem M.F.2 implies that the function $u_i(\cdot)$ has a maximizer, denoted by $x^*_i\in X_i$.  Hence $u_i(x^*_i)\ge u_i(x_i)$, that is, $x^*_i\succsim_i x_i$ for every $x_i\in X_i$.  Thus $\succsim_i$ is globally (and hence locally) satiated.

**16.C.2**　We shall prove by contradiction the property “If $x_i\succsim_i x^*_i$, then $p\cdot x_i\ge w_i$.”  Suppose that there is $x_i\in X_i$ such that $x_i\succsim_i x^*_i$ and $p\cdot x_i<w_i$.  Then, any $x'_i\in X_i$ sufficiently close to $x_i$ satisfies $p\cdot x'_i<w_i$ and, by the local nonsatiation, there must exist at least one such $x'_i$ which moreover satisfies $x'_i\succ_i x_i$.  By the transitivity, $x'_i\succ_i x^*_i$.  But this contradicts the assumption that $x^*_i$ is maximal for $\succsim_i$ in set $\{x_i\in X_i:p\cdot x_i\le w_i\}$.

**16.C.3**　(a) For the first assertion, if we had two different two global satiation points $x_i$ and $x'_i$, then the convexity of $X_i$ would imply that $(1/2)x_i+(1/2)x'_i\in X_i$ and the strict convexity of $\succsim_i$ would imply that $(1/2)x_i+(1/2)x'_i\succ_i x_i\sim_i x'_i$.  This would contradict the hypothesis that $x_i$ and $x'_i$ are global satiation points.  Hence every $i$ can have at most one global satiation point.

　For the second assertion, let $x_i\in X_i$ be different from the global satiation point.  Then there exists $x'_i\in X_i$ such that $x'_i\succ_i x_i$.  Then, for any $\alpha\in(0,1]$, $\alpha x'_i+(1-\alpha)x_i\succ_i x_i$.  Hence $x_i$ is locally nonsatiated.

(b) Let $(x^*,y^*,p)$ be a price equilibrium with transfers $(w_1,\dots,w_I)$.  We shall show that if an allocation $(x,y)$ Pareto dominates $(x^*,y^*)$, then $\sum_i p\cdot x_i>\sum_i w_i$, which, as we saw in the Proof of Proposition 16.C.1, implies that $(x,y)$ is not feasible.  In fact, if $x^*_i$ is a global satiation point for $\succsim_i$, then it is unique by (a) and hence $x_i=x^*_i$, implying that $p\cdot x_i=p\cdot x^*_i=w_i$.  If $x^*_i$ is not a global satiation point, then $\succsim_i$ is locally nonsatiated at $x^*_i$ by (a).  Thus $p\cdot x_i\ge p\cdot x^*_i=w_i$.  In addition, if $x_i\succ_i x^*_i$, then $p\cdot x_i>p\cdot x^*_i=w_i$.  Since there is at least one such $i$, the summation over $i$ yields $\sum_i p\cdot x_i>\sum_i w_i$.

**16.C.4**　For the first assertion, it is sufficient to prove that if $x$ is not Pareto optimal relative to the $u_i(\cdot)$'s, then it is not Pareto optimal relative to the $V_i(\cdot)$'s either.  So suppose that $x'$ Pareto dominates $x$ relative to the $u_i(\cdot)$'s, then $u_i(x_i)\ge u_i(x_i)$ for every $i$ and $u_i(x_i)>u_i(x_i)$ for some $i$.  Thus $V_i(x)>V_i(x)$ for every $i$.  Thus $x'$ Pareto dominates $x$ relative to the $V_i(\cdot)$'s too.

　This result does not mean that a community of altruists can use competitive markets to attain Pareto optima.  In fact, suppose that, in an Edgeworth box pure exchange economy, consumer 1 owns most of the total endowments of the economy and his utility function $V_1(\cdot)$ puts much more emphasis on the pleasure function $u_2(\cdot)$ of consumer 2.  (Consumer 2, on the other hand, does not so much care about $u_1(\cdot)$.)  Then a Walrasian equilibrium allocation, at which consumer 1 consumes most of the total endowments, is not Pareto optimal relative to $V_1(\cdot)$ and $V_2(\cdot)$.  Both of them prefer a transfer from consumer 1 to 2 to attain a Pareto optimal allocation (relative to the $u_i(\cdot)$'s) at which consumer 2 consumes most of the total endowments.

　The above argument does not depend on the concavity.

**16.D.1**　Suppose that if $x_i\succ_i x^*_i$, then $p\cdot x_i\ge p\cdot x^*_i$.  Let $x_i\succsim_i x^*_i$.  By the local nonsatiation, there exists a sequence $\{x^n_i\}_n$ in $X_i$ converging to $x_i$ such that $x^n_i\succ_i x_i$ for every $n$.  By the transitivity, $x^n_i\succ_i x^*_i$.  Hence $p\cdot x^n_i\ge p\cdot x^*_i$.  Thus, by $n\to\infty$, we obtain $p\cdot x_i\ge p\cdot x^*_i$.  Hence $x^*_i$ is expenditure minimizing for $p$ in $\{x_i\in X_i:x_i\succsim_i x^*_i\}$.  The implication of the other direction of obvious.

**16.D.2**　Here is an example of the failure of Proposition 16.D.1, in which the preference is not locally nonsatiated and a “thick” indifference curve of the preference is drawn.  Any point in the intersection of the interior of the production set and the thick indifference curve is Pareto optimal, but can be supported neither as a price equilibrium with transfers nor as a price quasiequilibrium with transfers.

![Figure 16.D.2](../images/chapter16/fig16D2-failure-of-prop16D1.png)

*Figure 16.D.2*

**16.D.3**　Let $(x^*,y^*,p)$ be a quasiequilibrium with transfers $(w_1,\dots,w_I)$.  Suppose that $y=(y_1,\dots,y_J)\in Y_1\times\cdots\times Y_J$ satisfies $\sum_j y_j+\bar{\omega}\gg 0$, then $p\cdot(\sum_j y_j+\bar{\omega})>0$.  Since $p\cdot(\sum_j y^*_j)\ge p\cdot(\sum_j y_j)$ by profit maximization, we have $p\cdot(\sum_j y^*_j+\bar{\omega})=\sum_i w_i>0$.  Hence $w_i>0$ for some $i$.  By Proposition 16.D.2 (and the continuity) this consumer must then be maximizing her preferences in $\{x_i\in\mathbb{R}^L_+:p\cdot x_i\le w_i\}$.  By the strong monotonicity, this implies that $p\gg 0$.  As we saw in the small-letter paragraph on page 556, this implies that $(x^*,y^*,p)$ be an equilibrium with transfers.

**16.D.4**　Denote the identical preference by $\succsim$ and let $V=\{x\in\mathbb{R}^2_+:x\succsim\omega\}$.  Write $e=(1,1)\in\mathbb{R}^2_+$.

　We shall first show that if $\omega-\lambda e\notin\mathrm{Co}\,V$ for any $\lambda>0$, then the symmetric allocation in which every consumer gets $\omega$ is a Walrasian equilibrium.

　In fact, if $\omega-\lambda e\notin\mathrm{Co}\,V$ for any $\lambda>0$, then, by the separating hyperplane theorem (Theorem M.G.3), there exists $p_\lambda\in\mathbb{R}^2$ with $p_\lambda\ne 0$ such that $p_\lambda\cdot(\omega-\lambda e)\le p_\lambda\cdot x$ for every $x\in\mathrm{Co}\,V$.  By the strong monotonicity, $p_\lambda\in\mathbb{R}^2_{++}$ and we can thus assume that $p_\lambda\cdot e=1$.  Moreover, we can assume that there exists $p\in\mathbb{R}^2_+$ such that $p\cdot e=1$ and $p_\lambda\to p\in\mathbb{R}^2_+$.  Then $p\cdot\omega\le p\cdot x$ for every $x\in\mathrm{Co}\,V$.  Hence $\omega$ is cost minimizing at $p$.  Since $\omega\in\mathbb{R}^2_{++}$, $p\cdot\omega>0$ and hence $\omega$ is utility maximizing.  Thus the symmetric allocation in which every consumer gets $\omega$ is a Walrasian equilibrium.

　Therefore, if the symmetric allocation in which every consumer gets $\omega$ is not a Walrasian equilibrium, then there exists $\lambda>0$ such that $\omega-\lambda e\in\mathrm{Co}\,V$.  Then there exist a positive integer $N$, $\mu_n>0$, and $x_n\in V$ ($n=1,\dots,N$) such that $\sum_n\mu_n=1$ and $\omega-\lambda e=\sum_n\mu_n x_n$.  Write $x'_n=x_n+\lambda e$, then $\sum_n\mu_n x'_n=\omega$ and $x'_n\succ\omega$ by the transitivity and the strong monotonicity.  Now, if $r$ is large enough, then there exist nonnegative integers $r_n$ such that $\sum_n r_n=r$ and $(\mu_n r/r_n)x'_n\succ\omega$, by the continuity of $\succ$.  (That is, for each $n$, the fraction $r_n/r$ approximates $\mu_n$.)  The allocation in which, for each $n$, $r_n$ consumers (out of $r$) get the consumption bundle $(\mu_n r/r_n)x'_n$ is feasible, because $\sum_n r_n(\mu_n r/r_n)x'_n=r(\sum_n\mu_n x'_n)=r\omega$.  Hence the symmetric allocation in which every consumer gets $\omega$ is not Pareto optimal.

**16.E.1**　(a) Suppose that consumer 1 cares only about commodity 1 and consumer 2 cares only about consumer 2.  Then

$$U = \{u \in \mathbb{R}^2: u_1 \le u_1(\bar\omega_1) \text{ and } u_2 \le u_2(\bar\omega_2)\},$$

$$U' = \{u \in U: u_1 \ge u_1(0) \text{ and } u_2 \ge u_2(0)\}.$$

(Recall that the disposal technologies are assumed to be available).  These sets are illustrated in the following figure.

![Figure 16.E.1(a)](../images/chapter16/fig16E1a-utility-frontier.png)

*Figure 16.E.1(a)*

It is easy to see that the unique Pareto optimum is $(u_1(\bar\omega_1),u_2(\bar\omega_2)) \in U'$.

(b) We can assume without loss of generality that $u_i(0) = 0$ for every $i$.  The strong monotonicity implies that $u_i(x_i) \ge 0$ for every $x_i \in \mathbb{R}^L_+$, and hence $U' \subset U \cap \mathbb{R}^L_+$.

　We shall prove that if $u \in U'$ and $u$ is not a Pareto optimum, then $u$ belongs to the interior of $U$.  So let $u$ be as such.  Let $x$ be a feasible consumption allocation such that $u_i = u_i(x_i)$ for every $i$.  Since $u$ is not a Pareto optimum, there exists $u' \in U'$ such that $u' \ge u$ and $u' \ne u$.  Let $x'$ be a feasible consumption allocation such that $u'_i = u_i(x'_i)$ for every $i$.  Pick up $i$ for which $u'_i > u_i$.  Since $u \in U'$, $u \in \mathbb{R}^L_+$ and hence $u_i(x'_i) > 0$.  Thus $x'_i \ne 0$.

　Pick up $\ell$ for which $x'_{\ell i} > 0$.  Denote by $e_\ell \in \mathbb{R}^L_+$ the vector whose $\ell$th component is one and the other components are zero.  By the continuity, $u_i(x'_i - \varepsilon e_\ell) > u_i$ for any sufficiently small $\varepsilon > 0$.  By the strong monotonicity, $u_k(x'_k + (\varepsilon/(I-1))e_\ell) > u'_k \ge u_k$ for any $k \ne i$.  The consumption allocation in which consumer $i$ gets $x'_i - \varepsilon e_\ell$ and any other $k \ne i$ gets $x'_k + (\varepsilon/(I-1))e_\ell$ is simply a redistribution of $x'$, and hence feasible.  Since all consumers' utility levels are increased by this redistribution from $u$, $u$ belongs to the interior of $U$.

　Therefore, if $u$ belongs to $U'$ and the boundary of $U$, then $u$ is a Pareto optimum.

(c) Let $(x^*,p)$ be a quasiequilibrium with transfers $(w_1,\dots,w_I)$.  Let $x$ be an allocation such that $u_i(x_i) > u_i(x^*_i)$ for every $i$.  It is sufficient to show that $x$ is not feasible.

　By condition (ii) of a quasiequilibrium (Definition 16.D.1), $p\cdot x_i \ge w_i$ for every $i$.  Since $p \ge 0$ (by the profit maximization of the free disposal technologies) and $\bar\omega \in \mathbb{R}^L_{++}$, $p\cdot\bar\omega = \sum_i w_i > 0$.  Hence $w_i > 0$ for some $i$.  Since the consumption sets are $\mathbb{R}^L_+$, Proposition 16.D.2 implies that $p\cdot x_i > w_i$ for such $i$.  Summing over $i$, we obtain $p\cdot\sum_i x_i > p\cdot\bar\omega$.  Hence $x$ is not feasible.

**16.E.2**　Let $(x,y)$ and $(x',y')$ be two feasible allocations and $\lambda \in [0,1]$.  We want to show that there exists another feasible allocation $(x'',y'')$ such that $u_i(x''_i) \ge \lambda u_i(x_i) + (1-\lambda)u_i(x'_i)$ for each $i$.  In fact, let

$$x'' = \lambda x + (1-\lambda)x' \text{ and } y'' = \lambda y + (1-\lambda)y',$$

where, of course, the summation is taken component-wise.  By the convexity of the production sets and the consumption sets, $(x'',y'')$ is a feasible allocation.  Moreover, the concavity of the utility functions implies that

$$u_i(x''_i) \ge \lambda u_i(x_i) + (1-\lambda)u_i(x'_i) \text{ for each } i.$$

**16.F.1**　Suppose first that an allocation $(x,y)$ is a solution to problem (16.F.1).  If it is not Pareto optimal, then there exists another feasible allocation $(x',y')$ that Pareto dominates $(x,y)$.  Because of the feasibility, $(x',y')$ satisfies constraints (2) and (3).  The Pareto dominance implies that it also satisfies constraint (1).  If $u_1(x'_1) > u_1(x_1)$, then this contradicts the hypothesis that $(x,y)$ is a solution.  If $u_1(x'_1) = u_1(x_1)$, then, by Pareto dominance, there is a consumer $i \ne 1$ such that $u_i(x'_i) > u_i(x_i) \ge \bar u_i$.  By the strong monotonicity, a small transfer from consumer $i$ to consumer 1, such as $\varepsilon x'_i$, increases the utility level of consumer 1 and, by the continuity of $u_i(\cdot)$, still satisfies the constraints.  But, again, this yields a contradiction to the hypothesis that $(x,y)$ is a solution.  Hence $(x,y)$ must be Pareto optimal.

　Suppose conversely that $(x,y)$ is Pareto optimal.  If we put $\bar u_i = u_i(x_i)$ for each $i \ne 1$, then $(x,y)$ is a solution to problem (16.F.1) by the definition of Pareto optimality.

**16.F.2**　Denote by $(v_{11},\dots,v_{L1},\dots,v_{Li},\dots,v_{LI}) \ge 0$ the multipliers associated with the nonnegativity constraints $x_{\ell i} \ge 0$.  By augmenting the domains of all the $u_i(\cdot)$ and $F_j(\cdot)$ in the obvious way to include all the variables of $(x,y)$, and then by applying Theorem M.K.2, we obtain the first-order necessary conditions:

$$\partial u_1/\partial x_{\ell 1} = \mu_\ell - v_{\ell 1} \text{ for every } \ell;$$

$$0 = -\delta_i(\partial u_i/\partial x_{\ell i}) + \mu_\ell - v_{\ell i} \text{ for every } \ell \text{ and } i \ne 1;$$

$$0 = -\mu_\ell + \gamma_j(\partial F_j/\partial y_{\ell j}) \text{ for every } \ell \text{ and } j.$$

Rearranging these terms and by eliminating the $v_{\ell i}$ by the complementary slackness condition $v_{\ell i} x_{\ell i} = 0$, we obtain (16.F.2) and (16.F.3).

**16.F.3**　Since $\delta_i = 1$, $\nabla u_i(x_i) \gg 0$, and $\nabla F_j(y_j) \gg 0$, we have $\delta_i > 0$ and $\gamma_j > 0$ for all $i$ and $j$.  Thus, by (16.F.2),

$$\frac{\partial u_i/\partial x_{\ell i}}{\partial u_i/\partial x_{\ell' i}} = \frac{\mu_\ell/\delta_i}{\mu_{\ell'}/\delta_i} = \mu_\ell/\mu_{\ell'}, \text{ and } \frac{\partial u_{i'}/\partial x_{\ell i'}}{\partial u_{i'}/\partial x_{\ell' i'}} = \frac{\mu_\ell/\delta_{i'}}{\mu_{\ell'}/\delta_{i'}} = \mu_\ell/\mu_{\ell'}.$$

Hence (16.F.4) is established.  By (16.F.3),

$$\frac{\partial F_j/\partial y_{\ell j}}{\partial F_j/\partial y_{\ell' j}} = \frac{\mu_\ell/\gamma_j}{\mu_{\ell'}/\gamma_j} = \mu_\ell/\mu_{\ell'}, \text{ and } \frac{\partial F_{j'}/\partial y_{\ell j'}}{\partial F_{j'}/\partial y_{\ell' j'}} = \frac{\mu_\ell/\gamma_{j'}}{\mu_{\ell'}/\gamma_{j'}} = \mu_\ell/\mu_{\ell'}.$$

Hence (16.F.5) is established.  Condition (16.F.6) is implied by the above equations as well.

**16.F.4**　For (16.F.7), denote by $(\delta_2,\dots,\delta_I) \ge 0$ and $(\mu_1,\dots,\mu_L) \ge 0$ the multipliers associated with constraints (1) and (2), respectively, and define $\delta_1 = 1$.  Then the first order conditions of this problem is the same as (16.F.2), which implies (16.F.4), as we saw in the answer to Exercise 16.F.3.

　For (16.F.8), denote by $(\sigma_2,\dots,\sigma_L) \ge 0$ and $(\gamma_1,\dots,\gamma_J) \ge 0$ the multipliers associated with constraints (1) and (2), respectively.  Then the first-order conditions of this problem are

$$1 = \gamma_j(\partial F_j/\partial y_{1j}) \text{ and } 0 = -\sigma_\ell + \gamma_j(\partial F_j/\partial y_{\ell j}).$$

Hence, for every $j$ and $\ell \ne 1$, we have

$$\frac{\partial F_j/\partial y_{\ell j}}{\partial F_j/\partial y_{1j}} = \frac{\partial F_{j'}/\partial y_{\ell j'}}{\partial F_{j'}/\partial y_{1j'}},$$

which implies (16.F.5).

　Finally, for (16.F.9), denote by $\rho \ge 0$ the multiplier associated with the constraint.  Then the first-order conditions of the problem are

$$\partial u/\partial \bar x_1 = \rho \text{ and } \partial u/\partial \bar x_\ell = -\rho(\partial f/\partial \bar y_\ell).$$

Applying the Envelop Theorem (Theorem M.L.1) to (16.F.7) and (16.F.8), we obtain $\partial u/\partial \bar x_\ell = \mu_\ell$ for every $\ell \ge 1$ and $\partial f/\partial \bar y_\ell = -\sigma_\ell$ for every $\ell \ge 2$.  Thus the first-order conditions for (16.F.9) can be written as $\mu_\ell/\mu_1 = \sigma_\ell$.  But here

$$\mu_\ell/\mu_1 = \frac{\partial u_i/\partial x_{\ell i}}{\partial u_i/\partial x_{1i}} \text{ for every } i \text{ and and } \sigma_\ell = \frac{\partial F_j/\partial y_{\ell j}}{\partial F_j/\partial y_{1j}} \text{ for every } j.$$

This implies (16.F.6).

**16.G.1**　The Pareto optimality and the strict monotonicity of the $u_i(\cdot)$ imply condition (iii).  The Pareto optimality also implies conditions (16.F.2) and (16.F.3) and, since $\delta_i = 1$, $\nabla u_i(x^*_i) \gg 0$, and $\nabla F_j(y^*_j) \gg 0$, we have $\mu_\ell > 0$, $\delta_i > 0$, and $\gamma_j > 0$ for all $\ell$, $i$, and $j$.  Hence, by putting $p = (\mu_1,\dots,\mu_L)$, we get condition (i), and the first-order condition $\nabla u_i(x^*_i) = (1/\delta_i)p$.  For each $i$, define $w_i = p\cdot x^*_i$, then $\sum_i w_i = p\cdot\bar\omega + \sum_j p\cdot y_j$ by condition (iii), and the quasiconcavity of $u_i(\cdot)$ implies that condition (ii) is also satisfied.

**16.G.2**　Let the input be good 1 and the output be good 2.  By applying the implicit function theorem (Theorem M.E.1) to the equation $F_j(y_j) = 0$, we know that the marginal productivity of the input is equal to

$$\frac{\partial F_j/\partial y_{1j}}{\partial F_j/\partial y_{2j}}.$$

By (16.G.1), this is equal to $p_1/p_2$.  Hence

$$p_1 = \frac{\partial F_j/\partial y_{1j}}{\partial F_j/\partial y_{2j}} p_2.$$

**16.G.3**　Let goods 1 and 2 be the inputs and good 3 be the output.  The production set $Y$ of the firm is given by $Y = \{y \in \mathbb{R}^3: y_1 \le 0,\ y_2 \le 0,\ \text{and}\ F(y) \le 0\}$, where $F: (-\mathbb{R}) \times (-\mathbb{R}) \times \mathbb{R} \to \mathbb{R}$ is defined by

$$F(y) = y_3 - 2^{1-1/\rho}\left((-y_1)^{\rho} + (-y_2)^{\rho}\right)^{1/\rho}$$

and $\rho > 1$ is close to 1.  The domain of $F(\cdot)$ is not the whole $\mathbb{R}^3$, but this will turn out to be irrelevant.  Note that this production sets exhibits constant returns to scale, but, for any $q > 0$, the set $\{y \in Y: y_3 \ge q\}$ is not convex, as illustrated below.

![Figure 16.G.3.1](../images/chapter16/fig16G31-production-set.png)

*Figure 16.G.3.1*

Note also that, as $\rho \to 0$, the boundary $\{y \in Y: y_3 = q\}$ becomes flatter and flatter so as to coincide with $\{(y_1,y_2,q) \in \mathbb{R}^3: y_1 \le 0,\ y_2 \le 0,\ y_1 + y_2 = -q\}$.

　The utility function of the consumer is $u(x) = x_1^{1/3}x_2^{1/3}x_3^{1/3}$ and the initial endowment is $\bar\omega = (3,3,0)$.  It is easy to show via the first-order conditions that, for every $\rho > 1$, the production and consumption plans and the price vector

$$x^* = (2,2,2), \quad y^* = (-1,-1,2), \quad \text{and} \quad p = (1,1,1)$$

constitute a marginal cost pricing equilibrium.  Moreover, if $\rho$ is sufficiently close to 1, then it is the unique one, which can be shown as follows: Let $(x,y)$ be any marginal cost pricing equilibrium allocation.  Note first that $x \in \mathbb{R}^3_{++}$.  Hence $y_1 > -3$, $y_2 > -3$, and $y_3 > 0$.  If, furthermore, $y_1 < 0$ and $y_2 < 0$, then, by the equality of the consumer's marginal rate of substitution at $x$ and the firm's marginal rate of technological substitution at $y$, we must have $x_1 = x_2$ and $y_1 = y_2$.  Although one of $y_1$ and $y_2$ may well be zero, by letting $\rho \to 1$, the marginal rate of technological substitution can be made as much close to 1 as needed and thus we can have neither $y_1 = 0$ nor $y_2 = 0$.  This can be illustrated by an Edgeworth box of input allocations:

![Figure 16.G.3.2](../images/chapter16/fig16G32-edgeworth-box.png)

*Figure 16.G.3.2*

Hence at any marginal cost pricing equilibrium, we must have $y_1 < 0$ and $y_2 < 0$.  Then, as we discussed, $y_1 = y_2$ and $x_1 = x_2$.  Then, given this equality, the equality of the consumer's marginal rate of substitution between the output and the inputs and the marginal productivity implies that $y_3 = x_3 = 2$ and $y_1 = y_2 = -1$.  Hence the above marginal cost pricing equilibrium is the only one.

　It is now clear from the first figure that, given $p = (1,1,1)$, in order to produce $y_3 = 2$, it is not cost minimizing (and in fact, cost maximizing) to use the input combination $(y_1,y_2) = (-1,-1)$.  The cost can be decreased by moving towards concentrating on only one of the two inputs.

**16.G.4**　Suppose that the set of all feasible allocations is nonempty and compact.  Then there exists an allocation $(x,y)$ at which the utility of the single consumer is maximized.  Hence it is Pareto optimal and satisfies (16.F.2) and (16.F.3).  Hence, by Proposition 16.G.1 (as proved in Exercise 16.G.1), there exists a price vector $p$ such that $(x,y,p)$ is a marginal cost pricing equilibrium.

**16.G.5**　(a) Let $(L_e,T_e)$ and $(L_f,T_f)$ be an optimal allocation of the endowments and let $e^* = (\min\{L_e,T_e\})^2$ and $f^* = (L_fT_f)^{1/2}$.  Then $e^* > 0$ and $f^* > 0$.  Hence $L_e = T_e$ and $L_e + L_f = T_e + T_f = 1$.  Hence $e^* = L_e^2$ and $f^* = 1 - L_e$.  Thus $u(e^*,f^*) = L_e(1 - L_e)^{1/2}$.  By the first-order conditions, $L_e = 2/3$.  Hence $T_e = 2/3$, $e^* = 4/9$, and $f^* = 1/3$.

(b) Let $(p_L,p_T,p_e,p_f)$ be a supporting price vector of the Pareto optimal allocation identified in (a).  As a normalization, put $p_L = 1$.  The zero profit condition and the cost minimization condition of the food production implies that $p_T = 1$ and $p_f = 2$.  Under $(p_L,p_T) = (1,1)$, the marginal cost of education at the input levels $(L,T)$ with $L = T$ is equal to $1/L$.  Thus the marginal cost at the optimum is $3/2$ and hence $p_e = 3/2$.  Thus the deficit of the education sector is $(2/3 + 2/3) - (3/2)(4/9) = 2/3$, which is to be subtracted from the consumer's budget as a lump-sum tax.  Hence his net wealth is $4/3$ and his utility maximization problem is to maximize $e^{1/2}f^{1/2}$ subject to $(3/2)e + 2f \le 4/3$.  The solution to this problem is in fact $e^* = 4/9$ and $f^* = 1/3$.

(c) As calculated in the answer to (b), the lump sum tax is $2/3$.

(d) Let $e \in [0,1]$ be a planned level of education and suppose that it is produced by the input combination $L_e = T_e = e^{1/2}$.  (It can be shown that this equality always holds at all Pareto optimal allocations.)  Let $p_L = 1$, then, as we saw in the answer to (b), the zero profit condition and the cost minimization condition of the food production implies that $p_T = 1$ and $p_f = 2$.  Hence, if the government follows the marginal cost pricing rule, then it sets $p_e = 1/e^{1/2}$ and the deficit is $2e^{1/2} - e/e^{1/2} = e^{1/2}$.  This is the transfer from the landowner when the planned level of education is $e$.

(e) As we saw in the answer to (d), at any marginal cost pricing equilibrium with a planned level $e$ of education, the equilibrium price vector must be (a scalar multiple of) $(p_L,p_T,p_e,p_f) = (1,1,1/e^{1/2},2)$.  Faced with this price vector, the demand of the laborowner is $(e^{1/2}/2,1/4)$ and the demand of the landowner is $\left(\frac{e^{1/2}(1 - e^{1/2})}{2}, \frac{1 - e^{1/2}}{4}\right)$.  Hence the aggregate demand for food is $\frac{2 - e^{1/2}}{4}$.  The inputs used for education are $(L_e,T_e) = (e^{1/2},e^{1/2})$ and thus the food supply is $1 - e^{1/2}$.  Hence we must have $e = 4/9$.  This is the planned level of education compatible with a marginal cost pricing equilibrium.

　We shall now prove that the marginal cost pricing equilibrium is Pareto optimal by showing that the production possibility frontier is below the Scitovsky contour (page 120), as illustrated in the figure below.

![Figure 16.G.5(e.1)](../images/chapter16/fig16G5e1-scitovsky-contour.png)

*Figure 16.G.5(e.1)*

　Note first that the production possibility frontier is given by the equation $f = 1 - e^{1/2}$, or equivalently, $e = (1 - f)^2$.  On the other hand, since the aggregate demand at the marginal cost pricing equilibrium is $(f^*,e^*) = (1/3,4/9)$ and both the laborowner and the landowner have the identical, homothetic utility function $u(e,f) = e^{1/2}f^{1/2}$, the Scitovsky contour is given by $e^{1/2}f^{1/2} = (4/9)^{1/2}(1/3)^{1/2}$, or equivalently, $e = 4/27f$.  It is sufficient to show that the Scitovsky contour touches on the production possibility frontier only at $(f^*,e^*) = (1/3,4/9)$ and the former is above the latter everywhere else.  For this, it suffices to prove that $(1 - f)^2 < 4/27f$ for every $f \in [0,1]$ with $f \ne 1/3$.  But this follows from $(1 - f)^2f < 4/27$, as depicted in the figure below.

![Figure 16.G.5(e.2)](../images/chapter16/fig16G5e2-cubic-curve.png)

*Figure 16.G.5(e.2)*

**16.AA.1**　Let $\{(x^n,y^n)\}_n$ be a sequence in $A$ converging in $\mathbb{R}^{LI} \times \mathbb{R}^{LJ}$ to $(x,y)$.  By definition, then, $x_i^n \to x_i$ and $y_j^n \to y_j$.  Since every $X_i$ and every $Y_j$ is closed, and $x_i^n \in X_i$ and $y_j^n \in Y_j$ for every $n$, we have $x_i \in X_i$ and $y_j \in Y_j$.  Since $\sum_i x_i^n = \bar\omega + \sum_j y_j^n$, we have $\sum_i x_i = \bar\omega + \sum_j y_j$.  Hence $(x,y) \in A$.

**16.AA.2**　We showed in Exercise 16.AA.1 that the set $A$ is closed.  It is thus sufficient to prove that it is bounded.  First observe that if $\{(x^n,y^n)\}_n$ be an arbitrary sequence in $A$ such that the sequence $\{y^n\}$ is bounded, then the whole sequence $\{(x^n,y^n)\}_n$ is also bounded.  To show this, let $s > 0$ satisfy $|y_\ell^n| < s$ for every $\ell$ and $n$.  Then, by $\sum_i x_{\ell i}^n = y_\ell^n + \bar\omega_\ell$, we have $-r < x_{\ell i}^n < (I - 1)r + s + \bar\omega_\ell$ for every $\ell$ and $i$, where $r > 0$ provides a lower bound for the $X_i$.  Thus the sequence $\{x_{\ell i}^n\}_n$ is bounded, and hence so is the whole $\{(x^n,y^n)\}_n$.

　Now suppose that $A$ is not bounded, then there exists an unbounded sequence $\{(x^n,y^n)\}_n$ in $A$.  According to the observation of the previous paragraph, by taking a subsequence if necessary, we can assume that $\|\sum_i x_i^n - \bar\omega\| = \|y^n\| \to \infty$ and the sequence $\{(1/\|y^n\|)y^n\}_n$ converges to $y \in \mathbb{R}^L$.  Since $Y$ is convex and $0 \in Y$, $(1/\|y^n\|)y^n = (1 - 1/\|y^n\|)0 + (1/\|y^n\|)y^n \in Y$.  Since $Y$ is closed, $y \in Y$.

　By the equality $\sum_i x_i^n = y^n + \bar\omega$, we also have $\frac{1}{\|\sum_i x_i^n - \bar\omega\|}\left(\sum_i x_{\ell i}^n - \bar\omega_\ell\right) \to y$.

But here, we have $\sum_i x_{i\ell}^n - \bar\omega_\ell > -rI - \bar\omega_\ell$ and hence

$$\frac{1}{\|\sum_i x_i^n - \bar\omega\|}\left(\sum_i x_{\ell i}^n - \bar\omega_\ell\right) > \frac{-rI - \bar\omega_\ell}{\|\sum_i x_i^n - \bar\omega\|}.$$

Since the right-hand side converges to zero as $n \to \infty$, we obtain $y \in \mathbb{R}^L_+$.  But since $y \in Y$ and $\|y\| = 1$, this is a contradiction.

　Here are four examples to show that each of the four assumptions is indispensable to guarantee the boundedness.  Note that each example violates only one of the four conditions.

　The first example shows that assumption (i) is indispensable:

![Figure 16.AA.2.1](../images/chapter16/fig16AA21-axes-only.png)

*Figure 16.AA.2.1*

The second example shows that (ii) is indispensable:

![Figure 16.AA.2.2](../images/chapter16/fig16AA22-example.png)

*Figure 16.AA.2.2*

The third examples shows that (iii) is indispensable.

![Figure 16.AA.2.3](../images/chapter16/fig16AA23-example.png)

*Figure 16.AA.2.3*

The last example shows that (iv) is indispensable.

![Figure 16.AA.2.4](../images/chapter16/fig16AA24-example.png)

*Figure 16.AA.2.4*

**16.AA.3**　We shall first establish the following lemma

　Suppose that, for each $j = 1,2$, $\{v_j^n\}_n$ is a sequence in $\mathbb{R}^L$ and $v_j$ is a vector of $\mathbb{R}^L$ such that $\|v_j^n\| \to \infty$, $(1/\|v_j^n\|)v_j^n \to v_j$, and $v_1 + v_2 \neq 0$.  Then $\|v_1^n + v_2^n\| \to \infty$ as $n \to \infty$.

To prove this, note first that, since $(v_1 + v_2)\cdot v_j > 0$ for each $j$, there exist a positive integer $N_0$ such that $\left((1/\|v_1^n\|)v_1^n + (1/\|v_2^n\|)v_2^n\right)\cdot v_j^n > 0$ for every $n > N_0$.  Then, for any $s > 0$, there exists a positive integer $N > N_0$ such that, for every $n > N$,

$$\begin{aligned}\left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n\right\| &> \frac{1}{2}\|v_1 + v_2\|;\\ \|v_j^n\| &> \frac{2s}{\|v_1 + v_2\|}\ \text{for each } j.\end{aligned}$$

Now pick any $n > N$.  Assume for a moment that $\|v_1^n\| \le \|v_2^n\|$.  Then

$$\|v_1^n + v_2^n\| = \|v_1^n\|\cdot\left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n + \left(\frac{1}{\|v_1^n\|} - \frac{1}{\|v_2^n\|}\right)v_2^n\right\|.$$

But here

$$\begin{aligned}\left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n + \left(\frac{1}{\|v_1^n\|} - \frac{1}{\|v_2^n\|}\right)v_2^n\right\|^2 &= \left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n\right\|^2\\ &\quad + 2\left(\frac{1}{\|v_1^n\|} - \frac{1}{\|v_2^n\|}\right)\left(\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n\right)\cdot v_2^n\\ &\quad + \left(\frac{1}{\|v_1^n\|} - \frac{1}{\|v_2^n\|}\right)^2\|v_2^n\|^2\\ &\ge \left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n\right\|^2.\end{aligned}$$

Hence

$$\|v_1^n + v_2^n\| \ge \|v_1^n\|\cdot\left\|\frac{1}{\|v_1^n\|}v_1^n + \frac{1}{\|v_2^n\|}v_2^n\right\| > s.$$

We can establish this inequality in the same way for the case of $\|v_1^n\| \ge \|v_2^n\|$.  Thus $\|v_1^n + v_2^n\| \to \infty$ as $n \to \infty$.

　We shall now prove the assertion of this exercise by contradiction.

Suppose that the assertion is false.  Then there exist sequences $\{y_1^n\}_n$ in $Y_1$ and $\{y_2^n\}_n$ in $Y_2$ and vectors $y_1$ and $y_2$ in $\mathbb{R}^L$ such that

$$\begin{aligned}&\|y_1^n\| \to \infty \text{ as } n \to \infty;\\ &(1/\|y_1^n\|)y_1^n \to y_1 \text{ and } (1/\|y_2^n\|)y_2^n \to y_2;\\ &y_1^n + y_2^n + \bar\omega \ge 0.\end{aligned}$$

By Exercise 16.AA.2, the sequence $\{y_1^n + y_2^n\}_n$ in $Y = Y_1 + Y_2$ must be bounded.  Thus we also have $\|y_2^n\| \to \infty$ as $n \to \infty$, and, by the lemma in the preceding paragraph, we must have $y_1 + y_2 = 0$.  Since $\|y_1\| = \|y_2\| = 1$ and the irreversibility assumption holds for $Y$, in order to derive a contradiction, it remains to show that $y_1 \in Y$ and $y_2 \in Y$.  Since $Y$ is convex and $0 \in Y$, we have $(1/\|y_1^n + y_2^1\|)(y_1^n + y_2^1) \in Y$ for every $n$.  Moreover, by taking a subsequence if necessary, we can assume that the sequence $\{(1/\|y_1^n + y_2^1\|)(y_1^n + y_2^1)\}$ in $Y$ is convergent.  Our second application of the lemma (let $v_1^n = y_1^n$ and $v_2^n = -(y_1^n + y_2^1)$) yields $(1/\|y_1^n + y_2^1\|)(y_1^n + y_2^1) \to y_1$.  Since $Y$ is closed, $y_1 \in Y$.

We can similarly show that $y_2 \in Y$.
