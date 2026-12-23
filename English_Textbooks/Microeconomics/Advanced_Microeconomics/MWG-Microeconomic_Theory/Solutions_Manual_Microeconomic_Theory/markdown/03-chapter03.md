---
title: "Chapter 3 Solutions: Classical Demand Theory"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "23-82"
printed_pages: "3-1—3-60"
transcribed: "2026-12-01"
---

# Chapter 3　Classical Demand Theory

**3.B.1**　(a) Assume that $\succcurlyeq$ is strongly monotone and $x \gg y$. Then $x \geq y$ and $x \neq y$. Hence $x \succ y$. Thus $\succcurlyeq$ is monotone.

　(b) Assume that $\succcurlyeq$ is monotone, $x \in X$, and $\varepsilon > 0$. Let $e = (1,\ldots,1) \in \mathbb{R}^L$ and $y = x + (\varepsilon / \sqrt{L})e$. Then $\|y - x\| \leq \varepsilon$ and $y \succ x$. Thus $\succcurlyeq$ is locally nonsatiated.

**3.B.2**　Suppose that $x \gg y$. Define $\varepsilon = \operatorname{Min}\{x_1 - y_1, \ldots, x_L - y_L\} > 0$, then, for every $z \in X$, if $\|y - z\| < \varepsilon$, then $x \gg z$. By the local nonsatiation, there exists $z^* \in X$ such that $\|y - z^*\| < \varepsilon$ and $z^* \succ y$. By $x \gg z^*$ and the weak monotonicity, $x \succcurlyeq z^*$. By Proposition 1.B.1(iii) (which is implied by the transitivity), $x \succ y$. Thus $\succcurlyeq$ is monotone.

**3.B.3**　Following is an example of a convex, locally nonsatiated preference relation that is not monotone in $\mathbb{R}^2_+$. For example, $x \gg y$ but $y \succ x$.

![Figure 3.B.3](../images/chapter3/fig3B3-convex-nonmonotone.png)

*Figure 3.B.3*

**3.C.1**　Let $\succcurlyeq$ be a lexicographic ordering. To prove the completeness, suppose that we do not have $x \succcurlyeq y$. Then "$y_1 \geq x_1$" and "$x_1 = y_1$ or $y_2 > x_2$". Hence either "$y_1 > x_1$" or "$y_1 \geq x_1$ and $y_2 > x_2$". Thus $y \succcurlyeq x$.

　To prove the transitivity, suppose that $x \succcurlyeq y$ and $y \succcurlyeq z$. Then $x_1 \geq y_1$ and $y_1 \geq z_1$. Hence $x_1 \geq z_1$. If $x_1 > z_1$, then $x \succcurlyeq z$. If $x_1 = z_1$, then $x_1 = y_1 = z_1$. Thus $x_2 \geq y_2$ and $y_2 \geq z_2$. Hence $x_2 \geq z_2$. Thus $x \succcurlyeq z$.

　To show that the strong monotonicity, suppose that $x \geq y$ and $y \neq x$. This implies either that $x_1 > y_1$ and $x_2 \geq y_2$, or that $x_1 = y_1$ and $x_2 > y_2$. In either case $x \succ y$.

　To show the strict convexity, suppose that $y \succcurlyeq x$, $z \succcurlyeq x$, $y \neq z$, and $\alpha \in (0,1)$. Without loss of generality, assume that $x \neq y$. By the definition of the lexicographic ordering, we have either "$y_1 > x_1$" or "$y_1 = x_1$ and $y_2 > x_2$". On the other hand, since $z \succcurlyeq x$, we have either "$z_1 > x_1$" or "$z_1 = x_1$ and $x_2 \geq y_2$". Hence, we have either "$\alpha y_1 + (1 - \alpha)z_1 > x_1$," or "$\alpha y_1 + (1 - \alpha)z_1 = x_1$ and $\alpha y_2 + (1 - \alpha)z_2 > x_2$." Thus $\alpha y + (1 - \alpha)z \succ x$.

**3.C.2**　Take a sequence of pairs $\{(x^n, y^n)\}_{n=1}^{\infty}$ such that $x^n \succcurlyeq y^n$ for all $n$, $x^n \to x$, and $y^n \to y$. Then $u(x^n) \geq u(y^n)$ for all $n$, and the continuity of $u(\cdot)$ implies that $u(x) \geq u(y)$. Hence $x \succcurlyeq y$. Thus $\succcurlyeq$ is continuous.

**3.C.3**　One way to prove the assertion is to assume that $\succcurlyeq$ is monotone and notice that the proof actually make use only of the closedness of upper and lower contour sets. Then the proposition is applicable to $\succcurlyeq$, implying that it has a continuous utility function. Thus, by Exercise 3.C.2, $\succcurlyeq$ is continuous.

　A mcre direct proof (without assuming monotonicity or using a utility function) goes as follows. Suppose that there exist two sequences $\{x^n\}$ and $\{y^n\}$ in $X$ such that $x^n \succcurlyeq y^n$ for every $n$, $x^n \to x \in X$, $y^n \to y \in X$, and $y \succ x$. Since $\{z: y \succ z\}$ is open, there exists a positive integer $N_1$ such that $y \succ x^n$ for every $n > N_1$. Since $\{z: z \succ x\}$ is open there exists a positive integer $N_2$ such that $y^n \succ x$ for every $n > N_2$. Conceivably, there are two cases on the sequence $\{y^n\}$:

　Case 1: There exists a positive integer $N_3$ such that $y^n \succcurlyeq y$ for every $n > N_3$.

　Case 2: There exists a subsequence $(y^{k(n)})$ such that $y \succ y^{k(n)}$ for every $n$.

　If Case 1 applies, then, by Proposition 1.B.1(iii), we have $y^n \succ x^n$ for every $n > \operatorname{Max}\{N_1, N_3\}$. This is a contradiction. If Case 2 applies, then there exists a positive integer $m$ such that $k(m) > N_2$. Since $\{z: z \succ y^{k(m)}\}$ is open, there exists a positive integer $N_4$ such that $y^n \succ y^{k(m)}$ for every $n > N_4$. By $x^n \succcurlyeq y^n$ and Proposition 1.B.1(iii), $x^n \succ y^{k(m)}$ for every $n > N_4$. Since $\{z: z \succcurlyeq y^{k(m)}\}$ is closed, $x \succcurlyeq y^{k(m)}$. But, since $k(m) > N_2$, this is a contradiction.

**3.C.4**　We provide two examples. The first one is simpler, but the second one satisfies monotonicity, which the first does not.

**Example 1.** Let $X = \mathbb{R}_{+}$ and define $u(\cdot): \mathbb{R}_{+} \to \mathbb{R}$ by letting $u(x) = 0$ for $x < 1$, $u(x) = 1$ for $x > 1$, and $u(1)$ be any number in $[0,1]$. Denote by $\succcurlyeq$ the preference relation represented by $u(\cdot)$. We shall now prove that $\succcurlyeq$ is not continuous. In fact, if $u(1) > 0$, then consider a sequence $\{x^n\}$ with $x^n = 1 - 1/n$ for every $n$. Although $x^n \sim 0$ for every $n$ and $x^n \to 1$, we have $1 \succ 0$. If $u(1) < 1$, then consider a a sequence $\{x^n\}$ with $x^n = 1 + 1/n$ for every $n$. Although $x^n \sim 2$ for every $n$ and $x^n \to 1$, we have $2 \succ 1$. Note that if $u(x) = 0$, then all lower contour sets are closed. If $u(1) = 1$, then all upper contour sets are closed.

**Example 2.** Take $X = \mathbb{R}^{2}_{+}$ and define a utility function $u(\cdot): \mathbb{R}^{2}_{+} \to \mathbb{R}$ by the following rule:

　Case 1. If $x_1 + x_2 \leq 2$ and $x \neq (1,1)$, then $u(x) = x_1 + x_2$.

　Case 2. If $\min(x_1, x_2) \geq 1$ and $x \neq (1,1)$, then $u(x) = \min(x_1, x_2) + 2$.

　Case 3. If $x_1 + x_2 > 2$, $\min(x_1, x_2) < 1$, and $x_1 > x_2$, then

　$u(x) = 3 - (1 - x_2)/(x_1 - 1)$.

　Case 4. If $x_1 + x_2 > 2$, $\min(x_1, x_2) < 1$, and $x_1 < x_2$, then

　$u(x) = 3 - (1 - x_1)/(x_2 - 1)$.

　Case 5. $u(1,1) \in [2,3]$.

　The indifference curves of the preference relation $\succcurlyeq$ represented by $u(\cdot)$ are described in the following picture:

![Figure 3.C.4](../images/chapter3/fig3C4-indifference-curves.png)

*Figure 3.C.4*

　It follows from this construction that $u(\cdot)$ is continuous at every $x \neq (1,1)$. The preference $\succcurlyeq$ is convex and monotone. But, whatever the choice of the value of $u(1,1)$ is, it cannot be continuous at $(1,1)$. In fact,

　$(1 - 1/n,\ 1 - 1/n) \to (1,1)$ and $(1 + 1/n,\ 1 + 1/n) \to (1,1)$ as $n \to \infty$, and

　$u(1 - 1/n,\ 1 - 1/n) = 2 - 2/n \to 2$;

　$u(1 + 1/n,\ 1 + 1/n) = 1 + 1/n + 2 \to 3$.

　Hence, if $2 < u(1,1)$, then $(2,0) \succcurlyeq (1 - 1/n,\ 1 - 1/n)$ but $(1,1) \succ (2,0)$; if $u(1,1) < 3$, then $(1 + 1/n,\ 1 + 1/n) \succcurlyeq (2,1)$ but $(2,1) \succ (1,1)$. If $u(1,1) = 3$, then all upper contour sets of $\succcurlyeq$ are closed; if $u(1,1) = 2$, then all lower contour sets of $\succcurlyeq$ are closed.

**3.C.5**　(a) Suppose first that $u(\cdot)$ is homogeneous of degree one and let $\alpha \geq 0$, $x \in \mathbb{R}^{L}_{+}$, $y \in \mathbb{R}^{L}_{+}$, and $x \sim y$. Then $u(x) = u(y)$ and hence $\alpha u(x) = \alpha u(y)$. By the homogeneity, $u(\alpha x) = u(\alpha y)$. Thus $\alpha x \sim \alpha y$.

　Suppose conversely that $\succcurlyeq$ is homothetic. We shall prove that the utility function constructed in the proof of Proposition 3.C.1 is homogeneous of degree one. Let $x \in \mathbb{R}^{L}_{+}$ and $\alpha > 0$, then $u(x)e \sim x$ and $u(\alpha x)e \sim \alpha x$. Since $\succcurlyeq$ is homothetic, $\alpha u(x)e \sim \alpha x$. By the transitivity of $\sim$ (Proposition 1.B.1(ii)), $u(\alpha x)e \sim \alpha u(x)e$. Thus $u(\alpha x) = \alpha u(x)$.

　(b) Suppose first that $\succcurlyeq$ is represented by a utility function of the form $u(x) = x_1 + \phi(x_2,\ldots,x_L)$. Let $\alpha \in \mathbb{R}$, $x \in \mathbb{R}^{L}_{+}$, $y \in \mathbb{R}^{L}_{+}$, and $x \sim y$. Then $u(x) = u(y)$ and hence $u(x) + \alpha = u(y) + \alpha$. By the functional form,

　$u(x) + \alpha = (\alpha + x_1) + \phi(x_2,\ldots,x_L) = u(x + \alpha e_1)$,

　$u(y) + \alpha = (\alpha + y_1) + \phi(y_2,\ldots,y_L) = u(y + \alpha e_1)$,

　where $e_1 = (1,0,\ldots,0) \in \mathbb{R}^{L}_{+}$. Hence $u(x + \alpha e_1) = u(y + \alpha e_1)$, or $x + \alpha e_1 \sim y + \alpha e_1$.

　Suppose conversely that $\succcurlyeq$ is quasilinear with respect to the first commodity. The idea of the proof of this direction is the same as in (a) or Proposition 3.C.1, in that we reduce comparison of commodity bundles on a line by fining out indifferent bundles and then assigning utility levels along the line. But this proof turns out to exhibit more intricacies, partly because it depends crucially on the connectedness of $\mathbb{R}^{L-1}_{+}$, which appears in $X = (-\infty, \infty) \times \mathbb{R}^{L-1}_{+}$. (Connectedness was mentioned in the first small-type discussion in the proof of Proposition 3.C.1.) The proof will be done in a series of steps. First, we show that comparison of bundles can be reduced to a line parallel to $e_1$. Then we show that the quasilinearity of $\succcurlyeq$ implies the given functional form.

　Let $\succcurlyeq$ be a quasilinear preference and a utility function $\tilde{u}(\cdot)$ represent $\succcurlyeq$. The existence of such a $\tilde{u}(\cdot)$ is guaranteed by Proposition 3.C.1, but, of course, it need not be of the quasilinear form. For each $\hat{x} \in \mathbb{R}^{L-1}_{+}$, define

　$I(\hat{x}) = \{u(x_1, \hat{x}) \in \mathbb{R}:\ x_1 \in \mathbb{R}\}$, then $I(\hat{x})$ is a nonempty open interval, by the continuity and the strong monotonicity of $\succcurlyeq$ along $e_1$.

　Step 1: For every $\hat{x} \in \mathbb{R}^{L-1}_{+}$ and $\hat{y} \in \mathbb{R}^{L-1}_{+}$, if $I(\hat{x}) \neq I(\hat{y})$, then $I(\hat{x}) \cap I(\hat{y}) = \varnothing$.

　Proof: Suppose that $I(\hat{x}) \neq I(\hat{y})$. Without loss of generality, we can assume that there exists $u \in I(\hat{x})$ such that $u \notin I(\hat{y})$. Then either $u \geq \sup I(\hat{y})$ or $u \leq \inf I(\hat{y})$. Suppose that $u \geq \sup I(\hat{y})$. (The other case can be treated simiiarly.) Then let $x_1^* \in \mathbb{R}$ satisfy $u = \tilde{u}(x_1^*, \hat{x})$, then, for every $y_1 \in \mathbb{R}$, $(x_1^*, \hat{x}) \succ (y_1, \hat{y})$. In particular, for every $x_1 \in \mathbb{R}$ and $y_1 \in \mathbb{R}$, $(x_1^*, \hat{x}) \succ (y_1 - x_1 + x_1^*, \hat{y})$. By the quasilinearity, this implies that $(x_1, \hat{x}) \succ (y_1, \hat{y})$. Thus $\tilde{u}(x_1, \hat{x}) > \tilde{u}(y_1, \hat{y})$. Hence $I(\hat{x}) \cap I(\hat{y}) = \varnothing$.

　For each $\hat{x} \in \mathbb{R}^{L-1}_{+}$, define $E(\hat{x}) = \{\hat{y} \in \mathbb{R}^{L-1}_{+}:\ I(\hat{x}) = I(\hat{y})\}$.

　Step 2: For every $\hat{x} \in \mathbb{R}^{L-1}_{+}$, $E(\hat{x})$ is open in $\mathbb{R}^{L-1}_{+}$.

　Proof: Let $\hat{x} \in \mathbb{R}^{L-1}_{+}$, $x_1 \in \mathbb{R}$, and $u = \tilde{u}(x_1, \hat{x}) \in I(\hat{x})$. Let $\varepsilon > 0$ satisfy $(u - \varepsilon,\ u + \varepsilon) \subset I(\hat{x})$. Since $\tilde{u}(\cdot)$ is continuous, there exists $\delta > 0$ such that if $\hat{y} \in \mathbb{R}^{L-1}_{+}$ and $\|\hat{x} - \hat{y}\| < \delta$, then $|\tilde{u}(x_1, \hat{x}) - \tilde{u}(x_1, \hat{y})| < \varepsilon$. Hence $I(\hat{x}) \cap I(\hat{y}) \supset (u - \varepsilon,\ u + \varepsilon) \cap I(\hat{y}) \neq \varnothing$. Thus, by Step 1, $I(\hat{x}) = I(\hat{y})$, or $\hat{y} \in E(\hat{x})$. Hence $\{\hat{y} \in \mathbb{R}^{L-1}_{+}:\ \|\hat{x} - \hat{y}\| < \delta\} \subset E(\hat{x})$. Thus $E(\hat{x})$ is open.

　Step 3: For every $\hat{x} \in \mathbb{R}^{L-1}_{+}$, $E(\hat{x}) = \mathbb{R}^{L-1}_{+}$.

　Proof: It is sufficient to show that for every $\hat{x} \in \mathbb{R}^{L-1}_{+}$ and $\hat{y} \in \mathbb{R}^{L-1}_{+}$, we have $E(\hat{x}) = E(\hat{y})$. Suppose not, then there exist $\hat{x} \in \mathbb{R}^{L-1}_{+}$ and $\hat{y} \in \mathbb{R}^{L-1}_{+}$ such that $E(\hat{x}) \neq E(\hat{y})$, then the complement $\mathbb{R}^{L-1}_{+}\setminus E(\hat{x})$ is nonempty. By Step 1, $\mathbb{R}^{L-1}_{+}\setminus E(\hat{x})$ is equal to the union of those $E(\hat{y})$ for which $\hat{y} \in \mathbb{R}^{L-1}_{+}\setminus E(\hat{x})$. By Step 2, this implies that $\mathbb{R}^{L-1}_{+}\setminus E(\hat{x})$ is open. Hence we have obtained a partition $\{E(\hat{x}), \mathbb{R}^{L-1}_{+}\setminus E(\hat{x})\}$ of $\mathbb{R}^{L-1}_{+}$, both of whose elements are nonempty and open. This contradicts the connectedness of $\mathbb{R}^{L-1}_{+}$. Hence $E(\hat{x}) = E(\hat{y})$ for every $\hat{x} \in \mathbb{R}^{L-1}_{+}$ and $\hat{y} \in \mathbb{R}^{L-1}_{+}$.

　By Step 3, $I(\hat{x}) = I(0)$ for every $\hat{x} \in \mathbb{R}^{L-1}_{+}$. Thus for every $\hat{x} \in \mathbb{R}^{L-1}_{+}$, there exists a unique $\alpha \in \mathbb{R}$ such that $\alpha e_1 \sim (0,\hat{x})$. Define $\phi: \mathbb{R}^{L-1}_{+} \to \mathbb{R}$ by $\phi(\hat{x})e_1 \sim (0,\hat{x})$ for every $\hat{x} \in \mathbb{R}^{L-1}_{+}$. Define $u: X \to \mathbb{R}$ by $u(x) = x_1 + \phi(x_2,\ldots,x_L)$ for every $x \in X$.

　Step 4: The function $u(\cdot)$ represents $\succcurlyeq$.

　Proof: Suppose that $x \in X$, $y \in X$, and $x \succcurlyeq y$. By the quasilinearity, this is equivalent to $(x_1 - y_1,\ x_2,\ldots,\ x_L) \succcurlyeq (0,y_2,\ldots,y_L)$. By the definition of $\phi(\cdot)$, this is equivalent to $(x_1 - y_1,\ x_2,\ldots,\ x_L) \succcurlyeq \phi(y_2,\ldots,y_L)e_1$. Again by the quasilinearity, this is equivalent to

　$(0,x_2,\ldots,x_L) \succcurlyeq (\phi(y_2,\ldots,y_L) + y_1 - x_1)e_1$.

　Again by the definition of $\phi(\cdot)$, this is equivalent to

　$\phi(x_2,\ldots,x_L)e_1 \succcurlyeq (\phi(y_2,\ldots,y_L) + y_1 - x_1)e_1$.

　Hence $\phi(x_2,\ldots,x_L) \geq \phi(y_2,\ldots,y_L) + y_1 - x_1$, that is, $u(x) \geq u(y)$.

　These properties of $u(\cdot)$ are cardinal, because they are not preserved under some monotone transformation, such as $f(u(x)) = u(x)^3$.

**3.C.6**　(a) For $\rho = 1$, we have $u(x) = \alpha_1 x_1 + \alpha_2 x_2$. Thus the indifference curves are linear.

　(b) Since every monotonic transformations of a utility function represents the same preference, we shall consider

　$\tilde{u}(x) = \ln u(x) = (1/\rho)\ln(\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})$.

　By L'Hopital's rule,

　$\lim_{\rho \to 0} \tilde{u}(x) = \lim_{\rho \to 0} (\alpha_1 x_1^{\rho}\ln x_1 + \alpha_2 x_2^{\rho}\ln x_2)/(\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho}) = (\alpha_1\ln x_1 + \alpha_2\ln x_2)/(\alpha_1 + \alpha_2)$.

　Since $\exp((\alpha_1 + \alpha_2)\tilde{u}(x)) = x_1^{\alpha_1}x_2^{\alpha_2}$, we have obtained a Cobb-Douglas utility function.

　There is an alternative proof to this proposition: Since both the CES and the Cobb-Douglas utility functions are continuously differentiable and homothetic, it is sufficient to check the convergence of the marginal rate of substitution at every point. The marginal rate of substitution at $(x_1, x_2)$ with respect to the CES utility function is equal to $\alpha_1 x_1^{\rho-1}/\alpha_2 x_2^{\rho-1}$. The marginal rate of substitution at $(x_1, x_2)$ with respect to the Cobb-Douglas utility function is equal to $\alpha_1 x_1/\alpha_2 x_2$. Note that $\alpha_1 x_1^{\rho-1}/\alpha_2 x_2^{\rho-1} \to \alpha_1 x_1/\alpha_2 x_2$ as $\rho \to 1$. (In fact, $\alpha_1 x_1^{\rho-1}/\alpha_2 x_2^{\rho-1}$ is well defined for every $\rho$ and is equal to $\alpha_1 x_1/\alpha_2 x_2$ when $\rho = 1$.) The proof is thus completed.

