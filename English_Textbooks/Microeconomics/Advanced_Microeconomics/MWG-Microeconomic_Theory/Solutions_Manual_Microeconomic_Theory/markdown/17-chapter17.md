---
title: "Chapter 17 Solutions"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "435–505"
printed_pages: "17-1—17-71"
transcribed: "2026-12-03"
---

**17.B.1**　Suppose first that $y^*_1\leq0$, $p\cdot y^*_1=0$, and $p\geq0$. Since $Y_1=-\mathbb{R}^L_+$, $y^*_1\in Y_1$. By $p\geq0$, $p\cdot y_1\leq0$ for every $y_1\in Y_1$ and hence $p\cdot y^*_1\geq p\cdot y_1$ for every $y_1\in Y_1$.

Suppose conversely that $y^*_1\in Y_1$ and $p\cdot y^*_1\geq p\cdot y_1$ for every $y_1\in Y_1$. Since $Y_1=-\mathbb{R}^L_+$, $y^*_1\leq0$. If $p_\ell<0$ for some $\ell$, then we could make $p\cdot y_1$ as big as needed by taking $y_{\ell1}$ very small. But this is a contradiction to $p\cdot y^*_1\geq p\cdot y_1$ for every $y_1\in Y_1$. Thus $p\geq0$. Hence $p\cdot y_1\leq0$ for all $y_1\in Y_1$. Finally, since $0\in Y_1$, $p\cdot y^*_1=0$.

**17.B.2**　We shall prove property (v) by contradiction. Suppose that there exists a sequence $(p^n)_n$ such that $p^n\gg0$, $p^n\to p$, $p\neq0$, $p_\ell=0$, and the sequence $(\text{Max}\{z_1(p^n),\dots,z_L(p^n)\})_n$ in $\mathbb{R}$ does not diverge to infinity. Suppose that consumer $i$ satisfies $p\cdot\omega_i>0$. We first observe that, by the strong monotonicity, the demand of consumer $i$ at $p$ is not well defined, that is, there is no $x^*_i\in\mathbb{R}^L_+$ such that $p\cdot x^*_i=p\cdot\omega_i$ and $x^*_i\succcurlyeq_i x_i$ for every $x_i\in\mathbb{R}^L_+$ with $p\cdot x_i\leq p\cdot\omega_i$. This is because, by simply adding a positive amount of good $\ell$, whose price is zero, consumer $i$ can get better off.

Since the consumption sets $\mathbb{R}^L_+$ are bounded below and the sequence $(\text{Max}\{z_1(p^n),\dots,z_L(p^n)\})_n$ in $\mathbb{R}$ does not diverge to infinity, the sequence $(\text{Max}\{z_{1i}(p^n),\dots,z_{Li}(p^n)\})_n$ in $\mathbb{R}$, which consists of the excess demands of consumer $i$ along $(p^n)_n$, does not diverge to infinity either. Hence, by taking a subsequence if necessary, we can assume that the sequence $(z_i(p^n))_n$ is convergent. Denote its limit by $z^*_i$ and define $x^*_i=z^*_i+\omega_i$, then $x^*_i\in\mathbb{R}^L_+$ and $p\cdot x^*_i=p\cdot\omega_i$. We shall now derive $x^*_i\succcurlyeq_i x_i$ for every $x_i\in\mathbb{R}^L_+$ with $p\cdot x_i\leq p\cdot\omega_i$, which is a contradiction to the observation in the first paragraph. In fact, let $x_i\in\mathbb{R}^L_+$ and $p\cdot x_i\leq p\cdot\omega_i$. For each $n$, let $\lambda^n=p^n\cdot\omega_i/p\cdot\omega_i\geq0$; this is well defined because $p\cdot\omega_i>0$. Then $\lambda^n x_i\in\mathbb{R}^L_+$ and $p^n\cdot(\lambda^n x_i)\leq p^n\cdot\omega_i$. Thus $z_i(p^n)+\omega_i\succcurlyeq_i\lambda^n x_i$ by the definition of the excess demand function. Since $z_i(p^n)\to z^*_i$ and $\lambda^n\to1$, $z_i(p^n)+\omega_i\to x^*_i$ and $\lambda^n x_i\to x_i$. By the continuity of $\succcurlyeq_i$, we obtain $x^*_i\succcurlyeq_i x_i$.

**17.B.3**　(a) Let $(p^n)_n$ be a sequence such that $p^n\gg0$, $p^n\to p$ and $p_\ell>0$. By property (v) of Proposition 17.B.2, it is sufficient to prove that the sequence $(z_\ell(p^n))_n$ of aggregate excess demands for commodity $\ell$ is bounded. For this, it is sufficient to show that, for each $i$, the sequence $(x_{\ell i}(p^n,p^n\cdot\omega_i))_n$ is bounded. In fact, by $p_\ell>0$, $p\cdot\omega_i/p_\ell\geq0$ is well defined and $p^n\cdot\omega_i/p^n_\ell\to p\cdot\omega_i/p_\ell$ as $n\to\infty$. Hence $p^n\cdot\omega_i/p^n_\ell<p\cdot\omega_i/p_\ell+1$ for any sufficiently large $n$. Since $0\leq x_{\ell i}(p^n,p^n\cdot\omega_i)\leq p^n\cdot\omega_i/p^n_\ell$, this completes the proof. [Step 4 of the proof of Proposition 17.C.1 contains a similar proof of this fact.]

(b) We consider the case of $I=1$, $u_1(x_1)=x_{11}+x^{1/2}_{21}+x^{1/2}_{31}$, and $\omega_1=(1,2,1)$. For each $n$, define $p^n=(1/n,1/2n,1)$. Then

$$x_1(p^n,p^n\cdot\omega_1)=(n+3/2-1/4n,\ 1,\ 1/4n^2)$$

$$z(p^n)=(n+1/2-1/4n,\ -1,\ 1/4n^2-1).$$

Hence, although $p^n_2\to0$, commodity 2 remains in net supply.

**17.B.4**　We shall first prove that the profit functions $\pi_j(\cdot)$ and the supply functions $y_j(\cdot)$ are well defined. Let $r>0$ provide an upper bound for the $Y_j$ (that is, $y_{\ell j}<r$ for every $y_j\in Y_j$ and $\ell$). Let $p\gg0$ and $\bar y_j\in Y_j$, and consider the subset $\{y_j\in Y_j:\ p\cdot y_j\geq p\cdot\bar y_j\}$ of $Y_j$. Then this subset is bounded because it is included in

$$\{y_j\in Y_j:\ p\cdot\bar y_j/p_\ell-(L-1)\sum_{k\neq\ell}(p_k/p_\ell)r\leq y_{\ell j}\leq r\quad\text{for every }\ell\}.$$

Thus it is compact. Hence there is a $y^*_j\in Y_j$ such that $p\cdot y^*_j\geq p\cdot\bar y_j$ and $p\cdot y^*_j\geq p\cdot y_j$ for all $y_j\in Y_j$ with $p\cdot y_j\geq p\cdot\bar y_j$. Then $p\cdot y^*_j\geq p\cdot y_j$ for all $y_j\in Y_j$ and hence $y^*_j$ is a profit-maximizing production vector. Its uniqueness is shown in Proposition 5.C.1. Hence both $\pi_j(\cdot)$ and $y_j(\cdot)$ are well defined functions.

The homogeneity of the $\pi_j(\cdot)$ and the $y_j(\cdot)$ is also shown in Proposition 5.C.1.

Let $p^*\gg0$ and let $C$ be a compact subset of $\{p\in\mathbb{R}^L:\ p\gg0\}$ such that $p^*\in\text{Int}_{\mathbb{R}^L}C$. Let $\bar y_j\in Y_j$ and consider the subset $\{y_j\in Y_j:\ p\cdot y_j\geq p\cdot\bar y_j\ \text{for some }p\in C\}$ of $Y_j$. We now show that this is bounded. In fact, let $b\in\mathbb{R}$ satisfy $p\cdot\bar y_j\geq b$ for all $p\in C$, and $c\in\mathbb{R}$ satisfy $b/p_\ell\geq c$ for all $p\in C$. Let $d>0$ satisfy $p_k/p_\ell\geq d$ for all $p\in C$. Then, for every $y_j\in Y_j$ and $p\in C$, if $p\cdot y_j\geq p\cdot\bar y_j$, then $p\cdot y_j\geq b$ and hence

$$y_{\ell j}\geq b/p_\ell-\sum_{k\neq\ell}(p_k/p_\ell)y_{kj}\geq c-\sum_{k\neq\ell}(p_k/p_\ell)r\geq c-(L-1)dr.$$

Therefore, for every $p\in C$,

$$\{y_j\in Y_j:\ p\cdot y_j\geq p\cdot\bar y_j\}\subset\{y_j\in Y_j:\ c-(L-1)dr\leq y_{\ell j}\leq r\quad\text{for every }\ell\}.$$

Given this boundedness, we can now prove the continuity of the $y_j(\cdot)$ and the $\pi_j(\cdot)$. The subset

$$Y_j(C)=\{y_j\in Y_j:\ c-(L-1)rd\leq y_{\ell j}\leq r\quad\text{for every }\ell\},$$

is compact. Let $\hat y_j:\ C\to Y_j(C)$ be the correspondence that associates $p$ with the maximizers of $p\cdot y_j$ over $Y_j(C)$ and $\hat\pi_j:\ C\to\mathbb{R}$ be the corresponding profit function. By the theorem of the maximum (Theorem M.K.6), $\hat y_j(\cdot)$ is an upper hemicontinuous correspondence and $\hat\pi_j(\cdot)$ is a continuous function. But since $Y_j(C)\supset\{y_j\in Y_j:\ p\cdot y_j\geq p\cdot\bar y_j\}$ for every $p\in C$, $\hat y_j(p)=y_j(p)$ and $\hat\pi_j(p)=\pi_j(p)$ for every $p\in C$. Thus both $y_j(\cdot)$ and $\pi_j(\cdot)$ are continuous functions at $p^*$. Since the choice $p^*\gg0$ has been arbitrarily chosen, this shows that both $y_j(\cdot)$ and $\pi_j(\cdot)$ are continuous functions everywhere on $\{p\in\mathbb{R}^L:\ p\gg0\}$.

Properties (i) and (ii) of Proposition 17.B.2 for the production inclusive aggregate excess demand function are immediate consequences of the homogeneity and the continuity we established in the preceding paragraphs.

For property (iii), simply note that

$$\sum_i(p\cdot\omega_i+\sum_j\theta_{ij}\pi_j(p))-\sum_i p\cdot\omega_i-\sum_j p\cdot y_j(p)$$

$$=\sum_i p\cdot\omega_i+\sum_j\pi_j(p)-\sum_i p\cdot\omega_i-\sum_j\pi_j(p)=0.$$

As for (iv), let $r>0$ provide an upper bound for the $Y_j$ and a lower bound for the $X_i$, then, for every $\ell$ and $p$, $\bar z_\ell(p)>-rL-\sum_i\omega_{\ell i}-rJ$.

Finally, we shall establish (v). Let $(p^n)_n$ be a sequence such that $p^n\gg0$, $p^n\to p$, $p\neq0$, and $p_\ell=0$ for some $\ell$. Since there exists a $\bar y\in Y$ such that $\sum_i\omega_i+\bar y\in\mathbb{R}^L_{++}$, we have $\sum_i p\cdot\omega_i+\sum_j\pi_j(p)\geq p\cdot(\sum_i\omega_i+\bar y)>0$. (Although we do not have $p\gg0$, $\pi_j(p)$ can still be defined as the supremum of the profits $p\cdot y_j$ for $y_j\in Y_j$, because $Y_j$ is bounded above.) Since

$$\sum_i p\cdot\omega_i+\sum_j\pi_j(p)=\sum_i(p\cdot\omega_i+\sum_j\theta_{ij}\pi_j(p)),$$

there is a consumer $i$ such that $p\cdot\omega_i+\sum_j\theta_{ij}\pi_j(p)>0$. For such $i$, we can show that $\text{Max}\{z_{1i}(p^n),\dots,z_{Li}(p^n)\}\to\infty$, as in Exercise 17.B.2. Since

$$\bar z_\ell(p^n)>z_{\ell i}(p^n)-r(L-1)-\sum_i\omega_{\ell i}-rJ$$

for every $\ell$, we also have $\text{Max}\{\bar z_1(p^n),\dots,\bar z_L(p^n)\}\to\infty$.

**17.B.5**　By the Shephard's Lemma (Proposition 5.C.2(vi)), for each $j$ and $p$, $\nabla c_j(p)$ represents the input demand of firm $j$ at $p$ for unit output. Define a function $a_j:\ \{p\in\mathbb{R}^L:\ p\gg0\}\to\mathbb{R}^L$ by

$$a_j(p)=\begin{cases}1&\text{if good }\ell\text{ is the output of firm }j,\\ \nabla c_j(p)&\text{if good }\ell\text{ belongs to the domain of }c_j(\cdot),\\ 0&\text{otherwise.}\end{cases}$$

Then a pair $(p,\alpha)$ formed by a price vector $p\gg0$ and a vector $\alpha\in\mathbb{R}^J_+$ of activity level constitute an equilibrium if and only if they solve

$$z(p)-\sum_j\alpha_j a_j(p)=0$$

and

$$p\cdot a_j(p)\leq0,\quad \alpha_j(p\cdot a_j(p))=0\quad\text{for all }j.$$

**17.B.6**　Let $(x,p)$ be an equilibrium in the sense of this exercise. For each $i$, let $y^*_i\in Y$ solve the maximization problem of consumer $i$ together with $v^*_i$. Define $y^*=\sum_i y^*_i$, then $y^*\in Y$ because $Y$ is a convex cone. For each $i$, define $x^*_i=v^*_i+y^*_i\in X$. Write $x^*=(x^*_1,\dots,x^*_I)$. We shall show that $(x^*,y^*,p)$ is a Walrasian equilibrium.

First of all, since $\sum_i y^*_i=\sum_i\omega_i$, we have $\sum_i x^*_i=\sum_i\omega_i+y^*$.

Denote $e=(1,\dots,1)\in\mathbb{R}^L$. Note that, by the monotonicity of preferences, $p\cdot e>0$; otherwise, the consumers can always get better off simply by adding $e$ to $v^*_i$ (without changing the production plans $y^*_i$), whose price is nonpositive.

We shall prove that $p\cdot y^*_i\geq0$ for every $i$. Define $v_i=-(p\cdot y^*_i/p\cdot e)e+y^*_i$, then $p\cdot v_i=0$. Thus $v^*_i+v_i$ satisfies the budget constraint. Hence if this vector is chosen and no production is carried out (that is, $y_j=0$), then the resulting consumption is

$$v^*_i+v_i=(v^*_i+y^*_i)-(p\cdot y^*_i/p\cdot e)e=x^*_i-(p\cdot y^*_i/p\cdot e)e.$$

Since $(v^*_i,y^*_i)$ is maximal for $\Sigma_i$, we must have $x^*_i\succcurlyeq_i x^*_i-(p\cdot y^*_i/p\cdot e)e$. By the monotonicity, $p\cdot y^*_i\geq0$. Thus $p\cdot y^*\geq0$.

We shall next prove that $p\cdot y\leq0$ for every $y\in Y$. Let $y\in Y$. Define $v=(p\cdot y/p\cdot e)e-y$, then $p\cdot v=0$. Thus, $v^*_i+v$ satisfies the budget constraint. Also, we have $y^*_i+y\in Y$ because $Y$ is a convex cone. Hence if the choice $v^*_i+v$ and the production plan $y^*_i+y$ are combined, then the resulting consumption is

$$(v^*_i+v)+(y^*_i+y)=x^*_i+(p\cdot y/p\cdot e)e.$$

Since $(v^*_i,y^*_i)$ is maximal for $\Sigma_i$, we must have $x^*_i\succcurlyeq_i x^*_i+(p\cdot y/p\cdot e)e$. By the monotonicity, $p\cdot y\leq0$.

The profit maximization condition of a Walrasian equilibrium is therefore established. To establish the utility maximization condition, note that, since $p\cdot y\leq0$ for every $y\in Y$,

$$\{v_i+y_i\in\mathbb{R}^L_+:\ p\cdot v_i\leq p\cdot\omega_i\ \text{and }y_i\in Y\}=\{x_i\in\mathbb{R}^L_+:\ p\cdot x_i\leq p\cdot\omega_i\}.$$

Hence $p\cdot x^*_i\leq p\cdot\omega_i$ and $x^*_i$ is maximal for $\succcurlyeq_i$ in $\{x_i\in\mathbb{R}^L_+:\ p\cdot x_i\leq p\cdot\omega_i\}$.

A possible interpretation of this implication is that if a single convex, constant returns to scale (in fact, additivity suffices) production set $Y$ is accessible to every consumer, then the profit maximization is a consequence of their utility maximization. This result thus gives a justification for the assumption of profit maximization (to the extent that utility maximization is justified).

**17.C.1**　Let $p\in\Delta$, $q'\in f(p)$, $q''\in f(p)$, and $\lambda\in[0,1]$. We consider two cases, $p\in\text{Interior }\Delta$ and $p\in\text{Boundary }\Delta$, separately.

Let $p\in\text{Interior }\Delta$, then, for every $q\in\Delta$,

