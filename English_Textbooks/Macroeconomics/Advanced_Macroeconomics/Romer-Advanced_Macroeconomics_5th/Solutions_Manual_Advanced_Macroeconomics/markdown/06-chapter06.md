---
title: "Solutions to Chapter 6"
book: "Romer, Advanced Macroeconomics, 5th Edition — Solutions Manual"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Solution_Manual_of_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "124-149"
printed_pages: "6-1–6-26"
transcribed: "2026-12-01"
---

# SOLUTIONS TO CHAPTER 6

## Problem 6.1

**(a)** The IS curve in Figure 6.1 is given by

$$(1)\quad \ln Y_t=a+\ln Y_{t+1}-\frac{1}{\theta}r_t,\quad\text{where}\quad a\equiv-(1/\theta)\ln\beta.$$

The slope of the IS curve is given by dr/dY for a given $Y_{t+1}$. Differentiating equation (1) yields

$$(2)\quad \frac{1}{Y_t}\mathrm{d}Y_t=-\frac{1}{\theta}\mathrm{d}r_t,$$

and thus the slope is given by

$$(3)\quad \left.\frac{\mathrm{d}r_t}{\mathrm{d}Y_t}\right|_{\text{IS}}=-\frac{\theta}{Y_t}.$$

Thus an increase in $\theta$ increases the slope in absolute value and makes the IS curve steeper. Intuitively, an increase in the coefficient of relative risk aversion, $\theta$, means that households are less willing to substitute consumption across time. Thus any given change in r results in a smaller change in consumption and therefore output along the IS curve. In addition to the change in slope, an increase in $\theta$ reduces the constant term, a, and thus causes the IS curve to shift down.

The LM curve is given by the combinations of Y and r that satisfy the following equation for a given level of real money holdings:

$$(4)\quad \frac{M_t}{P_t}=Y_t^{\theta/\chi}\left(\frac{1+r_t}{r_t}\right)^{1/\chi}.$$

Taking the natural log of both sides gives us

$$(5)\quad \ln\left(\frac{M_t}{P_t}\right)=\frac{\theta}{\chi}\ln Y_t+\frac{1}{\chi}\ln(1+r_t)-\frac{1}{\chi}\ln r_t.$$

The slope of the LM curve is given by dr/dY for a given M/P. From equation (5)

$$(6)\quad 0=\frac{\theta}{\chi}\frac{1}{Y_t}\mathrm{d}Y_t+\frac{1}{\chi}\frac{1}{1+r_t}\mathrm{d}r_t-\frac{1}{\chi}\frac{1}{r_t}\mathrm{d}r_t.$$

Solving for dr/dY gives us

$$(7)\quad \left.\frac{\mathrm{d}r_t}{\mathrm{d}Y_t}\right|_{\text{LM}}=\frac{\theta r_t(1+r_t)}{Y_t}.$$

Thus an increase in $\theta$ also makes the LM curve steeper.

**(b)** The IS curve does not depend on $\chi$ at all, so it is unchanged. From equation (7) we can see that a change in $\chi$ does not affect the slope of the LM curve. From equation (4) we can see that a decrease in $\chi$ increases the demand for real money balances at a given level of output and the real interest rate. This implies that the LM curve must shift up. Intuitively, with a fixed real money supply, any given level of output would now require a higher real interest rate for the demand for money to equal the fixed supply. Thus the new LM curve associated with the lower value of $\chi$ must lie above the old LM curve.

**(c)** Again, the IS curve does not depend on $\Gamma(\cdot)$ at all, so it does not change. As in the text, consider a balanced budget change in $M_t/P_t$ and $C_t$. Specifically, suppose the household raises $M_t/P_t$ by dm and lowers $C_t$ by $\left[i_t/(1+i_t)\right]\mathrm{dm}$. At the margin, this change must not affect utility. The utility cost of this change is still $U'(C_t)\left[i_t/(1+i_t)\right]\mathrm{dm}$. With our modification to the utility function, the utility benefit is now given by $B\Gamma(M_t/P_t)\mathrm{dm}$. Thus the first-order condition for optimal money holdings is now

$$(8)\quad B\Gamma\left(\frac{M_t}{P_t}\right)=\frac{i_t}{1+i_t}U'(C_t).$$

Given the form of $\Gamma(\cdot)$ and $U(\cdot)$, and the fact that $C_t=Y_t$ this implies

$$(9)\quad B\left(\frac{M_t}{P_t}\right)^{-\chi}=\frac{i_t}{1+i_t}Y_t^{-\theta}.$$

Dividing both sides of equation (9) by B and then taking both sides of the resulting expression to the exponent $-1/\chi$, we have

$$(10)\quad \frac{M_t}{P_t}=B^{1/\chi}Y_t^{\theta/\chi}\left(\frac{1+r_t}{r_t}\right)^{1/\chi},$$

where we have also used the fact that with the price level fixed, the real and nominal interest rates are equivalent. Intuitively, a decrease in B reduces the utility from holding any given quantity of real money balances. Thus, as we can see from equation (10), it reduces optimal money holdings for any given level of output and the real interest rate. This implies that the LM curve must shift down. With the lower value of B, any given level of output must now be associated with a lower real interest rate for real money demand to remain equal to the fixed real money supply.

## Problem 6.2

**(a)** We need to find the average cost per unit time of conversions plus foregone interest, which we will denote AC. The cost of conversions in nominal terms is P times C and the number of conversions per unit time is $1/\tau$. Average foregone interest per unit time is average money holdings, $\alpha YP\tau/2$ multiplied by the nominal interest rate, i. Thus,

$$(1)\quad \mathrm{AC}=\frac{PC}{\tau}+\frac{\alpha YP\tau}{2}i.$$

The first-order condition for $\tau$ is

$$(2)\quad \frac{\partial\mathrm{AC}}{\partial\tau}=-\frac{PC}{\tau^{2}}+\frac{\alpha YP}{2}i=0.$$

This simplifies to

$$(3)\quad \frac{C}{\tau^{2}}=\frac{\alpha Yi}{2}.$$

Solving for the optimal choice, $\tau^{*}$ yields

$$(4)\quad \tau^{*}=\left(\frac{2C}{\alpha Yi}\right)^{1/2}.$$

Note that $\partial^{2}\mathrm{AC}/\partial\tau^{2}=2PC/\tau^{3}>0$ and so $\tau^{*}$ is a minimum.

**(b)** Average real money holdings are given by

$$(5)\quad \frac{M}{P}=\frac{\alpha Y\tau}{2}.$$

Substituting the optimal choice of $\tau^{*}$ given by equation (4) into equation (5) yields

$$(6)\quad \frac{M}{P}=\frac{\alpha Y}{2}\left(\frac{2C}{\alpha Yi}\right)^{1/2}.$$

This simplifies to

$$(7)\quad \frac{M}{P}=\left(\frac{\alpha CY}{2i}\right)^{1/2}.$$

Taking the natural log of both sides of equation (7) gives us

$$(8)\quad \ln(M/P)=1/2\left[\ln\alpha+\ln Y+\ln C-\ln 2-\ln i\right].$$

Differentiating both sides of (8) with respect to i yields

$$(9)\quad \frac{1}{M/P}\frac{\partial\left[M/P\right]}{\partial i}=-\frac{1}{2}\frac{1}{i}.$$

Thus, the elasticity of real money holdings with respect to i is given by

$$(10)\quad \frac{\partial\left[M/P\right]}{\partial i}\frac{i}{M/P}=-\frac{1}{2}.$$

Differentiating both sides of (8) with respect to Y yields

$$(11)\quad \frac{1}{M/P}\frac{\partial\left[M/P\right]}{\partial Y}=\frac{1}{2}\frac{1}{Y}.$$

Thus, the elasticity with respect to Y is given by

$$(12)\quad \frac{\partial\left[M/P\right]}{\partial Y}\frac{Y}{M/P}=\frac{1}{2}.$$

Thus, average real money holdings are decreasing in i and increasing in Y.

## Problem 6.3

**(a)** Substituting the consumption function, $C_t=a+bY_{t-1}$, and the assumption about investment, $I_t=K_t^{*}-cY_{t-2}$, into the equation for output, $Y_t=C_t+I_t+G_t$, yields

$$(1)\quad Y_t=a+bY_{t-1}+K_t^{*}-cY_{t-2}+G_t.$$

Substituting for the desired capital stock, $K_t^{*}=cY_{t-1}$, and for the constant level of government purchases, $G_t=\bar G$, yields

$$(2)\quad Y_t=a+bY_{t-1}+cY_{t-1}-cY_{t-2}+\bar G.$$

Collecting terms in $Y_{t-1}$ gives us output in period t as a function of $Y_{t-1}$, $Y_{t-2}$ and the parameters of the model:

$$(3)\quad Y_t=a+(b+c)Y_{t-1}-cY_{t-2}+\bar G.$$

**(b)** With the assumptions of b = 0.9 and c = 0.5, output in period t is given by

$$(4)\quad Y_t=a+1.4Y_{t-1}-0.5Y_{t-2}+\bar G.$$

Throughout the following, the change in a variable represents the change from the path that variable would have taken if G had simply remained constant at $\bar G$.

In period t,

$$(5)\quad Y_t=a+1.4Y_{t-1}-0.5Y_{t-2}+\bar G+1,$$

and thus the change in output from the path it would have taken is given by

$$(6)\quad \Delta Y_t=+1.$$

In period t + 1, using the fact that equation (4) will hold in all future periods,

$$(7)\quad \Delta Y_{t+1}=1.4\Delta Y_t-0.5\Delta Y_{t-1}=1.4(+1)-0.5(0)=+1.4.$$

In period t + 2,

$$(8)\quad \Delta Y_{t+2}=1.4\Delta Y_{t+1}-0.5\Delta Y_t=1.4(+1.4)-0.5(+1)=+1.46.$$

In period t + 3,

$$(9)\quad \Delta Y_{t+3}=1.4\Delta Y_{t+2}-0.5\Delta Y_{t+1}=1.4(+1.46)-0.5(+1.4)=+1.344.$$

With similar calculations, one can show that $\Delta Y_{t+4}=+1.15$, $\Delta Y_{t+5}=0.938$ and so on. Thus output follows a "hump-shaped" response to the one-time increase in government purchases of one. The maximum effect is felt two periods after the increase in G and the effect then goes to 0 over time.

## Problem 6.4

