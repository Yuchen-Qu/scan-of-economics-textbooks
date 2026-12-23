---
title: "Chapter 2 Solutions: Consumer Choice"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "10-22"
printed_pages: "2-1—2-12"
transcribed: "2026-12-01"
---

# Chapter 2　Consumer Choice

**2.D.1**　Let $p_2$ be the price of the consumption good in period 2, measured in units of the consumption good in period 1. Let $x_1$, $x_2$ be the consumption levels in periods 1 and 2, respectively. Then his lifetime Walrasian budget set is equal to $\{x \in \mathbb{R}^2_+: x_1 + p_2 x_2 \leq w\}$.

**2.D.2**　$\{(x, h) \in \mathbb{R}^2_+: h \leq 24,\ p x + h \leq 24\}$.

**2.D.3**　(a) No. In fact, the budget set consists of the two points, each of which is the intersection of the budget line and an axis.

　(b) Let $x \in B_{p,w}$, $x' \in B_{p,w}$, and $\lambda \in [0,1]$. Write $x'' = \lambda x + (1 - \lambda)x'$. Since $X$ is convex, $x'' \in X$. Moreover, $p \cdot x'' = \lambda(p \cdot x) + (1 - \lambda)(p \cdot x') \leq \lambda w + (1 - \lambda)w = w$. Thus $x'' \in B_{p,w}$.

**2.D.4**　It follows from a direct calculation that consumption level $M$ can be attained by $(8 + (M - 8s)/s')$ hours of labor. It follows from the definition that $(24, 0)$ and $(16 - (M - 8s)/s', M)$ are in the budget set. But their convex combination of these two consumption vectors with ratio

$$\left(\frac{\frac{M - 8s}{s'}}{8 + \frac{M - 8s}{s'}}, \frac{8}{8 + \frac{M - 8s}{s'}}\right)$$

is not in the budget set: the amount of leisure of this combination equals to 16 (so the labor is eight hours), but the amount of the consumption good is

$$M \frac{8}{8 + \frac{M - 8s}{s}} > M \frac{8}{8 + \frac{M - 8s}{s}} = M \frac{8}{M/s} = 8s.$$

**2.E.1**　The homogeneity can be checked as follows:

$$x_1(\alpha p, \alpha w) = \frac{\alpha p_2}{\alpha p_1 + \alpha p_2 + \alpha p_3}\frac{\alpha w}{\alpha p_1} = \frac{p_2}{p_1 + p_2 + p_3}\frac{w}{p_1} = x_1(p, w),$$

$$x_2(\alpha p, \alpha w) = \frac{\alpha p_3}{\alpha p_1 + \alpha p_2 + \alpha p_3}\frac{\alpha w}{\alpha p_2} = \frac{p_3}{p_1 + p_2 + p_3}\frac{w}{p_2} = x_2(p, w),$$

$$x_3(\alpha p, \alpha w) = \frac{\alpha p_1}{\alpha p_1 + \alpha p_2 + \alpha p_3}\frac{\alpha w}{\alpha p_3} = \frac{p_1}{p_1 + p_2 + p_3}\frac{w}{p_3} = x_3(p, w).$$

To see if the demand function satisfies Walras' law, note that

$$p \cdot x(p, w) = \frac{\beta p_1 + p_2 + p_3}{p_1 + p_2 + p_3} w.$$

Hence $p \cdot x(p, w) = w$ if and only if $\beta = 1$. Therefore the demand function satisfies Walras' law if and only if $\beta = 1$.

**2.E.2**　Multiply by $p_k/w$ both sides of (2.E.4), then we obtain

$$\sum_{\ell=1}^{L} (p_\ell x_\ell(p, w)/w)(\partial x_\ell(p, w)/\partial p_k)(p_k/x_\ell(p, w)) + p_k x_k(p, w)/w = 0.$$

Hence $\sum_{\ell=1}^{L} b_\ell(p, w)\varepsilon_{\ell k}(p, w) + b_k(p, w) = 0$.

By (2.E.6), $\sum_{\ell=1}^{L} (p_\ell x_\ell(p, w)/w)(\partial x_\ell(p, w)/\partial w)(w/x_\ell(p, w)) = 1$. Hence $\sum_{\ell=1}^{L} b_\ell(p, w)\varepsilon_{\ell w}(p, w) = 1$.

**2.E.3**　There are two ways to verify that $p \cdot D_p x(p, w) p = -w$.

　One way is to post-multiply (2.E.5) by $p$, then $p \cdot D_p x(p, w) p + w = 0$ by Walras' law.

　The other way is to pre-multiply (2.E.1) by $p^T$, then $p \cdot D_p x(p, w)p + p \cdot D_w x(p, w)w = 0$. By Proposition 2.E.3, this is equal to $p \cdot D_p x(p, w)p + w = 0$.

　An interpretation is that, when all prices are doubled, in order for the consumer to stay at the same consumption, it is necessary to increase his wealth by $w$.

**2.E.4**　By differentiating the equation $x(p, \alpha w) = \alpha x(p, w)$ with respect to $\alpha$ and evaluating at $\alpha = 1$, we obtain $w D_w x(p, w) = x(p, w)$. Hence $D_w x(p, w) = (1/w)x(p, w)$. Hence $\varepsilon_{\ell w} = (\partial x_\ell(p, w)/\partial w)(w/x_\ell(p, w)) = 1$. This means that an one-percent increase in wealth will increase the consumption level for all goods by one percent.

　Since $(1/w)x(p, w) = x(p, 1)$ by the homogeneity assumption, $D_w x(p, w)$ is a function of $p$ only. The assumption also implies that the wealth expansion path, $E_p = \{x(p, w): w > 0\}$, is a ray going through $x(p, 1)$.

**2.E.5**　Since $x(p, w)$ is homogeneous of degree one with respect to $w$, $x(p, \alpha w) = \alpha x(p, w)$ for every $\alpha > 0$. Thus $x_\ell(p, w) = x_\ell(p, 1)w$. Since $\partial x_\ell(p, 1)/\partial p_k = \partial \varphi_\ell(p)/\partial p_k = 0$ whenever $k \neq \ell$, $x_\ell(p, 1)$ is actually a function of $p_\ell$ alone. So we can write $x_\ell(p, w) = x_\ell(p_\ell)$. Since $x(p, w)$ is homogeneous of degree zero, $x_\ell(p_\ell)$ must be homogeneous of degree $-1$ (in $p_\ell$). Hence there exists $\alpha_\ell > 0$ such that $x_\ell(p_\ell) = \alpha_\ell/p_\ell$. By Walras' law, $\sum_\ell p_\ell(\alpha_\ell/p_\ell)w = w\sum_\ell \alpha_\ell = w$. We must thus have $\sum_\ell \alpha_\ell = 1$.

**2.E.6**　When $\alpha = 1$, Walras' law and homogeneity hold. Hence the conclusions of Propositions 2.E.1 - 2.E.3 hold.

**2.E.7**　By Walras' law,

$$x_2 = (w - p_1 x_1)/p_2 = w/p_2 - (p_1/p_2)(\alpha w/p_1) = (1 - \alpha)w/p_2.$$

This demand function is thus homogeneous of degree zero.

**2.E.8**　For the first part, note that

$$\ln x_\ell(p, w) = \ln x_\ell(\exp(\ln p_1), \ldots, \exp(\ln p_L), \exp(\ln w)),$$

Thus, by the chain rule,

$$\frac{d(\ln x_\ell(p, w))}{d(\ln p_k)} = \frac{\frac{\partial x_\ell}{\partial p_k}(p, w)\cdot\exp(\ln p_k)}{x_\ell(p, w)} = \frac{\frac{\partial x_\ell}{\partial p_k}(p, w)\cdot p_k}{x_\ell(p, w)} = \varepsilon_{\ell k}(p, w).$$

Similarly,

$$\frac{d(\ln x_\ell(p, w))}{d(\ln w)} = \frac{\frac{\partial x_\ell}{\partial w}(p, w)\cdot\exp(\ln w)}{x_\ell(p, w)} = \frac{\frac{\partial x_\ell}{\partial w}(p, w)w}{x_\ell(p, w)} = \varepsilon_{\ell w}(p, w).$$

Since $\alpha_1 = d(\ln x_\ell(p, w))/d(\ln p_1)$, $\alpha_2 = d(\ln x_\ell(p, w))/d(\ln p_2)$, and $\alpha_3 = d(\ln x_\ell(p, w))/d(\ln w)$, the assertion is established.

**2.F.1**　We proved in Exercise 1.C.2 that Definition 1.C.1 and the property in the exercise is equivalent. It is easy to see that the latter is equivalent to the following property: For every $B \in \mathcal{B}$ and $B' \in \mathcal{B}$, if $C(B) \cap B' \neq \emptyset$ and $B \cap C(B') = \emptyset$, then $C(B) \cap B' \subset C(B')$ and $B \cap C(B') \subset C(B)$. If $C(\cdot)$ is single-valued, then this property is equivalent to the following one: For every $B \in \mathcal{B}$ and $B' \in \mathcal{B}$, if $C(B) \subset B'$ and $B \subset C(B')$, then $C(B) = C(B')$. In the context of Walrasian demand functions, this can be restated as follows: For any $(p, w)$ and $(p', w')$, if $p\cdot x(p', w') \leq w$ and $p'\cdot x(p, w) \leq w'$, then $x(p, w) = x(p', w')$. But this is the contraposition of the property stated in Definition 2.F.1. Hence Definitions 1.C.1 and 2.F.1 are equivalent.

**2.F.2**　It is straightforward to check that the Weak Axiom holds. In fact, if $p^i\cdot x^j \leq 8$ and $i \neq j$, then $p^j\cdot x^i = 9$. Since $p^2\cdot x^1 = 8$, $x^2$ is revealed preferred to $x^1$. Similarly, since $p^1\cdot x^3 = 8$, $x^1$ is revealed preferred to $x^3$.

But, since $p^3\cdot x^2 = 8$, $x^3$ is revealed preferred to $x^2$.

**2.F.3**　[First printing errata: Add the sentence "Assume that the weak axiom is satisfied." in (b) and (c).] Denote the demand for good 2 in year 2 by $y$.

(a) His behavior violates the weak axiom if

$$100\cdot 120 + 100y \leq 100\cdot 100 + 100\cdot 100$$

and

$$100\cdot 100 + 80\cdot 100 \leq 100\cdot 120 + 80y.$$

That is, the Weak Axiom is violated if $y \in [75, 80]$.

(b) The bundle in year 1 is revealed preferred if

$$100\cdot 120 + 100y \leq 100\cdot 100 + 100\cdot 100$$

and

$$100\cdot 100 + 80\cdot 100 > 100\cdot 120 + 80y,$$

that is, $y < 75$.

(c) The bundle in year 2 is revealed preferred if

$$100\cdot 100 + 80\cdot 100 \leq 100\cdot 120 + 80y$$

and

$$100\cdot 120 + 100y > 100\cdot 100 + 100\cdot 100,$$

that is, $y > 80$.

(d) For any value of $y$, we have sufficient information to justify exactly one of (a), (b), and (c).

(e) We shall prove that if $y < 75$, then good 1 is an inferior good. So suppose that $y < 75$. Then

$$100\cdot 120 + 100y \leq 100\cdot 100 + 100\cdot 100$$

and

$$100\cdot 100 + 80\cdot 100 > 100\cdot 120 + 80y.$$

Hence the real wealth decreases from year 1 to 2. Also the relative price of good 1 increases. But the demand for good 2, $y$, decreases because $y < 75 < 100$. This means that the wealth effect on good 1 must be negative. Hence it is an inferior good.

(f) We shall prove that if $80 < y < 100$, then good 2 is an inferior good. So suppose that $80 < y < 100$. Then

$$100\cdot 100 + 80\cdot 100 \leq 100\cdot 120 + 80y$$

and

$$100\cdot 120 + 100y > 100\cdot 100 + 100\cdot 100.$$

Hence the real wealth increases from year 1 to 2. Also the relative price of good 2 decreases. But the demand for good 2, $y$, decreases because $y < 100$. This means that the wealth effect on good 2 must be negative. Hence it is an inferior good.

**2.F.4**　(a) If $L_Q < 1$, then $(p_0\cdot x_1)/(p_0\cdot x_0) < 1$ and hence $p_0\cdot x_1 < p_0\cdot x_0$. Thus the consumer has a revealed preference for $x_0$ over $x_1$.

(b) If $P_Q > 1$, then $(p_1\cdot x_1)/(p_1\cdot x_0) > 1$ and hence $p_1\cdot x_1 > p_1\cdot x_0$. Thus the consumer has a revealed preference for $x_1$ over $x_0$.

(c) If $p_2 = \lambda p_1$ and $w_2 = \lambda w_1$, and $x_1 = x_2$, then $E_Q = \lambda$. Hence, by taking $\lambda$ larger or smaller than one, we can make $E_Q$ larger or smaller than one. But this obviously does not have any revealed preference relationship.

**2.F.5**　We shall first prove the discrete version. By the homogeneity of degree one with respect to wealth, it is enough to show that

$$(p' - p)\cdot(x(p', 1) - x(p, 1)) \leq 0 \text{ for every } p \text{ and } p'.$$

Since

$$x(p', 1) - x(p, 1) = \frac{1}{p'\cdot x(p, 1)}(x(p', p'\cdot x(p, 1)) - x(p, 1))$$

$$+ \left(x\left(p, \frac{1}{p'\cdot x(p, 1)}\right) - x(p, 1)\right),$$

it is sufficient to show that

$$(p' - p)\cdot(x(p', p'\cdot x(p, 1)) - x(p, 1)) \leq 0,$$

and

$$(p' - p)\cdot\left(x\left(p, \frac{1}{p'\cdot x(p, 1)}\right) - x(p, 1)\right) \leq 0.$$

For the first inequality, note that

$$(p' - p)\cdot(x(p', p'\cdot x(p, 1)) - x(p, 1)) = -p\cdot x(p', p'\cdot x(p, 1)) + 1.$$

If $x(p', p'\cdot x(p, 1)) = x(p, 1)$, then the value is equal to zero. If $x(p', p'\cdot x(p, 1)) \neq x(p, 1)$, then the weak axiom implies that $p\cdot x(p', p'\cdot x(p, 1)) > 1$. Hence the above value is negative.

As for the second inequality,

$$(p' - p)\cdot\left(x\left(p, \frac{1}{p'\cdot x(p, 1)}\right) - x(p, 1)\right)$$

$$= p'\cdot x\left(p, \frac{1}{p'\cdot x(p, 1)}\right) - p'\cdot x(p, 1) - \frac{1}{p'\cdot x(p, 1)} + 1.$$

$$= 2 - \left(p'\cdot x(p, 1) + \frac{1}{p'\cdot x(p, 1)}\right)$$

$$\leq 2 - 2\sqrt{(p'\cdot x(p, 1))\left(\frac{1}{p'\cdot x(p, 1)}\right)}$$

