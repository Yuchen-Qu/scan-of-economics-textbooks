---
title: "Chapter 6: Nominal Rigidity"
book: "Romer, Advanced Macroeconomics, 5th Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "257-327"
printed_pages: "238-308"
transcribed: "2026-11-29"
---

# Chapter 6　NOMINAL RIGIDITY

As we discussed at the end of the previous chapter, a major limitation of real-business-cycle models is their omission of any role for monetary changes in driving macroeconomic fluctuations. It is therefore important to extend our analysis of fluctuations to incorporate a role for such changes.

　For monetary disturbances to have real effects, there must be some type of nominal rigidity or imperfection. Otherwise, even in a model that is highly non-Walrasian, a monetary change results only in proportional changes in all prices with no impact on real prices or quantities. By far the most common nominal imperfection in modern business-cycle models is some type of barrier or limitation to the adjustment of nominal prices or wages. This chapter therefore focuses on such barriers.

　Introducing incomplete nominal price adjustment does more than just add a channel through which monetary disturbances have real effects. As we will see, for realistic cases just adding plausible barriers to price adjustment to an otherwise Walrasian model is not enough to produce quantitatively important effects of monetary changes. Thus introducing an important role for nominal disturbances usually involves significant changes to the microeconomics of the model. In addition, nominal rigidity changes how disturbances other than monetary shocks affect the economy. Thus it affects our understanding of the effects of nonmonetary changes. Because nominal rigidity has such strong effects and is so central to understanding important features of fluctuations, almost all modern business-cycle models include some form of nominal rigidity.

　This chapter begins the process of adding nominal rigidity to business-cycle models by considering the effects of nominal rigidity in relatively simple models that are either static or consider only one-time shocks. In Part A, nominal rigidity is taken as given. The goal is to understand the effects of nominal rigidity and to analyze the effects of various assumptions about the specifics of the rigidity, such as whether it is prices or wages that are sticky and the nature of inflation dynamics. Part B then turns to the microeconomic foundations of nominal rigidity. The key question we will consider there is how barriers to nominal adjustment—which, as we will see, are almost certainly small—can lead to substantial aggregate nominal rigidity.

## Part A　Exogenous Nominal Rigidity

## 6.1　A Baseline Case: Fixed Prices

In this part of the chapter, we take nominal rigidity as given and investigate its effects. We begin with the extreme case where nominal prices are not just less than fully flexible, but completely fixed. Aside from this exogenously imposed assumption of price rigidity, the model is built up from microeconomic foundations. But to focus on the effects of nominal rigidity, the model is very stripped down. For example, there is no uncertainty, and the shocks to technology and government purchases that are the focus of much of Chapter 5 are entirely absent.

### Assumptions

Time is discrete. Firms produce output using labor as the only input. Aggregate output is therefore given by

$$Y=F(L),\quad F'(\bullet)>0,\quad F''(\bullet)\leq 0.\tag{6.1}$$

　Government and international trade are absent from the model. Together with the assumption that there is no capital, this implies that aggregate consumption and aggregate output are equal.

　There is a fixed number of infinitely lived households that obtain utility from consumption and from holding real money balances, and disutility from working. For simplicity, we ignore population growth and normalize the number of households to 1. The representative household's objective function is

$$\mathcal{U}=\sum_{t=0}^{\infty}\beta^{t}\left[U(C_t)+\Gamma\left(\frac{M_t}{P_t}\right)-V(L_t)\right],\quad 0<\beta<1.\tag{6.2}$$

　There is diminishing marginal utility of consumption and money holdings, and increasing marginal disutility of working: $U'(\bullet)>0$, $U''(\bullet)<0$, $\Gamma'(\bullet)>0$, $\Gamma''(\bullet)<0$, $V'(\bullet)>0$, $V''(\bullet)>0$. We assume that $U(\bullet)$ and $\Gamma(\bullet)$ take our usual constant-relative-risk-aversion forms:

$$U(C_t)=\frac{C_t^{1-\theta}}{1-\theta},\quad \theta>0,\tag{6.3}$$

$$\Gamma\left(\frac{M_t}{P_t}\right)=\frac{(M_t/P_t)^{1-\chi}}{1-\chi},\quad \chi>0.\tag{6.4}$$

　The assumption that money is a direct source of utility is a shortcut. In truth, individuals hold cash not because it provides utility directly, but because it allows them to purchase some goods more easily. One can think of the contribution of $M_t/P_t$ to the objective function as reflecting this increased convenience rather than direct utility.[1]

> **[Note 1]**　Feenstra (1986) demonstrates formally that this *money-in-the-utility-function* formulation and transactions benefits of money holdings are observationally equivalent. The classic model of the transactions demand for money is the Baumol-Tobin model (Baumol, 1952; Tobin, 1956). See Problem 6.2.

　There are two assets: money, which pays a nominal interest rate of zero, and bonds, which pay an interest rate of $i_t$. Let $A_t$ denote the household's wealth at the start of period $t$. Its labor income is $W_tL_t$ (where $W$ is the nominal wage), and its consumption expenditures are $P_tC_t$. The quantity of bonds it holds from $t$ to $t+1$ is therefore $A_t+W_tL_t-P_tC_t-M_t$. Thus its wealth evolves according to

$$A_{t+1}=M_t+(A_t+W_tL_t-P_tC_t-M_t)(1+i_t).\tag{6.5}$$

　The household takes the paths of $P$, $W$, and $i$ as given. It chooses the paths of $C$ and $M$ to maximize its lifetime utility subject to its flow budget constraint and a no-Ponzi-game condition (see Section 2.2). Because we want to allow for the possibility of nominal wage rigidity and of a labor market that does not clear, for now we do not take a stand concerning whether the household's labor supply, $L$, is exogenous to the household or a choice variable. Likewise, for now we make no assumption about how firms choose $L$.

　The path of $M$ is set by the central bank. Thus, although households view the path of $i$ as given and the path of $M$ as something they choose, in general equilibrium the path of $M$ is exogenous and the path of $i$ is determined endogenously.

### Household Behavior

In period $t$, the household's choice variables are $C_t$ and $M_t$ (and as just described, perhaps $L_t$). Consider the experiment we used in Sections 2.2 and 5.4 to find the Euler equation relating $C_t$ and $C_{t+1}$. The household reduces $C_t$ by $dC$, and therefore increases its bond holdings by $P_tdC$. It then uses those bonds and the interest on them to increase $C_{t+1}$ by $(1+i_t)P_tdC/P_{t+1}$. Equivalently, it increases $C_{t+1}$ by $(1+r_t)dC$, where $r_t$ is the real interest rate, defined by $1+r_t=(1+i_t)P_t/P_{t+1}$.[2] Analysis paralleling that in the earlier chapters yields

$$C_t^{-\theta}=(1+r_t)\beta C_{t+1}^{-\theta}.\tag{6.6}$$

> **[Note 2]**　If we define $\pi_t$ by $1+\pi_t=P_{t+1}/P_t$, we have $1+r_t=(1+i_t)/(1+\pi_t)$. For small values of $i_t$ and $\pi_t$, $r_t\simeq i_t-\pi_t$.

　Taking logs of both sides and solving for $\ln C_t$ gives us

$$\ln C_t=\ln C_{t+1}-\frac{1}{\theta}\ln[(1+r_t)\beta].\tag{6.7}$$

　To get this expression into a form that is more useful, we make two changes. First, and most importantly, recall that the only use of output is for consumption and that we have normalized the number of households to 1. Thus in equilibrium, aggregate output, $Y$, and the consumption of the representative household, $C$, must be equal. We therefore substitute $Y$ for $C$. Second, for small values of $r$, $\ln(1+r)\simeq r$. For simplicity, we treat this relationship as exact. These changes give us:

$$\ln Y_t=a+\ln Y_{t+1}-\frac{1}{\theta}r_t,\tag{6.8}$$

where $a\equiv-\left(\frac{1}{\theta}\right)\ln\beta$. Equation (6.8) is known as the *new Keynesian IS curve*.[3]

> **[Note 3]**　The new Keynesian IS curve is derived by Kerr and King (1996) and McCallum and Nelson (1999). Under uncertainty, with appropriate assumptions $\ln Y_{t+1}$ can be replaced with $E_t[\ln Y_{t+1}]$ plus a constant.

　For our purposes, the most important feature of the new Keynesian IS curve is that it implies an inverse relationship between $r_t$ and $Y_t$. More elaborate analyses of the demand for goods have the same implication. For example, we will see in Chapter 9 that increases in the real interest rate reduce the amount of investment firms want to undertake. Thus adding capital to the model would introduce another reason for a downward-sloping relationship. Similarly, suppose we introduced international trade. A rise in the country's interest rate would generally increase demand for the country's assets, and so cause its exchange rate to appreciate. This in turn would reduce exports and increase imports.

　The key difference between the new Keynesian *IS* curve and the traditional *IS* curve is the presence of $Y_{t+1}$ on the right-hand side of the new Keynesian *IS* curve. A simple version of the traditional *IS* curve is just

$$\ln Y_t=a-\frac{1}{\theta}r_t.\tag{6.9}$$

　Although expressions (6.8) and (6.9) look similar, the ideas underlying them are very different. Equations like (6.9) are typically based on the idea that an increase in the real interest rate reduces investment, and they can be derived in models where consumption is completely unresponsive to the real interest rate. In contrast, expression (6.8) is derived from a model where investment is absent, and the response of consumption to the real interest rate is central to the equation. Thus one should be careful in using intuition that applies to the traditional *IS* curve to think about the new Keynesian *IS* curve.[4]

> **[Note 4]**　A convenient way to remember the essential difference between the two versions of the *IS* curve is to think of “IS” as standing for “investment and saving” in the case of the traditional *IS* curve (which is indeed the origin of the appellation “IS”), but for “intertemporal substitution” in the case of the new Keynesian *IS* curve. This observation is due to John Cochrane.

　Given that the key feature of (6.8) for the current discussion is the negative relation between output and the real interest rate, the distinction between the two versions of the *IS* curve is not crucial to what follows. But in other contexts, the presence of future output on the right-hand side of (6.8) is extremely important. We will return to these issues in Sections 6.4 and 7.8.

　To find the first-order condition for households' money holdings, consider a balanced-budget change in $M_t/P_t$ and $C_t$. Specifically, suppose the household raises $M_t/P_t$ by $dm$ and lowers $C_t$ by $[i_t/(1+i_t)]dm$. The household's real bond holdings therefore fall by $\{1-[i_t/(1+i_t)]\}dm$, or $[1/(1+i_t)]dm$. This change has no effect on the household's wealth at the beginning of period $t+1$. Thus if the household is optimizing, at the margin this change must not affect utility.

　The utility benefit of the change is $\Gamma'(M_t/P_t)dm$, and the utility cost is $U'(C_t)[i_t/(1+i_t)]dm$. The first-order condition for optimal money holdings is therefore

$$\Gamma'\left(\frac{M_t}{P_t}\right)=\frac{i_t}{1+i_t}U'(C_t).\tag{6.10}$$

　Since $U(\bullet)$ and $\Gamma(\bullet)$ are given by (6.3) and (6.4) and since $C_t=Y_t$, this condition implies

$$\frac{M_t}{P_t}=Y_t^{\theta/\chi}\left(\frac{1+i_t}{i_t}\right)^{1/\chi}.\tag{6.11}$$

　Thus money demand is increasing in output and decreasing in the nominal interest rate.

### The Effects of Shocks with Fixed Prices

We are now in a position to describe the effects of changes in the money supply and of other disturbances. To see how price rigidity alters the behavior of the economy, it is easiest to begin with the case where prices are completely fixed, both now and in the future. Thus in this section we assume

$$P_t=\overline{P}\quad\text{for all }t.\tag{6.12}$$

