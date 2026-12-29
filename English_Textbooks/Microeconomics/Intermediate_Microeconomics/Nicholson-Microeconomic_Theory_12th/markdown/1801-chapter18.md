---
title: "Chapter 18: Asymmetric Information"
book: "Nicholson & Snyder, Microeconomic Theory: Basic Principles and Extensions, 12th Edition"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\中级微观经济学\\英文教材\\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf"
pdf_pages: "657-705"
printed_pages: "633-681"
transcribed: "2026-12-27"
---

# Chapter 18　Asymmetric Information

Markets may not be fully efficient when one side has information that the other side does not (asymmetric information). Contracts with more complex terms than simple per-unit prices may be used to help solve problems raised by such asymmetric information. The two important classes of asymmetric information problems studied in this chapter include moral hazard problems, in which one party’s actions during the term of the contract are unobservable to the other, and adverse selection problems, in which a party obtains asymmetric information about market conditions before signing the contract. Carefully designed contracts may reduce such problems by providing incentives to reveal one’s information and take appropriate actions. But these contracts seldom eliminate the inefficiencies entirely. Surprisingly, unbridled competition may worsen private information problems, although a carefully designed auction can harness competitive forces to the auctioneer’s advantage.

## 18.1 COMPLEX CONTRACTS AS A RESPONSE TO ASYMMETRIC INFORMATION

So far, the transactions we have studied have involved simple contracts. We assumed that firms bought inputs from suppliers at constant per-unit prices and likewise sold output to consumers at constant per-unit prices. Many real-world transactions involve much more complicated contracts. Rather than an hourly wage, a corporate executive’s compensation usually involves complex features such as the granting of stock, stock options, and bonuses. Insurance policies may cap the insurer’s liability and may require the customer to bear costs in the form of deductibles and copayments. In this chapter, we will show that such complex contracts may arise as a way for transacting parties to deal with the problem of asymmetric information.

### 18.1.1 Asymmetric information

Transactions can involve a considerable amount of uncertainty. The value of a snow shovel will depend on how much snow falls during the winter season. The value of a hybrid car will depend on how much gasoline prices increase in the future. Uncertainty need not lead to inefficiency when both sides of a transaction have the same limited knowledge concerning the future, but it can lead to inefficiency when one side has better information. The side with better information is said to have *private information* or, equivalently, *asymmetric information*.

There are several sources of asymmetric information. Parties will often have “inside information” concerning themselves that the other side does not have. Consider the case of health insurance. A customer seeking insurance will often have private information about his or her own health status and family medical history that the insurance company does not. Consumers in good health may not bother to purchase health insurance at the prevailing rates. A consumer in poor health would have higher demand for insurance, wishing to shift the burden of large anticipated medical expenses to the insurer. A medical examination may help the insurer learn about a customer’s health status, but examinations are costly and may not reveal all of the customer’s private health information. The customer will be reluctant to report family medical history and genetic disease honestly if the insurer might use this information to deny coverage or increase premiums.

Other sources of asymmetric information arise when what is being bought is an agent’s service. The buyer may not always be able to monitor how hard and well the agent is working. The agent may have better information about the requirements of the project because of his or her expertise, which is the reason the agent was hired in the first place. For example, a repairer called to fix a kitchen appliance will know more about the true severity of the appliance’s mechanical problems than does the homeowner.

Asymmetric information can lead to inefficiencies. Insurance companies may offer less insurance and charge higher premiums than if they could observe the health of potential clients and could require customers to obey strict health regimens. The whole market may unravel as consumers who expect their health expenditures to be lower than the average insured consumer’s withdraw from the market in successive stages, leaving only the few worst health risks as consumers. With appliance repair, the repairer may pad his or her bill by replacing parts that still function and may take longer than needed—a waste of resources.

### 18.1.2 The value of contracts

Contractual provisions can be added in order to circumvent some of these inefficiencies. An insurance company can offer lower health insurance premiums to customers who submit to medical exams or who are willing to bear the cost of some fraction of their own medical services. Lower-risk consumers may be more willing than high-risk consumers to submit to medical exams and to bear a fraction of their medical expenses. A homeowner may buy a service contract that stipulates a fixed fee for keeping the appliance running rather than a payment for each service call and part needed in the event the appliance breaks down.

Although contracts may help reduce the inefficiencies associated with asymmetric information, rarely do they eliminate the inefficiencies altogether. In the health insurance example, having some consumers undertake a medical exam requires the expenditure of real resources. Requiring low-risk consumers to bear some of their own medical expenditures means that they are not fully insured, which is a social loss to the extent that a risk-neutral insurance company would be a more efficient risk bearer than a risk-averse consumer. A fixed-fee contract to maintain an appliance may lead the repairer to supply too little effort, overlooking potential problems in the hope that nothing breaks until after the service contract expires (and so then the problems become the homeowner’s).

## 18.2 PRINCIPAL-AGENT MODEL

Models of asymmetric information can quickly become quite complicated, and thus, before considering a full-blown market model with many suppliers and demanders, we will devote much of our analysis to a simpler model—called a principal-agent model—in which there is only one party on each side of the market. The party who proposes the contract is called the *principal*. The party who decides whether or not to accept the contract and then performs under the terms of the contract (if accepted) is called the *agent*. The agent is typically the party with the asymmetric information. We will use “she” for the principal and “he” for the agent to facilitate the exposition.

### 18.2.1 Two leading models

Two models of asymmetric information are studied most often. In the first model, the agent’s actions taken during the term of the contract affect the principal, but the principal does not observe these actions directly. The principal may observe outcomes that are correlated with the agent’s actions but not the actions themselves. This first model is called a *hidden-action model*. For historical reasons stemming from the insurance context, the hidden-action model is also called a *moral hazard model*.

In the second model, the agent has private information about the state of the world before signing the contract with the principal. The agent’s private information is called his *type*, consistent with our terminology from games of private information studied in Chapter 8. The second model is thus called a *hidden-type model*. For historical reasons stemming from its application in the insurance context, which we discuss later, the hidden-type model is also called an *adverse selection model*.

As indicated by Table 18.1, the hidden-type and hidden-action models cover a wide variety of applications. Note that the same party might be a principal in one setting and an agent in another. For example, a company’s CEO is the principal in dealings with the company’s employees but is the agent of the firm’s shareholders. We will study several of the applications from Table 18.1 in detail throughout the remainder of this chapter.

**Table 18.1　Applications of the Principal–Agent Model**

![Table 18.1](../images/chapter18/table18-1-applications-principal-agent-model.png)