$$= 2 - 2 = 0.$$

The infinitesimal version goes as follows. By differentiating $x(p, \alpha w) = \alpha x(p, w)$ with respect to $\alpha$ and evaluating at $\alpha = 1$, we obtain $D_w x(p, w)w = x(p, w)$. Hence

$$S(p, w) = D_p x(p, w) + D_w x(p, w)x(p, w)^{\mathrm{T}} = D_p x(p, w) + (1/w)x(p, w)x(p, w)^{\mathrm{T}}.$$

Thus

$$D_p x(p, w) = S(p, w) - (1/w)x(p, w)x(p, w)^{\mathrm{T}}.$$

By Proposition 2.F.2, $S(p, w)$ is negative semidefinite. Moreover, since $v\cdot(x(p, w)x(p, w)^{\mathrm{T}})v = -(v\cdot x(p, w))^2$, the matrix $-(1/w)x(p, w)x(p, w)^{\mathrm{T}}$ is also negative semidefinite. Thus $D_p x(p, w)$ is negative semidefinite.

**2.F.6**　Clearly the weak axiom implies that there exists $w > 0$ such that for every $p$, $p'$, and $w'$, if $p\cdot x(p', w') \leq w$ and $x(p', w') \neq x(p, w)$, then $p'\cdot x(p, w) > w$.

