---
title: "Chapter 21 Incentives and Insurance"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "936-962"
printed_pages: "897-923"
transcribed: "2026-12-24"
---

### 21.5. Insurance with asymmetric information

The moneylender-villager environment of section 21.3 poses a commitment problem because agents are free to choose autarky each period; but there is no information problem. We now study a contract design problem where the incentive problem comes not from a commitment problem, but instead from asymmetric information. As before, the moneylender or planner can borrow or lend outside the village at the constant risk-free gross interest rate of $\beta^{-1}$, and each household's income $y_t$ is independently and identically distributed across time and across households. However, now we assume that the planner and household can enter into an enduring and binding contract. At the beginning of time, let $v^o$ be the expected lifetime utility that the planner promises to deliver to a household. The initial promise $v^o$ could presumably not be less than $v_{\mathrm{aut}}$, since a household would not accept a contract that gives a lower utility than he could attain at time 0 by choosing autarky. We defer discussing how $v^o$ is determined until the end of the section. The other new assumption here is that households have private information about their own income, and that the planner can see neither their income nor their consumption. It follows that any transfers between the planner and a household must be based on the household's own reports about income realizations. An incentive-compatible contract makes households choose to report their incomes truthfully.

Our analysis follows the work by Thomas and Worrall (1990), who make a few additional assumptions about the preferences in expression (21.2.1): $u:(a,\infty)\to\mathbb{R}$ is twice continuously differentiable with $\sup u(c)<\infty$, $\inf u(c)=-\infty$, $\lim_{c\to a}u'(c)=\infty$. Thomas and Worrall also use the following special assumption:

**Condition A:** $-u''/u'$ is nonincreasing.

This is a sufficient condition to make the value function concave, as we will discuss. The roles of the other restrictions on preferences will also be revealed.

An efficient insurance contract solves a dynamic programming problem.[6] A planner maximizes expected discounted profits, $P(v)$, where $v$ is the household's promised utility from last period. The planner's current payment to the household, denoted $b$ (repayments from the household register as negative numbers), is a function of the state variable $v$ and the household's reported current income $y$. Let $b_s$ and $w_s$ be the payment and continuation utility awarded to the household if it reports income $\bar y_s$. The optimum value function $P(v)$ obeys the functional equation

$$P(v)=\max_{\{b_s,w_s\}}\sum_{s=1}^{S}\Pi_s[-b_s+\beta P(w_s)] \tag{21.5.1}$$

where the maximization is subject to the constraints

$$\sum_{s=1}^{S}\Pi_s[u(\bar y_s+b_s)+\beta w_s]=v \tag{21.5.2}$$

$$C_{s,k}\equiv u(\bar y_s+b_s)+\beta w_s-\left[u(\bar y_s+b_k)+\beta w_k\right]\geq 0,\ s,k\in\mathbf{S}\times\mathbf{S} \tag{21.5.3}$$

$$b_s\in[a-\bar y_s,\infty],\ s\in\mathbf{S} \tag{21.5.4}$$

$$w_s\in[-\infty,v_{\max}],\ s\in\mathbf{S} \tag{21.5.5}$$

where $v_{\max}=\sup u(c)/(1-\beta)$. Equation (21.5.2) is the “promise-keeping” constraint guaranteeing that the promised utility $v$ is delivered.

> **[Note 6]**　It is important that the endowment is independently distributed over time. See Fernandes and Phelan (2000) for a related analysis that shows complications that arise when the iid assumption is relaxed.

Note that our earlier weak inequality in (21.3.5) is replaced by an equality. The planner cannot award a higher utility than $v$ because that could violate an incentive-compatibility constraint for telling the truth in earlier periods. The set of constraints (21.5.3) ensures that the households have no incentive to lie about their endowment realization in each state $s\in\mathbf{S}$. Here $s$ indexes the actual income state, and $k$ indexes the reported income state. We express the incentive compatibility constraints when the endowment is in state $s$ as $C_{s,k}\geq 0$ for $k\in\mathbf{S}$. Note also that there are no “participation constraints” like expression (21.3.6) from our earlier model, an absence that reflects the assumption that both parties are committed to the contract.

It is instructive to establish bounds on the value function $P(v)$. Consider first a contract that pays a constant amount $\bar b=\bar b(v)$ in all periods, where $\bar b(v)$ satisfies $\sum_{s=1}^{S}\Pi_s u(\bar y_s+\bar b)/(1-\beta)=v$. It is trivially incentive compatible and delivers the promised utility $v$. Therefore, the discounted profits from this contract, $-\bar b/(1-\beta)$, provide a lower bound on $P(v)$. In addition, $P(v)$ cannot exceed the value of the unconstrained first-best contract that pays $\bar c-\bar y_s$ in all periods, where $\bar c$ satisfies $\sum_{s=1}^{S}\Pi_s u(\bar c)/(1-\beta)=v$. Thus, the value function is bounded by

$$-\bar b(v)/(1-\beta)\leq P(v)\leq \sum_{s=1}^{S}\Pi_s[\bar y_s-\bar c(v)]/(1-\beta). \tag{21.5.6}$$

The bounds are depicted in Figure 21.5.1, which also illustrates a few other properties of $P(v)$. Since $\lim_{c\to a}u'(c)=\infty$, it becomes very cheap for the planner to increase the promised utility when the current promise is very low, that is, $\lim_{v\to-\infty}P'(v)=0$. The situation is different when the household's promised utility is close to the upper bound $v_{\max}$ where the household has a low marginal utility of additional consumption, which implies that both $\lim_{v\to v_{\max}}P'(v)=-\infty$ and $\lim_{v\to v_{\max}}P(v)=-\infty$.

![Figure 21.5.1](../images/chapter21/fig21-5-1-value-function-bounds.png)

*Figure 21.5.1: Value function $P(v)$ and the two dashed curves depict the bounds on the value function. The vertical solid line indicates $v_{\max}=\sup u(c)/(1-\beta)$.*

#### 21.5.1. Efficiency implies $b_{s-1}\geq b_s$, $w_{s-1}\leq w_s$

An incentive-compatible contract must satisfy $b_{s-1}\geq b_s$ (*insurance*) and $w_{s-1}\leq w_s$ (*partial insurance*). This can be established by adding the “downward constraint” $C_{s,s-1}\geq 0$ and the “upward constraint” $C_{s-1,s}\geq 0$ to get

$$u(\bar y_s+b_s)-u(\bar y_{s-1}+b_s)\geq u(\bar y_s+b_{s-1})-u(\bar y_{s-1}+b_{s-1}),$$

where the concavity of $u(c)$ implies $b_s\leq b_{s-1}$. It then follows directly from $C_{s,s-1}\geq 0$ that $w_s\geq w_{s-1}$. Thus, for any $v$, a household reporting a lower income receives a higher transfer from the planner in exchange for a lower future utility.

#### 21.5.2. Local upward and downward constraints are enough

Constraint set (21.5.3) can be simplified. We can show that if the local downward constraints $C_{s,s-1}\geq 0$ and upward constraints $C_{s,s+1}\geq 0$ hold for each $s\in\mathbf{S}$, then the global constraints $C_{s,k}\geq 0$ hold for each $s,k\in\mathbf{S}$. The argument goes as follows: Suppose we know that the downward constraint $C_{s,k}\geq 0$ holds for some $s>k$,

