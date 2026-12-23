---
title: "Chapter 9 Overlapping Generations"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "370-397"
printed_pages: "331-358"
transcribed: "2026-12-23"
---

## Chapter 9 Overlapping Generations

This chapter describes the pure exchange overlapping generations model of Paul Samuelson (1958). We begin with an abstract presentation that treats the overlapping generations model as a special case of the chapter 8 general equilibrium model with complete markets and all trades occurring at time 0. A peculiar type of heterogeneity across agents distinguishes the model. Each individual cares about consumption only at two adjacent dates, and the set of individuals who care about consumption at a particular date includes some who care about consumption one period earlier and others who care about consumption one period later. We shall study how this special preference and demographic pattern affects some of the outcomes of the chapter 8 model.

While it helps to reveal the fundamental structure, allowing complete markets with time 0 trading in an overlapping generations model strains credulity. The formalism envisions that equilibrium price and quantity sequences are set at time 0, before the participants who are to execute the trades have been born. For that reason, most applied work with the overlapping generations model adopts a sequential-trading arrangement, like the sequential trade in Arrow securities described in chapter 8. The sequential-trading arrangement has all trades executed by agents living in the here and now. Nevertheless, equilibrium quantities and intertemporal prices are equivalent between these two trading arrangements. Therefore, analytical results found in one setting transfer to the other.

Later in the chapter, we use versions of the model with sequential trading to tell how the overlapping generations model provides a framework for thinking about equilibria with government debt and/or valued fiat currency, intergenerational transfers, and fiscal policy.

### 9.1. Endowments and preferences

Time is discrete, starts at $t=1$, and lasts forever, so $t=1,2,\ldots$. There is an infinity of agents named $i=0,1,\ldots$. We can also regard $i$ as agent $i$'s period of birth. There is a single good at each date. The good is not storable. There is no uncertainty. Each agent has a strictly concave, twice continuously differentiable, one-period utility function $u(c)$, which is strictly increasing in consumption $c$ of the one good. Agent $i$ consumes a vector $c^i=\{c_t^i\}_{t=1}^\infty$ and has the special utility function

$$U^i(c^i)=u(c_i^i)+u(c_{i+1}^i),\quad i\geq1, \tag{9.1.1a}$$
$$U^0(c^0)=u(c_1^0). \tag{9.1.1b}$$

Notice that agent $i$ only wants goods dated $i$ and $i+1$. The interpretation of equations (9.1.1) is that agent $i$ lives during periods $i$ and $i+1$ and wants to consume only when he is alive.

Each household has an endowment sequence $y^i$ satisfying $y_i^i\geq0,y_{i+1}^i\geq0,y_t^i=0\ \forall t\neq i$ or $i+1$. Thus, households are endowed with goods only when they are alive.

### 9.2. Time 0 trading

We use the definition of competitive equilibrium from chapter 8. Thus, we temporarily suspend disbelief and proceed in the style of Debreu (1959) with time 0 trading. Specifically, we imagine that there is a “clearinghouse” at time 0 that posts prices and, at those prices, aggregates demands and supplies for goods in different periods. An equilibrium price vector makes markets for all periods $t\geq2$ clear, but there may be excess supply in period 1; that is, the clearinghouse might end up with goods left over in period 1. Any such excess supply of goods in period 1 can be given to the initial old generation without any effects on the equilibrium price vector, since those old agents optimally consume all their wealth in period 1 and do not want to buy goods in future periods. The reason for our special treatment of period 1 will become clear as we proceed.

Thus, at date 0, there are complete markets in time $t$ consumption goods with date 0 price $q_t^0$. A household's budget constraint is

$$\sum_{t=1}^\infty q_t^0c_t^i\leq\sum_{t=1}^\infty q_t^0y_t^i. \tag{9.2.1}$$

Letting $\mu^i$ be a Lagrange multiplier attached to consumer $i$'s budget constraint, the consumer's first-order conditions are

$$\mu^iq_i^0=u'(c_i^i), \tag{9.2.2a}$$
$$\mu^iq_{i+1}^0=u'(c_{i+1}^i), \tag{9.2.2b}$$
$$c_t^i=0\text{ if }t\notin\{i,i+1\}. \tag{9.2.2c}$$

Evidently an allocation is feasible if for all $t\geq1$,

$$c_t^t+c_t^{t-1}\leq y_t^t+y_t^{t-1}. \tag{9.2.3}$$

DEFINITION: An allocation is *stationary* if $c_{i+1}^i=c_o,c_i^i=c_y\ \forall i\geq1$.

Here the subscript $o$ denotes old and $y$ denotes young. Note that we do not require that $c_1^0=c_o$. We call an equilibrium with a stationary allocation a *stationary equilibrium*.

#### 9.2.1. Example equilibria

Let $\epsilon\in(0,.5)$. The endowments are

$$\begin{aligned}y_i^i&=1-\epsilon,\ \forall i\geq1,\\y_{i+1}^i&=\epsilon,\ \forall i\geq0,\\y_t^i&=0\text{ otherwise.}\end{aligned} \tag{9.2.4}$$

This economy has many equilibria. We describe two stationary equilibria now, and later we shall describe some nonstationary equilibria. We can use a guess-and-verify method to confirm the following two equilibria.

**1.**　Equilibrium H: a high-interest-rate equilibrium. Set $q_t^0=1\ \forall t\geq1$ and $c_i^i=c_{i+1}^i=.5$ for all $i\geq1$ and $c_1^0=\epsilon$. To verify that this is an equilibrium, notice that each household's first-order conditions are satisfied and that the allocation is feasible. Extensive intergenerational trade occurs at time 0 at the equilibrium price vector $q_t^0$. Constraint (9.2.3) holds with equality for all $t\geq2$ but with strict inequality for $t=1$. Some of the $t=1$ consumption good is left unconsumed.

**2.**　Equilibrium L: a low-interest-rate equilibrium. Set $q_1^0=1$, $\frac{q_{t+1}^0}{q_t^0}=\frac{u'(\epsilon)}{u'(1-\epsilon)}=\alpha>1$. Set $c_t^i=y_t^i$ for all $i,t$. This equilibrium is autarkic, with prices being set to eradicate all trade.

#### 9.2.2. Relation to welfare theorems

As we shall explain in more detail later, equilibrium H Pareto dominates equilibrium L. In equilibrium H every generation after the initial old one is better off and no generation is worse off than in equilibrium L. The equilibrium H allocation is strange because some of the time 1 good is not consumed, leaving room to set up a giveaway program to the initial old that makes them better off and costs subsequent generations nothing. We shall see how the institution of either perpetual government debt or of fiat money can accomplish this purpose.[1]

> **[Note 1]**　See Karl Shell (1971) for an investigation that characterizes why some competitive equilibria in overlapping generations models fail to be Pareto optimal. Shell cites earlier studies that had sought reasons why the welfare theorems seem to fail in the overlapping generations structure.

Equilibrium L is a competitive equilibrium that evidently fails to satisfy one of the assumptions needed to deliver the first fundamental theorem of welfare economics, which identifies conditions under which a competitive equilibrium allocation is Pareto optimal.[2] The condition of the theorem that is violated by equilibrium L is the assumption that the value of the aggregate endowment at the equilibrium prices is finite.[3]