Conversely, suppose that such a $w > 0$ exists and that $p\cdot x(p', w') \leq w$ and $x(p', w') \neq x(p, w)$. Let $\alpha = w'/w$. Then $x(p', w') = x(p', \alpha w) = x(\alpha^{-1}p', w)$ by the homogeneity assumption, and $p\cdot x(\alpha^{-1}p', w) \leq w$ and $x(\alpha^{-1}p', w) \neq x(p, w)$. But this implies that $(\alpha^{-1}p')\cdot x(p, w) > w$, or, equivalently, $p'\cdot x(p, w) > \alpha w = w'$. Thus the weak axiom holds.

**2.F.7**　By Propositions 2.E.2 and 2.E.3,

$$p\cdot S(p, w) = p\cdot D_p x(p, w) + p\cdot D_w x(p, w)x(p, w)^{\mathrm{T}} = p\cdot D_p x(p, w) + x(p, w)^{\mathrm{T}} = 0$$

By Proposition 2.E.1 and Walras' law,

$$S(p, w)p = D_p x(p, w)p + D_w x(p, w)x(p, w)^{\mathrm{T}}p = D_p x(p, w)p + D_w x(p, w)w = 0.$$

**2.F.8**　$$\hat{s}_{\ell k}(p, w) = \frac{p_k}{x_\ell(p, w)} s_{\ell k}(p, w)$$

