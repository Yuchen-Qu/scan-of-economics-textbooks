---
title: "Solutions to Chapter 7"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "150-170"
printed_pages: "7-1–7-21"
transcribed: "2026-12-01"
---

# SOLUTIONS TO CHAPTER 7

## Problem 7.1

When t is even, the price level is given by

$$(1)\quad p_t=fp_t^{1}+(1-f)p_t^{2},$$

where $p_t^{1}$ denotes the price set for t by the fraction f of firms who set their prices in the odd period t - 1, and $p_t^{2}$ denotes the price set for t by the fraction (1 - f) of firms who set their prices in the even period t - 2. Now, $p_t^{1}$ equals the expectation as of period t - 1 of $p_t^{*}$ and thus

$$(2)\quad p_t^{1}=E_{t-1}p_t^{*}=E_{t-1}[\phi m_t+(1-\phi)p_t].$$

Substituting equation (1) into equation (2) and using the fact that $p_t^{2}$ is already known when $p_t^{1}$ is set and is thus not uncertain, yields

$$(3)\quad p_t^{1}=\phi E_{t-1}m_t+(1-\phi)[fp_t^{1}+(1-f)p_t^{2}].$$

Some simple algebra allows us to solve for $p_t^{1}$:

$$(4)\quad p_t^{1}=\frac{\phi}{1-(1-\phi)f}E_{t-1}m_t+\frac{(1-\phi)(1-f)}{1-(1-\phi)f}p_t^{2}.$$

Now, $p_t^{2}$ equals the expectation as of period t - 2 of $p_t^{*}$ and thus

$$(5)\quad p_t^{2}=E_{t-2}p_t^{*}=E_{t-2}[\phi m_t+(1-\phi)p_t].$$

Substituting equation (1) into equation (5) yields

$$(6)\quad p_t^{2}=\phi E_{t-2}m_t+(1-\phi)[fE_{t-2}p_t^{1}+(1-f)p_t^{2}].$$

We need to find $E_{t-2}p_t^{1}$. Since the left- and right-hand sides of equation (4) are equal and since expectations are rational, the expectation as of period t - 2 of these two expressions must be equal. That is, we have

$$(7)\quad E_{t-2}p_t^{1}=\frac{\phi}{1-(1-\phi)f}E_{t-2}m_t+\frac{(1-\phi)(1-f)}{1-(1-\phi)f}p_t^{2},$$

where we have used the law of iterated projections so that $E_{t-2}E_{t-1}m_t=E_{t-2}m_t$. Substituting equation (7) into equation (6) yields

$$(8)\quad p_t^{2}=\phi E_{t-2}m_t+(1-\phi)\left[\frac{\phi f}{1-(1-\phi)f}E_{t-2}m_t+\frac{(1-\phi)(1-f)f}{1-(1-\phi)f}p_t^{2}+(1-f)p_t^{2}\right].$$

Collecting terms gives us

$$(9)\quad p_t^{2}=\left[\frac{\phi-\phi(1-\phi)f+(1-\phi)\phi f}{1-(1-\phi)f}\right]E_{t-2}m_t+(1-\phi)\left[\frac{(1-\phi)(1-f)f+(1-f)-(1-\phi)(1-f)f}{1-(1-\phi)f}\right]p_t^{2},$$

which simplifies to

$$(10)\quad p_t^{2}=\frac{\phi}{1-(1-\phi)f}E_{t-2}m_t+\frac{(1-\phi)(1-f)}{1-(1-\phi)f}p_t^{2}.$$

Collecting the terms in $p_t^{2}$ gives us

$$(11)\quad \left[\frac{1-(1-\phi)f-(1-\phi)(1-f)}{1-(1-\phi)f}\right]p_t^{2}=\frac{\phi}{1-(1-\phi)f}E_{t-2}m_t,$$

or simply

$$(12)\quad \frac{\phi}{1-(1-\phi)f}p_t^{2}=\frac{\phi}{1-(1-\phi)f}E_{t-2}m_t.$$

And thus the price set in period t - 2 is given by

$$(13)\quad p_t^{2}=E_{t-2}m_t.$$

Now to solve for the price set for t by those setting price in t - 1, substitute equation (13) into equation (4):

$$(14)\quad p_t^{1}=\frac{\phi}{1-(1-\phi)f}E_{t-1}m_t+\frac{(1-\phi)(1-f)}{1-(1-\phi)f}E_{t-2}m_t.$$

Adding and subtracting $E_{t-2}m_t$ to the right-hand side of equation (14) yields

$$(15)\quad p_t^{1}=E_{t-2}m_t+\frac{\phi}{1-(1-\phi)f}E_{t-1}m_t+\left[\frac{(1-\phi)(1-f)-1+(1-\phi)f}{1-(1-\phi)f}\right]E_{t-2}m_t.$$

Since $(1-\phi)(1-f)-1+(1-\phi)f=-(1-\phi)f+(1-\phi)-1+(1-\phi)f=-\phi$, equation (15) can be rewritten as

$$(16)\quad p_t^{1}=E_{t-2}m_t+\frac{\phi}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t).$$

To get an expression for the aggregate price level, substitute the formulas for $p_t^{1}$ and $p_t^{2}$, equations (16) and (13), into equation (1):

$$(17)\quad p_t=f\left[E_{t-2}m_t+\frac{\phi}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t)\right]+(1-f)E_{t-2}m_t.$$

Simplifying yields

$$(18)\quad p_t=E_{t-2}m_t+\frac{\phi f}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t).$$

To solve for output in period t, substitute equation (18) into the expression for aggregate demand, $y_t=m_t-p_t$:

$$(19)\quad y_t=m_t-E_{t-2}m_t-\frac{\phi f}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t).$$

Collecting the terms in $E_{t-2}m_t$ as well as adding and subtracting $E_{t-1}m_t$ to the right-hand side of equation (19) gives us

$$(20)\quad y_t=m_t-E_{t-1}m_t+\left[\frac{\phi f-1+(1-\phi)f}{1-(1-\phi)f}\right]E_{t-2}m_t+\left[\frac{1-(1-\phi)f-\phi f}{1-(1-\phi)f}\right]E_{t-1}m_t.$$

Since $\phi f-1+(1-\phi)f=-(1-f)$ and $1-(1-\phi)f-\phi f=(1-f)$, equation (20) can be rewritten as

$$(21)\quad y_t=\frac{(1-f)}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t)+(m_t-E_{t-1}m_t).$$

Equations (18) and (21) give equilibrium price and output for an even period.

The analysis for the case of t odd is identical to the preceding analysis, except that the roles of f and (1 - f) are reversed. Thus derivations analogous to those used to obtain (18) and (21) yield

$$(22)\quad p_t=E_{t-2}m_t+\frac{\phi(1-f)}{1-(1-\phi)(1-f)}(E_{t-1}m_t-E_{t-2}m_t),$$

and

$$(23)\quad y_t=\frac{f}{1-(1-\phi)(1-f)}(E_{t-1}m_t-E_{t-2}m_t)+(m_t-E_{t-1}m_t).$$

Equations (22) and (23) give equilibrium price and output for an odd period.

## Problem 7.2

We will deal first with firms that set price in odd periods. Suppose that period t is an even period. Then $p_{it}$ is the price set for an even period by a firm that sets prices in odd periods and $p_{it+1}$ is the price set for an odd period by a firm that sets prices in odd periods. From equation (16) in the solution to Problem 7.1, $p_{it}$ is given by

$$(1)\quad p_{it}=E_{t-2}m_t+\frac{\phi}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t).$$

With the assumption that m is a random walk, we have $E_{t-2}m_t=m_{t-2}$ and $E_{t-1}m_t=m_{t-1}$. Thus

$$(2)\quad p_{it}=m_{t-2}+\frac{\phi}{1-(1-\phi)f}(m_{t-1}-m_{t-2}).$$

As usual, the optimal price for period t is given by

$$(3)\quad p_t^{*}=\phi m_t+(1-\phi)p_t.$$

From equation (18) in the solution to Problem 7.1, the aggregate price level in an even period is

$$(4)\quad p_t=E_{t-2}m_t+\frac{\phi f}{1-(1-\phi)f}(E_{t-1}m_t-E_{t-2}m_t).$$

Again, since m follows a random walk, this is equivalent to

$$(5)\quad p_t=m_{t-2}+\frac{\phi f}{1-(1-\phi)f}(m_{t-1}-m_{t-2}).$$

Substituting equation (5) into equation (3) yields the optimal price in period t:

$$(6)\quad p_t^{*}=\phi m_t+(1-\phi)m_{t-2}+\frac{(1-\phi)\phi f}{1-(1-\phi)f}(m_{t-1}-m_{t-2}).$$

Thus, the amount of profit a firm expects to lose in period t is proportional to $E_t[(p_{it}-p_t^{*})^{2}]$ or

$$E_t\left[\left(m_{t-2}+\frac{\phi}{1-(1-\phi)f}(m_{t-1}-m_{t-2})-\phi m_t-(1-\phi)m_{t-2}+\frac{(1-\phi)\phi f}{1-(1-\phi)f}(m_{t-1}-m_{t-2})\right)^{2}\right]$$

Collecting terms yields

$$(7)\quad E_t[(p_{it}-p_t^{*})^{2}]=E_t\left[\left(-\phi m_t+\frac{\phi[1-(1-\phi)f]}{1-(1-\phi)f}(m_{t-1}-m_{t-2})+\phi m_{t-2}\right)^{2}\right].$$

Simplifying gives us

$$(8)\quad E_t[(p_{it}-p_t^{*})^{2}]=E_t[(-\phi m_t+\phi m_{t-1}-\phi m_{t-2}+\phi m_{t-2})^{2}],$$

or

$$(9)\quad E_t[(p_{it}-p_t^{*})^{2}]=\phi^{2}E_t[(m_{t-1}-m_t)^{2}].$$

