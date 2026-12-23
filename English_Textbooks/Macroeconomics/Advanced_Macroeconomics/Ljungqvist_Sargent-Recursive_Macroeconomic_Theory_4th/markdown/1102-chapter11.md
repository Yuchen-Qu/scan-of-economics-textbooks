---
title: "Chapter 11 Fiscal Policies in a Growth Model"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "457-474"
printed_pages: "418-435"
transcribed: "2026-12-23"
---

### 11.10. Linear approximation

The present model is simple enough that it is very easy to apply the shooting algorithm. But for models with larger state spaces, it can be more difficult to apply the shooting algorithm. For those models, a frequently used procedure is to obtain a linear or log linear approximation around a steady state of the difference equation for capital, then to solve it to get an approximation of the dynamics in the vicinity of that steady state. The present model is a good laboratory for illustrating how to construct linear approximations. In addition to providing an easy way to approximate a solution, the method illuminates important features of the solution by partitioning it into two parts:[14] (1) a “feedback” part that portrays the transient response of the system to an initial condition $k_0$ that deviates from an asymptotic steady state, and (2) a “feedforward” part that shows the current effects of foreseen tax rates and expenditures.[15]

To obtain a linear approximation, perform the following steps:[16]

> **[Note 14]**　Hall (1971) employed linear approximations to exhibit some of this structure.
>
> **[Note 15]**　Vector autoregressions embed the consequences of both backward-looking (transient) and forward-looking (foresight) responses to government policies.
>
> **[Note 16]**　For an extensive treatment of lag operators and their uses, see Sargent (1987a).

**1. Set the government policy $z_t = \bar{z}$, a constant level. Solve $H(\bar{k}, \bar{k}, \bar{k}, \bar{z}, \bar{z}) = 0$ for a steady-state $\bar{k}$.**　

**2. Obtain a first-order Taylor series approximation around $(\bar{k}, \bar{z})$:**　

$$\begin{aligned}&H_{k_t}\left(k_t-\bar{k}\right) + H_{k_{t+1}}\left(k_{t+1}-\bar{k}\right) + H_{k_{t+2}}\left(k_{t+2}-\bar{k}\right) \\ &\quad + H_{z_t}\left(z_t-\bar{z}\right) + H_{z_{t+1}}\left(z_{t+1}-\bar{z}\right) = 0\end{aligned} \tag{11.10.1}$$

**3. Write the resulting system as**　

$$\phi_0 k_{t+2} + \phi_1 k_{t+1} + \phi_2 k_t = A_0 + A_1 z_t + A_2 z_{t+1} \tag{11.10.2}$$

or

$$\phi(L)k_{t+2} = A_0 + A_1 z_t + A_2 z_{t+1} \tag{11.10.3}$$

where $L$ is the lag operator (also called the backward shift operator) defined by $Lx_t = x_{t-1}$. Factor the characteristic polynomial on the left as

$$\phi(L) = \phi_0 + \phi_1 L + \phi_2 L^2 = \phi_0(1-\lambda_1 L)(1-\lambda_2 L). \tag{11.10.4}$$

For most of our problems, it will turn out that one of the $\lambda_i$'s exceeds unity and that the other is less than unity. We shall therefore adopt the convention that $|\lambda_1| > 1$ and $|\lambda_2| < 1$. At this point, we ask the reader to accept that the values of $\lambda_i$ split in this way. We discuss why they do so in section 11.10.2. Notice that equation (11.10.4) implies that $\phi_2 = \lambda_1\lambda_2\phi_0$. To obtain the factorization (11.10.4), we proceed as follows. Note that $(1-\lambda_i L) = -\lambda_i\left(L-\frac{1}{\lambda_i}\right)$. Thus,

$$\phi(L) = \lambda_1\lambda_2\phi_0\left(L-\frac{1}{\lambda_1}\right)\left(L-\frac{1}{\lambda_2}\right) = \phi_2\left(L-\frac{1}{\lambda_1}\right)\left(L-\frac{1}{\lambda_2}\right) \tag{11.10.5}$$

because $\phi_2 = \lambda_1\lambda_2\phi_0$. Equation (11.10.5) identifies $\frac{1}{\lambda_1}, \frac{1}{\lambda_2}$ as the zeros of the polynomial $\phi(\zeta)$, i.e., $\lambda_i = \zeta_0^{-1}$ where $\phi(\zeta_0) = 0$.[17] We want to operate on both sides of (11.10.3) with the inverse of $(1-\lambda_1 L)$, but that inverse is unstable backward (i.e., the power series $\sum_{j=0}^{\infty}\lambda_1^j L^j$ has coefficients that diverge in higher powers of $L$). Fortunately $(1-\lambda_1 L)$ has a stable inverse in the *forward* direction, i.e., in terms of the forward shift operator $L^{-1}$.[18] In particular, notice that $(1-\lambda_1 L) = -\lambda_1 L(1-\lambda_1^{-1}L^{-1})$.[19] Using this result and $\phi_2 = \lambda_1\lambda_2\phi_0$, we can rewrite $\phi(L)$ as[20]

