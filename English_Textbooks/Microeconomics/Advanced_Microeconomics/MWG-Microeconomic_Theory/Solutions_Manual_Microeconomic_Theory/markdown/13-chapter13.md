---
title: "Chapter 13 Solutions: Adverse Selection, Signaling, and Screening"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "343–363"
printed_pages: "13-1—13-21"
transcribed: "2026-12-03"
---

# Chapter 13　Adverse Selection, Signaling, and Screening

**13.B.1.**　The three functions are graphed in figure 13.B.1(a).  This graph also depicts the situation in figure 13.B.1 in the text.

![Figure 13.B.1(a)](../images/chapter13/fig13B1a-competitive-vs-pareto.png)

*Figure 13.B.1(a)*

![Figure 13.B.1(b)](../images/chapter13/fig13B1b-complete-market-failure.png)

*Figure 13.B.1(b)*

Figure 13.B.1(b) depicts the situation in figure 13.B.2 in the text.

Figure 13.B.1(c) depicts the situation in figure 13.B.3 in the text.

![Figure 13.B.1(c)](../images/chapter13/fig13B1c-multiple-equilibria.png)

*Figure 13.B.1(c)*

**13.B.2.**　If $w = \hat{\theta}$, only workers of type $\theta \le \hat{\theta}$ will accept the wage $w$ and work. But $E[\theta \mid \theta \le \hat{\theta}] < \hat{\theta} = w$, which implies that firms demand less worker than there are in supply. This implies that the market does not clear. If $w > \hat{\theta}$, only workers of type $\theta \le \theta^{\circ} > \hat{\theta}$, with $r(\theta^{\circ}) = w$, will accept the wage $w$ and work (since $r()$ is an increasing function). But $E[\theta \mid \theta \le \theta^{\circ}] < \theta^{\circ} = w$, which implies that firms demand less worker than there are in supply. This implies that the market does not clear. Thus, to obtain market clearing firms have to offer a wage $w < \hat{\theta}$, which implies that some workers of type $\theta < \hat{\theta}$ will not work, and there will be underemployment in the competitive equilibrium (in an equilibrium with perfect information all workers of type $\theta \le \hat{\theta}$ will work).

**13.B.3.**　(a) Suppose firms offer a wage $w$. All workers of type $\theta$, with $r(\theta) \le w$, will accept the wage and work. Suppose there exists a $\theta^{\circ}$ with $r(\theta^{\circ}) = w$. Then all workers of type $\theta \ge \theta^{\circ}$ will work, since $r(\theta) \le r(\theta^{\circ}) = w$ and $r()$ is decreasing. Thus, the more capable workers are the ones who will work at any given work.

(b) Firms can offer the wage $w = \bar{\theta}$, and since $r(\bar{\theta}) > \bar{\theta}$ no workers of type $\bar{\theta}$ will work. From part (a), no worker of any type will work. Therefore, the competitive equilibrium is Pareto efficient, i.e. nobody will work.

(c) If $w = \hat{\theta}$, only workers of type $\theta \ge \hat{\theta}$ will accept the wage $w$ and work. But $E[\theta \mid \theta \ge \hat{\theta}] > \hat{\theta} = w$, which implies that firms demand more workers than there are in supply, and the market will not clear. If $w < \hat{\theta}$, only workers of type $\theta \ge \theta^{\circ} > \hat{\theta}$, with $r(\theta^{\circ}) = w$, will accept the wage $w$ and work (since $r()$ is a decreasing function). But $E[\theta \mid \theta \ge \theta^{\circ}] > \theta^{\circ} = w$, which implies that firms demand more workers than there are in supply, and the market will not clear. Thus, to obtain market clearing, firms have to offer a wage $w > \hat{\theta}$, which implies that some workers of type $\theta < \hat{\theta}$ will accept the job, and there is over employment in the competitive equilibrium (in an equilibrium with perfect information only workers of type $\theta \ge \hat{\theta}$ will work).

**13.B.4.**　We can think of the true valuation of the good, $y$, as a state of nature $s \in S$ where $S$ is the set of all states of nature, and both agents 1 (say the seller) and 2 (say the buyer) have a common prior that is common knowledge. Let $H_i(s)$ be the set of states that agent $i$ believes is possible given the true state $s$ (this will depend on the signal observed). We can define the following two events:

$$T_1 \equiv \{\, s \in S \mid E[\,y \mid H_1(s)\cap T_2\,] \le p \,\}$$

$$T_2 \equiv \{\, s \in S \mid E[\,y \mid H_2(s)\cap T_1\,] \ge p \,\}$$