**(a)** The *short-side rule* implies that the level that generates the maximum output is the intersection of the labor supply and labor demand curves, where there is no unemployment. Thus, a price level of P*, seen at the right, maximizes output.

![Figure 6-1](../images/chapter6/fig6-1-labor-supply-demand-short-side-rule.png)

*Labor supply $L^S$ and labor demand $L^D$ against the real wage W/P: output is maximized at their intersection, where the real wage is $\bar W/P^{*}$ and employment is $L^{*}$; at the higher real wage $\bar W/P'$ only $L'$ is demanded.*

**(b)** A price level (here given by P') that is above the level that generates maximum output will cause more labor to be supplied than is demanded, thus causing unemployment and output that is lower than the maximum. See the figure at right.

## Problem 6.5

Suppose the increase in g occurs in time period t and define $\Delta g\equiv g^H-g^L>0$. In what follows, the change in a variable refers to the difference between its actual value and the value it would have had in the absence of the rise in g.

**(a)** In this case, unemployment does not need to change in order for price inflation to remain constant. Wage inflation simply rises by $\Delta g$ since it is given by

$$(1)\quad \pi_t^w=\pi_t+g_t.$$

Since price inflation is given by

$$(2)\quad \pi_t=\pi_{t-1}-\phi(u_t-\bar u),$$

$\pi$ then remains constant and u remains equal to $\bar u$.

**(b)** Since price inflation is given by

$$(3)\quad \pi_t=\pi_t^w-g_t,$$

then

$$(4)\quad \Delta\pi_t=\Delta\pi_t^w-\Delta g,$$

and so wage inflation must rise by $\Delta g$ in order for price inflation to remain constant. Since wage inflation is given by

$$(5)\quad \pi_t^w=\pi_{t-1}^w-\phi(u_t-\bar u),$$

this means that unemployment must fall in period t. More formally, we need $\Delta\pi_t^w=\Delta g$ and with $\Delta\pi_{t-1}^w=0$ and $\Delta\bar u=0$, equation (5) implies

$$(6)\quad \Delta g_t=-\phi(\Delta u_t),$$

or simply

$$(7)\quad \Delta u_t=-\frac{1}{\phi}\Delta g.$$

In period t + 1 we again require $\pi_{t+1}^w$ to be $\Delta g$ higher than it would have been since g is $\Delta g$ higher than it would have been. Note that $\pi_t^w$ is $\Delta g$ higher, and so from

$$(8)\quad \pi_{t+1}^w=\pi_t^w-\phi(u_{t+1}-\bar u),$$

we can see that $\pi_{t+1}^w$ will be $\Delta g$ higher if $u_{t+1}=\bar u$. Thus the period after the shock, unemployment must return to $\bar u$ if price inflation is to remain constant. The required path of the unemployment rate is shown in the figure at right. The rise in g causes a one-period drop in u.

![Figure 6-2](../images/chapter6/fig6-2-unemployment-one-period-drop.png)

*The required path of the unemployment rate: $\bar u$ before the shock, $\bar u-\Delta g/\phi$ in period t alone, and $\bar u$ again from t + 1 on.*

**(c)** As in part (b), $\pi_t^w$ must rise by $\Delta g$ for price inflation to be constant. Since wage inflation is given by

$$(9)\quad \pi_t^w=\pi_{t-1}-\phi(u_t-\bar u),$$

this means that unemployment must fall in period t. As in part (b), the required change in the unemployment rate is

$$(10)\quad \Delta u_t=-\frac{1}{\phi}\Delta g.$$

In period t + 1 we require $\pi_{t+1}^w$ to be $\Delta g$ high since g is $\Delta g$ higher. Equation (9) holds for all periods and so in period t + 1, we can write

$$(11)\quad \pi_{t+1}^w=\pi_t-\phi(u_{t+1}-\bar u).$$

Since $\Delta\pi_t=0$, for $\pi_{t+1}^w=\Delta g$, we again require unemployment to be lower than it would have been and

$$(12)\quad \Delta u_{t+1}=-\frac{1}{\phi}\Delta g.$$

The same is true in each following period. Thus in this case, the rise in g requires a permanent drop in the unemployment rate in order for price inflation to remain constant. Note that in the absence of the shock, the unemployment rate is $u_t=\bar u-(1/\phi)g^L$. That is because we assume that unemployment is initially at the level that causes price inflation to be constant. Here, if g is not changing, that requires wage inflation to be constant. Substituting equation (3) lagged one period into equation (9) gives us

$$(13)\quad \pi_t^w=\pi_{t-1}^w-g_{t-1}-\phi(u_t-\bar u).$$

And thus, in order for wage inflation to be constant when g equals $g_L$, as it does in period $(t-1)$, the unemployment rate must equal $\bar u-(1/\phi)g^L$. In period t, when u falls by $(1/\phi)\Delta g$, the level of the unemployment rate becomes $\bar u-(1/\phi)g^L-(1/\phi)\Delta g=\bar u-(1/\phi)(g^L+g^H-g^L)$ or simply $\bar u-(1/\phi)(g^H)$. It then remains at that level thereafter.

![Figure 6-3](../images/chapter6/fig6-3-unemployment-permanent-drop.png)

*Unemployment under a permanently higher g: $\bar u-g^L/\phi$ in period $t-1$ and $\bar u-g^H/\phi$ from period t onward, so the required drop is permanent.*

**(d)** As in parts (b) and (c), $\pi_t^w$ must rise by $\Delta g$ for price inflation to be constant. To see what this implies for unemployment in period t, we first need to calculate the change in $\hat g_t$ due to the change in g. Since

$$(14)\quad \hat g_t=\rho\hat g_{t-1}+(1-\rho)g_t,$$

we can write

$$(15)\quad \Delta\hat g_t=(1-\rho)\Delta g.$$

Wage inflation in period t is given by

$$(16)\quad \pi_t^w=\pi_{t-1}+\hat g_t-\phi(u_t-\bar u).$$

Equations (15) and (16), along with the fact that we require $\pi_t^w=\Delta g$ imply

$$(17)\quad \Delta g=(1-\rho)\Delta g-\phi\Delta u_t.$$

Thus the change in unemployment required for price inflation to be constant in period t is

$$(18)\quad \Delta u_t=-\frac{1}{\phi}[1-(1-\rho)]\Delta g.$$

In period t + 1, constant price inflation again requires that $\pi_{t+1}^w$ be $\Delta g$ higher. Since equation (14) holds in all periods, the change in $\hat g$ for period t + 1 is

$$(19)\quad \Delta\hat g_{t+1}=\rho\Delta\hat g_t+(1-\rho)\Delta g.$$

Substituting equation (15) into equation (19) yields

$$(20)\quad \Delta\hat g_{t+1}=\rho(1-\rho)\Delta g+(1-\rho)\Delta g,$$

or simply

$$(21)\quad \Delta\hat g_{t+1}=[(1-\rho)+\rho(1-\rho)]\Delta g.$$

Wage inflation in period t + 1 is given by

$$(22)\quad \pi_{t+1}^w=\pi_t+\hat g_{t+1}-\phi(u_{t+1}-\bar u).$$

Equations (21) and (22), along with the fact that we require $\pi_{t+1}^w=\Delta g$ imply

$$(23)\quad \Delta g=[(1-\rho)+\rho(1-\rho)]\Delta g-\phi\Delta u_{t+1}.$$

Thus the change in the unemployment rate required for constant price inflation in period t + 1 is given by

$$(24)\quad \Delta u_{t+1}=-\frac{1}{\phi}[1-(1-\rho)-\rho(1-\rho)]\Delta g.$$

Similar analysis for period t + 1 would yield the following required change in the unemployment rate:

$$(25)\quad \Delta u_{t+2}=-\frac{1}{\phi}[1-(1-\rho)-\rho(1-\rho)-\rho^2(1-\rho)]\Delta g.$$

And in general, in period t + s, the change in the unemployment rate required for constant price inflation is given by

$$(26)\quad \Delta u_{t+s}=-\frac{1}{\phi}[1-(1-\rho)-\rho(1-\rho)-\rho^2(1-\rho)-\ldots-\rho^s(1-\rho)]\Delta g.$$

Allowing s to go to infinity, we can write

$$(27)\quad 1-(1-\rho)-\rho(1-\rho)-\rho^2(1-\rho)-\ldots=1-[(1-\rho)(1+\rho+\rho^2+\ldots)].$$

Since $0<\rho<1$, the infinite series $1+\rho+\rho^2+\ldots$ converges and we can write

$$(28)\quad 1-(1-\rho)-\rho(1-\rho)-\rho^2(1-\rho)-\ldots=1-\left[(1-\rho)\frac{1}{(1-\rho)}\right]=1-1=0.$$

Thus

$$(29)\quad \lim_{s\to\infty}\Delta u_{t+s}=0.$$

In this case, if price inflation is to remain constant when g rises, the unemployment rate must fall at time t and then rise back until it asymptotically approaches its original value.

## Problem 6.6

**(a)** Substitute the IS equation,

$$(1)\quad Y_t=-r_t/\theta,$$

into the money-market equilibrium condition,

$$(2)\quad m-p=L(r+\pi^e,Y),$$

to obtain

$$(3)\quad m-p=L(r+\pi^e,-\frac{r_t}{\theta}).$$

With $P=\bar P$ and $\pi^e=0$, equation (3) simplifies to

$$(4)\quad m-\bar p=L(r,\frac{-r_t}{\theta}),$$

where $\bar p=\ln(\bar P)$. Differentiating both sides of equation (4) with respect to m gives us

$$(5)\quad 1=L_r\frac{\mathrm{d}r}{\mathrm{d}m}+L_Y(\frac{-1}{\theta})\frac{\mathrm{d}r}{\mathrm{d}m}.$$

Solving for dr/dm yields

$$(6)\quad \frac{\mathrm{d}r}{\mathrm{d}m}=\frac{1}{L_r+L_Y(\frac{-1}{\theta})}.$$

Since $L_r<0$, $L_Y>0$, and $\frac{-1}{\theta}<0$, $\mathrm{d}r/\mathrm{d}m<0$. Thus an increase in the nominal money supply does lower the real interest rate.

**(b)** Substituting the assumption that $\pi^e=0$ into equation (3) gives us

$$(7)\quad m-p=L(r,\frac{-r_t}{\theta}).$$

Differentiating both sides of equation (7) with respect to m yields

$$(8)\quad 1-\frac{\mathrm{d}p}{\mathrm{d}m}=L_r\frac{\mathrm{d}r}{\mathrm{d}m}+L_Y(\frac{-1}{\theta})\frac{\mathrm{d}r}{\mathrm{d}m}.$$

Solving for dr/dm leaves us with

$$(9)\quad \frac{\mathrm{d}r}{\mathrm{d}m}=\frac{1-\mathrm{d}p/\mathrm{d}m}{L_r+L_Y(\frac{-1}{\theta})}.$$

As shown in part (a), the denominator of dr/dm is negative. With $0<\mathrm{d}p/\mathrm{d}m<1$, the numerator is strictly between 0 and 1. Thus $\mathrm{d}r/\mathrm{d}m<0$ and so an increase in the nominal money supply again reduces the real interest rate. Comparing equations (6) and (9), we can see that, since $0<\mathrm{d}p/\mathrm{d}m<1$, dr/dm is smaller in absolute value here. Thus a given change in m causes a smaller change in r when p is not completely fixed. Or conversely, a larger change in m is required for any given change in r.

**(c)** Differentiate both sides of equation (3) with respect to m to yield

$$(10)\quad 1-\frac{\mathrm{d}p}{\mathrm{d}m}=L_{r+\pi^e}\frac{\mathrm{d}r}{\mathrm{d}m}+L_{r+\pi^e}\frac{\mathrm{d}\pi^e}{\mathrm{d}m}+L_Y(\frac{-1}{\theta})\frac{\mathrm{d}r}{\mathrm{d}m}.$$

Solving for dr/dm gives us

$$(11)\quad \frac{\mathrm{d}r}{\mathrm{d}m}=\frac{1-\mathrm{d}p/\mathrm{d}m}{L_{r+\pi^e}+L_Y(\frac{-1}{\theta})}-L_{r+\pi^e}\frac{\mathrm{d}\pi^e/\mathrm{d}m}{L_{r+\pi^e}+L_Y(\frac{-1}{\theta})}.$$

As shown in part (b), the first term on the right-hand side of equation (11) is negative. The denominator of the second term on the right-hand side is negative, as shown previously. Since $L_{r+\pi^e}<0$ and $\mathrm{d}\pi^e/\mathrm{d}m>0$, the numerator is also negative and thus that second term is positive. Thus $\mathrm{d}r/\mathrm{d}m<0$ again, meaning that an increase in the nominal money supply, m, lowers the real interest rate. Comparing equations (9) and (11) we can see that dr/dm is larger in absolute value here. Thus, if expected inflation increases when the nominal money supply rises — as it does here — a given change in m has a larger effect on the real interest rate. Thus a given change in r requires a smaller change in m than in part (b).

**(d)** We can substitute the assumptions that $\mathrm{d}p/\mathrm{d}m=1$ and $\mathrm{d}\pi^e/\mathrm{d}m=0$ into equation (10) to obtain

$$(12)\quad 1-1=L_{r+\pi^e}\frac{\mathrm{d}r}{\mathrm{d}m}+L_Y(\frac{-1}{\theta})\frac{\mathrm{d}r}{\mathrm{d}m}.$$

And thus

$$(13)\quad \frac{\mathrm{d}r}{\mathrm{d}m}=0.$$

With complete and instantaneous price adjustment, a change in the nominal money supply does not affect the real interest rate.

## Problem 6.7

**(a)** Recall that the AD curve is derived from the IS and MP curves. The IS curve is given by

$$(1)\quad y(t)=-[i(t)-\pi(t)]/\theta,$$

with $y'(\cdot)<0$ so that the IS curve is downward-sloping in (y, r) space. The monetary-policy rule is given by

$$(2)\quad r(t)=r(y(t)-\bar y(t),\pi(t)),$$

which, with the assumption that $\bar y(t)=0$, simplifies to

$$(3)\quad r(t)=r(y(t),\pi(t)),$$

with the constraint that the nominal interest rate, $i(t)=r(t)+\pi(t)$, cannot be negative. Given this constraint, we can treat the MP curve as horizontal over the range of output for which the Federal Reserve's desired value of r would result in a negative value of i; that is, over the range of y for which $r(y(t),\pi(t))+\pi<0$ or $r(y(t),\pi(t))<-\pi$.

See the figure at right. It is drawn for an inflation rate $\pi_1$ at which the non-negative nominal interest rate constraint is not binding. The flat portion of the $\mathrm{MP}(\pi_1)$ curve is horizontal at a real interest rate equal to $-\pi_1$. At the intersection of the IS curve and the $\mathrm{MP}(\pi_1)$ curve, the initial real interest rate is $r_1$ and the initial level of output is $y_1$.

Now consider a fall in the inflation rate to $\tilde\pi<\pi_1$. The IS curve is unaffected. The upward-sloping portion of the MP curve shifts down since $r>0$; the Fed would like to set a lower real interest rate at lower levels of inflation. But the horizontal portion of the MP curve shifts up; the real interest rate at which the constraint of a non-negative nominal interest rate becomes binding is now higher (at a 5 percent rate of inflation, the Fed cannot achieve a real interest rate below negative 5 percent; at a 2 percent of inflation, the Fed cannot achieve an r below negative 2 percent).

The new MP curve is labeled $\mathrm{MP}(\tilde\pi)$ in the figure. As drawn, at the level of output where planned and actual expenditures are equal given the Federal Reserve's choice of r, the constraint is just binding; that is, $r(\tilde y,\tilde\pi)+\tilde\pi=0$ or $r(\tilde y,\tilde\pi)=-\tilde\pi$. In terms of the figure, this means that the IS curve intersects the kink in the MP curve. The fall in inflation raises output from $y_1$ to $\tilde y$. Thus over the range of inflation rates exceeding $\tilde\pi$, a drop in inflation increases output along the AD curve as it does in our standard model.

![Figure 6-4](../images/chapter6/fig6-4-mp-curve-kink-is-curve.png)

*The IS curve and the three MP curves $\mathrm{MP}(\pi_1)$, $\mathrm{MP}(\tilde\pi)$ and $\mathrm{MP}(\pi_2)$ in (y, r) space: the flat portion sits at $-\pi$ and the kink moves as inflation falls, so at $\pi_2<\tilde\pi$ the real rate rises to $r_2$ and output falls to $y_2$.*

Now suppose that inflation falls farther to $\pi_2<\tilde\pi$. Again, the upward-sloping portion of the MP curve shifts down and the horizontal portion shifts up. The new MP curve is labeled $\mathrm{MP}(\pi_2)$ in the figure above. At the intersection of IS and this $\mathrm{MP}(\pi_2)$ curve, we can see that the real interest rate rises to $r_2$ and output falls to $y_2$. Intuitively, the nominal interest rate, $i=r+\pi$, is already at zero at an inflation rate of $\tilde\pi$. Thus at lower inflation rates such as $\pi_2$, the real interest rate must be higher since i will still equal zero. That rise in the real interest rate reduces the level of output at which planned and actual expenditures are equal. Thus as inflation falls below $\tilde\pi$, output falls below $\tilde y$. The AD curve is backward-bending as shown in the second figure.

![Figure 6-5](../images/chapter6/fig6-5-ad-curve-backward-bending.png)

*The AD curve in (y, $\pi$) space: downward-sloping above $\tilde\pi$, kinked at $(\tilde y,\tilde\pi)$, and backward-bending below it.*

**(b)(i)** The initial situation is depicted in the figure at right. The initial level of output is given by y(0) and the initial inflation rate is given by $\pi(0)$. The initial level of output is less than the value that would generate stable inflation.

![Figure 6-6](../images/chapter6/fig6-6-ad-initial-situation-below-tilde-y.png)

*The initial situation of part (b)(i): $y(0)<\tilde y$ and $\pi(0)>\bar\pi$, so inflation falls over time and output rises from y(0) toward 0 along the downward-sloping portion of the AD curve.*

Since $y(0)<\tilde y$ and the dynamics of inflation are given by

$$(4)\quad \dot\pi(t)=\lambda[y(t)-\bar y],$$

where $\lambda>0$, inflation falls over time. As inflation falls, the economy moves down along the AD curve and so output rises from y(0) toward 0. Since $\tilde y>0$, the constraint that the nominal interest rate cannot be negative never becomes binding. As output approaches 0, inflation approaches a value of $\bar\pi$.

See the figures below.

![Figure 6-7](../images/chapter6/fig6-7-inflation-output-paths-case-i.png)

*The time paths of inflation and output in case (i): inflation falls from $\pi(0)$ toward $\bar\pi$ and output rises from y(0) toward 0, never reaching the $\tilde y$ threshold.*

**(b)(ii)** Since the initial value of inflation, $\pi(0)$, is greater than $\tilde\pi$ and $\tilde y<0$, it must be true that the initial value of y is less than 0. See the figure at right.

![Figure 6-8](../images/chapter6/fig6-8-ad-initial-situation-above-tilde-pi.png)

*The initial situation of part (b)(ii): $\pi(0)>\tilde\pi$ and $y(0)<\tilde y$, so the economy starts on the downward-sloping portion of the AD curve.*

The initial level of output is less than the value that would generate stable inflation. Since $y(0)<0$, inflation falls over time. As inflation falls, the economy moves down along the AD curve with output rising and inflation falling. At some time $t_1$, the economy reaches $\tilde\pi$ and $\tilde y$. At that point, however, output is still less than 0. Thus inflation continues to fall. In addition, the nominal interest rate is at zero and cannot go any lower. Thus as inflation falls below $\tilde\pi$, the real interest rate rises, making output fall. The economy moves down the backward-bending portion of the AD curve with inflation and output continuing to fall. See the figures below.

![Figure 6-9](../images/chapter6/fig6-9-inflation-output-paths-case-ii.png)

*The time paths in case (ii): inflation passes through $\tilde\pi$ at $t_1$, after which the economy moves down the backward-bending portion of the AD curve and output falls from its peak.*

**(b)(iii)** The initial value of inflation, $\pi(0)$, is less than $\tilde\pi$ and the initial value of output, y(0), is less than 0 which, in turn, is less than $\tilde y$. We are on the backward-bending portion of the AD curve and the nominal interest rate is zero. See the figure at right.

![Figure 6-10](../images/chapter6/fig6-10-ad-initial-situation-below-tilde-pi.png)

*The initial situation of part (b)(iii): $\pi(0)<\tilde\pi$ and $y(0)<\tilde y$, so the economy starts on the backward-bending portion of the AD curve.*

Since the initial level of output is less than the value that would generate stable inflation, inflation falls over time. As inflation falls, the economy moves down along the backward-bending portion of the AD curve and therefore output falls as well. Intuitively, since the nominal interest rate is already at zero and cannot go any lower, as inflation falls, the real interest rate rises. Thus output must fall. See the figures above.

![Figure 6-11](../images/chapter6/fig6-11-inflation-output-paths-case-iii.png)

*The time paths in case (iii): inflation falls from $\pi(0)$ and output falls from y(0) throughout.*

## Problem 6.8

The MP equation is now given by

$$(1)\quad r_t=by_t+u_t^{MP},$$

where

$$(2)\quad u_t^{MP}=\rho_{MP}u_{t-1}^{MP}+e_t^{MP}.$$

The IS curve no longer contains a shock term and is given by

$$(3)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}r_t.$$

