---
title: "Chapter 9 Overlapping Generations"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "398-417"
printed_pages: "359-378"
transcribed: "2026-12-23"
---

With these conditions, Balasko and Shell consider the class of allocations in which all young agents at $t$ share a common marginal rate of substitution $1+r_t\equiv u_1^{th}(c_t^{th},c_{t+1}^{th})/u_2^{th}(c_t^{th},c_{t+1}^{th})$ and in which all of the endowments are consumed. Then Balasko and Shell show that an allocation is Pareto optimal if and only if

$$\sum_{t=1}^{\infty}\prod_{s=1}^{t}[1+r_s]=+\infty, \tag{9.7.18}$$

that is, if and only if the infinite sum of $t$-period gross interest rates, $\prod_{s=1}^{t}[1+r_s]$, diverges.

The Balasko-Shell criterion for optimality succinctly summarizes the sense in which low-interest-rate economies are not optimal. We have already encountered repeated examples of the situation that, before an equilibrium with valued currency can exist, the equilibrium without valued currency must be a low-interest-rate economy in just the sense identified by Balasko and Shell's criterion, (9.7.18). Furthermore, by applying the Balasko-Shell criterion, (9.7.18), or generalizations of it that allow for a positive net growth rate of population $n$, it can be shown that, among equilibria with valued currency, only equilibria with high rates of return on currency are optimal.

### 9.8. Within-generation heterogeneity

This section describes an overlapping generations model having within-generation heterogeneity of endowments. We shall follow Sargent and Wallace (1982) and Smith (1988) and use this model as a vehicle for talking about some issues in monetary theory that require a setting in which government-issued currency coexists with and is a more-or-less good substitute for private IOUs.

We now assume that within each generation born at $t\geq1$, there are $J$ groups of agents. There is a constant number $N_j$ of group $j$ agents. Agents of group $j$ are endowed with $w_1(j)$ when young and $w_2(j)$ when old. The saving function of a household of group $j$ born at time $t$ solves the time $t$ version of problem (9.5.3). We denote this savings function $f(R_t,j)$. If we assume that all households of generation $t$ have preferences $U^t(c^t)=\ln c_t^t+\ln c_{t+1}^t$, the saving function is

$$f(R_t,j)=.5\left(w_1(j)-\frac{w_2(j)}{R_t}\right).$$

At $t=1$, there are old people who are endowed in the aggregate with $H=H(0)$ units of an inconvertible currency.

For example, assume that $J=2$, that $(w_1(1),w_2(1))=(\alpha,0)$ and that $(w_1(2),w_2(2))=(0,\beta)$, where $\alpha>0,\beta>0$. The type 1 people are lenders, while the type 2 are borrowers. For the case of log preference we have the savings functions $f(R,1)=\alpha/2,f(R,2)=-\beta/(2R)$.

#### 9.8.1. Nonmonetary equilibrium

A nonmonetary equilibrium consists of sequences $(R,s_j)$ of rates of return $R$ and savings rates for $j=1,\ldots,J$ and $t\geq1$ that satisfy (1) $s_{tj}=f(R_t,j)$, and (2) $\sum_{j=1}^{J}N_jf(R_t,j)=0$. Condition (1) builds in household optimization; condition (2) says that aggregate net savings equals zero (borrowing equals lending).

For the case in which the endowments, preferences, and group sizes are constant across time, the interest rate is determined at the intersection of the aggregate savings function with the $R$ axis, depicted as $R_1$ in Figure 9.8.1. No intergenerational transfers occur in the nonmonetary equilibrium. The equilibrium consists of a sequence of separate two-period pure consumption loan economies of a type analyzed by Irving Fisher (1907).

#### 9.8.2. Monetary equilibrium

In an equilibrium with valued fiat currency, at each date $t\geq1$ the old receive goods from the young in exchange for the currency stock $H$. For any variable $x$, $\vec{x}=\{x_t\}_{t=1}^{\infty}$. An equilibrium with valued fiat money is a set of sequences $\vec{R},\vec{p},\vec{s}$ such that (1) $\vec{p}$ is a positive sequence, (2) $R_t=p_t/p_{t+1}$, (3) $s_{jt}=f(R_t,j)$, and (4) $\sum_{j=1}^{J}N_jf(R_t,j)=\frac{H}{p_t}$. Condition (1) states that currency is valued at all dates. Condition (2) states that currency and consumption loans are perfect substitutes. Condition (3) requires that saving decisions are optimal. Condition (4) equates the net saving of the young (the left side) to the net dissaving of the old (the right side). The old supply currency inelastically.

We can determine a stationary equilibrium graphically. A stationary equilibrium satisfies $p_t=p$ for all $t$, which implies $R=1$ for all $t$. Thus, if it exists, a stationary equilibrium solves

$$\sum_{j=1}^{J}N_jf(1,j)=\frac{H}{p} \tag{9.8.1}$$

for a positive price level. (See Figure 9.8.1.) Evidently, a stationary monetary equilibrium exists if the net savings of the young are positive for $R=1$.

![Figure 9.8.1](../images/chapter9/fig9-8-1-aggregate-savings-stationary-price.png)

