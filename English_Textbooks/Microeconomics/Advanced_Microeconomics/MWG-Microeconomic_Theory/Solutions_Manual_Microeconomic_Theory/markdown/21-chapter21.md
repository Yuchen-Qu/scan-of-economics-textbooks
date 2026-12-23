---
title: "Chapter 21 Solutions"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "598–620"
printed_pages: "21-1—21-23"
transcribed: "2026-12-02"
---

**21.B.1**　(i) *Symmetry:* Let $\pi:\{1,2,\dots,I\}\to\{1,2,\dots,I\}$ be any permutation (onto), then $\sum_{i=1}^I\alpha_i=\sum_{i=1}^I\alpha_{\pi(i)}$, which implies $\operatorname{Sign}\big(\sum_{i=1}^I\alpha_i\big)=\operatorname{Sign}\big(\sum_{i=1}^I\alpha_{\pi(i)}\big)$ which in turn implies that $F(\alpha_1,\alpha_2,\dots,\alpha_I)=F(\alpha_{\pi(1)},\alpha_{\pi(2)},\dots,\alpha_{\pi(I)})$.

(ii) *Neutrality:* $F(\alpha_1,\alpha_2,\dots,\alpha_I)=\operatorname{Sign}\big(\sum_{i=1}^I\alpha_i\big)=\operatorname{Sign}\big(-\sum_{i=1}^I(-\alpha_i)\big)=-\operatorname{Sign}\big(\sum_{i=1}^I(-\alpha_i)\big)=-F(-\alpha_1,-\alpha_2,\dots,-\alpha_I)$.

(iii) *Positive Responsiveness:* Assume that $F(\alpha_1,\dots,\alpha_I)\geq 0$, then $\operatorname{Sign}\big(\sum_{i=1}^I\alpha_i\big)\geq 0$, which implies that $\sum_{i=1}^I\alpha_i\geq 0$. Take $(\alpha_1',\dots,\alpha_I')\geq(\alpha_1,\dots,\alpha_I)$ such that $(\alpha_1',\dots,\alpha_I')\neq(\alpha_1,\dots,\alpha_I)$. Then, $\sum_{i=1}^I\alpha_i'>0$, which implies that $\operatorname{Sign}\big(\sum_{i=1}^I\alpha_i'\big)>0$, which in turn implies that $F(\alpha_1',\dots,\alpha_I')=1$.

**21.B.2**　(i) Let $I=2$. A *Dictatorship* functional $F(\alpha_1,\alpha_2)=\alpha_1$ is both *neutral between alternatives* and *positively responsive*, but is *not symmetric*.

(ii) A *constant* functional $F(\alpha_1,\dots,\alpha_I)=1$ for all $(\alpha_1,\dots,\alpha_I)$ is both *symmetric* and *positive responsive*, but is *not neutral between alternatives*.

(iii) A *constant* functional $F(\alpha_1,\dots,\alpha_I)=0$ for all $(\alpha_1,\dots,\alpha_I)$ is both *symmetric* and *neutral between alternatives*, but is *not positive responsive*.

**21.B.3**　Assume majority voting implements $k=1$. Then, there exists $i^*$ such that $v_{i^*}>0$ (if not, either all $v_i=0$ and $k=1$ is Pareto optimal and this shows the result, or $v_i\leq 0$ for all $i$ and $v_i<0$ for some $i$ which implies that $k=0$ should have been the case). Now, if the decision is reversed to $k=0$, then agent $i^*$ is made worse off, which implies that $k=1$ was indeed Pareto optimal. A symmetric argument holds for majority voting implementing $k=0$.

Now consider transfers between agents. An example can easily be constructed to show that majority voting is not Pareto optimal. Let $I=3$, $v_1=v_2=-1$ and $v_3=5$. Majority voting will implement $k=0$, but if the agents were allowed to choose $k=1$ and agent 3 would pay $1+\varepsilon$ to each of the other two agents, then all agents would be strictly better off.

This contrast is due to the nature of quasilinear preferences. In such a case we can perform interpersonal comparisons of utility (use the “mean”), which is a cardinal property, while majority voting is only considered with ordinality (which is the “median”).

**21.C.1**　*Claim:* If for some $\{x,y\}\subset X$, $S\subset I$ is decisive for $x$ over $y$, then for any third alternative $z$, $S$ is decisive for $z$ over $y$.

*Proof:* Consider a preference profile $(\succsim_1,\dots,\succsim_I)$ satisfying $z\succ_i x\succ_i y$ for all $i\in S$, and $y\succ_i z\succ_i x$ for all $i\in I\setminus S$. Since $S$ is decisive for $x$ over $y$ we must have $x\,F_p(\succsim_1,\dots,\succsim_I)\,y$. Since $z\succ_i x$ for every $i$, by the Pareto property we must have $z\,F_p(\succsim_1,\dots,\succsim_I)\,x$, therefore, by transitivity we must have $z\,F_p(\succsim_1,\dots,\succsim_I)\,y$. Moreover, by pairwise independence this relation should hold regardless of individual ranking of $x$, which implies that whenever $z\succ_i y$ for all $i\in S$, and $y\succ_i z$ for all $i\in I\setminus S$, we should have $z\,F_p(\succsim_1,\dots,\succsim_I)\,y$, i.e., $S$ is decisive for $z$ over $y$.

