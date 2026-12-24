---
title: "Chapter 15 Economic Growth"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "670-691"
printed_pages: "631-652"
transcribed: "2026-12-24"
---

## Chapter 15 Economic Growth

### 15.1. Introduction

This chapter describes basic nonstochastic models of sustained economic growth. We begin by describing a benchmark exogenous growth model in which sustained growth is driven by exogenous growth in labor productivity. Then we turn our attention to several endogenous growth models in which sustained growth of labor productivity is somehow *chosen* by the households in the economy. We describe several models that differ in whether the equilibrium market economy matches what a benevolent planner would choose. Where the market outcome doesn't match the planner's outcome, there can be room for welfare-improving government interventions. The objective of the chapter is to shed light on the mechanisms at work in different models. We facilitate comparison by using the same production function and simply changing the meaning of one argument.

In the spirit of Arrow's (1962) model of learning by doing, Romer (1986) presents an endogenous growth model in which the accumulation of capital (or knowledge) is associated with a positive externality on the available technology. The aggregate of all agents' holdings of capital is positively related to the level of technology, which in turn interacts with individual agents' savings decisions and thereby determines the economy's growth rate. Thus, the households in this economy are *choosing* how fast the economy is growing, but they do so in an unintentional way. The competitive equilibrium growth rate is less than the socially optimal one.

Another approach assumes that all production factors are reproducible. Following Uzawa (1965), Lucas (1988) formulates a model with accumulation of both physical and human capital. The joint accumulation of all inputs ensures that growth will not come to a halt even though each individual factor in the final-good production function is subject to diminishing returns. In the absence of externalities, the growth rate in the competitive equilibrium coincides with the social optimum.

Romer (1987) constructs a model in which agents can choose to engage in research that produces technological improvements. Each invention represents a technology for producing a new type of intermediate input that can be used in the production of final goods without affecting the marginal product of existing intermediate inputs. The introduction of new inputs enables the economy to experience sustained growth even though each intermediate input taken separately is subject to diminishing returns. In a decentralized equilibrium, private agents will expend resources on research only if they are granted property rights over their inventions. Under the assumption of infinitely lived patents, Romer solves for a monopolistically competitive equilibrium that exhibits the classic tension between static and dynamic efficiency. Patents and the associated market power are necessary for there to be research and new inventions in a decentralized equilibrium, while the efficient production of existing intermediate inputs would require marginal-cost pricing, that is, the abolition of granted patents. The monopolistically competitive equilibrium is characterized by smaller supplies of intermediate inputs and a lower growth rate than is socially optimal.

Finally, we revisit the question of when nonreproducible factors may not pose an obstacle to growth. Rebelo (1991) shows that even if there are nonreproducible factors in fixed supply in a neoclassical growth model, sustained growth is possible if there is a “core” of capital goods that is produced without direct or indirect use of the nonreproducible factors. Because of the ever-increasing relative scarcity of a nonreproducible factor, Rebelo finds that its price increases over time relative to a reproducible factor. Romer (1990) assumes that research requires the input of labor and not only goods as in his earlier model (1987). Now, if labor is in fixed supply and workers' innate productivity is constant, it follows immediately that growth must asymptotically come to an halt. To make sustained growth feasible, we can take a cue from our earlier discussion. One modeling strategy would be to introduce an externality that enhances researchers' productivity, and an alternative approach would be to assume that researchers can accumulate human capital. Romer adopts the first type of assumption, and we find it instructive to focus on its role in overcoming a barrier to growth that nonreproducible labor would otherwise pose.

### 15.2. The economy

The economy has a constant population of a large number of identical agents who order consumption streams $\{c_t\}_{t=0}^\infty$ according to

$$\sum_{t=0}^\infty\beta^t u(c_t),\ \text{with}\ \beta\in(0,1)\ \text{and}\ u(c)=\frac{c^{1-\sigma}-1}{1-\sigma}\ \text{for}\ \sigma\in[0,\infty), \tag{15.2.1}$$

and $\sigma=1$ is taken to be logarithmic utility.[1] Lowercase letters for quantities, such as $c_t$ for consumption, are used to denote individual variables, and uppercase letters stand for aggregate quantities.

> **[Note 1]**　By virtue of L'Hôpital's rule, the limit of $(c^{1-\sigma}-1)/(1-\sigma)$ is $\log(c)$ as $\sigma$ goes to 1.

For most part of our discussion of economic growth, the production function takes the form

$$F(K_t,X_t)=X_t f\bigl(\hat K_t\bigr),\quad \text{where}\ \hat K_t\equiv\frac{K_t}{X_t}. \tag{15.2.2}$$

That is, the production function $F(K,X)$ exhibits constant returns to scale in its two arguments, which via Euler's theorem on linearly homogeneous functions implies

$$F(K,X)=F_1(K,X)K+F_2(K,X)X, \tag{15.2.3}$$

where $F_i(K,X)$ is the derivative with respect to the $i$th argument (and $F_{ii}(K,X)$ will be used to denote the second derivative with respect to the $i$th argument). The input $K_t$ is physical capital with a rate of depreciation equal to $\delta$. New capital can be created by transforming one unit of output into one unit of capital. Past investments are reversible. It follows that the relative price of capital in terms of the consumption good must always be equal to 1. The second argument $X_t$ captures the contribution of labor. Its precise meaning will differ among the various setups that we will examine.

We assume that the production function satisfies standard assumptions of positive but diminishing marginal products,

