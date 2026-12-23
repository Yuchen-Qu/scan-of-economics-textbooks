---
title: "Chapter 4 Solutions: Aggregate Demand"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "95-117"
printed_pages: "4-1—4-23"
transcribed: "2026-12-01"
---

# Chapter 4　Aggregate Demand

**4.B.1**　By Roy's identity (Proposition 3.G.4) and $v_i(p,w_i) = a_i(p) + b(p)w_i$,

$$x_i(p,w_i) = -\frac{1}{\nabla_{w_i} v_i(p,w_i)}\nabla_p v_i(p,w_i) = -\frac{1}{b(p)}\nabla_p a_i(p) - \frac{w_i}{b(p)}\nabla_p b(p).$$

Thus $\nabla_{w_i} x_i(p,w_i) = -\frac{1}{b(p)}\nabla_p b(p)$ for all $i$. Since the right-hand side is identical for every $i$, the set of consumers exhibit parallel, straight expansion paths.

As for the second part, by (3.E.1),

$$e_i(p,u_i) = (u_i - a_i(p))/b(p).$$

Hence, by letting $c(p) = 1/b(p)$ and $d_i(p) = -a_i(p)/b(p)$, we obtain $e_i(p,u_i) = c(p)u_i + d_i(p)$.

**4.B.2**　(a) Let $p \in \mathbb{R}^L$ be a price vector and $w \geq 0$ be an aggregate wealth. Consider two consumers, $i$ and $j$. Consider two wealth distributions $(w_1,\ldots,w_I)$ and $(w'_1,\ldots,w'_I)$ such that $w_i = w'_j = w \geq 0$, $w_k = 0$ for any $k \neq i$, and $w'_k = 0$ for any $k \neq j$. Since the preferences are homothetic, $x(p,0,s_k) = 0$ for every $k$. Thus the aggregate demand with $(w_1,\ldots,w_I)$ is $x(p,w,s_i)$ and the aggregate demand with $(w'_1,\ldots,w'_I)$ is $x(p,w,s_j)$. Since aggregate demand depends only on prices and aggregate wealth, we have $x(p,w,s_i) = x(p,w,s_j)$. Since $p$ and $w$ were arbitrarily chosen, this means that $i$ and $j$ have the same demand function. Hence they have the same preference. Since $i$ and $j$ were arbitrarily chosen, we conclude that all consumers have the same preference.

(b) By analogy to the Gorman form, consider the following form of indirect utility functions:

$$v_i(p,w_i,s_i) = a_i(p) + b(p)w_i + c(p)s_i.$$

Note that $b(p)$ and $c(p)$ do not depend on $i$. By this and Roy's identity (Proposition 3.G.4),

$$x(p,w_i,s_i) = -\frac{1}{\nabla_{w_i} v_i(p,w_i)}\nabla_p v_i(p,w_i) = -\frac{1}{b(p)}\nabla a_i(p) - \frac{w_i}{b(p)}\nabla b(p) - \frac{s_i}{b(p)}\nabla c(p).$$

Thus

$$\sum_i x(p,w_i,s_i) = -\frac{1}{b(p)}\sum_i \nabla a_i(p) - \frac{\sum_i w_i}{b(p)}\nabla b(p) - \frac{\sum_i s_i}{b(p)}\nabla c(p).$$

Thus the aggregate demand depends only on $\sum_i w_i$ and $\sum_i s_i$ (and $p$).

**4.C.1**　By the definition of a directional partial derivative,

$$D_p x(p,w)dp = \lim_{\varepsilon \to 0}(1/\varepsilon)(x(p + \varepsilon dp, w) - x(p,w)).$$

Hence

$$dp\cdot D_p x(p,w)dp = dp\cdot(\lim_{\varepsilon \to 0}(1/\varepsilon)(x(p + \varepsilon dp, w) - x(p,w))) = \lim_{\varepsilon \to 0}(1/\varepsilon)dp\cdot(x(p + \varepsilon dp, w) - x(p,w))$$

But the ULD property implies that $dp\cdot(x(p + \varepsilon dp, w) - x(p,w)) \geq 0$ for all $\varepsilon > 0$. Hence, by taking the limit $\varepsilon \to 0$, we obtain $dp\cdot D_p x(p,w)dp \leq 0$. Thus $D_p x(p,w)$ is negative semidefinite.

We shall prove the converse by contradiction. Suppose that the Jacobian $D_p x(p,w)$ is negative definite for all $(p,w)$ and that there exist $p \in \mathbb{R}^L$, $p' \in \mathbb{R}^L$, and $w_i \in \mathbb{R}$ such that $x_i(p,w_i) \neq x_i(p',w_i)$ and

$$(p' - p)\cdot(x_i(p',w_i) - x_i(p,w_i)) \geq 0.$$

Let $\bar{\lambda} > 1$ be sufficiently close to $1$ that for every $\lambda \in [0,\bar{\lambda}]$, demand is well defined at $(1 - \lambda)p + \lambda p'$. (If demand is well defined at strictly positive price vectors, $\bar{\lambda}$ is determined so that $(1 - \lambda)p + \lambda p' \gg 0$ for every $\lambda \in [0,\bar{\lambda}]$.) Define $p(\lambda) = (1 - \lambda)p + \lambda p'$ and

