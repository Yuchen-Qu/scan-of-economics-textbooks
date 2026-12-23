---
title: "Chapter 19 Solutions"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "529–562"
printed_pages: "19-1—19-34"
transcribed: "2026-12-02"
---

**19.C.1**　Let $(x_1,\dots,x_S)\in\mathbb{R}^{LS}_+$, $(x'_1,\dots,x'_S)\in\mathbb{R}^{LS}_+$, and $\lambda\in[0,1]$. For each $s$, by the concavity of $u_s(\cdot)$, $u_s(\lambda x_s+(1-\lambda)x'_s)\geq\lambda u_s(x_s)+(1-\lambda)u_s(x'_s)$. Multiplying $\pi_s\geq0$ and summing over $s$, we obtain $U(\lambda x+(1-\lambda)x')\geq\lambda U(x)+(1-\lambda)U(x')$. Thus $U(\cdot)$ is concave.

**19.C.2**　Let $(x_1,x_2)$ be a (interior) Pareto optimal allocation, then

$$\pi_1u'_1(x_{11})/\pi_2u'_1(x_{21})=\pi_1u'_2(x_{12})/\pi_2u'_2(x_{22}).$$

Hence $u'_1(x_{11})/u'_1(x_{21})=u'_2(x_{12})/u'_2(x_{22})$. Denote this value by $k>0$. Then $k\geq1$ if and only if $u'_1(x_{11})\geq u'_1(x_{21})$ and $u'_2(x_{12})\geq u'_2(x_{22})$. But this is equivalent to $x_{11}\leq x_{21}$ and $x_{12}\leq x_{22}$. But this implies that

$$2=\omega_{11}+\omega_{21}=x_{11}+x_{21}\leq x_{12}+x_{22}=\omega_{21}+\omega_{22}=2,$$

a contradiction. We must thus have $k<1$. Hence, if $p=(p_1,p_2)$ is a supporting price vector, then

$$p_1/p_2=\pi_1u'_1(x_{11})/\pi_2u'_1(x_{21})=(\pi_1/\pi_2)k<\pi_1/\pi_2.$$

**19.C.3**　Write $x_i=(x_{1i},\dots,x_{Si})\in\mathbb{R}^S$ and define

$$\bar x_i=(\sum_s\pi_{si}x_{si},\cdots,\sum_s\pi_{si}x_{si})\in\mathbb{R}^S.$$

Then, by the concavity of the Bernoulli utility function, $\bar x_i\succcurlyeq_i x_i$. Hence (by the strong monotonicity, which implies the local nonsatiation), $p\cdot\bar x_i\geq p\cdot x_i$. But here

$$p\cdot\bar x_i-p\cdot x_i=(\sum_sp_s)(\sum_s\pi_{si}x_{si})-\sum_sp_sx_{si}=\sum_s\pi_{si}\bar px_{si}-\sum_sp_sx_{si}$$

$$=\sum_s(\pi_{si}\bar p-p_s)x_{si}.$$

Hence $\sum_s(\pi_{si}\bar p-p_s)x_{si}\geq0$.

By dividing both sides of this inequality by $\bar p$, we obtain

$$\sum_s(\pi_{si}-p_s/\bar p)x_{si}\geq0.$$

A possible interpretation is thus that the equilibrium consumption $x_i$ is biased towards the states $s$ whose equilibrium price ratio $p_s/\bar p$ is lower than the subjective probability $\pi_i$ that consumer $i$ assigns to states $s$.

**19.C.4**　[First printing errata: Every $u_i(\cdot)$ should be just concave, not strictly concave. This is because risk neutrality needs to be allowed for.]

(a) Let $(x,p)$ be an interior Arrow-Debreu equilibrium. Then

$$p_1/p_2=\pi_{11}/\pi_{21}=\pi_{12}u'_2(x_{12})/\pi_{22}u'_2(x_{22}).$$

By the equality of the subjective probabilities, $u'_2(x_{12})/u'_2(x_{22})=1$. Thus $x_{12}=x_{22}$ by the strict concavity $u_1(\cdot)$.

(b) We now have $u'_2(x_{12})/u'_2(x_{22})<1$ if and only if $\pi_{11}/\pi_{21}<\pi_{12}/\pi_{22}$. But $u'_2(x_{12})/u'_2(x_{22})<1$ if and only if $x_{12}>x_{22}$. Hence consumer 2 consumes more in state 1 when his probability assessment for the state is larger than that of consumer 1. Symmetrically, consumer 2 consumes more in state 2 when his probability assessment for the state is larger than that of consumer 1.

Consumer 1 will not gain from trade because, at equilibrium, $p_1/p_2=\pi_{11}/\pi_{21}$, and hence his indifference “line” going through his initial endowment coincides with his budget line.

**19.C.5**　An allocation $(x^*_1,\dots,x^*_I)\in X_1\times\cdots\times X_I$ and a price vector $p=(p_1,\dots,p_S)\in\mathbb{R}^S$ constitute an Arrow-Debreu equilibrium if

(i) For every $i$, $x^*_i$ is maximal for $\succ_i$ in $\{x_i\in X_i:p\cdot x_i\leq p\cdot\omega_i\}$.

(ii) $\sum_ix^*_i=\sum_i\omega_i$.

Denote the common probability by $\pi=(\pi_1,\dots,\pi_S)\in\mathbb{R}^S_+$. For each $i$, define $x^*_i=(\pi\cdot\omega_i,\dots,\pi\cdot\omega_i)\in\mathbb{R}^S$. We shall prove that the allocation $(x^*_1,\dots,x^*_I)\in\mathbb{R}^{SI}$ and a price vector $p=\pi$ constitute an Arrow-Debreu equilibrium. First, for each $i$, $\pi\cdot x^*_i=\sum_s\pi_s\pi\cdot\omega_i=\pi\cdot\omega_i$ and hence $x^*_i$ is in the budget set. Let $x_i\in X_i$ and $\pi\cdot x_i\leq\pi\cdot\omega_i$. By the risk aversion, $(\pi\cdot x_i,\dots,\pi\cdot x_i)\succ_i x_i$. By the monotonicity, $x^*_i=(\pi\cdot\omega_i,\dots,\pi\cdot\omega_i)\succ_i(\pi\cdot x_i,\dots,\pi\cdot x_i)$. Hence $x^*_i\succ_i x_i$ by the transitivity, and condition (i) is met. As for condition (ii), let $k=\sum_i\omega_{si}$ for all $s$. Then $\sum_ix^*_{si}=\pi\cdot(\sum_i\omega_i)=\sum_s\pi_sk=k$. Hence (ii) is met.

**19.D.1**　Out of the two inequalities (i) and (ii) that constitute the budget constraint of (19.D.1), (i) remains true. Hence we can normalize the security price vector $q$ (so that, for example, $q_1=1$ or $\sum_sq_s=1$). The second inequality (ii) must be replaced by $p_s\cdot x_{si}\leq p_s\cdot\omega_{si}+z_{si}$ for every $s$. This family of the inequalities is not homogeneous of degree one with respect to $p_s$ because the $z_{si}$-term does not involve $p_s$. Thus we can no longer normalize the price of one physical commodity equal to 1.

**19.D.2**　Let $\bar\omega=(\bar\omega_1,\bar\omega_2)\in\mathbb{R}^2_{++}$ be the aggregate endowment vector in each state, then $\omega_1=(\bar\omega_1,\bar\omega_2,0,0)$ and $\omega_2=(0,0,\bar\omega_1,\bar\omega_2)$. Define $\hat p=\nabla u((1/2)\bar\omega)\in\mathbb{R}^2_{++}$ and $p=(\hat p,\hat p)\in\mathbb{R}^4_{++}$. Define $x^*_1=x^*_2=(1/2)(\bar\omega,\bar\omega)\in\mathbb{R}^4_{++}$. Then it is easy to check that $(p,x^*)$ is an Arrow-Debreu equilibrium. Let's now figure out the corresponding Radner equilibrium with a price vector $(q_1,q_2)$ for the contingent first-good commodities and consumption plan $(z^*_{1i},z^*_{2i})$. Just as in the proof of Proposition 19.D.1, let $q_1=q_2=\hat p_1=\partial u((1/2)\bar\omega)/\partial x_{1si}$. By $\hat p\cdot((1/2)\bar\omega-\bar\omega)=-(\hat p\cdot\bar\omega)/2$, we must have

$$z^*_{11}=-(\hat p\cdot\bar\omega)/2\hat p_1=\frac{-\nabla u((1/2)\bar\omega)\cdot\bar\omega}{2\partial u((1/2)\bar\omega)/\partial x_{1si}}.$$

By the budget constraint for the contingent commodities, $z^*_{2i}=-z^*_{11}$. By the feasibility constraint, $z^*_{12}=-z^*_{22}=-z^*_{11}$. Hence

$$\alpha=\beta=-z^*_{11}=-z^*_{22}=\frac{\nabla u((1/2)\bar\omega)\cdot\bar\omega}{2\partial u((1/2)\bar\omega)/\partial x_{1si}}.$$

**19.D.3**　By including the consumption at $t=0$, we have $X_i=\mathbb{R}^{L(1+S)}_+$, $\omega_i\in\mathbb{R}^{L(1+S)}$, and a spot price vector $p_0=(p_{10},\dots,p_{L0})\in\mathbb{R}^L$ at $t=0$ in addition to the spot price vectors $p_s=(p_{1s},\dots,p_{Ls})\in\mathbb{R}^L$ in each state $s$ at $t=1$. Write $p=(p_0,p_1,\dots,p_S)\in\mathbb{R}^{L(1+S)}$. A contingent commodity price vector $q=(q_1,\dots,q_S)\in\mathbb{R}^S$ is as before, and the $L$ physical goods at $t=0$ and the $S$ contingent commodities are traded in the markets opened at $t=0$. The utility maximization problem (19.D.1) is now

$$\text{Max}_{{(x_{0i},x_{1i},\dots,x_{Si})\in\mathbb{R}^{L(1+S)}_+},\ (z_{1i},\dots,z_{Si})\in\mathbb{R}^S}\ U_i(x_{0i},x_{1i},\dots,x_{Si})$$

$$\text{s.t.}\quad\text{(i)}\ p_0\cdot x_{0i}+\sum_sq_sz_{si}\leq p_0\cdot\omega_{0i},$$

$$\text{(ii)}\ p_s\cdot x_{si}\leq p_s\cdot\omega_{si}+p_{1s}z_{si},\ \text{for every } s=1,\dots,S.$$