$$u(\bar y_s+b_s)+\beta w_s\geq u(\bar y_s+b_k)+\beta w_k. \tag{21.5.7}$$

From above we know that $b_s\leq b_k$, so the concavity of $u(c)$ implies

$$u(\bar y_{s+1}+b_s)-u(\bar y_s+b_s)\geq u(\bar y_{s+1}+b_k)-u(\bar y_s+b_k). \tag{21.5.8}$$

By adding expressions (21.5.7) and (21.5.8) and using the local downward constraint $C_{s+1,s}\geq 0$, we arrive at

$$u(\bar y_{s+1}+b_{s+1})+\beta w_{s+1}\geq u(\bar y_{s+1}+b_k)+\beta w_k,$$

that is, we have shown that the downward constraint $C_{s+1,k}\geq 0$ holds. In this recursive fashion we can verify that all global downward constraints are satisfied when the local downward constraints hold. A symmetric reasoning applies to the upward constraints. Starting from any upward constraint $C_{k,s}\geq 0$ with $k<s$, we can show that the local upward constraint $C_{k-1,k}\geq 0$ implies that the upward constraint $C_{k-1,s}\geq 0$ must also hold, and so forth.

#### 21.5.3. Concavity of $P$

Thus far, we have not appealed to the concavity of the value function, but henceforth we shall have to. Thomas and Worrall showed that under condition A, $P$ is concave.

**Proposition:** The value function $P(v)$ is concave.

We recommend just skimming the following proof on first reading:

**Proof:** Let $T(P)$ be the operator associated with the right side of equation (21.5.1). We could compute the optimum value function by iterating to convergence on $T$. We want to show that $T$ maps strictly concave $P$ to strictly concave function $T(P)$. Thomas and Worrall use the following argument:

