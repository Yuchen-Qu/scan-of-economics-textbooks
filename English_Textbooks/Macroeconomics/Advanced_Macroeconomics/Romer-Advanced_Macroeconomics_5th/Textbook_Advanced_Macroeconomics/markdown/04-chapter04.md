---
title: "Chapter 4: Cross-Country Income Differences"
book: "Romer, Advanced Macroeconomics, 5th Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "168-206"
printed_pages: "149-187"
transcribed: "2026-11-29"
---

# Chapter 4　CROSS-COUNTRY INCOME DIFFERENCES

One of our central goals over the past three chapters has been to understand the vast variation in average income per person around the world. So far, however, our progress has been very limited. A key conclusion of the Solow model is that if physical capital’s share in income is a reasonable measure of capital’s importance in production, differences in capital account for little of cross-country income differences. The Ramsey–Cass–Koopmans and Diamond models have the same implication. And a key implication of models of endogenous growth is that since technology is nonrival, differences in technology are unlikely to be important to differences in income among countries.

　This chapter attempts to move beyond these negative conclusions. Work on cross-country income differences is extremely active, and has a much greater empirical focus than the work discussed in the previous chapters. It has two main branches. The first focuses on the proximate determinants of income. That is, it considers factors whose influence on income is clear and direct, such as the quantities of physical and human capital. It generally employs techniques like those of growth accounting, which we discussed in Section 1.7. Factors’ marginal products are measured using the prices they command in the market; these estimates of marginal products are then combined with estimates of differences in the quantities of factors to obtain estimates of the factors’ contributions to income differences.

　This work has the strength that one can often have a fair amount of confidence in its conclusions, but the weakness that it considers only immediate determinants of income. The second branch of work on cross-country income differences therefore tries to go deeper. Among the potential underlying determinants of income that researchers have considered are political institutions, geography, and religion. Unfortunately, accounting-style approaches can rarely be used to measure these forces’ effects on incomes. Researchers instead use various statistical techniques to attempt to estimate their effects. As a result, the effort to go deeper comes at the cost of reduced certainty about the results.

　One obvious proximate determinant of countries’ incomes other than physical capital is human capital. Section 4.1 therefore sets the stage for the accounting approach by extending our modeling of growth to include human capital. Section 4.2 then develops the accounting approach. Its main focus is on decomposing income differences into the contributions of physical capital, human capital, and output for given amounts of capital. We will see that variation in physical capital contributes relatively little to income differences; that variation in human capital contributes somewhat more; and that variation in output for given capital stocks appears to account for most of cross-country income differences.

　Sections 4.3 through 4.5 consider attempts to go deeper and investigate the sources of differences in these determinants of average incomes. Section 4.3 introduces *social infrastructure*: institutions and policies that determine the allocation of resources between activities that raise overall output and ones that redistribute it. Section 4.4 examines the evidence about the importance of social infrastructure. Section 4.5, which takes us very much to the frontier of current research, extends the analysis of social infrastructure in three directions. First, what specific factors within social infrastructure might be particularly important? Second, can we go even further and say anything about the determinants of social infrastructure? And third, are there factors that are not part of social infrastructure that are important to cross-country income differences?

　Finally, Section 4.6 asks what insights our analysis provides about cross-country differences in income growth rather than in income levels.

## 4.1　Extending the Solow Model to Include Human Capital

This section develops a model of growth that includes human as well as physical capital.[1] Because the model is not intended to explain growth in overall world income, it follows the Solow, Ramsey, and Diamond models in taking worldwide technological progress as exogenous. Further, our eventual goal is to make quantitative statements about cross-country income differences. The model therefore assumes Cobb–Douglas production; this makes the model tractable and leads easily to quantitative analysis. Our desire to do quantitative analysis also means that it is easiest to consider a model that, in the spirit of the Solow model, takes the saving rate and the allocation of resources to human-capital accumulation as exogenous. This will allow us to relate the model to measures of capital accumulation, which we can observe, rather than to preferences, which we cannot.

> **[Note 1]**　Jones and Vollrath (2013, Chapter 3) present a similar model.

### Assumptions

The model is set in continuous time. Output at time $t$ is

$$Y(t)=K(t)^{\alpha}[A(t)H(t)]^{1-\alpha}.\tag{4.1}$$

$Y$, $K$, and $A$ are the same as in the Solow model: $Y$ is output, $K$ is capital, and $A$ is the effectiveness of labor. $H$ is the total amount of productive services supplied by workers. That is, it is the total contribution of workers of different skill levels to production. It therefore includes the contributions of both raw labor (that is, skills that individuals are endowed with) and human capital (that is, acquired skills).

　The dynamics of $K$ and $A$ are the same as in the Solow model. An exogenous fraction $s$ of output is saved, and capital depreciates at an exogenous rate $\delta$. Thus,

$$\dot{K}(t)=sY(t)-\delta K(t).\tag{4.2}$$

The effectiveness of labor grows at an exogenous rate $g$:

$$\dot{A}(t)=gA(t).\tag{4.3}$$

　The model revolves around its assumptions about how the quantity of human capital is determined. The accumulation of human capital depends both on the amount of human capital created by a given amount of resources devoted to human-capital accumulation (that is, on the production function for human capital), and on the quantity of resources devoted to human-capital accumulation. With regard to the amount of human capital created from a given set of inputs, the model assumes that each worker’s human capital depends only on his or her years of education. This is equivalent to assuming that the only input into the production function for human capital is students’ time. The next section briefly discusses what happens if physical capital and existing workers’ human capital are also inputs to human-capital production. With regard to the quantity of resources devoted to human-capital accumulation, the model, paralleling the treatment of physical capital, takes the allocation of resources to human-capital accumulation as exogenous. To simplify further, it assumes that each worker obtains the same amount of education, and for the most part we focus on the case where that amount is constant over time.

　Thus, our assumption is that the quantity of human capital, $H$, is given by

$$H(t)=L(t)G(E),\tag{4.4}$$

where $L$ is the number of workers and $G(\bullet)$ is a function giving human capital per worker as a function of years of education per worker.[2] As usual, the number of workers grows at an exogenous rate $n$:

$$\dot{L}(t)=nL(t).\tag{4.5}$$

> **[Note 2]**　Expression (4.4) implies that of total labor services, $LG(0)$ is raw labor and $L[G(E)-G(0)]$ is human capital. If $G(0)$ is much smaller than $G(E)$, almost all of labor services are human capital.

　It is reasonable to assume that the more education a worker has, the more human capital he or she has. That is, we assume $G'(\bullet)>0$. But there is no reason to impose $G''(\bullet)<0$. As individuals acquire human capital, their ability to acquire additional human capital may improve. To put it differently, the first few years of education may mainly provide individuals with basic tools, such as the ability to read, count, and follow directions, that by themselves do not allow the individuals to contribute much to output but that are essential for acquiring additional human capital.

　The microeconomic evidence suggests that each additional year of education increases an individual’s wage by approximately the same *percentage* amount. If wages reflect the labor services that individuals supply, this implies that $G'(\bullet)$ is indeed increasing. Specifically, it implies that $G(\bullet)$ takes the form

$$G(E)=e^{\phi E},\quad\phi>0,\tag{4.6}$$

where we have normalized $G(0)$ to 1. For the most part, however, we will not impose this functional form in our analysis.

### Analyzing the Model

The dynamics of the model are exactly like those of the Solow model. The easiest way to see this is to define $k$ as physical capital per unit of effective labor services: $k=K/[AG(E)L]$. Analysis like that in Section 1.3 shows that the dynamics of $k$ are identical to those in the Solow model. That is,

$$\begin{aligned}\dot{k}(t)&=sf(k(t))-(n+g+\delta)k(t)\\&=sk(t)^{\alpha}-(n+g+\delta)k(t).\end{aligned}\tag{4.7}$$

In the first line, $f(\bullet)$ is the intensive form of the production function (see Section 1.2). The second line uses the fact that the production function is Cobb–Douglas.

　As in the Solow model, $k$ converges to the point where $\dot{k}=0$. From (4.7), this value of $k$ is $[s/(n+g+\delta)]^{1/(1-\alpha)}$, which we will denote $k^{*}$. We know that once $k$ reaches $k^{*}$, the economy is on a balanced growth path with output per worker growing at rate $g$.

　This analysis implies that the qualitative and quantitative effects of a change in the saving rate are the same as in the Solow model. To see this, note that since the equation of motion for $k$ is identical to that in the Solow model, the effects of a change in $s$ on the path of $k$ are identical to those in the Solow model. And since output per unit of effective labor services, $y$, is determined by $k$, it follows that the impact on the path of $y$ is identical.

　Finally, output per worker equals output per unit of effective labor services, $y$, times effective labor services per worker, $AG(E)$: $Y/L=AG(E)y$. The path of $AG(E)$ is not affected by the change in the saving rate: $A$ grows at exogenous rate $g$, and $G(E)$ is constant. Thus the impact of the change on the path of output per worker is determined entirely by its impact on the path of $y$.

　We can also describe the long-run effects of a rise in the number of years of schooling per worker, $E$. Since $E$ does not enter the equation for $\dot{K}$, the balanced-growth-path value of $k$ is unchanged, and so the balanced-growth-path value of $y$ is unchanged. And since $Y/L$ equals $AG(E)y$, it follows that the rise in $E$ increases output per worker on the balanced growth path by the same proportion that it increases $G(E)$.

　This model has two implications for cross-country income differences. First, it identifies an additional potential source of these differences: they can stem from differences in human capital as well as physical capital. Second, it implies that recognizing the existence of human capital does not change the Solow model’s implications about the effects of physical-capital accumulation. That is, the effects of a change in the saving rate are no different in this model than they are in the Solow model.

### Students and Workers

Our analysis thus far focuses on output per *worker*. In the case of a change in the saving rate, output per person behaves the same way as output per worker. But a change in the amount of time individuals spend in school changes the proportion of the population that is working. Thus in this case, output per person and output per worker behave differently.

　To say more about this issue, we need some additional demographic assumptions. The most natural ones are that each individual has some fixed lifespan, $T$, and spends the first $E$ years of life in school and the remaining $T-E$ years working. Further, for the overall population to be growing at rate $n$ and the age distribution to be well behaved, the number of people born per unit time must be growing at rate $n$.

　With these assumptions, the total population at $t$ equals the number of people born from $t-T$ to $t$. Thus if we use $N(t)$ to denote the population at $t$ and $B(t)$ to denote the number of people born at $t$,

$$\begin{aligned}N(t)&=\int_{\tau=0}^{T}B(t-\tau)d\tau\\&=\int_{\tau=0}^{T}B(t)e^{-n\tau}d\tau\\&=\frac{1-e^{-nT}}{n}B(t),\end{aligned}\tag{4.8}$$

where the second line uses the fact that the number of people born per unit time grows at rate $n$.

　Similarly, the number of workers at time $t$ equals the number of individuals who are alive and no longer in school. Thus it equals the number of people born from $t-T$ to $t-E$:

$$\begin{aligned}L(t)&=\int_{\tau=E}^{T}B(t-\tau)\,d\tau\\&=\int_{\tau=E}^{T}B(t)e^{-n\tau}d\tau\\&=\frac{e^{-nE}-e^{-nT}}{n}B(t),\end{aligned}\tag{4.9}$$