> **[Note 2]**　See Mas-Colell, Whinston, and Green (1995) and Debreu (1954).

> **[Note 3]**　Note that if the horizon of the economy were finite, then the counterpart of equilibrium H would not exist and the allocation of the counterpart of equilibrium L would be Pareto optimal.

#### 9.2.3. Nonstationary equilibria

Our example economy has more equilibria. To construct more equilibria, we summarize preferences and consumption decisions in terms of an offer curve. We describe a graphical apparatus proposed by David Gale (1973) and used to good advantage by William Brock (1990).

DEFINITION: The household's *offer curve* is the locus of $(c_i^i,c_{i+1}^i)$ that solves

$$\max_{\{c_i^i,c_{i+1}^i\}}\ U(c^i)$$

subject to

$$c_i^i+\alpha_ic_{i+1}^i\leq y_i^i+\alpha_iy_{i+1}^i.$$

Here $\alpha_i\equiv\frac{q_{i+1}^0}{q_i^0}$, the reciprocal of the one-period gross rate of return from period $i$ to $i+1$, is treated as a parameter.

Evidently, the offer curve solves the following pair of equations:

$$c_i^i+\alpha_ic_{i+1}^i=y_i^i+\alpha_iy_{i+1}^i \tag{9.2.5a}$$
$$\frac{u'(c_{i+1}^i)}{u'(c_i^i)}=\alpha_i \tag{9.2.5b}$$

for $\alpha_i>0$. We denote the offer curve by

$$\psi(c_i^i,c_{i+1}^i)=0.$$

The graphical construction of the offer curve is illustrated in Figure 9.2.1. We trace it out by varying $\alpha_i$ in the household's problem and reading tangency points between the household's indifference curve and the budget line. The resulting locus depends on the endowment vector and lies above the indifference curve through the endowment vector. By construction, the following property is also true: at the intersection between the offer curve and a straight line through the endowment point, the straight line is tangent to an indifference curve.[4]

> **[Note 4]**　Given our assumptions on preferences and endowments, the conscientious reader will note that Figure 9.2.1 appears distorted because the offer curve really ought to intersect the feasibility line along the 45 degree line with $c_t^t=c_{t+1}^t$, i.e., at the allocation affiliated with equilibrium H above.

![Figure 9.2.1](../images/chapter9/fig9-2-1-offer-curve-feasibility.png)

*Figure 9.2.1: The offer curve and feasibility line.*

Following Gale (1973), we can use the offer curve and a straight line depicting feasibility in the $(c_i^i,c_i^{i-1})$ plane to construct a machine for computing equilibrium allocations and prices. In particular, we can use the following pair of difference equations to solve for an equilibrium allocation. For $i\geq1$, the equations are[5]

$$\psi(c_i^i,c_{i+1}^i)=0, \tag{9.2.6a}$$
$$c_i^i+c_i^{i-1}=y_i^i+y_i^{i-1}. \tag{9.2.6b}$$

We take $c_1^1$ as an initial condition. After the allocation has been computed, the equilibrium price system can be computed from

$$q_i^0=u'(c_i^i)$$

for all $i\geq1$.

> **[Note 5]**　By imposing equation (9.2.6b) with equality, we are implicitly possibly including a giveaway program to the initial old.

#### 9.2.4. Computing equilibria

*Example 1:*　Gale's equilibrium computation machine: A procedure for constructing an equilibrium is illustrated in Figure 9.2.2, which reproduces a version of a graph of David Gale (1973). Start with a proposed $c_1^1$, a time 1 allocation to the initial young. Then use the feasibility line to find the *maximal* feasible value for $c_1^0$, the time 1 allocation to the initial old. In the Arrow-Debreu equilibrium, the allocation to the initial old will be less than this maximal value, so that some of the time 1 good is thrown away. The reason for this is that the budget constraint of the initial old, $q_1^0(c_1^0-y_1^0)\leq0$, implies that $c_1^0=y_1^0$.[6] The candidate time 1 allocation is thus feasible, but the time 1 young will choose $c_1^1$ only if the price $\alpha_1$ is such that $(c_2^1,c_1^1)$ lies on the offer curve. Therefore, we choose $c_2^1$ from the point on the offer curve that cuts a vertical line through $c_1^1$. Then we proceed to find $c_2^2$ from the intersection of a horizontal line through $c_2^1$ and the feasibility line. We continue recursively in this way, choosing $c_i^i$ as the intersection of the feasibility line with a horizontal line through $c_i^{i-1}$, then choosing $c_{i+1}^i$ as the intersection of a vertical line through $c_i^i$ and the offer curve. We can construct a sequence of $\alpha_i$'s from the slope of a straight line through the endowment point and the sequence of $(c_i^i,c_{i+1}^i)$ pairs that lie on the offer curve.

> **[Note 6]**　Soon we shall discuss another market structure that avoids throwing away any of the initial endowment by augmenting the endowment of the initial old with a particular zero-dividend infinitely durable asset.

If the offer curve has the shape drawn in Figure 9.2.2, any $c_1^1$ between the upper and lower intersections of the offer curve and the feasibility line is an equilibrium setting of $c_1^1$. Each such $c_1^1$ is associated with a distinct allocation and $\alpha_i$ sequence, all but one of them converging to the *low*-interest-rate stationary equilibrium allocation and interest rate.

*Example 2:*　Endowment at $+\infty$: Take the preference and endowment structure of the previous example and modify only one feature. Change the endowment of the initial old to be $y_1^0=\epsilon>0$ *and* “$\delta=1-\epsilon>0$ units of consumption at $t=+\infty$,” by which we mean that we take

$$\sum_t q_t^0y_t^0=q_1^0\epsilon+\delta\lim_{t\to\infty}q_t^0.$$

It is easy to verify that the only competitive equilibrium of the economy with this specification of endowments has $q_t^0=1\ \forall t\geq1$, and thus $\alpha_t=1\ \forall t\geq1$.

![Figure 9.2.2](../images/chapter9/fig9-2-2-nonstationary-equilibrium.png)

*Figure 9.2.2: A nonstationary equilibrium allocation.*

The reason is that all the “low-interest-rate” equilibria that we computed in example 1 would assign an infinite value to the endowment of the initial old. Confronted with such prices, the initial old would demand unbounded consumption. That is not feasible. Therefore, such a price system cannot be an equilibrium.

*Example 3:*　A Lucas tree: Take the preference and endowment structure to be the same as example 1 and modify only one feature. Endow the initial old with a “Lucas tree,” namely, a claim to a constant stream of $d>0$ units of consumption for each $t\geq1$.[7] Thus, the budget constraint of the initial old person now becomes

$$q_1^0c_1^0=d\sum_{t=1}^\infty q_t^0+q_1^0y_1^0.$$

The offer curve of each young agent remains as before, but now the feasibility line is

$$c_i^i+c_i^{i-1}=y_i^i+y_i^{i-1}+d$$

> **[Note 7]**　This is a version of an example of Brock (1990). The 'Lucas tree' refers to a colorful interpretation of a dividend stream as 'fruit' falling from a 'tree' in a pure exchange economy studied by Lucas (1978). See chapter 13.

