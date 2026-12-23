---
title: "Solutions to Chapter 12"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "282-321"
printed_pages: "12-1–12-40"
transcribed: "2026-12-02"
---

# SOLUTIONS TO CHAPTER 12

## Problem 12.1

**(a)** From $m_t-p_t=c-b(E_t[p_{t+1}]-p_t)$, collecting the terms in $p_t$ yields

$$(1)\quad p_t(1+b)=m_t-c+bE_t[p_{t+1}],$$

and so $p_t$ is given by

$$(2)\quad p_t=\left(\frac{b}{1+b}\right)E_t[p_{t+1}]+\left(\frac{1}{1+b}\right)(m_t-c).$$

**(b)** Equation (2) holds in all periods so that we can write $p_{t+1}$ as

$$(3)\quad p_{t+1}=\left(\frac{b}{1+b}\right)E_{t+1}[p_{t+2}]+\left(\frac{1}{1+b}\right)(m_{t+1}-c).$$

Taking the expected value, as of time $t$, of both sides of equation (3) yields

$$(4)\quad E_t[p_{t+1}]=\left(\frac{b}{1+b}\right)E_t[p_{t+2}]+\left(\frac{1}{1+b}\right)(E_t[m_{t+1}]-c),$$

where we have used the law of iterated projections, which states that $E_t\left[E_{t+1}[p_{t+2}]\right]=E_t[p_{t+2}]$. If this did not hold, individuals would be expecting to revise their estimate of $p_{t+2}$ either up or down, which would imply that their original estimate was not rational.

**(c)** Substituting equation (4) into equation (2) yields

$$(5)\quad p_t=\left(\frac{b}{1+b}\right)^{2}E_t[p_{t+2}]+\left(\frac{1}{1+b}\right)\left[(m_t-c)+\left(\frac{b}{1+b}\right)(E_t[m_{t+1}]-c)\right].$$

Again using the fact that equation (2) holds in all periods, we can write $p_{t+2}$ as

$$(6)\quad p_{t+2}=\left(\frac{b}{1+b}\right)E_{t+2}[p_{t+3}]+\left(\frac{1}{1+b}\right)(m_{t+2}-c).$$

Taking the expected value, as of time $t$, of both sides of equation (6) gives us

$$(7)\quad E_t[p_{t+2}]=\left(\frac{b}{1+b}\right)E_t[p_{t+3}]+\left(\frac{1}{1+b}\right)(E_t[m_{t+2}]-c),$$

where we have again used the law of iterated projections so that $E_t\left[E_{t+2}[p_{t+3}]\right]=E_t[p_{t+3}]$. Substituting equation (7) into equation (5) leaves us with

$$(8)\quad p_t=\left(\frac{b}{1+b}\right)^{3}E_t[p_{t+3}]+\left(\frac{1}{1+b}\right)\left[(m_t-c)+\left(\frac{b}{1+b}\right)(E_t[m_{t+1}]-c)+\left(\frac{b}{1+b}\right)^{2}(E_t[m_{t+2}]-c)\right].$$

The pattern should now be clear. We can write $p_t$ as the following infinite sum:

$$(9)\quad p_t=\left(\frac{1}{1+b}\right)\left[(m_t-c)+\left(\frac{b}{1+b}\right)(E_t[m_{t+1}]-c)+\left(\frac{b}{1+b}\right)^{2}(E_t[m_{t+2}]-c)+\left(\frac{b}{1+b}\right)^{3}(E_t[m_{t+3}]-c)+\ldots\right].$$

**(d)** With output and the real interest rate constant, the price level must adjust to clear the money market. If $m_{t+i}$ is higher, $p_{t+i}$ will need to be higher to clear the money market. Thus if individuals expect, in period $m_{t+i-1}$, that $m_{t+i}$ will be higher they will also expect $p_{t+i}$ to be higher. Thus in period $t+i-1$, expected inflation will be higher. This reduces real money demand in period $t+i-1$. For a given value of $m_{t+i-1}$, this means that $p_{t+i-1}$ will need to rise to clear the money market. Now go back one more period. Suppose that individuals expect, in period $t+i-2$, that $m_{t+i}$ will be higher. Then they expect, through the reasoning above, that $p_{t+i-1}$ will be higher. Thus expected inflation in $t+i-2$ will be higher, real money demand will be lower and thus $p_{t+i-2}$ will be need to be higher to clear the money market.

Reasoning backward, as soon as people expect the nominal money supply to rise in some future period, the price level will rise in the current period.

**(e)** Equation (9) can be written using summation notation as

$$(10)\quad p_t=\frac{1}{1+b}\sum_{i=0}^{\infty}\left(\frac{b}{1+b}\right)^{i}(E_t[m_{t+i}]-c).$$

Substituting the assumption that $E_t[m_{t+i}]=m_t+gi$ into equation (10) yields

$$(11)\quad p_t=\frac{1}{1+b}\sum_{i=0}^{\infty}\left(\frac{b}{1+b}\right)^{i}(m_t+gi-c)=\frac{1}{1+b}\left[(m_t-c)\sum_{i=0}^{\infty}\left(\frac{b}{1+b}\right)^{i}+g\sum_{i=0}^{\infty}i\left(\frac{b}{1+b}\right)^{i}\right].$$

Now we can use the facts that

$$(12)\quad \sum_{i=0}^{\infty}\left(\frac{b}{1+b}\right)^{i}=1+\left(\frac{b}{1+b}\right)+\left(\frac{b}{1+b}\right)^{2}+\ldots=\frac{1}{1-[b/(1+b)]}=1+b,$$

and

$$(13)\quad \sum_{i=0}^{\infty}i\left(\frac{b}{1+b}\right)^{i}=\frac{b/(1+b)}{\left\{1-[b/(1+b)]\right\}^{2}}=\frac{b/(1+b)}{1/(1+b)^{2}}=b(1+b).$$

Equation (13) uses the result that

$$(14)\quad \sum_{i=0}^{\infty}ix^{i}=\frac{x}{(1-x)^{2}}.$$

A (not entirely rigorous) way to see why (14) and thus (13) hold is to note that with $x<1$, we have

$$(15)\quad 1+x+x^{2}+x^{3}+\ldots=\frac{1}{1-x}.$$

Differentiating both sides of equation (15) with respect to $x$ (which means differentiating term by term on the left-hand side) gives us

$$(16)\quad 1+2x+3x^{2}+\ldots=\frac{1}{(1-x)^{2}}.$$

Multiplying both sides of equation (16) by $x$ yields

$$(17)\quad x+2x^{2}+3x^{3}+\ldots=\frac{x}{(1-x)^{2}}.$$

Note that (17) and (14) are equivalent; the left-hand side of equation (14) is simply the left-hand side of (17) written in summation notation.

Substituting equations (12) and (13) into equation (11) yields

$$(18)\quad p_t=\frac{1}{1+b}\left[(m_t-c)(1+b)+gb(1+b)\right].$$

Thus the price level is given by

$$(19)\quad p_t=(m_t-c)+bg.$$

To see how the price level changes when money growth changes, use equation (19) to take the derivative of $p_t$ with respect to $g$:

$$(20)\quad \frac{\partial p_t}{\partial g}=b>0.$$

Thus a rise in money growth, even without a rise in the level of the current period's money supply, causes an upward jump in the current price level.

## Problem 12.2

**(a)** Substituting the normalized, flexible-price level of output, $y_0=0$, into the IS equation, $y_0=c-ar_0$, gives us $0=c-ar_0$. Solving for the real interest rate in period 0 yields

$$(1)\quad r_0=c/a.$$

Since the nominal money stock is expected to be constant, the price level is expected to be constant and thus expected inflation from period 0 to period 1 is

$$(2)\quad E_0[p_1]-p_0=0.$$

The nominal interest rate in period 0, $i_0=r_0+[E_0[p_1]-p_0]$, is simply equal to the real interest rate:

$$(3)\quad i_0=c/a.$$

Finally, substituting the assumptions that $m_0=0$ and $y_0=0$ as well as equation (3) into the condition for equilibrium in the money market, $m_0-p_0=b+hy_0-ki_0$, yields $-p_0=b-(ck/a)$ or simply

$$(4)\quad p_0=(ck/a)-b.$$

**(b)** In period 2, the economy is once again at the flexible-price equilibrium level of output, which is 0. Substituting this fact into the IS equation allows us to solve for the real interest rate in period 2:

$$(5)\quad r_2=c/a.$$

Since expected inflation from period 2 to period 3 is equal to $g$ -- the price level is expected to rise by the same amount as the nominal money supply each period -- the nominal interest rate in period 2 is given by

$$(6)\quad i_2=(c/a)+g.$$

Since $m$ was equal to 0 in period 0 and then increases by $g$ in each following period, the nominal money supply in period 2 is $m_2=2g$. Substituting this fact as well as $y_2=0$ and $i_2=(c/a)+g$ into the condition for equilibrium in the money market leaves us with

$$(7)\quad 2g-p_2=b-(ck/a)-kg.$$

Solving for $p_2$ gives us

$$(8)\quad p_2=-b+(ck/a)+(2+k)g.$$

**(c)** The price level is completely unresponsive to unanticipated monetary shocks for one period. Thus the price level in period 1 does not change from its period 0 value and hence

$$(9)\quad p_1=(ck/a)-b.$$

The expectation of inflation from period 1 to period 2, $E_1[p_2]-p_1$, is therefore

$$(10)\quad E_1[p_2]-p_1=-b+(ck/a)+(2+k)g-(ck/a)+b=(2+k)g,$$

where we have used equations (8) and (9) to substitute for $p_2$ and $p_1$.

Now substitute the IS equation, $y_1=c-ar_1$, into the money-market-equilibrium condition, $m_1-p_1=b+hy_1-ki_1$, to obtain

$$(11)\quad m_1-p_1=b+hc-ahr_1-ki_1.$$

By assumption, the nominal money supply in period 1 is $g$. In addition, $i_1=r_1+[E_1[p_2]-p_1]$, which, using equation (10), is equivalent to $i_1=r_1+(2+k)g$. Substituting these facts as well as equation (9) for the price level into equation (11) gives us

$$(12)\quad g-(ck/a)+b=b+hc-ahr_1-kr_1-(2+k)kg.$$

Simplifying and collecting the terms in $r_1$ yields

$$(13)\quad r_1[ah+k]=hc+(ck/a)-g-(2+k)kg.$$

Thus the real interest rate in period 1 is given by

$$(14)\quad r_1=\frac{hc+(ck/a)-g-(2+k)kg}{ah+k}.$$

Finally, substituting equations (10) and (14) into $i_1=r_1+[E_1[p_2]-p_1]$ gives us

$$(15)\quad i_1=\frac{hc+(ck/a)-g-(2+k)kg}{ah+k}+(2+k)g=\frac{hc+(ck/a)-g-(2+k)kg+(2+k)ahg+(2+k)kg}{ah+k}.$$

Thus the nominal interest rate in period 1 is given by

$$(16)\quad i_1=\frac{hc+(ck/a)-g+(2+k)ahg}{ah+k}.$$

**(d)** Using equations (16) and (3), the change in the nominal interest rate from period 0 to period 1 is

$$(17)\quad i_1-i_0=\frac{hc+(ck/a)-g+(2+k)ahg}{ah+k}-(c/a)=\frac{hc+(ck/a)-g+(2+k)ahg-hc-(ck/a)}{ah+k}.$$

Simplifying yields

$$(18)\quad i_1-i_0=\frac{(2+k)ahg-g}{ah+k}.$$

We can determine the condition required of the parameters for the nominal interest rate to fall from period 0 to period 1; that is, for $i_1-i_0<0$. From equation (18), this condition is

$$(19)\quad \frac{g\left[(2+k)ah-1\right]}{ah+k}<0,$$

or simply

$$(20)\quad (2+k)ah<1.$$

The smaller is $a$ (the elasticity of output with respect to changes in the real interest rate), the smaller is $h$ (the income elasticity of real money demand) and the smaller is $k$ (the interest semi-elasticity of real money demand), the more likely it is for the condition in (20) to be satisfied and thus the more likely it is for the nominal interest rate to fall in response to the monetary expansion.

For the nominal interest rate, $i=r+\pi^{e}$, to fall, we need the liquidity effect to outweigh the expected inflation effect. That is, we need the real interest rate to fall by more than expected inflation rises. With the price level fixed by assumption in period 1, $y$ and $i$ must adjust to ensure money market equilibrium. If $k$ is small, changes in $i$ will not affect real money demand very much. We need $y$ to rise to increase real money demand and get it equal to the new higher real money stock. If $h$ is small, we need $y$ to rise a lot to accomplish this. If $y$ is to rise a lot, we need -- from the IS equation -- the real interest rate to fall a lot. If furthermore, $a$ is small, we need $r$ to fall a lot just to generate an increase in output. Thus small values of $k$, $h$, and $a$ all work to make the drop in $r$ larger and thus make it more likely that $i$ will fall.

## Problem 12.3

**(a)** Any shock to the nominal money supply in period $t+1$ is fully reflected in the price level by period $t+2$. That is, the only reason the price level will change from period $t+1$ to period $t+2$ is if there is a non-zero realization of $u$ in period $t+1$. From the law of iterated projections, we have

$$(1)\quad E_t\left[E_{t+1}[p_{t+2}]-p_{t+1}\right]=E_t\left[p_{t+2}-p_{t+1}\right].$$

Since the expected value, as of period $t$, of $u_{t+1}$ is zero, the price level is not expected to change from period $t+1$ to period $t+2$. Thus

$$(2)\quad E_t\left[E_{t+1}[p_{t+2}]-p_{t+1}\right]=0.$$

Since the condition for money market equilibrium must hold each period, we can write

$$(3)\quad m_{t+1}-p_{t+1}=b+hy_{t+1}-kr_{t+1}-k(E_{t+1}[p_{t+2}]-p_{t+1}),$$

where we have substituted in for $i_{t+1}=r_{t+1}+(E_{t+1}[p_{t+2}]-p_{t+1})$. Taking the expected value of both sides of equation (3) yields

$$(4)\quad E_t[m_{t+1}]-E_t[p_{t+1}]=b+hy^{n}-kr^{n},$$

where we have used the result from equation (2) that $E_t\left[E_{t+1}[p_{t+2}]-p_{t+1}\right]=0$. In addition, since $y_{t+1}$ and $r_{t+1}$ will only depend on the $u_{t+1}$ shock, which is expected to be zero, they are expected to be equal to their average values.

**(b)** Rearranging equation (4), we have

$$(5)\quad E_t[p_{t+1}]=E_t[m_{t+1}]-b-hy^{n}+kr^{n}.$$

Since $m_{t+1}=m_t+u_{t+1}$, $E_t[m_{t+1}]=m_t$. Using this fact and subtracting $p_t$ from both sides of equation (5) yields

$$(6)\quad E_t[p_{t+1}]-p_t=(m_t-p_t)-b-hy^{n}+kr^{n}.$$

As explained in part (a), expected inflation is equal to $u_t$ and thus we can write

$$(7)\quad u_t=(m_t-p_t)-b-hy^{n}+kr^{n}.$$

Substituting $m_t=m_{t-1}+u_t$ into equation (7) and rearranging to solve for $p_t$ yields

$$(8)\quad p_t=m_{t-1}-b-hy^{n}+kr^{n}.$$

The next step is to solve for output in period $t$. Rearranging the condition for money market equilibrium to solve for $i_t$ yields

$$(9)\quad i_t=[b+hy_t-(m_t-p_t)]/k.$$

From equation (7), we have

$$(10)\quad (m_t-p_t)=u_t+b+hy^{n}-kr^{n}.$$

Substituting equation (10) into equation (9) gives us

$$(11)\quad i_t=\frac{b+hy_t-u_t-b-hy^{n}+kr^{n}}{k}=\frac{h(y_t-y^{n})+kr^{n}-u_t}{k}.$$

Substituting equation (11) for $i_t$ and using the fact that $\pi_t^{e}=u_t$, the IS equation becomes

$$(12)\quad y_t=c-a\left[\frac{h(y_t-y^{n})+kr^{n}-u_t}{k}\right]+au_t.$$

Collecting the terms in $y_t$, we have

$$(13)\quad \left[\frac{k+ah}{k}\right]y_t=c+\frac{ahy^{n}-akr^{n}+au_t}{k}+au_t,$$

which implies

$$(14)\quad y_t=\frac{kc+ahy^{n}-akr^{n}+au_t+kau_t}{k+ah},$$

and thus output in period $t$ is given by

$$(15)\quad y_t=\frac{kc+a\left[hy^{n}-kr^{n}+(1+k)u_t\right]}{k+ah}.$$

To determine the real interest rate, rearrange the IS equation to obtain

$$(16)\quad r_t=(c/a)-(y_t/a).$$

Substituting equation (15) into equation (16) yields

$$(17)\quad r_t=\frac{c}{a}-\frac{kc+a\left[hy^{n}-kr^{n}+(1+k)u_t\right]}{a(k+ah)},$$

which implies

$$(18)\quad r_t=\frac{ck+cah-kc-a\left[hy^{n}-kr^{n}+(1+k)u_t\right]}{a(k+ah)}=\frac{ch-\left[hy^{n}-kr^{n}+(1+k)u_t\right]}{k+ah}.$$

Thus the real interest rate in period $t$ is

$$(19)\quad r_t=\frac{h(c-y^{n})+kr^{n}-(1+k)u_t}{k+ah}.$$

The nominal interest rate is $i_t=r_t+\pi_t^{e}$, where $\pi_t^{e}=u_t$:

$$(20)\quad i_t=r_t+u_t.$$

