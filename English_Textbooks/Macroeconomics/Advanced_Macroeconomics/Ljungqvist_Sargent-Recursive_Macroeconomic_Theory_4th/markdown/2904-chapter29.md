---
title: "Chapter 29 Equilibrium Search, Matching, and Lotteries"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1287–1294"
printed_pages: "1248–1255"
transcribed: "2026-12-24"
---

### 29.8. Kiyotaki-Wright search model of money

We now explore a discrete-time version of Kiyotaki and Wright's (1993) search model of money.[10] Let us first study their environment without money. The economy is populated by a continuum of infinitely lived agents, with total population normalized to unity. There is also a number of differentiated commodities, which are indivisible and come in units of size one. Agents have idiosyncratic tastes over these consumption goods as captured by a parameter $x \in (0,1)$. In particular, $x$ equals the proportion of commodities that can be consumed by any given agent, and $x$ also equals the proportion of agents that can consume any given commodity. If a commodity can be consumed by an agent, then we say that it is one of his consumption goods. An agent derives utility $U > 0$ from consuming one of his consumption goods, while the goods that he cannot consume yield zero utility.

Initially, let each agent be endowed with one good, and let these goods be randomly drawn from the set of all commodities. Goods are costlessly storable, but each agent can store at most one good at a time. The only input in the production of goods is the agents' own prior consumption. After consuming one of his consumption goods, an agent produces next period a new good drawn randomly from the set of all commodities. We assume that agents can consume neither their own output nor their initial endowment, so for consumption and production to take place there must be exchange.

In each period, an agent meets one other agent with probability $\theta \in (0,1]$; he meets no other agent with probability $1-\theta$. Two agents who meet trade if there is a mutually agreeable transaction. Any transaction must be quid pro quo because private credit arrangements are ruled out by the assumptions of a random matching technology and a continuum of agents. We also assume that there is a transaction cost $\epsilon \in (0,U)$ in terms of disutility, which is incurred whenever accepting a commodity in trade. Thus, a trader who is indifferent between holding two goods will never trade one for the other.

Agents choose trading strategies in order to maximize their expected discounted utility from consumption net of transaction costs, taking as given the strategies of other traders. Following Kiyotaki and Wright (1993), we restrict our attention to symmetric Nash equilibria, where all agents follow the same strategies and all goods are treated the same, and to steady states, where strategies and aggregate variables are constant over time.

In a symmetric equilibrium, an agent will trade only if he is offered a commodity that belongs to his set of consumption goods, and then consumes it immediately. Accepting a commodity that is not one's consumption good would only give rise to a transaction cost $\epsilon$ without affecting expected future trading opportunities. This statement is true because no commodities are treated as special in a symmetric equilibrium, and therefore the probability of a commodity being accepted by the next agent one meets is independent of the type of commodity one has.[11] It follows that $x$ is the probability that a trader located at random is willing to accept any given commodity, and $x^2$ becomes the probability that two traders consummate a barter in a situation of “double coincidence of wants.”

At the beginning of a period before the realization of the matching process, the value of an agent's optimization problem becomes

$$V_c^n = \theta x^2 (U - \epsilon) + \beta V_c^n,$$

where $\beta \in (0,1)$ is the discount factor. The superscript and subscript of $V_c^n$ denote a nonmonetary equilibrium and a commodity trader, respectively, to set the stage for our next exploration of the role for money in this economy. How will fiat money affect welfare? Keep the benchmark of a barter economy in mind,

$$V_c^n = \frac{\theta x^2 (U - \epsilon)}{1 - \beta}. \tag{29.8.1}$$

#### 29.8.1. Monetary equilibria

At the beginning of time, suppose a fraction $\bar M \in [0,1)$ of all agents are each offered one unit of fiat money. The money is indivisible, and an agent can store at most one unit of money or one commodity at a time. That is, fiat money will enter into circulation only if some agents accept money and discard their endowment of goods. These decisions must be based solely on agents' beliefs about other traders' willingness to accept money in future transactions, because fiat money is by definition unbacked and intrinsically worthless. To determine whether or not fiat money will initially be accepted, we will therefore first have to characterize monetary equilibria.[12]

Fiat money adds two state variables in a symmetric steady state: the probability that a commodity trader accepts money, $\Pi \in [0,1]$, and the amount of money circulating, $M \in [0,\bar M]$, which is also the fraction of all agents carrying money. An equilibrium pair $(\Pi, M)$ must be such that an individual's choice of probability of accepting money when being a commodity trader, $\pi$, coincides with the economy-wide $\Pi$, and the amount of money $M$ is consistent with the decisions of those agents who are initially free to replace their commodity endowment with fiat money.

In a monetary equilibrium, agents can be divided into two types of traders. An agent brings either a commodity or a unit of fiat money to the trading process; that is, he is either a commodity trader or a money trader. At the beginning of a period, the values associated with being a commodity trader and a money trader are denoted $V_c$ and $V_m$, respectively. The Bellman equations can be written

