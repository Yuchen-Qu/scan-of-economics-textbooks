---
title: "Chapter 5 Solutions: Production"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "118-150"
printed_pages: "5-1—5-33"
transcribed: "2026-12-02"
---

# Chapter 5　Production

**5.B.1**　The first example violates irreversibility and the second one satisfies this property.

![Figure 5.B.1](../images/chapter5/fig5B1-irreversibility.png)

*Figure 5.B.1*

**5.B.2**　Suppose first that $Y$ exhibits constant returns to scale. Let $z \in \mathbb{R}_+^{L-1}$ and $\alpha > 0$. Then $(-z, f(z)) \in Y$. By the constant returns to scale, $(-\alpha z, \alpha f(z)) \in Y$. Hence $\alpha f(z) \leq f(\alpha z)$. By applying this inequality to $\alpha z$ in place of $z$ and $\alpha^{-1}$ in place of $\alpha$, we obtain $\alpha^{-1}f(\alpha z) \leq f(\alpha^{-1}(\alpha z)) = f(z)$, or $f(\alpha z) \leq \alpha f(z)$. Hence $f(\alpha z) = \alpha f(z)$. The homogeneity of degree one is thus obtained.

Suppose conversely that $f(\cdot)$ is homogeneous of degree one. Let $(-z, q) \in Y$ and $\alpha \geq 0$, then $q \leq f(z)$ and hence $\alpha q \leq \alpha f(z) = f(\alpha z)$. Since $(-\alpha z, f(\alpha z)) \in Y$, we obtain $(-\alpha z, \alpha q) \in Y$. The constant returns to scale is thus obtained.

**5.B.3**　Suppose first that $Y$ is convex. Let $z, z' \in \mathbb{R}_+^{L-1}$ and $\alpha \in [0,1]$, then $(-z, f(z)) \in Y$ and $(-z', f(z')) \in Y$. By the convexity,

$$(-(\alpha z + (1-\alpha)z),\ \alpha f(z) + (1-\alpha)f(z)) \in Y.$$

Thus, $\alpha f(z) + (1-\alpha)f(z) \leq f(\alpha z + (1-\alpha)z)$. Hence $f(z)$ is concave.

Suppose conversely that $f(z)$ is concave. Let $(q, -z) \in Y$, $(q', -z') \in Y$, and $\alpha \in [0,1]$, then $q \leq f(z)$ and $q' \leq f(z')$. Hence

$$\alpha q + (1-\alpha)q' \leq \alpha f(z) + (1-\alpha)f(z').$$

By the concavity,

$$\alpha f(z) + (1-\alpha)f(z') \leq f(\alpha z + (1-\alpha)z').$$

Thus

$$\alpha q + (1-\alpha)q' \leq f(\alpha z + (1-\alpha)z').$$

Hence

$$(-(\alpha z + (1-\alpha)z'),\ \alpha q + (1-\alpha)q') = \alpha(-z, q) + (1-\alpha)(-z', q') \in Y.$$

Therefore $Y$ is convex.

**5.B.4**　Note first that if $Y$ itself is additive, then $Y^+ = Y$ by the definition of the additive closure. This applies to Figures 5.B.4, 5.B.6(a), 5.B.6(b), 5.B.7, and 5.B.8. So we shall not depict them.

Let's now take up the cases in which the production set is not additive. Note first that $Y^+$ is equal to the set of vectors of $\mathbb{R}^L$ that can be represented as the sum of finitely many vectors of $Y$. If the production set is convex, as in Figures 5.B.1, 5.B.2(a), 5.B.2(b), 5.B.3(a), 5.B.3(b), and 5.B.5(a) (which is the same as 5.B.2(b)), then we have the following stronger property: $Y^+$ consists of all “multiplied” production plans. To be more precise, for each positive integer $n$, define $nY \subset \mathbb{R}^L$ by $nY = \{ny \in \mathbb{R}^L: y \in Y\}$. We then claim that $Y^+ = \bigcup_{n=1}^{\infty} nY$. In fact, if $y \in nY$ for some $n$, then $(1/n)y \in Y$. By the definition, $(1/n)y \in Y^+$ and hence $y = n((1/n)y) \in Y^+$. Thus $Y^+ \supset \bigcup_{n=1}^{\infty} nY$. To prove that $Y^+ \subset \bigcup_{n=1}^{\infty} nY$, it is sufficient to show that $\bigcup_{n=1}^{\infty} nY$ is additive, by the definition of $Y^+$. So let $y \in \bigcup_{n=1}^{\infty} nY$ and $y' \in \bigcup_{n=1}^{\infty} nY$. Then there exist positive integers $n$ and $n'$ such that $y \in nY$ and $y' \in n'Y$. Thus $(1/n)y \in Y$ and $(1/n')y' \in Y$. Since $Y$ is convex and $n/(n + n') + n'/(n + n') = 1$,