for $i\geq1$. Note that young agents are endowed below the feasibility line. From Figure 9.2.3, it seems that there are two candidates for stationary equilibria, one with constant $\alpha<1$, another with constant $\alpha>1$. The one with $\alpha<1$ is associated with the steeper budget line in Figure 9.2.3. However, the candidate stationary equilibrium with $\alpha>1$ cannot be an equilibrium for a reason similar to that encountered in example 2. At the price system associated with an $\alpha>1$, the wealth of the initial old would be unbounded, which would prompt them to consume an unbounded amount, which is not feasible. This argument rules out not only the stationary $\alpha>1$ equilibrium but also all nonstationary candidate equilibria that converge to that constant $\alpha$. Therefore, there is a unique equilibrium; it is stationary and has $\alpha<1$.

![Figure 9.2.3](../images/chapter9/fig9-2-3-unique-equilibrium-fixed-dividend.png)

*Figure 9.2.3: Unique equilibrium with a fixed-dividend asset.*

If we interpret the gross rate of return on the tree as $\alpha^{-1}=\frac{p+d}{p}$, where $p=\sum_{t=1}^\infty q_t^0d$, we can compute that $p=\frac{d}{R-1}$ where $R=\alpha^{-1}$. Here $p$ is the price of the Lucas tree.

In terms of the logarithmic preference example 5 below, the difference equation (9.2.9) becomes modified to

$$\alpha_i=\frac{1+2d}{\epsilon}-\frac{\epsilon^{-1}-1}{\alpha_{i-1}}. \tag{9.2.7}$$

*Example 4:*　Government expenditures: Take the preferences and endowments to be as in example 1 again, but now alter the feasibility condition to be

$$c_i^i+c_i^{i-1}+g=y_i^i+y_i^{i-1}$$

for all $i\geq1$ where $g>0$ is a positive level of government purchases. The “clearinghouse” is now looking for an equilibrium price vector such that this feasibility constraint is satisfied. We assume that government purchases do not give utility. The offer curve and the feasibility line look as in Figure 9.2.4. Notice that the endowment point $(y_i^i,y_{i+1}^i)$ lies *outside* the relevant feasibility line. Formally, this graph looks like example 3, but with a “negative dividend $d$.” Now there are two stationary equilibria with $\alpha>1$, and a continuum of equilibria converging to the higher $\alpha$ equilibrium (the one with the lower slope $\alpha^{-1}$ of the associated budget line). Equilibria with $\alpha>1$ cannot be ruled out by the argument in example 3 because no one's endowment sequence receives infinite value when $\alpha>1$.

Later, we shall interpret this example as one in which a government finances a constant deficit either by money creation or by borrowing at a negative real net interest rate. We shall discuss this and other examples in a setting with sequential trading.

*Example 5:*　Log utility: Suppose that $u(c)=\ln c$ and that the endowment is described by equations (9.2.4). Then the offer curve is given by the recursive formulas $c_i^i=.5(1-\epsilon+\alpha_i\epsilon)$, $c_{i+1}^i=\alpha_i^{-1}c_i^i$. Let $\alpha_i$ be the gross rate of return facing the young at $i$. Feasibility at $i$ and the offer curves then imply

$$\frac{1}{2\alpha_{i-1}}(1-\epsilon+\alpha_{i-1}\epsilon)+.5(1-\epsilon+\alpha_i\epsilon)=1. \tag{9.2.8}$$

This implies the difference equation

$$\alpha_i=\epsilon^{-1}-\frac{\epsilon^{-1}-1}{\alpha_{i-1}}. \tag{9.2.9}$$

![Figure 9.2.4](../images/chapter9/fig9-2-4-debt-money-financed.png)

*Figure 9.2.4: Equilibria with debt- or money-financed government deficit finance.*

See Figure 9.2.2. An equilibrium $\alpha_i$ sequence must satisfy equation (9.2.8) and have $\alpha_i>0$ for all $i$. Evidently, $\alpha_i=1$ for all $i\geq1$ is an equilibrium $\alpha$ sequence. So is any $\alpha_i$ sequence satisfying equation (9.2.8) and $\alpha_1\geq1$; $\alpha_1<1$ will not work because equation (9.2.8) implies that the tail of $\{\alpha_i\}$ is an unbounded negative sequence. The limiting value of $\alpha_i$ for any $\alpha_1>1$ is $\frac{1-\epsilon}{\epsilon}=u'(\epsilon)/u'(1-\epsilon)$, which is the interest factor associated with the stationary autarkic equilibrium. Notice that Figure 9.2.2 suggests that the stationary $\alpha_i=1$ equilibrium is not stable, while the autarkic equilibrium is.

### 9.3. Sequential trading

We now alter the trading arrangement to bring them into line with standard presentations of the overlapping generations model. We abandon the time 0, complete markets trading arrangement and replace it with sequential trading in which a durable asset, either government debt or unbacked fiat money or claims on a Lucas tree, is passed from old to young. Some cross-generation transfers occur with voluntary exchanges, while others are engineered by government tax and transfer programs.

### 9.4. Money

In Samuelson's (1958) version of the model, trading occurs sequentially through a medium of exchange, an inconvertible (or “fiat”) currency. In Samuelson's model, preferences and endowments are as described above, with one important additional component of the endowment. At date $t=1$, old agents are endowed in the aggregate with $M>0$ units of intrinsically worthless currency. No one has promised to redeem the currency for goods. The currency is not “backed” by any government promise to redeem it for goods. But as Samuelson showed, there exists a system of expectations that makes unbacked currency be valued. Currency will be valued today if people expect it to be valued tomorrow. Samuelson thus envisioned a situation in which currency is backed by expectations without promises.

For each date $t\geq1$, young agents purchase $m_t^i$ units of currency at a price of $1/p_t$ units of the time $t$ consumption good. Here $p_t\geq0$ is the time $t$ price level. At each $t\geq1$, each old agent exchanges his holdings of currency for the time $t$ consumption good. The budget constraints of a young agent born in period $i\geq1$ are

$$c_i^i+\frac{m_i^i}{p_i}\leq y_i^i, \tag{9.4.1}$$
$$c_{i+1}^i\leq\frac{m_i^i}{p_{i+1}}+y_{i+1}^i, \tag{9.4.2}$$
$$m_i^i\geq0. \tag{9.4.3}$$

If $m_i^i\geq0$, inequalities (9.4.1) and (9.4.2) imply

$$c_i^i+c_{i+1}^i\left(\frac{p_{i+1}}{p_i}\right)\leq y_i^i+y_{i+1}^i\left(\frac{p_{i+1}}{p_i}\right). \tag{9.4.4}$$

Provided that we set

$$\frac{p_{i+1}}{p_i}=\alpha_i=\frac{q_{i+1}^0}{q_i^0},$$

this budget set is identical with equation (9.2.1).

We use the following definitions:

DEFINITION: A nominal price sequence is a positive sequence $\{p_i\}_{i\geq1}$.

DEFINITION: An equilibrium with valued fiat money is a feasible allocation and a nominal price sequence with $p_t<+\infty$ for all $t$ such that given the price sequence, the allocation solves the household's problem for each $i\geq1$.

