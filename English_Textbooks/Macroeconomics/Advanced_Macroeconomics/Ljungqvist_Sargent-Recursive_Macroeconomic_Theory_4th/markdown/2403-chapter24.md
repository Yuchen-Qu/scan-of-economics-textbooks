---
title: "Chapter 24 Credible Government Policies: I"
book: "Ljungqvist & Sargent, Recursive Macroeconomic Theory, 4th edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1078–1088"
printed_pages: "1039–1049"
transcribed: true
---

### 24.10. Self-enforcing SPE

A subgame perfect equilibrium with a *worst* value $v\in V$ has the remarkable property that it is "self-enforcing." We use the following definition:

**Definition 10:** A subgame perfect equilibrium $\sigma$ with first-period outcome $(\tilde{x},\tilde{y})\in C$ is said to be *self-enforcing* if

$$\sigma|_{(x,y)}=\sigma \quad \text{if }(x,y)\neq(\tilde{x},\tilde{y}). \tag{24.10.1}$$

A strategy profile satisfying equation (24.10.1) is called self-enforcing because after a one-shot deviation the consequence is simply to restart the equilibrium.

Recall our earlier characterization of a competitive equilibrium as a pair $(h(y),y)$, where $x=h(y)$ is the mapping from the government's action $y$ to the private sector's equilibrium response. The value $\underline{v}$ associated with the worst subgame perfect equilibrium $\sigma$ satisfies

$$\underline{v}=\min_{y,v}\{(1-\delta)r(h(y),y)+\delta v\}=(1-\delta)r(h(\tilde{y}),\tilde{y})+\delta\tilde{v}, \tag{24.10.2}$$

where the minimization is subject to $y\in Y$, $v\in V$, and the incentive constraint

$$(1-\delta)r(h(y),y)+\delta v\geq(1-\delta)r(h(y),\eta)+\delta\underline{v} \quad \text{for all }\eta\in Y. \tag{24.10.3}$$

Let $\tilde{v}$ be a continuation value that attains the right side of equation (24.10.2), and let $\sigma_{\tilde{v}}$ be a subgame perfect equilibrium that supports continuation value $\tilde{v}$. Let $(\tilde{x},\tilde{y})$ be the first-period outcome that attains the right side of equation (24.10.2). Thus, $\underline{v}=(1-\delta)r(\tilde{x},\tilde{y})+\delta\tilde{v}$. Since $\underline{v}$ is both the continuation value when first-period outcome $(x,y)\neq(\tilde{x},\tilde{y})$ *and* the value associated with subgame perfect equilibrium $\sigma$, it follows that

$$\sigma_1=(\tilde{x},\tilde{y})$$

$$\sigma|_{(x,y)}=\begin{cases}\sigma_{\tilde{v}}&\text{if }(x,y)=(\tilde{x},\tilde{y})\\ \sigma&\text{if }(x,y)\neq(\tilde{x},\tilde{y})\end{cases} \tag{24.10.4}$$

Because of the double role played by $\underline{v}$, i.e., $\underline{v}$ is both the value of equilibrium $\sigma$ and the "punishment" continuation value of the right side of the incentive constraint (24.10.3), an equilibrium strategy $\sigma$ that supports $\underline{v}$ is self-enforcing.[13]

> **[Note 13]**　As we show below, the structure of the programming problem, with the double role played by $\underline{v}$, makes it possible to compute the worst value directly.

### 24.10.1. The quest for something worse than repetition of Nash outcome

The preceding argument thus establishes

**Proposition 2:** A subgame perfect equilibrium $\sigma$ associated with $\underline{v}=\min\{v:v\in V\}$ is self-enforcing.

Notice that the first subgame perfect equilibrium that we computed, whose outcome was infinite repetition of the one-period Nash equilibrium, is a self-enforcing equilibrium. However, in general, the infinite repetition of the one-period Nash equilibrium is not the *worst* subgame perfect equilibrium. This fact opens the possibility that even when reversion to Nash after a deviation is *not* able to support repetition of Ramsey as an SPE, we might still support repetition of the Ramsey outcome by reverting to a SPE with a value worse than that associated with repetition of the Nash outcome whenever the government deviates from an expected one-period choice.

### 24.11. Recursive strategies

This section emphasizes similarities between credible government policies and the recursive contracts appearing in chapter 21. We will study situations where the household's and the government's strategies have recursive representations. This approach substantially restricts the space of strategies because most history-dependent strategies cannot be represented recursively. Nevertheless, this class of strategies excludes no equilibrium payoffs $v\in V$. We use the following definitions:

