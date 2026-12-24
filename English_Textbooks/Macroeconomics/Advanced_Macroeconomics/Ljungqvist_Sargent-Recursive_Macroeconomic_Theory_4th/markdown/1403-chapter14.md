---
title: "Chapter 14 Asset Pricing Empirics"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "645-669"
printed_pages: "606-630"
transcribed: "2026-12-24"
---

## Chapter 14 Asset Pricing Empirics

#### 14.C.3. Reverse engineering a stochastic discount factor

Backus and Zin use time series data on $y_t$ together with the restrictions implied by the log normal bond pricing model to deduce implications about the stochastic discount factor $m_{t+1}$. They call this procedure “reverse engineering the yield curve,” but what they really do is use time series observations on the yield curve to reverse engineer a stochastic discount factor. They used the generalized method of moments to estimate (some people say “calibrate”) the following values for monthly United States nominal interest rates on pure discount bonds: $\delta=.528,\ \sigma=1.023$, $\theta(L)=1-1.031448L+.073011L^2+.000322L^3$, $\phi(L)=1-1.031253L+.073191L^2$. Why do Backus and Zin carry along so many digits? To explain why, first notice that with these particular values

$$\frac{\theta(L)}{\phi(L)}\approx 1,$$

so that the log of the stochastic discount factor is well approximated by an i.i.d. process:

$$-\log m_{t+1}\approx\delta+\sigma w_{t+1}.$$

This means that fluctuations in the log stochastic discount factor are difficult to predict. Backus and Zin argue convincingly that to match observed features that are summarized by estimated first and second moments of the nominal term structure $y_t$ process and for yields on other risky assets for the United States after World War II, it is important that $\theta(L)$, $\phi(L)$ have two properties: (a) first, $\theta(L)\approx\phi(L)$, so that the stochastic discount factor is a volatile variable whose fluctuations are difficult to predict variable; and (b) nevertheless that $\theta(L)\neq\phi(L)$, so that the stochastic discount factor has subtle predictable components. Feature (a) is needed to match observed prices of risky securities, as we shall discuss in chapter 14. In particular, observations on returns on risky securities can be used to calculate a so-called market price of risk that in theory should equal

$$\frac{\sigma_t(m_{t+1})}{E_t m_{t+1}},$$

where $\sigma_t$ denotes a conditional standard deviation and $E_t$ a conditional mean, conditioned on time $t$ information. Empirical estimates of the stochastic discount factor from the yield curve and other asset returns suggest a value of the market price of risk that is relatively large, in a sense that we explore in depth in chapter 14. A high volatility of $m_{t+1}$ delivers a high market price of risk. Backus and Zin use feature (b) to match the shape of the yield curve over time. Backus and Zin’s estimates of $\phi(L)$, $\theta(L)$ imply term structure outcomes that display both features (a) and (b).

For their values of $\theta(L)$, $\phi(L)$, $\sigma$, Figures 14.C.1–14.C.5 show various aspects of the theoretical yield curve. Figure 14.C.1 shows the theoretical value of the mean term structure of interest rates, which we have calculated by applying our chapter 2 formula for $\mu_Y=G\mu_X$ to (14.C.7). The theoretical value of the yield curve is on average upward sloping, as is true also in the data.

![Figure 14.C.1](../images/chapter14/fig14-C-1-mean-term-structure.png)

*Figure 14.C.1: Mean term structure of interest rates with Backus-Zin stochastic discount factor (months on horizontal axis).*

For yields of durations $j=1,3,6,12,24,36,48,60,120,360$, where duration is measured in months, Figure 14.C.2 shows the impulse response of $y_{jt}$ to a shock $w_{t+1}$ in the log of the stochastic discount factor. We use formula (2.4.15) to compute this impulse response function. In Figure 14.C.2, bigger impulse response functions are associated with shorter horizons. The shape of the impulse response function for the short rate differs from the others: it is the only one with a humped shape.

![Figure 14.C.2](../images/chapter14/fig14-C-2-yield-impulse-response.png)

*Figure 14.C.2: Impulse response of yields $y_{nt}$ to innovation in stochastic discount factor. Bigger responses are for shorter maturity yields.*

Figures 14.C.3 and 14.C.4 show the impulse response function of the log of the stochastic discount factor. Figure 14.C.3 confirms that $\log m_{t+1}$ is approximately i.i.d. (the impulse response occurs mostly at zero lag), but Figure 14.C.4 shows the impulse response coefficients for lags of 1 and greater and confirms that the stochastic discount factor is not quite i.i.d. Since the initial response is a large negative number, these small positive responses for positive lags impart negative serial correlation to the log stochastic discount factor. As noted above and as stressed by Backus and Zin (1992), negative serial correlation of the stochastic discount factor is needed to account for a yield curve that is upward sloping on average.

![Figure 14.C.3](../images/chapter14/fig14-C-3-sdf-impulse-response.png)

*Figure 14.C.3: Impulse response of log of stochastic discount factor.*

![Figure 14.C.4](../images/chapter14/fig14-C-4-sdf-lag1-on.png)

*Figure 14.C.4: Impulse response of log stochastic discount factor from lag 1 on.*

Figure 14.C.5 applies the Matlab program bigshow3 to Backus and Zin’s specified values of $(\sigma,\delta,\theta(L),\phi(L))$. The panel on the upper left is the impulse response again. The panel on the lower left shows the covariogram, which as expected is very close to that for an i.i.d. process. The spectrum of the log stochastic discount factor is not completely flat and so reveals that the log stochastic discount factor is serially correlated. (Remember that the spectrum for a serially uncorrelated process, a white noise, is perfectly flat.) That the

![Figure 14.C.5](../images/chapter14/fig14-C-5-bigshow3.png)

*Figure 14.C.5: bigshow3 for Backus and Zin’s log stochastic discount factor.*

spectrum is generally rising as frequency increases from $\omega=0$ to $\omega=\pi$ indicates that the log stochastic discount factor is negatively serially correlated. But the negative serial correlation is subtle, so that the realization plotted in the panel on the lower right is difficult to distinguish from a white noise.

### Exercises

#### Exercise 14.1 Hansen-Jagannathan bounds

