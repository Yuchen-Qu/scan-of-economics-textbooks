---
title: "Chapter 15 Solutions: General Equilibrium Theory: Some Examples"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "387–416"
printed_pages: "15-1—15-30"
transcribed: "2026-12-03"
---

# Chapter 15　General Equilibrium Theory: Some Examples

**15.B.1.**　(a) The budget constraint implies that

$$p_1(x_{1i}(p)-\omega_{1i})+p_2(x_{2i}(p)-\omega_{2i})\le 0$$

for each $i=1,2$.  Suppose that the above weak inequality $\le$ held with strict inequality $<$, then there would be $(x_{1i},x_{2i})\in B_i(p)$ such that $(x_{1i},x_{2i})\succ_i (x_{1i}(p),x_{2i}(p))$, because the preference of each consumer is locally nonsatiated.  This would contradict the fact that $(x_{1i}(p),x_{2i}(p))$ is the demand at $p$.  We must thus have

$$p_1(x_{1i}(p)-\omega_{1i})+p_2(x_{2i}(p)-\omega_{2i})=0$$

for each $i=1,2$.  Summing over $i=1,2$, we obtain

$$p_1\Bigl(\sum_i x_{1i}(p)-\bar\omega_1\Bigr)+p_2\Bigl(\sum_i x_{2i}(p)-\bar\omega_2\Bigr)=0.$$

(b) If the market for good 1 clears at $p^*$, then $\sum_i x_{1i}(p^*)-\bar\omega_1=0$ and hence $p_2(\sum_i x_{2i}(p^*)-\bar\omega_2)=0$ by the equality of (a).  By $p^{*}_2>0$, this implies that $\sum_i x_{2i}(p^*)-\bar\omega_2=0$.  Hence the market for good 2 clears at $p^*$ as well and $p^*$ is a Walrasian equilibrium price vector.

**15.B.2.**　As we saw in Example 15.B.1, the offer curves of the two consumers are given by

$$OC_1(p)=(\alpha p\cdot\omega_1/p_1,\ (1-\alpha)p\cdot\omega_1/p_2),$$

$$OC_2(p)=(\beta p\cdot\omega_2/p_1,\ (1-\beta)p\cdot\omega_2/p_2).$$

The total demand for good 2 at $p$ is thus

$$(p_1/p_2)\bigl((1-\alpha)\omega_{11}+(1-\beta)\omega_{12}\bigr)+\bigl((1-\alpha)\omega_{21}+(1-\beta)\omega_{22}\bigr).$$

By (b) of Exercise 15.B.1, equating this to $\bar\omega_2=\omega_{21}+\omega_{22}$ gives the equilibrium price ratio

$$p^{*}_1/p^{*}_2=\frac{\alpha\omega_{21}+\beta\omega_{22}}{(1-\alpha)\omega_{11}+(1-\beta)\omega_{12}}.$$

By substituting this into the offer curves, we obtain the equilibrium allocations: $OC_1(p^*)$ is equal to

$$(\omega_{11}\omega_{21}+\beta\omega_{11}\omega_{22}+(1-\beta)\omega_{21}\omega_{12})\Bigl(\frac{\alpha}{\alpha\omega_{21}+\beta\omega_{22}},\ \frac{1-\alpha}{(1-\alpha)\omega_{11}+(1-\beta)\omega_{12}}\Bigr),$$

and $OC_2(p^*)$ is equal to

$$(\omega_{12}\omega_{22}+(1-\alpha)\omega_{11}\omega_{22}+\alpha\omega_{21}\omega_{12})\Bigl(\frac{\beta}{\alpha\omega_{21}+\beta\omega_{22}},\ \frac{1-\beta}{(1-\alpha)\omega_{11}+(1-\beta)\omega_{12}}\Bigr).$$

It is easy to check that

$$\partial(p^{*}_1/p^{*}_2)/\partial\omega_{11}<0,$$

$$\partial OC_{11}(p^*)/\partial\omega_{11}>0,$$

$$\partial OC_{2i}(p^*)/\partial\omega_{11}=\frac{(1-\alpha)(1-\beta)\omega_{12}}{\alpha\omega_{21}+\beta\omega_{22}}>0,$$

$$\partial OC_{12}(p^*)/\partial\omega_{11}>0,$$

and, since $\partial OC_{21}(p^*)/\partial\omega_{11}>0$ and $\bar\omega_2$ is constant,

$$\partial OC_{22}(p^*)/\partial\omega_{11}<0.$$

**15.B.3.**　Let $p^*$ be a Walrasian equilibrium price vector and $x^{*}_i$ be the demand of consumer $i$ $(i=1,2)$.  Since the preference of consumer 1 is locally nonsatiated, the upper contour sets $\{x_1\in\mathbb{R}^{2}_{+}:x_1\succeq_1 x^{*}_1\}$ lies on or above the budget line and the strict upper contour sets $\{x_1\in\mathbb{R}^{2}_{+}:x_1\succ_1 x^{*}_1\}$ lies strictly above the budget line.  Symmetrically, the upper contour sets $\{x_2\in\mathbb{R}^{2}_{+}:x_2\succeq_2 x^{*}_2\}$ lies on or below the budget line and the strict upper contour sets $\{x_2\in\mathbb{R}^{2}_{+}:x_2\succ_2 x^{*}_2\}$ lies strictly above the budget line.  Hence the two sets $\{x_1\in\mathbb{R}^{2}_{+}:x_1\succeq_1 x^{*}_1\}$ and $\{x_2\in\mathbb{R}^{2}_{+}:x_2\succ_2 x^{*}_2\}$ do not intersect; the other two, $\{x_1\in\mathbb{R}^{2}_{+}:x_1\succ_1 x^{*}_1\}$ and $\{x_2\in\mathbb{R}^{2}_{+}:x_2\succeq_2 x^{*}_2\}$, do not either.  Hence the Walrasian equilibrium allocation $x^*=(x^{*}_1,x^{*}_2)$ is Pareto optimal.  See the figure below.

![Figure 15.B.3](../images/chapter15/fig15B3-pareto-optimal.png)

*Figure 15.B.3*

**15.B.4.**　(a) Here is an example of an offer curve (of consumer 1) with the gross substitute property.  The dotted curve is the indifference curve of consumer 1 that goes through $\omega$.

![Figure 15.B.4(a)](../images/chapter15/fig15B4a-gs-offer-curve.png)

*Figure 15.B.4(a)*

(b) As we discussed in the text, at any equilibrium, the offer curves of the two consumers intersect and, conversely, any intersection of the offer curves at an allocation different from $\omega$ corresponds an equilibrium.  In order to verify that the offer curves intersect only once (not counting the intersection at the initial endowments), it is therefore sufficient to show that there is only one equilibrium price ratio $p^{*}_1/p^{*}_2$.  So, let $p^*=(p^{*}_1,1)$ be an equilibrium price vector .  If $p_1>p^{*}_1$, then $OC_{11}(p_1,1)<OC_{11}(p^{*}_1,1)$ and $OC_{12}(p_1,1)<OC_{12}(p^{*}_1,1)$ by the gross substitute property.  Hence $OC_{11}(p_1,1)+OC_{12}(p_1,1)<OC_{11}(p^{*}_1,1)+OC_{12}(p^{*}_1,1)=\bar\omega_1$.  Hence $(p_1,1)$ is not an equilibrium price vector.  Symmetrically, if $p_1<p^{*}_1$, then there $(P_1,1)$ is not an equilibrium price vector either.  Thus the offer curves intersect only once.

(c) Here is an example of a normal offer curve that does not satisfy the gross substitute property.

![Figure 15.B.4(c)](../images/chapter15/fig15B4c-non-gs-offer-curve.png)

*Figure 15.B.4(c)*