The qualification that $p_t<+\infty$ for all $t$ means that fiat money is valued. Sometimes we call an equilibrium with valued fiat money a 'monetary equilibrium'. If $\frac{1}{p_t}=+\infty$, we sometimes call it a 'nonmonetary equilibrium'.

#### 9.4.1. Computing more equilibria with valued fiat currency

Summarize the household's optimal decisions with a saving function

$$y_i^i-c_i^i=s(\alpha_i;y_i^i,y_{i+1}^i). \tag{9.4.5}$$

Then the equilibrium conditions for the model are

$$\frac{M}{p_i}=s(\alpha_i;y_i^i,y_{i+1}^i) \tag{9.4.6a}$$
$$\alpha_i=\frac{p_{i+1}}{p_i}, \tag{9.4.6b}$$

where it is understood that $c_{i+1}^i=y_{i+1}^i+\frac{M}{p_{i+1}}$. Equation (9.4.6a) states that at time $i$ the net of saving of generation $i$ (the expression on the right side) equals the net dissaving of generation $i-1$ (the expression on the left side). To compute an equilibrium, we solve the difference equations (9.4.6) for $\{p_i\}_{i=1}^\infty$, then get the allocation from the household's budget constraints evaluated at equality at the equilibrium level of real balances. As an example, suppose that $u(c)=\ln(c)$, and that $(y_i^i,y_{i+1}^i)=(w_1,w_2)$ with $w_1>w_2$. The saving function is $s(\alpha_i)=.5(w_1-\alpha_iw_2)$. Then equation (9.4.6a) becomes

$$.5\left(w_1-w_2\frac{p_{t+1}}{p_t}\right)=\frac{M}{p_t}$$

or

$$p_t=2M/w_1+\left(\frac{w_2}{w_1}\right)p_{t+1}. \tag{9.4.7}$$

This is a difference equation whose solutions with a positive price level are

$$p_t=\frac{2M}{w_1\left(1-\frac{w_2}{w_1}\right)}+c\left(\frac{w_1}{w_2}\right)^t, \tag{9.4.8}$$

for any scalar $c>0$.[8] The solution $c=0$ is the unique stationary solution. Solutions with $c>0$ have uniformly higher price levels than the $c=0$ solution, and have the value of currency approaching zero in the limit as $t\rightarrow+\infty$.

> **[Note 8]**　See the appendix to chapter 2.

#### 9.4.2. Equivalence of equilibria

We briefly look back at the equilibria with time 0 trading and note that the equilibrium allocations are the same under time 0 and sequential trading. Thus, the following proposition asserts that with an adjustment to the endowment and the consumption allocated to the initial old, a competitive equilibrium allocation with time 0 trading is an equilibrium allocation in the fiat money economy (with sequential trading).

PROPOSITION: Let $\bar{c}^i$ denote a competitive equilibrium allocation (with time 0 trading) and suppose that it satisfies $\bar{c}_1^1<y_1^1$. Then there exists an equilibrium (with sequential trading) of the monetary economy with allocation that satisfies $c_i^i=\bar{c}_i^i,c_{i+1}^i=\bar{c}_{i+1}^i$ for $i\geq1$.

PROOF: Take the competitive equilibrium allocation and price system and form $\alpha_i=q_{i+1}^0/q_i^0$. Set $m_i^i/p_i=y_i^i-\bar{c}_i^i$. Set $m_i^i=M$ for all $i\geq1$, and determine $p_1$ from $\frac{M}{p_1}=y_1^1-\bar{c}_1^1$. This last equation determines a positive initial price level $p_1$ provided that $y_1^1-\bar{c}_1^1>0$. Determine subsequent price levels from $p_{i+1}=\alpha_ip_i$. Determine allocation to initial old from $c_1^0=y_1^0+\frac{M}{p_1}=y_1^0+(y_1^1-\bar{c}_1^1)$. $\blacksquare$

In the monetary equilibrium, time $t$ real balances equal the per capita saving of the young and the per capita dissaving of the old. To be a monetary equilibrium, both quantities must be positive for all $t\geq1$.

A converse of the proposition is true.

PROPOSITION: Let $\bar{c}^i$ be an equilibrium allocation for the fiat money economy. Then there is a competitive equilibrium with time 0 trading with the same allocation, provided that the endowment of the initial old is augmented with an appropriate transfer from the clearinghouse.

To verify this proposition, we have to construct the required transfer from the clearinghouse to the initial old. Evidently, it is $y_1^1-\bar{c}_1^1$. We invite the reader to complete the proof.

### 9.5. Deficit finance

For the rest of this chapter, we shall assume sequential trading. With sequential trading of fiat currency, this section reinterprets one of our earlier examples with time 0 trading, the example with government spending.

Consider the following overlapping generations model: The population is constant. At each date $t\geq1$, $N$ identical young agents are endowed with $(y_t^t,y_{t+1}^t)=(w_1,w_2)$, where $w_1>w_2>0$. A government levies lump-sum taxes of $\tau_1$ on each young agent and $\tau_2$ on each old agent alive at each $t\geq1$. There are $N$ old people at time 1 each of whom is endowed with $w_2$ units of the consumption good and $M_0>0$ units of inconvertible, perfectly durable fiat currency. The initial old have utility function $c_1^0$. The young have utility function $u(c_t^t)+u(c_{t+1}^t)$. For each date $t\geq1$ the government augments the currency supply according to

$$M_t-M_{t-1}=p_t(g-\tau_1-\tau_2), \tag{9.5.1}$$

where $g$ is a constant stream of government expenditures per capita and $0<p_t\leq+\infty$ is the price level. If $p_t=+\infty$, we intend that equation (9.5.1) be interpreted as

$$g=\tau_1+\tau_2. \tag{9.5.2}$$

For each $t\geq1$, each young person's behavior is summarized by

$$s_t=f(R_t;\tau_1,\tau_2)=\arg\max_{s\geq0}\left[u(w_1-\tau_1-s)+u(w_2-\tau_2+R_ts)\right]. \tag{9.5.3}$$

DEFINITION: An equilibrium with valued fiat currency is a pair of positive sequences $\{M_t,p_t\}$ such that (a) given the price level sequence, $M_t/p_t=f(R_t)$ (the dependence on $\tau_1,\tau_2$ being understood); (b) $R_t=p_t/p_{t+1}$; and (c) the government budget constraint (9.5.1) is satisfied for all $t\geq1$.

The condition $f(R_t)=M_t/p_t$ can be written as $f(R_t)=M_{t-1}/p_t+(M_t-M_{t-1})/p_t$. The left side is the saving of the young. The first term on the right side is the dissaving of the old (the real value of currency that they exchange for time $t$ consumption). The second term on the right is the dissaving of the government (its deficit), which is the real value of the additional currency that the government prints at $t$ and uses to purchase time $t$ goods from the young.

To compute an equilibrium, define $d=g-\tau_1-\tau_2$ and write equation (9.5.1) as

$$\frac{M_t}{p_t}=\frac{M_{t-1}}{p_{t-1}}\frac{p_{t-1}}{p_t}+d$$

for $t\geq2$ and

$$\frac{M_1}{p_1}=\frac{M_0}{p_1}+d$$

for $t=1$. Substitute the equilibrium condition $M_t/p_t=f(R_t)$ into these equations to get

