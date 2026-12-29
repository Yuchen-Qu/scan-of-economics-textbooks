---
title: "Chapter 7: Uncertainty"
book: "Nicholson & Snyder, Microeconomic Theory: Basic Principles and Extensions, 12th Edition"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\中级微观经济学\\英文教材\\(Walter_Nicholson;_Christopher_M._Snyder)_Microeconomic_Theory_Basic_Principles_and_Extensions_12th_Edition.pdf"
pdf_pages: "231-270"
printed_pages: "207-246"
transcribed: "2026-12-25"
---

# Chapter 7　Uncertainty

In this chapter we explore some of the basic elements of the theory of individual behavior in uncertain situations. We discuss why individuals do not like risk and the various methods (buying insurance, acquiring more information, and preserving options) they may adopt to reduce it. More generally, the chapter is intended to provide a brief introduction to issues raised by the possibility that information may be imperfect when individuals make utility-maximizing decisions. The Extensions section provides a detailed application of the concepts in this chapter to the portfolio problem, a central problem in financial economics. Whether a well-informed person can take advantage of a poorly informed person in a market transaction (asymmetric information) is a question put off until Chapter 18.

## 7.1 MATHEMATICAL STATISTICS

Many of the formal tools for modeling uncertainty in economic situations were originally developed in the field of mathematical statistics. Some of these tools were reviewed in Chapter 2, and in this chapter we will make a great deal of use of the concepts introduced there. Specifically, four statistical ideas will recur throughout this chapter.

- **Random variable:** A random variable is a variable that records, in numerical form, the possible outcomes from some random event.[1]

> **[Note 1]**　When it is necessary to distinguish between random variables and nonrandom variables, we will use the notation $\tilde{x}$ to denote the fact that the variable $x$ is random in that it takes on a number of potential randomly determined outcomes. Often, however, it will not be necessary to make the distinction because randomness will be clear from the context of the problem.

- **Probability density function (PDF):** A function $f(x)$ that shows the probabilities associated with the possible outcomes from a random variable.
- **Expected value of a random variable:** The outcome of a random variable that will occur “on average.” The expected value is denoted by $E(x)$. If $x$ is a discrete random variable with $n$ outcomes, then $E(x) = \sum_{i=1}^n x_i f(x_i)$. If $x$ is a continuous random variable, then $E(x) = \int_{-\infty}^{+\infty} x f(x)\,dx$.
- **Variance and standard deviation of a random variable:** These concepts measure the dispersion of a random variable about its expected value. In the discrete case, $\operatorname{Var}(x) = \sigma_x^2 = \sum_{i=1}^n [x_i - E(x)]^2 f(x_i)$; in the continuous case, $\operatorname{Var}(x) = \sigma_x^2 = \int_{-\infty}^{+\infty} [x - E(x)]^2 f(x)\,dx$. The standard deviation is the square root of the variance.

As we shall see, all these concepts will come into play when we begin looking at the decision-making process of a person faced with a number of uncertain outcomes that can be conceptually represented by a random variable.

## 7.2 FAIR GAMBLES AND THE EXPECTED UTILITY HYPOTHESIS

A “fair” gamble is a specified set of prizes and associated probabilities that has an expected value of zero. For example, if you flip a coin with a friend for a dollar, the expected value of this gamble is zero because

$$E(x) = 0.5(+1) + 0.5(-1) = 0, \tag{7.1}$$

where wins are recorded with a plus sign and losses with a minus sign. Similarly, a game that promised to pay you <span>&#36;</span>10 if a coin came up heads but would cost you only <span>&#36;</span>1 if it came up tails would be “unfair” because

$$E(x) = 0.5(+10) + 0.5(-1) = 4.50. \tag{7.2}$$

This game can easily be converted into a fair game, however, simply by charging you an entry fee of <span>&#36;</span>4.50 for the right to play.

It has long been recognized that most people would prefer not to take fair gambles.[2] Although people may wager a few dollars on a coin flip for entertainment purposes, they would generally balk at playing a similar game whose outcome was +<span>&#36;</span>1 million or −<span>&#36;</span>1 million. One of the first mathematicians to study the reasons for this unwillingness to engage in fair bets was Daniel Bernoulli in the eighteenth century.[3] His examination of the famous St. Petersburg paradox provided the starting point for virtually all studies of the behavior of individuals in uncertain situations.

> **[Note 2]**　The gambles discussed here are assumed to yield no utility in their play other than the prizes; hence the observation that many individuals gamble at “unfair” odds is not necessarily a refutation of this statement. Rather, such individuals can reasonably be assumed to be deriving some utility from the circumstances associated with the play of the game. Therefore, it is possible to differentiate the consumption aspect of gambling from the pure risk aspect.
>
> **[Note 3]**　The paradox is named after the city where Bernoulli's original manuscript was published. The article has been reprinted as D. Bernoulli, “Exposition of a New Theory on the Measurement of Risk,” *Econometrica* 22 (January 1954): 23–36.

### 7.2.1 St. Petersburg paradox

In the St. Petersburg paradox, the following gamble is proposed: A coin is flipped until a head appears. If a head first appears on the $n$th flip, the player is paid <span>&#36;</span>$2^n$. This gamble has an infinite number of outcomes (a coin might be flipped from now until doomsday and never come up a head, although the likelihood of this is small), but the first few can easily be written down. If $x_i$ represents the prize awarded when the first head appears on the $i$th trial, then

$$x_1 = 2,\ x_2 = 4,\ x_3 = 8,\ \ldots,\ x_n = 2^n. \tag{7.3}$$

The probability of getting a head for the first time on the $i$th trial is $(1/2)^i$; it is the probability of getting $(i - 1)$ tails and then a head. Hence the probabilities of the prizes given in Equation 7.3 are

$$\pi_1 = \frac{1}{2},\ \pi_2 = \frac{1}{4},\ \pi_3 = \frac{1}{8},\ \ldots,\ \pi_n = \frac{1}{2^n}. \tag{7.4}$$

Therefore, the expected value of the gamble is infinite:

$$E(x) = \sum_{i=1}^{\infty} \pi_i x_i = \sum_{i=1}^{\infty} (1/2^i)2^i = 1 + 1 + 1 + \cdots + 1 + \cdots = \infty. \tag{7.5}$$

Some introspection, however, should convince anyone that no player would pay very much (much less than infinity) to take this bet. If we charged <span>&#36;</span>1 billion to play the game, we would surely have no takers, despite the fact that <span>&#36;</span>1 billion is still considerably less than the expected value of the game. This then is the paradox: Bernoulli's gamble is in some sense not worth its (infinite) expected dollar value.

## 7.3 EXPECTED UTILITY

Bernoulli's solution to this paradox was to argue that individuals do not care directly about the dollar prizes of a gamble; rather, they respond to the utility these dollars provide. If we assume that the marginal utility of wealth decreases as wealth increases, the St. Petersburg gamble may converge to a finite expected utility value even though its expected monetary value is infinite. Because the gamble only provides a finite expected utility, individuals would only be willing to pay a finite amount to play it. Example 7.1 looks at some issues related to Bernoulli's solution.

**Example 7.1　Bernoulli's Solution to the Paradox and Its Shortcomings**

Suppose, as did Bernoulli, that the utility of each prize in the St. Petersburg paradox is given by

$$U(x_i) = \ln(x_i). \tag{7.6}$$

