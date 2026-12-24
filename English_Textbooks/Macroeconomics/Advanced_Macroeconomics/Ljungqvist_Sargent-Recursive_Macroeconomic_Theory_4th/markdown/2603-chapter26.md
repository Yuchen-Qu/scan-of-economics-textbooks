---
title: "Chapter 26 Two Topics in International Trade"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1143–1153"
printed_pages: "1104–1114"
transcribed: "2026-12-24"
---

Then we have the following:

PROPOSITION 2: There is a critical value $\beta_c$ such that for $\beta>\beta_c$, the interval $[v_L^*,v_L^{**}]$ is nonempty. For $v_L\in[v_L^*,v_L^{**}]$, a pair $(v_L,v_S)$ on the unconstrained utility possibility frontier (26.3.24) can be attained by a time-invariant policy $(0,e_S)$ with transfer $e_S>0$ from $S$ to $L$. The policy is supported by a trigger strategy profile that reverts forever to $(t_L,0)$ if expectations are ever disappointed.

#### 26.3.8. Gradualism: time-varying trade policies

From now on, we assume that $\beta>\beta_c$, so that $[v_L^*,v_L^{**}]$ is nonempty. We make this assumption because we want to study settings in which the two countries eventually move to free trade even if they don't start there. Notice from expression (26.3.21) that

$$v_L^*=\beta^{-1}\bigl([u_L(t_L^N)+\beta v_L^N]-u_L(0)\bigr)=v_L^N+\beta^{-1}\bigl(u_L(t_L^N)-u_L(0)\bigr)>v_L^N. \tag{26.3.25}$$

Thus, even when $[v_L^*,v_L^{**}]$ is nonempty, there is an interval of continuation values $[v_L^N,v_L^*]$ that cannot be sustained by a time-invariant transfer scheme. Values $v_L>v_L^{**}$ also fail to be sustainable by a time-invariant transfer because the required $e_S$ is too high. For initial values $v_L<v_L^*$ or $v_L>v_L^{**}$, Bond and Park construct time-varying tariff and transfer schemes that sustain continuation value $v_L$. They proceed by designing a recursive contract similar to ones constructed by Thomas and Worrall (1988) and again by Kocherlakota (1996a).

Let $v_L(\sigma),v_S(\sigma)$ be the discounted present values delivered to countries $L$ and $S$ under policy $\sigma$. For a given initial promised value $v_L$ for country $L$, let $P(v_L)$ be the maximal continuation value $v_S$ for country $S$, associated with a possibly time-varying trade policy. The value function $P(v_L)$ satisfies the functional equation

$$P(v_L)=\sup_{t_L,e_S,y}\bigl\{u_S(t_L)-e_S+\beta P(y)\bigr\}, \tag{26.3.26}$$

where the maximization is subject to $t_L\ge 0$, $e_S\ge 0$ and

$$u_L(t_L)+e_S+\beta y\ge v_L, \tag{26.3.27a}$$

$$u_L(t_L)+e_S+\beta y\ge u_L(t_L^N)+e_S+\beta v_L^N, \tag{26.3.27b}$$

$$u_S(t_L)-e_S+\beta P(y)\ge u_S(t_L)+\beta v_S^N. \tag{26.3.27c}$$

Here, $y$ is the continuation value for $L$, meaning next period's value of $v_L$. Constraint (26.3.27a) is the promise-keeping constraint, while (26.3.27b) and (26.3.27c) are the participation constraints for countries $L$ and $S$, respectively. The constraint set is convex and the objective is concave, so $P(v_L)$ is concave (though not strictly concave, an important qualification, as we shall see).

As with our study of Thomas and Worrall's and Kocherlakota's model, we place nonnegative multipliers $\theta$ on (26.3.27a) and $\mu_L,\mu_S$ on (26.3.27b) and (26.3.27c), respectively, form a Lagrangian, and obtain the following first-order necessary conditions for a saddlepoint:

$$t_L:\ u_S'(t_L)+(\theta+\mu_L)u_L'(t_L)\le 0,\ =0\text{ if }t_L>0, \tag{26.3.28a}$$

