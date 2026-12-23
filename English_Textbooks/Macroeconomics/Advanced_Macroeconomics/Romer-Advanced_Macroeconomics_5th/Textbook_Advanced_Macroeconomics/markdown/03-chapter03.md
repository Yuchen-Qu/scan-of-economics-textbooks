---
title: "Chapter 3: Endogenous Growth"
book: "Romer, Advanced Macroeconomics, 5th Edition"
source_pdf: "D:/Document/textbooks/宏观经济学/高级宏观经济学/(David_Romer)_Advanced_Macroeconomics_5th_Edition.pdf"
pdf_pages: "118-167"
printed_pages: "99-148"
transcribed: "2026-11-29"
---

# Chapter 3　ENDOGENOUS GROWTH

The models we have seen so far do not provide satisfying answers to our central questions about economic growth. The models' principal result is a negative one: if capital's earnings reflect its contribution to output, then capital accumulation does not account for a large part of either long-run growth or cross-country income differences. And the only determinant of income in the models other than capital is a mystery variable, the “effectiveness of labor” ($A$), whose exact meaning is not specified and whose behavior is taken as exogenous.

　Thus if we are to make progress in understanding economic growth, we need to go further. The view of growth that is most in keeping with the models of Chapters 1 and 2 is that the effectiveness of labor represents knowledge or technology. Certainly it is plausible that technological progress is the reason that more output can be produced today from a given quantity of capital and labor than could be produced a century or two ago. This chapter therefore focuses on the accumulation of knowledge.

　One can think of the models we will consider in this chapter as elaborations of the Solow model and the models of Chapter 2. They treat capital accumulation and its role in production in ways that are similar to those earlier models. But they differ from the earlier models in explicitly interpreting the effectiveness of labor as knowledge and in modeling the determinants of its evolution over time.

　Sections 3.1 through 3.3 present and analyze a model where, paralleling the treatment of saving in the Solow model, the division of the economy's factors of production between knowledge accumulation and other activities is exogenous. We will investigate the dynamics of the economy and the determinants of long-run growth under various assumptions about how inputs combine to produce additions to knowledge. Section 3.4 then discusses different views about what determines the allocation of resources to knowledge production. Section 3.5 considers one specific model of that allocation in a model where growth is exogenous—the classic model of endogenous technological change of P. Romer (1990). Sections 3.6 and 3.7 then turn to empirical work: Section 3.6 examines the evidence about one key dimension on which different models of endogenous growth make sharply different predictions, and Section 3.7 considers an application of the models to the grand sweep of human history.

　Section 3.8 concludes by asking what we have learned about the central questions of growth theory. We will see that the conclusions are mixed. Models of knowledge accumulation provide a plausible and appealing explanation of worldwide growth, but they are of little help in understanding cross-country income differences. Chapter 4 is therefore devoted specifically to those differences.

## 3.1　Framework and Assumptions

### Overview

To model the accumulation of knowledge, we need to introduce a separate sector of the economy where new ideas are developed. We then need to model both how resources are divided between the sector where conventional output is produced and this new *research and development* (or *R&D*) sector, and how inputs into R&D produce new ideas.

　In our formal modeling, we will take a fairly mechanical view of the production of new technologies. Specifically, we will assume a largely standard production function in which labor, capital, and technology are combined to produce improvements in technology in a deterministic way. Of course, this is not a complete description of technological progress. But it is reasonable to think that, all else equal, devoting more resources to research yields more discoveries; this is what the production function captures. Since we are interested in growth over extended periods, modeling the randomness in technological progress would give little additional insight. And if we want to analyze the consequences of changes in other determinants of the success of R&D, we can introduce a shift parameter in the knowledge production function and examine the effects of changes in that parameter. The model provides no insight, however, concerning what those other determinants of the success of research activity are.

　We make two other major simplifications. First, both the R&D and goods production functions are assumed to be generalized Cobb–Douglas functions; that is, they are power functions, but the sum of the exponents on the inputs is not necessarily restricted to 1. Second, in the spirit of the Solow model, the model of Sections 3.1–3.3 takes the fraction of output saved and the fractions of the labor force and the capital stock used in the R&D sector as exogenous and constant. These assumptions do not change the model's main implications.

### Specifics

The model is a simplified version of the models of R&D and growth developed by P. Romer (1990), Grossman and Helpman (1991), and Aghion and Howitt (1992).[1] The model, like the others we have studied, involves four variables: labor ($L$), capital ($K$), technology ($A$), and output ($Y$). The model is set in continuous time. There are two sectors, a goods-producing sector where output is produced and an R&D sector where additions to the stock of knowledge are made. Fraction $a_L$ of the labor force is used in the R&D sector and fraction $1-a_L$ in the goods-producing sector. Similarly, fraction $a_K$ of the capital stock is used in R&D and the rest in goods production. Both $a_L$ and $a_K$ are exogenous and constant, and both are strictly between 0 and 1. Because the use of an idea or a piece of knowledge in one place does not prevent it from being used elsewhere, both sectors use the full stock of knowledge, $A$.

> **[Note 1]**　See also Uzawa (1965), Shell (1966, 1967), and Phelps (1966b).

　The quantity of output produced at time $t$ is thus

$$Y(t)=[(1-a_K)K(t)]^{\alpha}[A(t)(1-a_L)L(t)]^{1-\alpha},\qquad 0\le\alpha<1.\tag{3.1}$$

Aside from the $1-a_K$ and $1-a_L$ terms and the restriction to the Cobb–Douglas functional form, this production function is identical to those of our earlier models. Note that equation (3.1) implies constant returns to capital and labor: with a given technology, doubling the inputs doubles the amount that can be produced.

　The production of new ideas depends on the quantities of capital and labor engaged in research and on the level of technology. Given our assumption of generalized Cobb–Douglas production, we therefore write

$$\dot{A}(t)=B[a_KK(t)]^{\beta}[a_LL(t)]^{\gamma}A(t)^{\theta},\qquad B>0,\quad \beta\ge0,\quad \gamma\ge0,\tag{3.2}$$

where $B$ is a shift parameter.

　Notice that the production function for knowledge is not assumed to have constant returns to scale to capital and labor. The standard argument that there must be at least constant returns is a replication one: if the inputs double, the new inputs can do exactly what the old ones were doing, thereby doubling the amount produced. But in the case of knowledge production, exactly replicating what the existing inputs were doing would cause the same set of discoveries to be made twice, thereby leaving $\dot{A}$ unchanged. Thus it is possible that there are diminishing returns in R&D. At the same time, interactions among researchers, fixed setup costs, and so on may be important enough in R&D that doubling capital and labor more than doubles output. We therefore also allow for the possibility of increasing returns.

　The parameter $\theta$ reflects the effect of the existing stock of knowledge on the success of R&D. This effect can operate in either direction. On the one hand, past discoveries may provide ideas and tools that make future discoveries easier. In this case, $\theta$ is positive. On the other hand, the easiest discoveries may be made first. In this case, it is harder to make new discoveries when the stock of knowledge is greater, and so $\theta$ is negative. Because of these conflicting effects, no restriction is placed on $\theta$ in (3.2).

　As in the Solow model, the saving rate is exogenous and constant. In addition, depreciation is set to zero for simplicity. Thus,

$$\dot{K}(t)=sY(t),\qquad 0<s<1.\tag{3.3}$$

Likewise, we continue to treat population growth as exogenous and constant. For simplicity, we do not consider the possibility that it is negative. This implies

$$\dot{L}(t)=nL(t),\qquad n\ge0.\tag{3.4}$$

Finally, as in our earlier models, the initial levels of $A$, $K$, and $L$ are given and strictly positive. This completes the description of the model.[2]

> **[Note 2]**　The Solow model with Cobb–Douglas production is on the edge of the parameter space of the model: if $\beta$, $\gamma$, $a_K$, and $a_L$ are all 0 and $\theta$ is 1, the production function for knowledge becomes $\dot{A}=BA$ (which implies that $A$ grows at a constant rate), and the other equations of the model simplify to the corresponding equations of the Solow model.

　Because the model has two state variables whose behavior is endogenous, $K$ and $A$, it is more complicated to analyze than the Solow model. We therefore begin by considering the model without capital; that is, we set $\alpha$ and $\beta$ to zero. This case shows most of the model's central messages. We then turn to the general case.

## 3.2　The Model without Capital

### The Dynamics of Knowledge Accumulation

To eliminate capital from the model, we drop equation (3.3) and set $\alpha$ and $\beta$ to zero. The production function for output (equation [3.1]) becomes

$$Y(t)=A(t)(1-a_L)L(t).\tag{3.5}$$

Similarly, the production function for new knowledge (equation [3.2]) is now

$$\dot{A}(t)=B[a_LL(t)]^{\gamma}A(t)^{\theta}.\tag{3.6}$$

Population growth continues to be described by equation (3.4).

　Equation (3.5) implies that output per worker is proportional to $A$, and thus that the growth rate of output per worker equals the growth rate of $A$. We therefore focus on the dynamics of $A$, which are given by (3.6). This equation implies that the growth rate of $A$, denoted $g_A$, is

$$\begin{aligned}g_A(t)&\equiv\dot{A}(t)/A(t)\\&=Ba_L^{\gamma}L(t)^{\gamma}A(t)^{\theta-1}.\end{aligned}\tag{3.7}$$

Taking logs of both sides of (3.7) and differentiating the two sides with respect to time gives us an expression for the *growth rate* of $g_A$ (that is, for the growth rate of the growth rate of $A$):

$$\dot{g}_A(t)/g_A(t)=\gamma n+(\theta-1)g_A(t).\tag{3.8}$$

Multiplying both sides of this expression by $g_A(t)$ yields

$$\dot{g}_A(t)=\gamma ng_A(t)+(\theta-1)[g_A(t)]^{2}.\tag{3.9}$$

The initial values of $L$ and $A$ and the parameters of the model determine the initial value of $g_A$ (by [3.7]). Equation (3.9) then determines the subsequent behavior of $g_A$.

　To describe further how the growth rate of $A$ behaves (and thus to characterize the behavior of output per worker), we must distinguish among the cases $\theta<1$, $\theta>1$, and $\theta=1$. We discuss each in turn.

### Case 1: $\theta<1$

![FIGURE 3.1](../images/chapter03/fig3-1.png)

*FIGURE 3.1　The dynamics of the growth rate of knowledge when $\theta<1$*

Figure 3.1 shows the phase diagram for $g_A$ when $\theta$ is less than 1. That is, it plots $\dot{g}_A$ as a function of $A$ for this case. Because the production function for knowledge, (3.6), implies that $g_A$ is always positive, the diagram considers only positive values of $g_A$. As the diagram shows, equation (3.9) implies that for the case of $\theta$ less than 1, $\dot{g}_A$ is positive for small positive values of $g_A$ and negative for large values. We will use $g_A^{*}$ to denote the unique positive value of $g_A$ that implies that $\dot{g}_A$ is zero. From (3.9), $g_A^{*}$ is defined by $\gamma n+(\theta-1)g_A^{*}=0$. Solving this for $g_A^{*}$ yields

$$g_A^{*}=\frac{\gamma}{1-\theta}n.\tag{3.10}$$

　This analysis implies that regardless of the economy's initial conditions, $g_A$ converges to $g_A^{*}$. If the parameter values and the initial values of $L$ and $A$ imply $g_A(0)<g_A^{*}$, for example, $\dot{g}_A$ is positive; that is, $g_A$ is rising. It continues to rise until it reaches $g_A^{*}$. Similarly, if $g_A(0)>g_A^{*}$, then $g_A$ falls until it reaches $g_A^{*}$. Once $g_A$ reaches $g_A^{*}$, both $A$ and $Y/L$ grow steadily at rate $g_A^{*}$. Thus the economy is on a balanced growth path.

　This model is our first example of a model of *endogenous growth*. In this model, in contrast to the Solow, Ramsey, and Diamond models, the long-run growth rate of output per worker is determined within the model rather than by an exogenous rate of technological progress.

　The model implies that the long-run growth rate of output per worker, $g_A^{*}$, is an increasing function of the rate of population growth, $n$. Indeed, positive population growth is necessary for sustained growth of output per worker. This may seem troubling; for example, the growth rate of output per worker is not on average higher in countries with faster population growth. We will return to this issue after we consider the other cases of the model.

　Equation (3.10) also implies that the fraction of the labor force engaged in R&D does not affect long-run growth. This too may seem surprising: since growth is driven by technological progress and technological progress is endogenous, it is natural to expect an increase in the fraction of the economy's resources devoted to technological progress to increase long-run growth. To see why it does not, suppose there is a permanent increase in $a_L$ starting from a situation where $A$ is growing at rate $g_A^{*}$. This change is analyzed in Figure 3.2. $a_L$ does not enter expression (3.9) for $\dot{g}_A$: $\dot{g}_A(t)=\gamma ng_A(t)+(\theta-1)[\dot{g}_A(t)]^{2}$. Thus the rise in $a_L$ does not affect the curve showing $\dot{g}_A$ as a function of $g_A$. But $a_L$ does enter expression (3.7) for $g_A$: $g_A(t)=Ba_L^{\gamma}L(t)^{\gamma}A(t)^{\theta-1}$. The increase in $a_L$ therefore causes an immediate increase in $g_A$ but no change in $\dot{g}_A$ as a function of $g_A$. This is shown by the dotted arrow in Figure 3.2.

![FIGURE 3.2](../images/chapter03/fig3-2.png)

*FIGURE 3.2　The effects of an increase in $a_L$ when $\theta<1$*

　As the phase diagram shows, the increase in the growth rate of knowledge is not sustained. When $g_A$ is above $g_A^{*}$, $\dot{g}_A$ is negative. $g_A$ therefore returns gradually to $g_A^{*}$ and then remains there. This is shown by the solid arrows in the figure. Intuitively, the fact that $\theta$ is less than 1 means that the contribution of additional knowledge to the production of new knowledge is not strong enough to be self-sustaining.

