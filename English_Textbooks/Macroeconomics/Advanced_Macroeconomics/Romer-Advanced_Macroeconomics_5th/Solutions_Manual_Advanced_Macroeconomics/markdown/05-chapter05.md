---
title: "Solutions to Chapter 5"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "101-123"
printed_pages: "5-1–5-23"
transcribed: "2026-12-01"
---

# SOLUTIONS TO CHAPTER 5

*The manual gives no solutions for Problems 5.1 and 5.2.*

## Problem 5.3

**(a)** The equations describing the evolution of technology are given by

$$(1)\quad \ln A_t=\bar A+gt+\tilde A_t,$$

and

$$(2)\quad \tilde A_t=\rho_A\tilde A_{t-1}+\varepsilon_{A,t},$$

where $-1<\rho_A<1$. From equation (1) and letting $\ln A_0$ denote the value of $\ln A$ in period 0, we have

$$\ln A_0=\bar A+g(0)+\tilde A_0.$$

Rearranging to solve for $\tilde A_0$ gives us

$$(3)\quad \tilde A_0=\ln A_0-\bar A.$$

Using equations (1) and (2) we can write the following for period 1:

$$(4)\quad \ln A_1=\bar A+g+\tilde A_1,$$

and

$$(5)\quad \tilde A_1=\rho_A\tilde A_0+\varepsilon_{A,1}.$$

Substituting equation (3) into equation (5) yields

$$(6)\quad \tilde A_1=\rho_A\left(\ln A_0-\bar A\right)+\varepsilon_{A,1}.$$

Finally, substituting equation (6) into equation (4) gives us

$$(7)\quad \ln A_1=\bar A+g+\rho_A\left(\ln A_0-\bar A\right)+\varepsilon_{A,1}.$$

Using equations (1) and (2), we can write the following for period 2:

$$(8)\quad \ln A_2=\bar A+2g+\tilde A_2,$$

and

$$(9)\quad \tilde A_2=\rho_A\tilde A_1+\varepsilon_{A,2}.$$

Substituting equation (6) into equation (9) yields

$$(10)\quad \tilde A_2=\rho_A\left[\rho_A\left(\ln A_0-\bar A\right)+\varepsilon_{A,1}\right]+\varepsilon_{A,2}=\rho_A^2\left(\ln A_0-\bar A\right)+\rho_A\varepsilon_{A,1}+\varepsilon_{A,2}.$$

Finally, substituting equation (10) into equation (8) gives us

$$(11)\quad \ln A_2=\bar A+2g+\rho_A^2\left(\ln A_0-\bar A\right)+\rho_A\varepsilon_{A,1}+\varepsilon_{A,2}.$$

Again using equations (1) and (2), we can write the following for period 3:

$$(12)\quad \ln A_3=\bar A+3g+\tilde A_3,$$

and

$$(13)\quad \tilde A_3=\rho_A\tilde A_2+\varepsilon_{A,3}.$$

Substituting equation (10) into equation (13) yields

$$(14)\quad \tilde A_3=\rho_A\left[\rho_A^2\left(\ln A_0-\bar A\right)+\rho_A\varepsilon_{A,1}+\varepsilon_{A,2}\right]+\varepsilon_{A,3}=\rho_A^3\left(\ln A_0-\bar A\right)+\rho_A^2\varepsilon_{A,1}+\rho_A\varepsilon_{A,2}+\varepsilon_{A,3}.$$

Finally, substituting equation (14) into equation (12) gives us

$$(15)\quad \ln A_3=\bar A+3g+\rho_A^3\left(\ln A_0-\bar A\right)+\rho_A^2\varepsilon_{A,1}+\rho_A\varepsilon_{A,2}+\varepsilon_{A,3}.$$

**(b)** Using equation (7) to find the expected value of $\ln A_1$ yields

$$(16)\quad E\left[\ln A_1\right]=\bar A+g+\rho_A\left(\ln A_0-\bar A\right),$$

since $E\left[\varepsilon_{A,1}\right]=0$.

Using equation (11) to find the expected value of $\ln A_2$ yields

$$(17)\quad E\left[\ln A_2\right]=\bar A+2g+\rho_A^2\left(\ln A_0-\bar A\right),$$

since $E\left[\rho_A\varepsilon_{A,1}\right]=\rho_A E\left[\varepsilon_{A,1}\right]=0$, $E\left[\varepsilon_{A,2}\right]=0$.

Using equation (15) to find the expected value of $\ln A_3$ yields

$$(18)\quad E\left[\ln A_3\right]=\bar A+3g+\rho_A^3\left(\ln A_0-\bar A\right),$$

since $E\left[\rho_A^2\varepsilon_{A,1}\right]=\rho_A^2 E\left[\varepsilon_{A,1}\right]=0$, $E\left[\rho_A\varepsilon_{A,2}\right]=\rho_A E\left[\varepsilon_{A,2}\right]=0$, $E\left[\varepsilon_{A,3}\right]=0$.

## Problem 5.4

**(a)** We need to solve the household's one period problem assuming no initial wealth and normalizing the size of the household to one. Thus the problem is given by

$$(1)\quad \max_{c}\ \ln c+b(1-\ell)^{1-\gamma}/(1-\gamma),$$

subject to the budget constraint,

$$(2)\quad c=w\ell.$$

Set up the Lagrangian:

$$(3)\quad \mathcal L=\ln c+b(1-\ell)^{1-\gamma}/(1-\gamma)+\lambda\left[w\ell-c\right].$$

The first-order conditions are

$$(4)\quad \partial\mathcal L/\partial c=(1/c)-\lambda=0,$$

and

$$(5)\quad \partial\mathcal L/\partial\ell=-b(1-\ell)^{-\gamma}+\lambda w=0.$$

Substituting the budget constraint into equation (4) yields

$$(6)\quad \lambda=1/c=1/(w\ell).$$

Substituting equation (6) into equation (5) yields

$$(7)\quad -b(1-\ell)^{-\gamma}+w/(w\ell)=0,$$

and simplifying gives us

$$(8)\quad 1/\ell=b/(1-\ell)^{\gamma}.$$

Although labor supply, $\ell$, is only implicitly defined by equation (8), we can see that it will not depend upon the real wage.

**(b)** We want a formula for relative leisure in the two periods, $(1-\ell_1)/(1-\ell_2)$. Assume that the household lives for two periods, has no initial wealth, has size $N_t/H=1$ for both periods and finally that there is no uncertainty. Thus the problem can be formalized as

$$(9)\quad \max\ \ln c_1+b\frac{(1-\ell_1)^{1-\gamma}}{1-\gamma}+e^{-\rho}\ln c_2+e^{-\rho}b\frac{(1-\ell_2)^{1-\gamma}}{1-\gamma},$$

subject to the intertemporal budget constraint given by

$$(10)\quad c_1+\frac{c_2}{1+r}=w_1\ell_1+\frac{w_2\ell_2}{1+r}.$$

Set up the Lagrangian:

$$(11)\quad \mathcal L=\ln c_1+b\frac{(1-\ell_1)^{1-\gamma}}{1-\gamma}+e^{-\rho}\ln c_2+e^{-\rho}b\frac{(1-\ell_2)^{1-\gamma}}{1-\gamma}+\lambda\left[w_1\ell_1+\frac{w_2\ell_2}{1+r}-c_1-\frac{c_2}{1+r}\right].$$

The first-order conditions are given by the following four equations:

$$(12)\quad \partial\mathcal L/\partial c_1=(1/c_1)-\lambda=0,\quad\text{and}\quad (13)\quad \partial\mathcal L/\partial c_2=(e^{-\rho}/c_2)-\left[\lambda/(1+r)\right]=0,$$

$$(14)\quad \partial\mathcal L/\partial\ell_1=-b(1-\ell_1)^{-\gamma}+\lambda\ell_1=0,\quad\text{and}\quad (15)\quad \partial\mathcal L/\partial\ell_2=-e^{-\rho}b(1-\ell_2)^{-\gamma}+\left[\lambda\ell_2/(1+r)\right]=0.$$

Rearranging equation (14) yields one expression for $\lambda$: $\lambda=b(1-\ell_1)^{-\gamma}/\ell_1$.

Rearranging (15) yields another expression for $\lambda$: $\lambda=\left[e^{-\rho}b(1-\ell_2)^{-\gamma}(1+r)\right]/\ell_2$. Equating these two expressions for $\lambda$ yields

$$(16)\quad \frac{e^{-\rho}b(1+r)}{(1-\ell_2)^{\gamma}w_2}=\frac{b}{(1-\ell_1)^{\gamma}w_1}\Longrightarrow\frac{(1-\ell_1)^{\gamma}}{(1-\ell_2)^{\gamma}}=\frac{1}{e^{-\rho}(1+r)}\frac{w_2}{w_1},$$

and thus

$$(17)\quad \frac{(1-\ell_1)}{(1-\ell_2)}=\left[\frac{1}{e^{-\rho}(1+r)}\frac{w_2}{w_1}\right]^{1/\gamma}.$$

If $w_2/w_1$ rises, then $(1-\ell_1)/(1-\ell_2)$ rises. That is, suppose the real wage in the second period rises relative to the real wage in the first period. Then the individual increases first-period leisure relative to second-period leisure, or reduces first-period labor supply relative to second-period labor supply. We can calculate the elasticity, denoting — for ease of notation — $(1-\ell_1)/(1-\ell_2)\equiv\ell^*$ and $w_2/w_1\equiv w^*$:

$$(18)\quad \frac{\partial\ell^*}{\partial w^*}\frac{w^*}{\ell^*}=\frac{1}{\gamma}\frac{\left[1/\left(e^{-\rho}(1+r)\right)\right]^{1/\gamma}w^{*(1/\gamma)-1}w^*}{\ell^*}.$$

Substitute in the denominator for $\ell^*\equiv(1-\ell_1)/(1-\ell_2)$ from equation (17) to yield

$$(19)\quad \frac{\partial\ell^*}{\partial w^*}\frac{w^*}{\ell^*}=\frac{1}{\gamma}\frac{\left[1/\left(e^{-\rho}(1+r)\right)\right]^{1/\gamma}w^*}{\left[\left(1/\left(e^{-\rho}(1+r)\right)\right)w^*\right]^{1/\gamma}}=\frac{1}{\gamma}.$$

Thus the smaller is $\gamma$ — or the bigger is $1/\gamma$ — the more the individual will adjust relative labor supply in response to a change in relative real wages.

From equation (17), we can also see that if $r$ rises then $(1-\ell_1)/(1-\ell_2)$ falls. That is, suppose that there is a rise in the real interest rate. Then the individual reduces first-period leisure relative to second-period leisure, or increases first-period labor supply relative to second-period labor supply. It is straightforward to show that

$$(20)\quad \frac{\partial\left[(1-\ell_1)/(1-\ell_2)\right]}{\partial(1+r)}\frac{(1+r)}{\left[(1-\ell_1)/(1-\ell_2)\right]}=-\frac{1}{\gamma}.$$

