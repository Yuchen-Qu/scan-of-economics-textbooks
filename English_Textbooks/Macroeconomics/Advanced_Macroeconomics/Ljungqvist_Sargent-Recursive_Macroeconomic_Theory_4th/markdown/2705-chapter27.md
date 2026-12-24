---
title: "Chapter 27 Fiscal-Monetary Theories of Inflation"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1202–1209"
printed_pages: "1163–1170"
transcribed: "2026-12-24"
---

### 27.7. Concluding remarks

Besides shedding light on a number of monetary doctrines, this chapter has brought out the special importance of the initial date $t=0$ in the analysis. This point is especially pronounced in Woodford's (1995) model where the initial interest-bearing government debt $B_0$ is not indexed but rather denominated in nominal terms. So, although the construction of a perfect foresight equilibrium ensures that all future issues of nominal bonds will *ex post* yield the real rates of return that are needed to entice the households to hold these bonds, the realized real return on the initial nominal bonds can be anything, depending on the price level $p_0$. Activities at the initial date were also important when we considered dynamic optimal taxation in chapter 16.

Monetary issues are also discussed in other chapters of the book. Chapters 9 and 18 study money in overlapping generations models and Bewley models, respectively. Chapters 28 and 29 present other explicit environments that give rise to a positive value of fiat money: Townsend's turnpike model and the Kiyotaki-Wright search model.

### Exercises

#### *Exercise 27.1*　Why deficits in Italy and Brazil were once extraordinary proportions of GDP

The government's budget constraint can be written as

$$g_t - \tau_t + \frac{b_t}{R_{t-1}}(R_{t-1}-1) = \frac{b_{t+1}}{R_t} - \frac{b_t}{R_{t-1}} + \frac{M_{t+1}}{p_t} - \frac{M_t}{p_t}. \tag{1}$$

The left side is the real gross-of-interest government deficit; the right side is change in the real value of government liabilities between $t-1$ and $t$.

Government budgets often report the *nominal* gross-of-interest government deficit, defined as

$$p_t(g_t-\tau_t) + p_t b_t\left(1-\frac{1}{R_{t-1}p_t/p_{t-1}}\right),$$

and their ratio to nominal GNP, $p_t y_t$, namely,

$$\left[(g_t-\tau_t)+b_t\left(1-\frac{1}{R_{t-1}p_t/p_{t-1}}\right)\right]/y_t.$$

For countries with a large $b_t$ (e.g., Italy), this number can be very big even with a moderate rate of inflation. For countries with a rapid inflation rate, like Brazil in 1993, this number sometimes comes in at 30 percent of GDP. Fortunately, this number overstates the magnitude of the government's "deficit problem," and there is a simple adjustment to the interest component of the deficit that renders a more accurate picture of the problem. In particular, notice that the real values of the interest component of the real and nominal deficits are related by

$$b_t\left(1-\frac{1}{R_{t-1}}\right) = \alpha_t b_t\left(1-\frac{1}{R_{t-1}p_t/p_{t-1}}\right),$$

where

$$\alpha_t = \frac{R_{t-1}-1}{R_{t-1}-p_{t-1}/p_t}.$$

Thus, we should multiply the real value of nominal interest payments $b_t[1-p_{t-1}/(R_{t-1}p_t)]$ by $\alpha_t$ to get the real interest component of the debt that appears on the left side of equation (1).

**a.**　Compute $\alpha_t$ for a country that has a $b_t/y$ ratio of .5, a gross real interest rate of 1.02, and a zero net inflation rate.

**b.**　Compute $\alpha$ for a country that has a $b_t/y$ ratio of .5, a gross real interest rate of 1.02, and a 100 percent per year net inflation rate.

#### *Exercise 27.2*　A strange example of Brock (1974)

