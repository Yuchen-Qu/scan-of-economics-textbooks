---
title: "Chapter 29 Equilibrium Search, Matching, and Lotteries"
book: "Recursive Macroeconomic Theory, Fourth Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(Thomas_J.Sargent)_Recursive_Macroeconomic_Theory.pdf"
pdf_pages: "1294–1307"
printed_pages: "1255–1268"
transcribed: "2026-12-24"
---

### 29.9. Concluding remarks

The frameworks of search and matching present various ways of departing from the frictionless Arrow-Debreu economy where all agents meet in a complete set of markets. This chapter has mainly focused on labor markets as a central application of these theories. The presented models have the concept of frictions in common, but there are also differences. The island economy has frictional unemployment without any externalities. An unemployed worker does not inflict any injury on other job seekers other than what a seller of a good imposes on his competitors. The equilibrium value to search, $v_u$, serves the function of any other equilibrium price of signaling to suppliers the correct social return from an additional unit supplied. In contrast, the matching model with its matching function is associated with externalities. Workers and firms impose congestion effects when they enter as unemployed in the matching function or add another vacancy in the matching function. To arrive at an efficient allocation in the economy, it is necessary that the bilaterally bargained wage be exactly right. In a labor market with homogeneous firms and workers, efficiency prevails only if the workers' bargaining strength, $\phi$, is exactly equal to the elasticity of the matching function with respect to the measure of unemployment, $\alpha$. In the case of heterogeneous jobs in the same labor market with a single matching function, we established the impossibility of efficiency without government intervention.

The matching model unarguably offers a richer analysis through its extra interaction effects, but it comes at the cost of the model's microeconomic structure. In an explicit economic environment, feasible actions can be clearly envisioned for any population size, even if there is only one Robinson Crusoe. The island economy is an example of such a model with its microeconomic assumptions, such as the time it takes to move from one island to another. In contrast, the matching model with its matching function imposes relationships between aggregate outcomes. It is therefore not obvious how the matching function arises when gradually increasing the population from one Robinson Crusoe to an economy with more agents. Similarly, it is an open question what determines when heterogeneous firms and labor have to be matched through a common matching function and when they have access to separate matching functions.

Peters (1991) and Montgomery (1991) suggest some microeconomic underpinnings to labor market frictions, which are further pursued by Burdett, Shi, and Wright (2001). Firms post vacancies with announced wages, and unemployed workers can apply to only one firm at a time. If the values of filled jobs differ across firms, firms with more valued jobs will have an incentive to post higher wages to attract job applicants. In an equilibrium, workers will be indifferent between applying to different jobs, and they are assumed to use identical mixed strategies in making their applications. In this way, vacancies may remain unfilled because some firms do not receive any applicants, and some workers may find themselves “second in line” for a job and therefore remain unemployed. When assuming a large number of firms that take market tightness as given for each posted wage, Montgomery finds that the decentralized equilibrium does maximize welfare for reasons similar to Moen's (1997) identical finding that was discussed earlier in this chapter.

Lagos (2000) derives a matching function from a model without any exogenous frictions at all. He studies a dynamic market for taxicab rides in which taxicabs seek potential passengers on a spatial grid and the fares are regulated exogenously. In each location, the shorter side determines the number of matches. It is shown that a matching function exists for this model, but this matching function is an equilibrium object that changes with policy experiments. Lagos sounds a warning that assuming an exogenous matching function when doing policy analysis might be misleading.

Throughout our discussion of search and matching models, we have assumed risk-neutral agents. Acemoglu and Shimer (1999), and Gomes, Greenwood, and Rebelo (2001) analyze a matching model and a search model, respectively, where agents are risk averse and hold precautionary savings because of imperfect insurance against unemployment.

As a work horse for frictional unemployment in macro labor research, we continue to explore the mechanics of the matching framework in chapter 30. In chapter 31, we study how “time averaging” has replaced employment lotteries as a theoretical foundation of aggregate labor supply.

### Exercises

#### *Exercise 29.1*　An island economy (Lucas and Prescott, 1974)