Thus the smaller is $\gamma$ — or the bigger is $1/\gamma$ — the more the individual will respond to a change in the real interest rate. Note that with log utility, where $\gamma=1$, this elasticity is equal to one.

Intuitively, a low value of $\gamma$ means that utility is not very sharply curved in $\ell$. This means that $\ell$ responds a lot to changes in wages and the interest rate.

## Problem 5.5

**(a)** The problem is to maximize utility as given by

$$(1)\quad \ln c_1+b\ln(1-\ell_1)+e^{-\rho}\left[\ln c_2+b\ln(1-\ell_2)\right],$$

subject to the following lifetime budget constraint:

$$(2)\quad c_1+\frac{1}{1+r}c_2=w_1\ell_1+\frac{1}{1+r}w_2\ell_2$$

Set up the Lagrangian:

$$(3)\quad \mathcal L=\ln c_1+b\ln(1-\ell_1)+e^{-\rho}\left[\ln c_2+b\ln(1-\ell_2)\right]+\lambda\left[w_1\ell_1+\frac{1}{1+r}w_2\ell_2-c_1-\frac{1}{1+r}c_2\right].$$

The four first-order conditions are given by

$$(4)\quad \frac{\partial\mathcal L}{\partial c_1}=\frac{1}{c_1}-\lambda=0;$$

$$(5)\quad \frac{\partial\mathcal L}{\partial c_2}=\frac{e^{-\rho}}{c_2}-\frac{\lambda}{1+r}=0;$$

$$(6)\quad \frac{\partial\mathcal L}{\partial\ell_1}=\frac{-b}{(1-\ell_1)}+\lambda w_1=0;\quad\text{and}$$

$$(7)\quad \frac{\partial\mathcal L}{\partial\ell_2}=\frac{-e^{-\rho}b}{(1-\ell_2)}+\frac{\lambda w_2}{1+r}=0.$$

Equation (4) implies that

$$(8)\quad c_1=\frac{1}{\lambda}.$$

Equation (5) implies that

$$(9)\quad c_2=\frac{e^{-\rho}(1+r)}{\lambda}.$$

Equation (6) implies that

$$(10)\quad \ell_1=1-\frac{b}{\lambda w_1}.$$

Equation (7) implies that

$$(11)\quad \ell_2=1-\frac{(1+r)e^{-\rho}b}{\lambda w_2}.$$

Now substitute equations (8) - (11) into the lifetime budget constraint, equation (2), to obtain

$$(12)\quad \frac{1}{\lambda}+\frac{e^{-\rho}(1+r)}{\lambda(1+r)}=w_1\left[1-\frac{b}{\lambda w_1}\right]+\frac{w_2}{1+r}\left[1-\frac{(1+r)e^{-\rho}b}{\lambda w_2}\right].$$

Multiplying both sides of equation (12) by $\lambda$ gives us

$$(13)\quad 1+e^{-\rho}=\lambda w_1\left[\frac{\lambda w_1-b}{\lambda w_1}\right]+\frac{\lambda w_2}{1+r}\left[\frac{\lambda w_2-(1+r)e^{-\rho}b}{\lambda w_2}\right].$$

Simplifying further allows us to obtain

$$(14)\quad 1+e^{-\rho}=\lambda w_1-b+\frac{\lambda w_2}{1+r}-e^{-\rho}b.$$

Now use the fact that $1+e^{-\rho}+b+e^{-\rho}b=(1+e^{-\rho})(1+b)$ to solve for $\lambda$:

$$(15)\quad \lambda=\frac{(1+e^{-\rho})(1+b)}{\left[w_1+w_2/(1+r)\right]}.$$

To obtain an expression for first-period labor supply, substitute equation (15) into equation (10) to obtain

$$(16)\quad \ell_1=1-\frac{b}{\frac{(1+e^{-\rho})(1+b)}{\left[w_1+w_2/(1+r)\right]}w_1}=1-\frac{b\left[w_1+w_2/(1+r)\right]}{(1+e^{-\rho})(1+b)w_1}.$$

Dividing the top and bottom of the second term on the right-hand side of (16) by $w_1$ yields

$$(17)\quad \ell_1=1-\frac{b\left[1+(w_2/w_1)(1/(1+r))\right]}{(1+e^{-\rho})(1+b)}.$$

Note that $\ell_1$ is a function of the relative wage, $w_2/w_1$. Thus any change in $w_1$ and $w_2$ that leaves $w_2/w_1$ unchanged will leave $\ell_1$ unchanged.

To obtain an expression for second-period labor supply, substitute equation (15) into equation (11) to obtain

$$(18)\quad \ell_2=1-\frac{(1+r)e^{-\rho}b}{\frac{(1+e^{-\rho})(1+b)}{\left[w_1+w_2/(1+r)\right]}w_2}=1-\frac{(1+r)e^{-\rho}b\left[w_1+w_2/(1+r)\right]}{(1+e^{-\rho})(1+b)w_2}.$$

Dividing the top and bottom of the second term on the right-hand side of (18) by $w_2$ yields

$$(19)\quad \ell_2=1-\frac{(1+r)e^{-\rho}b\left[(w_1/w_2)+1/(1+r)\right]}{(1+e^{-\rho})(1+b)}.$$

Again, note that $\ell_2$ depends only on the relative wage, $w_1/w_2$. Thus any change in $w_1$ and $w_2$ that leaves $w_1/w_2$ unchanged will leave $\ell_2$ unchanged.

**(b)(i)** The fact that the household has initial wealth of $Z>0$ will not affect equation (5.23) in the text — the Euler equation — that relates consumption in one period to expectations of consumption the following period. The fact that the household has initial wealth does not change the marginal utility lost from reducing current consumption by a small amount today nor does it change the expected marginal utility gained by using the resulting greater wealth to increase consumption next period above what it otherwise would have been. That is, it does not affect the experiment by which we informally derived the Euler equation. The budget constraint, just as in the Ramsey model, only becomes important when determining the level of consumption each period.

**(b)(ii)** The result in part (a) will not continue to hold if the household has initial wealth. The new lifetime budget constraint is given by

$$(20)\quad c_1+\frac{1}{1+r}c_2=Z+w_1\ell_1+\frac{1}{1+r}w_2\ell_2.$$

The addition of a constant to lifetime wealth does not affect the four first-order conditions. Take those first-order conditions, equations (8) through (11), and substitute them into this new budget constraint:

$$(21)\quad \frac{1}{\lambda}+\frac{e^{-\rho}(1+r)}{\lambda(1+r)}=Z+w_1\left[1-\frac{b}{\lambda w_1}\right]+\frac{w_2}{1+r}\left[1-\frac{(1+r)e^{-\rho}b}{\lambda w_2}\right].$$

Following the same algebra steps as in part (a) now yields

$$(22)\quad \lambda=\frac{(1+e^{-\rho})(1+b)}{\left[Z+w_1+w_2/(1+r)\right]}.$$

To obtain an expression for first-period labor supply, substitute equation (22) into equation (10) to obtain

$$(23)\quad \ell_1=1-\frac{b}{\frac{(1+e^{-\rho})(1+b)}{\left[Z+w_1+w_2/(1+r)\right]}w_1}=1-\frac{b\left[Z+w_1+w_2/(1+r)\right]}{(1+e^{-\rho})(1+b)w_1}.$$

Dividing the top and bottom of the second term on the right-hand side of (23) by $w_1$ yields

$$(24)\quad \ell_1=1-\frac{b\left[(Z/w_1)+1+(w_2/w_1)(1/(1+r))\right]}{(1+e^{-\rho})(1+b)}.$$

Taking the derivative of $\ell_1$ with respect to $w_1$ — imposing the condition that $w_2/w_1$ remains constant — yields

$$(25)\quad \frac{\partial\ell_1}{\partial w_1}=\frac{bZ/w_1^2}{(1+e^{-\rho})(1+b)}>0.$$

Thus a change in $w_1$, even if it is accompanied by a change in $w_2$ such that relative wages remain constant, does affect first-period labor supply. In fact, a rise in the first-period wage increases first-period labor supply.

To obtain an expression for second-period labor supply, substitute equation (22) into equation (11) to obtain

$$(26)\quad \ell_2=1-\frac{(1+r)e^{-\rho}b}{\frac{(1+e^{-\rho})(1+b)}{\left[Z+w_1+w_2/(1+r)\right]}w_2}=1-\frac{(1+r)e^{-\rho}b\left[Z+w_1+w_2/(1+r)\right]}{(1+e^{-\rho})(1+b)w_2}.$$

Dividing the top and bottom of the second term on the right-hand side of (26) by $w_2$ yields

$$(27)\quad \ell_2=1-\frac{(1+r)e^{-\rho}b\left[(Z/w_2)+(w_1/w_2)+1/(1+r)\right]}{(1+e^{-\rho})(1+b)}.$$

Taking the derivative of $\ell_2$ with respect to $w_2$ — imposing the condition that $w_1/w_2$ remains constant — yields

$$(28)\quad \frac{\partial\ell_2}{\partial w_2}=\frac{(1+r)e^{-\rho}bZ/w_2^2}{(1+e^{-\rho})(1+b)}>0.$$

Thus a change in $w_2$, even if it is accompanied by a change in $w_1$ such that relative wages remain constant, does affect second-period labor supply. In fact, a rise in the second-period wage increases second-period labor supply.

## Problem 5.6

**(a)** The real interest rate is potentially random, so let $r=E[r]+\varepsilon$ where $\varepsilon$ is a mean-zero random error. The individual maximizes expected utility as given by

$$(1)\quad U=\ln C_1+E\left[\ln C_2\right].$$

Substituting in for $C_2$ yields

$$(2)\quad U=\ln C_1+E\left[\ln\left((1+E[r]+\varepsilon)(Y_1-C_1)\right)\right].$$

Set the derivative of equation (2) with respect to $C_1$ equal to zero to obtain the first-order condition:

$$(3)\quad \partial U/\partial C_1=1/C_1+E\left[(-1)(1+E[r]+\varepsilon)/(1+E[r]+\varepsilon)(Y_1-C_1)\right]=0,$$

or simplifying

$$(4)\quad 1/C_1-E\left[1/(Y_1-C_1)\right]=0.$$

Since $1/(Y_1-C_1)$ is not random, $E\left[1/(Y_1-C_1)\right]=1/(Y_1-C_1)$ and thus we can write

$$(5)\quad C_1=Y_1/2.$$

In this case, the choice of $C_1$ is not affected by whether $r$ is certain or not. Even if $r$ is random, the individual simply consumes half of first-period income and saves the rest.

**(b)** Now the individual does not receive any first-period income but receives income $Y_2$ in period 2. So the individual's problem is to maximize expected utility as given by equation (1), subject to

$$(6)\quad C_1=B_1,$$

and

$$(7)\quad C_2=Y_2-(1+E[r]+\varepsilon)B_1=Y_2-(1+E[r]+\varepsilon)C_1,$$

where $B_1$ represents the amount of borrowing the individual does in the first period. Substituting (7) into the expected utility function (1) yields