　Strictly speaking, there is a missing point in both proofs: We proved the convergence of preferences on the strictly positive orthant $\{x \in \mathbb{R}^{2}:\ x \gg 0\}$, but we did not prove the convergence on the horizontal and vertical axes. In fact, the convergence on the axes are obtained in such a way that all vectors there tend to be indifferent. To be more specific, compare, for example, $x = (x_1,0)$ and $y = (y_1,0)$ with $x_1 > y_1 > 0$. According to the CES utility function, $x$ is preferred to $y$, regardless of the values of $\rho$. But, according to the Cobb-Douglas utility function, $x$ and $y$ are indifferent. Futhermore, the following is true: If $x$ is in the strictly positive orthant and $y$ is on an axis, then $x$ is preferred to $y$ for every $\rho$ sufficiently close to $0$. To see this, simply note that if $x = (x_1,0)$ with $x_1 > 0$ and $y \gg 0$, then $\alpha_1 x_1^{\rho} \to \alpha_1$ and $\alpha_1 y_1^{\rho} + \alpha_2 y_2^{\rho} \to \alpha_1 + \alpha_2$. The implication of this fact is that, as $\rho \to 0$, every vector in the strictly positive orthant becomes preferred to all vectors on the axes. That is, unconditional preference towards strictly positive vectors tends to hold, as it is true for the Cobb-Douglas utility function.

　(c) Suppose that $x_1 \leq x_2$. We want to show that

　$x_1 = \lim_{\rho \to -\infty} (\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})^{1/\rho}$.

　Let $\rho < 0$. Since $x_1 \geq 0$ and $x_2 \geq 0$, we have $\alpha_1 x_1^{\rho} \leq \alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho}$. Thus $\alpha_1^{1/\rho}x_1 \geq (\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})^{1/\rho}$. On the other hand, since $x_1 \leq x_2$,

　$\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho} \leq \alpha_1 x_1^{\rho} + \alpha_2 x_1^{\rho} = (\alpha_1 + \alpha_2)x_1^{\rho}$.

　Hence $(\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})^{1/\rho} \geq (\alpha_1 + \alpha_2)^{1/\rho}x_1$. Therefore,

　$\alpha_1^{1/\rho}x_1 \geq (\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})^{1/\rho} \geq (\alpha_1 + \alpha_2)^{1/\rho}x_1$.

　Letting $\rho \to -\infty$, we obtain $\lim_{\rho \to -\infty} (\alpha_1 x_1^{\rho} + \alpha_2 x_2^{\rho})^{1/\rho} = x_1$, because $\lim_{\rho \to -\infty} \alpha_1^{1/\rho}x_1 = \lim_{\rho \to -\infty} (\alpha_1 + \alpha_2)^{1/\rho}x_1 = x_1$.

**3.D.1**　To check condition (i),

　$x_1(\lambda p, \lambda w) = \alpha(\lambda w)/(\lambda p_1) = \alpha w/p_1 = x_1(p,w)$,

　$x_2(\lambda p, \lambda w) = (1 - \alpha)(\lambda w)/(\lambda p_2) = (1 - \alpha)w/p_2 = x_2(p,w)$.

　To check condition (ii),

　$p_1x_1(p,w) + p_2x_2(p,w) = p_1\alpha w/p_1 + p_2(1 - \alpha)w/p_2 = w$.

　Condition (iii) is obvious.

**3.D.2**　To check condition (i),

　$v(\lambda p, \lambda w)$

　$= \alpha\ln\alpha + (1 - \alpha)\ln(1 - \alpha) + \ln\lambda w - \alpha\ln\lambda p_1 - (1 - \alpha)\ln\lambda p_2$

　$= \alpha\ln\alpha + (1 - \alpha)\ln(1 - \alpha) + \ln\lambda + \ln w$

　　　$ - \alpha\ln\lambda - \alpha\ln p_1 - (1 - \alpha)\ln\lambda - (1 - \alpha)\ln p_2$

　$= \alpha\ln\alpha + (1 - \alpha)\ln(1 - \alpha) + \ln w - \alpha\ln p_1 - (1 - \alpha)\ln p_2$

　$= v(p,w)$.

　To check condition (ii),

　$\partial v(p,w)/\partial w = 1/w > 0$,

　$\partial v(p,w)/\partial p_1 = -\alpha/p_1 < 0$,

　$\partial v(p,w)/\partial p_2 = -(1 - \alpha)/p_2 < 0$.

　Condition (iv) follows the functional form of $v(\cdot)$.

　In order to verify (iii), by property (i), it is sufficient to prove that, for any $v \in \mathbb{R}$ and $w > 0$, the set $\{p \in \mathbb{R}^{L}_{++}:\ v(p,w) \leq v\}$ is convex. Since the logarithmic function is concave, the set

　$\{(p_1,p_2) \in \mathbb{R}^{2}_{++}:\ -\alpha\ln p_1 - (1 - \alpha)\ln p_2 \leq v\}$

　is convex for every $v \in \mathbb{R}$. Since the other terms,

　$\alpha\ln\alpha + (1 - \alpha)\ln(1 - \alpha) + \ln w$,

　do not depend on $p$, this implies that the set $\{p \in \mathbb{R}^{L}_{++}:\ v(p,w) \leq v\}$ is convex.

**3.D.3**　(a) We shall prove that for every $p \in \mathbb{R}^{L}_{++}$, $w \geq 0$, $\alpha \geq 0$, and $x \in \mathbb{R}^{L}_{+}$, if $x = x(p,w)$, then $\alpha x = x(p,\alpha w)$. Note first that $p\cdot(\alpha x) \leq \alpha w$, that is, $\alpha x$ is affordable at $(p,\alpha w)$. Let $y \in \mathbb{R}^{L}_{+}$ and $p\cdot y \leq \alpha w$. Then $p\cdot(\alpha^{-1}y) \leq w$. Hence $u(\alpha^{-1}y) \leq u(x)$. Thus, by the homogeneity, $u(y) \leq u(\alpha x)$. Hence $\alpha x = x(p,\alpha w)$.

　By this result,

　$v(p,\alpha w) = u(x(p,\alpha w)) = u(\alpha x(p,w)) = \alpha u(x(p,w)) = \alpha v(p,w)$.

　Thus the indirect utility function is homogeneous of degree one in $w$.

　Given the above results, we can write $x(p,w) = wx(p,1) = w\tilde{x}(p)$ and $v(p,w) = wv(p,1) = w\tilde{v}(p)$. Exercise 2.E.4 showed that the wealth expansion path $\{x(p,w):\ w > 0\}$ is a ray going through $\tilde{x}(p)$. The wealth elasticity of demand $\varepsilon_{\ell w}$ is equal to $1$.

　(b) We first prove that for every $p \in \mathbb{R}^{L}_{++}$, $w \geq 0$, and $\alpha \geq 0$, we have $x(p,\alpha w) = \alpha x(p,w)$. In fact, since $v(\cdot,\cdot)$ is homogeneous of degree one in $w$, $\nabla_p v(p,\alpha w) = \alpha\nabla_p v(p,w)$ and $\nabla_w v(p,\alpha w) = \nabla_w v(p,w)$. Thus, by Roy's identity, $x(p,\alpha w) = \alpha x(p,w)$.

　Now let $x \in \mathbb{R}^{L}_{+}$, $x' \in \mathbb{R}^{L}_{+}$, $u(x) = u(x')$, and $\alpha \geq 0$. Since $u(\cdot)$ is strictly quasiconcave, by the supporting hyperplane theorem (Theorem M.G.3), there exist $p \in \mathbb{R}^{L}_{++}$, $p' \in \mathbb{R}^{L}_{++}$, $w \geq 0$, and $w' \geq 0$ such that $x = x(p,w)$ and $x' = x(p',w')$. Then $u(x) = v(p,w)$ and $u(x') = v(p',w')$. Hence $v(p,w) = v(p',w')$.

　Thus, by the homogeneity, $v(p,\alpha w) = v(p',\alpha w')$. But as we saw above, $x(p,\alpha w) = \alpha x$ and $x(p',\alpha w') = \alpha x'$. Hence $v(p,\alpha w) = u(\alpha x)$ and $v(p',\alpha w') = u(\alpha x')$. Thus $u(\alpha x) = u(\alpha x')$. Therefore $u(x)$ is homogeneous of degree one.

**3.D.4**　(a) Let $e_1 = (1,0,\ldots,0) \in \mathbb{R}^{L}$. We shall prove that for every $p \in \mathbb{R}^{L}_{++}$, $w \in \mathbb{R}$, $\alpha \in \mathbb{R}$, and $x \in (-\infty, \infty) \times \mathbb{R}^{L-1}_{+}$, if $x = x(p,w)$, then $x + \alpha e_1 = x(p, w + \alpha)$. Note first that, by $p_1 = 1$, $p\cdot(\alpha x + e_1) \leq \alpha w$, that is, $x + \alpha e_1$ is affordable at $(p, w + \alpha e_1)$. Let $y \in \mathbb{R}^{L}_{+}$ and $p\cdot y \leq w + \alpha$. Then $p\cdot(y - \alpha e_1) \leq w$. Hence $x \succsim y - \alpha e_1$. Thus, by the quasilinearity, $x + \alpha e_1 \succsim y$. Hence $x + \alpha e_1 = x(p, w + \alpha)$.

　Therefore, for every $\ell \in \{2,\ldots,L\}$, $w \in \mathbb{R}$, and $w' \in \mathbb{R}$, $x_\ell(p,w) = x_\ell(p,w')$. That is, the Walrasian demand functions for goods $2,\ldots,L$ are independent of wealth. As for good 1, we have $\partial x(p,w)/\partial w = 1$ for every $(p,w)$, that is, any additional amount of money is spent on good 1.

　Define $\phi(p) = u(x(p,0))$. Since $x(p,w) = x(p,0) + w e_1$ and the preference relation can be represented by a utility function of the quasilinear form $u(x) = x_1 + \widetilde{u}(x_2,\ldots,x_L)$ (Exercise 3.C.5), we have

　$v(p,w) = u(x(p,w))$

　$= x_1(p,w) + \widetilde{u}(x_2(p,w),\ldots,x_L(p,w))$

　$= w + x_1(p,0) + \widetilde{u}(x_2(p,0),\ldots,x_L(p,0))$

　$= w + u(x(p,0)) = w + \phi(p)$.

　The non-negativity constraint is binding if and only if $p_2x_2(p,0) > w$. Note that $x_2(p,0) = (\eta')^{-1}(p_2)$, because $p_1 = 1$. Hence the constraint is binding if and only if $p_2(\eta')^{-1}(p_2) > w$. If so, the Walrasian demand is given by $x(p,w) = (0,w/p_2)$. Thus, as $w$ changes, the consumption level of the first good is unchanged and the consumption of the second good changes at rate $1/p_2$ until the non-negativity constraint no longer binds.

**3.D.5**　(a) Since any monotone transformation of a utility function represents the same preference relation, we may as well choose

　$\widetilde{u}(x) = \rho u(x)^{\rho} = \rho(x_1^{\rho} + x_2^{\rho})$.

　The first-order condition of the UMP with $\widetilde{u}(\cdot)$,

　$x(p,w) = (w/(p_1^{\delta} + p_2^{\delta}))(p_1^{\delta-1},p_2^{\delta-1})$,

　where $\delta = \rho/(\rho - 1) \in (-\infty, 1)$. Plug this into $u(\cdot)$, then we obtain

　$v(p,w) = w/(p_1^{\delta} + p_2^{\delta})^{1/\delta}$.

　To check the homogeneity of the demand function,

　$x(\alpha p,\alpha w) = (\alpha w/((\alpha p_1)^{\delta} + (\alpha p_2)^{\delta}))((\alpha p_1)^{\delta-1},(\alpha p_2)^{\delta-1})$

　$= (\alpha\cdot\alpha^{\delta-1}/\alpha^{\delta})(w/(p_1^{\delta} + p_2^{\delta}))(p_1^{\delta-1},p_2^{\delta-1})$

　$= x(p,w)$.

　To check Walras' law,

　$p\cdot x(p,w) = (w/(p_1^{\delta} + p_2^{\delta}))(p_1\cdot p_1^{\delta-1} + p_2\cdot p_2^{\delta-1}) = w$.

　The uniqueness is obvious.

　To check the homogeneity of the indirect utility function,

　$v(\alpha p,\alpha w)$

　$= \alpha w/((\alpha p_1)^{\delta} + (\alpha p_2)^{\delta})^{1/\delta} = \alpha w/\alpha^{\delta\cdot 1/\delta}(p_1^{\delta} + p_2^{\delta})^{1/\delta} = w/(p_1^{\delta} + p_2^{\delta})^{1/\delta}$

　$= v(p,w)$.

　To check the monotonicity,

　$\partial v(p,w)/\partial w = 1/(p_1^{\delta} + p_2^{\delta})^{1/\delta} > 0$,

　$\partial v(p,w)/\partial p_\ell = - w p_\ell^{\delta-1}/(p_1^{\delta} + p_2^{\delta})^{1/\delta+1} < 0$.

　The continuity follows immediately from the derived functional form.

　In order to prove the quasiconvexity, by property the homogeneity, it is sufficient to prove that, for any $v \in \mathbb{R}$ and $w > 0$, the set $\{p \in \mathbb{R}^{2}:\ v(p,w) \leq v\}$ is convex. If $\delta = 0$, then the utility function is a Cobb-Douglas one, and quasiconcavity was already established in Exercise 3.D.2. So we consider the cases, $\delta \in (0,1)$ and $\delta < 0$. In either case, define $f(p) = (p_1^{\delta} + p_2^{\delta})^{1/\delta}$.

　If $\delta \in (0,1)$, then $f(p)^{\delta} = p_1^{\delta} + p_2^{\delta}$ is a concave function. Hence $\{p \in \mathbb{R}^{2}:\ f(p) = (f(p)^{\delta})^{1/\delta} \geq v\}$ is convex for every $v$. Since $v(p,w) = w/f(p)$, this implies that $\{p \in \mathbb{R}^{2}:\ v(p,w) \leq v\}$ is convex for every $v$ and $w$.

　If $\delta < 0$, then $f(p)^{\delta} = p_1^{\delta} + p_2^{\delta}$ is a convex function. Hence $\{p \in \mathbb{R}^{2}:\ f(p) = (f(p)^{\delta})^{1/(-\delta)} \leq v\}$ is convex for every $v$. Since $v(p,w) = w/f(p)$, this implies that $\{p \in \mathbb{R}^{2}:\ v(p,w) \leq v\}$ is convex for every $v$ and $w$.

　For the linear indifference curves, we have

　$$x(p,w) = \begin{cases} (w/p_1,\ 0) & \text{if } p_1 < p_2; \\ (0,\ w/p_2) & \text{if } p_1 > p_2; \\ \{(w/p_1)(\lambda,\ 1 - \lambda):\ \lambda \in [0,1]\} & \text{if } p_1 = p_2; \end{cases}$$

　$v(p,w) = \max(w/p_1,w/p_2)$.

　For the Leontief preference,

　$x_1(p,w) = (w/(p_1 + p_2))(1,1)$;

　$v(p,w) = w/(p_1 + p_2)$.

　As for the limit argument with respect to $\rho$. First consider the case with $\rho < 1$ and $\rho \to 1$. Then $\delta = \rho/(\rho - 1) \to -\infty$ as $\rho \to 1$.

　Case 1. $p_1 < p_2$.

　Since $p_2/p_1 > 1$, we have $(p_2/p_1)^{\delta} \to 0$. Thus

　$\lim_{\delta\to -\infty} p_1^{\delta-1}w/(p_1^{\delta} + p_2^{\delta}) = \lim_{\delta\to -\infty} \frac{w/p_1}{1 + (p_2/p_1)^{\delta}} = w/p_1$.

　Since $p_1/p_2 < 1$, we have $(p_1/p_2)^{\delta} \to \infty$. Thus

　$\lim_{\delta\to -\infty} p_2^{\delta-1}w/(p_1^{\delta} + p_2^{\delta}) = \lim_{\delta\to -\infty} \frac{w/p_2}{(p_1/p_2)^{\delta} + 1} = 0$.

　Thus the CES Walrasian demands converge to the Walrasian demand of the linear indifference curves. As for the indirect utility functions, we showed in the answer to Exercise 3.C.6(c) that $(p_1^{\delta} + p_2^{\delta})^{1/\delta} \to p_1$ for $p_1 \leq p_2$. Hence the CES indirect utilities converge to the indirect utility of the linear indifference curves.

　Case 2. $p_1 > p_2$.

　Do the same argument as in the Case 1.

　Case 3. $p_1 = p_2$.

　In this case, $(w/(p_1^{\delta} + p_1^{\delta}))(p_1^{\delta-1},p_1^{\delta-1}) = (w/(p_1^{\delta} + p_1^{\delta}))(p_1^{\delta-1},p_1^{\delta-1}) = (w/2p_1)(1,1)$. This consumption bundle belongs to the set of the Walrasian demands of the linear indifference curves when $p_1 = p_2$. As for the indirect utility functions, we showed in the answer to Exercise 3.C.6(c) that $(p_1^{\delta} + p_2^{\delta})^{1/\delta} \to p_1$ for $p_1 \leq p_2$.

　Let's next consider the case $\rho \to -\infty$. Note that $\delta = \rho/(\rho - 1) \to 1$ as $\rho \to -\infty$. So just plug $\delta = 1$ into the CES Walrasian demand functions and the indirect utility functions. We then get the Walrasian demand function and the indirect utility function of the Leontief preference.

　From the calculation of the Walrasian demand functions in (a) we get

　$x_1(p,w)/x_2(p,w) = (p_1/p_2)^{\delta-1}$,

　$(x_1(p,w)/x_2(p,w))/(p_1/p_2) = (p_1/p_2)^{\delta-2}$,

　$d[x_1(p,w)/x_2(p,w)]/d[p_1/p_2] = (\delta - 1)(p_1/p_2)^{\delta-2}$.

　Thus $\xi_{12}(p,w) = -(\delta - 1) = 1/(1 - \rho)$. Hence, $\xi_{12}(p,w) = \infty$ for the linear, $\xi_{12}(p,w) = 0$ for the Leontief, and $\xi_{12}(p,w) = 1$ for the Cobb-Douglas utility functions.

