---
title: "Chapter 31 Foundations of Aggregate Labor Supply"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1367–1382"
printed_pages: "1328–1343"
transcribed: "2026-12-24"
---

### 31.4. Earnings-experience profiles

The equivalence of outcomes across models of employment lotteries and time averaging breaks down when human capital can be accumulated. A human capital accumulation technology typically makes career choice in effect induce another indivisibility that will be handled differently by our two types of models. While an agent in a time averaging model will contemplate when to terminate a career during which earnings have increased because of work experience or investments in human capital, the ‘invisible hand’ in a complete-market economy with employment lotteries will preside over a dual labor market in which some agents specialize in work and others in leisure. Here we adopt a specification of earnings-experience profiles of Ljungqvist and Sargent (2012).[6] An agent with past employment spells totaling $h_t=\int_{0}^{t} n_s\,ds$ has the opportunity to earn

$$w_t = W h_t^{\phi}, \qquad W>0,\;\; \phi\in[0,1]. \tag{31.4.1}$$

> **[Note 6]**　We defer an analysis of a Ben-Porath’s (1967) human capital technology to section 31.6.

#### 31.4.1. Time averaging

Under the assumption of no discounting, an agent is indifferent about the timing of his labor supply, so we are free to assume that the agent frontloads work at the beginning of life. The present value of labor income for someone who works a fraction $T$ of his lifetime is

$$\int_{0}^{T} W t^{\phi}\,dt = \frac{W T^{\phi+1}}{\phi+1}. \tag{31.4.2}$$

As before, since the subjective discount rate equals the market interest rate, an agent chooses a constant consumption stream $\bar{c}$. Hence, an agent’s optimization problem becomes

$$\max_{\bar{c},T}\left\{\log(\bar{c})-BT\right\} \tag{31.4.3}$$

subject to

$$\bar{c} \leq \frac{W T^{\phi+1}}{\phi+1}, \tag{31.4.4}$$

$$\bar{c} \geq 0,\;\; T\in[0,1].$$

We substitute budget constraint (31.4.4) into the objective function of (31.4.3), and compute a first-order condition with respect to career length at an interior solution,

$$T = \frac{\phi+1}{B}; \tag{31.4.5}$$

where the implicit parameter restriction for an interior solution is that $B \geq \phi+1$.

Because preferences are consistent with balanced growth, the optimal career length (31.4.5) does not depend on the earnings level parameter $W$. But evidently, career length does increase with the elasticity parameter $\phi$. The more elastic the earnings profile is to accumulated working time, the longer is an agent’s career.

#### 31.4.2. Employment lotteries

We make three modifications to the planner problem in section 31.2.2. Besides our two specializations of zero discounting and that the instantaneous utility function over consumption is logarithmic, there are now agent-specific wage rates $w_{jt}$ with each agent’s earnings increasing in his past experience as given by (31.4.1).

Because an agent’s earnings increase with his experience, it follows immediately that an optimal employment allocation has a fraction $\psi$ of agents to work always ($n_{jt}=1$ for all $t\in[0,1]$ for these unlucky people) and a fraction $1-\psi$ always to enjoy leisure ($n_{jt}=0$ for all $t\in[0,1]$ for these lucky ones). Hence, the indeterminacy in lottery designs is now gone. An agent who works throughout his lifetime generates present-value labor income equal to $W/(\phi+1)$, as defined in (31.4.2).

As before, the planner chooses constant consumption $\bar{c}$ across agents and across time. The planner’s problem becomes

$$\max_{\bar{c},\psi}\left\{\log(\bar{c})-B\psi\right\} \tag{31.4.6}$$

subject to

$$\bar{c} \leq \psi\frac{W}{\phi+1}, \tag{31.4.7}$$

$$\bar{c} \geq 0,\;\; \psi\in[0,1].$$

We substitute budget constraint (31.4.7) into the objective function of (31.4.6), and compute a first-order condition with respect to the fraction of the population sent to work at an interior solution,

$$\psi = \frac{1}{B}. \tag{31.4.8}$$