Consider the following annual data for annual gross returns on U.S. stocks and U.S. Treasury bills from 1890 to 1979. These are the data used by Mehra and Prescott. The mean returns are $\mu=[1.07\ 1.02]$ and the covariance matrix of returns is

$$\begin{bmatrix}.0274&.00104\\ .00104&.00308\end{bmatrix}.$$

**a.**　Using data on both returns, compute Hansen and Jagannathan’s bound on the stochastic discount factor $y$ and plot it for $E(y)$ on the interval $[.9,1.02]$.

**b.**　At [www.tomsargent.com/source_code/mitbook.zip](http://www.tomsargent.com/source_code/mitbook.zip), there is a Matlab file epdata.m with Kydland and Prescott’s time series. The series epdata(:,4) is the annual growth rate of aggregate consumption $C_t/C_{t-1}$. Assume that $\beta=.99$ and that $m_t=\beta u'(C_t)/u'(C_{t-1})$, where $u(\cdot)$ is the CRRA utility function. For the three values of $\gamma=0,5,10$, compute the standard deviation and mean of $m_t$ and plot them on the figure you constructed in part a. What do you infer?

#### Exercise 14.2 The term structure and regime switching, donated by Rodolfo Manuelli

Consider a pure exchange economy in which the stochastic process for per capita consumption is given by

$$C_{t+1}=C_t\exp[\alpha_0-\alpha_1s_t+\varepsilon_{t+1}],$$

where

(i) $\alpha_0>0,\ \alpha_1>0$, and $\alpha_0-\alpha_1>0$.

(ii) $\varepsilon_t$ is a sequence of i.i.d. random variables distributed $\mathcal N(\mu,\tau^2)$. Note: given this specification, it follows that $E[e^\varepsilon]=\exp[\mu+\tau^2/2]$.

(iii) $s_t$ is a Markov process independent from $\varepsilon_t$ that can take only two values, $\{0,1\}$. The transition probability matrix is completely summarized by

$$\mathrm{Prob}[s_{t+1}=1|s_t=1]=\pi(1),$$

$$\mathrm{Prob}[s_{t+1}=0|s_t=0]=\pi(0).$$

(iv) The information set at time $t$, $\Omega_t$, contains $\{C_{t-j},s_{t-j},\varepsilon_{t-j};j\ge0\}$.

There is a large number of identical individuals, each a representative agent, with the following utility function

$$U=E_0\sum_{t=0}^{\infty}\beta^t u(C_t),$$

where $u(C)=C^{(1-\gamma)}/(1-\gamma)$. Assume that $\gamma>0$ and $0<\beta<1$. As usual, $\gamma=1$ corresponds to the log utility function.

**a.**　Compute the “short-term” (one-period) risk-free interest rate.

**b.**　Compute the “long-term” (two-period) risk-free interest rate measured in the same time units as the rate you computed in a. (That is, take the appropriate square root.)

**c.**　Note that the log of the rate of growth of consumption is given by

$$\log(C_{t+1})-\log(C_t)=\alpha_0-\alpha_1s_t+\varepsilon_{t+1}.$$

Thus, the conditional expectation of this growth rate is just $\alpha_0-\alpha_1s_t+\mu$. Note that when $s_t=0$, growth is high, and when $s_t=1$, growth is low. Thus, loosely speaking, we can identify $s_t=0$ with the peak of the cycle (or good times) and $s_t=1$ with the trough of the cycle (or bad times). Assume $\mu>0$. Go as far as you can describing the implications of this model for the cyclical behavior of the term structure of interest rates.

**d.**　Are short term rates pro- or countercyclical?

**e.**　Are long rates pro- or countercyclical? If you cannot give a definite answer to this question, find conditions under which they are either pro- or countercyclical, and interpret your conditions in terms of the “permanence” (you get to define this) of the cycle.

#### Exercise 14.3 Growth slowdowns and stock market crashes, donated by Rodolfo Manuelli[52]

Consider a simple one-tree pure exchange economy. The only source of consumption is the fruit that grows on the tree. This fruit is called dividends by the tribe inhabiting this island. The stochastic process for dividend $d_t$ is described as follows: If $d_t$ is not equal to $d_{t-1}$, then $d_{t+1}=\gamma d_t$ with probability $\pi$, and $d_{t+1}=d_t$ with probability $(1-\pi)$. If in any pair of periods $j$ and $j+1$, $d_j=d_{j+1}$, then for all $t>j$, $d_t=d_j$. In words, if not stopped, the process grows at a gross rate $\nu$ in every period. However, once it stops growing for one period, it remains constant forever after. Let $d_0$ equal 1.

Preferences over stochastic processes for consumption are given by

$$U=E_0\sum_{t=0}^{\infty}\beta^t u(C_t),$$

where $u(C)=C^{(1-\gamma)}/(1-\gamma)$. Assume that $\gamma>0$, $0<\beta<1$, $\nu>1$, and $\beta\nu^{(1-\gamma)}<1$.

> **[Note 52]**　See also Joseph Zeira (1999).

**a.**　Define a competitive equilibrium in which shares to this tree are traded.

**b.**　Display the equilibrium process for the price of shares in this tree $p_t$ as a function of the history of dividends. Is the price process a Markov process in the sense that it depends just on the last period’s dividends?

**c.**　Let $T$ be the first time in which $d_{T-1}=d_T=\gamma^{(T-1)}$. Is $p_{T-1}>p_T$? Show conditions under which this is true. What is the economic intuition for this result? What does it say about stock market declines or crashes?

**d.**　If this model is correct, what does it say about the behavior of the aggregate value of the stock market in economies that switched from high to low growth (e.g., Japan)?

#### Exercise 14.4 The term structure and consumption, donated by Rodolfo Manuelli

Consider an economy populated by a large number of identical households. The (common) utility function is

$$\sum_{t=0}^{\infty}\beta^t u(C_t),$$

where $0<\beta<1$, and $u(x)=x^{(1-\gamma)}/(1-\gamma)$, for some $\gamma>0$. (If $\gamma=1$, the utility is logarithmic.) Each household owns one tree. Thus, the number of households and the number of trees coincide. The amount of consumption that grows in a tree satisfies

$$C_{t+1}=C^* C_t^\phi\varepsilon_{t+1},$$

where $0<\phi<1$, and $\varepsilon_t$ is a sequence of i.i.d. log normal random variables with mean 1, and variance $\sigma^2$. Assume that, in addition to shares in trees, in this economy bonds of all maturities are traded.

**a.**　Define a competitive equilibrium.

**b.**　Go as far as you can calculating the term structure of interest rates, $\tilde R_{jt}$, for $j=1,2,\ldots$.

**c.**　Economist A argues that economic theory predicts that the variance of the log of short-term interest rates (say, one-period) is always lower than the variance of long-term interest rates, because short rates are “riskier.” Do you agree? Justify your answer.

**d.**　Economist B claims that short-term interest rates, i.e., $j=1$, are “more responsive” to the state of the economy, i.e., $C_t$, than are long-term interest rates, i.e., $j$ large. Do you agree? Justify your answer.

**e.**　Economist C claims that the Fed should lower interest rates because whenever interest rates are low, consumption is high. Do you agree? Justify your answer.

**f.**　Economist D claims that in economies in which output (consumption in our case) is very persistent ($\phi\approx1$), changes in output (consumption) do not affect interest rates. Do you agree? Justify your answer and, if possible, provide economic intuition for your argument.

#### Exercise 14.5 Ambiguity averse multiplier preferences

Consider the recursion (14.7.6), namely,

$$(1)\quad U_t=c_t-\beta\theta\log E_t\left[\exp\left(\frac{-U_{t+1}}{\theta}\right)\right],$$

where $c_t=\log C_t,\ \beta\in(0,1)$, and $0<\theta$. Let $c_t$ follow the stochastic process

$$(2)\quad c_{t+1}=c_t+\mu+\sigma_c\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. random process.

**a.**　Guess a value function of the form $U_t=k_0+k_1c_t$, where $k_0$ and $k_1$ are scalar constants. In detail, derive formulas for $k_0,k_1$ that verify the recursion (14.7.6) (or (1) above).

**b.**　Using the formulas for $k_0,k_1$ that you have derived, verify that when $c_t$ obeys (2), another way to express recursion (1) is

$$(3)\quad U_t=c_t+\beta E_t U_{t+1}-\frac{\beta}{2\theta}\mathrm{var}_t(U_{t+1}).$$

Use representation (3) to offer an interpretation of why the consumer prefers plan A to plan B in figure 14.7.1 and also why he prefers Plan C to Plan D in figure 14.7.2.

**c.**　For recursion (1), verify in detail that

$$\frac{\partial U_t}{\partial C_t}=\frac{k_1}{C_t}$$

$$\frac{\partial U_t}{\partial C_{t+1}}=\beta\left(\frac{\exp(-\theta^{-1}U_{t+1})}{E_t\exp(-\theta^{-1}U_{t+1})}\right)\frac{k_1}{C_{t+1}}.$$

**d.**　Explicitly verify that the likelihood ratio defined as $g$ satisfies

$$g(\varepsilon_{t+1})\equiv\left(\frac{\exp((1-\beta)(1-\gamma)U_{t+1})}{E_t[\exp((1-\beta)(1-\gamma)U_{t+1})]}\right)=\exp\left(w\varepsilon_{t+1}-\frac{1}{2}w^2\right),$$

where $w$ is given by

$$w=-\frac{\sigma_c}{\theta(1-\beta)}.$$

*Hint:* Once again, you might want to use the formula for the mean of a log normal random variable.

#### Exercise 14.6 Exponential affine sdf

Consider an exponential affine model of a stochastic discount factor driven by the following vector autoregression for $z_t$:

$$z_{t+1}=\mu+\phi z_t+C\varepsilon_{t+1}$$

$$r_t=\delta_0+\delta_1' z_t,$$

where $\phi$ is a stable $n\times n$ matrix, $C$ is an $n\times n$ matrix, $\varepsilon_{t+1}\sim\mathcal N(0,I)$ is an i.i.d. $n\times1$ random vector, and $z_t$ is an $n\times1$ state vector. The logarithm of the stochastic discount factor is affine (i.e., linear plus a constant) in the state vector $z_t$ from the vector autoregresssion:

$$\Lambda_t=\Lambda_0+\Lambda_z z_t$$

$$\log(m_{t+1})=-r_t-\frac{1}{2}\Lambda_t'\Lambda_t-\Lambda_t'\varepsilon_{t+1}.$$

Let the gross risky return $R_{j,t+1}$ on an asset be

$$(1)\quad R_{j,t+1}=\exp\left(\nu_t(j)-\frac{1}{2}\alpha_t(j)'\alpha_t(j)+\alpha_t(j)'\varepsilon_{t+1}\right),$$

where $\nu_t(j)$ is a function of $z_t$ that makes $E_t(m_{t+1}R_{j,t+1})=1$ be satisfied and $\alpha_t(j)=\alpha_0(j)+\alpha_z(j)z_t$, where $\alpha_0(j)$ is an $n\times1$ vector and $\alpha_z(j)$ is an $n\times n$ matrix.

**a.**　Show that (1) implies

$$E_t R_{j,t+1}=\exp(\nu_t(j)).$$

**b.**　Prove that $E_t(m_{t+1}R_{j,t+1})=1$ implies that

$$(2)\quad \nu_t(j)=r_t+\alpha_t(j)'\Lambda_t.$$

**c.**　Interpret formula (2).

**d.**　Specify stochastic dynamics for aggregate consumption $C_t$ that would make the “ordinary” stochastic discount factor $m_{t+1}=\beta(C_{t+1}/C_t)^{-\gamma}$ become (a special case of) an exponential affine model of a stochastic discount factor.

#### Exercise 14.7 Value function for CRRA

Consumption $C_t$ follows the stochastic process

$$C_{t+1}=\exp(\mu+\sigma_c\varepsilon_{t+1})C_t$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $C_0$ is an initial condition. The consumer ranks consumption streams according to

$$(1)\quad U_0=E_0\sum_{t=0}^{\infty}\beta^t\left(\frac{C_t^{(1-\gamma)}}{1-\gamma}\right),$$

where $\beta\in(0,1)$, $E_0$ denotes the mathematical expectation conditional on $C_0$, and $\gamma\ge0$.

**a.**　Find a value function $U_0$ that satisfies (1), giving conditions on $\mu,\sigma_c,\gamma,\beta$ that ensure that the right side of (1) exists.

**b.**　Describe a recursion

$$U_t=\frac{C_t^{(1-\gamma)}}{1-\gamma}+\beta E_t U_{t+1}$$

whose solution at time 0 satisfies (1).

#### Exercise 14.8 Lucas tree economy

A representative consumer in a Lucas tree economy has preferences over consumption streams ordered by

$$(1)\quad E_0\sum_{t=0}^{\infty}\beta^t\log C_t.$$

There is one asset, a tree that yields dividends $y_t$ at time $t$, which are governed by a two-state Markov chain $P$ with states $s_t\in\{0,1\}$ and

$$y_t=\begin{cases}y_L,&\text{if }s_t=0;\\ y_H,&\text{if }s_t=1,\end{cases}$$

where $y_H>y_L>0$. The tree is the only source of goods in the economy. There is a single representative consumer, so that $C_t=y_t$. The transition matrix

$$P=\begin{bmatrix}\pi_L&1-\pi_L\\ 1-\pi_H&\pi_H\end{bmatrix},$$

where $\pi_L\in(0,1)$ and $\pi_H\in(0,1)$.

There is a market in trees. (There will be zero volume in equilibrium.) Let $p_t$ be the (ex-dividend) price of a claim to the fruit of the tree from time $t+1$ on. Ownership of the tree at the beginning of $t$ entitles the owner of the tree to receive dividend $y_t$ at $t$ and then to sell the tree if he wants at price $p_{t+1}$ after collecting the dividend at time $t+1$.

**a.**　Find a stochastic discount factor for this economy. Please tell how to compute the rate of return on one-period risk-free bonds in this economy.

**b.**　Find an equilibrium pricing function mapping the state of the economy at $t$ into the price of the tree $p_t$.

**c.**　Describe the behavior of the one period gross return on the tree.

A zero-net worth outside entrepreneur comes into this economy and purchases all trees at time $\bar t>0$. The outsider has no resources and finances his tree purchases by issuing (1) infinite duration risk-free bonds promising to pay $\eta\in(0,y_L)$ each period $t\ge\bar t+1$, and (2) equity that pays share-holders $y_t-\eta$ in period $t\ge\bar t+1$. The asset of the entrepreneur is the tree while his/her liabilities are the bonds and equities.

**d.**　Please compute the equilibrium value of the risk-free bonds as a function of the promised coupon payment $\eta$ and the state of the economy.

**e.**　Please compute the equilibrium value of equity as a function of the bond coupon payment $\eta$ and the state of the economy.

**f.**　How do your answers in d and e compare with the value of the tree that you computed in part b?

#### Exercise 14.9 Long-run risk, I

Consider the following pure exchange economy with one representative consumer and an exogenous consumption process. Consumption $C_t=\exp(c_t)$ follows the stochastic process

$$c_{t+1}=\mu+z_t+c_t+\sigma_c\varepsilon_{t+1}$$

$$z_{t+1}=\rho z_t+\sigma_z\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $c_0,z_0$ are initial conditions, $\rho\in(0,1)$. By setting $\rho$ close to but less than unity and $\sigma_z$ to be small, $z_t$ becomes a slowly moving component of the conditional mean of $E_t(c_{t+1}-c_t)$. The consumer ranks consumption streams according to

$$(1)\quad U_0=E_0\sum_{t=0}^{\infty}\beta^t\left(\frac{C_t^{(1-\gamma)}}{1-\gamma}\right),$$

where $\beta\in(0,1)$, $E_0$ denotes the mathematical expectation conditional on $C_0$, and $\gamma\ge0$.

**a.**　Find a formula for the consumer’s stochastic discount factor $m_{t+1}$.

**b.**　Compute $E_t(m_{t+1})$ and interpret it.

**c.**　Compute $E_t(m_{t+1}m_{t+2})$ and interpret it.

**d.**　Use your answers to parts b and c to tell how you would expect the term structure of interest rates to behave over time in this economy.

**e.**　Find a value function $U_0$ that satisfies (1), giving conditions on $\mu,\sigma_c,\sigma_z,\gamma,\beta$ that ensure that the right side of (1) exists.

#### Exercise 14.10 Long-run risk, II

Consider again the recursion (14.7.6), namely,

$$(1)\quad U_t=c_t-\beta\theta\log E_t\left[\exp\left(\frac{-U_{t+1}}{\theta}\right)\right],$$

where $c_t=\log C_t,\ \beta\in(0,1)$, and $0<\theta$. Consumption $C_t=\exp(c_t)$ follows the stochastic process

$$c_{t+1}=\mu+z_t+c_t+\sigma_c\varepsilon_{t+1}$$

$$z_{t+1}=\rho z_t+\sigma_z\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $c_0,z_0$ are initial conditions, $\rho\in(0,1)$. By setting $\rho$ close to but less than unity and $\sigma_z$ to be small, $z_t$ becomes a slowly moving component of the conditional mean of $E_t(c_{t+1}-c_t)$.

**a.**　Guess a value function of the form $U_t=k_0+k_1c_t+k_2z_t$, where $k_0,k_1$, and $k_2$ are scalar constants. In detail, derive formulas for $k_0,k_1,k_2$ that verify the recursion (14.7.6) (or (1) above).

**b.**　*(Optional extra credit)*　Derive a formula for the stochastic discount factor in this economy.

#### Exercise 14.11 Stochastic volatility

Consider the following pure exchange economy with one representative consumer and an exogenous consumption process. Consumption $C_t=\exp(c_t)$ follows the stochastic process

$$c_{t+1}=\mu+c_t+\sigma_c(s_t)\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $c_0,s_0$ are initial conditions, and $s_t$ is the time $t$ realization of a two state Markov chain on $\{0,1\}$ with transition matrix

$$P=\begin{bmatrix}\pi_0&1-\pi_0\\ 1-\pi_1&\pi_1\end{bmatrix},$$

where $\pi_0\in(0,1)$ and $\pi_1\in(0,1)$. It is true that

$$\sigma_c(s_t)=\begin{cases}\sigma_L,&\text{if }s_t=0;\\ \sigma_H,&\text{if }s_t=1,\end{cases}$$

where $0<\sigma_L<\sigma_H$. At time $t$, the consumer observes $c_t,s_t$ at time $t$. The consumer ranks consumption streams according to

$$(1)\quad U_0=E_0\sum_{t=0}^{\infty}\beta^t\left(\frac{C_t^{(1-\gamma)}}{1-\gamma}\right),$$

where $\beta\in(0,1)$, $E_0$ denotes the mathematical expectation conditional on $C_0,s_0$, and $\gamma\ge0$.

**a.**　Define the consumer’s stochastic discount factor $m_{t+1}$.

**b.**　Find a formula for the consumer’s stochastic discount factor $m_{t+1}$.

**c.**　Compute $E_t(m_{t+1})$ and interpret it.

**d.**　Compute $E_t(m_{t+1}m_{t+2})$ and interpret it.

**e.**　Use your answers to parts c and d to tell how you would expect the term structure of interest rates to behave over time in this economy.

**f.**　Describe how your approach to answering question c would change if, instead of observing $c_t,s_t$ at time $t$, the consumer observes only current and past values $c_t,c_{t-1},\ldots,c_0$ while having a prior distribution $s_0\sim\tilde\pi_0(s_0)$.

#### Exercise 14.12 Unknown μ

Consider the following pure exchange economy with one representative consumer and an exogenous consumption process. Consumption $C_t=\exp(c_t)$ follows the stochastic process

$$c_{t+1}=\mu+z_t+c_t+\sigma_c\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $c_0$ is an initial condition. The consumer ranks consumption streams according to

$$(1)\quad U_0=E_0\sum_{t=0}^{\infty}\beta^t\log(C_t),$$

where $\beta\in(0,1)$, $E_0$ denotes the mathematical expectation conditional on $C_0$, and $\gamma\ge0$. The consumer does not know $\mu$ but at time 0 believes that $\mu$ is described by a prior probability density $\mu\sim\mathcal N(\hat\mu_0,\sigma_\mu^2)$, where $\sigma_\mu>0$. At the beginning of time $t+1$, the consumer has observed the history $\{c_{s+1}-c_s,\ s=1,\ldots,t\}$.

**a.**　Find a formula for the consumer’s stochastic discount factor $m_{t+1}$ for $t\ge0$.

**b.**　In this economy, how does the gross rate of return on a one-period risk free bond at time $t$ behave through time? Can you tell whether it increases or decreases?

#### Exercise 14.13 Long-run risk, III

Consider the following pure exchange economy with one representative consumer and an exogenous consumption process. Consumption $C_t=\exp(c_t)$ follows the stochastic process

$$c_{t+1}=\mu+z_t+c_t+\sigma_c\varepsilon_{t+1}$$

$$z_{t+1}=\rho z_t+\sigma_z\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an i.i.d. scalar random process, $\mu>0$, and $c_0,z_0$ are initial conditions, $\rho\in(0,1)$. By setting $\rho$ close to but less than unity and $\sigma_z$ to be small, $z_t$ becomes a slowly moving component of the conditional mean of $E_t(c_{t+1}-c_t)$. The consumer ranks consumption streams according to

$$(1)\quad U_0=E_0\sum_{t=0}^{\infty}\beta^t\log(C_t),$$

where $\beta\in(0,1)$, $E_0$ denotes the mathematical expectation conditional on $C_0$, and $\gamma\ge0$. At time 0 the consumer believes that $\mu$ is described by a prior probability density $\mu\sim\mathcal N(\hat\mu_0,\sigma_\mu^2)$, where $\sigma_\mu>0$. The consumer never observes $z_t$ and at the start of period 0 believes that $z_0$ is distributed independently of $\mu$ and that $z_0\sim\mathcal N(\hat z_0,\sigma_{z_0}^2)$. At the beginning of time $t+1$, the consumer has observed the history $\{c_{s+1}-c_s,\ s=1,\ldots,t\}$.

**a.**　Find a formula for the consumer’s stochastic discount factor $m_{t+1}$ for $t\ge0$.

**b.**　Assume the values $(.995,.005,0,.99,.005,.00005)$ for $(\beta,\hat\mu_0,\hat z_0,\rho,\sigma_c,\sigma_{z_0})$. Please write a Matlab program to compute the gross rate of return on a one-period risk-free bond for $t=0,\ldots,10,000$. Plot it. In this economy, how does the gross rate of return on a one-period risk free bond at time $t$ behave through time?

#### Exercise 14.14 Affine term structure model

Recall the affine term structure model of section 14.11.2

$$p_t(n)=\exp(\bar A_n+\bar B_n z_t).$$

Please verify that $(\bar A_n,\bar B_n)$ can be computed recursively from

$$\bar A_{n+1}=\bar A_n+\bar B_n'(\mu-C\Lambda_0)+\frac{1}{2}\bar B_n'CC'\bar B_n-\delta_0$$

$$\bar B_{n+1}'=\bar B_n'(\phi-C\Lambda_z)-\delta_1',$$

subject to the initial conditions $\bar A_1=-\delta_0,\ \bar B_1=-\delta_1$. *Hint:* Apply the formula for the mean of a log normal random variable.

#### Exercise 14.15 Reverse engineering

An econometrician has discovered that the logarithm of consumption $c_t$ is well described by a stochastic process

$$(0)\quad c_{t+1}-c_t=\mu+\sigma_c\varepsilon_{t+1}$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$ is an iid scalar stochastic process. The econometrician has also discovered a stochastic discount factor of the form

$$(1)\quad \log m_{t+1}=-\delta-(c_{t+1}-c_t)+w\varepsilon_{t+1}-\frac{1}{2}w^2,$$

where $\delta>0,\ w=\sigma_c(1-\gamma),\ \gamma\ge1$. The stochastic discount factor works well in the sense that for a set of assets $j=1,\ldots,J$, GMM estimates of the Euler equations

$$(2)\quad E_t(R_{j,t+1}m_{t+1})=1$$

are satisfied to a good approximation. In addition, the econometrician has found that the gross return $R_{j,t+1}$ on asset $j$ is well described by

$$(3)\quad \log(R_{j,t+1})=\eta_{jt}+\alpha_j\varepsilon_{t+1}+\sigma_j u_{j,t+1}-\left(\frac{1}{2}\right)(\alpha_j^2+\sigma_j^2),$$

where $u_{j,t+1}\sim\mathcal N(0,1),\ E u_{j,t+1}\varepsilon_{t+1}=0$ for all $j$, and $\alpha_1=0$.

**a.**　Use restriction (2) to get a formula for $\eta_{jt}$ as a function of the other parameters in equations (0), (1), (2), and (3).

**b.**　Recalling that $\alpha_1=0$, state a formula for $\eta_{1t}$ that is a special case of the formula that you derived in part a. Please interpret $\eta_{1t}$.

**c.**　From your answers to parts a and b, please derive a formula that relates $\eta_{jt}$ to $\eta_{1t}$. Please interpret it in terms of risk prices.

**d.**　Reverse engineer an economic model in which $m_{t+1}$ described by (1) reflects the preferences of a representative consumer.

**e.**　Describe the representative consumer’s preferences derived in part d in the special case in which $\gamma=1$.

**f.**　Describe the representative consumer’s preferences derived in part d in the general case that $\gamma>1$. Please say what aspects of preferences the parameter $\gamma$ governs (e.g., risk aversion or intertemporal substitution or yet other things).

#### Exercise 14.16 Incomplete Markets, I

Consider the following incomplete-markets, pure exchange, two-person economy. Consumer $i$, $i=1,2$, orders consumption streams $\{C_t^i\}_{t=0}^{\infty}$ by

$$(1)\quad E_0\sum_{t=0}^{\infty}\beta^t U(C_t^i)$$

where $U(C)=\frac{C^{1-\gamma}}{1-\gamma},\ \gamma>0$, and $\beta\in(0,1)$. Consumer $i$ has a stochastic endowment of the consumption good described by

$$\log Y_{t+1}^i=\log Y_t^i+\mu+\sigma\epsilon_{t+1}^i$$

where $\epsilon_{t+1}^i\sim\mathcal N(0,1)$ for $i=1,2$, and $Y_0^i$ is given for $i=1,2$. The consumers trade a single asset: a risk-free bond whose gross rate of return between $t$ and $t+1$ is $R_t=\exp(r_t)$. Each consumer faces a sequence of budget constraints

$$(2)\quad C_t^i+R_t^{-1}b_{t+1}^i\le Y_t^i+b_t^i,\quad t\ge0$$

where $b_0^i=0$ for $i=1,2$, and where $b_t^i$ is person $i$’s holdings of free bonds at the beginning of time $t$. The gross interest rate $R_t$ is known at time $t$. Each consumer faces $R_t$ as a price taker and chooses a stochastic process for $\{C_t^i,b_{t+1}^i\}$ to maximize (1) subject to (2) and the initial conditions $Y_0^i,b_0^i$.

**a.**　For consumer $i$, please compute a “personal stochastic discount factor” evaluated at a no-trade $C_t^i=Y_t^i$ allocation. For $i\neq j$, does person $i$’s personal stochastic discount factor equal person $j$’s? Please explain why or why not.

**b.**　Where $\log\beta=-\rho$, verify that $C_t^i=Y_t^i,\ b_{t+1}^i=0,\ r_t=\rho+\gamma\mu-.5\sigma^2\gamma^2$ are competitive equilibrium objects for the incomplete markets economy with financial trades only in a risk free bond.

**c.**　In what sense does this economy display multiple stochastic discount factors? Is there anything that is unique about the stochastic discount factors?

#### Exercise 14.17 Incomplete Markets, II

Consider a version of the economy described in exercise 14.16 but in which the endowment processes for the two consumers are now described by

$$\log Y_{t+1}^i=\log Y_t^i+\mu+x_t+\sigma\epsilon_{t+1}^i$$

$$x_{t+1}=\lambda x_t+\sigma_x u_{t+1}$$

where $|\lambda|<1,\ \epsilon_{t+1}\sim\mathcal N(0,1)$, and $u_{t+1}\sim\mathcal N(0,1)$. Everything else about the economy is the same.

**a.**　Show that equilibrium objects are now $C_t^i=Y_t^i,\ b_{t+1}^i=0$ and

$$r_t=\rho+\gamma(\mu+x_t)-.5\sigma^2\gamma^2.$$

**b.**　Explain why the risk-free net interest rate varies over time while it did not in the problem 16 economy.

#### Exercise 14.18 Incomplete Markets, III

Consider a version of the economy described in exercise 14.16 in which the endowment processes for the two consumers are now described by

$$\log Y_{t+1}^i=\log Y_t^i+\mu+\sigma_t\epsilon_{t+1}^i$$

$$\log\sigma_{t+1}^2=\log\sigma_t^2+\sigma_\sigma u_{t+1}$$

where $u_{t+1}\sim\mathcal N(0,1)$ and $\epsilon_{t+1}\sim\mathcal N(0,1)$.

**a.**　Show that there exists an equilibrium net risk-free interest rate process $\{r_t\}$ such that $C_t^i=Y_t^i,\ b_{t+1}^i=0$ are equilibrium objects. Compute that $r_t$ process.

**b.**　During what sorts of periods are risk-free interest rates low? When are they high?

#### Exercise 14.19 Relative entropy

Conditional on $x_t$, under the “physical measure”, an $n$ dimensional state vector distribution of $x_{t+1}$ is $\mathcal N(\mu+\phi x_t,CC')$ for all $t\ge0$. Furthermore, $x_0\sim\mathcal N(\mu_0,\Sigma_0)$.

**a.**　Verify that $\{x_t\}_{t=0}^{\infty}$ has a vector autoregressive representation

$$x_{t+1}=\mu+\phi x_t+C\varepsilon_{t+1},$$

where $\varepsilon_{t+1}\sim\mathcal N(0,I)$ for all $t\ge0$.

**b.**　Let $\lambda_t=\lambda_0+\lambda_1' x_t$. Verify that conditional on $x_t$,

$$l(\varepsilon_{t+1};\lambda_t)=\exp\left(-\frac{\lambda_t'\lambda_t}{2}-\lambda_t'\varepsilon_{t+1}\right)$$

is a log normal random variable with mean unity.

**c.**　Argue that $l_{t+1}$ can be regarded as a likelihood ratio, being careful to describe the probability distributions in the numerator and denominator of the likelihood ratio.

**d.**　Let $\phi(x;\mu+\phi x_t,\Sigma_x)$ be a multivariate normal density with mean vector $\mu+\phi x_t$ and covariance matrix $\Sigma_x=CC'$. Verify that multiplying this density by the likelihood ratio $l(\varepsilon_{t+1})$ produces a probability density for $x_{t+1}$ conditional on $x_t$ that is normal with mean $\mu_x+\phi x_t-C\lambda_t$ and covariance $CC'$.

**e.**　Where $l$ is a likelihood ratio, the *entropy* of a density $l\phi$ relative to a density $\phi$ is defined as $El\log l$, where the expectation is taken under the distribution $\phi$. But this multiplication by $l$ changes the density to $l\phi$, so relative entropy also can be represented $\hat E\log(l)$ where the expectation $\hat E$ is taken with respect to the density $\phi l$. When $\log l_{t+1}=(-\frac{\lambda_t'\lambda_t}{2}-\lambda_t\varepsilon_{t+1})$ and $\phi_t(\epsilon_{t+1})\sim\mathcal N(0,I)$, verify that under the twisted density $l_{t+1}\phi_{t+1}$, $\varepsilon_{t+1}\sim\mathcal N(-\lambda_t,I)$. Use these findings to verify that relative entropy equals $\frac{\lambda_t'\lambda_t}{2}$.

*Note:* Relative entropy is a non-negative quantity that indicates the discrepancy of one distribution from another.

#### Exercise 14.20 Likelihood ratio process

Let $\{\varepsilon_{t+1}\}_{t=0}^{\infty}$ be a sequence of i.i.d. random vectors where $\varepsilon_{t+1}\sim\mathcal N(0,I)$. Assume that a likelihood process $\{\xi_t\}_{t=0}^{\infty}$ satisfies the recursion

$$\frac{\xi_{t+1}}{\xi_t}=\exp\left(-\lambda'\varepsilon_{t+1}-\frac{\lambda'\lambda}{2}\right),\quad t\ge0$$

where $\xi_0=1$.

**a.**　Verify that

$$\xi_t=\exp\left(-\lambda'(\varepsilon_t+\cdots+\varepsilon_1)-t\frac{\lambda'\lambda}{2}\right)\xi_0$$

so that $\log\xi_t\sim\mathcal N(-t\frac{\lambda'\lambda}{2},\ t\lambda'\lambda)$. Verify that $E\xi_t=1$ for all $t\ge0$ under the assumption that $\{\varepsilon_{t+1}\}_{t=0}^{\infty}$ is a sequence of i.i.d. random vectors where $\varepsilon_{t+1}\sim\mathcal N(0,I)$.

**b.**　Verify that $\{\xi_{t+1}\}_{t=0}^{\infty}$ is a martingale under the assumption that $\{\varepsilon_{t+1}\}_{t=0}^{\infty}$ is a sequence of i.i.d. random vectors where $\varepsilon_{t+1}\sim\mathcal N(0,I)$.

**c.**　Verify that $\xi_t$ is a log normal random variable for $t\ge1$. Please provide formulas for the mean, median, standard deviation, mode, variance, and skewness of $\xi_t$.

**d.**　*Extra credit:* Write a Python or Julia program to evaluate the cumulative distribution function for a log normal random variable. Suppose that $\lambda=1$. Evaluate the cumulative distribution function (CDF) of $\xi_t$ for $t=1,5,100,1000,10000$. Argue informally that as $t\to+\infty$, $\xi_t$ converges in distribution to 0 despite the fact that $E\xi_t=1$ for all $t\ge1$. How can this be?

*(Hint: Compute the skewness of the distribution of $\xi_t$ or plot the cdf of $\xi_t$ for various values of the nonnegative integer $t$.)*

#### Exercise 14.21 Distorted beliefs

A representative agent with “distorted beliefs” prices assets. The “physical measure” that governs the log of consumption growth is conistent with the law of motion

$$(1)\quad c_{t+1}-c_t=\mu+\sigma_c\varepsilon_{t+1},\quad t\ge0$$

where $\varepsilon_{t+1}\sim\mathcal N(0,1)$. However, the representative agent believes that the disturbance $\varepsilon_{t+1}$ in equation (1) actually has distribution $\mathcal N(w,1)$ where $w$ is a constant scalar. Call the probability measure under this distorted belief “the subjective measure” and denote the mathematical expectations taken under this measure $E^S(\cdot)$. The representative agent uses a stochastic discount factor described by

$$m_{t+1}^*=\exp(-\rho)\exp(-(c_{t+1}-c_t)),$$

so he acts as if he has time separable preferences with CRRA preferences and coefficient of risk aversion equal to 1. Assets are priced so that the return $R_{j,t+1}$ on any asset $j=1,\ldots,J$ obeys

$$(3)\quad E_t^S m_{t+1}^* R_{j,t+1}=1,$$

where $E_t^S$ is a conditional expectation with respect to subjective biased beliefs rather than the physical measure.

**a.**　Please explain the role of the parameters $\rho$ and $w$ in helping specification (2) attain the Hansen-Jagannathan bounds.

**b.**　A macroeconomist from Minnesota always imposes rational expectations, and so, instead of fitting equation (2) to the data taking into account the gap between the subjective and physical measure, fits the model

$$E_t^P m_{t+1}R_{j,t+1}=1,$$

where $E_t^P$ denotes a conditional expectation under the physical measure and $m_{t+1}$ is the stochastic discount factor fit by this rational expectations econometrician. Please reverse engineer a stochastic discount factor $m_{t+1}$ that this econometrician would he uncover if he managed to fit data described by equation (2) perfectly.

**c.**　Please interpret the stochastic discount factor $m_{t+1}$ discovered in part a in terms of the preference structure employed by Thomas Tallarini (2000).

#### Exercise 14.22 Costs of aggregate fluctuations

Nature or “the physical measure” makes the level of consumption $C_t=\exp(c_t)$ obey

$$(1)\quad C_{t+1}=\exp(\mu+\sigma_c\varepsilon_{t+1})C_t,$$

where $\varepsilon_{t+1}$ is $\mathcal N(0,1)$.

**a.**　Please compute $E_t^P C_{t+j}$ and $\mathrm{std}_t^P C_{t+j}$ for $j=1,2,\ldots$, where the superscript $P$ denotes the physical measure and $\mathrm{std}_t$ denotes a conditional standard deviation.

**b.**　A consumer of type $P$ evaluates consumption plans according to the utility recursion

$$(2)\quad U_t^P=\log C_t+\beta E_t^P U_{t+1}^P.$$

Please find a formula for $U_t^P$ as a function of time $t$ state variables, which you are free to define.

**c.**　A consumer of type $S$ believes that consumption growth is governed by equation (1) where $\epsilon_{t+1}\sim\mathcal N(w,1)$, where $w$ is a real valued scalar. Let $E^S$ be a mathematical expectation under the (subjective) $S$ distribution. A type $S$ consumer evaluates consumption plans according to the utility recursion

$$(3)\quad U_t^S=\log C_t+\beta E_t^S U_{t+1}^S.$$

Please find a formula for $U_t^S$ as a function of time $t$ state variables, which you are free to define.

**d.**　Please find a deterministic consumption process $\{C_t^{d,P}\}_{t=0}^{\infty}$ process with same expected growth rate as the process $\{C_t\}_{t=0}^{\infty}$ under the $P$ probability measure, i.e., a nonstochastic process satisfying a recursion

$$(4)\quad C_{t+1}^{d,P}=\exp(g^P)C_t^{d,P}$$

for all $t\ge0$. Tell how $g^P$ varies with $\mu$ and $\sigma_c$.

**e.**　Please find a deterministic consumption process $\{C_t^{d,S}\}_{t=0}^{\infty}$ process with same expected growth rate as the process $\{C_t\}_{t=0}^{\infty}$ under the $S$ probability measure, i.e., a nonstochastic process satisfying a recursion

$$(5)\quad C_{t+1}^{d,S}=\exp(g^S)C_t^{d,S}$$

for all $t\ge0$. Tell how $g^S$ varies with $\mu,\sigma_c$, and $w$.

**f.**　A consumer of type $P$ is offered a choice between a consumption process (1) under the $P$ measure starting from a given known and $C_0$ and a deterministic process (4) starting from a value $\tilde C_0^P$ that gives the same value of $U_0$ satisfying recursion (2). Please compute $\tilde C_0^P$ as a function of $C_0$.

**g.**　A consumer of type $S$ is offered a choice between a consumption process (1) under the $S$ measure for $\{\epsilon_{t+1}\}$ starting from a given known and $C_0$ and a deterministic process (5) starting from a value $\tilde C_0^S$ that gives the same value of $U_0$ satisfying recursion (2). Please compute $\tilde C_0^S$ as a function of $C_0$.

**h.**　(Extra credit) By comparing $U_0^P$ to $U^S$, please tell how much initial consumption $C_0$ a consumer of type $S$ would be willing to pay to become a consumer of type $P$. Please interpret this strange experiment as one that compares a situation in which a consumer faces both risk and ambiguity with one in which he or she faces risk only.

#### Exercise 14.23 Reverse engineering

Consider a setting with complete markets in one-period ahead Arrow securities. The state at $t$ is $X_t\in\mathbb R^+$. Let $x_t=\log X_t$. Arrow securities are characterized by the pricing kernel

$$(1)\quad Q(X_t,X_{t+1})=\frac{1}{\sigma_x\sqrt{2\pi}}\exp\left(-\rho-\gamma(x_{t+1}-x_t)+\frac{(x_{t+1}-x_t-\mu)^2}{2\sigma_x^2}\right).$$

Here $\rho>0,\ \mu>0,\ \sigma_x>0$. In this economy, the price at time $t$ of one unit of consumption at date $t+1$ contingent on $X_{t+1}\in\mathcal A$ is thus

$$\int_A Q(X_t,X_{t+1})dX_{t+1}.$$

**a.**　Please reverse engineer an economy in which formula (1) is indeed the kernel for one-period Arrow securities. Please describe preferences, endowments, technologies, and probability densities for this economy.

**b.**　Please describe the sense in which this economy does or does not have a representative agent.

**c.**　Please compute the yield on one-period risk-free claims.

**d.**　For this economy, please describe a (or the) stochastic discount factor and also a (or the) “physical measure”. Is the stochastic discount factor that you propose unique?

**e.**　Is this model of a stochastic discount factor capable of attaining Hansen-Jagannathan bounds with what you regard to be reasonable parameter values? Please compute a formula for what Hansen and Jagannathan call “the market price of risk”.

#### Exercise 14.24 Unpriced risk

Suppose that the following exponential quadratic stochastic discount factor correctly prices all returns:

$$(14.10)\quad \lambda_t=\lambda_0+\lambda_z z_t$$

$$\log(m_{t+1})=-r_t-\frac{1}{2}\lambda_t'\lambda_t-\lambda_t'\varepsilon_{t+1},$$

where the risk vector $\varepsilon_{t+1}\sim\mathcal N(0,I)$ is an i.i.d. vector that appears in the first-order vector autoregression

$$z_{t+1}=\mu+\phi z_t+C\varepsilon_{t+1}$$

$$r_t=\delta_0+\delta_1' z_t.$$

Let $u_{t+1}\sim\mathcal N(0,I)$ be another i.i.d. vector shock that is orthogonal to $\varepsilon_{s+1}$ for all $t$ and all $s$. Let a gross return process $R_{j,t+1}$ be described by

$$(14.11)\quad R_{j,t+1}=\exp\left(\nu_t(j)-\frac{1}{2}\alpha_t(j)'\alpha_t(j)-\frac{1}{2}\eta_t(j)'\eta_t(j)+\alpha_t(j)'\varepsilon_{t+1}+\eta_t(j)'u_{t+j}\right)$$

where

$$\alpha_t(j)=\alpha_0(j)+\alpha_z(j)z_t$$

$$\eta_t(j)=\eta_0(j)+\alpha_z(j)z_t.$$

Here $\alpha_0(j)$ and $\eta_0(j)$ are $m\times1$ vectors and $\alpha_z(j)$ and $\eta_z(j)$ are $m\times m$ matrices.

**a.**　Please verify that $E_t R_{j,t+1}=\exp(\nu_t(j))$.

**b.**　Please find a formula for $\nu_t(j)$ as a function of $z_t$ that verifies $E(m_{t+1}R_{j,t+1})=1$.

**c.**　Please explain why $\nu_t(j)$ depends on $\alpha_t(j)$ the way it does.

**d.**　Please explain why $\nu_t(j)$ depends on $\eta_t(j)$ the way it does.