*Figure 9.8.1: The intersection of the aggregate savings function with a horizontal line at $R=1$ determines a stationary equilibrium value of the price level, if positive.*

For the special case of logarithmic preferences and two classes of young people, the aggregate savings function of the young is time invariant and equal to

$$\sum_{j}f(R,j)=.5\left(N_1\alpha-N_2\frac{\beta}{R}\right).$$

Note that the equilibrium condition (9.8.1) can be written

$$.5N_1\alpha=.5N_2\frac{\beta}{R}+\frac{H}{p}.$$

The left side is the demand for savings or the demand for “currency” while the right side is the supply, consisting of privately issued IOU's (the first term) and government-issued currency. The right side is thus an abstract version of what is called M1, which is a sum of privately issued IOUs (demand deposits) and government-issued reserves and currency.

#### 9.8.3. Nonstationary equilibria

Mathematically, the equilibrium conditions for the model with log preferences and two groups have the same structure as the model analyzed previously in equations (9.4.7) and (9.4.8), with simple reinterpretations of parameters. We leave it to the reader here and in an exercise to show that if there exists a stationary equilibrium with valued fiat currency, then there exists a continuum of equilibria with valued fiat currency, all but one of which have the real value of government currency approaching zero asymptotically. A linear difference equation like (9.4.7) supports this conclusion.

#### 9.8.4. The real bills doctrine

In nineteenth-century Europe and the early days of the Federal Reserve system in the United States, central banks conducted open market operations not by purchasing government securities but by purchasing safe (risk-free) short-term private IOUs. We now analyze this old-fashioned type of open market operation. We allow the government to issue additional currency each period. It uses the proceeds exclusively to purchase private IOUs (make loans to private agents) in the amount $L_t$ at time $t$. Such open market operations are subject to the sequence of restrictions

$$L_t=R_{t-1}L_{t-1}+\frac{H_t-H_{t-1}}{p_t} \tag{9.8.2}$$

for $t\geq1$ and $H_0=H>0$ given, $L_0=0$. Here $L_t$ is the amount of the time $t$ consumption good that the government lends to the private sector from period $t$ to period $t+1$. Equation (9.8.2) states that the government finances these loans in two ways: first, by rolling over the proceeds $R_{t-1}L_{t-1}$ from the repayment of last period's loans, and second, by injecting new currency in the amount $H_t-H_{t-1}$. With the government injecting new currency and purchasing loans in this way each period, the equilibrium condition in the loan market becomes

$$\sum_{j=1}^{J}N_jf(R_t,j)+L_t=\frac{H_{t-1}}{p_t}+\frac{H_t-H_{t-1}}{p_t} \tag{9.8.3}$$

where the first term on the right is the real dissaving of the old at $t$ (their real balances) and the second term is the real value of the new money printed by the monetary authority to finance purchases of private IOUs issued by the young at $t$. The left side is the net savings of the young plus the savings of the government.

Under several guises, the effects of open market operations like this have concerned monetary economists for centuries.[10] We state the following proposition:

> **[Note 10]**　One issue concerned the effects on the price level of allowing banks to issue private bank notes. Nothing in our model makes us take seriously that the notes $H_t$ are issued by the government. We can also think of them as being issued by a private bank.

IRRELEVANCE OF OPEN MARKET OPERATIONS: Open market operations are irrelevant: all positive sequences $\{L_t,H_t\}_{t=0}^{\infty}$ that satisfy the constraint (9.8.2) are associated with the same equilibrium allocation, interest rate, and price level sequences.

PROOF: Evidently, we can write the equilibrium condition (9.8.3) as

$$\sum_{j=1}^{J}N_jf(R_t,j)+L_t=\frac{H_t}{p_t}. \tag{9.8.4}$$

For $t\geq1$, iterating (9.8.2) once and using $R_{t-1}=\frac{p_{t-1}}{p_t}$ gives

$$L_t=R_{t-1}R_{t-2}L_{t-2}+\frac{H_t-H_{t-2}}{p_t}.$$

Iterating back to time 0 and using $L_0=0$ gives

$$L_t=\frac{H_t-H_0}{p_t}. \tag{9.8.5}$$

Substituting (9.8.5) into (9.8.4) gives

$$\sum_{j=1}^{J}N_jf(R_t,j)=\frac{H_0}{p_t}. \tag{9.8.6}$$

This is the same equilibrium condition in the economy with no open market operations, i.e., the economy with $L_t\equiv0$ for all $t\geq1$. Any price level and rate of return sequence that solves (9.8.6) also solves (9.8.3) for any $L_t$ sequence satisfying (9.8.2). $\blacksquare$

This proposition captures the spirit of Adam Smith's real bills doctrine, which states that if the government issues bank notes to purchase safe evidences of private indebtedness, it is not inflationary. Sargent and Wallace (1982) go on to analyze settings in which the money market is initially separated from the credit market by some legal restrictions that inhibit intermediation. Then open market operations are no longer irrelevant because they can partially undo the legal restrictions. Sargent and Wallace show how those legal restrictions can help stabilize the price level at a cost in terms of economic efficiency. Kahn and Roberds (1998) extend the Sargent and Wallace model to study issues about regulating electronic payments systems.