$$w_i(\lambda) = (p' - p)\cdot(x_i(p(\lambda),w_i) - x_i(p,w_i)).$$

Then the function $w_i(\cdot)$ is differentiable, $w_i(0) = 0$, $w_i(1) \geq 0$, and

$$w_i'(\lambda) = (p' - p)\cdot D_p x_i(p(\lambda),w_i)(p' - p).$$

We consider two cases:

　Case 1: $w_i(\lambda) \leq 0$ for every $\lambda \in [0,\bar{\lambda}]$.

Then $w_i(1) = 0$ and it is a maximum. Thus $w_i'(1) = 0$, that is,

$$(p' - p)\cdot D_p x(p',w)(p' - p) = 0.$$

This is a contradiction to the negative definiteness.

　Case 2: $w_i(\lambda) > 0$ for some $\lambda \in [0,\bar{\lambda}]$.

Then, by the mean-value theorem, there exists $\lambda^* \in (0,\lambda)$ such that $w_i(\lambda) - w_i(0) = w_i'(\lambda^*)(\lambda - 0)$. By $w_i(0) = 0$ and $w_i(\lambda) > 0$, $w_i'(\lambda^*) > 0$. That is,

$$(p' - p)\cdot D_p x(p(\lambda^*),w)(p' - p) > 0.$$

This is a contradiction to the negative definiteness. Our proof is thus completed.

**4.C.2**　If $D_p x_i(p,\alpha_i w)$ is negative definite on the whole $\mathbb{R}^L$ for every $i$, then the sum $\sum_i D_p x_i(p,\alpha_i w)$ is negative definite on the whole $\mathbb{R}^L$. Since $D_p x(p,w) = \sum_i D_p x_i(p,\alpha_i w)$, $D_p x(p,w)$ is negative definite on the whole $\mathbb{R}^L$, implying that $x(p,w)$ satisfies the ULD property. To establish the WA, one way is simply to notice that the ULD property implies the WA, as the latter considers only compensated price changes.

Another way is to prove the given differential sufficient condition.

Let's assume that $w > 0$. Define $H = \{v \in \mathbb{R}^L: v\cdot x(p,w) = 0\}$, that is, $H$ is the hyperplane with normal $x(p,w)$ that goes through the origin. Then $p \notin H$ because $p\cdot x(p,w) = w > 0$. Thus, if $v \in \mathbb{R}^L$ and $v$ is not proportional to $p$, then there exist $v_1 \in \mathbb{R}^L$ and $v_2 \in \mathbb{R}^L$ such that $v_1 \in H$, $v_1 \neq 0$, $v_2$ is proportional to $p$, and $v = v_1 + v_2$. Since $S(p,w)v_2 = 0$ and $v_2\cdot S(p,w) = 0$ by Proposition 2.F.3, we have

$$v\cdot S(p,w)v = (v_1 + v_2)\cdot S(p,w)(v_1 + v_2) = v_1\cdot S(p,w)v_1 + v_1\cdot S(p,w)v_2 + v_2\cdot S(p,w)v_1 + v_2\cdot S(p,w)v_2 = v_1\cdot S(p,w)v_1.$$

But here, by $v_1 \in H$,

$$S(p,w)v_1 = (D_p x(p,w) + D_w x(p,w)x(p,w)^T)v_1 = D_p x(p,w)v_1.$$

Hence $v_1\cdot S(p,w)v_1 = v_1\cdot D_p x(p,w)v_1 < 0$ because $v_1 \neq 0$ and $D_p x(p,w)$ is negative definite. Thus the WA holds.

**4.C.3**　A Giffen good will be a most familiar example. In the figure below, good 1 is a Giffen good.

![Figure 4.C.3](../images/chapter4/fig4C3-giffen-good.png)

*Figure 4.C.3*

This example shows that the ULD property is actually not derived from the utility maximization. It is a restriction on preferences.

**4.C.4**　The L-shaped indifference curves imply that for every strictly positive price vector, the consumer's demand is always be at the corner of a upper contour set. Hence no compensated price change will change the demand. Thus $S_i(p,w_i) = 0$ for every $(p,w_i)$ and $D_p x_i(p,w_i) = D_{w_i} x_i(p,w_i)x_i(p,w_i)^T$. Suppose that there exists $(p,w_i)$ such that $D_{w_i} x_i(p,w_i) \neq (1/w_i)x_i(p,w_i)$. Since $p\cdot D_{w_i} x_i(p,w_i) = p\cdot(1/w_i)x(p,w_i) = 1$, this implies that $D_{w_i} x_i(p,w_i)$ and $x_i(p,w_i)$ are not proportional. Hence there exists a $v \in \mathbb{R}^2$ such that $v\cdot D_{w_i} x_i(p,w_i) < 0$ and $v\cdot x_i(p,w_i) > 0$, as illustrated in the figure below:

![Figure 4.C.4](../images/chapter4/fig4C4-wealth-expansion-path.png)

*Figure 4.C.4*

Thus

$$v\cdot D_p x_i(p,w_i)v = -v\cdot D_{w_i} x_i(p,w_i)x_i(p,w_i)^T v = -(v\cdot D_{w_i} x_i(p,w_i))(v\cdot x_i(p,w_i)) > 0.$$

which implies that the ULD property is not satisfied. Thus, if it is in fact satisfied, then we must have $D_{w_i} x_i(p,w_i) = (1/w_i)x_i(p,w_i)$ for every $(p,w_i)$.

Thus the unique wealth expansion path, which is the set of the corners of the upper contour sets, is a ray going through the origin. Hence the preference is homothetic.

**4.C.5**　Following the hint, we fix $w = 1$ and write $x_i(p) = x_i(p,1)$. Consider the indirect demand function $g_i(x) = \frac{1}{x\cdot \nabla u_i(x)}\nabla u_i(x)$. Since $x_i(p) = x$ if and only if $g_i(x) = p$, the ULD property of $x_i(p)$ is equivalent to the following property: if $x \neq y$, then $(g_i(x) - g_i(y))\cdot(x - y) < 0$. For this latter property, it is sufficient to show that $D^2 g_i(x)$ is negative definite. We shall now establish this.

By the chain rule (Appendix M.A),

$$Dg_i(x) = (x\cdot \nabla u_i(x))^{-2}((x\cdot \nabla u_i(x))D^2 u_i(x) - \nabla u_i(x)\nabla u_i(x)^T - \nabla u_i(x)x^T D^2 u_i(x)).$$

Let $q = \nabla u_i(x)$ and $C = D^2 u_i(x)$, then this can be rewritten as

$$Dg_i(x) = (x\cdot q)^{-2}((x\cdot q)C - qq^T - qx^T C).$$

We need to show that $v\cdot Dg_i(x)v < 0$ for every $v \neq 0$. If $v\cdot q = 0$, then

$$v\cdot Dg_i(x)v = (x\cdot q)^{-1}v\cdot Cv < 0.$$

(This property is equivalent to the negative definiteness of the bordered Hessian of $u_i(\cdot)$ and used to guarantee the differentiability of the demand function, as explained in the Appendix to Chapter 3). So suppose that $v\cdot q \neq 0$. By multiplying a scalar to $v$ if necessary, we can assume that $v\cdot q = x\cdot q$. Then

$$v\cdot Dg_i(x)v = (x\cdot q)^{-1}(v\cdot Cv - v\cdot q - x\cdot Cv).$$

By $x\cdot q > 0$, we need to show that $v\cdot Cv - v\cdot q - x\cdot Cv < 0$. Since $C$ is symmetric,

$$v\cdot Cv - x\cdot Cv = (v - (1/2)x)\cdot C(v - (1/2)x) - (1/4)x\cdot Cx.$$

Since $u_i(\cdot)$ is concave, $C$ is negative semidefinite and the first term in the above expression is non-positive. Thus,

$$v\cdot Cv - x\cdot Cv \leq -(1/4)x\cdot Cx.$$

Hence

$$v\cdot Cv - v\cdot q - x\cdot Cv \leq -(1/4)x\cdot Cx - q\cdot x.$$

Since $-\frac{x\cdot Cx}{q\cdot x} < 4$, the right-hand side is negative. Hence so is the left-hand side.

**4.C.6**　By differentiating both sides of $u(\lambda x) = \lambda u(x)$ with respect to $\lambda$ and taking $\lambda = 1$, we obtain $\nabla u(x)\cdot x = u(x)$. Then by differentiating both sides of this equality with respect to $x$, we obtain $D^2 u(x)x + \nabla u(x) = \nabla u(x)$. Thus $D^2 u(x)x = 0$ and hence $\sigma(x) = 0$.

**4.C.7**　Suppose that the distribution of wealth has a differentiable, nonincreasing density function $f(\cdot)$ over the interval $[0,\bar w]$. Let $v \in \mathbb{R}^L$ and $v \neq 0$, then, just as in the proof of Proposition 4.C.4, we have

$$v\cdot Dx(p)v = \int_0^{\bar w}(v\cdot S(p,w)v)f(w)dw - \int_0^{\bar w}(v\cdot D_w\tilde x(p,w))(v\cdot \tilde x(p,w))f(w)dw.$$

Here, the first term is negative, unless $v$ is proportional to $p$. (This property is equivalent to the negative definiteness of the bordered Hessian of $u_i(\cdot)$ and used to guarantee the differentiability of the demand function, as explained in the Appendix to Chapter 3). As for the second term, just as in the proof of Proposition 4.C.4,

$$\int_0^{\bar w}(v\cdot D_w\tilde x(p,w))(v\cdot \tilde x(p,w))f(w)dw = (1/2)\int_0^{\bar w}\frac{d(v\cdot \tilde x(p,w))^2}{dw}f(w)dw.$$

By integration by parts and $\tilde x(p,0) = 0$, this is equal to

$$(1/2)(v\cdot \tilde x(p,\bar w))^2 f(\bar w) - (1/2)\int_0^{\bar w}(v\cdot \tilde x(p,w))^2 f'(w)dw.$$

The first part of this is always nonnegative, and it is positive when $v$ is proportional to $p$. The integral of the second part is nonpositive because $f'(w) \leq 0$. Thus $(1/2)\int_0^{\bar w}\frac{d(v\cdot \tilde x(p,w))^2}{dw}f(w)dw \geq 0$. Hence $v\cdot Dx(p)v < 0$.

To see that there are unimodal density functions for which the conclusions of this proposition do not hold, recall that

$$v\cdot Dx(p)v = \int_0^{\bar w}(v\cdot S(p,w)v)f(w)dw - \int_0^{\bar w}(v\cdot D_w\tilde x(p,w))(v\cdot \tilde x(p,w))f(w)dw.$$

To be specific, let $v = (1,0,\ldots,0) \in \mathbb{R}^L$, then

$$D_1 x_1(p) = \int_0^{\bar w}s_{11}(p,w)f(w)dw - \int_0^{\bar w}D_w\tilde x_1(p,w)\tilde x_1(p,w)f(w)dw.$$

Suppose also that the graph of the function $w \to \tilde x_1(p,w)$ is as shown below.

![Figure 4.C.7](../images/chapter4/fig4C7-unimodal-expansion.png)

*Figure 4.C.7*

Then $D_w\tilde x_1(p,w) \geq 0$ for every $w \in [0,w^*]$ and $D_w\tilde x_1(p,w) \leq 0$ for every $w \in [w^*,\bar w]$. Thus $\int_0^{w^*}D_w\tilde x_1(p,w)\tilde x_1(p,w)f(w)dw \geq 0$ and $\int_{w^*}^{\bar w}D_w\tilde x_1(p,w)\tilde x_1(p,w)f(w)dw$.

If the density function $f(\cdot)$ is nonincreasing, the weight placed on the interval $[0,w^*]$ is sufficient to dominate the negative effect of the interval $[w^*,\bar w]$, implying that $\int_0^{\bar w}D_w\tilde x_1(p,w)\tilde x_1(p,w)f(w)dw \geq 0$. If the distribution function is not nonincreasing, then the weight on the interval $[w^*,\bar w]$ may dominate that on the interval $[0,w^*]$, so that $\int_0^{\bar w}D_w\tilde x_1(p,w)\tilde x_1(p,w)f(w)dw < 0$.

It could even dominate the substitution effect, in which case we have

$$v\cdot Dx(p)v = \int_0^{\bar w}(v\cdot S(p,w)v)f(w)dw - \int_0^{\bar w}(v\cdot D_w\tilde x(p,w))(v\cdot \tilde x(p,w))f(w)dw > 0.$$

**4.C.8**　By substituting (4.C.6) into (4.C.5), we obtain

$$S(p,w) = \sum_i S_i(p,\alpha_i w) - \sum_i D_{w_i}x_i(p,\alpha_i w)x_i(p,\alpha_i w) + (\sum_i\alpha_i D_{w_i}x_i(p,\alpha_i w))x(p,w)^T.$$

On the other hand, the right-hand side of (4.C.7) equals to

$$\sum_i S_i(p,\alpha_i w) - \sum_i D_{w_i}x_i(p,\alpha_i w)x_i(p,\alpha_i w) + (\sum_i\alpha_i D_{w_i}x_i(p,\alpha_i w))x(p,w)^T$$

$$+ D_w x(p,w)(\sum_i x_i(p,\alpha_i w))^T - (\sum_i\alpha_i)D_w x(p,w))x(p,w)^T$$

$$= \sum_i S_i(p,\alpha_i w) - \sum_i D_{w_i}x_i(p,\alpha_i w)x_i(p,\alpha_i w) + (\sum_i\alpha_i D_{w_i}x_i(p,\alpha_i w))x(p,w)^T.$$

We have thus proved (4.C.8).

**4.C.9**　The homotheticity implies that $D_{w_i}x_i(p,\alpha_i w) = (1/\alpha_i w)x_i(p,\alpha_i w)$ and hence $D_w x(p,w) = \sum_i\alpha_i D_{w_i}x_i(p,\alpha_i w) = (1/w)x(p,w)$. Thus

$$C(p,w) = \sum_i\alpha_i((1/\alpha_i w)x_i(p,\alpha_i w) - (1/w)x(p,w))((1/\alpha_i)x_i(p,\alpha_i w) - x(p,w))^T$$

$$= \sum_i(\alpha_i/w)((1/\alpha_i)x_i(p,\alpha_i w) - x(p,w))((1/\alpha_i)x_i(p,\alpha_i w) - x(p,w))^T.$$

Thus, for every $v \in \mathbb{R}^L$,

$$v\cdot C(p,w)v = \sum_i(\alpha_i/w)(((1/\alpha_i)x_i(p,\alpha_i w) - x(p,w))\cdot v)^2 \geq 0.$$

Therefore, $C(p,w)$ is positive semidefinite.

**4.C.10**　Let's start by formulating our continuum-of-consumers situation. We take the interval $[0,2]$ as the set of (the names of) the consumers. The population density is equal to $1/2$ uniformly on $[0,2]$. We assume that the proportion of each consumer's wealth to the average wealth (which is, in this situation, a counterpart of the aggregate wealth) is constant, regardless of the amount of the aggregate wealth. We further assume that when the "average" wealth is equal to $\bar w > 0$, the wealth of consumer $\eta \in [0,2]$ is equal to $\eta\bar w$.

Since $\int_0^2 \eta\bar w(1/2)d\eta = \bar w$, the term "average" is justified.

The average demand is then defined by $x(p,\bar w) = \int_0^2 x(p,\eta\bar w)(1/2)d\eta$ and the Slutsky matrix $S(p,\bar w)$ is defined as in (4.C.4). The Slutsky matrix of consumer $\eta$ is denoted by $\tilde S(p,\eta\bar w)$. We then define $C(p,\bar w)$ by

$$C(p,\bar w) = \int_0^2 \tilde S(p,\eta\bar w)(1/2)d\eta - S(p,\bar w).$$

Just as in the small-type discussion following the proof of Proposition 4.C.4, we have

$$C(p,\bar w) = \int_0^2(\eta/2)(D_w\tilde x(p,\eta\bar w) - D_w x(p,\bar w))((1/\eta)\tilde x(p,\eta\bar w) - x(p,\bar w))^T d\eta$$

$$= \int_0^2(1/2)D_w\tilde x(p,\eta\bar w)\tilde x(p,\eta\bar w)d\eta - D_w x(p,\bar w)x(p,\bar w)^T$$

$$= \int_0^2(1/2)D_w\tilde x(p,\eta\bar w)\tilde x(p,\eta\bar w)d\eta - (\int_0^2(\eta/2)D_w\tilde x(p,\eta\bar w)d\eta)x(p,\bar w)^T.$$

Thus, for each $v \in \mathbb{R}^L$,

$$v\cdot C(p,\bar w)v$$

$$= \int_0^2(1/2)(v\cdot D_w\tilde x(p,\eta\bar w))(v\cdot \tilde x(p,\eta\bar w))d\eta - (\int_0^2(\eta/2)v\cdot D_w\tilde x(p,\eta\bar w)d\eta)(v\cdot x(p,\bar w)).$$

For the first term, we know that

$$\int_0^2(1/2)(v\cdot D_w\tilde x(p,\eta\bar w))(v\cdot \tilde x(p,\eta\bar w))d\eta = (1/4\bar w)(v\cdot \tilde x(p,2\bar w))^2.$$

As for the second term, by integration by parts,

$$\int_0^2(\eta/2)v\cdot D_w\tilde x(p,\eta\bar w)d\eta$$

$$= [(\eta/2)(v\cdot \tilde x(p,\eta\bar w))(1/\bar w)]_{\eta=0}^{\eta=2} - \int_0^2(1/2)(v\cdot \tilde x(p,\eta\bar w))(1/\bar w)d\eta$$

$$= (1/\bar w)(v\cdot \tilde x(p,2\bar w)) - (1/\bar w)(v\cdot x(p,\bar w)).$$

Hence

$$v\cdot C(p,\bar w)v = (1/\bar w)((1/4)(v\cdot \tilde x(p,2\bar w))^2 - (v\cdot \tilde x(p,2\bar w))(v\cdot x(p,\bar w)) + (v\cdot x(p,\bar w))^2)$$

$$= (1/\bar w)((1/2)(v\cdot \tilde x(p,2\bar w)) - v\cdot x(p,\bar w))^2 \geq 0.$$

Thus $C(p,\bar w)$ is positive semidefinite.

**4.C.11**　(a) When deriving individual demands from the first-order conditions of utility maximization, we will neglect the nonnegativity constraints (which is investigated in Exercise 3.D.4(c)). In fact, we will later see that, for prices and wealths under consideration, the demands are always in the interior of the nonnegative orthant.

It follows directly from the first-order conditions that

$$x_1(p,w/2) = (x_{11}(p,w/2),x_{21}(p,w/2)) = (w/2p_1 - 4p_1/p_2,\ 4p_1^2/p_2^2),$$

$$x_2(p,w/2) = (x_{12}(p,w/2),x_{22}(p,w/2)) = (4p_2^2/p_1^2,\ w/2p_2 - 4p_2/p_1),$$

Hence

$$x(p,w) = x_1(p,w/2) + x_2(p,w/2)$$

$$= (w/2p_1 - 4p_1/p_2 + 4p_2^2/p_1^2,\ w/2p_2 - 4p_2/p_1 + 4p_1^2/p_2^2).$$

(b) Denote the $(\ell,k)$ entry of the Slutsky matrix $S_i(p,w)$ of consumer $i$ by $s_{\ell ki}(p,w)$. Since $\partial x_{21}(p,w/2)/\partial w_1 = 0$, $s_{221}(p,w/2) = \partial x_{21}(p,w/2)/\partial p_2 = -8p_1^2/p_2^3$. Hence by Proposition 2.F.3, $s_{211}(p,w/2) = s_{121}(p,w/2) = 8p_1/p_2^2$, and hence $s_{111}(p,w/2) = -8/p_2$. Thus

$$S_1(p,w/2) = \begin{bmatrix} -8/p_2 & 8p_1/p_2^2 \\ 8p_1/p_2^2 & -8p_1^2/p_2^3 \end{bmatrix}.$$

Similarly, we can show that

$$S_2(p,w/2) = \begin{bmatrix} -8p_1^2/p_2^3 & 8p_2/p_1^2 \\ 8p_2/p_1^2 & -8/p_1 \end{bmatrix}.$$

We can also apply Proposition 2.F.3 to derive the Slutsky matrix $S(p,w)$ of the aggregate demand function:

$$S(p,w) = \begin{bmatrix} -w/4p_1^2 - 6/p_2 - 6p_2^2/p_1^3 & w/4p_1p_2 + 6p_1/p_2^2 + 6p_2/p_1^2 \\ w/4p_1p_2 + 6p_1/p_2^2 + 6p_2/p_1^2 & -w/4p_2^2 - 6/p_1 - 6p_1^2/p_2^3 \end{bmatrix}.$$

By Exercise 2.F.9(b) (and $S(p,w)p = 0$), if $dp \in \mathbb{R}^2$, $dp \neq 0$, and $dp$ is not proportional to $p$, then $dp\cdot S(P,w)dp < 0$. Thus, according to the small-type discussion after Proposition 2.F.3, the aggregate demand function $x(p,w)$ satisfies the WA.

(c) By substituting $p = (1,1)$, we obtain

$$C(p,w) = \sum_i S_i(p,w/2) - S(p,w) = \begin{bmatrix} w/4 - 4 & 4 - w/4 \\ 4 - w/4 & w/4 - 4 \end{bmatrix}.$$

Thus, if $w > 16$, then it is positive semidefinite, and if $8 < w < 16$, then it is negative semidefinite. (This can be shown by applying Theorem M.D.2(ii), or by noticing that $C(p,w)p = 0$ and $p\cdot C(p,w) = 0$ and then applying the argument in the proof of Exercise 2.F.9(b).) For example, if $w = 12$ and $v = (1,0)$, then $v\cdot C(p,w)v = -1$. Thus $C(p,w)$ is not positive semidefinite. We saw in (b) that the aggregate demand function satisfies the WA. We can thus conclude that in order for an aggregate demand function to satisfy the WA, it is not necessary that the matrix $C(p,w)$ is positive semidefinite.

(d) Here is a figure depicting the wealth expansions paths of the two consumers for $p = (1,1)$. They intersect each other at $(4,4)$ because $x_1(1,1,8) = x_2(1,1,8) = (4,4)$. Note that if $8 < w < 16$, the Engel curves resemble those of figure 4.C.2(b); if $w > 16$, the Engel curves resemble those of figure 4.C.2(a).

![Figure 4.C.11(d)](../images/chapter4/fig4C11d-wealth-expansion.png)

*Figure 4.C.11(d)*

**4.C.12**　As suggested in the hint, our example is a two-commodity, two-consumer economy in which the two consumers have the same preference and the wealth distribution rule is such that when the aggregate wealth is equal to 4, the wealth of consumer 1 is equal to 1 and the wealth of consumer 2 is equal to 3. The example here is essentially the same as Example 4.C.1 (which is illustrated in Figure 4.C.1). Example 4.C.1 is not directly applicable to the present context, because the two consumers have the same wealth but the different demands. However, if wealth levels are different between the two consumers, then it is possible that they have the same preference and yet demands similar to those in Figure 4.C.1, yielding a violation of the WA in the aggregate. This is illustrated in the figure below:

![Figure 4.C.12](../images/chapter4/fig4C12-wa-violation.png)

*Figure 4.C.12*

**4.C.13**　We consider a two-commodity, two-consumer economy with the given wealth distribution rule $w_1(p,w) = wp_1/(p_1+p_2)$ and $w_2(p,w) = wp_2/(p_1+p_2)$. The preferences of the consumers are represented by the following utility functions:

$$u_1(x_1) = \min\{x_{11}, 2x_{21}\},$$

$$u_2(x_2) = \min\{2x_{12}, x_{22}\}.$$

So the preferences are homothetic and have L-shaped indifference curves. The unique wealth expansion paths are depicted in the figure below:

![Figure 4.C.13](../images/chapter4/fig4C13-expansion-paths.png)

*Figure 4.C.13*

Just as we saw in the answer to Exercise 3.D.5(c), the individual demand functions are

$$x_1(p,w_1) = (2w_1/(2p_1+p_2),\ w_1/(2p_1+p_2)),$$

$$x_2(p,w_2) = (w_2/(p_1+2p_2),\ 2w_2/(p_1+2p_2)).$$

The aggregate demand function is given by

$$x(p,w) = x_1(p,w_1(p,w)) + x_2(p,w_2(p,w)).$$

We claim that the aggregate demand function does not satisfy the WA. To see this, define $\Delta = \{p \in \mathbb{R}_{++}^2: p_1+p_2 = 1\}$ and our restrict attention to $p \in \Delta$ and $w = 1$. Then $w_i(p,w) = p_i$ for both $i$ and hence

$$\lim_{p\to(1,0)} x(p,1) = \lim_{p\to(1,0)} x_1(p,w_1(p,1)) = (1,1/2),$$

$$\lim_{p\to(0,1)} x(p,1) = \lim_{p\to(0,1)} x_2(p,w_2(p,1)) = (1/2,1).$$

Thus, if $p \in \Delta$, $q \in \Delta$, and $p_2$ and $q_1$ are sufficiently small, then $q\cdot x(p,1) < 1$ and $p\cdot x(q,1) < 1$. Hence the aggregate demand function does not satisfy the WA.

Proposition 4.C.1 does not apply to this example because the wealth distribution rule of this example depends on prices, while the proposition does not allow this.

**4.D.1**　It is easy to check from the budget constraints that the distribution $(x_1(p,w_1(p,w)),\ldots,x_I(p,w_I(p,w)))$ of commodity bundles satisfies the constraints of the maximization problem in this exercise, and, from the definition of the indirect utility functions, that it attains the value $v(p,w)$. It thus remains to show that if $(x_1,\ldots,x_I)$ satisfies the constraints of the maximization problem in this exercise, then $W(u_1(x_1),\ldots,u_I(x_I)) \leq v(p,w)$. For each $i$, define $w_i = p\cdot x_i$, then $\sum_i w_i = \sum_i p\cdot x_i = p\cdot(\sum_i x_i) \leq w$, that is, $(w_1,\ldots,w_I)$ satisfies the constraint of the maximization problem of (4.D.1). Hence, by the definition of $v(p,w)$,

$$W(v_1(p,w_1),\ldots,v_I(p,w_I)) \leq v(p,w).$$

On the other hand, by the definition of the indirect utility functions, $u_i(x_i) \leq v_i(p,w_i)$ for every $i$. This and the increasingness of $W(\cdot)$ imply that

$$W(u_1(x_1),\ldots,u_I(x_I)) \leq W(v_1(p,w_1),\ldots,v_I(p,w_I)).$$

Hence $W(u_1(x_1),\ldots,u_I(x_I)) \leq v(p,w)$. This completes our proof.

**4.D.2**　To check that $v(p,w)$ is increasing in $w$, let $p$ be a price vector, $w$ and $w'$ be two aggregate wealth levels with $w \leq w'$, and $(w_1,\ldots,w_I)$ be a solution to the social welfare maximization problem of $(p,w)$. Then

$$v(p,w) = W(v_1(p,w_1),\ldots,v_I(w_I)).$$

Also, $\sum_i w_i \leq w$ and hence $\sum_i w_i \leq w'$. Thus, by the definition of $v(p,w')$,