$$z(p)\cdot((1-\lambda)q'+\lambda q'')=(1-\lambda)z(p)\cdot q'+\lambda z(p)\cdot q''$$

$$\geq(1-\lambda)z(p)\cdot q+\lambda z(p)\cdot q=z(p)\cdot q.$$

Hence $(1-\lambda)q'+\lambda q''\in f(p)$.

Let $p\in\text{Boundary }\Delta$. If $p_\ell>0$, then $q'_\ell=q''_\ell=0$ and hence $(1-\lambda)q'_\ell+\lambda q''_\ell=0$. Hence $(1-\lambda)q'+\lambda q''\in f(p)$.

**17.C.2**　For each positive integer $n$, we let $\Delta^n=\{p\in\Delta:\ p_\ell\geq1/n\}$.

Step 1: For each $n$, there exists $r^n>0$ such that $z(p)\subset[-r^n,\ r^n]^L$ for every $p\in\Delta^n$. This is an immediate consequence of property (i) and the compactness of $\Delta^n$.

Step 2: Construction of the fixed-point correspondences. For each $n$, define $f^n:\Delta^n\times[-r^n,\ r^n]^L\to\Delta^n\times[-r^n,\ r^n]^L$ by

$$f^n(p,z)=\{q\in\Delta^n:\ z\cdot q\geq z\cdot q'\quad\text{for every }q'\in\Delta^n\}\times z(p).$$

Step 3: The fixed-point correspondences are convex-valued and upper hemicontinuous. This can be proved as in Step 4 of the proof of Proposition 17.C.1, by property (i), and the convex-valuedness of $z(\cdot)$.

Step 4: For each $n$, $f^n(\cdot)$ has a fixed point. This follows from Step 3 and Kakutani's fixed-point theorem. Denote it by $(p^n,z^n)$, then $p^n\cdot z^n\geq p\cdot z^n$ for every $p\in\Delta^n$ and $z^n\in z(p^n)$. By (iii), $p^n\cdot z^n=0$ and hence $p\cdot z^n\leq0$ for every $p\in\Delta^n$. Define

$$\Pi^n=\{z\in\mathbb{R}^L:\ p\cdot z\leq0\quad\text{for every }p\in\Delta^n\quad\text{and }z_\ell\geq-s\quad\text{for every }\ell\},$$

then $\Pi^n\supset\Pi^{n+1}$, $z^n\in\Pi^n$, and hence $z^n\in\Pi^N$ for every $N$ and $n\geq N$. Moreover, each $\Pi^n$ is bounded; to show this, let $z\in\Pi^n$ and, for every $\ell$, $q^\ell=(q^\ell_1,\dots,q^\ell_L)$ be the vector in $\Delta^n$ whose $\ell$th coordinate is equal to $1-(L-1)/n$ and the other coordinates are equal to $1/n$. Then

$$(1-(L-1)/n)z_\ell=q^\ell_\ell z_\ell=\sum_{k\neq\ell}q^\ell_k(-z_k)\leq\Big(\sum_{k\neq\ell}q^\ell_k\Big)s=(L-1)s/n.$$

Hence

$$-s\leq z_\ell\leq\frac{(L-1)s/n}{1-(L-1)/n}=\frac{L-1}{n-L+1}s.$$

Thus the sequence $(z^n)$ is bounded.

Step 5: The sequence $(p^n)_n$ in $\Delta$ has a subsequence converging to a price vector in Interior $\Delta$. Since $\Delta$ is compact, it has a subsequence converging to a price vector $p^*\in\Delta$. By (v) and the boundedness of $(z^n)$, $p^*$ must belong to Interior $\Delta$. Therefore, by taking a subsequence if necessary, we can assume that $p^n\to p^*\in\text{Interior }\Delta$ and $z^n\to z^*\in\mathbb{R}^L$.

Step 6: The limit $p^*$ is a Walrasian equilibrium price vector. Since $z^*\in\Pi^n$ for all $n$, the upper bounds $\frac{L-1}{n-L+1}s$ for the $\Pi^n$ obtained in Step 4 imply that $z^*\leq0$. By (i), $z^*\in z(p^*)$. By (iv), $z^*=0$.

**17.C.3**　(a) For example, if we take $t_{11}=t_{21}=t_{12}=0$ and $t_{22}>0$, then an equilibrium in an Edgeworth box looks like the following figure.

![Figure 17.C.3(a)](../images/chapter17/fig17-C-3-a.png)

As we can see in this figure, the relative prices the consumers are faced with can be different, and hence an equilibrium with the taxes need not be a Pareto optimum.

(b) [First printing errata: The phrase “Apply Proposition 17.C.1” should really be “Apply the idea of Proposition 17.C.1.”] For each $i$, define $\tau_i:\mathbb{R}^L_+\to\mathbb{R}^L_+$ by

$$\tau_i(x_i)=(x_{1i}/(1+t_{1i}),\ \dots,\ x_{Li}/(1+t_{Li}))$$

for every $x_i\in\mathbb{R}^L_+$. For each $i$, define another preference $\succcurlyeq^\tau_i$ on $\mathbb{R}^L_+$ by the following rule: For each $x_i\in\mathbb{R}^L_+$ and $y_i\in\mathbb{R}^L_+$, $x_i\succcurlyeq^\tau_i y_i$ if and only if $\tau_i(x_i)\succcurlyeq_i\tau_i(y_i)$. Denote by $x^\tau_i(p,w_i)$ the Walrasian demand function of $\succcurlyeq^\tau_i$ and by $x^t_i(p,w_i)$ the demand function of consumer $i$ under the budget constraint $B_i(p,w_i)$. Then

$$x^t_i(p,w_i)=\tau_i(x^\tau_i(p,w_i))$$

For every $(p,w_i)$, because, for every $x_i\in\mathbb{R}^L_+$, $\tau_i(x_i)\in B_i(p,w_i)$ if and only if $p\cdot x_i\leq w_i$. For each $p\gg0$ and $r\geq0$, define

$$z^t_i(p,r)=x^t_i(p,\ p\cdot\omega_i+r)-\omega_i.$$

This is the excess demand function of consumer $i$ under the budget constraint with the tax rates $t_{\ell i}$ and rebate $r$. Define $z^t(p,r)=\sum_iz^t_i(p,r)$. This is the aggregate excess demand function. Note that if $p$ is an equilibrium price vector and $r$ is the associated tax rebate for each consumer, then $z^t(p,r)=0$.

We shall now show that, conversely, if a price vector $p$ and the associate tax rebate $r$ satisfies $z^t(p,r)=0$, then they constitute an equilibrium with taxes. In fact, then, $\sum_ix^t_i(p,\ p\cdot\omega_i+r)=\sum_i\omega_i$. Moreover,

$$\sum_{\ell i}t_{\ell i}p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r)$$

$$=\sum_{\ell i}(1+t_{\ell i})p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r)-\sum_{\ell i}p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r).$$

By the budget constraints, the first term is equal to $p\cdot(\sum_i\omega_i)+Ir$. The second term is equal to

$$\sum_{\ell i}p_\ell(z^t_{\ell i}(p,r)+\omega_{\ell i})=p\cdot z^t(p,r)+p\cdot(\sum_i\omega_i)=p\cdot(\sum_i\omega_i).$$

Hence $\sum_{\ell i}t_{\ell i}p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r)=Ir$. Thus $p$ is an equilibrium price vector and $r$ is the associated rebate for each consumer if and only if $z^t(p,r)=0$.

To prove the existence of an equilibrium along the line of Proposition 17.C.1, note first that the aggregate excess demand function $z^t(\cdot)$ with taxes does not satisfy Walras' law. (That is, $p\cdot z^t(p,r)\neq0$.) So we modify $z^t(\cdot)$ to satisfy Walras' law: Define

$$z^w(p,r)=z^t(p,r)-(p\cdot z^t(p,r)/p\cdot p)p\in\mathbb{R}^L,$$

then $p\cdot z^w(p,r)=0$ for every $(p,r)$. Just like the original excess demand function $z^t(\cdot)$, this modified excess demand function $z^w(\cdot)$ is continuous (in both $p$ and $r$). Moreover, for each fixed $r\geq0$, $z^w(\cdot,r)$ satisfies properties (iv) and (v) of Proposition 17.B.2. For this, since $z^t(\cdot,r)$ satisfies these properties, it is sufficient to prove that $p\cdot z^t(p,r)$ is bounded above. But this follows from

$$p\cdot z^t(p,r)=p\cdot\Big(\sum_ix^t_i(p,\ p\cdot\omega_i+r)-\sum_i\omega_i\Big)$$

$$\leq\sum_ip\cdot x^t_i(p,\ p\cdot\omega_i+r)=p\cdot(\sum_i\omega_i)+Ir$$

$$\leq(\text{Max}\{\sum_i\omega_{\ell i}:\ \ell=1,\dots,L\})+Ir.$$

Note also that if a price vector $p$ and a rebate $r$ satisfies $z^w(p,r)=0$ and $p\cdot z^t(p,r)=0$, then they constitute an equilibrium with taxes. In fact, then $z^w(p,r)=z^t(p,r)$ and hence $z^t(p,r)=0$.

To construct the correspondence to which the fixed-point theorem is to be applied, define $\Delta=\{p\in\mathbb{R}^L_+:\ \sum_\ell p_\ell=1\}$. Let

$$\bar t=\text{Max}\{t_{\ell i}:\ \ell=1,\dots,L\ \text{and }i=1,\dots,I\}$$

and let $\bar r>0$ satisfy

$$(1/(1+\bar t))\bar r-(\bar t/(1+\bar t))p\cdot(\sum_i\omega_i)>0.$$

We shall now prove that $p\cdot z^t(p,r)>0$ for every $r\geq\bar r$. In fact,

$$p\cdot z^t(p,r)=\sum_{\ell i}p_\ell(x^t_{\ell i}(p,\ p\cdot\omega_i+r)-\omega_{\ell i})$$

$$=\sum_{\ell i}p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r)-\sum_{\ell i}p_\ell\omega_{\ell i}$$

$$\geq(1+\bar t)^{-1}\sum_{\ell i}(1+t_{\ell i})p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i+r)-p\cdot(\sum_i\omega_i)$$

$$=(1+\bar t)^{-1}(p\cdot(\sum_i\omega_i)+Ir)-p\cdot(\sum_i\omega_i)$$

$$=(1/(1+\bar t))r-(\bar t/(1+\bar t))p\cdot(\sum_i\omega_i)>0.$$

Now define a correspondences $f:\Delta\times[0,\bar r]\to\Delta$ by

$$f(p,r)=\{q\in\Delta:\ z^w(p,r)\cdot q\geq z^w(p,r)\cdot q'\quad\text{for all }q'\in\Delta\}\quad\text{if }p\in\text{Interior }\Delta,$$

$$f(p,r)=\{q\in\Delta:\ p\cdot q=0\}\quad\text{if }p\in\text{Boundary }\Delta.$$

Note that we cannot have $p\in f(p,r)$ for $p\in\text{Boundary }\Delta$. Also, since $z^w(\cdot)$ is continuous (in both $p$ and $r$) and $z^w(\cdot,r)$ satisfies properties (iii), (iv) and (v) of Proposition 17.B.2, we can prove just as in the proof of Proposition 17.C.1 that $f(\cdot)$ is convex-valued and upper hemicontinuous. (The proof for upper hemicontinuity can be made easier by establishing this property with respect to $p$ and $r$ separately.) Define then another correspondence $g:\Delta\times[0,\bar r]\to[0,\bar r]$ by

$$g(p,r)=\{s\in[0,\bar r]:\ p\cdot z^t(p,r)s\geq p\cdot z^t(p,r)s'\quad\text{for all }s'\in[0,\bar r]\}.$$

Note that we cannot have $\bar r\in g(p,\bar r)$ because $p\cdot z^t(p,\bar r)>0$. We cannot have $0\in g(p,0)$ either, because $p\cdot z^t(p,0)=-\sum_{\ell i}t_{\ell i}p_\ell x^t_{\ell i}(p,\ p\cdot\omega_i)<0$. It is easy to check that $g(\cdot)$ is convex-valued and upper hemicontinuous.

We shall now prove that the a fixed point of the product correspondence

$$(f\times g):\ \Delta\times[0,\bar r]\to\Delta\times[0,\bar r],$$

which maps $(p,r)$ to $f(p,r)\times g(p,r)$, constitutes an equilibrium with taxes. In fact, if $(p^*,r^*)\in f(p^*,r^*)\times g(p^*,r^*)$, then $p^*\in f(p^*,r^*)$ and $r^*\in g(p^*,r^*)$. Hence $p^*\gg0$ and $r^*\in(0,\bar r)$. Thus $z^w(p^*,r^*)=0$ and $p^*\cdot z^t(p^*,r^*)=0$. Hence, as we argued before, $z^t(p^*,r^*)=0$ and $p^*$ is an equilibrium price vector and $r^*$ is the associated rebate.

Finally, the product correspondence $(f\times g)(\cdot)$ is convex-valued and upper hemicontinuous because so are $f(\cdot)$ and $g(\cdot)$. Thus the existence of a fixed point is guaranteed. This completes the proof of the existence of an equilibrium.

(c) [First Printing Errata: On the right-hand side of the equation defining $B_i(p,T_i)$, $p_{\ell i}$ should be replaced by $p_\ell$.] In this case, a budget set has a kink at a consumption $x_i\in\mathbb{R}^L_+$ with $x_{\ell i}=\omega_{\ell i}$ if $t_\ell>0$. Here is an example in which $0<t_{1i}<1$, $0<t_{2i}<1$, and $T_i>0$. (If $t_\ell\geq1$, then the consumers will not increase his disposal wealth by selling their initial endowments of commodity $\ell$. In the case of $L=2$, therefore, the budget line will then have nonnegative slope at $x_i$ with $x_{\ell i}>\omega_{\ell i}$.)

![Figure 17.C.3(c)](../images/chapter17/fig17-C-3-c.png)

(d) Denote the buying tax rate for good $\ell$ by $t^b_\ell\geq0$ and the selling tax rate for good $\ell$ by $t^s_\ell\geq0$. The budget set $B_i(p,T_i)$ is then equal to

$$\{x_i\in\mathbb{R}^L_+:\ p\cdot(x_i-\omega_i)+\sum_\ell t^b_\ell p_\ell\text{Max}\{x_{\ell i}-\omega_{\ell i},\ 0\}$$

$$+\sum_\ell t^s_\ell p_\ell\text{Max}\{\omega_{\ell i}-x_{\ell i},\ 0\}\leq T_i\}.$$

(e) The existence of an equilibrium for the modification in (c) can be guaranteed by applying the proof of Proposition 17.BB.2. The key fact in this application is that the game-theoretic approach to the existence of an equilibrium allows the budget sets to be different among consumers and to have kinks. The details, such as checking convex-valuedness and upper hemicontinuity, are almost identical as the proof, so we omit them here.

**17.C.4**　(a) According to the rule, the consumers' after-tax wealths are

$$p\cdot\omega_1-(1/2)\{p\cdot\omega_1-(1/2)p\cdot(\omega_1+\omega_2)\}=p\cdot\{(3/4)\omega_1+(1/4)\omega_2\},$$

$$p\cdot\omega_2-(1/2)\{p\cdot\omega_2-(1/2)p\cdot(\omega_1+\omega_2)\}=p\cdot\{(1/4)\omega_1+(3/4)\omega_2\}.$$

Hence, by $\omega_1=(1,2)$ and $\omega_2=(2,1)$, the after-tax wealths are $(5/4)p_1+(7/4)p_2$ and $(7/4)p_1+(5/4)p_2$.

(b) Because of the after-taxes wealths in (a), the after-tax aggregate excess demand function is equal to the standard aggregate excess demand function of the economy in which the initial endowment of consumer 1 is equal to $(3/4)\omega_1+(1/4)\omega_2$ and that of consumer 2 is $(1/4)\omega_1+(3/4)\omega_2$. It thus satisfies the conditions in Proposition 17.C.1.

**17.C.5**　(a) Let $x_i\in\mathbb{R}^L_+$ and $x'_i\in\mathbb{R}^L_+$. Suppose that $x_i\succcurlyeq^*_i x'_i$ does not hold. Then, by the definition of $\succcurlyeq^*_i$, there exists a $y'_i\in Y_i$ with $x'_i+y'_i\in\mathbb{R}^L_+$ such that for every $y_i\in Y_i$ with $x_i+y_i\in\mathbb{R}^L_+$, we do not have $x_i+y_i\succcurlyeq_i x'_i+y'_i$. By the completeness of the original preference $\succcurlyeq_i$, we then have $x'_i+y'_i\succcurlyeq_i x_i+y_i$. By the definition of $\succcurlyeq^*_i$, we then have $x'_i\succcurlyeq^*_i x_i$. Thus $\succcurlyeq^*_i$ is complete.

Let $x_i\in\mathbb{R}^L_+$, $x'_i\in\mathbb{R}^L_+$, and $x''_i\in\mathbb{R}^L_+$. Suppose that $x_i\succcurlyeq^*_i x'_i$ and $x'_i\succcurlyeq^*_i x''_i$. Let $y''_i\in Y_i$. Then, by the definition of $\succcurlyeq^*_i$, there exists a $y'_i\in Y_i$ with $x'_i+y'_i\in\mathbb{R}^L_+$ such that $x'_i+y'_i\succcurlyeq_i x''_i+y''_i$, and there also exists a $y_i\in Y_i$ such that $x_i+y_i\succcurlyeq_i x'_i+y'_i$. By the transitivity of the original preference $\succcurlyeq_i$, this means that $x_i+y_i\succcurlyeq_i x''_i+y''_i$. By the definition of $\succcurlyeq^*_i$, we have $x_i\succcurlyeq^*_i x''_i$. Hence $\succcurlyeq^*_i$ is transitive.

(b) Let $x_i\in\mathbb{R}^L_+$, $x'_i\in\mathbb{R}^L_+$, and $\lambda\in[0,1]$. Suppose that $x'_i\succcurlyeq^*_i x_i$ and $x''_i\succcurlyeq^*_i x_i$. Let $y_i\in Y_i$. Then, by the definition of $\succcurlyeq^*_i$, there exists a $y'_i\in Y_i$ such that $x'_i+y'_i\in\mathbb{R}^L_+$ and $x'_i+y'_i\succcurlyeq_i x_i+y_i$, and there also exists a $y''_i\in Y_i$ such that $x''_i+y''_i\in\mathbb{R}^L_+$ and $x''_i+y''_i\succcurlyeq_i x_i+y_i$. By the convexity of the original preference $\succcurlyeq_i$, this means that

$$\lambda(x'_i+y'_i)+(1-\lambda)(x''_i+y''_i)=(\lambda x'_i+(1-\lambda)x''_i)+(\lambda y'_i+(1-\lambda)y''_i)\succcurlyeq_i x_i+y_i.$$

Since and $\lambda y'_i+(1-\lambda)y''_i\in Y_i$ by the convexity of $Y_i$, the definition of $\succcurlyeq^*_i$ implies that $\lambda x'_i+(1-\lambda)x''_i\succcurlyeq^*_i x_i$. Hence $\succcurlyeq^*_i$ is convex.

(c) Assume that, among the $L$ goods, the first $M$ goods are the marketed goods and the last $L-M$ goods are the non-marketed household goods. We say that a price vector $p\in\mathbb{R}^M$ and an allocation $(x^*_1,\dots,x^*_I)$ for the marketed goods constitute an equilibrium if they constitute a standard Walrasian equilibrium in a pure exchange economy $\big(\{\mathbb{R}^M_+,\succcurlyeq^*_i\}_{i=1}^I,\{\omega_i\}_{i=1}^I\big)$ with $M$ goods. By the definition of the $\succcurlyeq^*_i$, this means that the consumers maximize preferences by using the household technology $Y_i$ and the marketed goods $x^*_i$ as inputs. This is an instance in which a non-Walrasian model can be reduced to a Walrasian one of Sections B and C after some modification, so that the results in these sections are also applicable to non-Walrasian settings.

**17.C.6**　We are going to draw the images of the aggregate excess demand functions $z(\cdot)$ just like the offer curve of a consumer, except that the initial endowment has been displaced to the origin. Any equilibrium then corresponds to a price vector at which the graph intersects the origin. (Note however that, unlike the offer curves of consumers, the image of an aggregate excess demand function may intersect the origin more than once.)

Here is an example to show that condition (i) is indispensable:

![Figure 17.C.6.1](../images/chapter17/fig17-C-6-1.png)

Here is an example to show that condition (iii) is indispensable:

![Figure 17.C.6.2](../images/chapter17/fig17-C-6-2.png)

Here is an example to show that condition (iv) is indispensable. Note that we have taken the example so that as $p^n\to(0,1)$, $z_2(p^n)\to\infty$.

![Figure 17.C.6.3](../images/chapter17/fig17-C-6-3.png)

Here is an example to show that condition (v) is indispensable:

![Figure 17.C.6.4](../images/chapter17/fig17-C-6-4.png)

Condition (ii) is not included in the list because it is dispensable. That is, even if (ii) is not satisfied, the existence of an equilibrium price vector is guaranteed as long as the given function $z:\mathbb{R}^L_{++}\to\mathbb{R}^L$ satisfies the other four conditions on the restricted domain $\mathbb{R}^L_{++}\cap\Delta$ of normalized price vectors.

**17.D.1**　From the first-order conditions, for any normalized price vector $p=(p_1,1)$ with $p_1>0$,

$$z_{11}(p_1,1)=\frac{p_1}{p_1+(p_1/2)^{1/(1-\rho)}}-1\quad\text{and}\quad z_{12}(p_1,1)=\frac{1}{p_1+(2p_1)^{1/(1-\rho)}}.$$

It is then easy to check that $z_{11}(1,1)+z_{12}(1,1)=0$. Hence $p=(1,1)$ is an equilibrium price vector. Also, the derivative $\partial z_1(1,1)/\partial p_1$ is equal to

$$\frac{-\rho-1}{(1+2^{-1/(1-\rho)})^2(1+2^{1/(1-\rho)})^2(1-\rho)}\ (2+2^{1/(1-\rho)}+2^{-1/(1-\rho)})>0.$$

Hence, by the index theorem (Proposition 17.D.2) (or the intermediate value theorem, as $L=2$), there must exist at least two other equilibria.

**17.D.2**　Since $\text{rank}\, Df(\bar v)=M$, we can assume, by relabeling the indexes of the unknowns, that the Jacobian matrix with respect to the first $M$ unknowns $(v_1,\dots,v_M)$,

$$\begin{bmatrix}\partial f_1(\bar v)/\partial v_1 & \cdots & \partial f_1(\bar v)/\partial v_M\\ \vdots & \ddots & \vdots\\ \partial f_M(\bar v)/\partial v_1 & \cdots & \partial f_M(\bar v)/\partial v_M\end{bmatrix},$$