A collection formed by a price vector $q=(q_1,\dots,q_S)\in\mathbb{R}^S$ for contingent first-good commodities, a spot price vector $p_s$ for each period and state $s=0,1,\dots,S$, and, for every consumer $i$, consumption plan $z^*_i=(z^*_{1i},\dots,z^*_{Si})$ and $x^*_i=(x^*_{0i},x^*_{1i},\dots,x^*_{Si})\in\mathbb{R}^{L(1+S)}$ at each period and state, constitute a Radner equilibrium if

(i) For every $i$, the consumption plan $(z^*_i,x^*_i)$ solves the above maximization problem.

(ii) $\sum_iz^*_{si}\leq0$ for every $s=1,\dots,S$, and $\sum_ix^*_{si}\leq\sum_i\omega_{si}$ for every $s=0,1,\dots,S$.

The statement of Proposition 19.D.1 remains the same, except that the commodity bundles and price vectors now lie in $\mathbb{R}^{L(1+S)}$ and, in part (ii), the “multiplied” contingent commodity vector is now given as $(p_0,\mu_1p_1,\dots,\mu_Sp_S)$. In its proof, the definitions of the two budget sets, $B^{AD}_i$ and $B^R_i$, should be easily modified to incorporate the consumption at $t=0$ (as was done for $B^R_i$ in the above formulation of the utility maximization problem). The equivalence between the two modified budget sets can be proved just as before.

**19.D.4**　(a) The given event-tree structure implies that $S=4$, $T+1=3$, and $\mathcal{Y}_0=\{(1,2,3,4)\}$, $\mathcal{Y}_1=\{\{1,2\},\{3,4\}\}$, and $\mathcal{Y}_2=\{\{1\},\{2\},\{3\},\{4\}\}$. The consumption sets $X_i\subset\mathbb{R}^{H\cdot3\cdot4}$ and the initial endowments $\omega_i\in\mathbb{R}^{H\cdot3\cdot4}$ must satisfy the measurability constraint, which was explained in the small-type discussion at the end of Section 19.B. The admissible date-event pairs $t\mathcal{E}$ (defined in the small type discussion at the end of Section 19.D) are thus $0(1,2,3,4)$, $1(\{1,2\})$, $1(\{3,4\})$, $2(\{1\})$, $2(\{2\})$, $2(\{3\})$, and $2(\{4\})$. Denote the set of the admissible date-event pairs by $\mathcal{A}$.