$$V_c = \theta(1-M)x^2(U-\epsilon+\beta V_c) + \theta M x \max_{\pi}\left[\pi\beta V_m + (1-\pi)\beta V_c\right]$$

$$+ \left[1 - \theta(1-M)x^2 - \theta M x\right]\beta V_c, \tag{29.8.2}$$

$$V_m = \theta(1-M)x\Pi(U-\epsilon+\beta V_c) + \left[1-\theta(1-M)x\Pi\right]\beta V_m. \tag{29.8.3}$$

The value of being a commodity trader in equation (29.8.2) equals the sum of three terms. The first term is the probability of the agent meeting other commodity traders, $\theta(1-M)$, times the probability that both want to trade, $x^2$, times the value of trading, consuming, and returning as a commodity trader next period, $U-\epsilon+\beta V_c$. The second term is the probability of the agent meeting money traders, $\theta M$, times the probability that a money trader wants to trade, $x$, times the value of accepting money with probability $\pi$, $\pi\beta V_m+(1-\pi)\beta V_c$, where $\pi$ is chosen optimally. The third term captures the complement to the two previous events when the agent stores his commodity to the next period with a continuation value of $\beta V_c$. According to equation (29.8.3), the value of being a money trader equals the sum of two terms. The first term is the probability of the agent meeting a commodity trader, $\theta(1-M)$, times the probability of both wanting to trade, $x\Pi$, times the value of trading, consuming, and becoming a commodity trader next period, $U-\epsilon+\beta V_c$. The second term is the probability of the described event not occurring times the value of keeping the unit of fiat money to the next period, $\beta V_m$.

The optimal choice of $\pi$ depends solely on $\Pi$. First, note that if $\Pi < x$ then equations (29.8.2) and (29.8.3) imply that $V_m < V_c$, so the individual's best response is $\pi = 0$. That is, if money is being accepted with a lower probability than a barter offer, then it is harder to trade using money than barter, so agents would never like to exchange a commodity for money. Second, if $\Pi > x$, then equations (29.8.2) and (29.8.3) imply that $V_m > V_c$, so the individual's best response is $\pi = 1$. If money is being accepted with a greater probability than a barter offer, then it is easier to trade using money than barter, and agents would always like to exchange a commodity for money whenever possible. Finally, if $\Pi = x$, then equations (29.8.2) and (29.8.3) imply that $V_m = V_c$, so $\pi$ can be anything in $[0,1]$. If monetary exchange and barter are equally easy, then traders are indifferent between carrying commodities and fiat money, and they could accept money with any probability. Based on these results, the individual's best-response correspondence is as shown in Figure 29.8.1, and there are exactly three values consistent with $\Pi = \pi$: $\Pi = 0$, $\Pi = 1$, and $\Pi = x$.

![Figure 29.8.1](../images/chapter29/fig29-8-1-best-response-correspondence.png)

*Figure 29.8.1: The best-response correspondence.*

We can now answer our first question, namely, how many of the agents who are initially free to exchange their commodity endowment for fiat money will choose to do so? The answer is implicit in our discussion of the best-response correspondence. Thus, we have the following three types of symmetric equilibria:

1. A nonmonetary equilibrium with $\Pi = 0$ and $M = 0$, which is identical to the barter outcome in the previous section: Agents expect that money will be valueless, so they never accept it, and this expectation is self-fulfilling. All agents become commodity traders associated with a value of $V_c^n$, as given by equation (29.8.1).

2. A pure monetary equilibrium with $\Pi = 1$ and $M = \bar M$: Agents expect that money will be universally acceptable. From our previous discussion we know that agents will then prefer to bring money rather than commodities to the trading process. It is therefore a dominant strategy to accept money whenever possible; that is, expectation is self-fulfilling. Another implication is that the fraction $\bar M$ of agents who are initially free to exchange their commodity endowment for fiat money will also do so. Let $V_c^p$ and $V_m^p$ denote the values associated with being a commodity trader and a money trader, respectively, in a pure monetary equilibrium.

3. A mixed monetary equilibrium with $\Pi = x$ and $M \in [0,\bar M]$: Traders are indifferent between accepting and rejecting money as long as future trading partners take it with probability $\Pi = x$, so partial acceptability with agents setting $\pi = x$ can also be self-fulfilling. However, a mixed monetary equilibrium has no longer a unique mapping to the amount of circulating money $M$. Suppose the initial choices between commodity endowment and fiat money are separate from agents' decisions on trading strategies. It follows that any amount of money between $[0,\bar M]$ can constitute a mixed monetary equilibrium because of the indifference between a commodity endowment and a unit of fiat money. Of course, the allocation in a mixed monetary equilibrium with $M = 0$ is identical to the one in a nonmonetary equilibrium. Let $V_c^i(M)$ and $V_m^i(M)$ denote the values associated with being a commodity trader and a money trader, respectively, in a mixed monetary equilibrium with an amount of money equal to $M \in [0,\bar M]$.

