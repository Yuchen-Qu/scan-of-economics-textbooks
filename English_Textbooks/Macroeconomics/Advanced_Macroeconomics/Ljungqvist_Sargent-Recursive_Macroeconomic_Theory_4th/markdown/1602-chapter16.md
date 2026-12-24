---
title: "Chapter 16 Optimal Taxation with Commitment"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "728-755"
printed_pages: "689-716"
transcribed: "2026-12-24"
---

## Chapter 16 Optimal Taxation with Commitment

### 16.12. A stochastic economy without capital

To gain some insight into optimal tax policies, we consider several examples of stochastic processes of government expenditures to be financed in a model without physical capital. The technology is now described by

$$c_t(s^t)+g_t(s_t)=n_t(s^t). \tag{16.12.1}$$

Since one unit of labor yields one unit of output, the competitive equilibrium wage is $w_t(s^t)=1$. The model is otherwise identical to the previous framework. This very model is analyzed by Lucas and Stokey (1983).[7]

The household's present-value budget constraint is given by equation (16.8.7) after we delete the part involving physical capital. After using conditions (16.8.8) and (16.8.5a) to express prices and taxes as functions of the allocation, the implementability condition, equation (16.10.1), becomes

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\left[u_c(s^t)c_t(s^t)-u_\ell(s^t)n_t(s^t)\right]-u_c(s^0)b_0=0. \tag{16.12.2}$$

We then form the Lagrangian in the same way as before. After writing derivatives $V_c(s^t)$ and $V_n(s^t)$, the first-order conditions of this Ramsey problem are

$$c_t(s^t):\quad (1+\Phi)u_c(s^t)+\Phi\left[u_{cc}(s^t)c_t(s^t)-u_{\ell c}(s^t)n_t(s^t)\right]-\theta_t(s^t)=0,\quad t\geq 1; \tag{16.12.3a}$$

$$n_t(s^t):\quad -(1+\Phi)u_\ell(s^t)-\Phi\left[u_{c\ell}(s^t)c_t(s^t)-u_{\ell\ell}(s^t)n_t(s^t)\right]+\theta_t(s^t)=0,\quad t\geq 1; \tag{16.12.3b}$$

$$c_0(s^0):\quad (1+\Phi)u_c(s^0)+\Phi\left[u_{cc}(s^0)c_0(s^0)-u_{\ell c}(s^0)n_0(s^0)\right]-\theta_0(s^0)-\Phi u_{cc}(s^0)b_0=0; \tag{16.12.3c}$$

$$n_0(s^0):\quad -(1+\Phi)u_\ell(s^0)-\Phi\left[u_{c\ell}(s^0)c_0(s^0)-u_{\ell\ell}(s^0)n_0(s^0)\right]+\theta_0(s^0)+\Phi u_{c\ell}(s^0)b_0=0. \tag{16.12.3d}$$

To uncover an important property of the optimal allocation for $t\geq 1$, it is instructive to use first-order conditions (16.12.3a) and (16.12.3b) to eliminate the multiplier $\theta_t(s^t)$:

$$\begin{aligned}&(1+\Phi)u_c(c,1-c-g)+\Phi\left[cu_{cc}(c,1-c-g)-(c+g)u_{\ell c}(c,1-c-g)\right]\\&= (1+\Phi)u_\ell(c,1-c-g)+\Phi\left[cu_{c\ell}(c,1-c-g)-(c+g)u_{\ell\ell}(c,1-c-g)\right],\end{aligned} \tag{16.12.4}$$

where we have also invoked the resource constraints (16.12.1) and $\ell_t(s^t)+n_t(s^t)=1$. We have suppressed the time subscript and the index $s^t$ for the quantities of consumption, leisure, and government purchases in order to highlight a key property of the Ramsey allocation. In particular, if the quantities of government purchases are equal after two histories $s^t$ and $\tilde s^j$ for $t,j\geq 0$, i.e., if $g_t(s_t)=g_j(\tilde s_j)=g$, then it follows from equation (16.12.4) that the optimal choices of consumption and leisure, $(c_t(s^t),\ell_t(s^t))$ and $(c_j(\tilde s^j),\ell_j(\tilde s^j))$, must be identical. Hence, the optimal allocation is a function of the current realized quantity of government purchases $g$ only and does not depend on the specific history leading up to that outcome. This outcome is connected to an analogous history independence of the competitive equilibrium allocation with complete markets in chapter 8.

Still taking $\Phi$ temporarily as given, it remains to compute $c_0(s^0)$ and $n_0(s^0)$ from first-order conditions (16.12.3c) and (16.12.3d), respectively. Again, the elimination of multiplier $\theta_0(s^0)$ and invokation of resource constraint yields an expression analogous to (16.12.4):

$$\begin{aligned}&(1+\Phi)u_c(c_0,1-c_0-g_0)+\Phi\left[c_0u_{cc}(c_0,1-c_0-g_0)-(c_0+g_0)u_{\ell c}(c_0,1-c_0-g_0)\right]-\Phi u_{cc}(c_0,1-c_0-g_0)b_0\\&= (1+\Phi)u_\ell(c_0,1-c_0-g_0)+\Phi\left[c_0u_{c\ell}(c_0,1-c_0-g_0)-(c_0+g_0)u_{\ell\ell}(c_0,1-c_0-g_0)\right]-\Phi u_{c\ell}(c_0,1-c_0-g_0)b_0.\end{aligned} \tag{16.12.5}$$

While for $t\geq 1$, $c$ and $n$ depend on the time $t$ realization of $g$ only, for $t=0$, $c$ and $n$ also depends on the government's initial debt $b_0$. Thus, while $b_0$ influences $c_0$ and $n_0$, $b_t$ does not appear as an independent variable influencing $c_t$ and $n_t$ at $t\geq 1$. The absence of $b_t$ as a determinant of the Ramsey allocation for $t\geq 1$ but not for $t=0$ is a tell-tale sign of time inconsistency of a Ramsey plan, a point to which we shall return below.

Now what about $\Phi$? It has to take a value that assures that the consumer's and the government's budget constraints are both satisfied at a candidate Ramsey allocation and price system associated with that $\Phi$. To see how this requirement restricts $\Phi$, we reason as follows. First, substitute equations (16.8.5a) and (16.12.1) into equation (16.12.2) to get

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)u_c(s^t)\left[\tau_t^n(s^t)n_t(s^t)-g_t(s_t)\right]-u_c(s^0)b_0=0. \tag{16.12.6}$$

Then multiplying equation (16.12.3a) by $c_t(s^t)$ and equation (16.12.3b) by $n_t(s^t)$ and summing, we find

$$\begin{aligned}&(1+\Phi)\left[c_t(s^t)u_c(s^t)-n_t(s^t)u_\ell(s^t)\right]\\&\quad+\Phi\left[c_t(s^t)^2u_{cc}(s^t)-2n_t(s^t)c_t(s^t)u_{\ell c}(s^t)+n_t(s^t)^2u_{\ell\ell}(s^t)\right]\\&\quad-\theta_t(s^t)\left[c_t(s^t)-n_t(s^t)\right]=0,\quad t\geq 1.\end{aligned} \tag{16.12.7a}$$

Similarly, multiplying equation (16.12.3c) by $[c_0(s^0)-b_0]$ and equations (16.12.3d) by $n_0(s^0)$ and summing, we obtain

$$\begin{aligned}&(1+\Phi)\left\{\left[c_0(s^0)-b_0\right]u_c(s^0)-n_0(s^0)u_\ell(s^0)\right\}\\&\quad+\Phi\left\{\left[c_0(s^0)-b_0\right]^2u_{cc}(s^0)-2n_0(s^0)\left[c_0(s^0)-b_0\right]u_{\ell c}(s^0)+n_0(s^0)^2u_{\ell\ell}(s^0)\right\}\\&\quad-\theta_0(s^0)\left[c_0(s^0)-b_0-n_0(s^0)\right]=0.\end{aligned} \tag{16.12.7b}$$

Note that since the utility function is strictly concave, the quadratic forms multiplying $\Phi$ appearing in equations (16.12.7a) and (16.12.7b) are both negative.[8] Finally, multiplying equation (16.12.7a) by $\beta^t\pi_t(s^t)$, summing over $t$ and $s^t$, and adding equation (16.12.7b), we find that