$$\left(\frac{n}{n + n'}\right)\left(\frac{1}{n}y\right) + \left(\frac{n'}{n + n'}\right)\left(\frac{1}{n'}y'\right) \in Y.$$

That is, $(1/(n + n'))(y + y') \in Y$. Thus $y + y' \in (n + n')Y$.

If the production set is not convex, as in Figure 5.B.5(b), then we no longer have $Y^+ = \bigcup_{n=1}^{\infty} nY$. As we can see in the above proof, while we still have $Y^+ \supset \bigcup_{n=1}^{\infty} nY$, we need not have $Y^+ \subset \bigcup_{n=1}^{\infty} nY$. That is, it may be true that some production plans in $Y^+$ can be attained only by allocating different inputs to different production units. This point can be formulated as follows. Let $(y_1^*, y_2^*)$ be the production plan at which the average return is maximized. That is, $y_2^*/|y_1^*| > y_2/|y_1|$ for any other $y = (y_1, y_2) \in Y$. Assume that the function that associates each $y_1 < 0$ to the average return at $y_1$ is quasiconcave. (This appears to be true from the figure. It is equivalent to saying that the average return function is single-peaked.) Let $y_1 < 0$ be an (aggregate) input level and $n$ be the positive integer such that $ny_1^* < y_1 \leq (n - 1)y_1^*$. Let $(y_{11}, \ldots, y_{1J})$ be an output-maximizing allocation of aggregate input $y_1$. (The number $J$ of production units to be used is also being optimized here.) We shall prove that one of the following three cases must then apply:

　(i) $J = n - 1$ and $y_{1j} = y_1/(n - 1)$ for every $j$.

　(ii) $J = n$ and $y_{1j} = y_1/n$ for every $j$.

　(iii) $J = n$ and there exists $k \in \{1, \ldots, J\}$ such that $y_{1k} = y_1 - (n - 1)y_1^*$ and $y_{1j} = y_1^*$ for any $j \neq k$.

To prove this, note first that we must have either $y_{1j} \geq y_1^*$ for every $j$, or $y_{1j} \leq y_1^*$ for every $j$. In fact, if neither of these applies, then a small input reassignment from a production unit with $y_{1j} < y_1^*$ to one with $y_{1j} > y_1^*$ increases the (aggregate) output level, because the average return increases.

If $y_{1j} \leq y_1^*$ for every $j$, then the average return is decreasing at every $y_{1j}$ and hence the $y_{1j}$ must be all the same. By the quasiconcavity, $J$ must be the maximum integer that satisfies $y_1^* = \sum_j y_{1j}$ (and $y_{1j} \leq y_1^*$). Hence $J = n - 1$ and (i) applies. If $y_{1j} \geq y_1^*$ for every $j$, then the average return is increasing at every $y_{1j}$. If the $y_{1j}$ are all the same, then, by the quasiconvexity, $J$ must be the minimum integer that satisfies $y_1^* = \sum_j y_{1j}$ (and $y_{1j} \geq y_1^*$). Hence $J = n$ and (ii) applies. So suppose that some of the $y_{1j}$ are different. If there exist two production units for which $y_{1j} > y_1^*$, then a small input reassignment from one to the other would increase the output level, because the average return is increasing. Hence there must exist at most one $k$ for which $y_{1k} > y_1^*$. By the quasiconcavity, $y_{1j} = y_1^*$ for any $j \neq k$. Thus (iii) applies. This last case happens when the average return decreases very fast after the input level goes beyond $y_1^*$.

**5.B.5**　Let $y \in Y$ and $v \in -\mathbb{R}_+^L$. Then, for every $n \in \mathbb{N}$, $nv \in -\mathbb{R}_+^L$ and hence $nv \in Y$ by $Y \subset -\mathbb{R}_+^L$. Since $Y$ is convex,

$$(1 - 1/n)y + (1/n)(nv) = (1 - 1/n)y + v \in Y.$$

Since $Y$ is closed, $y + v = \lim_{n\to\infty} ((1 - 1/n)y + v) \in Y$.

**5.B.6**　(a) From the given functions $\phi_i(\cdot)$ ($i = 1,2$), the production set is defined as

$$Y = \{(y_1,y_2,q): \text{there exist } q_1 \geq 0 \text{ and } q_2 \geq 0 \text{ such that } q_1 + q_2 \geq q$$

$$\text{and } -y_i \geq \phi_i(q_i) \text{ for both } i\}.$$

A three-dimensional production set is depicted in the following picture, assuming that the $\phi_i(\cdot)$ are convex.

![Figure 5.B.6(a)](../images/chapter5/fig5B6a-production-set.png)

*Figure 5.B.6(a)*

(b) We ciaim that the condition that

$$\phi_i(q_i + q_i') \leq \phi_i(q_i) + \phi_i(q_i') \quad \text{for all } q_i \geq 0,\ q_i' \geq 0,\ \text{and } i = 1,2,$$

is sufficient for additivity. In fact, let $(y_1,y_2,q) \in Y$ and $(y_1',y_2',q') \in Y$. Then there exist $(q_1,q_2)$ such that $q_1 + q_2 \geq q$ and $-y_i \geq \phi_i(q_i)$, and $(q_1',q_2')$ such that $q_1' + q_2' \geq q'$ and $-y_i' \geq \phi_i(q_i')$. Then

$$(q_1 + q_1') + (q_2 + q_2') \geq q + q',$$

and

$$-(y_i + y_i') \geq \phi_i(q_i) + \phi_i(q_i') \geq \phi_i(q_i + q_i').$$

Thus $(y_1 + y_1',\ y_2 + y_2',\ q + q') \in Y$, establishing the additivity.

(c) Let the output price be $p$. The first-order necessary conditions for profit maximization are that, for both $i$, $w_i\phi_i'(q_i) \leq p$, with equality if $q_i > 0$. The interpretation is that marginal cost (in monetary term) due to a unit increase of output level must be smaller than or equal to the output price, and the former must be equal to the latter if the output level is positive.

If both $\phi_1(\cdot)$ and $\phi_2(\cdot)$ are convex (so that the corresponding production set is convex), then, according to Theorem M.K.3, these first-order necessary conditions are also sufficient.

(d) Let $q > 0$. By renumbering $i = 1,2$ if necessary, we can assume that

$$w_1\phi_1(q) \leq w_2\phi_2(q).$$

In order to prove the statement, it is sufficient to show that, for any $q_1 > 0$ and $q_2 > 0$ with $q_1 + q_2 = q$, we have $w_1\phi_1(q_1) + w_2\phi_2(q_2) > w_1\phi_1(q)$. In fact, since the $\phi_i(\cdot)$ are strictly concave (and $\phi_i(0) = 0$) and $q_1/q + q_2/q = 1$,

$$w_1\phi_1(q_1) + w_2\phi_2(q_2) > w_1(q_1/q)\phi_1(q) + w_2(q_2/q)\phi_2(q)$$

$$= (q_1/q)w_1\phi_1(q) + (q_2/q)w_2\phi_2(q) \geq w_1\phi_1(q).$$

The statement is thus proved. The strict concavity of the $\phi_i(\cdot)$ is interpreted as the increasing returns to scale, which makes the statement quite plausible: Under the increasing returns to scale, it is better to concentrate on one technique.

The isoquants of the input use is drawn in the following figure. Note that the additive separability imposes the same restriction on the isoquants as that alluded to in Exercise 3.G.4(b).

![Figure 5.B.6(d)](../images/chapter5/fig5B6d-isoquants.png)

*Figure 5.B.6(d)*

**5.C.1**　If there is a production plan $y \in Y$ with $p \cdot y > 0$, then, by using $\alpha y \in Y$ with a large $\alpha > 1$, it is possible to attain any sufficiently large profit level. Hence $\pi(p) = \infty$. If, on the contrary, $p \cdot y \leq 0$ for all $y \in Y$, then $\pi(p) \leq 0$. Thus we have either $\pi(p) = +\infty$ or $\pi(p) \leq 0$.

**5.C.2**　Let $p \gg 0$, $p' \gg 0$, $\alpha \in [0,1]$, and $y \in y(\alpha p + (1 - \alpha)p')$, then $p \cdot y \leq \pi(p)$ and $p' \cdot y \leq \pi(p')$. Thus,

$$(\alpha p + (1 - \alpha)p') \cdot y = \alpha p \cdot y + (1 - \alpha)p' \cdot y \leq \alpha\pi(p) + (1 - \alpha)\pi(p').$$

Since $(\alpha p + (1 - \alpha)p') \cdot y = \pi(\alpha p + (1 - \alpha)p')$,

$$\pi(\alpha p + (1 - \alpha)p') \leq \alpha\pi(p) + (1 - \alpha)\pi(p').$$

Hence $\pi(\cdot)$ is convex.

**5.C.3**　The homogeneity of $c(\cdot)$ in $q$ is implied by that of $z(\cdot)$. We shall thus prove this latter homogeneity only. Let $w\gg0$, $q\geq0$, and $\alpha>0$. Let $z\in z(w,q)$. Since $f(\cdot)$ is homogeneous of degree one, $f(\alpha z)=\alpha f(z)\geq\alpha q$. For every $z'\in\mathbb{R}_+^{L-1}$, if $f(z')\geq\alpha q$, then $f(\alpha^{-1}z')=\alpha^{-1}f(z')\geq q$. Thus, by $z\in z(w,q)$, $w\cdot(\alpha^{-1}z')\geq w\cdot z$. Hence $w\cdot z'\geq w\cdot(\alpha z)$. Thus $\alpha z\in z(w,\alpha q)$. So $\alpha z(w,q)\subset z(w,\alpha q)$. By applying this inclusion to $\alpha^{-1}$ in place of $\alpha$ and $\alpha q$ in place of $q$, we obtain $\alpha^{-1}z(w,\alpha q)\subset z(w,\alpha^{-1}(\alpha q))$, or $z(w,\alpha q)\subset\alpha z(w,q)$ and thus conclude that $z(w,\alpha q)=\alpha z(w,q)$.

We next prove property (viii). Let $w\in\mathbb{R}_{++}^{L-1}$, $q\geq0$, $q'\geq0$, and $\alpha\in[0,1]$. Let $z\in z(w,q)$ and $z'\in z(w,q')$. Then $f(z)\geq q$, $f(z')\geq q'$, $c(w,q)=w\cdot z$, and $c(w,q')=w\cdot z'$. Hence

$$\alpha c(w,q)+(1-\alpha)c(w,q')=\alpha(w\cdot z)+(1-\alpha)(w\cdot z')=w\cdot(\alpha z+(1-\alpha)z').$$

Since $f(\cdot)$ is concave,

$$f(\alpha z+(1-\alpha)z')\geq\alpha f(z)+(1-\alpha)f(z')\geq\alpha q+(1-\alpha)q'.$$

Thus $w\cdot(\alpha z+(1-\alpha)z')\geq c(w,\alpha q+(1-\alpha)q')$. That is,

$$\alpha c(w,q)+(1-\alpha)c(w,q')\geq c(w,\alpha q+(1-\alpha)q').$$

**5.C.4**　[First printing errata: When there are multiple outputs, the function $f(z)$ need not be well defined because it is conceivably possible to produce different combinations of outputs from a single combination of inputs. Assuming that the first $L-M$ commodities are inputs and the last $M$ commodities are outputs, we should thus understand the set $\{z\geq0:f(z)\geq q\}$ as $\{z\in\mathbb{R}_+^{L-M}:(-z,q)\in Y\}$.] For each $q\geq0$, define

$$Y(q)=\{z\in\mathbb{R}_+^{L-M}:(-z,q)\in Y\}=\{z\in\mathbb{R}_+^{L-M}:f(z)\geq q\}.$$

Then $c(\cdot,q)$ is the support function of $Y(q)$ for every $q$. Hence property (ii) follows from the discussion of Section 3.F. Moreover, according to Exercise 3.F.1, if $Y(q)$ is closed and convex, then

$$Y(q)=\{z\in\mathbb{R}_+^{L-M}:w\cdot z\geq c(w,q)\text{ for all }w\gg0\}.$$

Since $Y=\{(-z,q):q\geq0\text{ and }z\in Y(q)\}$, this implies property (iii).

To prove property (iv), let $w\gg0$, $q\geq0$, $\alpha>0$, $z\in z(w,q)$, and $z'\in Y(q)$. Then $w\cdot z\leq w\cdot z'$. Hence $(\alpha w)\cdot z\leq(\alpha w)\cdot z'$. Thus $z\in z(\alpha w,q)$. Therefore $z(w,q)\subset z(\alpha w,q)$. By applying this inclusion to $\alpha w$ in place of $w$ and $\alpha^{-1}$ in place of $\alpha$, we obtain $z(\alpha w,q)\subset z(\alpha^{-1}(\alpha w),q)=z(w,q)$. Property (iv) thus follows.

Property (iv) implies the homogeneity of degree one of $c(\cdot)$ in $w$, which is the first part of property (i). As for its second part, let $w\gg0$, $q\geq0$, $q'\geq0$, and $q'\geq q$. Then $Y(q')\subset Y(q)$. Since $c(\cdot,q)$ and $c(\cdot,q')$ are the support functions, this inclusion implies that $c(w,q')\geq c(w,q)$. Hence $c(\cdot)$ is nondecreasing in $q$.

As for property (v), note that $z(w,q)=Y(q)\cap\{z\in\mathbb{R}^L:w\cdot z=c(w,q)\}$ for every $w\gg0$ and $q\geq0$. Since both of the two sets on the right-hand side is convex, so is the intersection, and hence so is $z(w,q)$. As for the single-valuedness, let $q\geq0$, $w\gg0$, $z\in z(w,q)$, $z'\in z(w,q)$, and $z\neq z'$. Also suppose that $Y(q)$ is strictly convex. By the convexity of $z(w,q)$,

$$(1/2)z+(1/2)z'\in z(w,q).$$

By the strict convexity of $Y(q)$, there exists a $z''\in Y(q)$ such that

$$(1/2)z+(1/2)z'\gg z''.$$

Hence $w\cdot((1/2)z+(1/2)z')>w\cdot z''$, which contradicts $(1/2)z+(1/2)z'\in z(w,q)$. Thus $z(w,q)$ must be single-valued.

Property (vi) follows from the fact that $c(\cdot,q)$ is the support function of $Y(q)$ and the duality theorem (Proposition 3.F.1).

Property (vi) implies that if $z(\cdot,q)$ is differentiable at $\bar w$, then

$$D_w z(\bar w,q)=D_w(\nabla_w c(\bar w,q))=D_w^2 c(\bar w,q).$$

As a Hessian matrix, this is symmetric. By property (ii), it is negative semidefinite. By property (iv), $D_w z(\bar w,q)\bar w=0$. Property (vii) is thus established.

**5.C.5**　If the production function $f(\cdot)$ is quasiconcave, then the set $Y(q)=\{z\in\mathbb{R}_+^{L-1}:f(z)\geq q\}$ is convex for any $q$, and thus property (iii) holds. (Note that we used the convexity of $Y(q)$, not of $f(\cdot)$.)

If there is a single input and the production function is given by $f(z)=z^2$, then it is quasiconcave but the corresponding production set exhibits increasing returns to scale. Quasiconcavity is thus compatible with increasing returns.

**5.C.6**　Throughout the following answers, the input prices are denoted by $w\gg0$ and the output price is denoted by $p>0$. For convenience, we denote by $z(p,w)$ the input demands at prices $(p,w)$. As a preliminary result, by using the implicit function theorem (Theorem M.E.1), we shall prove that $z(\cdot)$ is a continuously differentiable function and give its derivatives in terms of $f(\cdot)$. (To be rigorous, we need to assume that $f(\cdot)$ is twice continuously differentiable and the input demands are always strictly positive, so that the nonnegative constraints never bind.)

Since $D^2f(z)$ is negative definite for all $z$, the first-order necessary and sufficient condition (Theorems M.K.2 and M.K.3) for profit maximization is then that $z$ is an input demand vector at prices $(p,w)$ if and only if

$$p\nabla f(z)-w=0.$$

If we regard the left-hand side as defining the function defined over $(p,w,z)$, then the function is continuously differentiable and its derivative with respect to $z$ is equal to $pD^2f(z)$. It is negative definite, and hence has the inverse matrix (at every $z$). Thus, by the implicit function theorem (Theorem M.E.1), for each $(p,w)$, there is a unique $z$ for which $p\nabla f(z)-w=0$ and the mapping from $(p,w)$ to $z$ is continuously differentiable. This is equivalent to saying that $z(\cdot)$ is a continuously differentiable function. The implicit function theorem also tells us that

$$\partial z(p,w)/\partial p=(-1/p)D^2f(z(p,w))^{-1}\nabla f(z(p,w)),$$

$$\nabla_w z(p,w)=(1/p)D^2f(z(p,w))^{-1}.$$

Note here that, since $D^2f(z(p,w))$ is negative definite, so is its inverse $D^2f(z(p,w))^{-1}$ by Theorem M.D.1(iii).

　(a) By the chain rule (Section M.A),

$$\frac{d}{dp}[f(z(p,w))]=\nabla f(z(p,w))\cdot\frac{\partial z}{\partial p}(p,w)$$

$$=(-1/p)\nabla f(z(p,w))\cdot D^2f(z(p,w))^{-1}\nabla f(z(p,w)).$$

Since $D^2f(z(p,w))^{-1}$ is negative definite, $d[f(z(p,w))]/dp>0$.

　(b) Since $\partial f(z)/\partial z_\ell\geq0$ for all $\ell$ and $d[f(z(p,w))]/dp>0$, as the output price increases, the demand for some input must increase.

　(c) Since $\nabla_w z(p,w)=(1/p)D^2f(z(p,w))^{-1}$, $\partial z(p,w)/\partial p_\ell$ is equal to the $\ell$th diagonal entry of $(1/p)D^2f(z(p,w))^{-1}$. Since $D^2f(z(p,w))^{-1}$ is negative definite, the diagonal entry is negative. Hence so is $\partial z(p,w)/\partial p_\ell$.

**5.C.7**　[First printing errata: The condition $\partial^2f(z)/\partial z_\ell\partial z_k<0$ should be $\partial^2f(z)/\partial z_\ell\partial z_k>0$. That is, all inputs are complementary to one another.] As we saw in the answer to Exercise 5.C.6,

$$\frac{\partial z}{\partial w}(p,w)=(1/p)[D^2f(z(p,w))]^{-1}$$

and

$$\frac{\partial z}{\partial p}(p,w)=-(1/p)[D^2f(z(p,w))]^{-1}\nabla f(z(p,w)).$$

Hence, in order to prove that $\partial z_\ell(p,w)/\partial w_k<0$ for all $k\neq\ell$ and $\partial z_\ell/\partial p(p,w)>0$ for all $\ell$, it is sufficient to show that all entries of $[D^2f(z(p,w))]^{-1}$ are negative. This is an immediate consequence of the celebrated Hawkins-Simon condition, which can be found, for example, in “Convex Structures and Economic Theory” by Hukukane Nikaido. Here, instead of simplemindedly quoting the Hawkins-Simon condition, we shall provide a direct proof that relies on the symmetry of $D^2f(z(p,w))$ (which is not assumed in the Hawkins-Simon condition).

Write $H=D^2f(z(p,w))$. To show that all entries of $H^{-1}$ are negative, it is sufficient to prove that, for every $v\in\mathbb{R}^{L-1}$, if $Hv\geq0$ and $Hv\neq0$, then $v\ll0$. In fact, then, for each $\ell$, we can choose $v\in\mathbb{R}^{L-1}$ so that $Hv$ is the vector whose $\ell$th coordinate is equal to one and the other coordinates are equal to zero. Then $H^{-1}(Hv)$ is equal to the $\ell$th column of $H^{-1}$. Of course, it is also equal to $v$, which is claimed to be strictly negative. Thus every column of $H^{-1}$ is strictly negative. Hence all entries of $H^{-1}$ are negative.

For this property, in turn, it is sufficient to prove that for every $v\in\mathbb{R}^{L-1}$, if $Hv\geq0$, then $v\leq0$. (That is, weak inequalities suffice.) In fact, if there exists a $v\in\mathbb{R}^{L-1}$ such that $Hv\geq0$, $Hv\neq0$, $v\leq0$, and $v_\ell=0$ for some $\ell$. Then $v\neq0$ and hence

$$\sum_k(\partial z_\ell(p,w)/\partial w_k)v_k=\sum_{k\neq\ell}(\partial z_\ell(p,w)/\partial w_k)v_k<0,$$

which contradicts $Hv\geq0$.

We shall now prove by contradiction that for every $v\in\mathbb{R}^{L-1}$, if $Hv\geq0$, then $v\leq0$. Then there exists $v\in\mathbb{R}^{L-1}$ such that $Hv\geq0$, and $v_\ell>0$ for some $\ell$. By re-ordering the inputs if necessary, we can assume that the first $M$ entries of $v$ are positive and the last $L-1-M$ entries are nonpositive. Write write $v=\begin{bmatrix}x_1\\x_2\end{bmatrix}$, where $x_1\in\mathbb{R}^M$, $x_1\gg0$, $x_2\in\mathbb{R}^{L-1-M}$, and $x_2\leq0$. Also, write $H=\begin{bmatrix}H_1&H_2\\H_3&H_4\end{bmatrix}$, where $H_1$ is an $M\times M$ matrix, $H_2$ is $M\times(L-1-M)$ matrix whose entries are all positive, $H_3$ is an $(L-1-M)\times M$ matrix whose entries are all positive, and $H_4$ is an $(L-1-M)\times(L-1-M)$ matrix. Let $Hv=\begin{bmatrix}y_1\\y_2\end{bmatrix}$, where $y_1\in\mathbb{R}^M$, $y_1\geq0$, $y_2\in\mathbb{R}^{L-1-M}$, and $y_2\geq0$. Then

$$\begin{bmatrix}H_1&H_2\\H_3&H_4\end{bmatrix}\begin{bmatrix}x_1\\x_2\end{bmatrix}=\begin{bmatrix}H_1x_1+H_2x_2\\H_3x_1+H_4x_2\end{bmatrix}=\begin{bmatrix}y_1\\y_2\end{bmatrix}.$$

Hence $H_1x_1=y_1-H_2x_2\geq0$ because $y_1\geq0$, $x_2\leq0$, and all entries of $H_2$ are positive. Thus, by $x_1\gg0$, we obtain $x_1^{\mathrm{T}}H_1x_1\geq0$, which is a contradiction to the negative definiteness of $H$, and hence that of $H_1$.

**5.C.8**　The cost that AI incurred in month 95 is $2\cdot55+2\cdot40=190$, but it could attain the same output level with a lower cost by using the input combination of month 3: $2\cdot40+2\cdot50=180$. Thus the problem we will encounter is that, perhaps due to mis-observation and/or some restrictions that AI faced outside the market, the profit-maximizing production plans are not observed to have been used and it is impossible to use those observations in order to recover its technology based on Proposition 5.C.2(iii) or 5.C.1(iii).

**5.C.9**　To find $\pi(\cdot)$ and $y(\cdot)$ for (a), the first-order condition (5.C.2) is not very useful, because one of the nonnegativity constraint binds. Also, to find $\pi(\cdot)$ and $y(\cdot)$ for (b), it is not even applicable because $f(\cdot)$ is not differentiable. In both cases, however, because of the nature of the production functions, it is quite easy to solve their CMP (which is similar to those in Exercise 5.C.10.), and the cost functions $c(\cdot)$ turn out to be differentiable with respect to output levels $q$. We can thus apply the first-order condition (5.C.6) (which requires only the differentiability of the cost function with respect to output levels) to find profit maximizing production levels, and hence the profit functions and supply correspondences.

Throughout the answer, the output price is fixed to be equal to one.

　(a)

$$\pi(w)=\begin{cases}(1/4)w_1 & \text{if }w_1\leq w_2\\(1/4)w_2 & \text{if }w_1>w_2\end{cases}$$

$$y(w)=\begin{cases}\{-(1/4)w_1^2,\ 0,\ (1/2)w_1\} & \text{if }w_1<w_2\\\{-z_1,\ -z_2,\ (1/2)w_1\}:\ z_1\geq0,\ z_2\geq0,\ z_1+z_2=(1/4)w_1^2\} & \text{if }w_1=w_2\\\{0,\ -(1/4)w_2^2,\ (1/2)w_1\} & \text{if }w_1>w_2\end{cases}$$

　(b) $\pi(w)=(1/4)(w_1+w_2)$.

$$y(w)=(-(1/4)(w_1+w_2)^2,\ -(1/4)(w_1+w_2)^2,\ (1/2)(w_1+w_2)).$$

　(c) Note first that this production function exhibits constant returns to scale. Moreover, if $\rho<1$, then the nonnegativity constraint does not bind. If $\rho=1$, then this production function gives rise to the same isoquants as that of (a), and hence one of the nonnegativity constraints binds. It is thus easy to apply (5.C.6).

If $\rho<1$, then

$$\pi(w)=\begin{cases}\infty & \text{if }w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)}<1\\0 & \text{if }w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)}\geq1.\end{cases}$$