Consider an economy consisting of a government and a representative household. There is one consumption good, which is not produced and not storable. The exogenous supply of the good at time $t\geq 0$ is $y_t=y>0$. The household owns the good. At time $t$ the representative household's preferences are ordered by

$$\sum_{t=0}^{\infty}\beta^t\{\ln c_t + \gamma \ln(m_{t+1}/p_t)\}, \tag{1}$$

where $c_t$ is the household's consumption at $t$, $p_t$ is the price level at $t$, and $m_{t+1}/p_t$ is the real balances that the household carries over from time $t$ to $t+1$. Assume that $\beta\in(0,1)$ and $\gamma>0$. The household maximizes equation (1) over choices of $\{c_t,m_{t+1}\}$ subject to the sequence of budget constraints

$$c_t + m_{t+1}/p_t = y_t - \tau_t + m_t/p_t,\quad t\geq 0, \tag{2}$$

where $\tau_t$ is a lump-sum tax due at $t$. The household faces the price sequence $\{p_t\}$ as a price taker and has given initial value of nominal balances $m_0$.

At time $t$ the government faces the budget constraint

$$g_t = \tau_t + (M_{t+1}-M_t)/p_t,\quad t\geq 0, \tag{3}$$

where $M_t$ is the amount of currency that the government has outstanding at the beginning of time $t$ and $g_t$ is government expenditures at time $t$. In equilibrium, we require that $M_t=m_t$ for all $t\geq 0$. The government chooses sequences of $\{g_t,\tau_t,M_{t+1}\}_{t=0}^{\infty}$ subject to the budget constraints (3) being satisfied for all $t\geq 0$ and subject to the given initial value $M_0=m_0$.

**a.**　Define a *competitive equilibrium*.

For the remainder of this problem assume that $g_t=g<y$ for all $t\geq 0$, and that $\tau_t=\tau$ for all $t\geq 0$. Define a *stationary equilibrium* as an equilibrium in which the rate of return on currency is constant for all $t\geq 0$.

**b.**　Find conditions under which there exists a stationary equilibrium for which $p_t>0$ for all $t\geq 0$. Derive formulas for real balances and the rate of return on currency in that equilibrium, given that it exists. Is the stationary equilibrium unique?

**c.**　Find a first-order difference equation in the equilibrium level of real balances $h_t=M_{t+1}/p_t$ whose satisfaction ensures equilibrium (possibly nonstationary).

**d.**　Show that there is a fixed point of this difference equation with positive real balances, provided that the condition that you derived in part b is satisfied. Show that this fixed point agrees with the level of real balances that you computed in part b.

#### *Exercise 27.3*　Optimal inflation tax in a cash-in-advance model

Consider the version of Ireland's (1997) model described in the text, but assume perfect competition (i.e., $\alpha=0$) with flexible market-clearing wages. Suppose now that the government must finance a constant amount of purchases $g$ in each period by levying flat-rate labor taxes and raising seigniorage. Solve the optimal taxation problem under commitment.

#### *Exercise 27.4*　Deficits, inflation, and anticipated monetary shocks, donated by Rodolfo Manuelli

Consider an economy populated by a large number of identical individuals. Preferences over consumption and leisure are given by

$$\sum_{t=0}^{\infty}\beta^t c_t^\alpha \ell_t^{1-\alpha},$$

where $0<\alpha<1$. Assume that leisure is positively related – this is just a reduced form of a shopping-time model – to the stock of real money balances, and negatively related to a measure of transactions:

$$\ell_t = A(m_{t+1}/p_t)/c_t^\eta,\quad A>0,$$

and $\alpha-\eta(1-\alpha)>0$. Each individual owns a tree that drops $y$ units of consumption per period (dividends). There is a government that issues one-period real bonds, money, and collects taxes (lump-sum) to finance spending. Per capita spending is equal to $g$. Thus, consumption equals $c=y-g$. The government's budget constraint is:

$$g_t + B_t = \tau_t + B_{t+1}/R_t + (M_{t+1}-M_t)/p_t.$$