$$y:\ P'(y)(1+\mu_S)+(\theta+\mu_L)=0, \tag{26.3.28b}$$

$$e_S:\ -1+\theta-\mu_S\le 0,\ =0\text{ if }e_S>0. \tag{26.3.28c}$$

We analyze the consequences of these first-order conditions for the optimal contract in three regions delineated by the continuation values $v_L^*,v_L^{**}$.

We break our analysis into two parts. We begin by displaying particular policies that attain initial values on the constrained Pareto frontier. Later, we show that there can be many additional policies that attain the same values, which as we shall see is a consequence of a flat interval in the constrained Pareto frontier.

#### 26.3.9. Baseline policies

**Region I:** $v_L\in[v_L^*,v_L^{**}]$ (neither PC binds)

When the initial value is in this interval, the continuation value stays in this interval. From the envelope property, $P'(v_L)=-\theta$. If $v_L\in[v_L^*,v_L^{**}]$, neither participation constraint binds, and we have $\mu_S=\mu_L=0$. Then (26.3.28b) implies

$$P'(y)=P'(v_L).$$

This can be satisfied by setting $y=v_L$. Then $y=v_L$ and the always binding promise-keeping constraint in (26.3.27a) imply that

$$v_L=y=\frac{u_L(t_L)+e_S}{1-\beta}\ge v_L^*>v_L^N\equiv\frac{u_L(t_L^N)}{1-\beta}, \tag{26.3.29}$$

where the weak inequality states that $v_L$ trivially satisfies the lower bound of region I, which in turn is strictly greater than the Nash value $v_L^N$ according to expression (26.3.25). Because $u_L(t)$ is maximized at $t_L^N$, the strict inequality in expression (26.3.29) holds only if $e_S>0$. Then inequality (26.3.28c) and $e_S>0$ imply that $\theta=1$. Rewrite (26.3.28a) as

$$u_W'(t_L)\le 0,\ =0\text{ if }t_L>0.$$

By Proposition 1, this implies that $t_L=0$. We can solve for $e_S$ from

$$v_L=\frac{u_L(0)+e_S}{1-\beta}, \tag{26.3.30}$$

and then obtain $P(v_L)$ from $\frac{u_S(0)-e_S}{1-\beta}$.

Before turning to region II with $v_L>v_L^{**}$, we shall first establish that there indeed exist such high continuation values for the large country which cannot be sustained by a time-invariant transfer scheme. This is done by showing that $P(v_L^{**})>v_S^N$. That is, there is scope for further increasing the continuation value of the large country beyond $v_L^{**}$ before the associated continuation value of the small country is reduced to $v_S^N$. The argument goes as follows:

$$P(v_L^{**})=\frac{u_W(0)}{1-\beta}-v_L^{**}=\frac{u_L(0)+u_S(0)}{1-\beta}-\frac{u_L(0)+\beta(u_S(0)-u_S(t_L^N))}{1-\beta}=u_S(0)+\beta\frac{u_S(t_L^N)}{1-\beta}>u_S(t_L^N)+\beta\frac{u_S(t_L^N)}{1-\beta}\equiv v_S^N, \tag{26.3.31}$$

where the first equality uses the fact that the continuation value $v_L^{**}$ lies on the unconstrained Pareto frontier whose slope is $-1$ and the second equality invokes expression (26.3.22). It then follows that $P(v_L^{**})>v_S^N$.

**Region II:** $v_L>v_L^{**}$ ($PC_S$ binds)

We shall verify that in region II, there is a solution to the first-period first order necessary conditions with $\mu_S>0$ and $e_S>0$. When $v_L>v_L^{**}$, $\mu_S\ge 0$ and $\mu_L=0$. When $\mu_S>0$, inequality (26.3.28c) and $e_S>0$ imply

$$\theta=1+\mu_S>1. \tag{26.3.32}$$

Express (26.3.28a) as

$$u_W'(t_L)+(\theta-1)u_L'(t_L)\le 0,\ =0\text{ if }t_L>0. \tag{26.3.33}$$