　This analysis implies that, paralleling the impact of a rise in the saving rate on the path of output in the Solow model, the increase in $a_L$ results in a rise in $g_A$ followed by a gradual return to its initial level. That is, it has a level effect but not a growth effect on the path of $A$. This information is summarized in Figure 3.3.[3]

> **[Note 3]**　See Problem 3.1 for an analysis of how the change in $a_L$ affects the path of output.

![FIGURE 3.3](../images/chapter03/fig3-3.png)

*FIGURE 3.3　The impact of an increase in $a_L$ on the path of $A$ when $\theta<1$*

### Case 2: $\theta>1$

The second case to consider is $\theta$ greater than 1. This corresponds to the case where the production of new knowledge rises more than proportionally with the existing stock. Recall from equation (3.9) that $\dot{g}_A=\gamma ng_A+(\theta-1)g_A^{2}$. When $\theta$ exceeds 1, this equation implies that $\dot{g}_A$ is positive for all possible values of $g_A$. Further, it implies that $\dot{g}_A$ is increasing in $g_A$ (since $g_A$ must be positive). The phase diagram is shown in Figure 3.4.

![FIGURE 3.4](../images/chapter03/fig3-4.png)

*FIGURE 3.4　The dynamics of the growth rate of knowledge when $\theta>1$*

　The implications of this case for long-run growth are very different from those of the previous case. As the phase diagram shows, the economy exhibits ever-increasing growth rather than convergence to a balanced growth path. Intuitively, here knowledge is so useful in the production of new knowledge that each marginal increase in its level results in so much more new knowledge that the growth rate of knowledge rises rather than falls. Thus once the accumulation of knowledge begins—which it necessarily does in the model—the economy embarks on a path of ever-increasing growth.

　The impact of an increase in the fraction of the labor force engaged in R&D is now dramatic. From equation (3.7), an increase in $a_L$ causes an immediate increase in $g_A$, as before. But $\dot{g}_A$ is an increasing function of $g_A$; thus $\dot{g}_A$ rises as well. And the more rapidly $g_A$ rises, the more rapidly its growth rate rises. Thus the increase in $a_L$ causes the growth rate of $A$ to exceed what it would have been otherwise by an ever-increasing amount.

### Case 3: $\theta=1$

When $\theta$ is exactly equal to 1, existing knowledge is just productive enough in generating new knowledge that the production of new knowledge is proportional to the stock. In this case, expressions (3.7) and (3.9) for $g_A$ and $\dot{g}_A$ simplify to

$$g_A(t)=Ba_L^{\gamma}L(t)^{\gamma},\tag{3.11}$$

$$\dot{g}_A(t)=\gamma ng_A(t).\tag{3.12}$$

　If population growth is positive, $g_A$ is growing over time; in this case the dynamics of the model are similar to those when $\theta>1$.[4] If population growth is zero, on the other hand, $g_A$ is constant regardless of the initial situation. Thus there is no adjustment toward a balanced growth path: no matter where it begins, the economy immediately exhibits steady growth. As equations (3.5) and (3.11) show, the growth rates of knowledge, output, and output per worker are all equal to $Ba_L^{\gamma}L^{\gamma}$ in this case. Thus changes in $a_L$ affect the long-run growth rate of the economy.

> **[Note 4]**　In the cases of $\theta>1$ and of $\theta=1$ and $n>0$, the model implies not merely that growth is increasing, but that it rises so fast that output reaches infinity in a finite amount of time. Consider, for example, the case of $\theta>1$ with $n=0$. One can check that $A(t)=c_1/(c_2-t)^{1/(\theta-1)}$, with $c_1=1/[(\theta-1)Ba_L^{\gamma}L^{\gamma}]^{1/(\theta-1)}$ and $c_2$ chosen so that $A(0)$ equals the initial value of $A$, satisfies (3.6). Thus $A$ explodes at time $c_2$. Since output cannot actually reach infinity in a finite time, this implies that the model must break down at some point. But it does not mean that it cannot provide a good description over the relevant range. Indeed, Section 3.7 presents evidence that a model similar to this one provides a good approximation to historical data over many thousands of years.

　Since the output good in this economy has no use other than in consumption, it is natural to think of it as being entirely consumed. Thus $1-a_L$ is the fraction of society's resources devoted to producing goods for current consumption, and $a_L$ is the fraction devoted to producing a good (namely, knowledge) that is useful for producing output in the future. Thus one can think of $a_L$ as a measure of the saving rate in this economy.

　With this interpretation, the case of $\theta=1$ and $n=0$ provides a simple example of a model where the saving rate affects long-run growth. Models of this form are known as *linear growth models*; for reasons that will become clear in Section 3.4, they are also known as *$Y=AK$ models*. Because of their simplicity, linear growth models have received a great deal of attention in work on endogenous growth.

### The Importance of Returns to Scale to Produced Factors

The reason that the three cases have such different implications is that whether $\theta$ is less than, greater than, or equal to 1 determines whether there are decreasing, increasing, or constant returns to scale to *produced* factors of production. The growth of labor is exogenous, and we have eliminated capital from the model; thus knowledge is the only produced factor. There are constant returns to knowledge in goods production. Thus whether there are on the whole increasing, decreasing, or constant returns to knowledge in this economy is determined by the returns to scale to knowledge in knowledge production—that is, by $\theta$.

　To see why the returns to the produced input are critical to the behavior of the economy, suppose that the economy is on some path, and suppose there is an exogenous increase in $A$ of 1 percent. If $\theta$ is exactly equal to 1, $\dot{A}$ grows by 1 percent as well: knowledge is just productive enough in the production of new knowledge that the increase in $A$ is self-sustaining. Thus the jump in $A$ has no effect on its growth rate. If $\theta$ exceeds 1, the 1 percent increase in $A$ causes more than a 1 percent increase in $\dot{A}$. Thus in this case the increase in $A$ raises the growth rate of $A$. Finally, if $\theta$ is less than 1, the 1 percent increase in $A$ results in an increase of less than 1 percent in $\dot{A}$, and so the growth rate of knowledge falls.

### The Importance of Population Growth

Recall that when $\theta<1$, the model has the surprising implication that positive population growth is necessary for long-run growth in income per person, and that the economy's long-run growth rate is increasing in population growth. The other cases have similar implications. When $\theta=1$ and $n=0$, long-run growth is an increasing function of the *level* of population. And when $\theta>1$ (or $\theta=1$ and $n>0$), one can show that an increase in population growth causes income per person to be higher than it otherwise would have been by an ever-increasing amount.

　To understand these results, consider equation (3.7) for knowledge accumulation: $g_A(t)=Ba_L^{\gamma}L(t)^{\gamma}A(t)^{\theta-1}$. Built into this expression is the completely natural idea that when there are more people to make discoveries, more discoveries are made. And when more discoveries are made, the stock of knowledge grows faster, and so (all else equal) output per person grows faster. In the particular case of $\theta=1$ and $n=0$, this effect operates in a special way: long-run growth is increasing in the level of population. When $\theta$ is greater than 1, the effect is even more powerful, as increases in the level or growth rate of population lead to ever-rising increases in growth. When $\theta$ is less than 1, there are decreasing returns to scale to produced factors, and so the implication is slightly different. In this case, although knowledge may be helpful in generating new knowledge, the generation of new knowledge rises less than proportionally with the existing stock. Thus without something else making an increasing contribution to knowledge production, growth would taper off. Because people contribute to knowledge production, population growth provides that something else: positive population growth is needed for long-run growth, and the rate of long-run growth is increasing in the rate of population growth.

　A natural interpretation of the model (which we will return to at the end of the chapter) is that $A$ represents knowledge that can be used anywhere in the world. With this interpretation, the model does not imply that countries with larger populations, or countries with greater population growth, enjoy greater income growth; it only implies that higher worldwide population growth raises worldwide income growth. This implication is plausible: because people are an essential input into producing knowledge, it makes sense that, at least up to the point where resource limitations (which are omitted from the model) become important, higher population growth is beneficial to the growth of worldwide knowledge.

## 3.3　The General Case

We now want to reintroduce capital into the model and determine how this modifies the earlier analysis. Thus the model is now described by equations (3.1)–(3.4) rather than by (3.4)–(3.6).

### The Dynamics of Knowledge and Capital

As mentioned above, when the model includes capital, there are two endogenous state variables, $A$ and $K$. Paralleling our analysis of the simple model, we focus on the dynamics of the growth rates of $A$ and $K$. Substituting the production function, (3.1), into the expression for capital accumulation, (3.3), yields

$$\dot{K}(t)=s(1-a_K)^{\alpha}(1-a_L)^{1-\alpha}K(t)^{\alpha}A(t)^{1-\alpha}L(t)^{1-\alpha}.\tag{3.13}$$

Dividing both sides by $K(t)$ and defining $c_K\equiv s(1-a_K)^{\alpha}(1-a_L)^{1-\alpha}$ gives us

$$\begin{aligned}g_K(t)&\equiv\frac{\dot{K}(t)}{K(t)}\\&=c_K\left[\frac{A(t)L(t)}{K(t)}\right]^{1-\alpha}.\end{aligned}\tag{3.14}$$

Taking logs of both sides and differentiating with respect to time yields

$$\frac{\dot{g}_K(t)}{g_K(t)}=(1-\alpha)[g_A(t)+n-g_K(t)].\tag{3.15}$$

From (3.13), $g_K$ is always positive. Thus $g_K$ is rising if $g_A+n-g_K$ is positive, falling if this expression is negative, and constant if it is zero. This information is summarized in Figure 3.5. In $(g_A,g_K)$ space, the locus of points where $g_K$ is constant has an intercept of $n$ and a slope of 1. Above the locus, $g_K$ is falling; below the locus, it is rising.

![FIGURE 3.5](../images/chapter03/fig3-5.png)

*FIGURE 3.5　The dynamics of the growth rate of capital in the general version of the model*

Similarly, dividing both sides of equation (3.2), $\dot{A}=B(a_KK)^{\beta}(a_LL)^{\gamma}A^{\theta}$, by $A$ yields an expression for the growth rate of $A$:

$$g_A(t)=c_AK(t)^{\beta}L(t)^{\gamma}A(t)^{\theta-1},\tag{3.16}$$

where $c_A\equiv Ba_K^{\beta}a_L^{\gamma}$. Aside from the presence of the $K^{\beta}$ term, this is essentially the same as equation (3.7) in the simple version of the model. Taking logs and differentiating with respect to time gives

$$\frac{\dot{g}_A(t)}{g_A(t)}=\beta g_K(t)+\gamma n+(\theta-1)g_A(t).\tag{3.17}$$

Thus $g_A$ is rising if $\beta g_K+\gamma n+(\theta-1)g_A$ is positive, falling if it is negative, and constant if it is zero. This is shown in Figure 3.6. The set of points where $g_A$ is constant has an intercept of $-\gamma n/\beta$ and a slope of $(1-\theta)/\beta$.[5] Above this locus, $g_A$ is rising; and below the locus, it is falling.

> **[Note 5]**　The figure is drawn for the case of $\theta<1$, so the slope is shown as positive.

![FIGURE 3.6](../images/chapter03/fig3-6.png)

*FIGURE 3.6　The dynamics of the growth rate of knowledge in the general version of the model*

　The production function for output (equation [3.1]) exhibits constant returns to scale in the two produced factors of production, capital and knowledge. Thus whether there are on net increasing, decreasing, or constant returns to scale to the produced factors depends on their returns to scale in the production function for knowledge, equation (3.2). As that equation shows, the degree of returns to scale to $K$ and $A$ in knowledge production is $\beta+\theta$: increasing both $K$ and $A$ by a factor of $X$ increases $\dot{A}$ by a factor of $X^{\beta+\theta}$. Thus the key determinant of the economy's behavior is now not how $\theta$ compares with 1, but how $\beta+\theta$ compares with 1. We will limit our attention to the cases of $\beta+\theta<1$ and of $\beta+\theta=1$ with $n=0$. The remaining cases ($\beta+\theta>1$ and $\beta+\theta=1$ with $n>0$) have implications similar to those of $\theta>1$ in the simple model; they are considered in Problem 3.6.

### Case 1: $\beta+\theta<1$

If $\beta+\theta$ is less than 1, $(1-\theta)/\beta$ is greater than 1. Thus the locus of points where $\dot{g}_A=0$ is steeper than the locus where $\dot{g}_K=0$. This case is shown in Figure 3.7. The initial values of $g_A$ and $g_K$ are determined by the parameters of the model and by the initial values of $A$, $K$, and $L$. Their dynamics are then as shown in the figure.

![FIGURE 3.7](../images/chapter03/fig3-7.png)

*FIGURE 3.7　The dynamics of the growth rates of capital and knowledge when $\beta+\theta<1$*

　Figure 3.7 shows that regardless of where $g_A$ and $g_K$ begin, they converge to Point E in the diagram. Both $\dot{g}_A$ and $\dot{g}_K$ are zero at this point. Thus the values of $g_A$ and $g_K$ at Point E, which we denote $g_A^{*}$ and $g_K^{*}$, must satisfy

$$g_A^{*}+n-g_K^{*}=0\tag{3.18}$$

and

$$\beta g_K^{*}+\gamma n+(\theta-1)g_A^{*}=0.\tag{3.19}$$

Rewriting (3.18) as $g_K^{*}=g_A^{*}+n$ and substituting into (3.19) yields

$$\beta g_A^{*}+(\beta+\gamma)n+(\theta-1)g_A^{*}=0,\tag{3.20}$$

or

$$g_A^{*}=\frac{\beta+\gamma}{1-(\theta+\beta)}n.\tag{3.21}$$

From above, $g_K^{*}$ is simply $g_A^{*}+n$. Equation (3.1) then implies that when $A$ and $K$ are growing at these rates, output is growing at rate $g_K^{*}$. Output per worker is therefore growing at rate $g_A^{*}$.