　This assumption allows us to depict the solutions to the two conditions for household optimization, (6.8) and (6.11), graphically. With completely rigid prices, the nominal and real interest rates are the same. Equation (6.8), the new Keynesian *IS* curve, implies an inverse relationship between the interest rate and output (for a given value of the expectation of next period's output). The set of combinations of the interest rate and output that satisfy equation (6.11) for optimal money holdings (for a given level of the money supply) is upward-sloping. The two curves are shown in Figure 6.1. They are known as the *IS* and *LM* curves.

![FIGURE 6.1](../images/chapter6/fig6-1-is-lm-diagram.png)

*FIGURE 6.1　The IS-LM diagram*

　We know that in the absence of any type of nominal rigidity or imperfection, a change in the money supply leads to a proportional change in all prices and wages, with no impact on real quantities. Thus the most important experiment to consider in analyzing the effects of nominal rigidity is a change in the money supply.

　For concreteness, consider an increase in the money supply in period $t$ that is fully reversed the next period, so that future output is unaffected. The increase shifts the *LM* curve down and does not affect the *IS* curve. As a result, the interest rate falls and output rises. This is shown in Figure 6.2. Thus we have a simple but crucial result: with nominal rigidity, monetary disturbances have real effects.

　Nominal rigidity also has implications for the effects of other disturbances. Suppose, for example, we introduce government purchases to the model. The Euler equation for households' intertemporal optimization problem is the same as before; thus equation (6.7) continues to describe consumption demand. Now, however, the demand for goods comes from both households and the government. An increase in government purchases that is temporary (so that future output is unaffected) shifts the *IS* curve to the right, and so raises output and the real interest rate. Because of the nominal rigidity, the intertemporal-substitution and wealth effects that are central to the effects of changes in government purchases in the real-business-cycle model of Chapter 5 are irrelevant. Thus the transmission mechanism is now completely different: the government demands more goods and, because prices are fixed, firms supply them at the fixed prices.

![FIGURE 6.2](../images/chapter6/fig6-2-money-supply-shift.png)

*FIGURE 6.2　The effects of a temporary increase in the money supply with completely fixed prices*

## 6.2　Price Rigidity, Wage Rigidity, and Departures from Perfect Competition in the Goods and Labor Markets

The discussion in the previous section of the effects of increases in demand with rigid prices neglects an important question: Why do firms supply the additional output? Although by assumption they do not have the option of raising prices, they could just leave their output unchanged and choose not to meet the additional demand.

　There is one important case where this is exactly what they do. Suppose the markets for goods and labor are perfectly competitive and are initially in equilibrium. Thus workers' wages equal their marginal disutility of supplying labor, and firms' prices equal their marginal cost. Workers are therefore not willing to supply more labor unless the wage rises. But the marginal product of labor declines as labor input rises, and so marginal cost rises. Thus firms are not willing to employ more labor unless the wage falls. The result is that employment and output do not change when the money supply increases. The rise in demand leads not to a rise in output, but to rationing in the goods market.

　This discussion tells us that for monetary expansion to have real effects, nominal rigidity is not enough; there must also be some departure from perfect competition in either the product market or the labor market. This section therefore investigates various combinations of nominal price and wage rigidity and imperfections in the goods and labor markets that could cause nominal disturbances to have real effects.

　In all the cases we will consider, incomplete nominal adjustment is assumed rather than derived. Thus this section's purpose is not to discuss possible microeconomic foundations of nominal stickiness; that is the job of Part B of this chapter. Instead, the goal is to examine the implications that different assumptions concerning nominal wage and price rigidity and characteristics of the labor and goods markets have for unemployment, firms' pricing behavior, and the behavior of the real wage and the markup in response to demand fluctuations.

　We consider four sets of assumptions. The first two are valuable baselines. Both, however, appear to fail as even remotely approximate descriptions of actual economies. The other two are more complicated and potentially more accurate. Together, the four cases illustrate the wide range of possibilities.

### Case 1: Keynes's Model

The supply side of the model in Keynes's *General Theory* (1936) has two key features. First, the nominal wage is completely unresponsive to current-period developments (at least over some range):

$$W=\overline{W}.\tag{6.13}$$

　(Throughout this section, we focus on the economy in a single period. Thus we omit time subscripts for simplicity.) Second, for reasons that Keynes did not specify explicitly, the wage that prevails in the absence of nominal rigidity is above the level that equates supply and demand. Thus, implicitly, the labor market has some non-Walrasian feature that causes the equilibrium real wage to be above the market-clearing level.

　Keynes's assumptions concerning the goods market, in contrast, are conventional. As in Section 6.1, output is given by $Y=F(L)$, with $F'(\bullet)>0$ and $F''(\bullet)\leq 0$ (see equation [6.1]). Firms are competitive and their prices are flexible, and so they hire labor up to the point where the marginal product of labor equals the real wage:

$$F'(L)=\frac{W}{P}.\tag{6.14}$$

![FIGURE 6.3](../images/chapter6/fig6-3-sticky-wage-labor-market.png)

*FIGURE 6.3　The labor market with sticky wages, flexible prices, and a competitive goods market*

　With these assumptions, an increase in demand raises output through its impact on the real wage. When the money supply or some other determinant of demand rises, goods prices rise, and so the real wage falls and employment rises. Because the real wage is initially above the market-clearing level, workers are willing to supply the additional labor.

　Figure 6.3 shows the situation in the labor market. The initial level of employment is determined by labor demand and the prevailing real wage (Point E in the diagram). Thus there is involuntary unemployment: some workers would like to work at the prevailing wage but cannot. The amount of unemployment is the difference between supply and demand at the prevailing real wage (distance EA in the diagram).

　Fluctuations in the demand for goods lead to movements of employment and the real wage along the downward-sloping labor demand curve. Higher demand, for example, raises the price level. Thus it leads to a lower real wage and higher employment. This is shown as Point E′ in the diagram. This view of the supply side of the economy therefore implies a countercyclical real wage in response to aggregate demand shocks. This prediction has been subject to extensive testing beginning shortly after the publication of the *General Theory*. It has consistently failed to find support. As described in the next section, our current understanding suggests that real wages are moderately procyclical.[5]

> **[Note 5]**　In responding to early studies of the cyclical behavior of wages, Keynes (1939) largely disavowed the specific formulation of the supply side of the economy in the *General Theory*, saying that he had chosen it to keep the model as classical as possible and to simplify the presentation. His 1939 view of supply is closer to Case 4, below.

### Case 2: Sticky Prices, Flexible Wages, and a Competitive Labor Market

The view of supply in the *General Theory* assumes that the goods market is competitive and goods prices are completely flexible, and that the source of nominal stickiness is entirely in the labor market. This raises the question of what occurs in the reverse case where the labor market is competitive and wages are completely flexible, and where the source of incomplete nominal adjustment is entirely in the goods market.

　In the previous case, we assumed that in the absence of nominal rigidity, the wage is above the market-clearing level. This assumption was necessary for increases in demand to lead to higher employment. Likewise, when the nominal rigidity is in the goods market, we assume that the flexible-price equilibrium involves prices that exceed marginal costs. Without this assumption, if the demand for goods rose, firms would turn customers away rather than meet the additional demand at their fixed prices.

　Models of nominal rigidity in the goods market almost always assume that the reason prices normally exceed marginal costs is that firms have market power, so that profit-maximizing prices are above marginal costs. Under this assumption, at the flexible-price equilibrium, firms are better off if they can sell more at the prevailing price. As a result, a rise in demand with rigid prices leads to higher output.

　When prices rather than wages are assumed rigid, the assumption from Section 6.1 that $P=\overline{P}$ (equation [6.12]), which we dropped in Case 1, again applies. Wages are flexible and the labor market is competitive. Thus workers choose their labor supply to maximize utility taking the real wage as given. From the utility function, (6.2)–(6.4), the first-order condition for optimal labor supply is

$$C^{-\theta}\frac{W}{P}=V'(L).\tag{6.15}$$

　In equilibrium, $C=Y=F(L)$. Thus (6.15) implies

$$\frac{W}{P}=[F(L)]^{\theta}V'(L).\tag{6.16}$$

![FIGURE 6.4](../images/chapter6/fig6-4-competitive-labor-market.png)

*FIGURE 6.4　A competitive labor market when prices are sticky and wages are flexible*

　The right-hand side of this expression is increasing in $L$. Thus (6.16) implicitly defines $L$ as an increasing function of the real wage:

$$L=L^{s}\left(\frac{W}{P}\right),\quad L^{s\prime}(\bullet)>0.\tag{6.17}$$

　Finally, firms meet demand at the prevailing price as long as it does not exceed the level where marginal cost equals price.

　With these assumptions, fluctuations in demand cause firms to change employment and output at the fixed price level. Figure 6.4 shows the model's implications for the labor market. Firms' demand for labor is determined by their desire to meet the demand for their goods. Thus, as long as the real wage is not so high that it is unprofitable to meet the full demand, the labor demand curve is a vertical line in employment-wage space. The term *effective labor demand* is used to describe a situation, such as this, where the quantity of labor demanded depends on the amount of goods that firms are able to sell.[6] The real wage is determined by the intersection of the effective labor demand curve and the labor supply curve (Point E). Thus workers are on their labor supply curve, and there is no unemployment.

> **[Note 6]**　If the real wage is so high that it is unprofitable for firms to meet the demand for their goods, the quantity of labor demanded is determined by the condition that the marginal product equals the real wage. Thus this portion of the labor demand curve is downward-sloping.

　This model implies a procyclical real wage in the face of demand fluctuations. A rise in demand, for example, leads to a rise in effective labor demand, and thus to an increase in the real wage as workers move up their labor supply curve (to Point E′ in the diagram). If labor supply is relatively unresponsive to the real wage, the real wage varies greatly when demand for goods changes.

　Finally, this model implies a countercyclical markup (ratio of price to marginal cost) in response to demand fluctuations. A rise in demand, for example, leads to a rise in costs, both because the wage rises and because the marginal product of labor declines as output rises. Prices, however, stay fixed, and so the ratio of price to marginal cost falls.

　Because markups are harder to measure than real wages, it is harder to determine their cyclical behavior. Nonetheless, work in this area has largely reached a consensus that markups are significantly countercyclical. See, for example, Bils (1987); Warner and Barsky (1995); Chevalier and Scharfstein (1996); Bils and Kahn (2000); Chevalier, Kashyap, and Rossi (2003); and Galí, Gertler, and López-Salido (2007).[7]

> **[Note 7]**　Nekarda and Ramey (2013), however, present evidence in support of procyclical markups.

　The reason that incomplete nominal adjustment causes changes in the demand for goods to affect output is quite different in this case than in the previous one. A fall in demand, for example, lowers the amount that firms are able to sell; thus they reduce their production. In the previous model, in contrast, a fall in demand, by raising the real wage, reduces the amount that firms want to sell.

　This model of the supply side of the economy is important for three reasons. First, it is the natural starting point for models in which nominal stickiness involves prices rather than wages. Second, it shows that there is no necessary connection between nominal rigidity and unemployment. And third, it is easy to use; because of this, models like it often appear in the theoretical literature.

### Case 3: Sticky Prices, Flexible Wages, and Real Labor Market Imperfections

Since fluctuations in output appear to be associated with fluctuations in unemployment, it is natural to ask whether movements in the demand for goods can lead to changes in unemployment when it is nominal prices that adjust sluggishly. To see how this can occur, suppose that nominal wages are still flexible, but that there is some non-Walrasian feature of the labor market that causes the real wage to remain above the level that equates demand and supply. Chapter 11 investigates characteristics of the labor market that can cause this to occur and how the real wage may vary with the level of aggregate economic activity in such situations. For now, let us simply assume that firms have some “real-wage function.” Thus we write

$$\frac{W}{P}=w(L),\quad w'(\bullet)\geq 0.\tag{6.18}$$

　For concreteness, one can think of firms paying more than market-clearing wages for *efficiency-wage* reasons (see Sections 11.1–11.2). As before, prices are fixed at $\overline{P}$, and output and employment are related by the production function, $Y=F(L)$.

　These assumptions, like the previous ones, imply that increases in demand raise output up to the point where marginal cost equals the exogenously given price level. Thus again changes in demand have real effects. This case's implications for the labor market are shown in Figure 6.5. Employment and the real wage are now determined by the intersection of the effective labor demand curve and the real-wage function. In contrast to the previous case, there is unemployment; the amount is given by distance EA in the diagram. Fluctuations in labor demand lead to movements along the real-wage function rather than along the labor supply curve. Thus the elasticity of labor supply no longer determines how the real wage responds to changes in the demand for goods. And if the real-wage function is flatter than the labor supply curve, unemployment falls when demand rises.

![FIGURE 6.5](../images/chapter6/fig6-5-nonwalrasian-labor-market.png)

*FIGURE 6.5　A non-Walrasian labor market when prices are sticky and nominal wages are flexible*

### Case 4: Sticky Wages, Flexible Prices, and Imperfect Competition

Just as Case 3 extends Case 2 by introducing real imperfections in the labor market, the final case extends Case 1 by introducing real imperfections in the goods market. Specifically, assume (as in Case 1) that the nominal wage is rigid at $\overline{W}$ and that nominal prices are flexible, and continue to assume that output and employment are related by the production function. Now, however, assume that the goods market is imperfectly competitive. With imperfect competition, price is a markup over marginal cost. Paralleling our assumptions about the real wage in Case 3, we do not model the determinants of the markup, but simply assume that there is a “markup function.” With these assumptions, price is given by

$$P=\mu(L)\frac{W}{F'(L)};\tag{6.19}$$

　$W/F'(L)$ is marginal cost and $\mu$ is the markup.

　Equation (6.19) implies that the real wage, $W/P$, is given by $F'(L)/\mu(L)$. Without any restriction on $\mu(L)$, one cannot say how $W/P$ varies with $L$. If $\mu$ is constant, the real wage is countercyclical because of the diminishing marginal product of labor, just as in Case 1. Since the nominal wage is fixed, the price level must be higher when output is higher. And again as in Case 1, there is unemployment.

　If $\mu(L)$ is sufficiently countercyclical—that is, if the markup is sufficiently lower in booms than in recoveries—the real wage can be acyclical or procyclical even though the nominal rigidity is entirely in the labor market.

　A particularly simple case occurs when $\mu(L)$ is precisely as countercyclical as $F'(L)$. In this situation, the real wage is not affected by changes in $L$. Since the nominal wage is unaffected by $L$ by assumption, the price level is unaffected as well. If $\mu(L)$ is more countercyclical than $F'(L)$, then $P$ must actually be lower when $L$ is higher. In all these cases, employment continues to be determined by effective labor demand.

　Figure 6.6 shows this case's implications for the labor market. The real wage equals $F'(L)/\mu(L)$, which can be decreasing in $L$ (Panel (a)), constant (Panel (b)), or increasing (Panel (c)). The level of goods demand determines where on the $F'(L)/\mu(L)$ locus the economy is. Unemployment again equals the difference between labor supply and employment at the prevailing real wage.

　In short, different views about the sources of incomplete nominal adjustment and the characteristics of labor and goods markets have different implications for unemployment, the real wage, and the markup. As a result, Keynesian theories do not make strong predictions about the behavior of these variables. For example, the fact that the real wage does not appear to be countercyclical is perfectly consistent with the view that nominal disturbances are a major source of aggregate fluctuations. The behavior of these variables can be used, however, to test specific Keynesian models. The absence of a countercyclical real wage, for example, appears to be strong evidence against the view that fluctuations are driven by changes in goods demand and that Keynes's original model provides a good description of the supply side of the economy.

![FIGURE 6.6](../images/chapter6/fig6-6-markup-labor-market-panels.png)

*FIGURE 6.6　The labor market with sticky wages, flexible prices, and an imperfectly competitive goods market*

## 6.3　Empirical Application: The Cyclical Behavior of the Real Wage

Economists have been interested in the cyclical behavior of the real wage ever since the appearance of Keynes's *General Theory*. Early studies of this issue examined aggregate data. The general conclusion of this literature is that the real wage in the United States and other countries is approximately acyclical or moderately procyclical (see, for example, Geary and Kennan, 1982).

　The set of workers who make up the aggregate is not constant over the business cycle, however. Since employment is more cyclical for lower-skill, lower-wage workers, lower-skill workers constitute a larger fraction of employed individuals in booms than in recessions. As a result, examining aggregate data is likely to understate the extent of procyclical movements in the typical individual's real wage. To put it differently, the skill-adjusted aggregate real wage is likely to be more procyclical than the unadjusted aggregate real wage.

　Because of this possibility, various authors have examined the cyclical behavior of real wages using panel data. One of the most thorough and careful attempts is that of Solon, Barsky, and Parker (1994). They employ U.S. data from the Panel Study of Income Dynamics (commonly referred to as the PSID) for the period 1967–1987. As Solon, Barsky, and Parker describe, the aggregate real wage is unusually procyclical in this period. Specifically, they report that in this period a rise in the unemployment rate of 1 percentage point is associated with a fall in the aggregate real wage of 0.6 percent (with a standard error of 0.17 percent).

　Solon, Barsky, and Parker consider two approaches to addressing the effects of cyclical changes in the skill mix of workers. The first is to consider only individuals who are employed throughout their sample period and to examine the cyclical behavior of the aggregate real wage for this group. The second approach uses more observations. With this approach, Solon, Barsky, and Parker in effect estimate a regression of the form

$$\Delta\ln w_{it}=a^{\prime}X_{it}+b\Delta u_{t}+e_{it}.\tag{6.20}$$

　Here $i$ indexes individuals and $t$ years, $w$ is the real wage, $u$ is the unemployment rate, and $X$ is a vector of control variables. They use all available observations; that is, observation $it$ is included if individual $i$ is employed in both year $t-1$ and year $t$. The fact that the individual must be employed in both years to be included is what addresses the possibility of composition bias.[8]

> **[Note 8]**　Because of the need to avoid composition bias, Solon, Barsky, and Parker do not use all PSID workers with either approach. Thus it is possible that their procedures suffer from a different type of composition bias. Suppose, for example, that wages conditional on being employed are highly countercyclical for individuals who work only sporadically. Then by excluding these workers, Solon, Barsky, and Parker are overstating the procyclicality of wages for the typical individual. This possibility seems farfetched, however.

　The results of the two approaches are quite similar: the real wage is roughly twice as procyclical at the individual level as in the aggregate. A fall in the unemployment rate of 1 percentage point is associated with a rise in a typical worker's real wage of about 1.2 percent. And with both approaches, the estimates are highly statistically significant.

　One concern is that these results might reflect not composition bias, but differences between the workers in the PSID and the population as a whole. To address this possibility, Solon, Barsky, and Parker construct an aggregate real wage series for the PSID in the conventional way; that is, they compute the real wage in a given year as the average real wage paid to individuals in the PSID who are employed in that year. Since the set of workers used in computing this wage varies from year to year, these estimates are subject to composition bias. Thus, comparing the estimates of wage cyclicality for this measure with those for a conventional aggregate wage measure shows the importance of the PSID sample. And comparing the estimates from this measure with the panel data estimates shows the importance of composition bias.

　When they perform this exercise, Solon, Barsky, and Parker find that the cyclicality of the aggregate PSID real wage is virtually identical to that of the conventional aggregate real wage. Thus the difference between the panel-data estimates and the aggregate estimates reflects composition bias.

　Solon, Barsky, and Parker are not the first authors to examine the cyclical behavior of the real wage using panel data. Yet they report much greater composition bias than earlier researchers. If we are to accept their conclusions rather than those of the earlier studies, we need to understand why they obtain different results.

　Solon, Barsky, and Parker discuss this issue in the context of three earlier studies: Blank (1990), Coleman (1984), and Bils (1985). Blank's results in fact indicated considerable composition bias. She was interested in other issues, however, and so did not call attention to this finding. Coleman focused on the fact that movements in an aggregate real wage series and in a series purged of composition bias show essentially the same correlation with movements in the unemployment rate. He failed to note that the magnitude of the movements in the corrected series is much larger. This is an illustration of the general principle that we discussed in Section 3.6 that in empirical work, it is crucial to consider not just statistical measures such as correlations and *t*-statistics, but also the economic magnitudes of the estimates. Finally, Bils found that real wages at the individual level are substantially procyclical. But he found that an aggregate real wage series for his sample was nearly as procyclical, and thus he concluded that composition bias is not large. His sample, however, consisted only of young men. Thus a finding that there is only a small amount of composition bias within this fairly homogeneous group does not rule out the possibility that there is substantial bias in the population as a whole.

　Can we conclude from Solon, Barsky, and Parker's findings that short-run fluctuations in the quantity of labor represent movements along an upward-sloping short-run labor supply curve? Solon, Barsky, and Parker argue that we cannot, for two reasons. First, they find that explaining their results in this way requires a labor supply elasticity in response to cyclical wage variation of 1.0 to 1.4. They argue that microeconomic studies suggest that this elasticity is implausibly high even in response to purely temporary changes. More importantly, they point out that short-run wage movements are far from purely temporary; this makes an explanation based on movements along the labor supply function even more problematic. Second, as described above, the aggregate real wage is unusually procyclical in Solon, Barsky, and Parker's sample period. If the same is true of individuals' wages, explaining employment movements on the basis of shifts along the labor supply function in other periods is even more difficult.

　Thus, Solon, Barsky, and Parker's evidence does not eliminate the likelihood that non-Walrasian features of the labor market (or, possibly, shifts in labor supply) are important to the comovement of the quantity of labor and real wages. Nonetheless, it significantly changes our understanding of a basic fact about short-run fluctuations, and therefore about what we should demand of our models of macroeconomic fluctuations.

## 6.4　Toward a Usable Model with Exogenous Nominal Rigidity

The models of Sections 6.1 and 6.2 are extremely stylized. They all assume that nominal prices or wages are completely fixed, which is obviously not remotely accurate. They also assume that the central bank fixes the money supply. Although this assumption is not as patently counterfactual as the assumption of complete nominal rigidity, it provides a poor description of how modern central banks behave.

　Our goal in Sections 6.1 and 6.2 was to address qualitative questions about nominal rigidity, such as whether it causes monetary disturbances to have real effects and whether it implies a countercyclical real wage. The models in those sections are not useful for addressing more practical questions, however. This section therefore discusses how one can modify the models to turn them into a potentially helpful framework for thinking about real-world issues. We will begin with the supply side, and then turn to the demand side.

### A Permanent Output-Inflation Tradeoff?

To build a model we would want to use in practice, we need to relax the assumption that nominal prices or wages never change. One natural way to do this is to suppose that the level at which current prices or wages are fixed is determined by what happened the previous period. Consider, for example, our first model of supply; this is the model with fixed wages, flexible prices, and a competitive goods market.[9] Suppose, however, that rather than being an exogenous parameter, $W$ is proportional to the previous period's price level. That is, suppose that wages are adjusted to make up for the previous period's inflation:

$$W_t=AP_{t-1},\quad A>0.\tag{6.21}$$

　Recall that in our first model of supply, employment is determined by $F'(L_t)=W_t/P_t$ (equation [6.14]). Equation (6.21) for $W_t$ therefore implies

$$\begin{aligned}F'(L_t)&=\frac{AP_{t-1}}{P_t}\\&=\frac{A}{1+\pi_t},\end{aligned}\tag{6.22}$$

　where $\pi_t$ is the inflation rate. Equation (6.22) implies a stable, upward-sloping relationship between employment (and hence output) and inflation. That is, it implies that there is a permanent output-inflation tradeoff: by accepting higher inflation, policymakers can permanently raise output. And since higher output is associated with lower unemployment, it also implies a permanent unemployment-inflation tradeoff.

　In a famous paper, Phillips (1958) showed that there was in fact a strong and relatively stable negative relationship between unemployment and wage inflation in the United Kingdom over the previous century. Subsequent researchers found a similar relationship between unemployment and price inflation—a relationship that became known as the Phillips curve. Thus there appeared to be both theoretical and empirical support for a stable unemployment-inflation tradeoff.

> **[Note 9]**　The other models of Section 6.2 could be modified in similar ways, and would have similar implications.

### The Natural Rate

The case for this stable tradeoff was shattered in the late 1960s and early 1970s. On the theoretical side, the attack took the form of the natural-rate hypothesis of Friedman (1968) and Phelps (1968). Friedman and Phelps argued that the idea that nominal variables, such as the money supply or inflation, could permanently affect real variables, such as output or unemployment, was unreasonable. In the long run, they argued, the behavior of real variables is determined by real forces.

　In the specific case of the output-inflation or unemployment-inflation tradeoff, Friedman's and Phelps's argument was that a shift by policymakers to permanently expansionary policy would, sooner or later, change the way that prices or wages are set. Consider again the example analyzed in (6.21)–(6.22). When policymakers adopt permanently more expansionary policies, they permanently increase output and employment, and (with this version of supply) they permanently reduce the real wage. Yet there is no reason for workers and firms to settle on different levels of employment and the real wage just because inflation is higher: if there are forces causing the employment and real wage that prevail in the absence of inflation to be an equilibrium, those same forces are present when there is inflation. Thus wages will not always be adjusted mechanically for the previous period's inflation. Sooner or later, they will be set to account for the expansionary policies that workers and firms know are going to be undertaken. Once this occurs, employment, output, and the real wage will return to the levels that prevailed at the original inflation rate.

　In short, the natural-rate hypothesis states that there is some “normal” or “natural” rate of unemployment, and that monetary policy cannot keep unemployment below this level indefinitely. The precise determinants of the natural rate are unimportant. Friedman's and Phelps's argument was simply that it was determined by real rather than nominal forces. In Friedman's famous definition (1968, p. 8):

> “The natural rate of unemployment”. . . is the level that would be ground out by the Walrasian system of general equilibrium equations, provided there is embedded in them the actual structural characteristics of the labor and commodity markets, including market imperfections, stochastic variability in demands and supplies, the cost of gathering information about job vacancies and labor availabilities, the costs of mobility, and so on.

　The empirical downfall of the stable unemployment-inflation tradeoff is illustrated by Figure 6.7, which shows the combinations of unemployment and inflation in the United States during the heyday of belief in a stable tradeoff and in the quarter-century that followed. The points for the 1960s suggest a fairly stable downward-sloping relationship. The points over the subsequent 25 years do not.

![FIGURE 6.7](../images/chapter6/fig6-7-unemployment-inflation-scatter.png)

*FIGURE 6.7　Unemployment and inflation in the United States, 1961–1995*

　One source of the empirical failure of the Phillips curve is mundane: if there are disturbances to supply rather than demand, then even the models of the previous section imply that high inflation and high unemployment can occur together. And there certainly are plausible candidates for significant supply shocks in the 1970s. For example, there were tremendous increases in oil prices in 1973–74 and 1978–79; such increases are likely to cause firms to charge higher prices for a given level of wages. To give another example, there were large influxes of new workers into the labor force during this period; such influxes may increase unemployment for a given level of wages.

　Yet these supply shocks cannot explain all the failings of the Phillips curve in the 1970s and 1980s. In 1981 and 1982, for example, there were no identifiable large supply shocks, yet both inflation and unemployment were much higher than they were at any time in the 1960s. The reason, if Friedman and Phelps are right, is that the high inflation of the 1970s changed how prices and wages were set.

　Thus, the models of price and wage behavior that imply a stable relationship between inflation and unemployment do not provide even a moderately accurate description of the dynamics of inflation and the choices facing policymakers. We must therefore go further if our models of the supply side of the economy are to be used to address these issues.

### The Expectations-Augmented Phillips Curve

Our purpose at the moment is not to build models of pricing from microeconomic foundations. Rather, our goal is to directly specify a model of pricing that is realistic enough to have some practical use. The model in equations (6.21)–(6.22), with its implication of a permanent unemployment-inflation tradeoff, does not meet that standard for most purposes.

　Modern non-micro-founded formulations of pricing behavior generally differ from the simple models in equations (6.21)–(6.22) and in Section 6.2 in three ways. First, neither wages nor prices are assumed to be completely unresponsive to the current state of the economy. Instead, higher output is assumed to be associated with higher wages and prices. Second, the possibility of supply shocks is allowed for. Third, and most important, adjustment to past and expected future inflation is assumed to be more complicated than the simple formulation in (6.21).

　A typical modern non-micro-founded formulation of supply is

$$\pi_t=\pi^{\ast}_t+\lambda\left(\ln Y_t-\ln\overline{Y}_t\right)+\varepsilon^S_t,\quad\lambda>0.\tag{6.23}$$

　Here $\overline{Y}$ is the level of output that would prevail if prices were fully flexible. It is known as the *natural rate of output*, or *potential* or *full-employment* output, or *flexible-price* output. The $\lambda(\ln Y_t-\ln\overline{Y}_t)$ term implies that at any time there is an upward-sloping relationship between inflation and output; the relationship is log-linear for simplicity. Equation (6.23) takes no stand concerning whether it is nominal prices or wages, or some combination of the two, that are the source of the incomplete adjustment.[10] The $\varepsilon^S$ term captures supply shocks.

　The key difference between (6.23) and the earlier models of supply is the $\pi^{\ast}$ term. Tautologically, $\pi^{\ast}$ is what inflation would be if output is equal to its natural rate and there are no supply shocks. $\pi^{\ast}$ is known as *core* or *underlying* inflation. Equation (6.23) is referred to as the *expectations-augmented Phillips curve*—although, as we will see shortly, modern formulations do not necessarily interpret $\pi^{\ast}$ as expected inflation.

　One simple model of $\pi^{\ast}$ is that it equals the previous period's actual inflation:

$$\pi^{\ast}_t=\pi_{t-1}.\tag{6.24}$$

> **[Note 10]**　Equation (6.23) can be combined with Case 2 or 3 of Section 6.2 by assuming that the nominal wage is completely flexible and using the assumption in (6.23) in place of the assumption that $P$ equals $\overline{P}$. Similarly, one can assume that wage inflation is given by an expression analogous to (6.23) and use that assumption in place of the assumption that the wage is completely unresponsive to current-period developments in Case 1 or 4. This implies somewhat more complicated behavior of price inflation, however.

　With this assumption, there is a tradeoff between output and the change in inflation, but no permanent tradeoff between output and inflation. For inflation to be held steady at any level, output must equal the natural rate. And any level of inflation is sustainable. But for inflation to fall, there must be a period when output is below the natural rate. The formulation in (6.23)–(6.24) is known as the *accelerationist* Phillips curve.[11]

　This model is much more successful than models with a permanent output-inflation tradeoff at fitting the macroeconomic history of the United States over the past quarter-century. Consider, for example, the behavior of unemployment and inflation from 1980 to 1995. The model attributes the combination of high inflation and high unemployment in the early 1980s to contractionary shifts in demand with inflation starting from a high level. The high unemployment was associated with falls in inflation (and with larger falls when unemployment was higher), just as the model predicts. Once unemployment fell below the 6 to 7 percent range in the mid-1980s, inflation began to creep up. When unemployment returned to this range at the end of the decade, inflation held steady. Inflation again declined when unemployment rose above 7 percent in 1992, and it again held steady when unemployment fell below 7 percent in 1993 and 1994. All these movements are consistent with the model.

> **[Note 11]**　The standard rule of thumb is that for each percentage point that the unemployment rate exceeds the natural rate, inflation falls by one-half percentage point per year. And, as we saw in Section 5.1, for each percentage point that $u$ exceeds $\overline{u}$, $Y$ is roughly 2 percent less than $\overline{Y}$. Thus if each period corresponds to a year, $\lambda$ in equation (6.23) is about $\frac{1}{4}$.

　Although the model of core inflation in (6.24) is often useful, it has important limitations. For example, if we interpret a period as being fairly short (such as a quarter), core inflation is likely to take more than one period to respond fully to changes in actual inflation. In this case, it is reasonable to replace the right-hand side of (6.24) with a weighted average of inflation over the previous several periods.

　Perhaps the most important drawback of the model of supply in (6.23)–(6.24) is that it assumes that the behavior of core inflation is independent of the economic environment. For example, if the formulation in (6.24) always held, there would be a permanent tradeoff between output and the change in inflation. That is, equations (6.23) and (6.24) imply that if policymakers are willing to accept ever-increasing inflation, they can push output permanently above its natural rate. But the same arguments that Friedman and Phelps make against a permanent output-inflation tradeoff imply that if policymakers attempt to pursue this strategy, workers and firms will eventually stop following (6.23)–(6.24) and will adjust their behavior to account for the increases in inflation they know are going to occur; as a result, output will return to its natural rate.

　In his original presentation of the natural-rate hypothesis, Friedman discussed another, more realistic, example of how the behavior of core inflation may depend on the environment: how rapidly core inflation adjusts to changes in inflation is likely to depend on how long-lasting actual movements in inflation typically are. If this is right, then in a situation like the one that Phillips studied, where there are many transitory movements in inflation, core inflation will vary little; the data will therefore suggest a stable relationship between output and inflation. But in a setting like the United States in the 1970s and 1980s, where there are sustained periods of high and of low inflation, core inflation will vary more, and thus there will be no consistent link between output and the level of inflation.

　Carrying these criticisms of (6.23)–(6.24) to their logical extreme would suggest that we replace core inflation in (6.23) with expected inflation:

$$\pi_t=\pi^e_t+\lambda\left(\ln Y_t-\ln\overline{Y}_t\right)+\varepsilon^S_t,\tag{6.25}$$

　where $\pi^e_t$ is expected inflation. This formulation captures the ideas in the previous examples. For example, (6.25) implies that unless expectations are grossly irrational, no policy can permanently raise output above its natural rate, since that requires that workers' and firms' forecasts of inflation are always too low. Similarly, since expectations of future inflation respond less to current inflation when movements in inflation tend to be shorter-lived, (6.25) is consistent with Friedman's example of how the output-inflation relationship is likely to vary with the behavior of actual inflation.

　Nonetheless, practical modern formulations of pricing behavior generally do not use the model of supply in (6.25). The central reason is that, as we will see in Section 6.9, if one assumes that price- and wage-setters are rational in forming their expectations, then (6.25) has strong implications—implications that do not appear to be supported by the data. Alternatively, if one assumes that workers and firms do not form their expectations rationally, one is resting the theory on irrationality.

　A natural compromise between the models of core inflation in (6.24) and in (6.25) is to assume that core inflation is a weighted average of past inflation and expected inflation. With this assumption, we have a hybrid Phillips curve:

$$\pi_t=\phi\pi^e_t+(1-\phi)\pi_{t-1}+\lambda\left(\ln Y_t-\ln\overline{Y}_t\right)+\varepsilon^S_t,\quad 0\leq\phi\leq1.\tag{6.26}$$

　As long as $\phi$ is strictly less than 1, there is some inertia in wage and price inflation. That is, there is some link between past and future inflation beyond effects operating through expectations. We will return to this issue in the next chapter. There we will encounter specifications for inflation behavior firmly grounded in microeconomic assumptions, including a purely forward-looking one—the new Keynesian Phillips curve.

### Aggregate Demand, Aggregate Supply, and the AS-AD Diagram

Our simple formulation of the demand side of the economy in Section 6.1 had two elements: the new Keynesian IS curve, $\ln Y_t=a+E[\ln Y_{t+1}]-(r_t/\theta)$ (equation [6.8]), and the LM curve, $M_t/P_t=Y_t^{\theta/\chi}[(1+i_t)/i_t]^{1/\chi}$ (equation [6.11]). Coupled with the assumption that $M_t$ was set exogenously by the central bank, these equations led to the IS-LM diagram in $(Y,r)$ space (Figure 6.1).

　Unfortunately, however, both curves are problematic in practical applications. Consider first the LM curve. There are two major difficulties. One is that the model becomes much more complicated once we relax Section 6.1's assumption that prices are permanently fixed; changes in either $P_t$ or $\pi^e_t$ shift the LM curve in $(Y,r)$ space. The other is that modern central banks largely ignore the money supply in determining policy.

　An approach that avoids these difficulties is to assume that the central bank conducts policy in terms of a rule for the interest rate (Taylor, 1993; Bryant, Hooper, and Mann, 1993). We will discuss such interest-rate rules extensively in our examination of monetary policy in Chapter 12. For now, however, we simply assume that the central bank conducts policy so as to make the real interest rate an increasing function of the gap between actual and potential output and of inflation:

$$r_t=r\left(\ln Y_t-\ln\overline{Y}_t,\pi_t\right),\quad r_1(\bullet)>0,\ r_2(\bullet)>0.\tag{6.27}$$

　The way the central bank carries out this policy is by adjusting the money supply to make equation (6.27) hold. That is, it sets the money supply at $\overline{M}_t$ so that the money market equilibrium condition, which we can write as $M_t/P_t=Y_t^{\theta/\chi}[(1+r_t+\pi^e_t)/(r_t+\pi^e_t)]^{1/\chi}$, yields the value of $r_t$ that satisfies (6.27). For most purposes, however, we can neglect the money market and work directly with (6.27).

　The central bank's interest-rate rule, (6.27), directly implies an upward-sloping relationship between $Y_t$ and $r_t$ (for a given value of $\pi_t$). This relationship is known as the *MP curve*. The assumption that the central bank follows an interest-rate rule causes it to take the place of the LM curve.

　Now consider the new Keynesian IS curve, (6.8). The qualitative ideas that it captures are appealing and useful: increases in the real interest rate reduce current demand for goods, and increases in expected future income raise current demand. At the same time, as we will see in Chapter 8, the evidence does not support the assumption underlying the curve that households optimize fully over long horizons subject only to a lifetime budget constraint. In addition, we will see in Section 7.8 that equation (6.8) can lead to very unrealistic macroeconomic predictions.

　Thus, while the new Keynesian IS curve remains a common benchmark, there are reasons to consider alternatives. One possibility is to drop the expected income term altogether and work with the traditional IS curve, (6.9). But the assumption that current demand is completely unresponsive to expectations of future income is at least as problematic as the assumption that it moves one-for-one with those expectations. An obvious compromise is to assume a coefficient on future income that is positive but less than 1:

$$\ln Y_t=\alpha+\phi E[\ln Y_{t+1}]-\frac{1}{\theta}r_t,\quad 0<\phi<1.\tag{6.28}$$

　Equation (6.28) is analogous to the hybrid Phillips curve of equation (6.26); it is therefore known as the hybrid or discounted IS curve (McKay, Nakamura, and Steinsson, 2016; Gabaix, 2017).

　Unfortunately, however, the hybrid IS curve also has disadvantages: the microeconomic assumptions that give rise to it are artificial, and it has the strong implication that the response of current demand to news about income $n$ periods in the future declines exponentially in $n$. A different compromise between the new Keynesian and traditional IS curves is to assume that some fraction of households are full intertemporal optimizers, while the remainder simply consume their current income, perhaps because they are liquidity constrained or because they follow a rule of thumb (for example, Campbell and Mankiw, 1989; Galí, López-Salido, and Vallés, 2007). This assumption does not lead to a closed-form expression for the IS relationship. But because it is based on a simple and appealing story, it is often used in larger-scale microeconomically founded macroeconomic models.

　When the demand side of the economy is described by an MP curve and any of these various IS curves, the two curves determine output and the real interest rate for a given value of inflation. They are shown in Figure 6.8. The determination of output and inflation can then be described by two curves in output-inflation space, an upward-sloping aggregate supply (AS) curve and a downward-sloping aggregate demand (AD) curve. The AS curve follows directly from (6.23), $\pi_t=\pi^{\ast}_t+\lambda(\ln Y_t-\ln\overline{Y}_t)+\varepsilon^S_t$. The AD curve comes from the IS and MP curves. To see this, consider a rise in inflation. Since $\pi$ does not enter any of the versions of the IS equation, the IS curve in Figure 6.8 is unaffected. But since the monetary-policy rule, $r=r(\ln Y-\ln\overline{Y},\pi)$, is increasing in $\pi$, the rise in inflation increases the real interest rate the central bank sets at a given level of output. That is, the MP curve shifts up. As a result, $r$ rises and $Y$ falls. Thus the level of output at the intersection of the IS and MP curves is a decreasing function of inflation. The AS and AD curves are shown in Figure 6.9.

![FIGURE 6.8](../images/chapter6/fig6-8-is-mp-diagram.png)

*FIGURE 6.8　The IS-MP diagram*

![FIGURE 6.9](../images/chapter6/fig6-9-as-ad-diagram.png)

*FIGURE 6.9　The AS-AD diagram*

### Some Useful Cases

As we have discussed, the setup we have been considering comes in various forms: there are different versions of the IS curve and more than one way of modeling core inflation. Different versions of the model need to be analyzed in different ways. Here we consider two specific versions.

　A version that is extremely tractable assumes that core inflation, $\pi^{\ast}_t$, is given by lagged inflation, $\pi_{t-1}$, as in (6.24), and that the IS curve is the traditional one where expected future output does not enter, (6.9). In this case, there is no need to make assumptions about the functional forms of the relationships; shocks to any of the equations can be considered without making assumptions about the processes followed by the shocks; and the analysis can be done graphically. For these reasons, this approach is often useful and is the standard approach in undergraduate teaching.

　As noted above, however, the complete absence of expected future income from the traditional IS curve is an extreme assumption: if households are able to optimize intertemporally at all, expectations of future income affect demand today. If we combine an IS curve with a forward-looking element with an AS curve with a backward-looking one, however, analyzing the model is much more complicated. Thus to provide a sense of the implications of incorporating a forward-looking element in the IS curve, here we consider only a specific, simplified version of the model.[12] First, we assume the IS curve takes the new Keynesian form, so the coefficient on expected future income is 1. Second, we assume the monetary-policy rule depends only on output and not on inflation; this assumption eliminates the backward-looking element of output behavior. Third, we assume the only shocks are to the IS curve, and that the shocks follow a first-order autoregressive process. And finally, we make several minor assumptions to simplify the notation and presentation: $\ln\overline{Y}_t$ is zero for all $t$, the MP equation is linear, the constant terms in the MP and IS equations are zero, and $y_t$ denotes $\ln Y_t$.

　These assumptions give us the system:

$$\pi_t=\pi_{t-1}+\lambda y_t,\quad\lambda>0,\tag{6.29}$$

$$r_t=by_t,\quad b>0,\tag{6.30}$$

$$y_t=E_t[y_{t+1}]-\frac{1}{\theta}r_t+u^{IS}_t,\quad\theta>0,\tag{6.31}$$

$$u^{IS}_t=\rho_{IS}u^{IS}_{t-1}+e^{IS}_t,\quad -1<\rho_{IS}<1,\tag{6.32}$$

　where $e^{IS}$ is white noise. Equation (6.29) is the AS curve, (6.30) is the MP curve, (6.31) is the IS curve, and (6.32) describes the behavior of the IS shocks.

> **[Note 12]**　Section 7.8 develops a micro-founded version of a model with an IS relationship, an AS relationship, and an interest-rate rule that is purely forward-looking.

　We can combine (6.30) and (6.31) and use straightforward algebra to solve for $y_t$ in terms of $u^{IS}_t$ and $E_t[y_{t+1}]$:

$$\begin{aligned}y_t&=\frac{\theta}{\theta+b}E_t[y_{t+1}]+\frac{\theta}{\theta+b}u^{IS}_t\\&\equiv\phi E_t[y_{t+1}]+\phi u^{IS}_t,\end{aligned}\tag{6.33}$$

　where $\phi\equiv\theta/(\theta+b)$. Note that our assumptions imply $0<\phi<1$.

　Equation (6.33) poses a challenge: it expresses $y$ in terms of not just the disturbance, $u^{IS}_t$, but the expectation of the future value of an endogenous variable, $E_t[y_{t+1}]$. Thus it is not immediately clear how to trace out the effect of a shock. To address this problem, note that (6.33) holds in all future periods:

$$y_{t+j}=\phi E_{t+j}[y_{t+j+1}]+\phi u^{IS}_{t+j}\quad\text{for }j=1,2,3,\ldots\tag{6.34}$$

　Taking expectations of both sides of (6.34) as of time $t$ implies

$$E_t[y_{t+j}]=\phi E_t[y_{t+j+1}]+\phi\rho^j_{IS}u^{IS}_t.\tag{6.35}$$

　Equation (6.35) uses the fact that $E_t[E_{t+j}[y_{t+j+1}]]$ is simply $E_t[y_{t+j+1}]$; otherwise agents would be expecting to revise their estimate of $y_{t+j+1}$ either up or down, which would imply that their original estimate was not rational. The fact that the current expectation of a future expectation of a variable equals the current expectation of the variable is known as the law of iterated projections.

　We can now iterate (6.33) forward. That is, we first express $E_t[y_{t+1}]$ in terms of $E_t[y_{t+2}]$ and $E_t[u^{IS}_{t+1}]$; we then express $E_t[y_{t+2}]$ in terms of $E_t[y_{t+3}]$ and $E_t[u^{IS}_{t+2}]$; and so on. Doing this gives us:

$$\begin{aligned}y_t&=\phi u^{IS}_t+\phi\left(\phi E_t[y_{t+2}]+\phi\rho_{IS}u^{IS}_t\right)\\&=\phi u^{IS}_t+\phi^2\rho_{IS}u^{IS}_t+\phi^2\left(\phi E_t[y_{t+3}]+\phi\rho^2_{IS}u^{IS}_t\right)\\&=\cdots\\&=\left(\phi+\phi^2\rho_{IS}+\phi^3\rho^2_{IS}+\cdots\right)u^{IS}_t+\lim_{n\to\infty}\phi^nE_t[y_{t+n}]\\&=\frac{\phi}{1-\phi\rho_{IS}}u^{IS}_t+\lim_{n\to\infty}\phi^nE_t[y_{t+n}].\end{aligned}\tag{6.36}$$

　If we assume that $\lim_{n\to\infty}\phi^nE_t[y_{t+n}]$ converges to zero (an issue that we will return to in a moment) and substitute back in for $\phi$, we obtain

$$y_t=\frac{\theta}{\theta+b-\theta\rho_{IS}}u^{IS}_t.\tag{6.37}$$

　This expression shows how various forces influence how shocks to demand affect output. For example, a more aggressive monetary-policy response to output movements (that is, a higher value of $b$) dampens the effects of shocks to the IS curve.

　Observe that in the absence of the forward-looking aspect of the IS curve (that is, if the IS equation is just $y_t=-(1/\theta)r_t+u^{IS}_t$), output is $[\theta/(\theta+b)]u^{IS}_t$. Equation (6.37) shows that accounting for forward-looking behavior raises the coefficient on $u^{IS}_t$ as long as $\rho_{IS}>0$. That is, forward-looking consumption behavior magnifies the effects of persistent shocks to demand.

　Equation (6.37) for output and the AS equation, (6.29), imply that inflation is given by

$$\pi_t=\pi_{t-1}+\frac{\theta\lambda}{\theta+b-\theta\rho_{IS}}u^{IS}_t.\tag{6.38}$$

　Because there is no feedback from inflation to the real interest rate, there is no force acting to stabilize inflation. Indeed, if the shocks to the IS curve are positively serially correlated, the change in inflation is positively serially correlated.

　The solution for $y_t$ in (6.36) includes the term $\lim_{n\to\infty}\phi^nE_t[y_{t+n}]$, which thus far we have been assuming converges to zero. Since $\phi$ is less than one, this term could fail to converge only if $E_t[y_{t+n}]$ diverged. That is, agents would have to expect $y$ to diverge, which cannot happen. Thus assuming $\lim_{n\to\infty}\phi^nE_t[y_{t+n}]=0$ is appropriate.

　One other aspect of this example is worth noting. Suppose $\phi>1$ but $\phi\rho_{IS}<1$. $\phi>1$ could arise if the central bank followed the perverse policy of cutting the real interest rate in response to increases in output (so that $b$ was negative). With $\phi\rho_{IS}<1$, the sum in equation (6.36) still converges, and so that expression is still correct. And if (6.37) holds, $\lim_{n\to\infty}\phi^nE_t[y_{t+n}]$ equals $\lim_{n\to\infty}\phi^n\rho^n_{IS}[\theta/(\theta+b-\theta\rho_{IS})]u^{IS}_t$, which is zero. That is, although one might expect $\phi>1$ to generate instability, the conventional solution to the model still carries over to this case as long as $\phi\rho_{IS}<1$.

　Interestingly, however, this is now no longer the only solution. If $\phi$ exceeds one, then $\lim_{n\to\infty}\phi^nE_t[y_{t+n}]$ can differ from zero without $E_t[y_{t+n}]$ diverging. As a result, there can be spontaneous, self-fulfilling changes in the path of output. To see this, suppose that $u^{IS}_t=0$ for all $t$ and that initially $y_t=0$ for all $t$. Now suppose that in some period, which we will call period 0, $y$ rises by some amount $X$ not because of a change in tastes, government purchases, or some other external influence (that is, not because of a nonzero realization of $u^{IS}_0$), but simply because a change in agents' beliefs about the equilibrium path of the economy. If agents' expectation of $y_t$ is $X/\phi^t$ for $t\geq0$, they will act in ways that make their expectations correct. That is, this change can be self-fulfilling.

　When the economy has multiple equilibria in this way, the solution without spontaneous, self-fulfilling output movements is known as the *fundamental* solution. Solutions with self-fulfilling output movements are known as *sunspot* solutions. Although here the assumption that leads to the possibility of a sunspot solution is contrived, there are many models where this possibility arises naturally. We will therefore return to the general issue of self-fulfilling equilibria in Section 6.8, and to sunspot solutions in a model similar in spirit to this one in Section 12.5.[13]

> **[Note 13]**　For more on the model of this section, see Problems 6.8–6.9. For more on the solutions of linear models with expectations of future variables, see Blanchard and Kahn (1980).

## Part B　Microeconomic Foundations of Incomplete Nominal Adjustment

Some type of incomplete nominal adjustment appears essential to understanding why monetary changes have real effects. This part of the chapter therefore examines the question of what might give rise to incomplete nominal adjustment.

　The fact that what is needed is a nominal imperfection has an important implication. Individuals care mainly about real prices and quantities: real wages, hours of work, real consumption levels, and the like. Nominal magnitudes matter to them only in ways that are minor and easily overcome. Prices and wages are quoted in nominal terms, but it costs little to change (or index) them. Individuals are not fully informed about the aggregate price level, but they can obtain accurate information at little cost. Debt contracts are usually specified in nominal terms, but they too could be indexed with little difficulty. And individuals hold modest amounts of currency, which is denominated in nominal terms, but they can change their holdings easily. There is no way in which nominal magnitudes are of great direct importance to individuals.

　This discussion suggests that nominal frictions that are small at the microeconomic level somehow have a large effect on the macroeconomy. Much of the research on the microeconomic foundations of nominal rigidity is devoted to addressing the questions of whether this can plausibly be the case and of what conditions are needed for this to be true.[14]

> **[Note 14]**　The seminal papers are Mankiw (1985) and Akerlof and Yellen (1985). See also Rotemberg (1982).

　Most of this part of the chapter addresses these questions for a specific view about the nominal imperfection. In particular, we focus on a static model where firms face a *menu cost* of price adjustment—a small fixed cost of changing a nominal price. (The standard example is the cost incurred by a restaurant in printing new menus—hence the name.) The goal is to characterize the microeconomic conditions that cause menu costs to lead to significant nominal stickiness in response to a one-time monetary shock. Section 6.9 considers the case where the nominal imperfection is instead lack of complete information about the aggregate price level and briefly discusses other possible sources of incomplete nominal adjustment. We will see that the same fundamental issues that arise with menu costs also arise with other nominal imperfections.

　Our goal in this chapter is not to try to construct an even remotely realistic macroeconomic model. For that reason, the models we will consider are very simple. The next chapter will begin to make the models more realistic and useful in practical applications.

## 6.5　A Model of Imperfect Competition and Price-Setting

Before turning to menu costs and the effects of monetary shocks, we first examine an economy of imperfectly competitive price-setters with complete price flexibility. There are two reasons for analyzing this model. First, as we will see, imperfect competition alone has interesting macroeconomic consequences. Second, the models in the rest of the chapter are concerned with the causes and effects of barriers to price adjustment. To address these issues, we will need a model that shows us what prices firms would choose in the absence of barriers to adjustment and what happens when prices depart from those levels.

### Assumptions

There is a continuum of differentiated goods indexed by $i\in[0,1]$. Each good is produced by a single firm with monopoly rights to the production of the good. Firm i's production function is just

$$Y_i=L_i,\tag{6.39}$$

where $L_i$ is the amount of labor it hires and $Y_i$ is its output. Firms hire labor in a perfectly competitive labor market and sell output in imperfectly competitive goods markets. In this section, firms can set their prices freely. They are owned by the households, and so any profits they earn accrue to the households. As in the model of Section 6.1, we normalize the number of households to 1.

　The utility of the representative household depends positively on its consumption and negatively on the amount of labor it supplies. It takes the form

$$U=C-\frac{1}{\gamma}L^{\gamma},\quad\gamma>1.\tag{6.40}$$

Crucially, $C$ is not the household's total consumption of all goods. If it were, goods would be perfect substitutes for one another, and so firms would not have market power. Instead, it is an index of the household's consumption of the individual goods. It takes the constant-elasticity-of-substitution form

$$C=\left[\int_{i=0}^{1}C_i^{(\eta-1)/\eta}di\right]^{\eta/(\eta-1)},\quad\eta>1.\tag{6.41}$$

This formulation, which parallels the production function in the Romer model of endogenous technological change in Section 3.5, is due to Dixit and Stiglitz (1977). Note that it has the convenient feature that if all the $C_i$'s are equal, $C$ equals the common level of the $C_i$'s. The assumption that $\eta>1$ implies that the elasticity of demand for each good is greater than 1, and thus that profit-maximizing prices are not infinite.

　As in the model in Section 6.1, investment, government purchases, and international trade are absent from the model. We will therefore use $C$ as our measure of output in this economy:

$$Y\equiv C.\tag{6.42}$$

　Households choose their labor supply and their purchases of the consumption goods to maximize their utility, taking as given the wage, prices of goods, and profits from firms. Firms choose their prices and the amounts of labor to hire to maximize profits, taking the wage and the demand curves for their goods as given.

　Finally, to be able to analyze the effects of monetary changes and other shifts in aggregate demand, we need to add an aggregate demand side to the model. We do this in the simplest possible way by assuming

$$Y=\frac{M}{P}.\tag{6.43}$$

There are various interpretations of (6.43). The simplest, and most appropriate for our purposes, is that it is just a shortcut approach to modeling aggregate demand. Equation (6.43) implies an inverse relationship between the price level and output, which is the essential feature of aggregate demand. Since our focus is on the supply side of the economy, there is little point in modeling aggregate demand more fully. Under this interpretation, $M$ should be thought of as a generic variable affecting aggregate demand rather than as money.

　It is also possible to derive (6.43) from more complete models. We could introduce real money balances to the utility function along the lines of Section 6.1. With an appropriate specification, this gives rise to (6.43). Rotemberg (1987) derives (6.43) from a *cash-in-advance constraint*. Finally, Woodford (2003) observes that (6.43) arises if the central bank conducts monetary policy to achieve a target level of nominal GDP.

　Under the money-in-the-utility function and cash-in-advance-constraint interpretations of (6.43), it is natural to think of $M$ as literally money. In this case the right-hand side should be modified to $MV/P$, where $V$ captures aggregate demand disturbances other than shifts in money supply. Under Woodford's interpretation, in contrast, $M$ is the central bank's target level of nominal GDP.

### Household Behavior

In analyzing households' behavior, it is easiest to start by considering how they allocate their consumption spending among the different goods. Consider a household that spends $S$. The Lagrangian for its utility-maximization problem is

$$\mathcal{L}=\left[\int_{i=0}^{1}C_i^{(\eta-1)/\eta}di\right]^{\eta/(\eta-1)}+\lambda\left[S-\int_{i=0}^{1}P_iC_idi\right].\tag{6.44}$$

The first-order condition for $C_i$ is

$$\frac{\eta}{\eta-1}\left[\int_{j=0}^{1}C_j^{(\eta-1)/\eta}dj\right]^{1/(\eta-1)}\frac{\eta-1}{\eta}C_i^{-1/\eta}=\lambda P_i.\tag{6.45}$$

The only terms in (6.45) that depend on $i$ are $C_i^{-1/\eta}$ and $P_i$. Thus, $C_i$ must take the form

$$C_i=AP_i^{-\eta}.\tag{6.46}$$

To find $A$ in terms of the variables the household takes as given, substitute (6.46) into the budget constraint, $\int_{i=0}^{1}P_iC_idi=S$, and then solve for $A$. This yields

$$A=\frac{S}{\int_{j=0}^{1}P_j^{1-\eta}dj}.\tag{6.47}$$

Substituting this result into expression (6.46) for the $C_i$'s and then into the definition of $C$ in (6.41) gives us

$$\begin{aligned}C&=\left[\int_{i=0}^{1}\left(\frac{S}{\int_{j=0}^{1}P_j^{1-\eta}dj}P_i^{-\eta}\right)^{(\eta-1)/\eta}di\right]^{\eta/(\eta-1)}\\&=\frac{S}{\int_{j=0}^{1}P_j^{1-\eta}dj}\left(\int_{i=0}^{1}P_i^{1-\eta}di\right)^{\eta/(\eta-1)}\\&=\frac{S}{\left(\int_{i=0}^{1}P_i^{1-\eta}di\right)^{1/(1-\eta)}}.\end{aligned}\tag{6.48}$$

Equation (6.48) tells us that when households allocate their spending across goods optimally, the cost of obtaining one unit of $C$ is $\left(\int_{i=0}^{1}P_i^{1-\eta}di\right)^{1/(1-\eta)}$. That is, the price index corresponding to the utility function (6.41) is

$$P=\left(\int_{i=0}^{1}P_i^{1-\eta}di\right)^{1/(1-\eta)}.\tag{6.49}$$

Note that the index has the attractive feature that if all the $P_i$'s are equal, the index equals the common level of the $P_i$'s.

　Finally, expressions (6.46), (6.47), and (6.49) imply

$$\begin{aligned}C_i&=\left(\frac{P_i}{P}\right)^{-\eta}\frac{S}{P}\\&=\left(\frac{P_i}{P}\right)^{-\eta}C.\end{aligned}\tag{6.50}$$

Thus the elasticity of demand for each individual good is $\eta$.

　The household's only other choice variable is its labor supply. Its spending equals $WL+R$, where $W$ is the wage and $R$ is its profit income, and so its consumption is $(WL+R)/P$. Its problem for choosing $L$ is therefore

$$\underset{L}{\max}\ \frac{WL+R}{P}-\frac{1}{\gamma}L^{\gamma}.\tag{6.51}$$

The first-order condition for $L$ is

$$\frac{W}{P}-L^{\gamma-1}=0,\tag{6.52}$$

which implies

$$L=\left(\frac{W}{P}\right)^{1/(\gamma-1)}.\tag{6.53}$$

Thus labor supply is an increasing function of the real wage, with an elasticity of $1/(\gamma-1)$.

　Since all households are the same and we have normalized the number of households to one, equation (6.53) describes not just $L$ for a representative household, but the aggregate value of $L$.

### Firm Behavior

The real profits of the monopolistic producer of good $i$ are its real revenues minus its real costs:

$$\frac{R_i}{P}=\frac{P_i}{P}Y_i-\frac{W}{P}L_i.\tag{6.54}$$

The production function, (6.39), implies $L_i=Y_i$, and the demand function, (6.50), implies $Y_i=(P_i/P)^{-\eta}Y$. (Recall that $Y=C$ and that the amount of good $i$ produced must equal the amount consumed.) Substituting these expressions into (6.54) implies

$$\frac{R_i}{P}=\left(\frac{P_i}{P}\right)^{1-\eta}Y-\frac{W}{P}\left(\frac{P_i}{P}\right)^{-\eta}Y.\tag{6.55}$$

The first-order condition for $P_i/P$ is

$$(1-\eta)\left(\frac{P_i}{P}\right)^{-\eta}Y+\eta\frac{W}{P}\left(\frac{P_i}{P}\right)^{-\eta-1}Y=0.\tag{6.56}$$

To solve this expression for $P_i/P$, divide both sides by $Y$ and by $(P_i/P)^{-\eta}$. Solving for $P_i/P$ then yields

$$\frac{P_i}{P}=\frac{\eta}{\eta-1}\frac{W}{P}.\tag{6.57}$$

That is, we get the standard result that a producer with market power sets price as a markup over marginal cost, with the size of the markup determined by the elasticity of demand.

### Equilibrium

Because the model is symmetric, its equilibrium is also symmetric. As described above, all households supply the same amount of labor and have the same demand curves. Similarly, the fact that all firms face the same demand curve and the same real wage implies that they all charge the same amount and produce the same amount. And since the production of each good is the same, the measure of aggregate output, $Y$, is just this common level of output. Finally, since the production function is one-for-one, this in turn equals the common level of labor supply. That is, in equilibrium $Y=C=L$.

　We can use (6.52) or (6.53) to express the real wage as a function of output:

$$\frac{W}{P}=Y^{\gamma-1}.\tag{6.58}$$

Substituting this expression into the price equation, (6.57), yields an expression for each producer's desired relative price as a function of aggregate output:

$$\frac{P_i^{\ast}}{P}=\frac{\eta}{\eta-1}Y^{\gamma-1}.\tag{6.59}$$

For future reference, it is useful to write this expression in logarithms:

$$\begin{aligned}p_i^{\ast}-p&=\ln\frac{\eta}{\eta-1}+(\gamma-1)y\\&\equiv c+\phi y,\end{aligned}\tag{6.60}$$

where lowercase letters denote the logs of the corresponding uppercase variables.

　We know that each producer charges the same price, and that the price index, $P$, equals this common price. Equilibrium therefore requires that each producer, taking $P$ as given, sets his or her own price equal to $P$; that is, each producer's desired relative price must equal 1. From (6.59), this condition is $[\eta/(\eta-1)]Y^{\gamma-1}=1$, or

$$Y=\left(\frac{\eta-1}{\eta}\right)^{1/(\gamma-1)}.\tag{6.61}$$

This is the equilibrium level of output.

　Finally, we can use the aggregate demand equation, $Y=M/P$, to find the equilibrium price level:

$$\begin{aligned}P&=\frac{M}{Y}\\&=\frac{M}{\left(\frac{\eta-1}{\eta}\right)^{1/(\gamma-1)}}.\end{aligned}\tag{6.62}$$

### Implications

When producers have market power, they produce less than the socially optimal amount. To see this, note that in a symmetric allocation each individual supplies some amount $\overline{L}$ of labor, and production of each good and each individual's consumption equal that $\overline{L}$. Thus the problem of finding the best symmetric allocation reduces to choosing $\overline{L}$ to maximize $\overline{L}-(1/\gamma)\overline{L}^{\gamma}$. The solution is simply $\overline{L}=1$. As (6.61) shows, equilibrium output is less than this. Intuitively, the fact that producers face downward-sloping demand curves means that the marginal revenue product of labor is less than its marginal product. As a result, the real wage is less than the marginal product of labor: from (6.57) (and the fact that each $P_i$ equals $P$ in equilibrium), the real wage is $(\eta-1)/\eta$; the marginal product of labor, in contrast, is 1. This reduces the quantity of labor supplied, and thus causes equilibrium output to be less than optimal. From (6.61), equilibrium output is $[(\eta-1)/\eta]^{1/(\gamma-1)}$. Thus the gap between the equilibrium and optimal levels of output is greater when producers have more market power (that is, when $\eta$ is lower) and when labor supply is more responsive to the real wage (that is, when $\gamma$ is lower).

　The fact that equilibrium output is inefficiently low under imperfect competition has important implications for fluctuations. To begin with, it implies that recessions and booms have asymmetric effects on welfare (Mankiw, 1985). In practice, periods when output is unusually high are viewed as good times, and periods when output is unusually low are viewed as bad times. But think about an economy where fluctuations arise from incomplete nominal adjustment in the face of monetary shocks. If the equilibrium in the absence of shocks is optimal, both times of high output and times of low output are departures from the optimum, and thus both are undesirable. But if equilibrium output is less than optimal, a boom brings output closer to the social optimum, whereas a recession pushes it farther away.

　In addition, the gap between equilibrium and optimal output implies that pricing decisions have externalities. Suppose the economy is initially in equilibrium, and consider the effects of a marginal reduction in all prices. $M/P$ rises, and so aggregate output rises. This potentially affects welfare through two channels. First, the real wage increases (see [6.58]). Since households employ the same amount of labor in their capacity as owners of the firms as they supply to the labor market, at the margin this increase does not affect welfare. Second, because aggregate output increases, the demand curve for each good, $Y(P_i/P)^{-\eta}$, shifts out. Since firms are selling at prices that exceed marginal costs, this change raises profits, and so increases households' welfare. Thus under imperfect competition, pricing decisions have externalities, and those externalities operate through the overall demand for goods. This externality is often referred to as an *aggregate demand externality* (Blanchard and Kiyotaki, 1987).

　The final implication of this analysis is that imperfect competition alone does not imply monetary nonneutrality. A change in the money stock leads to proportional changes in the nominal wage and all nominal prices; output and the real wage are unchanged (see [6.61] and [6.62]).

　Finally, since a pricing equation of the form (6.60) is important in later sections, it is worth noting that the basic idea captured by the equation is much more general than the specific model of price-setters' desired prices we are considering here. Equation (6.60) states that $p_i^{\ast}-p$ takes the form $c+\phi y$. That is, it states that a price-setter's optimal relative price is increasing in aggregate output. In the particular model we are considering, this arises from increases in the prevailing real wage when output rises. But in a more general setting, it can also arise from increases in the costs of other inputs, from diminishing returns, or from costs of adjusting output.

　The fact that price-setters' desired real prices are increasing in aggregate output is necessary for the flexible-price equilibrium to be stable. To see this, note that we can use the fact that $y=m-p$ to rewrite (6.60) as

$$p_i^{\ast}=c+(1-\phi)p+\phi m.\tag{6.63}$$

If $\phi$ is negative, an increase in the price level raises each price-setter's desired price more than one-for-one. This means that if $p$ is above the level that causes individuals to charge a relative price of 1, each individual wants to charge more than the prevailing price level; and if $p$ is below its equilibrium value, each individual wants to charge less than the prevailing price level. Thus if $\phi$ is negative, the flexible-price equilibrium is unstable. We will return to this issue in Section 6.8.

## 6.6　Are Small Frictions Enough?

### General Considerations

Consider an economy, such as that of the previous section, consisting of many price-setting firms. Assume that it is initially at its flexible-price equilibrium. That is, each firm's price is such that if aggregate demand is at its expected level, marginal revenue equals marginal cost. After prices are set, aggregate demand is determined; at this point each firm can change its price by paying a menu cost. For simplicity, prices are assumed to be set afresh at the start of each period. This means that we can consider a single period in isolation. It also means that if a firm pays the menu cost, it sets its price to the new profit-maximizing level.

　We want to know when firms change their prices in response to a departure of aggregate demand from its expected level. For concreteness, suppose that demand is less than expected. Since the economy is large, each firm takes other firms' actions as given. Constant nominal prices are thus an equilibrium if, when all other firms hold their prices fixed, the maximum gain to a representative firm from changing its price is less than the menu cost of price adjustment.[15]

> **[Note 15]**　The condition for price adjustment by all firms to be an equilibrium is not simply the reverse of this. As a result, there can be cases when both price adjustment and unchanged prices are equilibria. See Problem 6.11.

　To see the general issue involved, consider the marginal revenue–marginal cost diagram in Figure 6.10. The economy begins in equilibrium; thus the representative firm is producing at the point where marginal cost equals marginal revenue (Point A in the diagram). A fall in aggregate demand with other prices unchanged reduces aggregate output, and thus shifts the demand curve that the firm faces to the left—at a given price, demand for the firm's product is lower. Thus the marginal revenue curve shifts in. If the firm does not change its price, its output is determined by demand at the existing price (Point B). At this level of output, marginal revenue exceeds marginal cost, and so the firm has some incentive to lower its price and raise output.[16] If the firm changes its price, it produces at the point where marginal cost and marginal revenue are equal (Point C). The area of the shaded triangle in the diagram shows the additional profits to be gained from reducing price and increasing quantity produced. For the firm to be willing to hold its price fixed, the area of the triangle must be small.

> **[Note 16]**　The fall in aggregate output is likely to reduce the prevailing wage, and therefore to shift the marginal cost curve down. For simplicity, this effect is not shown in the figure.

![FIGURE 6.10](../images/chapter6/fig6-10-firm-incentive-menu-cost.png)

*FIGURE 6.10　A representative firm's incentive to change its price in response to a fall in aggregate output*

　The diagram reveals a crucial point: the firm's incentive to reduce its price may be small even if it is harmed greatly by the fall in demand. The firm would prefer to face the original, higher demand curve, but of course it can only choose a point on the new demand curve. This is an example of the aggregate demand externality described above: the representative firm is harmed by other firms' failure to cut their prices in the face of the fall in the money supply, just as it is harmed in the model of the previous section by a decision by all firms to raise their prices. As a result, the firm may find that the gain from reducing its price is small even if the shift in its demand curve is large. Thus there is no contradiction between the view that recessions have large costs and the hypothesis that they are caused by falls in aggregate demand and small barriers to price adjustment.

　It is not possible, however, to proceed further using a purely diagrammatic analysis. To answer the question of whether the firm's incentive to change its price is likely to be more or less than the menu cost for plausible cases, we must turn to a specific model and find the incentive for price adjustment for reasonable parameter values.

### A Quantitative Example

Consider the model of imperfect competition in Section 6.5. Firm *i*'s real profits equal the quantity sold, $Y(P_i/P)^{-\eta}$, times price minus cost, $(P_i/P)-(W/P)$ (see [6.54]). In addition, labor-market equilibrium requires that the real wage equals $Y^{1/\nu}$, where $\nu\equiv1/(\gamma-1)$ is the elasticity of labor supply (see [6.58]). Thus the firm's profits are

$$\begin{aligned}\pi_i&=Y\left(\frac{P_i}{P}\right)^{-\eta}\left(\frac{P_i}{P}-Y^{1/\nu}\right)\\&=\frac{M}{P}\left(\frac{P_i}{P}\right)^{1-\eta}-\left(\frac{M}{P}\right)^{(1+\nu)/\nu}\left(\frac{P_i}{P}\right)^{-\eta},\end{aligned}\tag{6.64}$$

where the second line uses the fact that $Y=M/P$. We know that the profit-maximizing real price in the absence of the menu cost is $\eta/(\eta-1)$ times marginal cost, or $[\eta/(\eta-1)](M/P)^{1/\nu}$ (see [6.59]). It follows that the equilibrium when prices are flexible occurs when $[\eta/(\eta-1)](M/P)^{1/\nu}=1$, or $M/P=[(\eta-1)/\eta]^{\nu}$ (see [6.61]).

　We want to find the condition for unchanged nominal prices to be a Nash equilibrium in the face of a departure of $M$ from its expected value. That is, we want to find the condition under which, if all other firms do not adjust their prices, a representative firm does not want to pay the menu cost and adjust its own price. This condition is $\pi_{\text{ADJ}}-\pi_{\text{FIXED}}<Z$, where $\pi_{\text{ADJ}}$ is the representative firm's profits if it adjusts its price to the new profit-maximizing level and other firms do not, $\pi_{\text{FIXED}}$ is its profits if no prices change, and $Z$ is the menu cost. Thus we need to find these two profit levels.

　Initially all firms are charging the same price, and by assumption, other firms do not change their prices. Thus if firm $i$ does not adjust its price, we have $P_i=P$. Substituting this into (6.64) yields

$$\pi_{\text{FIXED}}=\frac{M}{P}-\left(\frac{M}{P}\right)^{(1+\nu)/\nu}.\tag{6.65}$$

　If the firm does adjust its price, it sets it to the profit-maximizing value, $[\eta/(\eta-1)](M/P)^{1/\nu}$. Substituting this into (6.64) yields

$$\begin{aligned}\pi_{\text{ADJ}}&=\frac{M}{P}\left(\frac{\eta}{\eta-1}\right)^{1-\eta}\left(\frac{M}{P}\right)^{(1-\eta)/\nu}-\left(\frac{M}{P}\right)^{(1+\nu)/\nu}\left(\frac{\eta}{\eta-1}\right)^{-\eta}\left(\frac{M}{P}\right)^{-\eta/\nu}\\&=\frac{1}{\eta-1}\left(\frac{\eta}{\eta-1}\right)^{-\eta}\left(\frac{M}{P}\right)^{(1+\nu-\eta)/\nu}.\end{aligned}\tag{6.66}$$

It is straightforward to check that $\pi_{\text{ADJ}}$ and $\pi_{\text{FIXED}}$ are equal when $M/P$ equals its flexible-price equilibrium value, and that otherwise $\pi_{\text{ADJ}}$ is greater than $\pi_{\text{FIXED}}$.

　To find the firm's incentive to change its price, we need values for $\eta$ and $\nu$. Since labor supply appears relatively inelastic, consider $\nu=0.1$. Suppose also that $\eta=5$, which implies that price is 1.25 times marginal cost. These parameter values imply that the flexible-price level of output is $Y^{\text{EQ}}=[(\eta-1)/\eta]^{\nu}\simeq 0.978$. Now consider a firm's incentive to adjust its price in response to a 3 percent fall in $M$ with other prices unchanged. Substituting $\nu=0.1$, $\eta=5$, and $Y=0.97Y^{\text{EQ}}$ into (6.65) and (6.66) yields $\pi_{\text{ADJ}}-\pi_{\text{FIXED}}\simeq 0.253$.

　Since $Y^{\text{EQ}}$ is about 1, this calculation implies that the representative firm's incentive to pay the menu cost in response to a 3 percent change in output is about a quarter of revenue. No plausible cost of price adjustment can prevent firms from changing their prices in the face of this incentive. Thus, in this setting firms adjust their prices in the face of all but the smallest shocks, and money is virtually neutral.[17]

> **[Note 17]**　Although $\pi_{\text{ADJ}}-\pi_{\text{FIXED}}$ is sensitive to the values of $\nu$ and $\eta$, there are no remotely reasonable values that imply that the incentive for price adjustment is small. Consider, for example, $\eta=3$ (implying a markup of 50 percent) and $\nu=\frac{1}{3}$. Even with these extreme values, the incentive to pay the menu cost is 0.8 percent of the flexible-price level of revenue for a 3 percent fall in output, and 2.4 percent for a 5 percent fall. Even though these incentives are much smaller than those in the baseline calculation, they are still surely larger than the barriers to price adjustment for most firms.

　The source of the difficulty lies in the labor market. The labor market clears, and labor supply is relatively inelastic. Thus, as in Case 2 of Section 6.2, the real wage falls considerably when aggregate output falls. Producers' costs are therefore very low, and so they have a strong incentive to cut their prices and raise output. But this means that unchanged nominal prices cannot be an equilibrium.[18]

> **[Note 18]**　It is not possible to avoid the problem by assuming that the cost of adjustment applies to wages rather than prices, in the spirit of Case 1 of Section 6.2. With this assumption, the incentive to cut prices would indeed be low. But the incentive to cut wages would be high: firms (which could greatly reduce their labor costs) and workers (who could greatly increase their hours of work) would bid wages down.

## 6.7　Real Rigidity

### General Considerations

Consider again a firm that is deciding whether to change its price in the face of a fall in aggregate demand with other prices held fixed. Figure 6.11 shows the firm's profits as a function of its price. The fall in aggregate output affects this function in two ways. First, it shifts the profit function vertically. The fact that the demand for the firm's good falls tends to shift the function down. The fact that the real wage falls, on the other hand, tends to shift the function up. In the case shown in the figure, the net effect is a downward shift. As we discussed above, the firm cannot undo this change. Second, the firm's profit-maximizing price is less than before.[19] This the firm can do something about. If the firm does not pay the menu cost, its price remains the same, and so it is not charging the new profit-maximizing price. If the firm pays the menu cost, on the other hand, it can go to the peak of the new profit function.

> **[Note 19]**　This corresponds to the assumption that the profit-maximizing relative price is increasing in aggregate output; that is, it corresponds to the assumption that $\phi>0$ in the pricing equation, (6.60). As described in Section 6.5, this condition is needed for the equilibrium with flexible prices to be stable.

![FIGURE 6.11](../images/chapter6/fig6-11-profit-function-output-fall.png)

*FIGURE 6.11　The impact of a fall in aggregate output on the representative firm's profits as a function of its price*

　The firm's incentive to adjust its price is thus given by the distance AB in the diagram. This distance depends on two factors: the difference between the old and new profit-maximizing prices, and the curvature of the profit function. We consider each in turn.

　Since other firms' prices are unchanged, a change in the firm's nominal price is also a change in its real price. In addition, the fact that others' prices are unchanged means that the shift in aggregate demand changes aggregate output. Thus the difference between the firm's new and old profit-maximizing prices (distance CD in the figure) is determined by how the profit-maximizing real price depends on aggregate output: when the firm's profit-maximizing price is less responsive to aggregate output (holding the curvature of the profit function fixed), its incentive to adjust its price is smaller.

　A smaller responsiveness of profit-maximizing real prices to aggregate output is referred to as greater *real rigidity* (Ball and D. Romer, 1990). In terms of equation (6.60) ($p_i^{\ast}-p=c+\phi y$), greater real rigidity corresponds to a lower value of $\phi$. Real rigidity alone does not cause monetary disturbances to have real effects: if prices can adjust fully, money is neutral regardless of the degree of real rigidity. But real rigidity magnifies the effects of nominal rigidity: the greater the degree of real rigidity, the larger the range of prices for which nonadjustment of prices is an equilibrium.

　The curvature of the profit function determines the cost of a given departure of price from the profit-maximizing level. When profits are less sensitive to departures from the optimum, the incentive for price adjustment is smaller (for a given degree of real rigidity), and so the range of shocks for which nonadjustment is an equilibrium is larger. Thus, in general terms, what is needed for small costs of price adjustment to generate substantial nominal rigidity is some combination of real rigidity and of insensitivity of the profit function.

　Seen in terms of real rigidity and insensitivity of the profit function, it is easy to see why the incentive for price adjustment in our baseline calculation is so large: there is immense “real flexibility” rather than real rigidity. Since the profit-maximizing real price is $[\eta/(\eta-1)]Y^{1/\nu}$, its elasticity with respect to output is $1/\nu$. If the elasticity of labor supply, $\nu$, is small, the elasticity of $(P_i/P)^{\ast}$ with respect to $Y$ is large. A value of $\nu$ of 0.1, for example, implies an elasticity of $(P_i/P)^{\ast}$ with respect to $Y$ of 10.

　An analogy may help to make clear how the combination of menu costs with either real rigidity or insensitivity of the profit function (or both) can lead to considerable nominal stickiness: monetary disturbances may have real effects for the same reasons that the switch to daylight saving time does.[20] The resetting of clocks is a purely nominal change—it simply alters the labels assigned to different times of day. But the change is associated with changes in real schedules—that is, the times of various activities relative to the sun. And there is no doubt that the switch to daylight saving time is the cause of the changes in real schedules.

> **[Note 20]**　This analogy is originally due to Friedman (1953, p. 173), in the context of exchange rates.

　If there were literally no cost to changing nominal schedules and communicating this information to others, daylight saving time would just cause everyone to do this and would have no effect on real schedules. Thus for daylight saving time to change real schedules, there must be some cost to changing nominal schedules. These costs are analogous to the menu costs of changing prices; and like the menu costs, they do not appear to be large. The reason that these small costs cause the switch to have real effects is that individuals and businesses are generally much more concerned about their schedules relative to one another's than about their schedules relative to the sun. Thus, given that others do not change their scheduled hours, each individual does not wish to incur the cost of changing his or hers. This is analogous to the effects of real rigidity in the price-setting case. Finally, the less concerned that individuals are about precisely what their schedules are, the less willing they are to incur the cost of changing them; this is analogous to the insensitivity of the profit function in the price-setting case.

### Specific Sources of Real Rigidity

A great deal of research on macroeconomic fluctuations is concerned with factors that can give rise to real rigidity or to insensitivity of the profit function. This work is done in various ways. For example, one can focus on the partial-equilibrium question of how some feature of financial, goods, or labor markets affects either a firm's incentive to adjust its real price in response to a change in aggregate output or the sensitivity of its profits to departures from the optimum. Or one can add the candidate feature to a calibrated dynamic stochastic general equilibrium model that includes barriers to nominal adjustment, like those we will meet at the end of the next chapter, and ask how the addition affects such properties of the model as the variance of output, the covariance of money growth and output growth, and the real effects of a monetary disturbance. Or one need not focus on monetary disturbances and nominal imperfections at all. As we will see in the next section, most forces that make the real economy more responsive to monetary shocks when there are nominal frictions make it more responsive to other types of shocks. As a result, many analyses of specific sources of real rigidity and insensitivity focus on their general implications for the effects of shocks, or on their implications for some type of shock other than monetary shocks.

　Here we will take the approach of considering a single firm's incentive to adjust its price in response to a change in aggregate output when other firms do not change their prices. To do this, consider again the marginal revenue–marginal cost framework of Figure 6.10. When the fall in marginal cost as a result of the fall in aggregate output is smaller, the firm's incentive to cut its price and increase its output is smaller; thus nominal rigidity is more likely to be an equilibrium. This can occur in two ways. First, a smaller downward shift of the marginal cost curve in response to a fall in aggregate output implies a smaller decline in the firm's profit-maximizing price—that is, it corresponds to greater real rigidity.[21] Second, a flatter marginal cost curve implies both greater insensitivity of the profit function and greater real rigidity.

> **[Note 21]**　Recall that for simplicity the marginal cost curve was not shown as shifting in Figure 6.10 (see n. 16). There is no reason to expect it to stay fixed in general, however.

　Similarly, when the fall in marginal revenue in response to a decline in aggregate output is larger, the gap between marginal revenue and marginal cost at the representative firm's initial price is smaller, and so the incentive for price adjustment is smaller. Specifically, a larger leftward shift of the marginal revenue curve corresponds to increased real rigidity, and so reduces the incentive for price adjustment. In addition, a steeper marginal revenue curve (for a given leftward shift) also increases the degree of real rigidity, and so again acts to reduce the incentive for adjustment.

　Since there are many potential determinants of the cyclical behavior of marginal cost and marginal revenue, the hypothesis that small frictions in price adjustment result in considerable nominal rigidity is not tied to any specific view of the structure of the economy. On the cost side, researchers have identified various factors that may make costs less procyclical than in our baseline case. A factor that has been the subject of considerable research is capital-market imperfections that raise the cost of finance in recessions. This can occur through reductions in cash flow (Bernanke and Gertler, 1989) or declines in asset values (Kiyotaki and Moore, 1997). Another factor that may be quantitatively important is input-output linkages that cause firms to face constant costs for their inputs when prices are sticky (Basu, 1995). Thick-market externalities and other external economies of scale, by making it easier to purchase inputs and sell products in times of high economic activity, may also dampen the procyclicality of costs.

　On the revenue side, any factor that makes firms' desired markups countercyclical increases real rigidity. Typically, when the desired markup is more countercyclical, the marginal revenue curve shifts down more in a recession. One specific factor that might make this occur is the combination of long-term relationships between customers and firms and capital-market imperfections. With long-term relationships, some of the increased revenues from cutting prices and thereby attracting new customers come in the future. And with capital-market imperfections, firms may face short-term financing difficulties in recessions that lower the present value to them of these future revenues (see, for example, Greenwald, Stiglitz, and Weiss, 1984, and Chevalier and Scharfstein, 1996). Another possibility is that thick-market effects make it easier for firms to disseminate information and for consumers to acquire it when aggregate output is high, and thus make demand more elastic (Warner and Barsky, 1995). Three other factors that tend to make desired markups lower when output is higher are shifts in the composition of demand toward goods with more elastic demand, increased competition as a result of entry, and the fact that higher sales increase the incentive for firms to deviate from patterns of implicit collusion by cutting their prices (Rotemberg and Woodford, 1999a, Section 4.2). Finally, an example of a factor on the revenue side that affects real rigidity by making the marginal revenue curve steeper (rather than by causing it to shift more in response to movements in aggregate output) is imperfect information that makes existing customers more responsive to price increases than prospective new customers are to price decreases (for example, Kimball, 1995).[22]

> **[Note 22]**　As described in Section 6.2, markups appear to be at least moderately countercyclical. If this occurs because firms' *desired* markups are countercyclical, then there are real rigidities on the revenue side. But this is not the case if, as argued by Sbordone (2002), markups are countercyclical only because barriers to nominal price adjustment cause firms not to adjust their prices in the face of procyclical fluctuations in marginal cost.

　Although the view of fluctuations we have been considering does not depend on any specific view about the sources of real rigidity and insensitivity of the profit function, the labor market is almost certainly crucial. In the example in the previous section, the combination of relatively inelastic labor supply and a clearing labor market causes the real wage to fall sharply when output falls. As a result, firms have very large incentives to cut their prices and then hire large amounts of labor at the lower real wage to meet the resulting increase in the quantity of their goods demanded. These incentives for price adjustment will almost surely swamp the effects of any complications in the goods and credit markets.

　One feature of the labor market that has an important effect on the degree of real rigidity is the extent of labor mobility. As we will discuss in more detail in Chapter 11, the enormous heterogeneity of workers and jobs means that there is not simply a prevailing wage at which firms can hire as much labor as they want. Instead, there are significant *search and matching frictions* that generate important barriers to short-run labor mobility.

　Reduced labor mobility affects both the slope of firms' marginal cost curve and how it shifts in response to changes in aggregate output: it makes the marginal cost curve steeper (because incomplete mobility causes the real wage a firm faces to rise as it hires more labor), and causes it to respond less to aggregate output (because conditions in the economy as a whole have smaller effects on the availability of labor to an individual firm). The overall effect is to increase the degree of real rigidity. When the output of all firms falls together, labor mobility is unimportant to the level of marginal cost. But the steepening of the marginal cost curve from lower mobility reduces the amount an individual firm wants to cut its price and increase its production relative to others'.

　Even relatively high barriers to labor mobility, however, are unlikely to be enough. Thus the view that small costs of nominal adjustment have large effects almost surely requires that the cost of labor not fall nearly as dramatically as it would if labor supply is relatively inelastic and workers are on their labor supply curves.

　At a general level, real wages might not be highly procyclical for two reasons. First, short-run aggregate labor supply could be relatively elastic (as a result of intertemporal substitution, for example). But as described in Sections 5.10 and 6.3, this view of the labor market has had limited empirical success.

　Second, imperfections in the labor market, such as those that are the subject of Chapter 11, can cause workers to be off their labor supply curves over at least part of the business cycle. The models presented there (including more complicated models of search and matching frictions) break the link between the elasticity of labor supply and the response of the cost of labor to demand disturbances. Indeed, Chapter 11 presents several models that imply relatively acyclical wages (or relatively acyclical costs of labor to firms) despite inelastic labor supply. If imperfections like these cause real wages to respond little to demand disturbances, they greatly reduce firms' incentive to change their prices in response to these demand shifts.[23]

> **[Note 23]**　In addition, the possibility of substantial real rigidities in the labor market suggests that small barriers to nominal adjustment may cause nominal disturbances to have substantial real effects through stickiness of nominal wages rather than of nominal prices. If wages display substantial real rigidity, a demand-driven expansion leads only to small increases in optimal real wages. As a result, just as small frictions in nominal price adjustment can lead to substantial nominal price rigidity, so small frictions in nominal wage adjustment can lead to substantial nominal wage rigidity.

### A Second Quantitative Example

To see the potential importance of labor-market imperfections, consider the following variation (from Ball and Romer, 1990) on our example of firms' incentives to change prices in response to a monetary disturbance. Suppose that for some reason firms pay wages above the market-clearing level, and that the elasticity of the real wage with respect to aggregate output is $\beta$:

$$\frac{W}{P}=AY^{\beta}.\tag{6.67}$$

　Thus, as in Case 3 of Section 6.2, the cyclical behavior of the real wage is determined by a “real-wage function” rather than by the elasticity of labor supply.

　With the remainder of the model as before, firm $i$'s profits are given by (6.55) with the real wage equal to $AY^{\beta}$ rather than $Y^{1/\nu}$. It follows that

$$\pi_i=\frac{M}{P}\left(\frac{P_i}{P}\right)^{1-\eta}-A\left(\frac{M}{P}\right)^{1+\beta}\left(\frac{P_i}{P}\right)^{-\eta}\tag{6.68}$$

(compare [6.64]). The profit-maximizing real price is again $\eta/(\eta-1)$ times the real wage; thus it is $[\eta/(\eta-1)]AY^{\beta}$. It follows that equilibrium output under flexible prices is $[(\eta-1)/(\eta A)]^{1/\beta}$. Assume that $A$ and $\beta$ are such that labor supply at the flexible-price equilibrium exceeds the amount of labor employed by firms.[24]

> **[Note 24]**　When prices are flexible, each firm sets its relative price to $[\eta/(\eta-1)](W/P)$. Thus the real wage at the flexible-price equilibrium must be $(\eta-1)/\eta$, and so labor supply is $[(\eta-1)/\eta]^{\nu}$. Thus the condition that labor supply exceeds demand at the flexible-price equilibrium is $[(\eta-1)/\eta]^{\nu}>[(\eta-1)/(\eta A)]^{1/\beta}$.

　Now consider the representative firm's incentive to change its price in the face of a decline in aggregate demand, again assuming that other firms do not change their prices. If the firm does not change its price, then $P_i/P=1$, and so (6.68) implies

$$\pi_{\text{FIXED}}=\frac{M}{P}-A\left(\frac{M}{P}\right)^{1+\beta}.\tag{6.69}$$

If the firm changes its price, it charges a real price of $[\eta/(\eta-1)]AY^{\beta}$. Substituting this expression into (6.68) yields

$$\begin{aligned}\pi_{\text{ADJ}}&=\frac{M}{P}\left(\frac{\eta}{\eta-1}\right)^{1-\eta}A^{1-\eta}\left(\frac{M}{P}\right)^{\beta(1-\eta)}\\&\quad -A\left(\frac{M}{P}\right)^{1+\beta}\left(\frac{\eta}{\eta-1}\right)^{-\eta}A^{-\eta}\left(\frac{M}{P}\right)^{-\beta\eta}\\&=A^{1-\eta}\frac{1}{\eta-1}\left(\frac{\eta}{\eta-1}\right)^{-\eta}\left(\frac{M}{P}\right)^{1+\beta-\beta\eta}.\end{aligned}\tag{6.70}$$

If $\beta$, the parameter that governs the cyclical behavior of the real wage, is small, the effect of this change in the model on the incentive for price adjustment is dramatic. Suppose, for example, that $\beta=0.1$, that $\eta=5$ as before, and that $A=0.806$ (so that the flexible-price level of $Y$ is 0.928, or about 95 percent of its level with $\nu=0.1$ and a clearing labor market). Substituting these parameter values into (6.69) and (6.70) implies that if the money stock falls by 3 percent and firms do not adjust their prices, the representative firm's gain from changing its price is approximately 0.0000168, or about 0.0018 percent of the revenue it gets at the flexible-price equilibrium. Even if $M$ falls by 5 percent and $\beta=0.25$ (and $A$ is changed to 0.815, so that the flexible-price level of $Y$ continues to be 0.928), the incentive for price adjustment is only 0.03 percent of the firm's flexible-price revenue.

　This example shows how real rigidity and small barriers to nominal price adjustment can produce a large amount of nominal rigidity. But the example almost surely involves an unrealistic degree of real rigidity in the labor market: the example assumes that the elasticity of the real wage with respect to output is only 0.1, while the evidence discussed in Section 6.3 suggests that the true elasticity is considerably higher. A more realistic account would probably involve less real rigidity in the labor market, but would include the presence of other forces dampening fluctuations in costs and making desired markups countercyclical.

## 6.8　Coordination-Failure Models and Real Non-Walrasian Theories

### Coordination-Failure Models

Our analysis suggests that real rigidities play an important role in fluctuations. As desired real prices become less responsive to aggregate output (that is, as $\phi$ falls), the degree to which nominal frictions lead nominal disturbances to have real effects increases. Throughout, however, we have assumed that desired real prices are increasing in aggregate output (that is, that $\phi>0$). An obvious question is what happens if real rigidities are so strong that desired real prices are decreasing in output ($\phi<0$).

　When producers reduce their relative prices, their relative output rises. Thus if they want to cut their relative prices when aggregate output rises, their desired output is rising more than one-for-one with aggregate output. This immediately raises the possibility that there could be more than one equilibrium level of output when prices are flexible.

　Cooper and John (1988) present a framework for analyzing the possibility of multiple equilibria in aggregate activity under flexible prices in a framework that is considerably more general than the particular model we have been considering. The economy consists of many identical agents. Each agent chooses the value of some variable, which we call output for concreteness, taking others' choices as given. Let $U_i=V(y_i,y)$ be agent $i$'s payoff when he or she chooses output $y_i$ and all others choose $y$. (We will consider only symmetric equilibria; thus we do not need to specify what happens when others' choices are heterogeneous.) Let $y_i^{\ast}(y)$ denote the representative agent's optimal choice of $y_i$ given $y$. Assume that $V(\bullet)$ is sufficiently well behaved that $y_i^{\ast}(y)$ is uniquely defined for any $y$, continuous, and always between 0 and some upper bound $\overline{y}$. $y_i^{\ast}(y)$ is referred to as the reaction function.

　Equilibrium occurs when $y_i^{\ast}(y)=y$. In such a situation, if each agent believes that other agents will produce $y$, each agent in fact chooses to produce $y$.

　Figure 6.12 shows an economy without multiple equilibria. The figure plots the reaction function, $y_i^{\ast}(y)$. Equilibrium occurs when the reaction function crosses the 45-degree line. Since there is only one crossing, the equilibrium is unique.

![FIGURE 6.12](../images/chapter6/fig6-12-reaction-function-unique-equilibrium.png)

*FIGURE 6.12　A reaction function that implies a unique equilibrium*

　Figure 6.13 shows a case with multiple equilibria. Since $y_i^{\ast}(y)$ is bounded between 0 and $\overline{y}$, it must begin above the 45-degree line and end up below. And since it is continuous, it must cross the 45-degree line an odd number of times (if we ignore the possibility of tangencies). The figure shows a case with three crossings and thus three equilibrium levels of output. Under plausible assumptions, the equilibrium at Point B is unstable. If, for example, agents expect output to be slightly above the level at B, they produce slightly more than they expect others to produce. With natural assumptions about dynamics, this causes the economy to move away from B. The equilibria at A and C, however, are stable.

![FIGURE 6.13](../images/chapter6/fig6-13-reaction-function-multiple-equilibria.png)

*FIGURE 6.13　A reaction function that implies multiple equilibria*

　With multiple equilibria, fundamentals do not fully determine outcomes. If agents expect the economy to be at A, it ends up there; if they expect it to be at C, it ends up there instead. Thus animal spirits, self-fulfilling prophecies, and sunspots can affect aggregate outcomes.[25]

> **[Note 25]**　A sunspot equilibrium occurs when some variable that has no inherent effect on the economy matters because agents believe that it does. Any model with multiple equilibria has the potential for sunspots: if agents believe that the economy will be at one equilibrium when the extraneous variable takes on a high value and at another when it takes on a low value, they behave in ways that validate this belief. For more on these issues, see Woodford (1990) and Benhabib and Farmer (1999).

　It is plausible that $V(y_i,y)$ is increasing in $y$—that is, that a typical individual is better off when aggregate output is higher. In the model of Section 6.5, for example, higher aggregate output shifts the demand curve that the representative firm faces outward, and thus increases the real price the firm obtains for a given level of its output. If $V(y_i,y)$ is increasing in $y$, equilibria with higher output involve higher welfare. To see this, consider two equilibrium levels of output, $y_1$ and $y_2$, with $y_2>y_1$. Since $V(y_i,y)$ is increasing in $y$, $V(y_1,y_2)$ is greater than $V(y_1,y_1)$. And since $y_2$ is an equilibrium, $y_i=y_2$ maximizes $V(y_i,y)$ given $y=y_2$, and so $V(y_2,y_2)$ exceeds $V(y_1,y_2)$. Thus the representative agent is better off at the higher-output equilibrium.

　Models with multiple, Pareto-ranked equilibria are known as coordination-failure models. The possibility of coordination failure implies that the economy can get stuck in an underemployment equilibrium. That is, output can be inefficiently low just because everyone believes that it will be. In such a situation, there is no force tending to restore output to normal. As a result, there may be scope for government policies that coordinate expectations on a high-output equilibrium. For example, a temporary stimulus might permanently move the economy to a better equilibrium.

　One weakness of models with multiple equilibria is that they are inherently incomplete: they fail to tell us what outcomes will be as a function of underlying conditions. Work by Morris and Shin (1998, 2000) addresses this limitation by introducing heterogeneous information about fundamentals. Under plausible assumptions, adding heterogeneous information to coordination-failure models makes each agent's action a unique function of his or her information, and so eliminates the indeterminacy. At the same time, when the heterogeneity is small, the modified models have the feature that small changes in fundamentals (or in beliefs about fundamentals, or in beliefs about others' beliefs about fundamentals, and so on) can lead to very large changes in outcomes and welfare. Thus the basic message of coordination-failure models carries over to this more realistic and more complete case.

　As noted above, there is a close connection between multiple equilibria and real rigidity. The existence of multiple equilibria requires that over some range, increases in aggregate output cause the representative producer to want to lower its price and thus increase its output relative to others'. That is, coordination failure requires that real rigidity be very strong over some range. One implication of this observation is that since there are many potential sources of real rigidity, there are many potential sources of coordination failure. Thus there are many possible models that fit Cooper and John's general framework.

### Empirical Application: Experimental Evidence on Coordination-Failure Games

Coordination-failure models have more than one Nash equilibrium. Traditional game theory predicts that such economies will arrive at one of their equilibria, but does not predict which one. Various theories of equilibrium refinements make predictions about which equilibrium will be reached (as do the extensions to heterogeneous information mentioned above). For example, a common view is that Pareto-superior equilibria are focal, and that economies where there is the potential for coordination failure therefore attain the best possible equilibrium. There are other possibilities as well. For example, it may be that each agent is unsure about what rule others are using to choose among the possible outcomes, and that as a result such economies do not reach any of their equilibria.

　One approach to testing theories that has been pursued extensively in recent years is the use of laboratory experiments. Such experiments have the advantage that they allow researchers to control the economic environment precisely. They have the disadvantages, however, that they are often not feasible and that behavior may be different in the laboratory than in similar situations in practice.

　An example of this approach in the context of coordination-failure models is the test of the game proposed by Bryant (1983) that is conducted by Van Huyck, Battalio, and Beil (1990). In Bryant's game, each of $N$ agents chooses an effort level over the range $[0,\overline{e}]$. The payoff to agent $i$ is

$$U_i=\alpha\min[e_1,e_2,\ldots,e_N]-\beta e_i,\quad\alpha>\beta>0.\tag{6.71}$$

The best Nash equilibrium is for every agent to choose the maximum effort level, $\overline{e}$; this gives each agent a payoff of $(\alpha-\beta)\overline{e}$. But any common effort level in $[0,\overline{e}]$ is also a Nash equilibrium: if every agent other than agent $i$ sets his or her effort to some level $\hat{e}$, $i$ also wants to choose effort of $\hat{e}$. Since each agent's payoff is increasing in the common effort level, Bryant's game is a coordination-failure model with a continuum of equilibria.

　Van Huyck, Battalio, and Beil consider a version of Bryant's game with effort restricted to the integers 1 through 7, $\alpha=\$0.20$, $\beta=\$0.10$, and $N$ between 14 and 16.[26] They report several main results. The first concerns the first time a group plays the game; since Bryant's model is not one of repeated play, this situation may correspond most closely to the model. Van Huyck, Battalio, and Beil find that in the first play, the players do not reach any of the equilibria. The most common levels of effort are 5 and 7, but there is a great deal of dispersion. Thus, no deterministic theory of equilibrium selection successfully describes behavior.

> **[Note 26]**　In addition, they add a constant of \$0.60 to the payoff function so that no one can lose money.

　Second, repeated play of the game results in rapid movement toward low effort. Among five of the seven experimental groups, the minimum effort in the first period is more than 1. But in all seven groups, by the fourth play the minimum level of effort reaches 1 and remains there in every subsequent round. Thus there is strong coordination failure.

　Third, the game fails to converge to any equilibrium. Each group played the game 10 times, for a total of 70 trials. Yet in none of the 70 trials do all the players choose the same effort. Even in the last several trials, which are preceded in every group by a string of trials where the minimum effort is 1, more than a quarter of players choose effort greater than 1.

　Finally, even modifying the payoff function to induce “coordination successes” does not prevent reversion to inefficient outcomes. After the initial 10 trials, each group played 5 trials with the parameter $\beta$ in (6.71) set to zero. With $\beta=0$, there is no cost to higher effort. As a result, most groups converge to the Pareto-efficient outcome of $e_i=7$ for all players. But when $\beta$ is changed back to \$0.10, there is a rapid return to the situation where most players choose the minimum effort.

　Van Huyck, Battalio, and Beil's results suggest that predictions from deductive theories of behavior should be treated with caution: even though Bryant's game is fairly simple, actual behavior does not correspond well with the predictions of any standard theory. The results also suggest that coordination-failure models can give rise to complicated behavior and dynamics.

### Real Non-Walrasian Theories

Substantial real rigidity, even if it is not strong enough to cause multiple equilibria, can make the equilibrium highly sensitive to disturbances. Consider the case where the reaction function is upward-sloping with a slope slightly less than 1. As shown in Figure 6.14, this leads to a unique equilibrium. Now let $x$ be some variable that shifts the reaction function; thus we now write the reaction function as $y_i=y_i^{\ast}(y,x)$. The equilibrium level of $y$ for a given $x$, denoted $\hat{y}(x)$, is defined by the condition $y_i^{\ast}(\hat{y}(x),x)=\hat{y}(x)$. Differentiating this condition with respect to $x$ yields

$$\frac{\partial y_i^{\ast}}{\partial y}\hat{y}'(x)+\frac{\partial y_i^{\ast}}{\partial x}=\hat{y}'(x),\tag{6.72}$$

or

$$\hat{y}'(x)=\frac{1}{1-\left(\partial y_i^{\ast}/\partial y\right)}\frac{\partial y_i^{\ast}}{\partial x}.\tag{6.73}$$

　Equation (6.73) shows that when the reaction function slopes up, there is a “multiplier” that magnifies the effect of the shift of the reaction function at a given level of $y$, $\partial y_i^{\ast}/\partial x$. In terms of the diagram, the impact on the equilibrium level of $y$ is larger than the upward shift of the reaction function. The closer the slope is to 1, the larger is the multiplier.

![FIGURE 6.14](../images/chapter6/fig6-14-reaction-function-fragile-equilibrium.png)

*FIGURE 6.14　A reaction function that implies a unique but fragile equilibrium*

　In a situation like this, any factor that affects the reaction function has a large impact on overall economic activity. In the terminology of Summers (1988), the equilibrium is fragile. Thus it is possible that there is substantial real rigidity but that fluctuations are driven by real rather than nominal shocks. When there is substantial real rigidity, technology shocks, credit-market disruptions, changes in government spending and tax rates, shifts in uncertainty about future policies, and other real disturbances can all be important sources of output movements. Since, as we have seen, there is unlikely to be substantial real rigidity in a Walrasian model, we refer to theories of fluctuations based on real rigidities and real disturbances as real non-Walrasian theories. Just as there are many candidate real rigidities, there are many possible theories of this type.

　This discussion suggests that whether there are multiple flexible-price equilibria or merely a unique but fragile equilibrium is not crucial to fluctuations. Suppose first that (as we have been assuming throughout this section) there are no barriers to nominal adjustment. If there are multiple equilibria, fluctuations can occur without any disturbances at all as the economy moves among the different equilibria. With a unique but fragile equilibrium, on the other hand, fluctuations can occur in response to small disturbances as the equilibrium is greatly affected by the shocks.

　The situation is similar with small barriers to price adjustment. Strong real rigidity (plus appropriate insensitivity of the profit function) causes firms' incentives to adjust their prices in response to a nominal disturbance to be small; whether the real rigidity is strong enough to create multiple equilibria when prices are flexible is not important.

## 6.9　The Lucas Imperfect-Information Model

The nominal imperfection we have focused on so far is a cost of changing nominal prices. Long before the modern work on menu costs, however, Lucas (1972) and Phelps (1970) suggested a different nominal imperfection: perhaps producers do not observe the aggregate price level perfectly.

　If a producer does not know the price level, then it does not know whether a change in the price of its good reflects a change in the good's relative price or a change in the aggregate price level. A change in the relative price alters the optimal amount to produce. A change in the aggregate price level, on the other hand, leaves optimal production unchanged.

　When the price of the producer's good increases, there is some chance that the increase reflects a rise in the price level, and some chance that it reflects a rise in the good's relative price. The rational response for the producer is to attribute part of the change to an increase in the price level and part to an increase in the relative price, and therefore to increase output somewhat. When the aggregate price level rises, all producers see increases in the prices of their goods. Thus, not knowing that the increases reflect a rise in the price level, they raise their output. As a result, an increase in aggregate demand that is not publicly observed leads to some combination of a rise in the overall price level and a rise in overall output.

　This section develops these ideas in a variation of the model of Section 6.5. To allow for the possibility of unobserved movements in the overall price level and in relative prices, we assume that the money supply (or some other aggregate-demand variable) and the demands for individual goods are subject to random shocks that are not observed by producers. We also make two smaller changes to the earlier model. First, producers behave competitively rather than imperfectly competitively; that is, they ignore the impact of their output choices on the prices of their goods. We make this assumption both because it keeps the model closer to Lucas's original model and because it is easier to talk about producers making inferences from the prices of their goods than from the positions of their demand curves. Nothing substantive hinges on this assumption, however. Second, there is no economy-wide labor market; each firm is owned by a particular household that produces the firm's output using its own labor. If firms hired labor in a competitive labor market, their observation of the prevailing wage would allow them to deduce the aggregate price level. Assuming away an economy-wide labor market eliminates this possibility.

### The Model

As in the model of Section 6.5, each household maximizes $C-(1/\gamma)L^{\gamma}$, where $C$ is its consumption and $L$ is its labor supply. Each good is produced by a single household using only its own labor. For simplicity, we will refer to the household that produces good $i$ as household $i$. Household $i$'s objective function is therefore

$$\begin{aligned}U_i&=C_i-\frac{1}{\gamma}L_i^{\gamma}\\&=\frac{P_i}{P}Y_i-\frac{1}{\gamma}Y_i^{\gamma},\end{aligned}\tag{6.74}$$

where $C_i$ is its consumption index. The second line of (6.74) uses the production function, $Y_i=L_i$, and the fact that $C_i$ equals the household's revenues from selling its good, $P_iY_i$, divided by the price index, $P$.

　The producers take prices as given. Thus if producer $i$ knew $P_i$ and $P$, the first-order condition for its utility-maximizing choice of $Y_i$ would be

$$\frac{P_i}{P}-Y_i^{\gamma-1}=0,\tag{6.75}$$

or

$$Y_i=\left(\frac{P_i}{P}\right)^{1/(\gamma-1)}.\tag{6.76}$$

Letting lowercase letters denote logarithms of the corresponding uppercase variables, we can rewrite this as

$$y_i=\frac{1}{\gamma-1}(p_i-p).\tag{6.77}$$

　The model allows for both changes in the money supply (or aggregate demand) and the demands for individual goods. Specifically, the demand for good $i$ is given by

$$y_i=y+z_i-\eta(p_i-p),\quad\eta>0,\tag{6.78}$$

where $z_i$ is the good-specific demand shock. We assume that the aggregate demand equation (6.43), $y=m-p$, holds as before. Thus (6.78) becomes

$$y_i=(m-p)+z_i-\eta(p_i-p).\tag{6.79}$$

Note that aside from the presence of the $z_i$ term, this is the same as the demand curve in the model in Section 6.5, equation (6.50).

　With heterogeneous demands arising from taste shocks, the price index corresponding to individuals' utility function takes a somewhat more complicated form than the previous price index, (6.49). For simplicity, we therefore define the log price index, $p$, to be just the average log price:

$$p\equiv\overline{p_i}.\tag{6.80}$$

Similarly, we define

$$y\equiv\overline{y_i}.\tag{6.81}$$

Using the more theoretically appropriate definitions of $p$ and $y$ would have no effects on the messages of the model.

　The model's key assumption is that the producer cannot observe $z_i$ and $m$. Instead, it can only observe the price of its good, $p_i$. We can write $p_i$ as

$$\begin{aligned}p_i&=p+(p_i-p)\\&\equiv p+r_i,\end{aligned}\tag{6.82}$$

where $r_i\equiv p_i-p$ is the relative price of good $i$. Thus, in logs, the variable that the producer observes—the price of its good—equals the sum of the aggregate price level and the good's relative price.

　The producer would like to base its production decision on $r_i$ alone (see [6.77]). The producer does not observe $r_i$, but must estimate it given the observation of $p_i$.[27] At this point, Lucas makes two simplifying assumptions. First, he assumes that the producer finds the expectation of $r_i$ given $p_i$, and then produces as much as it would if this estimate were certain. Thus (6.77) becomes

$$y_i=\frac{1}{\gamma-1}E[r_i\mid p_i].\tag{6.83}$$

As Problem 6.15 shows, this *certainty-equivalence* behavior is not identical to maximizing expected utility: in general, the utility-maximizing choice of $y_i$ depends not just on the household's point estimate of $r_i$, but also on its uncertainty. Like the assumption that $p=\overline{p_i}$, however, the assumption that households use certainty equivalence simplifies the analysis and has no effect on the central messages of the model.

　Second, Lucas assumes that the monetary shock ($m$) and the shocks to the demands for the individual goods (the $z_i$'s) are normally distributed. $m$ has a mean of $E[m]$ and a variance of $V_m$. The $z_i$'s have a mean of 0 and a variance of $V_z$, and are independent of $m$. We will see that these assumptions imply that $p$ and $r_i$ are normal and independent.

　Finally, one assumption of the model is so commonplace that we passed over it without comment: in assuming that the producer chooses how much to produce based on the mathematical expectation of $r_i$, $E[r_i\mid p_i]$, we implicitly assumed that the producer finds expectations rationally. That is, the expectation of $r_i$ is assumed to be the true expectation of $r_i$ given $p_i$ and given the actual joint distribution of the two variables. Today, this assumption of *rational expectations* seems no more peculiar than the assumption that individuals maximize utility. But when Lucas introduced rational expectations into macroeconomics, it was highly controversial. As we will see, it is one source—but not the only one—of the strong implications of his model.

### The Lucas Supply Curve

We will solve the model by tentatively assuming that $p$ and $r_i$ are normal and independent, and then verifying that the equilibrium does indeed have this property.

　Since $p_i$ equals $p+r_i$, the assumption that $p$ and $r_i$ are normal and independent implies that $p_i$ is also normal; its mean is the sum of the means of $p$ and $r_i$, and its variance is the sum of their variances. An important result in statistics is that when two variables are jointly normally distributed (as with $r_i$ and $p_i$ here), the expectation of one is a linear function of the observation of the other. In this particular case, where $p_i$ equals $r_i$ plus an independent variable, the expectation takes the specific form

$$\begin{aligned}E[r_i\mid p_i]&=E[r_i]+\frac{V_r}{V_r+V_p}(p_i-E[p_i])\\&=\frac{V_r}{V_r+V_p}(p_i-E[p_i]),\end{aligned}\tag{6.84}$$

where $V_r$ and $V_p$ are the variances of $p$ and $r_i$, and where the second line uses the fact that the symmetry of the model implies that the mean of each relative price is zero.

　Equation (6.84) is intuitive. First, it implies that if $p_i$ equals its mean, the expectation of $r_i$ equals its mean (which is 0). Second, it states that the expectation of $r_i$ exceeds its mean if $p_i$ exceeds its mean, and is less than its mean if $p_i$ is less than its mean. Third, it tells us that the fraction of the departure of $p_i$ from its mean that is estimated to be due to the departure of $r_i$ from its mean is $V_r/(V_r+V_p)$; this is the fraction of the overall variance of $p_i$ (which is $V_r+V_p$) that is due to the variance of $r_i$ (which is $V_r$). If, for example, $V_p$ is 0, all the variation in $p_i$ is due to $r_i$, and so $E[r_i\mid p_i]$ is $p_i-E[p]$. If $V_r$ and $V_p$ are equal, half of the variance in $p_i$ is due to $r_i$, and so $E[r_i\mid p_i]=(p_i-E[p])/2$. And so on.

　This conditional-expectations problem is referred to as *signal extraction*. The variable that the individual observes, $p_i$, equals the *signal*, $r_i$, plus *noise*, $p$. Equation (6.84) shows how the individual can best extract an estimate of the signal from the observation of $p_i$. The ratio of $V_r$ to $V_p$ is referred to as the *signal-to-noise ratio*.

　Recall that the producer's output is given by $y_i=[1/(\gamma-1)]E[r_i\mid p_i]$ (equation [6.83]). Substituting (6.84) into this expression yields

$$\begin{aligned}y_i&=\frac{1}{\gamma-1}\frac{V_r}{V_r+V_p}(p_i-E[p])\\&\equiv b(p_i-E[p]).\end{aligned}\tag{6.85}$$

Averaging (6.85) across producers (and using the definitions of $y$ and $p$) gives us an expression for overall output:

$$y=b(p-E[p]).\tag{6.86}$$

Equation (6.86) is the *Lucas supply curve*. It states that the departure of output from its normal level (which is zero in the model) is an increasing function of the surprise in the price level.

　The Lucas supply curve is essentially the same as the expectations-augmented Phillips curve of Section 6.4 with core inflation replaced by expected inflation (see equation [6.25]). Both state that if we neglect disturbances to supply, output is above normal only to the extent that inflation (and hence the price level) is greater than expected. Thus the Lucas model provides microeconomic foundations for this view of aggregate supply.

### Equilibrium

Combining the Lucas supply curve with the aggregate demand equation, $y=m-p$, and solving for $p$ and $y$ yields

$$p=\frac{1}{1+b}m+\frac{b}{1+b}E[p],\tag{6.87}$$

$$y=\frac{b}{1+b}m-\frac{b}{1+b}E[p].\tag{6.88}$$

We can use (6.87) to find $E[p]$. Ex post, after $m$ is determined, the two sides of (6.87) are equal. Thus it must be that ex ante, before $m$ is determined, the expectations of the two sides are equal. Taking the expectations of both sides of (6.87), we obtain

$$E[p]=\frac{1}{1+b}E[m]+\frac{b}{1+b}E[p].\tag{6.89}$$

Solving for $E[p]$ yields

$$E[p]=E[m].\tag{6.90}$$

　Using (6.90) and the fact that $m=E[m]+(m-E[m])$, we can rewrite (6.87) and (6.88) as

$$p=E[m]+\frac{1}{1+b}(m-E[m]),\tag{6.91}$$

$$y=\frac{b}{1+b}(m-E[m]).\tag{6.92}$$

　Equations (6.91) and (6.92) show the key implications of the model: the component of aggregate demand that is observed, $E[m]$, affects only prices, but the component that is not observed, $m-E[m]$, has real effects. Consider, for concreteness, an unobserved increase in $m$—that is, a higher realization of $m$ given its distribution. This increase in the money supply raises aggregate demand, and thus produces an outward shift in the demand curve for each good. Since the increase is not observed, each supplier's best guess is that some portion of the rise in the demand for his or her product reflects a relative price shock. Thus producers increase their output.

　The effects of an observed increase in $m$ are very different. Specifically, consider the effects of an upward shift in the entire distribution of $m$, with the realization of $m-E[m]$ held fixed. In this case, each supplier attributes the rise in the demand for his or her product to money, and thus does not change his or her output. Of course, the taste shocks cause variations in relative prices and in output across goods (just as they do in the case of an unobserved shock), but on average real output does not rise. Thus observed changes in aggregate demand affect only prices.

　To complete the model, we must express $b$ in terms of underlying parameters rather than in terms of the variances of $p$ and $r_i$. Recall that $b=[1/(\gamma-1)][V_r/(V_r+V_p)]$ (see [6.85]). Equation (6.91) implies $V_p=V_m/(1+b)^2$. The demand curve, (6.78), and the supply curve, (6.86), can be used to find $V_r$, the variance of $p_i-p$. Specifically, we can substitute $y=b(p-E[p])$ into (6.78) to obtain $y_i=b(p-E[p])+z_i-\eta(p_i-p)$, and we can rewrite (6.85) as $y_i=b(p_i-p)+b(p-E[p])$. Solving these two equations for $p_i-p$ then yields $p_i-p=z_i/(\eta+b)$. Thus $V_r=V_z/(\eta+b)^2$.

　Substituting the expressions for $V_p$ and $V_r$ into the definition of $b$ (see [6.85]) yields

$$b=\frac{1}{\gamma-1}\left[\frac{V_z}{V_z+\frac{(\eta+b)^2}{(1+b)^2}V_m}\right].\tag{6.93}$$

Equation (6.93) implicitly defines $b$ in terms of $V_z$, $V_m$, and $\gamma$, and thus completes the model. It is straightforward to show that $b$ is increasing in $V_z$ and decreasing in $V_m$. In the special case of $\eta=1$, we can obtain a closed-form expression for $b$:

$$b=\frac{1}{\gamma-1}\frac{V_z}{V_z+V_m}.\tag{6.94}$$

　Finally, note that the results that $p=E[m]+[1/(1+b)](m-E[m])$ and $r_i=z_i/(\eta+b)$ imply that $p$ and $r_i$ are linear functions of $m$ and $z_i$. Since $m$ and $z_i$ are independent, $p$ and $r_i$ are independent. And since linear functions of normal variables are normal, $p$ and $r_i$ are normal. This confirms the assumptions made above about these variables.

### The Phillips Curve and the Lucas Critique

Lucas's model implies that unexpectedly high realizations of aggregate demand lead to both higher output and higher-than-expected prices. As a result, for reasonable specifications of the behavior of aggregate demand, the model implies a positive association between output and inflation. Suppose, for example, that $m$ is a random walk with drift:

$$m_t=m_{t-1}+c+u_t,\tag{6.95}$$

where $u$ is white noise. This specification implies that the expectation of $m_t$ is $m_{t-1}+c$ and that the unobserved component of $m_t$ is $u_t$. Thus, from (6.91) and (6.92),

$$p_t=m_{t-1}+c+\frac{1}{1+b}u_t,\tag{6.96}$$

$$y_t=\frac{b}{1+b}u_t.\tag{6.97}$$

Equation (6.96) implies that $p_{t-1}=m_{t-2}+c+[u_{t-1}/(1+b)]$. The rate of inflation (measured as the change in the log of the price level) is thus

$$\begin{aligned}\pi_t&=(m_{t-1}-m_{t-2})+\frac{1}{1+b}u_t-\frac{1}{1+b}u_{t-1}\\&=c+\frac{b}{1+b}u_{t-1}+\frac{1}{1+b}u_t.\end{aligned}\tag{6.98}$$

　Note that $u_t$ appears in both (6.97) and (6.98) with a positive sign, and that $u_t$ and $u_{t-1}$ are uncorrelated. These facts imply that output and inflation are positively correlated. Intuitively, high unexpected money growth leads, through the Lucas supply curve, to increases in both prices and output. The model therefore implies a positive relationship between output and inflation—a Phillips curve.

　Crucially, however, although there is a statistical output-inflation relationship in the model, there is no exploitable tradeoff between output and inflation. Suppose policymakers decide to raise average money growth (for example, by raising $c$ in equation [6.95]). If the change is not publicly known, there is an interval when unobserved money growth is typically positive, and output is therefore usually above normal. Once individuals determine that the change has occurred, however, unobserved money growth is again on average zero, and so average real output is unchanged. And if the increase in average money growth is known, expected money growth jumps immediately and there is not even a brief interval of high output. The idea that the statistical relationship between output and inflation may change if policymakers attempt to take advantage of it is not just a theoretical curiosity: as we saw in Section 6.4, when average inflation rose in the late 1960s and early 1970s, the traditional output-inflation relationship collapsed.

　The central idea underlying this analysis is of wider relevance. Expectations are likely to be important to many relationships among aggregate variables, and changes in policy are likely to affect those expectations. As a result, shifts in policy can change aggregate relationships. In short, if policymakers attempt to take advantage of statistical relationships, effects operating through expectations may cause the relationships to break down. This is the famous *Lucas critique* (Lucas, 1976).

### Stabilization Policy

The result that only unobserved aggregate demand shocks have real effects has a strong implication: monetary policy can stabilize output only if policymakers have information that is not available to private agents. Any portion of policy that is a response to publicly available information—such as the unemployment rate or the index of leading indicators—is irrelevant to the real economy (Sargent and Wallace, 1975; Barro, 1976).

　To see this, let aggregate demand, $m$, equal $m^{\ast}+v$, where $m^{\ast}$ is a policy variable and $v$ a disturbance outside the government's control. If the government does not pursue activist policy but simply keeps $m^{\ast}$ constant (or growing at a steady rate), the unobserved shock to aggregate demand in some period is the realization of $v$ less the expectation of $v$ given the information available to private agents. If $m^{\ast}$ is instead a function of public information, individuals can deduce $m^{\ast}$, and so the situation is unchanged. Thus systematic policy rules cannot stabilize output.

　If the government observes variables correlated with $v$ that are not known to the public, it can use this information to stabilize output: it can change $m^{\ast}$ to offset the movements in $v$ that it expects on the basis of its private information. But this is not an appealing defense of stabilization policy, for two reasons. First, a central element of conventional stabilization policy involves reactions to general, publicly available information that the economy is in a boom or a recession. Second, if superior information is the basis for potential stabilization, there is a much easier way for the government to accomplish that stabilization than following a complex policy rule: it can simply announce the information that the public does not have.

### Discussion

The Lucas model is surely not a complete account of the effects of aggregate demand shifts. For example, as described in Section 5.9, there is strong evidence that publicly announced changes in monetary policy affect real interest rates and real exchange rates, contrary to the model's predictions. The more important question, however, is whether the model accounts for important elements of the effects of aggregate demand. Two major objections have been raised in this regard.

　The first difficulty is that the employment fluctuations in the Lucas model, like those in real-business-cycle models, arise from changes in labor supply in response to changes in the perceived benefits of working. Thus to generate substantial employment fluctuations, the model requires a significant short-run elasticity of labor supply. But, as described in Section 5.10, there is little evidence of such a high elasticity.

　The second difficulty concerns the assumption of imperfect information. In modern economies, high-quality information about changes in prices is released with only brief lags. Thus, other than in times of hyperinflation, individuals can estimate aggregate price movements with considerable accuracy at little cost. In light of this, it is difficult to see how they can be significantly confused between relative and aggregate price level movements.

　In fact, however, neither of the apparently critical assumptions—a high short-run elasticity of labor supply and the difficulty of finding timely information about the price level—is essential to Lucas's central results. Suppose that price-setters choose not to acquire current information about the price level, and that the behavior of the economy is therefore described by the Lucas model. In such a situation, price-setters' incentive to obtain information about the price level, and to adjust their pricing and output decisions accordingly, is determined by the same considerations that determine their incentive to adjust their nominal prices in menu-cost models. As we have seen, there are many possible mechanisms other than highly elastic labor supply that can cause this incentive to be small. Thus neither unavailability of information about the price level nor elastic labor supply is essential to the mechanism identified by Lucas. One important friction in nominal adjustment may therefore be a small inconvenience or cost of obtaining information about the price level (or of adjusting one's pricing decisions in light of that information). We will return to this point in Section 7.7.

### Another Candidate Nominal Imperfection: Nominal Frictions in Debt Markets

Not all potential nominal frictions involve incomplete adjustment of nominal prices and wages, as they do in menu-cost models and the Lucas model. One line of research examines the consequences of the fact that debt contracts are often not indexed; that is, loan agreements and bonds generally specify streams of nominal payments the borrower must make to the lender. Nominal disturbances therefore cause redistributions. A negative nominal shock, for example, increases borrowers' real debt burdens. If capital markets are perfect, such redistributions do not have any important real effects; investments continue to be made if the risk-adjusted expected payoffs exceed the costs, regardless of whether the funds for the projects can be supplied by the entrepreneurs or have to be raised in capital markets.

　But actual capital markets are not perfect. As we will discuss in Section 10.2, asymmetric information between lenders and borrowers, coupled with risk aversion or limited liability, generally makes the first-best outcome unattainable. The presence of risk aversion or limited liability means that the borrowers usually do not bear the full cost of very bad outcomes of their investment projects. But if borrowers are partially insured against bad outcomes, they have an incentive to take advantage of the asymmetric information between themselves and lenders by borrowing only if they know their projects are risky (adverse selection) or by taking risks on the projects they undertake (moral hazard). These difficulties create agency costs in the financing of investment. As a result, there is generally less investment, and less efficient investment, when it is financed externally than when it is funded by the entrepreneurs' own funds.

　In such settings, redistributions matter: transferring wealth from entrepreneurs to lenders makes the entrepreneurs more dependent on external finance, and thus reduces investment. Thus if debt contracts are not indexed, nominal disturbances are likely to have real effects. Indeed, price and wage flexibility can increase the distributional effects of nominal shocks, and thus potentially increase their real effects. This channel for real effects of nominal shocks is known as *debt-deflation*.[28]

　This view of the nature of nominal imperfections must confront the same issues that face theories based on frictions in nominal price adjustment. For example, when a decline in the money stock redistributes wealth from firms to lenders because of nonindexation of debt contracts, firms' marginal cost curves shift up. For reasonable cases, this upward shift is not large. If marginal cost falls greatly when aggregate output falls (because real wages decline sharply, for example) and marginal revenue does not, the modest increase in costs caused by the fall in the money stock leads to only a small decline in aggregate output. If marginal cost changes little and marginal revenue is very responsive to aggregate output, on the other hand, the small change in costs leads to large changes in output. Thus the same kinds of forces needed to cause small barriers to price adjustment to lead to large fluctuations in aggregate output are also needed for small costs to indexing debt contracts to have this effect.

　At first glance, the recent financial and economic crisis, where developments in financial markets were central, seems to provide strong evidence of the importance of nominal imperfections in debt contracts. But this inference would be mistaken. Recent events provide strong evidence that debt and financial markets affect the real economy. The bankruptcies, rises in risk spreads, drying up of credit flows, and other credit-market disruptions appear to have had enormous effects on output and employment. But essentially none of this operated through debt-deflation. Inflation did not change sharply over the course of the crisis. Thus it appears that outcomes would have been little different if financial contracts had been written in real rather than nominal terms.

　We must therefore look elsewhere to understand both the reasons for the crisis and the reasons that financial disruptions are so destructive to the real economy. We will return to these issues in Chapter 10.[29]

> **[Note 27]**　Recall that the firm is owned by a single household. If the household knew others' prices as a result of making purchases, it could deduce $p$, and hence $r_i$. This can be ruled out in several ways. One approach is to assume that the household consists of two individuals, a “producer” and a “shopper,” and that communication between them is limited. In his original model, Lucas avoids the problem by assuming an overlapping-generations structure where individuals produce in the first period of their lives and make purchases in the second.

> **[Note 28]**　The term is due to Irving Fisher (1933).

> **[Note 29]**　Another line of work on nominal imperfections investigates the consequences of the fact that at any given time, not all agents are adjusting their holdings of high-powered money. Thus when the monetary authority changes the quantity of high-powered money, it cannot achieve a proportional change in everyone's holdings. As a result, a change in the money stock generally affects real money balances even if all prices and wages are perfectly flexible. Under appropriate conditions (such as an impact of real balances on consumption), this change in real balances affects the real interest rate. And if the real interest rate affects aggregate supply, the result is that aggregate output changes. See, for example, Christiano, Eichenbaum, and Evans (1997) and Williamson (2008).

## Problems

**6.1.** Describe how, if at all, each of the following developments affects the curves in Figure 6.1:

　(a) The coefficient of relative risk aversion, $\theta$, rises.

　(b) The curvature of $\Gamma(\bullet)$, $\chi$, falls.

　(c) We modify the utility function, (6.2), to be $\sum_t \beta^t[U(C_t)+B\Gamma(M_t/P_t)-V(L_t)]$, $B>0$, and $B$ falls.

**6.2. The Baumol-Tobin model.** (Baumol, 1952; Tobin, 1956.) Consider a consumer with a steady flow of real purchases of amount $\alpha Y$, $0<\alpha\le 1$, that are made with money. The consumer chooses how often to convert bonds, which pay a constant interest rate of $i$, into money, which pays no interest. If the consumer chooses an interval of $\tau$, his or her money holdings decline linearly from $\alpha YP\tau$ after each conversion to zero at the moment of the next conversion (here $P$ is the price level, which is assumed constant). Each conversion has a fixed real cost of $C$. The consumer's problem is to choose $\tau$ to minimize the average cost per unit time of conversions and foregone interest.

　(a) Find the optimal value of $\tau$.

　(b) What are the consumer's average real money holdings? Are they decreasing in $i$ and increasing in $Y$? What is the elasticity of average money holdings with respect to $i$? With respect to $Y$?

**6.3. The multiplier-accelerator.** (Samuelson, 1939.) Consider the following model of income determination. (1) Consumption depends on the previous period's income: $C_t=a+bY_{t-1}$. (2) The desired capital stock (or inventory stock) is proportional to the previous period's output: $K_t^{\ast}=cY_{t-1}$. (3) Investment equals the difference between the desired capital stock and the stock inherited from the previous period: $I_t=K_t^{\ast}-K_{t-1}=K_t^{\ast}-cY_{t-2}$. (4) Government purchases are constant: $G_t=\overline{G}$. (5) $Y_t=C_t+I_t+G_t$.

　(a) Express $Y_t$ in terms of $Y_{t-1}$, $Y_{t-2}$, and the parameters of the model.

　(b) Suppose $b=0.9$ and $c=0.5$. Suppose there is a one-time disturbance to government purchases; specifically, suppose that $G$ is equal to $\overline{G}+1$ in period $t$ and is equal to $\overline{G}$ in all other periods. How does this shock affect output over time?

**6.4.** The analysis of Case 1 in Section 6.2 assumes that employment is determined by labor demand. Under perfect competition, however, employment at a given real wage will equal the minimum of demand and supply; this is known as the *short-side rule*. Draw diagrams showing the situation in the labor market when employment is determined by the short-side rule if:

　(a) $P$ is at the level that generates the maximum possible output.

　(b) $P$ is above the level that generates the maximum possible output.

**6.5. Productivity growth, the Phillips curve, and the natural rate.** (Braun, 1984; Ball and Moffitt, 2001.) Let $g_t$ be growth of output per worker in period $t$, $\pi_t$ inflation, and $\pi_t^w$ wage inflation. Suppose that initially $g$ is constant and equal to $g^L$ and that unemployment is at the level that causes inflation to be constant. $g$ then rises permanently to $g^H>g^L$. Describe the path of $u_t$ that would keep price inflation constant for each of the following assumptions about the behavior of price and wage inflation. Assume $\phi>0$ in all cases.

　(a) (*The price-price Phillips curve.*) $\pi_t=\pi_{t-1}-\phi(u_t-\overline{u})$, $\pi_t^w=\pi_t+g_t$.

　(b) (*The wage-wage Phillips curve.*) $\pi_t^w=\pi_{t-1}^w-\phi(u_t-\overline{u})$, $\pi_t=\pi_t^w-g_t$.

　(c) (*The pure wage-price Phillips curve.*) $\pi_t^w=\pi_{t-1}-\phi(u_t-\overline{u})$, $\pi_t=\pi_t^w-g_t$.

　(d) (*The wage-price Phillips curve with an adjustment for normal productivity growth.*) $\pi_t^w=\pi_{t-1}+\hat{g}_t-\phi(u_t-\overline{u})$, $\hat{g}_t=\rho\hat{g}_{t-1}+(1-\rho)g_t$, $\pi_t=\pi_t^w-g_t$. Assume that $0<\rho<1$ and that initially $\hat{g}=g^L$.

**6.6. The central bank's ability to control the real interest rate.** Suppose the economy is described by two equations. The first is the *IS* equation, which for simplicity we assume takes the traditional form, $Y_t=-r_t/\theta$. The second is the money-market equilibrium condition, which we can write as $m-p=L(r+\pi^e,Y)$, $L_{r+\pi^e}<0$, $L_Y>0$, where $m$ and $p$ denote $\ln M$ and $\ln P$.

　(a) Suppose $P=\overline{P}$ and $\pi^e=0$. Find an expression for $dr/dm$. Does an increase in the money supply lower the real interest rate?

　(b) Suppose prices respond partially to increases in money. Specifically, assume that $dp/dm$ is exogenous, with $0<dp/dm<1$. Continue to assume $\pi^e=0$. Find an expression for $dr/dm$. Does an increase in the money supply lower the real interest rate? Does achieving a given change in $r$ require a change in $m$ smaller, larger, or the same size as in part (a)?

　(c) Suppose increases in money also affect expected inflation. Specifically, assume that $d\pi^e/dm$ is exogenous, with $d\pi^e/dm>0$. Continue to assume $0<dp/dm<1$. Find an expression for $dr/dm$. Does an increase in the money supply lower the real interest rate? Does achieving a given change in $r$ require a change in $m$ smaller, larger, or the same size as in part (b)?

　(d) Suppose there is complete and instantaneous price adjustment: $dp/dm=1$, $d\pi^e/dm=0$. Find an expression for $dr/dm$. Does an increase in the money supply lower the real interest rate?

**6.7. The liquidity trap.** Consider the following model. The dynamics of inflation are given by the continuous-time version of (6.23)–(6.24): $\dot{\pi}(t)=\lambda[y(t)-\overline{y}(t)]$, $\lambda>0$. The *IS* curve takes the traditional form, $y(t)=-[i(t)-\pi(t)]/\theta$, $\theta>0$. The central bank sets the interest rate according to (6.27), but subject to the constraint that the nominal interest rate cannot be negative: $i(t)=\max[0,\pi(t)+r(y(t)-\overline{y}(t),\pi(t))]$. For simplicity, normalize $\overline{y}(t)=0$ for all $t$.

　(a) Sketch the aggregate demand curve for this model—that is, the set of points in $(y,\pi)$ space that satisfy the *IS* equation and the rule above for the interest rate.

　(b) Let $(\widetilde{y},\widetilde{\pi})$ denote the point on the aggregate demand curve where $\pi+r(y,\pi)=0$. Sketch the paths of $y$ and $\pi$ over time if:

　　(i) $\widetilde{y}>0$, $\pi(0)>\widetilde{\pi}$, and $y(0)<0$.

　　(ii) $\widetilde{y}<0$ and $\pi(0)>\widetilde{\pi}$.

　　(iii) $\widetilde{y}>0$, $\pi(0)<\widetilde{\pi}$, and $y(0)<0$.[30]

> **[Note 30]**　See Section 12.7 for more on the zero lower bound on the nominal interest rate.

**6.8.** Consider the model in equations (6.29)–(6.32). Suppose, however, there are shocks to the *MP* equation but not the *IS* equation. Thus $r_t=by_t+u_t^{\text{MP}}$, $u_t^{\text{MP}}=\rho_{\text{MP}}u_{t-1}^{\text{MP}}+e_t^{\text{MP}}$ (where $-1<\rho_{\text{MP}}<1$ and $e^{\text{MP}}$ is white noise), and $y_t=E_ty_{t+1}-(r_t/\theta)$. Find the expression analogous to (6.37).

**6.9.** (a) Consider the model in equations (6.29)–(6.32). Solve the model using the method of undetermined coefficients. That is, conjecture that the solution takes the form $y_t=Au_t^{\text{IS}}$, and find the value that $A$ must take for the equations of the model to hold. (Hint: The fact that $y_t=Au_t^{\text{IS}}$ for all $t$ implies $E_ty_{t+1}=AE_tu_{t+1}^{\text{IS}}$.)

　(b) Now modify the *MP* equation to be $r_t=by_t+c\pi_t$. Conjecture that the solution takes the form $y_t=Au_t^{\text{IS}}+B\pi_{t-1}$, $\pi_t=Cu_t^{\text{IS}}+D\pi_{t-1}$. Find (but do not solve) four equations that $A$, $B$, $C$, and $D$ must satisfy for the equations of the model to hold.

**6.10.** Consider the model in equations (6.29)–(6.32). Suppose, however, that the $E_t[y_{t+1}]$ term in (6.31) is multiplied by a coefficient $\omega$, $0<\omega<1$, as in the hybrid *IS* curve, (6.28). What are the resulting expressions analogous to (6.37) and (6.38)?

**6.11. Multiple equilibria with menu costs.** (Ball and D. Romer, 1991.) Consider an economy consisting of many imperfectly competitive firms. The profits that a firm loses relative to what it obtains with $p_i=p^{\ast}$ are $K(p_i-p^{\ast})^2$, $K>0$. As usual, $p^{\ast}=p+\phi y$ and $y=m-p$. Each firm faces a fixed cost $Z$ of changing its nominal price.

　Initially $m$ is 0 and the economy is at its flexible-price equilibrium, which is $y=0$ and $p=m=0$. Now suppose $m$ changes to $m'$.

　(a) Suppose that fraction $f$ of firms change their prices. Since the firms that change their prices charge $p^{\ast}$ and the firms that do not charge 0, this implies $p=fp^{\ast}$. Use this fact to find $p$, $y$, and $p^{\ast}$ as functions of $m'$ and $f$.

　(b) Plot a firm's incentive to adjust its price, $K(0-p^{\ast})^2=Kp^{\ast 2}$, as a function of $f$. Be sure to distinguish the cases $\phi<1$ and $\phi>1$.

　(c) A firm adjusts its price if the benefit exceeds $Z$, does not adjust if the benefit is less than $Z$, and is indifferent if the benefit is exactly $Z$. Given this, can there be a situation where both adjustment by all firms and adjustment by no firms are equilibria? Can there be a situation where neither adjustment by all firms nor adjustment by no firms is an equilibrium?

**6.12.** Consider an economy consisting of many imperfectly competitive, price-setting firms. The profits of the representative firm, firm $i$, depend on aggregate output, $y$, and the firm's real price, $r_i$: $\pi_i=\pi(y,r_i)$, where $\pi_{22}<0$ (subscripts denote partial derivatives). Let $r^{\ast}(y)$ denote the profit-maximizing price as a function of $y$; note that $r^{\ast}(y)$ is characterized by $\pi_2(y,r^{\ast}(y))=0$.

　Assume that output is at some level $y_0$, and that firm $i$'s real price is $r^{\ast}(y_0)$. Now suppose there is a change in the money supply, and suppose that other firms do not change their prices and that aggregate output therefore changes to some new level, $y_1$.

　(a) Explain why firm $i$'s incentive to adjust its price is given by $G=\pi(y_1,r^{\ast}(y_1))-\pi(y_1,r^{\ast}(y_0))$.

　(b) Use a second-order Taylor approximation of this expression in $y_1$ around $y_1=y_0$ to show that $G\simeq-\pi_{22}(y_0,r^{\ast}(y_0))[r^{\ast\prime}(y_0)]^2(y_1-y_0)^2/2$.

　(c) What component of this expression corresponds to the degree of real rigidity? What component corresponds to the degree of insensitivity of the profit function?

**6.13. Indexation.** (This problem follows Ball, 1988.) Suppose production at firm $i$ is given by $Y_i=SL_i^\alpha$, where $S$ is a supply shock and $0<\alpha\le 1$. Thus in logs, $y_i=s+\alpha\ell_i$. Prices are flexible; thus (setting the constant term to 0 for simplicity), $p_i=w_i+(1-\alpha)\ell_i-s$. Aggregating the output and price equations yields $y=s+\alpha\ell$ and $p=w+(1-\alpha)\ell-s$. Wages are partially indexed to prices: $w=\theta p$, where $0\le\theta\le 1$. Finally, aggregate demand is given by $y=m-p$. $s$ and $m$ are independent, mean-zero random variables with variances $V_s$ and $V_m$.

　(a) What are $p$, $y$, $\ell$, and $w$ as functions of $m$ and $s$ and the parameters $\alpha$ and $\theta$? How does indexation affect the response of employment to monetary shocks? How does it affect the response to supply shocks?

　(b) What value of $\theta$ minimizes the variance of employment?

　(c) Suppose the demand for a single firm's output is $y_i=y-\eta(p_i-p)$. Suppose all firms other than firm $i$ index their wages by $w=\theta p$ as before, but that firm $i$ indexes its wage by $w_i=\theta_i p$. Firm $i$ continues to set its price as $p_i=w_i+(1-\alpha)\ell_i-s$. The production function and the pricing equation then imply that $y_i=y-\phi(w_i-w)$, where $\phi\equiv\alpha\eta/[\alpha+(1-\alpha)\eta]$.

　　(i) What is employment at firm $i$, $\ell_i$, as a function of $m$, $s$, $\alpha$, $\eta$, $\theta$, and $\theta_i$?

　　(ii) What value of $\theta_i$ minimizes the variance of $\ell_i$?

　　(iii) Find the Nash equilibrium value of $\theta$. That is, find the value of $\theta$ such that if aggregate indexation is given by $\theta$, the representative firm minimizes the variance of $\ell_i$ by setting $\theta_i=\theta$. Compare this value with the value found in part (b).

**6.14. Thick-market effects and coordination failure.** (This follows Diamond, 1982.)[31] Consider an island consisting of $N$ people and many palm trees. Each person is in one of two states, not carrying a coconut and looking for palm trees (state $P$) or carrying a coconut and looking for other people with coconuts (state $C$). If a person without a coconut finds a palm tree, he or she can climb the tree and pick a coconut; this has a cost (in utility units) of $c$. If a person with a coconut meets another person with a coconut, they trade and eat each other's coconuts; this yields $\overline{u}$ units of utility for each of them. (People cannot eat coconuts that they have picked themselves.)

> **[Note 31]**　The solution to this problem requires dynamic programming (see Section 11.4).

　A person looking for coconuts finds palm trees at rate $b$ per unit time. A person carrying a coconut finds trading partners at rate $aL$ per unit time, where $L$ is the total number of people carrying coconuts. $a$ and $b$ are exogenous.

　Individuals' discount rate is $r$. Focus on steady states; that is, assume that $L$ is constant.

　(a) Explain why, if everyone in state $P$ climbs a palm tree whenever he or she finds one, then $rV_P=b(V_C-V_P-c)$, where $V_P$ and $V_C$ are the values of being in the two states.

　(b) Find the analogous expression for $V_C$.

　(c) Solve for $V_C-V_P$, $V_C$, and $V_P$ in terms of $r$, $b$, $c$, $\overline{u}$, $a$, and $L$.

　(d) What is $L$, still assuming that anyone in state $P$ climbs a palm tree whenever he or she finds one? Assume for simplicity that $aN=2b$.

　(e) For what values of $c$ is it a steady-state equilibrium for anyone in state $P$ to climb a palm tree whenever he or she finds one? (Continue to assume $aN=2b$.)

　(f) For what values of $c$ is it a steady-state equilibrium for no one who finds a tree to climb it? Are there values of $c$ for which there is more than one steady-state equilibrium? If there are multiple equilibria, does one involve higher welfare than the other? Explain intuitively.

**6.15.** Consider the problem facing an individual in the Lucas model when $P_i/P$ is unknown. The individual chooses $L_i$ to maximize the expectation of $U_i$; $U_i$ continues to be given by equation (6.74).

　(a) Find the first-order condition for $Y_i$, and rearrange it to obtain an expression for $Y_i$ in terms of $E[P_i/P]$. Take logs of this expression to obtain an expression for $y_i$.

　(b) How does the amount of labor the individual supplies if he or she follows the certainty-equivalence rule in (6.83) compare with the optimal amount derived in part (a)? (Hint: How does $E[\ln(P_i/P)]$ compare with $\ln(E[P_i/P])$?)

　(c) Suppose that (as in the Lucas model) $\ln(P_i/P)=E[\ln(P_i/P)\mid P_i]+u_i$, where $u_i$ is normal with a mean of 0 and a variance that is independent of $P_i$. Show that this implies that $\ln\{E[(P_i/P)\mid P_i]\}=E[\ln(P_i/P)\mid P_i]+C$, where $C$ is a constant whose value is independent of $P_i$. (Hint: Note that $P_i/P=\exp\{E[\ln(P_i/P)\mid P_i]\}\exp(u_i)$, and show that this implies that the $y_i$ that maximizes expected utility differs from the certainty-equivalence rule in (6.83) only by a constant.)

**6.16. Observational equivalence.** (Sargent, 1976.) Suppose that the money supply is determined by $m_t=c'z_{t-1}+e_t$, where $c$ and $z$ are vectors and $e_t$ is an i.i.d. disturbance uncorrelated with $z_{t-1}$. $e_t$ is unpredictable and unobservable. Thus the expected component of $m_t$ is $c'z_{t-1}$, and the unexpected component is $e_t$.

　In setting the money supply, the Federal Reserve responds only to variables that matter for real activity; that is, the variables in $z$ directly affect $y$.

　Now consider the following two models: (i) Only unexpected money matters, so $y_t=a'z_{t-1}+be_t+v_t$; (ii) all money matters, so $y_t=\alpha'z_{t-1}+\beta m_t+\nu_t$. In each specification, the disturbance is i.i.d. and uncorrelated with $z_{t-1}$ and $e_t$.

　(a) Is it possible to distinguish between these two theories? That is, given a candidate set of parameter values under, say, model (i), are there parameter values under model (ii) that have the same predictions? Explain.

　(b) Suppose that the Federal Reserve also responds to some variables that do not directly affect output; that is, suppose $m_t=c'z_{t-1}+\gamma'w_{t-1}+e_t$ and that models (i) and (ii) are as before (with their distubances now uncorrelated with $w_{t-1}$ as well as with $z_{t-1}$ and $e_t$). In this case, is it possible to distinguish between the two theories? Explain.

**6.17.** Consider an economy consisting of some firms with flexible prices and some with rigid prices. Let $p^f$ denote the price set by a representative flexible-price firm and $p^r$ the price set by a representative rigid-price firm. Flexible-price firms set their prices after $m$ is known; rigid-price firms set their prices before $m$ is known. Thus flexible-price firms set $p^f=p_i^{\ast}=(1-\phi)p+\phi m$, and rigid-price firms set $p^r=Ep_i^{\ast}=(1-\phi)Ep+\phi Em$, where $E$ denotes the expectation of a variable as of when the rigid-price firms set their prices.

　Assume that fraction $q$ of firms have rigid prices, so that $p=qp^r+(1-q)p^f$.

　(a) Find $p^f$ in terms of $p^r$, $m$, and the parameters of the model ($\phi$ and $q$).

　(b) Find $p^r$ in terms of $Em$ and the parameters of the model.

　(c)　(i) Do anticipated changes in $m$ (that is, changes that are expected as of when rigid-price firms set their prices) affect $y$? Why or why not?

　　(ii) Do unanticipated changes in $m$ affect $y$? Why or why not?
