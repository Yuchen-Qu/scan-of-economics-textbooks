---
title: "Chapter 14 Solutions: The Principal-Agent Problem"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "364–386"
printed_pages: "14-1—14-23"
transcribed: "2026-12-03"
---

# Chapter 14　The Principal-Agent Problem

**14.B.1.**　The answer is yes, and the argument is supplied in footnote 8, immediately after Lemma 14.B.1 in the textbook.

**14.B.2.**　Now, the program cannot be split into a minimization program and afterward a maximization program since the principal is risk averse over $\pi-w(\pi)$.  Therefore, letting $u(\cdot)$ denote the principal's utility function, the program becomes:

$$\max_{w(\pi)}\int u\bigl(\pi-w(\pi)\bigr)f(\pi\mid e_H)\,d\pi$$

$$\text{s.t.}\quad \text{(i)}\ \ \bar u-\int v(w(\pi))f(\pi\mid e_H)\,d\pi+g(e_H)\le 0$$

$$\text{(ii)}\ \ \int v(w(\pi))f(\pi\mid e_L)\,d\pi-\int v(w(\pi))f(\pi\mid e_H)\,d\pi+g(e_H)+g(e_L)\le 0$$

where constraint (i) is the participation constraint and (ii) is the incentive constraint (assuming that $e_H$ is the desirable action).  Letting $\gamma$ and $\mu$ be the Kuhn-Tucker multipliers for (i), and (ii) respectively, the Kuhn-Tucker FOC is:

$$-u'(\pi-w(\pi))f(\pi\mid e_H)+\gamma v'(w(\pi))f(\pi\mid e_H)-\mu[f(\pi\mid e_L)-f(\pi\mid e_H)]v'(w(\pi))=0$$

which in turn yields:

$$\frac{u'(\pi-w(\pi))}{v'(w(\pi))}=\gamma+\mu\left[1-\frac{f(\pi\mid e_L)}{f(\pi\mid e_H)}\right].$$

Note that in this case the incentive constraint may not bind, i.e., we may have $\mu=0$.  The reason is that due to optimal risk sharing it may be optimal for the agent to have enough risk such that (ii) does not bind.

**14.B.3.**　[First Printing Errata: part (c) should end with "What effect do changes in $\phi$ and $\sigma^2$ have?"]

(a)  Direct calculation gives:

$$ \begin{aligned} Eu(w(\pi),e) &= \mathrm{E}[\alpha+\beta\pi\mid e]-\phi\,\mathrm{VAR}[\alpha+\beta\pi\mid e]-g(e) \\ &= \alpha+\beta\mathrm{E}[\pi\mid e]-\phi\beta^{2}\mathrm{VAR}[\pi\mid e]-g(e) \\ &= \alpha+\beta e-\phi\beta^{2}\sigma^{2}-g(e). \end{aligned} $$

(b)  Optimal risk sharing will result in a fixed wage for the agent, and maximizing the principal's profits ensures that this wage will exactly compensate the agent for his effort.  Therefore, the first-best contract with observable (and verifiable) effort is the solution to:

$$\max_{e}\ \ \mathrm{E}[\pi\mid e]-g(e)\ ,$$

and the FOC (which is necessary and sufficient) gives $g'(e^*)=1$, which gives us the optimal effort level $e^*$, and  $w=g(e^*)$ is the wage.

(c)  As in section 14.B of the textbook, the principal's problem can be divided into two steps.  First, for a given effort level $e'$, the optimal individually rational and incentive compatible compensation scheme (using the result from part (a) above) is given by:

$$\min_{\alpha,\beta}\ \ \alpha+\beta e'$$

$$\text{s.t.}\quad \text{(i)}\ \ \alpha+\beta e'-\phi\beta^{2}\sigma^{2}-g(e')\ge 0$$

$$\text{(ii)}\ \ \alpha+\beta e'-\phi\beta^{2}\sigma^{2}-g(e')\ge\alpha+\beta e-\phi\beta^{2}\sigma^{2}-g(e)\quad\forall e\neq e'$$

The incentive constraint (ii) implies that given $e'$, $\beta e-g(e)$ should reach a maximum at $e'$.  The condition of the question allow us to replace (ii) with the FOC: $g'(e')=\beta$, which uniquely determines $\beta$ given $e'$.  We also know that (i) will bind, so $\beta=g'(e')$ implies: $\alpha=g(e')+\phi g'(e')^{2}\sigma^{2}-g'(e')e'$.  We can now find the optimal compensation scheme by solving:

$$\max_{e}\ \ \mathrm{E}[\pi\mid e]-\mathrm{E}[g(e)+\phi g'(e)^{2}\sigma^{2}-g'(e)e+g'(e)\pi\mid e]\ ,$$

which reduces to:

$$\max_{e}\ \ e-g(e)-\phi g'(e)^{2}\sigma^{2}.$$

Given the conditions of the question, this is a concave program, so the FOC which is necessary and sufficient yields: $1-g'(e)-2\phi\sigma^{2}g'(e)g''(e)=0$,

which gives us: $g'(e)=\dfrac{1}{1+2\phi\sigma^{2}g'(e)}$.   This implies that $0<\beta<1$, which is "economically" reasonable because the incentives are not fully aligned with profits due to optimal risk sharing.  As $\phi$ increases, the agent is more averse to risk (through variance) and therefore $\beta$ will be lower, i.e., lower incentives.  The same happens as $\sigma^{2}$ increases.

**14.B.4.**　[First Printing Errata: in the hint of part (b) it should read "v$_L$ and v$_H$" and not "v$_1$ and v$_2$"]

(a)  Let $p_i\equiv f(\pi_H\mid e_i)$ so that $p_1=\frac{2}{3}$, $p_2=\frac{1}{2}$, and $p_3=\frac{1}{3}$.  When effort is observable, the principal will pay exactly $g(e)$ for effort level $e$, so that:

$$\pi(e_1)=\tfrac{2}{3}\cdot 10+\tfrac{1}{3}\cdot 0-\tfrac{25}{9}>3\ ,$$

$$\pi(e_2)=\tfrac{1}{2}\cdot 10+\tfrac{1}{2}\cdot 0-\tfrac{64}{25}<3\ ,$$

$$\pi(e_3)=\tfrac{1}{3}\cdot 10+\tfrac{2}{3}\cdot 0-\tfrac{16}{9}<2\ ,$$

and therefore $e_1$ is optimal with a wage of $w=\frac{25}{9}$.

(b)  Let a contract specify a pair $(v_H,v_L)$ where $v_k\equiv v(w_k)$.  For $e_2$ to be implementable, three conditions must hold:

$$\text{(i)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-\tfrac{8}{5}\ge 0\ ,$$

$$\text{(ii)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-\tfrac{8}{5}\ge\tfrac{2}{3}\cdot v_H+\tfrac{1}{3}\cdot v_L-\tfrac{5}{3}\ ,$$

[Missing text: condition (iii) is not printed at the foot of page 13-20; the text resumes on 13-21 with "calculations show that (ii) implies … and (iii) implies …", and (iii) itself appears only in rewritten form below.]

calculations show that (ii) implies $v_H\le\tfrac{2}{5}+v_L$, and (iii) implies $v_H\ge\tfrac{8}{5}+v_L$, and clearly both cannot be satisfied simultaneously.  For $e_2$ to be implementable we must have both (ii) and (ii) satisfied.  Rewriting both:

$$\text{(ii)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-g(e_2)\ge\tfrac{2}{3}\cdot v_H+\tfrac{1}{3}\cdot v_L-\tfrac{5}{3}\ ,$$

$$\text{(iii)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-g(e_2)\ge\tfrac{1}{3}\cdot v_H+\tfrac{2}{3}\cdot v_L-\tfrac{4}{3}\ ,$$

or,

$$\text{(ii)}\ \ 10-6\cdot g(e_2)+v_L\ge v_H\ ,$$

$$\text{(iii)}\ \ 6\cdot g(e_2)-8+v_L\le v_H\ .$$

Both can be satisfied if and only if $g(e_2)\le\frac{3}{2}$.

(c)　[First printing errata: the end of this part of the question should read: "What effects do changes in $\phi$ and $\sigma^2$ have?"]

We established in (b) above that $e_2$ cannot be implemented.  To implement $e_3$ we get the first best contract by paying $w=106/9$, and the principal's expected profit is:

$$\pi(e_3)=\tfrac{1}{3}\cdot 10+\tfrac{2}{3}\cdot 0-\tfrac{16}{9}=\tfrac{14}{9}\ .$$

To implement $e_1$ we must have both individual rationality and incentive constraints satisfied.  Consider the individual rationality constraint, and the incentive constraint with respect to $e_3$:

$$\text{(i)}\ \ \tfrac{2}{3}\cdot v_H+\tfrac{1}{3}\cdot v_L-\tfrac{5}{3}=0\ ,$$

$$\text{(ii)}\ \ \tfrac{2}{3}\cdot v_H+\tfrac{1}{3}\cdot v_L-\tfrac{5}{3}=\tfrac{1}{3}\cdot v_H+\tfrac{2}{3}\cdot v_L-\tfrac{4}{3}\ ,$$

which together give: $(v_H,v_L)=(2,1)$, or in terms of wages:$(w_H,w_L)=(4,1)$.

It is easy to check that incentives with respect to $e_2$ are satisfied.  The principal's expected profit is:

$$\pi(e_1)=\tfrac{2}{3}\cdot 10+\tfrac{1}{3}\cdot 0-\tfrac{2}{3}\cdot 4-\tfrac{1}{3}\cdot 1=\tfrac{33}{9}\ ,$$

and therefore $e_1$ is optimal with the compensation scheme $(w_H,w_L)=(4,1)$.

(d)  When effort is observable, the principal will pay exactly $g(e)$ for effort level $e$, so that:

$$\pi(e_1)=x\cdot 10+(1-x)\cdot 0-8\ \longrightarrow\ 2\ ,$$

$$\pi(e_2)=\tfrac{1}{2}\cdot 10+\tfrac{1}{2}\cdot 0-\tfrac{64}{25}=\tfrac{61}{25}>2\ ,$$

$$\pi(e_3)=\tfrac{1}{3}\cdot 10+\tfrac{2}{3}\cdot 0-\tfrac{16}{9}=\tfrac{14}{9}<2\ ,$$

and therefore as $x\to 1$, $e_1$ is optimal with a wage of $w=8$.

When effort is not observable, the principal can still implement $e_3$ as in (c) above with $\pi(e_3)=\frac{14}{9}$.  To implement $e_2$ we must have (similar to (b) above):

$$\text{(i)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-\tfrac{8}{5}\ge 0\ ,$$

$$\text{(ii)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-\tfrac{8}{5}\ge x\cdot v_H+(1-x)\cdot v_L-\sqrt{8}\ ,$$

$$\text{(iii)}\ \ \tfrac{1}{2}\cdot v_H+\tfrac{1}{2}\cdot v_L-\tfrac{8}{5}\ge\tfrac{1}{3}\cdot v_H+\tfrac{2}{3}\cdot v_L-\tfrac{4}{3}\ .$$

Supposing that (i) and (iii) bind, we compute that $(v_H,v_L)=(\frac{12}{5},\frac{4}{5})$, or in terms of wages:$(w_H,w_L)=(\frac{144}{25},\frac{16}{25})$, and it is easy to verify that (ii) is satisfied.  We therefore get:

$$\pi(e_2)=\tfrac{1}{2}\cdot\Bigl[10-\tfrac{144}{25}\Bigr]+\tfrac{1}{2}\cdot\Bigl[0-\tfrac{16}{25}\Bigr]=\tfrac{49}{25}<2\ .$$

To implement $e_1$ the principal can use a scheme so that as $x$ is arbitrarily close to 1, the cost of implementing $e_1$ will be arbitrarily close to 8, the wage which will exactly compensate the agent for his efforts.  To see this, take some number $\delta>0$, and let $x=1-\varepsilon$ where $\varepsilon\to 0$.  Set the utility compensation values $(v_H,v_L)=((1+\delta)\cdot\sqrt{8},(1+\delta-\frac{\delta}{\varepsilon})\cdot\sqrt{8})$.  It is easy to check that for all $\varepsilon$, given $e_1$ this scheme gives the agent an expected utility of 0.  Furthermore, as $\varepsilon\to 0$ we have that $v_L\to-\infty$, so that the incentive constraints will easily be satisfied, and as $\varepsilon\to 0$ we can make $\delta$ arbitrarily small so that both the individual rationality and incentive constraints are satisfied, and the expected wage that the principal will pay will approach 8, resulting in $\pi(e_1)\to 2$.  therefore, as $\varepsilon\to 0$ the principal will prefer to implement $e_1$, a higher level than the first best level of effort.

**14.B.5.**　Assume this is not true, i.e., that the optimal incentive scheme is as shown in Figure 14.B.5(a) below:

![Figure 14.B.5(a)](../images/chapter14/fig14B5a-dip-scheme.png)

*Figure 14.B.5(a)*

![Figure 14.B.5(b)](../images/chapter14/fig14B5b-flat-scheme.png)

*Figure 14.B.5(b)*

Then, if any profit $\pi\in(\pi_1,\pi_2)$ was realized, the agent will dispose of any excess profits above $\pi_1$, and receive $w(\pi_1)>w(\pi)$.  Thus, for all realizations $\pi\in(\pi_1,\pi_2)$ the principal will end up paying $w(\pi_1)$.  But this can be achieved by the scheme depicted in Figure 14.B.5(b) above - a contradiction.

**14.B.6.**　(a) The principal's problem becomes:

$$\mathrm{Min}_{w(R,C)}\int_{\underline{R}}^{\bar{R}}\int_{\underline{C}}^{\bar{C}}w(R,C)f_R(R\mid e_C)f_C(C\mid e_C)\,dC\,dR$$

$$\text{s.t.}\quad \text{(i)}\ \ \int_{\underline{R}}^{\bar{R}}\int_{\underline{C}}^{\bar{C}}w(R,C)f_R(R\mid e_C)f_C(C\mid e_C)\,dC\,dR-g(e_C)\ge 0$$

$$\text{(ii)}\ \ \int_{\underline{R}}^{\bar{R}}\int_{\underline{C}}^{\bar{C}}w(R,C)f_R(R\mid e_C)f_C(C\mid e_C)\,dC\,dR-g(e_C)\ge\int_{\underline{R}}^{\bar{R}}\int_{\underline{C}}^{\bar{C}}w(R,C)f_R(R\mid e_R)f_C(C\mid e_R)\,dC\,dR-g(e_R)\ .$$

where constraint (i) is the participation constraint and (ii) is the incentive constraint (assuming that $e_C$ is the desirable action).  Letting $\gamma$ and $\mu$ be the Kuhn-Tucker multipliers for (i) and (ii) respectively, the FOC can be worked out as is done in section 14.B and further algebra yields:

$$\frac{1}{v'\bigl(w(R,C)\bigr)}=\gamma+\mu\cdot\left[1-\left(\frac{f_R(R\mid e_R)}{f_R(R\mid e_C)}\right)\left(\frac{f_C(C\mid e_R)}{f_C(C\mid e_C)}\right)\right]$$

As $R$ increases, $\frac{f_R(R\mid e_R)}{f_R(R\mid e_C)}$ increases, and the concavity of $v(\cdot)$ implies that $w(\cdot,\cdot)$ should decrease.  This makes sense because we want to suppress the incentives of the agent to choose the revenue enhancing effort.  Similarly, as $C$ increases, $\frac{f_C(C\mid e_R)}{f_C(C\mid e_C)}$ increases, and the concavity of $v(\cdot)$ implies that $w(\cdot,\cdot)$ should decrease.  This makes sense because we want to strengthen the incentives of the agent to choose the cost reducing effort.

(b)  In this case the principal can no longer use $R$ as a variable in the compensation scheme.  The intuition is straightforward: no compensation scheme that induces the agent to choose $e_C$ will have $\frac{\partial w}{\partial R}>0$, and if $\frac{\partial w}{\partial R}<0$ for some values of $R$, the manager will dispose of some revenues.  Therefore we must have $\frac{\partial w}{\partial R}=0$ for all values of $R$.  Thus, the optimal scheme will be $w(C)$ with $\frac{\partial w}{\partial C}<0$.  (The FOC will be as in condition 14.B.10 of the textbook.)

(c)  In this case no compensation scheme can induce the manager to exert effort level $e_C$.  That is, only $e_R$ is implementable.

**14.B.7.**　For an analysis of this problem we refer to:

> Rogerson, W. (1985) "Repeated Moral Hazard," *Econometrica*, 53:69-76.

It is worth mentioning that the conclusion of this model is counter-intuitive: The optimal compensation scheme is history dependent.  The reason is that in addition to supplying the agent with correct incentives, the compensation scheme also serves as a consumption smoothing device for the agent.

**14.B.8.**　For an analysis of this problem we refer to:

> Dye, R. (1986) "Optimal Monitoring policies in agencies," *The Rand Journal of Economics*, 17:339-50.

**14.C.1.**　Let $\theta\in\{\theta_1,\theta_2,\dots,\theta_N\}$, where state $\theta_i$ occurs with probability $\lambda_i>0$, and $\sum_{i=1}^{N}\lambda_i=1$.  The revelation principle still holds, so we can restrict ourselves to a menu of contracts of the form $\{(w_i,e_i)\}_{i=1}^{N}$.  Program 14.C.8 in the textbook now becomes:

$$\mathrm{Max}_{\{(w_i,e_i)\}}\sum_{i=1}^{N}\lambda_i[\pi(e_i)-w_i]$$

$$\text{s.t.}\quad \text{(i)}\ \ w_i-g(e_i,\theta_i)\ge v^{-1}(\bar u)\qquad \forall i$$

$$(\text{ii})\ \ w_i-g(e_i,\theta_i)\ge w_j-g(e_j,\theta_j)\qquad \forall i\ \text{and}\ \forall j\ne i$$

There are N individual rationality (IR) constraints given by (i) above, and (N-1)N incentive compatibility (IC) constraints given by (ii) above.  However, an analog of Lemma 14.C.1 implies that only one IR constraint, that of type $\theta_1$, binds.  To see this note that the IC constraint ensuring that type $\theta_2$ will not choose $(w_1,e_1)$, the IR constraint of type $\theta_1$, and the assumption that $g_{e\theta}(\cdot,\cdot)<0$, together imply that:

$$w_2-g(e_2,\theta_2)\ge w_1-g(e_1,\theta_2)>w_1-g(e_1,\theta_1)\ge v^{-1}(\bar u)\ ,$$

and this can be repeated inductively.  Now that we have only one IR constraint, Lemma 14.C.2 holds as before, and we have: $w_1-g(e_1,\theta_1)=v^{-1}(\bar u)$.

The analog to Lemma 14.C.3 is that two type of inequalities hold:

$$(\text{I})\ \ e_i\le e^{*}_i\ ,\quad\text{and,}$$

$$(\text{II})\ \ e_N=e^{*}_N\ .$$

The analog to Lemma 14.C.4 is that $e_i\le e^{*}_i$ for all $i<N$.  The proof of this can be seen with a graphical argument as in the textbook extended to N types, or in a similar (yet more cumbersome) way to that of Appendix B in the textbook.  Moreover, we will only have the "downward" IC constraints binding, i.e., (ii) above can be replaced with:

$$(\text{ii}')\ \ w_i-g(e_i,\theta_i)\ge w_{i-1}-g(e_{i-1},\theta_i)\qquad \forall i>1\ .$$

To see this, note first that for all $i>2$ wee can drop the IC constraints with respect to all $j<i-1$ because:

$$(1)\ \ w_{i-1}-g(e_{i-1},\theta_{i-1})\ge w_{i-2}-g(e_{i-2},\theta_{i-1})\ ,$$

$$(2)\ \ w_i-g(e_i,\theta_i)\ge w_{i-1}-g(e_{i-1},\theta_i)\ ,$$

summing (1) and (2) we get that:

$$w_i-g(e_{i-1},\theta_{i-1})-g(e_i,\theta_i)\ge w_{i-2}-g(e_{i-2},\theta_{i-1})-g(e_{i-1},\theta_i)\ .$$

Rewriting this, and using the fact that $g_{e\theta}(\cdot,\cdot)<0$ we get:

$$\begin{aligned}w_i-g(e_i,\theta_i)&\ge w_{i-2}-g(e_{i-2},\theta_{i-1})+[g(e_{i-1},\theta_{i-1})-g(e_{i-1},\theta_i)\\&>w_{i-2}-g(e_{i-2},\theta_{i-1})\\&>w_{i-2}-g(e_{i-2},\theta_i)\ .\end{aligned}$$

To show that all the "upward binding IC constraints are not binding we can follow a similar manner as suggested at the end of Appendix B in the textbook.

**14.C.2.**　The manager's utility function becomes $u(w,e,\theta)=w-g(e,\theta)$.  It is easy to show (similar to the textbook analysis where the state $\theta$ is observable) that the first best effort level must satisfy $\pi'(e^{*}_i)=g_e(e^{*}_i,\theta_i)$ for $i\in\{H,L\}$.  Furthermore, when $\theta$ is observable the manager has his individual rationality constraint binding, that is:

$$\lambda(w_H-g(e^{*}_H,\theta_H))+(1-\lambda)(w_L-g(e^{*}_L,\theta_L))=\bar u\ ,$$

or,

$$\lambda w_H+(1-\lambda)w_L=\bar u+\lambda g(e^{*}_H,\theta_H)+(1-\lambda)g(e^{*}_L,\theta_L)\ .$$

This, in turn, gives the owner expected profits equal to:

$$\mathrm{E}\pi=\lambda[\pi(e^{*}_H)-w_H]+(1-\lambda)[\pi(e^{*}_L)-w_L]$$

$$=\lambda\pi(e^{*}_H)+(1-\lambda)\pi(e^{*}_L)-[\bar u+\lambda g(e^{*}_H,\theta_H)+(1-\lambda)g(e^{*}_L,\theta_L)]\ .$$

(Note that due to risk uncertainty for both the manager and the owner, any pair $(w_H,w_L)$ that satisfies the manager's individual rationality constraint above with equality, will give the owner the same expected profits as above.)

Now suppose that $\theta$ is not observable, and the owner offers the manager the following compensation scheme: $w(\pi)=\pi-\alpha$, where

$$\alpha\equiv\lambda\pi(e^{*}_H)+(1-\lambda)\pi(e^{*}_L)-w_H]-[\bar u+\lambda g(e^{*}_H,\theta_H)+(1-\lambda)g(e^{*}_L,\theta_L)]\ .$$

A manager of type $i$ who faces this scheme will choose a level of effort that maximizes $w(\pi(e))-g(e,\theta_i)$, which is (recall that $\alpha$ is a constant):

$$\mathrm{Max}_e\ \ \pi(e)-\alpha-g(e,\theta_i)$$

and the FOC is just the first best condition: $\pi'(e^{*}_i)=g_e(e^{*}_i,\theta_i)$.  We only need to check that the owner makes the same profit as in the first best scenario, and that the manager will choose to participate.  First, since the owner will pay $w(\pi)=\pi-\alpha$ for any realization $\pi$, he is left with a profit of $\alpha$, which is exactly his expected utility in the first best scenario.  Second, the manager's expected utility if he accepts the contract is:

$$\mathrm{E}u=\lambda\pi(e^{*}_H)+(1-\lambda)\pi(e^{*}_L)-\alpha-\lambda g(e^{*}_H,\theta_H)-(1-\lambda)g(e^{*}_L,\theta_L)=\bar u.$$

This is shown in the $(w,\pi)$ space in Figure 14.C.2(a), and in the $(w,e)$ space in Figure 14.C.2(b).

![Figure 14.C.2(a)](../images/chapter14/fig14C2a-w-pi-space.png)

*Figure 14.C.2(a)*

![Figure 14.C.2(b)](../images/chapter14/fig14C2b-w-e-space.png)

*Figure 14.C.2(b)*

The revelation mechanism which yields the same outcome is just the two points which result from the compensation scheme above.  That is, given $\alpha$ as above, $(w_H,e_H)=(\pi(e^{*}_H)-\alpha,e^{*}_H)$, and $(w_L,e_L)=(\pi(e^{*}_L)-\alpha,e^{*}_L)$.

**14.C.3.**　(a) Assuming the same conditions on $v(\cdot)$ and $g(\cdot,\cdot)$ the program for the optimal contract under full observability is:

$$\mathrm{Max}\ \ \lambda[\pi(e_H)-w_H]+(1-\lambda)[\pi(e_L)-w_L]$$

$$\text{s.t.}\ \ \lambda[v(w_H)-g(e_H,\theta_H)]+(1-\lambda)[v(w_L)-g(e_L,\theta_L)]\ge\bar u\ .$$

Letting $\gamma$ denote the Kuhn-Tucker multiplier, and noting that as in the textbook analysis the assumptions imply that the FOCs must hold with equalities, we get the following four FOCs:

$$(\text{i})\ \ -\lambda+\gamma[\lambda v'(w^{*}_H)]=0\ ,$$

$$(\text{ii})\ \ -(1-\lambda)+\gamma[(1-\lambda)v'(w^{*}_L)]=0\ ,$$

$$(\text{iii})\ \ \lambda\pi'(e^{*}_H)-\gamma\lambda g_e(e^{*}_H,\theta_H)=0\ ,$$

$$(\text{iv})\ \ (1-\lambda)\pi'(e^{*}_L)-\gamma(1-\lambda)g_e(e^{*}_L,\theta_L)=0\ .$$

From (i) and (ii) we get that $w^{*}_L=w^{*}_H$.  This makes sense because wages and disutility of effort are separable now, and the risk aversion is only on monetary income so that an optimal contract will have both wage levels equal.  Using this we can rewrite (iii) and (iv), for states H and L respectively, as:

$$\pi'(e^{*}_i)=\frac{1}{v'(w^{*}_i)}g_e(e^{*}_i,\theta_i)\ .$$

This again makes sense because having $w^{*}_L=w^{*}_H$ implies that $e^{*}_L<e^{*}_H$.

(b)  This contract is clearly not feasible when $\theta$ is unobservable.  The reason is that $w^{*}_L=w^{*}_H=w^{*}$, and $e^{*}_L\le e^{*}_H$, will cause the manager to choose the L pair if the H state occurs, i.e., the H type will misrepresent.

**14.C.4.**　For an analysis of this problem we refer to:

> Hart, O. (1983) "Optimal Labor Contracts under Asymmetric Information: An Introduction," *The Review of Economic Studies*, 50:3-35.


**14.C.5.**　[First Printing Errata: the first line of the question should read "... in Section 14.C would not change if..."]

The objective function in (14.C.1) and (14.C.8) in the textbook changes to:

$$\lambda[\pi_H(e_H)-w_H]+(1-\lambda)[\pi_L(e_L)-w_L]$$

and the first best effort levels are determined by: $\pi'_i(e^{*}_i)=g_e(e^{*}_i,\theta_i)$ for $i\in\{H,L\}$, and the condition $\pi'_H(e)\ge\pi'_L(e)>0$ ensures that $e^{*}_H>e^{*}_L$, and this promises that the analysis in section 13.C would not change.  If, however, we have $0<\pi'_H(e)<\pi'_L(e)$, it may be that $e^{*}_H<e^{*}_L$, and in this case the analysis of section 13.C would no longer apply.  (Note that the

![Figure 14.C.5(a)](../images/chapter14/fig14C5a-firstbest-order.png)

*Figure 14.C.5(a)*

We present a brief graphical presentation of two possibilities for optimal contracts when $e^{*}_H<e^{*}_L$.  If the menu $\{(w_H,e_H),(w_L,e_L)\}$ is incentive compatible we must have $e_H>e_L$ (see Figure 14.C.4 in the textbook).  Now start from the situation $(w_L,e_L)=(w^{*}_L,e^{*}_L)$ where $w^{*}_L$ is chosen such that $u_L=\bar u$.  Because${}_{L}>e^{*}_H$, the best contract for the H type will have $e_H=e_L=e^{*}_L$ since this has the least distortion of the H type's effort level.  This means we will have a pooling contract with $(w,e)=(w^{*}_L,e^{*}_L)$.  This, however, cannot be optimal because a first order reduction of $w$ and of $e$ along the indifference curve of the L type, $u_L=\bar u$, will cause no first order change for the L type yet will cause a first order benefit for the H type both with respect to a lower wage, and a better effort choice (closer to $e^{*}_H$).  Therefore, if the probability of $\theta_H$ is not too large, we will end up at a pooling contract of the type $(\hat w,\hat e)$, where $e^{*}_H\le\hat e\le e^{*}_L$, and $\hat w$ is chosen so that the L type's individual rationality constraint is binding.  An illustration of this situation is given in Figure 14.C.5(b).  If, on the other hand, $\lambda_H$ is large enough, then it will be worthwhile to further distort the L type contract so that we get $e_H=e^{*}_H$, and $e_L<e^{*}_H$.  An illustration of this is given in Figure 14.C.5(c).

![Figure 14.C.5(b)](../images/chapter14/fig14C5b-pooling-contract.png)

*Figure 14.C.5(b)*

![Figure 14.C.5(c)](../images/chapter14/fig14C5c-distorted-L-contract.png)

*Figure 14.C.5(c)*

**14.C.6.**　This is a problem of monopolistic screening, and the firm will make positive profits in contrast to the situation in competitive screening described in exercise 13.D.1.  Assuming that a worker of type $\theta_i$ has a marginal product of $\theta_i(1+t)$ (recall that we took $\mu=1$ which does not change the qualitative results), then the monopolist's problem is:

$$\mathrm{Max}_{\{(w_H,t_H),(w_L,t_L)\}}\ \lambda[\theta_H(1+t_H)-w_H]+(1-\lambda)[\theta_L(1+t_L)-w_L]$$

$$\text{s.t.}\quad \text{(i)}\ \ w_L-c(t_L,\theta_L)\ge 0$$

$$(\text{ii})\ \ w_H-c(t_H,\theta_H)\ge 0$$

$$(\text{iii})\ \ w_H-c(t_H,\theta_H)\ge w_L-c(t_L,\theta_H)$$

$$(\text{iv})\ \ w_L-c(t_L,\theta_L)\ge w_H-c(t_H,\theta_L)$$

As we can expect, (i) together with (iii) and with the assumption that $c_{t\theta}(t,\theta)<0$ imply that (ii) is redundant.  All the conclusions of section 14.C will apply directly.  That is, we will have the optimal contract satisfying $t_H=t^{*}_H$ (the first best value), $t_L<t^{*}_L$, $u(w_L,t_L,\theta_L)=0$ and $u(w_H,t_H,\theta_H)>0$.  In summary, a monopolistic screening model will always have an equilibrium, it is never first best in the sense that $t_H=t^{*}_H$ and $t_L<t^{*}_L$, and the firm makes positive profits.  In contrast, the competitive screening model of exercise 13.D.1 may not always have an equilibrium, we may have a first best separating equilibrium, if we have a separating equilibrium that is not first best then $t_H>t^{*}_H$ and $t_L=t^{*}_L$, and the firm makes no profits.

**14.C.7.**　For an analysis of this problem we refer to:

> Tirole, J. (1988) *The Theory of Industrial Organization*, MIT Press, Section 3.3 (pp 142-152) and section 3.5.1 (pp 153-154).

**14.C.8.**　(a) The indifference curves of the two types and the firm's isoprofit curve are depicted in Figure 14.C.8.

![Figure 14.C.8](../images/chapter14/fig14C8-isoprofit-p-w.png)

*Figure 14.C.8*

The formal problem that Air Shangri-La would want to solve is:

$$\mathrm{Max}_{\{P_T,W_T,P_B,W_B\}}\ \lambda P_T+(1-\lambda)P_B$$

$$\text{s.t.}\quad \text{(i)}\ \ \theta_T P_T+W_T\le v$$

$$(\text{ii})\ \ \theta_B P_B+W_B\le v$$

$$(\text{iii})\ \ \theta_T P_T+W_T\le\theta_T P_B+W_B$$

$$(\text{iv})\ \ \theta_B P_B+W_B\le\theta_B P_T+W_T$$

$$(\text{v})\ \ P_B,W_B,P_T,W_T\ge 0$$

(b)  In the program above, constraint (i) and (iv), together with $\theta_B<\theta_T$, imply that constraint (ii) is redundant, so it is never binding.  Constraint (i) must therefore bind for if it would not, we can reduce $P_T$ and $P_B$ by $\epsilon>0$, and all the remaining constraints will still be satisfied.  This implies that tourists will be indifferent between buying and not buying a ticket.

(c)  Assume that $\bigl((P_T,W_T),(P_B,W_B)\bigr)$ is an optimal, incentive compatible contract, and assume in negation that $W_B>0$.  Now reduce $W_B$ by $\epsilon>0$, and increase $P_B$ by $\frac{\epsilon}{\theta_B}$ so that the B type's utility does not change, and the firm earns higher profits from the B type.  We need to check that the T type will not choose this new compensation package.  Indeed,

$$\theta_T P_T+W_T\le\theta_T P_B+W_B=\theta_T\Bigl(P_B+\frac{\epsilon}{\theta_T}\Bigr)+(W_B-\epsilon)<\theta_T\Bigl(P_B+\frac{\epsilon}{\theta_B}\Bigr)+(W_B-\epsilon)$$

contradicting that $\bigl((P_T,W_T),(P_B,W_B)\bigr)$ is an optimal, incentive compatible contract.  Therefore, we must have $W_B=0$.  If, in an optimal contract, the business travelers were not indifferent between $(P_T,W_T)$ and $(P_B,W_B)$, we could slightly raise $P_B$ and all the constraints would remain satisfied (recall that (ii) is redundant), and the firm would earn higher profits from the business types.  Therefore, in an optimal contract we must have the business types indifferent between $(P_T,W_T)$ and $(P_B,W_B)$.

(d)  The trade of that the firm faces is: By lowering $P_T$ and increasing $W_T$ so as to keep the tourists indifferent between buying a ticket or not, the firm can increase $P_B$ (recall that $W_B=0$).  From parts (b) and (c) above, we can conclude that if the firm raises $W_T$ by $\epsilon$ and lowers $P_T$ by $\frac{\epsilon}{\theta_T}$ so that the tourists remain indifferent between buying or not, then to keep the business types indifferent between their package and the new tourist package, it can increase $P_B$ by $\frac{\epsilon(\theta_T-\theta_B)}{\theta_T\theta_B}$.  Since this trade off is linear, it is true no matter where we are in the $(P,W)$ space, and therefore it will be profitable if and only if:

$$\lambda\cdot\frac{\epsilon}{\theta_T}<(1-\lambda)\cdot\frac{\epsilon(\theta_T-\theta_B)}{\theta_T\theta_B}\ ,$$

or,

$$\frac{\lambda}{1-\lambda}<\frac{\theta_T-\theta_B}{\theta_B}\ .$$

Note that this is independent of the cost $c$, because this is a revenue trade off (the costs are the same for both types).  Therefore, the price discrimination scheme can take on two forms:

(1) If $\frac{\lambda}{1-\lambda}<\frac{\theta_T-\theta_B}{\theta_B}$, then only the high types will be served and the scheme will be (this assumes that $c<\frac{v}{\theta_B}$):

$$\bigl((P_T,W_T),(P_B,W_B)\bigr)=\{(0,v),(v/\theta_B,0)\}$$

(2) If $\frac{\lambda}{1-\lambda}>\frac{\theta_T-\theta_B}{\theta_B}$, then both types will be served and the scheme will be a pooling scheme with (this assumes that $c<\frac{v}{\theta_T}$):

$$(P_T,W_T)=(P_B,W_B)=(v/\theta_T,0)\ .$$

Since the direction of the inequality in the condition above determines the type of scheme, it is easy to see how changes in $\lambda$, $\theta_T$ and $\theta_B$ will affect the scheme:  If the proportion of B types is large enough ($\lambda$ small enough) the firm will choose to serve only the B types.  If the B types suffer less from prices ($\theta_B$ is smaller) then the firm is more likely to serve only them.  If the T types suffer less from prices ($\theta_T$ is smaller) then the firm is more likely to serve them as well as the B types.  Changes in the cost $c$ are discussed in part (e) below.

(e)  As long as $c<\frac{v}{\theta_B}$, and we are in case (1) as described in part (d) above, the firm will decide to serve only the business types.  If, however, we are in case (2) above, and $\frac{v}{\theta_T}<c<\frac{v}{\theta_B}$, then the scheme described in (d) above cannot be optimal because the firm is losing money.  In such a case, the firm will choose the scheme described in case (1) of part (d), and serve only the business types.  If $c>\frac{v}{\theta_B}$ the firm will choose not to operate at all.

**14.C.9.**　(a) The monopolist will offer the individual a policy that fully insures him (optimal risk sharing) and keeps the individual at the same level of expected utility.  That is, if we define $\bar u\equiv\theta u(W-L)+(1-\theta)u(W)$, then the optimal insurance policy has $c_1=c_2=u^{-1}(\bar u)$.

(b) The monopolist will offer an optimal screening contract of the form $\bigl((c^{L}_1,c^{L}_2),(c^{H}_1,c^{H}_2)\bigr)$ that solves:

$$\mathrm{Max}\ \ \lambda[(1-\theta_H)c^{H}_1+\theta_H c^{H}_2]+(1-\lambda)[(1-\theta_L)c^{L}_1+\theta_L c^{L}_2]$$

$$\text{s.t.}\quad \text{(i)}\ \ (1-\theta_H)u(c^{H}_1)+\theta_H u(c^{H}_2)\ge\bar u$$

$$(\text{ii})\ \ (1-\theta_L)u(c^{L}_1)+\theta_L u(c^{L}_2)\ge\bar u$$

$$(\text{iii})\ \ (1-\theta_H)u(c^{H}_1)+\theta_H u(c^{H}_2)\ge(1-\theta_H)u(c^{L}_1)+\theta_H u(c^{L}_2)$$

$$(\text{iv})\ \ (1-\theta_L)u(c^{L}_1)+\theta_L u(c^{L}_2)\ge(1-\theta_L)u(c^{H}_1)+\theta_L u(c^{H}_2)$$

This is again a standard monopolistic screening problem and the standard analysis applies.  Solving this program (again, (ii) and (iii) will be redundant) will have the H type fully insured, and the L type not fully insured.  A graphical analysis is given using Figure 14.C.9 below.  Both types start at the point A, with utility levels $\bar u_H$ and $\bar u_L$ respectively.  If the monopolist would try to insure both types by offering the points B and C to H and L respectively, the (unobservable) H type would choose policy C instead of B, that is, the points B and C cannot be part of an incentive compatible contract.

![Figure 14.C.9](../images/chapter14/fig14C9-monopoly-screening.png)

*Figure 14.C.9*

If the monopolist offers points A and B, then the H types would choose B (since they are indifferent), they would be fully insured, and the risk neutral monopolist would make profits from their choice.  The L types, however, would prefer the point A to B and no profits would be made from them.  If the proportion of High types is large enough, then the monopolist will find it profitable to slightly insure the L type at the cost of raising the utility of the H type.  This means that the optimal contract will look like the two points D and E for the H and L types respectively.  The mathematical analysis is straightforward, and results in a situation common to monopolistic screening:  The H type will be at the first best insurance level and his participation constraint is not binding.  The L type will be under insured (second best distortion so that screening is possible and profitable), his participation constraint will bind and his incentive compatibility constraint will not.  (Note, that the pair of points A,B may be optimal if the proportion of L types is small.  This is parallel to the hidden information case where the H type is at the first-best observable point with no surplus, and the L type has $e_L=0$).

(c) The difference is who gets the surplus.  In chapter 13 we discussed competitive markets, so that the insurer was left with zero profits and the individuals had utility levels above their reservation utility.  Here, the monopolist makes positive profits and at least the L type has no surplus.

**14.AA.1.**　For an analysis of this problem we refer to Proposition 5 in:

> Milgrom, P. (1981) "Good News and Bad News: Representation Theorems and Applications," *Bell Journal of Economics*, 12:380-91.

**14.AA.2.**　Sufficient conditions for the first order approach to be valid will promise that the agent's optimization program yields a unique solution.  Given a compensation scheme $(w_H,w_L)$, where $w_i$ is the compensation when profits $\pi_i$ are observed, the agent maximizes:

$$\mathrm{Max}_e\ \ f(\pi_H\mid e)\cdot v(w_H)+[1-f(\pi_H\mid e)]\cdot v(w_L)-g(e)$$

The FOC will be sufficient if the SOC is satisfied, i.e., if:

$$f_{ee}(\pi_H\mid e)\cdot[v(w_H)-v(w_L)]-g''(e)<0$$

So, if $v(w_i)-v(w_L)>0$, and $f_{ee}(\pi_H\mid e)<0$, then the first order approach will be valid.  The first inequality is implies by MLRP, and the second is guaranteed by concavity of the density function.  For more on this we refer to:

> Rogerson, W. (1985) "The first-order Approach to Principal-Agent Problems," *Econometrica*, 53:1357-69.

**14.AA.3.**　The program to be solved is:

$$\mathrm{Max}_{\{(w_H,e_H),(w_L,e_L)\}}\ \lambda[\pi(e_H)-w_H]+(1-\lambda)[\pi(e_L)-w_L]$$

$$\text{s.t.}\quad \text{(i)}\ \ w_L-g(e_L,\theta_L)\ge 0$$

$$(\text{ii})\ \ w_H-g(e_H,\theta_H)\ge 0$$

$$(\text{iii})\ \ w_H-g(e_H,\theta_H)\ge w_L-g(e_L,\theta_H)$$

$$(\text{iv})\ \ w_L-g(e_L,\theta_L)\ge w_H-g(e_H,\theta_L)$$

and we have already established in the textbook that (ii) is redundant (Lemma 14.C.1).  We proceed with two straightforward claims for the program without constraint (ii):

　Claim 1: Constraint (i) must bind at a solution.

　Proof: Assume not.  Then reduce both $w_L$ and $w_H$ by $\epsilon>0$ such that (i) is still satisfied.  This will not affect constraint (i), constraint (iv) will only be further relaxed, and it will increase the objective function, a contradiction to being at an optimum.  □

　Claim 2: Constraint (iii) must bind at a solution.

　Proof: Assume not.  Then reduce $w_H$ by $\epsilon>0$ such that (iii) is still satisfied.  This will not affect constraint (i), constraint (iv) will only be further relaxed, and it will increase the objective function, a contradiction to being at an optimum.  □

We now proceed to solve the "modified program" which is the original program without constraints (ii) and (iv), and with constraints (i) and (iii) binding.  We will then proceed to show that at the solution to the modified program, constraint (iv) will be satisfied.  The modified program is therefore:

$$\mathrm{Max}_{\{(w_H,e_H),(w_L,e_L)\}}\ \lambda[\pi(e_H)-w_H]+(1-\lambda)[\pi(e_L)-w_L]$$

$$\text{s.t.}\quad \text{(i)}\ \ w_L-g(e_L,\theta_L)=0$$

$$(\text{iii})\ \ w_H-g(e_H,\theta_H)=w_L-g(e_L,\theta_H)$$

Letting $\gamma$ and $\mu$ be the multipliers for constraints (i) and (iii) respectively, then, assuming an interior solution, we get the FOCs:

$$(1)\ \ \lambda\pi'(e_H)-\mu g_e(e_H,\theta_H)=0$$

$$(2)\ \ (1-\lambda)\pi'(e_L)-\gamma g_e(e_L,\theta_L)+\mu g_e(e_L,\theta_H)=0$$

$$(3)\ \ -\lambda+\mu=0$$

$$(4)\ \ -(1-\lambda)+\gamma-\mu=0$$

From (3) we have that $\mu=\lambda$, and plugging this into (4) we get that $\gamma=1$.  Substituting for $\mu$ and $\lambda$ in (1) and (2) we get the well known conditions:

$$\pi'(e_H)=g_e(e_H,\theta_H)\ ,$$

$$\pi'(e_L)=g_e(e_L,\theta_L)+\frac{\lambda}{1-\lambda}\cdot[g_e(e_L,\theta_H)-g_e(e_L,\theta_H)]\ .$$

$w_L$ and $w_H$ are then computed using the two binding constraints.  Denote the solution to the modified program by $((\hat w_H,\hat e_H),(\hat w_L,\hat e_L))$.  We are left to show that this solution satisfies constraint (iv).  We proceed with tow claims regarding the modified program.

　Claim 3: At the solution to the modified program: $\pi(\hat e_H)-\hat w_H\ge\pi(\hat e_L)-\hat w_L$.

　Proof: Assume not.  Then the firm can offer the pair $(\hat w_L,\hat e_L)$ to both types.  The L type will clearly accept it, and since we have shown that (iii) is binding then the H type will be indifferent between this pair and his original pair $(\hat w_H,\hat e_H)$.  This, however, will raise the profits earned from the H type while leaving the profits earned from the L type unchanged, a contradiction to $((\hat w_H,\hat e_H),(\hat w_L,\hat e_L))$ being a solution to the modified program.  □

　Claim 4: Constraint (iv) must be satisfied at a solution to the modified program.

　Proof: Assume not.  That is, assume that $\hat w_L-g(\hat e_L,\theta_L)<\hat w_H-g(\hat e_H,\theta_L)$.  Then, the firm can offer $(\hat w_H,\hat e_H)$ to both types, the H type will clearly accept as he did before, and the low type will prefer this to $(\hat w_L,\hat e_L)$ given our negation assumption.  Furthermore, $(\hat w_H,\hat e_H)$ must satisfy (i) because $(\hat w_L,\hat e_L)$ did and the L type prefers $(\hat w_H,\hat e_H)$ to $(\hat w_L,\hat e_L)$.  But now the firm is earning profits of $\pi(\hat e_H)-\hat w_H$ from both types, which is (from Claim 3) at least as good as the profits earned from the L type through $(\hat w_L,\hat e_L)$.  The assumptions on $\pi(\cdot)$ and $g(\cdot,\cdot)$ guarantee a unique solution to the modified program, a contradiction.  Therefore, constraint (iv) must be satisfied at a solution to the modified program.  □