Now, the price set for an odd period by a firm that sets prices in odd periods is given by

$$(9)\quad p_{it+1}=E_{t-1}m_{t+1}.$$

Since m follows a random walk, $E_{t-1}m_{t+1}=m_{t-1}$ and thus

$$(10)\quad p_{it+1}=m_{t-1}.$$

The optimal price for period t+1 is given by

$$(11)\quad p_{t+1}^{*}=\phi m_{t+1}+(1-\phi)p_{t+1}.$$

From equation (22) in the solution to Problem 7.1, the aggregate price level in an odd period is

$$(12)\quad p_{t+1}=E_{t-1}m_{t+1}+\frac{\phi(1-f)}{1-(1-\phi)(1-f)}(E_t m_{t+1}-E_{t-1}m_{t+1}).$$

Since $E_{t-1}m_{t+1}=m_{t-1}$ and $E_t m_{t+1}=m_t$, we have

$$(13)\quad p_{t+1}=m_{t-1}+\frac{\phi(1-f)}{1-(1-\phi)(1-f)}(m_t-m_{t-1}).$$

Substituting equation (13) into equation (11) yields the optimal price in period t + 1:

$$(14)\quad p_{t+1}^{*}=\phi m_{t+1}+(1-\phi)m_{t-1}+\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}(m_t-m_{t-1}).$$

Thus the amount of profit a firm expects to lose in period t +1 is proportional to

$$(15)\quad E_t[(p_{it+1}-p_{t+1}^{*})^{2}]=E_t\left[\left(m_{t-1}-\phi m_{t+1}-(1-\phi)m_{t-1}-\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}(m_t-m_{t-1})\right)^{2}\right].$$

Collecting terms gives us

$$(16)\quad E_t[(p_{it+1}-p_{t+1}^{*})^{2}]=E_t\left[\left(\phi(m_{t-1}-m_{t+1})+\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}(m_{t-1}-m_t)\right)^{2}\right].$$

Expanding the right-hand side of equation (16) yields

$$(17)\quad \begin{aligned}E_t[(p_{it+1}-p_{t+1}^{*})^{2}]={}&\phi^{2}E_t[(m_{t-1}-m_{t+1})^{2}]+\frac{2\phi(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}E_t[(m_{t-1}-m_{t+1})(m_{t-1}-m_t)]+\\&\left[\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}\right]^{2}E_t[(m_{t-1}-m_t)^{2}].\end{aligned}$$

Since m follows a random walk, we have $E_t[(m_{t-1}-m_{t+1})(m_{t-1}-m_t)]=E_t[m_{t-1}-m_{t+1}]E_t[m_{t-1}-m_t]=(m_{t-1}-m_t)(m_{t-1}-m_{t-1})=0$. Thus, the second term on the right-hand side of equation (17) is equal to 0. Using this fact, we can add equations (8) and (17). Thus, the total amount of profit a firm setting prices in odd periods expects to lose is proportional to $E_t[(p_{it}-p_t^{*})^{2}]+E_t[(p_{it+1}-p_{t+1}^{*})^{2}]$ or

$$(18)\quad \text{Exp. Loss}_{\text{odd}}=\phi^{2}E_t[(m_{t-1}-m_t)^{2}]+\phi^{2}E_t[(m_{t-1}-m_{t+1})^{2}]+\left[\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}\right]^{2}E_t[(m_{t-1}-m_t)^{2}].$$

Now we will deal with firms that set price in even periods. When period t is an odd period, analysis parallel to that used to derive (8) shows that the amount of profit a firm expects to lose in period t + 1 is proportional to

$$(19)\quad E_t(p_{it}-p_t^{*})^{2}=\phi^{2}E_t(m_{t-1}-m_t)^{2}.$$

Analysis parallel to that used to derive (17) shows that the amount of profit a firm expects to lose in period t + 1 is proportional to

$$(20)\quad \begin{aligned}E_t[(p_{it+1}-p_{t+1}^{*})^{2}]={}&\phi^{2}E_t[(m_{t-1}-m_{t+1})^{2}]+\frac{2\phi(1-\phi)\phi f}{1-(1-\phi)f}E_t[(m_{t-1}-m_{t+1})(m_{t-1}-m_t)]+\\&\left[\frac{(1-\phi)\phi f}{1-(1-\phi)f}\right]^{2}E_t[(m_{t-1}-m_t)^{2}].\end{aligned}$$

Note that this is identical to (17) except that the roles of f and (1 - f) are reversed. Proceeding as above, since m follows a random walk, we have $E_t[(m_{t-1}-m_{t+1})(m_{t-1}-m_t)]=E_t[m_{t-1}-m_{t+1}]E_t[m_{t-1}-m_t]=(m_{t-1}-m_t)(m_{t-1}-m_{t-1})=0$. Thus, the second term on the right-hand side of equation (20) is equal to 0. Using this fact, we can add equations (19) and (20). Thus, the total amount of profit a firm setting prices in even periods expects to lose is proportional to $E_t[(p_{it}-p_t^{*})^{2}]+E_t[(p_{it+1}-p_{t+1}^{*})^{2}]$ or

$$(21)\quad \text{Exp. Loss}_{\text{even}}=\phi^{2}E_t[(m_{t-1}-m_t)^{2}]+\phi^{2}E_t[(m_{t-1}-m_{t+1})^{2}]+\left[\frac{(1-\phi)\phi f}{1-(1-\phi)f}\right]^{2}E_t[(m_{t-1}-m_t)^{2}].$$

We need to compare the right-hand sides of equations (18) and (21). Recall that f is the fraction of firms that set prices in odd periods. Note that with $f<1/2$ – more firms setting prices in even periods than in odd periods – we have $(1-f)>f$. Using this and the fact that $\phi<1$, we can say that

$$(22)\quad \left[\frac{(1-\phi)\phi(1-f)}{1-(1-\phi)(1-f)}\right]^{2}>\left[\frac{(1-\phi)\phi f}{1-(1-\phi)f}\right]^{2},$$

since $(1-\phi)\phi(1-f)>(1-\phi)\phi f$ and $1-(1-\phi)(1-f)<1-(1-\phi)f$.

Thus the right-hand side of equation (18) is greater than the right-hand side of equation (21). This means that the profit a firm expects to lose if it sets prices in odd periods exceeds the profit a firm expects to lose if it sets prices in even periods. Thus it is not optimal to set prices in odd periods and firms would like to switch to setting prices in even periods. This means that with $\phi<1$, if we start with $f<1/2$, we would expect to see f go to zero; no firms will set price in odd periods.

By reasoning analogous to that above, we could show that if $f>1/2$, the inequality in (22) is reversed. Firms setting prices in even periods expect to lose more than firms setting prices in odd periods. Thus it is not optimal to set price in even periods and firms would like to switch to setting prices in odd periods. This means that with $\phi<1$, if we start with $f>1/2$, we would expect to see f go to one; all firms will set price in odd periods.

Thus if $\phi<1$, staggered price setting with f = 1/2 is not a stable equilibrium. If the economy starts with anything other than f = 1/2, staggered price setting will not prevail. The economy will move to a situation in which all firms set price in the same period.

## Problem 7.3

**(a)** The representative individual will set her price equal to the average of the optimal price for t and the expected optimal price for t + 1. Thus

$$(1)\quad x_t=(p_t^{*}+E_t p_{t+1}^{*})/2.$$

Since $p_t^{*}=\phi m_t+(1-\phi)p_t$ and this holds for all periods, we have

$$(2)\quad x_t=[(\phi m_t+(1-\phi)p_t)+(\phi E_t m_{t+1}+(1-\phi)E_t p_{t+1})]/2.$$

**(b)** With synchronization, $p_t=x_t$ and $p_{t+1}=x_t$ and thus

$$(3)\quad x_t=[(\phi m_t+(1-\phi)x_t)+(\phi E_t m_{t+1}+(1-\phi)x_t)]/2.$$

Simplifying yields

$$(4)\quad x_t=[2(1-\phi)x_t+\phi(m_t+E_t m_{t+1})]/2.$$

Collecting the terms in $x_t$ yields

$$(5)\quad [1-(1-\phi)]x_t=\phi(m_t+E_t m_{t+1})/2,$$

and thus

$$(6)\quad x_t=(m_t+E_t m_{t+1})/2.$$

Firms set their price equal to the average of this period's value of m and the expected value of next period's value of m.

**(c)** Substitute $p_t=x_t=(m_t+E_t m_{t+1})/2$ into the aggregate demand equation to obtain

$$(7)\quad y_t=m_t-(m_t+E_t m_{t+1})/2.$$

Simplifying gives us

$$(8)\quad y_t=(m_t-E_t m_{t+1})/2.$$

Assuming that m follows a random walk so that $E_t m_{t+1}=m_t$, we have

$$(9)\quad y_t=(m_t-m_t)/2,$$

or simply

$$(10)\quad y_t=0.$$

Now, substituting $p_{t+1}=x_t=(m_t+E_t m_{t+1})/2$ into the aggregate demand equation for period t + 1 gives us

$$(11)\quad y_{t+1}=m_{t+1}-[(m_t+E_t m_{t+1})/2].$$

Assuming that m follows a random walk so that $E_t m_{t+1}=m_t$, we have

$$(12)\quad y_{t+1}=m_{t+1}-(m_t+m_t)/2,$$

or simply

$$(13)\quad y_{t+1}=m_{t+1}-m_t.$$

The central result of the Taylor model does not continue to hold. Nominal disturbances that occur in periods when firms are not setting prices feed through one-for-one into output; see equation (13). However, once firms set prices again, output returns to its normal value of 0; see equation (10).

Intuitively, we have removed the mechanism by which the Taylor model generates long-lasting effects of nominal disturbances. In the Taylor model, once firms get to adjust price, they do not adjust fully to a nominal disturbance because they know that not all firms are adjusting at that time. Thus fully adjusting will change their relative price, which they are reluctant to do. But here, firms know that all firms are also adjusting their price at the same time. Thus firms' real prices will not change if they fully adjust and thus they do so.