$$(8)\quad U=\ln C_1+E\left[\ln(Y_2-(1+E[r]+\varepsilon)C_1)\right].$$

Set the derivative of equation (8) with respect to $C_1$ equal to zero to find the first-order condition:

$$(9)\quad \partial U/\partial C_1=1/C_1-E\left[(1+E[r]+\varepsilon)/C_2\right]=0.$$

Use the formula for the expected value of the product of 2 random variables — $E[XY]=E[X]E[Y]+\text{cov}(X,Y)$ — to obtain

$$(10)\quad 1/C_1=(1+E[r])E\left[1/C_2\right]+\text{cov}(1+E[r]+\varepsilon,1/C_2).$$

The covariance term is positive. Intuitively, a higher $\varepsilon$ means the individual has to pay more interest on her borrowing which forces her to have lower $C_2$ and thus higher $1/C_2$.

If $r$ is not random — so that $r=E[r]$ with certainty — we can rewrite equation (10) as

$$(11)\quad 1/C_1=(1+E[r])(1/C_2)=(1+E[r])/\left[Y_2-(1+E[r])C_1\right],$$

which implies that

$$(12)\quad Y_2-(1+E[r])C_1=(1+E[r])C_1.$$

Solving for $C_1$ yields

$$(13)\quad C_1=Y_2/2(1+E[r]).$$

In the case where $r$ is random, equation (10) can be written as

$$(14)\quad 1/C_1=E\left[1+E[r]+\varepsilon\right]E\left[1/C_2\right]+\text{cov}(1+E[r]+\varepsilon,1/C_2).$$

Since $1/C_2$ is a convex function of $C_2$, then by Jensen's inequality we have $E[1/C_2]>1/E[C_2]$. In addition, because the covariance term is positive, we can write

$$(15)\quad 1/C_1=(1+E[r])E\left[1/C_2\right]+\text{cov}(1+E[r]+\varepsilon,1/C_2)>(1+E[r])\left[1/E[C_2]\right].$$

Substituting into this inequality the fact that $E[C_2]=Y_2-(1+E[r])C_1$ yields

$$(16)\quad 1/C_1>(1+E[r])/\left[Y_2-(1+E[r])C_1\right],$$

which implies that

$$(17)\quad Y_2-(1+E[r])C_1>(1+E[r])C_1.$$

The inequality in (17) can be rewritten as

$$(18)\quad 2(1+E[r])C_1<Y_2$$

or simply

$$(19)\quad C_1<Y_2/2(1+E[r]).$$

Note from equation (13) that the right-hand side of (19) is the optimal choice of $C_1$ under certainty. Thus we have shown that if $r$ becomes random with no change in the expected value of $r$, the optimal choice of $C_1$ becomes smaller. Essentially, if there is some uncertainty about how much interest the individual will have to pay in the second period, she is more cautious in her decision as to how much to borrow and consume in the first period.

## Problem 5.7

**(a)** Imagine the household increasing its labor supply per member in period t by a small amount $\Delta\ell$. Suppose it then uses the resulting greater wealth to allow less labor supply per member in the next period and allowing for consumption per member to be the same in both periods as it otherwise would have been. If the household is behaving optimally, a marginal change of this type must leave expected lifetime utility unchanged.

Household utility and the instantaneous utility function of the representative member of the household are given by

$$(1)\quad U=\sum_{t=0}^{t=\infty}e^{-\rho t}u(c_t,1-\ell_t)N_t/H,$$

and

$$(2)\quad u_t=\ln c_t+b\ln(1-\ell_t).$$

From equations (1) and (2), the marginal disutility of working in period t is given by

$$(3)\quad -\partial U/\partial\ell_t=e^{-\rho t}(N_t/H)\left[b/(1-\ell_t)\right].$$

Thus increasing labor supply per member by $\Delta\ell$ has the following utility cost for the household:

$$(4)\quad \text{Utility Cost}=e^{-\rho t}(N_t/H)\left[b/(1-\ell_t)\right]\Delta\ell.$$

This change in labor supply raises income per member in period t by $w_t\Delta\ell$. Note that the household has $e^n$ times as many members in period t + 1 as in period t. Thus the increase in wealth per member in period t + 1 is $e^{-n}\left[(1+r_{t+1})w_t\Delta\ell\right]$.

We need to determine how much this change in labor supply in period t allows labor supply per member in period t + 1 to fall, if the path of consumption is to be unaffected. In period t + 1, giving up one unit of labor per member costs $w_{t+1}$ in lost income per member. Thus giving up $1/w_{t+1}$ units of labor per member implies lost income of one per member. Or, giving up $\left[e^{-n}(1+r_{t+1})w_t\Delta\ell\right]/w_{t+1}$ units of labor results in lost income per member of $e^{-n}(1+r_{t+1})w_t\Delta\ell$. That is exactly equal to the extra wealth per member the household has from working more last period. Thus we have determined that labor supply per member can fall below what it otherwise would have been by the amount $\left[e^{-n}(1+r_{t+1})w_t\Delta\ell\right]/w_{t+1}$ while still allowing consumption to be the same as it otherwise would have been. This allowable drop in labor supply per member results in the following expected utility benefit as of period t:

$$(5)\quad \text{Expected Utility Benefit}=E_t\left[e^{-\rho(t+1)}\frac{N_{t+1}}{H}\frac{b}{(1-\ell_{t+1})}\frac{e^{-n}(1+r_{t+1})w_t\Delta\ell}{w_{t+1}}\right].$$

Equating the cost and expected benefit yields

$$(6)\quad e^{-\rho t}\frac{N_t}{H}\frac{b}{(1-\ell_t)}\Delta\ell=E_t\left[e^{-\rho(t+1)}\frac{N_{t+1}}{H}\frac{b}{(1-\ell_{t+1})}\frac{e^{-n}(1+r_{t+1})w_t\Delta\ell}{w_{t+1}}\right].$$

Since $e^{-\rho(t+1)}(N_{t+1}/H)e^{-n}$ is not uncertain and since $N_{t+1}=N_t e^n$, this simplifies to

$$(7)\quad \frac{b}{(1-\ell_t)}=e^{-\rho}E_t\left[\frac{b(1+r_{t+1})w_t}{(1-\ell_{t+1})w_{t+1}}\right].$$

**(b)** Consider the household in period t. Suppose it reduces its current consumption per member by a small amount $\Delta c$ and then uses the resulting greater wealth to increase consumption per member in the next period above what it otherwise would have been. The following equation, (5.23) in the text, gives the condition this experiment implies, assuming the household is behaving optimally:

$$(5.23)\quad \frac{1}{c_t}=e^{-\rho}E_t\left[\frac{1}{c_{t+1}}(1+r_{t+1})\right].$$

Now imagine the household increasing its labor supply per member in period t by a small amount $\Delta\ell$ and using the resulting income to increase its consumption in that period. The following equation, (5.26) in the text, gives the condition that this experiment implies, assuming that the household is behaving optimally:

$$(5.26)\quad \frac{c_t}{1-\ell_t}=\frac{w_t}{b}.$$

Solving for $1/c_t$ gives us

$$(8)\quad \frac{1}{c_t}=\frac{b}{(1-\ell_t)w_t}.$$

Note that equations (5.26) and (8) hold in every period. Thus for period t + 1, we can write

$$(9)\quad \frac{1}{c_{t+1}}=\frac{b}{(1-\ell_{t+1})w_{t+1}}.$$

Substituting equations (8) and (9) into equation (5.23) yields

$$(10)\quad \frac{b}{(1-\ell_t)w_t}=e^{-\rho}E_t\left[\frac{b(1+r_{t+1})}{(1-\ell_{t+1})w_{t+1}}\right].$$

Multiplying both sides of equation (10) by $w_t$, and using the fact that $E_t\left[w_t\right]=w_t$ gives us

$$(11)\quad \frac{b}{(1-\ell_t)}=e^{-\rho}E_t\left[\frac{b(1+r_{t+1})w_t}{(1-\ell_{t+1})w_{t+1}}\right].$$

This is the same condition obtained from the experiment in part (a).

## Problem 5.8

**(a)** To obtain the first-order condition or Euler equation, we can use the informal perturbation method. The experiment is to suppose the individual reduces period-t consumption by $\Delta C$. She then uses the resulting greater wealth in period t + 1 to increase consumption above what it otherwise would have been. The utility cost in period t of doing so is given by the following expression:

$$(1)\quad \text{Utility Cost}=\left[1/(1+\rho)\right]^t u'(C_t)\Delta C=\left[1/(1+\rho)\right]^t\left[1-2\theta C_t\right]\Delta C,$$

where we have used the instantaneous utility function, $u(C_t)=C_t-\theta C_t^2$, to calculate $u'(C_t)$.

The following expression gives the expected utility gain in period t + 1 from the above experiment:

$$(2)\quad \text{Exp. Utility Gain}=E_t\left[\left(1/(1+\rho)\right)^{t+1}u'(C_{t+1})(1+A)\Delta C\right]=\left[1/(1+\rho)\right]^{t+1}E_t\left[1-2\theta C_{t+1}\right](1+A)\Delta C,$$

where A is the real interest rate. Equation (2) simplifies to

$$(3)\quad \text{Exp. Utility Gain}=\left[1/(1+\rho)\right]^{t+1}\left[1-2\theta E_t\left[C_{t+1}\right]\right](1+A)\Delta C.$$

If the individual is optimizing, the utility cost from this perturbation must equal the expected utility gain:

$$(4)\quad \left[1/(1+\rho)\right]^t\left[1-2\theta C_t\right]\Delta C=\left[1/(1+\rho)\right]^{t+1}\left[1-2\theta E_t\left[C_{t+1}\right]\right](1+A)\Delta C,$$

or simply

$$(5)\quad 1-2\theta C_t=\left[1/(1+\rho)\right](1+A)\left[1-2\theta E_t\left[C_{t+1}\right]\right].$$

Using the fact that $\rho=A$ and simplifying yields

$$(6)\quad C_t=E_t\left[C_{t+1}\right].$$

Consumption follows a random walk. The expected value of consumption next period is simply equal to today's actual realization of consumption.

**(b)** We will guess that consumption takes the form

$$(7)\quad C_t=\alpha+\beta K_t+\gamma e_t.$$

Substitute equation (7) and the production function, $Y_t=AK_t+e_t$, into the capital-accumulation equation, $K_{t+1}=K_t+Y_t-C_t$, to obtain

$$(8)\quad K_{t+1}=K_t+AK_t+e_t-\alpha-\beta K_t-\gamma e_t,$$

or simply

$$(9)\quad K_{t+1}=-\alpha+(1+A-\beta)K_t+(1-\gamma)e_t.$$

**(c)** Substitute equation (7) and equation (7) lagged forward one period into the first-order condition, equation (1):

$$(10)\quad \alpha+\beta K_t+\gamma e_t=E_t\left[\alpha+\beta K_{t+1}+\gamma e_{t+1}\right].$$

Substituting equation (9) into equation (10) yields

$$(11)\quad \alpha+\beta K_t+\gamma e_t=\alpha+\beta E_t\left[-\alpha+(1+A-\beta)K_t+(1-\gamma)e_t\right]+\gamma E_t\left[e_{t+1}\right].$$

Noting that $E_t\left[e_{t+1}\right]=E_t\left[\phi e_t+\varepsilon_{t+1}\right]=\phi e_t$, we can collect terms to obtain

$$(12)\quad \alpha+\beta K_t+\gamma e_t=\alpha(1-\beta)+\beta(1+A-\beta)K_t+\left[\beta+\gamma(\phi-\beta)\right]e_t.$$

In order for equation (12) to hold, we need the coefficients on $K_t$ and $e_t$, as well as the constant term, to be the same on both sides. Equating the coefficients on $K_t$ gives us

$$(13)\quad \beta=\beta(1+A-\beta),$$

or simply

$$(14)\quad \beta=A.$$

Equating the coefficients on $e_t$ gives us

$$(15)\quad \gamma=\beta+\gamma(\phi-\beta).$$

Using equation (14) and simplifying yields

$$(16)\quad \gamma(1-\phi+A)=A,$$

or simply

$$(17)\quad \gamma=\frac{A}{1-\phi+A}.$$

Finally, equating the constant terms yields

$$(18)\quad \alpha=\alpha(1-\beta).$$

Unless $\beta=A=1$, this requires

$$(19)\quad \alpha=0.$$

Note that we are also ignoring the case in which $\beta=0$ and $\gamma=0$ with no restriction on $\alpha$.

**(d)** Substituting equations (14), (17), and (19) into the guess for consumption, equation (7), and the capital-accumulation equation, equation (9), yields

$$(20)\quad C_t=AK_t+\left(\frac{A}{1-\phi+A}\right)e_t,$$

and

$$(21)\quad K_{t+1}=K_t+\left(\frac{1-\phi}{1-\phi+A}\right)e_t.$$

To keep the analysis simple, and without loss of generality, we can assume that $\varepsilon$, and thus e, both equal 0 until some period t. In period t, there is a one-time, positive realization of $\varepsilon_t=1-\phi+A$. From period t + 1 forward, $\varepsilon=0$ again. In what follows, the change in a variable refers to the difference between its actual value and the value it would have had in the absence of the one-time shock (i.e. if $\varepsilon$ and e had remained at 0 forever).

In period t, $K_t$ is unaffected. From equation (21), we can see that $K_t$ is determined by last period's capital stock and last period's realization of e. From the production function, $Y_t=AK_t+e_t$, we have

$$(22)\quad \Delta Y_t=A\Delta K_t+\Delta e_t=0+(1-\phi+A).$$

Thus output in the period of the shock is higher by $(1-\phi+A)$. From equation (20), the change in consumption is given by

$$(23)\quad \Delta C_t=A\Delta K_t+\left(\frac{A}{1-\phi+A}\right)\Delta e_t=0+\left(\frac{A}{1-\phi+A}\right)(1-\phi+A)=A.$$

Thus consumption in the period of the shock is higher by A.

In period t + 1, even though $\varepsilon_{t+1}$ is assumed to be 0 again, $e_{t+1}$ is different than it would have been in the absence of the one-time shock due to the autoregressive form of the e terms. More precisely

$$(24)\quad \Delta e_{t+1}=\phi\Delta e_t=\phi(1-\phi+A).$$

From equation (21), the change in the capital stock is given by

$$(25)\quad \Delta K_{t+1}=\Delta K_t+\left(\frac{1-\phi}{1-\phi+A}\right)\Delta e_t=0+\left(\frac{1-\phi}{1-\phi+A}\right)(1-\phi+A)=(1-\phi).$$

Intuitively, last period, output rose by $(1-\phi+A)$ but consumption rose only by A. The rest of the increase in output, $(1-\phi)$, was devoted to investment and hence the rise in this period's capital stock by an equal amount (we are assuming no depreciation). From the production function, $Y_{t+1}=AK_{t+1}+e_{t+1}$, the change in output is

$$(26)\quad \Delta Y_{t+1}=A\Delta K_{t+1}+\Delta e_{t+1}=A(1-\phi)+\phi(1-\phi)+A=A-\phi A+\phi+\phi A-\phi^2=A+\phi(1-\phi).$$

From equation (20), the change in consumption is given by

$$(27)\quad \Delta C_{t+1}=A\Delta K_{t+1}+\left(\frac{A}{1-\phi+A}\right)\Delta e_{t+1}=A(1-\phi)+\left(\frac{A}{1-\phi+A}\right)\phi(1-\phi+A)=A-\phi A+\phi A=A.$$

Thus there are no further dynamics for consumption. It remains higher than it would have been in the absence of the shock by the amount A.

Similarly, we can calculate these changes for period t+2:

$$(28)\quad \Delta e_{t+2}=\phi\Delta e_{t+1}=\phi^2(1-\phi+A);$$

$$(29)\quad \Delta K_{t+2}=\Delta K_{t+1}+\left(\frac{1-\phi}{1-\phi+A}\right)\Delta e_{t+1}=(1-\phi)+\left[\frac{(1-\phi)\phi(1-\phi+A)}{1-\phi+A}\right]=(1-\phi)+\phi(1-\phi)=1-\phi^2;$$

$$(30)\quad \Delta Y_{t+2}=A\Delta K_{t+2}+\Delta e_{t+2}=A(1-\phi)+A\phi(1-\phi)+\phi^2(1-\phi+A)=A+\phi^2(1-\phi);\quad\text{and}$$

$$(31)\quad \Delta C_{t+2}=A\Delta K_{t+2}+\left(\frac{A}{1-\phi+A}\right)\Delta e_{t+2}=A(1-\phi)^2+\left(\frac{A}{1-\phi+A}\right)\phi^2(1-\phi+A)=A-\phi^2 A+\phi^2 A=A.$$

The pattern can now be inferred. Suppose there is a one-time shock of $\varepsilon_t=1-\phi+A$. In the period of the shock, consumption rises by A and permanently stays at that new level with no further dynamics. In addition, n periods after the shock, the change in output is

$$(32)\quad \Delta Y_{t+n}=A+\phi^n(1-\phi),$$

and the change in the capital stock is

$$(33)\quad \Delta K_{t+n}=1-\phi^n.$$

The nature of the dynamics of Y and K depends on the value of $\phi$. In the special case in which $\phi$ is equal to 0, so that there is no persistence in the technology shock, there are no further dynamics after period t + 1. The period after the shock, and in all those thereafter, capital is higher by one and output is higher by A.

For the case of $0<\phi<1$, the capital stock rises by $(1-\phi)$ the period after the shock. It then increases more each period until it asymptotically approaches its new long-run level that is one higher than it would have been in the absence of the shock. Output rises by $(1-\phi+A)$ the period of the shock. It then decreases each period until it asymptotically approaches its new long-run level that is A higher than it would have been in the absence of the shock.

For the case of $-1<\phi<0$, capital and output oscillate — alternating above and below their new long-run levels in successive periods — and gradually settle down to be one and A higher, respectively.

## Problem 5.9

**(a)** To obtain the first-order condition or Euler equation, we can use the informal perturbation method. The experiment is to suppose the individual reduces period-t consumption by $\Delta C$. She then uses the resulting greater wealth in period t + 1 to increase consumption above what it otherwise would have been. The utility cost in period t of doing so is given by the following expression:

$$(1)\quad \text{Utility Cost}=\left[1/(1+\rho)\right]^t u'(C_t)\Delta C=\left[1/(1+\rho)\right]^t\left[1-2\theta(C_t+\nu_t)\right]\Delta C,$$

where we have used the instantaneous utility function, $u(C_t)=C_t-\theta(C_t+\nu_t)^2$, to calculate $u'(C_t)$.

The expected utility gain in period t + 1 from the above experiment is given by the following:

$$(2)\quad \text{Expected Utility Gain}=E_t\left[\left(1/(1+\rho)\right)^{t+1}u'(C_{t+1})(1+A)\Delta C\right]=\left[1/(1+\rho)\right]^{t+1}E_t\left[1-2\theta(C_{t+1}+\nu_{t+1})\right](1+A)\Delta C,$$

where A is the real interest rate. Since $\nu$ is white noise, $E_t\left[\nu_{t+1}\right]=0$, and thus

$$(3)\quad \text{Expected Utility Gain}=\left[1/(1+\rho)\right]^{t+1}\left[1-2\theta E_t\left[C_{t+1}\right]\right](1+A)\Delta C.$$

If the individual is optimizing, the utility cost from this perturbation must equal the expected utility gain:

$$(4)\quad \left[1/(1+\rho)\right]^t\left[1-2\theta(C_t+\nu_t)\right]\Delta C=\left[1/(1+\rho)\right]^{t+1}\left[1-2\theta E_t\left[C_{t+1}\right]\right](1+A)\Delta C,$$

or simply

$$(5)\quad 1-2\theta(C_t+\nu_t)=\left[1/(1+\rho)\right](1+A)\left[1-2\theta E_t\left[C_{t+1}\right]\right].$$

Using the fact that $\rho=A$ and simplifying yields

$$(6)\quad C_t+\nu_t=E_t\left[C_{t+1}\right].$$

**(b)** We will guess that consumption takes the form

$$(7)\quad C_t=\alpha+\beta K_t+\gamma\nu_t.$$

Substitute equation (7) and the production function, $Y_t=AK_t$, into the capital-accumulation equation, $K_{t+1}=K_t+Y_t-C_t$, to obtain

$$(8)\quad K_{t+1}=K_t+AK_t-\alpha-\beta K_t-\gamma\nu_t,$$

or simply

$$(9)\quad K_{t+1}=-\alpha+(1+A-\beta)K_t-\gamma\nu_t.$$

**(c)** Substitute equation (7) and equation (7) lagged forward one period into the first-order condition, equation (6):

$$(10)\quad \alpha+\beta K_t+\gamma\nu_t+\nu_t=E_t\left[\alpha+\beta K_{t+1}+\gamma\nu_{t+1}\right].$$

Noting that $E_t\left[V_{t+1}\right]=0$, we have

$$(11)\quad \alpha+\beta K_t+(\gamma+1)\nu_t=\alpha+\beta E_t\left[K_{t+1}\right].$$

Substitute equation (9) into equation (11). Since $K_{t+1}$ is a function of $K_t$ and $\nu_t$ which are both known at time t, we have

$$(12)\quad \alpha+\beta K_t+(\gamma+1)\nu_t=\alpha+\beta\left[-\alpha+(1+A-\beta)K_t-\gamma\nu_t\right].$$

Simplifying yields

$$(13)\quad \alpha+\beta K_t+(\gamma+1)\nu_t=\alpha(1-\beta)+\beta(1+A-\beta)K_t-\beta\gamma\nu_t.$$

In order for equation (13) to hold, we need the coefficients on $K_t$, $\nu_t$, and the constant term to be the same on both sides. That is, we need

$$(14)\quad \beta=\beta(1+A-\beta),$$

which implies that

$$(15)\quad \beta=A.$$

In addition, we require that

$$(16)\quad \gamma+1=-\beta\gamma,$$

or simply

$$(17)\quad \gamma=-1/(1+\beta).$$

Substituting equation (15) into equation (17) gives us

$$(18)\quad \gamma=-1/(1+A).$$

Finally, we require that

$$(19)\quad \alpha(1-\beta)=\alpha.$$

If $\beta$ does not equal 0, this implies that

$$(20)\quad \alpha=0.$$

There is another set of parameter values that satisfies equation (13): $\beta=0$ and $\gamma=-1$ with no restriction on $\alpha$. This second solution is economically unappealing, however, since $\beta=0$ implies that consumption does not depend on the capital stock. This is not realistic since consumption depends on output which in turn is determined by the capital stock. Thus we can, on economic grounds, ignore this second solution.

**(d)** Substituting equations (15), (18) and (20) into the guess for consumption, equation (7), and the capital-accumulation equation, equation (9), yields

$$(21)\quad C_t=AK_t-\left[1/(1+A)\right]\nu_t,$$

and

$$(22)\quad K_{t+1}=K_t+\left[1/(1+A)\right]\nu_t.$$

Without loss of generality, we can assume that $\nu=0$ until some period t when there is a one-time positive realization of $\nu_t$. To keep the analysis simple, assume that $\nu_t=(1+A)$. From period t + 1 forward, $\nu=0$ again.

In period t, $K_t$ is unaffected. It is determined by last period's capital stock and last period's saving. From the production function, $Y_t=AK_t$, $Y_t$ is unaffected since $K_t$ is unaffected. From equation (21), we can see that consumption in period t, $C_t$, is lower by $\left[1/(1+A)\right]\nu_t=\left[1/(1+A)\right](1+A)=1$.

In period t + 1, we can see from equation (22) that $K_{t+1}$ is higher by $\left[1/(1+A)\right]\nu_t=\left[1/(1+A)\right](1+A)=1$. Intuitively, last period's drop in consumption by one, with unchanged output, meant an increase in saving of one. This in turn means an increase in this period's capital stock by one. Through the production function, since $K_{t+1}$ is higher by one, output is higher by A. Finally, with $\nu_{t+1}$ assumed to be 0, then since $K_{t+1}$ is higher by one, $C_{t+1}$ must be higher than it was in period t - 1 (before the shock) by A. This last fact can be seen from equation (21).

From period t + 2 forward, assuming $\nu=0$ forever, there will be no further dynamics. K stays at its new higher level: one higher than in period t - 1. Y stays at its new higher level: A higher than in period t - 1. C stays at its new higher level: A higher than in period t - 1. All of this is depicted in the figure below.

![Figure 5-1](../images/chapter5/fig5-1-consumption-output-capital-after-shock.png)

*Per-period levels of C, Y, and K before, at, and after a one-time shock at t.*

## Problem 5.10

**(a)** From the Solow, Ramsey, and Diamond models it is clear that on the balanced growth path without shocks, the growth rates of Y, K and C are all equal to n + g. In addition, the growth rate of w is g, the growth rate of L is n, and the growth rates of $\ell$ and r are zero. Given the logarithmic structure here, "growth rate" means the change in the logarithm of the variable; the fact that the growth rate of K is n + g means that $\ln(K_{t+1})-\ln(K_t)=n+g$.

Dividing both sides of the production function, $Y_t=K_t^{\alpha}\left[A_tL_t\right]^{1-\alpha}$, by $A_tL_t$ yields

$$(1)\quad Y_t/A_tL_t=K_t^{\alpha}\left[A_tL_t\right]^{-\alpha}=\left[K_t/A_tL_t\right]^{\alpha}.$$

Since $y^{*}$ and $k^{*}$ are the balanced-growth-path values of Y/AL and K/AL respectively, we have

$$(2)\quad y^{*}=k^{*\alpha}.$$

Similarly, dividing both sides of the capital-accumulation equation, $K_{t+1}=K_t+Y_t-C_t-G_t-\delta K_t$, by $A_tL_t$ gives us

$$(3)\quad \frac{K_{t+1}}{A_tL_t}=\frac{K_t}{A_tL_t}+\frac{Y_t}{A_tL_t}-\frac{C_t}{A_tL_t}-\frac{G_t}{A_tL_t}-\frac{\delta K_t}{A_tL_t}.$$

Using the notation given in the question and the fact that $K_{t+1}=e^ne^gK_t$ on the balanced growth path and thus that $K_{t+1}/A_tL_t=e^ne^gk^{*}$ yields

$$(4)\quad e^ne^gk^{*}=k^{*}+y^{*}-c^{*}-G^{*}-\delta k^{*}.$$

Dividing both sides of the equation giving the real wage, $w_t=(1-\alpha)\left[K_t/A_tL_t\right]^{\alpha}A_t$, by $A_t$ yields

$$(5)\quad w_t/A_t=(1-\alpha)\left[K_t/A_tL_t\right]^{\alpha}.$$

Denoting the value of w/A on the balanced growth path as $w^{*}$ gives us

$$(6)\quad w^{*}=(1-\alpha)k^{*\alpha}.$$

From equation (5.4) in the text giving the real interest rate, we have on a balanced growth path

$$(7)\quad r^{*}=\alpha k^{*(1-\alpha)}-\delta.$$

We need to transform textbook equation (5.26), which relates the trade-off between current consumption and current labor supply, into an expression concerning the balanced growth path without shocks. Note that in equation (5.26), $c_t/(1-\ell_t)=w_t/b$, c is consumption per person, C/N. We are interested in $c^{*}$ which is consumption per unit of effective labor, C/AL. Since $C/N=(C/AL)(L/N)A$, on the balanced growth path it is true that $c=c^{*}\ell^{*}A$. Using this fact and dividing both sides of equation (5.26) by A, we obtain

$$(8)\quad \frac{c^{*}\ell^{*}A/A}{(1-\ell^{*})}=\frac{w/A}{b}.$$

Since $w^{*}=W/A$, we have

$$(9)\quad \frac{c^{*}\ell^{*}}{(1-\ell^{*})}=\frac{w^{*}}{b}.$$

Finally, we need to transform textbook equation (5.23), which relates the tradeoff between current and future consumption. First, since there is no uncertainty without any shocks, we can write equation (5.23), $1/c_t=e^{-\rho}E_t\left[(1+r_{t+1})/c_{t+1}\right]$, as

$$(10)\quad 1/c_t=e^{-\rho}(1+r_{t+1})/c_{t+1}.$$

Then multiply both sides of equation (10) by $c_{t+1}$:

$$(11)\quad c_{t+1}/c_t=e^{-\rho}(1+r_{t+1}).$$

On the balanced growth path, consumption per person grows at rate g and thus $c_{t+1}=c_te^g$ or $c_{t+1}/c_t=e^g$. Thus we have

$$(12)\quad 1+r^{*}=e^{\rho+g}.$$

We now have six equations in the following six variables: $y^{*}$, $k^{*}$, $c^{*}$, $w^{*}$, $\ell^{*}$, and $r^{*}$.

**(b)** We need to assume the following parameter values: $\alpha=1/3$, g = 0.005, n = 0.0025, $\delta=0.025$, $r^{*}=0.015$, and $\ell^{*}=1/3$. Note that these are quarterly values for n, g and $r^{*}$.

From equation (7), we can obtain an expression for capital per unit of effective labor on the balanced growth path, $k^{*}$:

$$(13)\quad k^{*}=\left[\alpha/(r^{*}+\delta)\right]^{1/(1-\alpha)}.$$

Substituting the given parameter values yields

$$(14)\quad k^{*}=\left[(1/3)/(0.015+0.025)\right]^{1/(1-1/3)}=24.0563.$$

Substituting this value for $k^{*}$ into equation (2) gives us a value for quarterly output per unit of effective labor on the balanced growth path:

$$(15)\quad y^{*}=k^{*\alpha}=(24.0563)^{1/3}=2.8868.$$

We are told that the ratio of government purchases to output on the balanced growth path is $(G/Y)^{*}=0.2$. This means that:

$$(16)\quad \left[G/AL\right]/\left[Y/AL\right]=0.2$$

and substituting for the value of $y^{*}$ calculated above gives us

$$(17)\quad G/AL\equiv G^{*}=(0.2)(2.8868)=0.5774.$$

From equation (4), we can solve for consumption per unit of effective labor on the balanced growth path, $c^{*}$:

$$(18)\quad c^{*}=k^{*}+y^{*}-G^{*}-\delta k^{*}-e^ne^gk^{*}=(1-\delta-e^ne^g)k^{*}+y^{*}-G^{*}.$$

Substituting for the values we know yields

$$(19)\quad c^{*}=(1-0.025-e^{0.0025}e^{0.005})(24.0563)+2.8868-0.5774=1.5269.$$

It is then straightforward to use these values for $c^{*}$ and $y^{*}$ to solve for the share of output devoted to consumption on the balanced growth path:

$$(20)\quad C/Y=\left[C/AL\right]/\left[Y/AL\right]\equiv c^{*}/y^{*}=1.5269/2.8868=0.5289.$$

Thus consumption's share in output is approximately 53 percent. Since output is devoted to consumption, investment, or government purchases, we know that

$$(21)\quad I/Y=1-C/Y-G/Y=1-0.5289-0.2=0.2711,$$

and thus investment's share in output is roughly 27%. Compared to actual figures for the U.S. this is giving slightly too much weight to investment and slightly too little weight to consumption. Finally, the implied ratio of capital to annual output on the balanced growth path is

$$(22)\quad K/4Y=\left[K/AL\right]/\left[4Y/AL\right]\equiv k^{*}/4y^{*}=24.0563/\left[(4)(2.8868)\right]=2.083.$$

## Problem 5.11

Before invoking the simplifying assumptions, the model here is the RBC model with no government and 100-percent depreciation, given by

$$(1)\quad Y_t=K_t^{\alpha}\left[A_tL_t\right]^{1-\alpha},\quad (2)\quad K_{t+1}=Y_t-C_t,\quad (3)\quad \ln A_t=\bar A+gt+\tilde A_t,$$

$$(4)\quad \tilde A_t=\rho_A\tilde A_{t-1}+\varepsilon_{A,t},\quad (5)\quad \ln N_t=\bar N+nt,\quad\text{and}\quad (6)\quad u_t=\ln c_t+b\ln(1-\ell_t).$$

In this question, we are simplifying by assuming $n=g=\bar A=\bar N=0$. This results in the following adjustments to the model. Population is given by

$$(7)\quad \ln N_t=0,$$

which implies that

$$(8)\quad N_t=1.$$

Since we have normalized the population to one, labor supply per person, $\ell_t$, will be the same as total labor supply, $L_t$. Thus we can rewrite the production function as

$$(9)\quad Y_t=K_t^{\alpha}\left[A_t\ell_t\right]^{1-\alpha}.$$

With respect to technology, since g and $\bar A$ are equal to 0, we have $\ln A_t=\tilde A_t$. Using equation (4) to rewrite this yields

$$(10)\quad \ln A_t=\rho_A\ln A_{t-1}+\varepsilon_{A,t}.$$

**(a)** Define the value function at time t as

$$(11)\quad V_t=\max E_t\left[\sum_{s=t}^{\infty}e^{-\rho(s-t)}\left[\ln C_s+b\ln(1-\ell_s)\right]\right].$$

Since we are solving the social planner's problem, the maximization is subject to the constraints given by the production function, equation (9), the capital-accumulation equation (2), and the technology equation (10). Thus the value function at time t is the expected present value of lifetime utility, from time t forward, evaluated at all the optimal choices of consumption and labor supply. The technique we will use here allows us to reduce what looks like a complicated multiperiod problem down to a two-period problem. That is because the value function must satisfy Bellman's Equation given by

$$(12)\quad V_t(K_t,A_t)=\max_{C_t,\ell_t}\left\{\ln C_t+b\ln(1-\ell_t)\right\}+e^{-\rho}E_t\left[V_{t+1}(K_{t+1},A_{t+1})\right].$$

Equation (12) says that the value function at time t is equal to utility at time t, evaluated at the optimal $C_t$ and $\ell_t$, plus the discounted expected value as of time t of next period's value function. That is, the expected value of maximized lifetime utility is maximized lifetime utility "today" plus "today's" expectation of maximized lifetime utility from "tomorrow" on, appropriately discounted.

**(b)** We will guess that the value function is of the form

$$(13)\quad V_t(K_t,A_t)=\beta_0+\beta_K\ln K_t+\beta_A\ln A_t.$$

Substituting this guess into equation (12), the Bellman equation, yields

$$(14)\quad V_t(K_t,A_t)=\max_{C_t,\ell_t}\left\{\ln C_t+b\ln(1-\ell_t)\right\}+e^{-\rho}E_t\left[\beta_0+\beta_K\ln K_{t+1}+\beta_A\ln A_{t+1}\right].$$

Taking logs and then expectations of both sides of equation (2), the capital-accumulation equation, yields

$$(15)\quad E_t\left[\ln K_{t+1}\right]=E_t\left[\ln(Y_t-C_t)\right]=\ln(Y_t-C_t),$$

since $Y_t$ and $C_t$ are both known as of time t. Taking the expected value of both sides of equation (10) yields

$$(16)\quad E_t\left[\ln A_{t+1}\right]=\rho_A\ln A_t,$$

since the $\varepsilon$ shocks have mean zero. Substituting equations (15) and (16) into equation (12) yields

$$(17)\quad V_t(K_t,A_t)=\max_{C_t,\ell_t}\left[\ln C_t+b\ln(1-\ell_t)\right]+e^{-\rho}\left[\beta_0+\beta_K\ln(Y_t-C_t)+\beta_A\rho_A\ln A_t\right].$$

The first-order condition for $C_t$ is

$$(18)\quad 0=1/C_t+e^{-\rho}\beta_K(-1)/(Y_t-C_t),$$

which implies that

$$(19)\quad 1/C_t=e^{-\rho}\beta_K/(Y_t-C_t).$$

Equation (19) can be rewritten as

$$(20)\quad Y_t-C_t=e^{-\rho}\beta_KC_t,$$

or simply

$$(21)\quad C_t(1+e^{-\rho}\beta_K)=Y_t.$$

Thus consumption is given by

$$(22)\quad C_t=\left[1/(1+e^{-\rho}\beta_K)\right]Y_t.$$

The ratio of consumption to output is given by

$$(23)\quad C_t/Y_t=1/(1+e^{-\rho}\beta_K).$$

Equation (23) shows that the ratio of consumption to output does not depend on $K_t$ or $A_t$.

**(c)** The first-order condition for $\ell_t$ (noting that $L_t=\ell_t$) is

$$(24)\quad 0=-b/(1-\ell_t)+\left[e^{-\rho}\beta_K/(Y_t-C_t)\right](1-\alpha)K_t^{\alpha}A_t^{1-\alpha}\ell_t^{-\alpha}.$$

Simplifying yields

$$(25)\quad b/(1-\ell_t)=\left[e^{-\rho}\beta_K/(Y_t-C_t)\right](1-\alpha)(Y_t/\ell_t).$$

Substituting equation (20) into equation (25) yields

$$(26)\quad b/(1-\ell_t)=\left[e^{-\rho}\beta_K/e^{-\rho}\beta_KC_t\right](1-\alpha)(Y_t/\ell_t)=(Y_t/C_t)\left[(1-\alpha)/\ell_t\right].$$

Substituting equation (23) into equation (26) yields

$$(27)\quad b/(1-\ell_t)=(1-\alpha)(1+e^{-\rho}\beta_K)/\ell_t.$$

Multiplying both sides of equation (27) by $(1-\ell_t)\ell_t$ gives us

$$(28)\quad b\ell_t=(1-\ell_t)(1-\alpha)(1+e^{-\rho}\beta_K).$$

Further simplification allows us to obtain

$$(29)\quad \ell_t\left[(1-\alpha)(1+e^{-\rho}\beta_K)+b\right]=(1-\alpha)(1+e^{-\rho}\beta_K),$$

and thus

$$(30)\quad \ell_t=\frac{1-\alpha}{(1-\alpha)+\left[b/(1+e^{-\rho}\beta_K)\right]}.$$

Thus $\ell_t$, labor supply per person, does not depend on $K_t$ or $A_t$ either. In addition, with some simple algebra, it is possible to solve for optimal leisure, an expression which will be useful later on:

$$(31)\quad (1-\ell_t)=b/\left[(1-\alpha)(1+e^{-\rho}\beta_K)+b\right].$$

**(d)** Now take these optimal choices of consumption and leisure, as well as the production function, and substitute them all into the value function. It will turn out that the original guess that the value function is loglinear in capital and technology is valid.

Formally, substitute equations (20), (22) and (31) into equation (17) to obtain

$$(32)\quad V_t(K_t,A_t)=\ln\left[Y_t/(1+e^{-\rho}\beta_K)\right]+b\ln\left\{b/\left[(1-\alpha)(1+e^{-\rho}\beta_K)+b\right]\right\}+e^{-\rho}\left\{\beta_0+\beta_K\ln\left[e^{-\rho}\beta_KY_t/(1+e^{-\rho}\beta_K)\right]+\beta_A\rho_A\ln A_t\right\}.$$

Substituting the production function, equation (9), into equation (32) and expanding some of the logarithms yields

$$(33)\quad V_t(K_t,A_t)=\alpha\ln K_t+(1-\alpha)\ln A_t+(1-\alpha)\ln\ell_t-\ln(1+e^{-\rho}\beta_K)+b\ln\left\{b/\left[(1-\alpha)(1+e^{-\rho}\beta_K)+b\right]\right\}+e^{-\rho}\beta_0+e^{-\rho}\beta_K\left\{\ln(e^{-\rho}\beta_K)-\ln(1+e^{-\rho}\beta_K)+\alpha\ln K_t+(1-\alpha)\ln A_t+(1-\alpha)\ln\ell_t\right\}+e^{-\rho}\beta_A\rho_A\ln A_t.$$

There is no need to substitute in for $\ell_t$ since we already know that it does not depend on $K_t$ and $A_t$ and it is really the coefficients on $\ln K_t$ and $\ln A_t$ that we are interested in. It is possible to rewrite equation (33) as

$$(34)\quad V_t(K_t,A_t)=\beta_0'+\beta_K'\ln K_t+\beta_A'\ln A_t,$$

where $\beta_K'\equiv\alpha(1+e^{-\rho}\beta_K)$, $\beta_A'\equiv(1-\alpha)(1+e^{-\rho}\beta_K)+e^{-\rho}\beta_A\rho_A$, and $\beta_0'\equiv$ the rest of the terms that do not depend upon $K_t$ or $A_t$.

**(e)** In order for our original guess to be correct, we need the coefficient on $\ln K_t$ in equation (34) to be equal to $\beta_K$. That is, we need $\beta_K=\alpha(1+e^{-\rho}\beta_K)$. Solving for $\beta_K$ yields

$$(35)\quad \beta_K=\alpha/(1-\alpha e^{-\rho}).$$

We also need the coefficient on $\ln A_t$ in equation (34) to be equal to $\beta_A$. That is, we need

$$(36)\quad \beta_A=(1-\alpha)(1+e^{-\rho}\beta_K)+e^{-\rho}\beta_A\rho_A.$$

Substituting the expression for $\beta_K$, equation (35), into equation (36) yields

$$(37)\quad \beta_A=(1-\alpha)\left\{1+\left[\alpha e^{-\rho}/(1-\alpha e^{-\rho})\right]\right\}+e^{-\rho}\beta_A\rho_A.$$

Collecting the terms in $\beta_A$ and simplifying yields

$$(38)\quad \beta_A(1-e^{-\rho}\rho_A)=(1-\alpha)/(1-\alpha e^{-\rho}),$$

and thus finally, $\beta_A$ is given by

$$(39)\quad \beta_A=(1-\alpha)/\left[(1-\alpha e^{-\rho})(1-\rho_Ae^{-\rho})\right].$$

**(f)** Substitute the value of $\beta_K$ that was derived above into the earlier solutions for $Y_t/C_t$ and $\ell_t$. That is, substitute equation (35) into equation (23):

$$(40)\quad \frac{C_t}{Y_t}=\frac{1}{1+\left[\alpha e^{-\rho}/\left(1-\alpha e^{-\rho}\right)\right]}=\frac{1}{\left[\left(1-\alpha e^{-\rho}+\alpha e^{-\rho}\right)/\left(1-\alpha e^{-\rho}\right)\right]},$$

or simply

$$(41)\quad C_t/Y_t=1-\alpha e^{-\rho}.$$

This is the same ratio of consumption to output that was obtained by deriving the competitive solution to this model, with the additional assumption of n = 0 incorporated.

Similarly for labor supply, substitute equation (35) into equation (30):

$$(42)\quad \ell_t=\frac{1-\alpha}{(1-\alpha)+b/\left[1+\left(\alpha e^{-\rho}/\left(1-\alpha e^{-\rho}\right)\right)\right]}.$$

We have already worked on an expression like the one in the denominator just above and thus

$$(43)\quad \ell_t=(1-\alpha)/\left[(1-\alpha)+b(1-\alpha e^{-\rho})\right].$$

This expression for labor supply is the same as the one that was obtained when deriving the competitive solution to the model, with the additional assumption of n = 0 incorporated.

## Problem 5.12

The derivation of a constant saving rate, $s_t=\hat s$, and a constant labor supply per person, $\ell_t=\hat\ell$, does not depend on the behavior of technology. As the text points out, it is the combination of logarithmic utility, Cobb-Douglas production, and 100 percent depreciation that causes movements in both technology and capital to have offsetting income and substitution effects on saving. These assumptions allow us to derive an expression for the saving rate that does not depend on technology. See equation (5.31) in the text. Once a constant saving rate is established, technology plays no role in the derivation that labor supply is also constant. That relies on the form of the utility function and on Cobb-Douglas production. The latter is necessary so that labor's share in income is a constant.

## Problem 5.13

**(a)** Imagine the household increasing its labor supply per member in period t by a small amount $\Delta\ell$ and using the resulting income to increase its consumption in that period. Household utility and the instantaneous utility function are given by

$$(1)\quad U=\sum_{t=0}^{t=\infty}e^{-\rho t}u(c_t,1-\ell_t)N_t/H,$$

and

$$(2)\quad u_t=\ln c_t+b(1-\ell_t)^{1-\gamma}/(1-\gamma).$$

From equations (1) and (2), the marginal disutility of working in period t is given by

$$(3)\quad -\partial U/\partial\ell_t=e^{-\rho t}(N_t/H)b(1-\ell_t)^{-\gamma}.$$

Thus increasing labor supply per member by $\Delta\ell$ has the following utility cost for the household:

$$(4)\quad \text{Utility Cost}=e^{-\rho t}(N_t/H)b(1-\ell_t)^{-\gamma}\Delta\ell.$$

Since the change raises consumption by $w_t\Delta\ell$, it has the following utility benefit for the household:

$$(5)\quad \text{Utility Benefit}=e^{-\rho t}(N_t/H)(1/c_t)w_t\Delta\ell.$$

If the household is behaving optimally, a marginal change of this type must leave expected lifetime utility unchanged. Thus the utility cost must equal the utility benefit; equating these two expressions gives us

$$(6)\quad e^{-\rho t}\frac{N_t}{H}\frac{b}{(1-\ell_t)^{\gamma}}\Delta\ell=e^{-\rho t}\frac{N_t}{H}\frac{1}{c_t}w_t\Delta\ell,$$

or simply

$$(7)\quad \frac{c_t}{(1-\ell_t)^{\gamma}}=\frac{w_t}{b}.$$

Equation (7) relates current leisure and consumption given the wage.

**(b)** With this change to the model, the saving rate is still constant. The derivation of a constant saving rate begins from the condition relating current consumption to expectations of future consumption, $1/c_t=e^{-\rho}E_t\left[(1+r_{t+1})/c_{t+1}\right]$. That relation is not affected by this change to the instantaneous utility function. The rest of the derivation depends on Cobb-Douglas production and 100 percent depreciation, but not on the way that utility is affected by leisure. Thus equation (5.33) in the text, $\hat s=\alpha e^{n-\rho}$, continues to hold.

**(c)** Leisure per person is still constant as well. Note that $c_t$ in equation (7) is consumption per person. It can be written as $c_t\equiv C_t/N_t=(1-\hat s)Y_t/N_t$, where $\hat s$ is the constant saving rate. Taking the natural logarithm of both sides of equation (7) and substituting for $c_t$ yields

$$(8)\quad \ln\left[(1-\hat s)Y_t/N_t\right]-\gamma\ln(1-\ell_t)=\ln w_t-\ln b.$$

Since the production function is Cobb-Douglas, labor's share of output is (1 - $\alpha$) and thus $w_t\ell_tN_t=(1-\alpha)Y_t$. Note that we have used $L_t\equiv\ell_tN_t$; the total amount of labor, $L_t$, is equal to labor supply per person, $\ell_t$, multiplied by the number of people, $N_t$. Rearranging, we have $w_t=(1-\alpha)Y_t/\ell_tN_t$. Substituting this fact into equation (8) yields

$$(9)\quad \ln(1-\hat s)+\ln Y_t-\ln N_t-\gamma\ln(1-\ell_t)=\ln(1-\alpha)+\ln Y_t-\ln\ell_t-\ln N_t-\ln b.$$

Canceling terms and rearranging gives us

$$(10)\quad \ln\ell_t-\gamma\ln(1-\ell_t)=\ln(1-\alpha)-\ln(1-\hat s)-\ln b.$$

Taking the exponential function of both sides of equation (10) yields

$$(11)\quad \frac{\ell_t}{(1-\ell_t)^{\gamma}}=\frac{(1-\alpha)}{b(1-\hat s)}.$$

Equation (11) implicitly defines leisure per person as a function of the constants $\gamma$, $\alpha$, b, and $\hat s$. Thus leisure per person is also a constant.

## Problem 5.14

**(a)** Taking logs of the production function, $Y_t=K_t^{\alpha}(A_tL_t)^{1-\alpha}$, gives us

$$(1)\quad \ln Y_t=\alpha\ln K_t+(1-\alpha)(\ln A_t+\ln L_t).$$

In the model of Section 5.5 it was shown that labor supply and the saving rate were constant so that $L_t=\ell_tN_t$ and $K_t=\hat sY_{t-1}$. Thus we can write

$$(2)\quad \ln Y_t=\alpha\ln\hat s+\alpha\ln Y_{t-1}+(1-\alpha)(\ln A_t+\ln\hat\ell+\ln N_t).$$

Finally we can use the equations for the evolution of technology and population, $\ln A_t=\bar A+gt+\tilde A_t$ and $\ln N_t=\bar N+nt$, to obtain

$$(3)\quad \ln Y_t=\alpha\ln\hat s+\alpha\ln Y_{t-1}+(1-\alpha)(\bar A+gt)+(1-\alpha)\tilde A_t+(1-\alpha)\left[\ln\hat\ell+\bar N+nt\right].$$

We need to solve for the path that log output would settle down to if there were no technology shocks. Start by subtracting (n + g)t from both sides of equation (3):

$$(4)\quad \ln Y_t-(n+g)t=\alpha\ln\hat s+\alpha\ln Y_{t-1}-\alpha(n+g)t+(1-\alpha)\left[\bar A+\ln\hat\ell+\bar N+\tilde A_t\right].$$

Add and subtract $\alpha(n+g)$ to the right-hand side of equation (4) to yield

$$(5)\quad \ln Y_t-(n+g)t=\alpha\ln\hat s+(1-\alpha)\left[\bar A+\ln\hat\ell+\bar N\right]-\alpha(n+g)+\alpha\left[\ln Y_{t-1}-(n+g)(t-1)\right]+(1-\alpha)\tilde A_t.$$

Now define $Q\equiv\alpha\ln\hat s+(1-\alpha)\left[\bar A+\ln\hat\ell+\bar N\right]-\alpha(n+g)$ and use this to rewrite equation (5) as

$$(6)\quad \ln Y_t-(n+g)t=Q+\alpha\left[\ln Y_{t-1}-(n+g)(t-1)\right]+(1-\alpha)\tilde A_t.$$

On a balanced growth path with no shocks to technology, the $\tilde A$s are uniformly 0. In addition, we know that output will simply grow at rate n + g. With this logarithmic structure that means $\ln Y_t-\ln Y_{t-1}=n+g$ or $\ln Y_{t-1}=\ln Y_t-(n+g)$. Substituting these facts into equation (6) yields

$$(7)\quad \ln Y_t-(n+g)t=Q+\alpha\left[\ln Y_t-(n+g)-(n+g)(t-1)\right]=Q+\alpha\left[\ln Y_t-(n+g)t\right].$$

Further simplification yields

$$(8)\quad \left[\ln Y_t-(n+g)t\right](1-\alpha)=Q,$$

or simply

$$(9)\quad \ln Y_t^{*}=Q/(1-\alpha)+(n+g)t.$$

Equation (9) gives an expression for $\ln Y_t^{*}$, the path that log output would settle down to if there were never any technology shocks.

**(b)** By definition, $\widetilde Y_t\equiv\ln Y_t-\ln Y_t^{*}$, where $\ln Y_t^{*}$ is the path found in part (a). Thus $\widetilde Y_t$ gives us the difference between what log output is in any period and what it would have been in the complete absence of any technology shocks. Substituting for $\ln Y_t^{*}$ from equation (9) yields

$$(10)\quad \widetilde Y_t=\ln Y_t-Q/(1-\alpha)-(n+g)t.$$

Note that equation (10) holds every period and so we can write

$$(11)\quad \widetilde Y_{t-1}=\ln Y_{t-1}-Q/(1-\alpha)-(n+g)(t-1).$$

Multiplying both sides of equation (11) by $\alpha$ and solving for $\alpha\ln Y_{t-1}$ yields

$$(12)\quad \alpha\ln Y_{t-1}=\alpha\widetilde Y_{t-1}+\left[\alpha/(1-\alpha)\right]Q+\alpha(n+g)(t-1).$$

Substituting equation (12) into equation (3) and then substituting the resulting expression into equation (10) yields

$$(13)\quad \widetilde Y_t=\alpha\ln\hat s+\alpha\widetilde Y_{t-1}+\left[\alpha/(1-\alpha)\right]Q+\alpha(n+g)(t-1)+(1-\alpha)\left[\bar A+gt+\tilde A_t+\ln\hat\ell+\bar N+nt\right]-Q/(1-\alpha)-(n+g)t.$$

Simplification yields

$$(14)\quad \widetilde Y_t=\alpha(n+g)t+(1-\alpha)(n+g)t-(n+g)t+\alpha\widetilde Y_{t-1}+(1-\alpha)\tilde A_t,$$

and thus finally

$$(15)\quad \widetilde Y_t=\alpha\widetilde Y_{t-1}+(1-\alpha)\tilde A_t.$$

Equation (15) is identical to equation (5.40) in the text.

## Problem 5.15

**(a)(i)** The equation of motion for capital is given by

$$(1)\quad K_{t+1}=K_t+Y_t-C_t-G_t-\delta K_t,$$

or substituting the production function into equation (1), we have

$$(2)\quad K_{t+1}=K_t+K_t^{\alpha}(A_tL_t)^{1-\alpha}-C_t-G_t-\delta K_t.$$

Using equation (1), $\partial\ln K_{t+1}/\partial\ln K_t$ (holding $A_t$, $L_t$, $C_t$, and $G_t$ fixed) is

$$(3)\quad \frac{\partial\ln K_{t+1}}{\partial\ln K_t}=\frac{\partial K_{t+1}}{\partial K_t}\frac{K_t}{K_{t+1}}=\left[1+\frac{\partial Y_t}{\partial K_t}-\delta\right]\frac{K_t}{K_{t+1}}.$$

Since factors are paid their marginal products, the real interest rate is $r_t=\partial Y_t/\partial K_t-\delta$ and thus

$$(4)\quad \frac{\partial\ln K_{t+1}}{\partial\ln K_t}=(1+r_t)\frac{K_t}{K_{t+1}}.$$

**(a)(ii)** On the balanced growth path without shocks, capital grows at rate n + g, so that $K_{t+1}=e^{n+g}K_t$. In addition, using $r^{*}$ to denote the balanced-growth-path value of the real interest rate, equation (4) can be rewritten as

$$(5)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln K_t}\right|_{\text{bgp}}=(1+r^{*})\frac{K_t}{e^{n+g}K_t}=\frac{1+r^{*}}{e^{n+g}}.$$

**(b)** Using equation (2), $\partial\ln K_{t+1}/\partial\ln A_t$ (holding $K_t$, $C_t$, $G_t$ and $L_t$ fixed) is

$$(6)\quad \frac{\partial\ln K_{t+1}}{\partial\ln A_t}=\frac{\partial K_{t+1}}{\partial A_t}\frac{A_t}{K_{t+1}}=(1-\alpha)K_t^{\alpha}A_t^{-\alpha}L_t^{1-\alpha}\left(\frac{A_t}{K_{t+1}}\right)=\frac{(1-\alpha)K_t^{\alpha}(A_tL_t)^{1-\alpha}}{K_{t+1}}.$$

Using $Y_t=K_t^{\alpha}(A_tL_t)^{1-\alpha}$, equation (6) becomes

$$(7)\quad \frac{\partial\ln K_{t+1}}{\partial\ln A_t}=\frac{(1-\alpha)Y_t}{K_{t+1}}.$$

On the balanced growth path without shocks, $K_{t+1}=e^{n+g}K_t$. Since the production function is Cobb-Douglas, the amount of income going to capital — which is the marginal product of capital multiplied by the amount of capital, $(r^{*}+\delta)K_t$ — is equal to $\alpha Y_t$. Thus $Y_t=(r^{*}+\delta)K_t/\alpha$. Substituting these two facts into equation (7) yields

$$(8)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln A_t}\right|_{\text{bgp}}=\frac{(1-\alpha)(r^{*}+\delta)K_t}{\alpha e^{n+g}K_t}=\frac{(1-\alpha)(r^{*}+\delta)}{\alpha e^{n+g}}.$$