Because $u_W'(0)=0$ and $u_L'(0)>0$, this inequality can be satisfied only if $t_L>0$. Equation (26.3.28b) implies that

$$P'(y)=-(1+\mu_S)^{-1}\theta=-1,$$

where the second inequality invokes (26.3.32). Therefore, $y\in[v_L^*,v_L^{**}]$, the region of the Pareto frontier whose slope is $-1$ and in which neither participation constraint binds. We can solve for the required transfer from $t=1$ onward from the following version of (26.3.30):

$$y=\frac{u_L(0)+e_S'}{1-\beta}, \tag{26.3.34}$$

where $e_S'$ denotes the value of $e_S$ for $t\ge 1$, because once we move into region I, we stay there, having a time invariant $e_S'>0$ with $t_L'=0$, as our analysis of region I indicated. We can solve for $t_L,e_S$ for period zero as follows. For a given $\theta>1$, solve the following equations for $y,P(y),t_L,e_S,P(v_L)$:

$$u_S'(t_L)+\theta u_L'(t_L)=0, \tag{26.3.35a}$$

$$v_L=u_L(t_L)+e_S+\beta y, \tag{26.3.35b}$$

$$-e_S+\beta P(y)=\beta v_S^N, \tag{26.3.35c}$$

$$P(v_L)=u_S(t_L)-e_S+\beta P(y), \tag{26.3.35d}$$

$$y+P(y)=\frac{u_W(0)}{1-\beta}. \tag{26.3.35e}$$

To find the maximized value $P(v_L)$, we must search over solutions of (26.3.35) for the $\theta>1$ that corresponds to the specified initial continuation value $v_L$, (i.e., we are performing the minimization over $\mu_S$ entailed in finding the saddlepoint of the Lagrangian).

Using expression (26.3.35c), we can show that the transfer $e_S$ in period zero is also strictly positive,

$$e_S=\beta[P(y)-v_S^N]\ge\beta[P(v_L^{**})-v_S^N]>0,$$

where we have used the fact that $y\le v_L^{**}$ and invoked the finding in expression (26.3.31) that $P(v_L^{**})>v_S^N$. Concerning the relative size of $e_S$ at $t=0$ compared to the transfer $e_S'$ that the small country pays in period $t=1$ and forever afterwards, we notice that $e_S'$ is also subject to a participation constraint (26.3.27c) with the very same continuation value $P(y)$ (but where $u_S(t_L')=u_S(0)$). Hence, we can express (26.3.27c) for all periods $t\ge 1$, given a time-invariant continuation value $P(y)$ determined by (26.3.35), as

$$e_S'\le\beta[P(y)-v_S^N]=e_S,$$

where the equality sign follows from (26.3.35c). We conclude that the transfer is nonincreasing over time for our solution to an initial continuation value in region II.

Thus, in region II, $t_L>0$ in period 0, followed by $t_L'=0$ thereafter. Moreover, the initial promised value to the large country $v_L>v_L^{**}$ is followed by a lower time-invariant continuation value $y\le v_L^{**}$. Subtracting (26.3.35b) from (26.3.34) gives

$$y=v_L+(u_L(0)-u_L(t_L))+(e_S'-e_S).$$

The contract sets the continuation value $y<v_L$ by making $t_L>0$ (thereby making $u_L(0)-u_L(t_L)<0$) and also possibly letting $e_S'-e_S<0$, so that transfers can fall between periods 0 and 1. In region II, country $L$ induces $S$ to accept free trade by a two-stage lowering of the tariff from the Nash level, so that $0<t_L<t_L^N$ in period 0, with $t_L'=0$ for $t\ge 1$; in return, it gets period 0 transfers of $e_S>0$ and constant transfers $e_S'>0$ thereafter.

**Region III:** $v_L\in[v_L^N,v_L^*)$ ($PC_L$ binds)

The analysis of region III is subtle.[9] It is natural to expect that $\mu_S=0,\mu_L>0$ in this region. However, assuming that $\mu_L>0$ can be shown to lead to a contradiction, implying that the pair $v_L,P(v_L)$ both is and is not on the unconstrained Pareto frontier.[10]

We can avoid the contradiction by assuming that $\mu_L=0$, so that the participation constraint for country $L$ is barely binding. We shall construct a solution to (26.3.28) and (26.3.27) with period 0 transfer $e_S>0$. Note that (26.3.28c) with $e_S>0$ implies $\theta=1$, which from the envelope property $P'(v_L)=-\theta$ implies that $(v_L,P(v_L))$ is actually on the *unconstrained* Pareto frontier, a reflection of the participation constraint for country $L$ barely binding. With $\theta=1$ and $\mu_L=0$, (26.3.28a) implies that $t_L=0$, which confirms $(v_L,P(v_L))$ being on the Pareto frontier. We can then solve the following equations for $P(v_L),e_S,y,P(y)$:

$$P(v_L)+v_L=\frac{u_W(0)}{1-\beta}, \tag{26.3.36a}$$

$$v_L=u_L(0)+e_S+\beta y, \tag{26.3.36b}$$

$$u_L(0)+e_S+\beta y=u_L(t_L^N)+e_S+\beta v_L^N, \tag{26.3.36c}$$

$$P(v_L)=u_S(0)-e_S+\beta P(y), \tag{26.3.36d}$$

$$P(y)+y=\frac{u_W(0)}{1-\beta}. \tag{26.3.36e}$$

We shall soon see that these constitute only four linearly independent equations. Equations (26.3.36a) and (26.3.36e) impose that both $(v_L,P(v_L))$ and $(y,P(y))$ lie on the unconstrained Pareto frontier. We can solve these equations recursively. First, solve for $y$ from (26.3.36c). Then solve for $P(y)$ from (26.3.36e). Next, solve for $P(v_L)$ from (26.3.36a). Get $e_S$ from (26.3.36b). Finally, equations (26.3.36a), (26.3.36b), and (26.3.36d) imply that equation (26.3.36e) holds, which establishes the reduced rank of the system of equations.

We can use (26.3.34) to compute $e_S'$, the transfer from period 1 onward. In particular, $e_S'$ satisfies $y=u_L(0)+e_S'+\beta y$. Subtracting (26.3.36b) from this equation gives

$$y-v_L=e_S'-e_S>0.$$

Thus, when $v_L<v_L^*$, country $S$ induces country $L$ immediately to reduce its tariff to zero by paying transfers that rise between period 0 and period 1 and that thereafter remain constant. That the initial tariff is zero means that we are immediately on the unconstrained Pareto frontier. It just takes time-varying transfers to put us there.

**Interpretations**

For values of $v_L$ within regions II and III, time-invariant transfers $e_S$ from country $S$ to country $L$ are not capable of sustaining immediate and enduring free trade. But patterns of time-varying transfers and tariff reductions are able to induce both countries to move permanently to free trade after a one-period transition.

![Figure 26.3.1](../images/chapter26/fig26-3-1-pareto-frontier.png)

*Figure 26.3.1: The constrained Pareto frontier $v_S=P(v_L)$ in the Bond-Park model.*

There is an asymmetry between regions II and III, revealed in Figure 26.3.1 and in our finding that $t_L=0$ in region III, so that the move to free trade is immediate. The asymmetry emerges from a difference in the quality of instruments that the unconstrained country ($L$ in region II, $S$ in region III) has to induce the constrained country eventually to accept free trade by moving those instruments over time appropriately to manipulate the continuation values of the constrained country to gain its assent. In region II, where $S$ is constrained, all that $L$ can do is manipulate the time path of $t_L$, a relatively inefficient instrument because it is a distorting tax. By lowering $t_L$ gradually, $L$ succeeds in raising the continuation values of $S$ gradually, but at the cost of imposing a distorting tax, thereby keeping $(v_L,P(v_L))$ inside the Pareto frontier. In region III, where $L$ is constrained, $S$ has at its disposal a nondistorting instrument for raising country $L$'s continuation value by increasing the transfer $e_S$ after period 0.

The basic principle at work is to make the continuation value rise for the country whose participation constraint is binding.

#### 26.3.10. Multiplicity of payoffs and continuation values

We now find more equilibrium policies that support values in our three regions. The unconstrained Pareto frontier is a straight line in the space $(v_L,v_S)$ with a slope of $-1$:

$$v_L+v_S=\frac{u_W(0)}{1-\beta}\equiv W.$$

This reflects the fact that utility is perfectly transferable between the two countries. As a result, there is a continuum of ways to pick current payoffs $\{r_i;\,i=L,S\}$ and continuation values $\{v_i';\,i=L,S\}$ that deliver the promised values $v_L$ and $v_S$ to country $L$ and $S$, respectively. For example, each country could receive a current payoff equal to the annuity value of its promised value, $r_i=(1-\beta)v_i$, and retain its promised value as a continuation value, $v_i'=v_i$. That would clearly deliver the promised value to each country,

$$r_i+\beta v_i'=(1-\beta)v_i+\beta v_i=v_i.$$

Another example would reduce the prescribed current payoff to country $S$ by $\triangle_S>0$ and increase the prescribed payoff to country $L$ by the same amount. Continuation values $(v_S',v_L')$ would then have to be set such that

$$(1-\beta)v_S-\triangle_S+\beta v_S'=v_S,$$

$$(1-\beta)v_L+\triangle_S+\beta v_L'=v_L.$$

Solving from these equations, we get

$$\triangle_S=\beta(v_S'-v_S)=-\beta(v_L'-v_L).$$

Here country $S$ is compensated for the reduction in current payoff by an equivalent increase in the discounted continuation value, while country $L$ receives corresponding changes of opposite signs.

Since the constrained Pareto frontier coincides with the unconstrained Pareto frontier in regions I and III, we would expect that the tariff games would also be characterized by multiplicities of payoffs and continuation values. We will now examine how the participation constraints shape the range of admissible equilibrium values.

**Region I (revisited):** $v_L\in[v_L^*,v_L^{**}]$

From our earlier analysis, an equilibrium in region I satisfies

$$u_L(0)+e_S+\beta y=v_L, \tag{26.3.37a}$$

$$u_L(0)+e_S+\beta y\ge u_L(t_L^N)+e_S+\beta v_L^N, \tag{26.3.37b}$$

$$u_S(0)-e_S+\beta(W-y)\ge u_S(0)+\beta v_S^N, \tag{26.3.37c}$$

where we have invoked that $P(y)=W-y$ in regions I and III. We consider only $y\in[v_L^*,v_L^{**}]$ because our earlier analysis ruled out any transitions from region I to region II.

Equation (26.3.37a) determines the transfer and continuation value needed to deliver the promised value $v_L$ to country $L$ under free trade:

$$e_S+\beta y=v_L-u_L(0).$$

The participation constraint for country $S$ requires that inequality (26.3.37c) be satisfied, which can be rewritten as

$$e_S+\beta y\le\beta(W-v_S^N). \tag{26.3.38}$$

Since we are postulating that we are in region I with no binding participation constraints, this condition is indeed satisfied. Notice that incentive compatibility on behalf of country $S$ does not impose any restrictions on the mixture of transfer and continuation value that deliver $e_S+\beta y$ to country $L$ beyond our restriction above that $y\le v_L^{**}$.

Turning to the participation constraint for country $L$, we can rearrange inequality (26.3.37b) to become

$$y\ge\beta^{-1}\bigl(u_L(t_L^N)+\beta v_L^N-u_L(0)\bigr)=\beta^{-1}\bigl(v_L^N-u_L(0)\bigr)=v_L^*.$$

Thus, there cannot be a transition from region I to region III, a result to be interpreted as follows. We showed earlier that free trade is not incentive compatible with a time-invariant transfer when the promised value of country $L$ lies in region III. In other words, an initial promised value in region III cannot by itself serve as a continuation value to support free trade. Now we are trying to attain free trade by offering country $L$ a continuation value in that very region III together with a transfer that is even larger than the time-invariant transfer considered earlier. (The transfer is larger than the earlier time-invariant transfer because the initial promised value $v_L$ is now assumed to lie in region I.) Since that continuation value in region III was not incentive compatible for country $L$ at a smaller transfer from country $S$, it will certainly not be incentive compatible now when the transfer is larger.

We conclude that there is a multiplicity of current payoffs and continuation values in region I. Specifically, admissible equilibrium continuation values are

$$y\in\bigl[v_L^*,\ \min\{\beta^{-1}(v_L-u_L(0)),v_L^{**}\}\bigr], \tag{26.3.39}$$

where the upper bound incorporates our nonnegativity constraint on transfers from country $S$ to country $L$, i.e., imposing $e_S\ge 0$ in equation (26.3.37a).

**Region II (revisited):** $v_L>v_L^{**}$

From our earlier analysis, an equilibrium in region II satisfies:

$$u_L(t_L)+e_S+\beta y=v_L, \tag{26.3.40a}$$

$$u_L(t_L)+e_S+\beta y\ge u_L(t_L^N)+e_S+\beta v_L^N, \tag{26.3.40b}$$

$$u_S(t_L)-e_S+\beta(W-y)=u_S(t_L)+\beta v_S^N, \tag{26.3.40c}$$

where $0<t_L<t_L^N$ and we have used our earlier finding that the continuation value $y$ will be in the region of the constrained Pareto frontier whose slope is $-1$, i.e., $y\in[v_L^N,v_L^{**}]$ for which $P(y)=W-y$.

Equation (26.3.40c) determines the combination of the transfer and continuation value received by country $L$:

$$e_S+\beta y=\beta(W-v_S^N).$$

Once again, this participation constraint for country $S$ does not impose any restrictions on the relative composition of the transfer versus the continuation value assigned to country $L$ (besides our restriction above that $y\le v_L^{**}$). For region II, we have already shown that the combined value of $e_S+\beta y$ is not sufficient to support free trade, and that the necessary tariff in period 0 can then be computed from equation (26.3.40a).

Finally, the participation constraint (26.3.40b) for country $L$ does impose a restriction on admissible equilibrium continuation values $y$,

$$y\ge\beta^{-1}\bigl(u_L(t_L^N)+\beta v_L^N-u_L(t_L)\bigr)=\beta^{-1}\bigl(v_L^N-u_L(t_L)\bigr).$$

Notice that this lower bound on admissible values of $y$ lies inside region III,

$$\beta^{-1}\bigl(v_L^N-u_L(t_L)\bigr)\begin{cases}>\beta^{-1}\bigl(v_L^N-u_L(t_L^N)\bigr)=v_L^N,\\<\beta^{-1}\bigl(v_L^N-u_L(0)\bigr)=v_L^*. \end{cases}$$

In contrast to our analysis of region I, a transition into region III is possible when the initial promised value belongs to region II. The reason is that the constrained efficient tariff is then strictly positive in period 0, which relaxes the participation constraint for country $L$. Hence, the range of admissible continuation values in region II becomes

$$y\in\bigl[\beta^{-1}(v_L^N-u_L(t_L)),v_L^{**}\bigr].$$

**Region III (revisited):** $v_L\in[v_L^N,v_L^*)$

The study of multiplicity of current payoffs and continuation values in region III exactly parallels our analysis of region I. The range of admissible continuation values is once again given by (26.3.39). The lower bound of $v_L^*$ is pinned down by the participation constraint (26.3.37b) for country $L$ and this implies an immediate transition out of region III into region I.

For the lowest possible promised value $v_L=v_L^N$, the range of continuation values in (26.3.39) becomes degenerate, with only one admissible value of $y=v_L^*$. From equation (26.3.37a), we can verify that the pair $(v_L,y)=(v_L^N,v_L^*)$ implies an equilibrium transfer that is zero, $e_S=0$. For any other promised value in region III, $v_L\in(v_L^N,v_L^*]$, there is a multiplicity of current payoffs and continuation values. We can then pick a continuation value $y>v_L^*$ that implies that the participation constraint for country $L$ is not binding. Without any binding participation constraints, it becomes apparent why our analysis of multiplicity in region I is also valid for region III.

> **[Note 9]**　The findings of this section reproduce ones summarized in Bond and Park's (2002) corollary to their Proposition 2.

> **[Note 10]**　Please show this in exercise 26.2.