$$= \frac{p_k}{x_\ell(p, w)}\frac{\partial x_\ell}{\partial p_k}(p, w) + \frac{p_k}{x_\ell(p, w)}\frac{\partial x_\ell}{\partial w}(p, w)x_k(p, w)$$

$$= \varepsilon_{\ell k}(p, w) + \frac{w}{x_\ell(p, w)}\frac{\partial x_\ell}{\partial w}(p, w)\frac{p_k x_k(p, w)}{w}$$

$$= \varepsilon_{\ell k}(p, w) + \varepsilon_{\ell w}(p, w)b_k(p, w).$$

**2.F.9**　(a) Since $x^{\mathrm{T}}A^{\mathrm{T}}x = (x^{\mathrm{T}}Ax)^{\mathrm{T}} = x^{\mathrm{T}}Ax$, a matrix $A$ is negative definite if and only if $x^{\mathrm{T}}Ax + x^{\mathrm{T}}A^{\mathrm{T}}x < 0$ for every $x \in \mathbb{R}^n\backslash\{0\}$. Since $x^{\mathrm{T}}Ax + x^{\mathrm{T}}A^{\mathrm{T}}x = x^{\mathrm{T}}(A + A^{\mathrm{T}})x$, this is equivalent to the negative definiteness of $A + A^{\mathrm{T}}$. Thus $A$ is negative definite if and only if so is $A + A^{\mathrm{T}}$. The case of negative definiteness can be proved similarly.