This logarithmic utility function exhibits diminishing marginal utility (i.e., $U' > 0$ but $U'' < 0$), and the expected utility value of this game converges to a finite number:

$$\text{expected utility} = \sum_{i=1}^{\infty} \pi_i U(x_i) = \sum_{i=1}^{\infty} \frac{1}{2^i}\ln(2^i). \tag{7.7}$$

Some manipulation of this expression yields[4] the result that the expected utility from this gamble is 1.39. Therefore, an individual with this type of utility function might be willing to invest resources that otherwise yield up to 1.39 units of utility (a certain wealth of approximately <span>&#36;</span>4 provides this utility) in purchasing the right to play this game. Thus, assuming that the large prizes promised by the St. Petersburg paradox encounter diminishing marginal utility permitted Bernoulli to offer a solution to the paradox.

> **[Note 4]**　Proof: expected utility $= \sum_{i=1}^{\infty} \frac{i}{2^i} \cdot \ln 2 = \ln 2 \sum_{i=1}^{\infty} \frac{i}{2^i}$. But the value of this final infinite series can be shown to equal 2. Hence expected utility $= 2 \ln 2 \approx 1.39$.

**Unbounded utility.** Unfortunately, Bernoulli's solution to the St. Petersburg paradox does not completely solve the problem. As long as there is no upper bound to the utility function, the paradox can be regenerated by redefining the gamble's prizes. For example, with the logarithmic utility function, prizes can be set as $x_i = e^{2^i}$, in which case

$$U(x_i) = \ln(e^{2^i}) = 2^i \tag{7.8}$$

and the expected utility from the gamble would again be infinite. Of course, the prizes in this redefined gamble are large. For example, if a head first appears on the fifth flip, a person would win $e^{2^5} = 79$ trillion, although the probability of winning this would be only $1/2^5 = 0.031$. The idea that people would pay a great deal (say, trillions of dollars) to play games with small probabilities of such large prizes seems, to many observers, to be unlikely. Hence in many respects the St. Petersburg game remains a paradox.

**QUERY:** Here are two alternative solutions to the St. Petersburg paradox. For each, calculate the expected value of the original game.

1. Suppose individuals assume that any probability less than 0.01 is in fact zero.
2. Suppose that the utility from the St. Petersburg prizes is given by

$$U(x_i) = \begin{cases} x_i & \text{if } x_i \le 1{,}000{,}000, \\ 1{,}000{,}000 & \text{if } x_i > 1{,}000{,}000. \end{cases}$$

## 7.4 THE VON NEUMANN–MORGENSTERN THEOREM

Among many contributions relevant to Part 3 of our text, in their book *The Theory of Games and Economic Behavior*, John von Neumann and Oscar Morgenstern developed a mathematical foundation for Bernoulli's solution to the St. Petersburg paradox.[5] In particular, they laid out basic axioms of rationality and showed that any person who is rational in this way would make choices under uncertainty as though he or she had a utility function over money $U(x)$ and maximized the expected value of $U(x)$ (rather than the expected value of the monetary payoff $x$ itself). Although most of these axioms seem eminently reasonable at first glance, many important questions about their tenability have been raised.[6] We will not pursue these questions here, however.

> **[Note 5]**　J. von Neumann and O. Morgenstern, *The Theory of Games and Economic Behavior* (Princeton, NJ: Princeton University Press, 1944). The axioms of rationality in uncertain situations are discussed in the book's appendix.
>
> **[Note 6]**　For a discussion of some of the issues raised in the debate over the von Neumann–Morgenstern axioms, especially the assumption of independence, see C. Gollier, *The Economics of Risk and Time* (Cambridge, MA: MIT Press, 2001), chap. 1.

### 7.4.1 The von Neumann–Morgenstern utility index

To begin, suppose that there are $n$ possible prizes that an individual might win by participating in a lottery. Let these prizes be denoted by $x_1, x_2, \ldots, x_n$, and assume that these have been arranged in order of ascending desirability. Therefore, $x_1$ is the least preferred prize for the individual and $x_n$ is the most preferred prize. Now assign arbitrary utility numbers to these two extreme prizes. For example, it is convenient to assign

$$U(x_1) = 0,\qquad U(x_n) = 1, \tag{7.9}$$

but any other pair of numbers would do equally well.[7] Using these two values of utility, the point of the von Neumann–Morgenstern theorem is to show that a reasonable way exists to assign specific utility numbers to the other prizes available. Suppose that we choose any other prize, say, $x_i$. Consider the following experiment. Ask the individual to state the probability, say, $\pi_i$, at which he or she would be indifferent between $x_i$ with certainty, and a gamble offering prizes of $x_n$ with probability $\pi_i$ and $x_1$ with probability $1 - \pi_i$. It seems reasonable (although this is the most problematic assumption in the von Neumann–Morgenstern approach) that such a probability will exist: The individual will always be indifferent between a gamble and a sure thing, provided that a high enough probability of winning the best prize is offered. It also seems likely that $\pi_i$ will be higher the more desirable $x_i$ is; the better $x_i$ is, the better the chance of winning $x_n$ must be to get the individual to gamble. Therefore, the probability $\pi_i$ measures how desirable the prize $x_i$ is. In fact, the von Neumann–Morgenstern technique defines the utility of $x_i$ as the expected utility of the gamble that the individual considers equally desirable to $x_i$:

$$U(x_i) = \pi_i U(x_n) + (1 - \pi_i)U(x_1). \tag{7.10}$$

> **[Note 7]**　Technically, a von Neumann–Morgenstern utility index is unique only up to a choice of scale and origin—that is, only up to a “linear transformation.” This requirement is more stringent than the requirement that a utility function be unique up to a monotonic transformation.

Because of our choice of scale in Equation 7.9, we have

$$U(x_i) = \pi_i \cdot 1 + (1 - \pi_i) \cdot 0 = \pi_i. \tag{7.11}$$

By judiciously choosing the utility numbers to be assigned to the best and worst prizes, we have been able to devise a scale under which the utility index attached to any other prize is simply the probability of winning the top prize in a gamble the individual regards as equivalent to the prize in question. This choice of utility indices is arbitrary. Any other two numbers could have been used to construct this utility scale, but our initial choice (Equation 7.9) is a particularly convenient one.

### 7.4.2 Expected utility maximization

In line with the choice of scale and origin represented by Equation 7.9, suppose that a utility index $\pi_i$ has been assigned to every prize $x_i$. Notice in particular that $\pi_1 = 0$, $\pi_n = 1$, and that the other utility indices range between these extremes. Using these utility indices, we can show that a “rational” individual will choose among gambles based on their expected “utilities” (i.e., based on the expected value of these von Neumann–Morgenstern utility index numbers).

As an example, consider two gambles. Gamble $A$ offers $x_2$ with probability $a$ and $x_3$ with probability $1 - a$. Gamble $B$ offers $x_4$ with probability $b$ and $x_5$ with probability $1 - b$. We want to show that this person will choose gamble $A$ if and only if the expected utility of gamble $A$ exceeds that of gamble $B$. Now for the gambles:

$$\begin{aligned} \text{expected utility of } A &= E_A[U(x)] = aU(x_2) + (1-a)U(x_3), \\ \text{expected utility of } B &= E_B[U(x)] = bU(x_4) + (1-b)U(x_5). \end{aligned} \tag{7.12}$$

The notation for the expected values of these gambles uses a subscript to indicate the gamble that is being evaluated in each case. This is the same convention used statistics to subscript the expectations operator $E$ when one needs to be clear about which probability density function is meant when several are being discussed. What are called “gambles” in this chapter are nothing other than different probability density functions over $x$. Substituting the utility index numbers (i.e., $\pi_2$ is the “utility” of $x_2$, and so forth) gives

$$\begin{aligned} E_A[U(x)] &= a\pi_2 + (1-a)\pi_3, \\ E_B[U(x)] &= b\pi_4 + (1-b)\pi_5. \end{aligned} \tag{7.13}$$

We wish to show that the individual will prefer gamble $A$ to gamble $B$ if and only if

$$E_A[U(x)] > E_B[U(x)]. \tag{7.14}$$

To show this, recall the definitions of the utility index. The individual is indifferent between $x_2$ and a gamble promising $x_1$ with probability $1 - \pi_2$ and $x_n$ with probability $\pi_2$. We can use this fact to substitute gambles involving only $x_1$ and $x_n$ for all utilities in Equation 7.13 (even though the individual is indifferent between these, the assumption that this substitution can be made implicitly assumes that people can see through complex lottery combinations). After a bit of messy algebra, we can conclude that gamble $A$ is equivalent to a gamble promising $x_n$ with probability $a\pi_2 + (1-a)\pi_3$, and gamble $B$ is equivalent to a gamble promising $x_n$ with probability $b\pi_4 + (1-b)\pi_5$. The individual will presumably prefer the gamble with the higher probability of winning the best prize. Consequently, he or she will choose gamble $A$ if and only if

$$a\pi_2 + (1-a)\pi_3 > b\pi_4 + (1-b)\pi_5. \tag{7.15}$$

But this is precisely what we wanted to show in Equation 7.14. Consequently, we have proved that an individual will choose the gamble that provides the highest level of expected (von Neumann–Morgenstern) utility. We now make considerable use of this result, which can be summarized as follows.

**OPTIMIZATION PRINCIPLE　Expected utility maximization.** If individuals obey the von Neumann–Morgenstern axioms of behavior in uncertain situations, they will act as though they choose the option that maximizes the expected value of their von Neumann–Morgenstern utility.

## 7.5 RISK AVERSION

Economists have found that people tend to avoid risky situations, even if the situation amounts to a fair gamble. For example, few people would choose to take a <span>&#36;</span>10,000 bet on the outcome of a coin flip, even though the average payoff is 0. The reason is that the gamble's money prizes do not completely reflect the utility provided by the prizes. The utility that people obtain from an increase in prize money may increase less rapidly than the dollar value of these prizes. A gamble that is fair in money terms may be unfair in utility terms and thus would be rejected.

In more technical terms, extra money may provide people with decreasing marginal utility. A simple example can help explain why. An increase in income from, say, <span>&#36;</span>40,000 to <span>&#36;</span>50,000 may substantially increase a person's well-being, ensuring he or she does not have to go without essentials such as food and housing. A further increase from <span>&#36;</span>50,000 to <span>&#36;</span>60,000 allows for an even more comfortable lifestyle, perhaps providing tastier food and a bigger house, but the improvement will likely not be as great as the initial one.

Starting from a wealth of <span>&#36;</span>50,000, the individual would be reluctant to take a <span>&#36;</span>10,000 bet on a coin flip. The 50 percent chance of the increased comforts that he or she could have with <span>&#36;</span>60,000 does not compensate for the 50 percent chance that he or she will end up with <span>&#36;</span>40,000 and perhaps have to forgo some essentials.

These effects are only magnified with riskier gambles, that is, gambles having even more variable outcomes.[8] The person with initial wealth of <span>&#36;</span>50,000 would likely be even more reluctant to take a <span>&#36;</span>20,000 bet on a coin flip because he or she would face the prospect of ending up with only <span>&#36;</span>30,000 if the flip turned out badly, severely cutting into life's essentials. The equal chance of ending up with <span>&#36;</span>70,000 is not adequate compensation. On the other hand, a bet of only <span>&#36;</span>1 on a coin flip is relatively inconsequential. Although the person may still decline the bet, he or she would not try to do so because his or her ultimate wealth hardly varies with the outcome of the coin toss.

> **[Note 8]**　Often the statistical concepts of variance and standard deviation are used to measure. We will do so at several places later in this chapter.

### 7.5.1 Risk aversion and fair gambles

These arguments are illustrated in Figures 7.1 and 7.2. Here $W_0$ represents an individual's current wealth and $U(W)$ is a von Neumann–Morgenstern utility function (just called a utility function from now on), which reflects how he or she feels about various levels of wealth.[9] In the figures, $U(W)$ is drawn as a concave function to reflect the assumption of diminishing marginal utility of wealth.

> **[Note 9]**　Technically, $U(W)$ is an indirect utility function because it is the consumption enabled by wealth that provides direct utility. In Chapter 17, we will take up the relationship between consumption-based utility and their implied indirect utility of wealth functions.

Figure 7.1 shows how this person would evaluate the offer of fair gamble $A$, which is a 50–50 chance of winning or losing $h$ dollars. The utility of initial wealth $W_0$ before any gamble is taken as $U(W_0)$, which is also the expected value of initial wealth because it is certain. The expected utility if he or she participates in gamble $A$ is

$$E_A[U(W)] = \frac{1}{2}U(W_0 + h) + \frac{1}{2}U(W_0 - h), \tag{7.16}$$

halfway between the utilities from the unfavorable outcome $W_0 - h$ and the favorable outcome $W_0 + h$. It is clear from the geometry of the figure that

$$U(W_0) > E_A[U(W)]. \tag{7.17}$$

![Figure 7.1](../images/chapter7/fig7-1-utility-of-wealth-facing-fair-bet.png)

*Figure 7.1　Utility of Wealth Facing a Fair Bet*

If the utility function is concave in wealth (i.e., exhibits diminishing marginal utility of wealth), then this person will refuse fair bets such as gamble $A$, which involves a 50–50 chance of winning or losing $h$ dollars. The expected utility, $E_A[U(W)]$, from gamble $A$ is less than the expected utility, $U(W_0)$, from refusing the bet and keeping the original wealth $W_0$. The person would be willing to trade gamble $A$ for the certainty equivalent $CE_A$, which is considerably less wealth than $W_0$.

![Figure 7.2](../images/chapter7/fig7-2-comparing-two-fair-bets-differing-variability.png)

*Figure 7.2　Comparing Two Fair Bets of Differing Variability*

Compare gamble $A$ from Figure 7.1 to gamble $B$, which involves a 50–50 chance of winning and losing twice as much. Both are fair gambles but $B$ involves more variability and so is worse for the person. Gamble $B$ has lower expected utility than $A$, that is, $E_B[U(W)] < E_A[U(W)]$, and a lower certainty equivalent, that is, $CE_B < CE_A$.

By the way, the result in Equation 7.17 is not special to Figure 7.1; it is a consequence of a general result from mathematical statistics called Jensen's inequality that holds for any concave function.[10] According to Equation 7.17, this person will prefer to keep his or her current wealth rather than taking the fair gamble. The intuitive reason is that winning a fair bet adds to enjoyment less than losing hurts.

> **[Note 10]**　Jensen's inequality states that if $g(x)$ is a strictly concave function of random variable $x$, then $E[g(x)] < g(E(x))$. In the utility context, this means that if utility is concave in a random variable measuring wealth [i.e., if $U''(W) < 0$], then the expected utility of wealth will be less than the utility from receiving the expected value of wealth with certainty. Applied to gamble $A$, we have $E_A[U(W)] < U[E_A(W)] = U(W_0)$ because, as a fair gamble, expected wealth from $A$ equals $W_0$.

Figure 7.2 compares gamble $A$ to a new gamble, $B$, which is a 50–50 chance of winning or losing $2h$ dollars. The person's expected utility from gamble $B$ equals

$$E_B[U(W)] = \frac{1}{2}U(W_0 + 2h) + \frac{1}{2}U(W_0 - 2h). \tag{7.18}$$

This expected utility is again halfway between the unfavorable and favorable outcome, but because the outcomes are more variable in gamble $B$ than $A$, the expected utility of $B$ is lower, and so the person prefers $A$ to $B$ (although he or she would prefer to keep initial wealth $W_0$ than take either gamble).

### 7.5.2 Risk aversion and insurance

As a matter of fact, this person might be willing to pay some amount to avoid participating in any gamble at all. Notice that a certain wealth of $CE_A$ provides the same expected utility as does participating in gamble $A$. $CE_A$ is referred to as the certainty equivalent of gamble $A$.

The individual would be willing to pay up to $W_0 - CE_A$ to avoid participating in the gamble. This explains why people buy insurance. They are giving up a small, certain amount (the insurance premium) to avoid the risky outcome they are being insured against. The premium a person pays for automobile collision insurance, for example, provides a policy that agrees to repair his or her car should an accident occur. The widespread use of insurance would seem to imply that aversion to risk is prevalent.

In fact, the person in Figure 7.2 would pay even more to avoid taking the larger gamble, $B$. As an exercise, try to identify the certainty equivalent $CE_B$ of gamble $B$ and the amount the person would pay to avoid gamble $B$ on the figure. The analysis in this section can be summarized by the following definition.

**DEFINITION　Risk aversion.** An individual who always refuses fair bets is said to be *risk averse*. If individuals exhibit a diminishing marginal utility of wealth, they will be risk averse. As a consequence, they will be willing to pay something to avoid taking fair bets.

**Example 7.2　Willingness to Pay for Insurance**

To illustrate the connection between risk aversion and insurance, consider a person with a current wealth of <span>&#36;</span>100,000 who faces the prospect of a 25 percent chance of losing his or her <span>&#36;</span>20,000 automobile through theft during the next year. Suppose also that this person's von Neumann–Morgenstern utility function is logarithmic; that is, $U(W) = \ln(W)$.

If this person faces next year without insurance, expected utility will be

$$\begin{aligned} E_{\text{no}}[U(W)] &= 0.75U(100,000) + 0.25U(80,000) \\ &= 0.75\ln 100,000 + 0.25\ln 80,000 \\ &= 11.45714. \end{aligned} \tag{7.19}$$

In this situation, a fair insurance premium would be <span>&#36;</span>5,000 (25 percent of <span>&#36;</span>20,000, assuming that the insurance company has only claim costs and that administrative costs are <span>&#36;</span>0). Consequently, if this person completely insures the car, his or her wealth will be <span>&#36;</span>95,000 regardless of whether the car is stolen. In this case then, the expected utility of fair insurance is

$$\begin{aligned} E_{\text{fair}}[U(W)] &= U(95,000) \\ &= \ln(95,000) \\ &= 11.46163. \end{aligned} \tag{7.20}$$

This person is made better off by purchasing fair insurance. Indeed, he or she would be willing to pay more than the fair premium for insurance. We can determine the maximum insurance premium ($x$) by setting the expected utility from a policy charging this premium to solve

$$\begin{aligned} E_{\text{wtp}}[U(W)] &= U(100,000 - x) \\ &= \ln(100,000 - x) \\ &= 11.45714. \end{aligned} \tag{7.21}$$

Solving this equation for $x$ yields

$$100,000 - x = e^{11.45714}, \tag{7.22}$$

or

$$x = 5,426. \tag{7.23}$$

This person would be willing to pay up to <span>&#36;</span>426 in administrative costs to an insurance company (in addition to the <span>&#36;</span>5,000 premium to cover the expected value of the loss). Even when these costs are paid, this person is as well off as he or she would be when facing the world uninsured.

**QUERY:** Suppose utility had been linear in wealth. Would this person be willing to pay anything more than the actuarially fair amount for insurance? How about the case where utility is a convex function of wealth?

## 7.6 MEASURING RISK AVERSION

In the study of economic choices in risky situations, it is sometimes convenient to have a quantitative measure of how averse to risk a person is. The most commonly used measure of risk aversion was initially developed by J. W. Pratt in the 1960s.[11] This risk aversion measure, $r(W)$, is defined as

$$r(W) = -\frac{U''(W)}{U'(W)}. \tag{7.24}$$

> **[Note 11]**　J. W. Pratt, “Risk Aversion in the Small and in the Large,” *Econometrica* (January/April 1964): 122–36.

Because the distinguishing feature of risk-averse individuals is a diminishing marginal utility of wealth [$U''(W) < 0$], Pratt's measure is positive in such cases. The measure is invariant with respect to linear transformations of the utility function, and therefore not affected by which particular von Neumann–Morgenstern ordering is used.

### 7.6.1 Risk aversion and insurance premiums

A useful feature of the Pratt measure of risk aversion is that it is proportional to the amount an individual will pay for insurance against taking a fair bet. Suppose the winnings from such a fair bet are denoted by the random variable $h$ (which takes on both positive and negative values). Because the bet is fair, $E(h) = 0$. Now let $p$ be the size of the insurance premium that would make the individual exactly indifferent between taking the fair bet $h$ and paying $p$ with certainty to avoid the gamble:

$$E[U(W + h)] = U(W - p), \tag{7.25}$$

where $W$ is the individual's current wealth. We now expand both sides of Equation 7.25 using Taylor's series.[12] Because $p$ is a fixed amount, a linear approximation to the right side of the equation will suffice:

$$U(W - p) = U(W) - pU'(W) + \text{higher-order terms}. \tag{7.26}$$

> **[Note 12]**　Taylor's series provides a way of approximating any differentiable function around some point. If $f(x)$ has derivatives of all orders, it can be shown that $f(x + h) = f(x) + hf'(x) + (h^2/2)f''(x) + \text{higher-order terms}$. The point-slope formula in algebra is a simple example of Taylor's series.

For the left side, we need a quadratic approximation to allow for the variability in the gamble, $h$:

$$E[U(W + h)] = E\left[ U(W) + hU'(W) + \frac{h^2}{2}U''(W) + \text{higher-order terms} \right] \tag{7.27}$$

$$= U(W) + E(h)U'(W) + \frac{E(h^2)}{2}U''(W) + \text{higher-order terms}. \tag{7.28}$$

If we recall that $E(h) = 0$ and then drop the higher-order terms and use the constant $k$ to represent $E(h^2)/2$, we can equate Equations 7.26 and 7.28 as

$$U(W) - pU'(W) \approx U(W) - kU''(W) \tag{7.29}$$

or

$$p \approx -\frac{kU''(W)}{U'(W)} = kr(W). \tag{7.30}$$

That is, the amount that a risk-averse individual is willing to pay to avoid a fair bet is approximately proportional to Pratt's risk aversion measure.[13] Because insurance premiums paid are observable in the real world, these are often used to estimate individuals' risk aversion coefficients or to compare such coefficients among groups of individuals. Therefore, it is possible to use market information to learn a bit about attitudes toward risky situations.

> **[Note 13]**　In this case, the factor of proportionality is also proportional to the variance of $h$ because $\operatorname{Var}(h) = E[h - E(h)]^2 = E(h^2)$. For an illustration where this equation fits exactly, see Example 7.3.

### 7.6.2 Risk aversion and wealth

An important question is whether risk aversion increases or decreases with wealth. Intuitively, one might think that the willingness to pay to avoid a given fair bet would decrease as wealth increases because decreasing marginal utility would make potential losses less serious for high-wealth individuals. This intuitive answer is not necessarily correct, however, because decreasing marginal utility also makes the gains from winning gambles less attractive. Thus, the net result is indeterminate; it all depends on the precise shape of the utility function. Indeed, if utility is quadratic in wealth,

$$U(W) = a + bW + cW^2, \tag{7.31}$$

where $b > 0$ and $c < 0$, then Pratt's risk aversion measure is

$$r(W) = -\frac{U''(W)}{U'(W)} = \frac{-2c}{b + 2cW}, \tag{7.32}$$

which, contrary to intuition, increases as wealth increases.

On the other hand, if utility is logarithmic in wealth,

$$U(W) = \ln(W), \tag{7.33}$$

then we have

$$r(W) = -\frac{U''(W)}{U'(W)} = \frac{1}{W}, \tag{7.34}$$

which does indeed decrease as wealth increases.

The exponential utility function

$$U(W) = -e^{-AW} \tag{7.35}$$

(where $A$ is a positive constant) exhibits constant absolute risk aversion over all ranges of wealth because now

$$r(W) = -\frac{U''(W)}{U'(W)} = \frac{A^2 e^{-AW}}{A e^{-AW}} = A. \tag{7.36}$$

This feature of the exponential utility function[14] can be used to provide some numerical estimates of the willingness to pay to avoid gambles, as the next example shows.

> **[Note 14]**　Because the exponential utility function exhibits constant (absolute) risk aversion, it is sometimes abbreviated by the term CARA utility.

**Example 7.3　Constant Risk Aversion**

Suppose an individual whose initial wealth is $W_0$ and whose utility function exhibits constant absolute risk aversion is facing a 50–50 chance of winning or losing <span>&#36;</span>1,000. How much ($f$) would he or she pay to avoid the risk? To find this value, we set the utility of $W_0 - f$ equal to the expected utility from the gamble:

$$-e^{-A(W_0-f)} = -\frac{1}{2}e^{-A(W_0+1{,}000)} - \frac{1}{2}e^{-A(W_0-1{,}000)}. \tag{7.37}$$

Because the factor $-\exp(-AW_0)$ is contained in all the terms in Equation 7.37, this may be divided out, thereby showing that (for the exponential utility function) the willingness to pay to avoid a given gamble is independent of initial wealth. The remaining terms

$$e^{Af} = \frac{1}{2}e^{-1{,}000A} + \frac{1}{2}e^{1{,}000A} \tag{7.38}$$

can now be used to solve for $f$ for various values of $A$. If $A = 0.0001$, then $f = 49.9$; a person with this degree of risk aversion would pay approximately <span>&#36;</span>50 to avoid a fair bet of <span>&#36;</span>1,000. Alternatively, if $A = 0.0003$, this more risk-averse person would pay $f = 147.8$ to avoid the gamble. Because intuition suggests that these values are not unreasonable, values of the risk aversion parameter $A$ in these ranges are sometimes used for empirical investigations.

**Normally distributed risk.** The constant risk aversion utility function can be combined with the assumption that random shocks to a person's wealth follow a Normal distribution to arrive at a particularly simple result. Before doing so, we need to generalize the notion of a Normal distribution introduced in Chapter 2. There, we provided the formula for the probability density function in the special case, called a standard Normal, in which the mean is 0 and variance is 1. More generally, if wealth $W$ is a Normal random variable with mean $\mu$ and variance $\sigma^2$, its probability density function is $f(W) = (1/\sqrt{2\pi\sigma^2})e^{-(W-\mu)^2/2\sigma^2}$. If this person's utility for wealth is $U(W) = -e^{-AW}$, then his or her expected utility over risky wealth is

$$E[U(W)] = \int_{-\infty}^{\infty} U(W)f(W)\,dW = \frac{1}{\sqrt{2\pi\sigma^2}} \int_{-\infty}^{\infty} e^{-A(\sigma z+\mu)} e^{-z^2/2}\,\sigma\,dz, \tag{7.39}$$

where the second equality follows from substituting for $U(W)$ and $f(W)$ and making the change of variables $z = (W - \mu)/\sigma$. This integral can be computed using a few tricks,[15] arriving at $E[U(W)] = e^{-A}\exp(\mu - A\sigma^2/2)$. But this is just a monotonic transformation of the argument inside the “exp” operator. Hence the person's preferences can be simply represented by this argument:

$$\mu - \frac{A}{2}\sigma^2 = CE. \tag{7.40}$$

> **[Note 15]**　Canceling $\sigma$ from numerator and denominator, moving a constant exponential expression out of the integral, and completing a square in the exponent of the integrand, the right-hand side of Equation 7.39 equals $\frac{e^{-A\mu}}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(z+A\sigma)^2/2} e^{A^2\sigma^2/2}\,dz = \exp(-A\mu + A^2\sigma^2/2)\left[\frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(z+A\sigma)^2/2}\,dz\right]$. The factor in square brackets is the integral of the probability density function for a Normal random variable with mean $-A\sigma$ and variance 1, and thus equals 1. Rearranging the resulting expression gives the expression for CE in Equation 7.40.

We have labeled this expression CE because it is the certainty equivalent of risky wealth. The person would be indifferent between his or her risky wealth (Normally distributed with mean $\mu$ and variance $\sigma^2$) and certain wealth with mean CE and no variance. We can evaluate the person's preferences over different distributions of wealth with different combinations of mean and variance simply by determining which provides the higher CE. Equation 7.40 shows that CE is a linear function of mean and variance, with the individual's risk-aversion parameter ($A$) determining how detrimental variance is to the person.

For example, suppose a person has invested so that wealth has a mean of <span>&#36;</span>100,000 and a standard deviation ($\sigma$) of <span>&#36;</span>10,000. To get a rough idea what these numbers mean, with the Normal distribution, he or she has about a 5 percent chance of having less wealth than <span>&#36;</span>83,500 and about the same chance of more wealth than <span>&#36;</span>116,500. With these parameters, the certainty equivalent is given by $CE = 100{,}000 - A \cdot 10{,}000^2/2$. If $A = 1/10{,}000$, then $CE$ = <span>&#36;</span>95{,}000. In that case, this person would be indifferent between his or her risky wealth and certain wealth of <span>&#36;</span>95,000. A more risk-averse person might have $A = 3/10{,}000$; in this case, the certainty equivalent of his or her wealth would be <span>&#36;</span>85,000.

**QUERY:** Suppose this person had two ways to invest his or her wealth: allocation 1, with $\mu_1 = 107{,}000$ and $\sigma_1 = 10{,}000$, or allocation 2, with $\mu_2 = 102{,}000$ and $\sigma_2 = 2{,}000$. How would this person's attitude toward risk affect his or her choice between these allocations?[16]

> **[Note 16]**　This numerical example (roughly) approximates historical data on real returns of stocks and bonds, respectively, although the calculations are illustrative only.

### 7.6.3 Relative risk aversion

It seems unlikely that the willingness to pay to avoid a given gamble is independent of a person's wealth. A more appealing assumption may be that such willingness to pay is inversely proportional to wealth and that the expression

$$rr(W) = Wr(W) = -W\frac{U''(W)}{U'(W)} \tag{7.41}$$

might be approximately constant. Following the terminology proposed by J. W. Pratt,[17] the $rr(W)$ function defined in Equation 7.41 is a measure of relative risk aversion. The power utility function

$$U(W, R) = \begin{cases} W^R/R & \text{if } R < 1,\ R \neq 0, \\ \ln W & \text{if } R = 0 \end{cases} \tag{7.42}$$

> **[Note 17]**　Pratt, “Risk Aversion.”

exhibits diminishing absolute risk aversion,

$$r(W) = -\frac{U''(W)}{U'(W)} = -\frac{(R - 1)W^{R-2}}{W^{R-1}} = \frac{1 - R}{W}, \tag{7.43}$$

but constant relative risk aversion,[18]

$$rr(W) = Wr(W) = 1 - R. \tag{7.44}$$

> **[Note 18]**　Some authors write the utility function in Equation 7.42 as $U(W) = W^{1-a}/(1-a)$ and seek to measure $a = 1 - R$. In this case, $a$ is the relative risk aversion measure. The constant relative risk aversion function is sometimes abbreviated as CRRA utility.

Empirical evidence is generally consistent with values of $R$ in the range of $-3$ to $-1$. Hence individuals seem to be somewhat more risk averse than is implied by the logarithmic utility function, although in many applications that function provides a reasonable approximation. It is useful to note that the constant relative risk aversion utility function in Equation 7.42 has the same form as the general CES utility function we first described in Chapter 3. This provides some geometric intuition about the nature of risk aversion that we will explore later in this chapter.

**Example 7.4　Constant Relative Risk Aversion**

An individual whose behavior is characterized by a constant relative risk aversion utility function will be concerned about proportional gains or loss of wealth. Therefore, we can ask what fraction of initial wealth ($f$) such a person would be willing to give up to avoid a fair gamble of, say, 10 percent of initial wealth. First, we assume $R = 0$, so the logarithmic utility function is appropriate. Setting the utility of this individual's certain remaining wealth equal to the expected utility of the 10 percent gamble yields

$$\ln[(1 - f)W_0] = 0.5\,\ln(1.1W_0) + 0.5\,\ln(0.9W_0). \tag{7.45}$$

Because each term contains $\ln W_0$, initial wealth can be eliminated from this expression:

$$\ln(1 - f) = 0.5[\ln(1.1) + \ln(0.9)] = \ln(0.99)^{0.5};$$

hence

$$1 - f = (0.99)^{0.5} = 0.995$$

and

$$f = 0.005. \tag{7.46}$$

Thus, this person will sacrifice up to 0.5 percent of wealth to avoid the 10 percent gamble. A similar calculation can be used for the case $R = -2$ to yield

$$f = 0.015. \tag{7.47}$$

Hence this more risk-averse person would be willing to give up 1.5 percent of his or her initial wealth to avoid a 10 percent gamble.

**QUERY:** With the constant relative risk aversion function, how does this person's willingness to pay to avoid a given absolute gamble (say, of 1,000) depend on his or her initial wealth?

## 7.7 METHODS FOR REDUCING UNCERTAINTY AND RISK

We have seen that risk-averse people will avoid gambles and other risky situations if possible. Often it is impossible to avoid risk entirely. Walking across the street involves some risk of harm. Burying one's wealth in the backyard is not a perfectly safe investment strategy because there is still some risk of theft (to say nothing of inflation). Our analysis thus far implies that people would be willing to pay something to at least reduce these risks if they cannot be avoided entirely. In the next four sections, we will study each of four different methods that individuals can take to mitigate the problem of risk and uncertainty: insurance, diversification, flexibility, and information.

## 7.8 INSURANCE

We have already discussed one such strategy: buying insurance. Risk-averse people would pay a premium to have the insurance company cover the risk of loss. Each year, people in the United States spend more than half a trillion dollars on insurance of all types. Most commonly, they buy coverage for their own life, for their home and cars, and for their health care costs. But insurance can be bought (perhaps at a high price) for practically any risk imaginable, ranging from earthquake insurance for a house along a fault line to special coverage for a surgeon against a hand injury.

A risk-averse person would always want to buy fair insurance to cover any risk he or she faces. No insurance company could afford to stay in business if it offered fair insurance (in the sense that the premium exactly equals the expected payout for claims). Besides covering claims, insurance companies must also maintain records, collect premiums, investigate fraud, and perhaps return a profit to shareholders. Hence an insurance customer can always expect to pay more than an actuarially fair premium. If people are sufficiently risk averse, they will even buy unfair insurance, as shown in Example 7.2; the more risk averse they are, the higher the premium they would be willing to pay.

Several factors make insurance difficult or impossible to provide. Large-scale disasters such as hurricanes and wars may result in such large losses that the insurance company would go bankrupt before it could pay all the claims. Rare and unpredictable events (e.g., war, nuclear power plant accidents) offer no reliable track record for insurance companies to establish premiums. Two other reasons for absence of insurance coverage relate to the informational disadvantage the company may have relative to the customer. In some cases, the individual may know more about the likelihood that they will suffer a loss than the insurance company. Only the “worst” customers (those who expect larger or more likely losses) may end up buying an insurance policy. This adverse selection problem may unravel the whole insurance market unless the company can find a way to control who buys (through some sort of screening or compulsion). Another problem is that having insurance may make customers less willing to take steps to avoid losses, for example, driving more recklessly with auto insurance or eating fatty foods and smoking with health insurance. This so-called moral hazard problem again may impair the insurance market unless the insurance company can find a way to cheaply monitor customer behavior. We will discuss the adverse selection and moral hazard problems in more detail in Chapter 18, and discuss ways the insurance company can combat these problems, which besides the above strategies include offering only partial insurance and requiring the payment of deductibles and copayments.

## 7.9 DIVERSIFICATION

A second way for risk-averse individuals to reduce risk is by diversifying. This is the economic principle behind the adage, “Don't put all your eggs in one basket.” By suitably spreading risk around, it may be possible to reduce the variability of an outcome without lowering the expected payoff.

The most familiar setting in which diversification comes up is in investing. Investors are routinely advised to “diversify your portfolio.” To understand the wisdom behind this advice, consider an example in which a person has wealth $W$ to invest. This money can be invested in two independent risky assets, 1 and 2, which have equal expected values (the mean returns are $\mu_1 = \mu_2$) and equal variances (the variances are $\sigma_1^2 = \sigma_2^2$). A person whose undiversified portfolio, UP, includes just one of the assets (putting all his or her “eggs” in that “basket”) would earn an expected return of $\mu_{UP} = \mu_1 = \mu_2$ and would face a variance of $\sigma_{UP}^2 = \sigma_1^2 = \sigma_2^2$.

Suppose instead the individual chooses a diversified portfolio, DP. Let $\alpha_1$ be the fraction invested in the first asset and $\alpha_2 = 1 - \alpha_1$ in the second. We will see that the person can do better than the undiversified portfolio in the sense of getting a lower variance without changing the expected return. The expected return on the diversified portfolio does not depend on the allocation across assets and is the same as for either asset alone:

$$\mu_{DP} = \alpha_1\mu_1 + (1 - \alpha_1)\mu_2 = \mu_1 = \mu_2. \tag{7.48}$$

To see this, refer back to the rules for computed expected values from Chapter 2. The variance will depend on the allocation between the two assets:

$$\sigma_{DP}^2 = \alpha_1^2\sigma_1^2 + (1 - \alpha_1)^2\sigma_2^2 = (1 - 2\alpha_1 + 2\alpha_1^2)\sigma_1^2. \tag{7.49}$$

This calculation again can be understood by reviewing the section on variances in Chapter 2. There you will be able to review the two “facts” used in this calculation: First, the variance of a constant times a random variable is that constant squared times the variance of a random variable; second, the variance of independent random variables, because their covariance is 0, equals the sum of the variances.

Choosing $\alpha_1$ to minimize Equation 7.49 yields $\alpha_1 = \frac{1}{2}$ and $\sigma_{DP}^2 = \frac{\sigma_1^2}{2}$. Therefore, the optimal portfolio spreads wealth equally between the two assets, maintaining the same expected return as an undiversified portfolio but reducing variance by half. Diversification works here because the assets' returns are independent. When one return is low, there is a chance the other will be high, and vice versa. Thus, the extreme returns are balanced out at least some of the time, reducing the overall variance. Diversification will work in this way as long as there is not perfect correlation in the asset returns so that they are not effectively the same asset. The less correlated the assets are, the better diversification will work to reduce the variance of the overall portfolio.

The example, constructed to highlight the benefits of diversification as simply as possible, has the artificial element that asset returns were assumed to be equal. Diversification was a “free lunch” in that the variance of the portfolio could be reduced without reducing the expected return compared with an undiversified portfolio. If the expected return from one of the assets (say, asset 1) is higher than the other, then diversification into the other asset would no longer be a “free lunch” but would result in a lower expected return. Still, the benefits from risk reduction can be great enough that a risk-averse investor would be willing to put some share of wealth into the asset with the lower expected return. A practical example of this idea is related to advice one would give to an employee of a firm with a stock purchase plan. Even if the plan allows employees to buy shares of the company's stock at a generous discount compared with the market, the employee may still be advised not to invest all savings in that stock because otherwise the employee's entire savings, to say nothing of his or her salary and perhaps even house value (to the extent house values depend on the strength of businesses in the local economy), is tied to the fortunes of a single company, generating a tremendous amount of risk.

The Extensions provide a much more general analysis of the problem of choosing the optimal portfolio. However, the principle of diversification applies to a much broader range of situations than financial markets. For example, students who are uncertain about where their interests lie or about what skills will be useful on the job market are well advised to register for a diverse set of classes rather than exclusively technical or artistic ones.

## 7.10 FLEXIBILITY

Diversification is a useful method to reduce risk for a person who can divide up a decision by allocating small amounts of a larger sum among a number of different choices. In some situations, a decision cannot be divided; it is all or nothing. For example, in shopping for a car, a consumer cannot combine the attributes that he or she likes from one model (say, fuel efficiency) with those of another (say, horsepower or power windows) by buying half of each; cars are sold as a unit. With all-or-nothing decisions, the decision-maker can obtain some of the benefit of diversification by making flexible decisions. Flexibility allows the person to adjust the initial decision, depending on how the future unfolds. The more uncertain the future, the more valuable this flexibility. Flexibility keeps the decision-maker from being tied to one course of action and instead provides a number of options. The decision-maker can choose the best option to suit later circumstances.

A good example of the value of flexibility comes from considering the fuels on which cars are designed to run. Until now, most cars were limited in how much biofuel (such as ethanol made from crops) could be combined with petroleum products (such as gasoline or diesel) in the fuel mix. A purchaser of such a car would have difficulties if governments passed new regulations increasing the ratio of ethanol in car fuels or banning petroleum products entirely. New cars have been designed that can burn ethanol exclusively, but such cars are not useful if current conditions continue to prevail because most filling stations do not sell fuel with high concentrations of ethanol. A third type of car has internal components that can handle a variety of types of fuel, both petroleum-based and ethanol, and any proportions of the two. Such cars are expensive to build because of the specialized components involved, but a consumer might pay the additional expense anyway because the car would be useful whether or not biofuels become more important over the life of the car.[19]

> **[Note 19]**　While the current generation of flexible-fuel cars involve state-of-the-art technology, the first such car, produced back in 1908, was Henry Ford's Model-T, one of the top-selling cars of all time. The availability of cheap gasoline may have swung the market toward competitors' single-fuel cars, spelling the demise of the Model-T. For more on the history of this model, see L. Brooke, *Ford Model T: The Car That Put the World on Wheels* (Minneapolis: Motorbooks, 2008).

### 7.10.1 Types of options

The ability of “flexible-fuel” cars to be able to burn any mix of petroleum-based fuels and biofuels is valuable because it provides the owner with more options relative to a car that can run on only one type of fuel. Readers are probably familiar with the notion that options are valuable from another context where the term is frequently used—financial markets—where one hears about stock options and other forms of options contracts. There is a close connection between the option implicit in the flexible-fuel cars and these option contracts that we will investigate in more detail. Before discussing the similarities between the options arising in different contexts, we introduce some terms to distinguish them.

**DEFINITION　Financial option contract.** A financial option contract offers the right, but not the obligation, to buy or sell an asset (such as a share of stock) during some future period at a certain price.

**DEFINITION　Real option.** A real option is an option arising in a setting outside of financial markets.

The flexible-fuel car can be viewed as an ordinary car combined with an additional real option to burn biofuels if those become more important in the future.

Financial option contracts come in a variety of forms, some of which can be complex. There are also many different types of real options, and they arise in many different settings, sometimes making it difficult to determine exactly what sort of option is embedded in the situation. Still, all options share three fundamental attributes. First, they specify the underlying transaction, whether it is a stock to be traded or a car or fuel to be purchased. Second, they specify a period over which the option may be exercised. A stock option may specify a period of 1 year, for example. The option embedded in a flexible-fuel car preserves the owner's option during the operating life of the car. The longer the period over which the option extends, the more valuable it is because the more uncertainty that can be resolved during this period. Third, the option contract specifies a price. A stock option might sell for a price of <span>&#36;</span>70. If this option is later traded on an exchange, its price might vary from moment to moment as the markets move. Real options do not tend to have explicit prices, but sometimes implicit prices can be calculated. For example, if a flexible-fuel car costs <span>&#36;</span>5,000 more than an otherwise equivalent car that burns one type of fuel, then this <span>&#36;</span>5,000 could be viewed as the option price.

### 7.10.2 Model of real options

Let $x$ embody all the uncertainty in the economic environment. In the case of the flexible-fuel car, $x$ might reflect the price of fossil fuels relative to biofuels or the stringency of government regulation of fossil fuels. In terms of the section on statistics in Chapter 2, $x$ is a random variable (sometimes referred to as the “state of the world”) that can take on possibly many different values. The individual has some number, $i = 1, \ldots, n$, of choices currently available. Let $O_i(x)$ be the payoffs provided by choice $i$, where the argument $(x)$ allows each choice to provide a different pattern of returns depending on how the future turns out.

Figure 7.3a illustrates the case of two choices. The first choice provides a decreasing payoff as $x$ increases, indicated by the downward slope of $O_1$. This might correspond to ownership of a car that runs only on fossil fuels; as biofuels become more important than fossil fuels, the value of a car burning only fossil fuels decreases. The second choice provides an increasing payoff, perhaps corresponding to ownership of a car that runs only on biofuels. Figure 7.3b translates the payoffs into (von Neumann–Morgenstern) utilities that the person obtains from the payoffs by graphing $U(O_i)$ rather than $O_i$. The bend introduced in moving from payoffs to utilities reflects the diminishing marginal utility from higher payoffs for a risk-averse person.

![Figure 7.3](../images/chapter7/fig7-3-the-nature-of-a-real-option.png)

*Figure 7.3　The Nature of a Real Option*

If the person does not have the flexibility provided by a real option, he or she must make the choice before observing how the state $x$ turns out. The individual should choose the single alternative that is best on average. His or her expected utility from this choice is

$$\max\{E[U(O_1)],\ldots,E[U(O_n)]\}. \tag{7.50}$$

Figure 7.3 does not provide enough information to judge which expected utility is higher because we do not know the likelihoods of the different $x$'s, but if the $x$'s are about equally likely, then it looks as though the individual would choose the second alternative, providing higher utility over a larger range. The individual's expected utility from this choice is $E[U(O_2)]$.

On the other hand, if the real option can be preserved to make a choice that responds to which state of the world $x$ has occurred, the person will be better off. In the car application, the real option could correspond to buying a flexible-fuel car, which does not lock the buyer into one fuel but allows the choice of whatever fuel turns out to be most common or inexpensive over the life of the car. In Figure 7.3, rather than choosing a single alternative, the person would choose the first option if $x < x'$ and the second option if $x > x'$. The utility provided by this strategy is given by the bold curve, which is the “upper envelope” of the curves for the individual options. With a general number $(n)$ of choices, expected utility from this upper envelope of individual options is

$$E\{\max[U(O_1),\ldots,U(O_n)]\}. \tag{7.51}$$

The expected utility in Equation 7.51 is higher than in 7.50. This may not be obvious at first glance because it seems that simply swapping the order of the expectations and “max” operators should not make a difference. But indeed it does. Whereas Equation 7.50 is the expected utility associated with the best single utility curve, Equation 7.51 is the expected utility associated with the upper envelope of all the utility curves.[20]

> **[Note 20]**　The result can be proved formally using Jensen's inequality, introduced in footnote 10. The footnote discusses the implications of Jensen's inequality for concave functions: $E[f(x)] \leq f[E(x)]$. Jensen's inequality has the reverse implication for convex functions: $E[f(x)] \geq f[E(x)]$. In other words, for convex functions, the result is greater if the expectations operator is applied outside of the function than if the order of the two is reversed. In the options context, the “max” operator has the properties of a convex function. This can be seen from Figure 7.3b, where taking the upper envelope “convexifies” the individual curves, turning them into more of a V-shape.

### 7.10.3 More options are better (typically)

Adding more options can never harm an individual decision-maker (as long as he or she is not charged for them) because the extra options can always be ignored. This is the essence of options: They give the holder the right—but not the obligation—to choose them. Figure 7.4 illustrates this point, showing the effect of adding a third option to the two drawn in Figure 7.3. In the first panel, the person strictly benefits from the third option because there are some states of the world (the highest values of $x$ in the figure) for which it is better than any other alternative, shifting the upper envelope of utilities (the bold curve) up. The third option is worthless in the second panel. Although the third option is not the worst option for many states of the world, it is never the best and so does not improve the upper envelope of utilities relative to Figure 7.3. Still, the addition of the third option is not harmful.

![Figure 7.4](../images/chapter7/fig7-4-more-options-cannot-make-the-individual-decision-maker-worse-off.png)

*Figure 7.4　More Options Cannot Make the Individual Decision-Maker Worse Off*

This insight may no longer hold in a strategic setting with multiple decision-makers. In a strategic setting, economic actors may benefit from having some of their options cut off. This may allow a player to commit to a narrower course of action that he or she would not have chosen otherwise, and this commitment may affect the actions of other parties, possibly to the benefit of the party making the commitment. A famous illustration of this point is provided in one of the earliest treatises on military strategy, by Sun Tzu, a Chinese general writing in 400 BC. It seems crazy for an army to destroy all means of retreat, burning bridges behind itself and sinking its own ships, among other measures. Yet this is what Sun Tzu advocated as a military tactic. If the second army observes that the first cannot retreat and will fight to the death, it may retreat itself before engaging the first. We will analyze such strategic issues more formally in the next chapter on game theory.

### 7.10.4 Computing option value

We can push the analysis further to derive a mathematical expression for the value of a real option. Let $F$ be the fee that has to be paid for the ability to choose the best alternative after $x$ has been realized instead of before. The individual would be willing to pay the fee as long as

$$E\{\max[U(O_1(x) - F)],\ldots,[U(O_n(x) - F)]\} \geq \max\{E[U(O_1(x))],\ldots,E[U(O_n(x))]\}. \tag{7.52}$$

The right side is the expected utility from making the choice beforehand, repeated from Equation 7.50. The left side allows for the choice to be made after $x$ has occurred, a benefit, but subtracts the fee for option from every payoff. The fee is naturally assumed to be paid up front, and thus reduces wealth by $F$ whichever option is chosen later. The real option's value is the highest $F$ for which Equation 7.52 is still satisfied, which of course is the $F$ for which the condition holds with equality.

**Example 7.5　Value of a Flexible-Fuel Car**

Let's work out the option value provided by a flexible-fuel car in a numerical example. Let $O_1(x) = 1 - x$ be the payoff from a fossil-fuel–only car and $O_2(x) = x$ be the payoff from a biofuel-only car. The state of the world, $x$, reflects the relative importance of biofuels compared with fossil fuels over the car's lifespan. Assume $x$ is a random variable that is uniformly distributed between 0 and 1 (the simplest continuous random variable to work with here). The statistics section in Chapter 2 provides some detail on the uniform distribution, showing that the probability density function (PDF) is $f(x) = 1$ in the special case when the uniform random variable ranges between 0 and 1.

**Risk neutrality.** To make the calculations as easy as possible to start, suppose first that the car buyer is risk neutral, obtaining a utility level equal to the payoff level. Suppose the buyer is forced to choose a biofuel car. This provides an expected utility of

$$E(O_2) = \int_0^1 O_2(x)f(x)\,dx = \int_0^1 x\,dx = \frac{x^2}{2}\bigg|_{x=0}^{x=1} = \frac{1}{2}, \tag{7.53}$$

where the integral simplifies because $f(x) = 1$. Similar calculations show that the expected utility from buying a fossil-fuel car is also $1/2$. Therefore, if only single-fuel cars are available, the person is indifferent between them, obtaining expected utility $1/2$ from either.

Now suppose that a flexible-fuel car is available, which allows the buyer to obtain either $O_1(x)$ or $O_2(x)$, whichever is higher under the latter circumstances. The buyer's expected utility from this car is

$$\begin{aligned} E[\max(O_1, O_2)] &= \int_0^1 \max(1 - x, x)f(x)\,dx = \int_0^{1/2}(1 - x)\,dx + \int_{1/2}^1 x\,dx \\ &= 2\int_{1/2}^1 x\,dx = x^2\big|_{x=1/2}^{x=1} = \frac{3}{4}. \end{aligned} \tag{7.54}$$

The second line in Equation 7.54 follows from the fact that the two integrals in the preceding expression are symmetric. Because the buyer's utility exactly equals the payoffs, we can compute the option value of the flexible-fuel car directly by taking the difference between the expected payoffs in Equations 7.53 and 7.54, which equals $1/4$. This is the maximum premium the person would pay for the flexible-fuel car over a single-fuel car. Scaling payoffs to more realistic levels by multiplying by, say, <span>&#36;</span>10,000, the price premium (and the option value) of the flexible-fuel car would be <span>&#36;</span>2,500.

This calculation demonstrates the general insight that options are a way of dealing with uncertainty that have value even for risk-neutral individuals. The next part of the example investigates whether risk aversion makes options more or less valuable.

**Risk aversion.** Now suppose the buyer is risk averse, having von Neumann–Morgenstern utility function $U(x) = \sqrt{x}$. The buyer's expected utility from a biofuel car is

$$E[U(O_2)] = \int_0^1 \sqrt{O_2(x)}f(x)\,dx = \int_0^1 x^{1/2}\,dx = \frac{2}{3}x^{3/2}\bigg|_{x=0}^{x=1} = \frac{2}{3}, \tag{7.55}$$

which is the same as from a fossil-fuel car, as similar calculations show. Therefore, a single-fuel car of whatever type provides an expected utility of $2/3$.

The expected utility from a flexible-fuel car that costs $F$ more than a single-fuel car is

$$\begin{aligned} E\{\max[U(O_1(x) - F), U(O_2(x) - F)]\} &= \int_0^1 \max(\sqrt{1 - x - F}, \sqrt{x - F})f(x)\,dx \\ &= \int_0^{1/2}\sqrt{1 - x - F}\,dx + \int_{1/2}^1\sqrt{x - F}\,dx \\ &= 2\int_{1/2}^1\sqrt{x - F}\,dx \\ &= 2\int_{1/2-F}^{1-F} u^{1/2}\,du = \frac{4}{3}u^{3/2}\bigg|_{u=1/2-F}^{u=1-F} \\ &= \frac{4}{3}\left[(1 - F)^{3/2} - \left(\frac{1}{2} - F\right)^{3/2}\right]. \end{aligned} \tag{7.56}$$

To find the maximum premium $F$ that the risk-averse buyer would be willing to pay for the flexible-fuel car, we plot the expected utility from a single-fuel car from Equation 7.55 and from the flexible-fuel car from Equation 7.56 and see the value of $F$ where the curves cross.

![Figure 7.5](../images/chapter7/fig7-5-graphical-method-for-computing-the-premium-for-a-flexible-fuel-car.png)

*Figure 7.5　Graphical Method for Computing the Premium for a Flexible-Fuel Car*

The calculations involved in Equation 7.56 are somewhat involved and thus require some discussion. The second line relies on the symmetry of the two integrals appearing there, which allows us to collapse them into two times the value of one of them, and we chose the simpler of the two for these purposes. The third line uses the change of variables $u = x - F$ to simplify the integral. (See Equation 2.121 in Chapter 2 for another example of the change-of-variables trick and further discussion.)

To find the maximum premium the buyer would pay for a flexible-fuel car, we can set Equations 7.55 and 7.56 equal and solve for $F$. Unfortunately the resulting equation is too complicated to be solved analytically. One simple approach is to graph the last line of Equation 7.56 for a range of values of $F$ and eyeball where the graph hits the required value of $2/3$ from Equation 7.55. This is done in Figure 7.5, where we see that this value of $F$ is slightly less than 0.3 (0.294 to be more precise). Therefore, the risk-averse buyer is willing to pay a premium of 0.294 for the flexible-fuel car, which is also the option value of this type of car. Scaling up by <span>&#36;</span>10,000 for more realistic monetary values, the price premium would be <span>&#36;</span>2,940. This is <span>&#36;</span>440 more than the risk-neutral buyer was willing to pay. Thus, the option value is greater in this case for the risk-averse buyer.

**QUERY:** Does risk aversion always increase option value? If so, explain why. If not, modify the example with different shapes to the payoff functions to provide an example where the risk-neutral buyer would pay more.

### 7.10.5 Option value of delay

Society seems to frown on procrastinators. “Do not put off to tomorrow what you can do today” is a familiar maxim. Yet the existence of real options suggests a possible value in procrastination. There may be a value in delaying big decisions—such as the purchase of a car—that are not easily reversed later. Delaying these big decisions allows the decision-maker to preserve option value and gather more information about the future. To the outside observer, who may not understand all the uncertainties involved in the situation, it may appear that the decision-maker is too inert, failing to make what looks to be the right decision at the time. In fact, delaying may be exactly the right choice to make in the face of uncertainty. Choosing one course of action rules out other courses later. Delay preserves options. If circumstances continue to be favorable or become even more so, the action can still be taken later. But if the future changes and the action is unsuitable, the decision-maker may have saved a lot of trouble by not making it.

The value of delay can be seen by returning to the car application. Suppose for the sake of this example that only single-fuel cars (of either type, fossil fuel or biofuel) are available on the market; flexible-fuel cars have not yet been invented. Even if circumstances start to favor the biofuel car, with the number of filling stations appearing to tip toward offering biofuels, the buyer may want to hold off buying a car until he or she is more sure. This may be true even if the buyer is forgoing considerable consumer surplus from the use of a new car during the period of delay. The problem is that if biofuels do not end up taking over the market, the buyer may be left with a car that is hard to fuel up and hard to trade in for a car burning the other fuel type. The buyer would be willing to experience delay costs up to $F$ to preserve flexibility.

The value of delay hinges on the irreversibility of the underlying decision. If in the car example the buyer manufacturer could recover close to the purchase price by selling it on the used-car market, there would be no reason to delay purchasing. But it is well known that the value of a new car decreases precipitously once it is driven off the car lot (we will discuss reasons for this including the “lemons effect” in Chapter 18); therefore, it may not be so easy to reverse the purchase of a car.

### 7.10.6 Implications for cost–benefit analysis

To an outside observer, delay may seem like a symptom of irrationality or ignorance. Why is the decision-maker overlooking an opportunity to take a beneficial action? The chapter has now provided several reasons why a rational decision-maker might not want to pursue an action even though the expected benefits from the action outweigh the expected costs. First, a risk-averse individual might avoid a gamble even if it provided a positive expected monetary payoff (because of the decreasing marginal utility from money). And option value provides a further reason for the action not to be undertaken: The decision-maker might be delaying until he or she has more certainty about the potential results of the decision.

Many of us have come across the *cost–benefit* rule, which says that an action should be taken if anticipated costs are less than benefits. This is generally a sensible rule, providing the correct course of action in simple settings without uncertainty. One must be more careful in applying the rule in settings involving uncertainty. The correct decision rule is more complicated because it should account for risk preferences (by converting payoffs into utilities) and for the option value of delay, if present. Failure to apply the simple cost–benefit rule in settings with uncertainty may indicate sophistication rather than irrationality.[21]

> **[Note 21]**　Economists are puzzled by consumers' reluctance to install efficient appliances even though the savings on energy bills are likely to defray the appliances' purchase price before long. An explanation from behavioral economics is that consumers are too ignorant to perform the cost–benefit calculations or are too impatient to wait for the energy savings to accumulate. K. Hassett and G. Metcalf, in “Energy Conservation Investment: Do Consumers Discount the Future Correctly?” *Energy Policy* (June 1993): 710–16, suggest that consumer inertia may be rational delay in the face of fluctuating energy prices. See Problem 7.10 for a related numerical example.

## 7.11 INFORMATION

The fourth method of reducing the uncertainty involved in a situation is to acquire better information about the likely outcome that will arise. We have already considered a version of this in the previous section, where we considered the strategy of preserving options while delaying a decision until better information is received. Delay involved some costs, which can be thought of as a sort of “purchase price” for the information acquired. Here, we will be more direct in considering information as a good that can be purchased directly and analyze in greater detail why and how much individuals are willing to pay for it.

### 7.11.1 Information as a good

By now it should be clear to the reader that information is a valuable economic resource. We have seen an example already: A buyer can make a better decision about which type of car to buy if he or she has better information about the sort of fuels that will be readily available during the life of the car. But the examples do not end there. Shoppers who know where to buy high-quality goods cheaply can make their budgets stretch further than those who do not; doctors can provide better medical care if they are up to date on the latest scientific research.

The study of information economics has become one of the major areas in current research. Several challenges are involved. Unlike the consumer goods we have been studying thus far, information is difficult to quantify. Even if it could be quantified, information has some technical properties that make it an unusual sort of good. Most information is durable and retains value after it has been used. Unlike a hot dog, which is consumed only once, knowledge of a special sale can be used not only by the person who discovers it but also by anyone else with whom the information is shared. The friends then may gain from this information even though they do not have to spend anything to obtain it. Indeed, in a special case of this situation, information has the characteristic of a pure public good (see Chapter 19). That is, the information is both *nonrival*, in that others may use it at zero cost, and *nonexclusive*, in that no individual can prevent others from using the information. The classic example of these properties is a new scientific discovery. When some prehistoric people invented the wheel, others could use it without detracting from the value of the discovery, and everyone who saw the wheel could copy it freely. Information is also difficult to sell because the act of describing the good that is being offered to a potential consumer gives it away to them.

These technical properties of information imply that market mechanisms may often operate imperfectly in allocating resources to information provision and acquisition. After all, why invest in the production of information when one can just acquire it from others at no cost? Therefore, standard models of supply and demand may be of relatively limited use in understanding such activities. At a minimum, models have to be developed that accurately reflect the properties being assumed about the informational environment. Throughout the latter portions of this book, we will describe some of the situations in which such models are called for. Here, however, we will pay relatively little attention to supply–demand equilibria and will instead focus on an example that illustrates the value of information in helping individuals make choices under uncertainty.

### 7.11.2 Quantifying the value of information

We already have all the tools needed to quantify the value of information from the section on option values. Suppose again that the individual is uncertain about what the state of the world $(x)$ will be in the future. He or she needs to make one of $n$ choices today (this allows us to put aside the option value of delay and other issues we have already studied). As before, $O_i(x)$ represents the payoffs provided by choice $i$. Now reinterpret $F$ as the fee charged to be told the exact value that $x$ will take on in the future (perhaps this is the salary of the economist hired to make such forecasts).

The same calculations from the option section can be used here to show that the person's willingness to pay is again the value of $F$ such that Equation 7.52 holds with equality. Just as this was the value of the real option in that section, here it is the value of information. The value of information would be lower than this $F$ if the forecast of future conditions were imperfect rather than perfect as assumed here. Other factors affecting an individual's value of information include the extent of uncertainty before acquiring the information, the number of options he or she can choose between, and his or her risk preferences. The more uncertainty resolved by the new information, the more valuable it is, of course. If the individual does not have much scope to respond to the information because of having only a limited range of choices to make, the information will not be valuable. The degree of risk aversion has ambiguous effects on the value of information (answering the Query in Example 7.5 will provide you with some idea why).

## 7.12 THE STATE-PREFERENCE APPROACH TO CHOICE UNDER UNCERTAINTY

Although our analysis in this chapter has offered insights on a number of issues, it seems rather different from the approach we took in other chapters. The basic model of utility maximization subject to a budget constraint seems to have been lost. To make further progress in the study of behavior under uncertainty, we will develop some new techniques that will permit us to bring the discussion of such behavior back into the standard choice-theoretic framework.

### 7.12.1 States of the world and contingent commodities

We start by pushing a bit further on an idea already mentioned, thinking about an uncertain future in term of *states of the world*. We cannot predict exactly what will happen, say, tomorrow, but we assume that it is possible to categorize all the possible things that might happen into a fixed number of well-defined states. For example, we might make the crude approximation of saying that the world will be in only one of two possible states tomorrow: It will be either “good times” or “bad times.” One could make a much finer gradation of states of the world (involving even millions of possible states), but most of the essentials of the theory can be developed using only two states.

A conceptual idea that can be developed concurrently with the notion of states of the world is that of *contingent commodities*. These are goods delivered only if a particular state of the world occurs. As an example, “<span>&#36;</span>1 in good times” is a contingent commodity that promises the individual <span>&#36;</span>1 in good times but nothing should tomorrow turn out to be bad times. It is even possible, by stretching one's intuitive ability somewhat, to conceive of being able to purchase this commodity: I might be able to buy from someone the promise of <span>&#36;</span>1 if tomorrow turns out to be good times. Because tomorrow could be bad, this good will probably sell for less than <span>&#36;</span>1. If someone were also willing to sell me the contingent commodity “<span>&#36;</span>1 in bad times,” then I could assure myself of having <span>&#36;</span>1 tomorrow by buying the two contingent commodities “<span>&#36;</span>1 in good times” and “<span>&#36;</span>1 in bad times.”

### 7.12.2 Utility analysis

Examining utility-maximizing choices among contingent commodities proceeds formally in much the same way we analyzed choices previously. The principal difference is that, after the fact, a person will have obtained only one contingent good (depending on whether it turns out to be good or bad times). Before the uncertainty is resolved, however, the individual has two contingent goods from which to choose and will probably buy some of each because he or she does not know which state will occur. We denote these two contingent goods by $W_g$ (wealth in good times) and $W_b$ (wealth in bad times). Assuming that utility is independent of which state occurs[22] and that this individual believes that bad times will occur with probability $\pi$, the expected utility associated with these two contingent goods is

$$E[U(W)] = (1 - \pi)U(W_g) + \pi U(W_b). \tag{7.57}$$

> **[Note 22]**　This assumption is untenable in circumstances where utility of wealth depends on the state of the world. For example, the utility provided by a given level of wealth may differ depending on whether an individual is “sick” or “healthy.” We will not pursue such complications here, however. For most of our analysis, utility is assumed to be concave in wealth: $U'(W) > 0$, $U''(W) < 0$.

This is the magnitude this individual seeks to maximize given his or her initial wealth, $W_0$.

### 7.12.3 Prices of contingent commodities

Assuming that this person can purchase <span>&#36;</span>1 of wealth in good times for $p_g$ and <span>&#36;</span>1 of wealth in bad times for $p_b$, his or her budget constraint is then

$$W_0 = p_g W_g + p_b W_b. \tag{7.58}$$

The price ratio $p_g/p_b$ shows how this person can trade dollars of wealth in good times for dollars in bad times. If, for example, $p_g = 0.80$ and $p_b = 0.20$, the sacrifice of <span>&#36;</span>1 of wealth in good times would permit this person to buy contingent claims yielding <span>&#36;</span>4 of wealth should times turn out to be bad. Whether such a trade would improve utility will, of course, depend on the specifics of the situation. But looking at problems involving uncertainty as situations in which various contingent claims are traded is the key insight offered by the state-preference model.

### 7.12.4 Fair markets for contingent goods

If markets for contingent wealth claims are well developed and there is general agreement about the likelihood of bad times $(\pi)$, then prices for these claims will be actuarially fair—that is, they will equal the underlying probabilities:

$$p_g = 1 - \pi,\quad p_b = \pi. \tag{7.59}$$

Hence the price ratio $p_g/p_b$ will simply reflect the odds in favor of good times:

$$\frac{p_g}{p_b} = \frac{1 - \pi}{\pi}. \tag{7.60}$$

In our previous example, if $p_g = 1 - \pi = 0.8$ and $p_b = \pi = 0.2$, then $(1 - \pi)/\pi = 4$. In this case, the odds in favor of good times would be stated as “4 to 1.” Fair markets for contingent claims (such as insurance markets) will also reflect these odds. An analogy is provided by the “odds” quoted in horse races. These odds are “fair” when they reflect the true probabilities that various horses will win.

### 7.12.5 Risk aversion

We are now in a position to show how risk aversion is manifested in the state-preference model. Specifically, we can show that, if contingent claims markets are fair, then a utility-maximizing individual will opt for a situation in which $W_g = W_b$; that is, he or she will arrange matters so that the wealth ultimately obtained is the same no matter what state occurs.

As in previous chapters, maximization of utility subject to a budget constraint requires that this individual set the $MRS$ of $W_g$ for $W_b$ equal to the ratio of these “goods” prices:

$$MRS = \frac{\partial E[U(W)]/\partial W_g}{\partial E[U(W)]/\partial W_b} = \frac{(1 - \pi)U'(W_g)}{\pi U'(W_b)} = \frac{p_g}{p_b}. \tag{7.61}$$

In view of the assumption that markets for contingent claims are fair (Equation 7.60), this first-order condition reduces to

$$\frac{U'(W_g)}{U'(W_b)} = 1$$

or[23]

$$W_g = W_b. \tag{7.62}$$

> **[Note 23]**　This step requires that utility be state independent and that $U'(W) > 0$.

Hence this individual, when faced with fair markets in contingent claims on wealth, will be risk averse and will choose to ensure that he or she has the same level of wealth regardless of which state occurs.

### 7.12.6 A graphic analysis

Figure 7.6 illustrates risk aversion with a graph. This individual's budget constraint $(I)$ is shown to be tangent to the $U_1$ indifference curve where $W_g = W_b$—a point on the “certainty line” where wealth $(W^*)$ is independent of which state of the world occurs. At $W^*$ the slope of the indifference curve $[(1 - \pi)/\pi]$ is precisely equal to the price ratio $p_g/p_b$.

![Figure 7.6](../images/chapter7/fig7-6-risk-aversions-in-the-state-preference-model.png)

*Figure 7.6　Risk Aversions in the State-Preference Model*

If the market for contingent wealth claims were not fair, utility maximization might not occur on the certainty line. Suppose, for example, that $(1 - \pi)/\pi = 4$ but that $p_g/p_b = 2$ because ensuring wealth in bad times proves costly. In this case, the budget constraint would resemble line $I'$ in Figure 7.6, and utility maximization would occur below the certainty line.[24] In this case, this individual would gamble a bit by opting for $W_g > W_b$ because claims on $W_b$ are relatively costly. Example 7.6 shows the usefulness of this approach in evaluating some of the alternatives that might be available.

> **[Note 24]**　Because (as Equation 7.61 shows) the $MRS$ on the certainty line is always $(1 - \pi)/\pi$, tangencies with a flatter slope than this must occur below the line.

**Example 7.6　Insurance in the State-Preferences Model**

We can illustrate the state-preference approach by recasting the auto insurance illustration from Example 7.2 as a problem involving the two contingent commodities “wealth with no theft” $(W_g)$ and “wealth with a theft” $(W_b)$. If, as before, we assume logarithmic utility and that the probability of a theft is $\pi = 0.25$, then expected utility is

$$E[U(W)] = 0.75U(W_g) + 0.25U(W_b) = 0.75\ln W_g + 0.25\ln W_b. \tag{7.63}$$

If the individual takes no action, then utility is determined by the initial wealth endowment, $W_{0g} = 100{,}000$ and $W_{0b} = 80{,}000$, so

$$E_{no}[U(W)] = 0.75\ln 100{,}000 + 0.25\ln 80{,}000 = 11.45714. \tag{7.64}$$

To study trades away from these initial endowments, we write the budget constraint in terms of the prices of the contingent commodities, $p_g$ and $p_b$:

$$p_g W_{0g} + p_b W_{0b} = p_g W_g + p_b W_b. \tag{7.65}$$

Assuming that these prices equal the probabilities of the two states $(p_g = 0.75, p_b = 0.25)$, this constraint can be written as

$$0.75(100{,}000) + 0.25(80{,}000) = 95{,}000 = 0.75W_g + 0.25W_b; \tag{7.66}$$

that is, the expected value of wealth is <span>&#36;</span>95,000, and this person can allocate this amount between $W_g$ and $W_b$. Now maximization of utility with respect to this budget constraint yields $W_g = W_b = 95{,}000$. Consequently, the individual will move to the certainty line and receive an expected utility of

$$E_A[U(W)] = \ln 95{,}000 = 11.46163, \tag{7.67}$$

a clear improvement over doing nothing. To obtain this improvement, this person must be able to transfer <span>&#36;</span>5,000 of wealth in good times (no theft) into <span>&#36;</span>15,000 of extra wealth in bad times (theft). A fair insurance contract, call it contract A, would allow this because it would cost <span>&#36;</span>5,000 but return <span>&#36;</span>20,000 should a theft occur (but nothing should no theft occur). Notice here that the wealth changes promised by insurance—$dW_b/dW_g = 15{,}000/-5{,}000 = -3$—exactly equal the negative of the odds ratio $-(1 - \pi)/\pi = -0.75/0.25 = -3$.

**A policy with a deductible provision.** A number of other insurance contracts might be utility improving in this situation, although not all of them would lead to choices that lie on the certainty line. For example, a policy B that cost <span>&#36;</span>5,200 and returned <span>&#36;</span>20,000 in case of a theft would permit this person to reach the certainty line with $W_g = W_b = 94{,}800$ and expected utility

$$E_B[U(W)] = \ln 94{,}800 = 11.45953, \tag{7.68}$$

which also exceeds the utility obtainable from the initial endowment. A policy that costs <span>&#36;</span>4,900 and requires the individual to incur the first <span>&#36;</span>1,000 of a loss from theft would yield

$$W_g = 100{,}000 - 4{,}900 = 95{,}100,\quad W_b = 80{,}000 - 4{,}900 + 19{,}000 = 94{,}100; \tag{7.69}$$

the expected utility from this policy, label it C, equals

$$E_C[U(W)] = 0.75\ln 95{,}100 + 0.25\ln 94{,}100 = 11.46004. \tag{7.70}$$

Although this policy does not permit this person to reach the certainty line, it is utility improving. Insurance need not be complete to offer the promise of higher utility.

**QUERY:** What is the maximum amount an individual would be willing to pay for an insurance policy under which he or she had to absorb the first <span>&#36;</span>1,000 of loss?

### 7.12.7 Risk aversion and risk premiums

The state-preference model is also especially useful for analyzing the relationship between risk aversion and individuals' willingness to pay for risk. Consider two people, each of whom starts with a certain wealth, $W_0$. Each person seeks to maximize an expected utility function of the form

$$E[U(W)] = (1 - \pi)\frac{W_g^R}{R} + \pi\frac{W_b^R}{R}. \tag{7.71}$$

Here the utility function exhibits constant relative risk aversion (see Example 7.4). Notice also that the function closely resembles the CES utility function we examined in Chapter 3 and elsewhere. The parameter $R$ determines both the degree of risk aversion and the degree of curvature of indifference curves implied by the function. A risk-averse individual will have a large negative value for $R$ and have sharply curved indifference curves, such as $U_1$ shown in Figure 7.7. A person with more tolerance for risk will have a higher value of $R$ and flatter indifference curves (such as $U_2$).[25]

> **[Note 25]**　Tangency of $U_1$ and $U_2$ at $W_0$ is ensured because the $MRS$ along the certainty line is given by $(1 - \pi)/\pi$ regardless of the value of $R$.

Suppose now these individuals are faced with the prospect of losing $h$ dollars of wealth in bad times. Such a risk would be acceptable to individual 2 if wealth in good times were to increase from $W_0$ to $W_2$. For the risk-averse individual 1, however, wealth would have to increase to $W_1$ to make the risk acceptable. Therefore, the difference between $W_1$ and $W_2$

![Figure 7.7](../images/chapter7/fig7-7-risk-aversion-and-risk-premiums.png)

*Figure 7.7　Risk Aversion and Risk Premiums*

indicates the effect of risk aversion on willingness to assume risk. Some of the problems in this chapter make use of this graphic device for showing the connection between preferences (as reflected by the utility function in Equation 7.71) and behavior in risky situations.

## 7.13 ASYMMETRY OF INFORMATION

One obvious implication of the study of information acquisition is that the level of information that an individual buys will depend on the per-unit price of information messages. Unlike the market price for most goods (which we usually assume to be the same for everyone), there are many reasons to believe that information costs may differ significantly among individuals. Some individuals may possess specific skills relevant to information acquisition (e.g., they may be trained mechanics), whereas others may not possess such skills. Some individuals may have other types of experience that yield valuable information, whereas others may lack that experience. For example, the seller of a product will usually know more about its limitations than will a buyer because the seller will know precisely how the good was made and where possible problems might arise. Similarly, large-scale repeat buyers of a good may have greater access to information about it than would first-time buyers. Finally, some individuals may have invested in some types of information services (e.g., by having a computer link to a brokerage firm or by subscribing to *Consumer Reports*) that make the marginal cost of obtaining additional information lower than for someone without such an investment.

All these factors suggest that the level of information will sometimes differ among the participants in market transactions. Of course, in many instances, information costs may be low and such differences may be minor. Most people can appraise the quality of fresh vegetables fairly well just by looking at them, for example. But when information costs are high and variable across individuals, we would expect them to find it advantageous to acquire different amounts of information. We will postpone a detailed study of such situations until Chapter 18.

## SUMMARY

The goal of this chapter was to provide some basic material for the study of individual behavior in uncertain situations. The key concepts covered are listed as follows.

- The most common way to model behavior under uncertainty is to assume that individuals seek to maximize the expected utility of their actions.

- Individuals who exhibit a diminishing marginal utility of wealth are risk averse. That is, they generally refuse fair bets.

- Risk-averse individuals will wish to insure themselves completely against uncertain events if insurance premiums are actuarially fair. They may be willing to pay more than actuarially fair premiums to avoid taking risks.

- Two utility functions have been extensively used in the study of behavior under uncertainty: the constant absolute risk aversion (CARA) function and the constant relative risk aversion (CRRA) function. Neither is completely satisfactory on theoretical grounds.

- Methods for reducing the risk involved in a situation include transferring risk to those who can bear it more effectively through insurance, spreading risk across several activities through diversification, preserving options for dealing with the various outcomes that arise, and acquiring information to determine which outcomes are more likely.

- One of the most extensively studied issues in the economics of uncertainty is the “portfolio problem,” which asks how an investor will split his or her wealth among available assets. A simple version of the problem is used to illustrate the value of diversification in the text; the Extensions provide a detailed analysis.

- Information is valuable because it permits individuals to make better decisions in uncertain situations. Information can be most valuable when individuals have some flexibility in their decision making.

- The state-preference approach allows decision making under uncertainty to be approached in a familiar choice-theoretic framework.

## PROBLEMS

**7.1**

George is seen to place an even-money <span>&#36;</span>100,000 bet on the Bulls to win the NBA Finals. If George has a logarithmic utility-of-wealth function and if his current wealth is <span>&#36;</span>1,000,000, what must he believe is the minimum probability that the Bulls will win?

**7.2**

Show that if an individual’s utility-of-wealth function is convex then he or she will prefer fair gambles to income certainty and may even be willing to accept somewhat unfair gambles. Do you believe this sort of risk-taking behavior is common? What factors might tend to limit its occurrence?

**7.3**

An individual purchases a dozen eggs and must take them home. Although making trips home is costless, there is a 50 percent chance that all the eggs carried on any one trip will be broken during the trip. The individual considers two strategies: (1) take all 12 eggs in one trip or (2) take two trips with six eggs in each trip.

a. List the possible outcomes of each strategy and the probabilities of these outcomes. Show that, on average, six eggs will remain unbroken after the trip home under either strategy.

b. Develop a graph to show the utility obtainable under each strategy. Which strategy will be preferable?

c. Could utility be improved further by taking more than two trips? How would this possibility be affected if additional trips were costly?

**7.4**

Suppose there is a 50–50 chance that a risk-averse individual with a current wealth of <span>&#36;</span>20,000 will contract a debilitating disease and suffer a loss of <span>&#36;</span>10,000.

a. Calculate the cost of actuarially fair insurance in this situation and use a utility-of-wealth graph (such as shown in Figure 7.1) to show that the individual will prefer fair insurance against this loss to accepting the gamble uninsured.

b. Suppose two types of insurance policies were available: (1) a fair policy covering the complete loss and (2) a fair policy covering only half of any loss incurred. Calculate the cost of the second type of policy and show that the individual will generally regard it as inferior to the first.

**7.5**

Ms. Fogg is planning an around-the-world trip on which she plans to spend <span>&#36;</span>10,000. The utility from the trip is a function of how much she actually spends on it $(Y)$, given by

$$U(Y) = \ln Y.$$

a. If there is a 25 percent probability that Ms. Fogg will lose <span>&#36;</span>1,000 of her cash on the trip, what is the trip’s expected utility?

b. Suppose that Ms. Fogg can buy insurance against losing the <span>&#36;</span>1,000 (say, by purchasing traveler’s checks) at an “actuarially fair” premium of <span>&#36;</span>250. Show that her expected utility is higher if she purchases this insurance than if she faces the chance of losing the <span>&#36;</span>1,000 without insurance.

c. What is the maximum amount that Ms. Fogg would be willing to pay to insure her <span>&#36;</span>1,000?

**7.6**

In deciding to park in an illegal place, any individual knows that the probability of getting a ticket is $p$ and that the fine for receiving the ticket is $f$. Suppose that all individuals are risk averse (i.e., $U''(W) < 0$, where $W$ is the individual’s wealth).

Will a proportional increase in the probability of being caught or a proportional increase in the fine be a more effective deterrent to illegal parking? *Hint:* Use the Taylor series approximation $U(W - f) = U(W) - fU'(W) + (f^2/2)U''(W)$.

**7.7**

In Equation 7.30 we showed that the amount an individual is willing to pay to avoid a fair gamble $(h)$ is given by $p = 0.5E(h^2)r(W)$, where $r(W)$ is the measure of absolute risk aversion at this person’s initial level of wealth. In this problem we look at the size of this payment as a function of the size of the risk faced and this person’s level of wealth.

a. Consider a fair gamble $(v)$ of winning or losing <span>&#36;</span>1. For this gamble, what is $E(v^2)$?

b. Now consider varying the gamble in part (a) by multiplying each prize by a positive constant $k$. Let $h = kv$. What is the value of $E(h^2)$?

c. Suppose this person has a logarithmic utility function $U(W) = \ln W$. What is a general expression for $r(W)$?

d. Compute the risk premium $(p)$ for $k = 0.5$, 1, and 2 and for $W = 10$ and 100. What do you conclude by comparing the six values?

**7.8**

A farmer believes there is a 50–50 chance that the next growing season will be abnormally rainy. His expected utility function has the form

$$E[U(Y)] = \frac{1}{2}\ln Y_{NR} + \frac{1}{2}\ln Y_R,$$

where $Y_{NR}$ and $Y_R$ represent the farmer’s income in the states of “normal rain” and “rainy,” respectively.

a. Suppose the farmer must choose between two crops that promise the following income prospects:

![Crop income prospects](../images/chapter7/table7-8-crop-income-prospects.png)

<!-- 原书该表为习题 7.8 内嵌小表，截图无标题横幅、仅表头下一条横线（Corn 行下无底线，回源确认非裁切遗漏）；下列 caption/label 为底稿补写。
\caption{Crop income prospects}
\label{tab:crop-income-prospects}
\begin{tabular}{lcc}
Crop & $Y_{NR}$ & $Y_R$ \\ \hline
Wheat & \$28,000 & \$10,000 \\
Corn & \$19,000 & \$15,000 \\
\end{tabular}
-->

Which of the crops will he plant?

b. Suppose the farmer can plant half his field with each crop. Would he choose to do so? Explain your result.

c. What mix of wheat and corn would provide maximum expected utility to this farmer?

d. Would wheat crop insurance—which is available to farmers who grow only wheat and which costs <span>&#36;</span>4,000 and pays off <span>&#36;</span>8,000 in the event of a rainy growing season—cause this farmer to change what he plants?

**7.9**

Maria has <span>&#36;</span>1 she can invest in two assets, $A$ and $B$. A dollar invested in $A$ has a 50–50 chance of returning 16 or nothing and in $B$ has a 50–50 chance of returning 9 or nothing. Maria’s utility over wealth is given by the function $U(W) = \sqrt{W}$.

a. Suppose the assets’ returns are independent.

(1) Despite the fact that $A$ has a much higher expected return than $B$, show that Maria would prefer to invest half of her money in $B$ rather than investing everything in $A$.

(2) Let $a$ be the fraction of the dollar she invests in $A$. What value would Maria choose if she could pick any $a$ between 0 and 1? *Hint:* Write down her expected utility as a function of $a$ and then either graph this function and look for the peak or compute this function over the grid of values $a = 0$, 0.1, 0.2, etc.

b. Now suppose the assets’ returns are perfectly negatively correlated: When $A$ has a positive return, $B$ returns nothing and vice versa.

(1) Show that Maria is better off investing half her money in each asset now than when the assets’ returns were independent.

(2) If she can choose how much to invest in each, show that she would choose to invest a greater fraction in $B$ than when assets’ returns were independent.

**7.10**

Return to Example 7.5, in which we computed the value of the real option provided by a flexible-fuel car. Continue to assume that the payoff from a fossil-fuel-burning car is $O_1(x) = 1 - x$. Now assume that the payoff from the biofuel car is higher, $O_2(x) = 2x$. As before, $x$ is a random variable uniformly distributed between 0 and 1, capturing the relative availability of biofuels versus fossil fuels on the market over the future lifespan of the car.

a. Assume the buyer is risk neutral with von Neumann–Morgenstern utility function $U(x) = x$. Compute the option value of a flexible-fuel car that allows the buyer to reproduce the payoff from either single-fuel car.

b. Repeat the option value calculation for a risk-averse buyer with utility function $U(x) = \sqrt{x}$.

c. Compare your answers with Example 7.5. Discuss how the increase in the value of the biofuel car affects the option value provided by the flexible-fuel car.

## ANALYTICAL PROBLEMS

**7.11　HARA utility**

The CARA and CRRA utility functions are both members of a more general class of utility functions called *harmonic absolute risk aversion* (HARA) functions. The general form for this function is $U(W) = \theta(\mu + W/\gamma)^{1-\gamma}$, where the various parameters obey the following restrictions:

- $\gamma \leq 1$,
- $\mu + W/\gamma > 0$,
- $\theta[(1 - \gamma)/\gamma] > 0$.

The reasons for the first two restrictions are obvious; the third is required so that $U' > 0$.

a. Calculate $r(W)$ for this function. Show that the reciprocal of this expression is linear in $W$. This is the origin of the term *harmonic* in the function’s name.

b. Show that when $\mu = 0$ and $\theta = [(1 - \gamma)/\gamma]^{\gamma - 1}$, this function reduces to the CRRA function given in Chapter 7 (see footnote 17).

c. Use your result from part (a) to show that if $\gamma \to \infty$, then $r(W)$ is a constant for this function.

d. Let the constant found in part (c) be represented by $A$. Show that the implied form for the utility function in this case is the CARA function given in Equation 7.35.

e. Finally, show that a quadratic utility function can be generated from the HARA function simply by setting $\gamma = -1$.

f. Despite the seeming generality of the HARA function, it still exhibits several limitations for the study of behavior in uncertain situations. Describe some of these shortcomings.

**7.12　More on the CRRA function**

For the CRRA utility function (Equation 7.42), we showed that the degree of risk aversion is measured by $1 - R$. In Chapter 3 we showed that the elasticity of substitution for the same function is given by $1/(1 - R)$. Hence the measures are reciprocals of each other. Using this result, discuss the following questions.

a. Why is risk aversion related to an individual’s willingness to substitute wealth between states of the world? What phenomenon is being captured by both concepts?

b. How would you interpret the polar cases $R = 1$ and $R = -\infty$ in both the risk-aversion and substitution frameworks?

c. A rise in the price of contingent claims in “bad” times $(p_b)$ will induce substitution and income effects into the demands for $W_g$ and $W_b$. If the individual has a fixed budget to devote to these two goods, how will choices among them be affected? Why might $W_g$ rise or fall depending on the degree of risk aversion exhibited by the individual?

d. Suppose that empirical data suggest an individual requires an average return of 0.5 percent before being tempted to invest in an investment that has a 50–50 chance of gaining or losing 5 percent. That is, this person gets the same utility from $W_0$ as from an even bet on $1.055 W_0$ and $0.955 W_0$.

(1) What value of $R$ is consistent with this behavior?

(2) How much average return would this person require to accept a 50–50 chance of gaining or losing 10 percent?

*Note:* This part requires solving nonlinear equations, so approximate solutions will suffice. The comparison of the risk-reward trade-off illustrates what is called the *equity premium puzzle* in that risky investments seem actually to earn much more than is consistent with the degree of risk aversion suggested by other data. See N. R. Kocherlakota, “The Equity Premium: It’s Still a Puzzle,” *Journal of Economic Literature* (March 1996): 42–71.

**7.13　Graphing risky investments**

Investment in risky assets can be examined in the state-preference framework by assuming that $W_0$ dollars invested in an asset with a certain return $r$ will yield $W_0(1 + r)$ in both states of the world, whereas investment in a risky asset will yield $W_0(1 + r_g)$ in good times and $W_0(1 + r_b)$ in bad times (where $r_g > r > r_b$).

a. Graph the outcomes from the two investments.

b. Show how a “mixed portfolio” containing both risk-free and risky assets could be illustrated in your graph. How would you show the fraction of wealth invested in the risky asset?

c. Show how individuals’ attitudes toward risk will determine the mix of risk-free and risky assets they will hold. In what case would a person hold no risky assets?

d. If an individual’s utility takes the constant relative risk aversion form (Equation 7.42), explain why this person will not change the fraction of risky assets held as his or her wealth increases.[26]

> **[Note 26]**　This problem is based on J. E. Stiglitz, “The Effects of Income, Wealth, and Capital Gains Taxation in Risk Taking,” *Quarterly Journal of Economics* (May 1969): 263–83.

**7.14　The portfolio problem with a Normally distributed risky asset**

In Example 7.3 we showed that a person with a CARA utility function who faces a Normally distributed risk will have expected utility of the form $E[U(W)] = \mu_W - (A/2)\sigma_W^2$, where $\mu_W$ is the expected value of wealth and $\sigma_W^2$ is its variance. Use this fact to solve for the optimal portfolio allocation for a person with a CARA utility function who must invest $k$ of his or her wealth in a Normally distributed risky asset whose expected return is $\mu_r$ and variance in return is $\sigma_r^2$ (your answer should depend on $A$). Explain your results intuitively.

## BEHAVIORAL PROBLEM

**7.15　Prospect theory**

Two pioneers of the field of behavioral economics, Daniel Kahneman (winner of the Nobel Prize in economics and author of bestselling book *Thinking Fast and Slow*) and Amos Tversky (deceased before the prize was awarded), conducted an experiment in which they presented different groups of subjects with one of the following two scenarios:

- Scenario 1: In addition to <span>&#36;</span>1,000 up front, the subject must choose between two gambles. Gamble $A$ offers an even chance of winning <span>&#36;</span>1,000 or nothing. Gamble $B$ provides <span>&#36;</span>500 with certainty.

- Scenario 2: In addition to <span>&#36;</span>2,000 given up front, the subject must choose between two gambles. Gamble $C$ offers an even chance of losing <span>&#36;</span>1,000 or nothing. Gamble $D$ results in the loss of <span>&#36;</span>500 with certainty.

a. Suppose Standard Stan makes choices under uncertainty according to expected utility theory. If Stan is risk neutral, what choice would he make in each scenario?

b. What choice would Stan make if he is risk averse?

c. Kahneman and Tversky found 16 percent of subjects chose $A$ in the first scenario and 68 percent chose $C$ in the second scenario. Based on your preceding answers, explain why these findings are hard to reconcile with expected utility theory.

d. Kahneman and Tversky proposed an alternative to expected utility theory, called prospect theory, to explain the experimental results. The theory is that people’s current income level functions as an “anchor point” for them. They are risk averse over gains beyond this point but sensitive to small losses below this point. This sensitivity to small losses is the opposite of risk aversion: A risk-averse person suffers disproportionately more from a large than a small loss.

(1) Prospect Pete makes choices under uncertainty according to prospect theory. What choices would he make in Kahneman and Tversky’s experiment? Explain.

(2) Draw a schematic diagram of a utility curve over money for Prospect Pete in the first scenario. Draw a utility curve for him in the second scenario. Can the same curve suffice for both scenarios, or must it shift? How do Pete’s utility curves differ from the ones we are used to drawing for people like Standard Stan?

## SUGGESTIONS FOR FURTHER READING

Arrow, K. J. “The Role of Securities in the Optimal Allocation of Risk Bearing.” *Review of Economic Studies* 31 (1963): 91–96.

　　*Introduces the state-preference concept and interprets securities as claims on contingent commodities.*

Arrow, K. J. “Uncertainty and the Welfare Economics of Medical Care.” *American Economic Review* 53 (1963): 941–73.

　　*Excellent discussion of the welfare implications of insurance. Has a clear, concise, mathematical appendix. Should be read in conjunction with Pauly’s article on moral hazard (see Chapter 18).*

Bernoulli, D. “Exposition of a New Theory on the Measurement of Risk.” *Econometrica* 22 (1954): 23–36.

　　*Reprint of the classic analysis of the St. Petersburg paradox.*

Dixit, A. K., and R. S. Pindyck. *Investment under Uncertainty.* Princeton, NJ: Princeton University Press, 1994.

　　*Focuses mainly on the investment decision by firms but has good coverage of option concepts.*

Friedman, M., and L. J. Savage. “The Utility Analysis of Choice.” *Journal of Political Economy* 56 (1948): 279–304.

　　*Analyzes why individuals may both gamble and buy insurance. Very readable.*

Gollier, Christian. *The Economics of Risk and Time.* Cambridge, MA: MIT Press, 2001.

　　*Contains a complete treatment of many of the issues discussed in this chapter. Especially good on the relationship between allocation under uncertainty and allocation over time.*

Kahneman, D. *Thinking Fast and Slow.* New York: Farrar, Straus and Giroux, 2011.

　　*A bestselling book synthesizing the author’s enormous body of pathbreaking research on behavioral psychology and its implications for economics. Chapter 26 covers Prospect Theory.*

Mas-Colell, Andreu, Michael D. Whinston, and Jerry R. Green. *Microeconomic Theory.* New York: Oxford University Press, 1995, chap. 6.

　　*Provides a good summary of the foundations of expected utility theory. Also examines the “state independence” assumption in detail and shows that some notions of risk aversion carry over into cases of state dependence.*

Pratt, J. W. “Risk Aversion in the Small and in the Large.” *Econometrica* 32 (1964): 122–36.

　　*Theoretical development of risk-aversion measures. Fairly technical treatment but readable.*

Rothschild, M., and J. E. Stiglitz. “Increasing Risk: 1. A Definition.” *Journal of Economic Theory* 2 (1970): 225–43.

　　*Develops an economic definition of what it means for one gamble to be “riskier” than another. A sequel article in the Journal of Economic Theory provides economic illustrations.*

Silberberg, E., and W. Suen. *The Structure of Economics: A Mathematical Analysis*, 3rd ed. Boston: Irwin/McGraw-Hill, 2001.

　　*Chapter 13 provides a nice introduction to the relationship between statistical concepts and expected utility maximization. Also shows in detail the integration mentioned in Example 7.3.*

## EXTENSIONS: THE PORTFOLIO PROBLEM

One of the classic problems in the theory of behavior under uncertainty is the issue of how much of his or her wealth a risk-averse investor should invest in a risky asset. Intuitively, it seems that the fraction invested in risky assets should be smaller for more risk-averse investors, and one goal of our analysis in these Extensions will be to show that formally. We will then see how to generalize the model to consider portfolios with many such assets, finally working up to the Capital Asset Pricing model, a staple of financial economics courses.

### E7.1 Basic model with one risky asset

To get started, assume that an investor has a certain amount of wealth, $W_0$, to invest in one of two assets. The first asset yields a certain return of $r_f$, whereas the second asset’s return is a random variable, $r$. If we let the amount invested in the risky asset be denoted by $k$, then this person’s wealth at the end of one period will be

$$W = (W_0 - k)(1 + r_f) + k(1 + r) = W_0(1 + r_f) + k(r - r_f). \tag{i}$$

Notice three things about this end-of-period wealth. First, $W$ is a random variable because its value depends on $r$. Second, $k$ can be either positive or negative here depending on whether this person buys the risky asset or sells it short. As we shall see, however, in the usual case $E(r - r_f) > 0$, and this will imply $k \geq 0$. Finally, notice also that Equation i allows for a solution in which $k > W_0$. In this case, this investor would leverage his or her investment in the risky asset by borrowing at the risk-free rate $r_f$.

If we let $U(W)$ represent this investor’s utility function, then the von Neumann–Morgenstern theorem states that he or she will choose $k$ to maximize $E[U(W)]$. The first-order condition for such a maximum is

$$\frac{\partial E[U(W)]}{\partial k} = \frac{\partial E[U(W_0(1 + r_f) + k(r - r_f))]}{\partial k} = E[U' \cdot (r - r_f)] = 0. \tag{ii}$$

In calculating this first-order condition, we can differentiate through the expected value operator, $E$. See Chapter 2 for a discussion of differentiating integrals (of which an expected value operator is an example). Equation ii involves the expected value of the product of marginal utility and the term $r - r_f$. Both of these terms are random. Whether $r - r_f$ is positive or negative will depend on how well the risky assets perform over the next period. But the return on this risky asset will also affect this investor’s end-of-period wealth and thus will affect his or her marginal utility. If the investment does well, $W$ will be large and marginal utility will be relatively low (because of diminishing marginal utility). If the investment does poorly, wealth will be relatively low and marginal utility will be relatively high. Hence in the expected value calculation in Equation ii, negative outcomes for $r - r_f$ will be weighted more heavily than positive outcomes to take the utility consequences of these outcomes into account. If the expected value in Equation ii were positive, a person could increase his or her expected utility by investing more in the risky asset. If the expected value were negative, he or she could increase expected utility by reducing the amount of the risky asset held. Only when the first-order condition holds will this person have an optimal portfolio.

Two other conclusions can be drawn from Equation ii. First, as long as $E(r - r_f) > 0$, an investor will choose positive amounts of the risky asset. To see why, notice that meeting Equation ii will require that fairly large values of $U'$ be attached to situations where $r - r_f$ turns out to be negative. That can only happen if the investor owns positive amounts of the risky asset so that end-of-period wealth is low in such situations.

A second conclusion from Equation ii is that investors who are more risk averse will hold smaller amounts of the risky asset. Again, the reason relates to the shape of the $U'$ function. For risk-averse investors, marginal utility rises rapidly as wealth falls. Hence they need relatively little exposure to potential negative outcomes from holding the risky asset to satisfy Equation ii.

### E7.2 CARA utility

To make further progress on the portfolio problem requires that we make some specific assumptions about the investor’s utility function. Suppose it is given by the CARA form: $U(W) = -e^{-AW} = -\exp(-AW)$. Then the marginal utility function is given by $U'(W) = A\exp(-AW)$; substituting for end-of-period wealth, we have

$$U'(W) = A\exp[-A(W_0(1 + r_f) + k(r - r_f))] = A\exp[-AW_0(1 + r_f)]\exp[-Ak(r - r_f)]. \tag{iii}$$

That is, the marginal utility function can be separated into a random part and a nonrandom part (both initial wealth and the risk-free rate are nonrandom). Hence the optimality condition from Equation ii can be written as

$$E[U' \cdot (r - r_f)] = A\exp[-AW_0(1 + r_f)]\,E[\exp(-Ak(r - r_f)) \cdot (r - r_f)] = 0. \tag{iv}$$

Now we can divide by the exponential function of initial wealth, leaving an optimality condition that involves only terms in $k$, $A$, and $r - r_f$. Solving this condition for the optimal level of $k$ can in general be difficult (but see Problem 7.14). Regardless of the specific solution, however, Equation iv shows that this optimal investment amount will be a constant regardless of the level of initial wealth. Hence the CARA function implies that the fraction of wealth that an investor holds in risky assets should decrease as wealth increases—a conclusion that seems precisely contrary to empirical data, which tend to show the fraction of wealth held in risky assets increasing with wealth.

If we instead assumed utility took the CRRA rather than the CARA form, we could show (with some patience) that all individuals with the same risk tolerance will hold the same fraction of wealth in risky assets, regardless of their absolute levels of wealth. Although this conclusion is slightly more in accord with the facts than is the conclusion from the CARA function, it still falls short of explaining why the fraction of wealth held in risky assets tends to increase with wealth.

### E7.3 Portfolios of many risky assets

Additional insight can be gained if the model is generalized to allow for many risky assets. Let the return on each of $n$ risky assets be the random variable $r_i$ ($i = 1, \ldots, n$). The expected values and variances of these assets’ returns are denoted by $E(r_i) = \mu_i$ and $\operatorname{Var}(r_i) = \sigma_i^2$, respectively. An investor who invests a portion of his or her wealth in a portfolio of these assets will obtain a random return $(r_p)$ given by

$$r_p = \sum_{i=1}^{n} \alpha_i r_i, \tag{v}$$

where $\alpha_i \geq 0$ is the fraction of the risky portfolio held in asset $i$ and where $\sum_{i=1}^{n}\alpha_i = 1$. In this situation, the expected return on this portfolio will be

$$E(r_p) = \mu_p = \sum_{i=1}^{n} \alpha_i \mu_i. \tag{vi}$$

If the returns of each asset are independent, then the variance of the portfolio’s return will be

$$\operatorname{Var}(r_p) = \sigma_p^2 = \sum_{i=1}^{n} \alpha_i^2 \sigma_i^2. \tag{vii}$$

If the returns are not independent, Equation vii would have to be modified to take covariances among the returns into account. Using this general notation, we now proceed to look at some aspects of this portfolio allocation problem.

### E7.4 Optimal portfolios

With many risky assets, the optimal portfolio problem can be divided into two steps. The first step is to consider portfolios of just the risky assets. The second step is to add in the riskless one.

To solve for the optimal portfolio of just the risky assets, one can proceed as in the text, where in the section on diversification we looked at the optimal investment weights across just two risky assets. Here, we will choose a general set of asset weightings (the $\alpha_i$) to minimize the variance (or standard deviation) of the portfolio for each potential expected return. The solution to this problem yields an “efficiency frontier” for risky asset portfolios such as that represented by the line $EE$ in Figure E7.1. Portfolios that lie below this frontier are inferior to those on the frontier because they offer lower expected returns for any degree of risk. Portfolio returns above the frontier are unattainable. Sharpe (1970) discusses the mathematics associated with constructing the $EE$ frontier.

Now add a risk-free asset with expected return $\mu_f$ and $\sigma_f = 0$, shown as point $R$ in Figure E7.1. Optimal portfolios will now consist of mixtures of this asset with risky ones. All such portfolios will lie along the line $RP$ in the figure, because this shows the maximum return attainable for each value of $\sigma$ for various portfolio allocations. These allocations will contain only one specific set of risky assets: the set represented by point $M$. In equilibrium this will be the “market portfolio” consisting of all capital assets held in proportion to their market valuations. This market portfolio will provide an expected return of $\mu_M$ and a standard deviation of that return of $\sigma_M$. The equation for the line $RP$ that represents any mixed portfolio is given by the linear equation

$$\mu_p = \mu_f + \frac{\mu_M - \mu_f}{\sigma_M}\cdot\sigma_p. \tag{viii}$$

This shows that the market line $RP$ permits individual investors to “purchase” returns in excess of the risk-free return $(\mu_M - \mu_f)$ by taking on proportionally more risk $(\sigma_P/\sigma_M)$. For choices on $RP$ to the left of the market point $M$, $\sigma_P/\sigma_M < 1$ and $\mu_f < \mu_P < \mu_M$. High-risk points to the right of $M$—which can be obtained by borrowing to produce a leveraged portfolio—will have $\sigma_P/\sigma_M > 1$ and will promise an expected return in excess of what is provided by the market portfolio $(\mu_P > \mu_M)$. Tobin (1958) was one of the first economists to recognize the role that risk-free assets play in identifying the market portfolio and in setting the terms on which investors can obtain returns above risk-free levels.

![Figure E7.1](../images/chapter7/figE7-1-efficient-portfolios.png)

*Figure E7.1　Efficient Portfolios*

### E7.5 Individual choices

Figure E7.2 illustrates the portfolio choices of various investors facing the options offered by the line $RP$. This figure illustrates the type of portfolio choice model previously described in this chapter. Individuals with low tolerance for risk (I) will opt for portfolios that are heavily weighted toward the risk-free asset. Investors willing to assume a modest degree of risk (II) will opt for portfolios close to the market portfolio. High-risk investors (III) may opt for leveraged portfolios. Notice that all investors face the same “price” of risk $(\mu_M - \mu_f)$ with their expected returns being determined by how much relative risk $(\sigma_P/\sigma_M)$ they are willing to incur. Notice also that the risk associated with an investor’s portfolio depends only on the fraction of the portfolio invested in the market portfolio $(\alpha)$ because $\sigma_P^2 = \alpha^2\sigma_M^2 + (1 - \alpha)^2\cdot 0$. Hence $\sigma_P/\sigma_M = \alpha$ and so the investor’s choice of portfolio is equivalent to his or her choice of risk.

![Figure E7.2](../images/chapter7/figE7-2-investor-behavior-and-risk-aversion.png)

*Figure E7.2　Investor Behavior and Risk Aversion*

**Mutual funds**

The notion of portfolio efficiency has been widely applied to the study of mutual funds. In general, mutual funds are a good answer to small investors’ diversification needs. Because such funds pool the funds of many individuals, they are able to achieve economies of scale in transactions and management costs. This permits fund owners to share in the fortunes of a much wider variety of equities than would be possible if each acted alone. But mutual fund managers have incentives of their own; therefore, the portfolios they hold may not always be perfect representations of the risk attitudes of their clients. For example, Scharfstein and Stein (1990) developed a model that shows why mutual fund managers have incentives to “follow the herd” in their investment picks. Other studies, such as the classic investigation by Jensen (1968), find that mutual fund managers are seldom able to attain extra returns large enough to offset the expenses they charge investors. In recent years this has led many mutual fund buyers to favor “index” funds that seek simply to duplicate the market average (as represented, say, by the Standard and Poor’s 500 stock index). Such funds have low expenses and therefore permit investors to achieve diversification at minimal cost.

### E7.6 Capital asset pricing model

Although the analysis of E7.5 shows how a portfolio that mixes a risk-free asset with the market portfolio will be priced, it does not describe the risk-return trade-off for a single asset. Because (assuming transactions are costless) an investor can always avoid risk unrelated to the overall market by choosing to diversify with a “market portfolio,” such “unsystematic” risk will not warrant any excess return. An asset will, however, earn an excess return to the extent that it contributes to overall market risk. An asset that does not yield such extra returns would not be held in the market portfolio, so it would not be held at all. This is the fundamental insight of the capital asset pricing model (CAPM).

To examine these results formally, consider a portfolio that combines a small amount $(\alpha)$ of an asset with a random return of $x$ with the market portfolio (which has a random return of $M$). The return on this portfolio $(z)$ would be given by

$$z = \alpha x + (1 - \alpha)M. \tag{ix}$$

The expected return is

$$\mu_z = \alpha\mu_x + (1 - \alpha)\mu_M \tag{x}$$

with variance

$$\sigma_z^2 = \alpha^2\sigma_x^2 + (1 - \alpha)^2\sigma_M^2 + 2\alpha(1 - \alpha)\sigma_{x,M}, \tag{xi}$$

where $\sigma_{x,M}$ is the covariance between the return on $x$ and the return on the market.

But our previous analysis shows

$$\mu_z = \mu_f + (\mu_M - \mu_f)\cdot\frac{\sigma_z}{\sigma_M}. \tag{xii}$$

Setting Equation x equal to xii and differentiating with respect to $\alpha$ yields

$$\frac{\partial\mu_z}{\partial\alpha} = \mu_x - \mu_M = \frac{\mu_M - \mu_f}{\sigma_M}\frac{\partial\sigma_z}{\partial\alpha}. \tag{xiii}$$

By calculating $\partial\sigma_z/\partial\alpha$ from Equation xi and taking the limit as $\alpha$ approaches zero, we get

$$\mu_x - \mu_M = \frac{\mu_M - \mu_f}{\sigma_M}\left(\frac{\sigma_{x,M} - \sigma_M^2}{\sigma_M}\right), \tag{xiv}$$

or, rearranging terms,

$$\mu_x = \mu_f + (\mu_M - \mu_f)\cdot\frac{\sigma_{x,M}}{\sigma_M^2}. \tag{xv}$$

Again, risk has a reward of $\mu_M - \mu_f$ but now the quantity of risk is measured by $\sigma_{x,M}/\sigma_M^2$. This ratio of the covariance between the return $x$ and the market to the variance of the market return is referred to as the beta coefficient for the asset. Estimated beta coefficients for financial assets are reported in many publications.

**Studies of the CAPM**

This version of the CAPM carries strong implications about the determinants of any asset’s expected rate of return. Because of this simplicity, the model has been subject to a large number of empirical tests. In general these find that the model’s measure of systemic risk (beta) is indeed correlated with expected returns, whereas simpler measures of risk (e.g., the standard deviation of past returns) are not. Perhaps the most influential early empirical test that reached such a conclusion was that of Fama and MacBeth (1973). But the CAPM itself explains only a small fraction of differences in the returns of various assets. And contrary to the CAPM, a number of authors have found that many other economic factors significantly affect expected returns. Indeed, a prominent challenge to the CAPM comes from one of its original founders—see Fama and French (1992).

**References**

Fama, E. F., and K. R. French. “The Cross Section of Expected Stock Returns.” *Journal of Finance* 47 (1992): 427–66.

Fama, E. F., and J. MacBeth. “Risk Return and Equilibrium.” *Journal of Political Economy* 8 (1973): 607–36.

Jensen, M. “The Performance of Mutual Funds in the Period 1945–1964.” *Journal of Finance* (May 1968): 386–416.

Scharfstein, D. S., and J. Stein. “Herd Behavior and Investment.” *American Economic Review* (June 1990): 465–89.

Sharpe, W. F. *Portfolio Theory and Capital Markets.* New York: McGraw-Hill, 1970.

Tobin, J. “Liquidity Preference as Behavior towards Risk.” *Review of Economic Studies* (February 1958): 65–86.
