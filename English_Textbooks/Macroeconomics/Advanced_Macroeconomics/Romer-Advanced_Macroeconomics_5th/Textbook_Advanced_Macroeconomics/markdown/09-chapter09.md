---
title: "Chapter 9: Investment"
book: "Romer, Advanced Macroeconomics, 5th Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "439-476"
printed_pages: "420-457"
transcribed: "2026-11-30"
---

# Chapter 9　INVESTMENT

This chapter investigates the demand for investment. As described at the beginning of Chapter 8, there are two main reasons for studying investment. First, the combination of firms' investment demand and households' saving supply determines how much of an economy's output is invested; as a result, investment demand is potentially important to the behavior of standards of living over the long run. Second, investment is highly volatile; thus investment demand may be important to short-run fluctuations.

　Section 9.1 presents a baseline model of investment where firms face a perfectly elastic supply of capital goods and can adjust their capital stocks costlessly. We will see that even though this model is a natural one to consider, it provides little insight into actual investment. For example, it implies that discrete changes in the economic environment (such as discrete changes in interest rates) produce infinite rates of investment or disinvestment.

　Sections 9.2 through 9.5 therefore develop and analyze the *q theory* model of investment. The model's key assumption is that firms face costs of adjusting their capital stocks. As a result, the model avoids the unreasonable implications of the baseline case and provides a useful framework for analyzing the effects that expectations and current conditions have on investment. It is therefore the standard baseline model of investment. Section 9.6 then discusses some empirical evidence about one of the model's central predictions.

　The final two sections of the chapter consider extensions of the baseline model. In Section 9.7, we will examine the effects of uncertainty. In Section 9.8, we will consider adjustment costs that take more complicated forms than the smooth adjustment costs of *q* theory.

　Throughout the chapter, we will be analyzing investment behavior in environments of perfectly functioning financial markets: we will assume that there is no asymmetric information between the agents supplying funds and the firms undertaking investment projects, and thus that firms can borrow at prevailing interest rates. We will investigate many of the important issues concerning investment in the presence of financial-market imperfections in Chapter 10.

## 9.1　Investment and the Cost of Capital

### The Desired Capital Stock

Consider a firm that can rent capital at a price of $r_K$. The firm's profits at a point in time are given by $R(K,X_1,X_2,\dots,X_n)-r_KK$, where $K$ is the amount of capital the firm rents and the $X$'s are variables that it takes as given. In the case of a perfectly competitive firm, for example, the $X$'s include the price of the firm's product and the costs of other inputs. $R(\bullet)$ is assumed to account for whatever optimization the firm can do on dimensions other than its choice of $K$. For a competitive firm, for example, $R(K,X_1,\dots,X_n)-r_KK$ gives the firm's profits at the profit-maximizing choices of inputs other than capital given $K$ and the $X$'s. We assume that $R_K>0$ and $R_{KK}<0$, where subscripts denote partial derivatives.

　The first-order condition for the profit-maximizing choice of $K$ is

$$R_K(K,X_1,\dots,X_n)=r_K.\tag{9.1}$$

That is, the firm rents capital up to the point where its marginal revenue product equals its rental price.

　Equation (9.1) implicitly defines the firm's desired capital stock as a function of $r_K$ and the $X$'s. We can differentiate this condition to find the impact of a change in one of these variables on the desired capital stock. Consider, for example, a change in the rental price of capital, $r_K$. By assumption, the $X$'s are exogenous; thus they do not change when $r_K$ changes. $K$, however, is chosen by the firm. Thus it adjusts so that (9.1) continues to hold. Differentiating both sides of (9.1) with respect to $r_K$ shows that this requires

$$R_{KK}(K,X_1,\dots,X_n)\frac{\partial K(r_K,X_1,\dots,X_n)}{\partial r_K}=1.\tag{9.2}$$

Solving this expression for $\partial K/\partial r_K$ yields

$$\frac{\partial K(r_K,X_1,\dots,X_n)}{\partial r_K}=\frac{1}{R_{KK}(K,X_1,\dots,X_n)}.\tag{9.3}$$

Since $R_{KK}$ is negative, (9.3) implies that $K$ is decreasing in $r_K$. A similar analysis can be used to find the effects of changes in the $X$'s on $K$.

### The User Cost of Capital

Most capital is not rented but is owned by the firms that use it. Thus there is no clear empirical counterpart of $r_K$. This difficulty has given rise to a large literature on the *user cost of capital*.

　Consider a firm that owns a unit of capital. Suppose the real market price of the capital at time $t$ is $p_K(t)$, and consider the firm's choice between selling the capital and continuing to use it. Keeping the capital has three costs to the firm. First, the firm forgoes the interest it would receive if it sold the capital and saved the proceeds. This has a real cost of $r(t)p_K(t)$ per unit time, where $r(t)$ is the real interest rate. Second, the capital is depreciating. This has a cost of $\delta p_K(t)$ per unit time, where $\delta$ is the depreciation rate. And third, the price of the capital may be changing. This increases the cost of using the capital if the price is falling (since the firm obtains less if it waits to sell the capital) and decreases the cost if the price is rising. This has a cost of $-\dot p_K(t)$ per unit time. Putting the three components together yields the user cost of capital:

$$\begin{aligned}r_K(t)&=r(t)p_K(t)+\delta p_K(t)-\dot p_K(t)\\&=\left[r(t)+\delta-\frac{\dot p_K(t)}{p_K(t)}\right]p_K(t).\end{aligned}\tag{9.4}$$

　This analysis ignores taxes. In practice, however, the tax treatments of investment and of capital income have large effects on the user cost of capital. To give an idea of these effects, consider an investment tax credit. Specifically, suppose the firm's income that is subject to the corporate income tax is reduced by fraction $f$ of its investment expenditures; for symmetry, suppose also that its taxable income is increased by fraction $f$ of any receipts from selling capital goods. Such an investment tax credit implies that the effective price of a unit of capital to the firm is $(1-f\tau)p_K(t)$, where $\tau$ is the marginal corporate income tax rate. The user cost of capital is therefore

$$r_K(t)=\left[r(t)+\delta-\frac{\dot p_K(t)}{p_K(t)}\right](1-f\tau)p_K(t).\tag{9.5}$$

Thus the investment tax credit reduces the user cost of capital, and hence increases firms' desired capital stocks.[1] One can also investigate the effects of depreciation allowances, the tax treatment of interest, and many other features of the tax code on the user cost of capital and the desired capital stock.

> **[Note 1]**　Of course, corporate income taxation will affect not only the user cost of capital, but the after-tax marginal product of capital. When the marginal corporate tax rate is $\tau$, a profit-maximizing firm will equate $1-\tau$ times the marginal product of capital with the user cost of capital.

### Difficulties with the Baseline Model

This simple model of investment has at least two major failings as a description of actual behavior. The first concerns the impact of changes in the exogenous variables. Our model concerns firms' demand for capital, and it implies that firms' desired capital stocks are smooth functions of the exogenous variable. As a result, a discrete change in an exogenous variable leads to a discrete change in the desired capital stock. Suppose, for example, that the Federal Reserve reduces interest rates by a discrete amount. As the analysis above shows, this discretely reduces the cost of capital, $r_K$. This in turn means that the capital stock that satisfies (9.1) rises discretely.

　The problem with this implication is that, since the rate of change of the capital stock equals investment minus depreciation, a discrete change in the capital stock requires an infinite rate of investment. For the economy as a whole, however, investment is limited by the economy's output; thus aggregate investment cannot be infinite.

　The second problem with the model is that it does not identify any mechanism through which expectations affect investment demand. The model implies that firms equate the current marginal revenue product of capital with its current user cost, without regard to what they expect future marginal revenue products or user costs to be. Yet it is clear that in practice, expectations about demand and costs are central to investment decisions: firms expand their capital stocks when they expect their sales to be growing and the cost of capital to be low, and they contract them when they expect their sales to be falling and the cost of capital to be high.

　Thus we need to modify the model if we are to obtain even a remotely reasonable picture of actual investment decisions. The standard theory that does this emphasizes the presence of costs to changing the capital stock. Those adjustment costs come in two forms, internal and external. *Internal adjustment costs* arise when firms face direct costs of changing their capital stocks (Eisner and Strotz, 1963; Lucas, 1967). Examples of such costs are the costs of installing the new capital and training workers to operate the new machines. Consider again a discrete cut in interest rates. If the adjustment costs approach infinity as the rate of change of the capital stock approaches infinity, the fall in interest rates causes investment to increase but not to become infinite. As a result, the capital stock moves gradually toward the new desired level.

　*External adjustment costs* arise when each firm, as in our baseline model, faces a perfectly elastic supply of capital, but where the price of capital goods relative to other goods adjusts so that firms do not wish to invest or disinvest at infinite rates (Foley and Sidrauski, 1970). When the supply of capital is not perfectly elastic, a discrete change that increases firms' desired capital stocks bids up the price of capital goods. Under plausible assumptions, the result is that the rental price of capital does not change discontinuously but merely begins to adjust, and that again investment increases but does not become infinite.[2]

> **[Note 2]**　As described in Section 7.10, some business-cycle models assume that there are costs of adjusting investment rather than costs of adjusting the capital stock (for example, Christiano, Eichenbaum, and Evans, 2005). Like the assumption of adjustment costs for capital, this assumption implies that investment is a smooth function of the exogenous variables and that expectations affect investment demand. We will focus on the more traditional assumption of capital adjustment costs, however, on the grounds that it is simpler and that it is the usual baseline case. The empirical evidence about costs of adjusting investment rather than the capital stock is mixed (Groth and Khan, 2010; Eberly, Rebelo, and Vincent, 2012).

## 9.2　A Model of Investment with Adjustment Costs

We now turn to a model of investment with adjustment costs. For concreteness, the adjustment costs are assumed to be internal; it is straightforward, however, to reinterpret the model as one of external adjustment costs.[3] The model is known as the $q$ theory model of investment.

### Assumptions