## Problem 7.4

The price set by firms in period t is

$$(1)\quad x_t=(p_t^{*}+E_t p_{t+1}^{*})/2=[(\phi m_t+(1-\phi)p_t)+(\phi E_t m_{t+1}+(1-\phi)E_t p_{t+1})]/2,$$

where we have used the fact that $p^{*}=\phi m+(1-\phi)p$. Since $p_t=(x_t+x_{t-1})/2$ and $E_t m_{t+1}=0$, equation (1) can be rewritten as

$$(2)\quad x_t=\phi m_t+\frac{(1-\phi)(x_t+x_{t-1})}{2}+\frac{[(1-\phi)(x_t+E_t x_{t+1})/2]}{2},$$

which simplifies to

$$(3)\quad x_t=\frac{\phi m_t}{2}+\frac{(1-\phi)(x_{t-1}+2x_t+E_t x_{t+1})}{4}.$$

Solving for $x_t$ yields

$$(4)\quad x_t=A(x_{t-1}+E_t x_{t+1})+[(1-2A)/2]m_t,$$

where $A=\frac{1}{2}\frac{1-\phi}{1+\phi}$.

We need to eliminate $E_t x_{t+1}$ from the expression in (4). As in the text, it is reasonable to guess that $x_t$ is a linear function of $x_{t-1}$ and $m_t$, or

$$(5)\quad x_t=\mu+\lambda x_{t-1}+\nu m_t.$$

We need to determine whether there are values of $\mu$, $\lambda$, and $\nu$ that solve the model. As explained in the text, each price equals m in the flexible-price equilibrium. In light of this, consider a situation in which $x_{t-1}$ and $m_t$ both equal zero. If period-t price-setters also set their prices to $m_t=0$, the economy is at its flexible-price equilibrium. In addition, since m is white noise, the period-t price-setters have no reason to expect $m_{t+1}$ to be on average either more or less than zero, and hence no reason to expect $x_{t+1}$ to depart on average from zero. Thus in this situation, $p_t^{*}$ and $E_t p_{t+1}^{*}$ are both equal to zero and so price-setters would choose $x_t=0$. In summary, it is reasonable to guess that when $x_{t-1}=m_t=0$, $x_t=0$. In terms of equation (5), this condition is

$$(6)\quad 0=\mu+\lambda(0)+\nu(0),$$

or simply $\mu=0$. Thus equation (5) becomes

$$(7)\quad x_t=\lambda x_{t-1}+\nu m_t.$$

Our goal is to find values of $\lambda$ and $\nu$ that solve the model. Since equation (7) holds each period, it implies that $x_{t+1}=\lambda x_t+\nu m_{t+1}$. Thus the expectation as of time t of $x_{t+1}$ is $\lambda x_t$ since $E_t m_{t+1}=0$. Using equation (7) to substitute for $x_t$ yields

$$(8)\quad E_t x_{t+1}=\lambda^{2}x_{t-1}+\lambda\nu m_t.$$

Substituting equation (8) into equation (4) gives us

$$(9)\quad x_t=A(x_{t-1}+\lambda^{2}x_{t-1}+\lambda\nu m_t)+[(1-2A)/2]m_t,$$

which implies

$$(10)\quad x_t=(A+A\lambda^{2})x_{t-1}+\{A\lambda\nu+[(1-2A)/2]\}m_t.$$

The coefficients on $x_{t-1}$ and $m_t$ must be the same in equations (7) and (10). This requires

$$(11)\quad A+A\lambda^{2}=\lambda,$$

and

$$(12)\quad A\lambda\nu+(1-2A)/2=\nu.$$

Equation (11) is the same as equation (7.38) in the text for the version of the model in which m follows a random walk. The solution to this quadratic is thus given by

$$(13)\quad \lambda=\frac{1-\sqrt{\phi}}{1+\sqrt{\phi}}.$$

Solving for $\nu$ in equation (12) yields

$$(14)\quad \nu(1-A\lambda)=(1-2A)/2.$$

From equation (11), dividing through by $\lambda$ and rearranging, gives us $1-A\lambda=A\lambda$. Substituting this expression into equation (14) gives us

$$(15)\quad \nu=\frac{1-2A}{2}\frac{\lambda}{A}.$$

Substituting equation (15) into equation (7) yields

$$(16)\quad x_t=\lambda x_{t-1}+\frac{1-2A}{2}\frac{\lambda}{A}m_t.$$

Thus equation (16) with $\lambda$ given by equation (13) solves the model.

We can now describe the behavior of output. Using the definitions of A and $\lambda$, some simple algebra allows us to rewrite equation (16) as

$$(17)\quad x_t=\lambda x_{t-1}+\frac{2\phi}{(1+\sqrt{\phi})^{2}}m_t=\lambda x_{t-1}+Cm_t,$$

where we have defined $C\equiv\frac{2\phi}{(1+\sqrt{\phi})^{2}}$.

Since $y_t=m_t-p_t$ and $p_t=(x_t+x_{t-1})/2$ we have

$$(18)\quad y_t=m_t-[(x_t+x_{t-1})]/2.$$

Substituting equation (17), and equation (17) lagged one period, into equation (18) yields

$$(19)\quad y_t=m_t-[(\lambda x_{t-1}+Cm_t+\lambda x_{t-2}+Cm_{t-1})/2],$$

or simply

$$(20)\quad y_t=m_t-\lambda p_{t-1}-[(C/2)m_t]-[(C/2)m_{t-1}],$$

where we have used the fact that $p_{t-1}=(x_{t-1}+x_{t-2})/2$. Now since $y_{t-1}=m_{t-1}-p_{t-1}$, this implies

$$(21)\quad y_t=m_t+\lambda y_{t-1}-\lambda m_{t-1}-(C/2)m_t-(C/2)m_{t-1}.$$

Collecting terms yields

$$(22)\quad y_t=(1-\frac{C}{2})m_t-(\lambda+\frac{C}{2})m_{t-1}+\lambda y_{t-1}.$$

Finally, since

$$(23)\quad 1-\frac{C}{2}=1-\frac{\phi}{(1+\sqrt{\phi})^{2}}=\frac{1+2\sqrt{\phi}+\phi-\phi}{(1+\sqrt{\phi})^{2}}=\frac{1+2\sqrt{\phi}}{(1+\sqrt{\phi})^{2}},$$

and

$$(24)\quad \lambda+\frac{C}{2}=\frac{1-\sqrt{\phi}}{1+\sqrt{\phi}}+\frac{\phi}{(1+\sqrt{\phi})^{2}}=\frac{(1-\sqrt{\phi})(1+\sqrt{\phi})+\phi}{(1+\sqrt{\phi})^{2}}=\frac{1-\phi+\phi}{(1+\sqrt{\phi})^{2}}=\frac{1}{(1+\sqrt{\phi})^{2}}.$$

Using (23) and (24), equation (22) can be rewritten as

$$(25)\quad y_t=\lambda y_{t-1}+\frac{1+2\sqrt{\phi}}{(1+\sqrt{\phi})^{2}}\varepsilon_t-\frac{1}{(1+\sqrt{\phi})^{2}}\varepsilon_{t-1},$$

where we have substituted for $m_t=\varepsilon_t$ and $m_{t-1}=\varepsilon_{t-1}$. Thus if the money stock is white noise, output is an ARMA(1,1) process rather than an AR(1) process.

## Problem 7.5

We could proceed as in the text and obtain equation (7.50), which holds for a general process for m, and which is given by

$$(7.50)\quad x_t=\lambda x_{t-1}+\frac{\lambda}{A}\frac{1-2A}{2}\left[m_t+(1+\lambda)\left(E_t m_{t+1}+\lambda E_t m_{t+2}+\lambda^2 E_t m_{t+3}+\ldots\right)\right].$$

When the money stock is white noise, $E_t m_{t+s}=0$ for all $s>0$. Thus equation (7.50) simplifies to

$$(1)\quad x_t=\lambda x_{t-1}+\frac{\lambda}{A}\frac{1-2A}{2}m_t.$$

Note that equation (1) is identical to equation (16) in the solution to Problem 7.4. As in that solution, we could now proceed to determine the behavior of output.

## Problem 7.6

**(a)** This conjecture is reasonable. If $\lambda$ is between 0 and 1, the price level will be positive. The price level in this formula is proportional to the money supply. As t gets larger, $1-\lambda^t$ will increase if $\lambda$ is between 0 and 1 and thus the price level will rise. As $t\rightarrow\infty$, $p_t\rightarrow m_1$; i.e. the price level approaches the money supply in the long run. The fact that price adjustment is Calvo, with a constant fraction of prices being adjusted each period, makes it reasonable to conjecture that the form of adjustment of the price level involves the price level moving a constant fraction of the remaining distance to its long-run value each period.

**(b)** Our conjecture is that

$$(1)\quad p_t=(1-\lambda^t)m_1.$$

Substituting equation (1) and the fact that $m_t=m_1$ into $y_t=m_t-p_t$ gives us

$$(2)\quad y_t=m_1-(1-\lambda^t)m_1,$$

which simplifies to

$$(3)\quad y_t=\lambda^t m_1.$$

Substituting equation (1) applied to periods t and t - 1 into the definition of inflation, $\pi_t=p_t-p_{t-1}$, yields

$$(4)\quad \pi_t=(1-\lambda^t)m_1-(1-\lambda^{t-1})m_1,$$

which simplifies to

$$(5)\quad \pi_t=\lambda^{t-1}(1-\lambda)m_1.$$

From equation (7.60) in the text, the new Keynesian Phillips curve is given by

$$(6)\quad \pi_t=\kappa y_t+\beta E_t\pi_{t+1},$$