is non-singular. Thus, by the implicit function theorem, there are open neighborhoods $A'$ and $B'$ of $(\bar v_1,\dots,\bar v_M)$ and $(\bar v_{M+1},\dots,\bar v_N)$, and a continuously differentiable function $\eta:B'\to A'$ such that for any $(v_1,\dots,v_M)\in A'$ and $(v_{M+1},\dots,v_N)\in B'$, we have $(v_1,\dots,v_M)=\eta(v_{M+1},\dots,v_N)$ if and only if $f(v_1,\dots,v_M,v_{M+1},\dots,v_N)=0$. Hence, in the neighborhood $A'\times B'$ of $\bar v$ the solution set can be parameterized by means of $(N-M)$ parameters $(v_{M+1},\dots,v_N)$.

**17.D.3**　Denote by $\hat z_1(p;\omega_1)\in\mathbb{R}^{L-1}$ the excess demand for the first $L-1$ commodities of consumer 1 with initial endowment vector $\omega_1$. Then $D_{\omega_1}\hat z(p;\omega)=D_{\omega_1}\hat z_1(p;\omega_1)\in\mathbb{R}^{(L-1)\times L}$. Denote by $\partial\hat x_1(p,p\cdot\omega_1)/\partial w_1\in\mathbb{R}^{L-1}$ (a column vector) the partial derivative of his demand function for the first $L-1$ commodities with respect to wealth, and by $\hat I_L$ the $(L-1)\times L$ matrix

$$\hat I_L=\begin{bmatrix}1 & 0 & \cdots & 0 & 0\\ \vdots & & \ddots & & \vdots\\ 0 & & \cdots & 1 & 0\end{bmatrix}.$$

Then

$$D_{\omega_1}\hat z_1(p;\omega_1)=[\partial\hat x_1(p,p\cdot\omega_1)/\partial w_1]p^T-\hat I_L.$$

Thus, for every $\hat v\in\mathbb{R}^{L-1}$, let $v=\begin{bmatrix}\hat v\\ -\sum_{\ell<L}p_\ell\hat v_\ell\end{bmatrix}\in\mathbb{R}^L$, then $p\cdot v=0$ and hence $D_{\omega_1}\hat z(p;\omega)v=-\hat v$. Thus the range of matrix $D_{\omega_1}\hat z(p;\omega)$ is equal to $\mathbb{R}^{L-1}$. Thus its rank is $L-1$.

**17.D.4**　Denote the upper-left $(L-1)\times(L-1)$ submatrix of the Slutsky matrix $S_i(p,w_i)\in\mathbb{R}^{L\times L}$ (p. 33) of consumer $i$ by $\hat S_i(p,w_i)$. We shall first prove that if $\hat z(p;\omega)=0$ and $\hat v\in\mathbb{R}^{L-1}$, then there exists $(t_1,\dots,t_I)\in\mathbb{R}^L\times\cdots\times\mathbb{R}^L$ such that $\sum_i t_i=0$ and $D\hat z(p;\omega)(\hat v,t_1,\dots,t_I)=(\sum_i\hat S_i(p,p\cdot\omega_i))\hat v$.

Let $p$, $\omega$, and $\hat v$ be as such. Write $e=(0,\dots,0,1)\in\mathbb{R}^L_+$. For each $i$, define $t_i=(\hat v\cdot\hat z_i(p;\omega_i))e\in\mathbb{R}^L$. Since $\sum_i\hat z_i(p;\omega_i)=0$, $\sum_i t_i=0$. Moreover,

$$D\hat z_i(p;\omega_i)(\hat v,t_i)=D_p\hat z_i(p;\omega_i)\hat v+D_{\omega_i}\hat z_i(p;\omega_i)t_i$$

$$=\hat S_i(p,p\cdot\omega_i)\hat v-(\partial\hat x_i(p,p\cdot\omega_i)/\partial w_i)\hat z_i(p;\omega_i)^T\hat v+(\hat v\cdot\hat z_i(p;\omega_i))(\partial\hat x_i(p,p\cdot\omega_i)/\partial w_i)$$

$$=\hat S_i(p,p\cdot\omega_i)\hat v.$$

Hence $D\hat z(p;\omega)(\hat v,t_1,\dots,t_I)=\sum_i D\hat z_i(p,p\cdot\omega_i)(\hat v,t_i)=(\sum_i\hat S_i(p,p\cdot\omega_i))\hat v$.

The appropriate differentiability condition (Appendix A of Chapter 3, p. 95) says that $S_i(p,p\cdot\omega_i)$ has rank $L-1$ and negative semidefinite (Propositions 3.G.2(ii) and 3.G.3). Since $S_i(p,p\cdot\omega_i)p=0$ and $p\cdot S_i(p,p\cdot\omega_i)=0$, $S_i(p,p\cdot\omega_i)$ is negative definite on $T_p=\{v\in\mathbb{R}^L:p\cdot v=0\}$. Hence so is the sum $\sum_i S_i(p,p\cdot\omega_i)$. By Theorem M.D.4(iii), the $(L-1)\times(L-1)$ matrix $\sum_i\hat S_i(p,p\cdot\omega_i)$ is negative definite (on the whole $\mathbb{R}^{L-1}$). So it has rank $L-1$. Therefore, the result in the previous paragraph,

$$D\hat z(p;\omega)(\hat v,t_1,\dots,t_I)=\sum_i D\hat z_i(p;\omega_i)(\hat v,t_i)=(\sum_i\hat S_i(p,p\cdot\omega_i))\hat v,$$

implies that the matrix $D\hat z(p;\omega)$ has rank $L-1$ (while the total endowment is fixed).

Hence, by the transversality theorem, for almost all $\omega\in\mathbb{R}^{LI}_{++}$ with $\sum_i\omega_i=\bar\omega$, the mapping $z(\cdot;\omega):\mathbb{R}^{L-1}_{++}\to\mathbb{R}^{L-1}$ has the property that $\text{rank}\,D_pz(p;\omega)=L-1$ for every $p$ with $z(p,\omega)=0$. Hence, each equilibrium is locally isolated. By property (v) of Proposition Proposition 17.B.2, we know that there is $\varepsilon\in(0,1)$ such that if $p$ is an equilibrium price vector, then $p\in[\varepsilon,1/\varepsilon]^L$. Since the set $[\varepsilon,1/\varepsilon]^L$ is compact and each equilibrium price vector is locally isolated, Theorem M.F.3(ii) implies that there are only finitely many equilibrium price vectors. Since each equilibrium price vector $p$ uniquely determines an equilibrium allocation, the number of equilibria is finite.

**17.D.5**　For given initial endowment vectors $(\omega_1,\omega_2)\in\mathbb{R}^4_+$, a price vector $p=(p_1,1)\in\mathbb{R}^2_{++}$ and an allocation $(x_1,x_2)\in\mathbb{R}^4_{++}$ constitute an equilibrium if and only if there exists $(\lambda_1,\lambda_2)\in\mathbb{R}^2_{++}$ such that

$$\lambda_i\nabla u_i(x_i)-(p_1,1)=0\quad\text{for each }i=1,2;$$

$$x_{11}+x_{12}-\omega_{11}-\omega_{12}=0;$$

$$p_1(x_{1i}-\omega_{1i})+(x_{2i}-\omega_{2i})=0\quad\text{for each }i=1,2.$$

The left hand sides of this system of equations define a continuously differentiable mapping from $\mathbb{R}^4_{++}\times\mathbb{R}^2_{++}\times\mathbb{R}_{++}\times\mathbb{R}^4_+$ into $\mathbb{R}^4\times\mathbb{R}\times\mathbb{R}^2$, where the unknowns are $(x_1,x_2;\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)$. Denote the mapping by $\psi(\cdot)$. Then the above equilibrium condition can be rephrased as the equation $\psi(x_1,x_2,\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)=0$. We want to show that if $\psi(x_1,x_2,\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)=0$, then $\text{rank}\,D\psi(x_1,x_2,\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)=7$. It is then sufficient to prove that the row rank of this Jacobian is $7$, that is, for any $(v_1,v_2,s,t_1,t_2)\in\mathbb{R}^2\times\mathbb{R}^2\times\mathbb{R}\times\mathbb{R}\times\mathbb{R}$, if

$$(v_1^T,v_2^T,s,t_1,t_2)D\psi(x_1,x_2,\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)=0,$$

then $(v_1,v_2,s,t_1,t_2)=0$. In fact, suppose that the above equation holds. Then, by the partial derivative of $\psi(\cdot)$ with respect to $\omega_i$, we know that $s(-1,0)-t_ip^T=0$. Thus $s=t_i=0$. By the partial derivative of $\psi(\cdot)$ with respect to $\lambda_i$, we know that $\nabla u_i(x_i)v_i=0$. By the partial derivative of $\psi(\cdot)$ with respect to $x_i$ and by $s=t_i=0$, we know that $v_i\cdot\lambda_iD^2u_i(x_i)=0$ and hence $v_i\cdot\lambda_iD^2u_i(x_i)v_i=0$. By the differentiable strict quasiconcavity (that is, if $\nabla u_1(x_1,x_2)v_1=0$ and $v_1\neq0$, then $v_1\cdot D^2u_1(x_1)v_1<0$) and $\nabla u_i(x_i)v_i=0$, we have $v_i=0$.

**17.D.6**　The system of equations that defines an equilibrium in this context is the same as in the answer to Exercise 17.D.5, except that the first equation

$$\lambda_1\nabla u_1(x_1)-(p_1,1)=0$$

is now replaced by

$$\lambda_1\nabla_{x_1}u_1(x_1,x_2)-(p_1,1)=0.$$

With this replacement, we can continue to use the same symbol $\psi(\cdot)$ to denote this new system of equations that defines an equilibrium in this context. In the same way as before, we can prove that for any $(v_1,v_2,s,t_1,t_2)\in\mathbb{R}^2\times\mathbb{R}^2\times\mathbb{R}\times\mathbb{R}\times\mathbb{R}$, if

$$(v_1^T,v_2^T,s,t_1,t_2)D\psi(x_1,x_2,\lambda_1,\lambda_2,p_1,\omega_1,\omega_2)=0,$$

then $(v_1,v_2,s,t_1,t_2)=0$. (We need to assume the differentiable strict quasiconcavity with respect to the own consumption, that is, if $\nabla_{x_1}u_1(x_1,x_2)v_1=0$ and $v_1\neq0$, then $v_1\cdot D^2_{x_1}u_1(x_1,x_2)v_1<0$.) The assertion that, generically, there are only finitely many equilibria follows from this, just as we saw in Exercise 17.D.5.

**17.D.7**　(a) Assume that, for each island $n$ ($n=1,\dots,N$), there are $L_n$ commodities and $I_n$ consumers. Since there is no communication among the $N$ islands, an array $(x_1,\dots,x_N)$ of the consumption allocations for the overall economy, where $x_n\in\mathbb{R}^{L_nI_n}$ is an allocation of island $n$, is an equilibrium of the overall economy if and only if, for each $n$, $x_n$ is an equilibrium allocation of island $n$. Since each island has three equilibrium allocations, the number of the equilibrium allocations in the overall economy is $3^N$.

Note that this result does not imply that the number of equilibrium price vectors is $3^N$. In fact, there is a continuum of equilibrium price vectors for the overall economy, because, if $q_n\in\mathbb{R}^{L_n}$ is an equilibrium price vector of island $n$, then, for any positive numbers $\lambda_1>0,\dots,\lambda_N>0$, the array $(\lambda_1q_1,\dots,\lambda_Nq_N)$ is an equilibrium price vector of the overall economy.