Substituting equation (19) into equation (20) gives us

$$(21)\quad i_t=\frac{h(c-y^{n})+kr^{n}-(1+k)u_t+(k+ah)u_t}{k+ah}=\frac{h(c-y^{n})+kr^{n}+(ah-1)u_t}{k+ah}.$$

**(c)** From equation (21), with $\pi_t^{e}=u_t$, we have

$$(22)\quad i_t=\frac{h(c-y^{n})+kr^{n}}{k+ah}+\frac{ah-1}{k+ah}\pi_t^{e}.$$

From equation (22), we can see that changes in expected inflation are not reflected one-for-one in the nominal rate. This is because prices are completely unresponsive to the monetary disturbance for one period. This means that, in general, output and the nominal interest rate will adjust to clear the money market. For output to change, the real interest rate must change and therefore, in general, the nominal interest rate will not move one-for-one with inflation.

## Problem 12.4

**(a)** Under rational expectations,

$$(1)\quad \pi_{t+1}=E_t[\pi_{t+1}]+\varepsilon_{t+1},$$

where $\varepsilon_{t+1}$ is a disturbance that is uncorrelated with anything known at $t$. Now consider the regression:

$$(2)\quad i_t=a+b\pi_{t+1}+e_t.$$

Using the hint in the question, the OLS estimator of $b$ is given by

$$(3)\quad \hat{b}=\frac{\mathrm{cov}(i_t,\pi_{t+1})}{\mathrm{var}(\pi_{t+1})}.$$

Using $i_t=r_t+E_t[\pi_{t+1}]$ and equation (1), we can write the covariance in the numerator as

$$(4)\quad \mathrm{cov}(i_t,\pi_{t+1})=\mathrm{cov}(r_t+E_t[\pi_{t+1}],E_t[\pi_{t+1}]+\varepsilon_{t+1}).$$

Since $r_t$ and $E_t[\pi_{t+1}]$ are uncorrelated and $\varepsilon_{t+1}$ is uncorrelated with anything known at $t$, this implies

$$(5)\quad \mathrm{cov}(i_t,\pi_{t+1})=\mathrm{var}(E_t[\pi_{t+1}]).$$

Again using equation (1), the variance in the denominator of equation (3) can be written as

$$(6)\quad \mathrm{var}(\pi_{t+1})=\mathrm{var}(E_t[\pi_{t+1}]+\varepsilon_{t+1})=\mathrm{var}(E_t[\pi_{t+1}])+\mathrm{var}(\varepsilon_{t+1}),$$

where we have used the fact that $\mathrm{cov}(E_t[\pi_{t+1}],\varepsilon_{t+1})=0$. Substituting equations (5) and (6) into equation (3) allows us to write the OLS estimator as

$$(7)\quad \hat{b}=\frac{\mathrm{var}(E_t[\pi_{t+1}])}{\mathrm{var}(E_t[\pi_{t+1}])+\mathrm{var}(\varepsilon_{t+1})}<1.$$

The hypothesis that the real interest rate is constant, so that changes in expected inflation cause one-for-one movements in the nominal interest rate, only predicts that the coefficient on $\pi_{t+1}$ should be positive and less than one, not that it will take on any specific value.

**(b)** Now consider a regression of the form

$$(8)\quad \pi_{t+1}=a'+b'i_t+e_t'.$$

The OLS estimator of $b'$ is of the form

$$(9)\quad \hat{b}'=\frac{\mathrm{cov}(i_t,\pi_{t+1})}{\mathrm{var}(i_t)}.$$

The covariance in the numerator of equation (9) is still given by equation (5). Since $i_t=r_t+E_t[\pi_{t+1}]$, we can write the denominator of equation (9) as

$$(10)\quad \mathrm{var}(i_t)=\mathrm{var}(r)+\mathrm{var}(E_t[\pi_{t+1}]),$$

where we have used the fact that $\mathrm{cov}(r,E_t[\pi_{t+1}])=0$. Substituting equations (5) and (10) into equation (9) gives us the following OLS estimator:

$$(11)\quad \hat{b}'=\frac{\mathrm{var}(E_t[\pi_{t+1}])}{\mathrm{var}(r)+\mathrm{var}(E_t[\pi_{t+1}])}.$$

The hypothesis that the real interest rate is constant, so that $\mathrm{var}(r)=0$, predicts a coefficient of one on $i_t$.

**(c)** Consider the following regression:

$$(12)\quad i_t=a+b_0\pi_t+b_1\pi_{t-1}+\ldots+b_n\pi_{t-n}+\varepsilon_t.$$

So, for example, the coefficient $b_0$ represents the direct impact on $i_t$ of a change in $\pi_t$, holding the other $\pi$'s constant.

Now suppose that the behavior of actual inflation is given by

$$(13)\quad \pi_t=\rho\pi_{t-1}+e_t.$$

If $i_t=r+E_t[\pi_{t+1}]$, with $r$ constant, changes in expected inflation should cause one-for-one movements in $i_t$. Thus since $\pi_{t+1}=\rho\pi_t+e_{t+1}$, a change in $\pi_t$ of $\Delta\pi_t$ will cause $E_t[\pi_{t+1}]$, and thus $i_t$, to change by $\rho\Delta\pi_t$. So we would expect $b_0=\rho$ in the above regression.

But now, controlling for $\pi_t$, the other variables -- $\pi_{t-1}$, $\ldots$, $\pi_{t-n}$ -- provide no new information about $\pi_{t+1}$. Any effect that $\pi_{t-1}$, say, has on $\pi_{t+1}$ is already captured indirectly by $\pi_{t-1}$'s impact on $\pi_t$. Thus we would expect $b_1=\ldots=b_n=0$ in the above regression. Thus the claim is incorrect since we would have $b_0+b_1+\ldots+b_n=\rho$, not $b_0+b_1+\ldots+b_n=1$.

## Problem 12.5

**(a)** We have $\pi_t=p_t-p_{t-1}$ and $\pi_t^{e}=p_t^{e}-p_{t-1}$. Thus $\pi_t-\pi_t^{e}=(p_t-p_{t-1})-(p_t^{e}-p_{t-1})=p_t-p_t^{e}$. We can therefore write the Lucas supply function as

$$(1)\quad y_t=y^{n}+b(p_t-p_t^{e}).$$

Setting aggregate supply equal to aggregate demand (which is given by $y_t=m_t-p_t$) gives us

$$(2)\quad m_t-p_t=y^{n}+b(p_t-p_t^{e}).$$

Solving equation (2) for $p_t$ yields

$$(3)\quad p_t=\frac{1}{1+b}m_t+\frac{b}{1+b}p_t^{e}-\frac{1}{1+b}y^{n}.$$

With rational expectations, the expected value of both sides of equation (3) must be equal. Hence

$$(4)\quad p_t^{e}=\frac{1}{1+b}(m_{t-1}+a)+\frac{b}{1+b}p_t^{e}-\frac{1}{1+b}y^{n},$$

where we have used the fact that the expected value of $m_t=m_{t-1}+a+\varepsilon_t$ is equal to $m_{t-1}+a$ since $\varepsilon$ is white noise. Subtracting equation (4) from equation (3) yields

$$(5)\quad p_t-p_t^{e}=\frac{1}{1+b}m_t-\frac{1}{1+b}(m_{t-1}+a)=\frac{1}{1+b}(m_t-m_{t-1}-a).$$

Substituting equation (5) into equation (1) gives us

$$(6)\quad y_t=y^{n}+\frac{b}{1+b}(m_t-m_{t-1}-a).$$

**(b)** From equation (6), we can see that we also need to know $a$, as well as $m_t$ and $m_{t-1}$, in order to determine the current level of output. Intuitively, equation (6) says that only unexpected money affects output since the difference between $m_t$ and $(m_{t-1}+a)$ is the random shock, $\varepsilon_t$. However, if we don't know $a$, we cannot determine how much of the change in the nominal money stock from period $t-1$ to period $t$ was due to $a$ (and thus was expected) and how much was due to $\varepsilon$ (and thus was unexpected).

**(c)** Again, it must be true that with rational expectations, the expected value of both sides of equation (3) must be equal. However, the expected value of $m_t$ is now $m_{t-1}+\rho(0)+(1-\rho)a=m_{t-1}+(1-\rho)a$ since private agents believe that the probability that $a=0$ is $\rho$. Thus

$$(7)\quad p_t^{e}=\frac{1}{1+b}\left[m_{t-1}+(1-\rho)a\right]+\frac{b}{1+b}p_t^{e}-\frac{1}{1+b}y^{n}.$$

Subtracting equation (7) from equation (3) yields

$$(8)\quad p_t-p_t^{e}=\frac{1}{1+b}\left[m_t-m_{t-1}-(1-\rho)a\right].$$

Substituting equation (8) into equation (1) gives us

$$(9)\quad y_t=y^{n}+\frac{b}{1+b}\left[m_t-m_{t-1}-(1-\rho)a\right].$$

**(d)** Equation (6) holds in any period in which there is no regime shift. Thus if there is no regime shift in period $t-1$, we can write

$$(10)\quad y_{t-1}=y^{n}+\frac{b}{1+b}(m_{t-1}-m_{t-2}-a).$$

Subtracting equation (10) from equation (6) yields

$$(11)\quad y_t-y_{t-1}=\frac{b}{1+b}\left[(m_t-m_{t-1})-(m_{t-1}-m_{t-2})\right].$$

Defining $\Delta y_t\equiv y_t-y_{t-1}$ and $\Delta m_t\equiv m_t-m_{t-1}$, we have

$$(12)\quad \Delta y_t=\frac{b}{1+b}\left[\Delta m_t-\Delta m_{t-1}\right].$$

Equation (12) states that in the absence of regime shifts, output growth is determined by the change in money growth.

If there is a regime shift in period $t$, equation (9) holds. Subtracting equation (10) from equation (9) yields

$$(13)\quad y_t-y_{t-1}=\frac{b}{1+b}\left[(m_t-m_{t-1})-(m_{t-1}-m_{t-2})\right]+\frac{b}{1+b}\left[a-(1-\rho)a\right],$$

or simply

$$(14)\quad \Delta y_t=\frac{\rho ab}{1+b}+\frac{b}{1+b}\left[\Delta m_t-\Delta m_{t-1}\right].$$

Under the null hypothesis of no credibility of the announcement of the regime shift, $\rho=0$, the first term on the right-hand side of equation (14) is equal to zero. Thus if the announcement is not believed, equations (14) and (12) are identical. Thus we can run a regression of $\Delta y_t$ on $[\Delta m_t-\Delta m_{t-1}]$ and a dummy variable that equals one in the period of a regime shift. The coefficient on that dummy variable will reflect the amount of credibility of the policymaker's announcement. In fact, since we will have an estimate of $b/(1+b)$ and can determine $a$ (the average change in the money stock before the regime shift), we can calculate an estimate of $\rho$ from the coefficient on the dummy variable.

## Problem 12.6

**(a) (i)** The one-period nominal interest rate is given by $i_t^{1}=E_t[\pi_{t+1}]$ since the real interest rate is assumed constant at zero. Since $\pi_{t+1}=\Delta m_{t+1}$, we have

$$(1)\quad i_t^{1}=E_t[\Delta m_{t+1}].$$

Since money growth is given by

$$(2)\quad \Delta m_t=k\Delta m_{t-1}+\varepsilon_t,$$

and since equation (2) holds in all periods, we can write

$$(3)\quad \Delta m_{t+1}=k\Delta m_t+\varepsilon_{t+1}.$$

Substituting equation (3) into equation (1), we have

$$(4)\quad i_t^{1}=E_t\left[k\Delta m_t+\varepsilon_{t+1}\right]=k\Delta m_t,$$

where we have used the fact that $\Delta m_t$ is known as of time $t$ and $E_t[\varepsilon_{t+1}]=0$.

**(a) (ii)** The expectation, as of time $t$, of the nominal interest rate from period $t+1$ to $t+2$ is

$$(5)\quad E_t\left[i_{t+1}^{1}\right]=E_t\left[\pi_{t+2}\right]=E_t\left[\Delta m_{t+2}\right].$$

Since equation (2) holds every period, we can write

$$(6)\quad \Delta m_{t+2}=k\Delta m_{t+1}+\varepsilon_{t+2}.$$

Substituting equation (3) into equation (6) gives us $\Delta m_{t+2}$ as a function of $\Delta m_t$:

$$(7)\quad \Delta m_{t+2}=k^{2}\Delta m_t+k\varepsilon_{t+1}+\varepsilon_{t+2}.$$

Substituting equation (7) into equation (5) gives us

$$(8)\quad E_t\left[i_{t+1}^{1}\right]=E_t\left[k^{2}\Delta m_t+k\varepsilon_{t+1}+\varepsilon_{t+2}\right]=k^{2}\Delta m_t,$$

where we have used the fact that $\Delta m_t$ is known at $t$ and the $\varepsilon$'s are mean-zero disturbances.

**(a) (iii)** Under the rational-expectations theory of the term structure, the two-period interest rate is

$$(9)\quad i_t^{2}=\left(i^{1}+E_t\left[i_{t+1}^{1}\right]\right)/2.$$

Substituting equation (8) into equation (9), we have

$$(10)\quad i_t^{2}=\left(i_t^{1}+k^{2}\Delta m_t\right)/2.$$

From equation (4), $k\Delta m_t=i_t^{1}$ and so equation (10) can be rewritten as

$$(11)\quad i_t^{2}=\left(i_t^{1}+ki_t^{1}\right)/2=i_t^{1}(1+k)/2.$$

**(a) (iv)** From equation (11), a rise in $k$ will increase the two-period interest rate, $i_t^{2}$, for any given one-period rate. For a given level of inflation in period $t$, expected inflation for period $t+1$ will now be higher. Thus for a given one-period interest rate in $t$, the one-period rate in $t+1$ is expected to be higher. Therefore $i_t^{2}$, which is the average of the one-period rate in $t$ and the expected one-period rate in $t+1$, will now be higher for a given $i_t^{1}$.

Note that as $k$ goes to one, so that money growth and thus inflation approach a random walk, the two-period interest rate becomes equal to the one-period interest rate. That is because with inflation a random walk, next period's inflation (and thus next period's one-period nominal rate) is expected to be equal to this period's inflation (and thus this period's one-period nominal rate).

**(b) (i)** Equation (4) holds in all periods and thus the actual one-period interest rate in $t+1$ is

$$(12)\quad i_{t+1}^{1}=k\Delta m_{t+1}.$$

Substituting equation (3) into equation (12) yields

$$(13)\quad i_{t+1}^{1}=k^{2}\Delta m_t+k\varepsilon_{t+1}.$$

Thus

$$(14)\quad i_{t+1}^{1}-i_t^{1}=k^{2}\Delta m_t+k\varepsilon_{t+1}-k\Delta m_t=k(k-1)\Delta m_t+k\varepsilon_{t+1}.$$

From equation (11), we can write

$$(15)\quad i_t^{2}-i_t^{1}=\left[i_t^{1}(1+k)/2\right]-i_t^{1}=\left[i_t^{1}(1+k-2)/2\right],$$

or substituting in for $i_t^{1}=k\Delta m_t$, we have

$$(16)\quad i_t^{2}-i_t^{1}=\frac{k(k-1)\Delta m_t}{2}.$$

Using the hint in the question, the OLS estimator of $b$ in the following regression:

$$(17)\quad i_{t+1}^{1}-i_t^{1}=a+b\left[i_t^{2}-i_t^{1}\right]+e_{t+1},$$

is given by

$$(18)\quad \hat{b}=\frac{\mathrm{cov}\left[\left(i_{t+1}^{1}-i_t^{1}\right),\left(i_t^{2}-i_t^{1}\right)\right]}{\mathrm{var}\left(i_t^{2}-i_t^{1}\right)}.$$

Using equations (14) and (16), the covariance in the numerator of (18) can be written as

$$(19)\quad \mathrm{cov}\left[\left(i_{t+1}^{1}-i_t^{1}\right),\left(i_t^{2}-i_t^{1}\right)\right]=\mathrm{cov}\left[k(k-1)\Delta m_t+k\varepsilon_{t+1},\frac{k(k-1)\Delta m_t}{2}\right].$$

Since $\varepsilon$ is white noise and $\mathrm{var}(\Delta m_t)=\sigma_{\varepsilon}^{2}$, we have

$$(20)\quad \mathrm{cov}\left[\left(i_{t+1}^{1}-i_t^{1}\right),\left(i_t^{2}-i_t^{1}\right)\right]=\frac{k^{2}(k-1)^{2}}{2}\sigma_{\varepsilon}^{2}.$$

Using equation (16), the variance in the denominator of equation (18) can be written as

$$(21)\quad \mathrm{var}\left(i_t^{2}-i_t^{1}\right)=\frac{k^{2}(k-1)^{2}}{4}\sigma_{\varepsilon}^{2}.$$

Substituting equations (20) and (21) into equation (18) gives us

$$(22)\quad \hat{b}=\frac{\frac{k^{2}(k-1)^{2}}{2}\sigma_{\varepsilon}^{2}}{\frac{k^{2}(k-1)^{2}}{4}\sigma_{\varepsilon}^{2}}=2.$$

**(b) (ii)** With the time-varying term premium, equation (16) becomes

$$(23)\quad i_t^{2}-i_t^{1}=\frac{k(k-1)\Delta m_t}{2}+\theta_t.$$

Using equations (14) and (23), the covariance in the numerator of equation (18) is now given by