$$\phi(L) = -\frac{1}{\lambda_2}\phi_2\left(1-\lambda_1^{-1}L^{-1}\right)(1-\lambda_2 L)L.$$

Represent equation (11.10.2) as

$$-\lambda_2^{-1}\phi_2 L\left(1-\lambda_1^{-1}L^{-1}\right)(1-\lambda_2 L)k_{t+2} = A_0 + A_1 z_t + A_2 z_{t+1}. \tag{11.10.6}$$

Operate on both sides of (11.10.6) by $-(\phi_2/\lambda_2)^{-1}(1-\lambda_1^{-1}L^{-1})^{-1}$ to get the following representation:[21]

$$(1-\lambda_2 L)k_{t+1} = \frac{-\lambda_2\phi_2^{-1}}{1-\lambda_1^{-1}L^{-1}}\left[A_0 + A_1 z_t + A_2 z_{t+1}\right]. \tag{11.10.7}$$

This concludes the procedure.

Equation (11.10.7) is our linear approximation to the equilibrium $k_t$ sequence. It can be expressed as

$$k_{t+1} = \lambda_2 k_t - \lambda_2\phi_2^{-1}\sum_{j=0}^{\infty}\left(\lambda_1\right)^{-j}\left[A_0 + A_1 z_{t+j} + A_2 z_{t+j+1}\right]. \tag{11.10.8}$$

We can summarize the process of obtaining this approximation as solving stable roots backward and unstable roots forward. Solving the unstable root forward imposes the terminal condition (11.5.3). This step corresponds to the step in the shooting algorithm that adjusts the initial investment rate to ensure that the capital stock eventually approaches the terminal steady-state capital stock.[22]

The term $\lambda_2 k_t$ is sometimes called the “feedback” part. The coefficient $\lambda_2$ measures the transient response rate, in particular, the rate at which capital returns to a steady state when it starts away from it. The remaining terms on the right side of (11.10.8) are sometimes called the “feedforward” parts. They depend on the infinite future of the exogenous $z_t$ (which for us contain the components of government policy) and measure the effect on the current capital stock $k_t$ of perfectly foreseen paths of fiscal policy. The decay parameter $\lambda_1^{-1}$ measures the rate at which expectations of future fiscal policies are discounted in terms of their effects on current investment decisions. To a linear approximation, every rational expectations model has embedded within it both feedforward and feedback parts. The decay parameters $\lambda_2$ and $\lambda_1^{-1}$ of the feedback and feedforward parts are determined by the roots of the characteristic polynomial. Equation (11.10.8) thus neatly exhibits the mixture of the pure foresight and the pure transient responses that are reflected in our examples in Figures 11.9.1 through 11.9.5. The feedback part captures the purely transient response and the feedforward part captures the perfect foresight component.

> **[Note 17]**　The Matlab roots command roots(phi) finds zeros of polynomials, but you must arrange the polynomial as $\phi = [\,\phi_2\ \ \phi_1\ \ \phi_0\,]$.
>
> **[Note 18]**　See appendix A of chapter 2.
>
> **[Note 19]**　Notice that $(1-\lambda_1 L)^{-1} = -\lambda_1^{-1}L^{-1}\sum_{j=0}^{\infty}\lambda_1^{-j}L^{-j}$.
>
> **[Note 20]**　Justifications for these steps are described at length in Sargent (1987a) and with rigor in Gabel and Roberts (1973).
>
> **[Note 21]**　We have thus solved the stable root backward and the unstable root forward.
>
> **[Note 22]**　The invariant subspace methods described in chapter 5 are also all about solving stable roots backward and unstable roots forward.

#### 11.10.1. Relationship between the $\lambda_i$'s

It is a remarkable fact that if an equilibrium solves a planning problem, then the roots are linked by $\lambda_1 = \frac{1}{\beta\lambda_2}$, where $\beta \in (0,1)$ is the planner's discount factor.[23] In this case, the feedforward decay rate $\lambda_1^{-1} = \beta\lambda_2$. Therefore, when the equilibrium allocation solves a planning problem, one of the $\lambda_i$'s is less than $\frac{1}{\sqrt{\beta}}$ and the other exceeds $\frac{1}{\sqrt{\beta}}$ (this follows because $\lambda_1\lambda_2 = \frac{1}{\beta}$).[24] From this it follows that one of the $\lambda_i$'s, say $\lambda_1$, satisfies $\lambda_1 > \frac{1}{\sqrt{\beta}} > 1$ and the other $\lambda_i$, say $\lambda_2$ satisfies $\lambda_2 < \frac{1}{\sqrt{\beta}}$. Thus, for $\beta$ close to 1, the condition $\lambda_1\lambda_2 = \frac{1}{\beta}$ almost implies our earlier assumption that $\lambda_1\lambda_2 = 1$, but not quite. Having $\lambda_2 < \frac{1}{\sqrt{\beta}}$ is sufficient to allow our linear approximation for $k_t$ to satisfy $\sum_{t=0}^{\infty}\beta^t k_t^2 < +\infty$ for all $z_t$ sequences that satisfy $\sum_{t=0}^{\infty}\beta^t z_t\cdot z_t < +\infty$.