We conclude that agents in a complete-market economy with employment lotteries on average work less than agents who are left alone to ‘time average’ in an incomplete-market economy, as characterized by (31.4.5). The latter agents confront a difficult choice between enjoying leisure and earning additional labor income at the peak of their lifetime earnings potential. This choice is not faced by agents who follow the instructions of the planner who uses lotteries to convexify the indivisibility brought by careers. Of course, in the special ($\phi=0$) case when work experience does not affect earnings, the aggregate labor supplies as well as the expected lifetime utilities are exactly the same across the two economies, as asserted in the equivalence result of section 31.2.

#### 31.4.3. Prescott tax and transfer scheme

It is instructive to revisit Prescott’s tax analysis in section 31.3.1 for the present environment with earnings-experience profiles. We invite the readers to verify that the equilibrium career length in the time averaging economy is then

$$T^{*} = \frac{(1-\tau)(\phi+1)}{B}, \tag{31.4.9}$$

and the employment-population ratio in the employment lotteries economy is

$$\psi^{*} = \frac{1-\tau}{B}. \tag{31.4.10}$$

While the labor supplies in (31.4.9) and (31.4.10) differ, we note that the elasticity of the supply with respect to the net-of-tax rate $(1-\tau)$ is the same and equal to one. This equality is another reflection of broad similarities that typically prevail across incomplete-market and complete-market economies with indivisible labor. We shall encounter another example in section 31.8 when we compare the aggregate labor supply in a Bewley incomplete markets economy with its complete-market counterpart.

#### 31.4.4. No discounting now matters

Recall that under a flat earnings-experience profile ($\phi=0$) in section 31.2.1, an agent is indifferent about the multitude of labor supply paths that yield the same present-value of labor income in budget constraint (31.2.9). The reason is that two alternative labor supply paths with the same present-value of labor income imply the same lifetime disutility of work when $\rho=r$. Note that for strictly positive discounting, $\rho=r>0$, a labor supply path that is tilted toward the future means that an agent will have to work for a longer period of time to generate the same present-value of labor income as compared to a labor supply path that is tilted toward the present. But that is acceptable to the agent since future disutilities of work are discounted at the same rate as labor earnings when the subjective discount rate is equal to the market discount rate.

But if there is an upward-sloping earnings-experience profile ($\phi>0$), an agent is no longer indifferent to the described variation in career length associated with the timing of lifetime labor supply. In particular, when $\rho=r>0$, an agent strictly prefers to shift his labor supply to the end of life because at a given lifetime disutility of work, working later in life would mean spending more total time working. That would push the worker further up the experience-earnings profile and thereby increase the present value of lifetime earnings.

Features not present in our model would attenuate such a desire to postpone labor supply to the end of life, e.g., borrowing constraints that force an agent to finance consumption with current labor earnings, incomplete insurance markets that compel an agent to resolve career uncertainties earlier, and forecast declines in dexterity with advances in age.

### 31.5. Intensive margin

Prescott et al. (2009) extend the analysis of Ljungqvist and Sargent (2007) in section 31.2 by introducing an intensive margin in labor supply, i.e., $n_t\in[0,1]$ is now a continuous rather than a discrete choice variable. However, to retain the central force of indivisible labor, they postulate a nonlinear mapping from $n_t$ to effective labor services, in particular, an increasing mapping that is first convex and then concave. For expositional simplicity, we let the effective labor services associated with $n_t$ be $(n_t-\underline{n})$ where $\underline{n}\in(0,1)$. As noted by Prescott et al. (2009) such a mapping can reflect costs associated with getting set up in a job, learning about coworkers, and so on.

The preferences are the same as those of Ljungqvist and Sargent (2007) in (31.2.1) but now with no discounting, $\rho=r=0$. Under the present assumption that $n_t$ is a continuous choice variable, we need to make additional assumptions about the function $v(\cdot)$. The instantaneous disutility function over work, $v(n)$, is strictly increasing, strictly convex, and twice continuously differentiable.

#### 31.5.1. Employment lotteries

We begin by solving a complete-market economy with employment lotteries in a static model. To compute an equilibrium allocation, we posit that a planner chooses consumption and employment $c_j\geq 0$, $n_j\in[0,1]$ for a continuum of agents $j\in[0,1]$ to maximize

$$\int_{0}^{1}\left[u(c_j)-v(n_j)\right]dj \tag{31.5.1}$$