Using equation (2), $\partial\ln K_{t+1}/\partial\ln L_t$ (holding $K_t$, $C_t$, $G_t$ and $A_t$ fixed) is

$$(9)\quad \frac{\partial\ln K_{t+1}}{\partial\ln L_t}=\frac{\partial K_{t+1}}{\partial L_t}\frac{L_t}{K_{t+1}}=(1-\alpha)K_t^{\alpha}A_t^{1-\alpha}L_t^{-\alpha}\left(\frac{L_t}{K_{t+1}}\right)=\frac{(1-\alpha)K_t^{\alpha}(A_tL_t)^{1-\alpha}}{K_{t+1}}.$$

Comparing equation (9) to equation (6), we can see that $\partial\ln K_{t+1}/\partial\ln L_t=\partial\ln K_{t+1}/\partial\ln A_t$. Thus by performing the same manipulations as above, we can write

$$(10)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln L_t}\right|_{\text{bgp}}=\frac{(1-\alpha)(r^{*}+\delta)}{\alpha e^{n+g}}.$$

Using equation (2), $\partial\ln K_{t+1}/\partial\ln G_t$ (holding $K_t$, $C_t$, $L_t$ and $A_t$ fixed) is

$$(11)\quad \frac{\partial\ln K_{t+1}}{\partial\ln G_t}=\frac{\partial K_{t+1}}{\partial G_t}\frac{G_t}{K_{t+1}}=-\frac{G_t}{K_{t+1}}.$$