　This case is similar to the case when $\theta$ is less than 1 in the version of the model without capital. Here, as in that case, the long-run growth rate of the economy is endogenous, and again long-run growth is an increasing function of population growth and is zero if population growth is zero. The fractions of the labor force and the capital stock engaged in R&D, $a_L$ and $a_K$, do not affect long-run growth; nor does the saving rate, $s$. The reason that these parameters do not affect long-run growth is essentially the same as the reason that $a_L$ does not affect long-run growth in the simple version of the model.[6]

> **[Note 6]**　See Problem 3.4 for a more detailed analysis of the impact of a change in the saving rate in this model.

![FIGURE 3.8](../images/chapter03/fig3-8.png)

*FIGURE 3.8　The dynamics of the growth rates of capital and knowledge when $\beta+\theta=1$ and $n=0$*

　Models like this one and like the model without capital in the case of $\theta<1$ are often referred to as *semi-endogenous growth models*. On the one hand, long-run growth arises endogenously in the model. On the other, it depends only on population growth and parameters of the knowledge production function, and is unaffected by any other parameters of the model. Thus, as the name implies, growth seems only somewhat endogenous.

### Case 2: $\beta+\theta=1$ and $n=0$

We have seen that the locus of points where $\dot{g}_K=0$ is given by $g_K=g_A+n$, and that the locus of points where $\dot{g}_A=0$ is given by $g_K=-(\gamma n/\beta)+[(1-\theta)/\beta]g_A$. When $\beta+\theta$ is 1 and $n$ is 0, both expressions simplify to $g_K=g_A$. That is, in this case the two loci lie directly on top of each other: both are given by the 45-degree line. Figure 3.8 shows the dynamics of the economy in this case.

　As the figure shows, regardless of where the economy begins, the dynamics of $g_A$ and $g_K$ carry them to the 45-degree line. Once that happens, $g_A$ and $g_K$ are constant, and the economy is on a balanced growth path. As in the case of $\theta=1$ and $n=0$ in the model without capital, the phase diagram does not tell us what balanced growth path the economy converges to. One can show, however, that the economy has a unique balanced growth path for a given set of parameter values, and that the economy's growth rate on that path is a complicated function of the parameters. Increases in the saving rate and in the size of the population increase this long-run growth rate; the intuition is essentially the same as the intuition for why increases in $a_L$ and $L$ increase long-run growth when there is no capital. And because changes in $a_L$ and $a_K$ involve shifts of resources between goods production (and hence investment) and R&D, they have ambiguous effects on long-run growth. Unfortunately, the derivation of the long-run growth rate is tedious and not particularly insightful. Thus we will not work through the details.[7] Because long-run growth depends on a wide range of parameters, models like this one, as well as the model of the previous section when $\theta\ge1$ and the model of this section when $\beta+\theta>1$ or $\beta+\theta=1$ and $n>0$, are known as *fully endogenous growth models*.

> **[Note 7]**　See Problem 3.5.

## 3.4　The Nature of Knowledge and the Determinants of the Allocation of Resources to R&D

### Overview

The previous analysis takes the saving rate, $s$, and the fractions of inputs devoted to R&D, $a_L$ and $a_K$, as given. The models of Chapter 2 (and of Chapter 8 as well) show the ingredients needed to make $s$ endogenous. This leaves the question of what determines $a_L$ and $a_K$. This section is devoted to that issue.

　So far we have simply described the “$A$” variable produced by R&D as knowledge. But knowledge comes in many forms. It is useful to think of there being a continuum of types of knowledge, ranging from the highly abstract to the highly applied. At one extreme is basic scientific knowledge with broad applicability, such as the Pythagorean theorem and the germ theory of disease. At the other extreme is knowledge about specific goods, such as how to start a particular lawn mower on a cold morning. There are a wide range of ideas in between, from the design of the transistor or the invention of the record player to an improved layout for the kitchen of a fast-food restaurant or a recipe for a better-tasting soft drink.

　Many of these different types of knowledge play important roles in economic growth. Imagine, for example, that 100 years ago there had been a halt to basic scientific progress, or to the invention of applied technologies useful in broad classes of goods, or to the invention of new products, or to improvements in the design and use of products after their invention. These changes would have had different effects on growth, and those effects would have occurred with different lags, but it seems likely that all of them would have led to substantial reductions in growth.

　There is no reason to expect the determinants of the accumulation of these different types of knowledge to be the same: the forces underlying, for example, the advancement of basic mathematics differ from those behind improvements in the design of fast-food restaurants. There is thus no reason to expect a unified theory of the growth of knowledge. Rather, we should expect to find various factors underlying the accumulation of different types of knowledge.

　At the same time, all types of knowledge share one essential feature: they are *nonrival*. That is, the use of an item of knowledge, whether it is the Pythagorean theorem or a soft-drink recipe, in one application makes its use by someone else no more difficult. Conventional private economic goods, in contrast, are *rival*: the use of, say, an item of clothing by one individual precludes its simultaneous use by someone else.

　An immediate implication of this fundamental property of knowledge is that the production and allocation of knowledge cannot be completely governed by competitive market forces. The marginal cost of supplying an item of knowledge to an additional user, once the knowledge has been discovered, is zero. Thus the rental price of knowledge in a competitive market is zero. But then the creation of knowledge could not be motivated by the desire for private economic gain. It follows that either knowledge is sold at above its marginal cost or its development is not motivated by market forces.

　Although all knowledge is nonrival, it is heterogeneous along a second dimension: *excludability*. A good is excludable if it is possible to prevent others from using it. Thus conventional private goods are excludable: the owner of a piece of clothing can prevent others from using it.

　In the case of knowledge, excludability depends both on the nature of the knowledge itself and on economic institutions governing property rights. Patent laws, for example, give inventors rights over the use of their designs and discoveries. Under a different set of laws, inventors’ ability to prevent the use of their discoveries by others might be smaller. To give another example, copyright laws give an author who finds a better organization for a textbook little ability to prevent other authors from adopting that organization. Thus the excludability of the superior organization is limited. (Because, however, the copyright laws prevent other authors from simply copying the entire textbook, adoption of the improved organization requires some effort; as a result there is some degree of excludability, and thus some potential to earn a return from the superior organization.) But it would be possible to alter the law to give authors stronger rights concerning the use of similar organizations by others.

　In some cases, excludability is more dependent on the nature of the knowledge and less dependent on the legal system. The recipe for Coca-Cola is sufficiently complex that it can be kept secret without copyright or patent protection. The technology for recording television programs onto videocassette is sufficiently simple that the makers of the programs were unable to prevent viewers from recording the programs (and the “knowledge” they contained) even before courts ruled that such recording for personal use is legal.

　The degree of excludability is likely to have a strong influence on how the development and allocation of knowledge depart from perfect competition. If a type of knowledge is entirely nonexcludable, there can be no private gain in its development; thus R&D in these areas must come from elsewhere. But when knowledge is excludable, the producers of new knowledge can license the right to use the knowledge at positive prices, and hence hope to earn positive returns on their R&D efforts.

　With these broad remarks, we can now turn to a discussion of some of the major forces governing the allocation of resources to the development of knowledge. Four forces have received the most attention: support for basic scientific research, private incentives for R&D and innovation, alternative opportunities for talented individuals, and learning-by-doing.

### Support for Basic Scientific Research

Basic scientific knowledge has traditionally been made available relatively freely; the same is true of the results of much of the research undertaken in such institutions as modern universities and medieval monasteries. Thus this research is not motivated by the desire to earn private returns in the market. Instead it is supported by governments, charities, and wealthy individuals and is pursued by individuals motivated by this support, by desire for fame, and perhaps even by love of knowledge.

　The economics of this type of knowledge are relatively straightforward. Since it is useful in production and is given away at zero cost, it has a positive externality. Thus its production should be subsidized.[8] If one added, for example, the infinitely lived households of the Ramsey model to a model of growth based on this view of knowledge accumulation, one could compute the optimal research subsidy. Phelps (1966b) and Shell (1966) provide examples of this type of analysis.

> **[Note 8]**　This implication makes academics sympathetic to this view of knowledge.

### Private Incentives for R&D and Innovation

Many innovations, ranging from the introductions of entirely new products to small improvements in existing goods, receive little or no external support and are motivated almost entirely by the desire for private gain. The modeling of these private R&D activities and of their implications for economic growth has been the subject of considerable research; important examples include P. Romer (1990), Grossman and Helpman (1991), and Aghion and Howitt (1992).

　As described above, for R&D to result from economic incentives, the knowledge that is created must be at least somewhat excludable. Thus the developer of a new idea has some degree of market power. Typically, the developer is modeled as having exclusive control over the use of the idea and as licensing its use to the producers of final goods. The fee that the innovator can charge for the use of the idea is limited by the usefulness of the idea in production, or by the possibility that others, motivated by the prospect of high returns, will devote resources to learning the idea. The quantities of the factors of production engaged in R&D are modeled in turn as resulting from factor movements that equate the private factor payments in R&D with the factor payments in the production of final goods.

　Since economies like these are not perfectly competitive, their equilibria are not in general optimal. In particular, the decentralized equilibria may have inefficient divisions of resources between R&D and conventional goods production. There are in fact three distinct externalities from R&D: the *consumer-surplus* effect, the *business-stealing* effect, and the *R&D* effect.

　The consumer-surplus effect is that the individuals or firms licensing ideas from innovators obtain some surplus, since innovators cannot engage in perfect price discrimination. Thus this is a positive externality from R&D.

　The business-stealing effect is that the introduction of a superior technology typically makes existing technologies less attractive, and therefore harms the owners of those technologies. This externality is negative.[9]

> **[Note 9]**　Both the consumer-surplus and business-stealing effects are pecuniary externalities: they operate through markets rather than outside them. As described in Section 2.4, such externalities do not cause inefficiency in a competitive market. For example, the fact that an individual’s love of carrots drives up the price of carrots harms other carrot buyers, but benefits carrot producers. In the competitive case, these harms and benefits balance, and so the competitive equilibrium is Pareto efficient. But when there are departures from perfect competition, pecuniary externalities can cause inefficiency.

　Finally, the R&D effect is that innovators are generally assumed not to control the use of their knowledge in the production of additional knowledge. In terms of the model of the previous section, innovators are assumed to earn returns on the use of their knowledge in goods production (equation [3.1]) but not in knowledge production (equation [3.2]). Thus the development of new knowledge has a positive externality on others engaged in R&D.

　The net effect of these three externalities is ambiguous. It is possible to construct examples where the business-stealing externality outweighs both the consumer-surplus and R&D externalities. In this case the incentives to capture the profits being earned by other innovators cause too many resources to be devoted to R&D. The result is that the economy’s equilibrium growth rate may be inefficiently high (Aghion and Howitt, 1992). It is generally believed, however, that the normal situation is for the overall externality from R&D to be positive. In this case the equilibrium level of R&D is inefficiently low, and R&D subsidies can increase welfare.

　There can be additional externalities as well. For example, if innovators have only incomplete control over the use of their ideas in goods production (that is, if there is only partial excludability), there is an additional reason that the private return to R&D is below the social return. On the other hand, the fact that the first individual to create an invention is awarded exclusive rights to the invention can create excessive incentives for some kinds of R&D; for example, the private returns to activities that cause one inventor to complete an invention just ahead of a competitor can exceed the social returns.

　In Section 3.5, we will investigate a specific model where R&D is motivated by the private returns from innovation. This investigation serves several purposes. First, and probably most important, it shows the inner workings of a model of this type and illustrates some of the tools used in constructing and analyzing the models. Second, it allows us to see how various forces can affect the division of the economy’s resources between R&D and other activities. And third, it shows how equilibrium and optimal R&D differ in a particular setting.

### Alternative Opportunities for Talented Individuals

Baumol (1990) and Murphy, Shleifer, and Vishny (1991) observe that major innovations and advances in knowledge are often the result of the work of extremely talented individuals. They also observe that such individuals typically have choices other than just pursuing innovations and producing goods. These observations suggest that the economic incentives and social forces influencing the activities of highly talented individuals may be important to the accumulation of knowledge.

　Baumol takes a historical view of this issue. He argues that, in various places and times, military conquest, political and religious leadership, tax collection, criminal activity, philosophical contemplation, financial dealings, and manipulation of the legal system have been attractive to the most talented members of society. He also argues that these activities often have negligible (or even negative) social returns. That is, his argument is that these activities are often forms of *rent-seeking*—attempts to capture existing wealth rather than to create new wealth. Finally, he argues that there has been a strong link between how societies direct the energies of their most able members and whether the societies flourish over the long term.

　Murphy, Shleifer, and Vishny provide a general discussion of the forces that influence talented individuals’ decisions whether to pursue activities that are socially productive. They emphasize three factors in particular. The first is the size of the relevant market: the larger is the market from which a talented individual can reap returns, the greater are the incentives to enter a given activity. Thus, for example, low transportation costs and an absence of barriers to trade encourage entrepreneurship; poorly defined property rights that make much of an economy’s wealth vulnerable to expropriation encourage rent-seeking. The second factor is the degree of diminishing returns. Activities whose scale is limited by the entrepreneur’s time (performing surgeries, for example) do not offer the same potential returns as activities whose returns are limited only by the scale of the market (creating inventions, for instance). Thus, for example, well-functioning capital markets that permit firms to expand rapidly tend to promote entrepreneurship over rent-seeking. The final factor is the ability to keep the returns from one’s activities. Thus, clear property rights tend to encourage entrepreneurship, whereas legally sanctioned rent-seeking (through government or religion, for example) tends to encourage socially unproductive activities.

### Learning-by-Doing

The final determinant of knowledge accumulation is somewhat different in character. The central idea is that, as individuals produce goods, they inevitably think of ways of improving the production process. For example, Arrow (1962) cites the empirical regularity that after a new airplane design is introduced, the time required to build the frame of the marginal aircraft is inversely proportional to the cube root of the number of aircraft of that model that have already been produced; this improvement in productivity occurs without any evident innovations in the production process. Thus the accumulation of knowledge occurs in part not as a result of deliberate efforts, but as a side effect of conventional economic activity. This type of knowledge accumulation is known as *learning-by-doing*.