Combining expressions (4.8) and (4.9) gives the ratio of the number of workers to the total population:

$$\frac{L(t)}{N(t)}=\frac{e^{-nE}-e^{-nT}}{1-e^{-nT}}.\tag{4.10}$$

　We can now find output per person (as opposed to output per worker) on the balanced growth path. Output per person equals output per unit of effective labor services, $y$, times the amount of effective labor services supplied by the average person. And the amount of labor services supplied by the average person equals the amount supplied by the average worker, $A(t)G(E)$, times the fraction of the population that is working, $(e^{-nE}-e^{-nT})/(1-e^{-nT})$. Thus,

$$\left(\frac{Y}{N}\right)^{*}=y^{*}A(t)G(E)\frac{e^{-nE}-e^{-nT}}{1-e^{-nT}},\tag{4.11}$$

where $y^{*}$ equals $f(k^{*})$, output per unit of effective labor services on the balanced growth path.

　We saw above that a change in $E$ does not affect $y^{*}$. In addition, the path of $A$ is exogenous. Thus our analysis implies that a change in the amount of education each person receives, $E$, alters output per person on the balanced growth path by the same proportion that it changes $G(E)[(e^{-nE}-e^{-nT})/(1-e^{-nT})]$. A rise in education therefore has two effects on output per person. Each worker has more human capital; that is, the $G(E)$ term rises. But a smaller fraction of the population is working; that is, the $(e^{-nE}-e^{-nT})/(1-e^{-nT})$ term falls. Thus a rise in $E$ can either raise or lower output per person in the long run.[3]

> **[Note 3]**　See Problem 4.1 for an analysis of the “golden-rule” level of $E$ in this model.

　The specifics of how the economy converges to its new balanced growth path in response to a rise in $E$ are somewhat complicated. In the short run, the rise reduces output relative to what it otherwise would have been. In addition, the adjustment to the new balanced growth path is very gradual. To see these points, suppose the economy is on a balanced growth path with $E=E_0$. Now suppose that everyone born after some time, $t_0$, obtains $E_1>E_0$ years of education. This change first affects the economy at date $t_0+E_0$. From this date until $t_0+E_1$, everyone who is working still has $E_0$ years of education, and some individuals who would have been working if $E$ had not risen are still in school. The highly educated individuals start to enter the labor force at date $t_0+E_1$. The average level of education in the labor force does not reach its new balanced-growth-path value until date $t_0+T$, however. And even then, the stock of physical capital is still adjusting to the changed path of effective labor services, and so the adjustment to the new balanced growth path is not complete.

　These results about the effects of an increase in education on the path of output per person are similar to the Solow model’s implications about the effects of an increase in the saving rate on the path of consumption per person. In both cases, the shift in resources leads to a short-run fall in the variable of interest (output per person in this model, consumption per person in the Solow model). And in both cases, the long-run effect on the variable of interest is ambiguous.

## 4.2　Empirical Application: Accounting for Cross-Country Income Differences

A central goal of accounting-style studies of income differences is to decompose those differences into the contributions of physical-capital accumulation, human-capital accumulation, and other factors. Such a decomposition has the potential to offer significant insights into cross-country income differences. For example, if we were to find that differences in human-capital accumulation account for most of income differences, this would suggest that to understand income differences, we should focus on factors that affect human-capital accumulation.

　Two leading examples accounting-style income decompositions are those performed by Hall and Jones (1999) and Klenow and Rodríguez-Clare (1997). These authors measure differences in the accumulation of physical and human capital, and then use a framework like the previous section's to estimate the quantitative importance of those differences to income differences. They then measure the role of other forces as a residual.

### Procedure

Hall and Jones and Klenow and Rodríguez-Clare begin by assuming, as we did in the previous section, that output in a given country is a Cobb–Douglas combination of physical capital and effective labor services:

$$Y_i=K_i^{\alpha}(A_iH_i)^{1-\alpha},\tag{4.12}$$

where $i$ indexes countries. Since $A$'s contribution will be measured as a residual, it reflects not just technology or knowledge, but all forces that determine output for given amounts of physical capital and labor services.

　Dividing both sides of (4.12) by the number of workers, $L_i$, and taking logs yields

$$\ln\frac{Y_i}{L_i}=\alpha\ln\frac{K_i}{L_i}+(1-\alpha)\ln\frac{H_i}{L_i}+(1-\alpha)\ln A_i.\tag{4.13}$$

The basic idea in these papers, as in growth accounting over time, is to measure directly all the ingredients of this equation other than $A_i$ and then compute $A_i$ as a residual. Thus (4.13) can be used to decompose differences in output per worker into the contributions of physical capital per worker, labor services per worker, and other factors.

　Klenow and Rodríguez-Clare and Hall and Jones observe, however, that this decomposition may not be the most interesting one. Suppose, for example, that the level of $A$ rises with no change in the saving rate or in education per worker. The resulting higher output increases the amount of physical capital (since the premise of the example is that the saving *rate* is unchanged). When the country reaches its new balanced growth path, physical capital and output are both higher by the same proportion as the increase in $A$. The decomposition in (4.13) therefore attributes fraction $\alpha$ of the long-run increase in output per worker in response to the increase in $A$ to physical capital per worker. It would be more useful to have a decomposition that attributes all the increase to the residual, since the rise in $A$ was the underlying source of the increase in output per worker.

　To address this issue, Klenow and Rodríguez-Clare and Hall and Jones, following David (1977), subtract $\alpha\ln(Y_i/L_i)$ from both sides of (4.13). This yields

$$\begin{aligned}(1-\alpha)\ln\frac{Y_i}{L_i}&=\left(\alpha\ln\frac{K_i}{L_i}-\alpha\ln\frac{Y_i}{L_i}\right)+(1-\alpha)\ln\frac{H_i}{L_i}+(1-\alpha)\ln A_i\\&=\alpha\ln\frac{K_i}{Y_i}+(1-\alpha)\ln\frac{H_i}{L_i}+(1-\alpha)\ln A_i.\end{aligned}\tag{4.14}$$

Dividing both sides by $1-\alpha$ gives us

$$\ln\frac{Y_i}{L_i}=\frac{\alpha}{1-\alpha}\ln\frac{K_i}{Y_i}+\ln\frac{H_i}{L_i}+\ln A_i.\tag{4.15}$$

Equation (4.15) expresses output per worker in terms of physical-capital intensity (that is, the capital-output ratio, $K/Y$), labor services per worker, and a residual. It is no more correct than equation (4.13): both result from manipulating the production function, (4.12). But (4.15) is more insightful for our purposes: it assigns the long-run effects of changes in labor services per worker and the residual entirely to those variables.

### Data and Basic Results

Data on output and the number of workers are available from the Penn World Tables. Hall and Jones and Klenow and Rodríguez-Clare estimate physical-capital stocks using data on investment from the Penn World Tables and reasonable assumptions about the initial stocks and depreciation. Data on income shares suggest that $\alpha$, physical capital's share in the production function, is around one-third for almost all countries (Gollin, 2002).

　The hardest part of the analysis is to estimate the stock of labor services, $H$. Hall and Jones take the simplest approach. They consider only years of schooling. Specifically, they assume that $H_i$ takes the form $e^{\phi(E_i)}L_i$, where $E_i$ is the average number of years of education of workers in country $i$ and $\phi(\bullet)$ is an increasing function. In the previous section, we considered the possibility of a linear $\phi(\bullet)$ function: $\phi(E)=\phi E$. Hall and Jones argue, however, that the microeconomic evidence suggests that the percentage increase in earnings from an additional year of schooling falls as the amount of schooling rises. On the basis of this evidence, they assume that $\phi(E)$ is a piecewise linear function with a slope of 0.134 for $E$ below 4 years, 0.101 for $E$ between 4 and 8 years, and 0.068 for $E$ above 8 years.

　Armed with these data and assumptions, Hall and Jones use expression (4.15) to estimate the contributions of physical-capital intensity, schooling, and the residual to output per worker in each country. They summarize their results by comparing the five richest countries in their sample with the five poorest. Average output per worker in the rich group exceeds the average in the poor group by a stunning factor of 31.7. On a log scale, this is a difference of 3.5. The difference in the average $[\alpha/(1-\alpha)]\ln(K/Y)$ between the two groups is 0.6; in $\ln(H/L)$, 0.8; and in $\ln A$, 2.1. That is, they find that only about a sixth of the gap between the richest and poorest countries is due to differences in physical-capital intensity, and that less than a quarter is due to differences in schooling. Klenow and Rodríguez-Clare, using slightly different assumptions, reach similar conclusions.

　An additional finding from Hall and Jones's and Klenow and Rodríguez-Clare's decompositions is that the contributions of physical capital, schooling, and the residual are not independent. Hall and Jones, for example, find a substantial correlation across countries between their estimates of $\ln(H_i/L_i)$ and $\ln A_i$ ($\rho=0.52$), and a modest correlation between their estimates of $[\alpha/(1-\alpha)]\ln(K_i/L_i)$ and $\ln A_i$ ($\rho=0.25$); they also find a substantial correlation between the two capital terms ($\rho=0.60$).

### More Detailed Examinations of Human Capital

Hall and Jones's and Klenow and Rodríguez-Clare's decompositions have been extended in numerous ways. For the most part, the extensions suggest a larger role for variations in human capital and a smaller role for variations in physical capital, with no clear change in the importance of the residual.[4]

> **[Note 4]**　The accounting approach has also been applied to various aspects of cross-country income differences other than the decomposition into the contributions of physical-capital accumulation, human-capital accumulation, and a residual. For example, as discussed in Section 1.7, it has been used to estimate the role of misallocation of inputs in cross-country differences in productivity; thus there it is being used to measure one source of variation in the residual in Hall and Jones's and Klenow and Rodríguez-Clare's three-way decomposition. See Caselli (2005) and Hsieh and Klenow (2010) for broader discussions of the accounting approach.

　Many of the extensions concern the role of human capital. Hall and Jones's calculations ignore all differences in human capital other than differences in years of education. But there are many other sources of variation in human capital. School quality, on-the-job training, informal human-capital acquisition, child-rearing, and even prenatal care vary significantly across countries. The resulting differences in human capital may be large.

　One way to incorporate differences in human-capital quality into the analysis is to continue to use the decomposition in equation (4.15), but to obtain a more comprehensive measure of human capital. A natural approach to comparing the overall human capital of workers in different countries is to compare the wages they would earn in the same labor market. Since the United States has immigrants from many countries, this can be done by examining the wages of immigrants from different countries in the United States. Of course, there are complications. For example, immigrants are not chosen randomly from the workers in their home countries, and they may have characteristics (most obviously, their skills in English) that have a much larger impact on their earnings in the United States than on their earnings in their home countries. Nonetheless, looking at immigrants' wages provides important information about whether there are large differences in human-capital quality.