(d) Here is an example of a preference, an initial endowment, and the corresponding offer curve that is not normal.

![Figure 15.B.4(d.1)](../images/chapter15/fig15B4d1-non-normal-offer-curve.png)

*Figure 15.B.4(d.1)*

As for the second statement, we consider the case in which the price of commodity 1 increases.  (The case in which the price of commodity 1 increases can be symmetrically proved.)  Let $(p_1,p_2)$ be the initial price vector and $p'_1>p_1$.  Assume that $OC_{1i}(p'_1,p_2)>OC_{1i}(p_1,p_2)$ and $OC_{2i}(p'_1,p_2)<OC_{2i}(p_1,p_2)$.  It is sufficient to prove that if commodity 1 is not inferior, then commodity 2 must be inferior.  Suppose so.  Then, by $p'_1>p_1$ and $OC_{1i}(p'_1,p_2)>OC_{1i}(p_1,p_2)$, the real wealth must have increased from $p_1$ to $p'_1$.  (That is, $p'_1OC_{1i}(p_1,p_2)+p_2OC_{2i}(p_1,p_2)<p'_1\omega_{1i}+p_2\omega_{2i}$.)  Since the relative price of commodity 2 has decreased, this and $OC_{2i}(p'_1,p_2)<OC_{2i}(p_1,p_2)$ together imply that commodity 2 must be inferior.  This completes the proof.

(e) Assume that the offer curve of consumer 1 is normal and that of consumer 2 satisfies the gross substitute property.  If the initial endowments $(\omega_1,\omega_2)$ constitute a Walrasian equilibrium (and preferences are strictly convex), then the two offer curves intersect only at the initial endowments, because they are contained in the upper contour sets of $\omega_1$ and $\omega_2$.  So suppose that the initial endowments do not constitute a Walrasian equilibrium.  Then we first need to establish the following assertion:

If both $p$ and $p'$ are equilibrium price vectors, then, for every $i=1,2$ and every $\ell=1,2$, we have $(OC_{\ell i}(p)-\omega_{\ell i})(OC_{\ell i}(p')-\omega_{\ell i})>0$.

In fact, suppose that we have $(OC_{\ell i}(p)-\omega_{\ell i})(OC_{\ell i}(p')-\omega_{\ell i})\leq 0$.  Since the initial endowments do not constitute an equilibrium, the above weak inequality is satisfied with strict inequality.  Thus one of $OC_{\ell i}(p)-\omega_{\ell i}$ and $OC_{\ell i}(p')-\omega_{\ell i}$ must be positive and the other must be negative.  By the weak axiom of revealed preference, $OC_i(p)$ and $OC_i(p')$ must be outside the other budget constraints, as shown in the figure below:

![Figure 15.B.4(e)](../images/chapter15/fig15B4e-non-equilibrium-endowment.png)

*Figure 15.B.4(e)*

In the Edgeworth box, however, this implies that the offer curve of the other consumer does not satisfy the weak axiom.  This is a contradiction.  Hence, for every $\ell$ and $i$, we must have

$$(OC_{\ell i}(p)-\omega_{\ell i})(OC_{\ell i}(p')-\omega_{\ell i})>0.$$

Therefore, by relabelling the indexes of the commodities if necessary, we can assume that $OC_{11}(p)-\omega_{11}>0$ for every equilibrium price vector $p$.  Now, let $p^*=(p^{*}_1,1)$ be an equilibrium price vector such that if $p=(p_1,1)$ is any other equilibrium price vector, then $p^{*}_1<p_1$.  For any $p=(p_1,1)$ with $p^{*}_1<p_1$, by normality, we have either

$$OC_{11}(p^*)>OC_{11}(p)$$

or

$$OC_{11}(p^*)<OC_{11}(p)\ \text{and}\ OC_{21}(p^*)<OC_{21}(p).$$

Since $OC_{11}(p^*)-\omega_{11}>0$ and $p^{*}_1<p_1$, if the second case applies, then $p_1(OC_{11}(p)-\omega_{11})+OC_{21}(p)-\omega_{2i}>0$, which is a contradiction to the budget constraint.  Thus the second case is actually impossible and the first case applies.  On the other hand, by the gross substitute property, we have $OC_{12}(p^*)>OC_{12}(p)$.  Hence $\omega_1=OC_{11}(p^*)+OC_{12}(p^*)>OC_{11}(p)+OC_{12}(p)$.  Thus $p$ is not an equilibrium price vector.  Thus the Walrasian equilibrium price vector $p^*$ is unique.  Therefore, the two offer curves intersect only once, except for the initial endowments.

(f) Here is an example in which two normal offer curves intersect several times.

![Figure 15.B.4(f)](../images/chapter15/fig15B4f-multiple-intersections.png)

*Figure 15.B.4(f)*

**15.B.5.**　First, we can derive from the quasilinearity that $OC_{21}(p_1,p_2)^{-9}=p_2/p_1$, that is, $OC_{21}(p_1,p_2)=(p_2/p_1)^{-1/9}$.  The budget constraint then implies that $OC_{11}(p_1,p_2)=2+r(p_2/p_1)-(p_2/p_1)^{8/9}$.  Hence the offer curve of consumer 1 is as given in Example 15.B.2.  We can similarly show that the offer curve of consumer 2 is also as given in the example.  Rearranging the equality of the total demand of the second good and its total supply and substituting $r=2^{8/9}-2^{1/9}$, we obtain

$$(p_1/p_2)^{8/9}-(p_1/p_2)^{1/9}=(2^{8/9}-2^{1/9})(p_1/p_2-1).$$

Then $p_1/p_2=1/2,1,2$ are solutions of this equation, and hence equilibrium price ratios.

**15.B.6.**　We can obtain the offer curves from the first-order conditions of the utility maximization problem:

$$OC_1(p)=\frac{p_1}{p_1^{2/3}+(12/37)p_2^{2/3}}\bigl(p_1^{-1/3},\ (12/37)p_2^{-1/3}\bigr),$$

$$OC_2(p)=\frac{p_2}{(12/37)p_1^{2/3}+p_2^{2/3}}\bigl((12/37)p_1^{-1/3},\ p_2^{-1/3}\bigr).$$

Set $p_2=1$ and write $q=p_1^{1/3}$, then

$$OC_{11}(p)+OC_{12}(p)=\frac{q^2}{q^2+12/37}+\frac{(12/37)q^{-1}}{(12/37)q^2+1}$$

$$=\frac{q^5+(37/12)q^3+q^2+12/37}{q^5+(12/37+37/12)q^3+q}.$$

We can check that $OC_{11}(p)+OC_{12}(p)=1$ if and only if

$$12q^3-37q^2+37q-12=(q-1)(4q-3)(3q-4)=0.$$

Thus $q=1,3/4,4/3$.  Hence the equilibrium price ratios are given by

$$p^{*}_1/p^{*}_2=1,\ (3/4)^{1/3},\ (4/3)^{1/3}.$$

**15.B.7.**　We shall prove that the set of Pareto optimal allocation looks like a curve in the Edgeworth box.  More precisely, we show that there is a one-to-one, continuous mapping from a (non-degenerated) bounded closed interval of $\mathbb{R}$ into the Edgeworth whose image is equal to the Pareto set.  This is sufficient for the first assertion of the exercise.  For each $i=1,2$, let $u_i(\cdot)$ be a utility function of consumer i.  It is continuous, strongly monotone, and strictly quasiconcave.

Note first that, since $u_2(\cdot)$ is continuous, the set $\{u_2(x_2)\in\mathbb{R}:0\le x_2\le\bar\omega\}$ is a (non-degenerated) closed bounded interval.  Denote it by $[\delta_0,\delta_1]$.

For each $\delta\in[\delta_0,\delta_1]$, consider maximizing $u_1(x_1)$ under the constraints $0\le x_1\le\bar\omega$ and $u_2(\bar\omega-x_1)\ge\delta$.  This maximization problem is feasible and, by the compactness of $\{x_1:0\le x_1\le\bar\omega,\ u_2(\bar\omega-x_1)\ge\delta\}$, there is at least one solution.  We shall now prove that the strict quasiconcavity of the $u_i(\cdot)$ implies that such a solution is unique.  Let $x_1$ and $x'_1$ be distinct solutions, then $u_1((1/2)x_1+(1/2)x'_1))>u_1(x_1)=u_1(x'_1)$.  We can assume without loss of generality that $u_2(\bar\omega-x_1)\ge u_2(\bar\omega-x'_1)\ge\delta$.  Then, by continuity and strong monotonicity, there exists a unique $\lambda\in[0,1]$ such that $u_2(\lambda(\bar\omega-x_1))=u_2(\bar\omega-x'_1)$.  By $x_1\ne x'_1$ and $u_1(x_1)=u_1(x'_1)$, we have $\lambda(\bar\omega-x_1)\ne\bar\omega-x'_1$.  Hence

$$u_2((1/2)\lambda(\bar\omega-x_1)+(1/2)(\bar\omega-x'_1))>u_2(\lambda(\bar\omega-x_1))=u_2(\bar\omega-x'_1).$$

Thus $u_2(\bar\omega-((1/2)x_1+(1/2)x'_1))>\delta$.  Therefore $(1/2)x_1+(1/2)x'_1$ is feasible and attains a higher utility than $x_1$ and $x'_1$, a contradiction.  Thus there must be a unique solution, which we denote by $\varphi_1(\delta)\in\mathbb{R}^{2}_{+}$.  Define the mapping $\varphi:[\delta_0,\delta_1]\to\{(x_1,x_2)\in\mathbb{R}^{2}_{+}\times\mathbb{R}^{2}_{+}:x_1+x_2=\bar\omega\}$ by

$$\varphi(\delta)=(\varphi_1(\delta),\ \bar\omega-\varphi_1(\delta)).$$

It is now sufficient to prove that $\varphi(\cdot)$ is one-to-one and continuous, and its image is equal to the Pareto set.  The equality to the Pareto set follows from its construction.  As for being one-to-one, note that $u_2(\bar\omega-\varphi_1(\delta))=\delta$; otherwise, by strong monotonicity, a small transfer collinear with $\bar\omega-\varphi_1(\delta)$ from consumer 2 to 1 would increase the utility level of consumer 1, a contradiction.  It thus remains to verify the continuity.  For this, it suffices to prove that $\varphi_1(\cdot)$ is continuous.  Let $\{\delta^n\}$ be a sequence in $[\delta_0,\delta_1]$ converging to $\delta$.  We shall prove that if $\varphi_1(\delta^n)\to x_1$, then $x_1=\varphi_1(\delta)$.  Note first that, by continuity, $u_2(\bar\omega-x_1)\ge\delta$ and hence $u_1(x_1)\le u_1(\varphi_1(\delta))$.  By strong monotonicity, for any sufficiently large $n$, we can find $x^{n}_1$ such that $u_2(\bar\omega-x^{n}_1)\ge\delta^n$ and $x^{n}_1\to\varphi_1(\delta)$.  Thus $u_1(x^{n}_1)\le u_1(\varphi_1(\delta^n))$.  Hence $u_1(\varphi_1(\delta))\le u_1(x_1)$.  Thus $u_1(\varphi_1(\delta))=u_1(x_1)$.  By $u_2(\bar\omega-x_1)\ge\delta$, we obtain $x_1=\varphi_1(\delta)$.

For the second assertion of the exercise, it is sufficient to prove that if the preferences of the consumers are homothetic and the Pareto set ever cuts the diagonal in the interior of the Edgeworth box, then the Pareto set must coincide with the diagonal.  Let $(\bar\delta\bar\omega,(1-\bar\delta)\bar\omega)$ $(\bar\delta\in(0,1))$ a Pareto optimal allocation on the diagonal.  By the definition of a homothetic preference (Definition 3.B.6), $(\delta\bar\omega,(1-\delta)\bar\omega)$ is Pareto optimal for every $\delta\in(0,1)$.  By strong monotonicity, $(0,\bar\omega)$ and $(\bar\omega,0)$ are also Pareto optimal.  Hence every allocation on the diagonal is Pareto optimal.  By our previous result (the existence of the one-to-one, continuous mapping $\varphi(\cdot)$), the diagonal exhausts all Pareto optimal allocations.  Hence the Pareto set is equal to the diagonal.

**15.B.8.**　Suppose that the preference of consumer i $(i=1,2)$ is represented by a utility function $u_i:\mathbb{R}^{2}_{+}\to\mathbb{R}$ of the quasi-linear form $u_i(x_i)=x_{1i}+\phi_i(x_{2i})$, where $\phi_i:\mathbb{R}_{+}\to\mathbb{R}$ is continuous.  We shall first prove that $\phi_i(\cdot)$ is strictly monotone and strictly concave.  In fact, its strict monotonicity is an immediate consequence of that of the preference.  As for the strict concavity, let $x_{2i}\ne x'_{2i}$ and $\lambda\in(0,1)$.  By definition,

$$u_i(\phi_i(x'_{2i})-\phi_i(0),\ x_{2i})=u_i(\phi_i(x_{2i})-\phi_i(0),\ x'_{2i}).$$

Hence, by the strict convexity of the preference,

$$u_i(\lambda(\phi_i(x'_{2i})-\phi_i(0))+(1-\lambda)(\phi_i(x_{2i})-\phi_i(0)),\ \lambda x_{2i}+(1-\lambda)x'_{2i})>\lambda u_i(\phi_i(x'_{2i})-\phi_i(0),\ x_{2i})+(1-\lambda)u_i(\phi_i(x_{2i})-\phi_i(0),\ x'_{2i}).$$

This is equivalent to

$$\phi_i(\lambda x_{2i}+(1-\lambda)x'_{2i})>\lambda\phi_i(x_{2i})+(1-\lambda)\phi_i(x'_{2i}).$$

Thus $\phi_i(\cdot)$ is strictly concave.

Now define $\varphi:[0,\bar\omega_2]\to\mathbb{R}$ by $\varphi(x_{21})=\phi_1(x_{21})+\phi_2(\bar\omega_2-x_{2i})$, then $\varphi(\cdot)$ is continuous and strictly concave.  Hence there exists a unique maximum $x^{*}_{21}\in[0,\bar\omega_2]$.

In order to verify the assertion of the exercise, it is now sufficient to prove that if $x=(x_1,x_2)\in\mathbb{R}^{2}_{++}\times\mathbb{R}^{2}_{++}$ is a nonwasteful feasible allocation in the interior of the Edgeworth box and $x_{21}\ne x^{*}_{21}$, then $x$ is not Pareto optimal.  In fact, let $x$ be as such.  Then, by the strict concavity of $\varphi(\cdot)$, for every $\lambda\in(0,1)$, we have

$$\varphi((1-\lambda)x_{21}+\lambda x^{*}_{21})>(1-\lambda)\varphi(x_{21})+\lambda\varphi(x^{*}_{21})>\varphi(x_{21}).$$

For each $i=1,2$, define $\delta_{\lambda i}\in\mathbb{R}$ as

$$-\phi_i((1-\lambda)x_{2i}+\lambda x^{*}_{2i})+\phi_i(x_{2i})+(1/2)(\varphi((1-\lambda)x_{21}+\lambda x^{*}_{21})-\varphi(x_{21})),$$

then $\delta_{\lambda i}+\delta_{\lambda 2}=0$ by the definition of $\varphi(\cdot)$, and $\delta_{\lambda i}\to 0$ as $\lambda\to 0$ by continuity.  Since $x_{1i}>0$, we have $x_{1i}+\delta_{\lambda 1}>0$ for each i for any sufficiently small $\lambda\in(0,1)$.  Moreover,

$$\begin{aligned}u_i(x_{1i}+\delta_{\lambda i},\ (1-\lambda)x_{2i}+\lambda x^{*}_{2i})&=x_{1i}+\delta_{\lambda i}+\phi_i((1-\lambda)x_{2i}+\lambda x^{*}_{2i})\\&=x_{1i}+\phi_i(x_{2i})+(1/2)(\varphi((1-\lambda)x_{21}+\lambda x^{*}_{21})-\varphi(x_{21}))\\&>x_{1i}+\phi_i(x_{2i})=u_i(x_{1i},x_{2i}).\end{aligned}$$

Thus $x$ is not a Pareto optimal allocation.  The figure below depicts the set of the Pareto optimal allocations in the interior of the Edgeworth box.

![Figure 15.B.8: the Pareto set of a quasi-linear economy](../images/chapter15/fig15B8-pareto-set.png)

*Figure 15.B.8: the Pareto set of a quasi-linear economy*

In connection with the discussion of Chapter 10, this fact implies that in the absence of wealth effects, a Pareto optimal allocation (in the interior of the Edgeworth box) of the non-numeraire commodities are uniquely determined.  The differences in the consumers' utility levels at different Pareto optimal allocations (this time including the numeraire) can all be generated simply by redistributing the numeraire.

**15.B.9.**　The offer curves of the two consumers are rather trivial when the prices of the two commodities are both positive.  Their graphs are $\{(x_{p\alpha},x_{b\alpha})\in\mathbb{R}^{2}_{++}:x_{p\alpha}=x_{c\alpha}\}$ and $\{(x_{p\beta},x_{b\beta})\in\mathbb{R}^{2}_{++}:x_{p\beta}=(x_{b\beta})^{1/2}\}$.  When one of the two commodities has zero price, the offer curves are given by

$$OC_\alpha(p_p,p_b)=\begin{cases}\{(x_{p\alpha},0):x_{p\alpha}\ge 0\}&\text{if }p_p=0\text{ and }p_b>0,\\\{(\omega_{p\alpha},x_{b\alpha}):x_{b\alpha}\ge\omega_{p\alpha}\}&\text{if }p_p>0\text{ and }p_b=0,\end{cases}$$

$$OC_\beta(p_p,p_b)=\begin{cases}\{(x_{p\beta},20):x_{p\beta}\ge 20^{1/2}\}&\text{if }p_p=0\text{ and }p_b>0,\\\{(0,x_{b\alpha}):x_{b\alpha}\ge 0\}&\text{if }p_p>0\text{ and }p_b=0.\end{cases}$$

These are depicted in the following figures.  (Note that $4<20^{1/2}<5$.)

![Figure 15.B.9.1: offer curves at zero prices (total Perrier 30)](../images/chapter15/fig15B9-1-zero-price-offer-curves.png)

*Figure 15.B.9.1: offer curves at zero prices (total Perrier 30)*

![Figure 15.B.9.2: offer curves when Alphonse holds 5 units of Perrier](../images/chapter15/fig15B9-2-boundary-equilibria.png)

*Figure 15.B.9.2: offer curves when Alphonse holds 5 units of Perrier*

Thus, when $\omega_{p\alpha}=30$, all equilibria are on the boundary of the Edgeworth box and the equilibrium price ratio and allocations are given by $p_p/p_b=0$ and $\{((30-x_{p\beta},0),(x_{p\beta},20)):20^{1/2}\le x_{p\beta}\le 30\}$.  When $\omega_{p\alpha}=5$, the interior equilibrium is the intersection on the above figure.  The boundary equilibria have the price ratio $p_b/p_p=0$ and allocations $\{((5,x_{c\alpha}),(0,20-x_{b\alpha})):5\le x_{b\alpha}\le 20\}$.

Note that, when $\omega_{p\alpha}$ decreases from 30 to 5, Alphonse's utility level increases and Betatrix's utility level decreases, regardless of the choice of equilibria to be compared.  This is because, when $\omega_{p\alpha}=30$, Perrier is too abundant relative to Brie and its equilibrium price is zero, implying that Betatrix essentially consumes the total endowment of the economy.  When $\omega_{p\alpha}=5$, Perrier is scarce enough to have positive price and Alphonse can afford positive consumptions of both goods.  The price of Brie can even be driven down to zero, in which case he essentially consumes the total endowment of the economy.
**15.B.10.**　(a) Suppose that the preferences of the two consumers are quasilinear with respect to commodity 2 and that $\omega_{21}=0$.  Suppose for a moment that $\omega'_{21}=0$, so that there is no increase in the endowment of consumer 1 for commodity 1.

2.  Here is an example in which an increase in the endowment of consumer 1 for commodity 1 may lead a decrease in his utility.

![Figure 15.B.10(a)](../images/chapter15/fig15B10a-endowment-increase.png)

*Figure 15.B.10(a)*

Since equilibrium allocations depend continuously on the initial endowments, we can still have a decrease in the utility of consumer 1 when $\omega'_{21}$ is positive, but sufficiently small.  We can thus take $\omega'_2\gg\omega_2$ as asked for in the exercise.

In this example, the small increment in the initial endowment leads to a substantial decrease in the relative price of commodity 1.  Since the wealth of consumer 1 comes exclusively from commodity 1, his real wealth then decreases, despite the increase in his endowment.  Hence his utility decreases.  This fact is often discussed in the theory of a quantity-setting monopoly: It is not in the monopolist's best interest to supply all it could potentially do, because an increase in supply leads a decrease in price.

(b) Let $(p,x)$ be an equilibrium of the original endowments $(\omega_1,\omega_2)$ and $(p',x')$ be an equilibrium of the new endowments $(\omega'_1,\omega'_2)$.  In order to apply the result of Exercise 15.B.8, assume that both $x$ and $x'$ belong to the interior of the Edgeworth box.  By the first fundamental theorem of welfare economics, both $x$ and $x'$ are Pareto optimal.  Thus by the result of Exercise 15.B.8, we have $x_{11}=x'_{11}$ and $x'_{12}=x'_{12}$.  Hence, by the definition of quasilinearity (Definition 3.B.7), we can assume without loss of generality that $p=p'$.  By the strong monotonicity of the preferences, $p\gg 0$.  Hence, by $\omega'_1\ge\omega_1$ and $\omega'_1\ne\omega_1$, we have $p\cdot\omega'_1>p\cdot\omega_1$.  Since $p\cdot x'_1=p\cdot\omega'_1>p\cdot\omega_1=p\cdot x_1$, we obtain $x'_1\succ_1 x_1$.

(c) Here is an example of the transfer paradox:

![Figure 15.B.10(c)](../images/chapter15/fig15B10c-transfer-paradox.png)

*Figure 15.B.10(c)*

In this example, a positive transfer is made from consumer 2 to consumer 1.  If the price ratio were kept to be at the original level $p_1/p_2$, then there would be an excess demand for commodity 1.  Thus the price ratio needs to change to recover an equilibrium.  In this example, $p_1/p_2$ decreases, but this decrease induces a negative wealth effect on consumer 1 because he is the net supplier of commodity 1.  Hence his equilibrium consumptions goes down from $x_1$ to $x'_1$.

(d) Following the hint, we shall prove that there are other equilibria at the original endowment $\omega$.  In the figure of (c), draw the budget line that goes through the original endowment $\omega$ and the new equilibrium $x'$.  This budget line must be steeper than that of $p'$ because $\omega_1\ll\omega'_1$.  Hence the demand of consumer 1 on this budget line must be in the north-west of $x'$.  Of course, his offer curve with $\omega_1$ must go through this demand, as well as the original equilibrium allocation $x$.  Hence, as the relative price of commodity 1 increases, his offer curve must cut the contract curve from above at $x$.  Symmetrically, as the relative price of commodity 1 increases, the offer curve of consumer 2 must cut the contract curve from below at $x$.  This is illustrated in the following figure:

![Figure 15.B.10(d)](../images/chapter15/fig15B10d-three-equilibria.png)

*Figure 15.B.10(d)*

Now recall that these two offer curves must go through the initial endowments.  It will then be easy to convince yourself that, in whatever way you will extend the offer curves, they must intersect at at least two other points.  Hence there are at least three equilibria with the original endowments.

**15.C.1.**　(a) This is a simple consequence of two simple facts, both of which are already mentioned in the text: First, a Walrasian equilibrium is Pareto optimal.  Second, under the strict convexity assumptions, there is a unique Pareto optimal allocation.

(b) Here is an example in which the slope of the excess demand function may change its sign.  Here, given $p=1$, the equilibrium wage level is $w^*$ and, at wage levels $w_1$ and $w_2$ with $w_1<w_2<w^*$, we have $0<z_1(w_1)<z_1(w_2)$.  Hence $z_1(\cdot)$ must have a positive slope somewhere between $w_1$ and $w_2$, and a negative slope somewhere between $w_2$ and $w^*$.

![Figure 15.C.1(b)](../images/chapter15/fig15C1b-excess-demand-slope.png)

*Figure 15.C.1(b)*

To prove that the slope of the excess demand function is negative in a neighborhood of the equilibrium wage level $w^*$, assume its differentiability and denote the wealth level by $v=w\bar L+\pi(w)$, then

$$z'_1(w^*)=(\partial x_1/\partial w)(w^*,w^*\bar L+\pi(w^*))+(\partial x_1/\partial v)(w^*,w^*\bar L+\pi(w^*))(\bar L+\pi'(w^*))+y'_1(w^*).$$

Here, by (vi) of Proposition 5.C.1, $\pi'(w^*)=-y_1(w^*)$ and hence $\bar L+\pi'(w^*)=\bar L-y_1(w^*)=x_1(w^*,w^*\bar L+\pi(w^*))$.  Thus the sum of the first two terms is equal to the diagonal element corresponding to labor of the Slutsky matrix of this consumer.  Hence it is negative by Propositions 3.G.2 and 3.G.3.  By (vii) of Proposition 5.C.1, $y'_1(w^*)<0$.  Hence $z'_1(w^*)<0$.

(c) Suppose that the two consumers are endowed with the same amount of labor.  Then, at any wage level, the total wealth of the economy is split equally between them.  Here is an example of multiple equilibria.  It is a modification of Example 4.C.1.

![Figure 15.C.1(c.1)](../images/chapter15/fig15C1c1-multiple-equilibria.png)

*Figure 15.C.1(c.1)*

If the firm operates under constant returns to scale, then there is a unique equilibrium allocation.  To prove this, note first that the profit of the firm must be zero at any equilibrium.  Thus, to find an equilibrium, we can assume that $\pi(w)=0$ for every $w$.  Since, in addition, the individuals are endowed with labor alone, they are always net suppliers of labor.  Thus their offer curves look as follows.

![Figure 15.C.1(c.2)](../images/chapter15/fig15C1c2-unique-equilibrium.png)

*Figure 15.C.1(c.2)*

Hence the total offer curve, that is, the sum of the two offer curves, also looks as above, and the equilibrium is described as an intersection of the total offer curves and the boundary of the production set, according to the profit maximization requirement of an equilibrium.  Since the total offer curve can cross the boundary only once (otherwise, the labor demand function would be multi-valued), an equilibrium must be unique.

**15.C.2.**　It is sufficient to calculate the Pareto optimal production levels, which is a solution to the maximization problem

$$u(z^{1/2},1-z)=\ln z^{1/2}+\ln(1-z).$$

By the first-order condition, $z=1/3$.  If we fix the output price to be one, then the equilibrium wage is $3^{1/2}/2$.  The equilibrium profit is $1/(2\cdot3^{1/2})$.  The equilibrium consumption is $(1/3^{1/2},2/3)$.

**15.D.1.**　(a) For any allocation $z=(z_1,z_2)$ in the Edgeworth box, we have $z_{21}/z_{11}>\bar z_2/\bar z_1>z_{22}/z_{12}$ if and only if $z$ lies above the diagonal; $z_{21}/z_{1i}<\bar z_2/\bar z_1<z_{22}/z_{12}$ if and only if $z$ lies below the diagonal.  Hence the assertion follows.

(b) For this question, first recall that the differentiability of the cost function of $c_j(\cdot)$ (or equivalently, the uniqueness of $a_j(w)$ at every $w$) is equivalent to saying that $f_j(\cdot)$ is strictly quasiconcave.  This implies that the marginal rates of substitution changes strictly monotonically along the unit isoquant curve, and thus (together with the homogeneity of degree zero) that, for any $z_j$ and $z'_j$, if $z_{2j}/z_{1j}\ne z'_{2j}/z'_{1j}$, then the marginal rates of substitution at $z_j$ and $z'_j$ are different.

Now suppose that a ray from the origin of firm 1 and the Pareto set of factor allocations intersect at $z=(z_1,z_2)$ (which is not the origin) and let $z'=(z'_1,z'_2)$ be another point on the ray.  (The case in which a ray starts from the origin of firm 2 can be similarly proved.)  It is sufficient to prove that $z'$ is not Pareto optimal.  By definition, $z_{21}/z_{11}=z'_{21}/z'_{11}\ne\bar z_2/\bar z_1$.  Thus $z_{22}/z_{12}\ne z'_{22}/z'_{12}$.  The equality $z_{21}/z_{11}=z'_{21}/z'_{11}$ implies that the marginal rates of substitution of firm 1 at $z_1$ and $z'_1$ are the same.  The inequality $z_{22}/z_{12}\ne z'_{22}/z'_{12}$ implies that the marginal rates of substitution of firm 2 at $z_2$ and $z'_2$ are different.  By Pareto optimality, the marginal rates of substitution of firm 1 at $z_1$ and that of firm 2 at $z_2$ are the same.  Therefore, the marginal rate of substitution of firm 1 at $z'_1$ and that of firm 2 at $z'_2$ are different.  Hence $z'$ is not Pareto optimal.  Note that this result is equivalent to saying that the factor intensities at different Pareto optimal allocations are different.

Let's now show the (strict) monotonicity of the factor intensities and of the supporting relative factor prices along the Pareto set.  It is sufficient to prove that of the former.  By Exercise 15.B.7, there exist a bounded, closed (non-degenerated) interval $[\delta_0,\delta_1]$ and a continuous, one-to-one map $\varphi(\cdot)$ from $[\delta_0,\delta_1]$ into the Edgeworth box whose image coincides with the Pareto set of factor allocations.  Define a map $\psi(\cdot)$ from $[\delta_0,\delta_1]$ into $\mathbb{R}$ by letting $\psi(\delta)$ be the factor intensity at $\delta\in[\delta_0,\delta_1]$, then $\psi(\cdot)$ is continuous.  We want to prove that it is (strictly) monotone.  In fact, if not, then the intermediate value theorem would imply that it is not one-to-one.  That is, two different Pareto optimal allocations would have the same factor intensity.  But this contradicts the result in the preceding paragraph.  Hence $\psi(\cdot)$ is strictly monotone, implying the (strict) monotonicity of the factor intensity along the Pareto set.

**15.D.2.**　Let $z=(z_1,z_2)$ and $z'=(z'_1,z'_2)$ be two feasible factor allocations.  Let $\lambda\in[0,1]$.  We want to prove that the consumption vector

$$\lambda(f_1(z_1),f_2(z_2))+(1-\lambda)(f_1(z'_1),f_2(z'_2))$$
$$=(\lambda f_1(z_1)+(1-\lambda)f_1(z'_1),\lambda f_2(z_2)+(1-\lambda)f_2(z'_2))$$

is in the production possibility set.  Clearly,

$$(\lambda z_1+(1-\lambda)z'_1)+(\lambda z_2+(1-\lambda)z'_2))\le\bar\omega$$

and, by concavity,

$$f_1(\lambda z_1+(1-\lambda)z'_1)\ge\lambda f_1(z_1)+(1-\lambda)f_1(z'_1),$$
$$f_2(\lambda z_2+(1-\lambda)z'_2)\ge\lambda f_2(z_2)+(1-\lambda)f_2(z'_2).$$

Hence the proof is completed.

**15.D.3.**　We shall give two proofs.  The first one uses Figure 15.D.6(a).  The second one is more formal along the line of the Proof of Proposition 15.D.1.  In both proofs, we consider the case in which the price of good 1 increases.  The case in which the price of good 2 increases can be treated similarly.

For the first proof, suppose that the price of good 1 increases from $p_1$ to $\lambda p_1$, where $\lambda>1$.  Let $w^*=(w^*_1,w^*_2)$ be the equilibrium factor price vector of $(p_1,p_2)$ and $w^{**}=(w^{**}_1,w^{**}_2)$ be that of $(\lambda p_1,p_2)$.  We want to show that $w^{**}_1>\lambda w^*_1$.  Of course, both $w^*$ and $\lambda w^*$ are on the same ray.  Since $p_2$ does not change, both $w^*$ and $w^{**}$ are on the same unit-cost curve $\{w:c_2(w)=p_2\}$ of firm 2, which is downward-sloping.  By the equilibrium condition and the homogeneity of degree one of $c_1(\cdot)$, both $w^{**}$ and $\lambda w^*$ are on the same unit-cost curve $\{w:c_1(w)=\lambda p_1\}$.  The positions of $w^*$, $\lambda w^*$, and $w^{**}$ are depicted in the figure below:

![Figure 15.D.3](../images/chapter15/fig15D3-factor-price-wp.png)

*Figure 15.D.3*

Hence we must have $w^{**}_1>\lambda w^*_1$.

For the second proof, note from the Proof of Proposition 15.D.1 that $dw_1=(a_{22}(w^*)/|A|)dp_1$.  Thus, by $p_1=a_{11}(w^*)w^*_1+a_{21}(w^*_2)w^*_2$,

$$dw_1/w^*_1-dp_1/p_1$$
$$=((a_{22}(w^*)/|A|w^*_1-1/p_1)dp_1$$
$$=\frac{a_{22}(w^*)}{w^*_1}\left\{\frac{1}{|A|}-\frac{1}{a_{11}(w^*)a_{22}(w^*)+a_{21}(w^*)a_{22}(w^*)(w^*_2/w^*_1)}\right\}dp_1.$$

**15.D.4.**　(a) The utility function of consumer $i$ ($i=1,2$) is denoted by $u_i(\cdot)$.  The production function of firm $j$ ($j=1,2$) is denoted by $f_j(\cdot)$, which is assumed to be homogeneous of degree one.  A price vector of the two consumption goods is denoted by $p=(p_1,p_2)\in\mathbb{R}^2_+$, a price vector of the two inputs by $w=(w_1,w_2)\in\mathbb{R}^2_{++}$, the consumption vector of consumer $i$ by $x_i\in\mathbb{R}^2_+$ and the input demand of firm $j$ by $z_j\in\mathbb{R}^2_+$.  Write $x=(x_1,x_2)$ and $z=(z_1,z_2)$ for short.  Then an equilibrium is defined as a vector $(p^*,w^*,x^*,z^*)$ such that

1. (Utility Maximization) For each $i$, $x^*_i$ solves the constraint maximization problem

$$\text{Max } u_i(x_i)\text{ s.t. }p^*\cdot x_i\le w^*_i.$$

2. (Profit Maximization) For each $j$, $z^*_j$ solves the constraint maximization problem

$$\text{Max } p^*_jf_j(z_j)-w^*\cdot z_j\text{ s.t. }z_j\in\mathbb{R}^2_+.$$

3. (Market Clearing) $\sum_i x^*_i=(f_1(z^*_1),f_2(z^*_2))$ and $\sum_j z^*_j=(1,1)$.

Of course, Condition 2 can be replaced by the first-order condition $p^*_j=c_j(w^*_1,w^*_2)$ and $z^*_{1j}/z^*_{2j}=a_{1j}(w^*)/a_{2j}(w^*)$.

(b) Suppose now that we have two equilibria $(p^*,w^*,x^*,z^*)$ and $(p^{**},w^{**},x^{**},z^{**})$.  Assume without loss of generality that $p^*_1=p^{**}_1=1$ and $f_1(z^*_1)\le f_1(z^{**}_1)$ and $f_2(z^*_2)\ge f_2(z^{**}_2)$.  Note that $w^*_1/p^*_2=f_2(z^*_2)$, $w^*_2=f_1(z^*_1)$, $w^{**}_1/p^{**}_2=f_2(z^{**}_2)$, $w^{**}_2=f_1(z^{**}_1)$ by the utility maximization and the market clearing.  According to Exercise 15.D.1(b), the input allocations $z^*$ and $z^{**}$ can be depicted as follows:

![Figure 15.D.4(b.1)](../images/chapter15/fig15D4b1-two-factor-allocations.png)

*Figure 15.D.4(b.1)*

Hence $w^*_2/w^*_1\ge w^{**}_2/w^{**}_1$.  Thus, as we can see with the unit cost curves (and because of $p^*_1=p^{**}_1=1$), we must have $w^*_2\ge w^{**}_2$, that is, the price of input 2 cannot increase even in the absolute value:

![Figure 15.D.4(b.2)](../images/chapter15/fig15D4b2-unit-cost-curves-w.png)

*Figure 15.D.4(b.2)*

Hence $f_1(z^*_1)\ge f_1(z^{**}_1)$.  Thus $f_1(z^*_1)=f_1(z^{**}_1)$ and $f_2(z^*_2)=f_2(z^{**}_2)$.  Since the $f_j(\cdot)$ are strictly quasiconcave, this implies that $z^*=z^{**}$.  Hence, by $p^*_1=p^{**}_1=1$, $w^*=w^{**}$ and $p^*_2=p^{**}_2$.

(c) Suppose now that we have two equilibria $(p^*,w^*,x^*,z^*)$ and $(p^{**},w^{**},x^{**},z^{**})$.  Assume without loss of generality that $p^*_1=p^{**}_1=1$.  We only show that it is not inconsistent to have $f_1(z^*_1)<f_1(z^{**}_1)$, $f_2(z^*_2)>f_2(z^{**}_2)$, $w^*_1=f_1(z^*_1)$, $w^{**}_1=f_1(z^{**}_1)$, $w^*_1/p^*_2=f_2(z^*_2)$, and $w^{**}_2/p^{**}_2=f_2(z^{**}_2)$ at the same time.  In fact, again, we know from the unit cost curves that $w^*_1<w^{**}_1$ and $w^*_2>w^{**}_2$.  But, as we saw in the proof of Exercise 15.D.3, the profit maximization and the factor market clearing implies that $w^{**}_2/w^*_2<p^{**}_2/p^*_2$, that is, $w^{**}_2/p^{**}_2<w^*_2/p^*_2$.  This last inequality is nothing but $f_2(z^*_2)>f_2(z^{**}_2)$.

**15.D.5.**　Denote the initial factor allocation by $z=(z_1,z_2)$ and the new factor allocation by $z'=(z'_1,z'_2)$, after the endowment of input 1 increases from $\bar z_1$ to $\bar z'_1$.  Note on Figure 15.D.7 that $z_j$ and $z'_j$ are proportional for each $j=1,2$, and that $z'_1\gg z_1$.  In particular, $z'_{21}>z_{21}$.  Since the endowment of input is fixed at the level of $\bar z_2$, this implies that $z'_{22}<z_{22}$.  By proportionality, $z'_{12}<z_{12}$.  Thus, $\bar z'_1-z'_{11}<\bar z_1-z_{11}$, that is, $z'_{11}-z_{11}>\bar z'_1-\bar z_1$.  Hence, by dividing the left hand side by $z_{11}$ and the right hand side by $\bar z_1$ (and because of $z_{11}<\bar z_1$), we obtain $z'_{11}/z_{11}>\bar z'_1/\bar z_1$.  By the homogeneity of degree one and the proportionality, we have $f_1(z')/f_1(z)>\bar z'_1/\bar z_1$.

**15.D.6.**　(a) Writing $w^*=(w^*_1,w^*_2)$, the equilibrium conditions for $w^*$ and $(q^*_1,q^*_2)$ are that

$$c_1(w^*)\ge p_1\text{, and }c_1(w^*)=p_1\text{ whenever }q^*_1>0;$$
$$c_2(w^*)\ge p_2\text{, and }c_2(w^*)=p_2\text{ whenever }q^*_2>0;$$
$$a_{11}(w^*)q^*_1+a_{12}(w^*)q^*_2=\bar z_1;$$
$$a_{21}(w^*)q^*_1+a_{22}(w^*)q^*_2=\bar z_2.$$

(b) Suppose first that an equilibrium $\hat w$ and $(q^*_1,q^*_2)$ satisfies

$$c_1(\hat w)=p_1\text{ and }q^*_1>0;\quad c_2(\hat w)=p_2\text{ and }q^*_2>0.$$

By the factor intensity condition, (the inverse of) the slope $a_{11}(\hat w)/a_{21}(\hat w)$ of the optimal input vector of firm 1 must be greater the slope $a_{12}(\hat w)/a_{22}(\hat w)$ of the optimal input vector of firm 2.  By the market clearing condition and $q^*_1>0$, $q^*_2>0$, the slope $\bar z_1/\bar z_2$ of the endowment vector must be between the two slopes.  This is equivalent to saying that $\bar z$ belongs to the diversification cone.

Suppose conversely that $\bar z$ belongs to the diversification cone.  If $q^*_1=0$, then the market clearing condition implies that $q^*_2(a_{12}(\hat w),a_{22}(\hat w))=\bar z$.  Thus $a_{12}(\hat w)/a_{22}(\hat w)=\bar z_1/\bar z_2$ and hence $\bar z$ does not belong to the diversification cone.  Similarly, if $q^*_2=0$, then $z$ does not belong to the diversification cone either.  We must thus have $(q^*_1,q^*_2)\gg 0$.

(c) We shall prove the assertion of this question by showing that if the unit-dollar isoquants intersect more than once, then the factor intensity condition is not satisfied.  The next paragraph is devoted to a proof of the statement in the hint that if they intersect more than once, then there are two points (one in each isoquant) proportional to each other and such that the slopes of the isoquants at these points are identical.  As the proof is technical (and perhaps unnecessarily long), it can be skipped.

The slope of the unit-dollar isoquant of firm $j$ at point $(z_{1j},z_{2j})$ is denoted by $s_j(z_{1j})$.  (Since, for each $z_{1j}$, there is only one $z_{2j}$ such that $(z_{1j},z_{2j})$ lies on the isoquant, we can suppress $z_{2j}$ from the argument of the slope function $s_j(\cdot)$.)

Let $v\in\mathbb{R}^2_{++}$ and $v'\in\mathbb{R}^2_{++}$ be two different intersections of the two isoquants.  Denote by $C$ the region of the unit-dollar isoquant of firm 1 bounded by $v$ and $v'$ inclusive, then $C$ is a compact set.  If there are infinitely many intersections of the two isoquants on $C$, let $\{v^n\}$ be a sequence of different intersections in $C$.  We can assume without loss of generality that it converges to a point $\bar v\in C$.  Then $\bar v$ is also an intersection.  Since $s_j(\bar v_1)=\lim (v^n_2-\bar v_2)/(v^n_1-\bar v_1)$, we have $s_1(\bar v_1)=s_2(\bar v_1)$.  Hence the hint is verified for this case of infinitely many intersections on $C$.  If there are only finitely many intersections on $C$, pick up two consecutive intersections.  To simplify notation, let $v$ and $v'$ be as such and $v_1<v'_1$.

Since one of the two isoquants is above the other everywhere between $v$ and $v'$, we have $(s_1(v_1)-s_2(v_1))(s_1(v'_1)-s_2(v'_1))\le 0$.  If we have either $s_1(v)=s_2(v)$ or $s_1(v')=s_2(v')$, then there is nothing to prove.  So suppose not, then $(s_1(v_1)-s_2(v_1))(s_1(v'_1)-s_2(v'_1))<0$.  Suppose also that the isoquant of firm 2 is above that of firm 1 everywhere between $v$ and $v'$.  (The other case can be proved similarly.)  Then $s_1(v_1)<s_2(v_1)<0$ and $s_2(v'_1)<s_1(v'_1)<0$.  For each $z_{11}\in[v_1,v'_1]$, let $\lambda(z_{11})\ge 1$ be such that, if $(z_{11},z_{21})$ lies on the isoquant of firm 1, then $\lambda(z_{11})(z_{11},z_{21})$ lies on that of firm 2.  Note that $\lambda(v_1)=\lambda(v'_1)=1$ and $\lambda(z_{11})z_{11}\in[v_1,v'_1]$ for every $z_{11}\in[v_1,v'_1]$.  Now define $g\colon[v_1,v'_1]\to\mathbb{R}$ by $g(z_{11})=s_1(z_{11})-s_2(\lambda(z_{11})z_{11})$, then $g(v_1)<0$ and $g(v'_1)>0$.  By the continuity of $g(\cdot)$ (which is implied by the continuous differentiability of the $f_j(\cdot)$) and the intermediate value theorem, there must exist $z_{11}\in(v_1,v'_1)$ such that $g(z_{11})=0$.  But this implies that $s_1(z_{11})=s_2(\lambda(z_{11})z_{11})$, that is, if $(z_{11},z_{21})$ lies on the isoquant of firm 1, then $\lambda(z_{11})(z_{11},z_{21})$ lies on that of firm 2 and the slopes of the two isoquants are the same on those two points.  The Hint is thus proved.

Now suppose that there are more than one intersections.  By the hint, there are $z^*_1$ and $\lambda>0$ such that $z^*_1$ lies on the unit-dollar isoquant of firm 1, $\lambda z^*_1$ lies on the unit-dollar isoquant of firm 2, and the slopes at those points are the same.  Hence if $w=(w_1,w_2)\in\mathbb{R}^2_{++}$ is such that $w_2/w_1$ is equal to the slope, then $z^*_1$ attains the minimum of $w\cdot z_1$ on $\{z_1:f_1(z_1)\ge 1/p_1\}$ and $\lambda z^*_1$ is the minimum of $w\cdot z_2$ on $\{z_2:f_2(z_2)\ge 1/p_2\}$.  By homogeneity of degree one, this implies that $p_1z^*_1$ attains the minimum of $w\cdot z_1$ on $\{z_1:f_1(z_1)\ge 1\}$ and $p_2\lambda z^*_1$ attains the minimum of $w\cdot z_2$ on $\{z_2:f_2(z_2)\ge 1\}$.  But since $p_1z^*_1$ and $p_2\lambda z^*_1$ are proportional, the factor intensity condition is not satisfied.

As for the graphical construction of the diversification cone, if $\hat w$ is an equilibrium input price vector, then, for each $j$, $\hat w$ supports $\{z_j:f_j(z_j)\ge 1/p_j\}$ at $(1/p_j)(a_{1j}(\hat w),a_{2j}(\hat w))$.  Moreover $\hat w\cdot\{(1/p_j)(a_{1j}(\hat w),a_{2j}(\hat w))\}=1$.  Hence we obtain the following figure.

![Figure 15.D.6(c)](../images/chapter15/fig15D6c-diversification-cone.png)

*Figure 15.D.6(c)*

(d) As we saw in the discussion preceding Proposition 15.D.2 (Rybczynski Theorem), the factor intensity condition implies that there exists exactly one factor price vector $\hat w=(\hat w_1,\hat w_2)$ such that, for any total initial endowment, the factor price vector of any equilibrium involving positive production of both goods is equal to $\hat w$.  By (b), the total initial endowment vector $\bar z$ gives rise to an (unique) equilibrium that involves positive production of both goods if and only if $\bar z$ belongs to the diversification cone of $\hat w$.  If $\bar z$ lies below the cone, that is, $\bar z_1/\bar z_2\ge a_{11}(\hat w)/a_{21}(\hat w)$, then the economy specializes in production of good 1 and the equilibrium factor price vector $w^*$ is determined so that $a_1(w^*)=(1/f_1(\bar z))\bar z$ and $c_1(w^*)=p_1$.  If, on the other hand, $\bar z$ lies above the cone, that is, $\bar z_1/\bar z_2\le a_{12}(\hat w)/a_{22}(\hat w)$, then the economy specializes in production of good 2 and the equilibrium factor price vector $w^{**}$ is determined so that $a_2(w^{**})=(1/f_2(\bar z))\bar z$ and $c_2(w^{**})=p_2$.  These are illustrated in the following picture.

![Figure 15.D.6(d)](../images/chapter15/fig15D6d-two-factor-price-regimes.png)

*Figure 15.D.6(d)*

**15.D.7.**　It is straightforward either from (15.D.1) and (15.D.2) or from (15.D.5) that $z^*_{11}=4\bar z_1/5$, $z^*_{21}=\bar z_2/5$, $z^*_{12}=\bar z_1/5$, $z^*_{22}=4\bar z_2/5$, $w^*_1=5^{1/2}/(2\bar z_1^{1/2})$, and $w^*_2=5^{1/2}/(2\bar z_2^{1/2})$.

**15.D.8.**　It is easy to check that the production of good 1 is relatively more intensive in factor 1 than in the production of good 2.  We can thus apply the graphical apparatus obtained in Exercise 15.D.6 to answer this question.  By some straightforward calculations, we can show that the unique equilibrium factor price vector $\hat w=(\hat w_1,\hat w_2)$ that involves positive production of both goods is equal to $(2^{2/3}/3,2^{2/3}/3)$ and is independent of the total factor endowments; and that $a_{11}(\hat w)=2^{1/3}$, $a_{21}(\hat w)=2^{-2/3}$, $a_{12}(\hat w)=2^{-2/3}$, $a_{22}(\hat w)=2^{1/3}$.  Since the unit-dollar isoquants are equal to the (standard) isoquants $\{z_j\in\mathbb{R}^2_+:f_j(z_j)=1\}$ by $p=(1,1)$, these results yield the following figure:

![Figure 15.D.8](../images/chapter15/fig15D8-unit-dollar-isoquants.png)

*Figure 15.D.8*

Hence the total factor endowments $\bar z$ gives rise to positive production of both goods if and only if $2^{-2/3}/2^{1/3}<\bar z_1/\bar z_2<2^{1/3}/2^{-2/3}$, that is, $1/2<\bar z_1/\bar z_2<2$.  The equilibrium production level $q^*=(q^*_1,q^*_2)$ must then satisfy $\bar z=A^{\text{T}}q^*$, where $A$ is the $2\times2$ matrix as defined in the Proof of Proposition 15.D.1 and $A^{\text{T}}$ is its transpose.  Solving this, we obtain the equilibrium factor allocation:

$$z^*_{11}=q^*_1a_{11}(\hat w)=(2/3)(2\bar z_1-\bar z_2),\quad z^*_{21}=q^*_1a_{21}(\hat w)=(1/3)(2\bar z_1-\bar z_2),$$
$$z^*_{12}=q^*_1a_{12}(\hat w)=(1/3)(2\bar z_2-\bar z_1),\quad z^*_{22}=q^*_2a_{22}(\hat w)=(2/3)(2\bar z_2-\bar z_1).$$

If $\bar z$ lies below the diversification cone, that is, $\bar z_1/\bar z_2\ge2$, then the economy specializes in production of good 1.  The equilibrium factor price vector $w^*$ is then determined so that $a_1(w^*)=(1/f_1(\bar z))\bar z$ and $c_1(w^*)=p_1$.  Thus

$$w^*=\frac{1}{2^{-2/3}\bar z_1+2^{4/3}\bar z_2}(2\bar z_2,\bar z_1).$$

Symmetrically, if $\bar z_1/\bar z_2\le1/2$, then the economy specializes in production of good 2.  The equilibrium factor price vector $w^*$ is given by

$$w^*=\frac{1}{2^{4/3}\bar z_1+2^{-2/3}\bar z_2}(\bar z_2,2\bar z_1).$$

**15.D.9.**　Let $(p^*,w^*_A,w^*_B,z^*_A,z^*_B,q^*_A,q^*_B,x^*_A,x^*_B)$ be an equilibrium of this two-country model, where $p^*\in\mathbb{R}^2_{++}$ is the international price vector of the two consumption goods, $w^*_A\in\mathbb{R}^2_{++}$ is the factor price vector in country A, $z^*_A\in\mathbb{R}^4_{++}$ is the factor allocation in country A, $q^*_A\in\mathbb{R}^2_{++}$ is the output levels of the two consumption goods in country A, and $x^*_A\in\mathbb{R}^2_{++}$ is the aggregate demand for the two consumption goods of country A, and similarly for country B.  By the assumptions on the utility functions, $x^*_A$ and $x^*_B$ are proportional.  By the market clearing condition, $x^*_A+x^*_B=q^*_A+q^*_B$ and this sum is proportional to $x^*_A$ and $x^*_B$.  By the budget constraints, $p^*\cdot(x^*_A-q^*_A)=p^*\cdot(x^*_B-q^*_B)=0$.  Hence, in order to verify this theorem, it is sufficient to prove that

$$q^*_{1A}/q^*_{2A}>q^*_{1B}/q^*_{2B}.$$

We shall now prove this inequality.  Let $\lambda=\bar z_{21}/\bar z_{22}>0$ and consider an auxiliary country C, which is endowed with the total factor allocation $\lambda\bar z_2\in\mathbb{R}^2_{++}$.  It is easy to see that, faced with the international price vector $p^*$ of the two consumption goods, the factor price vector $w^*_B$ would clear the input markets in country C; the corresponding factor allocation would be equal to $\lambda z^*_B$ and the output levels to $\lambda q^*_B$.  Country A is endowed with the same amount of factor 2 as country C and a larger amount of factor 1 than country C.  Hence (as neither of country A nor C specializes) the Rybczynski Theorem is applicable to comparison between countries A and C, implying that $q^*_{1A}>\lambda q^*_{1B}$ and $q^*_{2A}<\lambda q^*_{2B}$.  Thus $q^*_{1A}/q^*_{2A}>\lambda q^*_{1B}/\lambda q^*_{2B}=q^*_{1B}/q^*_{2B}$.