　When learning-by-doing is the source of technological progress, the rate of knowledge accumulation depends not on the fraction of the economy’s resources engaged in R&D, but on how much new knowledge is generated by conventional economic activity. Analyzing learning-by-doing therefore requires some changes to our model. All inputs are now engaged in goods production; thus the production function becomes

$$Y(t)=K(t)^{\alpha}[A(t)L(t)]^{1-\alpha}.\tag{3.22}$$

　The simplest case of learning-by-doing is when learning occurs as a side effect of the production of new capital. With this formulation, since the increase in knowledge is a function of the increase in capital, the stock of knowledge is a function of the stock of capital. Thus there is only one state variable.[10] Making our usual choice of a power function, we have

$$A(t)=BK(t)^{\phi},\quad B>0,\quad \phi>0.\tag{3.23}$$

> **[Note 10]**　See Problem 3.7 for the case in which knowledge accumulation occurs as a side effect of goods production rather than of capital accumulation.

　Equations (3.22)–(3.23), together with (3.3)–(3.4) describing the accumulation of capital and labor, characterize the economy.

　To analyze this economy, begin by substituting (3.23) into (3.22). This yields

$$Y(t)=K(t)^{\alpha}B^{1-\alpha}K(t)^{\phi(1-\alpha)}L(t)^{1-\alpha}.\tag{3.24}$$

　Since $\dot{K}(t)=sY(t)$ (equation [3.3]), the dynamics of $K$ are given by

$$\dot{K}(t)=sB^{1-\alpha}K(t)^{\alpha}K(t)^{\phi(1-\alpha)}L(t)^{1-\alpha}.\tag{3.25}$$

　In our model of knowledge accumulation without capital in Section 3.2, the dynamics of $A$ are given by $\dot{A}(t)=B[a_LL(t)]^{\gamma}A(t)^{\theta}$ (equation [3.6]). Comparing equation (3.25) of the learning-by-doing model with this equation shows that the structures of the two models are similar. In the model of Section 3.2, there is a single productive input, knowledge. Here, we can think of there also being only one productive input, capital. As equations (3.6) and (3.25) show, the dynamics of the two models are essentially the same. Thus we can use the results of our analysis of the earlier model to analyze this one. There, the key determinant of the economy’s dynamics is how $\theta$ compares with 1. Here, by analogy, it is how $\alpha+\phi(1-\alpha)$ compares with 1, which is equivalent to how $\phi$ compares with 1.

　If $\phi$ is less than 1, the long-run growth rate of the economy is a function of the rate of population growth, $n$. If $\phi$ is greater than 1, there is explosive growth. And if $\phi$ equals 1, there is explosive growth if $n$ is positive and steady growth if $n$ equals 0.

　Once again, a case that has received particular attention is $\phi=1$ and $n=0$. In this case, the production function (equation [3.24]) becomes

$$Y(t)=bK(t),\quad b\equiv B^{1-\alpha}L^{1-\alpha}.\tag{3.26}$$

　Capital accumulation is therefore given by

$$\dot{K}(t)=sbK(t).\tag{3.27}$$

　As in the similar cases we have already considered, the dynamics of this economy are straightforward. Equation (3.27) immediately implies that $K$ grows steadily at rate $sb$. And since output is proportional to $K$, it also grows at this rate. Thus we have another example of a model in which long-run growth is endogenous and depends on the saving rate. Moreover, since $b$ is the inverse of the capital-output ratio, which is easy to measure, the model makes predictions about the *size* of the saving rate’s impact on growth—an issue we will return to in Section 3.6.

　In this model, the saving rate affects long-run growth because the contribution of capital is larger than its conventional contribution: increased capital raises output not only through its direct role in production (the $K^{\alpha}$ term in [3.24]), but also by indirectly contributing to the development of new ideas and thereby making all other capital more productive (the $K^{\phi(1-\alpha)}$ term in [3.24]). Because the production function in these models is often written using the symbol “$A$” rather than the “$b$” used in (3.26), these models are often referred to as “$Y=AK$” models.[11]

> **[Note 11]**　The model in P. Romer (1986) that launched new growth theory is closely related to our learning-by-doing model with $\phi=1$ and $n=0$. There are two main differences. First, the role played by physical capital here is played by knowledge in Romer’s model: privately controlled knowledge both contributes directly to production at a particular firm and adds to aggregate knowledge, which contributes to production at all firms. Second, knowledge accumulation occurs through a separate production function rather than through forgone output; there are increasing returns to knowledge in goods production and (asymptotically) constant returns in knowledge accumulation. As a result, the economy converges to a constant growth rate.

## 3.5　The Romer Model

### Overview

In this section we consider a specific model where the allocation of resources to R&D is built up from microeconomic foundations: the model of P. Romer (1990) of endogenous technological change. In this model, R&D is undertaken by profit-maximizing economic actors. That R&D fuels growth, which in turn affects the incentives for devoting resources to R&D.

　As we know from the previous section, any model where the creation of knowledge is motivated by the returns that the knowledge commands in the market must involve departures from perfect competition: if knowledge is sold at marginal cost, the creators of knowledge earn negative profits. Romer deals with this issue by assuming that knowledge consists of distinct ideas and that inputs into production that embody different ideas are imperfect substitutes. He also assumes that the developer of an idea has monopoly rights to the use of the idea. These assumptions imply that the developer can charge a price above marginal cost for the use of his or her idea. The resulting profits provide the incentives for R&D.

　The assumptions of imperfect substitutability and monopoly power add complexity to the model. To keep things as simple as possible, the variant of Romer's model we will consider is constructed so that its aggregate behavior is similar to the model in Section 3.2 in the special case of $\theta=1$ and $n=0$. The reason for constructing the model this way is not any evidence that this is a particularly realistic case. Rather, it is that it simplifies the analysis dramatically. Models of this type exhibit no *transition dynamics*. In response to a shock, the economy jumps immediately to its new balanced growth path. This feature makes it easier to characterize exactly how various changes affect the economy and to explicitly compute both the equilibrium and optimal allocations of resources to R&D.

　Two types of simplifications are needed to give the model these aggregate properties. The first are assumptions about functional forms and parameter values, analogous to the assumptions of $\theta=1$ and $n=0$ in our earlier model. The other is the elimination of all types of physical and human capital. In versions of Romer's model that include capital, there is generally some long-run equilibrium ratio of capital to the stock of ideas. Any disturbance that causes the actual ratio to differ from the long-run equilibrium ratio then sets off transition dynamics.

### The Ethier Production Function and the Returns to Knowledge Creation

The first step in presenting the model is to describe how knowledge creators have market power. Thus for the moment, we take the level of knowledge as given and describe how inputs embodying different ideas combine to produce final output.

　There is an infinity of potential specialized inputs into production. For concreteness, one can think of each input as a chemical compound and each idea as the formula for a particular compound. When more ideas are used, more output is produced from a given quantity of inputs. For example, if output is initially produced with a single compound, adding an equal amount of a second compound yields more output than just doubling the amount of the first compound. Thus there is a benefit to new ideas.

　Specifically, assume that there is a range of ideas that are currently available that extends from 0 to $A$, where $A>0$. (In a moment, $A$ will be a function of time. But here we are looking at the economy at a point in time, and so it is simplest to leave out the time argument.) When an idea is available, the input into production embodying the idea can be produced using a technology that transforms labor one-for-one into the input. Thus we will use $L(i)$ to denote both the quantity of labor devoted to producing input $i$ and the quantity of input $i$ that goes into final-goods production. For ideas that have not yet been discovered (that is, for $i>A$), inputs embodying the ideas cannot be produced at any cost.

　The specific assumption about how the inputs combine to produce final output uses the production function proposed by Ethier (1982):

$$Y=\left[\int_{i=0}^{A}L(i)^{\phi}di\right]^{1/\phi},\quad 0<\phi<1.\tag{3.28}$$

To see the implications of this function, let $L_Y$ denote the total number of workers producing inputs, and suppose the number producing each available input is the same. Then $L(i)=L_Y/A$ for all $i$, and so

$$\begin{aligned}Y&=\left[A\left(\frac{L_Y}{A}\right)^{\phi}\right]^{1/\phi}\\&=A^{(1-\phi)/\phi}L_Y.\end{aligned}\tag{3.29}$$

This expression has two critical implications. First, there are constant returns to $L_Y$: holding the stock of knowledge constant, doubling the inputs into production doubles output. Second, output is increasing in $A$: holding the total quantity of inputs constant, raising the stock of knowledge raises output. This creates a value to a new idea.

　To say more about the implications of the production function, it helps to introduce the model's assumptions about market structure. The exclusive rights to the use of a given idea are held by a monopolist; we can think of the monopolist as holding a patent on the idea. The patent-holder hires workers in a competitive labor market to produce the input associated with his or her idea, and then sells the input to producers of final output. The monopolist charges a constant price for each unit of the input; that is, price discrimination and other complicated contracts are ruled out. Output is produced by competitive firms that take the prices of inputs as given. Competition causes these firms to sell output at marginal cost. We will see shortly that this causes them to earn zero profits.

　Consider the cost-minimization problem of a representative output producer. Let $p(i)$ denote the price charged by the holder of the patent on idea $i$ for each unit of the input embodying that idea. The Lagrangian for the problem of producing one unit of output at minimum cost is

$$\mathcal{L}=\int_{i=0}^{A}p(i)L(i)di-\lambda\left\{\left[\int_{i=0}^{A}L(i)^{\phi}di\right]^{1/\phi}-1\right\}.\tag{3.30}$$

The firm's choice variables are the $L(i)$'s for all values of $i$ from 0 to $A$. The first-order condition for an individual $L(i)$ is

$$p(i)=\lambda L(i)^{\phi-1},\tag{3.31}$$

where we have used the fact that $\int_{i=0}^{A}L(i)^{\phi}di$ must equal 1.[12]

> **[Note 12]**　Because the terms in (3.31) are of order $di$ in the Lagrangian, this step—like the analysis of household optimization in continuous time in Section 2.2—is slightly informal. Assuming that the number of inputs is finite, so that $Y=\left[\sum_{i=1}^{N}\left(\frac{A}{N}\right)\left(\frac{NL_i}{A}\right)^{\phi}\right]^{1/\phi}$, and then letting the number of inputs approach infinity, yields the same results. Note that this approach is analogous to the approach sketched in n. 7 of Chapter 2 to analyzing household optimization.

　Equation (3.31) implies $L(i)^{\phi-1}=p(i)/\lambda$, which in turn implies

$$\begin{aligned}L(i)&=\left[\frac{p(i)}{\lambda}\right]^{1/(\phi-1)}\\&=\left[\frac{\lambda}{p(i)}\right]^{1/(1-\phi)}.\end{aligned}\tag{3.32}$$

　Equation (3.32) shows that the holder of the patent on an idea faces a downward-sloping demand curve for the input embodying the idea: $L(i)$ is a smoothly decreasing function of $p(i)$. When $\phi$ is closer to 1, the marginal product of an input declines more slowly as the quantity of the input rises. As a result, the inputs are closer substitutes, and so the elasticity of demand for each input is greater.

　Because firms producing final output face constant costs for each input and the production function exhibits constant returns, marginal cost equals average cost. As a result, these firms earn zero profits.[13]

> **[Note 13]**　One could use the condition that $\left[\int_{i=0}^{A}L(i)^{\phi}di\right]^{1/\phi}=1$ to solve for $\lambda$, and then solve for the cost-minimizing levels of the $L(i)$'s and the level of marginal cost. These steps are not needed for what follows, however.

### The Rest of the Model

We now turn to the remainder of the model, which involves four sets of assumptions. The first set concern economic aggregates. Population is fixed and equal to $\bar{L}>0$. Workers can be employed either in producing intermediate inputs or in R&D. If we let $L_A(t)$ denote the number of workers engaged in R&D at time $t$, then equilibrium in the labor market at $t$ requires

$$L_A(t)+L_Y(t)=\bar{L},\tag{3.33}$$

where, as before, $L_Y(t)=\int_{i=0}^{A(t)}L(i,t)di$ is the total number of workers producing inputs. Note that we have now made the time arguments explicit, since we will be considering the evolution of the economy over time.

　The production function for new ideas is linear in the number of workers employed in R&D and proportional to the existing stock of knowledge:

$$\dot{A}(t)=BL_A(t)A(t),\quad B>0.\tag{3.34}$$

Finally, the initial level of $A$, $A(0)$, is assumed to be strictly positive.

　These assumptions are chosen to give the model the aggregate dynamics of a linear growth model. Equation (3.34) and the assumption of no population growth imply that if the fraction of the population engaged in R&D is constant, the stock of knowledge grows at a constant rate, and that this rate is an increasing function of the fraction of the population engaged in R&D.

　The second group of assumptions concern the microeconomics of household behavior. Individuals are infinitely lived and maximize a conventional utility function like the one we saw in Section 2.1. Individuals' discount rate is $\rho$ and, for simplicity, their instantaneous utility function is logarithmic.[14] Thus the representative individual's lifetime utility is

$$U=\int_{t=0}^{\infty}e^{-\rho t}\ln C(t)dt,\quad \rho>0,\tag{3.35}$$

> **[Note 14]**　Assuming constant-relative-risk-aversion utility leads to very similar results. See Problem 3.8.

where $C(t)$ is the individual's consumption at $t$.

　As in the Ramsey–Cass–Koopmans model, the individual's budget constraint is that the present value of lifetime consumption cannot exceed his or her initial wealth plus the present value of lifetime labor income. If individuals all have the same initial wealth (which we assume) and if the interest rate is constant (which will prove to be the case in equilibrium), this constraint is

$$\int_{t=0}^{\infty}e^{-rt}C(t)dt\le X(0)+\int_{t=0}^{\infty}e^{-rt}w(t)dt,\tag{3.36}$$