The following examples shows that the determinant condition is not sufficient for the nonsymmetric case. Let $A = \begin{bmatrix} -1 & 0 \\ 3 & -1 \end{bmatrix}$, then $A_{11} = -1$ and $A_{22} = 1$. But $(1, 1)\begin{bmatrix} -1 & 0 \\ 3 & -1 \end{bmatrix}\begin{bmatrix} 1 \\ 1 \end{bmatrix} = 1$. Hence $A$ is not negative semidefinite.

(b) Let $S(p, w)$ be a substitution matrix. By Proposition 2.F.3, $S(p, w)p = 0$ and hence $s_{12}(p, w) = (-p_1/p_2)s_{11}(p, w)$. Also $p\cdot S(p, w) = 0$ and hence $s_{21}(p, w) = (-p_1/p_2)s_{11}(p, w)$. Thus $s_{22}(p, w) = (p_1^2/p_2^2)s_{11}(p, w)$. Thus, for every $v = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix}$,

$$v\cdot S(p, w)v = s_{11}(p, w)\left(v_1^2 - (2p_1/p_2)v_1 v_2 + (p_1^2/p_2^2)v_2^2\right) \tag{*}$$

$$= s_{11}(p, w)\left(v_1 - (p_1/p_2)v_2\right)^2.$$