Multiplying and dividing the right-hand side of equation (11) by $Y_t$ gives us

$$(12)\quad \frac{\partial\ln K_{t+1}}{\partial\ln G_t}=-\frac{Y_t(G_t/Y_t)}{K_{t+1}}.$$

As explained above, on the balanced growth path without shocks, $K_{t+1}=e^{n+g}K_t$ and $Y_t=(r^{*}+\delta)K_t/\alpha$. Substituting these two facts into equation (12) and using $(G^{*}/Y)$ to denote the ratio of G to Y on the balanced growth path yields

$$(13)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln G_t}\right|_{\text{bgp}}=-\frac{(r^{*}+\delta)K_t(G^{*}/Y)}{\alpha e^{n+g}K_t}=-\frac{(r^{*}+\delta)(G^{*}/Y)}{\alpha e^{n+g}}.$$

Using equation (2), $\partial\ln K_{t+1}/\partial\ln C_t$ (holding $K_t$, $G_t$, $L_t$ and $A_t$ fixed) is

$$(14)\quad \frac{\partial\ln K_{t+1}}{\partial\ln C_t}=\frac{\partial K_{t+1}}{\partial C_t}\frac{C_t}{K_{t+1}}=-\frac{C_t}{K_{t+1}}.$$

Using hint (2), we can write this derivative evaluated at the balanced growth path as