<!--
\caption{Applications of the Principal–Agent Model}
\label{tab:applications-principal-agent-model}
\begin{tabular}{llll}
\hline
& & \multicolumn{2}{c}{Agent's Private Information} \\ \cline{3-4}
Principal & Agent & Hidden Type & Hidden Action \\ \hline
Shareholders & Manager & Managerial skill & Effort, executive decisions \\ \hline
Manager & Employee & Job skill & Effort \\ \hline
Homeowner & Appliance repairer & Skill, severity of appliance malfunction & Effort, unnecessary repairs \\ \hline
Student & Tutor & Subject knowledge & Preparation, patience \\ \hline
Monopoly & Customer & Value for good & Care to avoid breakage \\ \hline
Health insurer & Insurance purchaser & Preexisting condition & Risky activity \\ \hline
Parent & Child & Moral fiber & Delinquency \\ \hline
\end{tabular}
-->

### 18.2.2 First, second, and third best

In a full-information environment, the principal could propose a contract to the agent that maximizes their joint surplus and captures all of this surplus for herself, leaving the agent with just enough surplus to make him indifferent between signing the contract or not. This outcome is called the *first best*, and the contract implementing this outcome is called the *first-best contract*. The first best is a theoretical benchmark that is unlikely to be achieved in practice because the principal is rarely fully informed. The outcome that maximizes the principal’s surplus subject to the constraint that the principal is less well informed than the agent is called the *second best*, and the contract that implements this outcome is called the *second-best contract*. Adding further constraints to the principal’s problem besides the informational constraint—for example, restricting contracts to some simple form such as constant per-unit prices—leads to the third best, the fourth best, and so on, depending on how many constraints are added.

Since this chapter is in the part of the book that examines market failures, we will be interested in determining how important a market failure is asymmetric information. Comparing the first to the second best will allow us to quantify the reduction in total welfare due to asymmetric information.

Also illuminating is a comparison of the second and third best. This comparison will indicate how surpluses are affected when moving from simple contracts in the third best to potentially quite sophisticated contracts in the second best. Of course, the principal’s surplus cannot decrease when she has access to a wider range of contracts with which to maximize her surplus. However, total welfare—the sum of the principal’s and agent’s surplus in a principal-agent model—may decrease. Figure 18.1 suggests why. In the example in panel (a) of the figure, the complex contract increases the total welfare “pie” that is divided between the principal and the agent. The principal likes the complex contract because it allows her to obtain a roughly constant share of a bigger pie. In panel (b), the principal likes the complex contract even though the total welfare pie is smaller with it than with the simple contract. The complex contract allows her to appropriate a larger slice at the expense of reducing the pie’s total size. The different cases in panels (a) and (b) will come up in the applications analyzed in subsequent sections.

![Figure 18.1](../images/chapter18/fig18-1-contracting-pie.png)

*Figure 18.1　The Contracting “Pie”*

The total welfare is the area of the circle (“pie”); the principal’s surplus is the area of the shaded region. In panel (a), the complex contract increases total welfare and the principal’s surplus along with it because she obtains a constant share. In panel (b), the principal offers the complex contract—even though this reduces total welfare—because the complex contract allows her to appropriate a larger share.

## 18.3 HIDDEN ACTIONS

The first of the two important models of asymmetric information is the hidden-action model, also sometimes called the moral hazard model in insurance and other contexts. The principal would like the agent to take an action that maximizes their joint surplus (and given that the principal makes the contract offer, she would like to appropriate most of the surplus for herself). In the application to the owner-manager relationship that we will study, the owner would like the manager whom she hires to show up during business hours and work diligently. In the application to the accident insurance, the insurance company would like the insured individual to avoid accidents. The agent’s actions may be unobservable to the principal. Observing the action may require the principal to monitor the agent at all times, and such monitoring may be prohibitively expensive. If the agent’s action is unobservable, then he will prefer to shirk, choosing an action to suit himself rather than the principal. In the owner-manager application, shirking might mean showing up late for work and slacking off while on the job; in the insurance example, shirking might mean taking more risk than the insurance company would like.

Although contracts cannot prevent shirking directly by tying the agent’s compensation to his action—because his action is unobservable—contracts can mitigate shirking by tying compensation to observable outcomes. In the owner-manager application, the relevant observable outcome might be the firm’s profit. The owner may be able to induce the manager to work hard by tying the manager’s pay to the firm’s profit, which depends on the manager’s effort. The insurance company may be able to induce the individual to take care by having him bear some of the cost of any accident.

Often, the principal is more concerned with the observable outcome than with the agent’s unobservable action anyway, so it seems the principal should do just as well by conditioning the contract on outcomes as on actions. The problem is that the outcome may depend in part on random factors outside of the agent’s control. In the owner-manager application, the firm’s profit may depend on consumer demand, which may depend on unpredictable economic conditions. In the insurance application, whether an accident occurs depends in part on the care taken by the individual but also on a host of other factors, including other people’s actions and acts of nature. Tying the agent’s compensation to partially random outcomes exposes him to risk. If the agent is risk averse, then this exposure causes disutility and requires the payment of a risk premium before he will accept the contract (see Chapter 7). In many applications, the principal is less risk averse and thus is a more efficient risk bearer than the agent. In the owner-manager application, the owner might be one of many shareholders who each hold only a small share of the firm in a diversified portfolio. In the insurance application, the company may insure a large number of agents, whose accidents are uncorrelated, and thus face little aggregate risk. If there were no issue of incentives, then the agent’s compensation should be independent of risky outcomes, completely insuring him against risk and shifting the risk to the efficient bearer: the principal. The second-best contract strikes the optimal balance between incentives and insurance, but it does not provide as strong incentives or as full insurance as the first-best contract.

In the following sections, we will study two specific applications of the hidden-action model. First, we will study employment contracts signed between a firm’s owners and a manager who runs the firm on behalf of the owners. Second, we will study contracts offered by an insurance company to insure an individual against accident risk.

## 18.4 OWNER-MANAGER RELATIONSHIP

Modern corporations may be owned by millions of dispersed shareholders who each own a small percentage of the corporation’s stock. The shareholders—who may have little expertise in the line of business and who may own too little of the firm individually to devote much attention to it—delegate the operation of the firm to a managerial team consisting of the chief executive officer (CEO) and other officers. We will simplify the setting and suppose that the firm has one representative owner and one manager. The owner, who plays the role of the principal in the model, offers a contract to the manager, who plays the role of the agent. The manager decides whether to accept the employment contract and, if so, how much effort $e \geq 0$ to exert. An increase in $e$ increases the firm’s gross profit (not including payments to the manager) but is personally costly to the manager.[1]

> **[Note 1]**　Besides effort, ($e$) could represent distasteful decisions such as firing unproductive workers.

Assume the firm’s gross profit $\pi_g$ takes the following simple form:

$$\pi_g = e + \varepsilon. \tag{18.1}$$

Gross profit is increasing in the manager’s effort $e$ and also depends on a random variable $\varepsilon$, which represents demand, cost, and other economic factors outside of the manager’s control. Assume that $\varepsilon$ is normally distributed with mean 0 and variance $\sigma^2$. The manager’s personal disutility (or cost) of undertaking effort $c(e)$ is increasing [$c'(e) > 0$] and convex [$c''(e) > 0$].

Let $s$ be the salary—which may depend on effort and/or gross profit, depending on what the owner can observe—offered as part of the contract between the owner and manager. Because the owner represents individual shareholders who each own a small share of the firm as part of a diversified portfolio, we will assume that she is risk neutral. Letting net profit $\pi_n$ equal gross profit minus payments to the manager,

$$\pi_n = \pi_g - s, \tag{18.2}$$

the risk-neutral owner wants to maximize the expected value of her net profit:

$$E(\pi_n) = E(e + \varepsilon - s) = e - E(s). \tag{18.3}$$

To introduce a trade-off between incentives and risk, we will assume the manager is risk averse; in particular, we assume the manager has a utility function with respect to salary whose constant absolute risk aversion parameter is $A > 0$. We can use the results from Example 7.3 to show that his expected utility is

$$E(U) = E(s) - \frac{A}{2}\operatorname{Var}(s) - c(e). \tag{18.4}$$

We will examine the optimal salary contract that induces the manager to take appropriate effort $e$ under different informational assumptions. We will study the first-best contract, when the owner can observe $e$ perfectly, and then the second-best contract, when there is asymmetric information about $e$.

### 18.4.1 First best (full-information case)

With full information, it is relatively easy to design an optimal salary contract. The owner can pay the manager a fixed salary $s^*$ if he exerts the first-best level of effort $e^*$ (which we will compute shortly) and nothing otherwise. The manager’s expected utility from the contract can be found by substituting the expected value [$E(s^*) = s^*$] and variance [$\operatorname{Var}(s^*) = 0$] of the fixed salary as well as the effort $e^*$ into Equation 18.4. For the manager to accept the contract, this expected utility must exceed what he would obtain from his next-best job offer:

$$E(U) = s^* - c(e^*) \geq 0, \tag{18.5}$$

where we have assumed for simplicity that he obtains 0 from his next-best job offer. In principal-agent models, a condition like Equation 18.5 is called a *participation constraint*, ensuring the agent’s participation in the contract.

The owner optimally pays the lowest salary satisfying Equation 18.5: $s^* = c(e^*)$. The owner’s net profit then is

$$E(\pi_n) = e^* - E(s^*) = e^* - c(e^*), \tag{18.6}$$

which is maximized for $e^*$ satisfying the first-order condition

$$c'(e^*) = 1. \tag{18.7}$$

At an optimum, the marginal cost of effort, $c'(e^*)$, equals the marginal benefit, 1.

### 18.4.2 Second best (hidden-action case)

If the owner can observe the manager’s effort, then she can implement the first best by simply ordering the manager to exert the first-best effort level. If she cannot observe effort, the contract cannot be conditioned on $e$. However, she can still induce the manager to exert some effort if the manager’s salary depends on the firm’s gross profit. The manager is given performance pay: The more the firm earns, the more the manager is paid.

Suppose the owner offers a salary to the manager that is linear in gross profit:

$$s(\pi_g) = a + b\pi_g, \tag{18.8}$$

where $a$ is the fixed component of salary and $b$ measures the slope, sometimes called the *power*, of the incentive scheme. If $b = 0$, then the salary is constant and, as we saw, provides no effort incentives. As $b$ increases toward 1, the incentive scheme provides increasingly powerful incentives. The fixed component $a$ can be thought of as the manager’s base salary and $b$ as the incentive pay in the form of stocks, stock options, and performance bonuses.

The owner-manager relationship can be viewed as a three-stage game. In the first stage, the owner sets the salary, which amounts to choosing $a$ and $b$. In the second stage, the manager decides whether or not to accept the contract. In the third stage, the manager decides how much effort to exert conditional on accepting the contract. We will solve for the subgame-perfect equilibrium of this game by using backward induction, starting with the manager’s choice of $e$ in the last stage and taking as given that the manager was offered salary scheme $a + b\pi_g$ and accepted it. Substituting from Equation 18.8 into Equation 18.4, the manager’s expected utility from the linear salary is

$$E(a + b\pi_g) - \frac{A}{2}\operatorname{Var}(a + b\pi_g) - c(e). \tag{18.9}$$

Reviewing a few facts about expectations and variances of a random variable will help us simplify Equation 18.9. First note that

$$E(a + b\pi_g) = E(a + be + b\varepsilon) = a + be + bE(\varepsilon) = a + be; \tag{18.10}$$

see Equation 2.165. Furthermore,

$$\operatorname{Var}(a + b\pi_g) = \operatorname{Var}(a + be + b\varepsilon) = b^2\operatorname{Var}(\varepsilon) = b^2\sigma^2; \tag{18.11}$$

see Equation 2.173. Therefore, Equation 18.9 reduces to

$$\text{manager’s expected utility} = a + be - \frac{Ab^2\sigma^2}{2} - c(e). \tag{18.12}$$

The first-order condition for the $e$ maximizing the manager’s expected utility yields

$$c'(e) = b. \tag{18.13}$$

Because $c(e)$ is convex, the marginal cost of effort $c'(e)$ is increasing in $e$. Hence, as shown in Figure 18.2, the higher is the power $b$ of the incentive scheme, the more effort $e$ the manager exerts. The manager’s effort depends only on the slope, $b$, and not on the fixed part, $a$, of his incentive scheme.

![Figure 18.2](../images/chapter18/fig18-2-effort-responds-incentives.png)

*Figure 18.2　Manager’s Effort Responds to Increased Incentives*

Because the manager’s marginal cost of effort, $c'(e)$, slopes upward, an increase in the power of the incentive scheme from $b_1$ to $b_2$ induces the manager to increase his effort from $e_1$ to $e_2$.

Now fold the game back to the manager’s second-stage choice of whether to accept the contract. The manager accepts the contract if his expected utility in Equation 18.12 is non-negative or, upon rearranging, if

$$a \geq c(e) + \frac{Ab^2\sigma^2}{2} - be. \tag{18.14}$$

The fixed part of the salary, $a$, must be high enough for the manager to accept the contract.

Next, fold the game back to the owner’s first-stage choice of the parameters $a$ and $b$ of the salary scheme. The owner’s objective is to maximize her expected surplus, which (upon substituting from Equation 18.10 into 18.3) is

$$\text{owner’s surplus} = e(1 - b) - a, \tag{18.15}$$

subject to two constraints. The first constraint (Equation 18.14) is that the manager must accept the contract in the second stage. As mentioned in the previous section, this is called a participation constraint. Although Equation 18.14 is written as an inequality, it is clear that the owner will keep lowering $a$ until the condition holds with equality, since $a$ does not affect the manager’s effort and since the owner does not want to pay the manager any more than necessary to induce him to accept the contract. The second constraint (Equation 18.13) is that the manager will choose $e$ to suit himself rather than the owner, who cannot observe $e$. This is called the *incentive compatibility constraint*. Substituting the constraints into Equation 18.15 allows us to express the owner’s surplus as a function only of the manager’s effort:

$$e - c(e) - \frac{A\sigma^2[c'(e)]^2}{2}. \tag{18.16}$$

The second-best effort $e^{**}$ satisfies the first-order condition

$$c'(e^{**}) = \frac{1}{1 + A\sigma^2 c''(e^{**})}. \tag{18.17}$$

The right-hand side of Equation 18.17 is also equal to the power $b^{**}$ of the incentive scheme in the second best, since $c'(e^{**}) = b^{**}$ by Equation 18.13.

Comparing Equation 18.17 to 18.7 shows $c'(e^{**}) < 1 = c'(e^*)$. But the convexity of $c(e)$ then implies $e^{**} < e^*$. The presence of asymmetric information leads to lower equilibrium effort. If the owner cannot specify $e$ in a contract, then she can induce effort only by tying the manager’s pay to firm profit; however, doing so introduces variation into his pay for which the risk-averse manager must be paid a risk premium. This risk premium (the third term in Equation 18.16) adds to the owner’s cost of inducing effort.

If effort incentives were not an issue, then the risk-neutral owner would be better-off bearing all risk herself and insuring the risk-averse manager against any fluctuations in profit by offering a constant salary, as we saw in the first-best problem. Yet if effort is unobservable then a constant salary will not provide any incentive to exert effort. The second-best contract trades off the owner’s desire to induce high effort (which would come from setting $b$ close to 1) against her desire to insure the risk-averse manager against variations in his salary (which would come from setting $b$ close to 0). Hence the resulting value of $b^{**}$ falls somewhere between 0 and 1.

In short, the fundamental trade-off in the owner-manager relationship is between incentives and insurance. The more risk averse is the manager (i.e., the higher is $A$), the more important is insurance relative to incentives. The owner insures the manager by reducing the dependence of his salary on fluctuating profit, reducing $b^{**}$ and therefore $e^{**}$. For the same reason, the more that profit varies owing to factors outside of the manager’s control (i.e., the higher is $\sigma^2$), the lower is $b^{**}$ and $e^{**}$.[2]

> **[Note 2]**　A study has confirmed that CEOs and other top executives receive more powerful incentives if they work for firms with less volatile stock prices. See R. Aggarwal and A. Samwick, “The Other Side of the Trade-off: The Impact of Risk on Executive Compensation,” *Journal of Political Economy* 107 (1999): 65–105.

**Example 18.1　Owner-Manager Relationship**

As a numerical example of some of these ideas, suppose the manager’s cost of effort has the simple form $c(e) = e^2/2$ and suppose $\sigma^2 = 1$.

**First best.** The first-best level of effort satisfies $c'(e^*) = e^* = 1$. A first-best contract specifies that the manager exerts first-best effort $e^* = 1$ in return for a fixed salary of $1/2$, which leaves the manager indifferent between accepting the contract and pursuing his next-best available job (which we have assumed provides him with utility 0). The owner’s net profit equals $1/2$.

**Second best.** The second-best contract depends on the degree of the manager’s risk aversion measured by $A$. Suppose first that $A = 1$.[3] Then, by Equation 18.17, the second-best level of effort is $e^{**} = 1/2$, and $b^{**} = 1/2$ as well. To compute the fixed part $a^{**}$ of the manager’s salary, recall that Equation 18.14 holds as an equality in the second best and substitute the variables computed so far, yielding $a^{**} = 0$. The manager receives no fixed pay but does receive incentive pay equal to 50 cents for every dollar of gross profit. Substituting the variables computed into Equation 18.15, we see that the owner’s expected net profit is $1/4$.

> **[Note 3]**　To make the calculations easier, we have scaled $A$ up from its more realistic values in Chapter 7 and have rescaled several other parameters as well.

Now suppose $A = 2$, so that the manager is more risk averse. The second-best effort decreases to $e^{**} = 1/3$, and $b^{**}$ decreases to $1/3$ as well. The fixed part of the manager’s salary increases to $a^{**} = 1/18$. The owner’s expected net profit decreases to $1/6$.

**Empirical evidence.** In an influential study of performance pay, Jensen and Murphy estimated that $b = 0.003$ for top executives in a sample of large U.S. firms, which is orders of magnitude smaller than the values of $b^{**}$ we just computed.[4] The fact that real-world incentive schemes are less sensitive to performance than theory would indicate is a puzzle for future research to unravel.

> **[Note 4]**　M. Jensen and K. Murphy, “Performance Pay and Top-Management Incentives,” *Journal of Political Economy* 98 (1990): 5–64.

**QUERY:** How would the analysis change if the owners did not perfectly observe gross profit but instead depended on the manager for a self-report? Could this explain the puzzle that top executives’ incentives are unexpectedly low-powered?

### 18.4.3 Comparison to standard model of the firm

It is natural to ask how the results with hidden information about the manager’s action compare to the standard model of a perfectly competitive market with no asymmetric information. First, the presence of hidden information raises a possibility of shirking and inefficiency that is completely absent in the standard model. The manager does not exert as much effort as he would if effort were observable. Even if the owner does as well as she can in the presence of asymmetric information to provide incentives for effort, she must balance the benefits of incentives against the cost of exposing the manager to too much risk.

Second, although the manager can be regarded as an input like any other (capital, labor, materials, and so forth) in the standard model, he becomes a unique sort of input when his actions are hidden information. It is not enough to pay a fixed unit price for this input as a firm would the rental rate for capital or the market price for materials. How productive the manager is depends on how his compensation is structured. The same can be said for any sort of labor input: Workers may shirk on the job unless monitored or given incentives not to shirk.

## 18.5 MORAL HAZARD IN INSURANCE

Another important context in which hidden actions lead to inefficiencies is the market for insurance. Individuals can take a variety of actions that influence the probability that a risky event will occur. Car owners can install alarms to deter theft; consumers can eat healthier foods to prevent illness. In these activities, utility-maximizing individuals will pursue risk reduction up to the point at which marginal gains from additional precautions are equal to the marginal cost of these precautions.

In the presence of insurance coverage, however, this calculation may change. If a person is fully insured against losses, then he or she will have a reduced incentive to undertake costly precautions, which may increase the likelihood of a loss occurring. In the automobile insurance case, for example, a person who has a policy that covers theft may not bother to install a car alarm. This behavioral response to insurance coverage is termed moral hazard.

**DEFINITION　Moral hazard.** The effect of insurance coverage on an individual’s precautions, which may change the likelihood or size of losses.

The use of the term “moral” to describe this response is perhaps unfortunate. There is nothing particularly “immoral” about the behavior being described, since individuals are simply responding to the incentives they face. In some applications, this response might even be desirable. For example, people with medical insurance may be encouraged to seek early treatment because the insurance reduces their out-of-pocket cost of medical care. But, because insurance providers may find it costly to measure and evaluate such responses, moral hazard may have important implications for the allocation of resources. To examine these, we need a model of utility-maximizing behavior by insured individuals.

### 18.5.1 Mathematical model

Suppose a risk-averse individual faces the possibility of incurring a loss ($l$) that will reduce his initial wealth ($W_0$). The probability of loss is $\pi$. An individual can reduce $\pi$ by spending more on preventive measures ($e$).[5] Let $U(W)$ be the individual’s utility given wealth $W$.

> **[Note 5]**　For consistency, we use the same variable $e$ as we did for managerial effort. In this context, since $e$ is subtracted from the individual’s wealth, $e$ should be thought of as either a direct expenditure or the monetary equivalent of the disutility of effort.

An insurance company (here playing the role of principal) offers an insurance contract involving a payment $x$ to the individual if a loss occurs. The premium for this coverage is $p$. If the individual takes the coverage, then his wealth in state 1 (no loss) and state 2 (loss) are

$$\begin{aligned} W_1 &= W_0 - e - p, \\ W_2 &= W_0 - e - p - l + x, \end{aligned} \tag{18.18}$$

and his expected utility is

$$(1 - \pi)U(W_1) + \pi U(W_2). \tag{18.19}$$

The risk-neutral insurance company’s objective is to maximize expected profit:

$$\text{expected insurance profit} = p - \pi x. \tag{18.20}$$

### 18.5.2 First-best insurance contract

In the first-best case, the insurance company can perfectly monitor the agent’s precautionary effort $e$. It sets $e$ and the other terms of the insurance contract ($x$ and $p$) to maximize its expected profit subject to the participation constraint that the individual accepts the contract:

$$(1 - \pi)U(W_1) + \pi U(W_2) \geq \overline{U}, \tag{18.21}$$

where $\overline{U}$ is the highest utility the individual can attain in the absence of insurance. It is clear that the insurance company will increase the premium until the participation constraint holds with equality. Thus, the first-best insurance contract is the solution to a maximization problem subject to an equality constraint, which we can use Lagrange methods to solve. The associated Lagrangian is

$$\mathcal{L} = p - \pi x + \lambda[(1 - \pi)U(W_1) + \pi U(W_2) - \overline{U}]. \tag{18.22}$$

The first-order conditions are

$$0 = \frac{\partial\mathcal{L}}{\partial p} = 1 - \lambda[(1 - \pi)U'(W_0 - e - p) + \pi U'(W_0 - e - p - l + x)], \tag{18.23}$$

$$0 = \frac{\partial\mathcal{L}}{\partial x} = -\pi + \lambda\pi U'(W_0 - e - p - l + x), \tag{18.24}$$

$$\begin{aligned} 0 = \frac{\partial\mathcal{L}}{\partial e} &= -\frac{\partial\pi}{\partial e}x - \lambda\{(1 - \pi)U'(W_0 - e - p) + \pi U'(W_0 - e - p - l + x) \\ &\quad + \frac{\partial\pi}{\partial e}[U(W_0 - e - p) - U(W_0 - e - p - l + x)]\}. \end{aligned} \tag{18.25}$$

These conditions may seem complicated, but they have simple implications. Equations 18.23 and 18.24 together imply

$$\begin{aligned} \frac{1}{\lambda} &= (1 - \pi)U'(W_0 - e - p) + \pi U'(W_0 - e - p - l + x) \\ &= U'(W_0 - e - p - l + x), \end{aligned} \tag{18.26}$$

which in turn implies $x = l$. This is the familiar result that the first best involves full insurance. Substituting for $\lambda$ from Equation 18.26 into Equation 18.25 and noting $x = l$, we have

$$-\frac{\partial\pi}{\partial e}l = 1. \tag{18.27}$$

At an optimum, the marginal social benefit of precaution (the reduction in the probability of a loss multiplied by the amount of the loss) equals the marginal social cost of precaution (which here is just 1). In sum, the first-best insurance contract provides the individual with full insurance but requires him to choose the socially efficient level of precaution.

### 18.5.3 Second-best insurance contract

To obtain the first best, the insurance company would need to monitor the insured individual to ensure that the person was constantly taking the first-best level of precaution, $e^*$. In the case of insurance for automobile accidents, the company would have to make sure that the driver never exceeds a certain speed, always keeps alert, and never drives while talking on his cell phone, for example. Even if a black-box recorder could be installed to constantly track the car’s speed, it would still be impossible to monitor the driver’s alertness. Similarly, for health insurance, it would be impossible to watch everything the insured party eats to make sure he doesn’t eat anything unhealthy.

Assume for simplicity that the insurance company cannot monitor precaution $e$ at all, so that $e$ cannot be specified by the contract directly. This second-best problem is similar to the first-best except that a new constraint must to be added: an incentive compatibility constraint specifying that the agent is free to choose the level of precaution that suits him and maximizes his expected utility,

$$(1 - \pi)U(W_1) + \pi U(W_2). \tag{18.28}$$

Unlike the first best, the second-best contract will typically not involve full insurance. Under full insurance, $x = l$ and (as Equation 18.18 shows) $W_1 = W_2$. But then the insured party’s expected utility from Equation 18.28 is

$$U(W_1) = U(W_0 - e - p), \tag{18.29}$$

which is maximized by choosing the lowest level of precaution possible, $e = 0$.

To induce the agent to take precaution, the company should provide him only partial insurance. Exposing the individual to some risk induces him to take at least some precaution. The company will seek to offer just the right level of partial insurance: not too much insurance (else the agent’s precaution drops too low) and not too little insurance (else the agent would not be willing to pay much in premiums). The principal faces the same trade-off in this insurance example as in the owner-manager relationship studied previously: incentives versus insurance.

The solution for the optimal second-best contract is quite complicated, given the general functional forms for utility that we are using.[6] Example 18.2 provides some further practice on the moral hazard problem with specific functional forms.

> **[Note 6]**　For more analysis see S. Shavell, “On Moral Hazard and Insurance,” *Quarterly Journal of Economics* (November 1979): 541–62.

**Example 18.2　Insurance and Precaution against Car Theft**

In Example 7.2 we examined the decision by a driver endowed with <span>&#36;</span>100,000 of wealth to purchase insurance against the theft of a <span>&#36;</span>20,000 car. Here we reexamine the market for theft insurance when he can also take the precaution of installing a car alarm that costs <span>&#36;</span>1,750 and that reduces the probability of theft from 0.25 to 0.15.

**No insurance.** In the absence of insurance, the individual can decide either not to install the alarm, in which case (as we saw from Example 7.2) his expected utility is 11.45714, or to install the alarm, in which case his expected utility is

$$0.85\ln(100,000 - 1,750) + 0.15\ln(100,000 - 1,750 - 20,000) = 11.46113. \tag{18.30}$$

He prefers to install the device.

**First best.** The first-best contract maximizes the insurance company’s profit given that it requires the individual to install an alarm and can costlessly verify whether the individual has complied. The first-best contract provides full insurance, paying the full <span>&#36;</span>20,000 if the car is stolen. The highest premium $p$ that the company can charge leaves the individual indifferent between accepting the full-insurance contract and going without insurance:

$$\ln(100,000 - 1,750 - p) = 11.46113. \tag{18.31}$$

Solving for $p$ yields

$$98,250 - p = e^{11.46113}, \tag{18.32}$$

implying that $p = 3,298$. (Note that the $e$ in Equation 18.32 is the number 2.7818 . . . , not the individual’s precaution.) The company’s profit equals the premium minus the expected payout: $3,298 - (0.15 \times 20,000) = 298$.

**Second best.** If the company cannot monitor whether the individual has installed an alarm, then it has two choices. It can induce him to install the alarm by offering only partial insurance, or it can disregard the alarm and provide him with full insurance.

If the company offers full insurance, then the individual will certainly save the <span>&#36;</span>1,750 by not installing the alarm. The highest premium that the company can charge him solves

$$\ln(100,000 - p) = 11.46113, \tag{18.33}$$

implying that $p = 5,048$. The company’s profit is then $5,048 - (0.25 \times 20,000) = 48$.

On the other hand, the company can induce the individual to install the alarm if it reduces the payment after theft from the full <span>&#36;</span>20,000 down to <span>&#36;</span>3,374 and lowers the premium to <span>&#36;</span>602. (These second-best contractual terms were computed by the authors using numerical methods; we will forgo the complicated computations and just take these terms as given.) Let’s check that the individual would indeed want to install the alarm. His expected utility if he accepts the contract and installs the alarm is

$$\begin{aligned} &0.85\ln(100,000 - 1,750 - 602) \\ &\quad + 0.15\ln(100,000 - 1,750 - 602 - 20,000 + 3,374) = 11.46113, \end{aligned} \tag{18.34}$$

the same as if he accepts the contract and does not install the alarm:

$$\begin{aligned} &0.75\ln(100,000 - 602) \\ &\quad + 0.25\ln(100,000 - 602 - 20,000 + 3,374) = 11.46113, \end{aligned} \tag{18.35}$$

also the same as he obtains if he goes without insurance. So he weakly prefers to accept the contract and install the alarm. The insurance company’s profit is $602 - (0.15 \times 3,374) = 96$. Thus, partial insurance is more profitable than full insurance when the company cannot observe precaution.

**QUERY:** What is the most that the insurance company would be willing to spend in order to monitor whether the individual has installed an alarm?

### 18.5.4 Competitive insurance market

So far in this chapter we have studied insurance using the same principal-agent framework as we used to study the owner-manager relationship. In particular, we have assumed that a monopoly insurance company (principal) makes a take-it-or-leave-it offer to the individual (agent). This is a different perspective than in Chapter 7, where we implicitly assumed that insurance is offered at fair rates—that is, at a premium that just covers the insurer’s expected payouts for losses. Fair insurance would arise in a perfectly competitive insurance market.

With competitive insurers, the first best maximizes the insurance customer’s expected utility given that the contract can specify his precaution level. The second best maximizes the customer’s expected utility under the constraint that his precaution level must be induced by having the contract offer only partial insurance.

Our conclusions about the moral hazard problem remain essentially unchanged when moving from a monopoly insurer to perfect competition. The first best still involves full insurance and a precaution level satisfying Equation 18.27. The second best still involves partial insurance and a moderate level of precaution. The main difference is in the distribution of surplus: Insurance companies no longer earn positive profits, since the extra surplus now accrues to the individual.

**Example 18.3　Competitive Theft Insurance**

Return to Example 18.2, but now assume that car theft insurance is sold by perfectly competitive companies rather than by a monopolist.

**First best.** If companies can costlessly verify whether or not the individual has installed an alarm, then the first-best contract requires him to install the alarm and fully insures him for a premium of 3,000. This is a fair insurance premium because it equals the expected payout for a loss: $3,000 = 0.15 \times 20,000$. Firms earn zero profit at this fair premium. The individual’s expected utility increases to 11.46426 from the 11.46113 of Example 18.2.

**Second best.** Suppose now that insurance companies cannot observe whether the individual has installed an alarm. The second-best contract is similar to that computed in Example 18.2 except that the <span>&#36;</span>96 earned by the monopoly insurer is effectively transferred back to the customer in the form of a reduced premium charged by competing insurers. The equilibrium premium is $p = 506$ and the payment for loss is $x = 3,374$.

**QUERY:** Which case—monopoly or perfect competition—best describes the typical insurance market? Which types of insurance (car, health, life, disability) and which countries do you think have more competitive markets?

## 18.6 HIDDEN TYPES

Next we turn to the other leading variant of principal-agent model: the model of hidden types. Whereas in the hidden-action model the agent has private information about a choice he has made, in the hidden-type model he has private information about an innate characteristic he cannot choose. For example, a student’s type may be his innate intelligence as opposed to an action such as the effort he expends in studying for an exam.

At first glance, it is not clear why there should be a fundamental economic difference between hidden types and hidden actions that requires us to construct a whole new model (and devote a whole new section to it). The fundamental economic difference is this: In a hidden-type model, the agent has private information before signing a contract with the principal; in a hidden-action model, the agent obtains private information afterward.

Having private information before signing the contract changes the game between the principal and the agent. In the hidden-action model, the principal shares symmetric information with the agent at the contracting stage and so can design a contract that extracts all of the agent’s surplus. In the hidden-type model, the agent’s private information at the time of contracting puts him in a better position. There is no way for the principal to extract all the surplus from all types of agents. A contract that extracts all the surplus from the “high” types (those who benefit more from a given contract) would provide the “low” types with negative surplus, and they would refuse to sign it. The principal will try to extract as much surplus as possible from agents through clever contract design. She will even be willing to shrink the size of the contracting pie, sacrificing some joint surplus in order to obtain a larger share for herself [as in panel (b) of Figure 18.1].

To extract as much surplus as possible from each type while ensuring that low types are not “scared off,” the principal will offer a contract in the form of a cleverly designed menu that includes options targeted to each agent type. The menu of options will be more profitable for the principal than a contract with a single option, but the principal will still not be able to extract all the surplus from all agent types. Since the agent’s type is hidden, he cannot be forced to select the option targeted at his type but is free to select any of the options, and this ability will ensure that the high types always end up with positive surplus.

To make these ideas more concrete, we will study two applications of the hidden-type model that are important in economics. First we will study the optimal nonlinear pricing problem, and then we will study private information in insurance.

## 18.7 NONLINEAR PRICING

In the first application of the hidden-type model, we consider a monopolist (the principal) who sells to a consumer (the agent) with private information about his own valuation for the good. Rather than allowing the consumer to purchase any amount he wants at a constant price per unit, the monopolist offers the consumer a nonlinear price schedule. The nonlinear price schedule is a menu of different-sized bundles at different prices, from which the consumer makes his selection. In such schedules, the larger bundle generally sells for a higher total price but a lower per-unit price than a smaller bundle.

Our approach builds on the analysis of second-degree price discrimination in Chapter 14. Here we analyze general nonlinear pricing schedules, the most general form of second-degree price discrimination. (In the earlier chapter, we limited our attention to a simpler form of second-degree price discrimination involving two-part tariffs.) The linear, two-part, and general nonlinear pricing schedules are plotted in Figure 18.3. The figure graphs the total tariff—the total cost to the consumer of buying $q$ units—for the three different schedules. Basic and intermediate economics courses focus on the case of a constant per-unit price, which is called a linear pricing schedule. The linear pricing schedule is graphed as a straight line that intersects the origin (because nothing needs to be paid if no units are purchased). The two-part tariff is also a straight line, but its intercept—reflecting the fixed fee—is above the origin. The darkest curve is a general nonlinear pricing schedule.

![Figure 18.3](../images/chapter18/fig18-3-pricing-schedules.png)

*Figure 18.3　Shapes of Various Pricing Schedules*

The graph shows the shape of three different pricing schedules. Thicker curves are more complicated pricing schedules and so represent more sophisticated forms of second-degree price discrimination.

Examples of nonlinear pricing schedules include a coffee shop selling three different sizes—say, a small (8-ounce) cup for <span>&#36;</span>1.50, a medium (12-ounce) cup for <span>&#36;</span>1.80, and a large (16-ounce) cup for <span>&#36;</span>2.00. Although larger cups cost more in total, they cost less per ounce (18.75 cents per ounce for the small, 15 for the medium, and 12.5 for the large). The consumer does not have the choice of buying as much coffee as he wants at a given per-ounce price; instead he must pick one of these three menu options, each specifying a particular bundled quantity. In other examples, the “$q$” that is bundled in a menu item is the *quality* of a single unit of the product rather than the *quantity* or number of units. For example, an airline ticket involves a single unit (i.e., a single flight) whose quality varies depending on the class of the ticket, which ranges from first class, with fancy drinks and meals and plush seats offering plenty of leg room, to coach class, with peanuts for meals and small seats having little leg room.

### 18.7.1 Mathematical model

To understand the economic principles involved in nonlinear pricing, consider a formal model in which a single consumer obtains surplus

$$U = \theta v(q) - T \tag{18.36}$$

from consuming a bundle of $q$ units of a good for which he pays a total tariff of $T$. The first term in the consumer’s utility function, $\theta v(q)$, reflects the consumer’s benefit from consumption. Assume $v'(q) > 0$ and $v''(q) < 0$, implying that the consumer prefers more of the good to less but that the marginal benefit of more units is decreasing. The consumer’s type is given by $\theta$, which can be high ($\theta_H$) with probability $\beta$ and low ($\theta_L$) with probability $1 - \beta$. The high type enjoys consuming the good more than the low type: $0 < \theta_L < \theta_H$. The total tariff $T$ paid by the consumer for the bundle is subtracted from his benefit to compute his net surplus.

For simplicity, we are assuming that there is a single consumer in the market. The analysis would likewise apply to markets with many consumers, a proportion $\beta$ of which are high types and $1 - \beta$ of which are low types. The only complication in extending the model to many consumers is that we would need to assume that consumers cannot divide bundles into smaller packages for resale among themselves. (Of course, such repackaging would be impossible for a single unit of the good involving a bundle of quality; and reselling may be impossible even for quantity bundles if the costs of reselling are prohibitive.)

Suppose the monopolist has a constant marginal and average cost $c$ of producing a unit of the good. Then the monopolist’s profit from selling a bundle of $q$ units for a total tariff of $T$ is

$$\Pi = T - cq. \tag{18.37}$$

### 18.7.2 First-best nonlinear pricing

In the first-best case, the monopolist can observe the consumer’s type $\theta$ before offering him a contract. The monopolist chooses the contract terms $q$ and $T$ to maximize her profit subject to Equation 18.37 and subject to a participation constraint that the consumer accepts the contract. Setting the consumer’s utility to 0 if he rejects the contract, the participation constraint may be written as

$$\theta v(q) - T \geq 0. \tag{18.38}$$

The monopolist will choose the highest value of $T$ satisfying the participation constraint: $T = \theta v(q)$. Substituting this value of $T$ into the monopolist’s profit function yields

$$\theta v(q) - cq. \tag{18.39}$$

Taking the first-order condition and rearranging provides a condition for the first-best quantity:

$$\theta v'(q) = c. \tag{18.40}$$

This equation is easily interpreted. In the first best, the marginal social benefit of increased quantity on the left-hand side [the consumer’s marginal private benefit, $\theta v'(q)$] equals the marginal social cost on the right-hand side [the monopolist’s marginal cost, $c$].

The first-best quantity offered to the high type ($q_H^*$) satisfies Equation 18.40 for $\theta = \theta_H$, and that offered to the low type ($q_L^*$) satisfies the equation for $\theta = \theta_L$. The tariffs are set so as to extract all the type’s surplus. The first best for the monopolist is identical to what we termed first-degree price discrimination in Chapter 14.

It is instructive to derive the monopolist’s first best in a different way, using methods similar to those used to solve the consumer’s utility maximization problem in Chapter 4. The contract ($q$, $T$) can be thought of as a bundle of two different “goods” over which the monopolist has preferences. The monopolist regards $T$ as a good (more money is better than less) and $q$ as a bad (higher quantity requires higher production costs). Her indifference curve (actually an isoprofit curve) over ($q$, $T$) combinations is a straight line with slope $c$. To see this, note that the slope of the monopolist’s indifference curve is her marginal rate of substitution:

$$MRS = -\frac{\partial\Pi/\partial q}{\partial\Pi/\partial T} = -\frac{(-c)}{1} = c. \tag{18.41}$$

The monopolist’s indifference curves are drawn as dashed lines in Figure 18.4. Because $q$ is a bad for the monopolist, her indifference curves are higher as one moves toward the upper left.

![Figure 18.4](../images/chapter18/fig18-4-first-best-nonlinear-pricing.png)

*Figure 18.4　First-Best Nonlinear Pricing*

The consumer’s indifference curves over the bundle of contractual terms are drawn as solid lines (the thicker one for the high type and thinner for the low type); the monopolist’s isoprofits are drawn as dashed lines. Point A is the first-best contract option offered to the high type, and point B is that offered to the low type.

Figure 18.4 also draws indifference curves for the two consumer types: the high type’s (labeled $U_H^0$) and the low type’s (labeled $U_L^0$). Because $T$ is a bad for consumers, higher indifference curves for both types of consumer are reached as one moves toward the lower right. The $U_H^0$ indifference curve for the high type is special because it intersects the origin, implying that the high type gets the same surplus as if he didn’t sign the contract at all. The first-best contract offered by the monopolist to the high type is point $A$, at which the highest indifference curve for the monopolist still intersects the high type’s $U_H^0$ indifference curve and thus still provides the high type with non-negative surplus. This is a point of tangency between the contracting parties’ indifference curves—that is, a point at which the indifference curves have the same slope. The monopolist’s indifference curves have slope $c$ everywhere, as we saw in Equation 18.41. The slope of type $\theta$’s indifference curve is the marginal rate of substitution:

$$MRS = \frac{\partial U/\partial q}{\partial U/\partial T} = -\frac{\theta v'(q)}{-1} = \theta v'(q). \tag{18.42}$$

Equating the slopes gives the same condition for the first best as we found in Equation 18.40 (marginal social benefit equals marginal social cost of an additional unit). The same arguments imply that point $B$ is the first-best contract offered to the low type, and we can again verify that Equation 18.40 is satisfied there.

To summarize, the first-best contract offered to each type specifies a quantity ($q_H^*$ or $q_L^*$, respectively) that maximizes social surplus given the type of consumer and a tariff ($T_H^*$ or $T_L^*$, respectively) that allows the monopolist to extract all of the type’s surplus.

### 18.7.3 Second-best nonlinear pricing

Now suppose that the monopolist does not observe the consumer’s type when offering him a contract but knows only the distribution ($\theta = \theta_H$ with probability $\beta$ and $\theta = \theta_L$ with probability $1 - \beta$). As Figure 18.5 shows, the first-best contract would no longer “work” because the high type obtains more utility (moving from the indifference curve labeled $U_H^0$ to the one labeled $U_H^2$) by choosing the bundle targeted to the low type ($B$) rather than the bundle targeted to him ($A$). In other words, choosing $A$ is no longer incentive compatible for the high type. To keep the high type from choosing $B$, the monopolist must reduce the high type’s tariff, offering $C$ instead of $A$.

![Figure 18.5](../images/chapter18/fig18-5-first-best-not-incentive-compatible.png)

*Figure 18.5　First Best Not Incentive Compatible*

The first-best contract, involving points $A$ and $B$, is not incentive compatible if the consumer has private information about his type. The high type can reach a higher indifference curve by choosing the bundle ($B$) that is targeted at the low type. To keep him from choosing $B$, the monopolist must reduce the high type’s tariff by replacing bundle $A$ with $C$.

The substantial reduction in the high type’s tariff (indicated by the downward-pointing arrow) puts a big dent in the monopolist’s expected profit. The monopolist can do better than offering the menu of contracts ($B$, $C$): She can distort the low type’s bundle in order to make it less attractive to the high type. Then the high type’s tariff need not be reduced as much to keep him from choosing the wrong bundle. Figure 18.6 shows how this new contract would work. The monopolist reduces the quantity in the low type’s bundle (while reducing the tariff so that the low type stays on his $U_L^0$ indifference curve and thus continues to accept the contract), offering bundle $D$ rather than $B$. The high type obtains less utility from $D$ than $B$, as $D$ reaches only his $U_H^1$ indifference curve and is short of his $U_H^2$ indifference curve. To keep the high type from choosing $D$, the monopolist need only lower the high type’s tariff by the amount given by the vertical distance between $A$ and $E$ rather than all the way down to $C$.

![Figure 18.6](../images/chapter18/fig18-6-second-best-nonlinear-pricing.png)

*Figure 18.6　Second-Best Nonlinear Pricing*

The second-best contract is indicated by the circled points $D$ and $E$. Relative to the incentive-compatible contract found in Figure 18.5 (points $B$ and $C$), the second-best contract distorts the low type’s quantity (indicated by the move from $B$ to $D$) in order to make the low type’s bundle less attractive to the high type. This allows the principal to charge tariff to the high type (indicated by the move from $C$ to $E$).

Relative to ($B$, $C$), the second-best menu of contracts ($D$, $E$) trades off a distortion in the low type’s quantity (moving from the first-best quantity in $B$ to the lower quantity in $D$ and destroying some social surplus in the process) against an increase in the tariff that can be extracted from the high type in moving from $C$ to $E$. An attentive student might wonder why the monopolist would want to make this trade-off. After all, the monopolist must reduce the low type’s tariff in moving from $B$ to $D$ or else the low type would refuse to accept the contract. How can we be sure that this reduction in the low type’s tariff doesn’t more than offset any increase in the high type’s tariff? The reason is that a reduction in quantity harms the high type more than it does the low type. As Equation 18.42 shows, the consumer’s marginal rate of substitution between contractual terms (quantity and tariff) depends on his type $\theta$ and is higher for the high type. Since the high type values quantity more than does the low type, the high type would pay more to avoid the decrease in quantity in moving from $B$ to $D$ than would the low type.

Further insight can be gained from an algebraic characterization of the second best. The second-best contract is a menu that targets bundle ($q_H$, $T_H$) at the high type and ($q_L$, $T_L$) at the low type. The contract maximizes the monopolist’s expected profit,

$$\beta(T_H - cq_H) + (1 - \beta)(T_L - cq_L), \tag{18.43}$$

subject to four constraints:

$$\theta_L v(q_L) - T_L \geq 0, \tag{18.44}$$

$$\theta_H v(q_H) - T_H \geq 0, \tag{18.45}$$

$$\theta_L v(q_L) - T_L \geq \theta_L v(q_H) - T_H, \tag{18.46}$$

$$\theta_H v(q_H) - T_H \geq \theta_H v(q_L) - T_L. \tag{18.47}$$

The first two are participation constraints for the low and high type of consumer, ensuring that they accept the contract rather than forgoing the monopolist’s good. The last two are incentive compatibility constraints, ensuring that each type chooses the bundle targeted to him rather than the other type’s bundle.

As suggested by the graphical analysis in Figure 18.6, only two of these constraints play a role in the solution. The most important constraint was to keep the high type from choosing the low type’s bundle; this is Equation 18.47 (incentive compatibility constraint for the high type). The other relevant constraint was to keep the low type on his $U_L^0$ indifference curve to prevent him from rejecting the contract; this is Equation 18.44 (participation constraint for the low type). Hence, Equations 18.44 and 18.47 hold with equality in the second best.

The other two constraints can be ignored, as can be seen in Figure 18.6. The high type’s second-best bundle $E$ puts him on a higher indifference curve ($U_H^1$) than if he rejects the contract ($U_H^0$), so the high type’s participation constraint (Equation 18.45) can be safely ignored. The low type would be on a lower indifference curve if he chose the high type’s bundle ($E$) rather than his own ($D$), so the low type’s incentive compatibility constraint (Equation 18.46) can also be safely ignored.

Treating Equations 18.44 and 18.47 as equalities and using them to solve for $T_L$ and $T_H$ yields

$$T_L = \theta_L v(q_L) \tag{18.48}$$

and

$$\begin{aligned} T_H &= \theta_H[v(q_H) - v(q_L)] + T_L \\ &= \theta_H[v(q_H) - v(q_L)] + \theta_L v(q_L). \end{aligned} \tag{18.49}$$

By substituting these expressions for $T_L$ and $T_H$ into the monopolist’s objective function (Equation 18.39), we convert a complicated maximization problem with four inequality constraints into the simpler unconstrained problem of choosing $q_L$ and $q_H$ to maximize

$$\beta\{\theta_H[v(q_H) - v(q_L)] + \theta_L v(q_L) - cq_H\} + (1 - \beta)[\theta_L v(q_L) - cq_L]. \tag{18.50}$$

The low type’s quantity satisfies the first-order condition with respect to $q_L$, which (upon considerable rearranging) yields

$$\theta_L v'(q_L^{**}) = c + \frac{\beta(\theta_H - \theta_L)v'(q_L^{**})}{1 - \beta}. \tag{18.51}$$

The last term is clearly positive, and thus the equation implies that $\theta_L v'(q_L^{**}) > c$, whereas $\theta_L v'(q_L^*) = c$ in the first best. Since $v(q)$ is concave, we see that the second-best quantity is lower than the first best, verifying the insight from our graphical analysis that the low type’s quantity is distorted downward in the second best to extract surplus from the high type.

The high type’s quantity satisfies the first-order condition from the maximization of Equation 18.43 with respect to $q_H$; upon rearranging, this yields

$$\theta_H v'(q_H^{**}) = c. \tag{18.52}$$

This condition is identical to the first best, implying that there is no distortion of the high type’s quantity in the second best. There is no reason to distort the high type’s quantity because there is no higher type from whom to extract surplus. The result that the highest type is offered an efficient contract is often referred to as “no distortion at the top.”

Returning to the low type’s quantity, how much the monopolist distorts this quantity downward depends on the probabilities of the two consumer types or—equivalently, in a model with many consumers—on the relative proportions of the two types. If there are many low types ($\beta$ is low), then the monopolist would not be willing to distort the low type’s quantity very much, because the loss from this distortion would be substantial and there would be few high types from whom additional surplus could be extracted. The more the high types (the higher is $\beta$), the more the monopolist is willing to distort the low type’s quantity downward. Indeed, if there are enough high types, the monopolist may decide not to serve the low types at all and just offer one bundle that would be purchased by the high types. This would allow the monopolist to squeeze all the surplus from the high types because they would have no other option.

**Example 18.4　Monopoly Coffee Shop**

The college has a single coffee shop whose marginal cost is 5 cents per ounce of coffee. The representative customer is equally likely to be a coffee hound (high type with $\theta_H = 20$) or a regular Joe (low type with $\theta_L = 15$). Assume $v(q) = 2\sqrt{q}$.

**First best.** Substituting the functional form $v(q) = 2\sqrt{q}$ into the condition for first-best quantities [$\theta v'(q) = c$] and rearranging, we have $q = (\theta/c)^2$. Therefore, $q_L^* = 9$ and $q_H^* = 16$. The tariff extracts all of each type’s surplus [$T = \theta v(q)$], here implying that $T_L^* = 90$ and $T_H^* = 160$. The shop’s expected profit is

$$\frac{1}{2}(T_H^* - cq_H^*) + \frac{1}{2}(T_L^* - cq_L^*) = 62.5 \tag{18.53}$$

cents per customer. The first best can be implemented by having the owner sell a 9-ounce cup for 90 cents to the low type and a 16-ounce cup for <span>&#36;</span>1.60 to the high type. (Somehow the barista can discern the customer’s type just by looking at him as he walks in the door.)

**Incentive compatibility when types are hidden.** The first best is not incentive compatible if the barista cannot observe the customer’s type. The high type obtains no surplus from the 16-ounce cup sold at <span>&#36;</span>1.60. If he instead paid 90 cents for the 9-ounce cup, he would obtain a surplus of $\theta_H v(9) - 90 = 30$ cents. Keeping the same cup sizes as in the first best, the price for the large cup would have to be reduced by 30 cents (to <span>&#36;</span>1.30) in order to keep the high type from buying the small cup. The shop’s expected profit from this incentive compatible menu is

$$\frac{1}{2}(130 - 5 \cdot 16) + \frac{1}{2}(90 - 5 \cdot 9) = 47.5. \tag{18.54}$$

**Second best.** The shop can do even better by reducing the size of the small cup to make it less attractive to high demanders. The size of the small cup in the second best satisfies Equation 18.51, which, for the functional forms in this example, implies that

$$\theta_L q_L^{-1/2} = c + (\theta_H - \theta_L)q_L^{-1/2} \tag{18.55}$$

or, rearranging,

$$q_L^{**} = \left(\frac{2\theta_L - \theta_H}{c}\right)^2 = \left(\frac{2 \cdot 15 - 20}{5}\right)^2 = 4. \tag{18.56}$$

The highest price that can be charged without losing the low-type customers is

$$T_L^{**} = \theta_L v(q_L^{**}) = (15)(2\sqrt{4}) = 60. \tag{18.57}$$

The large cup is the same size as in the first best: 16 ounces. It can be sold for no more than <span>&#36;</span>1.40 or else the coffee hound would buy the 4-ounce cup instead. Although the total tariff for the large cup is higher at <span>&#36;</span>1.40 than for the small cup at 60 cents, the unit price is lower (8.75 cents versus 15 cents per ounce). Hence the large cup sells at a quantity discount.

The shop’s expected profit is

$$\frac{1}{2}(140 - 5 \cdot 16) + \frac{1}{2}(60 - 5 \cdot 4) = 50 \tag{18.58}$$

cents per consumer. Reducing the size of the small cup from 9 to 4 ounces allows the shop to recapture some of the profit lost when the customer’s type cannot be observed.

**QUERY:** In the first-best menu, the price per ounce is the same (10 cents) for both the low and high type’s cup. Can you explain why it is still appropriate to consider this a nonlinear pricing scheme?

### 18.7.4 Continuum of types

Similar results for nonlinear pricing hold if we allow for a continuum of consumer types rather than just two. The analysis requires more complicated mathematics, in particular the techniques of optimal control introduced in Chapter 2, so the casual reader may want to skip this subsection.[7]

> **[Note 7]**　Besides drawing on Chapter 2, this subsection draws on Section 2.3.3 of P. Bolton and M. Dewatripont, *Contract Theory* (Cambridge, MA: MIT Press, 2005).

Suppose the consumer’s type $\theta$ is a continuous random variable in the interval between $\theta_L$ at the low end and $\theta_H$ at the high end. Let $\varphi(\theta)$ be the associated probability density function and $\Phi(\theta)$ the cumulative distribution function. (These concepts can be reviewed in the section on probability and statistics from Chapter 2.) As in the two-type case, the consumer sees his or her type but the monopolist only knows the distribution from which $\theta$ is drawn. The monopolist offers a menu of bundles, one for each type $\theta$, where a bundle is a specification of a quantity $q(\theta)$ and a total tariff for this quantity $T(\theta)$. Where the menu only needed to include two options in the two-type case, with a continuum of types, the menu will be a continuous schedule, and $q(\theta)$ and $T(\theta)$ will be functions that vary continuously with $\theta$. The consumer’s utility function is $U(\theta) = \theta v(q(\theta)) - T(\theta)$ as before. The monopolist’s profit from serving type $\theta$ is $\Pi(\theta) = T(\theta) - cq(\theta)$, where $c$ is the constant marginal and average cost of production.

The first best for the monopolist (assuming for the moment it has full information) is easy to solve for. Each type is offered the socially optimal quantity, which satisfies the condition $\theta v'(q) = c$. Each type is charged the tariff that extracts all of his surplus $T(\theta) = \theta v(q(\theta))$. The monopolist earns profit $\theta v(q(\theta)) - cq(\theta)$, which is clearly all of social surplus.

The monopolist’s second-best pricing scheme (now treating the consumer’s type as private information) is the menu of bundles $q(\theta)$ and $T(\theta)$ maximizing its expected profit

$$\int_{\theta_L}^{\theta_H} \Pi(\theta)\varphi(\theta)d\theta = \int_{\theta_L}^{\theta_H}[T(\theta) - cq(\theta)]\varphi(\theta)d\theta \tag{18.59}$$

subject to participation and incentive-compatibility constraints for the consumer. As in the two-type case, participation is only a concern for the lowest type that the monopolist serves. Then all types will participate as long as $\theta_L$ does. The relevant participation constraint is thus[8]

$$\theta_L v(q(\theta_L)) - T(\theta_L) \geq 0. \tag{18.60}$$

> **[Note 8]**　The fact that all types participate in the contract does not require the monopolist to serve them with a positive quantity. The monopolist may choose to offer the null contract (zero quantity and tariff) to a range of types. By reducing some types down to the null contract, the monopolist can extract even more surplus from higher types.

Incentive compatibility requires more detailed discussion. Incentive compatibility requires that type $\theta$ prefers its bundle to any other type’s, say $q(\tilde{\theta})$ and $T(\tilde{\theta})$. In other words, $\theta v(q(\tilde{\theta})) - T(\tilde{\theta})$ is maximized at $\tilde{\theta} = \theta$. Taking the first-order condition with respect to $\tilde{\theta}$, we have that $\theta v'(q(\tilde{\theta}))q'(\tilde{\theta}) - T'(\tilde{\theta}) = 0$ holds for $\tilde{\theta} = \theta$; that is,[9]

$$\theta v'(q(\theta))q'(\theta) - T'(\theta) = 0. \tag{18.61}$$

> **[Note 9]**　This equation is necessary and sufficient for incentive compatibility under a set of conditions that hold in many examples but are too technical to discuss here.

This equation has too many derivatives to be able to apply the optimal-control methods from Chapter 2 directly. The analogous equation in Chapter 2 (Equation 2.134) has only one derivative. To get Equation 18.61 into the right shape, we will perform a clever change of variables. Differentiating the utility function,

$$U'(\theta) = v(q(\theta)) + \theta v'(q(\theta))q'(\theta) - T'(\theta) = v(q(\theta)), \tag{18.62}$$

where the second equality uses the information from Equation 18.61. Using Equation 18.62 rather than 18.61 as the incentive-compatibility constraint, it is now expressed in a form with only one derivative as needed. Since the differential equation $U'(\theta) = v(q(\theta))$ involves the derivative of $U(\theta)$ rather than of $T(\theta)$, we can make the substitution

$T(\theta) = \theta v(q(\theta)) - U(\theta)$ everywhere in the maximization problem to get it in terms of $q(\theta)$ and $U(\theta)$ rather than $q(\theta)$ and $T(\theta)$.

The reformulated problem is to maximize

$$\int_{\theta_L}^{\theta_H}[\theta v(q(\theta)) - U(\theta) - cq(\theta)]\varphi(\theta)d\theta \tag{18.63}$$

subject to the participation constraint, Equation 18.60, and the incentive compatibility constraint, Equation 18.62. Following Equation 2.136, the Hamiltonian associated with the optimal control problem is

$$H = [\theta v(q(\theta)) - U(\theta) - cq(\theta)]\varphi(\theta) + \lambda(\theta)v(q(\theta)) + U(\theta)\lambda'(\theta). \tag{18.64}$$

To see how this Hamiltonian is constructed, $\theta$ is here playing the role played by $t$ in Chapter 2, $q(\theta)$ is playing the role of control variable $c(t)$, $U(\theta)$ is playing the role of state variable $x(t)$, the integrand $[\theta v(q(\theta)) - U(\theta) - cq(\theta)]\varphi(\theta)$ in Equation 18.63 is playing the role of $f$, and the incentive-compatibility condition $U'(\theta) = v(q(\theta))$ is playing the role of differential equation $dx(t)/dt = g(x(t), c(t), t)$.

Having set up the Hamiltonian, we can proceed to solve this optimal-control problem. Analogous to the conditions $\partial H/\partial c = 0$ and $\partial H/\partial x = 0$ from Equation 2.137, here the conditions for the optimal-control solution are

$$\frac{\partial H}{\partial q} = [\theta v'(q(\theta)) - c]\varphi(\theta) + \lambda(\theta)v'(\theta) = 0 \tag{18.65}$$

$$\frac{\partial H}{\partial U} = -\varphi(\theta) + \lambda'(\theta) = 0. \tag{18.66}$$

We will solve this system of equations by first using Equation 18.66 to get an expression for the Lagrange multiplier, which can then be eliminated from the preceding equation. Using the fundamental theorem of calculus and a bit of work,[10] one can show that Equation 18.66 implies $\lambda(\theta) = \Phi(\theta) - 1$. Substituting for the Lagrange multiplier in Equation 18.65 and rearranging,

$$\theta v'(q(\theta)) = c + \frac{1 - \Phi(\theta)}{\varphi(\theta)}v'(q(\theta)). \tag{18.67}$$

> **[Note 10]**　We have
>
> $$\lambda(\theta_H) - \lambda(\theta) = \int_{\theta}^{\theta_H}\lambda'(s)ds = \int_{\theta}^{\theta_H}\varphi(s)ds = \Phi(\theta_H) - \Phi(\theta) = 1 - \Phi(\theta),$$
>
> where the first equality follows from the fundamental theorem of calculus (discussed in Chapter 2), the second equality from Equation 18.66, the third equality from the fact that a probability density function is the derivative of the cumulative distribution function, and the last equality from $\Phi(\theta_H) = 1$, true because $\Phi$ is a cumulative distribution function, which equals 1 when evaluated at the greatest possible value of the random variable. Therefore,
>
> $$\lambda(\theta) = \lambda(\theta_H) + \Phi(\theta) - 1 = \Phi(\theta) - 1$$
>
> since $\lambda(\theta_H) = 0$ as there are no types above $\theta_H$ from whom to extract surplus and thus the value, as measured by $\lambda(\theta_H)$, from distorting the contract offered to type $\theta_H$ is 0.

This equation tells us a lot about the second best. Since $\Phi(\theta_H) = 1$, for the highest type the equation reduces to $\theta_H v'(q(\theta_H)) = c$, the first-best condition. We again get “no distortion at the top” for the high type. All other types face some downward distortion in $q(\theta)$. To see this, note $\theta v'(q(\theta)) > c$ for these, implying $q(\theta)$ is less than the first best for all $\theta < \theta_H$.

## 18.8 ADVERSE SELECTION IN INSURANCE

For the second application of the hidden-type model, we will return to the insurance market in which an individual with state-independent preferences and initial income $W_0$ faces the prospect of loss $l$. Assume the individual can be one of two types: a high-risk type with probability of loss $\pi_H$ or a low-risk type with probability $\pi_L$, where $\pi_H > \pi_L$. We will first assume the insurance company is a monopolist; later we will study the case of competitive insurers. The presence of hidden risk types in an insurance market is said to lead to adverse selection. Insurance tends to attract more risky than safe consumers (the “selection” in adverse selection) because it is more valuable to risky types, yet risky types are more expensive to serve (the “adverse” in adverse selection).

**DEFINITION　Adverse selection.** The problem facing insurers that risky types are both more likely to accept an insurance policy and more expensive to serve.

As we will see, if the insurance company is clever then it can mitigate the adverse selection problem by offering a menu of contracts. The policy targeted to the safe type offers only partial insurance so that it is less attractive to the high-risk type.

### 18.8.1 First best

In the first best, the insurer can observe the individual’s risk type and offer a different policy to each. Our previous analysis of insurance makes it clear that the first best involves full insurance for each type, so the insurance payment $x$ in case of a loss equals the full amount of the loss $l$. Different premiums are charged to each type and are set to extract all of the surplus that each type obtains from the insurance.

The solution is shown in Figure 18.7 (the construction of this figure is discussed further in Chapter 7). Without insurance, each type finds himself at point $E$. Point $A$ (resp., $B$) is the first-best policy offered to the high-risk (resp., low-risk) type. Points $A$ and $B$ lie on the certainty line because both are fully insured. Since the premiums extract each type’s surplus from insurance, both types are on their indifference curves through the no-insurance point $E$. The high type’s premium is higher, so $A$ is further down the certainty line toward the origin than is $B$.[11]

> **[Note 11]**　Mathematically, $A$ appears further down the certainty line than $B$ in Figure 18.7 because the high type’s indifference curve through $E$ is flatter than the low type’s. To see this, note that expected utility equals $(1 - \pi)U(W_1) + \pi U(W_2)$ and so the MRS is given by
>
> $$-\frac{dW_1}{dW_2} = \frac{(1 - \pi)U'(W_1)}{\pi U'(W_2)}.$$
>
> At a given $(W_1, W_2)$ combination on the graph, the marginal rates of substitution differ only because the underlying probabilities of loss differ. Since
>
> $$\frac{1 - \pi_H}{\pi_H} < \frac{1 - \pi_L}{\pi_L},$$
>
> it follows that the high-risk type’s indifference curve will be flatter. This proof follows the analysis presented in M. Rothschild and J. Stiglitz, “Equilibrium in Competitive Insurance Markets: An Essay on the Economics of Imperfect Information,” *Quarterly Journal of Economics* (November 1976): 629–50.

![Figure 18.7](../images/chapter18/fig18-7-first-best-monopoly-insurer.png)

*Figure 18.7　First Best for a Monopoly Insurer*

In the first best, the monopoly insurer offers policy $A$ to the high-risk type and $B$ to the low-risk type. Both types are fully insured. The premiums are sufficiently high to keep each type on his indifference curve through the no-insurance point ($E$).

### 18.8.2 Second best

If the monopoly insurer cannot observe the agent’s type, then the first-best contracts will not be incentive compatible: The high-risk type would claim to be low risk and take full insurance coverage at the lower premium. As in the nonlinear pricing problem, the second best will involve a menu of contracts. Other principles from the nonlinear pricing problem also carry over here. The high type continues to receive the first-best quantity (here, full insurance)—there is no distortion at the top. The low type’s quantity is distorted downward from the first best, so he receives only partial insurance. Again we see that, with hidden types, the principal is willing to sacrifice some social surplus in order to extract some of the surplus the agent would otherwise derive from his private information.

Figure 18.8 depicts the second best. If the insurer tried to offer a menu containing the first-best contracts $A$ and $B$, then the high-risk type would choose $B$ rather than $A$. To maintain incentive compatibility, the insurer distorts the low type’s policy from $B$ along its indifference curve $U_L^0$ down to $D$. The low type is only partially insured, and this allows the insurer to extract more surplus from the high type. The high type continues to be fully insured, but the increase in his premium shifts his policy down the certainty line to $C$.

![Figure 18.8](../images/chapter18/fig18-8-second-best-monopoly-insurer.png)

*Figure 18.8　Second Best for a Monopoly Insurer*

Second-best insurance policies are represented by the circled points: $C$ for the high-risk type and $D$ for the low-risk type.

**Example 18.5　Insuring the Little Red Corvette**

The analysis of automobile insurance in Example 18.2 (which is based on Example 7.2) can be recast as an adverse selection problem. Suppose that the probability of theft depends not on the act of installing an antitheft device but rather on the color of the car. Because thieves prefer red to gray cars, the probability of theft is higher for red cars ($\pi_H = 0.25$) than for gray cars ($\pi_L = 0.15$).

**First best.** The monopoly insurer can observe the car color and offer different policies for different colors. Both colors are fully insured for the <span>&#36;</span>20,000 loss of the car. The premium is the maximum amount that each type would be willing to pay in lieu of going without insurance; as computed in Example 7.2, this amount is <span>&#36;</span>5,426 for the high type (red cars). Similar calculations show that a gray-car owner’s expected utility if he is not insured is 11.4795, and the maximum premium he would be willing to pay for full insurance is <span>&#36;</span>3,287. Although the insurer pays more claims for red cars, the higher associated premium more than compensates, and thus the expected profit from a policy sold for a red car is $5,426 - 0.25 \cdot 20,000 = 426$ versus $3,287 - 0.15 \cdot 20,000 = 287$ for a gray car.

**Second best.** Suppose the insurer does not observe the color of the customer’s car and knows only that 10 percent of all cars are red and the rest are gray. The second-best menu of insurance policies—consisting of a premium/insurance coverage bundle $(p_H, x_H)$ targeted for high-risk, red cars and $(p_L, x_L)$ for low-risk, gray cars—is indicated by the circled points in Figure 18.8. Red cars are fully insured: $x_H = 20,000$. To solve for the rest of the contractual parameters, observe that $x_L$, $p_H$, and $p_L$ can be found as the solution to the maximization of expected insurer profit

$$0.1(p_H - 0.25 \cdot 20,000) + 0.9(p_L - 0.15x_L) \tag{18.68}$$

subject to a participation constraint for the low type,

$$0.85\ln(100,000 - p_L) + 0.15\ln(100,000 - p_L - 20,000 + x_L) \geq 11.4795, \tag{18.69}$$

and to an incentive compatibility constraint for the high type,

$$\ln(100,000 - p_H) \geq 0.75\ln(100,000 - p_L) + 0.25\ln(100,000 - p_L - 20,000 + x_L). \tag{18.70}$$

Participation and incentive compatibility constraints for the other types can be ignored, just as in the nonlinear pricing problem.

This maximization problem is difficult to solve by hand. One way to proceed is to treat Equation 18.70 as an equality and solve for $p_H$ as a function of $p_L$ and $x_L$ and then treat Equation 18.69 as an equality and solve for $x_L$ as a function of $p_L$. Substituting these values into Equation 18.68 transforms it, after carefully rearranging, into the following single-variable objective function:

$$20,300 + 0.7650p_L - \frac{2.038 \times 10^7}{(100,000 - p_L)^{2/3}} - \frac{2.328 \times 10^{32}}{(100,000 - p_L)^{17/3}}. \tag{18.71}$$

This admittedly ugly expression has a well-behaved graph, shown in Figure 18.9, which reaches a maximum at $p_L^{**} \approx 1,985$. Substituting this value into Equations 18.68 and 18.69 yields $x_L^{**} \approx 11,638$ and $p_H^{**} \approx 4,146$.

![Figure 18.9](../images/chapter18/fig18-9-second-best-profit-numerical-example.png)

*Figure 18.9　Solving for Second Best in the Numerical Example*

Graphing the expression for profit in Equation 18.71 as a function of $p_L$ shows that a maximum is reached at $p_L^{**} \approx 1,985$.

**QUERY:** How much profit is earned on the high-risk type in the second best? Why doesn’t the insurer just refuse to serve that type?

### 18.8.3 Competitive insurance market

Assume now that insurance is provided not by a monopoly but rather by a perfectly competitive market, resulting in fair insurance. Figure 18.10 depicts the equilibrium in which insurers can observe each individual’s risk type. Lines $EF$ and $EG$ are drawn with slopes $-(1 - \pi_L)/\pi_L$ and $-(1 - \pi_H)/\pi_H$, respectively, and show the market opportunities for each person to trade $W_1$ for $W_2$ by purchasing fair insurance.[12] The low-risk type is sold policy $F$, and the high-risk type is sold policy $G$. Each type receives full insurance at a fair premium.

> **[Note 12]**　To derive these slopes, called odds ratios, note that fair insurance requires the premium to satisfy $p = \pi x$. Substituting into $W_1$ and $W_2$ yields
>
> $$W_1 = W_0 - p = W_0 - \pi x$$
>
> $$W_2 = W_0 - p - l + x = W_0 - l + (1 - \pi)x.$$
>
> Hence a <span>&#36;</span>1 increase in the insurance payment ($x$) reduces $W_1$ by $\pi$ and increases $W_2$ by $1 - \pi$.

![Figure 18.10](../images/chapter18/fig18-10-competitive-equilibrium-perfect-info.png)

*Figure 18.10　Competitive Insurance Equilibrium with Perfect Information*

With perfect information, the competitive insurance market results in full insurance at fair premiums for each type. The high type is offered policy $G$; the low type, policy $F$.

However, the outcome in the figure is unstable if insurers cannot observe risk types. The high type would claim to be low risk and take contract $F$. But then insurers that offered $F$ would earn negative expected profit: At $F$, insurers break even serving only the low-risk types, so adding individuals with a higher probability of loss would push the company below the break-even point.

The competitive equilibrium with unobservable types is shown in Figure 18.11. The equilibrium is similar to the second best for a monopoly insurer. A set of policies is offered that separates the types. The high-risk type is fully insured at point $G$, the same policy as he was offered in the first best. The low-risk type is offered policy $J$, which features partial insurance. The low type would be willing to pay more for fuller insurance, preferring a policy such as $K$. Because $K$ is below line $EF$, an insurer would earn positive profit from selling such a policy to low-risk types only. The problem is that $K$ would also attract high-risk types, leading to insurer losses. Hence insurance is rationed to the low-risk type.

![Figure 18.11](../images/chapter18/fig18-11-competitive-equilibrium-hidden-types.png)

*Figure 18.11　Competitive Insurance Equilibrium with Hidden Types*

With hidden types, the high-risk type continues to be offered first-best policy $G$ but the low-risk type is rationed, receiving only partial insurance at $J$ in order to keep the high-risk type from pooling.

With hidden types, the competitive equilibrium must involve a set of separating contracts; it cannot involve a single policy that pools both types. This can be shown with the aid of Figure 18.12. To be accepted by both types and allow the insurer to at least break even, the pooling contract would have to be a point (such as $M$) within triangle $EFG$. But $M$ cannot be a final equilibrium because at $M$ there exist further trading opportunities. To see this, note that—as indicated in the figure and discussed earlier in the chapter—the indifference curve for the high type ($U_H$) is flatter than that for the low type ($U_L$). Consequently, there are insurance policies such as $N$ that are unattractive to high-risk types, attractive to low-risk types, and profitable to insurers (because such policies lie below $EF$).

![Figure 18.12](../images/chapter18/fig18-12-impossibility-pooling-equilibrium.png)

*Figure 18.12　Impossibility of a Competitive Pooling Equilibrium*

Pooling contract $M$ cannot be an equilibrium because there exist insurance policies such as $N$ that are profitable to insurers and are attractive to low-risk types but not to high-risk types.

Assuming that no barriers prevent insurers from offering new contracts, policies such as $N$ will be offered and will “skim the cream” of low-risk individuals from any pooling equilibrium. Insurers that continue to offer $M$ are left with the “adversely selected” individuals, whose risk is so high that insurers cannot expect to earn any profit by serving them.[13]

> **[Note 13]**　Demonstrating that a pooling contract is unstable does not ensure the stability of separating contracts. In some cases, separating contracts such as shown in Figure 18.11 can themselves be vulnerable to deviating entry by a pooling contract, in which case no pure-strategy equilibrium exists. One way to generate an equilibrium in this case is to posit duopoly insurers that set policies simultaneously and solve for the mixed-strategy equilibrium. Another way would be to ignore entry by deviating contracts, taking any set of posted contracts yielding zero profit as a competitive equilibrium. This leads to a proliferation of equilibria, which can be pared down using an equilibrium refinement such as proposed by E. Azevedo and D. Gottlieb (“Perfect Competition in Markets with Adverse Selection,” Wharton Business School working paper, May 2015).

**Example 18.6　Competitive Insurance for the Little Red Corvette**

Recall the automobile insurance analysis in Example 18.5, but now assume that insurance is provided by a competitive market rather than a monopolist. Under full information, the competitive equilibrium involves full insurance for both types at a fair premium of (0.25) (20,000) = <span>&#36;</span>5,000 for high-risk, red cars and (0.15) (20,000) = <span>&#36;</span>3,000 for low-risk, gray cars.

If insurers cannot observe car colors, then in equilibrium the coverage for the two types will still be separated into two policies. The policy targeted for red cars is the same as under full information. The policy targeted for gray cars involves a fair premium

$$p_L = 0.15x_L \tag{18.72}$$

and an insurance level that does not give red-car owners an incentive to deviate by pooling on the gray-car policy:

$$0.75\ln(100,000 - p_L) + 0.25\ln(100,000 - p_L - 20,000 + x_L) = \ln(95,000). \tag{18.73}$$

Equations 18.72 and 18.73 can be solved similarly to how we solved for the second best in the previous example, yielding $p_L^c \approx 453$ and $x_L^c \approx 3,021$.

**QUERY:** How much more would gray-car owners be willing to pay for full insurance? Would an insurer profit from selling full insurance at this higher premium if it sold only to owners of gray cars? Why then do the companies ration insurance to gray cars by insuring them partially?

## 18.9 MARKET SIGNALING

In all the models studied so far, the uninformed principal moved first—making a contract offer to the agent, who had private information. If the information structure is reversed and the informed player moves first, then the analysis becomes much more complicated, putting us in the world of signaling games studied in Chapter 8. When the signaler is a principal who is offering a contract to an agent, the signaling games become complicated because the strategy space of contractual terms is virtually limitless. Compare the simpler strategy space of Spence’s education signaling game in Chapter 8, where the worker chose one of just two actions: to obtain an education or not. We do not have space to delve too deeply into complex signaling games here nor to repeat Chapter 8’s discussion of simpler signaling games. We will be content to gain some insights from a few simple applications.

### 18.9.1 Signaling in competitive insurance markets

In a competitive insurance market with adverse selection (i.e., hidden risk types), we saw that the low-risk type receives only partial insurance in equilibrium. He would benefit from report of his type, perhaps hiring an independent auditor to certify that type so the reporting would be credible. The low-risk type would be willing to pay the difference between his equilibrium and his first-best surplus in order to issue such a credible signal.

It is important that there be some trustworthy auditor or other way to verify the authenticity of such reports, because a high-risk individual would now have an even greater incentive to make false reports. The high-risk type may even be willing to pay a large bribe to the auditor for a false report.

**Example 18.7　Certifying Car Color**

Return to the competitive market for automobile insurance from Example 18.6. Let $R$ be the most that the owner of a gray car would be willing to pay to have his car color (and thus his type) certified and reported to the market. He would then be fully insured at a fair premium of <span>&#36;</span>3,000, earning surplus $\ln(100,000 - 3,000 - R)$. In the absence of such a certified report, his expected surplus is

$$0.85\ln(100,000 - 453) + 0.15\ln(100,000 - 453 - 20,000 + 3,020) = 11.4803. \tag{18.74}$$

Solving for $R$ in the equation

$$\ln(100,000 - 453 - R) = 11.4803 \tag{18.75}$$

yields $R = 207$. Thus the low-risk type would be willing to pay up to <span>&#36;</span>207 to have a credible report of his type issued to the market.

The owner of the red car would pay a bribe as high as <span>&#36;</span>2,000—the difference between his fair premium with full information (<span>&#36;</span>5,000) and the fair premium charged to an individual known to be of low risk (<span>&#36;</span>3,000). Therefore, the authenticity of the report is a matter of great importance.

**QUERY:** How would the equilibrium change if reports are not entirely credible (i.e., if there is some chance the high-risk individual can successfully send a false report about his type)? What incentives would an auditor have to maintain his or her reputation for making honest reports?

### 18.9.2 Market for lemons

Markets for used goods raise an interesting possibility for signaling. Cars are a leading example: Having driven the car over a long period of time, the seller has much better information about its reliability and performance than a buyer, who can take only a short test drive. Yet even the mere act of offering the car for sale can be taken as a signal of car quality by the market. The signal is not positive: The quality of the good must be below the threshold that would have induced the seller to keep it. As George Akerlof showed in the article for which he won the Nobel Prize in economics, the market may unravel in equilibrium so that only the lowest-quality goods, the “lemons,” are sold.[14]

> **[Note 14]**　G. A. Akerlof, “The Market for ‘Lemons’: Quality Uncertainty and the Market Mechanism,” *Quarterly Journal of Economics* (August 1970): 488–500.

To gain more insight into this result, consider the used-car market. Suppose there is a continuum of qualities from low-quality lemons to high-quality gems and that only the owner of a car knows its type. Because buyers cannot differentiate between lemons and gems, all used cars will sell for the same price, which is a function of the average car quality. A car’s owner will choose to keep it if the car is at the upper end of the quality spectrum (since a good car is worth more than the prevailing market price) but will sell the car if it is at the low end (since these are worth less than the market price). This reduction in average quality of cars offered for sale will reduce market price, leading would-be sellers of the highest-quality remaining cars to withdraw from the market. The market continues to unravel until only the worst-quality lemons are offered for sale.

The lemons problem leads the market for used cars to be much less efficient than it would be under the standard competitive model in which quality is known. (Indeed, in the standard model the issue of quality does not arise, because all goods are typically assumed to be of the same quality.) Whole segments of the market disappear—along with the gains from trade in these segments—because higher-quality items are no longer traded. In the extreme, the market can simply break down with nothing (or perhaps just a few of the worst items) being sold. The lemons problem can be mitigated by trustworthy used-car dealers, by development of car-buying expertise by the general public, by sellers providing proof that their cars are trouble-free, and by sellers offering money-back guarantees. But anyone who has ever shopped for a used car knows that the problem of potential lemons is a real one.

**Example 18.8　Used-Car Market**

Suppose the quality $q$ of used cars is uniformly distributed between 0 and 20,000. Sellers value their cars at $q$. Buyers (equal in number to the sellers) place a higher value on cars, $q + b$, so there are gains to be made from trade in the used-car market. Under full information about quality, all used cars would be sold. But this does not occur when sellers have private information about quality and buyers know only the distribution. Let $p$ be the market price. Sellers offer their cars for sale if and only if $q \le p$. The quality of a car offered for sale is thus uniformly distributed between 0 and $p$, implying that expected quality is

$$\int_0^p q\left(\frac{1}{p}\right)dq = \frac{p}{2} \tag{18.76}$$

(see Chapter 2 for background on the uniform distribution). Hence, a buyer's expected net surplus is

$$\frac{p}{2} + b - p = b - \frac{p}{2}. \tag{18.77}$$

There may be multiple equilibria, but the one with the most sales involves the highest value of $p$ for which Equation 18.77 is non-negative: $b - p/2 = 0$, implying that $p^* = 2b$. Only a fraction $2b/20,000$ of the cars are sold. As $b$ decreases, the market for used cars dries up.

**QUERY:** What would the equilibrium look like in the full-information case?

## 18.10 AUCTIONS

The monopolist has difficulty extracting surplus from the agent in the nonlinear pricing problem because high-demand consumers could guarantee themselves a certain surplus by choosing the low demanders' bundle. A seller can often do better if several consumers compete against each other for her scarce supplies in an auction. Competition among consumers in an auction can help the seller solve the hidden-type problem, because high-value consumers are then pushed to bid high so they don't lose the good to another bidder. In the setting of an auction, the principal’s “offer” is no longer a simple contract or menu of contracts as in the nonlinear pricing problem; instead, her offer is the format of the auction itself. Different formats might lead to substantially different outcomes and more or less revenue for the seller, so there is good reason for sellers to think carefully about how to design the auction. There is also good reason for buyers to think carefully about what bidding strategies to use.

Auctions have received a great deal of attention in the economics literature ever since William Vickrey's seminal work, for which he won the Nobel Prize in economics.[15] Auctions continue to grow in significance as a market mechanism and are used for selling such goods as airwave spectrum, Treasury bills, foreclosed houses, and collectibles on the Internet auction site eBay.

> **[Note 15]**　W. Vickrey, “Counterspeculation, Auctions, and Competitive Sealed Tenders,” *Journal of Finance* (March 1961): 8–37.

There are a host of different auction formats. Auctions can involve sealed bids or open outcries. Sealed-bid auctions can be first price (the highest bidder wins the object and must pay the amount bid) or second price (the highest bidder still wins but need only pay the next-highest bid). Open-outcry auctions can be either ascending, as in the so-called English auction where buyers yell out successively higher bids until no one is willing to top the last, or descending, as in the so-called Dutch auction where the auctioneer starts with a high price and progressively lowers it until one of the participants stops the auction by accepting the price at that point. The seller can decide whether or not to set a “reserve clause,” which requires bids to be over a certain threshold else the object will not be sold. Even more exotic auction formats are possible. In an “all-pay” auction, for example, bidders pay their bids even if they lose.

A powerful and somewhat surprising result due to Vickrey is that, in simple settings (risk-neutral bidders who each know their valuation for the good perfectly, no collusion, etc.), many of the different auction formats listed here (and more besides) provide the monopolist with the same expected revenue in equilibrium. To see why this result is surprising, we will analyze two auction formats in turn—a first-price and a second-price sealed-bid auction—supposing that a single object is to be sold.

In the first-price sealed-bid auction, all bidders simultaneously submit secret bids. The auctioneer unseals the bids and awards the object to the highest bidder, who pays his or her bid. In equilibrium, it is a weakly dominated strategy to submit a bid $b$ greater than or equal to the buyer's valuation $v$.

**DEFINITION　Weakly dominated strategy.** A strategy is weakly dominated if there is another strategy that does at least as well against all rivals' strategies and strictly better against at least one.

A buyer receives no surplus if he bids $b = v$ no matter what his rivals bid: If the buyer loses, he gets no surplus; if he wins, he must pay his entire surplus back to the seller and again gets no surplus. By bidding less than his valuation, there is a chance that others' valuations (and consequent bids) are low enough that the bidder wins the object and derives a positive surplus. Bidding more than his valuation is even worse than just bidding his valuation. There is good reason to think that players avoid weakly dominated strategies, meaning here that bids will be below buyers' valuations.

In a second-price sealed-bid auction, the highest bidder pays the next-highest bid rather than his own. This auction format has a special property in equilibrium. All bidding strategies are weakly dominated by the strategy of bidding exactly one's valuation. Vickrey's analysis of second-price auctions and of the property that they induce bidders to reveal their valuations has led them to be called Vickrey auctions.

We will prove that, in this kind of auction, bidding something other than one's true valuation is weakly dominated by bidding one's valuation. Let $v$ be a buyer's valuation and $b$ his bid. If the two variables are not equal, then there are two cases to consider: either $b < v$ or $b > v$. Consider the first case ($b < v$). Let $\tilde{b}$ be the highest rival bid. If $\tilde{b} > v$, then the buyer loses whether his bid is $b$ or $v$, so there is a tie between the strategies. If $\tilde{b} > b$, then the buyer wins the object whether his bid is $b$ or $v$ and his payment is the same (the second-highest bid, $\tilde{b}$) in either case, so again we have a tie. We no longer have a tie if $\tilde{b}$ lies between $b$ and $v$. If the buyer bids $b$, then he loses the object and obtains no surplus. If he bids $v$, then he wins the object and obtains a net surplus of $v - \tilde{b} > 0$, so bidding $v$ is strictly better than bidding $b < v$ in this case. Similar logic shows that bidding $v$ weakly dominates bidding $b > v$.

The reason that bidding one's valuation is weakly dominant is that the winner's bid does not affect the amount he has to pay, for that depends on someone else's (the second-highest bidder's) bid. But bidding one's valuation ensures the buyer wins the object when he should.

With an understanding of equilibrium bidding in second-price auctions, we can compare first- and second-price sealed-bid auctions. Each format has pluses and minuses with regard to the revenue the seller earns. On the one hand, bidders shade their bids below their valuations in the first-price auction but not in the second-price auction, a “plus” for second-price auctions. On the other hand, the winning bidder pays the highest bid in the first-price auction but only the second-highest bid in the second-price auction, a “minus” for second-price auctions. The surprising result proved by Vickrey is that these pluses and minuses balance perfectly, so that both auction types provide the seller with the same expected revenue. Rather than working through a general proof of this revenue equivalence result, we will show in Example 18.9 that it holds in a particular case.

**Example 18.9　Art Auction**

Suppose two buyers (1 and 2) bid for a painting in a first-price sealed-bid auction. Buyer $i$'s valuation, $v_i$, is a random variable that is uniformly distributed between 0 and 1 and is independent of the other buyer's valuation. Buyers' valuations are private information. We will look for a symmetric equilibrium in which buyers bid a constant fraction of their valuations, $b_i = kv_i$. The remaining step is to solve for the equilibrium value of $k$.

**Symmetric equilibrium.** Given that buyer 1 knows his own type $v_1$ and knows buyer 2's equilibrium strategy $b_2 = kv_2$, buyer 1 best responds by choosing the bid $b_1$ maximizing his expected surplus

$$\begin{aligned} & \Pr(1 \text{ wins auction})(v_1 - b_1) + \Pr(1 \text{ loses auction})(0) \\ & \quad = \Pr(b_1 > b_2)(v_1 - b_1) \\ & \quad = \Pr(b_1 > kv_2)(v_1 - b_1) \\ & \quad = \Pr(v_2 < b_1/k)(v_1 - b_1) \\ & \quad = \frac{b_1}{k}(v_1 - b_1). \end{aligned} \tag{18.78}$$

We have ignored the possibility of equal bids, because they would only occur in equilibrium if buyers had equal valuations yet the probability is zero that two independent and continuous random variables equal each other.

The only tricky step in Equation 18.78 is the last one. The discussion of cumulative distribution functions in Chapter 2 shows that the probability $\Pr(v_2 < x)$ can be written as

$$\Pr(v_2 < x) = \int_{-\infty}^x f(v_2)dv_2, \tag{18.79}$$

where $f$ is the probability density function. But for a random variable uniformly distributed between 0 and 1 we have

$$\int_0^x f(v_2)dv_2 = \int_0^x (1)dv_2 = x, \tag{18.80}$$

so $\Pr(v_2 < b_1/k) = b_1/k$.

Taking the first-order condition of Equation 18.78 with respect to $b_1$ and rearranging yields $b_1 = v_1/2$. Hence $k^* = 1/2$, implying that buyers shade their valuations down by half in forming their bids.

**Order statistics.** Before computing the seller's expected revenue from the auction, we will introduce the notion of an order statistic. If $n$ independent draws are made from the same distribution and if they are arranged from smallest to largest, then the $k$th lowest draw is called the $k$th-order statistic, denoted $X_{(k)}$. For example, with $n$ random variables, the $n$th-order statistic $X_{(n)}$ is the largest of the $n$ draws; the $(n-1)$th-order statistic $X_{(n-1)}$ is the second largest; and so on. Order statistics are so useful that statisticians have done a lot of work to characterize their properties. For instance, statisticians have computed that if $n$ draws are taken from a uniform distribution between 0 and 1, then the expected value of the $k$th-order statistic is

$$E(X_{(k)}) = \frac{k}{n+1}. \tag{18.81}$$

This formula may be found in many standard statistical references.

**Expected revenue.** The expected revenue from the first-price auction equals

$$E(\max(b_1, b_2)) = \frac{1}{2}E(\max(v_1, v_2)). \tag{18.82}$$

But $\max(v_1, v_2)$ is the largest-order statistic from two draws of a uniform random variable between 0 and 1, the expected value of which is $2/3$ (according to Equation 18.81). Therefore, the expected revenue from the auction equals $(1/2)(2/3) = 1/3$.

**Second-price auction.** Suppose that the seller decides to use a second-price auction to sell the painting. In equilibrium, buyers bid their true valuations: $b_i = v_i$. The seller's expected revenue is $E(\min(b_1, b_2))$ because the winning bidder pays an amount equal to the loser's bid. But $\min(b_1, b_2) = \min(v_1, v_2)$, and the latter is the first-order statistic for two draws from a random variable uniformly distributed between 0 and 1 whose expected value is $1/3$ (according to Equation 18.81). This is the same expected revenue generated by the first-price auction.

**QUERY:** In the first-price auction, could the seller try to boost bids up toward buyers' valuations by specifying a reservation price $r$ such that no sale is made if the highest bid does not exceed $r$? What are the trade-offs involved for the seller from such a reservation price? Would a reservation price help boost revenue in a second-price auction?

In more complicated economic environments, the many different auction formats do not necessarily yield the same revenue. One complication that is frequently considered is supposing that the good has the same value to all bidders but that they do not know exactly what that value is: Each bidder has only an imprecise estimate of what his or her valuation might be. For example, bidders for oil tracts may have each conducted their own surveys of the likelihood that there is oil below the surface. All bidders' surveys taken together may give a clear picture of the likelihood of oil, but each one separately may give only a rough idea. For another example, the value of a work of art depends in part on its resale value (unless the bidder plans on keeping it in the family forever), which in turn depends on others' valuations; each bidder knows his or her own valuation but perhaps not others'. An auction conducted in such an economic environment is called a common values auction.

The most interesting issue that arises in a common values setting is the so-called winner's curse. The winning bidder realizes that every other bidder probably thought the good was worth less, meaning that he or she probably overestimated the value of the good. The winner's curse sometimes leads inexperienced bidders to regret having won the auction. Sophisticated bidders take account of the winner's curse by shading down their bids below their (imprecise) estimates of the value of the good, so they never regret having won the auction in equilibrium.

Analysis of the common values setting is rather complicated, and the different auction formats previously listed no longer yield equivalent revenue. Roughly speaking, auctions that incorporate other bidders' information in the price paid tend to provide the seller with more revenue. For example, a second-price auction tends to be better than a first-price auction because the price paid in a second-price auction depends on what other bidders think the object is worth. If other bidders thought the object was not worth much, then the second-highest bid will be low and the price paid by the winning bidder will be low, precluding the winner's curse.

## SUMMARY

In this chapter we have provided a survey of some issues that arise in modeling markets with asymmetric information. Asymmetric information can lead to market inefficiencies relative to the first-best benchmark, which assumes perfect information. Cleverly designed contracts can often help recover some of this lost surplus. We examined some of the following specific issues.

- Asymmetric information is often studied using a principal-agent model in which a principal offers a contract to an agent who has private information. The two main variants of the principal-agent model are the models of hidden actions and of hidden types.

- In a hidden-action model (called a moral hazard model in an insurance context), the principal tries to induce the agent to take appropriate actions by tying the agent’s payments to observable outcomes. Doing so exposes the agent to random fluctuations in these outcomes, which is costly for a risk-averse agent.

- In a hidden-type model (called an adverse selection model in an insurance context), the principal cannot extract all the surplus from high types because they can always gain positive surplus by pretending to be a low type. In an effort to extract the most surplus possible, the principal offers a menu of contracts from which different types of agent can select. The principal distorts the quantity in the contract targeted to low types in order to make this contract less attractive to high types, thus extracting more surplus in the contract targeted to the high types.

- Most of the insights gained from the basic form of the principal-agent model, in which the principal is a monopolist, carry over to the case of competing principals. The main change is that agents obtain more surplus.

- The lemons problem arises when sellers have private information about the quality of their goods. Sellers whose goods are higher than average quality may refrain from selling at the market price, which reflects the average quality of goods sold on the market. The market may collapse, with goods of only the lowest quality being offered for sale.

- The principal can extract more surplus from agents if several of them are pitted against each other in an auction setting. In a simple economic environment, a variety of common auction formats generate the same revenue for the seller. Differences in auction format may generate different levels of revenue in more complicated settings.

## PROBLEMS

**18.1**

Clare manages a piano store. Her utility function is given by

$$\text{Utility} = w - 100,$$

where $w$ is the total of all monetary payments to her and 100 represents the monetary equivalent of the disutility of exerting effort to run the store. Her next best alternative to managing the store gives her zero utility. The store’s revenue depends on random factors, with an equal chance of being <span>&#36;</span>1,000 or <span>&#36;</span>400.

a. If shareholders offered to share half of the store’s revenue with her, what would her expected utility be? Would she accept such a contract? What if she were only given a quarter share? What is the lowest share she would accept to manage the firm?

b. What is the most she would pay to buy out the store if shareholders decided to sell it to her?

c. Suppose instead that shareholders decided to offer her a <span>&#36;</span>100 bonus if the store earns <span>&#36;</span>1,000. What fixed salary would she need to be paid in addition to get her to accept the contract?

d. Suppose Clare can still choose to exert effort, as above, but now can also choose not to exert effort, in which case she saves on the disutility cost of effort and the shop’s revenue is <span>&#36;</span>400 for certain.

i. If shareholders decide to offer her a revenue-sharing contract as in part (a), what is the lowest share that would induce her to exert effort?

ii. If shareholders could design a contract for her involving a fixed salary plus bonus, what design maximizes their expected profit (revenues minus payments to the manager)?

**18.2**

A personal-injury lawyer works as an agent for his injured plaintiff. The expected award from the trial (taking into account the plaintiff’s probability of prevailing and the damage award if she prevails) is $l$, where $l$ is the lawyer’s effort. Effort costs the lawyer $l^2/2$.

a. What is the lawyer’s effort, his surplus, and the plaintiff’s surplus in equilibrium when the lawyer obtains the customary 1/3 contingency fee (i.e., the lawyer gets 1/3 of the award if the plaintiff prevails)?

b. Repeat part (a) for a general contingency fee of $c$.

c. What is the optimal contingency fee from the plaintiff’s perspective? Compute the associated surpluses for the lawyer and plaintiff.

d. What would be the optimal contingency fee from the plaintiff’s perspective if she could “sell” the case to her lawyer [i.e., if she could ask him for an up-front payment in return for a specified contingency fee, possibly higher than in part (c)]? Compute the up-front payment (assuming that the plaintiff makes the offer to the lawyer) and the associated surpluses for the lawyer and plaintiff. Do they do better in this part than in part (c)? Why do you think selling cases in this way is outlawed in many countries?

**18.3**

Solve for the optimal linear price per ounce of coffee that the coffee shop would charge in Example 18.4. How does the shop’s profit compare to when it uses nonlinear prices? Hint: Your first step should be to compute each type’s demand at a linear price $p$.

**18.4**

Return to the nonlinear pricing problem facing the monopoly coffee shop in Example 18.4, but now suppose the proportion of high demanders increases to 2/3 and the proportion of low demanders decreases to 1/3. What is the optimal menu in the second-best situation? How does the menu compare to the one in Example 18.4?

**18.5**

Suppose there is a 50–50 chance that an individual with logarithmic utility from wealth and with a current wealth of <span>&#36;</span>20,000 will suffer a loss of <span>&#36;</span>10,000 from a car accident. Insurance is competitively provided at actuarially fair rates.

a. Compute the outcome if the individual buys full insurance.

b. Compute the outcome if the individual buys only partial insurance covering half the loss. Show that the outcome in part (a) is preferred.

c. Now suppose that individuals who buy the partial rather than the full insurance policy take more care when driving, reducing the damage from loss from <span>&#36;</span>10,000 to <span>&#36;</span>7,000. What would be the actuarially fair price of the partial policy? Does the individual now prefer the full or the partial policy?

**18.6**

Suppose that left-handed people are more prone to accidents than right-handed. Lefties have a certain chance of suffering an injury equivalent to a <span>&#36;</span>500 loss; righties only have a 50 percent chance. The population contains 10 lefties and 100 righties. All individuals have logarithmic utility-of-wealth functions and <span>&#36;</span>1,000 of initial wealth.

a. Solve for the full-information outcome (i.e., supposing it can observe the individual’s dominant hand) for a monopoly insurer. How much per-consumer profit does it earn from each contract?

b. Solve for the profit-maximizing outcome for a monopoly insurer when consumers have private information about their types. How much per-consumer profit does it earn from each contract? Does it make sense to serve both types?

c. Solve for the full-information outcome for perfectly competitive insurers.

d. Show if consumers have private information about their types, any separating contract for righties that involves a nontrivial level of partial insurance will always attract lefties away from their separating contract if contracts involve fair insurance as required by perfect competition. Conclude that the competitive equilibrium must involve righties receiving no insurance. Further, conclude that the adverse selection problem is so severe here that any competitive equilibrium is equivalent to the complete disappearance of insurance in this market.

**18.7**

Suppose 100 cars will be offered on the used-car market. Let 50 of them be good cars, each worth <span>&#36;</span>10,000 to a buyer, and let 50 be lemons, each worth only <span>&#36;</span>2,000.

a. Compute a buyer’s maximum willingness to pay for a car if he or she cannot observe the car’s quality.

b. Suppose that there are enough buyers relative to sellers that competition among them leads cars to be sold at their maximum willingness to pay. What would be the market equilibrium be if sellers value good cars at <span>&#36;</span>8,000? At <span>&#36;</span>6,000?

**18.8**

Consider the following simple model of a common values auction. Two buyers each obtain a private signal about the value of an object. The signal can be either high ($H$) or low ($L$) with equal probability. If both obtain signal $H$, the object is worth 1; otherwise, it is worth 0.

a. What is the expected value of the object to a buyer who sees signal $L$? To a buyer who sees signal $H$?

b. Suppose buyers bid their expected value computed in part (a). Show that they earn negative profit conditional on observing signal $H$—an example of the winner’s curse.

## Analytical Problems

**18.9 Doctor-patient relationship**

Consider the principal-agent relationship between a patient and doctor. Suppose that the patient’s utility function is given by $U_p(m, x)$, where $m$ denotes medical care (whose quantity is determined by the doctor) and $x$ denotes other consumption goods. The patient faces budget constraint $I_c = p_m m + x$, where $p_m$ is the relative price of medical care. The doctor’s utility function is given by $U_d(I_d) + U_p$—that is, the doctor derives utility from income but, being altruistic, also derives utility from the patient’s well-being. Moreover, the additive specification implies that the doctor is a perfect altruist in the sense that his or her utility increases one-for-one with the patient’s. The doctor’s income comes from the patient’s medical expenditures: $I_d = p_m m$. Show that, in this situation, the doctor will generally choose a level of $m$ that is higher than a fully informed patient would choose.

**18.10 Increasing competition in an auction**

A painting is auctioned to $n$ bidders, each with a private value for the painting that is uniformly distributed between 0 and 1.

a. Compute the equilibrium bidding strategy in a first-price sealed-bid auction. Compute the seller’s expected revenue in this auction. Hint: Use the formula for the expected value of the $k$th-order statistic for uniform distributions in Equation 18.81.

b. Compute the equilibrium bidding strategy in a second-price sealed-bid auction. Compute the seller’s expected revenue in this auction using the hint from part (a).

c. Do the two auction formats exhibit revenue equivalence?

d. For each auction format, how do bidders’ strategies and the seller’s revenue change with an increase in the number of bidders?

**18.11 Team effort**

Increasing the size of a team that creates a joint product may dull incentives, as this problem will illustrate.[16] Suppose $n$ partners together produce a revenue of $R = e_1 + \dots + e_n$; here $e_i$ is partner $i$’s effort, which costs him $c(e_i) = e_i^2/2$ to exert.

> **[Note 16]**　B. Holmström, “Moral Hazard in Teams,” *Bell Journal of Economics* (Autumn 1982): 324–40.

a. Compute the equilibrium effort and surplus (revenue minus effort cost) if each partner receives an equal share of the revenue.

b. Compute the equilibrium effort and average surplus if only one partner gets a share. Is it better to concentrate the share or disperse it?

c. Return to part (a) and take the derivative of surplus per partner with respect to $n$. Is surplus per partner increasing or decreasing in $n$? What is the limit as $n$ increases?

d. Some commentators say that ESOPs (employee stock ownership plans, whereby part of the firm’s shares are distributed among all its workers) are beneficial because they provide incentives for employees to work hard. What does your answer to part (c) say about the incentive properties of ESOPs for modern corporations, which may have thousands of workers?

## Behavioral Problem

**18.12 Nudging consumers into adverse selection**

The best-selling book Nudge suggests that rather than restricting consumer choice, nudging them toward wise options (lower calorie foods, lower-expense mutual funds), either by making those options the default or by providing clearer information about the features of the choices, might be a more efficient policy, allowing the subset of consumers who would benefit from other options to still choose them.[17] A recent paper by Benjamin Handel suggests that nudges may not be completely innocuous.[18] In insurance markets, nudging consumers toward policies that are better suited to their risk classes may exacerbate the adverse-selection problem on the overall market.

> **[Note 17]**　Richard Thaler and Cass Sunstein, *Nudge: Improving Decisions About Health, Wealth, and Happiness* (London: Penguin Books, 2009).

> **[Note 18]**　“Adverse Selection and Inertia in Health Insurance Markets: When Nudging Hurts,” *American Economic Review* 103 (December 2013).

To illustrate this point, we will return to Example 18.6 in the text, in which competitive firms offer automobile insurance to drivers with logarithmic utilities and initial wealth <span>&#36;</span>100,000, whose types (car colors) are private information. Owners of red cars have a 0.25 chance that their <span>&#36;</span>20,000 car is stolen; owners of gray cars have a 0.15 chance. Red cars make up 10 percent of the population and the remaining 90 percent are gray. The example showed that the equilibrium separating contracts involved full insurance for the <span>&#36;</span>20,000 loss at a <span>&#36;</span>5,000 premium, which is purchased by red-car owners, and partial insurance repaying <span>&#36;</span>3,021 (rounded off) in case of a loss at a <span>&#36;</span>453 premium, which is purchased by gray-car owners.

a. Following previous studies of insurance, to obtain a metric that combines welfare across consumers in the presence of uncertainty, Handel suggests computing the certainty equivalent for each consumer (the certain wealth that would give the consumer the same expected utility as in equilibrium—see the definition in Chapter 7) and then taking the average (weighted by the proportion of each type) of these certainty equivalents across consumers in the population. Compute the average certainty equivalent in the competitive equilibrium from Example 18.6.

b. Suppose that either because of inertia, misinformation, or other behavioral bias, some consumers end up choosing the “wrong” policy for his or her type. We will assume a very simple behavioral model here: Behavioral consumers are equally likely to choose any one of the available contracts. Assume further that all consumers of both types are behavioral. Throughout your answer to this part, hold the contracts mentioned in the statement of the question fixed. Compute the average certainty equivalent across consumers. A nudge is proposed that would provide enough information to convert the behavioral consumers from this part into the rational consumers of part (a). Use a comparison of your welfare results from this part to those from part (a) to argue that the proposed nudge enhances welfare.

c. Instead of fixing the contract terms, now suppose contract terms adjust to account for the actual cost of insurance provision given consumers’ behavioral biases. Find the competitive equilibrium. Compute the average certainty equivalent across consumers in this equilibrium. Compare your result to that from part (a) to prove that a nudge to convert behavioral consumers into the rational ones of part (a) reduces welfare.

Handel’s article does more than make this theoretical point. According to his estimates of demand for insurance (health, not auto, insurance in his study) at a large firm that makes up his sample, the average employee has <span>&#36;</span>2,000 of inertia, that is, he or she would not change insurance plans for less than <span>&#36;</span>2,000 of savings. This inertia keeps some high-risk consumers from switching into adequate insurance, a welfare loss. The offsetting welfare gain is that inertia keeps low-risk types in the pool for the fuller insurance contract, reducing the average cost of providing insurance, thus reducing competitive premiums. On balance, Handel estimates that the beneficial effects of inertia outweigh the harmful effects, implying that a nudge eliminating this inertia would reduce welfare, as in part (c).

## SUGGESTIONS FOR FURTHER READING

Bolton, P., and M. Dewatripont. *Contract Theory*. Cambridge, MA: MIT Press, 2005.

　　*Comprehensive graduate textbook treating all topics in this chapter and many other topics in contract theory.*

Krishna, V. *Auction Theory*. San Diego: Academic Press, 2002.

　　*Advanced text on auction theory.*

Lucking-Reiley, D. “Using Field Experiments to Test Equivalence between Auction Formats: Magic on the Internet.” *American Economic Review* (December 1999): 1063–80.

　　*Tests the revenue equivalence theorem by selling Magic playing cards over the Internet using various auction formats.*

Milgrom, P. “Auctions and Bidding: A Primer.” *Journal of Economic Perspectives* (Summer 1989): 3–22.

　　*Intuitive discussion of methods used and research questions explored in the field of auction theory.*

Rothschild, M., and J. Stiglitz. “Equilibrium in Competitive Insurance Markets: An Essay on the Economics of Imperfect Information.” *Quarterly Journal of Economics* (November 1976): 629–50.

　　*Presents a nice graphic treatment of the adverse selection problem. Contains ingenious illustrations of various possibilities for separating equilibria.*

Salanié, B. *The Economics of Contracts: A Primer*. Cambridge, MA: MIT Press, 1997.

　　*A concise treatment of contract theory at a deeper level than this chapter.*

Shavell, S. *Economic Analysis of Accident Law*. Cambridge, MA: Harvard University Press, 1987.

　　*Classic reference analyzing the effect of different laws on the level of precaution undertaken by victims and injurers. Discusses how the availability of insurance affects parties’ behavior.*

## EXTENSIONS: USING EXPERIMENTS TO MEASURE ASYMMETRIC-INFORMATION PROBLEMS

The chapter made the theoretical case that moral hazard and adverse selection are market imperfections with the potential to reduce welfare relative to a full-information setting. While a theoretical possibility, the empirical question remains whether these market imperfections are substantial in real-world markets. Perhaps asymmetric information is such a minor problem that an insurance or financial firm is safe to ignore it in designing contracts that it offers to consumers. Perhaps government intervention to remedy these market imperfections may cause more harm than good.

Even if it could somehow be established that asymmetric information is a serious imperfection in real-world markets, further study is useful to tease out which—moral hazard or adverse selection if not both—seems to be the major source of welfare loss. As we will discuss, the contract features or government policies that best address moral hazard may exacerbate adverse selection and vice versa.

Empirical study of asymmetric-information problems in real-world markets is difficult—almost by definition. If the firms, expert participants in the market with a profit incentive to obtain as much information as possible about consumers, themselves lack the information, how can an econometrician as an outside observer hope to measure the information in a study? One possibility is for the econometrician to use market outcomes to obtain some indirect estimate of the extent of asymmetric-information problems. In health insurance, for example, the number of doctor visits can be compared across insured and uninsured consumers and the difference can be attributed to consumer asymmetric information. This method would have difficulty distinguishing between moral hazard and adverse selection, however. Do insured consumers, who bear less of the cost out of their own pocket, seek more care for minor conditions than uninsured, a sort of moral hazard? Or do higher-risk consumers disproportionately buy insurance, an adverse-selection problem? Both would lead to a positive correlation between insurance and health expenditures. So this research design may not help tease apart the two asymmetric-information problems.

### E18.1 Natural and field experiments

Some of the prominent studies of asymmetric-information in consumer contracts such as insurance and finance resort to clever experiments to try to measure the importance of the different asymmetric-information problems. The experiments come in two forms: natural experiments and field experiments.

Natural experiments are not personally designed by the researcher but rather arise from significant natural events or government-policy changes that fortuitously produce data much as would a well-designed experiment. An example is the Finkelstein, et al. (2012) article, covered in detail below, which examined a program to expand Medicaid (free health insurance for poor) in Oregon in 2008. The budget was too limited to provide full coverage for all the eligible uninsured, so a lottery was used to determine coverage. The lottery eliminated adverse selection because selection into the insurance program was random. Thus lottery provided experimental conditions to study moral hazard in isolation. It is referred to as a “natural” experiment because Oregon did not design the lottery for research purposes but just as a way to address a budget constraint; only later did clever researchers realize the research opportunity the lottery provided. Another article we will cover using a natural experiment is Einav, Finkelstein, and Cullen (2010). The managers of various subdivisions of the large firm providing the study sample had leeway in choosing benefits for their employees, including the subsidy provided for various insurance policies. As a result, the employees in the subdivisions, who were otherwise very similar to each other, including on the dimension of health risks, faced different premiums for the same insurance. The firm did not vary premiums to subdivisions for research purposes; this was simply the result of the whims of subdivision managers who set benefits packages. Clever researchers realized that this premium variation provided an ideal natural experiment to study adverse selection, studying whether higher prices resulted in only the higher-risk consumers taking up the policies.

The two other articles we will study use field experiments, designed by researchers with the explicit intention to identify and measure asymmetric-information problems. The upside of a field experiment is that researchers have full control to make the experiment as clean and informative as possible. The downside is that because research budgets tend to be small, the scope of the experiments is generally limited, involving few participants and small transactions. The articles we study are notable in having substantially larger scope than the typical field experiment.

### E18.2 Extending the theory

Before diving into the empirical articles, we will extend the theory from the chapter in two useful ways. First, we will introduce a way to measure aggregate welfare in a population facing uncertainty. The idea is simple: The well-being of one consumer facing an uncertain situation can be measured by the certain income that the consumer would accept in lieu of participating in that situation, in other words, the certainty equivalent. The certainty equivalent for each consumer can be summed or averaged over them to obtain an aggregate welfare measure. Consumer surplus can be added to profits to obtain overall social welfare, although in the subsequent analysis we will consider perfectly competitive outcomes in which firms earn zero profit, so the average certainty equivalent will be all we need to determine social preferences over different outcomes.

Second, we will expand on the point made in the introduction that policies addressing one form of asymmetric-information problem can exacerbate the other form. We will show that a government mandate that all consumers obtain full insurance can eliminate adverse selection but can reduce welfare if moral hazard is the main information problem.

So as not to unduly delay our study of the empirical articles, we will make these theoretical points within the context of a familiar example of adverse selection involving insurance provided to risky drivers of red cars, with a 0.25 chance of theft of the <span>&#36;</span>20,000 car, and safe drives of gray cars, with a 0.15 chance of accident. Consumers have <span>&#36;</span>100,000 in initial wealth and logarithmic utility. In Example 18.6 in the text, we showed that the equilibrium with competitive insurers who cannot condition the policies on the car type involves two policies: full insurance ($x_H = 20,000, p_H = 5,000$) purchased by high-risk drivers and partial insurance ($x_L = 3,021, p_L = 453$) purchased by low-risk drivers. The certainty equivalent for high-risk types, $CE_H$, is easy to compute because they are fully insured, so have certain wealth of $CE_H = 100,000 - p_H = 95,000$. The certainty equivalent for low-risk drivers, $CE_L$, satisfies

$$\ln(CE_L) = 0.15\ln(100,000 - 20,000 - p_L + x_L) + 0.85\ln(100,000 - p_L),$$

which after substituting for $x_L$ and $p_L$ and exponentiating yields $CE_L = 96,793$ (all calculations rounded to the nearest digit). To obtain overall consumer surplus, we can compute the weighted average across consumers. Assuming as in Example 18.6 that 10 percent of consumers drive red cars and 90 percent gray, the weighted average is

$$(0.1)(95,000) + (0.9)(96,793) = 96,614.$$

This is our measure of welfare in the competitive equilibrium under adverse selection.

The government could consider various market interventions to address the adverse-selection problem. One possibility is a mandate that all consumers obtain full insurance, issuing a large fine to anyone who remains uninsured.[E1] A sufficiently high fine would induce all consumers to buy full insurance whatever the cost. With all consumers seeking full insurance, the competitive market ends up offering just the one full-insurance policy. The fair premium for this full insurance reflects the pooling of high- and low-risk consumers together, implying the average risk of accident is $(0.1)(0.25) + (0.9)(0.15) = 0.16$. The equilibrium premium under the mandate is $p = (0.16)(20,000) = 3,200$. All consumers end up with the same final wealth under this full-insurance policy, $100,000 - p = 96,800$. This is the per-consumer certainty equivalent associated with the mandate and in fact equals the certainty equivalent in the first best, <span>&#36;</span>186 per consumer greater than in the competitive equilibrium without a mandate. This exercise illustrates the role of a government-imposed mandate in addressing adverse selection.

Now suppose instead of adverse selection from Example 18.6, insurers confront the moral-hazard problem described in Example 18.3. That example has only one consumer type who has the option of installing a car alarm that costs <span>&#36;</span>1,750 that lowers the probability of theft from 0.25 to 0.15. The example showed that the competitive-equilibrium contract involved partial insurance with a payout in case of theft of $x = 3,374$ sold at a premium of $p = 506$. The partial insurance exposes the car owner to just enough risk to induce him or her to install the alarm. The certainty equivalent associated with this policy solves

$$\ln(CE) = 0.15\ln(100,000 - 20,000 - 1,750 - p + x) + 0.85\ln(100,000 - 1,750 - p),$$

subtracting the cost of the alarm from wealth in all states. Substituting the computed values of $x$ and $p$ and exponentiating yields $CE = 95,048$.

If the government mandates full insurance, the insured consumer has no incentive to install an alarm. The fair premium if the competitively supplied, full-insurance policy is thus $p = (0.25)(20,000) = 5,000$. The certainty equivalent associated with this policy is 95,000. In this case the mandate results in a <span>&#36;</span>48 per consumer reduction in the certainty equivalent and thus per welfare because the mandate precludes partial insurance and thus any incentives to take precaution.

This exercise illustrates the potential drawback of a government mandate and illustrates the value of policymakers knowing whether moral hazard or adverse selection is the major problem. The reasoning is not restricted to mandates; premium subsidies can have similar pros and cons. Armed with this theoretical understanding, we now turn to the articles using experiments to separately identify the level of each of these asymmetric-information problems.

> **[Note E1]**　The Affordable Care Act, popularly known as ObamaCare after the U.S. President who proposed it, involves an individual mandate enforced with a substantial fine. In 2015, the fine could amount to more than <span>&#36;</span>12,000 for a family with three children.

### E18.3 Moral Hazard in health insurance

When health economists talk about moral hazard in health care, what many have in mind is not that fuller insurance leads individuals to eat less healthy food, exercise less, or smoke. Rather, the main issue they have in mind is that individuals will consume more medical services if some or all is covered by insurance and less is paid out of pocket. Some health economists suggest that the rapid—some would say excessive—rise in health-care expenditures over the decades preceding the Affordable Care Act could be stemmed by offering less than full insurance, confronting consumers with copayments and deductibles. How much of an effect this policy would have depends on how responsive consumers are to prices, or in technical terms familiar to students using this text, on the elasticity of health-care expenditures with respect to price.

The Rand health insurance experiment, conducted by the Rand Corporation, funded by the U.S. government, was a large-scale field experiment, run over several years in the 1970s in a handful of cities involving nearly 6,000 participants. Researchers randomized subjects into policies involving 0, 25, 50, and 95 percent copayment rates and examined their expenditures over the sample period. Randomly assigning copayments to subjects removes any possibility of adverse selection in the form of riskier consumers choosing policies with lower copayments. The expenditures associated with different copayments represent those that a random, and thus typical, consumer would make faced with paying that percentage out of pocket.

The Manning et al. (1987) article reports the results from the study; some of the key results are reproduced in Table 18.2. In essence, the entries in Table 18.2 represent points on the average individual’s demand curve for health care, taking the various copayment levels to represent prices facing the consumer and taking health-care expenditures as a money metric for the quantity of health care the consumer utilizes.

**Table 18.2　Key Results from Rand Health Insurance Experiment**

![Table 18.2](../images/chapter18/table18-2-rand-health-insurance-experiment.png)

<!--
\caption{Key Results from Rand Health Insurance Experiment}
\label{tab:rand-health-insurance-experiment}
\begin{tabular}{ccc}
\hline
Assigned Copayment (\%) & Adjusted Annual Expenditure (1984 \$) & Individuals \\ \hline
0 & 750 & 1{,}893 \\ \hline
25 & 617 & 1{,}137 \\ \hline
50 & 573 & 383 \\ \hline
95 & 540 & 1{,}120 \\ \hline
\end{tabular}
-->

![Figure E18.1](../images/chapter18/fig18-e1-welfare-loss-moral-hazard-rand.png)

*Figure E18.1　Welfare Loss from Moral Hazard in Rand Health Insurance Experiment*

Filled circles are average expenditures for different copayments from the Manning et al. (1987) study. Individual consumer demand $p(q)$ estimated as the regression line fitting the circles, weighted by size (proportional to number of observations in group). Marginal cost curve $mc(q)$ is a horizontal line of height 1 = 100%. First-best social welfare equals the area of triangle $ABC$. A consumer facing no copayment will overconsume healthcare, leading to deadweight loss equal to the area of triangle $CDE$. The deadweight loss from a reduction in copayment from 50% to 25% is shown as the shaded trapezoid.

The four points from Table 18.2 are graphed in Figure E18.1 as dots.[E2] The size of the dots is proportional to the number of individuals assigned that copayment. Assuming the average individual’s demand is linear, it can be estimated as the regression line labeled $p(q)$ that best fits the points (weighted by their size), which turns out to have the equation

$$p = 288 - 0.39q. \tag{i}$$

The dotted line is the marginal cost curve for health care, $mc(q)$. Given that we are using dollars expended as the measure of the quantity of health care utilized by the consumer, it is natural to take $mc(q)$ as a horizontal line of height 1 (or equivalently 100 percent).[E3] The demand and cost curves can be used to compute consumer surplus and welfare here for health care as we did for other sorts of goods. As usual, the socially efficient outcome is as usual given by point at which demand intersects marginal cost. Hence first-best surplus is given by the area of shaded triangle $ABC$. Using Equation i, one can derive the coordinates of points $A$, $B$, and $C$ and use these to compute the area of triangle $ABC$:

$$\frac{1}{2}(AB)(BC) = \frac{1}{2}(288 - 100)(483) \approx 45,400. \tag{ii}$$

Reducing the copayment below 100 percent leads to overconsumption. In the extreme, with no copayment, the consumer utilizes health care up to point $E$. The deadweight loss from this overconsumption is given by the area of triangle $CDE$. Again using Equation i, one can find the coordinates of points $D$ and $E$ and use these one can use to compute area of triangle $CDE$:

$$\frac{1}{2}(CD)(DE) = \frac{1}{2}(100)(739 - 483) \approx 12,800. \tag{iii}$$

Expressed as a percentage of first-best surplus, deadweight loss from moral hazard is 12,800/45,400 = 28%. This is a fairly small deadweight loss considering the drastic change involved, moving from a situation in which the consumer pays everything out of pocket to one in which he or she pays nothing. A more realistic change might to increase drop the copayment from 50 percent to 25 percent, increasing deadweight loss by the area of the shaded trapezoid in the figure, less than 9 percent of the first-best surplus given by the area of $ABC$.

The reason for the relatively small deadweight loss is that the estimated demand curve is quite inelastic. For example, at the midway point between points $C$ and $E$, involving a 50 percent copayment, one can show that this elasticity is −0.2. At a copayment of 25 percent, the elasticity is even lower, −0.1. These elasticities are close to the low end for nonexperimental studies conducted before the Rand experiment, which ranged anywhere from −0.1 to −2.1. The larger (in absolute value) estimates from previous nonexperimental studies likely resulted from the confounding effects of adverse selection. Once these confounding effects are purged, health-care expenditures show little price sensitivity. This is an important result, suggesting that confronting consumers with more of the cost of their health-care decisions will not stem much of the increase in medical expenditures.

It is worth emphasizing how rare the Rand experiment is in economics. It is hard to think of even a handful of cases in which the government or any funder agreed to the tens or hundreds of millions of dollars necessary to fund a large-scale field experiment designed by researchers for study purposes.

The Oregon health insurance experiment studied by Finkelstein, et al. (2012) is also large scale but is a natural rather than field experiment. Wanting to expand its Medicaid program (subsidized medical insurance for the poor) but with facing a tight budget constraint, in 2008 Oregon decided to use a lottery to allocate the insurance to eligible citizens. The authors of the study realized that, although it was not Oregon’s intention, the lottery provides exactly the random allocation that eliminates adverse selection, allowing them to measure the pure effect of moral hazard. The scale was enormous, with 90,000 individuals signing up to be part of the lottery. Because this was a natural not a field experiment, the design did not allow for clean estimation of a price elasticity of health-care demand. Instead, it allows the researchers to measure how much poor people increase their health-care utilization when they have access to formal insurance rather than having to rely on paying out of pocket, borrowing money, or skipping bill paying outright. The authors found that access to Medicaid increased health-care expenditures by <span>&#36;</span>778, about a 25 percent increase. The expenditures appeared to have beneficial effects, reducing self reports of financial strain by over 30 percent and increasing self reports of being in good health by 25 percent. While health economists have focused on the problem that full insurance may cause overconsumption of medical services, this study hints at the contrasting possibility that a lack of insurance may cause underconsumption.

> **[Note E2]**　The idea of estimating demand by fitting a regression line to group means and using this demand curve to calculate welfare and deadweight loss was introduced by Einav, Finkelstein, and Cullen (2010), studied in the next section. They apply the methodology to compute the deadweight loss due to adverse selection. We mirror their methods here to compute the deadweight loss due to moral hazard.

> **[Note E3]**　The assumption that $mc(q)$ is a horizontal line of height 1 = 100%, while natural, is not completely general. If health care is supplied by imperfect competitors at some markup over costs, then the social cost of health care will be less than the amount expended on it (some of the expenditure will flow to the health-care providers as a rent). Alternatively assuming $mc(q)$ is less than 100 percent will generally reduce the estimates of deadweight loss from moral hazard.

### E18.4 Adverse selection in health insurance

The experimental studies in the previous section sought to measure pure moral hazard putting aside adverse selection. The article by Einav, Finkelstein, and Cullen (2010) examined a natural experiment that can be used to go in the opposite direction, measuring pure adverse selection putting aside moral hazard. They studied the administrative data from Alcoa, one of the world’s largest lightweight metal manufacturer. The conglomerate’s seven divisions were run by different managers who had the responsibility of setting the terms of the benefits packages including the premiums for two health insurance policies that employees could choose between: a basic policy and a “gold” policy involving fuller insurance and a surcharge. The price variation across divisions seemed to be fairly random, having little to do with the makeup of the divisions’ risk pools, which appeared fairly similar to each other based on data on previous years’ expenditures.

Table 18.3 reproduces some key results. The different percentages of employees taking up the gold policy at the different surcharges across the divisions in effect trace out points along the demand curve for gold insurance. The points are drawn in Figure E18.2 as filled circles, and the solid line fitting the points (weighted by number of observations) is labeled $P(Q)$. This is not an individual’s demand curve as in the previous figure but market demand (where a market in this context is one of Alcoa’s divisions). The average cost of serving consumers selecting the gold policy in each division are drawn as open circles and the dotted line fitting these points is labeled $AC(Q)$. The equations for these lines are

$$P(Q) = 1,081 - 1,023Q. \tag{iv}$$

$$AC(Q) = 585 - 198Q. \tag{v}$$

**Table 18.3　Key Results from Alcoa Experiment**

![Table 18.3](../images/chapter18/table18-3-alcoa-experiment.png)

<!--
\caption{Key Results from Alcoa Experiment}
\label{tab:alcoa-experiment}
\begin{tabular}{cccc}
\hline
Premium Difference (2004 \$) & Fraction Choosing “Gold” Contract & Average Cost (2004 \$) & Individuals \\ \hline
384 & 0.67 & 451 & 2{,}939 \\ \hline
466 & 0.66 & 499 & 67 \\ \hline
495 & 0.64 & 459 & 526 \\ \hline
570 & 0.46 & 493 & 199 \\ \hline
659 & 0.49 & 489 & 41 \\ \hline
\end{tabular}
-->

![Figure E18.2](../images/chapter18/fig18-e2-welfare-loss-adverse-selection-alcoa.png)

*Figure E18.2　Welfare Loss from Adverse Selection in Alcoa Experiment*

Filled circles are percentage of employees taking up “gold” policy at surcharge in each Alcoa division in Einav, Finkelstein, and Cullen (2010) study. Open circles are average cost of serving consumers selecting “gold” policy in division. Circle size proportional to log of observations in division. Solid demand curve $P(Q)$ fitted to filled circles. Dotted average cost curve $AC(Q)$ fitted to open circles; its downward slope indicates presence of adverse selection. First-best social welfare equals area of triangle $ACE$. Competitive market undersupplies insurance, leading to deadweight loss equal to the area of triangle $BCD$.

How does adverse selection show up in this figure? The presence of adverse selection boils down to the fact that $AC(Q)$ is downward sloping. The downward slope here has nothing to do with economies of scale in insurance provision. By construction, the only cost accounted for entering into here comes from payouts for medical expenses. The downward slope here comes from differences in medical risks for consumers who buy at different prices. The consumers who choose the gold policy when a high surcharge is imposed have high medical costs on average in the subsequent year. The additional consumers who are induced to choose the policy at lower surcharges have lower medical costs, pulling down the average. In the pared-down model of adverse selection in insurance studied in the chapter, there is no other possibility than for $AC(Q)$ to slope down. Consumers only differed in the probability of a claim, so high-demand consumers were necessarily high-cost consumers. This need not be the case in the real world. In a richer environment, consumers may differ in their health, risk aversion, and many other dimensions. The highest demand consumers may not expect many medical charges but just very risk averse. In that case, there may be the opposite of adverse selection—advantageous selection—and $AC(Q)$ may slope up. The estimates from the Alcoa experiment indicate that in that setting there is adverse selection because $AC(Q)$ slopes down.

Assuming insurance is competitively supplied, equilibrium will be determined by the breakeven point, where $P(Q) = AC(Q)$. Call the associated equilibrium quantity $Q_c$, which one can see from the graph is $Q_c = 60\%$. This is not the efficient quantity. The first best is achieved at the point at which $P(Q) = MC(Q)$, generating social welfare equal to the area of triangle $ACE$ in the figure. Call the socially efficient quantity $Q_s$, which one can see from the graph is $Q_s = 80\%$. Because $MC(Q) < AC(Q)$ when $AC(Q)$ is downward sloping, $P(Q)$ intersects $MC(Q)$ at a greater quantity than where it intersects $AC(Q)$, i.e., $Q_s > Q_c$.[E4] Welfare is lost when consumers between $Q_c$ and $Q_s$ are not served because they value the insurance more than the marginal cost of serving them. However, to induce them to buy would require such a steep price drop that average cost could no longer be covered, preventing competitive firms from breaking even. The deadweight loss from undersupply of insurance due to adverse selection equals the area of the shaded triangle:

$$\frac{1}{2}[AC(Q_c) - MC(Q_c)](Q_s - Q_c) = \frac{1}{2}(466 - 347)(80\% - 60\%) \approx 12.$$

As we have scaled quantity as percentage of eligible consumers taking up the gold policy, this <span>&#36;</span>12 figure represents the deadweight loss per consumer due to adverse selection in this market, a very small number, only 6 percent of first-best welfare given by the area of triangle $ACE$.

Having worked so hard on the calculations, it is worth circling back to reconsider what made the Alcoa divisions an ideal natural experiment for these purposes. The calculations required an estimate of the demand curve for insurance. If managers had chosen the surcharge for the gold plan strategically, say to economize on benefit expenses, maximize employee well-being, or achieve some other goal, and they shared the same goal, then the only reason prices would have differed across the divisions is that the underlying populations were systematically different. Instead of having six points on the same demand curve, the observations from the different divisions would be individual points on six different demand curves. But one point does not determine a line, so there would be no way to estimate the required demand curve. What made the Alcoa experiment unique is that managers set the surcharges in a seemingly random way, resulting in price variation even though the population of employees was fairly similar across divisions (as the authors argue).

> **[Note E4]**　The expression for $AC(Q)$ in Equation v can be used to compute total cost, which can be differentiated to find $MC(Q) = 585 - 396 Q$. The demand and cost equations can be used to solve for precise values of $Q_c$ and $Q_s$ rather than “eyeballing” them from the figure.

### E18.5 Asymmetric Information in Consumer Credit

Asymmetric information is not solely a problem in insurance markets. Karlan and Zinman (2009) study the extent of adverse selection and moral hazard in consumer credit markets. A high interest rate may generate adverse selection if it ends up attracting only those high-risk borrowers unfazed by the interest rate because they are unlikely to pay the loan back in any event. High interest rates may also generate moral hazard: Why work hard and live frugally if most of the benefit is siphoned off by burdensome repayments? Putting asymmetric information aside, a higher interest rate can lead to more defaults through a simple liquidity effect: Higher interest rates lead to higher repayments, which may be difficult to afford on a given budget. Like the Alcoa experiment, this one also involves a large firm, in this case one of the largest micro-lenders in South Africa, specializing in high-interest loans (annual interest rates of around 200 percent) to high-risk borrowers. The authors designed a way to separately measure adverse selection and moral hazard in the same field experiment, implemented by the firm.

One wonders how the researchers were able to convince a for-profit firm to invest the considerable resources needed to run such a large-scale field experiment, involving over 4,000 customers. At the same time researchers were uncovering deep insights about asymmetric information, the firm likely thought it could learn about its customer base, allowing it to offer more profitable loan products in the future. The trend toward the use of data analytics to improve a firm’s performance (following the example of the Oakland A’s baseball team in Moneyball) may open up a wealth of opportunities for researchers to run field experiments to answer longstanding economic questions.

Their ingenious design randomly selected customers to receive one of three different interest rates in a flyer advertising a new loan product. Upon applying for loan, some consumers were randomly selected to receive a pleasant surprise in the form of a reduction in the actual interest rate. Variation in the advertised rate tests for pure adverse selection, in particular whether only the worst credit risks were attracted by the highest interest rates. Surprise variation in the actual rate offered to consumers receiving the same advertised rate holds constant selection (customers cannot select whether to apply based on a factor they could not have anticipated), isolating the moral-hazard and liquidity effects of high interest rates. A final treatment involved a surprise reward for timely repayment in the form of the promise to extend future loans at attractive rates, also randomized among customers. This treatment allows for a relatively clean test of moral hazard because the reward only comes in the future so does not relax present liquidity constraints.

The authors found that variation in the advertised interest rate had little effect on the probability of consumer default, suggesting that adverse selection may not be important in this market. Surprise variation in the actual interest rate also had little effect. The surprise reward for timely repayment had the significant effect, eliminating about 1/5 of total defaults, suggesting that moral hazard is an important force in this market.

### E18.6 Summary

None of these experiments alone provides the final answer on how much welfare is lost to asymmetric-information problems across the economy. At best each provides an isolated case study of one type of contract in a small subpopulation (one firm or one income group in one state). However, the accumulation of case studies can start to show general patterns. In addition, these prominent studies often provided conceptual and methodological advances aiding follow-on research. The pattern emerging from the handful of experiments surveyed here is that moral hazard is a more important than adverse selection as a source of asymmetric information and deadweight loss.

## REFERENCES

Einav, L., A. Finkelstein, and M. R. Cullen, “Estimating Welfare in Insurance Markets Using Variation in Prices.” *Quarterly Journal of Economics* 125 (August 2010): 877–921.

Finkelstein, A., et al., “The Oregon Health Insurance Experiment: Evidence from the First Year.” *Quarterly Journal of Economics* 127 (August 2012): 1057–1106.

Karlan, D. and J. Zinman, “Observing Unobservables: Identifying Information Asymmetries with a Consumer Credit Field Experiment.” *Econometrica* 77 (November 2009): 1993–2008.

Lewis, M. *Moneyball: The Art of Winning an Unfair Game*. New York: Norton, 2003.

Manning, W. G., et al., “Health Insurance and the Demand for Medical Care: Evidence from a Randomized Experiment.” *American Economic Review* 77 (June 1987): 251–77.
