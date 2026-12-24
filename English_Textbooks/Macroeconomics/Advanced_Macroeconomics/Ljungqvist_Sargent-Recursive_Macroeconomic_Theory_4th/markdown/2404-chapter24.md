---
title: "Chapter 24 Credible Government Policies: I"
book: "Ljungqvist & Sargent, Recursive Macroeconomic Theory, 4th edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1088–1097"
printed_pages: "1049–1058"
transcribed: true
---

### 24.14. Examples: alternative ways to achieve the worst

We return to the situation envisioned before the last subsection, so that the candidate $v_1$ belongs to the required candidate set $[\underline{v},\bar{v}]$. We describe examples of some equilibria that attain value $\underline{v}$.

#### 24.14.1. Attaining the worst, method 1

We have seen that to evaluate the best sustainable value $\bar{v}$, we want to find the worst value $\underline{v}$. Many SPEs attain the worst value $\underline{v}$. To compute one such SPE strategy, we can use the following recursive procedure:

1. Set the first-period promised value $v_0=\underline{v}=r\{h(y^\#),H[h(y^\#)]\}$, where $y^\#=\arg\min r\{h(y),H[h(y)]\}$. The competitive equilibrium with the worst one-period value gives value $r[h(y^\#),y^\#]$. Given expectations $x^\#=h(y^\#)$, the government is tempted toward $H(x^\#)$, which yields one-period utility to the government of $r\{h(y^\#),H[h(y^\#)]\}$. Then use $\underline{v}$ as continuation value in the event of a deviation, and construct an increasing sequence of continuation values to reward adherence, as follows:

2. Solve $\underline{v}=(1-\delta)r[h(y^\#),y^\#]+\delta v_2$ for continuation value $v_1$.

3. For $j=1,2,\cdots$, continue solving $v_j=(1-\delta)r[h(y^\#),y^\#]+\delta v_{j+1}$ for the continuation values $v_{j+1}$ as long as $v_{j+1}\leq\bar{v}$. If $v_{j+1}$ threatens to violate this constraint at step $j=\bar{j}$, then go to step 4.

4. Use $\bar{v}$ as the continuation value, and solve $v_j=(1-\delta)r[h(y^\#),\tilde{y}]+\delta\bar{v}$ for the prescription $\tilde{y}$ to be followed if promised value $v_j$ is encountered.

5. Set $v_{j+s}=\bar{v}$ for $s\geq 1$.

#### 24.14.2. Attaining the worst, method 2

To construct another equilibrium supporting the worst SPE value, follow steps 1 and 2, and follow step 3 also, except that we continue solving $v_j=(1-\delta)r[h(y^\#),y^\#]+\delta v_{j+1}$ for the continuation values $v_{j+1}$ only so long as $v_{j+1}<v^N$. As soon as $v_{j+1}=v^{**}>v^N$, we use $v^{**}$ as both the promised value and the continuation value thereafter. In terms of our recursive strategy notation, whenever $v^{**}=r[h(y^{**}),y^{**}]$ is the promised value, $z^h(v^{**})=h(y^{**})$, $z^g(v^{**})=y^{**}$, and $v'[v^{**},z^h(v^{**}),z^g(v^{**})]=v^{**}$.

#### 24.14.3. Attaining the worst, method 3

Here is another subgame perfect equilibrium that supports $\underline{v}$. Proceed as in step 1 to find the initial continuation value $v_1$. Now set all subsequent values and continuation values to $v_1$, with associated first-period outcome $\tilde{y}$ that solves $v_1=r[h(\tilde{y}),\tilde{y}]$. It can be checked that the incentive constraint is satisfied with $\underline{v}$ the continuation value in the event of a deviation.

#### 24.14.4. Numerical example

We now illustrate the concepts and arguments using the infinitely repeated version of the taxation example. To make the problem of finding $\underline{v}$ nontrivial, we impose an upper bound on admissible tax rates given by $\bar{\tau}=1-\alpha-\epsilon$, where $\epsilon\in(0,0.5-\alpha)$. Given $\tau\in Y\equiv[0,\bar{\tau}]$, the model exhibits a unique Nash equilibrium with $\tau=0.5$. For a sufficiently small $\epsilon$, the worst one-period competitive equilibrium is $[\ell(\bar{\tau}),\bar{\tau}]$.

Set $[\alpha\ \delta\ \bar{\tau}]=[0.3\ \ 0.8\ \ 0.6]$. Compute

$$[\tau^R\ \ \tau^N]=[0.3013\ \ 0.5000],$$

$$[v^R\ \ v^N\ \ \underline{v}\ \ v_{abreu}]=[-0.6801\ \ -0.7863\ \ -0.9613\ \ -0.7370].$$

In this numerical example, Abreu's "stick-and-carrot" strategy fails to attain a value lower than the repeated Nash outcome. The reason is that the upper bound on tax rates makes the least favorable one-period return (the "stick") not so bad.

![Figure 24.14.1](../images/chapter24/fig24-14-1-continuation-values.png)

*Figure 24.14.1: Continuation values (on coordinate axis) of two SPE that attain $\underline{v}$.*

Figure 24.14.1 describes two SPEs that attain the worst SPE value $\underline{v}$ with the depicted sequences of time $t$ (promised value, tax rate) pairs. The circles represent the worst SPE attained with method 1, and the x-marks correspond to method 2. By construction, the continuation values of method 2 are less than or equal to the continuation values of method 1. Since both SPEs attain the same promised value $\underline{v}$, it follows that method 2 must be associated with higher one-period returns in some periods. Figure 24.14.2 indicates that method 2 delivers those higher one-period returns around period 20 when the prescribed tax rates are closer to the Ramsey outcome $\tau^R=0.3013$.

When varying the discount factor, we find that the cutoff value of $\delta$ below which reversion to Nash fails to support Ramsey forever is $0.2194$.

![Figure 24.14.2](../images/chapter24/fig24-14-2-tax-rates.png)

*Figure 24.14.2: Tax rates associated with the continuation values of Figure 24.14.1.*

### 24.15. Interpretations

The notion of credibility or sustainability emerges from a ruthless and complete application of two principles: rational expectations and self-interest. At each moment and for each possible history, individuals and the government act in their own best interests while expecting everyone else always to act in their best interests. A credible government policy is one that it is in the interest of the government to implement on every occasion.

The structures that we have studied have multiple equilibria that are indexed by different systems of rational expectations. Multiple equilibria are essential because what sustains a good equilibrium is a system of expectations that raises the prospect of reverting to a bad equilibrium if the government chooses to deviate from the good equilibrium. For reversion to the bad equilibrium to be credible — meaning that it is something that the private agents can expect because the government will want to act accordingly — the bad equilibrium must itself be an equilibrium. It must always be in the self-interest of all agents to behave as they are expected to. Supporting a Ramsey outcome hinges on finding an equilibrium with outcomes bad enough to deter the government from surrendering to a temporary temptation to deviate.[17]

Is the multiplicity of equilibria a strength or a weakness of such theories? Here descriptions of preferences and technologies, supplemented by the restriction of rational expectations, don't pin down outcomes. There is an independent role for expectations not based solely on fundamentals. The theory is silent about which equilibrium will prevail; the theory contains no sense in which the government chooses among equilibria.

Depending on the purpose, the multiplicity of equilibria can be regarded either as a strength or as a weakness of these theories. In inferior equilibria, the government is caught in an "expectations trap,"[18] an aspect of the theory that highlights how the government can be regarded as simply resigning itself to affirm the public's expectations about it. Within the theory, the government's strategy plays a dual role, as it does in any rational expectations model: one summarizing the government's choices, the other describing the public's rule for forecasting the government's behavior. In inferior equilibria, the government wishes that it could use a different strategy but nevertheless affirms the public's expectation that it will adhere to an inferior rule.

> **[Note 17]**　This statement means that an equilibrium is supported by beliefs about behavior at prospective histories of the economy that might never be attained or observed. Part of the literature on learning in games and dynamic economies studies situations in which it is not reasonable to expect "adaptive" agents to learn so much. See Fudenberg and Kreps (1993), Kreps (1990), and Fudenberg and Levine (1998). See Sargent (1999, 2008) for macroeconomic counterparts.

> **[Note 18]**　See Chari, Christiano, and Eichenbaum (1998).

### 24.16. Extensions

In chapter 25, we shall describe how Chang (1998) and Phelan and Stacchetti (2001) extended the machinery of this chapter to settings in which private agents' problems have natural state variables like stocks of real balances or physical capital so that their best responses to government policies satisfy Euler equations (or costate equations). This will activate an additional source of history dependence. The approach of chapter 25 merges aspects of the method described in chapter 19 and 20 with those of this chapter.

## Exercises

#### *Exercise 24.1*

Consider the following one-period economy. Let $(\xi,x,y)$ be the choice variables available to a representative agent, the market as a whole, and a benevolent government, respectively. In a rational expectations equilibrium or competitive equilibrium, $\xi=x=h(y)$, where $h(\cdot)$ is the "equilibrium response" correspondence that gives competitive equilibrium values of $x$ as a function of $y$; that is, $[h(y),y]$ is a competitive equilibrium. Let $C$ be the set of competitive equilibria.

Let $X=\{x_M,x_H\}$, $Y=\{y_M,y_H\}$. For the one-period economy, when $\xi_i=x_i$, the payoffs to the government and household are given by the values of $u(x_i,x_i,y_j)$ entered in the following table:

| | $x_M$ | $x_H$ |
| --- | --- | --- |
| $y_M$ | $10^*$ | 20 |
| $y_H$ | 4 | $15^*$ |

*Denotes $(x,y)\in C$.*

The values of $u(\xi_k,x_i,y_j)$ not reported in the table are such that the competitive equilibria are the outcome pairs denoted by an asterisk (*).

**a.**　Find the Nash equilibrium (in pure strategies) and Ramsey outcome for the one-period economy.

**b.**　Suppose that this economy is repeated twice. Is it possible to support the Ramsey outcome in the first period by reverting to the Nash outcome in the second period in case of a deviation?

**c.**　Suppose that this economy is repeated three times. Is it possible to support the Ramsey outcome in the first period? In the second period?

Consider the following expanded version of the preceding economy. $Y=\{y_L,y_M,y_H\}$, $X=\{x_L,x_M,x_H\}$. When $\xi_i=x_i$, the payoffs are given by $u(x_i,x_i,y_j)$ entered here:

| | $x_L$ | $x_M$ | $x_H$ |
| --- | --- | --- | --- |
| $y_L$ | $3^*$ | 7 | 9 |
| $y_M$ | 1 | $10^*$ | 20 |
| $y_H$ | 0 | 4 | $15^*$ |

*Denotes $(x,y)\in C$.*

**d.**　What are Nash equilibria in this one-period economy?

**e.**　Suppose that this economy is repeated twice. Find a subgame perfect equilibrium that supports the Ramsey outcome in the first period. For what values of $\delta$ will this equilibrium work?

**f.**　Suppose that this economy is repeated three times. Find an SPE that supports the Ramsey outcome in the first two periods (assume $\delta=0.8$). Is it unique?

#### *Exercise 24.2*

Consider a version of the setting studied by Stokey (1989). Let $(\xi,x,y)$ be the choice variables available to a representative agent, the market as a whole, and a benevolent government, respectively. In a rational expectations or competitive equilibrium, $\xi=x=h(y)$, where $h(\cdot)$ is the "equilibrium response" correspondence that gives competitive equilibrium values of $x$ as a function of $y$; that is, $[h(y),y]$ is a competitive equilibrium. Let $C$ be the set of competitive equilibria.

Consider the following special case. Let $X=\{x_L,x_H\}$ and $Y=\{y_L,y_H\}$. For the one-period economy, when $\xi_i=x_i$, the payoffs to the government are given by the values of $u(x_i,x_i,y_j)$ entered in the following table:

| | $x_L$ | $x_H$ |
| --- | --- | --- |
| $y_L$ | $0^*$ | 20 |
| $y_H$ | 1 | $10^*$ |

*Denotes $(x,y)\in C$.*

The values of $u(\xi_k,x_i,y_j)$ not reported in the table are such that the competitive equilibria are the outcome pairs denoted by an asterisk (*).

**a.**　Define a Ramsey plan and a Ramsey outcome for the one-period economy. Find the Ramsey outcome.

**b.**　Define a Nash equilibrium (in pure strategies) for the one-period economy.

**c.**　Show that there exists no Nash equilibrium (in pure strategies) for the one-period economy.

**d.**　Consider the infinitely repeated version of this economy, starting with $t=1$ and continuing forever. Define a subgame perfect equilibrium.

**e.**　Find the value to the government associated with the worst subgame perfect equilibrium.

**f.**　Assume that the discount factor is $\delta=.8913=(1/10)^{1/20}=.1^{.05}$. Determine whether infinite repetition of the Ramsey outcome is sustainable as an SPE. If it is, display the associated subgame perfect equilibrium.

**g.**　Find the value to the government associated with the best SPE.

**h.**　Find the outcome path associated with the worst SPE.

**i.**　Find the one-period continuation value $v_1$ and the outcome path associated with the one-period continuation strategy $\sigma^1$ that induces adherence to the worst subgame perfect equilibrium.

**j.**　Find the one-period continuation value $v_2$ and the outcome path associated with the one-period continuation strategy $\sigma^2$ that induces adherence to the first-period outcome of the $\sigma^1$ that you found in part i.

**k.**　Proceeding recursively, define $v_j$ and $\sigma^j$, respectively, as the one-period continuation value and the continuation strategy that induces adherence to the first-period outcome of $\sigma^{j-1}$, where $(v_1,\sigma^1)$ were defined in part i. Find $v_j$ for $j=1,2,\cdots$, and find the associated outcome paths.

**l.**　Find the lowest value for the discount factor for which repetition of the Ramsey outcome is an SPE.

#### *Exercise 24.3* **Finding worst and best SPEs**

Consider the following model of Kydland and Prescott (1977). A government chooses the inflation rate $y$ from a closed interval $[0,10]$. There is a family of Phillips curves indexed by the public's expectation of inflation $x$:

$$(1)\qquad U=U^*-\theta(y-x)$$

where $U$ is the unemployment rate, $y$ is the inflation rate set by the government, and $U^*>0$ is the natural rate of unemployment and $\theta>0$ is the slope of the Phillips curve, and where $x$ is the average of private agents' setting of a forecast of $y$, called $\xi$. Private agents' only decision in this model is to forecast inflation. They choose their forecast $\xi$ to maximize

$$(2)\qquad -.5(y-\xi)^2.$$

Thus, if they know $y$, private agents set $\xi=y$. All agents choose the same $\xi$, so that $x=\xi$ in a rational expectations equilibrium. The government has one-period return function

$$(3)\qquad r(x,y)=-.5(U^2+y^2)=-.5[(U^*-\theta(y-x))^2+y^2].$$

Define a competitive equilibrium as a 3-tuple $U,x,y$ such that given $y$, private agents solve their forecasting problem and (1) is satisfied.

**a.**　Verify that in a competitive equilibrium, $x=y$ and $U=U^*$.

**b.**　Define the government best response function in the one-period economy. Compute it.

**c.**　Define a Nash equilibrium (in the spirit of Stokey (1989) or the text of this chapter). Compute one.

**d.**　Define the Ramsey problem for the one-period economy. Define the Ramsey outcome. Compute it.

**e.**　Verify that the Ramsey outcome is better than the Nash outcome.

Now consider the repeated economy where the government cares about

$$(4)\qquad (1-\delta)\sum_{t=1}^{\infty}\delta^{t-1}r(x_t,y_t),$$

where $\delta\in(0,1)$.

**f.**　Define a subgame perfect equilibrium.

**g.**　Define a recursive subgame perfect equilibrium.

**h.**　Find a recursive subgame perfect equilibrium that sustains infinite repetition of the one-period Nash equilibrium outcome.

**i.**　For $\delta=.95$, $U^*=5$, $\theta=1$, find the value of (4) associated with the worst subgame perfect equilibrium. Carefully and completely show your method for computing the worst subgame perfect equilibrium value. Also, compute the values associated with the repeated Ramsey outcome, the Nash equilibrium, and Abreu's simple stick-and-carrot strategy.

**j.**　Compute a recursive subgame perfect equilibrium that attains the worst subgame perfect equilibrium value (4) for the parameter values in part i.

**k.**　For $U^*=5$, $\theta=1$, find the cutoff value $\delta_c$ of the discount factor $\delta$ below which the Ramsey value $v^R$ cannot be sustained by reverting to repetition of $v^N$ as a consequence of deviation from the Ramsey $y$.

**l.**　For the same parameter values as in part k, find another cut off value $\tilde{\delta}_c$ for $\delta$ below which Ramsey cannot be sustained by reverting after a deviation to an equilibrium attaining the worst subgame perfect equilibrium value. Compute the worst subgame perfect equilibrium value for $\tilde{\delta}_c$.

**m.**　For $\delta=.08$, compute values associated with the best and worst subgame perfect equilibrium strategies.