(b) [First printing errata: The consumers' preferences should be assumed to be strictly convex. This implies that there is no equilibrium of the overall economy generated by the replication, which is discussed in Section I.] Let $L_n=L$ and $I_n=I$ for each $n$. Let $\bar\omega\in\mathbb{R}^L_{++}$ be the initial endowments of the L commodities in each island. Let $q_1,q_2,q_3\in\mathbb{R}^L$ be the equilibrium price vectors of each identical island such that $q_{11}=q_{12}=q_{13}=1$. (That is, the price of commodity 1 is normalized to be one.) We shall prove that the equilibrium price vectors of the overall economy are (scalar multiples of) $(q_1,\dots,q_1),(q_2,\dots,q_2),(q_3,\dots,q_3)\in\mathbb{R}^{LN}$. It is clear that they are equilibrium price vectors. Suppose that $(p_1,\dots,p_N)\in\mathbb{R}^{LN}$ is an equilibrium price vector of the overall economy and $p_{11}=1$. (That is, the price of commodity 1 in island 1 is normalized to be one.) If there are $\ell=1,\dots,L$, $n=1,\dots,N$, and $n'=1,\dots,N$ such that $p_{\ell n}<p_{\ell n'}$, then the demand for commodity $\ell$ endowed in island $n'$ is zero, which cannot happen at equilibrium. Hence, for any $\ell$, $n$, and $n'$, we have $p_{\ell n}=p_{\ell n'}$, that is, $p_1=\dots=p_N$. Denote them by $p\in\mathbb{R}^L$. Since the consumers' preferences are strictly convex, the aggregate demand vector of each island for the L commodities at $p$, which is denoted by $x(p)\in\mathbb{R}^L$. Then the aggregate demand for commodity $\ell$ of the overall economy is equal to $Nx_\ell(p)$ and the aggregate supply from the N islands is $N\bar\omega_\ell$. Hence we must have $Nx_\ell(p)=N\bar\omega_\ell$ for every $\ell$, or equivalently, $x(p)=\bar\omega$. Thus, by $p_{11}=1$, $p\in\{q_1,q_2,q_3\}$ and the number of the normalized equilibrium price vectors is three.

**17.D.8**　Let the consumer's utility function be $u(x)=\prod_\ell x_\ell^{\alpha_\ell}$ with $\alpha_\ell>0$ and $\sum_\ell\alpha_\ell=1$, and his initial endowment vector be $\omega\in\mathbb{R}^L_{++}$. Then his excess demand function is given by

$$z(p)=x(p,p\cdot\omega)-\omega=(\alpha_1p\cdot\omega/p_1,\dots,\alpha_Lp\cdot\omega/p_L)-\omega.$$

By the chain rule, for every $p\in\mathbb{R}^L_{++}$, $\ell<L$, and $k<L$,

$$\partial z_\ell(p)/\partial p_k=\partial x_\ell(p,w)/\partial p_k+(\partial x_\ell(p,w)/\partial w)\omega_k,$$

where $w=p\cdot\omega$, the wealth of the consumer at price vector $p$. Moreover,

$$\partial x_\ell(p,w)/\partial p_k=\begin{cases}-\alpha_\ell w/p_\ell^2 & \text{if }\ell=k,\\ 0 & \text{otherwise,}\end{cases}$$

and $\partial x_\ell(p,w)/\partial w=\alpha_\ell/p_\ell$. Hence the $(L-1)\times(L-1)$ matrix $D\hat z(p)$ is the sum of the following two matrices: the first one is the diagonal matrix whose $\ell$th diagonal entry is $-\alpha_\ell w/p_\ell^2$; the second one is equal to

$$\begin{bmatrix}\alpha_1/p_1\\ \vdots\\ \alpha_{L-1}/p_{L-1}\end{bmatrix}[\omega_1\ \cdots\ \omega_{L-1}].$$

By (17.E.1) and $\partial z_\ell(p)/\partial p_L=(\alpha_\ell/p_\ell)\omega_L$ for every $\ell<L$,

$$D\hat z(p)p=-\omega_L\begin{bmatrix}\alpha_1/p_1\\ \vdots\\ \alpha_{L-1}/p_{L-1}\end{bmatrix}$$

and hence

$$D\hat z(p)((1/p_1)p)=-(\omega_L/p_1)\begin{bmatrix}\alpha_1/p_1\\ \vdots\\ \alpha_{L-1}/p_{L-1}\end{bmatrix}.$$

This equality means that if we add to the first column of $D\hat z(p)$ the $\ell$th column of $D\hat z(p)$ multiplied by $p_\ell/p_1$ for all $\ell<L$, then we obtain the vector on the right hand side, which we denote by $v$. Denote by $Z$ the matrix obtained from $D\hat z(p)$ by replacing its first column by $v$, then $\det Z=\det D\hat z(p)$. We now obtain another new matrix $Z'$ by adding, for each $\ell=2,\dots,L-1$, the vector $(\omega_\ell p_1/\omega_L)v$ to the $\ell$th column vector of $Z$ (and hence of $D\hat z(p)$). Since

$$(\omega_\ell p_1/\omega_L)v=-\omega_\ell\begin{bmatrix}\alpha_1/p_1\\ \vdots\\ \alpha_{L-1}/p_{L-1}\end{bmatrix},$$

$\det Z'=\det Z$, and $Z'$ is the sum of the following two matrices: the first one is the diagonal matrix, whose first diagonal is zero and the $\ell$th diagonal is equal to $-\alpha_\ell w/p_\ell^2$ for each $\ell=2,\dots,L-1$; the second one has the property that its first column is equal to $v$ and all other columns are equal to zero. Thus

$$\det Z'=\left(\prod_{\ell=2}^{L-1}(-\alpha_\ell w/p_\ell^2)\right)\cdot(-\alpha_1\omega_L/p_1^2)=(-1)^{L-1}\left(\prod_{\ell=2}^{L-1}(\alpha_\ell w/p_\ell^2)\right)\cdot(\alpha_1\omega_L/p_1^2).$$

The (normalized) equilibrium price vector is

$$p=(\alpha_1\omega_L/\alpha_L\omega_1,\dots,\alpha_{L-1}\omega_L/\alpha_L\omega_{L-1},1).$$

Plugging this into the above equality, we obtain

$$\det Z'=(-1)^{L-1}\left(\prod_{\ell=1}^{L}\omega_\ell^2/\alpha_\ell\right)\cdot(\alpha_L/\omega_L)^{L+1}.$$

By $\det D\hat z(p)=\det Z'$, the index of the equilibrium is $+1$.

**17.E.1**　By differentiating both sides of $z(\lambda p)=z(p)$ with respect to $\lambda>0$ and then evaluating at $\lambda=1$, we obtain (17.E.1).

By differentiating both sides of $p\cdot z(p)=0$ with respect to $p$, we obtain (17.E.2).

**17.E.2**　By $z_i(p)=x_i(p,p\cdot\omega_i)$ for all $p$ and the chain rule,

$$Dz_i(\bar p)=D_px_i(\bar p,\bar p\cdot\omega_i)+D_{w_i}x_i(\bar p,\bar p\cdot\omega_i)\omega_i^T$$

for every $\bar p$. Since $D_px_i(\bar p,\bar p\cdot\omega_i)=S_i(\bar p,\bar p\cdot\omega_i)-D_{w_i}x_i(\bar p,\bar p\cdot\omega_i)x_i(\bar p,\bar p\cdot\omega_i)^T$, we have

$$Dz_i(\bar p)=S_i(\bar p,\bar p\cdot\omega_i)-D_{w_i}x_i(\bar p,\bar p\cdot\omega_i)x_i(\bar p,\bar p\cdot\omega_i)^T+D_{w_i}x_i(\bar p,\bar p\cdot\omega_i)\omega_i^T$$

$$=S_i(\bar p,\bar p\cdot\omega_i)-D_{w_i}x_i(\bar p,\bar p\cdot\omega_i)z_i(\bar p,\bar p\cdot\omega_i)^T.$$

Hence, by summing over $i$ and replacing $\bar p$ by $p$, we obtain (17.E.3). (We used $\bar p$ in place of $p$ to emphasize that $D_px_i(\bar p,\bar p\cdot\omega_i)$ is the partial derivative with respect to prices evaluated at $(\bar p,\bar p\cdot\omega_i)$; that is, $D_p$ does not operate for $\bar p$ in $\bar p\cdot\omega_i$.)

**17.E.3**　Let $p$, $A$, $a^\ell$, $e^\ell$, and $x_i$ be as defined in the proof of Proposition 17.E.2. For each $\ell$, define $q^\ell=(q_{\ell 1},\dots,q_{\ell L})\in\mathbb{R}^L_{++}$ by $q_{\ell\ell}=p_\ell/2$ and $q_{\ell k}=p_k$ for any $k\neq\ell$. For each $\ell$ and $i$, define $b_i^\ell=(1/q_{\ell\ell})q^\ell\in\mathbb{R}^L_{++}$. Note that, for each $i$, the family $(b_i^1,\dots,b_i^L)$ is linearly independent. So, for each $i$, define $u_i:\mathbb{R}^L_+\to\mathbb{R}$ by $u_i(y_i)=\min(b_i^\ell\cdot y_i-b_i^\ell\cdot x_i:\ \ell=1,\dots,L)$. Then $u_i(\cdot)$ is continuous, concave, and strictly monotone. Note also that

$$u_i(x_i)=\min(b_i^\ell\cdot x_i-b_i^\ell\cdot x_i:\ \ell=1,\dots,L)=0,$$

$$p=\sum_\ell(L-1/2)^{-1}q_{\ell\ell}b_i^\ell.$$

The second equality means that the price vector $p$ can be spanned by the "gradient vectors" $b_i^\ell$ of $u_i(\cdot)$ with strictly positive coefficients $(L-1/2)^{-1}q_{\ell 1},\dots,(L-1/2)^{-1}q_{\ell L}$. Hence the upper contour set $\{y_i\in\mathbb{R}^L_+: u_i(y_i)\geq u_i(x_i)\}$ is strictly supported by $p$ at $x_i$. The utility maximization condition is thus satisfied at $x_i$ under $p$, implying that $z_i(p)=x_i-\omega_i=p_i(a^i)^T$. Moreover, since $b_i^\ell\cdot(x_i+e^i)-b_i^\ell\cdot x_i=b_i^\ell\cdot e^i=1$ for all $\ell$, the wealth expansion path of consumer $i$ under $p$ must be a straight line parallel to $e^i$ (locally around $x_i$). Hence $D_{w_i}x_i(p,p\cdot\omega_i)=(1/p_i)e^i$. Since the upper contour set $\{y_i\in\mathbb{R}^L_+: u_i(y_i)\geq u_i(x_i)\}$ is strictly supported by $p$ at $x_i$, $S_i(p,p\cdot\omega_i)=0$. Hence $Dz_i(p)=-D_{w_i}x_i(p,p\cdot\omega_i)z_i(p)=e^ia^{iT}$.

**17.E.4**　Here is the offer curve of a function $z(\cdot)$ that is continuous, homogeneous of degree zero, satisfies Walras' law, and cannot be generated from a rational preference. The last property follows from the fact that the weak axiom of revealed preference is not satisfied at $p$ and $p'$. On the other hand, it is easy to check that if the offer curve does not go through the initial endowment point as in Figure 17.E.2, then the weak axiom always holds.

![Figure 17.E.4](../images/chapter17/fig17-E-4.png)

**17.E.5**　We shall prove the assertion by contradiction. Suppose that there is an economy that generates the given function $z(\cdot)$, whose initial endowment $\bar\omega$ satisfies $0\leq\bar\omega_1\leq1$ and $0\leq\bar\omega_2\leq1$, and whose consumers have the consumption sets $\mathbb{R}^2_+$. Let $x_i(\cdot)$ be the demand function of consumer $i$, $z_i(\cdot)$ be his excess demand function, and $\omega_i\in\mathbb{R}^2_+$ be his initial endowment. Then $z_{1i}(p)\geq-\omega_{1i}$ for every $i$. According to Figure 17.E.3, $\sum_iz_{1i}(p)=-1\leq-\bar\omega_1=-\sum_i\omega_{1i}$. We must thus have $z_{1i}(p)=-\omega_{1i}$, or $x_{1i}(p,p\cdot\omega_i)=0$ for every $i$. We can similarly show that $x_{2i}(p',p'\cdot\omega_i)=0$ for every $i$. These demands can be depicted as follows.

![Figure 17.E.5](../images/chapter17/fig17-E-5.png)

This is a violation to the weak axiom of revealed preference. Hence there is no economy that generates $z(\cdot)$.

**17.E.6**　Let $p\in\mathbb{R}^L_{++}$, $p'\in\mathbb{R}^L_{++}$, $\|p\|=\|p'\|=1$, and $p\neq p'$. Since $p\cdot z(p)=p'\cdot z(p')=0$, it is sufficient to prove that we have either $p\cdot z(p')>0$ or $p'\cdot z(p)>0$. So suppose that $p_i\geq p'_i$. Since $p\cdot p'<\|p\|\|p'\|=1$, $p\cdot z(p')=p_i-p'_i(p\cdot p')>p_i-p'_i\geq0$. If $p_i\leq p'_i$, we can similarly show that $p'\cdot z(p)>0$.

**17.E.7**　We first note the following observation: If $\|p\|=\|p'\|=1$ and $p$ is directly revealed preferred to $p'$ by consumer $i$, then $p_i<p'_i$. This follows from the fact that $p\cdot z(p')=p_i-p'_i(p\cdot p')\leq0$ and $0<p\cdot p'<\|p\|\|p'\|=1$.

Now suppose that $p$ is indirectly revealed preferred to $p'$. Then there exists a finite chain $p^1,\dots,p^N$ such that $p=p^1$, $p^N=p'$, and $p^n$ is directly revealed preferred to $p^{n+1}$ for all $n\leq N-1$. Hence, by the above observation, $p_i^n<p_i^{n+1}$ for all $n\leq N-1$. Thus $p_i<p'_i$. Hence, again by the above observation, $p'$ cannot be directly revealed preferred to $p$. The strong axiom is therefore satisfied.

**17.F.1**　Let $S_i$, $x_i$, $\bar x$, and $\bar\omega_i$ be as defined just before (17.F.2) and define

$$C=\sum_i\frac{1}{p\cdot\omega_i}\Big[x_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar x\Big]\Big[x_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar x\Big]^T,$$

$$D=\sum_i\frac{1}{p\cdot\omega_i}\Big[x_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar x\Big]\Big[\omega_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar\omega\Big]^T.$$

Then, by (17.F.2), $Dz(p)=\sum_iS_i-\frac{1}{p\cdot\bar\omega}\bar xz(p)^T-(C-D)$. It is thus sufficient to prove that $dp\cdot(C-D)dp\geq0$ for any $dp$ with $dp\cdot z(p)=0$.

If the initial endowments $\omega_i$ are proportional among themselves, then

$$\omega_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar\omega=0$$

and hence $D=0$. Since $C$ is always positive semidefinite, our assertion follows.

If the demands $x_i$ are proportional among themselves, then $x_i-\frac{p\cdot\omega_i}{p\cdot\bar\omega}\bar x=0$ and hence $C=D=0$. The proof is thus completed.

**17.F.2**　By construction,

$$q\cdot z(q')=\big(p'_1z_{11}(\alpha p_1,\alpha p_2)+p'_2z_{21}(\alpha p_1,\alpha p_2)\big)+\alpha\big(\hat p_3z_{32}(p'_3,p'_4)+\hat p_4z_{42}(p'_3,p'_4)\big)$$

$$=\big(p'_1z_{11}(\hat p_1,\hat p_2)+p'_2z_{21}(\hat p_1,\hat p_2)\big)+\alpha\big(\hat p_3z_{32}(p'_3,p'_4)+\hat p_4z_{42}(p'_3,p'_4)\big)$$

Note that $p'_1z_{11}(\hat p_1,\hat p_2)+p'_2z_{21}(\hat p_1,\hat p_2)$ does not depend on $\alpha>0$ and $\hat p_3z_{32}(\hat p_3,\hat p_4)+\hat p_4z_{42}(\hat p_3,\hat p_4)<0$. Hence if $\alpha>0$ is sufficiently large, then $q\cdot z(q')$ is negative. Similarly,

$$q'\cdot z(q)=\alpha\big(\hat p_1z_{11}(p'_1,p'_2)+\hat p_2z_{21}(p'_1,p'_2)\big)+\big(p'_3z_{32}(\alpha p_3,\alpha p_4)+p'_4z_{42}(\alpha p_3,\alpha p_4)\big)$$

$$=\alpha\big(\hat p_1z_{11}(p'_1,p'_2)+\hat p_2z_{21}(p'_1,p'_2)\big)+\big(p'_3z_{32}(\hat p_3,\hat p_4)+p'_4z_{42}(\hat p_3,\hat p_4)\big)$$

Note that $\hat p_1z_{11}(p'_1,p'_2)+\hat p_2z_{21}(p'_1,p'_2)<0$ and $p'_3z_{32}(\hat p_3,\hat p_4)+p'_4z_{42}(\hat p_3,\hat p_4)$ does not depend on $\alpha>0$. Hence if $\alpha>0$ is sufficiently large, then $q\cdot z(q')$ is negative.

**17.F.3**　Define

$$\omega_1=(\omega_{11},\omega_{21},0,0)=(1,0,0,0)\quad\text{and}\quad\omega_2=(\omega_{12},\omega_{22},0,0)=(0,1,0,0).$$

The aggregate excess demand function is then

$$z(p)=(-1,\ -1,\ p_1/p_3,\ p_2/p_4).$$

Hence, if we let $p=(4,1,8,4)$ and $p'=(1,4,4,8)$, then

$$z(p)=(-1,\ -1,\ 1/2,\ 1/4)\quad\text{and}\quad z(p')=(-1,\ -1,\ 1/4,\ 1/2)$$

and hence $p'\cdot z(p)=p\cdot z(p')=-1$. Thus the weak axiom of revealed preference is not satisfied.

**17.F.4**　If the individual excess demand functions satisfies the (weak) gross substitution property, then so does the aggregate excess demand function (p. 612). It is thus sufficient to show that the excess demand function of every consumer has this property. So suppose that consumer $i$ has initial endowment $\omega_i\in\mathbb{R}^L_+$ with $\omega_i\neq0$ and spends all his wealth on good $\ell$. Denote by $e_\ell$ the vector in $\mathbb{R}^L_+$ whose $\ell$th coordinate is one and all the other coordinates are zero. Then his excess demand function $z_i(\cdot)$ is given by

$$z_i(p)=(p\cdot\omega_i/p_\ell)e_\ell-\omega_i.$$

Thus

$$\partial z_{ki}(p)/\partial p_m=0\quad\text{for every }k\neq\ell\text{ and }m;$$

$$\partial z_{\ell i}(p)/\partial p_k=\omega_{ki}/p_\ell\geq0\quad\text{for every }k\neq\ell;$$

Hence it has the weak gross substitution property.

**17.F.5**　For the gross substitute property with any initial endowments, recall from Exercise 3.G.4(c) and (d) that if $-[x_{\ell i}u''_{\ell i}(x_{\ell i})/u'_{\ell i}(x_{\ell i})]<1$, then

$$\partial x_{ki}(\bar p,\bar p\cdot\omega_i)/\partial w_i\geq0\quad\text{and}\quad\partial x_{ki}(\bar p,\bar p\cdot\omega_i)/\partial p_\ell>0\quad\text{for every }k\text{ and }\ell\text{ with }k\neq\ell.$$

(The assumption in (d) that all $u_\ell(\cdot)$ are identical is not necessary for this result.) Hence

$$\partial z_{ki}(\bar p)/\partial p_\ell=\partial x_{ki}(\bar p,\bar p\cdot\omega_i)/\partial p_\ell+(\partial x_{ki}(\bar p,\bar p\cdot\omega_i)/\partial w_i)\omega_{\ell i}>0.$$

We shall next prove that if $u_i(x_i)=(\sum_\ell\alpha_{\ell i}x_{\ell i}^\rho)^{1/\rho}$ with $0<\rho<1$, then $-[x_{\ell i}u''_{\ell i}(x_{\ell i})/u'_{\ell i}(x_{\ell i})]<1$. In fact, if $u_{\ell i}(x_{\ell i})=\alpha_{\ell i}x_{\ell i}^\rho$, then

$$u'_{\ell i}(x_{\ell i})=\alpha_{\ell i}\rho x_{\ell i}^{\rho-1}\quad\text{and}$$

$$u''_{\ell i}(x_{\ell i})=\alpha_{\ell i}\rho(\rho-1)x_{\ell i}^{\rho-2}.$$

Thus $-[x_{\ell i}u''_{\ell i}(x_{\ell i})/u'_{\ell i}(x_{\ell i})]=1-\rho<1$.

**17.F.6**　[First printing errata: The hypothesis made do not seem to be sufficient for the desired property. We proceed to give a proof under the additional hypothesis that the utility functions of the consumers for the two consumption goods are Cobb-Douglas.] For each $i=1,\dots,I$, let $u_i:\mathbb{R}^2_+\to\mathbb{R}$ be the utility function of consumer $i$. Denote the initial endowment of consumer $i$ by $\omega_i\in\mathbb{R}^2_+$. For each $\ell=1,2$, let $f_\ell:\mathbb{R}^2_+\to\mathbb{R}$ be the production function of consumption good $\ell$. By the Cobb-Douglas assumption, we have

$$u_i(x_i)=u_i(x_{1i},x_{2i})=x_{1i}^{\alpha_i}x_{2i}^{1-\alpha_i},$$

$$f_\ell(v_\ell)=f_\ell(v_{1\ell},v_{2\ell})=v_{1\ell}^{\beta_\ell}v_{2\ell}^{1-\beta_\ell},$$

where $\alpha_i\in(0,1)$ and $\beta_\ell\in(0,1)$ for every $i$ and $\ell$. Let $p=(p_1,p_2)\in\mathbb{R}^2_+$ be a vector of consumption good prices and $q=(q_1,q_2)\in\mathbb{R}^2_+$ be a vector of input prices. Denote the demand function of consumer $i$ by $x_i(p,w_i)=(x_{1i}(p,w_i),x_{2i}(p,w_i))\in\mathbb{R}^2_+$, and the input demand function and the cost function for unit output by $z_\ell(q)=(z_{1\ell}(q),z_{2\ell}(q))\in\mathbb{R}^2_+$ and $c_\ell(q)\geq0$. Then, by Example 3.D.1,

$$x_i(p,w_i)=(\alpha_iw_i/p_1,\ (1-\alpha_i)w_i/p_2).$$

By Example 5.C.1,

$$z_\ell(q)=\Big((\beta_\ell/(1-\beta_\ell))^{1-\beta_\ell}(q_2/q_1)^{1-\beta_\ell},\ ((1-\beta_\ell)/\beta_\ell)^{\beta_\ell}(q_1/q_2)^{\beta_\ell}\Big),$$

$$c_\ell(q)=\Big((\beta_\ell/(1-\beta_\ell))^{1-\beta_\ell}+((1-\beta_\ell)/\beta_\ell)^{\beta_\ell}\Big)q_1^{\beta_\ell}q_2^{1-\beta_\ell}.$$

Let us now propose an equilibrium concept for the induced economy, which will later shown to be equivalent to the standard equilibrium concept for the original production economy. We say that an allocation $(v_1^*,\dots,v_I^*)\in\mathbb{R}^2_+\times\cdots\times\mathbb{R}^2_+$ of input vectors and a price vector $q\in\mathbb{R}^2_+$ for inputs constitute an induced-economy equilibrium if

$$\text{(i)}\quad \text{For every }i,\ v_i^*=\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_\ell(q).$$

$$\text{(ii)}\quad \sum_iv_i^*\leq\sum_i\omega_i.$$

Condition (i) can be motivated from the standard equilibrium concept in the following way: If the input price vector is equal to to $q$, then the wealth of consumer $i$ is $q\cdot\omega_i$, and the zero profit condition implies that the output price vector must be equal to $(c_1(q),c_2(q))$. Then his consumption demand vector is $x_i(c_1(q),c_2(q),q\cdot\omega_i)$. The vector of inputs necessary to produce this consumption demand is $\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_\ell(q)$. By condition (ii), an induced-economy equilibrium is defined to be a point where the sum of these input vectors is less than or equal to the aggregate resource vector $\sum_i\omega_i$.

Suppose now that the consumption vectors $(x_1^*,\dots,x_I^*)\in\mathbb{R}^2_+\times\cdots\times\mathbb{R}^2_+$, input demands $(z_1^*,z_2^*)\in\mathbb{R}^2_+\times\mathbb{R}^2_+$, and price vectors $p$ and $q$ constitute a standard Walrasian equilibrium. For each $i$, define $v_i^*=\sum_\ell x_{\ell i}^*z_\ell(q)$. We shall now prove that $(v_1^*,\dots,v_I^*)\in\mathbb{R}^2_+\times\cdots\times\mathbb{R}^2_+$ and $q\in\mathbb{R}^2_+$ for inputs constitute an induced-economy equilibrium. Since $p=(c_1(q),c_2(q))$, condition (i) is satisfied. By the market-clearing condition for inputs of the original equilibrium,

$$\sum_iv_i^*=\sum_i\sum_\ell x_{\ell i}^*z_\ell(q)=\sum_\ell\Big(\sum_ix_{\ell i}^*\Big)z_\ell(q)\leq\sum_i\omega_i.$$

Hence condition (ii) is satisfied.

Suppose conversely that $(v_1^*,\dots,v_I^*)\in\mathbb{R}^2_+\times\cdots\times\mathbb{R}^2_+$ and $q\in\mathbb{R}^2_+$ for inputs constitute an induced-economy equilibrium. For each $i$, define $x_i^*=x_i(c_1(q),c_2(q),q\cdot\omega_i)$. For each $\ell$, define $z_\ell^*=(\sum_ix_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i))z_\ell(q)$. Let $p=(c_1(q),c_2(q))$. We shall now prove that $(x_1^*,\dots,x_I^*)$, input demands $(z_1^*,z_2^*)\in\mathbb{R}^2_+\times\mathbb{R}^2_+$, and price vectors $p$ and $q$ constitute a standard Walrasian equilibrium. First, the profit maximization conditions are satisfied because $p=(c_1(q),c_2(q))$ and $z_\ell^*$ is proportional to $z_\ell(q)$. The utility maximization condition follows from $p=(c_1(q),c_2(q))$ and $x_i^*=x_i(c_1(q),c_2(q),q\cdot\omega_i)$. As for the market-clearing condition for the inputs,

$$\sum_\ell z_\ell^*=\sum_\ell\Big(\sum_ix_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)\Big)z_\ell(q)=\sum_i\Big(\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_\ell(q)\Big)=\sum_iv_i^*\leq\sum_i\omega_i.$$

For the outputs, since $z_\ell^*=(\sum_ix_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i))z_\ell(q)$, we have $f_\ell(z_\ell^*)=(\sum_ix_{\ell i}^*)z_\ell(q)$.

By this equivalence, it is sufficient to prove that there is a unique reduced-economy equilibrium. Since it is given by the inequality

$$\sum_i\sum_\ell x_{\ell i}(c_i(q),c_2(q),q\cdot\omega_i)z_\ell(q)-\sum_i\omega_i\leq0,$$

it is sufficient to prove that for each $i$, the input demand function

$$\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_\ell(q)$$

has the gross substitute property. In fact, by the explicit expressions for $x_i(p,w_i)$, $z_\ell(q)$, and $c_\ell(q)$ given above, we can obtain

$$\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_{1\ell}(q)=\Big((\alpha_i/\gamma_1)(\beta_1/(1-\beta_1))^{1-\beta_1}+((1-\alpha_i)/\gamma_2)(\beta_2/(1-\beta_2))^{1-\beta_2}\Big)(q\cdot\omega_i/q_1)-\omega_{1i},$$

$$\sum_\ell x_{\ell i}(c_1(q),c_2(q),q\cdot\omega_i)z_{2\ell}(q)=\Big((\alpha_i/\gamma_1)((1-\beta_1)/\beta_1)^{\beta_1}+((1-\alpha_i)/\gamma_2)((1-\beta_2)/\beta_2)^{\beta_2}\Big)(q\cdot\omega_i/q_2)-\omega_{2i},$$

where $\gamma_\ell=(\beta_\ell/(1-\beta_\ell))^{1-\beta_\ell}+((1-\beta_\ell)/\beta_\ell)^{\beta_\ell}>0$. It is then easy to show by a straightforward calculation that the gross substitute property holds. In fact, if we define

$$\delta_{1i}=\Big((\alpha_i/\gamma_1)(\beta_1/(1-\beta_1))^{1-\beta_1}+((1-\alpha_i)/\gamma_2)(\beta_2/(1-\beta_2))^{1-\beta_2}\Big),$$

$$\delta_{2i}=\Big((\alpha_i/\gamma_1)((1-\beta_1)/\beta_1)^{\beta_1}+((1-\alpha_i)/\gamma_2)((1-\beta_2)/\beta_2)^{\beta_2}\Big),$$

then $\delta_{1i}+\delta_{2i}=1$ and the input demand function is equal to the standard demand function derived from the Cobb-Douglas “utility” function $v_{1i}^{\delta_{1i}}v_{2i}^{\delta_{2i}}$ for the inputs. Thus the gross substitute property follows from this fact and Example 17.F.2.

Note finally that the above proof shows that the uniqueness of equilibrium for this setup can also be obtained from Exercise 17.F.9. To see this, suppose that the consumption vectors $(x_1^*,\dots,x_I^*)\in\mathbb{R}^2_+\times\cdots\times\mathbb{R}^2_+$ and an input price vector $q$ constitute a standard Walrasian equilibrium. Just as above, if we define $v_i^*=\sum_\ell x_{\ell i}^*z_\ell(q)$ for each $i$, then $q\cdot v_i^*\leq q\cdot\omega_i$ and $f_\ell(x_{\ell i}^*z_\ell(q))=x_{\ell i}^*$. Thus no trade is required to attain the allocation if the technologies of the $f_\ell(z_\ell)$ are freely available.

**17.F.7**　Suppose that $z(p)=0$ and $z(p')\neq0$.（首印脱字：原册该式作 “$z(p)=$ and $z(p')\neq0$”，等号后的 $0$ 未印出，见 errata。）By the homogeneity of degree zero, we can assume that $p_2=p'_2$. Then

$$p\cdot z(p')=p_1z_1(p')+p'_2z_2(p').$$

By Walras' law,

$$p'_1z_1(p')+p'_2z_2(p')=0.$$

The gross substitute property implies that if $p_1>p'_1$, then $0=z_1(p)<z_1(p')$ and hence $p_1z_1(p')>p'_1z_1(p')$. Also, if $p_1<p'_1$, then $0=z_1(p)>z_1(p')$ and hence $p_1z_1(p')>p'_1z_1(p')$. Therefore, in either case, we have

$$p\cdot z(p')=p_1z_1(p')+p'_2z_2(p')>p'_1z_1(p')+p'_2z_2(p')=0.$$