That is, $T_i$ is the event that agent $i$ will say "trade" given that he knows that event $H_i(s)$ has occurred, and that he believes agent $j$ will say "trade". Assume that there exists an equilibrium where both agents say "trade". Then, each agent $i$ knows that event $T_i$ occurred, and since this is an equilibrium then each agent $i$ believes with probability 1 that agent $j$ knows that event $T_j$ occurred. Therefore, each agent believes with probability 1 that event $T = T_1 \cap T_2$ occurred. The seller (1) then prefers to trade if and only if $E[y \mid T] \le p$, and the buyer (2) prefers to trade if and only if $E[y \mid T] \ge p$. Assuming a generic distribution of values both can hold with probability zero, therefore the set $T$ must occur with probability zero.

**13.B.5.**　(a)  When $r(\theta)=r$ for all $\theta$, and $E[\theta]\ge r>\underline{\theta}$, then the firms will make zero profits (a necessary condition for a competitive equilibrium) in two cases: Either $w^{*}=E[\theta]$ or $w^{*}=\underline{\theta}$.  In this case, if $w^{*}>E[\theta]$ then firms are losing money, while if $w^{*}\in[r,E(\theta))$ then $\theta^{*}=[\underline{\theta},\bar{\theta}]$ and firms make positive profits.  Finally if $w^{*}\in(\underline{\theta},r)$ then no one will accept employment, and together with the assumption that in this case firms believe that any worker who might accept employment is a $\underline{\theta}$ type worker, we must have the offered wage to be $\underline{\theta}$.

If, however, $\underline{\theta}\ge r$, then when $w^{*}=\underline{\theta}$ firms will make positive profits since all workers will work, and $E(\theta)>w^{*}$, so the only competitive equilibrium is $w^{*}=E(\theta)$.  On the other hand, if $r>E(\theta)$ then when $w^{*}=E(\theta)$ no worker will wish to be employed, and due to the assumption on firm beliefs, we must have $w^{*}=\underline{\theta}$.

(b) In the equilibrium with $w^{*}=E(\theta)$, both firms have zero profit, there is full employment, and all workers have a utility of $E(\theta)>r$. If, however, $w^{*}=\underline{\theta}$ then again both firms have zero profits but workers have a utility of only $r$, this is Pareto dominated by the full employment equilibrium.

(c) The analysis of SPNE is as in proposition 13.B.1 which applies (with straightforward modifications due to a constant $r(\cdot)$ function).  When $E(\theta)=r$, then both competitive equilibria are SPNE.  This follows because no firm can offer a wage $w\in[\underline{\theta},r]$ and make positive profits (because if $w<E(\theta)=r$ no worker will accept employment) and a wage $w>r$ will cause losses.

(d) Clearly, when $E(\theta)\ge r\ge\underline{\theta}$ and when $\underline{\theta}\ge r$ then the highest wage competitive equilibrium has full employment, and is therefore Pareto optimal.  For the case where $r>E(\theta)$ a simpler version of proposition 13.B.2 can be applied.

**13.B.6.**　For a similar analysis we refer to:

> Wilson, C. (1980) "The Nature of Equilibrium in Markets with Adverse Selection," *The Bell Journal of Economics*, 11:108–30.

**13.B.7.**　First assume there is a Pareto improving market intervention $(\tilde{w}_e,\tilde{w}_u)$ that reduces employment with respect to a competitive equilibrium with wage $w^{*}$.  Clearly, we cannot have $\tilde{w}_e<w^{*}$ since then those workers who are employed are worse off. Similarly we cannot have $\tilde{w}_u<0$.  Now assume that $\tilde{w}_e>w^{*}$ and $\tilde{w}_u>0$.  We can then reduce both $\tilde{w}_e$ and $\tilde{w}_u$ by $\varepsilon>0$ such that $\tilde{w}_e-\varepsilon>w^{*}$ and $\tilde{w}_u-\varepsilon>0$ will still hold, the same groups of agents will be employed/unemployed, and the government now has a surplus (it broke even with $(\tilde{w}_e,\tilde{w}_u)$ since it must have a balanced budget). The government can then distribute this surplus by raising only $\tilde{w}_u$, and this would still be a Pareto improvement relative to the competitive equilibrium. This can be done as long as $\tilde{w}_e>w^{*}$, and since it was employment reducing we must have $\tilde{w}_e-w^{*}<\tilde{w}_u-0$, implying that we can reduce both $\tilde{w}_e$ and $\tilde{w}_u$ until $\tilde{w}_e=w^{*}$. The result is a Pareto improving intervention of the form $(\hat{w}_e,\hat{w}_u)$ with $\hat{w}_e=w^{*}$ and $\hat{w}_u>0$.  The converse is trivial: if $(\hat{w}_e,\hat{w}_u)$ is a Pareto improving market intervention of the form $\hat{w}_e=w^{*}$ and $\hat{w}_u>0$, then we must have less employment since the marginal type $\theta^{*}$ who decided to work had $w^{*}=r(\theta^{*})$ and now can be unemployed and receive $r(\theta^{*})+\hat{w}_u>w^{*}$ so he will decide to be unemployed, and by continuity a positive mass of types will decide so as well.