where $\kappa=\alpha[1-(1-\alpha)\beta]\phi/(1-\alpha)$. Substituting equation (3) for $y_t$ and the expectation of $\pi_{t+1}$, using equation (5), gives us

$$(7)\quad \pi_t=\kappa\lambda^t m_1+\beta\lambda^t(1-\lambda)m_1.$$

Then we can set the right-hand sides of equations (5) and (7) equal to obtain

$$(8)\quad \lambda^{t-1}(1-\lambda)m_1=\kappa\lambda^t m_1+\beta\lambda^t(1-\lambda)m_1.$$

Dividing both sides by $\lambda^{t-1}m_1$ gives us

$$(9)\quad 1-\lambda=\kappa\lambda+\beta\lambda(1-\lambda).$$

After rearranging the terms, we have the following quadratic in $\lambda$:

$$(10)\quad \beta\lambda^2-(1+\kappa+\beta)\lambda+1=0.$$

The solutions to this quadratic equation are

$$(11)\quad \lambda_1=\frac{(1+\kappa+\beta)+\sqrt{(1+\kappa+\beta)^2-4\beta}}{2\beta},$$

and

$$(12)\quad \lambda_2=\frac{(1+\kappa+\beta)-\sqrt{(1+\kappa+\beta)^2-4\beta}}{2\beta}.$$

Only one of the two solutions produces reasonable results for the possible range of parameter values. For example, consider $\alpha=0.5$, $\beta=1$, and $\phi=1$. This implies that $\kappa=0.5$, $\lambda_1=2$, and $\lambda_2=0.5$. The value of 2 for $\lambda_1$ is not possible because it leads to a negative price, which we can see from equation (1). Thus, we will choose $\lambda_2$ as our solution.

**(c)** Taking the first derivative of $\lambda_2$ with respect to $\alpha$ gives us

$$(13)\quad \frac{\partial\lambda_2}{\partial\alpha}=\frac{1}{2\beta}\left[\frac{\partial\kappa}{\partial\alpha}-\frac{1}{2}\frac{2(1+\kappa+\beta)(\partial\kappa/\partial\alpha)}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right],$$

which simplifies to

$$(14)\quad \frac{\partial\lambda_2}{\partial\alpha}=\frac{1}{2\beta}\frac{\partial\kappa}{\partial\alpha}\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right].$$

Note that $1+\kappa+\beta>\sqrt{(1+\kappa+\beta)^2-4\beta}$ and so the term in square brackets is negative. In addition, $1/2\beta>0$. Thus, we must determine the sign of $\partial\kappa/\partial\alpha$. We have

$$(15)\quad \begin{aligned}\kappa&=\frac{\alpha\phi[1-(1-\alpha)\beta]}{1-\alpha}\\&=\frac{\alpha}{1-\alpha}\phi-\alpha\beta\phi.\end{aligned}$$

Taking the derivative with respect to $\alpha$ gives us

$$(16)\quad \frac{\partial\kappa}{\partial\alpha}=\frac{\phi(1-\alpha)-\alpha\phi(-1)}{(1-\alpha)^2}-\beta\phi.$$

Equation (16) simplifies to

$$(17)\quad \begin{aligned}\frac{\partial\kappa}{\partial\alpha}&=\frac{\phi}{(1-\alpha)^2}-\beta\phi\\&=\phi\left[\frac{1}{(1-\alpha)^2}-\beta\right].\end{aligned}$$

Since $\alpha$ is between 0 and 1, $1/(1-\alpha)^2>1$. Then, since $\beta$ is less than 1, the term in square brackets is positive. Since $\phi>0$, the derivative $\partial\kappa/\partial\alpha$ is positive. Thus, finally, we have

$$(18)\quad \frac{\partial\lambda_2}{\partial\alpha}=\frac{1}{2\beta}\frac{\partial\kappa}{\partial\alpha}\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right]<0.$$

An increase in the fraction of firms that set new prices each period is associated with a decrease in $\lambda$, which implies faster adjustment of the price level to the change in the money supply, according to equation (1).

Next, we first take the first derivative of $\lambda_2$ with respect to $\beta$ to yield

$$(19)\quad \frac{\partial\lambda_2}{\partial\beta}=\frac{\left[\frac{\partial\kappa}{\partial\beta}+1-\frac{1}{2}\frac{2(1+\kappa+\beta)((\partial\kappa/\partial\beta)+1)}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right](2\beta)-\left[(1+\kappa+\beta)-\sqrt{(1+\kappa+\beta)^2-4\beta}\right](2)}{4\beta^2},$$

which simplifies to

$$(20)\quad \frac{\partial\lambda_2}{\partial\beta}=\frac{\beta\left[\frac{\partial\kappa}{\partial\beta}+1\right]\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right]-\left[(1+\kappa+\beta)-\sqrt{(1+\kappa+\beta)^2-4\beta}\right]}{2\beta^2}.$$

From equation (15), we have

$$(21)\quad \frac{\partial\kappa}{\partial\beta}+1=1-\alpha\phi>0.$$

As explained above, since $1+\kappa+\beta>\sqrt{(1+\kappa+\beta)^2-4\beta}$, we know that

$$(22)\quad \left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right]<0,\ \text{and}$$

$$(23)\quad \left[(1+\kappa+\beta)-\sqrt{(1+\kappa+\beta)^2-4\beta}\right]>0.$$

Finally, since $\beta$ is positive, we know that

$$(24)\quad \frac{\partial\lambda_2}{\partial\beta}=\frac{\beta\left[\frac{\partial\kappa}{\partial\beta}+1\right]\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right]-\left[(1+\kappa+\beta)-\sqrt{(1+\kappa+\beta)^2-4\beta}\right]}{2\beta^2}<0.$$

An increase in households' discount factor is associated with a decrease in $\lambda$, which implies faster adjustment of the price level to the change in the money supply.

Finally, taking the derivative of $\lambda_2$ with respect to $\phi$ gives us

$$(22)\quad \frac{\partial\lambda_2}{\partial\phi}=\frac{1}{2\beta}\left[\frac{\partial\kappa}{\partial\phi}-\frac{1}{2}\frac{2(1+\kappa+\beta)(\partial\kappa/\partial\phi)}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right],$$

which simplifies to

$$(23)\quad \frac{\partial\lambda_2}{\partial\phi}=\frac{1}{2\beta}\frac{\partial\kappa}{\partial\phi}\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right].$$

As explained above, the term in square brackets is negative and $1/2\beta$ is positive. We therefore need to determine the sign of $\partial\kappa/\partial\phi$. Taking the derivative gives us

$$(24)\quad \begin{aligned}\frac{\partial\kappa}{\partial\phi}&=\frac{\alpha}{1-\alpha}-\alpha\beta\\&=\alpha\left[\frac{1}{1-\alpha}-\beta\right].\end{aligned}$$

Since $\alpha$ is between 0 and 1, $1/(1-\alpha)>1$. Then, since $\beta$ is less than 1, the term in square brackets is positive. Since $\alpha$ is also positive, the derivative $\partial\kappa/\partial\alpha$ is positive. Thus, finally, we have

$$(18)\quad \frac{\partial\lambda_2}{\partial\phi}=\frac{1}{2\beta}\frac{\partial\kappa}{\partial\phi}\left[1-\frac{1+\kappa+\beta}{\sqrt{(1+\kappa+\beta)^2-4\beta}}\right]<0.$$

A decrease in $\phi$ is associated with an increase in $\lambda$. Since a decrease in $\phi$ means a higher degree of real rigidity, this implies that greater real rigidity leads to slower price adjustment in response to the increase in the money supply.

## Problem 7.7

**(a)** We can visualize the distribution of $p_i-p_t^{*}$ as an "elevator" of height S in a "shaft" of height 2S. The statement that $p_i-p_t^{*}$ continues to be distributed uniformly over some interval of width S means that although the elevator may move up and down in the shaft, it remains of height S. To see this, suppose first that the elevator is not at the top or bottom of the shaft. Now assume that the money supply rises by a small (formally, infinitesimal) amount dm. Since $p_i-p_t^{*}$ does not equal S or -S for anyone, no prices change. All the $(p_i-p_t^{*})$'s fall by dm. The elevator moves down the shaft by dm and stays of height S. Similarly, if m falls, no prices change. The elevator moves up the shaft by dm and stays of height S.

Now suppose the elevator is at the bottom of the shaft. Assume that the money supply rises by dm. Firms that initially have $p_i-p_t^{*}$ "just above" -S reach the barrier. They therefore raise their price so that $p_i-p_t^{*}=0$. Everyone else moves down the shaft by dm. Since the height of the elevator was S, the top of the elevator was initially at zero.

In the figure at right, the horizontal lines represent "slices" of the elevator of infinitesimal height dm. Essentially, the firms at the bottom of the elevator jump up to the top and everyone else moves down by dm. So the elevator does not move or change shape. Thus, with an infinitesimal change in m, the distribution of $p_i-p_t^{*}$ is unchanged, just as in the Caplin-Spulber model.

![Figure 7-1](../images/chapter7/fig7-1-elevator-shaft-caplin-spulber.png)

*The elevator-and-shaft device for the distribution of $p_i-p_t^{*}$: the elevator, of height S, sits in the lower part of a shaft of height 2S, and the horizontal lines are slices of the elevator of infinitesimal height dm, with the firms at the bottom jumping to the top when the money supply rises.*

The situation in which the elevator is at the bottom of the shaft and m falls is like the case in which the elevator is not at the top or bottom of the shaft. It simply moves up by dm.

Finally, the case in which the elevator is at the top of the shaft is the reverse of the case in which it starts at the bottom. If m falls, the elevator does not move. If m rises, the elevator moves down by dm.

**(b)** For an increase in m, average price is unchanged except if the elevator is at the bottom of the shaft. In this case, the average price rises exactly as much as m. Thus, on average, increases in the money supply increase output.