$$y(w)=\begin{cases}\varnothing & \text{if }w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)}<1\\\{\alpha(-w_1^{1/(\rho-1)},\ -w_2^{1/(\rho-1)},\ (w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)})^{1/\rho}):\ \alpha\geq0\} & \text{if }w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)}=1\\\{0\} & \text{if }w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)}>1.\end{cases}$$

If $\rho=1$, then

$$\pi(w)=\begin{cases}0 & \text{if }\mathrm{Min}\{w_1,w_2\}\geq1\\\infty & \text{if }\mathrm{Min}\{w_1,w_2\}<1.\end{cases}$$

$$y(w)=\begin{cases}\{0\} & \text{if }\mathrm{Min}\{w_1,w_2\}\geq1\\\varnothing & \text{if }\mathrm{Min}\{w_1,w_2\}<1\\\{\alpha(-1,0,1):\alpha\geq0\} & \text{if }1=w_1<w_2\\\{\alpha(0,-1,1):\alpha\geq0\} & \text{if }w_1>w_2=1\\\{\alpha(-z_1,-z_2,1):\alpha\geq0,\ z_1\geq0,\ z_2\geq0,\ z_1+z_2=1\} & \text{if }w_1=w_2=1.\end{cases}$$

**5.C.10**

　(a)