### 9.9. Gift-giving equilibrium

Michihiro Kandori (1992) and Lones Smith (1992) have used ideas from the literature on reputation (see chapter 24) to study whether there exist history-dependent sequences of gifts that support an optimal allocation. Their idea is to set up the economy as a game played with a sequence of players. We briefly describe a gift-giving game for an overlapping generations economy in which voluntary intergenerational gifts support an optimal allocation. Suppose that the consumption of an initial old person is

$$c_1^0=y_1^0+s_1$$

and the utility of each young agent is

$$u(y_i^i-s_i)+u(y_{i+1}^i+s_{i+1}),\quad i\geq1 \tag{9.9.1}$$

where $s_i\geq0$ is the gift from a young person at $i$ to an old person at $i$. Suppose that the endowment pattern is $y_i^i=1-\epsilon,y_{i+1}^i=\epsilon$, where $\epsilon\in(0,.5)$.

Consider the following system of expectations, to which a young person chooses whether to conform:

$$s_i=\begin{cases}.5-\epsilon & \text{if } v_i=\overline{v};\\ 0 & \text{otherwise}.\end{cases} \tag{9.9.2a}$$

$$v_{i+1}=\begin{cases}\overline{v} & \text{if } v_i=\overline{v} \text{ and } s_i=.5-\epsilon;\\ \underline{v} & \text{otherwise}.\end{cases} \tag{9.9.2b}$$

Here we are free to take $\overline{v}=2u(.5)$ and $\underline{v}=u(1-\epsilon)+u(\epsilon)$. These are “promised utilities.” We make them serve as “state variables” that summarize the history of intergenerational gift giving. To start, we need an initial value $v_1$. Equations (9.9.2) act as the transition laws that young agents face in choosing $s_i$ in (9.9.1).

An initial condition $v_1$ and the rule (9.9.2) form a system of expectations that tells the young person of each generation what he is expected to give. His gift is immediately handed over to an old person. A system of expectations is called an *equilibrium* if for each $i\geq1$, each young agent chooses to conform.

We can immediately compute two equilibrium systems of expectations. The first is the “autarky” equilibrium: give nothing yourself and expect all future generations to give nothing. To represent this equilibrium within equations (9.9.2), set $v_1\neq\overline{v}$. It is easy to verify that each young person will confirm what is expected of him in this equilibrium. Given that future generations will not give, each young person chooses not to give.

For the second equilibrium, set $v_1=\overline{v}$. Here each household chooses to give the expected amount, because failure to do so causes the next generation of young people not to give; whereas affirming the expectation to give passes that expectation along to the next generation, which affirms it in turn. Each of these equilibria is credible, in the sense of subgame perfection, to be studied extensively in chapter 24.

Narayana Kocherlakota (1998) has compared gift giving and monetary equilibria in a variety of environments and has used the comparison to provide a precise sense in which “money” substitutes for “memory”.

### 9.10. Concluding remarks

The overlapping generations model is a workhorse in analyses of public finance, welfare economics, and demographics. Diamond (1965) studied some fiscal policy issues within a version of the model with a neoclassical production. He showed that, depending on preference and productivity parameters, equilibria of the model can have too much capital, and that such capital overaccumulation can be corrected by having the government issue and perpetually roll over unbacked debt.[11] Auerbach and Kotlikoff (1987) formulated a long-lived overlapping generations model with capital, labor, production, and various kinds of taxes. They used the model to study a host of fiscal issues. Rios-Rull (1994a) used a calibrated overlapping generations growth model to examine the quantitative importance of market incompleteness for insuring against aggregate risk. See Attanasio (2000) for a review of theories and evidence about consumption within life-cycle models.

> **[Note 11]**　Abel, Mankiw, Summers, and Zeckhauser (1989) propose an empirical test of whether there is capital overaccumulation in the U.S. economy, and conclude that there is not.

Several authors in a 1980 volume edited by John Kareken and Neil Wallace argued through example that the overlapping generations model is useful for analyzing a variety of issues in monetary economics. We refer to that volume, McCandless and Wallace (1992), Champ and Freeman (1994), Brock (1990), and Sargent (1987b) for a variety of applications of the overlapping generations model to issues in monetary economics.

## Exercises

*Exercise 9.1*　At each date $t\geq1$, an economy consists of overlapping generations of a constant number $N$ of two-period-lived agents. Young agents born in $t$ have preferences over consumption streams of a single good that are ordered by $u(c_t^i)+u(c_{t+1}^i)$, where $u(c)=c^{1-\gamma}/(1-\gamma)$, and where $c_t^i$ is the consumption of an agent born at $i$ in time $t$. It is understood that $\gamma>0$, and that when $\gamma=1$, $u(c)=\ln c$. Each young agent born at $t\geq1$ has identical preferences and endowment pattern $(w_1,w_2)$, where $w_1$ is the endowment when young and $w_2$ is the endowment when old. Assume $0<w_2<w_1$. In addition, there are some initial old agents at time 1 who are endowed with $w_2$ of the time 1 consumption good, and who order consumption streams by $c_1^0$. The initial old (i.e., the old at $t=1$) are also endowed with $M$ units of unbacked fiat currency. The stock of currency is constant over time.

