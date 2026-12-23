---
title: "Chapter 20 Solutions"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "563–597"
printed_pages: "20-1—20-35"
transcribed: "2026-12-02"
---

**20.B.1**　Let $c$ be a nonzero consumption stream, then $u(c_t)\geq u(0)$ for all $t$ and $u(c_t)>u(0)$ for some $t$, because $u(\cdot)$ is strictly increasing. Thus

$$V(c)>\sum_t\delta^t u(0)=(1-\delta)^{-1}u(0).$$

Hence

$$u(0)+\delta V(c)<V(c).$$

But, if $c'=(0,c_0,c_1,\dots,c_{t-1},\dots)$, then

$$V(c')=u(0)+\sum_{t=1}^{t=\infty}\delta^t u(c_{t-1})=u(0)+\delta\sum_{t=0}^{t=\infty}\delta^t u(c_t)=u(0)+\delta V(c).$$

Hence $V(c')<V(c)$. Hence $V(\cdot)$ exhibits time impatience.

**20.B.2**　For the first statement, let $c$ and $c'$ be two consumption streams such that $c_t=c'_t$ for every $t\leq T-1$. Then

$$V(c)-V(c')=\sum_{t\geq0}\delta^t u(c_t)-\sum_{t\geq0}\delta^t u(c'_t)$$

$$=\sum_{t\geq T}\delta^t u(c_t)-\sum_{t\geq T}\delta^t u(c'_t)$$

$$=\delta^T\Big(\sum_{t\geq0}\delta^t u(c_{t+T})-\sum_{t\geq0}\delta^t u(c'_{t+T})\Big)=\delta^T\big(V(c^T)-V(c'^T)\big).$$

Hence $V(c)-V(c')\geq0$ if and only if $V(c^T)-V(c'^T)\geq0$. Hence stationarity holds.

As for the second statement, let $L=1$ and define $u:\mathbb{R}_+\to\mathbb{R}$ by $u(c_t)=c_t^{1/2}$. Let $\delta_1=\delta_2=3/4$ and $\delta_3=1/2$. Compare two consumption streams $c=(0,1,0,0,0,\dots)$ and $c'=(0,0,1,1,0,\dots)$. Then $V(c)=3/4$, $V(c')=(3/4)^2+(1/2)^3=11/16$, and hence $V(c)>V(c')$. But $V(c^1)=1$, $V(c'^1)=3/4+(3/4)^2=21/16$, and hence $V(c^1)<V(c'^1)$. Hence stationarity is violated.

**20.B.3**　Let $\bar c'$, $c''$, and $\hat c''$ satisfy $V(\bar c',c'')\geq V(\bar c',\hat c'')$, then

$$\sum_{\tau\leq t}u_\tau(\bar c_\tau)+\sum_{\tau>t}u_\tau(c_\tau)\geq\sum_{\tau\leq t}u_\tau(\bar c_\tau)+\sum_{\tau>t}u_\tau(\hat c_\tau).$$

Hence $\sum_{\tau>t}u_\tau(c_\tau)\geq\sum_{\tau>t}u_\tau(\hat c_\tau)$. Thus, for any $c'=(c_0,\dots,c_t)$,

$$\sum_{\tau\leq t}u_\tau(c'_\tau)+\sum_{\tau>t}u_\tau(c_\tau)\geq\sum_{\tau\leq t}u_\tau(c'_\tau)+\sum_{\tau>t}u_\tau(\hat c_\tau).$$

Hence $V(c',c'')\geq V(c',\hat c'')$. The first property is thus proved. The second property can be similarly proved. These two properties can be interpreted as the property that the preference between two consumption streams does not depend on the consumptions on the periods where they assign the same consumptions.

**20.B.4**　Let $u:\mathbb{R}^L_+\to\mathbb{R}_+$ be a one-period utility function and $G:\mathbb{R}^L_+\to\mathbb{R}_+$ be the aggregator function defined in the exercise. Define $M$ to be the set of all bounded sequences in $\mathbb{R}^L_+$. We shall prove that there exists $V:M\to\mathbb{R}_+$ such that $V(c)=G(u(c_0),V(c^1))$ for every $c\in M$, where $c^T$ is the $T$-period backward shift of $c$ for every $T=0,1,\dots$. Define

$$M_0=\{c\in M:\ c_t=c_{t+1}\ \text{for all}\ t=0,1,\dots\},$$

$$M_1=\{c\in M:\ c^T\in M_0\ \text{for some}\ T=0,1,\dots\}.$$

We shall establish the existence of such a $V(\cdot)$ by first defining it on $M_0$, then extending it to $M_1$, and finally to the whole $M$.

To define a $V(\cdot)$ on $M_0$, define $f:[\delta^{1/(1-\alpha)},\infty)\to\mathbb{R}_+$ by

$$f(V)=V-\delta V^\alpha,$$

then it is easy to check that $f(\delta^{1/(1-\alpha)})=0$ and

$$f'(V)=1-\delta\alpha V^{\alpha-1}\geq1-\delta\alpha\big(\delta^{1/(1-\alpha)}\big)^{\alpha-1}=1-\alpha>0.$$

Hence $f(\cdot)$ is strictly increasing and onto. Thus so is the function $V\to f(V)^{1/\alpha}$. Hence we can define $V:M_0\to\mathbb{R}$ by letting, for each $x\in\mathbb{R}^L_+$, $V(x,x,\dots)$ satisfy $f(V(x,x,\dots))^{1/\alpha}=u(x)$. Then, by the definition of $f(\cdot)$, we have $V(x,x,\dots)=G(u(x),V(x,x,\dots))$ and, by the strict monotonicity of $f(\cdot)$, for any $x\in\mathbb{R}^L_+$ and $x'\in\mathbb{R}^L_+$, if $u(x)\geq u'(x)$, then $V(x,x,\dots)\geq V(x',x',\dots)$.

We now extend $V(\cdot)$ to $M_1$ as follows: Let $c\in M_1$. If $c^T\in M_0$, then define

$$V(c)=G(u(c_0),G(u(c_1),\dots,G(u(c_{T-1}),V(c^T))\dots)).$$

This definition does not depend on the choice of $T$. In fact, if $c^T\in M_0$ and $c^{T+1}\in M_0$, then $V(c^T)=G(u(c_T),V(c^{T+1}))$ and hence

$$G(u(c_0),G(u(c_1),\dots,G(u(c_{T-1}),V(c^T))\dots))$$

$$=G(u(c_0),G(u(c_1),\dots,G(u(c_{T-1}),G(u(c_T),V(c^{T+1})))\dots)).$$

By the construction, $V(c)=G(u(c_0),G(c^1))$ for every $c\in M_1$. Moreover, by the monotonicity of $u(\cdot)$ and $V(\cdot)$ on $M_0$, if $c\in M_1$, $c'\in M_1$, and $c\geq c'$ (where the inequality $\geq$ is taken coordinatewise), then $V(c)\geq V(c')$.

To finally extend $V(\cdot)$ to the whole $M$, for each $T=0,1,\dots$, define $h_T:M\to M_1$ by letting $h_T(c)=(c_0,c_1,\dots,c_T,0,0,\dots)$ for each $c\in M$. Then, for any $c\in M$ and $T$, we have $h_{T+1}(c)\geq h_T(c)$ and hence $V(h_{T+1}(c))\geq V(h_T(c))$. Moreover, by letting $\bar c\in\sup\{c_t:\ t=0,1,\dots\}\in\mathbb{R}^L_+$, we have $(\bar c,\bar c,\dots)\in M_0$ and $V(\bar c,\bar c,\dots)\geq V(h_T(c))$ for every $T$. Thus the sequence $\{V(h_T(c))\}_T$ in $\mathbb{R}_+$ is nondecreasing and bounded above: Hence it is convergent. We define $V(c)$ to be the limit of the sequence.

It thus remains to prove that $V(c)=G(u(c_0),V(c^1))$ for every $c\in M$. So let $c\in M$. By the continuity of $G(\cdot)$,

$$G(u(c_0),V(c^1))=G(u(c_0),\lim_T V(h_T(c^1)))=\lim_T G(u(c_0),V(h_T(c^1))).$$

Since $h_T(c^1)=h_{T+1}(c)^1$ and $c_0=h_{T+1}(c)_0$,

$$G(u(c_0),V(h_T(c^1)))=G(u(h_{T+1}(c)_0),V(h_{T+1}(c)^1))=V(h_{T+1}(c)),$$

and hence $\lim_T G(u(c_0),V(h_T(c^1)))=\lim_T V(h_{T+1}(c))=V(c)$. Thus $G(u(c_0),V(c^1))=V(c)$.
**20.B.5**　Let $c$ and $c'$ be two bounded consumption streams and let $\lambda\in[0,1]$, then the convex combination $\lambda c+(1-\lambda)c'$ is also a bounded consumption stream and hence $V(\lambda c+(1-\lambda)c')$ is well defined. Since $u(\cdot)$ is concave, $u(\lambda c_t+(1-\lambda)c'_t)\geq\lambda u(c_t)+(1-\lambda)u(c'_t)$ for every $t$. Hence

$$V(\lambda c+(1-\lambda)c')=\sum_t\delta^t u(\lambda c_t+(1-\lambda)c'_t)$$

$$\geq\sum_t\delta^t\big(\lambda u(c_t)+(1-\lambda)u(c'_t)\big)=\lambda\sum_t\delta^t u(c_t)+(1-\lambda)\sum_t\delta^t u(c'_t)$$

$$=\lambda V(c)+(1-\lambda)V(c').$$

Thus $V(\cdot)$ is concave.

For the cardinality of the additively separable form, consider a monotone transformation $f(V)=-\exp(-V)$. Then the function $-\exp\big(-\sum_t\delta^t u(c_t)\big)$ represents the same preference over the bounded consumption streams, but it is not additively separable. (Or we could apply Exercise 3.G.4(a) to see that only linear (affine) transformations can preserve separability; although it dealt with finite sums, its proof can be easily modified to incorporate infinite sums.)

**20.C.1**　The own rate of interest of commodity $\ell$ at $t$ is defined as

$$(p_{\ell,t+1}-p_{\ell t})/p_{\ell t}.$$

**20.C.2**　Let $(y_0,y_1,\dots,y_t,\dots)$ be a myopically profit-maximizing production path and $(y'_0,y'_1,\dots,y'_t,\dots)$ be any other production path. Then, for every $t$,

$$p_t\cdot y_{bt}+p_{t+1}\cdot y_{at}\geq p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at}.$$

Thus, by summing over $t=0,1,\dots,T$ for any $T$, we obtain

$$\sum_{t=0}^{t=T}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})\geq\sum_{t=0}^{t=T}(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at}).$$

Hence $(y_0,y_1,\dots,y_t,\dots)$ is also profit-maximizing over any finite horizon.

**20.C.3**　A production path $(y_0,y_1,\dots,y_t,\dots)$ is said to be weakly efficient if there is no other production path $(y'_0,y'_1,\dots,y'_t,\dots)$ such that

$$y_{a,t-1}+y_{bt}<<y'_{a,t-1}+y'_{bt}$$

for every $t$.

For a weakly efficient production plan, Proposition 20.C.1 can be stated as follows: Suppose that a production path $(y_0,y_1,\dots,y_t,\dots)$ is myopically profit-maximizing with respect to the nonzero, nonnegative price sequence $(p_0,p_1,\dots,p_t,\dots)$. Suppose also that the production path and the price sequence satisfy the transversality condition $p_{t+1}\cdot y_{at}\to0$. Then the path $(y_0,y_1,\dots,y_t,\dots)$ is weakly efficient. We now prove this by contradiction. Suppose that a production path $(y_0,y_1,\dots,y_t,\dots)$ is myopically profit-maximizing with respect to the nonzero, nonnegative price sequence $(p_0,p_1,\dots,p_t,\dots)$. Suppose also that the production path and the price sequence satisfy the transversality condition $p_{t+1}\cdot y_{at}\to0$. Let $(y'_0,y'_1,\dots,y'_t,\dots)$ be a production path such that $y_{a,t-1}+y_{bt}<<y'_{a,t-1}+y'_{bt}$ for every $t$. Since $p_t\geq0$,

$$p_t\cdot(y_{a,t-1}+y_{bt})\leq p_t\cdot(y'_{a,t-1}+y'_{bt})$$

for every $t$. Moreover there exists a $t$ such that $p_t\neq0$ and hence,

$$p_t\cdot(y_{a,t-1}+y_{bt})<p_t\cdot(y'_{a,t-1}+y'_{bt}).$$

So define a sequence $\{\pi_T\}_T$ in $\mathbb{R}_+$ by

$$\pi_T=\sum_{t=0}^{t=T}\big(p_t\cdot(y'_{a,t-1}+y'_{bt})-p_t\cdot(y_{a,t-1}+y_{bt})\big)$$

for every $T$, then it is nondecreasing and there exists a $T$ such that $\pi_T>0$. Thus, by the transversality condition, there exists a $T$ such that $\pi_T>p_{T+1}\cdot y_{aT}$. Fix such a $T$, then we have

$$\sum_{t=0}^{t=T}p_t\cdot(y'_{a,t-1}+y'_{bt})>\sum_{t=0}^{t=T}p_t\cdot(y_{a,t-1}+y_{bt})+p_{T+1}\cdot y_{aT}.$$

By rearranging terms and recalling the convention $y_{a,-1}=y'_{a,-1}=0$, we obtain

$$\sum_{t=0}^{t=T-1}(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at})+p_T\cdot y'_{bT}>\sum_{t=0}^{t=T}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at}).$$

Hence we must have either $p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at}>p_t\cdot y_{bt}+p_{t+1}\cdot y_{at}$ for some $t\leq T-1$, or $p_T\cdot y'_{bT}>p_T\cdot y_{bT}+p_{T+1}\cdot y_{aT}$. The first possibility is a direct violation to the assumption that $(y_0,y_1,\dots,y_t,\dots)$ is myopically profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)$. As for the second possibility, note that $(y'_{bT},0)\in Y$ by the possibility of truncation. Thus it is also a violation to the myopic profit maximization. Hence no such $(y'_0,y'_1,\dots,y'_t,\dots)$ can exist. Thus $(y_0,y_1,\dots,y_t,\dots)$ is weakly efficient.

**20.C.4**　(a) Let a production path $(y_0,y_1,\dots,y_t,\dots)$ be overall profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)>>0$. Then it is easy to check that $(y_0,y_1,\dots,y_t,\dots)$ be myopically profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)>>0$. Since $p_t\to0$, we have $\|p_t\|\to0$ and hence $p_{t+1}\cdot y_{at}\to0$. Thus the transversality condition is satisfied. Hence, by Proposition 20.C.1, $(y_0,y_1,\dots,y_t,\dots)$ is efficient.

(b) Let a (bounded) production path $(y_0,y_1,\dots,y_t,\dots)$ be myopically profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)>>0$ (with $\sum_t p_t<\infty$) and $(y'_0,y'_1,\dots,y'_t,\dots)$ be any other (bounded) production path. Then, by Exercise 20.C.2,

$$\sum_{t=0}^{t=T}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})\geq\sum_{t=0}^{t=T}(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at})$$