$$c(w,q)=\begin{cases}qw_1 & \text{if }w_1\leq w_2\\qw_2 & \text{if }w_1>w_2.\end{cases}$$

$$z(w,q)=\begin{cases}(q,0) & \text{if }w_1<w_2\\\{(z_1,z_2)\in\mathbb{R}_+^2:z_1+z_2=q\} & \text{if }w_1=w_2\\(0,q) & \text{if }w_1>w_2.\end{cases}$$

　(b) $c(w,q)=(w_1+w_2)q.\ z(w,q)=(q,q).$

　(c) $c(w,q)=q(w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)})^{1-1/\rho}.$

$$z(w,q)=q(w_1^{\rho/(\rho-1)}+w_2^{\rho/(\rho-1)})^{-1/\rho}(w_1^{1/(\rho-1)},\ w_2^{1/(\rho-1)}).$$

**5.C.11**　Assume that $c(\cdot)$ is twice continuously differentiable. By Proposition 5.C.2(vi), $z(\cdot)$ is continuously differentiable and

$$\partial z_\ell(w,q)/\partial q=(\partial/\partial q)(\partial c(w,q)/\partial w_\ell)=(\partial/\partial w_\ell)(\partial c(w,q)/\partial q).$$

Hence $\partial z_\ell(w,q)/\partial q>0$ if and only if $(\partial/\partial w_\ell)(\partial c(w,q)/\partial q)>0$, that is, marginal cost is increasing in $w_\ell$.

**5.C.12**　Suppose first that $y\in Y$ maximizes profit at $p$, then $(p,\pi(p))\cdot(y,-1)=0$. Also, for every $\alpha\geq0$ and $y'\in Y$, $(p,\pi(p))\cdot(\alpha y',-1))=\alpha(p\cdot y'-\pi(p))\leq0$. Thus $(y',-1)$ maximizes profit in $Y'$ at prices $(p,\pi(p))$.