Let $P_{k-1}(v)$ be the $k-1$ iterate on $T$. Assume that $P_{k-1}(v)$ is strictly concave. We want to show that $P_k(v)$ is strictly concave. Consider any $v^o$ and $v'$ with associated contracts $(b_s^o,w_s^o)_{s\in\mathbf{S}}$, $(b_s',w_s')_{s\in\mathbf{S}}$. Let $w_s^*=\delta w_s^o+(1-\delta)w_s'$ and define $b_s^*$ by $u(b_s^*+\bar y_s)=\delta u(b_s^o+\bar y_s)+(1-\delta)u(b_s'+\bar y_s)$ where $\delta\in(0,1)$. Therefore, $(b_s^*,w_s^*)_{s\in\mathbf{S}}$ gives the borrower a utility that is the weighted average of the two utilities, and gives the lender no less than the average utility $\delta P_k(v^o)+(1-\delta)P_k(v')$. Then $C_{s,s-1}^*=\delta C_{s,s-1}^o+(1-\delta)C_{s,s-1}'+[\delta u(b_{s-1}^o+\bar y_s)+(1-\delta)u(b_{s-1}'+\bar y_s)-u(b_{s-1}^*+\bar y_s)]$. Because the downward constraints $C_{s,s-1}^o$ and $C_{s,s-1}'$ are satisfied, and because the third term is nonnegative under condition A, the downward incentive constraints $C_{s,s-1}^*\geq 0$ are satisfied. However, $(b_s^*,w_s^*)_{s\in\mathbf{S}}$ may violate the upward incentive constraints. But Thomas and Worrall use the following argument to construct a new contract from $(b_s^*,w_s^*)_{s\in\mathbf{S}}$ that is incentive compatible and that offers both the lender and the borrower no less utility. Thus, keep $w_1$ fixed and reduce $w_2$ until $C_{2,1}=0$ or $w_2=w_1$. Then reduce $w_3$ in the same way, and so on. Add the constant necessary to leave $\sum_s\Pi_s w_s$ constant. This step will not make the lender worse off, by the concavity of $P_{k-1}(v)$. Now if $w_2=w_1$, which implies $b_2^*>b_1^*$, reduce $b_2$ until $C_{2,1}=0$, and proceed in the same way for $b_3$, and so on. Since $b_s+\bar y_s>b_{s-1}+\bar y_{s-1}$, adding a constant to each $b_s$ to leave $\sum_s\Pi_s b_s$ constant cannot make the borrowers worse off. So in this new contract, $C_{s,s-1}=0$ and $b_{s-1}\geq b_s$. Thus, the upward constraints also hold. Strict concavity of $P_k(v)$ then follows because it is not possible to have both $b_s^o=b_s'$ and $w_s^o=w_s'$ for all $s\in\mathbf{S}$ and $v^o\neq v'$, so the contract $(b_s^*,w_s^*)$ yields the lender strictly more than $\delta P_k(v^o)+(1-\delta)P_k(v')$. To complete the induction argument, note that starting from $P_0(v)=0$, $P_1(v)$ is strictly concave. Therefore, $\lim_{k=\infty}P_k(v)$ is concave. $\blacksquare$

We now turn to some properties of the optimal allocation that require strict concavity of the value function. Thomas and Worrall derive these results for the finite horizon problem with value function $P_k(v)$, which is strictly concave by the preceding proposition. In order for us to stay with the infinite horizon value function $P(v)$, we make the following assumption about $\lim_{k=\infty}P_k(v)$:[7]

**Assumption:** The value function $P(v)$ is strictly concave.

> **[Note 7]**　To get the main result reported below that all households become impoverished in the limit, Thomas and Worrall provide a proof that requires only concavity of $P(v)$ as established in the preceding proposition.

#### 21.5.4. Local downward constraints always bind

At the optimal solution, the local downward incentive constraints always bind, while the local upward constraints never do. That is, a household is always indifferent between reporting the truth and reporting that its income is actually a little lower than it is; but it never wants to report that its income is higher. To see that the downward constraints must bind, suppose to the contrary that $C_{k,k-1}>0$ for some $k\in\mathbf{S}$. Since $b_k\leq b_{k-1}$, it must then be the case that $w_k>w_{k-1}$. Consider changing $\{b_s,w_s;s\in\mathbf{S}\}$ as follows. Keep $w_1$ fixed, and if necessary reduce $w_2$ until $C_{2,1}=0$. Next reduce $w_3$ until $C_{3,2}=0$, and so on, until $C_{s,s-1}=0$ for all $s\in\mathbf{S}$. (Note that any reductions cumulate when moving up the sequence of constraints.) Thereafter, add the necessary constant to each $w_s$ to leave the expected value of all future promises unchanged, $\sum_{s=1}^{S}\Pi_s w_s$. The new contract offers the household the same utility and is incentive compatible because $b_s\leq b_{s-1}$ and $C_{s,s-1}=0$ together imply that the local upward constraint $C_{s-1,s}\geq 0$ does not bind. At the same time, since the mean of promised values is unchanged and the differences $(w_s-w_{s-1})$ have either been left the same or reduced, the strict concavity of the value function $P(v)$ implies that the planner's profits have increased. That is, we have engineered a mean-preserving *decrease* in the spread in the continuation values $w$. Because $P(v)$ is strictly concave, $\sum_{s\in\mathbf{S}}\Pi_s P(w_s)$ rises and therefore $P(v)$ rises. Thus, the original contract with a nonbinding local downward constraint could not have been an optimal solution.

#### 21.5.5. Coinsurance

The optimal contract is characterized by *coinsurance*, meaning that the household's utility and the planner's profits both increase with a higher income realization:

$$u(\bar y_s+b_s)+\beta w_s>u(\bar y_{s-1}+b_{s-1})+\beta w_{s-1} \tag{21.5.9}$$

$$-b_s+\beta P(w_s)\geq -b_{s-1}+\beta P(w_{s-1}). \tag{21.5.10}$$

The higher utility of the household in expression (21.5.9) follows trivially from the downward incentive-compatibility constraint $C_{s,s-1}=0$. Concerning the planner's profits in expression (21.5.10), suppose to the contrary that $-b_s+\beta P(w_s)<-b_{s-1}+\beta P(w_{s-1})$. Then replacing $(b_s,w_s)$ in the contract by $(b_{s-1},w_{s-1})$ raises the planner's profits but leaves the household's utility unchanged because $C_{s,s-1}=0$, and the change is also incentive compatible. Thus, an optimal contract must be such that the planner's profits weakly increase in the household's income realization.

#### 21.5.6. $P'(v)$ is a martingale

If we let $\lambda$ and $\mu_s$, $s=2,\ldots,S$, be Lagrange multipliers associated with the constraints (21.5.2) and $C_{s,s-1}\geq 0$, $s=2,\ldots,S$, respectively, the first-order necessary conditions with respect to $b_s$ and $w_s$, $s\in\mathbf{S}$, are

$$\Pi_s\left[1-\lambda u'(\bar y_s+b_s)\right]=\mu_s u'(\bar y_s+b_s)-\mu_{s+1}u'(\bar y_{s+1}+b_s), \tag{21.5.11}$$

$$\Pi_s\left[P'(w_s)+\lambda\right]=\mu_{s+1}-\mu_s, \tag{21.5.12}$$

for $s\in\mathbf{S}$, where $\mu_1=\mu_{S+1}=0$. (There are no constraints corresponding to $\mu_1$ and $\mu_{S+1}$.) From the envelope condition,

$$P'(v)=-\lambda. \tag{21.5.13}$$

Summing equation (21.5.12) over $s\in\mathbf{S}$ and using $\sum_{s=1}^{S}(\mu_{s+1}-\mu_s)=\mu_{S+1}-\mu_1=0$ and equation (21.5.13) yields

$$\sum_{s=1}^{S}\Pi_s P'(w_s)=P'(v). \tag{21.5.14}$$

This equation states that $P'$ is a martingale.

#### 21.5.7. Comparison to model with commitment problem

In the model with a commitment problem studied in section 21.3, the efficient allocation had to satisfy equation (21.3.12), i.e., $u'(\bar y_s+b_s)=-P'(w_s)^{-1}$. As we explained then, this condition sets the household's marginal rate of substitution equal to the planner's marginal rate of transformation with respect to transfers in the current period and continuation values in the next period. This condition fails to hold in the present framework with incentive-compatibility constraints associated with telling the truth. The efficient trade-off between current consumption and a continuation value for a household with income realization $\bar y_s$ can not be determined without taking into account the incentives that other households have to report $\bar y_s$ untruthfully in order to obtain the corresponding bundle of current and future transfers from the planner. It is instructive to note that equation (21.3.12) *would* continue to hold in the present framework if the incentive-compatibility constraints for truth telling were not binding. That is, set the multipliers $\mu_s$, $s=2,\ldots,S$, equal to zero and substitute first-order condition (21.5.12) into (21.5.11) to obtain $u'(\bar y_s+b_s)=-P'(w_s)^{-1}$.

#### 21.5.8. Spreading continuation values

An efficient contract requires that the promised future utility falls (rises) when the household reports the lowest (highest) income realization, that is, that $w_1<v<w_S$. To show that $w_S>v$, suppose to the contrary that $w_S\leq v$. That this assumption leads to a contradiction is established by the following line of argument. Since $w_S\geq w_s$ for all $s\in\mathbf{S}$ and $P(v)$ is strictly concave, equation (21.5.14) implies that $w_s=v$ for all $s\in\mathbf{S}$. Substitution of equation (21.5.13) into equation (21.5.12) then yields a zero on the left side of equation (21.5.12). Moreover, the right side of equation (21.5.12) is equal to $\mu_2$ when $s=1$ and $-\mu_S$ when $s=S$, so we can successively unravel from the constraint set (21.5.12) that $\mu_s=0$ for all $s\in\mathbf{S}$. Turning to equation (21.5.11), it follows that the marginal utility of consumption is equalized across income realizations, $u'(\bar y_s+b_s)=\lambda^{-1}$ for all $s\in\mathbf{S}$. Such consumption smoothing requires $b_{s-1}>b_s$, but from incentive compatibility, $w_{s-1}=w_s$ implies $b_{s-1}=b_s$, a contradiction. We conclude that an efficient contract must have $w_S>v$. A symmetric argument establishes $w_1<v$.

The planner must spread out promises to future utility because otherwise it would be impossible to provide any insurance in the form of contingent payments today. Equation (21.5.14) describes how the planner balances the delivery of utility today versus tomorrow. To understand this expression, consider having the planner increase the household's promised utility $v$ by one unit. One way of doing so is to increase every $w_s$ by an increment $1/\beta$ while keeping every $b_s$ constant. Such a change preserves incentive compatibility at an expected discounted cost to the planner of $\sum_{s=1}^{S}\Pi_s P'(w_s)$. By the envelope theorem, locally this is as good a way to increase $v$ as any other, and its cost is therefore equal to $P'(v)$; that is, we obtain expression (21.5.14). In other words, given a planner's obligation to deliver utility $v$ to the agent, it is cost-efficient to balance today's contingent deliveries of goods, $\{b_s\}$, and the bundle of future utilities, $\{w_s\}$, so that the expected marginal cost of next period's promises, $\sum_{s=1}^{S}\Pi_s P'(w_s)$, becomes equal to the marginal cost of the current obligation, $P'(v)$. No intertemporal price affects this trade-off, since any interest earnings on postponed payments are just sufficient to compensate the agent for his own subjective rate of discounting, $(1+r)=\beta^{-1}$.

#### 21.5.9. Martingale convergence and poverty

The martingale property (21.5.14) for $P'(v)$ has an intriguing implication for the long-run tendency of a household's promised future utility. Recall that $\lim_{v\to-\infty}P'(v)=0$ and $\lim_{v\to v_{\max}}P'(v)=-\infty$, so $P'(v)$ in expression (21.5.14) is a nonpositive martingale. By a theorem of Doob (1953, p. 324), $P'(v)$ then converges almost surely. We can show that $P'(v)$ must converge to 0, so that $v$ converges to $-\infty$. Suppose to the contrary that $P'(v)$ converges to a nonzero limit, which implies that $v$ converges to a finite limit. However, this assumption contradicts our earlier result that future $w_s$ always spread out to provide incentives. The contradiction is avoided only for $v$ converging to $-\infty$; therefore, the limit of $P'(v)$ must be zero.

The result that all households become impoverished in the limit can be understood in terms of the concavity of $P(v)$. First, if there were no asymmetric information, the least expensive way of delivering lifetime utility $v$ would be to assign the household a constant consumption stream, given by the upper bound on the value function in expression (21.5.6). The concavity of $P(v)$ and standard intertemporal considerations favor a time-invariant consumption stream. But the presence of asymmetric information makes it necessary for the planner to vary promises of future utility to induce truth telling, which is costly due to the concavity of $P(v)$. For example, Thomas and Worrall pointed out that if $S=2$, the cost of spreading $w_1$ and $w_2$ an equally small amount $\epsilon$ on either side of their average value $\bar w$ is approximately $-0.5\epsilon^2 P''(\bar w)$.[8] In general, we cannot say how this cost differs for any two values of $\bar w$, but it follows from the properties of $P(v)$ at its endpoints that $\lim_{v\to-\infty}P''(v)=0$, and $\lim_{v\to v_{\max}}P''(v)=-\infty$. Thus, the cost of spreading promised values goes to zero at one endpoint and to infinity at the other endpoint. Therefore, the concavity of $P(v)$ and incentive compatibility considerations impart a downward drift to future utilities and, consequently, consumption. That is, with private information the ideal time-invariant consumption level without private information is abandoned in favor of random consumption paths that are expected to be tilted toward the present.

One possibility is that the initial utility level $v^o$ is determined in competition between insurance providers. If there are no costs associated with administering contracts, $v^o$ would then be implicitly determined by the zero-profit condition, $P(v^o)=0$. Such a contract must be enforceable because, as we have seen, the household will almost surely eventually wish that it could revert to autarky. However, since the contract is the solution to a dynamic programming problem where the continuation of the contract is always efficient at every date, the insurer and the household will never mutually agree to renegotiate the contract.

> **[Note 8]**　The expected discounted profits of providing promised values $w_1=\bar w-\epsilon$ and $w_2=\bar w+\epsilon$ with equal probabilities can be approximated with a Taylor series expansion around $\bar w$, $\sum_{s=1}^{2}\frac{1}{2}P(w_s)\approx\sum_{s=1}^{2}\frac{1}{2}\left[P(\bar w)+(w_s-\bar w)P'(\bar w)+\frac{(w_s-\bar w)^2}{2}P''(\bar w)\right]=P(\bar w)+\frac{\epsilon^2}{2}P''(\bar w)$.

#### 21.5.10. Extension to general equilibrium

Atkeson and Lucas (1992) provide examples of closed economies where the constrained efficient allocation also has each household's expected utility converging to the minimum level with probability 1. Here the planner chooses the incentive-compatible allocation for all agents subject to a constraint that the total consumption handed out in each period to the population of households cannot exceed some constant endowment level. Households are assumed to experience unobserved idiosyncratic taste shocks $\epsilon$ that are i.i.d. over time and households. The taste shock enters multiplicatively into preferences that take either the logarithmic form $u(c,\epsilon)=\epsilon\log(c)$, the constant relative risk aversion (CRRA) form $u(c,\epsilon)=\epsilon c^\gamma/\gamma$, $\gamma<1$, $\gamma\neq 0$, or the constant absolute risk aversion (CARA) form $u(c,\epsilon)=-\epsilon\exp(-\gamma c)$, $\gamma>0$. The assumption that the utility function belongs to one of these families greatly simplifies the analytics of the evolution of the wealth distribution. Atkeson and Lucas show that an equilibrium of this model yields an efficient allocation that assigns an ever-increasing fraction of resources to an ever-diminishing fraction of the economy's population.

#### 21.5.11. Comparison with self-insurance

We have just seen how in the Thomas and Worrall model, the planner responds to the incentive problem created by the consumer's private information by putting a downward tilt into temporal consumption profiles. It is useful to recall how in the savings problem of chapters 17 and 18, the martingale convergence theorem was used to show that the consumption profile acquired an upward tilt coming from the motive of the consumer to self-insure.

### 21.6. Insurance with unobservable storage

In the spirit of an analysis of Franklin Allen (1985), we now augment the model of the previous section by assuming that households have access to a technology that enables them to store nonnegative amounts of goods at a risk-free gross return $R>0$. The planner cannot observe private storage. The planner can borrow and lend outside the village at a risk-free gross interest rate that also equals $R$, so that private and public storage yield identical rates of return. The planner retains an advantage over households of being the only one able to borrow outside of the village.

The outcome of our analysis will be to show that allowing households to store amounts that are not observable to the planner so impedes the planner's ability to manipulate the household's continuation valuations that no social insurance can be supplied. Instead, the planner helps households overcome the nonnegativity constraint on households' storage by in effect allowing them to engage also in private *borrowing* at the risk-free rate $R$, subject to natural borrowing limits. Thus, outcomes share many features of the allocations studied in chapters 17 and 18.

Our analysis partly follows Cole and Kocherlakota (2001), who assume that a household's utility function $u(\cdot)$ is strictly concave and twice continuously differentiable over $(0,\infty)$ with $\lim_{c\to 0}u'(c)=\infty$. The domain of $u$ is the entire real line with $u(c)=-\infty$ for $c<0$.[9] They also assume that $u$ satisfies condition A above. This preference specification allows Cole and Kocherlakota to characterize an efficient allocation in a finite horizon model. Their extension to an infinite horizon involves a few other assumptions, including upper and lower bounds on the utility function.

We retain our earlier assumption that the planner has access to a risk-free loan market outside of the village. Cole and Kocherlakota (2001) postulate a closed economy where the planner is constrained to choose nonnegative amounts of storage. Hence, our concept of feasibility differs from theirs.

> **[Note 9]**　Allowing for negative consumption while setting utility equal to $-\infty$ is a convenient device for avoiding having to deal with transfers that exceed the household's resources.

#### 21.6.1. Feasibility

Anticipating that our characterization of efficient outcomes will be in terms of sequences of quantities, we let the history of a household's reported income enter as an argument in the function specifying the planner's transfer scheme. In period $t$, a household with an earlier history $h_{t-1}$ and a currently reported income of $y_t$ receives a transfer $b_t(\{h_{t-1},y_t\})$ that can be either positive or negative. If all households report their incomes truthfully, the planner's time $t$ budget constraint is

$$K_t+\sum_{h_t}\pi(h_t)b_t(h_t)\leq RK_{t-1}, \tag{21.6.1}$$

where $K_t$ is the planner's end-of-period savings (or, if negative, borrowing) and $\pi(h_t)$ is the unconditional probability that a household experiences history $h_t$, which in the planner's budget constraint equals the fraction of households that experience history $h_t$. Given a finite horizon with a final period $T$, solvency of the planner requires that $K_T\geq 0$.

We use a household's history $h_t$ to index consumption and private storage at time $t$; $c_t(h_t)\geq 0$ and $k_t(h_t)\geq 0$. The household's resource constraint at history $h_t$ at time $t$ is

$$c_t(h_t)+k_t(h_t)\leq y_t(h_t)+Rk_{t-1}(h_{t-1})+b_t(h_t), \tag{21.6.2}$$

where the function for current income $y_t(h_t)$ returns the $t$th element of the household's history $h_t$. We assume that the household has always reported its income truthfully, so that the transfer in period $t$ is given by $b_t(h_t)$.

Given initial conditions $K_0=k_0=0$, an allocation $(c,k,b,K)\equiv\{c_t(h_t),k_t(h_t),b_t(h_t),K_t\}$ is physically feasible if inequalities (21.6.1), (21.6.2) and $k_t(h_t)\geq 0$ are satisfied for all periods $t$ and all histories $h_t$, and $K_T\geq 0$.

#### 21.6.2. Incentive compatibility

Since income realizations and private storage are both unobservable, households are free to deviate from an allocation $(c,k,b,K)$ in two ways. First, households can lie about their income and thereby receive the transfer payments associated with the reported but untrue income history. Second, households can choose different levels of storage. Let $\Omega^T$ be the set of reporting and storage strategies $(\hat y,\hat k)\equiv\{\hat y_t(h_t),\hat k_t(h_t);\text{for all }t,h_t\}$, where $h_t$ denotes the household's true history.

Let $\hat h_t$ denote the history of reported incomes, $\hat h_t(h_t)=\{\hat y_1(h_1),\hat y_2(h_2),\ldots,\hat y_t(h_t)\}$. With some abuse of notation, we let $y$ denote the truth-telling strategy for which $\hat y_t(\{h_{t-1},y_t\})=y_t$ for all $(t,h_{t-1})$, and hence for which $\hat h_t(h_t)=h_t$.

Given a transfer scheme $b$, the expected utility of following reporting and storage strategy $(\hat y,\hat k)$ is

$$\Gamma(\hat y,\hat k;b)\equiv\sum_{t=1}^{T}\beta^{t-1}\sum_{h_t}\pi(h_t) \cdot u\left(y_t(h_t)+R\hat k_{t-1}(h_{t-1})+b_t(\hat h_t(h_t))-\hat k_t(h_t)\right), \tag{21.6.3}$$

given $k_0=0$. An allocation is incentive compatible if

$$\Gamma(y,k;b)=\max_{(\hat y,\hat k)\in\Omega^T}\Gamma(\hat y,\hat k;b). \tag{21.6.4}$$

An allocation that is both incentive compatible and feasible is called an *incentive feasible* allocation. The following proposition asserts that any incentive feasible allocation with private storage can be attained with an alternative incentive feasible allocation without private storage.

**Proposition 1:** Given any incentive feasible allocation $(c,k,b,K)$, there exists another incentive feasible allocation $(c,0,b^o,K^o)$.

**Proof:** We claim that $(c,0,b^o,K^o)$ is incentive feasible where

$$b_t^o(h_t)\equiv b_t(h_t)-k_t(h_t)+Rk_{t-1}(h_{t-1}), \tag{21.6.5}$$

$$K_t^o\equiv\sum_{h_t}\pi(h_t)k_t(h_t)+K_t. \tag{21.6.6}$$

Feasibility follows from the assumed feasibility of $(c,k,b,K)$. Note also that $\Gamma(y,0;b^o)=\Gamma(y,k;b)$. The proof of incentive compatibility is by contradiction. Suppose that $(c,0,b^o,K^o)$ is not incentive compatible, i.e., that there exists a reporting and storage strategy $(\hat y,\hat k)\in\Omega^T$ such that

$$\Gamma(\hat y,\hat k;b^o)>\Gamma(y,0;b^o)=\Gamma(y,k;b). \tag{21.6.7}$$

After invoking expression (21.6.5) for transfer payment $b_t^o(\hat h_t(h_t))$, the left side of inequality (21.6.7) becomes

$$\Gamma(\hat y,\hat k;b^o)=\sum_{t=1}^{T}\beta^{t-1}\sum_{h_t}\pi(h_t)\,u\left(y_t(h_t)+R\hat k_{t-1}(h_{t-1})-\hat k_t(h_t)+\left[b_t(\hat h_t(h_t))-k_t(\hat h_t(h_t))+Rk_{t-1}(\hat h_{t-1}(h_{t-1}))\right]\right)=\Gamma(\hat y,k^*;b),$$

where we have defined $k_t^*(h_t)\equiv\hat k_t(h_t)+k_t(\hat h_t(h_t))$. Thus, inequality (21.6.7) implies that

$$\Gamma(\hat y,k^*;b)>\Gamma(y,k;b),$$

which contradicts the assumed incentive compatibility of $(c,k,b,K)$. $\blacksquare$

#### 21.6.3. Efficient allocation

An incentive feasible allocation that maximizes *ex ante* utility is called an efficient allocation. It solves the following problem:

**(P1)**

$$\max_{\{c,k,b,K\}}\sum_{t=1}^{T}\beta^{t-1}\sum_{h_t}\pi(h_t)u(c_t(h_t))$$

subject to

$$\Gamma(y,k;b)=\max_{(\hat y,\hat k)\in\Omega^T}\Gamma(\hat y,\hat k;b)$$

$$c_t(h_t)+k_t(h_t)=y_t(h_t)+Rk_{t-1}(h_{t-1})+b_t(h_t),\quad \forall t,h_t$$

$$K_t+\sum_{h_t}\pi(h_t)b_t(h_t)\leq RK_{t-1},\quad \forall t$$

$$k_t(h_t)\geq 0,\quad \forall t,h_t$$

$$K_T\geq 0,$$

$$K_0=k_0=0.$$

The incentive compatibility constraint with unobservable private storage makes problem (P1) exceedingly difficult to solve. To find the efficient allocation we will adopt a guess-and-verify approach. We will guess that the consumption allocation that solves (P1) coincides with the optimal consumption allocation in another economic environment. For example, we might guess that the consumption allocation that solves (P1) is the same as in a complete markets economy with complete enforcement. A better guess might be the autarkic consumption allocation where each household stores goods only for its own use, behaving according to a version of the chapter 17 model with a no-borrowing constraint. Our analysis of the model without private storage in the previous section makes the first guess doubtful. In fact, both guesses are wrong. What turns out to be true is the following.

**Proposition 2:** An incentive feasible allocation $(c,k,b,K)$ is efficient if and only if $c=c^*$, where $c^*$ is the consumption allocation that solves

**(P2)**

$$\max_{\{c\}}\sum_{t=1}^{T}\beta^{t-1}\sum_{h_t}\pi(h_t)u(c_t(h_t))$$

subject to

$$\sum_{t=1}^{T}R^{1-t}\left[y_t(h_T)-c_t(h_T)\right]\geq 0,\quad \forall h_T.$$

The proposition says that the consumption allocation that solves (P1) is the same as that in an economy where each household can borrow or lend outside the village at the risk-free gross interest rate $R$ subject to a solvency requirement.[10] Below we will provide a proof for the case of two periods ($T=2$). We refer readers to Cole and Kocherlakota (2001) for a general proof.

Central to the proof are the first-order conditions of problem (P2), namely,

$$u'(c_t(h_t))=\beta R\sum_{s=1}^{S}\Pi_s u'\left(c_{t+1}(\{h_t,\bar y_s\})\right),\quad \forall t,h_t \tag{21.6.8}$$

$$\sum_{t=1}^{T}R^{1-t}\left[y_t(h_T)-c_t(h_T)\right]=0,\quad \forall h_T. \tag{21.6.9}$$

> **[Note 10]**　The solvency requirement is equivalent to the natural debt limit discussed in chapters 17 and 18.

Given the continuous, strictly concave objective function and the compact, convex constraint set in problem (P2), the solution $c^*$ is unique and the first-order conditions are both necessary and sufficient.

In the efficient allocation, the planner chooses transfers that in effect relax the nonnegativity constraint on a household's storage is not binding, i.e., consumption smoothing condition (21.6.8) is satisfied. However, the optimal transfer scheme offers no insurance across households because the present value of transfers is zero for any history $h_T$, i.e., the net-present value condition (21.6.9) is satisfied.

#### 21.6.4. The two-period case

In a finite horizon model, an immediate implication of the incentive constraints is that transfers in the final period $T$ must be independent of households' reported values of $y_T$. In the case of two periods, we can therefore encode permissible transfer schemes as

$$b_1(\bar y_s)=b_s,\quad \forall s\in\mathbf{S},$$

$$b_2(\{\bar y_s,\bar y_j\})=e_s,\quad \forall s,j\in\mathbf{S},$$

where $b_s$ and $e_s$ denote the transfer in the first and second period, respectively, when the household reports income $\bar y_s$ in the first period and income $\bar y_j$ in the second period.

Following Cole and Kocherlakota (2001), we will first characterize the solution to the modified planner's problem (P3) stated below. It has the same objective function as (P1) but a larger constraint set. In particular, we enlarge the constraint set by considering a smaller set of reporting strategies for the households, $\Omega_R^2$. A household strategy $(\hat y,\hat k)$ is an element of $\Omega_R^2$ if

$$\hat y_1(\bar y_s)\in\{\bar y_{s-1},\bar y_s\},\quad \text{for }s=2,3,\ldots,S$$

$$\hat y_1(\bar y_1)=\bar y_1.$$

That is, a household can either tell the truth or lie downward by one notch in the grid of possible income realizations. There is no restriction on possible storage strategies.

Given $T=2$, we state problem (P3) as follows. Choose $\{b_s,e_s\}_{s=1}^{S}$ to maximize

**(P3)**

$$\sum_{s=1}^{S}\Pi_s\left[u(\bar y_s+b_s)+\beta\sum_{j=1}^{S}\Pi_j u(\bar y_j+e_s)\right]$$

subject to

$$\Gamma(y,0;b)=\max_{(\hat y,\hat k)\in\Omega_R^2}\Gamma(\hat y,\hat k;b)$$

$$c_t(h_t)=y_t(h_t)+b_t(h_t),\quad \forall t,h_t$$

$$k_t(h_t)=0,\quad \forall t,h_t$$

$$K_t+\sum_{h_t}\pi(h_t)b_t(h_t)\leq RK_{t-1},\quad \forall t$$

$$K_2\geq 0,$$

given $K_0=k_0=0$.

Beyond the restricted strategy space $\Omega_R^2$, problem (P3) differs from (P1) in considering only allocations that have zero private storage. But by Proposition 1, we know that this is an innocuous restriction that does not affect the maximized value of the objective.

Here it is useful to explain why we are first studying the contrived problem (P3) rather than turning immediately to the real problem (P1). Certainly problem (P3) is easier to solve because we are exogenously restricting the households' reporting strategies to either telling the truth or making one specific lie. But how can knowledge of the solution to problem (P3) help us understand problem (P1)? Well, suppose it happens that problem (P3) has a unique solution equal to the optimal consumption allocation $c^*$ from Proposition 2 (which will in fact turn out to be true). In that case, it follows that $c^*$ is also the solution to problem (P1) because of the following argument. First, it is straightforward to verify that $c^*$ is incentive compatible with respect to the unrestricted set $\Omega^2$ of reporting strategies. Second, given that no better allocation than $c^*$ can be supported with the restricted set $\Omega_R^2$ of reporting strategies (telling the truth or making one specific lie), it is impossible that we can attain better outcomes by merely introducing additional ways of lying.

Let us therefore first study problem (P3). In particular, using a proof by contradiction, we now show that any allocation $(c,0,b,K)$ that solves problem (P3) must satisfy three conditions:[11]

(i) The aggregate resource constraint (21.6.1) holds with equality in both periods and $K_2=0$;

(ii) $u'(c_1(\bar y_s))=\beta R\sum_{j=1}^{S}\Pi_j u'(c_2(\{\bar y_s,\bar y_j\}))$, $\forall s$;

(iii) $b_s+R^{-1}e_s=0$, $\forall s$.

> **[Note 11]**　The proof by contradiction goes as follows. Suppose that an allocation $(c,0,b,K)$ solves problem (P3) but violates one of our conditions. Then we can show either that $(c,0,b,K)$ cannot be incentive feasible with respect to (P3) or that there exists another incentive feasible allocation $(c^o,0,b^o,K^o)$ that yields an even higher *ex ante* utility than $(c,0,b,K)$.

Condition (i) is easy to establish given the restricted strategy space $\Omega_R^2$. Suppose that condition (i) is violated and hence, some aggregate resources have not been transferred to the households. In that case, the planner should store all unused resources until period 2 and give them to any household who reported the highest income in period 1. Given strategy space $\Omega_R^2$, households are only allowed to lie downward so the proposed allocation cannot violate the incentive constraints for truthful reporting. Also, transferring more consumption in the last period will not lead to any private storage. We conclude that condition (i) must hold for any solution to problem (P3).

Next, suppose that condition (ii) is violated, i.e., for some $i\in\mathbf{S}$,

$$u'(c_1(\bar y_i))>\beta R\sum_{s=1}^{S}\Pi_s u'(c_2(\{\bar y_i,\bar y_s\})). \tag{21.6.10}$$

(The reverse inequality is obviously inconsistent with the incentive constraints since households are free to store goods between periods.) We can then construct an alternative incentive feasible allocation that yields higher *ex ante* utility. Set $K_1^o=K_1-\epsilon\Pi_i$, $b_i^o=b_i+\epsilon$, $e_i^o=e_i-\delta$, and choose $(\epsilon,\delta)$ such that

$$u(\bar y_i+b_i+\epsilon)+\beta\sum_{s=1}^{S}\Pi_s u(\bar y_s+e_i-\delta)=u(\bar y_i+b_i)+\beta\sum_{s=1}^{S}\Pi_s u(\bar y_s+e_i), \tag{21.6.11}$$

$$u'(\bar y_i+b_i+\epsilon)\geq\beta R\sum_{s=1}^{S}\Pi_s u'(\bar y_s+e_i-\delta). \tag{21.6.12}$$

By the envelope condition, (21.6.10) implies that $\delta>R\epsilon$, so this alternative allocation frees up resources that can be used to improve *ex ante* utility. But we have to check that the incentive constraints are respected. For households experiencing $\bar y_i$, the proposed allocation is clearly incentive compatible, since their payoffs from reporting truthfully or lying are unchanged, and condition (21.6.12) ensures that they are not deviating from zero private storage. The following lemma verifies that a household with the next higher income shock $\bar y_{i+1}$ would not want to lie downward because a household with a higher income $\bar y_{i+1}$ would not want the proposed loan against the future at the implied interest rate, $\delta/\epsilon>R$, at which the lower-income household is indifferent to the transaction.

**Lemma:** Let $\epsilon,\delta>0$ satisfy $\delta>R\epsilon$, and define

$$Z(m)\equiv\max_{k\geq 0}\left[u(m-k)+\beta E_y u(y+Rk)\right]$$

$$W(m)\equiv\max_{k\geq 0}\left[u(m-k+\epsilon)+\beta E_y u(y+Rk-\delta)\right],$$

where $u$ is a strictly concave function and the expectation $E_y$ is taken with respect to a random second-period income $y$. If $Z(m_a)=W(m_a)$ and $m_b>m_a$, then $Z(m_b)>W(m_b)$.

**Proof:** Let the unique, weakly increasing sequence of maximizers of the savings problems $Z$ and $W$ be denoted $k_Z(m)$ and $k_W(m)$, respectively, which are guaranteed to exist by the strict concavity of $u$. The proof of the lemma proceeds by contradiction. Suppose that $Z(m_b)\leq W(m_b)$. Then by the mean value theorem, there exists $m_c\in(m_a,m_b)$ such that $Z'(m_c)\leq W'(m_c)$. This implies that

$$u'(m_c-k_Z(m_c))\leq u'(m_c-k_W(m_c)+\epsilon).$$

The concavity of $u$ implies that $0\leq k_Z(m_c)\leq k_W(m_c)-\epsilon$. The weak monotonicity of $k_W$ implies that $k_W(m_b)\geq k_W(m_c)$, so we know that $0\leq k_W(m_b)-\epsilon$ and we can write

$$Z(m_b)\geq u(m_b-k_W(m_b)+\epsilon)+\beta E_y u(y+Rk_W(m_b)-R\epsilon) > u(m_b-k_W(m_b)+\epsilon)+\beta E_y u(y+Rk_W(m_b)-\delta)=W(m_b),$$

which is a contradiction. $\blacksquare$

Finally, suppose that condition (iii) is violated, i.e., for some $i\in\mathbf{S}$,

$$\Psi_s\equiv b_s+R^{-1}e_s\neq b_{s-1}+R^{-1}e_{s-1}\equiv\Psi_{s-1}.$$

First, we can rule out $\Psi_s<\Psi_{s-1}$ because it would compel households with income shock $\bar y_s$ in the first period to lie downward. This is so because our condition (ii) implies that the nonnegative storage constraint binds for neither these households nor the households with the lower income shock $\bar y_{s-1}$. Hence, households with income shock $\bar y_s$ will only report truthfully if $Z(\bar y_s+\Psi_s)\geq Z(\bar y_s+\Psi_{s-1})$, where $Z(\cdot)$ is the value of the first savings problem defined in the lemma above. Thus, we conclude that $\Psi_s\geq\Psi_{s-1}$.

Second, we can rule out $\Psi_s>\Psi_{s-1}$ by constructing an alternative incentive feasible allocation that attains a higher *ex ante* utility. Compute the certainty equivalent $\tilde\Psi$ such that

$$\Pi_s Z(\bar y_s+\tilde\Psi)+\Pi_{s-1}Z(\bar y_{s-1}+\tilde\Psi)=\Pi_s Z(\bar y_s+\Psi_s)+\Pi_{s-1}Z(\bar y_{s-1}+\Psi_{s-1}).$$

Then change the transfer scheme so that households reporting $\bar y_s$ or $\bar y_{s-1}$ get the same present value of transfers equal to $\tilde\Psi$. Because of the strict concavity of the utility function, the new scheme frees up resources that can be used to improve *ex ante* utility. Also, the new scheme does not violate any incentive constraints. Households with income shock $\bar y_{s-1}$ are now better off when reporting truthfully, households with income shock $\bar y_s$ are indifferent to telling the truth, and households with income shock $\bar y_{s+1}$ will not lie because the present value of the transfers associated with lying has gone down. Since the planner satisfies the aggregate resource constraint at equality in our condition (i), all households receive the same present value of transfers equal to zero.

By establishing conditions (i)–(iii), we have in effect shown that any solution to (P3) must satisfy equations (21.6.8) and (21.6.9). Thus, problem (P3) has a unique solution $(c^*,0,b^*,K^*)$, where $c^*$ is given by Proposition 2 and

$$b_t^*(h_t)=c_t^*(h_t)-y_t(h_t),$$

$$K_t^*=-\sum_{h_t}\pi(h_t)\sum_{j=1}^{t}R^{t-1}b_j^*(h_j(h_t)).$$

Moreover, $(c^*,0,b^*,K^*)$ is incentive compatible with respect to the unrestricted strategy set $\Omega^2$. If a household tells the truth, its consumption is optimally smoothed. Hence, households weakly prefer to tell the truth and not store.

The proof of Proposition 2 for $T=2$ is completed by noting that by construction, if some allocation $(c^*,0,b^*,K^*)$ solves (P3), and $(c^*,0,b^*,K^*)$ is incentive compatible with respect to $\Omega^2$, then $(c^*,0,b^*,K^*)$ solves (P1). Also, since equations (21.6.8) and (21.6.9) fully characterize the consumption allocation $c^*$, we have uniqueness with respect to $c^*$ (but there exists a multitude of storage and transfer schemes that the planner can use to implement $c^*$ in problem (P1)).

#### 21.6.5. Role of the planner

Proposition 2 states that any allocation $(c,k,b,K)$ that solves the planner's problem (P1) has the same consumption outcome $c=c^*$ as the solution to (P2), i.e., the market outcome when each household can lend *or* borrow at the risk-free interest rate $R$. This result has both positive and negative messages about the role of the planner. Because households have access only to a storage technology, the planner implements the efficient allocation by designing an elaborate transfer scheme that effectively undoes each household's nonnegativity constraint on storage while respecting solvency requirements. In this sense, the planner has an important role to play. However, the optimal transfer scheme offers no insurance across households and implements only a self-insurance scheme tantamount to a borrowing-and-lending outcome for each household. Thus, the planner's accomplishments as an insurance provider are very limited.

If we had assumed that households themselves have direct access to the credit market outside of the village, it would follow immediately that the planner would be irrelevant, since the households could then implement the efficient allocation themselves. Allen (1985) first made this observation. Given any transfer scheme, he showed that all households would choose to report the income that yields the highest present value of transfers regardless of what the actual income is. In our setting where the planner has no resources of his own, we get the zero net present value condition for the stream of transfers to any individual household.

#### 21.6.6. Decentralization in a closed economy

Suppose that consumption allocation $c^*$ in Proposition 2 satisfies

$$\sum_{h_t}\pi(h_t)\sum_{j=1}^{t}R^{t-j}\left[y_j(h_t)-c_j^*(h_j(h_t))\right]\geq 0,\quad \forall t. \tag{21.6.13}$$

That is, aggregate storage is nonnegative at all dates. It follows that the efficient allocation in Proposition 2 would then also be the solution to a closed system where the planner has no access to outside borrowing. Moreover, $c^*$ can then be decentralized as the equilibrium outcome in an incomplete markets economy where households competitively trade consumption and risk-free one-period bonds that are available in zero net supply in each period. Here we are assuming complete enforcement so that households must pay off their debts in every state of the world, and they cannot end their lives in debt.

In the decentralized equilibrium, let $a_t(h_t)$ and $k_t^d(h_t)$ denote bond holdings and storage, respectively, of a household indexed by its history $h_t$. The gross interest rate on bonds between periods $t$ and $t+1$ is denoted $1+r_t$. We claim that the efficient allocation $(c^*,0,b^*,K^*)$ can be decentralized by recursively defining

$$r_t\equiv R-1, \tag{21.6.14}$$

$$k_t^d(h_t)\equiv K_t^*, \tag{21.6.15}$$

$$a_t(h_t)\equiv y_t(h_t)-c_t^*(h_t)-K_t^*+RK_{t-1}^*+Ra_{t-1}(h_{t-1}), \tag{21.6.16}$$

with $a_0=0$. First, we verify that households are behaving optimally. Note that we have chosen the interest rate so that households are indifferent between lending and storing. Because we also know that the household's consumption is smoothed at $c^*$, we need only to check that households' budget constraints hold with equality. By substituting (21.6.15) into (21.6.16), we obtain the household's one-period budget constraint. The consolidation of all one-period budget constraints yields

$$a_T(h_T)=-k_T^d(h_T)+\sum_{t=1}^{T}R^{T-t}\left[y_t(h_T)-c_t^*(h_t(h_T))\right]+R^{T-1}(k_0^d+a_0)=0$$

where the last equality is implied by $K_T^*=K_0=a_0=0$ and (21.6.9). Second, we verify that the bond market clears by summing all households' one-period budget constraints,

$$\sum_{h_t}\pi(h_t)a_t(h_t)=\sum_{h_t}\pi(h_t)\left[y_t(h_t)-c_t^*(h_t)-k_t^d(h_t)+Rk_{t-1}^d(h_{t-1}(h_t))+Ra_{t-1}(h_{t-1}(h_t))\right].$$

After invoking (21.6.15) and the fact that $b_t^*(h_t)=c_t^*(h_t)-y_t(h_t)$, we can rewrite this expression as

$$\sum_{h_t}\pi(h_t)a_t(h_t)=-K_t^*+RK_{t-1}^* -\sum_{h_t}\pi(h_t)\left[b_t^*(h_t)-Ra_{t-1}(h_{t-1}(h_t))\right]=R\sum_{h_{t-1}}\pi(h_{t-1})a_{t-1}(h_{t-1})=0,$$

where the second equality is implied by (21.6.1) holding with equality at the allocation $(c^*,0,b^*,K^*)$, and the last equality follows from successive substitutions leading back to the initial condition $a_0=0$.

It is straightforward to make the reverse argument and show that if $1+r_t=R$ for all $t$ in our incomplete markets equilibrium, then the equilibrium consumption allocation is efficient and equal to $c^*$, as given in Proposition 2.

Cole and Kocherlakota note that seemingly ad hoc restrictions on the securities available for trade are consistent with the implementation of the efficient allocation in this setting, and they argue that their framework provides an explicit micro foundation for incomplete markets models such as Aiyagari's (1994) model that we studied in chapter 18.

### 21.7. Concluding remarks

The idea of using promised values as a state variable has made it possible to use dynamic programming to study problems with history dependence. In this chapter we have studied how using a promised value as a state variable helps to study optimal risk-sharing arrangements when there are incentive problems coming from limited enforcement or limited information. The next several chapters apply and extend this idea in other contexts. Chapter 22 discusses how to build a closed-economy, or general equilibrium, version of our model with imperfect enforcement. Chapter 23 discusses ways of designing unemployment insurance that optimally compromise between supplying insurance and providing incentives for unemployed workers to search diligently. Chapter 24 uses a continuation value as a state variable to encode a government's reputation. Chapter 26 discusses some models of contracts and government policies that have been applied to some enforcement problems in international trade.

### A. Historical development

#### 21.A.1. Spear and Srivastava

Spear and Srivastava (1987) introduced the following recursive formulation of an infinitely repeated, discounted repeated principal-agent problem: A *principal* owns a technology that produces output $q_t$ at time $t$, where $q_t$ is determined by a family of c.d.f.'s $F(q_t|a_t)$, and $a_t$ is an action taken at the beginning of $t$ by an *agent* who operates the technology. The principal has access to an outside loan market with constant risk-free gross interest rate $\beta^{-1}$. The agent has preferences over consumption streams ordered by $E_0\sum_{t=0}^{\infty}\beta^t u(c_t,a_t)$. The principal is risk neutral and offers a contract to the agent designed to maximize $E_0\sum_{t=0}^{\infty}\beta^t\{q_t-c_t\}$ where $c_t$ is the principal's payment to the agent at $t$.

#### 21.A.2. Timing

Let $w$ denote the discounted utility promised to the agent at the beginning of the period. Given $w$, the principal selects three functions $a(w)$, $c(w,q)$, and $\tilde w(w,q)$ determining the current action $a_t=a(w_t)$, the current consumption $c=c(w_t,q_t)$, and a promised utility $w_{t+1}=\tilde w(w_t,q_t)$. The choice of the three functions $a(w)$, $c(w,q)$, and $\tilde w(w,q)$ must satisfy the following two sets of constraints:

$$w=\int\left\{u[c(w,q),a(w)]+\beta\tilde w(w,q)\right\}\,dF[q|a(w)] \tag{21.A.1}$$

and

$$\int\left\{u[c(w,q),a(w)]+\beta\tilde w(w,q)\right\}\,dF[q|a(w)] \geq \int\left\{u[c(w,q),\hat a]+\beta\tilde w(w,q)\right\}dF(q|\hat a),\quad \forall\hat a\in A. \tag{21.A.2}$$

Equation (21.A.1) requires the contract to deliver the promised level of discounted utility. Equation (21.A.2) is the *incentive compatibility* constraint requiring the agent to want to deliver the amount of effort called for in the contract. Let $v(w)$ be the value to the principal associated with promising discounted utility $w$ to the agent. The principal's Bellman equation is

$$v(w)=\max_{a,c,\tilde w}\{q-c(w,q)+\beta v[\tilde w(w,q)]\}\,dF[q|a(w)] \tag{21.A.3}$$

where the maximization is over functions $a(w)$, $c(w,q)$, and $\tilde w(w,q)$ and is subject to the constraints (21.A.1) and (21.A.2). This value function $v(w)$ and the associated optimum policy functions are to be solved by iterating on the Bellman equation (21.A.3).