**17.F.8**　Let $p$ and $p'$ be equilibrium price vectors and $\lambda\in[0,1]$. Define $p''=\lambda p+(1-\lambda)p'$. We shall prove that $z(p'')=0$ by contradiction. Suppose not, then, by (17.F.3), $p\cdot z(p'')>0$ and $p'\cdot z(p'')>0$. Hence

$$p''\cdot z(p'')=\lambda p\cdot z(p'')+(1-\lambda)p'\cdot z(p'')>0,$$

a contradiction to Walras' law.

**17.F.9**　首印勘误括注：生产集 $Y$ 应设为凸集；不必假设偏好连续。Let $(x_1,\dots,x_I)$ be an equilibrium allocation such that $x_i-\omega_i\in Y$. Let $(p',x_1',\dots,x_I')$ also be an equilibrium. We shall prove that $x_i=x_i'$ for every $i$. By $x_i-\omega_i\in Y$, the assumption of constant returns to scale, and the profit maximization condition of an equilibrium, we have

$$p'\cdot x_i\leq p'\cdot\omega_i\quad\text{for every }i.$$

Thus, by the utility maximization condition of an equilibrium,

$$x_i'\succcurlyeq_i x_i\quad\text{for every }i.$$

Since $Y$ is convex, the consumption allocation

$$\big((1/2)x_1+(1/2)x_1',\ \dots,\ (1/2)x_I+(1/2)x_I'\big)$$

is feasible. Moreover, by the strict convexity of the $\succcurlyeq_i$, if $x_i\neq x_i'$, then

$$(1/2)x_i+(1/2)x_i'\succ_i x_i.$$

On the other hand, since preferences are strongly monotone, the first welfare theorem holds, implying that there is no $i$ for whom

$$(1/2)x_i+(1/2)x_i'\succ_i x_i.$$

We must thus have $x_i=x_i'$ for every $i$.

**17.F.10**　Let $p$ be an equilibrium price vector and $dp\in\mathbb{R}^L$. By the definition,

$$dp\cdot Dz(p)dp=\lim_{\varepsilon\to0}(1/\varepsilon^2)\big((p+\varepsilon dp)-p\big)\cdot\big(z(p+\varepsilon dp)-z(p)\big).$$

But by (17.F.3),

$$\big((p+\varepsilon dp)-p\big)\cdot\big(z(p+\varepsilon dp)-z(p)\big)=(-p)\cdot z(p+\varepsilon dp)\leq0.$$

Hence

$$\lim_{\varepsilon\to0}(1/\varepsilon^2)\big((p+\varepsilon dp)-p\big)\cdot\big(z(p+\varepsilon dp)-z(p)\big)\leq0,$$

and thus $dp\cdot Dz(p)dp\leq0$.

**17.F.11**　Let $p$ be as in the exercise, fix an $\ell$, and denote by $\hat Z$ the $(L-1)\times(L-1)$ matrix obtained from $Dz(p)$ by deleting the $\ell$th row and column. Then $\hat Z$ is negative semidefinite and, by Theorem M.D.4(i), $\det\hat Z\neq0$. Denote by $\hat I$ the $(L-1)\times(L-1)$ identity matrix. Define $f:\mathbb{R}\to\mathbb{R}$ by $f(\alpha)=|\alpha\hat I-\hat Z|$, then $f(0)=(-1)^{L-1}|\hat Z|$ and $f(\alpha)\to\infty$ as $\alpha\to\infty$ (because $f(\cdot)$ is a polynomial of degree $L-1$ and the coefficient for $\alpha^{L-1}$ is one). It is sufficient to show that $f(0)>0$. For this, it is sufficient to show that, for any $\alpha\in\mathbb{R}$, if $f(\alpha)=0$, then $\alpha<0$. So let $f(\alpha)=0$, then there exists $v\in\mathbb{R}^{L-1}$ such that $\|v\|=1$ and $(\alpha\hat I-\hat Z)v=0$. Hence $v\cdot\hat Zv=\alpha$. Since $\hat Z$ is negative semidefinite, we must have $\alpha\leq0$. Since $\det\hat Z\neq0$, we actually have $\alpha<0$.

**17.F.12**　Let $p$ be as in the exercise, fix an $\ell$, and denote by $\hat Z$ the $(L-1)\times(L-1)$ matrix obtained from $Dz(p)$ by deleting the $\ell$th row and column. For each $k\neq\ell$, let $\hat Z_k$ be the row vector of $\hat Z$ that corresponds to the $k$th row $Dz_k(p)$ of $Dz(p)$. Denote by $\hat p\in\mathbb{R}^{L-1}_{++}$ the vector obtained from $p$ by deleting the $\ell$th entry. We shall prove that $\hat p$ is has the property in the definition of a dominant diagonal (Definition M.D.2), that is,

$$|\hat p_k\partial z_k(p)/\partial p_k|>\sum_{m\neq\ell,k}|\hat p_m\partial z_k(p)/\partial p_m|.$$

By $Dz(p)p=0$, $\hat Z_k\hat p=-p_\ell\partial z_k(p)/\partial p_\ell$ for any $k\neq\ell$. By the gross substitution sign pattern $\hat Z_k\hat p<0$. But, by the definition and again the gross substitution sign pattern,

$$\hat Z_k\hat p=\hat p_k\partial z_k(p)/\partial p_k+\sum_{m\neq\ell,k}\hat p_m\partial z_k(p)/\partial p_m$$

$$=-\big|\hat p_k\partial z_k(p)/\partial p_k\big|+\sum_{m\neq\ell,k}\big|\hat p_m\partial z_k(p)/\partial p_m\big|.$$

Thus $|\hat p_k\partial z_k(p)/\partial p_k|>\sum_{m\neq\ell,k}|\hat p_m\partial z_k(p)/\partial p_m|$.

**17.F.13**　首印勘误括注：系数 $\rho$ 应小于 $-1$，即 $\rho<-1$。Let $\ell=1$ be the home good of country 1 and $\ell=2$ be the home good of country 2. Then, by the first-order condition of utility maximization, if their demands at a price vector $p$ are in the interior $\mathbb{R}^2_{++}$, then their individual excess demand functions for $\ell=1$ are given by

$$z_{11}(p)=-(-\rho)^{1/(1-\rho)}(p_1/p_2)^{\rho/(1-\rho)},$$

$$z_{12}(p)=(-\rho)^{1/(1-\rho)}(p_1/p_2)^{-1/(1-\rho)}.$$

Hence the aggregate excess demand function for $\ell=1$ at $p=(p_1,1)$ is

$$z_1(p_1,1)=(-\rho)^{1/(1-\rho)}\big(p_1^{-1/(1-\rho)}-p_1^{\rho/(1-\rho)}\big).$$

Hence

$$\partial z_1(p_1,1)/\partial p_1=(-\rho)^{1/(1-\rho)}\big(p_1^{-1/(1-\rho)}-p_1^{\rho/(1-\rho)}\big).$$

Thus, by $\rho<-1$,

$$\partial z_1(1,1)/\partial p_1=(-\rho)^{1/(1-\rho)}\Big(\frac{-1}{1-\rho}-\frac{\rho}{1-\rho}\Big)>0.$$

Thus the index at $p=(1,1)$ is negative.

**17.F.14**　(a) For any two different $\ell$ and $\ell'$, and for any $v$, $\partial^2f(v)/\partial v_\ell\partial v_{\ell'}=\alpha_\ell\alpha_{\ell'}f(v)/(v_\ell v_{\ell'})>0$. Hence any two inputs are complementary at any $v$.

(b) 首印勘误括注：该断言并不完全成立——与完全可替代投入（Exercise 5.C.10）一样，不作额外假设时只能得到弱互补，即 $\partial^2f(v)/\partial v_\ell\partial v_{\ell'}\geq0$；欲得严格互补，须假设 $\text{rank }D^2f(v)=L-2$，并须 $v\gg0$。By the constant returns to scale, $Df(v)v=f(v)$. By differentiating both sides with respect to $v$ and rearranging the derivatives, we obtain $D^2f(v)v=0$. Thus, for every $\ell$,

$$\sum_{\ell'}\big(\partial^2f(v)/\partial v_\ell\partial v_{\ell'}\big)v_{\ell'}=0.$$

By the concavity, $\partial^2f(v)/\partial v_\ell^2\leq0$. Thus there must exist an $\ell'\neq\ell$ such that

$$\big(\partial^2f(v)/\partial v_\ell\partial v_{\ell'}\big)v_{\ell'}\geq0,$$

that is, $\partial^2f(v)/\partial v_\ell\partial v_{\ell'}\geq0$. We have thus obtained a weak complement. To obtain a strict complement from $\text{rank }D^2f(v)=L-2$, suppose that there is no strict complement. Then, by $\sum_{\ell'}(\partial^2f(v)/\partial v_\ell\partial v_{\ell'})v_{\ell'}=0$, we must have $\partial^2f(v)/\partial v_\ell\partial v_{\ell'}=0$ for every $\ell'$. So, denote by $e$ the vector of $\mathbb{R}^L$ whose $\ell$th coordinate is one and the other coordinates are zero. Then $e\cdot D^2f(v)=0$. By the symmetry, $D^2f(v)e=0$. Since $e$ and $v$ are not proportional, this implies that $\text{rank }D^2f(v)\leq L-3$, violating our assumption. Hence there must exist at least one strict complement.

(c) This is the same as Exercise 5.C.7.

(d) The above result says that if goods $\ell$ and $\ell'$ are complements, then the input demand for $\ell$ will decrease as the price of good $\ell'$ increases. This direction of change is opposite to that required by the gross substitute property. Hence the presence of complements makes the gross substitute property less likely to hold for production inclusive excess demand functions (17.B.3).

**17.F.15**　Denote the consumer's preference by $\succcurlyeq$, his initial endowment vector by $\omega$, and the (aggregate) production set by $Y$. An allocation $(x^*,y^*)$ and a producer price vector $q$ constitute a distorted equilibrium if

$$\text{(i)}\quad q\cdot y\leq q\cdot y^*\ \text{for every }y\in Y.$$

$$\text{(ii)}\quad x^*\ \text{is maximal for}\ \succcurlyeq\ \text{in}\ \{x\in\mathbb{R}^L_+:\ p\cdot x\leq q\cdot\omega+r\cdot x^*\},\ \text{where}$$

$$p_\ell=(1+t_\ell)q_\ell\quad\text{and}\quad r_\ell=t_\ell q_\ell$$

$$\text{(iii)}\quad x^*=\omega+y^*.$$

Note that we are assuming that when the consumer sells his initial endowments, he receives the producer prices.

The uniqueness of of the equilibrium can be proved as follows. First, since the production sector is of the Leontief type, by the Nonsubstitution Theorem (Proposition 5.AA.2), we can assume that there is only one elementary activity for each producible good. Then, by Exercise 5.AA.2(b), the equilibrium producer price vector is unique up to scalar multiplication (assuming that every producible good is actually produced by means of $Y$ at equilibrium). Let $q$ be an equilibrium price vector. Suppose that there are two different equilibrium allocations $(x,y)$ and $(x',y')$. Then $x\neq x'$. Since $\succcurlyeq$ is strictly convex, this means that the two corresponding budget sets are different. Thus $r\cdot x\neq r\cdot x'$. Assume without loss of generality that $r\cdot x>r\cdot x'$. Then, by the normality condition, $x>x'$. Hence $y>y'$ by the feasibility condition (iii). Thus $q\cdot y>q\cdot y'$. But this contradicts the profit maximization condition (i) for $y'$. The equilibrium allocation must therefore be unique.

Here is an example which shows that the normality condition is indispensable. In the example, $L=2$, good 1 is the primary factor, $t_1=0$, $t_2>0$, and $\omega_2=0$.

![Figure 17.F.15](../images/chapter17/fig17-F-15.png)

Since good 2 is not normal, the wealth expansion path for $p$ can intersect the boundary of $Y$ more than once.

**17.F.16**　(a) Let $p\in[0,r]^N$, $p'\in[0,r]^N$, $n\in\{1,\dots,N\}$, $p'_n>p_n$, and $p'_m=p_m$ for any $m\neq n$. Then, by the SGS property, $\alpha g_m(p')+p_m>\alpha g_m(p)+p_m$, that is, $g_m(p')>g_m(p)$ for any $m\neq n$. Hence $g(\cdot)$ satisfies the GS property.

(b) An example that satisfies the GS property but not the SGS property can be constructed as follows. Define $h:[-1,1]\to\mathbb{R}$ by $h(p)=p^2\sin(\pi/2p^2)$ if $p\neq0$ and $h(0)=0$. Define $g:[0,2]\to\mathbb{R}$ by $g(p)=h(p-1)-p$. Note that, as required at the beginning of this exercise, we have $g(0)=1>0$ and $g(2)=-1<0$. The function $g(\cdot)$ trivially satisfies the GS property, as it does not impose any constraint for functions defined on a subset of $\mathbb{R}$. We shall prove that it does not satisfy the SGS property. For this, we now prove that it is differentiable. It is sufficient to prove that $h(\cdot)$ is differentiable. If $p\neq0$, then, by the definition, $h(\cdot)$ is differentiable at $p$ and

$$h'(p)=2p\cdot\sin(\pi/2p^2)+p^2\cos(\pi/2p^2)\cdot(-\pi/p^3)$$

$$=2p\cdot\sin(\pi/2p^2)-(\pi/p)\cos(\pi/2p^2).$$

The differentiability at $p=0$ follows from

$$\lim_{p\to0}|h(p)-h(0)|/|p-0|\leq\lim_{p\to0}|p|=0.$$

Thus $g(\cdot)$ is also differentiable and $g'(p)=h'(p-1)-1$ for every $p\in[0,2]$.

We can now show that, for any $\alpha>0$, the function $\alpha g(p)+p$ is not increasing. In fact, for every $p\in(0,1)$, $h'(p)\leq2p-(\pi/p)\cos(\pi/2p^2)$. Hence, for every $\beta>0$, there exists $p\in(0,1)$ such that $h'(p)<-\beta$. Thus, for every $\alpha>0$, there exists $p\in(1,2)$ such that

$$\alpha g'(p)+1=\alpha\big(h'(p-1)-1\big)-1<0.$$

Thus the function $\alpha g(p)+p$ is not increasing. Hence the SGS property does not hold. (Note however that there exists an $\alpha>0$ such that $\alpha g(p)+p\in[0,2]$ for all $p\in[0,2]$. To establish this, define $D=\{p\in[0,2]:h(p-1)\leq0\}$, then $0\in D$ and $D$ is compact. Consider the function $p/(p-h(p-1))$ defined on $D$. This is continuous and $p/(p-h(p-1))>0$ for every $p\in D$. So the minimum is attained, which is positive. Let $\alpha>0$ be smaller than the minimum, then we can show that $\alpha g(p)+p\in[0,2]$ for all $p\in[0,2]$.)

As for the continuously differentiable case, write $q=(r,\dots,r)\in\mathbb{R}^N_{++}$. Let $g:[0,r]^N\to\mathbb{R}^N$ be continuously differentiable and satisfy $g(0)\gg0$ and $g(q)\ll0$. We remark the following two facts:

$$\text{For every }p\in[0,r]^N\text{ and every }n,\text{ if }p_n=0,\text{ then }g_n(p)>0.$$

$$\text{For every }p\in[0,r]^N\text{ and every }n,\text{ if }p_n=r,\text{ then }g_n(p)<0.$$

If $p\in\{0,q\}$, then these facts follow directly from the assumption. If not, they are immediate consequences of the GS property.

For each $n$, define $C_n=\{p\in[0,r]^N:g_n(p)\geq0\}$ and $D_n=\{p\in[0,r]^N:g_n(p)\leq0\}$. Then, by the above facts, $C_n\subset\{p\in[0,r]^N:p_n<r\}$ and $D_n\subset\{p\in[0,r]^N:p_n>0\}$. Thus, by the continuous differentiability (or, actually, just by the continuity), the following two minima,

$$\text{Min}\{(r-p_n)/g_n(p):p\in C_n\}\quad\text{and}\quad\text{Min}\{-p_n/g_n(p):p\in D_n\},$$

exist and are positive. Let $K_n>0$ be smaller than those two minima. Then, for every $\alpha\in(0,K_n)$ and every $p\in[0,r]^N$, we have $0\leq\alpha g_n(p)+p_n\leq r$.

For each $n$, define $L_n=\text{Max}\{|\partial g_n(p)/\partial p_n|:p\in[0,r]^N\}$. This is well defined because each $\partial g_n(p)/\partial p_n$ is a continuous function defined on the compact set $[0,r]^N$. Then, for each $\alpha\in(0,1/L_n)$,

$$\partial[\alpha g_n(p)+p_n]/\partial p_n=\alpha(\partial g_n(p)/\partial p_n)+1\geq-\alpha K+1>0.$$

Note also that $\partial[\alpha g_m(p)+p_m]/\partial p_n=\alpha(\partial g_m(p)/\partial p_n)>0$ for any $m\neq n$ by the GS property.

Now let $K=\text{Min}\{K_1,\dots,K_N,1/L_1,\dots,1/L_N\}$ and $\alpha\in(0,K)$, then $\alpha g(p)+p\in[0,r]^N$ and $\partial[\alpha g_m(p)+p_m]/\partial p_n>0$ for every $p\in[0,r]^N$, $n$, and $m$. Hence $g(\cdot)$ has the SGS property.

(c) Pick an $\alpha>0$ for which the SGS property is met. Then the function $h:[0,r]^N\to[0,r]^N$ defined by $h(p)=\alpha g(p)+p$ satisfies the conditions of the Tarski fixed point theorem (Theorem M.I.3). Hence there exists $p\in[0,r]^N$ such that $p=h(p)$. By the construction of $h(\cdot)$, this implies that $p$ is an equilibrium. A graphical illustration is given below.

![Figure 17.F.16(c)](../images/chapter17/fig17-F-16-c.png)

(d) Define $g:[0,4]^2\to[0,4]^2$ by

$$g_1(p)=-(p_1-1)(p_1-2)(p_1-3)-p_1+p_2,$$

$$g_2(p)=-(p_2-1)(p_2-2)(p_2-3)+p_1-p_2,$$

then $g(0,0)=(6,6)$, $g(4,4)=(-6,-6)$, $g(\cdot)$ is continuously differentiable and satisfies the GS property. Hence, by (b), it satisfies the SGS property. Moreover, $g^{-1}(0)\supset\{(1,1),(2,2),(3,3)\}$.

(e) Suppose that $g(p)=g(p')=0$. We shall now prove that there exists $p''$ such that $p''\geq p$, $p''\geq p'$, and $g(p'')=0$. (The existence of $p''$ for which $p''\leq p$, $p''\leq p'$, and $g(p'')=0$ can be symmetrically proved.) Define $q\in[0,r]^N$ by $q_n=\text{Max}\{p_n,p'_n\}$ for each $n$. Assume that $g(\cdot)$ satisfies the SGS property with $\alpha>0$. Then, for any $s\in[q_1,r]\times\cdots\times[q_N,r]$, $\alpha g(s)+s\geq\alpha g(q)+q\geq\alpha g(p)+p=p$ and $\alpha g(s)+s\geq\alpha g(q)+q\geq\alpha g(p')+p'=p'$. Hence $\alpha g(s)+s\geq q$ and the function $h:[q_1,r]\times\cdots\times[q_N,r]\to[q_1,r]\times\cdots\times[q_N,r]$ defined by $h(p)=\alpha g(p)+p$ is in fact well defined. By the Tarski fixed point theorem, there exists $p''\in[q_1,r]\times\cdots\times[q_N,r]$ such that $h(p'')=p''$, that is, $p''\geq q$ and $g(p'')=0$. The proof is thus completed.

(f) We shall prove the existence of $p^{\max}$. (The existence of $p^{\min}$ can be symmetrically proved.) For each $n$, let $q_n=\text{Sup}\{p_n:p\in[0,r]^N\text{ and }g(p)=0\}$. Define $q=(q_1,\dots,q_N)\in[0,r]^N$. Clearly, if $g(p)=0$, then $q\geq p$. It is thus sufficient to show that $g(q)=0$. For this, we need the following lemma:

Suppose that a sequence $\{p^m\}_m$ in $[0,r]^N$ converges to a $p\in[0,r]^N$ with $p^m\leq p$ for all $m$, and the sequence $\{g(p^m)\}_m$ converges to $z\in[0,r]^N$, then $z\leq g(p)$. In fact, by the SGS property, $g_n(p^m)-g_n(p)\leq(p_n-p^m_n)/\alpha$ for every $n$ and $m$. Thus $z_n-g_n(p)\leq0$, implying that $z\leq g(p)$.

For each $m$, by applying (e) $(N-1)$-times, there exists $p^m\in[0,r]^N$ such that $g(p^m)=0$ and $q_n-1/m\leq p^m_n\leq q_n$ for each $n$. Thus $p^m\to q$. Thus, by the above lemma, $g(q)\geq0$ and hence $\alpha g(q)+q\geq q$. Thus, by using the same fixed point argument as in (e), we can show that there exists $s\geq q$ such that $g(s)=0$. By the definition of $q$, $s\leq q$ and hence $s=q$. Therefore $g(q)=0$.

(g) Analogously to the index theorem, it is sufficient to prove that, for every $p\in[0,r]^N$, if $g(p)=0$, then $(-1)^N\text{sgn}|Dg(p)|=1$. (In fact, the boundary behavior of $g(\cdot)$ should require some attention to establish this sufficiency. But we shall neglect this. Showing the above equality on the sign will turn out to be sufficient for the application in (g).) Define $f:\mathbb{R}\to\mathbb{R}$ by $f(\lambda)=|\lambda I-Dg(p)|$, where $I$ is the $N\times N$ identity matrix. Then $f(0)=(-1)^N|Dg(p)|$ and $f(\lambda)\to\infty$ as $\lambda\to\infty$ (because $f(\cdot)$ is a polynomial of degree $N$ and the coefficient for $\lambda^N$ is one). It is sufficient to show that $f(0)>0$. For this, it is sufficient to show that, for any $\lambda\in\mathbb{R}$, if $\lambda\geq0$, then $f(\lambda)=0$. So let $\lambda\geq0$, then $(\lambda I-Dg(p))v=\lambda v-Dg(p)v\gg0$ since $Dg(p)v\ll0$. By the GS sign pattern, this means that $\lambda I-Dg(p)$ has a positive dominant diagonal. By Theorem M.D.5(i), $f(\lambda)\neq0$.

(h) It is sufficient to show that, under the given assumptions, $Dg(p)$ has a negative dominant diagonal. In fact, let $\partial g(p)/\partial p_{N+1}\in\mathbb{R}^N$ be the partial derivative of the demands for the first $N+1$ goods with respect to $p_{N+1}$. Then, by applying (17.E.i) to the usual excess demand system for the $N+1$ good, we obtain $Dg(p)p=-\partial g(p)/\partial p_{N+1}$. By the gross substitution property, $-\partial g(p)/\partial p_{N+1}\ll0$. Hence $Dg(p)$ has the negative dominant diagonal. Hence the equilibrium is unique by (g).

**17.F.17**　Let $\omega\in\mathbb{R}^2_{++}$ be the identical initial endowment vector of the consumers and let $p\in\mathbb{R}^2_{++}$ be a price vector. The demands for good 1 constitute a uniform distribution on $[0,p\cdot\omega/p_1]$ and hence the average demand is $p\cdot\omega/2p_1$. Thus the average excess demand for good 1 is $p\cdot\omega/2p_1-\omega_1$. Similarly, the average excess demand for good 2 is $p\cdot\omega/2p_2-\omega_2$. Thus

$$z(p)=(p\cdot\omega/2p_1-\omega_1,\ p\cdot\omega/2p_2-\omega_2).$$

This can be generated by a consumer whose utility function is $u(x)=x_1^{1/2}x_2^{1/2}$ (Cobb Douglas) and initial endowment vector is $\omega$.

**17.G.1**　Let $\hat x_1(\cdot)$ be the demand function of the first consumer for the first $L-1$ good, with the price of the last commodity normalized to be one. Then $\hat z_1(\bar p;\hat\omega_1)=\hat x_1(\bar p,\bar p\cdot\hat\omega_1)-\hat\omega_1$. Thus

$$D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)=D_{w_1}\hat x_1(\bar p,\bar p\cdot\hat\omega_1)\bar p^{\top}-I_{L-1},$$

where $\bar p=(\bar p_1,\dots,\bar p_{L-1})$ and $I_{L-1}$ is the $(L-1)\times(L-1)$ identity matrix. Thus, for every $v\in\mathbb{R}^{L-1}$ with $\bar p\cdot v=0$, we have $D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)v=-v$. Thus

$$\{D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)v\in\mathbb{R}^{L-1}:v\in\mathbb{R}^{L-1}\}\supset\{v\in\mathbb{R}^{L-1}:\bar p\cdot v=0\}.$$

Moreover, writing $e=(1,0,\dots,0)\in\mathbb{R}^{L-1}_{+}$, we have

$$\bar p\cdot D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)e=\bar p\cdot(D_{w_1}\hat x_1(\bar p,\bar p\cdot\hat\omega_1)\bar p_1-e)=\bar p_1(\bar p\cdot D_{w_1}\hat x_1(\bar p,\bar p\cdot\hat\omega_1)-1)$$

$$=-\bar p_1D_{w_1}\hat x_{L1}(\bar p,\bar p\cdot\hat\omega_1)<0,$$

by the strict normality assumption. Thus $D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)e\in\{v\in\mathbb{R}^{L-1}:\bar p\cdot v=0\}$. Hence $\{D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)v\in\mathbb{R}^{L-1}:v\in\mathbb{R}^{L-1}\}=\mathbb{R}^{L-1}$ and rank $D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)=L-1$.