Let the island economy in this chapter have a productivity shock that takes on two possible values, $\{\theta_L,\theta_H\}$ with $0 < \theta_L < \theta_H$. An island's productivity remains constant from one period to another with probability $\pi \in (.5,1)$, and its productivity changes to the other possible value with probability $1-\pi$. These symmetric transition probabilities imply a stationary distribution where half of the islands experience a given $\theta$ at any point in time. Let $\hat x$ be the economy's labor supply (as an average per market).

**a.**　If there exists a stationary equilibrium with labor movements, argue that an island's labor force has two possible values, $\{x_1,x_2\}$ with $0 < x_1 < x_2$.

**b.**　In a stationary equilibrium with labor movements, construct a matrix $\Gamma$ with the transition probabilities between states $(\theta,x)$, and explain what the employment level is in different states.

**c.**　In a stationary equilibrium with labor movements, we observe only four values of the value function $v(\theta,x)$ where $\theta \in \{\theta_L,\theta_H\}$ and $x \in \{x_1,x_2\}$. Argue that the value function takes on the same value for two of these four states.

**d.**　Show that the condition for the existence of a stationary equilibrium with labor movements is

$$\beta(2\pi-1)\theta_H > \theta_L, \tag{1}$$

and, if this condition is satisfied, an implicit expression for the equilibrium value of $x_2$ is

$$[\theta_L + \beta(1-\pi)\theta_H] f'(2\hat x-x_2) = \beta\pi\theta_H f'(x_2). \tag{2}$$

**e.**　Verify that the allocation of labor in part d coincides with a social planner's solution when maximizing the present value of the economy's aggregate production. Starting from an initial equal distribution of workers across islands, condition (1) indicates when it is optimal for the social planner to increase the number of workers on high-productivity islands. The first-order condition for the social planner's choice of $x_2$ is then given by equation (2).

#### *Exercise 29.2*　Business cycles and search (Gomes, Greenwood, and Rebelo, 2001)

**Part I**　*The worker's problem*

Think about an economy in which workers all confront the following common environment: Time is discrete. Let $t=0,1,2,\ldots$ index time. At the beginning of each period, a previously employed worker can choose to work at her last period's wage or draw a new wage. If she draws a new wage, the old wage is lost and she will be unemployed in the current period. She can start work at the new wage in the next period. New wages are independent and identically distributed from the cumulative distribution function $F$, where $F(0)=0$, and $F(M)=1$ for $M < \infty$. Unemployed workers face a similar problem. At the beginning of each period, a previously unemployed worker can choose to work at last period's wage offer or to draw a new wage from $F$. If she draws a new wage, the old wage offer is lost and she can start working at the new wage in the following period. Someone offered a wage is free to work at that wage for as long as she chooses (she cannot be fired). The income of an unemployed worker is $b$, which includes unemployment insurance and the value of home production. Each worker seeks to maximize $E_0\sum_{t=0}^{\infty}(1-\mu)^t\beta^t I_t$, where $\mu$ is the probability that a worker dies at the end of a period, $\beta$ is the subjective discount factor, and $I_t$ is the worker's income in period $t$; that is, $I_t$ is equal to the wage $w_t$ when employed and the income $b$ when unemployed. Here, $E_0$ is the mathematical expectation operator, conditioned on information known at time $0$. Assume that $\beta \in (0,1)$ and $\mu \in (0,1)$.

**a.**　Describe the worker's optimal decision rule. In particular, what should an employed worker do? What should an unemployed worker do?

**b.**　How would an increase in $\mu$ affect an unemployed worker's behavior?

**Part II**　*Equilibrium unemployment rate*

The economy is populated with a continuum of the workers just described. There is an exogenous rate of new workers entering the labor market equal to $\mu$, which equals the death rate. New entrants are unemployed and must draw a new wage.

**c.**　Find an expression for the economy's unemployment rate in terms of exogenous parameters and the endogenous reservation wage. Discuss the determinants of the unemployment rate.

