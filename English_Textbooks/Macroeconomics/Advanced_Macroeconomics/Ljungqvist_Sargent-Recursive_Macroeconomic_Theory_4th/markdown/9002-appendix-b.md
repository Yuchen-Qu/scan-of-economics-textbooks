---
title: "Appendix B Linear Projections and Hidden Markov Models"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1424–1428"
printed_pages: "1385–1389"
transcribed: "2026-12-24"
---

### B.1. Linear projections

For reference we state the following theorems about linear least-squares projections. We let $Y$ be an $(n\times 1)$ vector of random variables and $X$ be an $(h\times 1)$ vector of random variables. We assume that the following first and second moments exist:

$$EY=\mu_Y,\ EX=\mu_X,$$

$$EXX'=S_{XX},\ EYY'=S_{YY},\ EYX'=S_{YX}.$$

Letting $x=X-EX$ and $y=Y-EY$, we define the following covariance matrices

$$Exx'=\Sigma_{xx},\ E'_{yy}=\Sigma_{yy},\ Eyx'=\Sigma_{yx}.$$

We are concerned with estimating $Y$ as a linear function of $X$. The estimator of $Y$ that is a linear function of $X$ and that minimizes the mean squared error between each component $Y$ and its estimate is called the *linear projection* of $Y$ on $X$.