　This idea is pursued briefly by Klenow and Rodríguez-Clare, and more fully by Hendricks (2002), Schoellman (2012), and Hendricks and Schoellman (2017). These studies all find that immigrants to the United States with a given amount of education and experience typically earn somewhat but not dramatically less when they come from lower-income countries. This suggests that cross-country differences in human capital are larger than suggested solely by differences in years of schooling, and that the role of the residual is therefore smaller. It turns out, however, the treatment of the complications mentioned above is very important to the quantitative interpretation of this result. Most notably, the earlier studies conclude that nonrandom selection of immigrants is not quantitatively large, and thus that incorporating differences in human-capital quality does not have large implications for the relative roles of differences in human-capital accumulation and the residual. But the most recent work concludes that there is strong positive selection of immigrants from poorer countries. That is, immigrants from poorer countries appear to have considerably higher home-country earnings than workers who do not migrate. This implies that looking at the human capital of immigrants from poor countries significantly overstates the average human capital of workers in those countries—which in turn implies a larger role for human capital and a smaller role for the residual in cross-country income differences.

　The analysis of human capital has been extended in several other ways. For example, Hendricks (2002) estimates the returns to different amounts of education rather than imposing the piecewise linear form assumed by Hall and Jones. His results suggest somewhat smaller differences in human capital across countries, and hence somewhat larger differences in the residual. To give another example, Lagakos, Moll, Porzio, Qian, and Schoellman (2016) consider returns not to education but to experience, and find that they are systemically lower in poorer countries. This finding points in the direction of larger cross-country differences in human capital, and thus of a smaller role of the residual.

　As a final example, various studies try to relax the assumption of Hall and Jones and Klenow and Rodríguez-Clare that low-skill and high-skill workers are perfect substitutes in production. If they are complements, the typical worker in a low-income country (who has low skills) may have low wages in part not because output for a given set of inputs is low, but because he or she has few high-skill workers to work with. And indeed, the premium to having high skills is larger in poor countries. Hendricks (2002) finds that when he chooses an elasticity of substitution between low-skill and high-skill workers to fit the cross-country pattern of skill premiums, he is able to explain a moderate additional part of cross-country income differences.

　Finally, a general issue with decompositions along the lines of equation (4.15) that use broader measures of human capital is that they suffer from a disadvantage like that of our preliminary decomposition, (4.13). Physical capital and output for given quantities of human and physical capital are likely to affect human-capital accumulation for a given number of years of education. For example, differences in the amount of physical capital in schools are likely to lead to differences in school quality. If so, a rise in the saving rate or the residual raises income per worker partly by increasing the stock of human capital for a given number of years of education. With a comprehensive measure of human capital, the decomposition in (4.15) assigns that portion of the rise in income to human capital. But just as the decomposition in (4.15) is arguably more informative than the decomposition in (4.13), a decomposition that assigned such changes in human capital to the underlying change in the saving rate or in the residual might be more informative than one that assigns it to human capital.

　Unfortunately, researchers have not found a satisfactory way of addressing this issue. For example, Klenow and Rodríguez-Clare investigate the possibility of specifying a production function for human capital and then using this to create an alternative decomposition. However, the results prove to be very sensitive to the details of how the production function for human capital is specified.

　At this point, there is no general agreement about how these various issues related to human capital alter the conclusions of Hall and Jones's and Klenow and Rodríguez-Clare's original analyses. The consensus is that human capital is probably somewhat more important to cross-country income differences than those authors find, but the issue of whether the difference is large or small is unsettled.

### More Detailed Examinations of Physical Capital

Hall and Jones's and Klenow and Rodríguez-Clare's decomposition has also been extended on the physical-capital side. The most thorough extension is that of Hsieh and Klenow (2007). Hsieh and Klenow begin by observing that a lower capital-output ratio presumably reflects a lower average investment-output ratio. They then note that, as a matter of accounting, there are three possible sources of a lower investment-output ratio. First, and most obviously, it can arise because the fraction of nominal income devoted to investment is smaller. Second, it can arise because investment goods are more costly (for example, because of distortionary policies or transportation costs), so that a given amount of investment spending yields a smaller quantity of investment (Jones, 1994). And third, it can arise because noninvestment goods have lower prices, which again has the effect that devoting a given fraction of nominal income to investment yields a smaller quantity of investment goods.

　It has long been known that nontradable consumption goods, such as haircuts and taxi rides, are generally cheaper in poorer countries; this is the *Balassa-Samuelson effect*. The reasons for the effect are uncertain. One possibility is that it arises because these goods use unskilled labor, which is comparatively cheap in poor countries, more intensively. Another is that it occurs because these goods are of lower quality in poor countries.

　If lower income leads to lower prices of nontradable consumption goods, this implies that a fall in $H$ or $A$ with the saving rate and the price of investment goods held fixed tends to lower the capital-output ratio. Thus, although the decomposition in (4.15) (like the decomposition in [4.13]) is not incorrect, it is probably more insightful to assign the differences in income per worker that result from income's impact on the price of nontradables, and hence on investment for a given saving rate, to the underlying differences in $H$ and $A$ rather than to physical capital.

　To see how Hsieh and Klenow decompose differences in the investment-output ratio into the contributions of the three determinants they identify, consider for simplicity a country that produces nontradable and tradable consumption goods and that purchases all its investment goods abroad. Let $Q_N$ and $Q_T$ denote the quantities of the two types of consumption goods that are produced in the country, and let $I$ denote the quantity of investment goods purchased from abroad. Similarly, let $P_N$, $P_T$, and $P_I$ denote the domestic prices of the three types of goods, and let $P_N^*$, $P_T^*$, and $P_I^*$ denote their prices in a typical country in the world. Finally, assume that $P_T$ and $P_T^*$ are equal.[5]

> **[Note 5]**　It is straightforward to extend the analysis to allow for the possibilities that $P_T\neq P_T^*$ and that some investment goods are produced domestically.

　With these assumptions, the value of the country's output at “world” prices is $P_N^*Q_N+P_T^*Q_T$, and the value of its investment at world prices is $P_I^*I$. Thus its investment-output ratio is $P_I^*I/(P_N^*Q_N+P_T^*Q_T)$. We can write this ratio as the product of three terms:

$$\frac{P_I^*I}{P_N^*Q_N+P_T^*Q_T}=\frac{P_II}{P_NQ_N+P_TQ_T}\,\frac{P_I^*}{P_I}\,\frac{\dfrac{P_N}{P_T}Q_N+Q_T}{\dfrac{P_N^*}{P_T^*}Q_N+Q_T}.\tag{4.16}$$

The three terms correspond to the three determinants of the investment-output ratio described above. The first is the fraction of nominal income devoted to investment; that is, loosely speaking, it is the economy's saving rate. The second is the world price relative to the domestic price of investment goods. The third reflects differences between the domestic and world prices of nontradable consumption goods (recall that $P_T=P_T^*$ by assumption).

　Hsieh and Klenow find that as we move from rich to poor countries, only about a quarter of the decline in the investment-output ratio comes from a fall in the saving rate; almost none comes from increases in the price of investment goods (as would occur, for example, if poor countries imposed tariffs and other barriers to the purchase of investment goods); and three-quarters comes from the lower price of nontradable consumption goods. Because only a small fraction of cross-country income differences is due to variation in the capital-output ratio to begin with, this implies that only a very small part is due to variation in the saving rate.

　As we have discussed, the reasons that nontradable consumption goods are cheaper in poorer countries are not fully understood. But if lower income from any source tends to reduce the price of nontradables, this would mean that reduced human-capital accumulation or a lower value of the residual would reduce the investment-output ratio for a given saving rate, and so reduce the capital-output ratio. A decomposition that assigned the resulting portion of cross-country income differences to human capital and the residual would show a greater role for differences in human capital and the residual, and—since the remaining variation in the ratio of physical capital to output is small—almost none to physical capital.

## 4.3　Social Infrastructure

The analysis in the previous section tells us about the roles of physical-capital accumulation, human-capital accumulation, and output for given quantities of capital in cross-country income differences. But we would like to go deeper and investigate the determinants of these sources of income differences.

　A leading candidate hypothesis is that differences in these determinants of income stem largely from differences in what Hall and Jones call *social infrastructure*. By social infrastructure, Hall and Jones mean institutions and policies that align private and social returns to activities.[6]

> **[Note 6]**　This specific definition of social infrastructure is due to Jones.

　There is a tremendous range of activities where private and social returns may differ. They fall into two main categories. The first consists of various types of investment. If an individual engages in conventional saving, acquires education, or devotes resources to R&D, his or her private returns are likely to fall short of the social returns because of taxation, expropriation, crime, externalities, and so on.

　The second category consists of activities intended for the individual's current benefit. An individual can attempt to increase his or her current income through either production or diversion. Production refers to activities that increase the economy's total output at a point in time. Diversion, which we encountered in Section 3.4 under the name *rent-seeking*, refers to activities that merely reallocate that output. The social return to rent-seeking activities is zero by definition, and the social return to productive activities is the amount they contribute to output. As with investment, there are many reasons the private returns to rent-seeking and to production may differ from their social returns.

　Discussions of diversion or rent-seeking often focus on its most obvious forms, such as crime, lobbying for tax benefits, and frivolous lawsuits. Since these activities use only small fractions of resources in advanced economies, it is natural to think that rent-seeking is not of great importance in those countries. But rent-seeking consists of much more than these pure forms. Such commonplace activities as firms engaging in price discrimination, workers providing documentation for performance evaluations, and consumers clipping coupons have large elements of rent-seeking. Indeed, such everyday actions as locking one's car or going to a concert early to try to get a ticket involve rent-seeking. Thus substantial fractions of resources are probably devoted to rent-seeking even in advanced countries. And it seems plausible that the fraction is considerably higher in less developed countries. If this is correct, differences in rent-seeking may be an important source of cross-country income differences. Likewise, as described in Section 3.4, the extent of rent-seeking in the world as a whole may be an important determinant of worldwide growth.[7]

> **[Note 7]**　The seminal paper on rent-seeking is Tullock (1967). Rent-seeking is important to many phenomena other than cross-country income differences. For example, Krueger (1974) shows its importance for understanding the effects of tariffs and other government interventions, and Posner (1975) argues that it is essential to understanding the welfare effects of monopoly.

　There are many different aspects of social infrastructure. It is useful to divide them into three groups. The first group consists of features of the government's fiscal policy. For example, the tax treatment of investment and marginal tax rates on labor income directly affect relationships between private and social returns. Only slightly more subtly, high tax rates induce such forms of rent-seeking as devoting resources to tax evasion and working in the underground economy despite its relative inefficiency.

　The second group of institutions and policies that make up social infrastructure consists of factors that determine the environment that private decisions are made in. If crime is unchecked or there is civil war or foreign invasion, private rewards to investment and to activities that raise overall output are low. At a more mundane level, if contracts are not enforced or the courts' interpretation of them is unpredictable, long-term investment projects are unattractive. Similarly, competition, with its rewards for activities that increase overall output, is more likely when the government allows free trade and limits monopoly power.

　The final group of institutions and policies that constitute social infrastructure are ones that affect the extent of rent-seeking activities by the government itself. As Hall and Jones stress, although well-designed government policies can be an important source of beneficial social infrastructure, the government can be a major rent-seeker. Government expropriation, the solicitation of bribes, and the doling out of benefits in response to lobbying or to actions that benefit government officials can be important forms of rent-seeking.