**21.C.2**　(a) Majority voting with two alternatives.

(b) Majority voting when the domain is single peaked (see section 21.D for more on this).

(c) Majority voting with more than two alternatives: The Condorcet paradox illustrates how the resulting social welfare functional can have cycles when the domain is unrestricted (see example 21.C.2 in the textbook).

(d) The Borda count does not satisfy pairwise independence (see the continuation of example 21.C.1 in the textbook).

(e) A constant social welfare functional (i.e., which is independent of the preference profile).

(f) A dictatorial social welfare functional, i.e., choose agent 1 as the dictator, and $x\,F_p(\succsim_1,\dots,\succsim_I)\,y$ if and only if $x\succ_1 y$.

**21.C.3**　Let $X$ be the finite set of alternatives, and let there be $I$ individuals. Consider the following social welfare functional:

$x\,F_p(\succsim_1,\dots,\succsim_I)\,y$ if one of the following hold:

(1) $x\succ_1 y$

(2) $x\sim_1 y$ and $x\succ_2 y$

(3) $x\sim_1 y$, $x\sim_2 y$ and $x\succ_3 y$

$\vdots$

(I) $x\sim_i y$ for all $i=1,\dots,I-1$ and $x\succ_I y$

This is a *lexical dictatorship* social welfare functional in the sense that agent 1 gets to determine the strict preference, but if he is indifferent then agent 2 decides, and so on, and if all are indifferent then the two alternatives are socially indifferent. It is easy to see that for all profiles of preferences where there is some indifference for all agents, and the preferences of the agents do not coincide then the social choice functional will not be identical to any of the individual preferences.

**21.D.1**　Since $X$ is finite, let $N$ be the total number of elements in $X$, and we can therefore order its elements as $\{x_1,x_2,\dots,x_n,\dots,x_N\}$. Define the preference relation $\succsim$ as follows.

(i) For any $X'\subset X$, $x_1\in X'$ implies $x_1\succsim x_i$.

(ii) For any $X'\subset X$ such that $x_1\notin X'$ or $x_N\notin X'$ then for all $\{x_i,x_j\}\subset X'$, $x_i\succ x_j$ if and only if $j>i$.

(iii) For any $X'\subset X$ such that $x_1\in X'$ and $x_N\in X'$ then $x_N\succ x_1$, and for all $\{x_i,x_j\}\subset X'$ such that $N\notin\{i,j\}$, $x_i\succ x_j$ if and only if $j>i$.

Clearly, this preference relation is complete and reflexive. Furthermore, for any strict subset of $X$ it has a maximal element: For subsets not including both $x_1$ and $x_N$ then $x_i$ with the smallest $i$ is the maximal element, while for subsets including both $x_1$ and $x_N$ then $x_N$ is the maximal element. This preference is clearly complete, and it is reflexive. Furthermore, it has a maximal element on every strict subset of $X$. Note, however, that it is not acyclic.

**21.D.2**　The preferences generated from oligarchy are clearly quasitransitive: If $x\,F_p(\succsim_1,\dots,\succsim_I)\,y$ and $y\,F_p(\succsim_1,\dots,\succsim_I)\,z$, this means that for all $h\in S$ (the members of the oligarchy) we have $x\succ_h y$ and $y\succ_h z$. Since the preferences of each individual are taken from $\mathcal{R}$, transitivity implies that $x\succ_h z$ for all $h\in S$, which in turn implies that $x\,F_p(\succsim_1,\dots,\succsim_I)\,z$. To see that social indifference may not be transitive, let $I=\{1,2,\dots,I\}$ be the set of individuals and let $S=\{1,2\}$ be the oligarchy. Further assume that the current preferences are $x\succ_1 z\succ_1 y$ and $y\succ_2 x\succ_2 z$. From the definition of the oligarchic social preferences we have $x\,F(\succsim_1,\dots,\succsim_I)\,y$ and $y\,F(\succsim_1,\dots,\succsim_I)\,x$, so that $x$ and $y$ are socially indifferent, and we also have that $y\,F(\succsim_1,\dots,\succsim_I)\,z$ and $z\,F(\succsim_1,\dots,\succsim_I)\,y$, so that $y$ and $z$ are socially indifferent. However, since both $x\succ_1 z$ and $x\succ_2 z$, we have that $x\,F_p(\succsim_1,\dots,\succsim_I)\,z$, which shows that social indifference is not transitive. This can happen as long as there are more than one member in the oligarchy. They can all agree that one alternative is strictly better than some other, but when comparing each of these two alternatives to all other alternatives there can be disagreement.

**21.D.3**　Clearly, the generated social preferences are acyclic: for all possibilities of individual preferences, agent 1's most preferred alternative will be at least as good (but not necessarily *better*) than any other alternative. To see that quasitransitivity may not hold, let the preferences be $x\succ_1 z\succ_1 y$ and $y\succ_2 x\succ_2 z$. From the definition of social preferences we have that $x\,F_p(\succsim_1,\dots,\succsim_I)\,z$ and $z\,F_p(\succsim_1,\dots,\succsim_I)\,y$, but we do not have $x\,F_p(\succsim_1,\dots,\succsim_I)\,y$ because individual 2 can veto this. Note also, that in spite of the veto power of 2, $x$ is the only maximal element in this case: we have that $x\,F_p(\succsim_1,\dots,\succsim_I)\,z$ and $x\,F(\succsim_1,\dots,\succsim_I)\,y$. However, $y$ is not a maximal element since $z\,F_p(\succsim_1,\dots,\succsim_I)\,y$, which happens because individual 2 cannot veto $z$ preferred to $y$.

