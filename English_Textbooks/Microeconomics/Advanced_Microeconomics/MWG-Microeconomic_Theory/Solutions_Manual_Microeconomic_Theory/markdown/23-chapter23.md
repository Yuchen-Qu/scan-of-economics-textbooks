---
title: "Chapter 23 Solutions: Incentives and Mechanism Design"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "672–704"
printed_pages: "23-1—23-33"
transcribed: "2026-12-02"
---

# Chapter 23　Incentives and Mechanism Design

**23.B.1**　In (a) and (d) agent 2 is indifferent between truth telling or lying, and therefore is willing to tell the truth. In (b) and (c) agent 2 strictly prefers truth telling. However, in (e) the agent always prefers to lie because $z \succcurlyeq_{2}(\theta') y$, and $y \succcurlyeq_{2}(\theta') z$.

**23.B.2**　Agent 2’s problem is:

$$\max_{\hat{\theta}_2} E_{\theta_1}\left[\theta_2 - \frac{\theta_1 + \hat{\theta}_2}{2}\,\middle|\,\theta_1 < \hat{\theta}_2\right]$$

which is equivalent to:

$$\max_{\hat{\theta}_2}\left[\theta_2 - \frac{\hat{\theta}_2/2 + \hat{\theta}_2}{2}\right]\hat{\theta}_2$$

Taking the FOC (note that the SOC is satisfied) we get $\hat{\theta}_2 = \frac{2}{3}\theta_2$. This result is similar to the understatement in the first-price auction in example 23.b.4. (see footnote 6).

**23.B.3**　Showing this is basically following the argument at the end of example 23.B.4. Agent 1 can choose $b_i(\theta_i)=\alpha_i\theta_i$ where $\alpha_i\in[0,1]$. Assume all other agents are announcing $\alpha_j\theta_j<\theta_i$ and let $\alpha_j\theta_j^{*}=\max_{j}\{\alpha_j\theta_j\}$. Agent $i$ is then indifferent between $\alpha_i \in \left(\frac{\alpha_j\theta_j^{*}}{\theta_i},1\right]$ and his utility is $\theta_i-\alpha_j\theta_j^{*}$ (lower values of $\alpha_i$ will give him zero utility). If there exists $j$ s.t. $\alpha_j\theta_j>\theta_i$ then agent $i$ is indifferent between $\alpha_i\in[0,1]$. Therefore, $\alpha_i=1$ is a weakly dominant strategy.

**23.B.4**　(a) Normalize the seller’s (agent 1) and buyer’s (agent 2) no-trade utility levels to zero. The parties’ payoffs as a function of their strategies $(b_1,b_2)$ are both zero if $b_1\geq b_2$, and if $b_1<b_2$ then $u_1=\frac{b_1+b_2}{2}-\theta_1$, and $u_2=\theta_2-\frac{b_1+b_2}{2}$. To find a Bayesian equilibrium with $b_i(\theta_i)=\alpha_i+\beta_i\theta_i$, first note that a seller of type $\theta_1$ will bid $b_1$ to maximize his expected payoff:

$$\max_{b_1} Eu_1 = E_{\theta_2}\left(\frac{b_1+\alpha_2+\beta_2\theta_2}{2}-\theta_1\,\middle|\,\alpha_2+\beta_2\theta_2>b_1\right)=\int_{(b_1-\alpha_2)/\beta_2}^{1}\left(\frac{b_1+\alpha_2+\beta_2\theta_2}{2}-\theta_1\right)d\theta_2$$

the FOC yields (the SOC is satisfied):

$$b_1=\frac{1}{3}(\alpha_2+\beta_2)+\frac{2}{3}\theta_1 \tag{i}$$

Similarly, the buyer maximizes her expected payoff:

$$\max_{b_2} Eu_2 = E_{\theta_1}\left(\theta_2-\frac{b_2+\alpha_1+\beta_1\theta_1}{2}\,\middle|\,\alpha_1+\beta_1\theta_1<b_2\right)=\int_0^{(b_2-\alpha_1)/\beta_1}\left(\theta_2-\frac{b_2+\alpha_1+\beta_1\theta_1}{2}\right)d\theta_1$$

the FOC yields (the SOC is satisfied):

$$b_2=\frac{1}{3}\alpha_1+\frac{2}{3}\theta_2 \tag{ii}$$

The two equations (i) and (ii) above yield: $\alpha_1=\frac{1}{4}$, $\alpha_2=\frac{1}{12}$, $\beta_1=\beta_2=\frac{2}{3}$. Trade occurs if and only if $b_1(\theta_1)<b_2(\theta_2)$, and given the equilibrium strategies, trade occurs if and only if $\theta_1+\frac{1}{4}<\theta_2$. The transfer in case of trade is $t(\theta_1,\theta_2)=\frac{b_1(\theta_1)+b_2(\theta_2)}{2}=\frac{1}{3}(\theta_1+\theta_2)+\frac{1}{6}$. This social choice function is not Pareto optimal because $\theta_1<\theta_2$ does not guarantee trade, and efficient trade may not always occur.

　(b) The social choice rule above has $x(\theta_1,\theta_2)=1$ and $t(\theta_1,\theta_2)=\frac{1}{3}(\theta_1+\theta_2)+\frac{1}{6}$ when $\theta_1+\frac{1}{4}<\theta_2$, and $x(\theta_1,\theta_2)=t(\theta_1,\theta_2)=0$ otherwise. We will check if it is truthfully implementable in a direct revelation mechanism, i.e., that truth-telling is a Bayesian Nash equilibrium in the direct mechanism. The seller, assuming that the buyer reveals herself truthfully, solves:

$$\max_{\hat{\theta}_1} Eu_1 = E_{\theta_2}[t(\hat{\theta}_1,\theta_2)-\theta_1 x(\hat{\theta}_1,\theta_2)]=\int_{\frac{1}{4}-\hat{\theta}_1}^{1}\left[\frac{1}{3}(\hat{\theta}_1+\theta_2)+\frac{1}{6}\right]d\theta_2$$

the FOC yields (the SOC is satisfied):

$$\frac{1}{3}\left(1-\frac{1}{4}-\hat{\theta}_1\right)-\frac{1}{3}\left(\hat{\theta}_1+\frac{1}{4}+\hat{\theta}_1\right)-\frac{1}{6}-\theta_1=0$$

which implies that $\hat{\theta}_1=\theta_1$. Similarly, the buyer solves:

$$\max_{\hat{\theta}_2} Eu_2 = E_{\theta_1}[\theta_2 x(\theta_1,\hat{\theta}_2)-t(\theta_1,\hat{\theta}_2)]=\int_0^{\hat{\theta}_2-\frac{1}{4}}\left[\theta_2-\frac{1}{3}(\theta_1+\hat{\theta}_2)-\frac{1}{6}\right]d\theta_1$$

the FOC yields (the SOC is satisfied):

$$\theta_2-\frac{1}{3}\left(\hat{\theta}_2-\frac{1}{4}+\hat{\theta}_2\right)-\frac{1}{6}-\frac{1}{3}\left(\hat{\theta}_2-\frac{1}{4}\right)=0$$

which implies that $\hat{\theta}_2=\theta_2$. Therefore truth telling is an equilibrium.

**23.C.1**　Assume the preference reversal property is satisfied for all $i$, $\theta_i'$, $\theta_i''$, and $\theta_{-i}$, and assume in negation that $f(\cdot)$ is not truthfully implementable in dominant strategies. That is, there exists $i$, $\theta_i'$, $\theta_i''$, and $\theta_{-i}$, such that

$$u_i(f(\theta_i'',\theta_{-i}),\theta_i')>u_i(f(\theta_i',\theta_{-i}),\theta_i')$$

but this contradicts the preference reversal property, therefore, $f(\cdot)$ must be truthfully implementable in dominant strategies.

**23.C.2**　Each agent $i$ can have at most three types: $\theta_i^1$, for which $x_1\succ x_2$, $\theta_i^2$, for which $x_2\succ x_1$, and $\theta_i^0$, for which $x_1\sim x_2$. The majority voting social choice function is defined by (let $x_1$ be chosen as a tie-breaker):

$$f(\theta)=\begin{cases}x_1 & \text{if }\#(\theta_i^1)\geq\#(\theta_i^2)\\x_2 & \text{if }\#(\theta_i^1)<\#(\theta_i^2)\end{cases}$$

It is easy to see that if agents are asked to vote one way or another (i.e., a “direct mechanism”) then no agent has an incentive to lie no matter what his preferences, or the other agent’s announcements are. In cases where an agent is pivotal then he will strictly prefer to tell the truth (telling the truth will cause his preferred outcome to be chosen while lying will cause the other outcome to be chosen). In all other cases (no influence) then he is indifferent. Therefore, $f(\cdot)$ is implementable in dominant strategies.

**23.C.3**　Let $\mathcal{R}_i=\mathcal{P}$ for all $i$, $f(\cdot)$ be ex post efficient, and assume in negation that there exists $\bar{x}\in X$ such that for all $\theta\in\Theta$, $f(\theta)\neq\bar{x}$. Since $\mathcal{R}_i=\mathcal{P}$ for all $i$, then there exists $\bar{\theta}=(\bar{\theta}_1,\ldots,\bar{\theta}_I)\in\Theta$ such that $\bar{x}\succ_i(\bar{\theta}_i)x$ for all $x\in X$, and for all $i$. This, however, contradicts $f(\cdot)$ being ex post efficient, therefore $f(\Theta)=X$.