Converseiy, if $y\in Y$ and $(y,-1)$ maximizes profit in $Y'$ at $(p,p_{L+1})$, then $(p,p_{L+1})\cdot(y,-1)=p\cdot y-p_{L+1}=0$ by the constant returns to scale. Also, for every $y'\in Y$, $(p,p_{L+1})\cdot(y',-1)=p\cdot y'-p_{L+1}\leq0$. Hence $y$ maximizes profit in $Y$ at prices $p$ and $\pi(p)=p\cdot y=p_{L+1}$.

**5.C.13**　Denote the production function of the firm by $f(\cdot)$, then its optimization problem is

$$\mathrm{Max}_{(z_1,z_2)\geq0} pf(z_1,z_2)\ \text{s.t.}\ w_1z_1+w_2z_2\leq C.$$

This is analogous to the utility maximization problem in Section 3.D and the function $R(\cdot)$ corresponds to the indirect utility function. Hence, analogously to Roy's identity (Proposition 3.G.4), the input demands are obtained as

$$-\frac{1}{\nabla_C R(p,w,C)}\nabla_w R(p,w,C)=(\alpha C/w_1,\ (1-\alpha)C/w_2).$$

**5.D.1**　We shall use the differentiability of $c(\cdot)$ only at $\bar q$. The everywhere differentiability is not necessary. By the definition,

$$AC'(\bar q)=\frac{d}{dq}\left[\frac{C(\bar q)}{\bar q}\right]=\frac{C'(\bar q)\bar q-C(\bar q)}{\bar q^2}.$$

Thus, if the average cost is minimized at $q=\bar q$, then $AC'(\bar q)=0$ and hence $C'(\bar q)=C(\bar q)/\bar q=AC(\bar q)$.

**5.D.2**

![Figure 5.D.2](../images/chapter5/fig5D2-cost-locus.png)

*Figure 5.D.2*

**5.D.3**　Let $q(w,p)$ be the profit-maximizing output level when the input prices are $w$ and the output price is $p$. Let $\bar w$ be the initial input prices, $\bar p$ be the initial output price, $\bar z$ be the initial long-run input demand at $(\bar w,\bar p)$, and $\bar q$ be the initial long-run output level at $(\bar w,\bar p)$. By (5.C.6), $\partial c(\bar w,q(\bar w,p))/\partial q=p$ for every $p$ (assuming that $q(\bar w,p)>0$). Thus, by differentiating both sides with respect to $p$ and evaluating at $p=\bar p$, we obtain

$$(\partial^2 c(\bar w,q(\bar w,\bar p))/\partial q^2)(\partial q(\bar w,\bar p)/\partial p)=1,$$

that is, $\partial q(\bar w,\bar p)/\partial p=(\partial^2 c(\bar w,\bar q)/\partial^2 q)^{-1}.$

On the other hand, define the short-run cost function function $c_s(w,q|\bar z_1)$ and the short-run output function $q_s(w,q|\bar z_1)$ as suggested in the hint. Just as we did above, we see that

$$\partial q_s(\bar w,\bar p|\bar z_1)/\partial p=(\partial c_s^2(\bar w,\bar q|\bar z_1)/\partial^2 q)^{-1}$$

(assuming that $q_s(\bar w,\bar p|\bar z_1)>0$).

Now, by the definition, $c(\bar w,q)\leq c_s(\bar w,q|\bar z_1)$ for all $q$ and $c(\bar w,\bar q)=c_s(\bar w,\bar q|\bar z_1)$. Hence the function $g(q)=c(\bar w,q)-c_s(\bar w,q|\bar z_1)$ is maximized at $q=\bar q$ and, by the second-order necessary condition (see Section M.K), $g''(\bar q)\leq0$, that is,

$$\partial c^2(\bar w,\bar q)/\partial^2 q\leq\partial c_s^2(\bar w,\bar q|\bar z_1)/\partial^2 q.$$

Thus $\partial q(\bar w,\bar p)/\partial p\geq\partial q_s(\bar w,\bar p|\bar z_1)/\partial p$.

**5.D.4**　(a) Suppose that $q=\sum_{j=1}^{J}q_j$. By the decreasing average costs (and $C(0)\geq0$), $(q_j/q)C(q)\leq C(q_j)$. By summing over $j$, we obtain $C(q)\leq\sum_{j=1}^{J}C(q_j)$. Hence there is no way to break up the production of $q$ among multiple firms and lower the cost of production. Hence $C(\cdot)$ is subadditive.

　(b) Let $M=2$ and define $C(q_1,q_2)=\sqrt{\min\{q_1,q_2\}}$, then $C(\cdot)$ exhibits decreasing ray average cost. But let $q_1=(1,8)$, $q_2=(8,1)$, and $q=q_1+q_2=(9,9)$. Then $C(q_1)=C(q_2)=1$ and $C(q)=3$. Hence $C(q)>C(q_1)+C(q_2)$. Hence $C(\cdot)$ is not subadditive.

　(c) We shall first prove that if $q=\sum_j q_j$ and $q_j\gg0$ for every $j$, then $C(q)\leq\sum_j C(q_j)$. In fact, for every $j$, there exists $\gamma_j>0$ such that $\gamma_j q_j\gg q$. By the increasingness, $C(\gamma_j q_j)>C(q)$. Thus, by the continuity and $C(q)>C(q_j)$, there exists $\alpha_j\in(0,1)$ such that $C(\alpha_j q_j)=C(q)$. Define $\beta=\sum_j 1/\alpha_j$, then $\sum_j 1/\beta\alpha_j=1$ and $\sum_j(1/\beta\alpha_j)q_j=(1/\beta)q$. Thus, by the quasiconvexity,

$$\sum_j C(q_j)\geq\sum_j(1/\alpha_j)C(\alpha_j q_j)=\sum_j(1/\alpha_j)C(q)=\beta C(q)\geq C(q).$$

For the general case in which some $q_j\geq0$ need not be strictly positive, apply the above result to the $q_j+\varepsilon e$, where $\varepsilon>0$ and $e=(1,1,\ldots,1)\in\mathbb{R}^M$, and then take the limit as $\varepsilon\to0$. The continuity of $C(\cdot)$ then implies that $\sum_{j=1}^{J}C(q_j)\geq C(q)$.

**5.D.5**　(a) The production function $f(\cdot)$ exhibits increasing returns if and only if $f(\lambda z)\geq\lambda f(z)$ for all $z$ and all $\lambda\geq1$. Hence, if $z'\geq z>0$, then

$$(1/z')f(z')=(1/z')f((z'/z)z)\geq(1/z')(z'/z)f(z)=(1/z)f(z).$$

Thus the average product is nondecreasing. The marginal product may however be decreasing on some region of output levels, as the following example shows:

![Figure 5.D.5(a)](../images/chapter5/fig5D5a-average-product.png)

*Figure 5.D.5(a)*

　(b) Mathematically, the consumer's maximization problem is

$$\max_{z\geq0} u(f(z))-z$$

The first-order necessary condition is $u'(f(z))f'(z)=1$, which can be rewritten as $u'(f(z))=f'(z)^{-1}$. Since the cost function is given by $z=f^{-1}(q)$, the marginal cost is equal to $f'(z)^{-1}$ and the equality of marginal cost and marginal utility is thus a necessary condition for a maximum.

Economically, the consumer will choose the output level at which the marginal utility of an extra unit of the output is exactly equal to the disutility incurred by giving up the necessary amounts of input to produce it. But the latter is nothing but the marginal cost. Hence the marginal utility is equal to the marginal cost.

　(c) This assertion is wrong. As the following figure shows, even if marginal cost and marginal utility are equal at an input level, there may be another input level at which the consumer attains higher utility:

![Figure 5.D.5(c)](../images/chapter5/fig5D5c-suboptimality.png)

*Figure 5.D.5(c)*

The reason for suboptimality is that the first-order necessary conditions are not sufficient when the production function exhibits increasing returns (which gives rise to nonconvexity of the feasible set).

**5.E.1**　By applying Hotelling's lemma (Proposition 5.C.1(vi)) twice, we get

$$y^*(p)=\nabla\pi^*(p)=\nabla\left(\sum_{j=1}^{J}\pi_j(p)\right)=\sum_{j=1}^{J}\nabla\pi_j(p)=\sum_{j=1}^{J}y_j(p).$$