$$(24)\quad \mathrm{cov}\left[\left(i_{t+1}^{1}-i_t^{1}\right),\left(i_t^{2}-i_t^{1}\right)\right]=\mathrm{cov}\left[k(k-1)\Delta m_t+k\varepsilon_{t+1},\frac{k(k-1)\Delta m_t}{2}+\theta_t\right].$$

Since $\varepsilon$ and $\theta$ are white noise, this is simply

$$(25)\quad \mathrm{cov}\left[\left(i_{t+1}^{1}-i_t^{1}\right),\left(i_t^{2}-i_t^{1}\right)\right]=\frac{k^{2}(k-1)^{2}}{2}\sigma_{\varepsilon}^{2}.$$

This covariance is the same as it was without the time-varying term premium. The variance of $\left(i_t^{2}-i_t^{1}\right)$ will change, however. It is now given by

$$(26)\quad \mathrm{var}\left(i_t^{2}-i_t^{1}\right)=\frac{k^{2}(k-1)^{2}}{4}\sigma_{\varepsilon}^{2}+\sigma_{\theta}^{2},$$

where we have used the fact that the covariance between $\varepsilon$ and $\theta$ is zero.

Substituting equations (25) and (26) into equation (18) gives us

$$(27)\quad \hat{b}=\frac{\frac{k^{2}(k-1)^{2}}{2}\sigma_{\varepsilon}^{2}}{\left(\frac{k^{2}(k-1)^{2}}{4}\sigma_{\varepsilon}^{2}\right)+\sigma_{\theta}^{2}}=\frac{2}{1+\left(\frac{4\sigma_{\theta}^{2}}{k^{2}(k-1)^{2}}\right)}.$$

**(b) (iii)** Since $k^{2}(k-1)^{2}$ reaches a maximum at $k=1/2$, the OLS estimator is highest when $k=1/2$. For $k>1/2$, an increase in $k$ (more persistent money growth and inflation), reduces the value of the OLS estimator. As $k$ approaches one, so that money growth, inflation and thus the one-period nominal interest rate all approach random walks, the OLS estimator goes to zero.

## Problem 12.7

The new aggregate supply equation can be written as

$$(1)\quad \pi_t=\pi_{t-1}+\alpha\tilde{y}_{t-1}+\varepsilon_t^{\pi}.$$

Since the change to the model described in the problem affects just the AS equation, we must only consider how the change affects $E[\pi^{2}]$. Substituting equation (12.23), $\tilde{y}_t=-q\pi_t+\varepsilon_t^{\mathrm{IS}}-\varepsilon_t^{Y}$, into our new AS equation lagged forward one period yields

$$(2)\quad \pi_{t+1}=(1-\alpha q)\pi_t+\alpha\varepsilon_t^{\mathrm{IS}}-\alpha\varepsilon_t^{Y}+\varepsilon_{t+1}^{\pi}.$$

Next, we want to take the expectation of the square of (1). Since $\varepsilon_t^{\mathrm{IS}}$, $\varepsilon_t^{Y}$, and $\varepsilon_{t+1}^{\pi}$ are all uncorrelated with each other and with $\pi_t$ and have a mean of zero, all their cross terms become zero. Therefore,

$$(3)\quad E\left[\pi_{t+1}^{2}\right]=(1-\alpha q)^{2}E\left[\pi_t^{2}\right]+\alpha^{2}\sigma_{\mathrm{IS}}^{2}+\alpha^{2}\sigma_{Y}^{2}+\sigma_{\pi}^{2},$$

where $\sigma_{\pi}^{2}$ is the variance of $\varepsilon^{\pi}$.

Since in this model $E[\pi_{t+1}^{2}]=E[\pi_t^{2}]$ in the long run, we can substitute and solve for $E[\pi^{2}]$, giving us

$$(4)\quad E[\pi^{2}]=\frac{\alpha^{2}\left(\sigma_{\mathrm{IS}}^{2}+\sigma_{Y}^{2}\right)+\sigma_{\pi}^{2}}{1-(1+\alpha q)^{2}}=\frac{\alpha^{2}\left(\sigma_{\mathrm{IS}}^{2}+\sigma_{Y}^{2}\right)+\sigma_{\pi}^{2}}{\alpha q(2-\alpha q)}.$$

Having found $E[\pi^{2}]$ in terms of $q$, we turn our attention to finding $E[(y-y^{*})^{2}]$. Since the problem changed only the aggregate supply equation, the equation for $E[(y-y^{*})^{2}]$ given by (12.26) is still valid. From (4) and (12.26), we can obtain $q^{*}$ by taking the first order condition of $E[(y-y^{*})^{2}]+\lambda E[\pi^{2}]$ with respect to $q$. That is, we have

$$(5)\quad E[(y-y^{*})^{2}]+\lambda E[\pi^{2}]=\Delta^{2}+q^{2}E[\pi^{2}]+\sigma_{Y}^{2}+\sigma_{\mathrm{IS}}^{2}+\lambda E[\pi^{2}]=(q^{2}+\lambda)E[\pi^{2}]+\Delta^{2}+\sigma_{Y}^{2}+\sigma_{\mathrm{IS}}^{2}.$$

The first-order condition for $q$ is thus given by

$$(6)\quad (q^{2}+\lambda)\frac{\partial E[\pi^{2}]}{\partial q}+2qE[\pi^{2}]=0,$$

or equivalently

$$(7)\quad (q^{2}+\lambda)+2q\frac{E[\pi^{2}]}{\partial E[\pi^{2}]/\partial q}=0.$$

Defining $K\equiv\alpha^{2}(\sigma_{\mathrm{IS}}^{2}+\sigma_{Y}^{2})+\sigma_{\pi}^{2}$, we have

$$(8)\quad E[\pi^{2}]=\frac{K}{\alpha q(2-\alpha q)},$$

and

$$(9)\quad \frac{\partial E[\pi^{2}]}{\partial q}=\frac{-K(2\alpha-2\alpha^{2}q)}{[\alpha q(2-\alpha q)]^{2}}.$$

Thus, the ratio is given by

$$(10)\quad \frac{E[\pi^{2}]}{\partial E[\pi^{2}]/\partial q}=\frac{\frac{K}{\alpha q(2-\alpha q)}}{\frac{-K(2\alpha-2\alpha^{2}q)}{[\alpha q(2-\alpha q)]^{2}}}=-\frac{\alpha q(2-\alpha q)}{(2\alpha-2\alpha^{2}q)}.$$

Substituting equation (10) into the first-order condition, equation (7), gives us

$$(11)\quad (q^{2}+\lambda)-2q\frac{\alpha q(2-\alpha q)}{(2\alpha-2\alpha^{2}q)}=0.$$

We can rewrite equation (11) as

$$(12)\quad (q^{2}+\lambda)(2\alpha-2\alpha^{2}q)-2q[\alpha q(2-\alpha q)]=0.$$

Dividing both sides by $2\alpha$ results in

$$(13)\quad (q^{2}+\lambda)(1-\alpha q)-q^{2}(2-\alpha q)=0.$$

Expanding equation (13) yields

$$(14)\quad q^{2}+\lambda-\alpha q^{3}-\lambda\alpha q-2q^{2}+\alpha q^{3}=0.$$

Thus, we have the following polynomial in $q$:

$$(15)\quad -q^{2}-\lambda\alpha q+\lambda=0.$$

Using the quadratic formula, the solution for $q^{*}$ is given by

$$(16)\quad q^{*}=\frac{-\lambda\alpha+\sqrt{\alpha^{2}\lambda^{2}+4\lambda}}{2}.$$

We find that $q^{*}$ is unchanged from the one described by (12.27). Note that once again, we throw out the negative root since a negative $q^{*}$ causes the variances of $y$ and $\pi$ to be infinite.

## Problem 12.8

**(a)** When $\phi_{\pi}=1$, the matrix $A$ simplifies to

$$(1)\quad A=\begin{bmatrix}1 & 0\\ \kappa & \beta\end{bmatrix}.$$

The characteristic equation of $A$ is defined by $\det(A-tI)=0$, where $I$ is the identity matrix and the solutions of the equation, $t$, are the eigenvalues. Recall that the determinant of a 2 x 2 matrix, such as

$$(2)\quad B=\begin{bmatrix}a & b\\ c & d\end{bmatrix},$$

is given by

$$(3)\quad |B|=ad-bc.$$

Therefore, the characteristic equation of $A$ is given by

$$(4)\quad \begin{vmatrix}1-t & 0\\ \kappa & \beta-t\end{vmatrix}=(1-t)(\beta-t)=0$$

The characteristic equation implies that the eigenvalues are $t_1=\beta$ and $t_2=1$.

To analyze the self-fulfilling movements, we first make the observations that

$$(5)\quad E_t\left[\tilde{y}_{t+1}\right]=\lambda\tilde{y}_t,$$

and

$$(6)\quad E_t[\pi_{t+1}]=\lambda\pi_t.$$

Substituting equations (1), (5), and (6) into equation (12.41) from the text and performing the multiplication yields

$$(7)\quad \begin{bmatrix}\tilde{y}_t\\ \pi_t\end{bmatrix}=\begin{bmatrix}1 & 0\\ \kappa & \beta\end{bmatrix}\cdot\begin{bmatrix}\lambda\tilde{y}_t\\ \lambda\pi_t\end{bmatrix}=\begin{bmatrix}\lambda\tilde{y}_t\\ \kappa\lambda\tilde{y}_t+\beta\lambda\pi_t\end{bmatrix}.$$

From equation (7), we obtain two equalities. The first is given by

$$(8)\quad \tilde{y}_t=\lambda\tilde{y}_t.$$

There are two possibilities that satisfy equation (8): $\tilde{y}_t=0$; or $\lambda=1$. The second equality that we obtain from equation (7) is

$$(9)\quad \pi_t=\kappa\lambda\tilde{y}_t+\beta\lambda\pi_t.$$

Consider the first possible solution for equation (8). Substituting $\tilde{y}_t=0$ into (9), we obtain

$$(10)\quad \pi_t=\beta\lambda\pi_t,$$

or simply

$$(11)\quad \lambda=1/\beta.$$

Since $\beta<1$, equation (11) implies $\lambda>1$, which contradicts the assumption of the problem. Therefore we eliminate the possibility that $\tilde{y}_t=0$ and conclude $\lambda=1$. We can now substitute $\lambda=1$, $\pi_t=\lambda^{t}Z$, and $\tilde{y}_t=c\lambda^{t}Z$ into equation (9) to obtain

$$(12)\quad Z=\kappa cZ+\beta Z.$$

Equation (12) implies that

$$(13)\quad c=(1-\beta)/\kappa.$$

Thus the self-fulfilling movements of $\pi$ and $\tilde{y}$ result in both variables remaining constant at values $Z$ and $[(1-\beta)/\kappa]Z$, respectively.

**(b)** In part (a), we found that when $\phi_{\pi}=1$, one of the eigenvalues is 1 and the other is strictly inside the unit circle (since $\beta<1$). According to equation (12.42), the eigenvalues are continuous functions of $\phi_{\pi}$. Consequently, the derivative of equation (12.42) evaluated at $\phi_{\pi}=1$ will determine whether the eigenvalues will increase or decrease for values of $\phi_{\pi}$ that are infinitesimally close to 1. Before we take the derivative, note that we need only focus on the eigenvalue given by

$$(14)\quad \gamma=\frac{1+\beta+\alpha+\sqrt{(1+\beta+\alpha)^{2}-4\beta}}{2},$$

since this is the solution that equals 1 when $\phi_{\pi}=1$. Taking the derivative of both sides of equation (14) with respect to $\phi_{\pi}$ gives us

$$(15)\quad \frac{\mathrm{d}\gamma}{\mathrm{d}\phi_{\pi}}=\frac{1}{2}\frac{\partial\alpha}{\partial\phi_{\pi}}+\frac{1}{4}\left[(1+\beta+\alpha)^{2}-4\beta\right]^{-1/2}\cdot2(1+\beta+\alpha)\cdot\frac{\partial\alpha}{\partial\phi_{\pi}}.$$

Since $\alpha\equiv\kappa(1-\phi_{\pi})/\theta$, we have

$$(16)\quad \frac{\partial\alpha}{\partial\phi_{\pi}}=-\frac{\kappa}{\theta}.$$

Substituting equation (16) into (15) and simplifying leaves us with

$$(17)\quad \frac{\mathrm{d}\gamma}{\mathrm{d}\phi_{\pi}}=-\frac{\kappa}{2\theta}-\frac{1}{2}\left[(1+\beta+\alpha)^{2}-4\beta\right]^{-1/2}(1+\beta+\alpha)\frac{\kappa}{\theta}.$$

We want to evaluate the derivative in (17) at $\phi_{\pi}=1$. Substituting the fact that $\phi_{\pi}=1$ implies that $\alpha=0$ into equation (17) yields

$$(18)\quad \left.\frac{\mathrm{d}\gamma}{\mathrm{d}\phi_{\pi}}\right|_{\phi=1}=-\frac{\kappa}{2\theta}-\frac{1}{2}\left[(1+\beta)^{2}-4\beta\right]^{-1/2}(1+\beta)\frac{\kappa}{\theta}.$$

Since $(1+\beta)^{2}-4\beta=(1-\beta)^{2}$, equation (18) simplifies to

$$(19)\quad \left.\frac{\mathrm{d}\gamma}{\mathrm{d}\phi_{\pi}}\right|_{\phi=1}=-\frac{\kappa}{2\theta}-\frac{1}{2}\frac{(1+\beta)}{(1-\beta)}\frac{\kappa}{\theta}.$$

Since both terms on the right-hand side of equation (19) are negative, we conclude that $\mathrm{d}\gamma/\mathrm{d}\phi_{\pi}$ is negative when $\phi_{\pi}=1$. Consequently, for values of $\phi_{\pi}$ infinitesimally larger than 1, both eigenvalues are inside the unit circle whereas for values of $\phi_{\pi}$ infinitesimally smaller than 1, one of the eigenvalues is outside the unit circle.

**(c)** Using the given information, the matrix $A$ simplifies to

$$(20)\quad A=\begin{bmatrix}1 & -\frac{2(1+\beta)}{\kappa}\\ \kappa & \beta-2(1+\beta)\end{bmatrix}.$$

To find the eigenvalues, we must solve for the values of $t$ in the characteristic equation of $A$, which is $\det(A-tI)=0$, or

$$(21)\quad \begin{vmatrix}1-t & -\frac{2(1+\beta)}{\kappa}\\ \kappa & \beta-2(1+\beta)-t\end{vmatrix}=0.$$

Calculating the determinant gives us

$$(22)\quad (1-t)\left[\beta-2(1+\beta)-t\right]-\left[-2(1+\beta)/\kappa\right]\kappa=0.$$

Simplifying and expanding the terms on the left-hand-side of equation (22) yields

$$(23)\quad \beta(1-t)-2(1+\beta)+2t(1+\beta)-t(1-t)+2(1+\beta)=0.$$

Simplifying gives us

$$(24)\quad \beta-\beta t+2t+2\beta t-t+t^{2}=0.$$

Collecting terms leaves us with the following quadratic equation in $t$:

$$(25)\quad t^{2}+(1+\beta)t+\beta=0.$$

Using the quadratic formula to find the roots of equation (25) gives us

$$(26)\quad t=\frac{-(1+\beta)\pm\sqrt{(1+\beta)^{2}-4\beta}}{2}.$$

Since $(1+\beta)^{2}-4\beta=(1-\beta)^{2}$, this simplifies to

$$(27)\quad t=\frac{-(1+\beta)\pm(1-\beta)}{2}.$$

Thus the eigenvalues are $t_1=-1$ and $t_2=-\beta$.

We can determine the values of $\lambda$ and $c$ that satisfy equation (12.41) in the text by following the same steps as in the solution to part (a). Substituting our known values into (12.41) yields

$$(28)\quad \begin{bmatrix}\tilde{y}_t\\ \pi_t\end{bmatrix}=\begin{bmatrix}c\lambda^{t}Z\\ \lambda^{t}Z\end{bmatrix}=\begin{bmatrix}1 & -\frac{2(1+\beta)}{\kappa}\\ \kappa & \beta-2(1+\beta)\end{bmatrix}\cdot\begin{bmatrix}c\lambda^{t+1}Z\\ \lambda^{t+1}Z\end{bmatrix}=\begin{bmatrix}c\lambda^{t+1}Z-\frac{2\lambda^{t+1}Z(1+\beta)}{\kappa}\\ \kappa c\lambda^{t+1}Z+\beta\lambda^{t+1}Z-2(1+\beta)\lambda^{t+1}Z\end{bmatrix}.$$

The second row of the system described by (28) implies that

$$(29)\quad \lambda^{t}Z=\kappa c\lambda^{t+1}Z+\beta\lambda^{t+1}Z-2(1+\beta)\lambda^{t+1}Z.$$

Dividing both sides of equation (29) by $\lambda^{t}Z$ and simplifying gives us

$$(30)\quad \kappa c\lambda=1-\beta\lambda+2(1+\beta)\lambda.$$

Equation (30) simplifies to

$$(31)\quad c=\frac{1+(2+\beta)\lambda}{\kappa\lambda}.$$

The first row of the system described by (28) implies that

$$(32)\quad c\lambda^{t}Z=c\lambda^{t+1}Z-\frac{2\lambda^{t+1}Z(1+\beta)}{\kappa}.$$

Dividing both sides of equation (32) by $\lambda^{t}Z$ gives us

$$(33)\quad c=c\lambda-\frac{2\lambda(1+\beta)}{\kappa}.$$

Substituting equation (31) into equation (33) yields