A relationship between the feedforward and feedback decay rates appears evident in the experiments depicted in Figure 11.9.2. In particular, when the utility curvature parameter $\gamma = 2$, the rates at which future events are discounted in influencing outcomes before $t = 10$ and the rates of convergence back to steady state after $t = 10$ are both lower than when $\gamma = .2$.

> **[Note 23]**　See Sargent (1987a, chap. XI) for a discussion.
>
> **[Note 24]**　Notice that this means that the solution (11.10.8) remains valid for those divergent $z_t$ processes, provided that they satisfy $\sum_{t=0}^{\infty}\beta^t z_{jt}^2 < +\infty$.

#### 11.10.2. Conditions for existence and uniqueness

For equilibrium allocations that do not solve planning problems, it ceases to be true that $\lambda_1\lambda_2 = \frac{1}{\beta}$. In this case, the location of the zeros of the characteristic polynomial can be used to assess the existence and uniqueness of an equilibrium up to a linear approximation. If both $\lambda_i$'s exceed $\frac{1}{\sqrt{\beta}}$, there exists no equilibrium allocation for which $\sum_{t=0}^{\infty}\beta^t k_t^2 < \infty$. If both $\lambda_i$'s are less than $\frac{1}{\sqrt{\beta}}$, there exists a continuum of equilibria that satisfy that inequality. If the $\lambda_i$'s split, with one exceeding and the other being less than $\frac{1}{\sqrt{\beta}}$, there exists a unique equilibrium.

#### 11.10.3. Once-and-for-all jumps

Next we specialize (11.10.7) to capture some examples of foreseen policy changes that we have studied above. Consider the special case treated by Hall (1971) in which the $j$th component of $z_t$ follows the path

$$z_{jt} = \begin{cases} 0 & \text{if } t \leq T-1 \\ \bar{z}_j & \text{if } t \geq T \end{cases} \tag{11.10.9}$$

We define

$$v_t \equiv \sum_{i=0}^{\infty}\lambda_1^{-i}z_{t+i,j} = \begin{cases} \frac{\left(\frac{1}{\lambda_1}\right)^{T-t}\bar{z}_j}{1-\left(\frac{1}{\lambda_1}\right)} & \text{if } t \leq T \\ \frac{1}{1-\left(\frac{1}{\lambda_1}\right)}\bar{z}_j & \text{if } t \geq T \end{cases} \tag{11.10.10}$$

$$h_t \equiv \sum_{i=0}^{\infty}\left(\frac{1}{\lambda_1}\right)^{i}z_{t+i+1,j} = \begin{cases} \frac{\left(\frac{1}{\lambda_1}\right)^{T-(t+1)}\bar{z}_j}{1-\left(\frac{1}{\lambda_1}\right)} & \text{if } t \leq T-1 \\ \frac{1}{1-\left(\frac{1}{\lambda_1}\right)}\bar{z}_j & \text{if } t \geq T-1. \end{cases} \tag{11.10.11}$$

Using these formulas, let the vector $z_t$ follow the path

$$z_t = \begin{cases} 0 & \text{if } t \leq T-1 \\ \bar{z} & \text{if } t \geq T \end{cases}$$

where $\bar{z}$ is a vector of constants. Then applying (11.10.10) and (11.10.11) to (11.10.7) gives the formulas

$$k_{t+1} = \begin{cases} \lambda_2 k_t - \frac{(\phi_0\lambda_1)^{-1}A_0}{1-\left(\frac{1}{\lambda_1}\right)} - \frac{(\phi_0\lambda_1)^{-1}\left(\frac{1}{\lambda_1}\right)^{T-t}}{1-\left(\frac{1}{\lambda_1}\right)}(A_1 + A_2\lambda_1)\bar{z} & \text{if } t \leq T-1 \\ \lambda_2 k_t - \frac{(\phi_0\lambda_1)^{-1}}{1-\left(\frac{1}{\lambda_1}\right)}\left[A_0 + (A_1 + A_2)\bar{z}\right] & \text{if } t \geq T. \end{cases}$$

#### 11.10.4. Simplification of formulas

These formulas can be simultaneously generalized and simplified by using the following trick. Let $z_t$ be governed by the state-space system

$$\bar{x}_{t+1} = A_x\bar{x}_t \tag{11.10.12a}$$