$$(15)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln C_t}\right|_{\text{bgp}}=-\frac{\left[Y_t-G^{*}-\delta K_t-(e^{n+g}-1)K_t\right]}{K_{t+1}}.$$

Defining $\lambda_1\equiv(1+r^{*})/e^{n+g}$, $\lambda_2\equiv(1-\alpha)(r^{*}+\delta)/(\alpha e^{n+g})$ and $\lambda_3\equiv-(r^{*}+\delta)(G^{*}/Y)/(\alpha e^{n+g})$, we need to show that $\partial\ln K_{t+1}/\partial\ln C_t$ evaluated at the balanced growth path is equal to $1-\lambda_1-\lambda_2-\lambda_3$. By definition,

$$(16)\quad 1-\lambda_1-\lambda_2-\lambda_3=1-\frac{1+r^{*}}{e^{n+g}}-\frac{(1-\alpha)(r^{*}+\delta)}{\alpha e^{n+g}}+\frac{(r^{*}+\delta)(G^{*}/Y)}{\alpha e^{n+g}},$$

or simply

$$(17)\quad 1-\lambda_1-\lambda_2-\lambda_3=1-\frac{1+r^{*}}{e^{n+g}}+\frac{(r^{*}+\delta)\left[(G^{*}/Y)-(1-\alpha)\right]}{\alpha e^{n+g}}.$$