By the boundedness and $\sum_t p_t<\infty$, the limits of both sides as $T\to\infty$ exist and they satisfy

$$\sum_t(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})\geq\sum_t(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at})$$

Hence $(y_0,y_1,\dots,y_t,\dots)$ is overall profit maximizing.

**20.C.5**　[First printing errata: The overall difficulty level of this exercise should perhaps be B, although part (c) is harder, as already indicated.]

(a) Suppose that there is a production path $(y_0,y_1,\dots,y_t,\dots)$ that is myopically profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)>>0$ and is not $T$-efficient for some $T$. Then there exists another production path $(y'_0,y'_1,\dots,y'_t,\dots)$ such that $\#\{t:\ y_t\neq y'_t\}\leq T$, $y_{a,t-1}+y_{bt}\leq y'_{a,t-1}+y'_{bt}$ for every $t$, and $y_{a,t-1}+y_{bt}\neq y'_{a,t-1}+y'_{bt}$ for some $t$. Take a $T'$ so large that if $y_t\neq y'_t$, then $t\leq T'$. Then, by $p_t>>0$,

$$\sum_{t=0}^{t=T'+1}p_t\cdot(y_{a,t-1}+y_{bt})<\sum_{t=0}^{t=T'+1}p_t\cdot(y'_{a,t-1}+y'_{bt})$$

Here, the left-hand side is equal to

$$\sum_{t=0}^{t=T'}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})+p_{T'+1}\cdot y_{b,T'+1}$$

and the right-hand side is equal to

$$\sum_{t=0}^{t=T'}(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at})+p_{T'+1}\cdot y'_{b,T'+1}$$