**a.**　Find the saving function of a young agent.

**b.**　Define an equilibrium with valued fiat currency.

**c.**　Define a stationary equilibrium with valued fiat currency.

**d.**　Compute a stationary equilibrium with valued fiat currency.

**e.**　Describe how many equilibria with valued fiat currency there are. (You are not being asked to compute them.)

**f.**　Compute the limiting value as $t\rightarrow+\infty$ of the rate of return on currency in each of the nonstationary equilibria with valued fiat currency. Justify your calculations.

*Exercise 9.2*　Consider an economy with overlapping generations of a constant population of an even number $N$ of two-period-lived agents. New young agents are born at each date $t\geq1$. Half of the young agents are endowed with $w_1$ when young and 0 when old. The other half are endowed with 0 when young and $w_2$ when old. Assume $0<w_2<w_1$. Preferences of all young agents are as in problem 1, with $\gamma=1$. Half of the $N$ initial old are endowed with $w_2$ units of the consumption good and half are endowed with nothing. Each old person orders consumption streams by $c_1^0$. Each old person at $t=1$ is endowed with $M$ units of unbacked fiat currency. No other generation is endowed with fiat currency. The stock of fiat currency is fixed over time.

**a.**　Find the saving function of each of the two types of young person for $t\geq1$.

**b.**　Define an equilibrium without valued fiat currency. Compute all such equilibria.

**c.**　Define an equilibrium with valued fiat currency.

**d.**　Compute all the (nonstochastic) equilibria with valued fiat currency.

**e.**　Argue that there is a unique stationary equilibrium with valued fiat currency.

**f.**　How are the various equilibria with valued fiat currency ranked by the Pareto criterion?

*Exercise 9.3*　Take the economy of exercise 9.1, but make one change. Endow the initial old with a tree that yields a constant dividend of $d>0$ units of the consumption good for each $t\geq1$.

**a.**　Compute all the equilibria with valued fiat currency.

**b.**　Compute all the equilibria without valued fiat currency.

**c.**　If you want, you can answer both parts of this question in the context of the following particular numerical example: $w_1=10,w_2=5,d=.000001$.

*Exercise 9.4*　Take the economy of exercise 9.1 and make the following two changes. First, assume that $\gamma=1$. Second, assume that the number of young agents born at $t$ is $N(t)=nN(t-1)$, where $N(0)>0$ is given and $n\geq1$. Everything else about the economy remains the same.

**a.**　Compute an equilibrium without valued fiat money.

**b.**　Compute a stationary equilibrium with valued fiat money.

*Exercise 9.5*　Consider an economy consisting of overlapping generations of two-period-lived consumers. At each date $t\geq1$ there are born $N(t)$ identical young people each of whom is endowed with $w_1>0$ units of a single consumption good when young and $w_2>0$ units of the consumption good when old. Assume that $w_2<w_1$. The consumption good is not storable. The population of young people is described by $N(t)=nN(t-1)$, where $n>0$. Young people born at $t$ rank utility streams according to $\ln(c_t^i)+\ln(c_{t+1}^i)$ where $c_t^i$ is the consumption of the time $t$ good of an agent born in $i$. In addition, there are $N(0)$ old people at time 1, each of whom is endowed with $w_2$ units of the time 1 consumption good. The old at $t=1$ are also endowed with one unit of unbacked pieces of infinitely durable but intrinsically worthless pieces of paper called fiat money.

**a.**　Define an equilibrium without valued fiat currency. Compute such an equilibrium.

**b.**　Define an equilibrium with valued fiat currency.

**c.**　Compute all equilibria with valued fiat currency.

**d.**　Find the limiting rates of return on currency as $t\rightarrow+\infty$ in each of the equilibria that you found in part c. Compare them with the one-period interest rate in the equilibrium in part a.

**e.**　Are the equilibria in part c ranked according to the Pareto criterion?

*Exercise 9.6*　**Exchange rate determinacy**

The world consists of two economies, named $i=1,2$, which except for their governments' policies are “copies” of one another. At each date $t\geq1$, there is a single consumption good, which is storable, but only for rich people. Each economy consists of overlapping generations of two-period-lived agents. For each $t\geq1$, in economy $i$, $N$ poor people and $N$ rich people are born. Let $c_t^h(s),y_t^h(s)$ be the time $s$ (consumption, endowment) of a type $h$ agent born at $t$. Poor agents are endowed with $[y_t^h(t),y_t^h(t+1)]=(\alpha,0)$; rich agents are endowed with $[y_t^h(t),y_t^h(t+1)]=(\beta,0)$, where $\beta>>\alpha$. In each country, there are $2N$ initial old who are endowed in the aggregate with $H_i(0)$ units of an unbacked currency and with $2N\epsilon$ units of the time 1 consumption good. For the rich people, storing $k$ units of the time $t$ consumption good produces $Rk$ units of the time $t+1$ consumption good, where $R>1$ is a fixed gross rate of return on storage. Rich people can earn the rate of return $R$ either by storing goods or by lending to either government by means of indexed bonds. We assume that poor people are prevented from storing capital or holding indexed government debt by the sort of denomination and intermediation restrictions described by Sargent and Wallace (1982).