$$(1+\Phi)\left(\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\left[c_t(s^t)u_c(s^t)-n_t(s^t)u_\ell(s^t)\right]-u_c(s^0)b_0\right)+\Phi Q-\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\theta_t(s^t)\left[c_t(s^t)-n_t(s^t)\right]+\theta_0(s^0)b_0=0,$$

where $Q$ is the sum of negative (quadratic) terms. Using equations (16.12.2) and (16.12.1), we arrive at

$$\Phi Q+\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)\theta_t(s^t)g_t(s_t)+\theta_0(s^0)b_0=0. \tag{16.12.8}$$

We can use equation (16.12.8) to increase our understanding of the Lagrange multiplier $\Phi$ on the household's present value budget constraint and how it relates to shadow values associated with the economy's resource constraints $\{\theta_t(s^t);\forall s^t\}_{t\geq 0}$.

We first examine circumstances in which $\Phi$ equals zero. Setting $\Phi=0$ in equations (16.12.3) and (16.12.8) yields

$$u_c(s^t)=u_\ell(s^t)=\theta_t(s^t),\quad t\geq 0; \tag{16.12.9}$$

and, thus,

$$\sum_{t=0}^{\infty}\sum_{s^t}\beta^t\pi_t(s^t)u_c(s^t)g_t(s_t)+u_c(s^0)b_0=0.$$

Dividing this expression by $u_c(s^0)$ and using equation (16.8.8), we find that

$$\sum_{t=0}^{\infty}\sum_{s^t}q_t^0(s^t)g_t(s_t)=-b_0,$$

which asserts that the present value of government expenditures equals the government's initial claims $-b_0$ against the private sector. That means that the Lagrange multiplier $\Phi$ is zero so that neither the household's nor the government's present-value budget constraint puts additional constraints on welfare maximization beyond those inherent in the physical technology. The reason is that the government does not have to resort to distorting taxes, as can be seen from conditions (16.8.5a) and (16.12.9), which imply $\tau_t^n(s^t)=0$. If the government's initial claims against the private sector were to exceed the present value of future government expenditures, a trivial implication would be that the government would like to return this excess financial wealth as lump-sum transfers to the households, and our argument here with $\Phi=0$ would remain applicable. But when the present value of all government expenditures exceeds the value of any initial claims against the private sector, the Lagrange multiplier $\Phi>0$. For example, suppose $b_0=0$ and that there is some $g_t(s_t)>0$. Since $Q<0$ and $\theta_t(s^t)>0$, it follows from equation (16.12.8) that $\Phi>0$.

#### 16.12.1. Computational strategy

To compute a Ramsey allocation, we can proceed as follows:

1. Guess a value for $\Phi$. Then use the first-order conditions (16.12.3) and the feasibility conditions (16.12.1) to compute $c_t(s^t), n_t(s^t)$ for $t\geq 0$ and all $s^t$.
2. Use the first-order conditions (16.12.3) to solve for $\theta_t(s^t)$ for $t\geq 0$ and all $s^t$, as functions of $\Phi$ and the candidate Ramsey allocation at $\Phi$ computed in step 1.
3. Compute the negative term $Q$ as described above and check whether equation (16.12.8) is satisfied. If it is, we have constructed a Ramsey allocation. If not, proceed to step 4 and try another $\Phi$.
4. Find a $\Phi$ that satisfies equation (16.12.8) by gradually raising $\Phi$ if the left side of (16.12.8) is positive and lowering $\Phi$ if the left side of (16.12.8) is negative.

After computing a Ramsey allocation, we can recover the flat tax rate on labor from

$$1-\tau_t^n(s^t)=\frac{u_\ell(s^t)}{u_c(s^t)} \tag{16.12.10a}$$

and implied one-period Arrow securities prices from

$$p_t(s_{t+1}|s^t)=\beta\pi_{t+1}(s_{t+1}|s^t)\frac{u_c(s^{t+1})}{u_c(s^t)}. \tag{16.12.10b}$$

#### 16.12.2. More specialized computations

It is useful to specialize the model in the following way. Assume that $s$ is governed by a finite state Markov chain with states $s\in[1,\ldots,S]$ and transition matrix $\Pi$, where $\Pi(s'|s)=\operatorname{Prob}(s_{t+1}=s'|s_t=s)$. Also, assume that government purchases $g$ are an exact time-invariant function $g(s)$ of $s$. We maintain these assumptions throughout this subsection.

Substituting from (16.12.10), and the feasibility condition (16.12.1) into a version of the household's budget constraint (16.8.4) without the physical capital terms and with an equilibrium wage rate of $w_t(s^t)=1$ gives

$$u_c(s^t)\left[n_t(s^t)-g_t(s_t)\right]+\beta\sum_{s_{t+1}}\Pi(s_{t+1}|s_t)u_c(s^{t+1})b_{t+1}(s_{t+1}|s^t)-u_\ell(s^t)n_t(s^t)=u_c(s^t)b_t(s_t|s^{t-1}). \tag{16.12.11}$$

Define the product $x_t(s^t)=u_c(s^t)b_t(s_t|s^{t-1})$. Notice that $x_t(s^t)$ appears on the right side of (16.12.11) while $\beta$ times the conditional expectation of $x_{t+1}(s^{t+1})$ appears on the left side, so that the equation shares much of the structure of a simple asset pricing equation with $x_t$ being analogous to the price of the asset at time $t$.

Above we learned that in a Ramsey allocation, for $t\geq 1$ $c_t(s^t)$ and $n_t(s^t)$ are each functions only of the current realized quantity of government purchases $g_t(s_t)$. Under our present specialization in which $g_t$ is a time invariant function of a Markov state $s_t$, that means that we can express the allocation as $c(s)$ and $n(s)$. Moreover, as we will learn in section 16.14, an additional implication of this specialization is that government debt $b_t(s_t|s^{t-1})$, and therefore $x_t(s^t)$, are each functions of the realized state only. Therefore, we can express (16.12.11) as

$$u_c(s)(n(s)-g(s))-u_\ell(s)n(s)+\beta\sum_{s'}\Pi(s'|s)x'(s')=x(s), \tag{16.12.12}$$