## Problem 7.8

**(a)** The price set by individuals at time t is

$$(1)\quad x(t)=\frac{1}{T}\int_{\tau=0}^{T}E_t[m(t+\tau)]\mathrm{d}\tau=\frac{1}{T}\int_{\tau=0}^{T}(t+\tau)g\mathrm{d}\tau,$$

where we have substituted for the fact that $m(t)=gt$ and thus that $E_t[m(t+\tau)]=g(t+\tau)$. Solving the integral in (1) gives us

$$(2)\quad \int_{\tau=0}^{T}(t+\tau)g\mathrm{d}\tau=\left[gt\tau+\frac{1}{2}g\tau^2\right]_{\tau=0}^{\tau=T}=gtT+\frac{1}{2}gT^2.$$

Substituting equation (2) back into equation (1) gives us the price set by individuals at time t, which is

$$(3)\quad x(t)=gt+(gT/2).$$

The aggregate price level is the average of the prices set over the last interval of length T. Thus

$$(4)\quad p(t)=\frac{1}{T}\int_{\tau=0}^{T}x(t-\tau)\mathrm{d}\tau.$$

Substituting equation (3) into equation (4) yields

$$(5)\quad p(t)=\frac{1}{T}\int_{\tau=0}^{T}\left[g(t-\tau)+\frac{1}{2}gT\right]\mathrm{d}\tau.$$

Solving the integral in (5) gives us

$$(6)\quad \int_{\tau=0}^{T}\left[g(t-\tau)+\frac{1}{2}gT\right]\mathrm{d}\tau=\left[gt\tau-\frac{1}{2}g\tau^2+\frac{1}{2}gT\tau\right]_{\tau=0}^{\tau=T}=gtT-\frac{1}{2}gT^2+\frac{1}{2}gT^2=gtT.$$

Substituting equation (6) back into equation (5) gives us the price level at time t, which is

$$(7)\quad p(t)=gt.$$

Substituting $m(t)=gt$ and $p(t)=gt$ into $y(t)=m(t)-p(t)$ gives us

$$(8)\quad y(t)=0.$$

**(b)(i)** Suppose that $x(t)=gT/2$ for all $t>0$. Then for $t>T$, since $p(t)$ is just the average of the $x$'s set over the last interval of length T, $p(t)=gT/2$. Now we know that for $t>T$, $m(t)=gT/2$. Thus for $t>T$, we do have $p(t)=m(t)$. From $y(t)=m(t)-p(t)$, this means that for all $t>T$, $y(t)=0$, which would have been its value in the absence of the change in policy.

Now consider the situation for some time t between time 0 and time T. From time 0 to time t, we are assuming that individuals set price equal to gT/2. From equation (3), we know that before time 0, individuals set price equal to $gt+(gT/2)$. The aggregate price at time t, which is the average of the prices set by individuals over the past interval of length T, is therefore given by

$$(9)\quad p(t)=\frac{1}{T}\left[\int_{\tau=t-T}^{0}\left(g\tau+\frac{gT}{2}\right)\mathrm{d}\tau+\int_{\tau=0}^{t}\left(\frac{gT}{2}\right)\mathrm{d}\tau\right]=\frac{1}{T}\left[\int_{\tau=t-T}^{0}\left(g\tau+\frac{gT}{2}\right)\mathrm{d}\tau+\frac{gTt}{2}\right].$$

Solving the remaining integral in equation (9) gives us

$$(10)\quad \int_{\tau=t-T}^{0}\left(g\tau+\frac{gT}{2}\right)\mathrm{d}\tau=\left[\frac{g\tau^2}{2}+\frac{gT\tau}{2}\right]_{\tau=t-T}^{\tau=0}=-\frac{g(t-T)^2}{2}-\frac{gT(t-T)}{2}.$$

Substituting equation (10) back into equation (9) and expanding yields

$$(11)\quad p(t)=\frac{1}{T}\left[-\frac{g(t-T)^2}{2}-\frac{gT(t-T)}{2}+\frac{gTt}{2}\right]=\frac{1}{T}\left[\frac{-gt^2+2gtT-gT^2-gTt+gT^2+gTt}{2}\right],$$

which implies

$$(12)\quad p(t)=gt-\frac{gt^2}{2T}=gt\left[1-\frac{t}{2T}\right].$$

Thus $p(t)=m(t)$ for t between 0 and T as well. Thus if $x(t)=gT/2$ for all $t>0$, then $p(t)=m(t)$ for all $t>0$, and thus output is the same as it would be without the change in policy.

**(b)(ii)** At time t, individuals set their prices equal to the average of the expected money supply over the next interval of length T. We know that $m(t)=gT/2$ for $t\geq T$, but it is strictly less than gT/2 for $t<T$. Thus individuals setting prices at some time t before T are going to set their prices less than gT/2. Why? They will be averaging some $m$'s equal to gT/2 with some $m$'s less than gT/2 and so we must have $x(t)<gT/2$ for $0<t<T$. For $T\leq t<2T$, the money supply is expected to be constant at gT/2 and thus individuals set prices equal to this constant money supply. Thus $x(t)=gT/2$ for $T\leq t<2T$.

We have shown in part (b)(i), that if everyone sets prices to gT/2, $p(t)=m(t)$ and thus $y(t)=0$, which is its value in the absence of the change in policy. But as we have just explained, individuals set prices less than gT/2 for $0<t<T$. Thus the aggregate price level will be less than $m(t)$ over the interval $0<t<2T$. Since $y(t)=m(t)-p(t)$, this means that output will be greater than zero during this interval. Thus this steady reduction in money growth actually causes output to be higher than it would have been in the absence of the policy change.

## Problem 7.9

**(a)** From equation (7.76), the new Keynesian Phillips curve with indexation is

$$(1)\quad \pi_t=\frac{1}{1+\beta}\pi_{t-1}+\frac{\beta}{1+\beta}E_t\pi_{t+1}+\chi y_t,$$

where $\chi=\frac{1}{1+\beta}\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi$. With perfect foresight and $\beta=1$, equation (1) simplifies to

$$(2)\quad \pi_t=\frac{1}{2}\pi_{t-1}+\frac{1}{2}\pi_{t+1}+\chi y_t.$$

Using the definition of inflation, $\pi_t=p_t-p_{t-1}$, and the usual aggregate demand equation, $y_t=m_t-p_t$, we can rewrite equation (2) as

$$(3)\quad p_t-p_{t-1}=\frac{1}{2}(p_{t-1}-p_{t-2})+\frac{1}{2}(p_{t+1}-p_t)+\chi(m_t-p_t).$$

After rearranging the terms, we have an expression for $p_{t+1}$ in terms of its lagged values and $m_t$:

$$(4)\quad p_{t+1}=(3+2\chi)p_t-3p_{t-1}+p_{t-2}-2\chi m_t.$$

**(b)** Consider an anticipated, permanent, one-time increase in $m$: $m_t=0$ for $t<0$ and $m_t=1$ for all $t\ge0$. Using the lag operator, we can write equation (4) as

$$(5)\quad p_{t+1}=(3+2\chi)Lp_{t+1}-3L^{2}p_{t+1}+L^{3}p_{t+1}-2\chi m_t.$$

Collecting the $p_{t+1}$ terms gives us

$$(6)\quad [1-(3+2\chi)L+3L^{2}-L^{3}]p_{t+1}=-2\chi m_t,$$

or

$$(7)\quad p_{t+1}=[1-(3+2\chi)L+3L^{2}-L^{3}]^{-1}(-2\chi m_t).$$

Then we can factor $[1-(3+2\chi)L+3L^{2}-L^{3}]$ as $(1-a_1L)(1-a_2L)(1-a_3L)$ and therefore write

$$(8)\quad p_{t+1}=[(1-a_1L)(1-a_2L)(1-a_3L)]^{-1}(-2\chi m_t),$$

or simply

$$(9)\quad p_{t+1}=(1-a_1L)^{-1}(1-a_2L)^{-1}(1-a_3L)^{-1}(-2\chi m_t).$$

Then we can express each of $(1-a_1L)^{-1}$, $(1-a_2L)^{-1}$, $(1-a_3L)^{-1}$ as an infinite sum of the form $1+a_iL+a_i^{2}L^{2}+\ldots$ for $i=1$, 2, and 3. Thus, we can rewrite equation (9) as

$$(10)\quad p_{t+1}=(1+a_1L+a_1^{2}L^{2}+\ldots)(1+a_2L+a_2^{2}L^{2}+\ldots)(1+a_3L+a_3^{2}L^{2}+\ldots)(-2\chi m_t).$$

Then after distributing the terms for multiplication and some simplification, we find the resulting path of $p_t$ is given by

$$(11)\quad p_{t+1}=[1+(a_1+a_2+a_3)L+(a_1a_2+a_1a_3+a_2a_3+a_1^{2}+a_2^{2}+a_3^{2})L^{2}+\ldots](-2\chi m_t).$$

## Problem 7.10

We will first derive the hint given in the problem. With partial indexation, the average (log) price in period $t$ of firms that do not review their prices is $p_{t-1}+\gamma\pi_{t-1}$. Since fraction $(1-\alpha)$ of firms do not review their price and fraction $\alpha$ set their price equal to $x_t$, the average price in period $t$ is given by

$$(1)\quad p_t=\alpha x_t+(1-\alpha)(p_{t-1}+\gamma\pi_{t-1}).$$

Subtracting $p_{t-1}$ from both sides of equation (1) gives us

$$(2)\quad p_t-p_{t-1}=\alpha(x_t-p_{t-1})+(1-\alpha)\gamma\pi_{t-1}.$$

Adding and subtracting $\alpha p_t$ to the right-hand-side of equation (2) yields

$$(3)\quad p_t-p_{t-1}=\alpha[(x_t-p_t)+(p_t-p_{t-1})]+(1-\alpha)\gamma\pi_{t-1}.$$