subject to

$$\int_{0}^{1} c_j\,dj \leq w\int_{0}^{1}\left[n_j-\underline{n}\right]dj. \tag{31.5.2}$$

Strict concavity of $u(c)$ makes it optimal to assign the same consumption to each agent, $\bar{c}$. Likewise, because of strict convexity of $v(n)$, the planner asks for the same labor supply from each agent who is sent to work, $\bar{n}$. Conditional on working, the labor supply $\bar{n}>\underline{n}$ because it cannot be optimal to have agents incurring disutility of work without earning any income. For an agent $j$ who is not working, $n_j=0$.

Given this characterization of an optimal allocation, the planner’s optimization problem becomes

$$\max_{\bar{c},\bar{n},\psi}\left\{u(\bar{c})-\psi v(\bar{n})\right\} \tag{31.5.3}$$

subject to

$$\bar{c} \leq w(\bar{n}-\underline{n})\psi, \tag{31.5.4}$$

$$\bar{c} \geq 0,\;\; \bar{n}\in[0,1],\;\; \psi\in[0,1],$$

where $\psi$ is the fraction of the population that the planner sends to work, the same fraction $\psi$ is also the probability of working in the employment lottery of the decentralized market economy.

As emphasized by Prescott et al. (2009), the interesting case is the one where the solutions for $\psi$ and $\bar{n}$ are both interior. In this case, after substituting budget constraint (31.5.4) at equality into the objective function of (31.5.3), we obtain the following first-order conditions with respect to $\psi$ and $\bar{n}$, respectively,

$$u'\left(\psi w(\bar{n}-\underline{n})\right)w(\bar{n}-\underline{n}) = v(\bar{n}), \tag{31.5.5a}$$

$$u'\left(\psi w(\bar{n}-\underline{n})\right)w\psi = \psi v'(\bar{n}). \tag{31.5.5b}$$

Dividing these equations gives

$$v'(\bar{n}) = \frac{v(\bar{n})}{\bar{n}-\underline{n}}. \tag{31.5.6}$$

This condition for optimality states that the marginal cost to the planner to supply additional effective labor services should be equalized across intensive and extensive margins. The marginal disutility at the intensive margin is $v'(\bar{n})$ when employed agents are asked to increase their hours worked, while the marginal cost at the extensive margin is $v(\bar{n})/(\bar{n}-\underline{n})$, i.e., the *average* disutility per effective hour of an agent who is asked to switch from not working to working.

Note that an employed agent’s optimal labor supply $\bar{n}$ can be computed from (31.5.6) and depends on neither $\bar{c}$ nor $\psi$, except for the supposition of an interior solution for $\psi$. Given a solution for $\bar{n}$, we can then use either (31.5.5a) or (31.5.5b) to solve for $\psi$.

#### 31.5.2. Time averaging

We now turn to a time averaging economy. An agent’s problem is similar to that in section 31.2.1 but with the added intensive margin of Prescott et al. (2009) (and no discounting). An agent chooses lifetime consumption and employment $c_t\geq 0$, $n_t\in[0,1]$ for $t\in[0,1]$ to maximize

$$\int_{0}^{1}\left[u(c_t)-v(n_t)\right]dt \tag{31.5.7}$$

subject to

$$\int_{0}^{1} c_t\,dt \leq w\int_{0}^{1}\left[n_t-\underline{n}\right]dt. \tag{31.5.8}$$

It is immediate that this problem is identical to the planner’s problem in the static model of section 31.5.1, the only difference being that we now integrate across time rather than across agents. Hence, we can reformulate the agent’s optimization problem to become

$$\max_{\bar{c},\bar{n},T}\left\{u(\bar{c})-T v(\bar{n})\right\} \tag{31.5.9}$$

subject to

$$\bar{c} \leq w(\bar{n}-\underline{n})T, \tag{31.5.10}$$

$$\bar{c} \geq 0,\;\; \bar{n}\in[0,1],\;\; T\in[0,1],$$

where $T$ is the fraction of an agent’s lifetime devoted to work, i.e., his career length.

#### 31.5.3. Prescott taxation