Let the rate of return on money be $R_{mt}=p_t/p_{t+1}$. Let the nominal interest rate at time $t$ be $1+i_t=R_t p_{t+1}/p_t=R_t\pi_t$.

**a.**　Derive the demand for money, and show that it decreases with the nominal interest rate.

**b.**　Suppose that the government policy is such that $g_t=g$, $B_t=B$ and $\tau_t=\tau$. Prove that the real interest rate, $R$, is constant and equal to the inverse of the discount factor.

**c.**　Define the deficit as $d$, where $d=g+(B/R)(R-1)-\tau$. What is the highest possible deficit that can be financed in this economy? An economist claims that increases in $d$, which leave $g$ unchanged, will result in increases in the inflation rate. Discuss this view.

**d.**　Suppose that the economy is open to international capital flows and that the world interest rate is $R^*=\beta^{-1}$. Assume that $d=0$, and that $M_t=M$. At $t=T$, the government increases the money supply to $M'=(1+\mu)M$. This increase in the money supply is used to purchase (government) bonds. This, of course, results in a smaller deficit at $t>T$. (In this case, it will result in a surplus.) However, the government also announces its intention to cut taxes (starting at $T+1$) to bring the deficit back to zero. Argue that this open market operation will have the effect of increasing prices at $t=T$ by $\mu$; $p'=(1+\mu)p$, where $p$ is the price level from $t=0$ to $t=T-1$.

**e.**　Consider the same setting as in d. Suppose now that the open market operation is announced at $t=0$ (it still takes place at $t=T$). Argue that prices will increase at $t=0$ and, in particular, that the rate of inflation between $T-1$ and $T$ will be less than $1+\mu$.

#### *Exercise 27.5*　Interest elasticity of the demand for money, donated by Rodolfo Manuelli

Consider an economy in which the demand for money satisfies

$$m_{t+1}/p_t = F(c_t,R_{mt}/R_t),$$

where $R_{mt}=p_t/p_{t+1}$ and $R_t$ is the one-period interest rate. Consider the following open market operation: At $t=0$, the government sells bonds and "destroys" the money it receives in exchange for those bonds. No other real variables, e.g., government spending or taxes, are changed. Find conditions on the income elasticity of the demand for money such that the decrease in money balances at $t=0$ results in an increase in the price level at $t=0$.

#### *Exercise 27.6*　Dollarization, donated by Rodolfo Manuelli

In recent years, several countries, e.g., Argentina and countries hit by the Asian crisis, have considered the possibility of giving up their currencies in favor of the U.S. dollar. Consider a country, say $A$, with deficit $d$ and inflation rate $\pi=1/R_m$. Output and consumption are constant, and hence the real interest rate is fixed, with $R=\beta^{-1}$. The (gross-of-interest-payments) deficit is $d$, with

$$d = g - \tau + (B/R)(R-1).$$

Let the demand for money be $m_{t+1}/p_t=F(c_t,R_{mt}/R_t)$, and assume that $c_t=y-g$. Thus, the steady-state government budget constraint is

$$d = F(y-g,\beta R_m)(1-R_m)>0.$$

Assume that the country is considering, at $t=0$, the retirement of its money in exchange for dollars. The government promises to give to each person who brings a "peso" to the Central Bank $1/e$ dollars, where $e$ is the exchange rate (in pesos per dollar) between the country's currency and the U.S. dollar. Assume that the U.S. inflation rate (before and after the switch) is given and equal to $\pi^*=1/R_m^*<\pi$, and that the country is on the "good" part of the Laffer curve.

**a.**　If you are advising the government of $A$, how much would you say that it should demand from the U.S. government to make the switch? Why?