We now change the technology so that the economy fluctuates between booms ($B$) and recessions ($R$). In a boom, all employed workers are paid an extra $z > 0$. That is, the income of a worker with wage $w$ is $I_t = w+z$ in a boom and $I_t = w$ in a recession. Let whether the economy is in a boom or a recession define the *state* of the economy. Assume that the state of the economy is i.i.d. and that booms and recessions have the same probabilities of $.5$. The state of the economy is publicly known at the beginning of a period before any decisions are made.

**d.**　Describe the optimal behavior of employed and unemployed workers. When, if ever, might workers choose to quit?

**e.**　Let $w_B$ and $w_R$ be the reservation wages in booms and recessions, respectively. Assume that $w_B < w_R$. Let $G_t$ be the fraction of workers employed at wages $w \in [w_B,w_R]$ in period $t$. Let $U_t$ be the fraction of workers unemployed in period $t$. Derive difference equations for $G_t$ and $U_t$ in terms of the parameters of the model and the reservation wages, $\{F,\mu,w_B,w_R\}$.

**f.**　Figure 29.1 contains a simulated time series from the solution of the model with booms and recessions. Interpret the time series in terms of the model.

![Figure 29.1](../images/chapter29/fig29-1-1-unemployment-business-cycle.png)

*Figure 29.1: Unemployment during business cycles.*

#### *Exercise 29.3*　Business cycles and search again

The economy is either in a boom ($B$) or recession ($R$) with probability $.5$. The state of the economy ($R$ or $B$) is i.i.d. through time. At the beginning of each period, workers know the state of the economy for that period. At the beginning of each period, a previously employed worker can choose to work at her last period's wage or draw a new wage. If she draws a new wage, the old wage is lost, $b$ is received this period, and she can start working at the new wage in the following period. During recessions, new wages (for jobs to start next period) are i.i.d. draws from the c.d.f. $F$, where $F(0)=0$ and $F(M)=1$ for $M < \infty$. During booms, the worker can choose to quit and take *two* i.i.d. draws of a possible new wage (with the option of working at the higher wage, again for a job to start the next period) from the *same* c.d.f. $F$ that prevails during recessions. (This ability to choose is what “jobs are more plentiful during booms” means to workers.) Workers who are unemployed at the beginning of a period receive $b$ this period and draw either one (in recessions) or two (in booms) wage offers from the c.d.f. $F$ to start work next period.

A worker seeks to maximize $E_0\sum_{t=0}^{\infty}(1-\mu)^t\beta^t I_t$, where $\mu$ is the probability that a worker dies at the end of a period, $\beta$ is the subjective discount factor, and $I_t$ is the worker's income in period $t$; that is, $I_t$ is equal to the wage $w_t$ when employed and the income $b$ when unemployed.

**a.**　Write the Bellman equation(s) for a previously employed worker.

**b.**　Characterize the worker's quitting policy. If possible, compare reservation wages in booms and recessions. Will employed workers ever quit? If so, who will quit and when?

#### *Exercises 29.4–29.6*　European unemployment

The following three exercises are based on work by Ljungqvist and Sargent (1998), Marimon and Zilibotti (1999), and Mortensen and Pissarides (1999b), who calibrate versions of search and matching models to explain high European unemployment. Even though the specific mechanisms differ, they all attribute the rise in unemployment to generous benefits in times of more dispersed labor market outcomes for job seekers.

#### *Exercise 29.4*　Skill-biased technological change (Mortensen and Pissarides, 1999b)

Consider a matching model in discrete time with infinitely lived and risk-neutral workers who are endowed with different skill levels. A worker of skill type $i$ produces $h_i$ goods in each period that she is matched to a firm, where $i \in \{1,2,\ldots,N\}$ and $h_{i+1} > h_i$. Each skill type has its own but identical matching function $M(u_i,v_i) = A u_i^\alpha v_i^{1-\alpha}$, where $u_i$ and $v_i$ are the measures of unemployed workers and vacancies in skill market $i$. Firms incur a vacancy cost $c h_i$ in every period that a vacancy is posted in skill market $i$; that is, the vacancy cost is proportional to the worker's productivity. All matches are exogenously destroyed with probability $s \in (0,1)$ at the beginning of a period. An unemployed worker receives unemployment compensation $b$. Wages are determined in Nash bargaining between matched firms and workers. Let $\phi \in [0,1)$ denote the worker's bargaining weight in the Nash product, and we adopt the standard assumption that $\phi = \alpha$.