To examine effects of taxation where there are both intensive and extensive margins, we adapt the analysis in section 31.3.1. The government budget constraint becomes

$$\tau w(\bar{n}-\underline{n})T^{*} = x. \tag{31.5.11}$$

Under the assumption that utility is logarithmic in consumption, an agent’s optimization problem becomes

$$\max_{\bar{c},\bar{n},T}\left\{\log(\bar{c})-T v(\bar{n})\right\} \tag{31.5.12}$$

subject to

$$\bar{c} \leq (1-\tau)w(\bar{n}-\underline{n})T + x, \tag{31.5.13}$$

$$\bar{c} \geq 0,\;\; \bar{n}\in[0,1],\;\; T\in[0,1].$$

Substitute budget constraint (31.5.13) into the objective function of (31.5.12), and compute the first-order conditions at interior solutions with respect to $T$ and $\bar{n}$, respectively,

$$\frac{(1-\tau)w(\bar{n}-\underline{n})}{(1-\tau)w(\bar{n}-\underline{n})T+x} - v(\bar{n}) = 0, \tag{31.5.14a}$$

$$\frac{(1-\tau)wT}{(1-\tau)w(\bar{n}-\underline{n})T+x} - T v'(\bar{n}) = 0. \tag{31.5.14b}$$

Dividing these gives

$$v'(\bar{n}) = \frac{v(\bar{n})}{\bar{n}-\underline{n}}. \tag{31.5.15}$$

This condition is the same as expression (31.5.6) when there is no taxation and hence the intensive margin is not affected by taxation. To compute the equilibrium career length, we substitute (31.5.11) into first-order condition (31.5.14a),

$$T^{*} = \frac{1-\tau}{v(\bar{n})}.$$

Along with Prescott et al. (2009), we conclude that the effects of taxation are the same as in Ljungqvist and Sargent (2007), i.e., all the adjustment of labor supply takes place along the extensive margin, and the elasticity of aggregate labor supply with respect to the net-of-tax rate $(1-\tau)$ is equal to one.

The reason that none of the adjustment takes place along the intensive margin is that any changes in labor when already working occur along an increasing marginal disutility of work, while adjustment along the extensive margin are made at a constant disutility of work by varying the fraction of one’s lifetime devoted to work. The constancy of the latter terms of trade between working and not working was the essential ingredient of the famous (or, depending on your viewpoint, infamous) high labor supply elasticity in models of employment lotteries when labor is indivisible.

Rogerson and Wallenius (2009) break the constancy of the terms of trade between working and not working by adding a life cycle earnings profile to the present framework, but in contrast to section 31.4, they take that earnings profile as exogenously given rather than having it be determined as a function of an agent’s past work experience. In the Rogerson and Wallenius setup, two results follow immediately: (a) agents choose to work when their life cycle earnings profile is highest, namely, when it exceeds an optimally chosen reservation level; and (b) labor supply $n_t$ at a point in time varies positively with the exogenous earnings level. Taxation in this augmented framework affects labor supply along both the intensive and extensive margins. While an increasing marginal disutility of work continues to frustrate adjustment along the intensive margin, there is now decreasing earnings when extending the career beyond the heights of the exogenous life cycle earnings profile, which then also frustrates adjustment along the extensive margin. The assumed curvatures of the disutility of work at the intensive margin and that of the exogenous lifecycle earnings profile determine how much adjustment occurs along the intensive and extensive margins.

### 31.6. Ben-Porath human capital

We return to the assumption that labor is strictly indivisible, $n_t\in\{0,1\}$, and add a Ben-Porath human capital accumulation technology to the framework of section 31.2. We take note of Ben-Porath’s (1967, p. 361) observation that if the technology were to exhibit exact constant returns to scale, the marginal cost of additional units of human capital would be constant until all of the agent’s current human capital is devoted to the effort of accumulating human capital and hence, the optimal rate of investment at any point in time would be either full specialization or no investment at all. Under our simplifying assumption of no depreciation of human capital, it follows that an agent would specialize and make all of his investment in human capital upfront. Acquiring human capital can be thought of as formal education before starting to work.

To represent the notion of specializing in human capital investments in a simple way, we assume that an agent has access to a technology that can instantaneously determine his human capital through the investment of $m\geq 0$ units of goods in himself, which produces a human capital level