**Definition B.1.1.** The *linear projection* of $Y$ on $X$ is the affine function $\hat Y=AX+a_0$ that minimizes $E\,\mathrm{trace}\{(Y-\hat Y)(Y-\hat Y)'\}$ over all affine functions $a_0+AX$ of $X$. We denote this linear projection as $\hat E[Y\mid X]$, or sometimes as $\hat E[Y\mid x,1]$ to emphasize that a constant is included in the “information set.”

The linear projection of $Y$ on $X$, $\hat E[Y\mid X]$, is also sometimes called the *wide sense expectation* of $Y$ conditional on $X$. We have the following theorems:

**Theorem B.1.1.**

$$\hat E[Y\mid X]=\mu_y+\Sigma_{yx}\Sigma_{xx}^{-1}(X-\mu_x). \tag{B.1.1}$$

**Proof.** The theorem follows immediately by writing out $E\,\mathrm{trace}\,(Y-\hat Y)(Y-\hat Y)'$ and completing the square, or else by writing out $E\,\mathrm{trace}(Y-\hat Y)(Y-\hat Y)'$ and obtaining first-order necessary conditions (“normal equations”) and solving them. $\blacksquare$

**Theorem B.1.2.**

$$\hat E\big[(Y-\hat E[Y\mid x])\mid X'\big]=0.$$

This equation states that the errors from the projection are orthogonal to each variable included in $X$.

**Proof.** Immediate from the normal equations. $\blacksquare$

**Theorem B.1.3.** (Orthogonality principle)

$$E\big[[Y-\hat E(Y\mid x)]x'\big]=0.$$

**Proof.** Follows from Theorem 21.3. $\blacksquare$

**Theorem B.1.4.** (Orthogonal regressors)

Suppose that

$$X'=(X_1,X_2,\ldots,X_h)', EX'=\mu'=(\mu_{x1},\ldots,\mu_{xh})',\ \text{and}\ E(X_i-\mu_{xi})(X_j-\mu_{xj})=0\ \text{for}\ i\ne j.$$

Then

$$\hat E[Y\mid x_1,\ldots,x_n,1]=\hat E[Y\mid x_1]+\hat E[Y\mid x_2]+\ldots+\hat E[Y\mid x_n]-(n-1)\mu_y. \tag{B.1.2}$$

**Proof.** Note that from the hypothesis of orthogonal regressors, the matrix $\Sigma_{xx}$ is diagonal. Applying equation (B.1.1) then gives equation (B.1.2). $\blacksquare$

### B.2. Hidden Markov models

This section gives a brief introduction to hidden Markov models, a tool that is useful to study a variety of nonlinear filtering problems in finance and economics. We display a solution to a nonlinear filtering problem that a reader might want to compare to the linear filtering problem described earlier.

Consider an $N$-state Markov chain. We can represent the state space in terms of the unit vectors $S_x=\{e_1,\ldots,e_N\}$, where $e_i$ is the $i$th $N$-dimensional unit vector. Let the $N\times N$ transition matrix be $P$, with $(i,j)$ element

$$P_{ij}=\mathrm{Prob}(x_{t+1}=e_j\mid x_t=e_i).$$

With these definitions, we have

$$Ex_{t+1}\mid x_t=P'x_t.$$

Define the “residual”

$$v_{t+1}=x_{t+1}-P'x_t,$$

which implies the linear “state-space” representation

$$x_{t+1}=P'x_t+v_{t+1}.$$

Notice how it follows that $E\,v_{t+1}\mid x_t=0$, which qualifies $v_{t+1}$ as a “martingale difference process adapted to $x_t$.”

We want to append a “measurement equation.” Suppose that $x_t$ is not observed, but that $y_t$, a noisy function of $x_t$, is observed. Assume that $y_t$ lives in the $M$-dimensional space $S_y$, which we represent in terms of $M$ unit vectors: $S_y=\{f_1,\ldots,f_M\}$, where $f_i$ is the $i$th $M$-dimensional unit vector. To specify a linear measurement equation $y_t=C(x_t,u_t)$, where $u_t$ is a measurement noise, we begin by defining the $N\times M$ matrix $Q$ with

$$\mathrm{Prob}\,(y_t=f_j\mid x_t=e_i)=Q_{ij}.$$

It follows that

$$E\,(y_t\mid x_t)=Q'x_t.$$

Define the residual

$$u_t\equiv y_t-E\,y_t\mid x_t,$$

which suggests the “observer equation”

$$y_t=Q'x_t+u_t.$$

It follows from the definition of $u_t$ that $E\,u_t\mid x_t=0$. Thus, we have the linear state-space system

$$x_{t+1}=P'x_t+v_{t+1}$$

$$y_t=Q'x_t+u_t.$$

Using the definitions, it is straightforward to calculate the conditional second moments of the error processes $v_{t+1},u_t$.[1]

### B.3. Nonlinear filtering

We seek a recursive formula for computing the conditional distribution of the hidden state:

$$\rho_i(t)=\mathrm{Prob}\{x_t=i\mid y_1=\eta_1,\ldots,y_t=\eta_t\}.$$

Denote the history of observed $y_t$’s up to $t$ as $\eta^t=\mathrm{col}\,(\eta_1,\ldots,\eta_t)$. Define the conditional probabilities

$$p(\xi_t,\eta_1,\ldots,\eta_t)=\mathrm{Prob}\,(x_t=\xi_t,y_1=\eta_1,\ldots,y_t=\eta_t),$$

and assume $p(\eta_1,\ldots,\eta_t)\ne 0$. Then apply the calculus of conditional expectations to compute[2]

$$p(\xi_t\mid\eta^t)=\frac{p(\xi_t,\eta_t\mid\eta^{t-1})}{p(\eta_t\mid\eta^{t-1})}$$

$$=\frac{\sum_{\xi_{t-1}}p(\eta_t\mid\xi_t)\,p(\xi_t\mid\xi_{t-1})p(\xi_{t-1}\mid\eta^{t-1})}{\sum_{\xi_t}\sum_{\xi_{t-1}}p(\eta_t\mid\xi_t)p(\xi_t\mid\xi_{t-1})p(\xi_{t-1}\mid\eta^{t-1})}.$$

This result can be written

$$\rho_i(t+1)=\frac{\sum_s Q_{ij}P_{si}\rho_s(t)}{\sum_s\sum_i Q_{ij}P_{si}\rho_s(t)},$$

where $\eta_{t+1}=j$ is the value of $y$ at $t+1$. We can represent this recursively as

$$\tilde\rho(t+1)=\mathrm{diag}\,(Q_j)P'\rho(t)$$

$$\rho(t+1)=\frac{\tilde\rho(t+1)}{\langle\tilde\rho(t+1),\underline{1}\rangle}.$$

where $Q_j$ is the $j$th column of $Q$, and $\mathrm{diag}\,(Q_j)$ is a diagonal matrix with $Q_{ij}$ as the $i$th diagonal element; here $\langle\cdot,\cdot\rangle$ denotes the inner product of two vectors, and $\underline{1}$ is the unit vector.

> **[Note 1]**　Notice that
>
> $$x_{t+1}x'_{t+1}=P'x_t(P'x_t)'+P'x_t v'_{t+1}$$
>
> $$+v_{t+1}(P'x_t)'+v_{t+1}v'_{t+1}$$
>
> Substituting into this equation the facts that $x_{t+1}x'_{t+1}=\mathrm{diag}\,x_{t+1}=\mathrm{diag}\,(P'x_t)+\mathrm{diag}\,v_{t+1}$ gives
>
> $$v_{t+1}v'_{t+1}=\mathrm{diag}\,(P'x_t)+\mathrm{diag}\,(v_{t+1})-P'\mathrm{diag}\,x_t P$$
>
> $$-P'x_t v'_{t+1}(P'x_t)'.$$
>
> It follows that
>
> $$E\,[v_{t+1}v'_{t+1}\mid x_t]=\mathrm{diag}\,(P'x_t)-P'\mathrm{diag}\,x_t P.$$
>
> Similarly,
>
> $$E\,[u_t u'_t\mid x_t]=\mathrm{diag}\,(Q'x_t)-Q'\mathrm{diag}\,x_t Q.$$

> **[Note 2]**　Notice that
>
> $$p(\xi_t,\eta_t\mid\eta^{t-1})=\sum_{\xi_{t-1}}p(\xi_t,\eta_t,\xi_{t-1}\mid\eta^{t-1})$$
>
> $$=\sum_{\xi_{t-1}}p(\xi_t,\eta_t\mid\xi_{t-1},\eta^{t-1})p(\xi_{t-1}\mid\eta^{t-1})$$
>
> $$p(\xi_t,\eta_t\mid\xi_{t-1},\eta^{t-1})=p(\xi_t\mid\xi_{t-1},\eta^{t-1})p(\eta_t\mid\xi_t,\xi_{t-1},\eta^{t-1})$$
>
> $$=p(\xi_t\mid\xi_{t-1})p(\eta_t\mid\xi_t).$$
>
> Combining these results gives the formula in the text.