**3.D.6**　(a) Define $\widetilde{u}(x) = u(x)^{1/(\alpha+\beta+\gamma)} = (x_1 - b_1)^{\alpha'}(x_2 - b_2)^{\beta'}(x_3 - b_3)^{\gamma'}$, where $\alpha' = \alpha/(\alpha + \beta + \gamma)$, $\beta' = \beta/(\alpha + \beta + \gamma)$, $\gamma' = \gamma/(\alpha + \beta + \gamma)$. Then $\alpha' + \beta' + \gamma' = 1$ and $\widetilde{u}(\cdot)$ represents the same preferences as $u(\cdot)$, because the function $u \to u^{1/(\alpha+\beta+\gamma)}$ is a monotone transformation. Thus we can assume without loss of generality that $\alpha + \beta + \gamma = 1$.

　Use another monotone transformation of the given utility function,

　$\ln u(x) = \alpha\ln(x_1 - b_1) + \beta\ln(x_2 - b_2) + \gamma\ln(x_3 - b_3)$.

　The first-order condition of the UMP yields the demand function

　$x(p,w) = (b_1,b_2,b_3) + (w - p\cdot b)(\alpha/p_1,\beta/p_2,\gamma/p_3)$,

　where $p\cdot b = p_1b_1 + p_2b_2 + p_3b_3$. Plug this demand function to $u(\cdot)$, then we obtain the indirect utility function

　$v(p,w) = (w - p\cdot b)(\alpha/p_1)^{\alpha}(\beta/p_2)^{\beta}(\gamma/p_3)^{\gamma}$.

　(b) To check the homogeneity of the demand function,

　$x(\lambda p,\lambda w) = (b_1,b_2,b_3) + (\lambda w - \lambda p\cdot b)(\alpha/\lambda p_1,\beta/\lambda p_2,\gamma/\lambda p_3)$

　$= (b_1,b_2,b_3) + (w - p\cdot b)(\alpha/p_1,\beta/p_2,\gamma/p_3) = x(p,w)$.

　To check Walras law,

　$p\cdot x(p,w) = p\cdot b + (w - p\cdot b)(p_1\alpha/p_1 + p_2\beta/p_2 + p_3\gamma/p_3)$

　$= p\cdot b + (w - p\cdot b)(\alpha + \beta + \gamma) = w$.

　The uniqueness is obvious.

　To check the homogeneity of the indirect utility function,

　$v(\lambda p,\lambda w) = (\lambda w - \lambda p\cdot b)(\alpha/\lambda p_1)^{\alpha}(\beta/\lambda p_2)^{\beta}(\gamma/\lambda p_3)^{\gamma}$

　$= \lambda^{1-(\alpha+\beta+\gamma)}(w - p\cdot b)(\alpha/p_1)^{\alpha}(\beta/p_2)^{\beta}(\gamma/p_3)^{\gamma}$

　$= (w - p\cdot b)(\alpha/p_1)^{\alpha}(\beta/p_2)^{\beta}(\gamma/p_3)^{\gamma} = v(p,w)$.

　To check the monotonicity,

　$\partial v(p,w)/\partial w = (\alpha/p_1)^{\alpha}(\beta/p_2)^{\beta}(\gamma/p_3)^{\gamma} > 0$,

　$\partial v(p,w)/\partial p_1 = v(p,w)\cdot(-\alpha/p_1) < 0$,

　$\partial v(p,w)/\partial p_2 = v(p,w)\cdot(-\beta/p_2) < 0$,

　$\partial v(p,w)/\partial p_3 = v(p,w)\cdot(-\gamma/p_3) < 0$.

　The continuity follows directly from the given functional form. In order to prove the quasiconvexity, it is sufficient to prove that, for any $v \in \mathbb{R}$ and $w > 0$, the set $\{p \in \mathbb{R}^{3}:\ v(p,w) \leq v\}$ is convex. Consider

　$\ln v(p,w) = \alpha\ln\alpha + \beta\ln\beta + \gamma\ln\gamma + \ln(w - p\cdot b) - \alpha\ln p_1 - \beta\ln p_2 - \gamma\ln p_3$.

　Since the logarithmic function is concave, the set

　$\{p \in \mathbb{R}^{3}:\ \ln(w - p\cdot b) - \alpha\ln p_1 - \beta\ln p_2 - \gamma\ln p_3 \leq v\}$

　is convex for every $v \in \mathbb{R}$. Since the other terms, $\alpha\ln\alpha + \beta\ln\beta + \gamma\ln\gamma$, do not depend on $p$, this implies that the set $\{p \in \mathbb{R}^{3}:\ \ln v(p,w) \leq v\}$ is convex. Hence so is $\{p \in \mathbb{R}^{3}:\ v(p,w) \leq v\}$.

**3.D.7**　(a) Since $p^1\cdot x^0 < w^1$ and $x^1 \neq x^0$, the weak axiom implies $p^0\cdot x^1 > w^0$. Thus $x^1$ has to be on the bold line in the following figure.

![Figure 3.D.7(a)](../images/chapter3/fig3D7-wa-bwa.png)

*Figure 3.D.7(a)*

　In the following four question, we assume the given preference can be a differentiable utility function $u(\cdot)$.

　(b) If the preference is quasilinear with respect to the first good, then we can take a utility function $u(\cdot)$ so that $\partial u(x)/\partial x_1 = 1$ for every $x$ (Exercise 3.C.5(b)). Hence the first-order condition implies $\partial u(x^t)/\partial x_2^t = p_2^t/p_1^t$ for each $t = 0,1$. Since $p_2^0/p_1^0 < p_2^1/p_1^1$ and $u(\cdot)$ is concave, $x_2^0 > x_2^1$. Thus $x^1$ has to be on the bold line in the following figure.

![Figure 3.D.7(b)](../images/chapter3/fig3D7-quasilinear-good1.png)

*Figure 3.D.7(b)*

　(c) If the preference is quasilinear with respect to the second good, then we can take a utility function $u(\cdot)$ so that $\partial u(x)/\partial x_2 = 1$ for every $x$ (Exercise 3.C.5(b)). Hence the first-order condition implies $\partial u(x^t)/\partial x_1^t = p_1^t/p_2^t$ for each $t = 0,1$. Since $p_1^0/p_2^0 > p_1^1/p_2^1$ and $u(\cdot)$ is concave, we must have $x_1^0 < x_1^1$. Thus $x^1$ has to be on the bold line in the following figure.

![Figure 3.D.7(c)](../images/chapter3/fig3D7-quasilinear-good2.png)

*Figure 3.D.7(c)*

　(d) Since $p^1\cdot x^0 < w^1$ and the relative price of good 1 decreased, $x_1^t$ has to increase if good 1 is normal. If good 2 is normal, then the wealth effect (positive) and the substitution effect (negative) go in opposite direction which gives us no additional information about $x_2$. Thus $x^1$ has to be on the bold line in the following figure.

![Figure 3.D.7(d)](../images/chapter3/fig3D7-normal-goods.png)

*Figure 3.D.7(d)*

　(e) If the preference is homothetic, the the marginal rates of substitution at all vectors on a ray are the same, and they becomes less steep as the ray becomes flatter. By the first-order conditions and $p_1^0/p_2^0 > p_1^1/p_2^1$, $x^1$ has to be on the right side of the ray that goes through $x^0$. Thus $x^1$ has to be on the bold line in the following figure.

![Figure 3.D.7(e)](../images/chapter3/fig3D7-homothetic.png)

*Figure 3.D.7(e)*

**3.D.8**　By Proposition 3.D.3(i), $v(\alpha p,\alpha w) = v(p,w)$ for all $\alpha > 0$. By differentiating this equality with respect to $\alpha$ and evaluating at $\alpha = 1$, we obtain $\nabla_p v(p,w)\cdot p + w\,\partial v(p,w)/\partial w = 0$. Thus $w\,\partial v(p,w)/\partial w = -\nabla_p v(p,w)\cdot p$.

**3.E.1**　The EMP is equivalent to the following maximization problem:

　$\operatorname{Max}\ -p\cdot x$　s.t.　$u(x) \geq u$ and $x \geq 0$.

　The Kuhn-Tucker condition (Theorem M.K.2) implies that the first-order conditions are that there exists $\lambda > 0$ and $\mu \in \mathbb{R}_+^L$ such that $p = \lambda\nabla u(x^*) + \mu$ and $\mu\cdot x^* = 0$. That is, for some $\lambda > 0$, $p \leq \lambda\nabla u(x^*)$ and $x^*\cdot(p - \lambda\nabla u(x^*)) = 0$. This is the same as that of the UMP.

**3.E.2**　To check the homogeneity of the expenditure function,

　$$e(\lambda p, u) = \alpha^{-\alpha}(1 - \alpha)^{\alpha - 1}(\lambda p_1)^{\alpha}(\lambda p_2)^{1 - \alpha}u = \alpha^{-\alpha}(1 - \alpha)^{\alpha - 1}\lambda^{\alpha + 1 - \alpha}p_1^{\alpha}p_2^{1 - \alpha}u = e(p, u).$$

　To check the monotonicity,

　$$\partial e(p, u)/\partial u = \alpha^{-\alpha}(1 - \alpha)^{\alpha - 1}p_1^{\alpha}p_2^{1 - \alpha} > 0,$$

　$$\partial e(p, u)/\partial p_1 = \alpha^{1 - \alpha}(1 - \alpha)^{\alpha - 1}p_1^{\alpha - 1}p_2^{1 - \alpha} > 0,$$

　$$\partial e(p, u)/\partial p_2 = \alpha^{\alpha}(1 - \alpha)^{\alpha}p_1^{\alpha}p_2^{-\alpha} > 0.$$

　To check the concavity, it is easy to actually calculate $D_p^2 e(p, u)$ and then by the condition in Exercise 2.F.9 to show that $D_p^2 e(p, u)$ is negative definite. An alternative way is to only calculate

　$$\partial^2 e(p, u)/\partial p_1^2 = -\alpha^{1 - \alpha}(1 - \alpha)^{\alpha}p_1^{\alpha - 2}p_2^{1 - \alpha} < 0.$$

　Note that the homogeneity implies that $D_p^2 e(p, u)p = 0$. Hence we can apply Theorem M.D.4(iii) to conclude that $D_p^2 e(p, u)$ is negative semidefinite. The continuity follows from the functional form.

　To check the homogeneity of the Hicksian demand function,

　$$h_1(\lambda p, u) = \left(\frac{\alpha\lambda p_2}{(1 - \alpha)\lambda p_1}\right)^{1 - \alpha}u = \left(\frac{\alpha p_2}{(1 - \alpha)p_1}\right)^{1 - \alpha}u = h_1(p, u),$$

　$$h_2(\lambda p, u) = \left(\frac{(1 - \alpha)\lambda p_1}{\alpha\lambda p_2}\right)^{\alpha}u = \left(\frac{(1 - \alpha)p_1}{\alpha p_2}\right)^{\alpha}u = h_2(p, u).$$

　To check the no excess utility,

　$$u(h(p, u)) = \left(\left(\frac{\alpha p_2}{(1 - \alpha)p_1}\right)^{1 - \alpha}u\right)^{\alpha}\left(\left(\frac{(1 - \alpha)p_1}{\alpha p_2}\right)^{\alpha}u\right)^{1 - \alpha} = \left(\frac{\alpha p_2}{(1 - \alpha)p_1}\right)^{(1 - \alpha)\alpha - \alpha(1 - \alpha)}u^{\alpha + (1 - \alpha)} = u.$$

　The uniqueness is obvious.

**3.E.3**　Let $\bar x \in \mathbb{R}_+^L$ and $u(\bar x) \geq u$. Define $A = \{x \in \mathbb{R}_+^L:\ p\cdot x \leq p\cdot\bar x \text{ and } u(x) \geq u\}$. Then $A \neq \emptyset$ by $\bar x \in A$. Furthermore, $A$ is compact: The closedness follows from the closedness of $\{x \in \mathbb{R}^L:\ u(x) \geq u\}$ and of $\mathbb{R}_+^L$; the boundedness follows from the inclusion

　$$A \subset \{x \in \mathbb{R}^L:\ 0 \leq x_\ell \leq p\cdot\bar x/p_\ell \text{ for every } \ell = 1,\ldots,L\}.$$

　Consider the truncated EMP:

　$\operatorname{Min}\ p\cdot x$　s.t.　$x \in A$.

　Since $p\cdot x$ is a continuous function and $A$ is a compact set, this problem has a solution, denoted by $x^* \in A$. We shall show that this is also a solution to the original EMP. Let $x \in \mathbb{R}_+^L$ and $u(x) \geq u$. If $x \in A$, then $p\cdot x \geq p\cdot x^*$ because $x^*$ is a solution to the truncated EMP. If $x \notin A$, then $p\cdot x > p\cdot\bar x$ and hence $p\cdot x > p\cdot x^*$. Thus $x^*$ is a solution of the original EMP.

**3.E.4**　Suppose first that $\succcurlyeq$ is convex and that $x \in h(p, u)$ and $x' \in h(p, u)$. Then $p\cdot x = p\cdot x'$ and $u(x) \geq u$, $u(x') \geq u$. Let $\alpha \in [0,1]$ and define $x'' = \alpha x + (1 - \alpha)x'$. Then $p\cdot x'' = \alpha p\cdot x + (1 - \alpha)p\cdot x' = p\cdot x = p\cdot x'$, and, by the convexity of $\succcurlyeq$, $u(x'') \geq u$. Thus $x'' \in h(p, u)$.

　Suppose next that $\succcurlyeq$ is strictly convex and that $x \in h(p, u)$, $x' \in h(p, u)$, and $u(x) \geq u(x') \geq u$. By the argument above, $x'' = \alpha x + (1 - \alpha)x'$ with $\alpha \in (0,1)$ satisfies $p\cdot x'' = p\cdot x = p\cdot x'$ and, by the strict convexity of $\succcurlyeq$, we have $x'' \succ x'$. Since $\succcurlyeq$ is continuous, $\beta x'' \succ x'$ for any $\beta \in (0,1)$ close enough to 1. But this implies that $p\cdot(\beta x'') < p\cdot x$ and $u(\beta x'') > u(x') \geq u$, which contradicts the fact that $x$ is a solution of the EMP. Hence $h(p, u)$ must be a singleton.

**3.E.5**　[First printing errata: The equality $h(p,u) = \tilde h(p)u$ should be $h(p,u) = u\tilde h(p)$, because $u$ is a scalar and $\tilde h(p)$ is a vector.] We shall first prove that, for every $p \gg 0$, $u \geq 0$, $\alpha \geq 0$, and $x \geq 0$, if $x = h(p,u)$, then $\alpha x = h(p,\alpha u)$. In fact, note that $u(\alpha x) = \alpha u(x) \geq \alpha u$, that is, $\alpha x$ satisfies the constraint of the EMP for $\alpha u$. Let $y \in \mathbb{R}_+^L$ and $u(y) \geq \alpha u$. Then $u(\alpha^{-1}y) \geq u$. Hence $p\cdot(\alpha^{-1}y) \geq p\cdot x$. Thus $p\cdot y \geq p\cdot(\alpha x)$. Hence $\alpha x = h(p,\alpha u)$. Therefore $h(p,u)$ is homogeneous of degree one in $u$.

　By this result,

　$$e(p,\alpha u) = p\cdot h(p,\alpha u) = p\cdot(\alpha h(p,u)) = \alpha(p\cdot h(p,u)) = \alpha e(p,u).$$

　Thus the expenditure function is homogeneous of degree one in $u$.

　Now define $\tilde h(p) = h(p,1)$ and $\tilde e(p) = e(p,1)$, then $h(p,u) = u\tilde h(p)$ and $e(p,u) = u\tilde e(p)$.

**3.E.6**　Define $\delta = \rho/(\rho - 1)$, then the expenditure function and the Hicksian demand function are derived from the first-order conditions of the EMP and they are as follows:

　$$h(p,u) = u(p_1^\delta + p_2^\delta)^{(1-\delta)/\delta}(p_1^{\delta-1},p_2^{\delta-1}),$$

　$$e(p,u) = u(p_1^\delta + p_2^\delta)^{1/\delta}.$$

　To check the homogeneity of the expenditure function,

　$$e(\alpha p,u) = u((\alpha p_1)^\delta + (\alpha p_2)^\delta)^{1/\delta} = \alpha^{\delta\cdot 1/\delta}u(p_1^\delta + p_2^\delta)^{1/\delta} = \alpha e(p,u).$$

　To check the monotonicity,

　$$\partial e(p,u)/\partial u = (p_1^\delta + p_2^\delta)^{1/\delta} > 0,$$

　$$\partial e(p,u)/\partial p_\ell = u p_\ell^{\delta-1}(p_1^\delta + p_2^\delta)^{1/\delta-1} > 0.$$

　To check the concavity, it is a bit lengthy but easy to actually calculate $D_p^2 e(p,u)$ and then apply the condition in Exercise 2.F.9 to show that $D_p^2 e(p,u)$ is negative semidefinite. An alternative way is to only calculate

　$$\partial^2 e(p,u)/\partial p_1^2 = u(\delta - 1)p_1^{\delta-2}(p_1^\delta + p_2^\delta)^{1/\delta-1} + u p_1^{\delta-1}(p_1^\delta + p_2^\delta)^{1/\delta-2}(1/\delta - 1)\delta p_1^{\delta-1}$$

　$$= u(1 - \delta)p_1^{\delta-2}(p_1^\delta + p_2^\delta)^{1/\delta-2}(p_1^\delta - (p_1^\delta + p_2^\delta)) < 0,$$

　by $\delta < 1$. Then note that the homogeneity implies that $D_p^2 e(p,u)p = 0$. Hence we can apply Theorem M.D.4(iii) to conclude that $D_p^2 e(p,u)$ is negative semidefinite. The continuity follows from the functional form.

　To check the homogeneity of the Hicksian demand function,

　$$h(\alpha p,u) = u((\alpha p_1)^\delta + (\alpha p_2)^\delta)^{(1-\delta)/\delta}((\alpha p_1)^{\delta-1},(\alpha p_2)^{\delta-1})$$

　$$= \alpha^{(\delta(1-\delta)/\delta)+(\delta-1)}u(p_1^\delta + p_2^\delta)^{(1-\delta)/\delta}(p_1^{\delta-1},p_2^{\delta-1}) = h(p,u).$$

　To check no excess utility,

　$$u(h(p,u)) = u(p_1^\delta + p_2^\delta)^{(1-\delta)/\delta}(p_1^{(\delta-1)\rho} + p_2^{(\delta-1)\rho})^{1/\rho}.$$

　Since $(\delta - 1)/\delta = -1/\rho$, we obtain $u(h(p,u)) = u$. The uniqueness is obvious.

**3.E.7**　In Exercise 3.C.5(b), we showed that every quasilinear preference with respect to good 1 can be represented by a utility function of the form $u(x) = x_1 + \tilde u(x_2,\ldots,x_L)$. Let $e_1 = (1,0,\ldots,0) \in \mathbb{R}^L$. We shall prove that for every $p \gg 0$ with $p_1 = 1$, $u \in \mathbb{R}$, $\alpha \in \mathbb{R}$, and $x \in (-\infty,\infty) \times \mathbb{R}_+^{L-1}$, if $x = h(p,u)$, then $x + \alpha e_1 = h(p,u + \alpha)$. Note first that $u(x + \alpha e_1) \geq u + \alpha$, that is, $x + \alpha e_1$ satisfies the constraint of the EMP for $(p,u + \alpha)$. Let $y \in \mathbb{R}_+^L$ and $u(y) \geq u + \alpha$. Then $u(y - \alpha e_1) \geq u$. Hence $p\cdot(y - \alpha e_1) \geq p\cdot x$. Thus $p\cdot y \geq p\cdot(x + \alpha e_1)$. Hence $x + \alpha e_1 = h(p, u + \alpha)$.

　Therefore, for every $\ell \in \{2,\ldots,L\}$, $u \in \mathbb{R}$, and $u' \in \mathbb{R}$, $h_\ell(p,u) = h_\ell(p,u')$. That is, the Hicksian demand functions for goods $2,\ldots,L$ are independent of utility levels. Thus, if we define $\tilde h(p) = h(p,0)$, then $h(p,u) = \tilde h(p) + u e_1$.

　Since $h(p, u + \alpha) = h(p,u) + \alpha e_1$, we have $e(p, u + \alpha) = e(p,u) + \alpha$. Thus, if we define $\tilde e(p) = e(p,0)$, then $e(p,u) = \tilde e(p) + u$.

**3.E.8**　We use the utility function $u(x) = x_1^{\alpha} x_2^{1-\alpha}$. To prove (3.E.1),

　$$e(p,v(p,w)) = \alpha^{-\alpha}(1 - \alpha)^{\alpha-1}p_1^{\alpha}p_2^{1-\alpha}(\alpha^{\alpha}(1 - \alpha)^{1-\alpha}p_1^{-\alpha}p_2^{\alpha-1}w) = w,$$

　$$x(p,e(p,u)) = \alpha^{\alpha}(1 - \alpha)^{1-\alpha}p_1^{-\alpha}p_2^{\alpha-1}(\alpha^{-\alpha}(1 - \alpha)^{\alpha-1}p_1^{\alpha}p_2^{1-\alpha}u) = u.$$

　To prove (3.E.3),

　$$x(p,e(p,u)) = (\alpha^{-\alpha}(1 - \alpha)^{\alpha-1}p_1^{\alpha}p_2^{1-\alpha}u)(\alpha/p_1, (1 - \alpha)/p_2)$$

　$$= \left(\left(\frac{\alpha p_2}{(1 - \alpha)p_1}\right)^{1-\alpha}u, \left(\frac{(1 - \alpha)p_1}{\alpha p_2}\right)^{\alpha}u\right) = h(p,u),$$

　$$h(p,v(p,w)) = \alpha^{\alpha}(1 - \alpha)^{1-\alpha}p_1^{-\alpha}p_2^{\alpha-1}w\left(\left(\frac{\alpha p_2}{(1 - \alpha)p_1}\right)^{1-\alpha}, \left(\frac{(1 - \alpha)p_1}{\alpha p_2}\right)^{\alpha}\right)$$

　$$= w(\alpha/p_1, (1 - \alpha)/p_2) = x(p,w).$$

**3.E.9**　First, we shall prove that Proposition 3.D.3 implies Proposition 3.E.2 via (3.E.1). Let $p >> 0$, $p' >> 0$, $u \in \mathbb{R}$, $u' \in \mathbb{R}$, and $\alpha \geq 0$.

　(i) Homogeneity of degree one in $p$: Let $\alpha > 0$. Define $w = e(p,u)$, then $u = v(p,w)$ by the second relation of (3.E.1). Hence

　$$e(\alpha p,u) = e(\alpha p,v(p,w)) = e(\alpha p,v(\alpha p,\alpha w)) = \alpha w = \alpha e(p,u),$$

　where the second equality follows from the homogeneity of $v(\cdot,\cdot)$ and the third from the first relation of (3.E.1).

　(ii) Monotonicity: Let $u' > u$. Define $w = e(p,u)$ and $w' = e(p,u')$, then $u = v(p,w)$ and $u' = v(p,w')$. By the monotonicity of $v(\cdot,\cdot)$ in $w$, we must have $w' > w$, that is, $e(p',u) > e(p,u)$.

　Next let $p' \geq p$. Define $w = e(p,u)$ and $w' = e(p',u)$, then, by the second relation of (3.E.1), $u = v(p,w) = v(p',w')$. By the monotonicity of $v(\cdot,\cdot)$, we must have $w' \geq w$, that is, $e(p',u) \geq e(p,u)$.

　(iii) Concavity: Let $\alpha \in [0,1]$. Define $w = e(p,u)$ and $w' = e(p',u)$, then $u = v(p,w) = v(p',w)$. Define $p'' = \alpha p + (1 - \alpha)p'$ and $w'' = \alpha w + (1 - \alpha)w'$. Then, by the quasiconvexity of $v(\cdot,\cdot)$, $v(p'',w'') \leq u$. Hence, by the monotonicity of $v(\cdot,\cdot)$ in $w$ and the second relation of (3.E.1), $w'' \leq e(p'',u)$. that is,

　$$e(\alpha p + (1 - \alpha)p', u) \geq \alpha e(p,u) + (1 - \alpha)e(p',u).$$

　(iv) Continuity: It is sufficient to prove the following statement: For any sequence $\{(p^n,u^n)\}_{n=1}^{\infty}$ with $(p^n,u^n) \to (p,u)$ and any $w$, if $e(p^n,u^n) \leq w$ for every $n$, then $e(p,u) \leq w$; if $e(p^n,u^n) \geq w$ for every $n$, then $e(p,u) \geq w$.

　Suppose that $e(p^n,u^n) \leq w$ for every $n$. Then, by the monotonicity of $v(\cdot,\cdot)$ in $w$, and the second relation of (3.E.1), we have $u^n \leq v(p^n,w)$ for every $n$. By the continuity of $v(\cdot,\cdot)$, $u \leq v(p,w)$. By the second relation of (3.E.1) and the monotonicity of $v(\cdot,\cdot)$ in $w$, we must have $e(p,u) \leq w$. The same argument can be applied for the case with $e(p^n,u^n) \geq w$ for every $n$.

　Let's next prove that Proposition 3.E.2 implies Proposition 3.D.3 via (3.E.1). Let $p >> 0$, $p' >> 0$, $w \in \mathbb{R}$, $w' \in \mathbb{R}$, and $\alpha \geq 0$.

　(i) Homogeneity: Let $\alpha > 0$. Define $u = v(p,w)$. Then, by the first relation of (3.E.1), $e(p,u) = w$. Hence

　$$v(\alpha p,\alpha w) = v(\alpha p,\alpha e(p,u)) = v(\alpha p,e(\alpha p,u)) = u = v(p,w),$$

　where the second equality follows from the homogeneity of $e(\cdot,\cdot)$ and the third from the second relation of (3.E.1).

　(ii) Monotonicity: Let $w' > w$. Define $u = v(p,w)$ and $u' = v(p,w')$, then $e(p,u) = w$ and $e(p,u') = w'$. By the monotonicity of $e(\cdot,\cdot)$ and $w' > w$, we must have $u' > u$, that is, $v(p,w') > v(p,w)$.

　Next, assume that $p' \geq p$. Define $u = v(p,w)$ and $u' = v(p',w)$, then $e(p,u) = e(p',u') = w$. By the monotonicity of $e(\cdot,\cdot)$ and $p' \geq p$, we must have $u' \leq u$, that is, $v(p,w) \geq v(p',w)$.

　(iii) Quasiconvexity: Let $\alpha \in [0,1]$. Define $u = v(p,w)$ and $u' = v(p',w')$. Then $e(p,u) = w$ and $e(p,u') = w'$. Without loss of generality, assume that $u' \geq u$. Define $p'' = \alpha p + (1 - \alpha)p'$ and $w'' = \alpha w + (1 - \alpha)w'$. Then

　$$e(p'',u')$$

　$$\geq \alpha e(p,u) + (1 - \alpha)e(p',u')$$

　$$= \alpha w + (1 - \alpha)w' = w'',$$

　where the first inequality follows from the concavity of $e(\cdot,u)$, the second from the monotonicity of $e(\cdot,\cdot)$ in $u$ and $u' \geq u$. We must thus have $v(p'',w'') \leq u'$.

　(iv) Continuity: It is sufficient to prove the following statement. For any sequence $\{(p^n,w^n)\}_{n=1}^{\infty}$ with $(p^n,w^n) \to (p,w)$ and any $u$, if $v(p^n,w^n) \leq u$ for every $n$, then $v(p,w) \leq u$; if $v(p^n,w^n) \geq u$ for every $n$, then $v(p,w) \geq u$.

　Suppose that $v(p^n,w^n) \leq u$ for every $n$. Then, by the monotonicity of $e(\cdot,\cdot)$ in $u$ and the first relation of (3.E.1), we have $w^n \leq e(p^n,u)$ for every $n$. By the continuity of $e(\cdot,\cdot)$, $w \leq e(p,u)$. We must thus have $v(p,w) \leq u$. The same argument can be applied for the case with $v(p^n,w^n) \geq u$ for every $n$.

　An alternative, simpler way to show the equivalence on the concavity/quasiconvexity and the continuity uses what is sometimes called the epigraph.

　For the concavity/quasiconvexity, the concavity of $e(\cdot,u)$ is equivalent to the convexity of the set $\{(p,w): e(p,u) \geq w\}$ and the quasi-convexity of $v(\cdot)$ is equivalent to the convexity of the set $\{(p,w): v(p,w) \leq u\}$ for every $u$. But (3.E.1) and the monotonicity imply that $v(p,w) \leq u$ if and only if $e(p,u) \geq w$. Hence the two sets coincide and the quasiconvexity of $v(\cdot)$ is equivalent to the concavity of $e(\cdot,u)$.

　As for the continuity, the function $e(\cdot)$ is continuous if and only if both $\{(p,w,u): e(p,u) \leq w\}$ and $\{(p,w,u): e(p,u) \geq w\}$ are closed sets. The function $v(\cdot)$ is continuous if and only if both $\{(p,w,u): v(p,w) \geq u\}$ and $\{(p,w,u): v(p,w) \leq u\}$ are closed sets. But, again by (3.E.1) and the monotonicity,

　$$\{(p,w,u): e(p,u) \leq w\} = \{(p,w,u): v(p,w) \geq u\};$$

　$$\{(p,w,u): e(p,u) \geq w\} = \{(p,w,u): v(p,w) \leq u\}.$$

　Hence the continuity of $e(\cdot)$ is equivalent to that of $v(\cdot)$.

**3.E.10**　[First printing errata: Proposition 3.E.4 should be Proposition 3.E.3.]

　Let's first prove that Proposition 3.D.2 implies Proposition 3.E.3 via the relations of (3.E.1) and (3.E.4). Let $p \in \mathbb{R}_{++}^L$ and $u \in \mathbb{R}$.

　(i) Homogeneity: Let $\alpha > 0$. Define $w = e(p,u)$, then $u = v(p,w)$ by the second relation of (3.E.1). Hence

　$$h(\alpha p,u) = x(\alpha p,e(\alpha p,u)) = x(\alpha p,\alpha e(p,u)) = x(p,e(p,u)) = h(p,u),$$

　where the first equality follows from by the first relation of (3.E.4), the second from the homogeneity of $e(\cdot,u)$, the third from the homogeneity of $x(\cdot,\cdot)$, and the last from by the first relation of (3.E.4).

　(ii) No excess utility: Let $(p,u)$ be given and $x \in h(p,u)$. Then $x \in x(p,e(p,u))$ by the first relation of (3.E.4). Thus $u(x) = v(p,e(p,u)) = u$ by the second relation of (3.E.1).

　(iii) Convexity/Uniqueness: Obvious.

　Let's first prove that Proposition 3.E.3 implies Proposition 3.D.2. via the relations of (3.E.1) and (3.E.4). Let $p \in \mathbb{R}_{++}^L$ and $w \in \mathbb{R}$.

　(i) Homogeneity: Let $\alpha > 0$ and define $w = e(p,u)$, then $v(p,w) = u$. Hence

　$$x(\alpha p,\alpha w) = h(\alpha p,v(\alpha p,\alpha w)) = h(\alpha p,v(p,w)) = h(p,v(p,w)) = x(p,w),$$

　where the first equality follows from the second relation of (3.E.4), the second from the homogeneity of $v(\cdot)$, the third from the homogeneity of $h(\cdot)$ in $p$, and the last from the first relation of (3.E.4).

　(ii) Walras' law: Let $(p,w)$ be given and $x \in x(p,w)$. Then $x \in h(p,v(p,w))$ by the second relation of (3.E.4). Thus $p\cdot x = e(p,v(p,w)) = w$ by the definition of the Hicksian demand and the first relation of (3.E.1).

　(iii) Convexity/Uniqueness: Obvious.

**3.F.1**　Denote by $A$ the intersection of the half spaces that includes $K$, then clearly $A \supset K$. To show the inverse inclusion, let $\bar{x} \notin K$, then, since $K$ is a closed convex set, the separating hyperplane theorem (Theorem M.G.2) implies that there exists a $p \neq 0$ and $c$, such that $p\cdot\bar{x} < c < p\cdot x$ for every $x \in K$. Then $\{z \in \mathbb{R}^{L}: p\cdot z \geq c\}$ is a half space that includes $K$ but does not contain $\bar{x}$. Hence $\bar{x} \notin A$. Thus $K \supset A$.

**3.F.2**　If $K$ is not a convex set, then there exists $x \in K$ and $y \in K$ such that $(1/2)x + (1/2)y \notin K$, as depicted in the figure below. The intersection of all the half-spaces containing $K$ (which also means containing $x$ and $y$) will contain the point $(1/2)x + (1/2)y$, since half-spaces are convex and the intersection of convex sets is convex. Therefore, the point $(1/2)x + (1/2)y$ cannot be separated from $K$.

![Figure 3.F.2](../images/chapter3/fig3F2-nonconvex-separation.png)

*Figure 3.F.2*

　As for the second statement, if $K$ is not convex, then there exist $x \in K$, $y \in K$, and $\alpha \in [0,1]$ such that $\alpha x + (1 - \alpha)y \notin K$. Since every half space that includes $K$ also contains $\alpha x + (1 - \alpha)y$, it cannot be separated from $K$.

**3.G.1**　Since the identity $v(p,e(p,u)) = u$ holds for all $p$, differentiation with respect to $p$ yields

　$$\nabla_p v(p,e(p,u)) + (\partial v(p,e(p,u))/\partial w)\nabla_p e(p,u) = 0.$$

　By Roy's identity,

　$$(\partial v(p,e(p,u))/\partial w)(- x(p,e(p,u)) + \nabla_p e(p,u)) = 0.$$

　By $\partial v(p,e(p,u))/\partial w > 0$ and $h(p,u) = x(p,e(p,u))$, we obtain $h(p,u) = \nabla_p e(p,u)$.

**3.G.2**　From Examples 3.D.1 and 3.E.1, for the utility function $u(x) = x_1^{\alpha} x_2^{1-\alpha}$, we obtain

　$$D_w x(p,w) = \begin{bmatrix} \alpha/p_1 \\ (1 - \alpha)/p_2 \end{bmatrix},$$

　$$D_p x(p,w) = \begin{bmatrix} -\alpha w/p_1^2 & 0 \\ 0 & -(1 - \alpha)w/p_2^2 \end{bmatrix},$$

　$$\nabla e(p,u) = u(p_1/\alpha)^{\alpha}(p_2/(1 - \alpha))^{1-\alpha}\begin{bmatrix} \alpha/p_1 \\ (1 - \alpha)/p_2 \end{bmatrix},$$

　$$D_p e(p,u) = D_p h(p,u) = u(p_1/\alpha)^{\alpha}(p_2/(1 - \alpha))^{1-\alpha}\begin{bmatrix} -\alpha(1 - \alpha)/p_1^2 & \alpha(1 - \alpha)/p_1 p_2 \\ \alpha(1 - \alpha)/p_1 p_2 & -\alpha(1 - \alpha)/p_2^2 \end{bmatrix}.$$

　The indirect utility function for $u(x) = x_1^{\alpha} x_2^{1-\alpha}$ is

　$$v(p,w) = (p_1/\alpha)^{\alpha}(p_2/(1 - \alpha))^{1-\alpha}w.$$

　(Note here that the indirect utility function obtained in Example 3.D.2 is for the utility function $u(x) = \alpha \ln x_1 + (1 - \alpha)\ln x_2$.) Thus

　$$\nabla_p v(p,w) = v(p,w)(-\alpha/p_1, -(1 - \alpha)/p_2),$$

　$$\nabla_w v(p,w) = v(p,w)/w.$$

　Hence:

　$$h(p,u) = \nabla_p e(p,u),$$

　$$D_p^2 e(p,u) = D_p h(p,u), \text{ which is negative semidefinite and symmetric},$$

　$$D_p h(p,u)p = 0,$$

　$$D_p h(p,u) = D_p x(p,w) + D_w x(p,w)x(p,w)^T,$$

　$$x_\ell(p,w) = - (\partial v(p,u)/\partial p_\ell)/(\partial v(p,u)/\partial w).$$

**3.G.3**　(a) Suppose that $\alpha + \beta + \gamma = 1$. Note that

　$$\ln u(x) = \alpha \ln(x_1 - b_1) + \beta \ln(x_2 - b_2) + \gamma \ln(x_3 - b_3).$$

　By the first-order condition of the EMP,

　$$h(p,u) = (b_1,b_2,b_3) + u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\alpha/p_1,\beta/p_2,\gamma/p_3).$$

　Plug this into $p\cdot h(p,u)$, then we obtain the expenditure function

　$$e(p,u) = p\cdot b + u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma},$$

　where $p\cdot b = p_1b_1 + p_2b_2 + p_3b_3$.

　To check the homogeneity of the expenditure function,

　$$e(\lambda p,u) = \lambda p\cdot b + u(\lambda p_1/\alpha)^{\alpha}(\lambda p_2/\beta)^{\beta}(\lambda p_3/\gamma)^{\gamma} = \lambda p\cdot b + \lambda u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma} = \lambda e(p,u).$$

　To check the monotonicity, assume $b_1 \geq 0$, $b_2 \geq 0$, and $b_3 \geq 0$. Then

　$$\partial e(p,u)/\partial u = (p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma} > 0,$$

　$$\partial e(p,u)/\partial p_1 = b_1 + u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\alpha/p_1) > 0,$$

　$$\partial e(p,u)/\partial p_2 = b_2 + u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\beta/p_2) > 0,$$