$$f(R_t)=f(R_{t-1})R_{t-1}+d \tag{9.5.4a}$$

for $t\geq2$ and

$$f(R_1)=\frac{M_0}{p_1}+d. \tag{9.5.4b}$$

Given $p_1$, which determines an initial $R_1$ by means of equation (9.5.4b), equations (9.5.4) form an autonomous difference equation in $R_t$. With appropriate transformations of variables, this system can be solved using Figure 9.2.4.

#### 9.5.1. Steady states and the Laffer curve

Let's seek a stationary solution of equations (9.5.4), a quest rendered reasonable by the fact that $f(R_t)$ is time invariant (because the endowment and the tax patterns as well as the government deficit $d$ are time-invariant). Guess that $R_t=R$ for $t\geq1$. Then equations (9.5.4) become

$$f(R)(1-R)=d, \tag{9.5.5a}$$
$$f(R)=\frac{M_0}{p_1}+d. \tag{9.5.5b}$$

For example, suppose that $u(c)=\ln(c)$. Then $f(R)=\frac{w_1-\tau_1}{2}-\frac{w_2-\tau_2}{2R}$. We have graphed $f(R)(1-R)$ against $d$ in Figure 9.5.1. Notice that if there is one solution for equation (9.5.5a), then there are at least two.

![Figure 9.5.1](../images/chapter9/fig9-5-1-laffer-curve.png)

*Figure 9.5.1: The Laffer curve in revenues from the inflation tax.*

Here $(1-R)$ can be interpreted as a tax rate on real balances, and $f(R)(1-R)$ is a Laffer curve for the inflation tax rate. The high-return (low-tax) $R=\bar{R}$ is associated with the good Laffer curve stationary equilibrium, and the low-return (high-tax) $R=\underline{R}$ comes with the bad Laffer curve stationary equilibrium. Once $R$ is determined, we can determine $p_1$ from equation (9.5.5b).

Figure 9.5.1 is isomorphic with Figure 9.2.4. The saving rate function $f(R)$ can be deduced from the offer curve. Thus, a version of Figure 9.2.4 can be used to solve the difference equation (9.5.4a) graphically. If we do so, we discover a continuum of nonstationary solutions of equation (9.5.4a), all but one of which have $R_t\rightarrow\underline{R}$ as $t\rightarrow\infty$. Thus, the bad Laffer curve equilibrium is stable.

The stability of the bad Laffer curve equilibrium arises under perfect foresight dynamics. Bruno and Fischer (1990) and Marcet and Sargent (1989) analyze how the system behaves under two different types of adaptive dynamics. They find that either under a crude form of adaptive expectations or under a least-squares learning scheme, $R_t$ converges to $\bar{R}$. This finding is comforting because the comparative dynamics are more plausible at $\bar{R}$ (larger deficits bring higher inflation). Furthermore, Marimon and Sunder (1993) present experimental evidence pointing toward the selection made by the adaptive dynamics. Marcet and Nicolini (2003) build and calibrate an adaptive model of several Latin American hyperinflations that rests on this selection. Sargent, Williams, and Zha (2009) extend and estimate the model.

### 9.6. Equivalent setups

This section describes some alternative asset structures and trading arrangements that support the same equilibrium allocation. We take a model with a government deficit and show how it can be supported with sequential trading in government-indexed bonds, sequential trading in fiat currency, or time 0 trading of Arrow-Debreu dated securities.

#### 9.6.1. The economy

An overlapping generations economy has one agent born at each $t\geq1$ and an initial old person at $t=1$. Young agents born at date $t$ have endowment pattern $(y_t^t,y_{t+1}^t)$ and utility function described earlier. An initial old person is endowed with $M_0>0$ units of unbacked currency and $y_1^0$ units of the consumption good. A stream of per-young-person government purchases is $\{g_t\}$.

DEFINITION: An equilibrium is a sequence $\{M_t,p_t\}_{t=1}^\infty$ with $0<p_t<+\infty$ and $M_t>0$ that (a) given $\{p_t\}$ satisfies

$$M_t=\arg\max_{\tilde{M}\geq0}\left[u(y_t^t-\tilde{M}/p_t)+u(y_{t+1}^t+\tilde{M}/p_{t+1})\right]; \tag{9.6.1a}$$

and (b) satisfies

$$M_t-M_{t-1}=p_tg_t. \tag{9.6.1b}$$

Now consider a version of the same economy in which there is no currency but rather indexed government bonds. The demographics and endowments are identical with the preceding economy, but now each initial old person is endowed with $B_1$ units of a maturing bond, denominated in units of time 1 consumption good. In period $t$, the government sells new one-period bonds to the young to finance its purchases $g_t$ of time $t$ goods and to pay off the one-period debt falling due at time $t$. Let $R_t>0$ be the gross real one-period rate of return on government debt between $t$ and $t+1$.

DEFINITION: An equilibrium with bond-financed government deficits is a sequence $\{B_{t+1},R_t\}_{t=1}^\infty$ that satisfies (a) given $\{R_t\}$,

$$B_{t+1}=\arg\max_{\tilde{B}}[u(y_t^t-\tilde{B}/R_t)+u(y_{t+1}^t+\tilde{B})]; \tag{9.6.2a}$$

and (b)

$$B_{t+1}/R_t=B_t+g_t, \tag{9.6.2b}$$

with $B_1\geq0$ given.

These two types of equilibria are isomorphic in the following sense: Take an equilibrium of the economy with money-financed deficits and transform it into an equilibrium of the economy with bond-financed deficits as follows: set $B_t=M_{t-1}/p_t$, $R_t=p_t/p_{t+1}$. It can be verified directly that these settings of bonds and interest rates, together with the original consumption allocation, form an equilibrium of the economy with bond-financed deficits.

Each of these two types of equilibria is evidently also isomorphic to the following equilibrium formulated with time 0 markets:

DEFINITION: Let $B_1^g$ represent claims to time 1 consumption owed by the government to the old at time 1. An equilibrium with time 0 trading is an initial level of government debt $B_1^g$, a price system $\{q_t^0\}_{t=1}^\infty$, and a sequence $\{s_t\}_{t=1}^\infty$ such that (a) given the price system,

$$s_t=\arg\max_{\tilde{s}}\left\{u(y_t^t-\tilde{s})+u\left[y_{t+1}^t+\left(\frac{q_t^0}{q_{t+1}^0}\right)\tilde{s}\right]\right\};$$

and (b)

$$q_1^0B_1^g+\sum_{t=1}^\infty q_t^0g_t=0. \tag{9.6.3}$$

Condition b is the Arrow-Debreu version of the government budget constraint. Condition a is the optimality condition for the intertemporal consumption decision of the young of generation $t$.

The government budget constraint in condition b can be represented recursively as

$$q_{t+1}^0B_{t+1}^g=q_t^0B_t^g+q_t^0g_t. \tag{9.6.4}$$

If we solve equation (9.6.4) forward and impose $\lim_{T\rightarrow\infty}q_{t+T}^0B_{t+T}^g=0$, we obtain the budget constraint (9.6.3) for $t=1$. Condition (9.6.3) makes it evident that when $\sum_{t=1}^\infty q_t^0g_t>0$, $B_1^g<0$, so that the government has negative net worth. This negative net worth corresponds to the unbacked claims that the market nevertheless values in the sequential-trading version of the model.