$$F_i(K,X)>0,\quad F_{ii}(K,X)<0,\quad \text{for}\ i=1,2;$$

and the Inada conditions,

$$\lim_{K\to0}F_1(K,X)=\lim_{X\to0}F_2(K,X)=\infty,\qquad \lim_{K\to\infty}F_1(K,X)=\lim_{X\to\infty}F_2(K,X)=0,$$

which imply

$$\lim_{\hat K\to0}f'\bigl(\hat K\bigr)=\infty,\qquad \lim_{\hat K\to\infty}f'\bigl(\hat K\bigr)=0. \tag{15.2.4}$$

We will also make use of the mathematical fact that a linearly homogeneous function $F(K,X)$ has first derivatives $F_i(K,X)$ homogeneous of degree 0; thus, the first derivatives are only functions of the ratio $\hat K$. In particular, we have

$$F_1(K,X)=\frac{\partial X f(K/X)}{\partial K}=f'\bigl(\hat K\bigr), \tag{15.2.5a}$$

$$F_2(K,X)=\frac{\partial X f(K/X)}{\partial X}=f\bigl(\hat K\bigr)-f'\bigl(\hat K\bigr)\hat K. \tag{15.2.5b}$$

#### 15.2.1. Balanced growth path

We seek additional technological assumptions to generate market outcomes with steady-state growth of consumption at a constant rate $1+\mu=c_{t+1}/c_t$. The literature uses the term “balanced growth path” to denote a situation where all endogenous variables grow at constant (but possibly different) rates. Along such a steady-state growth path (and during any transition toward the steady state), the return to physical capital must be such that households are willing to hold the economy's capital stock.

In a competitive equilibrium where firms rent capital from the agents, the rental payment $r_t$ is equal to the marginal product of capital,

$$r_t=F_1(K_t,X_t)=f'\bigl(\hat K_t\bigr). \tag{15.2.6}$$

Households maximize utility given by equation (15.2.1) subject to the sequence of budget constraints

$$c_t+k_{t+1}=r_t k_t+(1-\delta)k_t+\chi_t, \tag{15.2.7}$$

where $\chi_t$ stands for labor-related budget terms. The first-order condition with respect to $k_{t+1}$ is

$$u'(c_t)=\beta u'(c_{t+1})(r_{t+1}+1-\delta). \tag{15.2.8}$$