$$(34)\quad \frac{1+(2+\beta)\lambda}{\kappa\lambda}=\frac{1+(2+\beta)\lambda}{\kappa}-\frac{2\lambda(1+\beta)}{\kappa}.$$

Multiplying both sides of equation (34) by $\kappa$ gives us

$$(35)\quad \frac{1+(2+\beta)\lambda}{\lambda}=1+(2+\beta)\lambda-2\lambda(1+\beta).$$

Multiplying both sides of equation (35) by $\lambda$ and simplifying gives us

$$(36)\quad 1+(2+\beta)\lambda=\lambda+2\lambda^{2}+\beta\lambda^{2}-2\lambda^{2}-2\beta\lambda^{2}.$$

Collecting terms yields

$$(37)\quad 1+(2+\beta)\lambda=\lambda-\beta\lambda^{2},$$

or simply

$$(38)\quad \beta\lambda^{2}+(1+\beta)\lambda+1=0.$$

Using the quadratic formula to solve equation (38) leaves us with

$$(39)\quad \lambda=\frac{-(1+\beta)\pm\sqrt{(1+\beta)^{2}-4\beta}}{2\beta}=\frac{-(1+\beta)\pm(1-\beta)}{2\beta}.$$

The two possible solutions are $\lambda_1=-1$ and $\lambda_2=-1/\beta$. Since $-1/\beta<-1$, this answer violates the condition that $|\lambda|\leq1$ and so we can eliminate it. We can therefore substitute $\lambda_1=-1$ into equation (31) to obtain

$$(40)\quad c=-\frac{1-(2+\beta)}{\kappa},$$

or simply

$$(41)\quad c=\frac{1+\beta}{\kappa}.$$

Using the values of $\lambda$ and $c$ that we have solved for, we can now conclude that the self-fulfilling movements take the form

$$(42)\quad \pi_t=(-1)^{t}Z,$$

and

$$(43)\quad \tilde{y}_t=(-1)^{t}\left(\frac{1+\beta}{\kappa}\right)Z.$$

Therefore $\pi$ and $\tilde{y}$ oscillate between the values $\pm Z$ and $\pm(1+\beta)Z/\kappa$, respectively.

## Problem 12.9

**(a)** When the policymaker fixes $i$, the money-market equilibrium condition is irrelevant. Equilibrium output is determined by the IS curve and the fixed nominal interest rate, $\bar{i}$. Substituting $\bar{i}$ into the IS curve yields

$$(1)\quad y=c-a\bar{i}+\varepsilon_{1}.$$

The variance of $y$ is simply

$$(2)\quad \mathrm{var}(y)=\mathrm{var}(\varepsilon_{1})=\sigma_{1}^{2}.$$

**(b)** When the policymaker fixes $m$, the equilibrium level of output is determined by the intersection of the IS and money-market equilibrium equations. Rearranging the IS curve to solve for $i$ gives us

$$(3)\quad i=(c+\varepsilon_{1}-y)/a.$$

Substituting equation (3) and the assumption that $m=\bar{m}$ into the money-market equilibrium equation, $m-p=hy-ki+\varepsilon_{2}$, gives us

$$(4)\quad \bar{m}-p=hy-\left[k(c+\varepsilon_{1}-y)/a\right]+\varepsilon_{2}=\left[h+(k/a)\right]y-(kc/a)-(k/a)\varepsilon_{1}+\varepsilon_{2}.$$

Solving for $y$ yields

$$(5)\quad y=\frac{\bar{m}-p+(kc/a)+(k/a)\varepsilon_{1}+\varepsilon_{2}}{h+(k/a)}=\frac{a(\bar{m}-p)+kc+k\varepsilon_{1}+a\varepsilon_{2}}{ah+k}.$$

The variance of $y$ is

$$(6)\quad \mathrm{var}(y)=\left(\frac{k}{ah+k}\right)^{2}\sigma_{1}^{2}+\left(\frac{a}{ah+k}\right)^{2}\sigma_{2}^{2}.$$

**(c)** If $\sigma_{1}^{2}=0$ - if there are only monetary shocks - then from equations (2) and (6):

$$(7)\quad \left.\mathrm{var}(y)\right|_{i=\bar{i}}=0,$$

and

$$(8)\quad \left.\mathrm{var}(y)\right|_{m=\bar{m}}=\left(\frac{a}{ah+k}\right)^{2}\sigma_{2}^{2}>0.$$

Thus interest-rate targeting leads to a lower variance of output than money-stock targeting. In fact, output is constant under interest targeting.

**(d)** If $\sigma_{2}^{2}=0$ - if there are only IS shocks - then from equations (2) and (6):

$$(9)\quad \left.\mathrm{var}(y)\right|_{i=\bar{i}}=\sigma_{1}^{2},$$

and

$$(10)\quad \left.\mathrm{var}(y)\right|_{m=\bar{m}}=\left(\frac{k}{ah+k}\right)^{2}\sigma_{1}^{2}<\sigma_{1}^{2}.$$

Thus money-stock targeting leads to a lower variance of output than interest-rate targeting.

**(e)** Consider the situation in part (c) in which there are only monetary shocks. If the policymaker targets the nominal interest rate, it ensures that $i$ remains constant in the face of any monetary shock. Since $i$ is not allowed to change, planned expenditure does not change and thus the level of output that equates planned and actual expenditure does not change. If the policymaker targets the nominal money stock, the monetary shocks do require a change in the interest rate to restore money-market equilibrium. The change in the interest rate then changes planned expenditure and thus the level of output that equates planned and actual expenditure.

Consider the situation in part (d) in which there are only IS shocks. A positive IS shock shifts the IS curve to the right. If the policymaker keeps $m$ fixed, then as $Y$ rises to equate planned and actual expenditure, $i$ rises as well for the money market to remain in equilibrium. This rise in $i$ reduces planned expenditure and thus mitigates some of the positive shock. If, instead, the policymaker targets the nominal interest rate, equilibrium output changes by the full extent of the shock to the IS curve.

**(f)** If there are only IS shocks, it is possible to keep $y$ constant at some target level $\hat{y}$. By rearranging the money-market equilibrium equation with $y$ set to $\hat{y}$, the nominal money supply must be such that

$$(11)\quad m=p+h\hat{y}-ki.$$

The policymaker knows the fixed $p$, has picked $\hat{y}$ herself and can observe $i$. Thus when $i$ changes - and since there are only IS shocks, we know this must be due to a shift of the IS curve - the policymaker must change $m$ accordingly. As $i$ rises, for example, the policymaker must reduce $m$. The policymaker can stop reducing $m$ when $m$ and $i$ are such that equation (11) is satisfied.

## Problem 12.10

**(a)** Using the fact that for a random variable $X$, $\mathrm{var}(X)=E[X^{2}]-(E[X])^{2}$ or $E[X^{2}]=\mathrm{var}(X)+(E[X])^{2}$, we have

$$(1)\quad E[(y-y^{*})^{2}]=\mathrm{var}(y-y^{*})+(E[y-y^{*}])^{2}.$$

Substituting the expression for output, $y=x+(k+\varepsilon_{\kappa})z+u$, into $\mathrm{var}(y-y^{*})$ and simplifying yields

$$(2)\quad \mathrm{var}(y-y^{*})=\mathrm{var}(x+kz+\varepsilon_{\kappa}z+u-y^{*})=z^{2}\sigma_{\kappa}^{2}+\sigma_{u}^{2}.$$

Substituting for output in $(E[y-y^{*}])^{2}$ and simplifying yields

$$(3)\quad (E[y-y^{*}])^{2}=(E[x+kz+\varepsilon_{\kappa}z+u-y^{*}])^{2}=(x+kz-y^{*})^{2},$$

where we have used the fact that $\varepsilon_{\kappa}$ and $u$ both have mean zero. Substituting equations (2) and (3) into equation (1) gives us

$$(4)\quad E[(y-y^{*})^{2}]=z^{2}\sigma_{\kappa}^{2}+\sigma_{u}^{2}+(x+kz-y^{*})^{2}.$$

**(b)** The policymaker chooses $z$ in order to minimize $E[(y-y^{*})^{2}]$. Using equation (4), the first-order condition is

$$(5)\quad \partial(E[(y-y^{*})^{2}])/\partial z=2z\sigma_{\kappa}^{2}+2k(x+kz-y^{*})=0.$$

Collecting the terms in $z$ yields

$$(6)\quad z(\sigma_{\kappa}^{2}+k^{2})=(y^{*}-x)k,$$

and thus the optimal choice of $z$ is

$$(7)\quad z=\frac{(y^{*}-x)k}{\sigma_{\kappa}^{2}+k^{2}}.$$

**(c)** To see the way in which policy should respond to shocks (i.e. changes in $x$), to take the derivative of $z$, as given by equation (7), with respect to $x$:

$$(8)\quad \frac{\partial z}{\partial x}=-\frac{k}{\sigma_{\kappa}^{2}+k^{2}}<0.$$

The fact that the derivative in (8) is negative implies that higher values of $x$ should be offset with lower values of $z$ to keep output from varying as much.

Note that $\partial z/\partial x$ does not depend on $\sigma_{u}^{2}$, the parameter that represents uncertainty about the state of the economy. Thus in this model, the optimal degree of "fine-tuning" does not depend on the amount of uncertainty about the state of the economy.

**(d)** In contrast, $\partial z/\partial x$ does depend on $\sigma_{\kappa}^{2}$, the parameter that represents uncertainty about the effects of the policy instrument. In fact, we have

$$(9)\quad \frac{\partial[\partial z/\partial x]}{\partial\sigma_{\kappa}^{2}}=\frac{k}{\left(\sigma_{\kappa}^{2}+k^{2}\right)^{2}}>0.$$

Since $\partial z/\partial x$ is negative to begin with, a rise in $\sigma_{\kappa}^{2}$ makes it less negative. That is, higher values of $\sigma_{\kappa}^{2}$ - more uncertainty about the effects of the policy instrument - reduces the amount that policy should respond to shocks or in other words, reduces the amount of "fine-tuning" that should be done.

## Problem 12.11

**(a)** From the assumption of the problem, we first conclude

$$(1)\quad \tilde{y}(0)=-b[i(0)-\pi(0)]<0.$$

The inequality expressed by (1) also implies

$$(2)\quad \dot{\pi}(0)=\lambda\tilde{y}(0)<0$$

since $\lambda$ is positive. Therefore, $\pi$ is decreasing at time zero. We also know that $\pi(0)$ is a positive quantity since we are told to assume

$$(3)\quad 0<b\pi(0),\quad b>0.$$

As time moves forward, inflation decreases since its derivative is negative. Because inflation decreases, output also decreases since

$$(4)\quad \tilde{y}(t)=-b[i(t)-\pi(t)]=b\pi(t)-i(0).$$

As $\tilde{y}(t)$ decreases, $\dot{\pi}(t)$ gets more negative, causing $\pi(t)$ to decrease at a faster rate. Because the interest rate is constant, this cycle continues indefinitely, causing $\tilde{y}(t)$ and $\pi(t)$ to diverge to $-\infty$ as $t$ goes to $\infty$, as reflected in the following sketches:

**(b)** Our graphs will look identical to the sketches in part (a) until $\pi(t)$ reaches below the x-axis at a time we will call time $T$. At time $T$, $\tilde{y}(t)$ will immediately increase to a less negative value since

$$(5)\quad \tilde{y}(T)=-b[i(T)-\pi(T)]=b\pi(T)>b\pi(T)-i(0).$$

This implies that the derivative of inflation also increases,

$$(6)\quad \dot{\pi}(T)=\lambda\tilde{y}(T).$$

But since the derivative is still negative, $\pi(t)$ continues to decrease after time $T$, causing $\tilde{y}(t)$ to also decrease after time $T$. This behavior is described by the following sketches:

![Figure 12-1](../images/chapter12/fig12-1-12-11b-sketches.png)

*$\pi$ and $\tilde{y}$ plotted against time when $i(t)=i(0)$ and $\tilde{y}(0)<0$: $\pi$ declines and crosses the axis at time $T$, where $\tilde{y}$ jumps up to a less negative value, after which both variables resume their decline.*

**(c)** Since $i(0)=0$, we conclude

$$(7)\quad \tilde{y}(0)=-b[i(0)-\pi(0)]=b\pi(0)>0.$$

Since $\tilde{y}(0)>0$, we also deduce

$$(8)\quad \dot{\pi}(t)=\lambda\tilde{y}(t)>0,$$

since $\lambda>0$. Thus, $\pi(t)$ initially increases since its time derivative is positive. As inflation increases, $\tilde{y}(t)$ also increases, causing $\dot{\pi}(t)$ to increase even further. This cycle continues and causes both $\tilde{y}(t)$ and $\pi(t)$ to diverge to $\infty$ as $t$ goes to $\infty$, as reflected in the following sketches:

![Figure 12-2](../images/chapter12/fig12-2-12-11c-sketches.png)

*$\pi$ and $\tilde{y}$ plotted against time when $i(0)=0$ and $\tilde{y}(0)>0$: both variables increase without bound.*

**(d)** According to this model, waiting to reduce the interest rate until the economy experiences deflation can result in a brief bump in output followed by a relapse back into recession. On the other hand, acting quickly can immediately boost output and avoid a recession, while also causing inflation in the near future. Having avoided the deflationary collapse, the central bank presumably could raise $i$ at some point to prevent inflation from exploding.

## Problem 12.12

**(a)** We can begin with equation (12.56) from the text, which states that household optimization requires the following condition to hold for periods $t$ and $t+1$:

$$(1)\quad \frac{1}{P_t}\frac{a_t}{C_t}\mathrm{d}X=\frac{(1+i_t)}{P_{t+1}}\frac{\beta a_{t+1}}{C_{t+1}}\mathrm{d}X.$$

With the period-1 price level fixed at $\bar{P}$ and the assumption that the economy is in steady state in period 2, equation (1) for periods 1 and 2 becomes

$$(2)\quad \frac{1}{\bar{P}}\frac{a_1}{C_1}=\frac{(1+i_1)}{P^{*}}\frac{\beta a^{*}}{C^{*}}.$$

Since consumption and output must be equal in each period, we can rewrite equation (2) as

$$(3)\quad \frac{1}{\bar{P}}\frac{a_1}{y_1}=\frac{(1+i_1)}{P^{*}}\frac{\beta a^{*}}{y}.$$

Solving for the interest rate in period 1 gives us

$$(4)\quad i_1=\frac{a_1P^{*}y}{\beta a^{*}\bar{P}y_1}-1.$$

Equation (4) is analogous to equation (12.60) in the text. We will refer to it as the CC curve. It is downward-sloping in $(y_1,i_1)$ space. See the figure at right.

The cash-in-advance constraint, equation (12.55) in the text, is given by

$$(5)\quad C_t=\begin{cases}=\frac{M_t}{P_t} & \text{if } i_t>0\\ \leq\frac{M_t}{P_t} & \text{if } i_t=0.\end{cases}$$

Since in equilibrium consumption equals output and because we are assuming the price level in period 1 is fixed at $\bar{P}$, it follows that in period 1 we have

$$(6)\quad y_1=\begin{cases}=\frac{M_1}{\bar{P}} & \text{if } i_1>0\\ \leq\frac{M_1}{\bar{P}} & \text{if } i_1=0.\end{cases}$$

Equation (6) is analogous to equation (12.61) in the text. The set of points satisfying (6) is shown as the MM curve in the figure above. It is horizontal at $i_1=0$ until $y_1=M_1/\bar{P}$, and then vertical. In the case depicted in the figure, the CC curve intersects the vertical portion of the MM curve and thus the nominal interest rate is positive and output equals $M_1/\bar{P}$.

![Figure 12-3](../images/chapter12/fig12-3-12-12a-cc-mm.png)

*The CC curve and the MM curve in $(y_1,i_1)$ space: MM is horizontal at $i_1=0$ out to $y_1=M_1/\bar{P}$ and then vertical, and the CC curve cuts the vertical segment, so that $i_1>0$ and $y_1=M_1/\bar{P}$.*

**(b)** For $i_1$ to equal 0, the CC curve must intersect the horizontal portion of the MM curve. Thus the level of $Y$ implied by CC at $i_1=0$ must be less than $M_1/\bar{P}$. From equation (4), when $i_1=0$, CC implies

$$(7)\quad \frac{a_1P^{*}y}{\beta a^{*}\bar{P}y_1}=1.$$

Solving equation (7) for $y_1$ yields

$$(8)\quad y_1=\frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)\left(\frac{P^{*}}{\bar{P}}\right)y.$$

In steady state, we know that $P^{*}=M^{*}/y$. Thus we can write equation (8) as

$$(9)\quad y_1=\frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)\left(\frac{M^{*}}{\bar{P}}\right).$$

Thus for $i_1=0$ we require

$$(10)\quad \frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)\left(\frac{M^{*}}{\bar{P}}\right)\leq\frac{M_1}{\bar{P}},$$

or equivalently

$$(11)\quad M_1\geq\frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)M^{*}.$$

Intuitively, expanding the money supply "too much" so that $M_1$ is high, will drive the nominal interest rate to 0.

From equation (8), we can see that for $y_1$ to be less than $y$, we require

$$(12)\quad \frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)\left(\frac{P^{*}}{\bar{P}}\right)<1,$$

or equivalently

$$(13)\quad \bar{P}>\frac{1}{\beta}\left(\frac{a_1}{a^{*}}\right)P^{*}.$$

**(c)** When $i_1=0$, the CC curve intersects the horizontal portion of the MM curve. From equation (4), we can see that $M_1$ does not appear in the CC curve and thus an increase in $M_1$ has no effect on CC.