Substituting equation (1) into (3) gives us

$$(4)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}[by_t+u_t^{MP}],$$

which simplifies to

$$(5)\quad y_t=\frac{\theta}{\theta+b}E_t[y_{t+1}]-\frac{1}{\theta+b}u_t^{MP}.$$

Note that equation (5) holds in all future periods. Denoting $\phi\equiv\theta/(\theta+b)$, this means we can write

$$(6)\quad y_{t+j}=\phi E_{t+j}[y_{t+j+1}]-\frac{\phi}{\theta}u_{t+j}^{MP}\quad\text{for }j=1,2,3,\ldots$$

Taking expectations of both sides of (6) as of time t, and using equation (2) and the law of iterated projections gives us

$$(7)\quad E_t[y_{t+j}]=\phi E_t[y_{t+j+1}]-\frac{\phi}{\theta}\rho_{MP}^{j}u_t^{MP}.$$

We can now iterate equation (5) forward. First, substitute for $E_t[Y_{t+1}]$ to obtain

$$(8)\quad y_t=-\frac{\phi}{\theta}u_t^{MP}+\phi(\phi E_t[y_{t+2}]-\frac{\phi}{\theta}\rho_{MP}u_t^{MP}).$$

Now substitute for $E_t[Y_{t+2}]$ to yield