　Because social infrastructure has many dimensions, poor social infrastructure takes many forms. There can be Stalinist central planning where property rights and economic incentives are minimal. There can be “kleptocracy”—an economy run by an oligarchy or a dictatorship whose main interest is personal enrichment and preservation of power, and which relies on expropriation and corruption. There can be near-anarchy, where property and lives are extremely insecure. And so on.

## 4.4　Empirical Application: Social Infrastructure and Cross-Country Income Differences

The idea that institutions and policies that affect the relationship between private returns and social benefits are crucial to economic performance dates back at least to Adam Smith. But it has recently received renewed attention. One distinguishing feature of this recent work is that it attempts to provide empirical evidence about the importance of social infrastructure.

### A Regression Framework

In thinking about the evidence concerning the importance of social infrastructure, it is natural to consider a simple regression framework. Suppose income in country $i$ is determined by social infrastructure and other forces. We can express this as

$$\ln\left(\frac{Y_i}{L_i}\right)=a+bSI_i+e_i.\tag{4.17}$$

Here $Y/L$ is output per worker, $SI$ is social infrastructure, and $e$ reflects other influences on income. Examples of papers that try to find measures of social infrastructure and then estimate regressions in the spirit of (4.17) include Sachs and Warner (1995); Knack and Keefer (1995); Mauro (1995); Acemoglu, Johnson, and Robinson (2001); and Hall and Jones. These papers investigate both the magnitude of social infrastructure's effect on income and the fraction of the cross-country variation in income that is due to variations in social infrastructure. The hypothesis that social infrastructure is critical to income differences predicts that it is the source of a large fraction of those differences.

　Attempts to estimate relationships like (4.17) must confront two major problems. The first is the practical one of how to measure social infrastructure. The second is the conceptual one of how to obtain accurate estimates of the parameters in (4.17) given a measure of social infrastructure.

　For the moment, assume that we have a perfect measure of social infrastructure, and focus on the second problem. Equation (4.17) looks like a regression. Thus it is natural to consider estimating it by ordinary least squares (OLS). And indeed, many papers estimating the effects of social infrastructure use OLS regressions.

　For OLS to produce unbiased estimates, the right-hand-side variable (here, social infrastructure) must be uncorrelated with the residual (here, other influences on income per worker). So to address the question of whether OLS is likely to yield reliable estimates of social infrastructure's impact on income, we must think about whether social infrastructure is likely to be correlated with other influences on income.

　Unfortunately, the answer to that question appears to be yes. Suppose, for example, that cultural factors, such as religion, have important effects on income that operate through channels other than social infrastructure. Some religions may instill values that promote thrift and education and that discourage rent-seeking. It seems likely that countries where such religions are prevalent would tend to adopt institutions and policies that do a relatively good job of aligning private and social returns. Thus there would be positive correlation between social infrastructure and the residual.

　To give another example, suppose geography has an important direct impact on income. Some climates may be unfavorable to agriculture and favorable to disease, for example. The fact that countries with worse climates are poorer means they have fewer resources with which to create good social infrastructure. Thus again there will be correlation between social infrastructure and the residual.[8]

> **[Note 8]**　We will return to the subject of geography and cross-country income differences in Section 4.5. There, we will encounter another potential source of correlation between direct geographic influences on income and social infrastructure.

　In short, OLS estimates of (4.17) are likely to suffer from *omitted-variable bias*. Omitted-variable bias is a pervasive problem in empirical work in economics.

　The solution to omitted-variable bias is to use *instrumental variables* (IV) rather than OLS. The intuition behind IV estimation is easiest to see using the two-stage least squares interpretation of instrumental variables. What one needs are variables correlated with the right-hand-side variables but not systematically correlated with the residual. Once one has such *instruments*, the first-stage regression is a regression of the right-hand-side variable, $SI$, on the instruments. The second-stage regression is then a regression of the left-hand-side variable, $\ln(Y/L)$, on the fitted value of $SI$ from the first-stage regression, $\hat{SI}$. That is, think of rewriting (4.17) as

$$\begin{aligned}\ln\frac{Y_i}{L_i}&=a+b\hat{SI}_l+b(SI_i-\hat{SI}_l)+e_i\\&\equiv a+b\hat{SI}_l+u_i,\end{aligned}\tag{4.18}$$

and then estimating the equation by OLS. $u$ consists of two terms, $e$ and $b(SI-\hat{SI})$. By assumption, the instruments used to construct $\hat{SI}$ are not systematically correlated with $e$. And since $\hat{SI}$ is the fitted value from a regression, by construction it is not correlated with the residual from that regression, $SI-\hat{SI}$. Thus regressing $\ln(Y/L)$ on $\hat{SI}$ yields a valid estimate of $b$.[9]

> **[Note 9]**　The fact that $\hat{SI}$ is based on estimated coefficients causes two complications. First, the uncertainty about the estimated coefficients must be accounted for in finding the standard error in the estimate of $b$; this is done in the usual formulas for the standard errors of instrumental-variables estimates. Second, the fact that the first-stage coefficients are estimated introduces some correlation between $\hat{SI}$ and $e$ in the same direction as the correlation between $SI$ and $e$. This correlation disappears as the sample size becomes large; thus IV is consistent but not unbiased. If the instruments are only moderately correlated with the right-hand-side variable, however, the bias in finite samples can be large. See, for example, Stock and Yogo (2005).

　Thus, the key to addressing the second problem—how to estimate (4.17)—is to find valid instruments. Before discussing that issue, let us return to the first problem—how to measure social infrastructure. It is clear that any measure of social infrastructure will be imperfect. Let $SI^*$ denote “true” social infrastructure, and let $\widetilde{SI}$ denote measured social infrastructure. The underlying relationship of interest is that between true social infrastructure and income:

$$\ln\left(\frac{Y_i}{L_i}\right)=a+bSI_i^*+e_i.\tag{4.19}$$

True social infrastructure equals measured social infrastructure plus the difference between true and measured social infrastructure: $SI_i^*=\widetilde{SI}_i+(SI_i^*-\widetilde{SI}_i)$. This allows us to rewrite (4.19) in terms of observables and other factors:

$$\begin{aligned}\ln\frac{Y_i}{L_i}&=a+b\widetilde{SI}_i+b(SI_i^*-\widetilde{SI}_i)+e_i\\&\equiv a+b\widetilde{SI}_i+v_i.\end{aligned}\tag{4.20}$$

To consider what happens if we estimate (4.20) by OLS, consider the case of *classical measurement error*: $\widetilde{SI}_i=SI_i^*+w_i$, where $w$ is uncorrelated with $SI^*$. In this case, the right-hand-side variable in the regression is $SI^*+w$, and one component of the composite residual, $v$, is $-bw$. Thus if $b$ is positive, the measurement error causes negative correlation between the right-hand-side variable and the residual. Thus again there is omitted-variable bias, but now it biases the estimate of $b$ down rather than up.

　Since measurement error leads to omitted-variable bias, the solution is again instrumental variables. That is, to obtain valid estimates of the impact of social infrastructure on income, we need to find variables that are not systematically correlated both with the measurement error in social infrastructure (the $b(SI^*-\hat{SI})$ component of the composite residual in [4.20], $v$) and with forces other than social infrastructure that affect income (the $e$ component).

### Implementation and Results

One of the most serious attempts to use a regression approach to examine social infrastructure's effect on income is Hall and Jones's. As their measure of social infrastructure, $\widetilde{SI}$, Hall and Jones use an index based on two variables. First, companies interested in doing business in foreign countries often want to know about the quality of countries' institutions. As a result, there are consulting firms that construct measures of institutional quality based on a mix of objective data and subjective assessments. Following earlier work by Knack and Keefer (1995) and Mauro (1995), Hall and Jones use one such measure, an index of “government anti-diversion policies” based on assessments by the company Political Risk Services. The second variable that enters Hall and Jones's measure is an index of openness or market-orientation constructed by Sachs and Warner (1995).

　In selecting instruments, Hall and Jones argue that the main channel through which Western European, and especially British, influence affected incomes in the rest of the world was social infrastructure. They therefore propose four instruments: the fraction of a country's population who are native speakers of English; the fraction who are native speakers of a major European language (English, French, German, Portuguese, or Spanish); the country's distance from the equator; and a measure of geographic influences on openness to trade constructed by Frankel and D. Romer (1999).

　Unfortunately, as Hall and Jones recognize, the case for the validity of these instruments is far from compelling. For example, distance from the equator is correlated with climate, which may directly affect income. Geographic proximity to other countries may affect income through channels other than social infrastructure. And Western European influence may operate through channels other than social infrastructure, such as culture.

　Nonetheless, it is interesting to examine Hall and Jones's results, which are generally representative of the findings of regression-based efforts to estimate the role of social infrastructure in cross-country income differences. There are three main findings. First, the estimated impact of social infrastructure on income is quantitatively large and highly statistically significant. Second, variations in social infrastructure appear to account for a large fraction of cross-country income differences.[10] And third, the IV estimates are substantially larger than the OLS estimates. This could arise because measurement error in social infrastructure is a larger problem with the OLS regression than correlation between omitted influences on growth and true social infrastructure. Or, more troublingly, it could occur because the instruments are positively correlated with omitted influences on growth, so that the IV estimates are biased upward.

> **[Note 10]**　When there is important measurement error in the right-hand-side variable, interpreting the magnitudes of the coefficient estimate and estimating the fraction of the variation in the left-hand-side variable that is due to variation in the true right-hand-side variable are not straightforward. Hall and Jones provide a careful discussion of these issues.

### Natural Experiments

In light of the limitations of the regression-based tests, Olson (1996) argues for a different approach.[11] Specifically, he argues that the experiences of divided countries provide powerful evidence concerning the importance of social infrastructure. For most of the post-World War II period, both Germany and Korea were divided into two countries. Similarly, Hong Kong and Taiwan were separated from China. Many variables that might affect income, such as climate, natural resources, initial levels of physical and human capital, and cultural attitudes toward work, thrift, and entrepreneurship, were similar in the different parts of these divided areas. Their social infrastructures, however, were very different: East Germany, North Korea, and (for several decades) China were communist, while West Germany, South Korea, Hong Kong, and Taiwan had relatively free-market economies.

> **[Note 11]**　See also the historical evidence in Baumol (1990) and DeLong and Shleifer (1993).

　In effect, these cases provide *natural experiments* for determining the effects of social infrastructure. If economies were laboratories, economists could take relatively homogeneous countries and divide them in half; they could then randomly assign one type of social infrastructure to one half and another type to the other, and examine the halves' subsequent economic performances. Since the social infrastructures would be assigned randomly, the possibility that there were other factors causing both the differences in social infrastructure and the differences in economic performance could be ruled out. And since the countries would be fairly homogeneous before their divisions, the possibility that the different halves would have large differences on dimensions other than social infrastructure simply by chance would be minimal.

　Unfortunately for economic science (though fortunately for other reasons), economies are not laboratories. The closest we can come to a laboratory experiment is when historical developments happen to bring about situations similar to those of an experiment. The cases of the divided regions fit this description almost perfectly. The regions that were divided (particularly Germany and Korea) were fairly homogeneous initially, and the enormous differences in social infrastructure between the different parts were the result of minor details of geography.