　$$\partial e(p,u)/\partial p_3 = b_3 + u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\gamma/p_3) > 0.$$

　To check the concavity, we can show that $D_p^2 e(p,u)$ is equal to

　$$u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}\begin{bmatrix} -\alpha(1 - \alpha)/p_1^2 & \alpha\beta/p_1p_2 & \alpha\gamma/p_1p_3 \\ \alpha\beta/p_1p_2 & -\beta(1 - \beta)/p_2^2 & \beta\gamma/p_2p_3 \\ \alpha\gamma/p_1p_3 & \beta\gamma/p_2p_3 & -\gamma(1 - \gamma)/p_3^2 \end{bmatrix}$$

　and then apply the condition in Exercise 2.F.9 to show that $D_p^2 e(p,u)$ is negative semidefinite. An alternative way is to only calculate the $2 \times 2$ submatrix obtained from $D_p^2 e(p,u)$ by deleting the last row and the last column and apply the condition in Exercise 2.F.9 to show that it is negative definite. Then note that the homogeneity implies that $D_p^2 e(p,u)p = 0$. Hence we can apply Theorem M.D.4(iii) to conclude that $D_p^2 e(p,u)$ is negative semidefinite. The continuity follows from the functional form.

　To check the homogeneity of the Hicksian demand function,

　$$h(\lambda p,u) = (b_1,b_2,b_3) + u(\lambda p_1/\alpha)^{\alpha}(\lambda p_2/\beta)^{\beta}(\lambda p_3/\gamma)^{\gamma}(\alpha/\lambda p_1,\beta/\lambda p_2,\gamma/\lambda p_3)$$

　$$= (b_1,b_2,b_3) + u\lambda^{\alpha+\beta+\gamma-1}(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\alpha/p_1,\beta/p_2,\gamma/p_3)$$

　$$= h(p,u).$$

　To check no excess utility,

　$$u(h(p,u)) = u(p_1/\alpha)^{\alpha}(p_2/\beta)^{\beta}(p_3/\gamma)^{\gamma}(\alpha/p_1)^{\alpha}(\beta/p_2)^{\beta}(\gamma/p_3)^{\gamma} = u.$$

　The uniqueness is obvious.

　(b) We calculated the derivatives $\partial e(p,u)/\partial p_\ell$ in (a). If we compare them with $h_\ell(p,u)$, then we can immediately see $\partial e(p,u)/\partial p_\ell = h_\ell(p,u)$.

　(c) By (b), $D_p h(p,u) = D_p^2 e(p,u)$. In (a), we calculated $D_p^2 e(p,u)$. In Exercise 3.D.6, we showed

　$$x(p,w) = (b_1,b_2,b_3) + (w - p\cdot b)(\alpha/p_1,\beta/p_2,\gamma/p_3)$$

　and hence $D_w x(p,w) = (\alpha/p_1,\beta/p_2,\gamma/p_3)$ and

　$$D_p x(p,w) = - (w - p\cdot b)\begin{bmatrix} \alpha/p_1^2 & 0 & 0 \\ 0 & \beta/p_2^2 & 0 \\ 0 & 0 & \gamma/p_3^2 \end{bmatrix} - \begin{bmatrix} \alpha/p_1 \\ \beta/p_2 \\ \gamma/p_3 \end{bmatrix}(b_1,b_2,b_3).$$

　Using these results, we can verify the Slutsky equation.

　(d) Use $D_p h(p,u) = D_p^2 e(p,u)$ and the explicit expression of $D_p^2 e(p,u)$ in (a).

　(e) This follows from $S(p,u) = D_p h(p,u) = D_p^2 e(p,u)$ and (a), in which we showed that $D_p^2 e(p,u)$ is negative semidefinite and has rank 2.

**3.G.4**　(a) Let $a > 0$ and $b \in \mathbb{R}$. Define $\tilde{u}: \mathbb{R}^L_{+} \rightarrow \mathbb{R}$ by $\tilde{u}(x) = au(x) + b$ and, for each $\ell$, $\tilde{u}_\ell: \mathbb{R}_{+} \rightarrow \mathbb{R}$ by $\tilde{u}_\ell(x_\ell) = au_\ell(x_\ell) + b/L$. Then

　$$\tilde{u}(x) = a\sum_\ell u_\ell(x_\ell) + b = \sum_\ell(au_\ell(x_\ell) + b/L) = \sum_\ell \tilde{u}_\ell(x_\ell).$$

　Thus any linear (to be exact, affine) transformation of a separable utility function is again separable.

　Next, we prove that if a monotone transformation of a separable utility function is again separable, then the monotone transformation must be linear (affine). To do this, let's assume that each $u_\ell(\cdot)$ is continuous and strongly monotone. Then, for each $\ell$, the range $u_\ell(\mathbb{R}_{+})$ is a half-open interval. So let $u_\ell(\mathbb{R}_{+}) = [a_\ell,b_\ell)$, where $b_\ell$ may be $+\infty$. Define $c_\ell = b_\ell - a_\ell > 0$, $a = \sum_\ell a_\ell$, $b = \sum_\ell b_\ell$, and $c = \sum_\ell c_\ell$. (If some $b_\ell$ is equal to $+\infty$, then $b$ and $c$ are $+\infty$ as well.) Then $u(\mathbb{R}^L_{+}) = [a,b)$. Suppose that $f: [a,b) \rightarrow \mathbb{R}$ is strongly monotone and the utility function $\tilde{u}(\cdot)$ defined by $\tilde{u}(x) = f(u(x))$ is separable. To simplify the proof, let's assume that $f(\cdot)$ is differentiable. Define $g: [0,c) \rightarrow \mathbb{R}$ by

　$$g(v) = f(v + a) - f(a),$$

　then $g(0) = 0$, $g(\cdot)$ is differentiable, and

　$$g(u(x) - u(0)) = f(u(x)) - f(u(0))$$

　for every $x \in \mathbb{R}^L_{+}$. Thus, in order to prove that $f(\cdot)$ is linear (affine), it is sufficient to prove that $g(\cdot)$ is linear. For this, it is sufficient to show that the first-order derivatives $g'(v)$ do not depend on the choice of $v \in [0,c)$.

　To this end, we shall first prove that if $v_\ell \in [0,c_\ell)$ for each $\ell$, then

　$$g(\sum_\ell v_\ell) = \sum_\ell g(v_\ell).$$

　For this, it is sufficient to prove that

　$$g(u(x) - u(0)) = \sum_\ell g(u_\ell(x_\ell) - u_\ell(0))$$

　for every $x \in \mathbb{R}^L_{+}$. In fact, by the separability assumption, for each $\ell$, there exists a monotone utility function $\tilde{u}_\ell(\cdot)$ such that $\tilde{u}(x) = \sum_\ell \tilde{u}_\ell(x_\ell)$ for every $x \in \mathbb{R}^L_{+}$. Fix an $x \in \mathbb{R}^L_{+}$ and, for each $\ell$, define $y^\ell \in \mathbb{R}^L_{+}$ by $y^\ell_\ell = x_\ell$ and $y^\ell_k = 0$ for any $k \neq \ell$. Since $\tilde{u}(y^\ell) = f(u(y^\ell))$,

　$$\tilde{u}_\ell(x_\ell) + \sum_{k \neq \ell}\tilde{u}_k(0) = f(u_\ell(x_\ell) + \sum_{k \neq \ell}u_k(0)).$$

　Subtracting $\sum_{k=1}^L\tilde{u}_k(0) = \tilde{u}(0) = f(u(0))$ from both sides and noticing that $u_\ell(x_\ell) + \sum_{k \neq \ell}u_k(0) = u_\ell(x_\ell) - u_\ell(0) + \sum_{k=1}^L u_k(0)$, we obtain

　$$\tilde{u}_\ell(x_\ell) - \tilde{u}_\ell(0) = g(u_\ell(x_\ell) - u_\ell(0)).$$

　Summing over $\ell$, we obtain

　$$\sum_\ell \tilde{u}_\ell(x_\ell) - \sum_\ell \tilde{u}_\ell(0) = \sum_\ell g(u_\ell(x_\ell) - u_\ell(0)).$$

　Since

　$$\sum_\ell \tilde{u}_\ell(x_\ell) - \sum_\ell \tilde{u}_\ell(0) = \tilde{u}(x) - \tilde{u}(0) = f(u(x)) - f(u(0)) = g(u(x) - u(0)),$$

　we have

　$$g(u(x) - u(0)) = \sum_\ell g(u_\ell(x_\ell) - u(0)).$$

　We have thus proved that $g(\sum_\ell v_\ell) = \sum_\ell g(v_\ell)$.

　To prove that the $g'(v)$ do not depend on the choice of $v \in [0,c)$, note first that if $v_\ell \in [0,c_\ell)$ for each $\ell$ and $v = \sum_\ell v_\ell \in [0,c)$, then $g'(v) = g'(v_\ell)$ for each $\ell$. This can be established by differentiating both sides of $g(\sum_\ell v_\ell) = \sum_\ell g(v_\ell)$ with respect to $v_\ell$.

　So let $v \in [0,c)$ and $v' \in [0,c)$, then, for each $\ell$, there exist $v_\ell \in [0,c_\ell)$ and $v'_\ell \in [0,c_\ell)$ such that $v = \sum_\ell v_\ell$ and $v' = \sum_\ell v'_\ell$. Then $g'(v) = g'(v_1)$ and $g'(v') = g'(v'_1)$. Now, for some $\bar{v}_2 \in [0,c_2)$, consider $v_1 + \bar{v}_2 \in [0,c)$ and $v'_1 + \bar{v}_2 \in [0,c)$. Then

　$$g'(v_1) = g'(v_1 + \bar{v}_2) = g'(\bar{v}_2),$$

　$$g'(v'_1) = g'(v'_1 + \bar{v}_2) = g'(\bar{v}_2).$$

　Thus $g'(v_1) = g'(v'_1)$ and hence $g'(v) = g'(v')$.