Second, assume there is a Pareto improving market intervention $(\tilde{w}_e,\tilde{w}_u)$ that increases employment with respect to a competitive equilibrium with wage $w^{*}$.  Clearly, we cannot have $\tilde{w}_e<w^{*}$ since then those workers who are employed are worse off. Similarly we cannot have $\tilde{w}_u<0$.  Now assume that $\tilde{w}_e-\varepsilon>w^{*}$ and $\tilde{w}_u-\varepsilon>0$.  We can then reduce both $\tilde{w}_e$ and $\tilde{w}_u$ by $\varepsilon>0$ such that $\tilde{w}_e>w^{*}$ and $\tilde{w}_u>0$ will still hold, the same groups of agents will be employed/unemployed, and as before, the government can distribute the generated surplus by raising only $\tilde{w}_e$, and this would still be a Pareto improvement relative to the competitive equilibrium. This can be done as long as $\tilde{w}_u>0$, and since it was employment increasing we must have $\tilde{w}_e-w^{*}>\tilde{w}_u-0$, implying that we can reduce both $\tilde{w}_e$ and $\tilde{w}_u$ until $\tilde{w}_u=0$. The result is a Pareto improving intervention of the form $(\hat{w}_e,\hat{w}_u)$ with $\hat{w}_e>w^{*}$ and $\hat{w}_u=0$.  As before, the converse is trivial.

Finally, these facts give a simple proof of proposition 13.B.2. by contradiction: If there were a Pareto improving intervention, it must be either employment increasing or reducing.  Therefore, it must be of one of the two forms: (i) $(\hat{w}_e,\hat{w}_u)=(w^{*}+\delta,0)$, or (ii) $(\hat{w}_e,\hat{w}_u)=(w^{*},\varepsilon)$.  If it is of form (i), then a firm could have deviated, proposed $w^{*}+\delta/2$, and by the conditions given, would have made positive profits - a contradiction to $w^{*}$ being a SPNE. If it is of form (ii) then the government cannot balance its budget since $r(\cdot)$ is strictly increasing, therefore the best of the formerly employed types will choose to be unemployed, and by paying $w^{*}$ to the remaining employed workers the government must lose money, in addition to the unemployment benefit it is paying out, a contradiction to $(w^{*},\varepsilon)$ being a feasible intervention.

**13.B.8.**　Assume that we have a model similar to the one studied in section 13.B as displayed in figure 13.B.8 (let $r(\theta^{*})=w^{*}$).

![Figure 13.B.8](../images/chapter13/fig13B8-adverse-selection-equilibrium.png)

*Figure 13.B.8*

In our new model, since all workers of type $\theta\in[\theta^{*},\bar{\theta}]$ don't work, they get to consume the product $x$.  Since the government observes the level of consumption of $x$, and prior to intervention the economy is in a competitive equilibrium, the government is able to identify the type of all individuals for which $\theta>\theta^{*}$. (Because their consumption is a function of $\theta$, $x(\theta)$, which is known to the government, and $x(\theta)$ is invertible because it is increasing.)

In the competitive equilibrium of the model of section 13.B., firms break even, and workers' payoffs are:

- if $\theta\le\theta^{*}$,  $u(\theta)=w^{*}$

- if $\theta>\theta^{*}$,  $u(\theta)=r(\theta)$

Consider the following scheme:  suppose the government offers a worker of type $\theta>\theta^{*}$ [which has been identified] wage of $r(\theta)+\varepsilon$, where $\varepsilon$ is small enough so that $r(\theta)+\varepsilon<\theta$ for all $\theta\in(\theta^{*},\bar{\theta}]$.  All of these workers will accept this offer, and improve their payoff by $\varepsilon$.  At the same time, $r(\theta)+\varepsilon<\theta$ for all $\theta>\theta^{*}$, and the firm makes positive profits out of hiring these highly skilled workers.  These profits are equal to:

$$\Pi^{*}=\int_{\theta^{*}}^{\bar{\theta}}[\theta-r(\theta)-\varepsilon]\,f(\theta)\,d\theta$$

Since the firm was breaking even with wage $w^{*}$ for workers with $\theta<\theta^{*}$, we must have:

$$\int_{\underline{\theta}}^{\theta^{*}}\theta\,f(\theta)\,d\theta=w^{*}\Pr(\theta\le\theta^{*}).$$

