---
title: "Chapter 18 Solutions"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "506–528"
printed_pages: "18-1—18-23"
transcribed: "2026-12-03"
---

**18.B.1**　Let $(x^*,y^*,p)$ be an equilibrium. Suppose that there is a coalition $S$ that can improve upon $x^*$. Then, for each $i\in S$, there exist $x_i\in\mathbb{R}^L_+$ and $y\in Y$ such that $x_i\succ_i x^*_i$ and $\sum_{i\in S}x_i=y+\sum_{i\in S}\omega_i$. By the preference maximization condition of the equilibrium, $p\cdot x_i>p\cdot\omega_i$. Hence $p\cdot y=\sum_{i\in S}(p\cdot x_i-p\cdot\omega_i)>0$. Since $Y$ is a convex cone, $p\cdot y^*=0$ and hence $p\cdot y>p\cdot y^*$. This contradicts the profit maximization condition. Hence $x^*$ must have the core property.

**18.B.2**　Define a three-consumer exchange economy by

$$u_i(x_i)=x_{1i}+x^{1/2}_{2i}-2,\quad\text{for }i=1,2,3$$

$$\omega_1=\omega_2=(1,1),\quad\omega_3=(0,4).$$

Note that consumers 1 and 2 have the same type. We shall show that an allocation $x^*=(x^*_1,x^*_2,x^*_3)$ defined by

$$x^*_1=(2-2^{1/2},\ 2),$$

$$x^*_2=(8^{1/2}+1-10^{1/2},\ 2),$$

$$x^*_3=(10^{1/2}-1-2^{1/2},\ 2).$$

is a core allocation and does not have the equal treatment property. In fact, the quasilinearity implies that, for each feasible allocation $x$ and for each coalition $S$, if

$$\sum_{i\in S}u_i(x_i)\geq\sum_{i\in S}\omega_{1i}+\#S\left(\sum_{i\in S}\omega_{2i}/\#S\right)^{1/2}-2(\#S),$$

then $S$ cannot improve upon $x$; this can be shown by applying the argument in the answer to Exercise 15.B.8 to coalition $S$. Denote the value on the right-hand side by $v(S)$. (This is the same notation as in Appendix A; by the quasilinearity, the exchange economy give rise to a TU-game $v$.) Then

$$v(\{i\})=v(\{1,2\})=0\quad\text{for every }i,$$

$$v(\{1,3\})=v(\{2,3\})=10^{1/2}-3,$$

$$v(\{1,2,3\})=18^{1/2}-4.$$

On the other hand,

$$u_1(x^*_1)=0,\quad u_2(x^*_2)=18^{1/2}-10^{1/2}-1,\quad u_3(x^*_3)=10^{1/2}-3.$$

Hence it is now easy to check that $x^*$ has the core property and $x^*_{11}<x^*_{12}$, that is, $x^*$ does not have the equal treatment property.

It is impossible to construct an example of this effect only with two consumers. In fact, the initial endowment allocation $(\omega_1,\omega_1)$ is the only allocation in the core. To see this, let $(x_1,x_2)$ be an allocation in the core and $(x_1,x_2)\neq(\omega_1,\omega_1)$, then $x_1\succcurlyeq_1\omega_1$ and $x_2\succcurlyeq_1\omega_1$. Hence, by the strict convexity, $(1/2)x_1+(1/2)x_2\succ_1\omega_1$. But since $(1/2)x_1+(1/2)x_2=\omega_1$, this is a contradiction.

**18.B.3**　Suppose that there exists a Walrasian equilibrium $(x^*,p)\in\mathbb{R}^{LHN}_+\times\mathbb{R}^L$ such that the $n$th and the $m$th individuals of type $h$ consume different bundles, that is, $x^*_{hm}\neq x^*_{hn}$. Then,

$$p\cdot\big((1/2)x^*_{hm}+(1/2)x^*_{hn}\big)$$

$$=(1/2)p\cdot x^*_{hm}+(1/2)p\cdot x^*_{hn}$$

$$\leq(1/2)p\cdot\omega_h+(1/2)p\cdot\omega_h=p\cdot\omega_h$$

and, by the strict convexity, we must have either

$$(1/2)x^*_{hm}+(1/2)x^*_{hn}\succ_h x^*_{hm}\quad\text{or}\quad(1/2)x^*_{hm}+(1/2)x^*_{hn}\succ_h x^*_{hn}.$$

This is a contradiction to the utility maximization condition of an equilibrium. Thus $x^*$ must have the equal treatment property.

**18.B.4**　Write $v=x_1-\omega_1$. By Taylor's formula (or simply the definition of the directional partial derivative), there exists a function $\varphi(\cdot)$ such that

$$u_h(x_h+\alpha v)-u_h(x_h)=\alpha\nabla u_h(x_h)\cdot v+\varphi(\alpha)$$

and $|\varphi(\alpha)|/\alpha\to0$ as $\alpha\to0$. Since $\nabla u_h(x_h)\cdot v$ is a positive constant (independent of $\alpha$), $u_h(x_h+\alpha v)-u_h(x_h)>0$ for any sufficiently small $\alpha>0$.

**18.B.5**　(a) [First printing errata: To be rigorous, the phrase in the parentheses “i.e., every individual consumes the same number of shoes of each kind” should be “i.e., every individual consumes the same number of shoes of each kind, possibly except for one individual, who consumes one more left shoes than right shoes”. This is because there is one more left shoes endowed with the economy and extra left shoes do not decrease utility.] It is easy to see that if all pairs are matched in a feasible allocation, then it is Pareto optimal. It is also easy to see that if some pair is not matched in a feasible allocation, then we can find a Pareto superior allocation by combining the unmatched pair. The statement of this question is simply the combination of these two facts.

(b) We claim that a feasible allocation has the core property if and only if, at the allocation, each owner of right shoes receives a pair of shoes.

To prove this, first let $x$ be a feasible allocation at which each owner of right shoes receives a pair of shoes. Suppose that there is a blocking coalition $S$, which contains $J$ owners of right shoes. This means that the whole coalition $S$ owns $J$ right shoes and, at $x$, it receives $J$ pairs of shoes. By the definition of a blocking coalition, every member of $S$ must receive at least as many as pairs as before, and some must receive more. The whole $S$ must thus receives more than $J$ pairs at the blocking allocation. However, this is not feasible because the whole $S$ owns only $J$ right shoes. Thus there is no coalition that blocks $x$ and $x$ is in the core.

Next, let $x$ be a Pareto optimal allocation in which some owner of right shoes receives no pair. Since there are $I+1$ owners of the left shoe and only $I$ right shoes are available in the economy, some owner of the left shoe receives none of the right shoes. Thus these two consumers' utility levels at $x$ are both zero. But if they form a coalition, then at least one of them can get a pair (and the other nothing). Hence the coalition can block $x$, implying that $x$ does not have the core property. Thus, if $x$ is in the core, then each owner of the right shoe receives a pair of the shoes.

(c) We claim that $(x,p)$ is an equilibrium if and only if $p$ is a positive multiple of $(p_R,p_L)=(1,0)$ and, at $x$, each owner of right shoes receives a pair of shoes.

Let's first suppose that $(x,p)$ is an equilibrium. By the utility maximization condition, $p\geq0$ and $p\neq0$. However, we cannot have $p\gg0$. The reason is as follows. If $p\gg0$, then each consumer can afford only a shoe. Thus the aggregate demand consists of at most $2I$ shoes (including both the right and the left ones). Hence at least a shoe is left unsold in the market, which contradicts the market clearing condition of an equilibrium and the profit maximization for the free disposal technology, together with $p\gg0$.