Since $\pi_t\equiv p_t-p_{t-1}$, we can rewrite (3) as

$$(4)\quad \pi_t=\alpha(x_t-p_t)+\alpha\pi_t+(1-\alpha)\gamma\pi_{t-1}.$$

Collecting the terms in $\pi_t$ gives us

$$(5)\quad \alpha(x_t-p_t)=(1-\alpha)\pi_t-(1-\alpha)\gamma\pi_{t-1}.$$

Thus, finally, we arrive at the hint:

$$(6)\quad x_t-p_t=\frac{1-\alpha}{\alpha}[\pi_t-\gamma\pi_{t-1}].$$

Equation (6) represents one key equation in our solution. The second key equation will be an expression analogous to equation (7.75). Intuitively, from period $t$ to period $t+1$, the firm will adjust "$\gamma$ for 1" to inflation in period $t$. The firm would prefer not to adjust to $\pi_t$ at all, though, because given $p_t$, $\pi_t$ has no effect on the profit-maximizing price. Also, from $t$ to $t+1$, the firm will not adjust at all to expected inflation in period $t+1$. The firm would like to adjust one-for-one, though, because given $p_t$, $\pi_{t+1}$ moves the profit-maximizing price one-for-one. Thus, we can conjecture that the analogue to equation (7.75) will be:

$$(7)\quad x_t-p_t=[1-\beta(1-\alpha)]\phi y_t+\beta(1-\alpha)\{E_t[x_{t+1}-p_{t+1}]+E_t[\pi_{t+1}]-\gamma\pi_t\}.$$

To derive (7), we need to generalize equation (7.13) to discounting and to the fact that the price changes between reviews. We will denote the price the firm sets as $x_t$ and allow $z_{t+j}(x_t)$ to denote the price of a firm setting $x_t$ at time $t$ and not getting a chance to review before period $t+j$. Thus, the analogue to equation (7.13) is

$$(8)\quad \min_{x_t}\sum_{j=0}^{\infty}\beta^{j}q_j\frac{1}{2}E_t\left[(z_{t+j}(x_t)-p_{t+j}^{*})^{2}\right].$$

Since fraction $(1-\alpha)$ of firms get to review their price each period, $q_j=(1-\alpha)^{j}$. With partial indexation, we have

$$(9)\quad z_{t+j}(x_j)=\begin{cases}x_t & \text{for } j=0\\ x_t+\sum_{\tau=0}^{j-1}\gamma\pi_{t+\tau} & \text{for } j\ge1\end{cases}$$

The profit-maximizing price in period $t+j$ is given by

$$(10)\quad p_{t+j}^{*}=\begin{cases}p_t+\phi y_t & \text{for } j=0\\ p_t+\sum_{\tau=1}^{j}\pi_{t+\tau}+\phi y_{t+j} & \text{for } j\ge1\end{cases}$$

Thus, we can rewrite the minimization problem as

$$(11)\quad \min_{x_t}\frac{1}{2}[x_t-(p_t+\phi y_t)]^{2}+\sum_{j=1}^{\infty}\beta^{j}(1-\alpha)^{j}\frac{1}{2}E_t\left[\left(x_t+\sum_{\tau=0}^{j-1}\gamma\pi_{t+\tau}-p_t-\sum_{\tau=1}^{j}\pi_{t+\tau}-\phi y_{t+j}\right)^{2}\right].$$

The first-order condition for $x_t$ is given by

$$(12)\quad x_t-(p_t+\phi y_t)+\sum_{j=1}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[x_t+\sum_{\tau=0}^{j-1}\gamma\pi_{t+\tau}-p_t-\sum_{\tau=1}^{j}\pi_{t+\tau}-\phi y_{t+j}\right]=0.$$

We can collect the $(x_t-p_t)$ terms and rewrite equation (12) as

$$(13)\quad \sum_{j=0}^{\infty}\beta^{j}(1-\alpha)^{j}(x_t-p_t)=\phi y_t+\sum_{j=1}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[-\sum_{\tau=0}^{j-1}\gamma\pi_{t+\tau}+\sum_{\tau=1}^{j}\pi_{t+\tau}+\phi y_{t+j}\right].$$

Since $\beta(1-\alpha)<1$, the sum on the left-hand-side of equation (13) converges to $\{1/[1-\beta(1-\alpha)]\}(x_t-p_t)$ and so we can write

$$(14)\quad x_t-p_t=[1-\beta(1-\alpha)]\left\{\phi y_t+\sum_{j=1}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[-\sum_{\tau=0}^{j-1}\gamma\pi_{t+\tau}+\sum_{\tau=1}^{j}\pi_{t+\tau}+\phi y_{t+j}\right]\right\}.$$

Equation (14) holds for all periods. Expressing it for period $t+1$, multiplying both sides by $\beta(1-\alpha)$, and taking the expectation of the resulting expression as of period $t$ gives us

$$(15)\quad \beta(1-\alpha)E_t[x_{t+1}-p_{t+1}]=[1-\beta(1-\alpha)]\left\{\beta(1-\alpha)\phi E_t[y_{t+1}]+\sum_{j=1}^{\infty}\beta(1-\alpha)\beta^{j}(1-\alpha)^{j}E_t\left[-\sum_{\tau=0}^{j-1}\gamma\pi_{t+1+\tau}+\sum_{\tau=1}^{j}\pi_{t+1+\tau}+\phi y_{t+1+j}\right]\right\}.$$

Changing the subscripts on the summations allows us to write

$$(16)\quad \beta(1-\alpha)E_t[x_{t+1}-p_{t+1}]=[1-\beta(1-\alpha)]\left\{\beta(1-\alpha)\phi E_t[y_{t+1}]+\sum_{j=2}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[-\sum_{\tau=1}^{j-1}\gamma\pi_{t+\tau}+\sum_{\tau=2}^{j}\pi_{t+\tau}+\phi y_{t+j}\right]\right\}.$$

We now want to expand equation (14) so that we express $x_t-p_t$ as several terms plus the expression given by equation (16). That is, we can write equation (14) as

$$(17)\quad \begin{aligned} x_t-p_t&=[1-\beta(1-\alpha)]\left\{\phi y_t+\beta(1-\alpha)E_t\left[-\sum_{\tau=0}^{0}\gamma\pi_{t+\tau}\right]+\sum_{j=2}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[-\sum_{\tau=0}^{0}\gamma\pi_{t+\tau}\right]\right.\\ &\quad \left.+\beta(1-\alpha)\sum_{\tau=1}^{1}\pi_{t+\tau}+\sum_{j=2}^{\infty}\beta^{j}(1-\alpha)^{j}E_t\left[\sum_{\tau=1}^{1}\pi_{t+\tau}\right]\right\}+\beta(1-\alpha)E_t[x_{t+1}-p_{t+1}]. \end{aligned}$$

Since $\beta(1-\alpha)<1$, we can write equation (17) as

$$(18)\quad x_t-p_t=[1-\beta(1-\alpha)]\left\{\phi y_t+\frac{\beta(1-\alpha)}{1-\beta(1-\alpha)}(-\gamma\pi_t)+\frac{\beta(1-\alpha)}{1-\beta(1-\alpha)}E_t[\pi_{t+1}]\right\}+\beta(1-\alpha)E_t[x_{t+1}-p_{t+1}].$$

Finally, equation (18) simplifies to equation (7), as desired:

$$(7)\quad x_t-p_t=[1-\beta(1-\alpha)]\phi y_t+\beta(1-\alpha)\{E_t[x_{t+1}-p_{t+1}]+E_t[\pi_{t+1}]-\gamma\pi_t\}.$$

We can now use equations (6) and (7) to solve the problem. Setting the right-hand sides of (6) and (7) equal gives us

$$(19)\quad \frac{1-\alpha}{\alpha}[\pi_t-\gamma\pi_{t-1}]=[1-\beta(1-\alpha)]\phi y_t+\beta(1-\alpha)\{E_t[x_{t+1}-p_{t+1}]+E_t[\pi_{t+1}]-\gamma\pi_t\}.$$

Expressing equation (6) for period $t+1$ and taking the expectation as of period $t$ gives us

$$(20)\quad E_t[x_{t+1}-p_{t+1}]=\frac{1-\alpha}{\alpha}[E_t[\pi_{t+1}]-\gamma\pi_t].$$

Substituting equation (20) into equation (19) yields

$$(21)\quad \frac{1-\alpha}{\alpha}[\pi_t-\gamma\pi_{t-1}]=[1-\beta(1-\alpha)]\phi y_t+\beta(1-\alpha)\left\{\frac{1-\alpha}{\alpha}[E_t[\pi_{t+1}]-\gamma\pi_t]+E_t[\pi_{t+1}]-\gamma\pi_t\right\}.$$

Equation (21) simplifies to

$$(22)\quad \frac{1-\alpha}{\alpha}[\pi_t-\gamma\pi_{t-1}]=[1-\beta(1-\alpha)]\phi y_t+\frac{\beta(1-\alpha)}{\alpha}[E_t[\pi_{t+1}]-\gamma\pi_t].$$

Multiplying both sides of equation (22) by $\alpha/(1-\alpha)$ and adding $\gamma\pi_{t+1}$ to both sides of the resulting expression yields

$$(23)\quad \pi_t=\gamma\pi_{t-1}+\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi y_t+\beta[E_t[\pi_{t+1}]-\gamma\pi_t].$$

Collecting terms in $\pi_t$ gives us

$$(24)\quad (1+\beta\gamma)\pi_t=\gamma\pi_{t-1}+\beta E_t[\pi_{t+1}]+\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi y_t.$$

Finally, the new Keynesian Phillips curve with partial indexation is given by

$$(25)\quad \pi_t=\frac{1}{1+\beta\gamma}\gamma\pi_{t-1}+\frac{\beta}{1+\beta\gamma}E_t[\pi_{t+1}]+\frac{1}{1+\beta\gamma}\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi y_t.$$