$$h = m^{\gamma}, \qquad \gamma\in(0,1), \tag{31.6.1}$$

and there is no depreciation of human capital. It follows trivially that it will be optimal for an agent to use that technology once and for all before starting to work. Under our assumption of a perfect credit market, an agent chooses investment goods $m$ that maximize his present value labor income, in conjunction with his choice of an optimal career length $T$.

Papers by Guvenen et al. (2011) and Manuelli et al. (2012) that incorporate Ben-Porath human capital technologies in life cycle models inspire our analysis. Those papers mainly focus on tax dynamics driven, not by the force in the Prescott tax system in section 31.3.1, but instead by wedges that distort an agent’s investment in human capital. Guvenen et al. (2011) postulate progressive labor income taxation while Manuelli et al. (2012) assume that investments in human capital are not fully tax-deductible. In both cases, the central force is that the tax rate on returns to human capital is higher than the rate applied to labor earnings foregone while investing in human capital, or the rate at which goods input to human capital can be deducted from an agent’s tax liabilities.

Following Manuelli et al. (2012), we assume a flat-rate tax $\tau\in(0,1)$ on labor income and that only a fraction $\epsilon\in[0,1]$ of goods input to human capital is tax-deductible. To isolate the key force at work in Manuelli et al. (2012) as well as in Guvenen et al. (2011), we assume no lump sum transfers of tax revenues to agents. However, at the end of the section, we will show how lump sum handovers remain as potent in suppressing the aggregate labor supply.[7]

> **[Note 7]**　Given indivisible labor, Manuelli et al. (2012) disarm the potentially large effects of lump sum transfers of tax revenues by modelling social security systems with implicit tax wedges at an official retirement age, which gives rise to corner solutions in agents’ career decisions as analyzed in section 31.3.2. In Guvenen et al.’s (2011) analysis of divisible labor as well as in their exploration of indivisible labor in an earlier working paper, the sensitivity of career length to lump sum transfers does not arise because they assume an exogenous retirement age, a common assumption in much the overlapping generations literature.

#### 31.6.1. Time averaging

As mentioned, an agent will find it optimal to invest an amount $m$ in the human capital technology before starting to work. Equality between the subjective discount rate and the market interest rate implies that the agent chooses a constant consumption $\bar{c}$, and that he is indifferent to the timing of his labor supply. Moreover, because we assume no discounting so that $\rho=r=0$, the optimal career length $T$ is unique and does not depend on the timing of the agent’s labor supply. Under the postulated human capital technology (31.6.1) and described tax policy, an agent’s optimization problem becomes

$$\max_{\bar{c},m,T}\left\{\log(\bar{c})-BT\right\} \tag{31.6.2}$$

subject to

$$\bar{c} \leq (1-\tau)w m^{\gamma}T - (1-\tau\epsilon)m, \tag{31.6.3}$$

$$\bar{c} \geq 0,\;\; m\geq 0,\;\; T\in[0,1].$$

We substitute budget constraint (31.6.3) into the objective function (31.6.2), and compute first-order conditions with respect to $m$ and, at an interior solution, $T$. After some manipulations, these first-order conditions with respect to $m$ and $T$, respectively, become

$$m^{1-\gamma} = \frac{\gamma(1-\tau)w}{1-\tau\epsilon}T, \tag{31.6.4a}$$

$$T = \frac{1}{B} + \frac{1-\tau\epsilon}{1-\tau}\frac{m^{1-\gamma}}{w}. \tag{31.6.4b}$$

Substituting (31.6.4a) into (31.6.4b) yields

$$T = \frac{1}{(1-\gamma)B}, \tag{31.6.5}$$

where the implicit parameter restriction for an interior solution is $(1-\gamma)B \geq 1$.

The optimally chosen career length in (31.6.5) is invariant to taxation under our assumption that no tax revenues are handed back lump sum to agents. Any effect of taxation on the stock of human capital and hence the level of labor earnings, do not affect an agent’s willingness to work since preferences are consistent with balanced growth, i.e., income and substitution effects cancel. Given a constant career length in (31.6.5), it follows from expression (31.6.4a) that human capital investments would also be invariant to taxation if all these investments were tax-deductible, i.e., if $\epsilon=1$. But if $\epsilon<1$, we see that human capital investments decline in the tax rate $\tau$ because human capital returns are taxed at a higher rate than the rate at which the goods input to human capital is tax-deductible.