Since rank $D_{\bar p}\hat z(\bar p;\bar q)=L-1$ (which is implied by the differentiability of $p(\cdot)$), this and (17.G.1) imply that rank $Dp(\bar q)=L-1$.

**17.G.2**　Let $\hat A$ be any $(L-1)\times(L-1)$ negative definite matrix. Write $e=(1,0,\dots,0)\in\mathbb{R}^{L-1}_{+}$. Since $e\cdot\hat Ae<0$, there exists $\hat v\in\mathbb{R}^{L-1}_{++}$ such that $e\cdot\hat A\hat v<0$ and $\bar p\cdot\hat v<1$, where $\bar p=(\bar p_1,\dots,\bar p_{L-1})$. Define $v=(\hat v,1-\bar p\cdot\hat v)\in\mathbb{R}^L_{++}$, then $\bar p\cdot v=1$. Now let the first consumer's preference be represented by $u_1(x_1)=\text{min}\{x_{11}/v_1,\dots,x_{L1}/v_L\}$, then $D_{w_1}\hat x_1(\bar p,w_1)=\hat v$.

Consider an $L$-consumer economy such that the aggregate excess demand at $\bar p$ is equal to $-\hat z_1(\bar p;\hat\omega_1)$ and the $(L-1)\times(L-1)$ submatrix of the Jacobian of the aggregate excess demand function is equal to $\hat A^{-1}-D_{\bar p}\hat z_1(\bar p;\hat\omega_1)$; the existence of such an economy is guaranteed by Proposition 17.E.2, as applied in the proof of Proposition 17.G.1. Then $\bar p$ is an equilibrium price vector of the $(L+1)$-consumer economy, which now includes the first consumer as well.

For this $(L+1)$-consumer economy, we have $D_{\bar p}\hat z(\bar p;\hat\omega_1)=\hat A^{-1}$, which is negative definite. By (17.G.1),

$$Dp(\hat\omega_1)=-[D_{\bar p}\hat z(\bar p;\hat\omega_1)]^{-1}D_{\hat\omega_1}\hat z_1(\bar p;\hat\omega_1)=-\hat AD_{w_1}\hat x_1(\bar p,\bar p\cdot\hat\omega_1+\omega_{L1})\bar p^{\top}=-\hat A\hat v\bar p^{\top}.$$

Thus $\partial p_1(\bar\omega_1)/\partial\omega_{il}=e\cdot(-\hat A\hat v\bar p^{\top})e=-\bar p_1e\cdot\hat A\hat v$. By our choice of $\hat v$, $-\bar p_1e\cdot\hat A\hat v>0$. Hence $\partial p(\bar\omega_1)/\partial\omega_{1i}>0$.

**17.G.3**　首印勘误括注：本习题第三行的“the SDS property”应为“the SGS property”。We shall prove that $\hat p^{\max}\geq p^{\max}$. (The other inequality $\hat p^{\min}\geq p^{\min}$ can be symmetrically proved.) For this, it is sufficient to show that there exists $p\geq p^{\max}$ such that $\hat g(p)=0$. But since $\hat g(p^{\max})\geq g(p^{\max})=0$, we can apply the fixed point argument to the function $\alpha\hat g(p)+p$ on the domain $[p_1^{\max},r]\times\cdots\times[p_N^{\max},r]$, just as we did in (e) of Exercise 17.F.16. Thus there exists $p\geq p^{\max}$ such that $\hat g(p)=0$. This result is illustrated in the following picture for the case of $N=1$.

![Figure 17.G.3](../images/chapter17/fig17-G-3.png)

**17.H.1**　Let $t\in\mathbb{R}_+$. Define $M=\{\ell=1,\dots,L:\psi(p(t))=z_\ell(p(t))/p_\ell(t)\}$ and $N=\{1,\dots,L\}\setminus M$. Then $\psi(p(t))p(t)-z(p(t))\in\mathbb{R}^L_+$ and $\psi(p(t))p_\ell(t)-z_\ell(p(t))>0$ if and only if $\ell\in N$. Then, by $Dz(p(t))p(t)=0$,

$$dz(p(t))/dt=Dz(p(t))(dp(t)/dt)=Dz(p(t))z(p(t))$$

$$=-Dz(p(t))(\psi(p(t))p(t)-z(p(t))).$$

Hence, by the differential version of the gross substitution property, $dz_\ell(p(t))/dt<0$ for every $\ell\in M$. Therefore, for every $\ell\in M$,

$$d(z_\ell(p(t))/p_\ell(t))/dt=\frac{(dz_\ell(p(t))/dt)p_\ell(t)-z_\ell(p(t))^2}{p_\ell(t)^2}<0.$$

Thus $\psi(p(t))$ is decreasing through time.

(b) The assertion was already established as Proposition 17.H.1. Here we shall give an alternative proof based on the fact that the function $\psi(\cdot)$ is a Lyapunov function.

Let $\varepsilon=\inf\{\psi(p(t)):t\geq0\}$, then $\psi(p(t))\to\varepsilon$ because $\psi(\cdot)$ is decreasing. By property (v) of Proposition 17.B.2 and the fact that $\sum_\ell p_\ell(t)^2$ is constant over $t$, we can suppose, by taking a subsequence if necessary, that $p(t)\to p^*$ for some $p^*\in\mathbb{R}^L_{++}$. Then $\psi(p^*)=\varepsilon$ and hence $\psi(\cdot)$ is not decreasing at $p^*$. Hence $p^*$ must be an equilibrium price vector. (So, in fact, $\varepsilon=0$.)

**17.H.2**　(a) A Walrasian price dynamics $\pi(\cdot)$ is given by

$$d\pi(t)/dt=z(\pi(t))-p^{-1}(\pi(t)),$$

for every $t$. Or, more generally, it has the property that, for every $t\geq0$, the sign of $d\pi(t)/dt$ is equal to that of $z(\pi(t))-p^{-1}(\pi(t))$. It is interpreted as the trajectory of prices (perhaps in fictional time) adjusted by the auctioneer, who increases the price whenever there is an excess demand.

A Marshallian quantity dynamics $\zeta(\cdot)$ is given by

$$d\zeta(t)/dt=z^{-1}(\zeta(t))-p(\zeta(t))$$

for every $t$. Or, more generally, it has the property that, for every $t\geq0$, the sign of $d\zeta(t)/dt$ is equal to that of $z^{-1}(\zeta(t))-p(\zeta(t))$. It may be interpreted as the trajectory of quantities adjusted by the producer, who increases the production level whenever the consumers' willingness to pay (demand price) exceeds the marginal cost of production (supply price).

(b) Let $f(p)=z(p)-p^{-1}(p)$, then $d\pi(t)/dt=f(\pi(t))$ and the system is Walrasian stable if and only if $f'(1)<0$. Also, let $g(z)=z^{-1}(z)-p(z)$ and $d\zeta(t)/dt=g(\zeta(t))$ and the system if Walrasian if and only if $g'(1)<0$. By $(p^{-1})'(1)=1/p'(1)$ and $(z^{-1})'(1)=1/z'(1)$, we have

$$f'(1)=z'(1)-1/p'(1),$$

$$g'(1)=1/z'(1)-p'(1).$$

Since the technology is nearly of the constant return type, $p'(1)$ is very close to zero. Thus $f'(1)<0$. On the other hand, we have $g'(1)<0$ if and only if $1/z'(1)<p'(1)$. (In particular, if $z'(1)<0$, that is, the slope of the excess demand function is negative, then this condition is satisfied.)

This is depicted in the figures below:

![Figure 17.H.2(b.1)](../images/chapter17/fig17-H-2-b1.png)

![Figure 17.H.2(b.2)](../images/chapter17/fig17-H-2-b2.png)

(c) In the following general price and quantity dynamics, the price $\pi(t)$ is considered as the price that the consumers have to pay and the quantity $\zeta(t)$ is considered as the quantity that is produced (by the producers). Then the dynamics are given by

$$d\pi(t)/dt=z(\pi(t))-\zeta(t),$$

$$d\zeta(t)/dt=\pi(t)-p(\zeta(t)).$$

That is, prices are adjusted according to the difference between the consumers' demand and the output level; quantities produced are adjusted according to the difference between the price and the marginal cost of production.

To draw a phase diagram and argue about dynamic trajectories, let's define $f(p,z)=z(p)-z$ and $g(p,z)=p-p(z)$. Then the Jacobian of this system at $(p,z)=(1,1)$ is given by

$$\begin{bmatrix}df(1,1)/dp & df(1,1)/dz\\ dg(1,1)/dp & dg(1,1)/dz\end{bmatrix}=\begin{bmatrix}z'(1) & -1\\ 1 & -p'(1)\end{bmatrix}.$$

Hence the trace of this Jacobian is equal to $z'(1)-p'(1)$ and the determinant is equal to $1-z'(1)p'(1)$. In the typical case of $z'(1)<0$, then it is quite possible that $z'(1)-p'(1)<0$ and $1-z'(1)p'(1)>0$. This is equivalent to saying that the characteristic roots of the Jacobian are either two negative real numbers or two conjugate complex numbers with negative real parts. But this is a necessary and sufficient condition for the system to be locally stable. If, furthermore,

$$(z'(1)-p'(1))^2-4(1-z'(1)p'(1))=(z'(1)+p'(1))^2-4<0,$$

then the characteristic roots are in fact two complex numbers. Hence the dynamic trajectories spiral around equilibrium. This is illustrated in the following figure.

![Figure 17.H.2(c)](../images/chapter17/fig17-H-2-c.png)

(d) The system in (c) is locally stable if and only if $z'(1)-p'(1)<0$ and $1-z'(1)p'(1)>0$. As we saw in (b), the Marshallian stability obtains if and only if $1/z'(1)<p'(1)$. If we take $p'(1)$ to be $0$, then these two conditions are equivalent to $z'(1)<0$. Hence the system in (c) is locally stable if and only if the equilibrium is Marshallian stable.

(e) The simplest price and quantity dynamics in this limit case is

$$d\pi(t)/dt=1-\zeta(t),$$

$$d\zeta(t)/dt=\pi(t)-1.$$

Hence

$$\begin{bmatrix}df(1,1)/dp & df(1,1)/dz\\ dg(1,1)/dp & dg(1,1)/dz\end{bmatrix}=\begin{bmatrix}0 & -1\\ 1 & 0\end{bmatrix}.$$

Hence the characteristic roots of the Jacobian is $\pm i$. Thus the dynamic trajectories are spirals that keep the same distance from the equilibrium $(1,1)$, as depicted below.

![Figure 17.H.2(e)](../images/chapter17/fig17-H-2-e.png)

A modified quantity dynamics is given by

$$d\zeta(t)/dt=\pi(t)-1+\theta(1-\zeta(t)),$$

where $\theta>0$. If we define $h(p,z)=p-1+\theta(1-z)$, then $d\zeta(t)/dt=h(\pi(t),\zeta(t))$ and

$$\begin{bmatrix}df(1,1)/dp & df(1,1)/dz\\ dh(1,1)/dp & dh(1,1)/dz\end{bmatrix}=\begin{bmatrix}0 & -1\\ 1 & -\theta\end{bmatrix}.$$

Hence the characteristic roots of this Jacobian is $-\theta/2\pm(1-\theta^2/4)i$. Hence the modified dynamics is stable and the dynamic trajectories are spirals converging to $(1,1)$.

**17.H.3**　Here is an example of tatonnement trajectories for $L=3$ in which there is a single equilibrium that is locally totally unstable.

![Figure 17.H.3](../images/chapter17/fig17-H-3.png)

It is impossible to make such a single equilibrium a saddle. The reason is that a saddle has index $-1$ (as pointed out in Figure 17.H.2) and, according to the index theorem, if an equilibrium is a saddle, then there must be at least two others.

**17.I.1**　Suppose that we are initially given $I$ types of consumers $(\succcurlyeq_i,\omega_i)$ $(i=1,\dots,I)$ and a positive, rational distribution $(\pi_1,\dots,\pi_I)$ for the $I$ types, with $\sum_i\pi_i=1$. For each $i$, let $m_i$ and $n_i$ be positive integers such that $\pi_i=n_i/m_i$.