**5.E.2**　This is just a matter of going through the proof of Proposition 5.E.1 and checking that convexity was never used. Its interpretation was given before the statement of the proposition (p. 148). It is a consequence of the very definition of the aggregate production set, that is, it is the sum of the J firms' production sets. It is thus independent of convexity or any other properties of the firms' production sets.

**5.E.3**　[First printing errata: We should assume that there is a $p^*\gg0$ and $y^*\in\sum_jY_j$ such that $p^*\cdot y^*\geq p^*\cdot y$ for every $y\in\sum_jY_j$. Otherwise, denoting the profit function of $\sum_jY_j$ by $\pi^*(\cdot)$, the set $\{y\in\mathbb{R}^L:p\cdot y\leq\pi^*(p)\ \text{for all}\ p\gg0\}$ may be empty, and all we can obtain is the equality between $\sum_jY_j$ and $\{y\in\mathbb{R}^L:p\cdot y\leq\pi^*(p)\ \text{for all}\ p\geq0\}$. This assumption is also necessary for the validity of Proposition 5.C.1(iii). In fact, its proof should go as follows:]

It is sufficient to prove that, for every $z\in\mathbb{R}^L\setminus Y$, there exist a $p\gg0$ such that $p\cdot z>\pi(p)$. Since $Y$ is closed and convex, the separating hyperplane theorem implies the existence of such a nonzero vector $p$. The free disposal property implies that $p$ must actually be nonnegative. If it is not strictly positive, then take the convex combination $(1-\varepsilon)p+\varepsilon p^*$ with a sufficiently small $\varepsilon>0$. Then it is strictly positive, and satisfies $((1-\varepsilon)p+\varepsilon p^*)\cdot z>\pi((1-\varepsilon)p+\varepsilon p^*)$ by the upper semicontinuity of $\pi(\cdot)$, which is implied by its convexity.] Since each $Y_j$ is convex and satisfies the free disposal property, $\sum_jY_j$ is also convex and satisfies the free disposal property. Since it is also assumed to be closed, Proposition 5.C.1(iii) implies that

$$\sum_jY_j=\{y\in\mathbb{R}^L:p\cdot y\leq\pi^*(p)\ \text{for all}\ p\gg0\}.$$

But here, by Proposition 5.E.1, $\pi^*(p)=\sum_j\pi_j(p)$ and hence

$$\sum_jY_j=\{y\in\mathbb{R}^L:p\cdot y\leq\sum_j\pi_j(p)\ \text{for all}\ p\gg0\}.$$

**5.E.4**　(a) Denote by $y_z(w)\subset\mathbb{R}^3$ the set of the supplies of the technology with characteristics $z=(z_1,z_2)$ at input prices $w=(w_1,w_2)$, then

$$y_z(w)=\begin{cases}\{(-z_1,-z_2,1)\}&\text{if }w_1z_1+w_2z_2<1,\\\{(-z_1,-z_2)\alpha:\alpha\in[0,1]\}&\text{if }w_1z_1+w_2z_2=1,\\\{0\}&\text{if }w_1z_1+w_2z_2>1.\end{cases}$$

The area of the characteristics $z$ for which the output may be one is depicted in the following picture.

![Figure 5.E.4](../images/chapter5/fig5E4-technology-area.png)

*Figure 5.E.4*

　(b) [First printing errata: The phrase "More generally" should be deleted.]

Denote the profit of the technology with characteristics $z=(z_1,z_2)$ at input prices $w=(w_1,w_2)$ by $\pi_z(w)$, then

$$\pi_z(w)=\begin{cases}1-w_1z_1-w_2z_2&\text{if }w_1z_1+w_2z_2\leq1,\\0&\text{if }w_1z_1+w_2z_2>1.\end{cases}$$

Thus, the aggregate (or, properly, average) profit is calculated by taking the integral of $1-w_1z_1-w_2z_2$ over the area $\{z\in[0,10]\times[0,10]:w_1z_1+w_2z_2\leq1\}$, which is depicted in the same figure. Thus the aggregate profit is

$$\pi(w)=\int_0^{1/w_1}\int_0^{(1-w_1z_1)/w_2}(1-w_1z_1-w_2z_2)\,dz_2\,dz_1=\frac{1}{600w_1w_2}.$$

　(c) The aggregate input demand can also be obtained by integrating the input demands of the individual firms, but the following point is noteworthy: If a firm has characteristic $z=(z_1,z_2)$ with $w_1z_1+w_2z_2=1$, then it has multiple input demands at input prices $w=(w_1,w_2)$. But those firms constitute only a negligible portion in the whole population. Hence it is harmless to assume that such a firm has input demand $z=(z_1,z_2)$ (in absolute values). Hence the aggregate demands are

$$\int_0^{1/w_1}\int_0^{(1-w_1z_1)/w_2}z_1\frac{1}{100}\,dz_2\,dz_1=\frac{1}{600w_1w_2^2},$$

$$\int_0^{1/w_1}\int_0^{(1-w_1z_1)/w_2}z_2\frac{1}{100}\,dz_2\,dz_1=\frac{1}{600w_1^2w_2}.$$

It is easy to check that these aggregate input demand functions can also be obtained by applying Hotelling's lemma to the aggregate profit function, which was obtained in (b).

　(d) We need to find an aggregate production function whose input demand function is the same as the aggregate input demand function in (c). Denote such a production function by $f(\cdot)$, then the first order-conditions for profit maximization are $\partial f(z_1,z_2)/\partial z_1=w_1$ and $\partial f(z_1,z_2)/\partial z_2=w_2$. These expressions, when evaluated at the inputs demanded, must hold for all $w$. Thus

$$\frac{\partial f}{\partial z_1}\left(\frac{1}{600w_1^2w_2},\frac{1}{600w_1w_2^2}\right)=w_1,\quad\frac{\partial f}{\partial z_2}\left(\frac{1}{600w_1^2w_2},\frac{1}{600w_1w_2^2}\right)=w_2.$$

Let

$$z_1=\frac{1}{600w_1^2w_2},\quad z_2=\frac{1}{600w_1w_2^2},$$

then

$$w_1=\left(\frac{z_2}{600z_1^2}\right)^{1/3},\quad w_2=\left(\frac{z_1}{600z_2^2}\right)^{1/3}.$$

Thus

$$\frac{\partial f}{\partial z_1}(z_1,z_2)=\left(\frac{z_2}{600z_1^2}\right)^{1/3},\quad\frac{\partial f}{\partial z_2}(z_1,z_2)=\left(\frac{z_1}{600z_2^2}\right)^{1/3}.$$

Therefore, $f(z_1,z_2)=3(z_1z_2/600)^{1/3}$. The aggregate production function is a Cobb-Douglas one exhibiting decreasing returns to scale.