Now, suppose that $S(p, w)$ is negative semidefinite and of rank one. According to (*), the negative semidefiniteness implies that $s_{11}(p, w) \leq 0$. Being of rank one implies that $s_{11}(p, w) \neq 0$. Hence $s_{11}(p, w) < 0$. Thus $s_{22}(p, w) < 0$. Conversely, let $s_{11}(p, w) < 0$, then, by (*), $v\cdot S(p, w)v \leq 0$ for every $v$.

**2.F.10**　(a) If $p = (1, 1, 1)$ and $w = 1$, then, by a straightforward calculation, we obtain

$$S(p, w) = (1/3)\begin{bmatrix} -1 & 1 & 0 \\ 0 & -1 & 1 \\ 1 & 0 & -1 \end{bmatrix}.$$

Hence $S(p, w)$ is not symmetric. Note that

$$(v_1, v_2)\begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = -v_1^2 + v_1 v_2 - v_2^2 = -(v_1 - v_2/2)^2 - 3v_2^2/4.$$

Hence $\begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$ is negative definite. Thus, by Proposition 2.F.3 and Theorem M.D.4(iii), $S(p, w)$ is negative semidefinite.

(b) Let $p = (1, 1, \varepsilon)$ and $w = 1$. Let $\hat{S}(p, w)$ be the $2 \times 2$ submatrix of $S(p, w)$ obtained by deleting the last row and column. By a straightforward calculation, we obtain

$$\hat{S}(p, w) = (2 + \varepsilon)^{-2}\begin{bmatrix} -2 - \varepsilon & 1 + 2\varepsilon \\ 0 & -3\varepsilon \end{bmatrix}.$$

Thus,

$$(1, 4, 0)S(p, w)\begin{bmatrix} 1 \\ 4 \\ 0 \end{bmatrix} = (1, 4)\hat{S}(p, w)\begin{bmatrix} 1 \\ 4 \end{bmatrix} = (2 + \varepsilon)^{-2}(2 - 41\varepsilon) > 0,$$

if $\varepsilon > 0$ is sufficiently small. Then $S(p, w)$ is not negative semidefinite and hence the demand function in Exercise 2.E.1 does not satisfy the Weak Axiom.

**2.F.11**　By Proposition 2.F.3, $S(p, w)p = 0$ and hence $s_{12}(p, w) = (-p_1/p_2)s_{11}(p, w)$. Also $p\cdot S(p, w) = 0$ and hence $s_{21}(p, w) = (-p_1/p_2)s_{11}(p, w)$. (We saw this in the answer for Exercise 2.F.9 as well.) Thus $s_{12}(p, w) = s_{21}(p, w)$.