The severity of the tax distortion depends on the curvature parameter $\gamma$ of the human capital technology. For example, when human capital investments are not tax-deductible, $\epsilon=0$, we can solve for $m$ from equation (31.6.4a), and compute an agent’s human capital stock as given by (31.6.1):

$$h = \left[\gamma(1-\tau)wT\right]^{\frac{\gamma}{1-\gamma}}.$$

Thus, the elasticity of human capital, and for that matter, also labor earnings $whT$, with respect to net-of-tax rate $(1-\tau)$ is equal to $\gamma/(1-\gamma)$, which becomes arbitrarily large as $\gamma$ approaches one. A high value of $\gamma$ is associated with strong output effects of taxation because of reasons similar to those in an ‘AK model’ (output is linear in a single input, capital). The single input in our human capital technology (31.6.1) is reproducible, and exhibits weak diminishing returns when $\gamma$ is close to one. Likewise, for a standard formulation of the Ben-Porath technology, both the input of purchased goods and the input of an agent’s current human capital services are *de facto* reproducible, so similarities with an ‘AK model’ arise if the human capital technology exhibits close to constant returns to scale (combined with the standard assumption of constant returns to scale in the goods technology that employs human and physical capital).

#### 31.6.2. Employment lotteries

As in the case of an earnings-experience profile in section 31.4, the planner will optimally (and randomly) assign a fraction $\psi$ of agents to work their entire lives while a fraction $1-\psi$ will specialize in leisure. Needless to say, the planner will invest only in human capital for agents who are sent to work. Under the postulated human capital technology (31.6.1) and described tax policy, the planner’s problem becomes

$$\max_{\bar{c},m,\psi}\left\{\log(\bar{c})-B\psi\right\} \tag{31.6.6}$$

subject to

$$\bar{c} \leq (1-\tau)w m^{\gamma}\psi - (1-\tau\epsilon)m\psi, \tag{31.6.7}$$

$$\bar{c} \geq 0,\;\; m\geq 0,\;\; \psi\in[0,1].$$

We substitute budget constraint (31.6.7) into the objective function of (31.6.6), and compute first-order conditions with respect to $m$ and, at an interior solution, $\psi$. After some manipulations, these first-order conditions with respect to $m$ and $\psi$, respectively, become

$$m^{1-\gamma} = \frac{\gamma(1-\tau)w}{1-\tau\epsilon}, \tag{31.6.8a}$$

$$\psi = \frac{1}{B}. \tag{31.6.8b}$$

As in the case of an earnings-experience profile, agents in the employment lotteries economy on average work less than do agents in the time-averaging economy: compare expression (31.6.8b) to that of (31.6.5). Agents in the time-averaging economy confront a difficult choice between enjoying leisure and earning additional labor income derived from their past investment in human capital. Once again, this difficult choice is not confronted by agents in the employment lotteries economy where the planner randomly assigns a fraction $\psi$ of the population to work their entire lives, and thereby ensures an efficient use of all human capital. However, the difference in labor supply diminishes as $\gamma$ approaches zero. In the limit ($\gamma=0$) when the technology can no longer be used to augment an agent’s human capital, labor supplies are the same across the two economies and we are back to our equivalence result in section 31.2.

Given that agents who are sent to work in the employment lotteries economy work their entire lives, it is not surprising that the planner makes a larger human capital investment in each employed worker as compared to an agent’s investment decision in the time averaging economy: compare expression (31.6.8a) to that of (31.6.4a). After solving for the planner’s choice of $m$ from (31.6.8a) and substituting into human capital technology (31.6.1), the human capital stock per employed worker in the employment lotteries economy is

$$h = \left[\gamma(1-\tau)w\right]^{\frac{\gamma}{1-\gamma}}.$$

Thus, the elasticities of human capital and labor earnings $wh\psi$, with respect to net-of-tax rate $(1-\tau)$ are the same as those in the time averaging economy and equal to $\gamma/(1-\gamma)$.