$$(9)\quad y_t=-\frac{\phi}{\theta}u_t^{MP}-\frac{\phi^2}{\theta}\rho_{MP}u_t^{MP}+\phi^2(\phi E_t[y_{t+3}]-\frac{\phi}{\theta}\rho_{MP}^2u_t^{MP}),$$

and so on. We can therefore rewrite (9) as

$$(10)\quad y_t=(1+\phi\rho_{MP}+\phi^2\rho_{MP}^2+\ldots)(-\frac{\phi}{\theta}u_t^{MP})+\lim_{n\to\infty}\phi^n E_t[y_{t+n}].$$

Since $\phi<1$, the limit would fail to converge to 0 only if $E_t[Y_{t+n}]$ diverged. Since this cannot happen—agents cannot expect output to diverge—then the limit converges to 0. Thus, equation (10) becomes

$$(11)\quad y_t=\frac{-\phi/\theta}{1-\phi\rho_{MP}}u_t^{MP}.$$

Using the definition of $\phi\equiv\theta/(\theta+b)$ we can write (11) as

$$(12)\quad y_t=\frac{-\frac{1}{\theta+b}}{\frac{\theta+b-\theta\rho_{MP}}{\theta+b}}u_t^{MP},$$

or simply

$$(13)\quad y_t=\frac{-1}{\theta+b-\theta\rho_{MP}}u_t^{MP}.$$

## Problem 6.9

**(a)** Substituting the MP equation given by

$$(1)\quad r_t=by_t,$$

into the IS equation given by

$$(2)\quad y_t=E_t[y_{t+1}]-\frac{1}{\theta}r_t+u_t^{IS},$$

gives us

$$(3)\quad y_t=E_t[y_{t+1}]-\frac{b}{\theta}y_t+u_t^{IS}.$$

Equation (3) simplifies to

$$(4)\quad y_t=\frac{\theta}{\theta+b}E_t[y_{t+1}]+\frac{\theta}{\theta+b}u_t^{IS}.$$

If we conjecture that the solution is of the form

$$(5)\quad y_t=Au_t^{IS},$$

which implies that

$$(6)\quad E_t[y_{t+1}]=AE_t[u_{t+1}^{IS}],$$

then equation (4) becomes

$$(7)\quad Au_t^{IS}=\frac{\theta}{\theta+b}AE_t[u_{t+1}^{IS}]+\frac{\theta}{\theta+b}u_t^{IS}.$$

Because $u_t^{IS}=\rho_{IS}u_{t-1}^{IS}+e_t^{IS}$ holds for each period and because $e$ is white noise, then we can write

$$(8)\quad E_t[u_{t+1}^{IS}]=\rho_{IS}u_t^{IS}.$$

Substituting equation (8) into (7) yields

$$(9)\quad Au_t^{IS}=\frac{\theta}{\theta+b}A\rho_{IS}u_t^{IS}+\frac{\theta}{\theta+b}u_t^{IS}.$$

Dividing both sides of equation (9) by $u_t^{IS}$ and collecting the terms in $A$ gives us

$$(10)\quad \left[1-\frac{\theta}{\theta+b}\rho_{IS}\right]A=\frac{\theta}{\theta+b}.$$

Equation (10) simplifies to

$$(11)\quad \left[\frac{\theta+b-\theta\rho_{IS}}{\theta+b}\right]A=\frac{\theta}{\theta+b},$$

or

$$(12)\quad A=\frac{\theta}{\theta+b-\theta\rho_{IS}}.$$

Thus, our solution is

$$(13)\quad y_t=\frac{\theta}{\theta+b-\theta\rho_{IS}}u_t^{IS},$$

which is the same as the solution given by equation (6.35) in the text.

**(b)** Substituting our conjectures for inflation and output in period t into the AS equation gives us our first equation:

$$(14)\quad Cu_t^{IS}+D\pi_{t-1}=\pi_{t-1}+\lambda\left[Au_t^{IS}+B\pi_{t-1}\right].$$

Substituting for inflation and output into the new form of the MP equation gives us our second equation:

$$(15)\quad r_t=b(Au_t^{IS}+B\pi_{t-1})+c(Cu_t^{IS}+D\pi_{t-1}).$$

Substituting for output in the IS equation yields our third equation:

$$(16)\quad Au_t^{IS}+B\pi_{t-1}=E_t[Y_{t+1}]-(1/\theta)r_t+u_t^{IS}.$$

Finally, our conjecture that the solution is of the form

$$(17)\quad y_t=Au_t^{IS}+B\pi_{t-1},$$

implies that

$$(18)\quad E_t[y_{t+1}]=AE_t[u_{t+1}^{IS}]+B\pi_t.$$

Substituting equation (8) for $E_t[u_{t+1}^{IS}]$ and our conjecture for $\pi_t$ yields our fourth equation:

$$(19)\quad E_t[y_{t+1}]=A\rho_{IS}u_t^{IS}+B(Cu_t^{IS}+D\pi_{t-1}).$$

## Problem 6.10

**(a)** With this change, equation (6.31) in the text becomes

$$(1)\quad y_t=\omega E_t[y_{t+1}]-\frac{1}{\theta}r_t+u_t^{IS}.$$

Substituting the MP curve, given by

$$(2)\quad r_t=by_t,$$

into equation (1) gives us

$$(3)\quad y_t=\omega E_t[y_{t+1}]-\frac{1}{\theta}by_t+u_t^{IS}.$$

Collecting the terms in $y_t$ yields

$$(4)\quad \left[\frac{\theta+b}{\theta}\right]y_t=\omega E_t[y_{t+1}]+u_t^{IS}.$$

Defining $\phi\equiv[\theta/(\theta+b)]$ and multiplying both sides of equation (4) by $\phi$ gives us

$$(5)\quad y_t=\phi\omega E_t[y_{t+1}]+\phi u_t^{IS}.$$

Note that equation (5) holds in all future periods so we can write

$$(6)\quad y_{t+j}=\phi\omega E_{t+j}[y_{t+j+1}]+\phi u_{t+j}^{IS}\quad\text{for }j=1,2,3,\ldots$$

Since

$$(7)\quad u_t^{IS}=\rho_{IS}u_{t-1}^{IS}+e_t^{IS},$$

where $e^{IS}$ is white noise, taking expectations of both sides of (6) as of time t implies

$$(8)\quad E_t[y_{t+j}]=\phi\omega E_t[y_{t+j+1}]+\phi\rho_{IS}^{j}u_t^{IS}.$$

In equation (8), we have used the law of iterated projections, which states that $E_t[E_{t+j}[y_{t+j+1}]]=E_t[y_{t+j+1}]$. We can now iterate equation (5) forward. That is, we first express $E_t[y_{t+1}]$ in terms of $E_t[y_{t+2}]$ and $E_t[u_{t+1}^{IS}]$. We then express $E_t[y_{t+2}]$ in terms of $E_t[y_{t+3}]$ and $E_t[u_{t+2}^{IS}]$ and so on. Doing this yields

$$(9)\quad \begin{aligned}y_t&=\phi u_t^{IS}+\phi\omega\left(\phi\omega E_t[y_{t+2}]+\phi\rho_{IS}u_t^{IS}\right)\\&=\phi u_t^{IS}+\phi^{2}\omega\rho_{IS}u_t^{IS}+\phi^{2}\omega^{2}\left(\phi\omega E_t[y_{t+3}]+\phi\rho_{IS}^{2}u_t^{IS}\right)\\&=\phi u_t^{IS}+\phi^{2}\omega\rho_{IS}u_t^{IS}+\phi^{3}\omega^{2}\rho_{IS}^{2}u_t^{IS}+\ldots+\lim_{n\to\infty}\phi^{n}\omega^{n}E_t[y_{t+n}]\\&=\frac{\phi}{1-\phi\omega\rho_{IS}}u_t^{IS}+\lim_{n\to\infty}\phi^{n}\omega^{n}E_t[y_{t+n}]\end{aligned}$$

Since both $\phi$ and $\omega$ are less than one, the second term on the right-hand-side of equation (9) will converge to 0 unless $E_t[y_{t+n}]$ diverges. As discussed in the text, for $E_t[y_{t+n}]$ to diverge, agents would have to expect y to diverge, which cannot happen. Thus assuming $\lim_{n\to\infty}\phi^{n}\omega^{n}E_t[y_{t+n}]=0$ is appropriate.

Substituting for $\phi$ in equation (9) leaves us with an expression analogous to equation (6.37) in the text:

$$(10)\quad y_t=\frac{\frac{\theta}{\theta+b}}{1-\frac{\theta}{\theta+b}\omega\rho_{IS}}u_t^{IS},$$

which simplifies to

$$(11)\quad y_t=\frac{\theta}{\theta+b-\theta\omega\rho_{IS}}u_t^{IS}.$$

From equation (11), we can see that the lower is $\omega$ — the less responsive is current demand to expectations of future output — the smaller is the effect on output of shocks to the IS curve. This is intuitive because the shocks to the IS curve are serially correlated. If $\rho_{IS}$ is positive, then a positive shock today is expected to raise future output. The less that current demand responds to that increase in expected future output, the less that output rises today.

Substituting equation (11) for output into the AS equation given by

$$(12)\quad \pi_t=\pi_{t-1}+\lambda y_t,$$

results in the following expression for inflation that is analogous to equation (6.38) in the text:

$$(13)\quad \pi_t=\pi_{t-1}+\frac{\theta\lambda}{\theta+b-\theta\omega\rho_{IS}}u_t^{IS}.$$

## Problem 6.11

**(a)** Substituting the expression for aggregate demand, $y=m-p$, into the equation that defines the optimal price for firms, $p^{*}=p+\phi y$, yields $p^{*}=p+\phi(m-p)$ or simply

$$(1)\quad p^{*}=(1-\phi)p+\phi m.$$

Substituting the aggregate price level, $p=fp^{*}$, and $m=m'$ into equation (1) yields

$$(2)\quad p^{*}=(1-\phi)fp^{*}+\phi m'.$$

Solving for $p^{*}$ gives us

$$(3)\quad p^{*}=\frac{\phi}{1-(1-\phi)f}m'.$$

Now substitute equation (3) into the expression for the aggregate price level, $p=fp^{*}$, to obtain

$$(4)\quad p=\frac{\phi f}{1-(1-\phi)f}m'.$$

Substituting equation (4) and $m=m'$ into the expression for aggregate demand, $y=m-p$, yields

$$(5)\quad y=m'-\frac{\phi f}{1-(1-\phi)f}m'=\left[\frac{1-f+\phi f-\phi f}{1-(1-\phi)f}\right]m',$$

or simply

$$(6)\quad y=\frac{(1-f)}{1-(1-\phi)f}m'.$$

**(b)** Substituting equation (3), the expression for a firm's optimal price, into the expression describing the firm's incentive to adjust its price, $Kp^{*2}$, yields

$$(7)\quad Kp^{*2}=K\left[\frac{\phi m'}{1-(1-\phi)f}\right]^{2}.$$

We need to plot this incentive to change price as a function of f, the fraction of firms that change their price. The following derivatives will be useful:

$$(8)\quad \frac{\partial\left[Kp^{*2}\right]}{\partial f}=\frac{2K(1-\phi)(\phi m')^{2}}{\left[1-(1-\phi)f\right]^{3}},$$

and

$$(9)\quad \frac{\partial^{2}\left[Kp^{*2}\right]}{\partial f^{2}}=\frac{6K(1-\phi)^{2}(\phi m')^{2}}{\left[1-(1-\phi)f\right]^{4}}.$$

When $\phi<1$, $\partial\left[Kp^{*2}\right]/\partial f>0$ and $\partial^{2}\left[Kp^{*2}\right]/\partial f^{2}>0$. From equation (7), at $f=1$, $Kp^{*2}=K[\phi m']^{2}/\phi^{2}=Km'^{2}$. At $f=0$, $Kp^{*2}=K\phi^{2}m'^{2}<Km'^{2}$ when $\phi<1$.

Thus when $\phi<1$, the incentive for a firm to adjust its price is an increasing function of how many other firms change their price. See the figure at right.

![Figure 6-12](../images/chapter6/fig6-12-incentive-to-change-price-two-cases.png)

*The profit a firm loses by not changing its price, $Kp^{*2}$, as a function of the fraction f of firms changing their price: decreasing in f when $\phi>1$ and increasing in f when $\phi<1$, with both branches equal to $Km'^{2}$ at $f=1$.*

When $\phi>1$, $\partial\left[Kp^{*2}\right]/\partial f<0$ and $\partial^{2}\left[Kp^{*2}\right]/\partial f^{2}>0$. From equation (7), at $f=1$, $Kp^{*2}=K[\phi m']^{2}/\phi^{2}=Km'^{2}$. At $f=0$, $Kp^{*2}=K\phi^{2}m'^{2}>Km'^{2}$ when $\phi>1$.

Thus when $\phi>1$, the incentive for a firm to adjust its price is a decreasing function of how many other firms change their price. See the figure.

**(c)** In the case of $\phi<1$, there can be a situation where both adjustment by all firms and adjustment by no firms are equilibria.

See the figure at right where the menu cost, Z, is assumed to be such that $K\phi^{2}m'^{2}<Z<Km'^{2}$.

![Figure 6-13](../images/chapter6/fig6-13-two-equilibria-low-menu-cost.png)

*With $\phi<1$ and $K\phi^{2}m'^{2}<Z<Km'^{2}$, the incentive curve crosses the menu-cost line once between 0 and 1, so $f=0$ (point A) and $f=1$ (point B) are both equilibria.*

Point A is an equilibrium with $f=0$. Consider the situation of a representative firm at point A. If no one else is changing their price, the profits a firm loses by not changing its price, which are given by $Kp^{*2}=K\phi^{2}m'^{2}$, are less than the menu cost of Z. Thus it is optimal for the representative firm not to change its price. This is true for all firms and thus no one changing price is an equilibrium.

Point B is also an equilibrium with $f=1$. Consider the situation of a representative firm at point B. If everyone else is changing their price, the profits a firm loses by not changing its price, $Kp^{*2}=Km'^{2}$, exceed the menu cost of Z. Thus it is optimal for the representative firm to change its price. This is true for all firms and thus everyone changing price is also an equilibrium.

In the case of $\phi>1$, there can be a situation where neither adjustment by all firms nor adjustment by no firms are equilibria. See the figure at right where the menu cost, Z, is assumed to be such that $Km'^{2}<Z<K\phi^{2}m'^{2}$.

![Figure 6-14](../images/chapter6/fig6-14-no-equilibrium-high-menu-cost.png)

*With $\phi>1$ and $Km'^{2}<Z<K\phi^{2}m'^{2}$, the incentive curve crosses the menu-cost line at $f_{EQ}$: neither $f=0$ (point A) nor $f=1$ (point B) is an equilibrium, and the unique equilibrium has a fraction $f_{EQ}$ of firms changing their price.*

Consider the situation of $f=0$ at point A. If no one else is changing their price, the profits that a representative firm would lose by not changing price, $Kp^{*2}=K\phi^{2}m'^{2}$, exceed the menu cost Z. Thus it is optimal for the firm to change its price. This is true for all firms and thus it cannot be an equilibrium for no one to change their price.

Now consider the situation of $f=1$ at point B. If everyone else is changing their price, the profits that a representative firm would lose by not changing its price, $Kp^{*2}=Km'^{2}$, are less than the menu cost of Z. Thus it is optimal for the representative firm not to change its price. This is true for all firms and thus it cannot be an equilibrium for all firms to change their price.

From this discussion, we can see that the equilibrium in this case is for fraction $f_{EQ}$ of firms to change their price. If fraction $f_{EQ}$ of firms are changing their price, the profit that a representative firm would lose by not changing its price is exactly equal to the menu cost, Z. Thus the representative firm is indifferent and there is no tendency for the economy to move away from this point where fraction $f_{EQ}$ of firms are changing their price.

## Problem 6.12

**(a)** $\pi(y_1,r^{*}(y_1))$ is the profit a firm receives at aggregate output level $y_1$, if it charges the profit-maximizing real price, $r^{*}(y_1)$. $\pi(y_1,r^{*}(y_0))$ is the profit a firm receives at aggregate output level $y_1$ if it continues to charge a real price of $r^{*}(y_0)$, which was the optimal price to charge when aggregate output was $y_0$. Thus $G=\pi(y_1,r^{*}(y_1))-\pi(y_1,r^{*}(y_0))$ is the additional profit a firm would receive if, when aggregate output changes from $y_0$ to $y_1$, the firm changes its price to its new profit-maximizing level. This represents, therefore, the firm's incentive to change its price in the face of a change in aggregate real output.

**(b)** The second-order Taylor approximation will be of the form

$$(1)\quad G\cong G\big|_{y_1=y_0}+\left[\frac{\partial G}{\partial y_1}\Big|_{y_1=y_0}\right][y_1-y_0]-\frac{1}{2}\left[\frac{\partial^{2}G}{\partial y_1^{2}}\Big|_{y_1=y_0}\right][y_1-y_0]^{2}.$$

Clearly, G evaluated at $y_1=y_0$ is equal to zero. In addition

$$(2)\quad \partial G/\partial y_1=\pi_1(y_1,r^{*}(y_1))+\pi_2(y_1,r^{*}(y_1))[r^{*\prime}(y_1)]-\pi_1(y_1,r^{*}(y_0)).$$

Evaluating this derivative at $y_1=y_0$ gives us

$$(3)\quad \partial G/\partial y_1|_{y_1=y_0}=\pi_1(y_0,r^{*}(y_0))+\pi_2(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]-\pi_1(y_0,r^{*}(y_0))=0.$$

Since $r^{*}(y_0)$ is defined implicitly by $\pi_2(y_0,r^{*}(y_0))=0$, the right-hand side of equation (3) is equal to zero.

Using equation (2) to find the second derivative of G with respect to $y_1$ gives us

$$(4)\quad \begin{aligned}\partial^{2}G/\partial y_1^{2}&=\pi_{11}(y_1,r^{*}(y_1))+\pi_{12}(y_1,r^{*}(y_1))[r^{*\prime}(y_1)]+\\&\quad\left[\pi_{21}(y_1,r^{*}(y_1))+\pi_{22}(y_1,r^{*}(y_1))r^{*\prime}(y_1)\right][r^{*\prime}(y_1)]+\pi_2(y_1,r^{*}(y_1))[r^{*\prime\prime}(y_1)]-\\&\quad\pi_{11}(y_1,r^{*}(y_0)).\end{aligned}$$

Using the fact that $\pi_2(y_1,r^{*}(y_1))=0$ and $\pi_{12}(y_1,r^{*}(y_1))=\pi_{21}(y_1,r^{*}(y_1))$, equation (4) becomes

$$(5)\quad \partial^{2}G/\partial y_1^{2}=\pi_{11}(y_1,r^{*}(y_1))+2\pi_{12}(y_1,r^{*}(y_1))[r^{*\prime}(y_1)]+\pi_{22}(y_1,r^{*}(y_1))[r^{*\prime}(y_1)]^{2}-\pi_{11}(y_1,r^{*}(y_0)).$$

Evaluating this derivative at $y_1=y_0$ leaves us with

$$(6)\quad \partial^{2}G/\partial y_1^{2}|_{y_1=y_0}=2\pi_{12}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]+\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]^{2}.$$

Now differentiate both sides of the equation that implicitly defines $r^{*}(y_0)$, $\pi_2(y_0,r^{*}(y_0))=0$, with respect to $y_0$ to obtain

$$(7)\quad \pi_{21}(y_0,r^{*}(y_0))+\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]=0,$$

and thus

$$(8)\quad \pi_{21}(y_0,r^{*}(y_0))=-\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)].$$

Substituting equation (8) into equation (6) yields

$$(9)\quad \begin{aligned}\partial^{2}G/\partial y_1^{2}|_{y_1=y_0}&=-2\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]^{2}+\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]^{2}\\&=-\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]^{2}.\end{aligned}$$