After using equations (15.2.1) and (15.2.6) in equation (15.2.8), we arrive at the following equilibrium condition:

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta\left[f'\bigl(\hat K_{t+1}\bigr)+1-\delta\right]. \tag{15.2.9}$$

We see that a constant consumption growth rate on the left side is sustained in an equilibrium by a constant rate of return on the right side. It was also for this reason that we chose the class of utility functions in equation (15.2.1) that exhibits a constant intertemporal elasticity of substitution. These preferences allow for balanced growth paths.[2]

> **[Note 2]**　To ensure well-defined maximization problems, a maintained assumption throughout the chapter is that parameters are such that any derived consumption growth rate $1+\mu$ yields finite lifetime utility; i.e., the implicit restriction on parameter values is that $\beta(1+\mu)^{1-\sigma}<1$. To see that this condition is needed, substitute the consumption sequence $\{c_t\}_{t=0}^\infty=\{(1+\mu)^t c_0\}_{t=0}^\infty$ into equation (15.2.1).

Equation (15.2.9) makes clear that capital accumulation alone cannot sustain steady-state consumption growth when the labor input $X_t$ is constant over time, $X_t=L$. Given the second Inada condition in equations (15.2.4), the limit of the right side of equation (15.2.9) is $\beta(1-\delta)$ when $\hat K$ approaches infinity. The steady state with a constant labor input must therefore be a constant consumption level and a capital-labor ratio $\hat K^\star$ given by

$$f'\bigl(\hat K^\star\bigr)=\beta^{-1}-(1-\delta). \tag{15.2.10}$$

In chapter 5 we derived a closed-form solution for the transition dynamics toward such a steady state in the case of logarithmic utility, a Cobb-Douglas production function, and $\delta=1$.

### 15.3. Exogenous growth

As in Solow's (1956) classic article, the simplest way to ensure steady-state consumption growth is to postulate exogenous labor-augmenting technological change at the constant rate $1+\mu\ge 1$,

$$X_t=A_t L,\quad \text{with}\ A_t=(1+\mu)A_{t-1},$$

where $L$ is a fixed stock of labor. Our conjecture is then that both consumption and physical capital will grow at that same rate $1+\mu$ along a balanced growth path. The same growth rate of $K_t$ and $A_t$ implies that the ratio $\hat K$ and therefore the marginal product of capital remain constant in the steady state. A time-invariant rate of return is in turn consistent with households choosing a constant growth rate of consumption, given the assumption of isoelastic preferences.

Evaluating equation (15.2.9) at a steady state, the optimal ratio $\hat K^\star$ is given by

$$(1+\mu)^\sigma=\beta\left[f'\bigl(\hat K^\star\bigr)+1-\delta\right]. \tag{15.3.1}$$

While the steady-state consumption growth rate is exogenously given by $1+\mu$, the endogenous steady-state ratio $\hat K^\star$ is such that the implied rate of return on capital induces the agents to choose a consumption growth rate of $1+\mu$. As can be seen, a higher degree of patience (a larger $\beta$), a higher willingness intertemporally to substitute (a lower $\sigma$), and a more durable capital stock (a lower $\delta$) each yield a higher ratio $\hat K^\star$, and therefore more output (and consumption) at a point in time, but the growth rate remains fixed at the rate of exogenous labor-augmenting technological change. It is straightforward to verify that the competitive equilibrium outcome is Pareto optimal, since the private return to capital coincides with the social return.

Physical capital is compensated according to equation (15.2.6), and labor is also paid its marginal product in a competitive equilibrium,

$$w_t=F_2(K_t,X_t)\frac{dX_t}{dL}=F_2(K_t,X_t)A_t. \tag{15.3.2}$$

So, by equation (15.2.3), we have

$$r_t K_t+w_t L=F(K_t,A_t L).$$

Factor payments are equal to total production, which is the standard result of a competitive equilibrium with constant-returns-to-scale technologies. However, it is interesting to note that if $A_t$ were a separate production factor, there could not exist a competitive equilibrium, since factor payments based on marginal products would exceed total production. In other words, the dilemma would then be that the production function $F(K_t,A_t L)$ exhibits increasing returns to scale in the three “inputs” $K_t$, $A_t$, and $L$, which is not compatible with the existence of a competitive equilibrium. This problem is to be kept in mind as we now turn to one way to endogenize economic growth.

### 15.4. Externality from spillovers

Inspired by Arrow's (1962) paper on learning by doing, Romer (1986) suggests that economic growth can be endogenized by assuming that technology grows because of aggregate spillovers coming from firms' production activities. The problem alluded to in the previous section, that a competitive equilibrium fails to exist in the presence of increasing returns to scale, is avoided by letting technological advancement be external to firms.[3] As an illustration, we assume that firms face a fixed labor productivity that is proportional to the current economy-wide average of physical capital per worker.[4]

> **[Note 3]**　Arrow (1962) focuses on learning from experience that he assumes gets embodied in capital goods, while Romer (1986) postulates spillover effects of firms' investments in knowledge. In both analyses, the productivity of a given firm depends on an aggregate state variable, either the economy's stock of physical capital or stock of knowledge.

> **[Note 4]**　This specific formulation of spillovers is analyzed in a rarely cited paper by Frankel (1962).

In particular,

$$X_t=\bar K_t L,\quad \text{where}\ \bar K_t=\frac{K_t}{L}.$$

The competitive rental rate of capital is still given by equation (15.2.6), but we now trivially have $\hat K_t=1$, so equilibrium condition (15.2.9) becomes

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta[f'(1)+1-\delta]. \tag{15.4.1}$$

Note first that this economy has no transition dynamics toward a steady state. Regardless of the initial capital stock, equation (15.4.1) determines a time-invariant growth rate. To ensure a positive growth rate, we require the parameter restriction $\beta[f'(1)+1-\delta]\ge 1$. A second critical property of the model is that the economy's growth rate is now a function of preference and technology parameters.

The competitive equilibrium is no longer Pareto optimal, since the private return on capital falls short of the social rate of return, with the latter return given by

$$\frac{dF\bigl(K_t,\frac{K_t}{L}L\bigr)}{dK_t}=F_1(K_t,K_t)+F_2(K_t,K_t)=f(1), \tag{15.4.2}$$

where the last equality follows from equations (15.2.5). This higher social rate of return enters a planner's first-order condition, which then also implies a higher optimal consumption growth rate,

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta[f(1)+1-\delta]. \tag{15.4.3}$$

Let us reconsider the suboptimality of the decentralized competitive equilibrium. Since the agents and the planner share the same objective of maximizing utility, we are left with exploring differences in their constraints. For a given sequence of the spillover $\{\bar K_t\}_{t=0}^\infty$, the production function $F(k_t,\bar K_t l_t)$ exhibits constant returns to scale in $k_t$ and $l_t$. So, once again, factor payments in a competitive equilibrium will be equal to total output, and optimal firm size is indeterminate. Therefore, we can consider a representative agent with one unit of labor endowment who runs his own production technology, taking the spillover effect as given. His resource constraint becomes

$$c_t+k_{t+1}=F(k_t,\bar K_t)+(1-\delta)k_t=\bar K_t f\Bigl(\frac{k_t}{\bar K_t}\Bigr)+(1-\delta)k_t,$$

and the private gross rate of return on capital is equal to $f'(k_t/\bar K_t)+1-\delta$. After invoking the equilibrium condition $k_t=\bar K_t$, we arrive at the competitive return on capital $f'(1)+1-\delta$ that appears in equation (15.4.1). In contrast, the planner maximizes utility subject to a resource constraint where the spillover effect is internalized,

$$C_t+K_{t+1}=F\Bigl(K_t,\frac{K_t}{L}L\Bigr)+(1-\delta)K_t=[f(1)+1-\delta]K_t.$$

### 15.5. All factors reproducible

#### 15.5.1. One-sector model

An alternative approach to generating endogenous growth is to assume that all factors of production are producible. Remaining within a one-sector economy, we now assume that human capital $X_t$ can be produced in the same way as physical capital but rates of depreciation might differ. Let $\delta_X$ and $\delta_K$ be the rates of depreciation of human capital and physical capital, respectively.

The competitive equilibrium wage is equal to the marginal product of human capital

$$w_t=F_2(K_t,X_t). \tag{15.5.1}$$

Households maximize utility subject to budget constraint (15.2.7) where the term $\chi_t$ is now given by

$$\chi_t=w_t x_t+(1-\delta_X)x_t-x_{t+1}.$$

The first-order condition with respect to human capital becomes

$$u'(c_t)=\beta u'(c_{t+1})(w_{t+1}+1-\delta_X). \tag{15.5.2}$$

Since both equations (15.2.8) and (15.5.2) must hold, the rates of return on the two assets have to obey

$$F_1(K_{t+1},X_{t+1})-\delta_K=F_2(K_{t+1},X_{t+1})-\delta_X,$$

and after invoking equations (15.2.5),

$$f\bigl(\hat K_{t+1}\bigr)-\bigl(1+\hat K_{t+1}\bigr)f'\bigl(\hat K_{t+1}\bigr)=\delta_X-\delta_K, \tag{15.5.3}$$

which uniquely determines a time-invariant competitive equilibrium ratio $\hat K^\star$, as a function solely of depreciation rates and parameters of the production function.[5]

> **[Note 5]**　The left side of equation (15.5.3) is strictly increasing, since the derivative with respect to $\hat K$ is $-(1+\hat K)f''(\hat K)>0$. Thus, there can only be one solution to equation (15.5.3) and existence is guaranteed because the left side ranges from minus infinity to plus infinity. The limit of the left side when $\hat K$ approaches zero is $f(0)-\lim_{\hat K\to0}f'(\hat K)$, which is equal to minus infinity by equations (15.2.4) and the fact that $f(0)=0$. (Barro and Sala-i-Martin (1995) show that the Inada conditions and constant returns to scale imply that all production factors are essential, i.e., $f(0)=0$.) To establish that the left side of equation (15.5.3) approaches plus infinity when $\hat K$ goes to infinity, we can define the function $g$ as $F(K,X)=K g(\hat X)$ where $\hat X\equiv X/K$ and derive an alternative expression for the left side of equation (15.5.3), $(1+\hat X)g'(\hat X)-g(\hat X)$, for which we take the limit when $\hat X$ goes to zero.

After solving for $f'(\hat K^\star)$ from equation (15.5.3) and substituting into equation (15.2.9), we arrive at an expression for the equilibrium growth rate

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta\left[\frac{f\bigl(\hat K^\star\bigr)}{1+\hat K^\star}+1-\frac{\delta_X+\hat K^\star\delta_K}{1+\hat K^\star}\right]. \tag{15.5.4}$$

As in the previous model with an externality, the economy here is void of any transition dynamics toward a steady state. But this implication now critically hinges on investments being reversible so that the initial stocks of physical capital and human capital are inconsequential. In contrast to the previous model, the present competitive equilibrium is Pareto optimal because there is no longer any discrepancy between private and social rates of return.[6]

> **[Note 6]**　It is instructive to compare the present model with two producible factors, $F(K,X)$, to the previous setup with one producible factor and an externality, $\tilde F(K,X)$ with $X=\bar K L$. Suppose the present technology is such that $\hat K^\star=1$ and $\delta_K=\delta_X$, and the two different setups are equally productive; i.e., we assume that $F(K,X)=\tilde F(2K,2X)$, which implies $f(\hat K)=2\tilde f(\hat K)$. We can then verify that the present competitive equilibrium growth rate in equation (15.5.4) is the same as the planner's solution for the previous setup in equation (15.4.3).

The problem of optimal taxation with commitment (see chapter 16) is studied for this model of endogenous growth by Jones, Manuelli, and Rossi (1993), who adopt the assumption of irreversible investments.

#### 15.5.2. Two-sector model

Following Uzawa (1965), Lucas (1988) explores endogenous growth in a two-sector model with all factors being producible. The resource constraint in the goods sector is

$$C_t+K_{t+1}=K_t^\alpha(\phi_t X_t)^{1-\alpha}+(1-\delta)K_t, \tag{15.5.5a}$$

and the linear technology for accumulating additional human capital is

$$X_{t+1}-X_t=A(1-\phi_t)X_t, \tag{15.5.5b}$$

where $\phi_t\in[0,1]$ is the fraction of human capital employed in the goods sector, and $(1-\phi_t)$ is devoted to human capital accumulation. (Lucas provides an alternative interpretation that we will discuss later.)

We seek a balanced growth path where consumption, physical capital, and human capital grow at constant rates (but not necessarily the same ones) and the fraction $\phi$ stays constant over time. Let $1+\mu$ be the growth rate of consumption, and equilibrium condition (15.2.9) becomes

$$(1+\mu)^\sigma=\beta\left(\alpha K_t^{\alpha-1}[\phi X_t]^{1-\alpha}+1-\delta\right). \tag{15.5.6}$$

That is, along the balanced growth path, the marginal product of physical capital must be constant. With the assumed Cobb-Douglas technology, the marginal product of capital is proportional to the average product, so that by dividing equation (15.5.5a) through by $K_t$ and applying equation (15.5.6) we obtain

$$\frac{C_t}{K_t}+\frac{K_{t+1}}{K_t}=\frac{(1+\mu)^\sigma\beta^{-1}-(1-\alpha)(1-\delta)}{\alpha}. \tag{15.5.7}$$

By definition of a balanced growth path, $K_{t+1}/K_t$ is constant, so equation (15.5.7) implies that $C_t/K_t$ is constant; that is, the capital stock must grow at the same rate as consumption.

Substituting $K_t=(1+\mu)K_{t-1}$ into equation (15.5.6),

$$(1+\mu)^\sigma-\beta(1-\delta)=\beta\alpha\bigl[(1+\mu)K_{t-1}\bigr]^{\alpha-1}[\phi X_t]^{1-\alpha},$$

and dividing by the similarly rearranged equation (15.5.6) for period $t-1$, we arrive at

$$1=(1+\mu)^{\alpha-1}\left[\frac{X_t}{X_{t-1}}\right]^{1-\alpha},$$

which directly implies that human capital must also grow at the rate $1+\mu$ along a balanced growth path. Moreover, by equation (15.5.5b), the growth rate is

$$1+\mu=1+A(1-\phi), \tag{15.5.8}$$

so it remains to determine the steady-state value of $\phi$.

The equilibrium value of $\phi$ has to be such that a unit of human capital receives the same factor payment in both sectors; that is, the marginal products of human capital must be the same,

$$p_t A=(1-\alpha)K_t^\alpha[\phi X_t]^{-\alpha},$$

where $p_t$ is the relative price of human capital in terms of the composite consumption/capital good. Since the ratio $K_t/X_t$ is constant along a balanced growth path, it follows that the price $p_t$ must also be constant over time. Finally, the remaining equilibrium condition is that the rates of return on human and physical capital be equal,

$$\frac{p_t(1+A)}{p_{t-1}}=\alpha K_t^{\alpha-1}[\phi X_t]^{1-\alpha}+1-\delta,$$

and after invoking a constant steady-state price of human capital and equilibrium condition (15.5.6), we obtain

$$1+\mu=[\beta(1+A)]^{1/\sigma}. \tag{15.5.9}$$

Thus, the growth rate is positive as long as $\beta(1+A)\ge 1$, but feasibility requires also that solution (15.5.9) fall below $1+A$, which is the maximum growth rate of human capital in equation (15.5.5b). This parameter restriction, $[\beta(1+A)]^{1/\sigma}<(1+A)$, also ensures that the growth rate in equation (15.5.9) yields finite lifetime utility.

As in the one-sector model, there is no discrepancy between private and social rates of return, so the competitive equilibrium is Pareto optimal. Lucas (1988) does allow for an externality (in the spirit of our earlier section) where the economy-wide average of human capital per worker enters the production function in the goods sector, but, as he notes, the externality is not needed to generate endogenous growth.

Lucas provides an alternative interpretation of the technologies in equations (15.5.5). Each worker is assumed to be endowed with one unit of time. The time spent in the goods sector is denoted $\phi_t$, which is multiplied by the agent's human capital $x_t$ to arrive at the efficiency units of labor supplied. The remaining time is spent in the education sector with a constant marginal productivity of $A x_t$ additional units of human capital acquired. Even though Lucas's interpretation does introduce a nonreproducible factor in the form of a time endowment, the multiplicative specification makes the model identical to an economy with only two factors that are both reproducible. One section ahead we will study a setup with a nonreproducible factor that has some nontrivial implications.

### 15.6. Research and monopolistic competition

Building on Dixit and Stiglitz's (1977) formulation of the demand for differentiated goods and the extension to differentiated inputs in production by Ethier (1982), Romer (1987) studied an economy with an aggregate resource constraint of the following type:

$$C_t+\int_0^{A_{t+1}}Z_{t+1}(i)\,di+(A_{t+1}-A_t)\kappa=L^{1-\alpha}\int_0^{A_t}Z_t(i)^\alpha\,di, \tag{15.6.1}$$

where one unit of the intermediate input $Z_{t+1}(i)$ can be produced from one unit of output at time $t$, and $Z_{t+1}(i)$ is used in production in the following period $t+1$. The continuous range of inputs at time $t$, $i\in[0,A_t]$, can be augmented for next period's production function at the constant marginal cost $\kappa$.

In the allocations that we are about to study, the quantity of an intermediate input will be the same across all existing types, $Z_t(i)=Z_t$ for $i\in[0,A_t]$. The resource constraint (15.6.1) can then be written as

$$C_t+A_{t+1}Z_{t+1}+(A_{t+1}-A_t)\kappa=L^{1-\alpha}A_t Z_t^\alpha. \tag{15.6.2}$$

If $A_t$ were constant over time, say, let $A_t=1$ for all $t$, we would just have a parametric example of an economy yielding a no-growth steady state given by equation (15.2.10) with $\delta=1$. Hence, growth can only be sustained by allocating resources to a continuous expansion of the range of inputs. But this approach poses a barrier to the existence of a competitive equilibrium, since the production relationship $L^{1-\alpha}A_t Z_t^\alpha$ exhibits increasing returns to scale in its three “inputs.” Following Judd's (1985a) treatment of patents in a dynamic setting of Dixit and Stiglitz's (1977) model of monopolistic competition, Romer (1987) assumes that an inventor of a new intermediate input obtains an infinitely lived patent on that design. As the sole supplier of an input, the inventor can recoup the investment cost $\kappa$ by setting a price of the input above its marginal cost.

#### 15.6.1. Monopolistic competition outcome

The final-goods sector is still assumed to be characterized by perfect competition because it exhibits constant returns to scale in the labor input $L$ and the existing continuous range of intermediate inputs $Z_t(i)$. Thus, a competitive outcome prescribes that each input is paid its marginal product,

$$w_t=(1-\alpha)L^{-\alpha}\int_0^{A_t}Z_t(i)^\alpha\,di, \tag{15.6.3}$$

$$p_t(i)=\alpha L^{1-\alpha}Z_t(i)^{\alpha-1}, \tag{15.6.4}$$

where $p_t(i)$ is the price of intermediate input $i$ at time $t$ in terms of the final good.

Let $1+R_m$ be the steady-state interest rate along the balanced growth path that we are seeking. In order to find the equilibrium invention rate of new inputs, we first compute the profits from producing and selling an existing input $i$. The profit at time $t$ is equal to

$$\pi_t(i)=[p_t(i)-(1+R_m)]Z_t(i), \tag{15.6.5}$$

where the cost of supplying one unit of the input $i$ is one unit of the final good acquired in the previous period; that is, the cost is the intertemporal price $1+R_m$. The first-order condition of maximizing the profit in equation (15.6.5) is the familiar expression that the monopoly price $p_t(i)$ should be set as a markup above marginal cost, $1+R_m$, and the markup is inversely related to the absolute value of the demand elasticity of input $i$, $|\epsilon_t(i)|$:

$$p_t(i)=\frac{1+R_m}{1+\epsilon_t(i)^{-1}}, \tag{15.6.6}$$

$$\epsilon_t(i)=\left[\frac{\partial p_t(i)}{\partial Z_t(i)}\frac{Z_t(i)}{p_t(i)}\right]^{-1}<0.$$

The constant marginal cost, $1+R_m$, and the constant-elasticity demand curve (15.6.4), $\epsilon_t(i)=-(1-\alpha)^{-1}$, yield a time-invariant monopoly price, which, substituted into demand curve (15.6.4), results in a time-invariant equilibrium quantity of input $i$:

$$p_t(i)=\frac{1+R_m}{\alpha}, \tag{15.6.7a}$$

$$Z_t(i)=\left(\frac{\alpha^2}{1+R_m}\right)^{1/(1-\alpha)}L\equiv Z_m. \tag{15.6.7b}$$

By substituting equation (15.6.7) into equation (15.6.5), we obtain an input producer's steady-state profit flow,

$$\pi_t(i)=(1-\alpha)\alpha^{1/(1-\alpha)}\left(\frac{\alpha}{1+R_m}\right)^{\alpha/(1-\alpha)}L\equiv\Omega_m(R_m). \tag{15.6.8}$$

In an equilibrium with free entry, the cost $\kappa$ of inventing a new input must be equal to the discounted stream of future profits associated with being the sole supplier of that input,

$$\sum_{t=1}^\infty(1+R_m)^{-t}\Omega_m(R_m)=\frac{\Omega_m(R_m)}{R_m}; \tag{15.6.9}$$

that is,

$$R_m\kappa=\Omega_m(R_m). \tag{15.6.10}$$

The profit function $\Omega_m(R)$ is positive, strictly decreasing in $R$, and convex, as depicted in Figure 15.6.1. It follows that there exists a unique intersection between $\Omega(R)$ and $R\kappa$ that determines $R_m$. Using the corresponding version of equilibrium condition (15.2.9), the computed interest rate $R_m$ characterizes a balanced growth path with

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta(1+R_m), \tag{15.6.11}$$

as long as $1+R_m\ge \beta^{-1}$; that is, the technology must be sufficiently productive relative to the agents' degree of impatience.[7]

> **[Note 7]**　If the computed value $1+R_m$ falls short of $\beta^{-1}$, the technology does not present sufficient private incentives for new inventions, so the range of intermediate inputs stays constant over time, and the equilibrium interest rate equals $\beta^{-1}$.

It is straightforward to verify that the range of inputs must grow at the same rate as consumption in a steady state. After substituting the constant quantity $Z_m$ into resource constraint (15.6.2) and dividing by $A_t$, we see that a constant $A_{t+1}/A_t$ implies that $C_t/A_t$ stays constant; that is, the range of inputs must grow at the same rate as consumption.

![Figure 15.6.1](../images/chapter15/fig15-6-1-interest-rates.png)

*Figure 15.6.1: Interest rates in a version of Romer's (1987) model of research and monopolistic competition. The dotted line is the linear relationship $\kappa R$, while the solid and dashed curves depict $\Omega_m(R)$ and $\Omega_s(R)$, respectively. The intersection between $\kappa R$ and $\Omega_m(R)$ [$\Omega_s(R)$] determines the interest rate along a balanced growth path for the laissez-faire economy (planner allocation), as long as $R\ge\beta^{-1}-1$. The parameterization is $\alpha=0.9$, $\kappa=0.3$, and $L=1$.*

Note that the solution to equation (15.6.10) exhibits positive scale effects where a larger labor force $L$ implies a higher interest rate and therefore a higher growth rate in equation (15.6.11). The reason is that a larger economy enables input producers to profit from a larger sales volume in equation (15.6.7b), which spurs more inventions until the discounted stream of profits of an input is driven down to the invention cost $\kappa$ by means of the higher equilibrium interest rate. In other words, it is less costly for a larger economy to expand its range of inputs because the cost of an additional input is smaller in per capita terms.

#### 15.6.2. Planner solution

Let $1+R_s$ be the social rate of interest along an optimal balanced growth path. We analyze the planner problem in two steps. First, we establish that the socially optimal supply of an input $i$ is the same across all existing inputs and constant over time. Second, we derive $1+R_s$ and the implied optimal growth rate of consumption.

For a given social interest rate $1+R_s$ and a range of inputs $[0,A_t]$, the planner would choose the quantities of intermediate inputs that maximize

$$L^{1-\alpha}\int_0^{A_t}Z_t(i)^\alpha\,di-(1+R_s)\int_0^{A_t}Z_t(i)\,di,$$

with the following first-order condition with respect to $Z_t(i)$:

$$Z_t(i)=\left(\frac{\alpha}{1+R_s}\right)^{1/(1-\alpha)}L\equiv Z_s. \tag{15.6.12}$$

Thus, the quantity of an intermediate input is the same across all inputs and constant over time. Hence, the planner's problem is simplified to one where utility function (15.2.1) is maximized subject to resource constraint (15.6.2) with quantities of intermediate inputs given by equation (15.6.12). The first-order condition with respect to $A_{t+1}$ is then

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta\frac{L^{1-\alpha}Z_s^\alpha+\kappa}{Z_s+\kappa}=\beta(1+R_s), \tag{15.6.13}$$

where the last equality merely invokes the definition of $1+R_s$ as the social marginal rate of intertemporal substitution, $\beta^{-1}(c_{t+1}/c_t)^\sigma$. After substituting equation (15.6.12) into equation (15.6.13) and rearranging the last equality, we obtain

$$R_s\kappa=(1-\alpha)\left(\frac{\alpha}{1+R_s}\right)^{\alpha/(1-\alpha)}L\equiv\Omega_s(R_s). \tag{15.6.14}$$

The solution to this equation, $1+R_s$, is depicted in Figure 15.6.1, and existence is guaranteed in the same way as in the case of $1+R_m$.

We conclude that the social rate of return $1+R_s$ and therefore the optimal growth rate exceed the laissez-faire outcome, since the function $\Omega_s(R)$ lies above the function $\Omega_m(R)$,

$$\Omega_m(R)=\alpha^{1/(1-\alpha)}\Omega_s(R). \tag{15.6.15}$$

We can also show that the laissez-faire supply of an input falls short of the socially optimal one:

$$Z_m<Z_s\quad\Longleftrightarrow\quad \alpha\frac{1+R_s}{1+R_m}<1. \tag{15.6.16}$$

To establish condition (15.6.16), divide equation (15.6.7b) by equation (15.6.12). Thus, the laissez-faire equilibrium is characterized by a smaller supply of each intermediate input and a lower growth rate than would be socially optimal. These inefficiencies reflect the fact that suppliers of intermediate inputs do not internalize the full contribution of their inventions, and so their monopolistic pricing results in less than socially efficient quantities of inputs.

### 15.7. Growth in spite of nonreproducible factors

#### 15.7.1. “Core” of capital goods produced without nonreproducible inputs

It is not necessary that all factors be producible in order to experience sustained growth through factor accumulation in the neoclassical framework. Instead, Rebelo (1991) shows that the critical requirement for perpetual growth is the existence of a “core” of capital goods that is produced with constant returns technologies and without the direct or indirect use of nonreproducible factors. Here we will study the simplest version of his model with a single capital good that is produced without any input of the economy's constant labor endowment. Jones and Manuelli (1990) provide a general discussion of convex models of economic growth and highlight the crucial feature that the rate of return to accumulated capital must remain bounded above the inverse of the subjective discount factor in spite of any nonreproducible factors in production.

Rebelo (1991) analyzes the competitive equilibrium for the following technology:

$$C_t=L^{1-\alpha}(\phi_t K_t)^\alpha, \tag{15.7.1a}$$

$$I_t=A(1-\phi_t)K_t, \tag{15.7.1b}$$

$$K_{t+1}=(1-\delta)K_t+I_t, \tag{15.7.1c}$$

where $\phi_t\in[0,1]$ is the fraction of capital employed in the consumption goods sector and $(1-\phi_t)$ is employed in the linear technology producing investment goods $I_t$. In a competitive equilibrium, the rental price of capital $r_t$ (in terms of consumption goods) is equal to the marginal product of capital, which then has to be the same across the two sectors (as long as they both are operating):

$$r_t=\alpha L^{1-\alpha}(\phi_t K_t)^{\alpha-1}=p_t A, \tag{15.7.2}$$

where $p_t$ is the relative price of capital in terms of consumption goods.

Along a steady-state growth path with a constant $\phi$, we can compute the growth rate of capital by substituting equation (15.7.1b) into equation (15.7.1c) and dividing by $K_t$,

$$\frac{K_{t+1}}{K_t}=(1-\delta)+A(1-\phi)\equiv 1+\rho(\phi). \tag{15.7.3}$$

Given the growth rate of capital, $1+\rho(\phi)$, it is straightforward to compute other rates of change:

$$\frac{p_{t+1}}{p_t}=[1+\rho(\phi)]^{\alpha-1}, \tag{15.7.4a}$$

$$\frac{C_{t+1}}{C_t}=\frac{p_{t+1}I_{t+1}}{p_t I_t}=\frac{p_{t+1}K_{t+1}}{p_t K_t}=[1+\rho(\phi)]^\alpha. \tag{15.7.4b}$$

Since the values of investment goods and the capital stock in terms of consumption goods grow at the same rate as consumption, $[1+\rho(\phi)]^\alpha$, this common rate is also the steady-state growth rate of the economy's net income, measured as $C_t+p_t I_t-\delta p_t K_t$.

Agents maximize utility given by condition (15.2.1) subject to budget constraint (15.2.7) modified to incorporate the relative price $p_t$,

$$c_t+p_t k_{t+1}=r_t k_t+(1-\delta)p_t k_t+\chi_t. \tag{15.7.5}$$

The first-order condition with respect to capital is

$$\left(\frac{c_{t+1}}{c_t}\right)^\sigma=\beta\frac{(1-\delta)p_{t+1}+r_{t+1}}{p_t}. \tag{15.7.6}$$

After substituting $r_{t+1}=p_{t+1}A$ from equation (15.7.2) and steady-state rates of change from equation (15.7.4) into equation (15.7.6), we arrive at the following equilibrium condition:

$$[1+\rho(\phi)]^{1-\alpha(1-\sigma)}=\beta(1-\delta+A). \tag{15.7.7}$$

Thus, the growth rate of capital and therefore the growth rate of consumption are positive as long as

$$\beta(1-\delta+A)\ge 1. \tag{15.7.8a}$$

Moreover, the maintained assumption of this chapter that parameters are such that derived growth rates yield finite lifetime utility, $\beta(c_{t+1}/c_t)^{1-\sigma}<1$, imposes here the parameter restriction $\beta[\beta(1-\delta+A)]^{\alpha(1-\sigma)/[1-\alpha(1-\sigma)]}<1$, which can be simplified to read

$$\beta(1-\delta+A)^{\alpha(1-\sigma)}<1. \tag{15.7.8b}$$

Given that conditions (15.7.8) are satisfied, there is a unique equilibrium value of $\phi$ because the left side of equation (15.7.7) is monotonically decreasing in $\phi\in[0,1]$ and it is strictly greater (smaller) than the right side for $\phi=0$ ($\phi=1$). The outcome is socially efficient because private and social rates of return are the same as in the previous models with all factors reproducible.

#### 15.7.2. Research labor enjoying an externality

Romer's (1987) model includes labor as a fixed nonreproducible factor, but similar to the last section, an important assumption is that this nonreproducible factor is not used in the production of inventions that expand the input variety (which constitutes a kind of reproducible capital in that model). In his sequel, Romer (1990) assumes that the input variety $A_t$ is expanded through the effort of researchers rather than the resource cost $\kappa$ in terms of final goods. Suppose that we specify this new invention technology as

$$A_{t+1}-A_t=\eta(1-\phi_t)L,$$

where $(1-\phi_t)$ is the fraction of the labor force employed in the research sector (and $\phi_t$ is working in the final-goods sector). After dividing by $A_t$, it becomes clear that this formulation cannot support sustained growth, since any new inventions bounded from above by $\eta L$ must become a smaller fraction of any growing range $A_t$. Romer solves this problem by assuming that researchers' productivity grows with the range of inputs (i.e., an externality as discussed previously):

$$A_{t+1}-A_t=\eta A_t(1-\phi_t)L,$$

so the growth rate of $A_t$ is

$$\frac{A_{t+1}}{A_t}=1+\eta(1-\phi_t)L. \tag{15.7.9}$$

When seeking a balanced growth path with a constant $\phi$, we can use the earlier derivations, since the optimization problem of monopolistic input producers is the same as before. After replacing $L$ in equations (15.6.7b) and (15.6.8) by $\phi L$, the steady-state supply of an input and the profit flow of an input producer are

$$Z_m=\left(\frac{\alpha^2}{1+R_m}\right)^{1/(1-\alpha)}\phi L, \tag{15.7.10a}$$

$$\Omega_m(R_m)=(1-\alpha)\alpha^{1/(1-\alpha)}\left(\frac{\alpha}{1+R_m}\right)^{\alpha/(1-\alpha)}\phi L. \tag{15.7.10b}$$

In an equilibrium, agents must be indifferent between earning the wage in the final-goods sector equal to the marginal product of labor and being a researcher who expands the range of inputs by $\eta A_t$ and receives the associated discounted stream of profits in equation (15.6.9):

$$(1-\alpha)(\phi L)^{-\alpha}A_t Z_m^\alpha=\eta A_t\frac{\Omega_m(R_m)}{R_m}.$$

The substitution of equation (15.7.10) into this expression yields

$$\phi=\frac{R_m}{\alpha\eta L}, \tag{15.7.11}$$

which, used in equation (15.7.9), determines the growth rate of the input range,

$$\frac{A_{t+1}}{A_t}=1+\eta L-\frac{R_m}{\alpha}. \tag{15.7.12}$$

Thus, the maximum feasible growth rate in equation (15.7.9), that is, $1+\eta L$ with $\phi=0$, requires an interest rate $R_m=0$, while the growth vanishes as $R_m$ approaches $\alpha\eta L$.

As previously, we can show that both consumption and the input range must grow at the same rate along a balanced growth path. It then remains to determine which consumption growth rate given by equation (15.7.12), is supported by Euler equation (15.6.11):

$$1+\eta L-\frac{R_m}{\alpha}=[\beta(1+R_m)]^{1/\sigma}. \tag{15.7.13}$$

The left side of equation (15.7.13) is monotonically decreasing in $R_m$, and the right side is increasing. It is also trivially true that the left side is strictly greater than the right side for $R_m=0$. Thus, a unique solution exists as long as the technology is sufficiently productive, in the sense that $\beta(1+\alpha\eta L)>1$. This parameter restriction ensures that the left side of equation (15.7.13) is strictly less than the right side at the interest rate $R_m=\alpha\eta L$ corresponding to a situation with zero growth, since no labor is allocated to the research sector, $\phi=1$.

Equation (15.7.13) shows that this alternative model of research shares the scale implications described earlier; that is, a larger economy in terms of $L$ has a higher equilibrium interest rate and therefore a higher growth rate. It can also be shown that the laissez-faire outcome continues to produce a smaller quantity of each input and to yield a lower growth rate than what is socially optimal. An additional source of underinvestment is now that agents who invent new inputs do not take into account that their inventions will increase the productivity of all future researchers.