Suppose there are $N$ identical firms in the economy (where $N$ is assumed to be large). A representative firm's real profits at time $t$, neglecting any costs of acquiring and installing capital, are proportional to its capital stock, $\kappa(t)$, and decreasing in the aggregate capital stock, $K(t)$; thus they take the form $\pi(K(t))\kappa(t)$, where $\pi'(\bullet)<0$. The assumption that the firm's profits are proportional to its capital is appropriate if the production function has constant returns to scale and the markets for output and for all inputs other than capital are perfectly competitive. Under these assumptions, if one firm has, for example, twice as much capital as another, it employs twice as much of all inputs; as a result, both its revenues and its costs are twice as high as the other's.[4] And the assumption that profits per unit of the firm's capital are decreasing in the aggregate capital stock is appropriate if the economy-wide supply curves of the inputs other than capital are upward-sloping. In that case, when an increase in the aggregate capital stock increases the marginal products of those inputs, their prices rise. This reduces a firm's profits for a given quantity of capital.

　The key assumption of the model is that firms face costs of adjusting their capital stocks. The adjustment costs are a convex function of the rate of change of the firm's capital stock, $\dot\kappa$ (which can be positive, negative, or zero). Specifically, the adjustment costs, $C(\dot\kappa)$, satisfy $C(0)=0$, $C'(0)=0$, and $C''(\bullet)>0$. These assumptions imply that it is costly for a firm to increase or decrease its capital stock, and that the marginal adjustment cost is increasing in the size of the adjustment.

　The purchase price of capital goods is constant and equal to 1; thus there are no external adjustment costs. (Likewise, the price at which a firm can sell capital is always 1, though reducing its capital holdings, like increasing them, involves adjustment costs.) Finally, for simplicity, the depreciation rate is assumed to be zero. It follows that $\dot\kappa(t)=I(t)$, where $I$ is the firm's investment.

　These assumptions imply that the firm's profits at a point in time are $\pi(K)\kappa-I-C(I)$. The firm maximizes the present value of these profits,

$$\Pi=\int_{t=0}^{\infty}e^{-rt}\left[\pi(K(t))\kappa(t)-I(t)-C(I(t))\right]dt,\tag{9.6}$$

where we assume for simplicity that the real interest rate is constant. Each firm takes the path of the aggregate capital stock, $K$, as given, and chooses its investment over time to maximize $\Pi$ given this path.

### A Discrete-Time Version of the Firm's Problem

To solve the firm's maximization problem, we need to employ the *calculus of variations*. To understand this method, it is helpful to first consider a discrete-time version of the firm's problem.[5] In discrete time, the firm's objective function is

$$\tilde\Pi=\sum_{t=0}^{\infty}\frac{1}{(1+r)^t}\left[\pi(K_t)\kappa_t-I_t-C(I_t)\right].\tag{9.7}$$

For comparability with the continuous-time case, it is helpful to assume that the firm's investment and its capital stock are related by $\kappa_t=\kappa_{t-1}+I_t$ for all $t$.[6] We can think of the firm as choosing its investment and capital stock each period subject to the constraint $\kappa_t=\kappa_{t-1}+I_t$ for each $t$. Since there are infinitely many periods, there are infinitely many constraints.

　The Lagrangian for the firm's maximization problem is

$$\mathcal{L}=\sum_{t=0}^{\infty}\frac{1}{(1+r)^t}\left[\pi(K_t)\kappa_t-I_t-C(I_t)\right]+\sum_{t=0}^{\infty}\lambda_t\left(\kappa_{t-1}+I_t-\kappa_t\right).\tag{9.8}$$

$\lambda_t$ is the Lagrange multiplier associated with the constraint relating $\kappa_t$ and $\kappa_{t-1}$. It therefore gives the marginal value of relaxing the constraint; that is, it gives the marginal impact of an exogenous increase in $\kappa_t$ on the lifetime value of the firm's profits discounted to time 0. This discussion implies that if we define $q_t\equiv(1+r)^t\lambda_t$, then $q_t$ is the value to the firm of an additional unit of capital at time $t$ in time-$t$ dollars. With this definition, we can rewrite the Lagrangian as

$$\mathcal{L}'=\sum_{t=0}^{\infty}\frac{1}{(1+r)^t}\left[\pi(K_t)\kappa_t-I_t-C(I_t)+q_t\left(\kappa_{t-1}+I_t-\kappa_t\right)\right].\tag{9.9}$$

　The first-order condition for the firm's investment in period $t$ is therefore