$$W(v_1(p,w_1),\ldots,v_I(p,w_I)) \leq v(p,w').$$

Hence $v(p,w) \leq v(p,w')$.

To check that $v(p,w)$ is nonincreasing in $p$, let $w$ be an aggregate wealth level, $p$ and $p'$ be two price vectors with and $p' \geq p$, and let $(w_1,\ldots,w_I)$ be a solution to the social welfare maximization problem of $(p',w)$. Then

$$v(p',w) = W(v_1(p',w_1),\ldots,v_I(p',w_I)).$$

Also, $v_i(p',w_i) \leq v_i(p,w_i)$ for every $i$ because $p' \geq p$. Since $W(\cdot)$ is increasing, this implies that

$$W(v_1(p',w_1),\ldots,v_I(p',w_I)) \leq W(v_1(p,w_1),\ldots,v_I(p,w_I)).$$

By the definition of $v(p,w)$,

$$W(v_1(p,w_1),\ldots,v_I(p,w_I)) \leq v(p,w).$$

Hence $v(p',w) \leq v(p,w)$.

To verify the homogeneity of degree zero and the quasiconvexity, we apply the equivalence of the two maximization problems established in Exercise 4.D.1. For any $(p,w)$ and $\lambda > 0$, the two price-wealth pairs $(p,w)$ and $(\lambda p,\lambda w)$ give the same constraints to the maximization problem of Exercise 4.D.1. Hence $v(p,w) = v(\lambda p,\lambda w)$, implying the homogeneity. As for the quasiconvexity, let $v \in \mathbb{R}$. Let $(p,w)$ and $(p',w')$ be two price-wealth pairs such that $v(p,w) \leq v$ and $v(p',w') \leq v$. Let $\lambda \in [0,1]$ and define $p'' = \lambda p + (1-\lambda)p'$ and $w'' = \lambda w + (1-\lambda)w'$. Let $(x_1,\ldots,x_I)$ be a solution for $(p'',w'')$. Then $p''\cdot(\sum_i x_i) \leq w''$ and hence

$$\lambda p\cdot(\sum_i x_i) + (1-\lambda)p'\cdot(\sum_i x_i) \leq \alpha w + (1-\alpha)w'.$$

We must thus have either $w \geq p\cdot(\sum_i x_i)$ or $w' \geq p'\cdot(\sum_i x_i)$. Hence we must have either $W(u_1(x_1),\ldots,u_I(x_I)) \leq v(p,w)$ or $W(u_I(x_1),\ldots,u_I(x_I)) \leq v(p',w')$. In either case, we have $W(u_1(x_1),\ldots,u_I(x_I)) \leq v$. Hence $v(p,w)$ is quasiconvex.

**4.D.3**　The welfare maximization problem is now rewritten with nonnegativity constraints:

$$\max_{(w_1,\ldots,w_I)} W(v_1(p,w_1),\ldots,v_I(p,w_I))$$

$$\text{s.t.}\quad \sum_i w_i \leq w,$$

$$w_i \geq 0\ \text{for all } i.$$

We assume that $x_i(p,0) = 0$ for every $i$ and every $p \gg 0$. This assumption is satisfied [模糊]ple, the consumption sets are all $\mathbb{R}_+^L$. Then $\nabla_p v_i(p,0) = 0$ for every $p \gg 0$. The Kuhn-Tucker conditions for the social welfare maximization (Theorem M.K.2) are that there exist $\lambda > 0$ and $\mu_i \geq 0$ such that

$$(\partial W/\partial u_i)(\partial v_i/\partial w_i) - \lambda + \mu_i = 0\ \text{for every } i = 1,\ldots,I,$$

$$\mu_i w_i = 0\ \text{for every } i = 1,\ldots,I,$$

where all [模糊] are evaluated at the solution

$$(w_1,\ldots,w_I) = (w_1(p,w),\ldots,w_I(p,w)).$$

The Envelope Theorem (Theorem M.L.1) implies that

$$\partial v/\partial p_\ell = \sum_i (\partial W/\partial u_i)(\partial v_i/\partial p_\ell).$$

Now define $J = \{i: v_i(p,w) > 0\}$. Since $\mu_i = 0$ for every $i \in J$, $\partial v/\partial w = (\partial W/\partial u_i)(\partial v_i/\partial w_i)$ for every $i \in J$. Since $\partial v_i/\partial p_\ell = 0$ for any $i \notin J$, $\partial v/\partial p_\ell =$

$$-\frac{\partial v/\partial p_\ell}{\partial v/\partial w} = \sum_{i\in J}\frac{(\partial W/\partial u_i)(\partial v_i/\partial p_\ell)}{\partial v/\partial w} = -\sum_{i\in J}\frac{(\partial W/\partial u_i)(\partial v_i/\partial p_\ell)}{(\partial W/\partial u_i)(\partial v_i/\partial w_i)}.$$

$$\sum_{i\in J}\frac{\partial v_i/\partial p_\ell}{\partial v_i/\partial w_i} = \sum_{i\in J}x_i(p,w_i(p,w)) = \sum_i x_i(p,w_i(p,w)).$$

Hence the [模糊]emand function derived from $v(p,w)$ equals $\sum_i x_i(p,w_i(p,w))$ and the [模糊]jected.

**4.D.4**　(a) If the $u_i(\cdot)$ and $W(\cdot)$ are monotone, then so is $u(\cdot)$.

If the $u_i(\cdot)$ are continuous, then the composite map $(x_1,\ldots,x_I) \to W(u_1(x_1),\ldots)$ [模糊] also continuous. Thus, by the Theorem of the Maximum (Theorem [模糊]6), $u(\cdot)$ is also continuous.

If the $u_i(\cdot)$ are concave and $W(\cdot)$ are monotone and concave, then $u(\cdot)$ is concave. This can be proved as follows. Let $x \in \mathbb{R}^L$, $x' \in \mathbb{R}^L$, and $\lambda \in [0,1]$. Define $x'' = \lambda x + (1-\lambda)x' \in \mathbb{R}^L$. Let $(x_1,\ldots,x_I) \in \mathbb{R}^{LI}$, $(x'_1,\ldots,x'_I) \in \mathbb{R}^{LI}$, $\sum_i x_i = x$, $\sum_i x'_i = x'$, $u(x) = W(u_1(x_1),\ldots,u_I(x_I))$, and $u(x') = W(u_1(x'_1),\ldots,u_I(x'_I))$. Define $(x''_1,\ldots,x''_I) \in \mathbb{R}^{LI}$ by $x''_i = \lambda x_i + (1-\lambda)x'_i$ for each $i$. Then $\sum_i x''_i \leq \lambda x + (1-\lambda)x'$ and hence

$$u(\lambda x + (1-\lambda)x') \geq W(u_1(x''_1),\ldots,u_I(x''_I)).$$

By the concavity of the $u_i(\cdot)$ and the monotonicity of $W(\cdot)$,

$$W(u_1(x''_1),\ldots,u_I(x''_I))$$

$$\geq W(\lambda u_1(x_1) + (1-\lambda)u_1(x'_1),\ldots,\lambda u_I(x_I) + (1-\lambda)u_I(x'_I)).$$

By the concavity of $W(\cdot)$,

$$W(\lambda u_1(x_1) + (1-\lambda)u_1(x'_1),\ldots,\lambda u_I(x_I) + (1-\lambda)u_I(x'_I))$$

$$\geq \lambda u(x) + (1-\lambda)u(x').$$

Hence $u(\lambda x + (1-\lambda)x') \geq \lambda u(x) + (1-\lambda)u(x')$. Hence $u(\cdot)$ is concave.

It is worthwhile to point out that the quasiconcavity of $W(\cdot)$ and the $u_i(\cdot)$ does not imply that of $u(\cdot)$. As an example, let $L = 2$, $I = 2$, $u_1(x_1) = x_{11}^2$, $u_2(x_2) = x_{22}^2$, and $W(u_1,u_2) = u_1 + u_2$. Then

$$W(2,0) = W(u_1(2,0),u_2(0,0)) = W(4,0) = 4,$$

$$W(0,2) = W(u_1(0,0),u_2(0,2)) = W(0,4) = 4,$$

$$W(1,1) = W(u_1(1,0),u_2(0,1)) = W(1,1) = 2.$$

(b) We will first prove that, for every $x \in \mathbb{R}^L$, if there exists $(x_1,\ldots,x_I) \in \mathbb{R}^{LI}$ that satisfies $\sum_i x_i \leq x$ and is a solution to the maximization problem of Exercise 4.D.1, then $x$ is a solution to the maximization problem of this part.

In fact, suppose that $(x_1,\ldots,x_I) \in \mathbb{R}^{LI}$, $\sum_i x_i \leq x$, and $(x_1,\ldots,x_I)$ is a solution to the maximization problem of Exercise 4.D.1. Let $x' \in \mathbb{R}^L$ and $p\cdot x' \leq w$. Let $(x'_1,\ldots,x'_I) \in \mathbb{R}^{LI}$, $\sum_i x'_i \leq x'$, and $u(x') = W(u_1(x'_1),\ldots,u_I(x'_I))$.

Then $p\cdot(\sum_i x'_i) \leq w$. Hence $W(u_1(x'_1),\ldots,u_I(x'_I)) \leq W(u_1(x_1),\ldots,u_I(x_I))$. Since $\sum_i x_i \leq x$, $W(u_1(x_1),\ldots,u_I(x_I)) \leq u(x)$. Thus $u(x') \leq u(x)$. Hence $x$ is a solution to the maximization problem of this part.

By Exercise 4.D.1, $(x_1(p,w_1(p,w)),\ldots,x_I(p,w_I(p,w)))$ is a solution to its maximization problem. Thus, by the above result, $\sum_i x_i(p,w_i(p,w))$ is a solution to the maximization problem of this part. Hence the Walrasian demand function generated from it is equal to the aggregate demand function.

**4.D.5**　There is no positive representative consumer if the WA is violated. Example 4.C.1 thus serves as an example for this exercise.

**4.D.6**　The social welfare maximization problem is now written as

$$\max_{(w_1,\ldots,w_I)} \sum_i \alpha_i \ln v_i(p,w_i)$$

$$\text{s.t.}\quad \sum_i w_i \leq w.$$

The first-order conditions are that there exists $\lambda > 0$ such that

$$(\partial W/\partial u_i)(\partial v_i/\partial w_i) = \lambda\ \text{for every } i,$$

where all derivatives are evaluated at a solution $(w_1,\ldots,w_I)$. By the definition of $W(\cdot)$, $\partial W/\partial u_i = \alpha_i/v_i(p,w_i)$. By Exercise [模糊]3(b), $v_i(p,w_i)$ is homogeneous of degree one in $w_i$ and hence

$$\partial v_i(p,w_i)/\partial w_i = v_i(p,w_i)/w_i.$$

Hence the left-hand sides of the above first-order conditions equal

$$(\alpha_i/v_i(p,w_i))(v_i(p,w_i)/w_i) = \alpha_i/w_i\ \text{for every } i.$$

Thus $\alpha_i/w_i = \lambda$. Since $\sum_i \alpha_i = 1$ and $\sum_i w_i = w$, $w = 1/\lambda$. Hence $w_i = \alpha_i w$. Thus $w_i(p,w) = \alpha_i w$.

**4.D.7**　The social welfare maximization problem is now written as

$$\max_{(w_1,\ldots,w_I)} \sum_i a_i(p) + b(p)(\sum_i w_i)$$

$$\text{s.t.}\quad \sum_i w_i \leq w.$$

Thus $(w_1,\ldots,w_I)$ with $\sum_i w_i = w$ is a solution to this problem and $v(p,w) =$

$$\sum_i a_i(p) + b(p)w.$$

**4.D.8**　Suppose that $(p',w')$ [模糊] the potential compensation test over $(p,w)$. Then there exists $(w'_1,\ldots,w'_I)\in\mathbb{R}^I$ such that $\sum_i w'_i \leq w$ and $v_i(p',w'_i) > v_i(p,w_i)$. Since $W(\cdot)$ is increasing, $W(v_1(p',w'_1),\ldots,v_I(p',w'_I)) > v(p,w)$. By the definition of $v(p',w')$, $v(p',w') \geq W(v_1(p',w'_1),\ldots,v_I(p',w'_I))$. Hence $v(p',w') > v(p,w)$.

**4.D.9**　Define $A_i = \{x_i: u_i(x_i) \geq u_i(\bar x_i)\}$, then $A = \sum_i A_i$. Then, for every $p \gg 0$ and $x \in \mathbb{R}^L$ is a solution to

$$\min_{y \in A} p\cdot y$$

if and only if there exists $(x_1,\ldots,x_I) \in A_1 \times \ldots \times A_I$ such that $\sum_i x_i = x$ and, for every $i$, $x_i$ is a solution to

$$\min_{y_i \in A_i} p\cdot x_i.$$

$$\min\{p\cdot y: y \in A\} = \sum_i \min\{y_i \in A_i\}.$$

By the definition,

$$\min\{y_i \in A_i\} = e_i(p,u_i(\bar x_i))$$

for every $i$. Hence

$$\min\{y \in A\} = \sum_i e_i(p,u_i(\bar x_i)).$$

On the other hand, by the definition,

$$\min\{y \in B\} = e(p,u(\bar x)).$$

Since $A \subset B$, $\min\{p\cdot y: y \in A\} \leq \min\{p\cdot y: y \in B\}$. Hence

$$g(p) = e(p,u(\bar x)) - \sum_i e_i(p,u_i(\bar x_i)) \leq 0$$

for every $p$. By the definition, $g(\bar p) = 0$. Hence, by the second-order necessary condition for a maximum (Section M.K), $D^2 g(\bar p)$ is negative semidefinite. Since $D^2 g(\bar p) = S(p,u(\bar x)) - \sum_i S_i(p,u_i(\bar x_i))$ by Propositions 3.G.3 [模糊]3.G.3, $S(p,u(\bar x)) - \sum_i S_i(p,u_i(\bar x_i))$ is negative semidefinite.

**4.D.10**　As we saw in the answer to Exercise 4.C.11(b), for every $(p,w)$, $S(p,w)$ is symmetric, and if $dp \in \mathbb{R}^2$, $dp \neq 0$, and $dp$ is not proportional to $p$, then $dp\cdot S(p,w)dp < 0$. Thus, according to Section 3.H, there exists a positive representative consumer. But according to Exercise 4.C.11(c), if $8 < w < 16$, then the matrix $C(p,w)$ is not positive semidefinite. Hence, according to the small-type discussion in Section 4.D, there is no normative representative consumer.

**4.D.11**　We shall give an example in which $L = 3$ and $C_{12}(p,\bar w) \neq C_{21}(p,\bar w)$. By the definition,

$$C_{12}(p,\bar w) = \int_0^2 (\eta/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta - \int_0^2 (\eta/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)d\eta)\tilde x_2(p,\eta\bar w).$$

Here, by integration by parts,

$$\int_0^2 (\eta/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)d\eta$$

$$= \int_0^2 (\eta/2\bar w)(d\tilde x_1(p,\eta\bar w)/d\eta)d\eta$$

$$= [(\eta/2\bar w)\tilde x_1(p,\eta\bar w)]_{\eta=0}^{\eta=2} - \int_0^2 (1/2\bar w)\tilde x_1(p,\eta\bar w)d\eta$$

$$= (1/\bar w)\tilde x_1(p,2\bar w) - (1/2\bar w)x_1(p,\bar w).$$

Hence

$$C_{12}(p,\bar w) = \int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta$$

$$- (1/\bar w)\tilde x_1(p,2\bar w)x_2(p,\bar w) + (1/2\bar w)x_1(p,\bar w)x_2(p,\bar w).$$

Similarly,

$$C_{21}(p,\bar w) = \int_0^2 (1/2)\tilde x_1(p,\eta\bar w)(\partial \tilde x_2(p,\eta\bar w)/\partial w)d\eta$$

$$- (1/\bar w)x_1(p,\bar w)\tilde x_2(p,2\bar w) + (1/2\bar w)x_1(p,\bar w)x_2(p,\bar w).$$

Again by integration by parts,

$$= \int_0^2 (1/2)\tilde x_1(p,\eta\bar w)(1/\bar w)(d\tilde x_2(p,\eta\bar w)/d\eta)d\eta$$

$$= [(1/2\bar w)\tilde x_1(p,\eta\bar w)\tilde x_2(p,\eta\bar w)]_{\eta=0}^{\eta=2} - \int_0^2 (1/2\bar w)(d\tilde x_1(p,\eta\bar w)/d\eta)\tilde x_2(p,\eta\bar w)d\eta$$

$$= (1/2\bar w)\tilde x_1(p,2\bar w)\tilde x_2(p,2\bar w) - \int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta.$$

It is thus sufficient to obtain an example in which

$$\int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta - (1/\bar w)\tilde x_1(p,2\bar w)x_2(p,\bar w)$$

$$\neq (1/2\bar w)\tilde x_1(p,2\bar w)\tilde x_2(p,2\bar w) - \int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta$$

$$- (1/\bar w)x_1(p,\bar w)\tilde x_2(p,2\bar w),$$

or, equivalently,

$$\int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta$$

$$\neq (1/2\bar w)\tilde x_1(p,2\bar w)\tilde x_2(p,2\bar w) + (1/\bar w)\tilde x_1(p,2\bar w)x_2(p,\bar w) - (1/\bar w)x_1(p,\bar w)\tilde x_2(p,2\bar w).$$

So consider a preference, a price vector $p$, and the average wealth $\bar w$ such that:

$$\tilde x_\ell(p,2\bar w) = 2\ \text{for both } \ell = 1,2,$$

$$x_\ell(p,\bar w) = \int_0^2 (1/2)\tilde x_\ell(p,\eta\bar w)d\eta = 1\ \text{for both } \ell = 1,2.$$

(Another restriction will be given shortly. The demand for good 3 is determined by Walras' law.) Then the right-hand side of the above inequality is equal to $2/\bar w$. It is then sufficient to show that

$$\int_0^2 (1/2)(\partial \tilde x_1(p,\eta\bar w)/\partial w)\tilde x_2(p,\eta\bar w)d\eta \neq 2/\bar w.$$

But if the graphs of the functions $\eta \to \tilde x_\ell(p,\eta\bar w)$ are as in the figure below, then the first term can be made as close to zero as needed. The above inequality can thus be established.

![Figure 4.D.11](../images/chapter4/fig4D11-expansion-graph.png)

*Figure 4.D.11*