In the special case in which $\gamma=0$, equation (25) simplifies to

$$(26)\quad \pi_t=\beta E_t[\pi_{t+1}]+\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi y_t,$$

which is equivalent to equation (7.60), the new Keynesian Phillips curve.

In the special case in which $\gamma=1$, equation (25) simplifies to

$$(27)\quad \pi_t=\frac{1}{1+\beta}\pi_{t-1}+\frac{\beta}{1+\beta}E_t[\pi_{t+1}]+\frac{1}{1+\beta}\frac{\alpha}{1-\alpha}[1-\beta(1-\alpha)]\phi y_t,$$

which is equivalent to equation (7.76), the new Keynesian Phillips curve with full indexation.

## Problem 7.11

**(a)** Since $e^{-\alpha i}$ is the probability that a price path set at time $t$ is still being followed at time $t+i$, then we can let $\lambda(i)=1-e^{-\alpha i}$ be the probability that a firm has had an opportunity to change its price path between $t$ and $t+i$. Then similar to equation (7.80) we can write

$$(1)\quad \lambda(i)[(1-\phi)a(i)+\phi]=a(i).$$

Solving for $a(i)$ gives us

$$(2)\quad a(i)=\frac{\phi\lambda(i)}{1-(1-\phi)\lambda(i)}.$$

Substituting our expression for $\lambda(i)$ into equation (2) yields

$$(3)\quad a(i)=\frac{\phi(1-e^{-\alpha i})}{1-(1-\phi)(1-e^{-\alpha i})}.$$

**(b)(i)** Reasoning analogous to that used to derive equation (7.83) gives us

$$(4)\quad y(t)=[(1-a(t))(-gt)].$$

Substituting equation (3) for $a(t)$ into equation (4) gives us

$$(5)\quad y(t)=\left[1-\frac{\phi(1-e^{-\alpha t})}{1-(1-\phi)(1-e^{-\alpha t})}\right](-gt).$$

Equation (5) simplifies to

$$(6)\quad y(t)=-\frac{e^{-\alpha t}}{1-(1-\phi)(1-e^{-\alpha t})}gt.$$

**(b)(ii)** We need to find an expression for inflation, $\dot{p}(t)$, for $t\ge0$. Our usual aggregate demand equation

$$(7)\quad y(t)=m(t)-p(t),$$

can be rewritten in terms of the price level as

$$(8)\quad p(t)=m(t)-y(t).$$

Because of the assumption that all firms expect $m(t)=0$ for $t>0$, this simplifies to

$$(9)\quad p(t)=-y(t).$$

Taking the time derivative of both sides of equation (9) implies

$$(10)\quad \dot{p}(t)=-\dot{y}(t).$$

We need to take the time derivative of output, which is given by equation (6). Using the quotient rule, we have

$$(11)\quad \dot{p}(t)=-\left\{\frac{(-\alpha e^{-\alpha t}gt+ge^{-\alpha t})[1-(1-\phi)(1-e^{-\alpha t})]-e^{-\alpha t}gt[-(1-\phi)\alpha e^{-\alpha t}]}{[1-(1-\phi)(1-e^{-\alpha t})]^{2}}\right\}.$$

After rearranging the terms and simplifying, we arrive at the following expression for inflation:

$$(12)\quad \dot{p}(t)=\frac{ge^{-\alpha t}[(1-\alpha\phi t)-(1-\phi)(1-e^{-\alpha t})]}{[1-(1-\phi)(1-e^{-\alpha t})]^{2}}.$$

Since $ge^{-\alpha t}$ and $[1-(1-\phi)(1-e^{-\alpha t})]^{2}$ are both positive, inflation will be negative if $[(1-\alpha\phi t)-(1-\phi)(1-e^{-\alpha t})]$ is negative. Since $0<\alpha\le1$, then $(1-e^{-\alpha t})>0$ for large enough $t$. In addition, since $(1-\phi)\ge0$, then $(1-\phi)(1-e^{-\alpha t})>0$ for large $t$, or equivalently, $-(1-\phi)(1-e^{-\alpha t})<0$ for large $t$. Since $(1-\alpha\phi t)<0$ for $t>1/\alpha\phi$, the answer to this question is yes and inflation during the transition to the new steady state will be negative for large enough $t$.

**(b)(iii)** With the assumption that $\phi=1$, equation (6) becomes

$$(13)\quad y(t)=-e^{-\alpha t}gt.$$

To find the time at which output reaches its lowest level, we need to set $\mathrm{d}y(t)/\mathrm{d}t=0$ and solve for $t$. Thus, we have

$$(14)\quad \frac{\mathrm{d}y(t)}{\mathrm{d}t}=\alpha e^{-\alpha t}gt-e^{-\alpha t}g=0,$$

which implies

$$(15)\quad ge^{-\alpha t}(\alpha t-1)=0.$$

Because $ge^{-\alpha t}$ is nonzero, our solution is

$$(16)\quad t^{*}=\frac{1}{\alpha}.$$

To check whether this is a minimum, we take the second derivative

$$(17)\quad \frac{\mathrm{d}^{2}y(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{1}{\alpha}}=-\alpha^{2}e^{-\alpha t}gt+\alpha e^{-\alpha t}g+\alpha e^{-\alpha t}g\Big|_{t=\frac{1}{\alpha}},$$

which simplifies to

$$(18)\quad \frac{\mathrm{d}^{2}y(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{1}{\alpha}}=\alpha e^{-\alpha t}g(2-\alpha t)\Big|_{t=\frac{1}{\alpha}},$$

and, finally,

$$(19)\quad \frac{\mathrm{d}^{2}y(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{1}{\alpha}}=\alpha e^{-1}g>0.$$

Thus, output does reach a minimum at $t^{*}=1/\alpha$.

To determine the time at which inflation reaches its lowest level, we need to take the first derivative of expression (10) with respect to time, set it to zero, and solve for $t$. That is, we need to solve

$$(20)\quad \frac{\mathrm{d}\dot{p}(t)}{\mathrm{d}t}=-\frac{\mathrm{d}\dot{y}(t)}{\mathrm{d}t}=0.$$

From equation (18), we already know that $\mathrm{d}y(t)/\mathrm{d}t=\alpha e^{-\alpha t}g(2-\alpha t)$ and so we must solve

$$(21)\quad -\alpha e^{-\alpha t}g(2-\alpha t)=0.$$

Because $\alpha e^{-\alpha t}g$ is nonzero, our solution is

$$(22)\quad t^{*}=\frac{2}{\alpha}.$$

To check whether this is a minimum, we know from equation (21) that

$$(22)\quad \frac{\mathrm{d}\dot{p}(t)}{\mathrm{d}t}=-\alpha e^{-\alpha t}g(2-\alpha t),$$

which we can rewrite as

$$(23)\quad \frac{\mathrm{d}\dot{p}(t)}{\mathrm{d}t}=-2\alpha e^{-\alpha t}g+\alpha^{2}e^{-\alpha t}gt.$$

Taking the second derivative of $\dot{p}(t)$ with respect to time gives us

$$(24)\quad \frac{\mathrm{d}^{2}\dot{p}(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{2}{\alpha}}=2\alpha^{2}e^{-\alpha t}g+\alpha^{2}ge^{-\alpha t}+\alpha^{2}gt(-\alpha)e^{-\alpha t}\Big|_{t=\frac{2}{\alpha}},$$

which simplifies to

$$(25)\quad \frac{\mathrm{d}^{2}\dot{p}(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{2}{\alpha}}=\alpha^{2}ge^{-\alpha t}(3-\alpha t)\Big|_{t=\frac{2}{\alpha}}.$$

Thus, we have

$$(26)\quad \frac{\mathrm{d}^{2}\dot{p}(t)}{\mathrm{d}t^{2}}\Big|_{t=\frac{2}{\alpha}}=\alpha^{2}ge^{-2}>0.$$

Thus, inflation does reach a minimum at $t^{*}=2/\alpha$.

## Problem 7.12

**(a)** For the case of white-noise disturbances, to find expressions analogous to (7.92)-(7.94), we start with the three core equations given by

$$(1)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}r_t+u_t^{IS},\qquad \theta>0,$$

and

$$(2)\quad \pi_t=\beta E_t[\pi_{t+1}]+\kappa y_t+u_t^{\pi},\qquad 0<\beta<1,\ \kappa>0,$$

and

$$(3)\quad r_t=\phi_{\pi}\pi_t+\phi_{y}y_t+u_t^{MP},\qquad \phi_{\pi}>0,\ \phi_{y}\ge0.$$

First, we substitute equation (3) for $r_t$ into equation (1) to yield

$$(4)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}(\phi_{\pi}\pi_t+\phi_{y}y_t+u_t^{MP})+u_t^{IS}.$$

Substituting equation (2) for $\pi_t$ into equation (4) gives us

$$(5)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}\left[\phi_{\pi}\beta E_t[\pi_{t+1}]+\phi_{\pi}\kappa y_t+\phi_{\pi}u_t^{\pi}+\phi_{y}y_t+u_t^{MP}\right]+u_t^{IS}.$$

We need to solve for $y_t$. Collecting terms gives us

$$(6)\quad \left[1+\frac{\phi_{\pi}\kappa+\phi_y}{\theta}\right]y_t=E_t[y_{t+1}]-\frac{1}{\theta}\left[\phi_{\pi}\beta E_t[\pi_{t+1}]+\phi_{\pi}u_t^{\pi}+u_t^{MP}\right]+u_t^{IS}.$$

Multiplying both sides of equation (6) by $\theta/(\theta+\phi_{\pi}\kappa+\phi_y)$ gives us

$$(7)\quad y_t=\frac{\theta}{\theta+\phi_{\pi}\kappa+\phi_y}E_t[y_{t+1}]-\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\phi_{\pi}\beta E_t[\pi_{t+1}]+\phi_{\pi}u_t^{\pi}+u_t^{MP}\right]+\frac{\theta}{\theta+\phi_{\pi}\kappa+\phi_y}u_t^{IS},$$

which we can rewrite as

$$(8)\quad y_t=\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\theta E_t[y_{t+1}]-\phi_{\pi}\beta E_t[\pi_{t+1}]-\phi_{\pi}u_t^{\pi}-u_t^{MP}+\theta u_t^{IS}\right].$$