Since $p_{T'+1}\cdot y_{b,T'+1}=p_{T'+1}\cdot y'_{b,T'+1}$ by the definition of $T'$,

$$\sum_{t=0}^{t=T'}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})<\sum_{t=0}^{t=T'}(p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at})$$

Hence there must exist a $t\leq T'$ such that

$$p_t\cdot y_{bt}+p_{t+1}\cdot y_{at}<p_t\cdot y'_{bt}+p_{t+1}\cdot y'_{at}$$

This contradicts the myopic profit maximization. (We could also apply Exercise 20.C.2 to derive this contradiction.) Hence $(y_0,y_1,\dots,y_t,\dots)$ must be $T$-efficient for all $T$.

(b) Let $(y_0,y_1,\dots,y_t,\dots)$ be a 2-efficient production plan, then, by the smoothness assumption, for each $t$, there exists a unique $q_t=(q_{bt},q_{at})\in\mathbb{R}^L_{++}\times\mathbb{R}^L_{++}$ such that $\|q_t\|=1$ and $q_t$ is an outward normal vector of $Y$ at $y_t$. By the 2-efficiency, for every $t$, there exists a $\beta_t>0$ such that $q_{a,t-1}=\beta_t q_{bt}$. Hence, just in the small-type discussion at the end of Section 20.C, there exists a price sequence $(p_0,p_1,\dots,p_t,\dots)$ such that $(y_0,y_1,\dots,y_t,\dots)$ be myopically profit-maximizing with respect to $(p_0,p_1,\dots,p_t,\dots)$ and $(p_t,p_{t+1})$ is proportional to $q_t=(q_{bt},q_{at})$ for every $t$. Hence $(p_0,p_1,\dots,p_t,\dots)>>0$. Therefore, by (a), $(y_0,y_1,\dots,y_t,\dots)$ is $T$-efficient for all $T$.

(c) Here is an example of general linear activity technologies for which the conclusion of (b) fails. Let $L=4$ and define the production set $Y$ to be the set of the $y=(y_b,y_a)\in\mathbb{R}^4\times\mathbb{R}^4$ that satisfies the following weak inequalities:

$$y_{\ell b}\leq0\quad\text{for every }\ell;$$

$$y_{1b}-\max(y_{1a},0)+\max(y_{2a},0)+2\max(y_{4a},0)\leq0;$$

$$y_{2b}+y_{3a}\leq0;$$

$$y_{3b}+y_{4a}\leq0.$$

Then $Y$ satisfies assumptions (i) through (iv) on page 737. It also exhibits a general linear activity model. In fact, the elementary activities are

$$v_1=(v'_1,v''_1)=(-1,0,0,0;1,0,0,0),$$

$$v_2=(v'_2,v''_2)=(-1,0,0,0;0,1,0,0),$$

$$v_3=(v'_3,v''_3)=(0,-1,0,0;0,0,1,0),$$

$$v_4=(v'_4,v''_4)=(0,0,-1,0;0,0,0,1),$$

$$v_5=(v'_5,v''_5)=(-1,0,0,0;0,0,0,1/2),$$

and the free disposal technologies.

This technology can be understood as follows: Good 1 is the primary factor, goods 2 and 3 are intermediate goods, and good 4 is the final output. The first elementary activity $v_1$ is a simple storage of the primary factor. The second one $v_2$ transforms one unit of the primary input into one unit of the first intermediate good. The third one $v_3$ transforms one unit of the first intermediate good into one unit of the second intermediate good. The fourth one $v_4$ transforms one unit of the second intermediate good into one unit of the final output. The last one $v_5$ transforms one unit of the primary input directly into a half unit of the final output.

The crucial feature of this technology is that there is two ways to produce the final output from the primary factor. The first way is to use $v_5$, which yields, at the next period, a half unit of the final output out of one unit of the primary factor. The second way is a round-about production: Use $v_2$, $v_3$, and then $v_4$. Although this takes three periods, one unit of the final output can be produced out of one unit of the primary factor.

Now consider the following two production paths $(y_0,y_1,\dots,y_t,\dots)$ and $(y'_0,y'_1,\dots,y'_t,\dots)$:

$$y_0=v_1,\quad y_1=v_1,\ y_2=v_5,\quad\text{and }y_t=0\quad\text{for all }t\geq3;$$

$$y'_0=v_2,\quad y'_1=v_3,\quad y'_2=v_4,\quad\text{and }y'_t=0\quad\text{for all }t\geq3.$$

Then

$$y_{b0}=(-1,0,0,0),$$

$$y_{a0}+y_{b1}=y_{a1}+y_{b2}=0,$$

$$y_{a2}+y_{b3}=(0,0,0,1/2),$$

$$y_{a,t-1}+y_{bt}=0\quad\text{for all }t\geq4.$$

$$y'_{b0}=(-1,0,0,0),$$

$$y'_{a0}+y'_{b1}=y'_{a1}+y'_{b2}=0,$$

$$y'_{a2}+y'_{b3}=(0,0,0,1),$$

$$y'_{a,t-1}+y'_{bt}=0\quad\text{for all }t\geq4.$$

Hence $(y_0,y_1,\dots,y_t,\dots)$ is inferior to $(y'_0,y'_1,\dots,y'_t,\dots)$. Thus $(y_0,y_1,\dots,y_t,\dots)$ is not 3-efficient. We shall show that $(y_0,y_1,\dots,y_t,\dots)$ is nevertheless 2-efficient. So suppose that a production path $(y''_0,y''_1,\dots,y''_t,\dots)$ satisfies $\#\{t:\ y''_t\neq y_t\}\leq2$ and

$$y''_{a,t-1}+y''_{bt}\geq y_{a,t-1}+y_{bt}$$

for all $t$. We need to show that, in fact,

$$y''_{a,t-1}+y''_{bt}=y_{a,t-1}+y_{bt}$$

for all $t$.

Suppose first that if $y''_t\neq y_t$ and $y''_{t'}\neq y_{t'}$, then $|t-t'|\geq2$. Then we must have $y''_t\geq y_t$ and $y''_{t'}\geq y_{t'}$. Hence $y''_t=y_t$ and $y''_{t'}=y_{t'}$. Thus

$$y''_{a,t-1}+y''_{bt}=y_{a,t-1}+y_{bt}$$

for all $t$.

Suppose now that there exists a $t$ such that $y''_s=y_s$ for any $s\in\{t,t+1\}$, then

$$y''_{bt}\geq y_{bt},$$

$$y''_{at}+y''_{b,t+1}\geq y_{at}+y_{b,t+1},$$

$$y''_{a,t+1}\geq y_{a,t+1}.$$

If $t\geq3$, then $y''_{bt}\geq0$ and hence $y''_t=0=y_t$. Thus $y''_{b,t+1}\geq0$ and hence $y''_{t+1}=0=y_{t+1}$. If $t=2$, then $y''_{b2}\geq(-1,0,0,0)$ and $y''_{a2}\geq y''_{b3}+y''_{a2}\geq(0,0,0,1/2)$. Thus $y''_2=y_2$ and hence $y''_3=y_3$. If $t=1$, then $y''_{2b1}\geq0$ and hence $y''_{2b1}=0$ and $y''_{3a1}=0$. By $y''_{4a2}\geq1/2$, we must have $y''_{1b2}\leq-1$. Thus, by $y''_{1a1}+y''_{1b2}\geq0$, we must have $y''_{1a1}\geq1$. Hence $y''_{1b1}\leq-1$. Since $y''_{1b1}\geq y_{1b1}=-1$, we actually have $y''_{1b1}=-1$. Thus, by $y''_{1a1}\geq1$, $y''_1=y_1$. Hence $y''_2=y_2$. Finally, if $t=0$, then $y''_{1a1}\geq1$ and hence $y''_{1b1}\leq-1$. By $y''_{1a0}+y''_{1b1}\geq0$, $y''_{1a0}\geq1$. Hence $y''_{1b0}\leq-1$. Since $y''_{1b0}\geq y_{1b0}=-1$, we actually have $y''_{1b0}=-1$. Thus, by $y''_{1a0}\geq1$, $y''_0=y_0$. Hence $y''_1=y_1$.

[It will be instructive to see how the smoothness assumption of (b) is violated and the argument in the above answer to (b) does not go through. Define $Z=\{(z_0,z_1,z_2)\in\mathbb{R}^4\times\mathbb{R}^4\times\mathbb{R}^4$: there exist $y''_0\in Y$ and $y''_1\in Y$ such that $z_0=y''_{b0}$, $z_1=y''_{a0}+y''_{b1}$, and $z_2=y''_{a1}\}$, then $Z$ is the set of three-period production paths (made up by two production plans) and it is closed and convex. Since the production path $(y_0,y_1,\dots,y_t,\dots)$ is 2-efficient, the vector $(y_{bt},\,y_{at}+y_{b,t+1},\,y_{a,t+1})$ belong to the boundary of $Z$ for every $t$. By the supporting hyperplane theorem (Theorem M.G.3), there is a nonzero supporting vector $q_0=(q_{00},q_{10},q_{20})\in\mathbb{R}^4\times\mathbb{R}^4\times\mathbb{R}^4$ of $Z$ at $(y_{b0},\,y_{a0}+y_{b1},\,y_{a1})$ and there is another nonzero supporting vector $q_1=(q_{11},q_{21},q_{31})\in\mathbb{R}^4\times\mathbb{R}^4\times\mathbb{R}^4$ of $Z$ at $(y_{b1},\,y_{a1}+y_{b2},\,y_{a2})$. We shall now show by contradiction that, unlike the case of smooth production sets, it is impossible that $(q_{10},q_{20})=(q_{11},q_{21})$. Suppose so. By multiplying positive scalars if necessary, we can assume that $q_{110}=q_{111}=1$. Then, since $q_{00}\cdot y_{b0}+q_{10}\cdot y_{a0}=q_{00}\cdot v'_1+q_{10}\cdot v''_1=0$, $q_{100}=q_{110}=1$. Since $q_{00}\cdot v'_2+q_{10}\cdot v''_2\leq0$, $q_{211}\leq q_{110}=1$. On the other hand, since $q_{11}\cdot y_{b1}+q_{21}\cdot y_{a1}=q_{11}\cdot v'_1+q_{21}\cdot v''_1=0$, $q_{121}=q_{111}=1$. Since $q_{21}\cdot y_{b2}+q_{31}\cdot y_{a2}=q_{21}\cdot v'_5+q_{31}\cdot v''_5=0$, $q_{431}=2q_{121}=2$. Since $q_{21}\cdot v'_4+q_{31}\cdot v''_4\leq0$, $q_{321}\geq q_{431}=2$. Since $q_{11}\cdot v'_3+q_{21}\cdot v''_3\leq0$, $q_{211}\geq q_{321}\geq2$. We have thus got $2\leq q_{211}\leq1$, a contradiction.]

**20.C.6**　By the first-order conditions for myopic profit maximization in Example 20.C.6, if we define $w_t=q_{t+1}\nabla F_2(k_t,\ell_t)$ for each $t$, then $(k_0,k_1,\dots,k_t,\dots)$ is myopic profit maximizing for $((q_0,w_0),(q_1,w_1),\dots,(q_t,w_t),\dots)$.

**20.D.1**　[First printing errata: The budget constraint of problem (20.C.3) should be (20.C.4).] We denote a sequence of money borrowed and lent at each period by $(m_0,m_1,\dots,m_t,\dots)$. Then the sequential budget constraints are

$$p_t\cdot c_t\leq p_t\cdot\omega_t+m_t\quad\text{for each }t,$$

$$\sum_t m_t\leq0.$$

We shall now prove that these sequential budget constraints are equivalent to the single budget constraint of (20.D.4). We assume that the infinite sum $\lim_{T\to\infty}\sum_{t=0}^{t=T}p_t\cdot\omega_t=\sum_t p_t\cdot\omega_t$ exists and is finite. (Otherwise, the single budget constraint would be strictly larger than the sequential budget constraint, because the former would impose no constraint but the latter would do.)

Suppose first that a consumption stream $(c_0,c_1,\dots,c_t,\dots)$ satisfies the single budget constraint. Define a sequence $(m_0,m_1,\dots,m_t,\dots)$ by $m_t=p_t\cdot c_t-p_t\cdot\omega_t$ for each $t$, then the budget constraint at each period is satisfied. Moreover, since the infinite sum $\lim_{T\to\infty}\sum_{t=0}^{t=T}p_t\cdot c_t=\sum_t p_t\cdot c_t$ exists, the infinite sum $\sum_t m_t=\sum_t(p_t\cdot c_t-p_t\cdot\omega_t)$ also exists and equals $\sum_t p_t\cdot c_t-\sum_t p_t\cdot\omega_t\leq0$. Thus $\sum_t m_t\leq0$.

Suppose conversely that

$$((c_0,m_0),(c_1,m_1),\dots,(c_t,m_t),\dots)$$

satisfies the sequential budget constraints. Since $p_t\cdot c_t\geq0$, the sequence $\{\sum_{t=0}^{t=T}p_t\cdot c_t\}_T$ is nonnegative and nondecreasing. Moreover, for every $\varepsilon>0$ and for every sufficiently large $T$,

$$\sum_{t=0}^{t=T}p_t\cdot c_t\leq\sum_{t=0}^{t=T}p_t\cdot\omega_t+\sum_{t=0}^{t=T}m_t<\sum_t p_t\cdot\omega_t+\varepsilon.$$

Thus the infinite sum $\lim_{T\to\infty}\sum_{t=0}^{t=T}p_t\cdot c_t=\sum_t p_t\cdot c_t$ exists and is not greater than $\sum_t p_t\cdot\omega_t$.

**20.D.2**　To show that (ii') implies (ii), let $(y_b,y_a)\in Y$, then the infinite sum $\sum_{s\leq t}(p_s\cdot y^*_{bs}+p_{s+1}\cdot y^*_{as})+(p_t\cdot y_b+p_{t+1}\cdot y_a)$ exists and, by (ii'),

$$\sum_s(p_s\cdot y^*_{bs}+p_{s+1}\cdot y^*_{as})\geq\sum_{s\leq t}(p_s\cdot y^*_{bs}+p_{s+1}\cdot y^*_{as})+(p_t\cdot y_b+p_{t+1}\cdot y_a).$$

Thus

$$p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at}\geq p_t\cdot y_b+p_{t+1}\cdot y_a.$$

Hence (ii) holds.

To show the converse, let $(y_0,y_1,\dots,y_t,\dots)$ be a feasible production path. The myopic profit maximization implies that, for every $T$,

$$\sum_{t=0}^{t=T}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})\geq\sum_{t=0}^{t=T}(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at}).$$

Since $0\in Y$, $p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at}\geq0$ for every $t$. Together with $w<\infty$, the limit $\lim_{T\to\infty}\sum_{t=0}^{t=T}(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at})=\sum_t(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at})$ exists (and it is finite). Hence

$$\sum_{t=0}^{t=T}(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at})\leq\sum_t(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at}).$$

Thus $\sum_{t=0}^{t=T}(p_t\cdot y_{bt}+p_{t+1}\cdot y_{at})\leq\sum_t(p_t\cdot y^*_{bt}+p_{t+1}\cdot y^*_{at})$ for every $T$.

**20.D.3**　By the definition, a consumption stream $(c_0,c_1,\dots,c_t,\dots)$ is myopically utility-maximizing if and only if, for every $t$, $(c_t,c_{t+1})$ solves the following maximization problem:

$$\text{Max}_{(c'_t,c'_{t+1})}\ u(c'_t)+\delta u(c'_{t+1})$$

$$\text{s.t.}\quad p_t\cdot c'_t+p_{t+1}\cdot c'_{t+1}\leq p_t\cdot c_t+p_{t+1}\cdot c_{t+1}.$$

Thus, by the interiority assumption $(c_0,c_1,\dots,c_t,\dots)\gg0$, the necessary and sufficient first-order condition for the above maximization problem is that there exists $\lambda_t>0$ for which (20.D.5) holds. Hence (20.D.5) is equivalent to the myopic utility maximization.

**20.D.4**　We shall prove that $p_Tc_T/(\sum_{t\geq T}p_tc_t)=1-\delta$ for all $T$. As shown in Example 20.D.i, $p_Tc_T=\delta^T(1-\delta)w$. Also,