**a.**　Show analytically how the unemployment rate in a skill market varies with the skill level $h_i$.

**b.**　Assume an even distribution of workers across skill levels. For different benefit levels $b$, study numerically how the aggregate steady-state unemployment rate is affected by mean-preserving spreads in the distribution of skill levels.

**c.**　Explain how the results would change if unemployment benefits are proportional to a worker's productivity.

#### *Exercise 29.5*　Dispersion of match values (Marimon and Zilibotti, 1999)

We retain the matching framework of exercise 29.4 but assume that all workers have the same innate ability $h = \bar h$ and any earnings differentials are purely match specific. In particular, we assume that the meeting of a firm and a worker is associated with a random draw of a match-specific productivity $p$ from an exogenous distribution $G(p)$. If the worker and firm agree to stay together, the output of the match is then $p \cdot h$ in every period as long as the match is not exogenously destroyed as in exercise 29.4. We also keep the assumptions of a constant unemployment compensation $b$ and Nash bargaining over wages.

**a.**　Characterize the equilibrium of the model.

**b.**　For different benefit levels $b$, study numerically how the steady-state unemployment rate is affected by mean-preserving spreads in the exogenous distribution $G(p)$.

#### *Exercise 29.6*　Idiosyncratic shocks to human capital (Ljungqvist and Sargent, 1998)

We retain the assumption of exercise 29.5 that a worker's output is the product of his human capital $h$ and a job-specific component which we now denote $w$, but we replace the matching framework with a search model. In each period of unemployment, a worker draws a value $w$ from an exogenous wage offer distribution $G(w)$ and, if the worker accepts the wage $w$, he starts working in the following period. The wage $w$ remains constant throughout the employment spell that ends either because the worker quits or the job is exogenously destroyed with probability $s$ at the beginning of each period. Thus, in a given job with wage $w$, a worker's earnings $wh$ can only vary over time because of changes in human capital $h$. For simplicity, we assume that there are only two levels of human capital, $h_1$ and $h_2$ where $0 < h_1 < h_2 < \infty$. At the beginning of each period of employment, a worker's human capital is unchanged from last period with probability $\pi_e$ and is equal to $h_2$ with probability $1-\pi_e$. Losses of human capital are only triggered by exogenous job destruction. In the period of an exogenous job loss, the laid off worker's human capital is unchanged from last period with probability $\pi_u$ and is equal to $h_1$ with probability $1-\pi_u$. All unemployed workers receive unemployment compensation, and the benefits are equal to a replacement ratio $\gamma \in [0,1)$ times a worker's last job earnings.

**a.**　Characterize the equilibrium of the model.

**b.**　For different replacement ratios $\gamma$, study numerically how the steady-state unemployment rate is affected by changes in $h_1$.

**Comparison of models**

**c.**　Explain how the different models in exercises 29.4 through 29.6 address the observations that European welfare states have experienced less of an increase in earnings differentials as compared to the United States, but suffer more from long-term unemployment where the probability of gaining employment drops off sharply with the length of the unemployment spell.

**d.**　Explain why the assumption of infinitely lived agents is innocuous for the models in exercises 29.4 and 29.5, but the alternative assumption of finitely lived agents can make a large difference for the model in exercise 29.6.

#### *Exercise 29.7*　Temporary jobs and layoff costs