$$z_t = G_z\bar{x}_t, \tag{11.10.12b}$$

with initial condition $\bar{x}_0$ given. In chapter 2, we saw that many finite-dimensional linear time series models could be represented in this form, so that we are accommodating a large class of tax and expenditure processes. Then notice that

$$\left(\frac{A_1}{1-\lambda_1^{-1}L^{-1}}\right)z_t = A_1 G_z\left(I-\lambda_1^{-1}A_x\right)^{-1}\bar{x}_t \tag{11.10.13a}$$

$$\left(\frac{A_2}{1-\lambda_1^{-1}L^{-1}}\right)z_{t+1} = A_2 G_z\left(I-\lambda_1^{-1}A_x\right)^{-1}A_x\bar{x}_t \tag{11.10.13b}$$

Substituting these expressions into (11.10.8) gives

$$\begin{aligned}k_{t+1} =\,& \lambda_2 k_t - \lambda_2\phi_2^{-1}\left[(1-\lambda_1^{-1})^{-1}A_0 + A_1 G_z(I-\lambda_1^{-1}A_x)^{-1}\bar{x}_t\right. \\ &\left. + A_2 G_z(I-\lambda_1^{-1}A_x)^{-1}A_x\bar{x}_t\right].\end{aligned} \tag{11.10.13c}$$

Taken together, system (11.10.13) gives a complete description of the joint evolution of the exogenous state variables $\bar{x}_t$ driving $z_t$ (our government policy variables) and the capital stock. System (11.10.13) concisely displays the cross-equation restrictions that are the hallmark of rational expectations models: nonlinear functions of the parameter occurring in $G_z, A_x$ in the law of motion for the exogenous processes appear in the equilibrium representation (11.10.13c) for the endogenous state variables.

We can easily use the state space system (11.10.13) to capture the special case (11.10.9). In particular, to portray $\bar{x}_{j,t+1} = \bar{x}_{j+1,t}$, set the $T\times T$ matrix $A$ to be

$$A = \begin{bmatrix} 0_{T-1\times 1} & I_{T-1\times T-1} \\ 0_{1\times T-1} & 1 \end{bmatrix} \tag{11.10.14}$$

and take the initial condition $\bar{x}_0 = [\,0\ \ 0\ \ \cdots\ \ 0\ \ 1\,]'$. To represent an element of $z_t$ that jumps once and for all from 0 to $\bar{z}_j$ at $T = 0$, set the $j$th component of $G_z$ equal to $G_{zj} = [\,\bar{z}_j\ \ 0\cdots\ \ 0\,]$.

#### 11.10.5. A one-time pulse

We can modify the transition matrix (11.10.14) to model a one-time pulse in a component of $z_t$ that occurs at and only at $t = T$. To do this, we simply set

$$A = \begin{bmatrix} 0_{T-1\times 1} & I_{T-1\times T-1} \\ 0_{1\times T-1} & 0 \end{bmatrix}. \tag{11.10.15}$$

#### 11.10.6. Convergence rates and anticipation rates

Equation (11.10.8) shows that up to a linear approximation, the feedback coefficient $\lambda_2$ equals the geometric rate at which the model returns to a steady state after a transient displacement away from a steady state. For our benchmark values of our other parameters $\delta = .2, \beta = .95, \alpha = .33$ and all distorting taxes set to zero, we can compute that $\lambda_2$ is the following function of the utility curvature parameter $\gamma$ that appears in $u(c) = (1-\gamma)^{-1}c^{1-\gamma}$:[25]

$$\lambda_2 = \frac{\gamma}{a_1\gamma^{-1} + a_2 + a_3\left(\gamma^{-1} + a_4\gamma^{-2} + a_5\right)^{\frac{1}{2}}} \tag{11.10.16}$$

where $a_1 = .975, a_2 = .0329, a_3 = .0642, a_4 = .00063, a_5 = .0011$. Figure 11.10.1 plots this function. When $\gamma = 0$, the period utility function is linear and the household's willingness to substitute consumption over time is unlimited. In this case, $\lambda_2 = 0$, which means that in response to a perturbation of the capital stock away from a steady state, the return to a steady state is immediate.

> **[Note 25]**　We used the Matlab symbolic toolkit to compute this expression.

![Figure 11.10.1](../images/chapter11/fig11-10-1-feedback-lambda2-gamma.png)

*Figure 11.10.1: Feedback coefficient $\lambda_2$ as a function $\gamma$, evaluated at $\alpha=.33$, $\beta=.95$, $\delta=.2$, $g=.2$.*

Furthermore, as mentioned above, because there are no distorting taxes in the initial steady state, we know that $\lambda_1 = \frac{1}{\beta\lambda_2}$, so that according to (11.10.8), the feedforward response to future $z$'s is a discounted sum that decays at rate $\beta\lambda_2$. Thus, when $\gamma = 0$, anticipations of future $z$'s have no effect on current $k$. This is the other side of the coin of the immediate adjustment associated with the feedback part.