where $r$ is the interest rate, $X(0)$ is initial wealth per person, and $w(t)$ is the wage at $t$. The individual takes all of these as given.

　The third set of assumptions concern the microeconomics of R&D. There is free entry into idea creation: anyone can hire $1/[BA(t)]$ units of labor at the prevailing wage $w(t)$ and produce a new idea (see [3.34]). Even though an increase in $A$ raises productivity in R&D, R&D firms are not required to compensate the inventors of past ideas. Thus the model assumes the R&D externality discussed in Section 3.4.

　The creator of an idea is granted permanent patent rights to the use of the idea in producing the corresponding input into output production (but, as just described, not in R&D). The patent-holder chooses how much of the input that embodies his or her idea to produce, and the price to charge for the input, at each point in time. In making this decision, the patent-holder takes as given the wage, the prices charged for other inputs, and the total amount of labor used in goods production, $L_Y$.[15]

> **[Note 15]**　It might seem natural to assume that the patent-holder takes the price charged by producers of final goods rather than $L_Y$ as given. However, this approach implies that no equilibrium exists. Consider a situation where the price charged by goods producers equals their marginal cost. If one patent-holder cuts his or her price infinitesimally with the prices of other inputs and of final output unchanged, goods producers' marginal cost is less than price, and so their input demands are infinite. Assuming that patent-holders take $L_Y$ as given avoids this problem.

　The free-entry condition in R&D requires that the present value of the profits earned from selling the input embodying an idea equals the cost of creating it. Suppose idea $i$ is created at time $t$, and let $\pi(i,\tau)$ denote the profits earned by the creator of the idea at time $\tau$. Then this condition is

$$\int_{\tau=t}^{\infty}e^{-r(\tau-t)}\pi(i,\tau)d\tau=\frac{w(t)}{BA(t)}.\tag{3.37}$$

　The final assumptions of the model concern general equilibrium. First, the assumption that the labor market is competitive implies that the wage paid in R&D and the wages paid by all input producers are equal. Second, the only asset in the economy is the patents. Thus initial wealth is the present value of the future profits from the ideas that have already been invented. Finally, the only use of the output good is for consumption. Because all individuals are the same, they all choose the same consumption path. Thus equilibrium in the goods market at time $t$ requires

$$C(t)\bar{L}=Y(t).\tag{3.38}$$

This completes the description of the model.

### Solving the Model

The fact that at the aggregate level the economy resembles a linear growth model suggests that in equilibrium, the allocation of labor between R&D and the production of intermediate inputs is likely not to change over time. Thus, rather than taking a general approach to find the equilibrium, we will look for an equilibrium where $L_A$ and $L_Y$ are constant. Specifically, we will investigate the implications of a given (and constant) value of $L_A$ to the point where we can find what it implies about both the present value of the profits from the creation of an idea and the cost of creating the idea. The condition that these two quantities must be equal will then pin down the equilibrium value of $L_A$. We will then verify that this equilibrium value is constant over time.

　Of course, this approach will not rule out the possibility that there are also equilibria where $L_A$ varies over time. It turns out, however, that there are no such equilibria, and thus that the equilibrium we will find is the model's only one. We will not demonstrate this formally, however.

　The first step in solving the model is to consider the problem of a patent-holder choosing the price to charge for his or her input at a point in time. A standard result from microeconomics is that the profit-maximizing price of a monopolist is $\eta/(\eta-1)$ times marginal cost, where $\eta$ is the elasticity of demand. In our case, we know from equation (3.32) for cost-minimization by the producers of final goods that the elasticity of demand is constant and equal to $1/(1-\phi)$. And since one unit of the input can be produced from one unit of labor, the marginal cost of supplying the input at time $t$ is $w(t)$. Each monopolist therefore charges $[1/(1-\phi)]/\{[1/(1-\phi)]-1\}$ times $w(t)$, or $w(t)/\phi$.[16]

> **[Note 16]**　This neglects the potential complication that the analysis in equations (3.30)–(3.32) shows the elasticity of input demand *conditional* on producing a given amount of output. Thus we might need to consider possible effects through changes in the quantity of output produced. However, because each input accounts for an infinitesimal fraction of total costs, the impact of a change in the price of a single input on the total amount produced from a given $L_Y$ is negligible. Thus allowing for the possibility that a change in $p(i)$ could change the quantity produced does not change the elasticity of demand each monopolist faces.

　Knowing the price each monopolist charges allows us to determine his or her profits at a point in time. Because the prices of all inputs are the same, the quantity of each input used at time $t$ is the same. Given our assumption that $L_A$ is constant and the requirement that $L_A(t)+L_Y(t)=\bar{L}$, this quantity is $(\bar{L}-L_A)/A(t)$. Each patent-holder's profits are thus

$$\begin{aligned}\pi(t)&=\frac{\bar{L}-L_A}{A(t)}\left[\frac{w(t)}{\phi}-w(t)\right]\\&=\frac{1-\phi}{\phi}\frac{\bar{L}-L_A}{A(t)}w(t).\end{aligned}\tag{3.39}$$

　To determine the present value of profits from an invention, and hence the incentive to innovate, we need to determine the economy's growth rate and the interest rate. Equation (3.34) for knowledge creation, $\dot{A}(t)=BL_A(t)A(t)$, implies that if $L_A$ is constant, $\dot{A}(t)/A(t)$ is just $BL_A$. We know that all input suppliers charge the same price at a point in time, and thus that all available inputs are used in the same quantity. Equation (3.29) tells us that in this case, $Y(t)=A(t)^{[(1-\phi)/\phi]}L_Y(t)$. Since $L_Y(t)$ is constant, the growth rate of $Y$ is $(1-\phi)/\phi$ times the growth rate of $A$, or $[(1-\phi)/\phi]BL_A$.

　Both consumption and the wage grow at the same rate as output. In the case of consumption, we know this because all output is consumed. In the case of the wage, one way to see this is to note that because of constant returns and competition, all the revenues of final goods producers are paid to the intermediate goods suppliers. Because their markup is constant, their payments to workers are a constant fraction of their revenues. Since the number of workers producing intermediate inputs is constant, it follows that the growth rate of the wage equals the growth rate of output.

　Once we know the growth rate of consumption, finding the real interest rate is straightforward. Recall from Section 2.2 that consumption growth for a household with constant-relative-risk-aversion utility is $\dot{C}(t)/C(t)=[r(t)-\rho]/\theta$, where $\theta$ is the coefficient of relative risk aversion. With logarithmic utility, $\theta$ is 1. Thus equilibrium requires

$$\begin{aligned}r(t)&=\rho+\frac{\dot{C}(t)}{C(t)}\\&=\rho+\frac{1-\phi}{\phi}BL_A.\end{aligned}\tag{3.40}$$

Thus if $L_A$ is constant, the real interest rate is constant, as we have been assuming.

　Equation (3.39) tells us that the profits at $t$ are $[(1-\phi)/\phi][(\bar{L}-L_A)w(t)/A(t)]$. These profits grow at the growth rate of $w$, $[(1-\phi)/\phi]BL_A$, minus the growth rate of $A$, $BL_A$. They are discounted at rate $r$, $\rho+[(1-\phi)/\phi]BL_A$. The present value of the profits earned from the discovery of a new idea at time $t$ is therefore

$$\begin{aligned}R(t)&=\frac{\dfrac{1-\phi}{\phi}\dfrac{\bar{L}-L_A}{A(t)}w(t)}{\rho+BL_A}\\&=\frac{1-\phi}{\phi}\frac{\bar{L}-L_A}{\rho+BL_A}\frac{w(t)}{A(t)}.\end{aligned}\tag{3.41}$$

　We are now in a position to find the equilibrium value of $L_A$. If the amount of R&D is strictly positive, the present value of profits from an invention must equal the costs of the invention. Since one worker can produce $BA(t)$ ideas per unit time, the cost of an invention is $w(t)/[BA(t)]$. The equilibrium condition is therefore

$$\frac{1-\phi}{\phi}\frac{\bar{L}-L_A}{\rho+BL_A}\frac{w(t)}{A(t)}=\frac{w(t)}{BA(t)}.\tag{3.42}$$

Solving this equation for $L_A$ yields

$$L_A=(1-\phi)\bar{L}-\frac{\phi\rho}{B}.\tag{3.43}$$

　The amount of R&D need not be strictly positive, however. In particular, when (3.43) implies $L_A<0$, the discounted profits from the first invention starting from $L_A=0$ are less than its costs. As a result, R&D is 0. Thus we need to modify equation (3.43) to

$$L_A=\max\left\{(1-\phi)\bar{L}-\frac{\phi\rho}{B},0\right\}.\tag{3.44}$$

Finally, since the growth rate of output is $[(1-\phi)/\phi]BL_A$, we have

$$\frac{\dot{Y}(t)}{Y(t)}=\max\left\{\frac{(1-\phi)^2}{\phi}B\bar{L}-(1-\phi)\rho,0\right\}.\tag{3.45}$$

　Thus we have succeeded in describing how long-run growth is determined by the underlying microeconomic environment. And note that since none of the terms on the right-hand side of (3.40) are time-varying, the equilibrium value of $L_A$ is constant.[17]

> **[Note 17]**　To verify that individuals are satisfying their budget constraint, recall from Section 2.2 that the lifetime budget constraint can be expressed in terms of the behavior of wealth as $t$ approaches infinity. When the interest rate is constant, this version of the budget constraint simplifies to $\lim_{t\to\infty}e^{-rt}[X(t)/\bar{L}]\ge0$. $X(t)$, the economy's wealth at $t$, is the present value of future profits from ideas already invented, and is growing at the rate of the economy. From (3.40), the interest rate exceeds the economy's growth rate. Thus $\lim_{t\to\infty}e^{-rt}[X(t)/\bar{L}]=0$, and so individuals are satisfying their budget constraint with equality.

### Implications

The model has two major sets of implications. The first concern the determinants of long-run growth. Four parameters affect the economy's growth rate.[18] First, when individuals are less patient (that is, when $\rho$ is higher), fewer workers engage in R&D (equation [3.44]), and so growth is lower (equation [3.45]). Since R&D is a form of investment, this makes sense.

> **[Note 18]**　The discussion that follows assumes that the parameter values are in the range where $L_A$ is strictly positive.

　Second, an increase in substitutability among inputs ($\phi$) also reduces growth. There are two reasons. First, fewer workers engage in R&D (again, equation [3.44]). Second, although a given amount of R&D translates into the same growth rate of $A$ (equation [3.34]), a given growth rate of $A$ translates into slower output growth (equation [3.29]). This finding is also intuitive: when the inputs embodying different ideas are better substitutes, patent-holders' market power is lower, and each additional idea contributes less to output. Both effects make R&D less attractive.

　Third, an increase in productivity in the R&D sector ($B$) increases growth. There are again two effects at work. The first is the straightforward one that a rise in $B$ raises growth for a given number of workers engaged in R&D. The other is that increased productivity in R&D draws more workers into that sector.

　Finally, an increase in the size of the population ($\bar{L}$) raises long-run growth. Paralleling the effects of an increase in $B$, there are two effects: growth increases for a given fraction of workers engaged in R&D, and the fraction of workers engaged in R&D increases. The second effect is another consequence of the nonrivalry of knowledge: an increase in the size of the economy expands the market an inventor can reach, and so increases the returns to R&D.

　All four parameters affect growth at least in part by changing the fraction of workers who are engaged in R&D. None of these effects are present in the simple model of R&D and growth in Sections 3.1–3.3, which takes the allocation of workers between activities as given. Thus the Romer model identifies a rich set of determinants of long-run growth.

　The model's second major set of implications concern the gap between equilibrium and optimal growth. Since the economy is not perfectly competitive, there is no reason to expect the decentralized equilibrium to be socially optimal. Paralleling our analysis of the equilibrium, let us look for the constant level of $L_A$ that yields the highest level of lifetime utility for the representative individual.[19]

> **[Note 19]**　One can show that a social planner would in fact choose to have $L_A$ be constant, so the restriction to paths where $L_A$ is constant is not a binding constraint.

　Because all output is consumed, the representative individual's consumption is $1/\bar{L}$ times output. Equation (3.29) for output therefore implies that the representative individual's consumption at time 0 is

$$C(0)=\frac{(\bar{L}-L_A)A(0)^{(1-\phi)/\phi}}{\bar{L}}.\tag{3.46}$$

Output and consumption grow at rate $[(1-\phi)/\phi]BL_A$. The representative individual's lifetime utility is therefore

$$U=\int_{t=0}^{\infty}e^{-\rho t}\ln\left[\frac{\bar{L}-L_A}{\bar{L}}A(0)^{(1-\phi)/\phi}e^{[(1-\phi)/\phi]BL_At}\right]dt.\tag{3.47}$$

One can show that the solution to this integral is[20]

$$U=\frac{1}{\rho}\left(\ln\frac{\bar{L}-L_A}{\bar{L}}+\frac{1-\phi}{\phi}\ln A(0)+\frac{1-\phi}{\phi}\frac{BL_A}{\rho}\right).\tag{3.48}$$

> **[Note 20]**　See Problem 3.10.

Maximizing this expression with respect to $L_A$ shows that the socially optimal level of $L_A$ is given by[21]

$$L_A^{OPT}=\max\left\{\bar{L}-\frac{\phi}{1-\phi}\frac{\rho}{B},0\right\}.\tag{3.49}$$

> **[Note 21]**　Again, see Problem 3.10.

Comparing this expression with equation (3.44) for the equilibrium level of $L_A$ shows a simple relation between the two:

$$L_A^{EQ}=(1-\phi)L_A^{OPT},\tag{3.50}$$

where $L_A^{EQ}$ is the equilibrium level of $L_A$.