An increase in $M_1$ extends the horizontal portion of the MM curve out to the new value of $M_1^{\mathrm{NEW}}/\bar{P}$ and shifts the vertical portion of MM to the right. See the figure. Just as in the case with flexible prices, an increase in the first-period money supply, holding $M^{*}$ fixed, has no effect on demand. Thus, here, it has no effect on first-period output, which remains at $y_1$ in the figure.

![Figure 12-4](../images/chapter12/fig12-4-12-12c-mm-shift.png)

*An increase in $M_1$ extends the horizontal segment of MM to $M_1^{\mathrm{NEW}}/\bar{P}$ and shifts the vertical segment to the right, leaving first-period output at $y_1$.*

An increase in $M^{*}$ causes $P^{*}$ to rise proportionately. Since $P^{*}$ appears in the CC curve given by equation (4), we can see that it causes the CC curve to shift out to the right ($i_1$ would now be higher for any given $y_1$). Since $M_1$ is assumed to be unchanged when $M^{*}$ rises, the MM curve given by equation (6) is unaffected. See the figure at right.

![Figure 12-5](../images/chapter12/fig12-5-12-12c-cc-shift.png)

*An increase in $M^{*}$ raises $P^{*}$ and shifts the CC curve to the right; with $i_1$ still zero, output rises from $y_1$ to $y_1^{\mathrm{NEW}}$.*

As drawn, the new CC curve still intersects the horizontal portion of the MM curve. Thus the economy remains in a liquidity trap with $i_1=0$. But output rises from $y_1$ to $y_1^{\mathrm{NEW}}$. If the shift in CC were larger, the new curve could intersect the vertical portion of the MM curve and both output and the nominal interest rate would rise. Intuitively, the increase in $M^{*}$ raises expected future price levels and thus raises expected inflation with the first-period price level assumed to be fixed. If $i_1$ remains unchanged, the increase in expected inflation lowers the real interest rate. This increases the demand for goods. In this sticky-price model, output increases in response to the increased demand.

## Problem 12.13

The CC curve for period 1 is given by

$$(1)\quad i_{1}=\frac{1}{\beta}\left(\frac{a_{1}}{a^{*}}\right)\left(\frac{P^{*}}{P_{1}}\right)-1.$$

Since $P^{*}=M^{*}/y^{*}$, a fall in $y^{*}$ implies an increase in the steady-state price level, $P^{*}$. From equation (1), we can see that this means the CC curve would shift out to the right ($i_{1}$ would be higher for any given level of $P_{1}$).

The period-1 MM curve is given by

$$(2)\quad P_{1}\begin{cases}=\frac{M_{1}}{y_{1}} & \text{if } i_{1}>0\\ \leq\frac{M_{1}}{y_{1}} & \text{if } i_{1}=0.\end{cases}$$

Since $y_{1}$ does not change - we are told that $y_{1}$ need not equal $y^{*}$ - and $M_{1}$ does not change, the MM curve is unaffected.

From the figure at right, we can see that this permanent adverse supply shock is expansionary. It causes the price level in period 1 to rise from $P_{1}$ to $P_{1}^{\mathrm{NEW}}$. As drawn, the interest rate in period 1 remains at 0. If the shift in the CC curve had been larger, the nominal interest rate would also rise.

![Figure 12-6](../images/chapter12/fig12-6-12-13-cc-shift.png)

*The period-1 CC and MM curves in $(P_1,i_1)$ space: a fall in $y^{*}$ raises $P^{*}$ and shifts the CC curve to the right, so that $P_{1}$ rises to $P_{1}^{\mathrm{NEW}}$ while $i_{1}$ stays at 0.*

Intuitively, the fall in $y^{*}$ raises expectations of future price levels. If neither $P_{1}$ nor $i_{1}$ changed, expected inflation would be higher and so the real interest rate would be lower. The demand for goods would exceed the supply of goods. Since this cannot happen, the result is that the price level is bid up in period 1.

## Problem 12.14

**(a) (i)** The period-2 CC curve is given by

$$(1)\quad i_{2}=\frac{1}{\beta}\left(\frac{a_{2}}{a^{*}}\right)\left(\frac{P^{*}}{P_{2}}\right)-1.$$

The period-2 MM curve is given by

$$(2)\quad P_{2}\begin{cases}=\frac{M_{2}}{y} & \text{if } i_{2}>0\\ \leq\frac{M_{2}}{y} & \text{if } i_{2}=0.\end{cases}$$

Since we begin with $i_{2}=0$, we know that the CC curve intersects the horizontal portion of the MM curve. See the figure at right. The increase in $M_{2}$ has no effect on the CC curve. It extends the horizontal portion of the MM curve and shifts the vertical portion to the right. Thus the increase in $M_{2}$, holding $M_{1}$ and $M^{*}$ fixed, has no effect on the price level or nominal interest rate in period 2. See the figure at right.

![Figure 12-7](../images/chapter12/fig12-7-12-14ai-mm-shift.png)

*An increase in $M_{2}$ shifts the vertical segment of the period-2 MM curve to the right while the CC curve is unchanged; the economy stays at $E$, so neither $P_{2}$ nor $i_{2}$ changes.*

In period 1, the CC curve is defined by

$$(3)\quad i_{1}=\frac{1}{\beta}\left(\frac{a_{1}}{a_{2}}\right)\left(\frac{P_{2}}{P_{1}}\right)-1.$$

Since $P_{2}$ is unaffected by the increase in $M_{2}$, there is no impact on the period-1 CC curve.

The MM curve in period 1 is given by

$$(4)\quad P_{1}\begin{cases}=\frac{M_{1}}{y} & \text{if } i_{1}>0\\ \leq\frac{M_{1}}{y} & \text{if } i_{1}=0.\end{cases}$$

The change in $M_{2}$ has no effect on the MM curve in period 1 either. Thus the increase in $M_{2}$, with $M_{1}$ and $M^{*}$ held fixed, has no impact on the price level in period 1.

**(a) (ii)** An increase in the steady-state money supply, $M^{*}$, will raise the steady-state price level since $P^{*}=M^{*}/y$. From equation (1), we can see that this increase in $P^{*}$ will shift the period-2 CC curve out to the right ($i_{2}$ would be higher for any given $P_{2}$).

Since $M_{2}$ is held constant, we can see from equation (2) that there is no effect on the MM curve. See the figure at right. The increase in $M^{*}$ causes the price level in period 2 to rise from $P_{2}$ to $P_{2}^{\mathrm{NEW}}$. As drawn, the nominal interest rate remains at 0. If the CC curve had shifted more, both the price level and the nominal interest rate would have risen. Intuitively, the increase in expected future money supply raises expected future price levels. If neither $P_{2}$ nor $i_{2}$ changed, expected inflation would be higher and the real interest rate would be lower. Thus demand for goods would exceed the supply. Since this cannot happen, the price level and/or the nominal interest rate must rise.

![Figure 12-8](../images/chapter12/fig12-8-12-14aii-cc-shift.png)

*An increase in $M^{*}$ raises $P^{*}$ and shifts the period-2 CC curve to the right, so $P_{2}$ rises to $P_{2}^{\mathrm{NEW}}$ while $i_{2}$ stays at 0.*

The increase in the price level in period 2 now has an effect in period 1. From equation (3), we can see that the rise in $P_{2}$ causes the period-1 CC curve to shift out to the right. Since $M_{1}$ is held constant, we can see from equation (4) that the period-1 MM curve is unaffected. See the figure at right. The increase in $M^{*}$ causes the price level in period 1 to rise from $P_{1}$ to $P_{1}^{\mathrm{NEW}}$. As drawn, the nominal interest rate remains at 0. If the CC curve had shifted more, both the price level and the nominal interest rate would have risen. The intuition is the same as for period 2. The increase in expected future price levels means that the price level must rise today.

![Figure 12-9](../images/chapter12/fig12-9-12-14aii-p1.png)

*The rise in $P_{2}$ shifts the period-1 CC curve to the right while the period-1 MM curve is unchanged, so $P_{1}$ rises to $P_{1}^{\mathrm{NEW}}$ and $i_{1}$ stays at 0.*

**(a) (iii)** The increase in $M^{*}$ increases $P^{*}$ proportionately. From equation (1), we can see that this increase in $P^{*}$ will shift the period-2 CC curve out to the right ($i_{2}$ would be higher for any given $P_{2}$) and have no effect on the period-2 MM curve. The increase in the money supply in period 2, $M_{2}$, has no effect on the CC curve in that period but it extends the horizontal portion of the MM curve and shifts the vertical portion to the right, in proportion to the increase in $M_{2}$. See the figure at right. The price level in period 2 rises from $P_{2}$ to $P_{2}^{\mathrm{NEW}}$, and the increase will be in proportion to the increase in $M_{2}$ and $M^{*}$. That is, unlike the case in the solution to part (a) (ii), we know that the nominal interest rate will remain at 0 in period 2.

![Figure 12-10](../images/chapter12/fig12-10-12-14aiii-p2.png)

*A proportionate increase in $M^{*}$ and $M_{2}$ shifts both curves of period 2 to the right by the same factor, so $P_{2}$ rises to $P_{2}^{\mathrm{NEW}}$ and $i_{2}$ remains at 0.*

We can see from equations (3) and (4), that the effect in period 1 will be similar. The increase in $P_{2}$ shifts the period-1 CC curve out to the right in proportion to the increase in $P_{2}$ and thus $M_{2}$. The increase in $M_{1}$ extends the horizontal portion of the MM curve and shifts the vertical portion to the right in proportion to the increase in $M_{1}$. The result is that the price level in period 1 rises in proportion to the increase in $M_{1}$, $M_{2}$, and $M^{*}$. See the figure at right in which the price level in period 1 rises from $P_{1}$ to $P_{1}^{\mathrm{NEW}}$.

![Figure 12-11](../images/chapter12/fig12-11-12-14aiii-p1.png)

*A proportionate increase in $M_{1}$, $M_{2}$ and $M^{*}$ shifts both curves of period 1 to the right by the same factor, so $P_{1}$ rises to $P_{1}^{\mathrm{NEW}}$ with $i_{1}$ still at 0.*

**(b)** For $i_{2}$ to be greater than $>0$, the CC curve must intersect the vertical portion of the MM curve. See the figure at right. From equation (2), the increase in $M_{2}$ extends the horizontal portion of the MM curve and shifts the vertical portion to the right. The new MM curve would be vertical at $P_{2}=M_{2}^{\mathrm{NEW}}/y$. From equation (1), the increase in $M_{2}$ has no effect on the CC curve. As we can see from the figure, the period-2 price level rises to $P_{2}^{\mathrm{NEW}}$. Note that it does not rise in proportion to the increase in $M_{2}$ because $i_{2}$ falls to 0. That is, the increase in $M_{2}$ is expansionary in period 2 but it does not have the full conventional effect on aggregate demand since the economy hits the zero lower bound on the nominal interest rate.

![Figure 12-12](../images/chapter12/fig12-12-12-14b-p2.png)

*The increase in $M_{2}$ moves the vertical segment of the period-2 MM curve out to $M_{2}^{\mathrm{NEW}}/y$; the CC curve then cuts the new vertical segment, so $i_{2}$ falls to $i_{2}^{\mathrm{NEW}}=0$ and $P_{2}$ rises to $P_{2}^{\mathrm{NEW}}$ by less than the increase in $M_{2}$.*

Equation (3) tells us that the rise in $P_{2}$ shifts out the period-1 CC curve. It has no effect on the MM curve in period 1. Thus the price level in period 1 rises to $P_{1}^{\mathrm{NEW}}$. See the figure at right. Intuitively, the monetary expansion in period 2 raises the expected price level and thus raises expected inflation in period 1. If neither $P_{1}$ nor $i_{1}$ changed, this would lower the real interest rate and demand for goods would exceed supply. Since this cannot happen, prices are bid up. Through this mechanism, the monetary expansion in period 2 - even though it means the economy will be in a liquidity trap for two periods rather than one - is expansive in period 1.

![Figure 12-13](../images/chapter12/fig12-13-12-14b-p1.png)

*The rise in $P_{2}$ shifts the period-1 CC curve to the right, so $P_{1}$ rises to $P_{1}^{\mathrm{NEW}}$ while $i_{1}$ stays at 0.*

## Problem 12.15

As described in the text, in equilibrium, output equals $y^{n}$ and inflation equals $\pi^{*}+(b/a)(y^{*}-y^{n})$. Substituting these values into the loss function given by equation (12.64) in the text, which is given by $L=(1/2)(y-y^{*})^{2}+(1/2)a(\pi-\pi^{*})^{2}$, yields the following value of the loss function in equilibrium:

$$(1)\quad L^{\mathrm{EQ}}=\frac{1}{2}\left(y^{n}-y^{*}\right)^{2}+\frac{1}{2}\frac{1}{a}\left[\frac{b}{a}\left(y^{*}-y^{n}\right)\right]^{2}=\frac{1}{2}\left(y^{*}-y^{n}\right)^{2}+\frac{1}{2}\frac{b^{2}}{a}\left(y^{*}-y^{n}\right)^{2},$$

or simply

$$(2)\quad L^{\mathrm{EQ}}=\frac{1}{2}\left(y^{*}-y^{n}\right)^{2}\left[1+\frac{b^{2}}{a}\right].$$

Output equals $y^{n}$ in equilibrium, regardless of the value of $a$. Thus to see how the equilibrium loss varies with $a$, use equation (2) to take the derivative of $L^{\mathrm{EQ}}$ with respect to $a$:

$$(3)\quad \frac{\partial L^{\mathrm{EQ}}}{\partial a}=\frac{-b^{2}}{2a^{2}}\left(y^{*}-y^{n}\right)^{2}<0.$$

Equation (3) states that a fall in $a$ increases $L^{\mathrm{EQ}}$. That is, a reduction in the cost of inflation increases the loss to society. It is true that any given deviation in inflation from its optimal level, $\pi^{*}$, has a lower cost to society. However, the problem is that this causes the equilibrium level of inflation itself to be higher. Intuitively, at a given $\pi^{e}$, the marginal cost of additional inflation is now lower for the policymaker. For a given $\pi^{e}$, it then becomes optimal to set a higher inflation rate. But the public knows this and thus the level of $\pi$ for which $\pi^{e}=\pi$ is now higher. It turns out that the fact that $\pi^{\mathrm{EQ}}$ exceeds $\pi^{*}$ by more than it used to, outweighs the fact that any given deviation in $\pi^{\mathrm{EQ}}$ from $\pi^{*}$ has a lower cost to society.

## Problem 12.16

**(a)** Let $S$ be the amount of social welfare from a given policy. Thus, we have

$$(1)\quad S=\left(y_{1}-\frac{a}{2}\pi_{1}^{2}\right)+\left(y_{2}-\frac{a}{2}\pi_{2}^{2}\right).$$

Substituting equation (12.63) for output into equation (1), we get

$$(2)\quad S=\left(y^{n}+b\pi_{1}-\frac{a}{2}\pi_{1}^{2}-b\pi_{1}^{e}\right)+\left(y^{n}+b\pi_{2}-\frac{a}{2}\pi_{2}^{2}-b\pi_{2}^{e}\right).$$

Taking the derivative of (2) with respect to $\pi_{2}$ and setting the result equal to zero gives the solution $\pi_{2}=b/a$.

**(b)** Since the type 1 policymaker never chooses $\pi_{1}=0$, there is no doubt in the second period that the policymaker is of type 1, since a type 2 policymaker would have picked $\pi_{1}=0$. Therefore, people will expect the policymaker to maximize social welfare in the second period. Consequently, $\pi_{2}^{e}=b/a$.

Taking the derivative of (2) with respect to $\pi_{1}$ and setting the result equal to zero, we find that the policymaker selects $\pi_{1}=b/a$ to maximize social welfare. Setting $\pi_{1}=\pi_{2}=\pi_{2}^{e}=b/a$ in equation (2), we get

$$(3)\quad S=2y^{n}-b\pi_{1}^{e}.$$

**(c)** Since the public expects the policymaker to select $\pi_{2}=b/a$ with probability $p$ and $\pi_{2}=0$ with probability $(1-p)$, we have

$$(4)\quad \pi_{2}^{e}=p(b/a)+(1-p)0=p(b/a).$$

Therefore, substituting $\pi_{1}=0$, $\pi_{2}=b/a$, and $\pi_{2}^{e}=p(b/a)$ into equation (2), we get

$$(5)\quad S=2y^{n}-b\pi_{1}^{e}+\frac{b^{2}}{a}\left(\frac{1}{2}-p\right).$$

**(d)** Since $0<p<1/2$, the value of $S$ in part (c), equation (5), is larger than the value of $S$ obtained in part (b), equation (3), because the term $(b^{2}/a)[(1/2)-p]$ is positive. Thus, a type 1 policymaker would select $\pi_{1}=0$. Notice also that as $p$ gets smaller, $S$ gets larger. This implies that a strong reputation as a policymaker who is tough on inflation can allow a type 1 policymaker to achieve higher social welfare by first selecting $\pi_{1}=0$.

**(e)** For $1/2<p<1$, if the public believes the type 1 policymaker will pick $\pi_{1}=0$, then $\pi_{2}^{e}=p(b/a)$ as in part (c). However, now $(1/2)-p$ is negative and consequently the term $(b^{2}/a)[(1/2)-p]$ reduces the value of $S$ in equation (5). Thus, if the public believes that a type 1 policymaker will pick $\pi_{1}=0$, he or she will choose $\pi_{1}=b/a$.