Thus, since G and $\partial G/\partial y_1$ evaluated at $y_1=y_0$ are both equal to zero, substituting equation (9) into equation (1) gives us the second-order Taylor approximation:

$$(10)\quad G\cong-\pi_{22}(y_0,r^{*}(y_0))[r^{*\prime}(y_0)]^{2}[y_1-y_0]^{2}/2.$$

**(c)** The $[r^{*\prime}(y_0)]^{2}$ component reflects the degree of real rigidity. It tells us how much the firm's profit-maximizing real price responds to changes in aggregate real output. The $\pi_{22}(y_0,r^{*}(y_0))$ component reflects insensitivity of the profit function. It tells us the curvature of the profit function and thus the cost in lost profits from the firm allowing its real price to differ from its profit-maximizing value.

## Problem 6.13

**(a)** Substituting the expression for the nominal wage, $w=\theta p$, into the aggregate price equation, $p=w+(1-\alpha)\ell-s$, yields $p=\theta p+(1-\alpha)\ell-s$. Solving for p yields

$$(1)\quad p=[(1-\alpha)\ell-s]/(1-\theta).$$

Substituting the aggregate output equation, $y=s+\alpha\ell$, and equation (1) for the price level into the aggregate demand equation, $y=m-p$, yields

$$(2)\quad s+\alpha\ell=m-[(1-\alpha)\ell-s]/(1-\theta).$$

Collecting the terms in $\ell$ leaves us with

$$(3)\quad \alpha\ell+[(1-\alpha)\ell/(1-\theta)]=m+[s/(1-\theta)]-s.$$

Obtaining a common denominator and simplifying gives us

$$(4)\quad [\alpha(1-\theta)+(1-\alpha)]\ell/(1-\theta)=m+[1-(1-\theta)]s/(1-\theta),$$

or

$$(5)\quad (1-\alpha\theta)\ell/(1-\theta)=m+[\theta s/(1-\theta)],$$

and thus finally, employment is given by

$$(6)\quad \ell=\frac{(1-\theta)m+\theta s}{(1-\alpha\theta)}.$$

Substituting equation (6) into equation (1) yields

$$(7)\quad p=\frac{(1-\alpha)[(1-\theta)m+\theta s]}{(1-\theta)(1-\alpha\theta)}-\frac{s}{(1-\theta)}.$$

Simplifying gives us

$$(8)\quad p=\frac{(1-\alpha)(1-\theta)m+(1-\alpha)\theta s-(1-\alpha\theta)s}{(1-\theta)(1-\alpha\theta)}=\frac{(1-\alpha)(1-\theta)m-(1-\theta)s}{(1-\theta)(1-\alpha\theta)}.$$

Thus, the aggregate price level is given by

$$(9)\quad p=\frac{(1-\alpha)m-s}{(1-\alpha\theta)}.$$

Substituting equation (6) into the aggregate output equation, $y=s+\alpha\ell$, and simplifying yields

$$(10)\quad y=s+\frac{\alpha(1-\theta)m+\alpha\theta s}{(1-\alpha\theta)}=\frac{s-\alpha s+\alpha(1-\theta)m+\alpha\theta s}{(1-\alpha\theta)}.$$

And therefore, output is given by

$$(11)\quad y=\frac{s+\alpha(1-\theta)m}{(1-\alpha\theta)}.$$

Finally, to get an expression for the nominal wage, substitute equation (9) into $w=\theta p$:

$$(12)\quad w=\frac{\theta[(1-\alpha)m-s]}{(1-\alpha\theta)}.$$

The next step is to see the way in which the degree of indexation affects the responsiveness of employment to monetary shocks. First, use equation (6) to find how employment varies with m:

$$(13)\quad \frac{\partial\ell}{\partial m}=\frac{(1-\theta)m+\theta s}{(1-\alpha\theta)}.$$

Taking the derivative of both sides of equation (13) with respect to $\theta$ gives us

$$(14)\quad \frac{\partial[\partial\ell/\partial m]}{\partial\theta}=\frac{(-1)[1-\alpha\theta]-(1-\theta)(-\alpha)}{(1-\alpha\theta)^{2}}=\frac{(\alpha-1)}{(1-\alpha\theta)^{2}}<0.$$

Thus an increase in the degree of indexation, $\theta$, reduces the amount that employment will change due to a given monetary shock.

The next step is to examine the way in which the degree of indexation affects the responsiveness of employment to supply shocks. First, use equation (6) to find how employment varies with s:

$$(15)\quad \frac{\partial\ell}{\partial s}=\frac{\theta}{(1-\alpha\theta)}.$$

Taking the derivative of both sides of equation (15) with respect to $\theta$ gives us

$$(16)\quad \frac{\partial[\partial\ell/\partial s]}{\partial\theta}=\frac{(1)[1-\alpha\theta]-(\theta)(-\alpha)}{(1-\alpha\theta)^{2}}=\frac{1}{(1-\alpha\theta)^{2}}>0.$$

Thus an increase in the degree of wage indexation, $\theta$, increases the amount that employment will change due to a given supply shock.

**(b)** From equation (6), the variance of employment is given by

$$(17)\quad V_{\ell}=\left[\frac{(1-\theta)}{(1-\alpha\theta)}\right]^{2}V_m+\left[\frac{\theta}{(1-\alpha\theta)}\right]^{2}V_s,$$

where we have used the fact that m and s are independent random variables with variances $V_m$ and $V_s$. We need to find the value of $\theta$ that minimizes this variance of employment. The first-order condition for this minimization is

$$(18)\quad \frac{\partial V_{\ell}}{\partial\theta}=2\left[\frac{(1-\theta)}{(1-\alpha\theta)}\right]\left[\frac{(\alpha-1)}{(1-\alpha\theta)^{2}}\right]V_m+2\left[\frac{\theta}{(1-\alpha\theta)}\right]\left[\frac{1}{(1-\alpha\theta)^{2}}\right]V_s=0.$$

Equation (18) simplifies to

$$(19)\quad 0=(1-\theta)(\alpha-1)V_m+\theta V_s.$$

Collecting the terms in $\theta$ gives us

$$(20)\quad \theta[(1-\alpha)V_m+V_s]=(1-\alpha)V_m.$$

Thus the optimal degree of wage indexation is

$$(21)\quad \theta=\frac{(1-\alpha)V_m}{(1-\alpha)V_m+V_s}.$$

Given the result in part (a) — that indexation reduces the impact on employment of monetary shocks but increases the impact from supply shocks — equation (21) is intuitive. First, if $V_s=0$ — so that there are no supply shocks — the optimal degree of indexation is one. In addition, the larger is the variance of the supply shocks relative to the variance of the monetary shocks, the lower is the optimal degree of indexation.

**(c)(i)** As stated in the problem:

$$(22)\quad y_i=y-\phi(w_i-w),$$

where $\phi\equiv\alpha\eta/[\alpha+(1-\alpha)\eta]$. Since $w=\theta p$ and $w_i=\theta_i p$, equation (22) becomes

$$(23)\quad y_i=y-\phi(\theta_i p-\theta p)=y-(\theta_i-\theta)\phi p.$$

From the production function, $y_i=s+\alpha\ell_i$ and $y=s+\alpha\ell$ and thus we can write

$$(24)\quad y_i-y=\alpha(\ell_i-\ell).$$

Solving equation (24) for employment at firm i yields

$$(25)\quad \ell_i=\ell+(1/\alpha)(y_i-y).$$

Substituting equation (23) for $y_i-y$ into equation (25) gives us

$$(26)\quad \ell_i=\ell-(1/\alpha)(\theta_i-\theta)\phi p.$$

Substituting equation (6) for aggregate employment and equation (9) for the price level into equation (26) gives us

$$(27)\quad \ell_i=\frac{(1-\theta)m+\theta s}{(1-\alpha\theta)}-\frac{(\theta_i-\theta)\phi[(1-\alpha)m-s]}{\alpha(1-\alpha\theta)}=\frac{1}{\alpha(1-\alpha\theta)}\left[\alpha(1-\theta)m+\alpha\theta s-(\theta_i-\theta)\phi[(1-\alpha)m-s]\right],$$

which implies

$$(28)\quad \ell_i=\frac{1}{\alpha(1-\alpha\theta)}\{m[\alpha(1-\theta)-(\theta_i-\theta)\phi(1-\alpha)]+s[\alpha\theta+(\theta_i-\theta)\phi]\}.$$

**(c)(ii)** From equation (28), the variance of employment at firm i is given by

$$(29)\quad \mathrm{Var}(\ell_i)=\left[\frac{\alpha(1-\theta)-(\theta_i-\theta)\phi(1-\alpha)}{\alpha(1-\alpha\theta)}\right]^{2}V_m+\left[\frac{\alpha\theta+(\theta_i-\theta)\phi}{\alpha(1-\alpha\theta)}\right]^{2}V_s.$$

The first-order condition for the value of the degree of wage indexation at firm i, $\theta_i$, that minimizes the variance of employment at firm i is

$$(30)\quad \frac{\partial\mathrm{Var}(\ell_i)}{\partial\theta_i}=2\left[\frac{\alpha(1-\theta)-(\theta_i-\theta)\phi(1-\alpha)}{\alpha(1-\alpha\theta)}\right][-\phi(1-\alpha)]V_m+2\left[\frac{\alpha\theta+(\theta_i-\theta)\phi}{\alpha(1-\alpha\theta)}\right]\phi V_s=0.$$