**23.C.4**　Assume that $f:\Theta\to X$ is truthfully implementable in dominant strategies when the set of possible types is $\Theta_i$ for $i=1,\ldots,I$. This implies (by definition) that for all $i$ and for all $\theta_i\in\Theta_i$, $u_i(f(\theta_i,\theta_{-i}),\theta_i)>u_i(f(\theta_i',\theta_{-i}),\theta_i)$ for all $\theta_i'\in\Theta_i$ and all $\theta_{-i}\in\Theta_{-i}$. This implies that for all $i$, and for all $\hat{\theta}_i\in\hat{\Theta}_i\subset\Theta_i$, $u_i(f(\hat{\theta}_i,\theta_{-i}),\theta_i)>u_i(f(\theta_i',\theta_{-i}),\theta_i)$ for all $\theta_i'\in\hat{\Theta}_i$ and all $\hat{\theta}_{-i}\in\hat{\Theta}_{-i}$, which in turn implies the desired result.

**23.C.5**　Define $F(\cdot)$ to be the pairwise majority voting social welfare functional (note that single-peaked domain ensures that this functional is rational). Observe that $F(\cdot)$ satisfies non-negative responsiveness. Therefore, if we define $f(\cdot)$ to be the social choice function that selects a Condorcet winner, i.e., the maximizer of $F(\cdot)$, we can apply Exercise 23.C.7 below to see that $f(\cdot)$ is truthfully implementable in dominant strategies.
**23.C.6**　(a) Let $X=\{x,y\}$ and let there be two type profiles $\theta'=(\theta_1',\ldots,\theta_I')$ and $\theta''=(\theta_1'',\ldots,\theta_I'')$ where all agents are indifferent between $x$ and $y$ no matter which type profile occurs. Let $f(\theta')=x$ and $f(\theta'')=y$. This is a trivial example for $f(\cdot)$ satisfying IPM and not being monotonic.

(b) Suppose that $I=2$, $X=\{w,x,y,z\}$, $\theta_1=(\theta_1',\theta_1'')$, $\theta_2=(\theta_2',\theta_2'')$, and the possible preferences are:

| $\succcurlyeq_1(\theta_1')$ | $\succcurlyeq_1(\theta_1'')$ | $\succcurlyeq_2(\theta_2')$ | $\succcurlyeq_2(\theta_2'')$ |
| :---: | :---: | :---: | :---: |
| $z$ | $w$ | $x$ | $x$ |
| $y$ | $x$ | $y$ | $y$ |
| $x$ | $y$ | $w$ | $w$ |
| $w$ | $z$ | $z$ | $z$ |

Let $f(\theta_1',\theta_2')=f(\theta_1',\theta_2'')=x$, and $f(\theta_1'',\theta_2')=f(\theta_1'',\theta_2'')=y$. The only two preference changes for which the “if” part of the monotonicity definition is satisfied are the change from $(\theta_1',\theta_2'')$ to $(\theta_1',\theta_2')$, and from $(\theta_1'',\theta_2')$ to $(\theta_1'',\theta_2'')$. Indeed, the “then” part of the definition is also satisfied for these two changes. For all other preference changes, the “if” part of the definition is not satisfied, therefore the definition is vacuously satisfied. We conclude that $f(\cdot)$ is monotonic. Now observe that $f(\theta_1',\theta_2')\notin L_1(f(\theta_1'',\theta_2''),\theta_1'')$. Therefore, IPM is not satisfied.

(c) From Proposition 23.C.2 we know that $f(\cdot)$ satisfies IPM if and only if it is truthfully implementable in dominant strategies. Now consider two profiles of types, $\theta$ and $\theta'$, such that $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta_i')$ for all $i$ (if no such two profiles exist in $\Theta$ then $f(\cdot)$ is vacuously monotonic). We need to show that $f(\theta')=f(\theta)$, and this can be done by following the proof of Claim 1 in the proof of Proposition 23.C.3.

(d) Suppose in negation that $f(\cdot)$ does not satisfy IPM, i.e., there exists $\theta_i$, $\theta_i'$, and $\theta_{-i}$ such that $f(\theta)\notin L_i(f(\theta_i',\theta_{-i}),\theta_i')$. Since $\mathcal{R}_i=\mathcal{P}_i$ this implies that $f(\theta)\neq f(\theta_i',\theta_{-i})$ and that

$$u_i(f(\theta),\theta_i')>u_i(f(\theta_i',\theta_{-i}),\theta_i').$$

Consider the strict preference $\theta_i''$ such that $f(\theta)$ is at the top, $f(\theta_i',\theta_{-i})$ is second, and all other alternatives are below these two in some arbitrary order. This construction implies that $L_i(f(\theta),\theta_i)\subset L_i(f(\theta),\theta_i'')$, therefore monotonicity implies that $f(\theta_i'',\theta_{-i})=f(\theta)$. Note, however, that this construction also implies that $L_i(f(\theta_i',\theta_{-i}),\theta_i')\subset L_i(f(\theta_i',\theta_{-i}),\theta_i'')$, therefore monotonicity implies that $f(\theta_i'',\theta_{-i})=f(\theta_i',\theta_{-i})$, a contradiction.

**23.C.7**　We assume that $f(\theta_1,\ldots,\theta_I)=\{x\in X: x\ F(\succcurlyeq_1(\theta_1),\ldots,\succcurlyeq_I(\theta_I))\ y\ \ \forall y\in X\}$ is single-valued. We want to show that if $F(\cdot)$ satisfies non-negative responsiveness, then $f(\cdot)$ is implementable in dominant strategies. By the Revelation Principle, it suffices to check the direct revelation mechanism, i.e., to show that for all $i$:

$$f(\theta_i,\theta_{-i})\succcurlyeq_i(\theta_i)f(\hat{\theta}_i,\theta_{-i})\quad\text{for all }\theta_i,\hat{\theta}_i,\theta_{-i}$$

Suppose in negation that there exists an agent who can gain by misrepresenting, that is, there exists $i\in I$, $\theta=(\theta_i,\theta_{-i})$, and $\hat{\theta}_i$, such that $f(\theta)=x$, $f(\hat{\theta}_i,\theta_{-i})=y$, and $y\succ_i(\theta_i)x$. By definition, $f(\cdot)$ maximizes $F(\cdot)$, and is single valued, so we have:

$$f(\theta)=x\quad\text{implies}\quad x\ F_p(\succcurlyeq_i(\theta_i),\succcurlyeq_{-i}(\theta_{-i}))\ y\qquad\text{(i)}$$

$$f(\hat{\theta}_i,\theta_{-i})=y\quad\text{implies}\quad y\ F_p(\succcurlyeq_i(\hat{\theta}_i),\succcurlyeq_{-i}(\theta_{-i}))\ x\qquad\text{(ii)}$$

Now we apply non-negative responsiveness of $F(\cdot)$ to (ii), by noticing that when we move from $(\hat{\theta}_i,\theta_{-i})$ to $\theta$, $y$ can only rise relative to $x$ for agent $i$’s preferences, and does not move for the other agents. Thus we must have:

$$y\ F_p(\succcurlyeq_i(\theta_i),\succcurlyeq_{-i}(\theta_{-i}))\ x$$

which contradicts (i) above. Therefore, no agent can gain by misrepresenting his preferences.

**23.C.8**　(a) It is easy to check that we cannot improve upon $f(\cdot)$ for one agent without hurting the other, therefore $f(\cdot)$ is ex post efficient.

(b) It is again easy to check that given the preferences, $f(\cdot)$ satisfies the property identified in Proposition 23.C.2.

(c) Truth-telling is not the unique (weakly) dominant strategy - another one is for each agent $i$ to always announce $\hat{\theta}_i=\theta_i''$, which causes outcome $a$ to be implemented. The agents are indifferent between this strategy and truth-telling because with preferences $(\theta_1',\theta_2')$ the agents are indifferent between $a$ and $b$, and for all other preferences, alternative $a$ would have been implemented anyway.
**23.C.9**　We begin by showing that if $f(\cdot)$ is truthfully implementable in dominant strategies then both conditions are satisfied. Actually, the second condition was shown to be satisfied in section 23.C, and is exactly the condition in equation (23.C.13). Therefore, we only need to show that $\frac{\partial k(\theta)}{\partial\theta_i}\geq 0$. Let $\theta=(\theta_1,\ldots,\theta_I)$ and take $\theta_i'>\theta_i$. Because truth-telling is always optimal, we must have:

$$v_i(k(\theta_i',\theta_{-i}),\theta_i')+t_i(\theta_i',\theta_{-i})\geq v_i(k(\theta),\theta_i')+t_i(\theta)\qquad\text{(i)}$$

$$v_i(k(\theta),\theta_i)+t_i(\theta)\geq v_i(k(\theta_i',\theta_{-i}),\theta_i)+t_i(\theta_i',\theta_{-i})\qquad\text{(ii)}$$

(i) and (ii) imply:

$$v_i(k(\theta_i',\theta_{-i}),\theta_i')-v_i(k(\theta),\theta_i')\geq v_i(k(\theta_i',\theta_{-i}),\theta_i)-v_i(k(\theta),\theta_i)\qquad\text{(iii)}$$

Now let $\theta_i'=\theta_i+d\theta_i$, which for small $d\theta_i$ implies that (ignoring higher order terms) $dk=\frac{\partial k(\theta)}{\partial\theta_i}\cdot d\theta_i$, and we can rewrite (iii) as

$$\frac{\partial v_i(k(\theta),\theta_i')}{\partial k}\cdot\frac{\partial k(\theta)}{\partial\theta_i}\cdot d\theta_i\geq\frac{\partial v_i(k(\theta),\theta_i)}{\partial k}\cdot\frac{\partial k(\theta)}{\partial\theta_i}\cdot d\theta_i$$

which is equivalent to:

$$\left[\frac{\partial v_i(k(\theta),\theta_i')}{\partial k}-\frac{\partial v_i(k(\theta),\theta_i)}{\partial k}\right]\cdot\frac{\partial k(\theta)}{\partial\theta_i}\cdot d\theta_i\geq 0\qquad\text{(iv)}$$

but since $\theta_i'>\theta_i$, and we assumed that $\partial^2v_i(k,\theta_i)/\partial k\partial\theta_i>0$, then the term in brackets in (iv) is strictly positive. Therefore, for (iv) to be satisfied (recall that $d\theta_i>0$) we must have $\frac{\partial k(\theta)}{\partial\theta_i}\geq 0$.

We are left to show the converse, i.e., that both conditions imply that $f(\cdot)$ is truthfully implementable in dominant strategies. Assume in negation that there exists an agent $i$, such that given types $\theta=(\theta_i,\theta_{-i})$, agent $i$ strictly prefers lying and announcing that he is of type $\hat{\theta}_i$. Define agent $i$’s utility, given types are $(\theta_i,\theta_{-i})$ but he announces $\hat{\theta}_i$ as:

$$u(\theta_i,\hat{\theta}_i)=v_i(k(\hat{\theta}_i,\theta_{-i}),\theta_i)+t(\hat{\theta}_i,\theta_{-i})$$

Our negation assumption implies that $u(\theta_i,\hat{\theta}_i)-u(\theta_i,\theta_i)>0$, or

$$\int_{\theta}^{\hat{\theta}}\frac{\partial u(\theta_i,\tau)}{\partial\tau}d\tau=\int_{\theta}^{\hat{\theta}}\left[\frac{\partial v(k(\tau,\theta_{-i}),\theta_i)}{\partial k}\cdot\frac{\partial k(\tau,\theta_{-i})}{\partial\tau}+\frac{\partial t(\tau,\theta_{-i})}{\partial\tau}\right]d\tau>0\qquad\text{(v)}$$

Case 1: Suppose $\hat{\theta}_i>\theta_i$. From the first condition, i.e., $k(\theta)$ is increasing in $\theta_i$, we know that $\frac{\partial k(\tau,\theta_{-i})}{\partial\tau}\geq 0$, and from the assumption $\partial^2v_i(k,\theta_i)/\partial k\partial\theta_i>0$ we know that:

$$\frac{\partial v(k(\tau,\theta_{-i}),\tau)}{\partial k}\geq\frac{\partial v(k(\tau,\theta_{-i}),\theta_i)}{\partial k}\qquad\text{for all }\tau\geq\theta_i.\qquad\text{(vi)}$$

using (v) and (vi) we get:

$$u(\theta_i,\hat{\theta}_i)-u(\theta_i,\theta_i)\leq\int_{\theta}^{\hat{\theta}}\left[\frac{\partial v(k(\tau,\theta_{-i}),\tau)}{\partial k}\cdot\frac{\partial k(\tau,\theta_{-i})}{\partial\tau}+\frac{\partial t(\tau,\theta_{-i})}{\partial\tau}\right]d\tau=0$$

because the bracketed term equals zero for all $\tau$ (see equation (23.C.12)). This, however, contradicts our negation assumption that $u(\theta_i,\hat{\theta}_i)-u(\theta_i,\theta_i)>0$ so $f(\cdot)$ must be truthfully implementable.

Case 2: Suppose $\hat{\theta}_i<\theta_i$. We can proceed as before, however the inequality in (vi) above will be reversed, and we will have a minus sign before the integral, so we will get the same contradiction.

**23.C.10**　[First Printing Errata: At the end of the first paragraph insert: “Assume throughout that conditions are such that (23.C.8) holding is a necessary condition for $(k^*(\cdot),t_1(\cdot),\ldots,t(\cdot)_I)$ to be truthfully implementable in dominant strategies.” Also, in the second line of part c) insert the word “implementable” before “ex post efficient social choice function”.]

a) Sufficiency: Suppose that we can write $V^*(\theta)=\sum_iV_i(\theta_{-i})$. Consider the transfer functions of the form

$$t_i(\theta)=\left[\sum_{j\neq i}v_j(k^*(\theta),\theta_j)\right]+h_i(\theta_{-i}),$$

where for all $i$,

$$h_i(\theta_{-i})=-(I-1)V_i(\theta_{-i})\qquad\text{for all }\theta_{-i}.$$

By proposition 23.C.4, $(k^*(\cdot),t_1(\cdot),\ldots,t(\cdot)_I)$ is truthfully implementable in dominant strategies. Moreover, for all $\theta$ we have,

$$\sum_it_i(\theta)=\sum_i\left[\sum_{j\neq i}v_j(k^*(\theta),\theta_j)\right]+\sum_ih_i(\theta_{-i})$$

$$=(I-1)V^*(\theta)-(I-1)\sum_iV_i(\theta_{-i})=0$$

Necessity: Suppose $(k^*(\cdot),t_1(\cdot),\ldots,t(\cdot)_I)$ is ex post efficient and is truthfully implementable in dominant strategies. Since (23.C.8) is necessary (by assumption) for truthful implementation, this means that there exist functions $(h_i(\theta_{-i}))_{i=1}^I$ such that

$$(I-1)V^*(\theta)+\sum_ih_i(\theta_{-i})-\sum_i\left[\sum_{j\neq i}v_j(k^*(\theta),\theta_j)\right]+\sum_ih_i(\theta_{-i})$$

$$-\sum_ic_i(\theta)=0$$

But this implies that by defining

$$V_i(\theta_{-i})=\left(\frac{-1}{I-1}\right)h_i(\theta_{-i}),$$

we can then write $V^*(\theta)=\sum_iV_i(\theta_{-i})$.

b) If $v_i(k,\theta_i)=\theta_ik-\frac{1}{2}k^2$ for all $i$, then, $k^*(\theta)=\text{Argmax}_k(\sum_i\theta_i)k-\frac{3}{2}k^2$ for all $\theta$, and so the FOC implies that $k^*(\theta)=\frac{\sum_i\theta_i}{3}$. Hence,

$$V^*(\theta)=\sum_{i=1}^3\left[\theta_i\left(\frac{\sum_i\theta_i}{3}\right)-\frac{1}{2}\left(\frac{\sum_i\theta_i}{3}\right)^2\right]$$

$$=\left(\frac{\sum_i\theta_i}{3}\right)\sum_i\left[\theta_i-\frac{1}{2}\left(\frac{\sum_i\theta_i}{3}\right)\right]$$

$$=(\theta_1+\theta_2+\theta_3)\left[\theta_1+\theta_2+\theta_3-\frac{1}{2}(\theta_1+\theta_2+\theta_3)\right]$$

$$=\frac{1}{2}\left(\sum_i\theta_i\right)^2$$

$$=\left(\theta_1^2+\theta_2^2+\theta_3^2+2\theta_1\theta_2+2\theta_1\theta_3+2\theta_2\theta_3\right).$$

We now define,

$$V_1(\theta_2,\theta_3)=\frac{\theta_2^2+\theta_3^2}{2}+2\theta_2\theta_3,$$

$$V_2(\theta_1,\theta_3)=\frac{\theta_1^2+\theta_3^2}{2}+2\theta_1\theta_3,$$

$$V_3(\theta_1,\theta_2)=\frac{\theta_1^2+\theta_2^2}{2}+2\theta_1\theta_2,$$

and the result then follows from part a) above since

$$V^*(\theta)=V_1(\theta_2,\theta_3)+V_2(\theta_1,\theta_3)+V_3(\theta_1,\theta_2).$$

c) If $V^*(\theta)=\sum_iV_i(\theta_{-i})$ then clearly $\frac{\partial^IV^*(\theta)}{\partial\theta_1\cdots\partial\theta_I}=0$.

d) In this case, $V^*(\theta_1,\theta_2)=v_1(k^*(\theta),\theta_1)+v_2(k^*(\theta),\theta_2)$, therefore,

$$\frac{\partial V^*}{\partial\theta_1}=\left(\frac{\partial v_1}{\partial k}+\frac{\partial v_2}{\partial k}\right)\frac{\partial k}{\partial\theta_1}+\frac{\partial v_1}{\partial\theta_1},$$

$$\frac{\partial^2V^*}{\partial\theta_1\partial\theta_2}=\left(\frac{\partial^2v_1}{\partial k^2}+\frac{\partial^2v_2}{\partial k^2}\right)\left(\frac{\partial k}{\partial\theta_1}\right)\left(\frac{\partial k}{\partial\theta_2}\right)+\frac{\partial^2v_2}{\partial k\partial\theta_2}\cdot\frac{\partial k}{\partial\theta_1}+\frac{\partial^2v_1}{\partial k\partial\theta_1}\cdot\frac{\partial k}{\partial\theta_2},$$

Since,

$$\frac{\partial v_1}{\partial k}+\frac{\partial v_2}{\partial k}=0,$$

we have,

$$\frac{\partial^2v_1}{\partial k\partial\theta_1}=-\frac{\partial k}{\partial\theta_1}\left(\frac{\partial^2v_1}{\partial k^2}+\frac{\partial^2v_2}{\partial k^2}\right),$$

which in turn implies that

$$\frac{\partial^2V^*}{\partial\theta_1\partial\theta_2}=-\left(\frac{\partial^2v_1}{\partial k^2}+\frac{\partial^2v_2}{\partial k^2}\right)\left(\frac{\partial k}{\partial\theta_1}\right)\left(\frac{\partial k}{\partial\theta_2}\right)\neq 0,$$

thus proving the statement.

**23.C.11**　Let agent $i$’s Bernoulli utility function be $u_i(v_i(k,\theta_i)+\tilde{m}_i+t_i$ and assume in negation that Proposition 23.C.4 no longer holds. That is, there exists $i$, $\theta_i$, $\hat{\theta}_i$, and $\theta_{-i}$ such that:

$$u_i(v_i(k^*(\hat{\theta}_i,\theta_{-i}),\theta_i)+\tilde{m}_i+t_i(\hat{\theta}_i,\theta_{-i})>u_i(v_i(k^*(\theta),\theta_i)+\tilde{m}_i+t_i(\theta)$$

Substituting from (23.C.8) we get:

$$u_i(v_i(k^*(\hat{\theta}_i,\theta_{-i}),\theta_i)+\tilde{m}_i+\sum_{j\neq i}v_j(k^*(\hat{\theta}_i,\theta_{-i}),\theta_j)+h_i(\theta_{-i}))>$$

$$>u_i(v_i(k^*(\theta),\theta_i)+\tilde{m}_i+\sum_{j\neq i}v_j(k^*(\theta),\theta_j)+h_i(\theta_{-i}))$$

Given $u_i'(\cdot)>0$ this implies that:

$$\sum_{j=1}^Iv_j(k^*(\hat{\theta}_i,\theta_{-i}),\theta_j)>\sum_{j=1}^Iv_j(k^*(\theta),\theta_j)$$

a contradiction to $k^*(\cdot)$ satisfying (23.C.7). Thus, $f(\cdot)$ must be truthfully implementable in dominant strategies.
**23.D.1**　(a) The set of alternatives $X$ are all pairs $(k,y)$ where $k=1,2,\ldots$ is the period in which trade occurs, and $y\in\mathbb{R}$ is the transfer from the buyer to the seller (the price).

(b) It is clear that when $\theta=9$, the seller will not want to announce that $\theta=0$ since then he will receive a net payment of $(-4)$ immediately. The relevant incentive constraint is therefore $\delta^k(9.5-0)\leq 5$, i.e., that a $\theta=0$ type will not misrepresent given that trade will occur after $k$ periods. Solving this yields the minimum $k$ required: $k\geq[\ln(10/19)]/\ln(\delta)$.

**23.D.2**　(a) Letting the seller be agent 1, it is optimal to trade if and only if $\theta_2>\theta_1$, so we must have:

$$k(\theta_1,\theta_2)=\begin{cases}0 & \text{if }\theta_2\leq\theta_1\\1 & \text{if }\theta_1>\theta_2\end{cases}$$

and of course, $v_1(k)=\theta_1$ if $k=0$ (and zero otherwise) whereas $v_2(k)=\theta_2$ if $k=1$ (and zero otherwise). From equations (23.D.8) and (23.D.9) we can derive the transfer functions for each agent. For the seller:

$$E_{\theta_2}[v_2(k(\theta_1,\theta_2),\theta_2)]=E_{\theta_2}[\theta_2\mid\theta_2>\theta_1]=\int_{\theta_1}^{1}\theta_2d\theta_2=\frac{1-\theta_1^2}{2}$$

$$\tau_1(\theta_2)=-E_{\theta_1}[v_1(k(\theta_1,\theta_2),\theta_1)]=-E_{\theta_1}[\theta_1\mid\theta_1\geq\theta_2]=-\int_{\theta_2}^{1}\theta_1d\theta_1=\frac{\theta_2^2-1}{2}$$

and since the optimal transfer for agent 1 is the sum of these two terms we have:

$$t_1(\theta_1,\theta_2)=\frac{\theta_2^2-\theta_1^2}{2}$$

By symmetry, it is clear that:

$$t_2(\theta_1,\theta_2)=\frac{\theta_1^2-\theta_2^2}{2}$$

(b) We will show that for each agent $i$, truth-telling is optimal in expectations given the belief that agent $j\neq i$ is always truth-telling. The problem for the seller is:

$$\text{Max}_{\hat{\theta}_1}\ E_{\theta_2}\left[\theta_1\cdot\text{Prob}(\theta_1\geq\theta_2)+\frac{\theta_2^2-\theta_1^2}{2}\right]$$

which reduces to:

$$\text{Max}_{\hat{\theta}_1}\ \theta_1\int_0^{\hat{\theta}_1}1d\theta_2-\frac{\hat{\theta}_1^2}{2}+E_{\theta_2}\left(\frac{\theta_2^2}{2}\right)\qquad\text{(1)}$$

which yields the FOC (the SOC is satisfied): $\theta_1-\hat{\theta}_1=0$

For the buyer, the problem is:

$$\text{Max}_{\hat{\theta}_2}\ E_{\theta_1}\left[\theta_2\cdot\text{Prob}(\theta_1<\theta_2)+\frac{\theta_1^2-\theta_2^2}{2}\right]$$

which symmetrically gives us the FOC: $\theta_2-\hat{\theta}_2=0$.

**23.D.3**　It is easily seen that the conditions for the Revenue Equivalence Theorem are satisfied for the two auction settings. We will now verify that both examples 23.B.5 and 23.B.6 yield the same expected revenue to the seller. In the sealed-bid first-price auction we have:

$$E[-\tau_1(\theta)]=E\left(\frac{\theta_1}{2}\cdot\text{Prob}(\theta_2\leq\theta_1)\right)=\int_0^1\int_0^1\frac{\theta_1}{2}\cdot\text{Prob}(\theta_2\leq\theta_1)d\theta_2d\theta_1=$$

$$=\int_0^1\frac{\theta_1}{2}\int_0^{\theta_1}1d\theta_2d\theta_1=\int_0^1\frac{\theta_1^2}{2}d\theta_1=\frac{1}{6}$$

Since the problem is symmetric for player 2 we get that $E[-\tau_2(\theta)]=1/6$ as well. Now consider the sealed-bid second-price auction:

$$E[-\tau_1(\theta)]=E\left(\theta_2\cdot\text{Prob}(\theta_2\leq\theta_1)\right)=\int_0^1\int_0^1\theta_2\cdot\text{Prob}(\theta_2\leq\theta_1)d\theta_2d\theta_1=$$

$$=\int_0^1\theta_1\int_0^{\theta_1}\theta_2d\theta_2d\theta_1=\int_0^1\frac{\theta_1^2}{2}d\theta_1=\frac{1}{6}$$

Since the problem is symmetric for player 2 we get that $E[-\tau_2(\theta)]=1/6$ as well. Therefore, both the first and second price auctions yield an expected revenue of $1/3$ for the seller (for a general formula with any $I$ and with valuations in $[0,1]$ see exercise 23.D.6).
**23.D.4**　(a) Let $\theta_i'<\theta_i''$, let $b'$ and $b''$ be agent $i$’s bids associated with his two types, and assume in negation that $b'>b''$. Denote by $\pi'$ and $\pi''$ the probabilities of winning the auction given bids $b_i'$ and $b_i''$ respectively. By optimality (using a revealed-preference argument) we have that $(\theta_i'-b_i')\pi'\geq(\theta_i'-b_i'')\pi''$ which implies:

$$\frac{\theta_i'-b_i''}{\theta_i'-b_i'}\leq\frac{\pi'}{\pi''}\qquad\text{(i)}$$

and similarly, $(\theta_i''-b_i'')\pi''\geq(\theta_i''-b_i')\pi'$ which implies:

$$\frac{\theta_i''-b_i''}{\theta_i''-b_i'}\geq\frac{\pi'}{\pi''}\qquad\text{(ii)}$$

(i) and (ii) imply (after some simple algebra) that $(\theta_i''-\theta_i')(b_i''-b_i')\geq 0$ which is a contradiction to our assumption that $\theta_i''-\theta_i'>0$ and $b_i''-b_i'<0$.

(b) Assume in negation that there is a symmetric equilibrium with $(\theta',\theta'')$, such that $b^*(\theta)=\bar{b}$ for all $\theta\in(\theta',\theta'')$. Let $\pi>0$ denote the (strictly positive) probability that all agents’ types are in this interval (it must be that in this case all agents get the good with equal probability because the equilibrium is symmetric). Let $p_i(\theta_i)$ be the probability that agent $i$ gets the good if he bids $b^*(\theta_i)$. Now assume that for all $\theta_i\in(\theta',\theta'')$ agent $i$ deviates and bids $\bar{b}+\varepsilon>\bar{b}$. For $\varepsilon$ small, the loss is $p_i(\theta_i)\cdot\varepsilon$, while the gain is that he will get the good with probability 1 in the event that all types are in $(\theta',\theta'')$, and will increase the probability of getting the good in all other events. Ignoring the second gain, the total change is then at least:

$$\pi[1-p_i(\theta_i)](\theta_i-b_i-\varepsilon)-p_i(\theta_i)\cdot\varepsilon\ \xrightarrow{\varepsilon\to 0}\ \pi[1-p_i(\theta_i)](\theta_i-b_i)>0$$

So for small enough $\varepsilon$ this deviation is beneficial. Therefore, we must have $b^*(\theta_i)$ strictly increasing.

(c) We need to verify that the conditions for the Revenue Equivalence Theorem are satisfied. First, all valuations are drawn from an interval with positive density. Second, for the lowest valuation each agent gets the good with probability zero so the expected utility is zero. Finally, since $b^*(\theta_i)$ is strictly increasing, then the highest valuation agent gets the good with probability one and all others get nothing. These conditions are equivalent to those that would be satisfied for a sealed-bid second-price auction, and therefore the Revenue Equivalence Theorem holds.

**23.D.5**　Let $\theta_i'<\theta_i''$, let $b_i'$ and $b_i''$ be agent $i$’s bids associated with his two types, and assume in negation that $b_i'>b_i''$. Denote by $\pi'$ and $\pi''$ the probabilities of winning the auction given bids $b_i'$ and $b_i''$ respectively. Note that $b'>b''$ implies that $\pi'\geq\pi''$. By optimality (using a revealed-preference argument) we have that $\theta_i'\pi'-b_i'\geq\theta_i'\pi''-b_i''$ which implies:

$$b_i''-b_i'\geq\theta_i'(\pi''-\pi')\qquad\text{(i)}$$

Similarly, $\theta_i''\pi''-b_i''\geq\theta_i''\pi'-b_i'$ which implies:

$$\theta_i''(\pi''-\pi')\geq b_i''-b_i'\qquad\text{(ii)}$$

(i) and (ii) imply that $(\theta_i''-\theta_i')(\pi''-\pi')\geq 0$. If this is strict, we have a contradiction to our assumption that $\theta_i''-\theta_i'>0$ and $\pi''-\pi'\leq 0$. If this holds with equality this implies that $b_i''-b_i'=0$, a contradiction to our assumption that $b_i''-b_i'>0$.

Now to show that the bid must be strictly increasing in the type’s valuation, an almost identical argument to that in part (b) of exercise 23.D.4 can be used (see above). Therefore, the argument of part (c) of exercise 23.D.4 applies here as well and this concludes the answer.

**23.D.6**　Going to stand in line $t$ hours before 9:00am is equivalent to bidding a monetary amount of $\beta t$ dollars (ignoring the cost of the ticket which is assumed to be captured in $\theta$). Since this is equivalent to a sealed-bid first-price auction, we know from the Revenue Equivalence Theorem that the expected revenue from the auction (i.e., the expected highest bid) is equal to that of a sealed-bid second-price auction. Therefore, we need to calculate the expected second-highest valuation of the agents. It is straightforward to see that the density function of the second highest valuation is $I\cdot(I-1)\cdot F(t)^{I-2}\cdot f(t)\cdot\{1-F(t)\}$, and therefore the expected second highest valuation is:

$$E[b]=I(I-1)\int_0^1t\cdot t^{I-2}\cdot 1\cdot(1-t)\cdot dt=I(I-1)\left[\frac{t^I}{I}-\frac{t^{I+1}}{I+1}\right]_0^1=\frac{I-1}{I+1}$$

Given a monetary bid of $b$, the respective waiting time is $t=b/\beta$, so that the expected waiting time of the first individual is:

$$E[t]=\frac{I-1}{\beta(I+1)}$$

Therefore, if $\beta$ doubles, the waiting time goes down by 50%, and if $I$ doubles, the waiting time goes up but this increase diminishes to zero as $I$ goes to infinity.

**23.E.1**　From the solution to Exercise 23.D.2, we know that the seller will tell the truth, and his expected utility will be given by the function (this is (1) from the solution to 23.D.2, and taking $\theta_1=\hat{\theta}_1$):

$$\mathbb{E}_{\theta_2}u_1=\theta_1^2-\frac{\theta_1^2}{2}+\frac{1}{2}\int_0^1\theta_2^2\,d\theta_2=\frac{\theta_1^2}{2}+\frac{1}{6}$$

Therefore, the seller will gain from not participating if $\theta_1>\theta_1^2/2+1/6$, that is, if $\theta_1>1-\sqrt{2/3}$. Note that since the buyer's reservation utility is 0, he will always be better off participating under the assumption that the seller is always participating.

**23.E.2**　(a) The Myerson-Satterthwaite Theorem tells us that there is no Bayesian incentive compatible (BIC) and interim individually rational (IIR) social choice function (SCF). We know that if a SCF is dominant strategy incentive compatible (DSIC), then it is BIC. Therefore, a SCF which is not BIC, is not DSIC. This concludes that there is no SCF that is DSIC and IIR.

　(b) We know that if a SCF is ex post individually rational, then it is IIR. Therefore, a SCF which is not IIR is not ex post individually rational. This, with the Myerson-Satterthwaite Theorem concludes that there is no SCF which is BIC and ex post individually rational.

**23.E.3**　Let $\theta_i\in\{\bar{\theta}_i,\tilde{\theta}_i\}$ where $\bar{\theta}_1=1$, $\tilde{\theta}_1=3$, $\bar{\theta}_2=2$, and $\tilde{\theta}_2=4$. ex post efficiency implies that $k(1,\theta_2)=k(3,4)=1$ and $k(3,2)=0$ (where $k=1$ denotes trade and $k=0$ no trade). Furthermore we must have $t_1(\theta_1,\theta_2)+t_2(\theta_1,\theta_2)=0$ for ex post efficiency. Now for individual rationality we must have the following:

$$\begin{array}{ll}t_1(1,\theta_2)\ge 1 & t_2(\theta_1,2)\ge -2\\[4pt]t_1(3,\theta_2)\ge 3 & t_2(\theta_1,4)\ge -4\end{array}$$

Now set $t_1(1,2)=t_1(1,4)=2$, $t_1(3,2)=0$, and $t_1(3,4)=3.5$. Symmetrically set $t_2(\theta_1,\theta_2)=-t_1(\theta_1,\theta_2)$. This example gives us the required result, which concludes that without a strictly positive density function (i.e., with discrete values) the Myerson-Satterthwaite Theorem may not hold.

**23.E.4**　Since both agents are risk neutral, we can interpret this game in the following way: If trade occurs at date $t$, this is equivalent to trade occurring with probability $\delta^{t-1}$ due to the discounting. Then, trade occurring in the first period is equivalent, in the interpretation model, to trade occurring with probability one. But the Myerson-Satterthwaite theorem exactly tells us that in this setting we cannot have trade occurring with probability one.

**23.E.5**　(a) The expost efficient trading rule will have all the highest valuation agents owning a unit of the good. i.e., we may have only buyers, only sellers or a mixture of both ending up with the good, as long as there is some $\theta^*$ such that all agents with $\theta\ge\theta^*$ have one unit of the good and all others do not. The total amount of good is given by the continuum $[\bar{\theta}_1,\tilde{\theta}_1]$.

　(b) Define the following “competitive” social choice function as follows: Let $q_S$ and $q_D$ denote market supply and demand, and be defined as:

$$q_D=\begin{cases}\tilde{\theta}_2-\bar{\theta}_2 & \text{for }p\le\bar{\theta}_2\\ \tilde{\theta}_2-p & \text{for }\bar{\theta}_2\le p\le\tilde{\theta}_2\\ 0 & \text{for }p\ge\tilde{\theta}_2\end{cases}\qquad q_S=\begin{cases}0 & \text{for }p\le\bar{\theta}_1\\ p-\bar{\theta}_1 & \text{for }\bar{\theta}_1\le p\le\tilde{\theta}_1\\ \tilde{\theta}_1-\bar{\theta}_1 & \text{for }p\ge\tilde{\theta}_1\end{cases}$$

The market equilibrium price $p^*$ will cause efficient trade, and will lead to the efficient outcome described in (a) above. There will be no need for announcements, so that is is incentive compatible (vacuously) and it is individually rational since a buyer will buy if and only if $p\le\theta_2$, and a seller will sell if and only if $p\ge\theta_1$. This example concludes that for a continuum of buyers and sellers the Myerson-Satterthwaite Theorem no longer holds.

**23.E.6**　(a) The efficient trading rule is such that if $\theta_i>\theta_j$ then $j$ should sell the good to $i$ for a price $p\in[\theta_j,\theta_i]$.

　(b) Let $b_i$ denote agent $i$’s bid. The utilities of the agents, conditional on the relative values of $b_1$ and $b_2$ are:

$$\begin{array}{lcc} & b_1\ge b_2 & b_1<b_2\\[4pt] u_1(b_1,b_2)= & 2\theta_1-b_1 & b_2-\theta_1\\[4pt] u_2(b_1,b_2)= & b_1-\theta_2 & 2\theta_2-b_2\end{array}$$

Restricting the bids to linear bids, $b_1=\alpha_1+\beta_1\theta_1$, agent 1 maximizes his expected utility:

$$\mathbb{E}u_1=\mathbb{E}_{\theta_2}[2\theta_1-b_1\mid b_1\ge b_2]+\mathbb{E}_{\theta_2}[b_2-\theta_1\mid b_1<b_2]=\int_0^{\frac{b_1-\alpha_2}{\beta_2}}(2\theta_1-b_1)\,d\theta_2+\int_{\frac{b_1-\alpha_2}{\beta_2}}^1(\alpha_2+\beta_2\theta_2-\theta_1)\,d\theta_2$$

Using Leibnitz’s rule we obtain the FOC:

$$(2\theta_1-b_1)\frac{1}{\beta_2}-(2\theta_1-b_1)\cdot 0+\int_0^{\frac{b_1-\alpha_2}{\beta_2}}(-1)\,d\theta_2+(\alpha_2+\beta_2\theta_2-\theta_1)\cdot 0+(\alpha_2+\beta_2\theta_2-\theta_1)\frac{1}{\beta_2}+\int_{\frac{b_1-\alpha_2}{\beta_2}}^1 0\,d\theta_2=0$$

which yields (after some simple algebra):

$$b_1=\frac{\alpha_2}{3}+\theta_1\qquad\text{(i)}$$

The symmetric problem for agent 2 yields:

$$b_2=\frac{\alpha_1}{3}+\theta_2\qquad\text{(ii)}$$

(i) and (ii) imply that $\alpha_1=\alpha_2=0$ and therefore $b_i=\theta_i$ for $i=1,2$.

　(c) The social choice function that is implemented is: $\theta_i>\theta_j$ implies that $i$ buys the good from $j$ at price $\theta_i$. The analysis in (b) above shows that it is Bayesian incentive compatible, and it is clearly ex post efficient and individually rational. The result differs from the Myerson-Satterthwaite Theorem because of the symmetry of the agents - each agent is a buyer and a seller so there is always an efficient trade.

**23.E.7**　(a) Let $y(\theta_1,\theta_2)$ be the probability of trade and $t(\theta_1,\theta_2)$ be the payment from the buyer to the seller given that they announced $(\theta_1,\theta_2)$. ex post efficiency entails that $y(\theta_1,\theta_2)=1$ if $\theta_1<\theta_2$, and $y(\theta_1,\theta_2)=0$ otherwise. Denote the expected payment that the seller anticipates to get given that he announces $\theta_1'$ by:

$$\tilde{t}_1(\theta_1')=\int_0^1 t(\theta_1',\theta_2)\,d\theta_2 .$$

For incentive compatability on behalf of the seller we must have that truth telling solves:

$$\max_{\theta_1'}\ \theta_1\cdot\text{Prob}(\theta_1'>\theta_2)+\tilde{t}_1(\theta_1')$$

Given that $y(\theta_1,\theta_2)$ is ex post efficient, the objective function is just $\theta_1\cdot\theta_1'+\tilde{t}_1(\theta_1')$, and for $\theta_1'=\theta_1$ to be a solution we must have the following FOC:

$$\theta_1+\frac{d\tilde{t}_1(\theta_1)}{d\theta_1}=0\qquad\text{for all }\theta_1$$

Integrating this we get:

$$\int_{\theta_1}^1\theta_1\,d\theta_1+\int_{\theta_1}^1\frac{d\tilde{t}_1(\theta_1)}{d\theta_1}=0$$

Note that from interim IR, we must have $\tilde{t}_1(1)\ge 0$, otherwise the seller can leave and consume the good, getting a utility of 1. Using this, the integral above yields: $\tilde{t}_1(\theta_1)\ge\frac{1}{2}-\frac{1}{2}\theta_1^2$. Therefore, the interim expected utility of the seller, given that truth telling is optimal (IC), is given by:

$$\mathbb{E}_{\theta_2}u_1(\theta_1)=\theta_1^2+\tilde{t}_1(\theta_1)\ge\frac{1}{2}+\frac{1}{2}\theta_1^2$$

Similarly, denote the expected payment that the buyer anticipates to pay given that he announces $\theta_2'$ by:

$$\tilde{t}_2(\theta_2')=\int_0^1 t(\theta_1,\theta_2')\,d\theta_1 .$$

For incentive compatability on behalf of the seller we must have that truth telling solves:

$$\max_{\theta_2'}\ \theta_2\cdot\text{Prob}(\theta_1<\theta_2')-\tilde{t}_2(\theta_2')$$

Given that $y(\theta_1,\theta_2)$ is ex post efficient, the objective function is just $\theta_2\cdot\theta_2'-\tilde{t}_2(\theta_2')$, and for $\theta_2'=\theta_2$ to be a solution we must have the following FOC:

$$\theta_2-\frac{d\tilde{t}_2(\theta_2)}{d\theta_2}=0\qquad\text{for all }\theta_2$$

Note that from interim IR, we must have $\tilde{t}_2(0)\le 0$, otherwise the buyer can leave and get a utility of 0. Integrating the FOC from 0 to $\theta_2$, and using this interim IR condition yields: $\tilde{t}_2(\theta_2)\le\frac{1}{2}\theta_2^2$. Therefore, the interim expected utility of the buyer, given that truth telling is optimal (IC), is given by:

$$\mathbb{E}_{\theta_1}u_2(\theta_2)=\theta_2^2-\tilde{t}_2(\theta_2)\ge\frac{1}{2}\theta_2^2$$

Adding the interim expected utilities, we get that the ex ante sum of expected utilities is:

$$\mathbb{E}(u_1+u_2)\ge\frac{1}{2}+\int_0^1\frac{1}{2}\theta_1^2\,d\theta_1+\int_0^1\frac{1}{2}\theta_2^2\,d\theta_2=\frac{5}{6}$$

Remark: The result above can be derived using inequality (23.E.4). The minimum total expected utility for the two agents should be the expected utility of the seller without trade, plus the minimum expected gains from trade. The latter can be calculated by rearranging (23.E.4) as follows:

$$\int_0^1\int_0^1 y(\theta_1,\theta_2)[\theta_1-\theta_2]\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_2d\theta_1\ge$$

$$\ge\int_0^1\int_0^1 y(\theta_1,\theta_2)\left[\frac{1-\Phi_2(\theta_2)}{\phi_2(\theta_2)}+\frac{\Phi_1(\theta_1)}{\phi_1(\theta_1)}\right]\phi_1(\theta_1)\phi_2(\theta_2)\,d\theta_1d\theta_2$$

The right hand side of this inequality is the expected gains from trade, and solving the left hand side with our parameters gives $\frac{1}{3}$. Adding the seller’s expected utility without trade, which is $\frac{1}{2}$, gives us $\frac{5}{6}$ as calculated above.

　(b) If the true observations are $(\theta_1,\theta_2)$, the total utility that can be produced is at most $\text{Max}(\theta_1,\theta_2)$, even if all informational asymmetries are overcome. Thus, the ex ante total expected surplus can be at most:

$$\int_0^1\text{Max}(\theta_1,\theta_2)\,d\theta_1d\theta_2=\frac{2}{3}$$

Therefore, no SCF can have the sum of expected utilities exceeding $\frac{2}{3}$.

**23.F.1**　We prove the statement in three steps:

**Claim 1:**　If $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is ex post classically efficient then it is ex-ante classically efficient.

**Proof:**　Suppose not, i.e., there exists a feasible social choice function (SCF) $\hat{f}(\cdot)=(\hat{k}(\cdot),\hat{t}_1(\cdot),\ldots,\hat{t}_I(\cdot))$ such that,

$$\mathbb{E}_\theta[v_i(\hat{k}(\theta),\theta_i)+\hat{t}_i(\theta)]\ge\mathbb{E}_\theta[v_i(k(\theta),\theta_i)+t_i(\theta)],\qquad\text{(i)}$$

with strict inequality for at least one $i$. This implies that

$$\mathbb{E}_\theta\left[\textstyle\sum_i\hat{t}_i(\theta)\right]-\mathbb{E}_\theta\left[\textstyle\sum_i t_i(\theta)\right]\ge\mathbb{E}_\theta[v_1(k(\theta),\theta_1)]-\mathbb{E}_\theta[v_1(\hat{k}(\theta),\theta_1)].\qquad\text{(ii)}$$

From ex post efficiency of $f(\cdot)$ we must have that the right hand side of (ii) is non-negative, and that $\mathbb{E}_\theta\left[\textstyle\sum_i t_i(\theta)\right]=0$. However, feasibility of $\hat{f}(\cdot)$ implies that $\mathbb{E}_\theta\left[\textstyle\sum_i\hat{t}_i(\theta)\right]\le 0$, a contradiction.

**Claim 2:**　If $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is ex ante classically efficient and $f(\cdot)\in F^*$ then it is ex-ante incentive efficient.

**Proof:**　By definition (see Definition 23.F.1 and the preceding paragraph).

**Claim 3:**　If $f(\cdot)=(k(\cdot),t_1(\cdot),\ldots,t_I(\cdot))$ is ex ante incentive efficient then it is interim incentive efficient.

**Proof:**　This is just restating Proposition 23.F.1.

**23.F.2**　Think of the buyer as the agent, and the monopolist as the principal, in the setting of example 23.F.1. The agent’s utility is given by $u_1(\theta,x,t)=\theta v(x)-t$ (so that a higher $\theta$ results in a higher utility level and a higher marginal utility - the latter is the “single crossing” condition). The sellers utility is given by $u_0(\theta,x,t)=t-c\cdot x$. Using the revelation principle we can concentrate on a direct mechanism $(x(\theta),t(\theta))$ which solves the sellers problem:

$$\begin{aligned}\max_{x(\theta),t(\theta)}\ &\mathbb{E}[t(\theta)-c\cdot x(\theta)]\\ \text{s.t.}\ &(x(\theta),t(\theta))\ \text{is Bayesian incentive compatible and individually rational.}\end{aligned}$$

We now follow the analysis of linear utility in section 23.D [with $k\equiv x$, and $\tilde{v}(\theta)=v(x(\theta))$]. Letting $U_1(\theta)=\theta v(x(\theta))-t(\theta)$ denote the utility of type $\theta$ from truth-telling, proposition 23.D.2 implies that the principal’s problem is equivalent to (recall that $v'(\cdot)>0$ so that constraint (i) can be written as shown below):

$$\begin{aligned}\max_{x(\theta),U(\theta)}\ &\mathbb{E}[\theta v(x(\theta))-U(\theta)-cx(\theta)]\\ \text{s.t.}\ &\text{(i) }x(\cdot)\text{ is non-decreasing}\\ &\text{(ii) }U(\theta)=U(\bar{\theta})+\int_{\bar{\theta}}^{\theta}v(x(s))\,ds\quad\text{for all }\theta\in[\bar{\theta},\tilde{\theta}]\\ &\text{(iii) }U(\bar{\theta})\ge 0\quad\text{for all }\theta\in[\bar{\theta},\tilde{\theta}]\end{aligned}$$

Following the same steps as in example 23.F.1 the problem becomes:

$$\begin{aligned}\max_{x(\theta),U(\theta)}\ &\int_{\bar{\theta}}^{\tilde{\theta}}[\theta v(x(\theta))-cx(\theta)]\phi(\theta)\,d\theta-U(\bar{\theta})\\ \text{s.t.}\ &\text{(i) }x(\cdot)\text{ is non-decreasing}\\ &\text{(ii) }U(\bar{\theta})\ge 0\end{aligned}$$

Clearly,$^{22}$ (ii) will bind at a solution, and using integration by parts the problem becomes:

$$\begin{aligned}\max_{x(\theta)}\ &\int_{\bar{\theta}}^{\tilde{\theta}}\left[v(x(\theta))\left[\theta-\frac{1-\Phi(\theta)}{\phi(\theta)}\right]-cx(\theta)\right]\phi(\theta)\,d\theta\\ \text{s.t.}\ &x(\cdot)\text{ is non-decreasing}\end{aligned}$$

Ignoring the constraint, and assuming an interior solution (see footnote 22 in chapter 23) we get that the function $x(\theta)$ which solves the problem must satisfy the FOC:

$$v'(x(\theta))\left[\theta-\frac{1-\Phi(\theta)}{\phi(\theta)}\right]-c=0\qquad\text{for all }\theta\in[\bar{\theta},\tilde{\theta}]$$

To see that the solution $x(\cdot)$ is indeed non-decreasing, the same argument as in example 23.F.1 applies here as well. The SOC is satisfied since $v''(\cdot)<0$. Note that the highest valuation consumer is set at the first-best level since we get $v'(x(\tilde{\theta}))\tilde{\theta}-c=0$, but all other consumer types are distorted (this is a common result in the screening literature).

**23.F.3**　We will follow the analysis of example 23.F.2, and in particular the result of equation (23.F.9). From symmetry and the fact that $\bar{\theta}=0$, there exists $\hat{\theta}$ such that $J_i(\theta_i)<0$ for all $\theta_i\in(\bar{\theta},\hat{\theta})$. Therefore, we can implement the result of (23.F.9) using a second-price sealed-bid auction with a reserve price of $\hat{\theta}$.

In the general case, for each bidder $i$ there exists $\hat{\theta}_i$ such that $J_i(\theta_i)<0$ for all $\theta_i\in(\bar{\theta}_i,\hat{\theta}_i)$ (it could be that for some $i$ we will have $\hat{\theta}_i=\bar{\theta}_i$). The seller can then offer an auction where each agent $i$ is restricted to submit bids greater than $\hat{\theta}_i$, and the agent which generates the highest $J_i(\theta_i)$ wins the auction. If agent $i$ won the auction, we calculate the value $\tilde{\theta}_i$ such that $J_i(\tilde{\theta}_i)=\text{Max}_{h\neq i}\{J_h(\theta_h)\}$ (i.e., the value for which agent $i$’s $J(\cdot)$ function generates the second highest $J(\cdot)$ generated), and agent $i$ pays $\text{Max}(\hat{\theta}_i,\tilde{\theta}_i)$. (For more on this see Bulow and Roberts (1989)).

**23.F.4**　The analysis of example 23.F.2 applies here as well, yet the objective function in (23.F.8) changes and becomes:

$$\int_{\bar{\theta}_1}^{\tilde{\theta}_1}\cdots\int_{\bar{\theta}_I}^{\tilde{\theta}_I}\left(\left[\textstyle\sum_{i=1}^I\gamma_i(\theta)\left[\theta_i-\frac{1-\Phi(\theta_i)}{\phi(\theta_i)}\right]+\theta_0\left[1-\textstyle\sum_{i=1}^I\gamma_i(\theta)\right]\right]\left[\textstyle\prod_{i=1}^I\phi_i(\theta_i)\right]\right)d\theta_1\cdots d\theta_I$$

and therefore, (23.F.9) becomes:

$$\gamma_i(\theta)=1\quad\text{if }J_i(\theta_i)>\text{Max}\left(\theta_0,\textstyle\max_{h\neq i}J_h(\theta_h)\right)$$

and

$$\gamma_i(\theta)=0\quad\text{if }J_i(\theta_i)<\text{Max}\left(\theta_0,\textstyle\max_{h\neq i}J_h(\theta_h)\right)$$

**23.F.5**　(a) Letting $p_i(x_i)$ denote agent $i$’s inverse demand function, the monopolist’s problem is:

$$\begin{aligned}\max_{x_1,x_2}\ &p_1(x_1)\cdot x_1+p_2(x_2)\cdot x_2\\ \text{s.t.}\ &x_1+x_2\le 1\end{aligned}$$

Using Kuhn-Tucker, the FOCs are:

$$p_i'(x_i)\cdot x_i+p_i(x_i)-\lambda\ge 0\qquad\text{for }i=1,2$$

$$[p_i'(x_i)\cdot x_i+p_i(x_i)-\lambda]\cdot x_i=0\qquad\text{for }i=1,2$$

Therefore, depending on the demand functions we will have one, both, or none of the $x_i$ positive, and there sum being less than one.

　(b) The results here resemble those of example 23.F.2. The monopolist sets prices (quantities) to maximize his payoff. Interpreting quantities as probabilities, and prices as valuations, the results here are similar to the optimal auction program. For more on this see Bulow and Roberts (1989).

**23.F.6**　Let $x=(p,T)$ where $p$ is the price and $T$ is the total revenue given to the firm, $T=-p\cdot x(p)+t$. Then, $u_0(x,\theta)=\theta[-x(p)]+T$, and using the notation on page 387 of the textbook we obtain that $u_0(x,\theta)=v_1(k)+t_1$, which in turn is equal to $\tilde{v}_1(k)$.

　a) Consider a mechanism as $\{p(\theta),T(\theta)\}$. Then Proposition 23.D.2 tells us that $\{p(\theta),T(\theta)\}$ is implementable if and only if,

(i)\ $-x(p(\theta))$ is non-decreasing, i.e., $p(\theta)$ is non-decreasing,

(ii)

$$\begin{aligned}u(\theta)&=u(\bar{\theta})+\int_{\bar{\theta}}^{\theta}\tilde{v}_1(s)\,ds\\ &=u(\bar{\theta})-\int_{\bar{\theta}}^{\theta}x(p(s))\,ds\\ &=u(\bar{\theta})+\int_{\bar{\theta}}^{\theta}x(p(s))\,ds\end{aligned}$$

　b) The regulator wants to choose $\{p(\theta),T(\theta)\}$, or equivalently, $\{p(\theta),u(\theta)\}$, to maximize,

$$\int_{\bar{\theta}}^{\tilde{\theta}}\left\{\left[\int_{p(\theta)}^{\infty}x(s)\,ds-v(\theta)\right]+\alpha u(\theta)\right\}\phi(\theta)\,d\theta .$$

subject to $u(\bar{\theta})\ge 0$ for all $\theta$, and the two conditions given in part a) above. Since $u(\theta)=T(\theta)-\theta x(p(\theta))$ the objective function can be rewritten as,

$$\int_{\bar{\theta}}^{\tilde{\theta}}\left\{\left[\int_{p(\theta)}^{\infty}x(s)\,ds-u(\theta)+\theta x(p(\theta))-p(\theta)x(p(\theta))\right]+\alpha u(\theta)\right\}\phi(\theta)\,d\theta$$

$$=\int_{\bar{\theta}}^{\tilde{\theta}}u(\theta)\phi(\theta)\,d\theta-\left[u(\theta)\Phi(\theta)\right]_{\bar{\theta}}^{\tilde{\theta}}-\int_{\bar{\theta}}^{\tilde{\theta}}u'(\theta)\Phi(\theta)\,d\theta$$

$$=-u(\tilde{\theta})+\int_{\bar{\theta}}^{\tilde{\theta}}x(p(\theta))\Phi(\theta)\,d\theta .$$

Substituting, we want to choose $\{p(\theta),u(\bar{\theta})\}$ to solve,

$$\begin{aligned}\text{Max}\ &\int_{\bar{\theta}}^{\tilde{\theta}}\left\{\left[\int_{p(\theta)}^{\infty}x(s)\,ds\right]-[p(\theta)-\theta]x(p(\theta))-(1-\alpha)x(p(\theta))\frac{\Phi(\theta)}{\phi(\theta)}\right\}\phi(\theta)\,d\theta-(1-\alpha)u(\bar{\theta})\\ \text{s.t.}\ &\text{(i) }u(\bar{\theta})\ge 0\quad\text{(which implies }u(\theta)\ge 0\text{ for all }\theta\text{)}\\ &\text{(ii) }p(\theta)\text{ is non-decreasing.}\end{aligned}$$

Start by setting $u(\bar{\theta})=0$, and let’s ignore constraint (ii). Taking the FOC w.r.t. $p(\theta)$, we get,

$$-x(p(\theta))+x(p(\theta))+(p(\theta)-\theta)x'(p(\theta))-(1-\alpha)x'(p(\theta))\frac{\Phi(\theta)}{\phi(\theta)}=0$$

rearranging and dividing by $x'(p(\theta))$ we get,

$$p(\theta)=\theta+(1-\alpha)\frac{\Phi(\theta)}{\phi(\theta)} .\qquad(*)$$

So, $\frac{\Phi(\theta)}{\phi(\theta)}$ nondecreasing and $(1-\alpha)>0$ implies that constraint (ii) is satisfied, and $(*)$ is the regulator’s optimal price rule. If $\alpha=1$ then we want $p(\theta)=\theta$. If, however, $\alpha>1$, then we have no solution: for any transfer function $t(\cdot)$, we can increase “welfare” by raising it to $t(\cdot)+\varepsilon$ for $\varepsilon>0$.

**23.F.7**　This question is analyzed in Dana-Spier (1994). Following the analysis in section 2 of the paper, one can derive the following “virtual welfare function” corresponding to a monopoly awarded to firm $i$ (see the paper for this definition):

$$W^i(\theta)=\frac{(1-c)^2}{8}+\lambda\left(\frac{(1-c)^2}{8}-\theta\right)-(\lambda-1)\frac{F(\theta_i)}{f(\theta_i)} ,\qquad\text{for }i=1,2$$

and the virtual welfare function associated with a duopoly is:

$$W^d(\theta)=\frac{2(1-c)^2}{9}+\lambda\left(\frac{2(1-c)^2}{9}-\theta_1-\theta_2\right)-(\lambda-1)\left[\frac{F(\theta_1)}{f(\theta_1)}-\frac{F(\theta_2)}{f(\theta_2)}\right] ,\qquad\text{for }i=1,2$$

The government awards a monopoly to firm $i$ if $W^i(\theta)=\text{Max}\{W^1(\theta),W^2(\theta),W^d(\theta)\}$, and a duopoly right if $W^d(\theta)=\text{Max}\{W^1(\theta),W^2(\theta),W^d(\theta)\}$.

**23.F.8**　For both $\theta_L$ and $\theta_H$, the buyer values the good more than the seller does. If $y(\theta)<1$ for some $\theta$, then increasing $y(\theta)$ to 1 gives the buyer more utility than the seller looses, and we can therefore increase the transfer $t(\theta)$ to (more than) compensate the seller for his loss so both agents are better off. Therefore, any ex post classically efficient social choice function must have $y_L=y_H=1$.

**23.F.9**　(a) We can rewrite (23.F.15) and (23.F.16) as follows:

$$t_H-t_L\ge 40(y_H-y_L)\qquad\text{(23.F.15)}$$

$$t_H-t_L\le 20(y_H-y_L)\qquad\text{(23.F.16)}$$

Both the above yield $20(y_H-y_L)\ge(t_H-t_L)\ge 40(y_H-y_L)$, which implies that $y_H\le y_L$, and $t_H\le t_L$.

　(b) ex post efficiency implies that $y_L=y_H=1$. This, with (23.F.13) imply that $t_H\ge 40$. This in turn, together with $t_H\le t_L$ (from (1) above) imply that $t_L\ge 40$. Using these conclusions, we could evaluate the expected utility of the buyer:

$$EU_2=.2(50-t_H)+.8(30-t_L)\le .2(50-40)+.8(30-40)\le-6$$

so that (23.F.14) is violated. Therefore, no feasible social choice function can be ex post efficient.

　(c) (23.F.16) together with $y_H\ge 0$ implies that:

$$t_L-20y_L\ge t_H-20y_H\ge t_H-40y_H .$$

**23.F.10**　The set of interim efficient social choice functions are those that solve (23.F.17) for some $\bar{u}_2\ge 0$ and $\bar{u}_{1H}$ (the change is that we no longer require $\bar{u}_{1H}\ge 0$). The logic leading to 23.F.19 and Figure 23.F.1 in the textbook is unchanged from the logic in the textbook. Now, however, because $\bar{u}_{1H}$ can take on negative values the set of $(y_H,t_H)$ pairs in interim incentive efficient social choice functions is the standard set in Figure 23.F.10 below:

![Figure 23.F.10](../images/chapter23/fig23F10-interim-efficient-set.png)

The boundary at $y_H=1$ comes from the feasibility requirement that $y_H\le 1$. Following, again, the same sort of logic as in the textbook (and of Figure 23.F.3 there), the set of $(y_H,t_H)$ in ex ante incentive efficient social choice functions is the heavily traced boundary at $y_H=1$ in figure 23.F.10 above. Thus, when trade is not voluntary for the seller, all ex ante incentive efficient social choice functions have trade occurring with probability one.

**23.AA.1**　Consider as a mechanism the following game where player 1 chooses rows, 2 chooses columns, and the mechanism chooses the resulting outcome in the matrix:

$$\begin{array}{cc|ccc} & & \multicolumn{3}{c}{\text{player }2}\\ & & \text{l} & \text{m} & \text{r}\\\hline & \text{U} & b & a & c\\ \text{player }1 & \text{C} & a & a & d\\ & \text{B} & c & d & e\end{array}$$

It is easy to check that if player 1’s type is $\theta_1'$ then U is his unique (weakly) dominant strategy, and when he is type $\theta_1''$ then C is his unique (weakly) dominant strategy. Similarly, if player 2’s type is $\theta_1'$ then l is her unique (weakly) dominant strategy, and when she is type $\theta_1''$ then m is her unique (weakly) dominant strategy.

**23.AA.2**　The answer to the first part is no. This follows from the fact that $\underline{\text{every}}$ possible valuation function arises from $\theta_i$ for all $i$, so that for all $\alpha\in\mathbb{R}$, and every $\theta_i$, there exists a $\theta_i'$ such that $v_i(k_n,\theta_i')=v_i(k_n,\theta_i)+\alpha$. Therefore, these two valuation functions, $v_i(k_n,\theta_i')$ and $v_i(k_n,\theta_i)$ not only rank the projects ordinally the same, but measure the differences in utility between projects identically. This implies that $k^*(\theta_i,\theta_{-i})=k^*(\theta_i',\theta_{-i})$, which in turn implies that $t_i(\theta_i,\theta_{-i})=t_i(\theta_i',\theta_{-i})$ so agent $i$ is indifferent between announcing $\theta_i$ or the shifted $\theta_i'$.

　　This is the only type of modification that would keep the agent indifferent, implying that the answer to the second art of the question is no. If the agent chooses to misrepresent, since the value of $k_0$ is “anchored” to zero, then any misrepresentation must involve changing the monetary values of the differences between some alternatives, which might change the decision of the optimal project, which in turn will change the utility of the deviant agent. therefore, truth-telling will be the unique (weakly) dominant strategy.

**23.BB.1**　(a) In the normal form game associated with the extensive form game described, agent 1 has three strategies, $\{$Ly,Lz,cy,cz$\}$ (where “$\alpha\beta$” means “announce $\alpha$, and if challenged choose $\beta$”) and agent 2 has two strategies: $\{$A,C$\}$ for “Accept” or “Reject”. The normal and extensive form games can be depicted as shown in the following figure:

![Figure 23.BB.1](../images/chapter23/fig23BB1-normal-and-extensive-form.png)

It is easy to check that (cz,A) and (L$\alpha$,C), $\alpha\in\{y,z\}$ are both Nash equilibria outcomes in the normal form game, and therefore, any strategy profile which supports these outcomes will be a Nash equilibrium.

　(b) Looking at the extensive form of the game and using backward induction for each type profile, it is easy to check that the only strategy profile which is a subgame perfect equilibrium is:

$$s_1(\theta_1,\theta_2)=\begin{cases}\text{Ly} & \text{if }\theta_1=\text{L}\\ \text{cz} & \text{if }\theta_1=\text{c}\end{cases}\qquad\qquad s_2(\theta_1,\theta_2)=\begin{cases}\text{C} & \text{if }\theta_1=\text{L}\\ \text{A} & \text{if }\theta_1=\text{c}\end{cases}\qquad\square$$

**23.BB.2**　Clearly, any equilibrium in dominant strategies is a Nash equilibrium, so the answer to the first part is “yes”. If the dominant strategy equilibrium is strict (i.e., not weakly dominant) then clearly we would have strong implementation. However, this is not the case if the dominant equilibrium is weak. Consider the following example:

　　Two agents, 1 and 2, with the following preferences:

$$\begin{array}{cccc}\underline{\tau_1(\theta_1')}&\underline{\tau_1(\theta_1'')}&\underline{\tau_2(\theta_2')}&\underline{\tau_2(\theta_2'')}\\\hline \text{a-b} & \text{b-c} & \text{a-b} & \text{b-c}\\ c & a & c & a\end{array}$$

and the social choice function (SCF) is $f(\theta_1',\theta_2')=a$, $f(\theta_1',\theta_2'')=c$, and $f(\theta_1'',\theta_2')=f(\theta_1'',\theta_2'')=b$. It is easy to check that this SCF is implementable in (weakly) dominant strategies. However, to see that it is not strongly Nash implementable, the following is a Nash equilibrium of the direct mechanism: agent 1 always announces himself to be a $\theta_1'$ type, and agent 2 always announces herself to be a $\theta_1''$ type. This is a NE that always implements outcome b, no matter the types, and therefore it does not implement $f(\cdot)$.

**23.BB.3**　$\underline{\text{Claim 1:}}$ Property (i) must be satisfied.

$\underline{\text{Proof:}}$ By Proposition 23.BB.1, if $f(\cdot)$ is Nash implementable the $f(\cdot)$ is monotonic. Let $\theta=(\theta_1,\theta_{-1})$ be such that $k^*(\theta)=1$, and let $\theta'=(\theta_1',\theta_{-1})$ satisfy $\theta_1'>\theta_1$, so monotonicity implies $k^*(\theta')=1$. Similarly, if $k^*(\theta)=0$, and $\theta'=(\theta_1',\theta_{-1})$ satisfies $\theta_1'\le\theta_1$, then $k^*(\theta')=0$. Now assume in negation that property (i) didn’t hold, e.g., w.l.o.g. assume that $\underline{\tau_1(\theta_1',\theta_{-1})}>\underline{\tau_1(\theta_1,\theta_{-1})}$. Then when agent 1’s type is $\theta_1'$, and all others’ are $\theta_{-1}$, then agent 1 would prefer to misrepresent and announce $\theta_1$ instead, contradicting that $f(\cdot)$ is Nash implementable. Therefore, we must have $\tau_1(\theta_1',\theta_{-1})=\tau_1(\theta_1,\theta_{-1})$.

$\underline{\text{Claim 2:}}$ Property (ii) need not be satisfied.

$\underline{\text{Proof:}}$ Consider a SCF that is implementable in Strong Nash equilibrium. By proposition 23.BB.1 such a SCF must satisfy monotonicity. This implies that if $k^*(\theta_1',\theta_{-1})=1$ and $k^*(\theta_1,\theta_{-1})=0$ then we must have that $\theta_1'>\theta_1$. However, this imposes no restrictions on the change in the vector of transfers from $(\tau_1(\theta_i,\theta_{-i}),\ldots,\tau_I(\theta_i,\theta_{-i}))$ to $(\tau_1(\theta_i',\theta_{-i}),\ldots,\tau_I(\theta_i',\theta_{-i}))$. Therefore, any change will be compatible with monotonicity, and we need only to satisfy incentive compatibility which can be satisfied in many ways.