We must thus have either $p_R=0$ or $p_L=0$. If $p_R=0$ (and hence $p_L>0$), every owner of the left shoe demands a pair, which, again, contradicts the feasibility condition because there are $I+1$ owners of left shoes. We must thus have $p_L=0$ and $p_R>0$. Then each owner of the right shoe receives a pair.

It is easy to see that if a price vector $p$ is a positive multiple of $(p_R,p_L)=(1,0)$ and, at a feasible allocation $x$, each owner of the right shoe receives a pair of the shoes, then $(x,p)$ is an equilibrium. (The remaining left shoe can be assigned to any consumer.) The proof is thus completed.

(d) The core and the set of equilibrium allocations coincide, regardless of the value of $I$.

**18.C.1**　We shall prove the stated properties of an effective budget set by showing that it can be expressed as a parallel shift of the epigraph of some strictly concave function. (Let $D$ be a subset of $\mathbb{R}^{L-1}$ and $f: D\to\mathbb{R}$, then the epigraph of $f(\cdot)$ is defined to be the subset $\{(z,z_L)\in D\times\mathbb{R}:\ z_L\leq f(z)\}$ of $\mathbb{R}^L$, which we denote by $\text{epi}\,f$. It follows immediately from the definition of strict concavity that if $D$ is convex and $f(\cdot)$ is strictly concave, then its epigraph has an upper boundary containing no straight line.) Our strategy of proof can be more specifically explained as follows. Fix a consumer $i$. Let $a_{-i}=\{a'_{\ell k},a''_{\ell k}\}_{\ell<L,k\neq i}$ be the nonnegative bids of the other consumers with $\sum_{k\neq i}a'_{\ell k}>0$ and $\sum_{k\neq i}a''_{\ell k}>0$ for every $\ell<L$. For each $\ell<L$, define $h_\ell$: $(-\infty,\sum_{k\neq i}a'_{\ell k})\to\mathbb{R}$ by

$$h_\ell(z_\ell)=\frac{\big(\sum_{k\neq i}a''_{\ell k}\big)z_\ell}{\big(\sum_{k\neq i}a'_{\ell k}\big)-z_\ell},$$

then $h_\ell(\cdot)$ is strictly increasing and strictly convex. Write

$$U=\Big(-\infty,\ \sum_{k\neq i}a'_{1k}\Big)\times\cdots\times\Big(-\infty,\ \sum_{k\neq i}a'_{L-1,k}\Big)\subset\mathbb{R}^{L-1}.$$

Define $f: U\to\mathbb{R}$ by $f(z)=-\sum_{\ell<L}h_\ell(z_\ell)$, then $f(\cdot)$ is strictly decreasing and strictly concave. Define

$$E=\Big\{z\in U:\ \sum_{\ell<L}\text{Max}\big(h_\ell(z_\ell),0\big)\leq\omega_{Li}\Big\},$$

then $E$ is convex and closed, because the function $\sum_{\ell<L}\text{Max}(h_\ell(z_\ell),0)$ is convex on $U$ and

$$E\subset\Bigg(-\infty,\ \frac{\big(\sum_{k\neq i}a'_{1k}\big)\omega_{Li}}{\big(\sum_{k\neq i}a''_{1k}\big)+\omega_{Li}}\Bigg]\times\cdots\times\Bigg(-\infty,\ \frac{\big(\sum_{k\neq i}a'_{L-1,k}\big)\omega_{Li}}{\big(\sum_{k\neq i}a''_{L-1,k}\big)+\omega_{Li}}\Bigg].$$

Define then $D=\{z\in E:\ z_\ell\geq-\omega_{\ell i}\ \text{for every }\ell<L\}$, then $D$ is convex and closed. We shall now prove that:

The effective budget set $\{x_i\in\mathbb{R}^L_+:\ x_i-\omega_i\leq g(a_i;p(a_i,a_{-i}))\ \text{for some }a_i\in A_i\}$ is equal to $(\text{epi}\,(f|D)+(\omega_i))\cap(\mathbb{R}^{L-1}\times\mathbb{R}_+)$, where $g(\cdot)$, $p(\cdot)$, and $A_i$ are as explained in Example 18.C.3, and $f|D$ denotes the restriction of the function $f(\cdot)$ onto $D\subset U$.

To ease the notation, for each $\ell\leq L$, define $\hat p_\ell: \mathbb{R}^2_+\to\mathbb{R}$ by

$$\hat p_\ell(b_\ell)=\frac{\big(\sum_{k\neq i}a''_{\ell k}\big)+b''_\ell}{\big(\sum_{k\neq i}a'_{\ell k}\big)+b'_\ell}.$$

where $b_\ell=(b'_\ell,b''_\ell)\in\mathbb{R}^2_+$. This function assigns to each bid $b_\ell$ of consumer $i$ at trading post $\ell$ the market clearing price. Define $\hat g: \mathbb{R}^{2(L-1)}_+\to\mathbb{R}^L$ by $\hat g_\ell(b)=\hat p_\ell(b_\ell)^{-1}b''_\ell-b'_\ell$ for each $\ell<L$, and $\hat g_L(b)=\sum_{\ell<L}(\hat p_\ell(b)b'_\ell-b''_\ell)$, where $b=(b_1,\dots,b_{L-1})$. This function assigns to bids $b$ of consumer $i$ the transaction bundle that he ends up with. (In fact, for each $\ell<L$, $\hat g_\ell(b)$ is uniquely determined by $b_\ell$.) With this notation, we have

$$(x_i\in\mathbb{R}^L_+:\ x_i-\omega_i\leq g(a_i;p(a_i,a_{-i}))\ \text{for some }a_i\in A_i)$$

$$=(z\in\mathbb{R}^L:\ -\omega_i\leq z\leq\hat g(b)\ \text{for some }b\in A_i)+(\omega_i).$$

Although our formulation allows the consumers to put both the good (on the offer side) and the money (on the bid side) simultaneously at a trading post, it turns out that they can enjoy exactly the same excess demands by concentrating on one side at each post. Formally, for each $b\in A_i$, there exists $c\in A_i$ such that $c'_\ell c''_\ell=0$ for every $\ell<L$ and $\hat g(b)=\hat g(c)$. To see this, for any given $b\in A_i$ and any $\ell<L$, define $c\in\mathbb{R}^{2(L-1)}_+$ as follows:

If $\hat g(b)=0$, the $c_\ell=0$;

If $\hat g_\ell(b)>0$, then $c_\ell=(0,\ \hat p_\ell(b)\hat g_\ell(b))$;

If $\hat g_\ell(b)<0$, then $c_\ell=(-\hat g_\ell(b),\ 0)$.

It follows immediately from the definition that $c'_\ell\leq b'_\ell$ and $c''_\ell\leq b''_\ell$, implying that $c\in A_i$. With a bit of calculation, we can show that $\hat g(b)=\hat g(c)$.

We shall next show that $D=\{(\hat g_1(b),\dots,\hat g_{L-1}(b))\in\mathbb{R}^{L-1}:\ b\in A_i\}$. First let $b\in A_i$ with $b'_\ell b''_\ell=0$. Then

$$\hat g_\ell(b)=0\quad\text{if }b_\ell=0;$$

$$\hat g_\ell(b)=-b'_\ell<0\quad\text{if }b'_\ell>0;$$

$$\hat g_\ell(b)=\Big(\sum_{k\neq i}a'_{\ell k}\big/\big(\sum_{k\neq i}a''_{\ell k}+b''_\ell\big)\Big)b''_\ell>0\quad\text{if }b''_\ell>0;$$

Hence $-\omega_{\ell i}\leq\hat g_\ell(b)<\sum_{k\neq i}a'_{\ell k}$. Moreover

$$h_\ell(\hat g_\ell(b))=0\quad\text{if }b_\ell=0;$$

$$h_\ell(\hat g_\ell(b))=-\frac{\big(\sum_{k\neq i}a''_{\ell k}\big)b'_\ell}{\big(\sum_{k\neq i}a'_{\ell k}\big)-b'_\ell}<0\quad\text{if }b'_\ell>0;$$

$$h_\ell(\hat g_\ell(b))=b''_\ell>0\quad\text{if }b''_\ell>0;$$

Thus $\sum_{\ell<L}\text{Max}(h_\ell(z_\ell),0)=\sum_{\ell<L}b''_\ell\leq\omega_{Li}$. Hence $(\hat g_1(b),\dots,\hat g_{L-1}(b))\in D$.

Conversely, let $z\in D$, then define $b\in\mathbb{R}^{2(L-1)}_+$ with $b'_\ell b''_\ell=0$ as follows:

If $z_\ell=0$, then $b_\ell=0$;

If $z_\ell>0$, then $b_\ell=(0,\ h_\ell(z_\ell))$;

If $z_\ell<0$, then $b_\ell=(-z_\ell,\ 0)$.

Then $b'_\ell=-z_\ell\leq\omega_{\ell i}$ and $\sum_\ell b''_\ell=\sum_\ell h_\ell(z_\ell)\leq\omega_{Li}$. Hence $b\in A_i$. We have thus proved that $D=\{(\hat g_1(b),\dots,\hat g_{L-1}(b))\in\mathbb{R}^{L-1}:\ b\in A_i\}$.

It is easy to show that $\hat g_L(b)=f(\hat g_1(b),\dots,\hat g_{L-1}(b))$ for every $b\in A_i$. Hence

$$(\{(z,z_L)\in D\times\mathbb{R}:\ z_L=f(z)\}=\{\hat g(b)\in\mathbb{R}^L:\ b\in A_i\}.$$

By taking the free disposal (comprehensive) hull in $D\times\mathbb{R}$, we obtain

$$((z,z_L)\in D\times\mathbb{R}:\ (z,z_L)\leq(z',f(z'))\ \text{for some }z'\in D)$$

$$=((z,z_L)\in D\times\mathbb{R}:\ (z,z_L)\leq\hat g(b)\ \text{for some }b\in A_i).$$

Since $f(\cdot)$ is strictly decreasing, the left-hand side is equal to $\text{epi}\,(f|D)$.

By the definition of $D$, the right-hand side is equal to

$$((z,z_L)\in D\times\mathbb{R}:\ \text{there exists }b\in A_i\ \text{such that }z_L\leq\hat g_L(b)$$

$$\text{and }-\omega_{\ell i}\leq z_\ell\leq\hat g_\ell(b)\ \text{for every }\ell<L).$$

By adding the initial endowment $\omega_i$ to both sides, we know that $\text{epi}\,(f|D)+(\omega_i)$ is equal to

$$((z,z_L)\in D\times\mathbb{R}:\ \text{there exists }b\in A_i\ \text{such that }z_L\leq\hat g_L(b)$$

$$\text{and }-\omega_{\ell i}\leq z_\ell\leq\hat g_\ell(b)\ \text{for every }\ell<L)+(\omega_i).$$

Finally, by taking the intersection with $\mathbb{R}^{L-1}\times\mathbb{R}_+$, we obtain

$$(\text{epi}\,(f|D)+(\omega_i))\cap(\mathbb{R}^{L-1}\times\mathbb{R}_+)$$

$$=((z,z_L)\in\mathbb{R}^L:\ -\omega_i\leq z\leq\hat g(b)\ \text{for some }b\in A_i)+(\omega_i).$$

The proof is thus completed.

When $L=3$ and $\omega_i\gg0$, the effective budget set can be depicted as follows.

![Figure 18.C.1](../images/chapter18/fig18C1-effective-budget-set.png)

**18.D.1**　Let $(x^*_1,x^*_2)$ be a feasible allocation such that $x^*_i\succcurlyeq_i\omega_i$ for both $i$. Write $z_i=x^*_i-\omega_i$. It is sufficient to prove that $\omega_i+z_i\succcurlyeq_i\omega_i-z_i$ for both $i$. Suppose not, then $\omega_i-z_i\succ_i\omega_i+z_i$ for some $i$. Then, by the strict convexity,

$$(1/2)(\omega_i-z_i)+(1/2)(\omega_i+z_i)=\omega_i\succ_i\omega_i+z_i=x^*_i.$$

This contradicts the assumption that $x^*_i\succcurlyeq_i\omega_i$. We must thus have $\omega_i+z_i\succcurlyeq_i\omega_i-z_i$ for both $i$.

**18.E.1**　The homogeneity of degree zero can be proved by noticing that, for every $\lambda>0$, any allocation $(x^*_1,\dots,x^*_H)$ for the $H$ types solves the maximization problem (18.E.2) with a profile $(\mu_1,\dots,\mu_H)$ if and only if it does so with the profile $(\lambda\mu_1,\dots,\lambda\mu_H)$.

As for the concavity, let $\mu\in\mathbb{R}^H_+$, $\mu'\in\mathbb{R}^H_+$, and $t\in[0,1]$. Let $x=(x_1,\dots,x_H)\in\mathbb{R}^{LH}$ be a solution with $\mu$ and $x'=(x'_1,\dots,x'_H)\in\mathbb{R}^{LH}$ be a solution with $\mu'$. Define $\mu''=t\mu+(1-t)\mu'\in\mathbb{R}^H_+$. Define $x''=(x''_1,\dots,x''_H)\in\mathbb{R}^{LH}$ by $x''_h=(t\mu_h/\mu''_h)x_h+((1-t)\mu'_h/\mu''_h)x'_h$ for each $h$, then $x''$ is feasible with $\mu''$. Moreover, since $u_h(\cdot)$ is concave,

$$u_h(x''_h)\geq(t\mu_h/\mu''_h)u_h(x_h)+((1-t)\mu'_h/\mu''_h)u_h(x'_h).$$

Hence, by multiplying $\mu''_h$ and taking the summation over $h$, we obtain

$$\sum_h\mu''_hu_h(x''_h)\geq tv(\mu)+(1-t)v(\mu').$$

By the definition of $v(\cdot)$, $v(\mu'')\geq\sum_h\mu''_hu_h(x''_h)$. Thus $v(\mu'')\geq tv(\mu)+(1-t)v(\mu')$. Hence $v(\cdot)$ is concave.

**18.E.2**　Because of the strong monotonicity of the $u_h(\cdot)$ and the interior solution, we can replace the inequality constraints (i) of (18.E.2) by the equalities and neglect (ii). Since $\partial[\sum_k\bar\mu_ku_k(x^*_k)]/\partial\bar\mu_h=u_h(x^*_h)$ and $\partial[\sum_k\bar\mu_k(x^*_k-\omega_k)]/\partial\bar\mu_h=-(\omega_h-x^*_h)$, the envelop theorem (Theorem M.L.1) implies (18.E.5).

**18.E.3**　[First printing errata: In order to obtain an example of the desired property, we should not require the value function $v(\cdot)$ to be differentiable. If $v(\cdot)$ is not differentiable, we should define the marginal contribution of type $h$ at $\bar\mu$ is defined as

$$\lim_{\mu_h<\bar\mu_h,\ \mu_h\to\bar\mu_h}\frac{v(\bar\mu_1,\dots,\bar\mu_{h-1},\mu_h,\bar\mu_{h+1},\dots,\bar\mu_H)-v(\bar\mu)}{\mu_h-\bar\mu_h}.$$

That is, it is defined as the partial derivative of $v(\cdot)$ with respect to $\mu_h$ from the left.] We consider an example with two types, $h=1,2$. Let $\omega_1=(2,0,0)$ and $\omega_2=(0,2,0)$. For both $h$, define $\psi_h: \mathbb{R}^2_+\to\mathbb{R}$ by $\psi_h(x_{1h},x_{2h})=\sqrt{\text{min}(x_{1h},x_{2h})}$, then $\psi_h(\cdot)$ is concave and not differentiable at any $(x_{1h},x_{2h})$ with $x_{1h}=x_{2h}$. Define then $u_h(x_h)=\psi_h(x_{1h},x_{2h})+x_{3h}$, then $u_h(\cdot)$ is concave and not differentiable at any $x_h$ with $x_{1h}=x_{2h}$.

Let $\bar\mu=(1,1)$. By the symmetry and the L-shaped preferences, the following constitute the class of the equilibria:

$$p=(p_1,p_2,p_3)\in\mathbb{R}^3_+\quad\text{with }p_1+p_2=1/2\text{ and }p_3=1;$$

$$x^*_1=(1,\ 1,\ p_1-p_2)\quad\text{and}\quad x^*_2=(1,\ 1,\ p_2-p_1).$$

Note that the kinks of the identical L-shaped preferences admit multiple supporting price vectors at $(x^*_{1h},x^*_{2h})=(1,1)$ $(h=1,2)$, and the consumption allocations for the numeraire depend on the choice of the equilibrium price vectors. The utility levels at the equilibrium allocations are given by

$$u_1(x^*_1)=1+p_1-p_2\quad\text{and}\quad u_2(x^*_2)=1-p_1+p_2.$$

Let's now calculate the values $v(\mu)$ for $\mu$ near $\bar\mu=(1,1)$. If $0\leq\mu_1\leq1$, then the L-shaped preferences and the strict concavity of the square root imply that the following constitute the class of the solution to problem (18.E.2):

$$x_1=\big(2\mu_1/(\mu_1+1),\ x_{21},\ x_{31}\big),\quad x_2=\big(2\mu_1/(\mu_1+1),\ x_{22},\ x_{32}\big).$$

$$x_{21}\geq2\mu_1/(\mu_1+1),\quad x_{22}\geq2\mu_1/(\mu_1+1),\quad x_{21}+x_{22}\leq2,$$

$$x_{31}+x_{32}=0.$$

Hence $v(\mu_1,1)=(\mu_1+1)\sqrt{2\mu_1/(\mu_1+1)}=\sqrt{2\mu_1/(\mu_1+1)}$. Likewise, if $0\leq\mu_2\leq1$, then $v(1,\mu_2)=\sqrt{2\mu_2/(\mu_2+1)}$.

The marginal contribution of each type at $\bar\mu=(1,1)$ can be calculated as follows:

$$\lim_{\mu_1<1,\ \mu_1\to1}\frac{v(\mu_1,1)-v(1,1)}{\mu_1-1}=\lim_{\mu_2<1,\ \mu_2\to1}\frac{v(1,\mu_2)-v(1,1)}{\mu_2-1}=3/2.$$

Hence, for example, if $p_1=p_2=1/2$, then both types get less than their marginal contribution at the equilibrium.

**18.AA.1**　Any partition $S_1,\dots,S_N$ (in the standard sense) is a generalized partition with $\delta_n=1$ for every $n$. Here is another kind of example: $I=(1,2,3,4,5)$, $N=4$, $S_1=\{1,2,3\}$, $S_2=\{3,4,5\}$, $S_3=\{1,2\}$, $S_4=\{4,5\}$, and $\delta_n=1/2$ for all $n$.

Suppose first that a TU game $(I,v)$ has a nonempty core. Let a utility outcome $u\in\mathbb{R}^I$ be in its core. Let $S_1,\dots,S_N$ be a generalized partition and the $\delta_n$ $(1\leq n\leq N)$ be the corresponding weights. Then

$$\sum_{n=1}^{N}\delta_n v(S_n)\leq\sum_{n=1}^{N}\delta_n\Big(\sum_{i\in S_n}x_i\Big)=\sum_{\{(i,n):\,i\in S_n\}}\delta_n x_i=\sum_{i=1}^{I}x_i\Big(\sum_{\{n:\,S_n\ni i\}}\delta_n\Big)=\sum_{i=1}^{I}x_i=v(I).$$

Hence $(I,v)$ is balanced.

Suppose conversely that $(I,v)$ is balanced. To show the nonemptiness of its core, we consider a maximization problem whose solution is guaranteed to exist by the balancedness, then apply the duality theorem of linear programming (Theorem M.M.1) to derive the existence of a solution to the dual minimization problem, and show that this existence implies the nonemptiness of the core.

Denote by $\mathcal{P}$ the set of all coalitions (that is, the set of all nonempty subsets of $I$). Consider the following maximization problem:

$$\text{Max}_{((\delta_S)_{S\in\mathcal{P}},\gamma)\geq0}\ \sum_{S\in\mathcal{P}}v(S)\delta_S-v(I)\gamma$$

$$\text{s.t.}\quad\sum_{S\ni i}\delta_S-\gamma\leq1\quad\text{for all }i,$$

$$-\sum_{S\ni i}\delta_S+\gamma\leq-1\quad\text{for all }i.$$

Note that the objective function is linear with coefficients $v(S)$ $(S\in\mathcal{P})$ and $-v(I)$, and the left-hand side of the constraints can be written by means of the $2I\times2^I$ matrix such that, after assigning a number $m$ $(1\leq m\leq2^I-1)$ to each coalition:

- The $(\ell,m)$ entry of the matrix is $1$ if $\ell\leq I$, $m<2^I$, and player $\ell$ belongs to coalition $m$;
- The $(\ell,m)$ entry of the matrix is $-1$ if $\ell>I$, $m<2^I$, and player $\ell-I$ belongs to coalition $m$;
- The $(\ell,m)$ entry of the matrix is $0$ if $\ell\leq I$, $m<2^I$, and player $\ell$ does not belong to coalition $m$;
- The $(\ell,m)$ entry of the matrix is $0$ if $\ell>I$, $m<2^I$, and player $\ell-I$ does not belong to coalition $m$;
- The $(\ell,2^I)$ entry of the matrix is $-1$ if $\ell\leq I$;
- The $(\ell,2^I)$ entry of the matrix is $1$ if $\ell>I$.

Define $((\delta^*_S)_{S\in\mathcal{P}},\gamma^*)$ by $\delta^*_S=0$ for all $S\neq I$, $\delta^*_I=1$, and $\gamma^*=0$. We now show that $((\delta^*_S)_{S\in\mathcal{P}},\gamma^*)$ is a solution. It is easy to see that it satisfies that constraints and $\sum_{S\in\mathcal{P}}v(S)\delta^*_S-v(I)\gamma^*=v(I)$. Let $((\delta_S)_{S\in\mathcal{P}},\gamma)\geq0$ satisfy the constraints, then $\sum_{S\ni i}\delta_S-\gamma=1$ for all $i$ and hence the $(1/(1+\gamma))\delta_S$ constitute balancing weights for the generalized partition $\mathcal{P}$. Thus, by the balancedness, $\sum_{S}v(S)(1/(1+\gamma))\delta_S-v(I)\leq0$, that is, $\sum_{S}v(S)\delta_S-v(I)\gamma\leq v(I)$. Hence $((\delta^*_S)_{S\in\mathcal{P}},\gamma^*)$ is a solution. Thus, by the Duality Theorem, the minimization problem:

$$\text{Min}_{((y_i),(z_i))\geq0}\ \sum_{i\in I}y_i-\sum_{i\in I}z_i$$

$$\text{s.t.}\quad\sum_{i\in S}y_i-\sum_{i\in S}z_i\geq v(S)\quad\text{for all }S\in\mathcal{P},$$

$$-\sum_{i\in I}y_i+\sum_{i\in I}z_i\geq-v(I),$$

has a solution $((y^*_i),(z^*_i))\geq0$. By the constraints, $(y^*_i-z^*_i)_{i\in I}$ belongs to the core of $(I,v)$. So the core is nonempty.

**18.AA.2**　This can be proved by Exercise 18.AA.1 and the fact that $S$ and $T$ constitute a generalized partition with coefficients $\delta_S=\delta_T=1$. But a more direct proof is also available. Namely, suppose that $v(S)+v(T)>v(I)$. Let $u$ be a utility outcome such that $\sum_{i\in S}u_i\geq v(S)$ and $\sum_{i\in T}u_i\geq v(T)$, then $\sum_{i\in I}u_i=\sum_{i\in S}u_i+\sum_{i\in T}u_i\geq v(S)+v(T)>v(I)$. So $u$ is not feasible for the grand coalition and hence does not belong to the core. Hence the core must be empty if $v(S)+v(T)>v(I)$. The contraposition of this is the statement of the exercise.

**18.AA.3**　It was shown in the text that the proportional allocation belongs to the core. To prove that it is the only one, let $f(z)=cz$ with $c>0$, then any feasible utility outcome $u=(u_1,\dots,u_I)$ satisfies $\sum_i u_i=c\big(\sum_i\omega_i\big)$ and the proportion allocation $u^*=(u^*_1,\dots,u^*_I)$ satisfies $u^*_i=c\omega_i=v(\{i\})$. Thus if a feasible utility outcome $u$ is not equal to $u^*$, then there must exist $i\in I$ such that $u_i<v(\{i\})$. Hence $u$ does not belong to the core. Thus the proportional allocation is the only allocation that belongs to the core.

**18.AA.4**　The following proof is a bit lengthy, but it is direct in the sense that it uses neither the four axioms nor the linear combination of Exercises 18.AA.5 and 18.AA.6.

If $\#S=1$, then (18.AA.2) trivially holds. So suppose $\#S\geq2$ and $\{i,h\}\subset S$. For any $T\subset S$, let $\Pi(T)$ be the set of all one-to-one functions from $T$ onto itself. Then

$$\sum_{i\in S}Sh_i(S,v)=\sum_{\pi\in\Pi(S)}(1/(\#S)!)m(S(\pi,i),i)$$

$$=(1/(\#S)!)\sum_{\pi\in\Pi(S)}m(S(\pi,i),i)=(1/(\#S)!)(\#S)!v(S)=v(S).$$

To show the first equality of (18.AA.2), note that

$$Sh_i(S\setminus\{h\},v)=(1/(\#S-1)!)\sum_{\pi\in\Pi(S\setminus\{h\})}m(\pi,i).$$

Here, for each $\pi\in\Pi(S\setminus\{h\})$, there are exactly $\#S$ elements of $\Pi(S)$ whose restriction onto $S\setminus\{h\}$ is equal to $\pi$. Hence

$$Sh_i(S\setminus\{h\},v)=(1/(\#S-1)!)\sum_{\pi\in\Pi(S)}(1/\#S)m(\pi|(S\setminus\{h\}),i)$$

$$=(1/(\#S)!)\sum_{\pi\in\Pi(S)}m(\pi|(S\setminus\{h\}),i),$$

where $\pi|(S\setminus\{h\})$ denotes the restriction of $\pi\in\Pi(S)$ onto $S\setminus\{h\}$. Hence

$$Sh_i(S,v)-Sh_i(S\setminus\{h\},v)=(1/(\#S)!)\sum_{\pi\in\Pi(S)}\big(m(\pi,i)-m(\pi|(S\setminus\{h\}),i)\big).$$

Now define

$$\Pi_1=\{\pi\in\Pi(S):\ \pi(i)<\pi(h)\},$$

$$\Pi_2=\{\pi\in\Pi(S):\ \pi(i)>\pi(h)\},$$

then $\Pi_1$ and $\Pi_2$ constitute a nontrivial partition of $\Pi$. Define $P: \Pi(S)\to\Pi(S)$ so that, for each $\pi\in\Pi(S)$, $P(\pi)$ is obtained from $\pi$ by permuting $i$ and $h$. Then the restrictions $P|\Pi_1$ and $P|\Pi_2$ are one-to-one and onto mappings between $\Pi_1$ and $\Pi_2$ (and, in fact, each one of them is the inverse of the other).

If $\pi\in\Pi_1$, then $S(\pi,i)=S(\pi|(S\setminus\{h\}),i)$ and hence

$$m(\pi,i)-m(\pi|(S\setminus\{h\}),i)=0.$$

If $\pi\in\Pi_2$, then:

$$m(\pi,i)-m(\pi|(S\setminus\{h\}),i)$$

$$=v(S(\pi,i)\cup\{i\})-v(S(\pi,i))-v((S(\pi,i)\setminus\{h\})\cup\{i\})+v(S(\pi,i)\setminus\{h\}).$$

Therefore,

$$Sh_i(S,v)-Sh_i(S\setminus\{h\},v)$$

$$=(1/(\#S)!)\Big(\sum_{\pi\in\Pi_2}v(S(\pi,i)\cup\{i\})-\sum_{\pi\in\Pi_2}v(S(\pi,i))$$

$$-\sum_{\pi\in\Pi_2}v((S(\pi,i)\setminus\{h\})\cup\{i\})+\sum_{\pi\in\Pi_2}v(S(\pi,i)\setminus\{h\})\Big).$$

Similarly,

$$Sh_h(S,v)-Sh_h(S\setminus\{i\},v)$$

$$=(1/(\#S)!)\Big(\sum_{\pi\in\Pi_1}v(S(\pi,h)\cup\{h\})-\sum_{\pi\in\Pi_1}v(S(\pi,h))$$

$$-\sum_{\pi\in\Pi_1}v((S(\pi,h)\setminus\{i\})\cup\{h\})+\sum_{\pi\in\Pi_1}v(S(\pi,h)\setminus\{i\})\Big).$$

Hence, if $\pi_1\in\Pi_1$ and $\pi_2=P(\pi_1)$ (and hence $\pi_2\in\Pi_2$ and $\pi_1=P(\pi_2)$), then

$$S(\pi_2,i)\cup\{i\}=S(\pi_1,h)\cup\{h\},$$

$$S(\pi_2,i)=(S(\pi_1,h)\setminus\{i\})\cup\{h\},$$

$$(S(\pi_2,i)\setminus\{h\})\cup\{i\}=S(\pi_1,h),$$

$$S(\pi_2,i)\setminus\{h\}=S(\pi_1,h)\setminus\{i\}.$$

We thus obtain $Sh_i(S,v)-Sh_i(S\setminus\{h\},v)=Sh_h(S,v)-Sh_h(S\setminus\{i\},v)$.

**18.AA.5**　Suppose that a utility outcome $u$ of the unanimity game $(I,v)$ of $S$ satisfies the efficiency, symmetry, and dummy axioms. By the efficiency axiom, $\sum_{i\in I}u_i=v(S)$. By the definition of a unanimity game, if $i\notin S$, then $v(T\cup\{i\})-v(T)=0$ for every $T$. Hence, by the dummy axiom, $u_i=0$. Thus $\sum_{i\in S}u_i=v(S)$. To apply the symmetry axiom, note that if another game $(I,v')$ is identical to $(I,v)$ except that the roles of the two players $i\in S$ and $h\in S$ are permuted, then, in fact, $(I,v')$ is identical to $(I,v)$. Thus the symmetry axiom requires $u_i=u_h$. Hence, by $\sum_{i\in S}u_i=v(S)$, we obtain $u_i=v(S)/\#S$ for every $i\in S$.

**18.AA.6**　Let $\mathcal{P}$ be the set of all coalitions and, for each $S\in\mathcal{P}$, denote by $(I,v_S)$ the unanimity game such that, for every $T\in\mathcal{P}$, $v(T)=1$ if $S\subset T$ and $v(T)=0$ otherwise. Denote by $G$ the vector space of all TU-games on $I$. By $\#\mathcal{P}=2^I-1$, $\dim G=2^I-1$. Define $f: \mathbb{R}^{2^I-1}\to G$ by $f((\alpha_S)_{S\in\mathcal{P}})=\sum_{S\in\mathcal{P}}\alpha_S v_S$, then this is a linear transformation. For the first statement, therefore, it is sufficient to prove that $f(\cdot)$ is onto. For this, by $\dim G=2^I-1$, it is sufficient to show that if $f((\alpha_S)_{S\in\mathcal{P}})=0$, then $\alpha_S=0$ for all $S\in\mathcal{P}$. We shall now establish this by induction on $\#S$.

Suppose that $f((\alpha_S)_{S\in\mathcal{P}})=0$. Let $S\in\mathcal{P}$ and $\#S=1$. Then, for every $T\in\mathcal{P}$, $v_T(S)=1$ if $T=S$ and $v_T(S)=0$ otherwise. Hence $f((\alpha_T)_{T\in\mathcal{P}})(S)=\sum_{T\in\mathcal{P}}\alpha_T v_T(S)=\alpha_S$. Thus $\alpha_S=0$. Suppose now that $S\in\mathcal{P}$ and, for every $T\in\mathcal{P}$, if $\#T<\#S$, then $\alpha_T=0$. Then

$$f((\alpha_T)_{T\in\mathcal{P}})(S)=\sum_{\{T\in\mathcal{P}:\,T\subset S\}}\alpha_T v_T(S)=\sum_{\{T\in\mathcal{P}:\,T\subset S,\,\#T\geq\#S\}}\alpha_T v_T(S).$$

But here, $\{T\in\mathcal{P}: T\subset S, \#T\geq\#S\}=\{S\}$. Hence $f((\alpha_T)_{T\in\mathcal{P}})(S)=\alpha_S$. Thus $\alpha_S=0$. This completes the proof of the first part.

To show the second part, for each $S\in\mathcal{P}$, let $u^S$ be the utility outcome for $v^S$ identified in Exercise 18.AA.5. (That is, $u^S_i=1/\#S$ for every $i\in S$ and $u^S_i=0$ for any $i\notin S$.) Let $v=\sum_{S\in\mathcal{P}}\alpha_S v_S$ be a TU-game on $I$. We shall prove that the utility outcome $\sum_{S\in\mathcal{P}}\alpha_S u^S$ is the only one that satisfies the four axioms. Since each $u^S$ satisfies the efficiency, symmetry, and dummy axioms, the linearity axiom implies that if there exists a utility outcome that satisfies the four axioms, then it must be $\sum_{S\in\mathcal{P}}\alpha_S u^S$. It is therefore sufficient to prove that $\sum_{S\in\mathcal{P}}\alpha_S u^S$ actually satisfies the four axioms. Our of the four, the linearity axiom is satisfied by construction. The efficiency axiom can be easily checked. It thus remains to verify the dummy and symmetry axioms.

Let $i\in I$ satisfy $v(S)-v(S\setminus\{i\})=0$ for every $S\in\mathcal{P}$. We shall prove by induction on $\#S$ that, for every $S\in\mathcal{P}$, if $i\in S$, then $\alpha_S=0$. Let $S\in\mathcal{P}$ be as such. Let $\#S=1$, then $S=\{i\}$. Hence $v(S)=\alpha_S$. On the other hand, $v(S)-v(\emptyset)=v(S)=0$. Thus $\alpha_S=0$. Suppose now that $S\in\mathcal{P}$, $i\in S$, and, for every $T\in\mathcal{P}$, if $\#T<\#S$ and $i\in T$, then $\alpha_T=0$. Then

$$v(S)-v(S\setminus\{i\})=\sum_{\{T\in\mathcal{P}:\,i\in T,\,T\subset S\}}\alpha_T v_T(S)=\sum_{\{T\in\mathcal{P}:\,i\in T,\,T\subset S,\,\#T\geq\#S\}}\alpha_T v_T(S).$$

But here, $\{T\in\mathcal{P}: i\in T, T\subset S, \#T\geq\#S\}=\{S\}$. Thus $\alpha_S=0$. This completes the proof of the dummy axiom.

As for the symmetry condition, assume that another game $(I,v')$ is identical to $(I,v)$ except that the roles of the two players $i$ and $h$ are permuted. Define $\tau: \mathcal{P}\to\mathcal{P}$ by $\tau(S)=S$ if $\{i,h\}\subset S$ or $\{i,h\}\cap S=\emptyset$, $\tau(S)=(S\setminus\{i\})\cup\{h\}$ if $i\in S$ and $h\notin S$, and $\tau(S)=(S\setminus\{h\})\cup\{i\}$ if $i\notin S$ and $h\in S$. Then $\tau(\cdot)$ is one-to-one and onto, $\tau=\tau^{-1}$, $\{S\in\mathcal{P}: i\in S\}=\{S\in\mathcal{P}: h\in\tau(S)\}$, and $\#S=\#\tau(S)$. Moreover, for each $S\in\mathcal{P}$ and $T\in\mathcal{P}$, $S\subset\tau(T)$ if and only if $\tau(S)\subset T$. Thus $v'=\sum_S\alpha_S v_{\tau(S)}=\sum_S\alpha_{\tau(S)}v_S$. Hence $u'_i=\sum_{S\ni i}\alpha_{\tau(S)}/\#S=\sum_{S\ni i}\alpha_{\tau(S)}/\#\tau(S)=\sum_{S\ni h}\alpha_S/\#S=u_h$. Similarly, $u'_h=u_i$. The symmetry axiom is thus verified.

**18.AA.7**　[First printing errata: The difficulty level should perhaps be B.]

We shall first establish two lemmas. Denote by the set of all coalitions by $\mathcal{P}$. For each $S\in\mathcal{P}$ and $i\notin S$, define $\varphi_{S,i}: [0,1]\to\mathbb{R}^n_+$ by $\varphi_{S,i}(t)=\sum_{h\in S}\omega_h+t\omega_i$. Note that if $S\subset T$ and $i\notin T$, then $\varphi_{S,i}(t)\leq\varphi_{T,i}(t)$ for all $t$.

Lemma 1: Let $S\in\mathcal{P}$ and $i\notin S$, then

$$v(S\cup\{i\})-v(S)=\int_0^1\nabla f(\varphi_{S,i}(t))\omega_i\,dt.$$

In fact,

$$v(S\cup\{i\})-v(S)=f(\varphi(1))-f(\varphi(0))=\int_0^1\nabla f(\varphi_{S,i}(t))(d\varphi_{S,i}(t)/dt)dt$$

$$=\int_0^1\nabla f(\varphi_{S,i}(t))\omega_i\,dt.$$

Lemma 2: Let $z\in\mathbb{R}^n_+$, $z'\in\mathbb{R}^n_+$, and $z'\geq z$, then $\nabla f(z')\geq\nabla f(z)$.

In fact, define $\psi: [0,1]\to\mathbb{R}^n_+$ by $\psi(t)=z+t(z'-z)$, then

$$\nabla f(z')-\nabla f(z)=\nabla f(\psi(1))-\nabla f(\psi(0))=\int_0^1\text{D}^2f(\psi(t))(d\psi(t)/dt)dt$$

$$=\int_0^1\text{D}^2f(\varphi_{S,i}(t))(z'-z)dt\geq0,$$

where the integral is taken component-wise.

Now let $S\subset T$ and $i\notin T$, then, by Lemma 1,

$$v(S\cup\{i\})-v(S)=\int_0^1\nabla f(\varphi_{S,i}(t))\omega_i\,dt\quad\text{and}$$

$$v(T\cup\{i\})-v(T)=\int_0^1\nabla f(\varphi_{T,i}(t))\omega_i\,dt.$$

But, by Lemma 2,

$$\int_0^1\nabla f(\varphi_{S,i}(t))\omega_i\,dt\leq\int_0^1\nabla f(\varphi_{T,i}(t))\omega_i\,dt.$$

Hence

$$v(S\cup\{i\})-v(S)\leq v(T\cup\{i\})-v(T).$$

The convexity is thus proved.

**18.AA.8**　Let $n=2$ and define $f: \mathbb{R}^2_+\to\mathbb{R}_+$ by $f(z)=(z_1^2+z_2^2)^{1/2}$, then $f(\cdot)$ is convex. Let $I=2$ and $\omega_1=(1,0)$ and $\omega_2=(0,1)$. Then $v(\{1\})=v(\{2\})=1$ and $v(\{1,2\})=2^{1/2}$. Hence, by Exercise 18.AA.2, the core is empty.

**18.AA.9**　(a) It is easy to check that $v(S)=f(\sum_{i\in S}\omega_i)$, where $f(z)=\text{Min}\{z_1,z_2\}$.

(b) A utility outcome $u$ is in the core if and only if $u_i\geq0$, $\sum_i u_i=2$, $u_1+u_3\geq1$, $u_1+u_4\geq1$, $u_2+u_3\geq1$, and $u_2+u_4\geq1$. This is equivalent to saying that $u_i\geq0$, $\sum_i u_i=2$, and

$$u_1+u_3=u_1+u_4=u_2+u_3=u_2+u_4=1.$$

This is, in turn, equivalent to $u=(\alpha,\alpha,1-\alpha,1-\alpha)$ for some $\alpha\in[0,1]$.

(c) After the modification, if a utility outcome $u$ is in the core, then $u_1+u_3+u_4\geq2$. Hence $u_1+u_3+u_4=2$ and $u_2=0$. The other inequalities defining the core are now $u_1+u_3\geq1$, $u_1+u_4\geq1$, $u_3\geq1$, and $u_4\geq1$. Thus $u_1=0$ and $u_3=u_4=1$. Hence, the welfare of consumer 1 is worse off.

(d) By the symmetry axiom, $Sh_1(v)=Sh_2(v)$ and $Sh_3(v)=Sh_4(v)$. By the efficiency axiom, $Sh_1(v)+Sh_3(v)=1$. By (18.AA.3), we can obtain $Sh_1(v)=1/4$. Hence $Sh(v)=(1/4,1/4,1/4,1/4)$.

(e) Denote by $v'$ the TU-game obtained after the modification of (c). Define another TU-game $v''$ by $v(S)=1$ if $S=\{1,3,4\}$ and $v(S)=0$ otherwise. Then $v'=v+v''$. Moreover, $Sh_2(v'')=-1/4$ by (18.AA.3) and, thus, $Sh_i(v'')=1/12$ for any $i\neq2$, by the efficiency and symmetry axioms. Thus, by the linearity axiom, $Sh(v')=Sh(v)+Sh(v'')=(1/3,0,1/3,1/3)$. Hence the Shapley value for player $i$ increases by the modification, which is in the opposite direction to that of the core outcome.

**18.AA.10**　(a) Let $I=2$ and the spaces $(x_1,x_2)$ are given. Define a TU-game $(I,v_{(x_1,x_2)})$ by $v_{(x_1,x_2)}(S)=-C(\sum_{i\in S}x_i)$. The proposed cost allocation is then $(-Sh_1(I,v_{(x_1,x_2)}),-Sh_2(I,v_{(x_1,x_2)}))$. This can be explicitly calculated as:

$$((1/2)((x_1+x_2)^\gamma+x_1^\gamma-x_2^\gamma),\ (1/2)((x_1+x_2)^\gamma-x_1^\gamma+x_2^\gamma)).$$

(b) The marginal cost on division one is $(\gamma/2)((x_1+x_2)^{\gamma-1}+x_1^{\gamma-1})$. The marginal cost on division two is $(\gamma/2)((x_1+x_2)^{\gamma-1}+x_2^{\gamma-1})$.

(c) [First printing errata: In (c) and (d), we should assume that $\gamma>1$.] By re-numbering the two divisions if necessary, we can assume that $\alpha_1\geq\alpha_2$. The answer depends on the values of $\alpha_1$ and $\alpha_2$. That is, the cost allocation rule proposed in (b) leads to a profit-maximizing choice of overhead if and only if $\alpha_1\geq2\alpha_2$.

To prove this, suppose first that $\alpha_1\geq2\alpha_2$. We shall show that the allocation $(x_1,x_2)=((\alpha_1/\gamma)^{1/(\gamma-1)},0)$ is the unique profit-maximizing allocation, and led by the cost allocation rule in (b). In fact, the former follows from $\alpha_1>\alpha_2$ and and $\partial C(x_1+x_2)/\partial x_1=\gamma x_1^{\gamma-1}=\alpha_1$. The latter follows from

$$(\gamma/2)((x_1+x_2)^{\gamma-1}+x_1^{\gamma-1})=\gamma x_1^{\gamma-1}=\alpha_1,$$

$$(\gamma/2)((x_1+x_2)^{\gamma-1}+x_2^{\gamma-1})=(\gamma/2)x_1^{\gamma-1}=\alpha_1/2<\alpha_2.$$

Suppose next that $2\alpha_2>\alpha_1>\alpha_2$. Then the allocation $(x_1,x_2)=((\alpha_1/\gamma)^{1/(\gamma-1)},0)$ is the unique profit-maximizing allocation, but it cannot be led by the proposed cost allocation rule because

$$(\gamma/2)((x_1+x_2)^{\gamma-1}+x_2^{\gamma-1})=(\gamma/2)x_1^{\gamma-1}=\alpha_1/2<\alpha_2.$$

Suppose finally that $\alpha_1=\alpha_2$. Then an allocation $(x_1,x_2)$ is profit-maximizing if and only if $x_1+x_2=(\alpha_1/\gamma)^{1/(\gamma-1)}$. So assume that $(x_1,x_2)$ is as such. If $x_1\neq x_2$, then

$$(\gamma/2)((x_1+x_2)^{\gamma-1}+x_1^{\gamma-1})\neq(\gamma/2)((x_1+x_2)^{\gamma-1}+x_2^{\gamma-1})$$

and hence such an allocation cannot be attained by the proposed rule. If $x_1=x_2$, then

$$(\gamma/2)((x_1+x_2)^{\gamma-1}+x_1^{\gamma-1})<\gamma(x_1+x_2)^{\gamma-1}=\alpha_1.$$

Hence the allocation cannot be attained either.

(d) Rigorously speaking, the answer depends on how to interpret efficient decentralization choice. In fact, we shall establish the following two statements.

(i) There is no allocation rule $\psi_1(\cdot)$ and $\psi_2(\cdot)$ with the following two properties: First, $\psi_1(x_1,x_2)+\psi_2(x_1,x_2)=C(x_1+x_2)$ for all $(x_1,x_2)$; second, for every $(\alpha_1,\alpha_2)$ and for every combination $(x_1,x_2)$ that is profit-maximizing under $(\alpha_1,\alpha_2)$, the two divisions are led to choose $(x_1,x_2)$ when faced with $\psi_1(\cdot)$ and $\psi_2(\cdot)$ under $(\alpha_1,\alpha_2)$ in the sense of (c).

(ii) There exists a cost allocation rule $\psi_1(\cdot)$ and $\psi_2(\cdot)$ with the following two properties: First, $\psi_1(x_1,x_2)+\psi_2(x_1,x_2)=C(x_1+x_2)$ for all $(x_1,x_2)$; second, for every $(\alpha_1,\alpha_2)$ and for some combination $(x_1,x_2)$ that is profit-maximizing under $(\alpha_1,\alpha_2)$, the two divisions are led to choose $(x_1,x_2)$ when faced with $\psi_1(\cdot)$ and $\psi_2(\cdot)$ under $(\alpha_1,\alpha_2)$ in the sense of (c).

Thus the requirement for “efficient decentralized choice” is stronger in (i), because, for every $(\alpha_1,\alpha_2)$, (i) requires all profit-maximizing combinations $(x_1,x_2)$ under $(\alpha_1,\alpha_2)$ to be attained as a result of decentralized choice; on the other hand, (ii) requires some profit-maximizing combination $(x_1,x_2)$ to be attained. As we saw in (c), there are multiple profit-maximizing combinations $(x_1,x_2)$ if and only if $\alpha_1=\alpha_2$. The difference in the notion of decentralized choice between (i) and (ii) therefore arises only when $\alpha_1=\alpha_2$. But, when it comes to the existence of a cost allocation rule of the desired properties, this seemingly subtle difference brings about two different conclusions.

Let's prove (i) first. Suppose that an allocation rule $\psi_1(\cdot)$ and $\psi_2(\cdot)$ satisfies $\psi_1(x_1,x_2)+\psi_2(x_1,x_2)=C(x_1+x_2)$ for all $(x_1,x_2)$. We shall now show that there exists a combination $(\bar x_1,\bar x_2)$ such that either $\partial\psi_1(\bar x_1,\bar x_2)/\partial x_1\neq C'(\bar x_1+\bar x_2)$ or $\partial\psi_2(\bar x_1,\bar x_2)/\partial x_2\neq C'(\bar x_1+\bar x_2)$. In fact, suppose that $\partial\psi_1(x_1,x_2)/\partial x_1=C'(x_1+x_2)$ and $\partial\psi_2(x_1,x_2)/\partial x_2=C'(x_1+x_2)$ for every $(x_1,x_2)$. Then $\partial\psi_1(x_1,x_2)/\partial x_2=0$ and $\partial\psi_2(x_1,x_2)/\partial x_1=0$ for every $(x_1,x_2)$. We can thus write $\psi_1(x_1,x_2)=\psi_1(x_1)$ and $\psi_2(x_1,x_2)=\psi_2(x_2)$. That is, the cost on each division depends only on its own usage. Hence $\psi_1(x_1)+\psi_2(x_2)=C(x_1+x_2)$ for every $(x_1,x_2)$. Now differentiate both sides twice, first with respect to $x_1$ and then with respect to $x_2$. Then we obtain

$$0=\partial^2C(x_1+x_2)/\partial x_1\partial x_2=\gamma(\gamma-1)(x_1+x_2)^{\gamma-2}>0,$$

which is a contradiction. Hence there exists a combination $(\bar x_1,\bar x_2)$ such that either $\partial\psi_1(\bar x_1,\bar x_2)/\partial x_1\neq C'(\bar x_1+\bar x_2)$ or $\partial\psi_2(\bar x_1,\bar x_2)/\partial x_2\neq C'(\bar x_1+\bar x_2)$.

By re-numbering the two divisions if necessary, we can assume that $\partial\psi_1(\bar x_1,\bar x_2)/\partial x_1=C'(\bar x_1+\bar x_2)$. Let $\alpha_1=\alpha_2=C'(\bar x_1+\bar x_2)$, then $(\bar x_1,\bar x_2)$ is a profit-maximizing combination under $(\alpha_1,\alpha_2)$. But division one does not choose $\bar x_1$ because $\partial\psi_1(\bar x_1,\bar x_2)/\partial x_1\neq\alpha_1$. Statement (i) is thus proved.

Let's next prove (ii). Define

$$\psi_1(x_1,x_2)=\begin{cases}C(x_1)&\text{if }x_1\geq x_2,\\ C(x_1+x_2)-C(x_2)&\text{if }x_1<x_2,\end{cases}$$

$$\psi_2(x_1,x_2)=\begin{cases}C(x_1+x_2)-C(x_1)&\text{if }x_1\geq x_2,\\ C(x_2)&\text{if }x_1<x_2.\end{cases}$$

It immediately follows from this construction that $\psi_1(x_1,x_2)+\psi_2(x_1,x_2)=C(x_1+x_2)$ for all $(x_1,x_2)$. To verify efficient decentralized choice, let $\alpha_1\geq\alpha_2$. Then $(x_1,x_2)=((\alpha_1/\gamma)^{1/(\gamma-1)},0)$ is a profit-maximizing allocation (and the unique one if $\alpha_1>\alpha_2$), and

$$\partial\psi_1((\alpha_1/\gamma)^{1/(\gamma-1)},0)/\partial x_1=\alpha_1,$$

$$\partial\psi_2((\alpha_1/\gamma)^{1/(\gamma-1)},0)/\partial x_2=\alpha_1\geq\alpha_2.$$

Thus $((\alpha_1/\gamma)^{1/(\gamma-1)},0)$ is chosen by the two divisions in the sense of (c).

Likewise, we can show that if $\alpha_1<\alpha_2$, then $(x_1,x_2)=(0,(\alpha_2/\gamma)^{1/(\gamma-1)})$ is the unique profit-maximizing allocation and chosen by the two divisions.

Statement (ii) is thus proved.