**21.D.4**　Assume $\succsim$ is single peaked with $x^*\in[0,1]$ as the peak alternative. Assume that $y$ and $z$ are two distinct alternatives, neither of them equals $x^*$, such that $y\sim z$. We need to show that for all $\lambda\in(0,1)$, $\lambda y+(1-\lambda)z\succ y$. First, we must have either $y<x^*<z$ or $z<x^*<y$ (or else we could not have $y\sim z$). W.l.o.g. assume that $y<x^*<z$, and choose some $\lambda\in(0,1)$. Letting $x'=\lambda y+(1-\lambda)z$, we either have that $x'\in(y,x^*]$, in which case $x'\succ y$, or we have that $x'\in(x^*,z)$, in which case $x'\succ z$, which implies $x'\succ y$.

**21.D.5**　The six possible orderings are: (1) $(x,y,z)$; (2) $(x,z,y)$; (3) $(y,x,z)$; (4) $(y,z,x)$; (5) $(z,x,y)$; and (6) $(z,y,x)$. Recall that the preferences of the Condorcet paradox are $x\succ_1 y\succ_1 z$, $z\succ_2 x\succ_2 y$, and $y\succ_3 z\succ_3 x$. Agent 1's preferences are not single peaked for orderings (2) and (4), agent 2's preferences are not single peaked for orderings (1) and (6), and agent 3's preferences are not single peaked for orderings (3) and (5).

**21.D.6**　Let $X=\{x,y,z\}$, $I=\{1,2,3,4\}$, and consider the following profile of preferences: $x\succ_1 y\succ_1 z$, $z\succ_2 y\succ_2 x$, $x\succ_3 z\succ_3 y$, and $y\succ_4 x\succ_4 z$. We thus have $\#\{i:x\succ_i y\}=\#\{i:y\succ_i x\}=\#\{i:z\succ_i y\}=\#\{i:y\succ_i z\}=2$, which implies that $x$ is socially indifferent to $y$, and $y$ is socially indifferent to $z$, so we can write $z\,\hat F(\succsim_1,\dots,\succsim_6)\,y$ and $y\,\hat F(\succsim_1,\dots,\succsim_6)\,x$. It is not true, however, that $z\,\hat F(\succsim_1,\dots,\succsim_6)\,x$ since $\#\{i:x\succ_i z\}=3$ and $\#\{i:z\succ_i x\}=1$ which implies $x\,\hat F_p(\succsim_1,\dots,\succsim_6)\,z$. Therefore, in this case majority voting fails to generate a fully transitive social welfare functional.

**21.D.7**　(a) Since the cone spanned by $(\nabla u_1(0),\nabla u_2(0),\nabla u_3(0))$ is the entire space $\mathbb{R}^2$, we must have no linear dependence between the $\nabla u_i(0)$'s, and the directions of the gradients must be as drawn in Figure 21.D.7(a1) (they cannot all point in directions that can be “bounded” by some straight line going through the origin). The dashed lines $p_1$, $p_2$, and $p_3$ are the perpendicular lines to the direction of each gradient respectively, and the indifference curve of agent $i$ that passes through the origin is tangent to $p_i$. These indifference curves are shown in Figure 21.D.7(a2).

![Figure 21.D.7(a1)](../images/chapter21/fig21D7a1-gradient-cone.png)

![Figure 21.D.7(a2)](../images/chapter21/fig21D7a2-indifference-curves.png)

(We show convex preferences though they can be linear, as used for part (b) of this exercise.) Given the directions of the gradients, we can find three alternatives $x$, $y$, and $z$ as shown in the figure for which $x\succ_1 y\succ_1 z$, $y\succ_2 z\succ_2 x$, and $z\succ_3 x\succ_3 y$, and a Condorcet cycle exists.

(b) (We restrict attention to linear preferences which is not too restrictive since close enough to the origin, any indifference curve going through the origin will approach a linear line.)

*Claim:* Given a point $x\in\mathbb{R}^2$, either one or two gradients $\nabla u_i(0)$ pass through the circle centered at $x$, with radius $\|x\|$.

*Proof:* Assume in negation that none, or all three gradients would pass through the circle. Then they would all be on the same side of the dashed line in Figure 21.D.7(b1), and they would not span the entire $\mathbb{R}^2$ by their cones, a contradiction to our assumption. $\square$

![Figure 21.D.7(b1)](../images/chapter21/fig21D7b1-gradient-through-circle.png)

Thus, we divide the proof into two cases:

*Case 1: Two gradients pass through.* Assume w.l.o.g. that $\nabla u_1(0)$ and $\nabla u_2(0)$ pass through the circle as shown in Figure 21.D.7(b2).

![Figure 21.D.7(b2)](../images/chapter21/fig21D7b2-two-gradients-case.png)

Then the angle between both gradients must be some $\alpha<180^\circ$. Now bisect $\alpha$ and let $y$ be on this bisecting line so that $\|x-y\|<\|x\|$ (i.e., $y$ is within the circle). Since $\frac{\alpha}{2}<90^\circ$ we must have that both $\nabla u_1(0)\cdot y>0$ and $\nabla u_2(0)\cdot y>0$, which implies that $u_1(y)>u_1(0)$ and $u_2(y)>u_2(0)$. This concludes case 1.