Suppose instead the public believes the type 1 policymaker will pick $\pi_{1}=b/a$. If he or she picked $\pi_{1}=b/a$, the public would know that the policymaker was of type 1 and would adjust their expectation so that $\pi_{2}^{e}=(b/a)$. Substituting $\pi_{1}=\pi_{2}=\pi_{2}^{e}=b/a$ into equation (2) gives us

$$(6)\quad S=2y^{n}-b\pi_{1}^{e}.$$

If the policymaker chose $\pi_{1}=0$, the public would believe for certain that she is a type 2 policymaker (because the public believes that type 1 policymakers always choose $\pi_{1}=b/a$), and so $\pi_{2}^{e}=0$. Choosing $\pi_{2}=b/a$ would then achieve a level of social welfare given by

$$(7)\quad S=2y^{n}-b\pi_{1}^{e}+\frac{b^{2}}{2a}.$$

Since (7) yields a higher level of social welfare than (6), the policymaker of type 1 will choose $\pi_{1}=0$ if the public believes that a type 1 policymaker will pick $\pi_{1}=b/a$.

Therefore, neither the public always believing a type 1 policymaker will pick $\pi_{1}=0$ nor the public always believing a type 1 policymaker will pick $\pi_{1}=b/a$ can be an equilibrium. The equilibrium will instead consist of the type 1 policymaker playing a mixed strategy for period 1 in which he or she selects $\pi_{1}=0$ with some probability and $\pi_{1}=b/a$ with some probability.

## Problem 12.17

**(a)** The policymaker chooses inflation to maximize her objective function, which is given by $W=c\gamma y-(a\pi^{2}/2)$, subject to the constraint that output is given by the Lucas Supply function, $y=y^{n}+b(\pi-\pi^{e})$. Thus the policymaker's problem is

$$(1)\quad \max_{\pi}W=c\gamma\left[\bar{y}+b(\pi-\pi^{e})\right]-(a\pi^{2}/2).$$

The first-order condition is

$$(2)\quad \partial W/\partial\pi=bc\gamma-a\pi=0.$$

Thus the policymaker's choice of $\pi$ is

$$(3)\quad \pi=bc\gamma/a.$$

**(b)** The public knows the policymaker sets inflation according to equation (3). Thus with rational expectations, expected inflation must equal the expectation of the right-hand side of equation (3):

$$(4)\quad \pi^{e}=\mathrm{E}[bc\gamma/a]=bc\,\mathrm{E}[\gamma]/a=bc\bar{\gamma}/a.$$

**(c)** The true social welfare function is given by $W^{\mathrm{SOC}}=\gamma y-(a\pi^{2}/2)$. Taking the expectation of both sides of this expression with respect to the public's information set, so that $\gamma$ is random, gives us

$$(5)\quad \mathrm{E}[W^{\mathrm{SOC}}]=\mathrm{E}[\gamma(y^{n}+b(\pi-\pi^{e}))-(a\pi^{2}/2)],$$

where we have substituted for $y=y^{n}+b(\pi-\pi^{e})$. Now substitute the policymaker's choice of $\pi$, equation (3), and the public's expectation of inflation, equation (4), into equation (5):

$$(6)\quad \mathrm{E}[W^{\mathrm{SOC}}]=\mathrm{E}\left[\gamma\left[y^{n}+b\left(\frac{bc\gamma}{a}-\frac{bc\bar{\gamma}}{a}\right)\right]-\frac{ab^{2}c^{2}\gamma^{2}}{2a^{2}}\right].$$

Simplifying yields

$$(7)\quad \mathrm{E}[W^{\mathrm{SOC}}]=y^{n}\mathrm{E}[\gamma]+\frac{b^{2}c\,\mathrm{E}[\gamma^{2}]}{a}-\frac{b^{2}c\bar{\gamma}\,\mathrm{E}[\gamma]}{a}-\frac{b^{2}c^{2}\mathrm{E}[\gamma^{2}]}{2a}.$$

Since $\mathrm{E}[\gamma]=\bar{\gamma}$, equation (7) becomes

$$(8)\quad \mathrm{E}[W^{\mathrm{SOC}}]=y^{n}\bar{\gamma}+\frac{b^{2}c}{a}\left[\mathrm{E}[\gamma^{2}]-\bar{\gamma}^{2}\right]-\frac{b^{2}c^{2}\mathrm{E}[\gamma^{2}]}{2a}.$$

Now use the facts that for a random variable $X$:

$$(9)\quad \mathrm{var}(X)=\mathrm{E}[X^{2}]-(\mathrm{E}[X])^{2},$$

and

$$(10)\quad \mathrm{E}[X^{2}]=\mathrm{var}(X)+(\mathrm{E}[X])^{2}.$$

Here, this means that we can write

$$(11)\quad \sigma_{\gamma}^{2}=\mathrm{E}[\gamma^{2}]-\bar{\gamma}^{2},$$

and

$$(12)\quad \mathrm{E}[\gamma^{2}]=\sigma_{\gamma}^{2}+\bar{\gamma}^{2}.$$

Substituting equations (11) and (12) into equation (8) gives us the following expected value of the true social welfare function:

$$(13)\quad \mathrm{E}[W^{\mathrm{SOC}}]=y^{n}\bar{\gamma}+\frac{b^{2}c}{a}\sigma_{\gamma}^{2}-\frac{b^{2}c^{2}}{2a}\left(\sigma_{\gamma}^{2}+\bar{\gamma}^{2}\right).$$

**(d)** To find the first-order condition for the maximization, use equation (13) to set the derivative of the expected value of the social welfare function with respect to $c$ equal to zero:

$$(14)\quad \frac{\partial \mathrm{E}[W^{\mathrm{SOC}}]}{\partial c}=\frac{b^{2}}{a}\sigma_{\gamma}^{2}-\frac{b^{2}c}{a}\left(\sigma_{\gamma}^{2}+\bar{\gamma}^{2}\right)=0.$$

Solving for $c$ yields

$$(15)\quad c=\frac{\sigma_{\gamma}^{2}}{\sigma_{\gamma}^{2}+\bar{\gamma}^{2}}.$$

There is a tradeoff here. From equation (3), we can see that choosing a more "conservative" policymaker - one with a low value of $c$ - produces a better performance in terms of average inflation. Such a policymaker would not respond well to the shocks, however. Thus there is some optimal level of "conservatism" that balances these two forces.

The value of $c$ that maximizes the expected value of true social welfare is decreasing in the mean of $\gamma$. Since we know that $\pi^{e}$ equals $\pi$ on average (since $\gamma$ equals $\bar{\gamma}$ on average), output equals full-employment output on average, regardless of the values of $c$ or $\bar{\gamma}$. From equation (3), we can see that if $\gamma$ is higher on average, inflation will also be higher on average, for a given $c$. Thus it will be welfare-improving to offset this higher average $\gamma$ and keep inflation lower on average by having a policymaker with a lower $c$; that is, having a more "conservative" policymaker.

However, the value of $c$ that maximizes expected social welfare is increasing in the variance of the $\gamma$ shock. The more variable is the shock, the less "conservative" the central banker should be. Since the policymaker can act after $\gamma$ is realized, she can choose to offset any deviation in $\gamma$ from its expected value, which raises welfare. The policymaker will do this only to the extent that she cares about the shock's effect. Thus the more that $\gamma$ varies, the better it is to have a policymaker who cares about the shock's effect and will act to offset it.

## Problem 12.18

**(a)** Social welfare is higher when the policymaker turns out to be a Type-1, the type that shares the public's preferences concerning output and inflation. The choice of setting $\pi=0$ in both periods - as the Type-2 policymaker does - is a choice available to the Type-1 policymaker. She chooses not to do this; to maximize social welfare, she decides to choose another pair of inflation rates. Since she is attempting to maximize social welfare, welfare must be higher under the choices made by the Type-1 policymaker. For example, as explained in the text, if $\beta<1/2$, it is optimal for the Type-1 policymaker to choose $\pi_{1}=b/a$ and $\pi_{2}=b/a$. That must be because it achieves higher welfare than choosing $\pi_{1}=0$, $\pi_{2}=0$.

**(b)** Expected inflation, $\pi^{e}$, is determined by the public's beliefs. So both the " a'" policymaker and the "a" policymaker face the same $\pi^{e}$, since in either case, the public believes it is facing an " a'" policymaker. Thus both policymakers have the same choice set. The "a" policymaker makes her choice to maximize true social welfare, whereas the " a'" policymaker makes her choice to maximize something else. Thus social welfare must be higher with the "a" policymaker.

## Problem 12.19

**(a)** Suppose that $\pi$ differs from $\hat{\pi}$ in some period $t_{0}$. Then $\pi^{e}=b/a$ for all periods after $t_{0}$. Substituting this expression for expected inflation into the Lucas supply function, $y_{t}=y^{n}+b(\pi_{t}-\pi_{t}^{e})$, gives us output in each subsequent period:

$$(1)\quad y_{t}=y^{n}+b(\pi_{t}-b/a)\qquad\text{for all } t>t_{0}.$$

With expected inflation now constant into the future, the equilibrium in each period is independent of the policymaker's action in the previous period. Thus we can concentrate on a representative period, $t$; the equilibrium in all periods will be the same. Substituting equation (1) into the policymaker's objective function for period $t$, $w_{t}=y_{t}-(a\pi_{t}^{2}/2)$, yields

$$(2)\quad w_{t}=y^{n}+b(\pi_{t}-b/a)-a\pi_{t}^{2}/2\qquad\text{for all } t>t_{0}.$$

The first-order condition for the choice of inflation is

$$(3)\quad \partial w_{t}/\partial\pi_{t}=b-a\pi_{t}=0,$$

and thus the policymaker chooses

$$(4)\quad \pi_{t}=b/a\qquad\text{for all } t>t_{0}.$$

Since $\pi_{t}=\pi_{t}^{e}=b/a$, then from the Lucas supply function we have

$$(5)\quad y_{t}=y^{n}\qquad\text{for all } t>t_{0}.$$

**(b)** To keep things simple, we can assume that the monetary authority chooses to depart from $\pi=\hat{\pi}$ in period 0. This does not alter the message. Since $\pi$ has always been equal to $\hat{\pi}$, $\pi_{0}^{e}=\hat{\pi}$. Substituting this into the Lucas supply function gives us

$$(6)\quad y_{0}=y^{n}+b(\pi_{0}-b/a).$$

Given the fact that the policymaker is choosing to depart from $\pi=\hat{\pi}$, the choice of $\pi_{0}$ does not affect $\pi^{e}$ and thus the equilibrium in future periods. Thus only the current period's objective function matters to the policymaker. She will choose $\pi_{0}$ to maximize

$$(7)\quad w_{0}=y^{n}+b(\pi_{0}-\hat{\pi})-(a\pi_{0}^{2}/2).$$

The first-order condition for the choice of $\pi_{0}$ is

$$(8)\quad \partial w_{0}/\partial\pi_{0}=b-a\pi_{0}=0,$$

and thus the policymaker chooses

$$(9)\quad \pi_{0}=b/a.$$

With this choice of inflation, using the Lucas supply function, output in period 0 is given by

$$(10)\quad y_{0}=y^{n}+b\left[(b/a)-\hat{\pi}\right].$$

Substituting equations (9) and (10) into the policymaker's objective function, $w_{0}=y_{0}-(a\pi_{0}^{2}/2)$, yields

$$(11)\quad w_{0}=y^{n}+(b^{2}/a)-b\hat{\pi}-(b^{2}/2a),$$

or simply

$$(12)\quad w_{0}=y^{n}+(b^{2}/2a)-b\hat{\pi}.$$

As shown in part (a), in all subsequent periods after the policymaker has deviated, $\pi_{t}=b/a$ and $y_{t}=y^{n}$. Substituting these values of output and inflation into the objective function, $w_{t}=y_{t}-(a\pi_{t}^{2}/2)$, gives us

$$(13)\quad w_{t}=y^{n}-(b^{2}/2a)\qquad\text{for all } t>0.$$

Thus the policymaker's lifetime objective function if she deviates is given by

$$(14)\quad W^{\mathrm{D}}=y^{n}+(b^{2}/2a)-b\hat{\pi}+\sum_{t=1}^{\infty}\beta^{t}\left[y^{n}-(b^{2}/2a)\right].$$

Pulling the $\left[y^{n}-(b^{2}/2a)\right]$ out of the summation sign and using the fact that, since $\beta<1$, we have

$$(15)\quad \sum_{t=1}^{\infty}\beta^{t}=\beta+\beta^{2}+\beta^{3}+\ldots=\beta\left(1+\beta+\beta^{2}+\ldots\right)=\beta/(1-\beta),$$

we can write the lifetime objective function as

$$(16)\quad W^{\mathrm{D}}=y^{n}+\frac{b^{2}}{2a}-b\hat{\pi}+\left(\frac{\beta}{1-\beta}\right)\left[y^{n}-\frac{b^{2}}{2a}\right]=\left(1+\frac{\beta}{1-\beta}\right)y^{n}-b\hat{\pi}+\left(1-\frac{\beta}{1-\beta}\right)\frac{b^{2}}{2a},$$

or simply

$$(17)\quad W^{\mathrm{D}}=\left(\frac{1}{1-\beta}\right)y^{n}-b\hat{\pi}+\left(\frac{1-2\beta}{1-\beta}\right)\frac{b^{2}}{2a}.$$

If the policymaker chooses $\pi=\hat{\pi}$ every period, output will be equal to $y^{n}$ every period. The policymaker's objective function in each period is therefore given by

$$(18)\quad w_{t}=y^{n}-(a\hat{\pi}^{2}/2).$$

Thus the policymaker's lifetime objective function if she does not deviate is given by

$$(19)\quad W^{\mathrm{ND}}=\sum_{t=0}^{\infty}\beta^{t}\left[y^{n}-(a\hat{\pi}^{2}/2)\right].$$

Pulling the $\left[y^{n}-(a\hat{\pi}^{2}/2)\right]$ out of the summation sign and using the fact that, since $\beta<1$, we have

$$(20)\quad \sum_{t=0}^{\infty}\beta^{t}=1+\beta+\beta^{2}+\ldots=1/(1-\beta),$$

we can write the lifetime objective function as

$$(21)\quad W^{\mathrm{ND}}=\left(\frac{1}{1-\beta}\right)\left[y^{n}-\frac{a\hat{\pi}^{2}}{2}\right].$$

**(c)** One way of solving the problem is to calculate the benefit and cost of deviating as a function of $\hat{\pi}$ and the other parameters. We can then examine the range of $\hat{\pi}$'s over which the cost exceeds the benefit and thus the range of $\hat{\pi}$'s over which the policymaker will choose not to deviate from $\pi=\hat{\pi}$.

The benefit of departing from $\pi=\hat{\pi}$ in some period $t_{0}$ is that welfare in period $t_{0}$ is $y^{n}+(b^{2}/2a)-b\hat{\pi}$ [see equation (12)] rather than $y^{n}-(a\hat{\pi}^{2}/2)$ [see equation (18)]. Thus the benefit of deviating, B, is

$$(22)\quad B=y^{n}+(b^{2}/2a)-b\hat{\pi}-y^{n}+(a\hat{\pi}^{2}/2),$$

or simply

$$(23)\quad B=(b^{2}/2a)+(a\hat{\pi}^{2}/2)-b\hat{\pi}.$$

The cost of deviating is that in all periods subsequent to $t_{0}$, welfare will be $y^{n}-(b^{2}/2a)$ [see equation (13)] rather than $y^{n}-(a\hat{\pi}^{2}/2)$. Thus the cost of deviating in each future period is $y^{n}-(a\hat{\pi}^{2}/2)-y^{n}+(b^{2}/2a)$ or simply $(b^{2}/2a)-(a\hat{\pi}^{2}/2)$. The total cost of deviating, discounted to time $t_{0}$ is

$$(24)\quad C=\sum_{t=t_{0}+1}^{\infty}\beta^{t-t_{0}}\left[(b^{2}/2a)-(a\hat{\pi}^{2}/2)\right]=\left[(b^{2}/2a)-(a\hat{\pi}^{2}/2)\right]\left(\beta+\beta^{2}+\beta^{3}+\ldots\right).$$

Substituting the result in equation (15) into equation (24) gives us the following cost of deviating:

$$(25)\quad C=\left(\frac{\beta}{1-\beta}\right)\left[\frac{b^{2}}{2a}-\frac{a\hat{\pi}^{2}}{2}\right].$$

We can plot the benefit and cost from deviating as a function of $\hat{\pi}$. First, we will deal with the benefit from deviating. From equation (23), we have

$$(26)\quad \partial B/\partial\hat{\pi}=a\hat{\pi}-b,$$

and

$$(27)\quad \partial^{2}B/\partial\hat{\pi}^{2}=a>0.$$

Thus B is a parabola that reaches a minimum at $\hat{\pi}=b/a$. From equation (23), at $\hat{\pi}=0$, $B=b^{2}/2a$. Finally, at its minimum at $\hat{\pi}=b/a$, $B=(b^{2}/2a)+(b^{2}/2a)-(b^{2}/a)=0$. B, the benefit from deviating as a function of $\hat{\pi}$, is plotted in both figures below.

Now dealing with the cost of deviation, we have from equation (25)

$$(28)\quad \partial C/\partial\hat{\pi}=-[\beta/(1-\beta)]a\hat{\pi},$$

and

$$(29)\quad \partial^{2}C/\partial\hat{\pi}^{2}=-[\beta/(1-\beta)]a<0.$$