An allocation $(x^*_1,\dots,x^*_I)\in X_1\times\cdots\times X_I$ and a price vector $p=(p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$, with $p_{t\mathcal{E}}\in\mathbb{R}^H_+$ for every $t\mathcal{E}\in\mathcal{A}$ constitute an Arrow-Debreu equilibrium if

(i) For every $i$, $x^*_i$ solves the maximization problem

$$\text{Max}_{x_i\in X_i}\ U_i(x_i)$$

$$\text{s.t.}\quad\sum_{t\mathcal{E}\in\mathcal{A}}p_{t\mathcal{E}}\cdot x_{t\mathcal{E}i}\leq\sum_{t\mathcal{E}\in\mathcal{A}}p_{t\mathcal{E}}\cdot\omega_{t\mathcal{E}i}.$$

(Recall that $x_{t\mathcal{E}i}$ and $\omega_{t\mathcal{E}i}$ are well defined by the measurability constraint.)

(ii) $\sum_ix^*_i\leq\sum_i\omega_i$.

(b) A collection formed by a price vector

$$q=((q_{t\mathcal{E}}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}}$$

for contingent first-good commodities, a spot price vector $p=(p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$ with $p_{t\mathcal{E}}\in\mathbb{R}^H_+$ for every $t\mathcal{E}\in\mathcal{A}$, and, for every consumer $i$, consumption plan

$$z^*_i=((z^*_{t\mathcal{E}i}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}}$$

and $x^*_i\in X_i$, constitute a Radner equilibrium if

(i) For every $i$, the consumption plans $(z^*_i,x^*_i)$ maximizes $U_i(x_i)$ with respect to $x_i\in X_i$ and $z_i=((z_{t\mathcal{E}i}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}}$ subject to the budget constraint in the small-type discussion at the end of Section 19.D.

(ii) $\sum_iz^*_{t\mathcal{E}i}(t+1,E')\leq0$ for every $t\mathcal{E}\in\mathcal{A}$ and $E'\in\mathcal{Y}_{t+1}$ with $E'\subset E$, and $\sum_ix^*_{t\mathcal{E}i}\leq\sum_i\omega_{t\mathcal{E}i}$ for every $t\mathcal{E}\in\mathcal{A}$.

Note that, since there is no predecessor at $t\mathcal{E}=0(1,2,3,4)$, the budget constraint on this admissible pairs becomes

$$p_{0\mathcal{E}}\cdot x_{0\mathcal{E}i}+\sum_{E'\in\{\{1,2\},\{3,4\}\}}q_{0\mathcal{E}}(1,E')z_{0\mathcal{E}i}(1,E')\leq p_{0\mathcal{E}}\cdot\omega_{0\mathcal{E}i}.$$

Also, since there is no successor at $t\mathcal{E}\in\{2(\{1\}),2(\{2\}),2(\{3\}),2(\{4\})\}$, the budget constraint on these pair becomes

$$p_{2\mathcal{E}}\cdot x_{2\mathcal{E}i}\leq p_{2\mathcal{E}}\cdot\omega_{2\mathcal{E}i}+q_{12\mathcal{E}}z_{1\{1,2\}i}(2,E)\ \text{for}\ E\in\{\{1\},\{2\}\},\ \text{and}$$

$$p_{2\mathcal{E}}\cdot x_{2\mathcal{E}i}\leq p_{2\mathcal{E}}\cdot\omega_{2\mathcal{E}i}+p_{12\mathcal{E}}z_{1\{3,4\}i}(2,E)\ \text{for}\ E\in\{\{3\},\{4\}\}.$$

(c) Just as in the proof of Proposition 19.D.1, it is essentially sufficient to show that the Arrow-Debreu budget set and the Radner budget set are the same, after appropriately choosing equilibrium price vectors.

For an Arrow-Debreu equilibrium price vector $p=(p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$ with $p_{t\mathcal{E}}\in\mathbb{R}^H_+$ for every $t\mathcal{E}\in\mathcal{A}$, define a price vector

$$q=((q_{t\mathcal{E}}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}}$$

for the contingent first good commodities by $q_{t\mathcal{E}}(t+1,E')=p_{1,t+1,E'}$. For $x_i\in X_i$ in the Arrow-Debreu budget set under $p$, define the transaction of the contingent first-good commodities,

$$z_i=((z_{t\mathcal{E}i}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}},$$

by the following rule: If $t=1$, then

$$z_{t\mathcal{E}i}(t+1,E')=(p_{2E'}\cdot(x_{2E'i}-\omega_{2E'i}))/p_{12E'}$$

If $t=0$ and $E'=\{1,2\}$, then

$$z_{t\mathcal{E}i}(t+1,E')=(p_{1\{1,2\}}\cdot(x_{1\{1,2\}i}-\omega_{1\{1,2\}i}))/p_{1\{1,2\}}$$

$$+\sum_{E''\in\{\{1\},\{2\}\}}q_{1\{1,2\}}(2,E'')z_{1\{1,2\}i}(2,E'')/p_{1\{1,2\}}$$

If $t=0$ and $E'=\{3,4\}$, then

$$z_{t\mathcal{E}i}(t+1,E')=(p_{1\{3,4\}}\cdot(x_{1\{3,4\}i}-\omega_{1\{3,4\}i}))/p_{1\{3,4\}}$$

$$+\sum_{E''\in\{\{3\},\{4\}\}}q_{1\{3,4\}}(2,E'')z_{1\{3,4\}i}(2,E'')/p_{1\{3,4\}}$$

It is routine to show that $x_i\in X_i$ is also in the Radner budget set attained by the transactions $z_i$ of the contingent first-good commodities. It is also routine to show that, conversely, if $x_i\in X_i$ is in the Radner budget set attained by $z_i$ under price vectors $(p,q)$, then $x_i$ is also in the Arrow-Debreu budget set.

For a Radner equilibrium price vector

$$q=((q_{t\mathcal{E}}(t+1,E'))_{E'\in\mathcal{Y}_{t+1},E'\subset E})_{t\mathcal{E}\in\mathcal{A}}$$

for the contingent first-good commodities and a spot price vector $p=(p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$ with $p_{t\mathcal{E}}\in\mathbb{R}^H_+$ for every $t\mathcal{E}\in\mathcal{A}$, define $\mu=(\mu_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$ by:

$$\mu_{t\mathcal{E}}=1\ \text{if}\ t=0,$$

$$\mu_{t\mathcal{E}}=q_{0\{1,2,3,4\}}(1,E)/p_{1,0\{1,2,3,4\}}\ \text{if}\ t=1,$$

$$\mu_{t\mathcal{E}}=(q_{1\{1,2\}}(2,E)/p_{1\{1,2\}})\mu_{1\{1,2\}}\ \text{if}\ t=2\ \text{and}\ E\in\{\{1\},\{2\}\},$$

$$\mu_{t\mathcal{E}}=(q_{1\{3,4\}}(2,E)/p_{1\{3,4\}})\mu_{1\{3,4\}}\ \text{if}\ t=2\ \text{and}\ E\in\{\{3\},\{4\}\}.$$

It is routine to show that $x_i\in X_i$ is also in the Arrow-Debreu budget set under the price vector $(\mu_{t\mathcal{E}}p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$. It is also routine to show that, if $x_i\in X_i$ is in the Arrow-Debreu budget set under the price vector $(\mu_{t\mathcal{E}}p_{t\mathcal{E}})_{t\mathcal{E}\in\mathcal{A}}$, then it is also in the Radner budget set under price vectors $(p,q)$, attained by the transaction $z_i$ of the contingent first-good commodities defined as in the previous paragraph.

**19.E.1**　Let $v_{0i}(p_0,w_{0i})$ and $v_{1i}(p_s,w_{si})$ be the indirect utility functions derived from $u_{0i}(x_{0i})$ and $u_{1i}(x_{1i})$. Suppose that, at a Radner equilibrium, we have asset prices $q=(q_1,\dots,q_K)$ and spot prices $p=(p_0,p_1,\dots,p_S)\in\mathbb{R}^{L(1+S)}$. Denote by $z^*_i\in\mathbb{R}^K$ and $x^*_i\in\mathbb{R}^{L(1+S)}$ the optimal choice of consumer $i$. Write $w^*_{0i}=p_0\cdot x^*_{0i}$ and $w^*_{si}=p\cdot x^*_{si}$ for each $s=1,\dots,S$. Assume that $w^*_{0i}>0$ and $w^*_{si}>0$ for every $s$, so that the solution is in the interior. The first-order condition is now that there exists $\alpha_i>0$ such that

$$\alpha_i=\partial v_{0i}(p_0,w^*_{0i})/\partial w_{0i},$$

$$\alpha_iq_k=\sum_s\pi_{si}(\partial v_{1i}(p_s,w^*_{si})/\partial w_{si})r_{sk}\quad\text{for every}\ k=1,\dots,K.$$

Hence, by defining $\mu=(\mu_1,\dots,\mu_S)$ by

$$\mu_s=\pi_{si}\frac{\partial v_{1i}(p_s,w^*_{si})/\partial w_{si}}{\partial v_{0i}(p_0,w^*_{0i})/\partial w_{0i}}\quad\text{for every}\ s=1,\dots,S,$$

we obtain $q_k=\sum_s\mu_sr_{sk}$.

(b) In the single good case, the first-order conditions in terms of the direct utility function is that there exists $\alpha_i>0$ such that

$$\alpha_i=u'_{0i}(x^*_{0i}),$$

$$\alpha_iq_k=\sum_s\pi_{si}u'_{1i}(x^*_{si})r_{sk}\quad\text{for every}\ k=1,\dots,K.$$

Hence, by defining $\mu=(\mu_1,\dots,\mu_S)$ by

$$\mu_s=\pi_{si}u'_{1i}(x^*_{si})/u'_{0i}(x^*_{0i})\quad\text{for every}\ s=1,\dots,S,$$

we obtain $q_k=\sum_s\mu_sr_{sk}$.

**19.E.2**　By relabeling the $S$ states if necessary, we can assume that $r_1>r_2>\dots>r_S>0$. For each $s\in\{1,\dots,S-1\}$, let $c_s\in(r_{s+1},r_s)$ and let asset $s$ be the option with strike price $c_s$. Let asset $S$ be the primary asset. Then the return matrix is

$$\begin{bmatrix}r_1-c_1 & r_1-c_2 & \dots & r_1-c_{S-1} & r_1\\ 0 & r_2-c_2 & \dots & r_2-c_{S-1} & r_2\\ \vdots & \vdots & \dots & \vdots & \vdots\\ 0 & 0 & \dots & r_{S-1}-c_{S-1} & r_{S-1}\\ 0 & 0 & \dots & 0 & r_S\end{bmatrix}$$

Since $r_s-c_s>0$ for every $s<S$ and $r_S>0$, this matrix is nonsingular. Hence the asset structure is complete.

**19.E.3**　It is sufficient to prove that if $(x_i,z_i)$ is in the budget set of the constructed Radner equilibrium, then $x_i$ is also in the budget set of the original Arrow-Debreu equilibrium. To this effect, let $(x_i,z_i)$ be as such, then $p_s\cdot(x_{si}-\omega_{si})\leq\sum_kp_{1s}z_{ki}r_{sk}$. Summing over $s$, we obtain $p\cdot(x_i-\omega_i)\leq\sum_s\sum_kp_{1s}z_{ki}r_{sk}$. But here

$$\sum_s\sum_kp_{1s}z_{ki}r_{sk}=\sum_k(\sum_sp_{1s}r_{sk})z_{ki}=\sum_kq_kz_{ki}\leq0.$$

Hence $p\cdot(x_i-\omega_i)\leq0$. Thus $x_i$ is in the budget set of the original Arrow-Debreu equilibrium.

**19.E.4**　Suppose first that $q_3>\alpha_1q_1+\alpha_2q_2$ and consider a portfolio $\bar z=(\alpha_1q_3,\alpha_2q_3,-(\alpha_1q_1+\alpha_2q_2))$. Then $q\cdot\bar z=0$. Since unlimited short sales are possible, this means that the consumers can always add $\bar z$ to any portfolio, while satisfying the budget constraint. Moreover, since $r_3=\alpha_1r_1+\alpha_2r_2$,

$$\sum_kp_{1s}r_{sk}\bar z_k=p_{1s}(r_{s1}\alpha_1q_3+r_{s2}\alpha_2q_3-r_{s3}(\alpha_1q_1+\alpha_2q_2))$$

$$=p_{1s}r_{s3}(q_3-(\alpha_1q_1+\alpha_2q_2)).$$

for each $s$. Since $r_3$ is nonnegative and nonzero, $\sum_kp_{1s}r_{sk}\bar z_k\geq0$ for every $s$ and $\sum_kp_{1s}r_{sk}\bar z_k>0$ for some $s$. By the strict monotonicity of preferences, the consumers can always increase their utility levels by adding $\bar z$ to their portfolio. However, this cannot happen at equilibrium. We must thus have $q_3\leq\alpha_1q_1+\alpha_2q_2$.

Suppose next that $q_3<\alpha_1q_1+\alpha_2q_2$. We can then show that, by subtracting $\bar z$, the consumers can always increase their utility levels, which again cannot happen at equilibrium. Hence we conclude that $q_3=\alpha_1q_1+\alpha_2q_2$.

**19.E.5**　It is sufficient to prove that if a terminal-node consumption $x_i\in\mathbb{R}^4_+$ is in the Arrow-Debreu budget set with price $p=(\lambda_b\mu_1,\lambda_b\mu_2,\lambda_c\mu_3,\lambda_c\mu_4)$, then there exists a dynamic asset trading $(z_{1ai},z_{2ai},z_{1bi},z_{2bi},z_{1ci},z_{2ci})$ such that

$$\text{(1)}\quad z_{1ai}+q_az_{2ai}\leq0$$

$$\text{(2)}\quad z_{1bi}+q_bz_{2bi}=z_{1ai}+q_bz_{2ai}$$

$$\text{(3)}\quad z_{1ci}+q_cz_{2ci}=z_{1ai}+q_cz_{2ai}$$

$$\text{(4)}\quad x_{1i}=\omega_{1i}+z_{1bi}$$

$$\text{(5)}\quad x_{2i}=\omega_{2i}+z_{1bi}+z_{2bi}$$

$$\text{(6)}\quad x_{3i}=\omega_{3i}+z_{1ci}$$

$$\text{(7)}\quad x_{4i}=\omega_{4i}+z_{1ci}+z_{2ci}$$

In fact, given such an $x_i$, we can uniquely determine $z_{1bi}$ and $z_{1ci}$ so as to satisfy (4) and (6). We can then apply (5) and (7) to uniquely determine $z_{2bi}$ and $z_{2ci}$. These values uniquely determine the left-hand sides of (2) and (3). Under the condition $q_b=q_c$, there exists a unique pair $(z_{1ai},z_{2ai})$ that satisfies both (2) and (3). It thus remains to prove that the pair $(z_{1ai},z_{2ai})$ so determined satisfies (1). From the Arrow-Debreu budget constraint and (4) through (7), we obtain

$$\lambda_b\mu_1z_{1bi}+\lambda_b\mu_2(z_{1bi}+z_{2bi})+\lambda_c\mu_3z_{1ci}+\lambda_c\mu_4(z_{1ci}+z_{2ci})\leq0.$$

Since $\mu_1+\mu_2=\mu_3+\mu_4=1$, the left-hand side is equal to

$$\lambda_b(z_{1bi}+\mu_2z_{2bi})+\lambda_c(z_{1ci}+\mu_4z_{2ci}).$$

By (2), (3), $\mu_2=q_b$, and $\mu_4=q_c$, this is equal to

$$\lambda_b(z_{1ai}+\mu_2z_{2ai})+\lambda_c(z_{1ai}+\mu_4z_{2ai}).$$

By $\lambda_b+\lambda_c=1$ and $\lambda_b\mu_2+\lambda_c\mu_4=q_a$, this is equal to $z_{1ai}+q_az_{2ai}$. Hence (1) holds.

**19.E.6**　(a) The return vector is $r=(1-0.75)r_1=(16,4,1)$. The price is $q=(1-0.75)q_1=8$.

(b) The return vector is $r=((1-0.75)\cdot64,(1-0.75)\cdot16,0)=(16,4,0)$. Hence $r=(1/4)r_1-r_2$. Hence the price is $q=(1/4)q_1-q_2=7$.

(c) The return vector is $r=((1-0.75)\cdot64,0,0)=(16,0,0)$. It is easy to check that there is no $(\alpha_1,\alpha_2)\in\mathbb{R}^2$ such that $r=\alpha_1r_1+\alpha_2r_2$. That's why this derivative asset cannot be priced by arbitrage.

(d) Write the riskless asset $r_3=(1,1,1)$ and its price $q_3=1$, then $r_3-r_1=(1,1,0)$ and $q_3-q_1=0$. Thus there is an arbitrage opportunity. Hence the derivative asset $r$ in (c) cannot be priced by arbitrage.

(e) The return vector is $r=(\text{Max}(16,1),\text{Max}(4,1),\text{Max}(1,1))=(16,4,1)$, which is the same as in (a). So its price is $q=8$.

(f) The return vector is $r=(\text{Max}(16,1),\text{Max}(4,1),\text{Max}(0,1))=(16,4,1)$, which is the same as in (e). So its price is $q=8$.

**19.F.1**　Let $(\hat p,\hat x^*_1,\dots,\hat x^*_I)\in\mathbb{R}^L\times\mathbb{R}^L\times\cdots\times\mathbb{R}^L$ be a Walrasian equilibrium of the spot economy, which exists under the standard assumptions. Define $\hat p=(\hat p,\dots,\hat p)\in\mathbb{R}^{LS}$ and $\hat x^*_i=(\hat x^*_i,\dots,\hat x^*_i)\in\mathbb{R}^{LS}$ for each $i$. This is a sunspot-free consumption. Assuming that the asset structure is the return matrix $R=(r_{sk})\in\mathbb{R}^{S\times K}$, define $c^T=\pi\cdot R\in\mathbb{R}^K$. We claim that $(\hat p,q,\hat x^*_1,\dots,\hat x^*_I)$, combined with no asset transaction at all, is a Radner equilibrium. It is sufficient to prove that if $(x_i,z_i)$ is in the budget set of this Radner equilibrium, then $\sum_s\pi_su_i(x_{si})\leq u_i(\hat x^*_i)=u_i(\hat x^*_i)$. In fact, let $(x_i,z_i)$ be as such. Then the average spot consumption $\sum_s\pi_sx_{si}\in\mathbb{R}^L$ is affordable under $\hat p$, because

$$\hat p\cdot(\sum_s\pi_sx_{si}-\omega_i)=\sum_s\pi_s(\hat p\cdot(x_{si}-\omega_i))\leq\sum_s\pi_s(\sum_kr_{sk}z_{ki})=\sum_k(\sum_s\pi_sr_{sk})z_{ki}$$

$$=\sum_kq_kz_{ki}\leq0.$$

Thus, by the utility maximization condition of the equilibrium, we have

$$u_i(\hat x^*_i)\geq u_i(\sum_s\pi_sx_{si}).$$

By the concavity, $u_i(\sum_s\pi_sx_{si})\geq\sum_s\pi_su_i(x_{si})$. Hence

$$u_i(\hat x^*_i)\geq\sum_s\pi_su_i(x_{si}).$$

**19.F.2**　The utility function $U^*_i(\cdot)$ is continuous and concave if so is the original utility function $U_i(\cdot)$. If the returns are strictly positive, then the monotonicity of $U_i(\cdot)$ implies that $U^*_i(\cdot)$ is strictly monotone. These can be proven by the same way as the proof of Exercise 6.C.4, except that the integral sign $\int$ is replaced by the summation sigh $\sum$, because, here, the number $S$ of the states is finite.

**19.F.3**　(a) Assume that there are two goods in each state. For each $i\in\{1,2\}$, let $u_i:\mathbb{R}^2_+\to\mathbb{R}$ be the Bernoulli utility function of consumer $i$ for each of the two states. For each $i\in\{1,2\}$ and $s\in\{1,2\}$, let $\omega_{si}\in\mathbb{R}^2_{++}$ be the initial endowment of consumer $i$ at state $s$. We assume that $u_i(\cdot)$ is twice continuously differentiable on $\mathbb{R}^2_{++}$, $\nabla u_i(x_i)\in\mathbb{R}^2_{++}$ and $D^2u_i(x_i)$ is negative definite for every $x_i\in\mathbb{R}^2_{++}$. We assume that $\omega_{111}=\omega_{122}$, $\omega_{121}=\omega_{112}$, $\omega_{211}=\omega_{221}$, and $\omega_{212}=\omega_{222}$. That is, the uncertainty on the endowments for good 1 is simply a swapping between the two consumers across the two states, and there is no uncertainty on the endowments for good 2. These assumptions imply that there is no aggregate uncertainty. So denote the total endowment vector by $\bar\omega$.

We can use the Edgeworth box of size $\bar\omega$ for both states.

We shall now consider the equilibria of economies with the $u_i(\cdot)$ and three different ownership assignments of the total endowment vector $\bar\omega$. Let $(x^*_{11},x^*_{12},p^*)$ be the unique equilibrium for state 1 (with initial endowment vectors $\omega_{11}$ and $\omega_{12}$), where $x^*_{11}\in\mathbb{R}^2_{++}$ is the consumption vector of consumer 1, $x^*_{12}\in\mathbb{R}^2_+$ is the consumption vector of consumer 2, and $p^*\in\mathbb{R}^2_{++}$ is a price vector. Let $(x^*_{21},x^*_{22},p^*)$ be the unique equilibrium for state 2 (with initial endowment vectors $\omega_{21}$ and $\omega_{22}$), where $x^*_{21}\in\mathbb{R}^2_+$ is the consumption vector of consumer 1 and $x^*_{22}\in\mathbb{R}^2_+$ is the consumption vector of consumer 2. Note that equilibrium price vector is equal to $p^*\in\mathbb{R}^2_{++}$, which is the same as in state 1. Finally, consider the “mean” initial endowment vectors $(1/2)\omega_{11}+(1/2)\omega_{21}$ and $(1/2)\omega_{12}+(1/2)\omega_{22}$, where the mean is taken over the two states. Let $(x^{**}_{11},x^{**}_{12},p^{**})$ be the unique equilibrium with these mean initial endowment vectors, where $x^{**}_{11}\in\mathbb{R}^2_{++}$ is the consumption vector of consumer 1, $x^{**}_{12}\in\mathbb{R}^2_+$ is the consumption vector of consumer 2, and $p^{**}\in\mathbb{R}^2_{++}$ is a price vector. These three equilibria, corresponding to the three different initial endowment vectors, are depicted in the following figure:

![Figure 19.F.3(a)](../images/chapter19/fig19F3a-edgeworth-box-three-equilibria.png)

Note that $p^*_1/p^*_2>p^{**}_1/p^{**}_2$, that is, the relative price of good 1 is higher for the first two equilibria, and thus that the allocation $(x^{**}_{11},x^{**}_{12})$ of the third equilibrium is close to the allocation $(x^*_{11},x^*_{12})$ of the first equilibrium. This implies that:

$$(1/2)u_1(x^*_{11})+(1/2)u_1(x^*_{21})>u_1(x^{**}_{11}),$$

that is, the expected utility that consumer 1 obtains from consuming $x^*_{11}$ with probability $1/2$ and $x^*_{21}$ with probability $1/2$ is higher than the utility that he obtains from consuming $x^{**}_{11}$ for sure.

By multiplying a sufficiently small positive number to $u_2(\cdot)$ if necessary, we can assume that

$$\Big((1/2)u_1(x^*_{11})+(1/2)u_1(x^*_{21})\Big)+\Big((1/2)u_2(x^*_{12})+(1/2)u_2(x^*_{22})\Big)$$

$$>u_1(x^{**}_{11})+u_2(x^{**}_{12}).$$

that is, the sum of the expected utilities of the two consumers for the first two equilibria is higher than the sum of the utilities that they obtain from the third equilibrium.

We shall now show that these three equilibria (all for the same Edgeworth box) correspond to two equilibria for the two states with and without assets.

First of all, an equilibrium without assets is simply a combination of an equilibrium for the first state and another for the second. Hence the consumption vector $(x^*_{11},x^*_{21})\in\mathbb{R}^2_{++}\times\mathbb{R}^2_{++}$ of consumer 1, the consumption vector $(x^*_{12},x^*_{22})\in\mathbb{R}^2_{++}\times\mathbb{R}^2_{++}$ of consumer 2, and the price vector $(p^*,p^*)\in\mathbb{R}^2_{++}\times\mathbb{R}^2_{++}$ constitute a unique equilibrium for the no-asset case. As for the case with two Arrow securities (contingent first good commodities), define

$$z^{**}_{si}=(1/2)(\omega_{11i}+\omega_{12i})-\omega_{1si}.$$

This is simply the deviation of the initial endowment of consumer $i$ for good 1 in state $s$ from the mean. Then $z^{**}_{1i}+z^{**}_{2i}=0$ for $i\in\{1,2\}$. Moreover, since $\omega_{111}=\omega_{122}$ and $\omega_{121}=\omega_{112}$, we have $z^{**}_{s1}+z^{**}_{s2}=0$ for each $s\in\{1,2\}$. Write $e=(1,0)\in\mathbb{R}^2$, then

$$\omega_{si}+z^{**}_{si}e=(1/2)(\omega_{11i}+\omega_{12i}).$$

Thus the transactions $z^{**}_{si}$ of the first good contingent commodities result in the mean endowment vector. We claim that the consumption plan $(x^{**}_{11},x^{**}_{21})\in\mathbb{R}^2_{++}\times\mathbb{R}^2_{++}$ and $(z^{**}_{11},z^{**}_{21})$ of consumer 1, the consumption plan $(x^{**}_{12},x^{**}_{22})\in\mathbb{R}^2_+\times\mathbb{R}^2_+$ and $(z^{**}_{12},z^{**}_{22})$ of consumer 2, the spot price vector $(p^{**},p^{**})\in\mathbb{R}^2_{++}\times\mathbb{R}^2_{++}$, and the asset price vector $q^{**}=(1,1)\in\mathbb{R}^2$ constitute a complete-market Radner equilibrium; note that both consumers are fully insured. The market-clearing condition (condition (ii) of Definition 19.E.2) follows immediately from the construction. Since the market is complete, by Proposition 19.E.2(i), in order to verify the utility maximization condition (condition (i) of Definition 19.E.2), it is sufficient to show that the above allocation constitutes an Arrow-Debreu equilibrium. But this follows from the complete insurance and $q^{**}=(1,1)$.

At the first, incomplete-market equilibrium, the utility level of consumer 1 is equal to $(1/2)u_1(x^*_{11})+(1/2)u_1(x^*_{21})$ and the utility level of consumer 2 is equal to $(1/2)u_2(x^*_{12})+(1/2)u_2(x^*_{22})$. At the second, complete-market equilibrium, the utility level of consumer 1 is equal to $u_1(x^{**}_{11})$ and the utility level of consumer 2 is equal to $u_2(x^{**}_{12})$. Hence, by our construction, the sum of the utilities at the complete-market equilibrium is smaller than the sum of the utilities at the incomplete-market equilibrium.

(b) This is just a matter of fixing up the necessary notation for all four states. For each $s\in\{1,2\}$, define $u_{s1}(\cdot)=u_1(\cdot)$ and $u_{s2}(\cdot)=u_2(\cdot)$. For each $s\in\{3,4\}$, define $u_{s1}(\cdot)=u_2(\cdot)$ and $u_{s2}(\cdot)=u_1(\cdot)$. Also define $\omega_{31}=\omega_{12}$, $\omega_{41}=\omega_{22}$, $\omega_{32}=\omega_{11}$, and $\omega_{42}=\omega_{21}$. For the purpose of presenting equilibria in (c), let's also define $x^*_{31}=x^*_{12}$, $x^*_{41}=x^*_{22}$, $x^*_{32}=x^*_{11}$, $x^*_{42}=x^*_{21}$, $x^{**}_{21}=x^{**}_{11}$, $x^{**}_{22}=x^{**}_{12}$, $x^{**}_{31}=x^{**}_{41}=x^{**}_{12}$, and $x^{**}_{32}=x^{**}_{42}=x^{**}_{11}$. Define $z^{**}_{31}=z^{**}_{12}$, $z^{**}_{41}=z^{**}_{22}$, $z^{**}_{32}=z^{**}_{11}$, $z^{**}_{42}=z^{**}_{21}$. Finally, for each $i$, define $x^*_i=(x^*_{1i},x^*_{2i},x^*_{3i},x^*_{4i})$ and likewise for $x^{**}_i$ and $z^{**}_i$.

(c) [First printing errata: We should assume explicitly that this economy has three dates $t=0,1,2$. At $t=0$, all four states are indistinguishable. At $t=1$, the first two states $s=1,2$ and the second two states $s=3,4$ become distinguishable. At $t=2$, the uncertainty is completely resolved.

(According to the notation in the small-type discussion in Section B, $\mathcal{F}_0=\{\{1,2,3,4\}\}$, $\mathcal{F}_1=\{\{1,2\},\{3,4\}\}$, and $\mathcal{F}_2=\{\{1\},\{2\},\{3\},\{4\}\}$.) We should also specify the asset structure to be introduced as follows: At $t=0$, there is no asset transaction allowed. At $t=1$ and event $\{1,2\}$, the Arrow securities for the first two states $s=1,2$ are traded. At $t=1$ and event $\{3,4\}$, the Arrow securities for the second two states $s=3,4$ are traded.] If there are no assets traded, then the consumption vectors $x^*_i$ and the spot price vector $p^*$ (for each of the four states) constitute the unique equilibrium. At this equilibrium, the utility level of consumer 1 (at $t=0$) is equal to

$$(1/4)u_{11}(x^*_{11})+(1/4)u_{21}(x^*_{21})+(1/4)u_{31}(x^*_{31})+(1/4)u_{41}(x^*_{41})$$

$$=(1/4)u_1(x^*_{11})+(1/4)u_1(x^*_{21})+(1/4)u_2(x^*_{12})+(1/4)u_2(x^*_{22}),$$

and the utility level of consumer 2 (at $t=0$) is equal to

$$(1/4)u_{12}(x^*_{12})+(1/4)u_{22}(x^*_{22})+(1/4)u_{32}(x^*_{32})+(1/4)u_{42}(x^*_{42})$$

$$=(1/4)u_1(x^*_{11})+(1/4)u_1(x^*_{21})+(1/4)u_2(x^*_{12})+(1/4)u_2(x^*_{22}).$$

If the four Arrow securities are available for trade at $t=1$, then the consumption vectors $x^{**}_i$, the portfolio plans $z^{**}_i$, the spot price vector $p^{**}$ (for each of the four states), and the asset price vector $q^{**}=(1,1)$ (for each of the two events $\{1,2\}$ and $\{3,4\}$ at $t=1$) constitute a Radner equilibrium. At this equilibrium, the utility level of consumer $i$ (at $t=0$) is equal to

$$(1/4)u_{11}(x^{**}_{11})+(1/4)u_{21}(x^{**}_{21})+(1/4)u_{31}(x^{**}_{31})+(1/4)u_{41}(x^{**}_{41})$$

$$=(1/2)u_1(x^{**}_{11})+(1/2)u_2(x^{**}_{12}),$$

and the utility level of consumer 2 (at $t=0$) is equal to

$$(1/4)u_{12}(x^{**}_{12})+(1/4)u_{22}(x^{**}_{22})+(1/4)u_{32}(x^{**}_{32})+(1/4)u_{42}(x^{**}_{42})$$

$$=(1/2)u_1(x^{**}_{11})+(1/2)u_2(x^{**}_{12}).$$

We saw in (a) that:

$$(1/2)u_1(x^*_{11})+(1/2)u_1(x^*_{21})+(1/2)u_2(x^*_{12})+(1/2)u_2(x^*_{22})$$

$$>u_1(x^{**}_{11})+u_2(x^{**}_{12}).$$

Thus both consumers get worse off after the introduction of the four Arrow securities at $t=1$.

**19.F.4**　We consider an economy with $I=2$, $L=2$, $T=1$, $S=2$, and $K=2$. We assume that there is no consumption at $t=0$. The utility functions and the initial endowments are as follows:

$$U_1(x_1)=(1/4)\ln x_{111}+(3/4)\ln x_{211}+x_{121}+x_{221},$$

$$U_2(x_2)=(3/4)\ln x_{112}+(1/4)\ln x_{212}+x_{122}+x_{222},$$

$$\omega_1=(\omega_{111},\omega_{211},\omega_{121},\omega_{221})=(1/2,3/4,1,1),$$

$$\omega_2=(\omega_{112},\omega_{212},\omega_{122},\omega_{222})=(1/2,1/4,1,1).$$

Note that if state 2 is realized, then the two physical goods are perfect substitutes. Moreover, the $U_i(\cdot)$ are quasilinear with these goods.

The return structure of the two assets are as follows: The first asset pays one unit of good 1 in both states. The second asset pays one unit of good 2 in both states. Thus, when the spot prices are $p=(p_{11},p_{21},p_{12},p_{22})$, the return matrix is given by

$$V(p)=\begin{bmatrix}p_{11}&p_{21}\\p_{12}&p_{22}\end{bmatrix}.$$

Because of the perfect substitutability, we must have $p_{12}=p_{22}$ at equilibrium. So normalize $p_{12}=p_{22}=1$. Then

$$V(p)=\begin{bmatrix}p_{11}&p_{21}\\1&1\end{bmatrix}.$$

Hence $\text{rank}\,V(p)=2$, that is, the asset structure is complete, if and only if $p_{11}\neq p_{21}$. On the other hand, $V(p)=1$, that is, (since the returns are strictly positive) it is impossible to transfer wealth across the two state, if and only if $p_{11}=p_{21}$. Note that, unlike in the case in which the returns of assets are only in amounts of a single physical good, the completeness of the asset structure depends on spot prices.

We shall now prove that there is no Radner equilibrium in this economy, by considering, separately, two possibilities of equilibrium prices, $p_{11}\neq p_{21}$ and $p_{11}=p_{21}$. So suppose first that $p_{11}\neq p_{21}$. Then the market is complete and, together with the quasilinearity, we can calculate the consumers' demands as follows:

$$x_{111}=1/4p_{11},\quad x_{211}=3/4p_{21},\quad x_{112}=3/4p_{11},\quad x_{212}=1/4p_{21}.$$

Hence, from the market clearing conditions $x_{111}+x_{112}=1/2+1/2$ and $x_{211}+x_{212}=3/4+1/4$, we obtain $p_{11}=p_{12}=1$, which is a contradiction. Thus we cannot have $p_{11}\neq p_{12}$ at equilibrium. So suppose next that $p_{11}=p_{21}$. Then no wealth transfer across the two states is possible, and hence $p=(p_{11},p_{21},1,1)$ is a Radner equilibrium price vector if and only if $(p_{11},p_{21})$ is an equilibrium of the spot economy of state 1. It is a standard Cobb-Douglas economy, so it is easy to check that we cannot have $p_{11}=p_{21}$. (In fact, $p_{11}=3/4$ and $p_{21}=1$.) This is another contradiction. Hence there is no Radner equilibrium.

**19.F.5**　(a) Let $(c^*_a,c^*_d)\in\mathbb{R}^2_+$ satisfy $c^*_a/2+c^*_d/2\leq k/2$ and

$$(1/2)U_a(c^*_a)+(1/2)U_d(c^*_d)\geq(1/2)U_a(c_a)+(1/2)U_d(c_d)$$

for every $(c_a,c_d)\in\mathbb{R}^2_+$ with $c_a/2+c_d/2\leq k/2$. We claim that if there is a full set of Arrow-Debreu markets, then an Arrow-Debreu equilibrium allocation is such that every consumer consumes $c^*_a$ units of the single consumption good when he is able and $c^*_d$ units when disabled. In fact, suppose that the contingent commodities (each of which involves a complete specification on which consumers are able and which are not) are priced so that the delivery contingent on any particular consumer's being able (that is, the portfolio so formed as to deliver one unit of the single consumption good if and only if he is able) costs $1/2$, and the delivery contingent on any particular consumer's being disable also costs $1/2$. Since a consumer can get $k$ units of the consumption good when he is able and nothing when disabled, his utility maximization problem is equivalent to the following one:

$$\text{Max}_{(c_a,c_d)\in\mathbb{R}^2_+}\ (1/2)U_a(c_a)+(1/2)U_d(c_d),$$

$$\text{s.t.}\quad c_a/2+c_d/2\leq k/2.$$

Hence $(c^*_a,c^*_d)$ is a solution. Since there are sufficiently many worker, it is always true that a half of all workers are able and the other half disabled. The budget constraint $c^*_a/2+c^*_d/2\leq k/2$ thus implies that the feasibility (market-clearing) condition is met.

(b) An insurance is the contingent commodity that is a title to receive some positive payment $t$ of the consumption good if and only if (after the realization of a state of the world) the holder claim that he is disabled. Suppose that the riskless asset (which promises an uncontigent payment of a unit of the consumption good and makes it possible for the consumers to pay the insurance fee) is also available in the market and its price is normalized to be one. An insurance payment $t^*\geq0$ and an insurance fee $q^*\geq0$ constitute a competitive insurance market equilibrium if the following two condition are satisfied:

(i) $k\geq t^*$.

(ii) For every $(t,q)\in\mathbb{R}^2_+$ with $q\geq t/2$ and $k\geq t$, we have

$$(1/2)U_a(k-q^*)+(1/2)U_d(t^*-q^*)\geq(1/2)U_a(k-q)+(1/2)U_d(t-q).$$

Condition (i) is the incentive compatibility condition. A consumer cannot get a higher consumption level by claiming that he is disabled and stop working, when he can actually work.

Condition (ii) embodies the idea of perfect competition in the insurance market industry. Namely, if this condition is met, then it is impossible to introduce a new insurance $(t,q)$, in the presence of $(t^*,q^*)$, to obtain a positive profit. To see this, we shall now prove that if it is possible to do so, then condition (ii) must fail to hold. So suppose that $(t,q)$ generates a positive profit. Then it must be preferred to $(t^*,q^*)$ and hence

$$(1/2)U_a(k-q^*)+(1/2)U_d(t^*-q^*)<(1/2)U_a(k-q)+(1/2)U_d(t-q).$$

Since $(c_a,c_d)=(k,0)$ (no insurance at all) can be attained by $(t,q)=(0,0)$,

$$(1/2)U_a(k)+(1/2)U_d(0)<(1/2)U_a(k-q)+(1/2)U_d(t-q).$$

Hence $t-q>0$. Suppose now that $k<t$. Then a buyer of this insurance can get a higher consumption level by claiming that he is disabled. Hence he would always do so and get $t-q$ units, regardless of whether he is actually disabled or not. The firm's profit is then $q-t<0$, meaning that it gets a negative profit, a contradiction. We must thus have $k\geq t$. Moreover, a buyer of the insurance works whenever he is able to do so and gets $k-q$ units when he is able and $t-q$ when disabled. The firm's expected profit is then $q-t/2$, which is assumed to be positive. That is, $q>t/2$, implying that condition (ii) is not met.

We shall now prove that the equilibrium allocation $(c^*_a,c^*_d)$ of the Arrow-Debreu markets can be attained at a competitive insurance market equilibrium. In fact, define $t^*=k-c^*_a+c^*_d$ and $q^*=k-c^*_a$. We shall first show that $(t^*,q^*)$ satisfies condition (ii). Let $(t,q)\in\mathbb{R}^2_+$ with $q\geq t/2$. Define $c_a=k-q$ and $c_d=t-q$, then $c_a/2+c_d/2=k/2-t/2-q\leq k/2$. Hence, by the definition of $(c^*_a,c^*_d)$, $(1/2)U_a(c^*_a)+(1/2)U_d(c^*_d)\geq(1/2)U_a(c_a)+(1/2)U_d(c_d)$. This implies condition (ii). As for condition (i), note that the first-order conditions of the utility maximization in (a) implies that $U'_a(c^*_a)=U'_d(c^*_d)$. The given condition on the derivative then implies that $c^*_a>c^*_d$, that is, $k-q^*>t^*-q^*$. This implies condition (i). The consumption bundle $(c^*_a,c^*_d)$ is depicted in the following figure

![Figure 19.F.5(b)](../images/chapter19/fig19F5b-insurance-demand.png)

(c) Under the new assumption, we have $c^*_a<c^*_d$, that is, $k<t^*$. Hence condition (i) is not met. Hence $(c^*_a,c^*_d)$ is not reachable at any insurance market equilibrium. (Every worker would claim disability and stop working.) Since

$$\{(k-q,t-q)\in\mathbb{R}^2_+:(t,q)\in\mathbb{R}^2_+,\ q\geq t/2,\ k\geq t\}$$

$$=\{(c_a,c_d)\in\mathbb{R}^2_+:c_a/2+c_d/2\leq k/2,\ c_a\geq c_d\},$$

the insurance market equilibrium under the new assumption is $(t^{**},q^{**})=(k,k/2)$ and the resulting consumption bundle is $(c^{**}_a,c^{**}_d)=(k/2,k/2)$. This is depicted in the following Figure 19.F.5(c).

![Figure 19.F.5(c)](../images/chapter19/fig19F5c-full-insurance-allocation.png)

The equilibrium allocation $(c^{**}_a,c^{**}_d)$ is optimal relative to the allocations the government can achieve. The reason is that, since it also cannot observe disability, the consumption allocations it can choose must belong to the set $\{(c_a,c_d)\in\mathbb{R}^2_+:c_a/2+c_d/2\leq k/2,\ c_a\geq c_d\}$ and $(c^{**}_a,c^{**}_d)$ is optimal in this set.

**19.G.1**　Let $x_i\in\mathbb{R}^{LS}_+$ for which there exists $(z_i,z_{ai})\in\mathbb{R}^K\times\mathbb{R}$ such that:

$$p\cdot(x_{si}-\omega_{si})\leq\sum_kp_{1s}r_{sk}z_{ki}+p_{1s}a_sz_{ai}$$

for every $s$, and

$$q\cdot z_i+v(a,q)z_{ai}\leq\theta_iv(a,q).$$

Since $a=\sum_k\alpha_kr_k$, the right-hand side of the first inequality is equal to $\sum_kp_{1s}r_{sk}(z_{ki}+z_{ai}\alpha_k)$. Since $v(a,q)=\sum_k\alpha_kq_k$, the second inequality is equivalent to $q\cdot(z_i+z_{ai}\alpha)\leq\theta_iv(a,q)$, where $\alpha=(\alpha_1,\dots,\alpha_K)\in\mathbb{R}^K$. Hence $x_i$ belongs to the budget set of (19.G.1) by using the portfolio $z_i+a_{ai}\alpha\in\mathbb{R}^K$.

**19.G.2**　[First printing errata: The last phrase “one consumer is significantly better off and the other is significantly worse off” should be replaced by “both consumers are significantly better off”.] Suppose that the two consumers have the same utility function $u_i(x_{1i},x_{2i})=x_{1i}x_{2i}$. Their initial endowments are $\omega_1=(1,0)$ and $\omega_2=(0,1)$. The return vector of the initial asset is $(1,0)$. Define $a=(0,1)$.

If the share of the firm is not traded, then the consumers consumption their initial endowments and their share-holdings, which are $x_1=(1,\varepsilon/2)$ and $x_2=(0,1+\varepsilon/2)$. Hence their utility levels are $u_1(x_1)=\varepsilon/2$ and $u_2(x_2)=0$. Note that $u_1(x_1)\to0$ as $\varepsilon\to0$.

If the share is traded, then the asset market is complete. It is thus sufficient to find the Arrow-Debreu equilibrium allocation, taking $(1,\varepsilon/2)$ and $(0,1+\varepsilon/2)$ as the consumers' initial endowments. The equilibrium allocation is then given by:

$$x^*_1=((1+\varepsilon)/(2+3\varepsilon),\ (1+\varepsilon)^2/(2+3\varepsilon)),$$

$$x^*_2=((1+2\varepsilon)/(2+3\varepsilon),\ (1+\varepsilon)(1+2\varepsilon)/(2-3\varepsilon)).$$

Note that $x^*_i\to(1/2,1/2)$ as $\varepsilon\to0$ for both $i=1,2$. Hence $u_i(x^*_i)\to1/4$. Hence, however small $\varepsilon$ may be, at the new equilibrium, both consumers are significantly better off. The reason is that if the share of the firm is traded, then the asset market becomes complete and the consumers can insure each other by trading the share and the initial asset. This enhanced insurance opportunity, by itself, increases their utility levels significantly, however small the associated increment in the total endowment of the economy may be.

**19.G.3**　Assume that there are $K$ assets, with return matrix $R\in\mathbb{R}^{S\times K}$. By the spanning condition, there exists an $\alpha=(\alpha_1,\dots,\alpha_K)\in\mathbb{R}^K$ such that $a=R\alpha$, that is, $a_s=\sum_s\alpha_kr_{sk}$ for each $s$.

Suppose first that $((q,q_a),p,x^*_1,\dots,x^*_I,(z^*_1,z^*_{a1}),\dots,(z^*_I,z^*_{aI}))$ be an equilibrium of the first scenario. By the no-arbitrage condition, $q_a=\sum_k\alpha_kq_k$. We shall now prove that

$$(q,p,x^*_1,\dots,x^*_I,z^*_1+(z^*_{a1}-\theta_1)\alpha,\dots,z^*_I+(z^*_{aI}-\theta_I)\alpha)$$

is an equilibrium in the second scenario. It is easy to check that the feasibility condition is satisfied. Define

$$B^1_i=\{x_i\in\mathbb{R}^S_+:\ \text{there exists }(z_i,z_{ai})\in\mathbb{R}^K\times\mathbb{R}\text{ such that }p\cdot(x_{si}-\omega_{si})\leq\sum_kr_{sk}z_{ki}+a_sz_{ai}\text{ for every }s\text{ and }q\cdot z_i+q_az_{ai}\leq q_a\theta_i\},$$

$$B^2_i=\{x_i\in\mathbb{R}^S_+:\ \text{there exists }z_i\in\mathbb{R}^K\text{ such that }p\cdot(x_{si}-\omega_{si}-\theta_ia_s)\leq\sum_kr_{sk}z_{ki}\text{ for every }s\text{ and }q\cdot z_i\leq0\}.$$

Let $x_i\in B^1_i$ and suppose that it is implemented by a portfolio $(z_i,z_{ai})\in\mathbb{R}^K\times\mathbb{R}$ in the first scenario, then it is routine to check that $x_i\in B^2_i$ and it is implemented by a portfolio $z_i+(z_{ai}-\theta_i)\alpha\in\mathbb{R}^K$. This shows that $B^1_i\subset B^2_i$ and $x^*_i$ is implemented by $z^*_i+(z^*_{ai}-\theta_i)\alpha$ in the second scenario. It thus remains to show that $B^1_i\supset B^2_i$. But if $x_i\in B^2_i$ and it is implemented by a portfolio $z_i\in\mathbb{R}^K$, then it is routine to check that $x_i\in B^1_i$ and it is implemented by a portfolio $(z_i,\theta_i)$.

Suppose next that $(q,p,x^*_1,\dots,x^*_I,z^*_1,\dots,z^*_I)$ be an equilibrium of the second scenario. Let $q_a=\sum_k\alpha_kq_k$. We shall now prove that

$$((q,q_a),p,x^*_1,\dots,x^*_I,(z^*_1,\theta_1),\dots,(z^*_I,\theta_I))$$

is an equilibrium in the first scenario. It is easy to check that the feasibility condition is satisfied. Define $B^1_i$ and $B^2_i$ as just before. Let $x_i\in B^2_i$ and suppose that it is implemented by a portfolio $z_i\in\mathbb{R}^K$ in the second scenario, then it is routine to check that $x_i\in B^1_i$ and it is implemented by a portfolio $(z_i,\theta_i)\in\mathbb{R}^K\times\mathbb{R}$ in the first scenario. This shows that $B^1_i\supset B^2_i$ and $x^*_i$ is implemented by $(z^*_i,\theta_i)$ in the first scenario. It thus remains to show that $B^1_i\subset B^2_i$. But if $x_i\in B^1_i$ and it is implemented by a portfolio $(z_i,z_{ai})\in\mathbb{R}^K\times\mathbb{R}$, then it is routine to check that $x_i\in B^2_i$ and it is implemented by a portfolio $z_i+(z_{ai}-\theta_i)\alpha\in\mathbb{R}^K$.

**19.G.4**　Let $S=2$ and, for both $i$, define $U_i:\mathbb{R}^2_+\to\mathbb{R}$ by

$$U_i(x_i)=(1/2)x^{1/2}_{1i}+(1/2)x^{1/2}_{2i}$$

and let $\omega_1=(1,0)$ and $\omega_2=(0,1)$. Let $a^1=(0,2)$ and $a^2=(2,0)$. Then

$$U_1(\omega_1-(1/2)a^1)=U_2(\omega_2+(1/2)a^2)=1.$$

$$U_1(\omega_1+(1/2)a^2)=U_2(\omega_2+(1/2)a^1)=(1/2)2^{1/2}=2^{-1/2}.$$

Hence, for both $i$, consumer $i$ prefers return vector $a^i$ and they are not unanimous in their preference for $a^1$ or $a^2$.

**19.H.1**　(a) For the first assertion, if $\sigma(\cdot)$ is completely revealing, then

$$B^{\sigma(\cdot)}_i=\{x_i\in\mathbb{R}^{2S}:\ px_{1si}+x_{2si}\leq w_i\text{ for every }s\}.$$

Thus, for every $s$, if $px_{1si}+x_{2si}\leq w_i$, then $u_{si}(x^{\sigma(\cdot)}_{si})\geq u_{si}(x_{si})$. Hence $x^{\sigma(\cdot)}_i$ is ex post optimal.

As for the second assertion, consider the following example: Let $S=2$, $\pi_{1i}=\pi_{2i}=1/2$, $p=1$, $w_i=4$, and

$$u_{1i}(x_{11i},x_{21i})=2\ln x_{11i}+x_{21i},$$

$$u_{2i}(x_{12i},x_{22i})=4\ln x_{12i}+x_{22i}.$$

Assume that $\sigma(1)=\sigma(2)$ (no information provided by $\sigma(\cdot)$). Then, for each $s$ and $i$, $u_i(x_i|\sigma(s))=3\ln x_{si}+x_{2si}$. Hence $x^{\sigma(\cdot)}_i=(3,1;3,1)$. Thus $u_{1i}(x^{\sigma(\cdot)}_i)=2\ln3+1$ and $u_{2i}(x^{\sigma(\cdot)}_i)=4\ln3+1$. But consider $x_i=(2,2;4,0)$, then $u_{1i}(x_i)=2\ln2+2$ and $u_{2i}(x_i)=4\ln4$. Thus $u_{1i}(x^{\sigma(\cdot)}_i)<u_{1i}(x_i)$ and $u_{2i}(x^{\sigma(\cdot)}_i)<u_{2i}(x_i)$. Hence $x^{\sigma(\cdot)}_i$ is not ex post optimal.

(b) This property is nothing but the definition of $x^{\sigma(\cdot)}_i$.

(c) The allocation $x^{\sigma(\cdot)}_i$ is measurable with respect to $\sigma'(\cdot)$. Thus the assertion follows from the definition of $x^{\sigma'(\cdot)}_i$.

(d) By the definition,

$$u_i(x^{\sigma'(\cdot)}_i|\sigma(s))=\sum_{s'}(\pi_{s'i}|\sigma(s))u_{s'i}(x^{\sigma'(s')}_{s'i}).$$

Denote by $\{(\pi_{s'i}|\sigma'(s))|\sigma(s)\}$ the posterior updated by $\sigma'(\cdot)$ of another posterior $(\pi_{s'i}|\sigma'(s))$ at state $s$. Then, by the law of iterated conditional expectation,

$$\sum_{s'}(\pi_{s'i}|\sigma(s))u_{s'i}(x^{\sigma'(s')}_{s'i})=\sum_{s'}((\pi_{s'i}|\sigma'(s))|\sigma(s))u_{s'i}(x^{\sigma'(s')}_{s'i}).$$

Since $\sigma'(\cdot)$ is at least as informative as $\sigma(\cdot)$,

$$\sum_{s'}((\pi_{s'i}|\sigma'(s))|\sigma(s))u_{s'i}(x^{\sigma'(s')}_{s'i})\geq\sum_{s'}((\pi_{s'i}|\sigma'(s))|\sigma(s))u_{s'i}(x^{\sigma(s')}_{s'i}).$$

By the definition, if $\sigma(s')=\sigma(s'')=\sigma(s)$, then $x^{\sigma(s')}_{s'i}=x^{\sigma(s'')}_{s''i}$. Hence

$$\sum_{s'}((\pi_{s'i}|\sigma'(s))|\sigma(s))u_{s'i}(x^{\sigma(s')}_{s'i})=\sum_{s'}(\pi_{s'i}|\sigma(s))u_{s'i}(x^{\sigma(s')}_{s'i}).$$

By the definition,

$$\sum_{s'}(\pi_{s'i}|\sigma(s))u_{s'i}(x^{\sigma(s')}_{s'i})=u_i(x^{\sigma(\cdot)}_i|\sigma(s)).$$

Thus $u_i(x^{\sigma'(\cdot)}_i|\sigma(s))\geq u_i(x^{\sigma(\cdot)}_i|\sigma(s))$.

**19.H.2**　As in the proof of Proposition 19.H.1, for each signal $\sigma(\cdot)$, define

$$B^{\sigma(\cdot)}_i=\{x_i\in\mathbb{R}^{2S}:\ p(s)\cdot x_{1si}+x_{2si}\leq w_i(s)\text{ for each }s\text{ and }x_{si}=x_{s'i}\text{ whenever }\sigma(s)=\sigma(s')\}.$$

If $\sigma'(\cdot)$ is at least as informative as $\sigma(\cdot)$, and $p(\cdot)$ and $w_i(\cdot)$ remain unaltered, then $B^{\sigma(\cdot)}_i\subset B^{\sigma'(\cdot)}_i$. Hence Proposition 19.H.1 is still valid under this set of assumptions.

**19.H.3**　For the first observation, let $x_i\in B^{\sigma(\cdot)}_i$. Then, by the definition of $x^{\sigma(\cdot)}_i$,

$$u_i(x^{\sigma(\cdot)}_{si}|\sigma(s))\geq u_i(x_{si}|\sigma(s)),$$

or equivalently, if $\sigma(s)=c\in\mathbb{R}$, then we can write

$$u_i(x^{\sigma(\cdot)}_{ci}|c)\geq u_i(x_{ci}|c)$$

by the measurability constraint. Hence, by taking the expectation over $c\in\mathbb{R}$, we obtain:

$$\sum_{c\in\sigma(\{1,\dots,S\})}(\sum_{s\in\sigma^{-1}(c)}\pi_{si})u_i(x^{\sigma(\cdot)}_{ci}|c)$$

$$\geq\sum_{c\in\sigma(\{1,\dots,S\})}(\sum_{s\in\sigma^{-1}(c)}\pi_{si})u_i(x_{ci}|c).$$

Here, by the definition of $u_i(\cdot|\sigma(s))=u_i(\cdot|c)$,

$$\sum_{c\in\sigma(\{1,\dots,S\})}(\sum_{s\in\sigma^{-1}(c)}\pi_{si})u_i(x^{\sigma(\cdot)}_{ci}|c)=\sum_s\pi_{si}u_{si}(x^{\sigma(\cdot)}_{si})=U_i(x^{\sigma(\cdot)}_i),$$

$$\sum_{c\in\sigma(\{1,\dots,S\})}(\sum_{s\in\sigma^{-1}(c)}\pi_{si})u_i(x_{ci}|c)=\sum_s\pi_{si}u_{si}(x_{si})=U_i(x_i).$$

Hence $U_i(x^{\sigma(\cdot)}_i)\geq U_i(x_i)$.

For the second observation let $x_i\in B^{\sigma(\cdot)}_i$, then $x_{si}=x_{s'i}$ whenever $\sigma(s)=\sigma(s')$. Since $\sigma(s)=\sigma(s')$ whenever $\sigma'(s)=\sigma'(s')$, $x_{si}=x_{s'i}$ whenever $\sigma'(s)=\sigma'(s')$. Thus $x_i\in B^{\sigma'(\cdot)}_i$. Hence $B^{\sigma(\cdot)}_i\subset B^{\sigma'(\cdot)}_i$.

**19.H.4**　For each $i$, if $\sigma_i=2$, then there are two possibilities: The first one is that $\beta=1$ and $\varepsilon_i=1$; the second one is that $\beta=2$ and $\varepsilon_i=-2$. By the assumption of independent distributions, both possibilities have probability $1/50$. Hence the conditional probability of $\beta=1$ given $\sigma_i=2$ is $1/2$ and that of $\beta=2$ given $\sigma_i=2$ is also $1/2$. The same argument can be applied to the case of $\sigma_i=3$ to know that the conditional probability of $\beta=1$ given $\sigma_i=3$ is $1/2$ and that of $\beta=2$ given $\sigma_i=3$ is also $1/2$. Hence, for both $n=2,3$, and for both $i=1,2$, the expected utility function remains to be

$$u_i(x_i|\sigma_i=n)=(3/2)\ln x_{1i}+x_{2i}.$$

Thus the equilibrium price of good $1$ is $3/2$.

**19.H.5**　We shall consider two cases, separately, on the value of $\beta$ (which is revealed by the pooled information equilibrium price function $\hat p(\cdot)$); and show that, in both cases, consumer $i$ with nontrivial $\varepsilon_i$ has incentive to pay a sufficiently small $\delta>0$ to know the realization of $\varepsilon_i$. We assume that consumer $i$ has no endowment of the second good. (Because of the quasilinearity, any specification of the endowment of the second good does not affect the conclusion.)

**Case 1:**　$\beta=1$.

Suppose first that consumer $i$ does not know $\varepsilon_i$, then, by $E[\varepsilon_i]=0$, his expected utility function is $u_i(x_i|\beta)=\ln x_{1i}+x_{2i}$. Hence his demand is $(1/p,p-1)$ and thus his expected utility level is $-\ln p+p-1$.

Suppose second that consumer $i$ knows $\varepsilon_i$, then his utility function (further updated by $\varepsilon_i$) is $u_i(x_i|\beta,\varepsilon_i)=(1+\varepsilon_i)\ln x_{1i}+x_{2i}$. Hence his demand is $((1+\varepsilon_i)/p,p-(1+\varepsilon_i))$ and thus his utility level is

$$(1+\varepsilon_i)\ln(1+\varepsilon_i)-(1+\varepsilon_i)\ln p+p-1-\varepsilon_i.$$

Hence his ex ante utility level (before observing $\varepsilon_i$) is the expected value of this:

$$E[(1+\varepsilon_i)\ln(1+\varepsilon_i)]-\ln p+p-1.$$

Hence the increment in the utility levels by receiving $\varepsilon_i$ is $E[(1+\varepsilon_i)\ln(1+\varepsilon_i)]$. It is easy to check that $(1+\varepsilon_i)\ln(1+\varepsilon_i)$ is a strictly convex function of $\varepsilon_i$. Thus, by Jensen's Inequality

$$E[(1+\varepsilon_i)\ln(1+\varepsilon_i)]>0.$$

Note that this does not depend on the value of $p$.

**Case 2:**　$\beta=2$.

Suppose first that consumer $i$ does not know $\varepsilon_i$, then, by $E[\varepsilon_i]=0$, his expected utility function is $u_i(x_i|\beta)=2\ln x_{1i}+x_{2i}$. Hence his demand is $(2/p,p-2)$ and thus his expected utility level is $2\ln2-2\ln p+p-2$.

Suppose second that consumer $i$ knows $\varepsilon_i$, then his utility function (further updated by $\varepsilon_i$) is $u_i(x_i|\beta,\varepsilon_i)=(2+\varepsilon_i)\ln x_{1i}+x_{2i}$. Hence his demand is $((2+\varepsilon_i)/p,p-(2+\varepsilon_i))$ and thus his utility level is

$$(2+\varepsilon_i)\ln(2+\varepsilon_i)-(2+\varepsilon_i)\ln p+p-2-\varepsilon_i.$$

Hence his ex ante utility level (before observing $\varepsilon_i$) is the expected value of this:

$$E[(2+\varepsilon_i)\ln(2+\varepsilon_i)]-2\ln p+p-2.$$

Hence the increment in the utility levels by receiving $\varepsilon_i$ is $E[(2+\varepsilon_i)\ln(2+\varepsilon_i)]-2\ln2$. It is easy to check that $(2+\varepsilon_i)\ln(2+\varepsilon_i)$ is a strictly convex function of $\varepsilon_i$. Thus, by Jensen's Inequality,

$$E[(2+\varepsilon_i)\ln(2+\varepsilon_i)]-2\ln2>0.$$

Note that this does not depend on the value of $p$.

Therefore, if

$$\delta<\text{Min}\,\{E[(1+\varepsilon_i)\ln(1+\varepsilon_i)],\ E[(2+\varepsilon_i)\ln(2+\varepsilon_i)]-2\ln2\},$$

then every consumer $i$ with nontrivial $\varepsilon_i$ is willing to pay $\delta$ (in terms of the numeraire) to know $\varepsilon_i$.

**19.H.6**　(a) Let $(p,x)$ be an Arrow-Debreu equilibrium. Since any of the six contingent commodities are perfect substitute for consumer 1 and any Arrow-Debreu equilibrium is in the interior, $p_{11}=p_{21}=p_{12}=p_{22}=p_{13}=p_{23}$. Thus $(1/2)x^{-1/2}_{1s2}=1$ for every $s$. Thus $x_{1s2}=1/4$ for every $s$. His budget constraint then implies that $x_{2s2}=\omega_{1s2}-1/4$, and the market-clearing condition implies that $x_{1s1}=\omega_{1s2}-1/4$. Thus $x_{2s1}=\omega_{21}-\omega_{1s2}+1/2$.

(b) Denote the price of the noncontingent delivery of (one unit of) good $\ell$ by $q_\ell\geq0$. Taking $(q_1,q_2)$ as given, consumer $i$ solves the following maximization problem:

$$\text{Max}_{(z_{1i},z_{2i})\in\mathbb{R}^2}\ (1/3)\sum_su_i(\omega_{1si}+z_{1i},\ \omega_{2si}+z_{2i}),$$

$$\text{s.t.}\quad q_1z_{1i}+q_2z_{2i}\leq0,$$

where $\omega_{1s1}=0$, $\omega_{2s1}=\omega_{21}$, and $\omega_{2s2}=0$ for every $s$. (We are assuming that there is no spot market open after a state occurs.)

An asset (noncontingent delivery) price vector $(q_1,q_2)$ and an asset allocation $(z^*_{11},z^*_{21};z^*_{12},z^*_{22})$ constitute an equilibrium if

(i) For each $i$, $(z^*_{1i},z^*_{2i})$ solves the above maximization problem.

(ii) $z^*_{11}+z^*_{12}\leq0$ and $z^*_{21}+z^*_{22}\leq0$.

We claim that no equilibrium allocation is Pareto optimal. To show this, note first that, by the quasilinearity, if an allocation $x$ is Pareto optimal, then $x_{1s2}=x_{2s2}=x_{3s2}=1/4$. Note second that, if an allocation $x$ is attained at an equilibrium, then

$$x_{1s2}=\omega_{1s2}+z^*_1,\ x_{2s2}=\omega_{2s2}+z^*_1,\ x_{3s2}=\omega_{3s2}+z^*_1.$$

Hence we cannot have $x_{1s2}=x_{2s2}=x_{3s2}$ (unless $\omega_{1s2}=\omega_{2s2}=\omega_{3s2}$). Thus no equilibrium allocation is Pareto optimal.

(c) If state $1$ has occurred and the asset (contingent commodity) prices are $(q_{11},q_{21})$, then the utility maximization problem is

$$\text{Max}_{(z_{11i},z_{21i})\in\mathbb{R}^2}\ u_i(\omega_{11i}+z_{11i},\ \omega_{21i}+z_{21i}),$$

$$\text{s.t.}\quad q_{11}z_{11i}+q_{21}z_{21i}\leq0.$$

If state $1$ has not occurred and the asset (noncontingent delivery) prices are $(q_{12},q_{22})$, then it is

$$\text{Max}_{(z_{12i},z_{22i})\in\mathbb{R}^2}\ (1/2)\sum_{s=2,3}u_i(\omega_{1si}+z_{12i},\ \omega_{2si}+z_{22i}),$$

$$\text{s.t.}\quad q_{12}z_{12i}+q_{22}z_{22i}\leq0.$$

An asset price vector $(q_{11},q_{21};q_{12},q_{22})$ and an asset allocation $(z^*_{11},z^*_{21};z^*_{12},z^*_{22};z^*_{11},z^*_{21};z^*_{12},z^*_{22})$ constitute an equilibrium if

(i) For each $i$, $(z^*_{11i},z^*_{21i})$ and $(z^*_{12i},z^*_{22i})$ solve the above maximization problems.

(ii) $\sum_iz^*_{\ell ji}\leq0$ for every $\ell$ and $j$.

(d) If state $1$ has occurred, then the utility maximization problem is the same as in (c). If state $1$ has not occurred, then the utility maximization problem is that of the Arrow-Debreu contingent commodity markets for states 2 and 3.

(e) Since all equilibria are in the interior, the marginal rate of substitution of consumer $i$ between any two of the six contingent commodities is equal to one. Hence the budget sets of consumer $i$ must be as follows:

In (a), $B^a_i=\{x_i\in\mathbb{R}^6_+:\ \sum_{\ell,s}x_{\ell si}\leq\sum_{\ell,s}\omega_{\ell si}\}$,

In (b), $B^b_i=\{x_i\in\mathbb{R}^6_+:\ \sum_{\ell,s}x_{\ell si}\leq\sum_{\ell,s}\omega_{\ell si}\ \text{and}\ x_{\ell1i}-\omega_{\ell1i}=x_{\ell2i}-\omega_{\ell2i}=x_{\ell3i}-\omega_{\ell3i}\ \text{for both }\ell\}$,

In (c), $B^c_i=\{x_i\in\mathbb{R}^6_+:\ \sum_\ell x_{\ell1i}\leq\sum_\ell\omega_{\ell1i},\ \sum_{\ell,s>1}x_{\ell si}\leq\sum_{\ell,s>1}\omega_{\ell si},\ \text{and}\ x_{\ell2i}-\omega_{\ell2i}=x_{\ell3i}-\omega_{\ell3i}\ \text{for both }\ell\}$,

In (d), $B^d_i=\{x_i\in\mathbb{R}^6_+:\ \sum_\ell x_{\ell1i}\leq\sum_\ell\omega_{\ell1i}\ \text{and}\ \sum_{\ell,s>1}x_{\ell si}\leq\sum_{\ell,s>1}\omega_{\ell si}\}$.

Thus $B^a_i\supset B^c_i\supset B^b_i\supset B^d_i$ and we can conclude:

(i) At all of the equilibrium allocations of (a), (b), (c), and (d), consumer 1 attains utility level $\omega_{21}$.

(ii) The equilibrium allocations of (a) and (d) are Pareto optimal. (For (d), note that there is an $x_i\in B^d_i$ such that $x_{1s2}=x_{2s2}=x_{3s2}=1/4$.)

(iii) The equilibrium allocation of (b) is Pareto optimal if and only if $\omega_{112}=\omega_{122}=\omega_{132}$.

(iv) The equilibrium allocation of (c) is Pareto optimal if and only if $\omega_{112}=\omega_{122}=\omega_{132}$.

Thus the information in (c) and (d) are socially valuable. (The important fact here is that the equilibrium prices are not changed by the introduction of information or contingent commodities, and consumer 1 attains the same utility level at every state. Nothing as in Example 19.H.1 happens in this example.)

**19.H.7**　[First printing errata: The utility function of consumer 2 in state 2 should be $2\ln x_{12}+x_{22}$.]

(a) As usual, the quasilinearity makes the necessary calculations easier. We can obtain $(\hat p_1(\varepsilon),\hat p_2(\varepsilon))=(1,6/(6+\varepsilon))$.

(b) While the utility functions of consumer 2 are as in (a), consumer 1 maximizes his expected utility function $3\ln x_{11}+x_{21}$. We can thus obtain $(\bar p_1(\varepsilon),\bar p_2(\varepsilon))=(7/6,5/(6+\varepsilon))$.

(c) If $\varepsilon=0$, then $\bar p_1(\varepsilon)=\bar p_2(\varepsilon)$ and hence consumer 1 can actually be informed by observing the spot prices. Thus $(p^*_1(\varepsilon),p^*_2(\varepsilon))=(\hat p_1(\varepsilon),\hat p_2(\varepsilon))=(1,6/(6-\varepsilon))$.

(d) If $\varepsilon=0$, then there is no rational expectations equilibrium at which consumer 1 is informed by observing the spot prices, because $\bar p_1(0)=\bar p_2(0)=1$. However, there is also no rational expectations equilibrium at which he is not informed, because $\bar p_1(\varepsilon)>1>\bar p_2(\varepsilon)$.

This example has the same nature as Example 19.H.3, in that both of them illustrates the possibility of the non-existence of a rational expectations equilibrium. A difference between the two is that, here, there is uncertainty in endowments, while, in Example 19.H.3, there is uncertainty in utility functions. In both cases, however, there is uncertainty in utility functions for excess demands. This is the uncertainty that is essential in models of rational expectations equilibrium.