#### 9.6.2. Growth

It is easy to extend these models to the case in which there is growth in the population. Let there be $N_t=nN_{t-1}$ identical young people at time $t$, with $n>0$. For example, consider the economy with money-financed deficits. The total money supply is $N_tM_t$, and the government budget constraint is

$$N_tM_t-N_{t-1}M_{t-1}=N_tp_tg,$$

where $g$ is per-young-person government purchases. Dividing both sides of the budget constraint by $N_t$ and rearranging gives

$$\frac{M_t}{p_{t+1}}\frac{p_{t+1}}{p_t}=n^{-1}\frac{M_{t-1}}{p_t}+g. \tag{9.6.5}$$

This equation replaces equation (9.6.1b) in the definition of an equilibrium with money-financed deficits. (Note that in a steady state, $R=n$ is the high-interest-rate equilibrium.) Similarly, in the economy with bond-financed deficits, the government budget constraint would become

$$\frac{B_{t+1}}{R_t}=n^{-1}B_t+g_t.$$

It is also easy to modify things to permit the government to tax young and old people at $t$. In that case, with government bond finance the government budget constraint becomes

$$\frac{B_{t+1}}{R_t}=n^{-1}B_t+g_t-\tau_t^t-n^{-1}\tau_t^{t-1},$$

where $\tau_t^s$ is the time $t$ tax on a person born in period $s$.

### 9.7. Optimality and the existence of monetary equilibria

Wallace (1980) discusses the connection between nonoptimality of the equilibrium without valued money and existence of monetary equilibria. Abstracting from his assumption of a storage technology, we study how the arguments apply to a pure endowment economy. The environment is as follows. At any date $t$, the population consists of $N_t$ young agents and $N_{t-1}$ old agents where $N_t=nN_{t-1}$ with $n>0$. Each young person is endowed with $y_1>0$ goods, and an old person receives the endowment $y_2>0$. Preferences of a young agent at time $t$ are given by the utility function $u(c_t^t,c_{t+1}^t)$, which is twice differentiable with indifference curves that are convex to the origin. The two goods in the utility function are normal goods, and

$$\theta(c_1,c_2)\equiv u_1(c_1,c_2)/u_2(c_1,c_2),$$

the marginal rate of substitution function, approaches infinity as $c_2/c_1$ approaches infinity and approaches zero as $c_2/c_1$ approaches zero. The welfare of the initial old agents at time 1 is strictly increasing in $c_1^0$, and each one of them is endowed with $y_2$ goods and $m_0^0>0$ units of fiat money. Thus, the beginning-of-period aggregate nominal money balances in the initial period 1 are $M_0=N_0m_0^0$.

For all $t\geq1$, $M_t$, the post-transfer time $t$ stock of fiat money obeys $M_t=zM_{t-1}$ with $z>0$. The time $t$ transfer (or tax), $(z-1)M_{t-1}$, is divided equally at time $t$ among the $N_{t-1}$ members of the current old generation. The transfers (or taxes) are fully anticipated and are viewed as lump-sum: they do not depend on consumption and saving behavior. The budget constraints of a young agent born in period $t$ are

$$c_t^t+\frac{m_t^t}{p_t}\leq y_1, \tag{9.7.1}$$
$$c_{t+1}^t\leq y_2+\frac{m_t^t}{p_{t+1}}+\frac{(z-1)}{N_t}\frac{M_t}{p_{t+1}}, \tag{9.7.2}$$
$$m_t^t\geq0, \tag{9.7.3}$$

where $p_t>0$ is the time $t$ price level. In a nonmonetary equilibrium, the price level is infinite, so the real values of both money holdings and transfers are zero. Since all members in a generation are identical, the nonmonetary equilibrium is autarky with a marginal rate of substitution equal to

$$\theta_{\text{aut}}\equiv\frac{u_1(y_1,y_2)}{u_2(y_1,y_2)}.$$

We ask two questions about this economy. Under what circumstances does a monetary equilibrium exist? And, when it exists, under what circumstances does it improve matters?

Let $\hat{m}_t$ denote the equilibrium real money balances of a young agent at time $t$, $\hat{m}_t\equiv M_t/(N_tp_t)$. Substitution of equilibrium money holdings into budget constraints (9.7.1) and (9.7.2) at equality yield $c_t^t=y_1-\hat{m}_t$ and $c_{t+1}^t=y_2+n\hat{m}_{t+1}$. In a monetary equilibrium, $\hat{m}_t>0$ for all $t$ and the marginal rate of substitution $\theta(c_t^t,c_{t+1}^t)$ satisfies

$$\theta(y_1-\hat{m}_t,y_2+n\hat{m}_{t+1})=\frac{p_t}{p_{t+1}}>\theta_{\text{aut}},\quad \forall t\geq1. \tag{9.7.4}$$

The equality part of (9.7.4) is the first-order condition for money holdings of an agent born in period $t$ evaluated at the equilibrium allocation. Since $c_t^t<y_1$ and $c_{t+1}^t>y_2$ in a monetary equilibrium, the inequality in (9.7.4) follows from the assumption that the two goods in the utility function are normal goods.

Another useful characterization of the equilibrium rate of return on money, $p_t/p_{t+1}$, can be obtained as follows. By the rule generating $M_t$ and the equilibrium condition $M_t/p_t=N_t\hat{m}_t$, we have for all $t$,

$$\frac{p_t}{p_{t+1}}=\frac{M_{t+1}}{zM_t}\frac{p_t}{p_{t+1}}=\frac{N_{t+1}\hat{m}_{t+1}}{zN_t\hat{m}_t}=\frac{n}{z}\frac{\hat{m}_{t+1}}{\hat{m}_t}. \tag{9.7.5}$$

We are now ready to address our first question, under what circumstances does a monetary equilibrium exist?

PROPOSITION: $\theta_{\text{aut}}z<n$ is necessary and sufficient for the existence of at least one monetary equilibrium.

PROOF: We first establish necessity. Suppose to the contrary that there is a monetary equilibrium and $\theta_{\text{aut}}z/n\geq1$. Then, by the inequality part of (9.7.4) and expression (9.7.5), we have for all $t$,

$$\frac{\hat{m}_{t+1}}{\hat{m}_t}>\frac{z\theta_{\text{aut}}}{n}\geq1. \tag{9.7.6}$$

If $z\theta_{\text{aut}}/n>1$, one plus the net growth rate of $\hat{m}_t$ is bounded uniformly above one and, hence, the sequence $\{\hat{m}_t\}$ is unbounded, which is inconsistent with an equilibrium because real money balances per capita cannot exceed the endowment $y_1$ of a young agent. If $z\theta_{\text{aut}}/n=1$, the strictly increasing sequence $\{\hat{m}_t\}$ in (9.7.6) might not be unbounded but converge to some constant $\hat{m}_\infty$. According to (9.7.4) and (9.7.5), the marginal rate of substitution will then converge to $n/z$, which by assumption is now equal to $\theta_{\text{aut}}$, the marginal rate of substitution in autarky. Thus, real balances must be zero in the limit, which contradicts the existence of a strictly increasing sequence of positive real balances in (9.7.6).