Note that we can write $(r^{*}+\delta)$ as

$$(18)\quad (r^{*}+\delta)=\partial Y_t/\partial K_t=\alpha K_t^{\alpha-1}(A_tL_t)^{1-\alpha}=\alpha Y_t/K_t.$$

Substituting equation (18) into equation (17) gives us

$$(19)\quad 1-\lambda_1-\lambda_2-\lambda_3=1-\frac{1+r^{*}}{e^{n+g}}+\frac{\alpha Y_t\left[(G^{*}/Y_t)-(1-\alpha)\right]}{\alpha K_te^{n+g}}=1-\frac{1+r^{*}}{e^{n+g}}+\frac{G^{*}-(1-\alpha)Y_t}{e^{n+g}K_t}.$$

Obtaining a common denominator and using the fact that on the balanced growth path without shocks, $K_{t+1}=e^{n+g}K_t$, we have

$$(20)\quad 1-\lambda_1-\lambda_2-\lambda_3=\frac{e^{n+g}K_t-(1+r^{*})K_t+G^{*}-Y_t+\alpha Y_t}{K_{t+1}}.$$

From equation (18), $\alpha Y_t=(r^{*}+\delta)K_t$. Substituting this into equation (20) yields

$$(21)\quad 1-\lambda_1-\lambda_2-\lambda_3=\frac{e^{n+g}K_t-K_t-r^{*}K_t+G^{*}-Y_t+r^{*}K_t+\delta K_t}{K_{t+1}}.$$

Collecting terms yields

$$(22)\quad 1-\lambda_1-\lambda_2-\lambda_3=-\frac{\left[Y_t-G^{*}-\delta K_t-(e^{n+g}-1)K_t\right]}{K_{t+1}}.$$

Comparing equations (15) and (22), we have shown that

$$(23)\quad \left.\frac{\partial\ln K_{t+1}}{\partial\ln C_t}\right|_{\text{bgp}}=1-\lambda_1-\lambda_2-\lambda_3.$$

The log linearization is of the form

$$(24)\quad \widetilde K_{t+1}\cong\left[\left.\frac{\partial\ln K_{t+1}}{\partial\ln K_t}\right|_{\text{bgp}}\right]\widetilde K_t+\left[\left.\frac{\partial\ln K_{t+1}}{\partial\ln A_t}\right|_{\text{bgp}}\right]\widetilde A_t+\left[\left.\frac{\partial\ln K_{t+1}}{\partial\ln L_t}\right|_{\text{bgp}}\right]\widetilde L_t+\left[\left.\frac{\partial\ln K_{t+1}}{\partial\ln G_t}\right|_{\text{bgp}}\right]\widetilde G_t+\left[\left.\frac{\partial\ln K_{t+1}}{\partial\ln C_t}\right|_{\text{bgp}}\right]\widetilde C_t.$$

Using equations (4), (8), (10), (13), and (23) as well as the definitions of $\lambda_1$, $\lambda_2$ and $\lambda_3$ to substitute for the derivatives, we have

$$(25)\quad \widetilde K_{t+1}\cong\lambda_1\widetilde K_t+\lambda_2\left(\widetilde A_t+\widetilde L_t\right)+\lambda_3\widetilde G_t+(1-\lambda_1-\lambda_2-\lambda_3)\widetilde C_t.$$

**(c)** Substituting equation (5.43), $\widetilde C_t\equiv a_{CK}\widetilde K_t+a_{CA}\widetilde A_t+a_{CG}\widetilde G_t$, and equation (5.44), $\widetilde L_t\equiv a_{LK}\widetilde K_t+a_{LA}\widetilde A_t+a_{LG}\widetilde G_t$, into equation (25) yields

$$(26)\quad \widetilde K_{t+1}\cong\lambda_1\widetilde K_t+\lambda_2\widetilde A_t+\lambda_2\left(a_{LK}\widetilde K_t+a_{LA}\widetilde A_t+a_{LG}\widetilde G_t\right)+\lambda_3\widetilde G_t+(1-\lambda_1-\lambda_2-\lambda_3)\left(a_{CK}\widetilde K_t+a_{CA}\widetilde A_t+a_{CG}\widetilde G_t\right).$$

Collecting terms gives us

$$(27)\quad \widetilde K_{t+1}\cong\left[\lambda_1+\lambda_2a_{LK}+(1-\lambda_1-\lambda_2-\lambda_3)a_{CK}\right]\widetilde K_t+\left[\lambda_2+\lambda_2a_{LA}+(1-\lambda_1-\lambda_2-\lambda_3)a_{CA}\right]\widetilde A_t+\left[\lambda_2a_{LG}+\lambda_3+(1-\lambda_1-\lambda_2-\lambda_3)a_{CG}\right]\widetilde G_t.$$

Defining $b_{KK}\equiv\lambda_1+\lambda_2a_{LK}+(1-\lambda_1-\lambda_2-\lambda_3)a_{CK}$, $b_{KA}\equiv\lambda_2(1+a_{LA})+(1-\lambda_1-\lambda_2-\lambda_3)a_{CA}$ and $b_{KG}\equiv\lambda_2a_{LG}+\lambda_3+(1-\lambda_1-\lambda_2-\lambda_3)a_{CG}$, equation (27) can be rewritten as

$$(28)\quad \widetilde K_{t+1}\cong b_{KK}\widetilde K_t+b_{KA}\widetilde A_t+b_{KG}\widetilde G_t.$$

Equation (28) is identical to equation (5.53) in the text.