Let $K$ be a common multiplier of the $m_i$. We shall now show that the initially given distribution $(\pi_1,\dots,\pi_I)$ can be generated by (any replication of) an economy with $K$ consumers. Note first that $K\pi_i$ is a positive integer and $\sum_i K\pi_i=K$. We can thus define a $K$-consumer economy $(\succcurlyeq_k^*,\omega_k^*)$ $(k=1,\dots,K)$ by $(\succcurlyeq_k^*,\omega_k^*)=(\succcurlyeq_i,\omega_i)$ if $\sum_{m<i}K\pi_m+1\leq k\leq\sum_{m\leq i}K\pi_m$. Then the proportion of the consumers $k$ for which $(\succcurlyeq_k^*,\omega_k^*)=(\succcurlyeq_i,\omega_i)$ is $K\pi_i/K=\pi_i$. Any replication of this $K$-consumer economy thus results in the same distribution as the initially given one.

**17.I.2**　Suppose the the input is measured by the horizontal axis and the output is measured by the vertical axis. Then the production set $Y$ of the production function $q=v^2$ is depicted in the following figure:

![Figure 17.I.2](../images/chapter17/fig17-I-2.png)

As we can see in the picture (and also in the equality $q/v=v$), $Y$ is additive and $Y^*=\{y=(y_1,y_2)\in\mathbb{R}^2:\quad\text{if }y_2>0,\quad\text{then }y_1<0\}$.

The nonconvexity of $Y$ is large in the sense that marginal productivity of the input is increasing on any part of the boundary of $Y$, however far away it is from the origin. Hence, however big the number of the consumers is (and whatever the positive price of the output is), the firm gets an arbitrary large profit by supplying an arbitrarily large amount. Hence there is no profit-maximizing production plan and there is no useful sense in which an equilibrium, even nearly, exists.

**17.I.3**　(a) The convexity assumptions on the consumption sets and the preferences are not satisfied.

(b) Let $(p_1,p_2,w)$ and $(v_1,v_2)$ be the price of the high-quality good, the price of the the low-quality good, the wage level, the input demand of the production of the high-quality good, and the input demand of the production of the low-quality good at an equilibrium (assuming that it exists). We want to prove that $v_1>0$ and $v_2>0$.

We shall first show that $p_1>0$, $p_2>0$, and $w>0$. The positivity of $p_1$ and $p_2$ follows from the utility maximization condition of an equilibrium. Suppose now that $w\leq0$. Then the profit maximization condition implies that the supply of the low-quality good must be one. However, the wealth of the poor does not exceed zero, implying that the demand for the low-quality good is zero. The feasibility condition of an equilibrium (together with $p_2>0$) is thus violated. Hence $w>0$.

Since $w>0$, the rich, as well as the poor, get positive wealth. Hence the demand for the high-quality good must be positive. Hence $v_1>0$. As for the low-quality good, since $f'_2(v_2)\to\infty$ as $v_2\to0$, the positivity of $p_2$ implies that of $v_2$.

(c) We assume that each agent has one unit of labor and normalize the total population of the economy to be one, so that the populations of the rich and of the poor are both $1/2$. (This means that consumptions are measured in per capita term.) Let $(p_1,p_2,w)$ and $(v_1,v_2)$ be the equilibrium values as in (b). We can assume that $w=1$. Since $0<v_1<1$ and $0<v_2<1$, $p_1=w=1$ and $p_2f'_2(v_2)=1$. Hence $v_2=(\beta p_2)^{1/(1-\beta)}$, $f_2(v_2)=(\beta p_2)^{\beta/(1-\beta)}$, and the profit from the production of the low-quality good is $(\beta^{\beta/(1-\beta)}-\beta^{1/(1-\beta)})p_2^{1/(1-\beta)}$. Hence the (per capita) wealth of the rich is

$$1/2+(\beta^{\beta/(1-\beta)}-\beta^{1/(1-\beta)})p_2^{1/(1-\beta)}.$$

We shall now prove by contradiction that $p_2=1/2$. If $p_2>1/2$, then the poor do not demand the low-quality good at all, contradicting $v_2>0$. We must thus have $p_2\leq1/2$. Suppose that $p_2<1/2$, then the poor concentrate on the low-quality good. Since their wealth comes exclusively from labor, it is equal to $1/2$ (in per capita term). Thus the demand for the low-quality good is $1/2p_2$ and $v_2=(1/2p_2)^{1/\beta}$. On the other hand, we also have $v_2=(\beta p_2)^{1/(1-\beta)}$ (which followed from the profit maximization). Hence $p_2=2^{-(1-\beta)}\beta^{-\beta}$, $v_2=2^{(2/\beta-1)}\beta$, and the profit at the equilibrium is $(1-\beta)/2$ and the rich's (per capita) wealth is $1/2+(1-\beta)/2=1-\beta/2$. By $p_1=1$, this is the (per capita) demand for the high-quality good; by $f_1(v_1)=v_1$, this also implies that $v_1=1-\beta/2$. Hence $v_1+v_2=1-\beta/2+2^{(2/\beta-1)}\beta=1+\beta(2^{2/\beta}-1)/2>1$, a contradiction to the feasibility condition.

We have shown that $p_2=1/2$ if an equilibrium exists. We shall now prove that this in fact constitutes an equilibrium. Note first that $v_2=(\beta/2)^{1/(1-\beta)}$ and $f_2(v_2)=(\beta/2)^{\beta/(1-\beta)}<1$. This and the feasibility condition of labor implies that $v_1=f_1(v_1)=1-(\beta/2)^{1/(1-\beta)}$. Also, the profit from the production of the low-quality good is

$$(\beta^{\beta/(1-\beta)}-\beta^{1/(1-\beta)})(1/2)^{1/(1-\beta)}$$

and the (per capita) wealth of the rich is

$$1/2+(\beta^{\beta/(1-\beta)}-\beta^{1/(1-\beta)})(1/2)^{1/(1-\beta)}.$$

This is also equal to their (per capita) demand for the high quality good.

The most important part of this exercise lies in the consumption of the poor, who has the role of clearing the output markets because of the multiplicity of their demands. More specifically, since $p_1=1$, $p_2=1/2$, and each agent is endowed with one unit of labor, the demand of each of the poor consists of one unit of the high-quality good and two units of the low-quality good. We can thus prescribe the fractions of the poor who choose one of these two demand vectors to clear the markets in the following way:

The fraction $(\beta/2)^{\beta/(1-\beta)}$ of the poor consumes two units of the low-quality good. The (per capita) consumption for it is thus

$$2\cdot(\beta/2)^{\beta/(1-\beta)}\cdot(1/2)=(\beta/2)^{\beta/(1-\beta)}$$

The fraction $1-(\beta/2)^{\beta/(1-\beta)}$ of the poor consumes one unit of the high-quality good. The (per capita) consumption for it is thus

$$1\cdot(1-(\beta/2)^{\beta/(1-\beta)})\cdot(1/2)=1/2-2^{-1/(1-\beta)}\beta^{\beta/(1-\beta)}.$$

It is easy to check that the feasibility condition is satisfied for labor and the two goods.

To summarize, there exists a unique equilibrium of this economy, in which:

$$(p_1,p_2,w)=(1,1/2,1);$$

$$v_1=1-(\beta/2)^{1/(1-\beta)}\quad\text{and}\quad v_2=(\beta/2)^{1/(1-\beta)};$$

each of the rich consumes $1+(\beta^{\beta/(1-\beta)}-\beta^{1/(1-\beta)})(1/2)^{\beta/(1-\beta)}$ units of the high-quality good;

the fraction $(\beta/2)^{\beta/(1-\beta)}$ of the poor consumes two units of the low-quality good; and

the fraction $1-(\beta/2)^{\beta/(1-\beta)}$ of the poor consumes one unit of the high-quality good.

**17.AA.1**　Let $x$ and $x'$ be Pareto optimal allocations such that $(u_1(x_1),\dots,u_I(x_I))$ and $(u_1(x'_1),\dots,u_I(x'_I))$ are proportional to $(s_1,\dots,s_I)\gg0$. By Pareto optimality, we must have $(u_1(x_1),\dots,u_I(x_I))=(u_1(x'_1),\dots,u_I(x'_I))$. Define another allocation $x''$ by $x''_i=(1/2)x_i+(1/2)x'_i$ for each $i$. This is feasible and, by the strict convexity of the preferences, if $x_i\neq x'_i$, then $u_i(x''_i)>u_i(x_i)=u_i(x'_i)$. Thus, by Pareto optimality, we must have $x_i=x'_i$ for every $i$, that is, $x=x'$. The proof is thus completed.

**17.AA.2**　(a) It is sufficient to prove that the mappings $x:\Delta\to\mathbb{R}^{LI}_+$ and $p:\Delta\to\mathbb{R}^L_+$ are well defined and continuous. By assuming that the $u_i(\cdot)$ are continuously differentiable and noticing that for every $s$, there exists an $i$ for which $p(s)=\nabla u_i(x_i(s))$ (if $x(\cdot)$ is well defined), it is then sufficient to prove that $x(\cdot)$ is well defined and continuous. Write $u(x)=(u_1(x_1),\dots,u_I(x_I))$.

We shall first show the well-definedness. By $\sum_i\omega_i\gg0$ and $u_i(0)=0$, there exists a feasible allocation $\bar x$ such that $u(\bar x)\gg0$. Hence (by free disposal), for each $s\in\Delta$, there exists a feasible allocation $x$ such that $u(x)$ is proportional to $s$. Since the set of all feasible allocations is compact (Proposition 16. AA.1), for each $s\in\Delta$, there exists a feasible allocation $x$ such that $u(x)=\lambda s$ and, if $x'$ is another feasible allocation for which $u(x')=\lambda's$, then $\lambda\geq\lambda'$. The strong monotonicity then implies that $x$ is Pareto optimal (which can be proved by the argument in the answer to Exercise 16.E.1(b)). Moreover, by the strict convexity of the preferences, there is no other feasible allocation $x'$ for which $u(x)=u(x')$. So, by taking $x(s)$ to be this $x$, we know that $x(\cdot)$ is well defined.

We shall next prove that $x(\cdot)$ is continuous. Let $\{s^n\}_n$ be a sequence in $\Delta$ converging to an $s\in\Delta$. By the compactness of the set of feasible allocations, we can assume that the sequence $\{x(s^n)\}_n$ converges to a feasible allocation $x$. Also, for each $n$, $u(x(s^n))$ belongs to the boundary of $U$ and to $U'$, where $U$ was defined in Section 16.E and $U'$ in Appendix A to Chapter 16.

By Proposition 16. AA.2, $U$ is closed and $U'$ is bounded. Hence we can assume that the sequence $\{u(x(s^n))\}_n$ converges to a point $u$ on the boundary of $U$, which is included in $U$ itself. By the continuity of the $u_i(\cdot)$, $u=u(x)$. Hence $u\in U'$. Therefore, by Exercise 16.E.1(b), $x$ is Pareto optimal. Note that $u$ is proportional to $s$, as $u(x(s^n))\geq u(\bar x)\gg0$, where the feasible allocation $\bar x$ was introduced in the preceding paragraph. Thus $x=x(s)$, establishing the continuity of $x(\cdot)$.

(b) For each $s$, $\sum_i g_i(s)=p(s)\cdot(\sum_i\omega_i-\sum_i x_i(s))=0$ because $\sum_i x_i(s)=\sum_i\omega_i$.

(c) If $s_i=0$, then $u_i(x_i(s))=0$. Thus, by the strong monotonicity and Pareto optimality, $x_i(s)=0$. Hence $p(s)\cdot x_i(s)=0$. On the other hand, by $\omega_i\gg0$, $p(s)\cdot\omega_i>0$. Hence $g_i(s)=p(s)\cdot(\omega_i-x_i(s))>0$.

(d) Our existence proof here will proceed in the same way as the proof of Proposition 17.C.1. Namely, we shall first construct a mapping to which the fixed point theorem is applied and then show that, by the construction, a fixed point corresponds to an equilibrium.

Define a mapping $f:\Delta\to\Delta$ by $f_i(s)=\frac{s_i+\max\{g_i(s),0\}}{1+\sum_h\max\{g_h(s),0\}}$ for each $i$ and each $s\in\Delta$, then this is a well defined continuous mapping. Note that if $s\in\Delta$ and $s_i=0$ for some $i$, then $f(s)\neq s$. In fact, then, $g_i(s)>0$ by (c) and hence $f_i(s)=g_i(s)>0=s_i$. Note also that if $s\in\Delta$, $s\gg0$, and $g(s)\neq0$, then $f(s)\neq s$. In fact, then, there exist $i$ and $k$ such that $g_i(s)<0$ and $g_k(s)>0$ by (b), and hence $1+\sum_h\max\{g_h(s),0\}>1$ and $s_i+\max\{g_i(s),0\}=s_i$, implying that $f_i(s)<s_i$. Therefore if $s^*$ is a fixed point of $f(\cdot)$, then $g(s^*)=0$. Brouwer's Fixed Point Theorem (Theorem M.I.1) guarantees the existence of such an $s^*$.

**17.AA.3**　For each $\lambda\in\Delta$, consider a maximization problem:

$$\text{Max}_{x\in\mathbb{R}^{LI}_+}\ \sum_i\lambda_i u_i(x_i)\quad\text{s.t.}\quad\sum_i x_i\leq\bar\omega.$$

By the compactness of the set of feasible allocations (Proposition 16. AA.1), a solution always exists. Suppose that whenever $x$ is a solution to this problem, we have $x_i\in\mathbb{R}^L_{++}$ for every $i$ with $\lambda_i>0$. Then $x_i=0$ for every $i$ with $\lambda_i=0$ (by the strong monotonicity) and there exists a unique $p\in\mathbb{R}^L_+$ such that $\lambda_i\nabla u_i(x_i)=p$ for every $i$ with $\lambda_i>0$.

We can thus associate with every $\lambda$ a solution $x(\lambda)$ to the above maximization problem and the unique $p(\lambda)\in\mathbb{R}^L_+$ such that $\lambda_i\nabla u_i(x_i(\lambda))=p(\lambda)$ for every $i$ with $\lambda_i>0$. Then define a mapping $h:\Delta\to\mathbb{R}^I$ by

$$h(\lambda)=(p(\lambda)\cdot(\omega_1-x_1(\lambda)),\ \dots,\ p(\lambda)\cdot(\omega_I-x_I(\lambda))).$$

Then $(p(\lambda),x(\lambda))$ is an equilibrium if and only if $h(\lambda)=0$.

**17.BB.1**　Here is a graphical example in which a Walrasian quasiequilibrium with strictly positive prices is not an equilibrium, and the given four conditions are satisfied. Here $I=1$, $X_1=\{x_1\in\mathbb{R}^2_+: x_{11}+x_{21}\ge 2\}$, $\omega_1=(1,1)$, and the preference is depicted in the figure by means of the indifference curves. Note that the indifference curve at $\omega_1$ is tangent to the boundary of $X_1$.

![Figure 17.BB.1](../images/chapter17/fig17-BB-1.png)

The initial endowment $\omega_1$ and its supporting price vector $p=(1,1)$ constitute the unique Walrasian quasiequilibrium. But it is not a Walrasian equilibrium because, in the budget set of $p=(1,1)$, he could afford $(0,2)\in X_1$, which is strictly better than $\omega_1$. This example does not contradict any result given in the text, because, in this example, there is no $\hat x_i\in X_i$ such that $\omega_i\ge\hat x_i$ and $\omega_i=\hat x_i$.

**17.BB.2**　We shall prove the assertion by contradiction. Suppose that $(p,x)$ with $p\in\mathbb{R}^L_+$ and $p\neq0$ is a Walrasian quasiequilibrium, but it is not a Walrasian equilibrium. Then, by Proposition 17.BB.1 and the assumption that the consumption sets are nonnegative orthants, there exists a consumer $h$ such that $p\cdot\omega_h=0$. Also, by $\sum_i\omega_i\gg0$, $p\cdot\omega_k>0$ for some $k$. So define $H=\{h: p\cdot\omega_h=0\}$ and $K=\{k: p\cdot\omega_k>0\}$, then $H$ and $K$ constitute a nontrivial partition of the consumers. An application of the indecomposability condition implies that the consumers in $K$ desires some of the commodities owned by the consumers in $J$, say, commodity $\ell$. Again, by Proposition 17.BB.1, $x_k$ is preference-maximizing for every $k\in K$. Since (some of) the consumers in $K$ has strongly monotone preferences for $\ell$, we must then have $p_\ell>0$. Hence $p\cdot\omega_h>0$ for some $h\in H$, a contradiction.

**17.BB.3**　In order to argue the existence of an equilibrium, first of all, we assume that $\omega_i\gg0$ for both $i$; without this, only the existence of a Walrasian quasiequilibrium is guaranteed (Figure 15.B.10(a)). We also assume that the initial endowments $(\omega_1,\omega_2)$ do not constitute an equilibrium; if they do, there is nothing further to be proved. A final additional assumption is that the preferences are representable by differentiable utility functions. This assumption enables us to discuss tangency of offer curves and indifference curves, although it is not strictly necessary; an analogous argument is available for continuous, quasiconcave utility function as well, but it requires some knowledge on nonsmooth analysis, which we omit here.

Given these assumptions, the indifference curves of the two consumers that go though the initial endowment point must intersect. Since the offer curve are tangent to those indifference curves (p.518), they also intersect. This fact is illustrated in the figure below:

![Figure 17.BB.3](../images/chapter17/fig17-BB-3.png)

It is thus sufficient to prove that the offer curves intersect once again at a point not equal to the initial endowments (p. 519). In other words, we need to show that they do not get stuck within the Edgeworth Box.

Since the Edgeworth Box is bounded, in order to show that the offer curves cannot get stuck within it, it is sufficient to show that offer curves extend indefinitely. Formally, this can be established by proving the following three assertions for both consumers $i$. Here, by saying that $OC_i(p)$ is well defined, we mean that there is the unique utility maximizer under $p$.

1. The set $\{p\in\mathbb{R}^2: OC_i(p)$ is well defined$\}$ is open in $\mathbb{R}^2$.

2. Suppose that a sequence $\{p^n\}$ in $\mathbb{R}^2$ converges to a $p\in\mathbb{R}^2$ with $p\neq0$, $OC_i(p^n)$ is well defined for every $n$, and $OC_i(p)$ is not. Then

$$\text{Max}\ (OC_{1i}(p^n),OC_{2i}(p^n))\to\infty.$$

3. If $p\in-\mathbb{R}^2_+$, then $OC_i(p)$ is not well defined.

In fact, take the set of normalized price vectors to be $S=\{p\in\mathbb{R}^2: \|p\|=1\}$. Denote by $D_i$ the intersection of $S$ and the set $\{p\in\mathbb{R}^2: OC_i(p)$ is well defined$\}$. Starting from any strictly positive price vector on $S$, move a price vector $p$ along $S$ towards $(-1,0)$ or $(0,-1)$ until it gets out of $D_i$. By Assertion 3, $D_i$ does not intersect with $-\mathbb{R}^2_+$ and hence $p$ will eventually be outside $D_i$. By Assertion 1, $S\setminus D_i$ is closed and hence, for each direction towards $(-1,0)$ or $(0,-1)$, there is the “first” vector $p^*$ to be outside $D_i$. Then, by Assertion 2, $\text{Max}(OC_{1i}(p),OC_{2i}(p))\to\infty$ as $p\to p^*$. Hence the offer curve extends indefinitely.