　The model potentially has all three externalities described in Section 3.4. There is a consumer-surplus effect (or, in this case, a goods-producer-surplus effect): because a patent-holder charges a fixed price per unit of the input embodying his or her idea, the firms producing final output obtain surplus from buying the intermediate input. There can be either a business-stealing or a business-creating effect. Equation (3.39) shows that the profits of each supplier of intermediate goods are proportional to $w(t)/A(t)$. $w(t)$ is proportional to $Y(t)$, which is proportional to $A(t)^{(1-\phi)/\phi}$. Thus profits are proportional to $A(t)^{(1-2\phi)/\phi}$. It follows that the profits of existing patent-holders are reduced by an increase in $A$ if $\phi>1/2$, but raised if $\phi<1/2$. Finally, there is an R&D effect: an increase in $A$ makes the R&D sector more productive, but innovators do not have to compensate existing patent-holders for this benefit.

　Despite the three externalities, the relation between the equilibrium and optimal allocation of workers to R&D takes a simple form. The equilibrium number of workers engaged in R&D is always less than the optimal number (unless both are at the corner solution of zero). Thus growth is always inefficiently low. Moreover, the proportional gap between the equilibrium and optimal numbers (and hence between equilibrium and optimal growth) depends only on a single parameter. The smaller the degree of differentiation among inputs embodying different ideas (that is, the greater is $\phi$), the greater the gap.

### Extensions

Romer's model has proven seminal. As a result, there are almost innumerable extensions, variations, and alternatives. Here, we discuss three of the most significant.

　First, the key difference between Romer's original model and the version we have been considering is that Romer's model includes physical capital. In his version, ideas are embodied in specialized capital goods rather than intermediate inputs. The capital goods are used together with labor to produce final output.

　Introducing physical capital does not change the model's central messages. And as described above, by introducing another state variable, it complicates the analysis considerably. But it does allow one to examine policies that affect the division of output between consumption and investment. In Romer's model, where physical capital is not an input into R&D, policies that increase physical-capital investment have only level effects, not growth effects. In variants where capital enters the production function for ideas, such policies generally have growth effects.

　Second, as we have stressed repeatedly, for reasons of simplicity the macroeconomics of the version of the model we have been considering correspond to a linear growth model. In the next section, we will encounter important evidence against the predictions of linear growth models and other models with fully endogenous growth. Jones (1995a) therefore extends the Romer model to the case where the exponent on $A$ in the production function for ideas is less than 1. This creates transition dynamics, and so complicates the analysis. More importantly, it changes the model's messages concerning the determinants of long-run growth. The macroeconomics of Jones's model correspond to those of a semi-endogenous growth model. As a result, long-run growth depends only on the rate of population growth. Forces that affect the allocation of inputs between R&D and goods production, and forces that affect the division of output between investment and consumption, have only level effects.[22]

> **[Note 22]**　See Problem 3.11 for the balanced growth path of a semi-endogenous version of the model of this section.

　Third, in Romer's model, technological progress takes the form of expansion of the number of inputs into production. An alternative is that it takes the form of improvements in existing inputs. This leads to the “quality-ladder” models of Grossman and Helpman (1991) and Aghion and Howitt (1992). In those models, there is a fixed number of inputs, and innovations take the form of discrete improvements in the inputs. One implication is that the price a patent-holder charges is limited not just by downward-sloping demand for a given input, but also by the possibility of output-producers switching to an older, lower-quality version of the patent-holder's input.

　Quality-ladder models do not produce sharply different answers than expanding-variety models concerning the long-run growth and level of income. But they identify additional microeconomic determinants of incentives for innovation, and so show other factors that affect long-run economic performance.

## 3.6　Empirical Application: Time-Series Tests of Endogenous Growth Models

A central motivation for work on new growth theory is the desire to understand variations in long-run growth. As a result, the initial work in this area focused on fully endogenous growth models—that is, models with constant or increasing returns to produced factors, where changes in saving rates and resources devoted to R&D can permanently change growth. Jones (1995b) raises a critical issue about these models: Does growth in fact vary with the factors identified by the models in the way the models predict?

### Are Growth Rates Stationary?

Jones considers two approaches to testing the predictions of fully endogenous growth models about changes in growth. The first starts with the observation that the models predict that changes in the models’ parameters permanently affect growth. For example, in the model of Section 3.3 with $\beta+\theta=1$ and $n=0$, changes in $s$, $a_L$, and $a_K$ change the economy’s long-run growth rate. He therefore asks whether the actual growth rate of income per person is *stationary* or *nonstationary*. Loosely speaking, a variable is stationary if its distribution is constant over time. To take a simple example, consider a variable that follows the process

$$X_t=\alpha+\rho X_{t-1}+\varepsilon_t,\tag{3.51}$$

where the $\varepsilon$’s are *white-noise* disturbances—that is, a series of independent mean-zero shocks with the same distribution. If $|\rho|<1$, $X$ is stationary: the effects of a shock gradually fade, and the mean of $X_t$ is $\alpha/(1-\rho)$ for all $t$. If $|\rho|>1$, $X$ is nonstationary: the effects of a shock increase over time, and the entire distribution of $X_t$ is different for different values of $t$.

　Jones argues that because models of fully endogenous growth imply that long-run growth is easily changed, they predict that growth rates are nonstationary. He therefore considers several tests of stationarity versus nonstationarity. A simple one is to regress the growth rate of income per person on a constant and a trend,

$$g_t=a+bt+e_t,\tag{3.52}$$

and then test the null hypothesis that $b=0$. A second test is an *augmented Dickey-Fuller test*. Consider a regression of the form

$$\Delta g_t=\mu+\rho g_{t-1}+\alpha_1\Delta g_{t-1}+\alpha_2\Delta g_{t-2}+\cdots+\alpha_n\Delta g_{t-n}+\varepsilon_t.\tag{3.53}$$

If growth has some normal level that it reverts to when it is pushed away, $\rho$ is negative. If it does not, $\rho$ is $0$.[23]

> **[Note 23]**　It is the presence of the lagged $\Delta g_t$ terms that makes this test an “augmented” Dickey-Fuller test. A simple Dickey-Fuller test would focus on $g_t=\mu+\rho g_{t-1}+\varepsilon_t$.

　Unfortunately, although trying to look at the issue of stationarity versus nonstationarity is intuitively appealing, it is not in fact an appropriate way to test endogenous growth models. There are two difficulties, both related to the fact that stationarity and nonstationarity concern characteristics of the data at infinite horizons. First, no finite amount of data can shed *any* light on how series behave at infinite horizons. Suppose, for example, we see highly persistent changes in growth in some sample. Although this is consistent with the presence of permanent changes in growth, it is equally consistent with the view that growth reverts very slowly to some value. Alternatively, suppose we observe that growth returns rapidly to some value over a sample. Such a finding is completely consistent not only with stationarity, but with the view that a small portion of changes in growth are permanent, or even explosive.

　Second, it is hard to think of any substantive economic question that hinges on the stationarity or nonstationarity of a series. In the case of growth theory, growth could be nonstationary even if fully endogenous growth models do not describe the world. For example, the correct model could be a semi-endogenous growth model and $n$ could be nonstationary. Likewise, growth could be stationary even if a fully endogenous growth model is correct; all that is required is that the parameters that determine long-run growth are stationary. No important question depends on whether movements in some series are extremely long-lasting or literally permanent.

　The results of Jones’s tests illustrate the dangers of conducting tests of stationarity versus nonstationarity to try to address substantive questions. Jones examines data on U.S. income per person over the period 1880–1987. His statistical results seem to provide powerful evidence that growth is stationary. The augmented Dickey-Fuller test overwhelmingly rejects the null hypothesis that $\rho=0$, thus appearing to indicate stationarity. And the $t$-statistic on $b$ in equation (3.52) is just 0.1, suggesting an almost complete lack of evidence against the hypothesis of no trend in growth.

　But, as Jones points out, the results are in fact essentially uninformative about whether there have been economically important changes in growth. The two-standard-error confidence interval for $b$ in (3.52) is $(-0.026,0.028)$. A value of 0.02, which is comfortably within the confidence interval, implies that annual growth is rising by 0.2 percentage points per decade, and thus that average growth was more than two percentage points higher at the end of Jones’s sample than at the beginning. That is, while the results do not reject the null of no trend in growth, they also fail to reject the null of an enormous trend in growth. Intuitively, what the statistical results are telling us is not whether growth is stationary or nonstationary—which, as just described, is both impossible and uninteresting. Rather, they are telling us that there are highly transitory movements in growth that are large relative to any long-lasting movements that may be present. But this does not tell us whether such long-lasting movements are economically important.

　This discussion illustrates a broader message: *always focus on confidence intervals and their economic interpretation, never on t-statistics*. In essence, the $t$-statistic measures how consistent the data are with one particular value of the coefficient (namely zero). But it tells us nothing about how consistent the data are with other, perhaps very different, values of the coefficient. A $t$-statistic can be very low either because the data are grossly inconsistent with any value of the coefficient that would be quantitatively important, or because they are consistent both with a value of zero and with values that are quantitatively important (as with Jones’s estimation of equation [3.52]). In the latter case, the correct interpretation of the regression is not that the data suggest little relationship between the variable of interest and the dependent variable, but that the data are uninformative. Likewise, a large $t$-statistic tells us only that the data provide evidence against the hypothesis of no relationship, but does not tell us whether the relationship is economically large or small. With either a small or a large $t$-statistic, looking at the upper and lower ends of the confidence interval and thinking about what those values imply about the magnitude of the relationship avoids these problems.[24]

> **[Note 24]**　Because our focus here is on the interpretation of $t$-statistics and confidence intervals, the discussion presumes we have unbiased estimates of the parameters we are interested in. Of course, in many contexts this presumption is unwarranted—an issue we will return to in Section 4.4 and at many subsequent points.

### The Magnitudes and Correlates of Changes in Long-Run Growth

Jones’s second approach is to examine the relationships between the determinants of growth identified by endogenous growth models and actual growth rates. He begins by considering learning-by-doing models like the one discussed in Section 3.4 with $\phi=1$. Recall that that model yields a relationship of the form

$$\frac{Y(t)}{L(t)}=b\frac{K(t)}{L(t)}\tag{3.54}$$

(see equation [3.26]). This implies that the growth rate of income per person is

$$g_{Y/L}(t)=g_K(t)-g_L(t),\tag{3.55}$$

where $g_x$ denotes the growth rate of $x$. $g_K$ is given by

$$\frac{\dot{K}(t)}{K(t)}=\frac{sY(t)}{K(t)}-\delta,\tag{3.56}$$

where $s$ is the fraction of output that is invested and $\delta$ is the depreciation rate.

　Jones observes that $Y/K$, $\delta$, and $g_L$ all both appear to be fairly steady, while investment rates have been trending up. Thus the model predicts an upward trend in growth. More importantly, it makes predictions about the *magnitude* of the trend. Jones reports that in most major industrialized countries, $Y/K$ is about 0.4 and the ratio of investment to GDP has been rising by about one percentage point per decade. The model therefore predicts an increase in growth of about 0.4 percentage points per decade. This figure is far outside the confidence interval noted above for the estimated trend in growth in the United States. Jones reports similar findings for other major countries.

　Jones then turns to endogenous growth models that emphasize R&D. The simplest version of such a model is the model of Section 3.2 with $\gamma=1$ (constant returns to the number of workers engaged in R&D) and $\theta=1$ (the production of new knowledge is proportional to the stock of knowledge). In this case, growth in income per person is proportional to the number of workers engaged in R&D. Reasonable variants of the model, as long as they imply fully endogenous growth, have similar implications.

　Over the postwar period, the number of scientists and engineers engaged in R&D and real R&D spending have both increased by roughly a factor of five. Thus R&D models of fully endogenous growth predict roughly a quintupling of the growth rate of income per person. Needless to say, this prediction is grossly contradicted by the data.

　Finally, Jones observes that other variables that fully endogenous growth models plausibly identify as potential determinants of growth also have strong upward trends. Examples include the resources devoted to human-capital accumulation, the number of highly educated workers, the extent of interactions among countries, and world population. But again, we do not observe large increases in growth.

　Thus Jones’s second approach delivers clear results. Models of fully endogenous growth predict that growth should have been rising rapidly. Yet the data reveal no trend at all in growth over the past century, and are grossly inconsistent with a trend of the magnitude predicted by the models.

### Discussion

The simplest interpretation of Jones’s results, and the one that he proposes, is that there are decreasing returns to produced factors. That is, Jones’s results support semi-endogenous growth models over models of fully endogenous growth.

　Several subsequent papers suggest another possibility, however. These papers continue to assume constant or increasing returns to produced factors, but add a channel through which the overall expansion of the economy does not lead to faster growth. Specifically, they assume that it is the amount of R&D activity per sector that determines growth, and that the number of sectors grows with the economy. As a result, growth is steady despite the fact that population is rising. But because of the returns to produced factors, increases in the fraction of resources devoted to R&D permanently raise growth. Thus the models maintain the ability of early new growth models to potentially explain variations in long-run growth, but do not imply that worldwide population growth leads to ever-increasing growth (see, for example, Peretto, 1998; Dinopoulos and Thompson, 1998; and Howitt, 1999).

　There are three difficulties with this line of argument. First, it is not just population that has been trending up. The basic fact emphasized by Jones is that R&D’s share and rates of investment in physical and human capital have also been rising. Thus the failure of growth to rise is puzzling for these second-generation models of fully endogenous growth as well. Second, as Jones (1999) and Li (2000) show, the parameter restrictions needed in these models to eliminate scale effects on growth are strong and appear arbitrary. Finally, Bloom, Jones, Van Reenen, and Webb (2017) show that data on R&D and technological progress at the sectoral level grossly contradict the alternative models and support the simpler interpretation of Jones’s results.

　With decreasing returns, the lack of a trend in growth is not puzzling. In this case, a rise in, say, the saving rate or R&D’s share leads to a temporary period of above-normal growth. As a result, repeated rises in these variables lead not to increasing growth, but to an extended period of above-normal growth. This suggests that despite the relative steadiness of growth, one should not think of the United States and other major economies as being on conventional balanced growth paths (Jones, 2002).