To show sufficiency, we prove the existence of a unique equilibrium with constant per capita real money balances when $\theta_{\text{aut}}z<n$. Substitute our candidate equilibrium, $\hat{m}_t=\hat{m}_{t+1}\equiv\hat{m}$, into (9.7.4) and (9.7.5), which yields two equilibrium conditions,

$$\theta(y_1-\hat{m},y_2+n\hat{m})=\frac{n}{z}>\theta_{\text{aut}}.$$

The inequality part is satisfied under the parameter restriction of the proposition, and we only have to show the existence of $\hat{m}\in[0,y_1]$ that satisfies the equality part. But the existence (and uniqueness) of such a $\hat{m}$ is trivial. Note that the marginal rate of substitution on the left side of the equality is equal to $\theta_{\text{aut}}$ when $\hat{m}=0$. Next, our assumptions on preferences imply that the marginal rate of substitution is strictly increasing in $\hat{m}$, and approaches infinity when $\hat{m}$ approaches $y_1$. $\blacksquare$

The stationary monetary equilibrium in the proof will be referred to as the $\hat{m}$ equilibrium. In general, there are other nonstationary monetary equilibria when the parameter condition of the proposition is satisfied. For example, in the case of logarithmic preferences and a constant population, recall the continuum of equilibria indexed by the scalar $c>0$ in expression (9.4.8). But here we choose to focus solely on the stationary $\hat{m}$ equilibrium and its welfare implications. The $\hat{m}$ equilibrium will be compared to other feasible allocations using the Pareto criterion. Evidently, an allocation $C=\{c_1^0;(c_t^t,c_{t+1}^t),t\geq1\}$ is feasible if

$$N_tc_t^t+N_{t-1}c_t^{t-1}\leq N_ty_1+N_{t-1}y_2,\quad \forall t\geq1,$$

or, equivalently,

$$nc_t^t+c_t^{t-1}\leq ny_1+y_2,\quad \forall t\geq1. \tag{9.7.7}$$

The definition of Pareto optimality is:

DEFINITION: A feasible allocation $C$ is Pareto optimal if there is no other feasible allocation $\tilde{C}$ such that

$$\tilde{c}_1^0\geq c_1^0,$$
$$u(\tilde{c}_t^t,\tilde{c}_{t+1}^t)\geq u(c_t^t,c_{t+1}^t),\quad \forall t\geq1,$$

and at least one of these weak inequalities holds with strict inequality.

We first examine under what circumstances the nonmonetary equilibrium (autarky) is Pareto optimal.

PROPOSITION: $\theta_{\text{aut}}\geq n$ is necessary and sufficient for the optimality of the nonmonetary equilibrium (autarky).

PROOF: To establish sufficiency, suppose to the contrary that there exists another feasible allocation $\tilde{C}$ that is Pareto superior to autarky and $\theta_{\text{aut}}\geq n$. Without loss of generality, assume that the allocation $\tilde{C}$ satisfies (9.7.7) with equality. (Given an allocation that is Pareto superior to autarky but that does not satisfy (9.7.7), one can easily construct another allocation that is Pareto superior to the given allocation, and hence to autarky.) Let period $t$ be the first period when this alternative allocation $\tilde{C}$ differs from the autarkic allocation. The requirement that the old generation in this period is not made worse off, $\tilde{c}_t^{t-1}\geq y_2$, implies that the first perturbation from the autarkic allocation must be $\tilde{c}_t^t<y_1$, with the subsequent implication that $\tilde{c}_{t+1}^t>y_2$. It follows that the consumption of young agents at time $t+1$ must also fall below $y_1$, and we define

$$\epsilon_{t+1}\equiv y_1-\tilde{c}_{t+1}^{t+1}>0. \tag{9.7.8}$$

Now, given $\tilde{c}_{t+1}^{t+1}$, we compute the smallest number $c_{t+2}^{t+1}$ that satisfies

$$u(\tilde{c}_{t+1}^{t+1},c_{t+2}^{t+1})\geq u(y_1,y_2).$$

Let $\bar{c}_{t+2}^{t+1}$ be the solution to this problem. Since the allocation $\tilde{C}$ is Pareto superior to autarky, we have $\tilde{c}_{t+2}^{t+1}\geq\bar{c}_{t+2}^{t+1}$. Before using this inequality, though, we want to derive a convenient expression for $\bar{c}_{t+2}^{t+1}$.

Consider the indifference curve of $u(c_1,c_2)$ that yields a fixed utility equal to $u(y_1,y_2)$. In general, along an indifference curve, $c_2=h(c_1)$, where $h'=-u_1/u_2=-\theta$ and $h''>0$. Therefore, applying the intermediate value theorem to $h$, we have