For each $t\geq1$, all young agents order consumption streams according to $\ln c_t^h(t)+\ln c_t^h(t+1)$.

For $t\geq1$, the government of country $i$ finances a stream of purchases (to be thrown into the ocean) of $G_i(t)$ subject to the following budget constraint:

$$(1)\qquad G_i(t)+RB_i(t-1)=B_i(t)+\frac{H_i(t)-H_i(t-1)}{p_i(t)}+T_i(t),$$

where $B_i(0)=0$; $p_i(t)$ is the price level in country $i$; $T_i(t)$ are lump-sum taxes levied by the government on the *rich* young people at time $t$; $H_i(t)$ is the stock of $i$'s fiat currency at the end of period $t$; $B_i(t)$ is the stock of indexed government interest-bearing debt (held by the rich of either country). The government does not explicitly tax poor people, but might tax through an inflation tax. Each government levies a lump-sum tax of $T_i(t)/N$ on each young rich citizen of its own country.

Poor people in both countries are free to hold whichever currency they prefer. Rich people can hold debt of either government and can also store; storage and both government debts bear a constant gross rate of return $R$.

**a.**　Define an *equilibrium* with valued fiat currencies (in both countries).

**b.**　In a nonstochastic equilibrium, verify the following proposition: if an equilibrium exists in which both fiat currencies are valued, the exchange rate between the two currencies must be constant over time.

**c.**　Suppose that government policy in each country is characterized by specified (exogenous) levels $G_i(t)=G_i,T_i(t)=T_i$, $B_i(t)=0,\forall t\geq1$. (The remaining elements of government policy adjust to satisfy the government budget constraints.) Assume that the exogenous components of policy have been set so that an equilibrium with two valued fiat currencies exists. Under this description of policy, show that the equilibrium exchange rate is indeterminate.

**d.**　Suppose that government policy in each country is described as follows: $G_i(t)=G_i,T_i(t)=T_i,H_i(t+1)=H_i(1),B_i(t)=B_i(1)$ $\forall t\geq1$. Show that if there exists an equilibrium with two valued fiat currencies, the exchange rate is determinate.

**e.**　Suppose that government policy in country 1 is specified in terms of exogenous levels of $s_1=[H_1(t)-H_1(t-1)]/p_1(t)$ $\forall t\geq2$, and $G_1(t)=G_1$ $\forall t\geq1$. For country 2, government policy consists of exogenous levels of $B_2(t)=B_2(1),G_2(t)=G_2\forall t\geq1$. Show that if there exists an equilibrium with two valued fiat currencies, then the exchange rate is determinate.

*Exercise 9.7*　**Credit controls**

Consider the following overlapping generations model. At each date $t\geq1$ there appear $N$ two-period-lived young people, said to be of generation $t$, who live and consume during periods $t$ and $(t+1)$. At time $t=1$ there exist $N$ old people who are endowed with $H(0)$ units of paper “dollars,” which they offer to supply inelastically to the young of generation 1 in exchange for goods. Let $p(t)$ be the price of the one good in the model, measured in dollars per time $t$ good. For each $t\geq1$, $N/2$ members of generation $t$ are endowed with $y>0$ units of the good at $t$ and 0 units at $(t+1)$, whereas the remaining $N/2$ members of generation $t$ are endowed with 0 units of the good at $t$ and $y>0$ units when they are old. All members of all generations have the same utility function:

$$u[c_t^h(t),c_t^h(t+1)]=\ln c_t^h(t)+\ln c_t^h(t+1),$$

where $c_t^h(s)$ is the consumption of agent $h$ of generation $t$ in period $s$. The old at $t=1$ simply maximize $c_0^h(1)$. The consumption good is nonstorable. The currency supply is constant through time, so $H(t)=H(0)$, $t\geq1$.

**a.**　Define a competitive equilibrium without valued currency for this model. Who trades what with whom?

**b.**　In the equilibrium without valued fiat currency, compute competitive equilibrium values of the gross return on consumption loans, the consumption allocation of the old at $t=1$, and that of the “borrowers” and “lenders” for $t\geq1$.

**c.**　Define a competitive equilibrium with valued currency. Who trades what with whom?

**d.**　Prove that for this economy there does not exist a competitive equilibrium with valued currency.

**e.**　Now suppose that the government imposes the restriction that $l_t^h(t)[1+r(t)]\geq-y/4$, where $l_t^h(t)[1+r(t)]$ represents claims on $(t+1)$-period consumption purchased (if positive) or sold (if negative) by household $h$ of generation $t$. This is a restriction on the amount of borrowing. For an equilibrium without valued currency, compute the consumption allocation and the gross rate of return on consumption loans.

**f.**　In the setup of part e, show that there exists an equilibrium with valued currency in which the price level obeys the quantity theory equation $p(t)=qH(0)/N$. Find a formula for the undetermined coefficient $q$. Compute the consumption allocation and the equilibrium rate of return on consumption loans.