Thus C is an inverted parabola that reaches a maximum at $\hat{\pi}=0$. From equation (25), the value of the cost of deviating at $\hat{\pi}=0$ is given by $C=[\beta/(1-\beta)](b^{2}/2a)$. In addition, at $\hat{\pi}=b/a$, $C=0$.

![Figure 12-14](../images/chapter12/fig12-14-12-19-benefit-cost.png)

*Benefit and cost of deviating as a function of $\hat{\pi}$: the case $\beta<1/2$ is on the left and the case $\beta>1/2$ on the right; the two curves cross at $\hat{\pi}_{1}=b/a$ and, for $\beta<1/2$, at $\hat{\pi}_{2}=b(1-2\beta)/a$ as well.*

The case of $\beta<1/2$, so that $\beta/(1-\beta)<1$, is depicted in the left-hand figure. The case of $\beta>1/2$, so that $\beta/(1-\beta)>1$, is depicted in the right-hand figure. We need to solve for the values of $\hat{\pi}$ where the benefit of deviating equals the cost of deviating. Setting the right-hand sides of equations (23) and (25) equal yields

$$(30)\quad \frac{b^{2}}{2a}+\frac{a\hat{\pi}^{2}}{2}-b\hat{\pi}=\frac{\beta}{1-\beta}\left[\frac{b^{2}}{2a}-\frac{a\hat{\pi}^{2}}{2}\right],$$

which implies that

$$(31)\quad \left(1+\frac{\beta}{1-\beta}\right)\frac{a\hat{\pi}^{2}}{2}-b\hat{\pi}+\left(1-\frac{\beta}{1-\beta}\right)\frac{b^{2}}{2a}=0,$$

or simply

$$(32)\quad \left(\frac{1}{1-\beta}\right)\frac{a\hat{\pi}^{2}}{2}-b\hat{\pi}+\left(\frac{1-2\beta}{1-\beta}\right)\frac{b^{2}}{2a}=0.$$

Multiplying both sides of equation (32) by $(1-\beta)2a$ gives us an equivalent condition for B = C:

$$(33)\quad a^{2}\hat{\pi}^{2}-2a(1-\beta)b\hat{\pi}+(1-2\beta)b^{2}=0.$$

Using the quadratic formula, we have

$$(34)\quad \hat{\pi}=\frac{2ab(1-\beta)\pm\sqrt{4a^{2}b^{2}(1-\beta)^{2}-4a^{2}b^{2}(1-2\beta)}}{2a^{2}}=\frac{2ab(1-\beta)\pm\sqrt{4a^{2}b^{2}\left[1-2\beta+\beta^{2}-1+2\beta\right]}}{2a^{2}}.$$

Some further algebra yields

$$(35)\quad \hat{\pi}=\frac{2ab(1-\beta)\pm 2ab\beta}{2a^{2}}=\frac{b(1-\beta)\pm b\beta}{a},$$

and thus finally

$$(36)\quad \hat{\pi}_{1}=\frac{b(1-\beta)+b\beta}{a}=\frac{b}{a},$$

and

$$(37)\quad \hat{\pi}_{2}=\frac{b(1-\beta)-b\beta}{a}=\frac{b(1-2\beta)}{a}.$$

These two values of $\hat{\pi}$ for which the benefit of deviating just equals the cost of deviating are depicted in the figures above. Note that for the case of $\beta>1/2$ - the figure on the right - $\hat{\pi}_{2}$ is negative and is thus not relevant. We can now interpret the figures.

For the case of $\beta>1/2$ - depicted in the figure on the right - the cost of deviating exceeds the benefit of deviating for any $\hat{\pi}$ such that $0\leq\hat{\pi}<b/a$. With these values of the parameters, the policymaker will choose not to deviate from $\pi=\hat{\pi}$. Right at $\hat{\pi}=b/a$, the policymaker is indifferent and in fact at $\hat{\pi}=b/a$, deviating is the same as producing $\pi=\hat{\pi}$. Finally, for any value of $\hat{\pi}>b/a$, the benefit of deviating exceeds the cost of deviating and hence the policymaker will in fact deviate from $\pi=\hat{\pi}$.

For the case of $\beta<1/2$ - depicted in the figure on the left - the cost of deviating exceeds the benefit of deviating for any value of $\hat{\pi}$ such that $[b(1-2\beta)]/a<\hat{\pi}<b/a$. With these values of the parameters, the policymaker will choose not to deviate from $\pi=\hat{\pi}$. Right at $\hat{\pi}=b/a$ and $\hat{\pi}=[b(1-2\beta)]/a$, the policymaker is indifferent. Finally, for any value of $\hat{\pi}<[b(1-2\beta)]/a$ or $\hat{\pi}>b/a$, the benefit of deviating exceeds the cost of deviating and hence the policymaker will in fact deviate from $\pi=\hat{\pi}$.

For the policymaker to set $\pi=0$ if $\hat{\pi}=0$, we would need the cost of deviating to exceed the benefit of deviating, evaluated at $\hat{\pi}=0$. From our earlier discussion, we know this will be true if $\beta>1/2$. Thus regardless of the values of $a$ and $b$, the policymaker will choose to set inflation to zero if $\hat{\pi}=0$ as long as the discount rate is greater than $1/2$.

## Problem 12.20

**(a)** We can use the same technique as in part (c) of the solution to Problem 12.19. We can examine the range of $\hat{\pi}$'s over which the cost of deviating from setting $\pi=\hat{\pi}$ exceeds the benefit of deviating. This gives the range of $\hat{\pi}$'s over which the policymaker chooses $\pi=\hat{\pi}$ each period. The benefit from deviating, B, is the same as it was in Problem 12.19. Thus we have

$$(1)\quad B=(b^{2}/2a)+(a\hat{\pi}^{2}/2)-b\hat{\pi}.$$

The cost of deviating in some period is that in the following period, $\pi^{e}=b/a$ rather than $\pi^{e}=\hat{\pi}$. As shown in part (a) of the solution to Problem 12.19, when $\pi^{e}=b/a$, the policymaker chooses $\pi=b/a$. Thus output is equal to $y^{n}$ in the following period. Since the policymaker chooses $\pi=\pi^{e}$ in the period after deviating, expected inflation reverts to $\pi^{e}=\hat{\pi}$ in all subsequent periods. Thus there is only a one-period cost to deviating. Specifically, the cost is that in the period after deviating, the value of the policymaker's objective function is $y^{n}-(b^{2}/2a)$ rather than $y^{n}-(a\hat{\pi}^{2}/2)$. Discounting that back to the period in which the deviation occurs yields the following cost, C:

$$(2)\quad C=\beta\left[y^{n}-(a\hat{\pi}^{2}/2)-y^{n}+(b^{2}/2a)\right]=\beta\left[(b^{2}/2a)-(a\hat{\pi}^{2}/2)\right].$$

We can now plot the benefit and cost of deviating as a function of $\hat{\pi}$. The benefit from deviating is the same as in Problem 12.19 and so we can concentrate on the cost. From equation (2):

$$(3)\quad \partial C/\partial\hat{\pi}=-\beta a\hat{\pi},$$

and

$$(4)\quad \partial^{2}C/\partial\hat{\pi}^{2}=-\beta a<0.$$

Thus C is an inverted parabola that reaches a maximum at $\hat{\pi}=0$. From equation (2), the value of the cost of deviating at $\hat{\pi}=0$ is given by $C=\beta(b^{2}/2a)<(b^{2}/2a)$ since $\beta<1$. The next step is to solve for the values of $\hat{\pi}$ where the benefit of deviating equals the cost of deviating. Setting the right-hand sides of equations (1) and (2) equal yields

$$(5)\quad \frac{b^{2}}{2a}+\frac{a\hat{\pi}^{2}}{2}-b\hat{\pi}=\frac{\beta b^{2}}{2a}-\frac{\beta a\hat{\pi}^{2}}{2},$$

which simplifies to

$$(6)\quad \frac{(1+\beta)a}{2}\hat{\pi}^{2}-b\hat{\pi}+\frac{(1-\beta)b^{2}}{2a}=0.$$

Multiplying both sides of equation (6) by 2a gives us the following equivalent condition for B = C:

$$(7)\quad (1+\beta)a^{2}\hat{\pi}^{2}-2ab\hat{\pi}+(1-\beta)b^{2}=0.$$

Using the quadratic formula gives us

$$(8)\quad \hat{\pi}=\frac{2ab\pm\sqrt{4a^{2}b^{2}-4a^{2}b^{2}(1+\beta)(1-\beta)}}{2a^{2}(1+\beta)}=\frac{2ab\pm\sqrt{4a^{2}b^{2}\left[1-1+\beta^{2}\right]}}{2a^{2}(1+\beta)}.$$

Some further algebra yields

$$(9)\quad \hat{\pi}=\frac{2ab\pm 2ab\beta}{2a^{2}(1+\beta)}=\frac{b(1\pm\beta)}{a(1+\beta)},$$

and thus finally

$$(10)\quad \hat{\pi}_{1}=\frac{b(1+\beta)}{a(1+\beta)}=\frac{b}{a},$$

and

$$(11)\quad \hat{\pi}_{2}=\frac{b(1-\beta)}{a(1+\beta)}.$$

![Figure 12-15](../images/chapter12/fig12-15-12-20-cost-shift.png)

*Benefit and cost of deviating as a function of $\hat{\pi}$ when the punishment lasts only one period: the two curves cross at $\hat{\pi}_{1}=b/a$ and at $\hat{\pi}_{2}=b(1-\beta)/[a(1+\beta)]$.*

From the figure at left, we can see that the cost of deviating from $\pi=\hat{\pi}$ exceeds the benefit from deviating for any $\hat{\pi}$ such that

$$(12)\quad b(1-\beta)/a(1+\beta)<\hat{\pi}<b/a.$$

With these values of the parameters, the policymaker will choose not to deviate. For any value of $\hat{\pi}$ greater than $b/a$ or less than $b(1-\beta)/[a(1+\beta)]$, the benefit from deviating exceeds the cost of deviating and hence the policymaker will in fact deviate from $\pi=\hat{\pi}$.

**(b)** Again, we will employ the same technique. The benefit from deviating remains the same; it is given by equation (1), $B=(b^{2}/2a)+(a\hat{\pi}^{2}/2)-b\hat{\pi}$.

We need to determine the cost of deviating for the policymaker. Suppose the policymaker deviates in some period t. Then in period $t+1$, $\pi_{t+1}^{e}=\pi_{0}>b/a$. We can also write this as $\pi_{t+1}^{e}=b/a+x$, $x>0$. The variable x captures the extent of the punishment for deviating. When the policymaker takes expected inflation as given, she chooses to set inflation equal to b/a. Thus, using the Lucas supply function, output in period $t+1$, the period after deviating, is

$$(13)\quad y_{t+1}=y^{n}+b[(b/a)-(b/a)-x]=y^{n}-bx.$$

Thus output is below the natural rate the period after deviating. The value of the policymaker's objective function in period $t+1$ is

$$(14)\quad w_{t+1}=y_{t+1}-(a\pi^{2}/2)=y^{n}-bx-(b^{2}/2a).$$

Thus the cost of deviating in period $t+1$ is that welfare is given by (14) rather than $y^{n}-(a\hat{\pi}^{2}/2)$. Discounting this back to period t, we have the cost in period $t+1$:

$$(15)\quad C_{t+1}=\beta[y^{n}-(a\hat{\pi}^{2}/2)-y^{n}+bx+(b^{2}/2a)],$$

or simply

$$(16)\quad C_{t+1}=\beta[bx-(a\hat{\pi}^{2}/2)+(b^{2}/2a)].$$

Now consider the situation in period $t+2$, two periods after a deviation. Expected inflation equals b/a. Taking expected inflation as given, the policymaker chooses to set inflation equal to b/a. Thus output is at the natural rate. The value of the policymaker's objective function in $t+2$ is

$$(17)\quad w_{t+2}=y_{t+2}-(a\pi^{2}/2)=y^{n}-(b^{2}/2a).$$

Thus the cost of deviating in period $t+2$ is that welfare is equal to $y^{n}-(b^{2}/2a)$ rather than $y^{n}-(a\hat{\pi}^{2}/2)$. Discounting this back to period t, we have the cost in period $t+2$:

$$(18)\quad C_{t+2}=\beta^{2}[y^{n}-(a\hat{\pi}^{2}/2)-y^{n}+(b^{2}/2a)]=\beta^{2}[(b^{2}/2a)-(a\hat{\pi}^{2}/2)].$$

In period $t+3$, since actual inflation last period was equal to expected inflation last period, expected inflation reverts to $\hat{\pi}$ and there is no further cost to the deviation in period t.

Thus the total cost of the deviation is

$$(19)\quad C=\beta[bx-(a\hat{\pi}^{2}/2)+(b^{2}/2a)]+\beta^{2}[(b^{2}/2a)-(a\hat{\pi}^{2}/2)],$$

or simply

$$(20)\quad C=\beta bx+\beta(1+\beta)[(b^{2}/2a)-(a\hat{\pi}^{2}/2)].$$

From equation (20),

$$(21)\quad \partial C/\partial\hat{\pi}=\beta(1+\beta)[-2a\hat{\pi}/2]=-\beta(1+\beta)a\hat{\pi},$$

and

$$(22)\quad \partial^{2}C/\partial\hat{\pi}^{2}=-\beta(1+\beta)a<0.$$

Thus C is an inverted parabola that reaches a maximum at $\hat{\pi}=0$. The value of the cost of deviating at $\hat{\pi}=0$ is given by $\beta bx+\beta(1+\beta)(b^{2}/2a)$. From earlier analysis, we know that the benefit of deviating at $\hat{\pi}=0$ is $b^{2}/2a$. Thus if the value of x, the excess punishment, is high enough, the cost of deviating at $\hat{\pi}=0$ will exceed the benefit and there can be an equilibrium with zero inflation. Specifically, we need the following condition to hold:

$$(23)\quad \beta bx+\beta(1+\beta)(b^{2}/2a)>b^{2}/2a,$$

or

$$(24)\quad \beta bx>(b^{2}/2a)[1-\beta(1+\beta)],$$

or simply

$$(25)\quad x>(b^{2}/2a)[1-\beta(1+\beta)]/\beta b.$$

We can determine the value of $\hat{\pi}$ at which C = 0. From equation (20), C = 0 when

$$(26)\quad \beta(1+\beta)[(a\hat{\pi}^{2}/2)-(b^{2}/2a)]=\beta bx,$$

which implies

$$(27)\quad (a\hat{\pi}^{2}/2)-(b^{2}/2a)=bx/(1+\beta),$$

and thus

$$(28)\quad \hat{\pi}^{2}=[2bx/a(1+\beta)]+(b^{2}/a^{2}).$$

Therefore C = 0 when

$$(29)\quad \hat{\pi}=\sqrt{\frac{2bx}{a(1+\beta)}+\frac{b^{2}}{a^{2}}}>\frac{b}{a}.$$

Thus the cost of deviating is equal to zero at a value of $\hat{\pi}$ greater than the one for which the benefit of deviating is equal to zero (which is $\hat{\pi}=b/a$). The values of $\hat{\pi}$ for which it is an equilibrium for the policymaker not to deviate are those - just as in part (a) - where the cost of deviating exceeds the benefit. The basic idea is that higher values of x lead to a wider range of $\hat{\pi}$'s for which the cost exceeds the benefit and thus a wider range of $\hat{\pi}$'s for which the policymaker does not deviate.

**(c)** As we have shown previously, if the policymaker takes expected inflation as given, she chooses inflation equal to b/a. Thus if $\pi^{e}=b/a$, the policymaker chooses $\pi=b/a$, so that the public's expectation is fulfilled and output is at the natural rate. There is no incentive for the policymaker to choose a different inflation rate and there is no incentive for the public to change its expectation of inflation and thus $\pi=\pi^{e}=b/a$ will be an equilibrium for any $a>0$, $b>0$.

## Problem 12.21

The key is to reason backward from the last period, which we will denote T. In that last period, the policymaker's choice of $\pi$ has no effect on next period's expected inflation; there is no next period. Thus the policymaker's problem in the final period is to take expected inflation as given and choose $\pi$ in order to maximize the period T objective function. From previous analysis in the solution to Problem 12.19, we know that the policymaker's choice of inflation in this type of situation is $\pi_{T}=b/a$. Since the public knows how the policymaker behaves, expected inflation also equals b/a and thus output equals $y^{n}$.

Now consider the situation in period $T-1$. The important point is that the policymaker knows her choice of $\pi_{T-1}$ will have no bearing on what happens the next and final period. Regardless of the level of $\pi$ she chooses in period $T-1$, expected inflation next period will be b/a, as described above. Since the policymaker's problem has no impact on the future, she chooses $\pi$, taking $\pi^{e}$ as given, to maximize the period $T-1$ objective function. Again, the optimal choice is $\pi_{T-1}=b/a$. The public knows this and so $\pi_{T-1}^{e}=b/a$ and thus output in period $T-1$ equals $y^{n}$.

Working backward, the same thing happens each period. The policymaker knows that expected inflation the following period will be b/a regardless of what she does this period. Thus she acts to maximize the one-period objective function and chooses $\pi=b/a$, which results in output equal to the natural rate. Therefore the unique equilibrium for all periods is $\pi_{t}^{e}=\pi_{t}=b/a$ and $y_{t}=y^{n}$.

## Problem 12.22

The politician faces the following problem, where E is defined as the probability of being reelected:

$$(1)\quad \max_{u_{1},u_{2}}E=\Pr[\pi_{2}+\beta u_{2}<K],$$

subject to

$$(2)\quad \pi_{t}=\pi_{t-1}-\alpha(u_{t}-u^{n})+\varepsilon_{t}^{s},$$

