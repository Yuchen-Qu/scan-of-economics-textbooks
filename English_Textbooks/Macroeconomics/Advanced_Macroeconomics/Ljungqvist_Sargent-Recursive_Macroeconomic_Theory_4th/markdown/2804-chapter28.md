---
title: "Chapter 28 Credit and Currency"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1239–1245"
printed_pages: "1200–1206"
transcribed: "2026-12-24"
---

### 28.11. Concluding remarks

The model of this chapter is basically a “nonstochastic incomplete markets model,” a special case of the stochastic incomplete markets models of chapter 18. The virtue of the model is that we can work out many things by hand. The limitation on markets in private loans leaves room for a consumption-smoothing role to be performed by a valued fiat currency. The reader might note how some of the monetary doctrines worked out precisely in this chapter have counterparts in the stochastic incomplete markets models of chapter 18.

### Exercises

#### *Exercise 28.1*　Arrow-Debreu

Consider an environment with equal numbers $N$ of two types of agents, odd and even, who have endowment sequences

$$\{y_t^o\}_{t=0}^\infty = \{1,1,0,1,1,0,\ldots\}$$

$$\{y_t^e\}_{t=0}^\infty = \{0,0,1,0,1,\ldots\}.$$

Households of type $h$ order consumption sequences by $\sum_{t=0}^\infty\beta^t u(c_t^h)$. Compute the Arrow-Debreu equilibrium for this economy.

#### *Exercise 28.2*　One-period consumption loans

Consider an environment with equal numbers $N$ of two types of agents, odd and even, who have endowment sequences

$$\{y_t^o\}_{t=0}^\infty=\{1,0,1,0,\ldots\}$$

$$\{y_t^e\}_{t=0}^\infty=\{0,1,0,1,\ldots\}.$$

Households of type $h$ order consumption sequences by $\sum_{t=0}^\infty\beta^t u(c_t^h)$. The only market that exists is for one-period loans. The budget constraints of household $h$ are

$$c_t^h+b_t^h\le y_t^h+R_{t-1}b_{t-1}^h,\quad t\ge0,$$

where $b_{-1}^h=0$, $h=o,e$. Here $b_t^h$ is agent $h$’s lending (if positive) or borrowing (if negative) from $t$ to $t+1$, and $R_{t-1}$ is the gross real rate of interest on consumption loans from $t-1$ to $t$.

**a.**　Define a competitive equilibrium with one-period consumption loans.

**b.**　Compute a competitive equilibrium with one-period consumption loans.

**c.**　Is the equilibrium allocation Pareto optimal? Compare the equilibrium allocation with that for the corresponding Arrow-Debreu equilibrium for an economy with identical endowment and preference structure.

#### *Exercise 28.3*　Stock market

Consider a “stock market” version of an economy with endowment and preference structure identical to the one in the previous economy. Now odd and even agents begin life owning one of two types of “trees.” Odd agents own the “odd” tree, which is a perpetual claim to a dividend sequence

$$\{y_t^o\}_{t=0}^\infty=\{1,0,1,0,\ldots\},$$

while even agents initially own the “even” tree, which entitles them to a perpetual claim on dividend sequence

$$\{y_t^e\}_{t=0}^\infty=\{0,1,0,1,\ldots\}.$$

Each period, there is a stock market in which people can trade the two types of trees. These are the only two markets open each period. The time $t$ price of type $j$ trees is $a_t^j$, $j=o,e$. The time $t$ budget constraint of agent $h$ is

$$c_t^h+a_t^o s_t^{ho}+a_t^e s_t^{he}\le (a_t^o+y_t^o)s_{t-1}^{ho}+(a_t^e+y_t^e)s_{t-1}^{he},$$

where $s_t^{hj}$ is the number of shares of stock in tree $j$ held by agent $h$ from $t$ to $t+1$. We assume that $s_{-1}^{oo}=1$, $s_{-1}^{ee}=1$, $s_{-1}^{jk}=0$ for $j\ne k$.

**a.**　Define an equilibrium of the stock market economy.

**b.**　Compute an equilibrium of the stock market economy.

**c.**　Compare the allocation of the stock market economy with that of the corresponding Arrow-Debreu economy.

#### *Exercise 28.4*　Inflation

Consider a Townsend turnpike model in which there are $N$ odd agents and $N$ even agents who have endowment sequences, respectively, of

$$\{y_t^o\}_{t=0}^\infty=\{1,0,1,0,\ldots\}$$

$$\{y_t^e\}_{t=0}^\infty=\{0,1,0,1,\ldots\}.$$

Households of each type order consumption sequences by $\sum_{t=0}^\infty\beta^t u(c_t)$. The government makes the stock of currency move according to

$$M_t=zM_{t-1},\quad t\ge0.$$

At the beginning of period $t$, the government hands out $(z-1)m_{t-1}^h$ to each type $h$ agent who held $m_{t-1}^h$ units of currency from $t-1$ to $t$. Households of type $h=o,e$ have time $t$ budget constraint of