As the curvature parameter $\gamma$ increases, $\lambda_2$ increases, more rapidly at first, more slowly later. As $\gamma$ increases, the household values a smooth consumption path more and more highly. Higher values of $\gamma$ impart to the equilibrium capital sequence both a more sluggish feedback response and a feedforward response that puts relatively more weight on prospective values of the $z$'s in the more distant future.

#### 11.10.7. A remark about accuracy: Euler equation errors

It is important to estimate the accuracy of approximations. One simple diagnostic tool is to take a candidate solution for a sequence $c_t, k_{t+1}$, substitute them into the two Euler equations (11.12.1) and (11.12.2), and call the deviations between the left sides and the right sides the Euler equation errors.[26] An accurate method makes these errors small.[27]

> **[Note 26]**　For more about this method, see Den Haan and Marcet (1994) and Judd (1998).
>
> **[Note 27]**　Calculating Euler equation errors, but for a different purpose, goes back a long time. In chapter 2 of *The General Theory of Interest, Prices, and Money*, John Maynard Keynes noted that plugging in data (not a candidate simulation) into (11.12.2) gives big residuals. Keynes therefore assumed that (11.12.2) does not hold (“workers are off their labor supply curve”).

### 11.11. Growth

It is straightforward to alter the model to allow for exogenous growth. We modify the production function to be

$$Y_t = F(K_t, A_t n_t) \tag{11.11.1}$$

where $Y_t$ is aggregate output, $N_t$ is total employment, $A_t$ is labor-augmenting technical change, and $F(K, AN)$ is the same linearly homogeneous production function as before. We assume that $A_t$ follows the process

$$A_{t+1} = \mu_{t+1}A_t \tag{11.11.2}$$

and will usually but not always assume that $\mu_{t+1} = \mu > 1$. We exploit the linear homogeneity of (11.11.1) to express the production function as

$$y_t = f(k_t) \tag{11.11.3}$$

where $f(k) = F(k,1)$ and now $k_t = \frac{K_t}{n_t A_t}$, $y_t = \frac{Y_t}{n_t A_t}$. We say that $k_t$ and $y_t$ are measured per unit of “effective labor” $A_t n_t$. We also let $c_t = \frac{C_t}{A_t n_t}$ and $g_t = \frac{G_t}{A_t n_t}$ where $C_t$ and $G_t$ are total consumption and total government expenditures, respectively. We consider the special case in which labor is inelastically supplied. Then feasibility can be summarized by the following modified version of (11.6.1):

$$k_{t+1} = \mu_{t+1}^{-1}\left[f(k_t) + (1-\delta)k_t - g_t - c_t\right]. \tag{11.11.4}$$

Noting that per capita consumption is $c_t A_t$, we obtain the following counterpart to equation (11.6.3):