Consider a search model with temporary jobs. At the beginning of each period, a previously employed worker loses her job with probability $\mu$, and she can keep her job and wage rate from last period with probability $1-\mu$. If she loses her job (or chooses to quit), she draws a new wage and can start working at the new wage in the following period with probability 1. After a first period on the new job, she will again in each period face probability $\mu$ of losing her job. New wages are independent and identically distributed from the cumulative distribution function $F$, where $F(0)=0$, and $F(M)=1$ for $M < \infty$. The situation during unemployment is as follows. At the beginning of each period, a previously unemployed worker can choose to start working at last period's wage offer or to draw a new wage from $F$. If she draws a new wage, the old wage offer is lost and she can start working at the new wage in the following period. The income of an unemployed worker is $b$, which includes unemployment insurance and the value of home production. Each worker seeks to maximize $E_0\sum_{t=0}^{\infty}\beta^t I_t$, where $\beta$ is the subjective discount factor, and $I_t$ is the worker's income in period $t$; that is, $I_t$ is equal to the wage $w_t$ when employed and the income $b$ when unemployed. Here $E_0$ is the mathematical expectation operator, conditioned on information known at time 0. Assume that $\beta \in (0,1)$ and $\mu \in (0,1]$.

**a.**　Describe the worker's optimal decision rule.

Suppose that there are two types of temporary jobs: short-lasting jobs with $\mu_s$ and long-lasting jobs with $\mu_l$, where $\mu_s > \mu_l$. When the worker draws a new wage from the distribution $F$, the job is now randomly designated as either short-lasting with probability $\pi_s$ or long-lasting with probability $\pi_l$, where $\pi_s + \pi_l = 1$. The worker observes the characteristics of a job offer, $(w,\mu)$.

**b.**　Does the worker's reservation wage depend on whether a job is short-lasting or long-lasting? Provide intuition for your answer.

We now consider the effects of layoff costs. It is assumed that the government imposes a cost $\tau > 0$ on each worker that loses a job (or quits).

**c.**　Conceptually, consider the following two reservation wages, for a given value of $\mu$: (i) a previously unemployed worker sets a reservation wage for accepting last period's wage offer; (ii) a previously employed worker sets a reservation wage for continuing working at last period's wage. For a given value of $\mu$, compare these two reservation wages.

**d.**　Show that an unemployed worker's reservation wage for a short-lasting job exceeds her reservation wage for a long-lasting job.

**e.**　Let $\bar w_s$ and $\bar w_l$ be an unemployed worker's reservation wages for short-lasting jobs and long-lasting jobs, respectively. In period $t$, let $N_{st}$ and $N_{lt}$ be the fractions of workers employed in short-lasting jobs and long-lasting jobs, respectively. Let $U_t$ be the fraction of workers unemployed in period $t$. Derive difference equations for $N_{st}$, $N_{lt}$ and $U_t$ in terms of the parameters of the model and the reservation wages, $\{F,\mu_s,\mu_l,\pi_s,\pi_l,\bar w_s,\bar w_l\}$.

#### *Exercise 29.8*　Productivity shocks, job creation, and job destruction, donated by Rodolfo Manuelli

Consider an economy populated by a large number of identical individuals. The utility function of each individual is

$$\sum_{t=0}^{\infty} \beta^t x_t,$$

where $0 < \beta < 1$, $\beta = 1/(1+r)$, and $x_t$ is income at time $t$. All individuals are endowed with one unit of labor that is supplied inelastically: If the individual is working in the market, its productivity is $y_t$, while if he or she works at home, productivity is $z$. Assume that $z < y_t$. Individuals who are producing at home can also, at no cost, search for a market job. Individuals who are searching and jobs that are vacant get randomly matched. Assume that the number of matches per period is given by

$$M(u_t,x_t),$$

where $M$ is concave, increasing in each argument, and homogeneous of degree 1. In this setting, $u_t$ is interpreted as the total number of unemployed workers, and $v_t$ is the total number of vacancies. Let $\theta \equiv v/u$, and let $q(\theta) = M(u,v)/v$ be the probability that a vacant job (or firm) will meet a worker. Similarly, let $\theta q(\theta) = M(u,v)/u$ be the probability that an unemployed worker is matched with a vacant job. Jobs are exogenously destroyed with probability $s$. In order to create a vacancy, a firm must pay a cost $c > 0$ per period in which the vacancy is “posted” (i.e., unfilled). There is a large number of potential firms (or jobs), and this guarantees that the expected value of a vacant job, $V$, is zero. Finally, assume that when a worker and a vacant job meet, they bargain according to the Nash bargaining solution, with the worker's share equal to $\varphi$. Assume that $y_t = y$ for all $t$.