*Case 2: One gradient passes through.* Assume w.l.o.g. that $\nabla u_1(0)$ passes through the circle as shown in Figure 21.D.7(b3).

![Figure 21.D.7(b3)](../images/chapter21/fig21D7b3-one-gradient-case.png)

The dashed line $T$ is tangent to the circle, so that $\nabla u_2(0)$ and $\nabla u_3(0)$ must pass below the line $T$. By the spanning condition, we must have that either $\nabla u_2(0)$ or $\nabla u_3(0)$ will be strictly inside the region A, and the remaining gradient will be strictly inside the region B. Assuming w.l.o.g. that $\nabla u_2(0)$ is in the region A, let $p_1$ and $p_2$ be the perpendicular lines to $\nabla u_1(0)$ and $\nabla u_2(0)$ respectively, and there must be (by the spanning condition) an “area” between these lines so that we can choose a point $y$ in this area such that $\nabla u_1(0)\cdot y>0$ and $\nabla u_2(0)\cdot y>0$, which implies that $u_1(y)>u_1(0)$ and $u_2(y)>u_2(0)$. This concludes case 1.

*Remark:* The idea in both cases is finding two gradients with an angle less than $180^\circ$ between them.

**21.D.8**　(a) The situation is depicted in Figure 21.D.8(a) below:

![Figure 21.D.8(a)](../images/chapter21/fig21D8a-pointed-cone.png)

Since the gradients form a pointed cone, assume w.l.o.g. that agent 1's gradient is in the “middle” as shown in the figure. Letting $P_i$ denote the perpendicular line to the gradient of agent $i$ at the origin, we show that no alternative to the left of $P_1$ can be preferred by a majority to the origin. Any such alternative must be either in region A, or in B, or in C. The origin is preferred to any alternative in region A by both agents 1 and 3. Similarly, the origin is preferred to any alternative in region C by both agents 1 and 2, and finally, the origin is preferred to any alternative in region B by all agents. Therefore, any alternative preferred to the origin will be preferred by agent 1 who is a directional median. (Note that alternatives in the “slice” opposite from A will be preferred to the origin by agents 1 and 3, and similarly for the other slices.)

(b) In Figure 21.D.8(b) we show the desired situation. Agent 1 has linear indifference curves with the (fixed) gradient $\nabla u_1(\cdot)$ (the line with long dashes), agent 2 has linear indifference curves with the (fixed) gradient $\nabla u_2(\cdot)$ (the line with short dashes), and agent 3 has convex indifference curves with the (variable) gradient $\nabla u_3(\cdot)$ (the line with long dashes). We have three alternatives, $A,B$, and $C$, such that $A\succ_1 B\succ_1 C$, $B\succ_2 C\succ_2 A$, and $C\succ_3 A\succ_3 B$.

![Figure 21.D.8(b)](../images/chapter21/fig21D8b-condorcet-cycle.png)

At each point we have a different median agent, and we clearly have a Condorcet cycle.

(c) The result follows immediately from (a) above and from the transitivity of individual preferences: Assume w.l.o.g. that agent 1 is a median agent for all alternatives. If $x\,F_p\,y$ and $y\,F_p\,z$ then we must have from part (a) that $x\succ_1 y$ and $y\succ_1 z$. Assume in negation that $z\,F_p\,x$. Then (a) above implies that $z\succ_1 x$, but this contradicts the transitivity of $\succ_1$, therefore we must have $x\,F_p\,z$.

**21.D.9**　(a) Assume that $u(x)\geq u(y)$ and $u'(x)\geq u'(y)$. Then, since $\gamma$ and $\psi$ are positive we have that $\psi u(x)+\gamma u'(x)\geq\psi u(y)+\gamma u'(y)$, i.e., the preference relation represented by $\psi u(\cdot)+\gamma u'(\cdot)$ is intermediate between the preferences represented by $u(\cdot)$ and by $u'(\cdot)$.

(b) For every pair $(x,y)$ define the half space,

$$
A(x,y)=\{\beta\in\mathbb{R}^N:\beta\cdot(a_x-a_y)>0\}
$$

where $a_x=(h_1(x),\dots,h_N(x))$ and $a_y=(h_1(y),\dots,h_N(y))$. We can thus write $B(x,y)=\mathbb{R}^N_{++}\cap A(x,y)$.

(c) *Claim 1:* The set $\bar B(x,y)=\{\beta\in\mathbb{R}^N:u_\beta(x)\geq u_\beta(y)\}$ is convex.