$$p_t c_t^h+m_t^h\le p_t y_t^h+m_{t-1}^h+(z-1)m_{t-1}^h.$$

**a.**　Guess that an equilibrium endowment sequence of the periodic form (28.4.3) exists. Make a guess at an equilibrium price sequence $\{p_t\}$ and compute the equilibrium values of $(c_0,\{p_t\})$. (*Hint:* Make a “quantity theory” guess for the price level.)

**b.**　How does the allocation vary with the rate of inflation? Is inflation “good” or “bad”? Describe odd and even agents’ attitudes toward living in economies with different values of $z$.

#### *Exercise 28.5*　A Friedman-like scheme

Consider Friedman’s scheme to improve welfare by generating a deflation. Suppose that the government tries to boost the rate of return on currency above $\beta^{-1}$ by setting $\beta>(1+\tau)$. Show that there exists no equilibrium with an allocation of the class (28.4.3) and a price-level path satisfying $p_t=(1+\tau)p_{t-1}$, with odd agents holding $m_0^o>0$. [(That is, the piece of the “restricted Pareto optimality frontier” does not extend above the allocation $(.5,.5)$ in Figure 28.6.1.)]

#### *Exercise 28.6*　Distribution of currency

Consider an economy consisting of large and equal numbers of two types of infinitely lived agents. There is one kind of consumption good, which is nonstorable. “Odd” agents have period 2 endowment pattern $\{y_t^o\}_{t=0}^\infty$, while “even” agents have period 2 endowment pattern $\{y_t^e\}_{t=0}^\infty$. Agents of both types have preferences that are ordered by the utility functional

$$\sum_{t=0}^\infty\beta^t\ln(c_t^i),\quad i=o,e,\quad 0<\beta<1,$$

where $c_t^i$ is the time $t$ consumption of the single good by an agent of type $i$.

Assume the following endowment pattern:

$$y_t^o=\{1,0,1,0,1,0,\ldots\}$$

$$y_t^e=\{0,1,0,1,0,1,\ldots\}.$$

Now assume that all borrowing and lending is prohibited, either ex cathedra through legal restrictions or by virtue of traveling and locational restrictions of the kind introduced by Robert Townsend. At time $t=0$, all odd agents are endowed with $\alpha H$ units of an unbacked, inconvertible currency, and all even units are endowed with $(1-\alpha)H$ units of currency, where $\alpha\in[0,1]$. The currency is denominated in dollars and is perfectly durable. Currency is the only object that agents are permitted to carry over from one period to the next. Let $p_t$ be the price level at time $t$, denominated in units of dollars per time $t$ consumption good.

**a.**　Define an *equilibrium with valued fiat currency*.

**b.**　Let an “eventually stationary” equilibrium with valued fiat currency be one in which there exists a $\bar t$ such that for $t\ge\bar t$, the equilibrium allocation to each type of agent is of period 2 (i.e., for each type of agent, the allocation is a periodic sequence that oscillates between two values). Show that for each value of $\alpha\in[0,1]$, there exists such an equilibrium. Compute this equilibrium.

#### *Exercise 28.7*　Capital overaccumulation

Consider an environment with equal numbers $N$ of two types of agents, odd and even, who have endowment sequences

$$\{y_t^o\}_{t=0}^\infty=\{1-\varepsilon,\varepsilon,1-\varepsilon,\varepsilon,\ldots\}$$

$$\{y_t^e\}_{t=0}^\infty=\{\varepsilon,1-\varepsilon,\varepsilon,1-\varepsilon,\ldots\}.$$

Here, $\varepsilon$ is a small positive number that is very close to zero. Households of each type $h$ order consumption sequences by $\sum_{t=0}^\infty\beta^t\ln(c_t^h)$ where $\beta\in(0,1)$. The one good in the model is storable. If a nonnegative amount $k_t$ of the good is stored at time $t$, the outcome is that $\delta k_t$ of the good is carried into period $t+1$, where $\delta\in(0,1)$. Households are free to store nonnegative amounts of the good.

**a.**　Assume that there are no markets. Households are on their own. Find the autarkic consumption allocations and storage sequences for the two types of agents. What is the total per-period storage in this economy?

**b.**　Now assume that there exists a fiat currency, available in fixed supply of $M$, all of which is initially equally distributed among the even agents. Define an equilibrium with valued fiat currency. Compute a stationary equilibrium with valued fiat currency. Show that the associated allocation Pareto dominates the one you computed in part a.

**c.**　Suppose that in the storage technology $\delta=1$ (no depreciation) and that there is a fixed supply of fiat currency, initially distributed as in part b. Define an “eventually stationary” equilibrium. Show that there is a continuum of eventually stationary equilibrium price levels and allocations.

#### *Exercise 28.8*　Altered endowments

Consider a Bewley model identical to the one in the text, except that now the odd and even agents are endowed with the sequences

$$y_t^o=\{1-F,F,1-F,F,\ldots\}$$

$$y_t^e=\{F,1-F,F,1-F,\ldots\},$$