$$\begin{aligned}u'(c_t A_t) =\,& \beta u'(c_{t+1}A_{t+1})\frac{(1+\tau_{ct})}{(1+\tau_{ct+1})} \\ &\left[(1-\tau_{kt+1})(f'(k_{t+1})-\delta)+1\right].\end{aligned} \tag{11.11.5}$$

We assume the power utility function $u'(c) = c^{-\gamma}$, which makes the Euler equation become

$$(c_t A_t)^{-\gamma} = \beta(c_{t+1}A_{t+1})^{-\gamma}\bar{R}_{t+1},$$

where $\bar{R}_{t+1}$ continues to be defined by (11.6.8e), except that now $k_t$ is capital per effective unit of labor. The preceding equation can be represented as

$$\left(\frac{c_{t+1}}{c_t}\right)^{\gamma} = \beta\mu_{t+1}^{-\gamma}\bar{R}_{t+1}. \tag{11.11.6}$$

In a steady state, $c_{t+1} = c_t$. Then the steady-state version of the Euler equation (11.11.5) is

$$1 = \mu^{-\gamma}\beta\left[(1-\tau_k)(f'(k)-\delta)+1\right], \tag{11.11.7}$$

which can be solved for the steady-state capital stock. It is easy to compute that the steady-state level of capital per unit of effective labor satisfies

$$f'(k) = \delta + \left(\frac{(1+\rho)\mu^{\gamma}-1}{1-\tau_k}\right) \tag{11.11.8}$$

and that

$$\bar{R} = (1+\rho)\mu^{\gamma}. \tag{11.11.9}$$

Equation (11.11.9) immediately shows that *ceteris paribus*, a jump in the rate of technical change raises $\bar{R}$.

Next we apply the shooting algorithm to compute equilibria. We augment the vector of forcing variables $z_t$ by including $\mu_t$, so that it becomes $z_t = [\,g_t\ \ \tau_{kt}\ \ \tau_{ct}\ \ \mu_t\,]'$, where $g_t$ is understood to be measured in effective units of labor, then proceed as before.

**Foreseen jump in productivity growth at $t = 10$.**　Figure 11.11.1 shows effects of a permanent increase from 1.02 to 1.025 in the productivity gross growth rate $\mu_t$ at $t = 10$. This figure and also Figure 11.11.2 now measure $c$ and $k$ in effective units of labor. The steady-state Euler equation (11.11.7) guides main features of the outcomes, and implies that a permanent increase in $\mu$ will lead to a decrease in the steady-state value of capital per unit of effective labor. Because capital is more efficient, even with less of it, consumption per capita can be raised, and that is what individuals care about. Consumption jumps immediately because people are wealthier. The increased productivity of capital spurred by the increase in $\mu$ leads to an increase in the gross return $\bar{R}$. Perfect foresight makes the effects of the increase in the growth of capital precede it.

![Figure 11.11.1](../images/chapter11/fig11-11-1-foreseen-mu-increase.png)

*Figure 11.11.1: Response to foreseen once-and-for-all increase in rate of growth of productivity $\mu$ at $t=10$. From left to right, top to bottom: $k, c, \bar{R}, \eta, \mu$, where now $k, c$ are measured in units of effective unit of labor.*

**Immediate (unforeseen) jump in productivity growth at $t = 1$.**　Figure 11.11.2 shows effects of an immediate jump in $\mu$ at $t = 0$. It is instructive to compare these with the effects of the foreseen increase in Figure 11.11.1. In Figure 11.11.2, the paths of all variables are entirely dominated by the feedback part of the solution, while before $t = 10$ those in Figure 11.11.1 have contributions from the feedforward part. The absence of feedforward effects makes the paths of all variables in Figure 11.11.2 smooth. Consumption per effective unit of labor jumps immediately then declines smoothly toward its steady state as the economy moves to a lower level of capital per unit of effective labor. The after-tax gross return $\bar{R}$ once again comoves with the consumption growth rate to verify the Euler equation (11.11.7).

![Figure 11.11.2](../images/chapter11/fig11-11-2-unforeseen-mu-jump.png)

*Figure 11.11.2: Response to increase in rate of growth of productivity $\mu$ at $t=0$. From left to right, top to bottom: $k, c, \bar{R}, \eta, \mu$, where now $k, c$ are measured in units of effective unit of labor.*

### 11.12. Elastic labor supply

We now again shut down productivity growth by setting the gross productivity growth rate $\mu = 1$, but we allow a possibly nonzero labor supply elasticity by specifying $U(c, 1-n)$ to include a preference for leisure. Again, we let $U_i$ be the partial derivative of $U$ with respect to its $i$th argument. We assume an interior solution for $n \in (0,1)$. Now we have to carry along equilibrium conditions both for the intertemporal evolution of capital and for the labor-leisure choice. These are the two difference equations:

$$\begin{aligned}&\frac{1}{(1+\tau_{ct})}U_1\left(F(k_t,n_t)+(1-\delta)k_t-g_t-k_{t+1}, 1-n_t\right) \\ &\quad = \beta(1+\tau_{ct+1})^{-1}U_1\left(F(k_{t+1},n_{t+1})+(1-\delta)k_{t+1}-g_{t+1}-k_{t+2}, 1-n_{t+1}\right) \\ &\quad \times \left[(1-\tau_{kt+1})\left(F_k(k_{t+1},n_{t+1})-\delta\right)+1\right]\end{aligned} \tag{11.12.1}$$

$$\begin{aligned}&\frac{U_2\left(F(k_t,n_t)+(1-\delta)k_t-g_t-k_{t+1},1-n_t\right)}{U_1\left(F(k_t,n_t)+(1-\delta)k_t-g_t-k_{t+1},1-n_t\right)} \\ &\quad = \frac{(1-\tau_{nt})}{(1+\tau_{ct})}F_n(k_t,n_t).\end{aligned} \tag{11.12.2}$$

The linear approximation method applies equally well to this more general setting with just one additional step. We obtain a linear approximation to this dynamical system by proceeding as follows. First, find steady-state values $(\bar{k},\bar{n})$ by solving the two steady-state versions of equations (11.12.1), (11.12.2). (Now $(\bar{k},\bar{n})$ are steady-state values of capital per person and labor supplied per person, respectively.) Then take the following linear approximations to (11.12.1), (11.12.2), respectively, around the steady state:

$$\begin{aligned}&H_{k_t}(k_t-\bar{k}) + H_{k_{t+1}}(k_{t+1}-\bar{k}) + H_{n_{t+1}}(n_{t+1}-\bar{n}) + H_{k_{t+2}}(k_{t+2}-\bar{k}) \\ &\quad + H_{n_t}(n_t-\bar{n}) + H_{z_t}(z_t-\bar{z}) + H_{z_{t+1}}(z_{t+1}-\bar{z}) = 0\end{aligned} \tag{11.12.3}$$

$$G_k(k_t-\bar{k}) + G_{n_t}(n_t-\bar{n}) + G_{k_{t+1}}(k_{t+1}-\bar{k}) + G_z(z_t-\bar{z}) = 0 \tag{11.12.4}$$

Solve (11.12.4) for $(n_t-\bar{n})$ as functions of the remaining terms, substitute into (11.12.3) to get a version of equation (11.10.2), and proceed as before with a difference equation of the form (11.6.4).

#### 11.12.1. Steady-state calculations

To compute a steady state for this version of the model, assume that government expenditures and all flat-rate taxes are constant over time. Steady-state versions of (11.12.1), (11.12.2) are

$$1 = \beta\left[1 + (1-\tau_k)\left(F_k(\bar{k},\bar{n})-\delta\right)\right] \tag{11.12.5}$$

$$\frac{U_2(\bar{c}, 1-\bar{n})}{U_1(\bar{c}, 1-\bar{n})} = \frac{(1-\tau_n)}{(1+\tau_c)}F_n(\bar{k},\bar{n}) \tag{11.12.6}$$

and the steady state version of the feasibility condition (11.2.2) is

$$\bar{c} + \bar{g} + \delta\bar{k} = F(\bar{k},\bar{n}). \tag{11.12.7}$$

The linear homogeneity of $F(k,n)$ means that equation (11.12.5) by itself determines the steady-state capital-labor ratio $\frac{\bar{k}}{\bar{n}}$. In particular, where $\tilde{k} = \frac{\bar{k}}{\bar{n}}$, notice that $F(k,n) = nf(\tilde{k})$ and $F_k(k,n) = f'(\tilde{k})$. It is helpful to use these facts to write (11.12.7) as

$$\frac{\bar{c}+\bar{g}}{\bar{n}} = f(\tilde{k}) - \delta\tilde{k}. \tag{11.12.8}$$

Next, letting $\beta = \frac{1}{1+\rho}$, (11.12.5) can be expressed as

$$\delta + \frac{\rho}{(1-\tau_k)} = f'(\tilde{k}), \tag{11.12.9}$$

an equation that determines a steady-state capital-labor ratio $\tilde{k}$. An increase in $\frac{1}{(1-\tau_k)}$ decreases the capital-labor ratio, but the steady-state capital-labor ratio is independent of the steady state values of $\tau_c, \tau_n$. However, given the steady state value of the capital-labor ratio $\tilde{k}$, flat rate taxes on consumption and labor income influence the steady-state levels of consumption and labor via the steady state equations (11.12.6) and (11.12.7). Formula (11.12.6) reveals how both $\tau_c$ and $\tau_n$ distort the same labor-leisure margin.

If we define $\check{\tau}_c = \frac{\tau_n+\tau_c}{1+\tau_c}$ and $\check{\tau}_k = \frac{\tau_k}{1-\tau_k}$, then it follows that $\frac{(1-\tau_n)}{(1+\tau_c)} = 1-\check{\tau}_c$ and $\frac{1}{(1-\tau_k)} = 1+\check{\tau}_k$. The wedge $1-\check{\tau}_c$ distorts the steady-state labor-leisure decision via (11.12.6) and the wedge $1+\check{\tau}_k$ distorts the steady-state capital-labor ratio via (11.12.9).

#### 11.12.2. Some experiments

To make things concrete, we use the following preference specification popularized by Hansen (1985) and Rogerson (1988):

$$U(c, 1-n) = \ln c + B(1-n) \tag{11.12.10}$$

where we set $B$ substantially greater than 1 to assure an interior solution $n \in (0,1)$ for labor supply. In particular, we set $B = 3$ in the experiments below. In terms of steady states, equation (11.12.6) becomes

$$B\bar{c} = \frac{(1-\tau_n)}{(1+\tau_c)}\left[f(\tilde{k})-\tilde{k}f'(\tilde{k})\right]. \tag{11.12.11}$$

It is useful to collect equations (11.12.9), (11.12.11), and (11.12.8), into the following system that recursively determines steady-state outcomes for $\tilde{k}$, $\bar{c}$, and $\bar{n}$ in the experiments to follow:

$$\delta + \frac{\rho}{(1-\tau_k)} = f'(\tilde{k}) \tag{11.12.12}$$

$$B\bar{c} = \frac{(1-\tau_n)}{(1+\tau_c)}\left[f(\tilde{k})-\tilde{k}f'(\tilde{k})\right] \tag{11.12.13}$$

$$\bar{c} = \bar{n}\left(f(\tilde{k})-\delta\tilde{k}\right) - \bar{g}. \tag{11.12.14}$$

**Unforeseen jump in $g$.**　Figure 11.12.1 displays the consequences of an unforeseen and permanent jump in $g$ at $t = 0$, financed entirely by adjustments in lump sum taxes. Equation (11.12.12) determines $\tilde{k}$, which is unaltered. Equation (11.12.13) then implies that $\bar{c}$ is unaltered. Equation (11.12.14) determines $\bar{k}$ and $\bar{n}$, their ratio having been determined by (11.12.12). The consequences of an unforeseen increase in $g$ differ markedly from those analyzed above for the case in which the labor elasticity is zero. Then, the consequence was immediately and permanently to *lower* consumption per capita by the amount of the *increase* in government purchases per capita. Now the effect is to leave unaltered both steady state consumption per capita and the steady state capital/labor ratio. This is accomplished by raising the steady state levels of both capital and the labor supply. Thus, now the consequence of the increase in $g$ is to ‘grow the economy’ enough eventually to leave consumption unaffected despite the increase in $g$.

These asymptotic outcomes immediately drop out of our steady state equations. The increase in $g$ is accompanied by increases in $k$ and $n$ that leave the steady state capital/labor ratio unaltered, as required by equation (11.12.9). Equation (11.12.11) then dictates that steady-state consumption per capita also remain unaltered.

![Figure 11.12.1](../images/chapter11/fig11-12-1-unforeseen-g-elastic-labor.png)

*Figure 11.12.1: Elastic labor supply: response to unforeseen increase in $g$ at $t=0$. From left to right, top to bottom: $k, c, n, \bar{R}, w, g$. The dashed line is the original steady state.*

**Unforeseen jump in $\tau_n$.**　Figure 11.12.2 shows outcomes from an unforeseen increase in the marginal tax rate on labor $\tau_n$, once again accompanied by an adjustment in the present value of lump sum taxes required to balance the government's budget. Here the effect is to shrink the economy. As required by equation (11.12.9), the steady state capital labor ratio is unaltered. But equation (11.12.11) then requires that steady state consumption per capita must fall in response to the increase in $\tau_n$. Both labor supplied $n$ and capital fall in the new steady state.

![Figure 11.12.2](../images/chapter11/fig11-12-2-unforeseen-tau-n.png)

*Figure 11.12.2: Elastic labor supply: response to unforeseen increase in $\tau_n$ at $t=0$. From left to right, top to bottom: $k, c, n, \bar{R}, w, \tau_n$. The dashed line is the original steady state.*

**Countervailing forces contributing to Prescott (2002).**　The preceding two experiments isolate forces that Prescott (2002) combines to reach his conclusion that Europe's economic activity has been depressed relative to the U.S. because its tax rates have been higher. Prescott's numerical calculations activate the forces that shrink the economy in our second experiment that increases $\tau_n$ while shutting down the force to grow the economy implied by a larger $g$. In particular, Prescott assumes that cross-country outcomes are generated by second experiment, with lump sum transfers being used to rebate the revenues raised from the larger labor tax rate $\tau_n$ that he estimates to prevail in Europe. If instead one assumes that higher taxes in Europe are used to pay for larger per capita government purchases, then forces to grow the economy identified in our first experiment are unleashed, making the adverse consequences for the level of economic activity of larger $g, \tau_n$ pairs in Europe become much smaller than Prescott calculated.

**Foreseen jump in $\tau_n$.**　Figure 11.12.3 describes consequences of a foreseen increase in $\tau_n$ that occurs at time $t = 10$. While the ultimate effects are identical with those described in the preceding experiment, transient outcomes differ. The immediate effect of the foreseen increase in $\tau_n$ is to spark a boom in employment and capital accumulation, while leaving consumption unaltered before time $t = 10$. People work more in response to the anticipation that rewards to working will decrease permanently at $t = 10$. Thus, the foreseen increase in $\tau_n$ sparks a temporary employment and investment boom.

![Figure 11.12.3](../images/chapter11/fig11-12-3-foreseen-tau-n.png)

*Figure 11.12.3: Elastic labor supply: response to foreseen increase in $\tau_n$ at $t=10$. From left to right, top to bottom: $k, c, n, \bar{R}, w, \tau_n$. The dashed line is the original steady state.*

To interpret what is going on here, we begin by noting that with preference specification (11.12.10), the following system of difference equations determines the dynamics of equilibrium allocations:

$$c_{t+1} = \beta\bar{R}_{t+1}c_t \tag{11.12.15a}$$

$$\bar{R}_{t+1} = \frac{1+\tau_{ct}}{1+\tau_{ct+1}}\left[1 + (1-\tau_{kt+1})\left(f'(k_{t+1}/n_{t+1})-\delta\right)\right] \tag{11.12.15b}$$

$$Bc_t = \frac{(1-\tau_{nt})}{(1+\tau_{ct})}F_n(k_t,n_t) \tag{11.12.15c}$$

$$k_{t+1} = F(k_t,n_t) + (1-\delta)k_t - g_t - c_t \tag{11.12.15d}$$