**2.F.12**　By applying Proposition 1.D.1 to the Walrasian choice structure, we know that $x(p, w)$ satisfies the weak axiom in the sense of Definition 1.C.1. By Exercise 2.F.1, this implies that $x(p, w)$ satisfies the weak axiom in the sense of Definition 2.F.1.

**2.F.13**　[First printing errata: In the last part of condition (*) of (b), the inequality $p\cdot x > w$ should be $p'\cdot x > w'$. Also, in the last part of (c), the relation $x' \in x(p, w)$ should be $x' \notin x(p, w)$.]

(a) We say that a Walrasian demand correspondence satisfies the weak axiom if the following condition is satisfied: For any $(p, w)$ and $(p', w')$, if $x \in x(p, w)$, $x' \in x(p', w')$, $p'\cdot x \leq w'$, and $p\cdot x' \leq w$, then $x' \in x(p, w)$. Or equivalently, for any $(p, w)$ and $(p', w')$, if $x \in x(p, w)$, $x' \in x(p', w')$, $p\cdot x' \leq w$, and $x' \notin x(p, w)$, then $p'\cdot x > w'$.

(b) If $x \in x(p, w)$, $x' \in x(p', w')$, and $p\cdot x' < w$, then $x' \notin x(p, w)$ by Walras' law. Thus $p'\cdot x > w'$.

(c) If $x \in x(p, w)$, $x' \in x(p', w')$, and $p'\cdot x = w'$, then $(p' - p)\cdot(x' - x) = w - p\cdot x'$. If, furthermore, $x' \in x(p, w)$, then Walras' law implies that $p\cdot x' = w$. Hence $(p' - p)\cdot(x' - x) = 0$. If, on the contrary, $x' \notin x(p, w)$, then the generalized weak axiom implies that $p'\cdot x > w$. Hence $(p' - p)\cdot(x' - x) < 0$.

(d) It can be shown in the same way as in the small-type discussion of the proof of Proposition 2.F.1 that, in order to verify the assertion, it is sufficient to show that the generalized weak axiom holds for all compensated price changes. So suppose that $x \in x(p, w)$, $x' \in x(p', w')$, $p'\cdot x = w'$, and $p\cdot x' \leq w$. Then $(p' - p)\cdot(x' - x) = w - p\cdot x' \geq 0$. Hence, by the generalized compensated law of Demand, we must have $(p' - p)\cdot(x' - x) = 0$ and $x' \in x(p, w)$.

**2.F.14**　Let $p \gg 0$, $w \geq 0$, and $\alpha > 0$. Since $p\cdot x(p, w) \leq w$ and $(\alpha p)\cdot x(\alpha p, \alpha w) \leq \alpha w$, we have $\alpha p\cdot x(p, w) \leq \alpha w$ and $p\cdot x(\alpha p, \alpha w) \leq w$. The weak axiom now implies that $x(p, w) = x(\alpha p, \alpha w)$.

**2.F.15**　Since $\partial x_\ell(p, w)/\partial w = 0$ for both $\ell = 1, 2$, we have $s_{\ell k}(p, w) = \partial x_\ell(p, w)/\partial p_k$ for both $\ell = 1, 2$ and $k = 1, 2$. Hence, let $\hat{S}(p, w)$ be the $2 \times 2$ submatrix of $S(p, w)$ obtained by deleting the last row and column, then $\hat{S}(p, w) = \begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$. This matrix is negative definite because

$$(v_1, v_2)\begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = -v_1^2 + v_1 v_2 - v_2^2 = -(v_1 - v_2/2)^2 - 3v_2^2/4.$$

(We saw this in the answer to Exercise 2.F.10(a).) Hence, by Theorem M.D.4(iii), $v\cdot S(p, w)v < 0$ for all $v$ not proportional to $p$. Since $\hat{S}(p, w)$ is not symmetric, $S(p, w)$ is not symmetric either.

**2.F.16**　(a) The homogeneity can be checked as follows:

$$x_1(\alpha p, \alpha w) = \alpha p_2/\alpha p_3 = p_2/p_3 = x_1(p, w),$$

$$x_2(\alpha p, \alpha w) = -\alpha p_1/\alpha p_3 = -p_1/p_3 = x_2(p, w),$$

$$x_3(\alpha p, \alpha w) = \alpha w/\alpha p_3 = w/p_3 = x_3(p, w).$$

As for Walras' law,

$$p_1 x_1(p, w) + p_2 x_2(p, w) + p_3 x_3(p, w) = (p_1 p_2 - p_2 p_1 + p_3 w)/p_3 = w.$$

(b) Let $p = (1, 2, 1)$, $w = 1$, $p' = (1, 1, 1)$, and $w' = 2$, then $x(p, w) = (2, -1, 1)$ and $x(p', w') = (1, -1, 2)$. Thus $p'\cdot x(p, w) = 2 = w'$ and $p\cdot x(p', w') = 1 = w$. Hence the Weak Axiom is violated.

(c) Denote by $\tilde{Dx}(p, w)$ the $2 \times 2$ submatrix of the Jacobian matrix $Dx(p, w)$ obtained by deleting the last row and column, then

$$\tilde{Dx}(p, w) = (1/p_3)\begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}.$$