**Definition 11:** Households and the government follow *recursive strategies* if there is a 3-tuple of functions $\phi=(z^h,z^g,\mathcal{V})$ and an initial condition $v_1$ with the following structure:

$$v_1\in\mathbb{R}\text{ is given}$$

$$x_t=z^h(v_t)$$

$$y_t=z^g(v_t) \tag{24.11.1}$$

$$v_{t+1}=\mathcal{V}(v_t,x_t,y_t),$$

where $v_t$ is a state variable designed to summarize the history of outcomes before $t$.

This recursive form of strategies operates much like an autoregression to let time $t$ actions $(x_t,y_t)$ depend on the history $\{y_s,x_s\}_{s=1}^{t-1}$, as mediated through the state variable $v_t$. Representation (24.11.1) induces history-dependent government policies, and thereby allows for reputation. We shall soon see that beyond its role in keeping track of histories, $v_t$ also summarizes the future.[14]

A strategy $(\phi,v)$ recursively generates an outcome path expressed as $(\tilde{x},\tilde{y})=(\tilde{x},\tilde{y})(\phi,v)$. By substituting the outcome path into equation (24.5.3), we find that $(\phi,v)$ induces a value for the government, which we write as

$$V^g[(\tilde{x},\tilde{y})(\phi,v)]=(1-\delta)r[z^h(v),z^g(v)]$$

$$+\delta V^g\big((\tilde{x},\tilde{y})\{\phi,\mathcal{V}[v,z^h(v),z^g(v)]\}\big). \tag{24.11.2}$$

So far, we have not interpreted the state variable $v$, except as a particular measure of the history of outcomes. The theory of credible policy ties past and future together by making the state variable $v$ a promised value, an outcome to be expressed

$$v=V^g[(\tilde{x},\tilde{y})(\phi,v)]. \tag{24.11.3}$$

Equations (24.11.1), (24.11.2), and (24.11.3) assert a dual role for $v$. In equation (24.11.1), $v$ accounts for past outcomes. In equations (24.11.2) and (24.11.3), $v$ looks forward. The state $v_t$ is a discounted future value with which the government enters time $t$ based on past outcomes. Depending on the outcome $(x,y)$ and the entering promised value $v$, $\mathcal{V}$ updates the promised value with which the government leaves the period. In section 24.15, we shall struggle with which of two valid interpretations of the government's strategy should be emphasized: something chosen by the government, or a description of a system of public expectations to which the government conforms.

> **[Note 14]**　By iterating equations (24.11.1), we can construct a pair of sequences of functions indexed by $t\geq 1$ $\{Z_t^h(I_t),Z_t^g(I_t)\}$, mapping histories that are augmented by initial conditions $I_t=(\{x_s,y_s\}_{s=1}^{t-1},v_1)$ into time $t$ actions $(x_t,y_t)\in X\times Y$. Strategies for the repeated economy are a pair of sequences of such functions without the restriction that they have a recursive representation.

Evidently, we have the following:

**Definition 12:** Let $V$ be the set of SPE values. A recursive strategy $(\phi,v)$ in equation (24.11.1) is a *subgame perfect equilibrium* (SPE) if and only if $v\in V$ and

(1) The outcome $x=z^h(v)$ is a competitive equilibrium, given that $y=z^g(v)$.

(2) For each $\eta\in Y$, $\mathcal{V}(v,z^h(v),\eta)\in V$.

(3) For each $\eta\in Y$,

$$v=(1-\delta)r[z^h(v),z^g(v)]+\delta\mathcal{V}[v,z^h(v),z^g(v)]$$

$$\geq(1-\delta)r[z^h(v),\eta]+\delta\mathcal{V}[v,z^h(v),\eta]. \tag{24.11.4}$$

Condition (1) asserts that the first-period outcome pair $(x,y)$ is a competitive equilibrium. Each member of the private sector forms an expectation about the government's action according to $y_t=z^g(v_t)$, and the "market" responds with a competitive equilibrium $x_t$,

$$x_t=h(y_t)=h[z^g(v_t)]\equiv z^h(v_t). \tag{24.11.5}$$

This construction builds in rational expectations, because the private sector knows both the state variable $v_t$ and the government's decision rule $z^g$.

Besides the first-period outcome $(x,y)$, conditions (2) and (3) associate with a subgame perfect equilibrium three additional objects: a promised value $v$, a continuation value $v'=\mathcal{V}[v,z^h(v),z^g(v)]$ if the required first-period outcome is observed, and another continuation value $\tilde{v}(\eta)=\mathcal{V}[v,z^h(v),\eta]$ if the required first-period outcome is not observed but rather some pair $(x,\eta)$. All of the continuation values must themselves be attained as subgame perfect equilibria. In terms of these objects, condition (3) is an incentive constraint inspiring the government to adhere to the equilibrium

