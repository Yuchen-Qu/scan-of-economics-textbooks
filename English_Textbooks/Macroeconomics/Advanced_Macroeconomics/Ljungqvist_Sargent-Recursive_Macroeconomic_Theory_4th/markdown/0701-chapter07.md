---
title: "Chapter 7 Recursive Competitive Equilibrium: I"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "264-287"
printed_pages: "225-248"
transcribed: "2026-12-23"
---

## Chapter 7 Recursive Competitive Equilibrium: I

### 7.1. An equilibrium concept

This chapter formulates competitive and oligopolistic equilibria in some dynamic settings. Up to now, we have studied single-agent problems where components of the state vector not under the control of the agent were taken as given. In this chapter, we describe multiple-agent settings in which components of the state vector that one agent takes as exogenous are determined by the decisions of other agents. We study partial equilibrium models of a kind applied in microeconomics.[1] We describe two closely related equilibrium concepts for such models: a rational expectations or recursive competitive equilibrium, and a Markov perfect equilibrium. The first equilibrium concept jointly restricts a Bellman equation and a transition law that is taken as given in that Bellman equation. The second equilibrium concept leads to pairs (in the duopoly case) or sets (in the oligopoly case) of Bellman equations and transition equations that are to be solved by simultaneous backward induction.

Though the equilibrium concepts introduced in this chapter transcend linear quadratic setups, we choose to present them in the context of linear quadratic examples because this renders the Bellman equations tractable.

> **[Note 1]**　For example, see Rosen and Topel (1988) and Rosen, Murphy, and Scheinkman (1994)

### 7.2. Example: adjustment costs

This section describes a model of a competitive market with producers who face adjustment costs.[2] In the course of the exposition, we introduce and exploit a version of the “big $K$, little $k$” trick that is widely used in macroeconomics and applied economic dynamics.[3] The model consists of $n$ identical firms whose profit function makes them want to forecast the aggregate output decisions of other firms just like them in order to choose their own output. We assume that $n$ is a large number so that the output of any single firm has a negligible effect on aggregate output and, hence, firms are justified in treating their forecast of aggregate output as unaffected by their own output decisions. Thus, one of $n$ competitive firms sells output $y_t$ and chooses a production plan to maximize

$$\sum_{t=0}^{\infty} \beta^t R_t \tag{7.2.1}$$

where

$$R_t = p_ty_t - .5d\left(y_{t+1} - y_t\right)^2 \tag{7.2.2}$$

subject to $y_0$ being a given initial condition.

> **[Note 2]**　The model is a version of one analyzed by Lucas and Prescott (1971) and Sargent (1987a). The recursive competitive equilibrium concept was used by Lucas and Prescott (1971) and described further by Prescott and Mehra (1980).

> **[Note 3]**　Also see section 12.8 of chapter 12.

Here $\beta \in (0, 1)$ is a discount factor, and $d > 0$ measures a cost of adjusting the rate of output. The firm is a price taker. The price $p_t$ lies on the inverse demand curve

$$p_t = A_0 - A_1Y_t \tag{7.2.3}$$

where $A_0 > 0, A_1 > 0$ and $Y_t$ is the market-wide level of output, being the sum of output of $n$ identical firms. The firm believes that market-wide output follows the law of motion

$$Y_{t+1} = H_0 + H_1Y_t \equiv H\left(Y_t\right), \tag{7.2.4}$$

where $Y_0$ is a known initial condition. The belief parameters $H_0, H_1$ are equilibrium objects, but for now we proceed on faith and take them as given. The firm observes $Y_t$ and $y_t$ at time $t$ when it chooses $y_{t+1}$. The adjustment cost $d(y_{t+1} - y_t)^2$ gives the firm the incentive to forecast the market price, but since the market price is a function of market output $Y_t$ via the demand equation (7.2.3), this in turn motivates the firm to forecast future values of $Y$. To state the firm’s optimization problem completely requires that we specify laws of motion for all state variables, including ones like $Y$ that it cares about but does not control. For this reason, the perceived law of motion (7.2.4) for $Y$ is among the constraints that the firm faces.

Substituting equation (7.2.3) into equation (7.2.2) gives

$$R_t = \left(A_0 - A_1Y_t\right)y_t - .5d\left(y_{t+1} - y_t\right)^2.$$

The firm’s incentive to forecast the market price translates into an incentive to forecast the level of market output $Y$. We can write the Bellman equation for the firm as

$$v\left(y, Y\right) = \max_{y'}\left\{A_0y - A_1yY - .5d\left(y' - y\right)^2 + \beta v\left(y', Y'\right)\right\} \tag{7.2.5}$$

where the maximization is subject to the perceived law of motion $Y' = H(Y)$. Here $'$ denotes next period’s value of a variable. The Euler equation for the firm’s problem is