Let $\hat{S}(p, w)$ be the $2 \times 2$ submatrix of $S(p, w)$ obtained by deleting the last row and column, then $\hat{S}(p, w) = \tilde{Dx}(p, w) = (1/p_3)\begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$, because $\partial x_1(p, w)/\partial w = \partial x_2(p, w)/\partial w = 0$. Note that $\hat{v}\cdot \hat{S}(p, w)\hat{v} = 0$ for every $\hat{v} \in \mathbb{R}^2$. Now let $v \in \mathbb{R}^3$. Note that $v = (v - (v_3/p_3)p) + (v_3/p_3)p$ and the third coordinate of $v - (v_3/p_3)p$ is equal to zero. So denote its first two coordinates by $\hat{v} \in \mathbb{R}^2$. Then, by Proposition 2.F.3, $v\cdot S(p, w)v = \hat{v}\cdot \hat{S}(p, w)\hat{v} = 0$.

**2.F.17**　(a) Yes. In fact, $x_k(\alpha p, \alpha w) = \alpha w/(\sum_\ell \alpha p_\ell) = w/(\sum_\ell p_\ell) = x_k(p, w)$.

(b) Yes. In fact, $p\cdot x(p, w) = \sum_k p_k x_k(p, w) = \sum_k p_k w/(\sum_\ell p_\ell) = w$.

(c) Suppose that $p'\cdot x(p, w) \leq w'$ and $p\cdot x(p', w') \leq w$. The first inequality implies that $(\sum_\ell p_\ell')w/(\sum_\ell p_\ell) \leq w'$, that is, $w/(\sum_\ell p_\ell) \leq w'/(\sum_\ell p_\ell')$. The second inequality implies similarly that $(\sum_\ell p_\ell)w'/(\sum_\ell p_\ell') \leq w$, that is, $w'/(\sum_\ell p_\ell') \leq w/(\sum_\ell p_\ell)$. Therefore $w/(\sum_\ell p_\ell) = w'/(\sum_\ell p_\ell')$. Hence $x(p, w) = x(p', w')$. Thus the weak axiom holds.

(d) By calcuiation, we obtain

$$D_p x(p, w) = (- w/(\sum_\ell p_\ell)^2)\begin{bmatrix} 1 & \ldots & 1 \\ \vdots & & \vdots \\ 1 & \ldots & 1 \end{bmatrix},$$

$$D_w x(p, w) = (1/\sum_\ell p_\ell)\begin{bmatrix} 1 \\ \vdots \\ 1 \end{bmatrix} = x(p, w).$$

Hence $S(p, w) = 0$. It is symmetric, negative semidefinite, but not negative definite.