If the firm raises the wages of all workers with $\theta<\theta^{*}$ by $d$ (to $w^{*}+d$), it will incur a loss of:

$$\int_{\underline{\theta}}^{\theta^{*}}d\,f(\theta)\,d\theta=d\Pr(\theta\le\theta^{*})$$

If $d<\frac{\Pi^{*}}{2\cdot\Pr(\theta\le\theta^{*})}$, this loss will be smaller than the gain from the highly skilled workers because:

$$d\Pr(\theta\le\theta^{*})<\frac{\Pi^{*}}{2\cdot\Pr(\theta\le\theta^{*})}\cdot\Pr(\theta\le\theta^{*})=\Pi^{*}/2<\Pi^{*}$$

Thus, the firm is now making positive profits, thereby having raised its utility level.  All workers of type $\theta\le\theta^{*}$ have also raised their utility level (from $w^{*}$ to $w^{*}+d$).  Additionally, all workers of type $\theta\ge\theta^{*}$ have raised their utility level from $r(\theta)$ to $r(\theta)+\varepsilon$.  Thus, this change is Pareto improving.

**13.B.9.**　In the model described there are three candidates for a highest wage competitive equilibrium (recall firms should get zero profits):

**Case 1:**  $w^{*}=\theta_H$ and only high types are employed.  This implies that we must have $\theta_H<r(\theta_L)$ or else low types would ask for employment and firms would lose money. (This case is fully Pareto optimal.)

**Case 2:**  $w^{*}<\mathrm{Min}(\,r(\theta_H)\,,\,r(\theta_L)\,)$ and no one is employed.  This implies that $r(\theta_H)\ge r(\theta_L)$, since if $r(\theta_H)<r(\theta_L)$ were the case, a firm who would deviate to $w=r(\theta_H)$ would make positive profits and this would not be an equilibrium.

**Case 3:**  $w^{*}=\lambda\theta_H+(1-\lambda)\theta_L$ and both types are employed.  This implies that both $r(\theta_H)\le w^{*}$ and $r(\theta_L)\le w^{*}$.

Consider case 3 which is not fully Pareto optimal (only the high type should be employed) and assume that $r(\theta_H)<r(\theta_L)<w^{*}$.  Let $w_u=\varepsilon$ be the unemployment benefit where $\varepsilon<\mathrm{Min}(\,r(\theta_L)-r(\theta_H)\,,\,\theta_H-r(\theta_H)\,)$, and let $w^{*}$ remain the employment wage.  Only low types will choose not to work, the government will lose $(1-\lambda)\varepsilon$ and gain $(1-\lambda)(w^{*}-\theta_L)$ due to the low types relocation, and for small enough $\varepsilon$ this is beneficial and yield a Pareto improvement.

Turning back to Exercise 13.B.7, we can say that a competitive equilibrium involving full employment is constrained Pareto optimal, if there is no employment reducing, Pareto improving intervention of the form $(w^{*},\varepsilon)$. □

**13.B.10.**　As in proposition 13.B.2, we still have that for all $(w_e,w_u)$, the set of workers accepting employment is of the form $[\hat{\theta},\hat{\theta}]$.  This follows since $r(\cdot)$ is still an increasing function.  Therefore, the details of the proof in the textbook go through.

**13.C.1.**　Suppose some workers, whose types do not equal to $\underline{\theta}$, do not submit to the test.  Call the worker with the highest type that did not submit to the test $\theta^{*}>\underline{\theta}$.  Firms will now offer all the workers that did not submit to the test a wage justified for the mean worker that did not submit to the test, i.e. they will offer a wage equal to the expected value of $\theta$ for workers that did not submit to the test.  This expected value will be lower than the type of worker $\theta^{*}$, while if worker $\theta^{*}$ submits to the test he will receive a wage of $\theta^{*}$ which is higher than the wage he would receive if he would not submit to the test.  Therefore all workers (except for the lowest type worker) submit to the test in the unique SPNE of this game.  It follows that firms offer no more than $\underline{\theta}$ to workers who do not submit to the test (they loose money otherwise).

**13.C.2.**　For simplicity, assume $\mu=1$ (this does not change the qualitative results).  The competitive equilibrium with perfect information is given in the following Claim:

**Claim 1:**  At the competitive equilibrium with perfect information, type $\theta_H$ (resp. $\theta_L$) gets education level $e_H^{*}$ (resp. $e_L^{*}$), where $\frac{dc}{de}(e_H^{*},\theta_H)=\theta_H$. (resp. $\frac{dc}{de}(e_L^{*},\theta_L)=\theta_L$).  The wage for $\theta_H$ (resp. $\theta_L$) is given by $w_H^{*}=\theta_H+\theta_H e_H^{*}$ (resp. $w_L^{*}=\theta_L+\theta_L e_L^{*}$).