Next, we incorporate the fundamental solution of $E_t[y_{t+1}]=0$ and $E_t[\pi_{t+1}]=0$, giving us

$$(9)\quad y_t=\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\theta u_t^{IS}-\phi_{\pi}u_t^{\pi}-u_t^{MP}\right].$$

Now substitute equation (8) for $y_t$ into equation (2) to yield the following expression for inflation:

$$(10)\quad \pi_t=\beta E_t[\pi_{t+1}]+\frac{\kappa}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\theta E_t[y_{t+1}]-\phi_{\pi}\beta E_t[\pi_{t+1}]-\phi_{\pi}u_t^{\pi}-u_t^{MP}+\theta u_t^{IS}\right]+u_t^{\pi}.$$

Collecting the terms in $E_t[\pi_{t+1}]$ and $u_t^{\pi}$ gives us

$$(11)\quad \pi_t=\left[1-\frac{\phi_{\pi}\kappa}{\theta+\phi_{\pi}\kappa+\phi_y}\right]\beta E_t[\pi_{t+1}]+\frac{\kappa}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\theta E_t[y_{t+1}]-u_t^{MP}+\theta u_t^{IS}\right]+\left[1-\frac{\phi_{\pi}\kappa}{\theta+\phi_{\pi}\kappa+\phi_y}\right]u_t^{\pi}.$$

Since

$$(12)\quad \left[1-\frac{\phi_{\pi}\kappa}{\theta+\phi_{\pi}\kappa+\phi_y}\right]=\frac{\theta+\phi_y}{\theta+\phi_{\pi}\kappa+\phi_y},$$

we can rewrite equation (11) as

$$(13)\quad \pi_t=\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\kappa\theta E_t[y_{t+1}]-\kappa u_t^{MP}+\kappa\theta u_t^{IS}+(\theta+\phi_y)(\beta E_t[\pi_{t+1}]+u_t^{\pi})\right].$$

Substituting the fundamental solution of $E_t[y_{t+1}]=0$ and $E_t[\pi_{t+1}]=0$ into equation (13) yields

$$(14)\quad \pi_t=\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\kappa\theta u_t^{IS}+(\theta+\phi_y)u_t^{\pi}-\kappa u_t^{MP}\right].$$

Next, we can substitute equations (9) and (14) for output and inflation into equation (3) to obtain an expression for the real interest rate, given by

$$(15)\quad r_t=\frac{\phi_{\pi}}{\theta+\kappa\phi_{\pi}+\phi_y}\left[\kappa\theta u_t^{IS}+(\theta+\phi_y)u_t^{\pi}-\kappa u_t^{MP}\right]+\frac{\phi_y}{\theta+\kappa\phi_{\pi}+\phi_y}\left[\theta u_t^{IS}-\phi_{\pi}u_t^{\pi}-u_t^{MP}\right]+u_t^{MP}.$$

Collecting terms gives us

$$(16)\quad r_t=\frac{1}{\theta+\kappa\phi_{\pi}+\phi_y}\left[(\kappa\phi_{\pi}\theta+\phi_y\theta)u_t^{IS}+(\phi_{\pi}\theta+\phi_{\pi}\phi_y-\phi_{\pi}\phi_y)u_t^{\pi}+(-\kappa\phi_{\pi}-\phi_y+\theta+\phi_y+\kappa\phi_{\pi})u_t^{MP}\right],$$

which simplifies to

$$(17)\quad r_t=\frac{1}{\theta+\kappa\phi_{\pi}+\phi_y}\left[\theta(\kappa\phi_{\pi}+\phi_y)u_t^{IS}+\phi_{\pi}\theta u_t^{\pi}+\theta u_t^{MP}\right].$$

Equations (9), (14), and (17) are analogous to (7.92)-(7.94).

Because we are assuming that all constants are positive, we obtain the following signs on the impacts of the unfavorable inflation shock:

$$(18)\quad \frac{\partial y_t}{\partial u_t^{\pi}}=-\frac{\phi_{\pi}}{\theta+\kappa\phi_{\pi}+\phi_y}<0;$$

$$(19)\quad \frac{\partial \pi_t}{\partial u_t^{\pi}}=\frac{\theta+\phi_y}{\theta+\kappa\phi_{\pi}+\phi_y}>0;$$

and

$$(20)\quad \frac{\partial r_t}{\partial u_t^{\pi}}=\frac{\phi_{\pi}\theta}{\theta+\kappa\phi_{\pi}+\phi_y}>0.$$

Thus, an unfavorable inflation shock reduces output and increases both inflation and the real interest rate.

**(b)** The shocks follow independent AR-1 processes:

$$(21)\quad u_t^{IS}=\rho_{IS}u_{t-1}^{IS}+e_t^{IS},\qquad -1<\rho_{IS}<1;$$

$$(22)\quad u_t^{\pi}=\rho_{\pi}u_{t-1}^{\pi}+e_t^{\pi},\qquad -1<\rho_{\pi}<1;$$

and

$$(23)\quad u_t^{MP}=\rho_{MP}u_{t-1}^{MP}+e_t^{MP},\qquad -1<\rho_{MP}<1,$$

where $e^{IS}$, $e^{\pi}$, and $e^{MP}$ are white-noise disturbances that are uncorrelated with one another. To solve the model using the method of undetermined coefficients, we guess that the endogenous variables are linear functions of the disturbances. We can therefore write output and inflation as

$$(24)\quad y_t=a_{IS}u_t^{IS}+a_{\pi}u_t^{\pi}+a_{MP}u_t^{MP},$$

and

$$(25)\quad \pi_t=b_{IS}u_t^{IS}+b_{\pi}u_t^{\pi}+b_{MP}u_t^{MP}.$$

Since (24) and (25) hold for all $t$, we can express output and inflation in period $t+1$ as

$$(26)\quad y_{t+1}=a_{IS}u_{t+1}^{IS}+a_{\pi}u_{t+1}^{\pi}+a_{MP}u_{t+1}^{MP},$$

and

$$(27)\quad \pi_{t+1}=b_{IS}u_{t+1}^{IS}+b_{\pi}u_{t+1}^{\pi}+b_{MP}u_{t+1}^{MP}.$$

Now substitute equations (21) through (23), expressed in period $t+1$, into equations (26) and (27) and take the expectation of the resulting expressions as of period $t$ to yield

$$(28)\quad E_t[y_{t+1}]=a_{IS}\rho_{IS}u_t^{IS}+a_{\pi}\rho_{\pi}u_t^{\pi}+a_{MP}\rho_{MP}u_t^{MP},$$

and

$$(29)\quad E_t[\pi_{t+1}]=b_{IS}\rho_{IS}u_t^{IS}+b_{\pi}\rho_{\pi}u_t^{\pi}+b_{MP}\rho_{MP}u_t^{MP}.$$

We can now substitute the expressions for $E_t[y_{t+1}]$ and $E_t[\pi_{t+1}]$, along with equations (24) and (25) into equations (8) and (13). We obtain the following expression from equation (8):

$$(30)\quad \begin{aligned} a_{IS}u_t^{IS}+a_{\pi}u_t^{\pi}+a_{MP}u_t^{MP}&=\frac{\theta}{\theta+\phi_{\pi}\kappa+\phi_y}(a_{IS}\rho_{IS}u_t^{IS}+a_{\pi}\rho_{\pi}u_t^{\pi}+a_{MP}\rho_{MP}u_t^{MP})\\ &\quad -\frac{\phi_{\pi}\beta}{\theta+\phi_{\pi}\kappa+\phi_y}(b_{IS}\rho_{IS}u_t^{IS}+b_{\pi}\rho_{\pi}u_t^{\pi}+b_{MP}\rho_{MP}u_t^{MP})+\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\theta u_t^{IS}-\phi_{\pi}u_t^{\pi}-u_t^{MP}\right]. \end{aligned}$$

We also obtain the following expression from equation (13):

$$(31)\quad \begin{aligned} b_{IS}u_t^{IS}+b_{\pi}u_t^{\pi}+b_{MP}u_t^{MP}&=\frac{\kappa\theta}{\theta+\phi_{\pi}\kappa+\phi_y}(a_{IS}\rho_{IS}u_t^{IS}+a_{\pi}\rho_{\pi}u_t^{\pi}+a_{MP}\rho_{MP}u_t^{MP})\\ &\quad +\frac{(\theta+\phi_y)\beta}{\theta+\phi_{\pi}\kappa+\phi_y}(b_{IS}\rho_{IS}u_t^{IS}+b_{\pi}\rho_{\pi}u_t^{\pi}+b_{MP}\rho_{MP}u_t^{MP})+\frac{1}{\theta+\phi_{\pi}\kappa+\phi_y}\left[\kappa\theta u_t^{IS}+(\theta+\phi_y)u_t^{\pi}-\kappa u_t^{MP}\right]. \end{aligned}$$

The two sides of (30) must be equal for all values of $u_t^{IS}$, $u_t^{\pi}$, and $u_t^{MP}$. Thus the coefficients on $u_t^{IS}$, $u_t^{\pi}$, and $u_t^{MP}$ on the two sides must be equal. The same reasoning applies to equation (31). Once we have solved for the "a"s and "b"s, equations (24) and (25) tell us the behavior of output and inflation. We can then substitute those solutions for $\pi_t$ and $y_t$ into equation (3) to solve for the real interest rate.