$$v=(1-\delta)r(x,y)+\delta v'$$

$$\geq(1-\delta)r(x,\eta)+\delta\tilde{v}(\eta), \quad \forall\eta\in Y.$$

This formula states that the government receives more if it adheres to an action called for by its strategy than if it departs. To ensure that these values constitute "credible expectations," part (2) of Definition 12 requires that the continuation values be values for subgame perfect equilibria. The definition is circular because members of the same class of objects, namely, equilibrium values $v$, occur on each side of expression (24.11.4). Circularity comes with recursivity.

One implication of the work of APS (1986, 1990) is that recursive equilibria of form (24.11.1) can attain *all* subgame perfect equilibrium values. As we have seen, APS's innovation was to shift the focus away from the set of equilibrium strategies and toward the set of values $V$ attainable with subgame perfect equilibrium strategies.

### 24.12. Examples of SPE with recursive strategies

Our two earlier examples of subgame perfect equilibria were already of a recursive nature. But to highlight this property, we recast those SPE in the present notation for recursive strategies. Equilibria are constructed by using a guess-and-verify technique. First, guess $(v_1,z^h,z^g,\mathcal{V})$ in equations (24.11.1), then verify parts (1), (2), and (3) of Definition 12.

The examples parallel the historical development of the theory. (1) The first example is infinite repetition of a one-period Nash outcome, which was Kydland and Prescott's (1977) time-consistent equilibrium. (2) Barro and Gordon (1983a, 1983b) and Stokey (1989) used the value from infinite repetition of the Nash outcome as a continuation value to deter deviation from the Ramsey outcome. For sufficiently high discount factors, the continuation value associated with repetition of the Nash outcome can deter the government from deviating from infinite repetition of the Ramsey outcome. This is not possible for low discount factors. (3) Abreu (1988) and Stokey (1991) showed that Abreu's "stick-and-carrot" strategy induces more severe consequences than repetition of the Nash outcome.

#### 24.12.1. Infinite repetition of Nash outcome

It is easy to construct an equilibrium whose outcome path forever repeats the one-period Nash outcome. Let $v^N=r(x^N,y^N)$. The proposed equilibrium is

$$v_1=v^N,$$

$$z^h(v)=x^N\ \forall v,$$

$$z^g(v)=y^N\ \forall v,\text{ and}$$

$$\mathcal{V}(v,x,y)=v^N,\ \forall(v,x,y).$$

Here $v^N$ plays the roles of all *three* values in condition (3) of Definition 12. Conditions (1) and (2) are satisfied by construction, and condition (3) collapses to

$$r(x^N,y^N)\geq r[x^N,H(x^N)],$$

which is satisfied at equality by the definition of a best response function.

#### 24.12.2. Infinite repetition of a better-than-Nash outcome

Let $v^b$ be a value associated with outcome $(x^b,y^b)$ such that $v^b=r(x^b,y^b)>v^N$, and assume that $(x^b,y^b)$ constitutes a competitive equilibrium. Suppose further that

$$r[x^b,H(x^b)]-r(x^b,y^b)\leq\frac{\delta}{1-\delta}(v^b-v^N). \tag{24.12.1}$$

The left side is the one-period return to the government from deviating from $y^b$; it is the gain from deviating. The right side is the difference in present values associated with conforming to the plan versus reverting forever to the Nash equilibrium; it is the cost of deviating. When the inequality is satisfied, the equilibrium presents the government with an incentive not to deviate from $y^b$. Then an SPE is

$$v_1=v^b$$

$$z^h(v)=\begin{cases}x^b&\text{if }v=v^b;\\ x^N&\text{otherwise;}\end{cases}$$

$$z^g(v)=\begin{cases}y^b&\text{if }v=v^b;\\ y^N&\text{otherwise;}\end{cases}$$

$$\mathcal{V}(v,x,y)=\begin{cases}v^b&\text{if }(v,x,y)=(v^b,x^b,y^b);\\ v^N&\text{otherwise.}\end{cases}$$

This strategy specifies outcome $(x^b,y^b)$ and continuation value $v^b$ as long as $v^b$ is the value promised at the beginning of the period. Any deviation from $y^b$ generates continuation value $v^N$. Inequality (24.12.1) validates condition (3) of Definition 12.