$$\sum_{t\geq T}p_tc_t=\{(1-\delta)w\sum_{t\geq T}\delta^t=(1-\delta)w\delta^T/(1-\delta)=\delta^Tw.$$

Hence $p_Tc_T/(\sum_{t\geq T}p_tc_t)=\delta^T(1-\delta)w/\delta^Tw=1-\delta$.

**20.D.5**　Define $k^*=(\alpha\delta)^{1/(1-\alpha)}>0$, then $1-\delta F'(k^*)=0$, $1-\delta F'(k_t)>0$ if $k_t>k^*$, and $1-\delta F'(k_t)<0$ if $k_t<k^*$. Let $(k_0,k_1,\dots,k_t,\dots)$ be an optimal investment policy, then the Euler equation is

$$1-\delta F'(k_t)+g'(k_t-k_{t-1})=\delta g'(k_{t+1}-k_t)$$

for every $t\geq1$. We shall prove that:

**Claim 1.**　If $\bar k_0\geq k^*$, then $(k_0,k_1,\dots,k_t,\dots)=(\bar k_0,k^*,\dots,k^*,\dots)$.

**Claim 2.**　If $\bar k_0<k^*$, then $k_t>k_{t-1}$ for every $t\geq1$ and $k_t\to k^*$ as $t\to\infty$.

To this end, it is convenient to first establish the following lemmas:

**Lemma 1.**　For every $t\geq1$; $1-\delta F'(k_t)+g'(k_t-k_{t-1})\geq0$.

**Lemma 2.**　There is no $t\geq1$ such that $k_t\geq k^*$ and

$$1-\delta F'(k_t)+g'(k_t-k_{t-1})>0.$$

Lemma 1 follows directly from the Euler equation and $g'(k_{t+1}-k_t)\geq0$. We shall prove Lemma 2 by contradiction. Suppose that there is a $t\geq1$ such that $k_t\geq k^*$ and $1-\delta F'(k_t)+g'(k_t-k_{t-1})>0$. Then $1-\delta F'(k_t)\geq0$ and hence

$$\delta g'(k_{t+1}-k_t)=1-\delta F'(k_t)+g'(k_t-k_{t-1})>0.$$

Thus, by $\delta\in(0,1)$,

$$g'(k_{t+1}-k_t)>1-\delta F'(k_t)+g'(k_t-k_{t-1})$$

and

$$k_{t+1}-k_t>k_t-k_{t-1}\geq0.$$

Write $\xi=1-\delta F'(k_t)+g'(k_t-k_{t-1})>0$. We shall now prove that $g'(k_{\tau+1}-k_\tau)>\xi$ for every $\tau\geq t$. We have already shown this for $\tau=t$. Let $\tau>t$ and assume that

$$g'(k_{\tau'+1}-k_{\tau'})>\xi$$

for every $\tau'\in\{t,t+1,\dots,\tau-1\}$. Then, $k_\tau>k^*$ and hence $1-\delta F'(k_\tau)>0$. Thus, by the Euler equation, $\delta g'(k_{\tau+1}-k_\tau)-g'(k_\tau-k_{\tau-1})>0$. Hence $g'(k_{\tau+1}-k_\tau)>g'(k_\tau-k_{\tau-1})>\xi$. Thus $\beta(k_{\tau+1}-k_\tau)^{\beta-1}>\xi$, that is, $k_{\tau+1}-k_\tau>(\xi/\beta)^{1/(\beta-1)}$.

Therefore, the $(t-1)$-period backward shift investment policy $(k_{t-1},k_t,\dots)$ is strictly increasing and unbounded. Hence, for any sufficiently large $\tau\geq t$, we have $k_\tau>1$ and hence

$$F(k_\tau)-k_{\tau+1}<F(k_\tau)-k_\tau=k_\tau^\alpha-k_\tau<0.$$

This contradicts the feasibility of the optimal investment policy. The proof is thus completed.

We now prove Claim 1. Suppose first that there is a $t\geq1$ such that $k_t<k^*$. By taking $t$ smaller if necessary, we can assume that if $k_\tau<k^*$, then $\tau\geq t$. Then $k_t<k^*\leq k_{t-1}$ and hence $1-\delta F'(k_t)+g'(k_t-k_{t-1})<0$, a contradiction to Lemma 1. Thus $k_t\geq k^*$ for every $t\geq1$. Suppose next that there is a $t\geq1$ such that $k_t>k^*$. By taking $t$ smaller if necessary, we can assume that if $k_\tau>k^*$, then $\tau\geq t$. Then $k_t>k^*$ and hence

$$1-\delta F'(k_t)+g'(k_t-k_{t-1})>0,$$

a contradiction to Lemma 2. Thus $k_t\leq k^*$ for every $t\geq1$. We have thus proved Claim 1.

We next prove Claim 2. We shall first prove by contradiction that $k_t<k^*$ for every $t\geq1$. Suppose that there is a $t\geq1$ such that $k_t\geq k^*$. By taking $t$ smaller if necessary, we can assume that if $k_\tau\geq k^*$, then $\tau\geq t$. Then $k_t\geq k^*>k_{t-1}$ and hence $1-\delta F'(k_t)+g'(k_t-k_{t-1})>0$, a contradiction to Lemma 2. Thus $k_t<k^*$ for every $t\geq1$.

We shall next prove by contradiction that $k_t>k_{t-1}$ for every $t\geq1$. Suppose that there is a $t\geq1$ such that $k_t\leq k_{t-1}$, then $g'(k_t-k_{t-1})=0$ and thus, by Lemma 1, $1-\delta F'(k_t)\geq0$. But this contradicts $k_t<k^*$. Hence $k_t>k_{t-1}$ for every $t\geq1$.

We shall finally prove that $k_t\to k^*$. Since $F(k_t)-k_{t+1}\geq F(k_t)-k_t=k_t^\alpha-k_t\geq0$, we must have $k_t\leq1$ for every $t\geq1$. Thus the investment policy $(k_0,k_1,\dots,k_t,\dots)$ is bounded. We have shown that it is also increasing. Hence it has a limit, which we denote by $k^{**}$. By taking $t\to\infty$ in the Euler equation, we obtain $1-\delta F'(k^{**})=0$, that is, $k^{**}=k^*$. The proof is thus completed.

**20.D.6**　We shall prove that an interior investment policy $(k^*_0,k^*_1,\dots,k^*_t,\dots)$ satisfies the Euler equations (20.D.9) if and only if it solves the following maximization problem:

$$\text{Max}\quad\sum_t\delta^tu(k_{t-1},k_t)$$

$$\text{s.t.}\quad(k_{t-1},k_t)\in A\ \text{for every}\ t,\ k_0=\bar k_0,\ \text{and}\ \#\{t:k_t\neq k^*_t\}<\infty.$$

But $(k^*_0,k^*_1,\dots,k^*_t,\dots)$ solves the above maximization problem if and only if it solves the following maximization problem for every $T$:

$$\text{Max}\quad\sum_{t=0}^{t=T+1}\delta^tu(k_{t-1},k_t)$$

$$\text{s.t.}\quad(k_{t-1},k_t)\in A\ \text{for every}\ t\leq T,\ k_0=\bar k_0,\ \text{and}\ k_{T+1}=k^*_{T+1}.$$

But the necessary and sufficient first-order condition for a (interior) maximum of the above problem with terminal period $T+1$ is that the Euler equation (20.D.9) holds for $t\in\{1,\dots,T\}$. Thus the investment policy $(k^*_0,k^*_1,\dots,k^*_t,\dots)$ satisfies the Euler equations (20.D.9) for every $t$ if and only if it solves the first maximization problem.

**20.D.7**　By the functional forms given,

$$\nabla_2u(k_{t-1},k_t)+(1/2)\nabla_1u(k_t,k_{t+1})=-1/(2k_{t-1}-k_t)+1/(2k_t-k_{t+1})=0.$$

Hence, by multiplying $(2k_{t-1}-k_t)(2k_t-k_{t+1})$ to both sides, we obtain

$$-(2k_t-k_{t+1})+(2k_{t-1}-k_t)=k_{t+1}-3k_t+2k_{t-1}=0.$$

Hence $k_{t+1}=3k_t-2k_{t-1}$. By substituting the given solution

$$k_t=k_0+(k_1-k_0)(2^t-1)$$

into this equality, we obtain

$$3(k_0+(k_1-k_0)(2^t-1))-2(k_0+(k_1-k_0)(2^{t-1}-1))$$

$$=k_0+(k_1-k_0)(3\cdot2^t-2^t-1)$$

$$=k_0+(k_1-k_0)(2^{t+1}-1)=k_{t+1}.$$

[By the standard technique from linear difference equations, we can show that the above solution is in fact the unique one.]

**20.D.8**　Let $k$ and $k'$ be two initial capital investment, and $\lambda\in[0,1]$. Let $(k_0,k_1,\dots,k_t,\dots)$ and $(k'_0,k'_1,\dots,k'_t,\dots)$ satisfy $(k_{t-1},k_t)\in A$ and $(k'_{t-1},k'_t)\in A$ for every $t$, $k_0=k$, $k'_0=k'$, $V(k)=\sum_t\delta^tu(k_{t-1},k_t)$, and $V(k')=\sum_t\delta^tu(k'_{t-1},k'_t)$. Then the trajectory

$$(\lambda k_0+(1-\lambda)k'_0,\ \lambda k_1+(1-\lambda)k'_1,\dots,\lambda k_t+(1-\lambda)k'_t,\dots)$$

satisfies $\lambda k_0+(1-\lambda)k'_0=\lambda k+(1-\lambda)k'$ and

$$(\lambda k_{t-1}+(1-\lambda)k'_{t-1},\ \lambda k_t+(1-\lambda)k'_t)\in A$$

for every $t$, because $A$ is convex. By the (strict) concavity of $u(\cdot)$

$$\sum_t\delta^tu(\lambda k_{t-1}+(1-\lambda)k'_{t-1},\ \lambda k'_t+(1-\lambda)k'_t)\geq\lambda\sum_t\delta^tu(k'_{t-1},k'_t)+(1-\lambda)\sum_t\delta^tu(k'_{t-1},k'_t).$$

By the definition,

$$V(\lambda k+(1-\lambda)k')\geq\sum_t\delta^tu(\lambda k_{t-1}+(1-\lambda)k'_{t-1},\ \lambda k_t+(1-\lambda)k'_t).$$

Hence

$$V(\lambda k+(1-\lambda)k')\geq\lambda V(k)+(1-\lambda)V(k').$$

We have thus established property (i). Property (ii) follows directly from (20.D.11).

**20.D.9**　For any given $k$, define a function $f(\cdot)$ by

$$f(z)=V(k+z)-(u(k+z,\psi(k))+\delta V(\psi(k))),$$

then, by property (ii), $f(z)\geq0$ for every $z$ and $f(0)=0$. Thus $f'(0)=0$ and $f''(0)\geq0$. But here

$$f'(0)=V'(k)-\nabla_1u(k,\psi(k)),$$

$$f''(0)=V''(k)-\nabla^2_{11}u(k,\psi(k)).$$

Thus $V'(k)=\nabla_1u(k,\psi(k))$ and $V''(k)\geq\nabla^2_{11}u(k,\psi(k))$.

**20.E.1**　By giving up one unit of good $\ell$ at period $t$, a consumer can save $p_{\ell t}$ units of money. With this amount of money, he can buy $p_{\ell t}/p_{\ell,t+1}$ units of good $\ell$ at period $t+1$. Since $p_{\ell t}/p_{\ell,t+1}=1+r$, $r$ can be interpreted as the rate of interest.

**20.E.2**　(a) Let $(y_0,y_1,\dots,y_t,\dots)$ be a proportional, efficient production path and assume that $y_t=(1+n)y_{t-1}$ for every $t$. Let $\bar q=(\bar q_0,\bar q_1)\in\mathbb{R}^L\times\mathbb{R}^L$ be a vector that supports $Y$ at $y_0$. Then, by the constant returns to scale, $\bar q$ supports $Y$ at $y_t$ for every $t$. By the small-type discussion at the end of Section 20.C, there exists a price path $(p_0,p_1,\dots,p_t,\dots)$ with respect to which the production path $(y_0,y_1,\dots,y_t,\dots)$ is myopically profit-maximizing. But this implies that for every $t$, there exists $\lambda_t>0$ such that $(p_t,p_{t+1})=\lambda_t(\bar q_0,\bar q_1)$. This, in particular, implies that $p_t=\lambda_t\bar q_0$, $p_{t+1}=\lambda_t\bar q_1$, $p_t=\lambda_{t-1}\bar q_1$, and $p_{t+1}=\lambda_{t+1}\bar q_0$. Thus $p_{t+1}=(\lambda_t/\lambda_{t-1})p_t=(\lambda_{t+1}/\lambda_t)p_t$. Thus $\lambda_t/\lambda_{t-1}=\lambda_{t+1}/\lambda_t$. Denote this ratio by $\alpha$, then we have $p_t=\alpha^tp_0$.

(b) We shall prove the following assertion: Let $(y_0,y_1,\dots,y_t,\dots)$ be a proportional production path such that $y_t=(1+n)y_{t-1}$ for every $t$, and assume that it can be myopically supported by a price sequence $(p_0,p_1,\dots,p_t,\dots)$ such that $p_t=\alpha^tp_0$ for every $t$. Define $r=(1-\alpha)/\alpha$. Then, the production path is efficient if $r>n$; it is not efficient if $r<n$.

The proof of this assertion is as follows: Suppose first that $r>n$. Then $p_{t+1}\cdot y_{at}=((1+r)^{-t}p_0)\cdot((1+n)^ty_{a0})=((1+n)/(1+r))^tp_0\cdot y_{a0}$. Since $(1+n)/(1+r)<1$, $p_{t+1}\cdot y_{at}\to0$ as $t\to\infty$. Thus the transversality condition (Proposition 20.C.1) is satisfied. Thus the proportional path is efficient.

Suppose next that $r<n$. Consider a vector $((1+n)^{-1}e,-e)$, where $e=(1,\dots,1)\in\mathbb{R}^L$. Then

$$(p_0,(1+r)^{-1}p_0)\cdot((1+n)^{-1}e,-e)=((1+n)^{-1}-(1+r)^{-1})p_0\cdot e<0.$$

Thus, for any sufficiently small $\varepsilon>0$,

$$y'_0=y_0+\varepsilon((1+n)^{-1}e,-e)\in Y.$$

Hence, if we define

$$y'_t=(1+n)^ty'_0=y_t+\varepsilon((1+n)^{t-1}e,-(1+n)^te),$$

then $y'_t\in Y$ by the constant returns to scale. But here,

$$y'_{b0}=y_{b0}+\varepsilon(1+n)^{-1}e$$

and

$$y'_{a,t-1}+y'_{bt}=y_{a,t-1}+y_{bt}$$

for every $t\geq0$. Thus the alternative production path $(y'_0,y'_1,\dots,y'_t,\dots)$ Pareto dominates $(y_0,y_1,\dots,y_t,\dots)$. Hence the latter is not efficient.

**20.E.3**　Let a production path $(k_0,k_1,\dots,k_t,\dots)$ be as in the statement of this exercise, then $F(k_t)\leq F(\bar k-\varepsilon)$. Define a output price sequence $(q_0,q_1,\dots,q_t,\dots)$ by $q_0=1$ and $q_t=q_{t-1}/\nabla_1F(k_{t-1},1)$ for every $t\geq1$. Then $\nabla_1F(k_t,1)\geq\nabla_1F(\bar k-\varepsilon,1)>\nabla_1F(\bar k,1)=1$. Thus $q_t\leq q_0/(\nabla_1F(\bar k-\varepsilon,1))^t$. Since $q_0/(\nabla_1F(\bar k-\varepsilon,1))^t\to0$, $q_t\to0$. Hence (20.C.2) holds. Thus, as explained in Example 20.C.6, $(k_0,k_1,\dots,k_t,\dots)$ is efficient.

**20.E.4**　Property (i) follows from $c'(k)=\nabla_1F(k,1)-1$, $c''(k)=\nabla^2_1F(k,1)<0$, and $\nabla_1F(\bar k,1)=1$. Property (ii) follows from $r'(k)=\nabla^2_1F(k,1)<0$. For property (iii), note first that $\nabla_1F(k,1)k+\nabla_2F(k,1)=F(k,1)$ by the homogeneity and Euler's formula (Theorem M.B.2). Thus $w(k)=F(k,1)/\nabla_1F(k,1)-k$. By differentiating both sides with respect to $k$, we obtain

$$w'(k)=-\frac{\nabla^2_1F(k,1)}{(\nabla_1F(k,1))^2}F(k,1).$$

Since $\nabla^2_1F(k,1)<0$ by the concavity, $w'(k)>0$.

**20.E.5**　For a path $(k_0,k_1,\dots,k_t,\dots)$ of the $N$ investment goods (and labor inputs $\ell_t=1$ for every $t$), according to the notation in Example 20.C.4, the input at period $t-1$ is equal to $(-k_{t-1},0,-1)$ and output at period $t$ is equal to $(k_t,G(k_{t-1},k_t),0)$. Hence the profit at period $t-1$ is equal to

$$q_t\cdot k_t+s_tG(k_{t-1},k_t)-q_{t-1}\cdot k_{t-1}-w_{t-1}.$$

If a steady state $k$ is myopically supported by price sequence $(s_t,q_t)$, then this profit is maximized at $(k_{t-1},k_t)=(k,k)$. The first-order condition for the maximum with respect to $k_{t-1}$ is $s_t\nabla_1G(k,k)-q_{t-1}=0$. This proves the first equality of (20.E.1). The second equality is the first-order condition for with respect to $k_t$, which is $q_t+s_t\nabla_2G(k,k)=0$.

**20.E.6**　If $N=1$, then (20.E.1) implies that $q_t/q_{t+1}=-\nabla_1G(k,k)/\nabla_2G(k,k)$. But the right-hand side is nothing but the slope of the level curve at $(k,k)$.

**20.E.7**　[First printing errata: On the last line of this exercise, the inequality $\alpha<F(k,k')$ should be replaced by $\alpha<G(k,k')$.] By differentiating both sides of $G(k,k'+\alpha)=G(k,k')-\alpha$ with respect to $\alpha$ and evaluating at $\alpha=0$, we obtain $\nabla_2G(k,k')=-1$. Thus, by the second equality of (20.E.1), $q_t=s_t$ for every $t$. By the first equality, $\nabla_1G(k,k)=q_{t-1}/q_t$. Hence $r(k)=\nabla_1G(k,k)-1$. Thus $r'(k)=\nabla^2_1G(k,k)+\nabla_2\nabla_1G(k,k)$. But here $\nabla_2\nabla_1G(k,k)=\nabla_1\nabla_2G(k,k)=0$ since $\nabla_2G(k,k')=-1$ for every $(k,k')$. Hence $r'(k)=\nabla^2_1G(k,k)<0$. The assertion thus follows.

**20.E.8**　Assuming that $\ell_t=(1+n)^t$ for every $t$, the per-capita surplus maximization problem among the proportional production paths with rate $n$ of growth can be written as

$$\text{Max}_{k_0\geq0}\quad F(k_0,1+n)/(1+n)-k_0.$$

The first-order condition for a maximum is $\nabla_1F(k_0,1+n)/(1+n)-1=0$. Thus the interest rate $\nabla_1F(k,1)-1$ is equal to $n$.

**20.E.9**　Suppose that the golden rule path $(\bar y,\bar y,\dots,\bar y,\dots)$ constitutes an equilibrium with a price sequence $(p_0,p_1,\dots,p_t,\dots)$. Then the golden rule path must be myopically supported by this price sequence. Under the smoothness assumption of $Y$, it is a unique supporting price sequence (up to a scalar multiplication). Thus, by Definition 20.E.2, it must be constant. So let $\bar p=p_t$ for every $t$.

By the equilibrium condition (20.D.2), $c_t=\bar y_a+\bar y_b+\omega_t$. Assuming that the sequence $(\omega_0,\omega_1,\dots,\omega_t,\dots)$ of initial endowments is constant, the sequence $(c_0,c_1,\dots,c_t,\dots)$ of consumptions is also constant. So let $\bar c=c_t$. Since this consumption sequence is myopically utility-maximizing (Definition 20.D.2), Exercise 20.D.2 implies that for every $t$ there exists $\lambda_t>0$ such that $\lambda_t\bar p=\nabla u(\bar c)$ and $\lambda_t\bar p=\delta\nabla u(\bar c)$. But since $\delta<1$, this is a contradiction.

**20.F.1**　Define $X=\{x=(x_1,x_2)\in\mathbb{R}^2_+:x_1+x_2=a\}$. Write $\gamma(w)=(\gamma_1(w),\gamma_2(w))\in\mathbb{R}^2_+$. Then $\gamma(x_1+x_2)\in X$ for every $x=(x_1,x_2)\in X$. Define $\xi:X\to\mathbb{R}$ by

$$\xi(x)=(x_1+x_2)^{1/2}$$

and $\zeta:X\to\mathbb{R}$ by

$$\zeta(x)=\|x-\gamma(x_1+x_2)\|^2=((x_1-\gamma_1(x_1+x_2))^2+((x_2-\gamma_2(x_1+x_2))^2.$$

Then $\xi(\cdot)$ is twice continuously differentiable on $\{x\in X:x\neq0\}$ and $\zeta(\cdot)$ is twice continuously differentiable on $X$.

For the gradients of these functions, note that

$$\nabla\xi(x)=(1/2)(x_1+x_2)^{-1/2}\begin{bmatrix}1\\1\end{bmatrix}>>(1/2)a^{-1/2}\begin{bmatrix}1\\1\end{bmatrix}.$$

Since $\nabla\xi(\cdot):X\to\mathbb{R}^2$ is continuous, there exists a $\beta_1>0$ such that $\nabla\xi(x)<<\beta_1\begin{bmatrix}1\\1\end{bmatrix}$ for every $x\in X$. Define $\varepsilon_1=(1/2)a^{-1/2}\beta_1^{-1}>0$, then $\varepsilon\nabla\zeta(x)<<(1/2)a^{-1/2}\begin{bmatrix}1\\1\end{bmatrix}$ for every $\varepsilon\in(0,\varepsilon_1)$ and $x\in X$. Hence $\nabla\xi(x)-\varepsilon\nabla\zeta(x)>>0$ for every $\varepsilon\in(0,\varepsilon_1)$ and $x\in X$.

As for the Hessians, note that

$$D^2\xi(x)=(-1/4)(x_1+x_2)^{-3/2}\begin{bmatrix}1&1\\1&1\end{bmatrix}.$$

Thus $D^2\xi(x)$ is negative semidefinite on $\mathbb{R}^2$ and negative definite on $\{v\in\mathbb{R}^2:v_1+v_2\neq0\}$. Note also that, for every $x\in X$, $x'\in X$, and $v\in\mathbb{R}^2$, if $0<x_1+x_2<x'_1+x'_2$ and $v_1+v_2\neq0$, then $v\cdot D^2\xi(x)v<v\cdot D^2\xi(x')v<0$. On the other hand, for every $v\in\mathbb{R}^2$ with $v_1+v_2=0$ and $c\in\mathbb{R}$, $\gamma(x_1+x_2+c(v_1+v_2))=\gamma(x_1+x_2)$ and hence, by denoting the $2\times2$ identity matrix by $I$, we have

$$d\zeta(x+cv)/dc$$

$$=\nabla\zeta(x+cv)\cdot v$$

$$=2(x+cv-\gamma(x_1+x_2))\cdot(I-\begin{bmatrix}\gamma_1'(x_1+x_2)&\gamma_1'(x_1+x_2)\\\gamma_2'(x_1+x_2)&\gamma_2'(x_1+x_2)\end{bmatrix})v$$

$$=2(x-\gamma(x_1+x_2))\cdot(I-\begin{bmatrix}\gamma_1'(x_1+x_2)&\gamma_1'(x_1+x_2)\\\gamma_2'(x_1+x_2)&\gamma_2'(x_1+x_2)\end{bmatrix})v$$

$$+(2c)v\cdot(I-\begin{bmatrix}\gamma_1'(x_1+x_2)&\gamma_1'(x_1+x_2)\\\gamma_2'(x_1+x_2)&\gamma_2'(x_1+x_2)\end{bmatrix})v$$

$$=2(x-\gamma(x_1+x_2))\cdot v+(2c)\|v\|^2.$$

Thus $d^2\zeta(x+cv)/dc^2=2\|v\|^2>0$. On the other hand, by the definition, $d^2\zeta(x+cv)/dc^2|_{c=0}=v\cdot D^2\zeta(x)v$. Hence $v\cdot D^2\zeta(x)v>0$.

Now define $S=\{v\in\mathbb{R}^2:\|v\|=1\}$. Consider the function $(x,v)\to v\cdot D^2\zeta(x)v$ defined on $X\times S$. Since this function is continuous and $X\times S$ is compact, there exists $\beta_1<0$ such that $v\cdot D^2\zeta(x)v\geq\beta_1$ for every $(x,v)\in X\times S$.

We shall now prove that there exists a $c>0$ such that, for every $x\in X$ and $v\in S$, if $\|v-\begin{bmatrix}2^{-1/2}\\-2^{-1/2}\end{bmatrix}\|<c$ or $\|v-\begin{bmatrix}-2^{-1/2}\\2^{-1/2}\end{bmatrix}\|<c$, then $v\cdot D^2\zeta(x)v>0$.

In fact, suppose that this claim is false, then, for each positive integer $n$, there exists a $(x^n,v^n)\in X\times S$ such that $\|v^n-\begin{bmatrix}2^{-1/2}\\-2^{-1/2}\end{bmatrix}\|<1/n$ or $\|v^n-\begin{bmatrix}-2^{-1/2}\\2^{-1/2}\end{bmatrix}\|<1/n$, and $v^n\cdot D^2\zeta(x^n)v^n\leq0$. By the compactness, and by taking a subsequence (and by multiplying $-1$ to $v^n$), we can assume that there exists an $x\in X$ such that $x^n\to x$ and $v^n\to v=\begin{bmatrix}2^{-1/2}\\-2^{-1/2}\end{bmatrix}$. Then, by the continuity, $v\cdot D^2\zeta(x)v\leq0$. This is a contradiction. Hence such a $c>0$ actually exists. So define

$$S'=\{v\in S:\|v^n-\begin{bmatrix}2^{-1/2}\\-2^{-1/2}\end{bmatrix}\|\geq c\ \text{and}\ \|v^n-\begin{bmatrix}-2^{-1/2}\\2^{-1/2}\end{bmatrix}\|\geq c\},$$

then $S'$ is compact, $v\cdot D^2\zeta(x)v>0$ for every $x\in X$ and $v\in S'$, $\begin{bmatrix}2^{-1/2}\\-2^{-1/2}\end{bmatrix}\in S'$, and $\begin{bmatrix}-2^{-1/2}\\2^{-1/2}\end{bmatrix}\in S'$. Thus $v\cdot D^2\xi(x)v<0$ for every $x\in X$ with $x\neq0$ and $v\in S'$. So let

$$\beta_2=\text{max}\{v\cdot D^2\xi(x)v:x\in X,\ x\neq0,\ v\in S';\}$$

the maximum exists because for every $x\in X$, $x'\in X$, and $v\in\mathbb{R}^2$, if $0<x_1+x_2<x'_1+x'_2$ and $v_1+v_2\neq0$, then $v\cdot D^2\xi(x)v<v\cdot D^2\xi(x')v$. Now define $\varepsilon_2=\beta_2/\beta_1>0$. Then let $\varepsilon\in(0,\varepsilon_2)$, $x\in X$, $x\neq0$, $v\in\mathbb{R}^2$, and $v\neq0$. If $v\notin S'$, then

$$v\cdot(D^2\xi(x)-\varepsilon D^2\zeta(x))v<v\cdot D^2\xi(x)v\leq0.$$

If $v\in S'$, then

$$v\cdot(D^2\xi(x)-\varepsilon D^2\zeta(x))v\leq\beta_2-\varepsilon\beta_1<\beta_2-(\beta_2/\beta_1)\beta_1=0.$$

Thus $D^2\xi(x)-\varepsilon D^2\zeta(x)$ is negative definite on the whole $\mathbb{R}^2$. Hence, if $\varepsilon\in(0,\min\{\varepsilon_1,\varepsilon_2\})$ and we define $u:X\to\mathbb{R}$ by $u(x)=\xi(x)-\varepsilon\zeta(x)$, then $u(\cdot)$ is strongly monotone and strictly concave.

**20.F.2**　A couple of possible graphs for a policy function and the graphical dynamic analysis are given below. The uniqueness of a steady state can also be proved as follows: Since $|\psi'(k)|<1$, $d(\psi(k)-k)/dk=\psi'(k)-1<0$ and hence the function $k\to\psi(k)-k$ is strongly decreasing. Since a steady state $k$ is characterized as $\psi(k)-k=0$, this implies that there is only one steady state.

![Figure 20.F.2 (left)](../images/chapter20/fig20F2a-convergent-dynamics.png)

![Figure 20.F.2 (right)](../images/chapter20/fig20F2b-crossed-dynamics.png)

**20.F.3**　For the Ramsey-Solow technology, we have

$$\nabla_1u(k,k')=u'(F(k)-k')F'(k)$$

and hence

$$\nabla_{12}u(k,k')=-u''(F(k)-k')F'(k)>0.$$

As for the cost-of-adjustment model, we have

$$\nabla_1u(k,k')=u'(F(k)-k'-\gamma(k'-k))(F'(k)+\gamma'(k'-k))$$

and hence

$$\nabla_{12}u(k,k')=-u''(F(k)-k'-\gamma(k'-k))(1+\gamma'(k'-k))(F'(k)+\gamma'(k'-k))$$

$$\quad+u'(F(k)-k'-\gamma(k'-k))\gamma''(k'-k)>0,$$

because $\gamma''(k'-k)\geq0$.

**20.F.4**　While a diagrammatic proof is given in Figure 20.F.5, a proof based on the first-order conditions is also possible. Denote by $k_1^{\text{tr}}(\theta)$ the solution of the optimum problem when the shock is transitory and takes value $\theta$. Then $k_1^{\text{tr}}(0)=0$. By (20.F.3) and $u(k,k')=g(k)+h(k')$,

$$\partial h(k_1^{\text{tr}}(\theta),\theta)/\partial k'+\delta\partial V(k_1^{\text{tr}}(\theta),0)/\partial k'=0.$$

Since $\partial V(k_1^{\text{tr}}(\theta),0)/\partial k'=\nabla_1u(k_1^{\text{tr}}(\theta),\bar k,0)=\partial g(k_1^{\text{tr}}(\theta),0)/\partial k$, we have

$$\partial h(k_1^{\text{tr}}(\theta),\theta)/\partial k'+\delta\partial g(k_1^{\text{tr}}(\theta),0)/\partial k=0.$$

By differentiating both sides with respect to $\theta$, we obtain

$$(\partial^2h(k_1^{\text{tr}}(\theta),\theta)/\partial k'^2)(dk_1^{\text{tr}}(\theta)/d\theta)+\partial^2h(k_1^{\text{tr}}(\theta),\theta)/\partial k'\partial\theta$$

$$\quad+\delta(\partial^2g(k_1^{\text{tr}}(\theta),0)/\partial k^2)(dk_1^{\text{tr}}(\theta)/d\theta)=0.$$

Hence

$$dk_1^{\text{tr}}(\theta)/d\theta=-\frac{\partial^2h(k_1^{\text{tr}}(\theta),\theta)/\partial k'\partial\theta}{\partial^2h(k_1^{\text{tr}}(\theta),\theta)/\partial k'^2+\delta\partial^2g(k_1^{\text{tr}}(\theta),0)/\partial k^2}.$$

Since $\partial^2h(\bar k,0)/\partial k'^2\div\delta\partial^2g(\bar k,0)/\partial k^2<0$, $dk_1^{\text{tr}}(0)/d\theta\gtrless0$ if and only if

$$\partial^2h(\bar k,0)/\partial k'\partial\theta\gtrless0.$$

**20.F.5**　A diagrammatic proof goes as follows. Since $\partial^2h(\bar k,0)/\partial k'\partial\theta>0$ and $\partial^2g(\bar k,0)/\partial k'\partial\theta>0$, as $\theta$ goes up, the indifference curve going through $(\bar k,V(\bar k,0))$ becomes flatter and the graph of $V(\cdot,\theta)$ becomes steeper. Hence the tangency on the graph of $V(\cdot,\theta)$ is attained in the right of $(\bar k,V(\bar k))$, that is, $k_1^p>\bar k$. Moreover, since the indifference curves are of quasilinear form (and the graph of $V(\cdot,\theta)$ becomes steeper), the tangency is attained in the right of $(k_1^{\text{tr}},V(k_1^{\text{tr}}))$.

![Figure 20.F.5](../images/chapter20/fig20F5-tangency-permanent-shock.png)

A proof based on the first-order conditions goes as follows. Denote by $k_1^p(\theta)$ the solution of the optimum problem when the shock is permanent and takes value $\theta$. Then $k_1^p(0)=0$. By (20.F.3) and $u(k,k')=g(k)+h(k')$,

$$\partial h(k_1^p(\theta),\theta)/\partial k'+\delta\partial V(k_1^p(\theta),\theta)/\partial k'=0.$$

Since $\partial V(k_1^p(\theta),\theta)/\partial k'=\nabla_1u(k_1^p(\theta),k_1^p(\theta),\theta)=\partial g(k_1^p(\theta),\theta)/\partial k$, we have

$$\partial h(k_1^p(\theta),\theta)/\partial k'+\delta\partial g(k_1^p(\theta),\theta)/\partial k=0.$$

By differentiating both sides with respect to $\theta$, we obtain

$$(\partial^2h(k_1^p(\theta),\theta)/\partial k'^2)(dk_1^p(\theta)/d\theta)+\partial^2h(k_1^p(\theta),\theta)/\partial k'\partial\theta$$

$$\quad+\delta(\partial^2g(k_1^p(\theta),0)/\partial k^2)(dk_1^p(\theta)/d\theta)+\delta\partial^2g(k_1^p(\theta),\theta)/\partial k'\partial\theta=0.$$

Hence

$$dk_1^p(\theta)/d\theta=-\frac{\partial^2h(k_1^p(\theta),\theta)/\partial k'\partial\theta+\delta\partial^2g(k_1^p(\theta),\theta)/\partial k\partial\theta}{\partial^2h(k_1^p(\theta),\theta)/\partial k'^2+\delta\partial^2g(k_1^p(\theta),0)/\partial k^2}.$$

Since $\partial^2h(\bar k,0)/\partial k'^2+\delta\partial^2g(\bar k,0)/\partial k^2<0$, $\partial^2h(\bar k,0)/\partial k'\partial\theta>0$, and $\partial^2g(\bar k,0)/\partial k'\partial\theta>0$, we conclude that $dk_1^p(0)/d\theta>dk_1^{\text{tr}}(0)/d\theta>0$.

**20.G.1**　Suppose that a price sequence $(p_0,p_1,\dots,p_t,\dots)$ and the consumption streams $(c_{0i},c_{1i},\dots,c_{ti},\dots)$ ($i=1,2$) constitute a Walrasian equilibrium such that $c_{ti}>0$ for every $t$ and $i$. Then $p_{t+1}/p_t=\delta u_i(c_{t+1,i})/u_i(c_{ti})$ for every $t$ and $i$. Hence $\delta u_1(c_{t+1,1})/u_1(c_{t1})=\delta u_2(c_{t+1,2})/u_2(c_{t2})$ for every $t$. Thus, for every $t$, $c_{t+1,1}<c_{t1}$ if and only if $c_{t+1,2}<c_{t2}$. Since $c_{t1}+c_{t2}=c_{t+1,1}+c_{t+1,2}=1$ for every $t$, we must have $c_{t+1,1}=c_{t1}$ and $c_{t+1,2}=c_{t2}$. Thus the equilibrium consumption streams is stationary and the sequence of equilibrium prices is proportional at rate $\delta$.

**20.G.2**　The first statement is an immediate consequence of the single budget constraint, which is represented in (20.G.3) and mentioned in footnote 28. (And the in-period marginal utilities of wealth are equal to $\lambda$ in (20.D.6).) Its implication on transfers of wealth is that as the timing of transfers of wealth does not matter, it can take the form of a transfer of commodities on any period.

**20.G.3**　(a) For each $\eta_1\in(0,1)$, let $c_i(\eta_1)=(c_{0i}(\eta_1),c_{1i}(\eta_1),\dots,c_{ti}(\eta_1),\dots)$ ($i=1,2$) be the unique Pareto optimal (interior) consumption allocation such that

$$\eta_1\nabla\delta^tu_1(c_{t1})=(1-\eta_1)\nabla\delta^tu_2(c_{t2}).$$

(Such an allocation can be characterized as the unique solution to the problem of maximizing the weighted sum

$$\eta_1\sum_t\delta^tu_1(c_{t1})+(1-\eta_1)\sum_t\delta^tu_2(c_{t2})$$

subject to $c_{t1}+c_{t2}=\omega_{t1}+\omega_{t2}$ for every $t$.) The Pareto frontier of the utility possibility set can be parameterized by

$$\eta_1\to(\sum_t\delta^tu_1(c_{t1}(\eta_1)),\sum_t\delta^tu_2(c_{t2}(\eta_1))).$$

(b) Let $p(\eta_1)=(p_0(\eta_1),p_1(\eta_1),\dots,p_t(\eta_1),\dots)$ be a supporting price sequence. A Walrasian equilibrium $\eta_1\in(0,1)$ can be characterized by

$$\sum_tp_t(\eta_1)\cdot c_{t1}(\eta_1)-\sum_tp_t(\eta_1)\cdot\omega_{t1}=0.$$

In fact, by the constraint $c_{t1}(\eta_1)+c_{t2}(\eta_1)=\omega_{t1}+\omega_{t2}$, we obtain

$$\sum_tp_t(\eta_1)\cdot c_{t2}(\eta_1)-\sum_tp_t(\eta_1)\cdot\omega_{t2}=0.$$

Hence the budget constraints for both consumers are met and thus the price sequence $p(\eta_1)$ and the consumption streams $c_i(\eta_1)$ constitute a Walrasian equilibrium.

(c) Assume that the function

$$\eta_1\to\sum_tp_t(\eta_1)\cdot c_{t1}(\eta_1)-\sum_tp_t(\eta_1)\cdot\omega_{t1}$$

is as many times differentiable as necessary for the transversality theorem (Proposition 17.D.3) to be applicable. We shall take $\omega_{101}$ (the initial endowment for good 1 at period 0 of consumer 1) as the exogenous parameter (and the other variables are fixed). Define $f:[0,1]\times(0,+\infty)\to\mathbb{R}$ by

$$f(\eta_1,\omega_{101})=\sum_tp_t(\eta_1)\cdot\omega_{t1}-\sum_tp_t(\eta_1)\cdot c_{t1}(\eta_1),$$

then $\partial f(\eta_1,\omega_{101})/\partial\omega_{101}=p_{10}(\eta_1)>0$ and hence $\nabla f(\eta_1,\omega_{101})\neq0$, that is, $\nabla f(\eta_1,\omega_{101})$ is of full rank. Hence, by the transversality theorem, for almost all $\omega_{101}\in(0,+\infty)$, if $\eta_1\in(0,1)$ and $f(\eta_1,\omega_{101})=0$, then $\partial f(\eta_1,\omega_{101})/\partial\eta_1\neq0$. Thus, for almost all $\omega_{101}\in(0,+\infty)$, the equilibria are discrete. Together with an appropriate boundary condition on $f(\cdot)$ (such as $f(0,\omega_{101})>0$ and $f(1,\omega_{101})<0$, which are analogous to Exercise 17.AA.2(c)), this implies that generically the equilibria are finite.

**20.G.4**　Suppose that a price sequence $(p_0,p_1,\dots,p_t,\dots)$ and the consumption streams $c_i=(c_{0i},c_{1i},\dots,c_{ti},\dots)$ ($i=1,\dots,I$) constitute an intertemporal (overall) Walrasian equilibrium. To prove footnote 32, we shall first prove by contradiction that $(c_{t1},\dots,c_{tI})=(c_{t'1},\dots,c_{t'I})$ for every $t$ and $t'$, that is, the consumption streams are constant over time. So suppose that there exist two periods $t$ and $t'$ such that $(c_{t1},\dots,c_{tI})\neq(c_{t'1},\dots,c_{t'I})$. Then consider the consumption streams that are the same as $(c_1,\dots,c_I)$ except that $(c_{t1},\dots,c_{tI})$ and $(c_{t'1},\dots,c_{t'I})$ are both replaced by

$$(\frac{\delta^t}{\delta^t+\delta^{t'}}c_{t1}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'1},\dots,\frac{\delta^t}{\delta^t+\delta^{t'}}c_{tI}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'I}).$$

Let $y_t\in Y$ and $y_{t'}\in Y$ be the production plans at period $t$ and $t'$. Since there is no possibility of intertemporal production, we can take $y_t\in\mathbb{R}^L$ and $y_{t'}\in\mathbb{R}^L$. Then $\sum_ic_{ti}=\sum_i\omega_i+y_t$ and $\sum_ic_{t'i}=\sum_i\omega_i+y_{t'}$. Hence

$$\sum_i(\frac{\delta^t}{\delta^t+\delta^{t'}}c_{ti}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'i})$$

$$=\frac{\delta^t}{\delta^t+\delta^{t'}}\sum_ic_{ti}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}\sum_ic_{t'i}$$

$$=\frac{\delta^t}{\delta^t+\delta^{t'}}(\sum_i\omega_i+y_t)+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}(\sum_i\omega_i+y_{t'})$$

$$=\sum_i\omega_i+(\frac{\delta^t}{\delta^t+\delta^{t'}}y_t+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}y_{t'}).$$

Since $Y$ is convex, this proposed allocation is feasible. Moreover, by the strict concavity,

$$u_i(\frac{\delta^t}{\delta^t+\delta^{t'}}c_{ti}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'i})\geq\frac{\delta^t}{\delta^t+\delta^{t'}}u_i(c_{ti})+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}u_i(c_{t'i})$$

and the strict inequality holds if $c_{ti}\neq c_{t'i}$. By multiplying $\delta^t+\delta^{t'}$ to both sides, we obtain

$$\delta^tu_i(\frac{\delta^t}{\delta^t+\delta^{t'}}c_{ti}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'i})+\delta^{t'}u_i(\frac{\delta^t}{\delta^t+\delta^{t'}}c_{ti}+\frac{\delta^{t'}}{\delta^t+\delta^{t'}}c_{t'i})\geq\delta^tu_i(c_{ti})+\delta^{t'}u_i(c_{t'i})$$

and the strict inequality holds if $c_{ti}\neq c_{t'i}$. Hence the proposed allocation is Pareto superior to $(c_1,\dots,c_I)$. By Proposition 20.G.1, this contradicts the fact that the consumption streams $(c_1,\dots,c_I)$ constitutes an equilibrium. Hence they must be constant.

Given this constancy, it is routine to check that the given intertemporal equilibrium is an infinite, constant repetition of a one-period Walrasian equilibrium and that $p_t=\delta^tp_0$ for every $t$.

Conversely, it is also easy to check that an infinite, constant repetition of any one-period Walrasian equilibrium constitute an intertemporal equilibrium, and that $p_t=\delta^tp_0$ for every $t$.

**20.G.5**　By the concavity, $\nabla^2_{11}u(\cdot)\leq0$ and $\nabla^2_{22}u(\cdot)\leq0$. Thus

$$|\frac{dk_{t+1}}{dk}|=\frac{-(\nabla^2_{22}u(\cdot)+\delta\nabla^2_{11}u(\cdot))}{\delta|\nabla^2_{12}u(\cdot)|}.$$

Hence

$$|\frac{dk_{t+1}}{dk}|^2=\frac{(\nabla^2_{22}u(\cdot)+\delta\nabla^2_{11}u(\cdot))^2}{\delta^2(\nabla^2_{12}u(\cdot))^2}.$$

But here, by the concavity, $(\nabla^2_{12}u(\cdot))^2\leq\nabla^2_{11}u(\cdot)\nabla^2_{22}u(\cdot)$ and hence

$$(\nabla^2_{22}u(\cdot)+\delta\nabla^2_{11}u(\cdot))^2=(\nabla^2_{22}u(\cdot))^2+2\delta\nabla^2_{22}u(\cdot)\nabla^2_{11}u(\cdot)+\delta^2(\nabla^2_{11}u(\cdot))^2$$

$$\geq2\delta\nabla^2_{22}u(\cdot)\nabla^2_{11}u(\cdot)\geq2\delta(\nabla^2_{12}u(\cdot))^2.$$

By $\delta\in(0,1)$ and $\nabla^2_{12}u(\cdot)\neq0$, $2\delta(\nabla^2_{12}u(\cdot))^2>\delta^2(\nabla^2_{12}u(\cdot))^2$. Hence $|\frac{dk_{t+1}}{dk}|>1$.

**20.H.1**　If we allow for the possibility for bubbles at an equilibrium consisting of $(y_0,y_1,\dots,y_t,\dots)$, $(p_0,p_1,\dots,p_t,\dots)$, and $(c_{0i},c_{1i},\dots,c_{ti},\dots)$ ($i=1,\dots,I$), then the budget constraint for each consumer $i$ is that, for some $M_i\geq0$,

$$\sum_tp_tc_{ti}=\sum_t\theta_{ti}\pi_t+\sum_tp_t\omega_{ti}+M_i.$$

With the finite number of consumers, we can sum both sides over $i$ to obtain

$$\sum_i\sum_tp_tc_{ti}=\sum_t\pi_t+\sum_i\sum_tp_t\omega_{ti}+\sum_iM_i.$$

On the other hand, the feasibility constraints remain the same: For every $t$,

$$\sum_ic_{ti}=y_{a,t-1}+y_{bt}+\sum_i\omega_{ti}.$$

Multiply $p_t$ to both sides, we obtain

$$\sum_ip_tc_{ti}=p_t(y_{a,t-1}+y_{bt})+\sum_ip_t\omega_{ti}.$$

Summing both sides over $t=0,1,\dots,T$, we obtain

$$\sum_{t=0}^T\sum_ip_tc_{ti}=\sum_{t=0}^T\pi_t+\sum_{t=0}^T\sum_ip_t\omega_{ti}-p_{T+1}y_{aT},$$

or

$$\sum_{t=0}^T(\pi_t+\sum_ip_t\omega_{ti})-\sum_{t=0}^T\sum_ip_tc_{ti}=p_{T+1}y_{aT}.$$

Taking the limit $T\to\infty$, we obtain

$$-\sum_iM_i=\lim_{T\to\infty}p_{T+1}y_{aT}.$$

Now, by the possibility of truncation, $(y_{bT},0)\in Y$ and hence the myopic profit maximization implies that $p_Ty_{bT}+p_{T+1}y_{aT}\geq p_Ty_{bT}$, or $p_{T+1}y_{aT}\geq0$. Hence $\lim_{T\to\infty}p_{T+1}y_{aT}\geq0$. On the other hand, $-\sum_iM_i\leq0$. Thus, in fact, we must have $\sum_iM_i=\lim_{T\to\infty}p_{T+1}y_{aT}=0$. Hence $M_i=0$ for every $i$. Hence no bubbles can arise at equilibrium.

**20.H.2**　(a) Note first that he slope of the offer curve at price $(p_b,p_a)$ is equal to $\nabla_1z_a(p_b,p_a)/\nabla_1z_b(p_b,p_a)$. If $\nabla_1z_b(p_b,p_a)\leq0$, then, by differentiating both sides of the budget constraint

$$p_bz_b(p_b,p_a)+p_az_a(p_b,p_a)=(1-\varepsilon)p_b$$

with respect to $p_b$, we obtain

$$z_b(p_b,p_a)+p_b\nabla_1z_b(p_b,p_a)+p_a\nabla_1z_a(p_b,p_a)=1-\varepsilon.$$

Since $\nabla_1z_b(p_b,p_a)\leq0$ and $z_b(p_b,p_a)\leq0$, this implies that $\nabla_1z_a(p_b,p_a)>0$. Hence condition (20.H.3) is satisfied and the slope of the offer curve is negative (or the curve is vertical if $\nabla_1z_b(p_b,p_a)=0$). If $\nabla_1z_b(p_b,p_a)>0$, then condition (20.H.3) is satisfied if and only if the slope is greater than one. Therefore, the offer curve must look as in the following figures (or a mixture of the two, in which case the curve has both positive and negative slopes):

![Figure 20.H.2(a) (left)](../images/chapter20/fig20H2a-left-slope-negative.png)

![Figure 20.H.2(a) (right)](../images/chapter20/fig20H2a-right-slope-two-branches.png)

In either case, if we plot iterates on the offer curve from any $c_{a0}\neq1-\gamma$ in the same way as in Figures 20.H.1 and 20.H.4, then we can see that they must unavoidably leave the picture. Hence we can conclude that the steady state is the only equilibrium.

(b) Let $\{(c_{bt},c_{at})\}_{t=0}^{\infty}$ be equilibrium consumption streams that constitute a Pareto optimum. By the same logic as in (a), we can show under condition (20.H.3) that if $c_{at}>1-\gamma$ for some $t\geq0$, then the sequence of those iterates must unavoidably leave the picture. Thus, if $c_{at}\leq1-\gamma$ for all $t\geq0$. As we saw in (a), condition (20.H.3) also implies that $\nabla_1z_a(p_b,p_a)>0$. Hence, by $z(1,1)=(\gamma,1-\gamma)$ and $c_{at}\leq1-\gamma$, $p_{t+1}\geq p_t$ for all $t\geq1$. Thus $u(c_{bt},c_{at})\leq u(\gamma,1-\gamma)$ for all $t\geq1$. As for $t=0$, we have $c_{b0}=1$ and $c_{a0}\leq1-\gamma$, implying that $u(c_{b0},c_{a0})\leq u(1,1-\gamma)$. Since $\{(c_{bt},c_{at})\}_{t=0}^{\infty}$ is Pareto optimal, we must have $u(c_{b0},c_{a0})=u(1,1-\gamma)$ and $u(c_{bt},c_{at})=u(\gamma,1-\gamma)$ for all $t\geq1$. Thus $(c_{b0},c_{a0})=(1,1-\gamma)$ and $(c_{bt},c_{at})=(\gamma,1-\gamma)$ for all $t\geq1$. The proof is thus completed.

(c) We shall prove that any such equilibrium consumption stream as in Figure 20.H.4 (as well as the monetary steady state) is Pareto optimal. So let $\{(c^*_{bt},c^*_{at})\}_{t=0}^{\infty}$ be such a stream and $M\geq0$ be the associated possibility for a bubble. Then $(c^*_{bt},c^*_{at})\to(\gamma,1-\gamma)$, and, as seen on page 774, $p_tc^*_{a,t-1}=M$ for every $t\geq1$. Hence $M/p_t=c^*_{a,t-1}\to1-\gamma>0$. Therefore, according to the italicized claim on page 774, the stream $\{(c^*_{bt},c^*_{at})\}_{t=0}^{\infty}$ is Pareto optimal.

(d) According to Example 17.F.2, if $-v''(c)c/v'(c)<1$ for all $c\geq0$, then $\nabla_1z_b(p_b,p_a)<0$ and $\nabla_1z_a(c_b,c_a)>0$. Hence condition (20.H.3) is satisfied.

The following is a more general condition: If

$$-\frac{z_a(p_b,p_a)v''(z_a(p_b,p_a))}{v(z_a(p_b,p_a))}-1<p_b/p_a$$

for all $(p_b,p_a)$, then (20.H.3) holds. Note that, since there is no initial endowment in the second period of life, the first term of the left-hand side is nothing but the same measure $-v''(c)c/v'(c)$, evaluated at the demand under $(p_b,p_a)$. This condition thus allows the measure to be greater than one, but requires the difference to be bounded by the relative price $p_b/p_a$.

Let's now prove that the above condition is in fact sufficient. By the first-order condition,

$$p_av'(z_b(p_b,p_a)+1)=p_b\delta v'(z_b(p_b,p_a)).$$

Differentiate both sides with respect to $p_b$, then we obtain

$$p_av''(z_b(p_b,p_a)+1)(\partial z_b(p_b,p_a)/\partial p_b)$$

$$=\delta v'(z_b(p_b,p_a))+p_b\delta v''(z_b(p_b,p_a))(\partial z_a(p_b,p_a)/\partial p_b).$$

Differentiate Walras' law $p_bz_b(p_b,p_a)+p_az_a(p_b,p_a)=0$, then we obtain

$$z_b(p_b,p_a)+p_b(\partial z_b(p_b,p_a)/\partial p_b)+p_a(\partial z_a(p_b,p_a)/\partial p_b)=0.$$

Solve those two equation with respect to $\partial z_b(p_b,p_a)/\partial p_b$ and $\partial z_a(p_b,p_a)/\partial p_b$, then we obtain

$$\partial z_b(p_b,p_a)/\partial p_b=(-\delta v'(z_a(p_b,p_a))p_a+\delta v''(z_a(p_b,p_a))p_bz_b(p_b,p_a))/\Delta,$$

$$\partial z_a(p_b,p_a)/\partial p_b=(\delta v'(z_a(p_b,p_a))p_b+v''(z_b(p_b,p_a)+1)p_az_b(p_b,p_a))/\Delta,$$

where

$$\Delta=-(v''(z_b(p_b,p_a)+1)p_a^2+\delta v''(z_a(p_b,p_a))p_b^2)>0.$$

Hence (20.H.3) is satisfied if and only if

$$-\delta v'(z_a(p_b,p_a))p_a+\delta v''(z_a(p_b,p_a))p_bz_b(p_b,p_a)$$

$$<\delta v'(z_a(p_b,p_a))p_b+v''(z_b(p_b,p_a)+1)p_az_b(p_b,p_a).$$

By Walras' law, this is equivalent to

$$-\delta v'(z_a(p_b,p_a))p_a-\delta v''(z_a(p_b,p_a))p_az_a(p_b,p_a)$$

$$<\delta v'(z_a(p_b,p_a))p_b+v''(z_b(p_b,p_a)+1)p_az_b(p_b,p_a).$$

Divide both sides by $\delta v'(z_a(p_b,p_a))p_a$, then we obtain

$$-1-\frac{z_a(p_b,p_a)v''(z_a(p_b,p_a))}{v(z_a(p_b,p_a))}<p_b/p_a+\frac{v''(z_b(p_b,p_a)+1)z_b(p_b,p_a)}{\delta v'(z_a(p_b,p_a))p_a}.$$

Here, the second term of the right-hand side is positive by $z_b(p_b,p_a)<0$. Hence this is implied by

$$-1-\frac{z_a(p_b,p_a)v''(z_a(p_b,p_a))}{v(z_a(p_b,p_a))}<p_b/p_a.$$

But this is the sufficient condition we proposed before. The proof is thus completed.

Note that, by the first-order condition and Walras' law,

$$p_b/p_a=v'(z_b(p_b,p_a)+1)/\delta v'(z_a(p_b,p_a))=-z_a(p_b,p_a)/z_b(p_b,p_a).$$

Hence the right-hand side of the above inequality can be replaced by these values, which are given in terms of excess demands and marginal utilities.

Let $\varepsilon>0$ and suppose that the above inequality is satisfied for all $(p_b,p_a)$ with $p_b/p_a>\varepsilon$ (but not so for some $(p_b,p_a)$ with $p_b/p_a\leq\varepsilon$). If there are some equilibria with non-steady states, then these equilibria must involve the recurrence of generations facing $(p_b,p_a)$ with $p_b/p_a\leq\varepsilon$. This is because expression (20.H.3) holds at all $(p_b,p_a)$ with $p_b/p_a>\varepsilon$ and hence there is no equilibrium with non-steady states and $p_t/p_{t+1}>\varepsilon$ for all $t$.

Note also that if the inequality is satisfied for all $(p_b,p_a)$, then the supremum of the measure $-v''(c)c/v'(c)$ must be at most one. Hence, if, for example, the measure is nondecreasing with $c$, then $-v''(c)c/v'(c)\leq1$ for all $c$ and hence the offer curves looks like that in Figure 20.H.2.

Further elaborations on conditions for (20.H.3) a be found in Jean-Michel Grandmont's “On Endogenous Competitive Business Cycle” in Econometrica, Vol. 53, No. 5 (September, 1985), pp. 995–1045.

**20.I.1**　Since $z(\cdot,\cdot)$ is homogeneous of degree zero, Theorem M.B.1 implies that $\nabla z_a(\cdot,\cdot)$ and $\nabla z_b(\cdot,\cdot)$ are homogeneous of degree $-1$. Hence $\nabla_2z_a(1/\rho,1)=\rho\nabla_2z_a(1,\rho)$ and the first equality follows. The homogeneity also implies that $\nabla_1z_a(1,\rho)+\nabla_2z_a(1,\rho)\rho=0$. The second equality follows from this.