**g.**　Are lenders better off in economy b or economy f? What about borrowers? What about the old of period 1 (generation 0)?

*Exercise 9.8*　**Inside money and real bills**

Consider the following overlapping generations model of two-period-lived people. At each date $t\geq1$ there are born $N_1$ individuals of type 1 who are endowed with $y>0$ units of the consumption good when they are young and zero units when they are old; there are also born $N_2$ individuals of type 2 who are endowed with zero units of the consumption good when they are young and $Y>0$ units when they are old. The consumption good is nonstorable. At time $t=1$, there are $N$ old people, all of the same type, each endowed with zero units of the consumption good and $H_0/N$ units of unbacked paper called “fiat currency.” The populations of type 1 and 2 individuals, $N_1$ and $N_2$, remain constant for all $t\geq1$. The young of each generation are identical in preferences and maximize the utility function $\ln c_t^h(t)+\ln c_t^h(t+1)$ where $c_t^h(s)$ is consumption in the $s$th period of a member $h$ of generation $t$.

**a.**　Consider the equilibrium without valued currency (that is, the equilibrium in which there is no trade between generations). Let $[1+r(t)]$ be the gross rate of return on consumption loans. Find a formula for $[1+r(t)]$ as a function of $N_1,N_2,y$, and $Y$.

**b.**　Suppose that $N_1,N_2,y$, and $Y$ are such that $[1+r(t)]>1$ in the equilibrium without valued currency. Then prove that there can exist no quantity-theory-style equilibrium where fiat currency is valued and where the price level $p(t)$ obeys the quantity theory equation $p(t)=q\cdot H_0$, where $q$ is a positive constant and $p(t)$ is measured in units of currency per unit good.

**c.**　Suppose that $N_1,N_2,y$, and $Y$ are such that in the nonvalued-currency equilibrium $1+r(t)<1$. Prove that there exists an equilibrium in which fiat currency is valued and that there obtains the quantity theory equation $p(t)=q\cdot H_0$, where $q$ is a constant. Construct an argument to show that the equilibrium with valued currency is not Pareto superior to the nonvalued-currency equilibrium.

**d.**　Suppose that $N_1,N_2,y$, and $Y$ are such that, in the preceding nonvalued-currency economy, $[1+r(t)]<1$, there exists an equilibrium in which fiat currency is valued. Let $\bar{p}$ be the stationary equilibrium price level in that economy. Now consider an alternative economy, identical with the preceding one in all respects except for the following feature: a government each period purchases a constant amount $L_g$ of consumption loans and pays for them by issuing debt on itself, called “inside money” $M_I$, in the amount $M_I(t)=L_g\cdot p(t)$. The government never retires the inside money, using the proceeds of the loans to finance new purchases of consumption loans in subsequent periods. The quantity of outside money, or currency, remains $H_0$, whereas the “total high-power money” is now $H_0+M_I(t)$.

(i)　Show that in this economy there exists a valued-currency equilibrium in which the price level is constant over time at $p(t)=\bar{p}$, or equivalently, with $\bar{p}=qH_0$ where $q$ is defined in part c.

(ii)　Explain why government purchases of private debt are not inflationary in this economy.

(iii)　In many models, once-and-for-all government open-market operations in private debt normally affect real variables and/or price level. What accounts for the difference between those models and the one in this exercise?

*Exercise 9.9*　**Social security and the price level**

Consider an economy (“economy I”) that consists of overlapping generations of two-period-lived people. At each date $t\geq1$ there is born a constant number $N$ of young people, who desire to consume both when they are young, at $t$, and when they are old, at $(t+1)$. Each young person has the utility function $\ln c_t(t)+\ln c_t(t+1)$, where $c_s(t)$ is time $t$ consumption of an agent born at $s$. For all dates $t\geq1$, young people are endowed with $y>0$ units of a single nonstorable consumption good when they are young and zero units when they are old. In addition, at time $t=1$ there are $N$ old people endowed in the aggregate with $H$ units of unbacked fiat currency. Let $p(t)$ be the nominal price level at $t$, denominated in dollars per time $t$ good.

**a.**　Define and compute an equilibrium with valued fiat currency for this economy. Argue that it exists and is unique. Now consider a second economy (“economy II”) that is identical to economy I except that economy II possesses a social security system. In particular, at each date $t\geq1$, the government taxes $\tau>0$ units of the time $t$ consumption good away from each young person and at the same time gives $\tau$ units of the time $t$ consumption good to each old person then alive.

**b.**　Does economy II possess an equilibrium with valued fiat currency? Describe the restrictions on the parameter $\tau$, if any, that are needed to ensure the existence of such an equilibrium.

**c.**　If an equilibrium with valued fiat currency exists, is it unique?

**d.**　Consider the *stationary* equilibrium with valued fiat currency. Is it unique? Describe how the value of currency or price level would vary across economies with differences in the size of the social security system, as measured by $\tau$.

*Exercise 9.10*　**Seigniorage**