　The results of these natural experiments are clear-cut: social infrastructure matters. In every case, the market-oriented regimes were dramatically more successful economically than the communist ones. When China began its move away from communism around 1980, Hong Kong had achieved a level of income per person between 15 and 20 times larger than China, and Taiwan had achieved a level between 5 and 10 times larger. When Germany was reunited in 1990, income per person was about $2^{\frac{1}{2}}$ times larger in the West than in the East. And although we have no reliable data on output in North Korea, the available evidence suggests that the income gap between South and North Korea is even larger than the others. Thus in the cases of these very large cross-country income differences, differences in social infrastructure appear to have been crucial. More importantly, the evidence provided by these historical accidents strongly suggests that social infrastructure has a large effect on income.

　Although the natural-experiment and regression approaches appear very different, the natural-experiment approach can in fact be thought of as a type of instrumental-variables estimation. Consider an instrument that equals plus one for the capitalist halves of divided countries, minus one for the communist halves, and zero for all other countries.[12] Running an IV regression of income on measured social infrastructure using this instrument uses only the information from the differences in social infrastructure and income in the divided countries, and so is equivalent to focusing on the natural experiment. Thus one can think of a natural experiment as an instrumental-variables approach using an instrument that captures only a very small, but carefully chosen, portion of the variation in the right-hand-side variable. And at least in this case, this approach appears to provide more compelling evidence than approaches that try to use much larger amounts of the variation in the right-hand-side variable.

> **[Note 12]**　For simplicity, this discussion neglects the fact that China is paired with both Hong Kong and Taiwan in Olson's natural experiment.

## 4.5　Beyond Social Infrastructure

Social infrastructure is an extremely broad concept, encompassing aspects of economies ranging from the choice between capitalism and communism to the details of the tax code. This breadth is unsatisfying both scientifically and normatively. Scientifically, it makes the hypothesis that social infrastructure is important to cross-country income differences very hard to test. For example, persuasive evidence that one specific component of social infrastructure had no impact on income would leave many other components that could be important. Normatively, it means that the hypothesis that social infrastructure is crucial to income does not have clear implications about what specific institutions or policies policymakers should focus on in their efforts to raise incomes in poor countries.

　Thus, we would like to move beyond the general statement that social infrastructure is important. This section discusses three ways that current research is trying to do this.

### Looking within Social Infrastructure

One way to move beyond the view that social infrastructure is important is to be more specific about what features of it matter. Ideally, we could identify a specific subset of institutions and policies that are critical to cross-country income differences, or provide a list of different elements of social infrastructure with weights attached to each one.

　Our current knowledge does not come close to this ideal. Rather, research is actively considering a range of features of social infrastructure. For example, Glaeser, La Porta, Lopez-de-Silanes, and Shleifer (2004) and, especially, Jones and Olken (2005) ask whether “policies”—defined as features of social infrastructure that can be changed by a country's leaders, with no change in the institutions that determine how leaders are chosen or how they exercise their power—are important to growth. Another line of work examines whether institutional constraints on executive power are important to economic performance. North (1981) argues that they are critical, while Glaeser, La Porta, Lopez-de-Silanes, and Shleifer argue that they are of little importance.

　Many other papers (and many informal arguments) single out specific features of social infrastructure and argue that they are particularly important. Examples include the security of property rights, political stability, market orientation, and lack of corruption. Unfortunately, obtaining persuasive evidence about the effects of a specific aspect of social infrastructure is very hard. Countries that perform well on one measure of social infrastructure tend to do well on others. Thus a cross-country regression of income on a specific feature of social infrastructure is subject to potentially severe omitted-variable bias: the right-hand-side variable is likely to be correlated not just with determinants of income other than social infrastructure, but also with other elements of social infrastructure. And because social infrastructure is multifaceted and hard to measure, we cannot simply control for those other elements.

　In the absence of a way to comprehensively analyze the effects of each component of social infrastructure, researchers search for tools that provide insights into the roles of particular components. The work of Jones and Olken on policies is an excellent example of this approach. Their strategy is to look at what happens to growth in the wake of essentially random deaths of leaders from accident or disease. One would expect such deaths to result in changes in policies, but generally not in institutions. Thus asking whether growth rates change unusually (in either direction) provides a test of whether policies are important. Jones and Olken find strong evidence of such changes. Thus their strategy allows them to learn about whether a subset of social infrastructure is important. It does not, however, allow them to address more precise questions, such as the relative importances of policies and deep institutions to income differences or what specific policies are important.

### The Determinants of Social Infrastructure

The second way that current research is attempting to look more deeply into social infrastructure is by examining its determinants. Unfortunately, there has been relatively little work on this issue. Our knowledge consists of little more than speculation and scraps of evidence.

　One set of speculations focuses on incentives, particularly those of individuals with power under the existing system. The clearest example of the importance of incentives to social infrastructure is provided by absolute dictators. An absolute dictator can expropriate any wealth that individuals accumulate; but the knowledge that dictators can do this discourages individuals from accumulating wealth in the first place. Thus for the dictator to encourage saving and entrepreneurship, he or she may need to give up some power. Doing so might make it possible to make everyone, including the dictator, much better off. But in practice, it is difficult for a dictator to do this in a way that does not involve some risk of losing power (and perhaps much more) entirely. Further, the dictator is likely to have little difficulty in amassing large amounts of wealth even in a poor economy. Thus he or she is unlikely to accept even a small chance of being overthrown in return for a large increase in expected wealth. The result may be that an absolute dictator prefers a social infrastructure that leads to low average income (DeLong and Shleifer, 1993; North, 1981; Jones and Vollrath, 2013, Chapter 7).

　Similar considerations may be relevant for others who benefit from an existing system, such as bribe-taking government officials and workers earning above-market wages in industries where production occurs using labor-intensive, inefficient technologies. If the existing system is highly inefficient, it should be possible to compensate these individuals generously for agreeing to move to a more efficient system. But again, in practice we rarely observe such arrangements, and as a result these individuals have a large stake in the continuation of the existing system.[13]

> **[Note 13]**　See Shleifer and Vishny (1993) and Parente and Prescott (1999). Acemoglu and Robinson (2000, 2006) argue that it is individuals who benefit economically under the current system and would lose politically if there were reform (and who therefore ex post cannot protect any compensation they had been given to accept the reform) who prevent moves to more efficient systems.

　A second set of speculations focuses on factors that fall under the heading of culture. Societies have fairly persistent characteristics arising from religion, family structure, and so on that can have important effects on social infrastructure. For example, different religions suggest different views about the relative importance of tradition, authority, and individual initiative. The implicit or explicit messages of the prevailing religion about these factors may influence individuals' views, and may in turn affect society's choice of social infrastructure. To give another example, there seems to be considerable variation across countries in norms of civic responsibility and in the extent to which people generally view one another as trustworthy (Knack and Keefer, 1997; La Porta, Lopez-de-Silanes, Shleifer, and Vishny, 1997). Again, these difference are likely to affect social infrastructure. As a final example, countries differ greatly in their ethnic diversity, and countries with greater ethnic diversity appear to have less favorable social infrastructure (Easterly and Levine, 1997; Alesina, Devleeschauwer, Easterly, Kurlat, and Wacziarg, 2003).

　A third set of ideas focuses on geography. For example, recall that in their analysis of social infrastructure and income, Hall and Jones's instruments include geographic variables. Their argument is that geography has been an important determinant of exposure to Western European ideas and institutions, and hence of social infrastructure. We will return to this issue shortly, when we discuss the large income differences between temperate and tropical countries.

　A final set of speculations focuses on individuals' beliefs about what types of policies and institutions are best for economic development. For example, Sachs and Warner (1995) emphasize that in the early postwar period, the relative merits of state planning and markets were not at all clear. The major market economies had just been through the Great Depression, while the Soviet Union had gone from a backward economy to one of the world's leading industrial countries in just a few decades. Reasonable people disagreed about the merits of alternative forms of social infrastructure. As a result, one important source of differences in social infrastructure was differences in leaders' judgments.

　The combination of beliefs and incentives in the determination of social infrastructure creates the possibility of “vicious circles” in social infrastructure. A country may initially adopt a relatively centralized, interventionist system because its leaders sincerely believe that this system is best for the majority of the population. But the adoption of such a system creates groups with interests in its continuation. Thus even as the evidence accumulates that other types of social infrastructure are preferable, the system is very difficult to change. This may capture important elements of the determination of social infrastructure in many sub-Saharan African countries after they became independent (Krueger, 1993).

### Other Sources of Cross-Country Income Differences

The third way that current research is trying to go beyond the general hypothesis that social infrastructure is important to income differences is by investigating other potential sources of those differences. To the extent that this work is just trying to identify additional determinants, it complements the social-infrastructure view. But to the extent that it argues that those other determinants are in fact crucial, it challenges the social-infrastructure view.

　Like work on the determinants of social infrastructure, work on other sources of income differences is at an early and speculative stage. There is another important parallel between the two lines of work: they emphasize many of the same possibilities. In particular, both culture and geography have the potential to affect income not just via social infrastructure, but directly.

　In the case of culture, it seems clear that views and norms about such matters as thrift, education, trust, and the merits of material success could directly affect economic performance. Clark (1987) and Landes (1998) argue that these direct effects are important, but the evidence on this issue is very limited.

　In the case of geography, one line of work argues that the lower incomes of tropical countries are largely the direct result of their geographies. We will discuss this work below. Another line of work focuses on geographic determinants of economic interactions: geographic barriers can reduce incomes not just by decreasing exposure to beneficial institutions and policies, but also by decreasing trade and specialization and reducing exposure to new ideas (see, for example, Nunn and Puga, 2012).

　A very different alternative to social infrastructure stresses externalities from capital. In this view, human and physical capital earn less than their marginal products. High-skill workers create innovations, which benefit all workers, and increase other workers' human capital in ways for which they are not compensated. The accumulation of physical capital causes workers to acquire human capital and promotes the development of new techniques of production; again, the owners of the capital are not fully compensated for these contributions. We encountered such possibilities in the learning-by-doing model of Section 3.4. If such externalities are important—and if they are to an important extent localized, so that they have the potential to contribute to cross-country income differences—Klenow and Rodríguez-Clare's and Hall and Jones's accounting exercises are largely uninformative: when capital has positive externalities, a decomposition that uses its private returns to measure its marginal product understates its importance.

　This view implies that focusing on social infrastructure in general is misplaced, and that the key determinants of income differences are whatever forces give rise to differences in capital accumulation. This would mean that only aspects of social infrastructure that affect capital accumulation are important, and that factors other than social infrastructure that affect capital accumulation, such as cultural attitudes toward thrift and education, are important as well.

　Although externalities from capital attracted considerable attention in early work on new growth theory, several types of evidence suggest that they are not crucial to cross-country income differences. First, the hypothesis of large positive externalities from physical capital predicts that an increase in the saving rate raises income by even more than conventional growth-accounting calculations imply. Thus the absence of a noticeable correlation between the saving rate and income is consistent with this view only if there are negative influences on income that are correlated with the saving rate.