Equation (30) simplifies to

$$(31)\quad \{\alpha(1-\theta)-\theta_i[\phi(1-\alpha)]+\theta\phi(1-\alpha)\}\phi(1-\alpha)V_m=(\alpha\theta+\theta_i\phi-\theta\phi)\phi V_s,$$

which implies

$$(32)\quad \theta_i\phi^{2}V_s+\theta_i[\phi(1-\alpha)]^{2}V_m=[\alpha(1-\theta)+\theta\phi(1-\alpha)]\phi(1-\alpha)V_m-(\alpha\theta-\theta\phi)\phi V_s.$$

Thus $\theta_i$ is given by

$$(33)\quad \theta_i=\frac{[\alpha(1-\theta)+\theta\phi(1-\alpha)]\phi(1-\alpha)V_m-[\theta(\phi-\alpha)]\phi V_s}{\phi^{2}V_s+[\phi(1-\alpha)]^{2}V_m}.$$

**(c)(iii)** We need to find a value of $\theta$ such that the first-order condition given by equation (31) holds when $\theta_i=\theta$. That is, we need to find a value of $\theta$ such that if economy-wide indexation is given by $\theta$, the representative firm, in order to minimize its employment fluctuations, wishes to choose $\theta$ as well. Setting $\theta_i=\theta$ in equation (31) gives us

$$(34)\quad \alpha(1-\theta)\phi(1-\alpha)V_m=\alpha\theta\phi V_s,$$

which implies

$$(35)\quad \theta[V_s+(1-\alpha)V_m]=(1-\alpha)V_m.$$

Thus the Nash-equilibrium value of $\theta$ is

$$(36)\quad \theta^{EQ}=\frac{(1-\alpha)V_m}{(1-\alpha)V_m+V_s}.$$

This is exactly the same value of $\theta$ we found in part (b); see equation (21). The value of $\theta$ that minimizes the variance of aggregate fluctuations in employment is also a Nash equilibrium. Given that other firms are choosing $\theta^{EQ}$ as their degree of wage indexation, it is optimal for any individual firm to choose $\theta^{EQ}$ as well.

## Problem 6.14

**(a)** We can use the intuitive reasoning employed to explain equation (11.27) in Chapter 11. Consider an asset that "pays" — c when the individual climbs a palm tree and pays $\bar u$ when an individual trades and eats another's coconut. Assume that this asset is being priced by risk-neutral investors with required rate of return equal to r, the individual's discount rate. Since the expected present value of this asset is the same as the individual's expected value of lifetime utility, the asset must have price $V_P$ while the individual is looking for palm trees and price $V_C$ while the individual is looking for other people with coconuts.

For the asset to be held, it must provide an expected rate of return of r. That is, its dividends per unit time plus any expected capital gains or losses per unit time, must equal $rV_P$. When the individual is looking for palm trees, there are no dividends per unit time. There is a probability b per unit time of a capital "gain" of $(V_C-V_P)-c$; if the individual finds a palm tree and climbs it, the difference in the price of the asset is $V_C-V_P$ and the asset "pays" $-$c at that time. Thus we have

$$(1)\quad rV_P=b(V_C-V_P-c).$$

**(b)** The asset must have price $V_C$ while the individual is looking for others with coconuts and must provide an expected rate of return of r. Thus its dividends per unit time plus any expected capital gains or losses per unit time, must equal $rV_C$. When the individual is looking for others with coconuts, there are no dividends per unit time. There is a probability aL per unit time of a capital gain of $(V_P-V_C)+\bar u$; if the individual finds someone else with a coconut, trades and eats that coconut, the change in the price of the asset is $(V_P-V_C)$ and the asset pays $\bar u$ at that time. Thus we have

$$(2)\quad rV_C=aL(V_P-V_C+\bar u).$$

**(c)** Solving for $V_P$ in equation (2) gives us

$$(3)\quad V_P=(rV_C/aL)+V_C-\bar u.$$

Substituting equation (3) into equation (1) yields

$$(4)\quad r[(rV_C/aL)+V_C-\bar u]=b[V_C-(rV_C/aL)-V_C+\bar u-c].$$

Collecting terms in $V_C$ gives us

$$(5)\quad V_C[(r^{2}/aL)+r+(br/aL)]=r\bar u+b\bar u-bc.$$

Equation (5) can be rewritten as

$$(6)\quad V_C[r(r+aL+b)]/aL=\bar u(r+b)-bc.$$

Thus finally, the value of being in state C is given by

$$(7)\quad V_C=\frac{aL[\bar u(r+b)-bc]}{r(r+aL+b)}.$$

Substituting equation (7) into equation (3) yields the following value of being in state P:

$$(8)\quad V_P=\frac{\bar u(r+b)-bc}{r+aL+b}+\frac{aL[\bar u(r+b)-bc]}{r(r+aL+b)}-\bar u.$$

Subtracting equation (8) from equation (7) gives us

$$(9)\quad V_C-V_P=-\left[\frac{\bar u(r+b)-bc}{r+aL+b}\right]+\bar u=\frac{-\bar u r-\bar u b+bc+\bar u r+\bar u aL+\bar u b}{r+aL+b},$$

or simply

$$(10)\quad V_C-V_P=\frac{bc+\bar u aL}{r+aL+b}.$$

**(d)** For a steady state in which L—the total number of people carrying coconuts—is constant, the flows out of state C must equal the flows into state C. That is, the number of people finding a trading partner and eating their coconut per unit time must equal the number of people finding and climbing a tree per unit time.

The number of people leaving state C per unit time is given by the probability of finding a trading partner, aL, multiplied by the number of people with coconuts and looking for a trading partner, L. The number of people entering state C per unit time is given by the probability of finding a tree, b, multiplied by the number of people looking for a tree, $(N-L)$. For a steady state, these two must be equal. That is, a steady state requires

$$(11)\quad (aL)L=b(N-L).$$

Rearranging equation (11), we have the following quadratic equation in L:

$$(12)\quad aL^{2}+bL-bN=0.$$

Using the quadratic formula gives us

$$(13)\quad L=\frac{-b\pm\sqrt{b^{2}+4abN}}{2a}=\frac{-b\pm\sqrt{9b^{2}}}{2a}=\frac{b}{a},$$

where we have used the given condition that $aN=2b$. Also note that we can ignore the solution with $L=-2b/a<0$.

**(e)** For such a steady-state equilibrium, the gain to an individual from climbing a tree, $V_C-V_P$, which represents moving from having the value of being in state P to the value of being in state C, must be greater than or equal to the cost to the individual of climbing the tree, c. That is, for a steady-state equilibrium where everyone who finds a palm tree actually climbs it, we require

$$(14)\quad V_C-V_P\geq c.$$

Substituting the steady-state value of $L=b/a$ from equation (13) into the expression for $V_C-V_P$ given in equation (10), we have

$$(15)\quad V_C-V_P=\frac{bc+\bar u a(b/a)}{r+a(b/a)+b}=\frac{bc+b\bar u}{r+2b}.$$

Substituting equation (15) into inequality (14) yields

$$(16)\quad \frac{bc+b\bar u}{r+2b}\geq c,$$

which implies that

$$(17)\quad bc+b\bar u\geq c(r+2b),$$

or

$$(18)\quad c(r+2b-b)\leq b\bar u.$$

Thus the cost of climbing a tree must be such that

$$(19)\quad c\leq b\bar u/(r+b).$$

Note that the maximum possible cost for which it is optimal to always climb a tree when one is found (as long as everyone else is doing so) is increasing in the utility gained from eating a coconut and decreasing in the individual's discount rate.

**(f)** The situation in which no one who finds a tree climbs it is a steady-state equilibrium for any $c>0$. If no one else is climbing a tree when they find one, it is optimal for an individual not to climb a tree when she finds one. If the individual were to climb a tree and pick a coconut, she would lose c units of utility with no hope of ever trading with someone else. If she does not climb the tree, she loses no utility. Thus it is optimal not to climb the tree. The decision process is the same for every individual who comes across a tree. Thus no one climbing a tree, or $L=0$, is a steady-state equilibrium for any $c>0$. This implies that for $0<c\leq b\bar u/(r+b)$, there is more than one steady-state equilibrium. We have shown two: $L=0$ and $L=b/a$.

In the situation of multiple equilibria, the one with $L=b/a$ involves higher welfare than the one with $L=0$. We have shown that in part (e), with $c\leq b\bar u/(r+b)$, individuals end up gaining utility each time they climb a tree. That is why they do it. They know that the utility they will eventually receive by trading their coconut outweighs the cost of climbing the tree to obtain their coconut. Thus the equilibrium in which people go through a cycle of searching, climbing, searching, trading and eating, generates positive utility for the individual. In the equilibrium with $L=0$, people never achieve any positive utility since they never trade and obtain the $\bar u$ units of utility from eating another person's coconut.

## Problem 6.15

**(a)** The individual's problem is to choose labor supply, $L_i$, to maximize expected utility, conditional on the realization of $P_i$. Since $L_i=Y_i$, the problem is

$$(1)\quad \max_{Y_i}E[(C_i-(1/\gamma)Y_i^{\gamma})|P_i]$$

Substituting $C_i=P_iQ_i/P$ and $Q_i=L_i$ gives us

$$(2)\quad \max_{Y_i}E\left[\left(\frac{P_iY_i}{P}-\frac{1}{\gamma}Y_i^{\gamma}\right)\Big|P_i\right].$$

Since only P is uncertain, this can be rewritten as

$$(3)\quad \max_{Y_i}E[(P_i/P)|P_i]Y_i-(1/\gamma)Y_i^{\gamma}.$$

The first-order condition is given by

$$(4)\quad E[(P_i/P)|P_i]-Y_i^{\gamma-1}=0,$$

or

$$(5)\quad Y_i^{\gamma-1}=E[(P_i/P)|P_i].$$

Thus optimal labor supply is given by

$$(6)\quad Y_i=\{E[(P_i/P)|P_i]\}^{1/(\gamma-1)}.$$

Taking the log of both sides of equation (6) and defining $y_i\equiv\ln Y_i$ yields

$$(7)\quad y_i=[1/(\gamma-1)]\ln E[(P_i/P)|P_i].$$

**(b)** The amount of labor the individual supplies if she follows the certainty-equivalence rule is given by (in logs)