Barro and Gordon (1983a) considered a version of this equilibrium in which inequality (24.12.1) is satisfied with $(v^b,x^b,y^b)=(v^R,x^R,y^R)$. In this case, anticipated reversion to Nash supports the Ramsey outcome forever. When inequality (24.12.1) is *not* satisfied for $(v^b,x^b,y^b)=(v^R,x^R,y^R)$, we can solve for the best SPE value $v^b$, with associated actions $(x^b,y^b)$, supportable by infinite reversion to Nash from

$$v^b=r(x^b,y^b)=(1-\delta)r[x^b,H(x^b)]+\delta v^N>v^N. \tag{24.12.2}$$

The payoff from following the strategy equals that from deviating and reverting to Nash. Any value lower than this can be supported, but none higher.

When $v^b<v^R$, Abreu (1988) searched for a way to support something better than $v^b$. First, one must construct an equilibrium that yields a value *worse* than permanent repetition of the Nash outcome. The expectation of reverting to this equilibrium supports something better than $v^b$ in equation (24.12.2).

Somehow the government must be induced temporarily to take an action $y^\#$ that yields a worse period-by-period return than the Nash outcome, meaning that the government in general would be tempted to deviate. An equilibrium system of expectations has to be constructed that makes the government expect to do better in the future only by conforming to expectations that it temporarily adheres to the bad policy $y^\#$.

#### 24.12.3. Something worse: a stick-and-carrot strategy