$$-d\left(y' - y\right) + \beta v_y\left(y', Y'\right) = 0. \tag{7.2.6}$$

Noting that for this problem the control is $y'$ and applying the Benveniste-Scheinkman formula from chapter 3 gives

$$v_y\left(y, Y\right) = A_0 - A_1Y + d\left(y' - y\right).$$

Substituting this equation into equation (7.2.6) gives

$$-d\left(y_{t+1} - y_t\right) + \beta\left[A_0 - A_1Y_{t+1} + d\left(y_{t+2} - y_{t+1}\right)\right] = 0. \tag{7.2.7}$$

In the process of solving its Bellman equation, the firm sets an output path that satisfies equation (7.2.7), taking equation (7.2.4) as given, subject to the initial conditions $(y_0, Y_0)$ as well as an extra terminal condition. The terminal condition is

$$\lim_{t\to\infty} \beta^ty_tv_y\left(y_t, Y_t\right) = 0. \tag{7.2.8}$$

This is called the transversality condition and acts as a first-order necessary condition “at infinity.” The firm’s decision rule solves the difference equation (7.2.7) subject to the given initial condition $y_0$ and the terminal condition

(7.2.8). Solving Bellman equation (7.2.5) by backward induction automatically incorporates both equations (7.2.7) and (7.2.8).

The firm’s optimal policy function is

$$y_{t+1} = h\left(y_t, Y_t\right). \tag{7.2.9}$$

Then with $n$ identical firms, setting $Y_t = ny_t$ makes the actual law of motion for output for the market

$$Y_{t+1} = nh\left(Y_t/n, Y_t\right). \tag{7.2.10}$$

Thus, when firms believe that the law of motion for market-wide output is equation (7.2.4), their optimizing behavior makes the actual law of motion equation (7.2.10).

For this model, we adopt the following definition:

DEFINITION: A recursive competitive equilibrium[4] of the model with adjustment costs is a value function $v(y, Y)$, an optimal policy function $h(y, Y)$, and a law of motion $H(Y)$ such that

**a.**　Given $H$, $v(y, Y)$ satisfies the firm’s Bellman equation and $h(y, Y)$ is the optimal policy function.

**b.**　The law of motion $H$ satisfies $H(Y) = nh(Y/n, Y)$.

> **[Note 4]**　This is also often called a rational expectations equilibrium.

A recursive competitive equilibrium equates the actual and perceived laws of motion (7.2.4) and (7.2.10). The firm’s optimum problem induces a mapping $\mathcal{M}$ from a perceived law of motion for output $H$ to an actual law of motion $\mathcal{M}(H)$. The mapping is summarized in equation (7.2.10). The $H$ component of a rational expectations equilibrium is a fixed point of the operator $\mathcal{M}$.

This is a special case of a recursive competitive equilibrium, to be defined more generally in section 7.3. How might we find an equilibrium? The mapping $\mathcal{M}$ is not a contraction and there is no guarantee that direct iterations on $\mathcal{M}$ will converge.[5] In fact, in many contexts, including the present one, there exist admissible parameter values for which divergence of iterations on $\mathcal{M}$ prevails.

> **[Note 5]**　A literature that studies whether models populated with agents who learn can converge to rational expectations equilibria features iterations on a modification of the mapping $\mathcal{M}$ that can be approximated as $\gamma\mathcal{M} + (1 - \gamma)I$ where $I$ is the identity operator and $\gamma \in (0, 1)$ is a relaxation parameter. See Marcet and Sargent (1989) and Evans and Honkapohja (2001) for statements and applications of this approach to establish conditions under which collections of adaptive agents who use least squares learning converge to a rational expectations equilibrium. The Marcet-Sargent-Evans-Honkapohja approach provides foundations for a method that Krusell and Smith (1998) use to approximation a rational expectations equilibrium of an incomplete-markets economy. See chapter 18.

The next subsection shows another method that works when the equilibrium solves an associated planning problem. For convenience, we’ll assume from now on that the number of firms $n$ is one, while retaining the assumption of price-taking behavior.

#### 7.2.1. A planning problem

Our approach to computing an equilibrium is to seek to match the Euler equations of the market problem with those for a planning problem that can be posed as a single-agent dynamic programming problem. The optimal quantities from the planning problem are then the recursive competitive equilibrium quantities, and the equilibrium price is a shadow price in the planning problem.

For convenience we set $n = 1$. To construct a planning problem, we first compute the sum $S_t$ of consumer and producer surplus at time $t$, defined as

$$S_t = S\left(Y_t, Y_{t+1}\right) = \int_0^{Y_t} \left(A_0 - A_1x\right)dx - .5d\left(Y_{t+1} - Y_t\right)^2. \tag{7.2.11}$$

The first term is the area under the demand curve. The planning problem is to choose a production plan to maximize

$$\sum_{t=0}^{\infty}\beta^t S\left(Y_t, Y_{t+1}\right) \tag{7.2.12}$$

subject to an initial condition $Y_0$. The Bellman equation for the planning problem is

$$V(Y) = \max_{Y'}\left\{A_0Y - \frac{A_1}{2}Y^2 - .5d\left(Y' - Y\right)^2 + \beta V\left(Y'\right)\right\}. \tag{7.2.13}$$

The Euler equation is

$$-d\left(Y' - Y\right) + \beta V''\left(Y'\right) = 0. \tag{7.2.14}$$

Applying the Benveniste-Scheinkman formula gives

$$V''\left(Y\right) = A_0 - A_1Y + d\left(Y' - Y\right). \tag{7.2.15}$$

Substituting this into equation (7.2.14) and rearranging gives

$$\beta A_0 + dY_t - \left[\beta A_1 + d(1 + \beta)\right]Y_{t+1} + d\beta Y_{t+2} = 0. \tag{7.2.16}$$

Return to equation (7.2.7) and set $y_t = Y_t$ for all $t$. (Remember that we have set $n = 1$. When $n \neq 1$ we have to adjust pieces of the argument for $n$.) Notice that with $y_t = Y_t$, equations (7.2.16) and (7.2.7) are identical. The Euler equation for the planning problem matches the second-order difference equation that we derived by first finding the Euler equation of the representative firm and substituting into it the expression $Y_t = ny_t$ that “makes the representative firm representative”. Thus, if it is appropriate to apply the same terminal conditions for these two difference equations, which it is, then we have verified that a solution of the planning problem also is an equilibrium.   Setting $y_t = Y_t$ in equation (7.2.7) amounts to dropping equation (7.2.4) and instead solving for the coefficients $H_0, H_1$ that make $y_t = Y_t$ true and that jointly solve equations (7.2.4) and (7.2.7).

It follows that for this example we can compute an equilibrium by forming the optimal linear regulator problem corresponding to the Bellman equation (7.2.13). The optimal policy function for this problem is the law of motion $Y' = H(Y)$ that a firm faces within a rational expectations equilibrium.[6]

> **[Note 6]**　Lucas and Prescott (1971) used the method of this section.   The method exploits the connection between equilibrium and Pareto optimality expressed in the fundamental theorems of welfare economics. See Mas-Colell, Whinston, and Green (1995).

### 7.3. Recursive competitive equilibrium

The equilibrium concept of the previous section is widely used. Following Prescott and Mehra (1980), it is useful to define the equilibrium concept more generally as a *recursive competitive equilibrium*. Let $x$ be a vector of state variables under the control of a representative agent and let $X$ be the vector of those same variables chosen by “the market.” Let $Z$ be a vector of other state variables chosen by “nature,” that is, determined outside the model. The representative agent’s problem is characterized by the Bellman equation

$$v\left(x, X, Z\right) = \max_u\left\{R\left(x, X, Z, u\right) + \beta v\left(x', X', Z'\right)\right\} \tag{7.3.1}$$

where $'$ denotes next period’s value, and where the maximization is subject to the restrictions:

$$x' = g\left(x, X, Z, u\right) \tag{7.3.2}$$

$$X' = G\left(X, Z\right) \tag{7.3.3}$$

$$Z' = \zeta\left(Z\right). \tag{7.3.4}$$

Here $g$ describes the impact of the representative agent’s controls $u$ on his state $x'$; $G$ and $\zeta$ describe his beliefs about the evolution of the aggregate state. The solution of the representative agent’s problem is a decision rule

$$u = h\left(x, X, Z\right). \tag{7.3.5}$$

To make the representative agent representative, we impose $X = x$, but only “after” we have solved the agent’s decision problem. Substituting equation (7.3.5) and $X = x_t$ into equation (7.3.2) gives the *actual* law of motion

$$X' = G_A\left(X, Z\right), \tag{7.3.6}$$

where $G_A(X, Z) \equiv g[X, X, Z, h(X, X, Z)]$.   We are now ready to propose a definition:

DEFINITION: A *recursive competitive equilibrium* is a policy function $h$, an actual aggregate law of motion $G_A$, and a perceived aggregate law $G$ such that (a) given $G$, $h$ solves the representative agent’s optimization problem; and (b) $h$ implies that $G_A = G$.

This equilibrium concept is also sometimes called a *rational expectations equilibrium*. The equilibrium concept makes $G$ an outcome. The functions giving the representative agent’s expectations about the aggregate state variables contribute no free parameters and are *outcomes* of the analysis. There are no free parameters that characterize expectations.[7]

> **[Note 7]**　This is the sense in which rational expectations models make expectations disappear.

### 7.4. Equilibrium human capital accumulation

As an example of a recursive competitive equilibrium, we formulate what we regard as a schooling model of the type used by Sherwin Rosen. A household chooses an amount of labor to send to a school that takes four periods to produce an educated worker. Time is a principal input into the schooling technology.

#### 7.4.1. Planning problem

A planner chooses a contingency plan for new entrants $n_t$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{f_0 + \left(f_1 + \theta_t\right)N_t - \frac{f_2}{2}N_t^2 - \frac{d}{2}n_t^2\right\}$$

subject to the laws of motion

$$\begin{aligned} \theta_{t+1} &= \rho\theta_t + \sigma_\theta\epsilon_{t+1} \\ N_{t+1} &= \delta N_t + n_{t-3}, \end{aligned} \tag{7.4.1}$$

where $N_t$ is the stock of educated labor at time $t$, $n_t$ is the number of new entrants into school at time $t$, $\delta \in (0, 1)$ is one minus a depreciation rate, $\theta_t$ is a technology shock, and $\epsilon_{t+1}$ is an i.i.d. random process distributed as $\mathcal{N}(0, 1)$. The planner confronts initial conditions $\theta_0, N_0, n_{-1}, n_{-2}, n_{-3}$. Notice how (7.4.1) incorporates a four period time to build stocks of labor. The planner’s problem can be formulated as a stochastic discounted optimal linear regulator problem, i.e., a linear-quadratic dynamic programming problem of the type studied in chapter 5. We ask the reader to verify that it suffices to take $X_t = \begin{bmatrix} \theta_t \\ N_{t+3} \end{bmatrix}$ as the state for the planner’s problem. A solution of the planner’s problem is then a law of motion $X_{t+1} = (A - BF)X_t + C\epsilon_{t+1}$ and a decision rule $n_t = -FX_t$.

For the purpose of defining a recursive competitive equilibrium, it is useful to note that it is also possible to define the state for the planner’s problem more prolifically as $\tilde X_t = \left[\theta \quad N_t \quad n_{t-1} \quad n_{t-2} \quad n_{t-3}\right]'$ with associated decision rule $n_t = -\tilde F\tilde X_t$ and law of motion

$$\tilde X_{t+1} = \left(\tilde A - \tilde B\tilde F\right)\tilde X_t + \tilde C\epsilon_{t+1}. \tag{7.4.2}$$

We can use this representation to express a shadow wage $\tilde w_t = f_1 - f_2N_t + \theta_t$ as $\tilde w_t = S_w\tilde X_t$.

#### 7.4.2. Decentralization

A firm and a representative household are price takers in a recursive competitive equilibrium. The firm faces a competitive wage process $\{w_t\}_{t=0}^{\infty}$ as a price taker and chooses a contingency plan for $\{N_t\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{f_0 + \left(f_1 + \theta_t\right)N_t - \frac{f_2}{2}N_t^2 - w_tN_t\right\}.$$

The first-order condition for the firm’s problem is

$$w_t = f_1 - f_2N_t + \theta_t, \tag{7.4.3}$$

which we can regard as an inverse demand function for the stock of labor.

A representative household chooses a contingency plan for $\{n_t, N_{t+4}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{w_tN_t - \frac{d}{2}n_t^2\right\} \tag{7.4.4}$$

subject to (7.4.1) and initial conditions in the form of given values for $N_t$ for $t = 0, 1, 2, 3$. To deduce first order conditions for this problem, it is helpful first to notice that (7.4.1) implies that for $j \geq 4$,

$$N_{t+j} = \delta^{j-3}N_{t+1} + \delta^{j-4}n_t + \delta^{j-3}n_{t+1} + \ldots \delta n_{t+j-5} + n_{t+j-4}, \tag{7.4.5}$$

so that

$$\frac{\partial\sum_{j=0}^{\infty}\beta^jw_{t+j}N_{t+j}}{\partial n_t} = \beta^4\sum_{j=0}^{\infty}(\beta\delta)^jw_{t+j+4}.$$

It follows that the first-order conditions for maximizing (7.4.4) subject to (7.4.1) are

$$n_t = d^{-1}E_t\beta^4\sum_{j=0}^{\infty}(\beta\delta)^jw_{t+j+4}, \quad t \geq 0 \tag{7.4.6}$$

We can regard (7.4.6) as a supply curve for a flow of new entrants into the schooling technology. It expresses the supply of new entrants into school $n_t$ as a linear function of the expected present value of wages.

A rational expectations equilibrium is a stochastic process $\{w_t, N_t, n_t\}$ such that (a) given the $w_t$ process, $N_t, n_t$ solves the household’s problem, and (b) given the $w_t$ process, $N_t$ solves the firms’ problem. Evidently, a rational expectations equilibrium can also be characterized as a $\{w_t, N_t, n_t\}$ process that equates demand for labor (equation (7.4.3)) to supply of labor (equations (7.4.5) and (7.4.6)).

To formulate the firm’s and household’s problems within a recursive competitive equilibrium, we can guess that the shadow wage $\tilde w_t$ mentioned above equals the competitive equilibrium wage. We can then confront the household with an exogenous wage governed by the stochastic process for $w_t$ governed by the state space representation

$$\begin{aligned} \tilde X_{t+1} &= \left(\tilde A - \tilde B\tilde F\right)\tilde X_t + \tilde C\epsilon_{t+1} \\ w_t &= S_w\tilde X_t. \end{aligned}$$

### 7.5. Equilibrium occupational choice

As another example of a recursive competitive equilibrium, we formulate a modification of a Rosen schooling model designed to focus on occupational choice.[8] Like the model in the previous section, this one focuses on the cost of acquiring human capital via a time-to-build technology. Investment times now differ across occupations.

> **[Note 8]**　For applications see Siow (1984) and Ryoo and Rosen (2004).

Output of a single good is produced via the following production function:

$$Y_t = f_0 + f_1\begin{bmatrix} U_t \\ S_t \end{bmatrix} - \begin{bmatrix} U_t \\ S_t \end{bmatrix}' f_2 \begin{bmatrix} U_t \\ S_t \end{bmatrix} \tag{7.5.1}$$

where $U_t$ is a stock of skilled labor and $S_t$ is a stock of unskilled labor, and $f_2$ is a positive semi-definite matrix parameterizing whether skilled and unskilled labor are complements or substitutes in production. Stocks of the two types of labor evolve according to the laws of motion

$$\begin{aligned} U_{t+1} &= \delta_UU_t + n_{Ut} \\ S_{t+1} &= \delta_SS_t + n_{St-2} \end{aligned} \tag{7.5.2}$$

where flows into the two types of skills are restricted by

$$n_{Ut} + n_{St} = n_t, \tag{7.5.3}$$

where $n_t$ is an exogenous flow of new entrants into the labor market governed by the stochastic process

$$n_{t+1} = \mu_n(1 - \rho) + \rho n_t + \sigma_n\epsilon_{t+1} \tag{7.5.4}$$

where $\epsilon_{t+1}$ is an i.i.d. scalar stochastic process with time $t + 1$ component distributed as $\mathcal{N}(0, 1)$. Equations (7.5.2), (7.5.3), (7.5.4) express a time-to-build or schooling technology for converting new entrants $n_t$ into increments in stocks of unskilled labor (this takes one period of waiting) and of skilled labor (this takes three periods of waiting). Stocks of skilled and unskilled labors depreciate, say through death or retirement, at the rates $(1 - \delta_S), (1 - \delta_U)$, respectively, where $\delta_S \in (0, 1)$ and $\delta_U \in (0, 1)$. In addition, we assume that there is an output cost of $\frac{e}{2}n_{st}^2$ associated with allocating new workers (or ‘students’) to the skilled worker pool.

#### 7.5.1. A planning problem

Let’s start with a planning problem, then construct a competitive equilibrium. Given initial conditions $(U_0, S_0, n_{S,-1}, n_{S,-2}, n_0)$, a planner chooses $n_{St}, n_{Ut}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{f_0 + f_1\begin{bmatrix} U_t \\ S_t \end{bmatrix} - .5\begin{bmatrix} U_t \\ S_t \end{bmatrix}' f_2\begin{bmatrix} U_t \\ S_t \end{bmatrix} - \frac{e}{2}n_{St}^2\right\} \tag{7.5.5}$$

subject to (7.5.2), (7.5.3), (7.5.4). This is a stochastic discounted optimal linear regulator problem. Define the state as $X_t = \left[U_t \quad S_t \quad 1 \quad n_{S,t-1} \quad n_{S,t-2} \quad n_t\right]$ and the control as $n_{St}$. An optimal decision rule has the form $n_{St} = -FX_t$ and the law of motion of the state under the optimal decision is

$$X_{t+1} = (A - BF)X_t + C\epsilon_{t+1}. \tag{7.5.6}$$

Define shadow wages

$$\begin{bmatrix} \tilde w_{Ut} \\ \tilde w_{St} \end{bmatrix} = f_1 - f_2\begin{bmatrix} U_t \\ S_t \end{bmatrix} \equiv \begin{bmatrix} S_U \\ S_S \end{bmatrix}X_t, \tag{7.5.7}$$

where $S_U$ and $S_S$ are the appropriate selector vectors. The expected present value of entering school to become an unskilled worker is evidently

$$E_t\beta\sum_{j=1}^{\infty}(\beta\delta_U)^{j-1}\tilde w_{U,t+j} = \beta S_U(I - (A - BF)'\beta\delta_U)^{-1}(A - BF)X_t$$

and the expected present value of entering school at $t$ to become a skilled worker is

$$E_t\beta^3\sum_{j=3}^{\infty}(\beta\delta_S)^{j-3}\tilde w_{S,t+j} = \beta^3S_S(I - (A - BF)\beta\delta_S)^{-1}(A - BF)^3X_t.$$

#### 7.5.2. Decentralization

We can decentralize the planning problem by finding a recursive competitive equilibrium whose allocation matches that associated with the planning problem. A competitive firm hires stocks of skilled and unskilled workers at competitive wages $w_{St}, w_{Ut}$ each period. Taking those wages as given, it chooses $S_t, U_t$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{f_0 + f_1\begin{bmatrix} U_t \\ S_t \end{bmatrix} - .5\begin{bmatrix} U_t \\ S_t \end{bmatrix}' f_2\begin{bmatrix} U_t \\ S_t \end{bmatrix} - w_{Ut}U_t - w_{St}S_t\right\}. \tag{7.5.8}$$

Notice that the absence of intertemporal linkages in this problem makes it break into a sequence of static problems. The firm doesn’t have to know the law of motion for wages. The firm equates the marginal products of each type of labor to that type’s wage.

A representative family faces wages $\{w_{St}, w_{Ut}\}$ as a price taker and chooses contingency plans for $\{n_{St}, U_{t+1}, S_{t+1}\}_{t=0}^{\infty}$ to maximize

$$E_0\sum_{t=0}^{\infty}\beta^t\left\{w_{Ut}U_t + w_{st}S_t - \frac{e}{2}n_{St}^2\right\} \tag{7.5.9}$$

subject to the perceived law of motion for $w_{Ut}, w_{St}$

$$\begin{aligned} \begin{bmatrix} w_{Ut} \\ w_{St} \end{bmatrix} &= U_w\tilde X_t \\ \tilde X_{t+1} &= \tilde A\tilde X_t + \tilde C\epsilon_{t+1} \end{aligned} \tag{7.5.10}$$

and (7.5.2) and (7.5.3). According to (7.5.9), the family allocates $n_t$ between $n_{Ut}$ and $n_{St}$ to maximize the expected present value of earnings from both types of labor, minus the present value of ‘adjustment costs’ $\frac{e}{2}n_{St}^2$. The state vector confronting the representative family is $\left[U_t \quad S_t \quad \tilde X_t\right]$ where $\tilde X_t$ has dimension comparable to $X_t$; $\tilde AX + C\epsilon$ is a perceived law of motion for $\tilde X$. In a recursive competitive equilibrium, it will turn out that $\tilde A = A - BF$, where $A - BF$ is the optimal law of motion obtained from the planning problem.

In the spirit of Siow (1984) and Sherwin Rosen, it is interesting to focus on the special case in which $e = 0$. Here the competitive equilibrium features the outcome that

$$\beta E_t\sum_{j=1}^{\infty}(\beta\delta_U)^jw_{U,t+j} = E_t\beta^3\sum_{j=3}^{\infty}(\beta\delta_S)^{j-3}w_{S,t+j}. \tag{7.5.11}$$

This condition says that the family allocates new entrants to equate the present values of earnings across occupations, a calculation that takes into account that it takes longer to train for some occupations than for others. The laws of motion of competitive equilibrium quantities adjust to equalize the present values of wages in the two occupations.

### 7.6. Markov perfect equilibrium

It is instructive to consider a dynamic model of duopoly. A market has two firms. Each firm recognizes that its output decision will affect the aggregate output and therefore influence the market price. Thus, we drop the assumption of price-taking behavior.[9] The one-period return function of firm $i$ is

$$R_{it} = p_ty_{it} - .5d\left(y_{it+1} - y_{it}\right)^2. \tag{7.6.1}$$

There is a demand curve

$$p_t = A_0 - A_1\left(y_{1t} + y_{2t}\right). \tag{7.6.2}$$

Substituting the demand curve into equation (7.6.1) lets us express the return as

$$R_{it} = A_0y_{it} - A_1y_{it}^2 - A_1y_{it}y_{-i,t} - .5d\left(y_{it+1} - y_{it}\right)^2, \tag{7.6.3}$$

where $y_{-i,t}$ denotes the output of the firm other than $i$. Firm $i$ chooses a decision rule that sets $y_{it+1}$ as a function of $(y_{it}, y_{-i,t})$ and that maximizes

$$\sum_{t=0}^{\infty}\beta^tR_{it}.$$

Temporarily assume that the maximizing decision rule is $y_{it+1} = f_i(y_{it}, y_{-i,t})$.

Given the function $f_{-i}$, the Bellman equation of firm $i$ is

$$v_i\left(y_{it}, y_{-i,t}\right) = \max_{y_{it+1}}\left\{R_{it} + \beta v_i\left(y_{it+1}, y_{-i,t+1}\right)\right\}, \tag{7.6.4}$$

> **[Note 9]**　One consequence of departing from the price-taking framework is that the market outcome will no longer maximize welfare, measured as the sum of consumer and producer surplus. See exercise 7.4 for the case of a monopoly.

where the maximization is subject to the perceived decision rule of the other firm

$$y_{-i,t+1} = f_{-i}\left(y_{-i,t}, y_{it}\right). \tag{7.6.5}$$

Note the cross-reference between the two problems for $i = 1, 2$.

We now advance the following definition:

DEFINITION:　A Markov perfect equilibrium is a pair of value functions $v_i$ and a pair of policy functions $f_i$ for $i = 1, 2$ such that

**a.**　Given $f_{-i}, v_i$ satisfies the Bellman equation (7.6.4).

**b.**　The policy function $f_i$ attains the right side of the Bellman equation (7.6.4).

The adjective Markov denotes that the equilibrium decision rules depend on the current values of the state variables $y_{it}$ only, not other parts of their histories. Perfect means ‘complete’, i.e., that the equilibrium is constructed by backward induction and therefore builds in optimizing behavior for each firm for all possible future states, including many that will not be realized when we iterate forward on the pair of equilibrium strategies $f_i$.

#### 7.6.1. Computation

If it exists, a Markov perfect equilibrium can be computed by iterating to convergence on the pair of Bellman equations (7.6.4). In particular, let $v_i^j, f_i^j$ be the value function and policy function for firm $i$ at the $j$th iteration. Then imagine constructing the iterates

$$v_i^{j+1}\left(y_{it}, y_{-i,t}\right) = \max_{y_{i,t+1}}\left\{R_{it} + \beta v_i^j\left(y_{it+1}, y_{-i,t+1}\right)\right\}, \tag{7.6.6}$$

where the maximization is subject to

$$y_{-i,t+1} = f_{-i}^j\left(y_{-i,t}, y_{it}\right). \tag{7.6.7}$$

In general, these iterations are difficult.[10] In the next section, we describe how the calculations simplify for the case in which the return function is quadratic and the transition laws are linear.

> **[Note 10]**　See Levhari and Mirman (1980) for how a Markov perfect equilibrium can be computed conveniently with logarithmic returns and Cobb-Douglas transition laws. Levhari and Mirman construct a model of fish and fishers.

### 7.7. Linear Markov perfect equilibria

In this section, we show how the optimal linear regulator can be used to solve a model like that in the previous section. That model should be considered to be an example of a dynamic game. A dynamic game consists of these objects: (a) a list of players; (b) a list of dates and actions available to each player at each date; and (c) payoffs for each player expressed as functions of the actions taken by all players.

The optimal linear regulator is a good tool for formulating and solving dynamic games. The standard equilibrium concept—subgame perfection—in these games requires that each player’s strategy be computed by backward induction. This leads to an interrelated pair of Bellman equations. In linear quadratic dynamic games, these “stacked Bellman equations” become “stacked Riccati equations” with a tractable mathematical structure.

We now consider the following two-player, linear quadratic *dynamic game*. An $(n \times 1)$ state vector $x_t$ evolves according to a transition equation

$$x_{t+1} = A_tx_t + B_{1t}u_{1t} + B_{2t}u_{2t} \tag{7.7.1}$$

where $u_{jt}$ is a $(k_j \times 1)$ vector of controls of player $j$. We start with a finite horizon formulation, where $t_0$ is the initial date and $t_1$ is the terminal date for the common horizon of the two players. Player 1 maximizes

$$-\sum_{t=t_0}^{t_1-1}\left(x_t^TR_1x_t + u_{1t}^TQ_1u_{1t} + u_{2t}^TS_1u_{2t}\right) \tag{7.7.2}$$

where $R_1$ and $S_1$ are positive semidefinite and $Q_1$ is positive definite. Player 2 maximizes

$$-\sum_{t=t_0}^{t_1-1}\left(x_t^TR_2x_t + u_{2t}^TQ_2u_{2t} + u_{1t}^TS_2u_{1t}\right) \tag{7.7.3}$$

where $R_2$ and $S_2$ are positive semidefinite and $Q_2$ is positive definite.

We formulate a Markov perfect equilibrium as follows. Player $j$ employs linear decision rules

$$u_{jt} = -F_{jt}x_t, \quad t = t_0, \ldots, t_1 - 1$$

where $F_{jt}$ is a $(k_j \times n)$ matrix. Assume that player $i$ knows $\{F_{-i,t}; t = t_0, \ldots, t_1 - 1\}$. Then player 1’s problem is to maximize expression (7.7.2) subject to the known law of motion (7.7.1) *and* the known control law $u_{2t} = -F_{2t}x_t$ of player 2. Symmetrically, player 2’s problem is to maximize expression (7.7.3) subject to equation (7.7.1) and $u_{1t} = -F_{1t}x_t$. A Markov perfect equilibrium is a pair of sequences $\{F_{1t}, F_{2t}; t = t_0, t_0 + 1, \ldots, t_1 - 1\}$ such that $\{F_{1t}\}$ solves player 1’s problem, given $\{F_{2t}\}$, and $\{F_{2t}\}$ solves player 2’s problem, given $\{F_{1t}\}$. We have restricted each player’s strategy to depend only on $x_t$, and not on the *history* $h_t = \{(x_s, u_{1s}, u_{2s}), s = t_0, \ldots, t\}$. This restriction on strategy spaces accounts for the adjective “Markov” in the phrase “Markov perfect equilibrium.”

Player 1’s problem is to maximize

$$-\sum_{t=t_0}^{t_1-1}\left\{x_t^T\left(R_1 + F_{2t}^TS_1F_{2t}\right)x_t + u_{1t}^TQ_1u_{1t}\right\}$$

subject to

$$x_{t+1} = \left(A_t - B_{2t}F_{2t}\right)x_t + B_{1t}u_{1t}.$$

This is an optimal linear regulator problem, and it can be solved by working backward. Evidently, player 2’s problem is also an optimal linear regulator problem.

The solution of player 1’s problem is given by

$$F_{1t} = \left(B_{1t}^TP_{1t+1}B_{1t} + Q_1\right)^{-1}B_{1t}^TP_{1t+1}\left(A_t - B_{2t}F_{2t}\right) \tag{7.7.4}$$

$$t = t_0, t_0 + 1, \ldots, t_1 - 1$$

where $P_{1t}$ is the solution of the following matrix Riccati difference equation with terminal condition $P_{1t_1} = 0$:

$$\begin{aligned} P_{1t} &= \left(A_t - B_{2t}F_{2t}\right)^TP_{1t+1}\left(A_t - B_{2t}F_{2t}\right) + \left(R_1 + F_{2t}^TS_1F_{2t}\right) \\ &\quad - \left(A_t - B_{2t}F_{2t}\right)^TP_{1t+1}B_{1t}\left(B_{1t}^TP_{1t+1}B_{1t} + Q_1\right)^{-1}B_{1t}^TP_{1t+1}\left(A_t - B_{2t}F_{2t}\right). \end{aligned} \tag{7.7.5}$$

The solution of player 2’s problem is

$$F_{2t} = \left(B_{2t}^TP_{2t+1}B_{2t} + Q_2\right)^{-1}B_{2t}^TP_{2t+1}\left(A_t - B_{1t}F_{1t}\right) \tag{7.7.6}$$

where $P_{2t}$ solves the following matrix Riccati difference equation, with terminal condition $P_{2t_1} = 0$:

$$\begin{aligned} P_{2t} &= \left(A_t - B_{1t}F_{1t}\right)^TP_{2t+1}\left(A_t - B_{1t}F_{1t}\right) + \left(R_2 + F_{1t}^TS_2F_{1t}\right) \\ &\quad - \left(A_t - B_{1t}F_{1t}\right)^TP_{2t+1}B_{2t}\left(B_{2t}^TP_{2t+1}B_{2t} + Q_2\right)^{-1}B_{2t}^TP_{2t+1}\left(A_t - B_{1t}F_{1t}\right). \end{aligned} \tag{7.7.7}$$

The equilibrium sequences $\{F_{1t}, F_{2t}; t = t_0, t_0 + 1, \ldots, t_1 - 1\}$ can be calculated from the pair of coupled Riccati difference equations (7.7.5) and (7.7.7). In particular, we use equations (7.7.4), (7.7.5), (7.7.6), and (7.7.7) to “work backward” from time $t_1 - 1$. Notice that given $P_{1t+1}$ and $P_{2t+1}$, equations (7.7.4) and (7.7.6) are a system of $(k_2 \times n) + (k_1 \times n)$ *linear* equations in the $(k_2 \times n) + (k_1 \times n)$ unknowns in the matrices $F_{1t}$ and $F_{2t}$.

Notice how $j$’s control law $F_{jt}$ is a function of $\{F_{is}, s \geq t, i \neq j\}$. Thus, agent $i$’s choice of $\{F_{it}; t = t_0, \ldots, t_1 - 1\}$ influences agent $j$’s choice of control laws. However, in the Markov perfect equilibrium of this game, each agent is assumed to ignore the influence that his choice exerts on the other agent’s choice.[11]

We often want to compute the solutions of such games for infinite horizons, in the hope that the decision rules $F_{it}$ settle down to be time invariant as $t_1 \rightarrow +\infty$. In practice, we usually fix $t_1$ and compute the equilibrium of an infinite horizon game by driving $t_0 \rightarrow -\infty$. Judd followed that procedure in the following example.

> **[Note 11]**　In an equilibrium of a *Stackelberg* or *dominant player* game, the timing of moves is so altered relative to the present game that one of the agents called the *leader* takes into account the influence that his choices exert on the other agent’s choices. See chapter 19.

#### 7.7.1. An example

This section describes the Markov perfect equilibrium of an infinite horizon linear quadratic game proposed by Kenneth Judd (1990). The equilibrium is computed by iterating to convergence on the pair of Riccati equations defined by the choice problems of two firms. Each firm solves a linear quadratic optimization problem, taking as given and known the sequence of linear decision rules used by the other player. The firms set prices and quantities of two goods interrelated through their demand curves. There is no uncertainty. Relevant variables are defined as follows:

- $I_{it}$ = inventories of firm $i$ at beginning of $t$.
- $q_{it}$ = production of firm $i$ during period $t$.
- $p_{it}$ = price charged by firm $i$ during period $t$.
- $S_{it}$ = sales made by firm $i$ during period $t$.
- $E_{it}$ = costs of production of firm $i$ during period $t$.

- $C_{it}$ = costs of carrying inventories for firm $i$ during $t$.

The firms’ cost functions are

$$\begin{aligned} C_{it} &= c_{i1} + c_{i2}I_{it} + .5c_{i3}I_{it}^2 \\ E_{it} &= e_{i1} + e_{i2}q_{it} + .5e_{i3}q_{it}^2 \end{aligned}$$

where $e_{ij}, c_{ij}$ are positive scalars.

Inventories obey the laws of motion

$$I_{i,t+1} = (1 - \delta)I_{it} + q_{it} - S_{it}$$

Demand is governed by the linear schedule

$$S_t = dp_{it} + B$$

where $S_t = \left[S_{1t} \quad S_{2t}\right]'$, $d$ is a $(2 \times 2)$ negative definite matrix, and $B$ is a vector of constants. Firm $i$ maximizes the undiscounted sum

$$\lim_{T\rightarrow\infty}\frac{1}{T}\sum_{t=0}^{T}\left(p_{it}S_{it} - E_{it} - C_{it}\right)$$

by choosing a decision rule for price and quantity of the form

$$u_{it} = -F_ix_t$$

where $u_{it} = \left[p_{it} \quad q_{it}\right]'$, and the state is $x_t = \left[I_{1t} \quad I_{2t}\right]$.

In the web site for the book, we supply a Matlab program `nnash.m` that computes a Markov perfect equilibrium of the linear quadratic dynamic game in which player $i$ maximizes

$$-\sum_{t=0}^{\infty}\left\{x_t'r_ix_t + 2x_t'w_iu_{it} + u_{it}'q_iu_{it} + u_{jt}'s_iu_{jt} + 2u_{jt}'m_iu_{it}\right\}$$

subject to the law of motion

$$x_{t+1} = ax_t + b_1u_{1t} + b_2u_{2t}$$

and a control law $u_{jt} = -f_jx_t$ for the other player; here $a$ is $n \times n$; $b_1$ is $n \times k_1$; $b_2$ is $n \times k_2$; $r_1$ is $n \times n$; $r_2$ is $n \times n$; $q_1$ is $k_1 \times k_1$; $q_2$ is $k_2 \times k_2$; $s_1$ is $k_2 \times k_2$; $s_2$ is $k_1 \times k_1$; $w_1$ is $n \times k_1$; $w_2$ is $n \times k_2$; $m_1$ is $k_2 \times k_1$; and $m_2$ is $k_1 \times k_2$. The equilibrium of Judd’s model can be computed by filling in the matrices appropriately. A Matlab tutorial `judd.m` uses `nnash.m` to compute the equilibrium.

### 7.8. Concluding remarks

This chapter has introduced two equilibrium concepts and illustrated how dynamic programming algorithms are embedded in each. For the linear models we have used as illustrations, the dynamic programs become optimal linear regulators, making it tractable to compute equilibria even for large state spaces. We chose to define these equilibria concepts in partial equilibrium settings that are more natural for microeconomic applications than for macroeconomic ones. In the next chapter, we use the recursive equilibrium concept to analyze a general equilibrium in an endowment economy. That setting serves as a natural starting point for addressing various macroeconomic issues.

### Exercises

These problems aim to teach about (1) mapping problems into recursive forms, (2) different equilibrium concepts, and (3) using Matlab. Computer programs are available from the web site for the book.[12]

> **[Note 12]**　The web site is [www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip).

*Exercise 7.1*　**A competitive firm**

A competitive firm seeks to maximize

$$\sum_{t=0}^{\infty}\beta^tR_t \tag{1}$$

where $\beta \in (0, 1)$, and time $t$ revenue $R_t$ is

$$R_t = p_ty_t - .5d\left(y_{t+1} - y_t\right)^2, \quad d > 0, \tag{2}$$

where $p_t$ is the price of output, and $y_t$ is the time $t$ output of the firm. Here $.5d(y_{t+1} - y_t)^2$ measures the firm’s cost of adjusting its rate of output. The firm starts with a given initial level of output $y_0$. The price lies on the market demand curve

$$p_t = A_0 - A_1Y_t, A_0, A_1 > 0 \tag{3}$$

where $Y_t$ is the market level of output, which the firm takes as exogenous, and which the firm believes follows the law of motion

$$Y_{t+1} = H_0 + H_1Y_t, \tag{4}$$

with $Y_0$ as a fixed initial condition.

**a.**　Formulate the Bellman equation for the firm’s problem.

**b.**　Formulate the firm’s problem as a discounted optimal linear regulator problem, being careful to describe all of the objects needed. What is the *state* for the firm’s problem?

**c.**　Use the Matlab program `olrp.m` to solve the firm’s problem for the following parameter values: $A_0 = 100, A_1 = .05, \beta = .95, d = 10, H_0 = 95.5$, and $H_1 = .95$. Express the solution of the firm’s problem in the form

$$y_{t+1} = h_0 + h_1y_t + h_2Y_t, \tag{5}$$

giving values for the $h_j$’s.

**d.**　If there were $n$ identical competitive firms all behaving according to equation (5), what would equation (5) imply for the *actual* law of motion (4) for the market supply $Y$?

**e.**　Formulate the Euler equation for the firm’s problem.

*Exercise 7.2*　**Rational expectations**

Now assume that the firm in problem 1 is “representative.” We implement this idea by setting $n = 1$. In equilibrium, we will require that $y_t = Y_t$, but we don’t want to impose this condition at the stage that the firm is optimizing (because we want to retain competitive behavior). Define a rational expectations equilibrium to be a pair of numbers $H_0, H_1$ such that if the representative firm solves the problem ascribed to it in problem 1, then the firm’s optimal behavior given by equation (5) implies that $y_t = Y_t \ \forall t \geq 0$.

**a.**　Use the program that you wrote for exercise 7.1 to determine which if any of the following pairs $(H_0, H_1)$ is a rational expectations equilibrium: (i) (94.0888, .9211); (ii) (93.22, .9433), and (iii) (95.08187459215024, .95245906270392)?

**b.**　Describe an iterative algorithm that uses the program that you wrote for exercise 7.1 to compute a rational expectations equilibrium. (You are not being asked actually to use the algorithm you are suggesting.)

*Exercise 7.3*　**Maximizing welfare**

A planner seeks to maximize the welfare criterion

$$\sum_{t=0}^{\infty}\beta^tS_t, \tag{1}$$

where $S_t$ is “consumer surplus plus producer surplus” defined to be

$$S_t = S\left(Y_t, Y_{t+1}\right) = \int_0^{Y_t}\left(A_0 - A_1x\right)dx - .5d\left(Y_{t+1} - Y_t\right)^2.$$

**a.**　Formulate the planner’s Bellman equation.

**b.**　Formulate the planner’s problem as an optimal linear regulator, and, for the same parameter values in exercise 7.1, solve it using the Matlab program `olrp.m`. Represent the solution in the form $Y_{t+1} = s_0 + s_1Y_t$.

**c.**　Compare your answer in part b with your answer to part a of exercise 7.2.

*Exercise 7.4*　**Monopoly**

A monopolist faces the industry demand curve (3) and chooses $Y_t$ to maximize $\sum_{t=0}^{\infty}\beta^tR_t$ where $R_t = p_tY_t - .5d(Y_{t+1} - Y_t)^2$ and where $Y_0$ is given.

**a.**　Formulate the firm’s Bellman equation.

**b.**　For the parameter values listed in exercise 7.1, formulate and solve the firm’s problem using `olrp.m`.

**c.**　Compare your answer in part b with the answer you obtained to part b of exercise 7.3.

*Exercise 7.5*　**Duopoly**

An industry consists of two firms that jointly face the industry-wide inverse demand curve $p_t = A_0 - A_1Y_t$, where now $Y_t = y_{1t} + y_{2t}$. Firm $i = 1, 2$ maximizes

$$\sum_{t=0}^{\infty}\beta^tR_{it} \tag{1}$$

where $R_{it} = p_ty_{it} - .5d(y_{i,t+1} - y_{it})^2$.

**a.**　Define a Markov perfect equilibrium for this industry.

**b.**　Formulate the Bellman equation for each firm.

**c.**　Use the Matlab program `nash.m` to compute an equilibrium, assuming the parameter values listed in exercise 7.1.

*Exercise 7.6*　**Self-control**

This is a model of a human who has time inconsistent preferences, of a type proposed by Phelps and Pollak (1968) and used by Laibson (1994).[13] The human lives from $t = 0, \ldots, T$. Think of the human as actually consisting of $T + 1$ personalities, one for each period. Each personality is a distinct agent (i.e., a distinct utility function and constraint set). Personality $T$ has preferences ordered by $u(c_T)$ and personality $t < T$ has preferences that are ordered by

$$u\left(c_t\right) + \delta\sum_{j=1}^{T-t}\beta^ju\left(c_{t+j}\right),$$

where $u(\cdot)$ is a twice continuously differentiable, increasing, and strictly concave function of consumption of a single good; $\beta \in (0, 1)$, and $\delta \in (0, 1]$. When $\delta < 1$, preferences of the sequence of personalities are time inconsistent (that is, not recursive). At each $t$, let there be a savings technology described by

$$k_{t+1} + c_t \leq f\left(k_t\right),$$

where $f$ is a production function with $f' > 0, f'' \leq 0$.

**a.**　Define a Markov perfect equilibrium for the $T + 1$ personalities.

**b.**　Argue that the Markov perfect equilibrium can be computed by iterating on the following functional equations:

$$\begin{aligned} V_{j+1}\left(k\right) &= \max_c\left\{u\left(c\right) + \beta\delta W_j\left(k'\right)\right\} \\ W_{j+1}\left(k\right) &= u\left[c_{j+1}\left(k\right)\right] + \beta W_j\left[f\left(k\right) - c_{j+1}\left(k\right)\right] \end{aligned}$$

where $c_{j+1}(k)$ is the maximizer of the right side of the first equation above for $j + 1$, starting from $W_0(k) = u[f(k)]$. Here $W_j(k)$ is the value of $u(c_{T-j}) + \beta u(c_{T-j+1}) + \ldots + \beta^{T-j}u(c_T)$, taking the decision rules $c_h(k)$ as given for $h = 0, 1, \ldots, j$.

> **[Note 13]**　See Gul and Pesendorfer (2000) for a single-agent recursive representation of preferences exhibiting temptation and self-control.

**c.**　State the optimization problem of the time 0 person who is given the power to dictate the choices of all subsequent persons. Write the Bellman equations for this problem. The time 0 person is said to have a commitment technology for “self-control” in this problem.

*Exercise 7.7*　**Equilibrium search**

An economy consists of a continuum of *ex ante* identical workers each of whom is either employed or unemployed. A worker wants to maximize the expected value of $\sum_{t=0}^{\infty}\beta^ty_t$ where $\beta \in (0, 1)$ and

$$y_t = \begin{cases} w & \text{if employed} \\ c\left(U\right) & \text{if unemployed} \end{cases}.$$

Each period, an unemployed worker draws one and only one offer to work (until fired) at a wage $w$ drawn from a c.d.f. $F(W) = \mathrm{Prob}(w \leq W)$ where $F(0) = 0, F(B) = 1$ for $B > 0$. Successive draws from $F$ are i.i.d. If a worker accepts a job, he receives $w$ this period and enters the beginning of next period as ‘employed’. At the beginning of each period, each such previously employed worker is exposed to a probability of $\lambda \in (0, 1)$ of being fired; with probability $1 - \lambda$ he is not fired and again receives the previously drawn $w$ as a wage. If fired, the worker becomes newly unemployed and has the same opportunity as all other unemployed workers, i.e., he draws an offer $w$ from c.d.f. $F$. If an unemployed worker rejects that offer, he receives unemployment compensation $c(U) = c\left[\frac{1}{1 + \exp(-6U)} - .5\right]$ and enters next period unemployed. Here $U$ is the aggregate unemployment rate at the beginning of the period. The unemployment rate tomorrow $U^*$ is related to the unemployment rate $U$ today by the law of motion

$$U^* = \lambda(1 - U) + (1 - \phi(U))U,$$

where $\phi(U)$ is the fraction of unemployed workers who accept a wage offer this period.

**a.**　Write a Bellman equation for an unemployed worker.

**b.**　Describe the form of an unemployed worker’s optimal decision rule.

**c.**　Describe how $\phi(U)$ is implied by a typical worker’s optimal decision rule.

**d.**　Define a recursive competitive equilibrium for this environment.