$$(8)\quad \ell_i=[1/(\gamma-1)]E[\ln(P_i/P)|P_i].$$

Since $\ln(P_i/P)$ is a concave function of $(P_i/P)$, by Jensen's inequality $\ln E[(P_i/P)|P_i]>E[\ln(P_i/P)|P_i]$. Thus the amount of labor the individual supplies if she follows the certainty-equivalence rule is less than the optimal amount derived in part (a).

**(c)** We are given that

$$(9)\quad \ln(P_i/P)=E[\ln(P_i/P)|P_i]+u_i,\quad u_i\sim N(0,V_u).$$

Taking the exponential function of both sides of equation (9) yields

$$(10)\quad P_i/P=e^{E[\ln(P_i/P)|P_i]}e^{u_i}.$$

Now take the expected value, conditional on $P_i$, of both sides of equation (10):

$$(11)\quad E[P_i/P|P_i]=e^{E[\ln(P_i/P)|P_i]}E[e^{u_i}|P_i].$$

Taking the natural log of both sides of equation (11) yields

$$(12)\quad \ln E[P_i/P|P_i]=E[\ln(P_i/P)|P_i]+\ln E[e^{u_i}|P_i].$$

Note that $\ln E[e^{u_i}|P_i]$ is just a constant that is independent of $P_i$. Substituting equation (12) into equation (7), the expression for the optimal amount of (log) labor supply, gives us

$$(13)\quad \ell_i=[1/(\gamma-1)]\cdot\{E[\ln(P_i/P)|P_i]+\ln E[e^{u_i}|P_i]\},$$

or simply

$$(14)\quad \ell_i=[1/(\gamma-1)]\cdot E[\ln(P_i/P)|P_i]+[1/(\gamma-1)]\cdot[\ln E[e^{u_i}|P_i]].$$

The first term on the right-hand side of equation (14), $[1/(\gamma-1)]E[\ln(P_i/P)|P_i]$, is the certainty-equivalence choice of (log) labor supply and the second term is a constant. Thus the $\ell_i$ that maximizes expected utility differs from the certainty-equivalence rule only by a constant.

## Problem 6.16

**(a)** Model (i) is given by

$$(1)\quad y_t=a^{\prime}z_{t-1}+be_t+v_t.$$

This model says that only the unexpected component of money, $e_t$, affects output. Model (ii) is given by

$$(2)\quad y_t=\alpha^{\prime}z_{t-1}+\beta m_t+v_t.$$

This model says that all money matters for output.

Substituting the assumption about monetary policy, $m_t=c^{\prime}z_{t-1}+e_t$, into equation (2) yields

$$(3)\quad y_t=\alpha^{\prime}z_{t-1}+\beta[c^{\prime}z_{t-1}+e_t]+v_t,$$

and collecting terms in $z_{t-1}$ gives us

$$(4)\quad y_t=(\alpha^{\prime}+\beta c^{\prime})z_{t-1}+\beta e_t+v_t.$$

The models given by equations (1) and (4) cannot be distinguished from one another. Given some $a^{\prime}$ and b, $\alpha^{\prime}=a^{\prime}-\beta c^{\prime}$ and $\beta=b$ have the same predictions. Intuitively, it is not possible to separate the direct effect of the z's on output from any possible indirect effect they may have through monetary policy. So it could be the case that only unexpected money matters and the effect of the z's on output that we observe is simply their direct effect. However, it could also be the case that the expected component of money affects output and thus the effect of the z's that we observe consists of both the direct and indirect effects.

**(b)** Substituting the new assumption about monetary policy, $m_t=c^{\prime}z_{t-1}+\gamma^{\prime}w_{t-1}+e_t$, into model (ii) yields

$$(5)\quad y_t=\alpha^{\prime}z_{t-1}+\beta[c^{\prime}z_{t-1}+\gamma^{\prime}w_{t-1}+e_t]+v_t,$$

or collecting the $z_{t-1}$ terms gives us

$$(6)\quad y_t=(\alpha^{\prime}+\beta c^{\prime})z_{t-1}+\beta\gamma^{\prime}w_{t-1}+\beta e_t+v_t.$$

In this case, it is possible to distinguish between the two theories. Model (i), only unexpected money matters, predicts that the coefficients on the w's should be zero. Model (ii), all money matters, does not predict this. Intuitively, since the w's do not directly affect output, if they are correlated with output it must be due to their indirect effect through their impact on the money supply.

## Problem 6.17

**(a)** Substitute the aggregate price level, $p=qp^{\mathrm{r}}+(1-q)p^{\mathrm{f}}$, into the expression for the price set by flexible-price firms, $p^{\mathrm{f}}=(1-\phi)p+\phi m$, to yield

$$(1)\quad p^{\mathrm{f}}=(1-\phi)[qp^{\mathrm{r}}+(1-q)p^{\mathrm{f}}]+\phi m.$$

Solving for $p^{\mathrm{f}}$ yields

$$(2)\quad p^{\mathrm{f}}[1-(1-\phi)(1-q)]=(1-\phi)qp^{\mathrm{r}}+\phi m.$$

Since $1-(1-\phi)(1-q)=q+\phi-\phi q=\phi+(1-\phi)q$, equation (2) can be rewritten as

$$(3)\quad p^{\mathrm{f}}[\phi+(1-\phi)q]=(1-\phi)qp^{\mathrm{r}}+\phi m,$$

and thus finally

$$(4)\quad p^{\mathrm{f}}=\frac{(1-\phi)q}{\phi+(1-\phi)q}p^{\mathrm{r}}+\frac{\phi}{\phi+(1-\phi)q}m=p^{\mathrm{r}}+\frac{\phi}{\phi+(1-\phi)q}(m-p^{\mathrm{r}}).$$

**(b)** Since rigid-price firms set $p^{\mathrm{r}}=(1-\phi)Ep+\phi Em$, we need to solve for Ep, the expectation of the aggregate price level. Taking the expected value of both sides of $p=qp^{\mathrm{r}}+(1-q)p^{\mathrm{f}}$ gives us

$$(5)\quad Ep=qp^{\mathrm{r}}+(1-q)Ep^{\mathrm{f}}.$$

Thus we have

$$(6)\quad p^{\mathrm{r}}=(1-\phi)[qp^{\mathrm{r}}+(1-q)Ep^{\mathrm{f}}]+\phi Em.$$

The rigid-price firms know how the flexible-price firms will set their price. That is, they know that flexible-price firms will use equation (4) to set their prices. Thus the rational expectation of the price set by the flexible-price firms is

$$(7)\quad Ep^{\mathrm{f}}=p^{\mathrm{r}}+\frac{\phi}{\phi+(1-\phi)q}(Em-p^{\mathrm{r}}).$$

Substituting equation (7) into equation (6) yields

$$(8)\quad p^{\mathrm{r}}=(1-\phi)\left\{qp^{\mathrm{r}}+(1-q)\left[p^{\mathrm{r}}+\frac{\phi}{\phi+(1-\phi)q}(Em-p^{\mathrm{r}})\right]\right\}+\phi Em,$$

which implies

$$(9)\quad p^{\mathrm{r}}=(1-\phi)p^{\mathrm{r}}+\phi Em+\frac{(1-\phi)(1-q)\phi}{\phi+(1-\phi)q}(Em-p^{\mathrm{r}}).$$

Defining $C\equiv[(1-\phi)(1-q)\phi]/[\phi+(1-\phi)q]$, we can rewrite equation (9) as

$$(10)\quad p^{\mathrm{r}}=[1-(1-\phi)+C]=(\phi+C)Em,$$

or

$$(11)\quad p^{\mathrm{r}}(\phi+C)=(\phi+C)Em,$$

and thus finally

$$(12)\quad p^{\mathrm{r}}=Em.$$

Rigid-price firms simply set their prices equal to the expected value of the nominal money stock.

**(c)** The aggregate price level is given by

$$(13)\quad p=qp^{\mathrm{r}}+(1-q)p^{\mathrm{f}}.$$

Substituting equation (4) for $p^{\mathrm{f}}$ into equation (13) yields

$$(14)\quad p=qp^{\mathrm{r}}+(1-q)\left[p^{\mathrm{r}}+\frac{\phi}{\phi+(1-\phi)q}(m-p^{\mathrm{r}})\right]=p^{\mathrm{r}}+\frac{(1-q)\phi}{\phi+(1-\phi)q}(m-p^{\mathrm{r}}).$$

Finally, from equation (12), we know that $p^{\mathrm{r}}=Em$. Thus the aggregate price level is

$$(15)\quad p=Em+\frac{(1-q)\phi}{\phi+(1-\phi)q}(m-Em).$$

We know that $y=m-p$. Adding and subtracting Em on the right-hand side of this expression yields

$$(16)\quad y=Em+(m-Em)-p.$$

Substituting equation (15) into equation (16) yields

$$(17)\quad y=(m-Em)-\frac{(1-q)\phi}{\phi+(1-\phi)q}(m-Em)=\frac{\phi+(1-\phi)q-(1-q)\phi}{\phi+(1-\phi)q}(m-Em),$$

which simplifies to

$$(18)\quad y=\frac{q}{\phi+(1-\phi)q}(m-Em).$$

**(c)(i)** From equations (15) and (18), we can see that anticipated changes in m affect only prices. Specifically, consider the effects of an upward shift in the entire distribution of m, with the realization of m - Em held fixed. From equation (18) we can see that this will have no effects on real output. In this case, rigid-price firms get to set their price knowing that m has changed and thus incorporate it into their price-setting decision.

**(c)(ii)** Unanticipated changes in m affect real output. That is, a higher value of m given its distribution—that is, given Em—does raise y as we can see from equation (18). In this case, the rigid-price firms do not get to observe the higher realization of m and cannot incorporate it into their price-setting decision and hence the economy does not achieve the flexible-price equilibrium.

In addition, flexible-price firms are reluctant to allow their real prices to change. One can show that

$$(19)\quad \frac{\partial y}{\partial\phi}=\frac{-(1-q)q}{[\phi+(1-\phi)q]^{2}}[m-Em].$$

The derivative in equation (19) is negative for $m>Em$.

Thus a lower value of $\phi$ —a higher degree of "real rigidity"—leads to a higher level of output for any given positive realization of m - Em. This means that the impact on real output of an unanticipated increase in aggregate demand is larger the larger is the degree of real rigidity or the more reluctant are flexible-price firms to allow their real prices to vary.