where $s'$ denotes a next period value of $s$ and $x'(s')$ denotes a next period value of $x$.

Equation (16.12.12) is easy to solve for $x(s)$ for $s=1,\ldots,S$. If we let $\vec n,\vec g,\vec x$ denote $S\times 1$ vectors whose $i$th elements are the respective $n$, $g$, and $x$ values when $s=i$, and let $\Pi$ be the transition matrix for the Markov state $s$, then we can express (16.12.12) as the matrix equation[9]

$$\vec{u}_c(\vec n-\vec g)-\vec{u}_\ell\vec n+\beta\Pi\vec{x}=\vec{x}. \tag{16.12.13}$$

This is a system of $S$ linear equations in the $S\times 1$ vector $x$, whose solution is[10]

$$\vec{x}=(I-\beta\Pi)^{-1}\left[\vec{u}_c(\vec n-\vec g)-\vec{u}_\ell\vec{n}\right]. \tag{16.12.14}$$

After solving (16.12.14) for $\vec{x}$, we can find $b(s_t|s^{t-1})$ in Markov state $s_t=s$ from $b(s)=\frac{x(s)}{u_c(s)}$ or the matrix equation

$$\vec{b}=\frac{\vec{x}}{\vec{u}_c}, \tag{16.12.15}$$

where division here means element-by-element division of the respective components of the $S\times 1$ vectors $\vec{x}$ and $\vec{u}_c$.

Here is a computational algorithm:

1. Start with a guess for the value for $\Phi$, then use the first-order conditions (16.12.3) and the feasibility conditions (16.12.1) to compute $c(s), n(s)$ for $s\in[1,\ldots,S]$ and $c_0(s_0)$ and $n_0(s_0)$, given $\Phi$. These are $2(S+1)$ equations in $2(S+1)$ unknowns.
2. Solve the $S$ equations (16.12.13) for the $S$ elements of $\vec{x}$. These depend on $\Phi$.
3. Find a $\Phi$ that satisfies

$$u_c(s_0)b_0=u_c(s_0)(n_0-g_0)-u_\ell(s_0)n_0+\beta\sum_{s=1}^{S}\Pi(s|s_0)x(s) \tag{16.12.16}$$

by gradually raising $\Phi$ if the left side of (16.12.8) exceeds the right side and lowering $\Phi$ if the left side is smaller.

After computing a Ramsey allocation, we can recover the flat tax rate on labor and implied one-period Arrow securities prices as before.

In summary, when $g_t$ is a time invariant function of a Markov state $s_t$, a Ramsey plan can be constructed by solving $3S+3$ equations in $S$ components each of $\vec c,\vec n$, and $\vec{x}$ together with $n_0,c_0$, and $\Phi$.

#### 16.12.3. Time consistency

**Definition:** Let $\{\tau_t^n(s^t), b_{t+1}(s_{t+1}|s^t);\forall s^t, s_{t+1}\}_{t=0}^{\infty}$ be a time $0$, state $s_0$ Ramsey plan. Then $\{\tau_j^n(s^j), b_{j+1}(s_{j+1}|s^j);\forall s^j, s_{j+1}\}_{j=t}^{\infty}$ is a time $t$, history $s^t$ continuation of a time $0$, state $s_0$ Ramsey plan.

**Definition:** A time $t$, history $s^t$ Ramsey plan is a Ramsey plan that starts from initial conditions $s^t, b_t(s_t|s^{t-1})$.

**Key outcome:** For the Lucas-Stokey model, a time $t$, history $s^t$ continuation of a time $0$, state $s_0$ Ramsey planner is *not* a time $t$, history $s^t$ Ramsey plan. A short hand way to say this is to say that a Ramsey plan is not “time consistent”.

We shall explore the time inconsistency of a time $0$, state $s_0$ Ramsey plan in more depth when we formulate the Ramsey problem recursively in chapter 20.

### 16.13. Examples of labor tax smoothing

Following Lucas and Stokey (1983), we now exhibit examples of government expenditure streams and how they affect optimal tax policies. We assume that $b_0=0$.

#### 16.13.1. Example 1: $g_t=g$ for all $t\geq 0$

Given constant government purchases $g_t=g$, the first-order condition (16.12.4) is the same for all $t, s^t$, and we conclude that the optimal allocation is constant over time: $(c_t, n_t)=(\hat c,\hat n)$ for $t\geq 0$. It then follows from condition (16.8.5a) or (16.12.10a) that the tax rate that implements the optimal allocation is also constant over time: $\tau_t^n=\hat\tau^n$, for $t\geq 0$. The government budget is balanced each period.

Government debt issues in this economy serve to smooth distortions over time. Because government expenditures are already smooth in this economy, they are optimally financed from contemporaneous taxes. Nothing is gained by using debt to change the timing of tax collections.

#### 16.13.2. Example 2: $g_t=0$ for $t\neq T$ and nonstochastic $g_T>0$

Setting $g=0$ in expression (16.12.4), the optimal allocation $(c_t,n_t)=(\hat c,\hat n)$ is the same for all $t\neq T$, and consequently, from condition (16.8.5a), the tax rate is also constant over these periods, $\tau_t^n=\hat\tau^n$ for $t\neq T$. Using equations (16.12.7), we can deduce tax revenues. Recall that $c_t-n_t=0$ for $t\neq T$ and that $b_0=0$. Thus, the last terms in equations (16.12.7) drop out. Since $\Phi>0$, the second (quadratic) term is negative, so the first term must be positive. Since $(1+\Phi)>0$, this fact implies

$$0<\hat c-\frac{u_\ell}{u_c}\hat n=\hat c-(1-\hat\tau^n)\hat n=\hat\tau^n\hat n,$$

where the first equality invokes condition (16.8.5a). We conclude that tax revenue is positive for $t\neq T$. For period $T$, the last term in equation (16.12.7), $\theta_T g_T$, is positive. Therefore, the sign of the first term is indeterminate: labor may be either taxed or subsidized in period $T$.

This example is a stark illustration of tax smoothing in which the Ramsey planner uses government debt to redistribute tax distortions over time. With the same tax revenues in all periods before and after time $T$, the optimal debt policy is as follows: in each period $t=0,1,\ldots,T-1$, the government runs a surplus, using it to accumulate bonds issued by the representative household. So $b_t<b_{t-1}<0$ for $t=1,\ldots,T$. In period $T$, the expenditure $g_T$ is met by selling all of these bonds, possibly levying a tax on current labor income, and issuing new bonds that are thereafter rolled over forever. Interest payments on that constant outstanding government debt are equal to the constant tax revenue for $t\neq T$, $\hat\tau^n\hat n$. Thus, the tax distortion is the same in all periods surrounding period $T$, regardless of their proximity to date $T$.

#### 16.13.3. Example 3: $g_t=0$ for $t\neq T$, and $g_T$ is stochastic

We assume that $g_T=g>0$ with probability $\alpha\in(0,1)$ and $g_T=0$ with probability $1-\alpha$. As in the previous example, there is an optimal constant allocation $(c_t,n_t)=(\hat c,\hat n)$ for all periods $t\neq T$ (although the optimum values of $\hat c$ and $\hat n$ will not, in general, be the same as in example 2). In addition, equation (16.12.4) implies that $(c_T,n_T)=(\hat c,\hat n)$ if $g_T=0$. The argument in example 2 shows that tax revenue is positive. Debt issues are as follows.

At $t=0,1,\ldots,T-2$, the government runs a surplus and uses it to accumulate risk-free one-period bonds issued by the private sector. A significant difference from example 2 occurs in period $T-1$. In the present case, the government now sells all of the bonds that it has accumulated and uses the proceeds plus current labor tax revenue to buy one-period Arrow securities that pay off at $T$ only if $g_T=g$. In addition, the government *buys* more of these contingent claims in period $T-1$. It finances these additional purchases of Arrow securities by simultaneously *issuing* one-period risk-free claims. As in example 2, at $t>T$, the government just rolls over its risk-free debt and pays out net payments equal to $\hat\tau^n\hat n$, only here the risk-free debt is issued one period earlier. At time $t=T$, there are two cases to consider, depending on the realization of government expenditures at date $T$, a random variable. If $g_T=0$, the government clearly satisfies its intertemporal budget constraint. If $g_T=g$, the construction of our Ramsey equilibrium ensures that the payoff on the government's holdings of contingent claims against the private sector equal $g$ plus interest payments of $\hat\tau^n\hat n$ on government debt net of any current labor tax/subsidy in period $T$. In periods $T+1,T+2,\ldots$, the situation is as in example 2, regardless of whether $g_T=0$ or $g_T=g$.

This is another example of tax smoothing over time in which the tax distortion is the same in all periods around time $T$. It also demonstrates the risk-sharing aspects of fiscal policy under uncertainty. In effect, the government in period $T-1$ buys insurance from the private sector against the event that $g_T=g$.

#### 16.13.4. Time 0 is special with $b_0\neq 0$

To illustrate how period 0 is special, we revisit example 1 with $b_0\neq 0$. We assume preferences $u(c,\ell)=\log(c)+\kappa\ell$ with a value of $\kappa>0$ that is large enough to guarantee an interior solution to labor, $n=1-\ell\in(0,1)$.[11] Since government purchases are deterministic and constant over time in example 1, a Ramsey plan brings a time-invariant allocation $c,n$ for $t\geq 1$, determined by condition (16.12.4), and possibly different values $c_0,n_0$ in period 0, determined by condition (16.12.5). In section 16.13.1, the initial condition was $b_0=0$ and hence, the two conditions (16.12.4) and (16.12.5) were the same and the Ramsey plan prescribed a time-invariant allocation $\hat c=c_0=c$ and $\hat n=n_0=n$.

Given $b_0\neq 0$ and the assumed preference specification, expressions (16.12.4) and (16.12.5) become:

$$(1+\Phi)\frac{1}{c}-\Phi c\frac{1}{c^2}=(1+\Phi)\kappa\quad\Longrightarrow\quad \frac{1}{c}=(1+\Phi)\kappa \tag{16.13.1a}$$

$$\frac{1}{c_0}+\Phi\frac{1}{c_0^2}b_0=(1+\Phi)\kappa. \tag{16.13.1b}$$

Since the multiplier $\Phi$ is strictly positive in a Ramsey plan with distortionary taxation, it follows from expressions (16.13.1) that $c_0>c$ ($c_0<c$) when $b_0>0$ ($b_0<0$). Thus, according to first-order condition (16.12.10a), $\tau_0^n<\tau^n$ ($\tau_0^n>\tau^n$) when $b_0>0$ ($b_0<0$), where $\tau^n$ is the labor tax rate for $t\geq 1$, and $\tau_0^n$ is the tax rate in period 0 (or a subsidy rate if $\tau_0^n<0$).

Consider first the case with initial government debt $b_0>0$, why does the Ramsey plan depart from the policy of perfect tax smoothing in section 16.13.1? If the government so wanted, it could roll over a constant debt level forever and in each period, finance a constant interest payment, in addition to the government expenditure $g$, which would allow for a time-invariant tax rate $\hat\tau^n$ to be levied in all periods, just as in section 16.13.1. But the Ramsey planner does not choose that feasible policy. Instead, the Ramsey planner trades off the welfare cost of a time-varying labor tax wedge, $\tau_0^n<\tau^n$, against a welfare gain from manipulating an asset price. Using expression (16.12.10b), the price of an asset paying one good next period under the Ramsey plan in this nonstochastic economy is

$$p_0=\beta\frac{u_c(c,n)}{u_c(c_0,n_0)}=\beta\frac{c_0}{c}>\beta=p,$$

where $p_0$ is the price in period 0, and $p$ is the price in all future periods $t\geq 1$ when the allocation $c,n$ stays constant. Hence, the lower labor tax rate $\tau_0^n$ induces higher consumption $c_0$ in period 0 and therefore increases the asset price $p_0$, i.e., lowers the interest rate, which reduces the burden of an initially indebted government. And the higher the initial debt $b_0>0$ is, the more the Ramsey planner would choose to raise $c_0$ relative to $c$ according to expressions (16.13.1).[12] As one would expect, reductions in the interest rate become more valuable when applied to an implied larger stock of government debt carried over between periods 0 and 1, while the welfare loss of too low of a labor tax wedge $\tau_0^n$ at time 0 applies to a single period. By so manipulating the asset price $p_0$, the Ramsey planner *de facto* reduces government indebtedness at the beginning of period 1 and hence, lowers future debt burden.

For symmetric reasons, given initial government assets $b_0<0$, the Ramsey planner reduces consumption in period 0, $c_0<c$, so as to lower the asset price in period 0, $p_0<p$, i.e., increase the interest rate, in order to improve the return on the implied stock of government assets carried over between periods 0 and 1. The welfare loss of too high of a labor tax wedge in period 0, $\tau_0^n>\tau^n$, is outweighed by the increase in the value of government assets at the beginning of period 1, which implies a lower distortionary tax rate $\tau^n$ relative to what it would have had to be without the manipulation of the asset price $p_0$.

Now, since there are such welfare gains from manipulating the price $p_0$, why do first-order conditions (16.12.3) of the Ramsey plan not involve yet more similar manipulations of future asset prices? The simple answer is that the Ramsey problem solves for an optimal plan under commitment. That is, the Ramsey planner is not allowed to reoptimize in the future to debase government debt (or enhance its assets) because that would amount to reneging on rates of return in the original time-0 Ramsey plan. This reasoning is elucidated in chapter 20 when the Ramsey problem is formulated recursively. Then, there is a Ramsey planner at time 0 with state variable $b_0$, and in each future period $t$ and history $s^t$, there is a “continuation Ramsey planner” with state variable $x_t(s^t)=u_c(s^t)b_t(s_t|s^{t-1})$, who is constrained to satisfy an implementability condition in the form of expression (16.12.11). An implication being that the continuation Ramsey planners are prevented from manipulating asset prices in the way that is available to the Ramsey planner in period 0, as exemplified in this subsection.

### 16.14. Lessons for optimal debt policy

Lucas and Stokey (1983) draw three lessons from their analysis of the model in our previous section. The first is built into the model at the outset: budget balance in a present-value sense must be respected. In a stationary economy, deficits in some states and dates must necessarily be offset by surpluses at other dates and states. Thus, in examples with erratic government expenditures, good times are associated with budget surpluses. Second, in the face of erratic government spending, the role of government debt is to smooth tax distortions over time, and the government should not seek to balance its budget on a continual basis. Third, the contingent-claim character of government debt is important for an optimal policy.[13]

To highlight the role of an optimal state-contingent government debt policy further, we study the government's budget constraint at time $t$ after history $s^t$:

$$\begin{aligned}b_t(s_t|s^{t-1})&=\tau_t^n(s^t)n_t(s^t)-g_t(s_t)\\&\quad+\sum_{j=1}^{\infty}\sum_{s^{t+j}|s^t}q_t^j(s^{t+j})\left[\tau_{t+j}^n(s^{t+j})n_{t+j}(s^{t+j})-g_{t+j}(s_{t+j})\right]\\&=\sum_{j=0}^{\infty}\sum_{s^{t+j}|s^t}\beta^j\pi_{t+j}(s^{t+j}|s^t)\frac{u_c(s^{t+j})}{u_c(s^t)}\left\{\left[1-\frac{u_\ell(s^{t+j})}{u_c(s^{t+j})}\right]\right.\\&\quad\left.\cdot\left[c_{t+j}(s^{t+j})+g_{t+j}(s_{t+j})\right]-g_{t+j}(s_{t+j})\right\},\end{aligned} \tag{16.14.1}$$

where we have invoked the resource constraint (16.12.1) and conditions (16.8.5a) and (16.8.8) that express taxes and prices in terms of the allocation. Recall from our discussion of first-order condition (16.12.4) that the optimal allocation $\{c_{t+j}(s^{t+j}),\ell_{t+j}(s^{t+j})\}$ is history independent and depends only on the present realization of government purchases in any given period. We now ask, on what aspects of history does the optimal amount of state-contingent debt that matures in period $t$ after history $s^t$ depend? Investigating the right side of expression (16.14.1), we see that history dependence would arise only through history dependence in the transition probabilities $\{\pi_{t+j}(s^{t+j}|s^t)\}$ that govern government purchases. Hence, if government purchases are governed by a Markov process, we conclude that there can be no history dependence: the beginning-of-period state-contingent government debt is a function only of the current state $s_t$, since everything on the right side of (16.12.1) depends solely on $s_t$. This is a remarkable feature of the optimal tax-debt policy. By purposefully trading in state-contingent debt markets, the government insulates its net indebtedness to the private sector from any lingering effects of past shocks to government purchases. Its beginning-of-period indebtedness is completely tailored to its present circumstances as captured by the realization of the current state $s_t$. In contrast, our stochastic example 3 above is a nonstationary environment where the debt policy associated with the optimal allocation depends on both calender time and past events.[14]

Finally, we take a look at the value of contingent government debt in our earlier model with physical capital. Here we cannot expect any sharp result concerning beginning-of-period debt because of our finding about the indeterminacy of state-contingent debt and capital taxes. However, the derivation of that specific finding suggests that instead we should look at the value of outstanding debt at the end of a period. By multiplying equation (16.8.4) by $p_{t-1}(s_t|s^{t-1})$ and summing over $s_t$, we express the household's budget constraint for period $t$ in terms of time $t-1$ values,

$$\begin{aligned}k_t(s^{t-1})+\sum_{s_t}p_{t-1}(s_t|s^{t-1})b_t(s_t|s^{t-1})&=\sum_{s_t}p_{t-1}(s_t|s^{t-1})\left\{c_t(s^t)-\left[1-\tau_t^n(s^t)\right]w_t(s^t)n_t(s^t)\right.\\&\left.\quad+k_{t+1}(s^t)+\sum_{s_{t+1}}p_t(s_{t+1}|s^t)b_{t+1}(s_{t+1}|s^t)\right\},\end{aligned} \tag{16.14.2}$$

where the unit coefficient on $k_t(s^{t-1})$ is obtained by invoking conditions (16.8.5b) and (16.8.5c). Expression (16.14.2) states that the household's ownership of capital and contingent debt at the end of period $t-1$ is equal to the present value of next period's contingent purchases of goods and financial assets net of labor earnings. We can eliminate next period's purchases of capital and state-contingent bonds by using next period's version of equation (16.14.2). After invoking transversality conditions (16.8.10), continued substitutions yield

$$\begin{aligned}\sum_{s_t}p_{t-1}(s_t|s^{t-1})b_t(s_t|s^{t-1})&=\sum_{j=t}^{\infty}\sum_{s^j|s^{t-1}}\beta^{j+1-t}\pi_j(s^j|s^{t-1})\frac{u_c(s^j)c_j(s^j)-u_\ell(s^j)n_j(s^j)}{u_c(s^{t-1})}\\&\quad-k_t(s^{t-1}),\end{aligned} \tag{16.14.3}$$

where we have invoked conditions (16.8.5a) and (16.8.5b). Suppose now $s$ follows a Markov process. Then recall from earlier that the allocations from period 1 onward can be described by time-invariant allocation rules with the current state $s$ and beginning-of-period capital stock $k$ as arguments. Thus, equation (16.14.3) implies that the end-of-period government debt is also a function of the state vector $(s,k)$, since the current state fully determines the end-of-period capital stock and is the only information needed to form conditional expectations of future states. Putting together the lessons of this section with earlier ones, reliance on state-contingent debt and/or state-contingent capital taxes enables the government to avoid any lingering effects on indebtedness from past shocks to government expenditures and past productivity shocks that affected labor tax revenues.

This striking lack of history dependence contradicts the extensive history-dependence of the stock of government debt that Robert Barro (1979) identified as one of the salient characteristics of his model of optimal fiscal policy. According to Barro, government debt should be cointegrated with tax revenues, which in turn should follow a random walk, with innovations that are perfectly correlated with innovations in the government expenditure process. Important aspects of such behavior of government debt seem to be observed. For example, Sargent and Velde (1995) display long series of government debt for eighteenth century Britain that more closely resembles the outcome from Barro's model than from Lucas and Stokey's. Partly inspired by those observations, Aiyagari, Marcet, Sargent, and Seppälä (2002) returned to the environment of Lucas and Stokey's model and altered the market structure in a way that brought outcomes closer to Barro's. We create their model by closing almost all of the markets that Lucas and Stokey had allowed.[15]

### 16.15. Taxation without state-contingent debt

Returning to Lucas and Stokey's (1983) model without physical capital, we follow Aiyagari, Marcet, Sargent, and Seppälä (2002) and study optimal taxation without state-contingent debt. As in our earlier Lucas and Stokey analysis, we do this by deleting capital tax revenues and imposing the equilibrium wage rate $w_t(s^t)=1$ in government budget constraint (16.8.3). Now we also replace state-contingent debt with risk-free one-period government bonds. In period $t$ and history $s^t$, let $b_{t+1}(s^t)$ be the amount of government indebtedness carried over to and maturing in period $t+1$, denominated in time $(t+1)$ goods. The notation $b_{t+1}(s^t)$ is meant to indicate that one-period debt carried into time $t+1$ must be measurable with respect to time $t$ information, namely, $s^t$. This is a concise way of specifying that the debt is risk-free from the point of view of time $t$ information. The market value at time $t$ of that government indebtedness equals $b_{t+1}(s^t)$ divided by the risk-free gross interest rate between periods $t$ and $t+1$, denoted $R_t(s^t)$. Thus, the government's budget constraint in period $t$ at history $s^t$ becomes

$$b_t(s^{t-1})=\tau_t^n(s^t)n_t(s^t)-g_t(s_t)-T_t(s^t)+\frac{b_{t+1}(s^t)}{R_t(s^t)}, \tag{16.15.1}$$

where we have included the possibility of a nonnegative lump-sum transfer $T_t(s^t)\geq 0$ to the representative household. In an allocation that solves the Ramsey problem and that levies distorting taxes on labor, why would the government ever want to hand revenues back to the representative household? That would not happen in an economy with state-contingent debt, since any such allocation could be improved by lowering distortionary taxes rather than handing out lump-sum transfers. But without state-contingent debt, there are circumstances that induce a government to make lump-sum transfers.

We proceed to eliminate taxes and prices so that we can express government budget sets solely in terms of allocations and any nonnegative lump-sum transfers. Note that, given equilibrium wage $w_t(s^t)=1$, expression (16.8.5a) for the representative household's optimal marginal rate of substitution between consumption and leisure is

$$\frac{u_\ell(s^t)}{u_c(s^t)}=1-\tau_t^n(s^t) \tag{16.15.2}$$

and that the consumption Euler equation for the representative household able to trade risk-free debt with one-period gross interest rate $R_t(s^t)$ is

$$\frac{1}{R_t(s^t)}=\sum_{s^{t+1}|s^t}\beta\pi_{t+1}(s^{t+1}|s^t)\frac{u_c(s^{t+1})}{u_c(s^t)}. \tag{16.15.3}$$

We substitute resource constraint (16.12.1) into the the net-of-interest government surplus, $\tau_t^n(s^t)n_t(s^t)-g_t(s_t)-T_t(s^t)$, and use first-order condition (16.15.2) to eliminate the labor tax rate and so express the net-of-interest government surplus as

$$\left[1-\frac{u_\ell(s^t)}{u_c(s^t)}\right]\left[c_t(s^t)+g_t(s_t)\right]-g_t(s_t)-T_t(s^t)\equiv z\left[c_t(s^t),g_t(s_t),T_t(s^t)\right]. \tag{16.15.4}$$

Adopting the same convention as used for the utility function, we let $z(s^t)$ denote the value of the net-of-interest government surplus function at time $t$ history $s^t$, evaluated at an allocation (and any lump-sum transfer) to be understood from the context.

Substituting expressions (16.15.3) and (16.15.4) into the government's budget constraint (16.15.1) yields:

$$b_t(s^{t-1})=z(s^t)+b_{t+1}(s^t)\sum_{s^{t+1}|s^t}\beta\pi_{t+1}(s^{t+1}|s^t)\frac{u_c(s^{t+1})}{u_c(s^t)}. \tag{16.15.5}$$

In order to solve the government's budget constraint forward, we move the multiplicative factor $b_{t+1}(s^t)$ inside of the summation sign in (16.15.5). Next, for each summation term indexed by $s_{t+1}$ in (16.15.5), we use period $t+1$ history $s^{t+1}$ version of (16.15.1) to substitute out for $b_{t+1}(s^t)$:

$$b_t(s^{t-1})=z(s^t)+\sum_{s^{t+1}|s^t}\beta\pi_{t+1}(s^{t+1}|s^t)\frac{u_c(s^{t+1})}{u_c(s^t)}\cdot\left[z(s^{t+1})+\frac{b_{t+2}(s^{t+1})}{R_{t+1}(s^{t+1})}\right].$$

After similar repeated substitutions for all future occurrences of government indebtedness, and by invoking versions of the natural debt limits defined in chapters 8 and 18, we arrive at a final expression:

$$b_t(s^{t-1})=\sum_{j=0}^{\infty}\sum_{s^{t+j}|s^t}\beta^j\pi_{t+j}(s^{t+j}|s^t)\frac{u_c(s^{t+j})}{u_c(s^t)}z(s^{t+j}). \tag{16.15.6}$$

Equation (16.15.6) at time $t=0$ and initial state $s^0$ becomes the implementability condition on a Ramsey allocation that Lucas and Stokey (1983) imposed:

$$b_0(s^{-1})=E_0\sum_{j=0}^{\infty}\beta^j\frac{u_c(s^j)}{u_c(s^0)}z(s^j). \tag{16.15.7}$$

Lucas and Stokey's implementability condition applies to our model with only risk-free debt. But while equation (16.15.7) is the only implementability condition in Lucas and Stokey's complete markets model, many more implementability conditions must be satisfied in the economy with only one-period risk-free debt. In particular, according to equation (16.15.6), we must now also impose that

$$b_t(s^{t-1})=E_t\sum_{j=0}^{\infty}\beta^j\frac{u_c(s^{t+j})}{u_c(s^t)}z(s^{t+j}) \tag{16.15.8}$$

hold for all $t\geq 0$ and for all $s^t$. As Aiyagari et al. (2002) note, these additional restrictions require that the right sides of (16.15.8) must be measurable with respect to $s^{t-1}$ for all $t, s^t$.

Having deduced the implementability conditions, we can now pose the Ramsey problem as

$$\max_{\{c_t(s^t),b_{t+1}(s^t)\}} E_0\sum_{t=0}^{\infty}\beta^t u\left(c_t(s^t),1-c_t(s^t)-g_t(s_t)\right)$$

subject to

$$E_0\sum_{j=0}^{\infty}\beta^j\frac{u_c(s^j)}{u_c(s^0)}z(s^j)\geq b_0(s^{-1}); \tag{16.15.9a}$$

$$E_t\sum_{j=0}^{\infty}\beta^j\frac{u_c(s^{t+j})}{u_c(s^t)}z(s^{t+j})=b_t(s^{t-1}),\quad\text{for all }s^t; \tag{16.15.9b}$$

given $b_0(s^{-1})$.

Here we have substituted the resource constraint (16.12.1) into the utility function, and to simplify the exposition, we temporarily proceed under the presumption that non-negative lump-sum transfers are not part of the Ramsey plan. Subsection 16.15.3 offers an example where lump-sum transfers are needed along some equilibrium paths.

To form a Lagrangian for the Ramsey problem, we let $\gamma_0(s^0)$ be a nonnegative Lagrange multiplier on constraint (16.15.9a). As in the economy with state-contingent debt, this multiplier is strictly positive if the government must resort to distortionary taxation and is zero otherwise. To represent the assumption that markets in state-contingent securities are closed and that only a market in a risk-free security is open we attach a stochastic process $\{\gamma_t(s^t)\}_{t=1}^{\infty}$ of Lagrange multipliers to implementability conditions (16.15.9b). These multipliers might be positive or negative, depending on the directions in which the constraints are binding:

$$\gamma_t(s^t)\geq(\leq)\ 0\quad\text{if the constraint is binding in the direction}$$

$$E_t\sum_{j=0}^{\infty}\beta^j\frac{u_c(s^{t+j})}{u_c(s^t)}z(s^{t+j})\geq(\leq)\ b_t(s^{t-1}).$$

A negative multiplier $\gamma_t(s^t)<0$ indicates that if we could relax constraint (16.15.9b), we would like to *increase* the beginning-of-period indebtedness at that particular realization of history $s^t$, which would presumably enable us to reduce beginning-of-period indebtedness for some other history. In particular, as we will soon see from first-order conditions for the Ramsey problem, there would then exist another realization $\tilde s^t$ with the same history up until the previous period, i.e., $\tilde s^{t-1}=s^{t-1}$, but where the multiplier on constraint (16.15.9b) takes on a positive value $\gamma_t(\tilde s^t)>0$. All of this is symptomatic of the government's inability to use state-contingent debt; with only risk-free debt available, the government is forced to allocate the same amount of debt to all next period states $s_{t+1}$.

We apply two transformations to the Lagrangian. We multiply constraint (16.15.9a) by $u_c(s^0)$ and constraints (16.15.9b) by $\beta^t u_c(s^t)$. The Lagrangian then becomes

$$\begin{aligned}J&=E_0\sum_{t=0}^{\infty}\beta^t\left\{u(c_t(s^t),1-c_t(s^t)-g_t(s_t))\right.\\&\quad\left.+\gamma_t(s^t)\left[E_t\sum_{j=0}^{\infty}\beta^j u_c(s^{t+j})z(s^{t+j})-u_c(s^t)b_t(s^{t-1})\right]\right\}\\&=E_0\sum_{t=0}^{\infty}\beta^t\left\{u(c_t(s^t),1-c_t(s^t)-g_t(s_t))\right.\\&\quad\left.+\Psi_t(s^t)u_c(s^t)z(s^t)-\gamma_t(s^t)u_c(s^t)b_t(s^{t-1})\right\},\end{aligned} \tag{16.15.10a}$$

where the second equality invokes the law of iterated expectations, Abel's summation formula[16]

$$\Psi_t(s^t)=\Psi_{t-1}(s^{t-1})+\gamma_t(s^t), \tag{16.15.10b}$$

and $\Psi_{-1}(s^{-1})=0$. First-order conditions with respect to $c_t(s^t)$ can be expressed as

$$u_c(s^t)-u_\ell(s^t)+\Psi_t(s^t)\left\{[u_{cc}(s^t)-u_{c\ell}(s^t)]z(s^t)+u_c(s^t)z_c(s^t)\right\}-\gamma_t(s^t)[u_{cc}(s^t)-u_{c\ell}(s^t)]b_t(s^{t-1})=0, \tag{16.15.11a}$$

and with respect to $b_{t+1}(s^t)$ as

$$E_t\left[\gamma_{t+1}(s^{t+1})u_c(s^{t+1})\right]=0. \tag{16.15.11b}$$

If we substitute $z(s^t)$ from equation (16.15.4) and its derivative $z_c(s^t)$ into first-order condition (16.15.11a), we notice just two differences from condition (16.12.4) that characterized a Ramsey optimal allocation in Lucas and Stokey's economy with state-contingent government debt. First, the term involving $b_t(s^{t-1})$ in first-order condition (16.15.11a) does not appear in expression (16.12.4). This term again comes from the constraint that beginning-of-period government indebtedness must be the same across all realizations of next period's state, a constraint that is not present when government debt can be state contingent. Second, the Lagrange multiplier $\Psi_t(s^t)$ in first-order condition (16.15.11a) may change over time in response to realizations of the state, while the multiplier $\Phi$ in expression (16.12.4) is time invariant.

Among other things, we want to learn whether the optimal allocation without state-contingent government debt might eventually be characterized by an expression similar to (16.12.4), i.e., whether the Lagrange multiplier $\Psi_t(s^t)$ might converge to a constant, so that from then on, the absence of state-contingent debt no longer binds. We shall investigate this question in the next subsection.

#### 16.15.1. Future values of $\{g_t\}$ become deterministic

Aiyagari et al. (2002) prove that if $\{g_t(s_t)\}$ has absorbing states in the sense that $g_t=g_{t-1}$ almost surely for $t$ large enough, then $\Psi_t(s^t)$ converges when $g_t(s_t)$ enters an absorbing state. The optimal tail allocation for this economy without state-contingent government debt coincides with the allocation of an economy with state-contingent debt that would have occurred under the same shocks, but for different initial debt. That is, the limiting random variable $\Psi_\infty$ would then play the role of the single multiplier in an economy with state-contingent debt because, as noted above, the first-order condition (16.15.11a) would then be the same as expression (16.12.4), where $\Phi=\Psi_\infty$. The value of $\Psi_\infty$ depends on the realization of the government expenditure path. If the absorbing state is reached after many bad shocks (high values of $g_t(s_t)$), the government would have accumulated high debt, and convergence would occur to a contingent-debt economy with high initial debt and therefore a high value of the multiplier $\Phi$.

This particular result about convergence can be stated in more general terms, i.e., $\Psi_t(s^t)$ can be shown to converge if the future path of government expenditures eventually becomes deterministic, for example, if government expenditures eventually become constant. Once uncertainty about future government expenditures ceases, the government can thereafter attain the Ramsey allocation with one-period risk-free bonds, as described at the beginning of this chapter. In the present setup, this becomes apparent from examining first-order condition (16.15.11b) when there is no uncertainty: next period's nonstochastic marginal utility of consumption must be multiplied by a nonstochastic multiplier $\gamma_{t+1}=0$ in order for that first-order condition to be satisfied under certainty. The zero value of all future multipliers $\{\gamma_t\}$ implies convergence of $\Psi_t(s^t)=\Psi_\infty$, and we return to our earlier logic where expression (16.12.4) with $\Phi_t=\Psi_\infty$ characterizes the optimal tail allocation for an economy without state-contingent government debt when there is no uncertainty.

#### 16.15.2. Stochastic $\{g_t\}$ but special preferences

To study whether $\Psi_t(s^t)$ can converge when $g_t(s_t)$ remains stochastic forever, it is helpful to substitute expression (16.15.10b) into first-order condition (16.15.11b)

$$E_t\left\{\left[\Psi_{t+1}(s^{t+1})-\Psi_t(s^t)\right]u_c(s^{t+1})\right\}=0,$$

which can be rewritten as

$$\begin{aligned}\Psi_t(s^t)&=E_t\left[\Psi_{t+1}(s^{t+1})\frac{u_c(s^{t+1})}{E_t u_c(s^{t+1})}\right]\\&=E_t\Psi_{t+1}(s^{t+1})+\frac{\operatorname{cov}_t\left(\Psi_{t+1}(s^{t+1}),u_c(s^{t+1})\right)}{E_t u_c(s^{t+1})}.\end{aligned} \tag{16.15.12}$$

Aiyagari et al. (2002) present a convergence result for a special class of utility functions that make the covariance term in equation (16.15.12) identically equal to zero, in particular, utility functions that are linear in consumption and additively separable from the utility of leisure. (See the preference specification in subsection 16.15.3.) That makes the marginal utility of consumption be constant so that expression (16.15.12) reduces to

$$\Psi_t(s^t)=E_t\Psi_{t+1}(s^{t+1}).$$

The stochastic process $\Psi_t(s^t)$ is evidently a nonnegative martingale. As described in equation (16.15.10b), $\Psi_t(s^t)$ fluctuates over time in response to realizations of the multiplier $\gamma_t(s^t)$ that can be either positive or negative; $\gamma_t(s^t)$ measures the marginal impact of news about the present value of government expenditures on the maximum utility attained by the Ramsey planner. The cumulative multiplier $\Psi_t(s^t)$ remains strictly positive so long as the government must resort to distortionary taxation either in the current period or for a possible realization of the state in a future period.

By a theorem of Doob (1953, p. 324), a nonnegative martingale like $\Psi_t(s^t)$ converges almost surely.[17] If the process for government expenditures is sufficiently stochastic, e.g., when $g_t(s_t)$ is stationary with a strictly positive variance, then Aiyagari et al. (2002) prove that $\Psi_t(s^t)$ converges almost surely to zero.

When setting $\Psi_\infty=\gamma_\infty=0$ in first-order condition (16.15.11a), it follows that a Ramsey tax policy must eventually lead to a first-best allocation with $u_c(s^t)=u_\ell(s^t)$, i.e., $\tau^n_\infty=0$. This implies that government assets converge to a level always sufficient to support government expenditures from interest earnings alone. Unspent interest earnings on government-owned assets are returned to the households as positive lump-sum transfers. Such transfers occur when government expenditures fall below their maximum possible level.

A proof that $\Psi_t(s^t)$ converges to zero and that government assets eventually become large enough to finance all future government expenditures can be constructed along lines used in our chapter 17 analysis of self-insurance with incomplete markets. Like the analysis there, we can appeal to a martingale convergence theorem and use an argument based on contradictions to rule out convergence to any number other than zero. To establish a contradiction in the present setting, suppose that $\Psi_t(s^t)$ does not converge to zero but rather to a strictly positive limit, $\Psi_\infty>0$. According to our argument above, the Ramsey tail allocation for this economy without state-contingent government debt will then coincide with the allocation of an economy that has state-contingent debt and a particular initial debt level. It follows that these two economies should have identical labor tax rates supporting that optimal tail allocation. But Aiyagari et al. (2002) show that a government that follows such a tax policy and has access only to risk-free bonds to absorb stochastic surpluses and deficits will with positive probability either see its debt grow without bound or watch its assets grow without bound, two outcomes that are inconsistent with an optimal allocation. A heuristic explanation is as follows. The government in an economy with state-contingent debt uses these debt instruments as an “insurance policy” to smooth taxes across realizations of the state. The government's lack of access to such “insurance” when only risk-free bonds are available means that implementing those very same tax rates, unresponsive as they are to realizations of the state, would expose the government to a positive probability of seeing either its debt level or its asset level drift off to infinity. But that contradicts a supposition that such a tax policy would be optimal in an economy without state-contingent debt. First, it is impossible for government debt to grow without bound, because households would not be willing to lend to a government that violates its natural borrowing limit. Second, it is not optimal for the government to accumulate assets without bound, because welfare could then be increased by cutting tax rates in some periods and thereby reducing the deadweight loss of taxation.[18] Therefore, we conclude that $\Psi_t(s^t)$ cannot converge to a nonnegative limit other than zero.

For more general preferences and ample randomness in government expenditures, Aiyagari et al. (2002) cannot characterize the limiting dynamics of $\Psi_t(s^t)$ except to rule out convergence to a strictly positive number. So at least two interesting possibilities remain: $\Psi(s^t)$ may converge to zero or it may have a nondegenerate distribution in the limit.

#### 16.15.3. Example 3 revisited: $g_t=0$ for $t\neq T$, and $g_T$ is stochastic

To illustrate differences in optimal tax policies between economies with and without state-contingent government debt, we revisit our example 3 in subsection 16.13.3 when now the government has access only to risk-free bonds.[19] We assume that the household's utility function is quasi-linear:

$$u\left(c_t(s^t),\ell_t(s^t)\right)=c_t(s^t)+H\left(\ell_t(s^t)\right),$$

where $H_\ell>0$, $H_{\ell\ell}<0$ and $H_{\ell\ell\ell}>0$. We assume that $H_\ell(0)=\infty$ and $H_\ell(1)<1$ to guarantee that the first-best allocation without distortionary taxation has an interior solution for leisure. With these preferences, the first-order condition (16.15.11a) with respect to consumption simplifies to

$$u_c(s^t)-u_\ell(s^t)+\Psi_t(s^t)u_c(s^t)z_c(s^t)=0,$$

which for our quasi-linear preference specification becomes

$$\begin{aligned}&\left[1+\Psi_t(s^t)\right]\left\{1-H_\ell\left(1-c_t(s^t)-g_t(s_t)\right)\right\}\\&\quad=-\Psi_t(s^t)H_{\ell\ell}\left(1-c_t(s^t)-g_t(s_t)\right)\left[c_t(s^t)+g_t(s_t)\right].\end{aligned} \tag{16.15.13}$$

As in our analysis of this example when there are complete state-contingent debt markets, we assume that $g_T=g>0$ with probability $\alpha$ and $g_T=0$ with probability $1-\alpha$. We also retain our assumption that the government starts with no assets or debt, $b_0(s^{-1})=0$, so that the multiplier on constraint (16.15.9a) is strictly positive, $\gamma_0(s^0)=\Psi_0(s^0)>0$. Since no additional information about future government expenditures is revealed in periods $t<T$, it follows that the multiplier $\Psi_t(s^t)=\Psi_0(s^0)\equiv\Psi_0>0$ for $t<T$. Given the multiplier $\Psi_0$, the optimal consumption level for $t<T$, denoted $c_0$, satisfies the following version of first-order condition (16.15.13):

$$[1+\Psi_0]\{1-H_\ell(1-c_0)\}=-\Psi_0 H_{\ell\ell}(1-c_0)c_0. \tag{16.15.14}$$

In period $T$, there are two possible values of $g_T$, and hence the stochastic multiplier $\gamma_T(s^T)$ can take two possible values, one negative value and one positive value, according to first-order condition (16.15.11b); $\gamma_T(s^T)$ is negative if $g_T=0$ because that represents good news that should cause the multiplier $\Psi_T(s^T)$ to fall. In fact, the multiplier $\Psi_T(s^T)$ falls all the way to zero if $g_T=0$ because the government would then never again have to resort to distortionary taxation. And any tax revenues raised in earlier periods and carried over as government-owned assets would then also be handed back to the households as a lump-sum transfer. If, on the other hand, $g_T=g>0$, then $\gamma_T(s^T)\equiv\gamma_T$ is strictly positive and the optimal consumption level for $t>T$, denoted $\tilde c$, would satisfy the following version of first-order condition (16.15.13)

$$[1+\Psi_0+\gamma_T]\{1-H_\ell(1-\tilde c)\}=-[\Psi_0+\gamma_T]H_{\ell\ell}(1-\tilde c)\tilde c. \tag{16.15.15}$$

In response to $\gamma_T>0$, the multiplicative factors within square brackets have increased on both sides of equation (16.15.15) but proportionately more on the right side. Because both equations (16.15.14) and (16.15.15) must hold with equality at the optimal allocation, it follows that the change from $c_0$ to $\tilde c$ has to be such that $\{1-H_\ell(1-c)\}$ increases proportionately more than $-\{H_{\ell\ell}(1-c)c\}$. Since the former expression is decreasing in $c$ and the latter expression is increasing in $c$, we can conclude that $\tilde c<c_0$ and hence that the implied labor tax rate is raised for all periods $t>T$ if government expenditures turn out to be strictly positive in period $T$.

It is evident from this example that a government with access to risk-free bonds only cannot smooth tax rates across different realizations of the state.

Recall that the optimal tax policy with state-contingent debt prescribed a constant tax rate for all $t\neq T$ regardless of the realization of $g_T$. Note also that, as promised earlier, the multiplier $\Psi_t(s^t)$ in the economy without state-contingent debt does converge when the future path of government expenditures becomes deterministic in period $T$. In our example, $\Psi_t(s^t)$ converges either to zero or to $(\Psi_0+\gamma_T)>0$, depending on the realization of government expenditures. Starting from period $T+1$, the tail of the Ramsey allocation coincides with the allocation of an economy with state-contingent debt that would have occurred under the same shocks, but for different initial debt, either a strictly negative debt level associated with $\Phi=0$, if $g_T=0$, or a strictly positive debt level that would correspond to $\Phi=\Psi_0+\gamma_T$, if $g_T=g>0$.

It is instructive to consider two realizations of such a state-contingent-debt economy in which time-invariant multipliers satisfy $\Phi=0$ and $\Phi=\Psi_0+\gamma_T$, respectively. These are two economies whose tail allocations after period $T$ coincide with those of our economy without state-contingent debt under the realizations $g_T=0$ and $g_T=g>0$, respectively. A state-contingent-debt economy with multiplier $\Phi=0$ means that its government has never had to rely on any distortionary taxation, and hence, the government must initially have owned enough claims against the private sector to finance the stochastic government expenditure in period $T$. Thus, by using the equilibrium prices of state-contingent claims at a first-best allocation, i.e., when there is never any distortionary taxation, we can compute the strictly negative initial debt level that would suffice to finance a government expenditure of $g>0$ with probability $\alpha$ in period $T$. If the government's initial claims against the private sector exceed that critical number, excess government assets would be handed back lump-sum to the representative household.

Now consider the state-contingent-debt economy with multiplier $\Phi=\Psi_0+\gamma_T$. Its initial government debt level must be strictly positive for the following reasons. Recall that the economy without state-contingent debt starts with a zero initial debt level, and as we have shown, its Ramsey plan involves an increase in the tax rate after the unfortunate realization of $g_T=g>0$. In contrast, the government in the state-contingent-debt economy levies the same tax rate for all $t\neq T$, and for it to have chosen in all those periods the proposed eventual high tax rate of the economy without state-contingent debt, the initial government debt level of the state-contingent-debt economy must have been larger than zero.

We end with some reflections on welfare and commitment. The representative household is *ex ante* better off when the government can use state-contingent claims because the Pareto problem for that economy has fewer constraints than it does in an economy in which the government is constrained to use only risk-free bonds. It is also true that the representative household of the risk-free bonds only economy is *ex post* better off under the tail allocation after period $T$ if the state $g_T=0$ is realized, after which there would never be any distortionary taxation in the economy without state-contingent debt. A tail allocation without distortionary taxation would tempt a government facing that tail government expenditure sequence but finding itself indebted after period $T$. Since the government will never again need access to financial markets to finance any government expenditures, if it were offered a choice to do so, the government would want to renege on any existing government debt in order to make the representative household better off. Yes, the representative household would lose from not receiving payments on its holdings of government debt, but that loss would be outweighed by the gain from never again having to pay any distortionary taxes. This mental experiment is simply not allowed here because the Ramsey problem has been structured from the beginning so that a government can never renege on its liabilities, and the household's behavior relies on that. If households had anticipated that a government would ever renege on its liabilities, it would not have bought the government debt in the first place. This circle of concerns will be the topic of chapters 24 and 25 when we study governments that lack the ability to commit and must therefore rely on ‘credible government policies.’ A government policy is credible if the government has incentives to adhere to it in all periods and under all circumstances.

---

> **[Note 7]**　The optimal tax policy is in general time inconsistent, as studied in chapter 27 and as indicated by the preceding discussion about taxation of initial capital. However, Lucas and Stokey (1983) show that the optimal tax policy in the model without physical capital can be made time consistent if the government can issue debt at all maturities (and so is not restricted to issue only one-period debt as in our formulation). There exists a period-by-period strategy for structuring a term structure of history-contingent claims that preserves the initial Ramsey allocation $\{c_t(s^t),n_t(s^t);\forall s^t\}_{t\geq 0}$ as the Ramsey allocation for the continuation economy. By induction, the argument extends to subsequent periods. Alvarez, Kehoe and Neumeyer (2004) apply the argument to the maturity structure of both real and nominal bonds in a monetary economy. For a class of economies where the Friedman rule of setting nominal interest rates to zero is optimal under commitment, they show that optimal monetary and fiscal policies are time consistent. When the Friedman rule is optimal, households are satiated with money balances – as if money has disappeared – so that the economy is equivalent to a real economy with one consumption good and labor.

> **[Note 8]**　To see that the quadratic term in equation (16.12.7a) is negative, complete the square by adding and subtracting the quantity $n^2 u_{\ell c}^2/u_{cc}$ (where we have suppressed the time subscript and the argument $s^t$):
>
> $$c^2u_{cc}-2ncu_{\ell c}+n^2u_{\ell\ell}+n^2\frac{u_{\ell c}^2}{u_{cc}}-n^2\frac{u_{\ell c}^2}{u_{cc}}=u_{cc}\left(c^2-2nc\frac{u_{\ell c}}{u_{cc}}+n^2\frac{u_{\ell c}^2}{u_{cc}^2}\right)+\left(u_{\ell\ell}-\frac{u_{\ell c}^2}{u_{cc}}\right)n^2$$
>
> $$=u_{cc}\left(c-\frac{u_{\ell c}}{u_{cc}}n\right)^2+\frac{u_{cc}u_{\ell\ell}-u_{\ell c}^2}{u_{cc}}n^2.$$
>
> Since the conditions for a strictly concave $u$ are $u_{cc}<0$ and $u_{cc}u_{\ell\ell}-u_{\ell c}^2>0$, it follows immediately that the quadratic term in equation (16.12.7a) is negative. The same argument applies to the quadratic term in equation (16.12.7b).

> **[Note 9]**　In these equations, by $\vec{u}_c\vec{n}$, for example, we mean element-by-element multiplication of the two vectors.

> **[Note 10]**　Here $(I-\beta\Pi)^{-1}$ is the resolvent operator of section 2.2.5 of chapter 2.

> **[Note 11]**　A sufficiently large parameter value $\kappa$ ensures that $n<1$, and because the utility function satisfies an Inada condition $u_c\to\infty$ as $c\to 0$, consumption will be strictly positive in an equilibrium and hence, $n>0$.

> **[Note 12]**　A higher $b_0$ is associated with a higher multiplier $\Phi$, so the product $\Phi b_0$ in expression (16.13.1b) is unequivocally increasing in $b_0$.

> **[Note 13]**　Aiyagari, Marcet, Sargent, and Seppälä (2002) offer a qualification to the importance of state-contingent government debt in the model of Lucas and Stokey (1983). In numerical simulations, they explore Ramsey outcomes under the assumption that contingent claims cannot be traded. (We present their setup in section 16.15.) They find that the incomplete markets Ramsey allocation is very close to the complete markets Ramsey allocation. This proximity comes from the Ramsey policy's use of self-insurance through risk-free borrowing and lending with households. Compare this outcome to our chapter 18 on heterogeneous agents and how self-insurance can soften the effects of market incompleteness.

> **[Note 14]**　An alternative way to express this statement about example 3 is that time $t$ must be added to the state $s_t$ to acquire an augmented state that is Markov.

> **[Note 15]**　Werning (2007) extends the Lucas-Stokey model in another interesting direction. He assumes that there are complete markets in consumption, that agents are heterogeneous in the efficiencies of their labor supplies, and that taxes can be nonlinear functions of labor earnings. For example, with affine, rather than linear taxes, he explores how distorting taxes on labor are imposed to redistribute income as well as to raise revenues for financing expenditures. Without heterogeneity of labor efficiencies, no distorting taxes on labor are imposed.

> **[Note 16]**　See Apostol (1974, p. 194). For another application, see chapter 21, page 894.

> **[Note 17]**　For a discussion of the martingale convergence theorem, see the appendix to chapter 17.

> **[Note 18]**　Aiyagari et al. (2002, lemma 3) suggest that unbounded growth of government-owned assets constitutes a contradiction because it violates a lower bound on debt, or an “asset limit.” But we doubt this argument, since a government can trivially avoid violating any asset limit by making positive lump-sum transfers to the households. A correct proof should instead be based on the existence of welfare improvements associated with cutting distortionary taxes instead of making any such lump-sum transfers to households.

> **[Note 19]**　Our first two examples in subsections 16.13.1 and 16.13.2, respectively, involve no uncertainty, so the issue of state-contingent debt does not arise. Hence the optimal tax policy is unaltered in those two examples.