　Saving rates and R&D’s share cannot continue rising indefinitely (though in the case of the R&D share, the current share is sufficiently low that it can continue to rise at a rapid rate for a substantial period). Thus one corollary of this analysis is that in the absence of countervailing forces, growth must slow at some point. Moreover, the calculations in Jones (2002) suggest that the slowdown would be considerable.

## 3.7　Empirical Application: Population Growth and Technological Change since 1 Million B.C.

Our goal in developing models of endogenous knowledge accumulation has been to learn about the sources of modern economic growth and of the vast differences in incomes across countries today. Kremer (1993), however, applies the models in a very different setting: he argues that they provide insights into the dynamics of population, technology, and income over the broad sweep of human history.

　Kremer begins his analysis by noting that essentially all models of the endogenous growth of knowledge predict that technological progress is an increasing function of population size. The reasoning is simple: the larger the population, the more people there are to make discoveries, and thus the more rapidly knowledge accumulates.

　He then argues that over almost all of human history, technological progress has led mainly to increases in population rather than increases in output per person. Population grew by several orders of magnitude between prehistoric times and the Industrial Revolution. But since incomes at the beginning of the Industrial Revolution were not far above subsistence levels, output per person could not have risen by anything close to the same amount as population. Only in the past few centuries has the impact of technological progress fallen to any substantial degree on output per person. Putting these observations together, Kremer concludes that models of endogenous technological progress predict that over most of human history, the rate of population growth should have been rising.

### A Simple Model

Kremer’s formal model is a straightforward variation on the models we have been considering. The simplest version consists of three equations. First, output depends on technology, labor, and land:

$$Y(t)=T^{\alpha}[A(t)L(t)]^{1-\alpha},\tag{3.57}$$

where $T$ denotes the fixed stock of land. (Capital is neglected for simplicity, and land is included to keep population finite.) Second, additions to knowledge are proportional to population, and also depend on the stock of knowledge:

$$\dot{A}(t)=BL(t)A(t)^{\theta}.\tag{3.58}$$

　And third, population adjusts so that output per person equals the subsistence level, denoted $\bar{y}$:

$$\frac{Y(t)}{L(t)}=\bar{y}.\tag{3.59}$$

　Aside from this Malthusian assumption about the determination of population, this model is similar to the model of Section 3.2 with $\gamma=1$.

　We solve the model in two steps. The first is to find the size of the population that can be supported on the fixed stock of land at a given time. Substituting expression (3.57) for output into the Malthusian population condition, (3.59), yields

$$\frac{T^{\alpha}[A(t)L(t)]^{1-\alpha}}{L(t)}=\bar{y}.\tag{3.60}$$

　Solving this condition for $L(t)$ gives us

$$L(t)=\left(\frac{1}{\bar{y}}\right)^{1/\alpha}A(t)^{(1-\alpha)/\alpha}T.\tag{3.61}$$

　This equation states that the population that can be supported is decreasing in the subsistence level of output, increasing in technology, and proportional to the amount of land.

　The second step is to find the dynamics of technology and population. Since both $\bar{y}$ and $T$ are constant, (3.61) implies that the growth rate of $L$ is $(1-\alpha)/\alpha$ times the growth rate of $A$:

$$\frac{\dot{L}(t)}{L(t)}=\frac{1-\alpha}{\alpha}\frac{\dot{A}(t)}{A(t)}.\tag{3.62}$$

　In the special case of $\theta=1$, equation (3.58) for knowledge accumulation implies that $\dot{A}(t)/A(t)$ is just $BL(t)$. Thus in this case, (3.62) implies that the growth rate of population is proportional to the level of population. In the general case, one can show that the model implies that the rate of population growth is proportional to $L(t)^{\psi}$, where $\psi=1-[(1-\theta)\alpha/(1-\alpha)]$.[25] Thus population growth is increasing in the size of the population unless $\alpha$ is large or $\theta$ is much less than 1 (or a combination of the two). Intuitively, Kremer’s model implies increasing growth even with diminishing returns to knowledge in the production of new knowledge (that is, even with $\theta<1$) because labor is now a produced factor: improvements in technology lead to higher population, which in turn leads to further improvements in technology. Further, the effect is likely to be substantial. For example, even if $\alpha$ is one-third and $\theta$ is one-half rather than 1, $1-[(1-\theta)\alpha/(1-\alpha)]$ is 0.75.

> **[Note 25]**　To see this, divide both sides of (3.58) by $A$ to obtain an expression for $\dot{A}/A$. Then use (3.60) to express $A$ in terms of $L$, and substitute the result into the expression for $\dot{A}/A$. Expression (3.62) then implies that $\dot{L}/L$ equals a constant times $L(t)^{\psi}$.

![FIGURE 3.9](../images/chapter03/fig3-9-population-growth.png)

*FIGURE 3.9　The level and growth rate of population, 1 million B.C. to 1990 (from Kremer, 1993; used with permission)*

### Results

Kremer tests the model’s predictions using population estimates extending back to 1 million B.C. that have been constructed by archaeologists and anthropologists. Figure 3.9 shows the resulting scatterplot of population growth against population. Each observation shows the level of population at the beginning of some period and the average annual growth rate of population over that period. The length of the periods considered falls gradually from many thousand years early in the sample to ten years at the end. Because the periods considered for the early part of the sample are so long, even substantial errors in the early population estimates would have little impact on the estimated growth rates.

　The figure shows a strongly positive, and approximately linear, relationship between population growth and the level of population. A regression of growth on a constant and population (in billions) yields

$$\begin{array}{ccc}n_t=-0.0023 & +\;0.524\,L_t, & R^2=0.92,\quad D.W.=1.10\\[3pt](0.0355) & (0.026) & \end{array}\tag{3.63}$$

　where $n$ is population growth and $L$ is population, and where the numbers in parentheses are standard errors. Thus there is an overwhelmingly statistically significant association between the level of population and its growth rate.

　The argument that technological progress is a worldwide phenomenon fails if there are regions that are completely cut off from one another. Kremer uses this observation to propose a second test of theories of endogenous knowledge accumulation. From the disappearance of the intercontinental land bridges at the end of the last ice age to the voyages of the European explorers, Eurasia-Africa, the Americas, Australia, and Tasmania were almost completely isolated from one another. The model implies that at the time of the separation, the populations of each region had the same technology. Thus the initial populations should have been approximately proportional to the land areas of the regions (see equation [3.61]). The model predicts that during the period that the regions were separate, technological progress was faster in the regions with larger populations. The theory thus predicts that, when contact between the regions was reestablished around 1500, population density was highest in the largest regions. Intuitively, inventions that would allow a given area to support more people, such as the domestication of animals and the development of agriculture, were much more likely in Eurasia-Africa, with its population of millions, than in Tasmania, with its population of a few thousand.

　The data confirm this prediction. The land areas of the four regions are 84 million square kilometers for Eurasia-Africa, 38 million for the Americas, 8 million for Australia, and 0.1 million for Tasmania. Population estimates for the four regions in 1500 imply densities of approximately 4.9 people per square kilometer for Eurasia-Africa, 0.4 for the Americas, and 0.03 for both Australia and Tasmania.[26]

> **[Note 26]**　Kremer argues that, since Australia is largely desert, these figures understate Australia’s effective population density. He also argues that direct evidence suggests that Australia was more technologically advanced than Tasmania. Finally, he notes that there was in fact a fifth separate region, Flinders Island, a 680-square-kilometer island between Tasmania and Australia. Humans died out entirely on Flinders Island around 3000 B.C.

### Discussion

What do we learn from the confirmation of the model’s time-series and cross-section predictions? The basic source of Kremer’s predictions is the idea that the rate of increase in the stock of knowledge is increasing in population: innovations do not arrive exogenously, but are made by people. Although this idea is assumed away in the Solow, Ramsey, and Diamond models, it is hardly controversial. Thus Kremer’s main qualitative findings for the most part confirm predictions that are not at all surprising.

　Any tractable model of technological progress and population growth over many millennia must inevitably be so simplified that it would closely match the quantitative features of the data only by luck. For example, it would be foolish to attach much importance to the finding that population growth appears to be roughly proportional to the level of population rather than to $L^{0.75}$ or $L^{0.9}$. Thus, Kremer’s evidence tells us little about, say, the exact value of $\theta$ in equation (3.58).

　The value of Kremer’s evidence, then, lies not in discriminating among alternative theories of growth, but in using growth theory to help understand major features of human history. The dynamics of human population over the very long run and the relative technological performance of different regions in the era before 1500 are important issues. Kremer’s evidence shows that the ideas of new growth theory shed significant light on them.

### Population Growth versus Growth in Income per Person over the Very Long Run

As described above, over nearly all of history technological progress has led almost entirely to higher population rather than to higher average income. But this has not been true over the past few centuries: the enormous technological progress of the modern era has led not only to vast population growth, but also to vast increases in average income.

　It may appear that explaining this change requires appealing to some demographic change, such as the development of contraceptive techniques or preferences for fewer children when technological progress is rapid. But Kremer proposes a much simpler explanation. Malthusian population dynamics are not instantaneous. Rather, at low levels of income, population growth is an increasing function of income. That is, Kremer argues that instead of assuming that $Y/L$ always equals $\bar{y}$ (equation [3.59]), it is more realistic to assume $n=n(y)$, with $n(\bar{y})=0$ and $n'(\bullet)>0$ in the vicinity of $\bar{y}$.

　This formulation implies that when income rises, population growth rises, tending to push income back down. When technological progress is slow, the fact that the adjustment is not immediate is of little importance. With slow technological progress, population adjusts rapidly enough to keep income per person very close to $\bar{y}$. Income and population growth rise very slowly, but almost all of technological progress is reflected in higher population rather than higher average income. Kremer shows, however, that when population becomes large enough that technological progress is relatively rapid, this no longer occurs. Instead, a large fraction of the effect of technological progress falls on average income rather than on population. Thus, a small and natural variation on Kremer’s basic model explains another important feature of human history.

　A further extension of the demographic assumptions leads to additional implications. The evidence suggests that preferences are such that once average income is sufficiently high, population growth is decreasing in income. That is, $n(y)$ appears to be decreasing in $y$ when $y$ exceeds some $y^{*}$. With this modification, the model predicts that population growth peaks at some point and then declines.[27] This reinforces the tendency for an increasing fraction of the effect of technological progress to fall on average income rather than on population. And if $n(y)$ is negative for $y$ sufficiently large, population itself peaks at some point. In this case, assuming that $\theta$ is less than or equal to 1, the economy converges to a path where both the rate of technological progress and the level of the population are converging to 0.[28]

> **[Note 27]**　The facts that the population does not adjust immediately and that beyond some point population growth is decreasing in income can explain why the relationship between the level of population and its growth rate shown in Figure 3.9 breaks down somewhat for the last two observations in the figure, which correspond to the period after 1970.

> **[Note 28]**　Many other papers also use the tools of growth theory to address issues related to human history over spans of centuries or millennia. One central question is the one we have been discussing: How did humanity escape the Malthusian equilibrium where population always adjusts to keep average well-being close to constant? But some papers address even longer-term questions, such as how humans evolved the characteristics that made sustained technological progress possible. Some examples of papers in this literature, which is often referred to as *unified growth theory*, are Robson and Kaplan (2003), Voigtländer and Voth (2013), and Ashraf and Galor (2013). See Galor (2005) for a survey.

## 3.8　Models of Knowledge Accumulation and the Central Questions of Growth Theory

Our analysis of economic growth is motivated by two issues: the growth over time in standards of living, and their disparities across different parts of the world. It is therefore natural to ask what the models of R&D and knowledge accumulation have to say about these issues.

　Researchers’ original hope was that models of knowledge accumulation would provide a unified explanation of worldwide growth and cross-country income differences. After all, the models provided candidate theories of the determinants of growth rates and levels of income, which is what we are trying to understand.

　Explaining cross-country income differences on the basis of differences in knowledge accumulation faces a fundamental problem, however: the nonrivalry of knowledge. As emphasized in Section 3.4, the use of knowledge by one producer does not prevent its use by others. Thus there is no inherent reason that producers in poor countries cannot use the same knowledge as producers in rich countries. If the relevant knowledge is publicly available, poor countries can become rich by having their workers or managers read the appropriate literature. And if the relevant knowledge is proprietary knowledge produced by private R&D, poor countries can become rich by instituting a credible program for respecting foreign firms’ property rights. With such a program, the firms in developed countries with proprietary knowledge would open factories in poor countries, hire their inexpensive labor, and produce output using the proprietary technology. The result would be that the marginal product of labor in poor countries, and hence wages, would rapidly rise to the level of developed countries.

　Although lack of confidence on the part of foreign firms in the security of their property rights is surely an important problem in many poor countries, it is difficult to believe that this alone is the cause of the countries’ poverty. There are numerous examples of poor regions or countries, ranging from European colonies over the past few centuries to many countries today, where foreign investors can establish plants and use their know-how with a high degree of confidence that the political environment will be relatively stable, their plants will not be nationalized, and their profits will not be taxed at exorbitant rates. Yet we do not see incomes in those areas jumping to the levels of industrialized countries.

　One might object to this argument on the grounds that in practice the flow of knowledge is not instantaneous. In fact, however, this does not resolve the difficulties with attributing cross-country income differences to differences in knowledge. As Problem 3.14 asks you to demonstrate, if one believes that economies are described by something like the Solow model but do not all have access to the same technology, the lags in the diffusion of knowledge from rich to poor countries that are needed to account for observed differences in incomes are extremely long—on the order of a century or more. It is hard to believe that the reason that some countries are so poor is that they do not have access to the improvements in technology that have occurred over the past century.

　One may also object on the grounds that the difficulty countries face is not lack of access to advanced technology, but lack of ability to use the technology. But this objection implies that the main source of differences in standards of living is not different levels of knowledge or technology, but differences in whatever factors allow richer countries to take better advantage of technology. Understanding differences in incomes therefore requires understanding the reasons for the differences in these factors. This task is taken up in the next chapter.