　Second, there is no compelling microeconomic evidence of localized externalities from capital large enough to account for the enormous income differences we observe. Third, highly statist economies have often been very successful at the accumulation of physical and human capital, and at achieving higher capital-output ratios than their market-oriented counterparts. But these countries' economic performance has been generally dismal.

　Finally, Bils and Klenow (2000) observe that we can use the simple fact that there is not technological regress to place an upper bound on the externalities from human capital. In the United States and other industrialized countries, the average education of the labor force has been rising at an average rate of about 0.1 years each year. An additional year of education typically raises an individual's earnings by about 10 percent. If the social return to education were double this, increases in education would be raising average output per worker by about 2 percent per year (see equation [4.15], for example). But this would account for essentially all growth of output per worker. Since technology cannot be regressing, we can conclude that the social return to education cannot be greater than this. And if we are confident that technology is improving, we can conclude that the social return to education is less than this.

　For these reasons, recent work on cross-country income differences for the most part does not emphasize externalities from capital.

### Empirical Application: Geography, Colonialism, and Economic Development

A striking fact about cross-country income differences is that average incomes are much lower closer to the equator. Figure 4.1, from Bloom and Sachs (1998), shows this pattern dramatically. Average incomes in countries within 20 degrees of the equator, for example, are less than a sixth of those in countries at more than 40 degrees of latitude.

![FIGURE 4.1](../images/chapter04/fig4-1.png)

*FIGURE 4.1　Geography and income (from Bloom and Sachs, 1998; used with permission)*

　As we have discussed, one possible reason for this pattern is that the tropics have characteristics that directly reduce income. This idea has a long history, and has been advocated more recently by Diamond (1997), Bloom and Sachs (1998), and others. These authors identify numerous geographic disadvantages of the tropics. Some, such as environments more conducive to disease and climates less favorable to agriculture, are direct consequences of tropical locations. Others, such as the fact that relatively little of the world's land is in the tropics (which reduces opportunities for trade and incentives for innovations that benefit the tropics), are not inherently tied to tropical locations, but are nonetheless geographic disadvantages.

　The hypothesis that the tropics' poverty is a direct consequence of geography has a serious problem, however: social infrastructure is dramatically worse in the tropics. The measures of social infrastructure employed by Sachs and Warner (1995), Mauro (1995), and Knack and Keefer (1995) all show much lower levels of social infrastructure in the tropics. The countries' poor social infrastructure is almost surely not a consequence of their poverty. For example, social infrastructure in much of Europe a century ago was much more favorable than social infrastructure in most of Africa today.

　Examining why tropical countries are poor therefore has the potential to shed light on two of the three issues that are the focus of this section. The first is the determinants of social infrastructure: what is it about tropical countries that causes them to have poor social infrastructure? The second is the determinants of income other than social infrastructure: does geography have important direct effects on income, or does its impact operate largely through social infrastructure?

　With regard to the first question, Acemoglu, Johnson, and Robinson (2001, 2002) and Engerman and Sokoloff (2002) argue that what links geography and poor social infrastructure is colonialism. In their view, differences between tropical and temperate areas at the time of colonization (which were largely the result of geography) caused the Europeans to colonize them differently. These different strategies of colonization affected subsequent institutional development, and so are a crucial source of differences in social infrastructure today.

　The specific determinants of colonization strategy that these papers focus on differ. In their 2001 paper, Acemoglu, Johnson, and Robinson emphasize the disease environment. They argue that Europeans faced extremely high mortality risks in tropical areas, particularly from malaria and yellow fever, and that their death rates in temperate regions were similar to (and in some cases less than) those in Europe. They then argue that in the high-disease environments, European colonizers established “extractive states”—authoritarian institutions designed to exploit the areas' population and resources with little settlement, and with minimal property rights or incentives to invest for the vast majority of the population. In the low-disease environments, they established “settler colonies” with institutions broadly similar to those in Europe.

　In their 2002 paper, Acemoglu, Johnson, and Robinson focus on the existing level of development in the colonized areas. In regions that were more densely populated and had more developed institutions, establishing extractive states was more attractive (because there was a larger population to exploit and an existing institutional structure that could be used in that effort) and establishing settler colonies more difficult. The result, Acemoglu, Johnson, and Robinson argue, was a “great reversal”: among the areas that were colonized, those that were the most developed on the eve of colonization are the least developed today.

　Engerman and Sokoloff argue that another geographic characteristic had a large effect on colonization strategies: conduciveness to slavery. A majority of the people who came to the Americas between 1500 and 1800 came as slaves, and the extent of slavery varied greatly across different regions. Engerman and Sokoloff argue that geography was key: although all the colonizing powers accepted slavery, slavery flourished mainly in areas suitable to crops that could be grown effectively on large plantations with heavy use of manual labor. These initial differences in colonization strategy, Engerman and Sokoloff argue, had long-lasting effects on the areas' political and institutional development.

　Acemoglu, Johnson, and Robinson and Engerman and Sokoloff present compelling evidence that there were large differences in colonization strategies. And these differences are almost surely an important source of differences in social infrastructure today. However, both the reasons for the differences in colonization strategies and the channels through which the different strategies led to differences in institutions are not clear.

　With regard to the reasons for the differences in colonization strategies, researchers have made little progress in determining the relative importance of the different reasons the three papers propose for the differences. Moreover, the evidence in Acemoglu, Johnson, and Robinson's 2001 paper is the subject of considerable debate. Albouy (2012) reexamines the data on settler mortality and finds that in many cases the best available data suggest that mortality was lower in the tropics and higher in temperate regions than in the figures used by Acemoglu, Johnson, and Robinson. He finds that as a result, the statistical relationship between modern social infrastructure and settler mortality is much weaker than found by Acemoglu, Johnson, and Robinson.[14]

> **[Note 14]**　See Acemoglu, Johnson, and Robinson (2012) for their response to Albouy's analysis.

　With regard to the channels through which the differences in colonization strategies affected institutional development, Acemoglu, Johnson, and Robinson stress the distinction between extractive states and settler colonies and the resulting effects on the strength of property rights. Engerman and Sokoloff, in contrast, stress the impact of colonization strategies on political and economic inequality, and the resulting effects on the development of democracy, public schooling, and other institutions. Another possibility is that there was greater penetration of European ideas, and hence European institutions, in regions more heavily settled by Europeans.

　Now turn to the second issue that the poverty of tropical countries may be able to shed light on—whether geography has important direct effects on income. Here Acemoglu, Johnson, and Robinson take a strong view (particularly in their 2001 paper). They argue that it is *only* through their past impact on institutional development that the geographic factors have important effects on income today. For example, yellow fever, which they argue had important effects on colonization strategies and subsequent institutional development, has been largely eradicated throughout the world. Thus it cannot be a direct source of income differences today.

　Unfortunately, however, the evidence on this issue is inconclusive. Consider the negative correlation between the prevalence of yellow fever a century or two ago and income today. Clearly, this cannot reflect any effects of current risk of yellow fever, since that risk is minimal everywhere. But it does not follow that it reflects long-lasting effects (through institutions or other channels) of past risk of yellow fever. It could equally well reflect the effects of other variables that are correlated with past risk of yellow fever and that directly affect income today, such as risk of other tropical diseases, climates poorly suited to agriculture, and so on. Thus the issue of whether the direct effects of geography are important remains unsettled.[15]

> **[Note 15]**　Other papers that address the issue of geography versus institutions include Easterly and Levine (2003); Sachs (2003); Rodrik, Subramanian, and Trebbi (2004); and Glaeser, La Porta, Lopez-de-Silanes, and Shleifer (2004).

### Conclusion: “Five Papers in Fifteen Minutes”

The state of our understanding of the enormous differences in standards of living across the world is mixed. On the one hand, we are far from having a clear quantitative understanding of the ultimate determinants of those differences. And we are even farther from being able to quantitatively assess the contributions that different policies would make to the incomes of poor countries. On the other hand, our knowledge is advancing rapidly. Our understanding of the proximate determinants of income has been revolutionized over the past 20 years and is continuing to advance impressively. And work on deeper determinants is a cauldron of new ideas and new evidence.

　When I teach this material to my students, to illustrate the ferment and excitement of current research, I conclude with a short section I call “Five Papers in Fifteen Minutes.” The idea is that there is so much current work that is of high quality and potentially important that it is not possible to do more than give a flavor of it. Some of the papers are accounting-based, some are statistical, some are almost entirely about measurement, and some have large doses of theory. What unites them is that they all provide important insights into cross-country income differences and the low incomes of poor countries. The current list is Schmitz (2005); Hsieh and Klenow (2009); Putterman and Weil (2010); Henderson, Storeygard, and Weil (2010); Albouy (2012); Lagakos (2016); Schoellman (2016); and Hendricks and Schoellman (2017).[16]

> **[Note 16]**　The careful reader will notice that there are more than five papers on this list. This reflects the fact that so much important research is being done that it is hard to limit the list to five. The even more careful reader will notice that one of the papers is about changes in productivity in a specific industry in the United States and Canada. This reflects the fact that one can obtain insights into the sources of low incomes in many ways.

## 4.6　Differences in Growth Rates

Our discussion so far has focused on differences in countries' average levels of income per person. But recall from Section 1.1 that relative incomes are not fixed; they often change by large amounts, sometimes in just a few decades. It is therefore natural to ask what insights our discussion of differences in income levels provides about differences in income growth.

### Convergence to Balanced Growth Paths

We begin with the case where the underlying determinants of long-run relative income per person across countries are constant over time. That is, we begin by ignoring changes in relative saving rates, years of education, and long-run determinants of output for a given set of inputs.

　Countries' incomes do not jump immediately to their long-run paths. For example, if part of a country's capital stock is destroyed in a war, capital returns to its long-run path only gradually. During the return, capital per worker is growing more rapidly than normal, and so output per worker is growing more rapidly than normal. More generally, one source of differences in growth rates across countries is differences in the countries' initial positions relative to their long-run paths. Countries that begin below their long-run paths grow more rapidly than countries that begin above.

　To see this more formally, assume for simplicity that differences in output per worker across countries stem only from differences in physical capital per worker. That is, human capital per worker and output for given inputs are the same in all countries. Assume that output is determined by a standard production function, $Y_i(t)=F(K_i(t),A(t)L_i(t))$, with constant returns. Because of the constant-returns assumption, we can write output per worker in country $i$ as

$$\frac{Y_i(t)}{L_i(t)}=A(t)f(k_i(t)).\tag{4.21}$$

(As in our earlier models, $k\equiv K/(AL)$ and $f(k)\equiv F(k,1)$.) By assumption, the path of $A$ is the same in all countries. Thus (4.21) implies that differences in growth come only from differences in the behavior of $k$.

　In the Solow and Ramsey models, each economy has a balanced-growth-path value of $k$, and the rate of change of $k$ is approximately proportional to its departure from its balanced-growth-path value (see Sections 1.5 and 2.6). If we assume that the same is true here, we have

$$\dot{k}_i(t)=\lambda[k_i^*-k_i(t)],\tag{4.22}$$