*Proof:* Assume that $\beta$ and $\beta'$ are both in the set $\bar B(x,y)$, that is, $u_\beta(x)\geq u_\beta(y)$ and $u_{\beta'}(x)\geq u_{\beta'}(y)$. Because the preferences represented by $\beta''$ are intermediate between those represented by $\beta$ and $\beta'$, we have $u_{\beta''}(x)\geq u_{\beta''}(y)$, so $\beta''\in\bar B(x,y)$.

*Claim 2:* The set $\bar I(x,y)=\{\beta\in\mathbb{R}^N:u_\beta(x)\leq u_\beta(y)\}$ is convex.

*Proof:* Symmetric to the proof of claim 1.

Assuming that $u_\beta(\cdot)$ is continuous in $\beta$, then the conclusion of part (b) above is still correct as follows: From Claims 1 and 2 above, it must be that $\bar B(x,y)\cap\bar I(x,y)$ is convex. However, $\bar B(x,y)\cap\bar I(x,y)$ can be convex only if $\bar B(x,y)$ and $\bar I(x,y)$ are translated half spaces. Of course, if $\beta$ is restricted to $\mathbb{R}^N_{++}$ then $B(x,y)$ must also be restricted to $\mathbb{R}^N_{++}$. (See Figure 21.D.9(c))

![Figure 21.D.9(c)](../images/chapter21/fig21D9c-half-space-intersection.png)

(d) *Existence of a median agent:* Take $N=2$ and consider a density $g(\cdot)$ that is uniform over a circle $K\subset\mathbb{R}^2_{++}$ with $\beta^*$ being the center of the circle (see Figure 21.D.9(d1)). It is straightforward to see that $\beta^*$ is a median agent.

![Figure 21.D.9(d1)](../images/chapter21/fig21D9d1-circle-uniform.png)

*Non-existence of a median agent:* Take $N=2$ and consider a density $g(\cdot)$ that is uniform over an equi-triangle $\Delta\subset\mathbb{R}^2_{++}$ where the length of each of the triangle's edges is $a$, as depicted in Figure 21.D.9(d2).

![Figure 21.D.9(d2)](../images/chapter21/fig21D9d2-triangle-uniform.png)

The only candidate for a median agent would be $\beta^*$ shown in Figure 21.D.9(d2). However, if we draw a horizontal line through $\beta^*$ as shown in figure 21.D.9(d3) then it splits the triangle into two unequal parts, which implies that $\beta^*$ cannot be a median agent.

![Figure 21.D.9(d3)](../images/chapter21/fig21D9d3-horizontal-split.png)

(e) Consider the situation depicted in Figure 21.D.9(e) below:

![Figure 21.D.9(e)](../images/chapter21/fig21D9e-halfspace-mass.png)

From part (b), for any alternative $y$, $B(x^*,y)$ is a half-space. Furthermore, because $x^*$ is the single most preferred alternative of the median agent we must have that $\beta^*\in B(x,y)$. Since $\beta^*$ is a median agent, and $g(\beta^*)>0$, then the mass of agents in the region $B(x^*,y)$ is greater than $\frac12$, hence, $x^*$ defeats $y$.

(f) Let $X=\mathbb{R}^N$ be the set of alternatives. For any $x\in X$ consider the $N+1$ functions given by,

$$
\begin{aligned}
h_0(x)&=-\sum_{n=1}^Nx_n^2,\\
h_1(x)&=2x_1,\\
h_2(x)&=2x_2,\\
&\ \ \vdots\\
h_N(x)&=2x_N.
\end{aligned}
$$

For $\beta\in\mathbb{R}^N_{++}$ define,

$$u_\beta(x)=h_0(x)+\beta_1h_1(x)+\beta_2h_2(x)+\cdots+\beta_Nh_N(x)$$

This function is as in part (b) above, except that $\beta$ is not restricted to be non-negative, and that given $x$, there is a constant term $h_0(x)$. This does not change any of the conclusions of parts (b) and (c) above. Computing $u_\beta(x)$ explicitly,

$$
\begin{aligned}
u_\beta(x)&=-\sum_{n=1}^Nx_n^2+2\beta_1x_1+2\beta_2x_2+\cdots+2\beta_Nx_N\\
&=-\sum_{n=1}^N(x_n-\beta_n)^2+\sum_{n=1}^N\beta_n^2\\
&=-\|x-\beta\|^2+\sum_{n=1}^N\beta_n^2
\end{aligned}
$$

But notice that $-\|x-\beta\|^2+\sum_{n=1}^N\beta_n^2$ is an increasing transformation of $-\|x-\beta\|^2$, that is, both functions represent the same preferences over $X$. Therefore, this is exactly the same model as in Example 21.D.6.

**21.D.10**　[First Printing Errata: The sentence starting in the fourth line of part (c) should read “Show that preferences over $X$ are…”]

(a) As $w^*$ and $\bar w$ become further apart, this means that the median is moving away from the mean, or in other words we are moving away from equality.

(b) Each agent's “peak”, $t_i$, will be chosen to maximize $(1-t)w_i+t\bar w$. Clearly, if $w_i>\bar w$ then $t_i=0$, and if $\bar w>w_i$ then $t_i=1$. If $w^*>\bar w$ then more than half the agents prefer $t=0$ to any other alternative, and if $w^*<\bar w$ then the opposite is true.

(c) Now, to find $t_i$ we maximize $(1-t)^2w_i+t(1-t)\bar w$. The FOC is: $-2w_i+2tw_i+\bar w-2t\bar w=0$, and the SOC is satisfied if $2w_i-2\bar w<0$, i.e., if $w_i<\bar w$. Clearly, for $w_i>\bar w$ we will have $t_i=0$. To solve for $t_i$ for all agents such that $w_i<\bar w$, the FOC is necessary and sufficient and yields $t_i=\frac{w_i-\frac12\bar w}{w_i-\bar w}$, which gives us $t_i\in[0,\frac12]$ for $w_i\in[0,\frac12\bar w]$, and due to the non-negativity of $t_i$ we have $t_i=0$ for $w_i>\frac12\bar w$. So, the above implies that $t_c\in[0,\frac12]$. Furthermore, if $w^*\in(0,\frac12\bar w)$, then $t_c\in(0,\frac12)$, and if $w^*>\frac12\bar w$ then $t_c=0$. The difference with part (b) is that here the dead weight loss causes agents to be more averse to taxes. As a tax is levied, it both decreases one's own initial wealth, and it decreases the median initial wealth.

(d) To find $t_i$ we maximize $(1-t)(1-t^2)w_i+t(1-t^2)\bar w$, which yields the FOC: $3(w_i-\bar w)t^2-2tw_i-(w_i-\bar w)=0$. Clearly, this FOC can have multiple solutions so that more than one “peak” can exist for each individual.

**21.D.11**　Consider the following example: Let $I=5$, and consider a mechanism of pairwise majority voting with the modification that agents 1 and 2 have a weight of two votes each, while the other agents (3, 4, and 5) count once (as in regular voting). That is, $x\,F_p(\succsim_1,\dots,\succsim_5)\,y$ if and only if $\sum_{i=1}^5\alpha_i\beta_i>0$ where,

$$
\alpha_i=\begin{cases}+1 & \text{if } x\succ_i y\\-1 & \text{if } y\succ_i x\end{cases},\qquad\text{and}\qquad
\beta_i=\begin{cases}1 & \text{if } i\in\{3,4,5\}\\2 & \text{if } i\in\{1,2\}\end{cases}
$$

This is a social welfare functional because it is equivalent to a majority voting mechanism in a society with 7 agents, which consists of our 5 agents with one more agent of types 1 and 2, and by Proposition 21.D.2 this indeed gives a social ordering. Furthermore, the social welfare functional is clearly pairwise independent, and Paretian, but it is not equivalent to pairwise majority voting on our society of the 5 agents.

**21.D.12**　(a) Consider the alternative $(t_1^*,t_2^*,t_3^*)\gg 0$, $t_1^*+t_2^*+t_3^*=c$. The following alternative is preferred by agents 1 and 2: $(t_1',t_2',t_3')=(0,\ t_2^*-\varepsilon,\ t_3^*+t_1^*+\varepsilon)$. Similarly we can find other alternatives preferred by 1 and 3, or by 2 and 3.

(b) With $(t_1^*,t_2^*,t_3^*)\geq 0$ such that $t_i^*=0$ for *one* $i$ only, we have the same problem as in (a) above: reduce the tax paid by each of the two agents by $\varepsilon$, and increase the tax of agent $i$ by $2\varepsilon$; this is preferred by both agents with positive initial payments. If, however, two agents have $t_i^*=0$, then this is a “weak” Condorcet winner. This alternative will be preferred by the two agents who pay nothing to any alternative in which they pay something. For alternatives in which one of the two still pay nothing, and the third agent pays less while one of the two pays out the difference, we have social indifference — the agent who still pays nothing will be indifferent and the agent who pays less will prefer the new alternative. If we ignore indifference in the sense that a status quo is changed only if a majority strictly prefers the new alternative, then any $(t_1^*,t_2^*,t_3^*)$ with two agents paying 0 will be a Condorcet winner.

**21.D.13**　(a) Suppose in negation that $y\notin\{x_1,\dots,x_J\}$. Since $J$ is finite, we can trace a line through the point $y$ which does not contain any of the points $\{x_1,\dots,x_J\}$ (see Figure 21.D.13(a1)).

![Figure 21.D.13(a1)](../images/chapter21/fig21D13a1-line-through-y.png)

Denote by $A$ and $B$ the two (strict) half planes that lie on both sides of the line traced through $y$. Because $J$ is odd, we cannot have the same number of most preferred points, and say (w.l.o.g.) that $A$ contains more. Since we have $\alpha_1=\alpha_2=\dots=\alpha_J$, then the mass of agents in $A$ is larger than that in $B$. Therefore, any alternative $y'$ that is a small displacement of $y$ into the region $A$, will defeat $y$ (see Figure 21.D.13(a2)), hence, $y$ could not have been a Condorcet winner.

![Figure 21.D.13(a2)](../images/chapter21/fig21D13a2-shift-to-A.png)

Note that if $J$ is even this does not hold. Figure 21.D.13(a3) demonstrates this for $I=4$ and $\alpha_i=1/4$ for $i=1,2,3,4$.

![Figure 21.D.13(a3)](../images/chapter21/fig21D13a3-even-J-counter.png)

(b) Consider any point $y\ne x_h$ and trace the straight line that connects $y$ with $x_h$. By the “general position” assumption, there can be at most one other preferred point on this line. Denote by $A$ and $B$ the two half spaces created by this line and by $C$ the closed half-segment of the line created by the point $y$, and that does not contain $x_h$. (See Figure 21.D.13(b1).)

![Figure 21.D.13(b1)](../images/chapter21/fig21D13b1-halfspace-C.png)

We must have that the mass of $C$ is less than $\alpha_h$ (because $h$ is dominant and $C$ contains at most one other type). Also, we either have $\operatorname{mass}(A)\geq\operatorname{mass}(B)$, or the reverse. The following argument is similar to the one in part (a) above.

Assume w.l.o.g. that $\operatorname{mass}(A)\geq\operatorname{mass}(B)$ and consider a point $y'$ that is in region $A$, close to the point $y$, in such a way that $(y'-y)$ creates an acute (but almost straight) angle with $(x_h-y)$ as depicted in Figure 21.D.13(b2).

![Figure 21.D.13(b2)](../images/chapter21/fig21D13b2-shift-acute.png)

Then, $\operatorname{mass}(A)+\alpha_h>\operatorname{mass}(B)+\operatorname{mass}(C)$, which implies that $y'$ defeats $y$. Therefore $y$ could not have been a Condorcet winner.

**21.D.14**　(a) Due to indifference we can view majority voting in one of two ways: if agent $i$ is indifferent between alternatives $x$ and $y$, he will either vote for both “x preferred to y” and for “y preferred to x”, or he will abstain from voting at all. Considering the first voting procedure, and given the preferences of the five agents, $x$ is defeated by $w$ (2 vs. 3), $y$ is defeated by $w$ (3 vs. 4), $z$ is defeated by $x$ (3 vs. 4), $v$ is defeated by $z$ (3 vs. 4), and $w$ is defeated by $v$ (3 vs. 4).

(b) The linear order $x<y<z<v<w$ will satisfy this problem. It is easy to verify this by drawing the preferences of each agent given this order.

(c) The following utility functions shown in Figure 21.D.14(c) for each agent will give rise to the preferences over the alternatives given in the exercise (the utility functions are actually weakly concave due to the “weak” single peakedness):

![Figure 21.D.14(c)，agent 1](../images/chapter21/fig21D14c-u1.png)

![Figure 21.D.14(c)，agent 2](../images/chapter21/fig21D14c-u2.png)

![Figure 21.D.14(c)，agent 3](../images/chapter21/fig21D14c-u3.png)

![Figure 21.D.14(c)，agent 4](../images/chapter21/fig21D14c-u4.png)

![Figure 21.D.14(c)，agent 5](../images/chapter21/fig21D14c-u5.png)

(d) We construct an example which is an extension of the preferences given to a continuum of alternatives, where the “gaps” are filled with indifference. In particular let $X=[0,1]$, and let the agents’ utility functions be given by the graphs in Figure 21.D.14(d). For example, the utility function for 3 is:

$$
u_3(x)=\begin{cases}3 & \text{for } 0\leq x<0.2\\ 4 & \text{for } 0.2\leq x<0.4 \text{ and for } 0.4<x\leq 1\\ 5 & \text{for } x=0.4\end{cases}
$$

Similarly for the other agents. Note that these utility functions are quasiconcave.

![Figure 21.D.14(d)，agent 1](../images/chapter21/fig21D14d-u1.png)

![Figure 21.D.14(d)，agent 2](../images/chapter21/fig21D14d-u2.png)

![Figure 21.D.14(d)，agent 3](../images/chapter21/fig21D14d-u3.png)

![Figure 21.D.14(d)，agent 4](../images/chapter21/fig21D14d-u4.png)

![Figure 21.D.14(d)，agent 5](../images/chapter21/fig21D14d-u5.png)

Using majority voting as described in part (a) above, we can see that 0.2 beats any alternative in the open interval $(0,0.2)$. This follows because all agents but agent 2 and 3 are indifferent between any two alternatives in $(0,0.2]$, and agents 2 and 3 strictly prefer 0.2 to any alternative in $(0,0.2)$. Similarly, 0.4 beats any alternative in the open interval $(0.2,0.4)$, 0.6 beats any alternative in the open interval $(0.4,0.6)$, and 0.8 beats any alternative in the interval $(0.6,1]$. So, we are left with the alternatives $\{0,0.2,0.4,0.6,0.8\}$. Now observe that if we label these alternatives as $x=0$, $y=0.2$, $z=0.4$, $v=0.6$, and $w=0.8$ then the agents’ preferences are identical to that in the previous parts of the exercise and we know that there exists no Condorcet winner in this case.

**21.E.1**　First, we show that a unique Condorcet winner exists. From Proposition 21.D.1 we know that there exists a Condorcet winner associated with the median voter (there may generally be more than one). In our case preferences are strict and there is an odd number of individuals, so we cannot have two Condorcet winners. (Because when voting between any two alternatives $x$ and $x'$ we would have a strict majority for one or the other.)

Second, we show that $f(\succsim_1,\dots,\succsim_I)$ that assigns the Condorcet winner to every preference profile satisfies weak Pareto. Suppose in negation that there exists a profile $(\succsim'_1,\dots,\succsim'_I)$ and $x=f(\succsim'_1,\dots,\succsim'_I)$, and there exists $y\in X$ such that $y\succ'_i x$ for all $i=1,\dots,I$. But then with preferences $(\succsim'_1,\dots,\succsim'_I)$, $y$ defeats $x$ in majority voting, contradicting that $x$ is the Condorcet winner. Therefore, $f(\cdot,\dots,\cdot)$ must satisfy weak Pareto.

Finally, we show that $f(\succsim_1,\dots,\succsim_I)$ is monotonic. Let $x=f(\succsim'_1,\dots,\succsim'_I)$. Since $I$ is odd and preferences are strict we must have that for all $y\in X$, $y\ne x$, $\#\{i:x\succ'_i y\}>I/2$. Take some $(\succsim''_1,\dots,\succsim''_I)\in A$ such that $x$ maintains its position from $(\succsim'_1,\dots,\succsim'_I)$ to $(\succsim''_1,\dots,\succsim''_I)$. Then, for all $y\in X$, $y\ne x$, $\#\{i:x\succ''_i y\}\geq\#\{i:x\succ'_i y\}>I/2$, which implies that $x=f(\succsim''_1,\dots,\succsim''_I)$.

**21.E.2**　First, the first agent is a dictator by definition 21.E.5, so that the defined social choice function (SCF) is dictatorial. Second, the SCF is weakly Paretian because that dictator is always getting one of his most preferred alternatives, and we can therefore not make all agents strictly better off. Finally, the SCF is monotonic since if a chosen $x$ maintains its position, it will maintain its position for the dictator. Therefore, for the dictator, $x$'s lower contour set (weakly) increases, implying that it must still be the smallest indexed alternative among the dictator's best alternatives, and it must be again chosen.

The argument for strict preferences is even simpler, and along the same lines, since then agent one has a unique best alternative which is always chosen.

**21.E.3**　Suppose that we had $z=f(\succsim''_1,\dots,\succsim''_I)$. Consider a profile $(\succsim'_1,\dots,\succsim'_I)\in A$ that takes $\{y,z\}$ to the top from $(\succsim''_1,\dots,\succsim''_I)$. Since $z$ maintains its position from $(\succsim''_1,\dots,\succsim''_I)$ to $(\succsim'_1,\dots,\succsim'_I)$, it follows from monotonicity that $f(\succsim'_1,\dots,\succsim'_I)=z$. But $(\succsim'_1,\dots,\succsim'_I)$ also takes $\{y,z\}$ to the top from $(\succsim_1,\dots,\succsim_I)$. Therefore we conclude that $z\,F(\succsim_1,\dots,\succsim_I)\,y$, a contradiction to the assumption that $y\,F(\succsim_1,\dots,\succsim_I)\,z$. Hence, $z\ne f(\succsim''_1,\dots,\succsim''_I)$.

**21.E.4**　(i) Let $I\geq 3$, $X=\{x,y\}$, and define $F:\mathcal{P}^I\to\mathcal{P}$ such that:

(1) if $x\succ_i y$ for all $i$ then $x\,F_p(\succsim_1,\dots,\succsim_I)\,y$,

(2) if (1) does not hold then $y\,F_p(\succsim_1,\dots,\succsim_I)\,x$ if and only if $\#\{i:x\succ_i y\}\geq I/2$.

That is, $x$ is socially preferred to $y$ if it is the *unanimous* Condorcet winner, and otherwise the Condorcet loser is socially preferred between the two alternatives. The induced $f(\cdot\cdot\cdot)$ is vacuously pairwise independent, and clearly satisfies the Pareto condition. Now consider $(\succsim'_1,\dots,\succsim'_I)$ and $(\succsim''_1,\dots,\succsim''_I)$ in $\mathcal{P}^I$ such that $f(\succsim'_1,\dots,\succsim'_I)=y$, and

$$
\#\{i:x\succ'_i y\}<\frac{1}{2}<\#\{i:x\succ''_i y\}<I.
$$

By definition, $x\,F(\succsim'_1,\dots,\succsim'_I)\,y$ and $y\,F(\succsim''_1,\dots,\succsim''_I)\,x$, which implies that $f(\succsim'_1,\dots,\succsim'_I)=x$ and $f(\succsim''_1,\dots,\succsim''_I)=y$. But $x$ maintained its position from $(\succsim'_1,\dots,\succsim'_I)$ to $(\succsim''_1,\dots,\succsim''_I)$, implying that $f(\cdot\cdot\cdot)$ is not monotonic.

(ii) Let $I=3$, $X=\{x,y,z\}$, and restrict the domain of preferences to $\mathcal{A}=\{(\succsim'_1,\dots,\succsim'_I),(\succsim''_1,\dots,\succsim''_I)\}$ such that preferences $(\succsim'_1,\dots,\succsim'_I)$ are given by $x\succ'_1 y\succ'_1 z$, $z\succ'_2 y\succ'_2 x$, and $z\succ'_3 y\succ'_3 x$, and preferences $(\succsim''_1,\dots,\succsim''_I)$ are given by $x\succ''_1 y\succ''_1 z$, $y\succ''_2 z\succ''_2 x$, and $z\succ''_3 y\succ''_3 x$. Define the social welfare functional $F(\cdot\cdot\cdot)$ such that $y\,F_p(\succsim'_1,\dots,\succsim'_I)\,z$, $z\,F_p(\succsim'_1,\dots,\succsim'_I)\,x$, $z\,F_p(\succsim''_1,\dots,\succsim''_I)\,y$, and $y\,F_p(\succsim''_1,\dots,\succsim''_I)\,x$. $F(\cdot\cdot\cdot)$ is clearly Pareto, and looking at the ranking between $x$ and $z$, and between $x$ and $y$, it is also pairwise independent. However, even though $y$ maintains its position from $(\succsim'_1,\dots,\succsim'_I)$ to $(\succsim''_1,\dots,\succsim''_I)$, we have $f(\succsim'_1,\dots,\succsim'_I)=y$ and $f(\succsim''_1,\dots,\succsim''_I)=z$, so that $f(\cdot\cdot\cdot)$ is not monotonic.