Consider an economy consisting of overlapping generations of two-period-lived agents. At each date $t\geq1$, there are born $N_1$ “lenders” who are endowed with $\alpha>0$ units of the single consumption good when they are young and zero units when they are old. At each date $t\geq1$, there are also born $N_2$ “borrowers” who are endowed with zero units of the consumption good when they are young and $\beta>0$ units when they are old. The good is nonstorable, and $N_1$ and $N_2$ are constant through time. The economy starts at time 1, at which time there are $N$ old people who are in the aggregate endowed with $H(0)$ units of unbacked, intrinsically worthless pieces of paper called dollars. Assume that $\alpha,\beta,N_1$, and $N_2$ are such that

$$\frac{N_2\beta}{N_1\alpha}<1.$$

Assume that everyone has preferences

$$u[c_t^h(t),c_t^h(t+1)]=\ln c_t^h(t)+\ln c_t^h(t+1),$$

where $c_t^h(s)$ is consumption of time $s$ good of agent $h$ born at time $t$.

**a.**　Compute the equilibrium interest rate on consumption loans in the equilibrium without valued currency.

**b.**　Construct a *brief* argument to establish whether or not the equilibrium without valued currency is Pareto optimal.

The economy also contains a government that purchases and destroys $G_t$ units of the good in period $t$, $t\geq1$. The government finances its purchases entirely by currency creation. That is, at time $t$,

$$G_t=\frac{H(t)-H(t-1)}{p(t)},$$

where $[H(t)-H(t-1)]$ is the additional dollars printed by the government at $t$ and $p(t)$ is the price level at $t$. The government is assumed to increase $H(t)$ according to

$$H(t)=zH(t-1),\qquad z\geq1,$$

where $z$ is a constant for all time $t\geq1$.

At time $t$, old people who carried $H(t-1)$ dollars between $(t-1)$ and $t$ offer these $H(t-1)$ dollars in exchange for time $t$ goods. Also at $t$ the government offers $H(t)-H(t-1)$ dollars for goods, so that $H(t)$ is the total supply of dollars at time $t$, to be carried over by the young into time $(t+1)$.

**c.**　Assume that $1/z>N_2\beta/N_1\alpha$. Show that under this assumption there exists a continuum of equilibria with valued currency.

**d.**　Display the unique stationary equilibrium with valued currency in the form of a “quantity theory” equation. Compute the equilibrium rate of return on currency and consumption loans.

**e.**　Argue that if $1/z<N_2\beta/N_1\alpha$, then there exists no valued-currency equilibrium. Interpret this result. (*Hint:* Look at the rate of return on consumption loans in the equilibrium without valued currency.)

**f.**　Find the value of $z$ that *maximizes* the government's $G_t$ in a stationary equilibrium. Compare this with the largest value of $z$ that is compatible with the existence of a valued-currency equilibrium.

*Exercise 9.11*　**Unpleasant monetarist arithmetic**

Consider an economy in which the aggregate demand for government currency for $t\geq1$ is given by $[M(t)p(t)]^d=g[R_1(t)]$, where $R_1(t)$ is the gross rate of return on currency between $t$ and $(t+1)$, $M(t)$ is the stock of currency at $t$, and $p(t)$ is the value of currency in terms of goods at $t$ (the reciprocal of the price level). The function $g(R)$ satisfies

$$(1)\qquad g(R)(1-R)=h(R)>0\qquad \text{for } R\in(\underline{R},1),$$

where $h(R)\leq0$ for $R<\underline{R},R\geq1,\underline{R}>0$ and where $h'(R)<0$ for $R>R_m$, $h'(R)>0$ for $R<R_m$, $h(R_m)>D$, where $D$ is a positive number to be defined shortly. The government faces an infinitely elastic demand for its interest-bearing bonds at a constant-over-time gross rate of return $R_2>1$. The government finances a budget deficit $D$, defined as government purchases minus explicit taxes, that is constant over time. The government's budget constraint is

$$(2)\qquad D=p(t)[M(t)-M(t-1)]+B(t)-B(t-1)R_2,\qquad t\geq1,$$

subject to $B(0)=0,M(0)>0$. In equilibrium,

$$(3)\qquad M(t)p(t)=g[R_1(t)].$$

The government is free to choose paths of $M(t)$ and $B(t)$, subject to equations (2) and (3).

**a.**　Prove that, for $B(t)=0$, for all $t>0$, there exist two stationary equilibria for this model.

**b.**　Show that there exist values of $B>0$, such that there exist stationary equilibria with $B(t)=B$, $M(t)p(t)=Mp$.

**c.**　Prove a version of the following proposition: among stationary equilibria, the lower the value of $B$, the lower the stationary rate of inflation consistent with equilibrium. (You will have to make an assumption about Laffer curve effects to obtain such a proposition.)

This problem displays some of the ideas used by Sargent and Wallace (1981). They argue that, under assumptions like those leading to the proposition stated in part c, the “looser” money is today [that is, the higher $M(1)$ and the lower $B(1)$], the lower the stationary inflation rate.

*Exercise 9.12*　**Grandmont-Hall**