**Proof of Claim 1:**  If a worker of quality $\theta$ gets education level $e$, then his marginal productivity is $\theta+\theta e$, and his wage will be equal to $\theta+\theta e$, since firms are competitive.  Workers of type $\theta$ will thus choose their level of education to maximize their utility, given this wage level:

$$\max_{e}\; w-c(e,\theta)=\theta+\theta e-c(e,\theta)$$

**Remark:**  The competitive equilibrium with perfect information is Pareto efficient.

As you may expect, both the separating equilibrium and the pooling equilibrium look similar as in the original model in which education does not affect productivity.  That is:

- the equilibrium contracts provide the firms with zero profits.

- the low productivity type will obtain the optimal level of education in a separating equilibrium.

The good news is that the high productivity type may also obtain the optimal level of education, i.e the above competitive equilibrium with perfect information may emerge as a separating equilibrium. In Figure 13.C.2(a) the competitive equilibrium with perfect information is sustained as a separating equilibrium:

![Figure 13.C.2(a)](../images/chapter13/fig13C2a-separating-perfect-info.png)

*Figure 13.C.2(a)*

In Figure 13.C.2(b) below, the outcome of the competitive equilibrium cannot be attained as an equilibrium with imperfect information.  Type $\theta_L$ would like to pretend to be of type $\theta_H$, if he is offered $(e_L^{*},\theta_L+\theta_L e_L^{*})$ and $(e_H^{*},\theta_H+\theta_H e_H^{*})$.  Thus, the incentive constraint for the low productivity type is not satisfied.

![Figure 13.C.2(b)](../images/chapter13/fig13C2b-imperfect-not-attained.png)

*Figure 13.C.2(b)*

With a similar argument as in the text we can show:

**Claim 2:**  The separating equilibrium of this model is as follows:

$(e_L^{*},\theta_L+\theta_L e_L^{*})$ and $(e_H^{*},\theta_H+\theta_H e_H^{*})$, with $e_H^{*}\in[e',e'']$.  This equilibrium is depicted in Figure 13.C.2(c).

![Figure 13.C.2(c)](../images/chapter13/fig13C2c-separating-range.png)

*Figure 13.C.2(c)*

**Claim 3:**  The pooling equilibrium of this model is as follows:

$(e^{*},(1-\lambda)(\theta_L+\theta_L e^{*})+\lambda(\theta_H+\theta_H e^{*}))$, with $e^{*}\in[0,e']$.  This equilibrium is depicted in Figure 13.C.2(c).

![Figure 13.C.2(d)](../images/chapter13/fig13C2d-pooling-breakeven.png)

*Figure 13.C.2(d)*

**13.C.3.**　We basically need to find an example that demonstrates the situation in Figure 13.C.11 in the textbook.  Let the probability of a high type be $\lambda=\frac{5}{6}$, let $\theta_H=4$ and $\theta_L=0$, and let the utility functions of both types be:

$$u_L(w_L,e_L)=w_L-e_L\,,\quad\text{and}\quad u_H(w_H,e_H)=\begin{cases}w_E-\frac{e}{10}, & \text{for } e\le\frac{1}{2}\\ w_E-e+\frac{9}{20}, & \text{for } e\ge\frac{1}{2}\end{cases}$$

The separating equilibrium is $(w_L,e_L)=(0,0)$, and $(w_H,e_H)=(4,1)$, and the utilities of both types are $u_L(w_L,e_L)=0$, and $u_H(w_H,e_H)=3.45$.  This equilibrium is depicted in Figure 13.C.3(a) on the next page.

Notice the linear line between the points $(w,e)=(3\frac{1}{3},0)$ and $(w,e)=(4,1)$.  As we move the wage of the L type up from 0, his indifference curve will shift up.  In order to make zero profits we must give the H type a wage equal to the wage determined by the intersection between the L type's new indifference curve and the linear line described above (this is easily shown algebraically and depends on the values of $\lambda$, $\theta_H$ and $\theta_L$).  Therefore, to give an example as required we must have the H type's indifference curve through the separating equilibrium point first go down below this linear line, and then cut it and reach the w-axis above this linear line.  This is how such an example can be generated.  A central authority who will offer $(w_L,e_L)=(0.5,0)$, and $(w_H,e_H)=(3.9,0.88)$, will maintain zero profits since $\frac{5}{6}\cdot 3.9+\frac{1}{6}\cdot 0.5=3\frac{1}{3}=E(\theta)$, and the utilities of both types are $u_L(w_L,e_L)=0.5$, and $u_H(w_H,e_H)=3.47$.  Note that since $E(\theta)=3\frac{1}{3}<3.45=u_H(4,1)$, we would not get a Pareto improvement by banning the signal since the H type would be worse off.

![Figure 13.C.3(a)](../images/chapter13/fig13C3a-example-separating-equilibrium.png)

*Figure 13.C.3(a)*

![Figure 13.C.3(b)](../images/chapter13/fig13C3b-example-zero-profit-allocation.png)

*Figure 13.C.3(b)*

**13.C.4.**　[First Printing Errata: the question should end with "Derive the (nuique) separating perfect Bayesian equilibrium."]

The firms will offer a wage $w(e)$ as a function of the observed level of education.  Given a wage schedule $w(\cdot)$, an agent of type $\theta^{*}$ chooses $e$ to maximize his utility $w(e)-e^{2}/\theta^{*}$, and the FOC is: $w'(e^{*})=\frac{2e^{*}}{\theta^{*}}$.  Since the firms are competitive we must have zero profits, $w(e^{*})=\theta^{*}$, in equilibrium.  Combining this with the FOC gives us the differential equation: $w(e^{*})\cdot w'(e^{*})=2e^{*}$, which implies that $w(e)=\sqrt{2}\cdot e$.  This wage function, together with each type choosing $e$ that satisfies the FOC above, that is, $e(\theta)=\theta/\sqrt{2}$, is the unique separating PBE.

There also exist many (in fact, a continuum of) pooling equilibria $(w^{*},e^{*})$ of the form: $w^{*}=E(\theta)$, and $e\in[0,\hat{e}]$, where $\hat{e}$ is calculated by equating: $u(w^{*},e\mid\underline{\theta})=u(\underline{\theta},0\mid\underline{\theta})$.

**13.C.5.**　(a) The consumer will buy the product if the expected value of the product is higher than the price, i.e., if $\lambda v_H+(1-\lambda)v_L\ge p$.

(b) Suppose there exists a separating equilibrium in which the high quality producers spends $A$ on advertising and only the high quality product will be bought (in a separating equilibrium consumers know the quality of a product, so low quality products will not be bought since $p>v_L$).  This implies that the low quality producer makes no profit and the high quality producer makes a non-negative profit, $\Pi_H=p-c_H-A\ge 0$.

However, a low quality producer can make a positive profit buy spending $A$ on advertising, since the consumer will then mistake him for a high quality producer and buy the good from him.  The low quality producer's profit will equal $\Pi_L=p-c_L-A>p-c_H-A\ge 0$.  Therefore, no separating equilibrium can exist.

**13.C.6.**　[Missing text: the statement of 13.C.6 and the opening of part (a) do not appear in this manual — p. 13-14 ends with 13.C.5 and p. 13-15 begins mid-sentence; transcription begins here.]  (Note, that the banks will not be compensated for the risk that they assume since they are risk-neutral): $\lambda(p_G R+(1-p_G)0)+(1-\lambda)(p_B R+(1-p_B)0)=1+r$, or, $R=(1+r)/(\lambda p_G+(1-\lambda)p_B)$.

An entrepreneur of type $i$ will pursue a project if: $(p_i(\Pi-R)+(1-p_i)0)\ge 0$ for $i\in\{G,B\}$, or if $\Pi\ge (1+r)/(\lambda p_G+(1-\lambda)p_B)$.  Since, by assumption $\Pi\ge (1+r)/p_G$ and $\Pi\le (1+r)/p_B$, the entrepreneurs will pursue a project if $\lambda$ is large enough.  In other words, if the fraction of good projects ($\lambda$) is large enough, then the banks will set a lower interest rate ($R$) and thus, the entrepreneurs will undertake the project, i.e. $\Pi\ge R=(1+r)/(\lambda p_G+(1-\lambda)p_B)$.

(b)  (i) The entrepreneur's expected payoff from a project of type $i\in\{G,B\}$ is: $p_i[\Pi-(1-x)R]+(1-p_i)0-(1+\rho)x=p_i(\Pi-R)-x[(1+\rho)-p_i R]$.

(ii) In a separating equilibrium the banks will know the type of the project.  Thus, the banks will offer an entrepreneur that pursues a good project an interest rate of $R=(1+r)/p_G\le\Pi$ and an entrepreneur that pursues a bad project an interest rate of $R=(1+r)/p_B\ge\Pi$.  Therefore, in a separating equilibrium no bad projects will be pursued.

Therefore, the minimum level of $x$, that allows the entrepreneur with the good project to signal his type, has to give an entrepreneur with a bad project a negative expected payoff if he contributes this level $x$ of internal funds and obtains financing from the bank at an interest rate of $R=(1+r)/p_G$.  That is, $p_B(\Pi-R)-x((1+\rho)-p_B R)=0$.  Substituting in the equilibrium level of $R$ we get: $p_B[\Pi-(1+r)/p_G]-x[(1+\rho)-p_B(1+r)/p_G]=0$, or,

$$x=\frac{\Pi-(1+r)/p_G}{(1+\rho)/p_B-(1+r)/p_G}<1.$$

It follows that as $p_G$ increases and $r$ decreases, $x$ increases.  As $\Pi$ or $p_B$ increase, $x$ increases.  Since an entrepreneur with a bad project will obtain a zero expected payoff by pursuing the project, an entrepreneur with a good project will obtain a positive payoff.

The separating equilibrium is then: Entrepreneurs with bad projects will contribute $x=0$ and accept a bank's offer if $R\le\Pi$.  Entrepreneurs with good projects will contribute $x=[(\Pi-(1+r)/p_G)]/[(1+\rho)/p_B-(1+r)/p_G]$ and accept a bank's offer if $R\le(1+r)/p_G$.  The banks will offer an interest rate of $R=(1+r)/p_B$ if the entrepreneur contribute $x=0$ and $R=(1+r)/p_G$ if he contributed $x=[(\Pi-(1+r)/p_G)]/[(1+\rho)/p_B-(1+r)/p_G]$.

(iii) The entrepreneurs with the bad project will not be better off, and may be worse off in the separating equilibrium of part (ii).  For large enough $\lambda$, all projects will be financed in the equilibrium of part (i) and the entrepreneurs with the bad project will make a strictly positive expected profit.  In the separating equilibrium of part (ii), however, entrepreneurs with bad projects will always obtain a payoff of zero.  For small $\lambda$, entrepreneurs with bad projects will obtain a payoff of zero in both equilibria.

For small $\lambda$, entrepreneurs with good projects will be better off in the separating equilibrium, since they obtain a positive payoff in the separating equilibrium and a zero payoff in the equilibrium of part (i) (since the projects will not be financed).

As $\lambda$ becomes larger, projects will also be funded in the equilibrium of part (i).  Now, the entrepreneur will have to pay a higher interest rate $R$ on the bank loan in the equilibrium of part (i).  In the separating equilibrium, however, the entrepreneur has to contribute his own funds, which is costly to him since he is liquidity constraint.  Thus as $\lambda$ becomes large enough, the entrepreneur will be better of in the equilibrium of part (i).

**13.D.1.**　This is the screening analog of the signaling model of Exercise 13.C.2.  The competitive equilibrium with perfect information is given in the following Claim:

**Claim 1:**  At the competitive equilibrium with perfect information, type $\theta_H$ (resp. $\theta_L$) has a task level of $t_H^{*}$ (resp. $t_L^{*}$), where $\frac{\partial c}{\partial t}(t_H^{*},\theta_H)=\theta_H$ (resp. $\frac{\partial c}{\partial t}(t_L^{*},\theta_L)=\theta_L$).  The wage for $\theta_H$ (resp. $\theta_L$) is given by $w_H^{*}=\theta_H+\theta_H t_H^{*}$ (resp. $w_L^{*}=\theta_L+\theta_L t_L^{*}$).

**Proof of Claim 1:**  A worker of quality $\theta$ performing a task level of $t$, produces $\theta+\theta t$, and his wage will be equal to $\theta+\theta t$, since firms are competitive.  Workers of type $\theta$ will thus choose their task level to maximize their utility, given this wage level: $\max w-c(t,\theta)=\theta+\theta t-c(t,\theta)$, and the FOC is: $\frac{\partial c}{\partial t}(t^{*},\theta)=\theta$.  Q.E.D.

**Remark:**  The competitive equilibrium with perfect information is Pareto efficient.

As one may expect, the equilibrium looks similar as in the original model in which the task level is unproductive.  That is:

- the equilibrium contracts provide the firms with zero profits.

- there exists no pooling equilibrium

- the low productivity type will provide the optimal task level in a separating equilibrium.

The good news is that the high productivity type may also obtain the optimal task level, i.e the above competitive equilibrium with perfect information may emerge as a separating equilibrium.  In Figure 13.D.1(a), the competitive equilibrium with perfect information is sustained as a separating equilibrium:

![Figure 13.D.1(a)](../images/chapter13/fig13D1a-perfect-info-separating.png)

*Figure 13.D.1(a)*

In Figure 13.D.1(b), the outcome of the competitive equilibrium cannot be attained as an equilibrium with imperfect information:

![Figure 13.D.1(b)](../images/chapter13/fig13D1b-imperfect-info-not-attained.png)

*Figure 13.D.1(b)*

Type $\theta_L$ would like to pretend to be of type $\theta_H$, if he is offered $(t_L^{*},\theta_L+\theta_L t_L^{*})$ and $(t_H^{*},\theta_H+\theta_H t_H^{*})$.  Thus, the incentive constraint for the low productivity type is not satisfied.

By a similar argument as in the tex* we can show:

**Claim 2:**  The separating equilibrium of this model exists and is as follows:

- $(e_L^{*},\theta_L+\theta_L e_L^{*})$ and $(e_H^{*},\theta_H+\theta_H e_H^{*})$,

- the indifference curve of the high productivity type is above the pooling break-even line.

- no cross-subsidizing contract, that will be accepted by both types, exists that gives a firm a positive profit.

This equilibrium is shown in Figure 13.D.1(c):

![Figure 13.D.1(c)](../images/chapter13/fig13D1c-separating-equilibrium.png)

*Figure 13.D.1(c)*

**Claim 4:**  No equilibrium exists in the following case: The indifference curve of the high productivity type is at some points below the pooling break-even line.  This equilibrium is shown in Figure 13.D.1(d):

![Figure 13.D.1(d)](../images/chapter13/fig13D1d-no-equilibrium.png)

*Figure 13.D.1(d)*

**13.D.2.**　(a) Once $M$ and $R$ are given, the wealth levels of an insured individual in the two states, denoted by $(w_1,w_2)$, are given by:

$$(w_1,w_2)=(W-M,\ W-L-M+R).$$

Therefore, we can think of the insurance contract as specifying the wealth levels $(w_1,w_2)$ in the two states.  The premium $M$ and the repayment $R$ can be obtained by the following equations: $M=W-w_1$ and $R=w_2+L-w_1$.

(b) This game is analogous to the screening game studied in this chapter.  Therefore there exists no pooling equilibrium, and the existence of a separating equilibrium is not always assured.  If there exists a separating equilibrium, then the high risk types are completely insured, i.e. $w_1^{H}=w_2^{H}$.  The low risk types will not be completely insured, in fact $w_1^{L}>w_2^{L}$.

For a proof of these results, we refer to the original paper by Rothschild, M. and Stiglitz, J.(1977) "Equilibrium in Competitive Insurance Markets with Adverse Selection," QJE, p. 629 - 649 and to Laffont (1989) *The Economics of Uncertainty and Information,* MIT press, Chapter 8.

**13.D.3.**　(a) Assume for simplicity that $\mu=1$, which does not change the qualitative results.  The high (respectively, low) type workers output is $\theta_H(1+T)$ (respectively, $\theta_L(1+T)$).  A firm can now deduce from the observed output level the worker's type.  Therefore, any firm will propose the following contract:

- $\theta_H(1+T)$ if observed output is $\theta_H(1+T)$

- $\theta_L(1+T)$ if observed output is $\theta_L(1+T)$.

If $\theta_L(1+T)\ge c$, both types will accept the offer and work.

If $\theta_H(1+T)\ge c>\theta_L(1+T)$, then only high type worker will accept the contract.

If $c>\theta_H(1+T)$, none of the workers will accept the offer.

(b) Denote by $(w_G,w_B)$ the contract offered by a firm, in which it pays $w_G$ ($w_B$) if the output realization is good (bad).  The firm chooses its contract,

(c) The problem only differs in respect to which workers will accept the offer given in part b):

A worker of high type accepts, if $p_H u(w_G)+(1-p_H)u(w_B)\ge u(c)$.

A worker of low type accepts, if $p_L u(w_G)+(1-p_L)u(w_B)\ge u(c)$.

**13.D.4.**　It can be shown that under conditions (i) and (ii), Proposition 13.D.2 still remains true.  However, with these added conditions The model differs from the model of section 13.D. with respect to the existence of equilibria.  In this model the existence of an equilibrium is guaranteed if no firm can offer a pooling contract, that attracts both types of workers, and makes a positive profit.  Thus, the existence of an equilibrium is guaranteed in Figure 13.D.7(a) in the textbook.  In Figure 13.D.7(b), however, there exists no equilibrium, as is the case for the original model.  The difference for this model is for the situation displayed in Figure 13.D.8 of the textbook.  Contrary to the model discussed in the text, firms cannot offer multiple contracts and thus cannot cross-subsidize between the workers, and an equilibrium will exist.

**13.AA.1.**　An example appears in Section V of:

Cho, I-K., and D.M. Kreps (1987) "Signaling Games and Stable Equilibria," QJE, 102:179-221.

In their paper, Cho and Kreps use the notion of "Riley outcome" to refer to the textbook notion of "best separating equilibrium".  The example itself appears under the sub-title "Case B: More than two types," on pages 212-13.