We shall prove Assertion 1 by contradiction. Suppose that the set $\{p\in\mathbb{R}^2: OC_i(p)$ is well defined$\}$ is not open. Then there exist a sequence $\{p^n\}$ in $S\setminus D_i$ converging to a $p\in D_i$. By $\omega_i\gg0$, the correspondence that associates each $p$ to the budget set $\{x_i\in\mathbb{R}^2_+: p\cdot x_i\leq p\cdot\omega_i\}$ is continuous. Hence there exists a sequence $\{x^n_i\}_n$ in $\mathbb{R}^2_+$ such that $p^n\cdot x^n_i\leq p^n\cdot\omega_i$ and $x^n_i\to OC_i(p)$. We shall now construct another sequence $\{y^n_i\}_n$ in $\mathbb{R}^2_+$ such that $p^n\cdot y^n_i\leq p^n\cdot\omega_i$, $y^n_i\succ_i x^n_i$, and $\|y^n_i-x^n_i\|=1$. In fact, since $OC_i(p^n)$ is not well defined, there must exist a $\hat y^n_i\in\mathbb{R}^2_+$ such that $p^n\cdot\hat y^n_i\leq p^n\cdot\omega_i$, $\hat y^n_i\succ_i x^n_i$, and $\|\hat y^n_i-x^n_i\|>1$; otherwise, the utility maximizer on the restricted budget set $\{x_i\in\mathbb{R}^2_+: p^n\cdot x_i\leq p^n\cdot\omega_i$ and $\|x_i-x^n_i\|\leq1\}$, which always exists by the compactness, is the utility maximizer on the overall budget set $\{x_i\in\mathbb{R}^2_+: p\cdot x_i\leq p\cdot\omega_i\}$. Define

$$y^n_i=\frac{1}{\|\hat y^n_i-x^n_i\|}\hat y^n_i+\left(1-\frac{1}{\|\hat y^n_i-x^n_i\|}\right)x^n_i,$$

then $p^n\cdot y^n_i\leq p^n\cdot\omega_i$, $y^n_i\succ_i x^n_i$ by the strict convexity, and $\|y^n_i-x^n_i\|=1$. Thus $y^n_i$ is as desired. Hence the sequence $\{y^n_i\}_n$ is bounded. By taking a subsequence if necessary, we can assume that it is convergent. Denote the limit by $y_i$, then it is in the budget set under $p$ and satisfies $\|y_i-OC_i(p)\|=1$ and $y_i\succcurlyeq_i OC_i(p)$ by the continuity. By the strict convexity, we obtain $(1/2)y_i+(1/2)OC_i(p)\succ_i OC_i(p)$, which is a contradiction.

Assertion 2 can also be proved by contradiction. Suppose that there is a sequence $\{p^n\}$ in $D_i$ converging to a $p\in S\setminus D_i$ such that the sequence $\{\text{Max}(OC_{1i}(p^n),OC_{2i}(p^n))\}_n$ does not diverge to infinity. Then, by taking a subsequence if necessary, we can assume that $OC_i(p^n)$ converges to a $x_i\in\mathbb{R}^2_+$. Then $p\cdot x_i\leq p\cdot\omega_i$ and, by the continuity of the budget correspondence and of the preference, $x_i\succcurlyeq_i y_i$ for all $y_i\in\mathbb{R}^2_+$ with $p\cdot y_i\leq p\cdot\omega_i$, implying that $x_i=OC_i(p^n)$. This is a contradiction.

In order to prove Assertion 3, it is sufficient to prove that if $p\in-\mathbb{R}^2_{++}$, then $OC_i(p)$ is not well defined, because of Assertion 1 and the fact that the closure of $-\mathbb{R}^2_{++}$ is equal to $-\mathbb{R}^2_+$. So suppose that $p\in-\mathbb{R}^2_{++}$ and $OC_i(p)$ is well defined. By the utility maximization,

$$\{x_i\in\mathbb{R}^2_+: x_i\succcurlyeq_i OC_i(p)\}\subset\{x_i\in\mathbb{R}^2_+: p\cdot x_i\geq p\cdot\omega_i\}.$$

By $p\in-\mathbb{R}^2_{++}$, the set $\{x_i\in\mathbb{R}^2_+: p\cdot x_i\geq p\cdot\omega_i\}$ is compact, and hence so is $\{x_i\in\mathbb{R}^2_+: x_i\succcurlyeq_i OC_i(p)\}$. By the continuity, then, there exists a maximum on this set, which is in fact a global maximum on the whole $\mathbb{R}^2_+$. But this contradicts the local nonsatiation. Assertion 3 thus follows.

It follows directly from Assertion 3 that at equilibrium at least one price must be positive.

**17.BB.4**　Define $y'^*_1=y^*_1+(\sum_i x^*_i-\sum_i\omega_i-\sum_j y^*_j)\in\mathbb{R}^L$. Then $\sum_i x^*_i=\sum_i\omega_i+y'^*_1+\sum_{j\geq2}y^*_j$. Since $\sum_i x^*_i-\sum_i\omega_i-\sum_j y^*_j\in-\mathbb{R}^L_+$ by (iii') and $Y_1$ satisfies free disposal, $y'^*_1\in Y_1$. Since $p\cdot(\sum_i x^*_i-\sum_i\omega_i-\sum_j y^*_j)=0$ again by (iii'), $p\cdot y'^*_1=p\cdot y^*_1$. Thus, by (i), $p\cdot y'^*_1\geq p\cdot y_1$ for all $y_1\in Y_1$. Hence $(x^*,y'^*_1,y^*_2,\dots,y^*_J,p)$ is a Walrasian quasiequilibrium.

**17.BB.5**　Suppose that $x_{i\alpha}=\alpha x_i+(1-\alpha)x'_i$ and we have both $x_i\succ_i x_{i\alpha}$ and $x'_i\succ_i x_{i\alpha}$. By the continuity and the local nonsatiation, there exists an $x''_i\in X_i$ such that $x_i\succ_i x''_i\succ_i x_{i\alpha}$ and $x'_i\succ_i x''_i\succ_i x_{i\alpha}$. By the convexity,

$$x_{i\alpha}=\alpha x_i+(1-\alpha)x'_i\succcurlyeq_i x''_i,$$

which is a contradiction.

**17.BB.6**　Let $z_j\in\tilde y_j(x,y,p)$, $z'_j\in\tilde y_j(x,y,p)$, $\alpha\in[0,1]$, $y_{j\alpha}=\alpha z_j+(1-\alpha)z'_j$, and $y''_j\in\hat Y_j$. Then $p\cdot y_{j\alpha}=\alpha p\cdot z_j+(1-\alpha)p\cdot z'_j\geq\alpha p\cdot y''_j+(1-\alpha)p\cdot y''_j=p\cdot y''_j$. Hence $y_{j\alpha}\in\tilde y_j(x,y,p)$. Thus $\tilde y_j(x,y,p)$ is convex.

Let $q\in\tilde p(x,y,p)$, $q'\in\tilde p(x,y,p)$, $\alpha\in[0,1]$, $p_\alpha=\alpha q+(1-\alpha)q'$, and $p''\in\Delta$. Then

$$(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot p_\alpha$$

$$=\alpha(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot q+(1-\alpha)(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot q'$$

$$\geq\alpha(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot p''+(1-\alpha)(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot p''$$

$$=(\sum_i x_i-\sum_i\omega_i-\sum_j y_j)\cdot p''.$$

Hence $p_\alpha\in\tilde p(x,y,p)$. Thus $\tilde p(x,y,p)$ is convex.

**17.BB.7**　Let $p^n\to p$, $y^n\to y$, and $x^n\to x$. To prove that $\tilde y_j(\cdot)$ is upper hemicontinuous, let $z^n_j\to z_j$ and $z^n_j\in\tilde y_j(x^n,y^n,p^n)$. We need to show that $z_j\in\tilde y_j(x,y,p)$. Let $y'_j\in\hat Y_j$, then $p^n\cdot z^n_j\geq p^n\cdot y'_j$. As $n\to\infty$, we obtain $p\cdot z_j\geq p\cdot y'_j$. Hence $z_j\in\tilde y_j(x,y,p)$.

To prove that $\tilde p(\cdot)$ is upper hemicontinuous, let $q^n\to q$ and $q^n\in\tilde p(x^n,y^n,p^n)$. We need to show that $q\in\tilde p(x,y,p)$. Let $p'\in\Delta$, then

$$(\sum_ix^n_i-\sum_i\omega_i-\sum_jy^n_j)\cdot q^n\geq(\sum_ix^n_i-\sum_i\omega_i-\sum_jy^n_j)\cdot p'.$$

As $n\to\infty$, we obtain

$$(\sum_ix_i-\sum_i\omega_i-\sum_jy_j)\cdot q\geq(\sum_ix_i-\sum_i\omega_i-\sum_jy_j)\cdot p'.$$

Hence $q\in\tilde p(x,y,p)$.

**17.BB.8**　We assume that there are $I$ consumers, indexed by $i=1,\ldots,I$, with preferences $\succcurlyeq_i$ on the consumption set $\mathbb{R}^L_+$ and initial endowments $\omega_i\in\mathbb{R}_+$ of labor.

(a) We say that a vector $(x^*,v^*,p)$ in $\mathbb{R}^{LI}_+\times\mathbb{R}^{J_1}_+\times\cdots\times\mathbb{R}^{J_{L-1}}_+\times\mathbb{R}^L$ is an equilibrium if

(i) For every firm $j$ in sector $\ell$,

$$p_\ell\alpha_\ell(v^*_{\ell j})^{\beta_\ell}-p_Lv^*_{\ell j}\geq p_\ell\alpha_\ell(v_{\ell j})^{\beta_\ell}-p_Lv_{\ell j}$$

for every $v_{\ell j}\geq0$, where $\alpha_\ell=\gamma_\ell(\sum_jv^*_{\ell j})^{\rho_\ell}$.

(ii) For every $i$, $p\cdot x^*_i\leq p_L\omega_i+(1/I)\sum_{\ell,j}(p_\ell\alpha_\ell(v^*_{\ell j})^{\beta_\ell}-p_Lv^*_{\ell j})$ and if $x_i\succ_i x^*_i$, then $p\cdot x_i>p_L\omega_i+(1/I)\sum_{\ell,j}(p_\ell\alpha_\ell(v^*_{\ell j})^{\beta_\ell}-p_Lv^*_{\ell j})$.

(iii) For every $\ell<L$, $\sum_ix^*_{\ell i}=\sum_j\alpha_\ell(v^*_{\ell j})^{\beta_\ell}$, and $\sum_{\ell,j}v^*_{\ell j}=\sum_i\omega_i$.

(b) Condition (i) of Proposition 17.BB.2 is clearly satisfied. We assume that $\omega_i>0$ for all $i$, which guarantees that every Walrasian quasiequilibrium is actually an equilibrium. We can show that condition (iii) is met as follows:

Let $\bar\omega=\sum_i\omega_i>0$ be the total endowment of labor. Then the maximum producible amount of good $\ell$ is attained by using input $\bar\omega/J_\ell$ for each of the $J_\ell$ firms (by $0<\beta_\ell\leq1$) in sector $\ell$, which yields the production level

$$J_\ell\cdot\gamma_\ell\cdot\bar\omega^{-\rho_\ell}\cdot(\bar\omega/J_\ell)^{\beta_\ell}=\gamma_\ell\cdot J_\ell^{1-\beta_\ell}\cdot\bar\omega^{-\rho_\ell+\beta_\ell}.$$

Hence the set of feasible allocations is bounded, and thus compact. Let $r>\gamma_\ell\cdot\bar\omega^{-\rho_\ell+\beta_\ell}\cdot J_\ell^{1-\beta_\ell}$ for every $\ell$, and define $\hat X_i=\{x_i\in\mathbb{R}^L_+: x_{\ell i}\leq r\}$ and

$$\hat Y_{\ell j}=\{y_{\ell j}\in\mathbb{R}^L:\ -\bar\omega-1\leq y_{L\ell j}\leq0,\ 0\leq y_{\ell\ell j}\leq r,$$

$$\text{and } z_{k\ell j}=0\quad\text{for any } k\neq\ell,L.\}$$

(Note that $\hat Y_{\ell j}$ is not a subset of $Y_{\ell j}$, unlike the $\hat Y_j$ in the proof of Proposition 17.BB.2. But we will construct a fixed point correspondence so that, at a fixed point, the production plans are in the $Y_{\ell j}$.)

Define the wealth functions $w_i(\cdot)$ and the best responses correspondences $\tilde x_i(\cdot)$ and $\tilde p(\cdot)$ just as in the proof of Proposition 17.BB.2. The best response correspondences are convex valued and upper hemicontinuous.

As for the production sector, condition (ii) is not immediately satisfied by the current model because of the externalities. However, for each industry $\ell$, once we fix the value of the coefficient $\alpha_\ell$ by determining the labor inputs of the firms in the sector, then the production set of each firm satisfies (ii). Thus we can define the best response correspondence $\tilde y_{\ell j}(\cdot)$ of firm $j$ in sector $\ell$ by taking $\tilde y_{\ell j}(x,y,p)$ to be the set of profit maximizers on

$$\{z_{\ell j}\in\hat Y_{\ell j}: z_{\ell\ell j}=\gamma_\ell(-\textstyle\sum_jy_{L\ell j})^{\rho_\ell}(-z_{L\ell j})^{\beta_\ell}\}.$$

Then, $\tilde y_{\ell j}(\cdot)$ is convex valued and upper hemicontinuous. Thus there exists a fixed point $(x^*,y^*,p^*)$ with $y^*_{\ell j}\in Y_{\ell j}$, implying that it corresponds to a Walrasian equilibrium.

(c) Given an input level $v_\ell$, the maximum output level of good $\ell$ is attained by using $v_\ell/J_\ell$ units for each of the $J_\ell$ firms (by $0<\beta_\ell\leq1$), yielding the aggregate production level

$$\hat f_\ell(v_\ell)=J_\ell\gamma_\ell v_\ell^{\rho_\ell}(v_\ell/J_\ell)^{\beta_\ell}=\gamma_\ell J_\ell^{1-\beta_\ell}v_\ell^{\rho_\ell+\beta_\ell}.$$

Hence the aggregate production set of sector $\ell$ is given by this aggregate production function $\hat f_\ell(\cdot)$. It thus exhibits increasing, constant, and decreasing returns to scale, respectively if and only if $\rho_\ell+\beta_\ell>1$, $\rho_\ell+\beta_\ell=1$, and $\rho_\ell+\beta_\ell<1$. While there exists an equilibrium in the cases of constant and decreasing returns to scale, there is no equilibrium in the case of increasing returns to scale, because unboundedly large profits can be made at any (positive) output prices.

(d) If the externally of sector $\ell$ is internalized and the aggregate production set exhibits increasing returns to scale (that is, $\rho_\ell+\beta_\ell>1$), then the sector can attain an arbitrarily large profit. Hence a Walrasian equilibrium does not exist.

(e) We assume that $\rho_1>0$. Then, by $\beta_1=1$, the individual production function exhibits constant returns to scale and the aggregate production function exhibits increasing returns to scale. Because of the quasilinearity, there exists a normative representative consumer (Example 4.D.2) and his (direct) utility function (Exercise 4.D.4) is also quasilinear. Let it be $u(x_1)+x_2$. We assume that $u(\cdot)$ is differentiable and strictly concave. Let $v^*>0$ be the equilibrium level of labor input and $v^{**}>0$ be the socially optimal level of labor input. They can be graphically illustrated as follows. Note that $v^*<v^{**}$.

![Figure 17.BB.8](../images/chapter17/fig17-BB-8.png)

We shall now analytically prove that $v^*<v^{**}$. Note first that the equilibrium price of good 1 (with labor being the numeraire) is equal to $\alpha_1^{-1}=\gamma_1^{-1}v_1^{*-\rho_1}$. Thus the budget constraint of the representative consumer at the equilibrium is given by

$$\gamma_1^{-1}v_1^{*-\rho_1}x_1+x_2\leq\bar\omega.$$

Hence, for every $v\leq v^*$, the consumption vector $(\gamma_1v^{\rho_1+1},\bar\omega-v)$, which is made available by using the labor input $v$, satisfies this constraint, because

$$\gamma_1^{-1}v_1^{*-\rho_1}(\gamma_1v^{\rho_1+1})+\bar\omega-v=\bar\omega+v((v/v^*)^{\rho_1}-1)\leq\bar\omega.$$

Thus

$$u(\gamma_1v^{\rho_1+1})+(\bar\omega-v)\leq u(\gamma_1v^{*\rho_1+1})+(\bar\omega-v^*).$$

By the strict concavity of $u(\cdot)$, the demand is unique and hence, for any $v<v^*$,

$$u(\gamma_1v^{\rho_1+1})+(\bar\omega-v)<u(\gamma_1v^{*\rho_1+1})+(\bar\omega-v^*).$$

We must thus have $v^{**}\geq v^*$. To show that this weak inequality actually holds with equality, note that the first-order necessary condition for the utility maximization at the equilibrium is given by

$$u'(\gamma_1v^{*\rho_1+1})=\alpha_1^{-1}=\gamma_1^{-1}v_1^{*-\rho_1}.$$

On the other hand, the first-order necessary condition for the social optimum is given by

$$u'(\gamma_1v^{**\rho_1+1})=\gamma_1^{-1}v^{**-\rho_1}(\rho_1+1)^{-1}.$$

By $\rho_1>0$, these two first-order necessary conditions are not satisfied at the same labor input. Hence $v^*<v^{**}$.

**17.BB.9**　We shall only outline how the existence argument for the two-player-game approach should proceed. The details of the proofs, such as checking convexity and upper hemicontinuity, are exactly the same as in the proof of Proposition 17.BB.2, so we do not provide them here.

First, for each $j$, define a correspondence $\tilde y_j:\Delta\to\hat Y_j$ by taking $\tilde y_j(p)$ to be the set of the profit maximizers over $\hat Y_j$ under $p$. This is a convex valued, upper hemicontinuous correspondence. Associated with $\tilde y_j(\cdot)$, consider the profit function $\pi_j:\Delta\to\mathbb{R}_+$ by letting $\pi_j(p)$ be the maximized profit. This is a continuous function.

For each $i$, define the wealth function $w_i:\Delta\to\mathbb{R}$ by $w_i(p)=p\cdot\omega_i+\sum_j\theta_{ij}\pi_j(p)$. This is continuous (as so are the $\pi_j(\cdot)$) and satisfies $w_i(p)\geq p\cdot\hat x_i$ for every $p\in\Delta$. Moreover, $\sum_iw_i(p)=\sum_ip\cdot\omega_i+\sum_j\pi_j(p)$. Define then the individual demand correspondence $\tilde x_i:\Delta\to\hat X_i$ by letting $x_i\in\tilde x_i(p)$ if and only if $p\cdot x_i\leq w_i(p)$ and $x_i\succcurlyeq_i x'_i$ for all $x'_i\in\hat X_i$ satisfying $p\cdot x'_i<w_i(p)$. Then it is convex valued and upper hemicontinuous.

Define $Z=\sum_i\hat X_i-\{\sum_i\omega_i\}-\sum_j\hat Y_j$, then it is a convex, compact subset of $\mathbb{R}^L$. Define a correspondence $\tilde z:\Delta\to Z$ by $z(p)=\sum_i\tilde x_i(p)-\{\sum_i\omega_i\}-\sum_j\tilde y_j(p)$, then it is convex valued and upper hemicontinuous. Define a correspondence $\tilde p:Z\to\Delta$ by letting $\tilde p\in p(z)$ if and only if $p\cdot z\geq q\cdot z$ for every $q\in\Delta$, then it is convex valued and upper hemicontinuous. Finally, define a correspondence $\Psi:\Delta\times Z\to\Delta\times Z$ by $\Psi(p,z)=\tilde p(z)\times\tilde z(p)$, then it is convex valued and upper hemicontinuous.

By Kakutani's fixed point theorem, $\Psi(\cdot)$ has a fixed point $(p^*,z^*)$. Then $p^*\in p(z^*)$, $z^*\in z(p^*)$, $z^*\leq0$ and $p^*\cdot z^*=0$. By construction, there exists $(x^*_1,\ldots,x^*_I,y^*_1,\ldots,y^*_J)$ such that $x^*_i\in\tilde x_i(p^*)$, $y^*_j\in\tilde y_j(p^*)$, and $z^*=\sum_ix^*_i-\sum_i\omega_i-\sum_jy^*_j$. Then $(x^*_1,\ldots,x^*_I,y^*_1,\ldots,y^*_J,p^*)$ is a free disposal quasiequilibrium for the truncated economy. It is thus a true quasiequilibrium of the original, untruncated economy.