Consider a nonstochastic, one-good overlapping generations model consisting of two-period-lived young people born in each $t\geq1$ and an initial group of old people at $t=1$ who are endowed with $H(0)>0$ units of unbacked currency at the beginning of period 1. The one good in the model is not storable. Let the aggregate first-period saving function of the young be time-invariant and be denoted $f[1+r(t)]$ where $[1+r(t)]$ is the gross rate of return on consumption loans between $t$ and $(t+1)$. The saving function is assumed to satisfy $f(0)=-\infty$, $f'(1+r)>0$, $f(1)>0$.

Let the government pay interest on currency, starting in period 2 (to holders of currency between periods 1 and 2). The government pays interest on currency at a nominal rate of $[1+r(t)]p(t+1)/\bar{p}$, where $[1+r(t)]$ is the real gross rate of return on consumption loans, $p(t)$ is the price level at $t$, and $\bar{p}$ is a target price level chosen to satisfy

$$\bar{p}=H(0)/f(1).$$

The government finances its interest payments by printing new money, so that the government's budget constraint is

$$H(t+1)-H(t)=\left\{[1+r(t)]\frac{p(t+1)}{\bar{p}}-1\right\}H(t),\qquad t\geq1,$$

given $H(1)=H(0)>0$. The gross rate of return on consumption loans in this economy is $1+r(t)$. In equilibrium, $[1+r(t)]$ must be at least as great as the real rate of return on currency

$$1+r(t)\geq[1+r(t)]p(t)/\bar{p}=[1+r(t)]\frac{p(t+1)}{\bar{p}}\frac{p(t)}{p(t+1)}$$

with equality if currency is valued,

$$1+r(t)=[1+r(t)]p(t)/\bar{p},\qquad 0<p(t)<\infty.$$

The loan market-clearing condition in this economy is

$$f[1+r(t)]=H(t)/p(t).$$

**a.**　Define an equilibrium.

**b.**　Prove that there exists a unique monetary equilibrium in this economy and compute it.

*Exercise 9.13*　**Bryant-Keynes-Wallace**

Consider an economy consisting of overlapping generations of two-period-lived agents. There is a constant population of $N$ young agents born at each date $t\geq1$. There is a single consumption good that is not storable. Each agent born in $t\geq1$ is endowed with $w_1$ units of the consumption good when young and with $w_2$ units when old, where $0<w_2<w_1$. Each agent born at $t\geq1$ has identical preferences $\ln c_t^h(t)+\ln c_t^h(t+1)$, where $c_t^h(s)$ is time $s$ consumption of agent $h$ born at time $t$. In addition, at time 1, there are alive $N$ old people who are endowed with $H(0)$ units of unbacked paper currency and who want to maximize their consumption of the time 1 good.

A government attempts to finance a constant level of government purchases $G(t)=G>0$ for $t\geq1$ by printing new base money. The government's budget constraint is

$$G=[H(t)-H(t-1)]/p(t),$$

where $p(t)$ is the price level at $t$, and $H(t)$ is the stock of currency carried over from $t$ to $(t+1)$ by agents born in $t$. Let $g=G/N$ be government purchases per young person. Assume that purchases $G(t)$ yield no utility to private agents.

**a.**　Define a stationary equilibrium with valued fiat currency.

**b.**　Prove that, for $g$ sufficiently small, there exists a stationary equilibrium with valued fiat currency.

**c.**　Prove that, in general, if there exists one stationary equilibrium with valued fiat currency, with rate of return on currency $1+r(t)=1+r_1$, then there exists at least one other stationary equilibrium with valued currency with $1+r(t)=1+r_2\neq1+r_1$.

**d.**　Tell whether the equilibria described in parts b and c are Pareto optimal, among allocations among private agents of what is left after the government takes $G(t)=G$ each period. (A proof is not required here: an informal argument will suffice.)

Now let the government institute a forced saving program of the following form. At time 1, the government redeems the outstanding stock of currency $H(0)$, exchanging it for government bonds. For $t\geq1$, the government offers each young consumer the option of saving at least $F$ worth of time $t$ goods in the form of bonds bearing a constant rate of return $(1+r_2)$. A legal prohibition against private intermediation is instituted that prevents two or more private agents from sharing one of these bonds. The government's budget constraint for $t\geq2$ is

$$G/N=B(t)-B(t-1)(1+r_2),$$

where $B(t)\geq F$. Here $B(t)$ is the saving of a young agent at $t$. At time $t=1$, the government's budget constraint is

$$G/N=B(1)-\frac{H(0)}{Np(1)},$$

where $p(1)$ is the price level at which the initial currency stock is redeemed at $t=1$. The government sets $F$ and $r_2$.

Consider stationary equilibria with $B(t)=B$ for $t\geq1$ and $r_2$ and $F$ constant.

**e.**　Prove that if $g$ is small enough for an equilibrium of the type described in part a to exist, then a stationary equilibrium with forced saving exists. (Either a graphical argument or an algebraic argument is sufficient.)

**f.**　Given $g$, find the values of $F$ and $r_2$ that maximize the utility of a representative young agent for $t\geq1$.

**g.**　Is the equilibrium allocation associated with the values of $F$ and $(1+r_2)$ found in part f optimal among those allocations that give $G(t)=G$ to the government for all $t\geq1$? (Here an informal argument will suffice.)