#### 31.6.3. Prescott taxation

We now add Prescott’s assumption that tax revenues, net of any tax deductions on human capital investments, are returned lump sum to agents. Such handouts remain potent in suppressing the aggregate labor supply in the time averaging economy as well as in the employment lotteries economy.

In the time averaging economy, we adapt the analysis of section 31.3.1 as follows. The government budget constraint becomes

$$\tau w h^{*}T^{*} - \tau\epsilon m^{*} = x, \tag{31.6.9}$$

where $T^{*}$, $h^{*}$ and $m^{*}$ are equilibrium values of career length, human capital stock, and agents’ purchase of goods input to the human capital technology, respectively. An agent’s budget constraint is augmented to include the lump sum transfer $x$,

$$\bar{c} \leq (1-\tau)w m^{\gamma}T - (1-\tau\epsilon)m + x. \tag{31.6.10}$$

After substituting budget constraint (31.6.10) into the objective function (31.6.2), we can compute and verify that our earlier first-order condition (31.6.4a) with respect to $m$ is unchanged, i.e.,

$$m^{1-\gamma} = \frac{\gamma(1-\tau)w}{1-\tau\epsilon}T. \tag{31.6.11}$$

However, the career length $T$ is no longer invariant to taxation. Specifically, after substituting government budget constraint (31.6.9) into the agent’s first-order condition with respect to $T$, at an interior solution, the result can be rearranged to read

$$T = \frac{1-\tau}{B} + \frac{m^{1-\gamma}}{w}, \tag{31.6.12}$$

into which we substitute expression (31.6.11) to obtain

$$T^{*} = \frac{1-\tau}{\left[1-\gamma\frac{1-\tau}{1-\tau\epsilon}\right]B}. \tag{31.6.13}$$

Since $\tau\in(0,1)$ and $\epsilon\in[0,1]$, the equilibrium career length is now shorter than it was in expression (31.6.5) when tax revenues, net of any tax deductions on human capital investments, were not handed back lump sum to agents.

For example, when investments in human capital are fully tax-deductible, $\epsilon=1$, we disarm the key distortionary force that is the focus of Manuelli et al. (2012), i.e., the choice of goods input in expression (31.6.13) is no longer distorted by the differential tax treatment of investments into and returns from human capital, but Prescott’s tax distortion, arising from the lump sum handover of tax revenues to agents, is a forceful determinant of equilibrium career length (31.6.13), evaluated at $\epsilon=1$,

$$\left.T^{*}\right|_{\epsilon=1} = \frac{1-\tau}{(1-\gamma)B}. \tag{31.6.14}$$

Hence, career length is no longer invariant to taxation when the government hands over tax revenues lump sum to agents; in particular, compare expression (31.6.14) to that in (31.6.5). And once again, the elasticity of aggregate labor supply with respect to the net-of-tax rate $(1-\tau)$ is equal to one. But now labor income declines further because of depressed investments in human capital, as determined by the goods input from expression (31.6.11) that varies positively with career length.

We leave it as an exercise to readers to derive the corresponding equilibrium outcomes in the employment lotteries model, by following the same steps as above. It can be verified that the planner’s first-order condition with respect to $m$ remains the same as in expression (31.6.8a), while steps analogous to those above, where government budget constraint is substituted into the planner’s first-order condition with respect to $\psi$, yield

$$\psi^{*} = \frac{(1-\tau)w m^{\gamma} - (1-\tau\epsilon)m}{(w m^{\gamma}-m)B} < \frac{1}{B}. \tag{31.6.15}$$

The strict inequality is implied by $\tau\in(0,1)$ and $\epsilon\in[0,1]$, and hence, the equilibrium fraction of population sent to work is smaller as compared to that found in section 31.6.2, where tax revenues were not handed back lump sum to agents, as given by (31.6.8b). It is again instructive to consider the case when investments in human capital are fully tax-deductible, $\epsilon=1$,

$$\left.\psi^{*}\right|_{\epsilon=1} = \frac{1-\tau}{B}, \tag{31.6.16}$$

where the elasticity of aggregate labor supply with respect to the net-of-tax rate $(1-\tau)$ is again equal to one.