$$\frac{1}{(1+r)^t}\left[-1-C'(I_t)+q_t\right]=0,\tag{9.10}$$

which is equivalent to

$$1+C'(I_t)=q_t.\tag{9.11}$$

To interpret this condition, observe that the cost of acquiring a unit of capital equals the purchase price (which is fixed at 1) plus the marginal adjustment cost. Thus (9.11) states that the firm invests to the point where the cost of acquiring capital equals the value of the capital.

　Now consider the first-order condition for capital in period $t$. The term for period $t$ in the Lagrangian, (9.9), involves both $\kappa_t$ and $\kappa_{t-1}$. Thus the capital stock in period $t$, $\kappa_t$, appears in both the term for period $t$ and the term for period $t+1$. The first-order condition for $\kappa_t$ is therefore

$$\frac{1}{(1+r)^t}\left[\pi(K_t)-q_t\right]+\frac{1}{(1+r)^{t+1}}q_{t+1}=0.\tag{9.12}$$

Multiplying this expression by $(1+r)^{t+1}$ and rearranging yields

$$(1+r)\pi(K_t)=(1+r)q_t-q_{t+1}.\tag{9.13}$$

If we define $\Delta q_t=q_{t+1}-q_t$, we can rewrite the right-hand side of (9.13) as $rq_t-\Delta q_t$. Thus we have

$$\pi(K_t)=\frac{1}{1+r}\left(rq_t-\Delta q_t\right).\tag{9.14}$$

　The left-hand side of (9.14) is the marginal revenue product of capital, and the right-hand side is the opportunity cost of a unit of capital. Intuitively, owning a unit of capital for a period requires forgoing $rq_t$ of real interest and involves offsetting capital gains of $\Delta q_t$ (see [9.4] with the depreciation rate assumed to be zero; in addition, there is a factor of $1/(1+r)$ that will disappear in the continuous-time case). For the firm to be optimizing, the returns to capital must equal this opportunity cost. This is what is stated by (9.14). This condition is thus analogous to the condition in the model without adjustment costs that the firm rents capital to the point where its marginal revenue product equals its rental price.

　A second way of interpreting (9.14) is as a consistency requirement concerning how the firm values capital over time. To see this interpretation, rearrange (9.14) (or [9.13]) as

$$q_t=\pi(K_t)+\frac{1}{1+r}q_{t+1}.\tag{9.15}$$

By definition, $q_t$ is the value the firm attaches to a unit of capital in period $t$ measured in period-$t$ dollars, and $q_{t+1}$ is the value the firm will attach to a unit of capital in period $t+1$ measured in period-$(t+1)$ dollars. If $q_t$ does not equal the amount the capital contributes to the firm's objective function this period, $\pi(K_t)$, plus the value the firm will attach to the capital next period measured in this period's dollars, $q_{t+1}/(1+r)$, its valuations in the two periods are inconsistent.

　Conditions (9.11) and (9.15) are not enough to completely characterize profit-maximizing behavior, however. The problem is that although (9.15) requires the $q$'s to be consistent over time, it does not require them to actually equal the amount that an additional unit of capital contributes to the firm's objective function. To see this, suppose the firm has an additional unit of capital in period 0 that it holds forever. Since the additional unit of capital raises profits in period $t$ by $\pi(K_t)$, we can write the amount the capital contributes to the firm's objective function as

$$MB=\lim_{T\to\infty}\left[\sum_{t=0}^{T-1}\frac{1}{(1+r)^t}\pi(K_t)\right].\tag{9.16}$$

　Now note that equation (9.15) implies that $q_0$ can be written as

$$\begin{aligned}q_0&=\pi(K_0)+\frac{1}{1+r}q_1\\&=\pi(K_0)+\frac{1}{1+r}\left[\pi(K_1)+\frac{1}{1+r}q_2\right]\\&=\cdots\\&=\lim_{T\to\infty}\left\{\left[\sum_{t=0}^{T-1}\frac{1}{(1+r)^t}\pi(K_t)\right]+\frac{1}{(1+r)^T}q_T\right\},\end{aligned}\tag{9.17}$$

where the first line uses (9.15) for $t=0$, and the second uses it for $t=1$.

　Comparing (9.16) and (9.17) shows that $q_0$ equals the contribution of an additional unit of capital to the firm's objective function if and only if

$$\lim_{T\to\infty}\frac{1}{(1+r)^T}q_T=0.\tag{9.18}$$

If (9.18) fails, then marginally raising investment in period 0 (which, by [9.11], has a marginal cost of $q_0$) and holding the additional capital forever (which has a marginal benefit of $MB$) has a nonzero impact on the firm's profits, which would mean that the firm is not maximizing profits. Equation (9.18) is therefore necessary for profit maximization. This condition is known as the *transversality condition*.

　An alternative version of the transversality condition is

$$\lim_{T\to\infty}\frac{1}{(1+r)^T}q_T\kappa_T=0.\tag{9.19}$$

Intuitively, this version of the condition states that it cannot be optimal to hold valuable capital forever. In the model we are considering, $\dot\kappa$ and $q$ are linked through (9.11), and so $\kappa$ diverges if and only if $q$ does. One can show that as a result, (9.19) holds if and only if (9.18) does. Thus we can use either condition. However, transversality conditions analogous to (9.19) apply to a broader class of problems than those of form (9.18). The version in (9.19) is therefore standard, and so that is the one we will focus on.[7]

### The Continuous-Time Case

We can now consider the case when time is continuous. The firm's profit-maximizing behavior in this case is characterized by three conditions that are analogous to the three conditions that characterize its behavior in discrete time: (9.11), (9.14), and (9.19). Indeed, the optimality conditions for continuous time can be derived by considering the discrete-time problem where the time periods are separated by intervals of length $\Delta t$ and then taking the limit as $\Delta t$ approaches zero. We will not use this method, however. Instead we will simply describe how to find the optimality conditions, and justify them as necessary by way of analogy to the discrete-time case.

　The firm's problem is now to maximize the continuous-time objective function, (9.6), rather than the discrete-time objective function, (9.7). The first step in analyzing this problem is to set up the *current-value Hamiltonian*:

$$H(\kappa(t),I(t))=\pi(K(t))\kappa(t)-I(t)-C(I(t))+q(t)I(t).\tag{9.20}$$

This expression is analogous to the period-$t$ term in the Lagrangian for the discrete-time case with the term in the change in the capital stock omitted (see [9.9]). There is some standard terminology associated with this type of problem. The variable that can be controlled freely ($I$) is the *control variable*; the variable whose value at any time is determined by past decisions ($\kappa$) is the *state variable*; and the shadow value of the state variable ($q$) is the *costate variable*.

　The first condition characterizing the optimum is that the derivative of the Hamiltonian with respect to the control variable at each point in time is zero. This is analogous to the condition in the discrete-time problem that the derivative of the Lagrangian with respect to $I$ for each $t$ is zero. For our problem, this condition is

$$1+C'(I(t))=q(t).\tag{9.21}$$

This condition is analogous to (9.11) in the discrete-time case.

　The second condition is that the derivative of the Hamiltonian with respect to the state variable equals the discount rate times the costate variable minus the derivative of the costate variable with respect to time. In our case, this condition is

$$\pi(K(t))=rq(t)-\dot q(t).\tag{9.22}$$

This condition is analogous to (9.14) in the discrete-time problem.

　The final condition is the continuous-time version of the transversality condition. This condition is that the limit of the product of the discounted costate variable and the state variable is zero. In our model, this condition is

$$\lim_{t\to\infty}e^{-rt}q(t)\kappa(t)=0.\tag{9.23}$$

Equations (9.21), (9.22), and (9.23) characterize the firm's behavior.[8]

> **[Note 3]**　See n. 11 and Problem 9.9. The model presented here is developed by Summers (1981b), Abel (1982), and Hayashi (1982).

> **[Note 4]**　Note that these assumptions imply that in the model of Section 9.1, $R(K,X_1,\dots,X_n)$ takes the form $R(X_1,\dots,X_n)K$, and so the assumption that $R_{KK}<0$ fails. Thus in this case, in the absence of adjustment costs, the firm's demand for capital is not well defined: it is infinite if $R(X_1,\dots,X_n)>0$, zero if $R(X_1,\dots,X_n)<0$, and indeterminate if $R(X_1,\dots,X_n)=0$.

> **[Note 5]**　For more thorough and formal introductions to the calculus of variations, see Obstfeld (1992), Barro and Sala-i-Martin (2003, Appendix A.3), and Acemoglu (2009, Chapter 7).

> **[Note 6]**　The more standard assumption is $\kappa_t=\kappa_{t-1}+I_{t-1}$. However, this formulation imposes a one-period delay between investment and the resulting increase in capital that has no analogue in the continuous-time case.

> **[Note 7]**　For more on different versions of the transversality condition and conditions under which they are or are not necessary for optimality, see Acemoglu (2009, Sections 7.4 and 7.5 and the accompanying problems). See Problem 9.4 for a simple case to build intuition about the transversality condition.

> **[Note 8]**　An alternative approach is to formulate the *present-value Hamiltonian*, $\tilde H(\kappa(t),I(t))=e^{-rt}\left[\pi(K(t))\kappa(t)-I(t)-C(I(t))\right]+\lambda(t)I(t)$. This is analogous to using the Lagrangian (9.8) rather than (9.9). With this formulation, (9.22) is replaced by $e^{-rt}\pi(K(t))=-\dot\lambda(t)$, and (9.23) is replaced by $\lim_{t\to\infty}\lambda(t)\kappa(t)=0$. (Confusingly, there is not universal agreement about the definition of the present-value Hamiltonian. Some authors write it as $e^{-rt}\left[\pi(K(t))\kappa(t)-I(t)-C(I(t))+q(t)I(t)\right]$. With this definition, expressions [9.22] and [9.23] hold as before.)

## 9.3　Tobin's $q$

Our analysis of the firm's maximization problem implies that $q$ is a *sufficient statistic* for all information about the future that is relevant to a firm's investment decision. $q$ shows how an additional dollar of capital affects the present value of profits. Thus the firm wants to increase its capital stock if $q$ is high and reduce it if $q$ is low; the firm does not need to know anything about the future other than the information that is summarized in $q$ in order to make this decision (see [9.21]).

　From our analysis of the discrete-time case, we know that $q$ is the present discounted value of the future marginal revenue products of a unit of capital. In the continuous-time case, we can therefore express $q$ as

$$q(t)=\int_{\tau=t}^{\infty}e^{-r(\tau-t)}\pi(K(\tau))d\tau.\tag{9.24}$$

　There is another interpretation of $q$. A unit increase in the firm's capital stock increases the present value of the firm's profits by $q$, and thus raises the value of the firm by $q$. Thus $q$ is the market value of a unit of capital. If there is a market for shares in firms, for example, the total value of a firm with one more unit of capital than another firm exceeds the value of the other by $q$. And since we have assumed that the purchase price of capital is fixed at 1, $q$ is also the ratio of the market value of a unit of capital to its purchase price. Thus equation (9.21) states that a firm increases its capital stock if the market value of capital exceeds the cost of acquiring it, and that it decreases its capital stock if the market value of the capital is less than the cost of acquiring it.

　The ratio of the market value to the purchase price of capital (also referred to as the replacement cost of capital) is known as *Tobin's $q$* (Tobin, 1969); it is because of this terminology that we used $q$ to denote the value of capital in the previous section. Our analysis implies that what is relevant to investment is *marginal $q$*—the ratio of the market value of a marginal unit of capital to its replacement cost. *Marginal $q$* is likely to be harder to measure than *average $q$*—the ratio of the total value of the firm to the replacement cost of its total capital stock. Thus it is important to know how marginal $q$ and average $q$ are related.

　One can show that in our model, marginal $q$ is less than average $q$. The reason is that when we assumed that adjustment costs depend only on $\dot\kappa$, we implicitly assumed diminishing returns to scale in adjustment costs. Our assumptions imply, for example, that it is more than twice as costly for a firm with 20 units of capital to add 2 more than it is for a firm with 10 units to add 1 more. Because of this assumption of diminishing returns, firms' lifetime profits, $\Pi$, rise less than proportionally with their capital stocks, and so marginal $q$ is less than average $q$.

　One can also show that if the model is modified to have constant returns in the adjustment costs, average $q$ and marginal $q$ are equal (Hayashi, 1982).[9] The source of this result is that the constant returns in the costs of adjustment imply that $q$ determines the growth rate of a firm's capital stock. As a result, all firms choose the same growth rate of their capital stocks. Thus if, for example, one firm initially has twice as much capital as another and if both firms optimize, the larger firm will have twice as much capital as the other at every future date. In addition, profits are linear in a firm's capital stock. This implies that the present value of a firm's profits—the value of $\Pi$ when it chooses the path of its capital stock optimally—is proportional to its initial capital stock. Thus average $q$ and marginal $q$ are equal.

　In other models, there are potentially more significant reasons than the degree of returns to scale in adjustment costs that average $q$ may differ from marginal $q$. For example, if a firm faces a downward-sloping demand curve for its product, doubling its capital stock is likely to less than double the present value of its profits; thus marginal $q$ is less than average $q$. If the firm owns a large amount of outmoded capital, on the other hand, its marginal $q$ may exceed its average $q$.

> **[Note 9]**　Constant returns can be introduced by assuming that the adjustment costs take the form $C(\dot\kappa/\kappa)\kappa$, with $C(\bullet)$ having the same properties as before. With this assumption, doubling both $\dot\kappa$ and $\kappa$ doubles the adjustment costs. Changing our model in this way implies that $\kappa$ affects profits not only directly, but also through its impact on adjustment costs for a given level of investment. As a result, it complicates the analysis. The basic messages are the same, however. See Problem 9.10.

## 9.4　Analyzing the Model

We will analyze the model using a phase diagram similar to the one we used in Chapter 2 to analyze the Ramsey model. The two variables we will focus on are the aggregate quantity of capital, $K$, and its value, $q$. As with $k$ and $c$ in the Ramsey model, the initial value of one of these variables is given, but the other must be determined: the quantity of capital is something the economy inherits from the past, but its price adjusts freely in the market.

　Recall from the beginning of Section 9.2 that there are $N$ identical firms. Equation (9.21) states that each firm invests to the point where the purchase price of capital plus the marginal adjustment cost equals the value of capital: $1+C'(I)=q$. Since $q$ is the same for all firms, all firms choose the same value of $I$. Thus the rate of change of the aggregate capital stock, $\dot K$, is given by the number of firms times the value of $I$ that satisfies (9.21). That is,

$$\dot K(t)=f(q(t)),\quad f(1)=0,\quad f'(\bullet)>0,\tag{9.25}$$

where $f(q)\equiv NC'^{-1}(q-1)$. Since $C'(I)$ is increasing in $I$, $f(q)$ is increasing in $q$. And since $C'(0)$ equals zero, $f(1)$ is zero. Equation (9.25) therefore implies that $\dot K$ is positive when $q$ exceeds 1, negative when $q$ is less than 1, and zero when $q$ equals 1. This information is summarized in Figure 9.1.

　Equation (9.22) states that the marginal revenue product of capital equals its user cost, $rq-\dot q$. Rewriting this as an equation for $\dot q$ yields

$$\dot q(t)=rq(t)-\pi(K(t)).\tag{9.26}$$

This expression implies that $q$ is constant when $rq=\pi(K)$, or $q=\pi(K)/r$. Since $\pi(K)$ is decreasing in $K$, the set of points satisfying this condition is downward-sloping in $(K,q)$ space. In addition, (9.26) implies that $\dot q$ is increasing in $K$; thus $\dot q$ is positive to the right of the $\dot q=0$ locus and negative to the left. This information is summarized in Figure 9.2.

![FIGURE 9.1](../images/chapter9/fig9-1-dynamics-of-capital-stock.png)

*FIGURE 9.1　The dynamics of the capital stock*

![FIGURE 9.2](../images/chapter9/fig9-2-dynamics-of-q.png)

*FIGURE 9.2　The dynamics of $q$*

![FIGURE 9.3](../images/chapter9/fig9-3-phase-diagram.png)

*FIGURE 9.3　The phase diagram*

### The Phase Diagram

Figure 9.3 combines the information in Figures 9.1 and 9.2. The diagram shows how $K$ and $q$ must behave to satisfy (9.25) and (9.26) at every point in time given their initial values. Suppose, for example, that $K$ and $q$ begin at Point $A$. Then, since $q$ is more than 1, firms increase their capital stocks; thus $\dot K$ is positive. And since $K$ is high and profits are therefore low, $q$ can be high only if it is expected to rise; thus $\dot q$ is also positive. Thus $K$ and $q$ move up and to the right in the diagram.

　As in the Ramsey model, the initial level of the capital stock is given. But the level of the other variable—consumption in the Ramsey model, the market value of capital in this model—is free to adjust. Thus its initial level must be determined. As in the Ramsey model, for a given level of $K$ there is a unique level of $q$ that produces a stable path. Specifically, there is a unique level of $q$ such that $K$ and $q$ converge to the point where they are stable (Point $E$ in the diagram). If $q$ starts below this level, the economy eventually crosses into the region where both $K$ and $q$ are falling, and they then continue to fall indefinitely. Similarly, if $q$ starts too high, the economy eventually moves into the region where both $K$ and $q$ are rising and remains there. One can show that the transversality condition fails for these paths.[10] This means that firms are not maximizing profits on these paths, and thus that they are not equilibria.

　Thus the unique equilibrium, given the initial value of $K$, is for $q$ to equal the value that puts the economy on the saddle path, and for $K$ and $q$ to then move along this saddle path to $E$. This saddle path is shown in Figure 9.4.

![FIGURE 9.4](../images/chapter9/fig9-4-saddle-path.png)

*FIGURE 9.4　The saddle path*

　The long-run equilibrium, Point $E$, is characterized by $q=1$ (which implies $\dot K=0$) and $\dot q=0$. The fact that $q$ equals 1 means that the market value and the purchase price of capital are equal; thus firms have no incentive to increase or decrease their capital stocks. And from (9.22), for $\dot q$ to equal 0 when $q$ is 1, the marginal revenue product of capital must equal $r$. This means that the profits from holding a unit of capital just offset the forgone interest, and thus that investors are content to hold capital without the prospect of either capital gains or losses.[11]

> **[Note 10]**　See Abel (1982) and Hayashi (1982) for formal demonstrations of this result. It is natural to think that we can directly rule out any path on which $K$ eventually becomes negative on the grounds that a negative capital stock is not possible. But examining the assumptions of the model shows that there is nothing in the model that rules out negative capital: because adjustment costs depend only on $I$, it is no more costly for a firm to reduce its capital stock from 1 to $-1$ than to reduce it from 101 to 99.
>
> There are at least two ways to modify the model to ensure that $K$ never becomes negative. The first is to assume $\lim_{K\to0}\pi(K)=\infty$. This change would leave the phase diagram largely as in the text, but would have the implication that firms would be violating the transversality condition on any path that crossed the vertical axis. The second approach is to assume constant returns to scale in the adjustment costs, along the lines of n. 9 and Problem 9.10. This would cause $\dot K$ to approach zero as $K$ approached zero, and so prevent $K$ from ever becoming negative.

> **[Note 11]**　It is straightforward to modify the model to be one of external rather than internal adjustment costs. The key change is to replace the adjustment cost function with a supply curve for new capital goods, $\dot K=g(p_K)$, where $g'(\bullet)>0$ and where $p_K$ is the relative price of capital. With this change, the market value of firms always equals the replacement cost of their capital stocks; the role played by $q$ in the model with internal adjustment costs is played instead by the relative price of capital. See Foley and Sidrauski (1970) and Problem 9.9.

## 9.5　Implications

The model developed in the previous section can be used to address many issues. This section examines its implications for the effects of shifts in the profit function, interest rates, and tax policies.

### The Effects of Changes in Profitability

Suppose the economy is initially in long-run equilibrium, and that there is an unanticipated, permanent upward shift of the $\pi(\bullet)$ function. Such a shift might be the result of technological progress causing the production function to shift up, or of an outward shift in the supply of some other factor of production leading to a fall in its price.[12]

　The effects of this change are shown in Figure 9.5. The upward shift of the $\pi(\bullet)$ function shifts the $\dot q=0$ locus up: since profits are higher for a given capital stock, smaller capital gains are needed for investors to be willing to hold shares in firms (see [9.26]). From our analysis of phase diagrams in Chapter 2, we know what the effects of this change are. $q$ jumps immediately to the point on the new saddle path for the given capital stock; $K$ and $q$ then move down that path to the new long-run equilibrium at Point $E'$. Since the rate of change of the capital stock is an increasing function of $q$, this implies that $\dot K$ jumps at the time of the change and then gradually returns to zero. Thus a permanent increase in profitability leads to a temporary increase in investment.

![FIGURE 9.5](../images/chapter9/fig9-5-permanent-increase-profitability.png)

*FIGURE 9.5　The effects of a permanent increase in profitability*

　The intuition behind these responses is straightforward. Since the capital stock cannot adjust instantly to the upward shift of the profit function, existing capital earns rents; thus its market value rises. The higher market value of capital attracts investment, and so the capital stock begins to rise. As a result, profits and the value of capital fall. The process continues until the value of the capital returns to normal, at which point there are no incentives for further investment.

　Now consider an upward shift of the profit function that is known to be temporary. Specifically, the economy begins in long-run equilibrium. There is then an unexpected upward shift of the $\pi(\bullet)$ function; when this happens, it is known that the function will return to its initial position at some later time, $T$.

　The key insight needed to find the effects of this change is that there cannot be an anticipated jump in $q$. If, for example, there is an anticipated downward jump in $q$, the owners of shares in firms will suffer capital losses at an infinite rate with certainty at that moment. But that means that no one will hold shares at that moment.

　Thus at time $T$, $K$ and $q$ must be on the saddle path leading back to the initial long-run equilibrium: if they were not, $q$ would have to jump for the economy to get back to its long-run equilibrium. Between the time of the upward shift of the profit function and $T$, the dynamics of $K$ and $q$ are determined by the temporarily high profit function. Finally, the initial value of $K$ is given, but (since the upward shift of the profit function is unexpected) $q$ can change discretely at the time of the initial shock.

　Together, these facts tell us how the economy responds. At the time of the change, $q$ jumps to the point such that, with the dynamics of $K$ and $q$ given by the new profit function, they reach the old saddle path at exactly time $T$. This is shown in Figure 9.6. $q$ jumps from Point $E$ to Point $A$ at the time of the shock. $q$ and $K$ then move gradually to Point $B$, arriving there at time $T$. Finally, they then move up the old saddle path to $E$.

![FIGURE 9.6](../images/chapter9/fig9-6-temporary-increase-profitability.png)

*FIGURE 9.6　The effects of a temporary increase in profitability*

　This analysis has several implications. First, the temporary rise in profitability raises investment: since profitability is higher for a period, firms increase their capital stocks to take advantage of this. Second, comparing Figure 9.6 with Figure 9.5 shows that $q$ rises less than it does if the increase in profitability is permanent; thus, since $q$ determines investment, investment responds less. Intuitively, since it is costly to reverse increases in capital, firms respond less to a rise in profits when they know they will reverse the increases. And third, Figure 9.6 shows that the path of $K$ and $q$ crosses the $\dot K=0$ line before it reaches the old saddle path—that is, before time $T$. Thus the capital stock begins to decline before the $\pi(\bullet)$ function returns to normal. To understand this intuitively, consider the time just before time $T$. The profit function is just about to return to its initial level; thus firms are about to want to have smaller capital stocks. And since it is costly to adjust the capital stock and since there is only a brief period of high profits left, there is a benefit and almost no cost to beginning the reduction immediately.

　These results imply that it is not just current profitability but its entire path over time that affects investment. The comparison of permanent and temporary movements in profitability shows that investment is higher when profitability is expected to be higher in the future than when it is not. Thus expectations of high profitability in the future raise current demand. In addition, as the example of a permanent increase in profitability shows, investment is higher when profitability has recently risen than when it has been high for an extended period.

### The Effects of Interest-Rate Movements

Recall that the equation of motion for $q$ is $\dot q=rq-\pi(K)$ (equation [9.26]). Thus interest-rate movements, like shifts of the profit function, affect investment through their impact on the equation for $\dot q$. Their effects are therefore similar to the effects of changes in profitability. A permanent decline in the interest rate, for example, shifts the $\dot q=0$ locus up. In addition, since $r$ multiplies $q$ in the equation for $\dot q$, the decline makes the locus steeper. This is shown in Figure 9.7.

　The figure can be used to analyze the effects of changes in the interest rate along the lines of our analysis of the effects of permanent and temporary changes in profitability. An unexpected permanent fall in the interest rate, for example, causes $q$ to jump to the point on the new saddle path (Point $A$ in the diagram). $K$ and $q$ then move down to the new long-run equilibrium (Point $E'$). Thus the permanent decline in the interest rate produces a temporary boom in investment as the economy moves to a permanently higher capital stock.

　It is straightforward to extend this analysis to the case where the fall in the interest rate is temporary rather than permanent, along the lines of our analysis of a temporary increase in profitability. One result in this case is that the immediate effect of a fall in the interest rate is smaller when it is expected to be temporary than when it is expected to be permanent. Thus, just as with profitability, both past and expected future interest rates affect current investment.

　The interest rate in our model, $r$, is the instantaneous rate of return; thus it corresponds to the short-term interest rate. One implication of this analysis is that the short-term rate does not reflect all the information about interest rates that is relevant for investment. As we will see in greater detail in Section 12.2, long-term interest rates are likely to reflect expectations of future short-term rates. If long-term rates are less than short-term rates, for example, it is likely that investors are expecting short-term rates to fall; if not, they are better off buying a series of short-term bonds than buying a long-term bond, and so no one is willing to hold long-term bonds. Thus, since our model implies that increases in expected future short-term rates reduce investment, it implies that, for a given level of current short-term rates, investment is lower when long-term rates are higher. Thus the model supports the standard view that long-term interest rates are important to investment.

![FIGURE 9.7](../images/chapter9/fig9-7-permanent-decrease-interest-rate.png)

*FIGURE 9.7　The effects of a permanent decrease in the interest rate*

### The Effects of Taxes: An Example

A temporary investment tax credit is often proposed as a way to stimulate aggregate demand during recessions. The argument is that an investment tax credit that is known to be temporary gives firms a strong incentive to invest while the credit is in effect. Our model can be used to investigate this argument.

　For simplicity, assume that the investment tax credit takes the form of a direct rebate to the firm of fraction $\theta$ of the price of capital, and assume that the rebate applies to the purchase price but not to the adjustment costs. When there is a credit of this form, the firm invests as long as the value of the capital plus the rebate exceeds the capital's cost. Thus the first-order condition for current investment, (9.21), becomes

$$q(t)+\theta(t)=1+C'(I(t)),\tag{9.27}$$

where $\theta(t)$ is the credit at time $t$. The equation for $q$, (9.26), is unchanged.

![FIGURE 9.8](../images/chapter9/fig9-8-permanent-investment-tax-credit.png)

*FIGURE 9.8　The effects of a permanent investment tax credit*

　Equation (9.27) implies that the capital stock is constant when $q+\theta=1$. An investment tax credit of $\theta$ therefore shifts the $\dot K=0$ locus down by $\theta$; this is shown in Figure 9.8. If the credit is permanent, $q$ jumps down to the new saddle path at the time it is announced. Intuitively, because the credit increases investment, it means that profits (neglecting the credit) will be lower, and thus that existing capital is less valuable. $K$ and $q$ then move along the saddle path to the new long-run equilibrium, which involves higher $K$ and lower $q$.

　Now consider a temporary credit. From our earlier analysis of a temporary change in profitability, we know that the announcement of the credit causes $q$ to fall to a point where the dynamics of $K$ and $q$, given the credit, bring them to the old saddle path just as the credit expires. They then move up that saddle path back to the initial long-run equilibrium.

　This is shown in Figure 9.9. As the figure shows, $q$ does not fall all the way to its value on the new saddle path; thus the temporary credit reduces $q$ by less than a comparable permanent credit does. The reason is that, because the temporary credit does not lead to a permanent increase in the capital stock, it causes a smaller reduction in the value of existing capital. Now recall that the change in the capital stock, $\dot K$, depends on $q+\theta$ (see [9.27]). $q$ is higher under the temporary credit than under the permanent one; thus, just as the informal argument suggests, the temporary credit has a larger effect on investment than the permanent credit does. Finally, note that the figure shows that under the temporary credit, $q$ is rising in the later part of the period that the credit is in effect. Thus, after a point, the temporary credit leads to a growing investment boom as firms try to invest just before the credit ends. Under the permanent credit, in contrast, the rate of change of the capital stock declines steadily as the economy moves toward its new long-run equilibrium.

![FIGURE 9.9](../images/chapter9/fig9-9-temporary-investment-tax-credit.png)

*FIGURE 9.9　The effects of a temporary investment tax credit*

> **[Note 12]**　The assumption that the shift in $\pi(\bullet)$ does not affect the real interest rate can be justified by assuming that we are considering a small open economy that can borrow and lend at a prevailing world interest rate. Notice that because markets are assumed to be perfectly competitive, the model is not well suited to analyzing the effects of shifts in aggregate demand. But if the model were modified to incorporate imperfect competition, the effects of a demand-driven rise in economy-wide output would be similar to those of an upward shift of the $\pi(\bullet)$ function.

## 9.6　Empirical Application: $q$ and Investment

### Summers's Test

One of the central predictions of our model of investment is that investment is increasing in $q$. This suggests the possibility of examining the relationship between investment and $q$ empirically. Summers (1981b) carries out such an investigation. He considers the version of the theory described in Section 9.3 where there are constant returns in the adjustment costs. To obtain an equation he can estimate, he assumes that the adjustment costs are quadratic in investment. Together, these assumptions imply:

$$C(I(t),\kappa(t))=\frac{1}{2}a\left[\frac{I(t)}{\kappa(t)}\right]^{2}\kappa(t),\quad a>0,\tag{9.28}$$

where the $\kappa(t)$ terms are included so that there are constant returns.

　Recall that the condition relating investment to $q$ is that the cost of acquiring capital (the fixed purchase price of 1 plus the marginal adjustment cost) equals the value of capital: $1+C'(I(t))=q(t)$ (equation [9.21]). With the assumption about adjustment costs in (9.28), this condition is

$$1+a\frac{I(t)}{\kappa(t)}=q(t),\tag{9.29}$$

which implies

$$\frac{I(t)}{\kappa(t)}=\frac{1}{a}[q(t)-1].\tag{9.30}$$

　Based on this analysis, Summers estimates various regressions of the form

$$\frac{I_t}{K_t}=c+b[q_t-1]+e_t.\tag{9.31}$$

He uses annual data for the United States for 1931–1978, and estimates all of his regressions by ordinary least squares. His measure of $q$ accounts for various features of the tax code that affect investment incentives.

　Summers's central finding is that the coefficient on $q$ is very small. Equivalently, the implied value of $a$ is very large. In his baseline specification, the coefficient on $q$ is 0.031 (with a standard error of 0.005), which implies a value of $a$ of 32. This suggests that the adjustment costs associated with a value of $I/K$ of 0.2—a high but not exceptional figure—are equal to 65 percent of the value of the firm's capital stock (see [9.28]). When Summers embeds this estimate in a larger model, he finds that the capital stock takes 10 years to move halfway to its new steady-state value in response to a shock.

　Summers's regressions should cause concern, however—and not because the results seem implausible.[13] Two related sins are committed in the formulation of the specification in (9.31). First, a residual is simply appended to an equation that is derived without one (see [9.30]). Second, there is no analysis of the sources for variation in the right-hand-side variable. With no information about the reasons for variation in the right-hand-side variable or what factors cause there to be a residual, we have no way of gauging whether the right-hand-side variable and the residual are likely to be correlated, and thus whether the coefficient estimate is likely to be biased.

> **[Note 13]**　Using the rule that one should distrust an empirical approach that yields implausible results risks discarding any findings that depart from one's priors, and thus never learning anything from empirical work. Of course, one will inevitably put *some* weight on the reasonableness of the results in evaluating an approach. For example, if Summers had found that the capital stock adjusts to a shock in a matter of nanoseconds, one could guess that something had gone wrong in his analysis (in such an extreme case, most likely a data or programming error). But nonetheless, the ideal is to derive a specification from theory, logic, auxiliary evidence, and so on, and then update one's views about the world based on the results from that specification.

　Thinking about the sources of the residual and of the variation in $q$ leads quickly to two possible reasons for downward bias in the estimate of $b$ from Summers's regression: measurement error and simultaneity. Measuring marginal $q$ (which is what the theory implies is relevant for investment) is extremely difficult; it requires estimating both the market value and the replacement cost of capital, accounting for a variety of subtle features of the tax code, and adjusting for a range of factors that could cause average and marginal $q$ to differ. To the extent that the variation in measured $q$ on the right-hand side of (9.31) is the result of measurement error, it is presumably unrelated to variation in investment. As a result, it biases estimates of the responsiveness of investment to $q$ toward zero.[14]

> **[Note 14]**　Section 1.7 presents a formal model of the effects of measurement error in the context of investigations of cross-country income convergence. If one employs that model here (so that the true relationship is $I_t/K_t=c+bq_t^{*}+e_t$ and $\hat q_t=q_t^{*}+u_t$, where $q^{*}$ is actual $q$, $\hat q$ is measured $q$, and $e$ and $u$ are mean-zero disturbances uncorrelated with each other and with $q^{*}$), one can show that the estimate of $b$ from a regression of $I/K$ on $q-1$ is biased toward zero.

　To think about simultaneity, consider what happens when $e$ in (9.31)—which captures other forces affecting desired investment—is high. Increased investment demand is likely to raise interest rates. But recall that $q$ is the present discounted value of the future marginal revenue products of capital (equation [9.24]). Thus higher interest rates reduce $q$. This means that there is likely to be negative correlation between the right-hand-side variable and the residual, and thus that the coefficient on the right-hand-side variable is again likely to be biased down.

### Cummins, Hassett, and Hubbard's Test

One way to address the problems of measurement error and simultaneity that may cause Summers's test to yield biased estimates is to find cases where most of the variation in measured $q$ comes from variations in actual $q$ that are not driven by changes in desired investment. Cummins, Hassett, and Hubbard (1994) argue that major U.S. tax reforms provide this type of variation. The tax reforms of 1962, 1971, 1982, and 1986 had very different effects on the tax benefits of different types of investment. Because the compositions of industries' capital stocks differ greatly, the result was that the reforms' effects on the after-tax cost of capital differed greatly across industries. Cummins, Hassett, and Hubbard argue that these differential impacts are so large that measurement error is likely to be small relative to the true variation in $q$ caused by the reforms. They also argue that the differential impacts were not a response to differences in investment demand across the industries, and thus that simultaneity is not a major concern.

　Motivated by these considerations, Cummins, Hassett, and Hubbard (loosely speaking) run cross-industry regressions in the tax-reform years of investment rates, not on $q$, but only on the component of the change in $q$ (defined as the ratio of the market value of capital to its after-tax cost) that is due to the tax reforms. When they do this, a typical estimate of the coefficient on $q$ is 0.5 and is fairly precisely estimated. Thus $a$ is estimated to be around 2, which implies that the adjustment costs associated with $I/K=0.2$ are about 4 percent of the value of the firm's capital stock—a much more plausible figure than the one obtained by Summers.

　There are at least two limitations to this finding. First, it is not clear whether the cross-industry results carry over to aggregate investment. One potential problem is that forces that affect aggregate investment demand are likely to affect the price of investment goods; differential effects of tax reform on different industries, in contrast, seem much less likely to cause differential changes in the prices of different investment goods. That is, external adjustment costs may be more important for aggregate than for cross-section variations in investment. And indeed, Goolsbee (1998) finds evidence of substantial rises in the price of investment goods in response to tax incentives for investment.

　Second, we will see in Section 10.3 that the funds that firms have available for investment appear to affect their investment decisions for a given $q$. But industries whose marginal cost of capital is reduced the most by tax reforms are likely to also be the ones whose tax payments are reduced the most by the reforms, and which will thus have the largest increases in the funds they have available for investment. Thus there may be positive correlation between Cummins, Hassett, and Hubbard's measure and the residual, and thus upward bias in their estimates.

## 9.7　The Effects of Uncertainty

Our analysis so far assumes that firms are certain about future profitability, interest rates, and tax policies. In practice, they face uncertainty about all of these. This section therefore introduces some of the issues raised by uncertainty.

### Uncertainty about Future Profitability

We begin with the case where there is no uncertainty about the path of the interest rate; for simplicity it is assumed to be constant. Thus the uncertainty concerns only future profitability. In this case, the value of 1 unit of capital at time $t$ is given by

$$q(t)=\int_{\tau=t}^{\infty}e^{-r(\tau-t)}E_t[\pi(K(\tau))]\,d\tau.\tag{9.32}$$

(see [9.24]).

　This expression can be used to find how $q$ is expected to evolve over time. Since (9.32) holds at all times, it implies that the expectation as of time $t$ of $q$ at some later time, $t+\Delta t$, is given by

$$\begin{aligned}E_t[q(t+\Delta t)] &= E_t\left[\int_{\tau=t+\Delta t}^{\infty}e^{-r[\tau-(t+\Delta t)]}E_{t+\Delta t}[\pi(K(\tau))]\,d\tau\right]\\ &= \int_{\tau=t+\Delta t}^{\infty}e^{-r[\tau-(t+\Delta t)]}E_t[\pi(K(\tau))]\,d\tau,\end{aligned}\tag{9.33}$$

where the second line uses the fact that the law of iterated projections implies that $E_t[E_{t+\Delta t}[\pi(K(\tau))]]$ is just $E_t[\pi(K(\tau))]$. Differentiating (9.33) with respect to $\Delta t$ and evaluating the resulting expression at $\Delta t=0$ gives us

$$E_t[\dot q(t)]=rq(t)-\pi(K(t)).\tag{9.34}$$

Except for the presence of the expectations term, this expression is identical to the equation for $\dot q$ in the model with certainty (see [9.26]).

　As before, each firm invests to the point where the cost of acquiring new capital equals the market value of capital. Thus equation (9.25), $\dot K(t)=f(q(t))$, continues to hold.

　Our analysis so far appears to imply that uncertainty has no effect on investment: firms invest as long as the value of new capital exceeds the cost of acquiring it, and the value of that capital depends only on its expected payoffs. But this analysis neglects the fact that it is not strictly correct to assume that there is exogenous uncertainty about the future values of $\pi(K)$. Since the path of $K$ is determined within the model, what can be taken as exogenous is uncertainty about the position of the $\pi(\bullet)$ function; the combination of that uncertainty and firms' behavior then determines uncertainty about the values of $\pi(K)$.

　In one natural baseline case, this subtlety proves to be unimportant: if $\pi(\bullet)$ is linear and $C(\bullet)$ is quadratic and if the uncertainty concerns the intercept of the $\pi(\bullet)$ function, then the uncertainty does not affect investment. That is, one can show that in this case, investment at any time is the same as it is if the future values of the intercept of the $\pi(\bullet)$ function are certain to equal their expected values (see Problems 9.11 and 9.12). But if these assumptions do not hold, the distinction between uncertainty about future values of $\pi(K)$ and future positions of the $\pi(\bullet)$ function is relevant.

### An Example

Even in our baseline case, news about future profitability and the resolution of uncertainty about future profitability affect investment by affecting expectations of the mean of the intercept of the $\pi(\bullet)$ function. To see this, suppose that $\pi(\bullet)$ is linear and $C(\bullet)$ is quadratic, and that initially the $\pi(\bullet)$ function is constant and the economy is in long-run equilibrium. At some date, which we normalize to time 0, it becomes known that the government is considering a change in the tax code that would raise the intercept of the $\pi(\bullet)$ function. The proposal will be voted on at time $T$, and it has a 50 percent chance of passing. There is no other source of uncertainty.

　The effects of this development are shown in Figure 9.10. The figure shows the $\dot K=0$ locus and the $\dot q=0$ loci and the saddle paths with the initial $\pi(\bullet)$ function and the potential new, higher function. Given our assumptions, all these loci are straight lines (see Problem 9.11). Initially, $K$ and $q$ are at Point E. After the proposal is voted on, they will move along the appropriate saddle path to the relevant long-run equilibrium (Point E′ if the proposal is passed, E if it is defeated). There cannot be an expected capital gain or loss at the time the proposal is voted on. Thus, since the proposal has a 50 percent chance of passing, $q$ must be midway vertically between the two saddle paths at the time of the vote; that is, it must be on the dotted line in the figure. Finally, before the vote the dynamics of $K$ and $q$ are given by (9.34) and (9.25) with the initial $\pi(\bullet)$ function and no uncertainty about $\dot q$.

![FIGURE 9.10](../images/chapter9/fig9-10-uncertainty-symmetric-costs.png)

*FIGURE 9.10　The effects of uncertainty about future tax policy when adjustment costs are symmetric*

　Thus at the time it becomes known that the government is considering the proposal, $q$ jumps up to the point such that the dynamics of $K$ and $q$ carry them to the dotted line at time $T$. $q$ then jumps up or down depending on the outcome of the vote, and $K$ and $q$ then converge to the relevant long-run equilibrium.

### Irreversible Investment

If $\pi(\bullet)$ is not linear or $C(\bullet)$ is not quadratic, uncertainty about the $\pi(\bullet)$ function can affect expectations of future values of $\pi(K)$, and thus can affect current investment. Suppose, for example, that it is more costly for firms to reduce their capital stocks than to increase them. Then if $\pi(\bullet)$ shifts up, the economy-wide capital stock will rise rapidly, and so the increase in $\pi(K)$ will be brief; but if $\pi(\bullet)$ shifts down, $K$ will fall only slowly, and so the decrease in $\pi(K)$ will be long-lasting. Thus with asymmetry in adjustment costs, uncertainty about the position of the profit function reduces expectations of future profitability, and thus reduces investment.

　This type of asymmetry in adjustment costs means that investment is somewhat *irreversible*: it is easier to increase the capital stock than to reverse the increase. In the phase diagram, irreversibility causes the saddle path to be curved. If $K$ exceeds its long-run equilibrium value, it falls only slowly; thus profits are depressed for an extended period, and so $q$ is much less than 1. If $K$ is less than its long-run equilibrium value, on the other hand, it rises rapidly, and so $q$ is only slightly more than 1.

　To see the effects of irreversibility, consider our previous example, but now with the assumption that the costs of adjusting the capital stock are asymmetric. This situation is analyzed in Figure 9.11. As before, at the time the proposal is voted on, $q$ must be midway vertically between the two saddle paths, and again the dynamics of $K$ and $q$ before the vote are given by (9.34) and (9.25) with the initial $\pi(\bullet)$ function and no uncertainty about $\dot q$.

![FIGURE 9.11](../images/chapter9/fig9-11-uncertainty-asymmetric-costs.png)

*FIGURE 9.11　The effects of uncertainty about future tax policy when adjustment costs are asymmetric*

　Thus, as before, when it becomes known that the government is considering the proposal, $q$ jumps up to the point such that the dynamics of $K$ and $q$ carry them to the dashed line at time $T$. As the figure shows, however, the asymmetry of the adjustment costs causes this jump to be smaller than it is under symmetric costs. The fact that it is costly to reduce capital holdings means that if firms build up large capital stocks before the vote and the proposal is then defeated, the fact that it is hard to reverse the increase causes $q$ to be quite low. This acts to reduce the value of capital before the vote, and thus reduces investment. Intuitively, when investment is irreversible, there is an *option value* to waiting rather than investing. If a firm does not invest, it retains the possibility of keeping its capital stock low; if it invests, on the other hand, it commits itself to a high capital stock.

### Uncertainty about Discount Factors

Firms are uncertain not only about what their future profits will be, but also about how those payoffs will be valued. To see the effects of this uncertainty, suppose the firm is owned by a representative consumer. As we saw in Section 8.5, the consumer values future payoffs not according to a constant interest rate, but according to the marginal utility of consumption. The discounted marginal utility of consumption at time $\tau$, relative to the marginal utility of consumption at $t$, is $e^{-\rho(\tau-t)}u'(C(\tau))/u'(C(t))$, where $\rho$ is the consumer's discount rate, $u(\bullet)$ is the instantaneous utility function, and $C$ is consumption (see equation [8.49]). Thus our expression for the value of a unit of capital, (9.32), becomes

$$q(t)=\int_{\tau=t}^{\infty}e^{-\rho(\tau-t)}E_t\left[\frac{u'(C(\tau))}{u'(C(t))}\pi(K(\tau))\right]\,d\tau.\tag{9.35}$$

　As Craine (1989) emphasizes, (9.35) implies that the impact of a project's riskiness on investment in the project depends on the same considerations that determine the impact of assets' riskiness on their values in the consumption CAPM. Idiosyncratic risk—that is, randomness in $\pi(K)$ that is uncorrelated with $u'(C)$—has no impact on the market value of capital, and thus no impact on investment. But uncertainty that is positively correlated with aggregate risk—that is, positive correlation of $\pi(K)$ and $C$, and thus negative correlation of $\pi(K)$ and $u'(C)$—lowers the value of capital and hence reduces investment. And uncertainty that is negatively correlated with aggregate risk raises investment.

## 9.8　Kinked and Fixed Adjustment Costs

The previous section considers a simple form of partial irreversibility of investment. Realistically, however, adjustment costs are almost certainly more complicated than just being asymmetric around $I=0$. One possibility is that the marginal costs of both the first unit of investment and the first unit of disinvestment are strictly positive. This could arise if there are transaction costs associated with both buying and selling capital. In this case, $C(I)$ is kinked at $I=0$. An even larger departure from smooth adjustment costs arises if there is a fixed cost to undertaking any nonzero amount of investment. In this case, $C(I)$ is not just kinked at $I=0$, but discontinuous.

### Kinked Costs

A kinked adjustment-cost function is shown in Figure 9.12. In the case shown, the adjustment cost for the first unit of positive investment, which we will denote $c^{+}$, is less than the adjustment cost for the first unit of disinvestment, $c^{-}$.

![FIGURE 9.12](../images/chapter9/fig9-12-kinked-adjustment-costs.png)

*FIGURE 9.12　Kinked adjustment costs*

　It is straightforward to modify our phase-diagram analysis to incorporate kinked adjustment costs. To do this, start by noting that firms neither invest nor disinvest when $1-c^{-}\le q(t)\le 1+c^{+}$ (Abel and Eberly, 1994). Thus there is a range of values of $q$ for which $\dot K=0$. In terms of the phase diagram, this means that the $\dot K=0$ line at $q=1$ in the model with smooth adjustment costs is replaced by the area from $q=1-c^{-}$ to $q=1+c^{+}$. This is shown in Figure 9.13.

![FIGURE 9.13](../images/chapter9/fig9-13-phase-diagram-kinked-costs.png)

*FIGURE 9.13　The phase diagram with kinked adjustment costs*

　Recall that equation (9.26) for $\dot q$, $\dot q(t)=rq(t)-\pi(K(t))$, is simply a consistency requirement for how firms value capital over time. Thus assuming a more complicated form for adjustment costs does not change this condition. The $\dot q=0$ locus is therefore the same as before; this is also shown in Figure 9.13.

　Let $K_1$ denote the value of $K$ where the $\dot q=0$ locus crosses into the $\dot K=0$ region, and $K_2$ the level of $K$ where it leaves. If the initial value of $K$, $K(0)$, is less than $K_1$, then $q(0)$ exceeds $1+c^{+}$. There is positive investment, and the economy moves down the saddle path until $K=K_1$ and $q=1+c^{+}$; this is Point $E^{+}$ in the diagram. Similarly, if $K(0)$ exceeds $K_2$, there is disinvestment, and the economy converges to Point $E^{-}$. And if $K(0)$ is between $K_1$ and $K_2$, there is neither investment nor disinvestment, and $K$ remains constant at $K(0)$. Thus the long-run equilibria are the points on the $\dot q=0$ locus from $E^{+}$ to $E^{-}$.

　Finally, the fact that $\dot q$ is zero when $K=K_1$ or $K=K_2$ allows us to characterize $K_1$ and $K_2$ in terms of the profit function. The expression for $\dot q$, $\dot q(t)=rq(t)-\pi(K(t))$, implies that when $\dot q$ is zero, $q$ equals $\pi(K)/r$. Thus $K_1$ satisfies $\pi(K_1)/r=1+c^{+}$, and $K_2$ satisfies $\pi(K_2)/r=1-c^{-}$. Similarly, the fact that $\dot q=0$ when $K$ is between $K_1$ and $K_2$ implies that if $K(0)$ is in this range, $q$ equals $\pi(K(0))/r$.

### Fixed Costs

If there is a fixed cost to any nonzero quantity of investment, the adjustment-cost function is discontinuous. One might expect this to make the model very difficult to analyze: with a fixed cost, a small change in a firm's environment can cause a discrete change in its behavior. It turns out, however, that in a natural baseline case fixed costs do not greatly complicate the analysis of aggregate investment. Specifically, we will focus on the case where there are constant returns to scale in the adjustment costs. This assumption implies that the division of the aggregate capital stock among firms is irrelevant, and thus that we do not have to keep track of each firm's capital.

　When there are fixed costs, adjustment costs per unit of investment are nonmonotonic in investment. The fixed costs act to make this ratio decreasing in investment at low positive levels of investment. But the remaining component of adjustment costs (which we assume continue to satisfy $C'(I)>0$ for $I>0$, $C'(I)<0$ for $I<0$, and $C''(I)>0$) act to make this ratio increasing at high positive levels of investment.

　Suppose, for example, that adjustment costs consist of a fixed cost and a quadratic component:

$$\frac{C(I,\kappa)}{\kappa}=\begin{cases}F+\frac{1}{2}a\left(\frac{I}{\kappa}\right)^{2} & \text{if }I\neq 0\\ 0 & \text{if }I=0,\end{cases}\tag{9.36}$$

where $F>0$, $a>0$. (As in equation [9.28], the $\kappa$ terms ensure constant returns to scale. Doubling $I$ and $\kappa$ leaves $C(I,\kappa)/\kappa$ unchanged, and so doubles $C(I,\kappa)$.) Equation (9.36) implies that adjustment costs per unit of investment (both expressed relative to the firm's capital stock) are

$$\frac{C(I,\kappa)/\kappa}{I/\kappa}=\frac{F}{I/\kappa}+\frac{1}{2}a\left(\frac{I}{\kappa}\right)\quad\text{if }I\neq 0.\tag{9.37}$$

As Figure 9.14 shows, this ratio is first decreasing and then increasing in the investment rate, $I/\kappa$.

![FIGURE 9.14](../images/chapter9/fig9-14-unit-costs-with-fixed-costs.png)

*FIGURE 9.14　Adjustment costs per unit of investment in the presence of fixed costs*

　A firm's value is linear in its investment: each unit of investment the firm undertakes at time $t$ raises its value by $q(t)$. As a result, the firm never chooses a level of investment in the range where $[C(I,\kappa)/\kappa]/(I/\kappa)$ is decreasing. If a quantity of investment in that range is profitable (in the sense that the increase in the firm's value, $q(t)I(t)$, is greater than the purchase costs of the capital plus the adjustment costs), a slightly higher level of investment is even more profitable. Thus, each firm acts as if it has a minimum investment rate (the level $(I/\kappa)_0$ in the diagram) and a minimum cost per unit of investment ($C_0$ in the diagram).

　Recall, however, that there are many firms. As a result, for the economy as a whole there is no minimum level of investment. There can be aggregate investment at a rate less than $(I/\kappa)_0$ at a cost per unit of investment of $C_0$; all that is needed is for some firms to invest at rate $(I/\kappa)_0$. Thus the aggregate economy does not behave as though there are fixed adjustment costs. Instead, it behaves as though the first unit of investment has strictly positive adjustment costs and the adjustment costs per unit of investment are constant over some range. And the same is true of disinvestment. The aggregate implications of fixed adjustment costs in this case are therefore similar to those of kinked costs.

　Fixed costs (and kinked costs) have potentially more interesting implications when firms are heterogeneous and there is uncertainty. One type of heterogeneity that has received a great deal of attention is the production of differentiated goods. Introducing such imperfect competition leads to two important departures from the models we have been analyzing. First, it means that not just the aggregate capital stock but its composition among firms matters for outcomes. Second, and closely related, it makes each firm's profits concave rather than linear in its capital stock, as increased output of its product drives down its relative price. One consequence is therefore that heterogeneity eliminates the simple force in the model we have been considering that makes fixed costs unimportant to aggregate investment. The issue of whether fixed costs have important effects in such settings is a subject of active research and debate. More generally, current research is examining a variety of aspects of the interactions of heterogeneity, complex forms of adjustment costs, and uncertainty and their implications for the behavior of investment.[15]

> **[Note 15]**　See, for example, Veracierto (2002); Cooper and Haltiwanger (2006); Gourio and Kashyap (2007); Khan and Thomas (2008); Bachmann, Caballero, and Engel (2013); and House (2014).

## Problems

**9.1.** Consider a firm that produces output using a Cobb–Douglas combination of capital and labor: $Y=K^{\alpha}L^{1-\alpha}$, $0<\alpha<1$. Suppose that the firm's price is fixed in the short run; thus it takes both the price of its product, $P$, and the quantity, $Y$, as given. Input markets are competitive; thus the firm takes the wage, $W$, and the rental price of capital, $r_K$, as given.

　(a) What is the firm's choice of $L$ given $P$, $Y$, $W$, and $K$?

　(b) Given this choice of $L$, what are profits as a function of $P$, $Y$, $W$, and $K$?

　(c) Find the first-order condition for the profit-maximizing choice of $K$. Is the second-order condition satisfied?

　(d) Solve the first-order condition in part (c) for $K$ as a function of $P$, $Y$, $W$, and $r_K$. How, if at all, do changes in each of these variables affect $K$?

**9.2.** Corporations in the United States are allowed to subtract depreciation allowances from their taxable income. The depreciation allowances are based on the purchase price of the capital; a corporation that buys a new capital good at time $t$ can deduct fraction $D(s)$ of the purchase price from its taxable income at time $t+s$. Depreciation allowances often take the form of *straight-line depreciation*: $D(s)$ equals $1/T$ for $s\in[0,T]$, and equals 0 for $s>T$, where $T$ is the *tax life* of the capital good.

　(a) Assume straight-line depreciation. If the marginal corporate income tax rate is constant at $\tau$ and the interest rate is constant at $i$, by how much does purchasing a unit of capital at a price of $P_K$ reduce the present value of the firm's corporate tax liabilities as a function of $T$, $\tau$, $i$, and $P_K$? Thus, what is the after-tax price of the capital good to the firm?

　(b) Suppose that $i=r+\pi$, and that $\pi$ increases with no change in $r$. How does this affect the after-tax price of the capital good to the firm?

**9.3.** The major feature of the tax code that affects the user cost of capital in the case of owner-occupied housing in the United States is that nominal interest payments are tax-deductible. Thus the after-tax real interest rate relevant to home ownership is $r-\tau i$, where $r$ is the pretax real interest rate, $i$ is the nominal interest rate, and $\tau$ is the marginal tax rate. In this case, how does an increase in inflation for a given $r$ affect the user cost of capital and the desired capital stock?

**9.4. Building intuition concerning the transversality condition.** Consider an individual choosing the path of $G$ to maximize $\int_{t=0}^{\infty}e^{-\rho t}\left[-\frac{a}{2}G(t)^{2}\right]dt$, $a>0$, $\rho>0$. Here $G(t)$ is the amount of garbage the individual creates at time $t$; for simplicity, we allow for the possibility that $G$ can be negative. The individual's creation of garbage affects his or her stock of trash. In particular, the stock of trash, $T$, evolves according to $T(0)=0$, $\dot{T}(t)=G(t)$.

　(a) Prove—using as little math as possible—that the utility-maximizing path is $G(t)=0$ for all $t$.

　(b) Suppose we want to analyze this problem using the calculus of variations. Let $G$ be the control variable and $T$ the state variable, and let $\mu$ denote the costate variable. What is the current-value Hamiltonian?

　(c) Find the conditions for optimality other than the transversality condition. Describe the paths of $G$ that satisfy those conditions.

　(d) What is the transversality condition? Show that it rules out all but one of the paths you found in part (c), and that the one remaining path is the one that you showed in part (a) to be optimal: $G(t)=0$ for all $t$.

　(e) Explain in a sentence or two why the solutions in (c) other than $G(t)=0$ for all $t$ look as if they are utility-maximizing if one does not consider the transversality condition, and why the transversality condition rules them out.

**9.5. Using the calculus of variations to solve the social planner's problem in the Ramsey model.** Consider the social planner's problem that we analyzed in Section 2.4: the planner wants to maximize $\int_{t=0}^{\infty}e^{-\beta t}[c(t)^{1-\theta}/(1-\theta)]dt$ subject to $\dot{k}(t)=f(k(t))-c(t)-(n+g)k(t)$.

　(a) What is the current-value Hamiltonian? What variables are the control variable, the state variable, and the costate variable?

　(b) Find the three conditions that characterize optimal behavior analogous to equations (9.21), (9.22), and (9.23) in Section 9.2.

　(c) Show that the first two conditions in part (b), together with the fact that $f'(k(t))=r(t)$, imply the Euler equation (equation [9.20]).

　(d) Let $\mu$ denote the costate variable. Show that $[\dot{\mu}(t)/\mu(t)]-\beta=(n+g)-r(t)$, and thus that $e^{-\beta t}\mu(t)$ is proportional to $e^{-R(t)}e^{(n+g)t}$. Show that this implies that the transversality condition in part (b) holds if and only if the budget constraint, equation (2.16), holds with equality.

**9.6. Using the calculus of variations to find the socially optimal allocation in the Romer model.** Consider the Romer model of Section 3.5. For simplicity, neglect the constraint that $L_A$ cannot be negative. Set up the problem of choosing the path of $L_A(t)$ to maximize the lifetime utility of the representative individual. What is the control variable? What is the state variable? What is the current-value Hamiltonian? Find the conditions that characterize the optimum. Is there an allocation where $L_A(t)$ is constant that satisfies those conditions? If so, what is the constant value of $L_A$? If not, why not?

**9.7.** Consider the model of investment in Sections 9.2–9.5. Describe the effects of each of the following changes on the $\dot{K}=0$ and $\dot{q}=0$ loci, on $K$ and $q$ at the time of the change, and on their behavior over time. In each case, assume that $K$ and $q$ are initially at their long-run equilibrium values.

　(a) A war destroys half of the capital stock.

　(b) The government taxes returns from owning firms at rate $\tau$ (so that a firm's profits per unit of capital for a given aggregate capital stock are $(1-\tau)\pi(K(t))$ rather than $\pi(K(t))$).

　(c) The government taxes investment. Specifically, firms pay the government $\gamma$ for each unit of capital they acquire, and receive a subsidy of $\gamma$ for each unit of disinvestment.

**9.8.** Consider the model of investment in Sections 9.2–9.5. Suppose it becomes known at some date that there will be a one-time capital levy. Specifically, capital holders will be taxed an amount equal to fraction $f$ of the value of their capital holdings at some time in the future, time $T$. Assume the economy is initially in long-run equilibrium. What happens at the time of this news? How do $K$ and $q$ behave between the time of the news and the time the levy is imposed? What happens to $K$ and $q$ at the time of the levy? How do they behave thereafter? (Hint: Is $q$ anticipated to change discontinuously at the time of the levy?)

**9.9. A model of the housing market.** (Poterba, 1984.) Let $H$ denote the stock of housing, $I$ the rate of investment, $p_H$ the real price of housing, and $R$ the rent. Assume that $I$ is increasing in $p_H$, so that $I=I(p_H)$, with $I'(\bullet)>0$, and that $\dot{H}=I-\delta H$. Assume also that the rent is a decreasing function of $H$: $R=R(H)$, $R'(\bullet)<0$. Finally, assume that rental income plus capital gains must equal the exogenous required rate of return, $r$: $(R+\dot{p}_H)/p_H=r$.

　(a) Sketch the set of points in $(H,p_H)$ space such that $\dot{H}=0$. Sketch the set of points such that $\dot{p}_H=0$.

　(b) What are the dynamics of $H$ and $p_H$ in each region of the resulting diagram? Sketch the saddle path.

　(c) Suppose the market is initially in long-run equilibrium, and that there is an unexpected permanent increase in $r$. What happens to $H$ and $p_H$ at the time of the change? How do $H$, $p_H$, $I$, and $R$ behave over time following the change?

　(d) Suppose the market is initially in long-run equilibrium, and that it becomes known that there will be a permanent increase in $r$ time $T$ in the future. What happens to $H$ and $p_H$ at the time of the news? How do $H$, $p_H$, $I$, and $R$ behave between the time of the news and the time of the increase? What happens to them when the increase occurs? How do they behave after the increase?

　(e) Are adjustment costs internal or external in this model? Explain.

　(f) Why is the $\dot{H}=0$ locus not horizontal in this model?

**9.10.** Suppose the costs of adjustment exhibit constant returns in $\dot{\kappa}$ and $\kappa$. Specifically, suppose they are given by $C(\dot{\kappa}/\kappa)\kappa$, where $C(0)=0$, $C'(0)=0$, $C''(\bullet)>0$. In addition, suppose capital depreciates at rate $\delta$; thus $\dot{\kappa}(t)=I(t)-\delta\kappa(t)$. Consider the representative firm's maximization problem.

　(a) What is the current-value Hamiltonian?

　(b) Find the three conditions that characterize optimal behavior analogous to equations (9.21), (9.22), and (9.23) in Section 9.2.

　(c) Show that the condition analogous to (9.21) implies that the growth rate of each firm's capital stock, and thus the growth rate of the aggregate capital stock, is determined by $q$. In $(K,q)$ space, what is the $\dot{K}=0$ locus?

　(d) Substitute your result in part (c) into the condition analogous to (9.22) to express $\dot{q}$ in terms of $K$ and $q$.

　(e) In $(K,q)$ space, what is the slope of the $\dot{q}=0$ locus at the point where $q=1$?

**9.11.** Suppose that $\pi(K)=a-bK$ and $C(I)=\alpha I^{2}/2$.

　(a) What is the $\dot{q}=0$ locus? What is the long-run equilibrium value of $K$?

　(b) What is the slope of the saddle path? (Hint: Use the approach in Section 2.6.)

**9.12.** Consider the model of investment under uncertainty with a constant interest rate in Section 9.7. Suppose that, as in Problem 9.10, $\pi(K)=a-bK$ and that $C(I)=\alpha I^{2}/2$. In addition, suppose that what is uncertain is future values of $a$. This problem asks you to show that it is an equilibrium for $q(t)$ and $K(t)$ to have the values at each point in time that they would if there were no uncertainty about the path of $a$. Specifically, let $\hat{q}(t+\tau,t)$ and $\hat{K}(t+\tau,t)$ be the paths $q$ and $K$ would take after time $t$ if $a(t+\tau)$ were certain to equal $E_t[a(t+\tau)]$ for all $\tau\ge 0$.

　(a) Show that if $E_t[q(t+\tau)]=\hat{q}(t+\tau,t)$ for all $\tau\ge 0$, then $E_t[K(t+\tau)]=\hat{K}(t+\tau,t)$ for all $\tau\ge 0$.

　(b) Use equation (9.32) to show that this implies that if $E_t[q(t+\tau)]=\hat{q}(t+\tau,t)$, then $q(t)=\hat{q}(t,t)$, and thus that $K(t)=N[\hat{q}(t,t)-1]/\alpha$, where $N$ is the number of firms.

**9.13.** Consider the model of investment with kinked adjustment costs in Section 9.8. Describe the effect of each of the following on the $\dot{q}=0$ locus, on the area where $\dot{K}=0$, on $q$ and $K$ at the time of the change, and on their behavior over time. In each case, assume $q$ and $K$ are initially at Point $E^{+}$ in Figure 9.13.

　(a) There is a permanent upward shift of the $\pi(\bullet)$ function.

　(b) There is a small permanent rise in the interest rate.

　(c) The cost of the first unit of positive investment, $c^{+}$, rises.

　(d) The cost of the first unit of positive investment, $c^{+}$, falls.

**9.14.** (This follows Bernanke, 1983a, and Dixit and Pindyck, 1994.) Consider a firm that is contemplating undertaking an investment with a cost of $I$. There are two periods. The investment will pay off $\pi_1$ in period 1 and $\pi_2$ in period 2. $\pi_1$ is certain, but $\pi_2$ is uncertain. The firm maximizes expected profits and, for simplicity, the interest rate is zero.

　(a) Suppose the firm's only choices are to undertake the investment in period 1 or not to undertake it at all. Under what condition will the firm undertake the investment?

　(b) Suppose the firm also has the possibility of undertaking the investment in period 2, after the value of $\pi_2$ is known; in this case the investment pays off only $\pi_2$. Is it possible for the condition in (a) to be satisfied but for the firm's expected profits to be higher if it does not invest in period 1 than if it does invest?

　(c) Define the cost of waiting as $\pi_1$, and define the benefit of waiting as $\operatorname{Prob}(\pi_2<I)E[I-\pi_2\mid\pi_2<I]$. Explain why these represent the cost and the benefit of waiting. Show that the difference in the firm's expected profits between not investing in period 1 and investing in period 1 equals the benefit of waiting minus the cost.

**9.15. The Modigliani-Miller theorem.** (Modigliani and Miller, 1958.) Consider the analysis of the effects of uncertainty about discount factors in Section 9.7. Suppose, however, that the firm finances its investment using a mix of equity and risk-free debt. Specifically, consider the financing of the marginal unit of capital. The firm issues quantity $b$ of bonds; each bond pays 1 unit of output with certainty at time $t+\tau$ for all $\tau\ge 0$. Equity holders are the residual claimant; thus they receive $\pi(K(t+\tau))-b$ at $t+\tau$ for all $\tau\ge 0$.

　(a) Let $P(t)$ denote the value of a unit of debt at $t$, and $V(t)$ the value of the equity in the marginal unit of capital. Find expressions analogous to (9.35) for $P(t)$ and $V(t)$.

　(b) How, if at all, does the division of financing between bonds and equity affect the market value of the claims on the unit of capital, $P(t)b+V(t)$? Explain intuitively.

　(c) More generally, suppose the firm finances the investment by issuing $n$ financial instruments. Let $d_i(t+\tau)$ denote the payoff to instrument $i$ at time $t+\tau$; the payoffs satisfy $d_1(t+\tau)+\cdots+d_n(t+\tau)=\pi(K(t+\tau))$, but are otherwise unrestricted. How, if at all, does the total value of the $n$ assets depend on how the total payoff is divided among the assets?

　(d) Return to the case of debt and equity finance. Suppose, however, that the firm's profits are taxed at rate $\theta$, and that interest payments are tax-deductible. Thus the payoff to bond holders is the same as before, but the payoff to equity holders at time $t+\tau$ is $(1-\theta)[\pi(K(t+\tau))-b]$. Does the result in part (b) still hold? Explain.