To get something worse than repetition of the one-period Nash outcome, Abreu (1988) proposed a "stick-and-carrot punishment." The "stick" part is an outcome $(x^\#,y^\#)\in C$, which relative to $(x^N,y^N)$ is a bad competitive equilibrium from the government's viewpoint. The "carrot" part is the Ramsey outcome $(x^R,y^R)$, which the government attains forever after it has accepted the stick in the first period of its punishment.

We want a continuation value $v^*$ for deviating to support the first-period outcome $(x^\#,y^\#)\in C$ and attain the value[15]

$$\tilde{v}=(1-\delta)r(x^\#,y^\#)+\delta v^R\geq(1-\delta)r[x^\#,H(x^\#)]+\delta v^*. \tag{24.12.3}$$

Abreu proposed to set $v^*=\tilde{v}$ so that the continuation value from deviating from the first-period action equals the original value. If the stick part is severe enough, the associated strategy attains a value worse than infinite repetition of Nash. The strategy induces the government to accept the temporarily bad outcome by promising a high continuation value.

An SPE featuring stick-and-carrot punishments that attains $\tilde{v}$ is

$$v_1=\tilde{v}$$

$$z^h(v)=\begin{cases}x^R&\text{if }v=v^R;\\ x^\#&\text{otherwise;}\end{cases}$$

$$z^g(v)=\begin{cases}y^R&\text{if }v=v^R;\\ y^\#&\text{otherwise;}\end{cases} \tag{24.12.4}$$

$$\mathcal{V}(v,x,y)=\begin{cases}v^R&\text{if }(x,y)=[z^h(v),z^g(v)];\\ \tilde{v}&\text{otherwise.}\end{cases}$$

When the government deviates from the bad prescribed first-period action $y^\#$, the consequence is to restart the equilibrium. This means that the equilibrium is self-enforcing.

> **[Note 15]**　This is a "one-period stick." The worst SPE can require more than one period of a worse-than-one-period Nash outcome.

### 24.13. Best and worst SPE values

The value associated with Abreu's stick-and-carrot strategy might still not be bad enough to deter the government from deviating from repetition of the Ramsey outcome. We are therefore interested in finding the worst SPE value. We now display a pair of simple programming problems to find the best and worst SPE values. APS (1990) showed how to find the entire set of equilibrium values $V$. In the current setting, their ideas imply the following:

1. The set of equilibrium values $V$ attainable by the government is a compact subset $[\underline{v},\bar{v}]$ of $[\min_{(x,y)\in C}r(x,y),r(x^R,y^R)]$.

2. The worst equilibrium value $\underline{v}$ can be computed from a simple programming problem.

3. Given the worst equilibrium value $\underline{v}$, the best equilibrium value $\bar{v}$ can be computed from a programming problem.

4. Given a $v\in[\underline{v},\bar{v}]$, it is easy to construct an equilibrium that attains it.

Recall from Proposition 2 that the worst equilibrium is self-enforcing, and here we repeat versions of equations (24.10.2) and (24.10.3),

$$\underline{v}=\min_{y\in Y,v_1\in V}\{(1-\delta)r[h(y),y]+\delta v_1\} \tag{24.13.1}$$

where the minimization is subject to the incentive constraint

$$(1-\delta)r[h(y),y]+\delta v_1\geq(1-\delta)r\{h(y),H[h(y)]\}+\delta\underline{v}. \tag{24.13.2}$$

In expression (24.13.2), we use the worst SPE as the continuation value in the event of a deviation. The minimum will be attained when the constraint is binding, which implies that $\underline{v}=r\{h(y),H[h(y)]\}$ for some government action $y$.[16] Thus, the problem of finding the worst SPE reduces to solving

$$\underline{v}=\min_{y\in Y}r\{h(y),H[h(y)]\},$$

then computing $v_1$ from $(1-\delta)r[h(\underline{y}),\underline{y}]+\delta v_1=\underline{v}$, where $\underline{y}=\arg\min r\{h(y),H[h(y)]\}$, and finally checking that $v_1$ is itself a value associated with an SPE. To check this condition, we need to know $\bar{v}$.

> **[Note 16]**　An equivalent way to express $\underline{v}$ is $\underline{v}=\min_{y\in Y}\max_{\eta\in Y}r(h(y),\eta)$.

The computation of $\bar{v}$ utilizes the fact that the best SPE is self-rewarding; that is, the best SPE has continuation value $\bar{v}$ when the government follows the prescribed equilibrium strategy. Thus, after we have computed a candidate for the worst SPE value $\underline{v}$, we can compute a candidate for the *best* value $\bar{v}$ by solving the programming problem

$$\bar{v}=\max_{y\in Y}r[h(y),y]$$

subject to

$$r[h(y),y]\geq(1-\delta)r\{h(y),H[h(y)]\}+\delta\underline{v}.$$

Here we are using the fact that $\bar{v}$ is the maximum continuation value available to reward adherence to the policy, so that $\bar{v}=(1-\delta)r[h(y),y]+\delta\bar{v}$. Let $y^b$ be the maximizing value of $y$. Once we have computed $\bar{v}$, we can check that the continuation value $v_1$ for supporting the worst value is within our candidate set $[\underline{v},\bar{v}]$. If it is, we have succeeded in constructing $V$.

#### 24.13.1. When $v_1$ is outside the candidate set

If our candidate $v_1$ is not within our candidate set $[\underline{v},\bar{v}]$, we have to seek a smaller set. We could find this set by pursuing the following line of reasoning. We know that

$$\underline{v}=r\{h(\underline{y}),H[h(\underline{y})]\} \tag{24.13.3}$$

for *some* $\underline{y}$, and that for $\underline{y}$ the continuation value $v_1$ satisfies

$$(1-\delta)r[h(\underline{y}),\underline{y}]+\delta v_1=(1-\delta)r\{h(\underline{y}),H[h(\underline{y})]\}+\delta\underline{v}.$$

Solving this equation for $v_1$ gives

$$v_1=\frac{1-\delta}{\delta}\Big(r\{h(\underline{y}),H[h(\underline{y})]\}-r[h(\underline{y}),\underline{y}]\Big)+r\{h(\underline{y}),H[h(\underline{y})]\} \tag{24.13.4}$$

The term in large parentheses on the right measures the one-period temptation to deviate from $\underline{y}$. It is multiplied by $\frac{1-\delta}{\delta}$, which approaches $+\infty$ as $\delta\searrow 0$. Therefore, as $\delta\searrow 0$, it is necessary that the term in braces approach 0, which means that the required $\underline{y}$ must approach $y^N$.

For discount factors that are so small that $v_1$ is outside the region of values proposed in the previous subsection because the implied $v_1$ exceeds the candidate $\bar{v}$, we can proceed in the spirit of Abreu's stick-and-carrot policy, but instead of using $v^R$ as the continuation value to reward adherence (because that is too much to hope for here), we can simply reward adherence to the worst with $\bar{v}$, which we must solve for. Using $\bar{v}=v_1$ as the continuation value for adherence to the worst leads to the following four equations to be solved for $\bar{v},\underline{v},\bar{y},\underline{y}$:

$$\underline{v}=r\{h(\underline{y}),H[h(\underline{y})]\} \tag{24.13.5}$$

$$\bar{v}=\frac{1-\delta}{\delta}\Big(r\{h(\underline{y}),H[h(\underline{y})]\}-r[h(\underline{y}),\underline{y}]\Big)$$

$$+r\{h(\underline{y}),H[h(\underline{y})]\} \tag{24.13.6}$$

$$\bar{v}=r[h(\bar{y}),\bar{y}] \tag{24.13.7}$$

$$\bar{v}=(1-\delta)r\{h(\bar{y}),H[h(\bar{y})]\}+\delta\underline{v}. \tag{24.13.8}$$

In exercise 24.3, we ask the reader to solve these equations for a particular example.