**5.E.5**　(a) Plant $j$'s marginal cost is $MC_j(q_j)=\alpha+2\beta_jq_j$. Since $\beta_j>0$ for every $j$, the first-order necessary and sufficient conditions for cost minimization are that $\sum_jq_j=q$ and $MC_j(q_j)=MC_{j'}(q_{j'})$ for all $j$ and $j'$. From these, we obtain

$$q_j=(q/\beta_j)/\left(\sum_h 1/\beta_h\right).$$

　(b)(c) In both cases, it is cost-minimizing to concentrate on plants with the smallest $\beta_j<0$, because the average cost is decreasing at the highest rate at such plants.

**5.F.1**　The production plan $y$ in Figure 5.F.1(b) is not efficient but it maximizes profit for $p=(0,1)$.

**5.G.1**　Throughout the answer, we fix the price of the input at one and denote the price of the output by $p$. Suppose that there are $I$ consumer-owners, indexed by $i=1,\ldots,I$. Denote their shares by $\theta_i>0$. Of course, $\sum_i\theta_i=1$. Since they have quasilinear utility functions, by Exercise 3.D.4(b), their indirect utility functions can be written as $v_i(p,w_i)=w_i+\phi_i(p)$. Note that the demand function $x_i(\cdot)$ for the output of consumer $i$ does not depend on the wealth and satisfies $x_i(p)=-\phi_i'(p)$ by Roy's identity.

　(a) When the input is $z$, the utility level of consumer $i$ is

$$\theta_i(p(z)f(z)-z)+\phi_i(p(z)).$$

(Here we are assuming that the consumers have no source of wealth other than their shareholdings. But this does not affect our results below, because their demands for the output does not depend on their wealth levels). Thus, if an input level $z$ maximizes his utility level, then it satisfies the following first-order condition:

$$\theta_i(p'(z)f(z)+p(z)f'(z)-1)+\phi_i'(p(z))p'(z)=0.$$

If an input level $z$ is unanimously agreed, then this first-order condition must be satisfied at some $z$ for all $i$. By taking the summation of the condition over $i$ and using $x_i(p(z))=-\phi_i'(p(z))$, we obtain

$$(p'(z)f(z)+p(z)f'(z)-1)-\sum_i x_i(p(z))p'(z)=0.$$

But, since $f(z)=\sum_i x_i(p(z))$, this implies $p(z)f'(z)-1=0$. Plugging this into the first-order condition, we obtain

$$\theta_i p'(z)f(z)-x_i(p(z))p'(z)=0.$$

Thus $\theta_i=x_i(p(z))/f(z)$.

　(b) We know from (a) that, if ownership share are identical, then, in order for consumer-owners to unanimously agree on a production plan, it is necessary that they all consume the same amount of the output. But if their tastes are different for the output, then their consumption levels will be different. Hence they will instruct managers to carry out different output levels.

　(c) If preferences and ownership shares are identical, then the first-order conditions are also identical and hence the consumer-owners unanimously agree on an input level. We showed in (a) that, a necessary condition for the unanimous agreement is that $p(z)=1/f'(z)$. The right-hand side is the inverse of the marginal return, and hence equal to the marginal. This is nothing but profit maximization with respect to input, when the output price p(z) is taken as given.

**5.AA.1**　From the unit isoquant,

$$z(w,1)=\begin{cases}(2,1)&\text{if }w_1<w_2,\\\{\lambda(2,1)+(1-\lambda)(1,2)\in\mathbb{R}:\lambda\in[0,1]\}&\text{if }w_1=w_2,\\(1,2)&\text{if }w_1>w_2.\end{cases}$$

Thus

$$c(w,1)=\begin{cases}2w_1+w_2&\text{if }w_1\leq w_2,\\w_1+2w_2&\text{if }w_1>w_2.\end{cases}$$

This is differentiable at $w=(w_1,w_2)$ if and only if $w_1\neq w_2$. Moreover, $\nabla c(w,1)=z(w,1)$ at $w=(w_1,w_2)$ with $w_1\neq w_2$.

**5.AA.2**　(a) We shall first prove that if $\beta\in\mathbb{R}^{L-1}$, $(I-A)\beta\geq 0$, and $(I-A)\beta\neq 0$, then $b\cdot\beta>0$, and that if $\beta\in\mathbb{R}^{L-1}$ and $(I-A)\beta=0$, then $b\cdot\beta=0$. In fact, in the proof of Proposition 5.AA.1, we showed that since $A$ is productive, the inverse matrix $(I-A)^{-1}$ exists and all its entries are nonnegative. Thus, if $\beta\in\mathbb{R}^{L-1}$, $(I-A)\beta\geq 0$, and $(I-A)\beta\neq 0$, then $\beta=(I-A)^{-1}((I-A)\beta)\geq 0$ and $\beta\neq 0$. Since $b\gg 0$, this implies $b\cdot\beta>0$. If $\beta\in\mathbb{R}^{L-1}$ and $(I-A)\beta=0$, then $\beta=0$ and hence $b\cdot\beta=0$.

　To derive efficiency from the above result, let $\alpha\in\mathbb{R}_+^{L-1}$ and $\alpha'\in\mathbb{R}_+^{L-1}$. If $(I-A)\alpha\geq(I-A)\alpha'$ and $(I-A)\alpha\neq(I-A)\alpha'$, then $(I-A)(\alpha-\alpha')\geq 0$ and $(I-A)(\alpha-\alpha')\neq 0$. Hence $b\cdot(\alpha-\alpha')>0$, or $b\cdot\alpha>b\cdot\alpha'$. If $(I-A)\alpha=(I-A)\alpha'$, then $(I-A)(\alpha-\alpha')=0$. Hence $b\cdot(\alpha-\alpha')=0$, or $b\cdot\alpha=b\cdot\alpha'$. In any case, it is impossible that $\begin{bmatrix}I-A\\-b\end{bmatrix}\alpha\geq\begin{bmatrix}I-A\\-b\end{bmatrix}\alpha'$ and $\begin{bmatrix}I-A\\-b\end{bmatrix}\alpha\neq\begin{bmatrix}I-A\\-b\end{bmatrix}\alpha'$. Efficiency is thus established.

　(b) By (a) and Proposition 5.F.2, any production plan with $\alpha\gg 0$ is profit-maximizing at some price vector. To establish its uniqueness, let $p\in\mathbb{R}_+^{L-1}$ be a supporting price vector. By $\alpha\gg 0$ and the zero-profit condition for activities being actually used, we must have $p\cdot(I-A)=b$, that is, $p=((I-A)^{-1})^T b$ (where $b$ is now a column vector). This implies the uniqueness and the strict positivity of $p$, because all entries of $(I-A)^{-1}$ are nonnegative, all its diagonal entries of are positive, and $b\gg 0$.

　(c) For each $\ell$, denote by $e_\ell$ the vector in $\mathbb{R}^{L-1}$ whose $\ell$th component is one and the other components are zero. As we saw in the remark following Proposition 5.AA.1, the total amounts of the producible goods necessary to realize a net output vector $e_\ell\in\mathbb{R}_+^{L-1}$ is equal to $(\sum_{n=0}^\infty A^n)e_\ell=(I-A)^{-1}e_\ell$. Hence the total amount of labor embodied in these necessary amounts of the producible goods equals $b\cdot(\sum_{n=0}^\infty A^n)e_\ell=b\cdot(I-A)^{-1}e_\ell=p_\ell$. Thus the price (row) vector $p=b\cdot(I-A)^{-1}$ can be interpreted as the amounts of primary factor directly or indirectly embodied in the production of one unit of each producible good.

　(d) Let $\begin{bmatrix}I-A'\\-b'\end{bmatrix}\in\mathbb{R}^{L\times(L-1)}$ be any alternative choice of activities that is productive. By the productivity, the inverse matrices $(I-A)^{-1}$ and $(I-A')^{-1}$ exist and are nonnegative. So denote them by $C=[c_1\ldots c_{L-1}]$ and $C'=[c'_1\ldots c'_{L-1}]$, where the $c_\ell$ and $c'_\ell$ ($\ell=1,\ldots,L-1$) are $(L-1)$-dimensional column vectors. Then $(I-A)c_\ell=e_\ell$ and $(I-A')c'_\ell=e_\ell$. Now, for each $\varepsilon>0$, define $d_\ell(\varepsilon)=c_\ell+\varepsilon(\sum_{k\neq\ell}c_k)$ and $d'_\ell(\varepsilon)=c'_\ell+\varepsilon(\sum_{k\neq\ell}c'_k)$. Then $d_\ell(\varepsilon)\to c_\ell$ and $d'_\ell(\varepsilon)\to c'_\ell$ as $\varepsilon\to 0$. Moreover, $d_\ell(\varepsilon)\gg 0$, $d'_\ell(\varepsilon)\gg 0$, and

$$(I-A)d_\ell(\varepsilon)=(I-A')d'_\ell(\varepsilon)=e_\ell+\varepsilon(\sum_{k\neq\ell}e_k)\gg 0.$$

　By (a), $\begin{bmatrix}I-A\\-b\end{bmatrix}d_\ell(\varepsilon)$ is efficient. By this strict positivity and the assumption that the activities $\begin{bmatrix}I-A\\-b\end{bmatrix}$ have been singled out by the nonsubstitution theorem, we must have $b\cdot d_\ell(\varepsilon)\leq b'\cdot d'_\ell(\varepsilon)$. Taking the limit as $\varepsilon\to 0$, we obtain $b\cdot c_\ell\leq b'\cdot c'_\ell$. Thus $b\cdot(I-A)^{-1}\leq b'\cdot(I-A')^{-1}$. The assertion now follows from (c).

**5.AA.3**　(a) Denote the activity levels by $\alpha_1$ and $\alpha_2$. The resource constraint for labor is $\alpha_1+2\alpha_2=10$, or $\alpha_1/10+\alpha_2/5=1$. Since the production level is given by