and

$$(3)\quad u_{L}\leq u_{t}\leq u_{H},$$

for $t=1,2$. Substituting equation (2) evaluated at $t=2$ into the probability that the politician is reelected yields

$$(4)\quad E=\Pr[\pi_{1}-\alpha(u_{2}-u^{n})+\varepsilon_{2}^{s}+\beta u_{2}<K].$$

We can rewrite equation (4) as

$$(5)\quad E=\Pr[\varepsilon_{2}^{s}<K-\pi_{1}-\alpha u^{n}+(\alpha-\beta)u_{2}].$$

The probability on the right-hand side of equation (5) is simply the cumulative distribution function of $\varepsilon_{2}^{s}$ evaluated at $K-\pi_{1}-\alpha u^{n}+(\alpha-\beta)u_{2}$ and so we can write the probability of being reelected as

$$(6)\quad E=F(K-\pi_{1}-\alpha u^{n}+(\alpha-\beta)u_{2}).$$

Note that the choice of $u_{2}$ does not depend on $\pi_{1}$, which in turn is a function of $u_{1}$. To see the way in which the probability of being reelected varies with the choice of $u_{1}$, take the derivative of E with respect to $u_{1}$:

$$(7)\quad \frac{\partial E}{\partial u_{1}}=f(K-\pi_{1}-\alpha u^{n}+(\alpha-\beta)u_{2})\left(-\frac{\partial\pi_{1}}{\partial u_{1}}\right),$$

where $f(\bullet)$ is the probability density function of $\varepsilon_{2}^{s}$. Since $\pi_{1}=\pi_{0}-\alpha(u_{1}-u^{n})+\varepsilon_{1}^{s}$, where $\pi_{0}$ is given, $\partial\pi_{1}/\partial u_{1}=-\alpha$. Thus we can write

$$(8)\quad \frac{\partial E}{\partial u_{1}}=\alpha f(K-\pi_{1}-\alpha u^{n}+(\alpha-\beta)u_{2})$$

Since $f(\bullet)\geq 0$, the derivative given in equation (8) is greater than or equal to zero. Thus picking a higher value for first-period unemployment can never reduce the probability of being reelected and might increase it. Thus it is optimal to pick the highest feasible level of unemployment in the first period, $u_{H}$.

Intuitively, since only second-period inflation and unemployment determine the probability of being reelected, the politician wants to face the best possible inflation-unemployment tradeoff in period 2. From equation (2), we can see that that is accomplished by having the lowest possible inflation rate in the previous period, period 1. That, in turn, is accomplished by having the highest possible unemployment rate in period 1.

## Problem 12.23

**(a)** Rearranging the relationship between output and inflation given by

$$(1)\quad y_{t}=y^{n}+b(\pi_{t}-E_{t-1}[\pi_{t}]),$$

to solve for $\pi_{t}$ gives us

$$(2)\quad \pi_{t}=(1/b)(y_{t}-y^{n})+E_{t-1}[\pi_{t}].$$

The liberal leader chooses $y_{t}$ to maximize $a_{L}y_{t}-\pi_{t}^{2}/2$ subject to inflation being determined by equation (2). The first-order condition is

$$(3)\quad a_{L}-\pi_{t}\frac{\partial\pi_{t}}{\partial y_{t}}=0.$$

From equation (2), taking $E_{t-1}[\pi_{t}]$ as given, the derivative of $\pi_{t}$ with respect to $y_{t}$ is $(1/b)$. Substituting that fact, as well as equation (2), into the first-order condition gives us

$$(4)\quad a_{L}-[(1/b)(y_{t}-y^{n})+E_{t-1}[\pi_{t}]](1/b)=0.$$

Equation (4) can be rewritten as

$$(5)\quad (1/b)(y_{t}-y^{n})+E_{t-1}[\pi_{t}]=ba_{L}.$$

Solving equation (5) for $y_{t}$ gives us

$$(6)\quad (1/b)y_{t}=(1/b)y^{n}+ba_{L}-E_{t-1}[\pi_{t}],$$

and multiplying both sides of equation (6) by $b$ yields

$$(7)\quad y_{t}^{L}=y^{n}+b^{2}a_{L}-bE_{t-1}[\pi_{t}].$$

Equation (7) gives the value of output that a liberal leader will choose.

An analogous exercise would allow us to derive the following expression for the level of output chosen by a conservative leader:

$$(8)\quad y_{t}^{C}=y^{n}+b^{2}a_{C}-bE_{t-1}[\pi_{t}].$$

**(b)** Substitute the liberal's choice for output into equation (2) to obtain

$$(9)\quad \pi_{t}=(1/b)(y^{n}+b^{2}a_{L}-bE_{t-1}[\pi_{t}]-y^{n})+E_{t-1}[\pi_{t}]$$

Thus the inflation rate with a liberal leader is given by

$$(10)\quad \pi_{t}^{L}=ba_{L}.$$

Similarly, the inflation rate with a conservative leader is

$$(11)\quad \pi_{t}^{C}=ba_{C}.$$

Individuals know this is how the leaders will behave in period 1. Since the public knows that the probability of a liberal leader is $p$, and the probability of a conservative leader is $(1-p)$, the expected value of inflation in period 1 is a weighted average of the two possible inflation rates given by (10) and (11), where the probabilities serve as weights. That is,

$$(12)\quad E_{0}[\pi_{1}]=pba_{L}+(1-p)ba_{C}=b[pa_{L}+(1-p)a_{C}].$$

To determine output in period 1 under a liberal leader, substitute equation (12) into equation (7):

$$(13)\quad y_{1}^{L}=y^{n}+b^{2}a_{L}-bE_{0}[\pi_{1}]=y^{n}+b^{2}a_{L}-b^{2}[pa_{L}+(1-p)a_{C}].$$

Equation (13) can be rearranged to obtain

$$(14)\quad y_{1}^{L}=y^{n}+b^{2}a_{L}(1-p)-b^{2}(1-p)a_{C},$$

or simply

$$(15)\quad y_{1}^{L}=y^{n}+b^{2}(1-p)[a_{L}-a_{C}].$$

To determine output in period 1 under a conservative leader, substitute equation (12) into equation (8):

$$(16)\quad y_{1}^{C}=y^{n}+b^{2}a_{C}-bE_{0}[\pi_{1}]=y^{n}+b^{2}a_{C}-b^{2}[pa_{L}+(1-p)a_{C}].$$

Equation (16) can be rearranged to obtain

$$(17)\quad y_{1}^{C}=y^{n}-b^{2}[pa_{L}-pa_{C}],$$

or simply

$$(18)\quad y_{1}^{C}=y^{n}-b^{2}p[a_{L}-a_{C}].$$

Since $a_{L}>a_{C}>0$, output and inflation are higher in period 1 under a liberal leader than they are under a conservative leader.

**(c)** In period 1, the public knows for certain who the leader will be in period 2. Thus if a liberal is in power, the public expects inflation in period 2 to equal $ba_{L}$; similarly, if a conservative is in power, the public expects inflation in period 2 to equal $ba_{C}$.

The leaders continue to maximize their objective function, taking expected inflation as given. Thus, from equation (7), the liberal leader's choice of $y_{2}$ is given by

$$(19)\quad y_{2}^{L}=y^{n}+b^{2}a_{L}-bE_{1}[\pi_{2}].$$

Substituting the fact that $E_{1}[\pi_{2}]=ba_{L}$ if there is a liberal leader gives us

$$(20)\quad y_{2}^{L}=y^{n}+b^{2}a_{L}-b^{2}a_{L}.$$

And thus period-2 output under a liberal leader is simply

$$(21)\quad y_{2}^{L}=y^{n}.$$

Similarly, from equation (8), the conservative leader's choice of $y_{2}$ is given by

$$(22)\quad y_{2}^{C}=y^{n}+b^{2}a_{C}-bE_{1}[\pi_{2}].$$

Substituting the fact that $E_{1}[\pi_{2}]=ba_{C}$ if there is a conservative leader gives us

$$(23)\quad y_{2}^{C}=y^{n}+b^{2}a_{C}-b^{2}a_{C}.$$

And thus period-2 output under a conservative leader is also given by

$$(24)\quad y_{2}^{C}=y^{n}.$$

Without the uncertainty about who the leader will be, output will not deviate from potential.

## Problem 12.24

We can focus on a situation in which $g_{M}$, $\pi$, $i$, and $r$ are constant and in which $\pi^{e}=\pi$. Although not technically correct - since $Y$ and thus $M/P$ are growing - we will refer to such a situation as a steady state in what follows. Under these assumptions, it is therefore reasonable to assume that output, and the real interest rate are unaffected by the rate of money growth and that actual and expected inflation are equal. Taking the exponential function of both sides of the money demand function, which is given by $\ln(M(t)/P(t))=a-bi+\ln Y(t)$, yields

$$(1)\quad M(t)/P(t)=e^{a-bi}Y(t).$$

The nominal interest rate is given by $i=r+\pi^{e}$. In steady state, $\pi^{e}$ and $r$ are constant and thus so is the nominal interest rate. Thus in steady state, the quantity of real balances must grow at the same rate as $Y(t)$. In other words, $\dot{M}(t)/M(t)-\dot{P}(t)/P(t)=g_{Y}$. Solving for inflation yields

$$(2)\quad \pi=g_{M}-g_{Y},$$

where $g_{M}$ is the growth rate of the nominal money stock. This means that the nominal interest rate in steady state is given by

$$(3)\quad i=\bar{r}+\pi=\bar{r}+g_{M}-g_{Y},$$

where we have used the fact that actual and expected inflation are equal. Substituting equation (3) into equation (1) gives steady-state real balances:

$$(4)\quad M(t)/P(t)=e^{a}e^{-b(\bar{r}+g_{M}-g_{Y})}Y(t).$$

Seignorage is given by

$$(5)\quad S(t)=\frac{\dot{M}(t)}{P(t)}=\frac{\dot{M}(t)}{M(t)}\frac{M(t)}{P(t)}=g_{M}\frac{M(t)}{P(t)}.$$

Substituting equation (4) into equation (5) gives steady-state seignorage:

$$(6)\quad S(t)=g_{M}e^{a}e^{-b(\bar{r}+g_{M}-g_{Y})}Y(t)=Cg_{M}e^{-bg_{M}}Y(t),$$

where $C\equiv e^{a}e^{-b(\bar{r}-g_{Y})}$. We need to find the choice of nominal money growth, $g_{M}$, that maximizes steady-state seignorage. Again, we are assuming that output is unaffected by money growth. The first-order condition is

$$(7)\quad \partial S(t)/\partial g_{M}=Ce^{-bg_{M}}Y(t)-bCg_{M}e^{-bg_{M}}Y(t)=0,$$

which simplifies to

$$(8)\quad 1-bg_{M}=0.$$

Thus seignorage is maximized when money growth is given by

$$(9)\quad g_{M}=1/b.$$

From equation (2), we know that $\pi=g_{M}-g_{Y}$ and thus the rate of inflation that maximizes seignorage is

$$(10)\quad \pi=(1/b)-g_{Y}.$$

Equation (10) implies that the higher is the growth rate of real output, the lower is the rate of inflation that maximizes steady-state seignorage.

## Problem 12.25

**(a)** Desired real money holdings are given by

$$(1)\quad m(t)=Ce^{-b\pi^{e}(t)}.$$

The assumption is that expected inflation adjusts gradually toward actual inflation. Specifically, our assumption is

$$(2)\quad \dot{\pi}^{e}(t)=\beta[\pi(t)-\pi^{e}(t)].$$

As usual, seignorage is given by $\dot{M}(t)/P(t)$ or equivalently $[\dot{M}(t)/M(t)][M(t)/P(t)]$. Assuming that the nominal money supply is growing at rate $g_{M}(t)$, we can write seignorage as

$$(3)\quad S(t)=g_{M}(t)m(t).$$

To see the dynamics of inflation and money holdings formally, note that the growth rate of real money, $\dot{m}(t)/m(t)$, equals the growth rate of nominal money, $g_{M}(t)$, minus the rate of inflation, $\pi(t)$. Rewriting this as an equation for inflation gives us

$$(4)\quad \pi(t)=g_{M}(t)-[\dot{m}(t)/m(t)].$$

Define $G$ as the amount of real purchases that the government needs to finance with seignorage. Thus from equation (3), we have

$$(5)\quad g_{M}(t)=G/m(t).$$

Taking the time derivative of both sides of equation (1) yields

$$(6)\quad \dot{m}(t)=-b\dot{\pi}^{e}(t)Ce^{-b\pi^{e}(t)}.$$

Dividing both sides of equation (6) by $m(t)$ gives us

$$(7)\quad \dot{m}(t)/m(t)=-b\dot{\pi}^{e}(t).$$

Substituting equations (5) and (7) into equation (4) yields

$$(8)\quad \pi(t)=\frac{G}{m(t)}+b\dot{\pi}^{e}(t).$$

Substituting equation (8) into equation (2) gives us

$$(9)\quad \dot{\pi}^{e}(t)=\beta\left[\frac{G}{m(t)}+b\dot{\pi}^{e}(t)-\pi^{e}(t)\right].$$

Collecting the terms in $\dot{\pi}^{e}(t)$ yields

$$(10)\quad \dot{\pi}^{e}(t)[1-\beta b]=\beta\left[\frac{G}{m(t)}-\pi^{e}(t)\right],$$

and thus

$$(11)\quad \dot{\pi}^{e}(t)=\frac{\beta}{1-\beta b}\left[\frac{G-\pi^{e}(t)m(t)}{m(t)}\right].$$

**(b)** The assumption that $G>S^{*}$ (where $S^{*}$ represents the maximum steady-state value of seignorage) is equivalent to $G>\pi^{e}m$ for all possible values of $\pi^{e}$. Thus since $\beta b<1$, the right-hand side of equation (11) is everywhere positive: regardless of where it starts, expected inflation grows without bound. To examine the nature of the phase diagram, substitute $m(t)=Ce^{-b\pi^{e}(t)}$ into equation (11):

$$(12)\quad \dot{\pi}^{e}(t)=\frac{\beta G}{(1-\beta b)Ce^{-b\pi^{e}(t)}}-\frac{\beta}{1-\beta b}\pi^{e}(t).$$

The following derivatives will be useful:

$$(13)\quad \frac{\mathrm{d}\dot{\pi}^{e}(t)}{\mathrm{d}\pi^{e}(t)}=\frac{\beta bGe^{b\pi^{e}(t)}}{(1-\beta b)C}-\frac{\beta}{1-\beta b},$$

and

$$(14)\quad \frac{\mathrm{d}^{2}\dot{\pi}^{e}(t)}{\mathrm{d}\pi^{e}(t)^{2}}=\frac{\beta b^{2}Ge^{b\pi^{e}(t)}}{(1-\beta b)C}>0.$$

By setting the right-hand side of equation (13) equal to zero, it is straightforward to show that $\pi^{e}(t)$ reaches a minimum at $\pi^{e}(t)=[\ln(C/bG)]/b$. Thus the phase diagram has the shape depicted in the figure at right. From equation (1), and since $\pi^{e}$ rises without bound, the real money stock is continually falling. If $m(t)$ is continually falling, then from equation (3), it must be the case that the growth rate of the nominal money supply, $g_{M}(t)$, is continually rising if the government is to obtain $G$ in seignorage.

![Figure 12-16](../images/chapter12/fig12-16-12-25b-phase-positive.png)

*Phase diagram for $\dot{\pi}^{e}(t)$ as a function of $\pi^{e}(t)$ in the case $G>S^{*}$: the schedule is U-shaped and lies everywhere above the axis, so that expected inflation rises without bound whatever its starting value.*

**(c)** Now consider the case of $G<S^{*}$. The left-hand figure below reproduces Figure 12.12 from the text. It depicts the amount of seignorage the government can obtain in steady state as a function of the growth rate of the nominal money supply. In the case of $G<S^{*}$, there are two possible growth rates of the nominal money supply, labeled $g_{1}$ and $g_{2}$ in the figure, consistent with raising the amount $G$ in seignorage. Recall that in a steady state, expected inflation equals actual inflation which in turn equals the constant growth rate of the nominal money supply. Thus, by assumption, $\pi^{e}(t)m(t)=G$ at $\pi^{e}(t)=g_{1}$ and $\pi^{e}(t)=g_{2}$. From equation (11) then, $\dot{\pi}^{e}(t)=0$ at $\pi^{e}(t)=g_{1}$ and $\pi^{e}(t)=g_{2}$. From the figure on the left, when $g_{1}<\pi^{e}(t)<g_{2}$, we have $\pi^{e}(t)m(t)>G$ and thus $\dot{\pi}^{e}(t)<0$. Otherwise, $\pi^{e}(t)m(t)<G$ and thus $\dot{\pi}^{e}(t)<0$. Putting all this information together gives us the phase diagram depicted on the right. The low-inflation steady state with $\pi^{e}(t)=\pi(t)=g_{1}$ is stable and the high-inflation steady state with $\pi^{e}(t)=\pi(t)=g_{2}$ is unstable.

![Figure 12-17](../images/chapter12/fig12-17-12-25c-seigniorage-phase.png)

*Steady-state seignorage and the phase diagram in the case $G<S^{*}$: the left-hand panel plots the seignorage $S(t)$ the government obtains as a function of the money growth rate $g_{M}(t)$, with maximum $S^{*}$ and the two growth rates $g_{1}$ and $g_{2}$ that raise $G$; the right-hand panel is the corresponding phase diagram, in which $g_{1}$ is a stable steady state and $g_{2}$ an unstable one.*