where $k_i^*$ is the balanced-growth-path value of $k$ in country $i$ and $\lambda>0$ is the rate of convergence. Equation (4.22) implies that when a country is farther below its balanced growth path, its capital per unit of effective labor rises more rapidly, and so its growth in income per worker is greater.

　There are two possibilities concerning the values of $k_i^*$. The first is that they are the same in all countries. In this case, all countries have the same income per worker on their balanced growth paths. Differences in average income stem only from differences in where countries stand relative to the common balanced growth path. Thus in this case, the model predicts that the lower a country's income per person, the faster its growth. This is known as *unconditional convergence*.

　Unconditional convergence provides a reasonably good description of differences in growth among the industrialized countries in the postwar period. Long-run fundamentals—saving rates, levels of education, and incentives for production rather than diversion—are broadly similar in these countries. Yet, because World War II affected the countries very differently, they had very different average incomes at the beginning of the postwar period. For example, average incomes in Japan and Germany were far below those in the United States and Canada. Thus the bulk of the variation in initial income came from differences in where countries stood relative to their long-run paths rather than from differences in those paths. As a result, the industrialized countries that were the poorest at the start of the postwar period grew the fastest over the next several decades (Dowrick and Nguyen, 1989; Mankiw, D. Romer, and Weil, 1992).

　The other possibility is that the $k_i^*$'s vary across countries. In this case, there is a persistent component of cross-country income differences. Countries that are poor because their saving rates are low, for example, will have no tendency to grow faster than other countries. But differences that stem from countries being at different points relative to their balanced growth paths gradually disappear as the countries converge to those balanced growth paths. That is, the model predicts *conditional convergence:* countries that are poorer after controlling for the determinants of income on the balanced growth path grow faster (Barro and Sala-i-Martin, 1991, 1992; Mankiw, Romer, and Weil, 1992).

　These ideas extend to situations where initial income differences do not arise just from differences in physical capital. With human capital, as with physical capital, capital per worker does not move immediately to its long-run level. For example, if the young spend more years in school than previous generations, average human capital per worker rises gradually as new workers enter the labor force and old workers leave. Similarly, workers and capital cannot switch immediately and costlessly between rent-seeking and productive activities. Thus the allocation of resources between these activities does not jump immediately to its long-run level. Again, countries that begin with incomes below their long-run paths experience periods of temporarily high growth as they move to their long-run paths.

### Changes in Fundamentals

So far we have assumed that the underlying determinants of countries' relative long-run levels of income per worker are fixed. The fact that those underlying determinants can change creates another source of differences in growth among countries.

　To see this, begin again with the case where incomes per worker differ only because of differences in physical capital per worker. As before, assume that economies have balanced growth paths they would converge to in the absence of shocks. Recall equation (4.22): $\dot{k}_i(t)=\lambda[k_i^*-k_i(t)]$. We want to consider growth over some interval of time where $k_i^*$ need not be constant. To see the issues involved, it is easiest to assume that time is discrete and to consider growth over just two periods. Assume that the change in $k_i$ from period $t$ to period $t+1$, denoted, $\Delta k_{it+1}$, depends on the period-$t$ values of $k_i^*$ and $k_i$. The equation analogous to (4.22) is thus

$$\Delta k_{it+1}=\lambda(k_{it}^*-k_{it}),\tag{4.23}$$

with $\lambda$ assumed to be between 0 and 1. The change in $k_i$ from $t$ to $t+2$ is therefore

$$\Delta k_{it+1}+\Delta k_{it+2}=\lambda(k_{it}^*-k_{it})+\lambda(k_{it+1}^*-k_{it+1}).\tag{4.24}$$

To interpret this expression, rewrite $k_{it+1}^*$ as $k_{it}^*+\Delta k_{it+1}^*$ and $k_{it+1}$ as $k_{it}+\Delta k_{it+1}$. Thus (4.24) becomes

$$\begin{aligned}\Delta k_{it+1}+\Delta k_{it+2}&=\lambda(k_{it}^*-k_{it})+\lambda(k_{it}^*+\Delta k_{it+1}^*-k_{it}-\Delta k_{it+1})\\&=\lambda(k_{it}^*-k_{it})+\lambda[k_{it}^*+\Delta k_{it+1}^*-k_{it}-\lambda(k_{it}^*-k_{it})]\\&=[\lambda+\lambda(1-\lambda)](k_{it}^*-k_{it})+\lambda\Delta k_{it+1}^*,\end{aligned}\tag{4.25}$$

where the second line uses (4.23) to substitute for $\Delta k_{it+1}$.

　It is also useful to consider the continuous-time case. One can show that if $k_i^*$ does not change discretely, then (4.22) implies that the change in $k$ over some interval, say from 0 to $T$, is

$$\begin{aligned}k_i(T)-k_i(0)&=(1-e^{-\lambda T})[k_i^*(0)-k_i(0)]\\&\quad+\int_{\tau=0}^{T}(1-e^{-\lambda(T-\tau)})\dot{k}_i^*(\tau)\,d\tau\end{aligned}\tag{4.26}$$

　Expressions (4.25) and (4.26) show that we can decompose that change in $k$ over an interval into two terms. The first depends on the country's initial position relative to its balanced growth path. This is the conditional-convergence effect we discussed above. The second term depends on changes in the balanced growth path during the interval. A rise in the balanced-growth-path value of $k$, for example, raises growth. Further, as the expression for the continuous-time case shows (and as one would expect), such a rise has a larger effect if it occurs earlier in the interval.

　For simplicity, we have focused on physical capital. But analogous results apply to human capital and efficiency: growth depends on countries' starting points relative to their balanced growth paths and on changes in their balanced growth paths.

　This analysis shows that the issue of convergence is more complicated than our earlier discussion suggests. Overall convergence depends not only on the distribution of countries' initial positions relative to their long-run paths and on the dispersion of those long-run paths, but also on the distribution of changes in the underlying determinants of countries' long-run paths. For example, there can be overall convergence as a result of convergence of fundamentals.

　It is tempting to infer from this that there are strong forces promoting convergence. A country's average income can be far below the world average either because it is far below its long-run path or because its long-run path has unusually low income. In the first case, the country is likely to grow rapidly as it converges to its long-run path. In the second case, the country can grow rapidly by improving its fundamentals. For example, it can adopt policies and institutions that have proved successful in wealthier countries.

　Unfortunately, the evidence does not support this conclusion. Over most of the postwar period, poorer countries have shown no tendency to grow faster than rich ones. This appears to reflect two factors. First, little of the initial gap between poor and rich countries was due to poor countries being below their long-run paths and rich countries being above. In fact, there is some evidence that it was rich countries that tended to begin farther below their long-run paths (Cho and Graham, 1996). This could reflect the fact that World War II disproportionately affected those countries. Second, although there are many cases where fundamentals improved in poor countries, there are also many cases where they worsened.

　Further, recall from Section 1.1 that if we look over the past several centuries, the overall pattern has been one of strong divergence. Countries that were slightly industrialized in 1800—mainly the countries of Western Europe plus the United States and Canada—are now overwhelmingly richer than the poorer countries of the world. What appears to have happened is that these countries improved their fundamentals dramatically while many poor countries did not.

### Growth Miracles and Disasters

This analysis provides us with a framework for understanding the most extreme cases of changes in countries' relative incomes: growth miracles and disasters. A period of very rapid or very slow growth relative to the rest of the world can occur as a result of either a shock that pushes an economy very far from its long-run path or a large change in fundamentals. Shocks large enough to move an economy very far from its long-run path are rare, however. The best example might be the impact of World War II on West Germany. On the eve of the war, average income per person in the region that became West Germany was about three-quarters of that of the United States. In 1946, after the end of the war, it was about one-quarter the level in the United States. West German output grew rapidly over the next two decades as the country returned toward its long-run trajectory: in the 20 years after 1946, growth of income per person in West Germany averaged more than 7 percent per year. As a result, its average income in 1966 was again about three-quarters of that of the United States.[17]

> **[Note 17]**　East Germany, in contrast, suffered an unfavorable change in fundamentals in the form of the imposition of communism. Thus its recovery was much weaker.

　Such large disturbances are rare, however. As a result, growth miracles and disasters are usually the result of large changes in fundamentals. Further, since social infrastructure is central to fundamentals, most growth miracles and disasters are the result of large, rapid changes in social infrastructure.

　Not surprisingly, growth miracles and disasters appear to be more common under strong dictators; large, rapid changes in institutions are difficult in democracies. More surprisingly, there is not a clear correlation between the dictators' motives and the nature of the changes in social infrastructure. Large favorable shifts in social infrastructure can occur under dictators who are far from benevolent (to put it mildly), and large unfavorable shifts can occur under dictators whose main objective is to improve the well-being of the average citizen of their countries. Some apparent examples of major shifts toward favorable social infrastructure, followed by periods of miraculous growth, are Singapore and South Korea around 1960, Chile in the early 1970s, and China around 1980. Some examples of the opposite pattern include Argentina after World War II, many newly independent African countries in the early 1960s, China's “cultural revolution” of the mid-1960s, and Uganda in the early 1970s.

　It is possible that the evidence about what types of social infrastructure are most conducive to high levels of average income is becoming increasingly clear, and that as a result many of the world's poorer countries are beginning, or are about to begin, growth miracles. Unfortunately, it is too soon to know whether this optimistic view is correct.

## Problems

**4.1. The golden-rule level of education.** Consider the model of Section 4.1 with the assumption that $G(E)$ takes the form $G(E)=e^{\phi E}$.

　(a) Find an expression that characterizes the value of $E$ that maximizes the level of output per person on the balanced growth path. Are there cases where this value equals 0? Are there cases where it equals $T$?

　(b) Assuming an interior solution, describe how, if at all, the golden-rule level of $E$ (that is, the level of $E$ you characterized in part (a)) is affected by each of the following changes:

　　(i) A rise in $T$.

　　(ii) A fall in $n$.

**4.2. Endogenizing the choice of $E$.** (This follows Bils and Klenow, 2000.) Suppose that the wage of a worker with education $E$ at time $t$ is $be^{gt}e^{\phi E}$. Consider a worker born at time 0 who will be in school for the first $E$ years of life and will work for the remaining $T-E$ years. Assume that the interest rate is constant and equal to $\bar{r}$.

　(a) What is the present discounted value of the worker's lifetime earnings as a function of $E$, $T$, $b$, $\bar{r}$, $\phi$, and $g$?

　(b) Find the first-order condition for the value of $E$ that maximizes the expression you found in part (a). Let $E^*$ denote this value of $E$. (Assume an interior solution.)

　(c) Describe how each of the following developments affects $E^*$:

　　(i) A rise in $T$.

　　(ii) A rise in $\bar{r}$.

　　(iii) A rise in $g$.

**4.3.** Suppose output in country $i$ is given by $Y_i=A_iQ_ie^{\phi E_i}L_i$. Here $E_i$ is each worker's years of education, $Q_i$ is the quality of education, and the rest of the notation is standard. Higher output per worker raises the quality of education. Specifically, $Q_i$ is given by $B_i(Y_i/L_i)^{\gamma}$, $0<\gamma<1$, $B_i>0$.