where $0<F<(1-c^o)$, where $c^o$ is the solution of equation (28.4.4).

Compute the equilibrium allocation and price level. How do these objects vary across economies with different levels of $F$? For what values of $F$ does a stationary equilibrium with valued fiat currency exist?

#### *Exercise 28.9*　Inside money

Consider an environment with equal numbers $N$ of two types of households, odd and even, who have endowment sequences

$$\{y_t^o\}_{t=0}^\infty=\{1,0,1,0,\ldots\}$$

$$\{y_t^e\}_{t=0}^\infty=\{0,1,0,1,\ldots\}.$$

Households of type $h$ order consumption sequences by $\sum_{t=0}^\infty\beta^t u(c_t^h)$. At the beginning of time 0, each even agent is endowed with $M$ units of an unbacked fiat currency and owes $F$ units of consumption goods; each odd agent is owed $F$ units of consumption goods and owns 0 units of currency. At time $t\ge0$, a household of type $h$ chooses to carry over $m_t^h\ge0$ of currency from time $t$ to $t+1$. (We start households out with these debts or assets at time 0 to support a stationary equilibrium.) Each period $t\ge0$, households can issue indexed one-period debt in amount $b_t$, promising to pay off $b_tR_t$ at $t+1$, subject to the constraint that $b_t\ge -F/R_t$, where $F>0$ is a parameter characterizing the borrowing constraint and $R_t$ is the rate of return on these loans between time $t$ and $t+1$. (When $F=0$, we get the Bewley-Townsend model.) A household’s period $t$ budget constraint is

$$c_t+m_t/p_t+b_t=y_t+m_{t-1}/p_t+b_{t-1}R_{t-1},$$

where $R_{t-1}$ is the gross real rate of return on indexed debt between time $t-1$ and $t$. If $b_t<0$, the household is borrowing at $t$, and if $b_t>0$, the household is lending at $t$.

**a.**　Define a competitive equilibrium in which valued fiat currency and private loans coexist.

**b.**　Argue that, in the equilibrium defined in part a, the real rates of return on currency and indexed debt must be equal.

**c.**　Assume that $0<F<(1-c^o)/2$, where $c^o$ is the solution of equation (28.4.4). Show that there exists a stationary equilibrium with a constant price level and that the allocation equals that associated with the stationary equilibrium of the $F=0$ version of the model. How does $F$ affect the price level? Explain.

**d.**　Suppose that $F=(1-c^o)/2$. Show that there is a stationary equilibrium with private loans but that fiat currency is valueless in that equilibrium.

**e.**　Suppose that $F=\frac{\beta}{1+\beta}$. For a stationary equilibrium, find an equilibrium allocation and interest rate.

**f.**　Suppose that $F\in[(1-c^o)/2,\frac{\beta}{1+\beta}]$. Argue that there is a stationary equilibrium (without valued currency) in which the real rate of return on debt is $R\in(1,\beta^{-1})$.

#### *Exercise 28.10*　Initial conditions and inside money

Consider a version of the preceding model in which each odd person is initially endowed with no currency and no IOUs, and each even person is initially endowed with $M/N$ units of currency but no IOUs. At every time $t\ge0$, each agent can issue one-period IOUs promising to pay off $F/R_t$ units of consumption in period $t+1$, where $R_t$ is the gross real rate of return on currency or IOUs between periods $t$ and $t+1$. The parameter $F$ obeys the same restrictions imposed in exercise 28.9.

**a.**　Find an equilibrium with valued fiat currency in which the tail of the allocation for $t\ge1$ and the tail of the price level sequence, respectively, are identical with that found in exercise 28.9.

**b.**　Find the price level, the allocation, and the rate of return on currency and consumption loans at period 0.

#### *Exercise 28.11*　Real bills experiment

Consider a version of exercise 28.9. The initial conditions and restrictions on borrowing are as described in exercise 28.9. However, now the government augments the currency stock by an “open market operation” as follows: In period 0, the government issues $\bar M-M$ units per each odd agent for the purpose of purchasing $\Delta$ units of IOUs issued at time 0 by the even agents. Assume that $0<\Delta<F$. At each time $t\ge1$, the government uses any net real interest payments from its stock IOUs from the private sector to decrease the outstanding stock of currency. Thus, the government’s budget constraint sequence is

$$\frac{\bar M-M}{p_0}=\Delta,\quad t=0,$$

$$\frac{\bar M_t-\bar M_{t-1}}{p_t}=-(R_{t-1}-1)\Delta,\quad t\ge1.$$

Here, $R_{t-1}$ is the gross rate of return on consumption loans from $t-1$ to $t$, and $\bar M_t$ is the total stock of currency outstanding at the end of time $t$.

**a.**　Verify that there exists a stationary equilibrium with valued fiat currency in which the allocation has the form (28.4.3) where $c_0$ solves equation (28.4.4).

**b.**　Find a formula for the price level in this stationary equilibrium. Describe how the price level varies with the value of $\Delta$.

**c.**　Does the “quantity theory of money” hold in this example?