**b.**　After the dollarization takes place, the government understands that it needs to raise taxes. Economist 1 argues that the increase in taxes (on a per period basis) will equal the loss of revenue from inflation – $F(y-g,\beta R_m)(1-R_m)$ – while Economist 2 claims that this is an overestimate. More precisely, he or she claims that if the government is a good negotiator vis-à-vis the U.S. government, taxes need only increase by $F(y-g,\beta R_m)(1-R_m)-F(y-g,\beta R_m^*)(1-R_m^*)$ per period. Discuss these two views.

#### *Exercise 27.7*　Currency boards, donated by Rodolfo Manuelli

In the last few years, several countries, e.g., Argentina (1991), Estonia (1992), Lithuania (1994), Bosnia (1997) and Bulgaria (1997), have adopted the currency board model of monetary policy. In a nutshell, a currency board is a commitment on the part of the country to fully back its domestic currency with foreign-denominated assets. For simplicity, assume that the foreign asset is the U.S. dollar.

The government's budget constraint is given by

$$g_t + B_t + B_{t+1}^* e/(Rp_t) = \tau_t + B_{t+1}/R + B_t^* e/p_t + (M_{t+1}-M_t)/p_t,$$

where $B_t^*$ is the stock of one-period bonds, denominated in dollars, held by this country, $e$ is the exchange rate (pesos per dollar), and $1/R$ is the price of one-period bonds (both domestic and dollar denominated). Note that the budget constraint equates the real value of income and liabilities in units of consumption goods.

The currency board "contract" requires that the money supply be fully backed. One interpretation of this rule is that the domestic money supply is

$$M_t = e B_t^*.$$

Thus, the right side is the local currency value of foreign reserves (in bonds) held by the government, while the left side is the stock of money. Finally, let the law of one price hold: $p_t=e p_t^*$, where $p_t^*$ is the foreign (U.S.) price level.

**a.**　Assume that $B_t=B$, and that foreign inflation is zero, $p_t^*=p^*$. Show that even in this case, the properties of the demand for money – which you may take to be given by $F(y-g,\beta R_m)$ – are important in determining total revenue. In particular, explain how a permanent increase in $y$, income per capita, allows the government to lower taxes (permanently).

**b.**　Assume that $B_t=B$. Let foreign inflation be positive, that is, $\pi^*>1$. In this case, the price in dollars of a one-period dollar-denominated bond is $1/(R\pi^*)$. Go as far as you can describing the impact of foreign inflation on domestic inflation, and on per capita taxes, $\tau$.

**c.**　Assume that $B_t=B$. Go as far as you can describing the effects of a once-and-for-all surprise devaluation, i.e., an unexpected and permanent increase in $e$, on the level of per capita taxes.

#### *Exercise 27.8*　Growth and inflation, donated by Rodolfo Manuelli

Consider an economy populated by identical individuals with instantaneous utility function given by

$$u(c,\ell) = [c^\varphi \ell^{1-\varphi}]^{(1-\sigma)}/(1-\sigma).$$

Assume that shopping time is given by $s_t=\psi c_t/(m_{t+1}/p_t)$. Assume that in this economy, income grows exogenously at the rate $\gamma>1$. Thus, at time $t$, $y_t=\gamma^t y$. Assume that government spending also grows at the same rate, $g_t=\gamma^t g$. Finally, $c_t=y_t-g_t$.

**a.**　Show that for this specification, if the demand for money at $t$ is $x=m_{t+1}/p_t$, then the demand at $t+1$ is $\gamma x$. Thus, the demand for money grows at the same rate as the economy.

**b.**　Show that the real rate of interest depends on the growth rate. (You may assume that $\ell$ is constant for this calculation.)

**c.**　Argue that even for monetary policies that keep the price level constant, that is, $p_t=p$ for all $t$, the government raises positive amounts of revenue from printing money. Explain.

**d.**　Use your finding in c to discuss why, following monetary reforms that generate big growth spurts, many countries manage to "monetize" their economies (this is just jargon for increases in the money supply) without generating inflation.