　Our goal is to decompose the difference in log output per worker between two countries, 1 and 2, into the contributions of education and all other forces. We have data on $Y$, $L$, and $E$ in the two countries, and we know the values of the parameters $\phi$ and $\gamma$.

　(a) Explain in what way attributing amount $\phi(E_2-E_1)$ of $\ln(Y_2/L_2)-\ln(Y_1/L_1)$ to education and the remainder to other forces would understate the contribution of education to the difference in log output per worker between the two countries.

　(b) What would be a better measure of the contribution of education to the difference in log output per worker?

**4.4.** Suppose the production function is $Y=K^{\alpha}(e^{\phi E}L)^{1-\alpha}$, $0<\alpha<1$. $E$ is the amount of education workers receive; the rest of the notation is standard. Assume that there is perfect capital mobility. In particular, $K$ always adjusts so that the marginal product of capital equals the world rate of return, $r^*$.

　(a) Find an expression for the marginal product of capital as a function of $K$, $E$, $L$, and the parameters of the production function.

　(b) Use the equation you derived in (a) to find $K$ as a function of $r^*$, $E$, $L$, and the parameters of the production function.

　(c) Use your answer in (b) to find an expression for $d(\ln Y)/dE$, incorporating the effect of $E$ on $Y$ via $K$.

　(d) Explain intuitively how capital mobility affects the impact of the change in $E$ on output.

**4.5.** (This follows Mankiw, D. Romer, and Weil, 1992.) Suppose output is given by $Y(t)=K(t)^{\alpha}H(t)^{\beta}[A(t)L(t)]^{1-\alpha-\beta}$, $\alpha>0$, $\beta>0$, $\alpha+\beta<1$. Here $L$ is the number of workers and $H$ is their total amount of skills. The remainder of the notation is standard. The dynamics of the inputs are $\dot{L}(t)=nL(t)$, $\dot{A}(t)=gA(t)$, $\dot{K}(t)=s_kY(t)-\delta K(t)$, $\dot{H}(t)=s_hY(t)-\delta H(t)$, where $0<s_k<1$, $0<s_h<1$, and $n+g+\delta>0$. $L(0)$, $A(0)$, $K(0)$, and $H(0)$ are given, and are all strictly positive. Finally, define $y(t)\equiv Y(t)/[A(t)L(t)]$, $k(t)\equiv K(t)/[A(t)L(t)]$, and $h(t)\equiv H(t)/[A(t)L(t)]$.

　(a) Derive an expression for $y(t)$ in terms of $k(t)$ and $h(t)$ and the parameters of the model.

　(b) Derive an expression for $\dot{k}(t)$ in terms of $k(t)$ and $h(t)$ and the parameters of the model. In $(k,h)$ space, sketch the set of points where $\dot{k}=0$.

　(c) Derive an expression for $\dot{h}(t)$ in terms of $k(t)$ and $h(t)$ and the parameters of the model. In $(k,h)$ space, sketch the set of points where $\dot{h}=0$.

　(d) Does the economy converge to a balanced growth path? Why or why not? If so, what is the growth rate of output per worker on the balanced growth path? If not, in general terms what is the behavior of output per worker over time?

**4.6.** Consider the model in Problem 4.5.

　(a) What are the balanced-growth-path values of $k$ and $h$ in terms of $s_k$, $s_h$, and the other parameters of the model?

　(b) Suppose $\alpha=\frac{1}{3}$ and $\beta=\frac{1}{2}$. Consider two countries, $A$ and $B$, and suppose that both $s_k$ and $s_h$ are twice as large in Country $A$ as in Country $B$ and that the countries are otherwise identical. What is the ratio of the balanced-growth-path value of income per worker in Country $A$ to its value in Country $B$ implied by the model?

　(c) Consider the same assumptions as in part (b). What is the ratio of the balanced-growth-path value of skills per worker in Country $A$ to its value in Country $B$ implied by the model?

**4.7.** (This follows Jones, 2002.) Consider the model of Section 4.1 with the assumption that $G(E)=e^{\phi E}$. Suppose, however, that $E$, rather than being constant, is increasing steadily: $\dot{E}(t)=m$, where $m>0$. Assume that, despite the steady increase in the amount of education people are getting, the growth rate of the number of workers is constant and equal to $n$, as in the basic model.

　(a) With this change in the model, what is the long-run growth rate of output per worker?

　(b) In the United States over the past century, if we measure $E$ as years of schooling, $\phi\simeq0.1$ and $m\simeq1/15$. Overall growth of output per worker has been about 2 percent per year. In light of your answer to (a), approximately what fraction of this overall growth has been due to increasing education?

　(c) Can $\dot{E}(t)$ continue to equal $m>0$ forever? Explain.

**4.8.** Consider the following model with physical and human capital:

$$\begin{gathered}Y(t)=[(1-a_K)K(t)]^{\alpha}[(1-a_H)H(t)]^{1-\alpha},\quad 0<\alpha<1,\ 0<a_K<1,\ 0<a_H<1,\\ \dot{K}(t)=sY(t)-\delta_KK(t),\\ \dot{H}(t)=B[a_KK(t)]^{\gamma}[a_HH(t)]^{\phi}[A(t)L(t)]^{1-\gamma-\phi}-\delta_HH(t),\quad \gamma>0,\ \phi>0,\ \gamma+\phi<1,\\ \dot{L}(t)=nL(t),\\ \dot{A}(t)=gA(t)\end{gathered}$$

　This model assumes that human capital is produced in its own sector with its own production function. Bodies ($L$) are useful only as something to be educated, not as an input into the production of final goods. Similarly, knowledge ($A$) is useful only as something that can be conveyed to students, not as a direct input to goods production.

　(a) Define $k\equiv K/(AL)$ and $h\equiv H/(AL)$. Derive equations for $\dot{k}$ and $\dot{h}$.

　(b) Find an equation describing the set of combinations of $h$ and $k$ such that $\dot{k}=0$. Sketch in $(h,k)$ space. Do the same for $\dot{h}=0$.

　(c) Does this economy have a balanced growth path? If so, is it unique? Is it stable? What are the growth rates of output per person, physical capital per person, and human capital per person on the balanced growth path?

　(d) Suppose the economy is initially on a balanced growth path, and that there is a permanent increase in $s$. How does this change affect the path of output per person over time?

**4.9. Increasing returns in a model with human capital.** (This follows Lucas, 1988.) Suppose that $Y(t)=K(t)^{\alpha}[(1-a_H)H(t)]^{\beta}$, $\dot{H}(t)=Ba_HH(t)$, and $\dot{K}(t)=sY(t)$. Assume $0<\alpha<1$, $0<\beta<1$, and $\alpha+\beta>1$.[18]

> **[Note 18]**　Lucas's model differs from this formulation by letting $a_H$ and $s$ be endogenous and potentially time-varying, and by assuming that the social and private returns to human capital differ.

　(a) What is the growth rate of $H$?

　(b) Does the economy converge to a balanced growth path? If so, what are the growth rates of $K$ and $Y$ on the balanced growth path?

**4.10.** (A different form of measurement error.) Suppose the true relationship between social infrastructure ($SI$) and log income per person ($y$) is $y_i=a+bSI_i+e_i$. There are two components of social infrastructure, $SI^A$ and $SI^B$ (with $SI_i=SI_i^A+SI_i^B$), and we only have data on one of the components, $SI^A$. Both $SI^A$ and $SI^B$ are uncorrelated with $e$. We are considering running an OLS regression of $y$ on a constant and $SI^A$.

　(a) Derive an expression of the form, $y_i=a+bSI_i^A+$ other terms.

　(b) Use your answer to part (a) to determine whether an OLS regression of $y$ on a constant and $SI^A$ will produce an unbiased estimate of the impact of social infrastructure on income if:

　　(i) $SI^A$ and $SI^B$ are uncorrelated.

　　(ii) $SI^A$ and $SI^B$ are positively correlated.

**4.11.** Briefly explain whether each of the following statements concerning a cross-country regression of income per person on a measure of social infrastructure is true or false:

　(a) “If the regression is estimated by ordinary least squares, it shows the effect of social infrastructure on output per person.”

　(b) “If the regression is estimated by instrumental variables using variables that are not affected by social infrastructure as instruments, it shows the effect of social infrastructure on output per person.”

　(c) “If the regression is estimated by ordinary least squares and has a high $R^2$, this means that there are no important influences on output per person that are omitted from the regression; thus in this case, the coefficient estimate from the regression is likely to be close to the true effect of social infrastructure on output per person.”

**4.12. Convergence regressions.**

　(a) **Convergence.** Let $y_i$ denote log output per worker in country $i$. Suppose all countries have the same balanced-growth-path level of log income per worker, $y^*$. Suppose also that $y_i$ evolves according to $dy_i(t)/dt=-\lambda[y_i(t)-y^*]$.

　　(i) What is $y_i(t)$ as a function of $y_i(0)$, $y^*$, $\lambda$, and $t$?

　　(ii) Suppose that $y_i(t)$ in fact equals the expression you derived in part (i) plus a mean-zero random disturbance that is uncorrelated with $y_i(0)$. Consider a cross-country growth regression of the form $y_i(t)-y_i(0)=\alpha+\beta y_i(0)+\varepsilon_i$. What is the relation between $\beta$, the coefficient on $y_i(0)$ in the regression, and $\lambda$, the speed of convergence? (Hint: For a univariate OLS regression, the coefficient on the right-hand-side variable equals the covariance between the right-hand-side and left-hand-side variables divided by the variance of the right-hand-side variable.) Given this, how could you estimate $\lambda$ from an estimate of $\beta$?

　　(iii) If $\beta$ in part (ii) is negative (so that rich countries on average grow less than poor countries), is $\operatorname{Var}(y_i(t))$ necessarily less than $\operatorname{Var}(y_i(0))$, so that the cross-country variance of income is falling? Explain. If $\beta$ is positive, is $\operatorname{Var}(y_i(t))$ necessarily more than $\operatorname{Var}(y_i(0))$? Explain.

　(b) **Conditional convergence.** Suppose $y_i^*=a+bX_i$, and that $dy_i(t)/dt=-\lambda[y_i(t)-y_i^*]$.

　　(i) What is $y_i(t)$ as a function of $y_i(0)$, $X_i$, $\lambda$, and $t$?

　　(ii) Suppose that $y_i(0)=y_i^*+u_i$ and that $y_i(t)$ equals the expression you derived in part (i) plus a mean-zero random disturbance, $e_i$, where $X_i$, $u_i$, and $e_i$ are uncorrelated with one another. Consider a cross-country growth regression of the form $y_i(t)-y_i(0)=\alpha+\beta y_i(0)+\varepsilon_i$. Suppose one attempts to infer $\lambda$ from the estimate of $\beta$ using the formula in part (a)(ii). Will this lead to a correct estimate of $\lambda$, an overestimate, or an underestimate?

　　(iii) Consider a cross-country growth regression of the form $y_i(t)-y_i(0)=\alpha+\beta y_i(0)+\gamma X_i+\varepsilon_i$. Under the same assumptions as in part (ii), how could one estimate $b$, the effect of $X$ on the balanced-growth-path value of $y$, from estimates of $\beta$ and $\gamma$?