$$\begin{bmatrix}10&-5\\-5&5\end{bmatrix}\begin{bmatrix}\alpha_1/10\\\alpha_2/5\end{bmatrix},$$

the production possibility frontier is as follows:

![Figure 5.AA.3(a)](../images/chapter5/fig5AA3a-ppf-locus.png)

*Figure 5.AA.3(a)*

　(b) By Exercise 5.AA.2(c), the equilibrium price vector is $b\cdot(I-A)^{-1}=(4,6)$.

　(c) The amount of labor embodied in each commodity equals its price, as shown in Exercise 5.AA.2(c).

　(d) The locus of amounts of good 1 and labor necessary to produce one unit of good 2 is equal to

$$\{\lambda(1,2)+(1-\lambda)(1/2,\beta):\lambda\in[0,1]\}-\mathbb{R}_+^2,$$

assuming free disposal. It is represented in the following figure:

![Figure 5.AA.3(d)](../images/chapter5/fig5AA3d-technique-locus.png)

*Figure 5.AA.3(d)*

　(e) In the context of (d), the nonsubstitution theorem says that it is possible to choose one of the two techniques to produce good 2 (or a combination of the two with a fixed proportion) in such a way that any efficient production plan with positive net outputs of the two producible goods can be attained by using the technique chosen for good 2.

　We could determine which of the two techniques (or their mixtures) is efficient by actually plotting the frontier of the feasible output combinations from one unit of labor. In the following, however, we shall identify an efficient technique based on Exercise 5.AA.2(d). So let

$$A'=\begin{bmatrix}0&1/2\\1/2&0\end{bmatrix},\quad b'=\begin{bmatrix}1\\\beta\end{bmatrix}.$$

　For each $\lambda\in[0,1]$, define $A(\lambda)=(1-\lambda)A+\lambda A'$, $b(\lambda)=(1-\lambda)b+\lambda b'$, and $p(\lambda)=b(\lambda)\cdot(I-A(\lambda))^{-1}$ (where $p(\lambda)$ is a row vector). According to Exercise 5.AA.2(d), if $\lambda^*\in[0,1]$ and the convex combination of the first and the second technique with weight $1-\lambda^*$ and $\lambda^*$ is efficient, then $p(\lambda)\geq p(\lambda^*)$ for every $\lambda\in[0,1]$. Hence the switch of efficient techniques occurs precisely when the value of $\lambda^*$ switches as $\beta$ varies. We shall now find a value of $\beta$ at which the value of $\lambda^*$ switches.

　Just as in (b), we can calculate

$$p(\lambda)=\frac{2}{\lambda+2}\begin{bmatrix}(\beta-2)\lambda+4\\(2\beta-5)\lambda+6\end{bmatrix},\quad Dp(\lambda)=\frac{2\beta-8}{(\lambda+2)^2}\begin{bmatrix}1\\2\end{bmatrix}.$$

　Hence: if $\beta<4$, then $\lambda^*=0$; if $\beta>4$, then $\lambda^*=1$; and if $\beta=4$, then $\lambda^*$ can be any value in $[0,1]$. Thus the switching occurs at $\beta=4$. More precisely: if $\beta<4$, then it is efficient to continue using the first technique; if $\beta>4$, then it is efficient to switch to the second technique; and if $\beta=4$, every mixture of the two technique is efficient.

**5.AA.4**　(a) Since $y_2=3a_1+a_4$, $y_3=3(a_2+a_3+a_4)$, and $y_4=4(a_2+a_3)$, these three vectors are in the production set. But $y_1$ and $y_5$ are not. To see this, suppose that $y_1\leq\sum_j\alpha_j a_j$ with $\alpha_j\geq 0$. According to good 2, $\alpha_1=\alpha_2=0$. By $\alpha_2=0$, according to good 3, $\alpha_3=0$. But there is no $\alpha_4\geq 0$ for which $y_1\leq\alpha_4 a_4$. Suppose next that $y_5\leq\sum_j\alpha_j a_j$ with $\alpha_j\geq 0$. According to good 1, $\alpha_1=\alpha_4=0$. By $\alpha_4=0$, according to good 4, $\alpha_3=0$. But there is no $\alpha_2\geq 0$ for which $y_5\leq\alpha_2 a_2$.

　(b) If $p=(1,3,3,2)$, then $p\cdot a_j\leq 0$ for all $j$ and $p\cdot y=0$. Hence $y$ maximizes profit at $p$. By Proposition 5.F.1, $y$ is efficient.

　(c) Since $y=a_1$, $y$ is feasible. But, since $a_2+a_3+a_4=(2,-1,0,0)$ is feasible, $y$ cannot be efficient. (Note that $a_2+a_3+a_4$ represents a round-about production of good 1 out of good 2.)

**5.AA.5**　[First printing errata: The last elementary activity $a_8=(-2,-4,5,2)$ should be $a_3=(-2,-4,5,-2)$.]

　(a) The set $Y$ is defined as $\{\sum_m\alpha_m a_m\in\mathbb{R}^4:\alpha_m\geq 0$ for each $m\}$. Let $\lambda\in[0,1]$, $y=\sum_m\alpha_m a_m\in Y$, and $y'=\sum_m\alpha'_m a_m\in Y$. Then

$$\lambda y+(1-\lambda)y'=\sum_m(\lambda\alpha_m+(1-\lambda)\alpha'_m)a_m.$$

　Since $\lambda\alpha_m+(1-\lambda)\alpha'_m\geq 0$ for every $m$, $\lambda y+(1-\lambda)y'\in Y$. Thus $Y$ is convex.

　(b) Since all the activities use commodities 1 and 2 as an input, in order to produce any commodity in positive quantity, it is necessary to use commodities 1 and 2 as an inputs. The no-free-lunch property thus follows.

　(c) Note that it is impossible to dispose of one of commodities 3 and 4 without increasing the output of the other, and that it is impossible to dispose of any one of commodities 1 and 2 without disposing the other. Hence $Y$ does not satisfy the free-disposal property and it is necessary to add the four disposal activities to the given elementary activities in order for the free-disposal property to be satisfied.

　(d) Note that $3a_1\geq a_5$, $3a_1\neq a_5$, $a_2\geq a_4$, $a_2\neq a_4$, $2a_3\geq a_8$, $2a_3\neq a_8$, $a_7\geq 2a_6$, and $a_7\neq 2a_6$. Hence $a_5$, $a_4$, $a_8$ and $a_6$ are not efficient.

　(e) We can check that $(4/3)a_3+(5/24)a_7\geq a_1$, $(4/3)a_3+(5/24)a_7=a_1$, $a_3+(1/2)a_7\geq a_2$, and $a_3+(1/2)a_7\neq a_2$. Hence $a_1$ and $a_2$ are not efficient.

　(f) We shall prove that the set of the efficient production vectors is equal to $\{\alpha_3 a_3+\alpha_7 a_7:\alpha_3\geq 0,\alpha_7\geq 0\}$. We have shown that every efficient production vector belongs to this set. Conversely, we can check that the production vectors in this set cannot be dominated by each other. Hence they are all efficient and the set of the efficient production vectors is equal to $\{\alpha_3 a_3+\alpha_7 a_7:\alpha_3\geq 0,\alpha_7\geq 0\}$.

　(g) Since $\alpha_3 a_3+\alpha_7 a_7=(-\alpha_3-8\alpha_7,-2\alpha_3-5\alpha_7,3\alpha_3,-\alpha_3+10\alpha_7)$, the problem of maximizing the net production of the third commodity is as follows:

$$\mathrm{Max}_{(\alpha_3,\alpha_7)}\ 3\alpha_3$$

$$\begin{aligned}\text{s.t. }&\alpha_3+8\alpha_7\leq 480,\\&2\alpha_3+5\alpha_7\leq 300,\\&\alpha_3-10\alpha_7\leq 0,\\&\alpha_3\geq 0,\\&\alpha_7\geq 0.\end{aligned}$$

　(h) The feasible set is shaded in the $(\alpha_3,\alpha_7)$-space below.

![Figure 5.AA.5(h)](../images/chapter5/fig5AA5h-feasible-set.png)

*Figure 5.AA.5(h)*

　The solution to this problem satisfies $2\alpha_3+5\alpha_7=300$, $\alpha_3=10\alpha_7$. Thus $(\alpha_3,\alpha_7)=(120,12)$.