$$h(c_1)=h(y_1)+(y_1-c_1)[-h'(y_1)+f(y_1-c_1)], \tag{9.7.9}$$

where the function $f$ is strictly increasing and $f(0)=0$.

Now, since $(\tilde{c}_{t+1}^{t+1},\bar{c}_{t+2}^{t+1})$ and $(y_1,y_2)$ are on the same indifference curve, we can use (9.7.8) and (9.7.9) to write

$$\bar{c}_{t+2}^{t+1}=y_2+\epsilon_{t+1}[\theta_{\text{aut}}+f(\epsilon_{t+1})],$$

and after invoking $\tilde{c}_{t+2}^{t+1}\geq\bar{c}_{t+2}^{t+1}$, we have

$$\tilde{c}_{t+2}^{t+1}-y_2\geq\epsilon_{t+1}[\theta_{\text{aut}}+f(\epsilon_{t+1})]. \tag{9.7.10}$$

Since $\tilde{C}$ satisfies (9.7.7) at equality, we also have

$$\epsilon_{t+2}\equiv y_1-\tilde{c}_{t+2}^{t+2}=\frac{\tilde{c}_{t+2}^{t+1}-y_2}{n}. \tag{9.7.11}$$

Substitution of (9.7.10) into (9.7.11) yields

$$\begin{aligned}\epsilon_{t+2}&\geq\epsilon_{t+1}\frac{\theta_{\text{aut}}+f(\epsilon_{t+1})}{n}\\&>\epsilon_{t+1},\end{aligned} \tag{9.7.12}$$

where the strict inequality follows from $\theta_{\text{aut}}\geq n$ and $f(\epsilon_{t+1})>0$ (implied by $\epsilon_{t+1}>0$). Continuing these computations of successive values of $\epsilon_{t+k}$ yields

$$\epsilon_{t+k}\geq\epsilon_{t+1}\prod_{j=1}^{k-1}\frac{\theta_{\text{aut}}+f(\epsilon_{t+j})}{n}>\epsilon_{t+1}\left[\frac{\theta_{\text{aut}}+f(\epsilon_{t+1})}{n}\right]^{k-1},\quad\text{for }k>2,$$

where the strict inequality follows from the fact that $\{\epsilon_{t+j}\}$ is a strictly increasing sequence. Thus, the $\epsilon$ sequence is bounded below by a strictly increasing exponential and hence is unbounded. But such an unbounded sequence violates feasibility because $\epsilon$ cannot exceed the endowment $y_1$ of a young agent. It follows that we can rule out the existence of a Pareto superior allocation $\tilde{C}$, and conclude that $\theta_{\text{aut}}\geq n$ is a sufficient condition for the optimality of autarky.

To establish necessity, we prove the existence of an alternative feasible allocation $\hat{C}$ that is Pareto superior to autarky when $\theta_{\text{aut}}<n$. First, pick an $\epsilon>0$ sufficiently small so that

$$\theta_{\text{aut}}+f(\epsilon)\leq n, \tag{9.7.13}$$

where $f$ is defined implicitly by equation (9.7.9). Second, set $\hat{c}_t^t=y_1-\epsilon\equiv\hat{c}_1$, and

$$\hat{c}_{t+1}^t=y_2+\epsilon[\theta_{\text{aut}}+f(\epsilon)]\equiv\hat{c}_2,\quad \forall t\geq1. \tag{9.7.14}$$

That is, we have constructed a consumption bundle $(\hat{c}_1,\hat{c}_2)$ that lies on the same indifference curve as $(y_1,y_2)$, and from (9.7.13) and (9.7.14), we have

$$\hat{c}_2\leq y_2+n\epsilon,$$

which ensures that the condition for feasibility (9.7.7) is satisfied for $t\geq2$. By setting $\hat{c}_1^0=y_2+n\epsilon$, feasibility is also satisfied in period 1 and the initial old generation is then strictly better off under the alternative allocation $\hat{C}$. $\blacksquare$

With a constant nominal money supply, $z=1$, the two propositions show that a monetary equilibrium exists if and only if the nonmonetary equilibrium is suboptimal. In that case, the following proposition establishes that the stationary $\hat{m}$ equilibrium is optimal.

PROPOSITION: Given $\theta_{\text{aut}}z<n$, then $z\leq1$ is necessary and sufficient for the optimality of the stationary monetary equilibrium $\hat{m}$.

PROOF: The class of feasible stationary allocations with $(c_t^t,c_{t+1}^t)=(c_1,c_2)$ for all $t\geq1$, is given by

$$c_1+\frac{c_2}{n}\leq y_1+\frac{y_2}{n}, \tag{9.7.15}$$

i.e., the condition for feasibility in (9.7.7). It follows that the $\hat{m}$ equilibrium satisfies (9.7.15) at equality, and we denote the associated consumption allocation of an agent born at time $t\geq1$ by $(\hat{c}_1,\hat{c}_2)$. It is also the case that $(\hat{c}_1,\hat{c}_2)$ maximizes an agent's utility subject to budget constraints (9.7.1) and (9.7.2). The consolidation of these two constraints yields

$$c_1+\frac{z}{n}c_2\leq y_1+\frac{z}{n}y_2+\frac{z}{n}\frac{(z-1)}{N_t}\frac{M_t}{p_{t+1}}, \tag{9.7.16}$$

where we have used the stationary rate or return in (9.7.5), $p_t/p_{t+1}=n/z$. After also invoking $zM_t=M_{t+1}$, $n=N_{t+1}/N_t$, and the equilibrium condition $M_{t+1}/(p_{t+1}N_{t+1})=\hat{m}$, expression (9.7.16) simplifies to

$$c_1+\frac{z}{n}c_2\leq y_1+\frac{z}{n}y_2+(z-1)\hat{m}. \tag{9.7.17}$$

To prove the statement about necessity, Figure 9.7.1 depicts the two curves (9.7.15) and (9.7.17) when condition $z\leq1$ fails to hold, i.e., we assume that $z>1$. The point that maximizes utility subject to (9.7.15) is denoted $(\bar{c}_1,\bar{c}_2)$. Transitivity of preferences and the fact that the slope of budget line (9.7.17) is flatter than that of (9.7.15) imply that $(\hat{c}_1,\hat{c}_2)$ lies southeast of $(\bar{c}_1,\bar{c}_2)$. By revealed preference, then, $(\bar{c}_1,\bar{c}_2)$ is preferred to $(\hat{c}_1,\hat{c}_2)$ and all generations born in period $t\geq1$ are better off under the allocation $\bar{C}$. The initial old generation can also be made better off under this alternative allocation since it is feasible to strictly increase their consumption,

$$\bar{c}_1^0=y_2+n(y_1-\bar{c}_1^1)>y_2+n(y_1-\hat{c}_1^1)=\hat{c}_1^0.$$

Thus, we have established that $z\leq1$ is necessary for the optimality of the stationary monetary equilibrium $\hat{m}$.

To prove sufficiency, note that (9.7.4), (9.7.5) and $z\leq1$ imply that

$$\theta(\hat{c}_1,\hat{c}_2)=\frac{n}{z}\geq n.$$

We can then construct an argument that is analogous to the sufficiency part of the proof to the preceding proposition. $\blacksquare$

As pointed out by Wallace (1980), the proposition implies no connection between the path of the price level in an $\hat{m}$ equilibrium and the optimality of that equilibrium. Thus, there may be an optimal monetary equilibrium with positive inflation, for example, if $\theta_{\text{aut}}<n<z\leq1$; and there may be a nonoptimal monetary equilibrium with a constant price level, for example, if $z=n>1>\theta_{\text{aut}}$. What counts is the nominal quantity of fiat money. The proposition suggests that the quantity of money should not be increased. In particular, if $z\leq1$, then an optimal $\hat{m}$ equilibrium exists whenever the nonmonetary equilibrium is nonoptimal.

![Figure 9.7.1](../images/chapter9/fig9-7-1-feasibility-budget-line.png)

*Figure 9.7.1: The feasibility line (9.7.15) and the budget line (9.7.17) when $z>1$. The consumption allocation in the monetary equilibrium is $(\hat{c}_1,\hat{c}_2)$, and the point that maximizes utility subject to the feasibility line is denoted $(\bar{c}_1,\bar{c}_2)$.*

#### 9.7.1. Balasko-Shell criterion for optimality

For the case of constant population, Balasko and Shell (1980) have established a convenient general criterion for testing whether allocations are optimal.[9] Balasko and Shell permit diversity among agents in terms of endowments $[w_t^{th},w_{t+1}^{th}]$ and utility functions $u^{th}(c_t^{th},c_{t+1}^{th})$, where $w_s^{th}$ is the time $s$ endowment of an agent named $h$ who is born at $t$ and $c_s^{th}$ is the time $s$ consumption of agent named $h$ born at $t$. Balasko and Shell assume fixed populations of types $h$ over time. They impose several kinds of technical conditions that serve to rule out possible pathologies. The two main ones are these. First, they assume that indifference curves have neither flat parts nor kinks, and they also rule out indifference curves with flat parts or kinks as limits of sequences of indifference curves for given $h$ as $t\rightarrow\infty$. Second, they assume that the aggregate endowments $\sum_h(w_t^{th}+w_t^{t-1,h})$ are uniformly bounded from above and that there exists an $\epsilon>0$ such that $w_t^{sh}>\epsilon$ for all $s,h$, and for $t\in\{s,s+1\}$. They consider consumption allocations uniformly bounded away from the axes.

> **[Note 9]**　Balasko and Shell credit David Cass (1971) with having authored a version of their criterion.