#### 29.8.2. Welfare

To compare welfare across different equilibria, we set $\pi = \Pi$ in equations (29.8.2) and (29.8.3) and solve for the reduced-form expressions

$$V_c = \frac{\psi}{1-\beta}\left\{(1-\beta)x + \beta\theta x\Pi\left[M\Pi + (1-M)x\right]\right\}, \tag{29.8.4}$$

$$V_m = \frac{\psi}{1-\beta}\left\{(1-\beta)\Pi + \beta\theta x\Pi\left[M\Pi + (1-M)x\right]\right\}, \tag{29.8.5}$$

where $\psi = [\theta(1-M)x(U-\epsilon)]/[1-\beta(1-\theta x\Pi)] > 0$. The value $V_m$ is greater than or equal to $V_c$ in a monetary equilibrium, since a necessary condition is that monetary exchange is at least as easy as barter ($\Pi \geq x$),

$$V_m = V_c + \psi(\Pi - x).$$

After setting $\Pi = x$ in equations (29.8.4) and (29.8.5), we see that a mixed monetary equilibrium with $M > 0$ gives rise to a strictly lower welfare as compared to the barter outcome in equation (29.8.1),

$$V_c^i(M) = V_m^i(M) = (1-M)V_c^n.$$

Even though some agents are initially willing to switch their commodity endowment for fiat money, it is detrimental for the economy as a whole. Since money is accepted with the same probability as commodities, money does not ameliorate the problem of “double coincidence of wants” but only diverts real resources from the economy.[13] In fact, as noted by Kiyotaki and Wright (1990), the mixed monetary equilibrium is isomorphic to the nonmonetary equilibrium of another economy where the probability of meeting an agent is reduced from $\theta$ to $\theta(1-M)$.

In a pure monetary equilibrium ($\Pi = 1$), the value of being a money trader is strictly greater than the value of being a commodity trader. A natural welfare criterion is the *ex ante* expected utility before the quantity $\bar M$ of fiat money is randomly distributed,

$$W = \bar M V_m^p + (1-\bar M)V_c^p$$

$$= \frac{\theta(1-\bar M)x(U-\epsilon)}{1-\beta}\left[\bar M + (1-\bar M)x\right]. \tag{29.8.6}$$

The first and second derivatives of equation (29.8.6) are

$$\frac{\partial W}{\partial \bar M} = \frac{\theta x(U-\epsilon)}{1-\beta}\left\{1 - 2\left[\bar M + (1-\bar M)x\right]\right\}, \tag{29.8.7}$$

$$\frac{\partial^2 W}{\partial \bar M^2} = -2\,\frac{\theta x(U-\epsilon)}{1-\beta}(1-x) < 0. \tag{29.8.8}$$

Since the second derivative is negative, fiat money can only have a welfare-enhancing role if the first derivative is positive when evaluated at $\bar M = 0$.

Thus, according to equation (29.8.7), money can (cannot) increase welfare if $x < .5$ ($x \geq .5$). Intuitively speaking, when $x \geq .5$, each agent is willing to consume (and therefore accept) at least half of all commodities, so barter is not very difficult. The introduction of money would here only reduce welfare by diverting real resources from the economy. When $x < .5$, barter is sufficiently difficult so that the introduction of some fiat money improves welfare. The optimum quantity of money is then found by setting equation (29.8.7) equal to zero, $\bar M^\star = (1-2x)/(2-2x)$. That is, $\bar M^\star$ varies negatively with $x$, and the optimum quantity of money increases when $x$ shrinks and the problem of “double coincidence of wants” becomes more difficult. In particular, $\bar M^\star$ converges to .5 when $x$ goes to zero.

> **[Note 10]**　Our main simplification is that the time to produce is deterministic rather than stochastic. We also alter the way money is introduced into the model.

> **[Note 11]**　Kiyotaki and Wright (1989) analyze commodity money in a related model with nonsymmetric equilibria, where some goods become media of exchange.

> **[Note 12]**　If money is valued in an equilibrium, the relative price of goods and money is trivially equal to 1, since both objects are indivisible and each agent can carry at most one unit of the objects. Shi (1995) and Trejos and Wright (1995) endogenize the price level by relaxing the assumption that goods are indivisible.

> **[Note 13]**　This welfare result differs from that of Kiyotaki and Wright (1993), who assume that a fraction $\bar M$ of all agents are initially endowed with fiat money without any choice. It follows that those agents endowed with money are certainly better off in a mixed monetary equilibrium as compared to the barter outcome, while the other agents are indifferent. The latter agents are indifferent because the existence of the former agents has the same crowding-out effect on their consumption arrival rate in both types of equilibria. Our welfare results reported here are instead in line with Kiyotaki and Wright's (1990) original working paper based on a slightly different environment where agents can at any time dispose of their fiat money and engage in production.