　Note that the above proof by means of derivatives is underlain by the cardinal property of additively separable utility function, which is that, when moving from one commodity vector to another, if the loss in utility from some commodity is exactly compensated by the gain in utility from another, then this must be the case for any of its monotone transformations resulting in another additively separable utility function. (This fact is often much more shortly put into as: utility differences matter.) For example, consider $x \in \mathbb{R}^L_{+}$ and $x' \in \mathbb{R}^L_{+}$ such that $u_1(x_1) - u_1(x'_1) = u_2(x'_2) - u_2(x_2) > 0$ and $x_\ell = x'_\ell$ for every $\ell \geq 3$. Since $u_1(x_1) + u_2(x_2) = u_1(x'_1) + u_2(x'_2)$, the separability implies that $u(x) = u(x')$. By the equality $g(\sum_\ell v_\ell) = \sum_\ell g(v_\ell)$,

　$$g(u_1(x_1) - u_1(0)) + g(u_2(x_2) - u_2(0)) = g(u_1(x'_1) - u_1(0)) + g(u_2(x'_2) - u_2(0)).$$

　Hence

　$$g(u_1(x_1) - u_1(0)) - g(u_1(x'_1) - u_1(0)) = g(u_2(x'_2) - u_2(0)) - g(u_2(x_2) - u_2(0)).$$

　We have shown that, under the differentiability assumption, if this holds for every $x_1$, $x_2$, $x'_1$, and $x'_2$, then $g(\cdot)$ must be linear.

　(b) Define $S = \{1,\ldots,L\}$ and let $T$ be a subset of $S$. The commodity vectors for those in $S$ are represented by $z_1 = (z_\ell)_{\ell \in T} \in \mathbb{R}^{\#T}_{+}$ and the like, and the commodity vectors for those outside $S$ are represented by $z_2 = (z_\ell)_{\ell \notin T} \in \mathbb{R}^{L-\#T}_{+}$ and the like. We shall prove that for every $z_1 \in \mathbb{R}^{\#T}_{+}$, $z'_1 \in \mathbb{R}^{\#T}_{+}$, $z_2 \in \mathbb{R}^{L-\#T}_{+}$, and $z'_2 \in \mathbb{R}^{L-\#T}_{+}$, $(z_1,z_2) \succsim (z'_1,z_2)$ if and only if $(z_1,z'_2) \succsim (z'_1,z'_2)$. In fact, since $u(\cdot)$ represents $\succsim$, $(z_1,z_2) \succsim (z'_1,z_2)$ if and only if

　$$\sum_{\ell \in T}u_\ell(z_\ell) + \sum_{\ell \notin T}u_\ell(z_\ell) \geq \sum_{\ell \in T}u_\ell(z'_\ell) + \sum_{\ell \notin T}u_\ell(z_\ell).$$

　Likewise, $(z_1,z'_2) \succsim (z'_1,z'_2)$ if and only if

　$$\sum_{\ell \in T}u_\ell(z_\ell) + \sum_{\ell \notin T}u_\ell(z'_\ell) \geq \sum_{\ell \in T}u_\ell(z'_\ell) + \sum_{\ell \notin T}u_\ell(z'_\ell).$$

　But both of these two inequalities are equivalent to

　$$\sum_{\ell \in T}u_\ell(z_\ell) \geq \sum_{\ell \in T}u_\ell(z'_\ell).$$

　Hence they are equivalent to each other.

　(c) Suppose that the wealth level $w$ increases and all prices remain unchanged. Then the demand for at least one good (say, good $\ell$) has to increase by the Walras' law. From (3.D.4) we know that $u'_k(x_k(p,w)) = (p_k/p_\ell)u'_\ell(x_\ell(p,w))$ for every $k = 1,\ldots,L$. Since $x_\ell(p,w)$ increased and $u_\ell(\cdot)$ is strictly concave, the right hand side will decrease. Hence, again since $u_k(\cdot)$ is strictly concave, $x_k(p,w)$ will have to increase. Thus all goods are normal.

　(d) The first-order condition of the UMP can be written as

　$$\lambda(p,w)p_\ell = \hat{u}'(x_\ell(p,w)),$$

　where the Lagrange multiplier $\lambda(p,w)$ is a differentiable function of $(p,w)$: This can be easily seen in the proof of the differentiability of Walrasian demand functions, which is contained in the Appendix.

　By differentiating the above first-order condition with respect to $p_\ell$, we obtain

　$$(\partial\lambda(p,w)/\partial p_\ell)p_\ell + \lambda(p,w) = \hat{u}''(x_\ell(p,w))(\partial x_\ell(p,w)/\partial p_\ell).$$

　By differentiating the above first-order condition with respect to $p_k$ ($k \neq \ell$), we obtain

　$$(*) \qquad (\partial\lambda(p,w)/\partial p_k)p_\ell = \hat{u}''(x_\ell(p,w))(\partial x_\ell(p,w)/\partial p_k).$$

　Thus

　$$d[p\cdot x(p,w)]/dp_k$$

　$$= d[\sum_\ell p_\ell x_\ell(p,w)]/dp_k$$

　$$= x_k(p,w) + p_k(\partial x_k(p,w)/\partial p_k) + \sum_{\ell \neq k}p_\ell(\partial x_\ell(p,w)/p_k).$$

　$$= x_k(p,w) + \frac{(\partial\lambda(p,w)/\partial p_k)p_k^2 + \lambda(p,w)p_k}{\hat{u}''(x_k(p,w))} + \sum_{\ell \neq k}\frac{(\partial\lambda(p,w)/\partial p_k)p_\ell^2}{\hat{u}''(x_\ell(p,w))}$$

　$$= x_k(p,w) + \frac{\lambda(p,w)p_k}{\hat{u}''(x_k(p,w))} + (\partial\lambda(p,w)/\partial p_k)\sum_\ell\frac{p_\ell^2}{\hat{u}''(x_\ell(p,w))}.$$

　By the first-order condition, $\lambda(p,w)p_k = \hat{u}'(x_k(p,w))$ and hence this equals

　$$\frac{\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))}\left(\frac{x_k(p,w)\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))} + 1\right) + (\partial\lambda(p,w)/\partial p_k)\sum_\ell\frac{p_\ell^2}{\hat{u}''(x_\ell(p,w))}.$$

　By Walras' law, this equals zero. By the strong monotonicity and the strict concavity, $\frac{\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))} < 0$ and $\sum_\ell\frac{p_\ell^2}{\hat{u}''(x_\ell(p,w))} < 0$. By the assumption on $\hat{u}(\cdot)$, $\frac{x_k(p,w)\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))} + 1 > 0$. Hence

　$$\frac{\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))}\left(\frac{x_k(p,w)\hat{u}'(x_k(p,w))}{\hat{u}''(x_k(p,w))} + 1\right) < 0.$$

　We must thus have $\partial\lambda(p,w)/\partial p_k < 0$. Hence, by $(*)$, $\partial x_\ell(p,w)/\partial p_k > 0$.

**3.G.5**　(a) We shall show the following two statements: First, if $(x^*,z^*)$ is a solution to

　$$\mathrm{Max}_{(x,z)}\ \tilde u(x,z)\ \text{s.t.}\ p\cdot x + \alpha z \le w,$$

　then there exists $y^*$ such that $q_0\cdot y^* \le z^*$ and $(x^*,y^*)$ is a solution to

　$$\mathrm{Max}_{(x,y)}\ u(x,y)\ \text{s.t.}\ p\cdot x + (\alpha q_0)\cdot y \le w;$$

　second, if $(x^*,y^*)$ is a solution to

　$$\mathrm{Max}_{(x,y)}\ u(x,y)\ \text{s.t.}\ p\cdot x + (\alpha q_0)\cdot y \le w,$$

　then $(x^*,q_0\cdot y^*)$ is a solution to

　$$\mathrm{Max}_{(x,z)}\ \tilde u(x,z)\ \text{s.t.}\ p\cdot x + \alpha z \le w.$$

　Suppose first that $(x^*,z^*)$ is a solution to $\mathrm{Max}_{(x,z)}\ \tilde u(x,z)$ s.t. $p\cdot x + \alpha z \le w$. Then, by the definition of $\tilde u(\cdot)$, there exists $y^*$ such that $q_0\cdot y^* \le z^*$ and $u(x^*,y^*) = \bar u(x^*,z^*)$. Let $(x,y)$ satisfy $p\cdot x + (\alpha q_0)\cdot y \le w$. Then

　$$u(x,y) \le \tilde u(x,q_0\cdot y) \le u(x^*,z^*) = u(x^*,y^*),$$

　where the first inequality follows from the definition of $\tilde u(\cdot)$ and the second inequality follows from $p\cdot x + \alpha(q_0\cdot y) = p\cdot x + (\alpha q_0)\cdot y \le w$ and the definition of $(x^*,z^*)$. The first statement is thus established.

　As for the second one, suppose that $(x^*,y^*)$ is a solution to $\mathrm{Max}_{(x,y)}$ $u(x,y)$ s.t. $p\cdot x + (\alpha q_0)\cdot y \le w$. For every $y$, if $q_0\cdot y \le q_0\cdot y^*$, then

　$$p\cdot x^* + (\alpha q_0)\cdot y = p\cdot x^* + \alpha(q_0\cdot y) \le p\cdot x^* + \alpha(q_0\cdot y^*) \le w.$$

　Hence $u(x^*,y) \le u(x^*,y^*)$. Thus $u(x^*,y^*) = \tilde u(x^*,q_0\cdot y^*)$. Now let $(x,z)$ satisfy $p\cdot x + \alpha z \le w$. Then there exists $y$ such that $q_0\cdot y \le z$ and $u(x,y) = \tilde u(x,z)$.

　Thus $p\cdot x + (\alpha q_0)\cdot y = p\cdot x + \alpha(q_0\cdot y) \le p\cdot x + \alpha z \le w$. Hence

　$$\tilde u(x,z) = u(x,y) \le u(x^*,y^*) = \tilde u(x^*,q_0\cdot y^*).$$

　(b) (c) These are immediate consequences of the fact that the Walrasian demand functions and the Hicksian demand functions are derived in the standard way, by taking $\tilde u(\cdot)$ to be the (primitive) direct utility function.

**3.G.6**　(a) By applying Walras' law, we obtain $x_3 = (w - x_1 p_1 - x_2 p_2)/p_3$.

　(b) Yes. In fact, for every $\lambda > 0$,

　$$100 - 5\lambda p_1/\lambda p_3 + \beta\lambda p_2/\lambda p_3 + \delta\lambda w/\lambda p_3 = 100 - 5p_1/p_3 + \beta p_2/p_3 + \delta w/p_3,$$

　$$\alpha + \beta\lambda p_1/\lambda p_3 + \gamma\lambda p_2/\lambda p_3 + \delta\lambda w/\lambda p_3 = \alpha + \beta p_1/p_3 + \gamma p_2/p_3 + \delta w/p_3.$$

　(c) By Proposition 3.G.2 and 3.G.3, the Slutsky substitution matrix is symmetric. Thus

　$$\beta/p_3 + (\delta/p_3)(\alpha + \beta p_1/p_3 + \gamma p_2/p_3 + \delta w/p_3)$$

　$$= \beta/p_3 + (\delta/p_3)(100 - 5p_1/p_3 + \beta p_2/p_3 + \delta w/p_3).$$

　Hence by putting $p_3 = 1$ and rearranging terms, we obtain

　$$(\beta + \alpha\delta) + \beta\delta p_1 + \gamma\delta p_2 + \delta^2 w = (\beta + 100\delta) - 5\delta p_1 + \beta\delta p_2 + \delta^2 w.$$

　Since this equality must hold for all $p_1$, $p_2$ and $w$, we have

　$$\beta + \alpha\delta = \beta + 100\delta,\ \beta\delta = -5\delta,\ \gamma\delta = \beta\delta.$$

　Hence $\alpha = 100$, $\beta = -5$, and $\gamma = -5$. Therefore,

　$$x_1 = x_2 = 100 - 5p_1/p_3 + 5p_2/p_3 + \delta w/p_3.$$

　Recall also that all diagonal entries of the Slutsky matrix must be nonpositive. We shall now derive from this fact that $\delta = 0$. Let $p_3 = 1$, then the first diagonal element is equal to

　$$-5 + \delta(100 - 5p_1 + 5p_2) + \delta^2 w.$$

　If $\delta \ne 0$, then $\delta^2 > 0$ and hence we can always find $(p_1,p_2,w)$ such that the above value is positive. We must thus have $\delta = 0$. In conclusion,

　$$x_1 = x_2 = 100 - 5p_1/p_3 + 5p_2/p_3.$$

　(d) Since $x_1 = x_2$ for all prices, the consumer's indifference curves in the $(x_1,x_2)$-plane must be L-shaped ones, with kinks on the diagonal. (So the restricted preference is the Leontief one.) They are depicted in the following figure.

　![Figure 3.G.6(d)](../images/chapter3/fig3G6d-leontief-indifference.png)

　*Figure 3.G.6(d)*

　(e) By (d), for a fixed $x_3$, the preference for goods 1 and 2 can be represented by $\min(x_1,x_2)$. Moreover, there is no wealth effect on the demands for goods 1 and 2. We must thus have

　$$u(x_1,x_2,x_3) = \min(x_1,x_2) + x_3$$

　or a monotone transformation of this.

**3.G.7**　By the first-order condition of the UMP, there exists $\lambda > 0$ such that $\lambda g(x) = \nabla u(x)$. Premultiply both sides by $x$, then $\lambda x\cdot g(x) = x\cdot\nabla u(x)$. By Walras' law, $x\cdot g(x) = 1$ and hence $\lambda = x\cdot\nabla u(x)$. Thus

　$$g(x) = \lambda^{-1}\nabla u(x) = \frac{1}{x\cdot\nabla u(x)}\nabla u(x).$$

　By Exercise 3.D.8, we have $\partial v(p,1)/\partial w = -p\cdot\nabla_p v(p,1)$. By Proposition 3.G.4,

　$$x(p) = -\frac{1}{\partial v(p,1)/\partial w}\nabla_p v(p,1) = \frac{1}{p\cdot\nabla_p v(p,1)}\nabla_p v(p,1).$$

**3.G.8**　Differentiate the equality $v(p,\alpha w) = v(p,w) + \ln\alpha$ with respect to $\alpha$ and evaluate at $\alpha = 1$, then we obtain $(\partial v(p,w)/\partial w)w = 1$. Hence $\partial v(p,1)/\partial w = 1$.

　By Proposition 3.G.4, $x(p,1) = -\nabla_p v(p,1)$.

**3.G.9**　Let $p \gg 0$ and $w > 0$. All the functions and derivatives below are evaluated at $(p,w)$.

　By differentiating Roy's identity with respect to $p_k$, we obtain

　$$\partial x_\ell/\partial p_k = \frac{(\partial^2 v/\partial p_\ell \partial p_k)(\partial v/\partial w) - (\partial v/\partial p_\ell)(\partial^2 v/\partial p_\ell \partial w)}{(\partial v/\partial w)^2}.$$

　Or, in the matrix notation,

　$$D_p x = -\frac{1}{(\nabla_w v)^2}(\nabla_w v D_p^2 v - \nabla_p v D_p \nabla_w v) \in \mathbb{R}^{L\times L}.$$

　(Recall that $\nabla_p v$ is a column vector of $\mathbb{R}^L$, and $D_p v$ and $D_p \nabla_w v$ are row vectors of $\mathbb{R}^L$ (Section M.A).) By differentiating Roy's identity with respect to $w$, we obtain

　$$\partial x_\ell/\partial w = \frac{(\partial^2 v/\partial p_\ell \partial w)(\partial v/\partial w) - (\partial v/\partial p_\ell)(\partial^2 v/\partial w^2)}{(\partial v/\partial w)^2}.$$

　Or, in matrix notation,

　$$D_w x = -\frac{1}{(\nabla_w v)^2}(\nabla_w v \nabla_p \nabla_w v - \nabla_w^2 v \nabla_p v) \in \mathbb{R}^L.$$

　Hence

　$$S = -\frac{1}{(\nabla_w v)^2}(\nabla_w v D_p^2 v - \nabla_p v D_p \nabla_w v - (\nabla_w v \nabla_p \nabla_w v)(\frac{1}{\nabla_w v}D_p v) + \nabla_w^2 v \nabla_p v(\frac{1}{\nabla_w v}D_p v))$$

　$$= -\frac{1}{(\nabla_w v)^2}(\nabla_w v D_p^2 v - (\nabla_p v D_p \nabla_w v + \nabla_p \nabla_w v D_p v) + \frac{\nabla_w^2 v}{\nabla_w v}\nabla_p v D_p v).$$

　It is noteworthy that we can know directly from Roy's identity and this equality that the Slutsky matrix $S$ has all the properties stated in Proposition 3.G.2. To see this, note first that both $\nabla_p v(p,w)$ and $\nabla_w v(p,w)$ are homogeneous of degree $-1$ in $(p,w)$ by Theorem M.B.1. Hence $x(p,w)$ is homogeneous of degree $0$ (where we are regarding Roy's identity as defining $x(p,w)$ from $\nabla_p v(p,w)$ and $\nabla_w v(p,w)$). Thus (2.E.2) follows, as proved in Proposition 2.E.1. On the other hand, by Exercise 3.D.8, $p\cdot x(p,w) = w$. Hence, as proved in Propositions 2.E.2 and 2.E.3, this implies (2.E.5) and (2.E.7). Now, as proved in Exercise 2.F.7, (2.E.2), (2.E.5), and (2.E.7) together imply that $S(p,w)p = 0$ and $p\cdot S(p,w) = 0$.

　The matrix $S(p,w)$ is symmetric because $D_p^2 v$, $\nabla_p v D_p \nabla_w v + \nabla_p \nabla_w v D_p v$, and $\nabla_p \nabla_p v$ are symmetric. The negative semidefiniteness can be shown in the following way. Since $v(\cdot)$ is quasiconvex, for every price-wealth pair $(q,b)$, if $D_p v q + \nabla_w v b = 0$, then $(q,b)\cdot D^2 v(q,b) \geq 0$ (Theorem M.C.4). But $D_p v q + \nabla_w v b = 0$ if and only if $b = - D_p v q/\nabla_w v$. Plug this into $(q,b)\cdot D^2 v(q,b)$, then

　$$q\cdot D_p^2 v q + 2b(D_p \nabla_w v q) + \nabla_w^2 v b^2$$

　$$= q\cdot D_p^2 v q - \frac{2D_p \nabla_w v q}{\nabla_w v}D_p v q + \nabla_w^2 v\frac{(D_p v q)^2}{(\nabla_w v)^2}$$

　$$= \frac{1}{\nabla_w v}((\nabla_w v)(q\cdot D_p^2 v q) - 2(D_p \nabla_w v q)(D_p v q) + \nabla_w^2 v\frac{(D_p v q)^2}{(\nabla_w v)^2}).$$

　Hence the quasiconvexity of $v(\cdot)$ implies that the above expression is nonnegative for every $q$. On the other hand,

　$$q\cdot S(p,w)q = -\frac{1}{(\nabla_w v)^2}((\nabla_w v)(q\cdot D_p^2 v q) - 2(D_p \nabla_w v q)(D_p v q) + \nabla_w^2 v\frac{(D_p v q)^2}{(\nabla_w v)^2}).$$

　Thus $q\cdot S(p,w)q \leq 0$. Therefore $S(p,w)$ is negative semidefinite.

**3.G.10**　We shall prove that $a(p)$ is a constant function and $b(p)$ is homogeneous of degree $-1$, quasiconvex, and satisfies $b(p) \geq 0$ and $\nabla b(p) \leq 0$ for every $p \gg 0$.

　We shall first prove that $a(p)$ must be homogeneous of degree zero. Since $v(p,w)$ is homogeneity of degree zero, we must have $a(\lambda p) + b(\lambda p)\lambda w = a(p) + b(p)w$ for all $p \gg 0$, $w \geq 0$, and $\lambda > 0$. If there are $p$ and $\lambda$ for which $a(\lambda p) \neq a(p)$, then this constitutes an immediate contradiction with $w = 0$. Thus $a(p)$ is homogeneous of degree zero.

　Next, we show by contradiction that $\nabla a(p) \leq 0$ for every $p \gg 0$. Since $v(p,w)$ is nonincreasing in $p$, we must have $\nabla a(p) + \nabla b(p)w \leq 0$ for every $p \gg 0$ and $w \geq 0$. If there are $p \gg 0$ and $\ell$ for which $\partial a(p)/\partial p_\ell > 0$, then this constitutes an immediate contradiction with $w = 0$. Thus $a(p) \leq 0$ for every $p \gg 0$.

　We shall now prove that the only function $a(p)$ that is homogeneous of degree zero and satisfies $\nabla a(p) \leq 0$ for every $p \gg 0$ is a constant function. In fact, by differentiating both sides of $a(\lambda p) = a(p)$ with respect to $\lambda$ and evaluating them at $\lambda = 1$, we obtain $\nabla a(p)p = 0$. Since $p \gg 0$ and $\nabla a(p) \leq 0$, we must have $\nabla a(p) = 0$. Hence $a(p)$ must be constant.

　Given this result, the homogeneity of $v(p,w)$ implies that $b(p)$ is homogeneous of degree $-1$. Since $v(p,w)$ is quasiconvex, so is $a(p)$ as a function of $p$. Finally, since $\nabla_p v(p,w) = \nabla b(p)w \leq 0$ and $\nabla_w v(p,w) = b(p)$, we must have $b(p) \geq 0$ and $\nabla b(p) \leq 0$ for every $p \gg 0$.

　This result implies that, up to a constant, $v(p,w) = b(p)w$ and hence, if the underlying utility function is quasiconcave, then it must be homogeneous of degree one. On the other hand, according to Exercise 3.D.4(b), if the underlying utility function is quasilinear with respect to good $1$, then, for all $w$ and $p \gg 0$ with $p_1 = 1$, $v(p,w)$ can be written in the form $\phi(p_2,\ldots,p_L) + w$. You will thus wonder why we have ended up excluding this quasilinear case. The reason is that, when we derived $v(p,w) = \phi(p) + w$, we assumed that the consumption set is $(-\infty,\infty) \times \mathbb{R}^{L-1}_{+}$. Thus $x_1(p,w)$ can be negative and, if so, then $\partial v(p,w)/\partial p_1$ is positive, which we excluded at the beginning of our analysis, following Proposition 3.D.3. (Note that, when we established $\partial v(p,w)/\partial p_\ell \leq 0$ in Proposition 3.D.3, we assumed that the consumption set is $\mathbb{R}^L_{+}$.) As $x_1(p,w)$ is positive for sufficiently large $w > 0$, the quasilinear case could be accommodated in our analysis if we assume that the inequality $\partial v(p,w)/\partial p_\ell \leq 0$ applies only for sufficiently large $w > 0$. (In this case, we can show that $a(p)$ is homogeneous of degree zero, and $b(p)$ is homogeneous of degree $-1$, quasiconvex, and satisfies $b(p) \geq 0$ and $\nabla b(p) \leq 0$ for every $p \gg 0$.)

**3.G.11**　Suppose that $v(p,w) = a(p) + b(p)w$. By Roy's identity,

　$$x(p,w) = -(1/b(p))\nabla_p a(p) - (w/b(p))\nabla_p b(p).$$

　Thus the wealth expansion path is linear in the direction of $\nabla_p b(p)$ and intercept $(-1/b(p))\nabla_p a(p)$.

**3.G.12**　Note first that, according to Exercise 3.G.11, the wealth expansion path is linear in the direction of $\nabla_p b(p)$ and intercept $(-1/b(p))\nabla_p a(p)$.

　If the underlying preference is homothetic, then $(-1/b(p))\nabla_p a(p) = 0$. Hence $a(p)$ must be a constant function. If the underlying utility function is homogeneous of degree one in $w$, then $v(p,w)$ must be homogeneous of degree one in $w$ by Exercise 3.D.3(a). Hence $a(p) = 0$ for every $p \gg 0$.

　If the preference is quasilinear in good 1, then please first go back to the proviso given at the end of the answer to Exercise 3.G.10. After doing so, note that, since the demand for goods $2,\ldots,L$ do not depend on $w$,

　$$(-1/b(p))\nabla_p b(p) = (-1/p_1,0,\ldots,0),$$

　or $(\partial b(p)/\partial p_1)/b(p) = 1/p_1$ and $\partial b(p)/\partial p_\ell = 0$ for every $\ell > 1$. Hence $b(p) = \beta p_1^\rho + \gamma$ for some $\beta \neq 0$, $\rho \neq 0$, and $\gamma \in \mathbb{R}$. But, by Exercise 3.G.10, $b(p)$ must be homogeneous of degree $-1$, positive, and nonincreasing. Hence $\rho = -1$, $\gamma = 0$, and $\beta > 0$. That is, $b(p) = \beta/p_1$ with $\beta > 0$. If the underlying utility function is in the quasilinear form $x_1 + \tilde{u}(x_2,\ldots,x_L)$, then, by Exercise 3.D.4(b), $v(p,w)$ must be written in the form $\phi(p_2,\ldots,p_L) + w$ for all $p \gg 0$ with $p_1 = 1$. Thus $\beta = 1$.

**3.G.13**　For each $i \in \{0,1,\ldots,n\}$, let $a_i$ be a differentiable function defined on the strictly positive orthant $\{p \in \mathbb{R}^L: p \gg 0\}$. Let $v(p,w) = \sum_{i=0}^{n} a_i(p)w^i$ be an indirect utility function. Denoting the corresponding Walrasian demand function by $x(p,w)$. By Roy's identity,

　$$x(p,w) = -\frac{1}{\nabla_w v(p,w)}\nabla_p v(p,w)$$

　$$= \frac{1}{\sum_{i=1}^{n} i a_i(p)w^{i-1}}\sum_{i=0}^{n} w^i \nabla a_i(p) = \sum_{i=0}^{n} \frac{w^i}{\sum_{j=1}^{n} j a_j(p)w^{j-1}}\nabla a_i(p).$$

　Hence, for any fixed $p$, the wealth expansion path is contained the linear subspace of $\mathbb{R}^L$ that is spanned by $\nabla a_0(p),\ldots,\nabla a_n(p)$.

　As for the interpretation, recall from Exercise 3.G.11 that an indirect utility function in the Gorman form exhibits linear wealth expansion curves. But the Gorman form is a polynomial of degree one on $w$ and a linear wealth expansion curve is contained in a linear subspace of dimension two. Hence the above result implies that the indirect utility functions that are polynomials on $w$ is a natural extension of the Gorman form.

**3.G.14**　Define $a, b, c, d, e$, and $f$ so that

　$$\begin{bmatrix} -10 & a & b \\ c & -4 & d \\ 3 & e & f \end{bmatrix}.$$

　Since the substitution matrix is symmetric, we know $b = 3$, $a = c$, and $e = d$. By Propositions 2.F.3, $p\cdot S(p,w) = 0$. Hence $p_1(-10) + p_2 c + p_3 3 = 0$. Thus $c = -4$ and $a = c = -4$. For the second column, $p_1(-4) + p_2(-4) + p_3 e = 0$.

　Hence $e = 2$ and $d = e = 2$. Finally, for the third column, we have $p_1 3 + p_2 2 + p_3 f = 0$. Thus $f = -7/6$. Hence we have

　$$\begin{bmatrix} -10 & -4 & 3 \\ -4 & -4 & 2 \\ 3 & 2 & -7/6 \end{bmatrix}.$$

　The matrix has all the properties of a substitution matrix, which are symmetry, negative semidefiniteness, $S(p,w)p = 0$, and $p\cdot S(p,w) = 0$. (For negative semidefiniteness, apply the determinant test of Exercise 2.F.10 and Theorem M.D.4(iii).)

**3.G.15**　(a)

　$$x(p_1,p_2,w) = \left(\frac{p_2 w}{p_1 p_2 + 4 p_1^2}, \frac{4 p_1 w}{4 p_1 p_2 + p_2^2}\right).$$

　(b)

　$$h(p_1,p_2,u) = \left(\left(\frac{p_2 u}{2(4 p_1 + p_2)}\right)^2, \left(\frac{p_1 u}{4 p_1 + p_2}\right)^2\right).$$

　(c)

　$$e(p_1,p_2,u) = \frac{p_1 p_2 u^2}{4(4 p_1 + p_2)}.$$

　It is then easy to show that $\nabla_p e(p_1,p_2,u) = h(p_1,p_2,u)$.

　(d)

　$$v(p_1,p_2,w) = 2(w/p_1 + 4 w/p_2)^{1/2}.$$

　To verify Roy's identity, use

　$$\partial v(p_1,p_2,w)/\partial p_1 = (w/p_1 + 4 w/p_2)^{-1/2}(-w/p_1^2),$$

　$$\partial v(p_1,p_2,w)/\partial p_2 = (w/p_1 + 4 w/p_2)^{-1/2}(-4 w/p_2^2),$$

　$$\partial v(p_1,p_2,w)/\partial w = (w/p_1 + 4 w/p_2)^{-1/2}(1/p_1 + 4/p_2).$$

**3.G.16**　(a) It is easy to check that

　$$\partial e(p,u)/\partial p_k = e(p,u)(\alpha_k + u\beta_k(\prod_\ell p_\ell^{\beta_\ell}))/p_k.$$

　Since $e(p,u)$ is nondecreasing in $p$, this must be nonnegative for all $(p,u)$. But, if $\alpha_k < 0$ and $\|p\|$ is sufficiently small, then this becomes negative. Also, if $\beta_k < 0$ and $\|p\|$ is sufficiently big, then this becomes negative.

　Therefore

　$$\alpha_k \geq 0 \text{ and } \beta_k \geq 0 \text{ for all } k. \tag{1}$$

　It is a little bit manipulation to show that

　$$e(\lambda p,u) = \lambda^{\sum_\ell \alpha_\ell} \exp((\sum_\ell \alpha_\ell \ln p_\ell) + \lambda^{\sum_\ell \beta_\ell} u(\prod_\ell p_\ell^{\beta_\ell})),$$

　$$\lambda e(p,u) = \lambda \exp((\prod_\ell p_\ell^{\alpha_\ell}) + u(\prod_\ell p_\ell^{\beta_\ell})).$$

　Since $e(p,u)$ is homogeneous of degree one with respect to $p$, they must be equal for every $(p,u)$ and $\lambda > 0$. Take, for example, $p = (1,\ldots,1)$ and $u = 1$. Then

　$$\log e(p,u) = (\sum_\ell \alpha_\ell)\log \lambda + \lambda^{\sum_\ell \beta_\ell},$$

　$$\log \lambda e(p,u) = \log \lambda + 1.$$

　They must be equal for every $\lambda > 0$. Therefore

　$$\sum_\ell \alpha_\ell = 1, \sum_\ell \beta_\ell = 0. \tag{2}$$

　Thus

　$$\sum_\ell \alpha_\ell = 1, \alpha_\ell \geq 0, \beta_\ell = 0.$$

　Hence the expenditure function now takes the simplified form:

　$$e(p,u) = (\exp u)(\prod_\ell p_\ell^{\alpha_\ell}); \sum_\ell \alpha_\ell = 1, \alpha_\ell \geq 0. \tag{3}$$

　This is increasing with respect to $u$ and concave in $p$.

　(b) By equation (3.E.1), $w = (\exp v(p,w))(\prod_\ell p_\ell^{\alpha_\ell})$. Hence

　$$v(p,w) = \log w - \sum_\ell \alpha_\ell \log p_\ell. \tag{4}$$

　(c) By differentiating $e(p,u)$ with respect to $p$, we obtain

　$$h(p,u) = e(p,u)(\alpha_1/p_1,\ldots,\alpha_L/p_L).$$

　Since $x(p,w) = h(p,v(p,w))$ and $e(p,v(p,w)) = w$,

　$$x(p,w) = w(\alpha_1/p_1,\ldots,\alpha_L/p_L). \tag{5}$$

　Use equations (3), (4), and (5) and follows the same method as in the answer to Exercise 3.G.2 to verify Roy's identity and the Slutsky equation.

**3.G.17**　[First printing errata: The minus sign at the beginning of the right-hand side of the indirect utility function should be deleted. That is, it should be

　$$v(p,w) = (w/p_2 + b^{-1}(ap_1/p_2 + a/b + c))\exp(-bp_1/p_2).$$

　Also, in (b), the minus sign in front of the first term of the right-hand side of the expenditure function should be deleted. That is, it should be

　$$e(p,u) = p_2 u \exp(bp_1/p_2) - (1/b)(ap_1 + ap_2/b + p_2 c).$$

　Finally, in (c), the minus sign in front of the first term of the right-hand side of the Hicksian function should be deleted. That is, it should be

　$$h(p,u) = u b \exp(bp_1/p_2) - a/b.]$$

　(a) Use

　$$\partial v(p,w)/\partial p_1 = -p_2^{-1}(ap_1/p_2 + bw/p_2 + c)\exp(-bp_1/p_2),$$

　$$\partial v(p,w)/\partial w = p_2^{-1}\exp(-bp_1/p_2),$$

　and apply Roy's formula.

　(b) According to (3.E.1), we can obtain the expenditure function by solving

　$$u = (e(p,u)/p_2 + b^{-1}(ap_1/p_2 + a/b + c))\exp(-bp_1/p_2).$$

　(c) Apply Proposition 3.G.1 to obtain the given Hicksian demand function for the first good.

**3.G.18**　We prove the assertion by contradiction. Suppose that there exist $\ell \in \{1,\ldots,L\}$ and $k \in \{1,\ldots,L\}$ such that there is no chain of substitutes connecting $\ell$ and $k$. Define $J = \{\ell\} \cup \{j \in \{1,\ldots,L\}:$ there is a chain of substitutes connecting $\ell$ and $j\}$. Since $\ell \in J$ and $k \notin J$, both $J$ and its complement $\{1,\ldots,L\}\backslash J$ are nonempty. Moreover, for any $j \in J$ and any $j' \notin J$, $\partial h_j(p,u)/\partial p_{j'} < 0$, because, otherwise, $j' \in J$.

　Let $u: \mathbb{R}^L_+ \to \mathbb{R}$ be the underlying utility function. Following the hint, as in Exercise 3.G.5, define $\tilde u: \mathbb{R}^2_+ \to \mathbb{R}$ by

　$$\tilde u(y_1,y_2) = \mathrm{Max}\{u(x): x \in \mathbb{R}^L_+, \sum_{j \in J} p_j x_j \leq y_1, \sum_{j \notin J} p_j x_j \leq y_2\}.$$

　Let $\bar h: \mathbb{R}^2_{++} \times \tilde u(\mathbb{R}^2_+) \to \mathbb{R}^2_+$ be the Hicksian demand function derived from $\tilde u(\cdot)$. That is, $\bar h(\alpha_1,\alpha_2,u) \in \mathbb{R}^2_+$ is the solution to

　$$\mathrm{Min}_{(y_1,y_2)} \alpha_1 y_1 + \alpha_2 y_2$$

　s.t.

　$$\tilde u(y_1,y_2) \geq u.$$

　Define $p(\alpha_1,\alpha_2) \gg 0$ by $p_j(\alpha_1,\alpha_2) = \alpha_1 p_j$ if $j \in J$ and $p_j(\alpha_1,\alpha_2) = \alpha_2 p_j$ if $j \notin J$. We shall prove that

　$$\bar h(\alpha_1,\alpha_2,u) = (\sum_{j \in J} p_j h_j(p(\alpha_1,\alpha_2),u), \sum_{j \notin J} p_j h_j(p(\alpha_1,\alpha_2),u)).$$

　Write $x^* = h(p(\alpha_1,\alpha_2),u)$. Then $\tilde u(\sum_{j \in J} p_j x_j^*, \sum_{j \notin J} p_j x_j^*) \geq u(x^*) = u$. Hence the constraint of the cost minimization problem is satisfied. Suppose that $(y_1,y_2) \in \mathbb{R}^2_+$ and $\tilde u(y_1,y_2) \geq u$, then (assuming strong monotonicity) there exists $x \in \mathbb{R}^L_+$ such that $\sum_{j \in J} p_j x_j = y_1$, $\sum_{j \notin J} p_j x_j = y_2$, and $u(x) = \tilde u(y_1,y_2)$. Thus $u(x) \geq u$ and hence, by the cost minimization of $x^*$, $p(\alpha_1,\alpha_2)\cdot x \geq p(\alpha_1,\alpha_2)\cdot x^*$. This is equivalent to saying that

　$$\alpha_1 y_1 + \alpha_2 y_2 \geq \alpha_1(\sum_{j \in J} p_j x_j^*) + \alpha_2(\sum_{j \notin J} p_j x_j^*).$$

　Thus $\bar h(\alpha_1,\alpha_2,u) = (\sum_{j \in J} p_j x_j^*, \sum_{j \notin J} p_j x_j^*)$.

　By this equality and the chain rule (M.A.1),

　$$\partial \tilde h_1(\alpha_1,\alpha_2,u)/\partial \alpha_2 = \sum_{j \in J} p_j(\sum_{k \notin J}(\partial h_j(p(\alpha_1,\alpha_2),u)/\partial p_k)p_k)$$

　$$= \sum_{j \in J} \sum_{k \notin J} p_j p_k(\partial h_j(p(\alpha_1,\alpha_2),u)/\partial p_k).$$

　We now derive a contradiction from this equality evaluated at $(\alpha_1,\alpha_2) = (1,1)$. On the one hand, since $\partial h_j(p,u)/\partial p_k < 0$ for every $j \in J$ and every $k \notin J$, we must have $\partial \tilde h_1(1,1,u)/\partial \alpha_2 < 0$. On the other hand, note that $\tilde h(\cdot)$ is the Hicksian demand function of $\tilde u(\cdot)$ for two (composite) goods. Since

　$$\partial \tilde h_1(\alpha_1,\alpha_2,u)/\partial \alpha_1 \leq 0$$

　by the negative semidefiniteness, and

　$$(\partial \tilde h_1(\alpha_1,\alpha_2,u)/\partial \alpha_1)p_1 + (\partial \tilde h_1(\alpha_1,\alpha_2,u)/\partial \alpha_2)p_2 = 0,$$

　we must have $\partial \tilde h_1(1,1,u)/\partial \alpha_2 \geq 0$. We have thus obtained a contradiction.

**3.H.1**　By Proposition 3.H.1, $e(p,u) = \mathrm{Min}\{p\cdot x: x \in V_u\}$. Thus, to complete the proof, it is sufficient to show that $V_u = \{x: u(x) \geq u\}$. That is, $x \in V_u$ if and only if $\mathrm{Sup}\{t: x \in V_t\} \geq u$.

　Clearly, if $x \in V_t$ then $\mathrm{Sup}\{t: x \in V_t\} \geq u$.

　Assume that $\mathrm{Sup}\{t: x \in V_t\} \geq u$. Define $u^* = \mathrm{Sup}\{t: x \in V_t\}$. If $u^* > u$, then there exists $t \in (u,u^*]$ such that $x \in V_t$. Since $e(\cdot)$ is increasing in utility levels, $V_u \supset V_t$ and hence $x \in V_u$. If $u^* = u$, then, for every $n \in \mathbb{N}$, there exists $u_n \in (u - 1/n, u)$ such that $x \in V_{u_n}$, that is, $p\cdot x \geq e(p,u_n)$ for all $p$. Let $n \to \infty$, then $u_n \to u$ and, by continuity of $e(p,u)$, $p\cdot x \geq e(p,u)$ for all $p$. Thus $x \in V_u$.

**3.H.2**　We show the contrapositive of the assertion. If a preference is not convex, then there exists at least one nonconvex upper contour set. Let $u \in \mathbb{R}$ be its corresponding utility level. We can choose a price vector $p$ so that $h(p,u)$ consists of more than one elements, as the following figure shows.

　![Figure 3.H.2](../images/chapter3/fig3H2-nonconvex-upper-contour.png)

　*Figure 3.H.2*

　According to Proposition 3.F.1, $e(\cdot)$ is not differential at $(p,u)$.

**3.H.3**　By (3.E.1), for each $p$, take the inverse of $e(p,u)$ with respect to $u$.

**3.H.4**　The following method is analogous to that of "Recovering the Expenditure Function from Demand" for $L = 2$.

　Pick an arbitrary consumption vector $x^0$ and assign a utility value $u^0$ to $x^0$. We will now recover the indifference curve $\{x: u(x) = u^0\}$ going through $x^0$. Assuming strong monotonicity, this is equivalent to finding a function $\xi(\cdot,u^0): (0,\infty) \to (0,\infty)$ such that $u(x_1,\xi(x_1)) = u^0$ for every $x_1 > 0$. Differentiate both sides of $u(\bar x_1,\xi(\bar x_1)) = u^0$ with respect to $\bar x_1$, then we obtain

　$$\partial u(\bar x_1,\xi(\bar x_1))/\partial x_1 + (\partial u(\bar x_1,\xi(\bar x_1))/\partial x_2)\xi'(\bar x_1) = 0.$$

　Hence

　$$\xi'(\bar x_1) = -\frac{\partial u(\bar x_1,\xi(\bar x_1))/\partial x_1}{\partial u(\bar x_1,\xi(\bar x_1))/\partial x_2}.$$

　Since

　$$\frac{\partial u(\bar x_1,\xi(\bar x_1))/\partial x_1}{\partial u(\bar x_1,\xi(\bar x_1))/\partial x_2} = \frac{g_1(\bar x_1,\xi(\bar x_1))}{g_2(\bar x_1,\xi(\bar x_1))},$$

　we have

　$$\xi'(\bar x_1) = -\frac{g_1(\bar x_1,\xi(\bar x_1))}{g_2(\bar x_1,\xi(\bar x_1))},$$

　or, by replacing $\bar x_1$ by $x_1$, we obtain

　$$\xi'(x_1) = -\frac{g_1(x_1,\xi(x_1))}{g_2(x_1,\xi(x_1))}.$$

　By solving this differential equation, we obtain the indifference curve going through $x^0$.

**3.H.5**　By (3.E.1), we can recover the expenditure function by simply inverting the indirect utility function.

　To recover the direct utility function, define $u: \mathbb{R}^L_+ \to \mathbb{R}$ by $u(x) = \mathrm{Min}\{v(p,w): p\cdot x \leq w\}$. We shall prove that $u(x)$ is the direct utility function that generates $v(p,w)$. So let $x^*(p,w)$ be the demand function and $v^*(p,w)$ be the indirect utility function generated by $u(x)$. It is sufficient to show that $v^*(p,w) = v(p,w)$ for all $p \gg 0$ and $w \geq 0$.

　Let $p \gg 0$ and $w \geq 0$, then $p\cdot x^*(p,w) = w$ and hence $v^*(p,w) = u(x^*(p,w)) \leq v(p,w)$. It thus remains to show that $v^*(p,w) \geq v(p,w)$. Define

　$$x = -\frac{1}{\nabla_w v(p,w)}\nabla_p v(p,w).$$

　Then $x \in \mathbb{R}^L_+$ by the monotonicity. Since $\nabla_p v(p,w)\cdot p + \nabla_w v(p,w)w = 0$ by the homogeneity, $p\cdot x = w$. It is thus sufficient to show that $u(x) \geq v(p,w)$. So let $p' \gg 0$ and $w' \geq 0$ satisfy $p'\cdot x = w'$. Then $(p' - p)\cdot x = w' - w$, or, by the definition of $x$, $\nabla_p v(p,w)\cdot(p' - p) + \nabla_w v(p,w)(w' - w) = 0$. Hence, by the quasiconvexity of $v(p,w)$, $v(p',w') \geq v(p,w)$. Thus $u(x) \geq v(p,w)$.

**3.H.6**　Let's first prove that the symmetry condition on $S(p,w)$ is satisfied. By equation (3.H.2), $\partial e(p,u)/\partial p_\ell = \alpha_\ell e(p,u)/p_\ell$ for every $\ell$. By differentiating both sides with respect to $p_k$, we obtain

　$$\partial^2 e(p,u)/\partial p_\ell \partial p_k = (\alpha_\ell/p_\ell)(\partial e(p,u)/\partial p_k) = (\alpha_\ell \alpha_k/p_\ell p_k)e(p,u).$$

　On the other hand, by differentiating both sides of $\partial e(p,u)/\partial p_k = \alpha_k e(p,u)/p_k$ with respect to $p_\ell$, we obtain

　$$\partial^2 e(p,u)/\partial p_k \partial p_\ell = (\alpha_k/p_k)(\partial e(p,u)/\partial p_\ell) = (\alpha_\ell \alpha_k/p_\ell p_k)e(p,u).$$

　Hence the symmetry condition is satisfied.

　We can thus apply the iterative method explained in the small-type discussion at the end of Section 3.H to derive the expenditure function. First, we shall prove by induction that, for every $\ell$, there exists a function $f_\ell(p_{\ell+1},\ldots,p_L,u)$ such that

　$$\ln e(p,u) = \sum_{k \leq \ell} \alpha_k \ln p_k + f_\ell(p_{\ell+1},\ldots,p_L,u).$$

　Suppose first that $\ell = 1$. Since $(\partial e(p,u)/\partial p_1)/e(p,u) = \alpha_1/p_1$. Hence, by integrating both sides with respect to $p_1$, we obtain

　$$\ln e(p,u) = \alpha_1 \ln p_1 + f_1(p_2,\ldots,p_L,u).$$

　Thus the equality is verified for $\ell = 1$. Suppose next that $\ell > 1$ and the equality holds for $\ell - 1$. By differentiating both sides of

　$$\ln e(p,u) = \sum_{k \leq \ell - 1} \alpha_k \ln p_k + f_{\ell-1}(p_\ell,\ldots,p_L,u)$$

　with respect to $p_\ell$, we obtain

　$$\partial e(p,u)/\partial p_\ell = \partial f_{\ell-1}(p_\ell,\ldots,p_L,u)/\partial p_\ell.$$

　Since $\partial e(p,u)/\partial p_\ell = \alpha_\ell/p_\ell$, this is equivalent to

　$$\alpha_\ell/p_\ell = \partial f_{\ell-1}(p_\ell,\ldots,p_L,u)/\partial p_\ell.$$

　Hence, by integrating both sides with respect to $p_\ell$, we know that there exists $f_\ell(p_{\ell+1},\ldots,p_L,u)$ such that

　$$\alpha_\ell \ln p_\ell = f_{\ell-1}(p_\ell,\ldots,p_L,u) - f_\ell(p_{\ell+1},\ldots,p_L,u).$$

　By plugging this into

　$$\ln e(p,u) = \sum_{k \leq \ell - 1} \alpha_k \ln p_k + f_{\ell-1}(p_\ell,\ldots,p_L,u),$$

　we obtain

　$$\ln e(p,u) = \sum_{k \leq \ell} \alpha_k \ln p_k + f_\ell(p_{\ell+1},\ldots,p_L,u).$$

　If $\ell = L$, then this equality becomes $\ln e(p,u) = \sum_{k \leq L} \alpha_k \ln p_k + f_L(u)$. Or, equivalently, $e(p,u) = (\prod_\ell p_\ell^{\alpha_\ell})\exp f_L(u)$.

　In what follows, for every increasing function $f_L(u)$, we shall find the utility function that generates the expenditure function $e(p,u) = (\prod_\ell p_\ell^{\alpha_\ell})\exp f_L(u)$. To start, consider the utility function $u^*(x) = \prod_\ell x_\ell^{\alpha_\ell}$, which appeared in Example 3.E.1 for the case of $L = 2$. Denote its expenditure function by $e^*(p,u)$, then

　$$e^*(p,u^*) = (\prod_\ell \alpha_\ell^{-\alpha_\ell})(\prod_\ell p_\ell^{\alpha_\ell})u^*.$$

　(We considered a similar expenditure function in Exercise 3.G.16. Note that, these similarities incidentally show that, for every increasing function $f_L(u)$, the expenditure function $e(p,u) = (\prod_\ell p_\ell^{\alpha_\ell})\exp f_L(u)$ has all the properties of expenditure functions in Proposition 3.E.2, because it corresponds one of the monotone transformations of $u^*(x) = \prod_\ell x_\ell^{\alpha_\ell}$.) Let $g(u^*)$ be an monotone transformation and denote by $e_g(p,u)$ the expenditure function of the utility function $(g\circ u^*)(x)$. Then

　$$e_g(p,u) = e^*(p,g^{-1}(u)) = (\prod_\ell \alpha_\ell^{-\alpha_\ell})(\prod_\ell p_\ell^{\alpha_\ell})g^{-1}(u).$$

　By comparing this with $e(p,u) = (\prod_\ell p_\ell^{\alpha_\ell})\exp f_L(u)$, we know that $(g\circ u^*)(x) = u(x)$ if

　$$(\prod_\ell \alpha_\ell^{-\alpha_\ell})(\prod_\ell p_\ell^{\alpha_\ell})g^{-1}(u) = (\prod_\ell p_\ell^{\alpha_\ell})\exp f_L(u).$$

　This equality is equivalent to $g^{-1}(u) = (\prod_\ell \alpha_\ell^{\alpha_\ell})\exp f_L(u)$. Letting $u^* = g^{-1}(u)$ and solving this with respect to $u^*$, we obtain

　$$g(u^*) = f_L^{-1}(\ln u^* - \sum_\ell \alpha_\ell \ln \alpha_\ell).$$

　Thus

　$$u(x) = g(u^*(x)) = f_L^{-1}(\ln u^*(x) - \sum_\ell \alpha_\ell \ln \alpha_\ell) = f_L^{-1}(\sum_\ell \alpha_\ell(\ln x_\ell - \ln \alpha_\ell)).$$

　Of course, two possible utility functions are $u(x) = \prod_\ell x_\ell^{\alpha_\ell}$ (corresponding to $f_L(u) = \ln u - \sum_\ell \alpha_\ell \ln \alpha_\ell$) and $u(x) = \sum_\ell \alpha_\ell \ln x_\ell$ (corresponding to $f_L(u) = u - \sum_\ell \alpha_\ell \ln \alpha_\ell$).

**3.H.7**　(a) Let $\bar p = (1,\ldots,1)$. Since $x(\bar p,L) = (1,\ldots,1)$ and $u(1,\ldots,1) = 1$, according to Propositions 3.E.1 and 3.G.1, $D_p e(\bar p,1) = h(\bar p,1) = (1,\ldots,1)$. Hence $e(\bar p,1) = L$.

　On the other hand, $S(q,w) = D_p^2 e(q,w) = 0$ for every $q \gg 0$ by Exercise 2.F.17(d). Hence

　$$e(p,u) - e(q,u) = D_p e(q,u)(p - q).$$

　for every $q \gg 0$ and $p \gg 0$. Now take $q = \bar p$, then $e(p,1) - L = \bar p\cdot(p - \bar p)$. Thus $e(p,1) = \sum_{\ell=1}^{L} p_\ell$.

　(b) The upper contour set is equal to

　$$\{x \in \mathbb{R}^L_+: p\cdot x \geq \sum_{\ell=1}^{L} p_\ell \text{ for every } p \gg 0\} = \{x \in \mathbb{R}^L_+: x \geq (1,\ldots,1)\}.$$

**3.I.1**　By the same method as deriving equation (3.I.3), we obtain

　$$EV(p^0,p^1,w) = e(p^0,u^1) - e(p^1,u^1)$$

　$$= e(p^0,u^1) - e(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^1) + e(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^1) - e(p^1,u^1)$$

　$$= \int_{p_1^0}^{p_1^1} h(p_1,p_2^0,p_3^0,\ldots,p_L^0,u^1)\,dp_1 + \int_{p_2^0}^{p_2^1} h(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^1)\,dp_2;$$

　$$CV(p^0,p^1,w) = e(p^0,u^0) - e(p^1,u^0)$$

　$$= e(p^0,u^0) - e(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^0) + e(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^0) - e(p^1,u^0)$$

　$$= \int_{p_1^0}^{p_1^1} h(p_1,p_2^0,p_3^0,\ldots,p_L^0,u^0)\,dp_1 + \int_{p_2^0}^{p_2^1} h(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^0)\,dp_2.$$

　If there is no wealth effect for either good, then, by the first relation of (3.E.4),

　$$h(p_1,p_2^0,p_3^0,\ldots,p_L^0,u^1) = h(p_1,p_2^0,p_3^0,\ldots,p_L^0,u^0) \text{ for every } p_1 > 0,$$

　$$h(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^1) = h(p_1^1,p_2^0,p_3^0,\ldots,p_L^0,u^0) \text{ for every } p_2 > 0.$$

**3.I.2**　Denote the deadweight loss given in equation (3.I.5) by $DW_1(t)$ and the deadweight loss given in equation (3.I.6) by $DW_0(t)$. Then

　$$DW_1'(t) = h(p_1^0 + t,\bar p_{-1},u^1) - (h(p_1^0 + t,\bar p_{-1},u^1) + t\cdot\partial h(p_1^0 + t,\bar p_{-1},u^1)/\partial p_1)$$

　$$= -t\cdot\partial h(p_1^0 + t,\bar p_{-1},u^1)/\partial p_1.$$

　Thus $DW_1'(0) = 0$ and, if $\partial h(p_1,\bar p_{-1},u^1)/\partial p_1 > 0$ for every $p_1 > 0$, then $DW_1'(t) > 0$ for every $t > 0$. It can be similarly shown that $DW_0'(0) = 0$ and, if $\partial h(p_1,\bar p_{-1},u^0)/\partial p_1 > 0$ for every $p_1 > 0$, then $DW_0'(t) > 0$ for every $t > 0$.

　A possible interpretation of this result is that the first-order derivatives of the deadweight loss at $t = 0$ may be a bit misleading approximation. In fact, their being zero means that, approximately, there is no deadweight loss. On the other hand, since those derivatives are positive at every $t > 0$, $DW_1(t) = \int_0^t DW_1'(\tau)\,d\tau > 0$ and $DW_0(t) = \int_0^t DW_0'(\tau)\,d\tau > 0$. Hence the deadweight losses are in fact positive.

**3.I.3**　Write $u^0 = v(p^0,w)$ and $u^1 = v(p^1,w)$, then $u^0 < u^1$ because $p^0 \geq p^1$ and $p^0 \neq p^1$. Thus

　$$e(p_\ell,p_{-\ell}^0,u^0) < h_\ell(p_\ell,p_{-\ell}^0,u^1)$$

　for every $p_\ell > 0$. Since good $\ell$ is inferior,

　$$x_\ell(p_\ell,p_{-\ell}^0,e(p_\ell,p_{-\ell}^0,u^0)) > x_\ell(p_\ell,p_{-\ell}^0,e(p_\ell,p_{-\ell}^0,u^1)).$$

　By the first relation of (3.E.4), this is equivalent to

　$$h_\ell(p_\ell,p_{-\ell}^0,u^0) > h_\ell(p_\ell,p_{-\ell}^0,u^1).$$

　Hence, by (3.I.3), (3.I.4), and $p_\ell^0 < p_\ell^1$, we have $CV(p^0,p^1,w) > EV(p^0,p^1,w)$.

**3.I.4**　We shall give two examples, both of which have two commodities.

　In the first example, we consider a preference with “L-shaped” indifference curves such that the vectors $(1,1)$, $(4,2)$, and $(5,3)$ are kinks of indifference curves. Let $u(1,1) = 1$. Note that if one of the two prices is equal to zero, then the demand is not a singleton. We thus need to consider a demand correspondence $x(p,w)$. But this does not essentially change our argument because we are working on expenditure functions, which is single-valued by its definition.

　Let $p^0 = (1,1)$, $p^1 = (1/2,0)$, $p^2 = (0,2/3)$, and $w = 2$. Then $x(p^0,w) \ni (1,1)$, $x(p^1,w) \ni (4,2)$, $x(p^2,w) \ni (5,3)$, and $v(p^2,w) > v(p^1,w)$. But $e(p^1,1) = 1/2$ and $e(p^2,1) = 2/3$. Thus

　$$CV(p^0,p^1,w) = 2 - 1/2 = 3/2,$$

　$$CV(p^0,p^2,w) = 2 - 2/3 = 4/3.$$

　Hence $CV(p^0,p^1,w) > CV(p^0,p^2,w)$.

　It is worthwhile to remark that, although the given preference is neither smooth, strongly monotone, nor strictly convex, it can be approximated by such one.

　In the second example, we consider a utility function $u(x)$ which is quasilinear with respect to the first commodity. Let $v(p,w)$ be the corresponding indirect utility function. Starting from $p^0 = (1,1)$ and $w > 0$, we consider two other price vectors $p^1 = (p_1^1,1)$ and $p^2 = (1,p_2^2)$ such that $p_1^1 < 1$, $0 < p_2^2 < 1$, and $v(p^1,w) = v(p^2,w)$. Write $u^0 = v(p^0,w)$ and $u^1 = v(p^1,w) = v(p^2,w)$. Then $EV(p^0,p^1,w) = EV(p^0,p^2,w)$.

　We shall now show that $CV(p^0,p^1,w) < CV(p^0,p^2,w)$. By $p_1^1 < 1$, $CV(p^0,p^1,w) < EV(p^0,p^1,w)$. Also, by the quasilinearity, $CV(p^0,p^2,w) = EV(p^0,p^2,w)$ (Exercise 3.I.5). Hence $CV(p^0,p^1,w) < CV(p^0,p^2,w)$.

　We can obtain the strict reverse inequality $EV(p^0,p^1,w) > EV(p^0,p^2,w)$, while preserving $CV(p^0,p^1,w) < CV(p^0,p^2,w)$, by decreasing $p_2^2$ only slightly.

**3.I.5**　According to Exercise 3.E.7, we can write the expenditure function $e(p,u) = \tilde e(p_2,\ldots,p_L) + u$ for $p_1 = 1$. Hence

　$$EV(p^0,p^1,w) = e(p^0,u^1) - e(p^0,u^0)$$

　$$= (\tilde e(p_2^0,\ldots,p_L^0) + u^1) - (\tilde e(p_2^0,\ldots,p_L^0) + u^0)$$

　$$= u^1 - u^0.$$

　$$CV(p^0,p^1,w) = e(p^1,u^1) - e(p^1,u^0)$$

　$$= (\tilde e(p_2^1,\ldots,p_L^1) + u^1) - (\tilde e(p_2^1,\ldots,p_L^1) + u^0)$$

　$$= u^1 - u^0.$$

　Hence $EV(p^0,p^1,w) = CV(p^0,p^1,w)$.

**3.I.6**　Let $u_i^0 = v_i(p^0,w_i)$. If $\sum_i CV_i(p^0,p^1,w_i) \geq 0$, then $\sum_i w_i \geq \sum_i e_i(p^1,u_i^0)$. So define $w_i' = e_i(p^1,u_i^0)$, then $\sum_i w_i' \leq \sum_i w_i$ and $v_i(p^1,w_i') = u_i^0 = v_i(p^0,w_i)$.

**3.I.7**　(a) By applying Walras' law and the homogeneity of degree zero, we can obtain the demand functions for all three good defined over the whole domain $\{(p,w) \in \mathbb{R}^3 \times \mathbb{R}: p \gg 0\}$. Thus we can obtain the whole $3 \times 3$ Slutsky matrix as well from the demand function. The $2 \times 2$ submatrix of the Slutsky matrix that is obtained by deleting the last row and the last column is equal to $(1/p_3)\begin{bmatrix} b & c \\ e & g \end{bmatrix}$. By the homogeneity and Walras' law, the $3 \times 3$ Slutsky matrix is symmetric if and only if this $2 \times 2$ matrix is symmetric. Moreover, just as in the proof of Theorem M.D.4(iii), we can show that the $3 \times 3$ Slutsky matrix is negative semidefinite (on $T_p$, and hence on the whole $\mathbb{R}^3$) if and only if the

　$$c = e,\ b \leq 0,\ g \leq 0,\ \text{and}\ bg - c^2 \geq 0.$$

　(b) First, we verify that the corresponding Hicksian demand functions for the first two commodities are independent of utility levels and, as functions of the prices of the first two commodities alone, they are equal to the given Walrasian demand functions. Let $p$ be any price vector and $u$, $u'$ be any two utility levels. By (3.E.4), $h_\ell(p,u) = x_\ell(p,e(p,u))$ and $h_\ell(p,u') = x_\ell(p,e(p,u'))$ for $\ell = 1,2$. Since the $x_\ell(\cdot)$ do not depend on wealth, $x_\ell(p,e(p,u)) = x_\ell(p,e(p,u'))$. Hence $h_\ell(p,u) = h_\ell(p,u')$. Thus the $h_\ell(p,u)$ do not depend on utility level and they are the same as the $x_\ell(p,w)$.

　If the prices change following the path $(1,1) \to (2,1) \to (2,2)$, then the equivalent variation is

　$$\int_1^2 h^1(p^1,1,u)dp^1 + \int_1^2 h^2(2,p^2,u)dp^2$$

　$$= \int_1^2 x^1(p^1,1,w)dp^1 + \int_1^2 x^2(2,p^2,w)dp^2$$

　$$= (a + (3/2)b + c) + (d + 2e + (3/2)g).$$

　If the prices change following the path $(1,1) \to (1,2) \to (2,2)$, then the equivalent variation is

　$$\int_1^2 h^2(1,p^2,u)dp^2 + \int_1^2 h^1(p^1,2,u)dp^1$$

　$$= \int_1^2 x^2(1,p^2,w)dp^2 + \int_1^2 x^1(p^1,2,w)dp^1$$

　$$= (d + e + (3/2)g) + (a + (3/2)b + 2c).$$

　These two equivalent variations are the same if and only if $c = e$.

　(c) As we saw above,

　$$EV_1 = \int_1^2 x^1(p^1,1,w)dp^1 = a + (3/2)b + c,$$

　$$EV_2 = \int_1^2 x^2(1,p^2,w)dp^2 = d + e + (3/2)g = d + c + (3/2)g,$$

　$$EV = (a + (3/2)b + c) + (d + 2e + (3/2)g).$$

　Hence $EV - (EV_1 + EV_2) = c$.

　The sum $EV_1 + EV_2$ does not contain the effect on equivalent variation due to the shift of the graph of the demand function for the second commodity when $p^1$ goes up to 2 (or equivalently, the shift of the graph of the demand function for the first commodity when $p^2$ goes up to 2). Graphically, setting $c = e > 0$, $EV$ contains the shaded area below but $EV_1 + EV_2$ does not:

　![Figure 3.I.7(c)](../images/chapter3/fig3I7c-shadowed-area.png)

　*Figure 3.I.7(c)*

　(d) Since $x_1(2,1,w) = a + 2b + c$, the tax revenue from the first good is equal to this. Thus $DW_1 = (a + (3/2)b + c) - (a + 2b + c) = -b/2$.

　Since $x_2(1,2,w) = d + e + 2g$, the tax revenue from the second good is equal to this. Thus $DW_2 = (d + e + (3/2)g) - (d + e + 2g) = -g/2$.

　Since $x_1(2,2,w) = a + 2b + 2c$ and $x_2(2,2,w) = d + 2e + 2g$, the tax revenue from both commodities is

　$$(a + 2b + 2c) + (d + 2e + 2g) = a + 2b + 4c + d + 2g.$$

　Thus

　$$DW = (a + (3/2)b + 3c + d + (3/2)g) - (a + 2b + 4c + d + 2g).$$

　Hence $DW - (DW_1 + DW_2) = -c$.

　(e) Our problem is

　$$\mathrm{Min}_{(t_1,t_2)} DW(t_1,t_2)$$

　$$\text{s.t. } \sum_{\ell=1}^2 h_\ell(1 + t_1, 1 + t_2, u)t_\ell \geq R.$$

　Here,

　$$DW(t_1,t_2) = EV(t_1,t_2) - TR(t_1,t_2)$$

　$$= e(1 + t_1, 1 + t_2, u) - e(1,1,u) - \sum_{\ell=1}^2 h_\ell(1 + t_1, 1 + t_2, u)t_\ell.$$

　Set up the Lagrangean by $L(t_1,t_2,\lambda) = DW(t_1,t_2) + \lambda(R - TR(t_1,t_2))$. Then the first-order condition with respect to $t_\ell$ is $\partial DW(t_1,t_2)/\partial t_\ell - \lambda\partial TR(t_1,t_2)/\partial t_\ell = 0$. But,

　$$\partial DW(t_1,t_2)/\partial t_\ell = \partial e(1 + t_1, 1 + t_2, u)/\partial t_\ell - h_\ell(1 + t_1, 1 + t_2, u)$$

　$$- \sum_{k=1}^2(\partial h_k(1 + t_1, 1 + t_2, u)/\partial t_\ell)t_k$$

　$$= - \sum_{k=1}^2(\partial h_k(1 + t_1, 1 + t_2, u)/\partial t_\ell)t_k$$

　by $\partial e(1 + t_1, 1 + t_2, u)/\partial t_\ell = h_\ell(1 + t_1, 1 + t_2, u)$, and

　$$\partial TR(t_1,t_2)/\partial t_\ell = h_\ell(1 + t_1, 1 + t_2, u) + \sum_{k=1}^2(\partial h_k(1 + t_1, 1 + t_2, u)/\partial t_\ell)t_k.$$

　Hence the first-order condition is written as

　$$\sum_{k=1}^2(\partial h_k(1 + t_1, 1 + t_2, u)/\partial t_\ell)t_k(1 + \lambda)$$

　$$+ \lambda h_\ell(1 + t_1, 1 + t_2, u) = 0$$

　for both $\ell = 1,2$. From this and $R = \sum_{\ell=1}^2 h_\ell(1 + t_1, 1 + t_2, u)t_\ell$, we obtain

　$$-\lambda = \frac{bt_1 + ct_2}{a + b(1 + 2t_1) + c(1 + 2t_2)} = \frac{ct_1 + gt_2}{a + c(1 + 2t_1) + g(1 + 2t_2)},$$

　$$(a + b(1 + t_1) + c(1 + t_2))t_1 + (d + c(1 + t_1) + g(1 + t_2))t_2 = R.$$

**3.I.8**　(a) Quasilinear utility functions: $u(x_1,x_2,x_3) = u(x_1,x_2) + x_3$.

　(b) As in Exercise 3.I.7(a), the symmetry implies

　$$c_1 + d_1p_1 = b_2 + d_2p_2 \text{ for all } p_1 > 0 \text{ and } p_2 > 0.$$

　Thus $c_1 = b_2$, $d_1 = d_2 = 0$. Then the negative semidefiniteness implies that

　$$b_1 \leq 0,\ c_2 \leq 0,\ b_1c_2 - c_1^2 \leq 0.$$

　(c) Since the Walrasian demand functions and Hicksian demand functions are the same as we saw in Exercise 3.I.7(b), we can define

　$$CV = \int_{p_1}^{p_1'} x_1(q,p_2,w)dq + \int_{p_2}^{p_2'} x_1(p_1',q,w)dq,$$

　or, equivalently,

　$$CV = \int_{p_2}^{p_2'} x_2(p_1,q,w)dq + \int_{p_1}^{p_1'} x_1(q,p_2',w)dq.$$

　(d) By the same calculation as in Exercise 3.I.7(c), we obtain

　$$EV_1 = 1/2,\ EV_2 = 1/2,\ EV_3 = 3/2.$$

　In this case, $EV \neq EV_1 + EV_2$. In the general case in which the conditions in (b) hold,

　$$EV_1 = a_1 + (3/2)b_1 + c_1,$$

　$$EV_2 = a_2 + b_2 + (3/2)c_2,$$

　$$EV_3 = a_1 + (3/2)b_1 + c_1 + a_2 + 2b_2 + (3/2)c_2.$$

　Hence $EV_1 + EV_2 = EV_3$ if and only if $b_2 = c_1 = 0$. This condition is equivalent to saying that any change in the price of one good does not have any (cross) effect on the demand for the other.

**3.I.9**　Let $e_\ell \in \mathbb{R}^L$ be the vector of which the $\ell$-th component is one and all the other components are zero. For each $t$, define $p(t) = p + te_\ell$. Then the after-rebate income $w(t)$ with tax $t$ satisfies $w(t) = w + x_\ell(p(t),w(t))t$.

　Hence $p \cdot x(p(t),w(t)) = (p(t) - te_\ell)\cdot x(p(t),w(t)) = w(t) - x_\ell(p(t),w(t))t = w$.

　Therefore $x(p(t),w(t))$ is at most as good as $x(p,w)$. In order to prove that $x(p(t),w(t))$ is strictly less preferred to $x(p,w)$, it is sufficient to prove that these two are different, because the demand function is assumed to be single-valued.

　Now suppose that there exists a $t > 0$ such that $x(p(t),w(t)) = x(p,w)$. Let $u = v(p,w)$. Then we have $h(p(t),u) = h(p,u)$. In particular, $h_\ell(p(t),u) = h_\ell(p,u)$. Since the Hicksian demand function $s \to h_\ell(p(s),u)$ is nonincreasing, this equality implies that $h_\ell(p(s),u) = h_\ell(p,u)$ for every $s \in [0,t]$. But

　$$d[h_\ell(p(s),u)]/ds = \partial h_\ell(p(s),u)/\partial p_\ell.$$

　Evaluating at $s = 0$, we have $\partial h_\ell(p,u)/\partial p_\ell = s_{\ell\ell}(p,w) = 0$. This violates the assumption that $s_{\ell\ell}(p,w) < 0$. Hence $h(p(t),w(t)) \neq h(p,w)$ for every $t > 0$.

**3.I.10**　We consider an example of a consumer who face the choices over two goods and whose preference $\succsim$ and demand function $x(p_1,p_2,w)$ satisfy the following condition:

　For every $p_1 \in [1,2]$, $x(p_1,1,2) = ((1 - \varepsilon)/p_1,\ 1 + \varepsilon)$;

　for every $p_2 \in [1,2]$, $x(1,p_2,2) = (1 - \varepsilon,\ (1 + \varepsilon)/p_2)$;

　$((1 - \varepsilon)/2,\ 1 + \varepsilon) \succ (1 - \varepsilon,\ (1 + \varepsilon)/2)$.

　By using the figure below, you can convince yourself, perhaps with some application of the weak axiom, that there actually exists such a preference.

　![Figure 3.I.10](../images/chapter3/fig3I10-area-variation.png)

　*Figure 3.I.10*

　Define $p^0 = (2,1)$ and $p^1 = (1,2)$. Then

　$$x(p^0,2) = ((1 - \varepsilon)/2,\ 1 + \varepsilon),$$

　$$x(p^1,2) = (1 - \varepsilon,\ (1 + \varepsilon)/2).$$

　Thus $x(p^0,2) \succ x(p^1,2)$. However, the area variation measure following the price-change path $p^0 \to (1,1) \to p^1$ is

　$$AV(p^0,p^1,2) = \int_{1}^{2} x_1(p_1,1,2)dp_1 + \int_{1}^{2} x_2(1,p_2,2)dp_2$$

　$$= -\int_{1}^{2} (1 - \varepsilon)/p_1\ dp_1 + \int_{1}^{2} (1 + \varepsilon)/p_2\ dp_2$$

　$$= -[(1 - \varepsilon)\ln p_1]_{p_1=1}^{2} + [(1 + \varepsilon)\ln p_2]_{p_1=1}^{2}$$

　$$= 2\varepsilon\ln 2 > 0.$$

　Hence the area variation measure ranks $p^1$ over $p^0$.

**3.I.11**　If $(p^1 - p^0)\cdot x^1 > 0$, then $w > p^0\cdot x^1$. The local non-satiation implies that $x^0$ is preferred to $x^1$. Hence the consumer must be worse off at $(p^1,w)$.

　As for the interpretation in term of the first-order approximation, since $e(p,u)$ is concave in $p$,

　$$e(p^0,u^1) \le e(p^1,u^1) + \nabla e(p^1,u^1)\cdot(p^0 - p^1).$$

　Since $\nabla e(p^1,u^1)\cdot(p^0 - p^1) < 0$, $e(p^0,u^1) < e(p^1,u^1) = w$. Thus $u^0 = v(p^0,w) > u^1$.

　Finally, $(p^1 - p^0)\cdot x^1 > 0$ if and only if $w > p^0\cdot x^1$, which, in turn, is equivalent to $p^0\cdot(x^1 - x^0) < 0$. This test is depicted in the picture below:

　![Figure 3.I.11](../images/chapter3/fig3I11-poe-test.png)

　*Figure 3.I.11*

**3.I.12**　Let $u^0 = v(p^0,w^0)$ and $u^1 = v(p^1,w^1)$. Then we define

　$$EV(p^0,w^0;p^1,w^1) = e(p^0,u^1) - e(p^0,u^0) = e(p^0,u^1) - w^0,$$

　$$CV(p^0,w^0;p^1,w^1) = e(p^1,u^1) - e(p^1,u^0) = w^1 - e(p^1,u^0).$$

　The "partial information" test can be extended as follows: If $p^1\cdot x^0 < w^1$, then the consumer is better off at $(p^1,w^1)$. This can be proved in three ways.

　The first one is the same revealed-preference argument as in the proof of Proposition 3.I.1.

　The second way is to use the indirect utility function. Since $v(p,w)$ is quasiconvex, if

　$$(p^1 - p^0)\cdot \nabla_p v(p^0,w^0) + (w^1 - w^0)\partial v(p^0,w^0)/\partial w > 0,$$

　we can conclude that $v(p^1,w^1) > v(p^0,w^0)$. But, by Roy's identity, the sufficient condition is equal to

　$$-(p^1 - p^0)\cdot(\partial v(p^0,w^0)/\partial w)x(p^0,w^0) + (w^1 - w^0)(\partial v(p^0,w^0)/\partial w)$$

　$$= (\partial v(p^0,w^0)/\partial w)(- p^1\cdot x^0 + w^0 + w^1 - w^0)$$

　$$= (\partial v(p^0,w^0)/\partial w)(w^1 - p^1\cdot x^0) > 0.$$

　Hence, if $p^1\cdot x^0 < w^1$, then $v(p^1,w^1) > v(p^0,w^0)$.

　The third way is to use the expenditure function. $v(p^1,w^1) > v(p^0,w^0)$ if and only if $e(p^1,v(p^1,w^1)) > e(p^1,v(p^0,w^0))$. But $e(p^1,v(p^1,w^1)) = w^1$ and $e(p^1,v(p^0,w^0)) \le p^1\cdot x^0$. Hence, if $p^1\cdot x^0 < w^1$, then we can conclude that $v(p^1,w^1) > v(p^0,w^0)$.

**3.J.1**　[First printing errata: The difficulty level should probably be B.] It follows immediately from the definition that if $x(p,w)$ satisfies the strong axiom, then it satisfied the weak axiom. Conversely, if $x( p,w )$ satisfies the weak axiom (in addition to the homogeneity of degree zero and Walras' law), then the Slutsky matrix is negative semidefinite and, by Exercise 2.F.11, symmetric. Hence $x(p,w)$ is integrable, implying that there exists a preference reiation that generates $x( p,w )$. Thus $x(p,w)$ satisfies the strong axiom as well.

**3.AA.1**　If $(p,w) = (1,1,1)$, then $x(p,w) = (0,1)$. The locally cheaper condition is not satisfied since $B_{p,w} = \{x \in \mathbb{R}^L_+: x_1 + x_2 = 1\}$ and there is no $y$ such that $p \cdot y < w$, as depicted in the following figure.

![Figure 3.AA.1](../images/chapter3/fig3AA1-locally-cheaper.png)

*Figure 3.AA.1*

　To check that the demand function is not continuous at $(1,1,1)$, consider the sequence $(p^n,w^n) = (1 - 1/n,\ 1,\ 1 - 1/n)$. Then $(p^n,w^n) \to (1,1,1)$ and $x(p^n,w^n) = (1,0)$, but $x(1,1,1) = (0,1)$. This discontinuous change in demands arises because the budget set $B_{p^n,w^n}$ consists of $(1,0)$ for every $n$, but $B_{(1,1),1} = \{x \in \mathbb{R}^2_+: x_1 + x_2 = 1\}$, so that the commodity bundle $(0,1)$ becomes available suddenly at $p = (1,1)$.

**3.AA.2**　[First printing errata: The upper hemicontinuity of $h(p,u)$ cannot be guaranteed at $p \geq 0$, because the local boundedness condition in the definition of upper hemicontinuity need not be satisfied. Hence the clause in the bracket "even if we replace minimum by infimum and allow $p \geq 0$" should be understood as concerning only with $e(p,u)$.] We shall first prove that $h(p,u)$ is upper hemicontinuous. Let $B$ be a compact subset of the domain of $h(p,u)$ (which is, in turn, a subset of $\{p \in \mathbb{R}^L: p \gg 0\} \times \mathbb{R}$). Then there exists a $(\bar p,\bar u) \in B$ such that $\bar u \geq u$ for every $(p,u) \in B$. Let $\bar x \in h(\bar p,\bar u)$, then $u(\bar x) \geq \bar u \geq u$ for every $(p,u) \in B$. For each $\ell$, define

　$$\bar y_\ell = \mathrm{Max}\{p \cdot \bar x / p_\ell \in \mathbb{R}_+: (p,u) \in B\}$$

　and $\bar y = (\bar y_1,…,\bar y_L) \in \mathbb{R}^L_+$. We now show that, for every $(p,u) \in B$ and $x \in h(p,u)$, we have $\bar y \geq x$. If fact, since $u(\bar x) \geq u$, $p \cdot \bar x \geq p \cdot x$. Since $p \gg 0$ and $x \in \mathbb{R}^L_+$, $p_\ell x_\ell \leq p \cdot x$. Thus $p \cdot \bar x \geq p_\ell x_\ell$. Divide both side by $p_\ell$, then we obtain $p \cdot \bar x / p_\ell \geq x_\ell$ and hence $\bar y_\ell \geq x_\ell$. We have therefore established the local boundedness condition of upper hemicontinuity. Next, let $\{(p^n,u^n)\}_n$ be a sequence of pairs of price vectors and utility levels, converging to $(p,u)$. Let $\{x^n\}_n$ be a sequence in $\mathbb{R}^L_+$, $x^n \in h(p^n,u^n)$ for every $n$, and $x^n \to x$. It is sufficient to prove that $x \in h(p,u)$. Since $u(x^n) \geq u^n$ and $u(x^n) \to u(x)$ by the continuity, we obtain $u(x) \geq u$. Hence $x$ satisfies the constraint of the EMP at $(p,u)$. To show that it is cost-minimizing, let $y \in \mathbb{R}^L_+$ and $u(y) \geq u$. If $u(y) > u$, then $u(y) > u^n$ for any sufficiently large $n$. Hence $p^n \cdot y \geq p^n \cdot x^n$ for such $n$. By taking the limit as $n \to \infty$, we obtain $p \cdot y \geq p \cdot x$. Suppose then that $u(y) = u$. By the local nonsatiation, there exists a sequence $\{y^n\}_n$ in $\mathbb{R}^L_+$ such that $u(y^n) > u(x)$ for every $n$ and $y^n \to x$. Hence there exists a subsequence $\{(p^{k(n)},u^{k(n)})\}_n$ of $\{(p^n,u^n)\}_n$ such that $u(y^n) \geq u^{k(n)}$. Hence $p^{k(n)} \cdot y^n \geq p^{k(n)} \cdot x^{k(n)}$. By taking the limit as $n \to \infty$, we obtain $p \cdot y \geq p \cdot x$. Hence $x$ is cost-minimizing.

　We now turn to the continuity of $e(p,u)$. In fact, its continuity at every $p \gg 0$ can be derived immediately the continuity of $h(p,u)$, as the latter is well defined at every $p \gg 0$. Thus the essential part of the following proof is the case of nonnegative, but not strictly positive, price vectors. We shall establish the continuity with respect to $p$ and that with respect to $u$ separately.

　Let $u \in \mathbb{R}$ be a utility level, $p \in \mathbb{R}^L_+$ be a price vector, and $\{p^n\}$ be a sequence of price vectors in $\mathbb{R}^L_+$ converging to $p$. We need to prove that $e(p^n,u) \to e(p,u)$. As a preliminary result, let's first prove that if the sequence $\{e(p^n,u)\}$ in $\mathbb{R}_+$ converges, then it must do so to $e(p,u)$. Let $w$ be the limit of $\{e(p^n,u)\}$. Let $x \in \mathbb{R}^L_+$ and $u(x) \geq u$. Then $p^n \cdot x \geq e(p^n,u)$ for every $n$. Taking the limit as $n \to \infty$, we obtain $p \cdot x \geq w$. Since this holds for every $x \in \mathbb{R}^L_+$ with $u(x) \geq u$, we have $e(p,u) \geq w$. To prove the reverse inequality $e(p,u) \leq w$, we use the concavity of $e(p,u)$ in $p \in \mathbb{R}^L_+$. Take a subsequence $\{p^{k(n)}\}$ of $\{p^n\}$ such that $(p_\ell^{k(n)} - p_\ell)(p_\ell^{k(m)} - p_\ell) \geq 0$ for all $\ell \in \{1,…,L\}$ and positive integers $n$ and $m$. That is, for each $\ell \in \{1,…,L\}$, we require the sign of $p_\ell^{k(n)} - p_\ell$ along the subsequence to be constant (including zero). Such a subsequence does actually exist because each $p^n - p$ has one of at most $2^L$ sign patterns. Now, for each $\ell \in \{1,…,L\}$, let $v_\ell = 1$ if $p_\ell^{k(n)} - p_\ell \geq 0$ for every $n$; and $v_\ell = -1$ if $p_\ell^{k(n)} - p_\ell \leq 0$ for every $n$. Then,

　$$p_\ell^{k(n)} = p_\ell + |p_\ell^{k(n)} - p_\ell| v_\ell.$$

　So let $z_\ell^n = |p_\ell^{k(n)} - p_\ell| \geq 0$ and define $v^\ell \in \mathbb{R}^L$ by letting $v_\ell^\ell = v_\ell$ and $v_k^\ell = 0$ for every $k \neq \ell$, then

　$$p^{k(n)} = p + \sum_\ell z_\ell^n v^\ell.$$

　Now, define $z_0^n = 1 - \sum_{\ell=1}^L z_\ell^n$, then

　$$p^{k(n)} = z_0^n p + \sum_\ell z_\ell^n (p + v^\ell).$$

　Since $p^{k(n)} \to p$, $z_\ell^n \to 0$ for every $\ell \in \{1,…,L\}$. Thus $z_0^n \to 1$. Hence, for every sufficiently large $n$, $z_0^n > 0$ and $p^{k(n)}$ is a convex combination of $z_0^n$, $z_1^n,…,z_L^n$. Therefore, by the concavity,

　$$e(p^{k(n)},u) \leq z_0^n e(p,u) + \sum_\ell z_\ell^n e(p + v^\ell, u).$$

　Since $e(p^n,u) \to w$, $e(p^{k(n)},u) \to w$. The right-hand side converges to $e(p,u)$. Therefore $w \leq e(p,u)$.

　We have thus proved our preliminary fact that if the sequence $\{e(p^n,u)\}$ in $\mathbb{R}_+$ converges, then it must do so to $e(p,u)$. Let's now prove by contradiction that this implies that $e(p^n,u) \to e(p,u)$. So suppose not, then there are a $\delta > 0$ and a subsequence $\{p^{k(n)}\}$ of $\{p^n\}$ such that

　$$|e(p^{k(n)},u) - e(p,u)| \geq \delta$$

　for all $n$. Since the subsequence $\{e(p^{k(n)},u)\}$ is bounded, it has a further, convergent subsequence. On the one hand, the limit can never be $e(p,u)$, because $|e(p^{k(n)},u) - e(p,u)| \geq \delta$ for all $n$. On the other hand, our preliminary result implies that the limit must be $e(p,u)$. This is a contradiction. We must thus have $e(p^n,u) \to e(p,u)$.

　Let's now turn to the continuity of $e(p,u)$ with respect to $u$. Let $p \in \mathbb{R}^L_+$ be a price vector, $u \in \mathbb{R}$ be a utility level, and $\{u^n\}$ be a sequence of utility levels in $\mathbb{R}$ converging to $u$. We need to prove that $e(p,u^n) \to e(p,u)$. Just as before, it is sufficient to prove that if the sequence $\{e(p,u^n)\}$ in $\mathbb{R}_+$ converges, then it must do so to $e(p,u)$. Let $w$ be the limit of $\{e(p,u^n)\}$. Let $\varepsilon > 0$, $x \in \mathbb{R}^L_+$, $u(x) \geq u$, and $p \cdot x < e(p,u) + \varepsilon$. By the local nonsatiation, we can make $u(x) > u$ while preserving $p \cdot x < e(p,u) + \varepsilon$. Then there exists a positive integer $N$ such that $u(x) > u^n$ for every $n > N$. Thus, for such $n$, $p \cdot x \geq e(p,u^n)$. Take the limit as $n \to \infty$, then $p \cdot x \geq w$. Thus $e(p,u) + \varepsilon > w$. Since this holds for every $\varepsilon > 0$, we must have $e(p,u) \geq w$. To show the reverse inequality $e(p,u) \leq w$, we can assume that $u^n \leq u$ for every $n$. (The reason is as follows: If there is a subsequence such that $u^n \leq u$ for every $n$ in the subsequence, then we can apply this case to subsequence. If there is no such subsequence, then there is a subsequence such that $u^n \geq u$ for every $n$ in the subsequence. Hence $e(p,u) \leq e(p,u^n)$ for such $n$. Taking the limit, we obtain $e(p,u) \leq w$.) Now let $\bar x \in \mathbb{R}^L_+$ and $u(\bar x) \geq u$. Define $B = \{x \in \mathbb{R}^L_+: \bar x \geq x\}$, then $B$ is compact. This and $u^n \leq u$ implies that the truncated EMP

　$$\mathrm{Min}\ p \cdot x \quad \text{s.t.}\ u(x) \geq u^n$$

　has a solution, denoted by $x^n \in B$. Then $x^n \in h(p,u^n)$, that is, $x^n$ a solution to the original, untruncated EMP, because $p \in \mathbb{R}^L_+$. Since $B$ is compact, there is a convergent subsequence $\{x^{k(n)}\}$ of $\{x^n\}$. Denote its limit by $x$. Since $u(\cdot)$ is continuous, $u(x) \geq u$ and hence $p \cdot x \geq e(p,u)$. Moreover, $p \cdot x^{k(n)} = e(p,u^{k(n)})$ and $p \cdot x^{k(n)} \to p \cdot x$. Thus $w = p \cdot x$ and hence $w \geq e(p,u)$.

　Suppose that $u(x)$ is strictly quasiconcave, twice continuously differentiable and that $\nabla u(x) \neq 0$ for all $x$. Then we know that $h(p,u)$ is a function and the Lagrange multiplier $\lambda$ of the EMP must be positive. The first-order condition for the EMP can be considered as a system of $L + 1$ equations and $L + 1$ unknowns:

　$$p - \lambda \nabla u(x) = 0$$

　$$u(x) - u = 0$$

　By the implicit function theorem (Theorem M.E.1), the solution $h(p,u)$ as a function of the parameters $(p,u)$ of the system is differentiable if the Jacobian of this system has a nonzero determinant

　$$\begin{vmatrix} - D^2 u(x) & - p \\ \nabla u(x)^T & 0 \end{vmatrix} \neq 0$$

　at $(p,x)$ satisfying the above two equations. But, then, $p = \lambda \nabla u(x)$ and hence this condition is equivalent to

　$$\begin{vmatrix} - D^2 u(x) & - \nabla u(x) \\ \nabla u(x)^T & 0 \end{vmatrix} \neq 0,$$

　that is,

　$$\begin{vmatrix} D^2 u(x) & \nabla u(x) \\ \nabla u(x)^T & 0 \end{vmatrix} \neq 0.$$

　By Theorem M.D.3(i), this inequality holds if $D^2 u(x)$ is negative definite on $\{y \in \mathbb{R}^L: \nabla u(x) \cdot y = 0\}$. This sufficient condition is a stronger differential version of quasiconcavity, as the latter is equivalent to the condition that $D^2 u(x)$ is negative semidefinite on $\{y \in \mathbb{R}^L: \nabla u(x) \cdot y = 0\}$.