　With regard to worldwide growth, the case for the relevance of models of knowledge accumulation is much stronger. At an informal level, the growth of knowledge appears to be the central reason that output and standards of living are so much higher today than in previous centuries. And formal growth-accounting studies attribute large portions of the increases in output per worker over extended periods to the unexplained residual component, which may reflect technological progress.[29] Work on endogenous growth has identified many determinants of knowledge accumulation, provided tools and insights for studying the externalities involved, and analyzed ways that knowledge accumulation affects the level and growth of income.

> **[Note 29]**　Moreover, as noted in Section 1.7 and Problem 1.15, by considering only the proximate determinants of growth, growth accounting understates the underlying importance of the residual component.

　It would of course be desirable to refine these ideas by improving our understanding of what types of knowledge are most important for growth, their quantitative importance, and the forces determining how knowledge is accumulated. For example, suppose we want to address a concrete policy intervention, such as doubling government support for basic scientific research or eliminating the R&D tax credit. Models of endogenous knowledge accumulation are far from the point where they can deliver reliable quantitative predictions about how such interventions would affect the path of growth. But they identify many relevant considerations and channels. Thus, although the analysis is not as far along as we would like, it appears to be headed in the right direction.

## Problems

**3.1.** Consider the model of Section 3.2 with $\theta<1$.

　(a) On the balanced growth path, $\dot{A}=g_A^{*}A(t)$, where $g_A^{*}$ is the balanced-growth-path value of $g_A$. Use this fact and equation (3.6) to derive an expression for $A(t)$ on the balanced growth path in terms of $B$, $a_L$, $\gamma$, $\theta$, and $L(t)$.

　(b) Use your answer to part (a) and the production function, (3.5), to obtain an expression for $Y(t)$ on the balanced growth path. Find the value of $a_L$ that maximizes output on the balanced growth path.

**3.2.** Consider two economies (indexed by $i=1,2$) described by $Y_i(t)=K_i(t)^{\theta}$ and $\dot{K}_i(t)=s_iY_i(t)$, where $\theta>1$. Suppose that the two economies have the same initial value of $K$, but that $s_1>s_2$. Show that $Y_1/Y_2$ is continually rising.

**3.3.** Consider the economy analyzed in Section 3.3. Assume that $\theta+\beta<1$ and $n>0$, and that the economy is on its balanced growth path. Describe how each of the following changes affects the $\dot{g}_A=0$ and $\dot{g}_K=0$ lines and the position of the economy in $(g_A,g_K)$ space at the moment of the change:

　(a) An increase in $n$.

　(b) An increase in $a_K$.

　(c) An increase in $\theta$.

**3.4.** Consider the economy described in Section 3.3, and assume $\beta+\theta<1$ and $n>0$. Suppose the economy is initially on its balanced growth path, and that there is a permanent increase in $s$.

　(a) How, if at all, does the change affect the $\dot{g}_A=0$ and $\dot{g}_K=0$ lines? How, if at all, does it affect the location of the economy in $(g_A,g_K)$ space at the time of the change?

　(b) What are the dynamics of $g_A$ and $g_K$ after the increase in $s$? Sketch the path of log output per worker.

　(c) Intuitively, how does the effect of the increase in $s$ compare with its effect in the Solow model?

**3.5.** Consider the model of Section 3.3 with $\beta+\theta=1$ and $n=0$.

　(a) Using (3.14) and (3.16), find the value that $A/K$ must have for $g_K$ and $g_A$ to be equal.

　(b) Using your result in part (a), find the growth rate of $A$ and $K$ when $g_K=g_A$.

　(c) How does an increase in $s$ affect the long-run growth rate of the economy?

　(d) What value of $a_K$ maximizes the long-run growth rate of the economy? Intuitively, why is this value not increasing in $\beta$, the importance of capital in the R&D sector?

**3.6.** Consider the model of Section 3.3 with $\beta+\theta>1$ and $n>0$.

　(a) Draw the phase diagram for this case.

　(b) Show that regardless of the economy’s initial conditions, eventually the growth rates of $A$ and $K$ (and hence the growth rate of $Y$) are increasing continually.

　(c) Repeat parts (a) and (b) for the case of $\beta+\theta=1$, $n>0$.

**3.7. Learning-by-doing.** Suppose that output is given by equation (3.22), $Y(t)=K(t)^{\alpha}[A(t)L(t)]^{1-\alpha}$; that $L$ is constant and equal to 1; that $\dot{K}(t)=sY(t)$; and that knowledge accumulation occurs as a side effect of goods production: $\dot{A}(t)=BY(t)$.

　(a) Find expressions for $g_A(t)$ and $g_K(t)$ in terms of $A(t)$, $K(t)$, and the parameters.

　(b) Sketch the $\dot{g}_A=0$ and $\dot{g}_K=0$ lines in $(g_A,g_K)$ space.

　(c) Does the economy converge to a balanced growth path? If so, what are the growth rates of $K$, $A$, and $Y$ on the balanced growth path?

　(d) How does an increase in $s$ affect long-run growth?

**3.8.** Consider the model of Section 3.5. Suppose, however, that households have constant-relative-risk-aversion utility with a coefficient of relative risk aversion of $\theta$. Find the equilibrium level of labor in the R&D sector, $L_A$.

**3.9.** Suppose that policymakers, realizing that monopoly power creates distortions, put controls on the prices that patent-holders in the Romer model can charge for the inputs embodying their ideas. Specifically, suppose they require patent-holders to charge $\delta w(t)/\phi$, where $\delta$ satisfies $\phi\leq\delta\leq1$.

　(a) What is the equilibrium growth rate of the economy as a function of $\delta$ and the other parameters of the model? Does a reduction in $\delta$ increase, decrease, or have no effect on the equilibrium growth rate, or is it not possible to tell?

　(b) Explain intuitively why setting $\delta=\phi$, thereby requiring patent-holders to charge marginal cost and so eliminating the monopoly distortion, does not maximize social welfare.

**3.10.**　(a) Show that (3.48) follows from (3.47).

　(b) Derive (3.49).

**3.11. The balanced growth path of a semi-endogenous version of the Romer model.** (Jones, 1995a.) Consider the model of Section 3.5 with two changes. First, existing knowledge contributes less than proportionally to the production of new knowledge, as in Case 1 of the model of Section 3.2: $\dot{A}(t)=BL_A(t)A(t)^{\theta}$, $\theta<1$. Second, population is growing at rate $n$ rather than constant: $L(t)=L(0)e^{nt}$, $n>0$. (Consistent with this, assume that utility is given by equation [2.2] with $u(\bullet)$ logarithmic.) The analysis of Section 3.2 implies that such a model will exhibit transition dynamics rather than always immediately being on a balanced growth path. This problem therefore asks you not to analyze the full dynamics of the model, but to focus on its properties when it is on a balanced growth path. Specifically, it looks at situations where the fraction of the labor force engaged in R&D, $a_L$, is constant, and all variables of the model are growing at constant rates. (Note: You are welcome to assume rather than derive that on a balanced growth path, the wage and consumption per person grow at the same rate as $Y/L$.)

　(a) What are balanced-growth-path values of the growth rates of $Y$ and $Y/L$ and of $r$ as functions of the balanced-growth-path value of the growth rate of $A$ and parameters of the model?

　(b) On the balanced growth path, what is the present value of the profits from the discovery of a new idea at time $t$ as a function of $L(t)$, $A(t)$, $w(t)$, and exogenous parameters?

　(c) What is $\dot{A}(t)/A(t)$ on the balanced growth path as a function of $a_L$ and exogenous parameters? What is $L(t)A(t)^{\theta-1}$ on the balanced growth path? (Hint: Consider equations [3.6] and [3.7] in the case of $\gamma=1$.)

　(d) What is $a_L$ on the balanced growth path?

　(e) Discuss how changes in each of $\rho$, $B$, $\phi$, $n$, and $\theta$ affect the balanced-growth-path value of $a_L$. In the cases of $\rho$, $B$, and $\phi$, are the effects in the same direction as the effects on $L_A$ in the model of Section 3.5?

**3.12. Learning-by-doing with microeconomic foundations.** Consider a variant of the model in equations (3.22)–(3.25). Suppose firm $i$’s output is $Y_i(t)=K_i(t)^{\alpha}[A(t)L_i(t)]^{1-\alpha}$, and that $A(t)=BK(t)$. Here $K_i$ and $L_i$ are the amounts of capital and labor used by firm $i$ and $K$ is the aggregate capital stock. Capital and labor earn their *private* marginal products. As in the model of Section 3.5, the economy is populated by infinitely lived households that own the economy’s initial capital stock. The utility of the representative household takes the constant-relative-risk-aversion form in equations (2.2)–(2.3). Population growth is zero.

　(a)　　　(i) What are the private marginal products of capital and labor at firm $i$ as functions of $K_i(t)$, $L_i(t)$, $K(t)$, and the parameters of the model?

　　　(ii) Explain why the capital-labor ratio must be the same at all firms, so $K_i(t)/L_i(t)=K(t)/L(t)$ for all $i$.

　　　(iii) What are $w(t)$ and $r(t)$ as functions of $K(t)$, $L$, and the parameters of the model?

　(b) What must the growth rate of consumption be in equilibrium? (Hint: Consider equation [2.22].) Assume for simplicity that the parameter values are such that the growth rate is strictly positive and less than the interest rate. Sketch an explanation of why the equilibrium growth rate of output equals the equilibrium growth rate of consumption.

　(c) Describe how long-run growth is affected by:

　　(i) A rise in $B$.

　　(ii) A rise in $\rho$.

　　(iii) A rise in $L$.

　(d) Is the equilibrium growth rate more than, less than, or equal to the socially optimal rate, or is it not possible to tell?

**3.13.** (This follows Rebelo, 1991.) Assume that there are two sectors, one producing consumption goods and one producing capital goods, and two factors of production: capital and land. Capital is used in both sectors, but land is used only in producing consumption goods. Specifically, the production functions are $C(t)=K_C(t)^{\alpha}T^{1-\alpha}$ and $\dot{K}(t)=BK_K(t)$, where $K_C$ and $K_K$ are the amounts of capital used in the two sectors (so $K_C(t)+K_K(t)=K(t)$) and $T$ is the amount of land, and $0<\alpha<1$ and $B>0$. Factors are paid their marginal products, and capital can move freely between the two sectors. $T$ is normalized to 1 for simplicity.

　(a) Let $P_K(t)$ denote the price of capital goods relative to consumption goods at time $t$. Use the fact that the earnings of capital in units of consumption goods in the two sectors must be equal to derive a condition relating $P_K(t)$, $K_C(t)$, and the parameters $\alpha$ and $B$. If $K_C$ is growing at rate $g_K(t)$, at what rate must $P_K$ be growing (or falling)? Let $g_P(t)$ denote this growth rate.

　(b) The real interest rate in terms of consumption is $B+g_P(t)$.[30] Thus, assuming that households have our standard utility function, (2.22)–(2.23), the growth rate of consumption must be $(B+g_P-\rho)/\theta\equiv g_C$. Assume $\rho<B$.

> **[Note 30]**　To see this, note that capital in the investment sector produces new capital at rate $B$ and changes in value relative to the consumption good at rate $g_P$. (Because the return to capital is the same in the two sectors, the same must be true of capital in the consumption sector.)

　　(i) Use your results in part (a) to express $g_C(t)$ in terms of $g_K(t)$ rather than $g_P(t)$.

　　(ii) Given the production function for consumption goods, at what rate must $K_C$ be growing for $C$ to be growing at rate $g_C(t)$?

　　(iii) Combine your answers to (i) and (ii) to solve for $g_K(t)$ and $g_C(t)$ in terms of the underlying parameters.

　(c) Suppose that investment income is taxed at rate $\tau$, so that the real interest rate households face is $(1-\tau)(B+g_P)$. How, if at all, does $\tau$ affect the equilibrium growth rate of consumption?

**3.14. Delays in the transmission of knowledge to poor countries.**

　(a) Assume that the world consists of two regions, the North and the South. The North is described by $Y_N(t)=A_N(t)(1-a_L)L_N$ and $\dot{A}_N(t)=a_LL_NA_N(t)$.

　　The South does not do R&D but simply uses the technology developed in the North; however, the technology used in the South lags the North’s by $\tau$ years. Thus $Y_S(t)=A_S(t)L_S$ and $A_S(t)=A_N(t-\tau)$. If the growth rate of output per worker in the North is 3 percent per year, and if $a_L$ is close to 0, what must $\tau$ be for output per worker in the North to exceed that in the South by a factor of 10?

　(b) Suppose instead that both the North and the South are described by the Solow model: $y_i(t)=f(k_i(t))$, where $y_i(t)\equiv Y_i(t)/[A_i(t)L_i(t)]$ and $k_i(t)\equiv K_i(t)/[A_i(t)L_i(t)]$ ($i=N,S$). As in the Solow model, assume $\dot{K}_i(t)=sY_i(t)-\delta K_i(t)$ and $\dot{L}_i(t)=nL_i(t)$; the two countries are assumed to have the same saving rates and rates of population growth. Finally, $\dot{A}_N(t)=gA_N(t)$ and $A_S(t)=A_N(t-\tau)$.

　　(i) Show that the value of $k$ on the balanced growth path, $k^{*}$, is the same for the two countries.

　　(ii) Does introducing capital change the answer to part (a)? Explain. (Continue to assume $g=3\%$.)

**3.15.** Which of the following possible regression results concerning the elasticity of long-run output with respect to the saving rate would provide the best evidence that differences in saving rates are not important to cross-country income differences? (1) A point estimate of 5 with a standard error of 2; (2) a point estimate of 0.1 with a standard error of 0.01; (3) a point estimate of 0.001 with a standard error of 5; (4) a point estimate of $-2$ with a standard error of 5. Explain your answer. (Hint: See the discussion of confidence intervals versus $t$-statistics in Section 3.6.)