**a.**　Show that the zero-profit condition implies that

$$w = y - (r+s)c/q(\theta).$$

**b.**　Show that if workers and firms negotiate wages according to the Nash bargaining solution (with worker's share equal to $\varphi$), wages must also satisfy

$$w = z + \varphi(y-z+\theta c).$$

**c.**　Describe the determination of the equilibrium level of market tightness, $\theta$.

**d.**　Suppose that at $t=0$, the economy is at its steady state. At this point, there is a once-and-for-all increase in productivity. The new value of $y$ is $y' > y$. Show how the new steady-state value of $\theta$, $\theta'$, compares with the previous value. Argue that the economy “jumps” to the new value right away. Explain why there are no “transitional dynamics” for the level of market tightness, $\theta$.

**e.**　Let $u_t$ be the unemployment rate at time $t$. Assume that at time 0 the economy is at the steady-state unemployment rate corresponding to $\theta$, the “old” market tightness, and display this rate. Denote this rate as $u_0$. Let $\theta_0 = \theta'$. Note that change in unemployment rate is equal to the difference between job destruction at $t$, $JD_t$, and job creation at $t$, $JC_t$. It follows that

$$JD_t = (1-u_t)s,$$

$$JC_t = \theta_t q(\theta_t)u_t,$$

$$u_{t+1}-u_t = JD_t - JC_t.$$

Go as far as you can characterizing job creation and job destruction at $t=0$ (after the shock). In addition, go as far as you can describing the behavior of both $JC_t$ and $JD_t$ during the transition to the new steady state (the one corresponding to $\theta'$).

#### *Exercise 29.9*　Workweek restrictions, unemployment, and welfare, donated by Rodolfo Manuelli

Recently, France has moved to a shorter workweek of about 35 hours per week. In this exercise you are asked to evaluate the consequences of such a move. To this end, consider an economy populated by risk-neutral, income-maximizing workers with preferences given by

$$U = E_t \sum_{j=0}^{\infty} \beta^j y_{t+j},\quad 0 < \beta < 1,\quad 1+r = \beta^{-1}.$$

Assume that workers produce $z$ at home if they are unemployed, and that they are endowed with one unit of labor. If a worker is employed, he or she can spend $x$ units of time at the job, and $(1-x)$ at home, with $0 \leq x \leq 1$. Productivity on the job is $yx$, and $x$ is perfectly observed by both workers and firms.

Assume that if a worker works $x$ hours, his or her wage is $wx$.

Assume that all jobs have productivity $y > z$, and that to create a vacancy firms have to pay a cost of $c > 0$ units of output per period. Jobs are exogenously destroyed with probability $s$. Let the number of matches per period be given by

$$M(u,v),$$

where $M$ is concave, increasing in each argument, and homogeneous of degree one. In this setting, $u$ is interpreted as the total number of unemployed workers, and $v$ is the total number of vacancies. Let $\theta \equiv v/u$, and let $q(\theta) = M(u,v)/v$.

Assume that workers and firms bargain over wages, and that the outcome is described by a Nash bargaining outcome with the workers' bargaining power equal to $\varphi$.

**a.**　Go as far as you can describing the unconstrained (no restrictions on $x$ other than it be a number between 0 and 1) market equilibrium.

**b.**　Assume that $q(\theta) = A\theta^{-\alpha}$, for some $0 < \alpha < 1$. Does the solution of the planner's problem coincide with the market equilibrium?

**c.**　Assume now that the workweek is restricted to be less than or equal to $x^* < 1$. Describe the equilibrium.

**d.**　For the economy in part c, go as far as you can (if necessary, make additional assumptions) describing the impact of this workweek restriction on wages, unemployment rates, and the total number of jobs. Is the equilibrium optimal?

#### *Exercise 29.10*　Costs of creating a vacancy and optimality, donated by Rodolfo Manuelli

Consider an economy populated by risk-neutral, income-maximizing workers with preferences given by

$$U = E_t \sum_{j=0}^{\infty} \beta^j y_{t+j},\quad 0 < \beta < 1,\quad 1+r = \beta^{-1}.$$

Assume that workers produce $z$ at home if they are unemployed. Assume that all jobs have productivity $y > z$, and that to create a vacancy firms have to pay $p_A$, with $p_A = C'(v)$, per period when they have an open vacancy, with $v$ being the total number of vacancies. Assume that the function $C(v)$ is strictly convex, twice differentiable and increasing. Jobs are exogenously destroyed with probability $s$.

Let the number of matches per period be given by

$$M(u,v),$$

where $M$ is concave, increasing in each argument, and homogeneous of degree 1. In this setting, $u$ is interpreted as the total number of unemployed workers, and $v$ is the total number of vacancies. Let $\theta \equiv v/u$, and let $q(\theta) = M(u,v)/v$.

Assume that workers and firms bargain over wages and that the outcome is described by a Nash bargaining outcome with the worker's bargaining power equal to $\varphi$.

**a.**　Go as far as you can describing the market equilibrium. In particular, discuss how changes in the exogenous variables, $z$, $y$, and the function $C(v)$, affect the equilibrium outcomes.

**b.**　Assume that $q(\theta) = A\theta^{-\alpha}$ for some $0 < \alpha < 1$. Does the solution of the planner's problem coincide with the market equilibrium? Describe instances, if any, in which this is the case.

#### *Exercise 29.11*　Financial wealth, heterogeneity, and unemployment, donated by Rodolfo Manuelli

Consider the behavior of a risk-neutral worker who seeks to maximize the expected present discounted value of wage income. Assume that the discount factor is fixed and equal to $\beta$, with $0 < \beta < 1$. The interest rate is also constant and satisfies $1+r = \beta^{-1}$. In this economy, jobs last forever. Once the worker has accepted a job, he or she never quits and the job is never destroyed. Even though preferences are linear, a worker needs to consume a minimum of $a$ units of consumption per period. Wages are drawn from a distribution with support on $[a,b]$. Thus, any employed individual can have a feasible consumption level. There is no unemployment compensation.

Individuals of type $i$ are born with wealth $a^i$, $i=0,1,2$, where $a^0 = 0$, $a^1 = a$, $a^2 = a(1+\beta)$. Moreover, in the period that they are born, all individuals are unemployed. Population, $N_t$, grows at the constant rate $1+n$. Thus, $N_{t+1} = (1+n)N_t$. It follows that, at the beginning of period $t$, at least $nN_{t-1}$ individuals — those born in that period — will be unemployed. Of the $nN_{t-1}$ individuals born at time $t$, $\varphi^0$ are of type 0, $\varphi^1$ of type 1, and the rest, $1-\varphi^0-\varphi^1$, are of type 2. Assume that the mean of the offer distribution (the mean offered, not necessarily accepted, wage) is greater than $a/\beta$.

**a.**　Consider the situation of an unemployed worker who has $a^0 = 0$. Argue that this worker will have a reservation wage $w^*(0)=a$. Explain.

**b.**　Let $w^*(i)$ be the reservation wage of an individual with wealth $i$. Argue that $w^*(2) > w^*(1) > w^*(0)$. What does this say about the cross-sectional relationship between financial wealth and employment probability? Discuss the economic reasons underlying this result.

**c.**　Let the unemployment rate be the number of unemployed individuals at $t$, $U_t$, relative to the population at $t$, $N_t$. Thus, $u_t = U_t/N_t$. Argue that in this economy, the unemployment rate is constant.

**d.**　Consider a policy that redistributes wealth in the form of changes in the fraction of the population that is born with wealth $a^i$. Describe as completely as you can the effect upon the unemployment rate of changes in $\varphi^i$. Explain your results.

*Extra credit:* Go as far as you can describing the distribution of the random variable “number of periods unemployed” for an individual of type 2.
